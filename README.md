[index.html.html](https://github.com/user-attachments/files/35605423/index.html.html)
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="To Do">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<meta name="theme-color" content="#f2f3f7" media="(prefers-color-scheme: light)">
<meta name="theme-color" content="#0e1014" media="(prefers-color-scheme: dark)">
<meta name="format-detection" content="telephone=no">
<title>To do list</title>
<style>
  :root { --bg:#f2f3f7; --surface:#fff; --ink:#1c1f26; --muted:#6b7480; --line:#e2e6ec; --accent:#2f6feb; --on-accent:#fff; --danger:#d64545; --face:#fff; --inner:#f1f4f7; color-scheme: light dark; }
  @media (prefers-color-scheme: dark) {
    :root { --bg:#0e1014; --surface:#1a1d23; --ink:#f1f3f6; --muted:#98a1ad; --line:#2b3039; --accent:#6c97ff; --on-accent:#0e1014; --danger:#ff6b6b; --face:#1a1d23; --inner:#242932; }
  }
  * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
  html { -webkit-text-size-adjust: 100%; }
  body {
    margin: 0; line-height: 1.35; background: var(--bg); color: var(--ink);
    padding: calc(12px + env(safe-area-inset-top)) calc(14px + env(safe-area-inset-right)) calc(110px + env(safe-area-inset-bottom)) calc(14px + env(safe-area-inset-left));
    font-family: -apple-system, BlinkMacSystemFont, "SF Pro Text", system-ui, "Segoe UI", Roboto, Arial, sans-serif;
  }
  body.lock { overflow: hidden; }
  main { max-width: 760px; margin: 0 auto; }
  .top { display: flex; align-items: center; justify-content: space-between; gap: 12px; margin: 6px 2px 12px; }
  h1 { font-size: 1.9rem; margin: 0; letter-spacing: -.02em; font-weight: 700; }
  h2 { font-size: 1.05rem; margin: 18px 2px 8px; }
  .sync { font-size: .8rem; color: var(--muted); display: flex; align-items: center; gap: 6px; margin-top: 2px; }
  .sync::before { content: ""; width: 8px; height: 8px; border-radius: 50%; background: var(--muted); flex: none; }
  .sync.ok::before { background: #2f9e44; }
  .sync.off::before { background: #f08c00; }

  input, button { font: inherit; font-size: 16px; -webkit-appearance: none; appearance: none; }
  button { cursor: pointer; border-radius: 10px; border: 1px solid var(--line); background: var(--surface); color: var(--ink); padding: 0 14px; min-height: 44px; }
  button.primary { background: var(--accent); border-color: var(--accent); color: var(--on-accent); font-weight: 600; }
  button:disabled { opacity: .6; cursor: wait; }
  button:focus-visible, input:focus-visible, summary:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
  .icon { width: 44px; padding: 0; border-radius: 50%; font-size: 1.3rem; }
  input[type=text] { width: 100%; min-height: 46px; padding: 0 12px; border: 1px solid var(--line); border-radius: 10px; background: var(--bg); color: var(--ink); }
  input.time { text-align: center; font-size: 20px; font-variant-numeric: tabular-nums; letter-spacing: .5px; }
  input.invalid { border-color: var(--danger); }

  .now { display: flex; align-items: center; gap: 14px; background: var(--surface); border: 1px solid var(--line); border-left: 6px solid var(--c, var(--line)); border-radius: 14px; padding: 12px 14px; margin-bottom: 12px; }
  .now-time { font-size: 2rem; font-weight: 700; font-variant-numeric: tabular-nums; letter-spacing: -.02em; }
  #nowLine { display: flex; flex-direction: column; min-width: 0; color: var(--muted); }
  #nowLine strong { color: var(--ink); overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  #nowLine span { font-size: .85rem; font-variant-numeric: tabular-nums; }

  .sheet { background: var(--surface); border: 1px solid var(--line); border-radius: 14px; padding: 14px; margin-bottom: 12px; display: grid; gap: 12px; }
  .sheet-head { display: flex; justify-content: space-between; align-items: center; }
  .sheet-head strong { font-size: 1.05rem; }
  .sheet-head button { display: none; border: 0; background: none; color: var(--accent); font-weight: 600; }
  .field { display: grid; gap: 4px; font-size: .8rem; color: var(--muted); }
  .row2 { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  .swatches { display: flex; gap: 10px; flex-wrap: wrap; margin-top: 2px; }
  .sw { width: 36px; height: 36px; min-height: 0; padding: 0; border-radius: 50%; border: 2px solid var(--surface); }
  .sw[aria-pressed=true] { box-shadow: 0 0 0 2px var(--ink); }
  .hint { font-size: .78rem; color: var(--muted); margin: 0; }
  .fab { display: none; }

  .seg { display: grid; grid-template-columns: 1fr 1fr; background: var(--line); border-radius: 10px; padding: 3px; gap: 3px; margin: 4px 0 12px; }
  .seg button { border: 0; background: transparent; border-radius: 8px; min-height: 40px; font-size: .9rem; color: var(--muted); padding: 0 6px; }
  .seg button[aria-pressed=true] { background: var(--surface); color: var(--ink); font-weight: 600; }

  .dials { display: grid; gap: 12px; grid-template-columns: 1fr; }
  .dial { background: var(--surface); border: 1px solid var(--line); border-radius: 14px; padding: 12px; }
  .dial h3 { margin: 0 0 8px; font-size: .9rem; font-weight: 600; color: var(--muted); text-align: center; }
  canvas { display: block; width: min(100%, 420px); margin: 0 auto; aspect-ratio: 1; touch-action: manipulation; }

  .stats { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin: 12px 0; }
  .stat { background: var(--surface); border: 1px solid var(--line); border-radius: 12px; padding: 10px 6px; text-align: center; }
  .stat b { display: block; font-size: 1.15rem; font-variant-numeric: tabular-nums; }
  .stat span { font-size: .75rem; color: var(--muted); }

  .list { list-style: none; margin: 0; padding: 0; display: grid; gap: 8px; }
  .item { display: flex; align-items: center; gap: 12px; background: var(--surface); border: 1px solid var(--line); border-radius: 12px; padding: 6px 6px 6px 0; overflow: hidden; min-height: 62px; }
  .item.live { border-color: var(--accent); }
  .bar { align-self: stretch; width: 8px; flex: none; }
  .info { flex: 1; min-width: 0; }
  .nm { font-weight: 600; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .meta { color: var(--muted); font-size: .85rem; font-variant-numeric: tabular-nums; }
  .item.live .meta::after { content: " · đang diễn ra"; color: var(--accent); }
  button.del { min-width: 56px; color: var(--danger); border-color: transparent; background: transparent; }
  .empty { text-align: center; color: var(--muted); padding: 22px; }

  .settings { background: var(--surface); border: 1px solid var(--line); border-radius: 14px; padding: 8px 14px 12px; margin-top: 18px; }
  .settings summary { cursor: pointer; min-height: 36px; display: flex; align-items: center; }
  .settings .row { display: grid; gap: 10px; margin-top: 6px; }

  #tip { position: fixed; z-index: 40; pointer-events: none; display: none; background: var(--ink); color: var(--bg); padding: 6px 10px; border-radius: 8px; font-size: .82rem; max-width: 220px; }
  #toast { position: fixed; left: 50%; bottom: calc(92px + env(safe-area-inset-bottom)); transform: translateX(-50%); z-index: 50; background: var(--ink); color: var(--bg); padding: 10px 16px; border-radius: 10px; font-size: .9rem; display: none; max-width: 92vw; }
  #toast.error { background: var(--danger); color: #fff; }

  @media (min-width: 700px) {
    .dials:not(.single) { grid-template-columns: 1fr 1fr; }
    #toast { bottom: 24px; }
    body { padding-bottom: 48px; }
  }
  @media (max-width: 699px) {
    .sheet { position: fixed; left: 0; right: 0; bottom: 0; z-index: 30; margin: 0; border-radius: 20px 20px 0 0; border-bottom: 0; padding: 14px 16px calc(16px + env(safe-area-inset-bottom)); max-height: 88dvh; overflow: auto; transform: translateY(105%); visibility: hidden; transition: transform .25s ease, visibility 0s .25s; }
    .sheet.open { transform: none; visibility: visible; transition: transform .25s ease; }
    .sheet-head button { display: block; }
    .fab { display: grid; place-items: center; position: fixed; z-index: 20; right: calc(18px + env(safe-area-inset-right)); bottom: calc(18px + env(safe-area-inset-bottom)); width: 58px; height: 58px; min-height: 0; padding: 0; border-radius: 50%; border: 0; font-size: 2rem; line-height: 1; background: var(--accent); color: var(--on-accent); box-shadow: 0 4px 14px rgba(0,0,0,.28); }
    #backdrop { position: fixed; inset: 0; z-index: 25; background: rgba(0,0,0,.4); opacity: 0; pointer-events: none; transition: opacity .25s; }
    #backdrop.show { opacity: 1; pointer-events: auto; }
  }
  @media (prefers-reduced-motion: reduce) { * { transition: none !important; } }
</style>
</head>
<body>
<main>
  <header class="top">
    <div>
      <h1>To do list</h1>
      <div class="sync" id="syncState"></div>
    </div>
    <button type="button" class="icon" id="refreshBtn" aria-label="Tải lại từ Google Sheets">↻</button>
  </header>

  <section class="now" id="nowCard" aria-live="polite">
    <div class="now-time" id="nowTime"></div>
    <div id="nowLine"></div>
  </section>

  <form class="sheet" id="form" autocomplete="off">
    <div class="sheet-head"><strong>Thêm hoạt động</strong><button type="button" id="closeSheet">Đóng</button></div>
    <label class="field">Tên hoạt động
      <input type="text" id="name" maxlength="60" placeholder="Ví dụ: Học Hangul" enterkeyhint="next">
    </label>
    <div class="row2">
      <label class="field">Bắt đầu (24h)
        <input type="text" id="start" class="time" inputmode="numeric" placeholder="21:44" maxlength="5" autocomplete="off" autocapitalize="off" autocorrect="off">
      </label>
      <label class="field">Kết thúc (24h)
        <input type="text" id="end" class="time" inputmode="numeric" placeholder="22:30" maxlength="5" autocomplete="off" autocapitalize="off" autocorrect="off">
      </label>
    </div>
    <div class="field">Màu
      <div class="swatches" id="swatches"></div>
      <input type="hidden" id="color">
    </div>
    <button type="submit" class="primary" id="addBtn">Thêm</button>
    <p class="hint">Gõ 2144, 21:44 hoặc 21h44. Hoạt động qua nửa đêm (22:00 – 06:00) được tự chia đôi trên đồng hồ.</p>
  </form>

  <div class="seg" role="group" aria-label="Kiểu hiển thị">
    <button type="button" id="viewTwo" aria-pressed="true">2 đồng hồ 12 giờ</button>
    <button type="button" id="viewOne" aria-pressed="false">1 đồng hồ 24 giờ</button>
  </div>

  <div class="dials" id="dials"></div>
  <div class="stats" id="stats"></div>

  <h2>Danh sách hoạt động</h2>
  <ul class="list" id="activityTable"></ul>

  <details class="settings">
    <summary>Cài đặt link Apps Script</summary>
    <div class="row">
      <input type="text" id="apiUrl" placeholder="https://script.google.com/macros/s/.../exec" inputmode="url" autocapitalize="off" autocorrect="off">
      <button type="button" id="saveApi" class="primary">Lưu link</button>
      <p class="hint">Link này chỉ lưu trong trình duyệt của thiết bị đang dùng. Để trống rồi bấm Lưu link để quay về chế độ chỉ lưu trên máy.</p>
    </div>
  </details>
</main>

<button type="button" class="fab" id="fab" aria-label="Thêm hoạt động">+</button>
<div id="backdrop"></div>
<div id="tip"></div>
<div id="toast" role="status"></div>

<script>
  const DEFAULT_API = ''; // link cũ đã hết hiệu lực (404). Dán link mới ở mục Cài đặt cuối trang.
  const API_URL = localStorage.getItem('todo-clock-api') || DEFAULT_API;
  const CACHE_KEY = 'todo-clock-cache-v1';
  const VIEW_KEY = 'todo-clock-view-v1';
  const PALETTE = ['#2f6feb', '#e8590c', '#2f9e44', '#9c36b5', '#e03131', '#f08c00', '#0c8599', '#d6336c', '#5c7cfa', '#66a80f'];

  let activities = [];
  let offline = false;
  function saveLocal() { localStorage.setItem(CACHE_KEY, JSON.stringify(activities)); }
  function setSync() {
    const el = $('syncState');
    el.className = 'sync ' + (!API_URL ? '' : offline ? 'off' : 'ok');
    el.textContent = !API_URL ? 'Chỉ lưu trên máy này. Muốn đồng bộ: dán link ở mục Cài đặt.'
      : offline ? 'Chưa kết nối Google Sheets, đang lưu trên máy' : 'Đã đồng bộ Google Sheets';
  }
  let view = localStorage.getItem(VIEW_KEY) === 'one' ? 'one' : 'two';
  let dials = [];

  /* ---------- helpers ---------- */
  const $ = id => document.getElementById(id);
  const pad = n => String(n).padStart(2, '0');
  const fmt = m => `${pad(Math.floor(m / 60) % 24)}:${pad(m % 60)}`;

  function normTime(v) {
    if (typeof v === 'number') {
      const m = Math.round((v % 1) * 1440);
      return fmt(m);
    }
    const s = String(v ?? '').trim();
    const m = s.match(/^(\d{1,2}):(\d{2})/);
    if (m) return `${pad(+m[1])}:${m[2]}`;
    const d = new Date(s);
    if (!isNaN(d)) return `${pad(d.getHours())}:${pad(d.getMinutes())}`;
    return '00:00';
  }
  function toMinutes(t) { const [h, m] = normTime(t).split(':').map(Number); return h * 60 + m; }
  function safeColor(c) { return /^#[0-9a-f]{6}$/i.test(c || '') ? c : '#888888'; }
  function textOn(hex) {
    const n = parseInt(hex.slice(1), 16);
    const l = (0.299 * (n >> 16) + 0.587 * ((n >> 8) & 255) + 0.114 * (n & 255)) / 255;
    return l > 0.6 ? '#111' : '#fff';
  }
  function duration(a) {
    const d = (toMinutes(a.end) - toMinutes(a.start) + 1440) % 1440;
    const h = Math.floor(d / 60), m = d % 60;
    return (h ? h + ' giờ ' : '') + (m ? m + ' phút' : (h ? '' : '0 phút'));
  }
  let toastTimer;
  function toast(msg, isError) {
    const t = $('toast');
    t.textContent = msg; t.className = isError ? 'error' : ''; t.style.display = 'block';
    clearTimeout(toastTimer); toastTimer = setTimeout(() => t.style.display = 'none', 3500);
  }

  /* Chia hoạt động thành các đoạn trong 0..1440 phút (xử lý qua nửa đêm) */
  function buildSegments() {
    const segs = [];
    activities.forEach(act => {
      const s = toMinutes(act.start), e = toMinutes(act.end);
      if (s === e) return;
      if (e > s) segs.push({ act, s, e });
      else { segs.push({ act, s, e: 1440 }); if (e > 0) segs.push({ act, s: 0, e }); }
    });
    return segs.sort((x, y) => x.s - y.s);
  }

  /* ---------- API ---------- */
  async function fetchActivities() {
    if (!API_URL) {
      offline = true;
      try { activities = JSON.parse(localStorage.getItem(CACHE_KEY) || '[]'); } catch { activities = []; }
      renderAll();
      return false;
    }
    try {
      const res = await fetch(API_URL);
      const data = await res.json();
      if (!Array.isArray(data)) throw new Error('Dữ liệu không hợp lệ');
      activities = data.filter(a => a && a.name).map(a => ({
        name: String(a.name), raw: a.start, start: normTime(a.start), end: normTime(a.end), color: safeColor(a.color)
      }));
      offline = false;
      saveLocal();
      renderAll();
      return true;
    } catch (err) {
      console.error('Lỗi tải dữ liệu:', err);
      const first = !offline;
      offline = true;
      try { activities = JSON.parse(localStorage.getItem(CACHE_KEY) || '[]'); } catch { activities = []; }
      if (first) toast('Chưa kết nối được Google Sheets, app vẫn dùng bình thường và lưu trên máy.', true);
    }
    renderAll();
    return false;
  }

  const sleep = ms => new Promise(r => setTimeout(r, ms));

  /* no-cors: yêu cầu luôn được gửi tới Apps Script, trình duyệt chỉ không cho đọc phản hồi.
     Vì vậy sau khi gửi ta tải lại danh sách để xác nhận thật sự đã lưu. */
  async function callApi(query) {
    await fetch(API_URL + query, { method: 'POST', mode: 'no-cors' });
  }

  async function addActivity(e) {
    e.preventDefault();
    const name = $('name').value.trim();
    const start = parseTime($('start').value);
    const end = parseTime($('end').value);
    const color = $('color').value;
    if (!name || !$('start').value.trim() || !$('end').value.trim()) return toast('Vui lòng điền đầy đủ thông tin', true);
    if (!start || !end) {
      $('start').classList.toggle('invalid', !start);
      $('end').classList.toggle('invalid', !end);
      return toast('Giờ không hợp lệ. Nhập kiểu 24 giờ, ví dụ 21:44', true);
    }
    $('start').value = start; $('end').value = end;
    if (start === end) return toast('Giờ bắt đầu và kết thúc không được trùng nhau', true);

    const clash = activities.find(a => overlaps(a, { start, end }));
    if (clash && !confirm(`Trùng giờ với "${clash.name}" (${clash.start} – ${clash.end}). Vẫn thêm?`)) return;

    const btn = $('addBtn');
    btn.disabled = true; btn.textContent = 'Đang lưu...';
    activities.push({ name, raw: start, start, end, color });
    saveLocal();
    renderAll();
    $('name').value = '';
    setColor(PALETTE[(activities.length + 1) % PALETTE.length]);
    closeSheet();

    if (offline) {
      toast('Đã thêm (lưu trên máy)');
    } else {
      try {
        await callApi(`?action=add&name=${encodeURIComponent(name)}&start=${start}&end=${end}&color=${encodeURIComponent(color)}`);
        await sleep(1500);
        const ok = await fetchActivities();
        const saved = activities.some(a => a.name === name && a.start === start);
        if (ok && !saved) toast('Đã gửi nhưng Sheets chưa nhận. Kiểm tra Apps Script: hàm doPost, quyền "Anyone".', true);
        else if (ok) toast('Đã thêm hoạt động');
      } catch (err) {
        console.error('Lỗi thêm:', err);
        offline = true;
        toast('Không gửi được lên Sheets, đã lưu trên máy.', true);
      }
    }
    setSync();
    btn.disabled = false; btn.textContent = 'Thêm';
  }

  async function deleteActivity(act) {
    if (!confirm(`Xóa "${act.name}"?`)) return;
    activities = activities.filter(a => a !== act);
    saveLocal();
    renderAll();
    if (offline) { toast('Đã xóa (lưu trên máy)'); return; }
    try {
      await callApi(`?action=delete&name=${encodeURIComponent(act.name)}&start=${encodeURIComponent(act.raw ?? act.start)}`);
      await sleep(1500);
      await fetchActivities();
      toast('Đã xóa');
    } catch (err) {
      console.error('Lỗi xóa:', err);
      offline = true;
      toast('Không gửi được lên Sheets, đã xóa trên máy.', true);
    }
    setSync();
  }

  function overlaps(a, b) {
    const spans = x => {
      const s = toMinutes(x.start), e = toMinutes(x.end);
      return e > s ? [[s, e]] : [[s, 1440], [0, e]];
    };
    return spans(a).some(([s1, e1]) => spans(b).some(([s2, e2]) => s1 < e2 && s2 < e1));
  }

  /* ---------- table & stats ---------- */
  function updateTable() {
    const ul = $('activityTable');
    ul.innerHTML = '';
    if (!activities.length) {
      const li = document.createElement('li'); li.className = 'empty';
      li.textContent = 'Chưa có hoạt động. Bấm + để thêm hoạt động đầu tiên.';
      ul.appendChild(li); return;
    }
    const n = new Date(), m = n.getHours() * 60 + n.getMinutes();
    const live = a => { const s = toMinutes(a.start), e = toMinutes(a.end); return e > s ? m >= s && m < e : m >= s || m < e; };
    [...activities].sort((a, b) => toMinutes(a.start) - toMinutes(b.start)).forEach(act => {
      const li = document.createElement('li');
      li.className = 'item' + (live(act) ? ' live' : '');
      const bar = document.createElement('span'); bar.className = 'bar'; bar.style.background = act.color;
      const info = document.createElement('div'); info.className = 'info';
      const nm = document.createElement('div'); nm.className = 'nm'; nm.textContent = act.name;
      const meta = document.createElement('div'); meta.className = 'meta';
      meta.textContent = `${act.start} – ${act.end} · ${duration(act)}`;
      info.append(nm, meta);
      const b = document.createElement('button');
      b.className = 'del'; b.textContent = 'Xóa'; b.setAttribute('aria-label', 'Xóa ' + act.name);
      b.onclick = () => deleteActivity(act);
      li.append(bar, info, b);
      ul.appendChild(li);
    });
  }

  function updateStats() {
    const merged = [];
    buildSegments().forEach(s => {
      const last = merged[merged.length - 1];
      if (last && s.s <= last[1]) last[1] = Math.max(last[1], s.e); else merged.push([s.s, s.e]);
    });
    const used = merged.reduce((t, [a, b]) => t + (b - a), 0);
    const f = m => `${Math.floor(m / 60)}h${pad(m % 60)}`;
    $('stats').innerHTML = `
      <div class="stat"><b>${f(used)}</b><span>Đã lên lịch</span></div>
      <div class="stat"><b>${f(1440 - used)}</b><span>Còn trống</span></div>
      <div class="stat"><b>${activities.length}</b><span>Hoạt động</span></div>`;
  }

  function updateNow() {
    const now = new Date();
    const m = now.getHours() * 60 + now.getMinutes();
    const cur = buildSegments().filter(s => m >= s.s && m < s.e).pop();
    const line = $('nowLine');
    $('nowTime').textContent = fmt(m);
    line.innerHTML = '';
    if (cur) {
      const b = document.createElement('strong'); b.textContent = cur.act.name;
      const sp = document.createElement('span'); sp.textContent = `${cur.act.start} – ${cur.act.end}`;
      line.append(b, sp);
      $('nowCard').style.setProperty('--c', cur.act.color);
    } else {
      line.textContent = 'Đang rảnh';
      $('nowCard').style.setProperty('--c', 'var(--line)');
    }
  }

  /* ---------- dials ---------- */
  function dialConfigs() {
    return view === 'one'
      ? [{ a: 0, b: 1440, title: 'Cả ngày (00:00 – 24:00)' }]
      : [{ a: 0, b: 720, title: 'Sáng (00:00 – 12:00)' }, { a: 720, b: 1440, title: 'Chiều/Tối (12:00 – 24:00)' }];
  }

  function buildDials() {
    const wrap = $('dials');
    wrap.innerHTML = '';
    wrap.className = 'dials' + (view === 'one' ? ' single' : '');
    dials = dialConfigs().map(cfg => {
      const box = document.createElement('div');
      box.className = 'dial';
      const h = document.createElement('h3'); h.textContent = cfg.title;
      const canvas = document.createElement('canvas');
      canvas.setAttribute('role', 'img');
      canvas.setAttribute('aria-label', 'Đồng hồ ' + cfg.title);
      box.append(h, canvas);
      wrap.appendChild(box);
      const d = { ...cfg, canvas, segs: [] };
      canvas.addEventListener('pointermove', ev => showTip(d, ev));
      canvas.addEventListener('pointerdown', ev => showTip(d, ev));
      canvas.addEventListener('pointerleave', ev => { if (ev.pointerType !== 'touch') hideTip(); });
      return d;
    });
  }

  function geometry(d) {
    const size = d.canvas.clientWidth || 320;
    const R = size / 2 - 4;
    return { size, c: size / 2, R, pie: R * 0.78 };
  }

  function drawDial(d) {
    const { size, c, R, pie } = geometry(d);
    const css = n => getComputedStyle(document.documentElement).getPropertyValue(n).trim();
    const K = { ink: css('--ink'), face: css('--face'), inner: css('--inner') };
    const dpr = window.devicePixelRatio || 1;
    d.canvas.width = Math.round(size * dpr);
    d.canvas.height = Math.round(size * dpr);
    const ctx = d.canvas.getContext('2d');
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    ctx.clearRect(0, 0, size, size);

    const span = d.b - d.a;
    const ang = m => ((m - d.a) / span) * 2 * Math.PI - Math.PI / 2;

    // mặt đồng hồ
    ctx.beginPath(); ctx.arc(c, c, R, 0, 2 * Math.PI);
    ctx.fillStyle = K.face; ctx.fill();
    ctx.lineWidth = 2; ctx.strokeStyle = K.ink; ctx.stroke();

    // vòng nền của phần chưa có hoạt động
    ctx.beginPath(); ctx.arc(c, c, pie, 0, 2 * Math.PI);
    ctx.fillStyle = K.inner; ctx.fill();

    // các đoạn hoạt động
    d.segs = buildSegments()
      .map(s => ({ ...s, s: Math.max(s.s, d.a), e: Math.min(s.e, d.b) }))
      .filter(s => s.e > s.s);
    d.segs.forEach(s => {
      const a1 = ang(s.s), a2 = ang(s.e);
      ctx.beginPath(); ctx.moveTo(c, c); ctx.arc(c, c, pie, a1, a2); ctx.closePath();
      ctx.fillStyle = s.act.color; ctx.fill();
      ctx.lineWidth = 1.5; ctx.strokeStyle = K.face; ctx.stroke();
    });

    // tên hoạt động trên các đoạn đủ rộng
    ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
    d.segs.forEach(s => {
      const a1 = ang(s.s), a2 = ang(s.e), mid = (a1 + a2) / 2;
      if (a2 - a1 < 0.45) return;
      const r = pie * 0.62;
      ctx.font = `600 ${Math.max(10, size * 0.034)}px system-ui, Arial`;
      ctx.fillStyle = textOn(s.act.color);
      ctx.fillText(s.act.name, c + Math.cos(mid) * r, c + Math.sin(mid) * r, pie * 0.62);
    });

    // vạch giờ và số giờ
    const hours = span / 60;
    const step = hours > 12 ? 1 : 1;
    for (let i = 0; i < hours; i += step) {
      const a = (i / hours) * 2 * Math.PI - Math.PI / 2;
      const major = hours <= 12 || i % 3 === 0;
      ctx.beginPath();
      ctx.moveTo(c + Math.cos(a) * (pie + 2), c + Math.sin(a) * (pie + 2));
      ctx.lineTo(c + Math.cos(a) * (pie + (major ? 9 : 5)), c + Math.sin(a) * (pie + (major ? 9 : 5)));
      ctx.lineWidth = major ? 2 : 1; ctx.strokeStyle = K.ink; ctx.stroke();

      ctx.font = `${major ? '600 ' : ''}${Math.max(10, size * (hours > 12 ? 0.036 : 0.042))}px system-ui, Arial`;
      ctx.fillStyle = K.ink;
      ctx.fillText(String(d.a / 60 + i), c + Math.cos(a) * (R * 0.9), c + Math.sin(a) * (R * 0.9));
    }

    // kim giờ hiện tại
    const now = new Date();
    const nm = now.getHours() * 60 + now.getMinutes() + now.getSeconds() / 60;
    if (nm >= d.a && nm < d.b) {
      const a = ang(nm);
      ctx.beginPath(); ctx.moveTo(c, c);
      ctx.lineTo(c + Math.cos(a) * (pie + 8), c + Math.sin(a) * (pie + 8));
      ctx.lineWidth = 2.5; ctx.strokeStyle = '#d64545'; ctx.lineCap = 'round'; ctx.stroke();
      ctx.beginPath(); ctx.arc(c, c, 5, 0, 2 * Math.PI); ctx.fillStyle = '#d64545'; ctx.fill();
    }
  }

  /* tooltip khi rê chuột / chạm */
  function showTip(d, ev) {
    const { pie } = geometry(d);
    const r = d.canvas.getBoundingClientRect();
    const dx = ev.clientX - r.left - r.width / 2;
    const dy = ev.clientY - r.top - r.height / 2;
    const dist = Math.hypot(dx, dy);
    const tip = $('tip');
    if (dist > pie) return hideTip();
    let a = Math.atan2(dy, dx) + Math.PI / 2;
    if (a < 0) a += 2 * Math.PI;
    const minute = d.a + (a / (2 * Math.PI)) * (d.b - d.a);
    const hit = [...d.segs].reverse().find(s => minute >= s.s && minute < s.e);
    if (!hit) return hideTip();
    tip.textContent = `${hit.act.name}: ${hit.act.start} – ${hit.act.end} (${duration(hit.act)})`;
    tip.style.display = 'block';
    const touch = ev.pointerType === 'touch';
    tip.style.left = Math.max(8, Math.min(ev.clientX + (touch ? -110 : 14), window.innerWidth - 230)) + 'px';
    tip.style.top = Math.max(8, ev.clientY + (touch ? -70 : 14)) + 'px';
    clearTimeout(tipTimer);
    if (touch) tipTimer = setTimeout(hideTip, 2500);
  }
  let tipTimer;
  function hideTip() { $('tip').style.display = 'none'; }

  /* ---------- render ---------- */
  function drawClocks() { dials.forEach(drawDial); }
  function renderAll() { updateTable(); updateStats(); updateNow(); drawClocks(); setSync(); }

  function setView(v) {
    view = v;
    localStorage.setItem(VIEW_KEY, v);
    $('viewTwo').setAttribute('aria-pressed', v === 'two');
    $('viewOne').setAttribute('aria-pressed', v === 'one');
    buildDials();
    drawClocks();
  }

  /* ---------- ô nhập giờ 24h ---------- */
  function parseTime(v) {
    let s = String(v || '').trim().toLowerCase().replace(/h/g, ':').replace(/[.\s]/g, ':');
    let h, m;
    if (s.includes(':')) {
      const p = s.split(':').filter((x, i) => x !== '' || i === 0);
      h = p[0]; m = p[1] || '0';
    } else {
      const d = s.replace(/\D/g, '');
      if (!d) return null;
      if (d.length <= 2) { h = d; m = '0'; }
      else if (d.length === 3) { h = d[0]; m = d.slice(1); }
      else if (d.length === 4) { h = d.slice(0, 2); m = d.slice(2); }
      else return null;
    }
    if (!/^\d{1,2}$/.test(h) || !/^\d{1,2}$/.test(m)) return null;
    h = +h; m = +m;
    if (h === 24 && m === 0) h = 0;
    if (h > 23 || m > 59) return null;
    return `${pad(h)}:${pad(m)}`;
  }

  function setupTimeInput(el) {
    el.addEventListener('input', ev => {
      el.classList.remove('invalid');
      let raw = el.value.replace(/[^\d:]/g, '');
      if (/^\d:/.test(raw)) raw = '0' + raw;
      let d = raw.replace(/:/g, '').slice(0, 4);
      const deleting = ev.inputType && ev.inputType.startsWith('delete');
      if (d.length >= 3) el.value = d.slice(0, 2) + ':' + d.slice(2);
      else if (d.length === 1 && +d > 2 && !deleting) el.value = '0' + d + ':';
      else if (d.length === 2 && !deleting) el.value = d + ':';
      else el.value = d;
    });
    el.addEventListener('blur', () => {
      if (!el.value.trim()) return;
      const t = parseTime(el.value);
      if (t) el.value = t; else el.classList.add('invalid');
    });
    el.addEventListener('keydown', ev => {
      if (ev.key !== 'ArrowUp' && ev.key !== 'ArrowDown') return;
      ev.preventDefault();
      const cur = parseTime(el.value) || fmt(new Date().getHours() * 60 + new Date().getMinutes());
      const step = (ev.shiftKey ? 60 : 5) * (ev.key === 'ArrowUp' ? 1 : -1);
      el.value = fmt(((toMinutes(cur) + step) % 1440 + 1440) % 1440);
      el.classList.remove('invalid');
    });
    el.addEventListener('focus', () => el.select());
  }

  /* ---------- init ---------- */
  $('apiUrl').value = API_URL;
  $('saveApi').onclick = () => {
    const u = $('apiUrl').value.trim();
    if (u === '') { localStorage.removeItem('todo-clock-api'); location.reload(); return; }
    if (!/^https:\/\/script\.google\.com\/macros\/s\/[^/]+\/exec$/.test(u)) return toast('Link phải có dạng https://script.google.com/macros/s/.../exec', true);
    localStorage.setItem('todo-clock-api', u);
    location.reload();
  };
  setupTimeInput($('start'));
  setupTimeInput($('end'));
  $('form').addEventListener('submit', addActivity);
  $('viewTwo').onclick = () => setView('two');
  $('viewOne').onclick = () => setView('one');
  buildSwatches(); setColor(PALETTE[0]);

  /* ---------- giao diện điện thoại ---------- */
  const sheet = $('form'), backdrop = $('backdrop');
  const isPhone = () => matchMedia('(max-width:699px)').matches;
  function buildSwatches() {
    PALETTE.forEach(c => {
      const b = document.createElement('button');
      b.type = 'button'; b.className = 'sw'; b.style.background = c; b.dataset.c = c;
      b.setAttribute('aria-label', 'Màu ' + c); b.onclick = () => setColor(c);
      $('swatches').appendChild(b);
    });
  }
  function setColor(c) {
    $('color').value = c;
    document.querySelectorAll('.sw').forEach(b => b.setAttribute('aria-pressed', b.dataset.c === c));
  }
  function openSheet() {
    sheet.classList.add('open'); backdrop.classList.add('show'); document.body.classList.add('lock');
    $('name').focus({ preventScroll: true });
  }
  function closeSheet() {
    if (!isPhone()) return;
    sheet.classList.remove('open'); backdrop.classList.remove('show'); document.body.classList.remove('lock');
    if (document.activeElement && document.activeElement.blur) document.activeElement.blur();
  }
  $('fab').onclick = openSheet;
  $('closeSheet').onclick = closeSheet;
  backdrop.onclick = closeSheet;
  document.addEventListener('keydown', ev => { if (ev.key === 'Escape') closeSheet(); });
  $('name').addEventListener('keydown', ev => { if (ev.key === 'Enter') { ev.preventDefault(); $('start').focus(); } });
  /* khi bàn phím iPhone mở, đẩy bảng nhập lên trên bàn phím */
  if (window.visualViewport) {
    const vv = window.visualViewport;
    const adjust = () => {
      sheet.style.bottom = isPhone() ? Math.max(0, window.innerHeight - vv.height - vv.offsetTop) + 'px' : '';
      sheet.style.maxHeight = isPhone() ? Math.floor(vv.height * 0.94) + 'px' : '';
    };
    vv.addEventListener('resize', adjust); vv.addEventListener('scroll', adjust);
  }
  /* làm mới khi mở lại app, để iPhone và máy tính luôn khớp nhau */
  document.addEventListener('visibilitychange', () => {
    if (document.hidden) return;
    updateNow(); updateTable(); drawClocks();
    if (API_URL) fetchActivities();
  });
  $('refreshBtn').onclick = async () => {
    if (!API_URL) return toast('Chưa có link Apps Script. Dán link ở mục Cài đặt.', true);
    const ok = await fetchActivities();
    toast(ok ? 'Đã cập nhật từ Google Sheets' : 'Chưa kết nối được Google Sheets', !ok);
  };
  matchMedia('(prefers-color-scheme: dark)').addEventListener('change', drawClocks);

  /* biểu tượng khi thêm vào Màn hình chính */
  try {
    const c = document.createElement('canvas'); c.width = c.height = 180;
    const x = c.getContext('2d');
    x.fillStyle = '#2f6feb'; x.fillRect(0, 0, 180, 180);
    x.fillStyle = '#fff'; x.beginPath(); x.arc(90, 90, 62, 0, 7); x.fill();
    x.strokeStyle = '#2f6feb'; x.lineWidth = 9; x.lineCap = 'round';
    x.beginPath(); x.moveTo(90, 50); x.lineTo(90, 90); x.lineTo(118, 104); x.stroke();
    const l = document.createElement('link'); l.rel = 'apple-touch-icon'; l.href = c.toDataURL('image/png');
    document.head.appendChild(l);
  } catch {}
  window.addEventListener('resize', drawClocks);
  setInterval(() => { updateNow(); updateTable(); drawClocks(); }, 30000);

  try { activities = JSON.parse(localStorage.getItem(CACHE_KEY) || '[]'); } catch { activities = []; }
  setView(view);
  renderAll();
  fetchActivities();
</script>
</body>
</html>
