# DAILY CHECK｜Google 登入與雲端同步版

本版保留既有 DAILY CHECK 功能，並新增 Supabase 雲端同步、Google OAuth 登入、本機自動備份與 JSON 匯出。網站仍可在未設定雲端時使用本機資料。

## 重要：先在原本有資料的裝置操作

1. 先用目前存有 DAILY CHECK 紀錄的裝置開啟網站。
2. 更新 GitHub Pages 的 `index.html` 後，重新整理網站。
3. 右上角「⋯」→「帳號／雲端同步」，完成 Supabase 設定並使用 Google 登入。
4. 第一次登入時，如果該 Google 帳號的雲端資料表尚無資料，網站會把這台裝置現有的資料上傳。若雲端已有資料，網站會先保留本機備份，再載入雲端資料。
5. 確認顯示「已同步雲端 · 本機備份已保存」後，再到其他裝置登入同一個 Google 帳號。

不要在舊裝置尚未完成首次上傳前，就先用空白的新裝置登入建立雲端資料。

## A. 建立 Supabase 專案

1. 到 https://supabase.com/ 建立專案。
2. 在專案的 Project Settings → API，複製 Project URL 與 anon/public（或 publishable）key。**只能使用公開 anon/publishable key；絕對不要把 service_role key 放進網站。**
3. 在 SQL Editor 執行本資料夾的 `supabase-setup.sql`。
4. 在 Database → Replication（或 Publications）確認 `daily_check_data` 已加入 `supabase_realtime` publication，讓其他裝置更新可以即時送達。

## B. 設定 Google 登入

1. 在 Google Cloud Console 建立 OAuth 2.0 Web application 憑證。
2. Authorized redirect URI 填入 Supabase 專案 Authentication → URL Configuration／Providers → Google 畫面提供的 **Callback URL**（通常是 `https://<project-ref>.supabase.co/auth/v1/callback`）。
3. 在 Supabase Authentication → Sign In / Providers → Google 啟用 Google，填入 Google Client ID 與 Client Secret。
4. 在 Supabase Authentication → URL Configuration，將 Site URL 設為你的 GitHub Pages 網址，並把該網址加入 Redirect URLs。依目前 Repository `morihara320/daily`，預期網址是 `https://morihara320.github.io/daily/`；若實際 Pages 網址不同，請以 Settings → Pages 顯示的網址為準。

## C. 在網站連線

1. 更新 GitHub Repository 根目錄的 `index.html`。
2. 開啟 GitHub Pages 網站，右上角「⋯」→「帳號／雲端同步」。
3. 輸入 Supabase Project URL 與 anon／publishable key，按「儲存連線設定」。
4. 再按「使用 Google 登入／同步」，完成 Google 授權。

Supabase URL/key 會存在每台裝置的瀏覽器設定中，因此每台裝置第一次都要輸入一次。Google 登入後，日常資料會同步；本機資料也會自動保留在該裝置的 localStorage。可在同步頁按「匯出本機備份」下載 JSON。

## 同步與備份說明

- 每次資料變更會先寫入本機備份，再同步到雲端。
- 同一帳號在其他裝置的資料更新會透過 Supabase Realtime 接收。
- 雲端既有資料在登入時優先；登入前會先保存該裝置的本機資料備份。請先從原本主要裝置完成首次上傳。
- 若雲端服務暫時不可用，本機資料仍可使用，狀態列會提示同步失敗。
- 本機備份不是跨裝置同步；跨裝置資料以雲端資料為準。
