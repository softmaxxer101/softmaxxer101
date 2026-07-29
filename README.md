<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>ALIS — Neural Topology Banner</title>
<style>
  html,body{margin:0;padding:0;background:#020204;overflow:hidden;height:100%;}
  #stage{
    position:relative;width:1500px;height:500px;margin:0 auto;
    background:radial-gradient(ellipse at 50% 40%, #0a0e17 0%, #05060a 55%, #020204 100%);
    perspective:1200px;overflow:hidden;
    font-family:'Segoe UI',system-ui,sans-serif;
  }
  canvas{position:absolute;top:0;left:0;}
  #formulas{position:absolute;top:0;left:0;width:100%;height:100%;pointer-events:none;}
  .formula{
    position:absolute;color:rgba(140,190,255,0.16);font-family:'Cambria Math','Georgia',serif;
    font-style:italic;letter-spacing:1px;user-select:none;white-space:nowrap;
  }
  #textWrap{
    position:absolute;top:0;left:0;width:100%;height:100%;
    display:flex;align-items:center;justify-content:center;
    transform-style:preserve-3d;
  }
  #alis{
    font-size:190px;font-weight:900;letter-spacing:14px;
    font-family:'Arial Black','Helvetica Neue',sans-serif;
    background:linear-gradient(180deg,#f4fbff 0%,#bfe9ff 12%,#8fd6ee 22%,#dfefff 32%,
      #6fc9e6 45%,#eaf7ff 55%,#5db9dc 68%,#c9ecff 80%,#3fa0c9 92%,#eaf9ff 100%);
    -webkit-background-clip:text;background-clip:text;color:transparent;
    filter:drop-shadow(0 0 18px rgba(90,210,255,0.55))
           drop-shadow(0 0 46px rgba(140,90,255,0.45))
           drop-shadow(0 6px 4px rgba(0,0,0,0.6));
    transform:translateZ(60px);
    position:relative;
    text-shadow:0 2px 0 rgba(255,255,255,0.25);
  }
  #alis::after{
    content:'ALIS';position:absolute;left:0;top:0;z-index:-1;
    -webkit-text-fill-color:transparent;-webkit-background-clip:text;background-clip:text;
    background:linear-gradient(120deg,rgba(180,120,255,0.35),rgba(90,220,255,0.25));
    filter:blur(2px);transform:translateZ(-4px) translate(3px,4px);
  }
  #glass{
    position:absolute;width:640px;height:220px;left:50%;top:50%;
    transform:translate(-50%,-50%) translateZ(30px);
    background:linear-gradient(135deg,rgba(255,255,255,0.05),rgba(140,200,255,0.02) 40%,rgba(160,100,255,0.05));
    border:1px solid rgba(160,210,255,0.15);border-radius:18px;
    box-shadow:inset 0 0 40px rgba(120,190,255,0.08), 0 0 60px rgba(120,80,255,0.12);
    backdrop-filter:blur(1px);
  }
  #tag{
    position:absolute;bottom:34px;left:50%;transform:translateX(-50%);
    color:rgba(170,220,255,0.55);font-size:14px;letter-spacing:6px;font-weight:300;
    text-transform:uppercase;font-family:'Segoe UI',sans-serif;
  }
  #vignette{
    position:absolute;inset:0;pointer-events:none;
    background:radial-gradient(ellipse at 50% 50%, transparent 40%, rgba(0,0,0,0.55) 100%);
  }
</style>
</head>
<body>
<div id="stage">
  <canvas id="net"></canvas>
  <div id="formulas"></div>
  <div id="textWrap">
    <div id="glass"></div>
    <div id="alis">ALIS</div>
  </div>
  <div id="tag">Deep Learning Research Engineer</div>
  <div id="vignette"></div>
</div>

<script>
const stage = document.getElementById('stage');
const W = 1500, H = 500;
const canvas = document.getElementById('net');
canvas.width = W; canvas.height = H;
const ctx = canvas.getContext('2d');

// ---- neural network nodes ----
const N = 46;
const nodes = [];
for(let i=0;i<N;i++){
  // avoid dead-center rectangle where text sits
  let x,y;
  do{
    x = Math.random()*W;
    y = Math.random()*H;
  } while(x>460 && x<1040 && y>140 && y<360);
  nodes.push({
    x,y,
    vx:(Math.random()-0.5)*0.15,
    vy:(Math.random()-0.5)*0.15,
    r:1.4+Math.random()*2.0,
    phase:Math.random()*Math.PI*2,
    hue: Math.random()<0.5?'cyan':'purple'
  });
}
// connections: nearest neighbors
const edges = [];
for(let i=0;i<N;i++){
  let dists = [];
  for(let j=0;j<N;j++){
    if(i===j) continue;
    const dx=nodes[i].x-nodes[j].x, dy=nodes[i].y-nodes[j].y;
    dists.push({j, d:dx*dx+dy*dy});
  }
  dists.sort((a,b)=>a.d-b.d);
  const k = 1 + Math.floor(Math.random()*2);
  for(let n=0;n<k;n++){
    if(dists[n].d < 320*320) edges.push({a:i,b:dists[n].j, t:Math.random(), speed:0.002+Math.random()*0.004});
  }
}

let t = 0;
function draw(){
  t += 1;
  ctx.clearRect(0,0,W,H);

  // edges
  ctx.lineWidth = 0.6;
  for(const e of edges){
    const A = nodes[e.a], B = nodes[e.b];
    const grad = ctx.createLinearGradient(A.x,A.y,B.x,B.y);
    grad.addColorStop(0,'rgba(90,210,255,0.12)');
    grad.addColorStop(1,'rgba(160,100,255,0.10)');
    ctx.strokeStyle = grad;
    ctx.beginPath();
    ctx.moveTo(A.x,A.y);
    ctx.lineTo(B.x,B.y);
    ctx.stroke();

    // traveling pulse
    e.t += e.speed;
    if(e.t>1) e.t=0;
    const px = A.x+(B.x-A.x)*e.t;
    const py = A.y+(B.y-A.y)*e.t;
    ctx.beginPath();
    ctx.arc(px,py,1.8,0,Math.PI*2);
    ctx.fillStyle = 'rgba(180,235,255,0.9)';
    ctx.shadowColor = 'rgba(120,220,255,0.9)';
    ctx.shadowBlur = 6;
    ctx.fill();
    ctx.shadowBlur = 0;
  }

  // nodes
  for(const n of nodes){
    n.x += n.vx; n.y += n.vy;
    if(n.x<0||n.x>W) n.vx*=-1;
    if(n.y<0||n.y>H) n.vy*=-1;
    const pulse = 0.6+0.4*Math.sin(t*0.03+n.phase);
    const c = n.hue==='cyan' ? `rgba(110,220,255,${0.5*pulse+0.2})` : `rgba(170,120,255,${0.5*pulse+0.2})`;
    ctx.beginPath();
    ctx.arc(n.x,n.y,n.r*pulse+1,0,Math.PI*2);
    ctx.fillStyle = c;
    ctx.shadowColor = c;
    ctx.shadowBlur = 8;
    ctx.fill();
    ctx.shadowBlur = 0;
  }

  requestAnimationFrame(draw);
}
draw();

// ---- floating formulas & loss curve fragments ----
const formulaTexts = [
  'ℒ = -Σ y·log(ŷ)', '∇θ J(θ)', 'softmax(z)ᵢ', 'W ← W - η∇W',
  'Attention(Q,K,V)', '∂L/∂w', 'σ(Wx+b)', 'argmin ℒ(θ)',
  'e^{-λt}', 'Δw = η·δ·x', 'KL(p‖q)', 'π(a|s)'
];
const fWrap = document.getElementById('formulas');
formulaTexts.forEach((txt,i)=>{
  const el = document.createElement('div');
  el.className='formula';
  el.textContent = txt;
  const size = 13+Math.random()*8;
  el.style.fontSize = size+'px';
  let x,y;
  do{
    x = Math.random()*(W-160);
    y = Math.random()*(H-40)+10;
  } while(x>420 && x<1080 && y>120 && y<380);
  el.style.left = x+'px';
  el.style.top = y+'px';
  el.style.animation = `drift${i%3} ${14+Math.random()*10}s ease-in-out infinite`;
  fWrap.appendChild(el);
});
const styleEl = document.createElement('style');
styleEl.textContent = `
@keyframes drift0{0%,100%{transform:translateY(0px);}50%{transform:translateY(-14px);}}
@keyframes drift1{0%,100%{transform:translateY(0px) translateX(0px);}50%{transform:translateY(10px) translateX(8px);}}
@keyframes drift2{0%,100%{transform:translateX(0px);}50%{transform:translateX(-12px);}}
`;
document.head.appendChild(styleEl);

// ---- mouse-interactive 3D tilt of the glass/text ----
const textWrap = document.getElementById('textWrap');
stage.addEventListener('mousemove', (e)=>{
  const rect = stage.getBoundingClientRect();
  const mx = (e.clientX - rect.left)/rect.width - 0.5;
  const my = (e.clientY - rect.top)/rect.height - 0.5;
  textWrap.style.transform = `rotateY(${mx*14}deg) rotateX(${-my*10}deg)`;
});
stage.addEventListener('mouseleave', ()=>{
  textWrap.style.transform = `rotateY(0deg) rotateX(0deg)`;
  textWrap.style.transition = 'transform 0.6s ease';
});
stage.addEventListener('mouseenter', ()=>{
  textWrap.style.transition = 'transform 0.05s linear';
});
</script>
</body>
</html>
