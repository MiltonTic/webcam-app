# webcam-app
Teste de utilização de câmeras para leitura de QrCode
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Webcam App</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Syne:wght@700;800&display=swap');
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    :root {
      --bg: #0a0a0f; --surface: #13131a; --border: #2a2a3a;
      --accent: #00e5ff; --accent2: #7c3aed; --text: #e8e8f0;
      --muted: #6b6b80; --danger: #ff4466; --success: #00e5a0;
    }
    body {
      font-family: 'DM Mono', monospace;
      background: var(--bg); color: var(--text);
      min-height: 100vh; display: flex; flex-direction: column;
      align-items: center; justify-content: center; padding: 24px;
    }
    body::before {
      content: ''; position: fixed; inset: 0;
      background:
        radial-gradient(ellipse 60% 40% at 20% 20%, rgba(0,229,255,.07) 0%, transparent 60%),
        radial-gradient(ellipse 50% 50% at 80% 80%, rgba(124,58,237,.08) 0%, transparent 60%);
      pointer-events: none; z-index: 0;
    }
    .container {
      position: relative; z-index: 1;
      width: 100%; max-width: 780px;
      display: flex; flex-direction: column; gap: 16px;
    }

    /* ── Header ── */
    .header { display: flex; align-items: baseline; gap: 12px; }
    .header h1 {
      font-family: 'Syne', sans-serif;
      font-size: clamp(1.6rem, 4vw, 2.2rem); font-weight: 800; letter-spacing: -.03em;
    }
    .header h1 span { color: var(--accent); }
    .badge {
      font-size: .65rem; padding: 3px 8px; border-radius: 4px;
      background: rgba(0,229,255,.1); border: 1px solid rgba(0,229,255,.25);
      color: var(--accent); text-transform: uppercase; letter-spacing: .08em;
    }

    /* ── Status ── */
    .status-bar {
      display: flex; align-items: center; gap: 10px;
      font-size: .75rem; color: var(--muted);
      padding: 10px 16px; background: var(--surface);
      border: 1px solid var(--border); border-radius: 8px;
    }
    .status-dot {
      width: 8px; height: 8px; border-radius: 50%;
      background: var(--muted); transition: background .3s; flex-shrink: 0;
    }
    .status-dot.active { background: var(--success); box-shadow: 0 0 8px var(--success); animation: pulse 2s infinite; }
    .status-dot.error  { background: var(--danger);  box-shadow: 0 0 8px var(--danger); }
    @keyframes pulse { 0%,100%{opacity:1} 50%{opacity:.5} }
    #status-text { flex: 1; }

    /* ── Viewport câmera ── */
    .cam-wrapper {
      position: relative; width: 100%; aspect-ratio: 16/9;
      background: var(--surface); border: 1px solid var(--border);
      border-radius: 12px; overflow: hidden;
    }
    .cam-wrapper::after {
      content: ''; position: absolute; inset: 0;
      background: repeating-linear-gradient(0deg, transparent, transparent 2px, rgba(0,0,0,.06) 2px, rgba(0,0,0,.06) 4px);
      pointer-events: none; z-index: 2;
    }
    .corner { position: absolute; width: 22px; height: 22px; z-index: 3; }
    .corner-tl { top:12px; left:12px;   border-top:2px solid var(--accent); border-left:2px solid var(--accent); }
    .corner-tr { top:12px; right:12px;  border-top:2px solid var(--accent); border-right:2px solid var(--accent); }
    .corner-bl { bottom:12px; left:12px;  border-bottom:2px solid var(--accent); border-left:2px solid var(--accent); }
    .corner-br { bottom:12px; right:12px; border-bottom:2px solid var(--accent); border-right:2px solid var(--accent); }

    video { width:100%; height:100%; object-fit:cover; display:block; transform:scaleX(-1); }
    video.hidden { display:none; }

    .cam-placeholder {
      position:absolute; inset:0; display:flex; flex-direction:column;
      align-items:center; justify-content:center; gap:12px; color:var(--muted); z-index:1;
    }
    .cam-placeholder svg { opacity:.25; }
    .cam-placeholder p { font-size:.8rem; opacity:.4; }

    .cam-info { position:absolute; bottom:14px; left:14px; z-index:4; display:none; flex-direction:column; gap:4px; }
    .cam-info.visible { display:flex; }
    .cam-info span {
      font-size:.65rem; color:var(--accent);
      background:rgba(10,10,15,.8); padding:2px 8px; border-radius:4px;
      border:1px solid rgba(0,229,255,.2); backdrop-filter:blur(4px);
    }

    /* ── Controles ── */
    .resolution-row { display:flex; gap:8px; flex-wrap:wrap; }
    .res-btn {
      font-family:'DM Mono',monospace; font-size:.7rem; padding:6px 14px;
      border-radius:6px; border:1px solid var(--border);
      background:transparent; color:var(--muted); cursor:pointer; transition:all .15s;
    }
    .res-btn.active, .res-btn:hover {
      border-color:var(--accent2); color:var(--text); background:rgba(124,58,237,.1);
    }

    .controls { display:flex; gap:10px; flex-wrap:wrap; }
    .cam-select-wrap { flex:1; min-width:180px; }
    select {
      font-family:'DM Mono',monospace; font-size:.78rem; width:100%;
      padding:11px 14px; border-radius:8px; border:1px solid var(--border);
      background:var(--surface); color:var(--text); cursor:pointer; outline:none; appearance:none;
    }
    select:focus { border-color:var(--accent); }

    .btn {
      font-family:'DM Mono',monospace; font-size:.8rem; padding:11px 20px;
      border-radius:8px; border:1px solid var(--border); background:var(--surface);
      color:var(--text); cursor:pointer; transition:all .15s;
      display:flex; align-items:center; gap:8px;
    }
    .btn:hover { border-color:var(--accent); color:var(--accent); box-shadow:0 0 12px rgba(0,229,255,.1); }
    .btn:active { transform:scale(.97); }
    .btn.primary { background:rgba(0,229,255,.1); border-color:rgba(0,229,255,.4); color:var(--accent); }
    .btn.primary:hover { background:rgba(0,229,255,.18); }
    .btn.danger  { background:rgba(255,68,102,.08); border-color:rgba(255,68,102,.3); color:var(--danger); }
    .btn:disabled { opacity:.3; cursor:not-allowed; pointer-events:none; }

    /* ── Linha de controles extras (flip/torch) ── */
    .extra-row { display:flex; gap:8px; flex-wrap:wrap; }
    .toggle-btn {
      font-family:'DM Mono',monospace; font-size:.72rem; padding:7px 14px;
      border-radius:6px; border:1px solid var(--border);
      background:transparent; color:var(--muted); cursor:pointer; transition:all .15s;
    }
    .toggle-btn.on { border-color:var(--accent2); color:var(--accent2); background:rgba(124,58,237,.12); }
    .toggle-btn:hover { border-color:var(--muted); color:var(--text); }

    /* ── Log ── */
    .log-box {
      background:var(--surface); border:1px solid var(--border); border-radius:8px;
      padding:12px 16px; font-size:.72rem; color:var(--muted); max-height:110px; overflow-y:auto; line-height:1.8;
    }
    .log-line { display:block; }
    .log-line.ok   { color:var(--success); }
    .log-line.err  { color:var(--danger); }
    .log-line.info { color:var(--accent); }
    .log-line.warn { color:#ffb347; }

    /* ── Snapshot ── */
    canvas { display:none; }
    #snapshot-section { display:none; flex-direction:column; gap:8px; }
    #snapshot-section .snap-header {
      display:flex; align-items:center; justify-content:space-between;
      font-size:.72rem; color:var(--muted);
    }
    #snapshot-section .snap-header a {
      color:var(--accent); text-decoration:none; font-size:.72rem;
    }
    #snapshot-section img { width:100%; border-radius:8px; border:1px solid var(--border); }
  </style>
</head>
<body>
<div class="container">

  <div class="header">
    <h1>web<span>cam</span></h1>
    <span class="badge">GitHub Pages</span>
  </div>

  <div class="status-bar">
    <div class="status-dot" id="dot"></div>
    <span id="status-text">Pronto — clique em ▶ Iniciar</span>
  </div>

  <!-- Viewport -->
  <div class="cam-wrapper" id="cam-wrapper">
    <div class="corner corner-tl"></div><div class="corner corner-tr"></div>
    <div class="corner corner-bl"></div><div class="corner corner-br"></div>
    <div class="cam-placeholder" id="placeholder">
      <svg width="52" height="52" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1">
        <path d="M23 7l-7 5 7 5V7z"/><rect x="1" y="5" width="15" height="14" rx="2" ry="2"/>
      </svg>
      <p>câmera inativa</p>
    </div>
    <video id="video" autoplay playsinline muted class="hidden"></video>
    <div class="cam-info" id="cam-info">
      <span id="info-res">—</span>
      <span id="info-device">—</span>
    </div>
  </div>

  <!-- Resolução -->
  <div class="resolution-row">
    <button class="res-btn active" data-w="640"  data-h="480">640 × 480</button>
    <button class="res-btn"        data-w="1280" data-h="720">1280 × 720 HD</button>
    <button class="res-btn"        data-w="1920" data-h="1080">1920 × 1080 FHD</button>
  </div>

  <!-- Controles principais -->
  <div class="controls">
    <div class="cam-select-wrap">
      <select id="cam-select"><option value="">— câmera —</option></select>
    </div>
    <button class="btn primary" id="btn-start">▶ Iniciar</button>
    <button class="btn danger"  id="btn-stop"  disabled>■ Parar</button>
    <button class="btn"         id="btn-snap"  disabled>📷 Foto</button>
  </div>

  <!-- Extras -->
  <div class="extra-row">
    <button class="toggle-btn" id="btn-flip">↔ Espelho</button>
    <button class="toggle-btn" id="btn-facing" title="Alterna câmera frontal/traseira (mobile)">🔄 Frontal / Traseira</button>
    <button class="toggle-btn" id="btn-pip" disabled title="Picture-in-Picture">⧉ PiP</button>
  </div>

  <!-- Log -->
  <div class="log-box" id="log"></div>

  <!-- Snapshot -->
  <canvas id="canvas"></canvas>
  <div id="snapshot-section">
    <div class="snap-header">
      <span>Última captura</span>
      <a id="snap-download" href="#" download="webcam.png">⬇ baixar PNG</a>
    </div>
    <img id="snapshot-img" src="" alt="snapshot">
  </div>

</div><!-- /container -->

<script>
// ════════════════════════════════════════════════════════
// Estado
// ════════════════════════════════════════════════════════
let stream      = null;
let selectedW   = 640;
let selectedH   = 480;
let mirrored    = true;   // espelho ativo por padrão
let facingMode  = 'user'; // 'user' = frontal, 'environment' = traseira

// ── Refs ─────────────────────────────────────────────────
const video       = document.getElementById('video');
const canvas      = document.getElementById('canvas');
const logBox      = document.getElementById('log');
const dot         = document.getElementById('dot');
const statusText  = document.getElementById('status-text');
const camSelect   = document.getElementById('cam-select');
const placeholder = document.getElementById('placeholder');
const camInfo     = document.getElementById('cam-info');
const btnStart    = document.getElementById('btn-start');
const btnStop     = document.getElementById('btn-stop');
const btnSnap     = document.getElementById('btn-snap');
const btnFlip     = document.getElementById('btn-flip');
const btnFacing   = document.getElementById('btn-facing');
const btnPip      = document.getElementById('btn-pip');
const snapSection = document.getElementById('snapshot-section');
const snapImg     = document.getElementById('snapshot-img');
const snapDl      = document.getElementById('snap-download');
const resBtns     = document.querySelectorAll('.res-btn');

// ── Helpers ───────────────────────────────────────────────
function log(msg, type) {
  const ts = new Date().toLocaleTimeString('pt-BR');
  const el = document.createElement('span');
  el.className = 'log-line ' + (type || 'info');
  el.textContent = '[' + ts + '] ' + msg;
  logBox.appendChild(el);
  logBox.appendChild(document.createElement('br'));
  logBox.scrollTop = logBox.scrollHeight;
}

function setStatus(msg, state) {
  statusText.textContent = msg;
  dot.className = 'status-dot' + (state ? ' ' + state : '');
}

function applyMirror() {
  video.style.transform = mirrored ? 'scaleX(-1)' : 'scaleX(1)';
  btnFlip.classList.toggle('on', mirrored);
}

// ── Resolução ─────────────────────────────────────────────
resBtns.forEach(btn => {
  btn.addEventListener('click', () => {
    resBtns.forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
    selectedW = +btn.dataset.w;
    selectedH = +btn.dataset.h;
    log('Resolução: ' + selectedW + '×' + selectedH, 'info');
    if (stream) restartStream();
  });
});

// ── Listar câmeras ────────────────────────────────────────
async function listCameras() {
  const devices = await navigator.mediaDevices.enumerateDevices();
  const cams    = devices.filter(d => d.kind === 'videoinput');
  camSelect.innerHTML = '';
  cams.forEach((cam, i) => {
    const opt = document.createElement('option');
    opt.value       = cam.deviceId;
    opt.textContent = cam.label || 'Câmera ' + (i + 1);
    camSelect.appendChild(opt);
  });
  log(cams.length + ' câmera(s) detectada(s).', 'ok');
}

// ── Iniciar stream ────────────────────────────────────────
async function startStream(deviceId) {
  const constraints = {
    video: {
      width:  { ideal: selectedW },
      height: { ideal: selectedH },
      facingMode: facingMode
    },
    audio: false
  };
  if (deviceId) {
    constraints.video.deviceId = { ideal: deviceId };
    delete constraints.video.facingMode;
  }

  log('Iniciando câmera ' + selectedW + '×' + selectedH + '...', 'info');
  setStatus('Aguardando permissão...', '');

  try {
    stream = await navigator.mediaDevices.getUserMedia(constraints);
    video.srcObject = stream;
    video.classList.remove('hidden');
    placeholder.style.display = 'none';
    camInfo.classList.add('visible');
    applyMirror();

    const track = stream.getVideoTracks()[0];
    const s     = track.getSettings();
    const label = track.label || 'câmera';

    document.getElementById('info-res').textContent    = (s.width||selectedW) + ' × ' + (s.height||selectedH) + ' px';
    document.getElementById('info-device').textContent = label.length > 30 ? label.slice(0,30)+'…' : label;

    log('✅ ' + s.width + '×' + s.height + ' @ ' + Math.round(s.frameRate||30) + 'fps', 'ok');
    log('Dispositivo: ' + label, 'ok');
    setStatus('Transmitindo · ' + s.width + '×' + s.height, 'active');

    btnStart.disabled = true;
    btnStop.disabled  = false;
    btnSnap.disabled  = false;
    btnPip.disabled   = !document.pictureInPictureEnabled;

    await listCameras();

    // Seleciona o device correto no <select>
    if (label) {
      const opts = [...camSelect.options];
      const match = opts.find(o => o.textContent === label || o.value === s.deviceId);
      if (match) camSelect.value = match.value;
    }

  } catch (err) {
    setStatus('Erro: ' + err.name, 'error');
    btnStart.disabled = false;
    log('Erro: ' + err.name + ' — ' + err.message, 'err');

    if (err.name === 'NotAllowedError') {
      log('Permissão negada. Clique no 🔒 na barra de endereços e permita câmera.', 'warn');
    } else if (err.name === 'NotFoundError') {
      log('Nenhuma câmera encontrada.', 'err');
    } else if (err.name === 'NotReadableError') {
      log('Câmera ocupada por outro app. Feche outros programas.', 'err');
    } else if (err.name === 'OverconstrainedError') {
      log('Resolução não suportada. Tente 640×480.', 'warn');
    }
  }
}

// ── Parar stream ──────────────────────────────────────────
function stopStream() {
  if (stream) { stream.getTracks().forEach(t => t.stop()); stream = null; }
  video.srcObject = null;
  video.classList.add('hidden');
  placeholder.style.display = 'flex';
  camInfo.classList.remove('visible');
  btnStart.disabled = false;
  btnStop.disabled  = true;
  btnSnap.disabled  = true;
  btnPip.disabled   = true;
  setStatus('Câmera parada.', '');
  log('Stream encerrado.', 'info');
}

async function restartStream() {
  stopStream();
  await startStream(camSelect.value || undefined);
}

// ── Snapshot ──────────────────────────────────────────────
function takeSnapshot() {
  if (!stream) return;
  canvas.width  = video.videoWidth;
  canvas.height = video.videoHeight;
  const ctx = canvas.getContext('2d');
  if (mirrored) { ctx.translate(canvas.width, 0); ctx.scale(-1, 1); }
  ctx.drawImage(video, 0, 0);
  const dataUrl = canvas.toDataURL('image/png');
  snapImg.src        = dataUrl;
  snapDl.href        = dataUrl;
  snapDl.download    = 'webcam_' + Date.now() + '.png';
  snapSection.style.display = 'flex';
  log('📷 Captura: ' + canvas.width + '×' + canvas.height + 'px', 'ok');
}

// ── Flip / espelho ────────────────────────────────────────
btnFlip.addEventListener('click', () => {
  mirrored = !mirrored;
  applyMirror();
  log('Espelho: ' + (mirrored ? 'ativado' : 'desativado'), 'info');
});

// ── Alternar câmera frontal/traseira ──────────────────────
btnFacing.addEventListener('click', () => {
  facingMode = (facingMode === 'user') ? 'environment' : 'user';
  btnFacing.textContent = facingMode === 'user' ? '🔄 Frontal / Traseira' : '🔄 Traseira / Frontal';
  log('Câmera: ' + (facingMode === 'user' ? 'frontal' : 'traseira'), 'info');
  if (stream) restartStream();
});

// ── Picture-in-Picture ─────────────────────────────────────
btnPip.addEventListener('click', async () => {
  try {
    if (document.pictureInPictureElement) {
      await document.exitPictureInPicture();
      btnPip.classList.remove('on');
    } else {
      await video.requestPictureInPicture();
      btnPip.classList.add('on');
    }
  } catch(e) {
    log('PiP não suportado: ' + e.message, 'warn');
  }
});

// ── Eventos de controle ───────────────────────────────────
btnStart.addEventListener('click', () => startStream(camSelect.value || undefined));
btnStop.addEventListener('click', stopStream);
btnSnap.addEventListener('click', takeSnapshot);
camSelect.addEventListener('change', () => { if (stream) restartStream(); });

// ── Init: pré-listar câmeras ──────────────────────────────
log('GitHub Pages — sem iframe, câmera liberada ✅', 'ok');
log('Clique em ▶ Iniciar para começar.', 'info');
applyMirror();

navigator.mediaDevices.enumerateDevices().then(devices => {
  const cams = devices.filter(d => d.kind === 'videoinput');
  cams.forEach((cam, i) => {
    const opt = document.createElement('option');
    opt.value       = cam.deviceId;
    opt.textContent = cam.label || 'Câmera ' + (i + 1);
    camSelect.appendChild(opt);
  });
  if (cams.length) log(cams.length + ' câmera(s) pré-detectada(s).', 'ok');
}).catch(() => {});
</script>
</body>
</html>
