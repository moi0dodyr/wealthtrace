![image.png](Dashboard%20Structure/image.png)

## Persistent UI — Sidebar Navigation

![image1.png](Dashboard%20Structure/image1.png)

**Type:** Collapsible sidebar
**Present on:** All pages after login

**Block: Logo + Collapse button**

**Navigation Items**

- Dashboard
- Cash Flow Inputs
- Plan Settings
- Monte Carlo
- Cash Flow Projections
- Investment Insights
- Scenarios
- Reports
- Global Settings

**External Links (within sidebar)**

- Book Consultation
- Support
- Knowledge Base
- Community

---

## Persistent UI — Floating Header

![image2.png](Dashboard%20Structure/image2.png)
**Type:** Fixed header bar
**Present on:** All pages after login

**Block: Welcome Message**

- Personalized greeting to the user

**Block: Tariff Plan Label**

- Displays current plan name
- States:
    - Individual Plan — shown if user is on individual plan
    - Deluxe Plan — shown if user is on deluxe plan
    - "X days left in free trial" — shown if user is on free trial, with days remaining count

**Block: Account** 

- Account Info
- Subscription
- Log Out

**Block: Notification Center**

- Icon / button that opens the Notification Center

---

## Block: Net Worth Summary

**Type:** KPI summary block

- Net Worth Today — current net worth value
- Net Worth Projected at End of Plan — projected final net worth value
- Net Worth Change — delta indicator showing change since last month / quarter / period (period TBD)

---

## Block: Investments Today

**Type:** Allocation chart

- Displays total investment amount today
- Allocation chart showing breakdown of investments by asset type:
    - Cash
    - Short-term bonds
    - Medium-term bonds
    - Long-term bonds
    - Value stocks
    - Growth stocks
    - International developed stocks
    - Emerging market stocks

---

## Block: Accounts

**Type:** Table view

Displays a summary table of the user's investment accounts.

| Column | Notes |
| --- | --- |
| Account Name | User-defined name |
| Account Type | Taxable / 403(b) / Traditional IRA / Tax-free interest / etc. |
| Balance | Current account balance |
| Annual Contribution | Regular annual contribution amount |

### Actions & Triggers

- "All Accounts" link → navigates to full accounts view (Cash Flow Inputs page)

---

## Block: Investment Balances

**Type:** Metrics + interactive chart

### Metric Cards

Four KPI cards displayed side by side, each showing a value and a delta beneath:

| Card | Description | Delta Label |
| --- | --- | --- |
| Investments Today | Current total investment value | Base label (no delta) |
| Projected at End of Plan | Total investments at plan end | Change vs. Investments Today |
| Projected at Client A Retirement | Investment balance at Client A's retirement date | Change vs. Investments Today |
| Projected at Client B Retirement | Investment balance at Client B's retirement date | Change vs. Investments Today |

### Chart Controls

**Metric Switcher**

- Switches the chart dataset between available metrics
- Options include: Investment Balances, Net Worth Balances, others TBD

**Period Selector**

- Selects the time period or milestone shown on the chart
- Options:
    - Specific year range
    - Client A Retirement
    - Client B Retirement
    - Client A Retirement + N years (e.g., +5 years)
    - Other milestones TBD

**Chart Type Switcher**

- Switches the chart view between display modes:
    - Line chart
    - Bar chart
    - Combined bar chart — shows total assets, assets minus liabilities, and net worth as stacked / grouped bars

### Chart

- Default view: line chart, all years from today to end of plan
- Three lines displayed:
    - Total Investment Balances
    - Taxable Investment Balances
    - Qualified / Tax-Deferred Investment Balances

**Chart Tooltip (on hover)**

- Year
- Age of Client A
- Age of Client B
- Amount — Taxable Investments
- Amount — Qualified / Tax-Deferred Investments
- Amount — Total Investments

---

## Block: Quick Navigation Cards

**Type:** Shortcut link cards

A row of cards linking to key sections of the application. Each card has a title and short description.

| Card | Destination |
| --- | --- |
| Retirement Cash Flows | Cash flow projections and distributions |
| Roth Conversions | Roth conversion planning tools |
| Allocation & Holdings | Investment allocation and holdings detail |
| Investment Performance | Portfolio performance analytics |
| User-Defined What-Ifs | Custom scenario planning |
| Tax Insights | Tax analysis and optimization tools |

### Actions & Triggers

- Each card → navigates to its corresponding app section