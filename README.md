# semester-budget
A simple semester budget designed for college students

# How it works
This is a simple html with local storage to keep their data saved as they revisit the application on different occasions. 

# Planned upgrades 
I will upgrade using Firebase to make put this onto a cloud database. 


## Upcoming expenses

The **Upcoming Expenses** card holds known future costs (textbooks, trips, dues) with an amount, due date and category. Each one shows a countdown and turns orange inside a week and red when overdue. **Mark paid** logs it as a real transaction in its due month and category, and **Undo** takes it back out. The month summary shows what's still planned for that month and a projected net. Stored in `sb-planned` and synced through Firebase.

## Cloud sync (Firebase)

Tap **Sign in to sync** (bottom right) and sign in with Google. Your budget is mirrored to Firestore at `users/{uid}/apps/budget` and stays in sync live across every device. It still works offline, and edits upload when you're back online.

- `cloud-sync.js` is the shared sync module, also used by the [TimeBudget planner](https://dannyjcl.github.io/weekly-planner/). Both apps are on `dannyjcl.github.io`, so one sign-in covers both.
- Each app publishes a small `summary`. The budget screen shows this week's free hours and today's tasks from the planner, and the planner shows this month's budget.
- `firestore.rules` holds the security rules: each user can only read and write their own data.

## Desktop dashboard and spending trend

On a laptop or monitor (1024px and wider) the budget screen is a dashboard: the bottom nav becomes a left sidebar, the month switcher sits in the top bar, and the page splits into a main column (month summary, **Spending Trend** chart, category totals, transactions) and a side rail (add transaction, income, upcoming expenses, planner, semester overview). Phones keep the original single-column layout.

The **Spending Trend** card is the Analytics section:
- **Month** shows cumulative spending by day for the selected month against a straight budget-pace line and last month's curve, with KPIs (spent, daily average, vs. last month, on-pace-for or biggest day). Hover or touch for a day-by-day tooltip.
- **Semester** shows spending per month against the monthly budget, with income as a line. Click a bar to jump to that month.
- The category picker filters either view to one category.
- Transactions sit on the day they were logged. Totals corrected by hand are added on the last day shown, and the chart notes it.
