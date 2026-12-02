# MCP

## 簡介

**MCP 工具**頁面提供所有已整合、可擴展 LLM 能力（例如即時搜尋、檔案解析）工具的更新記錄。

![MCP 伺服器來源欄](../.gitbook/assets/05a-mcp-source-column.jpg)

![MCP 工具清單](../.gitbook/assets/mcp-02-tools.png)

使用者可以：

* **查看** 工具群組、名稱、描述、建立者、建立時間、修改日期
* **追蹤** 開發人員新增的工具
* **參考** 可用工具及其功能

> 注意：MCP 伺服器清單中的工具數量顯示為「啟用中／總數」，可快速確認每個伺服器有多少工具已啟用。

### 進入伺服器內頁

<figure><img src="../.gitbook/assets/image (86).png" alt=""><figcaption></figcaption></figure>

在 MCP 伺服器清單中點擊伺服器名稱，會進入該伺服器的內頁，預設顯示工具清單。伺服器的完整設定也在內頁編輯；清單上的編輯按鈕僅提供快速編輯。

### 搜尋伺服器或分類

<figure><img src="../.gitbook/assets/image (87).png" alt=""><figcaption></figcaption></figure>

MCP 伺服器清單的搜尋欄除了可以輸入伺服器名稱，也可以輸入工具名稱或工具的群組（分類）名稱。系統會列出含有符合條件工具的伺服器，並在伺服器名稱旁顯示符合的工具數量，方便在工具數量很多時，快速找到目標工具所在的伺服器，例如要替某個工具設定使用權限時。

### 依來源篩選伺服器

MCP 伺服器清單的「來源」欄顯示伺服器是怎麼加進來的：來自 MCPHub 的伺服器顯示「MCPHub」，手動新增的顯示「外部」。可以在篩選面板選擇「來源」，只列出其中一種；也可以點擊欄位標題，依來源排序。

![MCP 伺服器來源篩選](../.gitbook/assets/05b-mcp-source-filter.jpg)

### MCPHub 來源伺服器的端點與類型

來自 MCPHub 的伺服器，連線設定由 MCPHub 管理。在伺服器設定中，「端點」與「類型」會停用、無法修改，欄位上方會顯示「端點、類型與 X-Runtime-Token 標頭由 MCPHub 管理，要修改請到 MCPHub。」名稱與啟用狀態仍可以在這裡修改。

### 修改 MCPHub 來源伺服器的名稱

在 AI Studio 修改來自 MCPHub 的伺服器名稱時，會一併修改 MCPHub 上對應 package 的名稱；在 MCPHub 改名，也會同步回 AI Studio。

* 名稱只能使用小寫英文、數字、「\_」與「-」，長度 3～60 字。
* MCPHub 上已經找不到對應的 package 時，名稱照樣儲存，這個伺服器之後改當成手動新增的伺服器，端點與類型也可以自行修改。

改名時出現以下訊息，代表名稱沒有儲存：

| 訊息                                   | 原因與處理                                        |
| ------------------------------------ | -------------------------------------------- |
| 來源為 MCPHub，名稱只能用小寫英文、數字、\_、-（3～60 字） | 名稱不符合規則，請修改後再儲存                              |
| MCPHub 已有同名的 package                 | MCPHub 上已經有同名的 package，請改用其他名稱               |
| MCPHub 無法連線，請稍後再試                    | AI Studio 連不到 MCPHub，請稍後再試；一直出現請聯絡系統管理員      |
| 你沒有這個 MCPHub package 的權限             | 你在 MCPHub 上沒有這個 package 的權限，請聯絡 package 的擁有者 |
| MCPHub 登入已失效，請重新登入                   | 請重新登入後再試                                     |

### MCPHub 來源伺服器的標頭

來自 MCPHub 的伺服器，同樣可以在伺服器設定中新增、修改或刪除標頭。只有 `X-Runtime-Token` 這一列由 MCPHub 帶入並鎖定，無法修改或刪除。

> 注意：新增的標頭名稱不能與 `X-Runtime-Token` 相同，只差大小寫也不行。

## 在對話中登入個人帳號 <a href="#zai-dui-hua-zhong-deng-ru-ge-ren-zhang-hao" id="zai-dui-hua-zhong-deng-ru-ge-ren-zhang-hao"></a>

有些 MCPHub 服務要用你自己的帳號登入才能使用。Agent 第一次用到這類服務，或之前的授權已失效時，回覆中會出現登入卡片，一個服務一列。

<figure><img src="../.gitbook/assets/image (103).png" alt=""><figcaption></figcaption></figure>

1. 卡片會顯示「需要連結「服務名稱」才能查詢」；授權失效時顯示「「服務名稱」的授權已失效，請重新登入」。
2. 點擊「登入」，在跳出的視窗完成這個服務的登入。
3. 登入視窗關閉後，卡片上的服務都連結好時，系統會自動送出「已連結 服務名稱，請繼續剛才的工作。」，Agent 接著回答；該列會顯示「已連結」。

不想登入時，點擊「略過」，系統會送出「我不連結 服務名稱，請改用其他方法完成。」，Agent 會改用其他方法。略過後仍可以點擊「登入」，但登入完成後不會自動接續，要再傳一則訊息請 Agent 改用這個服務。

> 注意：
>
> * 瀏覽器擋住登入視窗時，卡片會提示「瀏覽器擋住了登入視窗。請允許這個網站開新視窗，再按一次「登入」。」，請允許這個網站開新視窗後再點一次。
> * 登入視窗關閉了，卻還沒完成登入時，卡片會顯示「還沒偵測到登入完成。」，按鈕會變成「重新連結」，請再登入一次。
> * 已連結的服務可以在頭像選單的「我的連線」查看或解除連線，詳見[個人設定概要 - 我的連線](../ge-ren-she-ding/ge-ren-she-ding-gai-yao.md#wo-de-lian-xian)。

## 新增 MCP 伺服器

### 手動新增伺服器

![手動新增 MCP 伺服器入口](../.gitbook/assets/mcp-03-add-external.png)

![手動新增 MCP 伺服器設定](../.gitbook/assets/mcp-04-external-form.png)

1. 到 MCP 分頁
2. 點擊添加按鈕，選擇 External
3. 填寫伺服器名稱
4. 填寫端點
5. 選擇 HTTP 或 SSE 類型
6. 填寫標頭資訊，可填寫多筆
7. 點擊送出，完成建立

## 啟用工具

![選取多個 MCP 工具](../.gitbook/assets/mcp-07-select-tools.png)

![批次啟用 MCP 工具](../.gitbook/assets/mcp-08-batch-switch.png)

1. 新建立 MCP 伺服器後會載入所有工具，但會是未啟用的狀態，因此要先勾選啟用的工具
2. 選擇開關按鈕
3. 選擇「啟用」，並點擊「儲存」

> 注意：工具必須先設定分類才能啟用。批次啟用時，若勾選的工具尚未設定分類，系統會跳出編輯分類視窗；填寫分類後工具會一併啟用，若不填寫則不會啟用。

### 批次調整分類

在工具清單勾選多個工具後，可一次調整它們的分類，不需要逐一編輯。

## 重新整理工具

當 MCP Server 上的工具有變動時，可以透過重新整理取得最新的工具資訊：

* **重新整理工具清單**：點擊清單上方的重新整理按鈕，系統會同步 MCP Server 上新增或刪除的工具。
* **重新整理單一工具**：若只有某個工具的名稱、描述或 Schema 有變動，可在該工具列點擊重新整理按鈕，重新取得該工具的最新資訊。

## 工具預設參數

部分工具在單一工具重新整理按鈕的左側會有設定按鈕，可設定此工具的預設參數值。設定後，預設值會套用到以下位置使用的該工具：

* Agent 的工具設定
* 工作流程 LLM 節點的工具設定
* 工作流程模板的工具設定

參數的套用優先順序為：Agent 或節點內的設定 > 工具預設參數 > 工具 Schema 的預設值。

> 注意：修改工具預設參數不會覆蓋已在 Agent 或節點中改過的數值。例如預設值為 A，使用者在 Agent 中改為 B，之後工具建立者將預設值改為 C，Agent 中的數值仍會是 B；需在 Agent 的工具設定中點擊 Reset，才會套用新的預設值 C。

## 測試工具

在工具清單中可以直接測試單一工具，確認工具能正常執行、回傳結果符合預期後，再加入 Agent 或工作流程使用。

1. 在工具清單中，點擊要測試的工具的「測試（Test）」按鈕。
2. 依照工具的參數欄位輸入測試值。
3. 點擊執行，查看工具回傳的結果。

> 注意：測試會實際呼叫該工具。若工具會寫入資料或對外部系統執行操作，請使用測試用的參數。若執行失敗，可依回傳的錯誤訊息確認參數、連線或驗證設定。

## 查看使用中的 Agent

<figure><img src="../.gitbook/assets/mcp-agent-in-use-button.png" alt=""><figcaption></figcaption></figure>

MCP 伺服器清單與工具清單的每一列，都可以點擊「使用中的 Agent」按鈕，查看目前有哪些 Agent 使用這個伺服器的工具或這個工具。視窗會列出每個 Agent 的發布狀態、名稱、建立者與使用的 MCP 伺服器。

<figure><img src="../.gitbook/assets/mcp-agent-in-use-dialog.png" alt=""><figcaption></figcaption></figure>

> 注意：「使用中的 Agent」按鈕會依你的編輯或刪除權限顯示。

### 停用、刪除或修改前的提醒

<figure><img src="../.gitbook/assets/mcp-affected-agents.png" alt=""><figcaption></figcaption></figure>

MCP 伺服器或工具正被 Agent 使用時，進行下列動作前，系統會先列出「受影響的 Agent」，並提醒這個動作可能影響這些 Agent 的回應或相關任務的執行，確認後才會繼續：

| 對象      | 會先提醒的動作           |
| ------- | ----------------- |
| MCP 伺服器 | 停用、刪除、修改伺服器設定後儲存  |
| MCP 工具  | 停用（單筆或批次）、刪除失效的工具 |

啟用時不會檢查。沒有 Agent 使用時，停用會直接完成，不會再跳出確認；刪除則顯示一般的刪除確認。若系統暫時查不到是否有 Agent 使用（例如連線逾時），停用前仍會提醒「可能有 Agent 使用」，確認後才停用。

> 注意：MCP 工具只能刪除已失效的工具。批次刪除時若同時勾選了仍可使用的工具，系統會先提醒將略過的筆數。

MCP 伺服器或工具被刪除後，系統會自動把它從所有 Agent 的設定中移除，不需要先到各個 Agent 解除綁定。以下情況例外：

* 工作流程節點中的引用不會自動移除，刪除後請到相關的工作流程檢查並更換。
* 工具已被技能預先選用時，無法刪除，請先到該技能中移除這個工具。

### 刪除來自 MCPHub 的伺服器

刪除來自 MCPHub 的伺服器時，確認視窗會多一個「同時刪除 MCPHub 的 package（無法復原）」勾選，預設不勾選：

* **不勾選**：只從 AI Studio 刪除這個伺服器，MCPHub 上的 package 會保留。
* **勾選**：一併刪除 MCPHub 上對應的 package，刪除後無法復原。

批次刪除時只會出現一個勾選，文字為「同時刪除 N 個 MCPHub package（無法復原）」，N 是勾選的伺服器中來自 MCPHub 的數量。

刪除時，AI Studio 會先請 MCPHub 解除對應：

* MCPHub 無法解除的伺服器，在 AI Studio 也不會刪除，其餘照常刪除。畫面會顯示「已刪除 N 筆；以下 M 筆 MCPHub 無法解除，未刪除：伺服器名稱」，請稍後再刪除一次。
* MCPHub 連不上時，整批都不會刪除，畫面會顯示「MCPHub 無法連線，請稍後再試」。

## 權限

清單權限說明請參照 [模組權限角色介紹- MCP 清單權限](../ru-men-zhi-nan/quan-xian-gong-neng-jie-shao.md#mcp-qing-dan)。

權限設定說明請參照 [權限操作功能介紹- Root 權限](../ru-men-zhi-nan/quan-xian-cao-zuo-gong-neng-jie-shao.md#root-quan-xian)。

### MCP 權限

角色權限說明請參照 [模組權限角色介紹- MCP 權限](../ru-men-zhi-nan/quan-xian-gong-neng-jie-shao.md#mcp)。

權限設定說明請參照 [權限操作功能介紹- Object 角色權限](../ru-men-zhi-nan/quan-xian-cao-zuo-gong-neng-jie-shao.md#jue-se-quan-xian)。

### MCP 工具權限

角色權限說明請參照 [模組權限角色介紹- MCP 工具權限](../ru-men-zhi-nan/quan-xian-gong-neng-jie-shao.md#mcp-gong-ju)。

權限設定說明請參照 [權限操作功能介紹- Object 存取權限](../ru-men-zhi-nan/quan-xian-cao-zuo-gong-neng-jie-shao.md#cun-qu-quan-xian)。
