<svg fill="none" viewBox="0 0 1500 500" width="100%" xmlns="http://www.w3.org/2000/svg">
  <foreignObject width="100%" height="100%">
    <div xmlns="http://www.w3.org/1999/xhtml">
      <style>
        .container {
          width: 100%;
          height: 500px;
          background: radial-gradient(ellipse at 50% 38%, #0b0f1a 0%, #05060a 55%, #020204 100%);
          position: relative;
          display: flex;
          flex-direction: column;
          align-items: center;
          justify-content: center;
          font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
          overflow: hidden;
          border-radius: 12px;
        }

        .glass-card {
          position: absolute;
          width: 620px;
          height: 200px;
          background: linear-gradient(135deg, rgba(255,255,255,0.06), rgba(140,200,255,0.02) 45%, rgba(160,100,255,0.06));
          border: 1px solid rgba(160,210,255,0.18);
          border-radius: 20px;
          box-shadow: inset 0 0 40px rgba(120,190,255,0.10), 0 0 60px rgba(120,80,255,0.14);
        }

        .title {
          position: relative;
          font-size: 140px;
          font-weight: 900;
          letter-spacing: 12px;
          font-family: 'Arial Black', sans-serif;
          background: linear-gradient(180deg, #f6fbff 0%, #cdeeff 14%, #8fd6ee 26%, #e6f6ff 38%, #6fc9e6 50%, #f0faff 62%, #5db9dc 74%, #cfeeff 86%, #4aa9cf 100%);
          -webkit-background-clip: text;
          -webkit-text-fill-color: transparent;
          margin: 0;
          z-index: 2;
        }

        .tagline {
          margin-top: 15px;
          color: rgba(180,220,255,0.75);
          font-size: 15px;
          letter-spacing: 3px;
          text-transform: uppercase;
          font-weight: 300;
          z-index: 2;
        }

        .handles {
          position: absolute;
          bottom: 30px;
          display: flex;
          gap: 20px;
          font-size: 13px;
          color: rgba(150,190,230,0.55);
          letter-spacing: 1px;
          z-index: 2;
        }

        .handles span { color: rgba(120,220,255,0.7); }

        .badge {
          position: absolute;
          padding: 5px 12px;
          font-size: 12px;
          color: rgba(190,225,255,0.85);
          background: rgba(20,30,50,0.45);
          border: 1px solid rgba(110,190,255,0.35);
          border-radius: 999px;
        }

        .b1 { top: 15%; left: 10%; }
        .b2 { top: 20%; right: 12%; }
        .b3 { bottom: 20%; left: 15%; }
        .b4 { bottom: 25%; right: 10%; }
      </style>

      <div class="container">
        <div class="badge b1">Self-Attention</div>
        <div class="badge b2">KV-Cache</div>
        <div class="badge b3">Multi-Head</div>
        <div class="badge b4">Embeddings</div>

        <div class="glass-card"></div>
        <h1 class="title">ALIS</h1>
        <div class="tagline">Deep learning &amp; AI enthusiast · seeking deep</div>

        <div class="handles">
          <span>@import_alis</span> · alisintensorland.blogspot.com · <span>github.com/softmaxxer101</span>
        </div>
      </div>
    </div>
  </foreignObject>
</svg>
