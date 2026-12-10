# Monthly budget calculator

A single-page web app for working out a monthly budget.

- Earnings: basic salary, housing, transport and work allowances, other income
- Overtime: hours at 1.25x and 1.5x. Hourly rate = basic salary ÷ 30 days ÷ 8 hours by default (editable), or enter your own rate, or base it on basic plus allowances
- Expenses: add, edit, delete (with undo)
- Shows total income, overtime pay, total expenses and what is left, with a bar of where the money goes
- Entries are saved in the browser (localStorage). No server, no build step.

## Run locally
Open `index.html` in a browser.

## Publish with GitHub Pages
1. Push these files to the repository's `main` branch.
2. In the repository go to Settings → Pages, set Source to "Deploy from a branch", branch `main`, folder `/ (root)`.
3. The app will be at `https://<your-username>.github.io/<repo-name>/`.
