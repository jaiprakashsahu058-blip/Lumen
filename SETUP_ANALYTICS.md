# 🚀 Analytics Setup - Quick Guide

## Step 1: Install Dependencies

```bash
pip install pandas matplotlib seaborn numpy
```

Or use requirements file:
```bash
pip install -r requirements_analytics.txt
```

---

## Step 2: Configure LLM

### Option A: Update existing .env
Add this line to your `.env` file:
```env
LLM_API_URL=http://localhost:1234/v1/chat/completions
```

### Option B: Use default
If not set, system uses `http://localhost:1234/v1/chat/completions` by default.

---

## Step 3: Start LM Studio

1. Open LM Studio
2. Load model: `qwen2.5-coder-3b-instruct-mlx`
3. Click "Start Server"
4. Ensure server is running on port 1234

**Verify LLM is running:**
```bash
curl http://localhost:1234/v1/models
```

---

## Step 4: Start Flask

```bash
python app.py
```

**Expected output:**
```
================================================================================
🚀 INITIALIZING DATABASE
================================================================================
>>>> USING DB: sqlite:///C:\...\lumen_transactions.db
>>>> ABSOLUTE PATH: C:\...\lumen_transactions.db
================================================================================
✅ Created fresh database: lumen_transactions.db
📊 Table: transactions (with ALL 20 columns)
📊 Table: receipts
✅ Database file verified: 16.00 KB
================================================================================

 * Running on http://127.0.0.1:5000
```

---

## Step 5: Test Analytics

### Visit Analytics Page:
```
http://localhost:5000/anomalies
```

### Or test API directly:
```bash
curl http://localhost:5000/api/anomalies-data
```

---

## 📊 What You'll See

### First Load (3-5 seconds):
```
================================================================================
>> Analytics started
================================================================================
>> Loading transactions from database...
>> Loaded 150 transactions
>> Generating charts...
   ✅ Pie chart
   ✅ Top 4 chart
   ✅ Daily chart
   ✅ Monthly chart
>> Generated charts OK
>> Calling LLM for pattern analysis...
>> LLM OK
>> Completed in 3.45 seconds
================================================================================
```

### Cached Load (< 100ms):
```
>> Cache HIT for analytics_report
```

---

## 🎨 Features Available

✅ **4 Interactive Charts:**
- Spending by Category (Pie)
- Top 4 Categories (Bar)
- Daily Spending (Line)
- Monthly Spending (Bar)

✅ **AI Insights:**
- Spending summary
- Detected patterns
- Risky behaviors
- Suspicious transactions
- Savings tips

✅ **Summary Cards:**
- Total Debit
- Total Credit
- Net Flow

✅ **Tables:**
- Suspicious transactions
- Spending patterns
- Recommendations

---

## 🔧 Troubleshooting

### No Transactions?
```bash
# Sync Gmail data first
http://localhost:5000/sync

# Or add test data via API
curl -X POST http://localhost:5000/save-transaction \
  -H "Content-Type: application/json" \
  -d '{
    "txn_id": "TEST_001",
    "merchant_name": "Test Store",
    "amount": 500.0,
    "type": "debit",
    "description": "Test transaction",
    "date": "2025-11-15",
    "category": "Shopping"
  }'
```

### LLM Not Working?
**System will use fallback mode:**
- Basic analytics still work
- Charts still generate
- AI insights show: "Unable to load AI insights. Showing basic analytics."

**Check:**
```bash
# Verify LM Studio is running
curl http://localhost:1234/v1/models

# Check .env file
cat .env | grep LLM_API_URL
```

### Charts Not Showing?
**Dependencies missing:**
```bash
pip install matplotlib seaborn
```

### Module Import Error?
**Run from project directory:**
```bash
cd c:\Users\jaipr\Desktop\projecttimepass\project
python app.py
```

---

## ✅ Success Indicators

✅ Page loads without errors  
✅ Summary cards show data  
✅ Charts display correctly  
✅ AI insights box populated  
✅ Patterns list shows items  
✅ No errors in browser console  
✅ No errors in Flask console  

---

## 🎯 Next Steps

1. **Sync Gmail data** to populate transactions
2. **Refresh analytics** to see real insights
3. **Review suspicious transactions**
4. **Check savings recommendations**
5. **Monitor patterns** over time

---

## 📚 Full Documentation

See `ANALYTICS_README.md` for complete documentation including:
- API reference
- Function documentation
- Advanced features
- Performance tuning
- Testing guide

---

**Ready to analyze your finances!** 💰📊
