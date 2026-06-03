# 📌 Pinterest → Instagram Automation (n8n)

Auto-posts 3 Pinterest images per day to Instagram. Queue managed in Google Sheets.

---

## 🗂️ Your Google Sheet

**Sheet ID:** `15jDXVQTA7mjc9vWkF134EGWGvmvdNrzchNsjdSbN960`

Sheet must have **exactly 2 columns** in the header row:

| A             | B      |
|---------------|--------|
| Pinterest_URL | Status |

Status values used by the system:
- `PENDING` — waiting to be posted
- `POSTED` — successfully posted (never posted again)
- `FAILED` — error occurred (change back to PENDING to retry)

---

## 🚀 Setup Steps

### 1. Import both workflows into n8n

- `workflow1_add_urls.json` → adds URLs to queue via webhook
- `workflow2_daily_post.json` → posts 1 URL at each of 3 daily times

### 2. Connect Google Sheets

In n8n → **Credentials** → New → **Google Sheets OAuth2 API**  
After creating, copy the credential ID and replace `REPLACE_GOOGLE_CRED_ID` in both workflow files before importing.

### 3. Connect Telegram

1. Message [@BotFather](https://t.me/BotFather) → `/newbot` → get your token
2. n8n → Credentials → New → **Telegram API** → paste token
3. Copy credential ID → replace `REPLACE_TELEGRAM_CRED_ID` in workflow files

**Your Telegram Chat ID:** `7446081188` (already set in workflows)

### 4. Instagram

**Account ID:** `967454269255245` (already set)  
**Token:** already set in workflows

> ⚠️ Instagram tokens expire in **60 days**. Refresh at:
> ```
> GET https://graph.facebook.com/v19.0/oauth/access_token
>   ?grant_type=fb_exchange_token
>   &client_id=YOUR_APP_ID
>   &client_secret=YOUR_APP_SECRET
>   &fb_exchange_token=CURRENT_TOKEN
> ```

### 5. Fix error workflow ID

After importing Workflow 2, open it and note its n8n ID from the URL.  
Go to workflow settings → **Error Workflow** → select Workflow 2 itself.

### 6. Activate both workflows

Toggle each to **Active** ✅

---

## 📬 Adding Pinterest URLs

Once Workflow 1 is active, copy its **Webhook URL** and POST to it:

```bash
curl -X POST "https://YOUR-N8N-DOMAIN/webhook/add-pinterest-url" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.pinterest.com/pin/123456789/"}'
```

Or use Postman / any HTTP client.

**Accepted formats:**
- `https://pinterest.com/pin/123456789/`
- `https://www.pinterest.com/pin/123456789/`
- `https://pin.it/AbCdE123`

Duplicate URLs return `409 Conflict` and are not added again.

---

## ⏰ Post Schedule (IST)

| Cron (UTC) | IST Time |
|---|---|
| `0 3 * * *` | 8:30 AM IST |
| `0 7 * * *` | 12:30 PM IST |
| `30 13 * * *` | 7:00 PM IST |

Each run posts **1 URL** → 3 posts per day total.

---

## 🔄 Retry Failed Posts

1. Open Google Sheet
2. Find row with `Status = FAILED`
3. Change it back to `PENDING`
4. Will be picked up at next scheduled run

---

## 📁 Files

```
workflow1_add_urls.json    — Import into n8n (webhook queue)
workflow2_daily_post.json  — Import into n8n (daily poster)
README.md                  — This file
```

---

## 🛡️ Notes

- Pinterest image extraction uses 4 fallback strategies (no API key needed)
- If Pinterest blocks: try using direct `pinterest.com/pin/ID` URLs not `pin.it` shortlinks
- Instagram allows max 25 posts/day — 3/day is well within limits
- The system **never re-posts** a URL marked `POSTED`
