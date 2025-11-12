# Multi-Role Pattern 工作流程

## 📖 文件導航

**新手？** 從這裡開始 👉 [QUICKSTART.md](QUICKSTART.md)

**完整文件索引** 👉 [INDEX.md](INDEX.md)

其他文件：
- [USAGE.md](USAGE.md) - 詳細使用指南
- [EXAMPLE.md](EXAMPLE.md) - 完整範例
- [WORKFLOW.md](WORKFLOW.md) - 流程圖

---

## 概述

Multi-Role Pattern 是一個自動化的開發工作流程，透過 8 個專屬角色的協作，從問題分析到程式碼實作、測試、品質保證，最後產生完整的 PR 文件。每個角色完成任務後會產生報告並更新 `handoff.md`，觸發下一個角色自動接棒。

## 角色列表

1. **Issue Analyst（問題分析師）** - 分析需求與問題背景
2. **Code Archaeologist（程式碼考古學家）** - 檢視現有程式碼庫
3. **Solution Architect（解決方案架構師）** - 提出解決方案
4. **Build Engineer（建構工程師）** - 設定開發環境
5. **Implementation Specialist（實作專家）** - 撰寫程式碼
6. **Test Engineer（測試工程師）** - 撰寫並執行測試
7. **Quality Assurance Specialist（品質保證專家）** - 驗證程式碼品質
8. **Documentation Specialist（文件專家）** - 更新相關文件

## 工作流程

```
Issue Analyst → Code Archaeologist → Solution Architect → Build Engineer 
    ↓
Implementation Specialist → Test Engineer → QA Specialist → Documentation Specialist
    ↓
產生 pr.md（準備提交 PR）
```

## 運作方式

### 1. 啟動流程
在 `handoff.md` 中設定初始任務資訊，指定第一個角色為 `issue-analyst`。

### 2. 角色接棒機制
- 每個角色完成任務後，會在 `artifacts/` 資料夾中產生報告
- 同時更新 `handoff.md`，標記當前角色為完成，並指定下一個角色
- `handoff.md` 的儲存變動會觸發 agent hook
- Hook 自動啟動下一個角色，並繼承所有先前的工作成果

### 3. 產出物
- **artifacts/** - 存放每個角色的報告
  - `01-issue-analysis.md` - 問題分析報告
  - `02-code-analysis.md` - 程式碼分析報告
  - `03-solution-design.md` - 解決方案設計
  - `04-build-setup.md` - 建構環境設定
  - `05-implementation.md` - 實作記錄
  - `06-test-results.md` - 測試結果
  - `07-qa-report.md` - 品質保證報告
  - `08-documentation.md` - 文件更新記錄
  - `pr.md` - 最終 PR 描述

### 4. 完成流程
當所有角色完成任務後，會自動產生 `pr.md`，包含完整的 PR 描述。使用者只需：
```bash
git push
# 然後在 GitHub 上建立 PR，複製 pr.md 的內容
```

## 使用方式

### 初始化新任務

編輯 `handoff.md`：

```markdown
# Handoff Document

## 當前狀態
- **當前角色**: issue-analyst
- **狀態**: pending
- **任務 ID**: TASK-001

## 任務描述
[在此描述需求或 GitHub issue 連結]

## 角色進度
- [ ] Issue Analyst
- [ ] Code Archaeologist
- [ ] Solution Architect
- [ ] Build Engineer
- [ ] Implementation Specialist
- [ ] Test Engineer
- [ ] Quality Assurance Specialist
- [ ] Documentation Specialist
```

儲存後，agent hook 會自動觸發第一個角色開始工作。

## Agent Hook 設定

在 `.kiro/hooks/` 中已設定 `multi-role-handoff.json`，當 `handoff.md` 儲存時自動觸發下一個角色。

## 注意事項

- 每個角色都會讀取 `artifacts/` 中的所有先前報告
- 如果某個角色失敗，會在 `handoff.md` 中標記錯誤狀態
- 可以手動編輯 `handoff.md` 來重新啟動特定角色
- 所有產出物都使用 Markdown 格式，方便閱讀和版本控制
