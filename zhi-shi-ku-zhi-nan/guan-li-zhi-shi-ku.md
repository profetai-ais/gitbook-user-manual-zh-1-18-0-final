# 管理知識庫

## 簡介

> 注意：預設情況下，只有 AI Studio 管理員、AI Studio 領域使用者，以及具備知識庫清單權限（知識庫清單管理員、知識庫清單使用者）的使用者可以使用知識庫功能。若您無法使用知識庫，請向管理員確認您的權限。

「知識庫」是上層容器，底下會包含多個「知識」，而「數據集」則是配置在各個「知識」之下，因此目前使用「知識權限」作為名稱，是為了對應實際管理的對象，並維持整體命名一致性，英文名稱也會採用相同邏輯。

知識中的數據集歸納方式如下圖所示：

<figure><img src="../.gitbook/assets/image (153).png" alt=""><figcaption></figcaption></figure>

## **建立新知識**

### **手動建立知識**

<figure><img src="../.gitbook/assets/tw1164-image (6).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/tw1164-image (8).png" alt=""><figcaption></figcaption></figure>

1. 點選左側選單中的「知識庫」項目
2. 點擊畫面靠右上方的「添加」按鈕，選擇「+ 知識庫」
3. 在「名稱」欄位中輸入知識名稱後點擊右側按鈕建立多語言標籤，請參閱 [多國語言設定](guan-li-zhi-shi-ku.md#duo-guo-yu-yan-she-ding)
4. 在「描述」欄位中輸入知識描述後點擊右側按鈕建立多語言標籤，請參閱 [多國語言設定](guan-li-zhi-shi-ku.md#duo-guo-yu-yan-she-ding)
5. 點擊「嵌入模型」選單選擇此知識將文字轉成語意向量時使用的模型
6. 點擊「新增」按鈕完成新增

### 多國語言設定

<figure><img src="../.gitbook/assets/tw1164-image (9).png" alt=""><figcaption></figcaption></figure>

1. 點擊畫面的「地球」按鈕進行自動翻譯，使用者也可以手動編輯內容
2. 自動翻譯完成後點擊「儲存」按鈕，儲存內容

### **匯入知識**

<figure><img src="../.gitbook/assets/image (10).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (12).png" alt=""><figcaption></figcaption></figure>

1. 點選左側選單中的「知識庫」項目
2. 點擊畫面靠右上方的「添加」按鈕，選擇「+ 從裝置」
3. 在嵌入模型選擇模型
4. 選擇欲上傳的檔案
5. 點擊匯入按鈕，完成匯入

> 注意：點擊匯入按鈕後，系統會針對選取的模型進行測試，若測試成功，系統會直接使用選擇的模型進行上傳；若測試失敗，請改選其他可用模型，或確認該模型是否已正確設定、是否具備使用權限，以及模型服務是否可正常連線。確認後，點擊關閉按鈕關閉視窗

## 搜尋知識

<figure><img src="../.gitbook/assets/image (73).png" alt=""><figcaption></figcaption></figure>

知識庫清單的搜尋欄除了可以輸入知識名稱，也可以輸入數據集名稱。系統會列出含有該數據集的知識，方便在只記得檔案名稱時，快速找到它所在的知識，例如要替某個數據集設定存取權限時。

## 進入知識內頁

<figure><img src="../.gitbook/assets/image (68).png" alt=""><figcaption></figcaption></figure>

在知識庫清單中點擊知識名稱，會進入該知識的內頁，預設顯示「數據集」。知識的完整設定也在內頁中編輯。

## 快速編輯知識

<figure><img src="../.gitbook/assets/Snipaste_2026-10-22_18-08-10.png" alt=""><figcaption></figcaption></figure>

在知識庫清單中點擊該列的編輯按鈕，會開啟「編輯（知識名稱）」快速編輯視窗，可以查看或修改以下欄位：

| 欄位     | 說明                           |
| ------ | ---------------------------- |
| 啟用     | 切換知識的啟用狀態。                   |
| 知識庫 ID | 此知識的唯一識別碼，無法修改，可點擊右側的複製按鈕複製。 |
| 名稱     | 知識的名稱，可點擊右側地球按鈕設定多國語言。       |
| 描述     | 知識的描述，可點擊右側地球按鈕設定多國語言。       |

### 查看與複製知識庫 ID

<figure><img src="../.gitbook/assets/image (581).png" alt=""><figcaption></figcaption></figure>

串接知識庫 API 時，部分 API 需要帶入知識庫 ID（kbId）或數據集 ID（datasetId）。

1. 在知識庫清單中，點擊要查詢的知識的編輯按鈕。
2. 在「編輯（知識名稱）」視窗中找到「知識庫 ID」欄位，格式為 `kb_` 開頭的一串字元。
3. 點擊欄位右側的複製按鈕即可複製 ID。

數據集 ID 的查看方式相同，請在數據集清單中開啟該數據集的編輯視窗查看。

## 啟用與停用知識

<figure><img src="../.gitbook/assets/image (582).png" alt=""><figcaption></figcaption></figure>

知識庫清單的每一列都有啟用開關，可直接在清單上切換知識的啟用狀態，不需要進入知識的設定頁面。勾選多個知識後，也可一次切換它們的狀態。

## 查看使用中的 Agent

<figure><img src="../.gitbook/assets/kb-agent-in-use-button.png" alt=""><figcaption></figcaption></figure>

將滑鼠移到知識庫清單的任一列，點擊「使用中的 Agent」按鈕，可查看目前有哪些 Agent 使用這個知識。視窗會列出每個 Agent 的發布狀態、名稱與建立者。

<figure><img src="../.gitbook/assets/kb-agent-in-use-dialog.png" alt=""><figcaption></figcaption></figure>

> 注意：「使用中的 Agent」按鈕會依你對該知識的編輯或刪除權限顯示。

### 停用、刪除或更換嵌入模型前的提醒

<figure><img src="../.gitbook/assets/kb-affected-agents.png" alt=""><figcaption></figcaption></figure>

知識正被 Agent 使用時，進行下列動作前，系統會先列出「受影響的 Agent」，確認後才會繼續：

| 動作        | 系統行為                                        |
| --------- | ------------------------------------------- |
| 停用（單筆或批次） | 列出受影響的 Agent，並提醒停用後可能影響這些 Agent 的回應或相關任務    |
| 刪除（單筆或批次） | 列出受影響的 Agent，並提醒刪除後可能影響這些 Agent 的回應或相關任務    |
| 更換嵌入模型    | 列出受影響的 Agent，並提醒重建向量期間，這些 Agent 將無法從此知識檢索內容 |
| 啟用        | 不會檢查，直接啟用                                   |

沒有 Agent 使用時，停用會直接完成，不會再跳出確認；刪除則顯示一般的刪除確認。若系統暫時查不到是否有 Agent 使用（例如連線逾時），停用前仍會提醒「可能有 Agent 使用」，確認後才停用。

知識被刪除後，系統會自動把它從所有 Agent 的設定中移除，不需要先到各個 Agent 解除綁定。

> 注意：工作流程節點中對這個知識的引用不會自動移除，刪除後請到相關的工作流程檢查並更換。

## 權限

清單權限說明請參照 [模組權限角色介紹-知識庫清單權限](../ru-men-zhi-nan/quan-xian-gong-neng-jie-shao.md#zhi-shi-ku-qing-dan)。

權限設定說明請參照 [權限操作功能介紹- Root 權限](../ru-men-zhi-nan/quan-xian-cao-zuo-gong-neng-jie-shao.md#root-quan-xian)。

### 知識權限

角色權限說明請參照 [模組權限角色介紹-知識權限](../ru-men-zhi-nan/quan-xian-gong-neng-jie-shao.md#zhi-shi)。

權限設定說明請參照 [權限操作功能介紹- Object 角色權限](../ru-men-zhi-nan/quan-xian-cao-zuo-gong-neng-jie-shao.md#jue-se-quan-xian)。

### 數據集權限

角色權限說明請參照 [模組權限角色介紹-數據集權限](../ru-men-zhi-nan/quan-xian-gong-neng-jie-shao.md#shu-ju-ji)。

權限設定說明請參照 [權限操作功能介紹- Object 存取權限](../ru-men-zhi-nan/quan-xian-cao-zuo-gong-neng-jie-shao.md#cun-qu-quan-xian)。
