<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>🐦 Night Flyer — 도시의 새</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Noto+Sans+KR:wght@300;400;700&display=swap');

  :root {
    --sky-top: #020818;
    --sky-mid: #0a1628;
    --sky-bot: #1a0a2e;
    --neon-cyan: #00f5ff;
    --neon-pink: #ff006e;
    --neon-yellow: #ffee00;
    --neon-orange: #ff6b00;
    --building-dark: #0d1b2a;
    --building-mid: #111827;
    --window-on: #ffe066;
    --window-blue: #66ccff;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    background: #000;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    min-height: 100vh;
    font-family: 'Noto Sans KR', sans-serif;
    overflow: hidden;
  }

  #game-wrapper {
    position: relative;
    width: 800px;
    max-width: 100vw;
  }

  #hud {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 8px 16px;
    background: rgba(0,0,0,0.8);
    border-bottom: 1px solid rgba(0,245,255,0.2);
  }

  #score-display {
    font-family: 'Orbitron', monospace;
    font-size: 1.4rem;
    font-weight: 700;
    color: var(--neon-cyan);
    text-shadow: 0 0 10px var(--neon-cyan);
    letter-spacing: 2px;
  }

  #best-display {
    font-family: 'Orbitron', monospace;
    font-size: 0.8rem;
    color: rgba(255,255,255,0.4);
    letter-spacing: 1px;
  }

  #lives-display {
    display: flex;
    gap: 4px;
    font-size: 1.2rem;
  }

  canvas {
    display: block;
    width: 100%;
    cursor: pointer;
  }

  /* Overlay screens */
  .overlay {
    position: absolute;
    top: 0; left: 0; right: 0; bottom: 0;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    background: rgba(2, 8, 24, 0.88);
    backdrop-filter: blur(4px);
    z-index: 10;
    pointer-events: all;
  }

  .overlay.hidden { display: none; }

  .overlay-title {
    font-family: 'Orbitron', monospace;
    font-size: 3rem;
    font-weight: 900;
    color: var(--neon-cyan);
    text-shadow: 0 0 20px var(--neon-cyan), 0 0 60px rgba(0,245,255,0.3);
    letter-spacing: 4px;
    margin-bottom: 6px;
    animation: flicker 3s infinite;
  }

  .overlay-sub {
    font-size: 0.9rem;
    color: rgba(255,255,255,0.5);
    margin-bottom: 32px;
    letter-spacing: 2px;
  }

  .overlay-score-big {
    font-family: 'Orbitron', monospace;
    font-size: 2.5rem;
    font-weight: 900;
    color: var(--neon-pink);
    text-shadow: 0 0 20px var(--neon-pink);
    margin-bottom: 8px;
  }

  .overlay-best {
    font-family: 'Orbitron', monospace;
    font-size: 0.9rem;
    color: var(--neon-yellow);
    text-shadow: 0 0 10px var(--neon-yellow);
    margin-bottom: 36px;
    letter-spacing: 2px;
  }

  .btn {
    font-family: 'Orbitron', monospace;
    font-size: 1rem;
    font-weight: 700;
    letter-spacing: 3px;
    padding: 14px 40px;
    border: 2px solid var(--neon-cyan);
    background: transparent;
    color: var(--neon-cyan);
    cursor: pointer;
    text-transform: uppercase;
    transition: all 0.2s;
    clip-path: polygon(8px 0%, 100% 0%, calc(100% - 8px) 100%, 0% 100%);
    position: relative;
    overflow: hidden;
  }

  .btn::before {
    content: '';
    position: absolute;
    inset: 0;
    background: var(--neon-cyan);
    transform: scaleX(0);
    transform-origin: left;
    transition: transform 0.2s;
    z-index: -1;
  }

  .btn:hover { color: #000; box-shadow: 0 0 20px var(--neon-cyan); }
  .btn:hover::before { transform: scaleX(1); }

  .how-to {
    margin-top: 20px;
    color: rgba(255,255,255,0.35);
    font-size: 0.75rem;
    letter-spacing: 1px;
    text-align: center;
    line-height: 2;
  }

  @keyframes flicker {
    0%,95%,100% { opacity: 1; }
    96% { opacity: 0.7; }
    97% { opacity: 1; }
    98% { opacity: 0.5; }
    99% { opacity: 1; }
  }
</style>
</head>
<body>

<div id="game-wrapper">
  <div id="hud">
    <div id="score-display">SCORE: <span id="score">0</span></div>
    <div id="best-display">BEST: <span id="best">0</span></div>
    <div id="lives-display" id="lives">🐦🐦🐦</div>
  </div>

  <canvas id="gameCanvas" width="800" height="420"></canvas>

  <!-- Start Screen -->
  <div class="overlay" id="startScreen">
    <div class="overlay-title">NIGHT FLYER</div>
    <div class="overlay-sub">도시의 새 — 밤하늘을 날아라</div>
    <button class="btn" onclick="startGame()">START GAME</button>
    <div class="how-to">
      SPACE / CLICK — 위로 날기<br>
      장애물을 피해 최고 기록을 세워라!
    </div>
  </div>

  <!-- Game Over Screen -->
  <div class="overlay hidden" id="gameOverScreen">
    <div class="overlay-title" style="font-size:2rem; color:var(--neon-pink); text-shadow: 0 0 20px var(--neon-pink)">GAME OVER</div>
    <div class="overlay-sub">새가 건물에 충돌했어요</div>
    <div class="overlay-score-big">SCORE: <span id="finalScore">0</span></div>
    <div class="overlay-best" id="newBestLabel"></div>
    <button class="btn" onclick="startGame()">TRY AGAIN</button>
  </div>
</div>

<script>
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
const W = canvas.width;
const H = canvas.height;

// ─── Game State ──────────────────────────────────────────────
let state = 'start'; // 'start' | 'playing' | 'dead'
let score = 0;
let bestScore = 0;
let frame = 0;
let speed = 3;
let animId;

// ─── Stars ───────────────────────────────────────────────────
const stars = Array.from({length:120}, () => ({
  x: Math.random() * W,
  y: Math.random() * H * 0.55,
  r: Math.random() * 1.4 + 0.3,
  twinkle: Math.random() * Math.PI * 2,
  speed: Math.random() * 0.3 + 0.05
}));

// ─── Buildings (background layers) ───────────────────────────
const BG_LAYERS = [
  { buildings: [], speed: 0.4, alpha: 0.35, minH: 60, maxH: 130, minW: 40, maxW: 90, color: '#050d1a' },
  { buildings: [], speed: 0.9, alpha: 0.6,  minH: 80, maxH: 160, minW: 35, maxW: 80, color: '#071220' },
  { buildings: [], speed: 1.8, alpha: 1.0,  minH: 100, maxH: 200, minW: 30, maxW: 70, color: '#0d1b2a' },
];

function genBuilding(layer, startX) {
  const bh = Math.random() * (layer.maxH - layer.minH) + layer.minH;
  const bw = Math.random() * (layer.maxW - layer.minW) + layer.minW;
  const winRows = Math.floor(bh / 18);
  const winCols = Math.floor(bw / 14);
  const windows = [];
  for (let r = 0; r < winRows; r++) {
    for (let c = 0; c < winCols; c++) {
      if (Math.random() > 0.35) {
        windows.push({
          r, c,
          on: Math.random() > 0.3,
          color: Math.random() > 0.7 ? '#66ccff' : '#ffe066',
          flicker: Math.random() > 0.95
        });
      }
    }
  }
  return { x: startX, w: bw, h: bh, windows, color: layer.color };
}

function initBuildings() {
  BG_LAYERS.forEach(layer => {
    layer.buildings = [];
    let x = 0;
    while (x < W + 200) {
      const b = genBuilding(layer, x);
      layer.buildings.push(b);
      x += b.w + Math.random() * 10 + 2;
    }
  });
}

// ─── Obstacles ───────────────────────────────────────────────
let obstacles = [];
let obstacleTimer = 0;
let obstacleInterval = 130;
const GAP = 140;
const OBS_W = 38;

function spawnObstacle() {
  const gapY = Math.random() * (H - GAP - 80) + 40;
  const neonColors = ['#00f5ff','#ff006e','#ffee00','#ff6b00','#a855f7'];
  const color = neonColors[Math.floor(Math.random() * neonColors.length)];
  obstacles.push({
    x: W + 20,
    gapY,
    color,
    scored: false
  });
}

// ─── Bird ─────────────────────────────────────────────────────
const BIRD = {
  x: 130,
  y: H / 2,
  vy: 0,
  gravity: 0.38,
  jumpForce: -7.5,
  w: 34,
  h: 22,
  wingAngle: 0,
  wingDir: 1,
  dead: false,
  deathVy: 0,
  trail: []
};

function birdJump() {
  if (state === 'playing') {
    BIRD.vy = BIRD.jumpForce;
    BIRD.wingAngle = -0.6;
  }
}

// ─── Particles ────────────────────────────────────────────────
let particles = [];
function spawnParticles(x, y, color) {
  for (let i = 0; i < 18; i++) {
    const angle = Math.random() * Math.PI * 2;
    const spd = Math.random() * 4 + 1;
    particles.push({
      x, y,
      vx: Math.cos(angle) * spd,
      vy: Math.sin(angle) * spd - 2,
      life: 1, decay: Math.random() * 0.04 + 0.02,
      r: Math.random() * 4 + 1,
      color
    });
  }
}

// ─── Neon sign decorations ─────────────────────────────────────
const SIGNS = ['HOTEL', 'BAR', 'OPEN', '24H', 'CAFE', 'TAXI'];
let neonSigns = [];
function initSigns() {
  neonSigns = Array.from({length: 5}, (_, i) => ({
    x: i * 180 + 50,
    y: H - Math.random() * 80 - 60,
    text: SIGNS[Math.floor(Math.random() * SIGNS.length)],
    color: ['#ff006e','#00f5ff','#ffee00','#ff6b00'][Math.floor(Math.random()*4)],
    blink: Math.random() > 0.5,
    blinkRate: Math.random() * 0.05 + 0.02
  }));
}

// ─── Drawing ──────────────────────────────────────────────────
function drawSky() {
  const grad = ctx.createLinearGradient(0, 0, 0, H);
  grad.addColorStop(0, '#010611');
  grad.addColorStop(0.5, '#0a0d1e');
  grad.addColorStop(1, '#1a0828');
  ctx.fillStyle = grad;
  ctx.fillRect(0, 0, W, H);

  // Moon glow
  ctx.save();
  const mg = ctx.createRadialGradient(680, 60, 5, 680, 60, 80);
  mg.addColorStop(0, 'rgba(255,240,180,0.25)');
  mg.addColorStop(1, 'rgba(255,240,180,0)');
  ctx.fillStyle = mg;
  ctx.fillRect(600, 0, 160, 140);
  ctx.beginPath();
  ctx.arc(680, 60, 22, 0, Math.PI*2);
  ctx.fillStyle = 'rgba(255,245,200,0.92)';
  ctx.shadowColor = 'rgba(255,240,150,0.6)';
  ctx.shadowBlur = 30;
  ctx.fill();
  ctx.restore();
}

function drawStars() {
  stars.forEach(s => {
    const t = Math.sin(s.twinkle + frame * s.speed * 0.05);
    const alpha = 0.4 + t * 0.4;
    ctx.save();
    ctx.globalAlpha = alpha;
    ctx.beginPath();
    ctx.arc(s.x, s.y, s.r, 0, Math.PI*2);
    ctx.fillStyle = '#fff';
    ctx.shadowColor = '#adf';
    ctx.shadowBlur = 4;
    ctx.fill();
    ctx.restore();
    if (state === 'playing') s.x -= s.speed;
    if (s.x < -2) s.x = W + 2;
  });
}

function drawBuildings(layer) {
  ctx.globalAlpha = layer.alpha;
  layer.buildings.forEach(b => {
    const by = H - b.h;
    // Building body
    ctx.fillStyle = b.color;
    ctx.fillRect(b.x, by, b.w, b.h);

    // Subtle gradient overlay
    const grad = ctx.createLinearGradient(b.x, by, b.x + b.w, by);
    grad.addColorStop(0, 'rgba(255,255,255,0.03)');
    grad.addColorStop(1, 'rgba(0,0,0,0.05)');
    ctx.fillStyle = grad;
    ctx.fillRect(b.x, by, b.w, b.h);

    // Windows
    b.windows.forEach(w => {
      if (!w.on) return;
      if (w.flicker && frame % 80 < 5) return;
      const wx = b.x + 5 + w.c * 14;
      const wy = by + 6 + w.r * 18;
      if (wy + 8 > H || wx + 8 > b.x + b.w - 5) return;
      ctx.fillStyle = w.color;
      ctx.shadowColor = w.color;
      ctx.shadowBlur = 6;
      ctx.fillRect(wx, wy, 8, 10);
      ctx.shadowBlur = 0;
    });

    // Rooftop neon trim
    if (layer.alpha === 1.0) {
      ctx.strokeStyle = 'rgba(0,245,255,0.15)';
      ctx.lineWidth = 1;
      ctx.beginPath();
      ctx.moveTo(b.x, by);
      ctx.lineTo(b.x + b.w, by);
      ctx.stroke();
      // Antenna occasionally
      if (b.w > 50) {
        ctx.strokeStyle = 'rgba(255,255,255,0.2)';
        ctx.lineWidth = 1;
        ctx.beginPath();
        ctx.moveTo(b.x + b.w*0.5, by);
        ctx.lineTo(b.x + b.w*0.5, by - 14);
        ctx.stroke();
        ctx.beginPath();
        ctx.arc(b.x + b.w*0.5, by - 16, 2, 0, Math.PI*2);
        ctx.fillStyle = frame % 60 < 30 ? '#ff4444' : 'rgba(255,68,68,0.2)';
        ctx.fill();
      }
    }
  });
  ctx.globalAlpha = 1;
}

function scrollBuildings(layer) {
  layer.buildings.forEach(b => { b.x -= layer.speed * (speed / 3); });
  // Remove off-screen and add new
  while (layer.buildings.length && layer.buildings[0].x + layer.buildings[0].w < 0) {
    layer.buildings.shift();
  }
  const last = layer.buildings[layer.buildings.length - 1];
  if (last.x + last.w < W + 200) {
    const b = genBuilding(layer, last.x + last.w + Math.random() * 10 + 2);
    layer.buildings.push(b);
  }
}

function drawGround() {
  // Ground base
  ctx.fillStyle = '#06080f';
  ctx.fillRect(0, H - 18, W, 18);
  // Neon road line
  ctx.save();
  ctx.strokeStyle = 'rgba(0,245,255,0.4)';
  ctx.lineWidth = 1.5;
  ctx.shadowColor = 'rgba(0,245,255,0.6)';
  ctx.shadowBlur = 8;
  ctx.beginPath();
  ctx.moveTo(0, H - 18);
  ctx.lineTo(W, H - 18);
  ctx.stroke();
  ctx.restore();
}

function drawNeonSigns() {
  neonSigns.forEach(s => {
    const visible = s.blink ? Math.sin(frame * s.blinkRate) > 0 : true;
    if (!visible) return;
    ctx.save();
    ctx.font = 'bold 10px Orbitron, monospace';
    ctx.fillStyle = s.color;
    ctx.shadowColor = s.color;
    ctx.shadowBlur = 12;
    ctx.fillText(s.text, s.x, s.y);
    ctx.restore();
    if (state === 'playing') s.x -= speed * 0.6;
    if (s.x < -80) {
      s.x = W + 40;
      s.y = H - Math.random() * 80 - 60;
      s.text = SIGNS[Math.floor(Math.random() * SIGNS.length)];
    }
  });
}

function drawObstacles() {
  obstacles.forEach(o => {
    const topH = o.gapY;
    const botY = o.gapY + GAP;
    const botH = H - botY;

    // Draw top obstacle
    drawPillar(o.x, 0, topH, o.color, 'top');
    // Draw bottom obstacle
    drawPillar(o.x, botY, botH, o.color, 'bot');
  });
}

function drawPillar(x, y, h, color, side) {
  ctx.save();
  // Main body gradient
  const grad = ctx.createLinearGradient(x, 0, x + OBS_W, 0);
  grad.addColorStop(0, hexAlpha(color, 0.6));
  grad.addColorStop(0.3, hexAlpha(color, 0.9));
  grad.addColorStop(1, hexAlpha(color, 0.4));
  ctx.fillStyle = grad;
  ctx.fillRect(x, y, OBS_W, h);

  // Neon edge glow
  ctx.strokeStyle = color;
  ctx.lineWidth = 2;
  ctx.shadowColor = color;
  ctx.shadowBlur = 16;
  ctx.strokeRect(x + 1, y, OBS_W - 2, h);

  // Cap
  const capH = 14;
  const capY = side === 'top' ? y + h - capH : y;
  ctx.shadowBlur = 20;
  ctx.fillStyle = color;
  ctx.fillRect(x - 4, capY, OBS_W + 8, capH);

  // Inner sheen
  ctx.shadowBlur = 0;
  ctx.fillStyle = 'rgba(255,255,255,0.08)';
  ctx.fillRect(x + 4, y, 4, h);
  ctx.restore();
}

function hexAlpha(hex, a) {
  const r = parseInt(hex.slice(1,3),16);
  const g = parseInt(hex.slice(3,5),16);
  const b = parseInt(hex.slice(5,7),16);
  return `rgba(${r},${g},${b},${a})`;
}

function drawBird() {
  const bx = BIRD.x;
  const by = BIRD.dead ? BIRD.y : BIRD.y;
  const angle = state === 'dead' ? Math.PI * 0.3 : Math.min(Math.max(BIRD.vy * 0.055, -0.5), 0.6);

  ctx.save();
  ctx.translate(bx, by);
  ctx.rotate(angle);

  // Trail
  if (state === 'playing') {
    BIRD.trail.forEach((t, i) => {
      const alpha = (i / BIRD.trail.length) * 0.3;
      ctx.globalAlpha = alpha;
      ctx.beginPath();
      ctx.ellipse(-i * 3, 0, 6 - i * 0.4, 4 - i * 0.3, 0, 0, Math.PI * 2);
      ctx.fillStyle = '#00f5ff';
      ctx.fill();
    });
    ctx.globalAlpha = 1;
  }

  // Body
  const bodyGrad = ctx.createRadialGradient(-2, -3, 2, 0, 0, 16);
  bodyGrad.addColorStop(0, '#a3e4ff');
  bodyGrad.addColorStop(0.5, '#2196f3');
  bodyGrad.addColorStop(1, '#0a3a6e');
  ctx.fillStyle = bodyGrad;
  ctx.shadowColor = '#00aaff';
  ctx.shadowBlur = 12;
  ctx.beginPath();
  ctx.ellipse(0, 0, 15, 9, 0, 0, Math.PI * 2);
  ctx.fill();

  // Wing
  ctx.shadowBlur = 6;
  ctx.fillStyle = '#1565c0';
  const wingFlap = Math.sin(frame * 0.25) * 0.5;
  ctx.save();
  ctx.rotate(wingFlap);
  ctx.beginPath();
  ctx.ellipse(-2, -6, 10, 5, -0.3, 0, Math.PI * 2);
  ctx.fill();
  ctx.restore();

  // Tail
  ctx.beginPath();
  ctx.moveTo(-14, 0);
  ctx.lineTo(-22, -5);
  ctx.lineTo(-22, 5);
  ctx.closePath();
  ctx.fillStyle = '#1976d2';
  ctx.fill();

  // Eye
  ctx.shadowBlur = 0;
  ctx.beginPath();
  ctx.arc(10, -3, 3.5, 0, Math.PI * 2);
  ctx.fillStyle = '#fff';
  ctx.fill();
  ctx.beginPath();
  ctx.arc(11, -3, 2, 0, Math.PI * 2);
  ctx.fillStyle = '#111';
  ctx.fill();
  ctx.beginPath();
  ctx.arc(11.5, -3.5, 0.8, 0, Math.PI * 2);
  ctx.fillStyle = '#fff';
  ctx.fill();

  // Beak
  ctx.beginPath();
  ctx.moveTo(14, -2);
  ctx.lineTo(21, 0);
  ctx.lineTo(14, 2);
  ctx.closePath();
  ctx.fillStyle = '#ffb300';
  ctx.fill();

  ctx.restore();
}

function drawParticles() {
  particles.forEach(p => {
    ctx.save();
    ctx.globalAlpha = p.life;
    ctx.beginPath();
    ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
    ctx.fillStyle = p.color;
    ctx.shadowColor = p.color;
    ctx.shadowBlur = 8;
    ctx.fill();
    ctx.restore();
  });
}

// ─── Collision ─────────────────────────────────────────────────
function checkCollision() {
  const bx = BIRD.x;
  const by = BIRD.y;
  const bw = 12, bh = 8;

  if (by - bh < 0 || by + bh > H - 18) return true;

  for (const o of obstacles) {
    if (bx + bw > o.x - 2 && bx - bw < o.x + OBS_W + 2) {
      if (by - bh < o.gapY || by + bh > o.gapY + GAP) {
        return true;
      }
    }
  }
  return false;
}

// ─── Update ────────────────────────────────────────────────────
function update() {
  frame++;

  if (state !== 'playing') return;

  // Bird physics
  BIRD.vy += BIRD.gravity;
  BIRD.y += BIRD.vy;
  BIRD.wingAngle += 0.15 * BIRD.wingDir;
  if (Math.abs(BIRD.wingAngle) > 0.5) BIRD.wingDir *= -1;

  // Trail
  BIRD.trail.unshift({ x: BIRD.x, y: BIRD.y });
  if (BIRD.trail.length > 8) BIRD.trail.pop();

  // Scroll buildings
  BG_LAYERS.forEach(l => scrollBuildings(l));

  // Obstacles
  obstacleTimer++;
  if (obstacleTimer >= obstacleInterval) {
    spawnObstacle();
    obstacleTimer = 0;
    obstacleInterval = Math.max(70, 130 - Math.floor(score / 5) * 4);
  }

  obstacles.forEach(o => { o.x -= speed; });
  obstacles = obstacles.filter(o => o.x + OBS_W > -10);

  // Score
  obstacles.forEach(o => {
    if (!o.scored && o.x + OBS_W < BIRD.x) {
      o.scored = true;
      score++;
      document.getElementById('score').textContent = score;
      speed = 3 + score * 0.07;
    }
  });

  // Collision
  if (checkCollision()) {
    spawnParticles(BIRD.x, BIRD.y, '#00f5ff');
    spawnParticles(BIRD.x, BIRD.y, '#ff006e');
    state = 'dead';

    if (score > bestScore) {
      bestScore = score;
      document.getElementById('best').textContent = bestScore;
    }

    setTimeout(() => {
      document.getElementById('finalScore').textContent = score;
      document.getElementById('newBestLabel').textContent =
        score >= bestScore && score > 0 ? `🏆 신기록! BEST: ${bestScore}` : `BEST: ${bestScore}`;
      document.getElementById('gameOverScreen').classList.remove('hidden');
    }, 600);
  }

  // Update particles
  particles.forEach(p => {
    p.x += p.vx; p.y += p.vy; p.vy += 0.1;
    p.life -= p.decay; p.r *= 0.97;
  });
  particles = particles.filter(p => p.life > 0);
}

// ─── Render ────────────────────────────────────────────────────
function render() {
  ctx.clearRect(0, 0, W, H);
  drawSky();
  drawStars();
  BG_LAYERS.forEach(l => drawBuildings(l));
  drawGround();
  drawNeonSigns();
  drawObstacles();
  drawBird();
  drawParticles();
}

// ─── Loop ──────────────────────────────────────────────────────
function loop() {
  update();
  render();
  animId = requestAnimationFrame(loop);
}

// ─── Controls ──────────────────────────────────────────────────
document.addEventListener('keydown', e => {
  if (e.code === 'Space') { e.preventDefault(); birdJump(); }
});
canvas.addEventListener('click', birdJump);
canvas.addEventListener('touchstart', e => { e.preventDefault(); birdJump(); }, { passive: false });

// ─── Start/Reset ───────────────────────────────────────────────
function startGame() {
  document.getElementById('startScreen').classList.add('hidden');
  document.getElementById('gameOverScreen').classList.add('hidden');

  // Reset bird
  BIRD.x = 130; BIRD.y = H / 2; BIRD.vy = 0;
  BIRD.dead = false; BIRD.trail = [];

  // Reset game vars
  score = 0; speed = 3; frame = 0;
  obstacles = []; obstacleTimer = 0;
  obstacleInterval = 130;
  particles = [];

  document.getElementById('score').textContent = '0';

  initBuildings();
  initSigns();
  state = 'playing';
}

// ─── Init ──────────────────────────────────────────────────────
initBuildings();
initSigns();
loop();
</script>
</body>
</html>
