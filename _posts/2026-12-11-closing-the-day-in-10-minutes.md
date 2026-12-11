---
title: "Closing the day in 10 minutes: how Dhunot Bazar Cooperative left its Excel files behind"
description: "A savings and credit cooperative in Dhunat, Bogra used to spend several hours every evening re-checking Excel files before it could close the day. Here is how an Odoo module changed that."
tags: [Odoo, Accounting, Case Study, Micro Finance]
---

For a long time, the working day at Dhunot Bazar Cooperative did not end when the last collector came back. It ended when the staff finished checking the Excel files. That could take several hours.

This post is about why that happened, what we changed, and what the day looks like now. The tool is a free Odoo module I wrote, called **Micro Credit Business**. It is on the [Odoo Apps Store](https://apps.odoo.com/apps/modules/20.0/micro_credit_business).

## The cooperative

Dhunot Bazar Cooperative is a savings and credit cooperative in Dhunat, Bogra. Like most cooperatives of its kind, it lends small amounts, takes savings and runs deposit schemes, and it collects the money from members every day instead of waiting for members to come in.

## How the work was done before

Everything lived in Excel.

One file held the **customer information**: who the member is, what they borrowed, what they save. Other files held the **daily collection**. Every day, after the collectors returned, someone at the office opened the files and typed in what each member had paid: the loan instalment, the savings, and so on.

That is a reasonable way to start. Excel is free, everyone knows it, and in the first year it works fine. The trouble comes with size.

## Where it hurt

Here is what the staff ran into, in the order it usually showed up.

**1. Expenses had no proper place.**
Collections were written down because that was the daily job. Expenses were not tracked properly. Money going out of the cooperative did not have a clear, reliable record next to the money coming in. This matters more than it sounds. If you cannot see the expenses, you cannot be sure about the cash you are supposed to be holding.

**2. Nothing balanced by itself.**
Because the data sat in separate files, no single place knew the whole picture. So the staff had to create the picture themselves, every evening.

**3. The end-of-day check.**
Before they could close the day, someone had to:

- open all the Excel files,
- add up the day's collection,
- work out the loan repayments and the savings received,
- recalculate everything that had changed,
- and confirm that the **cash** and the **bank balance** were correct.

If the numbers did not agree, the search for the mistake started, across several files.

**4. The day-close report.**
Only after all of that could they prepare the report for the day. The whole routine took **several hours**, every working day.

Think about what that means in plain terms. The same people who were busy during the day spent their evening re-doing work that had, in principle, already been done once. The data was entered once, but trusted only after being calculated a second time by hand.

## What I wanted to change

When I looked at the process, the real problem was not Excel. It was that **recording** and **checking** were two separate jobs. The staff recorded in the morning and verified at night. Every hour of that verification existed only because the recording did not already add up.

So the aim was simple to say, if not to build:

> Enter each thing once, in the place where it is also an accounting entry. Then there is nothing left to re-calculate at night.

That led to one rule that shaped the whole module: **the collection sheet is the accounting document.** When the office posts a sheet, each line becomes a receipt, and each receipt becomes a real journal entry in Odoo Accounting. The loan balance, the member's savings and the DPS balance are not numbers someone types or keeps. They are read from the ledger. If the ledger is right, they are right.

## How the business actually works, and how the module follows it

I will go through a normal day and show where each step lives in the software.

**Morning: who do we visit today?**
Each loan has a schedule of due dates, made when the contract starts. A nightly job looks a few days ahead, leaves out holidays and weekends, and builds the collection sheets. A collector starts the day with a sheet that already exists, per collector, per area, per date. Nobody has to filter an Excel file to find who is due.

![The planning log: what the nightly run created and skipped (demo data)](/assets/img/bogra-planning.png)

**In the field: collect.**
The sheet can be printed. Each line has the member, the expected instalment, the expected savings and any DPS.

![A collection sheet (demo data)](/assets/img/bogra-sheet-form.png)

**Back at the office: enter once.**
The office types what was actually collected on each line. There is a fast keyboard-based list for this, so a person can work down a sheet without touching the mouse. When the sheet is posted, one receipt per line is created.

![Posted receipts (demo data)](/assets/img/bogra-receipts.png)

Each receipt splits the money into **instalment, savings, DPS and penalty**, and shows how it was applied. If a member pays more than the loan still needs, the extra goes into their savings automatically. Interest is counted principal first. If someone entered a wrong amount, the receipt is cancelled with a reversal. Nothing is deleted, so there is a trail.

**The same posting is the accounting.**
Posting a receipt creates a journal entry in the MC Cash journal. This is the step that removes the evening work. The totals the staff used to calculate by hand are now the ledger itself.

**Expenses and other entries.**
Money going out, other income, withdrawals from savings: these are recorded as entries and withdrawals, each one posting its own journal entry. This was the gap before, since expenses had no proper home. Now an expense is a record like any other, so cash and bank balances include it.

**End of day: hand over the cash.**
The collector hands the cash to the office through a *cash handover* document. It shows the expected amount, the counted amount and the difference. A difference is posted to its own account, so a shortage is visible that same day instead of weeks later.

**Close the day.**
The reports the staff used to build by hand are generated from the ledger: the daily entry report, the daily cash book, income and expense by date, and collection and distribution by date.

![Accounting setup: every account is mapped in settings (demo data)](/assets/img/bogra-settings.png)

## A few choices behind the scenes

These are small, but they are why it holds up in real use.

**Balances come from the ledger.** A loan's remaining balance is not a field someone can overwrite. If a number looks wrong, I look at the entries.

**The organisation is stamped once.** Each document saves its collector, territory and region on the day it is created, and never changes it later. If an area manager changes in March, January's records still show the January manager. That answers "who was responsible then" without any digging.

**Accounts are set in settings, not hard-coded.** The module creates its own accounts and two journals at install time, but the accounts are chosen in company settings, so a different cooperative can map them to its own chart.

**Collectors do not need accounting rights.** The posting runs through a controlled call, so a collector or office worker can post a receipt without access to the whole chart of accounts.

**The calculation is plain Python.** The split of an instalment between interest, principal and savings is a small function with its own unit tests, so if there is a rounding question I can check it in seconds.

## The result

The change is easiest to describe by looking at the same evening, before and after.

| | Before (Excel) | Now (Odoo) |
|---|---|---|
| Entering collections | Typed into daily Excel files | Entered **once** on the collection sheet |
| Customer, loan and savings data | Separate Excel files | One system, balances from the ledger |
| Expenses | Not tracked properly | Recorded as entries, included in cash and bank |
| Cash and bank check | Recalculate from all the files | Read from the books |
| Day-close report | Prepared by hand | Generated from the ledger |
| Time to close the day | Several hours | About 10 minutes |

The staff no longer enter data in one place and verify it in another. They enter it once, and when that is done, the day is already almost closed. The 10 minutes that remain are for looking at the totals and the handover, not for recalculating them.

## What it still does not do

I would rather be clear about this.

- There are **no record rules** limiting a collector to their own territory yet. Groups control what a person can *do*, but not yet which territory's records they can *see*. This is next on my list.
- It was shaped around this cooperative's way of working. Another organisation will probably want different reports and may need small changes.

## Try it

The module is free and open source (LGPL-3) and works with Odoo 20.0.

- Odoo Apps Store: <https://apps.odoo.com/apps/modules/20.0/micro_credit_business>
- Source code: <https://github.com/ruhullahil/microfinance> (branch `20.0`)

If you run a cooperative or an NGO and want to talk about your own setup, you can reach me through this site.

The lesson I take from this project is a simple one. When recording and checking are two separate jobs, the checking will eat your evening. Make the recording itself add up, and most of the checking goes away.

— Toru
