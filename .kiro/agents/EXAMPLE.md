# Multi-Role Pattern 範例

## 範例任務：實作使用者登入功能

### 步驟 1：編輯 handoff.md

```markdown
# Handoff Document

## 當前狀態
- **當前角色**: issue-analyst
- **狀態**: pending
- **任務 ID**: TASK-001
- **開始時間**: 2025-11-13 10:00:00

## 任務描述
實作使用者登入功能

**需求**：
1. 使用者可以使用 email 和密碼登入
2. 登入成功後產生 JWT token
3. Token 有效期為 24 小時
4. 登入失敗時顯示適當的錯誤訊息
5. 實作登入嘗試次數限制（5 次）

**驗收標準**：
- 正確的 email 和密碼可以成功登入
- 錯誤的憑證會返回 401 錯誤
- Token 可以用於後續的 API 請求
- 超過 5 次失敗嘗試會鎖定帳號 15 分鐘

## 角色進度
- [ ] Issue Analyst（問題分析師）
- [ ] Code Archaeologist（程式碼考古學家）
- [ ] Solution Architect（解決方案架構師）
- [ ] Build Engineer（建構工程師）
- [ ] Implementation Specialist（實作專家）
- [ ] Test Engineer（測試工程師）
- [ ] Quality Assurance Specialist（品質保證專家）
- [ ] Documentation Specialist（文件專家）
```

### 步驟 2：執行 Issue Analyst

在 Kiro 中執行：
```
請以 Issue Analyst 的身份，分析 handoff.md 中的任務需求，並產生問題分析報告。
```

**預期產出**：`artifacts/01-issue-analysis.md`

範例內容：
```markdown
# Issue Analysis Report

## 任務概述
實作使用者登入功能，包含 JWT 認證和安全機制。

## 需求分析
### 核心需求
- Email 和密碼驗證
- JWT token 產生和管理
- 登入嘗試限制機制
- 錯誤處理和使用者回饋

### 驗收標準
- 正確憑證可登入並獲得 token
- 錯誤憑證返回 401
- Token 可用於 API 認證
- 5 次失敗後鎖定 15 分鐘

## 問題分類
- **類型**: Feature（新功能）
- **優先級**: High
- **影響範圍**: 認證系統、API 安全

## 技術考量
- 需要密碼加密（bcrypt）
- JWT token 管理
- Redis 或記憶體儲存登入嘗試記錄
- 安全性最佳實踐

## 建議給下一個角色
Code Archaeologist 需要檢查：
- 現有的使用者模型
- 是否已有認證中介層
- 資料庫 schema
- 現有的安全機制
```

### 步驟 3：自動執行後續角色

Issue Analyst 完成後會更新 `handoff.md`：

```markdown
## 當前狀態
- **當前角色**: code-archaeologist
- **狀態**: pending

## 角色進度
- [x] Issue Analyst（問題分析師）✅ 2025-11-13 10:15:00
- [ ] Code Archaeologist（程式碼考古學家）
```

儲存後，hook 自動觸發 Code Archaeologist。

### 步驟 4：查看最終產出

所有角色完成後，`artifacts/pr.md` 會包含：

```markdown
# [Feature] 實作使用者登入功能

## 📋 變更摘要
新增使用者登入功能，包含 JWT 認證、密碼驗證和登入嘗試限制機制。

## 🎯 相關 Issue
Closes #123

## 🔧 變更內容

### 新增功能
- 使用者登入 API endpoint (`POST /api/auth/login`)
- JWT token 產生和驗證
- 登入嘗試限制（5 次失敗鎖定 15 分鐘）
- 密碼加密驗證

### 新增檔案
- `src/controllers/authController.ts` - 認證控制器
- `src/middleware/authMiddleware.ts` - JWT 驗證中介層
- `src/services/authService.ts` - 認證服務邏輯
- `src/utils/tokenManager.ts` - Token 管理工具

## 📝 技術細節

### 架構變更
- 新增認證模組
- 整合 JWT 認證流程
- 實作登入嘗試追蹤機制

### 實作重點
- 使用 bcrypt 進行密碼雜湊
- JWT token 有效期 24 小時
- Redis 儲存登入嘗試記錄
- 實作 rate limiting

## ✅ 測試

### 測試覆蓋率
- 整體覆蓋率: 95%
- 新增測試: 25 個

### 測試結果
- 單元測試: ✅ 20 通過
- 整合測試: ✅ 5 通過

## 🔍 品質檢查
- ✅ ESLint 通過
- ✅ TypeScript 型別檢查通過
- ✅ 無安全性問題

## 📚 文件更新
- [x] README 已更新（新增認證說明）
- [x] API 文件已更新
- [x] 範例程式碼已新增

## ✔️ 檢查清單
- [x] 程式碼已通過所有測試
- [x] 程式碼已通過 linting
- [x] 文件已更新
- [x] 已在本地環境測試
```

### 步驟 5：提交 PR

```bash
git push origin feature/TASK-001-user-login
```

然後在 GitHub 建立 PR，複製 `artifacts/pr.md` 的內容。

## 工作流程時間軸

```
10:00 - 開始任務，編輯 handoff.md
10:15 - Issue Analyst 完成
10:25 - Code Archaeologist 完成
10:40 - Solution Architect 完成
10:50 - Build Engineer 完成
11:30 - Implementation Specialist 完成
12:00 - Test Engineer 完成
12:15 - QA Specialist 完成
12:30 - Documentation Specialist 完成，產生 pr.md
12:35 - 提交 PR
```

整個流程約 2.5 小時完成，大部分時間在實作階段。

## 產出的檔案結構

```
.kiro/agents/
├── artifacts/
│   ├── 01-issue-analysis.md
│   ├── 02-code-analysis.md
│   ├── 03-solution-design.md
│   ├── 04-build-setup.md
│   ├── 05-implementation.md
│   ├── 06-test-results.md
│   ├── 07-qa-report.md
│   ├── 08-documentation.md
│   └── pr.md
└── handoff.md (已更新所有角色狀態)
```
