Task 1 - Please write down all the use cases either in text or diagram you can think for Phase I and Phase II requirement separately.

### Use cases：
**第一階段：**
1. 使用者可分為兩種角色，RD 與 QA，並擁有不同的權限  
    - QA 只能新增 / 編輯 / 刪除 票，不能標記“完成”
    - RD 只能標記此票為“完成”，不能新增 / 編輯 / 刪除 票
2. 一張票有兩個欄位，分別為 Summary field and Description filed
3. QA 在新增票時，Summary field and Description filed，這兩個欄位為必填。

**第二階段：**
1. 新增一種使用者角色 PM，此角色權限可以新增 type 為 “Feature Request” 的票，只有 RD 可以標記“完成”
2. 新增票的欄位，Severity and Priority，
3. QA 可以新增 type 為  “Test Case”的票，並且能標記為”完成”，其他角色只有“讀取”的權限
4. 新增一種使用者角色 “Administrator”，可以管理全部的員工包含創建使用者，並賦予角色為 QA, RD and PM