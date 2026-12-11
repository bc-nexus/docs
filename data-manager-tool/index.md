---
layout: default
lang: en
alt: /data-manager-tool/de/
title: Data Manager Tool – Help
description: Help for the Data Manager Tool, an extension for Microsoft Dynamics 365 Business Central by BC Nexus.
---

# Data Manager Tool

Help for the extension for Microsoft Dynamics 365 Business Central
{: .subtitle}

With the Data Manager Tool you maintain data in **any table** of Business Central without development: filter, change
a field in all records found, delete records, insert or update data from Excel and repair migrated date formulas.

- A **preview** shows the current and the new value before anything changes.
- Every change is **logged** with the old and the new value and can be **rolled back** – deleted records can be
  restored.
- In **posted documents** only fields released by an administrator can be corrected.

The tool is meant for administrators and consultants. Search (**Alt+Q**) for **Data Manager Tool** to open it.

**Important:** direct data changes can bypass business logic. Check every change in the preview and test larger
changes in a sandbox first.

<div class="toc" markdown="1">
1. [Setup](#setup)
2. [Select a table and filter](#select-a-table-and-filter)
3. [Change a field in many records](#change-a-field-in-many-records)
4. [Delete records](#delete-records)
5. [Working with Excel](#working-with-excel)
6. [Log and rollback](#log-and-rollback)
7. [Repair date formulas](#repair-date-formulas)
8. [Correct posted documents](#correct-posted-documents)
9. [Tips and common messages](#tips-and-common-messages)
</div>

## Setup

After installation assign one of the two permission sets to the users:

| Permission set | For | Scope |
|---|---|---|
| Data Manager Tool (DMT_Permission) | users of the tool | change, delete and import data, view the log and roll back |
| Data Manager Tool Admin (DMT_ADMIN) | administrators | in addition: decide which fields of posted documents may be corrected |

The tool changes data only in tables the user is allowed to write to anyway. Give these permissions to experienced
users only.

## Select a table and filter

1. In the **Table and Field** section choose the table with the **…** button in the **Table** field.
2. In the **Field Filters** section set filters on the first five columns. The usual Business Central filter
   expressions apply, for example `10000..20000`, `<>0`, `*Ltd*` or `''` for empty values.
3. **Number of Records** shows how many records match the filters.
4. The **Record Preview** shows up to 100 records with the primary key fields and further fields of the table (up to
   20 columns).

**Reset** clears the table, the field, all filters and a loaded Excel file.

## Change a field in many records

1. Select the table and set the filters (see above).
2. In **Field to Update** choose the field that gets a new value with **…**.
3. Optionally use **Filter for the Field to Update** to select only records with a certain current value.
4. Enter the new value in **New Field Value**. An empty field clears the value.
5. The preview shows the current and the new value for every record. Check both.
6. Choose **Modify Data** and confirm the question with the number of records.

The message at the end also tells you how many records already had the value and were not changed.

**Options:**

- **Validate Fields** – runs the field validation (OnValidate) as if the value had been entered by hand. Dependent
  fields are updated as well.
- **Run Table Triggers** – runs the OnInsert, OnModify and OnDelete triggers of the table.

Without these options only the value is written. That is faster but bypasses the business logic.

## Delete records

1. Select the table and set the filters so that only the records to be deleted are found.
2. Check the number of records and the preview.
3. Choose **Delete Records** and confirm. If no filter is set, the tool asks explicitly whether really **all** records
   are to be deleted.

Deleted records are stored completely in the log and can be restored there.

## Working with Excel

**Export:** **Export to Excel** writes the filtered records to an Excel file. If a field to update is selected, the
file contains the primary key fields and this field, otherwise the columns of the preview. The file can be used
directly as a template for the import.

**Layout of the import file:**

- Format `.xlsx`, the first row contains the column headers.
- A header is the field name, the field caption or the field number, for example `No.` or `1`.
- Every primary key field of the table must be present as a column.
- At most 20 columns.

**Import:**

1. Select the table.
2. In the **Excel Import** section choose the Excel file with **…** in the **File** field. If the file has several
   sheets, choose the **Sheet**.
3. The preview shows the rows read, **Number of Records** their number.
4. Choose one of the two actions:
   - **Modify Data** updates existing records only, with the values from Excel.
   - **Insert Data from Excel** creates new records and updates existing ones.
5. At the end the tool reports how many records were inserted, updated, unchanged or not found.

The options **Validate Fields** and **Run Table Triggers** also apply to the import.

## Log and rollback

Every change is written to the **Log**, which you open with the action of the same name. For every entry you see the
time, **User ID**, **Operation** (Insert, Update, Delete), table, key of the record, field, **Old Value** and
**New Value**.

**Roll back changes:**

1. Select the entries in the log, for example with a filter on date and user.
2. Choose **Rollback** and confirm.

The tool rolls back the entries from the newest to the oldest: changed fields get their old value, inserted records
are deleted, deleted records are restored. Rolled back entries are marked **Rolled Back**.

- If a field has been changed again since the logged change, the tool tells you how many and asks before it
  overwrites these later changes.
- A deleted record cannot be restored if a record with the same key has been created in the meantime.

## Repair date formulas

After a data migration, date formulas are often stored as plain digits, for example `22` instead of `2D`. The tool
converts them into valid date formulas:

| Migrated value | Meaning | Result |
|---|---|---|
| `22` | 2 days | `2D` |
| `144` | 14 weeks | `14W` |

The last digit is the unit (2 = days, 4 = weeks), the digits before it are the number.

1. Select the table and choose the date formula field as **Field to Update**, for example *Payment Terms* → *Due Date
   Calculation*.
2. Choose **Repair Date Formulas** and confirm.
3. The tool reports how many formulas were corrected and how many were skipped. Please check skipped values by hand.

## Correct posted documents

In posted documents (shipments, invoices, credit memos, receipts, return documents – headers and lines) only fields
that an administrator has explicitly released can be changed. Records cannot be inserted or deleted there.

**Release fields** (permission set Data Manager Tool Admin):

1. Open the action **Released Fields of Posted Documents**.
2. **Load Default Fields** releases the typical correction fields, for example shipping agent, package tracking no.,
   ship-to address, date formulas and payment reference.
3. Add further fields one by one if needed.

Key fields, amount and quantity fields and fields relevant for posting, tax or the business partner cannot be
released. This way posted values stay unchanged.

## Tips and common messages

- Test large or critical changes in a sandbox first.
- Always check the number of records and the preview before running an action.
- For master data with dependent logic, switch on **Validate Fields**.
- The log does not replace a backup.

| Message | Cause and solution |
|---|---|
| Please select a table first. | Choose a table in the **Table** field. |
| The value "…" cannot be converted to type … | The new value does not match the field type, for example text in a number field. Correct the value. |
| The value "…" is longer than the … characters allowed … | Shorten the value. |
| The column header "…" does not match any field of table … | Use the field name, the field caption or the field number as header in the Excel file. |
| The Excel sheet must contain a column for every primary key field … | Add the missing key columns – easiest with **Export to Excel** as a template. |
| Field … of the posted document table … is not released for corrections. | An administrator releases the field in **Released Fields of Posted Documents**, if allowed. |

---

Questions or problems? Write to [support@bc-nexus.de](mailto:support@bc-nexus.de).
