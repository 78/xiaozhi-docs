---
id: "wake-words"
title: "选择与修改唤醒词"
description: "按芯片、内存和模型选择 XiaozhiWake、预置、自定义或外接唤醒。"
status: "review"
reviewedAt: "2026-12-31"
reviewNote: "已对照固件 v2.8.1（5575c3dc）及当前在线编译目录更新，补充 XiaozhiWake、BundleFS v3 与 NVS 运行时配置；具体板型和语音环境仍需实机复现。"
sourceArticles: ["DOC-22"]
---

# 选择与修改唤醒词

先让按键对话正常，再配置唤醒。修改智能体名字、修改设备提示音和修改离线唤醒词是三件不同的事。

<a name="scope"></a>

## 选择方案 {#scope}

| 路径 | 当前固件（v2.8.1）的主要条件 |
| --- | --- |
| XiaozhiWake（零样本自定义） | 开源中英双语唤醒词与本地离线指令引擎（`78/xiaozhi-wake`）；`xzwake_tiny`（164 KB）支持含无 PSRAM 的 C3/C5/C6 等全部目标，`xzwake_small`（510 KB）需 S3/P4/S31 与 PSRAM；支持经由 BundleFS v3 或 NVS 运行时改词 |
| 预置 WakeNet | 按目标芯片选兼容模型；C3/C5/C6 使用轻量模型路径 |
| AFE + WakeNet | S3/P4/S31 等支持芯片，且满足 PSRAM 和构建条件 |
| MultiNet 自定义词 | 需 S3/P4/S31 与 PSRAM，通过 `menuconfig` 配置拼音并重新构建 |
| 外接 ASR | 独立语音模块、电平/触发及板级适配均需成立 |

这是选择入口，不是完整模型支持表。[v2.8.1 Kconfig](https://github.com/78/xiaozhi-esp32/blob/5575c3dcd40fa311b4149ad52e4729f7664e4c84/main/Kconfig.projbuild)、[BundleFS v3 资源说明](https://github.com/78/xiaozhi-esp32/blob/5575c3dcd40fa311b4149ad52e4729f7664e4c84/docs/bundlefs-assets_zh.md)与已解析的模型组件是实际依据。

<figure class="source-figure">

[![先确认条件，再选择唤醒方案](../../public/images/zh/wake-word-choice.svg)](../../public/images/zh/wake-word-choice.svg)

<figcaption>先确认条件，再选择唤醒方案。点击查看大图。</figcaption>
</figure>

<a name="online"></a>

## 1. 使用在线编译 {#online}

进入[固件编译](../firmware/online-builder.md)，选准确板型，再选择兼容的唤醒词（包含适配该板芯片与内存的 `xzwake_small`、`xzwake_tiny` 及预置 WakeNet 模型）或关闭。如果选择 **XiaozhiWake**，v2.8.1 对 ≥ 2 MB 非 emote `assets` 分区默认生成 BundleFS v3 资源，后续可通过 NVS `xiaozhi_wake/config` 运行时修改自定义唤醒词与灵敏度，无需每次改词都重新编译。没有显示某个模型不代表服务故障，页面仅列出当前板型兼容的构建选项。

<a name="preset"></a>

## 2. 本地查询预置模型 {#preset}

完成[构建环境](./build-firmware.md)和板型配置，解析组件后列出模型：

```sh
idf.py reconfigure
python scripts/build.py --list-wake-words
```

构建时 `--wake-word` 接受 `xzwake_small`、`xzwake_tiny`、兼容的 WakeNet 模型名、`nihaoxiaozhi`、`hiesp` 或 `disabled`。语言和模型默认值由当前脚本处理；不要把 S3 的 `wn9_*` 或需 PSRAM 的 `xzwake_small` 直接套给无 PSRAM 的 C3。

例如，基础 S3 / 128×32 OLED 方案可明确指定默认词或 XiaozhiWake 模型；这不是其他板型通用的构建命令：

```sh
python scripts/build.py bread-compact-wifi --name bread-compact-wifi --language zh-CN --wake-word xzwake_small
idf.py -p COM5 flash monitor
```

将端口改为自己的端口；换词时，`--wake-word` 使用上面查询到且与芯片兼容的模型名（例如 `nihaoxiaozhi`、`xzwake_tiny` 或具体 `wn9_*` 模型名）。

<a name="custom"></a>

## 3. 配置自定义词 {#custom}

**方案 A：使用 XiaozhiWake（推荐）**

1. 构建时传入 `--wake-word xzwake_small`（S3/P4/S31 + PSRAM）或 `--wake-word xzwake_tiny`（全芯片适用，含无 PSRAM 的 C3/C5/C6）；或在 `idf.py menuconfig` → `Xiaozhi Assistant` → `Wake Word Implementation Type` 选择 **XiaozhiWake model (Customizable Wake Word)** 并选定模型尺寸。
2. 烧录后，可在不重新编译整个固件的情况下，通过 NVS `xiaozhi_wake/config` 或 BundleFS v3 的 `wake` Bundle 调整中英文唤醒词、灵敏度预设、逐词 `sensitivity_offset`、可选 `pronunciation` 以及离线本地语音指令（例如 ESP-HI 在 v2.8.1 默认启用 XiaozhiWake Tiny 与 17 条本地指令）。JSON 字段与校验规则见固件仓库的 [BundleFS v3 文档](https://github.com/78/xiaozhi-esp32/blob/5575c3dcd40fa311b4149ad52e4729f7664e4c84/docs/bundlefs-assets_zh.md)。

**方案 B：使用 MultiNet 自定义词**

在已选好板型的固件目录运行 `idf.py menuconfig`，进入 `Xiaozhi Assistant` 的唤醒相关选项。在支持的配置中选择 `Multinet model (Custom Wake Word)`。`Custom Wake Word` 使用空格分开的拼音，例如 `xiao tu dou`；显示名称单独设置。先使用默认阈值建立基准，再按误唤醒/漏唤醒结果调整。

阈值更灵敏不代表效果更好。需要安静、背景噪声、设备播放与多次唤醒的对照测试；也要核对资源空间和模型兼容。

修改 `menuconfig` 中的自定义词后，按 `S` 保存并退出菜单，在同一构建配置中执行 `idf.py build`，再用 `idf.py -p COM5 flash monitor` 安装（替换实际端口）。没有重新构建和烧录，`menuconfig` 修改不会生效。

<a name="verify"></a>

## 4. 安装并验证 {#verify}

烧录后重启，确认运行的是预期变体和词。分别测试按键、远近距离、常用音量、休眠后及设备播放期间。对话中能否唤醒/打断还有单独配置，不用一次待机成功证明所有状态有效。

<a name="next"></a>

## 下一步 {#next}

可用词与自定义能力由芯片、内存和模型决定，按上面的配置查询。资源受限的设备可优先评估 `xzwake_tiny` 或再看[外接 ASR](../hardware/external-wake-module.md)，不要先购买新模块再确认原板已有能力。
