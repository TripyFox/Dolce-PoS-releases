# Changelog

## [v1.4.2](https://github.com/TripyFox/Dolce-PoS-releases/releases/tag/v1.4.2)

Changes from v1.4.0 to v1.4.2.

### Improved

- A grey frame around Nu meegeven, so only the Selected line is blue

### Maintenance

- One more go for a failed browser test in publish-release

## [v1.4.0](https://github.com/TripyFox/Dolce-PoS-releases/releases/tag/v1.4.0)

Changes from v1.2.1 to v1.4.0.

### Added

- A Hand-over ticket for Carnaval mode

### Improved

- Carnaval mode: a one-screen takeout till with one large Pickup number

## [v1.2.1](https://github.com/TripyFox/Dolce-PoS-releases/releases/tag/v1.2.1)

Changes from v1.0.39 to v1.2.1.

### Improved

- Always answer a Hebbes message that is too large
- Keep kitchen tickets that did not print, and show them on till and phones
- Keep the line staff tapped when an earlier add is answered later
- Wrong PINs lead to a PIN wait

### Maintenance

- Make three e2e tests wait for the server's answer

## [v1.0.39](https://github.com/TripyFox/Dolce-PoS-releases/releases/tag/v1.0.39)

Changes from v1.0.33 to v1.0.39.

### Improved

- Keep the till usable when a printer fails, plus three safety fixes
- Reject incomplete or damaged backups before restoring the till
- Document recovery when an older till cannot open upgraded data

### Fixed

- Fix lost writes during import, restore and update
- Prevent background compression from overwriting same-minute backups
- Preserve failed print jobs when a printer is disabled

## [v1.0.33](https://github.com/TripyFox/Dolce-PoS-releases/releases/tag/v1.0.33)

Changes from v1.0.26 to v1.0.33.

### Improved

- Document PR version classification for Codex and Claude
- Automate patch and minor version bumps and require owner approval for major releases
- Generate complete release notes and maintain a public changelog

### Maintenance

- Limit Cargo cache growth after merges and local verification
- Keep the published changelog in the source repository
- Run Playwright specs in parallel with isolated test servers
- Speed up verification with optimized debug PIN hashing and Playwright clocks

## [v1.0.26](https://github.com/TripyFox/Dolce-PoS-releases/releases/tag/v1.0.26)

Changes from v1.0.20 to v1.0.26.

### Fixed

- Released table locks when leaving, moving or merging a ticket.
- Included voided items recorded before the first payment in the next session's X and Z reports.
- Preserved large discounts on equal-split receipts and session Z-reports.
- Preserved the order of queued ticket edits during table actions.
- Made payment retries recoverable without creating duplicate payments.

### Maintenance

- Expanded the till test to verify the payment warning after a custom item is refused.

## [v1.0.20](https://github.com/TripyFox/Dolce-PoS-releases/releases/tag/v1.0.20)

Changes from v1.0.18 to v1.0.20.

### Added

- Added printing of external Hebbes kitchen tickets through the till, with printer-role configuration, job status and print-log visibility, and documented the order terminology and printer integration decisions.

### Improved

- Refined kitchen display spacing, typography and top-bar layout.

## [v1.0.18](https://github.com/TripyFox/Dolce-PoS-releases/releases/tag/v1.0.18)

Changes from v1.0.16 to v1.0.18.

### Added

- Introduced four kitchen display timers with audible alerts and configurable durations in the back office, alongside clearer connection and swipe-error notices.
- Displayed takeaway pickup time, customer name and phone number on kitchen display cards.

### Improved

- Removed the send time from kitchen display cards.
- Redesigned kitchen cards with state colours, bidirectional swiping, collapsible orders, retained completed cards and separate prepare-first items.

## [v1.0.16](https://github.com/TripyFox/Dolce-PoS-releases/releases/tag/v1.0.16)

Changes from v1.0.15 to v1.0.16.

### Added

- Provided a compatible kitchen display for older tablets running Safari 12.

### Improved

- Cleared the kitchen display when a sales session closes.

## [v1.0.15](https://github.com/TripyFox/Dolce-PoS-releases/releases/tag/v1.0.15)

Changes from v1.0.12 to v1.0.15.

### Added

- Added floor-plan controls for choosing the sides of a table with chairs.

### Improved

- Placed the top-level category tabs on a distinct raised band.
- Refined catalogue navigation and selected-subcategory styling.
- Adjusted top-level catalogue categories to fit on one row.
- Adjusted the till layout to fit pizza choices and extras on a single screen.

### Maintenance

- Prevented automated server tests from leaving temporary directories behind on Windows.

## [v1.0.12](https://github.com/TripyFox/Dolce-PoS-releases/releases/tag/v1.0.12)

Changes from v1.0.11 to v1.0.12.

### Improved

- Printed the takeaway pickup time immediately below the kitchen-ticket heading.

### Fixed

- Made the employee name fit in the table-lock indicator.

## [v1.0.11](https://github.com/TripyFox/Dolce-PoS-releases/releases/tag/v1.0.11)

Changes from v1.0.10 to v1.0.11.

### Added

- Automatically sent unsent takeaway order items to the kitchen when taking payment.

### Improved

- Displayed the login logo on the till floor and tidied its header layout.

## [v1.0.10](https://github.com/TripyFox/Dolce-PoS-releases/releases/tag/v1.0.10)

Changes from v1.0.9 to v1.0.10.

### Maintenance

- Added support for building and publishing application releases from a development computer.

## [v1.0.9](https://github.com/TripyFox/Dolce-PoS-releases/releases/tag/v1.0.9)

Changes from v1.0.8 to v1.0.9.

### Improved

- Displayed the date alongside the till clock.

## [v1.0.8](https://github.com/TripyFox/Dolce-PoS-releases/releases/tag/v1.0.8)

Changes from v1.0.6 to v1.0.8.

### Fixed

- Refreshed the back-office station list when a station changes.
- Centred the minus symbol in the extras decrement control.

## [v1.0.6](https://github.com/TripyFox/Dolce-PoS-releases/releases/tag/v1.0.6)

Changes from v1.0.5 to v1.0.6.

### Improved

- Highlighted the decrement half of a selected extra in red.

## [v1.0.5](https://github.com/TripyFox/Dolce-PoS-releases/releases/tag/v1.0.5)

Changes from v1.0.1 to v1.0.5.

### Added

- Made it possible to choose which other stations' items appear on a station's kitchen tickets.

### Improved

- Printed a single kitchen ticket for each station per send.

### Fixed

- Used a consistent font size for all table names on the floor plan.

### Maintenance

- Corrected a timing race in the automated back-office scroll test.

## [v1.0.1](https://github.com/TripyFox/Dolce-PoS-releases/releases/tag/v1.0.1)

Changes from v1.0.0 to v1.0.1.

### Added

- Expanded the category colour palette with lime, cyan and violet.

## [v1.0.0](https://github.com/TripyFox/Dolce-PoS-releases/releases/tag/v1.0.0)

Changes from v0.1.84 to v1.0.0.

### Added

- Added custom logo uploads for the login screen.
- Added manager controls to delete accounts and remotely sign users out from the back office.

### Improved

- Stored backups as ZIP archives.

### Fixed

- Rejected receipt logo uploads whose dimensions exceed the supported limit.

### Maintenance

- Promoted the application to version 1.0.0.
- Automated cleanup of finished development worktrees, branches and caches.
- Documented guidelines for maintainable source-code comments.
- Removed redundant source-code comments and clarified important constraints.
- Fixed a race in backup-restore tests involving background ZIP processing.
- Documented the software feature-development workflow.
- Changed release builds to be started on demand.

## [v0.1.84](https://github.com/TripyFox/Dolce-PoS-releases/releases/tag/v0.1.84)

Changes from v0.1.83 to v0.1.84.

### Added

- Added a setting to start the till automatically when signing into Windows.

## [v0.1.83](https://github.com/TripyFox/Dolce-PoS-releases/releases/tag/v0.1.83)

Changes through v0.1.83 (first published release).

### Added

- Added checks for signed app updates and installation from the back office.
- Allowed station kitchen tickets to include the whole order, configurable per station.
- Added a switch to show or hide voided lines in X and Z reports.
- Added settings for the details printed on customer receipts.
- Added the option to mark set-menu courses for priority preparation.
- Added an option to move a takeaway order to a free table after confirming removal of its pickup details.
- Added extras for individual set-menu course selections.
- Highlighted tables and slots that have unsent items.
- Allowed selected extras to be ordered more than once.
- Added automatic daily reordering of subcategory shortcuts according to significant sales differences.
- Added a single action to discard an entire order.
- Routed kitchen order items to their assigned preparation stations and printers.
- Excluded products that do not require kitchen preparation from kitchen tickets and displays.
- Grouped session receipts by payment on phones and let managers delete a receipt.
- Added one-off ticket items with a custom description and price.
- Added drag-and-drop category reordering, nesting and unnesting.
- Displayed the number of open orders in each floor area.
- Displayed the current time in every till header.
- Added a backup folder picker, retention settings and backup restoration.
- Added guided first-run setup and Chromis import from the back office.
- Added automatic return to the floor after a configurable period of ticket inactivity.
- Added shared option groups and the ability to mark options for the kitchen only.
- Added a setting for the printed width of the receipt logo.
- Added an option to print an interim customer bill before taking payment.
- Added editing of existing ticket lines and support for open courses in set menus.
- Added configurable colours for product categories on both the till and phones.
- Introduced a live print log showing recorded print jobs.
- Added an option to duplicate an area and its floor plan.
- Added an option to hide an area while retaining its floor plan.
- Added floor-plan labels.
- Added wall drawing to the floor-plan editor.
- Added configurable seat counts and displayed chairs around tables.
- Added custom table shapes, sizes and rotation, and the ability to resize the counter.
- Added direct movement of tables and the counter in the floor-plan editor.
- Displayed converted floor plans on the till.
- Introduced the Windows till, mobile ordering and management tools, and kitchen display. Included live floor and order updates, cash and card payments, mixed and split payments, discounts, options, half-and-half products, set menus, takeaway pickup details, table moves and merges, manager authorisation, receipt and kitchen printing with retries and cash-drawer support, receipt and session history, sales and tax reporting, catalogue and floor editing, user and printer settings, backup on session close, and Chromis data migration.

### Improved

- Made installers and app updates available through a public release feed.
- Kept the change due visible after completing payment.
- Refined the till and back office with a graphite palette, consistent icons and simpler interface decoration.
- Matched the counter’s appearance to other available slots.
- Simplified tables on floor plans to show their names.
- Refined unsent-item markers, combined cash and card payment controls, tool labels and table summaries, and removed blank loading views.
- Used red consistently for action refusals, prioritised the payable amount and made takeaway entry easier to discover.
- Standardised back-office layout widths, font sizes, date formats, deletion styling and back-to-top navigation.
- Made till settings easier to select with consistent choice controls.
- Expanded the floor-plan editor with area tabs, settings panel and a larger drawing space.
- Standardised back-office saving, unsaved-change warnings and saved confirmations.
- Added live reporting figures with today and date-range tabs.
- Added live receipt previews and warnings before leaving the receipt settings with unsaved changes.
- Visually connected extras to their parent receipt item.
- Omitted individual course choices from customer receipts and combined matching set menus.
- Moved takeaway order actions into the ticket header.
- Combined products and categories into one catalogue section with separate tabs.
- Made a tap on empty ticket space deselect the selected line.
- Refined back-office page widths, readable names, delete controls and touch-target sizes.
- Clarified the information shown on ticket lines, made action colours consistent and improved rejection messages.
- Changed the edit action to edit the selected ticket line directly.
- Changed denomination buttons to add to the cash amount received.
- Added a Windows printer dropdown for each printer role.
- Returned to the relevant floor area after sending an order to the kitchen.
- Concluded the design-system trial and reverted its interface, button, colour and documentation changes.
- Trialled a tinted background for selected ticket lines.
- Brightened the selected-line indicator during the design trial.
- Trialled filled buttons for sending to the kitchen and printing an interim bill.
- Trialled a green payment button.
- Extended the trial design system to phones, the kitchen display and the back office.
- Applied the trial design system to till components.
- Trialled shared typography, colours and interface styling.
- Combined matching order lines when newly added items are sent to the kitchen.
- Standardised back-office form controls, focus styling, switches, selection controls and steppers.
- Placed ticket tools directly on the till ticket screen.
- Omitted table names from customer receipts.
- Printed the pickup number prominently at the top of takeaway kitchen tickets.
- Displayed the installed version in the till window title.
- Widened the print-log window for easier reading.
- Added keyboard entry and quick minute-offset buttons for takeaway pickup time.
- Combined indistinguishable customer receipt items into a single row.
- Grouped discounts, ticket editing and kitchen-ticket reprints in a ticket menu.
- Displayed a green checkmark beside items already sent to the kitchen.
- Kept sent and unsent items together and visible on the ticket.
- Introduced compact ticket rows, visible selection and sent-item grouping on the till and phones.
- Removed redundant per-unit sublines from till and mobile tickets.
- Printed customer receipt items as one row each, with extras indented underneath.
- Consolidated individual ticket-line edit buttons into one edit-mode toggle.
- Refined receipt reprints, logo handling, the phone slot list, half-and-half product access and deletion controls.
- Added a shortcut to open the print log in a separate window from the till.
- Refreshed the icons for the till, kitchen display and mobile app.
- Added a floor menu with direct access to the back office for managers.
- Introduced a dark interface theme and made all till actions fit the action bar.

### Fixed

- Added a retry when the login screen cannot load the user list.
- Centred the star on prepare-first buttons.
- Printed the pickup phone number at the same size as the customer name on kitchen tickets.
- Clarified the message when an action is refused because a slot is combined.
- Made the full receipt and Z-report list rows tappable.
- Cleaned up back-office row highlights and link hover styling.
- Reserved space so the catalogue scrollbar cannot overlap product tiles.
- Allowed editing a product's available extras even when the ticket line currently has none.
- Improved the visibility of the delete button on selected ticket lines during the design trial.
- Made the full switch control reachable by pointer and automated tests.
- Identified who holds a locked table directly on the floor plan.
- Improved the interim-bill button colour so it reads as an available action.
- Prevented the open-order count badge from being obscured by the next floor tab.
- Kept the back-office header and navigation visible while scrolling long pages.
- Prevented touchscreen dragging from pulling the entire till page down.
- Released table locks immediately when a phone screen turns off.
- Kept the mobile slot-actions menu above the bottom navigation bar.
- Displayed the full paper margins in receipt and Z-report previews.
- Made the mobile note-button label wrap onto multiple lines.
- Made the entire ticket row selectable by touch.
- Preserved administrator and manager roles when importing Chromis users.

### Maintenance

- Corrected event-arrival timing in automated tests.
- Improved release-build reliability with caching, a time limit and failure diagnostics.
- Added signature verification for application updates.
- Documented consistent counter styling between the editor and till floor.
- Recorded follow-up till usability and interaction decisions.
- Documented the decisions for improving till usability.
- Updated the development launcher to use the latest mainline version while protecting local changes.
- Updated automated till workflows to cover station-based kitchen routing.
- Documented the conventions for a design-system trial that was later reverted.
- Documented takeaway pickup numbering and kitchen-ticket headers.
- Updated the Rust edition metadata.
- Automated version increments when merging changes.
- Documented the first-run setup and Chromis migration process.
- Opened the print log automatically alongside the development till.
- Documented the distinction between ticket inactivity and session inactivity timeouts.
- Documented the compact ticket layout, selected-line behaviour and sent-item grouping.
- Updated the development till launcher to use a test database and windowed mode.
- Documented printer roles, print recording and the print log.
- Completed migration from the old grid-cell layouts to the floor-plan format.
- Kept machine-specific preview configuration out of version control.
- Standardised local development accounts and updated the test login setup.
- Excluded local sales and staff backup files from version control.
- Simplified payment types and reorganised ticket and catalogue code for easier maintenance.
- Established the product design, version-one requirements and development conventions.
