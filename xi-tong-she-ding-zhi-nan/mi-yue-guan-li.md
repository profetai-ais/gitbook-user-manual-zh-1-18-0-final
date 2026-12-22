---
description: 本頁面用於集中管理系統所需的金鑰（API Key）。透過此頁可新增、檢視與刪除金鑰，確保系統服務能安全且正確地運作。
---

# 金鑰

> 注意：此頁在 1.18.0 以前的介面名稱為「密鑰管理」，功能不變。

## 頁面導覽

在左側選單點選「系統設定」群組中的「金鑰」，畫面會顯示目前已建立的金鑰清單，欄位說明如下：

<figure><img src="../.gitbook/assets/image (756).png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th width="210">名稱</th><th>說明</th></tr></thead><tbody><tr><td>類型</td><td>金鑰類型（例如 SERPER、LiteLLM），代表此金鑰所對應的服務種類，各類型的用途請參照下方「金鑰類型」</td></tr><tr><td>名稱</td><td>金鑰名稱，用於識別此 API Key 的用途</td></tr><tr><td>金鑰</td><td>API Key 值，為安全考量僅以遮罩方式顯示</td></tr><tr><td>租戶 ID</td><td>所屬租戶識別碼</td></tr><tr><td>到期日</td><td>金鑰到期時間</td></tr><tr><td>建立者</td><td>建立者</td></tr><tr><td>建立日期</td><td>建立時間</td></tr><tr><td>修改日期</td><td>最後更新時間</td></tr></tbody></table>

每一列最右側有垃圾桶圖示，可刪除該金鑰。

### 金鑰類型

| 類型                   | 用途                                         |
| -------------------- | ------------------------------------------ |
| LiteLLM              | 系統模型閘道使用的金鑰，AI Studio 透過它呼叫各個模型            |
| Serper               | 網頁搜尋工具使用的金鑰                                |
| SkillsMP             | 技能市集搜尋與匯入技能時使用的金鑰                          |
| DATASOURCE\_READONLY | GenBI 資料來源的唯讀連線憑證，新增資料來源時由系統自動建立，無法在這個頁面新增 |

## 新增金鑰

<figure><img src="../.gitbook/assets/image (757).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (758).png" alt=""><figcaption></figcaption></figure>

1. 點擊右上角「+」後，會開啟「建立金鑰」設定視窗，請依序完成以下設定：
2. 類型：選擇金鑰類型。
3. 名稱：輸入此 API Key 的識別名稱，建議填寫具體用途（例如：`litellm api key`），以利後續管理。
4. API 金鑰：輸入實際的 API 金鑰內容。
   * 欄位預設為隱藏顯示
   * 可透過右側「眼睛」圖示切換顯示 / 隱藏
5. 確認送出：設定完成後，點擊「建立」以儲存金鑰；若不儲存則可點擊「取消」取消操作。

## 刪除金鑰

<figure><img src="../.gitbook/assets/image (759).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (760).png" alt=""><figcaption></figcaption></figure>

1. 點擊該列最右側的垃圾桶圖示
2. 點選確認後執行刪除動作，該金鑰會立即從清單中移除

### **注意事項**

* **刪除後的金鑰無法復原**
* 若該 API Key 正被系統或流程使用中，刪除後可能導致相關功能無法正常運作
* 建議在刪除前，先確認該金鑰已不再被任何服務或流程引用
