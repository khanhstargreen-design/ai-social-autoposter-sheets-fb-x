# 5-Minute Setup & Handover Guide (EN / VI)

## 1. Prepare Google Sheets
1. Create a new Google Sheet.
2. Create Tab 1 named **`Content_Queue`** and import `templates/R67_Google_Sheet_Template.csv`.
3. *(Optional — Advanced)* Create Tab 2 named **`Watchlist_X`** and import `templates/Watchlist_X_Template.csv`, plus Tab 3 named **`Repost_Approval_Queue`** with columns: `source_handle, target_tweet_id, suggested_comment, status`.
4. Copy the Google Sheet ID from the URL (`https://docs.google.com/spreadsheets/d/<SHEET_ID>/edit`).

## 2. Configure API Credentials (Low-Cost Setup)
- **Gemini API Key:** Get a key at Google AI Studio (`aistudio.google.com`) and set `GEMINI_API_KEY`.
- **Facebook Page Token:** Connect a Meta Developer App with `pages_manage_posts` and `pages_read_engagement` permissions for your Facebook Page (note: official API supports Facebook Pages, not personal profiles).
- **X (Twitter) API v2:** Create an app in the X Developer Console, enable OAuth 2.0 with `tweet.read`, `tweet.write`, `users.read`, `offline.access`, and **set a monthly spending cap** (e.g., \$5–\$10/month) for complete budget safety.

## 3. Import & Activate in n8n
1. Open n8n → **Workflows** → **Import from File**.
2. Import `workflows/R67_Workflow_1_GoogleSheet_to_FB_X.json`.
3. Open the Google Sheets nodes and replace `REPLACE_WITH_GOOGLE_SHEET_ID` with your Sheet ID.
4. Run **Test Workflow** once with a `READY` row to verify both Facebook Page and X posts appear and the row updates to `POSTED`.
5. Toggle **Active** to run automatically 1–3 times per day.

---

## Hướng dẫn nhanh bằng Tiếng Việt
1. Tạo Google Sheet với tab **`Content_Queue`** (import file `templates/R67_Google_Sheet_Template.csv`).
2. Import file `workflows/R67_Workflow_1_GoogleSheet_to_FB_X.json` vào n8n.
3. Gắn credentials Google Sheets, Facebook Graph API (Page), X OAuth2 và biến `GEMINI_API_KEY` (xem `.env.example`).
4. Thay `REPLACE_WITH_GOOGLE_SHEET_ID` bằng ID bảng tính của bạn, bấm **Test Workflow** để kiểm tra 1 dòng `READY`, sau đó bật **Active**.
5. *(Gói nâng cao)* Import thêm `workflows/R67_Workflow_2_Watch_X_Accounts_Quote.json`, điền tài khoản cần theo dõi vào tab `Watchlist_X` và chọn `mode = APPROVAL` (chờ duyệt trên Sheet) hoặc `AUTO` (tự động Quote Tweet).
