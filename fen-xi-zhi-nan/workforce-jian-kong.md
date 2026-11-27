# Workforce 監控

Workforce 監控用於集中查看 Assistant 與 Workforce 的容量使用情況及工作狀態，協助管理者掌握目前可用名額、正在執行與排隊中的工作，並透過趨勢資料辨識高負載時段。

> 此功能顯示的是當下的執行容量與工作狀態，不代表一段時間內累積的 Token 使用量。

## Assistant 與 Workforce 的差異

<figure><img src="../.gitbook/assets/image (772).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (771).png" alt=""><figcaption></figcaption></figure>

系統會依 Agent 的設定，自動判斷執行時使用 Assistant 或 Workforce 名額。判斷只看 Agent 本身的設定，與使用者是誰、從哪個畫面或透過 API 呼叫無關。Agent 只要符合下表任一項 Workforce 條件，即會使用 Workforce 名額；若皆不符合，則使用 Assistant 名額。兩種類型各有獨立的名額上限，彼此不共用。

{% hint style="info" %}
Agent 的設定變更後，系統會立即重新判斷其所屬類型。
{% endhint %}

> 註 : AI Studio Copilot 因使用 SubAgent，因此會計入 Workforce。

### Agent 設定項目

在 Agent 設定頁面中，開啟或綁定下表 Workforce 欄打勾的任一項功能，該 Agent 即會使用 Workforce 名額。

<figure><img src="../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

<table data-search="false"><thead><tr><th>設定項目</th><th align="center">Assistant</th><th align="center">Workforce</th><th>說明</th></tr></thead><tbody><tr><td>知識庫</td><td align="center">✔</td><td align="center"></td><td>綁定幾個都不影響。</td></tr><tr><td>記憶</td><td align="center"></td><td align="center">✔</td><td>開啟「記憶參考」或「自動記憶最佳化」任一項即算，詳見<a href="../agent-zhi-nan/ji-yi.md">記憶</a>。</td></tr><tr><td>工具</td><td align="center">✔</td><td align="center"></td><td>包含內建工具、MCP 工具及 AutoML，綁定幾個都不影響。</td></tr><tr><td>技能</td><td align="center">✔</td><td align="center"></td><td>綁定幾個都不影響。</td></tr><tr><td>SubAgents</td><td align="center"></td><td align="center">✔</td><td>需綁定至少一個 Agent。</td></tr></tbody></table>

使用者在[個人化](../ge-ren-she-ding/agent-memory.md)中的記憶設定屬於個人設定，不影響 Agent 的名額類型。

### 排程

建立排程不會改變 Agent 的名額類型。排程執行時使用 Assistant 或 Workforce 名額，依排程所綁定 Agent 的設定而定。排程的建立方式詳見 [排程](../gong-zuo-zhi-nan/pai-cheng.md)。

## 查看目前容量

頁面上方分別顯示 Assistant 與 Workforce 的容量卡片，讓管理者比較兩種類型目前的負載情況。

![Workforce 監控－Assistant 與 Workforce 容量卡片](../.gitbook/assets/workforce-monitor-capacity.png)

| 欄位       | 說明                               |
| -------- | -------------------------------- |
| **使用率**  | 目前執行中名額占 `Limit` 的比例，用於快速判斷整體負載。 |
| **執行中**  | 目前正在執行，且已占用名額的工作數量。              |
| **排隊中**  | 因目前沒有可用名額，正在等待執行的工作數量。           |
| **名額上限** | 依客戶 License 決定的最大同時執行名額。         |
| **剩餘名額** | 依當下使用情況，目前仍可啟動工作的執行名額。           |

當剩餘名額為 0 時，代表目前名額皆在使用中。支援排隊的工作會先進入 `Queued`，待前方工作結束並釋出名額後，再自動開始執行；排隊屬於正常的等待狀態，並不代表執行失敗。

## 查看使用趨勢

使用率與執行數趨勢顯示指定時間範圍內的容量變化：

![Workforce 監控－使用率與執行數趨勢](../.gitbook/assets/workforce-monitor-trend.png)

* **柱狀圖執行數趨勢**：呈現各時間點正在執行的工作數量。
* **折線圖使用率**：呈現名額使用率的變化。

可調整時間範圍觀察使用高峰，判斷 Assistant 或 Workforce 是否經常接近容量上限，並作為後續名額配置與使用調整的參考。

## 追蹤執行活動

在活動區域切換 Assistant 或 Workforce，查看目前正在執行及排隊中的工作。

![Workforce 監控－執行與排隊活動](../.gitbook/assets/workforce-monitor-activity.png)

| 狀態      | 說明                                               |
| ------- | ------------------------------------------------ |
| **執行中** | 工作已取得名額並正在執行。可用於追蹤 Agent、使用者、工作來源、開始時間及已執行時間等資訊。 |
| **排隊中** | 工作正在等待可用名額。可用於查看排入時間、已等待時間及目前的排隊位置等資訊。           |

工作來源可能包含聊天、WebApp、Agent API、排程、工作流程、Agent Task 或多 Agent 對話等，方便管理者確認負載來自哪些使用情境。

> 若系統採多節點部署，排隊位置代表工作在所屬節點內的順位，不是全系統的唯一名次，因此清單中可能出現相同的排隊位置。

## 注意事項

* Assistant 與 Workforce 的名額相互獨立；其中一種類型已滿，不代表另一種類型也沒有可用名額。
* 排隊工作取得名額後會自動開始執行，通常不需要手動重新送出。
* 即時語音對話不占用 Assistant 或 Workforce 名額，因此不會列入此頁面的使用數據。
* 此頁面用於掌握整體容量；個別對話中的排隊提示，仍以該對話畫面顯示的即時狀態為準。

## 常見問題

<details>

<summary>為 Agent 開啟記憶後，為什麼開始需要排隊？</summary>

開啟「記憶參考」或「自動記憶最佳化」後，Agent 會立即改用 Workforce 名額。Workforce 與 Assistant 的名額各自獨立，且 Workforce 的名額上限通常較少，因此在使用量較高時較容易進入排隊。綁定 SubAgents 也是相同情況，詳見 [Assistant 與 Workforce 的差異](workforce-jian-kong.md#assistant-yu-workforce-de-cha-yi)。

</details>

<details>

<summary>綁定 MCP 工具或建立排程，會讓 Agent 改用 Workforce 名額嗎？</summary>

不會。工具（包含 MCP 工具與 AutoML）、知識庫、技能與排程皆不影響名額類型，只有開啟記憶或綁定 SubAgents 會讓 Agent 改用 Workforce 名額。

</details>

<details>

<summary>AI Studio Copilot 顯示排隊中，是功能異常嗎？</summary>

不是。AI Studio Copilot 使用 SubAgent，屬於 Workforce，顯示排隊中代表目前 Workforce 名額已滿，並非 Copilot 故障。待其他工作結束並釋出名額後，Copilot 會自動開始執行，不需要重新送出。

</details>
