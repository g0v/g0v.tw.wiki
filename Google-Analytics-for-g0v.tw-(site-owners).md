這篇將簡述在 *.g0v.tw 裡設定 Google Analytics 的方法。

如果你是 g0v.tw 的 Google Analytics 管理員，你想看的可能會是[另一篇](https://github.com/g0v/g0v.tw/wiki/Google-Analytics-for-g0v.tw-%28Admin%29)。

## What's Google Analytics?

[Google Analytics（分析）](http://analytics.google.com/) 是 Google 提供的網站分析工具，目前 *.g0v.tw 的網站主要都用這個工具來記錄網站流量。

## 怎麼在我的 *.g0v.tw 網站設定 Google Analytics？

剛加入 *.g0v.tw 行列的網站，請在網頁上加上這段 JavaScript 程式碼：

    <script>
      (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
      (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
      m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
      })(window,document,'script','//www.google-analytics.com/analytics.js','ga');

      ga('create', 'UA-41326468-1', 'g0v.tw');
      ga('send', 'pageview');
    </script>

## 怎麼看到報表？

若您想看到自己網站的報表，請提供您的 Google Account 用 Email 給管理員。目前 g0v.tw 的 Google Analytics 主要由這些人協助行政事務：

* 高村長 chialiang at gmail dot com 我想 *.g0v.tw 的網址應該也是找他拿吧 :P
* 高村長沒空時，村裡的 NPC 可以幫忙 bobchao at gmail dot com

如果您不需要「設定」Google Analytics，建議拿「User」權限就好，但當然有需要的朋友也歡迎來要 Administrator。

有權限也進入 Google Analytics 後，您可以在「全站資料（含完整 URL）」看到所有 *.g0v.tw 網站的流量資訊，或選擇「您的網站網址（例如 data.g0v.tw）」，只看您自己網站的流量。

## 我想要知道 blah blah...

如果您不熟悉 Google Analytics，但有興趣透過網站分析瞭解使用資料，歡迎與 BobChao 討論： bobchao at gmail dot com

## 不過，我網站的網址不是 *.g0v.tw 耶...

當然你獨立申請一個 Google Analytics 帳號，自己分析也是很好的。不過如果你願意的話，非 *.g0v.tw 的流量統計也是可以整合進 g0v.tw 的 Google Analytics，不過... 這些需求比較複雜，先不寫了，目前先找 NPC bobchao 處理吧 XD 