## 給 *.g0v.tw 網站站長們

### What's this?

[Google Analytics（分析）](http://analytics.google.com/) 是 Google 提供的網站分析工具，目前 *.g0v.tw 的網站主要都用這個工具來記錄網站流量。

### 怎麼在我的 *.g0v.tw 網站設定 Google Analytics？

剛加入 *.g0v.tw 行列的網站，請在網頁上加上這段 JavaScript 程式碼：

    <script>
      (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
      (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
      m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
      })(window,document,'script','//www.google-analytics.com/analytics.js','ga');

      ga('create', 'UA-41326468-1', 'g0v.tw');
      ga('send', 'pageview');
    </script>

### 怎麼看到報表？

若您想看到自己網站的報表，請提供您的 Google Account 用 Email 給管理員。目前 g0v.tw 的 Google Analytics 主要由這些人協助行政事務：

* 高村長 chialiang at gmail dot com 我想 *.g0v.tw 的網址應該也是找他拿吧 :P
* 高村長沒空時，村裡的 NPC 可以幫忙 bobchao at gmail dot com

如果您不需要「設定」Google Analytics，建議拿「User」權限就好，但當然有需要的朋友也歡迎來要 Administrator。

有權限也進入 Google Analytics 後，您可以在「全站資料（含完整 URL）」看到所有 *.g0v.tw 網站的流量資訊，或選擇「您的網站網址（例如 data.g0v.tw）」，只看您自己網站的流量。

### 我想要知道 blah blah...

如果您不熟悉 Google Analytics，但有興趣透過網站分析瞭解使用資料，歡迎與 BobChao 討論： bobchao at gmail dot com

## 給 Google Analytics 管理員

### 我們的 GA 設定分組方式

為了將各個 subdomain 的流量集合在一起（這樣，我們以後可以更容易瞭解「跨站」時的使用行為，藉以改進網站），網站的所有流量將先流入「原始資料」這個主要 profile，接著設定這個 profile 的「分身」，並利用篩選器將各網站獨立的流量拉出來看。舉四個 profiles 做說明：

1. 原始資料：純正不加料的設定檔，請千萬不要動它。
2. 全站資料（含完整 URL）：在原始資料上套用一個進階篩選器，以便顯示原始流量的完整網址。（這樣就不會把所有的 / 視為同一頁）
3. ! g0v.tw：在原始資料上套用一個篩選器，只顯示 g0v.tw 這個網址的流量。
4. data.g0v.tw：在原始資料上套用一個篩選器，只顯示 data.g0v.tw 這個網址的流量。

以此類推。

### 新增一個網站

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

### 新增成員

請直接參考 [Google 提供的說明](https://support.google.com/analytics/answer/1009702?hl=zh-Hant)