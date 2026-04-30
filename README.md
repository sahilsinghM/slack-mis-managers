# Slack MIS Managers to Google Sheets Automation

Automatically syncs reject case data from the `mis-managers` Slack channel to a Google Sheet.

## n8n Workflow Setup

### 1. Import the Workflow
1. Open your n8n instance
2. Go to **Workflows** → **Import from File**
3. Select `n8n-workflow.json`

### 2. Configure Slack Credentials
1. In n8n, go to **Credentials** → **New** → **Slack API**
2. Add your Slack Bot Token
3. Required Bot Token Scopes:
   - `channels:history` (for public channels)
   - `groups:history` (for private channels like mis-managers)
   - `users:read` (to get user info)

### 3. Configure Google Sheets Credentials
1. In n8n, go to **Credentials** → **New** → **Google Sheets OAuth2 API** (or Service Account)
2. Add your credentials
3. Create a Google Sheet and note the Sheet ID from the URL:
   `https://docs.google.com/spreadsheets/d/SHEET_ID_HERE/edit`

### 4. Update Workflow Settings
1. **Slack Trigger node**: Set the channel ID for `mis-managers`
   - Find channel ID: Right-click channel in Slack → Copy Link → ID is at the end
2. **Google Sheets node**: Set your Sheet ID and sheet name

### 5. Activate the Workflow
1. Click **Activate** toggle in the top-right
2. The workflow will now trigger on every new message in the channel

## Data Flow

```
Slack Message (TSV) → Parse TSV → Add Metadata → Append to Google Sheet
```

### Added Columns
- **Message Posted By**: Slack user ID who posted the message
- **Message Posted At**: Timestamp when message was posted (ISO format)

## Troubleshooting

### Slack trigger not working?
- Ensure the bot is invited to the private channel (`/invite @your-bot-name`)
- Check that the bot has `groups:history` scope for private channels

### Data not parsing correctly?
- Verify the message is tab-separated (TSV format)
- Check the Code node execution logs in n8n

### Google Sheets errors?
- Ensure the service account/OAuth has edit access to the sheet
- Verify the Sheet ID and sheet name are correct
