---
description: 工作管理用於集中管理與追蹤 Agent 執行中的各項工作（Jobs），清楚掌握每個工作的狀態、責任歸屬與進度變化。
---

# 工作管理

## 簡介

![工作管理清單總覽](../.gitbook/assets/01-job-management-overview.png)

當使用者提出需求後，系統會將其拆解為可執行的工作項目，並在 Job Manager 中建立對應的 Task；每個 Task 會包含清楚的 Job、描述、目前狀態（例如：待處理、進行中、已完成、失敗/需介入）、建立與更新時間、相關輸入與產出、以及必要的執行紀錄，方便使用者回溯與核對。

### 可查看的紀錄範圍

工作管理顯示的紀錄會依帳號角色而不同：

* **AI Studio 管理員**：可查看所有使用者的工作紀錄。
* **AI Studio 領域使用者**：只能查看自己的工作紀錄。

## 任務狀態介紹

狀態（Status）總共有 8 種：

<table><thead><tr><th width="224">狀態名稱</th><th>說明</th></tr></thead><tbody><tr><td>PENDING</td><td>已建立，等待進入佇列/尚未派送</td></tr><tr><td>QUEUED</td><td>已在佇列中等待執行</td></tr><tr><td>RUNNING</td><td>執行中</td></tr><tr><td>SUCCEEDED</td><td>成功完成</td></tr><tr><td>FAILED</td><td>執行失敗</td></tr><tr><td>STOPPED</td><td>被停止（中止）</td></tr><tr><td>CANCELED</td><td>被取消</td></tr><tr><td>PAUSED</td><td>暫停中</td></tr></tbody></table>

## Job 頁面說明

點擊想要查看的 Task 名稱可打開彈出視窗瀏覽底下的 Job。

![Job 視窗中的重做、繼續與詳細資訊操作](../.gitbook/assets/02-job-actions-retry-start-details-v2.png)

![Job 視窗中的暫停與取消操作](../.gitbook/assets/03-job-actions-pause-cancel.png)

<table><thead><tr><th width="101">項目</th><th width="177">名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>重做</td><td>重新執行 Job</td></tr><tr><td>2</td><td>繼續</td><td>繼續 Job 的工作進度</td></tr><tr><td>3</td><td>詳細資訊</td><td>查看詳細資訊</td></tr><tr><td>4</td><td>暫停</td><td>暫停 Job 的工作進度</td></tr><tr><td>5</td><td>取消</td><td>取消這個 Job 的工作任務</td></tr></tbody></table>

> 注意：清單中的建立者欄位會顯示完整的使用者名稱。

## Agent 任務的重試與停止 <a href="#agent-ren-wu-de-zhong-shi-yu-ting-zhi" id="agent-ren-wu-de-zhong-shi-yu-ting-zhi"></a>

Agent 在對話中執行需要較長時間的工作時，會建立任務在背景執行。任務清單在左側選單的 **工作 → 任務**，可以查看每個任務的狀態、Agent、建立者、目前步驟與執行時長；點擊任務名稱，右側會開啟任務的「資訊」與「執行步驟」。

<figure><img src="../.gitbook/assets/task-retry-menu.png" alt=""><figcaption></figcaption></figure>

### 查看失敗原因

任務失敗或中斷時，右側任務資訊的上方會用紅色提示顯示失敗原因，下方再用小字列出最近一次失敗的錯誤摘要。

### 重試失敗的任務

1. 在任務清單將滑鼠移到失敗的任務上，或開啟任務的資訊。
2. 點擊「重試」，選擇重試方式：
   * **從失敗步驟繼續**：保留已完成的步驟，從失敗的那一步接著執行。
   * **從頭重跑**：從第一步重新執行。

重試過的任務會顯示「已重試 n 次」；重試建立的任務會多一欄「原任務」，點擊「查看原任務」可以開啟原本的任務。

### 停止或停止並重試執行中的任務

任務卡住或方向不對時，可以停止執行中的任務：

1. 在任務清單將滑鼠移到執行中的任務上，或開啟任務的資訊。
2. 點擊「停止並重試」，確認視窗顯示「將停止目前的執行，並從失敗的步驟繼續。確定要繼續嗎？」，點擊「停止並重試」。只想停止、不重試時，改點擊「停止」，確認「此任務將被停止且無法繼續，確定要停止嗎？」後點擊「停止」。

> 注意：
>
> * 清單只列出自己建立的任務；AI Studio 管理員可以看到所有人的任務。管理員從頭重跑別人的任務時，新任務會以原建立者的身分建立。
> * 在對話中也可以從右側的「活動」重試任務，但只有任務的建立者可以操作。
> * 由排程觸發的任務，停止只會中斷這一次執行，排程本身不受影響，下個週期仍會照常觸發。
