# Changelog

## [v1.7.11](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v1.7.11) - 11/11/2026

### Missing assets in the catalogue and reservation checkout

- Fixed an issue where some requestable assets could be missing from the catalogue and reservation checkout asset lists, even though they could be checked out using their asset tag in Quick Checkout. When fetching inventory from Snipe-IT in batches, assets could arrive in an inconsistent order, causing some to be fetched twice and others to be missed. Inventory is now fetched in asset ID order so each batch continues consistently from the previous one. After updating, run the inventory cache sync or wait for the next scheduled sync to refresh the asset lists.

## [v1.7.10](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v1.7.10) - 17/10/2026

### Cache Update Changes

- With the previous version, a checkin/checkout caused a full cache refresh, which left the page hanging until the cache refresh was completed. The cache refresh is now triggered as a separate php process, so now the user shouldn't notice it, and the page should be instantly available again after a checkin/checkout.


### Catalogue Styling changes

- Replaced the successful "Added to Basket" popup with a temporary green “✓ Added to basket” confirmation on the item's Add to basket button, which then returns to its original label. Errors etc also appear in the same place. An animation showing the item being added to basket has also been added.

### Date and time pickers

- Removed the Apply button from shared date/time pickers. Selections update the field directly, and Catalogue and Basket availability automatically refresh when the picker closes, allowing users to finish choosing both the date and time.
- Adjusted styling on date/time picker to be easier to read and separate it more from the background. 

## [v1.7.9](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v1.7.9) - 19/08/2026

### Requestable accessories

- Snipe-IT v8.7.2 added API filtering for requestable accessories. When connected to v8.7.2 or newer, SnipeScheduler now shows only accessories marked as requestable throughout the Catalogue, Quick Checkout, checked-out and check-in views, and prevents direct checkout of non-requestable accessories. Older Snipe-IT versions retain the previous behaviour of showing all accessories because their API does not expose this distinction.


## [v1.7.8](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v1.7.8) - 13/08/2026

### Snipe-IT v8.7.0 API compatibility updates

- Snipe-IT v.8.7.0 now includes an option to block API requests with a blank 'User-Agent' header. SnipeScheduler now sends a request with a User-Agent header called 'SnipeScheduler/1.7.8' (1.7.8 being the version of SnipeScheduler sending the API request), so you can enable this setting in Snipe-IT without breaking SnipeScheduler. The header version nunber remains updated with every new version release.  
- Added the required `Content-Type: application/json` header to every Snipe-IT API request, in line with the current Snipe-IT API authentication requirements.

### Requestable Accessories Issue

- v8.7.0 of Snipe-IT added a setting to enable accessories to be 'Requestable', in the same way as Assets/Models etc are. SnipeScheduler uses the Snipe-IT API to check what Assets/Models etc are 'Requestable' and uses it to determine which items display in the SnipeScheduler Catalogue. Currently the Snipe-IT API does not have a way to return which accessories are requestable, so SnipeScheduler cannot currently differentiate which accessories are requestable and which aren't, so it will display all of them regardless. Please keep that in mind when using SnipeScheduler until the Snipe-IT API is updated.


## [v1.7.7](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v1.7.7) - 19/07/2026

### Pagination

- Long pagination lists on the All Reservations page are now truncated around the current page, preventing the page links from extending beyond the available space.

### Image previews

- Equipment thumbnails throughout the staff pages are now clickable and open the full-size image in a modal window.

### Snipe-IT user avatars

- Added Snipe-IT user avatars beside user identities across the Dashboard, Catalogue, reservation pages, staff checkout/check-in pages, checked-out equipment listings, Activity Log and other staff/admin sections.
- Avatars can be clicked to open the full-size image just as equipment image previews mentioned above. Users without an avatar will fall back to generated user initials.
- The `snipeit_user_group_cache_update.php` cron script now caches avatars for users by downloading the avatars of all people who have a user entry in SnipeScheduler, removing slow page-load avatar API requests.


## [v1.7.6](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v1.7.6) - 18/07/2026

With this version, the admin will be warned when logging in after updating the files that you will need to run an upgrade script as it requires new database schema in order to work correctly. However, if you'd prefer to do this manually, please do the following:

Run the upgrade script at www.yourinstallation.com/install/upgrade through a browser.

Use the new SQL backup button on the upgrade page to download a database backup before applying the upgrades.




### Reservation notes and checkout notes

- Users can add a note when creating a reservation. Reservation notes are shown in My Reservations, Reservation Details, All Reservations and prominently on Today's Reservations (Checkout) for admins/checkout users to check as they are signing out equipment. This note is purely for SnipeScheduler, it does not get used in Snipe-IT. Only the checkout/checkin notes from Staff are added to Snipe-IT. 
- Reservation notes are included in new-reservation notifications sent to users, checkout users, administrators and configured additional recipients.
- Added a `{{reservation_note}}` notification wildcard. The existing `{{note}}` wildcard is now labelled more clearly as the Snipe-IT checkout/check-in note.
- Checkout notes entered while issuing equipment are now saved against that reservation in SnipeScheduler as well as being sent to Snipe-IT.
- Staff can view reservation and checkout notes from dedicated buttons in All Reservations. Buttons remain visible but disabled when no note is available.
- Checkout notes remain staff-only and are not displayed to ordinary users in My Reservations.

### Safer reservation cancellation

- The user-facing Delete Reservation action has been replaced with Cancel Reservation. Cancelled reservations remain in administrative history but no longer reduce availability.
- Pending reservations in All Reservations are cancelled by default instead of being permanently deleted. Administrators can explicitly choose permanent deletion from the confirmation dialog.
- Removing every item from a pending reservation during checkout now cancels the reservation instead of deleting it.
- Permanently deleting a completed reservation requires acknowledging a warning that deletion may cause inconsistencies if equipment remains checked out in Snipe-IT.

### Reservation pages and item information

- Redesigned 'My Reservations' page to match the clearer table-based 'All Reservations' layout while keeping the content focused on the signed-in user.
- Added searching, filtering, pagination and sorting to 'My Reservations' page.
- Added item thumbnails from Snipe-IT to 'All Reservations', 'All Checked Out', 'Overdue' and 'My Checked Out Items' pages.
- Added compact ascending and descending controls beneath sortable column headings in 'My Reservations', 'All Reservations', 'All Checked Out', 'Overdue' and 'Activity Log' pages.
- Sort settings are now cached for each user, so you don't have to set them every time you login or refresh a page.
- Replaced the per-asset Remove button on Reservation Checkout with an accessible, correctly proportioned trash icon.

### Catalogue

- Fixed reservation date validation so the configured application timezone is respected consistently, including checkout validation and other pages using the shared date/time helper.
- Redesigned the shared date/time picker with clear DATE and TIME sections, more prominent time controls, a Today action, improved month navigation and a stronger floating border and shadow.
- The Today action is now available inside every date-bearing picker rather than as a separate Catalogue button.
- Administrators and checkout users can click reservation numbers in Catalogue item calendars and booking lists to open Reservation Details directly. The booker's name is shown in brackets for those roles only.
- Guests now see 'Login to add to basket' and 'Login to view basket' buttons to avoid confusion.
- 'My Reservations' link on navbar is now visible in guest navigation; selecting it asks the user to login then goes to their 'My Reservations' page after login
- All button presses that require login now complete after login, as opposed to before where after the login the user would be sent to the Dashboard, no matter what they pressed.
- Added a Loading bar which blurs the background while the app is completing a page load or task which temporarily freezes the page, to avoid user confusion.

### User search

- Catalogue 'Booking For', Quick Checkout and other user search textboxes now share one method to search for users using the Snipe-IT API. Originally, in some cases it would try to search the user directory of LDAP/Entra/Google, which was temperemental at best. 

### Checked-out equipment and Frontend Settings

- Added a 'Checked Out Reservations' category section to Frontend Settings for independently choosing the asset/accessory categories shown in the 'All Checked Out' and 'Overdue' listing pages. 
- Converted the larger category and availability-status settings groups into collapsible sections to keep Frontend Settings manageable.

### Scheduled jobs

- Added built-in file locks to cron scripts, so if they are accidentally run twice, the second task will cleanly exit to avoid issues.


## [v1.6.5](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v1.6.5) - 01/06/2026

### Checkout User Permissions

1) Added a new 'Checkout User Permissions' section on the Permissions settings tab. This includes an option to restrict checkout users to viewing and checking out reservations only for members of their own Snipe-IT groups.

When enabled, checkout users only see matching-group users' reservations on 'Today's Reservations (Checkout)', 'Checked Out Reservations', and 'All Reservations'. Admin users can still view and manage all reservations.

In order to avoid requiring super-admin privileges on the Snipe-IT API User, you will now have to manually enter your Snipe-IT Group IDs in the 'Permissions' tab in order for all permissions features to work. There are instructions on the Permissions page that explain how to find your Group IDs on Snipe-IT.

This new feature requires a database upgrade and a new cron script to be added to your cron list in the scripts folder called 'snipeit_user_group_cache_update.php'. This is to enable a new caching feature to regularly update what Snipe-IT Groups your users are in. Doing live API checks for this info slows down the app too much on large installations. It is recommended you run this new cron script as regularly as possible to keep user group information up-to-date.

After updating the files to v1.6.5, you will be warned when logging in that you will need to run the upgrade script. However, if you'd prefer to do this manually, please do the following:

Run the upgrade script at www.yourinstallation.com/install/upgrade through a browser.

Use the new SQL backup button on the upgrade page to download a database backup before applying the upgrades.

## [v1.6.0](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v1.6.0) - 31/05/2026

### Group Permissions

1) New Permissions System! You can now restrict access to reserve certain items based on the Snipe-IT Group the user is in. You can choose to hide the items from the catalogue entirely or have them appear but grayed out if they are not allowed to book said item.

2) You have the option to choose whether such restrictions are applied to the 'Quick Checkout' page or not.

This new feature requires a database upgrade. After updating the files to v1.6.0, you will be warned when logging in that you will need to run the upgrade script. However, if you'd prefer to do this manually, please do the following:

Run the upgrade script at www.yourinstallation.com/install/upgrade through a browser.

Use the new SQL backup button on the upgrade page to download a database backup before applying the upgrades.

**It is worth noting that this feature does seem to require your API user to have full Super-Admin privileges on Snipe-IT in order to read the Snipe-IT user groups for configuring per-group restrictions, as there are no separate user permissions for editing groups on Snipe-IT. You can however revert to normal permissions after the group restrictions are configured, and it won't break the feature.**

### SMTP 

1) SMTP Configuration now Supports XOAUTH2 Authentication. Many thanks to PieterJanPut for the Contribution.

### Bug Fixes

1) Due to multiple authentication methods doing usernames in different ways, sometimes user search got confused and couldn't match up with users on Snipe-IT. Therefore user search now uses email address as primary method of matching users, as this is the most likely to be the same on all authentication methods as well as the Snipe-IT database.

### Other Additions

1) You can now choose to disable the footer for non-admin users. Many thanks to PieterJanPut for the Contribution.



## [v1.5.2-Beta](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v1.5.2-Beta) - 17/04/2026

### Reports

1) The Admin Reports page now includes accessory utilisation data.

2) The Admin Reports page now includes kit component demand data.

3) The cancellations and no-shows report is now paginated with fewer rows per page to make room for the new accessory and kit report sections.

### Catalogue

1) The 'Kits' section of the catalogue now shows a list of what is in the kit on each catalogue card.

2) Clicking the kit image grid now opens a modal showing details of the items in the kit, including images and available item details.

### Bug Fixes

1) Fixed an issue where the Reports page could show "Could not load category utilisation data." after the accessories and kits changes.

## [v1.5.1-Beta](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v1.5.1-Beta) - 12/04/2026

### Please Read before Installing

This version has some significant changes to the app, significant enough that i'm releasing this as a labelled Beta version for now. Please make backups of all your files before upgrading to this version, and report any issues as you find them.

This release has database upgrades, so requires running the upgrade script.

After updating the files, you will be warned when logging in that you will need to run the upgrade script. However, if you'd prefer to do this manually,  please do the following:

1) Run the upgrade script at [www.yourinstallation.com/install/upgrade](url) through a browser.

2) Use the new SQL backup button on the upgrade page to download a database backup before applying the upgrades.

### New Features

1) We have now implemented the ability to book and manage Snipe-IT `Accessories`, and `Kits` in SnipeScheduler. Assets/Models now have their own tab called `Equipment`

Accessories can now be added to the basket, reserved, checked out, and checked back in alongside Assets/Models.

Kits can now be added to the basket from the Catalogue. Supported kit contents are expanded into their underlying equipment and accessories when added to the basket.

Catalogue tab visibility can now be controlled from settings, so installations can choose whether to show Equipment, Accessories, and Kits.

2) Quick Checkout and Check In now support Equipment, Accessories, and Kits as separate tabs

Quick Checkout and Checkin can now show or hide its Assets, Accessories, and Kits tabs from settings.

Accessories can be checked out and in directly from Quick Checkout/in, with quantity handling and availability checks.

Kits can be added to Quick Checkout and are expanded into their underlying equipment and accessory items.

Equipment and Accessories now share the same check-in list. You can switch between tabs and add both types of item to one persistent list before checking everything in together.

3) Accessories are now included in the 'Checked Out Reservations' area. Checked-out accessories can be checked in individually or in bulk alongside equipment.

4) Admin users are warned when pending upgrade scripts need to be run.


### Bug Fixes

1) Reservation controls now apply when editing reservations, not just when creating them.

2) Daylight Saving Time handling has been corrected for reservation date comparisons.

Of course, pleae report any issues you may have on the Github Issues page.

## [v1.4.4](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v1.4.4) - 12/03/2026

### Please Read before Installing

This release has a database upgrade, so requires running the upgrade script.

After updating the files, please do the following:

1) Run the upgrade script at [www.yourinstallation.com/install/upgrade](url) through a browser.

### A Minor new feature release

1) There is now a 'Favourites' feature for users on the catalogue, so users can add specific models as a favourite if they book it often. There is a new toggle in the search box on the catalogue to show only Favourites so it makes it easier to regularly book regularly needed items.

2) You can now click on the image of a model in the catalogue and get a zoomed in version of the image to see more detail

3) You can now change the quantity of booked items in the basket with a new +/- toggle, without going back to the catalogue.


## v1.4.3 - 06/03/2026

### A Minor new feature release

1) In the 'Today's Reservations (Checkout)' tab, you can now press a toggle that will allow you to check out any upcoming reservation, even if it isn't for today. You will be warned if doing this will clash with any upcoming bookings.

## [v1.4.2](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v1.4.2) - 06/03/2026

### Please Read before Installing

This release has some fundamental changes to the backend of this app, so please backup your files and database before you attempt this upgrade just in case!

Firstly, after installing this version, please do the following:

1) Run the upgrade script at [www.yourinstallation.com/install/upgrade](url) through a browser, as some database updates/changes are required.
 
2) The **sync_checked_out_assets.php** cron script in /scripts has been replaced with **snipeit_asset_cache_update.php**. Please update your cron settings, and keep it updating regularly.

### Changes in this release

- The caching system in this version has been replaced entirely to avoid constantly pushing the Snipe-IT API for busy installations or installations with a lot of assets that need to be loaded every time a page is loaded. So for your users, this should make 5-10 second page loads now almost instant.

- You can now set to bypass reservation restrictions for 'Quick Checkout'

- You can now restrict the catalogue from showing assets that have a particular status in Snipe-IT.

- You can now set whether checked out equipment should be listed as unavailable for future bookings even if the return date is before the requested booking. This helps avoid problems if you have users who often don't return equipment on time. 

- Other Minor Bugfixes.



## [v1.3.2](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v1.3.2) - 02/03/2026

### A Minor new feature release

1) In the 'Checked Out Reservations' section, there is now an inline 'Checkin' button for every listed piece of equipment that is signed out, in both the 'All Checked Out' and 'Overdue' tab, so you can quickly sign in individual items. You can also tick multiple items or 'Select all' and check in multiple listed items at once.

2) Email Notifications now include links to not only the individual reservations mentioned, but the Reservations page in the case of admin/checkout staff and 'My Reservations' in the case of normal users.

## [v1.3.1](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v1.3.1) - 27/02/2026

Just a little change for this release. You can now set the App Name in Frontend Settings. This allows you to use your own brand name across the app UI and email notifications.

## [v1.3.0](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v1.3.0) - 26/02/2026

### A Minor New Feature Release

1. Added a new 'Notifications' tab in the admin area where you can control who receives email notifications for specific events, including a new email notification option for newly submitted  reservations. Manual email addresses can be added as well as tickboxes for checkout users, admins and the reservation user.

2. Added public guest browsing mode for Dashboard/Catalogue (login still required for basket/booking actions).

## [v.1.2.0](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v.1.2.0) - 23/02/2026

### A New Feature and Bug Fix release based on user requests and feedback:

1. New Reservation Control features added, which allow you to add certain requirements before reservations are made, such as minimum notice period, minimum and maximum reservation duration, maximum concurrent reservations per user and blackout slots. This can be bypassed for admins and checkout users so they can book on a user's behalf if necessary.

2. New 'Reports' feature in Admin area, with reports on equipment utilisation by category and model, Peak demand reports, cancellation and no-show reports.  

3. There is now an announcements section in the Admin area where admins can display one-time timed announcement modals on the app when a user logs in. Useful for displaying things like opening/closing time changes for example.

4. Time and Date Pickers across the app, which were originally rendered using browser native pickers, have been replaced with a cross-platform alternative for consistency and ease of use. The mobile version of the app has been set to use Operating System pickers though as this is a more user-friendly experience on mobile.  

5.  Settings Tidied up and split into Frontend and Backend settings

6.  Activity Log pagination fixed, as long logs were causing page numbers to go off the screen.

7.  You can now upload an app logo using the settings page, select your colour scheme for your site using a colour picker and select your timezone as a dropdown, as opposed to typing in the PHP Identifier manually, as before.

8. Removed manual “Update availability” buttons on the catalogue and basket and defaulted to auto-refreshing when changes are made.

9.  Users noted that dates would randomly jump if you clicked off the date/time picker without changing it. This has been fixed.

10. When pages auto-refresh, your page position is now remembered rather than the app skipping to the top of the page.

11. Mobile Layout Fixes on Catalogue, mainly around reservation window selection.

12. All scripts now timestamp correctly when logging (in admin set time/date format)

As always, please do report issues and request features using the 'Issues' section. We love to hear from you!

## [v1.1.0](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v1.1.0) - 17/02/2026

A New Feature release based on a user request:

Each equipment model on the catalogue is now a clickable link that opens a popup modal with the full notes of the model from Snipe-IT, and a calendar view of all the bookings for that particular model:

![Calendar](https://github.com/user-attachments/assets/bce14374-c894-45b9-bf4e-5616b79b1f23)

As usual, please do report issues and any feature requests you would like.

## [v1.0.0-RC2](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v1.0.0-RC2) - 15/02/2026

Some small bug fixes in this release:

1. Until now, if the user updated the date range of the reservation in the basket, the newly chosen date would not be applied to the booking unless the 'Check Availability' button was pressed, so the old date would have persisted after the booking was submitted. This has been fixed.

2. The manual 'Check Availability' button on the basket has now been removed, and the availability is updated automatically when any date is changed in the basket.

Also, the 'Reservation History' tab naming was causing some confusion as it also contained present and future reservations, so it has been renamed to 'All Reservations'

As always, please feel free to request new features and report bugs in the 'Issues' tab of Github. Many thanks for all those who have responded so far. 

## [v1.0.0-RC1](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v1.0.0-RC1) - 05/02/2026

We are moving SnipeScheduler out of Beta now and into Release Candidates. Hopefully all major bugs have finally been squashed and we can concentrate on new features, but please do report and issues you may find.

## [v0.8.5-beta](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v0.8.5-beta) - 26/01/2026

Some bug fixes and new features for this release:

**New Features:**

1. There is now a pre-loader on the Catalogue page. It will render the page instantly with a 'Fetching Assets' spinning wheel while Snipe-IT API tasks are carried out, so an inpatient user isn't kept waiting by a loading bar in the browser. 

2. The Date/Time is now standardised across the app, therefore you can set the date/time format to whatever international format is appropriate for your location from the settings page.

## [v0.8.3-beta](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v0.8.3-beta) - 26/01/2026

This is a bug fix release:

1. If a user's name or email address appears twice in Snipe-IT, it will now ask the user to confirm which one to use upon checkout.

2. Today's Reservation Page now resets after a checkout is complete rather than leaving the just checked out reservation left open.

3. When you remove a model from a reservation upon checkout, the page now doesn't reset, it maintains already chosen items in the asset dropdown.

4. Changes made to the Install workflow to make it less confusing.

## [v0.8.1-beta](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v0.8.1-beta) - 20/01/2026

This is a new feature release:

The 'Settings' page has now been replaced by an 'Admin' section, which has the settings as before, but also a new tab called 'Activity Log' which now logs every action your users and staff do, such as logging in/out, reserving items, checking in/out etc. This can be very useful for auditing your processes.

Instead of just 'Staff' users, there are now two types of staff users, 'Checkout' users and 'Admin' Users. The admin users have access to everything, including the new 'Activity Log' page and the 'Settings' page. The 'Checkout' users have access to check in and out equipment, and adjust/delete reservations, but cannot access the new 'Admin' section. When you run the upgrade script below, it will convert all your current staff users to the new admin users.

Upgrade Process:

Due to these changes, if you currently have an existing installation, please upgrade the app via the browser by pointing your browser to https://www.yourinstallation.com/install/. This will automatically make the necessary changes to your current config.php file and add new entries to your database in order to make the new features work. Please then consider removing or restricting access to the install folder afterward.

## [v0.7.4-beta](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v0.7.4-beta) - 15/01/2026

A few minor bug fixes in this release:

1. When you try to do a 'Quick Checkout' of an asset that already has a reservation, it was displaying a warning saying that the asset was already reserved whether there was more than one asset of that model available or not. This has now been fixed.

2. Selecting a Category, or changing sorting options on the Catalogue now auto-reloads after selection rather than you having to press the 'Filter' button manually.

3. When you select a reservation to checkout in the 'Today's Reservations' page, it now autoloads rather than you having to press the button manually.

4. When you switch from 'Today's Reservations' to another page, and go back, the original reservation you selected was still open. This has now been fixed.

## [v0.7.3-beta](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v0.7.3-beta) - 14/01/2026

Release Notes:

Bug Fixes:

1. Substantial mySQL bug fixed on Checkout cache. If the same asset appeared more than once in an API call of checking checked out items, the checkout cache pull would fail and the available items would not be correct. This should now be fixed.

2. The 'All Checked Out' page was showing items as overdue that were due on the same day. This has now been rectified.  

3. Overdue email Cron Script - Query Error Fixed. Script should now work again.

New Features:

1. You can now remove items from a reservation as you are checking it out, as some users reported they did not want to check out everything they had reserved.

2. Reservation History and Checked Out Item lists are now paginated to avoid slow loads when the list gets big!

## [v0.7.2-beta](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v0.7.2-beta) - 14/01/2026

A bug fix release that fixes some styling issues and also fixes items remaining on the 'Quick Checkin' screen after check ins have completed.

## [v0.7.0-beta](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v0.7.0-beta) - 12/01/2026

Some feature updates for this release:

- When Signing out a Reservation and assigning asset numbers, the image of the model from Snipe-IT is now shown as reference.
- Reservations that are pending can now be edited from the 'Reservation History' page. This includes adding new models to the reservation.
- Reservations that are checked out can now be renewed from the 'Checked Out Reservations' page. Multiple items can be renewed at once. This will renew them in Snipe-IT.
- Reservations that have been missed can now be Restored/Re-Enabled from the 'Reservation History' page. This will check if the equipment is still available first. If the end date was in the past, it will automatically renew it until the following day at 9am. This can then be edited later if necessary.

No Database Changes in this build, so you can update from the last version by just replacing the files.

## [v0.6.0-beta](https://github.com/JSY-Ben/SnipeScheduler/releases/tag/v0.6.0-beta) - 11/01/2026

Thank you for downloading this initial public release of SnipeScheduler!

Please use the README.md to find the instructions on how to install and configure the app.

As mentioned in the Readme, this is still a beta release, so I wouldn't consider it ready for a high-risk production installation yet. It has been in use in production on a single site but you may find errors that others haven't, so please do report them and request features in the Issues tab on GitHub.
