#    
  
<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8" />  
  <title>Mini Flappy</title>  
  <meta name="viewport" content="width=device-width, initial-scale=1" />  
  <style>  
    html, body { height: 100%; margin: 0; background:#0e0f19; font-family: system-ui, sans-serif; color:#e8e8e8; }  
    .wrap { display:flex; flex-direction:column; align-items:center; gap:10px; padding:14px; }  
    canvas { background: linear-gradient(#5ec8ff, #9be3ff); border:2px solid #222; border-radius:8px; box-shadow: 0 8px 30px rgba(0,0,0,0.35); }  
    .hud { display:flex; gap:20px; align-items:center; }  
    .btn { background:#2a2d3a; color:#fff; border:1px solid #3b3f52; border-radius:6px; padding:6px 10px; cursor:pointer; }  
    .btn:hover { background:#3b3f52; }  
    .note { opacity:0.85; font-size:14px; }  
  </style>  
</head>  
<body>  
  <div class="wrap">  
    <h1>Mini Flappy</h1>  
    <div class="hud">  
      <div><strong>Score:</strong> <span id="score">0</span></div>  
      <button id="startBtn" class="btn">Start / Restart</button>  
      <div class="note">Press Space or Click/Tap to flap</div>  
    </div>  
    <canvas id="game" width="420" height="560" aria-label="Game canvas"></canvas>  
  </div>  
  
  <script>  
    // Basic Flappy Bird mechanics: gravity, jump, pipes, collision, score.  
  
    const canvas = document.getElementById('game');  
    const ctx = canvas.getContext('2d');  
    const startBtn = document.getElementById('startBtn');  
    const scoreEl = document.getElementById('score');  
  
    // Game constants  
    const GRAVITY = 0.45;  
    const FLAP = -8.5;  
    const PIPE_SPEED = 2.8;  
    const PIPE_GAP_MIN = 130;  
    const PIPE_GAP_MAX = 180;  
    const PIPE_WIDTH = 60;  
    const PIPE_SPACING = 170; // horizontal spacing between pipes  
  
    // State  
    let bird, pipes, score, running, frame, best = 0;  
  
    function reset() {  
      bird = {  
        x: canvas.width * 0.25,  
        y: canvas.height * 0.45,  
        vy: 0,  
        r: 16  
      };  
      pipes = [];  
      score = 0;  
      frame = 0;  
      running = true;  
      scoreEl.textContent = score;  
    }  
  
    function flap() {  
      if (!running) return;  
      bird.vy = FLAP;  
    }  
  
    function spawnPipe() {  
      const gap = randInt(PIPE_GAP_MIN, PIPE_GAP_MAX);  
      const topHeight = randInt(60, canvas.height - gap - 120);  
      const bottomY = topHeight + gap;  
  
      pipes.push({  
        x: canvas.width + 10,  
        top: { y: 0, h: topHeight },  
        bottom: { y: bottomY, h: canvas.height - bottomY },  
        passed: false  
      });  
    }  
  
    function update() {  
      if (!running) return;  
  
      frame++;  
  
      // Bird physics  
      bird.vy += GRAVITY;  
      bird.y += bird.vy;  
  
      // Pipe management  
      if (pipes.length === 0 || pipes[pipes.length - 1].x < canvas.width - PIPE_SPACING) {  
        spawnPipe();  
      }  
      pipes.forEach(p => p.x -= PIPE_SPEED);  
      pipes = pipes.filter(p => p.x + PIPE_WIDTH > -20);  
  
      // Scoring  
      pipes.forEach(p => {  
        if (!p.passed && p.x + PIPE_WIDTH < bird.x - bird.r) {  
          p.passed = true;  
          score++;  
          scoreEl.textContent = score;  
        }  
      });  
  
      // Collisions: ground/ceiling  
      if (bird.y - bird.r < 0 || bird.y + bird.r > canvas.height) {  
        gameOver();  
      }  
  
      // Collisions: pipes  
      for (const p of pipes) {  
        const inX = bird.x + bird.r > p.x && bird.x - bird.r < p.x + PIPE_WIDTH;  
        if (inX) {  
          const hitsTop = bird.y - bird.r < p.top.h;  
          const hitsBottom = bird.y + bird.r > p.bottom.y;  
          if (hitsTop || hitsBottom) {  
            gameOver();  
            break;  
          }  
        }  
      }  
    }  
  
    function drawBackground() {  
      // Sky gradient is from CSS; add subtle parallax hills and ground  
      ctx.save();  
      // Hills  
      ctx.fillStyle = '#6bd37a';  
      drawHill(0, canvas.height - 120, 1.4);  
      ctx.fillStyle = '#52c169';  
      drawHill(80, canvas.height - 110, 1.2);  
      // Ground  
      ctx.fillStyle = '#3fa257';  
      ctx.fillRect(0, canvas.height - 80, canvas.width, 80);  
      // Lane stripes (for visual rhythm)  
      ctx.strokeStyle = 'rgba(255,255,255,0.25)';  
      ctx.lineWidth = 3;  
      ctx.setLineDash([12, 10]);  
      ctx.beginPath();  
      ctx.moveTo(0, canvas.height - 40);  
      ctx.lineTo(canvas.width, canvas.height - 40);  
      ctx.stroke();  
      ctx.restore();  
    }  
  
    function drawHill(offsetX, baseY, scale) {  
      ctx.beginPath();  
      ctx.moveTo(-50 + offsetX, baseY);  
      for (let x = -50; x <= canvas.width + 50; x += 20) {  
        const y = baseY - Math.sin((x + frame * 0.02) * 0.02) * 12 * scale;  
        ctx.lineTo(x + offsetX, y);  
      }  
      ctx.lineTo(canvas.width + 50, canvas.height);  
      ctx.lineTo(-50, canvas.height);  
      ctx.closePath();  
      ctx.fill();  
    }  
  
    function drawBird() {  
      ctx.save();  
      ctx.translate(bird.x, bird.y);  
      const tilt = Math.max(-0.6, Math.min(0.6, bird.vy * 0.06));  
      ctx.rotate(tilt);  
  
      // Body  
      ctx.fillStyle = '#ffcc33';  
      ctx.beginPath();  
      ctx.arc(0, 0, bird.r, 0, Math.PI * 2);  
      ctx.fill();  
  
      // Wing  
      ctx.fillStyle = '#f5a623';  
      ctx.beginPath();  
      ctx.arc(-6, 2, 8, 0, Math.PI * 2);  
      ctx.fill();  
  
      // Eye  
      ctx.fillStyle = '#fff';  
      ctx.beginPath();  
      ctx.arc(6, -6, 5, 0, Math.PI * 2);  
      ctx.fill();  
      ctx.fillStyle = '#222';  
      ctx.beginPath();  
      ctx.arc(8, -6, 2, 0, Math.PI * 2);  
      ctx.fill();  
  
      // Beak  
      ctx.fillStyle = '#ff6f3d';  
      ctx.beginPath();  
      ctx.moveTo(bird.r - 2, -2);  
      ctx.lineTo(bird.r + 10, 0);  
      ctx.lineTo(bird.r - 2, 2);  
      ctx.closePath();  
      ctx.fill();  
  
      ctx.restore();  
    }  
  
    function drawPipes() {  
      pipes.forEach(p => {  
        // Pipe color + shadow  
        ctx.fillStyle = '#2aa34a';  
        ctx.strokeStyle = '#157d32';  
        ctx.lineWidth = 3;  
  
        // Top pipe  
        ctx.beginPath();  
        ctx.rect(p.x, p.top.y, PIPE_WIDTH, p.top.h);  
        ctx.fill(); ctx.stroke();  
  
        // Bottom pipe  
        ctx.beginPath();  
        ctx.rect(p.x, p.bottom.y, PIPE_WIDTH, p.bottom.h);  
        ctx.fill(); ctx.stroke();  
  
        // Caps  
        ctx.fillStyle = '#239442';  
        ctx.fillRect(p.x - 3, p.top.h - 12, PIPE_WIDTH + 6, 12);  
        ctx.fillRect(p.x - 3, p.bottom.y, PIPE_WIDTH + 6, 12);  
      });  
    }  
  
    function drawHUD() {  
      ctx.fillStyle = 'rgba(0,0,0,0.2)';  
      ctx.fillRect(10, 10, 90, 36);  
      ctx.fillStyle = '#fff';  
      ctx.font = 'bold 20px system-ui';  
      ctx.fillText(`Score: ${score}`, 16, 34);  
  
      if (!running && frame > 0) {  
        ctx.fillStyle = 'rgba(0,0,0,0.55)';  
        ctx.fillRect(40, canvas.height/2 - 90, canvas.width - 80, 180);  
        ctx.fillStyle = '#fff';  
        ctx.font = 'bold 24px system-ui';  
        ctx.fillText('Game Over', 140, canvas.height/2 - 50);  
        ctx.font = '16px system-ui';  
        ctx.fillText(`Score: ${score}   Best: ${best}`, 140, canvas.height/2 - 20);  
        ctx.fillText('Press Start or Space to play again', 92, canvas.height/2 + 20);  
      }  
    }  
  
    function gameOver() {  
      if (!running) return;  
      running = false;  
      best = Math.max(best, score);  
    }  
  
    function loop() {  
      ctx.clearRect(0, 0, canvas.width, canvas.height);  
      drawBackground();  
      if (running) update();  
      drawPipes();  
      drawBird();  
      drawHUD();  
      requestAnimationFrame(loop);  
    }  
  
    function randInt(min, max) {  
      return Math.floor(Math.random() * (max - min + 1)) + min;  
    }  
  
    // Controls  
    window.addEventListener('keydown', (e) => {  
      if (e.code === 'Space') {  
        if (!running) reset();  
        flap();  
        e.preventDefault();  
      }  
    });  
    canvas.addEventListener('pointerdown', () => {  
      if (!running) reset();  
      flap();  
    });  
    startBtn.addEventListener('click', () => {  
      reset();  
    });  
  
    // Start idle loop  
    loop();  
  </script>  
</body>  
</html>  
