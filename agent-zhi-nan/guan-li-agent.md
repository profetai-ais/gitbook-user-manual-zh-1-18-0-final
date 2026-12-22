# 管理 Agent

## **Agent 的種類**

<figure><img src="../.gitbook/assets/image (659).png" alt=""><figcaption></figcaption></figure>

* **聊天 Agent** ：透過基礎問答直接與內部或外部大語言模型互動。建立時的「Agent 類型」選項名稱為「對話」。
* **工作流程 Agent**：可編排工作流程處理複雜的應用場景。

## **建立 Agent**

<figure><img src="../.gitbook/assets/image (663).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (694).png" alt=""><figcaption></figcaption></figure>

1. 點擊畫面右上方的「新增」按鈕，選擇「Agent」
2. 在彈出視窗中選擇「Agent 類型」
3. 「名稱」欄位中輸入Agent 名稱後點擊右側按鈕建立多語言標籤，請參閱 [多國語言設定](guan-li-agent.md#duo-guo-yu-yan-she-ding)
4. 「描述」欄位中輸入Agent 描述後點擊右側按鈕建立多語言標籤，請參閱 [多國語言設定](guan-li-agent.md#duo-guo-yu-yan-she-ding)
5. 點擊「標籤」選單選擇此 Agent 要帶入的標籤
6. 點擊「模型」選單選擇此 Agent 使用的大語言模型，可輸入關鍵字搜尋模型
7. 點擊「儲存」按鈕完成新增，系統自動進入 Agent 編輯畫面讓使用者完成設定

> 注意：Agent 建立後，「Agent 類型」無法變更；「模型」則可以在推論參數中隨時更換。

### 多國語言設定 <a href="#duo-guo-yu-yan-she-ding" id="duo-guo-yu-yan-she-ding"></a>

<figure><img src="../.gitbook/assets/image (749).png" alt=""><figcaption></figcaption></figure>

1. 點擊畫面的「地球」按鈕進行自動翻譯，使用者也可以手動編輯內容
2. 自動翻譯完成後點擊「確定」按鈕，儲存內容

> 注意：「模型」選單中的大語言模型選項請依實際安裝環境的配置為主，說明文件內呈現的選項僅供參考。

## 快速編輯 Agent

<figure><img src="../.gitbook/assets/image (48).png" alt=""><figcaption></figcaption></figure>

在 Agent 清單中點擊該列的編輯按鈕，會開啟快速編輯視窗，可修改名稱、描述、標籤，並直接切換「發布」開關。其他設定（例如推論參數、知識庫、工具）請點擊 Agent 名稱進入 Agent 內頁設定。

## 複製 Agent

<figure><img src="../.gitbook/assets/image (47).png" alt=""><figcaption></figcaption></figure>

1. 在 Agent 清單中，將滑鼠移到要複製的 Agent 列上，點擊「更多」，選擇「複製」。只有對這個 Agent 有編輯權限的人，才看得到「更多」選單。
2. 確認視窗會自動帶入原 Agent 的名稱，可直接修改成新的名稱，方便與原本的 Agent 區分。
3. 點擊確認後建立複製的 Agent；點擊取消則不會建立。

> 注意：複製時只會帶上你有使用權限的技能與子 Agent 綁定，沒有權限的綁定不會帶到複本。

## 查看使用中的 Agent

<figure><img src="../.gitbook/assets/agent-in-use-button.png" alt=""><figcaption></figcaption></figure>

Agent 可以在其他 Agent 的「協作」中被加入，當作子 Agent 使用。修改或刪除 Agent 前，可以先確認它被哪些 Agent 使用，避免影響這些 Agent 的回覆。

將滑鼠移到 Agent 清單的任一列，點擊「使用中的 Agent」按鈕，可查看目前有哪些 Agent 把這個 Agent 當作子 Agent 使用。

> 注意：需要有這個 Agent 的編輯或刪除權限，才會看到「使用中的 Agent」按鈕。

<figure><img src="../.gitbook/assets/agent-in-use-dialog.png" alt=""><figcaption></figcaption></figure>

視窗會列出每個上層 Agent 的發布狀態、名稱、建立者，以及它使用的子 Agent（SubAgents）。沒有任何 Agent 使用時，視窗會顯示沒有資料。

### 刪除使用中的 Agent

Agent 正被其他 Agent 當作子 Agent 使用時，仍然可以刪除。刪除前，系統會列出使用它的 Agent，並提示「此 Agent 目前被下列 Agent 當作 SubAgent 使用，刪除後這些 Agent 將無法再使用它。」，確認後才會刪除。

刪除後，系統會自動把它從這些 Agent 的「協作」中移除，不需要先到各個 Agent 手動移除。

> 注意：同時勾選上層 Agent 與它的子 Agent 一起刪除時，一起被刪除的上層 Agent 不會列在受影響的清單中。

## 匯出 / 匯入 Agent

匯出 / 匯入功能可用於備份 Agent 設定、在不同環境間搬移設定，或快速複製相似 Agent 以降低重複設定成本。

### 匯出 Agent

<figure><img src="../.gitbook/assets/image (660).png" alt=""><figcaption></figcaption></figure>

1. 前往 Agent 清單。
2. 將滑鼠移到要匯出的 Agent 列上，點擊「更多」。
3. 選擇「匯出」，系統會下載一個 proas 檔案。

只有對這個 Agent 有編輯權限的人，才看得到「更多」選單。

> 注意：匯出的檔案只會包含你有使用權限的技能與子 Agent。

### 匯入 Agent

<figure><img src="../.gitbook/assets/image (661).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (662).png" alt=""><figcaption></figcaption></figure>

1. 點擊「新增」按鈕，選擇「從裝置」
2. 點擊欄位選擇匯入的檔案
3. 點擊「確定」匯入指定的檔案

匯入時，技能與子 Agent 的綁定只會保留「仍然存在、而且你有使用權限」的項目，其他項目不會綁定，其餘設定照常匯入。匯入成功的訊息會逐項列出被略過的項目與原因（找不到或沒有權限）。

#### 套件匯入

平台管理員開啟匯入視窗時，會看到「檔案匯入」與「套件匯入」兩個分頁。「檔案匯入」就是上方匯入單一 Agent（`.proas`）的方式；「套件匯入」可以上傳 `.zip` 套件，一次匯入一個或多個 Agent，以及它們用到的模型、知識庫、Web App、工具群組、MCP 伺服器、工具與 Agent API Key。

1. 切換到「套件匯入」，選擇 `.zip` 檔案後點擊「下一步」。
2. 在「設定」步驟填寫下表欄位後點擊「下一步」。
3. 在「預覽」步驟確認每個 Agent 會一併匯入的項目，以及「套用的設定」，再點擊「匯入」。

| 欄位        | 說明                                                                                          |
| --------- | ------------------------------------------------------------------------------------------- |
| 對話模型、嵌入模型 | 匯入後要使用的對話模型與嵌入模型                                                                            |
| 衝突處理      | 已有相同名稱的檔案時怎麼處理：「建立新檔」會以新的 ID 與系統產生的名稱另建一份；「取代」會以匯入的檔案取代現有的；「略過」會保留現有的、不匯入                   |
| 權限擁有者     | 匯入後這些項目的擁有者                                                                                 |
| 權限成員（選填）  | 一併加入的成員，並選擇成員權限：「Function 管理員」可管理成員與所有設定；「Function 協作者」可管理與編輯，但無法刪除；「Function 使用者」只能在工作區中使用 |

<figure><img src="../.gitbook/assets/agent-package-import.png" alt=""><figcaption></figcaption></figure>

> 注意：以「建立新檔」或「取代」匯入的技能會先停用，並在這個環境重新掃描。掃描結果為綠燈、而且配置頁的「[掃描後自動啟用技能](../xi-tong-she-ding-zhi-nan/pei-zhi.md#sao-miao-hou-zi-dong-qi-yong-ji-neng)」已開啟時，技能才會自動啟用；否則需要手動啟用。

## 發布 Agent

<figure><img src="../.gitbook/assets/image (261).png" alt=""><figcaption></figcaption></figure>

所有類型的 Agent 首頁都共享 **基本設定** 區塊，其中包括 **啟用狀態** 的開關，以及用於更新 Agent 名稱和描述的 **設定** 按鈕。點擊設定按鈕會彈出以下對話方塊：

1. **Agent 發布狀態**：使用者可編輯 Agent 的啟用狀態，切換開關時會立即改變狀態。
2. **基本設定編輯**：能編輯最基本的名稱、描述及國際語言翻譯。

### 將 Agent 發布至工作空間

Agent 建立或儲存後，不會自動顯示在工作空間的探索。若希望工作空間內的其他使用者可以找到並使用該 Agent，必須先進入 Agent 設定，選擇「發布」並儲存設定。

* **未發布：** Agent 只會顯示在「我的 Agent」。
* **已發布：** Agent 會同時顯示在「我的 Agent」與「探索」，並顯示綠色發布燈號。

> 注意：已發布的 Agent 修改設定後，點擊「儲存」就會直接套用到所有使用者的對話，不需要重新發布。要調整正在使用中的 Agent 時，建議先用複製的 Agent 測試，確認沒問題再改回原本的 Agent。

### Agent **發布**狀態設定

<figure><img src="../.gitbook/assets/image (262).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (263).png" alt=""><figcaption></figcaption></figure>

1. 點擊發布狀態欄，打開介面
2. 點擊發布按鈕
3. 在「在工作空間對話」欄位點擊複製按鈕，可複製此 Agent 在工作空間對話視窗的網址，分享給使用者直接開啟對話
4. 點擊對話按鈕後，打開工作空間對話
5. 點擊未發佈按鈕可取消發佈

使用者透過「在工作空間對話」的網址開啟時，會進入工作空間並保留左側功能選單，詳見[工作空間概要](../gong-zuo-kong-jian-zhi-nan/ai-studio-gong-zuo-kong-jian.md)。

### 找不到 Agent 時

若在公開空間中找不到 Agent，可以依序確認：

* 前往「我的 Agent」，確認 Agent 是否仍顯示於其中。
* 開啟該 Agent 的設定頁面，確認已選擇「發布」。
* 儲存設定後，返回「工作空間 > 探索」查看。
* 若仍未顯示，可重新整理頁面，並確認 Agent 發布至正確的工作空間。

> 建立 Agent 與發布 Agent 是兩個不同的步驟。只有完成發布後，Agent 才會出現在工作空間的探索。

## 複製 Agent 設定頁網址

從 Agent 清單點進 Agent 後，畫面上方發布狀態旁有一個分享按鈕。點擊後可複製目前這個 Agent 設定頁面的網址，方便分享給其他 Agent 管理者直接開啟此設定頁。

> 注意：分享按鈕複製的是「Agent 設定頁」的網址；若要讓使用者直接開始對話，請改用發布選單中「在工作空間對話」欄位的複製按鈕。

## Agent Readme

Readme 是 Agent 的使用說明，可以寫這個 Agent 能做什麼、適合怎麼提問。寫好之後，使用者在工作空間的 Agent 卡片上，或對話畫面右上方點擊 ⓘ 按鈕，就能打開來看，詳見下方「使用者查看 Readme」。

<figure><img src="../.gitbook/assets/image (108).png" alt=""><figcaption></figcaption></figure>

### 編寫 Readme

<figure><img src="../.gitbook/assets/image (109).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (110).png" alt=""><figcaption></figcaption></figure>

1. 從 Agent 清單點進 Agent，點擊上方「編輯 Agent」按鈕左邊的「Readme」按鈕。
2. 在左側編輯器用 Markdown 撰寫內容，右側會即時顯示預覽。
3. 點擊「儲存」。

* 只有具備這個 Agent 編輯權限的人看得到「Readme」按鈕。
* 每個語言最多 20000 個字元，編輯器右下方會顯示目前的字數。

### 用 AI 撰寫或改寫

<figure><img src="../.gitbook/assets/image (115).png" alt=""><figcaption></figcaption></figure>

編輯器下方的 AI 輸入列可以請 AI 幫忙：

* **生成**：編輯器是空的時，AI 會依這個 Agent 的設定寫出 Readme。輸入列可以補充提示，也可以不填直接送出。
* **改寫整份**：已有內容時，在輸入列描述想怎麼改，AI 會改寫整份 Readme。
* **改寫選取的內容**：先在編輯器選取一段文字，再描述想怎麼改，AI 只會改寫選取的部分。

AI 寫完後，編輯器下方會提醒「請確認內容未包含機密資訊。」，請檢查內容後再儲存。

### 多國語言

<figure><img src="../.gitbook/assets/image (114).png" alt=""><figcaption></figcaption></figure>

點擊編輯器右上方的「支援語言」按鈕，可以為各個介面語言另外撰寫 Readme。

* Readme 視窗裡編輯的是預設內容；使用者的介面語言沒有另外撰寫時，會顯示預設內容。
* 點擊「自動生成多國語言」，AI 會把預設內容翻譯到還沒有內容的語言，已經寫好的語言不會被覆蓋。要先有預設內容才能使用。
* 點擊「清除生成的翻譯」會清空各語言的內容，預設內容不受影響。
* 在「支援語言」視窗點擊「儲存」後，還要回到 Readme 視窗點擊「儲存」才會生效。

> 注意：同時翻譯五種語言的執行時間較長屬於正常現象。

### 版本

<figure><img src="../.gitbook/assets/image (113).png" alt=""><figcaption></figcaption></figure>

每次儲存 Readme 都會留下一個版本，內容沒有變更時不會新增。點擊編輯器右上方的「版本」按鈕可以：

* 查看各版本的內容，也可以切換語言，查看該版本各語言的內容。
* 選擇舊版本後點擊「還原」，該版本（含所有語言）會存成新版本並立即生效。
* 刪除不需要的舊版本。目前的版本不能還原，也不能刪除。

### 使用者查看 Readme

Agent 有 Readme 時，使用者可以從兩個地方打開：

<figure><img src="../.gitbook/assets/image (111).png" alt=""><figcaption></figcaption></figure>

* **工作空間的 Agent 卡片**：將滑鼠移到卡片上，點擊「分享」左邊的 ⓘ 按鈕。從卡片打開時，下方有「開始對話」按鈕；直接點擊卡片仍會進入對話。

<figure><img src="../.gitbook/assets/image (112).png" alt=""><figcaption></figcaption></figure>

* **對話畫面右上方**：點擊 ⓘ 按鈕，它在右上方按鈕列的最左邊。還沒開始對話、只看到問候畫面時也找得到。

Readme 會依使用者的介面語言顯示，沒有該語言的內容時顯示預設內容。Agent 沒有 Readme 時，不會顯示 ⓘ 按鈕。

### 匯出、匯入與複製

匯出單一 Agent 檔案（`.proas`）時，會一併帶上 Readme 目前的版本（含所有語言），舊版本不會帶上。匯入這個檔案或複製 Agent 時，Readme 會成為新 Agent 的第一個版本。

## 權限

清單權限說明請參照 [模組權限角色介紹- Agent 清單權限](../ru-men-zhi-nan/quan-xian-gong-neng-jie-shao.md#agent-qing-dan)。

權限設定說明請參照 [權限操作功能介紹- Root 權限](../ru-men-zhi-nan/quan-xian-cao-zuo-gong-neng-jie-shao.md#root-quan-xian)。
