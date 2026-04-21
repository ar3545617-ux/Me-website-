<!DOCTYPE html>
<html>
<head>
<title>Brazilian AI Sensi Generator PRO</title>

<style>
body{
  margin:0;
  font-family:Arial;
  background:#020617;
  color:white;
  display:flex;
  justify-content:center;
  align-items:center;
  height:100vh;
}

/* MAIN BOX */
.container{
  width:90%;
  max-width:350px;
  background:#020617;
  border-radius:20px;
  padding:20px;
  box-shadow:0 0 25px #00f7ff44;
  border:1px solid #00f7ff33;
}

/* TITLE */
h2{
  text-align:center;
  color:#00f7ff;
  text-shadow:0 0 10px #00f7ff;
}

/* INPUTS */
input{
  width:100%;
  padding:12px;
  margin:10px 0;
  border-radius:12px;
  border:none;
  outline:none;
  background:#0f172a;
  color:white;
  box-shadow:0 0 8px #00f7ff22 inset;
}

/* BUTTON */
button{
  width:100%;
  padding:12px;
  margin-top:10px;
  border:none;
  border-radius:12px;
  background:#00f7ff;
  color:#020617;
  font-weight:bold;
  box-shadow:0 0 15px #00f7ff;
  cursor:pointer;
}

button:hover{
  background:#22c55e;
  box-shadow:0 0 20px #22c55e;
}

/* RESULT BOX */
.result{
  margin-top:15px;
  padding:15px;
  border-radius:12px;
  background:#0f172a;
  box-shadow:0 0 15px #00f7ff33;
  font-size:15px;
}
</style>

</head>

<body>

<div class="container">

<h2>🔥 PRO GAMER SENSI</h2>

<input type="text" id="device" placeholder="Enter Mobile Name">
<input type="number" id="processor" placeholder="Processor (e.g. 7300)">
<input type="number" id="storage" placeholder="Storage (GB)">
<input type="number" id="fps" placeholder="FPS (30/60/90)">
<input type="number" id="dpi" placeholder="DPI (300–500)">
<input type="number" id="ram" placeholder="RAM (GB)">
<input type="number" id="fire" placeholder="Fire Button % (e.g. 35)">

<button onclick="generate()">⚡ Generate Sensi</button>

<div class="result" id="output"></div>

</div>

<script>
function generate(){

let score = 140;

// DEVICE
let device = document.getElementById("device").value.toLowerCase();
if(device.includes("iphone")) score += 15;
if(device.includes("samsung")) score += 10;
if(device.includes("vivo")) score += 6;
if(device.includes("realme")) score += 6;
if(device.includes("xiaomi") || device.includes("redmi")) score += 5;

// PROCESSOR
let proc = parseInt(document.getElementById("processor").value) || 6000;
if(proc >= 8000) score += 25;
else if(proc >= 7000) score += 18;
else if(proc >= 6000) score += 10;
else score -= 10;

// STORAGE
let storage = parseInt(document.getElementById("storage").value) || 128;
if(storage >= 128) score += 5;

// FPS
let fps = parseInt(document.getElementById("fps").value) || 60;
if(fps >= 90) score += 25;
else if(fps >= 60) score += 15;
else score -= 10;

// DPI
let dpi = parseInt(document.getElementById("dpi").value) || 380;
if(dpi >= 400) score += 6;
else score -= 6;

// RAM
let ram = parseInt(document.getElementById("ram").value) || 6;
if(ram >= 8) score += 10;
else score -= 5;

// FIRE BUTTON
let fire = parseInt(document.getElementById("fire").value) || 50;
if(fire <= 40) score += 8;
else if(fire <= 70) score += 0;
else score -= 8;

// FINAL CURVE
let general = score;
let red = score - 12;
let scope2 = score - 26;
let scope4 = score - 42;
let sniper = score - 70;
let free = score - 50;

function cap(x){
  return Math.max(0, Math.min(200, Math.round(x)));
}

document.getElementById("output").innerHTML = `
🔥 <b>BRAZILIAN PRO SENSI</b><br><br>

General: ${cap(general)}<br>
Red Dot: ${cap(red)}<br>
2x Scope: ${cap(scope2)}<br>
4x Scope: ${cap(scope4)}<br>
Sniper: ${cap(sniper)}<br>
Free Look: ${cap(free)}<br><br>

📱 ${device.toUpperCase()} | 🎯 Fire: ${fire}%
`;

}
</script>

</body>
</html>
