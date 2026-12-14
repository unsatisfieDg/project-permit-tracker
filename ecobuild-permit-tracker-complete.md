# Ecobuild Project Permit Tracking — Complete Guide (Localhost + Netlify + All Screens)

A modern, responsive web application for tracking **Permit to Install** and **Permit to Operate** checklists across regulatory offices (**PEZA & DOLE**).

---

## Core Architecture & Security Highlights

* **Zero User Accounts Required:** Neither you nor your boss needs to create an account or sign in.
* **View-Only by Default:** Shared links open immediately in read-only mode so your boss sees live progress without accidental edits.
* **Server-Side Admin PIN:** Toggling statuses (`PENDING` → `DONE` → `N/A`) or adding new projects requires your secret Admin PIN validated on the backend.
* **Unguessable Secret Subpath:** Hosting inside a private subfolder (e.g., `/eb-94x7k2m/`) prevents strangers from stumbling onto the dashboard from the root URL, paired with `noindex, nofollow` tags to block search engines.
* **Accessible on All Screen Sizes:** Automatically adapts across **desktops** (side-by-side layout + 3-column grid), **tablets** (2-column grid), and **mobile phones** (full-width thumb-friendly tabs, stacked cards, and enlarged tap targets).

---

## Folder Structure

Create a folder on your computer named `ecobuild-tracker` with a private subfolder path:

```text
ecobuild-tracker/
└── eb-94x7k2m/
    └── index.html
```

* **Localhost Preview URL:** `http://localhost:5500/eb-94x7k2m/` (via VS Code Live Server or `npx serve`)
* **Live Netlify URL (when ready):** `https://your-site-name.netlify.app/eb-94x7k2m/`

---

## Step 1: Set Up the Google Sheets Backend (Free, No-Account Database)

1. Open [Google Sheets](https://sheets.new) and create a spreadsheet named **Ecobuild Permit Tracker**.
2. Rename the bottom sheet tab to **`Projects`**.
3. In Row 1 (`A1` to `H1`), enter these exact column headers:
   `id` | `stage` | `title` | `location` | `start` | `end` | `office` | `docs_json`
4. Open **Extensions → Apps Script**, delete any default code, and paste this script:

```javascript
const ADMIN_PIN = "ECO2026"; // Change this to your secret Admin PIN
const SHEET_NAME = "Projects";

function doGet() {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName(SHEET_NAME);
  const rows = sheet.getDataRange().getValues();
  const projects = [];

  for (let i = 1; i < rows.length; i++) {
    if (!rows[i][0]) continue;
    projects.push({
      id: Number(rows[i][0]),
      stage: rows[i][1],
      title: rows[i][2],
      location: rows[i][3],
      start: rows[i][4],
      end: rows[i][5],
      office: rows[i][6],
      docs: JSON.parse(rows[i][7] || "[]")
    });
  }

  return ContentService
    .createTextOutput(JSON.stringify({ status: "ok", projects }))
    .setMimeType(ContentService.MimeType.JSON);
}

function doPost(e) {
  const payload = JSON.parse(e.postData.contents);

  // Server-side PIN validation blocks unauthorized edits
  if (payload.pin !== ADMIN_PIN) {
    return ContentService
      .createTextOutput(JSON.stringify({ status: "error", message: "Invalid Admin PIN" }))
      .setMimeType(ContentService.MimeType.JSON);
  }

  const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName(SHEET_NAME);
  const rows = sheet.getDataRange().getValues();

  if (payload.action === "add") {
    const p = payload.project;
    sheet.appendRow([
      p.id, p.stage, p.title, p.location, p.start, p.end, p.office, JSON.stringify(p.docs)
    ]);
  } else if (payload.action === "update") {
    for (let i = 1; i < rows.length; i++) {
      if (Number(rows[i][0]) === Number(payload.id)) {
        sheet.getRange(i + 1, 8).setValue(JSON.stringify(payload.docs));
        break;
      }
    }
  }

  return ContentService
    .createTextOutput(JSON.stringify({ status: "ok" }))
    .setMimeType(ContentService.MimeType.JSON);
}
```

5. Click **Deploy → New deployment**:
   * **Select type:** Web app
   * **Execute as:** Me
   * **Who has access:** Anyone
6. Click **Deploy**, authorize permissions, and copy the **Web App URL** (ends in `/exec`).

---

## Step 2: Complete Responsive Frontend (`ecobuild-tracker/eb-94x7k2m/index.html`)

Save this complete code as `index.html` inside `ecobuild-tracker/eb-94x7k2m/`.
* **Localhost Offline Mode:** Leave `API_URL = "";` to test immediately with pre-loaded sample data (Moog Tarlac and Texas Instruments).
* **Live Sync Mode (Localhost & Netlify):** Paste your Google Apps Script `/exec` URL into `API_URL`.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="robots" content="noindex, nofollow" />
  <title>Ecobuild Project Permit Tracking</title>
  <style>
    :root {
      --bg-page: #eef5f0;
      --bg-surface: #ffffff;
      --bg-subtle: #f7faf8;
      --forest-900: #143d29;
      --forest-800: #1b4d34;
      --forest-700: #256444;
      --forest-100: #dcece2;
      --amber-600: #d97706;
      --amber-500: #e88d2a;
      --amber-100: #fef3c7;
      --slate-700: #334155;
      --slate-500: #64748b;
      --slate-200: #e2e8f0;
      --slate-100: #f1f5f9;
      --radius-lg: 16px;
      --shadow-sm: 0 2px 8px rgba(20, 61, 41, 0.05);
      --shadow-md: 0 10px 25px rgba(20, 61, 41, 0.08);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background-color: var(--bg-page);
      color: var(--slate-700);
      line-height: 1.5;
      padding: 24px 16px 64px;
    }

    .container { max-width: 1180px; margin: 0 auto; }

    /* Header */
    .header {
      background: var(--bg-surface);
      border-radius: var(--radius-lg);
      padding: 24px 28px;
      box-shadow: var(--shadow-sm);
      border: 1px solid rgba(20, 61, 41, 0.08);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      margin-bottom: 20px;
    }

    .brand-group { display: flex; align-items: center; gap: 14px; }

    .brand-badge {
      width: 44px; height: 44px; border-radius: 12px;
      background: var(--forest-900); color: #fff;
      display: grid; place-items: center;
      font-weight: 800; font-size: 18px;
      flex-shrink: 0;
    }

    .header h1 {
      font-size: 1.35rem; font-weight: 800;
      color: var(--forest-900); letter-spacing: -0.02em;
    }

    .header-sub {
      font-size: 0.85rem; color: var(--slate-500);
      display: flex; flex-wrap: wrap; align-items: center;
      gap: 8px; margin-top: 2px;
    }

    .view-pill {
      display: inline-flex; align-items: center;
      background: var(--forest-100); color: var(--forest-900);
      font-size: 0.72rem; font-weight: 700;
      padding: 2px 9px; border-radius: 999px;
      text-transform: uppercase; letter-spacing: 0.04em;
    }

    .view-pill.admin { background: var(--amber-100); color: var(--amber-600); }

    .header-actions { display: flex; align-items: center; gap: 10px; }

    .month-badge {
      background: var(--bg-subtle); border: 1px solid var(--slate-200);
      color: var(--forest-900); font-weight: 700; font-size: 0.85rem;
      padding: 8px 14px; border-radius: 10px;
    }

    .btn-ghost {
      background: transparent; border: 1px solid var(--slate-200);
      color: var(--slate-500); padding: 8px 12px; border-radius: 10px;
      font-size: 0.8rem; font-weight: 600; cursor: pointer;
    }

    .btn-ghost:hover { border-color: var(--forest-800); color: var(--forest-900); }

    /* Controls Bar */
    .controls-bar {
      display: flex; flex-wrap: wrap; align-items: center;
      justify-content: space-between; gap: 12px; margin-bottom: 22px;
    }

    .tabs {
      display: inline-flex; background: var(--bg-surface);
      padding: 5px; border-radius: 12px; box-shadow: var(--shadow-sm);
      border: 1px solid rgba(20, 61, 41, 0.08);
    }

    .tab-btn {
      border: none; background: transparent; padding: 9px 18px;
      border-radius: 9px; font-family: inherit; font-size: 0.85rem;
      font-weight: 700; color: var(--slate-500); cursor: pointer;
    }

    .tab-btn.active { background: var(--forest-900); color: #ffffff; }

    .filter-select {
      background: var(--bg-surface); border: 1px solid var(--slate-200);
      border-radius: 10px; padding: 9px 12px; font-family: inherit;
      font-size: 0.85rem; font-weight: 600; color: var(--slate-700);
    }

    .status-banner {
      text-align: center; padding: 32px; color: var(--slate-500);
      background: var(--bg-surface); border-radius: var(--radius-lg);
      font-weight: 600;
    }

    /* Project Cards */
    .project-list { display: flex; flex-direction: column; gap: 18px; }

    .project-card {
      background: var(--bg-surface); border-radius: var(--radius-lg);
      padding: 24px; box-shadow: var(--shadow-sm);
      border: 1px solid rgba(20, 61, 41, 0.08);
      display: grid; grid-template-columns: 310px 1fr; gap: 24px;
    }

    .project-info {
      display: flex; flex-direction: column; justify-content: space-between;
      padding-right: 20px; border-right: 1px solid var(--slate-100);
    }

    .project-title {
      font-size: 1.05rem; font-weight: 800; color: var(--amber-600);
      line-height: 1.35; margin-bottom: 14px; text-transform: uppercase;
    }

    .meta-row { display: flex; align-items: flex-end; justify-content: space-between; gap: 12px; }

    .meta-list {
      list-style: none; font-size: 0.78rem; color: var(--slate-500);
      display: flex; flex-direction: column; gap: 5px;
    }

    .meta-list strong { color: var(--slate-700); font-weight: 700; }

    /* Circular Progress Ring */
    .progress-ring-wrap { position: relative; width: 68px; height: 68px; flex-shrink: 0; }
    .progress-ring-wrap svg { transform: rotate(-90deg); width: 68px; height: 68px; }
    .ring-bg { fill: none; stroke: var(--slate-200); stroke-width: 6.5; }
    .ring-fill { fill: none; stroke: var(--forest-800); stroke-width: 6.5; stroke-linecap: round; transition: stroke-dashoffset 0.35s ease; }
    .ring-text {
      position: absolute; inset: 0; display: grid; place-items: center;
      font-size: 0.82rem; font-weight: 800; color: var(--forest-900);
    }

    /* Document Checklist Grid */
    .docs-grid {
      display: grid; grid-template-columns: repeat(3, 1fr);
      gap: 10px 14px; align-content: center;
    }

    .doc-item {
      background: var(--bg-subtle); border: 1px solid var(--slate-100);
      border-radius: 10px; padding: 9px 12px;
      display: flex; align-items: center; justify-content: space-between; gap: 8px;
    }

    .doc-name { font-size: 0.74rem; font-weight: 700; color: var(--slate-700); }

    .status-badge {
      font-size: 0.68rem; font-weight: 800; padding: 4px 10px;
      border-radius: 999px; letter-spacing: 0.04em;
      text-transform: uppercase; border: none; white-space: nowrap;
    }

    .status-DONE { background: var(--forest-800); color: #ffffff; }
    .status-PENDING { background: var(--amber-500); color: #ffffff; }
    .status-NA { background: #cbd5e1; color: #334155; }

    body.admin-mode .status-badge { cursor: pointer; }
    body.admin-mode .status-badge:hover { transform: scale(1.06); }

    /* Add Button (Admin Mode Only) */
    .add-project-bar { display: none; margin-top: 20px; }
    body.admin-mode .add-project-bar { display: flex; }

    .btn-add {
      display: inline-flex; align-items: center; justify-content: center; gap: 8px;
      background: var(--forest-900); color: #fff; border: none;
      padding: 12px 20px; border-radius: 12px; font-family: inherit;
      font-size: 0.88rem; font-weight: 700; cursor: pointer;
    }

    /* Modal */
    .modal-backdrop {
      position: fixed; inset: 0; background: rgba(15, 23, 42, 0.45);
      display: none; place-items: center; padding: 16px; z-index: 50;
    }

    .modal-backdrop.open { display: grid; }

    .modal {
      background: #fff; border-radius: var(--radius-lg);
      width: 100%; max-width: 440px; padding: 24px; box-shadow: var(--shadow-md);
    }

    .modal h2 { font-size: 1.1rem; color: var(--forest-900); margin-bottom: 16px; }
    .form-group { margin-bottom: 12px; }
    .form-group label { display: block; font-size: 0.78rem; font-weight: 700; margin-bottom: 4px; }
    .form-group input, .form-group select {
      width: 100%; padding: 10px 12px; border: 1px solid var(--slate-200);
      border-radius: 9px; font-family: inherit; font-size: 0.9rem;
    }
    .modal-actions { display: flex; justify-content: flex-end; gap: 8px; margin-top: 18px; }

    /* Tablet Breakpoint */
    @media (max-width: 960px) {
      .project-card { grid-template-columns: 1fr; }
      .project-info {
        border-right: none; border-bottom: 1px solid var(--slate-100);
        padding-right: 0; padding-bottom: 16px;
      }
      .docs-grid { grid-template-columns: repeat(2, 1fr); }
    }

    /* Mobile Phone Breakpoint */
    @media (max-width: 560px) {
      body { padding: 14px 10px 48px; }
      .header { padding: 16px; }
      .header h1 { font-size: 1.08rem; }
      .header-actions { width: 100%; justify-content: space-between; }
      .tabs { width: 100%; display: grid; grid-template-columns: 1fr 1fr; }
      .tab-btn { padding: 10px 8px; font-size: 0.78rem; text-align: center; }
      .controls-bar > div, .filter-select { width: 100%; }
      .project-card { padding: 16px; gap: 16px; }
      .docs-grid { grid-template-columns: 1fr; }
      .status-badge { padding: 6px 12px; font-size: 0.72rem; }
      .add-project-bar .btn-add { width: 100%; }
    }
  </style>
</head>
<body>
  <div class="container">
    <header class="header">
      <div class="brand-group">
        <div class="brand-badge">EB</div>
        <div>
          <h1>ECOBUILD PROJECT PERMIT TRACKING</h1>
          <div class="header-sub">
            <span id="syncText">Compliance &amp; Regulatory Dashboard</span>
            <span id="modeBadge" class="view-pill">View Only</span>
          </div>
        </div>
      </div>
      <div class="header-actions">
        <div class="month-badge">DECEMBER 2026</div>
        <button type="button" id="toggleAdminBtn" class="btn-ghost">Admin Mode</button>
      </div>
    </header>

    <div class="controls-bar">
      <div class="tabs">
        <button type="button" class="tab-btn active" data-stage="install">PERMIT TO INSTALL</button>
        <button type="button" class="tab-btn" data-stage="operate">PERMIT TO OPERATE</button>
      </div>
      <div>
        <select id="officeFilter" class="filter-select" aria-label="Filter by Office">
          <option value="ALL">All Offices (PEZA / DOLE)</option>
          <option value="PEZA">PEZA Only</option>
          <option value="DOLE">DOLE Included</option>
        </select>
      </div>
    </div>

    <main id="projectList" class="project-list">
      <div class="status-banner">Loading permit records...</div>
    </main>

    <div class="add-project-bar">
      <button type="button" id="openModalBtn" class="btn-add">+ Add New Project</button>
    </div>
  </div>

  <div id="projectModal" class="modal-backdrop">
    <div class="modal">
      <h2>Add Project to Tracker</h2>
      <form id="addProjectForm">
        <div class="form-group">
          <label for="inpTitle">Project Title</label>
          <input type="text" id="inpTitle" placeholder="e.g., BACK-UP GENERATOR FOR TARLAC" required />
        </div>
        <div class="form-group">
          <label for="inpLocation">Location</label>
          <input type="text" id="inpLocation" placeholder="e.g., MOOG TARLAC" required />
        </div>
        <div class="form-group">
          <label for="inpStart">Project Start</label>
          <input type="text" id="inpStart" placeholder="e.g., DEC. 15, 2026" required />
        </div>
        <div class="form-group">
          <label for="inpEnd">Project End</label>
          <input type="text" id="inpEnd" placeholder="e.g., JAN. 14, 2027" required />
        </div>
        <div class="form-group">
          <label for="inpOffice">Office</label>
          <select id="inpOffice">
            <option value="PEZA & DOLE">PEZA &amp; DOLE</option>
            <option value="PEZA">PEZA</option>
            <option value="DOLE">DOLE</option>
          </select>
        </div>
        <div class="modal-actions">
          <button type="button" id="closeModalBtn" class="btn-ghost">Cancel</button>
          <button type="submit" class="btn-add">Save Project</button>
        </div>
      </form>
    </div>
  </div>

  <script>
    // Leave blank ("") for local-only testing; paste your Google Apps Script /exec URL to sync live
    const API_URL = "";

    const INSTALL_TEMPLATE = [
      "PERMIT FORMS", "DATA SHEETS", "PCAB",
      "CERT. OF REGISTRATION", "BILL OF QUANTITY", "CSHP",
      "PRC & PTR", "TECHNICAL SPECS", "ECC",
      "PLANS / DRAWINGS", "DESIGN CALCULATIONS", "LETTER OF APPLICATION"
    ];

    const OPERATE_TEMPLATE = [
      "AS-BUILT PLANS", "DATA SHEETS", "LETTER OF APPLICATION",
      "CERT. OF COMPLETION", "PROJECT SAFETY REPORT", "DESIGN CALCULATIONS",
      "ACCEPTANCE REPORT", "BUILDING PERMITS", "CSCR",
      "SOA & OR"
    ];

    const SAMPLE_PROJECTS = [
      {
        id: 1,
        stage: "install",
        title: "BACK-UP GENERATOR FOR TARLAC (MOOG)",
        location: "MOOG TARLAC",
        start: "DEC. 15, 2026",
        end: "JAN. 14, 2027",
        office: "PEZA & DOLE",
        docs: [
          { name: "PERMIT FORMS", status: "PENDING" },
          { name: "DATA SHEETS", status: "PENDING" },
          { name: "PCAB", status: "PENDING" },
          { name: "CERT. OF REGISTRATION", status: "DONE" },
          { name: "BILL OF QUANTITY", status: "DONE" },
          { name: "CSHP", status: "DONE" },
          { name: "PRC & PTR", status: "DONE" },
          { name: "TECHNICAL SPECS", status: "DONE" },
          { name: "ECC", status: "DONE" },
          { name: "PLANS / DRAWINGS", status: "NA" },
          { name: "DESIGN CALCULATIONS", status: "NA" },
          { name: "LETTER OF APPLICATION", status: "NA" }
        ]
      },
      {
        id: 2,
        stage: "install",
        title: "MU FOR 3Q26 TIPI FDSOT + TAPER",
        location: "TEXAS INS.",
        start: "DEC. 15, 2026",
        end: "JAN. 14, 2027",
        office: "PEZA",
        docs: [
          { name: "PERMIT FORMS", status: "PENDING" },
          { name: "DATA SHEETS", status: "PENDING" },
          { name: "PCAB", status: "PENDING" },
          { name: "CERT. OF REGISTRATION", status: "DONE" },
          { name: "BILL OF QUANTITY", status: "DONE" },
          { name: "CSHP", status: "DONE" },
          { name: "PRC & PTR", status: "DONE" },
          { name: "TECHNICAL SPECS", status: "DONE" },
          { name: "ECC", status: "DONE" },
          { name: "PLANS / DRAWINGS", status: "NA" },
          { name: "DESIGN CALCULATIONS", status: "NA" },
          { name: "LETTER OF APPLICATION", status: "NA" }
        ]
      },
      {
        id: 3,
        stage: "operate",
        title: "BACK-UP GENERATOR FOR TARLAC (MOOG)",
        location: "MOOG TARLAC",
        start: "DEC. 15, 2026",
        end: "JAN. 14, 2027",
        office: "PEZA & DOLE",
        docs: [
          { name: "AS-BUILT PLANS", status: "PENDING" },
          { name: "DATA SHEETS", status: "PENDING" },
          { name: "LETTER OF APPLICATION", status: "PENDING" },
          { name: "CERT. OF COMPLETION", status: "DONE" },
          { name: "PROJECT SAFETY REPORT", status: "DONE" },
          { name: "DESIGN CALCULATIONS", status: "DONE" },
          { name: "ACCEPTANCE REPORT", status: "DONE" },
          { name: "BUILDING PERMITS", status: "DONE" },
          { name: "CSCR", status: "NA" },
          { name: "SOA & OR", status: "NA" }
        ]
      },
      {
        id: 4,
        stage: "operate",
        title: "MU FOR 3Q26 TIPI FDSOT + TAPER",
        location: "TEXAS INS.",
        start: "DEC. 15, 2026",
        end: "JAN. 14, 2027",
        office: "PEZA",
        docs: [
          { name: "AS-BUILT PLANS", status: "PENDING" },
          { name: "DATA SHEETS", status: "PENDING" },
          { name: "LETTER OF APPLICATION", status: "PENDING" },
          { name: "CERT. OF COMPLETION", status: "DONE" },
          { name: "PROJECT SAFETY REPORT", status: "DONE" },
          { name: "DESIGN CALCULATIONS", status: "DONE" },
          { name: "ACCEPTANCE REPORT", status: "DONE" },
          { name: "BUILDING PERMITS", status: "DONE" },
          { name: "CSCR", status: "NA" },
          { name: "SOA & OR", status: "NA" }
        ]
      }
    ];

    let projectsData = [];
    let currentStage = "install";
    let currentOffice = "ALL";
    let adminPin = "";

    const projectListEl = document.getElementById("projectList");
    const modeBadgeEl = document.getElementById("modeBadge");
    const toggleAdminBtn = document.getElementById("toggleAdminBtn");
    const syncTextEl = document.getElementById("syncText");

    async function loadProjects() {
      if (!API_URL) {
        projectsData = JSON.parse(JSON.stringify(SAMPLE_PROJECTS));
        syncTextEl.textContent = "Local Preview Mode";
        render();
        return;
      }

      try {
        const res = await fetch(API_URL);
        const data = await res.json();
        projectsData = data.projects || [];
        syncTextEl.textContent = "Connected to Live Sheet";
        render();
      } catch (err) {
        projectListEl.innerHTML = `<div class="status-banner">Could not connect to database. Check your API_URL.</div>`;
      }
    }

    async function saveToBackend(body) {
      if (!API_URL) {
        syncTextEl.textContent = "Local Mode (Changes not synced to Sheet)";
        return;
      }

      syncTextEl.textContent = "Saving to Google Sheet...";
      try {
        const res = await fetch(API_URL, {
          method: "POST",
          body: JSON.stringify({ ...body, pin: adminPin })
        });
        const result = await res.json();
        if (result.status !== "ok") {
          alert(result.message || "Unauthorized: Wrong Admin PIN.");
          adminPin = "";
          updateAdminUI();
          await loadProjects();
        } else {
          syncTextEl.textContent = "All changes saved";
        }
      } catch (err) {
        alert("Network error while saving.");
      }
    }

    function updateAdminUI() {
      const isAdmin = Boolean(adminPin);
      document.body.classList.toggle("admin-mode", isAdmin);
      modeBadgeEl.textContent = isAdmin ? "Edit Mode" : "View Only";
      modeBadgeEl.classList.toggle("admin", isAdmin);
      toggleAdminBtn.textContent = isAdmin ? "Exit Edit Mode" : "Admin Mode";
    }

    function calcCompletion(docs) {
      const applicable = docs.filter(d => d.status !== "NA");
      if (applicable.length === 0) return 100;
      const doneCount = applicable.filter(d => d.status === "DONE").length;
      return Math.round((doneCount / applicable.length) * 100);
    }

    async function cycleStatus(projectId, docIndex) {
      if (!adminPin) return;
      const order = ["PENDING", "DONE", "NA"];
      const project = projectsData.find(p => p.id === projectId);
      const current = project.docs[docIndex].status;
      project.docs[docIndex].status = order[(order.indexOf(current) + 1) % order.length];
      render();
      await saveToBackend({ action: "update", id: project.id, docs: project.docs });
    }

    function render() {
      const filtered = projectsData.filter(p => {
        const stageMatch = p.stage === currentStage;
        const officeMatch = currentOffice === "ALL" || p.office.includes(currentOffice);
        return stageMatch && officeMatch;
      });

      if (filtered.length === 0) {
        projectListEl.innerHTML = `<div class="status-banner">No projects in this tab yet.</div>`;
        return;
      }

      const radius = 28;
      const circumference = 2 * Math.PI * radius;

      projectListEl.innerHTML = filtered.map(project => {
        const pct = calcCompletion(project.docs);
        const offset = circumference - (pct / 100) * circumference;

        const docsHtml = project.docs.map((doc, idx) => {
          const label = doc.status === "NA" ? "N/A" : doc.status;
          return `
            <div class="doc-item">
              <span class="doc-name">${doc.name}</span>
              <button
                type="button"
                class="status-badge status-${doc.status}"
                onclick="cycleStatus(${project.id}, ${idx})"
              >${label}</button>
            </div>
          `;
        }).join("");

        return `
          <article class="project-card">
            <div class="project-info">
              <h2 class="project-title">${project.title}</h2>
              <div class="meta-row">
                <ul class="meta-list">
                  <li><strong>LOCATION:</strong> ${project.location}</li>
                  <li><strong>PROJECT START:</strong> ${project.start}</li>
                  <li><strong>PROJECT END:</strong> ${project.end}</li>
                  <li><strong>OFFICE:</strong> ${project.office}</li>
                </ul>
                <div class="progress-ring-wrap" aria-label="Completion ${pct}%">
                  <svg viewBox="0 0 68 68">
                    <circle class="ring-bg" cx="34" cy="34" r="${radius}"></circle>
                    <circle
                      class="ring-fill"
                      cx="34"
                      cy="34"
                      r="${radius}"
                      stroke-dasharray="${circumference}"
                      stroke-dashoffset="${offset}"
                    ></circle>
                  </svg>
                  <div class="ring-text">${pct}%</div>
                </div>
              </div>
            </div>
            <div class="docs-grid">${docsHtml}</div>
          </article>
        `;
      }).join("");
    }

    document.querySelectorAll(".tab-btn").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        currentStage = btn.dataset.stage;
        render();
      });
    });

    document.getElementById("officeFilter").addEventListener("change", (e) => {
      currentOffice = e.target.value;
      render();
    });

    toggleAdminBtn.addEventListener("click", () => {
      if (adminPin) {
        adminPin = "";
      } else {
        const entered = prompt("Enter Admin PIN to edit:");
        if (entered) adminPin = entered.trim();
      }
      updateAdminUI();
    });

    const modal = document.getElementById("projectModal");
    document.getElementById("openModalBtn").addEventListener("click", () => modal.classList.add("open"));
    document.getElementById("closeModalBtn").addEventListener("click", () => modal.classList.remove("open"));

    document.getElementById("addProjectForm").addEventListener("submit", async (e) => {
      e.preventDefault();
      const template = currentStage === "install" ? INSTALL_TEMPLATE : OPERATE_TEMPLATE;
      const newProject = {
        id: Date.now(),
        stage: currentStage,
        title: document.getElementById("inpTitle").value.trim().toUpperCase(),
        location: document.getElementById("inpLocation").value.trim().toUpperCase(),
        start: document.getElementById("inpStart").value.trim().toUpperCase(),
        end: document.getElementById("inpEnd").value.trim().toUpperCase(),
        office: document.getElementById("inpOffice").value,
        docs: template.map(name => ({ name, status: "PENDING" }))
      };
      projectsData.push(newProject);
      e.target.reset();
      modal.classList.remove("open");
      render();
      await saveToBackend({ action: "add", project: newProject });
    });

    updateAdminUI();
    loadProjects();
  </script>
</body>
</html>
```

---

## Step 3: Test on Localhost & Preview All Screen Sizes

1. Open the `ecobuild-tracker` folder in **VS Code** and launch **Live Server** (or run `npx serve` in your terminal inside `ecobuild-tracker/`).
2. Open `http://localhost:5500/eb-94x7k2m/` in Chrome or Edge.
3. **Preview Mobile, Tablet, and Desktop Views:**
   * Press **`F12`** (or `Ctrl + Shift + I`), then press **`Ctrl + Shift + M`** to toggle the Device Toolbar.
   * Test **iPhone / Android**, **iPad**, and **Desktop** widths to confirm the tabs, filters, and status pills adapt cleanly.
4. Once your Google Apps Script `API_URL` is pasted in, click **Admin Mode** (`ECO2026`), add a project, and verify that it saves directly into your Google Sheet.

---

## Step 4: Go Live on Netlify (Free Hosting)

1. Log in to [Netlify](https://app.netlify.com) and open **Sites**.
2. Drag and drop your entire **`ecobuild-tracker`** folder onto the Netlify upload zone.
3. Optional: Go to **Site configuration → Change site name** to pick a clean subdomain (e.g., `ecobuild-permits.netlify.app`).
4. Share **`https://your-site-name.netlify.app/eb-94x7k2m/`** with your boss—it opens directly in View-Only mode on any phone, tablet, or computer.
