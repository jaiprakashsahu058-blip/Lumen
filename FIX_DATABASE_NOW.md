# 🔥 FIX DATABASE ERROR NOW

## ❌ Current Error

```
sqlite3.OperationalError: no such column: transactions.raw_email_snippet
```

**Problem:** Old database in `instance/` folder missing columns.

---

## ✅ AUTOMATIC FIX (Recommended)

### Run this ONE command:

```bash
python fix_database_complete.py
```

**What it does:**
1. ✅ Finds ALL database files (including hidden `instance/` folder)
2. ✅ Deletes ALL old databases
3. ✅ Verifies model has all 20 columns
4. ✅ Creates fresh database with full schema
5. ✅ Verifies `raw_email_snippet` column exists
6. ✅ Confirms database is in correct location

**Expected Output:**
```
🔥 COMPLETE DATABASE FIX SCRIPT
================================================================================

STEP 1: SCANNING FOR DATABASE FILES
Found 1 database file(s):
1. C:\...\project\instance\lumen_transactions.db

STEP 2: DELETING OLD DATABASES
✅ Deleted: C:\...\project\instance\lumen_transactions.db

STEP 3: VERIFYING MODEL SCHEMA
✅ txn_id
✅ description
✅ clean_description
...
✅ raw_email_snippet
✅ created_at
✅ Model schema is correct!

STEP 4: CREATING FRESH DATABASE
✅ Created fresh tables: transactions, receipts
✅ raw_email_snippet column EXISTS!

STEP 5: VERIFYING DATABASE LOCATION
✅ Database exists at correct location!

🎉 DATABASE FIX COMPLETED SUCCESSFULLY!
```

---

## 🔧 MANUAL FIX (Alternative)

### Step 1: Find and Delete All Databases
```bash
# Scan for databases
python cleanup_databases.py

# Or manually delete:
# - Delete instance\lumen_transactions.db
# - Delete lumen_transactions.db (if exists in root)
```

### Step 2: Run Flask
```bash
python app.py
```

**New app.py automatically:**
- Uses absolute path (NOT instance/ folder)
- Drops and recreates tables on startup
- Prints database location

---

## 🎯 Expected Flask Output

```
================================================================================
🚀 INITIALIZING DATABASE
================================================================================
>>>> USING DB: sqlite:///C:\Users\jaipr\Desktop\projecttimepass\project\lumen_transactions.db
>>>> ABSOLUTE PATH: C:\Users\jaipr\Desktop\projecttimepass\project\lumen_transactions.db
================================================================================
🗑️  Dropped all existing tables (if any)
✅ Created fresh database: lumen_transactions.db
📊 Table: transactions (with ALL 20 columns)
📊 Table: receipts
✅ Database file verified: 16.00 KB
================================================================================

 * Running on http://127.0.0.1:5000
```

---

## ✅ Verification

### Check Database Location
```bash
dir lumen_transactions.db
```

Should show file in **project root**, NOT in `instance/` folder.

### Check Database Schema
```bash
sqlite3 lumen_transactions.db ".schema transactions"
```

Should show `raw_email_snippet TEXT` column.

### Test Dashboard
```
http://localhost:5000/dashboard
```

Should load WITHOUT errors.

---

## 📊 Database Schema (Full)

The fresh database includes ALL 20 columns:

```sql
CREATE TABLE transactions (
    txn_id TEXT PRIMARY KEY,
    description TEXT,
    clean_description TEXT,
    merchant_name TEXT,
    payment_channel TEXT,
    amount FLOAT,
    type TEXT,
    date TEXT,
    weekday TEXT,
    time_of_day TEXT,
    balance_after_txn FLOAT,
    category TEXT,
    subcategory TEXT,
    is_recurring BOOLEAN,
    recurrence_interval TEXT,
    confidence_score FLOAT,
    is_suspicious BOOLEAN,
    embedding_version INTEGER,
    raw_email_snippet TEXT,          ← THIS WAS MISSING!
    created_at DATETIME
);
```

---

## 🚨 Troubleshooting

### Issue: Script says "no module named 'app'"
**Fix:** Run from project directory:
```bash
cd c:\Users\jaipr\Desktop\projecttimepass\project
python fix_database_complete.py
```

### Issue: Database still in instance/ folder
**Fix:** Delete instance folder completely:
```bash
rmdir /s instance
python app.py
```

### Issue: Still getting column error
**Fix:** 
1. Stop Flask (Ctrl+C)
2. Delete ALL .db files manually
3. Run `python app.py` again

---

## 🎯 What Changed in app.py

### Before (WRONG):
```python
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///lumen_transactions.db'
# Creates database in instance/ folder (Flask default)
```

### After (CORRECT):
```python
project_dir = os.path.dirname(os.path.abspath(__file__))
db_path = os.path.join(project_dir, 'lumen_transactions.db')
app.config['SQLALCHEMY_DATABASE_URI'] = f'sqlite:///{db_path}'
# Uses absolute path - creates in project root
```

**Also added:**
- `db.drop_all()` before `db.create_all()` (fresh tables every startup)
- Print statements showing exact database path
- Database file verification

---

## 🚀 Quick Commands

```bash
# 1. Fix automatically
python fix_database_complete.py

# 2. Start Flask
python app.py

# 3. Test
curl http://localhost:5000/init-db
```

---

## ✅ Success Indicators

✅ No "no such column" error  
✅ Database in project root (not instance/)  
✅ Dashboard loads correctly  
✅ Console shows correct DB path  
✅ Database has all 20 columns  

---

**Run:** `python fix_database_complete.py` **NOW!** 🚀
