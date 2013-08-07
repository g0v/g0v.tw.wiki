這篇簡述擁有 g0v.tw 中 Google Analytics 管理權限的人可能要做的事 -- 誰叫你要打倒村長？（攤手）

如果你是某個 *.g0v.tw 網站的站長，你想看的可能是[另一篇](https://github.com/g0v/g0v.tw/wiki/Google-Analytics-for-g0v.tw-%28site-owners%29)

## 我們的 GA 設定分組方式

為了將各個 subdomain 的流量集合在一起（這樣，我們以後可以更容易瞭解「跨站」時的使用行為，藉以改進網站），網站的所有流量將先流入「原始資料」這個主要 profile，接著設定這個 profile 的「分身」，並利用篩選器將各網站獨立的流量拉出來看。舉四個 profiles 做說明：

1. 原始資料：純正不加料的設定檔，請千萬不要動它。
2. 全站資料（含完整 URL）：在原始資料上套用一個進階篩選器，以便顯示原始流量的完整網址。（這樣就不會把所有的 / 視為同一頁）
3. ! g0v.tw：在原始資料上套用一個篩選器，只顯示 g0v.tw 這個網址的流量。
4. data.g0v.tw：在原始資料上套用一個篩選器，只顯示 data.g0v.tw 這個網址的流量。

以此類推。

## 新增一個網站

當 *.g0v.tw 網站站長將前面的 JavaScript 程式碼嵌入自己的網頁後，「原始資料」跟「全站資料（含完整 URL）」就已經能夠截取到該站的流量資料。不過，如果您想要像「data.g0v.tw」一樣，拉一個「只看得到自己網站的 profile」出來，則請按以下步驟：

1. 進入 Google Analytics，點選右上角的「Admin」
1. 在管理界面中，確定
  * _Account_ 為 _g0v.tw_
  * _Property_ 為 _g0v.tw sites (UA)_
1. 點選最右側的 Profile 選單，按下最下面一條「Create Profile」
1. 將 Reporting Profile Name 名稱命為網站網址（例如 data.g0v.tw），其他照實際狀況設定，按 Create Profile
1. 接著會回到管理畫面，確定 _Profile_ 是你剛剛列的 Profile 名稱（也就是網址），接著點選「Filter」
1. 然後我們要設定一個「只包含這個網址流量資料」的篩選器，請點選「New Filter」，然後照這樣設定：
  1. Filter Name 設定為「(網址全名) only」，例如「data.g0v.tw only」。
  1. 第一個下拉選單，選擇「Include only」
  1. 第二個下拉選單，選擇「traffic to the hostname」
  1. 第三個下拉選單，選擇「that are equal to」
  1. 下方輸入欄填上網址，例如「data.g0v.tw」
  1. 點選 Save 這樣就好了

![上面那堆設定的一圖勝千文版](http://bookishapp.bobchao.net/g0v-ga-filter.png)

## 新增成員

請直接參考 [Google 提供的說明](https://support.google.com/analytics/answer/1009702?hl=zh-Hant)

## 需要進一步資訊？

請參考 [Google Analytics 的學習文件](http://www.google.com/intl/zh-TW_ALL/analytics/learn/)，或洽 NPC bobchao at gmail dot com 說明一下你想做的事情，或許它可以幫你翻文件。