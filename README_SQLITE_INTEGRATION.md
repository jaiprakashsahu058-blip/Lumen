# LUMEN SQLite Transaction Storage System

## Overview

This system integrates a complete SQLite-backed transaction storage pipeline into the LUMEN Flask project. It uses a local LLM to extract structured data from Gmail emails and stores them in a relational database, eliminating the need to fetch Gmail data on every page load.

## Architecture

```
Gmail API → LLM Extraction → SQLite Storage → Flask Routes → Templates
```

### Key Components

1. **Database Layer** (`modules/database/`)
   - `models.py`: SQLAlchemy models for Transaction and Receipt
   - `transaction_repo.py`: Repository pattern for database operations

2. **LLM Extraction** (`modules/llm_extraction/`)
   - `extractor.py`: LLM API integration and data parsing

3. **Gmail Sync** (`modules/gmail_sync.py`)
   - Fetches new emails from Gmail
   - Extracts data using LLM
   - Stores in SQLite (no duplicates)

4. **Flask Routes** (`app.py`)
   - Dashboard, Receipts, Transactions load from SQLite
   - `/sync` route triggers Gmail fetch + LLM extraction

## Database Schema

### Transaction Table
- **txn_id** (Primary Key): Unique transaction identifier
- **description**: Raw transaction text
- **clean_description**: LLM-cleaned description
- **merchant_name**: Merchant/vendor name
- **payment_channel**: Payment method (UPI, card, etc.)
- **amount**: Transaction amount (float)
- **type**: debit/credit
- **date**: Transaction date (YYYY-MM-DD)
- **weekday**: Day of the week
- **time_of_day**: Time (HH:MM)
- **balance_after_txn**: Balance after transaction (optional)
- **category**: Transaction category
- **subcategory**: Sub-category
- **is_recurring**: Boolean flag
- **recurrence_interval**: Recurrence pattern (if applicable)
- **confidence_score**: LLM extraction confidence (0-1)
- **is_suspicious**: Suspicious transaction flag
- **embedding_version**: Version of extraction model
- **created_at**: Timestamp when stored

### Receipt Table
- **receipt_id** (Primary Key): Unique receipt identifier
- **receipt_type**: digital/physical
- **issue_date**: Receipt date (YYYY-MM-DD)
- **issue_time**: Time (HH:MM)
- **merchant_name**: Merchant name
- **merchant_address**: Merchant address (optional)
- **merchant_gst**: GST number (optional)
- **subtotal_amount**: Subtotal (float)
- **tax_amount**: Tax amount (float)
- **total_amount**: Total amount (float)
- **payment_method**: Payment method
- **extracted_confidence_score**: Confidence (0-1)
- **is_suspicious**: Suspicious receipt flag
- **embedding_version**: Extraction model version
- **attachment_filename**: PDF filename
- **attachment_message_id**: Gmail message ID
- **attachment_id**: Gmail attachment ID
- **raw_snippet**: Original email snippet
- **created_at**: Timestamp when stored

## LLM Integration

### Configuration
- **API URL**: `http://172.16.122.48:1234/v1/chat/completions`
- **Model**: `qwen2.5-coder-3b-instruct-mlx`

### Extraction Process

1. **Text Input**: Raw email snippet from Gmail
2. **LLM Prompt**: Structured extraction prompt
3. **Response**: Key-value pairs (one per line)
4. **Parsing**: Convert to Python dict
5. **Sanitization**: Type conversion (float, bool, int)
6. **Storage**: Save to SQLite via repository

### Sample LLM Prompt
```
Extract the transaction details from the text below.

Return ONLY this exact format. EACH FIELD MUST BE ON ITS OWN LINE.
NO quotes, NO commas, NO JSON, NO extra text, NO code blocks.

txn_id:
description:
clean_description:
merchant_name:
...

Text:
[email snippet]
```

## How It Works

### Initial Setup
1. User logs in with Gmail OAuth
2. Database tables are auto-created (SQLite)
3. No data in database yet

### First Sync
1. User clicks "🔄 Sync Gmail" button
2. System fetches transaction and receipt emails from Gmail
3. Each email is sent to LLM for extraction
4. LLM returns structured data
5. Data is parsed and stored in SQLite
6. Duplicates are skipped (by txn_id, message_id, or date+amount+merchant)

### Subsequent Page Loads
1. Dashboard, Receipts, Transactions pages load from SQLite
2. **NO Gmail API calls** (instant load)
3. Data is already structured and ready

### Periodic Sync
1. User clicks "Sync Gmail" when they want new data
2. Only new emails are processed
3. Already-stored transactions are skipped

## Installation & Setup

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Configure Environment Variables
Create `.env` file:
```
FLASK_SECRET_KEY=your_secret_key
GOOGLE_CLIENT_SECRET_FILE=client_secret.json
```

### 3. Run the Application
```bash
python app.py
```

The database file `lumen_transactions.db` will be created automatically.

## API Routes

### User Routes
- `GET /` - Landing page
- `GET /dashboard` - Dashboard (loads from SQLite)
- `GET /receipts` - Receipts page (loads from SQLite)
- `GET /transactions` - Transactions page (loads from SQLite)
- `GET /sync` - Trigger Gmail sync (redirects to dashboard)
- `GET /sync/api` - API endpoint for sync (returns JSON)

### OAuth Routes
- `GET /auth/google` - Start Google OAuth flow
- `GET /oauth2callback` - OAuth callback

### Utility Routes
- `GET /download/<message_id>/<attachment_id>/<filename>` - Download PDF
- `GET /logout` - Clear session

## Usage Flow

### For End Users
1. Login with Gmail account
2. Click "🔄 Sync Gmail" to fetch and extract data
3. Browse Dashboard, Receipts, and Transactions (instant load from SQLite)
4. Click "Sync Gmail" again to refresh with new emails

### For Developers
1. Modify extraction logic in `modules/llm_extraction/extractor.py`
2. Update database schema in `modules/database/models.py`
3. Add custom queries in `modules/database/transaction_repo.py`
4. Customize Gmail filters in `modules/gmail_sync.py`

## Key Features

✅ **Persistent Storage**: All data stored in SQLite  
✅ **No Duplicate Fetching**: Transactions fetched once and stored  
✅ **LLM Extraction**: Structured data extraction using local LLM  
✅ **Fast Loading**: Dashboard loads instantly from database  
✅ **Manual Sync**: User controls when to fetch new Gmail data  
✅ **Duplicate Prevention**: Multiple checks to avoid duplicate entries  
✅ **Receipt Management**: PDF attachments tracked with metadata  
✅ **Type Safety**: Automatic type conversion and validation  

## Troubleshooting

### LLM Connection Error
- Ensure LLM server is running at `http://172.16.122.48:1234`
- Check network connectivity
- Verify model name: `qwen2.5-coder-3b-instruct-mlx`

### Database Errors
- Delete `lumen_transactions.db` and restart (fresh database)
- Check SQLAlchemy logs for migration issues

### Gmail API Errors
- Verify `client_secret.json` is present
- Re-authenticate with Google
- Check Gmail API quotas

### Duplicate Transactions
- System checks by `txn_id`, `message_id`, and `date+amount+merchant`
- If duplicates appear, check LLM extraction consistency

## Performance Considerations

- **Initial Sync**: May take 30-60 seconds for 50 emails (LLM processing)
- **Dashboard Load**: < 100ms (SQLite query)
- **Sync Frequency**: Recommended once per day or on-demand

## Future Enhancements

- Background sync (Celery/Redis)
- Category auto-tagging based on merchant
- Spending analytics and predictions
- Export to CSV/Excel
- Multi-account support
- Real-time Gmail webhook integration

## File Structure

```
project/
├── app.py                          # Main Flask application
├── requirements.txt                # Python dependencies
├── .env                            # Environment variables
├── client_secret.json              # Google OAuth credentials
├── lumen_transactions.db           # SQLite database (auto-created)
├── modules/
│   ├── __init__.py
│   ├── gmail_sync.py               # Gmail fetching + LLM pipeline
│   ├── database/
│   │   ├── __init__.py
│   │   ├── models.py               # SQLAlchemy models
│   │   └── transaction_repo.py     # Database repository
│   └── llm_extraction/
│       ├── __init__.py
│       └── extractor.py            # LLM API + parsing logic
├── templates/
│   ├── base.html                   # Base template with sync button
│   ├── landing.html                # Login page
│   ├── dashboard.html              # Dashboard
│   ├── receipts.html               # Receipts page
│   └── transactions.html           # Transactions page
└── static/
    └── css/
        └── style.css               # Styles (includes flash messages)
```

## License

Internal use only - LUMEN Project
