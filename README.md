<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>บันทึกการเติมน้ำมันส่วนตัว</title>
  <link rel="manifest" href="manifest.json">
  <link rel="apple-touch-icon" href="icon-192.png">
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
  <meta name="apple-mobile-web-app-title" content="เติมน้ำมัน">
  <meta name="theme-color" content="#0f172a">
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --text: #f8fafc;
      --muted: #94a3b8;
      --personal: #10b981;
      --fleet: #3b82f6;
      --accent: #f59e0b;
      --danger: #ef4444;
      --border: #334155;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body { background: var(--bg); color: var(--text); padding: 14px; padding-bottom: 60px; max-width: 540px; margin: 0 auto; }
    h1 { font-size: 1.25rem; margin-bottom: 12px; display: flex; justify-content: space-between; align-items: center; }
    .badge-sub { font-size: 0.72rem; background: #334155; padding: 4px 8px; border-radius: 99px; color: var(--muted); font-weight: normal; }
    
    /* Toast */
    #toast {
      position: fixed; bottom: 24px; left: 50%; transform: translateX(-50%);
      background: #10b981; color: #0f172a; padding: 10px 18px; border-radius: 99px;
      font-size: 0.85rem; font-weight: 600; opacity: 0; pointer-events: none;
      transition: opacity 0.25s ease; z-index: 1000; box-shadow: 0 4px 12px rgba(0,0,0,0.4);
    }
    #toast.show { opacity: 1; }
    #toast.error { background: #ef4444; color: #f8fafc; }

    /* Summary Grid */
    .summary-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 14px; }
    .stat-card { background: var(--card); border: 1px solid var(--border); border-radius: 12px; padding: 12px; }
    .stat-card.full-width { grid-column: span 2; display: flex; justify-content: space-between; align-items: center; }
    .stat-label { font-size: 0.75rem; color: var(--muted); margin-bottom: 4px; }
    .stat-val { font-size: 1.2rem; font-weight: 700; }
    .stat-sub { font-size: 0.72rem; color: var(--muted); margin-top: 2px; }
    .text-personal { color: var(--personal); }
    .text-fleet { color: var(--fleet); }
    .text-accent { color: var(--accent); }

    /* Form Card */
    .card { background: var(--card); border: 1px solid var(--border); border-radius: 14px; padding: 14px; margin-bottom: 16px; }
    .type-toggle { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-bottom: 14px; }
    .type-btn { padding: 12px; border-radius: 10px; border: 2px solid var(--border); background: #0f172a; color: var(--muted); font-size: 0.95rem; font-weight: 600; cursor: pointer; transition: 0.15s; }
    .type-btn.active-personal { border-color: var(--personal); background: rgba(16, 185, 129, 0.15); color: var(--personal); }
    .type-btn.active-fleet { border-color: var(--fleet); background: rgba(59, 130, 246, 0.15); color: var(--fleet); }

    .form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    .form-group { display: flex; flex-direction: column; gap: 4px; }
    .form-group.full { grid-column: span 2; }
    label { font-size: 0.78rem; color: var(--muted); }
    input[type="number"], input[type="date"], input[type="text"] {
      width: 100%; padding: 11px; border-radius: 8px; border: 1px solid var(--border);
      background: #0f172a; color: var(--text); font-size: 1rem; outline: none;
    }
    input:focus { border-color: var(--fleet); }
    
    .checkbox-row { display: flex; align-items: center; gap: 10px; padding: 10px 12px; background: #0f172a; border-radius: 8px; border: 1px solid var(--border); cursor: pointer; margin-top: 4px; }
    .checkbox-row input { width: 18px; height: 18px; accent-color: var(--accent); }
    .checkbox-row span { font-size: 0.88rem; }

    .btn-submit {
      width: 100%; margin-top: 12px; padding: 13px; border: none; border-radius: 10px;
      background: #f8fafc; color: #0f172a; font-size: 1rem; font-weight: 700; cursor: pointer;
    }
    .btn-submit:active { opacity: 0.85; }

    /* History */
    .history-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; }
    .history-header h2 { font-size: 1rem; }
    .action-btns { display: flex; gap: 6px; }
    .btn-sm { background: var(--card); border: 1px solid var(--border); color: var(--muted); padding: 5px 10px; border-radius: 6px; font-size: 0.72rem; cursor: pointer; }
    
    .log-item { background: var(--card); border: 1px solid var(--border); border-radius: 12px; padding: 12px; margin-bottom: 10px; position: relative; }
    .log-top { display: flex; justify-content: space-between; align-items: center; margin-bottom: 6px; }
    .tag { font-size: 0.72rem; font-weight: 600; padding: 3px 8px; border-radius: 6px; }
    .tag-personal { background: rgba(16, 185, 129, 0.2); color: var(--personal); }
    .tag-fleet { background: rgba(59, 130, 246, 0.2); color: var(--fleet); }
    .tag-full { background: rgba(245, 158, 11, 0.2); color: var(--accent); margin-left: 4px; }
    .log-date { font-size: 0.78rem; color: var(--muted); }
    .log-main { display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 6px; }
    .log-amount { font-size: 1.15rem; font-weight: 700; }
    .log-odo { font-size: 0.88rem; color: #cbd5e1; }
    .log-meta { font-size: 0.76rem; color: var(--muted); display: flex; flex-wrap: wrap; gap: 10px; border-top: 1px solid var(--border); padding-top: 6px; }
    .log-calc { color: var(--accent); font-weight: 600; }
    .btn-del { background: transparent; border: none; color: #64748b; font-size: 0.8rem; cursor: pointer; padding: 2px 6px; }
    .btn-del:hover { color: var(--danger); }
    .empty-state { text-align: center; color: var(--muted); padding: 24px; font-size: 0.88rem; }
  </style>
</head>
<body>

  <h1>
    ⛽ บันทึกเติมน้ำมัน
    <span class="badge-sub">Local Only</span>
  </h1>

  <!-- Summary -->
  <div class="summary-grid">
    <div class="stat-card">
      <div class="stat-label">กม./ลิตร (เต็มถังล่าสุด)</div>
      <div class="stat-val text-accent" id="sum-full-kml">-</div>
      <div class="stat-sub" id="sum-full-note">รอเติมเต็มถัง 2 ครั้ง</div>
    </div>
    <div class="stat-card">
      <div class="stat-label">กม./ลิตร (เฉลี่ยสะสม)</div>
      <div class="stat-val" id="sum-avg-kml">-</div>
      <div class="stat-sub" id="sum-total-km">ระยะทางรวม 0 กม.</div>
    </div>
    <div class="stat-card">
      <div class="stat-label">เติมเอง (ส่วนตัว)</div>
      <div class="stat-val text-personal" id="sum-personal-baht">0 ฿</div>
      <div class="stat-sub" id="sum-personal-liters">0.00 ลิตร</div>
    </div>
    <div class="stat-card">
      <div class="stat-label">ฟลีทการ์ดบริษัท</div>
      <div class="stat-val text-fleet" id="sum-fleet-baht">0 ฿</div>
      <div class="stat-sub" id="sum-fleet-liters">0.00 ลิตร</div>
    </div>
    <div class="stat-card full-width">
      <div>
        <div class="stat-label">ต้นทุนเฉลี่ยรวม (บาท/กม.)</div>
        <div class="stat-val" id="sum-baht-per-km">-</div>
      </div>
      <div style="text-align:right">
        <div class="stat-label">ควักกระเป๋าจริง (บาท/กม.)</div>
        <div class="stat-val text-personal" id="sum-personal-per-km">-</div>
      </div>
    </div>
  </div>

  <!-- Input Form -->
  <div class="card">
    <div class="type-toggle">
      <button type="button" class="type-btn active-personal" id="btn-personal" onclick="setType('personal')">
        👤 เติมเอง (ส่วนตัว)
      </button>
      <button type="button" class="type-btn" id="btn-fleet" onclick="setType('fleet')">
        🏢 ฟลีทการ์ดบริษัท
      </button>
    </div>

    <form id="fuel-form" onsubmit="saveLog(event)">
      <div class="form-grid">
        <div class="form-group">
          <label>วันที่เติม</label>
          <input type="date" id="inp-date" required>
        </div>
        <div class="form-group">
          <label>เลขไมล์ (กม.)</label>
          <input type="number" id="inp-odo" placeholder="เช่น 320500" inputmode="numeric" required>
        </div>
        <div class="form-group">
          <label>ยอดเงิน (บาท)</label>
          <input type="number" id="inp-amount" step="0.01" placeholder="เช่น 300" inputmode="decimal" oninput="autoCalc('amount')" required>
        </div>
        <div class="form-group">
          <label>ราคาน้ำมัน (บาท/ลิตร)</label>
          <input type="number" id="inp-price" step="0.01" placeholder="เช่น 36.50" inputmode="decimal" oninput="autoCalc('price')">
        </div>
        <div class="form-group">
          <label>จำนวนลิตร (L)</label>
          <input type="number" id="inp-liters" step="0.001" placeholder="คำนวณให้อัตโนมัติ" inputmode="decimal" oninput="autoCalc('liters')" required>
        </div>
        <div class="form-group">
          <label>หมายเหตุ (ไม่บังคับ)</label>
          <input type="text" id="inp-note" placeholder="เช่น ปตท. บางปะอิน">
        </div>
        <div class="form-group full">
          <label class="checkbox-row">
            <input type="checkbox" id="inp-full">
            <span><strong>เติมเต็มถัง (Full Tank)</strong> — ใช้จับรอบคำนวณ กม./ลิตร เป๊ะๆ</span>
          </label>
        </div>
      </div>
      <button type="submit" class="btn-submit">บันทึกการเติมน้ำมัน</button>
    </form>
  </div>

  <!-- History -->
  <div class="history-header">
    <h2>ประวัติการเติม (<span id="log-count">0</span>)</h2>
    <div class="action-btns">
      <button class="btn-sm" onclick="exportData()">ส่งออก JSON</button>
      <button class="btn-sm" onclick="document.getElementById('import-file').click()">นำเข้า</button>
      <input type="file" id="import-file" accept=".json" style="display:none" onchange="importData(event)">
    </div>
  </div>
  <div id="history-list"></div>

  <div id="toast"></div>

  <script>
    const STORAGE_KEY = 'personal_fuel_tracker_v1';
    let currentType = 'personal';
    let logs = JSON.parse(localStorage.getItem(STORAGE_KEY) || '[]');
    let pendingDeleteId = null;

    document.getElementById('inp-date').valueAsDate = new Date();

    function showToast(msg, isError = false) {
      const t = document.getElementById('toast');
      t.textContent = msg;
      t.className = 'show' + (isError ? ' error' : '');
      setTimeout(() => { t.className = ''; }, 2400);
    }

    function setType(type) {
      currentType = type;
      document.getElementById('btn-personal').className = 'type-btn' + (type === 'personal' ? ' active-personal' : '');
      document.getElementById('btn-fleet').className = 'type-btn' + (type === 'fleet' ? ' active-fleet' : '');
    }

    function autoCalc(changed) {
      const amount = parseFloat(document.getElementById('inp-amount').value);
      const price = parseFloat(document.getElementById('inp-price').value);
      const liters = parseFloat(document.getElementById('inp-liters').value);

      if (changed === 'amount' || changed === 'price') {
        if (amount > 0 && price > 0) {
          document.getElementById('inp-liters').value = (amount / price).toFixed(3);
        }
      } else if (changed === 'liters') {
        if (amount > 0 && liters > 0) {
          document.getElementById('inp-price').value = (amount / liters).toFixed(2);
        }
      }
    }

    function saveLog(e) {
      e.preventDefault();
      const date = document.getElementById('inp-date').value;
      const odo = parseFloat(document.getElementById('inp-odo').value);
      const amount = parseFloat(document.getElementById('inp-amount').value);
      const liters = parseFloat(document.getElementById('inp-liters').value);
      const price = parseFloat(document.getElementById('inp-price').value) || (amount / liters);
      const note = document.getElementById('inp-note').value.trim();
      const isFull = document.getElementById('inp-full').checked;

      logs.push({
        id: Date.now(),
        type: currentType,
        date,
        odo,
        amount,
        price,
        liters,
        note,
        isFull
      });

      logs.sort((a, b) => a.odo - b.odo || a.id - b.id);
      localStorage.setItem(STORAGE_KEY, JSON.stringify(logs));

      document.getElementById('inp-odo').value = '';
      document.getElementById('inp-amount').value = '';
      document.getElementById('inp-liters').value = '';
      document.getElementById('inp-note').value = '';
      document.getElementById('inp-full').checked = false;

      showToast('บันทึกเรียบร้อย!');
      render();
    }

    function deleteLog(id, btnEl) {
      if (pendingDeleteId !== id) {
        pendingDeleteId = id;
        btnEl.textContent = 'ยืนยัน?';
        btnEl.style.color = '#ef4444';
        setTimeout(() => {
          if (pendingDeleteId === id) {
            pendingDeleteId = null;
            render();
          }
        }, 3000);
        return;
      }
      pendingDeleteId = null;
      logs = logs.filter(l => l.id !== id);
      localStorage.setItem(STORAGE_KEY, JSON.stringify(logs));
      showToast('ลบรายการแล้ว');
      render();
    }

    function render() {
      const listEl = document.getElementById('history-list');
      document.getElementById('log-count').textContent = logs.length;

      let totalPersonalBaht = 0, totalPersonalLiters = 0;
      let totalFleetBaht = 0, totalFleetLiters = 0;
      let totalAllLiters = 0;

      let lastFullIndex = -1;
      let lastFullSegmentKml = null;
      const computed = logs.map((item, idx) => {
        if (item.type === 'personal') {
          totalPersonalBaht += item.amount;
          totalPersonalLiters += item.liters;
        } else {
          totalFleetBaht += item.amount;
          totalFleetLiters += item.liters;
        }
        totalAllLiters += item.liters;

        let diffKm = idx > 0 ? item.odo - logs[idx - 1].odo : 0;
        let segmentKml = null;

        if (item.isFull) {
          if (lastFullIndex !== -1) {
            const segKm = item.odo - logs[lastFullIndex].odo;
            let segLiters = 0;
            for (let j = lastFullIndex + 1; j <= idx; j++) {
              segLiters += logs[j].liters;
            }
            if (segKm > 0 && segLiters > 0) {
              segmentKml = segKm / segLiters;
              lastFullSegmentKml = segmentKml;
            }
          }
          lastFullIndex = idx;
        }

        return { ...item, diffKm, segmentKml };
      });

      const totalKm = logs.length >= 2 ? logs[logs.length - 1].odo - logs[0].odo : 0;
      const litersAfterFirst = logs.length >= 2 ? totalAllLiters - logs[0].liters : totalAllLiters;
      const avgKml = (totalKm > 0 && litersAfterFirst > 0) ? (totalKm / litersAfterFirst) : null;

      document.getElementById('sum-full-kml').textContent = lastFullSegmentKml ? `${lastFullSegmentKml.toFixed(2)} กม./ล.` : '-';
      document.getElementById('sum-full-note').textContent = lastFullSegmentKml ? 'คำนวณจากเต็มถัง-เต็มถัง' : 'รอเติมเต็มถังครบ 2 ครั้ง';
      document.getElementById('sum-avg-kml').textContent = avgKml ? `${avgKml.toFixed(2)} กม./ล.` : '-';
      document.getElementById('sum-total-km').textContent = `ระยะทางรวม ${totalKm.toLocaleString()} กม.`;

      document.getElementById('sum-personal-baht').textContent = `${totalPersonalBaht.toLocaleString(undefined, { maximumFractionDigits: 2 })} ฿`;
      document.getElementById('sum-personal-liters').textContent = `${totalPersonalLiters.toFixed(2)} ลิตร`;
      document.getElementById('sum-fleet-baht').textContent = `${totalFleetBaht.toLocaleString(undefined, { maximumFractionDigits: 2 })} ฿`;
      document.getElementById('sum-fleet-liters').textContent = `${totalFleetLiters.toFixed(2)} ลิตร`;

      const totalBaht = totalPersonalBaht + totalFleetBaht;
      document.getElementById('sum-baht-per-km').textContent = totalKm > 0 ? `${(totalBaht / totalKm).toFixed(2)} ฿/กม.` : '-';
      document.getElementById('sum-personal-per-km').textContent = totalKm > 0 ? `${(totalPersonalBaht / totalKm).toFixed(2)} ฿/กม.` : '-';

      if (computed.length === 0) {
        listEl.innerHTML = '<div class="empty-state">ยังไม่มีข้อมูลการเติมน้ำมัน<br>เริ่มบันทึกครั้งแรกด้านบนได้เลยครับ</div>';
        return;
      }

      listEl.innerHTML = computed.slice().reverse().map(item => `
        <div class="log-item">
          <div class="log-top">
            <div>
              <span class="tag ${item.type === 'personal' ? 'tag-personal' : 'tag-fleet'}">
                ${item.type === 'personal' ? 'เติมเอง' : 'ฟลีทการ์ด'}
              </span>
              ${item.isFull ? '<span class="tag tag-full">เต็มถัง</span>' : ''}
            </div>
            <div style="display:flex;align-items:center;gap:6px;">
              <span class="log-date">${item.date}</span>
              <button class="btn-del" onclick="deleteLog(${item.id}, this)">✕</button>
            </div>
          </div>
          <div class="log-main">
            <div class="log-amount">${item.amount.toLocaleString(undefined, { maximumFractionDigits: 2 })} ฿ <span style="font-size:0.8rem;font-weight:400;color:var(--muted)">(${item.liters.toFixed(2)} L)</span></div>
            <div class="log-odo">ไมล์ ${item.odo.toLocaleString()}</div>
          </div>
          <div class="log-meta">
            <span>@${item.price.toFixed(2)} ฿/ล.</span>
            ${item.diffKm > 0 ? `<span>วิ่งมา +${item.diffKm.toLocaleString()} กม.</span>` : ''}
            ${item.segmentKml ? `<span class="log-calc">รอบเต็มถัง: ${item.segmentKml.toFixed(2)} กม./ลิตร</span>` : ''}
            ${item.note ? `<span>📝 ${item.note}</span>` : ''}
          </div>
        </div>
      `).join('');
    }

    function exportData() {
      const blob = new Blob([JSON.stringify(logs, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `fuel-logs-${new Date().toISOString().slice(0, 10)}.json`;
      a.click();
      URL.revokeObjectURL(url);
      showToast('ส่งออกไฟล์ JSON แล้ว');
    }

    function importData(e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = ev => {
        try {
          const parsed = JSON.parse(ev.target.result);
          if (Array.isArray(parsed)) {
            logs = parsed.sort((a, b) => a.odo - b.odo || a.id - b.id);
            localStorage.setItem(STORAGE_KEY, JSON.stringify(logs));
            render();
            showToast('นำเข้าข้อมูลเรียบร้อย!');
          } else {
            showToast('รูปแบบไฟล์ไม่ถูกต้อง', true);
          }
        } catch {
          showToast('อ่านไฟล์ไม่สำเร็จ', true);
        }
      };
      reader.readAsText(file);
      e.target.value = '';
    }

    render();
  </script>
</body>
</html>

