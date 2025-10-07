# 💰 Budget Buddy Pro - Personal Finance Manager

[![Python Version](https://img.shields.io/badge/python-3.7%2B-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-active-success.svg)]()

> **Your trusted companion for intelligent budgeting and subscription tracking**

Budget Buddy Pro is a comprehensive Python application designed to help you manage your personal finances, track spending against budgets, and never miss a subscription payment again. With automatic calculations, real-time alerts, and detailed financial reports, staying on top of your money has never been easier.

---

## ✨ Features

### 📊 **Smart Budget Tracking**
- Create custom budgets for any spending category
- Real-time monitoring with percentage tracking
- Automatic over-budget alerts
- Monthly budget reset functionality

### 💳 **Transaction Management**
- Log income and expenses with detailed descriptions
- Automatic categorization and date stamping
- Monthly transaction summaries
- Filter and analyze spending patterns

### 🔄 **Subscription Intelligence**
- Track all recurring payments (monthly, yearly, weekly, quarterly)
- Automatic monthly cost normalization
- Upcoming bill notifications (7-day window)
- Easy subscription cancellation
- Calculate total subscription burden

### 📈 **Financial Insights**
- Comprehensive monthly reports
- Savings rate calculations
- Budget vs. actual comparisons
- Interactive dashboard view

---

## 🚀 Quick Start

### Prerequisites
- Python 3.7 or higher
- No external dependencies required!

### Installation

1. **Clone or download the repository**
```bash
git clone https://github.com/yourusername/budget-buddy-pro.git
cd budget-buddy-pro
```

2. **Run the application**
```bash
python financial_app.py
```

3. **Welcome to Budget Buddy Pro!** The app will:
   - Display a branded welcome message
   - Create sample budgets and transactions
   - Add example subscriptions
   - Generate your financial dashboard
   - Save all data to `financial_data.json`

**First Run Output:**
```
============================================================
Welcome to Budget Buddy Pro!
Your trusted companion for financial success
============================================================

Initializing Budget Buddy Pro...
Data loaded successfully!
Budget created for Food: $500.00
Budget created for Entertainment: $200.00
...
============================================================
BUDGET BUDDY PRO - FINANCIAL DASHBOARD
============================================================
```

---

## 📖 Usage Examples

### Starting Budget Buddy Pro
```python
from financial_app import FinancialApp, BudgetCategory, TransactionType

# Initialize Budget Buddy Pro
app = FinancialApp()
```

### Track Your Income
```python
# Log your paycheck
app.add_transaction(
    amount=3500.0,
    category="Salary",
    description="Monthly paycheck",
    transaction_type=TransactionType.INCOME.value
)
# Output: Transaction added: Monthly paycheck - $3500.00
```

### Record Expenses
```python
# Log a grocery trip
app.add_transaction(
    amount=127.45,
    category=BudgetCategory.FOOD.value,
    description="Whole Foods shopping",
    transaction_type=TransactionType.EXPENSE.value
)
# Output: Transaction added: Whole Foods shopping - $127.45
```

### Set Budget Limits
```python
# Create monthly budget limits
app.create_budget(BudgetCategory.FOOD.value, 600.0)
app.create_budget(BudgetCategory.ENTERTAINMENT.value, 200.0)
app.create_budget(BudgetCategory.TRANSPORTATION.value, 300.0)
# Output: Budget created for Food: $600.00
```

### Manage Subscriptions
```python
# Add a new subscription
app.add_subscription(
    name="Netflix",
    cost=15.99,
    frequency="monthly",
    next_billing_date="2025-11-05",
    category=BudgetCategory.ENTERTAINMENT.value
)
# Output: Subscription added: Netflix - $15.99/monthly

# Check what's due soon
upcoming = app.get_upcoming_bills(days=7)
for sub in upcoming:
    print(f"⏰ {sub.name}: ${sub.cost} due on {sub.next_billing_date}")
```

### View Your Dashboard
```python
# See everything at a glance
app.print_dashboard()
```

**Sample Dashboard Output:**
```
============================================================
BUDGET BUDDY PRO - FINANCIAL DASHBOARD
============================================================

Month: 2025-10
Total Income: $3000.00
Total Expenses: $245.50
Net Savings: $2754.50
Savings Rate: 91.8%

BUDGET STATUS:
------------------------------------------------------------
Food             $  120.50 / $  500.00 ( 24.1%) ✓ OK
Entertainment    $   45.00 / $  200.00 ( 22.5%) ✓ OK
Transportation   $   80.00 / $  300.00 ( 26.7%) ✓ OK

ACTIVE SUBSCRIPTIONS:
------------------------------------------------------------
Netflix              $   15.99/monthly    (~$15.99/month)
Spotify              $    9.99/monthly    (~$9.99/month)
Amazon Prime         $  139.00/yearly     (~$11.58/month)

Total Monthly Subscription Cost: $37.56

UPCOMING BILLS (Next 7 Days):
------------------------------------------------------------
Netflix              $   15.99 due on 2025-10-11
Spotify              $    9.99 due on 2025-10-11
============================================================
```

---

## 📂 Project Structure

```
budget-buddy-pro/
│
├── financial_app.py          # Main Budget Buddy Pro application
├── financial_data.json        # Your data (auto-generated)
├── README.md                  # This file
└── docs/
    └── documentation.md       # Detailed documentation
```

---

## 🎯 Core Functionality

### Available Budget Categories
- 🏠 **Housing** - Rent, mortgage, property insurance
- 🍔 **Food** - Groceries, dining out, meal delivery
- 🚗 **Transportation** - Gas, car payments, public transit
- 💡 **Utilities** - Electric, water, internet, phone
- 🎮 **Entertainment** - Streaming, hobbies, events
- ⚕️ **Healthcare** - Insurance, medications, appointments
- 🛍️ **Shopping** - Clothing, household items
- 💰 **Savings** - Emergency fund, investments
- 📦 **Other** - Miscellaneous expenses

### Subscription Frequencies
- **Monthly** - Bills every month (e.g., Netflix, Spotify)
- **Yearly** - Annual subscriptions (e.g., Amazon Prime)
- **Weekly** - Weekly recurring charges
- **Quarterly** - Every 3 months (e.g., some software licenses)

### Report Metrics
- Total income and expenses
- Net savings amount
- Savings rate percentage
- Budget utilization by category
- Total subscription costs
- Transaction counts
- Over-budget warnings

---

## 💾 Data Persistence

All your financial data is automatically saved to `financial_data.json` in a human-readable format:

```json
{
  "transactions": [
    {
      "id": "T0001",
      "date": "2025-10-06",
      "amount": 3000.0,
      "category": "Salary",
      "description": "Monthly salary",
      "transaction_type": "income"
    }
  ],
  "budgets": {
    "Food": {
      "category": "Food",
      "monthly_limit": 500.0,
      "current_spent": 120.50
    }
  },
  "subscriptions": [
    {
      "id": "S0001",
      "name": "Netflix",
      "cost": 15.99,
      "frequency": "monthly",
      "next_billing_date": "2025-11-05",
      "category": "Entertainment",
      "active": true
    }
  ]
}
```

**Benefits:**
- ✅ Easy to backup (just copy the file!)
- ✅ Portable across devices
- ✅ Human-readable and editable
- ✅ No database setup required
- ✅ Version control friendly

---

## 🔧 Advanced Usage

### Generate Monthly Financial Report
```python
from datetime import datetime

now = datetime.now()
report = app.generate_monthly_report(now.year, now.month)

print(f"💵 Income: ${report['total_income']:.2f}")
print(f"💸 Expenses: ${report['total_expenses']:.2f}")
print(f"💎 Savings: ${report['net_savings']:.2f}")
print(f"📊 Savings Rate: {report['savings_rate']:.1f}%")
print(f"📝 Transactions: {report['transactions_count']}")
```

### Cancel Unused Subscriptions
```python
# View all active subscriptions
active = app.get_active_subscriptions()
for sub in active:
    print(f"{sub.id}: {sub.name} - ${sub.cost}/{sub.frequency}")

# Cancel one you no longer need
app.cancel_subscription("S0001")
# Output: Subscription cancelled: Netflix
```

### Check Total Subscription Costs
```python
# See how much you're spending on subscriptions monthly
total = app.get_total_subscription_cost()
print(f"💳 Total Monthly Subscriptions: ${total:.2f}")
```

### Reset Budgets for New Month
```python
# Run this at the start of each month
app.reset_monthly_budgets()
# Output: All budgets reset for new month!
```

### Get Transactions for Specific Month
```python
# Analyze a specific month
transactions = app.get_transactions_by_month(2025, 9)
print(f"Found {len(transactions)} transactions in September 2025")
```

---

## 🛠️ Customization

### Add Custom Categories
Extend the `BudgetCategory` enum in `financial_app.py`:

```python
class BudgetCategory(Enum):
    # ... existing categories ...
    EDUCATION = "Education"
    PETS = "Pets"
    GIFTS = "Gifts"
    TRAVEL = "Travel"
    FITNESS = "Fitness"
```

### Create Custom Reports
```python
def get_spending_by_category(app, year, month):
    """Analyze spending breakdown by category"""
    transactions = app.get_transactions_by_month(year, month)
    by_category = {}
    
    for t in transactions:
        if t.transaction_type == TransactionType.EXPENSE.value:
            by_category[t.category] = by_category.get(t.category, 0) + t.amount
    
    return by_category

# Usage
spending = get_spending_by_category(app, 2025, 10)
for category, amount in spending.items():
    print(f"{category}: ${amount:.2f}")
```

### Set Custom Data File Location
```python
# Store data in a custom location
app = FinancialApp(data_file="~/Documents/my_finances.json")
```

---

## 📊 Use Cases

### For Individuals
- 📉 Track personal spending habits
- ✂️ Identify areas to cut costs
- 🔔 Monitor subscription creep
- 💰 Build emergency fund
- 🎯 Achieve savings goals

### For Freelancers
- 📊 Manage irregular income
- 📝 Track business expenses
- 💼 Calculate tax reserves
- 📈 Monitor profitability
- 🧾 Prepare for tax season

### For Families
- 🏠 Household budget management
- 📺 Shared subscription tracking
- 🎯 Financial goal planning
- 👨‍👩‍👧‍👦 Expense accountability
- 💡 Teach financial literacy

### For Students
- 🎓 Manage student budgets
- 📚 Track education expenses
- 🍕 Monitor food spending
- 🎉 Plan for entertainment
- 💸 Learn money management

---

## ⚠️ Important Notes

1. **Privacy First**: All data is stored locally on your machine - no cloud, no tracking
2. **No Cloud Sync**: Data stays on your device (remember to backup manually!)
3. **Manual Entry**: Transactions must be logged manually (no bank integration)
4. **Single User**: Designed for individual use (not multi-user by default)
5. **Auto-Save**: All changes are automatically saved to JSON file

---

## 🐛 Troubleshooting

### Data Not Saving?
- Check write permissions in the directory
- Ensure `financial_data.json` is not open in another program
- Verify disk space availability
- Look for error messages in console output

### Budget Not Updating?
- Ensure transaction category matches budget category exactly (case-sensitive)
- Verify transaction type is set to `TransactionType.EXPENSE.value`
- Check that budget was created before adding transactions
- Confirm `current_spent` is being updated in the JSON file

### Subscription Costs Seem Wrong?
- Verify frequency is set correctly (`monthly`, `yearly`, `weekly`, `quarterly`)
- Check that `get_monthly_cost()` is normalizing properly
- Ensure cost is entered as the actual billing amount

### Import Errors?
- Confirm Python 3.7+ is installed: `python --version` or `python3 --version`
- No external packages needed - uses standard library only
- Ensure `financial_app.py` is in your current directory

### "No existing data file found" Message?
- This is normal on first run - Budget Buddy Pro will create the file
- The app starts fresh with no data
- Run the demo to populate with sample data

---

## 🚀 Future Roadmap

Planned enhancements for Budget Buddy Pro:

- [ ] 📊 Export reports to PDF/CSV format
- [ ] 📈 Data visualization with interactive charts
- [ ] 🔄 Recurring transaction automation
- [ ] ⏰ Bill payment reminders via notifications
- [ ] 📱 Mobile app version (iOS/Android)
- [ ] 💱 Multi-currency support
- [ ] 🤖 AI-powered budget recommendations
- [ ] 📸 Receipt scanning and OCR integration
- [ ] 🎯 Savings goal tracking with progress bars
- [ ] 🌐 Web dashboard interface
- [ ] 🔐 Encrypted data storage option
- [ ] 📤 Cloud backup integration
- [ ] 👥 Multi-user/family mode
- [ ] 🔗 Bank API integration (secure)
- [ ] 📊 Year-over-year comparison reports

---

## 🤝 Contributing

Contributions are welcome! Help make Budget Buddy Pro even better:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** your changes (`git commit -m 'Add some AmazingFeature'`)
4. **Push** to the branch (`git push origin feature/AmazingFeature`)
5. **Open** a Pull Request

### Contribution Ideas
- Add new budget categories
- Implement data visualization
- Create export functionality
- Add unit tests
- Improve error handling
- Write additional documentation
- Translate to other languages

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 💬 Support

Need help with Budget Buddy Pro?

- **Documentation**: See `docs/documentation.md` for detailed guides
- **Issues**: Report bugs via [GitHub Issues](https://github.com/yourusername/budget-buddy-pro/issues)
- **Questions**: Check existing issues or create a new one
- **Feature Requests**: We'd love to hear your ideas!

---

## 🙏 Acknowledgments

- Built with Python's powerful standard library
- Inspired by the need for simple, privacy-focused financial tools
- Designed for people who want control over their financial data
- Community-driven development

---

## 📞 Contact

**Project Maintainer**: Kei Fleeks  
**Email**: your.email@example.com  
**GitHub**: [@kfleeks](https://github.com/kfleeks)  
**Project**: [Budget Buddy Pro](https://github.com/kfleeks/budget-buddy-pro)

---

## 🌟 Show Your Support

If Budget Buddy Pro helps you manage your finances better, please consider:
- ⭐ Starring the repository
- 🐛 Reporting bugs you find
- 💡 Suggesting new features
- 🔀 Contributing code improvements
- 📢 Sharing with friends and family

---

<div align="center">

**Made with ❤️ and Python**

*Your trusted buddy for financial success*

**Start managing your finances like a pro!**

[⭐ Star this repo](https://github.com/kfleeks/budget-buddy-pro) | [🐛 Report Bug](https://github.com/kfleeksbudget-buddy-pro/issues) | [💡 Request Feature](https://github.com/kfleeks/budget-buddy-pro/issues)

</div>
