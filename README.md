# OpenCallFlow 📞

OpenCallFlow is a lightweight, zero-dependency, browser-based call flow assistant built for SMB virtual retail sales and customer service teams. It gives agents dynamic conversational scripts, conditional bundle routing, objection-handling "panic buttons," a pluggable side-by-side Toolbox (with Call Notes, CRM wrap-up copy, a focused Sales Calculator, and a Customer Discovery Checklist), and QA call history—without requiring a backend server or database.

## Version 2.0.0

OpenCallFlow ships two primary self-contained tools alongside optional sidecar directories for multi-flow hosting:

- **[index.html](index.html)** — Agent Assistant (runs 100% standalone as a single self-contained HTML file offline, or automatically unlocks multi-flow & Toolbox sidecars when hosted alongside `flows/` and `tools/`).
- **[configurator.html](configurator.html)** — Visual Flow Configurator with Flow Variables, Switch Nodes, spacious Button & Switch Case Modal editors, Flow Health Validator, Interactive Dry-Run Simulator, Undo/Redo, and `manifest.json` generator.
- **`agent.html` & `manager.htm`** — Retained v1.0.0 legacy files (untouched for backward reference).

> **Note:** Bundled sample flows and pre-tax pricing estimates are illustrative only. Review and replace all scripts, pricing, promotions, refund terms, and disclosures with organization-approved material before operational use.

---

## Core Capabilities

### 1. Flow Variables, Switch Nodes & Live Placeholders (Schema v3)
- **Button-Driven Flow Variables:** Declare `boolean`, `text`, `number`, or `select` variables. Any response button can update any number of variables on click (`set`, `toggle`, `add`, `subtract`, `clear`).
- **Switch Nodes (`type: "switch"`):** Automatically evaluate ordered conditional cases (`ALL`/`ANY` match modes across 11 operators) and route to the first matching branch or `Default (Else)`—ideal for multi-product retail bundles (e.g., selling Internet first, then automatically bringing back the Phone pitch if the customer selected a bundle).
- **Subtle Routing Pills & Deterministic Backtracking:** Switch transitions show a subtle inline routing pill (`⑂ Switch → Branch`). Clicking a different button on an earlier card cleanly rolls back variable state and prunes downstream cards and pills.
- **Script Placeholders:** Use `{{varName}}` or `{{varName | fallback}}` inside scripts, alerts, notes, and checklists.
- **Backward Compatibility:** Both `index.html` and `configurator.html` accept legacy `schemaVersion: 2` JSON configs and automatically normalize them.

### 2. Standalone Single-File Mode vs. Sidecar Multi-Flow Hosting (`flows/`)
- **Single-File Portability:** Share `index.html` alone (via email, chat, or desktop `file://`). With no sidecar files present, it makes zero network requests and drops directly into `step_1` of the embedded flow.
- **Automatic Sidecar Discovery (HTTP/HTTPS):** Host `index.html` alongside a `flows/` folder containing `flows/manifest.json` (and optional `flows/shared-resources.json` for organization-wide `theme` and `panicButtons`).
  - When `manifest.json` provides flows, the built-in embedded flow is hidden by default (set `"includeEmbeddedFlow": true` to include it).
  - When multiple flows are available, **initial page load** and **🔄 New Call** both open a searchable **Flow Picker** with category badges, `1`–`9` keyboard shortcuts, and a quick **↺ Restart** shortcut for the last used flow.
- **Offline Local Flow Library (`file://`):** Coworkers without a web server can open **⚙️ Flows & Config** from the compact sidebar footer to drag-and-drop `.json` flow files, preview & validate configs before loading, export individual flows, or live-edit JSON in the **Hotfix JSON** tab.

### 3. Agent Toolbox Split-Pane & Sidecar Utilities (`tools/`)
- Click **🧰 Toolbox** (or press `Alt+T`) to open a resizable right-hand split pane (full-width overlay on narrow screens).
- **📝 Call Notes & CRM Wrap-Up (Always Built-In):** Capture a call Disposition, PCI-safe freeform notes, and click **📋 Copy CRM Summary** for a formatted wrap-up note (flow name, duration, disposition, key variables, confirmed disclosures, call path, and notes).
- **🧮 Sales Calculator (`tools/sales-scratchpad.html`):** Lean sidebar-native pre-tax quote comparator with a sticky Comparison Scorecard (Current vs. Proposed monthly, upfront Today cost, rebates, and Monthly/Annual savings), segmented `Current` / `Proposed` / `Summary` tabs (automatically expanding to a 2-column layout when opened standalone), and a Quote Notes scratchpad.
- **🔍 Discovery Checklist (`tools/discovery-checklist.html`):** Dedicated customer discovery tool for discount segments (First Responder, Military/Vet, 55+ Senior, College Student), household Wi-Fi users, Wi-Fi activities, an 8-category connected device audit with live total, and Discovery Notes.
- Both sidecar tools are registered via `flows/manifest.json` (`tools` array) or loadable offline via **+ Local Tool** (`srcdoc`), inherit OpenCallFlow's active light/dark mode and theme palette tokens, and silently reset on **🔄 New Call**.

### 4. Call Center Ergonomics & QA
- **Live Call Timer (AHT):** Displays active handle time (`MM:SS`) in the header with optional soft warning thresholds (`flowMeta.targetHandleMinutes`) and logs `durationSeconds` per call.
- **Per-Step Compliance Checklists:** Optional `checklist` items on steps (`required: true/false`) lock primary progression buttons until required disclosures are checked while keeping escape/end-call paths clickable.
- **Sidebar Controls & Shortcuts:** Filter Panic Buttons by `All` / `Responses` / `References`, copy response/reference text in one click, collapse the sidebar (`☰`) for smaller laptop screens, and use keyboard shortcuts (`/` search, `1`–`9` active card buttons or flow picker, `Alt+T` Toolbox, `Alt+N` New Call, `Esc` close modal).
- **Call History KPIs & CSV Export:** Review Shift KPIs (Calls Logged, Avg Handle Time, Closed/Resolved, Top Disposition), switch hops, final variables, and notes, and export logs to **CSV** or **JSON**.

### 5. Flow Configurator QA & Power Tools (`configurator.html`)
- **Spacious Modal Editors:** Compact inspector cards for Response Buttons and Switch Cases open roomy modals with live button previews, unlimited variable updates/conditions, and inline **`+ New Variable`** creation.
- **Flow Health Validator:** Live status badge (`✓ Healthy` / `⚠ Warnings` / `✕ Issues`) flagging unreachable nodes, dead-end steps, switch cycles, broken targets, and undeclared variable references.
- **Interactive Dry-Run Simulator (`▶ Test Flow`):** Test steps, variable updates, switch branches, and `{{varName}}` interpolation directly inside the configurator with live editable variables.
- **Power-User Editing & Sidecar Helpers:** Start quickly from built-in **＋ New Flow** starter templates (Blank, Retail Bundle Sales, Customer Support & Returns), **⧉ Duplicate Step/Switch**, **↩ Undo/Redo** (`Ctrl+Z` / `Ctrl+Y`), card-based **⇄ Import / Export** with drag-and-drop pre-import validation, **⬇ Export Shared Resources (`shared-resources.json`)**, and a loadable **`flows/manifest.json` Builder**.

---

## Sidecar Directory Structure (Optional)

```text
OpenCallFlow/
├── index.html                    # Agent Assistant (works standalone if folders below are omitted)
├── configurator.html             # Visual Flow Configurator
├── flows/                        # Optional sidecar multi-flow directory
│   ├── manifest.json             # Declares flows, optional sharedResources & toolbox tools
│   ├── shared-resources.json     # Optional shared theme & panicButtons
│   ├── retail-bundle-sales.json
│   └── order-support-returns.json
└── tools/                        # Optional sidecar Toolbox utilities
    ├── sales-scratchpad.html     # OpenCallFlow-themed Sales Calculator (pre-tax quote comparator)
    └── discovery-checklist.html  # OpenCallFlow-themed Customer Discovery Checklist
```

### Local Hosting Quick Start

To test multi-flow discovery and the sidecar Toolbox utilities locally:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/index.html` (Agent Assistant) or `http://localhost:8000/configurator.html` (Flow Configurator).

---

## Configuration Reference (Schema v3)

Step scripts, alerts, notes, and panic-button content support Markdown (`**bold**`, `*italic*`, `++underline++`, `~~strikethrough~~`, lists, blockquotes, code, tables, and safe links) plus `{{varName}}` / `{{varName | fallback}}` variable placeholders.

Flow steps support alert types (`warning`, `stop`, `info`, `success`) and button styles (`btn-primary`, `btn-secondary`, `btn-success`, `btn-danger`, `btn-warning`, `btn-outline`).

Example button with variable updates and switch node:

```json
{
  "id": "discoverNeeds",
  "type": "step",
  "title": "Discover Needs",
  "badge": "DISCOVERY",
  "script": "\"Are you looking for Internet, Phone, or a Bundle today?\"",
  "checklist": [
    { "id": "chk_rec", "text": "Confirmed call recording disclosure", "required": true }
  ],
  "buttons": [
    {
      "label": "Wants Internet + Phone Bundle",
      "target": "pitchInternet",
      "style": "btn-success",
      "setVariables": [
        { "var": "wantsInternet", "op": "set", "value": true },
        { "var": "wantsPhone", "op": "set", "value": true }
      ]
    }
  ]
}
```

```json
{
  "id": "switch_pending_phone",
  "type": "switch",
  "title": "Check Pending Phone Add-on",
  "cases": [
    {
      "label": "Bundle includes Phone",
      "match": "all",
      "conditions": [
        { "var": "wantsPhone", "operator": "is_true" },
        { "var": "phoneSold", "operator": "is_false" }
      ],
      "target": "pitchPhone"
    }
  ],
  "defaultTarget": "paymentProcessing"
}
```

---

## Local Operation & Data Handling

OpenCallFlow is built entirely with vanilla HTML5, CSS3, and JavaScript with zero external CDNs or runtime dependencies.

- **Local processing:** Standalone `index.html` makes zero network requests. Sidecar discovery only runs over `http:`/`https:` against relative `./flows/` paths.
- **Data handling:** Call history stores flow paths, durations, dispositions, configured labels, variables, and agent notes in browser storage (`localStorage`). Never enter customer credit card numbers, CVV codes, or unnecessary PII.
- **Deployment:** Run locally as standalone files or host statically on any internal web server, SharePoint/intranet, or GitHub Pages.
