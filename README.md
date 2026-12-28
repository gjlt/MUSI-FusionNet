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
