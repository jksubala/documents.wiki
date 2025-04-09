<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Brick Breaker Game</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap');

        body {
            margin: 0;
            padding: 0;
            background-color: black;
            color: white;
            font-family: 'Press Start 2P', monospace;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
        }

        h1 {
            font-size: 24px;
            margin-bottom: 20px;
            color: #FFFF00; /* Yellow color for Brick Breaker title */
        }

        p {
            font-size: 12px;
            margin-bottom: 30px;
        }

        .difficulty-option {
            margin: 10px;
            cursor: pointer;
        }

        .easy { color: #eeff00; } /* Pink for Easy */
        .medium { color: #eeff00; } /* Pink for Medium */
        .hard { color: #eeff00; } /* Pink for Hard */

        canvas {
            display: none;
            background-color: #eee;
            border: 2px solid #000;
        }

        #restartBtn {
            display: none;
            padding: 10px 20px;
            background-color: #FF5733;
            color: white;
            font-size: 16px;
            border: none;
            cursor: pointer;
            margin-top: 20px;
        }

        #restartBtn:hover {
            background-color: #FF2A00;
        }

        #gameOverMessage {
            display: none;
            font-size: 32px;
            color: #FF5733;
            margin-top: 20px;
        }

        #scoreToBeat {
            font-size: 18px;
            color: #FF0000; /* Red color for Score to Beat */
            margin-top: 10px;
        }

        #finalScoreDisplay {
            font-size: 28px;
            color: yellow;
            margin-top: 15px;
        }
    </style>
</head>
<body>
    <h1>Brick Breaker</h1>
    <p>Select Difficulty</p>
    <div class="difficulty-option easy" onclick="startGame('easy')">Easy</div>
    <div class="difficulty-option medium" onclick="startGame('medium')">Medium</div>
    <div class="difficulty-option hard" onclick="startGame('hard')">Hard</div>

    <canvas id="gameCanvas" width="640" height="480"></canvas>
    <button id="restartBtn" onclick="restartGame()">Restart</button>
    <div id="gameOverMessage">GAME OVER - Final Score: <span id="finalScore"></span></div>
    <div id="scoreToBeat">Score to Beat: <span id="targetScore"></span></div>
    <div id="finalScoreDisplay"></div> <!-- Display the final score clearly -->

    <script>
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');

        const WIDTH = canvas.width;
        const HEIGHT = canvas.height;
        const PADDLE_WIDTH = 100;
        const PADDLE_HEIGHT = 10;
        const BALL_RADIUS = 8;

        let paddleX;
        let ballX;
        let ballY;
        let ballDX;
        let ballDY;

        const BRICK_ROWS = 5;
        const BRICK_COLS = 8;
        const BRICK_WIDTH = WIDTH / BRICK_COLS - 5;
        const BRICK_HEIGHT = 20;
        const brickPadding = 5;
        const bricks = [];
        const brickColors = ["#FF5733", "#33FF57", "#3357FF", "#FFD700", "#FF69B4", "#8A2BE2", "#A52A2A", "#20B2AA"];

        let rightPressed = false;
        let leftPressed = false;
        let currentDifficulty = 'easy'; // Default difficulty
        let score = 0; // Variable to track the score
        const targetScore = 100; // Define a score to beat
        let paddleSpeed = 5; // Default paddle speed for "easy"

        // Create bricks function
        function createBricks() {
            for (let row = 0; row < BRICK_ROWS; row++) {
                bricks[row] = [];
                for (let col = 0; col < BRICK_COLS; col++) {
                    bricks[row][col] = {
                        x: col * (BRICK_WIDTH + brickPadding) + brickPadding,
                        y: row * (BRICK_HEIGHT + brickPadding) + brickPadding,
                        status: 1,
                        color: brickColors[Math.floor(Math.random() * brickColors.length)]
                    };
                }
            }
        }

        // Initialize game variables
        function initGame() {
            paddleX = (WIDTH - PADDLE_WIDTH) / 2;
            ballX = WIDTH / 2;
            ballY = HEIGHT - 30;
            score = 0; // Reset score
            rightPressed = false;
            leftPressed = false;
            createBricks();
            setDifficulty(currentDifficulty); // Reset difficulty
        }

        // Key event listeners
        document.addEventListener('keydown', keyDownHandler, false);
        document.addEventListener('keyup', keyUpHandler, false);

        function keyDownHandler(e) {
            if (e.key === 'Right' || e.key === 'ArrowRight') rightPressed = true;
            else if (e.key === 'Left' || e.key === 'ArrowLeft') leftPressed = true;
        }

        function keyUpHandler(e) {
            if (e.key === 'Right' || e.key === 'ArrowRight') rightPressed = false;
            else if (e.key === 'Left' || e.key === 'ArrowLeft') leftPressed = false;
        }

        // Function to set difficulty and adjust paddle speed
        function setDifficulty(difficulty) {
            if (difficulty === 'easy') {
                ballDX = 2;
                ballDY = -2;
                paddleSpeed = 5;  // Slow paddle speed for easy
            } else if (difficulty === 'medium') {
                ballDX = 4;
                ballDY = -4;
                paddleSpeed = 6;  // Slightly faster paddle for medium
            } else if (difficulty === 'hard') {
                ballDX = 6;
                ballDY = -6;
                paddleSpeed = 7;  // Faster paddle for hard
            }
        }

        // Draw functions
        function drawBall() {
            ctx.beginPath();
            ctx.arc(ballX, ballY, BALL_RADIUS, 0, Math.PI * 2);
            ctx.fillStyle = "#0095DD";
            ctx.fill();
            ctx.closePath();
        }

        function drawPaddle() {
            ctx.beginPath();
            ctx.rect(paddleX, HEIGHT - PADDLE_HEIGHT, PADDLE_WIDTH, PADDLE_HEIGHT);
            ctx.fillStyle = "#0095DD";
            ctx.fill();
            ctx.closePath();
        }

        function drawBricks() {
            for (let row = 0; row < BRICK_ROWS; row++) {
                for (let col = 0; col < BRICK_COLS; col++) {
                    let b = bricks[row][col];
                    if (b.status === 1) {
                        ctx.beginPath();
                        ctx.rect(b.x, b.y, BRICK_WIDTH, BRICK_HEIGHT);
                        ctx.fillStyle = b.color;
                        ctx.fill();
                        ctx.closePath();
                    }
                }
            }
        }

        function collisionDetection() {
            for (let row = 0; row < BRICK_ROWS; row++) {
                for (let col = 0; col < BRICK_COLS; col++) {
                    let b = bricks[row][col];
                    if (b.status === 1) {
                        if (ballX > b.x && ballX < b.x + BRICK_WIDTH &&
                            ballY > b.y && ballY < b.y + BRICK_HEIGHT) {
                            ballDY = -ballDY;
                            b.status = 0;
                            score += 10; // Increment score when a brick is hit
                        }
                    }
                }
            }
        }

        function draw() {
            ctx.clearRect(0, 0, WIDTH, HEIGHT);
            drawBricks();
            drawBall();
            drawPaddle();
            collisionDetection();

            ballX += ballDX;
            ballY += ballDY;

            if (ballX + ballDX > WIDTH - BALL_RADIUS || ballX + ballDX < BALL_RADIUS) {
                ballDX = -ballDX;
            }
            if (ballY + ballDY < BALL_RADIUS) {
                ballDY = -ballDY;
            } else if (ballY + ballDY > HEIGHT - BALL_RADIUS) {
                if (ballX > paddleX && ballX < paddleX + PADDLE_WIDTH) {
                    ballDY = -ballDY;
                } else {
                    showGameOver();
                }
            }

            if (rightPressed && paddleX < WIDTH - PADDLE_WIDTH) {
                paddleX += paddleSpeed;  // Use the paddleSpeed variable
            } else if (leftPressed && paddleX > 0) {
                paddleX -= paddleSpeed;  // Use the paddleSpeed variable
            }

            requestAnimationFrame(draw);
        }

        function showGameOver() {
            document.getElementById('gameOverMessage').style.display = 'block';
            document.getElementById('finalScore').textContent = score;
            document.getElementById('targetScore').textContent = targetScore;
            document.getElementById('restartBtn').style.display = 'block';
            document.getElementById('finalScoreDisplay').textContent = 'Your Final Score: ' + score; // Show final score

            // Check if the player beat the target score
            if (score >= targetScore) {
                document.getElementById('gameOverMessage').textContent = 'YOU BEAT THE GAME! Final Score: ' + score;
            } else {
                document.getElementById('gameOverMessage').textContent = 'GAME OVER - Final Score: ' + score;
            }
        }

        function restartGame() {
            document.getElementById('restartBtn').style.display = 'none';
            document.getElementById('gameOverMessage').style.display = 'none';
            document.getElementById('finalScoreDisplay').style.display = 'none'; // Hide final score on restart
            initGame();
            draw();
        }

        function startGame(difficulty) {
            currentDifficulty = difficulty;
            setDifficulty(difficulty);
            document.querySelector('h1').style.display = 'none';
            document.querySelector('p').style.display = 'none';
            document.querySelectorAll('.difficulty-option').forEach(el => el.style.display = 'none');
            canvas.style.display = 'block';
            initGame(); // Initialize game state
            draw();
        }

        function nextLevel() {
            if (currentDifficulty === 'easy') {
                startGame('medium');
            } else if (currentDifficulty === 'medium') {
                startGame('hard');
            }
        }

        // Show the next level automatically after the game ends
        function showNextLevel() {
            setTimeout(() => {
                nextLevel();
            }, 3000); // Wait for 3 seconds before transitioning to the next level
        }

    </script>
</body>
</html>
