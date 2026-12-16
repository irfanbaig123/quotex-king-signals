<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>QUOTEX KING AI — Login Protected</title>
<style>
*{box-sizing:border-box}
body{margin:0;padding:14px;background:#07111f;color:#eef5ff;font-family:Arial,sans-serif}
header{text-align:center;color:#00e6a0;margin-bottom:8px}
header h1{margin:6px 0 4px}
header p{margin:0;color:#9eb3c9;font-size:13px}
.card{background:#14243a;border:1px solid #24496b;border-radius:14px;padding:15px;margin:13px 0}
h2{color:#00e6a0;font-size:17px;margin:0 0 10px}
.row{display:grid;grid-template-columns:1fr 1fr;gap:10px}
@media(max-width:600px){.row{grid-template-columns:1fr}}
select,button,input{width:100%;padding:12px;margin:6px 0;border:0;border-radius:8px;font-size:15px}
select,input{background:#263950;color:#fff;border:1px solid #355273}
button{background:#00df91;color:#06121e;font-weight:bold;cursor:pointer}
button:hover{background:#00f29e}
button.secondary{background:#233952;color:#dceaff;border:1px solid #385a82}
.price{font-size:26px;text-align:center;font-weight:bold;margin:12px 0 6px}
.status{text-align:center;color:#ffc65c;font-size:14px;min-height:20px}
#chart{width:100%;height:250px;background:#091525;border-radius:10px;border:1px solid #1b3450;display:block}
.signal{text-align:center;font-size:30px;font-weight:bold;padding:12px;letter-spacing:1px}
.small{font-size:12px;color:#a9bbce;text-align:center;line-height:1.45}
.green{color:#00e6a0}
.red{color:#ff5268}
.warn{color:#ffc65c}
.badge{display:inline-block;padding:3px 8px;border-radius:999px;font-size:11px;font-weight:bold;background:#1d3552;color:#8cc4ff;margin-left:6px}
.ta-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:8px;margin-top:10px}
.ta-box{background:#0b192c;border:1px solid #1f3c5c;border-radius:8px;padding:9px;font-size:12px}
.ta-box span{color:#8fa6bf;display:block;margin-bottom:2px}
.hist-item{padding:7px 8px;border-bottom:1px solid #223b59;font-size:12px;text-align:left}
.hist-item:last-child{border-bottom:0}
#loginGate{max-width:420px;margin:50px auto;background:#14243a;border:1px solid #24496b;border-radius:14px;padding:22px;text-align:center}
#appRoot{display:none}
.top-bar{display:flex;justify-content:space-between;align-items:center;gap:10px;margin-bottom:8px}
.top-bar button{width:auto;padding:8px 14px;font-size:13px;margin:0}
</style>
</head>
<body>

<div id="loginGate">
  <h2 style="font-size:22px">🔐 QUOTEX KING AI LOGIN</h2>
  <p class="small" style="margin-bottom:12px">Dashboard open karne ke liye access password enter karein</p>
  <input type="password" id="passInput" placeholder="Enter Password" onkeydown="if(event.key==='Enter')unlockApp()">
  <button onclick="unlockApp()">🔓 UNLOCK DASHBOARD</button>
  <p class="status" id="loginMsg"></p>
</div>

<div id="appRoot">
  <div class="top-bar">
    <span class="small" style="text-align:left">Status: <strong class="green">Authenticated</strong></span>
    <button class="secondary" onclick="lockApp()">🔒 Lock</button>
  </div>

  <header>
    <h1>👑 QUOTEX KING AI</h1>
    <p>LIVE FOREX • OTC SIMULATOR • CANDLE SIGNAL • PRICE ACTION + TECHNICAL</p>
  </header>

  <div class="card">
    <h2>MARKET MODE & PAIR <span class="badge" id="modeBadge">LIVE FOREX</span></h2>
    <div class="row">
      <div>
        <label class="small">Market Type</label>
        <select id="mode">
          <option value="live">Live Forex / Gold (biquote API)</option>
          <option value="otc">OTC All Markets (Simulated Feed)</option>
        </select>
      </div>
      <div>
        <label class="small">Asset / Pair</label>
        <select id="pair"></select>
      </div>
    </div>
    <div class="price" id="price">Loading price...</div>
    <div class="status" id="market">Connecting...</div>
  </div>

  <div class="card">
    <h2>LIVE CANDLE CHART & PRICE ACTION ZONES</h2>
    <div class="row">
      <div>
        <label class="small">Timeframe</label>
        <select id="tf">
          <option value="1m">1 Minute</option>
          <option value="5m">5 Minutes</option>
          <option value="15m">15 Minutes</option>
          <option value="1h">1 Hour</option>
        </select>
      </div>
      <div>
        <label class="small">Signal Expiry</label>
        <select id="expiry">
          <option>30 Seconds</option>
          <option selected>1 Minute</option>
          <option>2 Minutes</option>
          <option>3 Minutes</option>
          <option>5 Minutes</option>
          <option>10 Minutes</option>
          <option>15 Minutes</option>
          <option>30 Minutes</option>
        </select>
      </div>
    </div>
    <canvas id="chart"></canvas>
    <p class="small">Green/Red candles • Dashed lines = Price Action Resistance (High) & Support (Low) • Blue/Yellow = EMA 9 / 21</p>
  </div>

  <div class="card">
    <h2>CANDLE TRADE SIGNAL (PRICE ACTION + TECHNICAL)</h2>
    <div class="row">
      <button onclick="analyse()">🤖 ANALYSE CANDLE NOW</button>
      <button class="secondary" id="autoBtn" onclick="toggleAuto()">⏱ AUTO CANDLE SCAN: OFF</button>
    </div>
    <div class="signal" id="signal">NO SIGNAL</div>
    <p class="status" id="reason">Click ANALYSE CANDLE NOW for Price Action + Technical signal</p>

    <div class="ta-grid">
      <div class="ta-box"><span>Price Action Structure</span><strong id="paInfo">—</strong></div>
      <div class="ta-box"><span>Last Candle & Wick</span><strong id="cdInfo">—</strong></div>
      <div class="ta-box"><span>EMA (9 / 21)</span><strong id="emaInfo">—</strong></div>
      <div class="ta-box"><span>RSI (14) & Score</span><strong id="rsiInfo">—</strong></div>
    </div>
    <p class="small" id="details" style="margin-top:10px"></p>
  </div>

  <div class="card">
    <h2>OTC NOTICE</h2>
    <p class="small warn">
      Real Quotex OTC live feed public web API par open nahi hota. OTC mode mein har OTC pair ke liye realistic synthetic candle stream chalti hai taake aap practice/testing kar sakein—live real-money execution se pehle apne broker chart zaroor check karein.
    </p>
  </div>

  <div class="card">
    <h2>SIGNAL HISTORY</h2>
    <div id="history" class="small">No signals yet</div>
  </div>
</div>

<script>
const ACCESS_PASS = "Irfan6189";
const AUTH_KEY = "qk_ai_auth_v1";
const API_BASE = "https://biquote.io/api/";
const $ = id => document.getElementById(id);

const LIVE_PAIRS = [
  { value: "EURUSD", label: "EUR/USD", base: 1.0850, step: 0.00025, dec: 5 },
  { value: "GBPUSD", label: "GBP/USD", base: 1.2720, step: 0.00030, dec: 5 },
  { value: "USDJPY", label: "USD/JPY", base: 154.20, step: 0.04,    dec: 3 },
  { value: "AUDUSD", label: "AUD/USD", base: 0.6580, step: 0.00022, dec: 5 },
  { value: "USDCAD", label: "USD/CAD", base: 1.3920, step: 0.00025, dec: 5 },
  { value: "XAUUSD", label: "GOLD XAU/USD", base: 2650.0, step: 0.85, dec: 2 }
];

const OTC_PAIRS = [
  { value: "EURUSD-OTC", label: "EUR/USD OTC", base: 1.0842, step: 0.00035, dec: 5 },
  { value: "GBPUSD-OTC", label: "GBP/USD OTC", base: 1.2705, step: 0.00040, dec: 5 },
  { value: "USDJPY-OTC", label: "USD/JPY OTC", base: 154.45, step: 0.05,    dec: 3 },
  { value: "AUDUSD-OTC", label: "AUD/USD OTC", base: 0.6565, step: 0.00028, dec: 5 },
  { value: "USDCAD-OTC", label: "USD/CAD OTC", base: 1.3940, step: 0.00032, dec: 5 },
  { value: "USDCHF-OTC", label: "USD/CHF OTC", base: 0.8830, step: 0.00025, dec: 5 },
  { value: "EURJPY-OTC", label: "EUR/JPY OTC", base: 167.30, step: 0.06,    dec: 3 },
  { value: "GBPJPY-OTC", label: "GBP/JPY OTC", base: 196.10, step: 0.08,    dec: 3 },
  { value: "XAUUSD-OTC", label: "GOLD OTC",    base: 2654.0, step: 1.10,    dec: 2 }
];

let bars = [];
let lastQuote = null;
let autoTimer = null;
let lastAnalyzedCandleTime = null;
let appInitialized = false;
const otcStore = {};

function unlockApp() {
  const val = $("passInput").value.trim();
  if (val === ACCESS_PASS) {
    sessionStorage.setItem(AUTH_KEY, "1");
    $("loginMsg").textContent = "";
    $("passInput").value = "";
    showDashboard();
  } else {
    $("loginMsg").textContent = "Wrong password! Dobara try karein.";
  }
}

function lockApp() {
  sessionStorage.removeItem(AUTH_KEY);
  if (autoTimer) {
    clearInterval(autoTimer);
    autoTimer = null;
    $("autoBtn").textContent = "⏱ AUTO CANDLE SCAN: OFF";
  }
  $("appRoot").style.display = "none";
  $("loginGate").style.display = "block";
  $("loginMsg").textContent = "Dashboard locked.";
}

function showDashboard() {
  $("loginGate").style.display = "none";
  $("appRoot").style.display = "block";
  if (!appInitialized) {
    appInitialized = true;
    populatePairs();
    load();
    setInterval(() => {
      if (sessionStorage.getItem(AUTH_KEY) === "1") load();
    }, 15000);
  } else {
    draw();
  }
}

function populatePairs() {
  const mode = $("mode").value;
  const list = mode === "live" ? LIVE_PAIRS : OTC_PAIRS;
  const prev = $("pair").value;
  $("pair").innerHTML = list.map(p => `<option value="${p.value}">${p.label}</option>`).join("");
  if (list.some(p => p.value === prev)) $("pair").value = prev;
  $("modeBadge").textContent = mode === "live" ? "LIVE FOREX" : "OTC SIM";
}

function getPairMeta() {
  const mode = $("mode").value;
  const sym = $("pair").value;
  const list = mode === "live" ? LIVE_PAIRS : OTC_PAIRS;
  return list.find(p => p.value === sym) || list[0];
}

function tfSeconds(tf) {
  return tf === "1m" ? 60 : tf === "5m" ? 300 : tf === "15m" ? 900 : 3600;
}

function ensureOtcSeries(meta, tf) {
  const key = `${meta.value}_${tf}`;
  const sec = tfSeconds(tf);
  if (!otcStore[key]) {
    const nowSec = Math.floor(Date.now() / 1000);
    let cur = meta.base;
    const arr = [];
    for (let i = 95; i >= 1; i--) {
      const t = (nowSec - i * sec) * 1000;
      const open = cur;
      const drift = Math.sin(i * 0.45) * meta.step * 0.8 + (Math.random() - 0.49) * meta.step * 2.4;
      const close = Math.max(meta.step * 10, open + drift);
      const high = Math.max(open, close) + Math.random() * meta.step * 1.4;
      const low = Math.min(open, close) - Math.random() * meta.step * 1.4;
      arr.push({ time: t, open, high, low, close, isOpen: false });
      cur = close;
    }
    otcStore[key] = { candles: arr, lastBucket: Math.floor(Date.now() / 1000 / sec) };
  }

  const state = otcStore[key];
  const curBucket = Math.floor(Date.now() / 1000 / sec);
  if (curBucket > state.lastBucket) {
    const prevClose = state.candles[state.candles.length - 1].close;
    const move = (Math.random() - 0.495) * meta.step * 2.2;
    const close = Math.max(meta.step * 10, prevClose + move);
    const high = Math.max(prevClose, close) + Math.random() * meta.step * 1.2;
    const low = Math.min(prevClose, close) - Math.random() * meta.step * 1.2;
    state.candles.push({
      time: state.lastBucket * sec * 1000,
      open: prevClose,
      high,
      low,
      close,
      isOpen: false
    });
    if (state.candles.length > 100) state.candles.shift();
    state.lastBucket = curBucket;
  }

  const lastClosed = state.candles[state.candles.length - 1];
  return {
    bars: state.candles.slice(-80),
    quote: {
      mid: lastClosed.close,
      source: "OTC-Simulated-Feed",
      marketState: "open",
      stale: false
    }
  };
}

async function load() {
  const mode = $("mode").value;
  const meta = getPairMeta();
  const interval = $("tf").value;
  $("market").textContent = "Checking market data...";

  if (mode === "otc") {
    const sim = ensureOtcSeries(meta, interval);
    lastQuote = sim.quote;
    bars = sim.bars;
    $("price").textContent = Number(lastQuote.mid).toFixed(meta.dec);
    $("market").textContent = "OTC FEED • Simulated Candle Stream";
    draw();
    if (autoTimer) checkNewCandleAuto();
    return;
  }

  try {
    const [p, c] = await Promise.all([
      fetch(`${API_BASE}${meta.value}?allowStale=false`),
      fetch(`${API_BASE}${meta.value}/ohlc?interval=${interval}&limit=100`)
    ]);
    if (!p.ok || !c.ok) throw new Error("API response unavailable");
    const quote = await p.json();
    const candles = await c.json();
    if (quote.stale || quote.marketState !== "open") throw new Error("Market closed or stale quote");
    const cleanBars = (candles.bars || []).filter(x => !x.isOpen);
    if (cleanBars.length < 30) throw new Error("Not enough closed candles");

    lastQuote = quote;
    bars = cleanBars.slice(-80);
    $("price").textContent = Number(quote.mid).toFixed(meta.dec);
    $("market").textContent = `LIVE FOREX • ${quote.source || "biquote.io"}`;
    draw();
    if (autoTimer) checkNewCandleAuto();
  } catch (e) {
    lastQuote = null;
    bars = [];
    $("price").textContent = "Unavailable";
    $("market").textContent = e.message;
    draw();
  }
}

function emaArray(values, period) {
  if (!values.length) return [];
  const k = 2 / (period + 1);
  const out = [values[0]];
  for (let i = 1; i < values.length; i++) {
    out.push(values[i] * k + out[i - 1] * (1 - k));
  }
  return out;
}

function emaLast(values, period) {
  const arr = emaArray(values, period);
  return arr[arr.length - 1];
}

function rsiLast(values, period = 14) {
  if (values.length <= period) return 50;
  let gains = 0, losses = 0;
  for (let i = values.length - period; i < values.length; i++) {
    const d = values[i] - values[i - 1];
    if (d > 0) gains += d;
    else losses -= d;
  }
  if (losses === 0) return 100;
  const rs = gains / losses;
  return 100 - 100 / (1 + rs);
}

function getPriceActionLevels(slice) {
  const recent = slice.slice(-25);
  const resistance = Math.max(...recent.map(b => b.high));
  const support = Math.min(...recent.map(b => b.low));

  const highs = recent.map(b => b.high);
  const lows = recent.map(b => b.low);
  const prevHigh = Math.max(...highs.slice(0, -3));
  const currHigh = Math.max(...highs.slice(-3));
  const prevLow = Math.min(...lows.slice(0, -3));
  const currLow = Math.min(...lows.slice(-3));

  let structure = "Range / Sideways";
  if (currHigh > prevHigh && currLow >= prevLow) structure = "Bullish Structure (HH/HL)";
  else if (currLow < prevLow && currHigh <= prevHigh) structure = "Bearish Structure (LH/LL)";

  return { resistance, support, structure };
}

function draw() {
  const c = $("chart"), ctx = c.getContext("2d");
  const w = c.clientWidth || 300, h = 250, s = window.devicePixelRatio || 1;
  c.width = w * s;
  c.height = h * s;
  ctx.setTransform(s, 0, 0, s, 0, 0);
  ctx.clearRect(0, 0, w, h);

  if (!bars.length) {
    ctx.fillStyle = "#9eb3c9";
    ctx.font = "13px Arial";
    ctx.fillText("No candle data available for chart", 16, 32);
    return;
  }

  const closes = bars.map(b => b.close);
  const ema9Series = emaArray(closes, 9);
  const ema21Series = emaArray(closes, 21);
  const { resistance, support } = getPriceActionLevels(bars);

  const hi = Math.max(...bars.map(b => b.high), resistance);
  const lo = Math.min(...bars.map(b => b.low), support);
  const padY = 14;
  const y = v => h - padY - ((v - lo) / (hi - lo || 1)) * (h - padY * 2);
  const step = w / bars.length;

  ctx.save();
  ctx.setLineDash([5, 4]);
  ctx.lineWidth = 1;

  ctx.strokeStyle = "#ff6b81";
  ctx.beginPath();
  ctx.moveTo(0, y(resistance));
  ctx.lineTo(w, y(resistance));
  ctx.stroke();

  ctx.strokeStyle = "#2ed573";
  ctx.beginPath();
  ctx.moveTo(0, y(support));
  ctx.lineTo(w, y(support));
  ctx.stroke();
  ctx.restore();

  bars.forEach((b, i) => {
    const x = i * step + step / 2;
    const bull = b.close >= b.open;
    const col = bull ? "#00e6a0" : "#ff5268";
    ctx.strokeStyle = col;
    ctx.fillStyle = col;
    ctx.beginPath();
    ctx.moveTo(x, y(b.high));
    ctx.lineTo(x, y(b.low));
    ctx.stroke();

    const top = Math.min(y(b.open), y(b.close));
    const bodyH = Math.max(2, Math.abs(y(b.open) - y(b.close)));
    const bodyW = Math.max(2, step * 0.62);
    ctx.fillRect(x - bodyW / 2, top, bodyW, bodyH);
  });

  ctx.strokeStyle = "#4dabff";
  ctx.lineWidth = 1.6;
  ctx.beginPath();
  ema9Series.forEach((v, i) => {
    const x = i * step + step / 2;
    if (i === 0) ctx.moveTo(x, y(v));
    else ctx.lineTo(x, y(v));
  });
  ctx.stroke();

  ctx.strokeStyle = "#ffd166";
  ctx.lineWidth = 1.6;
  ctx.beginPath();
  ema21Series.forEach((v, i) => {
    const x = i * step + step / 2;
    if (i === 0) ctx.moveTo(x, y(v));
    else ctx.lineTo(x, y(v));
  });
  ctx.stroke();
}

function analyse(isAuto = false) {
  if (!lastQuote || bars.length < 30) {
    $("signal").textContent = "NO SIGNAL";
    $("signal").className = "signal warn";
    $("reason").textContent = "Fresh market data unavailable";
    return;
  }

  const meta = getPairMeta();
  const closes = bars.map(b => b.close);
  const fast = emaLast(closes.slice(-45), 9);
  const slow = emaLast(closes.slice(-45), 21);
  const rsiVal = rsiLast(closes, 14);
  const last = bars[bars.length - 1];
  const prev = bars[bars.length - 2];
  const { resistance, support, structure } = getPriceActionLevels(bars);

  const range = Math.max(last.high - last.low, 1e-9);
  const body = Math.abs(last.close - last.open);
  const upperWick = last.high - Math.max(last.open, last.close);
  const lowerWick = Math.min(last.open, last.close) - last.low;
  const isBullCandle = last.close > last.open;
  const isBearCandle = last.close < last.open;

  const nearSupport = Math.abs(last.close - support) <= (resistance - support) * 0.14 || lowerWick > body * 1.2;
  const nearResistance = Math.abs(resistance - last.close) <= (resistance - support) * 0.14 || upperWick > body * 1.2;

  let candleType = "Neutral / Doji";
  if (lowerWick > body * 1.5 && isBullCandle) candleType = "Bullish Hammer / Rejection";
  else if (upperWick > body * 1.5 && isBearCandle) candleType = "Shooting Star / Rejection";
  else if (isBullCandle && body / range > 0.6) candleType = "Strong Bullish Candle";
  else if (isBearCandle && body / range > 0.6) candleType = "Strong Bearish Candle";

  let score = 0;
  const reasons = [];

  if (fast > slow) { score += 1; reasons.push("EMA9>EMA21"); }
  else if (fast < slow) { score -= 1; reasons.push("EMA9<EMA21"); }

  if (rsiVal >= 52 && rsiVal <= 70) { score += 1; reasons.push("RSI Bull Zone"); }
  else if (rsiVal >= 30 && rsiVal <= 48) { score -= 1; reasons.push("RSI Bear Zone"); }

  if (structure.includes("Bullish")) { score += 1; reasons.push("HH/HL Structure"); }
  else if (structure.includes("Bearish")) { score -= 1; reasons.push("LH/LL Structure"); }

  if (isBullCandle && (nearSupport || last.close > prev.high)) {
    score += 1;
    reasons.push(nearSupport ? "Support Bounce" : "Breakout Candle");
  } else if (isBearCandle && (nearResistance || last.close < prev.low)) {
    score -= 1;
    reasons.push(nearResistance ? "Resistance Rejection" : "Breakdown Candle");
  }

  let result = "NO SIGNAL";
  let why = "Mixed price action & indicator signals — wait for cleaner candle";
  let cls = "signal warn";

  if (score >= 2 && isBullCandle) {
    result = "CALL";
    why = "Bullish confluence: " + reasons.join(" + ");
    cls = "signal green";
  } else if (score <= -2 && isBearCandle) {
    result = "PUT";
    why = "Bearish confluence: " + reasons.join(" + ");
    cls = "signal red";
  }

  $("signal").textContent = result;
  $("signal").className = cls;
  $("reason").textContent = why;
  $("paInfo").textContent = `${structure} | S:${support.toFixed(meta.dec)} R:${resistance.toFixed(meta.dec)}`;
  $("cdInfo").textContent = `${candleType} (Body ${(body / range * 100).toFixed(0)}%)`;
  $("emaInfo").textContent = `${fast.toFixed(meta.dec)} / ${slow.toFixed(meta.dec)}`;
  $("rsiInfo").textContent = `RSI ${rsiVal.toFixed(1)} | Score ${score > 0 ? "+" + score : score}`;
  $("details").textContent = `${isAuto ? "[AUTO] " : ""}${$("pair").options[$("pair").selectedIndex].text} (${$("tf").value}) • Price: ${Number(lastQuote.mid).toFixed(meta.dec)} • Expiry: ${$("expiry").value}`;

  const hist = $("history");
  if (hist.textContent === "No signals yet") hist.innerHTML = "";
  const div = document.createElement("div");
  div.className = "hist-item";
  const colorClass = result === "CALL" ? "green" : result === "PUT" ? "red" : "warn";
  div.innerHTML = `<strong>${new Date().toLocaleTimeString()}</strong> — ${$("pair").value} [${$("tf").value}] — <span class="${colorClass}"><strong>${result}</strong></span> (${$("expiry").value})<br><span style="color:#8da4be">${why}</span>`;
  hist.prepend(div);
}

function checkNewCandleAuto() {
  if (!bars.length) return;
  const latestTime = bars[bars.length - 1].time;
  if (latestTime && latestTime !== lastAnalyzedCandleTime) {
    lastAnalyzedCandleTime = latestTime;
    analyse(true);
  }
}

function toggleAuto() {
  if (autoTimer) {
    clearInterval(autoTimer);
    autoTimer = null;
    $("autoBtn").textContent = "⏱ AUTO CANDLE SCAN: OFF";
  } else {
    lastAnalyzedCandleTime = bars.length ? bars[bars.length - 1].time : null;
    analyse(true);
    autoTimer = setInterval(load, 5000);
    $("autoBtn").textContent = "⏱ AUTO CANDLE SCAN: ON (5s)";
  }
}

$("mode").addEventListener("change", () => {
  populatePairs();
  lastAnalyzedCandleTime = null;
  load();
});
$("pair").addEventListener("change", () => {
  lastAnalyzedCandleTime = null;
  load();
});
$("tf").addEventListener("change", () => {
  lastAnalyzedCandleTime = null;
  load();
});
window.addEventListener("resize", () => {
  if (sessionStorage.getItem(AUTH_KEY) === "1") draw();
});

if (sessionStorage.getItem(AUTH_KEY) === "1") {
  showDashboard();
}
</script>
</body>
</html>
