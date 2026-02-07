# Rose-day

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Happy Rose Day 🌹</title>

<style>
body {
  margin: 0;
  height: 100vh;
  overflow: hidden;
  background: linear-gradient(135deg, #ff4e50, #f9d423);
  font-family: 'Georgia', serif;
  display: flex;
  justify-content: center;
  align-items: center;
  color: white;
  text-align: center;
  cursor: pointer;
}

/* Card */
.card {
  background: rgba(255, 255, 255, 0.2);
  padding: 40px;
  border-radius: 25px;
  box-shadow: 0 15px 35px rgba(0,0,0,0.3);
  max-width: 420px;
  z-index: 10;
}

.card h1 {
  font-size: 2.8em;
  margin-bottom: 10px;
}

.card p {
  font-size: 1.2em;
  line-height: 1.6;
}

/* Hint text */
.tap {
  font-size: 0.9em;
  margin-top: 15px;
  opacity: 0.8;
}

/* Falling Roses */
.rose {
  position: fixed;
  top: -50px;
  font-size: 30px;
  animation: fall linear forwards;
}

@keyframes fall {
  from {
    transform: translateY(0) rotate(0deg);
    opacity: 1;
  }
  to {
    transform: translateY(110vh) rotate(360deg);
    opacity: 0.8;
  }
}
</style>
</head>

<body>

<div class="card">
  <h1>🌹 Happy Rose Day 🌹</h1>
  <p>
    Just like this rose,<br>
    I can’t take my eyes off you…<br>
    today or ever ❤️
  </p>
  <p>— Always Yours</p>
  <div class="tap">(Tap anywhere for music 🎶)</div>
</div>

<!-- MUSIC -->
<audio id="music" loop>
  <!-- Upload the song file to your repo and rename here -->
  <source src="cant_take_my_eyes_off_you_chorus.mp3" type="audio/mpeg">
</audio>

<script>
/* Falling roses */
function createRose() {
  const rose = document.createElement("div");
  rose.classList.add("rose");
  rose.innerHTML = "🌹";
  rose.style.left = Math.random() * 100 + "vw";
  rose.style.animationDuration = (3 + Math.random() * 5) + "s";
  document.body.appendChild(rose);
  setTimeout(() => rose.remove(), 8000);
}
setInterval(createRose, 300);

/* Play music on first click */
let played = false;
document.body.addEventListener("click", () => {
  if (!played) {
    document.getElementById("music").play();
    played = true;
    document.querySelector(".tap").style.display = "none";
  }
});
</script>

</body>
</html>
