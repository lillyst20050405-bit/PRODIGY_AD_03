# PRODIGY_AD_03
STOPWATCH APP

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Stopwatch</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      background-color: #000;
      color: #fff;
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: "Segoe UI", sans-serif;
    }

    .container {
      text-align: center;
    }

    h1 {
      font-size: 2.5rem;
      margin-bottom: 30px;
      font-weight: normal;
    }

    .circle {
      width: 250px;
      height: 250px;
      border-radius: 50%;
      border: 4px solid #555;
      display: flex;
      justify-content: center;
      align-items: center;
      margin: auto;
      font-size: 2.5rem;
      font-weight: bold;
    }

    .buttons {
      margin-top: 40px;
      display: flex;
      justify-content: center;
      gap: 30px;
    }

    .btn {
      width: 60px;
      height: 60px;
      border-radius: 50%;
      border: none;
      font-size: 1.2rem;
      cursor: pointer;
      transition: 0.3s ease;
    }

    .start {
      background-color: #3d8bfd;
      color: white;
    }

    .pause {
      background-color: #ffc107;
      color: white;
    }

    .reset {
      background-color: #dc3545;
      color: white;
    }

    .btn:hover {
      opacity: 0.85;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>Stopwatch</h1>
    <div class="circle" id="display">00:00.00</div>
    <div class="buttons">
      <button class="btn start" onclick="startTimer()">▶</button>
      <button class="btn pause" onclick="pauseTimer()">⏸</button>
      <button class="btn reset" onclick="resetTimer()">⟲</button>
    </div>
  </div>

  <script>
    let startTime = 0;
    let difference = 0;
    let timerInterval;
    let isRunning = false;

    function updateTime() {
      const currentTime = new Date().getTime();
      difference = currentTime - startTime;
      updateDisplay(difference);
    }

    function updateDisplay(ms) {
      const minutes = Math.floor(ms / 60000);
      const seconds = Math.floor((ms % 60000) / 1000);
      const hundredths = Math.floor((ms % 1000) / 10); // To match ".06" format

      const formattedTime =
        (minutes < 10 ? "0" + minutes : minutes) + ":" +
        (seconds < 10 ? "0" + seconds : seconds) + "." +
        (hundredths < 10 ? "0" + hundredths : hundredths);

      document.getElementById("display").textContent = formattedTime;
    }

    function startTimer() {
      if (!isRunning) {
        startTime = new Date().getTime() - difference;
        timerInterval = setInterval(updateTime, 10);
        isRunning = true;
      }
    }

    function pauseTimer() {
      if (isRunning) {
        clearInterval(timerInterval);
        difference = new Date().getTime() - startTime;
        isRunning = false;
      }
    }

    function resetTimer() {
      clearInterval(timerInterval);
      startTime = 0;
      difference = 0;
      isRunning = false;
      updateDisplay(0);
    }
  </script>
</body>
</html>
