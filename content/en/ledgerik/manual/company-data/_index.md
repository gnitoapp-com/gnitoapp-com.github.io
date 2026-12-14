---
title: Company Data
summary: Backups, the encrypted copy you carry, restoring it, and importing CSV data.
layout: manual
menu: {manual: {weight: 120}}
---

**Company Data** holds three entries. **Backups** takes and restores copies of the company file, and carries the encrypted export that includes the receipts. **Period Copy** writes a second file holding one span of years. **Import Data** brings CSV rows in.

## Automatic Snapshots

Ledgerik snapshots the company file by itself, at three moments:

- **when a company file opens**;
- **every 15 minutes** while it is open;
- **once more when the file is closed**.

Each snapshot is a full copy of the company file, written with SQLite's own consistent-copy operation, so a snapshot is never half-written. They live in the application's support folder, one folder per machine, not beside the company file.

## How Many Are Kept

Retention is per company file:

- **Today** — the newest **5** snapshots of that file.
- **Every earlier day** — that file's newest snapshot for that day.

Older snapshots beyond that are removed as new ones arrive. A snapshot taken before a restore counts as an ordinary snapshot of its file, so it follows the same rule.

## Taking One by Hand and Restoring

**Backup Now** takes a snapshot immediately. It cannot be taken with no company file open.

The list shows snapshots from every company file kept on this computer. A restore offers one of two operations, and they are not interchangeable:

- **Replace the open company file** — offered only for a snapshot of the file you have open. It validates the snapshot, takes a safety snapshot of what is open now, closes it, copies the snapshot over it, and reopens. Ledgerik reports that the company file was restored from a backup. The safety snapshot counts as an ordinary snapshot of the file for retention, so a later prune can remove it.
- **Restore as a new file** — writes the snapshot to a path you choose and opens it, leaving the current company alone. Ledgerik reports that the restored file was opened.

A snapshot that is not of the open company file offers only **Restore as a new file**. When another company file is open, the dialog says why. That includes a snapshot taken before the open file was renamed.

Before a snapshot is opened, it is validated exactly like a company file opened from disk. It must be readable SQLite, at a schema version this build understands, with its tables present and nothing but tables and indexes inside — see [Company Files](/ledgerik/manual/company-files/).

**Delete** asks first and removes a snapshot for good.

## The Encrypted Export and Import

**Export Encrypted** writes one `.acwz` file containing the company file **and every receipt attachment**, encrypted with a passphrase.

Two things about that passphrase:

- **It cannot be recovered.** The window says so on export and on import. Lose it and the file is unreadable, by anyone.
- **It must be at least 12 characters**, and the two entries must match.

This is the copy to move a company to another machine, or to another operating system. The container is a plain byte format with no platform in it, and the database inside is portable SQLite. **Import Encrypted** restores it, writing the receipts back into the company's receipts folder, and reports that the company file was restored with its attachments.

Snapshots are not portable in the same sense: they hold the company file only, no receipts.

## Period Copy

**Period Copy** writes a second company file containing one span of years from the live books, with opening balances carried in so its trial balance and balance sheet agree with the live file's for every date in the span. The live file is untouched, and the audit log never travels.

It is not a backup: a backup is for restoring, a period copy is for handing a span to an accountant, a buyer or another machine — see [Period Copy](/ledgerik/manual/company-data/period-copy/).

## Import Data

**Import Data** reads a CSV file into one of four things: the **Chart of Accounts**, **Contacts**, **Invoices** or **Journal Entries**.

Pick what you are importing, then **Choose CSV File**. The window names the columns it expects — **Expected columns: …** — before you commit, then shows a preview with its row count.

Running it reports three numbers: **Imported**, **Skipped** and **Errors**, with a line per bad row — `Row 12: …`. Nothing is silently dropped.

Two things worth knowing: imported invoices arrive as **drafts**, so they still need finalizing to post; and imported journals are created as entries, which means they are immutable from the moment they land.

## Where the Copies Actually Are

No copy of a company, a snapshot or an encrypted export is synced anywhere: nothing leaves this computer unless you move it. Backups, restoring and the encrypted **import** are free on every plan. Only two things here are **Pro**: the encrypted **export**, and the CSV **import** — see [Licensing](/ledgerik/manual/licensing/).
