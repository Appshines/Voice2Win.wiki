# 維護維基

GitHub 維基是獨立的 Git 儲存庫。GitHub 命令列介面（`gh`）可以驗證 Git、啟用或打開維基，並提供儲存庫上下文，但目前尚未包含用於建立或編輯維基頁面的原生命令。

## 一次性設定

在 GitHub 暴露維基儲存庫以供克隆之前，必須先存在第一個頁面。此維基已經初始化，因此維護者可以直接使用本地工作流程。

驗證並配置 Git 憑證處理：

```powershell
gh auth login
gh auth setup-git
```

克隆維基儲存庫：

```powershell
git clone https://github.com/Appshines/Voice2Win.wiki.git
Set-Location Voice2Win.wiki
```

## 編輯與發佈

每個 Markdown 檔案就是一個頁面。檔名會成為頁面的地址；例如，`Getting-Started.md` 會被發佈為 `Getting-Started`。`_Sidebar.md` 控制導覽側邊欄。

編輯後：

```powershell
git add --all
git commit -m "Update Voice2Win user guide"
git push
```

只有推送到 wiki 儲存庫預設分支的更改才會對讀者可見。

## 有用的 GitHub CLI 指令

打開 wiki：

```powershell
gh browse --wiki --repo Appshines/Voice2Win
```

確認功能已啟用：

```powershell
gh repo view Appshines/Voice2Win --json hasWikiEnabled
```

如有必要，啟用它：

```powershell
gh repo edit Appshines/Voice2Win --enable-wiki
```

## 內容約定

- 依語言將頁面分組，並在每種語言中使用一致的標籤。
- 保持 **首頁** 簡短，將詳細資訊導向專注頁面。
- 每當新增、刪除或重命名頁面時，更新 `_Sidebar.md`。
- 優先使用穩定的描述，而非特定版本的截圖或精確的下載檔名。
- 明確記錄平台差異。
- 首次在頁面中出現縮寫時，說明其含義。
- 絕不發布配對代碼、密碼、私人日誌或個人錄音。
- 重命名頁面後，測試每個內部連結。

GitHub 官方指南：[新增或編輯維基頁面](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages)。

