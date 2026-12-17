# MoneyWise — Student Financial Wellness

MoneyWise is a browser-based financial wellness tool designed to help students understand everyday money decisions. It combines a simple income-and-expense tracker with savings goals, spending insights, bite-sized financial lessons, and a small reward system.

## Run locally
1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. No installation, account, backend, or API key is required.

## Features

### Track and understand money
- Add income and expense entries with date, category, amount, and optional note.
- Edit and delete transactions.
- Search and filter transaction history by text, type, category, and date.
- Dashboard totals, category donut chart, recent activity, and dynamic smart alerts.
- Export transaction history as CSV.

### Plan and build habits
- Create a named savings goal with a target amount and date.
- View progress and the approximate daily amount needed to reach the target.
- Weekly spending insights show recorded expenses from the last seven days, category breakdown, and a reflection prompt based on the largest category.

### Learn and stay motivated
- Short financial-literacy lessons cover needs vs. wants, budgeting, inflation, compound interest, goal-based saving, and pausing before non-essential purchases.
- Users can enter an optional display name and receive a time-based greeting.
- A savings goal earns 10 points once, but only after its target date has passed and the recorded net balance on the target date still covered the full target amount.
- Three bold dark themes (Cosmic Violet, Neon Current, Ember After Dark) can be previewed before unlocking for 20 points each. Users can switch back to the original normal/light theme at any time. Unlocked themes remain available in the same browser.

## Points and reward rules
- A goal only qualifies for points after the target date has passed. The app checks the recorded net balance (income minus expenses) as of the target date; it must be at least the goal amount on that date. Reaching the amount early does not award points immediately.
- Each saved goal has a unique identifier and can award 10 points only once.
- A changed goal is treated as a new goal. Users should not create duplicate goals to game rewards; this is a lightweight motivation feature, not a financial incentive with monetary value.
- Themes are cosmetic and do not affect calculations or records.

## Data and privacy
- Transactions, goal details, display name, points, and theme choices are stored in the browser's `localStorage`.
- Data stays in that browser profile on that device. It is not uploaded, synced between devices, or protected by a user account.
- Anyone with access to the same browser profile may be able to view the saved data. Use sample or fictional data for demonstrations and avoid entering sensitive personal information.
- Clearing browser site data may erase saved records. Use the in-app export function to keep a CSV copy of transactions.

## Technology and AI transparency
- HTML5, CSS3, and vanilla JavaScript.
- Browser `localStorage` for persistence.
- CSS conic-gradient for the spending chart.
- ChatGPT (OpenAI) was used for code-generation assistance and iteration. The project creator should review, test, understand, and accurately describe the submitted work and follow the competition's AI-use policy.

## Suggested test checklist
1. Add ₹500 income and ₹150 expenses; check the totals and balance.
2. Refresh the page and confirm transactions remain.
3. Edit and delete a transaction; check totals update.
4. Search and filter transaction history.
5. Set a savings goal and verify progress and daily savings estimate.
6. Reach the goal amount before the target date and verify points remain at 0.
7. Use test data with a past target date and enough recorded balance on that date; verify 10 points are awarded once, not repeatedly after refresh.
8. Preview each theme before unlocking, unlock one, refresh, and verify it remains active.
9. Use “Turn off theme · Return to normal” and verify the original light theme returns.
8. Check the greeting at different times of day (or change the system clock for a test).
9. Add expenses dated within the last seven days and verify weekly insights.
10. Open the app at a narrow mobile width and test the main controls.
11. Export CSV and confirm the file contains the expected transactions.

## Deployment with GitHub Pages
1. Create a public GitHub repository and upload `index.html` and `README.md`.
2. Open repository **Settings → Pages**.
3. Under Build and deployment, choose **Deploy from a branch**.
4. Select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish and open the generated public URL.
6. Test the public URL in a private/incognito window and on a phone.

No passwords, API keys, or secrets are needed or should be committed.
