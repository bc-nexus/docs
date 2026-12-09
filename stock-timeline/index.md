---
layout: default
lang: en
alt: /stock-timeline/de/
title: Stock Timeline – Help
description: Help for Stock Timeline, an extension for Microsoft Dynamics 365 Business Central by BC Nexus.
---

# Stock Timeline

Help for the extension for Microsoft Dynamics 365 Business Central
{: .subtitle}

Stock Timeline shows how the inventory of an item will develop over the coming days and weeks – as a
waterfall chart on a real time axis and as a list of all supply and demand events.

The difference to the standard pages: the **start balance only counts stock in bins that are really
available.** Stock in bins such as receiving, quality control, quarantine or shipping can be excluded
per location. You see earlier when an item runs short.

<div class="toc" markdown="1">
1. [Setup](#setup)
2. [Open the Stock Timeline](#open-the-stock-timeline)
3. [Reading the chart](#reading-the-chart)
4. [The event list](#the-event-list)
5. [What is included?](#what-is-included)
6. [Shortage list](#shortage-list)
7. [Permissions](#permissions)
8. [FAQ](#faq)
</div>

## Setup

Setup is done once by someone from IT or logistics with the permission set **Stock Timeline - Admin**.

1. Search (**Alt+Q**) for **Stock Timeline Setup**.
2. Under **Locations**, add all locations whose stock should count.
3. Select a location and enter bins with a special treatment under **Excluded and Highlighted Bins of
   the Selected Location**:
   - **Exclude**: the stock does **not** count as available (for example quarantine or shipping).
   - **Count and Highlight**: the stock counts in the start balance, but is shown in **yellow** in the lower
     part of the start bar (for example receiving or quality control – the goods are there, but not yet put
     away).

   This works for locations with **Bin Mandatory**; for locations without bins the stock is taken from the
   item ledger entries.
4. Optionally, under **Additional Events**, choose what counts in addition to regular documents:

| Option | Effect |
|---|---|
| Include Blanket Sales Orders | Quantities in blanket sales orders that have not been released yet count as demand. |
| Include Blanket Purchase Orders | Quantities in blanket purchase orders that are neither received nor released count as supply (on the expected receipt date). |
| Demand Forecast | The selected demand forecast counts as demand – only the part not yet covered by orders. |
| Include Planning Suggestions | Lines from the planning worksheet (new orders, changes, cancellations) are included. |

Without these options Stock Timeline only uses real documents. Released orders are never counted twice.

5. Optionally, under **Display**:

| Field | Effect |
|---|---|
| Additional Item Field | Any normal field of the Item table – also from other extensions, for example a service level. Its value is shown with its caption in the header of the timeline. |
| Hide Safety Stock | Hides the safety stock field and line. |
| Additional Availability Codeunit | A codeunit with `TableNo = Item`, for example from your own extension. The timeline then shows an action that runs this codeunit for the current item. |
| Additional Availability Action Caption | Name of that action: "Additional Availability", "Service Level" or "Allocation". |

After changing the setup, open the timeline again.

## Open the Stock Timeline

- On the **item card** or **item list** choose **Item Availability by** → **Stock Timeline**, or
- search for **Stock Timeline** and enter the item number in the header.

The header shows:

| Field | Content |
|---|---|
| Item No., Description | the selected item |
| Safety Stock Quantity, Reorder Point | from the stockkeeping unit if the timeline covers exactly one location and a stockkeeping unit exists – otherwise from the item card |
| Lead Time Calculation | same rule: stockkeeping unit or item card |
| Additional Item Field | only if selected in the setup |
| Variant Filter | only for items with variants: timeline for one or some variants; empty = all |

## Reading the chart

| Element | Meaning |
|---|---|
| **Grey bar** at the start | Available start balance on the work date, without excluded bins |
| **Yellow part** of the start bar | Part of the start balance in bins with the treatment **Count and Highlight** (also in the legend and the tooltip) |
| **Green bar** | Supply (purchase order, production order, transfer …) – inventory goes up |
| **Red bar** | Demand (sales order, component need …) – inventory goes down |
| **Bar with dashed border** on the work date | **Overdue**: all supply or demand dated in the past, combined into one bar each |
| **Dark line** | Projected inventory between the events |
| **Red area** | Inventory below zero – stock is missing here |
| **Dashed orange line** (horizontal) | Reorder point |
| **Dashed red line** (horizontal) | Safety stock |
| **Dashed purple line** (vertical), "Lead time" | Work date plus lead time. A shortage left of this line can no longer be covered by a new purchase order. |

- Several events on the same day are shown as steps next to each other.
- The time axis is true to scale: dates further apart have more space between them.
- **Hover over a bar** for date, source, document, sales order number, quantity and the inventory after it.
  On an overdue bar: number of events, period and total.
- **Click a bar** to open the document (not on overdue bars – the single documents are in the list).

### Zoom

1. **Drag across a period** in the chart with the left mouse button.
2. The chart shows only this period and the inventory axis adapts. You can zoom in again.
3. Back: **Show all** or **double-click** the chart.

The list below the chart always stays complete.

## The event list

Each line is an event; the first line is the start balance.

| Column | Content |
|---|---|
| Date | Date of the event (for overdue events the original date) |
| Description | Customer, vendor or text |
| Type | Sales, purchase, transfer, production, component, blanket order … |
| Document No. | Number of the document |
| Sales Order No. | For production orders and their components: the related sales order (from the source of the production order or via reservation/order tracking; several separated by commas) |
| Assigned User ID | User assigned to the source document – empty for planning lines and demand forecast |
| Source | Document type |
| Quantity | Supply positive, demand negative (base unit of measure) |
| Projected Inventory | Inventory after this event – **red** if negative |
| Thereof in Highlighted Bins | Start balance line only: the part in bins with the treatment Count and Highlight |

Actions: **Refresh**, **Show Document** (open the selected line), **Setup** and – if set up – the
additional availability action.

## What is included?

**Always:** purchase and sales orders including returns, transfer orders, production orders (planned,
firm planned, released) with components, assembly orders, service orders and projects – the same as
the standard page **Item Availability by Event**, but with the bin-accurate start balance.

**Only when switched on:** blanket sales orders, blanket purchase orders, demand forecast and planning
suggestions.

**Not included:** drop shipments.

## Shortage list

The shortage list shows **all demand that is not covered within the lead time** – across all items, with a
suggested date.

**Open:** search for **Shortage List**. **Calculate** creates the list again and replaces the previous
result. The list is stored until the next calculation; the column **Calculated At** shows when it was
calculated.

**What is listed?** Every demand after which the projected inventory falls below zero – from overdue
demand up to **work date + lead time** (like the lead time line of the timeline) – but only

- lines of **released sales orders** and
- **production order components** that belong to a released sales order or to no sales order at all
  (make-to-stock).

All other documents count in the inventory, but are not listed. The calculation is the same as in the
timeline (same locations, bins and options of the setup). Items with variants are checked per variant.

| Column | Content |
|---|---|
| Demand Date | Date of the demand – **red** if overdue |
| Item No., Description, Type, Document No., Sales Order No., Source | as in the timeline |
| Assigned User ID | as in the timeline |
| Demand Quantity | Quantity of the demand |
| **Shortage Quantity** | The part of the demand that is not covered |
| Next Receipt Date | Date of the next supply after the demand (document can be shown) |
| **Suggested Date** | First day from which the inventory covers this demand and does not fall below zero again until the end of the lead time – at the earliest the work date. **Empty** if the known supply within the lead time is not enough. |

**Actions:** **Show Document**, **Stock Timeline** (of the item), **Only My Lines** / **All Lines** (filter
on the assigned user), **Setup**.

**Setup, group Shortage List:**

- **Item Filter**: choose the field to set which items are checked (for example by item category or
  inventory posting group). Empty = all inventory items.
- **Shortage Period without Lead Time**: applies to items without a lead time, for example 4W. Empty = all
  future demand of these items.

### Automatic calculation

**Automatic Calculation** opens the job queue entry of the shortage list. The first time it is created:
Monday to Friday at 05:00, status **On Hold**. Check the times and set the status to **Ready** – then the
list is ready in the morning. While the job runs, the previous list stays readable; the new result
replaces it at the end.

## Permissions

| Permission set | For |
|---|---|
| Stock Timeline - User (BNX TIMELINE USER) | Everyone who views the timeline |
| Stock Timeline - Admin (BNX TIMELINE ADMIN) | Whoever maintains the setup (includes user permissions) |

Only users who work with Stock Timeline need a license.

Users also need **read permissions on the standard data** that is evaluated. The timeline only shows
what the user may see anyway:

- items, variants and stockkeeping units,
- **warehouse entries** (for the start balance),
- the documents of the standard availability calculation: purchase, sales, transfer, production,
  assembly, service and projects,
- depending on the setup, blanket orders, demand forecast and planning worksheet.

The permission set **Stock Timeline - User** is enough to calculate the shortage list. Setting up the
automatic calculation needs the usual permissions for the job queue.

Rule of thumb: whoever can already open **Item Availability by Event** usually only lacks read
permission on warehouse entries. **Show Document** also needs permission to open the document page.
The additional availability action needs execute permission on the configured codeunit – this is
handled by the extension it comes from.

## FAQ

**Why is the start balance lower than the inventory on the item card?**
Stock in excluded bins and at locations that are not set up does not count. Stock in highlighted bins
does count – it is the yellow part of the start bar.

**What does the bar with the dashed border mean?**
Documents whose date has already passed. They count from the work date, are combined in the chart and
listed individually below.

**The message "No locations are set up for the Stock Timeline." appears.**
Choose **Open setup** and add at least one location.

**The safety stock or reorder point line is missing.**
The lines only appear for values greater than zero (stockkeeping unit or item card, see above). Safety
stock may also be hidden in the setup.

**The lead time line is missing.**
No lead time calculation is maintained for the item or its stockkeeping unit.

**Which date is "today"?**
The work date (My Settings).

---

Questions or problems? Write to [support@bc-nexus.de](mailto:support@bc-nexus.de).
