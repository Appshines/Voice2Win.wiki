# 入門指南

## 安裝

### Windows

從 [Microsoft Store](https://apps.microsoft.com/) 安裝 Voice2Win。商店版本可透過正常的 Microsoft Store 更新機制接收更新。

### macOS

從 [GitHub Releases](https://github.com/Appshines/Voice2Win/releases) 下載最新的 Apple Silicon 磁碟映像。檔案名稱遵循 `Voice2Win_macOS_x.y.z_arm64.dmg` 模式。

### Linux

從 [GitHub Releases](https://github.com/Appshines/Voice2Win/releases) 下載與您的發行版相符的套件：

| 套件 | 適用於 |
| --- | --- |
| AppImage | 大多數發行版；不需要安裝 |
| `.deb` | Debian、Ubuntu 和 Linux Mint |
| `.rpm` | Fedora 和 openSUSE |
| `.tar.gz` | 其他發行版的通用壓縮檔 |

對於 AppImage，在啟動之前請先將檔案設為可執行：

```bash
chmod +x Voice2Win_Linux_*.AppImage
./Voice2Win_Linux_*.AppImage
```

Linux 在 X11 桌面環境下效果最佳。在純 Wayland 環境中，全球鍵盤快捷鍵和自動文字插入可能無法使用。麥克風輸入需要 PulseAudio 或配合 `pipewire-pulse` 的 PipeWire。

## 初次運行設置嚮導

設置嚮導會通過幾個指導步驟來準備應用程式：

1. **選擇麥克風** — 正常說話並觀察音量表。Voice2Win 會建議檢測到訊號最強的麥克風，但您也可以選擇其他裝置。
2. **選擇轉錄語言** — 選擇您主要說的語言及希望作為輸出的語言。常見的外語詞通常會自動處理。提供自動語言偵測，但固定語言通常會有更可預測的結果。
3. **選擇文字出現時機** — 選擇即時轉錄以獲得較早的初步文字，或在錄音後轉錄以獲得最簡單且準確的流程。
4. **選擇音訊回饋** — 決定在按住快捷鍵時其他音訊是否靜音，以及是否播放開始和停止的提示音。

5. **檢查硬體** — 精靈會顯示它偵測到的主要處理器、記憶體、顯示卡和顯示記憶體。
6. **自動模型選擇** — Voice2Win 會根據硬體和選擇的選項選擇合適的模型，下載並啟用它們。

模型可能很大。請保持應用程式開啟，直到每個準備步驟都顯示完成。下載模型需要網路連線；之後的語音辨識和本地 AI 處理則不需要。

## 你的第一次口述

1. 打開目標應用程式，並將文字游標放置在口述應顯示的位置。
2. 按住設定好的語音轉文字快捷鍵。
3. 用正常音量清楚說話。
4. 放開快捷鍵。Voice2Win 將轉錄錄音並將結果插入到已保存的游標位置。

如果您選擇了鎖定模式，請短按並釋放快捷方式以開始錄音，然後再次按下以停止。請參閱 [語音轉文字](https://github.com/Appshines/Voice2Win/wiki/Chinese-Traditional-Speech-to-Text) 了解所有錄音模式。

## 主視窗一覽

- **錄音裝置** 選擇本地麥克風、連接的行動裝置或連接的伴隨用戶端。
- **目前模型** 選擇已下載的活躍轉寫引擎模型。
- **轉寫語言** 控制主要的語音及輸出語言。
- 標籤頁可打開語音轉文字、對話錄音、語音指令、AI 增強及連接行動裝置。
- 魔法棒按鈕可再次啟動設定精靈。
- 齒輪按鈕打開設定。

## 建議的初始選擇

- 保持預設的自動模型選擇，除非你已經了解記憶體與速度的權衡。
- 選擇固定的轉錄語言。
- 從預設的按住錄音快捷模式開始。
- 保持音訊正規化和啟動噪音清理功能。
- 在 Windows 上保持剪貼簿插入，除非目標應用程式對此有特定問題。

下一步：[語音轉文字](https://github.com/Appshines/Voice2Win/wiki/Chinese-Traditional-Speech-to-Text)。


