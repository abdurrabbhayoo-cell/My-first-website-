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

<h1>🎮
