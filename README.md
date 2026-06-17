<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>달빛열차</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:sans-serif;
}

body{
background:#07111f;
color:white;
}

.screen{
padding:20px;
max-width:500px;
margin:auto;
}

h1{
text-align:center;
margin-bottom:20px;
}

input,select{

width:100%;
padding:12px;
margin-top:8px;
margin-bottom:15px;

border:none;
border-radius:10px;
}

button{

width:100%;
padding:15px;

border:none;
border-radius:12px;

font-size:18px;
cursor:pointer;
}

.ticket{

background:#f4e5c3;
color:black;

padding:20px;
border-radius:15px;

line-height:2;
}

.hidden{
display:none;
}

#journey{

height:100vh;
overflow:hidden;
position:relative;
}

.bg{

position:absolute;
top:0;
left:0;

width:100%;
height:100%;

background-image:url("https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=1200&h=800&fit=crop");
background-size:cover;
background-repeat:no-repeat;
background-position:center;

animation:move 40s linear infinite;
}

@keyframes move{

from{
transform:translateX(0);
}

to{
transform:translateX(-50%);
}

}

.overlay{

position:absolute;
top:0;
left:0;

width:100%;
height:100%;

background:rgba(0,0,0,.35);

display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
}

.timer{

font-size:70px;
font-weight:bold;
}

.destination{

margin-top:15px;
font-size:20px;
}

.arrival{

position:absolute;
top:0;
left:0;

width:100%;
height:100%;

display:none;

background-image:url("https://images.unsplash.com/photo-1571115177098-24ec42ed204d?w=1200&h=800&fit=crop");
background-size:cover;
background-position:center;

justify-content:center;
align-items:center;

text-align:center;
padding:30px;
}

.arrival-box{

background:rgba(0,0,0,.5);
padding:25px;
border-radius:20px;
}

</style>
</head>
<body>

<div id="setup" class="screen">

<h1>🚂 달빛열차</h1>

<label>공부 시간</label>

<select id="minutes">
<option value="25">25분</option>
<option value="50">50분</option>
<option value="90">90분</option>
</select>

<label>좌석</label>

<select id="seat">
<option>창가석</option>
<option>복도석</option>
<option>1인실</option>
</select>

<label>종착역</label>

<input
id="goal"
placeholder="예: 편입 합격역"
/>

<button onclick="createTicket()">
승차권 발급
</button>

<br><br>

<div
id="ticket"
class="ticket hidden">
</div>

<br>

<button
id="startBtn"
class="hidden"
onclick="startJourney()">

여행 시작
</button>

</div>

<div
id="journey"
class="hidden">

<div class="bg"></div>

<div class="overlay">

<div
id="timer"
class="timer">
25:00
</div>

<div
id="goalText"
class="destination">
</div>

</div>

<div
id="arrival"
class="arrival">

<div class="arrival-box">

<h1>🚉 도착</h1>

<p id="arrivalText"></p>

</div>

</div>

</div>

<script>

let duration = 25;
let destination = "";

function createTicket(){

duration =
document.getElementById("minutes").value;

const seat =
document.getElementById("seat").value;

destination =
document.getElementById("goal").value;

if(!destination){

alert("종착역을 입력해주세요");
return;
}

document.getElementById("ticket")
.classList.remove("hidden");

document.getElementById("startBtn")
.classList.remove("hidden");

document.getElementById("ticket").innerHTML =

`
<h2>🎫 승차권</h2>

━━━━━━━━━━

<br>

출발역 : 현재역

<br>

도착역 : ${destination}

<br>

좌석 : ${seat}

<br>

운행시간 : ${duration}분

<br>

━━━━━━━━━━
`;

}

function startJourney(){

document.getElementById("setup")
.style.display="none";

document.getElementById("journey")
.classList.remove("hidden");

document.getElementById("goalText")
.innerText=

"종착역 : " + destination;

let total =
duration * 60;

let current = total;

const timer =
document.getElementById("timer");

const interval =
setInterval(()=>{

current--;

const min =
String(
Math.floor(current/60)
).padStart(2,"0");

const sec =
String(
current%60
).padStart(2,"0");

timer.innerText =
min + ":" + sec;

if(current<=0){

clearInterval(interval);

document
.querySelector(".bg")
.style.animationPlayState =
"paused";

document
.getElementById("arrival")
.style.display="flex";

document
.getElementById("arrivalText")
.innerHTML =

`
${destination}에
한 걸음 더 가까워졌습니다.
`;

}

},1000);

}

</script>

</body>
</html>
