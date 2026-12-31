# TVS Lanka – 2W Service Inflow Dashboard

A single web page (`index.html`) that reads its figures live from the Google Sheet
"Aftersales 2W Inflow Dashboard". No figures are stored in this repository.

## Updating the figures
Edit the Google Sheet as usual. An open dashboard checks the sheet every 60 seconds and
redraws itself when something has changed. **Refresh** checks straight away.

Nothing in GitHub needs to change when the figures change.

### Adding a new month
Add the month's rows to these tabs, using the same short month name (e.g. `Dec`):
`Monthly_2W`, `RM_Monthly`, `SE_Monthly`, `Dealer_Monthly`.
`LY_Monthly` and `LY_District` already hold last year to March.
The month appears on the dashboard once `Monthly_2W` has an actual inflow for it.

If a month's spare parts sales come as one total rather than dealer by dealer, put it in the
optional `Parts Revenue Total (Rs)` column of `Monthly_2W`. The dashboard uses it, against that
month's whole inflow, only when the month has no dealer-wise parts revenue.
Its spare parts target can go in the same way, in an optional `Parts Revenue Target (Rs)` column
of `Monthly_2W`; it is used only when the month has no dealer-wise parts target.

## Keep these as they are
- Sharing: **Anyone with the link – Viewer**. The dashboard stops updating if this is removed.
- The names of the six tabs above and their column headings in row 1. If one changes, the
  dashboard shows a message naming what is missing.
- Numbers as numbers. Text such as `n/a` in a number column is read as blank.

The dashboard calculates totals, achievement, growth and EPRO itself, so it does not read the
`Dashboard`, `Dealer_View` or `Summary` tabs.

## Hosting on GitHub Pages
1. Put `index.html` and `README.md` in the root of a repository.
2. Settings → Pages → Source: *Deploy from a branch* → `main`, `/ (root)` → Save.
3. The link appears at the top of that page after a minute or two.

## Settings
At the top of the script in `index.html`: the sheet ID, the first year of the financial year,
and how often to check for changes. For FY 2027/28, change `sheetId` and `fyStart`.

## Executives and districts
The executive table's Area lists the districts of that executive's dealers (from `Dealer_Monthly`).
`Dealer_Monthly` uses short executive names (e.g. `Manoj`, `R Karan`); `seNames` at the top of the
script maps them to the names in `SE_Monthly`. Add a line there when a new short name appears.
C14 and Darga (Category `Company Own`) have their own lines in the district table. Last year by
district includes them, so Colombo and Kalutara growth (marked *) counts them too.

## Who can see it
A public GitHub Pages site and a link-shared sheet can be opened by anyone who has the link.
The page asks search engines not to list it, but it has no password.
