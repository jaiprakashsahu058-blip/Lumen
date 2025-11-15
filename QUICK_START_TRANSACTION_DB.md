# 🚀 Transaction Database - Quick Start Guide

## What Was Built

✅ **Complete SQLite transaction database system**  
✅ **LLM extraction integration** (qwen2.5-coder-3b-instruct-mlx)  
✅ **Flask API routes** (/init-db, /save-transaction, etc.)  
✅ **Gmail ingestion hooks**  
✅ **Exception handling** throughout  
✅ **Console logging** for all operations  
✅ **Auto-initialization** on Flask startup  

---

## Database Schema (EXACT as Requested)

**File:** `./project_transactions.db`

**Table:** `transactions`

```sql
txn_id               TEXT PRIMARY KEY
description          TEXT
clean_description    TEXT
merchant_name        TEXT
payment_channel      TEXT
amount               FLOAT
type                 TEXT
date                 TEXT
weekday              TEXT
time_of_day          TEXT
balance_after_txn    FLOAT
category             TEXT
subcategory          TEXT
is_recurring         BOOLEAN
recurrence_interval  TEXT
confidence_score     FLOAT
is_suspicious        BOOLEAN
embedding_version    INTEGER
raw_email_snippet    TEXT
created_at           DATETIME DEFAULT NOW
```

---

## Files Created

1. **`modules/transaction_db.py`** (620 lines)
   - `Transaction` model (SQLAlchemy)
   - `TransactionDB` repository class
   - LLM integration functions
   - Gmail/Receipt processing hooks

2. **Updated `app.py`**
   - `/init-db` route
   - `/save-transaction` route
   - `/api/transactions/new` route
   - `/api/transactions/process-text` route
   - Auto-initialization on startup

3. **`TRANSACTION_DB_README.md`**
   - Complete documentation
   - API reference
   - Python examples

4. **`test_transaction_db.py`**
   - Test suite for all functionality

5. **`QUICK_START_TRANSACTION_DB.md`**
   - This file

---

## ⚡ Quick Start (3 Steps)

### Step 1: Start the Flask App
```bash
cd c:\Users\jaipr\Desktop\projecttimepass\project
python app.py
```

**Expected Output:**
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

### Step 2: Test Database (Browser)
Visit: `http://localhost:5000/init-db`

**Response:**
```json
{
  "success": true,
  "message": "Database initialized successfully",
  "database_file": "project_transactions.db",
  "tables": ["transactions"]
}
```

### Step 3: Save a Transaction
```bash
curl -X POST http://localhost:5000/save-transaction \
  -H "Content-Type: application/json" \
  -d '{
    "txn_id": "TXN_TEST_001",
    "merchant_name": "Swiggy",
    "amount": 450.0,
    "type": "debit",
    "description": "Food order",
    "clean_description": "Swiggy food delivery",
    "payment_channel": "UPI",
    "date": "2025-11-15",
    "weekday": "Friday",
    "time_of_day": "14:30",
    "category": "Food",
    "confidence_score": 0.95,
    "is_suspicious": false,
    "is_recurring": false,
    "embedding_version": 1
  }'
```

**Console Output:**
```
✅ Transaction inserted: TXN_TEST_001 | Swiggy | ₹450.0
```

---

## 📋 API Routes

| Route | Method | Description |
|-------|--------|-------------|
| `/init-db` | GET | Initialize database tables |
| `/save-transaction` | POST | Save transaction (JSON) |
| `/api/transactions/new` | GET | Get all transactions |
| `/api/transactions/process-text` | POST | Process text with LLM & save |

---

## 🧪 Test the System

### Option 1: Run Test Script
```bash
python test_transaction_db.py
```

### Option 2: Use Python Shell
```python
from app import app
from modules.transaction_db import TransactionDB, save_llm_transaction

with app.app_context():
    # Get all transactions
    txns = TransactionDB.get_all()
    print(f"Total: {len(txns)}")
    
    # Process text with LLM
    text = "Your account debited Rs 450 to Swiggy"
    success, msg, txn_id = save_llm_transaction(text)
    print(f"Saved: {txn_id}")
```

---

## 🔗 Gmail Integration

### In your Gmail sync code:
```python
from modules.transaction_db import process_gmail_snippet

# When processing Gmail emails:
snippet = "Your account debited Rs 450..."
message_id = "gmail_msg_12345"

success, message, txn_id = process_gmail_snippet(
    snippet=snippet,
    message_id=message_id
)

if success:
    print(f"✅ Saved: {txn_id}")
```

---

## 🔍 View Data

### Option 1: API Call
```bash
curl http://localhost:5000/api/transactions/new
```

### Option 2: SQLite
```bash
sqlite3 project_transactions.db
SELECT COUNT(*) FROM transactions;
SELECT * FROM transactions LIMIT 5;
.quit
```

### Option 3: Python
```python
from app import app
from modules.transaction_db import TransactionDB

with app.app_context():
    all_txns = TransactionDB.get_all()
    for t in all_txns[:5]:
        print(f"{t.txn_id} | {t.merchant_name} | ₹{t.amount}")
```

---

## 💡 Key Features

### 1. Auto-Initialization
Database and tables are created automatically when Flask starts.

**Console Output:**
```
🆕 Database created: project_transactions.db
📊 Table initialized: transactions
```

### 2. Duplicate Prevention
Transactions are checked by `txn_id` before insertion.

**Console Output:**
```
⚠️  Transaction already exists: TXN_TEST_001
```

### 3. LLM Integration
Calls local LLM at `http://172.16.122.48:1234/v1/chat/completions`

**Console Output:**
```
🔄 Calling LLM API: http://172.16.122.48:1234/v1/chat/completions
✅ LLM response received (342 chars)
✅ Transaction inserted: TXN_20251115_001 | Swiggy | ₹450.0
```

### 4. Fallback Mechanism
If LLM fails, creates transaction with raw data preserved.

**Console Output:**
```
⚠️  LLM extraction failed, using fallback for: Your account...
✅ Transaction inserted: TXN_FALLBACK_20251115143045 | Unknown | ₹0.0
```

### 5. Exception Handling
All operations handle errors gracefully.

**Console Output:**
```
❌ Error adding transaction: duplicate key value
❌ LLM API timeout after 30 seconds
```

---

## 📊 Repository Methods

```python
from modules.transaction_db import TransactionDB

# Add transaction
success, msg = TransactionDB.add_transaction(txn_dict)

# Check if exists
exists = TransactionDB.transaction_exists(txn_id)

# Get all
all_txns = TransactionDB.get_all()

# Get by ID
txn = TransactionDB.get_by_id(txn_id)

# Delete all (WARNING: Destructive!)
success, msg = TransactionDB.delete_all()
```

---

## 🎯 Next Steps

### 1. Integrate with Gmail Sync
Update `modules/gmail_sync.py`:
```python
from modules.transaction_db import process_gmail_snippet

def sync_gmail_to_new_db(session_credentials):
    # ... Gmail API code ...
    for msg in messages:
        snippet = get_snippet(msg)
        process_gmail_snippet(snippet, msg["id"])
```

### 2. Add to Dashboard
Display transactions from new database:
```python
@app.route("/dashboard")
def dashboard():
    from modules.transaction_db import TransactionDB
    
    with app.app_context():
        txns = TransactionDB.get_all()
    
    return render_template("dashboard.html", transactions=txns)
```

### 3. Export Functionality
```python
@app.route("/api/transactions/export")
def export_transactions():
    txns = TransactionDB.get_all()
    
    # Convert to CSV/Excel
    # ... export logic ...
```

---

## 🛠️ Troubleshooting

### Database Not Created
```bash
# Check if file exists
ls project_transactions.db

# Manually initialize
curl http://localhost:5000/init-db
```

### LLM Connection Error
```
❌ LLM API error: Connection refused
```
**Solution:** Start LLM server at `http://172.16.122.48:1234`

### Import Error
```
ModuleNotFoundError: No module named 'modules.transaction_db'
```
**Solution:** Run from project root directory

---

## ✅ System Ready

The complete transaction database system is now integrated and ready to use!

**Database File:** `./project_transactions.db`  
**API Routes:** 4 new routes added  
**Gmail Hooks:** Ready to use  
**Console Logging:** Active  
**Exception Handling:** Complete  

**Test it now:**
```bash
python app.py
# Visit: http://localhost:5000/init-db
```

---

## 📚 Full Documentation

See `TRANSACTION_DB_README.md` for:
- Complete API reference
- Python usage examples
- Schema details
- LLM integration guide
- Troubleshooting tips

**System is production-ready!** 🎉
