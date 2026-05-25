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

```mermaid
stateDiagram-v2
    [*] --> Planned : Asset procured, not yet live
    Planned --> Active : Commissioned
    Planned --> Decommissioned : Cancelled / never installed

    Active --> UnderMaintenance : Fault / scheduled PPM
    Active --> Inactive : Replaced / end of life
    Active --> Decommissioned : Permanently retired

    UnderMaintenance --> Active : Repaired / returned to service
    UnderMaintenance --> Inactive : Repair abandoned
    UnderMaintenance --> Decommissioned : Write-off during maintenance

    Inactive --> Active : Reinstated
    Inactive --> Decommissioned : Final retirement

    Decommissioned --> [*] : Dead
```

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

```mermaid
flowchart TD
    A[User clicks + Add Row\nEdit Mode only] --> B[Modal opens\nFields from tab schema]
    B --> C{Name field\nfilled?}
    C -- No --> D[Block submit: Name is required]
    C -- Yes --> E{Name already\nexists in tab?}
    E -- Yes --> F[Block submit: Name already exists]
    E -- No --> G[Create row\nuuid assigned\nlifecycle state = active]
    G --> H[Log commissioning event\nto asset timeline]
    G --> I[Log to global change log]
    G --> J[Close modal\nTable re-renders]
```

**Notes:**
- `lifecycle_state` and `sno` are never shown in the Add Row modal — they are system-managed.
- `ref` columns (location, inverter) render as dropdowns in the modal, not text inputs.
- `select` columns (equipment type, vendor type) show as dropdowns with fixed options.

---


```mermaid
flowchart TD
    A["User clicks Change Status<br/>(Edit Mode only)"] --> B["Read current state"]
    B --> C{Decommissioned?}
    C -- Yes --> D["🔒 Terminal state<br/>No transitions allowed"]
    C -- No --> E["Show allowed next states"]
    E --> F["User selects new state"]
    F --> G["Reason dropdown populates<br/>based on selected state"]
    G --> H["User picks reason + effective date<br/>notes optional"]
    H --> I{Reason & date filled?}
    I -- No --> J["Block — show error"]
    I -- Yes --> K["Apply new state to row"]
    K --> L{Location asset going<br/>Inactive or Decommissioned?}
    L -- Yes --> M["Count active equipment<br/>still under this location"]
    M --> N{Any active<br/>children?}
    N -- Yes --> O["⚠ Warning toast<br/>N assets still reference this location"]
    N -- No --> P["✓ Success"]
    L -- No --> P
    K --> Q["Log to asset timeline"]
    K --> R["Log to global change log"]
    K --> S["Close modal · Re-render"]
```

---

### 5.3 Asset Detail Panel

Clicking any row in View or Edit Mode opens a 640px side panel. Only one panel can be open at a time — opening the Change Log drawer closes the detail panel, and vice versa.

```mermaid
graph TD
    A[Row click\nview or edit mode] --> B[openAssetDetail\nuuid lookup]
    B --> C[Detail Panel slides in]
    C --> D{Active tab}
    D --> E[Attributes\nAll fields rendered by type\nUUID shown at bottom]
    D --> F[Timeline\nLifecycle events newest-first\nCommissioned · State changes · Doc uploads · Edits]
    D --> G[Documents\nFiles attached to this asset UUID\nUpload zone + doc cards]
    D --> H[Related\nLive graph traversal]

    H --> H1{Tab type}
    H1 -- Inverter --> H2[Parent location\nOEM vendor\nSCBs under this inverter]
    H1 -- Location --> H3[All equipment\nacross all tabs\nreferencing this location]
    H1 -- Vendor --> H4[All equipment\nsupplied by this vendor\ngrouped by tab]
    H1 -- Other --> H5[Parent location\nOEM vendor]
```

**Change Status button** in the detail panel: visible only in Edit Mode. Hidden in View Mode.

---

### 5.4 Reference Integrity (ref columns)

```mermaid
flowchart LR
    A[Cell with type:ref\ne.g. location, inverter_name] --> B{Value exists in\nrefTab rows?}
    B -- Yes --> C[Render normally\nwith link arrow icon]
    B -- No --> D[Render ⚠ orphan warning\nin red with alert icon]
    B -- Empty --> E[Show —]

    F[Edit mode\ndouble-click ref cell] --> G[Show dropdown\nof current refTab values]
    G --> H[User selects valid value]
    H --> I[Save to row\nLog to change log + timeline]
```

An empty ref example an inverter whose location was renamed is **visible but not blocked** — the user can see and fix it. It is not hidden.

---

### 5.5 Documents

Documents are attached at the asset UUID level, not at the tab or plant level.

```mermaid
flowchart TD
    A[User opens Documents tab\nin detail panel] --> B{Drag file onto zone\nor click to upload}
    B --> C[Select category from\ncontrolled list]
    C --> D[Categories: Datasheet · FAT/SAT Certificate\nWarranty · AMC Contract\nDrawing · Inspection Report · Other]
    D --> E[Document stored against asset UUID\nFilename · Category · Size · Uploader · Date]
    E --> F[Doc upload logged\nto asset timeline]
    F --> G[Doc card appears\nin document list]
    G --> H{Delete doc?}
    H -- Yes --> I[Confirmation required\nRemoved from asset\nTimeline not altered]
```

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
