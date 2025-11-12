# Multi-Role Pattern 檔案結構

## 📁 完整檔案結構

```
.kiro/
├── agents/                                    # Multi-Role Pattern 主資料夾
│   ├── artifacts/                            # 產出物資料夾
│   │   └── README.md                         # Artifacts 說明文件
│   │
│   ├── 01-issue-analyst.md                   # 角色 1：問題分析師
│   ├── 02-code-archaeologist.md              # 角色 2：程式碼考古學家
│   ├── 03-solution-architect.md              # 角色 3：解決方案架構師
│   ├── 04-build-engineer.md                  # 角色 4：建構工程師
│   ├── 05-implementation-specialist.md       # 角色 5：實作專家
│   ├── 06-test-engineer.md                   # 角色 6：測試工程師
│   ├── 07-qa-specialist.md                   # 角色 7：品質保證專家
│   ├── 08-documentation-specialist.md        # 角色 8：文件專家
│   │
│   ├── handoff.md                            # 任務交接文件（核心）
│   │
│   ├── README.md                             # 系統完整說明
│   ├── INDEX.md                              # 文件索引
│   ├── QUICKSTART.md                         # 快速開始指南
│   ├── USAGE.md                              # 詳細使用指南
│   ├── EXAMPLE.md                            # 完整使用範例
│   ├── WORKFLOW.md                           # 流程圖和視覺化
│   ├── CHECKLIST.md                          # 完整檢查清單
│   ├── TEST-TASK.md                          # 測試任務範例
│   ├── STRUCTURE.md                          # 檔案結構說明（本檔案）
│   └── .gitignore                            # Git 忽略設定
│
└── hooks/                                     # Agent Hooks 資料夾
    └── multi-role-handoff.json               # 自動觸發 hook 設定
```

## 📄 檔案說明

### 核心檔案

| 檔案 | 大小 | 用途 | 使用頻率 |
|------|------|------|---------|
| `handoff.md` | ~2 KB | 任務交接和進度追蹤 | 每次任務 |
| `artifacts/` | 變動 | 存放所有產出物 | 每次任務 |

### 角色定義檔案（8 個）

| 檔案 | 大小 | 角色 | 順序 |
|------|------|------|------|
| `01-issue-analyst.md` | ~3 KB | Issue Analyst | 1 |
| `02-code-archaeologist.md` | ~3 KB | Code Archaeologist | 2 |
| `03-solution-architect.md` | ~4 KB | Solution Architect | 3 |
| `04-build-engineer.md` | ~4 KB | Build Engineer | 4 |
| `05-implementation-specialist.md` | ~5 KB | Implementation Specialist | 5 |
| `06-test-engineer.md` | ~4 KB | Test Engineer | 6 |
| `07-qa-specialist.md` | ~4 KB | QA Specialist | 7 |
| `08-documentation-specialist.md` | ~5 KB | Documentation Specialist | 8 |

**總大小**：約 32 KB

### 文件檔案

| 檔案 | 大小 | 用途 | 目標讀者 |
|------|------|------|---------|
| `README.md` | ~5 KB | 系統完整說明 | 所有使用者 |
| `INDEX.md` | ~6 KB | 文件索引和導航 | 所有使用者 |
| `QUICKSTART.md` | ~4 KB | 快速開始指南 | 新手 |
| `USAGE.md` | ~6 KB | 詳細使用指南 | 進階使用者 |
| `EXAMPLE.md` | ~7 KB | 完整使用範例 | 新手和進階使用者 |
| `WORKFLOW.md` | ~6 KB | 流程圖和視覺化 | 所有使用者 |
| `CHECKLIST.md` | ~6 KB | 完整檢查清單 | 所有使用者 |
| `TEST-TASK.md` | ~5 KB | 測試任務範例 | 新手 |
| `STRUCTURE.md` | ~3 KB | 檔案結構說明 | 所有使用者 |

**總大小**：約 48 KB

### 設定檔案

| 檔案 | 大小 | 用途 |
|------|------|------|
| `.gitignore` | ~0.2 KB | Git 忽略設定 |
| `../hooks/multi-role-handoff.json` | ~0.5 KB | Agent Hook 設定 |

## 📊 檔案類型分布

```
角色定義檔案 (8 個)    ████████████████████ 40%
文件檔案 (9 個)        ████████████████████████████ 55%
核心檔案 (2 個)        ████ 3%
設定檔案 (2 個)        ██ 2%
```

## 🎯 檔案使用指南

### 新手必讀（按順序）

1. **INDEX.md** - 了解所有文件
2. **QUICKSTART.md** - 快速開始
3. **TEST-TASK.md** - 執行測試任務
4. **EXAMPLE.md** - 查看完整範例

### 日常使用

1. **handoff.md** - 每次任務都要編輯
2. **artifacts/** - 查看產出物
3. **CHECKLIST.md** - 檢查任務進度

### 進階自訂

1. **01-08-*.md** - 自訂角色定義
2. **../hooks/multi-role-handoff.json** - 調整 hook 設定
3. **USAGE.md** - 了解進階功能

## 💾 儲存空間

### 初始安裝

```
總大小：約 85 KB
- 角色定義：32 KB
- 文件：48 KB
- 設定：1 KB
- 其他：4 KB
```

### 執行一個任務後

```
新增大小：約 85-175 KB (artifacts)
- 8 個報告檔案：80-170 KB
- pr.md：5-10 KB
```

### 建議

- ✅ 將所有檔案加入版本控制（包含 artifacts）
- ✅ 定期清理舊的 artifacts（可選）
- ✅ 使用 tar 備份重要的 artifacts

## 🔄 檔案更新頻率

| 檔案類型 | 更新頻率 | 更新者 |
|---------|---------|--------|
| `handoff.md` | 每次任務 | 使用者 + 系統 |
| `artifacts/*.md` | 每次任務 | 系統 |
| 角色定義 | 偶爾 | 使用者（自訂） |
| 文件 | 很少 | 維護者 |
| 設定檔案 | 很少 | 使用者（自訂） |

## 📦 版本控制建議

### 建議加入 Git

```bash
git add .kiro/agents/
git add .kiro/hooks/
```

### 可選忽略

如果不想追蹤工作過程，可以在 `.gitignore` 中加入：

```
.kiro/agents/artifacts/
```

但建議保留 artifacts 作為開發記錄。

## 🔍 快速查找

### 我想找...

**如何開始？**
→ `QUICKSTART.md`

**完整範例？**
→ `EXAMPLE.md`

**所有文件列表？**
→ `INDEX.md`

**檢查清單？**
→ `CHECKLIST.md`

**流程圖？**
→ `WORKFLOW.md`

**角色定義？**
→ `01-08-*.md`

**測試任務？**
→ `TEST-TASK.md`

**檔案結構？**
→ `STRUCTURE.md`（本檔案）

## 🛠️ 維護建議

### 定期檢查

- [ ] 每月檢查文件是否需要更新
- [ ] 每季檢查角色定義是否需要調整
- [ ] 定期清理舊的 artifacts

### 備份策略

```bash
# 每週備份
tar -czf multi-role-backup-$(date +%Y%m%d).tar.gz .kiro/agents/

# 每月完整備份
tar -czf multi-role-full-backup-$(date +%Y%m).tar.gz .kiro/
```

### 更新流程

1. 測試變更（使用 TEST-TASK.md）
2. 更新相關文件
3. 通知團隊成員
4. 收集回饋並改進

## 📈 擴展性

### 新增角色

1. 建立新的角色定義檔案（例如 `09-security-specialist.md`）
2. 更新 `README.md` 的角色列表
3. 更新 `handoff.md` 的角色進度
4. 調整前後角色的 `next_role` 設定

### 新增文件

1. 建立新文件
2. 更新 `INDEX.md`
3. 在相關文件中加入連結

### 整合其他工具

- CI/CD 整合
- Slack 通知
- Jira 整合
- 自訂報告格式

## 🎓 學習路徑

### 第 1 天
閱讀：`INDEX.md` → `QUICKSTART.md` → `TEST-TASK.md`

### 第 1 週
閱讀：`README.md` → `EXAMPLE.md` → `WORKFLOW.md`
實作：完成 2-3 個簡單任務

### 第 1 個月
閱讀：`USAGE.md` → 各角色定義
實作：完成 5-10 個任務，嘗試自訂

---

💡 **提示**：將此檔案作為系統架構的參考文件！
