---
layout: default
lang: en
alt: /stock-allotment/de/
title: Stock Allotment – Help
description: Help for Stock Allotment, an extension for Microsoft Dynamics 365 Business Central by BC Nexus.
---

# Stock Allotment

Help for the extension for Microsoft Dynamics 365 Business Central
{: .subtitle}

Stock Allotment answers one question per item: **How much can I promise to a single customer today and at
every coming receipt – without leaving the regular orders of all other customers short until the next
delivery?**

For this it holds back a **protected stock**. It is based on the regular usage of the past and lasts until
the next receipt. Every customer always gets the **allotment quantity**, the size of a normal order. Whatever
is free beyond that can be sold in larger quantities.

An **express view** also shows how much more is possible if open purchase orders are switched, for example,
from sea to air freight.

| Term | Meaning |
|---|---|
| **Allotment quantity** | Quantity every customer should always get per order (field on the item) |
| **Regular usage per day** | Past sales – only entries up to the allotment quantity – divided by the days. Single large orders do not distort it. |
| **Protected stock** | Regular usage per day × days until the next receipt: this quantity stays reserved for the normal orders of all customers. |
| **Allottable per customer** | Surplus above the protected stock plus the allotment quantity, at most the free stock |
| **Express** | The same calculation, but purchase orders that can be switched arrive earlier |

<div class="toc" markdown="1">
1. [Setup](#setup)
2. [Open Stock Allotment](#open-stock-allotment)
3. [Reading the result](#reading-the-result)
4. [Events](#events)
5. [Permissions](#permissions)
6. [FAQ](#faq)
</div>

## Setup

Setup is done once by someone from IT or logistics with the permission set **Stock Allotment - Admin**.

1. Search (**Alt+Q**) for **Stock Allotment Setup**.
2. **Allotment Quantity:** leave the field empty to use the new field **Allotment Quantity** on the item card
   (below Safety Stock Quantity). If you already maintain your own item field for this (integer or decimal),
   choose it with "…".
3. **Regular Usage:**
   - **Minimum Lookback (Days)**: at least this many past days are evaluated (default 90). If the lead time
     is longer, the lead time is used.
   - **Include Consumption in Regular Usage**: if switched on, consumption by production orders counts
     besides sales.
4. **Additional Events** (optional): blanket sales orders as demand, blanket purchase orders as supply (only
   the quantity not yet released).
5. **Locations:** add all locations whose stock counts. Select a location and enter the **excluded bins**
   below (for example receiving or quality control) – their stock does not count as available.
6. **Express Rules** (optional): one line per shipment method that can be switched to express freight:

| Field | Example | Meaning |
|---|---|---|
| Standard Shipment Method | SEA | Shipment method in the purchase header that can be switched |
| Location Code, Vendor No. | empty | Rule only for this location/vendor; empty = all. The most specific rule wins. |
| Express Shipment Method | AIR | for information only |
| Switch Deadline | 10D | A purchase order can be switched if its expected receipt date is on or after work date + 10 days. |
| Express Transit Time | 5D | Express receipt = work date + 5 days. Without a transit time the rule is ignored. |

> The **Shipment Method Code** of a purchase order is on the FastTab **Invoice Details**, not under
> Shipping. If it is empty, the purchase order cannot be switched.

7. Maintain the **allotment quantity** on the items. Without it the page calculates with 0: then only the
   surplus above the protected stock is allottable.
8. Every item needs a **lead time calculation** (item card or stockkeeping unit), otherwise Stock Allotment
   stops with a message.

## Open Stock Allotment

- On the **item card** or **item list** choose **Item Availability by** → **Stock Allotment**,
- on a **sales order line** choose **Item Availability by** → **Stock Allotment**, or
- search for **Stock Allotment** and enter the item number in the header.

The header shows:

| Field | Content |
|---|---|
| Allotment Quantity | from the item (or the field selected in the setup) |
| Lead Time Calculation, End of Lead Time | from the stockkeeping unit if exactly one location is set up, otherwise from the item; end = work date + lead time |
| Regular Usage per Day, Regular Usage Based On | the daily value and what it is based on (for example "Sales of the last 90 days") |
| Available Stock | Stock on the work date at the locations set up, without excluded bins |

## Reading the result

One line for the work date and one for every receipt up to the end of the lead time.

| Column | Meaning |
|---|---|
| Date, Description | Work date or date of the receipt, with the documents |
| Receipt (Standard) | Quantity arriving on this day; on the work date the available stock plus overdue receipts |
| Protected Stock | stays reserved for the normal orders until the next receipt |
| **Allottable per Customer (Standard)** | **how much a single customer can get from this date** |
| Free in Total (Standard) | Stock without protected stock (receipts minus all open demand) |
| Receipt / Allottable per Customer / Free in Total (Express) | the same if all switchable purchase orders are switched to express |
| Without Surcharge | how much the customer gets without express surcharge. If standard does not reach the allotment quantity but express does, the allotment quantity is shown here: the company bears the express costs. |
| Additional with Surcharge | additional quantity if the customer pays the express surcharge |
| Allotment Reached | whether a customer gets at least the allotment quantity on this date in standard |

### Example

Allotment quantity 10, regular usage 1 unit per day, 20 units available today, 50 arrive in 20 days.
Until the receipt, 20 units stay reserved as protected stock (1 × 20 days). A single customer still gets
their **10** today, but not more. From the receipt in 20 days on, more is allottable.

### Actions

- **Recalculate**: calculate again with the current data.
- **Events**: see below.
- **Item Card**, **Setup**.

## Events

**Events** lists all supply and demand the calculation is based on.

| Column | Content |
|---|---|
| Original Date, Date (Standard), Date (Express) | Date of the document and the date used in the calculation; for switchable purchase orders the express date |
| Type, Description, Document No., Source, Location Code | the event and its document |
| Quantity | Supply positive, demand negative |
| Above Allotment Quantity | demand larger than the allotment quantity – counts in full |
| Switchable to Express | an express rule applies and the switch deadline is met |
| After Lead Time | the event lies after the end of the lead time and is not used |
| Shipment Method Code | for purchase orders: the shipment method of the purchase header – shows why an order can or cannot be switched |

**Show Document** opens the selected document.

## Permissions

| Permission set | For |
|---|---|
| Stock Allotment - User (BNX ALLOTMENT USER) | Everyone who views the allotment |
| Stock Allotment - Admin (BNX ALLOTMENT ADMIN) | Whoever maintains the setup (includes user permissions) |

Only users who work with Stock Allotment need a license.

Users also need **read permissions on the standard data** that is evaluated: items and stockkeeping units,
item ledger entries (for the regular usage), warehouse entries (for the start balance) and the documents of
the standard availability calculation. The **Allotment Quantity** field on the item card can be edited by
whoever may change items.

## FAQ

**Why is "Allottable per Customer" so small today although there is stock?**
Because the protected stock stays reserved for the normal orders until the next receipt. **Events** and the
column **Protected Stock** show where it comes from.

**A large order does not lower the regular usage?**
Correct: entries above the allotment quantity do not count in the regular usage. As open demand, however,
large orders count in full.

**A purchase order is not "Switchable to Express".**
Check the column **Shipment Method Code** in the events (on the purchase order it is on the FastTab
**Invoice Details**), whether a matching express rule exists and whether the expected receipt date is far
enough in the future (switch deadline).

**The message "Item … has no lead time calculation" appears.**
Enter a lead time calculation on the item or stockkeeping unit, for example 30D.

**The message "No locations are set up for Stock Allotment." appears.**
Open **Stock Allotment Setup** and add at least one location.

**The item has no sales history yet.**
Then the regular usage is taken from the reorder point divided by the lead time ("Reorder point / lead time
(no sales history)"). Without a reorder point the regular usage is 0 and no protected stock is held back.

**Which date is "today"?**
The work date (My Settings).

**What is not included yet?**
Variants are calculated together (no variant filter). The inbound warehouse handling time is not yet added
to the express date.

---

Questions or problems? Write to [support@bc-nexus.de](mailto:support@bc-nexus.de).
