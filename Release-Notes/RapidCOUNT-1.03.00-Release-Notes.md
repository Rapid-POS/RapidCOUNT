# RapidCount v1.03.00 Release Notes

**Release Date:** TBD

_RapidCount now shows gridded item details on the count website, and this release fixes several problems with count accuracy and app stability._

## New Features & Improvements

### New Grid Totals page

You can see a running total of what has been counted for each gridded variant, for example how many blue mugs in size large. The page has its own search and paging, and you can export it to CSV or Excel.

### Grid dimensions on the count website

The Scans, Scans Audit and Variance pages show each gridded item's dimensions (such as color and size) in their own column, so you can tell which variant was counted.

- Search works on dimension values too. Searching "X-SMALL" finds every scan counted in that size.
- The CSV and Excel exports include the dimension columns.

### Choose your columns on the Scans page

A new Columns menu on the Scans page lets you hide columns you don't use. RapidCount remembers the layout for each user, so it's the same the next time you sign in.

### Sign in with the Enter key

Pressing Enter in the password box signs you in to the count website.

## Bug Fixes

### Repeated downloads no longer add the same counts again

Each click of Download in the RapidCount upload/download app was adding the same scanned quantities to the Counterpoint physical count again, so on-hand counts kept going up. The app only brings in scans that haven't been downloaded yet.

### Variance page shows the correct counted quantities

The Variance page showed blank, zero or wrong counted quantities, even after a freeze and a download. We fixed how it calculates counts, so it now:

- Handles every unit of measure the mobile app uses.
- Counts only scans from the company being counted.
- Keeps counts from different locations separate.
- Shows the right frozen quantity for each gridded variant. Before, it repeated the item total on every grid row.

### Entering a quantity above the maximum no longer freezes the app

If you entered a quantity higher than the Scan Maximum Quantity in Settings, the error and the quantity screen kept coming back and you had to force close the app. You'll see the error once, and the quantity screen stays open so you can fix the number. This works the same on the Prompt for Quantity screen and when you edit a saved count from the counts list.

### Variance page search no longer crashes

Searching on the Variance page crashed the page if any item on screen had no category. Search works whether or not an item has a category.

### Scans search pages through all results

A search on the Scans page stopped at the first page of results (for example "1-10 of 10"). The pager shows the full number of matches and lets you page through all of them.

### Company information syncs correctly from the upload app

Sending company information from the upload/download app failed when the company already existed in RapidCount. The app keeps your saved Scan Maximum Quantity, and the sync goes through. Refreshing the Item Upload utility also no longer crashes or clears your Company ID.

### Settings opens on a new device

Opening Settings before a device finished its first data sync could cause an error. It opens normally.

### Keyboard closes after saving Settings

After you saved the Scan Maximum Quantity, the cursor and keyboard stayed in the entry box. Saving closes the keyboard.

## Known Issues

### Counts entered manually in Counterpoint don't appear on the Variance page

Counterpoint adds counts you enter manually to the counts downloaded from RapidCount, and the Counterpoint edit list shows the correct combined total. The Variance page on the count website doesn't include those manual counts yet. We recommend doing all counting in RapidCount when you can.

### Variance page search doesn't match item descriptions

You can search the Variance page by item number or category, but searching by description doesn't return results yet.
