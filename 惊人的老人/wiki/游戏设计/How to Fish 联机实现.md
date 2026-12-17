---
title: How to Fish 联机实现
type: wiki
stage: compiled
entity_type: concept
domain: 游戏设计
confidence: medium
has_counter_arguments: true
tags:
  - 游戏设计
  - wiki
  - 联机
  - 网络同步
  - 独立游戏
  - 架构
created: 2026-12-17
updated: 2026-12-17
sources:
  - "[[raw/2026-12-17_How_to_Fish_联机实现深度解析.md]]"
---

# How to Fish 联机实现

《How to Fish》（渔力全开）是一款 Unity 独立游戏，最多 8 人联机。它用 **Listen Server（房主兼服务端）+ Steam Relay** 做到了**零自建后端**，并把单人模式也跑成「本机环回的主机 + 客户端」。这套实现可以作为「小团队没预算租服务器，联机功能怎么做全」的一份参考样本。

> 单一来源：一份基于该游戏 Steam 原包反编译源码的本地分析文档，`confidence: medium`。文中的数字与类名都是这款游戏的具体实现，不是通用推荐；未做源码二次复核。

## 架构总表

| 层 | 用了什么 | 要点 |
|---|---|---|
| 网络框架 | FishNet（`FishNet.Runtime.dll` + IL Weaver） | 36 个 `NetworkBehaviour`；**50 Hz 网络 Tick**、100 Hz 物理步长（每 Tick 2 个物理步，`TickMulti = 2`） |
| 传输 | Multipass 多路复用 | 线上走 **FishySteamworks**（Steam Networking Sockets 中继，端口 7770）；单人走 **UnityTransport**（`localhost:7777`） |
| 房间 | Steam Lobby | 版本校验 + 大厅成员鉴权 + 成员变动联动踢人 |
| 上行 | 集中网关 | 除语音外，**60 个 `[ServerRpc]` 全部收在 `Server.cs`** |
| 下行 | 分散同步 | `SyncVar` / `SyncList` / `SyncDictionary` + `ObserversRpc` / `TargetRpc` |
| 语音 | 自研 MetaVoiceChat | RNNoise 降噪 + Opus + Unreliable 通道 + NetEq 抖动缓冲 + 3D 音源；走同一条连接，不接第三方语音 SaaS |
| 存档 | 房主落盘 | 按房主 SteamID 分目录；每人背包按本人 SteamID 单独恢复 |

## 关键机制

**单机也是联机。** 本地离线模式切到 `UnityTransport`，在 `localhost` 上先 `StartConnection(server: true)` 再 `StartConnection(server: false)`，把本机同时当主机和客户端。单人/多人共用同一套玩法逻辑，没有「单人一套、联机另一套」的分叉。

**先验证再开门。** 大厅创建后先 `SetLobbyJoinable(false)`，等服务端启动成功、写好 `name` 和 `version` 才解锁；访客进大厅先比对 `version` 与 `Application.version`，不一致就退出并提示。连接建立后还有第二道：`SteamLobbyAuthenticator`（FishNet 的 `Authenticator`）把 `connection.GetAddress()` 当 SteamID，轮询 Steam 大厅成员名单最多 10 秒，确认在名单里才放行。大厅成员离开或被踢时，房主遍历连接按 SteamID 精准踢出。

**上行集中、下行分散。** 所有玩法请求（买、钓、打、传送……）都进 `Server.cs` 一个入口，`RequireOwnership = false`。服务端持有全服管理骨架 `Server.prefab`（一次 Spawn，挂 20 个全局管理器），再按连接生成 `Client.prefab`，由客户端请求生成 `PlayerHolder.prefab`。好处是排查调用链只有一个地方；代价是信任面也集中（见「安全边界」）。

**动态物理权威：谁操作，谁模拟。** 道具和活鱼挂 `RigidbodySync`，用 `SyncVar<NetworkConnection> _syncedSimulator` 记录「当前由哪个客户端负责它的物理」。交互者本地立即模拟（零 RTT 手感）并上报位姿，其他端切成 `isKinematic = true` 只做插值；持有者冲突时，服务端把模拟权锁回持有者。详见 [[动态物理权威]]。

**船：双刚体 + 帧级增量 + 确定性海浪。**

- 船上拆两个刚体：`HiddenPhysicsRig` 只在服务端算（100 Hz 浮力弹簧阻尼），`VisualBoat` / `VisualPhysicsRig` 只是视觉。服务端 50 Hz 广播快照，远端插值。
- 不靠物理摩擦力拖人：每帧算船体位移增量 `deltaPos` / `deltaRot`，直接加到船上玩家和本地模拟的刚体上，所以不滑不穿。
- 海浪不用同步：所有人用同一套双正弦波公式 + FishNet 全局时钟（`_Fake_Time`），服务端 CPU 浮力与客户端 GPU 顶点位移同相位，**零带宽**。

**子弹：本地预测 + Tick 追赶。** 弹道不做成 `NetworkObject`，只广播 `pos`、`vel`、`tick`；远端按 `tickDiff * TickMulti` 把物理快进补上延迟，命中后由服务端广播销毁，配合 GPU Instancing 批量渲染。

**世界按需加载。** `OnlineIslandManager` 用 4 个 `SyncVar` 驱动「单活跃岛屿」：当前岛、解锁进度、激活岛、随机小岛坐标。玩家离岛 250 m 且处于公海时，服务端在前方 300 m（±30° 扇区）生成随机小岛，所有人 `LoadSceneAsync(Additive)` 加载新岛、卸载旧岛。

**存档。** 房主统一落盘（`SaveManager.SaveServer()`），目录按房主 SteamID：`Saves/<HostSteamID>/`，`.tmp` + `.backup` 原子写保护；每位玩家有按 SteamID 索引的独立存档槽，重进同一房主的房间时恢复背包和装备。

## 安全边界：好友合作 vs 公开竞技

它的信任边界是明确的「好友合作」口径。大厅成员校验做了（连接级 + `SpawnPlayer` / `SendChatMessage` 里再查一次），聊天用 `<noparse>` 防富文本注入；但 60 个 ServerRpc 全是 `RequireOwnership = false`，伤害值（`HitCreature`）、击杀倍率（`SetItemMultiplier`）、购买（`BuyItem`）、刚体位置都信任客户端上报，服务端不重算。对 8 人熟人游戏是合理的性价比；要拿去做公开匹配或 PvP，这些都得收回服务端。

## 为什么值得知道

这是「没有自建后端预算的独立游戏怎么把联机做全」的完整样本：

1. **运营零后端**：房主当服务器 + Steam Relay 中继 + 语音复用同一条连接，不租服务器、不接语音 SaaS。
2. **单人/联机同构**：本地环回让两种模式共用一份代码，避免「单人正常、联机全崩」。
3. **手感靠权威分配**，不是靠加服务器：动态物理权威把 RTT 延迟留在「谁操作谁本地模拟」这一层。
4. **能省的数据就不同步**：海浪靠确定性公式，子弹只发参数，鱼体只同步铰链角。

它选的是状态同步路线（服务器裁决结果 + 客户端预测/插值），不是 [[帧同步与状态同步]] 里的帧同步或回滚。

## 反论与缺口

- **单一来源**：全部来自一份未公开的本地分析文档（基于反编译），没有第二份来源，也未做源码二次复核；类名与参数值都是这一款游戏的具体实现，不能当通用规范。
- **「零成本」指运营后端成本**：仍依赖 Steam（大厅、Relay、Sockets），换平台要重做这层。
- **只说成功点**：原文没讲房主掉线/换房主（Host Migration）、丢包率、高延迟体验、带宽与 CPU 实测，也未给任何量化指标。
- **「彻底解决」「零滑移」是原文的宣称**，没有数据支撑。
- **安全边界与「好友合作」绑定**：`RequireOwnership = false` 加客户端上报的信任模型，离开熟人场景就不成立。
- **跨平台**：语音的 `rnnoise.dll` 与 `meta_voice_chat_neteq.dll` 在 Windows 包里只有 x64 版本，macOS/Linux 要降级或改用纯托管实现。
- **不是独立设计**：Multipass、SyncVar、ObserversRpc、GPU Instancing 都是 FishNet / Unity 现成能力，价值在组合方式。

## 与其他知识的关联

- [[帧同步与状态同步]] — 它走「服务器权威 + 客户端预测/插值」的状态同步路线，不是帧同步/回滚
- [[动态物理权威]] — 「谁操作谁模拟」的模拟权移交，是本文最可迁移的模式
- [[状态模板]] — 状态实例（层数、剩余时间）这类运行时数据就是 `SyncVar` 要同步的东西
- [[物理碰撞检测]] — 刚体模拟与固定步长是同一套时间/一致性问题
- [[对象池]] — 零 GC 的 `FixedLengthArrayPool` 与 GPU Instancing 都属「固定结构换稳定性」
- [[协程与异步加载]] — 岛屿的 `LoadSceneAsync(Additive)` 加载与旧岛卸载
- [[存档系统]] — 按房主 SteamID 隔离 + 每人独立存档槽
- [[可破坏场景]] — 破坏结果必须同步且可重算，和本文的同步思路同题

## 来源

- [[raw/2026-12-17_How_to_Fish_联机实现深度解析.md]] — 基于反编译源码的本地分析文档（原文逐字收录）
