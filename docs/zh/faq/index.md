---
id: "faq"
title: "常见问题与排查顺序"
description: "从串口、启动、配网、绑定和音频症状定位问题，保留有用的日志。"
status: "review"
reviewedAt: "2026-12-31"
reviewNote: "问题路径已按 v2.8.1（5575c3dc）和当前 Console 实现更新；具体故障解决结果仍需设备与社区反馈确认。"
---

# 常见问题与排查顺序

每次只改变一个条件，先确认问题发生在哪一步，再修改配置。反复刷不同板型固件，往往会把一个问题变成多个问题。

<a name="scope"></a>

## 先定位问题 {#scope}

| 卡在哪一步 | 从这里开始 |
| --- | --- |
| 电脑找不到设备或烧录失败 | [串口与烧录](#serial) |
| 烧录完成但不开机、反复重启 | [启动与供电](#boot) |
| 找不到热点、无法联网 | [配网与网络](#network) |
| 有设备码但绑定不了 | [账号与设备归属](#account) |
| 无声音、听不见我、无法唤醒 | [音频与唤醒](#audio) |
| 黑屏、花屏、显示不全 | [显示问题](#display) |
| 本地编译报错 | [开发环境](#build) |
| MCP 工具没有出现或调用失败 | [MCP 排查](#mcp) |

<a name="serial"></a>

## 串口与烧录 {#serial}

**没有串口**：先换一条确定能传数据的线，直接连接电脑，插拔观察设备列表；按板卡说明确认 USB-UART/原生 USB 和驱动。再尝试[手动下载模式](../firmware/flashing.md#download-mode)。

**有端口但无法连接**：关闭 IDE 监视器、串口工具和其他烧录页，重新进入下载模式。不要同时让两个工具占用同一个端口。

**浏览器无连接按钮或提示不支持**：使用桌面 Chrome/Edge 与 HTTPS；普通网页能打开，不等于具备 Web Serial。也可用[离线烧录](../firmware/flashing.md#offline)。

<a name="boot"></a>

## 启动与供电 {#boot}

1. 断电检查电源、相邻排针短接和扬声器输出；不通过反接来判断故障。
2. 使用可靠 USB 电源和短线，先断开新增的电池/4G 等扩展恢复基础方案。
3. 查看启动日志，记录版本、芯片、Flash/PSRAM 初始化及第一条错误。
4. 如果只在播放或联网时重启，先检查供电、音量与负载；日志出现 brownout 时尤其如此。
5. 如果 PSRAM、分区或显示驱动初始化失败，对照[固件选择](../firmware/downloads.md#identify)核对硬件。

日志采集可使用本地开发环境的 `idf.py -p <端口> monitor`，或串口工具。本文基础板通常使用 115200 波特率；其他板型按其说明。启动监视前释放烧录端口，分享日志前遮盖 Wi-Fi 密码、令牌和个人标识。

<a name="network"></a>

## 配网与网络 {#network}

**找不到 Xiaozhi 热点**：先核对固件是否选择 BluFi 或其他网络方案，再确认进入配网。不能仅凭找不到热点就判定天线损坏，更不要缠线、触碰天线来“增强信号”。

**连上设备热点但网页打不开**：确认手机仍连着设备热点，直接输入 `http://192.168.4.1`，检查自动切网、VPN/代理。详细步骤见[热点配网](../getting-started/wifi-and-binding.md#hotspot)。

**Wi-Fi 连上但设备不能对话**：联网不等于能访问 OTA/对话服务。检查路由器互联网、DNS 和是否存在网页认证；可换可直接联网的 2.4GHz 手机热点对照测试。

**更换网络**：按具体板型的重新配网操作进入配置，不预设所有版本都只保存一个网络，也不把一次全片擦除作为默认解决方法。

<a name="account"></a>

## 账号与设备归属 {#account}

| 问题 | 先做什么 |
| --- | --- |
| 收不到短信 | 确认区号、现有账号和页面提示；国际新账号按页面引导使用 Google |
| 验证码不正确 | 分清短信码与设备六位码，使用设备此刻显示的新码 |
| 设备已绑定 | 联系原持有人[自主解绑](./account-and-binding.md#unbind)；无法联系时按[邮件申请解绑](./account-and-binding.md#ownership)操作，附设备信息 |
| 添加到已有智能体失败 | 读取当前设备类型/数量限制提示，确认自己的操作入口和账号 |

不要在公开 Issue 中发布设备验证码、完整 MAC、账号手机号或身份证明。无法联系原持有人时，按[申请步骤](./account-and-binding.md#ownership)提交；多台设备可使用[批量申请表](./account-and-binding.md#batch)。重刷不会清除服务器归属。

<a name="audio"></a>

## 音频与唤醒 {#audio}

- **有提示音，但听不见我**：先用按键发起对话，核对麦克风电源、数据方向、L/R 和拾音孔；基础方案见[麦克风接线](../hardware/breadboard-esp32-s3.md#microphone)。
- **识别到问题，但扬声器无声**：核对音量、功放使能、DIN/BCLK/LRC 和负载。不要把扬声器端改接共地耳机；见[音频输出](../hardware/audio-output.md)。
- **按键可对话但唤醒不了**：检查固件是否关闭唤醒、所选模型与芯片/内存是否匹配。C3 与 S3 可用模型不同，不能笼统断言所有 C3 都不支持唤醒。
- **想改唤醒词**：先看[在线编译](../firmware/online-builder.md#configure)提供的兼容值（含 XiaozhiWake `xzwake_small` / `xzwake_tiny` 与预置 WakeNet）；选择 XiaozhiWake 搭配 BundleFS v3 / NVS `xiaozhi_wake/config` 可免重编改词，其余路径受芯片、PSRAM 与配置条件限制。
- **开了 AEC 仍有回声**：确认音频参考信号、声学结构与支持的硬件路径，并检查高音量下麦克风或参考通道是否出现增益削波。编译开关不能代替电路与声学设计，参照[音频处理与 AEC](../development/audio-and-aec.md)及[固件音频配置](https://github.com/78/xiaozhi-esp32/blob/5575c3dcd40fa311b4149ad52e4729f7664e4c84/main/Kconfig.projbuild)。

BluFi 是 Wi-Fi 配网能力，不能由此推断可以连接蓝牙耳机。

### 想修改角色、声音或识别说话人

- 更换助手名字、对话音色或语言模型：按[控制台设置步骤](../console/index.md#role-and-voice)修改并保存，再开始新对话。
- 让智能体识别家人或其他说话人：按[声纹识别步骤](../console/index.md#speaker-recognition)选录音、填写名字与描述。
- 换离线唤醒词：看[唤醒词配置](../development/wake-words.md)。修改角色名不会改变唤醒词。

<a name="display"></a>

## 显示问题 {#display}

黑屏时按“型号/驱动 → 供电 → I2C/SPI 引脚 → 地址/分辨率 → 固件变体”核对。SSD1306 128×32、128×64、SH1106 和 SPI LCD 不是同一个配置。

有声音但无显示时，先保存日志，不直接判定主控损坏。板载 RGB 在不同硬件修订中管脚也可能不同，不能用一种颜色作为全平台错误码。

<a name="build"></a>

## 开发环境 {#build}

本页适用小智固件 v2.8.1：最低 ESP-IDF 6.0.1，建议 `release/v6.1` 分支。不要混用 IDF 5.x 的环境、旧 `sdkconfig` 和新源码。切换 SDK 后按[本地构建](../development/build-firmware.md)清理并重新配置。

Windows 出现 Ninja `CreateProcess` 命令行过长错误时，查看构建指南中的 response file 处理；不要把关闭安全软件作为通用步骤。

<a name="mcp"></a>

## MCP 工具 {#mcp}

按“本地工具能启动 → 桥接连上端点 → 控制台发现工具 → 对话实际调用”逐段核验。端点所属智能体、进程退出、标准输出混入日志都会影响接入，详见[MCP 快速开始](../mcp/quickstart.md#troubleshooting)。

串口采集的完整步骤见[获取串口日志](./serial-logs.md)，账号归属问题见[登录与解绑](./account-and-binding.md)。

<a name="verify"></a>

## 反馈前记录这些信息 {#verify}

提供页面地址、实际步骤、预期/实际结果、芯片与板型变体、固件版本、供电方式和经过遮盖的错误日志。接线问题附断电状态下能辨认丝印的照片。

<a name="next"></a>

## 下一步 {#next}

回到[快速开始](../getting-started/index.md)重走对应环节。仍无法定位时，使用页面下方的“反馈文档问题”，说明哪一步不能复现。
