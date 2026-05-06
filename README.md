# Gmail Auto-Clean — n8n Workflow

An automated n8n workflow that cleans your Gmail inbox daily at 2 AM and sends you a summary report.

---

## What It Does

Runs every night and deletes emails across 5 categories:

| Category | Rule |
|---|---|
| Spam | All emails in spam folder |
| Promotions | Promotional emails older than 30 days |
| Social & Updates | Social/update emails older than 60 days |
| Large Attachments | Emails with attachments >5MB older than 14 days |
| Old Unread | Unread emails older than 1 year (excludes sent/drafts) |

After deletion, it empties the trash and sends a summary report to your email.

---

## Prerequisites

- A running [n8n](https://n8n.io) instance (self-hosted or cloud)
- A Gmail account with OAuth2 credentials configured in n8n

---

## Setup

### 1. Import the Workflow

**Option A — via n8n UI:**
1. Open your n8n instance
2. Go to **Workflows → Import from file**
3. Select `gmail_auto_clean_workflow.json`

**Option B — via n8n MCP (Claude Code):**
```bash
# The workflow can be uploaded directly using the n8n MCP tool
# See the MCP section below
```

### 2. Configure Gmail Credentials

1. In n8n, go to **Credentials → New → Gmail OAuth2**
2. Follow the OAuth2 setup for Gmail API
3. Open the imported workflow
4. Click each node that shows a credential warning
5. Select your Gmail OAuth2 credential from the dropdown
6. Save the workflow

> Nodes requiring credentials: `Get Spam Emails`, `Delete Spam`, `Get Promotions Emails`, `Delete Promotions`, `Get Social Emails`, `Delete Social`, `Get Large Attachment Emails`, `Delete Large Attachments`, `Get Old Unread Emails`, `Delete Old Unread`, `Empty Trash`, `Send Summary Email`

### 3. Set Your Email Address

The **Send Summary Email** node sends the report to `srautomateai@gmail.com` by default.  
Update it to your own email address before activating.

### 4. Activate the Workflow

Toggle the workflow **Active** switch in n8n. It will run automatically at 2 AM daily.

---

## Workflow Structure

```
[Daily 2AM Schedule]
        │
        ▼
[Get Spam Emails] → [Extract Spam IDs] → [Delete Spam]
        │
        ▼
[Get Promotions Emails] → [Extract Promo IDs] → [Delete Promotions]
        │
        ▼
[Get Social Emails] → [Extract Social IDs] → [Delete Social]
        │
        ▼
[Get Large Attachment Emails] → [Extract Large IDs] → [Delete Large Attachments]
        │
        ▼
[Get Old Unread Emails] → [Extract Unread IDs] → [Delete Old Unread]
        │
        ▼
[Empty Trash]
        │
        ▼
[Build Summary] → [Send Summary Email]
```

**19 nodes total** | Runs sequentially | `continueOnFail: true` on all deletion steps

---

## Summary Email Sample

```
Gmail Auto-Clean Report
Date: May 6, 2026

Emails deleted by category:
  Spam:                        42
  Promotions (>30 days):      158
  Social & Updates (>60 days): 87
  Large Attachments (>5MB):    13
  Old Unread (>1 year):        34

Total deleted: 334
Trash has been permanently emptied.

Max per category searched: 500 emails.
Run again tomorrow for another clean pass.

— Gmail Auto-Clean (n8n)
```

---

## Notes

- Each category searches a **maximum of 500 emails per run**. For heavily loaded inboxes, run it multiple days in a row to fully clean up.
- The workflow uses **Gmail API directly** (HTTP Request nodes) for batch deletion — more efficient than individual Gmail nodes.
- Deletion counts are tracked using **n8n static data** across nodes and reset after each run.
- The schedule runs at **2 AM local server time** (adjust the cron expression in the Schedule node if needed).

---

## Customization

| Change | Where |
|---|---|
| Run time | `Daily 2AM Schedule` node → cron expression |
| Promotions age | `Get Promotions Emails` node → query `older_than:30d` |
| Social age | `Get Social Emails` node → query `older_than:60d` |
| Attachment size | `Get Large Attachment Emails` node → query `size:5m` |
| Unread age | `Get Old Unread Emails` node → query `older_than:365d` |
| Max emails/run | Any `Get *` node → `maxResults` parameter |
| Report recipient | `Send Summary Email` node → `sendTo` field |

---

## License

MIT — see [LICENSE](LICENSE)
