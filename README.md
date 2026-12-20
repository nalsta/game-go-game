<!DOCTYPE html>
<html lang="nl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Birmingham GP — MakeCode Race Web Edition</title>
  <style>
    :root {
      --bg: #0b0f17;
      --panel: #131a26;
      --panel-2: #1a2436;
      --border: #2a3952;
      --text: #eef3fb;
      --muted: #98a8c2;
      --accent: #38bdf8;
      --accent-2: #22c55e;
      --warn: #f59e0b;
    }

    * { box-sizing: border-box; }
    html, body {
      margin: 0;
      padding: 0;
      background: var(--bg);
      color: var(--text);
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
    }

    .wrap {
      max-width: 1120px;
      margin: 0 auto;
      padding: 14px;
      display: grid;
      gap: 14px;
    }

    header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px 16px;
    }

    header h1 {
      margin: 0;
      font-size: 1.15rem;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .badge {
      font-size: 0.72rem;
      padding: 2px 8px;
      border-radius: 999px;
      background: rgba(56, 189, 248, 0.15);
      color: var(--accent);
      border: 1px solid rgba(56, 189, 248, 0.35);
    }

    .hud {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      font-size: 0.9rem;
      color: var(--muted);
    }
    .hud strong { color: var(--text); font-variant-numeric: tabular-nums; }

    .controls-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
    }

    button, select {
      background: var(--panel-2);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 8px 12px;
      font-size: 0.88rem;
      cursor: pointer;
    }
    button:hover { border-color: var(--accent); }
    button.primary {
      background: var(--accent);
      color: #06121d;
      border-color: var(--accent);
      font-weight: 600;
    }
    button.success {
      background: var(--accent-2);
      color: #05180c;
      border-color: var(--accent-2);
      font-weight: 600;
    }

    .game-layout {
      display: grid;
      grid-template-columns: 1fr 340px;
      gap: 14px;
      align-items: start;
    }
    @media (max-width: 920px) {
      .game-layout { grid-template-columns: 1fr; }
    }

    .stage {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 10px;
      display: grid;
      gap: 10px;
    }

    canvas#gameCanvas {
      width: 100%;
      aspect-ratio: 16 / 10;
      display: block;
      border-radius: 8px;
      background: #14532d;
      image-rendering: pixelated;
    }

    .touch-pads {
      display: none;
      justify-content: space-between;
      gap: 12px;
      user-select: none;
      touch-action: none;
    }
    @media (pointer: coarse), (max-width: 720px) {
      .touch-pads { display: flex; }
    }
    .pad-group { display: flex; gap: 8px; }
    .pad-btn {
      width: 62px;
      height: 54px;
      font-size: 1.1rem;
      font-weight: 700;
      border-radius: 12px;
      background: var(--panel-2);
      border: 1px solid var(--border);
      color: var(--text);
    }
    .pad-btn.active { background: var(--accent); color: #05101a; }

    .side-panel {
      display: grid;
      gap: 12px;
    }

    .card {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px;
      display: grid;
      gap: 8px;
    }

    .card h2 {
      margin: 0;
      font-size: 0.95rem;
    }

    textarea {
      width: 100%;
      min-height: 150px;
      resize: vertical;
      background: #090d14;
      color: #d8e6ff;
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 8px;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 0.75rem;
      line-height: 1.35;
    }

    .row {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .status {
      font-size: 0.82rem;
      color: var(--muted);
      min-height: 1.2em;
    }
    .status.ok { color: #4ade80; }
    .status.warn { color: #fbbf24; }

    .share-box {
      width: 100%;
      background: #090d14;
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 7px 9px;
      font-size: 0.78rem;
      color: var(--accent);
      word-break: break-all;
    }

    ol.small-steps {
      margin: 0;
      padding-left: 18px;
      font-size: 0.82rem;
      color: var(--muted);
      display: grid;
      gap: 4px;
    }
    ol.small-steps strong { color: var(--text); }
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div>
        <h1>Birmingham GP <span class="badge">Web Edition</span></h1>
        <div class="hud">
          <span>Ronde: <strong id="hudLap">1/3</strong></span>
          <span>Snelheid: <strong id="hudSpeed">0</strong> km/u</span>
          <span>Tijd: <strong id="hudTime">0.0s</strong></span>
          <span>Auto: <strong id="hudCar">Mercedes</strong></span>
        </div>
      </div>

      <div class="controls-bar">
        <select id="trackSelect" title="Kies circuit">
          <option value="Birmingham">Birmingham</option>
          <option value="Oval">Snelle Ovaal</option>
          <option value="Chicane">Chicane GP</option>
        </select>
        <button id="btnAudio">Muziek: Aan</button>
        <button id="btnReset">Herstart</button>
      </div>
    </header>

    <div class="game-layout">
      <div class="stage">
        <canvas id="gameCanvas" width="800" height="500"></canvas>
        <div class="touch-pads">
          <div class="pad-group">
            <button class="pad-btn" data-key="ArrowLeft">◀</button>
            <button class="pad-btn" data-key="ArrowRight">▶</button>
          </div>
          <div class="pad-group">
            <button class="pad-btn" data-key="KeyS">REM</button>
            <button class="pad-btn" data-key="KeyW">GAS</button>
          </div>
        </div>
        <div class="status" id="gameHint">
          Besturing: <strong>WASD / Pijlen</strong> om te sturen &amp; gas te geven, <strong>Spatie / S</strong> om te remmen, <strong>R</strong> voor reset.
        </div>
      </div>

      <aside class="side-panel">
        <div class="card">
          <h2>1. Code importeren (MakeCode / Preset)</h2>
          <textarea id="codeInput" placeholder="Plak hier je MakeCode racing-code (racing.chooseCar, racing.setTeamLogo, music.createSong(hex`...`), racing.raceOnTrack)..."></textarea>
          <div class="row">
            <button class="primary" id="btnImport">Code importeren</button>
            <button id="btnExportPreset">Kopieer JSON</button>
          </div>
          <div class="status" id="importStatus">Klaar om code te importeren.</div>
        </div>

        <div class="card">
          <h2>2. Online zetten (Delen &amp; Publiceren)</h2>
          <div class="row">
            <button class="success" id="btnShareLink">Maak deellink</button>
            <button id="btnDownloadHtml">Download index.html</button>
          </div>
          <div class="share-box" id="shareUrl">Nog geen deellink aangemaakt.</div>
          <ol class="small-steps">
            <li><strong>Netlify Drop:</strong> sleep de gedownloade <code>index.html</code> naar <em>app.netlify.com/drop</em>.</li>
            <li><strong>GitHub Pages:</strong> upload <code>index.html</code> naar een repo en zet Pages aan.</li>
            <li><strong>Met preset:</strong> plak de deellink hierboven zodat je geïmporteerde auto/logo meegaat.</li>
          </ol>
        </div>
      </aside>
    </div>
  </div>

  <script>
    // --- MakeCode Palet ---
    const MK_PALETTE = {
      '1': '#ffffff', '2': '#ff2121', '3': '#ff93c4', '4': '#ff8135',
      '5': '#fff609', '6': '#249ca3', '7': '#78dc52', '8': '#003fad',
      '9': '#87f2ff', 'a': '#8e2ec4', 'b': '#a4839f', 'c': '#5c406c',
      'd': '#e5cdc4', 'e': '#91463d', 'f': '#000000'
    };

    const CAR_STYLES = {
      MercedesCar: { name: 'Mercedes', color: '#e2e8f0', stripe: '#38bdf8' },
      FerrariCar:  { name: 'Ferrari',  color: '#ef4444', stripe: '#facc15' },
      FormulaCar:  { name: 'Formula',  color: '#22c55e', stripe: '#ffffff' },
      RetroCar:    { name: 'Retro',    color: '#f59e0b', stripe: '#111827' }
    };

    const state = {
      track: 'Birmingham',
      carStyle: 'MercedesCar',
      logoGrid: null,
      songHex: '',
      lap: 1,
      maxLaps: 3,
      checkpoint: 0,
      startTime: performance.now(),
      finished: false,
      audioEnabled: true,
      car: { x: 400, y: 408, vx: 0, vy: 0, angle: Math.PI, speed: 0 },
      ai:  { x: 425, y: 408, angle: Math.PI, speed: 1.55, t: 0.02 }
    };

    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    const keys = new Set();

    // --- Circuit definitie (gesloten spline-punten) ---
    function getTrackPoints(trackName) {
      if (trackName === 'Oval') {
        const pts = [];
        for (let i = 0; i < 48; i++) {
          const a = (i / 48) * Math.PI * 2;
          pts.push({ x: 400 + Math.cos(a) * 285, y: 250 + Math.sin(a) * 155 });
        }
        return pts;
      }
      if (trackName === 'Chicane') {
        return [
          {x:140,y:410},{x:320,y:415},{x:470,y:370},{x:560,y:415},{x:690,y:385},
          {x:715,y:245},{x:620,y:135},{x:470,y:185},{x:365,y:115},{x:195,y:125},
          {x:105,y:235},{x:115,y:345}
        ];
      }
      // Birmingham
      return [
        {x:150,y:408},{x:330,y:412},{x:520,y:408},{x:675,y:385},{x:710,y:285},
        {x:645,y:185},{x:520,y:150},{x:430,y:215},{x:305,y:135},{x:165,y:155},
        {x:105,y:265}
      ];
    }

    function sampleSpline(controlPts, samples = 240) {
      const n = controlPts.length;
      const out = [];
      for (let i = 0; i < samples; i++) {
        const t = (i / samples) * n;
        const i0 = Math.floor(t) % n;
        const p0 = controlPts[(i0 - 1 + n) % n];
        const p1 = controlPts[i0];
        const p2 = controlPts[(i0 + 1) % n];
        const p3 = controlPts[(i0 + 2) % n];
        const u = t - Math.floor(t);
        const u2 = u * u, u3 = u2 * u;
        const x = 0.5 * ((2*p1.x) + (-p0.x+p2.x)*u + (2*p0.x-5*p1.x+4*p2.x-p3.x)*u2 + (-p0.x+3*p1.x-3*p2.x+p3.x)*u3);
        const y = 0.5 * ((2*p1.y) + (-p0.y+p2.y)*u + (2*p0.y-5*p1.y+4*p2.y-p3.y)*u2 + (-p0.y+3*p1.y-3*p2.y+p3.y)*u3);
        out.push({ x, y });
      }
      return out;
    }

    let spline = sampleSpline(getTrackPoints(state.track));
    const TRACK_WIDTH = 86;

    function nearestSplineInfo(x, y) {
      let bestDist = Infinity, bestIdx = 0;
      for (let i = 0; i < spline.length; i++) {
        const dx = x - spline[i].x;
        const dy = y - spline[i].y;
        const d2 = dx * dx + dy * dy;
        if (d2 < bestDist) { bestDist = d2; bestIdx = i; }
      }
      return { dist: Math.sqrt(bestDist), idx: bestIdx };
    }

    function resetRace(keepConfig = true) {
      if (!keepConfig) {
        state.track = 'Birmingham';
        state.carStyle = 'MercedesCar';
        state.logoGrid = null;
        state.songHex = '';
      }
      spline = sampleSpline(getTrackPoints(state.track));
      const p0 = spline[0];
      const p1 = spline[1];
      const baseAngle = Math.atan2(p1.y - p0.y, p1.x - p0.x);

      state.car = { x: p0.x, y: p0.y - 12, vx: 0, vy: 0, angle: baseAngle, speed: 0 };
      state.ai  = { x: p0.x, y: p0.y + 12, angle: baseAngle, speed: 1.45, t: 0.02 };
      state.lap = 1;
      state.checkpoint = 0;
      state.startTime = performance.now();
      state.finished = false;
      document.getElementById('hudCar').textContent = (CAR_STYLES[state.carStyle] || CAR_STYLES.MercedesCar).name;
      document.getElementById('trackSelect').value = state.track;
    }

    // --- WebAudio Chiptune (reageert ook op geïmporteerde hex-lengte/toon) ---
    let audioCtx = null, musicTimer = null, stepIdx = 0;
    function startAudio() {
      if (!state.audioEnabled) return;
      if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      if (audioCtx.state === 'suspended') audioCtx.resume();
      if (musicTimer) return;

      const baseNotes = [261.63, 329.63, 392.0, 523.25, 392.0, 349.23, 293.66, 392.0];
      const hexShift = state.songHex ? (state.songHex.length % 7) * 12 : 0;

      musicTimer = setInterval(() => {
        if (!state.audioEnabled || !audioCtx || audioCtx.state !== 'running') return;
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = 'square';
        const freq = baseNotes[stepIdx % baseNotes.length] + hexShift;
        osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
        gain.gain.setValueAtTime(0.022, audioCtx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.0008, audioCtx.currentTime + 0.16);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start();
        osc.stop(audioCtx.currentTime + 0.17);
        stepIdx++;
      }, 220);
    }

    // --- Code Importer (MakeCode snippet of JSON) ---
    function importCode(raw) {
      const statusEl = document.getElementById('importStatus');
      const text = raw.trim();
      if (!text) {
        statusEl.textContent = 'Plak eerst code of JSON.';
        statusEl.className = 'status warn';
        return;
      }

      // 1. Probeer JSON preset
      if (text.startsWith('{')) {
        try {
          const obj = JSON.parse(text);
          if (obj.track && CAR_STYLES && ['Birmingham','Oval','Chicane'].includes(obj.track)) state.track = obj.track;
          if (obj.carStyle && CAR_STYLES[obj.carStyle]) state.carStyle = obj.carStyle;
          if (Array.isArray(obj.logoGrid)) state.logoGrid = obj.logoGrid;
          if (typeof obj.songHex === 'string') state.songHex = obj.songHex;
          resetRace(true);
          statusEl.textContent = 'JSON-preset geïmporteerd.';
          statusEl.className = 'status ok';
          return;
        } catch (e) {
          statusEl.textContent = 'Ongeldige JSON.';
          statusEl.className = 'status warn';
          return;
        }
      }

      // 2. Parse MakeCode racing-code
      let matched = 0;
      const carMatch = text.match(/racing\.chooseCar\(\s*racing\.CarStyle\.(\w+)/);
      if (carMatch && CAR_STYLES[carMatch[1]]) {
        state.carStyle = carMatch[1];
        matched++;
      }

      const trackMatch = text.match(/racing\.raceOnTrack\(\s*racing\.Track\.(\w+)/);
      if (trackMatch) {
        const t = trackMatch[1];
        state.track = ['Birmingham','Oval','Chicane'].includes(t) ? t : 'Birmingham';
        matched++;
      }

      const hexMatch = text.match(/hex`([0-9a-fA-F\s]+)`/);
      if (hexMatch) {
        state.songHex = hexMatch[1].replace(/\s+/g, '');
        matched++;
      }

      const imgMatch = text.match(/img`([\s\S]*?)`/);
      if (imgMatch) {
        const rows = imgMatch[1]
          .split(/\r?\n/)
          .map(r => r.trim())
          .filter(Boolean);
        const hasColors = rows.some(r => /[1-9a-f]/i.test(r));
        state.logoGrid = hasColors ? rows : null;
        matched++;
      }

      resetRace(true);
      if (matched > 0) {
        statusEl.textContent = `Geïmporteerd (${matched} onderdeel/onderdelen herkend).`;
        statusEl.className = 'status ok';
      } else {
        statusEl.textContent = 'Geen racing/img/hex-onderdelen herkend; standaardwaarden behouden.';
        statusEl.className = 'status warn';
      }
    }

    function exportPresetJson() {
      return JSON.stringify({
        track: state.track,
        carStyle: state.carStyle,
        logoGrid: state.logoGrid,
        songHex: state.songHex
      });
    }

    // --- Fysica (rustig, vergevingsgezind en goed stuurbaar) ---
    function update(dt) {
      if (state.finished) return;

      const c = state.car;
      const info = nearestSplineInfo(c.x, c.y);
      const onRoad = info.dist <= TRACK_WIDTH * 0.56;

      const throttle = keys.has('KeyW') || keys.has('ArrowUp');
      const brake    = keys.has('KeyS') || keys.has('ArrowDown') || keys.has('Space');
      const steerL   = keys.has('KeyA') || keys.has('ArrowLeft');
      const steerR   = keys.has('KeyD') || keys.has('ArrowRight');

      const maxSpeed = onRoad ? 3.35 : 1.75; // bewust rustig en controleerbaar
      const accel    = onRoad ? 0.085 : 0.045;
      const drag     = onRoad ? 0.968 : 0.925;

      if (throttle) c.speed = Math.min(maxSpeed, c.speed + accel);
      if (brake)    c.speed = Math.max(-1.1, c.speed - 0.14);
      if (!throttle && !brake) c.speed *= drag;

      // Sturen werkt het best als je beweegt, met lichte demping
      const steerFactor = Math.min(1, Math.abs(c.speed) / 1.4);
      const turnRate = 0.048 * steerFactor * (c.speed >= -0.05 ? 1 : -1);
      if (steerL) c.angle -= turnRate;
      if (steerR) c.angle += turnRate;

      const targetVx = Math.cos(c.angle) * c.speed;
      const targetVy = Math.sin(c.angle) * c.speed;
      const grip = onRoad ? 0.18 : 0.10;
      c.vx += (targetVx - c.vx) * grip;
      c.vy += (targetVy - c.vy) * grip;

      c.x = Math.max(24, Math.min(canvas.width - 24, c.x + c.vx));
      c.y = Math.max(24, Math.min(canvas.height - 24, c.y + c.vy));

      // Checkpoints & rondes
      const seg = Math.floor((info.idx / spline.length) * 4);
      if (seg === (state.checkpoint + 1) % 4) state.checkpoint = seg;
      if (info.idx < 10 && state.checkpoint === 3) {
        state.checkpoint = 0;
        if (state.lap >= state.maxLaps) {
          state.finished = true;
        } else {
          state.lap++;
        }
      }

      // Rustige AI-tegenstander
      const ai = state.ai;
      ai.t = (ai.t + 0.0023 * dt * 60) % 1;
      const aiIdx = Math.floor(ai.t * spline.length);
      const nextPt = spline[(aiIdx + 4) % spline.length];
      ai.angle = Math.atan2(nextPt.y - ai.y, nextPt.x - ai.x);
      ai.x += (nextPt.x - ai.x) * 0.06;
      ai.y += (nextPt.y - ai.y) * 0.06;

      // HUD
      document.getElementById('hudLap').textContent = `${state.lap}/${state.maxLaps}`;
      document.getElementById('hudSpeed').textContent = Math.round(Math.hypot(c.vx, c.vy) * 42);
      const elapsed = ((performance.now() - state.startTime) / 1000).toFixed(1);
      document.getElementById('hudTime').textContent = `${elapsed}s`;
    }

    function drawCar(x, y, angle, styleKey, isPlayer) {
      const style = CAR_STYLES[styleKey] || CAR_STYLES.MercedesCar;
      ctx.save();
      ctx.translate(x, y);
      ctx.rotate(angle);

      // Schaduw
      ctx.fillStyle = 'rgba(0,0,0,0.35)';
      ctx.fillRect(-15, -7, 32, 18);

      // Carrosserie
      ctx.fillStyle = isPlayer ? style.color : '#94a3b8';
      ctx.beginPath();
      ctx.roundRect(-16, -9, 32, 18, 5);
      ctx.fill();

      // Racing stripe
      ctx.fillStyle = isPlayer ? style.stripe : '#334155';
      ctx.fillRect(-10, -3, 22, 6);

      // Voorruit
      ctx.fillStyle = '#0f172a';
      ctx.fillRect(2, -6, 7, 12);

      // Optioneel geïmporteerd logo-stipje op dak
      if (isPlayer && state.logoGrid) {
        ctx.fillStyle = '#facc15';
        ctx.fillRect(-6, -4, 5, 8);
      }
      ctx.restore();
    }

    function draw() {
      ctx.fillStyle = '#14532d';
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      // Buitenrand / kerbs
      ctx.lineCap = 'round';
      ctx.lineJoin = 'round';
      ctx.beginPath();
      spline.forEach((p, i) => i === 0 ? ctx.moveTo(p.x, p.y) : ctx.lineTo(p.x, p.y));
      ctx.closePath();
      ctx.strokeStyle = '#dc2626';
      ctx.lineWidth = TRACK_WIDTH + 14;
      ctx.stroke();

      // Asfalt
      ctx.strokeStyle = '#334155';
      ctx.lineWidth = TRACK_WIDTH;
      ctx.stroke();

      // Middenlijn
      ctx.setLineDash([12, 14]);
      ctx.strokeStyle = 'rgba(255,255,255,0.35)';
      ctx.lineWidth = 2;
      ctx.stroke();
      ctx.setLineDash([]);

      // Start/Finish lijn
      const s0 = spline[0];
      const s1 = spline[1];
      const ang = Math.atan2(s1.y - s0.y, s1.x - s0.x);
      ctx.save();
      ctx.translate(s0.x, s0.y);
      ctx.rotate(ang);
      ctx.fillStyle = '#f8fafc';
      ctx.fillRect(-4, -TRACK_WIDTH / 2, 8, TRACK_WIDTH);
      ctx.restore();

      drawCar(state.ai.x, state.ai.y, state.ai.angle, 'RetroCar', false);
      drawCar(state.car.x, state.car.y, state.car.angle, state.carStyle, true);

      if (state.finished) {
        ctx.fillStyle = 'rgba(2, 6, 23, 0.72)';
        ctx.fillRect(170, 175, 460, 150);
        ctx.fillStyle = '#f8fafc';
        ctx.font = 'bold 34px system-ui, sans-serif';
        ctx.textAlign = 'center';
        ctx.fillText('FINISH!', 400, 238);
        ctx.font = '18px system-ui, sans-serif';
        ctx.fillStyle = '#38bdf8';
        ctx.fillText(`Eindtijd: ${document.getElementById('hudTime').textContent} — Klik op Herstart`, 400, 280);
      }
    }

    let lastTs = performance.now();
    function loop(ts) {
      const dt = Math.min(0.05, (ts - lastTs) / 1000);
      lastTs = ts;
      update(dt);
      draw();
      requestAnimationFrame(loop);
    }

    // --- Event listeners ---
    window.addEventListener('keydown', (e) => {
      if (['ArrowUp','ArrowDown','ArrowLeft','ArrowRight','Space'].includes(e.code)) e.preventDefault();
      keys.add(e.code);
      if (e.code === 'KeyR') resetRace(true);
      startAudio();
    });
    window.addEventListener('keyup', (e) => keys.delete(e.code));

    document.querySelectorAll('.pad-btn').forEach(btn => {
      const code = btn.dataset.key;
      const down = (e) => { e.preventDefault(); keys.add(code); btn.classList.add('active'); startAudio(); };
      const up   = (e) => { e.preventDefault(); keys.delete(code); btn.classList.remove('active'); };
      btn.addEventListener('pointerdown', down);
      btn.addEventListener('pointerup', up);
      btn.addEventListener('pointerleave', up);
      btn.addEventListener('pointercancel', up);
    });

    document.getElementById('trackSelect').addEventListener('change', (e) => {
      state.track = e.target.value;
      resetRace(true);
    });

    document.getElementById('btnReset').addEventListener('click', () => resetRace(true));

    document.getElementById('btnAudio').addEventListener('click', (e) => {
      state.audioEnabled = !state.audioEnabled;
      e.target.textContent = `Muziek: ${state.audioEnabled ? 'Aan' : 'Uit'}`;
      if (state.audioEnabled) startAudio();
    });

    document.getElementById('btnImport').addEventListener('click', () => {
      importCode(document.getElementById('codeInput').value);
    });

    document.getElementById('btnExportPreset').addEventListener('click', async () => {
      const json = exportPresetJson();
      document.getElementById('codeInput').value = json;
      try { await navigator.clipboard.writeText(json); } catch (_) {}
      const st = document.getElementById('importStatus');
      st.textContent = 'JSON-preset gekopieerd.';
      st.className = 'status ok';
    });

    document.getElementById('btnShareLink').addEventListener('click', async () => {
      const encoded = btoa(unescape(encodeURIComponent(exportPresetJson())));
      const base = location.href.split('#')[0];
      const url = `${base}#preset=${encoded}`;
      history.replaceState(null, '', `#preset=${encoded}`);
      document.getElementById('shareUrl').textContent = url;
      try { await navigator.clipboard.writeText(url); } catch (_) {}
    });

    document.getElementById('btnDownloadHtml').addEventListener('click', () => {
      const html = '<!DOCTYPE html>\n' + document.documentElement.outerHTML;
      const blob = new Blob([html], { type: 'text/html;charset=utf-8' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = 'index.html';
      a.click();
      URL.revokeObjectURL(a.href);
    });

    // Preset laden uit URL-hash indien aanwezig
    const hashMatch = location.hash.match(/#preset=(.+)/);
    if (hashMatch) {
      try {
        const decoded = decodeURIComponent(escape(atob(hashMatch[1])));
        importCode(decoded);
        document.getElementById('shareUrl').textContent = location.href;
      } catch (_) {}
    }

    resetRace(true);
    requestAnimationFrame(loop);
  </script>
</body>
</html>