# 小荷包記帳

Sandy 的記帳 PWA（每月預算、每期起算日、小專案、圖表）。

- 純前端：`index.html`，放 GitHub Pages。
- 資料：Supabase 專案 travel-journal 的 `xhb_expenses`、`xhb_projects`、`xhb_settings`，每張表都開 RLS，只讀寫自己的資料。
- 刷哪張卡：`xhb_cards`、`xhb_card_channels`、`xhb_card_rules`（優惠資料每月更新，網頁只讀；自己的條件存在 `xhb_cards.attrs`。`xhb_cards.kind`：card 卡片、wallet 錢包、pay 綁卡付款、portal 導購；結果排的是付款方式加卡片的組合。`xhb_card_channels.parent` 讓類別再分店家，`as_key` 是比照哪個通路的規則）。
- 登入：和旅行手帳、習慣手帳同一個帳號（Email＋密碼）。
- 離線：先存這台裝置，連上網自動補送。
- 畫面：米色底、細灰線插畫、翻頁鐘。灰線只給插畫和鐘；白色是可以按的；深藍是主要動作和這頁的答案；磚紅只代表超出預算或刪除。文字用手機內建字型，大數字用內嵌的 Dosis（SIL OFL 1.1，只留數字，拿掉 0 中間的點）。改了 `index.html` 記得把 `sw.js` 的快取版本和 `index.html` 的 `app-version` 一起加 1，手機才會自己換新版。
