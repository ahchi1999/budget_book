# 小荷包記帳

Sandy 的記帳 PWA（每月預算、每期起算日、小專案、圖表）。

- 純前端：`index.html`，放 GitHub Pages。
- 資料：Supabase 專案 travel-journal 的 `xhb_expenses`、`xhb_projects`、`xhb_settings`，每張表都開 RLS，只讀寫自己的資料。
- 刷哪張卡：`xhb_cards`、`xhb_card_channels`、`xhb_card_rules`（優惠資料每月更新，網頁只讀；自己的條件存在 `xhb_cards.attrs`。`xhb_cards.kind`：card 卡片、wallet 錢包、pay 綁卡付款、portal 導購；結果排的是付款方式加卡片的組合。`xhb_card_channels.parent` 讓類別再分店家，`as_key` 是比照哪個通路的規則）。
- 登入：和旅行手帳、習慣手帳同一個帳號（Email＋密碼）。
- 離線：先存這台裝置，連上網自動補送。
