---
id: "audio-and-aec"
title: "音频处理与回声消除 AEC"
description: "分清设备端、服务端和参考信号，再验证实际对话效果。"
status: "review"
reviewedAt: "2026-12-31"
reviewNote: "已对照固件 v2.8.1（5575c3dc）及 78/xiaozhi-aec 实现更新，并在嘉立创实战派 S3、ESP-BOX-3 与 ESP-VoCat 实机验证；其他板型的声学与增益校准仍需社区复现。"
sourceArticles: ["DOC-21"]
---

# 音频处理与回声消除 AEC

AEC 用来降低设备播放的声音被麦克风再次拾取的影响。是否有效取决于信号路径、参考音频、声学结构与固件/服务支持，不只是一个勾选框。

从固件 **v2.8.1** 起，设备端 AEC 已由开源组件 [78/xiaozhi-aec](https://github.com/78/xiaozhi-aec) 完全替代 ESP-SR AEC，采用 128 ms Two-Path PBFDKF 线性自适应滤波配合轻量级 Int8 神经网络残余回声抑制（约 58 KB），输出去回声后的单声道 PCM 给 AFE VAD 和唤醒词引擎。

<a name="scope"></a>

## 先确定路径 {#scope}

| 方案 | 必要核对 |
| --- | --- |
| 设备端 AEC（`xiaozhi-aec`） | ESP32-S3 / P4 / S31 + PSRAM、AFE、板型支持及干净不削波的麦克风与播放参考信号 |
| 服务端 AEC | 固件的上行处理路径与服务端明确支持；当前配置标为不稳定 |
| 不启用 AEC | 先用按键或其他交互模式验证音频基础能力 |

本页依据设备端固件仓库 [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) v2.8.1（`5575c3dc`）的[版本化 Kconfig](https://github.com/78/xiaozhi-esp32/blob/5575c3dcd40fa311b4149ad52e4729f7664e4c84/main/Kconfig.projbuild)与[音频架构说明](https://github.com/78/xiaozhi-esp32/blob/5575c3dcd40fa311b4149ad52e4729f7664e4c84/main/audio/README.md)。支持范围随版本变化，先检查所用版本的依赖条件。

<figure class="source-figure">

[![AEC 要比较哪两路声音](../../public/images/zh/aec-reference-path.svg)](../../public/images/zh/aec-reference-path.svg)

<figcaption>AEC 要比较哪两路声音。点击查看大图。</figcaption>
</figure>

这是信号关系图，不是新增麦克风或接线的电路图。参考输入的实际来源由板型与 Codec 实现决定；各板型源码声明的输入与参考通道可查 [docs/audio-codec-input-audit.md](https://github.com/78/xiaozhi-esp32/blob/5575c3dcd40fa311b4149ad52e4729f7664e4c84/docs/audio-codec-input-audit.md)（源码声明不代替实机声学与时序验证）。

<a name="baseline"></a>

## 1. 先验证基础音频 {#baseline}

关闭不必要的自定义处理，从低音量开始验证提示音、单独录音和对话。确认麦克风没有被遮挡、扬声器不直接冲向拾音孔、结构无明显振动传导，并检查中高音量播放时麦克风与参考通道没有 ADC 削波失真。一旦采集通道过载削波，线性自适应滤波会明显退化并导致设备自打断。先记录不开 AEC 时的基准。

双麦克风不自动等于有播放参考，单纯增加一只麦克风也不能替代参考电路。

<a name="configure"></a>

## 2. 按板型配置 {#configure}

使用[在线编译](../firmware/online-builder.md)时只选择该板提供的音频能力；本地构建时先选正确板型，再检查 `Enable AFE Audio Processing`、设备端/服务端 AEC 的依赖。

当前设备端 AEC 依赖受支持的芯片（ESP32-S3 / P4 / S31）、PSRAM、AFE 和板型，参考信号由对应音频硬件提供。v2.8.1 已校准 **嘉立创实战派 ESP32-S3（`lichuang-dev`）** 和 **Espressif ESP-VoCat（`esp-vocat`）** 的编解码器增益并默认开启设备端 AEC，**ESP-BOX-3（`esp-box-3`）** 也已完成实机验证。不要取消 Kconfig 依赖来给不具备参考通路的板强行打开。

编译环境和配置方法见[本地构建指南](./build-firmware.md)。

### 本地启用与安装

1. 先按[本地构建](./build-firmware.md#build)完成准确板型的基准构建，在同一固件目录执行 `idf.py menuconfig`。
2. 进入 **Xiaozhi Assistant**，检查 **Enable AFE Audio Processing**，再选择 **Enable Device-Side AEC**。也可按 `/` 搜索 `USE_AUDIO_PROCESSOR` 和 `USE_DEVICE_AEC`；选项不可用时查看依赖，不改成另一块板来强行显示选项。
3. 按 `S` 保存，确认文件名，再退出菜单。随后执行下面的构建与烧录命令，把 `COM5` 换成自己的端口：

```sh
idf.py build
idf.py -p COM5 flash monitor
```

4. 重启后核对运行版本，继续下方的同条件对照测试。只在菜单里勾选而未重建、烧录，设备上的固件不会改变。需要服务端 AEC 时，必须先确认服务端支持，并按 **Enable Server-Side AEC (Unstable)** 的说明验证。

<a name="test"></a>

## 3. 用同一组条件比较 {#test}

1. 记录固件、音量、距离、外壳和电源。
2. 在安静环境测试设备播放时是否错误唤醒或把回答识别为用户话语。
3. 在支持的硬件上打开选定 AEC，保持其他条件不变再测。
4. 提高到 80%–100% 常用高音量并增加背景噪声，检查是否出现 AI 自打断、漏识别、语音打断失败或持续反馈。

“编译成功”和“能听到回答”都不能单独证明回声已消除。AEC、VAD 和对话打断是不同层面的功能，分别观察。

::: tip 完成标志
能说明采用哪条参考/处理路径，并给出同条件前后结果；没有通过 UI 样式或麦克风数量推断效果。
:::

<a name="next"></a>

## 下一步 {#next}

硬件结构参考[产品设计要点](../hardware/design-guidelines.md)，唤醒行为见[唤醒词](./wake-words.md)。配置选项的位置与依赖按所用固件、ESP-IDF 版本查看。
