<!DOCTYPE html>  
<html>  
<head>  
<meta charset="UTF-8">  
<title>Space Idle</title>  
  
<link rel="manifest" href="manifest.json">  
  
<style>  
body {  
  background:#0b0f1a;  
  color:#00ffcc;  
  font-family:monospace;  
  text-align:center;  
}  
  
button {  
  margin:4px;  
  padding:6px;  
  border:1px solid #00ffcc;  
  background:#111;  
  color:#00ffcc;  
}  
  
button:hover {  
  background:#00ffcc;  
  color:#000;  
}  
</style>  
</head>  
  
<body>  
  
<h1>🚀 Space Idle</h1>  
  
<div>  
  <button onclick="tab='earth'">Earth</button>  
  <button onclick="tab='space'">Space</button>  
  <button onclick="tab='tech'">Tech</button>  
  <button onclick="tab='stats'">Stats</button>  
</div>  
  
<div id="game"></div>  
  
<script>  
let g = {  
  energy:50, maxEnergy:100,  
  metal:0, science:0,  
  
  miners:1, reactors:1, labs:0, batteries:0,  
  satellites:0,  
  
  activeMiners:1, activeLabs:0, activeSat:0,  
  
  costs:{miner:10, reactor:20, lab:50, battery:75, sat:100},  
  
  tech:{sat:false},  
  
  last:Date.now()  
};  
  
let tab="earth";  
  
// --- POWER ---  
function power(){  
  let prod=g.reactors*5;  
  let cons=g.activeMiners*1 + g.activeLabs*2 + g.activeSat*3;  
  
  let eff=1, state="normal";  
  
  if(cons>prod){  
    if(g.energy>0){  
      eff=prod/cons;  
      state="brownout";  
    }else{  
      eff=0;  
      state="blackout";  
    }  
  }  
  
  return {prod,cons,eff,state};  
}  
  
// --- LOOP ---  
setInterval(()=>{  
  let now=Date.now();  
  let dt=(now-g.last)/1000;  
  g.last=now;  
  
  let p=power();  
  
  g.energy += (p.prod - p.cons)*dt;  
  g.energy=Math.max(0,Math.min(g.energy,g.maxEnergy));  
  
  g.metal += g.activeMiners*p.eff*dt;  
  g.science += (g.activeLabs + g.activeSat*2)*p.eff*dt;  
  
  g._p=p;  
  
  draw();  
},100);  
  
// --- ACTIONS ---  
function buy(t){  
  if(g.metal>=g.costs[t]){  
    g.metal-=g.costs[t];  
    g[t+"s"]++;  
    if(t==="miner") g.activeMiners++;  
    if(t==="lab") g.activeLabs++;  
    if(t==="sat") g.activeSat++;  
    if(t==="battery") g.maxEnergy+=50;  
  
    g.costs[t]*=1.2;  
  }  
}  
  
function toggle(type){  
  let key="active"+type;  
  let total= type==="Sat" ? g.satellites : g[type.toLowerCase()+"s"];  
  g[key]=g[key]?0:total;  
}  
  
// --- DRAW ---  
function draw(){  
  let p=g._p||{};  
  let html="";  
  
  if(tab==="earth"){  
    html+=`  
    <p>Energy ${g.energy.toFixed(0)}/${g.maxEnergy}</p>  
    <p>Metal ${g.metal.toFixed(0)}</p>  
    <p>Science ${g.science.toFixed(0)}</p>  
  
    <p style="color:${p.state==="normal"?"lime":p.state==="brownout"?"orange":"red"}">  
    ${p.state||"normal"}  
    </p>  
  
    Miner (${g.costs.miner.toFixed(0)})  
    <button onclick="buy('miner')">Buy</button>  
    (${g.activeMiners}/${g.miners})  
    <button onclick="toggle('Miners')">ON/OFF</button><br>  
  
    Reactor (${g.costs.reactor.toFixed(0)})  
    <button onclick="buy('reactor')">Buy</button>  
    (${g.reactors})<br>  
  
    Lab (${g.costs.lab.toFixed(0)})  
    <button onclick="buy('lab')">Buy</button>  
    (${g.activeLabs}/${g.labs})  
    <button onclick="toggle('Labs')">ON/OFF</button><br>  
  
    Battery (${g.costs.battery.toFixed(0)})  
    <button onclick="buy('battery')">Buy</button>  
    (${g.batteries})  
    `;  
  }  
  
  if(tab==="space"){  
    html+=`  
    Satellites (${g.activeSat}/${g.satellites})<br>  
    ${  
      g.tech.sat  
      ? `<button onclick="buy('sat')">Buy Satellite (${g.costs.sat.toFixed(0)})</button>  
         <button onclick="toggle('Sat')">ON/OFF</button>`  
      : `<button onclick="unlock()">Unlock Satellites (500 science)</button>`  
    }  
    `;  
  }  
  
  if(tab==="tech"){  
    html+=`  
    <button onclick="unlock()">Unlock Satellites (500 science)</button>  
    `;  
  }  
  
  if(tab==="stats"){  
    html+=`  
    Metal/sec ${(g.activeMiners*(p.eff||1)).toFixed(2)}<br>  
    Science/sec ${((g.activeLabs+g.activeSat*2)*(p.eff||1)).toFixed(2)}<br>  
    Efficiency ${((p.eff||1)*100).toFixed(0)}%  
    `;  
  }  
  
  document.getElementById("game").innerHTML=html;  
}  
  
function unlock(){  
  if(g.science>=500){  
    g.science-=500;  
    g.tech.sat=true;  
  }  
}  
  
// SAVE  
setInterval(()=>localStorage.setItem("save",JSON.stringify(g)),3000);  
  
let s=localStorage.getItem("save");  
if(s) g=JSON.parse(s);  
  
draw();  
  
// PWA  
if("serviceWorker" in navigator){  
  navigator.serviceWorker.register("sw.js");  
}  
</script>  
  
</body>  
</html>  
