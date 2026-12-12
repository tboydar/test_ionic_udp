# Ionic 與 Cordova 的 UDP 收發練習

> **歷史範例**　本專案僅供研究舊版 Ionic 與 Cordova 的整合方式。相依套件仍有安全警示，請勿發布此應用程式，或在共用網路上測試廣播。

這個 2018 年的行動應用程式示範如何建立 UDP socket、送出廣播，並把接收到的文字顯示在畫面上。主要程式在 [HomePage](src/pages/home/home.ts)，操作介面在 [home.html](src/pages/home/home.html)。

## 啟動後的資料流

1. 平台就緒後，程式在本機所有網路介面的 UDP `8889` 埠接收資料。
2. 綁定回呼會向 UDP `8888` 埠廣播 `from ionic`。這兩個埠用途不同。
3. 收到的資料經由 `Subject` 加入畫面上的 `udp info`。修改輸入欄位後，按 **Reset port** 可重設接收埠，廣播目的埠仍為 `8888`。

送出端透過 `Uint16Array` 寫入，接收端卻逐一讀取 `Uint8Array`。比較兩端輸出時，請先核對字元編碼和資料長度。

## 不連網也能推算收到的資料

試著把 [str2ab 與 ab2str](src/pages/home/home.ts) 的輸入縮短成一個字母 `A`。它的字碼是十六進位的 `0041`，送出端以 16 位元寫入，接收端卻每 8 位元就轉成一個字元。

| 送出端位元組順序 | 緩衝區內容 | 接收端得到的兩個字元 |
| --- | --- | --- |
| 小端序 | `41 00` | `A`、空字元 |
| 大端序 | `00 41` | 空字元、`A` |

[Uint16Array 的位元組順序](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Uint16Array)取決於平台。看似正常的畫面仍可能含有不可見字元。若將 `from ionic` 的緩衝區直接交給 `ab2str()`，原本的 10 個字元（含空格）會變成 20 個字元。延伸練習可讓兩端約定相同編碼，再比較長度與完整內容。

## 原始開發環境

[package.json](package.json) 使用 Ionic 3.9.2，[config.xml](config.xml) 列出 [Cordova UDP 外掛](https://www.npmjs.com/package/cordova-plugin-chrome-apps-sockets-udp)。此範例需要提供 `chrome.sockets.udp` 的原生環境。一般瀏覽器預覽無法驗證收發行為。

原始 Android 操作筆記使用 `ionic cordova run android`。由於程式會主動廣播，請只在自己管理的隔離測試網路中重現。原始筆記另參考 [ng2sonos](https://github.com/Tommertom/ng2sonos) 和 [Chrome UDP API 文件](https://developer.chrome.com/apps/sockets_udp)。
