# Multi-Role Pattern 檢查清單

## 🎯 系統設定檢查清單

在開始使用 Multi-Role Pattern 之前，確認以下項目：

### 基本設定
- [ ] `.kiro/agents/` 資料夾已建立
- [ ] 所有 8 個角色定義檔案都存在（01-08-*.md）
- [ ] `handoff.md` 檔案已建立
- [ ] `artifacts/` 資料夾已建立
- [ ] `.kiro/hooks/multi-role-handoff.json` 已設定

### 文件檢查
- [ ] 已閱讀 `QUICKSTART.md`
- [ ] 已閱讀 `README.md`
- [ ] 了解 `handoff.md` 的作用
- [ ] 知道如何查看 `artifacts/` 中的產出物

### Kiro 設定
- [ ] Kiro 已安裝並運作正常
- [ ] Agent Hooks 功能已啟用（如果使用自動觸發）
- [ ] #Codebase 索引已建立（用於程式碼搜尋）

## 📝 開始新任務檢查清單

每次開始新任務時：

### 任務準備
- [ ] 清楚了解任務需求
- [ ] 準備好任務描述
- [ ] 確定驗收標準
- [ ] 設定任務 ID（例如 TASK-001）

### 編輯 handoff.md
- [ ] 填入任務描述
- [ ] 設定當前角色為 `issue-analyst`
- [ ] 設定狀態為 `pending`
- [ ] 填入任務 ID
- [ ] 清空或重置角色進度

### 啟動流程
- [ ] 儲存 `handoff.md`
- [ ] 執行第一個角色（Issue Analyst）
- [ ] 確認 hook 正常觸發（或手動執行下一個角色）

## 🔍 執行過程檢查清單

在流程執行過程中：

### 監控進度
- [ ] 定期檢查 `handoff.md` 的角色進度
- [ ] 查看 `artifacts/` 中新產生的報告
- [ ] 確認每個角色都產生了對應的 artifact

### 品質檢查
- [ ] Issue Analyst 的需求分析是否清晰
- [ ] Code Archaeologist 是否找到相關程式碼
- [ ] Solution Architect 的方案是否合理
- [ ] Build Engineer 是否成功設定環境
- [ ] Implementation Specialist 的程式碼是否符合需求
- [ ] Test Engineer 的測試覆蓋率是否足夠
- [ ] QA Specialist 是否發現品質問題
- [ ] Documentation Specialist 的文件是否完整

### 錯誤處理
- [ ] 如果某個角色失敗，是否記錄在 `handoff.md`
- [ ] 是否了解失敗原因
- [ ] 是否知道如何重新執行失敗的角色

## ✅ 完成任務檢查清單

任務完成後：

### 產出物檢查
- [ ] `artifacts/` 包含所有 8 個報告
- [ ] `artifacts/pr.md` 已產生
- [ ] PR 描述內容完整且清晰
- [ ] 所有程式碼變更都已記錄

### 程式碼檢查
- [ ] 程式碼已實作
- [ ] 測試已撰寫並通過
- [ ] Linting 檢查通過
- [ ] 型別檢查通過（如適用）
- [ ] 文件已更新

### Git 操作
- [ ] 檢查 Git 分支是否正確
- [ ] 檢查變更的檔案
- [ ] 確認沒有不必要的檔案被修改
- [ ] 準備好提交訊息

### 提交 PR
- [ ] 執行 `git push`
- [ ] 在 GitHub 建立 PR
- [ ] 複製 `pr.md` 的內容到 PR 描述
- [ ] 設定適當的標籤和審查者
- [ ] 連結相關的 issue

## 🧹 清理檢查清單

任務完成並合併後：

### 可選清理
- [ ] 備份 `artifacts/`（如果需要）
- [ ] 清理舊的 artifacts
- [ ] 刪除測試分支（合併後）
- [ ] 更新本地主分支

### 記錄與改進
- [ ] 記錄任務完成時間
- [ ] 記錄遇到的問題
- [ ] 思考流程改進點
- [ ] 更新角色定義（如需要）

## 🔧 疑難排解檢查清單

遇到問題時：

### Hook 問題
- [ ] 檢查 `.kiro/hooks/multi-role-handoff.json` 是否存在
- [ ] 確認 hook 的 `enabled` 為 `true`
- [ ] 在 Kiro 的 Agent Hooks 面板檢查狀態
- [ ] 嘗試手動執行角色指令

### 角色執行問題
- [ ] 檢查 `handoff.md` 中的錯誤記錄
- [ ] 查看該角色的 artifact 是否產生
- [ ] 確認先前角色的 artifacts 都存在
- [ ] 檢查角色定義檔案是否正確

### 程式碼問題
- [ ] 確認 #Codebase 索引已建立
- [ ] 檢查相關程式碼是否存在
- [ ] 確認依賴套件已安裝
- [ ] 檢查建構指令是否正常

### 測試問題
- [ ] 確認測試框架已安裝
- [ ] 檢查測試指令是否正確
- [ ] 查看測試失敗的錯誤訊息
- [ ] 確認測試環境設定正確

## 📊 效能檢查清單

優化流程效能：

### 時間追蹤
- [ ] 記錄每個角色的執行時間
- [ ] 識別耗時最長的角色
- [ ] 分析是否可以優化

### 品質追蹤
- [ ] 記錄測試覆蓋率
- [ ] 記錄 linting 問題數量
- [ ] 記錄需要修正的次數

### 流程改進
- [ ] 識別重複的工作
- [ ] 思考可以自動化的部分
- [ ] 收集團隊回饋
- [ ] 定期更新角色定義

## 🎓 學習檢查清單

持續學習和改進：

### 第一週
- [ ] 完成至少一個簡單任務
- [ ] 了解每個角色的職責
- [ ] 熟悉 `handoff.md` 的使用

### 第一個月
- [ ] 完成至少 5 個任務
- [ ] 嘗試自訂角色定義
- [ ] 分享經驗給團隊

### 長期
- [ ] 建立團隊最佳實踐
- [ ] 整合到 CI/CD 流程
- [ ] 持續優化和改進

## 📋 快速參考

### 常用指令
```bash
# 查看 artifacts
ls -lt artifacts/

# 查看 PR 描述
cat artifacts/pr.md

# 檢查 handoff 狀態
cat handoff.md

# 備份 artifacts
tar -czf artifacts-backup-$(date +%Y%m%d).tar.gz artifacts/*.md
```

### 常用檔案路徑
- 任務交接：`.kiro/agents/handoff.md`
- 產出物：`.kiro/agents/artifacts/`
- Hook 設定：`.kiro/hooks/multi-role-handoff.json`
- 角色定義：`.kiro/agents/01-08-*.md`

---

💡 **提示**：將此檢查清單列印出來或加入書籤，每次使用時都可以快速檢查！
