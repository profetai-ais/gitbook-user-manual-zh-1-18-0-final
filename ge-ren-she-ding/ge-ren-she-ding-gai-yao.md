# 個人設定概要

## 頁面導覽

<figure><img src="../.gitbook/assets/image (637).png" alt=""><figcaption></figcaption></figure>

點擊畫面右側欄的頭像，會開啟個人選單：

<table><thead><tr><th width="90">項目</th><th width="157">操作名稱</th><th>說明</th></tr></thead><tbody><tr><td>1</td><td>個人化</td><td>儲存有關個人的資訊以及記憶，Agent 進行回答時會根據記憶的內容進行個人化的回答</td></tr><tr><td>2</td><td>用戶管理</td><td>綁定第三方登入帳號、連接 Taisys dMID，以及重設密碼，詳見下方「使用者管理」</td></tr><tr><td>3</td><td>使用者手冊</td><td>開啟 AI Studio 的使用者說明手冊。系統有提供手冊時才會顯示</td></tr><tr><td>4</td><td>回報問題</td><td>透過信箱回報問題或意見。可選擇「使用預設應用程式」（開啟電腦預設的郵件程式）或「使用 Gmail」</td></tr><tr><td>5</td><td>登出</td><td>登出 AI Studio 產品</td></tr></tbody></table>

{% hint style="warning" %}
**待補圖**：個人選單需重拍並重新標註編號（1 個人化、2 用戶管理、3 使用者手冊、4 回報問題、5 登出）
{% endhint %}

{% hint style="info" %}
API 金鑰已從個人選單移至「系統設定 → API 金鑰」，僅 AI Studio 管理員可以使用，操作方式請參照 API 金鑰。
{% endhint %}

## 使用者管理

點擊畫面右側欄的用戶管理，可打開管理介面。使用者可在管理介面綁定第三方登入帳號（例如 Google、Microsoft Entra ID）、連結 Taisys dMID，以及重設密碼。

<figure><img src="../.gitbook/assets/image (18).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (24).png" alt=""><figcaption></figcaption></figure>

### 連接 Taisys dMID

連接 Taisys dMID 後，Agent 要執行需要核准的高風險操作時，可以用你的 dMID 驗證身分並核准。

1. 點擊畫面右側欄的「用戶管理」。
2. 在「連接 Taisys dMID」區塊點擊「連接」。
3. 在「連接 dMID」視窗填寫「dMID」「Partner ID」與「密碼」後送出。
4. 畫面顯示「等待裝置確認」時，請在 Taisys dMID 裝置上完成確認。

> 注意：
>
> * 裝置沒有在時限內確認時，會顯示「裝置未在時限內完成確認，請重新送出。」，請重新送出一次。
> * 要斷開連接時，在同一個區塊操作，確認「確定要斷開這組 Taisys dMID 連接嗎？」後即可斷開。

{% hint style="warning" %}
**待補圖**：用戶管理的「連接 Taisys dMID」區塊，以及「連接 dMID」視窗，標註 1「dMID」、2「Partner ID」、3「密碼」
{% endhint %}
