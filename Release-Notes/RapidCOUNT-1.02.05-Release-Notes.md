# RapidCOUNT v1.02.05 Release Notes - Coming Soon

**Release Date:** September 30, 2026

_This release fixes counts being rejected in Counterpoint because of a lowercase location, restores scan sounds, makes serial counting smoother, and makes login more reliable and clearer when something goes wrong._

## New Features & Improvements

### Clearer login and connection errors

When login or an upload can't complete, RapidCOUNT now tells you why instead of crashing or showing a generic message.

* Login now shows the actual reason it failed, such as a location that doesn't exist, instead of always saying "Invalid login credentials."
* If the connection is briefly blocked, the app retries automatically before showing a clear error.
* Large data file downloads during login no longer fail partway through.

## Bug Fixes

### Counts rejected in Counterpoint because of a lowercase location

A location typed in lowercase at login caused counted items to be rejected in Counterpoint with a "Location must be uppercase" error, which blocked posting the count. Locations are now always sent in uppercase.

* The Location field now shows uppercase as you type.
* A location remembered from an earlier login is also corrected to uppercase when you log in.

### App crash during login or upload

The app could crash during login or when uploading counts if the server returned an unexpected response. It now handles these responses without crashing.

* Tapping Login before selecting any field no longer crashes the app.

### Missing scan sounds

Scan sounds didn't always play when a count was saved. You now hear a success chirp every time, including counts entered through Prompt for Quantity, serial items, and gridded items.

* If a scan can't be saved, you now hear the error sound and see a message explaining what went wrong, instead of the scan failing silently.
* Scan sounds now play reliably on physical handheld devices.
* The success chirp now plays as soon as the item is found.
* Entering an item that isn't on file now plays the error sound.

### Serial count screen layout, scrolling, and refresh errors

The serial count screen didn't open full screen, scroll properly, or refresh cleanly. It now opens full screen, scrolls as expected, and updates your counted serials right away.

* Scanning or selecting a serial number that's already counted no longer adds it twice.
* Text is now easier to read in dark mode.
* The Available and Selected lists now scroll on their own without closing the screen.
* Tap the new Done button, or use Back, to close the screen. Swiping down no longer closes it.
* Swiping to remove a serial from the Selected list now removes it cleanly.
* This applies to every serialized and intake item, whether you're scanning, editing a scan, or working from the count list.

### Loading indicator stuck after a failed login

The loading indicator stayed on screen after a failed login, for example because of wrong credentials. It now clears when the login fails.

* Tapping Login again or pressing Enter while a login is in progress no longer interrupts it.

## Known Issues

### Main Menu appears dimmed after the first login on a device

The first time you log in on a device, the Main Menu can appear greyed out. The app still works normally, and later logins display correctly.
