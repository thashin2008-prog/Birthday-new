<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Happy Birthday!</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }
    body {
      height: 100vh;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: space-between;
      /* Soft floral twilight gradient matching the blossoms */
      background: radial-gradient(circle at 50% 45%, #3b0d36 0%, #1d0824 55%, #0c0412 100%);
      font-family: 'Georgia', 'Times New Roman', serif;
      color: #fff;
    }

    /* Ambient floating background flower petals */
    .bg-flowers {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 1;
      overflow: hidden;
    }
    .bg-petal {
      position: absolute;
      bottom: -40px;
      border-radius: 60% 40% 60% 40%;
      background: radial-gradient(circle at 30% 30%, rgba(251, 207, 232, 0.55), rgba(236, 72, 153, 0.15));
      box-shadow: 0 0 12px rgba(244, 114, 182, 0.35);
      animation: floatUp linear infinite;
    }
    @keyframes floatUp {
      0% {
        transform: translateY(0) rotate(0deg) scale(0.8);
        opacity: 0;
      }
      15% { opacity: 0.85; }
      85% { opacity: 0.7; }
      100% {
        transform: translateY(-110vh) rotate(360deg) scale(1.1);
        opacity: 0;
      }
    }

    /* Matching Floral Birthday Header */
    .header {
      position: relative;
      z-index: 10;
      text-align: center;
      padding: 36px 16px 0;
      pointer-events: none;
    }
    .header h1 {
      font-size: clamp(34px, 7.5vw, 64px);
      font-weight: normal;
      letter-spacing: 2px;
      background: linear-gradient(120deg, #fde68a 0%, #fbcfe8 35%, #f472b6 70%, #fde68a 100%);
      background-size: 200% auto;
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      filter: drop-shadow(0 0 18px rgba(244, 114, 182, 0.65));
      animation: shimmerText 4s linear infinite, gentleFloat 3.5s ease-in-out infinite;
    }
    .header p {
      margin-top: 8px;
      font-family: 'Segoe UI', sans-serif;
      font-size: clamp(12px, 2.5vw, 15px);
      letter-spacing: 3px;
      text-transform: uppercase;
      color: #f9a8d4;
      text-shadow: 0 0 10px rgba(236, 72, 153, 0.6);
      opacity: 0.9;
    }
    @keyframes shimmerText {
      to { background-position: 200% center; }
    }
    @keyframes gentleFloat {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-6px); }
    }

    /* Interactive 3D Canvas */
    canvas {
      position: fixed;
      inset: 0;
      z-index: 2;
      touch-action: none;
    }

    .hint {
      position: relative;
      z-index: 10;
      padding-bottom: 20px;
      font-family: 'Segoe UI', sans-serif;
      font-size: 12px;
      letter-spacing: 1.5px;
      color: rgba(251, 207, 232, 0.6);
      pointer-events: none;
    }
  </style>
</head>
<body>

  <div class="bg-flowers" id="bgFlowers"></div>

  <div class="header">
    <h1>Happy Birthday! 🌸</h1>
    <p>Wishing you a day in full bloom</p>
  </div>

  <canvas id="flowerCanvas"></canvas>

  <div class="hint">Touch &amp; drag to spin the glowing lily</div>

  <script>
    // 1. Create drifting background petals
    const bgContainer = document.getElementById('bgFlowers');
    for (let i = 0; i < 24; i++) {
      const p = document.createElement('div');
      p.className = 'bg-petal';
      const size = 10 + Math.random() * 18;
      p.style.width = size + 'px';
      p.style.height = (size * 1.4) + 'px';
      p.style.left = (Math.random() * 100) + 'vw';
      p.style.animationDuration = (9 + Math.random() * 11) + 's';
      p.style.animationDelay = (-Math.random() * 15) + 's';
      bgContainer.appendChild(p);
    }

    // 2. Built-in 3D Glowing Lily & Sparkle Engine (no external links needed)
    const canvas = document.getElementById('flowerCanvas');
    const ctx = canvas.getContext('2d');
    let width, height;

    function resize() {
      width = canvas.width = window.innerWidth;
      height = canvas.height = window.innerHeight;
    }
    window.addEventListener('resize', resize);
    resize();

    let rotY = 0;
    let rotX = 0.35;
    let isDragging = false;
    let lastX = 0, lastY = 0;

    canvas.addEventListener('pointerdown', e => {
      isDragging = true;
      lastX = e.clientX;
      lastY = e.clientY;
    });
    window.addEventListener('pointerup', () => isDragging = false);
    window.addEventListener('pointermove', e => {
      if (!isDragging) return;
      rotY += (e.clientX - lastX) * 0.01;
      rotX = Math.max(-0.6, Math.min(1.1, rotX + (e.clientY - lastY) * 0.008));
      lastX = e.clientX;
      lastY = e.clientY;
    });

    function project(x, y, z) {
      // Rotate Y
      const cosY = Math.cos(rotY), sinY = Math.sin(rotY);
      let x1 = x * cosY - z * sinY;
      let z1 = z * cosY + x * sinY;
      // Rotate X
      const cosX = Math.cos(rotX), sinX = Math.sin(rotX);
      let y2 = y * cosX - z1 * sinX;
      let z2 = z1 * cosX + y * sinX;

      const scale = Math.min(width, height) * 0.36 / (z2 + 4.2);
      return {
        x: width / 2 + x1 * scale,
        y: height * 0.56 - y2 * scale,
        z: z2,
        scale
      };
    }

    // Pollen sparkles
    const sparkles = Array.from({ length: 70 }, () => ({
      x: (Math.random() - 0.5) * 3.6,
      y: (Math.random() - 0.3) * 2.8,
      z: (Math.random() - 0.5) * 3.6,
      phase: Math.random() * Math.PI * 2,
      size: 1.5 + Math.random() * 2.5
    }));

    function draw(time) {
      const t = time * 0.001;
      if (!isDragging) rotY += 0.007;

      ctx.clearRect(0, 0, width, height);

      // Soft radial aura behind the lily
      const aura = ctx.createRadialGradient(width / 2, height * 0.55, 10, width / 2, height * 0.55, Math.min(width, height) * 0.42);
      aura.addColorStop(0, 'rgba(244, 114, 182, 0.22)');
      aura.addColorStop(0.55, 'rgba(192, 38, 211, 0.08)');
      aura.addColorStop(1, 'rgba(0, 0, 0, 0)');
      ctx.fillStyle = aura;
      ctx.fillRect(0, 0, width, height);

      // Stem
      ctx.beginPath();
      for (let i = 0; i <= 16; i++) {
        const st = i / 16;
        const p = project(Math.sin(st * 2 + t) * 0.06, -st * 2.1, 0);
        if (i === 0) ctx.moveTo(p.x, p.y);
        else ctx.lineTo(p.x, p.y);
      }
      ctx.strokeStyle = 'rgba(74, 222, 128, 0.65)';
      ctx.lineWidth = 4;
      ctx.stroke();

      // 6 Curved Glowing Lily Petals
      const petalCount = 6;
      for (let pIdx = 0; pIdx < petalCount; pIdx++) {
        const baseAngle = (pIdx / petalCount) * Math.PI * 2;
        const isOuter = pIdx % 2 === 0;
        const length = isOuter ? 1.55 : 1.42;
        const maxW = isOuter ? 0.38 : 0.34;
        const bloom = 0.55 + Math.sin(t * 1.4 + pIdx) * 0.05;

        const leftPts = [];
        const rightPts = [];
        const spinePts = [];

        const steps = 18;
        for (let i = 0; i <= steps; i++) {
          const u = i / steps;
          const r = Math.sin(u * Math.PI * 0.85) * length * bloom;
          const y = Math.cos(u * 1.15) * length * 0.78 - Math.pow(u, 2.3) * 0.45;
          const w = Math.sin(u * Math.PI) * maxW;

          const cosA = Math.cos(baseAngle), sinA = Math.sin(baseAngle);

          // Spine
          spinePts.push(project(r * cosA, y, r * sinA));
          // Left & right edges
          leftPts.push(project(r * cosA - w * sinA, y - 0.04 * u, r * sinA + w * cosA));
          rightPts.push(project(r * cosA + w * sinA, y - 0.04 * u, r * sinA - w * cosA));
        }

        // Fill translucent glowing petal
        ctx.beginPath();
        ctx.moveTo(spinePts[0].x, spinePts[0].y);
        for (let i = 1; i <= steps; i++) ctx.lineTo(leftPts[i].x, leftPts[i].y);
        for (let i = steps; i >= 0; i--) ctx.lineTo(rightPts[i].x, rightPts[i].y);
        ctx.closePath();

        const grad = ctx.createLinearGradient(spinePts[0].x, spinePts[0].y, spinePts[steps].x, spinePts[steps].y);
        grad.addColorStop(0, 'rgba(253, 224, 71, 0.35)');
        grad.addColorStop(0.45, 'rgba(244, 114, 182, 0.42)');
        grad.addColorStop(1, 'rgba(251, 207, 232, 0.65)');
        ctx.fillStyle = grad;
        ctx.fill();

        // Glowing wireframe outline & center rib
        ctx.strokeStyle = isOuter ? 'rgba(251, 207, 232, 0.85)' : 'rgba(103, 232, 249, 0.7)';
        ctx.lineWidth = 1.4;
        ctx.stroke();

        ctx.beginPath();
        spinePts.forEach((pt, idx) => idx === 0 ? ctx.moveTo(pt.x, pt.y) : ctx.lineTo(pt.x, pt.y));
        ctx.strokeStyle = 'rgba(253, 230, 138, 0.65)';
        ctx.lineWidth = 1.2;
        ctx.stroke();
      }

      // 6 Golden Stamens
      for (let s = 0; s < 6; s++) {
        const a = (s / 6) * Math.PI * 2 + 0.3;
        const sway = Math.sin(t * 2 + s) * 0.04;
        const base = project(0, 0.05, 0);
        const tip = project(Math.cos(a) * (0.34 + sway), 0.92, Math.sin(a) * (0.34 + sway));

        ctx.beginPath();
        ctx.moveTo(base.x, base.y);
        ctx.lineTo(tip.x, tip.y);
        ctx.strokeStyle = 'rgba(167, 243, 208, 0.8)';
        ctx.lineWidth = 1.5;
        ctx.stroke();

        // Glowing golden pollen anther
        ctx.beginPath();
        ctx.arc(tip.x, tip.y, 4.5, 0, Math.PI * 2);
        ctx.fillStyle = '#fde047';
        ctx.shadowColor = '#facc15';
        ctx.shadowBlur = 12;
        ctx.fill();
        ctx.shadowBlur = 0;
      }

      // Floating Golden Sparkles
      sparkles.forEach(sp => {
        const p = project(sp.x, sp.y + Math.sin(t + sp.phase) * 0.15, sp.z);
        const alpha = 0.35 + 0.55 * Math.sin(t * 2.5 + sp.phase);
        ctx.beginPath();
        ctx.arc(p.x, p.y, sp.size, 0, Math.PI * 2);
        ctx.fillStyle = `rgba(253, 230, 138, ${alpha})`;
        ctx.fill();
      });

      requestAnimationFrame(draw);
    }
