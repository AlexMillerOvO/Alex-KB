---
title: 《How to Fish》（渔力全开）联机功能实现深度解析
type: source
stage: raw
source_kind: documentation
source_url: 本地文档 · ~/Downloads/How_to_Fish_联机功能实现深度解析.md（未公开发布）
published: 未知
scraped: 2026-12-17
source_updated: 未知
classified_as: concept
content_hash: "78cad63eeb9094b7458a870cd3fb316091f7f0e5f22d10a71694d1ed156074fe"
review_status: resolved
review_notes: ""
tags:
  - 游戏设计
  - raw
  - 联机
  - 网络同步
  - 独立游戏
  - 架构案例
---

> **来源性质**：一份未公开发布的本地技术分析文档，基于《How to Fish》（渔力全开）Steam 原包（AppID 4001890）反编译 C# 源码、REA 静态调用图与还原工程配置整理。作者与撰写日期未随文件记录，`published` 因此为**未知**（按 AGENTS.md 第二节，不用文件系统时间推断发表日）。
> **收录方式**：正文逐字保留原件，未改写一个字；分隔线之后即原文。`content_hash` 为原文全文的 SHA-256。
> **使用限制**：文中类名、方法名、字段名、参数值与行为细节都是《How to Fish》这一款游戏的具体实现，不是通用规范；二手转述也可能有误差。文中「核心源码文件快速索引」所指的还原工程（`re_HTF/`）在本机未找到，收录时**未能对源码做二次复核**，全部结论按原文口径收录。
> **口径提醒**：原文自称「实测自 Game.unity 与源码」，但未给出逐条证据引用；引用时请以「据该分析文档」而非「已核实」表述。`confidence: medium`。

---

# 《How to Fish》（渔力全开）联机功能实现深度解析

> **文档说明**：本文基于《How to Fish》Steam Windows 原包（AppID `4001890` / Depot `4001891` / Manifest `6932805931423228382`，Unity `6000.4.4f1` Mono）的反编译 C# 源码（`Assembly-CSharp`）、REA 静态调用图证据与还原工程场景/Prefab 配置整理，完整还原其多人联机架构与关键实现细节。

---

> 📘 **小白先读：名词速查**（读懂全文的基础，之后遇到不懂的词回来查）
>
> - **客户端（Client）**：每位玩家电脑上运行的游戏本体。
> - **服务器（Server）**：负责"最终裁决"的一份游戏逻辑。本作由**房主**电脑兼任，称为 **Listen Server（房主兼服务器）**。
> - **同步**：让每台电脑看到的画面、物品位置、金钱等保持一致。
> - **Tick（网络节拍）**：网络每隔固定时间同步一次。这里 50 Hz = 每秒 50 次，即每 20 毫秒一次。
> - **Hz**：每秒执行次数。100 Hz 即每秒 100 次。
> - **延迟（Ping / RTT）**：一条消息从发出、到对方收到、再回来所花的时间。
> - **RPC（远程过程调用）**：让另一台电脑替你执行某个函数。ServerRpc = 客户端请求服务器；ObserversRpc = 服务器通知所有人；TargetRpc = 只通知某一个人。
> - **SyncVar**：自动同步的变量。服务器改了值，所有客户端自动跟着改。
> - **Reliable / Unreliable（可靠 / 不可靠通道）**：可靠 ≈ 挂号信，保证送到且有序；不可靠 ≈ 明信片，可能丢但速度快，适合每帧都在变的位置数据。
> - **刚体（Rigidbody）**：受物理引擎控制（会掉落、会碰撞）的物体。**Kinematic** = 关掉物理，只能由代码直接搬动。
> - **权威（Authority）**：谁说了算。权威方的数据被视为准确，其他人照着它显示。
> - **插值（Interpolation）**：网络数据是一跳一跳到达的，插值是在两个位置之间平滑过渡，让画面看起来顺滑。
> - **Steam Relay（中继）**：玩家之间无法直连时，数据经 Steam 服务器转发，解决"连不上"的问题。
> - **MTU**：单个网络包的最大容量，超过就要拆成多个包发送。

## 目录

1. [联机架构总览与核心指标](#1-联机架构总览与核心指标)
2. [传输层与双通道设计（FishNet + Multipass）](#2-传输层与双通道设计fishnet--multipass)
3. [Steam 大厅生命周期、版本校验与准入鉴权](#3-steam-大厅生命周期版本校验与准入鉴权)
4. [房间启动链与集中式 Server RPC 网关](#4-房间启动链与集中式-server-rpc-网关)
5. [动态分布式物理权威与道具/活鱼同步（RigidbodySync）](#5-动态分布式物理权威与道具活鱼同步rigidbodysync)
6. [船只多体物理与零漂移同步（Boat & WaterManager）](#6-船只多体物理与零漂移同步boat--watermanager)
7. [战斗弹道延迟补偿、世界流式岛屿与玩法状态同步](#7-战斗弹道延迟补偿世界流式岛屿与玩法状态同步)
8. [内嵌实时空间语音系统（MetaVoiceChat）](#8-内嵌实时空间语音系统metavoicechat)
9. [联机存档持久化、安全边界与架构评估](#9-联机存档持久化安全边界与架构评估)

---

## 1. 联机架构总览与核心指标

《How to Fish》采用典型的 **Listen Server（房主兼服务端，Client-Host 模式）+ Steam P2P Relay 穿透** 架构，底层网络框架为 **FishNet**，支持最多 **8 人联机**，并内置**无缝本地离线/单人模式**。

> 💡 **小白注释**：这一段在说三件事。
> 1. **谁是服务器**：房主开房后，他的电脑既是玩家又是"裁判"。其他人（客户端）的操作都要先发给房主，由房主决定结果。
> 2. **FishNet 是什么**：一个现成的 Unity 联机框架，负责"把数据从 A 电脑送到 B 电脑"的底层工作，开发者只需写"同步什么"。
> 3. **单人也走联机代码**：单人模式其实是房主自己连自己（本机环回），这样单人和多人用同一套逻辑，不用写两份代码。

### 核心技术参数（实测自 `Game.unity` 与源码）

| 维度 | 配置 / 实现 |
| --- | --- |
| **网络框架** | FishNet（`FishNet.Runtime.dll` + IL Weaver 编译期代码生成） |
| **传输复用层** | `FishNet.Transporting.Multipass.Multipass` |
| **线上联机传输** | `FishySteamworks`（基于 Steam Networking Sockets Relay，`_peerToPeer = 1`，`_port = 7770`） |
| **离线/本地传输** | `UnityTransport`（`FishyUnityTransport`，监听 `localhost:7777`） |
| **最大玩家数** | `8`（`SteamManager.MaxPlayers = 8`，`FishySteamworks._maximumClients = 8`） |
| **网络 Tick 频率** | **50 Hz**（`TimeManager._tickRate = 50`，20 ms/Tick） |
| **物理步长** | **100 Hz**（`Time.fixedDeltaTime = 0.01s`，`GameInfo.TickMulti = 2` 个物理步/网络 Tick） |
| **网络行为规模** | 共 **36 个** `NetworkBehaviour` 子类；其中 `Server.cs` 独揽 **60 个 `[ServerRpc]`** |
| **语音系统** | 自带 `MetaVoiceChat`（`RNNoise` 降噪 + `Concentus/Opus` 编解码 + FishNet Unreliable RPC + `WebRTC NetEq` 抖动缓冲） |
| **Steam SDK 集成** | `Steamworks.NET` + `Heathen.Steamworks` |

### 整体分层架构图

> 💡 **小白注释**：这张图从上往下看，是"一次联机"的流程：
> - **最上层（UI）**：你在菜单里点"创建房间/加入房间"。
> - **中间层（Steam 与传输）**：先通过 Steam 找到房间，再决定用"Steam 中继网络"（和朋友联机）还是"本机网络"（单人）来传数据。
> - **下层（核心同步）**：房间建好后，服务器生成各种对象（玩家、船、鱼、道具），并把它们的状态同步给所有人。
>
> 箭头 `-->` 的意思是"先做这件事，再触发那件事"。

```mermaid
flowchart TB
    subgraph UI["主菜单 / 房主与加入入口"]
        BM["ButtonManager\n(创建/加载/加入房间)"]
        MM["MainMenuManager\n(开场撞船过场与菜单切换)"]
    end

    subgraph STEAM["大厅与身份层"]
        SM["SteamManager\n(Lobby 创建/加入/版本校验/成员监听)"]
        AUTH["SteamLobbyAuthenticator\n(FishNet Authenticator 10s 成员准入)"]
    end

    subgraph TRANSPORT["传输层 (FishNet Multipass)"]
        CM["ConnectionManager\n(线上/离线传输切换)"]
        MP["Multipass"]
        FS["FishySteamworks\n(Steam Relay 8人联机)"]
        UTP["UnityTransport\n(localhost 单人/局域网)"]
    end

    subgraph CORE["FishNet 核心同步层 (50 Hz Tick)"]
        CL["Client.prefab\n(每个连接1个, 房主负责Spawn Server)"]
        SV["Server.prefab\n(60个 ServerRpc 网关 + 20个全局管理器)"]
        PL["PlayerHolder.prefab\n(Player / OtherPlayer / Inventory / Skin / Vitals)"]
        BT["Boat.prefab\n(服务端物理刚体 + 客户端视觉插值)"]
        IT["Item / Creature\n(RigidbodySync 动态分布式物理权威)"]
        VC["FishNetNetProvider\n(MetaVoiceChat Unreliable 语音中继)"]
    end

    BM --> SM
    BM --> CM
    SM --> CM
    CM --> MP
    MP --> FS
    MP --> UTP
    FS --> AUTH
    UTP --> AUTH
    AUTH --> CL
    CL -->|房主 Spawn| SV
    CL -->|Request SpawnPlayer| SV
    SV --> PL
    SV --> BT
    SV --> IT
    PL --> VC
    CM --> MM
```

---

## 2. 传输层与双通道设计（FishNet + Multipass）

> 💡 **小白注释**："传输层"就是负责"把字节从一台电脑搬到另一台"的那一层，像快递公司。这里有两家快递：
> - **Steam 快递（FishySteamworks）**：跨网络联机用，经 Steam 中继。
> - **本机快递（UnityTransport）**：只在自己电脑内部 / 局域网用，单人模式走这条。
>
> **Multipass** 就是一个"转接头"，让游戏可以按需在两家快递之间切换。

游戏在常驻主场景 `Game.unity` 的 `NetworkManager` 上同时挂载了 `Multipass`、`FishySteamworks` 和 `UnityTransport`，通过 **`ConnectionManager.cs`** 统一调度线上联机与本地离线两条通道：

### 2.1 动态传输切换（`SetTransport`）

```csharp
private void SetTransport(bool toSteam)
{
    IsUsingSteam = toSteam;
    if (toSteam)
        _multipass.SetClientTransport<FishySteamworks.FishySteamworks>();
    else
        _multipass.SetClientTransport<UnityTransport>();
}
```

- **线上 Steam 模式（`CreateOnlineLobby` / `JoinOnlineLobby`）**：
  - 房主调用 `_fishy.StartConnection(server: true)` 并设置 `_fishy.SetMaximumClients(8)`，再校验 `_fishy.GetConnectionState(server: true) == LocalConnectionState.Started && _netMan.IsServerStarted`，若失败则立即关闭 Steam Lobby 防止产生“幽灵房间”。
  - 客户端（含房主本地客户端）在进入大厅后读取 `SteamMatchmaking.GetLobbyOwner(steamID)`，将房主的 64 位 `SteamID` 字符串设为 `_fishy.SetClientAddress(clientAddress)`，调用 `_fishy.StartConnection(server: false)` 通过 Steam SDR Relay 建立点对点中继连接。
- **本地离线/单人模式（`CreateOfflineLobby` / `JoinOfflineLobby`）**：
  - 切换 `Multipass` 客户端传输为 `UnityTransport`，地址设为 `"localhost"`；
  - 房主依次调用 `StartConnection(server: true)` 和 `StartConnection(server: false)` 同时拉起本机服务端与本地客户端，并直接触发 `MainMenuManager.CrashAnimation()`。
  - 即使在单人模式下，游戏依然完整运行 FishNet 的 Server/Client 管线（本地环回），使得单人与多人共享 100% 相同的玩法逻辑与代码路径，无需维护两套单机/联机实现。

### 2.2 连接状态机与断线回退

> 💡 **小白注释**："状态机"就是把连接过程分成几个阶段，每个阶段触发一个动作：
> - **Starting（正在连接）** → **Started（已连上）**：连上后播放开场撞船动画。
> - **Stopped（断开）**：如果是意外断线，就自动退回主菜单，避免卡在一个没有连接的游戏画面里。
>
> 文中的 `_xxx` 变量（如 `_showCrashWhenConnected`）是程序里的"开关"，用来记录当前该做什么。

`ConnectionManager.OnClientConnectionState` 监听 FishNet 客户端状态：
1. `Starting`：置位 `_clientConnectionExpected = true`；
2. `Started`：若此前设置了 `_showCrashWhenConnected = true`（线上加入/建房流程），立刻触发 `MainMenuManager.CrashAnimation()` 播放开场渐黑与撞船演出；
3. `Stopped`：若连接意外中断，置位 `_returnToMenuRequested = true`，在下一帧 `Update()` 中安全切回主菜单并清理状态。

---

## 3. Steam 大厅生命周期、版本校验与准入鉴权

> 💡 **小白注释**："大厅（Lobby）"就是 Steam 里的房间，好友能在列表里看到并加入。这一章讲的是"开房、进房、检查能不能进"的完整流程，可以理解为**门口的保安检查**：
> 1. **开房前先关门**：房子还没装修好（服务器没启动）时，不让人进。
> 2. **版本检查**：你的游戏版本和房主不一样，直接拒绝，避免进去后崩溃。
> 3. **身份检查**：进入游戏连接后，再核对一次"你是不是这个大厅的成员"，防止有人冒充。
> 4. **踢人同步**：有人离开大厅，房主那边也要把他的连接断掉。

相比很多直接信任 FishySteamworks 连接的独立游戏，《How to Fish》在 **Steam 大厅元数据** 与 **FishNet 连接鉴权** 上做了较完整的闭环设计，避免“版本不匹配进房崩溃”或“已被踢出大厅仍直连房主”。

### 3.1 建房与加入完整时序

```mermaid
sequenceDiagram
    participant Host as 房主客户端 (Host)
    participant Steam as Steam Matchmaking & Relay
    participant Guest as 访客客户端 (Guest)
    participant Auth as SteamLobbyAuthenticator (Host)
    participant FishNet as FishNet Server & Client

    Host->>Steam: CreateLobby(FriendsOnly / Private, max=8)
    Steam-->>Host: OnLobbyCreated(lobbyID)
    Host->>Steam: SetLobbyJoinable(false) 先锁房
    Host->>FishNet: CreateOnlineLobby(8) 启动 FishySteamworks Server
    alt 启动失败
        Host->>Steam: CloseFailedHostLobby() 关闭房间并回菜单
    else 启动成功
        Host->>Steam: SetLobbyData("name", ...), SetLobbyData("version", Application.version)
        Host->>Steam: SetLobbyJoinable(true) 解锁允许加入
    end

    Guest->>Steam: JoinLobby(lobbyID) / 好友邀请 OnJoinRequested
    Steam-->>Guest: OnLobbyEntered(lobbyID)
    Guest->>Steam: 读取 GetLobbyData("version")
    alt version != Application.version
        Guest->>Steam: LeaveLobby() + ShowVersionMismatch()
    else 版本一致
        Guest->>Steam: 读取 GetLobbyOwner(lobbyID) -> ownerSteamID
        Guest->>FishNet: FishySteamworks.SetClientAddress(ownerSteamID) + StartConnection(client)
        FishNet->>Auth: OnRemoteConnection(connection)
        loop 最长 10 秒轮询
            Auth->>Steam: IsCurrentLobbyMember(connection.GetAddress())
        end
        alt 属于当前大厅成员
            Auth-->>FishNet: OnAuthenticationResult(conn, true)
            FishNet-->>Guest: 连接成功 -> 触发 CrashAnimation + Spawn Client
        else 超时或非成员
            Auth-->>FishNet: OnAuthenticationResult(conn, false) 拒绝连接
        end
    end
```

### 3.1 时序图怎么看

> 💡 **小白注释**：时序图里每一竖线是一个"参与者"（房主、访客、Steam、游戏网络层），箭头是他们之间的消息，**从上往下是时间顺序**。`alt` 表示"分支"（如成功/失败），`loop` 表示"循环"（如反复检查）。

### 3.2 关键机制拆解

> 💡 **小白注释**：下面 5 条机制就是上面时序图的"文字版"。第 3 条"身份检查"最关键：它用 Steam 的大厅成员名单来判断"这人是不是朋友房间里的人"。

1. **原子化建房锁（`SteamManager.OnLobbyCreated`）**：
   - 大厅刚创建完成时**先调用 `SetLobbyJoinable(false)`**，直到本地 `FishySteamworks` 服务端确认启动成功并写入 `"name"` 和 `"version"` 元数据后，才置为 `true`，杜绝好友在服务端未就绪时抢先连入。
2. **版本强一致校验（`SteamManager.OnLobbyEntered`）**：
   - 客户端进入 Steam 大厅第一时间比对 `SteamMatchmaking.GetLobbyData(lobbyID, "version") != Application.version`，不匹配则立即退出大厅并弹出 `NetworkPrompts.ShowVersionMismatch()`。
3. **FishNet 连接级大厅成员鉴权（`SteamLobbyAuthenticator.cs`）**：
   - 继承 FishNet 的 `Authenticator`：
     - 离线模式（`!ConnectionManager.IsUsingSteam`）直接放行 `OnAuthenticationResult(conn, true)`；
     - 线上模式将 `connection.GetAddress()` 解析为 `ulong steamID`，开启协程最多等待 **10 秒**轮询 `SteamManager.IsCurrentLobbyMember(steamID)`（兼容 Steam 大厅成员列表同步延迟），确认在当前大厅内才放行。
4. **大厅成员变动实时踢人（`OnLobbyChatUpdate`）**：
   - 监听 `LobbyChatUpdate_t`：当标志位包含离开/断线/被踢/封禁（`m_rgfChatMemberStateChange & 0x1E != 0`）时：
     - 若是自己，立即调用 `LeaveLobby` 断开 FishNet；
     - 若是房主收到他人离开大厅事件，立即调用 `ConnectionManager.KickSteamUserIfConnected(cSteamID)`，遍历 `_netMan.ServerManager.Clients` 按 SteamID 精准踢出残余 FishNet 连接。
5. **Steam Relay 状态监控（`RefreshRelayStatus` / `OnRelayStatusChanged`）**：
   - 启动时调用 `SteamNetworkingUtils.InitRelayNetworkAccess()` 并监听 `SteamRelayNetworkStatus_t`，实时把 SDR 中继可用状态反馈给 UI（`CanvasManager.OnRelayStatus`）。

---

## 4. 房间启动链与集中式 Server RPC 网关

> 💡 **小白注释**：这一章讲"进房后，游戏世界是怎么被搭起来的"。可以比作**开一家店**：
> - **Client.prefab**：每个进店的顾客都有一张"登记卡"。
> - **Server.prefab**：房主开店时搬进来的"店务中心"，里面有 20 多个管理员（管钓鱼、管船、管商店……）。
> - **PlayerHolder.prefab**：每位顾客自己的"角色包"（角色模型、背包、血量）。
> - **Spawn（生成）**：把一个对象"创造出来并告诉所有人"。
> - **Request（请求）**：顾客向店务中心提要求，店务中心确认后才办事。
>
> 文中的 **Server RPC 网关**：所有玩家的操作（买东西、拉钓竿、打击目标）都要先"请求"到服务器这一个入口，统一由服务器判断，是一种很常见的"集中管理"设计。

### 4.1 `Client.prefab` → `Server.prefab` → `PlayerHolder.prefab` 生成链

游戏连接成功后的对象初始化链路非常精炼（见 `Client.cs`）：

1. **连接建立后**，FishNet 为每个通过鉴权的连接生成一个 `Client.prefab`（挂载 `Client : NetworkBehaviour`）。
2. **房主初始化全局服务器对象**：在 `Client.OnStartServer()` 中，仅当 `base.Owner.IsLocalClient`（即房主本人）时，执行：
   ```csharp
   Spawn(Object.Instantiate(GameInfo.ServerPrefab, base.transform), base.Owner);
   ```
   单个 **`Server.prefab`** 上集中挂载了 `Server` 以及 **20 个全服核心网络管理器**（岛屿、船只、生物、道具、弹道、爆炸、Boss、经济、赌场、老虎机、NPC、鸟类、聊天、全局设置、通关状态等），一次 Spawn 即把全服管理骨架同步给所有客户端。
3. **客户端请求生成角色**：每个客户端在 `Client.OnStartClient()` 启动协程 `SendSpawnPlayer()`，等待：
   ```csharp
   yield return new WaitUntil(() =>
       (bool)Server.Instance &&
       Server.Instance.IsClientInitialized &&
       SpawnManager.TryGetInitialPlayerSpawn(out var _, out var _));
   ```
   即等待 `Server.prefab` 同步就绪且当前岛屿（由 `OnlineIslandManager` Additive 加载）的出生点已就位后，携带本地自定义外观参数（肤色/服装/帽子/配饰颜色与索引、Bean 皮肤开关）调用 `Server.Instance.SpawnPlayer(...)`。
4. **服务端校验身份并生成玩家**：`Server.SpawnPlayer` 再次验证发送者的 `NetworkConnection.GetAddress()` 属于当前 Steam 大厅成员（防止伪造 Spawn），读取该 SteamID 对应的 `SavedPlayer` 存档，初始化背包/生命值/外观，最后 `Spawn(player.gameObject, senderConn)` 将 `PlayerHolder.prefab` 归属权交给对应客户端。

### 4.2 全量 36 个 `NetworkBehaviour` 职责分布

> 💡 **小白注释**：`NetworkBehaviour` 可以理解为"带网络功能的脚本"，普通脚本只在自己电脑上跑，它会和别人同步。表格里几个缩写：
> - **SV（SyncVar）**：自动同步的变量。
> - **SRPC（ServerRpc）**：客户端 → 服务器，"我想做某事，请你判断"。
> - **ORPC（ObserversRpc）**：服务器 → 所有人，"大家注意，某事发生了"。
> - **TRPC（TargetRpc）**：服务器 → 某一个人，"只告诉你一个人"。
>
> 文中的 "上行 / 下行"：**上行** = 客户端把操作交给服务器；**下行** = 服务器把结果发给大家。

通过对反编译源码的全量扫描，整个工程共有 **36 个 `NetworkBehaviour`**，呈现极度鲜明的**“上行集中、下行分散”**设计风格：
- **上行（Client → Server）**：除语音中继 `FishNetNetProvider.ServerRelayFrame` 之外，**其余全部 60 个 `[ServerRpc]` 全部收口在 `Server.cs` 一个类中**，且全部标记 `[ServerRpc(RequireOwnership = false)]`。
- **下行（Server → Client）**：状态同步分散到各业务 `NetworkBehaviour` 的 `SyncVar` / `SyncList` / `SyncDictionary` 与 `[ObserversRpc]` / `[TargetRpc]` 中。

| 模块分类 | `NetworkBehaviour` 类 | SyncVar / 集合 | ObserversRpc / TargetRpc | 核心职责 |
| --- | --- | --- | --- | --- |
| **核心网关** | `Server` | 0 | 60 SRPC / 1 TRPC | 全服唯一玩法操作上行 RPC 入口与服务端权威裁决 |
| **连接引导** | `Client` | 0 | 0 | 每连接代理；房主 Spawn `Server.prefab`、客户端请求 Spawn 玩家 |
| **玩家实体** | `Player` | 4 SyncVar | 3 TRPC | `_steamID`、`_isCrouching`、`_isAfk`、`_isBean`；传送/跳过引导 TargetRpc |
| | `OtherPlayer` | 0 | 1 ORPC | 远端玩家位姿/朝向插值与船上局部坐标同步 |
| | `PlayerSkin` | 13 SyncVar | 0 | 肤色/服装/帽子/配饰颜色与模型索引同步 |
| | `PlayerInventory` | 4 SV + 1 List + 1 Dict | 0 | 选中槽位、解锁口袋、背包槽位物品与鱼饵状态同步 |
| | `PlayerVitals` | 4 SyncVar | 1 ORPC | 血量、体力、死亡/复活状态同步 |
| | `PlayerMovement` / `Punching` / `Eating` / `Holding` / `Dying` / `Camera` / `DeathCam` | 1 SyncVar | 1 ORPC / 1 TRPC | 移动击退、出拳、进食动作广播 |
| **道具与生物** | `Item`（含 67 种 `Creature`） | 9 SyncVar | 2 ORPC | 重量、皮肤、烤熟度、击杀倍率、持有者、鱼竿挂钩、交互开关、鸟类叼取 |
| | `RigidbodySync` | 2 SyncVar | 2 ORPC | `_syncedSimulator` 动态物理模拟权移交、位姿与铰链角度同步 |
| | `Attachments` | 6 SyncVar | 0 | 枪械配件槽（瞄具/消音/弹匣/激光等）同步 |
| **载具与世界** | `Boat` | 7 SyncVar | 1 ORPC | 驾驶员、输入、皮肤、引擎等级、雷达解锁、`SendSnapshot` 位姿广播 |
| | `OnlineIslandManager` | 4 SyncVar | 0 | `_curIsland`、`_maxIslandUnlocked`、`_activeIsland`、`_miniPos` |
| | `ServerSettings` | 3 SyncVar | 0 | 友伤、难度、作弊开关等房间级配置 |
| | `EndGameManager` | 1 SyncVar | 1 ORPC | 通关状态与终局事件广播 |
| **战斗与玩法** | `ProjectileManager` | 0 | 3 ORPC | 单发/散射弹道广播与动态目标命中销毁 |
| | `ExplosionManager` | 0 | 1 ORPC / 2 TRPC | 爆炸特效、冲击波与客户端伤害通知 |
| | `BossManager` / `CrabArms` | 3 SyncVar | 2 ORPC | Boss 阶段/状态与巨蟹钳攻击同步 |
| | `CasinoManager` / `SlotMachineManager` | 1 SyncVar | 5 ORPC | 轮盘押注、滚球状态、老虎机抽奖结果广播 |
| | `NPCManager` / `MoneyManager` / `OnlineChatManager` | 4 SV + 1 Dict | 4 ORPC | NPC 任务进度、全队共享金钱/欧元、聊天广播 |
| **语音与辅助** | `FishNetNetProvider` | 0 | 1 SRPC / 1 ORPC | Unreliable 频道 Opus 语音帧实时转发 |
| | `ObserverToLocalAdapter` | 0 | 2 ORPC | 观测端本地事件桥接 |

### 4.3 `Server.cs` 60 个 `[ServerRpc]` 分类总览

| 功能分组 | 数量 | 代表性 `[ServerRpc]` 方法 |
| --- | :---: | --- |
| **玩家生命周期与位姿** | 8 | `SpawnPlayer`、`RespawnPlayer`、`ResurrectPlayer`、`UpdateDeadPlayerResurrectPercent`、`TeleportPlayer`、`UpdatePlayerPosRot`、`UpdatePlayerCrouching`、`SetIsAfk` |
| **物品持有与物理权威** | 6 | `SetItemHolder`、`HandOverItemSimulation`、`UpdateItemPosRot`、`SetSyncedSimulator`、`UpdateHeldToolPosRot`、`PlayImpactSound` |
| **背包与消耗** | 6 | `SelectInvSlot`、`PutItemInInventory`、`RemoveItemFromInventory`、`DropAllItems`、`ToggleEatCreature`、`FinishEatingCreature` |
| **钓鱼专属同步** | 5 | `UpdateBaitPosAndLineLength`、`ReleaseItemFromBait`、`UpdateRodPullBack`、`ChangeBait`、`PickUpBait` |
| **战斗、弹道与爆炸** | 10 | `HitCreature`、`HitPlayer`、`AddProjectile`、`AddProjectiles`、`ProjectileHitDynamic`、`ReloadWeapon`、`SetBowCharging`、`Punch`、`MeleeAttack`、`ActivateExplosive` |
| **商店购买与升级** | 12 | `BuyItem`、`UnlockPocket`、`BuyBait`、`BuyAttachment`、`BuyBulletUpgrade`、`BuyQuiverUpgrade`、`BuySharpnessUpgrade`、`BuyWishboneUpgrade`、`BuyBoatMotor`、`BuyBoatRadar`、`SetItemSkin`、`SetBoatSkin` |
| **船只控制** | 2 | `SetDriver`、`SendBoatInput(half x, half y)` |
| **NPC、赌场与杂项** | 11 | `ClientSpokeToNpc`、`TakeItemFromNpc`、`PlaceBet`、`UpdateRoulette`、`GrillItemInLava`、`InspectTool`、`SetItemMultiplier`、`SetRadioFrequency`、`SendChatMessage`、`SendFinishGame`、`SendFinishedTutorial` |

> **高频通道分层**：位姿类（`UpdatePlayerPosRot`、`UpdateItemPosRot`、`UpdateHeldToolPosRot`、`UpdatePlayerCrouching`、`UpdateRodPullBack`、`PlayImpactSound`、`UpdateDeadPlayerResurrectPercent`）默认使用 **`Channel.Unreliable`** 降低队头阻塞与带宽占用；经济、背包、伤害、生成/销毁等状态变更全部走 **`Channel.Reliable`** 确保不丢包。


---

## 5. 动态分布式物理权威与道具/活鱼同步（`RigidbodySync`）

> 💡 **小白注释**：这一章是全文最难的部分，核心问题只有一个：**一个物体（比如一条鱼）由谁来算它的物理？**
>
> - **为什么不全交给服务器算？** 因为服务器在房主那边，你每次拿起一个道具都要等"消息来回一趟"（延迟），手感会很粘滞。
> - **于是采用"谁在操作，谁临时负责物理"**：你拿起道具，你的电脑就临时接管它的物理，手感即时；别人看到的只是你发来的位置。
> - **Kinematic 的作用**：不负责物理的人，把物体设为 Kinematic（只跟随数据走，不自己乱算），防止大家各算各的导致物体"抖动"或"瞬移"。
> - **冲突怎么办**：比如道具正被 A 拿着，服务器就锁定它的权限在 A 手上，不让 B 抢。
>
> 简单说：**模拟权（simulator）就是"这个东西现在归谁算"的那个标签。**


《How to Fish》是一个高度物理驱动的多人游戏：鱼竿挥甩、活鱼上岸后用 `HingeJoint` 铰链剧烈扑腾、道具扔在颠簸行驶的船甲板上、玩家互相传递或拾取道具。如果把所有刚体都锁死在服务端模拟，远端玩家拾取/甩竿/拖鱼时会有明显 RTT 延迟手感。

为此，游戏设计了一套**动态分布式物理权威系统（`RigidbodySync.cs`，1,023 行）**：

### 5.1 动态模拟权移交（`SyncVar<NetworkConnection> _syncedSimulator`）

每个可交互道具和活鱼（`Creature : Item`）上都挂载了 `RigidbodySync`，核心状态为：
- `SyncVar<NetworkConnection> _syncedSimulator`：记录**当前由哪一个客户端负责该刚体的本地物理模拟**；
- `SyncVar<bool> _isFloating`：记录道具是否处于静态/浮空冻结状态（例如摆在商店货架上尚未购买时保持 Kinematic）。

**工作机制**：
1. **谁交互、谁模拟**：
   - 玩家拾取、钓鱼咬钩、投掷或踢打物品时，本地立即预测接管（记录 `_predictedSimulator` 并切换刚体为非 Kinematic 实现零延迟手感），同时向服务端发送 `Server.Instance.HandOverItemSimulation(item)` 或 `SetSyncedSimulator(item, owner)`；
   - 服务端更新 `_syncedSimulator.Value` 后，FishNet 通过 `OnChange` 回调通知全员：
     - **持有模拟权的客户端**（`next.IsLocalClient == true`）：开启本地 `Rigidbody` 物理模拟（`ToggleSimulation(true)`），每个网络 Tick 将最新位姿上传至 `Server.Instance.UpdateItemPosRot(...)`；
     - **其余观测端**（`next.IsLocalClient == false`）：切换为 `isKinematic = true`（`ToggleSimulation(false)`），接收服务端广播的 `ObserverSetServerPosRot(..., ExcludeServer = true)` 做平滑插值；
   - **冲突裁决与防悬空**：如果物体正被某玩家手持（`_item.SyncedHolder != null`）或被海鸥叼走（`_item.BirdHolder != null`），服务端会在回调中强制将模拟权锁定回持有者或房主连接，防止他人抢占导致物品瞬移。

### 5.2 船上局部坐标切换（`onBoat` 标志位）

为了防止道具放在高速航行、随浪摇晃的船甲板上出现“穿船体”或“拖尾抖动”，`UpdateItemPosRot` 与 `ObserverSetServerPosRot` 均携带一个 **`bool onBoat`** 标志：
- 当物品位于船上（`onBoat == true`）时，模拟端上传的 `pos` / `rot` 会转换为**相对于船体局部坐标系**的位姿；
- 观测端收到 `onBoat == true` 后，在 `Boat.VisualBoat` 的局部坐标系下插值，再通过 `TransformPoint` 映射到世界坐标；
- 当物品离开船体（`_receivedOnBoat && !onBoat`）时，立刻重置 `_boatLastPos` / `_boatLastRot`，无缝切回世界空间插值。

### 5.3 多节鱼体铰链同步（`extraHingeAngles[]` / `extraHingeRots[]`）

游戏中的鱼类并非单一刚体，而是由头、躯干、尾鳍等多段通过 `HingeJoint` 连接的物理铰链构成。如果只同步根节点位姿，远端玩家看到的活鱼会僵直不动。

`RigidbodySync` 在 `ServerSetPosRot` / `ObserverSetServerPosRot` 中专门扩展了两个可选数组字段：
- `float[] extraHingeAngles`（单轴铰链角度数组）；
- `Quaternion[] extraHingeRots`（多轴/复杂骨骼段旋转数组）。

当模拟端同步活鱼时，会把每一节鱼身的铰链角度一并打包进 `Unreliable` 位姿包，观测端逐节插值还原活鱼在甲板上活蹦乱跳的动态外观，同时大幅节省了为每一节鱼身单独挂载 `NetworkTransform` 的带宽与对象开销。

---

## 6. 船只多体物理与零漂移同步（`Boat` & `WaterManager`）

> 💡 **小白注释**：船是这一章的难点，因为船在晃、在转，船上的人和东西也要跟着晃，还不能穿模或滑下去。
> - **双刚体（两个船）**：一个"隐藏的真船"只在房主那边算物理（负责真的漂），另一个"看得见的船"只负责显示。其他人看到的是房主发来的船的位置，平滑过渡。
> - **增量（Delta）**：每一帧算出船"移动了多少、转了多少"，然后把同样的移动量加到船上的人和货上，就像站在电梯里，电梯动，人跟着动，而不是靠"摩擦力"去拖。
> - **确定性海浪**：每台电脑都用同一个公式、同一个时间算海浪，结果一样，就不需要把海浪数据发来发去。
>
> "零漂移"的意思是：船上的人不会慢慢滑离甲板。


多人同乘一艘随海浪起伏、可加速转向的船只，是 Unity 多人物理中最容易出现“玩家被船甩下海 / 站甲板抖动 / 船体与波浪脱节”的场景。《How to Fish》通过**三项组合技术**彻底解决了这一问题：

### 6.1 服务端隐藏刚体 + 客户端视觉双刚体分离（`Boat.cs`）

`Boat.prefab` 内部拆分了两个刚体：
1. **`HiddenPhysicsRig`（服务端权威物理刚体）**：
   - 仅在房主服务端开启物理（客户端 `OnStartClient` 中设 `HiddenPhysicsRig.isKinematic = true`）；
   - 按多点浮力弹簧-阻尼公式 + 抗翻覆力矩在 `100 Hz` 物理步长下解算真实航行姿态；
   - 驾驶员客户端在 `50 Hz` `TickUpdate` 中将操作输入压缩为半精度浮点 **`Server.Instance.SendBoatInput(half x, half y)`** 上报，服务端驱动引擎推力与转向。
2. **`VisualBoat` / `VisualPhysicsRig`（视觉与承托刚体）**：
   - 服务端每个网络 Tick（50 Hz）调用 `[ObserversRpc(ExcludeServer = true)] SendSnapshot(HiddenPhysicsRig.position, HiddenPhysicsRig.rotation.eulerAngles)` 广播船体快照；
   - 房主端 `UpdateServerBoatVisuals()` 直接驱动 `VisualPhysicsRig.MovePosition / MoveRotation`；
   - 远端客户端对收到的快照做平滑插值（`_curLerpedPos` / `_curLerpedRot`），再驱动本地 `VisualBoat`。

### 6.2 帧级位姿增量注入（`GiveBoatDeltaToPlayerAndItems`）

船只移动时，游戏**不依赖 Unity 物理摩擦力**去“拖着”甲板上的玩家和物品，而是在每一帧计算船体的位移增量 `deltaPos` 和四元数旋转增量 `deltaRot`：
```csharp
Vector3 deltaPos = curPos - _lastFramePos;
Vector3 rotDiff  = GetRotDiff(curRot, _lastFrameRot);
Quaternion deltaRot = curRot * Quaternion.Inverse(_lastFrameRot);
GiveBoatDeltaToPlayerAndItems(deltaPos, rotDiff, deltaRot);
```
- **对站在船上的本地玩家**：调用 `LocalPlayerOnBoat.Movement.AddBoatPos(deltaPos, deltaEuler)`，将船的平移与绕质心旋转产生的杠杆位移直接叠加到玩家位置与朝向；
- **对船上本地模拟的刚体物品**：同步施加相同的刚体增量变换；
- **对远端其他玩家（`OtherPlayer.cs`）**：`UpdatePlayerPosRot` 同样带有 `bool onBoat` 标志，远端观测者通过 `BoatManager.Boat.VisualBoat.TransformPoint(Vector3.Lerp(_boatLastPos, _receivedPos, t))` 在船局部坐标系中平滑插值。

结果是：即使船只满速转向或被巨浪抛起，船上 8 名玩家与满船渔获都能与甲板**零滑移、零穿透**地同步运动。

### 6.3 确定性全局 Tick 海面同步（`WaterManager.cs`）

> 💡 **小白注释**："确定性"指**同样的输入，永远得到同样的输出**。大家都用同一个数学公式加同一个网络时钟算海浪，就像大家按同一本菜谱做菜，结果一样，不用互相传菜。"GPU"是显卡，"CPU"是处理器，这里服务器用 CPU 算浮力，客户端用显卡画海浪，两者公式一致所以对得上。

如果每台机器各自按本地 `Time.time` 算海浪，客户端看到的浪高和服务端浮力计算就会完全错位。

`WaterManager` 的解法是**确定性波浪公式 + FishNet 全局 Tick 驱动**：
- 在 `Server.OnStartClient()` 中订阅 `base.TimeManager.OnTick += WaterManager.OnTickUpdate`；
- 全员共享同一套双正弦波参数（来自 `Water.mat`：`Wave1 Freq=0.88, Speed=0.4, Height=0.01`；`Wave2 Freq=0.5, Speed=0.75, Height=0.02`），并将由 FishNet 全局同步时钟换算出的 `_Fake_Time` 写入 `Water.mat`；
- 服务端 CPU 浮力求值与所有客户端 GPU `WaterShader` 顶点位移使用**完全一致的数学公式与全局相位**，无需通过网络同步任何波浪网格顶点数据，实现“零带宽”的多人海浪同步。

---

## 7. 战斗弹道延迟补偿、世界流式岛屿与玩法状态同步

> 💡 **小白注释**：这一章讲三个"让多人体验更好"的小技巧：
> - **子弹为什么不联网同步每颗**：子弹太多，每颗都发消息会卡。所以只发"从哪里、往哪飞、什么时候发的"几个数字，其他人自己算出子弹轨迹。
> - **延迟补偿（追赶）**：收到消息时，子弹其实已经飞了一段时间（延迟造成的）。代码会根据"发出时的网络节拍"算出差了几拍，让子弹直接快进到应该在的位置，所有人看到的子弹位置才对得上。
> - **流式岛屿**：世界很大，但不一次全部加载，只加载当前所在的岛。"Additive（叠加加载）"就是在原场景上再加一个场景，离开就卸掉，省内存。
> - **状态同步**：钱、背包、NPC 对话、赌场结果等，都由服务器改，然后通知所有人。


### 7.1 弹道本地预测 + 远端 Tick 追赶补偿（`ProjectileManager.cs`）

游戏内枪械、弓箭与霰弹枪的多人弹道并没有把每颗子弹做成 `NetworkObject`（避免高频 Spawn/Despawn 带来的 GC 与带宽风暴），而是采用 **GPU Instancing 批量渲染 + 轻量级参数 RPC + Tick 追赶延迟补偿**：

1. **发射端（本地零延迟预测）**：
   - 开火瞬间立即在本地生成子弹并分配局部 `uint id`，零延迟渲染弹道并做本地命中检测；
   - 同时携带当前网络时钟 `uint tick = InstanceFinder.TimeManager.Tick`、起点 `pos`、速度 `vel`（霰弹枪为 `Vector3[] velocities`）调用 `Server.Instance.AddProjectile / AddProjectiles`。
2. **远端接收端（Tick 差值追赶模拟）**：
   - 服务端通过 `[ObserversRpc]` 广播 `ObserverAddProjectile(s)`；
   - 发射者自身（`owner.IsOwner`）直接忽略回环；
   - 其余远端客户端计算时间差：
     ```csharp
     uint tickDiff = InstanceFinder.TimeManager.Tick - tick;
     uint catchUpPhysicsSteps = (uint)(tickDiff * GameInfo.TickMulti);
     ```
     在生成远端弹道时，立即按 `catchUpPhysicsSteps` 向前快进追赶模拟，使子弹在所有玩家屏幕上的空间位置几乎完全对齐。
3. **动态命中销毁**：
   - 当子弹命中动态生物或玩家时，由命中判定端上报 `Server.Instance.ProjectileHitDynamic(netCon, id)`，服务端通过 `ObserverProjectileHitDynamic` 通知全员提前销毁对应 `id` 的弹道，避免子弹穿透目标继续飞行的穿帮现象。

### 7.2 单活跃岛屿 Additive 流式同步（`OnlineIslandManager.cs`）

世界由常驻主场景 `Game.unity` + 5 座主岛（`Island1~5`）+ 5 座随机公海小岛（`Mini1~5`）+ `DevIsland` 组成，但客户端**不会同时加载所有岛屿**，而是由 `OnlineIslandManager` 通过 4 个 `SyncVar` 驱动全员同步流式切换：

- `SyncVar<byte> _curIsland`：当前主岛编号；
- `SyncVar<byte> _maxIslandUnlocked`：全队已解锁最高主岛进度；
- `SyncVar<byte> _activeIsland`：当前处于激活加载状态的岛屿（含随机小岛）；
- `SyncVar<Vector2> _miniPos`：随机公海小岛的动态生成坐标。

当全体玩家乘船驶离当前岛屿超过 `250 m` 且处于公海区域时，服务端在航向前方 `300 m`（`±30°` 随机扇区）生成随机小岛坐标并写入 `_miniPos` 与 `_activeIsland`，所有客户端通过 `OnChange` 回调自动执行 `SceneManager.LoadSceneAsync(islandId + 1, LoadSceneMode.Additive)` 并卸载旧岛屿，确保内存占用恒定且全员所见世界完全一致。

### 7.3 经济、背包、NPC、Boss 与赌场状态同步

| 业务子系统 | 权威方 | 同步方式 | 说明 |
| --- | --- | --- | --- |
| **共享经济** (`MoneyManager`) | Server | `SyncVar` (Money/Euro) + `ObserversRpc` | 全队共享美元与欧元钱包；商店购买统一走 `Server.BuyItem` 扣款与发物 |
| **玩家背包** (`PlayerInventory`) | Server | 4 `SyncVar` + 1 `SyncList` + 1 `SyncDictionary` | 槽位物品、口袋解锁数、当前手持槽与鱼饵实时同步给所有客户端 |
| **玩家外观** (`PlayerSkin`) | Server | 13 `SyncVar` | 进房 `SpawnPlayer` 时由客户端提交本地捏脸配置，服务端通过 SyncVar 分发 |
| **NPC 与任务** (`NPCManager`) | Server | 2 `SyncVar` + 1 `SyncDictionary` + 2 `ORPC` | 烤炉解锁、终局 Boss 击杀、对话进度与任务奖励发放在服务端统一推进 |
| **赌场轮盘/老虎机** (`CasinoManager` / `SlotMachineManager`) | Server | 1 `SyncVar` + 5 `ORPC` | 押注（红/黑 2x、绿 35x）、轮盘滚球状态与中奖结果全服广播 |
| **Boss 战** (`BossManager` / `CrabArms`) | Server | 3 `SyncVar` + 2 `ORPC` | Boss 血量/阶段切换与特殊攻击动画广播 |
| **聊天系统** (`OnlineChatManager`) | Server | `Server.SendChatMessage` → `ORPC` | 服务端二次校验发送者 SteamID 后广播，客户端拼接富文本 `<noparse>` 防标签注入 |


---

## 8. 内嵌实时空间语音系统（MetaVoiceChat）

> 💡 **小白注释**：语音就是"把你的声音变成数字包，发给朋友，朋友那边再还原成声音"。本章的流程可以看作一条流水线：
> 1. **采集**：麦克风录音。
> 2. **降噪（RNNoise）**：去掉键盘声、风扇声。
> 3. **压缩（Opus）**：把声音压小，省流量。这一步是"Opus 编码"。
> 4. **发送**：用"不可靠通道"发出（说话宁可丢一点，也不能卡）。
> 5. **接收 + 解码 + 抖动缓冲（NetEq）**：网络包到达时间不均，先攒一小段再播，避免断断续续。
> 6. **空间音效**：声音从角色的"嘴"发出，离得远就小声，离得近就大声。
>
> 文中提到的"Unreliable"就是 `不可靠通道`；"P/Invoke"是 C# 调用 C 语言写的 DLL 的方式，你可以忽略。

游戏没有接入第三方语音 SaaS（如 Vivox / Photon Voice），而是直接在 FishNet 连接之上复用了一套完整的近距离 3D 空间语音管线（`MetaVoiceChat` 命名空间），所有语音数据均随游戏连接经 Steam Relay 传输，无需额外服务器成本。

### 8.1 端到端语音数据流

```mermaid
flowchart LR
    MIC["VcMic\n(Unity Microphone 采集)"] --> GAIN["AudioGainFilter &\nAudioInputTypeFilter\n(按键说话/自由麦/静音)"]
    GAIN --> RNN["RnnoiseVcInputFilter\n(rnnoise.dll 480样本帧 AI降噪)"]
    RNN --> OPUS_E["VcEncoder\n(Concentus 纯托管 Opus 编码)"]
    OPUS_E --> FN_TX["FishNetNetProvider.RelayFrame\n(FixedLengthArrayPool 零GC打包)"]
    FN_TX -->|Unreliable ServerRpc| SV["Host Server"]
    SV -->|Unreliable ObserversRpc\nExcludeOwner=true| FN_RX["远端 FishNetNetProvider\nObsReceiveFrame"]
    FN_RX --> OPUS_D["VcDecoder\n(Concentus Opus 解码)"]
    OPUS_D --> NETEQ["OnAudioFilterReadVcOutput\n(meta_voice_chat_neteq.dll\nWebRTC NetEq 抖动缓冲)"]
    NETEQ --> SPATIAL["Unity 3D AudioSource\n(挂载于角色嘴部 PlayerMouth)"]
```

### 8.2 关键工程细节

1. **严格按传输层 MTU 计算分包上限**（`FishNetNetProvider.Initialize`）：
   ```csharp
   int maxBytes = networkManager.TransportManager.GetLowestMTU() - 13 - 4 - 8 - 1 - 2;
   ```
   扣除 FishNet RPC 头与 `FishNetFrame` 头部（`index` 4B + `timestamp` 8B + 标记位与长度共 28 字节），确保每个语音帧都不会触发底层分片重传。
2. **零 GC 内存池与 Unreliable 通道**：
   - 发送端使用 `FixedLengthArrayPool<byte>.Rent / Return` 复用编码缓冲区；
   - 房主说话直接走 `ObsReceiveFrame(frame, Channel.Unreliable)`，客机说话走 `[ServerRpc] ServerRelayFrame` → `[ObserversRpc(ExcludeOwner = true)] ObsReceiveFrame` 转发；
   - `Channel.Unreliable` 保证丢包不阻塞后续语音帧，交由接收端 **WebRTC NetEq**（`meta_voice_chat_neteq.dll`，5 个 Cdecl P/Invoke：`create_neteq` / `free_neteq` / `insert_packet` / `get_audio` / `current_buffer_size_ms`）在音频线程 `OnAudioFilterRead` 中以 10 ms 粒度做自适应抖动缓冲与丢包隐藏（PLC）。
3. **跨平台原生依赖注意**：
   - `Concentus`（Opus 编解码）为 100% 纯托管 C# 跨平台可用；
   - `rnnoise.dll` 与 `meta_voice_chat_neteq.dll` 在原 Windows 包中仅提供了 Windows x64 版本，在 macOS/Linux 移植时需对 `RnnoiseVcInputFilter` 做异常降级直通，并将 `OnAudioFilterReadVcOutput.IsNativeNetEqSupportedPlatform()` 限定为 Windows 平台（或改用自带的纯 C# `VcAudioSourceOutput`）。

---

## 9. 联机存档持久化、安全边界与架构评估

> 💡 **小白注释**：
> - **存档归房主**：存档文件由**房主电脑**统一保存，按房主的 Steam ID 分文件夹。所以存的是"房主的这个世界"，其他人想继续玩，需要回到这位房主的房间里。
> - **个人存档**：每位玩家的背包按 Steam ID 单独记，下次进同一个房间会自动恢复。
> - **原子写（.tmp / .backup）**：先写临时文件，写完再替换正式文件，防止存到一半断电导致存档损坏。
> - **安全边界**：这里的"信任客户端"意思是服务器相信客户端上报的数据（比如伤害值），没有重新计算。对和朋友玩的游戏问题不大；但如果要做成陌生人能玩的竞技游戏，就必须把关键计算全部放回服务器，否则容易被修改数据作弊。


### 9.1 多人存档隔离与持久化机制（`SaveManager` & `SaveSystem`）

- **按房主 SteamID 隔离目录**：`SaveSystem.Init()` 将存档根目录定为 `Application.persistentDataPath/Saves/<HostSteamID>/`，每个房间一个独立 `.txt` JSON 文件（含 `.backup` 与 `.tmp` 原子写保护）。
- **房主统一落盘全队数据**：
  - `SaveManager.SaveServer()` 在服务端定时自动保存、返回主菜单或停服（`Server.OnStopServer()`）时执行；
  - 持久化内容涵盖：共享资金（`Money` / `Euro`）、当前与解锁岛屿进度、船只解锁/引擎/雷达/皮肤、烤炉/终局 Boss 进度、世界地上残留物品坐标（`WorldItems`）、以及**每位参战玩家的独立存档槽**（按 `player.SteamID` 索引保存各自的背包物品与生命/状态）。
  - 好友下次重新加入房主的同一个房间时，`Server.SpawnPlayer` 会根据其 `SteamID` 自动恢复其上次下线时的背包与装备。

### 9.2 安全与防作弊边界分析

结合 REA 静态审查与源码分析，该游戏作为 **好友合作向（Co-op）Listen Server** 游戏，安全策略具有鲜明特征：
- **已有的防护**：
  - 连接准入层通过 `SteamLobbyAuthenticator` 核验连接地址是否为当前 Steam 大厅成员；
  - 关键入口（`Server.SpawnPlayer`、`Server.SendChatMessage`）再次从服务端读取 `NetworkConnection.GetAddress()` 校验大厅成员身份，防止未授权玩家伪造 SteamID；
  - 聊天文本使用 `<noparse>` 包裹防止 TMP 富文本注入；
  - 大厅退出/被踢事件实时联动踢出 FishNet 连接。
- **合作游戏的信任取舍（客户端信任面较宽）**：
  - `Server.cs` 全部 60 个 `[ServerRpc]` 均标记 `RequireOwnership = false`，且多项操作（如 `HitCreature` 伤害值、`SetItemMultiplier` 击杀倍率、`BuyItem`、以及 `RigidbodySync` 刚体位置）偏向**信任客户端上报或仅做轻量校验**，没有服务端反作弊重算；
  - 这在 8 人好友合作钓鱼游戏中是极佳的性价比权衡（极大降低了代码复杂度与操作延迟），但若将其架构复用于公开匹配/竞技 PvP 项目，则必须把伤害判定、倍率计算、经济扣款、物品交互权限与移动速度校验收归服务端严格验证。

### 9.3 架构亮点总结与源码索引

#### 值得借鉴的 5 大工程亮点
1. **单人与联机 100% 同构**：借助 FishNet `Multipass`（`FishySteamworks` + `UnityTransport`），单机直接跑 `localhost` 环回 Host，彻底消灭“单人正常、联机全崩”的双套代码分叉。
2. **60 个 `[ServerRpc]` 集中网关 + 单体 `Server.prefab`**：所有上行行为入口收口在 `Server.cs`，排查调用链极快；20 个全局管理器随单个 `Server.prefab` 原子生成，启动依赖清晰。
3. **动态分布式物理权威（`RigidbodySync`）**：兼顾了多人交互的零延迟本地物理手感、船上局部坐标防穿模、以及活鱼多节 `HingeJoint` 轻量化同步。
4. **船只双刚体 + 帧级增量传递 + 确定性 Tick 海面**：用极低带宽彻底解决了多人航海载具抖动、玩家穿船与海浪不同步三大顽疾。
5. **无服务器全自包含方案**：P2P 走 Steam Relay，语音走 FishNet Unreliable + Opus + NetEq，联机运营零后端服务器成本。

#### 核心源码文件快速索引（位于 `re_HTF/Assets/Scripts/Assembly-CSharp/`）

| 文件 | 关键职责 |
| --- | --- |
| `ConnectionManager.cs` | FishNet `Multipass` 线上/离线传输切换、断线回退主菜单 |
| `SteamManager.cs` | Steam Lobby 创建/加入/版本校验/Relay 状态/成员变动踢人 |
| `SteamLobbyAuthenticator.cs` | FishNet 连接准入鉴权（10 秒大厅成员校验） |
| `Client.cs` | 房主 Spawn `Server.prefab`、客户端等待岛屿就绪后请求 `SpawnPlayer` |
| `Server.cs` | 60 个 `[ServerRpc]` 集中式服务端裁决网关 |
| `RigidbodySync.cs` | 动态物理权威 `_syncedSimulator` 移交、`onBoat` 局部坐标、鱼体铰链同步 |
| `Boat.cs` / `BoatManager.cs` | 服务端 `HiddenPhysicsRig`、50 Hz `SendSnapshot`、甲板增量传递 |
| `WaterManager.cs` | FishNet 全局 Tick 驱动确定性 3×3 无限海面 |
| `Player.cs` / `OtherPlayer.cs` | 本地/远端玩家状态分化、船上插值与外观/背包/血量同步 |
| `ProjectileManager.cs` | 弹道本地预测、远端 Tick 追赶延迟补偿、GPU Instancing 渲染 |
| `OnlineIslandManager.cs` | 单活跃岛屿 Additive 流式切换与公海随机小岛同步 |
| `SaveManager.cs` / `SaveSystem.cs` | 按房主 SteamID 隔离的多人世界与玩家独立存档持久化 |
| `MetaVoiceChat/NetProviders/FishNet/FishNetNetProvider.cs` | FishNet Unreliable 语音帧中继与 MTU 分包计算 |
| `MetaVoiceChat/Output/OnAudioFilterReadVcOutput/OnAudioFilterReadVcOutput.cs` | WebRTC NetEq 抖动缓冲与空间音频输出 |
