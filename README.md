# 小荷包記帳

Sandy 的記帳 PWA（每月預算、每期起算日、小專案、圖表）。

- 純前端：`index.html`，放 GitHub Pages。
- 資料：Supabase 專案 travel-journal 的 `xhb_expenses`、`xhb_projects`、`xhb_settings`，每張表都開 RLS，只讀寫自己的資料。
- 登入：和旅行手帳、習慣手帳同一個帳號（Email＋密碼）。
- 離線：先存這台裝置，連上網自動補送。
