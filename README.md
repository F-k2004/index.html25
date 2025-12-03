<!DOCTYPE html>
<html lang="fa">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>⚡ رعد و برق — Lightning Storm</title>
<style>
  :root{
    --bg:#02000a;
    --panel-bg: rgba(255,255,255,0.04);
    --accent: #7df9ff;
    --accent2: #9b6bff;
    color-scheme: dark;
  }
  *{box-sizing:border-box}
  body{
    margin:0;
    min-height:100vh;
    background: radial-gradient(ellipse at 20% 10%, #06102a 0%, #02000a 30%, #000 100%);
    font-family: Inter, Roboto, "Helvetica Neue", Arial, sans-serif;
    display:flex;
    align-items:flex-start;
    justify-content:center;
    color:#e6f7ff;
  }
  canvas{ display:block; width:100vw; height:100vh; }

  /* کنترل‌ها */
  .ui{
    position: absolute;
    left: 20px;
    top: 20px;
    background: var(--panel-bg);
    border: 1px solid rgba(125,249,255,0.06);
    padding: 12px;
    border-radius: 10px;
    backdrop-filter: blur(6px);
    box-shadow: 0 6px 20px rgba(0,0,0,0.6);
    width: 280px;
  }
  .ui h2{ margin:0 0 8px 0; font-size:16px; color:var(--accent); }
  .row{ display:flex; gap:8px; align-items:center; margin-top:8px; }
  .row label{ flex:1; font-size:13px; color:#cfeff6; }
  input[type="range"]{ width:120px; }
  button{
    background: linear-gradient(90deg,var(--accent),var(--accent2));
    border:none;color:#04111a;padding:8px 12px;border-radius:8px;cursor:pointer;font-weight:600;
    box-shadow:0 6px 18px rgba(123,107,255,0.12), inset 0 -2px 6px rgba(0,0,0,0.2);
  }
  .small{ font-size:12px; color:#9fdff0; margin-top:6px; }
  .muted{ color:#7aaeb9; font-size:12px; }

  /* موبایل */
  @media (max-width:520px){
    .ui{ width:92%; left:50%; transform:translateX(-50%); top:12px; }
  }
</style>
</head>
<body>

<canvas id="c"></canvas>

<div class="ui" role="region" aria-label="Controls">
  <h2>⚡ رعد و برق — Lightning Storm</h2>

  <div class="row">
    <label>شدت ضربه</label>
    <input id="intensity" type="range" min="0.2" max="2.0" step="0.05" value="1.0">
  </div>

  <div class="row">
    <label>نرخ تصادفی (ثانیه)</label>
    <input id="rate" type="range" min="0.5" max="8" step="0.1" value="3">
  </div>

  <div class="row" style="margin-top:10px;">
    <button id="strike">🔆 فورس رعد</button>
    <button id="toggleAuto">⏱ خودکار: روشن</button>
  </div>

  <div class="row" style="margin-top:8px;">
    <label>صدا</label>
    <input id="soundToggle" type="checkbox" checked>
  </div>

  <div class="small">کلیک در هر نقطهٔ صفحه هم رعد تولید می‌کند. برای فعال شدن صدا، یک بار روی صفحه کلیک کن.</div>
  <div class="muted">طراحی: Neon · JS Canvas · Web Audio API</div>
</div>

<script>
/* -----------------------------------------
   Lightning Storm — Canvas + WebAudio
   - کلیک یا دکمه => تولید یک رعد (bolt)
   - حالت خودکار: رعدهای تصادفی با نرخ تنظیم‌شده
   - soundToggle: صدای رعد (synthesized thunder + crack)
   - پارامتر intensity: شدت/عرض/نور رعد
   ----------------------------------------- */

const canvas = document.getElementById('c');
const ctx = canvas.getContext('2d', { alpha: true });
let w = canvas.width = innerWidth;
let h = canvas.height = innerHeight;

addEventListener('resize', () => {
  w = canvas.width = innerWidth;
  h = canvas.height = innerHeight;
});

// UI
const intensityInput = document.getElementById('intensity');
const rateInput = document.getElementById('rate');
const strikeBtn = document.getElementById('strike');
const toggleAutoBtn = document.getElementById('toggleAuto');
const soundToggle = document.getElementById('soundToggle');

let intensity = parseFloat(intensityInput.value);
let rate = parseFloat(rateInput.value);
let auto = true;
let autoTimer = null;
let bolts = [];

// WebAudio setup for thunder
let audioCtx = null;
function ensureAudio() {
  if (!audioCtx) {
    audioCtx = new (window.AudioContext || window.webkitAudioContext)();
  }
}

// helper: random
const rand = (a,b)=> a + Math.random()*(b-a);

// Lightning bolt generator
function createBolt(x, y, options = {}) {
  const segs = [];
  const maxDepth = options.depth || Math.floor(rand(8, 14) * intensity);
  let dir = -Math.PI/2; // downward
  // root position
  let px = x, py = y;
  for (let i = 0; i < maxDepth; i++) {
    // step length depends on depth
    let len = rand(12, 28) * (1 + i * 0.02);
    // slight horizontal jitter
    let angle = dir + rand(-0.7, 0.7);
    const nx = px + Math.cos(angle) * len;
    const ny = py + Math.sin(angle) * len;
    segs.push({ x1: px, y1: py, x2: nx, y2: ny, width: Math.max(1, (maxDepth - i) * 0.12 * intensity) });
    // occasionally branch
    if (Math.random() < 0.12) {
      // create branch recursively (shorter)
      const bx = px + Math.cos(angle) * len * 0.5;
      const by = py + Math.sin(angle) * len * 0.5;
      const branch = createBranch(bx, by, angle + rand(-1.2,1.2), Math.floor(rand(3,6) * intensity));
      // include branch segments directly
      segs.push(...branch);
    }
    px = nx; py = ny;
    // slightly bend downward
    dir += rand(-0.2, 0.2);
    // stop if goes out of canvas
    if (py > h + 50) break;
  }
  return segs;
}

function createBranch(sx, sy, dir, depth) {
  const segs = [];
  let px = sx, py = sy;
  for (let i = 0; i < depth; i++) {
    let len = rand(8, 18) * (1 + i*0.02);
    let angle = dir + rand(-0.5, 0.5);
    const nx = px + Math.cos(angle) * len;
    const ny = py + Math.sin(angle) * len;
    segs.push({ x1:px, y1:py, x2:nx, y2:ny, width: Math.max(0.6, (depth - i) * 0.09 * intensity) });
    px = nx; py = ny;
    if (py > h + 50) break;
  }
  return segs;
}

// Bolt object with fade lifecycle
function spawnBolt(x,y) {
  const segs = createBolt(x,y);
  const flash = { alpha:1.0, life: 0.0, duration: rand(0.6, 1.5) };
  const glow = { alpha:1.0, life:0, duration: rand(0.8, 1.8) };
  const bolt = { segs, flash, glow, created: performance.now() };
  bolts.push(bolt);
  if (soundToggle.checked) playThunder(bolt);
}

// draw bolts each frame
function drawBolts(dt) {
  // background subtle clouds / glow (faint)
  ctx.save();
  // semi-transparent black overlay to fade previous frames a bit (creates persistence trail)
  ctx.fillStyle = 'rgba(0,0,0,0.18)';
  ctx.fillRect(0,0,w,h);
  ctx.restore();

  // render each bolt
  for (let i = bolts.length - 1; i >= 0; i--) {
    const b = bolts[i];
    b.flash.life += dt;
    b.glow.life += dt;
    const fa = Math.max(0, 1 - b.flash.life / b.flash.duration);
    const ga = Math.max(0, 1 - b.glow.life / b.glow.duration);

    // big flash (screen)
    if (fa > 0.05) {
      ctx.save();
      ctx.globalCompositeOperation = 'screen';
      ctx.fillStyle = `rgba(210,240,255,${0.08 * fa * intensity})`;
      ctx.fillRect(0,0,w,h);
      ctx.restore();
    }

    // draw glow layers (thick blurred strokes)
    ctx.save();
    ctx.globalCompositeOperation = 'lighter';
    for (let pass = 6; pass >= 1; pass--) {
      ctx.lineWidth = pass * 6 * intensity;
      ctx.strokeStyle = `rgba(120,200,255,${0.015 * ga})`;
      ctx.beginPath();
      const segs = b.segs;
      for (let s = 0; s < segs.length; s++) {
        const seg = segs[s];
        ctx.moveTo(seg.x1, seg.y1);
        ctx.lineTo(seg.x2, seg.y2);
      }
      ctx.stroke();
    }
    ctx.restore();

    // inner bright strokes (core)
    ctx.save();
    ctx.globalCompositeOperation = 'lighter';
    ctx.lineWidth = 2 * intensity;
    ctx.strokeStyle = `rgba(255,255,255,${0.9 * fa * ga})`;
    ctx.shadowBlur = 14 * intensity;
    ctx.shadowColor = 'rgba(180,220,255,0.9)';
    ctx.beginPath();
    for (let s = 0; s < b.segs.length; s++) {
      const seg = b.segs[s];
      ctx.moveTo(seg.x1, seg.y1);
      ctx.lineTo(seg.x2, seg.y2);
    }
    ctx.stroke();
    ctx.restore();

    // colored core stroke
    ctx.save();
    ctx.globalCompositeOperation = 'lighter';
    ctx.lineWidth = 1.2 * intensity;
    ctx.strokeStyle = `rgba(120,180,255,${0.6 * ga})`;
    ctx.shadowBlur = 24 * intensity;
    ctx.shadowColor = 'rgba(80,140,255,0.7)';
    ctx.beginPath();
    for (let s = 0; s < b.segs.length; s++) {
      const seg = b.segs[s];
      ctx.moveTo(seg.x1, seg.y1);
      ctx.lineTo(seg.x2, seg.y2);
    }
    ctx.stroke();
    ctx.restore();

    // remove when both faded
    if (fa <= 0.01 && ga <= 0.01) bolts.splice(i,1);
  }
}

// animation loop
let last = performance.now();
function loop(now) {
  const dt = (now - last) / 1000;
  last = now;
  // if no bolts, slowly fade whole canvas for darkness
  if (bolts.length === 0) {
    ctx.fillStyle = 'rgba(0,0,0,0.12)';
    ctx.fillRect(0,0,w,h);
  }
  drawBolts(dt);
  requestAnimationFrame(loop);
}
requestAnimationFrame(loop);

// user interactions
canvas.addEventListener('click', (e) => {
  const rect = canvas.getBoundingClientRect();
  const x = e.clientX - rect.left;
  const y = e.clientY - rect.top;
  spawnBolt(x, y);
  // ensure audio context started on user gesture
  if (soundToggle.checked) ensureAudio();
});

strikeBtn.addEventListener('click', ()=> {
  spawnBolt(rand(w*0.1,w*0.9), 20); // spawn from top region
});

intensityInput.addEventListener('input', ()=> intensity = parseFloat(intensityInput.value));
rateInput.addEventListener('input', ()=> rate = parseFloat(rateInput.value));

toggleAutoBtn.addEventListener('click', ()=>{
  auto = !auto;
  toggleAutoBtn.textContent = `⏱ خودکار: ${auto ? 'روشن' : 'خاموش'}`;
  if (auto) scheduleAuto();
  else if (autoTimer) { clearTimeout(autoTimer); autoTimer = null; }
});

// automatic random strikes
function scheduleAuto() {
  if (!auto) return;
  const jitter = rand(0.3, 1.0);
  const t = Math.max(0.2, rate * jitter) * 1000;
  autoTimer = setTimeout(()=> {
    // spawn somewhere near top, random x
    spawnBolt(rand(w*0.05, w*0.95), rand(-30, 80));
    scheduleAuto();
  }, t);
}
scheduleAuto();

/* -----------------------------
   Sound: synthetic thunder & crack
   - crack: short high-frequency clicks
   - rumble: filtered noise with low frequencies
   ----------------------------- */
function playThunder(bolt) {
  ensureAudio();
  const now = audioCtx.currentTime;
  // short crack (lightning crack)
  const crackGain = audioCtx.createGain();
  crackGain.gain.value = 0;
  crackGain.connect(audioCtx.destination);

  // white noise buffer
  const bufferSize = audioCtx.sampleRate * 0.2;
  const buffer = audioCtx.createBuffer(1, bufferSize, audioCtx.sampleRate);
  const data = buffer.getChannelData(0);
  for (let i = 0; i < bufferSize; i++) data[i] = (Math.random() * 2 - 1) * (Math.random()**2);

  const noise = audioCtx.createBufferSource();
  noise.buffer = buffer;

  // highpass + bandpass for crack
  const hp = audioCtx.createBiquadFilter();
  hp.type = 'highpass';
  hp.frequency.value = 800;
  hp.Q.value = 1;

  noise.connect(hp);
  hp.connect(crackGain);

  // schedule crack envelope
  const t0 = now + rand(0, 0.05);
  crackGain.gain.setValueAtTime(0.0, t0);
  crackGain.gain.linearRampToValueAtTime(0.9 * intensity, t0 + 0.005);
  crackGain.gain.exponentialRampToValueAtTime(0.0001, t0 + 0.12);
  noise.start(t0);
  noise.stop(t0 + 0.14);

  // rumble: low-frequency filtered noise longer
  const rumble = audioCtx.createBufferSource();
  const rlen = audioCtx.sampleRate * 2.8;
  const rbuf = audioCtx.createBuffer(1, rlen, audioCtx.sampleRate);
  const rdata = rbuf.getChannelData(0);
  for (let i=0;i<rlen;i++){
    // colored noise (pink-ish)
    rdata[i] = (Math.random()*2-1) * (Math.sin(i*0.0001* (1+Math.random())) * 0.6 + 0.4);
  }
  rumble.buffer = rbuf;
  const lp = audioCtx.createBiquadFilter();
  lp.type = 'lowpass';
  lp.frequency.value = 180;
  lp.Q.value = 0.8;

  const rumbleGain = audioCtx.createGain();
  rumbleGain.gain.value = 0;
  rumble.connect(lp);
  lp.connect(rumbleGain);
  rumbleGain.connect(audioCtx.destination);

  const t1 = now + rand(0.05, 0.2);
  rumbleGain.gain.setValueAtTime(0.0, t1);
  // rise
  rumbleGain.gain.linearRampToValueAtTime(0.6 * Math.min(1, intensity*0.9), t1 + 0.6);
  // decay
  rumbleGain.gain.exponentialRampToValueAtTime(0.0001, t1 + 2.4 + Math.random());
  rumble.start(t1);
  rumble.stop(t1 + 3.2);

  // small stereo wobble using detuned oscillator to simulate distant thunder movement
  const osc = audioCtx.createOscillator();
  const oscGain = audioCtx.createGain();
  osc.type = 'sine';
  osc.frequency.value = 40 + Math.random()*20;
  oscGain.gain.value = 0.0001;
  osc.connect(oscGain);
  oscGain.connect(audioCtx.destination);
  osc.start(now);
  osc.stop(now + 1.6);
}

// ensure audio context resumes on interaction
document.addEventListener('click', ()=> {
  if (audioCtx && audioCtx.state === 'suspended') audioCtx.resume();
});
</script>

</body>
</html>
