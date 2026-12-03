# RapidCOUNT v1.03.00 Release Notes

**Release Date:** {{DATE}}

_This release adds grid support, section progress tracking and column control to the Physical Inventory Web App, and fixes count accuracy and stability problems across the handheld, web and upload/download apps._

## New Features & Improvements

### Gridded item dimensions and grid totals

You can now see the dimensions (such as size and color) of gridded items everywhere you review counts in the Physical Inventory Web App, and you can see totals for each variant.

- The Scans, Scans Audit and Variance pages show dimensions in their own column.
- You can search by dimension value. Searching "X-SMALL" finds every scan counted in that size.
- The Scans CSV and Excel exports include the dimension columns.
- A new Grid totals page lists the total counted for each gridded item and variant, with search and CSV or Excel export.

### Expected sections and counting progress

You can now enter how many sections you expect to count and track your progress on the Sections page of the Physical Inventory Web App.

- The page shows sections counted, sections remaining and percent complete, with a progress bar.
- To change the expected number, click it, type the new value and press Enter.

### Choose which columns to show on Scans

You can now show or hide columns on the Scans page with a new Columns menu, and RapidCOUNT remembers your choice for each user.

### Press Enter to log in

You can now press Enter in the password box to log in to the Physical Inventory Web App.

## Bug Fixes

### Download no longer re-adds scans that were already imported

Each time you pressed Download in the Upload/Download Utility App, it pulled in scans that had already been imported, which inflated counted quantities in Counterpoint. We changed Download so it brings in only scans that haven't been imported yet.

### Variance tab shows the correct counted quantity

The counted quantity on the Variance tab was often stuck at zero and could include counts from other companies that use the same item number. We corrected how the tab handles units of measure and limited it to the company being counted, so it shows the actual quantity for the item and location you're viewing.

### Variance tab shows the right quantities for gridded items and multiple locations

For gridded items, the frozen quantity repeated the item total on every grid row, and for companies with several locations, counts from all locations were added together. Each grid row uses its own frozen quantity now, and each location's counts stay separate.

### Entering a quantity above the maximum no longer freezes the handheld app

If you entered a quantity above the maximum allowed, RapidCOUNT could freeze and you had to force close it. You'll see the error once, and the quantity screen stays open so you can correct the number.

- This works the same on the Prompt for Quantity screen and when you edit a saved count from the counts list.

### Refreshing or uploading no longer fails for an existing company

In the Upload/Download Utility App, refreshing or uploading failed for a company that already existed in RapidCOUNT. Both work again, and the app keeps the Company ID and the maximum scan quantity you set.

### Searching the Variance tab no longer causes an error

Any search on the Variance tab could crash the page if an item on screen had no category. Search works for all items.

### Scans search totals are correct

A search on the Scans page showed only the first page of results. You'll see the correct total and can page through every match.

### Settings no longer crashes before the first data sync

On a handheld that hadn't synced its data yet, opening Settings could crash the app. Settings opens normally and uses the default maximum scan quantity until the first sync finishes.

### Count screen labels are readable in dark mode

On handhelds set to dark mode, the Count screen headings (such as Item #, Description and Unit) were black on a black background. They follow the device theme, and so does the quantity box on the edit screen.

### Settings screen no longer stays dimmed after saving

After you saved the maximum scan quantity on the handheld, the Settings screen stayed dimmed and the keyboard stayed open. Both clear as soon as you save.

## Known Issues

### Counts entered manually in Counterpoint don't appear on the Variance tab

Counterpoint adds manual counts to the counts downloaded from RapidCOUNT, and the edit list shows the correct total, but the Variance tab doesn't include those manual counts yet. We recommend doing all counting in RapidCOUNT when you can.

### Variance tab search doesn't match item descriptions

You can search the Variance tab by item number or category, but searching by description doesn't return results yet.
