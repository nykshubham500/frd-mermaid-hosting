# Fixed Asset Lifecycle Management
### Feature Requirement Document —  Flow Lite Fixed Assets

## 1. What This Is

An asset lifecycle tracking system. 

Every physical asset at the site — inverters, transformers, SCBs, etc — lives here as a record. The record is permanent and every change of state is logged with a reason, date, and user.


Has two parts: 
**what assets exist at this site**, and 
**what is the current and historical operational status of each one**.

---

## 2. Two Modes

The entire UI is in two modes.

| | View Mode | Edit Mode |
|---|---|---|
| Read asset data | ✓ | ✓ |
| Click row → detail panel | ✓ | ✓ |
| Edit cell values | ✗ | ✓ (double-click) |
| Change asset status | ✗ | ✓ |
| Add new row | ✗ | ✓ |
| Drag to reorder | ✗ | ✓ |
| Delete row | ✗ | ✗ (not allowed, backend wala person ) |

Mode is toggled via View/Edit buttons in the top bar. The edit mode banner is visible when editing is active.

---

## 3. Asset Lifecycle State Machine

Every asset (except Location and Vendor records) carries one lifecycle only at all times. New assets default to **Active** on creation.

![Chart 1](/Users/shubhamnayak/Downloads/charts/chart_1.png)

**Decommission.** Once set, no further status changes are permitted. The UI shows a lock message.

### Reason codes per destination state

Each transition requires a reason selected from a controlled list. These are dropdown fields.

| To State | Allowed Reasons |
|---|---|
| Planned | Procurement initiated · Awaiting commissioning · Site preparation in progress · Other |
| Active | Commissioned · Returned from maintenance · Replacement installed · Restored after fault · Other |
| Under Maintenance | Scheduled PPM · Breakdown — fault · Awaiting spare part · Inspection · Software/firmware update · Other |
| Inactive | End of life · Replaced under warranty · Replaced — capacity upgrade · Removed — damaged · Removed — theft · Awaiting replacement · Other |
| Decommissioned | End of life · Capacity decommissioned · Sold / transferred · Disposed — scrapped · Other |

---

## 4. Fields

### 4.1 Tabs

| Label | Key Fields |
|---|---|
| Location | name |
 | HT Panel | name, location↗, serial_no, oem↗, warranty_expiry |
| ICOG | name, location↗, serial_no, oem↗, warranty_expiry |
| Incomer | name, location↗, feeder_type, purpose, serial_no, oem↗ |
 | Inverter | name, location↗, type, serial_no, oem↗, commissioning_date, warranty_expiry, dc_capacity, ac_capacity, total_modules, lat/lon |
 | Inverter Transformer | name, location↗, serial_no, oem↗, warranty_expiry |
| SCB | name, inverter↗, location↗, total_strings |
| Meter | name, location↗, meter_type, substation, purpose, serial_no, oem↗ |
| Other | name, equipment_type†, location↗, qty, unit, serial_no, oem↗, commissioning_date |
| Vendors | name, type†, country, email, phone, amc_active, amc_expiry_date, notes |

----


## 5. Feature Flows

### 5.1 Adding a New Asset

![Chart 2](/Users/shubhamnayak/Downloads/charts/chart_2.png)

**Notes:**
- `lifecycle_state` and `sno` are never shown in the Add Row modal — they are system-managed.
- `ref` columns (location, inverter) render as dropdowns in the modal, not text inputs.
- `select` columns (equipment type, vendor type) show as dropdowns with fixed options.

---


![Chart 3](/Users/shubhamnayak/Downloads/charts/chart_3.png)

---

### 5.3 Asset Detail Panel

Clicking any row in View or Edit Mode opens a 640px side panel. Only one panel can be open at a time — opening the Change Log drawer closes the detail panel, and vice versa.

![Chart 4](/Users/shubhamnayak/Downloads/charts/chart_4.png)

**Change Status button** in the detail panel: visible only in Edit Mode. Hidden in View Mode.

---

### 5.4 Reference Integrity (ref columns)

![Chart 5](/Users/shubhamnayak/Downloads/charts/chart_5.png)

An empty ref example an inverter whose location was renamed is **visible but not blocked** — the user can see and fix it. It is not hidden.

---

### 5.5 Documents

Documents are attached at the asset UUID level, not at the tab or plant level.

![Chart 6](/Users/shubhamnayak/Downloads/charts/chart_6.png)

---

## 6. Validations Summary

| Field | Rule | Where Enforced |
|---|---|---|
| Name | Required on row creation | Add Row modal |
| Name | Unique within tab | Add Row modal + inline edit |
| Status transition | Only allowed transitions from `ALLOWED_TRANSITIONS` | State change modal |
| Status transition | Decommissioned → nothing | State change modal (locked) |
| Reason | Required when changing status | State change modal |
| Effective date | Required when changing status | State change modal |
| Location field | Must match a row in Location tab | Dropdown — free text not possible |
| Inverter field (SCB) | Must match a row in Inverter tab | Dropdown — free text not possible |
| Equipment type | Must be from fixed list | Dropdown — free text not possible |
| Vendor type | Must be from fixed list | Dropdown — free text not possible |
| Vendor ID | Not editable | Blocked in inline edit |
| Status | Click only opens modal in Edit Mode | Table + detail panel |

---

## 7. What Is Explicitly Out of Scope

These are not in this module. Don't build them here.

- Spare parts inventory
- Fault history
- Depreciation valuation
- Module-level tracking (string / panel level below SCB)
- Scoring / predictive analytics
- Multi-site / portfolio-level views
- Role-based who can change what

These belong in separate modules (Pulse, Assure).



---

Questions | Me | Shubham Nayak
