# -storage-emulated-0-Download-3.2
Есть режима охраник и за роза
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>FNAF Роза 3.2</title>
<style>
body{margin:0;background:black;color:white;text-align:center;font-family:Arial;}
#menu, #game{position:absolute;width:100%;height:100%;}
#menu{display:flex;flex-direction:column;justify-content:center;align-items:center;}
#game{display:none;}
#office{height:300px;background:#222;position:relative;overflow:hidden;}
#door{
position:absolute;
right:-120px;
top:0;
width:120px;
height:100%;
background:brown;
transition:0.3s;
}
#roza{
position:absolute;
bottom:0;
left:20px;
width:70px; /* маленькая */
display:none;
}
button{padding:8px;margin:5px;}
#controls{margin-top:10px;}
</style>
</head>
<body>

<div id="menu">
<h1>FNAF Роза 3.2</h1>
<button onclick="startGuard()">Играть за охранника</button>
<button onclick="startRoza()">Играть за Розу</button>
</div>

<div id="game">
<h2 id="modeText"></h2>

<div id="office">
<div id="door"></div>
<img id="roza" src="https://avatars.mds.yandex.net/i?id=07e7a432dcd738574dc41a8c203274d4_l-4113845-images-thumbs&n=13">
</div>

<h3 id="roomText"></h3>

<div id="controls">
<button id="doorBtn" onclick="toggleDoor()">Закрыть дверь</button>
<button id="leftBtn" onclick="goLeft()">← Уходить</button>
<button id="rightBtn" onclick="goRight()">→ Идти</button>
<button id="attackBtn" onclick="attack()">Атаковать</button>
</div>

<h2 id="status"></h2>
</div>

<script>
let mode="";
let doorClosed=false;
let rozaRoom="kitchen";
let gameOver=false;

// Комнаты
const rooms=["kitchen","hall","office"];

function startGuard(){
mode="guard";
startGame("Режим охранника");
document.getElementById("moveBtn")?.remove();
document.getElementById("leftBtn").style.display="none";
document.getElementById("rightBtn").style.display="none";
document.getElementById("attackBtn").style.display="none";
}

function startRoza(){
mode="roza";
startGame("Режим Розы");
document.getElementById("doorBtn").style.display="none";
document.getElementById("leftBtn").style.display="inline";
document.getElementById("rightBtn").style.display="inline";
document.getElementById("attackBtn").style.display="inline";
}

function startGame(text){
document.getElementById("menu").style.display="none";
document.getElementById("game").style.display="block";
document.getElementById("modeText").innerHTML=text;
updateRoom();
if(mode=="guard") setInterval(guardLoop,3000);
}

function toggleDoor(){
doorClosed=!doorClosed;
document.getElementById("door").style.right=doorClosed?"0":"-120px";
document.getElementById("status").innerHTML=
doorClosed?"🚪 Дверь закрыта":"🚪 Дверь открыта";
}

// Режим охранника — Роза ходит сама
function guardLoop(){
if(gameOver) return;

if(rozaRoom=="kitchen") rozaRoom="hall";
else if(rozaRoom=="hall") rozaRoom="office";

updateRoom();

if(rozaRoom=="office"){
document.getElementById("roza").style.display="block";

setTimeout(()=>{
if(!doorClosed){
document.getElementById("status").innerHTML="😱 Роза напала!";
lose("Роза напала!");
} 
},3000);
}
}

// Режим Розы — кнопки движения
function goLeft(){
if(gameOver) return;
let idx=rooms.indexOf(rozaRoom);
if(idx>0) rozaRoom=rooms[idx-1];
updateRoom();
}

function goRight(){
if(gameOver) return;
let idx=rooms.indexOf(rozaRoom);
if(idx<rooms.length-1) rozaRoom=rooms[idx+1];
updateRoom();
}

// Атака Розы
function attack(){
if(gameOver) return;
if(rozaRoom!="office"){
document.getElementById("status").innerHTML="Ты не в офисе!";
return;
}

// Бот охранник может закрыть дверь
if(Math.random()<0.6){
doorClosed=true;
document.getElementById("door").style.right="0";
document.getElementById("status").innerHTML="🤖 Бот закрыл дверь!";
setTimeout(()=>lose("Ты не смог пройти!"),2000);
}else{
win("🐶 Ты победил охранника!");
}
}

// Обновление комнаты
function updateRoom(){
let name="";
if(rozaRoom=="kitchen"){
name="Кухня";
document.getElementById("roza").style.display=mode=="roza"?"block":"none";
}
if(rozaRoom=="hall"){
name="Коридор";
document.getElementById("roza").style.display=mode=="roza"?"block":"none";
}
if(rozaRoom=="office"){
name="Офис";
document.getElementById("roza").style.display="block";
}
document.getElementById("roomText").innerHTML="Локация: "+name;
}

function lose(text){
document.body.style.background="darkred";
document.getElementById("status").innerHTML=text;
gameOver=true;
}

function win(text){
document.body.style.background="darkgreen";
document.getElementById("status").innerHTML=text;
gameOver=true;
}
</script>

</body>
</html>
