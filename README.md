# RegFlow — 多租戶活動報名系統

基於 Firebase + Google OAuth 的多租戶報名系統。

## 功能
- Google 帳號登入
- 超管審核使用者帳號
- 建立多個活動報名表單
- 預約開放、倒數計時
- 正取/備取名單
- 自動寫入 Google 試算表（透過 Apps Script）

## 設定步驟

1. 建立 Firebase 專案 → 啟用 Authentication（Google）、Firestore
2. 複製 Firebase 設定，替換各 HTML 檔案中的 `FIREBASE_CONFIG_PLACEHOLDER`
3. 部署 Firestore Rules：`firebase deploy --only firestore:rules`
4. 部署網站：`firebase deploy --only hosting`
5. 首位登入者在 Firestore 手動設定 `role: 'super', enabled: true`

## 目錄結構
```
public/
  index.html        # 登入頁
  dashboard.html    # 使用者後台
  admin.html        # 超管後台
  e/index.html      # 公開報名頁
firestore.rules     # Firestore 安全規則
firebase.json       # Firebase 設定
```
