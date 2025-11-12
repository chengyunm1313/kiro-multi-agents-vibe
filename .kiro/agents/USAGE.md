# Multi-Role Pattern 使用指南

## 快速開始

### 1. 初始化新任務

編輯 `.kiro/agents/handoff.md`，填入任務描述：

```markdown
## 任務描述
實作使用者登入功能，包含：
- 使用者名稱和密碼驗證
- JWT token 產生
- 登入狀態管理
- 錯誤處理
```

### 2. 啟動第一個角色

儲存 `handoff.md` 後，在 Kiro 中執行：

```
請以 Issue Analyst 的身份，分析 handoff.md 中的任務需求，並產生問題分析報告。
```

或者，如果 agent hook 已啟用，儲存檔案後會自動觸發。

### 3. 自動流程

每個角色完成後會：
1. 在 `artifacts/` 產生報告
2. 更新 `handoff.md` 標記完成
3. 自動觸發下一個角色（透過 hook）

### 4. 完成後

所有角色完成後，會產生 `artifacts/pr.md`，包含完整的 PR 描述。

執行：
```bash
git push
```

然後在 GitHub 建立 PR，複製 `pr.md` 的內容。

## 手動控制

### 跳過某個角色

在 `handoff.md` 中手動標記該角色為完成，並指定下一個角色。

### 重新執行某個角色

1. 刪除該角色的 artifact
2. 在 `handoff.md` 中將該角色狀態改為 pending
3. 儲存檔案觸發 hook

### 暫停流程

在 `handoff.md` 中將當前角色狀態設為 `paused`。

## 角色執行指令

### Issue Analyst
```
請以 Issue Analyst 的身份，分析 handoff.md 中的任務需求，並產生問題分析報告。
```

### Code Archaeologist
```
請以 Code Archaeologist 的身份，分析程式碼庫中與任務相關的現有實作，並產生程式碼分析報告。
```

### Solution Architect
```
請以 Solution Architect 的身份，設計解決方案並推薦最佳實作方式，產生解決方案設計文件。
```

### Build Engineer
```
請以 Build Engineer 的身份，設定開發環境並建立新分支，產生建構設定報告。
```

### Implementation Specialist
```
請以 Implementation Specialist 的身份，根據解決方案設計實作功能，並產生實作報告。
```

### Test Engineer
```
請以 Test Engineer 的身份，撰寫並執行測試，產生測試結果報告。
```

### QA Specialist
```
請以 QA Specialist 的身份，執行品質檢查並產生品質保證報告。
```

### Documentation Specialist
```
請以 Documentation Specialist 的身份，更新相關文件並產生 PR 描述。
```

## 疑難排解

### Hook 沒有觸發

1. 檢查 `.kiro/hooks/multi-role-handoff.json` 是否存在
2. 確認 hook 的 `enabled` 設為 `true`
3. 在 Kiro 的 Agent Hooks 面板中檢查 hook 狀態

### 角色執行失敗

1. 檢查 `handoff.md` 中的錯誤記錄
2. 查看該角色的 artifact 是否產生
3. 手動執行該角色的指令進行除錯

### 找不到先前的報告

確認 `artifacts/` 資料夾中有先前角色的報告檔案。

## 最佳實踐

1. **清晰的任務描述**：在 handoff.md 中提供詳細的需求描述
2. **檢查每個階段**：雖然是自動化流程，但建議檢查每個角色的產出
3. **保留 artifacts**：不要刪除 artifacts 資料夾，它是完整的工作記錄
4. **版本控制**：將 artifacts 加入 git，作為開發過程的文件
5. **自訂角色**：可以根據專案需求調整角色定義

## 進階使用

### 自訂角色順序

編輯各角色 md 檔案的 `next_role` 欄位。

### 新增自訂角色

1. 在 `.kiro/agents/` 建立新的角色 md 檔案
2. 遵循現有角色的格式
3. 更新 `README.md` 和 `handoff.md`

### 整合 CI/CD

可以在 CI/CD 流程中自動執行某些角色，例如 Test Engineer 和 QA Specialist。
