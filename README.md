<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<title>Dashboard Owner — KJ Homedecor</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,600;9..144,700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --ink:#20302c; --teal:#1b4b43; --teal-deep:#12332d; --gold:#b98d3e;
    --ivory:#faf7f1; --paper:#ffffff; --line:#e4ddce;
    --fb:#3f6fb3; --ig:#b0508a; --bio:#8a7d3f; --tiktok:#3f3f3f; --thread:#5b6b63;
    --keluarga:#a3623f; --teman:#3f8fa6; --lainnya:#8f8f8f;
    --danger:#b34a3f; --ok:#3f7a5c; --radius:14px;
  }
  *{box-sizing:border-box;}
  html, body{width:100%; height:100%; margin:0; padding:0;}
  body{
    margin:0; font-family:'Inter',sans-serif; background:var(--ivory); color:var(--ink);
    padding-bottom:60px; -webkit-font-smoothing:antialiased; -webkit-tap-highlight-color:transparent;
  }
  header{
    background:linear-gradient(135deg, var(--teal) 0%, var(--teal-deep) 100%);
    color:#fdf9ef; padding:20px 16px 24px; position:relative; overflow:hidden;
  }
  header::after{
    content:""; position:absolute; left:0; right:0; bottom:0; height:6px;
    background:repeating-linear-gradient(90deg, var(--gold) 0 24px, #d8c08a 24px 48px, var(--fb) 48px 72px, var(--ig) 72px 96px, var(--bio) 96px 120px);
    opacity:.9;
  }
  .eyebrow{font-size:11px; letter-spacing:.12em; text-transform:uppercase; color:#d8c9a3; margin:0 0 6px;}
  h1{font-family:'Fraunces',serif; font-weight:600; font-size:clamp(20px,6vw,30px); margin:0 0 2px;}
  header p.sub{margin:0; color:#cddcd6; font-size:12px; line-height:1.4;}
  .wrap{max-width:960px; margin:0 auto; padding:0 12px;}
  @media (max-width:480px){ .wrap{padding:0 12px;} }

  .config-card{
    background:var(--paper); border-radius:var(--radius); box-shadow:0 6px 24px rgba(27,75,67,.08);
    padding:14px 16px; margin-top:-14px; position:relative; z-index:2;
  }
  .config-card label{display:block; font-size:10.5px; font-weight:600; color:#5b6b63; text-transform:uppercase; letter-spacing:.04em; margin-bottom:4px;}
  .config-row{display:flex; gap:10px; flex-wrap:wrap; align-items:flex-end;}
  .config-row > div{flex:1; min-width:140px;}
  @media (max-width:480px){
    .config-row{flex-direction:column; gap:12px;}
    .config-row > div{flex:1; min-width:100%; width:100%;}
    .config-row > div[style*="flex:2"]{flex:1;}
  }
  input, select{
    width:100%; padding:10px 12px; border:1.5px solid var(--line); border-radius:8px;
    font-family:'Inter',sans-serif; font-size:16px; background:#fffefb; color:var(--ink);
    -webkit-appearance:none; appearance:none;
  }
  select{background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8' viewBox='0 0 12 8'%3E%3Cpath fill='%235b6b63' d='M1 1l5 5 5-5'/%3E%3C/svg%3E"); background-repeat:no-repeat; background-position:right 10px center; padding-right:32px;}
  input:focus, select:focus{outline:none; border-color:var(--teal); background-color:#faf9f7;}
  button{
    font-family:'Inter',sans-serif; font-weight:600; font-size:14px; padding:12px 20px;
    border-radius:999px; border:none; cursor:pointer; white-space:nowrap;
    -webkit-appearance:none; appearance:none; touch-action:manipulation;
    transition:all 0.2s ease;
  }
  #loadBtn{background:var(--teal); color:#fdf9ef; box-shadow:0 6px 16px rgba(27,75,67,.25);}
  #loadBtn:active{transform:scale(0.98); box-shadow:0 3px 8px rgba(27,75,67,.15);}
  #loadBtn:hover{background:var(--teal-deep);}
  #loadBtn:disabled{opacity:.6; cursor:not-allowed;}
  @media (max-width:480px){ #loadBtn{width:100%;} }
  #dashStatus{font-size:12px; font-weight:600; margin-top:8px; min-height:16px;}
  #dashStatus.ok{color:var(--ok);} #dashStatus.err{color:var(--danger);}

  section{margin-top:20px;}
  h2.section-title{font-family:'Fraunces',serif; font-size:16px; font-weight:600; margin:0 0 10px; color:var(--teal-deep);}
  @media (max-width:480px){ h2.section-title{font-size:15px; margin:0 0 8px;} }

  .kpi-grid{display:grid; grid-template-columns:repeat(4,1fr); gap:10px;}
  @media (max-width:768px){ .kpi-grid{grid-template-columns:repeat(2,1fr); gap:10px;} }
  @media (max-width:480px){ .kpi-grid{grid-template-columns:1fr 1fr; gap:8px;} }
  .kpi-card{background:var(--paper); border-radius:var(--radius); border:1px solid var(--line); padding:12px 14px; box-shadow:0 4px 14px rgba(32,48,44,.05);}
  .kpi-card .num{font-family:'Fraunces',serif; font-size:clamp(18px,5vw,22px); font-weight:700; color:var(--teal-deep);}
  .kpi-card.gold .num{color:var(--gold);}
  .kpi-card .lbl{font-size:10px; text-transform:uppercase; letter-spacing:.04em; color:#8a938d; margin-top:2px;}
  @media (max-width:480px){ .kpi-card{padding:10px 12px;} .kpi-card .num{font-size:16px;} }

  .funnel{display:flex; gap:0; align-items:stretch; background:var(--paper); border-radius:var(--radius); border:1px solid var(--line); padding:12px; overflow-x:auto;}
  .funnel-step{flex:1; min-width:90px; text-align:center; padding:0 6px; position:relative;}
  .funnel-step:not(:last-child)::after{content:"→"; position:absolute; right:-4px; top:12px; color:#c7c0ac; font-size:14px;}
  .funnel-step .num{font-family:'Fraunces',serif; font-size:clamp(16px,4vw,20px); font-weight:700; color:var(--teal-deep);}
  .funnel-step .lbl{font-size:10px; color:#8a938d; text-transform:uppercase; margin-top:2px;}
  .funnel-step .pct{font-size:11px; color:var(--gold); font-weight:600; margin-top:3px;}
  @media (max-width:480px){ .funnel{padding:10px; gap:0;} .funnel-step{min-width:70px; padding:0 4px;} }

  table{width:100%; border-collapse:collapse; background:var(--paper); border-radius:var(--radius); overflow:hidden; box-shadow:0 4px 14px rgba(32,48,44,.05);}
  th, td{padding:10px 8px; font-size:12px; text-align:left; border-bottom:1px solid var(--line);}
  th{background:#f1ece0; color:#5b6b63; text-transform:uppercase; letter-spacing:.03em; font-size:9.5px; font-weight:600;}
  tr:last-child td{border-bottom:none;}
  td.num{text-align:right; font-variant-numeric:tabular-nums;}
  @media (max-width:480px){
    th, td{padding:8px 6px; font-size:11px;}
    th{font-size:9px;}
    td.num{font-size:10px;}
  }

  .chart-card{background:var(--paper); border-radius:var(--radius); border:1px solid var(--line); padding:14px 12px; box-shadow:0 4px 14px rgba(32,48,44,.05);}
  canvas{width:100%; height:200px; display:block;}
  @media (max-width:480px){ canvas{height:160px;} }

  .empty{text-align:center; color:#9aa39c; padding:16px 12px; font-size:12px;}
  
  .scroll-hint{display:none; text-align:center; color:#b98d3e; font-size:11px; margin-top:6px; font-weight:600;}
  @media (max-width:480px){ .scroll-hint{display:block;} }

  /* Optimize for safe area (notch) */
  @supports(padding:max(0px)){
    body{padding-bottom:calc(60px + max(0px, env(safe-area-inset-bottom)));}
    .wrap{padding-left:max(12px, env(safe-area-inset-left)); padding-right:max(12px, env(safe-area-inset-right));}
    header{padding-left:max(16px, env(safe-area-inset-left)); padding-right:max(16px, env(safe-area-inset-right));}
  }
</style>
</head>
<body>

<header>
  <div class="wrap">
    <p class="eyebrow">KJ Homedecor</p>
    <h1>Dashboard Owner</h1>
    <p class="sub">Ringkasan performa sales, leads, dan closing — data langsung dari Google Sheets.</p>
  </div>
</header>

<div class="wrap">

  <div class="config-card">
    <div class="config-row">
      <div style="flex:2; min-width:220px;">
        <label for="scriptUrl">Google Apps Script Web App URL</label>
        <input type="url" id="scriptUrl" placeholder="https://script.google.com/macros/s/xxxxx/exec">
      </div>
      <div><label for="dateFrom">Dari Tanggal</label><input type="date" id="dateFrom"></div>
      <div><label for="dateTo">Sampai Tanggal</label><input type="date" id="dateTo"></div>
      <div><label for="salesFilter">Sales</label><select id="salesFilter"><option value="all">Semua Sales</option></select></div>
      <div><button id="loadBtn">Muat Data</button></div>
    </div>
    <div id="dashStatus"></div>
  </div>

  <section>
    <h2 class="section-title">Ringkasan Utama</h2>
    <div class="kpi-grid" id="kpiGrid">
      <div class="kpi-card"><div class="num" id="k_chat">–</div><div class="lbl">Chat Masuk</div></div>
      <div class="kpi-card"><div class="num" id="k_penawaran">–</div><div class="lbl">Penawaran</div></div>
      <div class="kpi-card"><div class="num" id="k_invoice">–</div><div class="lbl">Invoice</div></div>
      <div class="kpi-card"><div class="num" id="k_bayar">–</div><div class="lbl">Pembayaran</div></div>
      <div class="kpi-card"><div class="num" id="k_leads">–</div><div class="lbl">Total Leads</div></div>
      <div class="kpi-card"><div class="num" id="k_deals">–</div><div class="lbl">Total Deal</div></div>
      <div class="kpi-card gold" style="grid-column:span 2;"><div class="num" id="k_omset">–</div><div class="lbl">Total Omset</div></div>
    </div>
  </section>

  <section>
    <h2 class="section-title">Funnel Konversi</h2>
    <div class="funnel" id="funnel">
      <div class="funnel-step"><div class="num" id="f_chat">–</div><div class="lbl">Chat</div></div>
      <div class="funnel-step"><div class="num" id="f_penawaran">–</div><div class="lbl">Penawaran</div><div class="pct" id="fp_1">–</div></div>
      <div class="funnel-step"><div class="num" id="f_invoice">–</div><div class="lbl">Invoice</div><div class="pct" id="fp_2">–</div></div>
      <div class="funnel-step"><div class="num" id="f_bayar">–</div><div class="lbl">Bayar</div><div class="pct" id="fp_3">–</div></div>
    </div>
    <p class="scroll-hint">← Swipe untuk melihat lebih banyak</p>
  </section>

  <section>
    <h2 class="section-title">Tren Omset Harian</h2>
    <div class="chart-card"><canvas id="trendChart"></canvas></div>
  </section>

  <section>
    <h2 class="section-title">Per Sumber Trafik</h2>
    <div style="overflow-x:auto; border-radius:var(--radius);">
      <table>
        <thead><tr><th>Sumber</th><th style="text-align:right;">Leads</th><th style="text-align:right;">Deal</th><th style="text-align:right;">Omset</th><th style="text-align:right;">Konversi</th></tr></thead>
        <tbody id="sourceBody"><tr><td colspan="5" class="empty">Muat data untuk melihat ringkasan.</td></tr></tbody>
      </table>
    </div>
  </section>

  <section>
    <h2 class="section-title">Per Sales</h2>
    <div style="overflow-x:auto; border-radius:var(--radius);">
      <table style="min-width:600px;">
        <thead><tr><th>Sales</th><th style="text-align:right;">Chat</th><th style="text-align:right;">Penawaran</th><th style="text-align:right;">Invoice</th><th style="text-align:right;">Bayar</th><th style="text-align:right;">Deal</th><th style="text-align:right;">Omset</th></tr></thead>
        <tbody id="salesBody"><tr><td colspan="7" class="empty">Muat data untuk melihat ringkasan.</td></tr></tbody>
      </table>
    </div>
  </section>

</div>

<script>
const SOURCE_LABELS = {
  fb:'Iklan FB', ig:'Iklan IG', bio:'Bio', tiktok:'TikTok',
  thread:'Thread', keluarga:'Keluarga', teman:'Teman', lainnya:'Lainnya'
};
let rawData = null;

function jsonpFetch(url){
  return new Promise((resolve, reject)=>{
    const cbName = 'cb_' + Date.now() + '_' + Math.floor(Math.random()*100000);
    const script = document.createElement('script');
    const timeout = setTimeout(()=>{ cleanup(); reject(new Error('Waktu tunggu habis. Cek URL Apps Script.')); }, 15000);
    function cleanup(){ delete window[cbName]; script.remove(); clearTimeout(timeout); }
    window[cbName] = (data)=>{ cleanup(); resolve(data); };
    script.onerror = ()=>{ cleanup(); reject(new Error('Gagal memuat data. Pastikan URL benar dan deployment "Anyone".')); };
    script.src = url + (url.includes('?') ? '&' : '?') + 'callback=' + cbName;
    document.body.appendChild(script);
  });
}

function toDate(v){ const d = new Date(v); return isNaN(d) ? null : d; }
function rp(n){ return 'Rp ' + Math.round(n||0).toLocaleString('id-ID'); }
function pct(a,b){ return (!b) ? '—' : Math.round((a/b)*100) + '%'; }

function populateSalesFilter(){
  const names = new Set();
  (rawData.reportHarian||[]).forEach(r=>{ if(r['Sales']) names.add(r['Sales']); });
  const sel = document.getElementById('salesFilter');
  sel.innerHTML = '<option value="all">Semua Sales</option>' +
    [...names].map(n=>`<option value="${n}">${n}</option>`).join('');
}

function filterByDate(rows, dateKey, start, end, salesKey, salesFilter){
  return rows.filter(r=>{
    const d = toDate(r[dateKey]);
    if(!d) return false;
    if(start && d < start) return false;
    if(end && d > end) return false;
    if(salesKey && salesFilter && salesFilter !== 'all' && r[salesKey] !== salesFilter) return false;
    return true;
  });
}

function renderDashboard(){
  if(!rawData) return;
  const start = document.getElementById('dateFrom').value ? new Date(document.getElementById('dateFrom').value) : null;
  const endRaw = document.getElementById('dateTo').value;
  const end = endRaw ? new Date(endRaw + 'T23:59:59') : null;
  const salesFilter = document.getElementById('salesFilter').value;

  const report = filterByDate(rawData.reportHarian||[], 'Tanggal', start, end, 'Sales', salesFilter);
  const leads = filterByDate(rawData.leads||[], 'Tanggal', start, end, 'Sales', salesFilter);
  const deals = filterByDate(rawData.deals||[], 'Tanggal', start, end, 'Sales', salesFilter);

  let chat=0, penawaran=0, invoice=0, bayar=0;
  report.forEach(r=>{
    chat += (Number(r['FB Chat'])||0) + (Number(r['IG Chat'])||0) + (Number(r['Bio Chat'])||0);
    penawaran += (Number(r['FB Penawaran'])||0) + (Number(r['IG Penawaran'])||0) + (Number(r['Bio Penawaran'])||0);
    invoice += (Number(r['FB Invoice'])||0) + (Number(r['IG Invoice'])||0) + (Number(r['Bio Invoice'])||0);
    bayar += (Number(r['FB Bayar'])||0) + (Number(r['IG Bayar'])||0) + (Number(r['Bio Bayar'])||0);
  });
  const totalOmset = deals.reduce((s,d)=>s + (Number(d['Omset'])||0), 0);

  document.getElementById('k_chat').textContent = chat;
  document.getElementById('k_penawaran').textContent = penawaran;
  document.getElementById('k_invoice').textContent = invoice;
  document.getElementById('k_bayar').textContent = bayar;
  document.getElementById('k_leads').textContent = leads.length;
  document.getElementById('k_deals').textContent = deals.length;
  document.getElementById('k_omset').textContent = rp(totalOmset);

  document.getElementById('f_chat').textContent = chat;
  document.getElementById('f_penawaran').textContent = penawaran;
  document.getElementById('f_invoice').textContent = invoice;
  document.getElementById('f_bayar').textContent = bayar;
  document.getElementById('fp_1').textContent = pct(penawaran, chat);
  document.getElementById('fp_2').textContent = pct(invoice, penawaran);
  document.getElementById('fp_3').textContent = pct(bayar, invoice);

  // Per sumber
  const sourceStats = {};
  Object.keys(SOURCE_LABELS).forEach(k=> sourceStats[k] = {leads:0, deals:0, omset:0});
  leads.forEach(l=>{ const s = l['Sumber']; if(sourceStats[s]) sourceStats[s].leads++; });
  deals.forEach(d=>{ const s = d['Sumber']; if(sourceStats[s]){ sourceStats[s].deals++; sourceStats[s].omset += Number(d['Omset'])||0; } });
  const sourceBody = document.getElementById('sourceBody');
  const sourceRows = Object.keys(SOURCE_LABELS).map(k=>{
    const s = sourceStats[k];
    return `<tr><td>${SOURCE_LABELS[k]}</td><td class="num">${s.leads}</td><td class="num">${s.deals}</td><td class="num">${rp(s.omset)}</td><td class="num">${pct(s.deals,s.leads)}</td></tr>`;
  });
  sourceBody.innerHTML = sourceRows.join('');

  // Per sales
  const salesStats = {};
  report.forEach(r=>{
    const name = r['Sales'] || '(tanpa nama)';
    if(!salesStats[name]) salesStats[name] = {chat:0,penawaran:0,invoice:0,bayar:0,deals:0,omset:0};
    salesStats[name].chat += (Number(r['FB Chat'])||0)+(Number(r['IG Chat'])||0)+(Number(r['Bio Chat'])||0);
    salesStats[name].penawaran += (Number(r['FB Penawaran'])||0)+(Number(r['IG Penawaran'])||0)+(Number(r['Bio Penawaran'])||0);
    salesStats[name].invoice += (Number(r['FB Invoice'])||0)+(Number(r['IG Invoice'])||0)+(Number(r['Bio Invoice'])||0);
    salesStats[name].bayar += (Number(r['FB Bayar'])||0)+(Number(r['IG Bayar'])||0)+(Number(r['Bio Bayar'])||0);
  });
  deals.forEach(d=>{
    const name = d['Sales'] || '(tanpa nama)';
    if(!salesStats[name]) salesStats[name] = {chat:0,penawaran:0,invoice:0,bayar:0,deals:0,omset:0};
    salesStats[name].deals += 1;
    salesStats[name].omset += Number(d['Omset'])||0;
  });
  const salesBody = document.getElementById('salesBody');
  const salesNames = Object.keys(salesStats);
  if(salesNames.length === 0){
    salesBody.innerHTML = '<tr><td colspan="7" class="empty">Belum ada data pada rentang ini.</td></tr>';
  } else {
    salesBody.innerHTML = salesNames.map(name=>{
      const s = salesStats[name];
      return `<tr><td>${name}</td><td class="num">${s.chat}</td><td class="num">${s.penawaran}</td><td class="num">${s.invoice}</td><td class="num">${s.bayar}</td><td class="num">${s.deals}</td><td class="num">${rp(s.omset)}</td></tr>`;
    }).join('');
  }

  drawTrendChart(deals);
}

function drawTrendChart(deals){
  const canvas = document.getElementById('trendChart');
  const ctx = canvas.getContext('2d');
  const dpr = window.devicePixelRatio || 1;
  const cssWidth = canvas.clientWidth || canvas.parentElement.clientWidth;
  const cssHeight = window.innerWidth <= 480 ? 160 : 220;
  canvas.width = cssWidth * dpr;
  canvas.height = cssHeight * dpr;
  ctx.setTransform(dpr,0,0,dpr,0,0);
  ctx.clearRect(0,0,cssWidth,cssHeight);

  const byDate = {};
  deals.forEach(d=>{
    const dt = toDate(d['Tanggal']);
    if(!dt) return;
    const key = dt.toISOString().slice(0,10);
    byDate[key] = (byDate[key]||0) + (Number(d['Omset'])||0);
  });
  const dates = Object.keys(byDate).sort();

  if(dates.length === 0){
    ctx.fillStyle = '#9aa39c';
    ctx.font = '13px Inter';
    ctx.fillText('Belum ada data omset pada rentang ini.', 12, cssHeight/2);
    return;
  }

  const padding = {left:44, right:12, top:14, bottom:34};
  const chartW = cssWidth - padding.left - padding.right;
  const chartH = cssHeight - padding.top - padding.bottom;
  const maxVal = Math.max(...dates.map(d=>byDate[d]), 1);
  const barGap = 6;
  const barW = Math.max(6, (chartW / dates.length) - barGap);

  // axis
  ctx.strokeStyle = '#e4ddce';
  ctx.beginPath();
  ctx.moveTo(padding.left, padding.top);
  ctx.lineTo(padding.left, padding.top + chartH);
  ctx.lineTo(padding.left + chartW, padding.top + chartH);
  ctx.stroke();

  ctx.fillStyle = '#8a938d';
  ctx.font = '10px Inter';
  ctx.fillText(rp(maxVal), 2, padding.top + 8);
  ctx.fillText('0', 2, padding.top + chartH);

  dates.forEach((d,i)=>{
    const val = byDate[d];
    const h = (val / maxVal) * chartH;
    const x = padding.left + i * (barW + barGap) + barGap/2;
    const y = padding.top + chartH - h;
    ctx.fillStyle = '#b98d3e';
    ctx.fillRect(x, y, barW, h);
    if(dates.length <= 15){
      ctx.save();
      ctx.translate(x + barW/2, padding.top + chartH + 12);
      ctx.rotate(-Math.PI/5);
      ctx.fillStyle = '#5b6b63';
      ctx.font = '9.5px Inter';
      ctx.textAlign = 'right';
      ctx.fillText(d.slice(5), 0, 0);
      ctx.restore();
    }
  });
}

document.getElementById('loadBtn').addEventListener('click', async ()=>{
  const statusEl = document.getElementById('dashStatus');
  const url = document.getElementById('scriptUrl').value.trim();
  if(!url){ statusEl.className='err'; statusEl.textContent='Tempel URL Google Apps Script Web App terlebih dahulu.'; return; }
  const btn = document.getElementById('loadBtn');
  btn.disabled = true;
  statusEl.className=''; statusEl.textContent='Memuat data dari Google Sheets...';
  try{
    const data = await jsonpFetch(url);
    rawData = data;
    populateSalesFilter();
    renderDashboard();
    statusEl.className='ok';
    statusEl.textContent = `Data dimuat: ${(data.reportHarian||[]).length} laporan, ${(data.leads||[]).length} leads, ${(data.deals||[]).length} deal.`;
  }catch(err){
    statusEl.className='err';
    statusEl.textContent = err.message || 'Gagal memuat data.';
  }finally{
    btn.disabled = false;
  }
});

document.getElementById('dateFrom').addEventListener('change', renderDashboard);
document.getElementById('dateTo').addEventListener('change', renderDashboard);
document.getElementById('salesFilter').addEventListener('change', renderDashboard);
window.addEventListener('resize', ()=>{ if(rawData) drawTrendChart((rawData.deals||[])); });
</script>

</body>
</html>
