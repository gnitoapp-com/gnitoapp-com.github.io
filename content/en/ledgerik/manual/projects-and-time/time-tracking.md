---
title: Time tracking
summary: Timing work, and turning recorded hours into an invoice.
layout: manual
---

**Time Tracking ▸ Time Tracker** records hours as you work and prepares them for billing.

## The Timer

Type what you are working on in **What are you working on?**, choose a client, mark the entry **Billable** if you intend to charge for it, and press **Start Timer**. **Stop Timer** ends it, and the entry is saved with its duration.

One timer runs at a time.

## Logging Time by Hand

**Log Time** opens a form in the Time Tracker window. Fill in:

- **Client (optional)** and **Project (optional)**
- **Hours** — greater than zero.
- **Rate** — the hourly rate in the base currency. Zero is allowed.
- **Description**
- **Billable** — on by default.

Choose **Save**. Ledgerik reports that the time entry was logged, closes the form, and adds the entry to **All Entries** and, when **Billable** is on, to **Unbilled**.

## The Two Lists

**All Entries** shows everything recorded: the date, the description — or *No description* when it was left empty — and the hours.

**Unbilled** shows only the billable entries that have not been invoiced yet. If there is nothing to show, it says so.

## Turning Hours Into an Invoice

Select the unbilled entries you want to bill and choose **New Invoice**. The invoice editor opens with one line per entry:

- the description as the line description,
- the hours as the quantity,
- the client, taken from the first entry you selected.

Nothing is saved until you save the invoice. Edit the lines, add the rest of the invoice, and save it as you would any other — see [Invoicing](/ledgerik/manual/invoices-and-sales/).

## Two Things to Know Before You Bill

**A timer entry is recorded without a rate.** Starting the timer stores zero, so invoice lines made from timer entries arrive with the hours filled in and the rate at zero; type the rates before saving. An entry logged with **Log Time** carries the **Rate** you enter, and that rate is copied to its invoice line.

**Entries are not marked as invoiced.** After you create an invoice from them, the entries remain in the Unbilled list. Check the invoices you have raised before billing the same hours twice; the tracker will not stop you.

## What Time Tracking Does Not Do

- It does not set a default hourly rate, per client or per project.
- It does not invoice anything on its own, and it does not post to the books: only the invoice does that, when you finalize it.
- It does not stop a running timer when you close the window.

## Where It Connects

- A time entry can name a **project**, which is how hours reach that project's budget report — see [Projects & Time](/ledgerik/manual/projects-and-time/).
- The invoice you create posts like any other: receivables, income and tax, on finalize.
