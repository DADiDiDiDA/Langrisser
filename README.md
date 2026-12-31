# 梦幻模拟战 · 日常挂机

[![Release](https://img.shields.io/github/v/release/DADiDiDiDA/Langrisser?label=release)](https://github.com/DADiDiDiDA/Langrisser/releases/latest)
[![License](https://img.shields.io/github/license/DADiDiDiDA/Langrisser?label=license)](LICENSE)
[![MaaFramework](https://img.shields.io/badge/framework-MaaFramework-blueviolet)](https://github.com/MaaXYZ/MaaFramework)
![Platform](https://img.shields.io/badge/platform-Windows%20%2B%20Android-3ddc84)

> 个人自用存档：基于 [MaaFramework](https://github.com/MaaXYZ/MaaFramework) 把《梦幻模拟战》的日常任务自动化。
> 任务逻辑都写在 `assets/` 里，欢迎直接 copy 改造，无需询问，也无需另行告知。
> 模拟器仅在 MuMu 模拟器上测试过；若运行在 PC 端，则仅在官方服（官服）测试过。

## 它能做什么

基于 `assets/interface.json` 共提供 **18 项任务**，除「刷体力-律定之途」外**默认全部勾选**；在 MAA 启动器（MFAAvalonia）的任务列表中勾选 / 取消对应项，即可自定义要运行的任务。

| 任务 | 说明 | 默认勾选 | 相关选项 |
| --- | --- | --- | --- |
| **开始游戏** | 进入游戏主界面 | 是 | — |
| **领取邮件** | 领取邮箱内的全部奖励 | 是 | — |
| **领取浮空之境** | 领取浮空之境的资源 | 是 | — |
| **友情点领取** | 赠送并领取友情点 | 是 | — |
| **商店购买** | 购买商店中的友情券 | 是 | — |
| **竞技场** | 执行竞技场快速作战挑战 | 是 | — |
| **刷体力-兄贵健身房** | 刷取兄贵健身房体力，支持扫荡或连续作战 | 是 | 副本类型、选择完成关卡方式 |
| **刷体力-女神的试炼** | 刷取女神的试炼体力，支持扫荡或连续作战 | 是 | 副本类型、选择完成关卡方式 |
| **刷体力-安杰丽卡特训屋** | 刷取安杰丽卡特训屋体力，支持扫荡或连续作战 | 是 | 副本类型、选择完成关卡方式 |
| **刷体力-羁绊之地** | 刷取羁绊之地体力，支持扫荡或连续作战 | 是 | 副本类型、选择完成关卡方式 |
| **领取任务奖励（第一次）** | 领取每日任务奖励 | 是 | — |
| **刷体力-律定之途** | 刷取律定之途体力，支持扫荡或连续作战 | 否 | 副本类型、选择完成关卡方式 |
| **友情池召唤一次** | 使用友情券进行一次友情池召唤 | 是 | — |
| **刷四次时空彼端** | 进入时空彼端，扫荡 1-1 / 1-2 关卡四次 | 是 | — |
| **完成世界事件** | 完成一次扫荡沙拉并处理当前可用的世界事件 | 是 | 选择完成世界事件方式、是否做一次沙拉 |
| **完成碎片扫荡** | 完成每日的碎片扫荡 | 是 | — |
| **领取任务奖励（第二次）** | 再次领取每日任务奖励 | 是 | — |
| **旅团合战** | 领取奖励并扫荡旅团合战（必须可扫荡） | 是 | — |

## 任务选项

| 适用任务 | 选项 | 可选值 | 默认 |
| --- | --- | --- | --- |
| 5 个刷体力任务 | 副本类型 | 各任务仅一个可选值（即任务同名副本） | — |
| 5 个刷体力任务 | └ 选择完成关卡方式 | 扫荡 / 连续作战 | 扫荡 |
| 完成世界事件 | 选择完成世界事件方式 | 扫荡 / 正常挑战 | 扫荡 |
| 完成世界事件 | 是否做一次沙拉 | 需要做沙拉 / 不用做沙拉 | 需要做沙拉 |

- **5 个刷体力任务**：刷体力-兄贵健身房、刷体力-女神的试炼、刷体力-安杰丽卡特训屋、刷体力-羁绊之地、刷体力-律定之途；「选择完成关卡方式」嵌套在各自的副本选项下。
- **选择完成世界事件方式**：默认「扫荡」，可切换为「正常挑战」。

## 使用前准备

- **控制器**：桌面端（Windows，窗口标题含「梦幻模拟战」，`PrintWindow` 截图）或安卓端（ADB，`display_short_side: 720`）
- **模拟器**：MuMu 模拟器，分辨率建议 **1298 × 767**，不要全屏 / 拉伸，否则会影响图像识别
- 完成世界事件时，餐吧需放到行政厅默认位置，否则任务会卡住
- 「旅团合战」必须可以扫荡

## 注意事项与已知限制

- ⚠️ 事件刷新逻辑比较特殊：有时不会触发事件，导致对应的日常任务无法完成（属游戏机制，非脚本问题）

## 安装与运行

### 下载发布包（推荐）

1. 前往 [Releases](https://github.com/DADiDiDiDA/Langrisser/releases/latest)，按操作系统与架构下载对应压缩包：
    - Windows 通常选择 `Langrisser-win-x86_64-v*.zip`（ARM 设备选 `aarch64`）
    - macOS / Linux / Android 同理，按 `<os>-<arch>` 选择
2. 解压后运行目录中的 MFAAvalonia 启动器（Windows 为 `MFAAvalonia.exe`）。
    - 启动器为非自包含发布，若提示缺少运行时，请先安装 [.NET 10 Runtime](https://dotnet.microsoft.com/download/dotnet/10.0)
    - Android 平台压缩包不含桌面启动器，仅包含 MaaFramework 资源文件
3. 按「使用前准备」完成模拟器 / PC 端与游戏设置，在启动器中勾选任务后开始运行

### 从源码运行与打包

本仓库基于 [MaaPracticeBoilerplate](https://github.com/MaaXYZ/MaaPracticeBoilerplate) 模板：本地调试与构建流程见 [开发文档](docs/zh_cn/develop/how_to_develop.md)；推送 `v*` 标签后由 [install 工作流](.github/workflows/install.yml) 自动打包并发布 Release。

## 项目结构

```text
assets/
├── interface.json      # 任务、选项与控制器定义（Project Interface V2）
└── resource/
    ├── pipeline/       # 任务流水线
    ├── image/          # 图像模板
    └── model/          # OCR 等模型
agent/                  # Python 自定义动作 / 识别器
docs/zh_cn/develop/     # 开发与打包说明
```

## 说明

- 自用稳定，日常够用；遇到问题会更新修复。
- 长期不更新，即视为弃坑。
- 本项目以 [MIT License](LICENSE) 开源，仅供学习与个人使用；请遵守游戏用户协议，使用脚本产生的账号风险由使用者自行承担。
