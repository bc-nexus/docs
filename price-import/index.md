---
layout: default
lang: en
alt: /price-import/de/
title: Price Import – Help
description: Help for Price Import, an extension for Microsoft Dynamics 365 Business Central by BC Nexus.
---

# Price Import

Help for the extension for Microsoft Dynamics 365 Business Central
{: .subtitle}

Price Import loads vendor price lists and new sales prices from **Excel or CSV files** into the price lists of
Business Central – **check first, see what changes, then apply, and undo if needed.**

- Every line is checked before anything changes.
- A preview shows new, replaced, updated and unchanged prices with the deviation in percent.
- Existing prices are **ended the day before** the new starting date instead of being overwritten – the price history
  stays.
- Every change is logged with the old values; a whole import can be undone.

**Prerequisite:** the new pricing experience with price lists. In **Feature Management**, the feature
*Feature Update: New sales pricing experience* must be on.

<div class="toc" markdown="1">
1. [Quick start with the samples](#quick-start-with-the-samples)
2. [Import templates](#import-templates)
3. [Running an import](#running-an-import)
4. [Check and preview](#check-and-preview)
5. [Apply](#apply)
6. [Log and undo](#log-and-undo)
7. [Permissions](#permissions)
8. [FAQ](#faq)
</div>

## Quick start with the samples

1. Search (**Alt+Q**) for **Price Import Templates** and choose **Create Sample Templates**. Three templates are
   created:
   - **SAMPLE-SALES** – sales prices for all customers, quantity tiers in rows,
   - **SAMPLE-GROUP** – prices for a customer price group, tiers in columns,
   - **SAMPLE-PURCH** – purchase prices per vendor with line discount.
2. Open a template and choose **Download Sample File**. You get an Excel file with the first items of your company
   that matches the template.
3. Choose **New Import** on the template and continue with [Running an import](#running-an-import).

## Import templates

A template describes the file and where the prices go. Set it up once per file layout (for example per vendor).

| Group | Field | Meaning |
|---|---|---|
| General | Price Type | Sale or Purchase |
| | Target | **Fixed Price List** (all lines into one price list) or **Price List per Row** (the price list is found or created per assign-to) |
| | Price List Code | the fixed price list |
| | Assign-to Type | All Customers, Customer, Customer Price Group, All Vendors, Vendor |
| | New Price List Nos. | number series for price lists created by the import (empty = from the setup) |
| | Activate New Lines | new lines in active price lists are active at once; otherwise they are drafts until you verify them |
| | Prices Include VAT | must match the price list |
| Items | Item Identification | Item No., Item Reference or Vendor Item No. |
| | Item Category Filter | only items of these categories |
| File | File Type, Sheet Name, Header Row No., First Data Row No. | layout of the file |
| | CSV Field Separator, CSV Code Page | for CSV files |
| | Decimal Separator, Date Order | how numbers and dates written as text are read |
| | Tier Format | **Long** (one row per tier) or **Wide** (quantity 1 / price 1 … in columns) |
| | Default Currency Code, Default Unit of Measure | used when the file has no value |
| Checks | Allow Zero Price | a price of 0 is an error unless allowed |
| | Warning at Deviation % | larger deviations from the current price are flagged |

**Columns:** for every value (Item, Variant Code, Unit of Measure Code, Minimum Quantity, Price, Line Discount %,
Currency Code, Starting Date, Ending Date, Assign-to No., Description, Tier Quantity, Tier Price) enter the **column
header** or the **column letter**. Values that are not in the file are taken from the defaults or the existing price.

## Running an import

1. Search for **Price Imports** and choose **New** (or **New Import** on a template).
2. Choose the **Template Code**. Optionally set **Default Starting Date** and **Default Ending Date** – they apply to
   prices without dates in the file.
3. Choose **Upload and Read File** and select the file. For Excel files with several sheets you choose the sheet.
   **Read File Again** reads the same file again, for example after changing the defaults.

## Check and preview

Choose **Check**. Every line gets a **Status** (OK, Warning, Error), a **Message** and an **Action**:

| Action | Meaning |
|---|---|
| New | no price exists yet for this item, unit, minimum quantity and assign-to |
| Replace (end old price) | the current price ends the day before the new starting date, a new line is added |
| Update (same starting date) | a price with the same starting date exists and is changed |
| Unchanged | the price is the same – nothing happens |
| Skip | the line is excluded |

Lines with **errors** keep the action they would have, but are not applied.

The **Summary** shows the number of lines, new, changed and unchanged prices, price increases and decreases, large
deviations, warnings, errors and **New Price Lists**. In the lines you see **Old Price**, **New Price** and
**Deviation %**.

Correct lines directly or set **Excluded**; **Exclude Lines with Errors** excludes all lines with errors at once.

Typical checks: item not found or blocked, unknown unit of measure or currency, dates, prices below 0, discounts
outside 0–100, assign-to that does not fit the price type, duplicates in the file, and **ambiguous numbers** such as
"1.990" without a decimal separator.

## Apply

Choose **Apply**. A confirmation shows the numbers again. Everything is applied in **one transaction**:

- existing prices get an ending date one day before the new starting date – nothing is deleted,
- new lines are added; missing price lists are created,
- values that are not in the file (for example the line discount) are kept from the current price.

New lines in **active** price lists are drafts unless the template activates them. After applying you are asked to
verify them right away; later you can use **Verify Price Lists** on the import (standard function *Verify Lines* for
every price list of the import). Price lists created by the import are drafts – activate them in the price list.

## Log and undo

**Log** (under *Related*) shows every change: line inserted, ending date set, line updated, price list created – with
the old and new values.

**Undo** sets the import back: inserted lines are deleted, ending dates and prices are reset, empty price lists
created by the import are deleted.

- Lines that were **changed after the import** (for example by hand) are left untouched; the log shows why. You are
  asked whether the rest should be undone.
- Deleting active lines requires *Allow Editing Active Price* in the price setup – otherwise the log shows a message.

## Permissions

| Permission set | For |
|---|---|
| Price Import - User (BNX PRICE IMP. USER) | everyone who imports prices with existing templates |
| Price Import - Admin (BNX PRICE IMP. ADMIN) | whoever sets up templates (includes user permissions) |

Users also need the **standard permissions to edit price lists**, for example *D365 SALES PRICE, EDIT* or
*D365 PURCH PRICE, EDIT*. Only users who work with Price Import need a license.

## FAQ

**The check reports "Assign-to No. is missing".**
The template assigns prices to customers, customer price groups or vendors, but the line has no value in the
Assign-to No. column.

**Why is "1.990" an error?**
Without a decimal separator it could be 1,990 or 1.99. Set the **Decimal Separator** in the template or use real
number cells in Excel.

**Why are the new prices not active?**
New lines in active price lists are drafts (like in the standard). Choose **Verify Price Lists** on the import or
*Verify Lines* in the price list.

**Can I import into a price list without "Allow Updating Defaults"?**
Yes, with a fixed price list – but then the starting date, ending date and currency of the lines must match the
price list header.

**What about large files?**
Price Import works in the foreground. Very large files (tens of thousands of lines) take a while.

---

Questions or problems? Write to [support@bc-nexus.de](mailto:support@bc-nexus.de).
