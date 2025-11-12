# 測試任務範例

這是一個簡單的測試任務，用於驗證 Multi-Role Pattern 系統是否正常運作。

## 測試任務：新增 Hello World 函式

### 任務描述

建立一個簡單的 `helloWorld` 函式，用於測試 Multi-Role Pattern 工作流程。

**需求**：
1. 建立一個 `helloWorld()` 函式
2. 函式接受一個可選的 `name` 參數
3. 如果提供 name，返回 "Hello, {name}!"
4. 如果沒有提供 name，返回 "Hello, World!"
5. 撰寫單元測試

**驗收標準**：
- ✅ `helloWorld()` 返回 "Hello, World!"
- ✅ `helloWorld("Alice")` 返回 "Hello, Alice!"
- ✅ 測試覆蓋率 100%
- ✅ 通過 linting 檢查

### 如何使用此測試任務

#### 方法 1：複製到 handoff.md

```bash
# 將此任務描述複製到 handoff.md
cp TEST-TASK.md handoff-backup.md  # 備份原始 handoff.md
```

然後編輯 `handoff.md`：

```markdown
# Handoff Document

## 當前狀態
- **當前角色**: issue-analyst
- **狀態**: pending
- **任務 ID**: TEST-001
- **開始時間**: 2025-11-13

## 任務描述
建立一個簡單的 `helloWorld` 函式，用於測試 Multi-Role Pattern 工作流程。

**需求**：
1. 建立一個 `helloWorld()` 函式
2. 函式接受一個可選的 `name` 參數
3. 如果提供 name，返回 "Hello, {name}!"
4. 如果沒有提供 name，返回 "Hello, World!"
5. 撰寫單元測試

**驗收標準**：
- ✅ `helloWorld()` 返回 "Hello, World!"
- ✅ `helloWorld("Alice")` 返回 "Hello, Alice!"
- ✅ 測試覆蓋率 100%
- ✅ 通過 linting 檢查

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

#### 方法 2：直接在 Kiro 中執行

在 Kiro 中執行：

```
我想測試 Multi-Role Pattern 系統。請以 Issue Analyst 的身份，分析以下任務需求並產生問題分析報告：

任務：建立一個簡單的 helloWorld 函式
需求：
1. 建立一個 helloWorld() 函式
2. 函式接受一個可選的 name 參數
3. 如果提供 name，返回 "Hello, {name}!"
4. 如果沒有提供 name，返回 "Hello, World!"
5. 撰寫單元測試

驗收標準：
- helloWorld() 返回 "Hello, World!"
- helloWorld("Alice") 返回 "Hello, Alice!"
- 測試覆蓋率 100%
- 通過 linting 檢查
```

### 預期結果

完成後，你應該會看到：

1. **artifacts 資料夾**包含 8 個報告檔案
2. **pr.md** 包含完整的 PR 描述
3. **新的程式碼檔案**（例如 `src/utils/helloWorld.ts`）
4. **測試檔案**（例如 `test/helloWorld.test.ts`）

### 驗證系統運作

檢查以下項目：

```bash
# 1. 檢查 artifacts 是否都產生了
ls -la artifacts/
# 應該看到 8 個 .md 檔案和 pr.md

# 2. 檢查 handoff.md 是否更新
cat handoff.md
# 所有角色應該都標記為完成 ✅

# 3. 查看 PR 描述
cat artifacts/pr.md
# 應該包含完整的 PR 資訊

# 4. 檢查程式碼是否產生
# 根據你的專案結構，檢查相應的檔案
```

### 預期執行時間

這個簡單任務應該在 **15-30 分鐘**內完成（取決於系統回應速度）：

- Issue Analyst: 2-3 分鐘
- Code Archaeologist: 2-3 分鐘
- Solution Architect: 3-5 分鐘
- Build Engineer: 2-3 分鐘
- Implementation Specialist: 3-5 分鐘
- Test Engineer: 3-5 分鐘
- QA Specialist: 2-3 分鐘
- Documentation Specialist: 2-3 分鐘

### 如果測試失敗

1. **檢查 hook 設定**
   ```bash
   cat ../.kiro/hooks/multi-role-handoff.json
   ```

2. **手動執行下一個角色**
   如果自動觸發失敗，可以手動執行每個角色的指令

3. **查看錯誤訊息**
   檢查 `handoff.md` 中的錯誤記錄

### 清理測試資料

測試完成後，可以清理：

```bash
# 備份 artifacts（可選）
tar -czf test-artifacts-backup.tar.gz artifacts/*.md

# 清理 artifacts
rm artifacts/*.md

# 恢復原始 handoff.md
mv handoff-backup.md handoff.md

# 刪除測試產生的程式碼（如果需要）
# git checkout -- src/utils/helloWorld.ts
# git checkout -- test/helloWorld.test.ts
```

## 成功標準

如果看到以下結果，表示系統運作正常：

✅ 所有 8 個角色都完成了任務
✅ artifacts 資料夾包含所有報告
✅ pr.md 產生且內容完整
✅ 程式碼和測試檔案都已建立
✅ 測試通過
✅ Linting 通過

恭喜！你的 Multi-Role Pattern 系統已經準備就緒！🎉
