# 香港天氣卡通手機網站

單一檔案（`index.html`）嘅香港天氣同交通網站，卡通風格、為手機而設計，支援淺色／深色模式及 PWA 加至主畫面。

## 功能一覽
- **出門分頁**：所選地區即時氣溫與過去一小時雨量、綜合出門注意提示、你區相關交通消息與隧道行車時間、今日天氣概況。
- **天氣分頁**：生效中天氣警告、各區實時觀測（溫度、濕度、紫外線）、未來九日天氣預告。
- **交通分頁**：輕鐵・巴士（九巴／龍運、城巴、港鐵巴士）・港鐵即時到站時間、主要道路狀況（屯門公路、大欖隧道 ⇄ 天水圍）、你區相關／全部特別交通消息、主要隧道行車時間。
- **定位與地區記憶**：支援瀏覽器定位或手動揀區，位置資料只留喺本機瀏覽器。

## 資料來源
香港天文台開放數據 API（`lang=tc`）：
- `flw`：本港地區天氣預報
- `rhrread`：本港地區天氣報告（即時溫度、濕度、雨量、紫外線）
- `fnd`：九天天氣預報
- `warnsum`：天氣警告一覽

運輸署開放數據（`data.gov.hk`）：
- 特別交通消息（`specialtrafficnews.xml`）
- 行車時間指示器 v2（`Journeytimev2.xml`）
- 主要幹道交通速度及流量（`rawSpeedVol-all.xml` 及偵測器位置表 `traffic_speed_volume_occ_info.csv`）

公共交通實時到站數據（`data.gov.hk`）：
- 港鐵實時列車班次（`rt.data.gov.hk/v1/transport/mtr/getSchedule.php`）
- 輕鐵實時列車班次（`rt.data.gov.hk/v1/transport/mtr/lrt/getSchedule`）
- 港鐵巴士實時班次（`rt.data.gov.hk/v1/transport/mtr/bus/getSchedule`）
- 九巴／龍運實時到站（`data.etabus.gov.hk/v1/transport/kmb/...`）
- 城巴實時到站（`rt.data.gov.hk/v2/transport/citybus/...`）

## 使用方法
下載或 clone 本 repo，用瀏覽器（Chrome／Safari／Edge）直接開啟 `index.html` 即可，毋須安裝任何套件。

## 備註
本 repo 為公開 repo，網站經 GitHub Pages 發佈：https://kobo046.github.io/hk-weather/
