<!DOCTYPE html>
<html lang="mr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Tennis Cricket Scoreboard</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#071323;color:white;font-family:Arial,sans-serif}
header{text-align:center;padding:18px;background:#102b46}
h1{margin:0;color:#ffd34e;font-size:30px}
main{max-width:1000px;margin:auto;padding:15px}
.panel{background:#10243a;padding:16px;border-radius:12px;margin:12px 0}
input{padding:12px;width:45%;margin:5px;background:#071323;color:white;border:1px solid #54718c;border-radius:6px}
button{padding:13px 17px;margin:5px;border:0;border-radius:7px;font-weight:bold;background:#ffd34e;color:#071323;font-size:16px}
button.extra{background:#4aa3df;color:white}
button.danger{background:#d94444;color:white}
.score{text-align:center;font-size:48px;font-weight:bold;color:#ffd34e}
.info{text-align:center;font-size:20px;margin:10px}
.controls{text-align:center}
#balls span{display:inline-block;background:#234663;padding:9px;border-radius:50%;margin:4px;min-width:35px}
#overlay{display:none}
body.display{background:transparent}
body.display header,body.display .controls,body.display #setup,body.display #admin{display:none}
body.display #overlay{display:block;background:linear-gradient(110deg,#06182b,#123e54);border:3px solid #ffd34e;border-radius:14px;padding:18px;text-align:center}
body.display .score{font-size:68px}
body.display h2{font-size:28px;margin:8px}
body.display .info{font-size:25px}
body.display #balls span{font-size:20px}
</style>
</head>
<body>
<header><h1>🏏 TENNIS CRICKET</h1></header>
<main>
<section id="setup" class="panel">
<h2>Match Setup</h2>
<input id="teamA" placeholder="Team A name" value="TEAM A">
<input id="teamB" placeholder="Team B name" value="TEAM B">
<input id="oversLimit" type="number" min="1" max="50" value="6" placeholder="Overs">
<button onclick="startMatch()">START MATCH</button>
</section>

<section id="overlay">
<h2 id="displayTeams">TEAM A vs TEAM B</h2>
<div class="score" id="displayScore">0/0</div>
<div class="info" id="displayOvers">0.0 Overs</div>
<div class="info" id="displayTarget">1st Innings</div>
<div class="info" id="displayBatsmen">Batting: —</div>
<div class="info" id="displayBowler">Bowling: —</div>
<div id="balls"></div>
</section>

<section id="admin" class="panel">
<h2 id="matchTitle">TEAM A vs TEAM B</h2>
<div class="score" id="score">0/0</div>
<div class="info" id="overs">Overs: 0.0</div>
<div class="info" id="extras">Extras: 0</div>
<div class="info" id="target">First Innings</div>
<div class="controls">
<button onclick="addRun(0)">DOT</button>
<button onclick="addRun(1)">1 RUN</button>
<button onclick="addRun(2)">2 RUN</button>
<button onclick="addRun(3)">3 RUN</button>
<button onclick="addRun(4)">FOUR</button>
<button onclick="addRun(6)">SIX</button>
</div>
<div class="controls">
<button class="extra" onclick="extraRun('WD')">WIDE +1</button>
<button class="extra" onclick="extraRun('NB')">NO BALL +1</button>
<button class="extra" onclick="extraRun('B')">BYE +1</button>
<button class="extra" onclick="extraRun('LB')">LEG BYE +1</button>
<button class="danger" onclick="wicket()">WICKET</button>
</div>
<div class="controls">
<button class="extra" onclick="undo()">↶ UNDO</button>
<button class="danger" onclick="resetMatch()">RESET MATCH</button>
</div>
<p>Recent balls:</p>
<div id="recent"></div>
</section>
</main>
<script>
let s={
a:"TEAM A",b:"TEAM B",limit:6,innings:1,
runs:0,wickets:0,legal:0,extras:0,
balls:[],history:[],target:0,done:false
};
function save(){localStorage.setItem("tennisScore",JSON.stringify(s));render()}
function startMatch(){
s.a=document.getElementById("teamA").value||"TEAM A";
s.b=document.getElementById("teamB").value||"TEAM B";
s.limit=Math.max(1,Number(document.getElementById("oversLimit").value)||6);
s.innings=1;s.runs=0;s.wickets=0;s.legal=0;s.extras=0;
s.balls=[];s.history=[];s.target=0;s.done=false;save();
}
function snapshot(){s.history.push(JSON.stringify({...s,history:[]}))}
function addRun(n){
if(s.done||s.legal>=s.limit*6)return;
snapshot();s.runs+=n;s.legal++;s.balls.push(n===0?"•":String(n));checkEnd();save();
}
function extraRun(type){
if(s.done)return;
snapshot();
if(type==="WD"||type==="NB"){s.runs++;s.extras++;s.balls.push(type)}
else{s.runs++;s.extras++;s.legal++;s.balls.push(type)}
checkEnd();save();
}
function wicket(){
if(s.done||s.legal>=s.limit*6)return;
snapshot();s.wickets++;s.legal++;s.balls.push("W");checkEnd();save();
}
function checkEnd(){
if(s.innings===2&&s.runs>=s.target){s.done=true;return}
if(s.wickets>=10||s.legal>=s.limit*6){
if(s.innings===1){s.target=s.runs+1;s.innings=2;s.runs=0;s.wickets=0;s.legal=0;s.extras=0;s.balls=[]}
else{s.done=true}
}
}
function undo(){
if(!s.history.length)return;
let old=JSON.parse(s.history.pop());old.history=s.history;s=old;save();
}
function resetMatch(){
if(!confirm("Reset full match?"))return;
s={a:s.a,b:s.b,limit:s.limit,innings:1,runs:0,wickets:0,legal:0,extras:0,balls:[],history:[],target:0,done:false};save();
}
function render(){
let team=s.innings===1?s.a:s.b;
let other=s.innings===1?s.b:s.a;
let ov=Math.floor(s.legal/6)+"."+(s.legal%6);
let score=s.runs+"/"+s.wickets;
let title=team+" vs "+other;
document.getElementById("matchTitle").textContent=title;
document.getElementById("score").textContent=score;
document.getElementById("overs").textContent="Overs: "+ov+" / "+s.limit;
document.getElementById("extras").textContent="Extras: "+s.extras;
document.getElementById("target").textContent=s.innings===1?"First Innings": "Target: "+s.target+" | Need "+Math.max(0,s.target-s.runs)+" runs";
document.getElementById("displayTeams").textContent=title;
document.getElementById("displayScore").textContent=score;
document.getElementById("displayOvers").textContent=ov+" Overs";
document.getElementById("displayTarget").textContent=s.innings===1?"1st Innings":"Target: "+s.target;
document.getElementById("recent").innerHTML=s.balls.slice(-12).map(x=>"<span>"+x+"</span>").join(" ");
document.getElementById("balls").innerHTML=s.balls.slice(-6).map(x=>"<span>"+x+"</span>").join(" ");
}
const params=new URLSearchParams(location.search);
if(params.get("display")==="1"){document.body.classList.add("display")}
try{let old=localStorage.getItem("tennisScore");if(old)s=JSON.parse(old)}catch(e){}
window.addEventListener("storage",e=>{if(e.key==="tennisScore"&&e.newValue){s=JSON.parse(e.newValue);render()}});
render();
</script>
</body>
</html>                                                                   
