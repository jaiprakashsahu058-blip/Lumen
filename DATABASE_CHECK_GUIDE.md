# How to Check Data Stored in Database

## Quick Summary

Your SQLite database is located at:
```
c:\Users\jaipr\Desktop\projecttimepass\project\lumen_transactions.db
```

---

## Method 1: Use Debug API Endpoints (Easiest)

### Step 1: Start the Flask App
```bash
python app.py
```

### Step 2: Open Browser and Visit These URLs

#### View All Transactions
```
http://localhost:5000/api/debug/transactions
```
Returns JSON with all transactions and count.

#### View All Receipts
```
http://localhost:5000/api/debug/receipts
```
Returns JSON with all receipts and count.

#### View Database Statistics
```
http://localhost:5000/api/debug/stats
```
Returns summary statistics:
- Total transactions (credit/debit breakdown)
- Total amounts
- Total receipts
- File location

---

## Method 2: Run Check Script (No Server Needed)

### Step 1: Run the Script
```bash
python check_database.py
```

### What It Shows:
- ✅ Total number of transactions
- ✅ Breakdown by type (credit/debit)
- ✅ Total amounts
- ✅ Recent 5 transactions
- ✅ Total receipts
- ✅ Recent 5 receipts
- ✅ Database size

### Optional: Export to CSV
The script will ask if you want to export:
- `transactions_export.csv`
- `receipts_export.csv`

---

## Method 3: Using Python Shell

### Step 1: Start Python in Project Directory
```bash
cd c:\Users\jaipr\Desktop\projecttimepass\project
python
```

### Step 2: Run These Commands
```python
# Import the app and models
from app import app, db
from modules.database.models import Transaction, Receipt
from modules.database.transaction_repo import TransactionRepository, ReceiptRepository

# Create app context
with app.app_context():
    # Get all transactions
    transactions = TransactionRepository.get_all()
    print(f"Total transactions: {len(transactions)}")
    
    # View first transaction
    if transactions:
        print(transactions[0].to_dict())
    
    # Get all receipts
    receipts = ReceiptRepository.get_all()
    print(f"Total receipts: {len(receipts)}")
    
    # View first receipt
    if receipts:
        print(receipts[0].to_dict())
    
    # Get credit transactions only
    credit = [t for t in transactions if t.type == 'credit']
    print(f"Credit transactions: {len(credit)}")
    
    # Calculate total credit amount
    total_credit = sum(t.amount for t in credit)
    print(f"Total credit: ₹{total_credit}")
```

---

## Method 4: SQLite Command Line

### Step 1: Open SQLite
```bash
sqlite3 lumen_transactions.db
```

### Step 2: Run SQL Queries
```sql
-- See all tables
.tables

-- Count transactions
SELECT COUNT(*) FROM transactions;

-- View recent transactions
SELECT txn_id, date, type, amount, merchant_name 
FROM transactions 
ORDER BY created_at DESC 
LIMIT 10;

-- Count by transaction type
SELECT type, COUNT(*) 
FROM transactions 
GROUP BY type;

-- Total amounts by type
SELECT type, SUM(amount) 
FROM transactions 
GROUP BY type;

-- Count receipts
SELECT COUNT(*) FROM receipts;

-- View recent receipts
SELECT receipt_id, issue_date, merchant_name, total_amount 
FROM receipts 
ORDER BY created_at DESC 
LIMIT 10;

-- Exit
.quit
```

---

## Method 5: DB Browser for SQLite (GUI Tool)

### Step 1: Download DB Browser
Download from: https://sqlitebrowser.org/

### Step 2: Open Database File
1. Open DB Browser for SQLite
2. Click "Open Database"
3. Navigate to: `c:\Users\jaipr\Desktop\projecttimepass\project\lumen_transactions.db`
4. Browse tables visually

### Features:
- ✅ Browse data in table format
- ✅ Search and filter
- ✅ Export to CSV/SQL
- ✅ Run custom SQL queries
- ✅ View schema

---

## Method 6: VS Code SQLite Extension

### Step 1: Install Extension
1. Open VS Code
2. Go to Extensions (Ctrl+Shift+X)
3. Search for "SQLite Viewer" or "SQLite"
4. Install

### Step 2: Open Database
1. Right-click on `lumen_transactions.db` in file explorer
2. Select "Open Database"
3. Browse tables in VS Code

---

## Quick Reference: What's Stored

### Transactions Table Fields:
- `txn_id` - Unique ID
- `description` - Raw email text
- `clean_description` - Cleaned description
- `merchant_name` - Merchant/vendor
- `amount` - Transaction amount
- `type` - credit/debit/unknown
- `date` - Transaction date
- `category` - Category
- `confidence_score` - LLM confidence (0-1)
- `created_at` - When stored

### Receipts Table Fields:
- `receipt_id` - Unique ID
- `merchant_name` - Merchant
- `total_amount` - Total amount
- `issue_date` - Receipt date
- `attachment_filename` - PDF filename
- `attachment_message_id` - Gmail message ID
- `raw_snippet` - Original email snippet
- `created_at` - When stored

---

## Troubleshooting

### Database File Not Found
```
❌ Error: no such file: lumen_transactions.db
```
**Solution**: Run the Flask app once to create the database:
```bash
python app.py
```

### Empty Database
```
Total transactions: 0
Total receipts: 0
```
**Solution**: Click "🔄 Sync Gmail" button in the app to fetch data.

### Permission Denied
```
❌ Error: database is locked
```
**Solution**: Close Flask app and any SQLite viewers, then try again.

---

## Example Output: Check Script

```
🔍 LUMEN Database Checker

================================================================================
DATABASE: lumen_transactions.db
CHECK TIME: 2025-11-15 07:40:00
================================================================================

📊 TABLES FOUND: 2
   - transactions
   - receipts

================================================================================
💳 TRANSACTIONS TABLE
================================================================================

Total Transactions: 45

By Type:
   credit: 12
   debit: 30
   unknown: 3

Total Amount by Type:
   credit: ₹45,230.00
   debit: ₹32,100.50

🔹 Recent 5 Transactions:
   [TXN_20251115...] 2025-11-14 | DEBIT | ₹500 | Swiggy
      Your order from McDonald's has been delivered...
   [TXN_20251115...] 2025-11-13 | CREDIT | ₹12000 | Salary
      Your account has been credited with INR 12000...

================================================================================
🧾 RECEIPTS TABLE
================================================================================

Total Receipts: 8
Total Receipt Amount: ₹5,430.00

🔹 Recent 5 Receipts:
   [RCP_20251115...] 2025-11-14 | Amazon | ₹1299
      📎 invoice_12345.pdf

================================================================================
💾 DATABASE SIZE: 124.50 KB
================================================================================

Export data to CSV? (y/n): 
```

---

## Best Practices

1. **Use Debug API** for quick checks while app is running
2. **Use Check Script** for detailed analysis without server
3. **Use DB Browser** for visual exploration and exports
4. **Use Python Shell** for programmatic access
5. **Use SQLite CLI** for advanced SQL queries

---

## Data Backup

### Backup Command
```bash
# Copy database file
copy lumen_transactions.db lumen_transactions_backup.db
```

### Restore Command
```bash
# Restore from backup
copy lumen_transactions_backup.db lumen_transactions.db
```

---

## Next Steps

1. ✅ Start Flask app: `python app.py`
2. ✅ Visit: `http://localhost:5000/api/debug/stats`
3. ✅ Or run: `python check_database.py`
4. ✅ Verify data is being stored
5. ✅ Test sync with: Click "🔄 Sync Gmail" button

---

**Questions?** Check the main README_SQLITE_INTEGRATION.md for more details.
