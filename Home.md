Welcome to the Ledo wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Neon 2D Car Racing</title>
    <style>
        * {
            box-sizing: border-box;
            user-select: none;
        }
        body {
            margin: 0;
            padding: 0;
            background: #0b0f19;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            overflow: hidden;
            color: #fff;
        }
        #game-container {
            position: relative;
            width: 100%;
            max-width: 480px;
            height: 100vh;
            max-height: 750px;
            background: #111827;
            box-shadow: 0 0 20px rgba(0, 243, 255, 0.3);
            border-radius: 12px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
        }
        canvas {
            display: block;
            background: #0f172a;
            flex-grow: 1;
        }
        .ui-panel {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            padding: 15px;
            display: flex;
            justify-content: space-between;
            font-size: 18px;
            font-weight: bold;
            pointer-events: none;
            text-shadow: 0 0 5px rgba(0,0,0,0.8);
            z-index: 10;
        }
        .screen-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(11, 15, 25, 0.85);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            z-index: 20;
            text-align: center;
            padding: 20px;
        }
        h1 {
            color: #00f3ff;
            text-shadow: 0 0 10px rgba(0, 243, 255, 0.5);
            margin-bottom: 5px;
            font-size: 28px;
        }
        p {
            color: #94a3b8;
            margin-bottom: 25px;
            font-size: 14px;
        }
        .btn {
            background: linear-gradient(135deg, #00f3ff, #0066ff);
            color: white;
            border: none;
            padding: 12px 30px;
            font-size: 18px;
            font-weight: bold;
            border-radius: 25px;
            cursor: pointer;
            box-shadow: 0 0 15px rgba(0, 243, 255, 0.4);
            transition: 0.2s;
        }
        .btn:active {
            transform: scale(0.95);
        }
        .controls {
            position: absolute;
            bottom: 15px;
            width: 100%;
            display: flex;
            justify-content: space-between;
            padding: 0 20px;
            pointer-events: auto;
            z-index: 10;
        }
        .control-group {
            display: flex;
            gap: 15px;
        }
        .ctrl-btn {
            width: 65px;
            height: 65px;
            background: rgba(30, 41, 59, 0.7);
            border: 2px solid rgba(0, 243, 255, 0.5);
            border-radius: 50%;
            color: #00f3ff;
            font-size: 22px;
            display: flex;
            align-items: center;
            justify-content: center;
            backdrop-filter: blur(5px);
            outline: none;
        }
        .ctrl-btn:active {
            background: rgba(0, 243, 255, 0.3);
        }
        .hidden {
            display: none !important;
        }
    </style>
</head>
<body>

<div id="game-container">
    <!-- UI Overlay (Score & Coins) -->
    <div class="ui-panel">
        <div>SCORE: <span id="score-val">0</span></div>
        <div>COINS: <span id="coin-val">0</span> 🪙</div>
    </div>

    <!-- Canvas Game Area -->
    <canvas id="gameCanvas"></canvas>

    <!-- Touch Controls for Mobile -->
    <div class="controls">
        <div class="control-group">
            <button class="ctrl-btn" id="left-btn">◀</button>
            <button class="ctrl-btn" id="right-btn">▶</button>
        </div>
        <div class="control-group">
            <button class="ctrl-btn" id="boost-btn">⚡</button>
        </div>
    </div>

    <!-- Start / Game Over Screen -->
    <div id="start-screen" class="screen-overlay">
        <h1>NEON RACER 2D</h1>
        <p>Avoid traffic, collect coins & survive!</p>
        <button class="btn" id="start-btn">START GAME</button>
    </div>

    <div id="gameover-screen" class="screen-overlay hidden">
        <h1>CRASHED!</h1>
        <p>Final Score: <span id="final-score">0</span></p>
        <button class="btn" id="restart-btn">PLAY AGAIN</button>
    </div>
</div>

<script>
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');

    // Resize canvas to container
    function resizeCanvas() {
        canvas.width = canvas.parentElement.clientWidth;
        canvas.height = canvas.parentElement.clientHeight;
    }
    window.addEventListener('resize', resizeCanvas);
    resizeCanvas();

    // Game variables
    let gameState = 'START'; // START, PLAYING, GAMEOVER
    let score = 0;
    let coins = 0;
    let gameSpeed = 5;
    let roadLineOffset = 0;

    const player = {
        x: canvas.width / 2 - 20,
        y: canvas.height - 130,
        width: 40,
        height: 70,
        speed: 6,
        color: '#00f3ff',
        dx: 0
    };

    let obstacles = [];
    let collectibleCoins = [];
    let particles = [];

    // Audio context setup
    let audioCtx = null;
    function initAudio() {
        if (!audioCtx) {
            audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        }
    }

    function playSound(type) {
        if (!audioCtx) return;
        try {
            let osc = audioCtx.createOscillator();
            let gain = audioCtx.createGain();
            osc.connect(gain);
            gain.connect(audioCtx.destination);

            let now = audioCtx.currentTime;
            if (type === 'coin') {
                osc.type = 'sine';
                osc.frequency.setValueAtTime(600, now);
                osc.frequency.exponentialRampToValueAtTime(1200, now + 0.1);
                gain.gain.setValueAtTime(0.2, now);
                gain.gain.exponentialRampToValueAtTime(0.01, now + 0.1);
                osc.start(now);
                osc.stop(now + 0.1);
            } else if (type === 'crash') {
                osc.type = 'sawtooth';
                osc.frequency.setValueAtTime(150, now);
                osc.frequency.exponentialRampToValueAtTime(30, now + 0.4);
                gain.gain.setValueAtTime(0.4, now);
                gain.gain.exponentialRampToValueAtTime(0.01, now + 0.4);
                osc.start(now);
                osc.stop(now + 0.4);
            }
        } catch(e) {}
    }

    // Input handlers
    const keys = {};
    window.addEventListener('keydown', e => keys[e.code] = true);
    window.addEventListener('keyup', e => keys[e.code] = false);

    // Touch controls
    document.getElementById('left-btn').addEventListener('touchstart', () => player.dx = -player.speed);
    document.getElementById('left-btn').addEventListener('touchend', () => { if(player.dx < 0) player.dx = 0; });
    document.getElementById('right-btn').addEventListener('touchstart', () => player.dx = player.speed);
    document.getElementById('right-btn').addEventListener('touchend', () => { if(player.dx > 0) player.dx = 0; });
    
    document.getElementById('boost-btn').addEventListener('touchstart', () => gameSpeed = 10);
    document.getElementById('boost-btn').addEventListener('touchend', () => gameSpeed = 5);

    // Mouse support for mobile buttons
    document.getElementById('left-btn').addEventListener('mousedown', () => player.dx = -player.speed);
    document.getElementById('left-btn').addEventListener('mouseup', () => { if(player.dx < 0) player.dx = 0; });
    document.getElementById('right-btn').addEventListener('mousedown', () => player.dx = player.speed);
    document.getElementById('right-btn').addEventListener('mouseup', () => { if(player.dx > 0) player.dx = 0; });

    document.getElementById('start-btn').addEventListener('click', startGame);
    document.getElementById('restart-btn').addEventListener('click', startGame);

    function startGame() {
        initAudio();
        score = 0;
        coins = 0;
        gameSpeed = 5;
        obstacles = [];
        collectibleCoins = [];
        particles = [];
        player.x = canvas.width / 2 - 20;
        document.getElementById('start-screen').classList.add('hidden');
        document.getElementById('gameover-screen').classList.add('hidden');
        gameState = 'PLAYING';
    }

    function spawnElements() {
        let roadLeft = canvas.width * 0.15;
        let roadRight = canvas.width * 0.85;
        let laneWidth = (roadRight - roadLeft) / 3;

        // Spawn obstacles
        if (Math.random() < 0.02) {
            let lane = Math.floor(Math.random() * 3);
            let x = roadLeft + lane * laneWidth + laneWidth / 2 - 20;
            obstacles.push({
                x: x,
                y: -100,
                width: 40,
                height: 70,
                color: '#ff0055'
            });
        }

        // Spawn coins
        if (Math.random() < 0.03) {
            let lane = Math.floor(Math.random() * 3);
            let x = roadLeft + lane * laneWidth + laneWidth / 2 - 12;
            collectibleCoins.push({
                x: x,
                y: -50,
                width: 24,
                height: 24
            });
        }
    }

    function update() {
        if (gameState !== 'PLAYING') return;

        score += Math.floor(gameSpeed);
        document.getElementById('score-val').innerText = score;
        document.getElementById('coin-val').innerText = coins;

        // Keyboard controls movement
        if (keys['ArrowLeft'] || keys['KeyA']) player.dx = -player.speed;
        else if (keys['ArrowRight'] || keys['KeyD']) player.dx = player.speed;
        else if (!keys['ArrowLeft'] && !keys['KeyA'] && !keys['ArrowRight'] && !keys['KeyD'] && player.dx !== 0 && !('ontouchstart' in window)) {
            // Keep touch dx if active, else stop
        }

        player.x += player.dx;

        // Road boundaries
        let roadLeft = canvas.width * 0.15;
        let roadRight = canvas.width * 0.85 - player.width;
        if (player.x < roadLeft) player.x = roadLeft;
        if (player.x > roadRight) player.x = roadRight;

        roadLineOffset = (roadLineOffset + gameSpeed) % 40;

        spawnElements();

        // Update obstacles
        for (let i = obstacles.length - 1; i >= 0; i--) {
            obstacles[i].y += gameSpeed;

            // Collision check
            if (
                player.x < obstacles[i].x + obstacles[i].width &&
                player.x + player.width > obstacles[i].x &&
                player.y < obstacles[i].y + obstacles[i].height &&
                player.y + player.height > obstacles[i].y
            ) {
                playSound('crash');
                gameState = 'GAMEOVER';
                document.getElementById('final-score').innerText = score;
                document.getElementById('gameover-screen').classList.remove('hidden');
            }

            if (obstacles[i].y > canvas.height) {
                obstacles.splice(i, 1);
            }
        }

        // Update coins
        for (let i = collectibleCoins.length - 1; i >= 0; i--) {
            collectibleCoins[i].y += gameSpeed;

            // Coin collection check
            if (
                player.x < collectibleCoins[i].x + collectibleCoins[i].width &&
                player.x + player.width > collectibleCoins[i].x &&
                player.y < collectibleCoins[i].y + collectibleCoins[i].height &&
                player.y + player.height > collectibleCoins[i].y
            ) {
                coins++;
                playSound('coin');
                collectibleCoins.splice(i, 1);
                continue;
            }

            if (collectibleCoins[i].y > canvas.height) {
                collectibleCoins.splice(i, 1);
            }
        }
    }

    function drawCar(x, y, width, height, color) {
        ctx.fillStyle = color;
        ctx.shadowBlur = 15;
        ctx.shadowColor = color;
        
        // Car Body
        ctx.beginPath();
        ctx.roundRect(x, y, width, height, 10);
        ctx.fill();

        // Windshield
        ctx.fillStyle = '#0f172a';
        ctx.fillRect(x + 6, y + 15, width - 12, 18);

        // Headlights
        ctx.fillStyle = '#ffffff';
        ctx.fillRect(x + 4, y + 2, 8, 4);
        ctx.fillRect(x + width - 12, y + 2, 8, 4);

        ctx.shadowBlur = 0; // Reset shadow
    }

    function draw() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);

        let roadLeft = canvas.width * 0.15;
        let roadRight = canvas.width * 0.85;

        // Draw Grass / Background
        ctx.fillStyle = '#0f172a';
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        // Draw Road
        ctx.fillStyle = '#1e293b';
        ctx.fillRect(roadLeft, 0, roadRight - roadLeft, canvas.height);

        // Draw Road Borders (Neon lines)
        ctx.strokeStyle = '#00f3ff';
        ctx.lineWidth = 4;
        ctx.shadowBlur = 10;
        ctx.shadowColor = '#00f3ff';
        ctx.beginPath();
        ctx.moveTo(roadLeft, 0);
        ctx.lineTo(roadLeft, canvas.height);
        ctx.moveTo(roadRight, 0);
        ctx.lineTo(roadRight, canvas.height);
        ctx.stroke();
        ctx.shadowBlur = 0;

        // Draw Center Dashed Lines
        ctx.strokeStyle = '#f8fafc';
        ctx.lineWidth = 4;
        ctx.setLineDash([20, 20]);
        ctx.lineDashOffset = -roadLineOffset;
        ctx.beginPath();
        ctx.moveTo(canvas.width / 2, 0);
        ctx.lineTo(canvas.width / 2, canvas.height);
        ctx.stroke();
        ctx.setLineDash([]); // Reset line dash

        // Draw Coins
        for (let coin of collectibleCoins) {
            ctx.fillStyle = '#fbbf24';
            ctx.shadowBlur = 10;
            ctx.shadowColor = '#fbbf24';
            ctx.beginPath();
            ctx.arc(coin.x + coin.width/2, coin.y + coin.height/2, coin.width/2, 0, Math.PI * 2);
            ctx.fill();
            ctx.shadowBlur = 0;
        }

        // Draw Obstacles
        for (let obs of obstacles) {
            drawCar(obs.x, obs.y, obs.width, obs.height, obs.color);
        }

        // Draw Player
        if (gameState === 'PLAYING') {
            drawCar(player.x, player.y, player.width, player.height, player.color);
        }
    }

    function loop() {
        update();
        draw();
        requestAnimationFrame(loop);
    }

    loop();
</script>

</body>
</html>
