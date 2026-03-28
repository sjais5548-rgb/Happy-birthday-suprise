# Happy-birthday-suprise
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ananta 🎂</title>

<style>
body {
    margin: 0;
    font-family: Arial;
    text-align: center;
    background: black;
    color: white;
    overflow: hidden;
}

#intro {
    position: fixed;
    width: 100%;
    height: 100%;
    background: black;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 25px;
    z-index: 10;
    cursor: pointer;
}

#main {
    display: none;
    margin-top: 50px;
}

#cakeBox {
    position: relative;
    width: 150px;
    height: 150px;
    margin: 20px auto;
    cursor: pointer;
}

#cakeLeft, #cakeRight {
    position: absolute;
    font-size: 80px;
    transition: all 0.5s ease;
}

#cakeLeft { left: 0; }
#cakeRight { right: 0; }

#knife {
    position: absolute;
    left: 50%;
    top: -20px;
    transform: translateX(-50%);
    font-size: 40px;
    transition: top 0.5s ease;
}

.heart {
    position: fixed;
    font-size: 20px;
    animation: fall linear infinite;
}

@keyframes fall {
    to { transform: translateY(100vh); }
}

.fire {
    position: fixed;
    width: 5px;
    height: 5px;
    background: white;
    border-radius: 50%;
}

.chatbox {
    width: 80%;
    margin: auto;
    background: #111;
    padding: 10px;
    border-radius: 10px;
    text-align: left;
}

.msg { margin:5px; padding:8px; border-radius:8px; max-width:70%; }
.me { background:#25D366; margin-left:auto; }
.other { background:#333; }

button {
    margin-top:15px;
    padding:10px 20px;
    border:none;
    border-radius:20px;
    background:red;
    color:white;
}
</style>
</head>

<body>

<div id="intro" onclick="startApp()">
👉 Tap to open Ananta's surprise 😏💖
</div>

<div id="main">

<h1>🥛🎂 Happy Birthday Ananta 😂</h1>

<p id="msg"></p>

<div id="cakeBox">
    <div id="cakeLeft">🎂</div>
    <div id="cakeRight">🎂</div>
    <div id="knife">🔪</div>
</div>

<p>Tap cake to cut 🎂</p>

<div class="chatbox">
<div class="msg other">Happy Birthday 🎂</div>
<div class="msg me">She drank too much milk 💀🥛</div>
<div class="msg other">Again?? 😭😂</div>
<div class="msg me">Milky Drunky Queen 👑😂</div>
</div>

<button onclick="secret()">Open Secret 💌</button>
<p id="secretMsg"></p>

<p>From: <b>Sj ❤️</b></p>

</div>

<audio id="music" loop>
<source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-6.mp3">
</audio>

<script>
function startApp(){
    document.getElementById("intro").style.display="none";
    document.getElementById("main").style.display="block";
    document.getElementById("music").play();
    type();
}

let text="Ananta 😏💖 You are special... Stay happy always 💕";
let i=0;
function type(){
    if(i<text.length){
        document.getElementById("msg").innerHTML+=text.charAt(i);
        i++;
        setTimeout(type,40);
    }
}

let done=false;
document.getElementById("cakeBox").onclick=function(){
if(done) return;
done=true;

document.getElementById("knife").style.top="50px";

setTimeout(()=>{
document.getElementById("cakeLeft").style.transform="translateX(-40px)";
document.getElementById("cakeRight").style.transform="translateX(40px)";
explode();
},300);
};

function explode(){
for(let i=0;i<50;i++){
let h=document.createElement("div");
h.classList.add("heart");
h.innerHTML="💖";
h.style.left=Math.random()*100+"vw";
h.style.animationDuration=(Math.random()*3+2)+"s";
document.body.appendChild(h);
setTimeout(()=>h.remove(),4000);
}
firework();
}

function firework(){
for(let i=0;i<30;i++){
let f=document.createElement("div");
f.classList.add("fire");
f.style.left="50%";
f.style.top="50%";
f.style.transform=`translate(${Math.random()*200-100}px,${Math.random()*200-100}px)`;
document.body.appendChild(f);
setTimeout(()=>f.remove(),1000);
}
}

function secret(){
document.getElementById("secretMsg").innerHTML=
"Okay real talk 😏💖<br>You matter to me a lot... Stay forever ❤️";
}
</script>

</body>
</html>
