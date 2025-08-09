<!DOCTYPE html>
<html>
<head>
    <title>Aryan CF - Tap Game</title>
    <meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no" />
    <style>
        html, body {
            margin: 0; 
            padding: 0; 
            height: 100%; 
            overflow: hidden; 
            background: #0b1a33; 
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overscroll-behavior: none;
        }
        canvas {
            display: block; 
            background: linear-gradient(180deg, #1e3c72, #2a5298);
            touch-action: none;
            -webkit-user-select: none;
            user-select: none;
            -webkit-touch-callout: none;
            margin: 0 auto;
        }
        #score {
            position: absolute; 
            top: 15px; 
            left: 50%; 
            transform: translateX(-50%);
            font-size: 28px;
            color: #eef6ff;
            user-select: none;
            text-shadow: 0 0 6px #142d4c;
            z-index: 20;
        }
        #startScreen {
            position: fixed;
            top: 0; left: 0; right: 0; bottom: 0;
            background: rgba(11, 26, 51, 0.95);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            color: #eef6ff;
            font-size: 32px;
            z-index: 30;
            padding: 20px;
            box-sizing: border-box;
        }
        #playerNameInput {
            font-size: 30px;
            padding: 12px 15px;
            border-radius: 8px;
            border: none;
            margin-top: 20px;
            text-align: center;
            width: 260px;
            max-width: 90vw;
            box-sizing: border-box;
        }
        #startButton {
            margin-top: 25px;
            font-size: 26px;
            padding: 14px 40px;
            border: none;
            border-radius: 10px;
            background: #4caf50;
            color: white;
            cursor: pointer;
            user-select: none;
            transition: background-color 0.3s ease;
            width: 260px;
            max-width: 90vw;
        }
        #startButton:hover:not(:disabled) {
            background: #45a049;
        }
        #startButton:disabled {
            background: #888;
            cursor: not-allowed;
        }
    </style>
</head>
<body>
<div id="score">Score: 0</div>

<div id="startScreen">
    <label for="playerNameInput">Enter Your Name</label>
    <input type="text" id="playerNameInput" placeholder="Your name..." maxlength="12" autocomplete="off" />
    <button id="startButton" disabled>Start Game</button>
</div>

<canvas id="gameCanvas"></canvas>

<script>
    window.onload = () => {
        const canvas = document.getElementById("gameCanvas");
        const ctx = canvas.getContext("2d");

        function resizeCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }
        resizeCanvas();
        window.addEventListener('resize', () => {
            resizeCanvas();
            if (gameStarted) {
                player.x = canvas.width / 2 - player.width / 2;
                player.y = canvas.height - player.height - 50;
            }
        });

        let score = 0;
        let playerName = '';
        let player = { x: 0, y: 0, width: 120, height: 72, color: "cyan" };
        let enemies = [];

        let spawnInterval = 3000;
        let enemiesPerWave = 1;
        let spawnIntervalId = null;
        let gameStarted = false;

        const startScreen = document.getElementById('startScreen');
        const playerNameInput = document.getElementById('playerNameInput');
        const startButton = document.getElementById('startButton');
        const scoreDisplay = document.getElementById('score');

        playerNameInput.addEventListener('input', () => {
            startButton.disabled = playerNameInput.value.trim() === '';
        });

        startButton.addEventListener('click', () => {
            playerName = playerNameInput.value.trim();
            if (playerName === '') return;
            startScreen.style.display = 'none';
            initGame();
        });

        function drawFootball(x, y, w, h) {
            ctx.beginPath();
            ctx.ellipse(x + w / 2, y + h / 2, w / 2, h / 2, 0, 0, Math.PI * 2);
            ctx.fillStyle = player.color;
            ctx.fill();
            ctx.strokeStyle = "black";
            ctx.lineWidth = 4;
            ctx.stroke();

            ctx.strokeStyle = "black";
            ctx.lineWidth = 1.5;

            const centerX = x + w / 2;
            const centerY = y + h / 2;
            const r = Math.min(w, h) / 6;

            ctx.beginPath();
            for (let i = 0; i <= 6; i++) {
                let angle = i * Math.PI / 3;
                let px = centerX + r * Math.cos(angle);
                let py = centerY + r * Math.sin(angle);
                if (i === 0) ctx.moveTo(px, py);
                else ctx.lineTo(px, py);
            }
            ctx.stroke();

            for (let i = 0; i < 3; i++) {
                let angle = i * 2 * Math.PI / 3 - Math.PI / 6;
                let hexX = centerX + r * 1.5 * Math.cos(angle);
                let hexY = centerY + r * 1.5 * Math.sin(angle);

                ctx.beginPath();
                for (let j = 0; j <= 6; j++) {
                    let a = j * Math.PI / 3;
                    let px = hexX + r * Math.cos(a);
                    let py = hexY + r * Math.sin(a);
                    if (j === 0) ctx.moveTo(px, py);
                    else ctx.lineTo(px, py);
                }
                ctx.stroke();
            }
        }

        function spawnEnemy() {
            for (let i = 0; i < enemiesPerWave; i++) {
                let x = Math.random() * (canvas.width - 30);
                enemies.push({ x: x, y: -30 - i * 80, size: 30, color: "crimson" });
            }
        }

        function updateDifficulty() {
            if (score >= 500) {
                enemiesPerWave = 4;
                spawnInterval = 700;
            } else if (score >= 100) {
                enemiesPerWave = 2;
                spawnInterval = 1300;
            } else {
                enemiesPerWave = 1;
                spawnInterval = 3000;
            }
            if (spawnIntervalId) clearInterval(spawnIntervalId);
            spawnEnemy();
            spawnIntervalId = setInterval(spawnEnemy, spawnInterval);
        }

        function update() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            ctx.fillStyle = "rgba(255, 255, 255, 0.1)";
            ctx.font = `${Math.floor(canvas.height * 0.15)}px 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif`;
            ctx.textAlign = "center";
            ctx.textBaseline = "middle";
            ctx.fillText("Aryan", canvas.width / 2, canvas.height / 2);

            drawFootball(player.x, player.y, player.width, player.height);

            ctx.fillStyle = "black";
            ctx.font = `${Math.floor(player.height * 0.3)}px Arial`;
            ctx.textAlign = "center";
            ctx.textBaseline = "middle";
            ctx.fillText("Aryan cf", player.x + player.width / 2, player.y + player.height / 2);

            for (let e of enemies) {
                e.y += 5;
                ctx.fillStyle = e.color;
                ctx.fillRect(e.x, e.y, e.size, e.size);

                if (
                    e.x < player.x + player.width &&
                    e.x + e.size > player.x &&
                    e.y < player.y + player.height &&
                    e.y + e.size > player.y
                ) {
                    gameOver();
                    break;
                }
            }

            enemies = enemies.filter(e => e.y < canvas.height);

            scoreDisplay.innerText = `Score: ${score}`;
        }

        function gameLoop() {
            if (!gameStarted) return;
            update();
            requestAnimationFrame(gameLoop);
        }

        function gameOver() {
            if (spawnIntervalId) clearInterval(spawnIntervalId);
            alert(`${playerName}'s score: ${score}`);
            score = 0;
            enemies = [];
            updateDifficulty();
        }

        function initGame() {
            score = 0;
            player.width = Math.min(120, canvas.width * 0.15);
            player.height = player.width * 0.6;
            player.x = canvas.width / 2 - player.width / 2;
            player.y = canvas.height - player.height - 50;
            enemies = [];
            gameStarted = true;
            updateDifficulty();
            gameLoop();
        }

        canvas.addEventListener(
            "touchstart",
            e => {
                if (!gameStarted) return;
                e.preventDefault();
                let touch = e.touches[0];
                player.x = touch.clientX - player.width / 2;
                player.y = touch.clientY - player.height / 2;
                score++;
                updateDifficulty();
            },
            { passive: false }
        );

        canvas.addEventListener(
            "touchmove",
            e => {
                if (!gameStarted) return;
                e.preventDefault();
                let touch = e.touches[0];
                player.x = touch.clientX - player.width / 2;
                player.y = touch.clientY - player.height / 2;
            },
            { passive: false }
        );

        canvas.addEventListener("mousedown", e => {
            if (!gameStarted) return;
            e.preventDefault();
            player.x = e.clientX - player.width / 2;
            player.y = e.clientY - player.height / 2;
            score++;
            updateDifficulty();
        });

        canvas.addEventListener("mousemove", e => {
            if (!gameStarted) return;
            if (e.buttons > 0) {
                e.preventDefault();
                player.x = e.clientX - player.width / 2;
                player.y = e.clientY - player.height / 2;
            }
        });
    };
</script>
</body>
</html>
