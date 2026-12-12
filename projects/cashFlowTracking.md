# Cash Flow 2027

**Monthly bank statements in, a categorised Google Sheet out, and a phone app to run it.**

Drop the month's Maybank savings/MAE, Maybank card and TNG statements in. Every file is
checked against the bank's own totals, every row gets a category from your Rules, and the
result lands in the **Cash Flow Tracking 2027** Google Sheet. Nothing is written unless
**every** file in the batch reconciles to the sen.

It runs in Docker on the home PC. You use it from the command line (`cashflow import`, v1) or
from the iPhone (`cashflow serve`, v2), at home or over Tailscale. This implements v1 and v2 of
[Cash Flow Automation Plan 2027](Cash%20Flow%20Automation%20Plan%202027.md).

## A month on the phone

<table>
<tr>
<td width="260"><img src="docs/screenshots/upload-check.png" width="250" alt="Upload: the totals check for a savings statement, all OK, with the rows to be written"></td>
<td>

### 1. Upload and check

Pick the month's PDFs, several at once if you like. Before anything is written, each file is
checked against the statement itself:

- opening balance + rows = closing balance
- money out = TOTAL DEBIT, money in = TOTAL CREDIT
- every printed running balance

One failed check and nothing is written. Rows already in the sheet are skipped, so uploading
the same file twice is harmless.

</td>
</tr>
<tr>
<td><img src="docs/screenshots/review.png" width="250" alt="Review: rows without a category, with a Saved rule message and an Undo link"></td>
<td>

### 2. Review what's new

Rows that no rule knows wait here. Pick a category and **Save**, or **Save + rule**: that adds
a row to the Rules tab, files the other waiting rows with the same keyword, and files them
automatically on every later import. The keyword must name the payee: bank wording that every
transfer has, such as `IBK FUND TFR FR A/C`, is refused.

On a transfer, the keyword can also be the note typed with it, such as `RentNov26`. Tap
**Name** or **Note** under the box to use either. The note is filled in for you when the
same note comes back every month (a standing instruction), or when the name is already
filed under two categories (often your own name).

Picked the wrong one? Every save shows **Undo** for 30 minutes.

</td>
</tr>
<tr>
<td><img src="docs/screenshots/reviewed.png" width="250" alt="Reviewed tab: a filed row opened to change its category, with the option to change its rule too"></td>
<td>

### 3. Fix a mistake later

The **Reviewed** tab lists filed rows, newest first, with a search box. Tap one to change its
category or merchant.

If a rule filed it, tick **Also change rule** and the rule is fixed too: the row and every
other row that rule filed move to the new category together. Undo works here as well.

</td>
</tr>
<tr>
<td><img src="docs/screenshots/month.png" width="250" alt="This month: income, spent, saved and net, then spending by group against budget"></td>
<td>

### 4. See the month

Income, spending, savings and net, then spending by group against the budgets on the
Categories tab. Further down: income by source, fixed commitments (paid or not seen yet) and
your DSR.

**Year** adds the months up: the year's totals, income against spending month by month (tap a
month for its figures), spending by group with a monthly average against budget, and which
accounts have rows in which months, so a missing statement shows as a gap.

</td>
</tr>
<tr>
<td><img src="docs/screenshots/cashback.png" width="250" alt="Cashback: year to date per card and a month-by-month table"></td>
<td>

### 5. Track cashback

Cashback per card, per month and year to date, from rows in the Cashback & Rebates category.
Card cashback is also checked against the statement's printed total when there is one.

</td>
</tr>
</table>

<sub>Screenshots are of the running app with invented rows and figures.</sub>

## How a file becomes rows

| Step | Module | What happens |
| --- | --- | --- |
| 1 Unlock | `pdftext.py` | pikepdf tries each saved password; pdfplumber extracts text and tables |
| 2 Parse | `parsers/` | `maybank_savings`, `maybank_card` (Petronas and MyImpact), `tng`, plus `csv` for anything else. The best-scoring layout wins. |
| 3 Check totals | `validate.py` | opening + rows = closing; money out = TOTAL DEBIT; money in = TOTAL CREDIT; every printed running balance |
| 4 Normalise | `normalise.py` | account name from the Accounts tab, tidy description, merchant guess |
| 5 Cashback | `cashback.py` | tagged cashback lines are checked against a printed cashback total (warning only); other card credits are flagged as possible refunds |
| 6 Categorise | `rules.py` | first matching row on the Rules tab; unmatched rows go in blank with Reviewed = N |
| 7 Skip duplicates | `dedupe.py` | TxnID = hash of date, account, amount, description and occurrence number |
| 8 Write | `sheets.py` | one `append_rows` call through the service account |
| 9 Review | web app | pick a category; **Save + rule** adds a Rules row and files other rows like it; Undo; change filed rows on the Reviewed tab |

## Setup on the home PC (Docker)

**[DEPLOYMENT.md](DEPLOYMENT.md)** is the full step-by-step guide: requirements, Docker, the
Google service account, connecting the 2027 workbook, the iPhone and Tailscale, upkeep,
limitations and troubleshooting. In short:

1. Install Docker Desktop and set it to start when you sign in.
2. Upload `CashFlowTracking2027.xlsx` to Drive and **Save as Google Sheets**.
3. Create a service account with the Sheets API and share only that sheet with it.
4. Fill in `.env` (folders) and `C:\Users\<you>\.cashflow\cashflow.env` (sheet link, web password,
   PDF passwords).
5. Run `docker compose build`, then `.\cashflow.ps1 check`. Add **Statement Type** and **Match**
   to the Accounts tab until `check` passes.
6. Dry-run December 2026's statements, then run `docker compose up -d`.

## Each month

Upload the PDFs on the phone (above), or save them in `STATEMENTS_DIR\2027-01\` and run:

```powershell
.\cashflow.ps1 import /statements/2027-01 --dry-run   # checks and preview; writes nothing
.\cashflow.ps1 import /statements/2027-01             # asks, then appends
```

Paths are as the container sees them: `/statements` is `STATEMENTS_DIR`.

When a file doesn't reconcile, nothing is written. The report shows the difference, and
`inspect` shows how each line was read:

```powershell
.\cashflow.ps1 inspect /statements/2027-01/card.pdf
```

Useful options: `--account "Maybank MAE"` to force the account, `--parser tng` to force a layout,
and `--allow-unchecked` for a CSV with no balances (a failed check still blocks).

### Changing a rule later

**On the phone:** Review → **Reviewed**, find a row the rule filed, pick the right category,
tick **Also change rule** and tap **Save change**. The Rules row and every row it filed change
together.

**On the PC:** edit the row on the Rules tab. New imports use it straight away, but rows already
in the sheet keep their category until you re-file them:

```powershell
.\cashflow.ps1 recategorise --dry-run   # rows waiting for review that the Rules would now file
.\cashflow.ps1 recategorise             # shows the same list, asks, then updates them
.\cashflow.ps1 recategorise --all       # reviewed rows too: replaces a hand-picked category when a rule matches
```

It changes only Category, Merchant and Reviewed. A row that no rule matches is left alone.

### Undo

Every save on Review shows an **Undo** link. It puts the rows back as they were. After
**Save + rule** it also blanks the Rules row it added, unless you have edited that row since.
After **Also change rule** it puts the rule's old category back.

Undo lasts 30 minutes and is kept in the app's memory, so it ends if the app restarts. After
that, fix the row on the Reviewed tab instead.

## The web app

```powershell
docker compose up -d --build
```

- At home: `http://<pc-name>:8000`. Away: install Tailscale on the PC and the iPhone, then use
  `http://<pc-name>:8000` over the tailnet. Never port-forward it on the router.
- In Safari: Share → **Add to Home Screen**, and it opens full screen like an app.
- The PC must be on and awake. Set Windows not to sleep while plugged in. Windows may ask once
  to let Docker through the firewall for private networks.
- Pages: **Upload** (the totals check before anything is written), **Review** (rows without a
  category, and the Reviewed tab to change filed ones), **This month** (income, spending by
  group against budget, fixed commitments and DSR), **Year** (the months added up, a month-by-month
  chart, spending by group, and which accounts have rows in which months), **Cashback** (per
  card, per month, year to date).

The app reads the sheet at most once a minute; use the Refresh link after editing the sheet by hand.

## The sheet

Columns are found by header name, so their order doesn't matter, and other tabs (Dashboard,
Monthly, Wishlist, Guide) and columns (Sign, the month columns) are left alone. The 2027
workbook's own names are accepted too (second column below).

| Tab | Columns | Workbook names | Notes |
| --- | --- | --- | --- |
| Transactions | TxnID, Date, Account, Description (raw), Merchant, Category, Amount (RM), Source File, Reviewed, Notes | same | Money in +, money out −. Card payments and top-ups use a category of Kind *Transfer*, so spending counts once. |
| Rules | Keyword, Category, Merchant, Account, Direction, Notes | Keyword (contains), Merchant Name, Only for Account | First match wins, top to bottom. Account = account names or types, comma-separated. Direction = In/Out (optional column). `re:` starts a regex. Keep cashback rows above PAYMENT. Blank rows are skipped. |
| Accounts | Account, Type, Institution, **Statement Type**, **Match**, Active, Notes | add Statement Type and Match | Statement Type picks the parser. Match = last 4 digits or a word in the product name. |
| Categories | Category, Group, Type, Monthly Budget (RM), Notes | Kind, Monthly Budget | Type: Income, Expense, Saving or Transfer. Budgets feed This month. |
| Commitments | Item, Kind, Category, Amount (RM), Account, Due Day, Start, End, Match, Notes | Monthly (RM), Pay From, Debt? | Kind *Loan* or Debt? = Y counts towards DSR. Start and End also limit when its Category is budgeted on This month and Year. The list ends at the first empty Item. |

- Rows are written into the empty rows below the last one in use. No rows are inserted or
  deleted, so formula ranges such as `Transactions!$G$2:$G$10000` on other tabs keep covering
  them.
- On rows already written, only Category, Merchant and Reviewed are ever changed (by Review and
  `recategorise`). On the Rules tab, Review adds rows, changes a rule's Category, and Undo blanks
  a rule it just added.
- A statement whose layout is known but which no Accounts row fits (a new card) gets a new
  Accounts row, shown in the preview and added when its rows are written.
- Renaming an account changes its TxnIDs, so re-importing old files after a rename would add
  them again.

## Tests

```powershell
docker build --target test -t cashflow-test .
docker run --rm cashflow-test
```

The tests use synthetic statements in `tests/fixtures` that follow the Maybank and TNG layouts,
and also build a password-protected PDF and run it through the whole path. Before the first
real import, add your own **December 2026** statements as redacted fixtures (see
[tests/fixtures/real/README.md](tests/fixtures/real/README.md)), so a layout change by the bank
breaks a test, not your numbers.

## Without Docker

Install Python 3.12, then:

```powershell
python -m venv .venv
.venv\Scripts\pip install -e ".[dev]"
.venv\Scripts\cashflow check
.venv\Scripts\pytest
```

Settings come from `%USERPROFILE%\.cashflow\cashflow.env`. On Windows,
`cashflow set-password maybank-card` keeps a PDF password in Credential Manager instead of the
file. To try things before the Google setup, add `--store local:C:\temp\sheet` (or set
`CASHFLOW_STORE`) to work on CSV files.

## Still to check against real statements

The parsers were built from public parsers (maybankpdf2json, maybankforme, Monopoly) and their
sample text. Real June–November 2026 statements for savings, MAE and a combined Petronas +
MyImpact card statement all reconcile to the sen, and each month's opening balance equals the
month before's closing. Those runs led to four changes:

- **Page breaks:** when the last row on a savings page runs over, its payee and note are printed
  on the next page, below the column headings. The parser used to drop them, leaving rows such
  as a bare `IBK FUND TFR FR A/C`. It now carries them over, but never past the closing balance
  and totals.

- **MAE** prints its account number without a dash (`001234567890`) and amounts under RM1
  without a leading zero (`.00`). The savings parser now reads both.
- **Cards:** a combined statement prints the same generic product name for both cards, so
  Accounts → Match must hold each card's last 4 digits, not a word.
- **Card payments** appear as `PYMT@MAYBANK2U.COM` on the card and
  `PYMT FROM A/C VISA ISLAMIC` / `PYMT FROM A/C MASTERCARD ISLAMIC` on savings. The workbook's
  `PAYMENT` and `CREDIT CARD` rules match neither, so the sheet now has Rules rows for this
  wording (`PYMT@MAYBANK2U` for Credit Card, Direction In; `re:^PYMT FROM A/C (VISA|MASTERCARD)\b`
  for savings and MAE, Direction Out).

Still to check:

- **TNG:** the export's column names and whether amounts carry a sign. Wallet balances are used
  to work out direction where they don't.

## Not built yet

- The LLM fallback for unknown layouts and category suggestions. The plan's default is off.
- v3: pulling e-statements from email, and budget alerts.
