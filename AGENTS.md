# Minix Insight — Agent Guide

原生 macOS 14+（Swift 6）菜单栏应用：通过 QMK Raw HID 采集 X.Tips miniX 键盘的物理矩阵按键事件，写入本地 SQLite，提供 `Today / 7 Days` 汇总、7 日趋势、左右手负载、`3x5 + 3x5` 分体热力图与 CSV 导出。

## 代码地图

```text
Package.swift                     # 纯 Swift 6 + IOKit + sqlite3（零第三方依赖）
Sources/MinixInsightCore/         # 采集、存储与统计核心库
├── AppConfiguration.swift        # DeviceMatch（5262:4e4b, usagePage 0xFF60, usage 0x61）与 3x5+3x5 布局
├── TelemetryCollector.swift      # IOKit Raw HID 设备监听、占用/断开/协议不匹配状态诊断
├── TelemetryPacket.swift         # 32 字节 KS 报文解析（兼容前导 1 字节 Report ID 偏移）
├── TelemetryEvent.swift          # 物理按键事件与单键汇总模型
├── TelemetrySummary.swift        # down/up 配对、按住时长、LiveSummaryTracker 与 7 日统计
├── SQLiteDatabase.swift          # 本地 SQLite 读写与原始事件/汇总查询
└── AppPaths.swift                # ~/Library/Application Support/Minix Insight/ 路径管理
Sources/MinixInsight/             # 菜单栏可执行目标（LSUIElement=true）
├── MinixInsightApp.swift / AppDelegate.swift
├── StatusBarController.swift     # 自管 NSStatusItem + NSPopover
├── AppState.swift / TelemetryEventBatcher.swift  # 状态协调、批量落库与 CSV 导出
└── MenuView.swift / KeyboardLayoutView.swift / PanelMetricMode.swift  # 仪表盘与 3x5+3x5 热力图
Tests/MinixInsightTests/          # 配置、报文解析、采集状态、SQLite 与汇总单元测试
scripts/package_app.sh            # 构建 release 并打包 dist/Minix Insight.app
```

## 不可打破的硬边界

1. **仅读 Vendor Raw HID**：只通过 IOKit 读取 `5262:4e4b`（`usagePage=0xFF60, usage=0x61`）的 vendor-defined Raw HID 报告；**禁止**监听系统级文本输入，禁止引入 macOS Accessibility 权限依赖。
2. **跨仓库 32 字节 `KS` 协议耦合**：报文布局（`0..1` 魔数 `KS`、`2` 版本 `1`、`3` 事件类型 `1`、`4` row、`5` col、`6` pressed、`7` layer、`8..11` QMK `timer_read32()` 小端、`12..13` keycode 小端、`14..17` 序号小端）必须与固件仓库 `xhugoliu/QMK-Keyboard` 保持同步；解析器须继续兼容带/不带前导 Report ID 的 1 字节偏移。
3. **保留自管状态栏 Popover**：`StatusBarController.swift` 使用自管 `NSStatusItem` + `NSPopover`，**不要**替换为 SwiftUI `MenuBarExtra(.window)`，以保持稳定的展开锚点与面板尺寸控制。
4. **Raw HID 接口独占**：采样期间须关闭 Vial 或 WebHID 页面，避免争抢同一 Raw HID 接口；改动采集层时必须保留设备断开、接口被占用与协议不匹配的状态提示。
5. **独立存储与隐私卫生**：默认数据库路径为 `~/Library/Application Support/Minix Insight/minix-insight.sqlite3`（与 `p31n-insight` 独立），导出文件位于同目录 `Exports/`；禁止提交个人数据库、CSV 导出或含本机用户名的绝对路径。

## 验证命令

```sh
# 运行全部单元测试
swift test

# 编译可执行程序
swift build

# 构建并打包 dist/Minix Insight.app
./scripts/package_app.sh
```
