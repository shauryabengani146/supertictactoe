<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Ultimate Tic-Tac-Toe</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;700;800&family=JetBrains+Mono:wght@400;700&display=swap" rel="stylesheet"/>
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}

:root{
  --bg:#080c10;
  --surface:#0e1420;
  --surface2:#141b28;
  --border:#1e2a3d;
  --x:#00d4ff;
  --x-dim:rgba(0,212,255,0.12);
  --x-glow:rgba(0,212,255,0.35);
  --o:#ff6b35;
  --o-dim:rgba(255,107,53,0.12);
  --o-glow:rgba(255,107,53,0.35);
  --active:#ffd60a;
  --active-dim:rgba(255,214,10,0.08);
  --text:#e8edf5;
  --muted:#4a5568;
  --won-x:rgba(0,212,255,0.15);
  --won-o:rgba(255,107,53,0.15);
  --cell:52px;
  --gap:4px;
  --board-gap:10px;
}

body{
  background:var(--bg);
  color:var(--text);
  font-family:'Syne',sans-serif;
  min-height:100vh;
  display:flex;
  flex-direction:column;
  align-items:center;
  justify-content:center;
  padding:1rem;
  overflow-x:hidden;
  position:relative;
}

/* Animated grid bg */
body::before{
  content:'';
  position:fixed;inset:0;
  background-image:
    linear-gradient(rgba(0,212,255,0.03) 1px,transparent 1px),
    linear-gradient(90deg,rgba(0,212,255,0.03) 1px,transparent 1px);
  background-size:40px 40px;
  pointer-events:none;
  z-index:0;
}

/* Glow orbs */
.orb{
  position:fixed;border-radius:50%;filter:blur(80px);pointer-events:none;z-index:0;
  animation:orb-float 8s ease-in-out infinite;
}
.orb1{width:400px;height:400px;background:rgba(0,212,255,0.06);top:-100px;left:-100px;}
.orb2{width:350px;height:350px;background:rgba(255,107,53,0.06);bottom:-100px;right:-100px;animation-delay:-4s;}
@keyframes orb-float{
  0%,100%{transform:translate(0,0);}
  50%{transform:translate(30px,20px);}
}

.game-wrap{position:relative;z-index:1;width:100%;max-width:700px;display:flex;flex-direction:column;align-items:center;gap:1.25rem;}

/* Header */
header{text-align:center;}
.title{
  font-size:clamp(1.6rem,4vw,2.4rem);
  font-weight:800;
  letter-spacing:-0.02em;
  background:linear-gradient(135deg,var(--x) 0%,#ffffff 50%,var(--o) 100%);
  -webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;
}
.subtitle{font-family:'JetBrains Mono',monospace;font-size:11px;color:var(--muted);letter-spacing:0.15em;margin-top:4px;}

/* Status bar */
.status-bar{
  display:flex;align-items:center;justify-content:space-between;
  width:100%;background:var(--surface);
  border:1px solid var(--border);border-radius:16px;
  padding:12px 20px;gap:12px;
}
.player-chip{
  display:flex;align-items:center;gap:10px;padding:8px 16px;
  border-radius:10px;border:1.5px solid transparent;
  transition:all 0.3s;flex:1;justify-content:center;
}
.player-chip.active-x{
  border-color:var(--x);background:var(--x-dim);
  box-shadow:0 0 20px var(--x-glow);
}
.player-chip.active-o{
  border-color:var(--o);background:var(--o-dim);
  box-shadow:0 0 20px var(--o-glow);
}
.chip-sym{font-size:1.4rem;font-weight:800;font-family:'JetBrains Mono',monospace;}
.chip-sym.x{color:var(--x);}
.chip-sym.o{color:var(--o);}
.chip-label{font-size:12px;font-weight:700;letter-spacing:0.08em;}
.vs-divider{font-size:11px;color:var(--muted);font-family:'JetBrains Mono',monospace;flex-shrink:0;}
.score-box{display:flex;flex-direction:column;align-items:center;gap:2px;}
.score-num{font-size:1.3rem;font-weight:800;font-family:'JetBrains Mono',monospace;}
.score-num.x{color:var(--x);}
.score-num.o{color:var(--o);}
.score-label{font-size:9px;color:var(--muted);letter-spacing:0.1em;}

/* Info banner */
.info-banner{
  font-family:'JetBrains Mono',monospace;font-size:12px;
  color:var(--active);text-align:center;
  background:rgba(255,214,10,0.07);border:1px solid rgba(255,214,10,0.2);
  border-radius:8px;padding:8px 16px;width:100%;
  min-height:36px;display:flex;align-items:center;justify-content:center;
  transition:opacity 0.3s;
}

/* Meta board (outer 3×3) */
.meta-board{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:var(--board-gap);
  padding:14px;
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:20px;
  width:100%;
  position:relative;
}

/* Lines on meta board */
.meta-board::before,.meta-board::after{
  content:'';position:absolute;background:var(--border);border-radius:2px;pointer-events:none;
}
.meta-board::before{width:2px;height:calc(100% - 28px);top:14px;left:calc(33.333% + var(--board-gap)/2 * 0.66);transform:translateX(-50%);}

/* Small board container */
.small-board{
  display:grid;
  grid-template-columns:repeat(3,var(--cell));
  grid-template-rows:repeat(3,var(--cell));
  gap:var(--gap);
  padding:8px;
  border-radius:12px;
  border:2px solid var(--border);
  background:var(--surface2);
  transition:border-color 0.25s,background 0.25s,box-shadow 0.25s;
  position:relative;
  cursor:default;
}
.small-board.active{
  border-color:var(--active);
  background:var(--active-dim);
  box-shadow:0 0 24px rgba(255,214,10,0.15);
}
.small-board.won-x{
  border-color:var(--x);
  background:var(--won-x);
  box-shadow:0 0 20px var(--x-glow);
}
.small-board.won-o{
  border-color:var(--o);
  background:var(--won-o);
  box-shadow:0 0 20px var(--o-glow);
}
.small-board.drawn{
  border-color:var(--muted);
  opacity:0.5;
}

/* Won overlay on small board */
.board-won-overlay{
  position:absolute;inset:0;border-radius:10px;
  display:none;align-items:center;justify-content:center;
  font-size:3rem;font-weight:800;font-family:'JetBrains Mono',monospace;
  pointer-events:none;z-index:2;
}
.small-board.won-x .board-won-overlay,
.small-board.won-o .board-won-overlay,
.small-board.drawn .board-won-overlay{display:flex;}
.board-won-overlay.sym-x{color:var(--x);text-shadow:0 0 20px var(--x);}
.board-won-overlay.sym-o{color:var(--o);text-shadow:0 0 20px var(--o);}
.board-won-overlay.sym-draw{color:var(--muted);font-size:1.5rem;}

/* Cells */
.cell{
  width:var(--cell);height:var(--cell);
  border-radius:8px;
  border:1px solid var(--border);
  background:transparent;
  display:flex;align-items:center;justify-content:center;
  font-size:1.3rem;font-weight:800;
  font-family:'JetBrains Mono',monospace;
  cursor:pointer;
  transition:background 0.15s,border-color 0.15s,transform 0.1s,box-shadow 0.15s;
  position:relative;
  user-select:none;
}
.cell:hover:not(.taken):not(.disabled){
  background:rgba(255,255,255,0.05);
  border-color:rgba(255,255,255,0.2);
  transform:scale(1.05);
}
.cell.taken{cursor:default;}
.cell.disabled{cursor:not-allowed;opacity:0.35;}
.cell.x-cell{
  color:var(--x);
  border-color:rgba(0,212,255,0.3);
  background:var(--x-dim);
  text-shadow:0 0 12px var(--x);
}
.cell.o-cell{
  color:var(--o);
  border-color:rgba(255,107,53,0.3);
  background:var(--o-dim);
  text-shadow:0 0 12px var(--o);
}
.cell.win-cell{
  animation:win-pulse 1.2s ease-in-out infinite;
}
@keyframes win-pulse{
  0%,100%{box-shadow:none;}
  50%{box-shadow:0 0 16px currentColor;}
}
.cell.just-played{animation:pop-in 0.25s cubic-bezier(0.34,1.56,0.64,1);}
@keyframes pop-in{
  from{transform:scale(0.4);opacity:0.3;}
  to{transform:scale(1);opacity:1;}
}

/* Win line on small board */
.win-line{
  position:absolute;background:currentColor;border-radius:3px;
  transform-origin:center;pointer-events:none;z-index:3;
  animation:line-draw 0.35s ease forwards;
  opacity:0.7;
}
@keyframes line-draw{from{transform:scaleX(0) scaleY(0);}to{transform:scaleX(1) scaleY(1);}}

/* Controls */
.controls{display:flex;gap:10px;flex-wrap:wrap;justify-content:center;}
.btn{
  font-family:'Syne',sans-serif;font-size:13px;font-weight:700;
  padding:10px 22px;border-radius:10px;border:1.5px solid var(--border);
  background:var(--surface);color:var(--text);cursor:pointer;
  letter-spacing:0.05em;transition:all 0.2s;
}
.btn:hover{background:var(--surface2);border-color:rgba(255,255,255,0.2);}
.btn.primary{border-color:var(--x);color:var(--x);background:var(--x-dim);}
.btn.primary:hover{box-shadow:0 0 16px var(--x-glow);}

/* Modal */
.modal-bg{
  position:fixed;inset:0;background:rgba(0,0,0,0.75);backdrop-filter:blur(6px);
  display:flex;align-items:center;justify-content:center;z-index:100;
  opacity:0;pointer-events:none;transition:opacity 0.3s;
}
.modal-bg.open{opacity:1;pointer-events:all;}
.modal{
  background:var(--surface);border:1px solid var(--border);border-radius:24px;
  padding:2.5rem 3rem;text-align:center;max-width:360px;width:90%;
  transform:translateY(20px) scale(0.96);transition:transform 0.3s cubic-bezier(0.34,1.56,0.64,1);
}
.modal-bg.open .modal{transform:translateY(0) scale(1);}
.modal-icon{font-size:3.5rem;margin-bottom:1rem;display:block;}
.modal-title{font-size:1.8rem;font-weight:800;margin-bottom:0.5rem;}
.modal-title.x{color:var(--x);text-shadow:0 0 20px var(--x-glow);}
.modal-title.o{color:var(--o);text-shadow:0 0 20px var(--o-glow);}
.modal-title.draw{color:var(--muted);}
.modal-sub{font-size:13px;color:var(--muted);margin-bottom:1.75rem;line-height:1.6;}
.modal-btns{display:flex;gap:10px;justify-content:center;}

/* Rules panel */
.rules-toggle{
  font-family:'JetBrains Mono',monospace;font-size:11px;color:var(--muted);
  background:none;border:none;cursor:pointer;letter-spacing:0.1em;
  text-decoration:underline;text-underline-offset:3px;transition:color 0.2s;
}
.rules-toggle:hover{color:var(--text);}
.rules-panel{
  display:none;background:var(--surface);border:1px solid var(--border);
  border-radius:14px;padding:1.25rem 1.5rem;width:100%;
}
.rules-panel.open{display:block;}
.rules-panel h3{font-size:13px;font-weight:700;margin-bottom:0.75rem;color:var(--active);letter-spacing:0.05em;}
.rules-panel ol{padding-left:1.25rem;display:flex;flex-direction:column;gap:6px;}
.rules-panel li{font-size:12px;color:var(--muted);line-height:1.6;font-family:'JetBrains Mono',monospace;}
.rules-panel li span{color:var(--text);}

/* Responsive */
@media(max-width:520px){
  :root{--cell:38px;--gap:3px;--board-gap:6px;}
  .meta-board{padding:8px;}
  .small-board{padding:5px;}
}
@media(max-width:380px){
  :root{--cell:30px;--gap:2px;--board-gap:5px;}
  .cell{font-size:1rem;}
}
</style>
</head>
<body>

<div class="orb orb1"></div>
<div class="orb orb2"></div>

<div class="game-wrap">

  <header>
    <div class="title">Ultimate Tic-Tac-Toe</div>
    <div class="subtitle">// SUPER TIC-TAC-TOE &nbsp;·&nbsp; 9 BOARDS IN 1</div>
  </header>

  <!-- Status bar -->
  <div class="status-bar">
    <div class="player-chip" id="chip-x">
      <span class="chip-sym x">X</span>
      <span class="chip-label">PLAYER X</span>
    </div>
    <div style="display:flex;flex-direction:column;align-items:center;gap:4px;">
      <div style="display:flex;gap:16px;align-items:center;">
        <div class="score-box">
          <span class="score-num x" id="score-x">0</span>
          <span class="score-label">WINS</span>
        </div>
        <div class="vs-divider">VS</div>
        <div class="score-box">
          <span class="score-num o" id="score-o">0</span>
          <span class="score-label">WINS</span>
        </div>
      </div>
    </div>
    <div class="player-chip" id="chip-o">
      <span class="chip-sym o">O</span>
      <span class="chip-label">PLAYER O</span>
    </div>
  </div>

  <!-- Info banner -->
  <div class="info-banner" id="info-banner">X goes first — play anywhere!</div>

  <!-- Main board -->
  <div class="meta-board" id="meta-board"></div>

  <!-- Controls -->
  <div class="controls">
    <button class="btn primary" onclick="resetGame()">New Game</button>
    <button class="btn" onclick="toggleRules()">How to Play</button>
  </div>

  <!-- Rules panel -->
  <div class="rules-panel" id="rules-panel">
    <h3>RULES</h3>
    <ol>
      <li><span>The board</span> is a 3×3 grid of small tic-tac-toe boards.</li>
      <li><span>First move:</span> X plays in any cell of any small board.</li>
      <li><span>Routing:</span> Where you play in a small board determines which small board your opponent must play in next. E.g. play in top-right cell → opponent must play in the top-right small board.</li>
      <li><span>Full board:</span> If you're sent to a board already won or full, you may play in any open board.</li>
      <li><span>Winning a small board</span> follows normal tic-tac-toe (3 in a row).</li>
      <li><span>Winning the game:</span> Win 3 small boards in a row on the outer grid.</li>
      <li><span>Draw:</span> If all boards are decided with no winner, the game is a draw.</li>
    </ol>
  </div>

</div>

<!-- Win modal -->
<div class="modal-bg" id="modal-bg">
  <div class="modal">
    <span class="modal-icon" id="modal-icon">🏆</span>
    <div class="modal-title" id="modal-title">Player X Wins!</div>
    <div class="modal-sub" id="modal-sub">Three small boards in a row. Legendary.</div>
    <div class="modal-btns">
      <button class="btn primary" onclick="resetGame()">Play Again</button>
      <button class="btn" onclick="closeModal()">Close</button>
    </div>
  </div>
</div>

<script>
// ── Game State ─────────────────────────────────────────────────────────
let cells       = [];  // [boardIdx][cellIdx] = null | 'X' | 'O'
let boardWinner = [];  // [boardIdx] = null | 'X' | 'O' | 'D'
let metaWinner  = null;
let currentPlayer = 'X';
let activeBoard   = -1; // -1 = any board
let scores        = {X:0, O:0};
let gameOver      = false;

const WINS = [[0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]];

function initState(){
  cells       = Array.from({length:9},()=>Array(9).fill(null));
  boardWinner = Array(9).fill(null);
  metaWinner  = null;
  currentPlayer = 'X';
  activeBoard   = -1;
  gameOver      = false;
}

// ── DOM Build ──────────────────────────────────────────────────────────
function buildBoard(){
  const meta = document.getElementById('meta-board');
  meta.innerHTML = '';
  for(let b=0;b<9;b++){
    const sb = document.createElement('div');
    sb.className='small-board';
    sb.id='board-'+b;

    const overlay = document.createElement('div');
    overlay.className='board-won-overlay';
    overlay.id='overlay-'+b;
    sb.appendChild(overlay);

    for(let c=0;c<9;c++){
      const cell = document.createElement('div');
      cell.className='cell';
      cell.id='cell-'+b+'-'+c;
      cell.dataset.board=b;
      cell.dataset.cell=c;
      cell.addEventListener('click',onCellClick);
      sb.appendChild(cell);
    }
    meta.appendChild(sb);
  }
}

// ── Render ─────────────────────────────────────────────────────────────
function render(){
  // Cells
  for(let b=0;b<9;b++){
    for(let c=0;c<9;c++){
      const el = document.getElementById('cell-'+b+'-'+c);
      const val = cells[b][c];
      el.className='cell';
      el.textContent='';
      if(val){
        el.textContent = val;
        el.classList.add('taken', val==='X'?'x-cell':'o-cell');
      } else if(gameOver || boardWinner[b]){
        el.classList.add('disabled');
      } else {
        const bActive = (activeBoard===-1||activeBoard===b);
        if(!bActive) el.classList.add('disabled');
      }
    }
    // Board state
    const sb = document.getElementById('board-'+b);
    const ov = document.getElementById('overlay-'+b);
    sb.className='small-board';
    ov.className='board-won-overlay';
    ov.textContent='';

    if(boardWinner[b]==='X'){
      sb.classList.add('won-x');
      ov.classList.add('sym-x');
      ov.textContent='X';
    } else if(boardWinner[b]==='O'){
      sb.classList.add('won-o');
      ov.classList.add('sym-o');
      ov.textContent='O';
    } else if(boardWinner[b]==='D'){
      sb.classList.add('drawn');
      ov.classList.add('sym-draw');
      ov.textContent='—';
    } else if(!gameOver){
      if(activeBoard===-1) sb.classList.add('active');
      else if(activeBoard===b) sb.classList.add('active');
    }
  }

  // Highlight winning cells on small boards
  for(let b=0;b<9;b++){
    if(boardWinner[b] && boardWinner[b]!=='D'){
      const line = getWinLine(cells[b]);
      if(line){
        line.forEach(ci=>{
          const el=document.getElementById('cell-'+b+'-'+ci);
          el.classList.add('win-cell');
        });
      }
    }
  }

  // Player chips
  const cx=document.getElementById('chip-x');
  const co=document.getElementById('chip-o');
  cx.className='player-chip'+(currentPlayer==='X'&&!gameOver?' active-x':'');
  co.className='player-chip'+(currentPlayer==='O'&&!gameOver?' active-o':'');

  // Info banner
  const banner = document.getElementById('info-banner');
  if(!gameOver){
    if(activeBoard===-1){
      banner.textContent = currentPlayer+"'s turn — play in any highlighted board";
    } else {
      banner.textContent = currentPlayer+"'s turn — must play in board #"+(activeBoard+1);
    }
  }
}

// ── Click Handler ──────────────────────────────────────────────────────
function onCellClick(e){
  if(gameOver) return;
  const b = parseInt(e.target.dataset.board);
  const c = parseInt(e.target.dataset.cell);

  // Validate
  if(cells[b][c]) return;
  if(boardWinner[b]) return;
  if(activeBoard!==-1 && activeBoard!==b) return;

  // Play
  cells[b][c] = currentPlayer;

  // Animate
  const el = document.getElementById('cell-'+b+'-'+c);
  el.classList.add('just-played');
  setTimeout(()=>el.classList.remove('just-played'),300);

  // Check small board win
  const bw = checkWinner(cells[b]);
  if(bw){
    boardWinner[b] = bw;
    drawWinLine(b, getWinLine(cells[b]), bw);
  } else if(cells[b].every(v=>v)){
    boardWinner[b] = 'D';
  }

  // Check meta win
  const mw = checkWinner(boardWinner.map(w=>w==='D'?null:w));
  if(mw){
    metaWinner = mw;
    gameOver = true;
    scores[mw]++;
    updateScores();
    render();
    showModal(mw);
    return;
  }

  // Check draw
  if(boardWinner.every(w=>w)){
    gameOver = true;
    render();
    showModal('D');
    return;
  }

  // Determine next active board
  const next = c; // cell position = next board index
  if(boardWinner[next]){
    activeBoard = -1; // that board is done, play anywhere
  } else {
    activeBoard = next;
  }

  // Switch player
  currentPlayer = currentPlayer==='X'?'O':'X';
  render();
}

// ── Game Logic ─────────────────────────────────────────────────────────
function checkWinner(board){
  for(const [a,b,c] of WINS){
    if(board[a]&&board[a]===board[b]&&board[a]===board[c]) return board[a];
  }
  return null;
}

function getWinLine(board){
  for(const line of WINS){
    const [a,b,c]=line;
    if(board[a]&&board[a]===board[b]&&board[a]===board[c]) return line;
  }
  return null;
}

// ── Win line drawing on small board ──────────────────────────────────
function drawWinLine(boardIdx, line, winner){
  if(!line) return;
  const sb = document.getElementById('board-'+boardIdx);
  const [a,b,c]=line;

  // Get cell elements
  const cells_ = sb.querySelectorAll('.cell');
  const elA = cells_[a], elC = cells_[c];

  // We'll draw after render updates DOM
  requestAnimationFrame(()=>{
    const sbRect = sb.getBoundingClientRect();
    const rA = elA.getBoundingClientRect();
    const rC = elC.getBoundingClientRect();

    const x1 = rA.left+rA.width/2 - sbRect.left;
    const y1 = rA.top+rA.height/2 - sbRect.top;
    const x2 = rC.left+rC.width/2 - sbRect.left;
    const y2 = rC.top+rC.height/2 - sbRect.top;

    const len = Math.hypot(x2-x1, y2-y1);
    const angle = Math.atan2(y2-y1,x2-x1)*180/Math.PI;

    const lineEl = document.createElement('div');
    lineEl.className='win-line';
    lineEl.style.color = winner==='X'?'var(--x)':'var(--o)';
    lineEl.style.width  = len+'px';
    lineEl.style.height = '3px';
    lineEl.style.left   = x1+'px';
    lineEl.style.top    = y1+'px';
    lineEl.style.transform = `rotate(${angle}deg)`;
    lineEl.style.transformOrigin='0 50%';
    sb.appendChild(lineEl);
  });
}

// ── Modal ──────────────────────────────────────────────────────────────
function showModal(winner){
  const bg    = document.getElementById('modal-bg');
  const icon  = document.getElementById('modal-icon');
  const title = document.getElementById('modal-title');
  const sub   = document.getElementById('modal-sub');

  if(winner==='X'){
    icon.textContent='🏆';
    title.textContent='Player X Wins!';
    title.className='modal-title x';
    sub.textContent='Dominated the meta board. Three boards in a row. Incredible.';
  } else if(winner==='O'){
    icon.textContent='🏆';
    title.textContent='Player O Wins!';
    title.className='modal-title o';
    sub.textContent='Controlled the game masterfully. Three boards in a row!';
  } else {
    icon.textContent='🤝';
    title.textContent='It\'s a Draw!';
    title.className='modal-title draw';
    sub.textContent='Every board decided, no winner on the meta grid. Perfectly matched.';
  }

  bg.classList.add('open');
}

function closeModal(){
  document.getElementById('modal-bg').classList.remove('open');
}

// ── Scores ─────────────────────────────────────────────────────────────
function updateScores(){
  document.getElementById('score-x').textContent = scores.X;
  document.getElementById('score-o').textContent = scores.O;
}

// ── Reset ──────────────────────────────────────────────────────────────
function resetGame(){
  closeModal();
  initState();
  buildBoard();
  render();
  document.getElementById('info-banner').textContent="X goes first — play anywhere!";
}

// ── Rules toggle ───────────────────────────────────────────────────────
function toggleRules(){
  const p=document.getElementById('rules-panel');
  p.classList.toggle('open');
}

// ── Boot ───────────────────────────────────────────────────────────────
initState();
buildBoard();
render();
</script>
</body>
</html>
