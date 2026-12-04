# Roomies — Shared Expenses for Roommates (Android)

Android app for people who share an apartment: create or join an apartment, log a purchase, choose which roommates
share it, and the app keeps a running balance of who owes whom.

Team project, Ariel University, Dec 2020 – Jan 2021 (4 developers). Upstream repository:
[elci98/Roomies](https://github.com/elci98/Roomies) — this fork is an earlier snapshot; the expense-history screen was
added upstream.

## Features

- **Accounts** — e-mail/password sign-up and login with Firebase Authentication.
- **Apartments** — create an apartment (creator becomes manager) or join an existing one by its key.
- **Purchases** — enter an amount and category, tick the roommates who share it; the amount is split equally between
  the buyer and the selected roommates.
- **Balances** — each split updates per-roommate balances in Firebase Realtime Database, so everyone sees the same
  numbers live.
- **Expense history** (upstream) — list of past payments with a date filter.
- **My account** — profile name and details.

## My part (Maxim Raykher)

- Purchase screen and expense-split logic (`PurchaseActivity`, `activity_pur.xml`)
- `Payment` data model and the balance updates in Firebase
- Expense-history screen with date picker (`InfoActivity`, `InfoAdapter`, `PaymentAdapter` — upstream)
- My Account screen

## Tech

Java · Android SDK (min 16, target 30) · Firebase Authentication · Firebase Realtime Database · Material Components

## Data model (Realtime Database)

```
Users/{uid}            name, Apartment_key
Apartments/{key}       Name, Manager, roommates/{uid}
                       Payment/{id}      Uid1 (payer), amount, Reason
                       Balance/{uid}/{otherUid}   running balance between two roommates
```

## Running it

1. Open the project in Android Studio.
2. Create a Firebase project, enable E-mail/Password sign-in and Realtime Database, and replace
   `app/google-services.json` with your own config.
3. Run on an emulator or a device (Android 4.1+).
