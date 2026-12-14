# Mori-PMS

Hotel & Hospitality Management System: point of sale, kitchen and bar order routing, stock control, front desk, revenue management, reports, staff and role administration, and GDS bookings with commission tracking.

## Modules

- **POS**: waiters take orders by table; cashiers close sales; Manager and Super Admin can void.
- **Orders**: each order splits into a Kitchen ticket and a Bar ticket; departments mark orders Preparing, Ready and Served; tickets and receipts can be printed.
- **Stock**, **Front desk** (check-in/out, occupancy chart), **Revenue and Reports** (daily, monthly, yearly, CSV and printable download), **GDS** bookings with commission, **Business day** (business date, backdated closing), **Settings**, **Staff & admin**.

## How it works

A single static page (`index.html`) talks to a Supabase project:

- **Sign-in:** staff tap their name and enter a 4-digit PIN. The `pin-login` edge function checks the PIN (stored hashed, locks a user for 5 minutes after 5 wrong tries) and returns a normal Supabase session.
- **Shared data:** orders, tickets and settings live in the `docs` table and sync live across tablets with Supabase Realtime. Order numbers come from a database sequence, so they never repeat.
- **Access rules:** the database only answers signed-in staff. Kitchen, Bar, Waiter and Cashier accounts cannot change settings.
- **Staff:** created, removed and PIN-reset through database functions that check the caller's role.
- **Enforced in the database:** only Cashier, Manager and Super Admin can close a sale; only Manager and Super Admin can void (a reason is required); only a Super Admin can close an order on an earlier date or change the business date; closed and voided orders can't be edited; staff can't record orders under someone else's name.
- **Audit trail:** orders created, closed, voided and backdated, price and stock changes, room and business-date changes, staff changes and sign-ins are logged automatically. The log is append-only and visible to Super Admin, Admin, Manager and Accountant under **Audit trail**.

## Set up

1. Host the repository with GitHub Pages (Settings, Pages, deploy from `main`).
2. In Supabase, Authentication, Sign In / Providers, turn **off** "Allow new users to sign up".
3. First sign-in: **Super Admin**, PIN **1234**. Change it straight away under Staff & admin.
4. Register staff under Staff & admin. Kitchen, Bar and Reception tablets stay signed in; waiter and cashier tablets sign out after 2 minutes of no touch.

`supabase/` holds the edge function source and a schema outline.

## Limits

Orders can't be sent while a tablet is offline (it tells the waiter to retry). 

## Payments, dates and printing

- **Closing a sale:** the cashier taps **Cash**, **POS** or **Transfer**.
- **Business date:** rolls over by itself at midnight Lagos time (Super Admin can change the start hour or switch to manual under Business day). Requires `supabase/migrations/003_auto_business_date.sql`.
- **Printouts:** tickets and receipts carry the business name, address and phone set under Settings, Printing & routing.

### Tablets
Open the site in Safari (iPad) or Chrome (Android), then **Add to Home Screen** so it opens full screen. Keep Kitchen and Bar tablets plugged in; they stay awake and signed in. Use Guided Access (iPad) or screen pinning (Android) to lock a tablet to the app.

### Network printers
A web page can't send raw data to a printer on its own. Two ways to connect one:
1. **Print dialog:** use printers that support AirPrint (iPad) or Mopria / IPP (Android) on the hotel Wi-Fi. The **Print** buttons open the tablet's print dialog.
2. **Automatic printing:** for thermal LAN printers (ESC/POS on port 9100), run a small print agent on an always-on PC or Raspberry Pi that listens for new tickets and prints them to the Kitchen, Bar and receipt printers.

## Many organisations on one system

Each hospitality organisation signs in with its own **organisation code**, then picks their name and enters a 4-digit PIN. Every record (staff, menu, rooms, orders, tickets, settings, audit trail, order numbers, business date) belongs to one organisation, and the database only shows a signed-in user their own organisation's data. A suspended organisation cannot sign in or save anything.

The **Platform Admin** (code `platform`) sees an **Organisations** tab to create an organisation with its first Super Admin, suspend or reactivate it, reset its admin PIN, and see staff counts, 30-day order counts and last sign-in. The Platform Admin cannot read any organisation's orders.

New organisations start with an empty menu and no rooms; their Super Admin sets these up under Settings.

## Closing, voiding, tables and stock

- **Double verification:** tapping Cash, POS or Transfer opens a confirmation showing the order and total. Voiding needs the voider's own 4-digit PIN (checked by the server, which also refuses a void without a fresh PIN check). Settings, Printing & routing can also ask for the PIN when closing a sale.
- **Printing:** every closed sale prints a receipt and every void prints a void slip (with the voider, reason and "items returned to stock"), after the server accepts the change.
- **Stock:** selling takes items out of stock; voiding an order puts every item back. The Stock tab lists every movement.
- **Tables:** 100 tables by default (Restaurant 1-40, Bar 41-70, Hotel 71-100), editable under Settings, Tables. Waiters choose a table, an occupied room (room service) or Takeaway; choosing a table that already has an open order adds to that order.

## Tables tab, discounts and complimentary orders

- **Tables tab** (Super Admin, Admin, Manager, Supervisor, Cashier): every table by department (Restaurant, Bar, Hotel), the complimentary tables, room service and takeaway orders. Tap a table to see its order, print the bill and close it.
- **Who does what:** only a Manager, Cashier or Super Admin can close sales. Only a Supervisor, Manager or Super Admin can give a discount (PIN required); a Cashier can never discount. Only a Manager or Super Admin can make an existing order complimentary (PIN required).
- **Complimentary tables:** Super Admin, Manager, Important guest and Supervisor. Only a Supervisor, Manager or Super Admin can open an order on one, and it is automatically 100% discounted. A Cashier can close it as complimentary (no charge), but cannot create a complimentary order.
- **Checks in the database:** the amount to pay must equal the total less the approved discount, items cannot be removed from a sent order, and a cashier cannot change items or amounts while closing.
- **Reports:** discounts given, complimentary orders and their value, and complimentary orders by beneficiary.

## Installing as an app
- **From the browser:** open the site, then tap **Install the Mori-PMS app** on the sign-in screen (Chrome and Android), or Share then Add to Home Screen (iPad). `sw.js` lets the app open without a connection; orders still need the internet.
- **As a native app:** see `mobile/README.md` for building an Android APK or an iOS app from the same code.

## Organisation logo, receipts and reports
Each organisation uploads its logo under Settings, Business logo. It prints at the top of receipts, bills and void slips, and appears on reports. Downloaded reports are laid out as an A4 letterhead: organisation logo, name, address and phone, the Mori-PMS logo, a faded watermark, key figures, tables with totals, and signature lines.

## Deleting an organisation
The Platform Admin can delete an organisation only after suspending it, by typing its code. This permanently removes its staff, data and audit trail.
