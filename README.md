<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>I Love You Alexandra 💖</title>

<style>
body {
  margin: 0;
  height: 100vh;
  background: linear-gradient(135deg, #ff9a9e, #fad0c4);
  display: flex;
  justify-content: center;
  align-items: center;
  font-family: 'Comic Sans MS', cursive;
  overflow: hidden;
}

.card {
  background: white;
  padding: 45px;
  border-radius: 30px;
  text-align: center;
  box-shadow: 0 15px 35px rgba(0,0,0,0.25);
  z-index: 2;
  max-width: 360px;
}

h1 {
  color: #ff1493;
  font-size: 2.6em;
}

p {
  font-size: 1.25em;
  color: #555;
}

button {
  background: #ff1493;
  color: white;
  border: none;
  padding: 16px 35px;
  font-size: 1.1em;
  border-radius: 40px;
  cursor: pointer;
  margin-top: 15px;
}

button:hover {
  background: #ff69b4;
}

.heart {
  position: absolute;
  animation: fall linear infinite;
  user-select: none;
}

@keyframes fall {
  0% { transform: translateY(-10vh); opacity: 1; }
  100% { transform: translateY(110vh); opacity: 0; }
}

iframe {
  display: none;
}
</style>
</head>

<body onclick="startMusic()">

<!-- Adore You – Harry Styles -->
<iframe id="music"
src="https://www.youtube.com/embed/iquhBgM-Qv0?autoplay=1&mute=1&loop=1&playlist=iquhBgM-Qv0"
allow="autoplay"></iframe>

<div class="card">
  <h1>💖 Alexandra 💖</h1>
  <p>Baby, I love you sooooo much 🥺💞</p>
  <p>You are my happiness, my comfort, my forever 💘✨</p>
  <p>Just let me adore you 🎶😘</p>

  <button onclick="alert('I LOVE YOU SO MUCH BABY ALEXANDRA 😘💖💖💖')">
    Love Button 💕💋
  </button>
</div>

<script>
let musicStarted = false;

function startMusic() {
  if (!musicStarted) {
    const iframe = document.getElementById("music");
    iframe.src = iframe.src.replace("&mute=1", "&mute=0");
    musicStarted = true;
  }
}

const emojis = ["💖","💕","💘","❤️","💗","💓","💞","😘","😍","🥰"];

setInterval(() => {
  const heart = document.createElement("div");
  heart.className = "heart";
  heart.innerHTML = emojis[Math.floor(Math.random() * emojis.length)];
  heart.style.left = Math.random() * 100 + "vw";
  heart.style.fontSize = Math.random() * 30 + 20 + "px";
  heart.style.animationDuration = Math.random() * 3 + 3 + "s";
  document.body.appendChild(heart);

  setTimeout(() => heart.remove(), 6000);
}, 150);
</script>

</body>
</html>
