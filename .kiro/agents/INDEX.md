# Multi-Role Pattern 文件索引

## 📚 快速導航

### 🚀 新手入門
- **[QUICKSTART.md](QUICKSTART.md)** - 5 分鐘快速開始指南
- **[README.md](README.md)** - 系統完整說明
- **[EXAMPLE.md](EXAMPLE.md)** - 完整使用範例
- **[TEST-TASK.md](TEST-TASK.md)** - 測試任務範例
- **[CHECKLIST.md](CHECKLIST.md)** - 完整檢查清單

### 📖 詳細文件
- **[USAGE.md](USAGE.md)** - 詳細使用指南和最佳實踐
- **[WORKFLOW.md](WORKFLOW.md)** - 流程圖和視覺化說明
- **[STRUCTURE.md](STRUCTURE.md)** - 檔案結構說明

### 🎯 核心檔案
- **[handoff.md](handoff.md)** - 任務交接文件（開始任務時編輯此檔案）
- **[artifacts/](artifacts/)** - 產出物資料夾

### 👥 角色定義
1. **[01-issue-analyst.md](01-issue-analyst.md)** - Issue Analyst（問題分析師）
2. **[02-code-archaeologist.md](02-code-archaeologist.md)** - Code Archaeologist（程式碼考古學家）
3. **[03-solution-architect.md](03-solution-architect.md)** - Solution Architect（解決方案架構師）
4. **[04-build-engineer.md](04-build-engineer.md)** - Build Engineer（建構工程師）
5. **[05-implementation-specialist.md](05-implementation-specialist.md)** - Implementation Specialist（實作專家）
6. **[06-test-engineer.md](06-test-engineer.md)** - Test Engineer（測試工程師）
7. **[07-qa-specialist.md](07-qa-specialist.md)** - QA Specialist（品質保證專家）
8. **[08-documentation-specialist.md](08-documentation-specialist.md)** - Documentation Specialist（文件專家）

### ⚙️ 設定檔案
- **[../.kiro/hooks/multi-role-handoff.json](../.kiro/hooks/multi-role-handoff.json)** - Agent Hook 設定

## 🎯 依使用情境選擇文件

### 我是第一次使用
👉 閱讀順序：
1. [QUICKSTART.md](QUICKSTART.md) - 快速了解如何開始
2. [EXAMPLE.md](EXAMPLE.md) - 看一個完整範例
3. [handoff.md](handoff.md) - 開始你的第一個任務

### 我想深入了解系統
👉 閱讀順序：
1. [README.md](README.md) - 系統架構和運作方式
2. [WORKFLOW.md](WORKFLOW.md) - 詳細的流程圖
3. 各個角色的定義檔案

### 我遇到問題
👉 查看：
1. [USAGE.md](USAGE.md) 的「疑難排解」章節
2. [QUICKSTART.md](QUICKSTART.md) 的「疑難排解」章節
3. 相關角色的定義檔案

### 我想自訂流程
👉 編輯：
1. 各角色的 `.md` 檔案 - 調整角色行為
2. [multi-role-handoff.json](../.kiro/hooks/multi-role-handoff.json) - 調整 hook 設定
3. [handoff.md](handoff.md) - 調整工作流程

## 📊 文件類型說明

| 文件類型 | 用途 | 是否需要編輯 |
|---------|------|------------|
| `README.md` | 系統說明 | ❌ 不需要 |
| `QUICKSTART.md` | 快速開始 | ❌ 不需要 |
| `USAGE.md` | 使用指南 | ❌ 不需要 |
| `EXAMPLE.md` | 範例 | ❌ 不需要 |
| `WORKFLOW.md` | 流程圖 | ❌ 不需要 |
| `INDEX.md` | 索引（本檔案） | ❌ 不需要 |
| `handoff.md` | 任務交接 | ✅ 每次任務都要編輯 |
| `01-08-*.md` | 角色定義 | 🔧 可選：自訂角色行為 |
| `artifacts/*.md` | 產出物 | ❌ 由系統自動產生 |

## 🔍 快速搜尋

### 我想知道...

**如何開始一個新任務？**
→ [QUICKSTART.md](QUICKSTART.md) 步驟 2

**每個角色做什麼？**
→ [README.md](README.md) 的「角色列表」章節

**如何手動控制流程？**
→ [USAGE.md](USAGE.md) 的「手動控制」章節

**產出物的格式是什麼？**
→ 查看各角色定義檔案的「產出物格式」章節

**如何設定 agent hook？**
→ [multi-role-handoff.json](../.kiro/hooks/multi-role-handoff.json)

**整個流程需要多久？**
→ [WORKFLOW.md](WORKFLOW.md) 的「時間估算」章節

**如何處理錯誤？**
→ [WORKFLOW.md](WORKFLOW.md) 的「錯誤處理流程」章節

## 📝 常用指令速查

### 啟動各角色的指令

```bash
# Issue Analyst
請以 Issue Analyst 的身份，分析 handoff.md 中的任務需求，並產生問題分析報告。

# Code Archaeologist
請以 Code Archaeologist 的身份，分析程式碼庫中與任務相關的現有實作，並產生程式碼分析報告。

# Solution Architect
請以 Solution Architect 的身份，設計解決方案並推薦最佳實作方式，產生解決方案設計文件。

# Build Engineer
請以 Build Engineer 的身份，設定開發環境並建立新分支，產生建構設定報告。

# Implementation Specialist
請以 Implementation Specialist 的身份，根據解決方案設計實作功能，並產生實作報告。

# Test Engineer
請以 Test Engineer 的身份，撰寫並執行測試，產生測試結果報告。

# QA Specialist
請以 QA Specialist 的身份，執行品質檢查並產生品質保證報告。

# Documentation Specialist
請以 Documentation Specialist 的身份，更新相關文件並產生 PR 描述。
```

### 查看產出物

```bash
# 列出所有產出物
ls -lt artifacts/

# 查看 PR 描述
cat artifacts/pr.md

# 查看特定報告
cat artifacts/01-issue-analysis.md
```

## 🎓 學習路徑

### 初學者（0-1 小時）
1. ✅ 閱讀 [QUICKSTART.md](QUICKSTART.md)
2. ✅ 執行一個簡單任務
3. ✅ 查看產生的 artifacts

### 進階使用者（1-3 小時）
1. ✅ 閱讀 [README.md](README.md) 和 [WORKFLOW.md](WORKFLOW.md)
2. ✅ 執行一個複雜任務
3. ✅ 了解每個角色的詳細定義

### 專家級（3+ 小時）
1. ✅ 自訂角色定義
2. ✅ 調整 hook 設定
3. ✅ 整合到團隊工作流程

## 💡 提示

- 📌 將此檔案加入書籤，方便快速查找
- 🔖 使用 Ctrl+F 搜尋關鍵字
- 📚 建議按順序閱讀文件，從 QUICKSTART 開始
- 🎯 遇到問題時，先查看相關章節的「疑難排解」

## 🆘 需要幫助？

如果在文件中找不到答案：
1. 檢查 [USAGE.md](USAGE.md) 的疑難排解章節
2. 查看 [EXAMPLE.md](EXAMPLE.md) 的完整範例
3. 檢查各角色定義檔案的詳細說明
