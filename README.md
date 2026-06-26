<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>商談枠調整管理</title>
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  :root {
    --bg: #ffffff;
    --bg2: #f5f5f3;
    --bg3: #eeede8;
    --text: #1a1a18;
    --text2: #6b6b67;
    --text3: #9b9b97;
    --border: rgba(0,0,0,0.12);
    --border2: rgba(0,0,0,0.22);
    --radius: 8px;
    --radius-lg: 12px;
  }
  @media (prefers-color-scheme: dark) {
    :root {
      --bg: #1e1e1c;
      --bg2: #2a2a28;
      --bg3: #333331;
      --text: #f0efe8;
      --text2: #9b9b97;
      --text3: #6b6b67;
      --border: rgba(255,255,255,0.1);
      --border2: rgba(255,255,255,0.2);
    }
    .s-done { background:#17340a!important;color:#97C459!important; }
    .s-wait { background:#042C53!important;color:#85B7EB!important; }
    .s-cancel { background:#501313!important;color:#F09595!important; }
    .s-pending { background:#412402!important;color:#EF9F27!important; }
    .s-ng { background:#2C2C2A!important;color:#B4B2A9!important; }
    .s-change { background:#2A1A42!important;color:#C09BF0!important; }
  }

  body { font-family: -apple-system, BlinkMacSystemFont, "Hiragino Sans", "Hiragino Kaku Gothic ProN", Meiryo, sans-serif; background: var(--bg3); color: var(--text); min-height: 100vh; padding: 20px 16px 40px; font-size: 14px; }

  .container { max-width: 960px; margin: 0 auto; }

  .page-header { margin-bottom: 20px; }
  .page-title { font-size: 20px; font-weight: 600; color: var(--text); display: flex; align-items: center; gap: 8px; }
  .page-title svg { width: 22px; height: 22px; stroke: var(--text2); flex-shrink: 0; }
  .page-sub { font-size: 12px; color: var(--text2); margin-top: 4px; }

  .summary { display: grid; grid-template-columns: repeat(auto-fit, minmax(100px, 1fr)); gap: 8px; margin-bottom: 16px; }
  .stat { background: var(--bg); border: 0.5px solid var(--border); border-radius: var(--radius); padding: 10px 12px; cursor: pointer; transition: border-color 0.15s; }
  .stat:hover, .stat.active { border-color: var(--border2); }
  .stat-label { font-size: 11px; color: var(--text2); margin-bottom: 3px; }
  .stat-num { font-size: 22px; font-weight: 600; color: var(--text); }

  .toolbar { display: flex; gap: 8px; align-items: center; margin-bottom: 12px; flex-wrap: wrap; }
  .search-wrap { flex: 1; min-width: 180px; position: relative; }
  .search-wrap svg { position: absolute; left: 9px; top: 50%; transform: translateY(-50%); width: 15px; height: 15px; stroke: var(--text3); pointer-events: none; }
  .search-wrap input { width: 100%; padding: 7px 10px 7px 30px; font-size: 13px; border: 0.5px solid var(--border); border-radius: var(--radius); background: var(--bg); color: var(--text); outline: none; }
  .search-wrap input:focus { border-color: var(--border2); }

  .btn { display: inline-flex; align-items: center; gap: 5px; padding: 7px 13px; font-size: 13px; border: 0.5px solid var(--border2); border-radius: var(--radius); background: var(--bg); color: var(--text); cursor: pointer; white-space: nowrap; transition: background 0.1s; }
  .btn:hover { background: var(--bg2); }
  .btn svg { width: 14px; height: 14px; stroke: currentColor; flex-shrink: 0; }
  .btn-primary { background: var(--text); color: var(--bg); border-color: var(--text); }
  .btn-primary:hover { opacity: 0.82; }
  .btn-danger { color: #A32D2D; border-color: rgba(163,45,45,0.3); }
  .btn-danger:hover { background: #FCEBEB; }

  .table-card { background: var(--bg); border: 0.5px solid var(--border); border-radius: var(--radius-lg); overflow: hidden; }
  table { width: 100%; border-collapse: collapse; table-layout: fixed; }
  th { font-size: 11px; font-weight: 500; color: var(--text2); text-align: left; padding: 9px 10px; background: var(--bg2); border-bottom: 0.5px solid var(--border); cursor: pointer; user-select: none; white-space: nowrap; }
  th.no-sort { cursor: default; }
  td { padding: 7px 10px; font-size: 13px; border-bottom: 0.5px solid var(--border); vertical-align: middle; }
  tr:last-child td { border-bottom: none; }
  tbody tr:hover td { background: var(--bg2); }
  tbody tr.new-row td { animation: highlightNew 2s ease forwards; }
  @keyframes highlightNew { 0%,40% { background: #EAF3DE; } 100% { background: transparent; } }

  .col-no { width: 36px; }
  .col-client { width: 22%; }
  .col-staff { width: 19%; }
  .col-status { width: 29%; }
  .col-date { width: 13%; }
  .col-memo { width: 18%; }
  .col-act { width: 42px; }

  input[type="text"], input[type="date"] {
    width: 100%; padding: 4px 6px; font-size: 12px;
    border: 0.5px solid transparent; border-radius: 4px;
    background: transparent; color: var(--text); outline: none;
    font-family: inherit;
  }
  input[type="text"]:hover, input[type="date"]:hover { border-color: var(--border); background: var(--bg2); }
  input[type="text"]:focus, input[type="date"]:focus { border-color: var(--border2); background: var(--bg); }

  select {
    width: 100%; padding: 4px 6px; font-size: 12px;
    border: 0.5px solid var(--border); border-radius: 4px;
    background: var(--bg2); color: var(--text); outline: none;
    font-family: inherit; cursor: pointer;
  }
  select:focus { border-color: var(--border2); }

  .badge { display: inline-flex; align-items: center; gap: 4px; padding: 2px 8px; border-radius: 99px; font-size: 11px; font-weight: 500; margin-top: 3px; white-space: nowrap; }
  .s-done { background:#EAF3DE; color:#3B6D11; }
  .s-wait { background:#E6F1FB; color:#185FA5; }
  .s-cancel { background:#FCEBEB; color:#A32D2D; }
  .s-pending { background:#FAEEDA; color:#854F0B; }
  .s-ng { background:#F1EFE8; color:#5F5E5A; }
  .s-change { background:#F0EAFA; color:#6B3FAB; }

  .del-btn { background: none; border: none; cursor: pointer; color: var(--text3); padding: 4px; border-radius: 4px; display: flex; align-items: center; transition: color 0.1s, background 0.1s; }
  .del-btn:hover { color: #A32D2D; background: #FCEBEB; }
  .del-btn svg { width: 15px; height: 15px; stroke: currentColor; }

  .quick-add { display: flex; gap: 6px; align-items: center; padding: 9px 10px; border-top: 0.5px solid var(--border); flex-wrap: wrap; background: var(--bg2); }
  .quick-add input { background: var(--bg); border: 0.5px solid var(--border); border-radius: 4px; }
  .quick-add input:focus { border-color: var(--border2); }
  .q-client { flex: 1; min-width: 100px; }
  .q-staff { flex: 1; min-width: 80px; }
  .q-status { width: 150px; }
  .q-date { width: 130px; }
  .q-memo { flex: 1; min-width: 80px; }

  .empty-state { text-align: center; padding: 3rem 1rem; color: var(--text3); }
  .empty-state svg { width: 36px; height: 36px; stroke: var(--text3); margin: 0 auto 10px; display: block; opacity: 0.5; }

  .toast { position: fixed; bottom: 20px; right: 20px; background: var(--text); color: var(--bg); padding: 9px 16px; border-radius: var(--radius); font-size: 13px; opacity: 0; transition: opacity 0.3s; pointer-events: none; z-index: 999; box-shadow: 0 2px 12px rgba(0,0,0,0.2); }
  .no-num { color: var(--text3); font-size: 11px; text-align: center; }

  .filter-pills { display: flex; gap: 6px; flex-wrap: wrap; margin-bottom: 12px; }
  .pill { padding: 4px 11px; border-radius: 99px; font-size: 12px; border: 0.5px solid var(--border); background: var(--bg); color: var(--text2); cursor: pointer; transition: all 0.1s; }
  .pill:hover, .pill.active { background: var(--text); color: var(--bg); border-color: var(--text); }

  .sort-arrow { font-size: 10px; opacity: 0.6; }
</style>
</head>
<body>
<div class="container">
  <div class="page-header">
    <div class="page-title">
      <svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg>
      商談枠調整管理
    </div>
    <div class="page-sub">データはこのブラウザに保存されます（localStorage）</div>
  </div>

  <div class="summary" id="summary"></div>

  <div class="filter-pills" id="filter-pills"></div>

  <div class="toolbar">
    <div class="search-wrap">
      <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
      <input type="text" id="search" placeholder="お客様名・担当者名で検索...">
    </div>
    <button class="btn" onclick="exportCSV()">
      <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
      CSVで出力
    </button>
    <button class="btn btn-danger" onclick="clearAll()">
      <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="3 6 5 6 21 6"/><path d="M19 6l-1 14a2 2 0 0 1-2 2H8a2 2 0 0 1-2-2L5 6"/><path d="M10 11v6"/><path d="M14 11v6"/></svg>
      全削除
    </button>
    <button class="btn btn-primary" onclick="addRow()">
      <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
      新規追加
    </button>
  </div>

  <div class="table-card">
    <table>
      <thead>
        <tr>
          <th class="col-no no-sort">#</th>
          <th class="col-client" onclick="sortBy('client')">お客様名 <span class="sort-arrow" id="sa-client"></span></th>
          <th class="col-staff" onclick="sortBy('staff')">担当者名 <span class="sort-arrow" id="sa-staff"></span></th>
          <th class="col-status" onclick="sortBy('status')">ステータス <span class="sort-arrow" id="sa-status"></span></th>
          <th class="col-date" onclick="sortBy('date')">日付 <span class="sort-arrow" id="sa-date"></span></th>
          <th class="col-memo no-sort">メモ</th>
          <th class="col-act no-sort"></th>
        </tr>
      </thead>
      <tbody id="tbody"></tbody>
    </table>
    <div class="quick-add">
      <input type="text" class="q-client" id="q-client" placeholder="お客様名" onkeydown="qEnter(event)">
      <input type="text" class="q-staff" id="q-staff" placeholder="担当者名" onkeydown="qEnter(event)">
      <select class="q-status" id="q-status">
        <option value="未対応">未対応</option>
        <option value="返信待ち">返信待ち</option>
        <option value="完了">完了</option>
        <option value="キャンセル">キャンセル</option>
        <option value="完了→調整不可">完了→調整不可</option>
        <option value="お客様都合日程変更">お客様都合日程変更</option>
      </select>
      <input type="date" class="q-date" id="q-date">
      <input type="text" class="q-memo" id="q-memo" placeholder="メモ" onkeydown="qEnter(event)">
      <button class="btn" onclick="quickAdd()">
        <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
        追加
      </button>
    </div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
const STORAGE_KEY = "shodan_kanri_v1";
const STATUSES = [
  { value:"完了",              cls:"s-done",    dot:"●" },
  { value:"返信待ち",          cls:"s-wait",    dot:"◐" },
  { value:"キャンセル",        cls:"s-cancel",  dot:"✕" },
  { value:"未対応",            cls:"s-pending", dot:"○" },
  { value:"完了→調整不可",     cls:"s-ng",      dot:"▪" },
  { value:"お客様都合日程変更", cls:"s-change",  dot:"↺" },
];

let rows = [], nextId = 1, filterStatus = "全て", sortKey = "id", sortDir = 1, pendingNew = null;

function load() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (raw) { const d = JSON.parse(raw); rows = d.rows || []; nextId = d.nextId || rows.length + 1; }
    else {
      rows = [
        { id:1, client:"山田製作所", staff:"田中 一郎", status:"返信待ち", date:"", memo:"" },
        { id:2, client:"鈴木商事",   staff:"佐藤 花子", status:"完了",     date:"", memo:"" },
        { id:3, client:"東京テクノ", staff:"高橋 次郎", status:"未対応",   date:"", memo:"" },
      ];
      nextId = 4;
    }
  } catch(e) {}
  render();
}

function save() {
  try { localStorage.setItem(STORAGE_KEY, JSON.stringify({ rows, nextId })); } catch(e) {}
}

function getSD(v) { return STATUSES.find(s => s.value === v) || STATUSES[3]; }
function esc(s) { return (s||"").replace(/&/g,"&amp;").replace(/"/g,"&quot;").replace(/</g,"&lt;").replace(/>/g,"&gt;"); }

function render() {
  const q = (document.getElementById("search")?.value || "").trim().toLowerCase();
  let list = rows.filter(r => {
    if (filterStatus !== "全て" && r.status !== filterStatus) return false;
    if (q && !(r.client||"").toLowerCase().includes(q) && !(r.staff||"").toLowerCase().includes(q)) return false;
    return true;
  }).slice().sort((a,b) => {
    if (sortKey === "id") return (a.id - b.id) * sortDir;
    return ((a[sortKey]||"").localeCompare(b[sortKey]||"","ja")) * sortDir;
  });

  const tbody = document.getElementById("tbody");
  if (!list.length) {
    tbody.innerHTML = `<tr><td colspan="7"><div class="empty-state">
      <svg viewBox="0 0 24 24" fill="none" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M20 13V6a2 2 0 0 0-2-2H6a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h6"/><path d="M12 11h4M8 11h.01M8 15h.01"/><circle cx="17" cy="17" r="3"/><line x1="19.5" y1="19.5" x2="21" y2="21"/></svg>
      データがありません
    </div></td></tr>`;
  } else {
    tbody.innerHTML = list.map((r, i) => {
      const sd = getSD(r.status);
      const opts = STATUSES.map(s => `<option value="${s.value}"${s.value===r.status?" selected":""}>${s.value}</option>`).join("");
      const isNew = pendingNew === r.id;
      return `<tr${isNew?' class="new-row"':''} data-id="${r.id}">
        <td class="no-num">${i+1}</td>
        <td><input type="text" value="${esc(r.client)}" placeholder="お客様名" onchange="upd(${r.id},'client',this.value)" onblur="saveAll()"></td>
        <td><input type="text" value="${esc(r.staff)}" placeholder="担当者名" onchange="upd(${r.id},'staff',this.value)" onblur="saveAll()"></td>
        <td>
          <select onchange="upd(${r.id},'status',this.value)">${opts}</select>
          <span class="badge ${sd.cls}">${sd.dot} ${r.status}</span>
        </td>
        <td><input type="date" value="${esc(r.date||'')}" onchange="upd(${r.id},'date',this.value)"></td>
        <td><input type="text" value="${esc(r.memo||'')}" placeholder="メモ" onchange="upd(${r.id},'memo',this.value)" onblur="saveAll()"></td>
        <td><button class="del-btn" onclick="del(${r.id})" title="削除">
          <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="3 6 5 6 21 6"/><path d="M19 6l-1 14a2 2 0 0 1-2 2H8a2 2 0 0 1-2-2L5 6"/></svg>
        </button></td>
      </tr>`;
    }).join("");
    if (pendingNew !== null) { pendingNew = null; }
  }

  const counts = {}; STATUSES.forEach(s => counts[s.value] = 0);
  rows.forEach(r => { if (counts[r.status] !== undefined) counts[r.status]++; });

  document.getElementById("summary").innerHTML =
    `<div class="stat${filterStatus==="全て"?" active":""}" onclick="setF('全て')"><div class="stat-label">合計</div><div class="stat-num">${rows.length}</div></div>` +
    STATUSES.map(s =>
      `<div class="stat${filterStatus===s.value?" active":""}" onclick="setF('${s.value}')"><div class="stat-label">${s.value}</div><div class="stat-num" style="font-size:16px">${counts[s.value]}</div></div>`
    ).join("");

  document.getElementById("filter-pills").innerHTML =
    ["全て",...STATUSES.map(s=>s.value)].map(f =>
      `<span class="pill${filterStatus===f?" active":""}" onclick="setF('${f}')">${f}</span>`
    ).join("");

  ["client","staff","status","date"].forEach(k => {
    const el = document.getElementById("sa-"+k);
    if (el) el.textContent = sortKey===k ? (sortDir===1?"↑":"↓") : "";
  });
}

function upd(id,f,v) { const r=rows.find(r=>r.id===id); if(r){r[f]=v;} render(); }
function saveAll() { save(); }
function del(id) { if(confirm("この行を削除しますか？")) { rows=rows.filter(r=>r.id!==id); save(); render(); } }
function setF(f) { filterStatus=f; render(); }
function sortBy(k) { if(sortKey===k) sortDir*=-1; else{sortKey=k;sortDir=1;} render(); }

function addRow() {
  const id = nextId++;
  rows.push({ id, client:"", staff:"", status:"未対応", date:"", memo:"" });
  pendingNew = id; filterStatus="全て"; render(); save();
  setTimeout(() => {
    const tr = document.querySelector(`tr[data-id="${id}"]`);
    if (tr) { const inp = tr.querySelector('input[type="text"]'); inp?.focus(); }
  }, 60);
}

function quickAdd() {
  const c = document.getElementById("q-client").value.trim();
  const s = document.getElementById("q-staff").value.trim();
  const st = document.getElementById("q-status").value;
  const dt = document.getElementById("q-date").value;
  const m = document.getElementById("q-memo").value.trim();
  const id = nextId++;
  rows.push({ id, client:c, staff:s, status:st, date:dt, memo:m });
  pendingNew = id;
  ["q-client","q-staff","q-memo"].forEach(i => document.getElementById(i).value="");
  document.getElementById("q-date").value="";
  document.getElementById("q-status").value="未対応";
  document.getElementById("q-client").focus();
  filterStatus="全て"; render(); save();
  showToast("追加しました ✓");
}

function qEnter(e) { if(e.key==="Enter") quickAdd(); }

function clearAll() {
  if(confirm("全データを削除しますか？この操作は取り消せません。")) {
    rows=[]; nextId=1; filterStatus="全て"; save(); render();
    showToast("全件削除しました");
  }
}

function showToast(msg) {
  const t = document.getElementById("toast");
  t.textContent = msg; t.style.opacity="1";
  setTimeout(() => t.style.opacity="0", 2000);
}

function exportCSV() {
  const header = ["No","お客様名","担当者名","ステータス","日付","メモ"];
  const body = rows.map((r,i) =>
    [i+1, r.client, r.staff, r.status, r.date||"", r.memo||""].map(v => `"${String(v).replace(/"/g,'""')}"`).join(",")
  );
  const csv = "\uFEFF" + [header.join(","), ...body].join("\n");
  const a = document.createElement("a");
  a.href = URL.createObjectURL(new Blob([csv], {type:"text/csv;charset=utf-8"}));
  a.download = "商談枠調整管理_" + new Date().toLocaleDateString("ja-JP").replace(/\//g,"-") + ".csv";
  a.click();
  showToast("CSVを出力しました ✓");
}

document.getElementById("search").addEventListener("input", render);
load();
</script>
</body>
</html>
