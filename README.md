# chargesworker (充电工) 0.9-trial

English | [中文](#充电工-chargesworker-09-trial)

A **trial build** of an Android app that monitors charging power in real time. Pure Java + WebView, zero third-party dependencies, built only on public system APIs (`BatteryManager` / `PowerManager`). No dangerous permissions, no root, no Shizuku.

## Version info

| Item | Value |
| --- | --- |
| App name | 充电工 (chargesworker) |
| Version | 0.9-trial |
| versionName | `0.9-trial-debug` |
| versionCode | 1 |
| Package | `com.stackletlab.chargesworker` |
| File | `chargesworker-0.9-trial.apk` |
| Size | 167,985 bytes (~164 KB) |
| Build date | 2026-12-13 |
| SHA-256 | `42FBB52ED28D167FE7A54DF138B618F1E2B727996C942379F9BC73DF9E9299E1` |

Build environment: JDK 17 · Gradle 8.9 · AGP 8.7.3 · compileSdk / targetSdk 35 · minSdk 24 (Android 7.0).
Permissions: `INTERNET` only (required by WebView). No dangerous permissions, no data uploaded.

## Download

Release asset: <https://github.com/LeoHwang74/chargesworker/releases/download/v0.9/chargesworker-0.9-trial.apk>
Same file in this repo: [chargesworker-0.9-trial.apk](chargesworker-0.9-trial.apk)

## Features

Three screens plus a bottom navigation bar:

1. **Home · live dashboard** — charging state, large wattage readout, adaptive 0–120 W arc gauge (breakpoints at 15 / 33 / 65 / 90 / 120 W), power-tier estimate, voltage / current / temperature, progress of the current session, 5-minute sparkline, diagnostic entries.
2. **Curve · charging curve** — dual Y axis (power in W / battery level in %), coloured bands for the pre-charge / constant-current / constant-voltage / trickle phases, peak and 40 ℃ event markers, draggable crosshair readout, phase share, session statistics.
3. **Report · session report** — 0–100 score ring, overview, phase analysis, conclusions and suggestions, measurement basis and disclaimer.

The settings screen adjusts the sampling interval (1 / 2 / 5 s), shows the version and privacy notes, and clears the session.

## Power basis

- Power measured at the battery end, `P = V × I`, is the most trustworthy figure.
- Charger output is estimated as `P_out ≈ (P_batt + P_sys) / η`, where `P_sys` is 1.5 W with the screen on and 0.5 W with it off, and `η` is 0.92 by default, 0.96 above 30 W.
- Tiers map to 5 / 18 / 33 / 65 / 90 / 120 W; when `P_out < 10 W` only a qualitative judgement is shown, with no exact tier.
- A current of `Long.MIN_VALUE`, vendor placeholder values, and µA / mA unit ambiguity are all handled, and charging current is always normalised to positive.

## Install

```bash
adb install -r chargesworker-0.9-trial.apk
```

Debug and release share the same package name, so either installs directly over the other.

## Trial limitations

- Power is not the nameplate rating of the charger but a battery-side measurement plus an efficiency-based estimate, with roughly ±15 %–25 % error; the low-power range is qualitative only.
- Most devices do not expose PD / PPS negotiation results through public APIs, so the charger's real wattage cannot be read.
- No charger or cable authenticity checks, and no verdict on battery health degradation.
- All data is processed on device: nothing is uploaded, nothing touches the network.
- Not verified at runtime on a physical device; opening `index.html` directly in a browser enters demo mode.

---

# 充电工 chargesworker 0.9-trial

安卓充电功率实时监测 App 的**试用版**。纯 Java + WebView，零第三方依赖，只用系统公开 API（`BatteryManager` / `PowerManager`），不申请危险权限、不用 root、不用 Shizuku。

## 版本信息

| 项 | 值 |
| --- | --- |
| 应用名 | 充电工（chargesworker） |
| 版本 | 0.9-trial |
| versionName | `0.9-trial-debug` |
| versionCode | 1 |
| 包名 | `com.stackletlab.chargesworker` |
| 文件 | `chargesworker-0.9-trial.apk` |
| 大小 | 167,985 字节（约 164 KB） |
| 构建时间 | 2026-12-13 |
| SHA-256 | `42FBB52ED28D167FE7A54DF138B618F1E2B727996C942379F9BC73DF9E9299E1` |

构建环境：JDK 17 · Gradle 8.9 · AGP 8.7.3 · compileSdk / targetSdk 35 · minSdk 24（Android 7.0）。
权限：仅 `INTERNET`（WebView 需要），无危险权限，不联网上传数据。

## 下载

Release 附件：<https://github.com/LeoHwang74/chargesworker/releases/download/v0.9/chargesworker-0.9-trial.apk>
仓库内同一份文件：[chargesworker-0.9-trial.apk](chargesworker-0.9-trial.apk)

## 功能

三页界面 + 底部导航：

1. **首页 · 实时仪表盘** —— 充电状态、大字瓦数、0–120W 自适应弧形表（15 / 33 / 65 / 90 / 120W 阶梯量程）、档位估算、电压 / 电流 / 温度、本次会话进度、近 5 分钟曲线缩略、诊断条目。
2. **曲线 · 充电曲线** —— 双 Y 轴（功率 W / 电量 %）、预充 / 恒流 / 恒压 / 涓流阶段色带、峰值与 40℃ 事件标记、拖动十字线读数、阶段占比、会话统计。
3. **报告 · 会话报告** —— 0–100 评分环、概览、阶段分析、结论与建议、测量口径与免责声明。

设置页可调采样间隔（1 / 2 / 5 秒）、查看版本与隐私说明、清空会话。

## 功率口径

- 电池端实测功率 `P = V × I`，最可信
- 充电器输出估算 `P_out ≈ (P_batt + P_sys) / η`，`P_sys` 亮屏 1.5W / 息屏 0.5W，`η` 默认 0.92、>30W 取 0.96
- 档位映射 5 / 18 / 33 / 65 / 90 / 120W；`P_out < 10W` 只做定性判断，不显示精确档位
- 电流返回 `Long.MIN_VALUE`、厂商占位值、µA / mA 单位歧义均已处理，充电统一为正

## 安装

```bash
adb install -r chargesworker-0.9-trial.apk
```

debug 与 release 同包名，可直接覆盖安装。

## 试用版限制

- 功率不是充电器铭牌功率，而是电池端实测 + 按效率反推的估算，误差约 ±15%–25%；低功率段仅作定性参考。
- 多数机型不通过公开 API 暴露 PD / PPS 协商结果，读不到充电器侧真实瓦数。
- 不做充电器 / 线材真伪鉴别，不给出电池健康衰减结论。
- 数据全部在本机处理，不联网、不上传。
- 无真机连接时未做运行时验证；浏览器直接打开 `index.html` 会进入演示模式。