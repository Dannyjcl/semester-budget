# semester-budget
A simple yearly budget designed for college students: 12 months, grouped into spring, summer and fall

# How it works
This is a simple html with local storage to keep their data saved as they revisit the application on different occasions. 

# Planned upgrades 
I will upgrade using Firebase to make put this onto a cloud database. 


## Yearly schedule

The budget runs on a full year (January to December) instead of one fall semester. The month bar shows all 12 months with ‹ › to switch years, and the overview groups them into **Spring** (Jan – May), **Summer** (Jun – Jul) and **Fall** (Aug – Dec).

- **Expected income** (Edit Setup): add each job or steady source with what it pays per month and the first and last month it runs (or no end). Every amount and month can be edited later. The Income card compares what you've logged each month with what's expected, and the Year chart draws expected income as a dashed line.
- **Yearly costs**: tap **/mo** next to a category to make it **/yr** (dues, insurance, subscriptions). A yearly cost counts as 1/12 of its amount in each month's budget, and its card tracks spending for the whole year so far.
- **One-time costs**: tap the category button again to make it **once** and pick the month it's paid. The whole amount lands in that month's budget and nowhere else. That month gets a note saying how much was one-time and what you spent without it, a one-time tag in the overview, and a violet top on its bar in the Year chart. The Year chart's monthly average also shows the figure without one-time costs.
- **Older saves**: data from the semester version (Aug – Dec) moves into August – December of the year it was logged, the old expected monthly income becomes a "Fall expected income" entry for those months, and monthly repeating income keeps ending in December as before. Months are stored as `year*12 + month`.

## Upcoming expenses

The **Upcoming Expenses** card holds known future costs (textbooks, trips, dues) with an amount, due date and category. Each one shows a countdown and turns orange inside a week and red when overdue. Each one has an **Actual** box for what you really spent. **Mark paid** logs the actual amount (or the planned amount if the box is empty) as a real transaction in its due month and category, and the paid row shows spent vs. planned, and **Undo** takes it back out. The month summary shows what's still planned for that month and a projected net. Stored in `sb-planned` and synced through Firebase.

## Cloud sync (Firebase)

Tap **Sign in to sync** (bottom right) and sign in with Google. Your budget is mirrored to Firestore at `users/{uid}/apps/budget` and stays in sync live across every device. It still works offline, and edits upload when you're back online.

- `cloud-sync.js` is the shared sync module, also used by the [TimeBudget planner](https://dannyjcl.github.io/weekly-planner/). Both apps are on `dannyjcl.github.io`, so one sign-in covers both.
- Each app publishes a small `summary`. The budget screen shows this week's free hours and today's tasks from the planner, and the planner shows this month's budget.
- `firestore.rules` holds the security rules: each user can only read and write their own data.

## Desktop dashboard and spending trend

On a laptop or monitor (1024px and wider) the budget screen is a dashboard: the bottom nav becomes a left sidebar, the month switcher sits in the top bar, and the page splits into a main column (month summary, **Spending Trend** chart, category totals, transactions) and a side rail (add transaction, income, upcoming expenses, planner, year overview). Phones keep the original single-column layout.

The **Spending Trend** card is the Analytics section:
- **Month** shows cumulative spending by day for the selected month against a straight budget-pace line and last month's curve, with KPIs (spent, daily average, vs. last month, on-pace-for or biggest day). Hover or touch for a day-by-day tooltip.
- **Year** shows spending per month against the monthly budget, with income as a line and expected income as a dashed line. Click a bar to jump to that month.
- The category picker filters either view to one category.
- Transactions sit on the day they were logged. Totals corrected by hand are added on the last day shown, and the chart notes it.
