<a id="zh"></a>

# Minix Insight

<p align="center"><a href="#en">English</a></p>

`Minix Insight` 是一款原生 macOS 菜单栏应用，用来采集 X.Tips miniX 键盘通过 QMK Raw HID 上报的物理按键事件，并将数据保存到本地 SQLite，便于后续做按键热力图、长按时长统计和人体工学分析。

它记录的是键盘矩阵层面的物理事件，不读取系统文本输入，也不依赖 macOS Accessibility 权限。

## 仓库关系

- 本仓库 `minix-insight` 负责 macOS 端采集、存储、导出和可视化。
- 固件侧配套仓库是 [xhugoliu/QMK-Keyboard](https://github.com/xhugoliu/QMK-Keyboard)，其中 miniX 的 QMK/Vial 固件负责通过 Raw HID 发送物理按键事件。
- 两边协议当前通过 `KS` 开头的 32 字节报文对接。

## 当前功能

- 菜单栏常驻状态图标
- 自动识别 `5262:4e4b` Raw HID 设备
- 物理按键事件写入本地 SQLite
- 菜单内显示 `Today / 7 Days` 核心统计摘要
- 7 日按键趋势图
- Top keys 排行与左右手负载概览
- `3x5 + 3x5` 正交分体键位热力图
- 支持暂停/继续记录
- 支持导出当天原始事件 CSV
- 支持导出 7 日统计摘要 CSV
- 设备断开、接口占用、协议不匹配等状态提示

## 界面截图

当前菜单栏展开视图示例：

![Minix Insight 菜单栏界面](./docs/screenshots/menu-overview.png)

当前界面采用仪表盘式分区布局：

- Header：展示设备连接状态、键盘名称和记录状态
- Summary cards：展示今日与最近 7 天的 presses / held 时长
- 7-day trend：按天展示最近一周按键量与累计按住时长
- Top keys / Hand load：展示高频键位和左右手使用分布
- Keyboard heatmap：展示 `3x5 + 3x5` 分体键位的物理热度
- Actions：提供暂停记录、导出和定位数据库等操作

## 构建与运行

```bash
swift build
./scripts/package_app.sh
open dist/Minix\ Insight.app
```

打包后的应用默认将数据保存在：

```text
~/Library/Application Support/Minix Insight/minix-insight.sqlite3
```

记录期间请关闭 Vial 或 WebHID 页面，它们会占用同一个 Raw HID 接口。

当前菜单使用自管的状态栏按钮 + popover 展开，而不是系统默认的 `MenuBarExtra(.window)` 窗口样式，因此展开定位和面板布局可控性更高。

## 固件协议

`Minix Insight` 目前默认接收 QMK 固件发出的 32 字节 Raw HID 报文：

| 字节范围 | 含义 |
| --- | --- |
| `0...1` | ASCII 魔数 `KS` |
| `2` | 协议版本，当前为 `1` |
| `3` | 事件类型，当前 `1` 表示按键事件 |
| `4` | 矩阵行 `row` |
| `5` | 矩阵列 `col` |
| `6` | 按下状态，`1` 为按下，`0` 为松开 |
| `7` | 当前层号 |
| `8...11` | QMK `timer_read32()` 毫秒计时，小端序 |
| `12...13` | QMK keycode，小端序 |
| `14...17` | 事件序号，小端序 |

Mac 端通过同一物理键位的 down/up 事件配对，计算累计按下次数和按住时长。

## 说明

- 本应用不监听系统级键盘输入，只读取键盘暴露的 vendor-defined Raw HID 接口。
- 如果后续协议字段扩展，macOS 端与 QMK 固件端需要同步更新。

## 许可证

[MIT](./LICENSE)

---

<a id="en"></a>

# Minix Insight

<p align="center"><a href="#zh">简体中文</a></p>

`Minix Insight` is a native macOS menu bar app that captures physical key events reported by the X.Tips miniX keyboard over QMK Raw HID and stores them in local SQLite for key heatmaps, hold-duration statistics, and ergonomic analysis.

It records physical switch events at the keyboard matrix level—it never reads system text input and does not require macOS Accessibility permission.

## Repository Relationship

- This repository (`minix-insight`) handles macOS capture, storage, CSV export, and visualization.
- The companion firmware repository is [xhugoliu/QMK-Keyboard](https://github.com/xhugoliu/QMK-Keyboard), where the QMK/Vial firmware for miniX sends physical key events over Raw HID.
- Both sides communicate via a 32-byte packet starting with the `KS` magic header.

## Current Features

- Persistent menu bar status icon
- Automatic detection of the `5262:4e4b` Raw HID device
- Local SQLite persistence for physical key events
- `Today / 7 Days` summary cards in the popover
- 7-day key press & hold trend chart
- Top keys ranking and left/right hand load overview
- `3x5 + 3x5` split ortholinear key heatmap
- Pause / resume recording
- Export today's raw events as CSV
- Export 7-day summary statistics as CSV
- Status notices for disconnected devices, occupied HID interfaces, and protocol mismatches

## Screenshot

Current expanded menu bar popover:

![Minix Insight menu bar UI](./docs/screenshots/menu-overview.png)

The popover uses a sectioned dashboard layout:

- **Header**: device connection state, keyboard name, and recording status
- **Summary cards**: press counts and hold durations for Today and the last 7 days
- **7-day trend**: daily press counts and cumulative hold time over the past week
- **Top keys / Hand load**: most frequent keys and left/right hand balance
- **Keyboard heatmap**: physical heat distribution across the `3x5 + 3x5` split matrix
- **Actions**: pause/resume recording, CSV export, and reveal database in Finder

## Build & Run

```bash
swift build
./scripts/package_app.sh
open dist/Minix\ Insight.app
```

By default, the packaged app stores data at:

```text
~/Library/Application Support/Minix Insight/minix-insight.sqlite3
```

Close Vial or WebHID tabs while recording, as they claim the same Raw HID interface.

The menu uses a custom-managed status bar item and popover rather than SwiftUI's `MenuBarExtra(.window)`, providing finer control over anchor positioning and layout.

## Firmware Protocol

`Minix Insight` expects 32-byte Raw HID reports emitted by the QMK firmware:

| Byte Range | Meaning |
| --- | --- |
| `0...1` | ASCII magic `KS` |
| `2` | Protocol version (currently `1`) |
| `3` | Event type (`1` = key event) |
| `4` | Matrix `row` |
| `5` | Matrix `col` |
| `6` | Pressed state (`1` = down, `0` = up) |
| `7` | Active layer number |
| `8...11` | QMK `timer_read32()` millisecond timestamp (little-endian) |
| `12...13` | QMK keycode (little-endian) |
| `14...17` | Event sequence number (little-endian) |

The macOS app pairs down/up events for each physical key to compute press counts and hold durations.

## Notes

- This app never monitors system-wide keyboard input; it only reads the keyboard's vendor-defined Raw HID interface.
- Any future protocol field additions must be updated in lockstep on both the macOS app and QMK firmware.

## License

[MIT](./LICENSE)
