# Onboarding Structure

![image.png](Onboarding%20Structure/image.png)

---

## 1.1 — Onboarding: Account Creation

**Type:** Registration form
**Access:** Landing page → "Start Free Trial" or "Sign Up" CTA
**Connects to:** Step 2 — Goal Selection

### Blocks (top → bottom)

**Block: User Type Selector**

- Radio button group
- Options: Individual / Adviser
- Determines account type and downstream experience

**Block: Registration Form**

- Full Name — text input, required
- Email — email input, required, standard email format
- Phone Number — tel input, required
- Password — password input, required, min. 8 characters
- Two-Factor Authentication — toggle (on/off), optional, enables 2FA on sign-in
- Terms of Service — checkbox, required, label: "By signing up, you agree to our Terms of Service" with hyperlink

**Block: Value Proposition Panel**

- Trust badge: "No credit card required" — information banner
- "Included in Your Trial" feature list:
    - It is risk free
    - What-if scenarios
    - On demand professional help
- Customer reviews — social proof block with testimonials

### Actions & Triggers

- "Start Free Trial" button → Step 2 — Goal Selection
- "Sign In" link → Login Page
- Support link → connects with support team
- Pricing link → pricing plans page

### Notes

- Floating support button present throughout all onboarding steps

---

## 1.2 — Onboarding: Goal Selection

**Type:** Single-choice selection
**Access:** Continuation from Step 1
**Connects to:** Step 3 — Tell Us About Yourself

### Blocks (top → bottom)

**Block: Screen Title**

- Heading: "What would best describe why you're trying WealthTrace?"

**Block: Goal Options**

- Single-choice selection, user must pick one of five options
- Each option has an eye / info icon with tooltip on hover

| # | Option Label |
| --- | --- |
| 1 | I want to optimize taxes and withdrawals in retirement |
| 2 | I am evaluating a major financial decision |
| 3 | I want to know if I am ready to retire or how close I am |
| 4 | I am building a long-term plan and learning about retirement planning |
| 5 | I already have a plan and want to track it over time |

**Block: Tooltip Behavior**

- Tooltip appears on hover over the eye / info icon
- Shows contextual explanation for that goal option
- Closes when cursor moves away

### Actions & Triggers

- Selecting an option + continuing → Step 3

### Notes

- Floating support button persistent

---

## 1.3 — Onboarding: Tell Us About Yourself

**Type:** Personal information form
**Access:** Continuation from Step 2
**Connects to:** Step 4 — Recurring Living Expenses

### Blocks (top → bottom)

**Block: Primary User Fields**

- First Name — text input, pre-filled from Step 1, user can edit to validate
- Date of Birth — date input
- Retired? — toggle selector, Yes / No
- Expected Retirement Date — date input
- Annual Salary / Income — currency input
- Expected Longevity Age — number input

**Block: Spouse / Partner Section**

- Trigger: "Add my spouse or partner" button
- When expanded: same fields as Primary User section appear
    - First Name
    - Date of Birth
    - Retired?
    - Expected Retirement Date
    - Annual Salary / Income
    - Expected Longevity Age

### Actions & Triggers

- "Next" button → Step 4
- "Previous" button → Step 2
- "Skip for Now" → Step 4 without saving
- "Add my spouse or partner" → expands spouse section inline

### Notes

- Floating support button persistent

---

## 1.4 — Onboarding: Recurring Living Expenses

**Type:** Expense input form
**Access:** Continuation from Step 3
**Connects to:** Step 5 — Investment Accounts

### Blocks (top → bottom)

**Block: Expense Inputs**

- Monthly Recurring Expenses in Retirement — currency input, required
- Estimated Healthcare Costs (once on Medicare) — currency input, optional
- Health Rating — dropdown selector, user rates current health status
- State of Residence — dropdown selector, US state

**Block: Summary Display**

- "Total Monthly Expenses" — auto-calculated running total, updates as user inputs data, displayed persistently

### Actions & Triggers

- "Next" button → Step 5
- "Previous" button → Step 3
- "Skip for Now" → Step 5 without saving

### Notes

- Floating support button persistent

---

## 1.5 — Onboarding: Investment Accounts

**Type:** Account linking & manual entry
**Access:** Continuation from Step 4
**Connects to:** Step 6 — Social Security & Pension

### Blocks (top → bottom)

**Block: Account Connection Options**

- Option A: Link real brokerage accounts via third-party integration (e.g., Plaid or similar)
- Option B: Add accounts manually

**Block: Summary Info Panel**

- Total Balance — sum of all added account balances, updates dynamically
- Total Annual Contributions — sum of annual contributions across all accounts, updates dynamically

**Block: Add Account Form** *(inline or modal)*

- Account Name — text input, user-defined label
- Current Balance — currency input
- Account Type — dropdown selector: Taxable / Non-taxable
- Annual Contribution — currency input
- Asset Class — dropdown selector:
    - Cash
    - Short-term bonds
    - Medium-term bonds
    - Long-term bonds
    - Value stocks
    - Growth stocks
    - International developed stocks
    - Emerging market stocks
- "Save" button — saves account, adds to list
- "Cancel" button — discards form without saving

**Block: Account Cards**
Each saved account displayed as a card:

- Account Name
- Current Balance
- Account Type (Taxable / Non-taxable)
- Annual Contribution
- Delete action — removes the card

### Actions & Triggers

- "Add account" initiate → opens Add Account Form
- "Save" in form → closes form, adds account card to list
- "Cancel" in form → closes form, no changes
- Delete on card → removes that account
- "Next" button → Step 6
- "Previous" button → Step 4
- "Skip for Now" → Step 6 without saving

### Notes

- Floating support button persistent

---

## 1.6 — Onboarding: Social Security & Pension

**Type:** Benefit configuration
**Access:** Continuation from Step 5
**Connects to:** Step 7 — Other Assets

### Blocks (top → bottom)

**Block: Social Security**

- Expected Monthly Benefit — currency input, user manually enters amount
- Estimate SS Based on Salary — toggle (on/off), when enabled: system auto-estimates benefit using salary from Step 3
- Age to Start Receiving Benefits — dropdown selector, user selects planned start age

**Block: Pension**

- "Enter Pension Benefits" — toggle (on/off)
- When enabled: input field(s) for pension benefit amounts appear
- Pension field details TBD in deeper review

### Actions & Triggers

- "Next" button → Step 7
- "Previous" button → Step 5
- "Skip for Now" → Step 7 without saving
- Pension toggle on → reveals pension input fields inline

### Notes

- Floating support button persistent

---

## 1.7 — Onboarding: Other Assets

**Type:** Asset entry
**Access:** Continuation from Step 6
**Connects to:** Step 8 — Mortgage

### Blocks (top → bottom)

**Block: Summary Info Panel**

- "Total Asset Value" — running total of all assets entered, updates dynamically

**Block: Add Asset Form**

- Asset Name / Description — text input (e.g., "Primary Home", "Car")
- Asset Value — currency input, current estimated market value
- "Save" button — saves asset, adds to list
- "Cancel" button — discards without saving

**Block: Asset Cards**
Each saved asset displayed as a card:

- Asset Name / Description
- Asset Value
- Delete action — removes the card

### Actions & Triggers

- "Add asset" initiate → opens Add Asset Form
- "Save" in form → closes form, adds asset card
- "Cancel" in form → closes form, no changes
- Delete on card → removes that asset
- "Next" button → Step 8
- "Previous" button → Step 6
- "Skip for Now" → Step 8 without saving

### Notes

- Floating support button persistent

---

## 1.8 — Onboarding: Mortgage

**Type:** Liability entry
**Access:** Continuation from Step 7
**Connects to:** Welcome Pop-up

### Blocks (top → bottom)

**Block: Mortgage Toggle**

- "Do you have a mortgage?" — checkbox or toggle
- If No: detail fields remain hidden / collapsed
- If Yes: mortgage detail fields expand

**Block: Mortgage Detail Fields** *(visible when toggle = Yes)*

- Original Mortgage Balance — currency input, original loan amount
- Current Mortgage Balance — currency input, outstanding balance today
- Mortgage Rate — percentage input, annual interest rate
- Loan Start Date — date input, when the mortgage began
- Loan Term — number input, duration in years
- "This loan will be paid off by [date]" — toggle + date selector, when enabled user selects the payoff year

**Block: Summary Info Panel** *(visible when toggle = Yes)*

- Total Outstanding Balance — calculated from current mortgage balance
- Total Monthly Payment — calculated from loan terms

### Actions & Triggers

- Mortgage toggle Yes → reveals detail fields and summary panel inline
- Mortgage toggle No → collapses all detail fields
- "Next" button → Welcome Pop-up
- "Previous" button → Step 7

### Notes

- Floating support button persistent
- Final data entry step before completion

---

## 1.9 — Onboarding: Welcome Pop-up

**Type:** Completion modal / overlay
**Access:** Completion of Step 8
**Connects to:** Product Tour

### Blocks (top → bottom)

**Block: Completion Modal**

- Headline: "Onboarding Complete"
- Primary CTA button: "Start Using WealthTrace"

### Actions & Triggers

- "Start Using WealthTrace" → dismisses modal, launches Product Tour

---

## 2 — Product Tour

![image.png](Onboarding%20Structure/image%201.png)

**Type:** Guided tooltip walkthrough
**Access:** Automatically triggered after Welcome Pop-up is dismissed
**Connects to:** Dashboard

### Blocks (top → bottom)

**Block: Tooltip Overlay**

- Overlays the main app interface
- Each tooltip step highlights a specific UI section
- Tooltip content: short description of the highlighted feature

**Block: Tooltip Controls**

- Step counter — shows current step and total (e.g., "3 of 7")
- "Next" button — advances to next tooltip step
- "Previous" button — returns to previous step
- "End Tour" button — exits the tour at any step

### Actions & Triggers

- "Next" → advances tooltip to next highlighted section
- "Previous" → returns to previous highlighted section
- "End Tour" → exits tour, lands on Dashboard
- Tour completion → lands on Dashboard

### Notes

- Number of steps and exact content TBD in deeper review
- Tour can be exited at any point