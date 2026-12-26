# 台北交通ナビ / Taipei Navi
バンコク・ホーチミン・ジャカルタの共通UIを用いた台北版。WordPress SWELLのカスタムHTML用は wordpress-transit.html、単独表示は index.html。
確認日 2026-12-26。台北MRT 5路線と支線、桃園空港MRT A1/A12/A13、1819番空港バス主要区間のみ。市内バス、環状線、台鉄、YouBike・空港MRT中間駅は未収録。駅名と運賃・所要時間は台北捷運公式の台北駅、台北101、西門のOD表を使用。未確認区間の価格・時間を推測しない。1819 T2の公表全票は車種別133–164 TWD。運行日・便別の実額は公式確認。
- 公式OD: https://web.metro.taipei/pages2026/WebStation/051/8, /100/8, /086/8
- 桃園空港: https://travel.tycg.gov.tw/zh-tw/traffic/airportmrt
- バス: https://www.taiwanbus.tw/eBUSPage/json/TMSQuery.aspx?routedata=181901, 181902
- 為替 Frankfurter v2 USD/JPY/TWD、取得失敗時非表示。
- Uber/タクシーはアプリ実額入力時だけ比較。ライブ運行情報なし。
- テスト: node test-routes.cjs
