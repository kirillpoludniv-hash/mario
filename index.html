<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>Марио</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent;user-select:none;-webkit-user-select:none}
html,body{height:100%;overflow:hidden;background:#000;font-family:-apple-system,sans-serif}
canvas{display:block;width:100vw;height:100vh;touch-action:none}
#hud{position:fixed;top:0;left:0;right:0;padding:calc(10px + env(safe-area-inset-top)) 12px 8px;display:flex;justify-content:space-between;color:#fff;font-weight:800;font-size:14px;text-shadow:2px 2px 0 #000;z-index:5;pointer-events:none;font-variant-numeric:tabular-nums}
#hud span{background:rgba(0,0,0,.35);padding:4px 10px;border-radius:14px}
#menu{position:fixed;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:14px;background:rgba(0,0,0,.8);color:#fff;z-index:10;text-align:center;padding:20px}
#menu h1{font-size:30px;text-shadow:2px 2px 0 #c00}
button{padding:15px 36px;font-size:17px;font-weight:800;background:#e52521;color:#fff;border:3px solid #fff;border-radius:12px;box-shadow:0 5px 0 #8b0000}
button:active{transform:translateY(3px);box-shadow:0 2px 0 #8b0000}
button.blue{background:#2a5fd0;box-shadow:0 5px 0 #1a3fa0}
button.blue:active{box-shadow:0 2px 0 #1a3fa0}
#ctrl{position:fixed;inset:0;pointer-events:none;z-index:6;display:none}
#ctrl.show{display:block}
.pad{position:absolute;bottom:calc(18px + env(safe-area-inset-bottom));display:flex;gap:12px}
#padL{left:16px}#padR{right:16px}
.tbtn{pointer-events:auto;width:68px;height:68px;border-radius:50%;background:rgba(0,0,0,.4);border:2px solid rgba(255,255,255,.4);color:#fff;font-size:28px;font-weight:900;display:flex;align-items:center;justify-content:center}
.tbtn:active{background:rgba(255,255,255,.35);transform:scale(.92)}
#jump{width:86px;height:86px;font-size:34px;background:rgba(229,37,33,.5)}
#jump:active{background:rgba(255,90,60,.7)}
.hidden{display:none!important}
</style>
</head>
<body>
<canvas id="game"></canvas>
<div id="hud"><span>🪙 <b id="coins">0</b></span><span>⭐ <b id="score">0</b></span><span>🏆 <b id="best">0</b></span></div>
<div id="menu"></div>
<div id="ctrl">
  <div class="pad" id="padL"><div class="tbtn" id="left">◀</div><div class="tbtn" id="right">▶</div></div>
  <div class="pad" id="padR"><div class="tbtn" id="jump">⬆</div></div>
</div>
<script>
const cv=document.getElementById('game'),ctx=cv.getContext('2d');
const menu=document.getElementById('menu'),ctrl=document.getElementById('ctrl');
let W,H,GY,face=null,run=false,over=false,score=0,coins=0,total=+localStorage.mario_coins||0;
let best=+localStorage.mario_best||0;
document.getElementById('best').textContent=best;
function resize(){const d=Math.min(devicePixelRatio||1,2);W=innerWidth;H=innerHeight;cv.width=W*d;cv.height=H*d;cv.style.width=W+'px';cv.style.height=H+'px';ctx.setTransform(d,0,0,d,0,0);GY=H*.78;}
addEventListener('resize',resize);resize();
let ac=null;
function initAudio(){if(!ac)ac=new (window.AudioContext||window.webkitAudioContext)()}
function beep(f,dur,type='square',vol=.12,slide=0){if(!ac)return;const o=ac.createOscillator(),g=ac.createGain();o.type=type;o.frequency.setValueAtTime(f,ac.currentTime);if(slide)o.frequency.exponentialRampToValueAtTime(Math.max(20,f+slide),ac.currentTime+dur);g.gain.setValueAtTime(vol,ac.currentTime);g.gain.exponentialRampToValueAtTime(.0001,ac.currentTime+dur);o.connect(g);g.connect(ac.destination);o.start();o.stop(ac.currentTime+dur);}
const sf=localStorage.mario_face;if(sf){const im=new Image();im.onload=()=>{face=im;};im.src=sf;}
let p,obs,coinsArr,parts,speed,dist,spawnT,coinT,shake,invuln,groundOff;
function reset(){p={x:90,y:GY,w:34,h:46,vy:0,onGround:true,jumps:0,tx:90};obs=[];coinsArr=[];parts=[];speed=5;dist=0;spawnT=60;coinT=40;shake=0;invuln=0;groundOff=0;score=0;coins=0;over=false;run=true;document.getElementById('coins').textContent=0;document.getElementById('score').textContent=0;}
function jump(){if(!run||over)return;if(p.onGround){p.vy=-17;p.onGround=false;p.jumps=1;beep(420,.12,'square',.12,380);}else if(p.jumps<2){p.vy=-14;p.jumps=2;beep(620,.1,'square',.1,300);}}
function gameOver(){run=false;over=true;beep(140,.4,'sawtooth',.2,-100);if(Math.floor(score)>best){best=Math.floor(score);localStorage.mario_best=best;document.getElementById('best').textContent=best;}localStorage.mario_coins=total;showMenu('💀 ИГРА ОКОНЧЕНА','Счёт: '+Math.floor(score)+' · Монет: '+coins);}
function showMenu(title,sub){menu.classList.remove('hidden');ctrl.classList.remove('show');menu.innerHTML='<h1>'+(title||'🍄 МАРИО')+'</h1>'+(sub?'<p style="opacity:.9">'+sub+'</p>':'')+'<button id="play">ИГРАТЬ</button><button class="blue" id="faceBtn">'+(face?'📷 СМЕНИТЬ ЛИЦО':'📷 ЗАГРУЗИТЬ ЛИЦО')+'</button>'+(face?'<button class="blue" id="clearFace">❌ УБРАТЬ ЛИЦО</button>':'')+'<p style="font-size:12px;opacity:.6">Управление: ◀ ▶ сбоку, ⬆ прыжок<br>Или тап по экрану</p>';document.getElementById('play').onclick=()=>{initAudio();if(ac.state==='suspended')ac.resume();menu.classList.add('hidden');ctrl.classList.add('show');reset();};document.getElementById('faceBtn').onclick=pickFace;const cf=document.getElementById('clearFace');if(cf)cf.onclick=()=>{face=null;localStorage.removeItem('mario_face');showMenu();};}
function pickFace(){const inp=document.createElement('input');inp.type='file';inp.accept='image/*';inp.style.display='none';inp.onchange=()=>{const f=inp.files&&inp.files[0];if(!f)return;const r=new FileReader();r.onload=()=>{const im=new Image();im.onload=()=>{const s=256,c=document.createElement('canvas');c.width=s;c.height=s;const x=c.getContext('2d');const m=Math.min(im.width,im.height);x.drawImage(im,(im.width-m)/2,(im.height-m)/2,m,m,0,0,s,s);x.globalCompositeOperation='destination-in';x.beginPath();x.arc(s/2,s/2,s/2,0,Math.PI*2);x.fill();const url=c.toDataURL('image/png');try{localStorage.mario_face=url;}catch(e){alert('Фото слишком большое');return;}const out=new Image();out.onload=()=>{face=out;showMenu();};out.src=url;};im.src=r.result;};r.readAsDataURL(f);};document.body.appendChild(inp);inp.click();setTimeout(()=>inp.remove(),1000);}
let mL=false,mR=false;
function hold(el,down,up){let a=false;const d=e=>{e.preventDefault();e.stopPropagation();if(a)return;a=true;el.style.background='rgba(255,255,255,.35)';down();};const u=()=>{if(!a)return;a=false;el.style.background='';up&&up();};el.addEventListener('touchstart',d,{passive:false});el.addEventListener('touchend',u);el.addEventListener('touchcancel',u);el.addEventListener('mousedown',d);el.addEventListener('mouseup',u);el.addEventListener('mouseleave',u);}
const bl=document.getElementById('left'),br=document.getElementById('right'),bj=document.getElementById('jump');
hold(bl,()=>mL=true,()=>mL=false);hold(br,()=>mR=true,()=>mR=false);
bj.addEventListener('touchstart',e=>{e.preventDefault();e.stopPropagation();jump();},{passive:false});bj.addEventListener('mousedown',e=>{e.preventDefault();jump();});
cv.addEventListener('touchstart',e=>{e.preventDefault();jump();},{passive:false});cv.addEventListener('mousedown',jump);
addEventListener('keydown',e=>{if(e.code==='Space'||e.code==='ArrowUp'){e.preventDefault();jump();}if(e.code==='ArrowLeft')mL=true;if(e.code==='ArrowRight')mR=true;});
addEventListener('keyup',e=>{if(e.code==='ArrowLeft')mL=false;if(e.code==='ArrowRight')mR=false;});
function update(dt){
  if(mL)p.tx=Math.max(30,p.tx-6*dt);if(mR)p.tx=Math.min(W*.55,p.tx+6*dt);p.x+=(p.tx-p.x)*.15*dt;if(!mL&&!mR)p.tx+=(90-p.tx)*.02*dt;
  speed=5+Math.min(dist/500,7);dist+=speed*dt;score+=speed*dt*.5;groundOff=(groundOff+speed*dt)%48;if(invuln>0)invuln-=dt;
  p.vy+=.92*dt;p.y+=p.vy*dt;if(p.y>=GY){p.y=GY;p.vy=0;p.onGround=true;p.jumps=0;}else p.onGround=false;
  spawnT-=dt;if(spawnT<=0){if(Math.random()<.55)obs.push({x:W+60,y:GY,w:34,h:34,type:'e',a:0});else{const h=60+Math.random()*50;obs.push({x:W+60,y:GY,w:50,h:h,type:'p',a:0});}spawnT=Math.max(35,70-dist/350)+Math.random()*30;}
  coinT-=dt;if(coinT<=0){const n=1+Math.floor(Math.random()*4),by=GY-90-Math.random()*70;for(let i=0;i<n;i++)coinsArr.push({x:W+60+i*42,y:by-Math.sin(i/Math.max(1,n-1)*Math.PI)*26,r:13,a:Math.random()*6});coinT=60+Math.random()*100;}
  for(let i=obs.length-1;i>=0;i--){const o=obs[i];o.x-=speed*dt;if(o.type==='e'){o.a+=dt*.25;if(hit(p,o)){if(p.vy>3&&p.y-p.h<o.y-o.h+18){obs.splice(i,1);p.vy=-12;score+=50;shake=6;beep(180,.12,'sawtooth',.15,-100);for(let k=0;k<10;k++)parts.push({x:o.x+17,y:o.y-17,vx:(Math.random()-.5)*9,vy:-Math.random()*7,l:25,ml:25,c:'#8b4513',s:5});continue;}if(invuln<=0){gameOver();return;}}}else if(hit(p,o)&&invuln<=0){gameOver();return;}if(o.x+o.w<-60)obs.splice(i,1);}
  for(let i=coinsArr.length-1;i>=0;i--){const c=coinsArr[i];c.x-=speed*dt;c.a+=dt*.18;if(c.x<-40){coinsArr.splice(i,1);continue;}const dx=p.x+p.w/2-c.x,dy=p.y-p.h/2-c.y;if(dx*dx+dy*dy<(c.r+24)*(c.r+24)){coins++;total++;score+=10;document.getElementById('coins').textContent=coins;beep(880,.06,'square',.12);setTimeout(()=>beep(1320,.1,'square',.12),60);for(let k=0;k<7;k++)parts.push({x:c.x,y:c.y,vx:(Math.random()-.5)*6,vy:-Math.random()*6,l:20,ml:20,c:'#ffd700',s:4});coinsArr.splice(i,1);}}
  for(let i=parts.length-1;i>=0;i--){const q=parts[i];q.x+=q.vx*dt;q.y+=q.vy*dt;q.vy+=.35*dt;q.l-=dt;if(q.l<=0)parts.splice(i,1);}
  if(shake>0)shake*=.85;document.getElementById('score').textContent=Math.floor(score);
}
function hit(a,b){return a.x<b.x+b.w&&a.x+a.w>b.x&&a.y-a.h<b.y&&a.y>b.y-b.h;}
function render(){
  ctx.save();if(shake>.5)ctx.translate((Math.random()-.5)*shake,(Math.random()-.5)*shake);
  const sky=ctx.createLinearGradient(0,0,0,H);sky.addColorStop(0,'#3a7ddb');sky.addColorStop(.6,'#8fc4ff');sky.addColorStop(1,'#d8f0ff');ctx.fillStyle=sky;ctx.fillRect(-20,-20,W+40,H+40);
  const sg=ctx.createRadialGradient(W*.8,H*.14,0,W*.8,H*.14,90);sg.addColorStop(0,'rgba(255,255,200,1)');sg.addColorStop(1,'rgba(255,235,140,0)');ctx.fillStyle=sg;ctx.beginPath();ctx.arc(W*.8,H*.14,90,0,7);ctx.fill();
  for(let i=0;i<5;i++){const x=((i*300-dist*.15)%(W+300))-150,y=70+i*40%160,s=.7+(i%3)*.3;ctx.fillStyle='rgba(255,255,255,.9)';ctx.beginPath();ctx.arc(x,y,20*s,0,7);ctx.arc(x+26*s,y-8*s,26*s,0,7);ctx.arc(x+56*s,y,22*s,0,7);ctx.fill();}
  for(let i=0;i<4;i++){const x=((i*280-dist*.4)%(W+560))-280;ctx.fillStyle=i%2?'#2d8a2d':'#3aa23a';ctx.beginPath();ctx.ellipse(x+120,GY+10,140,110,0,Math.PI,0);ctx.fill();}
  ctx.fillStyle='#4fa62a';ctx.fillRect(0,GY,W,22);const eg=ctx.createLinearGradient(0,GY+22,0,H);eg.addColorStop(0,'#7a4a1a');eg.addColorStop(1,'#3a2208');ctx.fillStyle=eg;ctx.fillRect(0,GY+22,W,H-GY-22);ctx.fillStyle='rgba(0,0,0,.15)';for(let x=-groundOff;x<W+48;x+=48)ctx.fillRect(x,GY+6,2,16);
  for(const o of obs){if(o.type==='p'){const g=ctx.createLinearGradient(o.x,0,o.x+o.w,0);g.addColorStop(0,'#006400');g.addColorStop(.4,'#00c800');g.addColorStop(1,'#004800');ctx.fillStyle=g;ctx.fillRect(o.x,o.y-o.h,o.w,o.h);ctx.fillStyle='#00e000';ctx.fillRect(o.x-4,o.y-o.h,o.w+8,16);ctx.fillStyle='rgba(255,255,255,.3)';ctx.fillRect(o.x+6,o.y-o.h+4,6,o.h-8);}else{const x=o.x+17,y=o.y-17,bob=Math.sin(o.a)*2;ctx.fillStyle='#4a1e0a';ctx.beginPath();ctx.ellipse(x,y+bob,17,15,0,0,7);ctx.fill();ctx.fillStyle='#e8d4a8';ctx.beginPath();ctx.ellipse(x,y+6,11,7,0,0,7);ctx.fill();ctx.fillStyle='#fff';ctx.beginPath();ctx.arc(x-6,y-4,5,0,7);ctx.arc(x+6,y-4,5,0,7);ctx.fill();ctx.fillStyle='#000';ctx.beginPath();ctx.arc(x-6,y-4,2.5,0,7);ctx.arc(x+6,y-4,2.5,0,7);ctx.fill();}}
  for(const c of coinsArr){const sc=Math.abs(Math.cos(c.a));ctx.save();ctx.translate(c.x,c.y);ctx.scale(sc,1);ctx.fillStyle='#ffd700';ctx.beginPath();ctx.arc(0,0,c.r,0,7);ctx.fill();ctx.strokeStyle='#b8860b';ctx.lineWidth=2;ctx.stroke();ctx.fillStyle='rgba(255,255,255,.7)';ctx.beginPath();ctx.arc(-4,-4,4,0,7);ctx.fill();ctx.restore();}
  for(const q of parts){ctx.globalAlpha=Math.max(0,q.l/q.ml);ctx.fillStyle=q.c;ctx.beginPath();ctx.arc(q.x,q.y,q.s*(q.l/q.ml),0,7);ctx.fill();}
  ctx.globalAlpha=1;if(p)drawPlayer();
  const vg=ctx.createRadialGradient(W/2,H/2,Math.min(W,H)*.4,W/2,H/2,Math.max(W,H)*.75);vg.addColorStop(0,'rgba(0,0,0,0)');vg.addColorStop(1,'rgba(0,0,0,.35)');ctx.fillStyle=vg;ctx.fillRect(0,0,W,H);ctx.restore();
}
function drawPlayer(){const w=p.w,h=p.h;const sh=Math.max(.3,1-(GY-p.y)/180);ctx.fillStyle='rgba(0,0,0,.25)';ctx.beginPath();ctx.ellipse(p.x+w/2,GY+4,w/2*sh,5*sh,0,0,7);ctx.fill();ctx.save();ctx.translate(p.x+w/2,p.y-h/2);if(!p.onGround)ctx.rotate(p.vy*.015);const ph=Math.sin(dist*.1)*(p.onGround?4:0);ctx.fillStyle='#5a2a0a';ctx.fillRect(-w*.42,h*.28+ph,w*.36,8);ctx.fillRect(w*.06,h*.28-ph,w*.36,8);ctx.fillStyle='#2a6fe0';ctx.fillRect(-w*.44,-h*.05,w*.88,h*.5);ctx.fillStyle='#ffd700';ctx.beginPath();ctx.arc(-w*.2,h*.12,3.5,0,7);ctx.arc(w*.2,h*.12,3.5,0,7);ctx.fill();ctx.fillStyle='#e52521';ctx.fillRect(-w*.48,-h*.05,w*.14,h*.3);ctx.fillRect(w*.34,-h*.05,w*.14,h*.3);if(face){ctx.save();ctx.beginPath();ctx.arc(0,-h*.32,w*.44,0,7);ctx.clip();const fs=w*1.1;ctx.drawImage(face,-fs/2,-h*.32-fs/2,fs,fs);ctx.restore();ctx.strokeStyle='rgba(0,0,0,.3)';ctx.lineWidth=1.5;ctx.beginPath();ctx.arc(0,-h*.32,w*.44,0,7);ctx.stroke();}else{ctx.fillStyle='#f8c88f';ctx.beginPath();ctx.arc(0,-h*.32,w*.4,0,7);ctx.fill();ctx.fillStyle='#3a1a0a';ctx.beginPath();ctx.arc(0,-h*.35,w*.42,Math.PI,0);ctx.fill();ctx.fillStyle='#fff';ctx.beginPath();ctx.arc(w*.12,-h*.4,5,0,7);ctx.fill();ctx.fillStyle='#000';ctx.beginPath();ctx.arc(w*.14,-h*.4,2.5,0,7);ctx.fill();ctx.fillStyle='#3a1a0a';ctx.fillRect(-w*.15,-h*.2,w*.5,5);}ctx.fillStyle='#e52521';ctx.beginPath();ctx.arc(0,-h*.48,w*.46,Math.PI,0);ctx.fill();ctx.fillRect(-w*.5,-h*.5,w,6);ctx.fillStyle='#8b0000';ctx.beginPath();ctx.ellipse(w*.28,-h*.42,w*.3,4,-.15,0,7);ctx.fill();ctx.fillStyle='#fff';ctx.beginPath();ctx.arc(w*.05,-h*.58,7,0,7);ctx.fill();ctx.fillStyle='#c00';ctx.font='bold 10px sans-serif';ctx.textAlign='center';ctx.textBaseline='middle';ctx.fillText('M',w*.05,-h*.58);ctx.restore();}
let last=performance.now();
function loop(t){const dt=Math.min((t-last)/16.67,2.5);last=t;if(run&&!over)update(dt);render();requestAnimationFrame(loop);}
reset();run=false;showMenu();requestAnimationFrame(loop);
</script>
</body>
</html>
