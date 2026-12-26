<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Medical Studio — نظام إدارة العيادات الطبية</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.3/dist/chart.umd.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js"></script>
  <style>
    :root {
      --bg-0: #040914;
      --bg-1: #091629;
      --glass: rgba(10, 25, 47, 0.72);
      --glass-strong: rgba(7, 19, 38, 0.9);
      --line: rgba(56, 189, 248, 0.24);
      --cyan: #22d3ee;
      --teal: #14b8a6;
      --blue: #38bdf8;
      --text: #e2e8f0;
      --muted: #94a3b8;
      --ok: #34d399;
      --warn: #fbbf24;
      --bad: #f87171;
    }

    * { box-sizing: border-box; }
    html, body {
      margin: 0;
      padding: 0;
      min-height: 100%;
      background: radial-gradient(circle at 50% 45%, #0d2342 0%, var(--bg-1) 48%, var(--bg-0) 100%);
      color: var(--text);
      font-family: "Segoe UI", Tahoma, Arial, sans-serif;
      overflow-x: hidden;
    }

    /* Free-roaming medical & electronic icons background */
    #roaming-bg {
      position: fixed;
      inset: 0;
      z-index: 0;
      pointer-events: none;
      overflow: hidden;
    }

    .roaming-icon {
      position: absolute;
      width: var(--sz, 44px);
      height: var(--sz, 44px);
      color: var(--cyan);
      opacity: var(--op, 0.24);
      filter: drop-shadow(0 0 10px rgba(34, 211, 238, 0.35));
      animation: roam var(--dur, 28s) ease-in-out infinite alternate;
      animation-delay: var(--delay, 0s);
    }

    body.paused .roaming-icon,
    body.paused .orbit-ring,
    body.paused .orbit-track,
    body.paused .laser-line,
    body.paused .laser-beam,
    body.paused .hub-pulse-ring {
      animation-play-state: paused !important;
    }

    @keyframes roam {
      0% { transform: translate(0, 0) rotate(0deg) scale(1); }
      50% { transform: translate(var(--dx, 90px), var(--dy, -70px)) rotate(var(--rot, 25deg)) scale(1.08); }
      100% { transform: translate(calc(var(--dx, 90px) * -0.6), calc(var(--dy, -70px) * 0.8)) rotate(calc(var(--rot, 25deg) * -1)) scale(0.95); }
    }

    /* Top bar */
    .topbar {
      position: sticky;
      top: 0;
      z-index: 30;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding: 10px 18px;
      background: rgba(5, 14, 29, 0.84);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--line);
    }

    .brand-mini {
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 700;
      color: var(--cyan);
      cursor: pointer;
    }

    .toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    button, .file-label {
      background: rgba(14, 36, 66, 0.85);
      color: var(--text);
      border: 1px solid var(--line);
      border-radius: 10px;
      padding: 7px 12px;
      font-size: 13px;
      cursor: pointer;
      transition: 0.2s ease;
    }

    button:hover, .file-label:hover {
      border-color: var(--cyan);
      box-shadow: 0 0 14px rgba(34, 211, 238, 0.28);
    }

    button.active {
      background: linear-gradient(135deg, rgba(20, 184, 166, 0.35), rgba(34, 211, 238, 0.35));
      border-color: var(--cyan);
      color: #fff;
    }

    /* Orbital Hub (Home View) */
    #hub-view {
      position: relative;
      z-index: 10;
      min-height: calc(100vh - 58px);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 28px 16px;
    }

    .orbit-stage {
      position: relative;
      width: min(760px, 94vw);
      height: min(760px, 94vw);
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .orbit-track {
      position: absolute;
      inset: 11%;
      border-radius: 50%;
      border: 1px dashed rgba(34, 211, 238, 0.35);
      animation: spin 60s linear infinite;
    }

    .orbit-ring {
      position: absolute;
      inset: 25%;
      border-radius: 50%;
      border: 1px solid rgba(20, 184, 166, 0.25);
      animation: spin 38s linear reverse infinite;
    }

    /* Expanding energy rings emitted outward from the central doctor hub */
    .hub-pulse-ring {
      position: absolute;
      width: clamp(175px, 28vw, 235px);
      aspect-ratio: 1;
      border-radius: 50%;
      border: 2px solid rgba(34, 211, 238, 0.72);
      box-shadow: 0 0 24px rgba(34, 211, 238, 0.35), inset 0 0 16px rgba(20, 184, 166, 0.22);
      pointer-events: none;
      z-index: 2;
      animation: hubWaveOut 3.6s cubic-bezier(0.16, 0.84, 0.44, 1) infinite;
    }

    .hub-pulse-ring:nth-child(2) { animation-delay: 1.2s; }
    .hub-pulse-ring:nth-child(3) { animation-delay: 2.4s; }

    @keyframes hubWaveOut {
      0% {
        transform: scale(0.98);
        opacity: 0.9;
        border-color: rgba(34, 211, 238, 0.85);
      }
      70% {
        opacity: 0.35;
        border-color: rgba(20, 184, 166, 0.45);
      }
      100% {
        transform: scale(2.85);
        opacity: 0;
        border-color: rgba(56, 189, 248, 0);
      }
    }

    @keyframes spin {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }

    .laser-svg {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 3;
    }

    /* Continuous visible connecting line from central circle to each icon */
    .laser-line-solid {
      stroke: rgba(34, 211, 238, 0.42);
      stroke-width: 2;
      filter: drop-shadow(0 0 4px rgba(34, 211, 238, 0.45));
    }

    .laser-line {
      stroke: rgba(34, 211, 238, 0.24);
      stroke-width: 1.4;
      stroke-dasharray: 5 7;
      animation: dash 4s linear infinite;
    }

    .laser-beam {
      fill: none;
      stroke: url(#beamGrad);
      stroke-width: 4.5;
      stroke-linecap: round;
      stroke-dasharray: 46 240;
      filter: drop-shadow(0 0 8px rgba(34, 211, 238, 0.95));
      animation: beamTravel var(--beam-dur, 2.8s) linear infinite;
      animation-delay: var(--beam-delay, 0s);
    }

    @keyframes beamTravel {
      0% { stroke-dashoffset: 46; opacity: 0.2; }
      15% { opacity: 1; }
      85% { opacity: 0.95; }
      100% { stroke-dashoffset: -286; opacity: 0.15; }
    }

    @keyframes dash {
      to { stroke-dashoffset: -48; }
    }

    .hub-core {
      position: relative;
      z-index: 5;
      width: clamp(175px, 28vw, 235px);
      aspect-ratio: 1;
      border-radius: 50%;
      background: radial-gradient(circle at 35% 30%, rgba(34, 211, 238, 0.34), rgba(7, 22, 43, 0.96) 70%);
      border: 2.5px solid var(--cyan);
      box-shadow: 0 0 46px rgba(34, 211, 238, 0.48), inset 0 0 28px rgba(20, 184, 166, 0.32);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 14px;
      cursor: pointer;
      transition: transform 0.22s ease, box-shadow 0.22s ease;
    }

    .hub-core:hover {
      transform: scale(1.05);
      box-shadow: 0 0 60px rgba(34, 211, 238, 0.72), inset 0 0 34px rgba(20, 184, 166, 0.42);
    }

    .hub-core h1 {
      margin: 0;
      font-size: clamp(17px, 2.3vw, 23px);
      color: #fff;
      letter-spacing: 0.3px;
    }

    .hub-core p {
      margin: 6px 0 0;
      font-size: 12px;
      color: var(--cyan);
    }

    .hub-lock-tag {
      margin-top: 8px;
      font-size: 11px;
      padding: 3px 9px;
      border-radius: 999px;
      border: 1px solid rgba(34, 211, 238, 0.45);
      background: rgba(4, 14, 28, 0.8);
      color: var(--text);
    }

    .orbit-node {
      position: absolute;
      left: 50%;
      top: 50%;
      transform: translate(-50%, -50%) translate(var(--x), var(--y));
      width: clamp(104px, 17vw, 146px);
      padding: 12px 10px;
      border-radius: 16px;
      background: var(--glass);
      backdrop-filter: blur(10px);
      border: 1px solid var(--line);
      text-align: center;
      cursor: pointer;
      transition: transform 0.25s ease, border-color 0.25s ease, box-shadow 0.25s ease;
      z-index: 6;
    }

    .orbit-node:hover {
      transform: translate(-50%, -50%) translate(var(--x), var(--y)) scale(1.07);
      border-color: var(--cyan);
      box-shadow: 0 0 22px rgba(34, 211, 238, 0.4);
    }

    .orbit-node .icon { font-size: 22px; display: block; margin-bottom: 4px; }
    .orbit-node .title { font-size: 13px; font-weight: 700; color: #fff; }
    .orbit-node .count { font-size: 11px; color: var(--cyan); margin-top: 2px; }

    /* Workspace View (Left Sidebar + Right Main Display) */
    #workspace-view {
      display: none;
      position: relative;
      z-index: 10;
      min-height: calc(100vh - 58px);
      grid-template-columns: 310px 1fr;
    }

    #workspace-view.active { display: grid; }

    .sidebar {
      background: var(--glass-strong);
      border-left: 1px solid var(--line);
      padding: 18px 16px;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .nav-list {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 6px;
    }

    .nav-btn {
      width: 100%;
      text-align: right;
      font-size: 12px;
      padding: 8px 10px;
    }

    .panel-box {
      background: rgba(12, 30, 56, 0.72);
      border: 1px solid var(--line);
      border-radius: 14px;
      padding: 12px;
    }

    .panel-box h3 {
      margin: 0 0 10px;
      font-size: 14px;
      color: var(--cyan);
    }

    .field {
      display: flex;
      flex-direction: column;
      gap: 4px;
      margin-bottom: 8px;
    }

    .field label { font-size: 12px; color: var(--muted); }
    .field input, .field select {
      background: rgba(4, 12, 24, 0.9);
      color: var(--text);
      border: 1px solid rgba(56, 189, 248, 0.3);
      border-radius: 8px;
      padding: 7px 9px;
      font-size: 13px;
    }

    .main-display {
      padding: 20px;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .page-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      background: var(--glass);
      border: 1px solid var(--line);
      border-radius: 14px;
      padding: 12px 16px;
    }

    .page-bar-title {
      font-weight: 700;
      color: var(--cyan);
      font-size: 15px;
    }

    .page-bar-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
    }

    .owner-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      background: var(--glass);
      border: 1px solid var(--line);
      border-radius: 14px;
      padding: 12px 16px;
    }

    .owner-filters {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
    }

    .owner-filters select, .owner-filters input {
      background: rgba(4, 12, 24, 0.9);
      color: var(--text);
      border: 1px solid rgba(56, 189, 248, 0.35);
      border-radius: 8px;
      padding: 6px 10px;
      font-size: 13px;
    }

    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(175px, 1fr));
      gap: 12px;
    }

    .kpi-card {
      background: var(--glass);
      border: 1px solid var(--line);
      border-radius: 14px;
      padding: 14px;
    }

    .kpi-card .lbl { font-size: 12px; color: var(--muted); }
    .kpi-card .val { font-size: 22px; font-weight: 700; color: var(--cyan); margin-top: 6px; }

    .charts-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
      gap: 14px;
    }

    .chart-card {
      background: var(--glass);
      border: 1px solid var(--line);
      border-radius: 14px;
      padding: 14px;
      min-height: 270px;
    }

    .table-wrap {
      background: var(--glass);
      border: 1px solid var(--line);
      border-radius: 14px;
      overflow: auto;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      min-width: 760px;
      font-size: 13px;
    }

    th, td {
      padding: 10px 12px;
      border-bottom: 1px solid rgba(148, 163, 184, 0.16);
      text-align: right;
      white-space: nowrap;
    }

    th {
      background: rgba(15, 76, 92, 0.78);
      color: #fff;
      position: sticky;
      top: 0;
    }

    .badge {
      padding: 3px 9px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 700;
      display: inline-block;
    }
    .ok { background: rgba(52, 211, 153, 0.18); color: var(--ok); }
    .warn { background: rgba(251, 191, 36, 0.18); color: var(--warn); }
    .bad { background: rgba(248, 113, 113, 0.18); color: var(--bad); }

    /* Doctor Auth Modal */
    .modal-backdrop {
      display: none;
      position: fixed;
      inset: 0;
      z-index: 80;
      background: rgba(2, 8, 18, 0.8);
      backdrop-filter: blur(8px);
      align-items: center;
      justify-content: center;
      padding: 16px;
    }
    .modal-backdrop.open { display: flex; }

    .modal-card {
      width: min(390px, 95vw);
      background: var(--glass-strong);
      border: 1px solid var(--cyan);
      border-radius: 18px;
      padding: 22px;
      box-shadow: 0 0 36px rgba(34, 211, 238, 0.25);
    }
    .modal-card h2 { margin: 0 0 6px; font-size: 18px; color: #fff; }
    .modal-card p { margin: 0 0 14px; font-size: 12px; color: var(--muted); }
    .modal-error { color: var(--bad); font-size: 12px; min-height: 18px; margin-bottom: 8px; }
    .modal-actions { display: flex; gap: 8px; justify-content: flex-end; }

    .toast {
      position: fixed;
      bottom: 18px;
      left: 18px;
      z-index: 90;
      background: rgba(8, 28, 52, 0.95);
      border: 1px solid var(--cyan);
      color: #fff;
      padding: 10px 16px;
      border-radius: 12px;
      opacity: 0;
      transform: translateY(10px);
      transition: 0.25s ease;
      pointer-events: none;
    }
    .toast.show { opacity: 1; transform: translateY(0); }

    /* Compact Print Layout for Every Page */
    @media print {
      body { background: #fff !important; color: #000 !important; }
      #roaming-bg, .topbar, .sidebar, #hub-view, .toast, .modal-backdrop, .charts-grid, .page-bar-actions, .owner-filters button, th:last-child, td:last-child { display: none !important; }
      #workspace-view, #workspace-view.active { display: block !important; }
      .main-display { padding: 0 !important; }
      .page-bar, .owner-bar, .kpi-card, .table-wrap { background: #fff !important; border: 1px solid #94a3b8 !important; color: #000 !important; }
      .kpi-card .val, th { color: #000 !important; background: #f1f5f9 !important; }
      th, td { border-bottom: 1px solid #cbd5e1 !important; padding: 6px 8px !important; font-size: 11px !important; }
    }

    @media (max-width: 900px) {
      #workspace-view.active { grid-template-columns: 1fr; }
      .sidebar { border-left: none; border-bottom: 1px solid var(--line); }
    }
  </style>
</head>
<body>
  <div id="roaming-bg" aria-hidden="true"></div>

  <header class="topbar">
    <div class="brand-mini" onclick="showHub()">
      <span>🛰️</span>
      <span>Medical Studio — إدارة العيادات</span>
    </div>
    <div class="toolbar">
      <button onclick="showHub()">الواجهة المدارية</button>
      <button id="pauseBtn" onclick="togglePause()">إيقاف الحركة</button>
      <button id="densityBtn" onclick="cycleDensity()">كثافة الرموز: متوسط</button>
      <button onclick="seedData()">ملء البيانات</button>
      <button onclick="clearData()">تفريغ</button>
      <button onclick="exportExcel()">تصدير Excel</button>
      <label class="file-label">
        استيراد Excel
        <input type="file" id="excelInput" accept=".xlsx,.xls" hidden />
      </label>
    </div>
  </header>

  <!-- Orbital Hub -->
  <section id="hub-view">
    <div class="orbit-stage" id="orbitStage">
      <div class="hub-pulse-ring"></div>
      <div class="hub-pulse-ring"></div>
      <div class="hub-pulse-ring"></div>
      <div class="orbit-track"></div>
      <div class="orbit-ring"></div>
      <svg class="laser-svg" id="laserSvg" viewBox="0 0 760 760">
        <defs>
          <linearGradient id="beamGrad" x1="0%" y1="0%" x2="100%" y2="100%">
            <stop offset="0%" stop-color="#22d3ee" stop-opacity="0" />
            <stop offset="55%" stop-color="#22d3ee" stop-opacity="0.95" />
            <stop offset="100%" stop-color="#e0f2fe" stop-opacity="1" />
          </linearGradient>
        </defs>
      </svg>
      <div class="hub-core" onclick="openDoctorGate()" title="دخول الدكتور — كل البيانات والأرباح">
        <h1>Medical Studio</h1>
        <p>الأرباح والمتابعة الشاملة</p>
        <span class="hub-lock-tag" id="hubAuthBadge">🔒 دخول الدكتور</span>
      </div>
    </div>
  </section>

  <!-- Workspace -->
  <section id="workspace-view">
    <aside class="sidebar">
      <div class="nav-list" id="sidebarNav"></div>

      <div class="panel-box">
        <h3>بحث وتصفية</h3>
        <div class="field">
          <input type="text" id="searchInput" placeholder="ابحث في القسم الحالي..." oninput="renderSection()" />
        </div>
        <div id="sidebarStats" style="font-size:12px;color:var(--muted);line-height:1.8;"></div>
      </div>

      <div class="panel-box" id="formPanel">
        <h3>إضافة سجل جديد</h3>
        <form id="dynamicForm"></form>
      </div>
    </aside>

    <main class="main-display">
      <div class="page-bar">
        <div class="page-bar-title" id="currentPageTitle">القسم الحالي</div>
        <div class="page-bar-actions">
          <button id="saveDailyBtn" style="display:none;" class="active" onclick="saveDailySnapshot()">💾 Save حفظ اليوم</button>
          <button onclick="window.print()">🖨️ طباعة الصفحة</button>
        </div>
      </div>

      <div class="owner-bar" id="ownerBar" style="display:none;">
        <div>
          <strong style="color:var(--cyan);">متابعة الدكتور والأرباح الشاملة</strong>
        </div>
        <div class="owner-filters">
          <select id="yearFilter" onchange="renderSection()"></select>
          <select id="monthFilter" onchange="renderSection()">
            <option value="all">كل الشهور</option>
            <option value="01">يناير (01)</option>
            <option value="02">فبراير (02)</option>
            <option value="03">مارس (03)</option>
            <option value="04">أبريل (04)</option>
            <option value="05">مايو (05)</option>
            <option value="06">يونيو (06)</option>
            <option value="07">يوليو (07)</option>
            <option value="08">أغسطس (08)</option>
            <option value="09">سبتمبر (09)</option>
            <option value="10">أكتوبر (10)</option>
            <option value="11">نوفمبر (11)</option>
            <option value="12">ديسمبر (12)</option>
          </select>
          <input type="date" id="dayFilter" onchange="renderSection()" title="تصفية بيوم محدد" />
          <button onclick="document.getElementById('dayFilter').value='';renderSection();">كل الأيام</button>
          <button onclick="window.print()">طباعة مختصرة</button>
          <button onclick="lockDoctorSession()">قفل الجلسة</button>
        </div>
      </div>

      <div class="kpi-grid" id="kpiGrid"></div>
      <div class="charts-grid" id="chartsGrid" style="display:none;">
        <div class="chart-card"><canvas id="finChart"></canvas></div>
        <div class="chart-card"><canvas id="appChart"></canvas></div>
      </div>
      <div class="table-wrap">
        <table>
          <thead id="tableHead"></thead>
          <tbody id="tableBody"></tbody>
        </table>
      </div>
    </main>
  </section>

  <!-- Doctor Login Modal -->
  <div class="modal-backdrop" id="doctorModal" role="dialog" aria-modal="true">
    <div class="modal-card">
      <h2>دخول الدكتور</h2>
      <p>أدخل اسم المستخدم وكلمة المرور للوصول إلى الأرباح والمتابعة الكاملة (الافتراضي: doctor / 1234)</p>
      <form id="doctorLoginForm">
        <div class="field">
          <label>اسم المستخدم</label>
          <input type="text" id="doctorUserInput" autocomplete="username" required />
        </div>
        <div class="field">
          <label>كلمة المرور</label>
          <input type="password" id="doctorPassInput" autocomplete="current-password" required />
        </div>
        <div class="modal-error" id="doctorModalError"></div>
        <div class="modal-actions">
          <button type="button" onclick="closeDoctorModal()">إلغاء</button>
          <button type="submit" class="active">دخول</button>
        </div>
      </form>
    </div>
  </div>

  <div class="toast" id="toast"></div>

  <script>
    const STORAGE_KEY = "medical_space_clinic_v2";
    const DAILY_LOG_KEY = "medical_space_daily_snapshots_v1";
    const DOCTOR_CREDS = { user: "doctor", pass: "1234" };
    let doctorUnlocked = false;

    const SECTIONS = [
      { id: "dashboard", name: "لوحة التحكم", sheet: "لوحة التحكم", icon: "📊" },
      { id: "patients", name: "سجل المرضى", sheet: "سجل المرضى", icon: "🧬" },
      { id: "appointments", name: "المواعيد والحجوزات", sheet: "المواعيد والحجوزات", icon: "🩺" },
      { id: "revenue", name: "الإيرادات والفواتير", sheet: "الإيرادات والفواتير", icon: "💳" },
      { id: "expenses", name: "المصروفات", sheet: "المصروفات", icon: "🧾" },
      { id: "inventory", name: "المخزون والمستلزمات", sheet: "المخزون والمستلزمات", icon: "💊" },
      { id: "staff", name: "الأطباء والموظفين", sheet: "الأطباء والموظفين", icon: "👨‍⚕️" }
    ];

    const DEFAULT_DATA = {
      patients: [
        { code: "P-001", name: "أحمد محمد علي", gender: "ذكر", age: 34, phone: "01012345678", date: "2026-12-01", blood: "A+", conditions: "لا يوجد", notes: "متابعة دورية" },
        { code: "P-002", name: "فاطمة حسن محمود", gender: "أنثى", age: 29, phone: "01198765432", date: "2026-12-03", blood: "O+", conditions: "حساسية بنسلين", notes: "" },
        { code: "P-003", name: "خالد إبراهيم سعيد", gender: "ذكر", age: 52, phone: "01234567890", date: "2026-12-05", blood: "B+", conditions: "ضغط دم مرتفع، سكري", notes: "" },
        { code: "P-004", name: "مريم عبدالرحمن طه", gender: "أنثى", age: 41, phone: "01511223344", date: "2026-12-10", blood: "AB-", conditions: "ربو شعبي", notes: "" },
        { code: "P-005", name: "عمر يوسف كمال", gender: "ذكر", age: 8, phone: "01099887766", date: "2026-12-15", blood: "O-", conditions: "لا يوجد", notes: "ولي الأمر: يوسف كمال" },
        { code: "P-006", name: "سلمى محمود عبدالقادر", gender: "أنثى", age: 31, phone: "01022334455", date: "2026-12-16", blood: "A-", conditions: "أنيميا خفيفة", notes: "" },
        { code: "P-007", name: "محمود حسن الدسوقي", gender: "ذكر", age: 60, phone: "01144556677", date: "2026-12-18", blood: "O+", conditions: "قلب وضغط", notes: "متابعة شهرية" },
        { code: "P-008", name: "نورا السيد علام", gender: "أنثى", age: 26, phone: "01277889900", date: "2026-12-20", blood: "B-", conditions: "لا يوجد", notes: "" },
        { code: "P-009", name: "كريم عادل منصور", gender: "ذكر", age: 45, phone: "01566778899", date: "2026-12-22", blood: "AB+", conditions: "دهون ثلاثية", notes: "" },
        { code: "P-010", name: "ليلى مصطفى زكي", gender: "أنثى", age: 5, phone: "01055443322", date: "2026-12-24", blood: "A+", conditions: "حساسية ألبان", notes: "تطعيمات" }
      ],
      appointments: [
        { id: "A-101", date: "2026-12-26", time: "10:00 ص", patientCode: "P-001", patientName: "أحمد محمد علي", doctor: "د. طارق المنشاوي", specialty: "باطنة", type: "كشف جديد", status: "مكتمل", notes: "" },
        { id: "A-102", date: "2026-12-26", time: "10:30 ص", patientCode: "P-002", patientName: "فاطمة حسن محمود", doctor: "د. سارة العشري", specialty: "نساء وتوليد", type: "متابعة", status: "مؤكد", notes: "" },
        { id: "A-103", date: "2026-12-26", time: "11:00 ص", patientCode: "P-003", patientName: "خالد إبراهيم سعيد", doctor: "د. طارق المنشاوي", specialty: "باطنة", type: "استشارة", status: "في الانتظار", notes: "قياس ضغط وسكر" },
        { id: "A-104", date: "2026-12-26", time: "12:00 م", patientCode: "P-006", patientName: "سلمى محمود عبدالقادر", doctor: "د. سارة العشري", specialty: "نساء وتوليد", type: "كشف جديد", status: "مكتمل", notes: "تحاليل صورة دم" },
        { id: "A-105", date: "2026-12-27", time: "01:00 م", patientCode: "P-004", patientName: "مريم عبدالرحمن طه", doctor: "د. عمرو الشهابي", specialty: "صدر وحساسية", type: "كشف جديد", status: "مؤكد", notes: "" },
        { id: "A-106", date: "2026-12-27", time: "02:00 م", patientCode: "P-005", patientName: "عمر يوسف كمال", doctor: "د. ندى فؤاد", specialty: "أطفال", type: "كشف جديد", status: "ملغي", notes: "تم التأجيل" },
        { id: "A-107", date: "2026-12-27", time: "03:00 م", patientCode: "P-007", patientName: "محمود حسن الدسوقي", doctor: "د. طارق المنشاوي", specialty: "باطنة", type: "متابعة", status: "مؤكد", notes: "مراجعة رسم القلب" },
        { id: "A-108", date: "2026-12-28", time: "11:30 ص", patientCode: "P-009", patientName: "كريم عادل منصور", doctor: "د. عمرو الشهابي", specialty: "صدر وحساسية", type: "استشارة", status: "في الانتظار", notes: "" }
      ],
      revenue: [
        { invoice: "INV-001", date: "2026-12-20", patient: "أحمد محمد علي", service: "كشف باطنة", base: 400, discount: 0, method: "نقدي", status: "مدفوع" },
        { invoice: "INV-002", date: "2026-12-21", patient: "فاطمة حسن محمود", service: "متابعة + سونار", base: 550, discount: 50, method: "بطاقة بنكية", status: "مدفوع" },
        { invoice: "INV-003", date: "2026-12-22", patient: "خالد إبراهيم سعيد", service: "استشارة + رسم قلب", base: 350, discount: 0, method: "تأمين طبي", status: "معلق" },
        { invoice: "INV-004", date: "2026-12-24", patient: "مريم عبدالرحمن طه", service: "كشف صدر + جلسة بخار", base: 450, discount: 0, method: "إنستاباي", status: "مدفوع" },
        { invoice: "INV-005", date: "2026-12-25", patient: "سلمى محمود عبدالقادر", service: "كشف نساء + سونار", base: 600, discount: 50, method: "نقدي", status: "مدفوع" },
        { invoice: "INV-006", date: "2026-12-25", patient: "محمود حسن الدسوقي", service: "متابعة باطنة", base: 300, discount: 0, method: "بطاقة بنكية", status: "مدفوع" },
        { invoice: "INV-007", date: "2026-12-26", patient: "نورا السيد علام", service: "كشف جديد", base: 400, discount: 0, method: "إنستاباي", status: "مدفوع" },
        { invoice: "INV-008", date: "2026-12-26", patient: "كريم عادل منصور", service: "استشارة صدر", base: 350, discount: 25, method: "تأمين طبي", status: "معلق" }
      ],
      expenses: [
        { voucher: "EX-01", date: "2026-12-01", category: "إيجار", desc: "إيجار مقر العيادة لشهر ديسمبر", amount: 12000, method: "تحويل بنكي", notes: "" },
        { voucher: "EX-02", date: "2026-12-05", category: "مرافق", desc: "فواتير كهرباء ومياه وإنترنت", amount: 1850, method: "نقدي", notes: "" },
        { voucher: "EX-03", date: "2026-12-10", category: "مستلزمات طبية", desc: "قفازات، سرنجات، كحول، ومطهرات", amount: 3400, method: "بطاقة بنكية", notes: "مخزن المستلزمات" },
        { voucher: "EX-04", date: "2026-12-15", category: "صيانة", desc: "صيانة دورية لجهاز السونار", amount: 1500, method: "نقدي", notes: "" },
        { voucher: "EX-05", date: "2026-12-22", category: "تسويق وطباعة", desc: "بروشورات تعريفية وملفات مرضى", amount: 1250, method: "إنستاباي", notes: "" }
      ],
      inventory: [
        { code: "M-01", name: "قفازات طبية (لاتكس)", category: "مستهلكات", unit: "علبة (100)", qty: 18, minQty: 10, expiry: "2028-05-01" },
        { code: "M-02", name: "سرنجات 5 سم", category: "مستهلكات", unit: "علبة (100)", qty: 6, minQty: 10, expiry: "2029-01-01" },
        { code: "M-03", name: "كحول طبي 70%", category: "تعقيم", unit: "لتر", qty: 12, minQty: 5, expiry: "2027-11-01" },
        { code: "M-04", name: "شاش وقطن طبي", category: "ضمادات", unit: "عبوة", qty: 4, minQty: 8, expiry: "2028-08-01" },
        { code: "M-05", name: "محلول جلسات بخار", category: "أدوية", unit: "عبوة", qty: 22, minQty: 10, expiry: "2027-09-01" },
        { code: "M-06", name: "ورق جهاز رسم قلب", category: "مستلزمات", unit: "رول", qty: 3, minQty: 6, expiry: "2028-12-01" }
      ],
      staff: [
        { code: "S-01", name: "د. طارق المنشاوي", role: "طبيب استشاري", specialty: "باطنة", phone: "01001122334", salary: 15000, days: "السبت، الإثنين، الأربعاء", status: "نشط" },
        { code: "S-02", name: "د. سارة العشري", role: "طبيب أخصائي", specialty: "نساء وتوليد", phone: "01112233445", salary: 12000, days: "الأحد، الثلاثاء، الخميس", status: "نشط" },
        { code: "S-03", name: "د. عمرو الشهابي", role: "طبيب أخصائي", specialty: "صدر وحساسية", phone: "01033445566", salary: 11000, days: "السبت، الثلاثاء", status: "نشط" },
        { code: "S-04", name: "د. ندى فؤاد", role: "طبيب أخصائي", specialty: "أطفال", phone: "01166778899", salary: 10500, days: "الإثنين، الأربعاء", status: "نشط" },
        { code: "S-05", name: "أ. محمد رمضان", role: "استقبال وإدارة", specialty: "إداري", phone: "01223344556", salary: 5500, days: "يومياً ما عدا الجمعة", status: "نشط" },
        { code: "S-06", name: "م. هبة السيد", role: "ممرضة", specialty: "تمريض عام", phone: "01556677889", salary: 4800, days: "يومياً ما عدا الجمعة", status: "نشط" }
      ]
    };

    let state = loadState();
    let currentSection = "dashboard";
    let densityIndex = 1;
    let finChartInstance = null;
    let appChartInstance = null;

    function getTodayISO() {
      const now = new Date();
      const y = now.getFullYear();
      const m = String(now.getMonth() + 1).padStart(2, "0");
      const d = String(now.getDate()).padStart(2, "0");
      return `${y}-${m}-${d}`;
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) return JSON.parse(raw);
      } catch (e) {}
      const clone = structuredClone(DEFAULT_DATA);
      saveState(clone);
      return clone;
    }

    function saveState(data = state) {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
    }

    function getDailyMetrics(today = getTodayISO()) {
      const revRows = state.revenue.filter(r => r.date === today);
      const expRows = state.expenses.filter(r => r.date === today);
      const appRows = state.appointments.filter(r => r.date === today);
      const todayRev = revRows.reduce((s, r) => s + (Number(r.base) - Number(r.discount)), 0);
      const todayExp = expRows.reduce((s, r) => s + Number(r.amount), 0);
      const todayNet = todayRev - todayExp;
      const lowStock = state.inventory.filter(i => Number(i.qty) <= Number(i.minQty)).length;
      return { today, revRows, expRows, appRows, todayRev, todayExp, todayNet, lowStock };
    }

    function saveDailySnapshot() {
      saveState();
      const dm = getDailyMetrics();
      let logs = [];
      try {
        logs = JSON.parse(localStorage.getItem(DAILY_LOG_KEY) || "[]");
      } catch (e) { logs = []; }
      const snapshot = {
        date: dm.today,
        savedAt: new Date().toLocaleTimeString("ar-EG"),
        todayRev: dm.todayRev,
        todayExp: dm.todayExp,
        todayNet: dm.todayNet,
        todayAppointments: dm.appRows.length,
        lowStock: dm.lowStock
      };
      const idx = logs.findIndex(item => item.date === dm.today);
      if (idx >= 0) logs[idx] = snapshot;
      else logs.unshift(snapshot);
      localStorage.setItem(DAILY_LOG_KEY, JSON.stringify(logs));
      toast(`تم حفظ بيانات اليوم (${dm.today}) بنجاح`);
      renderSection();
    }

    function toast(msg) {
      const el = document.getElementById("toast");
      el.textContent = msg;
      el.classList.add("show");
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => el.classList.remove("show"), 2400);
    }

    function seedData() {
      state = structuredClone(DEFAULT_DATA);
      saveState();
      buildOrbitHub();
      renderSection();
      toast("تم ملء البيانات التجريبية بنجاح");
    }

    function clearData() {
      state = { patients: [], appointments: [], revenue: [], expenses: [], inventory: [], staff: [] };
      saveState();
      buildOrbitHub();
      renderSection();
      toast("تم تفريغ جميع السجلات");
    }

    /* Doctor Auth Gate for Central Hub */
    function openDoctorGate() {
      document.getElementById("doctorUserInput").value = "";
      document.getElementById("doctorPassInput").value = "";
      document.getElementById("doctorModalError").textContent = "";
      document.getElementById("doctorModal").classList.add("open");
      setTimeout(() => document.getElementById("doctorUserInput").focus(), 40);
    }

    function closeDoctorModal() {
      document.getElementById("doctorModal").classList.remove("open");
    }

    function lockDoctorSession() {
      doctorUnlocked = false;
      updateHubAuthBadge();
      showHub();
      toast("تم قفل جلسة الدكتور");
    }

    function updateHubAuthBadge() {
      const badge = document.getElementById("hubAuthBadge");
      if (badge) {
        badge.textContent = "🔒 دخول الدكتور";
      }
    }

    document.getElementById("doctorLoginForm").addEventListener("submit", (e) => {
      e.preventDefault();
      const u = document.getElementById("doctorUserInput").value.trim();
      const p = document.getElementById("doctorPassInput").value;
      if (u === DOCTOR_CREDS.user && p === DOCTOR_CREDS.pass) {
        doctorUnlocked = true;
        updateHubAuthBadge();
        closeDoctorModal();
        openWorkspace("dashboard", true);
        toast("مرحباً بك يا دكتور");
      } else {
        document.getElementById("doctorModalError").textContent = "اسم المستخدم أو كلمة المرور غير صحيحة";
      }
    });

    /* Roaming medical & electronic icons */
    const ICON_SVGS = [
      '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M3 12h4l2-6 4 12 2-6h6"/></svg>',
      '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M12 5v14M5 12h14"/></svg>',
      '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="4" y="4" width="16" height="16" rx="3"/><path d="M9 9h6v6H9z"/></svg>',
      '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M7 4c0 5 10 3 10 8s-10 3-10 8M17 4c0 5-10 3-10 8s10 3 10 8"/></svg>',
      '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="3" y="8" width="18" height="8" rx="4"/><line x1="12" y1="8" x2="12" y2="16"/></svg>'
    ];

    function renderRoamingIcons() {
      const counts = [10, 18, 28];
      const labels = ["هادئ", "متوسط", "كثيف"];
      document.getElementById("densityBtn").textContent = `كثافة الرموز: ${labels[densityIndex]}`;
      const layer = document.getElementById("roaming-bg");
      layer.innerHTML = "";
      const total = counts[densityIndex];
      for (let i = 0; i < total; i++) {
        const div = document.createElement("div");
        div.className = "roaming-icon";
        div.innerHTML = ICON_SVGS[i % ICON_SVGS.length];
        div.style.left = `${(i * 19 + 7) % 94}%`;
        div.style.top = `${(i * 29 + 11) % 90}%`;
        div.style.setProperty("--sz", `${28 + (i % 4) * 10}px`);
        div.style.setProperty("--op", `${0.14 + (i % 3) * 0.08}`);
        div.style.setProperty("--dur", `${22 + (i % 5) * 6}s`);
        div.style.setProperty("--delay", `${-(i % 7) * 2}s`);
        div.style.setProperty("--dx", `${(i % 2 === 0 ? 1 : -1) * (55 + (i % 4) * 25)}px`);
        div.style.setProperty("--dy", `${(i % 3 === 0 ? -1 : 1) * (45 + (i % 3) * 25)}px`);
        div.style.setProperty("--rot", `${(i % 2 === 0 ? 1 : -1) * 35}deg`);
        layer.appendChild(div);
      }
    }

    function togglePause() {
      const paused = document.body.classList.toggle("paused");
      document.getElementById("pauseBtn").textContent = paused ? "تشغيل الحركة" : "إيقاف الحركة";
    }

    function cycleDensity() {
      densityIndex = (densityIndex + 1) % 3;
      renderRoamingIcons();
    }

    /* Orbit Hub with continuous connecting line + moving light beam from center to each icon */
    function buildOrbitHub() {
      const stage = document.getElementById("orbitStage");
      const svg = document.getElementById("laserSvg");
      stage.querySelectorAll(".orbit-node").forEach(n => n.remove());
      svg.querySelectorAll(".laser-line-solid, .laser-line, .laser-beam").forEach(n => n.remove());

      const radius = 275;
      const cx = 380, cy = 380;
      const counts = {
        dashboard: 7,
        patients: state.patients.length,
        appointments: state.appointments.length,
        revenue: state.revenue.length,
        expenses: state.expenses.length,
        inventory: state.inventory.length,
        staff: state.staff.length
      };

      SECTIONS.forEach((sec, idx) => {
        const angle = (idx / SECTIONS.length) * Math.PI * 2 - Math.PI / 2;
        const x = Math.cos(angle) * radius;
        const y = Math.sin(angle) * radius;
        const tx = cx + x;
        const ty = cy + y;

        // Solid glowing line connecting center to icon
        const solidLine = document.createElementNS("http://www.w3.org/2000/svg", "line");
        solidLine.setAttribute("x1", cx);
        solidLine.setAttribute("y1", cy);
        solidLine.setAttribute("x2", tx);
        solidLine.setAttribute("y2", ty);
        solidLine.setAttribute("class", "laser-line-solid");
        svg.appendChild(solidLine);

        // Animated dashed guide line
        const baseLine = document.createElementNS("http://www.w3.org/2000/svg", "line");
        baseLine.setAttribute("x1", cx);
        baseLine.setAttribute("y1", cy);
        baseLine.setAttribute("x2", tx);
        baseLine.setAttribute("y2", ty);
        baseLine.setAttribute("class", "laser-line");
        svg.appendChild(baseLine);

        // Travelling light pulse from center outward to icon
        const beam = document.createElementNS("http://www.w3.org/2000/svg", "line");
        beam.setAttribute("x1", cx);
        beam.setAttribute("y1", cy);
        beam.setAttribute("x2", tx);
        beam.setAttribute("y2", ty);
        beam.setAttribute("class", "laser-beam");
        beam.style.setProperty("--beam-dur", `${2.4 + (idx % 3) * 0.45}s`);
        beam.style.setProperty("--beam-delay", `${-(idx * 0.35)}s`);
        svg.appendChild(beam);

        const node = document.createElement("div");
        node.className = "orbit-node";
        node.style.setProperty("--x", `${x}px`);
        node.style.setProperty("--y", `${y}px`);
        node.innerHTML = `<span class="icon">${sec.icon}</span><div class="title">${sec.name}</div><div class="count">${counts[sec.id]} سجل</div>`;
        node.onclick = () => openWorkspace(sec.id, false);
        stage.appendChild(node);
      });
      updateHubAuthBadge();
    }

    function showHub() {
      doctorUnlocked = false;
      updateHubAuthBadge();
      document.getElementById("workspace-view").classList.remove("active");
      document.getElementById("hub-view").style.display = "flex";
      buildOrbitHub();
    }

    function openWorkspace(sectionId, viaDoctorGate = false) {
      if (sectionId === "dashboard" && !viaDoctorGate && !doctorUnlocked) {
        currentSection = sectionId;
        doctorUnlocked = false;
      } else {
        currentSection = sectionId;
      }
      document.getElementById("hub-view").style.display = "none";
      document.getElementById("workspace-view").classList.add("active");
      const secObj = SECTIONS.find(s => s.id === sectionId);
      const modeText = sectionId === "dashboard" && doctorUnlocked
        ? " — عرض الدكتور والأرباح"
        : (sectionId === "dashboard" ? ` — متابعة اليوم (${getTodayISO()})` : "");
      document.getElementById("currentPageTitle").textContent = `${secObj ? secObj.icon + " " + secObj.name : "القسم"}${modeText}`;
      populateYearFilter();
      buildSidebarNav();
      buildForm();
      renderSection();
    }

    function populateYearFilter() {
      const sel = document.getElementById("yearFilter");
      const years = new Set(["2026"]);
      state.revenue.forEach(r => r.date && years.add(r.date.slice(0, 4)));
      state.expenses.forEach(r => r.date && years.add(r.date.slice(0, 4)));
      state.appointments.forEach(r => r.date && years.add(r.date.slice(0, 4)));
      const prev = sel.value || "all";
      const sorted = Array.from(years).sort().reverse();
      sel.innerHTML = `<option value="all">كل السنوات</option>` + sorted.map(y => `<option value="${y}">${y}</option>`).join("");
      sel.value = sorted.includes(prev) || prev === "all" ? prev : "all";
    }

    function matchesPeriod(dateStr) {
      if (!doctorUnlocked || currentSection !== "dashboard") return true;
      const y = document.getElementById("yearFilter").value;
      const m = document.getElementById("monthFilter").value;
      const d = document.getElementById("dayFilter").value;
      if (d) return dateStr === d;
      if (y !== "all" && (!dateStr || !dateStr.startsWith(y))) return false;
      if (m !== "all" && (!dateStr || dateStr.slice(5, 7) !== m)) return false;
      return true;
    }

    function buildSidebarNav() {
      const nav = document.getElementById("sidebarNav");
      nav.innerHTML = "";
      SECTIONS.forEach(sec => {
        const btn = document.createElement("button");
        btn.className = `nav-btn ${sec.id === currentSection ? "active" : ""}`;
        btn.textContent = `${sec.icon} ${sec.name}`;
        btn.onclick = () => {
          if (sec.id === "dashboard") {
            doctorUnlocked = false;
          }
          openWorkspace(sec.id, false);
        };
        nav.appendChild(btn);
      });
    }

    function getMetrics() {
      const revRows = state.revenue.filter(r => matchesPeriod(r.date));
      const expRows = state.expenses.filter(r => matchesPeriod(r.date));
      const appRows = state.appointments.filter(r => matchesPeriod(r.date));

      const rev = revRows.reduce((s, r) => s + (Number(r.base) - Number(r.discount)), 0);
      const exp = expRows.reduce((s, r) => s + Number(r.amount), 0);
      const net = rev - exp;
      const margin = rev > 0 ? ((net / rev) * 100).toFixed(1) + "%" : "0.0%";
      const confirmed = appRows.filter(a => a.status === "مكتمل" || a.status === "مؤكد").length;
      const lowStock = state.inventory.filter(i => Number(i.qty) <= Number(i.minQty)).length;
      const salaries = state.staff.reduce((s, r) => s + Number(r.salary), 0);
      return { patients: state.patients.length, rev, exp, net, margin, confirmed, lowStock, salaries, appRows };
    }

    function buildForm() {
      const form = document.getElementById("dynamicForm");
      const panel = document.getElementById("formPanel");
      const today = getTodayISO();
      const configs = {
        patients: [
          ["code", "كود المريض", "P-011"], ["name", "الاسم الكامل", ""], ["gender", "النوع", "ذكر,أنثى"],
          ["age", "العمر", "30"], ["phone", "رقم الهاتف", "010..."], ["blood", "فصيلة الدم", "O+"],
          ["conditions", "الأمراض المزمنة", "لا يوجد"]
        ],
        appointments: [
          ["id", "رقم الحجز", "A-109"], ["date", "التاريخ", today], ["time", "الوقت", "12:00 م"],
          ["patientName", "اسم المريض", ""], ["doctor", "الطبيب", "د. طارق المنشاوي"],
          ["type", "نوع الزيارة", "كشف جديد,استشارة,متابعة,طوارئ"],
          ["status", "الحالة", "مؤكد,مكتمل,في الانتظار,ملغي"]
        ],
        revenue: [
          ["invoice", "رقم الفاتورة", "INV-009"], ["date", "التاريخ", today], ["patient", "اسم المريض", ""],
          ["service", "الخدمة", "كشف جديد"], ["base", "القيمة الأساسية", "400"], ["discount", "الخصم", "0"],
          ["method", "طريقة الدفع", "نقدي,بطاقة بنكية,إنستاباي,تأمين طبي"], ["status", "حالة الدفع", "مدفوع,معلق"]
        ],
        expenses: [
          ["voucher", "رقم السند", "EX-06"], ["date", "التاريخ", today], ["category", "البند", "مستلزمات طبية"],
          ["desc", "الوصف", ""], ["amount", "المبلغ", "1000"], ["method", "طريقة الدفع", "نقدي,بطاقة بنكية,إنستاباي,تحويل بنكي"]
        ],
        inventory: [
          ["code", "كود الصنف", "M-07"], ["name", "اسم الصنف", ""], ["category", "التصنيف", "مستهلكات"],
          ["unit", "الوحدة", "علبة"], ["qty", "الكمية الحالية", "10"], ["minQty", "الحد الأدنى", "5"],
          ["expiry", "الصلاحية", "2028-12-01"]
        ],
        staff: [
          ["code", "الكود", "S-07"], ["name", "الاسم الكامل", ""], ["role", "المسمى الوظيفي", "طبيب أخصائي"],
          ["specialty", "التخصص", "باطنة"], ["phone", "رقم الهاتف", "010..."], ["salary", "الراتب", "8000"],
          ["status", "الحالة", "نشط,إجازة"]
        ]
      };

      const fields = configs[currentSection];
      if (!fields) {
        panel.style.display = "none";
        return;
      }
      panel.style.display = "block";
      form.innerHTML = fields.map(([key, label, ph]) => {
        if (ph.includes(",")) {
          const opts = ph.split(",").map(o => `<option value="${o}">${o}</option>`).join("");
          return `<div class="field"><label>${label}</label><select name="${key}">${opts}</select></div>`;
        }
        return `<div class="field"><label>${label}</label><input name="${key}" value="${key === "date" ? ph : ""}" placeholder="${ph}" required /></div>`;
      }).join("") + `<button type="submit" class="active" style="width:100%;margin-top:6px;">حفظ السجل</button>`;

      form.onsubmit = (e) => {
        e.preventDefault();
        const fd = new FormData(form);
        const rec = Object.fromEntries(fd.entries());
        ["age", "base", "discount", "amount", "qty", "minQty", "salary"].forEach(k => {
          if (k in rec) rec[k] = Number(rec[k]) || 0;
        });
        if (currentSection === "patients") rec.date = getTodayISO();
        state[currentSection].push(rec);
        saveState();
        form.reset();
        renderSection();
        toast("تمت إضافة السجل وحفظه");
      };
    }

    function renderSection() {
      const isDoctorDash = currentSection === "dashboard" && doctorUnlocked;
      const isStaffDash = currentSection === "dashboard" && !doctorUnlocked;
      const ownerBar = document.getElementById("ownerBar");
      const saveDailyBtn = document.getElementById("saveDailyBtn");
      ownerBar.style.display = isDoctorDash ? "flex" : "none";
      saveDailyBtn.style.display = isStaffDash ? "inline-flex" : "none";

      const m = getMetrics();
      const dm = getDailyMetrics();
      const q = (document.getElementById("searchInput").value || "").trim().toLowerCase();
      const kpiGrid = document.getElementById("kpiGrid");
      const chartsGrid = document.getElementById("chartsGrid");
      const thead = document.getElementById("tableHead");
      const tbody = document.getElementById("tableBody");

      if (isDoctorDash) {
        kpiGrid.innerHTML = [
          ["صافي الربح (للفترة)", m.net.toLocaleString() + " ج.م"],
          ["إجمالي الإيرادات", m.rev.toLocaleString() + " ج.م"],
          ["إجمالي المصروفات", m.exp.toLocaleString() + " ج.م"],
          ["نسبة صافي الربح", m.margin],
          ["إجمالي المرضى", m.patients],
          ["حجوزات مؤكدة/مكتملة", m.confirmed],
          ["مخزون منخفض", m.lowStock],
          ["إجمالي الرواتب", m.salaries.toLocaleString() + " ج.م"]
        ].map(([l, v]) => `<div class="kpi-card"><div class="lbl">${l}</div><div class="val">${v}</div></div>`).join("");
      } else if (isStaffDash) {
        kpiGrid.innerHTML = [
          [`إيرادات اليوم (${dm.today})`, dm.todayRev.toLocaleString() + " ج.م"],
          [`مصروفات اليوم (${dm.today})`, dm.todayExp.toLocaleString() + " ج.م"],
          ["صافي اليوم", dm.todayNet.toLocaleString() + " ج.م"],
          ["المخزون المنخفض", dm.lowStock],
          ["مواعيد اليوم", dm.appRows.length],
          ["إجمالي المرضى", m.patients]
        ].map(([l, v]) => `<div class="kpi-card"><div class="lbl">${l}</div><div class="val">${v}</div></div>`).join("");
      } else {
        kpiGrid.innerHTML = [
          ["إجمالي الإيرادات", m.rev.toLocaleString() + " ج.م"],
          ["إجمالي المصروفات", m.exp.toLocaleString() + " ج.م"],
          ["إجمالي المرضى", m.patients],
          ["حجوزات مؤكدة/مكتملة", m.confirmed],
          ["مخزون منخفض", m.lowStock],
          ["إجمالي الرواتب", m.salaries.toLocaleString() + " ج.م"]
        ].map(([l, v]) => `<div class="kpi-card"><div class="lbl">${l}</div><div class="val">${v}</div></div>`).join("");
      }

      chartsGrid.style.display = isDoctorDash ? "grid" : "none";
      if (isDoctorDash) renderCharts(m);

      document.getElementById("sidebarStats").innerHTML = `
        <div>إيرادات اليوم: <strong>${dm.todayRev.toLocaleString()} ج.م</strong></div>
        <div>مصروفات اليوم: <strong>${dm.todayExp.toLocaleString()} ج.م</strong></div>
        <div>المخزون المنخفض: <strong>${dm.lowStock}</strong></div>
        <div>المرضى: <strong>${m.patients}</strong></div>
      `;

      const schemas = {
        dashboard: isDoctorDash
          ? {
              cols: ["التاريخ", "البند", "النوع", "المبلغ (ج.م)", "الحالة"],
              rows: [
                ...state.revenue.filter(r => matchesPeriod(r.date)).map(r => [r.date, `${r.invoice} - ${r.patient}`, "إيراد", r.base - r.discount, r.status]),
                ...state.expenses.filter(r => matchesPeriod(r.date)).map(r => [r.date, `${r.voucher} - ${r.category}`, "مصروف", -Number(r.amount), "مسجل"])
              ].sort((a, b) => (b[0] || "").localeCompare(a[0] || ""))
            }
          : {
              cols: ["التاريخ", "البند / البيان", "النوع", "المبلغ / الكمية", "الحالة"],
              rows: [
                ...dm.revRows.map(r => [r.date, `${r.invoice} - ${r.patient} (${r.service})`, "إيراد اليوم", r.base - r.discount, r.status]),
                ...dm.expRows.map(r => [r.date, `${r.voucher} - ${r.category}: ${r.desc}`, "مصروف اليوم", -Number(r.amount), "مسجل"]),
                ...state.inventory.filter(i => Number(i.qty) <= Number(i.minQty)).map(i => [dm.today, `${i.code} - ${i.name}`, "مخزون منخفض", `${i.qty} / ${i.minQty}`, "منخفض"])
              ]
            },
        patients: {
          cols: ["الكود", "الاسم", "النوع", "العمر", "الهاتف", "فصيلة الدم", "الأمراض/الحساسية", "حذف"],
          rows: state.patients.map((r, i) => [r.code, r.name, r.gender, r.age, r.phone, r.blood, r.conditions || "-", i])
        },
        appointments: {
          cols: ["الحجز", "التاريخ", "الوقت", "المريض", "الطبيب", "التخصص", "النوع", "الحالة", "حذف"],
          rows: state.appointments.map((r, i) => [r.id, r.date, r.time, r.patientName, r.doctor, r.specialty || "-", r.type, r.status, i])
        },
        revenue: {
          cols: ["الفاتورة", "التاريخ", "المريض", "الخدمة", "الأساسي", "الخصم", "الإجمالي", "الدفع", "حذف"],
          rows: state.revenue.map((r, i) => [r.invoice, r.date, r.patient, r.service, r.base, r.discount, r.base - r.discount, r.method, i])
        },
        expenses: {
          cols: ["السند", "التاريخ", "البند", "الوصف", "المبلغ", "الدفع", "حذف"],
          rows: state.expenses.map((r, i) => [r.voucher, r.date, r.category, r.desc, r.amount, r.method, i])
        },
        inventory: {
          cols: ["الكود", "الصنف", "التصنيف", "الوحدة", "الكمية", "الحد الأدنى", "الصلاحية", "الحالة", "حذف"],
          rows: state.inventory.map((r, i) => [r.code, r.name, r.category, r.unit, r.qty, r.minQty, r.expiry, r.qty <= r.minQty ? "منخفض" : "متوفر", i])
        },
        staff: {
          cols: ["الكود", "الاسم", "المسمى", "التخصص", "الهاتف", "الراتب", "الحالة", "حذف"],
          rows: state.staff.map((r, i) => [r.code, r.name, r.role, r.specialty, r.phone, r.salary, r.status, i])
        }
      };

      const sc = schemas[currentSection];
      thead.innerHTML = `<tr>${sc.cols.map(c => `<th>${c}</th>`).join("")}</tr>`;
      const filtered = sc.rows.filter(row => !q || row.join(" ").toLowerCase().includes(q));

      tbody.innerHTML = filtered.map(row => {
        const tds = row.map((cell, idx) => {
          if (idx === row.length - 1 && currentSection !== "dashboard") {
            return `<td><button onclick="deleteRow('${currentSection}', ${cell})">حذف</button></td>`;
          }
          if (cell === "مكتمل" || cell === "متوفر" || cell === "نشط" || cell === "مدفوع" || cell === "جاهز" || cell === "إيراد" || cell === "إيراد اليوم") {
            return `<td><span class="badge ok">${cell}</span></td>`;
          }
          if (cell === "في الانتظار" || cell === "مؤكد" || cell === "معلق" || cell === "مسجل") {
            return `<td><span class="badge warn">${cell}</span></td>`;
          }
          if (cell === "ملغي" || cell === "منخفض" || cell === "مصروف" || cell === "مصروف اليوم" || cell === "مخزون منخفض") {
            return `<td><span class="badge bad">${cell}</span></td>`;
          }
          return `<td>${cell}</td>`;
        }).join("");
        return `<tr>${tds}</tr>`;
      }).join("");
    }

    function deleteRow(section, index) {
      state[section].splice(index, 1);
      saveState();
      renderSection();
      toast("تم حذف السجل");
    }

    function renderCharts(m) {
      if (finChartInstance) finChartInstance.destroy();
      if (appChartInstance) appChartInstance.destroy();

      finChartInstance = new Chart(document.getElementById("finChart"), {
        type: "bar",
        data: {
          labels: ["الإيرادات", "المصروفات", "صافي الربح"],
          datasets: [{
            label: "ج.م",
            data: [m.rev, m.exp, m.net],
            backgroundColor: ["#22d3ee", "#f87171", "#34d399"]
          }]
        },
        options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { display: false } } }
      });

      const statusCounts = ["مؤكد", "مكتمل", "في الانتظار", "ملغي"].map(
        st => m.appRows.filter(a => a.status === st).length
      );
      appChartInstance = new Chart(document.getElementById("appChart"), {
        type: "doughnut",
        data: {
          labels: ["مؤكد", "مكتمل", "في الانتظار", "ملغي"],
          datasets: [{
            data: statusCounts,
            backgroundColor: ["#38bdf8", "#34d399", "#fbbf24", "#f87171"]
          }]
        },
        options: { responsive: true, maintainAspectRatio: false }
      });
    }

    function exportExcel() {
      const wb = XLSX.utils.book_new();
      const m = getMetrics();
      const dashSheet = XLSX.utils.aoa_to_sheet([
        ["المؤشر", "القيمة"],
        ["إجمالي المرضى", m.patients],
        ["إجمالي الإيرادات", m.rev],
        ["إجمالي المصروفات", m.exp],
        ["صافي الربح", m.net],
        ["حجوزات مؤكدة/مكتملة", m.confirmed],
        ["مخزون منخفض", m.lowStock],
        ["إجمالي الرواتب", m.salaries]
      ]);
      XLSX.utils.book_append_sheet(wb, dashSheet, "لوحة التحكم");
      XLSX.utils.book_append_sheet(wb, XLSX.utils.json_to_sheet(state.patients), "سجل المرضى");
      XLSX.utils.book_append_sheet(wb, XLSX.utils.json_to_sheet(state.appointments), "المواعيد والحجوزات");
      XLSX.utils.book_append_sheet(wb, XLSX.utils.json_to_sheet(state.revenue), "الإيرادات والفواتير");
      XLSX.utils.book_append_sheet(wb, XLSX.utils.json_to_sheet(state.expenses), "المصروفات");
      XLSX.utils.book_append_sheet(wb, XLSX.utils.json_to_sheet(state.inventory), "المخزون والمستلزمات");
      XLSX.utils.book_append_sheet(wb, XLSX.utils.json_to_sheet(state.staff), "الأطباء والموظفين");
      XLSX.writeFile(wb, "نظام_إدارة_العيادات_الطبية.xlsx");
      toast("تم تصدير ملف Excel بنجاح");
    }

    document.getElementById("excelInput").addEventListener("change", async (e) => {
      const file = e.target.files[0];
      if (!file) return;
      const buf = await file.arrayBuffer();
      const wb = XLSX.read(buf);
      const map = [
        ["سجل المرضى", "patients"],
        ["المواعيد والحجوزات", "appointments"],
        ["الإيرادات والفواتير", "revenue"],
        ["المصروفات", "expenses"],
        ["المخزون والمستلزمات", "inventory"],
        ["الأطباء والموظفين", "staff"]
      ];
      map.forEach(([sheetName, key]) => {
        if (wb.Sheets[sheetName]) {
          state[key] = XLSX.utils.sheet_to_json(wb.Sheets[sheetName]);
        }
      });
      saveState();
      buildOrbitHub();
      renderSection();
      toast("تم استيراد بيانات Excel");
    });

    renderRoamingIcons();
    buildOrbitHub();
  </script>
</body>
</html>