# Requirements and Use Case Document

## 1. Project Overview
The Personal Finance Control System aims to help users manage their income and expenses, providing better financial control. The system will allow transaction recording, multiple bank/investment account management, and balance visualization (both consolidated and individual). In future versions, the system will introduce "**Wallets**", where users can save money for specific goals and receive smart allocation suggestions.

## 2. General Objectives
✅ Facilitate the recording and tracking of financial transactions.
✅ Manage multiple bank and investment accounts with individual and consolidated control.
✅ Provide a clear overview of income, expenses, and balance.
✅ Future feature: Encourage savings for specific goals through Wallets with smart allocation suggestions.

## 3. Use Cases
### Use Case 1: User Registration and Login
* Description: Users can create an account and log in to manage their finances.
* Primary Actors: User.
* Main Flow:
  1. The user enters their email and password to create an account.
  2. After registration, the user logs in using their credentials.
  3. The system authenticates and provides access to the financial dashboard.
### Use Case 2: Bank Account Management
* Description: Users can add, edit, and remove bank or investment accounts.
* Primary Actors: User.
* Main Flow:
  1. The user navigates to the "Accounts" section.
  2. Adds an account with a name, type (bank or investment), and initial balance.
  3. The system allows viewing balances both individually and consolidated.
### Use Case 3: Transaction Registration
* Description: Users can record income or expenses linked to a specific account.
* Primary Actors: User.
* Main Flow:
  1. The user selects an account and clicks on "New Transaction."
  2. Enters the required details (title, amount, date, category, type: income or expense).
  3. The system saves the transaction and updates the associated account balance.
### Use Case 4: Transaction Lookup
* Description: Users can view transactions across all accounts or filter them by a specific account.
* Primary Actors: User.
* Main Flow:
  1. The user navigates to the transaction history.
  2. Applies filters such as account, date, or category.
  3. The system displays the transactions matching the applied filters.
### Use Case 5: Monthly Consolidated Report
* Description: Users can view a consolidated financial summary for all accounts or a specific account.
* Primary Actors: User.
* Main Flow:
  1. The user navigates to the "Reports" section.
  2. Selects a month and optionally a specific account.
  3. The system displays the consolidated or individual financial summary.
### Future Feature: Use Case 6 - Wallets for Financial Goals (Version 2.0+)
* Description: Users will be able to create financial wallets to save for specific goals (e.g., buying a car, traveling).
* Primary Actors: User.
* Main Flow:
  1. The user navigates to the "Wallets" section and creates a new wallet, defining a goal and financial target.
  2. The system suggests how to allocate available funds to invest in the wallet.
  3. The system allows tracking progress toward the goal.

## 4. Requirements
### Functional Requirements (MVP)
1. The system must allow user registration and authentication.
2. The system must manage multiple accounts (bank and investment).
3. The system must allow recording of income and expenses linked to specific accounts.
4. The system must display both consolidated and individual account balances.
5. The system must list transactions with filters for account, category, or date.
6. The system must generate basic financial reports (monthly and yearly).
### Non-Functional Requirements
1. The system must be accessible on both mobile and desktop devices.
2. The system must ensure security using JWT authentication.
3. The system must be scalable to support a growing number of users and accounts.
4. The system must provide responses within 2 seconds for critical operations.

## 5. Versioning Plan
### Version 1.0 (MVP)
**Core Features:**

* User registration and authentication (JWT).
* Bank and investment account management.
* Recording of transactions linked to accounts.
* Listing and filtering of transactions.
* Displaying both individual and consolidated balances.
* Basic financial reports (monthly and yearly).
### Version 2.0
**Improvements and New Features:**

* Wallets for financial goal management.
* Smart suggestions for fund allocation into wallets.
* Graphical financial reports (monthly, yearly, and per wallet).
* Data export (PDF/Excel).
### Version 3.0
**Advanced Features:**

* Integration with banking APIs to sync transactions.
* Notifications and alerts (e.g., goal achieved or spending above limit).
* Support for multiple currencies and automatic conversions.
* Integration with investment APIs for portfolio analysis.
## 6. MVP Scope
**Backend:**
✅ .NET Core REST API with Clean Architecture.
✅ Relational database (SQL Server).
✅ JWT authentication.
✅ Account management (CRUD).
✅ Transactions linked to accounts.

Frontend:
✅ React-based UI with:

User registration and login.
Account management.
Transaction registration and lookup.
Financial dashboard (individual and consolidated balances).

# Class diagram
![class diagram about FinanceControl](https://dsm01pap004files.storage.live.com/y4mr8B7lrskDW8mTGBEuw-SywRVvXBceSovx_yaB0sUifVxhDEqnHveNYeH0p6_ENChdWyBeiwPc6HaO7ktezE63XmSv45pZFJxVKZGsmOPJCM7d4YRsh6mXKbX9fFLcb4RoF8J-0awXVuRTAVrkoAxKfbLI29_imhe8FkVbF3SsdhM0KN9ET8CZ7kMNPqmMd5UMT8zVkT0dGUBdWyhAgBRNvR4IK4MaDyAVaoZ8l2fjts?encodeFailures=1&width=1911&height=629)