---
id: wake-words
title: Choose and change wake words
description: 'Select XiaozhiWake, preset, custom, or external wake detection for your chip, memory, and model.'
status: review
reviewedAt: '2026-12-31'
reviewNote: >-
  Updated against firmware v2.8.1 (5575c3dc) and the current online builder catalog, covering XiaozhiWake, BundleFS v3,
  and NVS runtime configuration. Actual behavior still depends on target resources and hardware testing.
sourceArticles:
  - DOC-22
translation:
  status: review
  sourceHash: ed1a1e0f9a84c8c492072a37424b905c6ebce1036c454c670945b2e4300921e3
  reviewedAt: '2026-12-31'
---
# Choose and change wake words

Make button-initiated conversation work before configuring wake detection. Changing the agent's name, a device prompt sound, and an offline wake phrase are separate operations.

<a name="scope"></a>

## Choose an approach {#scope}

| Path | Main requirements in v2.8.1 |
| --- | --- |
| XiaozhiWake (zero-shot custom) | Open-source bilingual (Chinese/English) wake-word and local voice command engine (`78/xiaozhi-wake`); `xzwake_tiny` (164 KB) runs on all supported targets including no-PSRAM C3/C5/C6, while `xzwake_small` (510 KB) requires S3/P4/S31 with PSRAM; supports runtime phrase changes via BundleFS v3 or NVS |
| Preset WakeNet | Compatible target-specific model; C3/C5/C6 use lightweight models |
| AFE + WakeNet | Supported chip such as S3/P4/S31, plus PSRAM and build requirements |
| MultiNet custom phrase | Requires S3/P4/S31 with PSRAM and Pinyin configuration via `menuconfig` plus rebuild |
| External ASR | Independent speech module, compatible levels/triggers, and board integration |

This is a starting point, not a complete model-support table. The [v2.8.1 Kconfig](https://github.com/78/xiaozhi-esp32/blob/5575c3dcd40fa311b4149ad52e4729f7664e4c84/main/Kconfig.projbuild), [BundleFS v3 assets specification](https://github.com/78/xiaozhi-esp32/blob/5575c3dcd40fa311b4149ad52e4729f7664e4c84/docs/bundlefs-assets.md), and resolved model components determine actual support.

<figure class="source-figure">

[![Check requirements before choosing a wake-detection path.](../../public/images/en/wake-word-choice.svg)](../../public/images/en/wake-word-choice.svg)

<figcaption>Check requirements before choosing a wake-detection path. Click to view full size.</figcaption>
</figure>

<a name="online"></a>

## 1. Use the online builder {#online}

Open the [firmware builder](../firmware/online-builder.md), select the exact board, then choose a compatible wake-word model (including `xzwake_small`, `xzwake_tiny`, and preset WakeNet models supported by that chip and memory) or disable wake detection. When **XiaozhiWake** is selected, v2.8.1 defaults `>= 2 MB` non-emote `assets` partitions to BundleFS v3 so custom wake phrases and sensitivity settings can be updated at runtime through NVS `xiaozhi_wake/config` without rebuilding firmware. An omitted model does not indicate a failure; the page lists only options compatible with the selected board.

<a name="preset"></a>

## 2. List preset models locally {#preset}

Set up the [build environment](./build-firmware.md), configure the board, and resolve components before listing models:

```sh
idf.py reconfigure
python scripts/build.py --list-wake-words
```

`--wake-word` accepts `xzwake_small`, `xzwake_tiny`, compatible WakeNet model names, `nihaoxiaozhi`, `hiesp`, or `disabled`. The script handles language/model defaults. Do not apply an S3 `wn9_*` model or PSRAM-only `xzwake_small` directly to a no-PSRAM C3 board.

For example, the basic S3 / 128×32 OLED setup can explicitly select XiaozhiWake or a default wake phrase. This is not a build command for other boards:

```sh
python scripts/build.py bread-compact-wifi --name bread-compact-wifi --language zh-CN --wake-word xzwake_small
idf.py -p COM5 flash monitor
```

Replace the serial port. This example builds Chinese-language firmware; change the supported language when needed. To select another option, pass a chip-compatible model name from the list above (such as `nihaoxiaozhi`, `xzwake_tiny`, or a specific `wn9_*` model) to `--wake-word`.

<a name="custom"></a>

## 3. Configure a custom phrase {#custom}

**Option A: XiaozhiWake (recommended)**

1. Build with `--wake-word xzwake_small` (S3/P4/S31 + PSRAM) or `--wake-word xzwake_tiny` (all supported targets, including no-PSRAM C3/C5/C6), or open `idf.py menuconfig` → `Xiaozhi Assistant` → `Wake Word Implementation Type`, choose **XiaozhiWake model (Customizable Wake Word)**, and pick the model size.
2. After flashing, update Chinese or English wake phrases, sensitivity presets, per-keyword `sensitivity_offset`, optional `pronunciation`, and offline local voice commands via NVS `xiaozhi_wake/config` or the BundleFS v3 `wake` bundle without recompiling the full firmware (for example, ESP-HI ships in v2.8.1 with XiaozhiWake Tiny and 17 local commands enabled by default). See the [BundleFS v3 specification](https://github.com/78/xiaozhi-esp32/blob/5575c3dcd40fa311b4149ad52e4729f7664e4c84/docs/bundlefs-assets.md) for JSON schema and validation rules.

**Option B: MultiNet custom phrase**

In the configured firmware directory, run `idf.py menuconfig` and open the wake options under `Xiaozhi Assistant`. Where supported, select `Multinet model (Custom Wake Word)`. `Custom Wake Word` uses space-separated Pinyin, such as `xiao tu dou`; set its display name separately. Establish a baseline with default thresholds before adjusting for false wakes and missed wakes.

A more sensitive threshold is not necessarily better. Compare quiet rooms, background noise, device playback, and repeated attempts. Check available resources and model compatibility as well.

After editing a custom word in `menuconfig`, press `S` to save and exit. Run `idf.py build` with the same build configuration, then install with `idf.py -p COM5 flash monitor` using your actual port. `menuconfig` changes take effect only after rebuilding and flashing.

<a name="verify"></a>

## 4. Install and test {#verify}

Restart after flashing and confirm the intended variant and phrase. Test buttons, near/far distances, normal volumes, after sleep, and during playback separately. Wake/interrupt behavior during conversation has separate configuration; one idle wake does not establish support in every state.

<a name="next"></a>

## Next steps {#next}

Available phrases and custom capabilities depend on chip, memory, and model. Query the configuration above first. For resource-constrained devices, evaluate `xzwake_tiny` before moving to [External ASR](../hardware/external-wake-module.md); check existing onboard capabilities before buying another module.
