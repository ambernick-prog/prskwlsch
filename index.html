<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="referrer" content="no-referrer" />
  <title>윌링 구인 스케줄러</title>
  <style>
    :root {
      --bg: #f4f6fa;
      --card: #ffffff;
      --text: #111827;
      --muted: #6b7280;
      --border: #e5e7eb;
      --row-alt: #f9fafb;
      --accent: #2563eb;
      --accent-soft: #eff6ff;
      --closed-bg: #fee2e2;
      --closed-text: #b91c1c;
      --disabled-bg: #e5e7eb;
      --disabled-text: #9ca3af;
      --cnt-2: #dbeafe;
      --cnt-3: #bfdbfe;
      --cnt-4: #93c5fd;
    }

    body.night-mode {
      --bg: #0f172a;
      --card: #1e293b;
      --text: #f1f5f9;
      --muted: #94a3b8;
      --border: #334155;
      --row-alt: #172033;
      --accent: #60a5fa;
      --accent-soft: #1d3557;
      --closed-bg: #4c1d24;
      --closed-text: #fecaca;
      --disabled-bg: #273244;
      --disabled-text: #64748b;
      --cnt-2: #1e3a5f;
      --cnt-3: #1d4ed8;
      --cnt-4: #2563eb;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      padding: 16px;
      background: var(--bg);
      color: var(--text);
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Noto Sans KR", sans-serif;
      transition: background-color 0.2s ease, color 0.2s ease;
    }

    .wrap { max-width: 920px; margin: 0 auto; }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 16px;
      margin-bottom: 14px;
    }

    .header-top {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }

    h1 { margin: 0; font-size: 1.25rem; }
    .sub { margin: 4px 0 0; color: var(--muted); font-size: 0.85rem; }

    .toolbar, .quick-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
      margin-top: 12px;
    }

    .quick-bar {
      margin-top: 10px;
      padding-top: 10px;
      border-top: 1px dashed var(--border);
    }

    button, input, select {
      font: inherit;
      color: var(--text);
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 9px;
      padding: 8px 11px;
      font-size: 0.9rem;
    }

    button { cursor: pointer; font-weight: 600; }
    button.active-mode { outline: 2px solid var(--accent); background: var(--accent-soft); }
    button.danger { color: var(--closed-text); background: var(--closed-bg); border-color: transparent; }

    .btn-collapse {
      padding: 5px 10px;
      font-size: 0.8rem;
      background: var(--row-alt);
      color: var(--muted);
    }
    .btn-collapse:hover {
      color: var(--text);
      border-color: var(--accent);
    }

    .day-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-bottom: 8px;
      font-weight: 700;
    }

    .card.is-collapsed .day-header {
      margin-bottom: 0;
    }

    .card-body.collapsed {
      display: none;
    }

    .day-actions {
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
      align-items: center;
    }

    table {
      width: 100%;
      table-layout: fixed;
      border-collapse: collapse;
      font-size: 0.82rem;
    }

    th, td {
      border: 1px solid var(--border);
      padding: 4px 3px;
      text-align: center;
      vertical-align: middle;
      overflow: hidden;
    }

    th { background: var(--row-alt); font-weight: 700; }

    .col-time { width: 12%; }
    .col-skip { width: 9%; }
    .col-cnt  { width: 11%; }
    .col-slot { width: 13.6%; }

    tr.disabled-row td { background: var(--disabled-bg) !important; color: var(--disabled-text); }
    tr.closed-row td.col-time, tr.closed-row td.col-cnt { background: var(--closed-bg); color: var(--closed-text); font-weight: 700; }
    tr.cnt-2 td.col-cnt { background: var(--cnt-2); }
    tr.cnt-3 td.col-cnt { background: var(--cnt-3); }
    tr.cnt-4 td.col-cnt { background: var(--cnt-4); }

    .slot-input {
      width: 100%;
      border: none;
      border-radius: 6px;
      padding: 5px 4px;
      text-align: center;
      font-size: 0.78rem;
      background: transparent;
      color: inherit;
    }

    .slot-input.slot-mine {
      background: #ffffff;
      color: #0f172a;
      font-weight: 600;
    }

    .slot-input.has-color { color: #0f172a; font-weight: 600; }
    .slot-input:focus { outline: 2px solid var(--accent); }

    .mention-list { display: flex; flex-direction: column; gap: 6px; font-size: 0.85rem; }

    .mention-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      padding: 7px 10px;
      border: 1px solid var(--border);
      border-radius: 8px;
      background: var(--row-alt);
    }

    .mention-text { word-break: break-all; }
    .notice { font-size: 0.78rem; color: var(--muted); margin-top: 8px; }

    .toast {
      position: fixed;
      bottom: 18px;
      left: 50%;
      transform: translateX(-50%);
      background: #111827;
      color: #fff;
      padding: 9px 14px;
      border-radius: 999px;
      font-size: 0.85rem;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.2s ease;
      z-index: 999;
    }

    .toast.show { opacity: 1; }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="card">
      <div class="header-top">
        <div>
          <h1>윌링 구인 스케줄러</h1>
          <p class="sub">내 브라우저에만 저장 · 일차별 언급표 복사 · 동일 닉네임 색상</p>
        </div>
        <button id="themeToggleBtn" type="button" onclick="toggleTheme()">🌙 나이트 모드</button>
      </div>

      <div class="toolbar">
        <button id="mode48Btn" type="button" onclick="setMode(48)">48시간 양식</button>
        <button id="mode72Btn" type="button" onclick="setMode(72)">72시간 양식</button>
        <label>
          1일차:
          <input id="startDateInput" type="date" value="2027-04-18" onchange="onStartDateChange(this.value)" />
        </label>
        <label>
          내 닉네임:
          <input id="myNickInput" type="text" maxlength="20" placeholder="본인 닉네임" onchange="onMyNickChange(this.value)" />
        </label>
        <button class="danger" type="button" onclick="resetAll()">초기화</button>
      </div>

      <div class="quick-bar">
        <input id="quickNickInput" type="text" maxlength="20" placeholder="빠른 채우기 닉네임" />
        <button id="quickToggleBtn" type="button" onclick="toggleQuickFill()">채우기 모드 켜기</button>
        <span class="sub" id="quickStatus">모드 꺼짐 (직접 입력)</span>
      </div>

      <p class="notice">
        안내: 서버 전송/공유 시트 없이 현재 브라우저에만 기록됩니다. 공용 기기에서는 사용 후 초기화를 권장하며, 비밀번호·실명 등 민감정보는 입력하지 마세요.
      </p>
    </div>

    <div id="scheduleArea"></div>

    <div id="mentionSectionsArea"></div>
  </div>

  <div id="toast" class="toast"></div>

  <script>
    const STORAGE_KEY = 'willing_scheduler_v1';
    const THEME_KEY = 'willing_theme_mode_v1';
    const MAX_NICK_LEN = 20;

    const PALETTE = [
      '#fde68a', '#bbf7d0', '#bae6fd', '#ddd6fe', '#fbcfe8', '#fed7aa',
      '#a7f3d0', '#c7d2fe', '#fecdd3', '#fef08a', '#99f6e4', '#e9d5ff',
      '#fca5a5', '#86efac', '#7dd3fc', '#f9a8d4', '#fdba74', '#d9f99d',
      '#a5f3fc', '#f5d0fe', '#cbd5e1', '#fde047', '#6ee7b7', '#93c5fd'
    ];

    const SLOTS_48 = [
      // 1일차 (4시간)
      { day: 1, label: '20-21' }, { day: 1, label: '21-22' }, { day: 1, label: '22-23' }, { day: 1, label: '23-24' },
      // 2일차 (24시간)
      { day: 2, label: '0-1' }, { day: 2, label: '1-2' }, { day: 2, label: '2-3' }, { day: 2, label: '3-4' },
      { day: 2, label: '4-5' }, { day: 2, label: '5-6' }, { day: 2, label: '6-7' }, { day: 2, label: '7-8' },
      { day: 2, label: '8-9' }, { day: 2, label: '9-10' }, { day: 2, label: '10-11' }, { day: 2, label: '11-12' },
      { day: 2, label: '12-13' }, { day: 2, label: '13-14' }, { day: 2, label: '14-15' }, { day: 2, label: '15-16' },
      { day: 2, label: '16-17' }, { day: 2, label: '17-18' }, { day: 2, label: '18-19' }, { day: 2, label: '19-20' },
      { day: 2, label: '20-21' }, { day: 2, label: '21-22' }, { day: 2, label: '22-23' }, { day: 2, label: '23-24' },
      // 3일차 (20시간) → 총 48시간
      { day: 3, label: '0-1' }, { day: 3, label: '1-2' }, { day: 3, label: '2-3' }, { day: 3, label: '3-4' },
      { day: 3, label: '4-5' }, { day: 3, label: '5-6' }, { day: 3, label: '6-7' }, { day: 3, label: '7-8' },
      { day: 3, label: '8-9' }, { day: 3, label: '9-10' }, { day: 3, label: '10-11' }, { day: 3, label: '11-12' },
      { day: 3, label: '12-13' }, { day: 3, label: '13-14' }, { day: 3, label: '14-15' }, { day: 3, label: '15-16' },
      { day: 3, label: '16-17' }, { day: 3, label: '17-18' }, { day: 3, label: '18-19' }, { day: 3, label: '19-20' }
    ];

    const SLOTS_72 = [
      ...SLOTS_48,
      // 3일차 (나머지 4시간)
      { day: 3, label: '20-21' }, { day: 3, label: '21-22' }, { day: 3, label: '22-23' }, { day: 3, label: '23-24' },
      // 4일차 (20시간) → 총 72시간
      { day: 4, label: '0-1' }, { day: 4, label: '1-2' }, { day: 4, label: '2-3' }, { day: 4, label: '3-4' },
      { day: 4, label: '4-5' }, { day: 4, label: '5-6' }, { day: 4, label: '6-7' }, { day: 4, label: '7-8' },
      { day: 4, label: '8-9' }, { day: 4, label: '9-10' }, { day: 4, label: '10-11' }, { day: 4, label: '11-12' },
      { day: 4, label: '12-13' }, { day: 4, label: '13-14' }, { day: 4, label: '14-15' }, { day: 4, label: '15-16' },
      { day: 4, label: '16-17' }, { day: 4, label: '17-18' }, { day: 4, label: '18-19' }, { day: 4, label: '19-20' }
    ];

    function sanitizeNick(raw) {
      if (typeof raw !== 'string') return '';
      return raw.replace(/[\u0000-\u001F\u007F<>]/g, '').trim().slice(0, MAX_NICK_LEN);
    }

    function isValidDateStr(str) {
      return typeof str === 'string' && /^\d{4}-\d{2}-\d{2}$/.test(str);
    }

    function createDefaultState() {
      return {
        schemaVersion: 1,
        mode: 48,
        startDate: '2027-04-18',
        myNick: '',
        quickFillEnabled: false,
        collapsedSchedule: {},
        collapsedMentions: {},
        rows: {}
      };
    }

    function ensureRow(st, key) {
      if (!st.rows[key]) st.rows[key] = { skip: false, slots: ['', '', '', '', ''], slot1Manual: false };
      return st.rows[key];
    }

    function safeStorageGet(key) {
      try { return window.localStorage.getItem(key); } catch { return null; }
    }

    function safeStorageSet(key, val) {
      try { window.localStorage.setItem(key, val); return true; } catch { return false; }
    }

    function loadState() {
      const def = createDefaultState();
      const raw = safeStorageGet(STORAGE_KEY);
      if (!raw) return def;
      try {
        const parsed = JSON.parse(raw);
        if (!parsed || typeof parsed.rows !== 'object') return def;
        const st = {
          schemaVersion: 1,
          mode: parsed.mode === 72 ? 72 : 48,
          startDate: isValidDateStr(parsed.startDate) ? parsed.startDate : def.startDate,
          myNick: sanitizeNick(parsed.myNick || ''),
          quickFillEnabled: Boolean(parsed.quickFillEnabled),
          collapsedSchedule: (parsed.collapsedSchedule && typeof parsed.collapsedSchedule === 'object') ? parsed.collapsedSchedule : {},
          collapsedMentions: (parsed.collapsedMentions && typeof parsed.collapsedMentions === 'object') ? parsed.collapsedMentions : {},
          rows: {}
        };
        for (const [k, v] of Object.entries(parsed.rows)) {
          if (!/^[1-4]:\d{1,2}-\d{1,2}$/.test(k) || !v || typeof v !== 'object') continue;
          const slots = Array.isArray(v.slots) ? v.slots.slice(0, 5).map(sanitizeNick) : ['', '', '', '', ''];
          while (slots.length < 5) slots.push('');
          st.rows[k] = { skip: Boolean(v.skip), slots, slot1Manual: Boolean(v.slot1Manual) };
        }
        return st;
      } catch {
        return def;
      }
    }

    let state = loadState();
    const colorMap = new Map();

    function saveState() {
      if (!safeStorageSet(STORAGE_KEY, JSON.stringify(state))) {
        showToast('저장 공간이 부족해 일부 기록이 남지 않을 수 있습니다.');
      }
    }

    function showToast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.classList.add('show');
      clearTimeout(showToast._t);
      showToast._t = setTimeout(() => el.classList.remove('show'), 1800);
    }

    function applyTheme(mode) {
      const isNight = mode === 'night';
      document.body.classList.toggle('night-mode', isNight);
      document.getElementById('themeToggleBtn').textContent = isNight ? '☀️ 평소 모드' : '🌙 나이트 모드';
    }

    function toggleTheme() {
      const next = document.body.classList.contains('night-mode') ? 'light' : 'night';
      safeStorageSet(THEME_KEY, next);
      applyTheme(next);
    }

    function toggleCollapse(type, day) {
      const target = type === 'schedule' ? state.collapsedSchedule : state.collapsedMentions;
      target[day] = !target[day];
      saveState();
      render();
    }

    function addDays(dateStr, offset) {
      const [y, m, d] = dateStr.split('-').map(Number);
      const dt = new Date(Date.UTC(y, m - 1, d + offset));
      return `${dt.getUTCFullYear()}. ${dt.getUTCMonth() + 1}. ${dt.getUTCDate()}`;
    }

    function getDayNumber(dateStr, offset) {
      const [y, m, d] = dateStr.split('-').map(Number);
      const dt = new Date(Date.UTC(y, m - 1, d + offset));
      return dt.getUTCDate();
    }

    function rebuildColorMap() {
      colorMap.clear();
      let idx = 0;
      const slotsDef = state.mode === 72 ? SLOTS_72 : SLOTS_48;
      for (const s of slotsDef) {
        const row = ensureRow(state, `${s.day}:${s.label}`);
        if (row.skip) continue;
        for (let i = 1; i < 5; i++) {
          const nick = row.slots[i];
          if (nick && !colorMap.has(nick)) {
            colorMap.set(nick, PALETTE[idx % PALETTE.length]);
            idx++;
          }
        }
      }
    }

    function setMode(mode) { state.mode = mode === 72 ? 72 : 48; saveState(); render(); }
    function onStartDateChange(val) { if (!isValidDateStr(val)) return; state.startDate = val; saveState(); render(); }

    function onMyNickChange(val) {
      const clean = sanitizeNick(val);
      state.myNick = clean;
      const slotsDef = state.mode === 72 ? SLOTS_72 : SLOTS_48;
      for (const s of slotsDef) {
        const row = ensureRow(state, `${s.day}:${s.label}`);
        if (!row.skip && !row.slot1Manual) row.slots[0] = clean;
      }
      saveState();
      render();
    }

    function toggleQuickFill() { state.quickFillEnabled = !state.quickFillEnabled; saveState(); render(); }

    function resetAll() {
      if (!confirm('현재 브라우저에 저장된 스케줄을 모두 지울까요?')) return;
      state = createDefaultState();
      saveState();
      render();
      showToast('초기화 완료');
    }

    function toggleSkip(key, checked) {
      const row = ensureRow(state, key);
      row.skip = checked;
      if (!checked && !row.slot1Manual && state.myNick) row.slots[0] = state.myNick;
      saveState();
      render();
    }

    function handleSlotClick(key, slotIdx, inputEl) {
      if (!state.quickFillEnabled) return;
      const row = ensureRow(state, key);
      if (row.skip) return;
      const targetNick = sanitizeNick(document.getElementById('quickNickInput').value);
      if (!targetNick) { showToast('빠른 채우기 닉네임을 먼저 입력하세요.'); return; }
      if (slotIdx === 0) {
        row.slots[0] = row.slots[0] === targetNick ? '' : targetNick;
        row.slot1Manual = true;
      } else {
        const existingIdx = row.slots.findIndex((n, i) => i >= 1 && n === targetNick);
        if (existingIdx !== -1) row.slots[existingIdx] = '';
        else {
          const emptyIdx = [1, 2, 3, 4].find((i) => !row.slots[i]);
          if (emptyIdx === undefined) { showToast('2~5번 칸이 모두 찼습니다.'); return; }
          row.slots[emptyIdx] = targetNick;
        }
      }
      inputEl.blur();
      saveState();
      render();
    }

    function handleSlotChange(key, slotIdx, val) {
      if (state.quickFillEnabled) return;
      const row = ensureRow(state, key);
      row.slots[slotIdx] = sanitizeNick(val);
      if (slotIdx === 0) row.slot1Manual = true;
      saveState();
      render();
    }

    function render() {
      rebuildColorMap();
      document.getElementById('mode48Btn').classList.toggle('active-mode', state.mode === 48);
      document.getElementById('mode72Btn').classList.toggle('active-mode', state.mode === 72);
      document.getElementById('startDateInput').value = state.startDate;
      document.getElementById('myNickInput').value = state.myNick;

      const qBtn = document.getElementById('quickToggleBtn');
      const qStatus = document.getElementById('quickStatus');
      qBtn.textContent = state.quickFillEnabled ? '채우기 모드 끄기' : '채우기 모드 켜기';
      qBtn.classList.toggle('active-mode', state.quickFillEnabled);
      qStatus.textContent = state.quickFillEnabled
        ? '모드 켜짐 (자판 비활성 · 칸을 터치해 채우기/해제)'
        : '모드 꺼짐 (직접 입력)';

      const slotsDef = state.mode === 72 ? SLOTS_72 : SLOTS_48;
      const days = state.mode === 72 ? [1, 2, 3, 4] : [1, 2, 3];
      const scheduleArea = document.getElementById('scheduleArea');
      scheduleArea.textContent = '';

      for (const day of days) {
        const isCollapsed = Boolean(state.collapsedSchedule[day]);
        const card = document.createElement('div');
        card.className = 'card' + (isCollapsed ? ' is-collapsed' : '');

        const hdr = document.createElement('div');
        hdr.className = 'day-header';

        const title = document.createElement('span');
        title.textContent = `${day}일차 (${addDays(state.startDate, day - 1)})`;

        const actions = document.createElement('div');
        actions.className = 'day-actions';

        const toggleBtn = document.createElement('button');
        toggleBtn.type = 'button';
        toggleBtn.className = 'btn-collapse';
        toggleBtn.textContent = isCollapsed ? '펼치기 ▼' : '접기 ▲';
        toggleBtn.addEventListener('click', () => toggleCollapse('schedule', day));
        actions.appendChild(toggleBtn);

        hdr.append(title, actions);
        card.appendChild(hdr);

        const bodyWrap = document.createElement('div');
        bodyWrap.className = 'card-body' + (isCollapsed ? ' collapsed' : '');

        const table = document.createElement('table');
        const thead = document.createElement('thead');
        const hRow = document.createElement('tr');
        for (const [text, cls] of [
          ['시간', 'col-time'], ['미참여', 'col-skip'], ['인원', 'col-cnt'],
          ['1(본인)', 'col-slot'], ['2', 'col-slot'], ['3', 'col-slot'], ['4', 'col-slot'], ['5', 'col-slot']
        ]) {
          const th = document.createElement('th');
          th.className = cls;
          th.textContent = text;
          hRow.appendChild(th);
        }
        thead.appendChild(hRow);
        table.appendChild(thead);

        const tbody = document.createElement('tbody');
        for (const s of slotsDef.filter((x) => x.day === day)) {
          const key = `${s.day}:${s.label}`;
          const row = ensureRow(state, key);
          const filledCount = row.skip ? 0 : row.slots.filter(Boolean).length;

          const tr = document.createElement('tr');
          if (row.skip) tr.classList.add('disabled-row');
          else if (filledCount >= 5) tr.classList.add('closed-row');
          else if (filledCount >= 2) tr.classList.add(`cnt-${filledCount}`);

          const tdTime = document.createElement('td');
          tdTime.className = 'col-time';
          tdTime.textContent = s.label;
          tr.appendChild(tdTime);

          const tdSkip = document.createElement('td');
          tdSkip.className = 'col-skip';
          const chk = document.createElement('input');
          chk.type = 'checkbox';
          chk.checked = row.skip;
          chk.setAttribute('aria-label', `${key} 미참여`);
          chk.addEventListener('change', () => toggleSkip(key, chk.checked));
          tdSkip.appendChild(chk);
          tr.appendChild(tdSkip);

          const tdCnt = document.createElement('td');
          tdCnt.className = 'col-cnt';
          tdCnt.textContent = row.skip ? '-' : (filledCount >= 5 ? '마감' : String(filledCount));
          tr.appendChild(tdCnt);

          for (let i = 0; i < 5; i++) {
            const td = document.createElement('td');
            td.className = 'col-slot';
            const inp = document.createElement('input');
            inp.type = 'text';
            inp.maxLength = MAX_NICK_LEN;
            inp.className = 'slot-input';
            inp.value = row.slots[i];
            inp.disabled = row.skip;
            inp.readOnly = state.quickFillEnabled;

            if (!row.skip && i === 0 && row.slots[i]) {
              inp.classList.add('slot-mine');
            } else if (!row.skip && i >= 1 && row.slots[i] && colorMap.has(row.slots[i])) {
              inp.style.backgroundColor = colorMap.get(row.slots[i]);
              inp.classList.add('has-color');
            }

            inp.addEventListener('mousedown', (e) => {
              if (state.quickFillEnabled) {
                e.preventDefault();
                handleSlotClick(key, i, inp);
              }
            });
            inp.addEventListener('change', () => handleSlotChange(key, i, inp.value));
            td.appendChild(inp);
            tr.appendChild(td);
          }
          tbody.appendChild(tr);
        }

        table.appendChild(tbody);
        bodyWrap.appendChild(table);
        card.appendChild(bodyWrap);
        scheduleArea.appendChild(card);
      }

      renderMentionSections(slotsDef, days);
    }

    function buildDayMentionLines(slotsDef, day) {
      const lines = [];
      const dayNum = getDayNumber(state.startDate, day - 1);
      for (const s of slotsDef) {
        if (s.day !== day) continue;
        const row = ensureRow(state, `${s.day}:${s.label}`);
        if (row.skip) continue;
        const guests = row.slots.slice(1).filter(Boolean).map((n) => `@${n}`);
        lines.push(`${dayNum}일 ${s.label}${guests.length ? ' ' + guests.join(' ') : ''}`);
      }
      return lines;
    }

    function renderMentionSections(slotsDef, days) {
      const area = document.getElementById('mentionSectionsArea');
      area.textContent = '';

      for (const day of days) {
        const isCollapsed = Boolean(state.collapsedMentions[day]);
        const card = document.createElement('div');
        card.className = 'card' + (isCollapsed ? ' is-collapsed' : '');

        const hdr = document.createElement('div');
        hdr.className = 'day-header';

        const title = document.createElement('span');
        title.textContent = `${day}일차 언급표 (${getDayNumber(state.startDate, day - 1)}일 · 2~5번 기준, 미참여 제외)`;

        const actions = document.createElement('div');
        actions.className = 'day-actions';

        const lines = buildDayMentionLines(slotsDef, day);

        const copyDayBtn = document.createElement('button');
        copyDayBtn.type = 'button';
        copyDayBtn.textContent = `${day}일차 복사`;
        copyDayBtn.addEventListener('click', () => copyText(lines.join('\n')));
        actions.appendChild(copyDayBtn);

        if (day === days[days.length - 1]) {
          const copyAllBtn = document.createElement('button');
          copyAllBtn.type = 'button';
          copyAllBtn.textContent = '전체 복사';
          copyAllBtn.addEventListener('click', () => copyAllMentions(slotsDef, days));
          actions.appendChild(copyAllBtn);
        }

        const toggleBtn = document.createElement('button');
        toggleBtn.type = 'button';
        toggleBtn.className = 'btn-collapse';
        toggleBtn.textContent = isCollapsed ? '펼치기 ▼' : '접기 ▲';
        toggleBtn.addEventListener('click', () => toggleCollapse('mentions', day));
        actions.appendChild(toggleBtn);

        hdr.append(title, actions);
        card.appendChild(hdr);

        const bodyWrap = document.createElement('div');
        bodyWrap.className = 'card-body' + (isCollapsed ? ' collapsed' : '');

        const listEl = document.createElement('div');
        listEl.className = 'mention-list';

        for (const text of lines) {
          const rowDiv = document.createElement('div');
          rowDiv.className = 'mention-item';

          const span = document.createElement('span');
          span.className = 'mention-text';
          span.textContent = text;

          const btn = document.createElement('button');
          btn.type = 'button';
          btn.textContent = '복사';
          btn.addEventListener('click', () => copyText(text));

          rowDiv.append(span, btn);
          listEl.appendChild(rowDiv);
        }

        bodyWrap.appendChild(listEl);
        card.appendChild(bodyWrap);
        area.appendChild(card);
      }
    }

    async function copyText(text) {
      try {
        await navigator.clipboard.writeText(text);
        showToast('복사되었습니다.');
      } catch {
        showToast('복사 권한을 확인해 주세요.');
      }
    }

    function copyAllMentions(slotsDef, days) {
      const allLines = [];
      for (const day of days) {
        allLines.push(...buildDayMentionLines(slotsDef, day));
      }
      copyText(allLines.join('\n'));
    }

    applyTheme(safeStorageGet(THEME_KEY) || 'light');
    render();
  </script>
</body>
</html>
