# Multi-Role Pattern 快速啟動

## 🚀 5 分鐘快速開始

### 步驟 1：了解結構（1 分鐘）

```
.kiro/agents/
├── 01-issue-analyst.md              # 角色 1：問題分析師
├── 02-code-archaeologist.md         # 角色 2：程式碼考古學家
├── 03-solution-architect.md         # 角色 3：解決方案架構師
├── 04-build-engineer.md             # 角色 4：建構工程師
├── 05-implementation-specialist.md  # 角色 5：實作專家
├── 06-test-engineer.md              # 角色 6：測試工程師
├── 07-qa-specialist.md              # 角色 7：品質保證專家
├── 08-documentation-specialist.md   # 角色 8：文件專家
├── handoff.md                       # 任務交接文件（核心）
├── artifacts/                       # 產出物資料夾
└── README.md                        # 完整說明
```

### 步驟 2：編輯任務（2 分鐘）

開啟 `handoff.md`，填入你的任務：

```markdown
## 任務描述
[在此描述你的需求]

例如：
- 新增使用者註冊功能
- 修復購物車總價計算錯誤
- 優化首頁載入速度
```

### 步驟 3：啟動第一個角色（1 分鐘）

在 Kiro 中執行：

```
請以 Issue Analyst 的身份，分析 handoff.md 中的任務需求，並產生問題分析報告。
```

### 步驟 4：自動執行（自動）

每個角色完成後會自動觸發下一個角色，你只需要等待或監控進度。

### 步驟 5：提交 PR（1 分鐘）

所有角色完成後：

```bash
# 查看產生的 PR 描述
cat .kiro/agents/artifacts/pr.md

# 推送程式碼
git push

# 在 GitHub 建立 PR，複製 pr.md 的內容
```

## 🎯 第一次使用建議

### 簡單任務開始

建議從簡單的任務開始，例如：
- 新增一個工具函式
- 修復一個小 bug
- 更新文件

### 監控進度

在 `handoff.md` 中可以看到當前進度：

```markdown
## 角色進度
- [x] Issue Analyst ✅
- [x] Code Archaeologist ✅
- [ ] Solution Architect ⏳ (進行中)
- [ ] Build Engineer
...
```

### 檢查產出

每個角色完成後，檢查 `artifacts/` 資料夾中的報告：

```bash
# 查看最新的報告
ls -lt .kiro/agents/artifacts/
```

## 📖 進階功能

### 手動控制流程

如果需要手動控制，可以：

1. **暫停流程**：在 `handoff.md` 中將狀態改為 `paused`
2. **跳過角色**：手動標記某個角色為完成
3. **重新執行**：刪除 artifact 並重新觸發

### 自訂角色

可以編輯角色定義檔案來調整行為：

```markdown
# 編輯 05-implementation-specialist.md
# 調整角色職責、工作流程或產出格式
```

### 整合到團隊工作流程

1. 將 `.kiro/agents/` 加入版本控制
2. 團隊成員共用角色定義
3. 在 CI/CD 中自動執行測試和品質檢查角色

## 🔧 疑難排解

### Hook 沒有自動觸發

手動執行下一個角色的指令，例如：

```
請以 Code Archaeologist 的身份，分析程式碼庫中與任務相關的現有實作，並產生程式碼分析報告。
```

### 角色執行失敗

1. 查看 `handoff.md` 中的錯誤記錄
2. 檢查該角色的 artifact 是否產生
3. 修正問題後重新執行

### 找不到相關程式碼

確保使用 `#Codebase` 功能讓 Kiro 索引你的程式碼庫。

## 📚 更多資源

- `README.md` - 完整的系統說明
- `USAGE.md` - 詳細使用指南
- `EXAMPLE.md` - 完整範例
- `WORKFLOW.md` - 流程圖和視覺化說明
- 各角色的 `.md` 檔案 - 角色詳細定義

## 💡 提示

1. **清晰的需求**：在 `handoff.md` 中提供越詳細的需求，產出品質越好
2. **檢查每個階段**：雖然是自動化，但建議檢查關鍵階段的產出
3. **保留記錄**：`artifacts/` 是完整的開發記錄，建議加入版本控制
4. **迭代改進**：根據使用經驗調整角色定義和流程

## 🎉 開始使用

現在就編輯 `handoff.md` 開始你的第一個任務吧！
