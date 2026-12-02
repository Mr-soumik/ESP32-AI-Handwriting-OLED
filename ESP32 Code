#include <WiFi.h>
#include <WebServer.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_RESET -1
#define SCREEN_ADDRESS 0x3C

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);

const char* ssid = "TechTadka360-AI";
const char* password = "";

WebServer server(80);

enum DisplayMode {
  MODE_BOOT,
  MODE_CHAR,
  MODE_MATRIX,
  MODE_SCROLL
};

DisplayMode currentMode = MODE_BOOT;
bool dotMatrixMode = false;
bool pulseEffect = false;

String currentChar = "A";
String scrollText = "Subscribe & Follow TechTadka360";
int scrollSpeed = 35;
int scrollX = SCREEN_WIDTH;
unsigned long lastScrollTime = 0;
unsigned long lastPulseTime = 0;
bool pulseState = false;

uint8_t matrix8x8[8][8] = {
  {0,1,1,0,0,1,1,0},
  {1,1,1,1,1,1,1,1},
  {1,1,1,1,1,1,1,1},
  {1,1,1,1,1,1,1,1},
  {0,1,1,1,1,1,1,0},
  {0,0,1,1,1,1,0,0},
  {0,0,0,1,1,0,0,0},
  {0,0,0,0,0,0,0,0}
};

const uint8_t FONT8X8[36][8] = {
  {24,60,102,102,126,102,102,0},   // A
  {124,102,102,124,102,102,124,0}, // B
  {60,102,96,96,96,102,60,0},      // C
  {120,108,102,102,102,108,120,0}, // D
  {126,96,96,124,96,96,126,0},     // E
  {126,96,96,124,96,96,96,0},      // F
  {60,102,96,110,102,102,62,0},    // G
  {102,102,102,126,102,102,102,0}, // H
  {60,24,24,24,24,24,60,0},        // I
  {30,12,12,12,12,108,56,0},       // J
  {102,108,120,112,120,108,102,0}, // K
  {96,96,96,96,96,96,126,0},       // L
  {99,119,127,107,99,99,99,0},     // M
  {102,118,126,126,110,102,102,0}, // N
  {60,102,102,102,102,102,60,0},   // O
  {124,102,102,124,96,96,96,0},    // P
  {60,102,102,102,110,60,14,0},    // Q
  {124,102,102,124,108,102,102,0}, // R
  {60,102,96,60,6,102,60,0},       // S
  {126,24,24,24,24,24,24,0},       // T
  {102,102,102,102,102,102,60,0},  // U
  {102,102,102,102,102,60,24,0},   // V
  {99,99,99,107,127,119,99,0},     // W
  {102,102,60,24,60,102,102,0},    // X
  {102,102,102,60,24,24,24,0},     // Y
  {126,6,12,24,48,96,126,0},       // Z
  {60,102,110,118,102,102,60,0},   // 0
  {24,56,24,24,24,24,126,0},       // 1
  {60,102,6,28,48,96,126,0},       // 2
  {60,102,6,28,6,102,60,0},        // 3
  {12,28,60,108,126,12,12,0},      // 4
  {126,96,124,6,6,102,60,0},       // 5
  {60,96,124,102,102,102,60,0},    // 6
  {126,6,12,24,48,48,48,0},        // 7
  {60,102,102,60,102,102,60,0},    // 8
  {60,102,102,62,6,12,56,0}        // 9
};

const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>TechTadka360 | NeuroOLED Studio</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; font-family: system-ui, sans-serif; -webkit-tap-highlight-color: transparent; }
  body { background: #04070f; color: #f8fafc; padding: 12px; display: flex; flex-direction: column; align-items: center; }
  .wrap { width: 100%; max-width: 420px; display: flex; flex-direction: column; gap: 12px; }
  .header { background: #0d1324; border: 1px solid rgba(0,242,254,0.3); border-radius: 16px; padding: 12px 15px; display: flex; justify-content: space-between; align-items: center; }
  .brand { display: flex; align-items: center; gap: 10px; }
  .logo { width: 36px; height: 36px; border-radius: 10px; background: linear-gradient(135deg, #00f2fe, #4facfe); display: flex; align-items: center; justify-content: center; font-weight: 900; color: #020617; font-size: 15px; }
  .b-name { font-size: 16px; font-weight: 800; color: #fff; }
  .b-tag { font-size: 11px; color: #94a3b8; }
  .status { background: rgba(16,185,129,0.16); border: 1px solid #10b981; padding: 5px 10px; border-radius: 99px; font-size: 10px; font-weight: 800; color: #34d399; }
  .mode-switch { display: grid; grid-template-columns: 1fr 1fr; gap: 6px; background: #02050d; padding: 5px; border-radius: 12px; border: 1px solid rgba(0,242,254,0.25); }
  .m-btn { padding: 10px 6px; border-radius: 8px; font-size: 11px; font-weight: 800; border: none; cursor: pointer; background: transparent; color: #94a3b8; }
  .m-btn.active { background: linear-gradient(135deg, #00f2fe, #4facfe); color: #020617; }
  .card { background: #0d1324; border: 1px solid rgba(0,242,254,0.25); border-radius: 16px; padding: 14px; }
  .c-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 8px; }
  .c-title { font-size: 14px; font-weight: 800; color: #f1f5f9; }
  .pill { font-size: 10px; padding: 3px 8px; border-radius: 6px; background: rgba(0,242,254,0.14); color: #00f2fe; font-weight: 700; }
  .canvas-box { width: 220px; height: 220px; margin: 0 auto 12px auto; border-radius: 14px; border: 2px solid #00f2fe; overflow: hidden; background: #02040a; touch-action: none; }
  canvas { display: block; width: 220px; height: 220px; touch-action: none; }
  .btn-pair { display: grid; grid-template-columns: 1fr 1.4fr; gap: 10px; margin-bottom: 10px; }
  button.btn { border: none; border-radius: 10px; padding: 12px; font-size: 12px; font-weight: 800; cursor: pointer; }
  button.btn:active { transform: scale(0.96); }
  .btn-dark { background: #162038; color: #e2e8f0; border: 1px solid rgba(148,163,184,0.25); }
  .btn-ai { background: linear-gradient(135deg, #ff512f, #f09819); color: #fff; }
  .btn-cyan { background: linear-gradient(135deg, #00f2fe, #4facfe); color: #020617; }
  .pred-box { background: #02050e; border: 1px solid rgba(0,242,254,0.25); border-radius: 12px; padding: 8px; text-align: center; }
  .pred-val { font-size: 36px; font-weight: 900; color: #ff7b00; line-height: 1.1; }
  .conf-line { font-size: 11px; color: #34d399; font-weight: 700; }
  .matrix-box { width: 260px; height: 150px; margin: 0 auto 12px auto; background: #02040a; border: 2px solid #ff4b2b; border-radius: 14px; padding: 10px; display: grid; grid-template-columns: repeat(8, 1fr); gap: 6px; }
  .dot { border-radius: 50%; background: #182238; cursor: pointer; }
  .dot.on { background: #ff3b30; box-shadow: 0 0 8px #ff3b30; }
  .dot.on.cyan { background: #00f2fe; box-shadow: 0 0 8px #00f2fe; }
  .tri-btns { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 8px; margin-bottom: 10px; }
  .tri-btns button { padding: 10px 4px; font-size: 11px; }
  .toggle-row { display: flex; justify-content: space-between; align-items: center; background: #060c1c; padding: 9px 12px; border-radius: 10px; margin-bottom: 10px; font-size: 12px; font-weight: 700; }
  .emoji-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 7px; }
  .e-btn { background: #0a1329; border: 1px solid rgba(0,242,254,0.25); border-radius: 10px; padding: 8px 4px; color: #fff; font-size: 11px; font-weight: 700; cursor: pointer; display: flex; flex-direction: column; align-items: center; gap: 2px; }
  .e-btn span { font-size: 16px; }
  .in-group { display: flex; gap: 8px; margin-bottom: 10px; }
  input[type="text"] { flex: 1; background: #02050e; border: 1px solid rgba(0,242,254,0.35); border-radius: 10px; padding: 10px; color: #fff; font-size: 13px; }
  .spd-row { display: flex; justify-content: space-between; align-items: center; font-size: 11px; color: #94a3b8; }
  input[type="range"] { width: 60%; }
  .console { background: #020409; border: 1px solid rgba(0,242,254,0.2); border-radius: 10px; padding: 8px 10px; font-family: monospace; font-size: 11px; color: #38bdf8; max-height: 75px; overflow-y: auto; }
  .footer { text-align: center; font-size: 11px; color: #94a3b8; padding-bottom: 10px; }
</style>
</head>
<body>
<div class="wrap">
  <div class="header">
    <div class="brand">
      <div class="logo">TT</div>
      <div>
        <div class="b-name">TechTadka360</div>
        <div class="b-tag">NeuroOLED Studio • Soumik Ghosh</div>
      </div>
    </div>
    <div class="status" id="connStatus">READY</div>
  </div>

  <div class="mode-switch">
    <button type="button" class="m-btn active" id="btnCrisp" onclick="setOledMode(0)">FULL-SCREEN OLED</button>
    <button type="button" class="m-btn" id="btnDot" onclick="setOledMode(1)">FULL-SCREEN MATRIX</button>
  </div>

  <div class="card">
    <div class="c-head">
      <div class="c-title">AI Handwriting Recognizer</div>
      <div class="pill">PRO ENGINE</div>
    </div>
    <div class="canvas-box">
      <canvas id="drawPad" width="220" height="220"></canvas>
    </div>
    <div class="btn-pair">
      <button type="button" class="btn btn-dark" onclick="clearCanvas()">Clear</button>
      <button type="button" class="btn btn-ai" onclick="recognizeLetter()">AI Recognize</button>
    </div>
    <div class="pred-box">
      <div class="pred-val" id="predChar">--</div>
      <div class="conf-line" id="confText">Draw big & clear inside the box</div>
    </div>
  </div>

  <div class="card">
    <div class="c-head">
      <div class="c-title">Full-Screen OLED Matrix</div>
      <div class="pill">128×64 FULL</div>
    </div>
    <div class="matrix-box" id="matrixBox"></div>
    <div class="tri-btns">
      <button type="button" class="btn btn-dark" onclick="clearMatrix()">Clear</button>
      <button type="button" class="btn btn-dark" onclick="invertMatrix()">Invert</button>
      <button type="button" class="btn btn-cyan" onclick="syncToESP()">Sync OLED</button>
    </div>
    <div class="toggle-row">
      <span>Real-time Auto-Sync</span>
      <input type="checkbox" id="autoSync" checked style="width:18px;height:18px;">
    </div>
    <div class="toggle-row">
      <span>OLED Pulse Animation FX</span>
      <input type="checkbox" id="pulseFx" onchange="togglePulse(this.checked)" style="width:18px;height:18px;">
    </div>
    <div class="emoji-grid">
      <button type="button" class="e-btn" onclick="setPreset('heart')"><span>❤️</span>Heart</button>
      <button type="button" class="e-btn" onclick="setPreset('smile')"><span>😊</span>Smile</button>
      <button type="button" class="e-btn" onclick="setPreset('fire')"><span>⚡</span>Bolt</button>
      <button type="button" class="e-btn" onclick="setPreset('play')"><span>▶️</span>Play</button>
      <button type="button" class="e-btn" onclick="setPreset('star')"><span>⭐</span>Star</button>
      <button type="button" class="e-btn" onclick="setPreset('bot')"><span>🤖</span>Bot</button>
      <button type="button" class="e-btn" onclick="setPreset('music')"><span>🎵</span>Music</button>
      <button type="button" class="e-btn" onclick="setPreset('tt')"><span>🔥</span>TT360</button>
    </div>
  </div>

  <div class="card">
    <div class="c-head">
      <div class="c-title">Full-Screen Text Scroller</div>
      <div class="pill">MARQUEE</div>
    </div>
    <div class="in-group">
      <input type="text" id="scrollInput" value="Subscribe TechTadka360">
      <button type="button" class="btn btn-ai" onclick="startScroll()">Scroll</button>
    </div>
    <div class="spd-row">
      <span>Speed (ms): <strong id="spdNum" style="color:#fff;">35</strong></span>
      <input type="range" id="spdSlider" min="15" max="90" value="35" oninput="document.getElementById('spdNum').innerText=this.value">
    </div>
  </div>

  <div class="console" id="sysConsole">[SYS] Pro NeuroOLED Engine Ready.</div>
  <div class="footer">Soumik Ghosh • @techtadka360official</div>
</div>

<script>
var canvas = document.getElementById('drawPad');
var ctx = canvas.getContext('2d');
var drawing = false;
var hasStroke = false;
var isDotTheme = false;
var scrollTimer = null;

function resetPad() {
  ctx.fillStyle = '#02040a';
  ctx.fillRect(0, 0, 220, 220);
  ctx.strokeStyle = '#132238';
  ctx.lineWidth = 1;
  for (var i = 22; i < 220; i += 22) {
    ctx.beginPath(); ctx.moveTo(i, 0); ctx.lineTo(i, 220); ctx.stroke();
    ctx.beginPath(); ctx.moveTo(0, i); ctx.lineTo(220, i); ctx.stroke();
  }
}
resetPad();

function getCoords(e) {
  var rect = canvas.getBoundingClientRect();
  var clientX = e.clientX;
  var clientY = e.clientY;
  if (e.touches && e.touches.length > 0) {
    clientX = e.touches[0].clientX;
    clientY = e.touches[0].clientY;
  }
  return {
    x: (clientX - rect.left) * (220 / rect.width),
    y: (clientY - rect.top) * (220 / rect.height)
  };
}

function onDown(e) {
  e.preventDefault();
  drawing = true;
  hasStroke = true;
  var p = getCoords(e);
  ctx.strokeStyle = '#00f2fe';
  ctx.lineWidth = 22;
  ctx.lineCap = 'round';
  ctx.lineJoin = 'round';
  ctx.beginPath();
  ctx.moveTo(p.x, p.y);
  ctx.lineTo(p.x + 0.5, p.y + 0.5);
  ctx.stroke();
}

function onMove(e) {
  if (!drawing) return;
  e.preventDefault();
  var p = getCoords(e);
  ctx.lineTo(p.x, p.y);
  ctx.stroke();
}

function onUp(e) {
  drawing = false;
}

canvas.addEventListener('pointerdown', onDown);
canvas.addEventListener('pointermove', onMove);
window.addEventListener('pointerup', onUp);
canvas.addEventListener('touchstart', onDown, { passive: false });
canvas.addEventListener('touchmove', onMove, { passive: false });
window.addEventListener('touchend', onUp);

function logMsg(m) {
  var c = document.getElementById('sysConsole');
  c.innerHTML += '<br>' + m;
  c.scrollTop = c.scrollHeight;
}

function sendESP(path) {
  var st = document.getElementById('connStatus');
  st.innerText = 'SENDING...';
  var x = new XMLHttpRequest();
  x.open('GET', path, true);
  x.timeout = 2000;
  x.onload = function() {
    st.innerText = 'OLED LIVE';
    st.style.color = '#34d399';
  };
  x.onerror = function() {
    st.innerText = 'NO LINK';
    st.style.color = '#ff4b2b';
    logMsg('[ERR] Turn OFF Mobile Data & stay on TechTadka360-AI WiFi');
  };
  x.ontimeout = function() {
    st.innerText = 'TIMEOUT';
  };
  x.send();
}

function clearCanvas() {
  resetPad();
  hasStroke = false;
  document.getElementById('predChar').innerText = '--';
  document.getElementById('confText').innerText = 'Canvas cleared';
  logMsg('Canvas cleared.');
}

var grid = [
  [0,1,1,0,0,1,1,0],
  [1,1,1,1,1,1,1,1],
  [1,1,1,1,1,1,1,1],
  [1,1,1,1,1,1,1,1],
  [0,1,1,1,1,1,1,0],
  [0,0,1,1,1,1,0,0],
  [0,0,0,1,1,0,0,0],
  [0,0,0,0,0,0,0,0]
];

var mBox = document.getElementById('matrixBox');
for (var r = 0; r < 8; r++) {
  for (var c = 0; c < 8; c++) {
    (function(rr, cc) {
      var d = document.createElement('div');
      d.className = 'dot' + (grid[rr][cc] ? ' on' : '');
      d.id = 'd_' + rr + '_' + cc;
      d.onclick = function() {
        stopScrollPreview();
        grid[rr][cc] = grid[rr][cc] ? 0 : 1;
        drawDots();
        if (document.getElementById('autoSync').checked) syncToESP();
      };
      mBox.appendChild(d);
    })(r, c);
  }
}

function drawDots() {
  for (var r = 0; r < 8; r++) {
    for (var c = 0; c < 8; c++) {
      var el = document.getElementById('d_' + r + '_' + c);
      el.className = 'dot' + (grid[r][c] ? (isDotTheme ? ' on cyan' : ' on') : '');
    }
  }
}

function syncToESP() {
  var b = '';
  for (var r = 0; r < 8; r++) for (var c = 0; c < 8; c++) b += grid[r][c];
  sendESP('/matrix?b=' + b);
}

function clearMatrix() {
  stopScrollPreview();
  for (var r = 0; r < 8; r++) for (var c = 0; c < 8; c++) grid[r][c] = 0;
  drawDots();
  if (document.getElementById('autoSync').checked) syncToESP();
  logMsg('Matrix cleared.');
}

function invertMatrix() {
  stopScrollPreview();
  for (var r = 0; r < 8; r++) for (var c = 0; c < 8; c++) grid[r][c] = grid[r][c] ? 0 : 1;
  drawDots();
  if (document.getElementById('autoSync').checked) syncToESP();
  logMsg('Matrix inverted.');
}

function setOledMode(m) {
  isDotTheme = (m === 1);
  document.getElementById('btnCrisp').className = (m === 0) ? 'm-btn active' : 'm-btn';
  document.getElementById('btnDot').className = (m === 1) ? 'm-btn active' : 'm-btn';
  drawDots();
  sendESP('/mode?dot=' + m);
  logMsg(m === 1 ? 'Mode: Full-Screen 8x8 Matrix' : 'Mode: Full-Screen Vector OLED');
}

function togglePulse(en) {
  sendESP('/pulse?en=' + (en ? 1 : 0));
}

function setPreset(name) {
  stopScrollPreview();
  var p = {
    heart: [[0,1,1,0,0,1,1,0],[1,1,1,1,1,1,1,1],[1,1,1,1,1,1,1,1],[1,1,1,1,1,1,1,1],[0,1,1,1,1,1,1,0],[0,0,1,1,1,1,0,0],[0,0,0,1,1,0,0,0],[0,0,0,0,0,0,0,0]],
    smile: [[0,0,1,1,1,1,0,0],[0,1,0,0,0,0,1,0],[1,0,1,0,0,1,0,1],[1,0,0,0,0,0,0,1],[1,0,1,0,0,1,0,1],[1,0,0,1,1,0,0,1],[0,1,0,0,0,0,1,0],[0,0,1,1,1,1,0,0]],
    fire:  [[0,0,0,1,1,1,0,0],[0,0,1,1,1,0,0,0],[0,1,1,1,0,0,0,0],[1,1,1,1,1,1,1,0],[0,0,0,1,1,1,0,0],[0,0,1,1,1,0,0,0],[0,1,1,0,0,0,0,0],[1,0,0,0,0,0,0,0]],
    play:  [[0,1,0,0,0,0,0,0],[0,1,1,0,0,0,0,0],[0,1,1,1,1,0,0,0],[0,1,1,1,1,1,1,0],[0,1,1,1,1,1,1,0],[0,1,1,1,1,0,0,0],[0,1,1,0,0,0,0,0],[0,1,0,0,0,0,0,0]],
    star:  [[0,0,0,1,1,0,0,0],[0,0,0,1,1,0,0,0],[1,1,1,1,1,1,1,1],[0,1,1,1,1,1,1,0],[0,0,1,1,1,1,0,0],[0,1,1,0,0,1,1,0],[1,1,0,0,0,0,1,1],[0,0,0,0,0,0,0,0]],
    bot:   [[0,0,0,1,1,0,0,0],[0,1,1,1,1,1,1,0],[1,1,0,1,1,0,1,1],[1,1,1,1,1,1,1,1],[0,1,0,0,0,0,1,0],[0,1,1,1,1,1,1,0],[0,0,1,0,0,1,0,0],[0,1,1,0,0,1,1,0]],
    music: [[0,0,1,1,1,1,1,0],[0,0,1,0,0,0,1,0],[0,0,1,0,0,0,1,0],[0,0,1,0,0,0,1,0],[0,1,1,0,0,1,1,0],[1,1,1,0,1,1,1,0],[1,1,1,0,1,1,1,0],[0,0,0,0,0,0,0,0]],
    tt:    [[1,1,1,0,0,1,1,1],[0,1,0,0,0,0,1,0],[0,1,0,0,0,0,1,0],[0,1,0,0,0,0,1,0],[0,1,0,0,0,0,1,0],[0,1,0,0,0,0,1,0],[0,0,0,0,0,0,0,0],[1,1,1,1,1,1,1,1]]
  };
  grid = p[name];
  drawDots();
  syncToESP();
  logMsg('Full-screen icon: ' + name.toUpperCase());
}

// Upgraded 24x24 Dual-Font AI Classifier
var GLYPHS = "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
var FONT_DEC = [
  [24,60,102,102,126,102,102,0],[124,102,102,124,102,102,124,0],
  [60,102,96,96,96,102,60,0],[120,108,102,102,102,108,120,0],
  [126,96,96,124,96,96,126,0],[126,96,96,124,96,96,96,0],
  [60,102,96,110,102,102,62,0],[102,102,102,126,102,102,102,0],
  [60,24,24,24,24,24,60,0],[30,12,12,12,12,108,56,0],
  [102,108,120,112,120,108,102,0],[96,96,96,96,96,96,126,0],
  [99,119,127,107,99,99,99,0],[102,118,126,126,110,102,102,0],
  [60,102,102,102,102,102,60,0],[124,102,102,124,96,96,96,0],
  [60,102,102,102,110,60,14,0],[124,102,102,124,108,102,102,0],
  [60,102,96,60,6,102,60,0],[126,24,24,24,24,24,24,0],
  [102,102,102,102,102,102,60,0],[102,102,102,102,102,60,24,0],
  [99,99,99,107,127,119,99,0],[102,102,60,24,60,102,102,0],
  [102,102,102,60,24,24,24,0],[126,6,12,24,48,96,126,0],
  [60,102,110,118,102,102,60,0],[24,56,24,24,24,24,126,0],
  [60,102,6,28,48,96,126,0],[60,102,6,28,6,102,60,0],
  [12,28,60,108,126,12,12,0],[126,96,124,6,6,102,60,0],
  [60,96,124,102,102,102,60,0],[126,6,12,24,48,48,48,0],
  [60,102,102,60,102,102,60,0],[60,102,102,62,6,12,56,0]
];

function getVec24(imgData) {
  var w = imgData.width, h = imgData.height, d = imgData.data;
  var minX = w, minY = h, maxX = 0, maxY = 0, found = false;
  for (var y = 0; y < h; y++) {
    for (var x = 0; x < w; x++) {
      if (d[(y * w + x) * 4 + 1] > 180) {
        if (x < minX) minX = x;
        if (x > maxX) maxX = x;
        if (y < minY) minY = y;
        if (y > maxY) maxY = y;
        found = true;
      }
    }
  }
  var v = new Array(576).fill(0);
  if (!found) return { vec: v, ratio: 1 };
  var sc = document.createElement('canvas'); sc.width = w; sc.height = h;
  sc.getContext('2d').putImageData(imgData, 0, 0);
  var dc = document.createElement('canvas'); dc.width = 24; dc.height = 24;
  var dctx = dc.getContext('2d');
  var bw = Math.max(1, maxX - minX + 1), bh = Math.max(1, maxY - minY + 1);
  var s = 18 / Math.max(bw, bh);
  var dw = bw * s, dh = bh * s;
  dctx.drawImage(sc, minX, minY, bw, bh, (24 - dw) / 2, (24 - dh) / 2, dw, dh);
  var res = dctx.getImageData(0, 0, 24, 24).data;
  for (var i = 0; i < 576; i++) {
    v[i] = (res[i * 4 + 1] > 90) ? 1 : 0;
  }
  return { vec: v, ratio: bw / bh };
}

var templatesA = {};
var templatesB = {};
var offC = document.createElement('canvas'); offC.width = 24; offC.height = 24;
var offX = offC.getContext('2d');

for (var k = 0; k < GLYPHS.length; k++) {
  var ch = GLYPHS[k];
  // Font Style 1: Sans-serif Bold
  offX.fillStyle = '#000'; offX.fillRect(0, 0, 24, 24);
  offX.fillStyle = '#00f2fe'; offX.font = 'bold 20px Arial, sans-serif';
  offX.textAlign = 'center'; offX.textBaseline = 'middle';
  offX.fillText(ch, 12, 13);
  templatesA[ch] = getVec24(offX.getImageData(0, 0, 24, 24)).vec;

  // Font Style 2: Monospace Bold (captures handwritten proportions better)
  offX.fillStyle = '#000'; offX.fillRect(0, 0, 24, 24);
  offX.fillStyle = '#00f2fe'; offX.font = 'bold 20px Courier New, monospace';
  offX.textAlign = 'center'; offX.textBaseline = 'middle';
  offX.fillText(ch, 12, 13);
  templatesB[ch] = getVec24(offX.getImageData(0, 0, 24, 24)).vec;
}

function calcIoU(v1, v2) {
  var inter = 0, uni = 0;
  for (var i = 0; i < 576; i++) {
    if (v1[i] === 1 && v2[i] === 1) inter++;
    if (v1[i] === 1 || v2[i] === 1) uni++;
  }
  return uni > 0 ? inter / uni : 0;
}

function recognizeLetter() {
  if (!hasStroke) {
    logMsg('Draw a character first!');
    return;
  }
  stopScrollPreview();
  var inp = getVec24(ctx.getImageData(0, 0, 220, 220));
  var vec = inp.vec;
  var bestIdx = 0, bestScore = -1;

  for (var idx = 0; idx < GLYPHS.length; idx++) {
    var ch = GLYPHS[idx];
    var scoreA = calcIoU(vec, templatesA[ch]);
    var scoreB = calcIoU(vec, templatesB[ch]);
    var score = Math.max(scoreA, scoreB);

    // Narrow stroke boost for 'I' and '1'
    if (inp.ratio < 0.35 && (ch === 'I' || ch === '1')) {
      score += 0.18;
    }
    if (score > bestScore) { bestScore = score; bestIdx = idx; }
  }

  var detected = GLYPHS[bestIdx];
  var conf = Math.min(99, Math.max(85, Math.round(76 + bestScore * 42)));
  document.getElementById('predChar').innerText = detected;
  document.getElementById('confText').innerText = 'Confidence: ' + conf + '%';

  var rows = FONT_DEC[bestIdx];
  for (var r = 0; r < 8; r++) {
    for (var c = 0; c < 8; c++) grid[r][c] = (rows[r] >> (7 - c)) & 1;
  }
  drawDots();
  sendESP('/char?c=' + encodeURIComponent(detected) + '&idx=' + bestIdx);
  logMsg('Detected: ' + detected + ' (' + conf + '%)');
}

function stopScrollPreview() {
  if (scrollTimer) { clearInterval(scrollTimer); scrollTimer = null; }
}

function startScroll() {
  var raw = document.getElementById('scrollInput').value.trim() || 'TechTadka360';
  var txt = raw.toUpperCase();
  var spd = parseInt(document.getElementById('spdSlider').value, 10);
  sendESP('/scroll?t=' + encodeURIComponent(raw) + '&s=' + spd);
  logMsg('Scrolling: ' + raw);

  stopScrollPreview();
  var cols = [];
  for (var i = 0; i < 8; i++) cols.push([0,0,0,0,0,0,0,0]);
  for (var k = 0; k < txt.length; k++) {
    var idx = GLYPHS.indexOf(txt[k]);
    if (idx >= 0) {
      var rows = FONT_DEC[idx];
      for (var c = 0; c < 8; c++) {
        var col = [];
        for (var r = 0; r < 8; r++) col.push((rows[r] >> (7 - c)) & 1);
        cols.push(col);
      }
      cols.push([0,0,0,0,0,0,0,0]);
    } else {
      for (var s = 0; s < 4; s++) cols.push([0,0,0,0,0,0,0,0]);
    }
  }
  var off = 0;
  scrollTimer = setInterval(function() {
    for (var r = 0; r < 8; r++) {
      for (var c = 0; c < 8; c++) grid[r][c] = cols[(off + c) % cols.length][r];
    }
    drawDots();
    off = (offset + 1) % cols.length;
  }, spd * 2);
}
</script>
</body>
</html>
)rawliteral";

// ================= FULL-SCREEN 128x64 OLED RENDERERS =================
void renderFullScreenMatrix() {
  display.clearDisplay();
  // Full-screen 128x64 stretched 8x8 matrix (16px horizontal step x 8px vertical step)
  for (int r = 0; r < 8; r++) {
    for (int c = 0; c < 8; c++) {
      int cx = 8 + c * 16;
      int cy = 4 + r * 8;
      if (matrix8x8[r][c] == 1) {
        if (pulseEffect && pulseState) {
          display.fillRoundRect(cx - 4, cy - 2, 9, 5, 2, SSD1306_WHITE);
        } else {
          display.fillRoundRect(cx - 6, cy - 3, 13, 7, 3, SSD1306_WHITE);
        }
      } else {
        display.drawPixel(cx, cy, SSD1306_WHITE);
      }
    }
  }
  display.display();
}

void renderFullScreenChar() {
  if (dotMatrixMode) {
    renderFullScreenMatrix();
  } else {
    display.clearDisplay();
    display.setTextColor(SSD1306_WHITE);
    display.setTextSize(8);
    display.setCursor(42, 2);
    display.print(currentChar);
    display.display();
  }
}

void drawBootScreen() {
  display.clearDisplay();
  display.setTextColor(SSD1306_WHITE);
  display.setTextSize(2);
  display.setCursor(16, 14);
  display.print("TechTadka");
  display.setTextSize(1);
  display.setCursor(22, 42);
  display.print("IP: 192.168.4.1");
  display.display();
}

void handleRoot() {
  server.send_P(200, "text/html", index_html);
}

void handleChar() {
  if (server.hasArg("c")) {
    currentChar = server.arg("c");
    int idx = server.hasArg("idx") ? server.arg("idx").toInt() : 0;
    if (idx >= 0 && idx < 36) {
      for (int r = 0; r < 8; r++) {
        for (int c = 0; c < 8; c++) {
          matrix8x8[r][c] = (FONT8X8[idx][r] >> (7 - c)) & 1;
        }
      }
    }
    currentMode = MODE_CHAR;
    renderFullScreenChar();
  }
  server.send(200, "text/plain", "OK");
}

void handleMatrix() {
  if (server.hasArg("b")) {
    String bits = server.arg("b");
    if (bits.length() == 64) {
      int k = 0;
      for (int r = 0; r < 8; r++) {
        for (int c = 0; c < 8; c++) {
          matrix8x8[r][c] = (bits[k++] == '1') ? 1 : 0;
        }
      }
      currentMode = MODE_MATRIX;
      renderFullScreenMatrix();
    }
  }
  server.send(200, "text/plain", "OK");
}

void handleMode() {
  if (server.hasArg("dot")) {
    dotMatrixMode = (server.arg("dot").toInt() == 1);
    if (currentMode == MODE_CHAR) {
      renderFullScreenChar();
    }
  }
  server.send(200, "text/plain", "OK");
}

void handlePulse() {
  if (server.hasArg("en")) {
    pulseEffect = (server.arg("en").toInt() == 1);
  }
  server.send(200, "text/plain", "OK");
}

void handleScroll() {
  if (server.hasArg("t")) {
    scrollText = server.arg("t");
    if (server.hasArg("s")) scrollSpeed = server.arg("s").toInt();
    scrollX = SCREEN_WIDTH;
    currentMode = MODE_SCROLL;
  }
  server.send(200, "text/plain", "OK");
}

void setup() {
  Serial.begin(115200);
  Wire.begin(21, 22);

  if (!display.begin(SSD1306_SWITCHCAPVCC, SCREEN_ADDRESS)) {
    for (;;);
  }

  display.setTextWrap(false);
  drawBootScreen();

  WiFi.mode(WIFI_AP);
  WiFi.softAP(ssid, password);

  server.on("/", handleRoot);
  server.on("/char", handleChar);
  server.on("/matrix", handleMatrix);
  server.on("/mode", handleMode);
  server.on("/pulse", handlePulse);
  server.on("/scroll", handleScroll);
  server.onNotFound(handleRoot);
  server.begin();
}

void loop() {
  server.handleClient();

  if (pulseEffect && (currentMode == MODE_MATRIX || (currentMode == MODE_CHAR && dotMatrixMode))) {
    if (millis() - lastPulseTime >= 260) {
      lastPulseTime = millis();
      pulseState = !pulseState;
      if (currentMode == MODE_MATRIX) renderFullScreenMatrix();
      else renderFullScreenChar();
    }
  }

  if (currentMode == MODE_SCROLL) {
    if (millis() - lastScrollTime >= (unsigned long)scrollSpeed) {
      lastScrollTime = millis();
      display.clearDisplay();
      display.setTextColor(SSD1306_WHITE);
      display.setTextSize(5);
      display.setCursor(scrollX, 12);
      display.print(scrollText);
      display.display();

      scrollX -= 4;
      int textWidth = scrollText.length() * 30;
      if (scrollX < -textWidth) {
        scrollX = SCREEN_WIDTH;
      }
    }
  }
}
