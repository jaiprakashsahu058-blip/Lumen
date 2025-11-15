# Transaction Database System Documentation

## Overview

Complete SQLite-backed transaction storage system with LLM extraction integration. Stores enriched transaction records extracted from Gmail emails and receipt processing.

---

## Database Schema

### Location
```
./project_transactions.db
```

### Table: `transactions`

| Column | Type | Description |
|--------|------|-------------|
| `txn_id` | TEXT PRIMARY KEY | Unique transaction identifier |
| `description` | TEXT | Raw transaction description |
| `clean_description` | TEXT | LLM-cleaned description |
| `merchant_name` | TEXT | Merchant/vendor name |
| `payment_channel` | TEXT | Payment method (UPI, card, etc.) |
| `amount` | FLOAT | Transaction amount |
| `type` | TEXT | credit/debit |
| `date` | TEXT | Transaction date (YYYY-MM-DD) |
| `weekday` | TEXT | Day of week |
| `time_of_day` | TEXT | Time (HH:MM) |
| `balance_after_txn` | FLOAT | Balance after transaction |
| `category` | TEXT | Transaction category |
| `subcategory` | TEXT | Sub-category |
| `is_recurring` | BOOLEAN | Recurring transaction flag |
| `recurrence_interval` | TEXT | Recurrence pattern |
| `confidence_score` | FLOAT | LLM extraction confidence (0-1) |
| `is_suspicious` | BOOLEAN | Suspicious transaction flag |
| `embedding_version` | INTEGER | LLM model version |
| `raw_email_snippet` | TEXT | Original email/receipt text |
| `created_at` | DATETIME | Timestamp when stored |

---

## API Routes

### 1. Initialize Database
```http
GET /init-db
```

**Description:** Manually initialize/reinitialize database tables.

**Response:**
```json
{
  "success": true,
  "message": "Database initialized successfully",
  "database_file": "project_transactions.db",
  "tables": ["transactions"]
}
```

**Console Output:**
```
🔧 Manual database initialization requested
✅ Database tables created/verified: project_transactions.db
📊 Table: transactions
```

---

### 2. Save Transaction (Manual)
```http
POST /save-transaction
Content-Type: application/json
```

**Request Body:**
```json
{
  "txn_id": "TXN_20251115_001",
  "description": "Payment to Swiggy",
  "clean_description": "Food delivery - Swiggy",
  "merchant_name": "Swiggy",
  "payment_channel": "UPI",
  "amount": 450.0,
  "type": "debit",
  "date": "2025-11-15",
  "weekday": "Friday",
  "time_of_day": "14:30",
  "balance_after_txn": 5000.0,
  "category": "Food",
  "subcategory": "Delivery",
  "is_recurring": false,
  "recurrence_interval": null,
  "confidence_score": 0.95,
  "is_suspicious": false,
  "embedding_version": 1,
  "raw_email_snippet": "Your payment of Rs 450 to Swiggy was successful"
}
```

**Response (Success):**
```json
{
  "success": true,
  "message": "Transaction added successfully",
  "txn_id": "TXN_20251115_001"
}
```

**Response (Duplicate):**
```json
{
  "success": false,
  "error": "Transaction already exists: TXN_20251115_001"
}
```

**Console Output:**
```
✅ Transaction inserted: TXN_20251115_001 | Swiggy | ₹450.0
```

---

### 3. Process Text with LLM
```http
POST /api/transactions/process-text
Content-Type: application/json
```

**Description:** Send raw text, extract with LLM, and save to database.

**Request Body:**
```json
{
  "text": "Your account has been debited with Rs 450 for payment to Swiggy via UPI on 2025-11-15 at 14:30. Available balance: Rs 5000",
  "source": "gmail"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Transaction added successfully",
  "txn_id": "TXN_20251115143045123456"
}
```

**Console Output:**
```
================================================================================
🔍 Processing transaction from text source...
================================================================================
🔄 Calling LLM API: http://172.16.122.48:1234/v1/chat/completions
✅ LLM response received (342 chars)
✅ Transaction inserted: TXN_20251115143045123456 | Swiggy | ₹450.0
✅ Transaction saved successfully: TXN_20251115143045123456
================================================================================
```

---

### 4. Get All Transactions
```http
GET /api/transactions/new
```

**Response:**
```json
{
  "success": true,
  "count": 15,
  "transactions": [
    {
      "txn_id": "TXN_...",
      "merchant_name": "Swiggy",
      "amount": 450.0,
      "type": "debit",
      "date": "2025-11-15",
      ...
    }
  ]
}
```

---

## Python API Usage

### Import the Module
```python
from modules.transaction_db import (
    TransactionDB,
    save_llm_transaction,
    process_gmail_snippet,
    process_attachment_text
)
```

### 1. Add Transaction Manually
```python
txn_data = {
    'txn_id': 'TXN_20251115_001',
    'description': 'Payment to Swiggy',
    'merchant_name': 'Swiggy',
    'amount': 450.0,
    'type': 'debit',
    'date': '2025-11-15',
    # ... other fields
}

success, message = TransactionDB.add_transaction(txn_data)
if success:
    print(f"✅ {message}")
else:
    print(f"❌ {message}")
```

### 2. Process with LLM
```python
text = "Your account debited Rs 450 to Swiggy via UPI"

success, message, txn_id = save_llm_transaction(
    text_source=text,
    raw_snippet=text
)

print(f"Transaction ID: {txn_id}")
```

### 3. Gmail Integration Hook
```python
# From Gmail extraction flow
snippet = "Your account has been debited..."
message_id = "gmail_msg_12345"

success, message, txn_id = process_gmail_snippet(
    snippet=snippet,
    message_id=message_id
)
```

### 4. Receipt Processing
```python
attachment_text = "Invoice from Amazon - Total: Rs 1299"
filename = "invoice_12345.pdf"

success, message, txn_id = process_attachment_text(
    attachment_text=attachment_text,
    filename=filename
)
```

### 5. Query Database
```python
# Get all transactions
all_txns = TransactionDB.get_all()
print(f"Total: {len(all_txns)}")

# Get specific transaction
txn = TransactionDB.get_by_id('TXN_20251115_001')
if txn:
    print(txn.to_dict())

# Check if exists
exists = TransactionDB.transaction_exists('TXN_20251115_001')
```

---

## LLM Integration

### Configuration
```python
LM_API_URL = "http://172.16.122.48:1234/v1/chat/completions"
MODEL = "qwen2.5-coder-3b-instruct-mlx"
```

### Extraction Flow
```
Raw Text
    ↓
call_llm_for_info(text)
    ↓
LLM API (qwen2.5-coder-3b-instruct-mlx)
    ↓
parse_llm_response(response)
    ↓
sanitize_transaction_dict(parsed)
    ↓
TransactionDB.add_transaction(sanitized)
    ↓
SQLite Database
```

### Fallback Mechanism
If LLM extraction fails, the system creates a fallback transaction with:
- `txn_id`: Generated timestamp-based ID
- `merchant_name`: "Unknown"
- `amount`: 0.0
- `confidence_score`: 0.0
- `raw_email_snippet`: Original text preserved

This ensures **no data is lost**, even if LLM is unavailable.

---

## Exception Handling

All database operations handle exceptions gracefully:

```python
try:
    success, message = TransactionDB.add_transaction(data)
    if success:
        print("✅ Transaction inserted")
    else:
        print(f"⚠️ {message}")
except Exception as e:
    print(f"❌ Error: {str(e)}")
    # Database rolled back automatically
```

---

## Console Logging

### Database Initialization
```
================================================================================
🚀 INITIALIZING DATABASES
================================================================================
🆕 Database created: project_transactions.db
📊 Table initialized: transactions
✅ Legacy database: lumen_transactions.db
================================================================================
```

### Transaction Insertion
```
✅ Transaction inserted: TXN_20251115_001 | Swiggy | ₹450.0
```

### LLM Processing
```
================================================================================
🔍 Processing transaction from text source...
================================================================================
🔄 Calling LLM API: http://172.16.122.48:1234/v1/chat/completions
✅ LLM response received (342 chars)
✅ Transaction inserted: TXN_20251115143045 | Swiggy | ₹450.0
✅ Transaction saved successfully: TXN_20251115143045
================================================================================
```

### Errors
```
❌ LLM API timeout after 30 seconds
⚠️ LLM extraction failed, creating fallback transaction
❌ Error adding transaction: duplicate key value
```

---

## Testing the System

### 1. Start the Application
```bash
python app.py
```

Expected output:
```
================================================================================
🚀 INITIALIZING DATABASES
================================================================================
🆕 Database created: project_transactions.db
📊 Table initialized: transactions
✅ Legacy database: lumen_transactions.db
================================================================================

 * Running on http://127.0.0.1:5000
```

### 2. Initialize Database (Optional)
```bash
curl http://localhost:5000/init-db
```

### 3. Test Manual Save
```bash
curl -X POST http://localhost:5000/save-transaction \
  -H "Content-Type: application/json" \
  -d '{
    "txn_id": "TXN_TEST_001",
    "merchant_name": "Test Merchant",
    "amount": 100.0,
    "type": "debit",
    "description": "Test transaction",
    "clean_description": "Test",
    "payment_channel": "UPI",
    "date": "2025-11-15",
    "weekday": "Friday",
    "time_of_day": "10:00",
    "category": "Other",
    "confidence_score": 1.0,
    "is_suspicious": false,
    "is_recurring": false,
    "embedding_version": 1
  }'
```

### 4. Test LLM Processing
```bash
curl -X POST http://localhost:5000/api/transactions/process-text \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Your account has been debited with Rs 450 to Swiggy via UPI",
    "source": "gmail"
  }'
```

### 5. View All Transactions
```bash
curl http://localhost:5000/api/transactions/new
```

---

## Database File

### Location
```
c:\Users\jaipr\Desktop\projecttimepass\project\project_transactions.db
```

### Check with SQLite
```bash
sqlite3 project_transactions.db

# View table schema
.schema transactions

# Count transactions
SELECT COUNT(*) FROM transactions;

# View recent 5
SELECT txn_id, date, type, amount, merchant_name 
FROM transactions 
ORDER BY created_at DESC 
LIMIT 5;

.quit
```

---

## Gmail Integration Example

### Update Gmail Sync to Use New DB

In `modules/gmail_sync.py`, add:

```python
from modules.transaction_db import process_gmail_snippet

def sync_gmail_transactions_new(session_credentials):
    """Sync Gmail using new transaction database"""
    creds = Credentials(**session_credentials)
    gmail = build("gmail", "v1", credentials=creds)
    
    tx_query = '(from:bank OR from:paytm) AND (credited OR debited)'
    result = gmail.users().messages().list(userId="me", q=tx_query, maxResults=50).execute()
    messages = result.get("messages", [])
    
    for msg in messages:
        full_msg = gmail.users().messages().get(userId="me", id=msg["id"], format="full").execute()
        snippet = full_msg.get("snippet", "")
        
        # Process with LLM and save to DB
        success, message, txn_id = process_gmail_snippet(
            snippet=snippet,
            message_id=msg["id"]
        )
        
        if success:
            print(f"✅ Processed: {txn_id}")
```

---

## Troubleshooting

### Database File Not Created
```bash
# Check permissions
ls -la project_transactions.db

# Manually initialize
curl http://localhost:5000/init-db
```

### LLM Connection Error
```
❌ LLM API error: Connection refused
```
**Solution:** Ensure LLM server is running at `http://172.16.122.48:1234`

### Duplicate Transaction
```
❌ Transaction already exists: TXN_...
```
**Solution:** This is expected behavior. Use a different `txn_id` or update existing record.

### Import Error
```
ModuleNotFoundError: No module named 'modules.transaction_db'
```
**Solution:** Ensure you're running from project root directory.

---

## Performance Notes

- **Database**: SQLite (serverless, fast for < 100K records)
- **LLM Timeout**: 30 seconds per request
- **Batch Processing**: Process 50 emails at a time
- **Duplicate Check**: O(1) lookup by primary key

---

## Next Steps

1. ✅ Test database creation: Visit `/init-db`
2. ✅ Test manual save: POST to `/save-transaction`
3. ✅ Test LLM processing: POST to `/api/transactions/process-text`
4. ✅ Integrate with Gmail sync flow
5. ✅ Add frontend UI for viewing transactions
6. ✅ Export to CSV/Excel

---

## Files Created

1. **`modules/transaction_db.py`** - Complete database module (600+ lines)
2. **Updated `app.py`** - New routes and initialization
3. **`project_transactions.db`** - Auto-created SQLite database
4. **`TRANSACTION_DB_README.md`** - This documentation

---

## Support

For issues or questions, check:
- Console logs for error messages
- Database file exists: `project_transactions.db`
- LLM server is accessible
- All required fields provided in API calls

**System is ready to use!** 🚀
