---
title: Company Files
summary: How a company is stored, opened, closed and moved — and what Ledgerik checks before it opens one.
layout: manual
menu: {manual: {weight: 20}}
---

Every company Ledgerik keeps is one file on your disk. That file is the entire book: accounts, journals, invoices, expenses and settings.

## One File, One Company

A company file ends in `.acw`. It holds a SQLite database.

The file stays in the folder you chose. Ledgerik does not copy it anywhere else.

- **The file is portable.** Copy it to another disk or another computer while Ledgerik has it closed: the copy is an independent company, and Ledgerik opens it there with every entry intact.
- **Your working copy is that one file.** Ledgerik sends it to no server and syncs it with nothing. If you delete it, the books are gone — unless a backup exists. Ledgerik takes automatic snapshots while a company is open, and [Company Data](/ledgerik/manual/company-data/) explains them.

## Creating a File

**File ▸ New** asks for a name, then for a folder. It creates `<name>.acw` in that folder.

If a file with that name is already there, Ledgerik refuses. It does not overwrite.

[Getting Started](/ledgerik/manual/getting-started/) walks through both steps and the naming rules.

## Opening a File

**File ▸ Open** shows a file picker titled **Open company file**. The picker is filtered to `.acw`. Choose the file and Ledgerik loads it. The company name then appears in the window header.

If the file cannot be opened, Ledgerik says why.

- **The file is gone** — the path is no longer valid. The file was probably moved or deleted.
- **The file cannot be trusted** — it exists, but it fails the checks below, so it is refused. The next section explains them.

## What a Refused File Means

A company file can arrive from a colleague, a backup, a synced folder or anywhere else, so Ledgerik checks it before the rest of the application sees it.

The check reads the file and does not modify it. The file must pass four tests.

- It must be a readable SQLite database.
- Its schema version must be one this build can handle. A file written by a **newer** version of Ledgerik is refused. A file written by an **older** version is accepted, and the application upgrades it when it opens.
- It must contain the tables every company file carries.
- It must contain nothing except tables and indexes. Ledgerik writes only tables and indexes. A stored trigger, view or virtual table runs its own SQL inside the application. So the file is refused.

Two things follow from the second test.

- **Opening an older file changes it.** The upgrade rewrites the schema, and it can change the way stored amounts are kept. Back the file up before you open it, if it came from elsewhere.
- **Do not open a company file with an older Ledgerik.** A newer file is refused, and downgrading the application does not help.

## Closing a File

**File ▸ Close** closes every open window and releases the company.

The file on disk is not touched. Closing is not a save: entries are written as you make them.

Ledgerik keeps no recent-files list and does not remember which company you had open: after a restart it starts with no company.

## One Company at a Time

To work on another company, close the current one and open the other. Ledgerik closes the open windows first.

Do not open two copies of the same file on two machines: they drift apart, because the copies do not know about each other. If you need the same company in two places, restore it from a backup instead of merging by hand.

## Moving, Copying and Renaming

- **Close Ledgerik first.** The application keeps the file open while a company is loaded.
- **Renaming is fine.** Reopen the renamed file afterwards. Nothing inside the file stores its own name.

## Editing the File With Another Tool

Do not change a company file with an SQLite browser, a script or any other tool. Four things go wrong.

- **The file can stop opening.** A file that carries anything but tables and indexes is not a valid company file and is refused. One trigger or view added by a tool is enough, even when the data itself is right.
- **Amounts are stored as whole numbers.** Each money value is held as an integer of 10⁻⁸ units, so writing `12.34` into an amount column stores a different figure, and the application then reports that figure without complaint.
- **The edit leaves no trace.** Ledgerik writes its audit entries as you work through the app. An edit from outside records nothing, and leaves a posted entry changed in place — which the application never does.
- **The books can stop balancing.** Ledgerik refuses to save a journal whose lines do not total zero, and nothing re-checks that total afterwards. A changed amount leaves the entry out of balance, and the trial balance stops agreeing at the foot — see [Financial statements](/ledgerik/manual/reports/financial-statements/).

Correct a figure in the application instead: void the entry and post the correction — see [Journal Entries](/ledgerik/manual/journal-entries/). If you mean to inspect a file anyway, close Ledgerik first, because a database takes one writer at a time, and take a backup — see [Company Data](/ledgerik/manual/company-data/).
