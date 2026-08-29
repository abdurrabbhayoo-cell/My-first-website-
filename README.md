# My-first-website-
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tap the Ball Game</title>

<style>
body {
  margin: 0;
  font-family: Arial;
  text-align: center;
  background: #111;
  color: white;
}

h1 {
  margin: 20px 0 10px;
}

#score {
  font-size: 25px;
  margin: 10px;
}

#game {
  width: 95%;
  max-width: 500px;
  height: 500px;
  margin: auto;
  background: #222;
  border: 3px solid white;
  position: relative;
  overflow: hidden;
}

#ball {
  width: 60px;
  height: 60px;
  background: red;
  border-radius: 50%;
  position: absolute;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
}

button {
  margin: 15px;
  padding: 12px 25px;
  font-size: 18px;
  border: none;
  border-radius: 10px;
}
</style>
</head>

<body>

<h1>🎮 Tap the Ball</h1>
<div id="score">Score: 0</div>

<div id="game">
  <div id="ball"></div>
</div>

<button onclick="startGame()">Start Game</button>

<script>
let score = 0;
let playing = false;

const ball = document.getElementById("ball");
const game = document.getElementById("game");
const scoreText = document.getElementById("score");

function moveBall() {
  let maxX = game.clientWidth - ball.offsetWidth;
  let maxY = game.clientHeight - ball.offsetHeight;

  let x = Math.random() * maxX;
  let y = Math.random() * maxY;

  ball.style.left = x + "px";
  ball.style.top = y + "px";
  ball.style.transform = "none";
}

ball.addEventListener("click", function() {
  if (!playing) return;

  score++;
  scoreText.innerText = "Score: " + score;
  moveBall();
});

function startGame() {
  score = 0;
  playing = true;
  scoreText.innerText = "Score: 0";
  moveBall();
}
</script>

</body>
</html>
