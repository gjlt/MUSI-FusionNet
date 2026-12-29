# 多源泛在感知与多尺度物联融合组网技术研究

多源泛在感知与多尺度物联融合组网技术研究的工程实现仓库，包含两个子系统：

## 一、TRLIB_ISR —— C++ 高性能网络通信基础库

自研的事件驱动网络库，为上层业务提供跨平台（Windows/Linux）的通信底座：

- **I/O 多路复用**：EpollPoller / SelectPoller 双后端 Poller 抽象，自动适配平台
- **事件调度**：EventScheduler / Event / Timer，支持定时器与延迟任务
- **并发设施**：ThreadPool / Thread 封装、线程安全的日志组件（Log）
- **Socket 封装**：SocketsOps 统一处理套接字生命周期

## 二、Ship9001_SAP —— 船舶多协议数据采集与通信管理系统

基于 TRLIB_ISR 构建的船舶应用平台，整合多种通信方式与设备驱动：

- **设备驱动**：GPS、LoRa、蓝牙、4G（Cell4G）、ESP8266 WiFi、USB 控制
- **通信协议**：Modbus RTU/TCP
- **系统模块**：数据管理、软件看门狗、线程接收管理、通信管理

> 📄 **详细说明文档（环境要求 / 快速开始 / 项目结构）见 [Ship9001_SAP/README.md](./Ship9001_SAP/README.md)**

## 系统架构

```
┌─────────────────────────────────────────────────┐
│ Ship9001_SAP  船舶多协议数据采集与通信管理        │
│  设备驱动: GPS / LoRa / 蓝牙 / 4G / ESP8266 / USB │
│  协议: Modbus RTU/TCP   系统: 看门狗/线程接收/注册 │
├─────────────────────────────────────────────────┤
│ TRLIB_ISR  事件驱动网络通信基础库                  │
│  Poller(epoll/select) → EventScheduler → Timer   │
│  ThreadPool / Thread / Log / SocketsOps          │
└─────────────────────────────────────────────────┘
```

## SAP 与 ISR 通信协议

SAP 与 ISR 使用项目自定义的文本协议。报文以 `$` 开始，以 `@` 结束，两个字符的包编号位于报文第 2、3 个字符位置，例如：

```text
$01...包内容...@
$03...包内容...@
$06...包内容...@
```

报文中的包编号由下面的表达式读取：

```cpp
std::string messType = mMess.substr(1, 2);
```

项目中的主要包编号及含义如下：

| 包编号 | 含义 | 主要发送方向 |
|---|---|---|
| `01` | 接入设备注册请求 | SAP → ISR |
| `02` | 接入设备注册确认 | SAP → ISR |
| `03` | 数据采集请求 | ISR → SAP |
| `04` | 数据上传确认 | 接收方 → SAP |
| `05` | 传感器参数变更执行确认；项目中也用于 ISR 向服务器注册 SAP | SAP/ISR → 上级 |
| `06` | 传感器参数变更命令下发；项目中主要作为传感器数据上传包 | SAP → ISR，ISR → 服务器 |
| `07` | 接入设备 ID 变更执行确认 | SAP → ISR/服务器 |
| `08` | 接入设备 ID 变更命令下发 | ISR/服务器 → SAP |
| `09` | 监测终端重置执行确认 | SAP → ISR |
| `10` | 监测终端重置命令下发；项目中也用于服务器下发时间戳 | ISR/服务器 → SAP |
| `11` | 接入设备重启执行确认 | SAP → ISR |
| `12` | 接入设备重启命令下发 | ISR/服务器 → SAP |
| `13` | 通信密钥更新执行确认 | SAP → ISR |
| `14` | 通信密钥更新命令下发 | ISR/服务器 → SAP |
| `15` | 请求通信密钥 | SAP → ISR |
| `16` | 下发通信密钥 | ISR → SAP |
| `17` | 网关参数下发；下发 ISR MAC、网络 ID 等信息 | ISR → SAP |
| `18` | 接入设备退网 | SAP → ISR |
| `19` | 网关设备退网 | ISR → 上级 |
| `20` | 时间戳下发和时间同步 | ISR/服务器 → SAP |
| `21` | 离线缓存数据；ISR 收到后转换为 `06` 包再转发 | 缓存模块/SAP → ISR |
| `22` | ISR 网关心跳包 | ISR → 服务器 |
| `EF` | 接入设备心跳包 | SAP → ISR |
| `FF` | 网关设备心跳包或设备退网通知 | ISR/网关 → 上级 |

> 注意：部分包编号在头文件注释和实际业务代码中的用途不完全一致。例如 `05` 在 ISR 中实际用于 SAP 注册，`06` 在 ISR 中主要用于传感器数据转发，`10` 在 ISR 中还用于接收服务器时间戳。协议行为应以发送、接收和解析代码实现为准。

### 角色定义

| 名称 | 主要位置 | 作用 |
|---|---|---|
| SAP | i.MX6ULL 等船载 Linux 设备 | 采集 GPS、Modbus 传感器、4G、WiFi、LoRa 等设备数据 |
| ISR | 局域网通信网关 | 接收并管理 SAP，转发数据，下发采集命令，缓存离线数据 |
| 远程服务器 | 云端或实验室服务器 | 保存数据，处理业务，向 ISR 下发控制和时间信息 |

```text
传感器 / GPS / LoRa / 蓝牙 / 4G / WiFi
                    │
                    ▼
              Ship9001_SAP
          用户态采集与通信应用
                    │
                    ▼ TCP
                 TRLIB_ISR
          网关、注册、转发和缓存
                    │
                    ▼ TCP
               远程服务器
          数据保存、分析和平台展示
```

### 首次接入和数据上传流程

```text
SAP 发送 01
    // SAP申请接入网络，并提供 MAC、GPS、CPU、内存等信息
    ↓
ISR 发送 17
    // ISR确认收到注册请求，并下发网关 MAC、网络 ID、设备 ID 等参数
    ↓
SAP 发送 02
    // SAP确认已经收到并保存 17 包中的网关参数
    ↓
ISR 发送 05 给服务器
    // ISR向服务器登记 SAP，并提供设备状态和网络信息
    ↓
ISR 发送 20 给 SAP
    // ISR向 SAP下发时间戳，用于时间同步
    ↓
ISR 发送 03 给 SAP
    // ISR周期性请求 SAP采集传感器和其他设备数据
    ↓
SAP 发送 06 给 ISR
    // SAP上传传感器、GPS、Modbus 等采集数据
    ↓
ISR 转发 06 给服务器
    // ISR把数据转发到远程服务器
    // 服务器离线时保存到本地，并在恢复后重传
```

#### 01：SAP 注册请求

SAP 启动通信线程后向 ISR发送 `01` 包。包中通常包含：

- SAP 的设备 MAC
- 当前网络 ID
- 设备 ID
- 通信状态
- GPS 经纬度
- CPU 占用率
- 内存占用率

ISR 接收该包后：

- 检查 `$` 和 `@` 是否完整。
- 使用固定字符偏移提取 SAP MAC。
- 保存 GPS、CPU、内存和通信端口等信息。
- 将 SAP加入 `mSAPMacMap`。
- 调用 `handle17Mess()` 向 SAP发送网关参数。

#### 17：ISR 下发网关参数

ISR 向 SAP发送 `17` 包，内容包括：

- SAP MAC，确保参数只发送给对应设备。
- ISR MAC。
- ISR 所在网络 ID。
- 已分配给 SAP 的设备 ID。

SAP 收到后保存：

```text
Isr_mac
id
net_id
```

这些参数后续会用于 `02`、`03`、`06` 等包。

#### 02：SAP 确认注册

SAP 收到并保存 `17` 包中的信息后发送 `02` 包。

ISR 收到 `02` 包后：

- 发送 `05` 包向远程服务器注册 SAP。
- 发送 `20` 包向 SAP同步时间。
- 为该 SAP创建周期发送 `03` 的定时器。

#### 05：向服务器注册 SAP

项目中的 `05` 包用于 ISR向远程服务器注册 SAP。包中包含：

- ISR MAC。
- SAP MAC。
- SAP GPS。
- SAP CPU 状态。
- SAP 内存状态。
- SAP 通信方式。
- SAP通信端口。

服务器据此保存或更新设备的网络信息。

#### 20：时间同步

`20` 包由 ISR向 SAP下发时间戳。

SAP 收到时间戳后：

- 设置或记录系统时间。
- 后续采集数据使用统一时间基准。

#### 03：请求采集数据

ISR 每隔约 8 秒向已注册的 SAP发送一次 `03` 包。

报文的作用是：

```text
ISR：请采集一次传感器数据
SAP：收到，开始读取传感器和 GPS
```

SAP 收到 `03` 包后会唤醒传感器采集线程。

#### 06：上传传感器数据

SAP采集到 GPS、Modbus 传感器和系统状态后，将数据组装成 `06` 包发送给 ISR。

典型数据包括：

- GPS 经纬度。
- 温度、湿度或水质参数。
- CPU 占用率。
- 通信状态。
- 时间戳。

ISR收到 `06` 包后：

- 判断远程服务器是否连接。
- 在线时直接转发到服务器。
- 离线时写入本地离线缓存文件。

网络恢复后，ISR读取离线数据并继续向服务器发送。

### 控制和参数流程

```text
08 / 12 / 14 / 16
    // 服务器或 ISR向 SAP下发参数、重启、密钥等控制命令
    ↓
SAP 执行控制操作
    ↓
07 / 11 / 13
    // SAP向 ISR或服务器反馈执行确认
```

### 心跳、退网和离线数据流程

```text
EF
    // SAP定时报告自身在线状态
    SAP → ISR

22
    // ISR定时报告网关在线状态
    ISR → 服务器

FF
    // 网关设备心跳或退网通知
    ISR → 上级

21
    // 离线缓存数据包
    缓存模块/SAP → ISR
    // ISR将其中的数据转换为 06 包后转发给服务器

18
    // SAP主动退网或断开注册
    SAP → ISR

19
    // ISR或网关主动退出网络
    ISR → 上级
```

### ISR 完整运行框架

```text
main.cpp
  │
  ├── 创建 EPOLL 或 SELECT 事件调度器
  ├── 创建线程池
  ├── 创建 WiFi、LAN监听 Socket
  ├── 创建远程服务器连接
  └── 启动 ISRServer
       │
       ├── Device
       │    保存 WiFi、LAN、LoRa、蓝牙和本机状态
       │
       ├── TRServer
       │    保存远程服务器连接和断线服务器地址
       │
       ├── ISRConnection
       │    保存每个 SAP 或服务器 Socket 的状态
       │
       └── ISRServer
            保存设备映射、处理协议和定时任务
                 │
                 ├── 接收并解析协议包
                 ├── 管理 SAP 注册
                 ├── 周期下发 03 采集请求
                 ├── 转发 06 数据包
                 ├── 缓存断网数据
                 ├── 重连远程服务器
                 └── 发送 20、22、EF 等状态或时间包
```

主要运行顺序：

```text
数据到达 Socket
  ↓
EPOLL 检测到可读事件
  ↓
TcpConnection读取数据
  ↓
ISRConnection识别包编号
  ↓
调用 ISRServer 对应的 handleXXMess()
  ↓
执行注册、采集、转发、心跳或时间同步
```

## 环境要求

- Ubuntu ≥ 20.04 LTS / Linux 发行版
- CMake ≥ 3.15，GCC/G++ ≥ 9.1
- libmodbus ≥ 3.0.0（Ship9001_SAP）

## 快速开始（TRLIB_ISR）

```bash
cmake -S TRLIB_ISR -B TRLIB_ISR/build
cmake --build TRLIB_ISR/build -j
./TRLIB_ISR/build/trlib_isr
```

Windows 下也可打开 `TRLIB_ISR/TRLIB_ISR.sln` 用 Visual Studio 构建。

## 快速开始（Ship9001_SAP）

```bash
cd Ship9001_SAP
cmake -S . -B build
cmake --build build -j
./build/modbus_9001
```

> 仓库自带的 libmodbus 预编译库为 32 位 ARM 版本，供交叉编译使用；
> 在 x86_64 本机编译请先 `sudo apt install libmodbus-dev`，CMake 会优先链接系统库。
> 部分功能需要串口/USB 等硬件权限，可能需要 `sudo` 运行。

## 目录结构

```
├── TRLIB_ISR/               # C++ 网络通信主工程（Visual Studio 解决方案）
│   ├── Base/                #     网络基础库（Poller/线程池/事件调度）
│   ├── Driver/              #     设备驱动层
│   ├── App/                 #     应用层源码（TRLIB_ISR.vcxproj）
│   └── TRLIB_ISR.sln        #     解决方案文件
├── Ship9001_SAP/            # 船舶数据采集系统（含完整说明文档）
└── README.md
```
