# 📊 Analytics & Anomaly Detection System

Complete analytics and anomaly detection system for LUMEN project with AI-powered insights.

---

## ✨ Features

### 1. **Transaction Analytics**
- ✅ Load data from SQLite database
- ✅ Category-wise spending analysis
- ✅ Daily and monthly spending trends
- ✅ Top spending categories
- ✅ Money flow tracking (credit/debit)

### 2. **Visualizations**
- 📊 Pie chart: Spending by category
- 📊 Bar chart: Top 4 spending categories
- 📊 Line chart: Daily spending trends
- 📊 Bar chart: Monthly spending comparison
- All charts generated as base64 PNG for HTML embedding

### 3. **AI-Powered Insights**
- 🤖 LLM integration (qwen2.5-coder-3b-instruct-mlx)
- 🤖 Pattern detection
- 🤖 Risky behavior identification
- 🤖 Suspicious transaction detection
- 🤖 Personalized savings recommendations

### 4. **Anomaly Detection**
- ⚠️ High-value transaction alerts
- ⚠️ System-flagged suspicious transactions
- ⚠️ Pattern-based anomaly detection
- ⚠️ Recurring transaction tracking

### 5. **Performance Optimization**
- ⚡ 5-minute caching for analytics results
- ⚡ Automatic cache invalidation
- ⚡ Fallback mode when LLM fails
- ⚡ Comprehensive error handling

---

## 🚀 Quick Start

### 1. Install Dependencies
```bash
pip install -r requirements_analytics.txt
```

**Required packages:**
- pandas>=2.0.0
- matplotlib>=3.7.0
- seaborn>=0.12.0
- numpy>=1.24.0

### 2. Configure LLM

Add to your `.env` file:
```env
LLM_API_URL=http://localhost:1234/v1/chat/completions
```

**Start LM Studio:**
- Load model: `qwen2.5-coder-3b-instruct-mlx`
- Start server on port 1234
- Ensure API endpoint is accessible

### 3. Access Analytics Page

```
http://localhost:5000/anomalies
```

---

## 📁 File Structure

```
project/
├── modules/
│   ├── analytics/
│   │   ├── __init__.py          # Module exports
│   │   ├── analyzer.py          # Main analytics engine (600+ lines)
│   │   └── cache.py             # Caching system (5-min TTL)
│   │
│   └── database/
│       ├── db.py                # SQLAlchemy instance
│       ├── models.py            # Transaction model
│       └── repository.py        # Database operations
│
├── templates/
│   └── anomalies.html           # Analytics dashboard UI
│
├── app.py                       # Flask routes (includes /api/anomalies-data)
├── .env                         # Configuration
└── requirements_analytics.txt   # Analytics dependencies
```

---

## 🔧 API Endpoints

### GET `/anomalies`
**Description:** Anomalies and analytics dashboard page

**Authentication:** Requires active session

**Returns:** HTML page with interactive analytics

---

### GET `/api/anomalies-data`
**Description:** Analytics data API endpoint

**Response:**
```json
{
  "success": true,
  "cached": false,
  "pie_chart": "data:image/png;base64,...",
  "top4_chart": "data:image/png;base64,...",
  "daily_chart": "data:image/png;base64,...",
  "monthly_chart": "data:image/png;base64,...",
  "debit_total": 12500.50,
  "credit_total": 25000.00,
  "net_flow": 12499.50,
  "ai_summary": "Your spending is well-balanced...",
  "patterns": [
    "Found 5 recurring transactions",
    "Most frequent: Amazon (12 transactions)",
    "Peak spending day: Friday"
  ],
  "suspicious": [
    {
      "txn_id": "TXN_001",
      "merchant": "Unknown Merchant",
      "amount": 5000,
      "date": "2025-11-15",
      "reason": "High-value transaction"
    }
  ],
  "recommendations": [
    "Consider setting a budget for Food category",
    "You could save ₹500/month by reducing dining expenses",
    "Review recurring subscriptions for unused services"
  ]
}
```

**Caching:** Results cached for 5 minutes

**Performance:** 
- First call: 3-5 seconds (includes LLM call)
- Cached calls: < 100ms

---

## 📊 Analytics Functions

### `load_transactions_from_db(app)`
Loads all transactions from SQLite database into pandas DataFrame.

**Returns:** `pd.DataFrame` with transaction data

---

### `compute_category_pie(df)`
Generates pie chart of spending by category.

**Returns:** Base64 encoded PNG image

**Example:**
```python
from modules.analytics.analyzer import compute_category_pie, load_transactions_from_db

df = load_transactions_from_db(app)
pie_chart = compute_category_pie(df)
# pie_chart = "data:image/png;base64,iVBORw0KGgo..."
```

---

### `compute_top4_categories(df)`
Generates bar chart of top 4 spending categories.

**Returns:** Base64 encoded PNG image

---

### `compute_daily_spending(df)`
Generates line chart of daily spending trends.

**Returns:** Base64 encoded PNG image

---

### `compute_monthly_spending(df)`
Generates bar chart of monthly spending.

**Returns:** Base64 encoded PNG image

---

### `compute_money_flow(df)`
Calculates total debit, credit, and net flow.

**Returns:**
```python
{
  'debit_total': 12500.50,
  'credit_total': 25000.00,
  'net_flow': 12499.50
}
```

---

### `detect_suspicious_patterns(df)`
Detects suspicious transactions and spending patterns.

**Returns:**
```python
{
  'suspicious': [
    {'txn_id': '...', 'merchant': '...', 'amount': ..., 'date': '...', 'reason': '...'}
  ],
  'patterns': [
    'Found 5 recurring transactions',
    'Peak spending day: Friday'
  ]
}
```

**Detection Rules:**
1. High-value transactions (top 5%)
2. System-flagged suspicious transactions
3. Unusual spending patterns
4. Recurring transaction patterns

---

### `call_llm_for_patterns(df)`
Calls LLM to analyze patterns and generate AI insights.

**LLM Prompt Includes:**
- Total debit/credit/net flow
- Top spending categories
- Monthly spending trends
- High-value transactions

**Returns:**
```python
{
  'summary': 'Your spending is well-balanced...',
  'patterns': ['pattern 1', 'pattern 2'],
  'risky_behaviors': ['risk 1', 'risk 2'],
  'suspicious': ['suspicious 1', 'suspicious 2'],
  'savings_tips': ['tip 1', 'tip 2', 'tip 3']
}
```

**Fallback:** If LLM fails, returns basic analytics summary

---

### `generate_analytics_report(app)`
**Main function** - Generates complete analytics report.

**Returns:** Complete analytics data dict (see API response above)

**Usage:**
```python
from modules.analytics.analyzer import generate_analytics_report

report = generate_analytics_report(app)
print(report['debit_total'])
print(report['ai_summary'])
```

---

## 🎨 Frontend Features

### Summary Cards
- Total Debit (red gradient)
- Total Credit (blue gradient)
- Net Flow (green gradient)

### AI Insights Box
- Purple gradient design
- Shows LLM-generated summary
- Cache indicator (📦 Cached / ✨ Fresh)

### 4 Analytics Charts
- Responsive grid layout
- Base64 embedded images
- Placeholder for missing data

### Patterns List
- Detected spending patterns
- Recurring transactions
- Peak spending days
- Most frequent merchants

### Suspicious Transactions Table
- Transaction ID
- Merchant name
- Amount
- Date
- Reason for flagging

### Savings Recommendations
- AI-generated tips
- Actionable suggestions
- Category-specific advice

### Refresh Button
- Manual refresh trigger
- Clears cache
- Regenerates analytics

---

## 🔒 Error Handling

### LLM Failures
```python
try:
    insights = call_llm_for_patterns(df)
except Exception as e:
    print(f">> LLM FAILED: {e}")
    insights = fallback_insights(df)
```

**Fallback provides:**
- Basic spending summary
- Top category
- Average transaction
- Generic savings tips

### Database Errors
```python
try:
    df = load_transactions_from_db(app)
except Exception as e:
    return empty_analytics_response()
```

### Chart Generation Errors
If chart generation fails, displays placeholder:
```html
<div class="chart-placeholder">No data available</div>
```

---

## 📝 Logging

All operations include console logging:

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

**Cache logs:**
```
>> Cache MISS for analytics_report
>> Cache SET for analytics_report
>> Cache HIT for analytics_report
>> Cache EXPIRED for analytics_report
```

---

## ⚡ Performance

### Caching Strategy
- **TTL:** 5 minutes (300 seconds)
- **Storage:** In-memory dictionary
- **Key:** 'analytics_report'

### Cache Benefits
- First load: ~3-5 seconds
- Cached load: ~50ms
- Reduces LLM API calls
- Instant page refresh

### Cache Invalidation
```python
from modules.analytics.cache import analytics_cache

# Clear cache manually
analytics_cache.clear()

# Or let it expire automatically after 5 minutes
```

---

## 🧪 Testing

### Test Analytics Functions
```python
from app import app
from modules.analytics.analyzer import *

with app.app_context():
    # Load data
    df = load_transactions_from_db(app)
    print(f"Loaded {len(df)} transactions")
    
    # Test charts
    pie_chart = compute_category_pie(df)
    print(f"Pie chart: {len(pie_chart)} chars")
    
    # Test insights
    insights = call_llm_for_patterns(df)
    print(insights['summary'])
    
    # Full report
    report = generate_analytics_report(app)
    print(f"Debit: ₹{report['debit_total']}")
```

### Test API Endpoint
```bash
# Without cache
curl http://localhost:5000/api/anomalies-data

# Check cache status in response
{
  "success": true,
  "cached": false,  # First call
  ...
}

# Second call (within 5 minutes)
{
  "success": true,
  "cached": true,  # Cached
  ...
}
```

### Test Frontend
1. Navigate to `http://localhost:5000/anomalies`
2. Check browser console for any errors
3. Verify all charts load
4. Check AI insights box
5. Verify suspicious transactions table
6. Test refresh button

---

## 🔧 Troubleshooting

### Issue: "No transactions to analyze"
**Cause:** Database is empty

**Fix:**
1. Sync Gmail data: Visit `/sync`
2. Check database: `sqlite3 lumen_transactions.db "SELECT COUNT(*) FROM transactions"`
3. Add test data manually

---

### Issue: "LLM FAILED: Connection refused"
**Cause:** LM Studio not running

**Fix:**
1. Start LM Studio
2. Load model: `qwen2.5-coder-3b-instruct-mlx`
3. Start server
4. Verify: `curl http://localhost:1234/v1/models`

---

### Issue: Charts not displaying
**Cause:** matplotlib backend issue

**Fix:**
```python
import matplotlib
matplotlib.use('Agg')  # Already set in analyzer.py
```

---

### Issue: "ModuleNotFoundError: No module named 'pandas'"
**Cause:** Analytics dependencies not installed

**Fix:**
```bash
pip install -r requirements_analytics.txt
```

---

### Issue: Slow performance
**Cause:** Not using cache

**Check logs:**
```
>> Cache HIT for analytics_report  # Good!
>> Cache MISS for analytics_report  # Slow
```

**Solution:** Cache is working. First load always slow (LLM call).

---

## 🎯 Future Enhancements

### Planned Features
- [ ] Export analytics to PDF
- [ ] Email alerts for suspicious transactions
- [ ] Budget tracking
- [ ] Goal setting
- [ ] Category comparison over time
- [ ] Merchant analysis
- [ ] Weekly/monthly reports
- [ ] Custom date ranges
- [ ] Multiple LLM model support

---

## 📚 Dependencies

### Python Packages
```txt
pandas>=2.0.0        # Data manipulation
matplotlib>=3.7.0    # Chart generation
seaborn>=0.12.0      # Chart styling
numpy>=1.24.0        # Numerical operations
flask>=2.3.0         # Web framework
requests>=2.31.0     # HTTP requests for LLM
python-dotenv>=1.0.0 # Environment variables
```

### External Services
- **LM Studio:** Local LLM server
- **SQLite:** Transaction database

---

## ✅ System Ready!

Analytics system is fully integrated and ready to use.

**Start Flask:**
```bash
python app.py
```

**Visit:**
```
http://localhost:5000/anomalies
```

**Enjoy AI-powered financial insights!** 🚀
