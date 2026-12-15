# Monthly budget calculator

A single-page web app for working out a monthly budget.

- Earnings: basic salary, housing, transport and work allowances, other income
- Overtime: hours at 1.25x and 1.5x. Hourly rate = basic salary ÷ 182.5 hours (4 on / 4 off, 12-hour shifts), or enter your own rate
- Expenses: add, edit, delete (with undo)
- Shows total income, overtime pay, total expenses and what is left
- Currency converter: QAR to Philippine peso and US dollar, with live rates when online
- Saved months: save, open, update and delete past months
- Entries are saved in the browser (localStorage). No server, no build step.

## Run locally
Open `index.html` in a browser.

## Publish with GitHub Pages
1. Push these files to the repository's `main` branch.
2. In the repository go to Settings → Pages, set Source to "Deploy from a branch", branch `main`, folder `/ (root)`.
3. The app will be at `https://<your-username>.github.io/<repo-name>/`.
