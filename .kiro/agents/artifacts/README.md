# Artifacts 資料夾

這個資料夾用於存放 Multi-Role Pattern 工作流程中每個角色產生的報告和產出物。

## 檔案說明

| 檔案 | 產生角色 | 內容 |
|------|---------|------|
| `01-issue-analysis.md` | Issue Analyst | 問題分析報告，包含需求分析和驗收標準 |
| `02-code-analysis.md` | Code Archaeologist | 程式碼分析報告，包含現有功能盤點和依賴關係 |
| `03-solution-design.md` | Solution Architect | 解決方案設計文件，包含多個方案和推薦選項 |
| `04-build-setup.md` | Build Engineer | 建構設定報告，包含環境設定和分支資訊 |
| `05-implementation.md` | Implementation Specialist | 實作記錄，包含程式碼變更和技術決策 |
| `06-test-results.md` | Test Engineer | 測試結果報告，包含測試覆蓋率和測試案例 |
| `07-qa-report.md` | QA Specialist | 品質保證報告，包含 linting 和安全性檢查結果 |
| `08-documentation.md` | Documentation Specialist | 文件更新記錄 |
| `pr.md` | Documentation Specialist | 完整的 PR 描述，可直接用於 GitHub PR |

## 使用方式

### 查看最新報告

```bash
# 列出所有報告（按時間排序）
ls -lt

# 查看特定報告
cat 01-issue-analysis.md
```

### 搜尋特定內容

```bash
# 在所有報告中搜尋關鍵字
grep -r "關鍵字" .

# 搜尋特定類型的資訊
grep -r "風險" .
grep -r "建議" .
```

### 產生摘要

```bash
# 查看所有報告的標題
grep -h "^#" *.md
```

## 版本控制建議

### 建議加入版本控制

將 artifacts 加入 git 可以：
- 保留完整的開發過程記錄
- 方便團隊成員了解決策過程
- 作為專案文件的一部分

```bash
git add .kiro/agents/artifacts/
git commit -m "Add development artifacts for TASK-XXX"
```

### 如果不想加入版本控制

在 `.kiro/agents/.gitignore` 中取消註解：

```
artifacts/
```

## 清理舊的 Artifacts

完成 PR 合併後，可以清理舊的 artifacts：

```bash
# 備份（可選）
tar -czf artifacts-backup-$(date +%Y%m%d).tar.gz *.md

# 清理
rm *.md
```

或者保留作為歷史記錄。

## 注意事項

- 每個任務會產生一組新的 artifacts
- 建議為每個任務使用不同的任務 ID
- 可以在檔案名稱中加入任務 ID，例如：`01-issue-analysis-TASK-123.md`
- 定期檢查並清理不需要的舊檔案

## 範例結構

完成一個任務後，這個資料夾會包含：

```
artifacts/
├── 01-issue-analysis.md          (5-10 KB)
├── 02-code-analysis.md           (10-20 KB)
├── 03-solution-design.md         (15-30 KB)
├── 04-build-setup.md             (5-10 KB)
├── 05-implementation.md          (20-50 KB)
├── 06-test-results.md            (10-20 KB)
├── 07-qa-report.md               (10-15 KB)
├── 08-documentation.md           (5-10 KB)
└── pr.md                         (5-10 KB)
```

總大小約 85-175 KB，非常適合加入版本控制。
