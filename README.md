<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>gore</title>
<style>
body {
  margin: 0;
  height: 100vh;
  overflow: hidden;
  font-family: 'Courier New', monospace;
  background: url("https://i.imgur.com/m80ysyM.jpeg") no-repeat center center fixed;
  background-size: cover;
}

.glitch {
  position: absolute;
  font-size: 3em;
  font-weight: bold;
  color: red;
  text-shadow: 2px 2px 0 darkred;
  animation: flicker 0.1s infinite;
  z-index: 3;
}
@keyframes flicker {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.1; }
}

.eye {
  position: absolute;
  width: 100px;
  height: 100px;
  background-image: url("https://i.imgur.com/BgLfZRe.png");
  background-size: contain;
  background-repeat: no-repeat;
  background-position: center;
  animation: drip linear infinite;
  z-index: 1;
}
@keyframes drip {
  0% { top: -120px; }
  100% { top: 100vh; }
}

.moving-video {
  position: absolute;
  height: auto;
  border: 3px solid red;
  box-shadow: 0 0 25px red;
  border-radius: 12px;
  z-index: 2;
}
#ghostVideo1 { width: 700px; }
#ghostVideo2 { width: 550px; }

#sideVideo {
  position: absolute;
  left: 0;
  top: 10%;
  width: 45%;
  height: auto;
  border: 5px solid red;
  box-shadow: 0 0 40px red;
  border-radius: 8px;
  z-index: 1;
}

.ghostClone {
  position: absolute;
  width: 150px;
  height: auto;
  z-index: 2;
  border: 2px solid red;
  border-radius: 10px;
  box-shadow: 0 0 15px red;
}
</style>
</head>
<body>

<video id="ghostVideo1" class="moving-video" autoplay muted loop>
  <source src="https://i.imgur.com/mqXClgB.mp4" type="video/mp4" />
</video>

<video id="ghostVideo2" class="moving-video" autoplay muted loop>
  <source src="https://i.imgur.com/a8c5UKe.mp4" type="video/mp4" />
</video>

<video id="sideVideo" autoplay muted loop>
  <source src="https://i.imgur.com/TxRVDla.mp4" type="video/mp4" />
</video>

<script>
const messages = [
 "??????",
  "?????",
  "??????????",
  "????",
  "???",
  "????",
  "????",
  "???"
];

for (let i = 0; i < 25; i++) {
  const el = document.createElement('div');
  el.className = 'glitch';
  el.style.left = Math.random() * (window.innerWidth - 200) + 'px';
  el.style.top = Math.random() * (window.innerHeight - 100) + 'px';
  el.textContent = messages[Math.floor(Math.random() * messages.length)];
  document.body.appendChild(el);
}

setInterval(() => {
  document.querySelectorAll('.glitch').forEach(el => {
    el.style.left = Math.random() * (window.innerWidth - 200) + 'px';
    el.style.top = Math.random() * (window.innerHeight - 100) + 'px';
    el.textContent = messages[Math.floor(Math.random() * messages.length)];
  });
}, 200);

for (let i = 0; i < 30; i++) {
  const eye = document.createElement('div');
  eye.className = 'eye';
  eye.style.left = Math.random() * window.innerWidth + 'px';
  const size = Math.random() * 40 + 60;
  eye.style.width = size + 'px';
  eye.style.height = size + 'px';
  eye.style.animationDuration = (Math.random() * 3 + 2) + 's';
  document.body.appendChild(eye);
}

// Fungsi gerak bebas yang lebih aman (agar video tidak keluar layar)
function moveVideo(video, speed) {
  // Pastikan posisi awal ada di dalam layar
  let x = Math.random() * (window.innerWidth - video.offsetWidth);
  let y = Math.random() * (window.innerHeight - video.offsetHeight);

  let dx = Math.random() < 0.5 ? 1 : -1;
  let dy = Math.random() < 0.5 ? 1 : -1;

  function step() {
    const vw = window.innerWidth - video.offsetWidth;
    const vh = window.innerHeight - video.offsetHeight;

    x += dx * speed;
    y += dy * speed;

    // Pantulkan jika kena batas layar
    if (x <= 0) {
      x = 0;
      dx = -dx;
    } else if (x >= vw) {
      x = vw;
      dx = -dx;
    }

    if (y <= 0) {
      y = 0;
      dy = -dy;
    } else if (y >= vh) {
      y = vh;
      dy = -dy;
    }

    video.style.left = x + 'px';
    video.style.top = y + 'px';

    requestAnimationFrame(step);
  }

  step();
}

// Jalankan video 1 & 2 dengan gerakan bebas
moveVideo(document.getElementById('ghostVideo2'), 2.0); // lambat
moveVideo(document.getElementById('ghostVideo1'), 10.0); // cepat

// Banyak video hantu tambahan
for (let i = 0; i < 10; i++) {
  const vid = document.createElement('video');
  vid.className = 'ghostClone';
  vid.autoplay = true;
  vid.muted = true;
  vid.loop = true;

  const source = document.createElement('source');
  source.src = "https://i.imgur.com/Qha3x9B.mp4";
  source.type = "video/mp4";
  vid.appendChild(source);

  document.body.appendChild(vid);

  const speed = Math.random() * 2 + 2.5; // 2.5 - 4.5
  moveVideo(vid, speed);
}
</script>

</body>
</html>
