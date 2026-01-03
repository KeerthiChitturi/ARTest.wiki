<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Camera Wayfinding AR</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body { margin:0; background:#000; font-family:Arial; }
video, canvas {
  position:fixed; top:0; left:0;
  width:100vw; height:100vh;
  object-fit:cover;
}
#ui {
  position:fixed; bottom:10px; left:50%;
  transform:translateX(-50%);
  background:rgba(255,255,255,0.95);
  padding:10px;
  border-radius:10px;
  width:90%;
  max-width:360px;
}
button, input, select {
  width:100%;
  margin:4px 0;
  padding:6px;
}
</style>
</head>
<body>

<video id="video" autoplay playsinline></video>
<canvas id="canvas"></canvas>

<div id="ui">
  <button onclick="capture()">Capture Image</button>

  <input id="pointName" placeholder="Point name (OPD / ICU)">
  <button onclick="savePoint()">Save Point</button>

  <select id="from"></select>
  <select id="to"></select>
  <button onclick="findPath()">Find Path</button>
</div>

<script>
const video = document.getElementById("video");
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");

let bgImage = null;
let clickPoint = null;
let points = [];
let path = [];

navigator.mediaDevices.getUserMedia({
  video: { facingMode: "environment" }
}).then(stream => video.srcObject = stream);

function resize() {
  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;
}
resize();
window.onresize = resize;

/* STEP 1: CAPTURE IMAGE */
function capture() {
  ctx.drawImage(video, 0, 0, canvas.width, canvas.height);
  bgImage = ctx.getImageData(0,0,canvas.width,canvas.height);
}

/* STEP 2: TAP TO SELECT POINT */
canvas.addEventListener("click", e => {
  clickPoint = { x:e.offsetX, y:e.offsetY };
  redraw();

  // visual feedback
  ctx.strokeStyle = "yellow";
  ctx.lineWidth = 2;
  ctx.beginPath();
  ctx.arc(clickPoint.x, clickPoint.y, 10, 0, Math.PI*2);
  ctx.stroke();
});

/* STEP 3: SAVE POINT */
function savePoint() {
  if (!clickPoint) return alert("Tap on image first");

  const name = pointName.value.trim();
  if (!name) return alert("Enter point name");

  points.push({ id:name, x:clickPoint.x, y:clickPoint.y });

  from.add(new Option(name,name));
  to.add(new Option(name,name));

  clickPoint = null;
  pointName.value = "";
  redraw();
}

/* STEP 4: PATHFINDING */
function findPath() {
  const a = points.find(p=>p.id===from.value);
  const b = points.find(p=>p.id===to.value);
  if (!a || !b) return;

  // Simple routing (foundation for A*)
  path = [a, b];
  redraw();
}

/* DRAW EVERYTHING */
function redraw() {
  if (bgImage) ctx.putImageData(bgImage,0,0);
  else ctx.clearRect(0,0,canvas.width,canvas.height);

  // points
  points.forEach(p=>{
    ctx.fillStyle="red";
    ctx.beginPath();
    ctx.arc(p.x,p.y,6,0,Math.PI*2);
    ctx.fill();
    ctx.fillText(p.id,p.x+8,p.y);
  });

  // path
  if (path.length === 2) {
    ctx.strokeStyle="lime";
    ctx.lineWidth=4;
    ctx.beginPath();
    ctx.moveTo(path[0].x,path[0].y);
    ctx.lineTo(path[1].x,path[1].y);
    ctx.stroke();
  }
}
</script>

</body>
</html>
