<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Team To-Do List</title>
<link href="https://fonts.googleapis.com/css2?family=Sarabun:wght@300;400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0f0f0f;
    --surface: #1a1a1a;
    --surface2: #242424;
    --border: #2e2e2e;
    --accent: #e8ff5a;
    --accent-dim: rgba(232,255,90,0.12);
    --text: #f0f0f0;
    --text2: #888;
    --text3: #555;
    --danger: #ff5a5a;
    --radius: 10px;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: 'Sarabun', sans-serif;
    background: var(--bg);
    color: var(--text);
    min-height: 100vh;
    padding: 2rem 1rem;
  }
  .app { max-width: 640px; margin: 0 auto; }

  .top-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 2rem;
  }
  .logo {
    font-family: 'IBM Plex Mono', monospace;
    font-size: 13px;
    color: var(--accent);
    letter-spacing: 0.05em;
  }
  .live-dot {
    display: flex;
    align-items: center;
    gap: 6px;
    font-size: 12px;
    color: var(--text2);
  }
  .dot {
    width: 7px; height: 7px;
    border-radius: 50%;
    background: var(--text3);
    transition: background 0.3s;
  }
  .dot.connected { background: #5aff8a; box-shadow: 0 0 6px #5aff8a88; }

  h1 {
    font-size: 28px;
    font-weight: 600;
    margin-bottom: 0.25rem;
    letter-spacing: -0.02em;
  }
  .subtitle { font-size: 14px; color: var(--text2); margin-bottom: 2rem; }

  .name-row {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 1.25rem;
  }
  .name-label { font-size: 13px; color: var(--text2); white-space: nowrap; }
  .name-input {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    color: var(--text);
    font-family: 'Sarabun', sans-serif;
    font-size: 14px;
    padding: 8px 12px;
    width: 180px;
    outline: none;
    transition: border-color 0.2s;
  }
  .name-input:focus { border-color: var(--accent); }

  .input-row {
    display: flex;
    gap: 8px;
    margin-bottom: 0.6rem;
    flex-wrap: wrap;
  }
  .reporter-row {
    display: flex;
    gap: 8px;
    margin-bottom: 1rem;
    align-items: center;
  }
  .reporter-label { font-size: 13px; color: var(--text2); white-space: nowrap; }
  .reporter-input {
    flex: 1;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    color: var(--text);
    font-family: 'Sarabun', sans-serif;
    font-size: 14px;
    padding: 8px 12px;
    outline: none;
    transition: border-color 0.2s;
  }
  .reporter-input:focus { border-color: #ff9f5a; }
  .reporter-input::placeholder { color: var(--text3); }
  .reporter-badge {
    font-size: 10px;
    font-family: 'IBM Plex Mono', monospace;
    padding: 2px 8px;
    border-radius: 4px;
    border: 1px solid #ff9f5a44;
    background: #ff9f5a11;
    color: #ff9f5a;
  }
  .task-input {
    flex: 1;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    color: var(--text);
    font-family: 'Sarabun', sans-serif;
    font-size: 15px;
    padding: 10px 14px;
    outline: none;
    transition: border-color 0.2s;
  }
  .task-input:focus { border-color: var(--accent); }
  .task-input::placeholder { color: var(--text3); }

  .cat-select {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    color: var(--text2);
    font-family: 'Sarabun', sans-serif;
    font-size: 13px;
    padding: 10px 10px;
    outline: none;
    cursor: pointer;
    width: 110px;
  }
  .add-btn {
    background: var(--accent);
    border: none;
    border-radius: var(--radius);
    color: #000;
    font-family: 'Sarabun', sans-serif;
    font-size: 14px;
    font-weight: 600;
    padding: 10px 18px;
    cursor: pointer;
    white-space: nowrap;
    transition: opacity 0.15s, transform 0.1s;
  }
  .add-btn:hover { opacity: 0.88; }
  .add-btn:active { transform: scale(0.97); }

  .filter-row {
    display: flex;
    gap: 6px;
    flex-wrap: wrap;
    margin-bottom: 1.25rem;
  }
  .filter-btn {
    padding: 5px 14px;
    border: 1px solid var(--border);
    border-radius: 20px;
    font-size: 12px;
    font-family: 'Sarabun', sans-serif;
    cursor: pointer;
    background: transparent;
    color: var(--text2);
    transition: all 0.15s;
  }
  .filter-btn:hover { border-color: var(--text2); color: var(--text); }
  .filter-btn.active {
    background: var(--accent-dim);
    border-color: var(--accent);
    color: var(--accent);
  }

  .stats-row {
    display: flex;
    gap: 16px;
    margin-bottom: 1.25rem;
  }
  .stat-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 10px 16px;
    flex: 1;
    text-align: center;
  }
  .stat-num { font-family: 'IBM Plex Mono', monospace; font-size: 22px; font-weight: 500; color: var(--accent); }
  .stat-label { font-size: 11px; color: var(--text2); margin-top: 2px; }

  .todo-list { display: flex; flex-direction: column; gap: 6px; }

  .todo-item {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 12px 16px;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    transition: opacity 0.2s, border-color 0.2s;
    animation: slideIn 0.2s ease;
  }
  @keyframes slideIn {
    from { opacity: 0; transform: translateY(-6px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .todo-item:hover { border-color: #3e3e3e; }
  .todo-item.done { opacity: 0.45; }
  .todo-item.done .todo-text { text-decoration: line-through; color: var(--text2); }

  .todo-check {
    width: 18px; height: 18px;
    cursor: pointer;
    flex-shrink: 0;
    accent-color: var(--accent);
  }
  .todo-text { flex: 1; font-size: 15px; color: var(--text); word-break: break-word; }
  .todo-right { display: flex; flex-direction: column; align-items: flex-end; gap: 4px; flex-shrink: 0; }

  .cat-badge {
    font-size: 10px;
    font-family: 'IBM Plex Mono', monospace;
    padding: 2px 8px;
    border-radius: 4px;
    border: 1px solid;
  }
  .cat-work    { color: #5ab4ff; border-color: #5ab4ff44; background: #5ab4ff11; }
  .cat-personal{ color: #5aff8a; border-color: #5aff8a44; background: #5aff8a11; }
  .cat-urgent  { color: #ff5a5a; border-color: #ff5a5a44; background: #ff5a5a11; }
  .cat-other   { color: #aaa;    border-color: #aaa4;      background: #aaa1; }

  .todo-by { font-size: 10px; color: var(--text3); }

  .todo-item { flex-wrap: wrap; align-items: flex-start; }
  .todo-main { display: flex; align-items: center; gap: 12px; width: 100%; }
  .remark-row {
    display: flex;
    align-items: center;
    gap: 8px;
    width: 100%;
    padding-left: 30px;
    margin-top: 4px;
  }
  .remark-input {
    flex: 1;
    background: transparent;
    border: none;
    border-bottom: 1px dashed var(--border);
    border-radius: 0;
    color: var(--text2);
    font-family: 'Sarabun', sans-serif;
    font-size: 12px;
    padding: 3px 4px;
    outline: none;
    transition: border-color 0.2s;
  }
  .remark-input:focus { border-bottom-color: var(--text2); color: var(--text); }
  .remark-input::placeholder { color: var(--text3); font-style: italic; }
  .remark-label { font-size: 10px; color: var(--text3); white-space: nowrap; font-family: 'IBM Plex Mono', monospace; }

  .del-btn {
    background: none; border: none; cursor: pointer;
    font-size: 18px; color: var(--text3); flex-shrink: 0;
    line-height: 1; padding: 0 2px;
    transition: color 0.15s;
  }
  .del-btn:hover { color: var(--danger); }

  .empty {
    text-align: center;
    padding: 3rem;
    color: var(--text3);
    font-size: 14px;
  }

  .bottom-bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-top: 12px;
    font-size: 11px;
    color: var(--text3);
  }
  .refresh-btn {
    background: none; border: none;
    color: var(--text3); font-size: 11px;
    font-family: 'Sarabun', sans-serif;
    cursor: pointer; padding: 0;
  }
  .refresh-btn:hover { color: var(--text2); }
  .clear-btn {
    background: none; border: none;
    color: var(--danger); font-size: 11px;
    font-family: 'Sarabun', sans-serif;
    cursor: pointer; padding: 0; opacity: 0.6;
  }
  .clear-btn:hover { opacity: 1; }
</style>
</head>
<body>
<div class="app">
  <div class="top-bar">
    <span class="logo">// TEAM TODO</span>
    <span class="live-dot">
      <span class="dot" id="dot"></span>
      <span id="connStatus">กำลังเชื่อมต่อ...</span>
    </span>
  </div>

  <h1>รายการทีม</h1>
  <p class="subtitle">ทุกคนเห็นและแก้ไขร่วมกันแบบ real-time</p>

  <div class="name-row">
    <span class="name-label">ชื่อคุณ:</span>
    <input class="name-input" id="userName" placeholder="ใส่ชื่อ..." />
  </div>

  <div class="input-row">
    <input class="task-input" id="newTask" placeholder="เพิ่มงานใหม่... (Enter เพื่อเพิ่ม)" />
    <select class="cat-select" id="catSelect">
      <option value="work">งาน</option>
      <option value="personal">ส่วนตัว</option>
      <option value="urgent">ด่วน</option>
      <option value="other">อื่นๆ</option>
    </select>
    <button class="add-btn" onclick="addTask()">+ เพิ่ม</button>
  </div>
  <div class="reporter-row">
    <span class="reporter-label">ผู้ทำ report:</span>
    <input class="reporter-input" id="reporterName" placeholder="ระบุชื่อผู้ทำ report..." />
  </div>

  <div class="filter-row">
    <button class="filter-btn active" onclick="setFilter('all',this)">ทั้งหมด</button>
    <button class="filter-btn" onclick="setFilter('active',this)">ยังไม่เสร็จ</button>
    <button class="filter-btn" onclick="setFilter('done',this)">เสร็จแล้ว</button>
    <button class="filter-btn" onclick="setFilter('work',this)">งาน</button>
    <button class="filter-btn" onclick="setFilter('personal',this)">ส่วนตัว</button>
    <button class="filter-btn" onclick="setFilter('urgent',this)">ด่วน</button>
  </div>

  <div class="stats-row">
    <div class="stat-card"><div class="stat-num" id="statTotal">0</div><div class="stat-label">ทั้งหมด</div></div>
    <div class="stat-card"><div class="stat-num" id="statActive">0</div><div class="stat-label">ยังไม่เสร็จ</div></div>
    <div class="stat-card"><div class="stat-num" id="statDone">0</div><div class="stat-label">เสร็จแล้ว</div></div>
  </div>

  <div class="todo-list" id="todoList"></div>

  <div class="bottom-bar">
    <button class="refresh-btn" onclick="fetchTodos()">↺ รีเฟรชตอนนี้</button>
    <span id="lastSync"></span>
    <button class="clear-btn" onclick="clearDone()">ลบที่เสร็จแล้ว</button>
  </div>
</div>

<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js";
import { getDatabase, ref, onValue, set, remove, push, update } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-database.js";

const firebaseConfig = {
  apiKey: "AIzaSyBGV9NcNwVHJh5VPV3nP4VBJUHqt3eyIdk",
  authDomain: "report-internal.firebaseapp.com",
  databaseURL: "https://report-internal-default-rtdb.firebaseio.com",
  projectId: "report-internal",
  storageBucket: "report-internal.firebasestorage.app",
  messagingSenderId: "613787463820",
  appId: "1:613787463820:web:efba8c59d9f4f109a18ba9"
};

const app = initializeApp(firebaseConfig);
const db = getDatabase(app);
const todosRef = ref(db, 'todos');

const CAT_LABELS = { work: 'งาน', personal: 'ส่วนตัว', urgent: 'ด่วน', other: 'อื่นๆ' };
let todos = {};
let filter = 'all';

function getUser() {
  return document.getElementById('userName').value.trim() || 'ไม่ระบุชื่อ';
}

onValue(todosRef, (snapshot) => {
  todos = snapshot.val() || {};
  document.getElementById('dot').className = 'dot connected';
  document.getElementById('connStatus').textContent = 'เชื่อมต่อแล้ว';
  const now = new Date().toLocaleTimeString('th-TH', {hour:'2-digit', minute:'2-digit', second:'2-digit'});
  document.getElementById('lastSync').textContent = 'อัปเดต ' + now;
  render();
}, (error) => {
  document.getElementById('dot').className = 'dot';
  document.getElementById('connStatus').textContent = 'ไม่ได้เชื่อมต่อ';
});

window.addTask = function() {
  const input = document.getElementById('newTask');
  const text = input.value.trim();
  if (!text) return;
  const cat = document.getElementById('catSelect').value;
  const reporter = document.getElementById('reporterName').value.trim() || '-';
  const newRef = push(todosRef);
  set(newRef, {
    text,
    cat,
    done: false,
    by: getUser(),
    reporter,
    at: new Date().toLocaleTimeString('th-TH', {hour:'2-digit', minute:'2-digit'})
  });
  input.value = '';
  input.focus();
};

window.toggleTodo = function(id, currentDone) {
  update(ref(db, 'todos/' + id), { done: !currentDone, doneBy: getUser() });
};

window.delTodo = function(id) {
  remove(ref(db, 'todos/' + id));
};

window.saveRemark = function(id, value) {
  update(ref(db, 'todos/' + id), { remark: value });
};

window.setFilter = function(f, btn) {
  filter = f;
  document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  render();
};

window.clearDone = function() {
  if (!confirm('ลบรายการที่เสร็จแล้วทั้งหมด?')) return;
  Object.entries(todos).forEach(([id, t]) => { if (t.done) remove(ref(db, 'todos/' + id)); });
};

window.fetchTodos = function() {};

function render() {
  const list = document.getElementById('todoList');
  let entries = Object.entries(todos).map(([id, t]) => ({id, ...t}));
  entries.sort((a, b) => b.id.localeCompare(a.id));

  const total = entries.length;
  const done = entries.filter(t => t.done).length;
  document.getElementById('statTotal').textContent = total;
  document.getElementById('statActive').textContent = total - done;
  document.getElementById('statDone').textContent = done;

  if (filter === 'active') entries = entries.filter(t => !t.done);
  else if (filter === 'done') entries = entries.filter(t => t.done);
  else if (['work','personal','urgent','other'].includes(filter)) entries = entries.filter(t => t.cat === filter);

  if (!entries.length) {
    list.innerHTML = '<div class="empty">ไม่มีรายการ</div>';
    return;
  }

  list.innerHTML = entries.map(t => `
    <div class="todo-item ${t.done ? 'done' : ''}">
      <div class="todo-main">
        <input type="checkbox" class="todo-check" ${t.done ? 'checked' : ''} onchange="toggleTodo('${t.id}', ${t.done})" />
        <span class="todo-text">${t.text}</span>
        <div class="todo-right">
          <span class="cat-badge cat-${t.cat}">${CAT_LABELS[t.cat] || t.cat}</span>
          ${t.reporter && t.reporter !== '-' ? `<span class="reporter-badge">report: ${t.reporter}</span>` : ''}
          <span class="todo-by">${t.by} · ${t.at}</span>
        </div>
        <button class="del-btn" onclick="delTodo('${t.id}')">×</button>
      </div>
      <div class="remark-row">
        <span class="remark-label">remark:</span>
        <input class="remark-input" placeholder="ใส่หมายเหตุ..." value="${t.remark || ''}"
          onchange="saveRemark('${t.id}', this.value)" />
      </div>
    </div>
  `).join('');
}
</script>
</body>
</html>
