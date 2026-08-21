# 入门

## 安装

### Windows

从 [Microsoft Store](https://apps.microsoft.com/) 安装 Voice2Win。通过商店版本可以通过常规的 Microsoft Store 更新机制获取更新。

### macOS

从 [GitHub Releases](https://github.com/Appshines/Voice2Win/releases) 下载最新的 Apple Silicon 光盘映像。文件名遵循 `Voice2Win_macOS_x.y.z_arm64.dmg` 的模式。

### Linux

从 [GitHub Releases](https://github.com/Appshines/Voice2Win/releases) 下载与你的发行版匹配的软件包：

| 软件包 | 适用对象 |
| --- | --- |
| AppImage | 大多数发行版；无需安装 |
| `.deb` | Debian、Ubuntu 和 Linux Mint |
| `.rpm` | Fedora 和 openSUSE |
| `.tar.gz` | 其他发行版通用的归档 |

对于 AppImage，在启动之前先将文件设为可执行：

```bash
chmod +x Voice2Win_Linux_*.AppImage
./Voice2Win_Linux_*.AppImage
```

Linux 在 X11 桌面会话中效果最佳。在纯 Wayland 会话中，全局键盘快捷键和自动文本插入可能不可用。麦克风输入需要 PulseAudio 或带有 `pipewire-pulse` 的 PipeWire。

## 首次运行设置向导

设置向导通过几个引导步骤来准备应用程序：

1. **选择麦克风** — 正常说话并观察音量计。Voice2Win 会推荐检测到信号最强的麦克风，但你也可以选择其他设备。
2. **选择转录语言** — 选择你主要使用的语言以及希望输出的语言。常见的外语词汇通常会自动处理。提供自动语言检测，但固定语言通常能得到更可预测的结果。
3. **选择文字出现时间** — 可选择实时转录以获得较早的初步文本，或在录音后转录以获得最简单且最准确的工作流程。
4. **选择音频反馈** — 决定在按住快捷键时是否静音其他音频，以及是否播放开始和停止信号。

5. **检查硬件** — 向导显示检测到的主处理器、内存、显卡和显存。
6. **自动模型选择** — Voice2Win 为硬件和所选选项选择合适的模型，下载并激活它们。

模型可能很大。在每个准备步骤报告完成之前，请保持应用程序打开。模型下载需要互联网访问；之后的语音识别和本地 AI 处理不需要。

## 你的第一次听写

1. 打开目标应用程序，并将文本光标放在听写内容应出现的位置。
2. 按住配置好的语音转文字快捷键。
3. 以清晰、正常的音量说话。
4. 释放快捷键。Voice2Win 会转录录音并将结果插入保存的光标位置。

如果您选择了锁存模式，请短按并释放快捷键以开始录音，然后再次按下以停止。有关所有录音模式，请参阅 [语音转文本](https://github.com/Appshines/Voice2Win/wiki/Chinese-Simplified-Speech-to-Text)。

## 主窗口一览

- **录音设备** 选择本地麦克风、已连接的移动设备或已连接的伴侣客户端。
- **当前模型** 选择用于活动转录引擎的已下载模型。
- **转录语言** 控制主要的口语和输出语言。
- 标签页打开语音转文本、会话录音、语音命令、AI增强和连接移动设备。
- 魔杖按钮再次启动设置向导。
- 齿轮按钮打开设置。

## 推荐的初始选择

- 保持默认的自动模型选择，除非你已经了解内存和速度之间的权衡。
- 选择一个固定的转录语言。
- 从默认的按住录音快捷模式开始。
- 保持音频归一化和起始噪声清理功能启用。
- 除非目标应用程序对其有特定问题，否则在 Windows 上保持剪贴板插入功能启用。

下一个: [语音转文字](https://github.com/Appshines/Voice2Win/wiki/Chinese-Simplified-Speech-to-Text)。


