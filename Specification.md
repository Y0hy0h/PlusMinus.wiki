_This spec is __not__ complete. It describes the minimal viable app, an expense tracker. It follows [Joel on Software's introduction to functional specs](https://www.joelonsoftware.com/2000/10/02/painless-functional-specifications-part-1-why-bother/)._

# Overview
PlusMinus is an expense tracker that lets you log all your expenses.

# Scenarios
## Peter
Peter is a cosmology student on a tight budget. He tries to limit his shopping to spaghetti and tomato sauce, but he often finds himself grabbing Oreos, Kinder and other chocolatey sweets. Because of these impulsive purchases, Peter needs to know on any given day, if he will be able to take a shower, since he has to cut money from the water bill to pay his rent.

Whenever he buys something, spaghetti or Oreo alike, Peter enters the amount he spent into PlusMinus. He doesn't care about categories, he just wants to quickly track how much money he has left. Every morning he checks whether he has enough money left to shower, based on the monthly sum shown in PlusMinus.

## Vanessa

# Features
- Tracking
  - Expenses
  - Debts

# Screens
## Input
The input screens contains fields for
- amount
- date
- description

The amount input is automatically focused and a specialized input is shown on mobile, to prevent the user's brain from thinking too much about spending money. The date is automatically pre-filled with the current day. The description is optional and meant as a memory aid to the user, so that he can later remember what the 123.45€ expense was for.

## List
All the expenses are listed in chronological order, the most recent one first. The entries are grouped by month, summing up the monthly amount.