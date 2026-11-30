# Click-GD
Choose a level and click where you want; if the necessary clips are donated, you'll pass the level! 
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>DONATE A CLICK</title>
<style>
*{box-sizing:border-box}body{margin:0;background:#10131d;color:#fff;font-family:Arial,sans-serif;padding:20px}
main{max-width:520px;margin:auto;background:#1b2130;padding:22px;border-radius:18px}
h1{text-align:center;color:#9cff57;margin-top:4px}p{color:#c7cede}
input,select,button{width:100%;padding:13px;margin:7px 0;border:0;border-radius:10px;font-size:16px}
button{background:#9cff57;color:#111;font-weight:bold;cursor:pointer}
button:disabled{opacity:.45;cursor:not-allowed}
.progress{height:16px;background:#343d50;border-radius:20px;overflow:hidden}
#bar{height:100%;width:0;background:#9cff57;transition:width .2s}
#status{text-align:center;font-size:22px;font-weight:bold;margin:16px 0}
.small{font-size:12px;color:#9ca8bc}
li{margin:8px 0}
</style>
</head>
<body>
<main>
<h1>DONATE A CLICK</h1>
<p style="text-align:center">¡La comunidad completa el nivel, un clic a la vez!</p>
<label for="level">Nivel de ejemplo</label>
<select id="level">
<option value="LIMBO">LIMBO</option><option value="GRIEF">GRIEF</option>
<option value="BLOODBATH">BLOODBATH</option><option value="DEADLOCKED">DEADLOCKED</option>
</select>
<label for="player">Tu username</label>
<input id="player" maxlength="24" placeholder="Escribe tu username">
<div id="status">0 / 10 clics</div>
<div class="progress"><div id="bar"></div></div>
<button id="donate">DONAR 1 CLIC</button>
<button id="replay" style="background:#73839f;color:white">Ver mi clic (simulación)</button>
<div id="playback" class="small"></div>
<h3>Donadores</h3><ol id="donors"><li class="small">Todavía no hay donadores.</li></ol>
<p class="small">DEMO: guarda un clic por nivel en este navegador. No sincroniza entre personas ni verifica de forma segura el dispositivo. Para eso se necesita una base de datos y un servidor.</p>
</main>
<script>
const goal=10;
const level=document.getElementById('level');
const player=document.getElementById('player');
const status=document.getElementById('status');
const bar=document.getElementById('bar');
const donate=document.getElementById('donate');
const donors=document.getElementById('donors');
const playback=document.getElementById('playback');
function key(){return 'dac-'+level.value}
function load(){let data=JSON.parse(localStorage.getItem(key())||'{"donors":[],"done":false}');
let count=data.donors.length;status.textContent=count>=goal?'LEVEL COMPLETE!':`${count} / ${goal} clics`;
bar.style.width=Math.min(100,count/goal*100)+'%';
donors.innerHTML=data.donors.length?data.donors.map((n,i)=>`<li>${escapeHtml(n)} — clic #${i+1}</li>`).join(''):'<li class="small">Todavía no hay donadores.</li>';
donate.disabled=data.done||count>=goal;
donate.textContent=data.done?'YA DONASTE EN ESTE NIVEL':'DONAR 1 CLIC';
}
function escapeHtml(s){return s.replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));}
donate.onclick=()=>{let name=player.value.trim();if(!name){alert('Escribe tu username primero.');return}
let data=JSON.parse(localStorage.getItem(key())||'{"donors":[],"done":false}');
if(data.done||data.donors.length>=goal)return;
data.donors.push(name);data.done=true;localStorage.setItem(key(),JSON.stringify(data));load();};
level.onchange=()=>{playback.textContent='';load()};
document.getElementById('replay').onclick=()=>{let data=JSON.parse(localStorage.getItem(key())||'{"donors":[]}');playback.textContent=data.done?'Reproducción simulada: tu clic fue el #'+data.donors.length+'. No es gameplay real de Geometry Dash.':'Todavía no has donado un clic.'};
load();
</script>
</body></html>
