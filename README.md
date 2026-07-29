<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ALIS - Interactive Cybernetic Banner</title>
  <style>
    :root {
      --bg-black: #050608;
      --cyan-glow: #00f3ff;
      --purple-glow: #bd00ff;
      --chrome-light: #e6f9ff;
      --chrome-dark: #4a5568;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background-color: #000;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
    }

    /* 3:1 Banner Container */
    .banner-container {
      position: relative;
      width: 100%;
      max-width: 1200px;
      aspect-ratio: 3 / 1;
      background: var(--bg-black);
      overflow: hidden;
      border-radius: 8px;
      border: 1px solid rgba(0, 243, 255, 0.2);
      box-shadow: 0 0 30px rgba(0, 243, 255, 0.15), 0 0 50px rgba(189, 0, 255, 0.1);
    }

    /* Background Mathematical Curves & Grid */
    .bg-math-layer {
      position: absolute;
      inset: 0;
      background-image: 
        radial-gradient(circle at 50% 50%, rgba(189, 0, 255, 0.12) 0%, transparent 70%),
        linear-gradient(to right, rgba(255,255,255,0.02) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(255,255,255,0.02) 1px, transparent 1px);
      background-size: 100% 100%, 40px 40px, 40px 40px;
      opacity: 0.8;
    }

    /* SVG Background Canvas for Fiber-Optics & Formulas */
    .svg-canvas {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
    }

    /* Animated Fiber-Optic Neural Synapses */
    .synapse-line {
      fill: none;
      stroke: url(#synapse-gradient);
      stroke-width: 2;
      stroke-dasharray: 8 12;
      animation: flow 15s linear infinite;
    }

    .synapse-node {
      fill: var(--cyan-glow);
      filter: drop-shadow(0 0 6px var(--cyan-glow));
      animation: pulse 2s ease-in-out infinite alternate;
    }

    @keyframes flow {
      0% { stroke-dashoffset: 1000; }
      100% { stroke-dashoffset: 0; }
    }

    @keyframes pulse {
      0% { transform: scale(0.8); opacity: 0.6; }
      100% { transform: scale(1.3); opacity: 1; }
    }

    /* Dynamic Interactive 3D/Glass Text Element */
    .text-wrapper {
      position: absolute;
      inset: 0;
      display: flex;
      justify-content: center;
      align-items: center;
      z-index: 10;
    }

    .interactive-title {
      font-size: clamp(4rem, 12vw, 9rem);
      font-weight: 900;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: transparent;
      background: linear-gradient(
        135deg,
        #ffffff 0%,
        var(--cyan-glow) 25%,
        #a0aec0 50%,
        var(--purple-glow) 75%,
        #ffffff 100%
      );
      background-size: 200% auto;
      -webkit-background-clip: text;
      background-clip: text;
      
      /* Glassmorphism 3D effect layered with dropshadows */
      filter: 
        drop-shadow(0 4px 0px #1a202c)
        drop-shadow(0 10px 15px rgba(0, 243, 255, 0.4))
        drop-shadow(0 0 35px rgba(189, 0, 255, 0.5));
      
      cursor: pointer;
      user-select: text; /* Real text selectable */
      transition: transform 0.2s cubic-bezier(0.2, 0.8, 0.2, 1), filter 0.3s ease;
      animation: shine 6s linear infinite;
    }

    .interactive-title:hover {
      transform: scale(1.03) translateZ(10px);
      filter: 
        drop-shadow(0 6px 0px #2d3748)
        drop-shadow(0 15px 25px rgba(0, 243, 255, 0.8))
        drop-shadow(0 0 50px rgba(189, 0, 255, 0.8));
    }

    @keyframes shine {
      to { background-position: 200% center; }
    }

    /* Subtle Floating Math Overlay */
    .math-text {
      font-family: 'Courier New', monospace;
      font-size: 0.75rem;
      fill: rgba(0, 243, 255, 0.25);
    }
  </style>
</head>
<body>

  <div class="banner-container" id="banner">
    <div class="bg-math-layer"></div>

    <!-- SVG Layer for Fiber Optics, Math, & Nodes -->
    <svg class="svg-canvas" xmlns="http://www.w3.org/2000/svg">
      <defs>
        <linearGradient id="synapse-gradient" x1="0%" y1="0%" x2="100%" y2="100%">
          <stop offset="0%" stop-color="#00f3ff" stop-opacity="0.8"/>
          <stop offset="50%" stop-color="#bd00ff" stop-opacity="0.8"/>
          <stop offset="100%" stop-color="#00f3ff" stop-opacity="0.2"/>
        </linearGradient>
      </defs>

      <!-- Loss Curve Lines in Background -->
      <path d="M 50,250 Q 200,240 350,180 T 700,80 T 1150,50" fill="none" stroke="rgba(189,0,255,0.15)" stroke-width="2" />
      <path d="M 50,200 Q 300,190 500,120 T 900,90 T 1150,85" fill="none" stroke="rgba(0,243,255,0.15)" stroke-dasharray="4 4" stroke-width="1.5" />

      <!-- Synaptic Neural Connections passing through center -->
      <path class="synapse-line" d="M -100,150 C 300,50 400,280 1300,150" />
      <path class="synapse-line" d="M -100,200 C 400,320 800,20 1300,220" />

      <!-- Nodes -->
      <circle class="synapse-node" cx="250" cy="120" r="4" />
      <circle class="synapse-node" cx="950" cy="220" r="5" />
      <circle class="synapse-node" cx="600" cy="70" r="3" />

      <!-- Formulas -->
      <text x="80" y="80" class="math-text">L(θ) = -1/N ∑ [y log(ŷ) + (1-y)log(1-ŷ)]</text>
      <text x="850" y="280" class="math-text">∇_θ J(θ) = E [ ∇_θ log π_θ(s,a) Q(s,a) ]</text>
      <text x="920" y="70" class="math-text">Attention(Q,K,V) = softmax(QKᵀ / √dₖ)V</text>
    </svg>

    <!-- Interactive Real Typography -->
    <div class="text-wrapper">
      <h1 class="interactive-title" contenteditable="true" spellcheck="false">ALIS</h1>
    </div>
  </div>

  <script>
    // Parallax interactive tilt effect on mouse movement
    const banner = document.getElementById('banner');
    const title = document.querySelector('.interactive-title');

    banner.addEventListener('mousemove', (e) => {
      const rect = banner.getBoundingClientRect();
      const x = e.clientX - rect.left - rect.width / 2;
      const y = e.clientY - rect.top - rect.height / 2;
      
      const tiltX = (y / rect.height) * 15;
      const tiltY = -(x / rect.width) * 15;

      title.style.transform = `perspective(1000px) rotateX(${tiltX}deg) rotateY(${tiltY}deg) scale(1.02)`;
    });

    banner.addEventListener('mouseleave', () => {
      title.style.transform = 'perspective(1000px) rotateX(0deg) rotateY(0deg) scale(1)';
    });
  </script>

</body>
</html>
