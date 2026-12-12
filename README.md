# 登録ダウンロードセール一覧 — 運用メモ

このフォルダ一式で「BrightDays 風」セール追跡システム(Steam / Switch / PlayStation)。
一覧ページ: https://brandenburger-tor.github.io/my-sales/(GitHub Pages、毎朝自動更新)

## 構成

- `mylist.yaml` — 登録一覧。`steam:`(appid) / `switch:`(eSHOP の D 番号) / `ps:`(PS Store 商品 ID)
- `sale-cal.ps1` — 巡回本体。公式ストアの価格源だけ使用:
  - Steam: `store.steampowered.com/api/appdetails?cc=jp`
  - Switch: `store-jp.nintendo.com/item/software/D…` のページ埋め込み JSON(name/price/regularPrice/salePrice/heroImageUrl/manufacturerName)
  - PlayStation: `store.playstation.com/ja-jp/product/<ID>` の __NEXT_DATA__(invariantName+name/basePriceValue/discountedValue/publisherName/og:image)。ゲームトライアル併記では 0 円 trial が先に並ぶため「0 より大きい製品版価格」を採用
- `out\my-sales.html` — 一覧(そのまま Pages 配信)
- `out\steam-sales.ics` — セール中のみのカレンダー(購読 URL としてそのまま使える)
- `out\price-history.json` — 最安値等の記録(単位: Steam=cent、Switch/PS=円)
- `out\meta-cache.json` — サムネイル・メーカー等の 30 日キャッシュ
- `upload-gh.ps1` + `gh-token.txt` — Contents API で GitHub へ push(sale-cal 末尾から自動連鎖)
- `gh-upload.log` — 配信の記録

## 登録/削除の頼み方(DSH へ投稿)

- 追加: **ストア URL を 1 行貼るのが最速**(Steam アプリ URL / eSHOP / PS Store)。 wishlist スクショの一括も可。タイトル名だけの場合は一致確定分のみ登録
- 削除: タイトル名を書くだけ
- DSH が mylist.yaml を編集 → sale-cal 再実行 → その場で Pages 反映

## 再実行手順(手でやる場合)

```
powershell -NoProfile -ExecutionPolicy Bypass -File <このフォルダ>\sale-cal.ps1
```

- PS 5.1 用。** sale-cal.ps1 / upload-gh.ps1 を編集したら必ず UTF-8 BOM を付けて保存**(`[byte[]](0xEF,0xBB,0xBF)` を前置)。編集後は `[Parser]::ParseFile` で parse=0 を確認
- Task Scheduler `SaleCal`(**月〜土 12:00**、WakeToRun=true=スリープから自動起床、起動忘れは StartWhenAvailable で実行後へ繰越し)が sale-cal を実行(→ upload-gh まで連鎖)。日曜は実行しない

## 注意

- PS の商品 ID が見つからない場合は `site:store.playstation.com` 検索 → concept ページなら masterProduct の ID を抽出して登録
- eSHOP のセット商品(ソフトセット D7007…)は wishlist と同じ「セット」の ID を使う(単体だと価格が合わない)
- GitHub トークン(`gh-token.txt`)は 2027-01-11 期限。切れたら新しい classic(repo scope)を差し替え
- 表示名は各ストアの公式表記に追随(Steam=l=japanese、PS=localized name、eSHOP=埋め込み name)
