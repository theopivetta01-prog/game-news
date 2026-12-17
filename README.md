<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>SNAKE - SONINKLI</title>
<style>
body{margin:0;background:#111;color:white;font-family:Arial;text-align:center}
h1{color:#4ade80;margin:10px}
#score{font-size:20px;margin:5px}
canvas{background:#000;border:3px solid #4ade80;border-radius:10px;max-width:95vw}
.btns{display:grid;grid-template-columns:60px 60px 60px;gap:8px;justify-content:center;margin:15px auto}
button{background:#4ade80;border:none;padding:18px 0;font-size:22px;border-radius:12px;font-weight:bold}
#start{background:#ffcc00;padding:12px 30px;font-size:18px;border-radius:20px;margin:10px}
</style>
</head>
<body>
<h1>🐍 SNAKE</h1>
<div id="score">Score : 0</div>
<canvas id="game" width="300" height="300"></canvas>
<br>
<button id="start" onclick="start()">▶ JOUER</button>
<div class="btns">
<div></div><button onclick="setDir(0,-1)">⬆️</button><div></div>
<button onclick="setDir(-1,0)">⬅️</button><button onclick="setDir(0,1)">⬇️</button><button onclick="setDir(1,0)">➡️</button>
</div>
<p>Utilise les flèches pour bouger !</p>
<script>
const c=document.getElementById('game');
const ctx=c.getContext('2d');
let snake,food,dx,dy,score,interval,playing=false;
function start(){
  snake=[{x:150,y:150},{x:130,y:150},{x:110,y:150}];
  dx=20;dy=0;score=0;playing=true;
  document.getElementById('score').innerText='Score : 0';
  placeFood();
  clearInterval(interval);
  interval=setInterval(draw,130);
}
function placeFood(){
  food={x:Math.floor(Math.random()*15)*20,y:Math.floor(Math.random()*15)*20};
}
function setDir(x,y){
  if(!playing) return;
  if(x===-dx/20 && y===-dy/20) return;
  dx=x*20;dy=y*20;
}
document.addEventListener('keydown',e=>{
  if(e.key==='ArrowUp') setDir(0,-1);
  if(e.key==='ArrowDown') setDir(0,1);
  if(e.key==='ArrowLeft') setDir(-1,0);
  if(e.key==='ArrowRight') setDir(1,0);
});
function draw(){
  ctx.fillStyle='black';ctx.fillRect(0,0,300,300);
  let head={x:snake[0].x+dx,y:snake[0].y+dy};
  if(head.x<0||head.x>=300||head.y<0||head.y>=300||snake.some(s=>s.x===head.x&&s.y===head.y)){
    clearInterval(interval);playing=false;alert('Game Over ! Score : '+score);return;
  }
  snake.unshift(head);
  if(head.x===food.x&&head.y===food.y){score+=10;document.getElementById('score').innerText='Score : '+score;placeFood();}
  else snake.pop();
  ctx.fillStyle='red';ctx.fillRect(food.x,food.y,18,18);
  ctx.fillStyle='#4ade80';
  snake.forEach(s=>ctx.fillRect(s.x,s.y,18,18));
}
placeFood();
</script>
</body>
</html>
