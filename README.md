<!DOCTYPE html>
<html>
<head>
  <title>My Fun Website</title>
  <style>
    body {
      font-family: Arial;
      text-align: center;
      background: #f0f8ff;
      padding: 30px;
    }

    .box {
      background: white;
      padding: 25px;
      margin: 20px auto;
      max-width: 400px;
      border-radius: 15px;
    }

    button {
      padding: 12px 20px;
      margin: 8px;
      border: none;
      border-radius: 10px;
      cursor: pointer;
      font-size: 16px;
    }

    input {
      padding: 12px;
      font-size: 16px;
    }
  </style>
</head>

<body>

  <h1>🎮 My Fun Website</h1>

  <div class="box">
    <h2>🧠 Quick Quiz</h2>
    <p>Pakistan ka capital kya hai?</p>

    <button onclick="quiz('Islamabad')">Islamabad</button>
    <button onclick="quiz('Karachi')">Karachi</button>

    <h3 id="quizResult"></h3>
  </div>

  <div class="box">
    <h2>🎯 Guess the Number</h2>
    <p>1 se 10 ke darmiyan number guess karo!</p>

    <input id="guess" type="number" min="1" max="10">
    <button onclick="guessNumber()">Guess</button>

    <h3 id="gameResult"></h3>
  </div>

  <script>
    function quiz(answer) {
      if (answer === "Islamabad") {
        document.getElementById("quizResult").innerText = "🎉 Correct!";
      } else {
        document.getElementById("quizResult").innerText = "❌ Wrong!";
      }
    }

    let secret = Math.floor(Math.random() * 10) + 1;

    function guessNumber() {
      let number = Number(document.getElementById("guess").value);

      if (number === secret) {
        document.getElementById("gameResult").innerText =
          "🏆 You Win!";
        secret = Math.floor(Math.random() * 10) + 1;
      } else {
        document.getElementById("gameResult").innerText =
          "😅 Try Again!";
      }
    }
  </script>

</body>
</html>
