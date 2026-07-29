<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Alis — Neural Topology Banner</title>
<style>
  * { box-sizing: border-box; }
  html, body {
    margin: 0; padding: 0; background: #020204; height: 100%;
    font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
  }
  #stage {
    position: relative;
    width: 1500px; height: 500px;
    margin: 0 auto;
    background: radial-gradient(ellipse at 50% 38%, #0b0f1a 0%, #05060a 55%, #020204 100%);
    overflow: hidden;
    perspective: 1200px;
  }
  canvas { position: absolute; top: 0; left: 0; display: block; }
  #formulas { position: absolute; inset: 0; pointer-events: none; }
  .formula {
    position: absolute;
    color: rgba(140,190,255,0.20);
    font-family: Georgia, 'Cambria Math', serif;
    font-style: italic;
    white-space: nowrap;
    user-select: none;
  }
  .badge {
    position: absolute;
    padding: 5px 12px;
    font-size: 12px;
    letter-spacing: 0.5px;
    color: rgba(190,225,255,0.85);
    background: rgba(20,30,50,0.45);
    border: 1px solid rgba(110,190,255,0.35);
    border-radius: 999px;
    box-shadow: 0 0 12px rgba(90,180,255,0.15);
    white-space: nowrap;
    pointer-events: none;
  }
  #textWrap {
    position: absolute; inset: 0;
    display: flex; align-items: center; justify-content: center;
    transform-style: preserve-3d;
    will-change: transform;
  }
  #glass {
    position: absolute;
    width: 620px; height: 200px;
    left: 50%; top: 46%;
    transform: translate(-50%, -50%) translateZ(20px);
    background: linear-gradient(135deg, rgba(255,255,255,0.06), rgba(140,200,255,0.02) 45%, rgba(160,100,255,0.06));
    border: 1px solid rgba(160,210,255,0.18);
    border-radius: 20px;
    box-shadow: inset 0 0 40px rgba(120,190,255,0.10), 0 0 60px rgba(120,80,255,0.14);
  }
  #alis {
    position: relative;
    font-size: 180px;
    font-weight: 900;
    letter-spacing: 12px;
    font-family: 'Arial Black', 'Helvetica Neue', Arial, sans-serif;
    line-height: 1;
    transform: translateZ(50px);
    background-image: linear-gradient(180deg,
      #f6fbff 0%, #cdeeff 14%, #8fd6ee 26%, #e6f6ff 38%,
      #6fc9e6 50%, #f0faff 62%, #5db9dc 74%, #cfeeff 86%, #4aa9cf 100%);
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    -webkit-text-fill-color: transparent;
    filter:
      drop-shadow(0 0 16px rgba(90,210,255,0.55))
      drop-shadow(0 0 42px rgba(150,100,255,0.40))
      drop-shadow(0 6px 6px rgba(0,0,0,0.55));
  }
  #tagline {
    position: absolute;
    left: 50%; top: 74%;
    transform: translate(-50%, -50%);
    color: rgba(180,220,255,0.75);
    font-size: 15px;
    letter-spacing: 3px;
    text-transform: uppercase;
    font-weight: 300;
    white-space: nowrap;
  }
  #handles {
    position: absolute;
    bottom: 42px; left: 50%;
    transform: translateX(-50%);
    display: flex; gap: 26px;
    font-size: 13px;
    color: rgba(150,190,230,0.55);
    letter-spacing: 1px;
    white-space: nowrap;
  }
  #handles span { color: rgba(120,220,255,0.7); }
  #vignette {
    position: absolute; inset: 0; pointer-events: none;
    background: radial-gradient(ellipse at 50% 50%, transparent 42%, rgba(0,0,0,0.55) 100%);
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
  <div id="tagline">Deep learning &amp; AI enthusiast &middot; seeking deep</div>
  <div id="handles"><span>@import_alis</span> &middot; alisintensorland.blogspot.com &middot; <span>github.com/softmaxxer101</span></div>
  <div id="vignette"></div>
</div>

<script>
(function () {
  var stage = document.getElementById('stage');
  var W = 1500, H = 500;
  var canvas = document.getElementById('net');
  canvas.width = W; canvas.height = H;
  var ctx = canvas.getContext('2d');

  function inExclusionZone(x, y) {
    return x > 420 && x < 1080 && y > 130 && y < 400;
  }

  function randomPointOutside() {
    var x, y, tries = 0;
    do {
      x = Math.random() * W;
      y = Math.random() * H;
      tries++;
    } while (inExclusionZone(x, y) && tries < 30);
    return { x: x, y: y };
  }

  var N = 42;
  var nodes = [];
  for (var i = 0; i < N; i++) {
    var p = randomPointOutside();
    nodes.push({
      x: p.x, y: p.y,
      vx: (Math.random() - 0.5) * 0.18,
      vy: (Math.random() - 0.5) * 0.18,
      r: 1.4 + Math.random() * 2.0,
      phase: Math.random() * Math.PI * 2,
      hue: Math.random() < 0.5 ? 'cyan' : 'purple'
    });
  }

  var edges = [];
  for (var a = 0; a < N; a++) {
    var dists = [];
    for (var b = 0; b < N; b++) {
      if (a === b) continue;
      var dx = nodes[a].x - nodes[b].x;
      var dy = nodes[a].y - nodes[b].y;
      dists.push({ j: b, d: dx * dx + dy * dy });
    }
    dists.sort(function (p1, p2) { return p1.d - p2.d; });
    var k = 1 + Math.floor(Math.random() * 2);
    for (var n = 0; n < k; n++) {
      if (dists[n].d < 320 * 320) {
        edges.push({ a: a, b: dists[n].j, t: Math.random(), speed: 0.002 + Math.random() * 0.004 });
      }
    }
  }

  var t = 0;
  function draw() {
    t += 1;
    ctx.clearRect(0, 0, W, H);

    ctx.lineWidth = 0.6;
    for (var e = 0; e < edges.length; e++) {
      var edge = edges[e];
      var A = nodes[edge.a], B = nodes[edge.b];
      var grad = ctx.createLinearGradient(A.x, A.y, B.x, B.y);
      grad.addColorStop(0, 'rgba(90,210,255,0.14)');
      grad.addColorStop(1, 'rgba(160,100,255,0.12)');
      ctx.strokeStyle = grad;
      ctx.beginPath();
      ctx.moveTo(A.x, A.y);
      ctx.lineTo(B.x, B.y);
      ctx.stroke();

      edge.t += edge.speed;
      if (edge.t > 1) edge.t = 0;
      var px = A.x + (B.x - A.x) * edge.t;
      var py = A.y + (B.y - A.y) * edge.t;
      ctx.beginPath();
      ctx.arc(px, py, 1.8, 0, Math.PI * 2);
      ctx.fillStyle = 'rgba(190,235,255,0.9)';
      ctx.shadowColor = 'rgba(120,220,255,0.9)';
      ctx.shadowBlur = 6;
      ctx.fill();
      ctx.shadowBlur = 0;
    }

    for (var i2 = 0; i2 < nodes.length; i2++) {
      var nd = nodes[i2];
      nd.x += nd.vx; nd.y += nd.vy;
      if (nd.x < 0 || nd.x > W) nd.vx *= -1;
      if (nd.y < 0 || nd.y > H) nd.vy *= -1;
      var pulse = 0.6 + 0.4 * Math.sin(t * 0.03 + nd.phase);
      var c = nd.hue === 'cyan'
        ? 'rgba(110,220,255,' + (0.5 * pulse + 0.2) + ')'
        : 'rgba(170,120,255,' + (0.5 * pulse + 0.2) + ')';
      ctx.beginPath();
      ctx.arc(nd.x, nd.y, nd.r * pulse + 1, 0, Math.PI * 2);
      ctx.fillStyle = c;
      ctx.shadowColor = c;
      ctx.shadowBlur = 8;
      ctx.fill();
      ctx.shadowBlur = 0;
    }

    requestAnimationFrame(draw);
  }
  draw();

  var formulaTexts = [
    'L = -sum(y log yhat)', 'softmax(z)_i = e^z_i / sum(e^z_j)', 'Attention(Q,K,V)',
    'grad_theta J(theta)', 'W <- W - eta * grad(W)', 'sigma(Wx+b)',
    'KV-Cache: K_t, V_t', 'MLA: latent c_t', 'e^{-lambda t}', 'pi(a|s)'
  ];
  var fWrap = document.getElementById('formulas');
  for (var fi = 0; fi < formulaTexts.length; fi++) {
    var el = document.createElement('div');
    el.className = 'formula';
    el.textContent = formulaTexts[fi];
    var size = 12 + Math.random() * 7;
    el.style.fontSize = size + 'px';
    var pt = randomPointOutside();
    el.style.left = Math.min(pt.x, W - 220) + 'px';
    el.style.top = Math.max(20, Math.min(pt.y, H - 60)) + 'px';
    el.style.animation = 'drift' + (fi % 3) + ' ' + (14 + Math.random() * 10) + 's ease-in-out infinite';
    fWrap.appendChild(el);
  }

  var badgeTexts = ['Self-Attention', 'Multi-Head', 'Masked Attention', 'KV-Cache', 'Embeddings', 'MIT 6.S191'];
  for (var bi = 0; bi < badgeTexts.length; bi++) {
    var b = document.createElement('div');
    b.className = 'badge';
    b.textContent = badgeTexts[bi];
    var bp = randomPointOutside();
    b.style.left = Math.min(bp.x, W - 150) + 'px';
    b.style.top = Math.max(16, Math.min(bp.y, H - 40)) + 'px';
    fWrap.appendChild(b);
  }

  var styleEl = document.createElement('style');
  styleEl.textContent =
    '@keyframes drift0{0%,100%{transform:translateY(0px);}50%{transform:translateY(-14px);}}' +
    '@keyframes drift1{0%,100%{transform:translateY(0px) translateX(0px);}50%{transform:translateY(10px) translateX(8px);}}' +
    '@keyframes drift2{0%,100%{transform:translateX(0px);}50%{transform:translateX(-12px);}}';
  document.head.appendChild(styleEl);

  var textWrap = document.getElementById('textWrap');
  stage.addEventListener('mousemove', function (ev) {
    var rect = stage.getBoundingClientRect();
    var mx = (ev.clientX - rect.left) / rect.width - 0.5;
    var my = (ev.clientY - rect.top) / rect.height - 0.5;
    textWrap.style.transition = 'transform 0.05s linear';
    textWrap.style.transform = 'rotateY(' + (mx * 14) + 'deg) rotateX(' + (-my * 10) + 'deg)';
  });
  stage.addEventListener('mouseleave', function () {
    textWrap.style.transition = 'transform 0.6s ease';
    textWrap.style.transform = 'rotateY(0deg) rotateX(0deg)';
  });
})();
</script>
</body>
</html>
