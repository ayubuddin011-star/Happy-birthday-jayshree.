```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Happy Birthday Jayshree 🌷 | Special Surprise</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Playfair Display, Poppins, Caveat (handwriting), and Dancing Script -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Caveat:wght@600;700&family=Dancing+Script:wght@600;700&family=Playfair+Display:ital,wght@0,600;0,700;0,800;1,500;1,600&family=Poppins:ital,wght@0,300;0,400;0,500;0,600;0,700;1,400&display=swap" rel="stylesheet">

  <style>
    :root {
      --bg-crimson-top: #440514;
      --bg-crimson-mid: #2c020c;
      --bg-crimson-bot: #160005;
      --gold-grad: linear-gradient(135deg, #fbbf24 0%, #f59e0b 45%, #ea580c 100%);
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      font-family: 'Poppins', sans-serif;
      background: radial-gradient(circle at 50% 25%, var(--bg-crimson-top) 0%, var(--bg-crimson-mid) 55%, var(--bg-crimson-bot) 100%);
      color: #fff;
    }

    .font-serif-display {
      font-family: 'Playfair Display', Georgia, serif;
    }

    .font-handwriting {
      font-family: 'Caveat', cursive;
    }

    .font-script {
      font-family: 'Dancing Script', cursive;
    }

    /* Ambient Bokeh & Particle Layer */
    #ambient-canvas, #fx-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
    }
    #ambient-canvas { z-index: 1; }
    #fx-canvas { z-index: 40; }

    /* Screen Transitions */
    .screen {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 1.25rem;
      z-index: 10;
      opacity: 0;
      pointer-events: none;
      transform: scale(0.97) translateY(10px);
      transition: opacity 0.65s cubic-bezier(0.22, 1, 0.36, 1), transform 0.65s cubic-bezier(0.22, 1, 0.36, 1);
      overflow-y: auto;
      overflow-x: hidden;
    }

    .screen.active {
      opacity: 1;
      pointer-events: auto;
      transform: scale(1) translateY(0);
    }

    /* Warm Gold Glowing Pill Button */
    .gold-btn {
      background: var(--gold-grad);
      color: #2b0902;
      font-weight: 700;
      border-radius: 9999px;
      box-shadow: 0 8px 25px rgba(245, 158, 11, 0.45), inset 0 2px 3px rgba(255, 255, 255, 0.55);
      transition: transform 0.2s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.2s ease, filter 0.2s ease;
      cursor: pointer;
      border: none;
      outline: none;
    }

    .gold-btn:hover {
      transform: translateY(-2px) scale(1.03);
      box-shadow: 0 12px 30px rgba(245, 158, 11, 0.65), inset 0 2px 4px rgba(255, 255, 255, 0.7);
    }

    .gold-btn:active {
      transform: scale(0.95);
    }

    /* PIN Input Glow & Shake */
    .pin-box {
      background: rgba(25, 2, 8, 0.72);
      border: 2px solid rgba(251, 191, 36, 0.65);
      box-shadow: 0 0 24px rgba(245, 158, 11, 0.28), inset 0 0 12px rgba(244, 63, 94, 0.2);
      transition: all 0.25s ease;
      user-select: text;
    }
    .pin-box:focus {
      outline: none;
      border-color: #fbbf24;
      box-shadow: 0 0 32px rgba(251, 191, 36, 0.55), inset 0 0 14px rgba(251, 191, 36, 0.2);
    }

    @keyframes shake {
      0%, 100% { transform: translateX(0); }
      20% { transform: translateX(-10px); }
      40% { transform: translateX(10px); }
      60% { transform: translateX(-7px); }
      80% { transform: translateX(7px); }
    }
    .animate-shake {
      animation: shake 0.42s ease-in-out;
      border-color: #fb7185 !important;
      box-shadow: 0 0 25px rgba(244, 63, 94, 0.7) !important;
    }

    /* Gift Box Bounce & Lid Animation */
    @keyframes giftFloat {
      0%, 100% { transform: translateY(0) rotate(0deg); }
      50% { transform: translateY(-8px) rotate(1.5deg); }
    }
    .gift-float {
      animation: giftFloat 2.8s ease-in-out infinite;
    }

    /* Screen 2 Red Splash */
    #screen-2 {
      background: radial-gradient(circle at 50% 40%, #ff2a55 0%, #e11d48 55%, #9f1239 100%);
    }

    @keyframes fadeUpSlow {
      0% { opacity: 0; transform: translateY(18px); }
      100% { opacity: 1; transform: translateY(0); }
    }
    .stagger-1 { opacity: 0; }
    .stagger-2 { opacity: 0; }
    .stagger-3 { opacity: 0; }
    .screen.active .stagger-1 { animation: fadeUpSlow 0.8s ease forwards 0.2s; }
    .screen.active .stagger-2 { animation: fadeUpSlow 0.9s ease forwards 0.65s; }
    .screen.active .stagger-3 { animation: fadeUpSlow 0.9s ease forwards 1.15s; }

    /* Screen 3 Peach Blush */
    #screen-3 {
      background: radial-gradient(circle at 50% 35%, #fde6dc 0%, #f6d5c8 60%, #ecc0af 100%);
      color: #4a0e1c;
    }

    @keyframes pulseGentle {
      0%, 100% { opacity: 0.45; transform: translateY(0); }
      50% { opacity: 0.95; transform: translateY(-3px); }
    }
    .pulse-hint {
      animation: pulseGentle 2.2s ease-in-out infinite;
    }

    /* Screen 4 Candle Flame & Smoke */
    @keyframes flicker {
      0%, 100% { transform: scale(1) rotate(-2deg); opacity: 0.96; }
      25% { transform: scale(1.08, 0.94) rotate(2deg); opacity: 1; }
      50% { transform: scale(0.95, 1.06) rotate(-1deg); opacity: 0.9; }
      75% { transform: scale(1.05, 0.97) rotate(3deg); opacity: 1; }
    }
    .candle-flame {
      transform-origin: bottom center;
      animation: flicker 0.9s infinite alternate ease-in-out;
    }

    @keyframes smokeRise {
      0% { opacity: 0.85; transform: translateY(0) scale(0.6); }
      100% { opacity: 0; transform: translateY(-38px) scale(1.8); }
    }
    .smoke-wisp {
      animation: smokeRise 1.4s ease-out forwards;
    }

    /* Screen 5 Balloons Sway */
    @keyframes balloonSway {
      0%, 100% { transform: translateY(0px) rotate(-3deg); }
      50% { transform: translateY(-9px) rotate(3deg); }
    }
    .balloon-item {
      animation: balloonSway 3.2s ease-in-out infinite;
      cursor: pointer;
      transition: transform 0.25s cubic-bezier(0.34, 1.56, 0.64, 1), opacity 0.25s ease;
    }
    .balloon-item:hover {
      transform: scale(1.1) translateY(-6px);
    }
    .balloon-item.popped {
      transform: scale(1.45);
      opacity: 0;
      pointer-events: none;
    }

    .reason-card {
      background: rgba(58, 6, 20, 0.78);
      border: 1px solid rgba(251, 113, 133, 0.45);
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.35), inset 0 0 12px rgba(244, 63, 94, 0.15);
      animation: fadeUpSlow 0.45s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    /* Screen 6 Polaroid Deck */
    .polaroid-stage {
      perspective: 1100px;
      touch-action: pan-y;
    }
    .polaroid-card {
      position: absolute;
      inset: 0;
      background: #fffdf9;
      border-radius: 14px;
      padding: 12px 12px 16px 12px;
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.55), 0 0 0 1px rgba(255, 255, 255, 0.6);
      transition: transform 0.5s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.45s ease;
      display: flex;
      flex-direction: column;
      cursor: grab;
    }
    .polaroid-card:active {
      cursor: grabbing;
    }

    /* Screen 7 Voice Waveform */
    .wave-bar {
      width: 3.5px;
      border-radius: 99px;
      background: rgba(255, 255, 255, 0.45);
      transition: height 0.18s ease, background-color 0.2s ease;
    }
    .wave-bar.active-bar {
      background: #ff4d79;
      box-shadow: 0 0 8px rgba(255, 77, 121, 0.7);
    }

    /* Screen 9 Lined Paper Letter */
    .lined-paper {
      background-color: #fffaf3;
      background-image: linear-gradient(to bottom, transparent 27px, rgba(225, 29, 72, 0.14) 28px);
      background-size: 100% 28px;
      line-height: 28px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.65), 0 0 30px rgba(251, 113, 133, 0.25);
    }

    /* Custom Scrollbar for Letter on tiny screens */
    ::-webkit-scrollbar {
      width: 4px;
    }
    ::-webkit-scrollbar-thumb {
      background: rgba(251, 191, 36, 0.4);
      border-radius: 99px;
    }
  </style>
</head>
<body>

  <!-- Background Ambient Bokeh Canvas -->
  <canvas id="ambient-canvas"></canvas>
  <!-- Foreground Fireworks / Confetti / Hearts FX Canvas -->
  <canvas id="fx-canvas"></canvas>

  <!-- Subtle Top-Right Ambient Music Box Toggle -->
  <button id="music-toggle" aria-label="Toggle Birthday Music"
    class="fixed top-4 right-4 z-50 w-10 h-10 rounded-full bg-white/15 backdrop-blur-md border border-white/25 flex items-center justify-center text-white shadow-lg hover:bg-white/25 active:scale-90 transition">
    <svg id="music-icon-off" class="w-5 h-5 text-amber-200" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" d="M9 19V6l12-3v13M9 19c0 1.105-1.343 2-3 2s-3-.895-3-2 1.343-2 3-2 3 .895 3 2zm12-3c0 1.105-1.343 2-3 2s-3-.895-3-2 1.343-2 3-2 3 .895 3 2z" />
      <line x1="3" y1="3" x2="21" y2="21" stroke="#fda4af" stroke-width="2.2" />
    </svg>
    <svg id="music-icon-on" class="w-5 h-5 text-amber-300 hidden animate-pulse" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" d="M9 19V6l12-3v13M9 19c0 1.105-1.343 2-3 2s-3-.895-3-2 1.343-2 3-2 3 .895 3 2zm12-3c0 1.105-1.343 2-3 2s-3-.895-3-2 1.343-2 3-2 3 .895 3 2z" />
    </svg>
  </button>

  <!-- =========================================================
       SCREEN 1: PIN LOCK SCREEN
  ========================================================== -->
  <section id="screen-1" class="screen active">
    <div class="w-full max-w-sm flex flex-col items-center text-center px-3">
      <!-- 3D-Style Red & Gold Gift Box SVG -->
      <div class="gift-float mb-5 drop-shadow-[0_12px_24px_rgba(244,63,94,0.45)]">
        <svg class="w-24 h-24" viewBox="0 0 120 120" fill="none">
          <defs>
            <linearGradient id="boxRed" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#ff3b6b" />
              <stop offset="100%" stop-color="#be123c" />
            </linearGradient>
            <linearGradient id="boxDark" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#9f1239" />
              <stop offset="100%" stop-color="#700b26" />
            </linearGradient>
            <linearGradient id="ribbonGold" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#fde047" />
              <stop offset="50%" stop-color="#f59e0b" />
              <stop offset="100%" stop-color="#d97706" />
            </linearGradient>
          </defs>
          <!-- Box Body -->
          <rect x="22" y="52" width="76" height="54" rx="10" fill="url(#boxRed)" />
          <rect x="22" y="52" width="76" height="10" fill="rgba(0,0,0,0.22)" />
          <!-- Vertical Gold Ribbon -->
          <rect x="52" y="52" width="16" height="54" fill="url(#ribbonGold)" />
          <!-- Box Lid -->
          <rect x="16" y="36" width="88" height="20" rx="7" fill="url(#boxRed)" stroke="#fda4af" stroke-width="0.8" />
          <rect x="52" y="36" width="16" height="20" fill="url(#ribbonGold)" />
          <!-- Gold Bow Loops -->
          <path d="M60 36 C44 14, 24 22, 34 36 C42 40, 54 38, 60 36 Z" fill="url(#ribbonGold)" />
          <path d="M60 36 C76 14, 96 22, 86 36 C78 40, 66 38, 60 36 Z" fill="url(#ribbonGold)" />
          <circle cx="60" cy="35" r="7" fill="#fef08a" stroke="#d97706" stroke-width="1.5" />
          <!-- Sparkles -->
          <circle cx="18" cy="24" r="2.5" fill="#fde047" />
          <circle cx="102" cy="28" r="2" fill="#fda4af" />
          <circle cx="96" cy="16" r="1.8" fill="#fef08a" />
        </svg>
      </div>

      <h1 class="font-serif-display text-3xl sm:text-4xl font-bold tracking-tight text-white mb-2 drop-shadow">
        A surprise is waiting
      </h1>
      <p class="text-rose-200/85 text-sm sm:text-base mb-6 font-light">
        Enter the PIN your friend gave you.
      </p>

      <!-- PIN Input Box -->
      <div class="w-full max-w-[270px] mb-3 relative">
        <input id="pin-input" type="password" inputmode="numeric" maxlength="4" autocomplete="off"
          placeholder="• • • •"
          class="pin-box w-full h-14 rounded-2xl text-center text-2xl tracking-[0.55em] font-semibold text-amber-200 placeholder-rose-300/35" />
      </div>

      <p id="pin-feedback" class="h-5 text-xs font-medium text-amber-300 mb-4 transition-all">
        <!-- Dynamic status / error hint -->
      </p>

      <button id="unlock-btn" class="gold-btn px-10 py-3.5 text-base tracking-wide">
        Unlock
      </button>
    </div>
  </section>

  <!-- =========================================================
       SCREEN 2: BOLD RED INTRO SPLASH
  ========================================================== -->
  <section id="screen-2" class="screen cursor-pointer">
    <div class="w-full max-w-md flex flex-col items-center text-center px-4">
      <p class="stagger-1 font-serif-display italic text-lg sm:text-xl text-rose-100/90 mb-2 tracking-wide">
        make a wish...
      </p>
      <h1 class="stagger-2 font-sans font-extrabold text-5xl sm:text-6xl leading-[1.06] tracking-tight text-white drop-shadow-[0_8px_24px_rgba(120,0,30,0.45)] mb-4">
        Happy<br/>Birthday
      </h1>
      <p class="stagger-3 text-rose-100/95 text-base sm:text-lg font-normal tracking-wide">
        to someone worth celebrating
      </p>
    </div>
  </section>

  <!-- =========================================================
       SCREEN 3: ANIMATED HEART-LEAF TREE SCREEN
  ========================================================== -->
  <section id="screen-3" class="screen cursor-pointer justify-between py-8">
    <div class="flex-1 w-full max-w-md flex flex-col items-center justify-center">
      <!-- Responsive Canvas for Growing Branch & Heart Canopy -->
      <div class="w-full max-w-[330px] aspect-square relative flex items-center justify-center">
        <canvas id="tree-canvas" class="w-full h-full"></canvas>
      </div>

      <div class="text-center mt-2 px-4">
        <p class="font-serif-display italic text-base sm:text-lg text-[#7f2d3e]/80 mb-1">
          it's officially your day
        </p>
        <h2 class="font-serif-display font-extrabold text-3xl sm:text-4xl text-[#c81d4e] leading-tight mb-2">
          Happy Birthday,<br/>Jayshree
        </h2>
        <p class="text-sm sm:text-base text-[#6d2334]/85 font-medium">
          and just like that, it's your day ✨
        </p>
      </div>
    </div>

    <p class="pulse-hint text-xs sm:text-sm font-medium text-[#7f2d3e]/75 tracking-wider pb-2">
      tap anywhere to continue
    </p>
  </section>

  <!-- =========================================================
       SCREEN 4: INTERACTIVE BIRTHDAY CAKE & CANDLES
  ========================================================== -->
  <section id="screen-4" class="screen justify-between py-8">
    <div class="text-center mt-2">
      <h2 class="font-serif-display text-2xl sm:text-3xl font-bold text-white mb-1">
        First things first 🎂
      </h2>
      <div class="flex justify-center gap-1.5 my-2">
        <span class="w-1.5 h-1.5 rounded-full bg-amber-400"></span>
        <span class="w-1.5 h-1.5 rounded-full bg-rose-400"></span>
        <span class="w-1.5 h-1.5 rounded-full bg-amber-400"></span>
        <span class="w-1.5 h-1.5 rounded-full bg-rose-400"></span>
      </div>
      <p id="cake-subtitle" class="font-script text-2xl sm:text-3xl text-rose-200 transition-all duration-300">
        Pop a candle on top 🕯️
      </p>
    </div>

    <!-- Center 2-Tier Chocolate-Drip Strawberry Cake SVG -->
    <div class="flex flex-col items-center justify-center my-auto w-full max-w-xs">
      <div id="cake-wrapper" class="relative w-64 sm:w-72 transition-transform duration-300">
        <svg viewBox="0 0 300 285" class="w-full h-auto drop-shadow-[0_18px_32px_rgba(0,0,0,0.6)]">
          <defs>
            <linearGradient id="cakePink" x1="0" y1="0" x2="1" y2="0">
              <stop offset="0%" stop-color="#f472b6" />
              <stop offset="50%" stop-color="#fb7185" />
              <stop offset="100%" stop-color="#e11d48" />
            </linearGradient>
            <linearGradient id="cakeCream" x1="0" y1="0" x2="1" y2="0">
              <stop offset="0%" stop-color="#ffe4e6" />
              <stop offset="50%" stop-color="#fff1f2" />
              <stop offset="100%" stop-color="#fecdd3" />
            </linearGradient>
            <linearGradient id="chocoDrip" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#5c2818" />
              <stop offset="100%" stop-color="#3b150b" />
            </linearGradient>
            <radialGradient id="flameGlow" cx="50%" cy="50%" r="50%">
              <stop offset="0%" stop-color="#fef08a" stop-opacity="0.9" />
              <stop offset="60%" stop-color="#f97316" stop-opacity="0.35" />
              <stop offset="100%" stop-color="#f97316" stop-opacity="0" />
            </radialGradient>
          </defs>

          <!-- Cake Stand -->
          <ellipse cx="150" cy="264" rx="56" ry="10" fill="#e2e8f0" />
          <path d="M138 232 L162 232 L168 262 L132 262 Z" fill="#cbd5e1" />
          <ellipse cx="150" cy="230" rx="124" ry="16" fill="#ffffff" />
          <ellipse cx="150" cy="227" rx="120" ry="13" fill="#f8fafc" />

          <!-- Bottom Tier -->
          <rect x="52" y="162" width="196" height="65" rx="14" fill="url(#cakePink)" />
          <!-- Bottom Tier Frosting Dots -->
          <g fill="#fff1f2">
            <circle cx="64" cy="224" r="6" /><circle cx="80" cy="225" r="6" />
            <circle cx="96" cy="226" r="6" /><circle cx="112" cy="226" r="6" />
            <circle cx="128" cy="227" r="6" /><circle cx="144" cy="227" r="6" />
            <circle cx="160" cy="227" r="6" /><circle cx="176" cy="226" r="6" />
            <circle cx="192" cy="226" r="6" /><circle cx="208" cy="225" r="6" />
            <circle cx="224" cy="224" r="6" /><circle cx="238" cy="223" r="6" />
          </g>
          <!-- Bottom Tier Chocolate Drip -->
          <path d="M52 166 Q52 156 66 156 L234 156 Q248 156 248 166 L248 182 C242 192 234 192 230 180 C224 170 218 172 214 190 C210 202 198 202 195 186 C191 172 182 174 178 194 C174 206 162 206 159 188 C155 173 145 173 141 190 C137 204 125 204 122 186 C118 172 108 172 104 192 C100 204 88 202 85 185 C81 172 72 172 68 188 C64 198 54 194 52 182 Z" fill="url(#chocoDrip)" />

          <!-- Top Tier -->
          <rect x="78" y="102" width="144" height="58" rx="12" fill="url(#cakeCream)" />
          <!-- Top Tier Chocolate Drip -->
          <path d="M78 106 Q78 96 92 96 L208 96 Q222 96 222 106 L222 122 C216 132 208 130 204 118 C199 108 192 110 188 128 C184 139 174 139 170 124 C166 110 156 110 152 128 C148 140 138 140 134 124 C130 110 120 110 116 128 C112 138 102 138 98 122 C94 110 84 112 78 122 Z" fill="url(#chocoDrip)" />

          <!-- Strawberries on Top -->
          <g>
            <!-- Left Strawberry -->
            <path d="M96 96 C90 84, 108 84, 102 96 C100 100, 98 100, 96 96 Z" fill="#e11d48" />
            <path d="M94 86 L99 89 L104 86 L99 84 Z" fill="#22c55e" />
            <!-- Right Strawberry -->
            <path d="M198 96 C192 84, 210 84, 204 96 C202 100, 200 100, 198 96 Z" fill="#e11d48" />
            <path d="M196 86 L201 89 L206 86 L201 84 Z" fill="#22c55e" />
          </g>

          <!-- 3 Striped Candles -->
          <!-- Candle 1 (Left) -->
          <g transform="translate(115, 58)">
            <rect x="0" y="0" width="10" height="38" rx="3" fill="#fff1f2" />
            <path d="M0 8 L10 13 L10 19 L0 14 Z M0 22 L10 27 L10 33 L0 28 Z" fill="#fb7185" />
            <line x1="5" y1="-6" x2="5" y2="0" stroke="#475569" stroke-width="2" />
            <!-- Flame -->
            <g class="candle-flames hidden">
              <circle cx="5" cy="-14" r="16" fill="url(#flameGlow)" />
              <path class="candle-flame" d="M5 -25 C11 -16, 10 -7, 5 -6 C0 -7, -1 -16, 5 -25 Z" fill="#fb923c" />
              <path class="candle-flame" d="M5 -21 C8 -15, 8 -9, 5 -8 C2 -9, 2 -15, 5 -21 Z" fill="#fef08a" />
            </g>
            <!-- Smoke -->
            <g class="candle-smoke hidden">
              <circle class="smoke-wisp" cx="5" cy="-12" r="4" fill="rgba(255,255,255,0.65)" />
            </g>
          </g>

          <!-- Candle 2 (Center) -->
          <g transform="translate(145, 52)">
            <rect x="0" y="0" width="10" height="44" rx="3" fill="#fff1f2" />
            <path d="M0 8 L10 13 L10 19 L0 14 Z M0 22 L10 27 L10 33 L0 28 Z M0 35 L10 40 L10 43 L0 39 Z" fill="#f43f5e" />
            <line x1="5" y1="-6" x2="5" y2="0" stroke="#475569" stroke-width="2" />
            <g class="candle-flames hidden">
              <circle cx="5" cy="-14" r="18" fill="url(#flameGlow)" />
              <path class="candle-flame" d="M5 -26 C11 -17, 10 -7, 5 -6 C0 -7, -1 -17, 5 -26 Z" fill="#fb923c" />
              <path class="candle-flame" d="M5 -22 C8 -15, 8 -9, 5 -8 C2 -9, 2 -15, 5 -22 Z" fill="#fef08a" />
            </g>
            <g class="candle-smoke hidden">
              <circle class="smoke-wisp" cx="5" cy="-12" r="4.5" fill="rgba(255,255,255,0.65)" />
            </g>
          </g>

          <!-- Candle 3 (Right) -->
          <g transform="translate(175, 58)">
            <rect x="0" y="0" width="10" height="38" rx="3" fill="#fff1f2" />
            <path d="M0 8 L10 13 L10 19 L0 14 Z M0 22 L10 27 L10 33 L0 28 Z" fill="#fb7185" />
            <line x1="5" y1="-6" x2="5" y2="0" stroke="#475569" stroke-width="2" />
            <g class="candle-flames hidden">
              <circle cx="5" cy="-14" r="16" fill="url(#flameGlow)" />
              <path class="candle-flame" d="M5 -25 C11 -16, 10 -7, 5 -6 C0 -7, -1 -16, 5 -25 Z" fill="#fb923c" />
              <path class="candle-flame" d="M5 -21 C8 -15, 8 -9, 5 -8 C2 -9, 2 -15, 5 -21 Z" fill="#fef08a" />
            </g>
            <g class="candle-smoke hidden">
              <circle class="smoke-wisp" cx="5" cy="-12" r="4" fill="rgba(255,255,255,0.65)" />
            </g>
          </g>
        </svg>
      </div>

      <!-- Revealed Birthday Text when Lit -->
      <p id="cake-wish-banner" class="font-serif-display font-bold text-2xl sm:text-3xl text-amber-300 mt-2 opacity-0 translate-y-2 transition-all duration-500 drop-shadow">
        Happy Birthday, Jayshree!
      </p>
    </div>

    <div class="pb-3">
      <button id="cake-action-btn" class="gold-btn px-8 py-3.5 text-base">
        Light the candles
      </button>
    </div>
  </section>

  <!-- =========================================================
       SCREEN 5: POP THE 5 BALLOONS ("5 REASONS YOU'RE LOVED")
  ========================================================== -->
  <section id="screen-5" class="screen justify-between py-6">
    <div class="text-center mt-1 px-2">
      <h2 class="font-serif-display text-2xl sm:text-3xl font-bold text-white">
        Pop the balloons 🎈
      </h2>
      <div class="flex justify-center gap-1.5 my-1.5">
        <span class="w-1.5 h-1.5 rounded-full bg-amber-400"></span>
        <span class="w-1.5 h-1.5 rounded-full bg-rose-400"></span>
        <span class="w-1.5 h-1.5 rounded-full bg-amber-400"></span>
      </div>
      <p class="font-script text-xl sm:text-2xl text-rose-200">
        Five little balloons, five big reasons you're loved ✨
      </p>
    </div>

    <!-- 5 Cute Pastel Balloons Row -->
    <div id="balloons-row" class="flex items-center justify-center gap-2 sm:gap-4 my-2 w-full max-w-md px-1">
      <!-- Balloon 0: Soft Pink -->
      <div class="balloon-item flex flex-col items-center" data-idx="0" style="animation-delay: 0s;">
        <svg class="w-14 sm:w-16 h-24 overflow-visible" viewBox="0 0 64 100">
          <ellipse cx="32" cy="34" rx="24" ry="29" fill="#f9a8d4" />
          <ellipse cx="24" cy="22" rx="5" ry="9" fill="rgba(255,255,255,0.45)" transform="rotate(-20 24 22)" />
          <!-- Cute Smiley -->
          <circle cx="25" cy="34" r="2.2" fill="#4a0e1c" />
          <circle cx="39" cy="34" r="2.2" fill="#4a0e1c" />
          <path d="M28 39 Q32 43 36 39" stroke="#4a0e1c" stroke-width="2" fill="none" stroke-linecap="round" />
          <polygon points="32,63 27,69 37,69" fill="#f472b6" />
          <path d="M32 69 Q28 82 34 96" stroke="rgba(255,255,255,0.5)" stroke-width="1.5" fill="none" />
        </svg>
      </div>

      <!-- Balloon 1: Coral -->
      <div class="balloon-item flex flex-col items-center" data-idx="1" style="animation-delay: 0.4s;">
        <svg class="w-14 sm:w-16 h-24 overflow-visible" viewBox="0 0 64 100">
          <ellipse cx="32" cy="34" rx="24" ry="29" fill="#fb7185" />
          <ellipse cx="24" cy="22" rx="5" ry="9" fill="rgba(255,255,255,0.45)" transform="rotate(-20 24 22)" />
          <circle cx="25" cy="34" r="2.2" fill="#4a0e1c" />
          <circle cx="39" cy="34" r="2.2" fill="#4a0e1c" />
          <path d="M28 39 Q32 43 36 39" stroke="#4a0e1c" stroke-width="2" fill="none" stroke-linecap="round" />
          <polygon points="32,63 27,69 37,69" fill="#e11d48" />
          <path d="M32 69 Q36 82 30 96" stroke="rgba(255,255,255,0.5)" stroke-width="1.5" fill="none" />
        </svg>
      </div>

      <!-- Balloon 2: Warm Gold -->
      <div class="balloon-item flex flex-col items-center" data-idx="2" style="animation-delay: 0.8s;">
        <svg class="w-14 sm:w-16 h-24 overflow-visible" viewBox="0 0 64 100">
          <ellipse cx="32" cy="34" rx="24" ry="29" fill="#fcd34d" />
          <ellipse cx="24" cy="22" rx="5" ry="9" fill="rgba(255,255,255,0.55)" transform="rotate(-20 24 22)" />
          <circle cx="25" cy="34" r="2.2" fill="#4a0e1c" />
          <circle cx="39" cy="34" r="2.2" fill="#4a0e1c" />
          <path d="M28 39 Q32 43 36 39" stroke="#4a0e1c" stroke-width="2" fill="none" stroke-linecap="round" />
          <polygon points="32,63 27,69 37,69" fill="#f59e0b" />
          <path d="M32 69 Q28 82 33 96" stroke="rgba(255,255,255,0.5)" stroke-width="1.5" fill="none" />
        </svg>
      </div>

      <!-- Balloon 3: Soft Rose -->
      <div class="balloon-item flex flex-col items-center" data-idx="3" style="animation-delay: 1.2s;">
        <svg class="w-14 sm:w-16 h-24 overflow-visible" viewBox="0 0 64 100">
          <ellipse cx="32" cy="34" rx="24" ry="29" fill="#fda4af" />
          <ellipse cx="24" cy="22" rx="5" ry="9" fill="rgba(255,255,255,0.45)" transform="rotate(-20 24 22)" />
          <circle cx="25" cy="34" r="2.2" fill="#4a0e1c" />
          <circle cx="39" cy="34" r="2.2" fill="#4a0e1c" />
          <path d="M28 39 Q32 43 36 39" stroke="#4a0e1c" stroke-width="2" fill="none" stroke-linecap="round" />
          <polygon points="32,63 27,69 37,69" fill="#fb7185" />
          <path d="M32 69 Q36 82 30 96" stroke="rgba(255,255,255,0.5)" stroke-width="1.5" fill="none" />
        </svg>
      </div>

      <!-- Balloon 4: Peach -->
      <div class="balloon-item flex flex-col items-center" data-idx="4" style="animation-delay: 1.6s;">
        <svg class="w-14 sm:w-16 h-24 overflow-visible" viewBox="0 0 64 100">
          <ellipse cx="32" cy="34" rx="24" ry="29" fill="#fdba74" />
          <ellipse cx="24" cy="22" rx="5" ry="9" fill="rgba(255,255,255,0.5)" transform="rotate(-20 24 22)" />
          <circle cx="25" cy="34" r="2.2" fill="#4a0e1c" />
          <circle cx="39" cy="34" r="2.2" fill="#4a0e1c" />
          <path d="M28 39 Q32 43 36 39" stroke="#4a0e1c" stroke-width="2" fill="none" stroke-linecap="round" />
          <polygon points="32,63 27,69 37,69" fill="#fb923c" />
          <path d="M32 69 Q28 82 34 96" stroke="rgba(255,255,255,0.5)" stroke-width="1.5" fill="none" />
        </svg>
      </div>
    </div>

    <!-- Revealed Reason Cards Stack -->
    <div id="reasons-container" class="w-full max-w-sm flex flex-col gap-2 my-auto min-h-[245px] justify-start px-1">
      <p id="balloon-prompt" class="text-center text-rose-200/60 text-xs italic my-auto">
        Tap each balloon above to reveal why you're so special...
      </p>
    </div>

    <div class="h-14 flex items-center justify-center">
      <button id="balloons-next-btn" class="gold-btn px-8 py-3 text-base hidden">
        Keep going →
      </button>
    </div>
  </section>

  <!-- =========================================================
       SCREEN 6: SWIPEABLE POLAROID MEMORY DECK
  ========================================================== -->
  <section id="screen-6" class="screen justify-between py-7">
    <div class="text-center mt-1">
      <h2 class="font-serif-display text-2xl sm:text-3xl font-bold text-white">
        Little moments, big memories 📸
      </h2>
      <div class="flex justify-center gap-1.5 my-1.5">
        <span class="w-1.5 h-1.5 rounded-full bg-amber-400"></span>
        <span class="w-1.5 h-1.5 rounded-full bg-rose-400"></span>
        <span class="w-1.5 h-1.5 rounded-full bg-amber-400"></span>
      </div>
      <p class="font-script text-xl sm:text-2xl text-rose-200">
        swipe through, one by one 🤍
      </p>
    </div>

    <!-- Polaroid Stack Container -->
    <div class="flex flex-col items-center justify-center my-auto w-full">
      <div id="polaroid-deck" class="polaroid-stage relative w-[265px] sm:w-[290px] h-[355px] sm:h-[385px]">
        <!-- Cards injected via JS -->
      </div>

      <!-- Pagination Dots -->
      <div id="polaroid-dots" class="flex items-center justify-center gap-2 mt-5">
        <!-- Dots injected via JS -->
      </div>
    </div>

    <div class="pb-2">
      <button id="polaroid-next-btn" class="gold-btn px-8 py-3.5 text-base">
        Keep going →
      </button>
    </div>
  </section>

  <!-- =========================================================
       SCREEN 7: VOICE NOTE CARD
  ========================================================== -->
  <section id="screen-7" class="screen justify-between py-8">
    <div class="text-center mt-2 px-3">
      <p class="font-serif-display italic text-base sm:text-lg text-rose-200/85 mb-1">
        Something just for you to hear...
      </p>
      <h2 class="font-serif-display text-2xl sm:text-3xl font-bold text-white leading-snug">
        because some feelings<br/>sound better ❤️
      </h2>
    </div>

    <!-- Frosted-Rose Audio Player Card -->
    <div class="w-full max-w-sm rounded-3xl p-5 sm:p-6 bg-gradient-to-br from-rose-500/25 via-rose-900/40 to-black/50 backdrop-blur-xl border border-rose-300/30 shadow-[0_20px_50px_rgba(0,0,0,0.5)] my-auto">
      <div class="flex items-center justify-between mb-3">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-rose-500/30 border border-rose-300/40 flex items-center justify-center text-rose-200">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 18.75a6 6 0 006-6v-1.5m-6 7.5a6 6 0 01-6-6v-1.5m6 7.5v3.75m-3.75 0h7.5M12 15.75a3 3 0 01-3-3V4.5a3 3 0 116 0v8.25a3 3 0 01-3 3z" />
            </svg>
          </div>
          <div class="text-left">
            <h3 class="font-serif-display font-bold text-lg text-white leading-tight">
              A voice just for you 🤍
            </h3>
            <span class="inline-flex items-center gap-1 text-[11px] font-medium text-amber-200/95 bg-rose-500/25 border border-rose-300/30 rounded-full px-2.5 py-0.5 mt-1">
              🐾 Cute Kitty "Meow" Birthday Song
            </span>
          </div>
        </div>
        <span class="text-rose-300 text-lg">♡</span>
      </div>

      <p class="text-xs sm:text-sm text-rose-100/80 text-left mb-5 leading-relaxed">
        Tap play to hear a cute little kitty sing Happy Birthday just for you, Jayshree 🐱🎶
      </p>

      <!-- Multi-Bar Audio Waveform Visualizer -->
      <div id="waveform-container" class="flex items-center justify-between gap-[3px] h-11 px-1 mb-2">
        <!-- 34 bars generated by JS -->
      </div>

      <!-- Timers -->
      <div class="flex justify-between text-[11px] font-medium text-rose-200/75 mb-4 px-1">
        <span id="voice-current-time">00:00</span>
        <span>00:14</span>
      </div>

      <!-- Vibrant Pink Play/Pause Button -->
      <div class="flex justify-center">
        <button id="voice-play-btn" aria-label="Play or Pause Voice Note"
          class="w-14 h-14 rounded-full bg-gradient-to-tr from-rose-600 to-pink-500 flex items-center justify-center text-white shadow-[0_0_25px_rgba(244,63,94,0.65)] hover:scale-105 active:scale-95 transition">
          <svg id="voice-play-icon" class="w-6 h-6 ml-0.5" fill="currentColor" viewBox="0 0 24 24">
            <path d="M8 5v14l11-7z" />
          </svg>
          <svg id="voice-pause-icon" class="w-6 h-6 hidden" fill="currentColor" viewBox="0 0 24 24">
            <path d="M6 19h4V5H6v14zm8-14v14h4V5h-4z" />
          </svg>
        </button>
      </div>
    </div>

    <!-- Bottom Glowing Mic + Tap to Continue -->
    <div class="flex flex-col items-center gap-3 pb-2">
      <div class="w-12 h-12 rounded-full bg-rose-500/20 border border-rose-400/40 flex items-center justify-center shadow-[0_0_20px_rgba(244,63,94,0.4)]">
        <svg class="w-6 h-6 text-rose-300" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M12 18.75a6 6 0 006-6v-1.5m-6 7.5a6 6 0 01-6-6v-1.5m6 7.5v3.75m-3.75 0h7.5M12 15.75a3 3 0 01-3-3V4.5a3 3 0 116 0v8.25a3 3 0 01-3 3z" />
        </svg>
      </div>
      <button id="voice-next-btn"
        class="px-7 py-3 rounded-full bg-gradient-to-r from-rose-600 to-pink-600 text-white text-xs sm:text-sm font-bold tracking-widest uppercase shadow-[0_8px_24px_rgba(225,29,72,0.5)] flex items-center gap-2 hover:scale-105 active:scale-95 transition">
        <span class="w-2.5 h-2.5 rounded-full bg-white animate-ping"></span>
        TAP TO CONTINUE
      </button>
    </div>
  </section>

  <!-- =========================================================
       SCREEN 8: CUTE TINY BIRTHDAY PARTY ANIMATION
  ========================================================== -->
  <section id="screen-8" class="screen justify-between py-6">
    <div class="text-center mt-1">
      <h2 class="font-serif-display text-2xl sm:text-3xl font-bold text-white">
        A tiny birthday party for you 🐾
      </h2>
      <div class="flex justify-center gap-1.5 my-1">
        <span class="w-1.5 h-1.5 rounded-full bg-amber-400"></span>
        <span class="w-1.5 h-1.5 rounded-full bg-rose-400"></span>
        <span class="w-1.5 h-1.5 rounded-full bg-amber-400"></span>
      </div>
      <p class="font-script text-2xl text-rose-200">
        enjoy 🎉
      </p>
    </div>

    <!-- Framed Vertical Illustrated Kittens Party Scene -->
    <div class="relative w-full max-w-[300px] my-auto">
      <!-- Top Decorative Bunting Flags -->
      <svg class="w-full h-7 -mb-2 relative z-20" viewBox="0 0 300 28" preserveAspectRatio="none">
        <path d="M0 4 Q150 18 300 4" stroke="#fde047" stroke-width="1.5" fill="none" />
        <polygon points="15,6 35,8 24,22" fill="#fb7185" />
        <polygon points="48,9 68,11 57,25" fill="#fbbf24" />
        <polygon points="82,11 102,12 91,26" fill="#38bdf8" />
        <polygon points="116,12 136,12 126,26" fill="#f472b6" />
        <polygon points="150,12 170,12 160,26" fill="#a78bfa" />
        <polygon points="184,12 204,11 193,26" fill="#fb7185" />
        <polygon points="218,11 238,9 227,25" fill="#fbbf24" />
        <polygon points="252,8 272,6 261,22" fill="#34d399" />
      </svg>

      <!-- White Framed Card -->
      <div class="relative rounded-3xl p-2.5 bg-white/95 shadow-[0_20px_50px_rgba(0,0,0,0.65)] border-2 border-amber-200/80">
        <div class="relative w-full aspect-[4/5] rounded-2xl overflow-hidden bg-[#f5ebe0]">
          <canvas id="kittens-canvas" class="w-full h-full block"></canvas>

          <!-- Replay / Pause Overlay Button -->
          <button id="kittens-toggle-btn" aria-label="Pause or Replay Animation"
            class="absolute bottom-3 right-3 px-3 py-1.5 rounded-full bg-black/55 backdrop-blur-md text-white text-xs font-medium flex items-center gap-1.5 hover:bg-black/75 transition">
            <span id="kittens-btn-label">↻ Replay</span>
          </button>
        </div>

        <!-- Bottom Corner Glowing Candle Icons -->
        <div class="absolute -bottom-3 -left-2 w-9 h-9 rounded-full bg-gradient-to-tr from-rose-500 to-amber-400 flex items-center justify-center shadow-lg border-2 border-white text-sm">
          🕯️
        </div>
        <div class="absolute -bottom-3 -right-2 w-9 h-9 rounded-full bg-gradient-to-tr from-amber-400 to-rose-500 flex items-center justify-center shadow-lg border-2 border-white text-sm">
          🧁
        </div>
      </div>
    </div>

    <div class="pb-2 pt-3">
      <button id="kittens-next-btn" class="gold-btn px-10 py-3.5 text-base">
        Continue
      </button>
    </div>
  </section>

  <!-- =========================================================
       SCREEN 9: GRAND FINALE FIREWORKS & OPENING GIFT LETTER
  ========================================================== -->
  <section id="screen-9" class="screen justify-between py-6">
    <!-- Top Header -->
    <div class="text-center mt-1 z-10">
      <p class="text-xs sm:text-sm font-bold tracking-[0.28em] uppercase text-rose-200/90">
        HAPPY BIRTHDAY
      </p>
      <h1 class="font-serif-display font-extrabold text-4xl sm:text-5xl text-amber-300 drop-shadow-[0_4px_18px_rgba(251,191,36,0.45)]">
        Jayshree!
      </h1>
    </div>

    <!-- Center Stage: Either Typewriter + Gift Box OR Lined Cream Letter Card -->
    <div id="finale-stage" class="w-full max-w-sm my-auto flex flex-col items-center justify-center z-10 px-2">
      <!-- Gift Box View (Initial) -->
      <div id="finale-gift-view" class="w-full flex flex-col items-center text-center transition-all duration-500">
        <!-- Typewriter Message Lines -->
        <div id="typewriter-box" class="min-h-[115px] flex flex-col items-center justify-center gap-1.5 mb-5 px-2 font-script text-xl sm:text-2xl text-rose-100 leading-snug">
          <!-- Lines typed dynamically -->
        </div>

        <!-- Interactive 3D Gift Box with Floating Smiling Balloons -->
        <button id="open-gift-btn" class="group relative flex flex-col items-center focus:outline-none cursor-pointer my-2">
          <!-- Cute Mini Balloons Floating Behind Gift -->
          <div class="flex gap-4 -mb-3 opacity-90 group-hover:-translate-y-2 transition-transform duration-300">
            <span class="text-2xl animate-bounce" style="animation-delay: 0s;">🎈</span>
            <span class="text-2xl animate-bounce" style="animation-delay: 0.25s;">💖</span>
            <span class="text-2xl animate-bounce" style="animation-delay: 0.5s;">🎈</span>
          </div>

          <div class="gift-float drop-shadow-[0_16px_32px_rgba(244,63,94,0.55)] group-hover:scale-105 transition-transform">
            <svg class="w-28 h-28" viewBox="0 0 120 120" fill="none">
              <rect x="20" y="50" width="80" height="56" rx="11" fill="url(#boxRed)" />
              <rect x="20" y="50" width="80" height="10" fill="rgba(0,0,0,0.22)" />
              <rect x="52" y="50" width="16" height="56" fill="url(#ribbonGold)" />
              <g id="finale-gift-lid" class="transition-transform duration-500 origin-bottom">
                <rect x="14" y="34" width="92" height="20" rx="7" fill="url(#boxRed)" stroke="#fecdd3" stroke-width="1" />
                <rect x="52" y="34" width="16" height="20" fill="url(#ribbonGold)" />
                <path d="M60 34 C43 12, 22 20, 33 34 C41 38, 54 36, 60 34 Z" fill="url(#ribbonGold)" />
                <path d="M60 34 C77 12, 98 20, 87 34 C79 38, 66 36, 60 34 Z" fill="url(#ribbonGold)" />
                <circle cx="60" cy="33" r="7.5" fill="#fef08a" stroke="#d97706" stroke-width="1.5" />
              </g>
            </svg>
          </div>

          <span class="mt-3 text-sm font-medium text-amber-200 bg-white/10 backdrop-blur-md px-4 py-1.5 rounded-full border border-amber-300/30 animate-pulse">
            Tap the gift to open it 💌
          </span>
        </button>

        <p class="mt-5 font-serif-display italic text-sm text-rose-200/85">
          — with love, Yourr_ayub😇
        </p>
      </div>

      <!-- Lined Cream-Paper Personal Birthday Letter Card (Revealed on Gift Tap) -->
      <div id="finale-letter-view" class="hidden w-full flex-col items-center animate-[fadeUpSlow_0.6s_ease_forwards]">
        <div class="lined-paper w-full rounded-2xl p-5 sm:p-6 text-[#3b0a16] relative border-2 border-amber-200 max-h-[62vh] overflow-y-auto">
          <div class="text-center border-b border-rose-300/50 pb-2 mb-3">
            <span class="font-serif-display font-bold text-lg text-[#be123c] tracking-wide">
              ♡ For Jayshree ♡
            </span>
          </div>

          <div class="font-handwriting text-xl sm:text-[22px] leading-[28px] text-[#2b0912] text-left space-y-3">
            <p class="font-bold text-[#9f1239]">Dear Jayshree,</p>
            <p>
              happy birthday to you jayshree 🌷<br/>
              Mahadev bless you all time 😇<br/>
              Today is your 🌿🌀<br/>
              Injoy your day special wishes to me 🫠🫣
            </p>
            <p>
              May Mahadev always bless you with endless happiness, good health, and every dream your heart wishes for. Keep smiling and shining always!
            </p>
            <p class="pt-1 font-bold text-[#be123c] text-right">
              With warm wishes,<br/>
              Yourr_ayub😇
            </p>
          </div>
        </div>
      </div>
    </div>

    <!-- Bottom Watch Again Button -->
    <div class="z-10 pb-2 pt-2">
      <button id="watch-again-btn"
        class="px-6 py-2.5 rounded-full bg-white/15 hover:bg-white/25 backdrop-blur-md border border-white/25 text-white text-sm font-medium flex items-center gap-2 transition active:scale-95">
        <span>↻</span> Watch again
      </button>
    </div>
  </section>

  <script>
    /*************************************************************************
     * 1. STATE & CONFIGURATION
     *************************************************************************/
    const CORRECT_PIN = '1312';
    let currentScreen = 1;
    let screen2Timer = null;

    // Uploaded Photos for Jayshree's Polaroid Deck
    const POLAROID_PHOTOS = [
      { src: '14764.jpg', caption: 'Happy Birthday 🌷', tilt: -3 },
      { src: '14765.jpg', caption: 'Pretty Soul 💗', tilt: 2.5 },
      { src: '14766.jpg', caption: 'Sweetheart 🌸', tilt: -2 },
      { src: '14763.jpg', caption: 'Gorgeous Girl ✨', tilt: 3 },
      { src: '14769.jpg', caption: 'Dream Girl 💖', tilt: -1.5 }
    ];

    // 5 Balloon Reasons
    const BALLOON_REASONS = [
      { num: 'REASON NO. 1 🤍', text: 'Your laugh is my favourite sound' },
      { num: 'REASON NO. 2 🤍', text: 'You are always there when I need you' },
      { num: 'REASON NO. 3 🤍', text: 'You make ordinary days feel special' },
      { num: 'REASON NO. 4 🤍', text: 'You are the kindest soul I know' },
      { num: 'REASON NO. 5 🤍', text: 'You make everyone around you smile' }
    ];

    /*************************************************************************
     * 2. WEB AUDIO API MUSIC BOX & SOUND EFFECTS (No external URLs needed)
     *************************************************************************/
    class BirthdaySoundEngine {
      constructor() {
        this.ctx = null;
        this.isBgPlaying = false;
        this.bgInterval = null;
        this.noteIdx = 0;
        // Gentle "Happy Birthday" music-box notes in Hz (F major)
        this.melody = [
          { f: 261.63, d: 0.35 }, { f: 261.63, d: 0.25 }, { f: 293.66, d: 0.6 }, { f: 261.63, d: 0.6 }, { f: 349.23, d: 0.6 }, { f: 329.63, d: 1.0 },
          { f: 261.63, d: 0.35 }, { f: 261.63, d: 0.25 }, { f: 293.66, d: 0.6 }, { f: 261.63, d: 0.6 }, { f: 392.00, d: 0.6 }, { f: 349.23, d: 1.0 },
          { f: 261.63, d: 0.35 }, { f: 261.63, d: 0.25 }, { f: 523.25, d: 0.6 }, { f: 440.00, d: 0.6 }, { f: 349.23, d: 0.6 }, { f: 329.63, d: 0.6 }, { f: 293.66, d: 1.0 },
          { f: 466.16, d: 0.35 }, { f: 466.16, d: 0.25 }, { f: 440.00, d: 0.6 }, { f: 349.23, d: 0.6 }, { f: 392.00, d: 0.6 }, { f: 349.23, d: 1.1 }
        ];
      }

      ensureContext() {
        if (!this.ctx) {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          this.ctx = new AudioCtx();
        }
        if (this.ctx.state === 'suspended') {
          this.ctx.resume();
        }
      }

      playTone(freq, duration = 0.5, volume = 0.08, type = 'sine') {
        try {
          this.ensureContext();
          const now = this.ctx.currentTime;
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = type;
          osc.frequency.setValueAtTime(freq, now);

          gain.gain.setValueAtTime(0.0001, now);
          gain.gain.exponentialRampToValueAtTime(volume, now + 0.03);
          gain.gain.exponentialRampToValueAtTime(0.0001, now + duration);

          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(now);
          osc.stop(now + duration + 0.05);
        } catch (e) { /* Ignore autoplay restrictions until user gesture */ }
      }

      playPop() {
        try {
          this.ensureContext();
          const now = this.ctx.currentTime;

          // 1. Soft, warm bubble-like pitch-drop pop (smooth sine wave)
          const bubbleOsc = this.ctx.createOscillator();
          const bubbleGain = this.ctx.createGain();
          bubbleOsc.type = 'sine';
          bubbleOsc.frequency.setValueAtTime(340, now);
          bubbleOsc.frequency.exponentialRampToValueAtTime(580, now + 0.045);
          bubbleOsc.frequency.exponentialRampToValueAtTime(160, now + 0.13);

          bubbleGain.gain.setValueAtTime(0.001, now);
          bubbleGain.gain.linearRampToValueAtTime(0.14, now + 0.015);
          bubbleGain.gain.exponentialRampToValueAtTime(0.0008, now + 0.14);

          bubbleOsc.connect(bubbleGain);
          bubbleGain.connect(this.ctx.destination);
          bubbleOsc.start(now);
          bubbleOsc.stop(now + 0.15);

          // 2. Very gentle, low-pass filtered air puff (no harshness)
          const bufferSize = Math.floor(this.ctx.sampleRate * 0.07);
          const noiseBuffer = this.ctx.createBuffer(1, bufferSize, this.ctx.sampleRate);
          const data = noiseBuffer.getChannelData(0);
          for (let i = 0; i < bufferSize; i++) {
            data[i] = (Math.random() * 2 - 1) * Math.exp(-i / (this.ctx.sampleRate * 0.016));
          }
          const noise = this.ctx.createBufferSource();
          noise.buffer = noiseBuffer;

          const lowpass = this.ctx.createBiquadFilter();
          lowpass.type = 'lowpass';
          lowpass.frequency.setValueAtTime(750, now);

          const noiseGain = this.ctx.createGain();
          noiseGain.gain.setValueAtTime(0.12, now);
          noiseGain.gain.exponentialRampToValueAtTime(0.001, now + 0.065);

          noise.connect(lowpass);
          lowpass.connect(noiseGain);
          noiseGain.connect(this.ctx.destination);
          noise.start(now);

          // 3. Delicate fairy-sparkle chime right after the soft pop
          setTimeout(() => this.playTone(987.77, 0.22, 0.045, 'sine'), 45);
          setTimeout(() => this.playTone(1318.51, 0.26, 0.035, 'sine'), 95);
        } catch (e) { /* Ignore audio context errors */ }
      }

      // Expressive Cute Cat "Meow" Synthesizer tuned to musical pitch
      playCatMeow(targetFreq, duration = 0.42, volume = 0.16) {
        try {
          this.ensureContext();
          const now = this.ctx.currentTime;

          // Rich harmonic source (sawtooth + triangle blend for feline vocal cords)
          const osc1 = this.ctx.createOscillator();
          const osc2 = this.ctx.createOscillator();
          osc1.type = 'sawtooth';
          osc2.type = 'triangle';

          // Pitch glide: starts slightly lower ("m-"), rises into vowel ("-eow"), slight cute tail drop
          osc1.frequency.setValueAtTime(targetFreq * 0.84, now);
          osc1.frequency.exponentialRampToValueAtTime(targetFreq * 1.04, now + duration * 0.32);
          osc1.frequency.exponentialRampToValueAtTime(targetFreq * 0.96, now + duration);

          osc2.frequency.setValueAtTime(targetFreq * 1.68, now);
          osc2.frequency.exponentialRampToValueAtTime(targetFreq * 2.08, now + duration * 0.32);
          osc2.frequency.exponentialRampToValueAtTime(targetFreq * 1.92, now + duration);

          // Formant filter sweeping "m" -> "ee" -> "ow"
          const formant = this.ctx.createBiquadFilter();
          formant.type = 'bandpass';
          formant.Q.setValueAtTime(3.6, now);
          formant.frequency.setValueAtTime(720, now);
          formant.frequency.exponentialRampToValueAtTime(1650, now + duration * 0.35);
          formant.frequency.exponentialRampToValueAtTime(920, now + duration);

          const env = this.ctx.createGain();
          env.gain.setValueAtTime(0.0001, now);
          env.gain.linearRampToValueAtTime(volume, now + duration * 0.18);
          env.gain.setValueAtTime(volume * 0.88, now + duration * 0.65);
          env.gain.exponentialRampToValueAtTime(0.0001, now + duration);

          const osc2Gain = this.ctx.createGain();
          osc2Gain.gain.setValueAtTime(0.35, now);

          osc1.connect(formant);
          osc2.connect(osc2Gain);
          osc2Gain.connect(formant);
          formant.connect(env);
          env.connect(this.ctx.destination);

          osc1.start(now);
          osc2.start(now);
          osc1.stop(now + duration + 0.03);
          osc2.stop(now + duration + 0.03);
        } catch (e) { /* Ignore audio context errors */ }
      }

      playSparkle() {
        [523.25, 659.25, 783.99, 1046.5].forEach((freq, i) => {
          setTimeout(() => this.playTone(freq, 0.45, 0.09, 'sine'), i * 85);
        });
      }

      toggleBgMusic(forceOn = null) {
        this.ensureContext();
        const nextState = forceOn !== null ? forceOn : !this.isBgPlaying;
        if (nextState === this.isBgPlaying) return;

        this.isBgPlaying = nextState;
        const iconOff = document.getElementById('music-icon-off');
        const iconOn = document.getElementById('music-icon-on');

        if (this.isBgPlaying) {
          iconOff.classList.add('hidden');
          iconOn.classList.remove('hidden');
          this.noteIdx = 0;
          this.bgInterval = setInterval(() => {
            if (!this.isBgPlaying) return;
            const n = this.melody[this.noteIdx % this.melody.length];
            this.playTone(n.f, n.d * 1.15, 0.055, 'sine');
            this.noteIdx++;
          }, 520);
        } else {
          iconOn.classList.add('hidden');
          iconOff.classList.remove('hidden');
          clearInterval(this.bgInterval);
        }
      }
    }

    const sound = new BirthdaySoundEngine();

    document.getElementById('music-toggle').addEventListener('click', () => {
      sound.toggleBgMusic();
    });

    /*************************************************************************
     * 3. AMBIENT BOKEH & FOREGROUND FX CANVAS (Confetti, Hearts, Fireworks)
     *************************************************************************/
    const ambientCanvas = document.getElementById('ambient-canvas');
    const ambientCtx = ambientCanvas.getContext('2d');
    const fxCanvas = document.getElementById('fx-canvas');
    const fxCtx = fxCanvas.getContext('2d');

    let bokehParticles = [];
    let fxParticles = [];
    let fireworksActive = false;
    let fireworkTimer = 0;

    function resizeCanvases() {
      ambientCanvas.width = window.innerWidth;
      ambientCanvas.height = window.innerHeight;
      fxCanvas.width = window.innerWidth;
      fxCanvas.height = window.innerHeight;
    }
    window.addEventListener('resize', resizeCanvases);
    resizeCanvases();

    // Initialize floating bokeh circles
    for (let i = 0; i < 28; i++) {
      bokehParticles.push({
        x: Math.random() * window.innerWidth,
        y: Math.random() * window.innerHeight,
        r: 8 + Math.random() * 34,
        vx: (Math.random() - 0.5) * 0.35,
        vy: -0.15 - Math.random() * 0.35,
        alpha: 0.05 + Math.random() * 0.14,
        color: Math.random() > 0.35 ? '251, 113, 133' : '251, 191, 36'
      });
    }

    function spawnBurst(x, y, count = 35, mode = 'confetti') {
      const colors = ['#fbbf24', '#fb7185', '#f43f5e', '#fde047', '#ffffff', '#f9a8d4', '#38bdf8'];
      for (let i = 0; i < count; i++) {
        const angle = (Math.PI * 2 * i) / count + (Math.random() - 0.5) * 0.4;
        const speed = mode === 'firework' ? (2 + Math.random() * 5.5) : (2.5 + Math.random() * 6.5);
        fxParticles.push({
          x,
          y,
          vx: Math.cos(angle) * speed,
          vy: Math.sin(angle) * speed - (mode === 'confetti' ? 2 : 0),
          size: mode === 'heart' ? (7 + Math.random() * 6) : (3 + Math.random() * 4.5),
          color: colors[Math.floor(Math.random() * colors.length)],
          alpha: 1,
          decay: 0.012 + Math.random() * 0.014,
          gravity: mode === 'heart' ? -0.05 : 0.11,
          mode
        });
      }
    }

    function drawHeartShape(ctx, x, y, size, color, alpha) {
      ctx.save();
      ctx.globalAlpha = Math.max(0, alpha);
      ctx.fillStyle = color;
      ctx.beginPath();
      const topCurveHeight = size * 0.3;
      ctx.moveTo(x, y + topCurveHeight);
      ctx.bezierCurveTo(x, y, x - size / 2, y, x - size / 2, y + topCurveHeight);
      ctx.bezierCurveTo(x - size / 2, y + (size + topCurveHeight) / 2, x, y + (size + topCurveHeight) / 1.3, x, y + size);
      ctx.bezierCurveTo(x, y + (size + topCurveHeight) / 1.3, x + size / 2, y + (size + topCurveHeight) / 2, x + size / 2, y + topCurveHeight);
      ctx.bezierCurveTo(x + size / 2, y, x, y, x, y + topCurveHeight);
      ctx.closePath();
      ctx.fill();
      ctx.restore();
    }

    function animateGlobalCanvases() {
      // 1. Bokeh Layer
      ambientCtx.clearRect(0, 0, ambientCanvas.width, ambientCanvas.height);
      for (const p of bokehParticles) {
        p.x += p.vx;
        p.y += p.vy;
        if (p.y < -50) p.y = ambientCanvas.height + 50;
        if (p.x < -50) p.x = ambientCanvas.width + 50;
        if (p.x > ambientCanvas.width + 50) p.x = -50;

        ambientCtx.beginPath();
        ambientCtx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
        ambientCtx.fillStyle = `rgba(${p.color}, ${p.alpha})`;
        ambientCtx.fill();
      }

      // 2. Foreground FX Layer (Fireworks, Confetti, Hearts)
      fxCtx.clearRect(0, 0, fxCanvas.width, fxCanvas.height);

      if (fireworksActive) {
        fireworkTimer++;
        if (fireworkTimer % 36 === 0) {
          const rx = fxCanvas.width * (0.18 + Math.random() * 0.64);
          const ry = fxCanvas.height * (0.14 + Math.random() * 0.35);
          spawnBurst(rx, ry, 42, 'firework');
        }
      }

      for (let i = fxParticles.length - 1; i >= 0; i--) {
        const pt = fxParticles[i];
        pt.x += pt.vx;
        pt.y += pt.vy;
        pt.vy += pt.gravity;
        pt.vx *= 0.985;
        pt.alpha -= pt.decay;

        if (pt.alpha <= 0) {
          fxParticles.splice(i, 1);
          continue;
        }

        if (pt.mode === 'heart') {
          drawHeartShape(fxCtx, pt.x, pt.y, pt.size, pt.color, pt.alpha);
        } else {
          fxCtx.save();
          fxCtx.globalAlpha = Math.max(0, pt.alpha);
          fxCtx.fillStyle = pt.color;
          fxCtx.beginPath();
          fxCtx.arc(pt.x, pt.y, pt.size, 0, Math.PI * 2);
          fxCtx.fill();
          fxCtx.restore();
        }
      }

      requestAnimationFrame(animateGlobalCanvases);
    }

    /*************************************************************************
     * 4. NAVIGATION CONTROLLER
     *************************************************************************/
    function goToScreen(num) {
      clearTimeout(screen2Timer);
      stopVoiceNote();

      document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
      const target = document.getElementById(`screen-${num}`);
      if (target) {
        target.classList.add('active');
        currentScreen = num;
      }

      fireworksActive = (num === 9);

      if (num === 2) {
        sound.playSparkle();
        screen2Timer = setTimeout(() => goToScreen(3), 3100);
      } else if (num === 3) {
        startTreeAnimation();
      } else if (num === 6) {
        renderPolaroidDeck();
      } else if (num === 8) {
        startKittensAnimation();
      } else if (num === 9) {
        startFinaleSequence();
      }
    }

    /*************************************************************************
     * 5. SCREEN 1: PIN LOCK LOGIC (PIN: 1312)
     *************************************************************************/
    const pinInput = document.getElementById('pin-input');
    const pinFeedback = document.getElementById('pin-feedback');
    const unlockBtn = document.getElementById('unlock-btn');

    function attemptUnlock() {
      const val = pinInput.value.trim();
      if (val === CORRECT_PIN) {
        pinFeedback.textContent = 'Opening... ✨';
        pinFeedback.classList.remove('text-rose-400');
        pinFeedback.classList.add('text-amber-300');
        sound.toggleBgMusic(true);
        spawnBurst(window.innerWidth / 2, window.innerHeight / 2, 30, 'confetti');
        setTimeout(() => goToScreen(2), 650);
      } else {
        pinFeedback.textContent = 'Incorrect PIN — hint: try 1312 💌';
        pinFeedback.classList.remove('text-amber-300');
        pinFeedback.classList.add('text-rose-300');
        pinInput.classList.remove('animate-shake');
        void pinInput.offsetWidth; // trigger reflow
        pinInput.classList.add('animate-shake');
        pinInput.value = '';
        pinInput.focus();
      }
    }

    unlockBtn.addEventListener('click', attemptUnlock);
    pinInput.addEventListener('keyup', (e) => {
      if (e.key === 'Enter' || pinInput.value.length === 4) {
        attemptUnlock();
      }
    });

    /*************************************************************************
     * 6. SCREEN 2 & 3: SPLASH & HEART-LEAF TREE ANIMATION
     *************************************************************************/
    document.getElementById('screen-2').addEventListener('click', () => goToScreen(3));
    document.getElementById('screen-3').addEventListener('click', () => goToScreen(4));

    let treeAnimId = null;
    function startTreeAnimation() {
      cancelAnimationFrame(treeAnimId);
      const canvas = document.getElementById('tree-canvas');
      const ctx = canvas.getContext('2d');
      const dpr = window.devicePixelRatio || 1;
      const rect = canvas.getBoundingClientRect();
      const size = Math.max(260, rect.width || 300);
      canvas.width = size * dpr;
      canvas.height = size * dpr;
      ctx.scale(dpr, dpr);

      const cx = size / 2;
      const baseY = size * 0.92;
      let progress = 0;

      // Pre-generate heart-shaped canopy leaves
      const heartLeaves = [];
      const leafColors = ['#ff4d79', '#ff758f', '#ff8fa3', '#fb7185', '#f43f5e', '#fb923c', '#fda4af', '#e11d48'];
      for (let i = 0; i < 165; i++) {
        // Parametric heart formula
        const t = Math.random() * Math.PI * 2;
        const rScale = Math.sqrt(Math.random()) * (size * 0.022);
        const hx = 16 * Math.pow(Math.sin(t), 3) * rScale;
        const hy = -(13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t)) * rScale;

        heartLeaves.push({
          x: cx + hx,
          y: size * 0.37 + hy,
          size: 7 + Math.random() * 8,
          color: leafColors[Math.floor(Math.random() * leafColors.length)],
          delay: 0.38 + Math.random() * 0.45,
          swayPhase: Math.random() * Math.PI * 2
        });
      }

      function drawTreeFrame(time) {
        ctx.clearRect(0, 0, size, size);
        progress = Math.min(1, progress + 0.014);

        // Draw Trunk & Branches growing upward
        const trunkProgress = Math.min(1, progress / 0.5);
        ctx.strokeStyle = '#5c1d2c';
        ctx.lineCap = 'round';

        // Main Trunk
        ctx.lineWidth = 9;
        ctx.beginPath();
        ctx.moveTo(cx, baseY);
        ctx.lineTo(cx, baseY - (size * 0.44) * trunkProgress);
        ctx.stroke();

        // Left & Right Main Branches
        if (trunkProgress > 0.45) {
          const bProg = (trunkProgress - 0.45) / 0.55;
          ctx.lineWidth = 5.5;
          // Left branch
          ctx.beginPath();
          ctx.moveTo(cx, baseY - size * 0.25);
          ctx.quadraticCurveTo(cx - size * 0.1, baseY - size * 0.35, cx - size * 0.18 * bProg, baseY - size * 0.46 * bProg);
          ctx.stroke();

          // Right branch
          ctx.beginPath();
          ctx.moveTo(cx, baseY - size * 0.27);
          ctx.quadraticCurveTo(cx + size * 0.1, baseY - size * 0.37, cx + size * 0.18 * bProg, baseY - size * 0.47 * bProg);
          ctx.stroke();

          // Inner sub-branches
          ctx.lineWidth = 3.5;
          ctx.beginPath();
          ctx.moveTo(cx, baseY - size * 0.34);
          ctx.lineTo(cx - size * 0.08 * bProg, baseY - size * 0.50 * bProg);
          ctx.moveTo(cx, baseY - size * 0.34);
          ctx.lineTo(cx + size * 0.08 * bProg, baseY - size * 0.50 * bProg);
          ctx.stroke();
        }

        // Bloom Heart Canopy
        for (const leaf of heartLeaves) {
          if (progress > leaf.delay) {
            const grow = Math.min(1, (progress - leaf.delay) / 0.22);
            const swayX = Math.sin(time * 0.002 + leaf.swayPhase) * 1.8;
            const swayY = Math.cos(time * 0.002 + leaf.swayPhase) * 1.2;
            drawHeartShape(ctx, leaf.x + swayX, leaf.y + swayY, leaf.size * grow, leaf.color, 0.92);
          }
        }

        treeAnimId = requestAnimationFrame(drawTreeFrame);
      }

      treeAnimId = requestAnimationFrame(drawTreeFrame);
    }

    /*************************************************************************
     * 7. SCREEN 4: INTERACTIVE BIRTHDAY CAKE & CANDLES (3 STAGES)
     *************************************************************************/
    let cakeStage = 1;
    const cakeSubtitle = document.getElementById('cake-subtitle');
    const cakeActionBtn = document.getElementById('cake-action-btn');
    const cakeWishBanner = document.getElementById('cake-wish-banner');

    cakeActionBtn.addEventListener('click', () => {
      if (cakeStage === 1) {
        // Stage 1 -> Stage 2: Light the candles
        cakeStage = 2;
        document.querySelectorAll('.candle-flames').forEach(el => el.classList.remove('hidden'));
        document.querySelectorAll('.candle-smoke').forEach(el => el.classList.add('hidden'));
        cakeSubtitle.textContent = 'Close your eyes & make a wish ✨';
        cakeWishBanner.classList.remove('opacity-0', 'translate-y-2');
        cakeActionBtn.textContent = 'Blow it out 💨';
        sound.playSparkle();
      } else if (cakeStage === 2) {
        // Stage 2 -> Stage 3: Blow out candles + Confetti burst
        cakeStage = 3;
        document.querySelectorAll('.candle-flames').forEach(el => el.classList.add('hidden'));
        document.querySelectorAll('.candle-smoke').forEach(el => el.classList.remove('hidden'));
        cakeSubtitle.textContent = 'Wish made! May it come true ❤️';
        cakeActionBtn.textContent = 'Keep going →';
        sound.playPop();
        spawnBurst(window.innerWidth / 2, window.innerHeight * 0.42, 65, 'confetti');
      } else {
        goToScreen(5);
      }
    });

    /*************************************************************************
     * 8. SCREEN 5: POP THE 5 BALLOONS
     *************************************************************************/
    let poppedCount = 0;
    const reasonsContainer = document.getElementById('reasons-container');
    const balloonsNextBtn = document.getElementById('balloons-next-btn');

    document.querySelectorAll('.balloon-item').forEach((balloon) => {
      balloon.addEventListener('click', (e) => {
        if (balloon.classList.contains('popped')) return;
        balloon.classList.add('popped');
        sound.playPop();

        const rect = balloon.getBoundingClientRect();
        spawnBurst(rect.left + rect.width / 2, rect.top + rect.height / 2, 24, 'confetti');

        if (poppedCount === 0) {
          const prompt = document.getElementById('balloon-prompt');
          if (prompt) prompt.remove();
        }

        const reason = BALLOON_REASONS[poppedCount];
        poppedCount++;

        const card = document.createElement('div');
        card.className = 'reason-card rounded-2xl px-4 py-2.5 text-left';
        card.innerHTML = `
          <p class="text-[10px] font-bold tracking-widest uppercase text-amber-300 mb-0.5">${reason.num}</p>
          <p class="text-xs sm:text-sm font-medium text-white">${reason.text}</p>
        `;
        reasonsContainer.appendChild(card);

        if (poppedCount === BALLOON_REASONS.length) {
          balloonsNextBtn.classList.remove('hidden');
          sound.playSparkle();
        }
      });
    });

    balloonsNextBtn.addEventListener('click', () => goToScreen(6));

    /*************************************************************************
     * 9. SCREEN 6: SWIPEABLE POLAROID MEMORY DECK
     *************************************************************************/
    let activePolaroidIdx = 0;
    const polaroidDeck = document.getElementById('polaroid-deck');
    const polaroidDots = document.getElementById('polaroid-dots');

    function renderPolaroidDeck() {
      polaroidDeck.innerHTML = '';
      polaroidDots.innerHTML = '';

      POLAROID_PHOTOS.forEach((photo, idx) => {
        // Pagination dot
        const dot = document.createElement('button');
        dot.className = `h-2 rounded-full transition-all ${idx === activePolaroidIdx ? 'w-6 bg-amber-300' : 'w-2 bg-white/35'}`;
        dot.setAttribute('aria-label', `Photo ${idx + 1}`);
        dot.addEventListener('click', () => {
          activePolaroidIdx = idx;
          updatePolaroidPositions();
        });
        polaroidDots.appendChild(dot);

        // Polaroid Card
        const card = document.createElement('div');
        card.className = 'polaroid-card';
        card.dataset.index = idx;
        card.innerHTML = `
          <div class="w-full h-[82%] rounded-lg overflow-hidden bg-rose-100 relative">
            <img src="${photo.src}" alt="${photo.caption}"
              onerror="this.src='https://placehold.co/400x480/ffe4e6/be123c?text=Jayshree+%F0%9F%8C%B7'"
              class="w-full h-full object-cover pointer-events-none" />
          </div>
          <div class="flex-1 flex items-center justify-center pt-2">
            <p class="font-handwriting text-2xl sm:text-[26px] font-bold text-[#be123c] tracking-wide">
              ${photo.caption}
            </p>
          </div>
        `;

        // Swipe & Tap Handlers
        let startX = 0;
        let currentX = 0;
        let isDragging = false;

        const onStart = (clientX) => {
          if (idx !== activePolaroidIdx) return;
          isDragging = true;
          startX = clientX;
          card.style.transition = 'none';
        };

        const onMove = (clientX) => {
          if (!isDragging) return;
          currentX = clientX - startX;
          card.style.transform = `translateX(${currentX}px) rotate(${currentX * 0.06}deg)`;
        };

        const onEnd = () => {
          if (!isDragging) return;
          isDragging = false;
          card.style.transition = 'transform 0.45s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.4s ease';

          if (currentX < -45 || Math.abs(currentX) < 8) {
            // Swipe left or tap -> next photo
            activePolaroidIdx = (activePolaroidIdx + 1) % POLAROID_PHOTOS.length;
            sound.playTone(620, 0.12, 0.05, 'sine');
          } else if (currentX > 45) {
            // Swipe right -> previous photo
            activePolaroidIdx = (activePolaroidIdx - 1 + POLAROID_PHOTOS.length) % POLAROID_PHOTOS.length;
            sound.playTone(540, 0.12, 0.05, 'sine');
          }
          currentX = 0;
          updatePolaroidPositions();
        };

        card.addEventListener('touchstart', (e) => onStart(e.touches[0].clientX), { passive: true });
        card.addEventListener('touchmove', (e) => onMove(e.touches[0].clientX), { passive: true });
        card.addEventListener('touchend', onEnd);

        card.addEventListener('mousedown', (e) => onStart(e.clientX));
        window.addEventListener('mousemove', (e) => onMove(e.clientX));
        window.addEventListener('mouseup', onEnd);

        polaroidDeck.appendChild(card);
      });

      updatePolaroidPositions();
    }

    function updatePolaroidPositions() {
      const cards = polaroidDeck.querySelectorAll('.polaroid-card');
      const dots = polaroidDots.querySelectorAll('button');
      const total = POLAROID_PHOTOS.length;

      cards.forEach((card, idx) => {
        const offset = (idx - activePolaroidIdx + total) % total;
        if (offset === 0) {
          card.style.zIndex = 20;
          card.style.opacity = '1';
          card.style.transform = `translateX(0px) translateY(0px) scale(1) rotate(${POLAROID_PHOTOS[idx].tilt}deg)`;
        } else if (offset === 1) {
          card.style.zIndex = 15;
          card.style.opacity = '0.9';
          card.style.transform = 'translateX(14px) translateY(8px) scale(0.95) rotate(4deg)';
        } else if (offset === 2) {
          card.style.zIndex = 10;
          card.style.opacity = '0.75';
          card.style.transform = 'translateX(-12px) translateY(14px) scale(0.9) rotate(-4deg)';
        } else {
          card.style.zIndex = 5;
          card.style.opacity = '0';
          card.style.transform = 'translateY(18px) scale(0.86)';
        }
      });

      dots.forEach((d, idx) => {
        d.className = `h-2 rounded-full transition-all ${idx === activePolaroidIdx ? 'w-6 bg-amber-300' : 'w-2 bg-white/35'}`;
      });
    }

    document.getElementById('polaroid-next-btn').addEventListener('click', () => goToScreen(7));

    /*************************************************************************
     * 10. SCREEN 7: VOICE NOTE CARD & WAVEFORM VISUALIZER
     *************************************************************************/
    const waveformContainer = document.getElementById('waveform-container');
    const barHeights = [28, 45, 70, 50, 88, 95, 62, 40, 78, 100, 68, 48, 84, 92, 55, 38, 74, 96, 65, 44, 82, 90, 58, 42, 76, 94, 60, 36, 72, 85, 52, 35, 48, 30];
    barHeights.forEach((h) => {
      const bar = document.createElement('div');
      bar.className = 'wave-bar';
      bar.style.height = `${h}%`;
      waveformContainer.appendChild(bar);
    });

    let voicePlaying = false;
    let voiceTimer = null;
    let voiceTimeouts = [];
    let voiceElapsed = 0;

    // Full 24-note "Happy Birthday to You" melody timed across 14 seconds in cute cat meows
    const CAT_BIRTHDAY_SONG = [
      // "Hap-py Birth-day to you" (0.2s - 3.2s)
      { t: 150, f: 392.00, d: 0.32 },  // Hap-
      { t: 520, f: 392.00, d: 0.30 },  // -py
      { t: 880, f: 440.00, d: 0.55 },  // Birth-
      { t: 1480, f: 392.00, d: 0.55 }, // -day
      { t: 2080, f: 523.25, d: 0.55 }, // to
      { t: 2680, f: 493.88, d: 0.85 }, // you~

      // "Hap-py Birth-day to you" (3.7s - 6.7s)
      { t: 3700, f: 392.00, d: 0.32 }, // Hap-
      { t: 4070, f: 392.00, d: 0.30 }, // -py
      { t: 4430, f: 440.00, d: 0.55 }, // Birth-
      { t: 5030, f: 392.00, d: 0.55 }, // -day
      { t: 5630, f: 587.33, d: 0.55 }, // to
      { t: 6230, f: 523.25, d: 0.85 }, // you~

      // "Hap-py Birth-day dear Jay-shree" (7.2s - 10.6s)
      { t: 7250, f: 392.00, d: 0.32 }, // Hap-
      { t: 7620, f: 392.00, d: 0.30 }, // -py
      { t: 7980, f: 783.99, d: 0.55 }, // Birth-
      { t: 8580, f: 659.25, d: 0.55 }, // -day
      { t: 9180, f: 523.25, d: 0.50 }, // dear
      { t: 9730, f: 493.88, d: 0.50 }, // Jay-
      { t: 10280, f: 440.00, d: 0.80 }, // -shree~

      // "Hap-py Birth-day to you!" (11.2s - 13.8s)
      { t: 11250, f: 698.46, d: 0.32 }, // Hap-
      { t: 11620, f: 698.46, d: 0.30 }, // -py
      { t: 11980, f: 659.25, d: 0.52 }, // Birth-
      { t: 12550, f: 523.25, d: 0.52 }, // -day
      { t: 13120, f: 587.33, d: 0.48 }, // to
      { t: 13620, f: 523.25, d: 0.75 }  // you!
    ];

    function stopVoiceNote() {
      voicePlaying = false;
      clearInterval(voiceTimer);
      voiceTimeouts.forEach(id => clearTimeout(id));
      voiceTimeouts = [];
      document.getElementById('voice-play-icon').classList.remove('hidden');
      document.getElementById('voice-pause-icon').classList.add('hidden');
    }

    document.getElementById('voice-play-btn').addEventListener('click', () => {
      if (voicePlaying) {
        stopVoiceNote();
        return;
      }

      // Pause bg music temporarily so the cat meow birthday song shines clearly
      sound.toggleBgMusic(false);
      voicePlaying = true;
      if (voiceElapsed >= 14) {
        voiceElapsed = 0;
        waveformContainer.querySelectorAll('.wave-bar').forEach(b => b.classList.remove('active-bar'));
      }

      document.getElementById('voice-play-icon').classList.add('hidden');
      document.getElementById('voice-pause-icon').classList.remove('hidden');

      const bars = waveformContainer.querySelectorAll('.wave-bar');
      const timeLabel = document.getElementById('voice-current-time');
      const startOffsetMs = voiceElapsed * 1000;

      // Schedule all remaining cat "meow" birthday notes
      CAT_BIRTHDAY_SONG.forEach((note) => {
        if (note.t >= startOffsetMs) {
          const delay = note.t - startOffsetMs;
          const tid = setTimeout(() => {
            if (!voicePlaying) return;
            sound.playCatMeow(note.f, note.d, 0.17);
            // Bounce waveform bars energetically on every meow
            bars.forEach((bar, idx) => {
              if ((idx / bars.length) <= ((voiceElapsed + 1) / 14)) {
                bar.classList.add('active-bar');
                bar.style.height = `${42 + Math.random() * 58}%`;
              }
            });
          }, delay);
          voiceTimeouts.push(tid);
        }
      });

      voiceTimer = setInterval(() => {
        voiceElapsed++;
        const secStr = voiceElapsed < 10 ? `0${voiceElapsed}` : `${voiceElapsed}`;
        timeLabel.textContent = `00:${secStr}`;

        // Update waveform progress
        const progressRatio = voiceElapsed / 14;
        bars.forEach((bar, idx) => {
          if ((idx / bars.length) <= progressRatio) {
            bar.classList.add('active-bar');
          }
        });

        if (voiceElapsed >= 14) {
          stopVoiceNote();
          sound.toggleBgMusic(true);
        }
      }, 1000);
    });

    document.getElementById('voice-next-btn').addEventListener('click', () => {
      stopVoiceNote();
      sound.toggleBgMusic(true);
      goToScreen(8);
    });

    /*************************************************************************
     * 11. SCREEN 8: TINY WOODEN DOORWAY & KITTENS BIRTHDAY PARTY ANIMATION
     *************************************************************************/
    let kittensAnimId = null;
    let kittensStartTime = 0;

    function drawCuteKitten(ctx, x, y, scale, bodyColor, hatColor, phase) {
      ctx.save();
      ctx.translate(x, y + Math.sin(phase) * 3);
      ctx.scale(scale, scale);

      // Shadow
      ctx.fillStyle = 'rgba(0,0,0,0.14)';
      ctx.beginPath();
      ctx.ellipse(0, 34, 18, 5, 0, 0, Math.PI * 2);
      ctx.fill();

      // Body
      ctx.fillStyle = bodyColor;
      ctx.beginPath();
      ctx.ellipse(0, 16, 15, 19, 0, 0, Math.PI * 2);
      ctx.fill();

      // Head
      ctx.beginPath();
      ctx.arc(0, -6, 15, 0, Math.PI * 2);
      ctx.fill();

      // Ears
      ctx.beginPath();
      ctx.moveTo(-13, -14); ctx.lineTo(-9, -27); ctx.lineTo(-2, -18);
      ctx.moveTo(13, -14); ctx.lineTo(9, -27); ctx.lineTo(2, -18);
      ctx.fill();

      // Party Hat
      ctx.fillStyle = hatColor;
      ctx.beginPath();
      ctx.moveTo(-8, -19); ctx.lineTo(0, -37); ctx.lineTo(8, -19);
      ctx.closePath();
      ctx.fill();
      ctx.fillStyle = '#fef08a';
      ctx.beginPath();
      ctx.arc(0, -38, 3, 0, Math.PI * 2);
      ctx.fill();

      // Eyes & Nose
      ctx.fillStyle = '#1e1b18';
      ctx.beginPath();
      ctx.arc(-5, -7, 2.1, 0, Math.PI * 2);
      ctx.arc(5, -7, 2.1, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = '#fb7185';
      ctx.beginPath();
      ctx.arc(0, -3, 2, 0, Math.PI * 2);
      ctx.fill();

      // Cupcake with Lit Candle held in paws
      ctx.fillStyle = '#f43f5e';
      ctx.fillRect(-7, 8, 14, 9);
      ctx.fillStyle = '#fff1f2';
      ctx.beginPath();
      ctx.arc(0, 8, 8, Math.PI, 0);
      ctx.fill();
      // Tiny candle
      ctx.fillStyle = '#fbbf24';
      ctx.fillRect(-1.5, -1, 3, 7);
      // Flame
      ctx.fillStyle = '#f97316';
      ctx.beginPath();
      ctx.arc(0, -4, 3, 0, Math.PI * 2);
      ctx.fill();

      ctx.restore();
    }

    function startKittensAnimation() {
      cancelAnimationFrame(kittensAnimId);
      const canvas = document.getElementById('kittens-canvas');
      const ctx = canvas.getContext('2d');
      const dpr = window.devicePixelRatio || 1;
      const rect = canvas.getBoundingClientRect();
      const w = rect.width || 275;
      const h = rect.height || 340;
      canvas.width = w * dpr;
      canvas.height = h * dpr;
      ctx.scale(dpr, dpr);

      kittensStartTime = performance.now();

      // Play playful greeting cat meows as kittens march through the tiny doorway
      [750, 1200, 1650, 2150].forEach((delay, idx) => {
        setTimeout(() => {
          if (currentScreen === 8) {
            const pitches = [523.25, 659.25, 587.33, 783.99];
            sound.playCatMeow(pitches[idx], 0.36, 0.11);
          }
        }, delay);
      });

      const kittens = [
        { tx: w * 0.22, ty: h * 0.72, color: '#fb923c', hat: '#38bdf8', delay: 700, scale: 0.95 },
        { tx: w * 0.78, ty: h * 0.72, color: '#94a3b8', hat: '#f472b6', delay: 1100, scale: 0.95 },
        { tx: w * 0.36, ty: h * 0.78, color: '#334155', hat: '#fbbf24', delay: 1500, scale: 1.02 },
        { tx: w * 0.64, ty: h * 0.78, color: '#fde68a', hat: '#a78bfa', delay: 1900, scale: 1.02 },
        { tx: w * 0.50, ty: h * 0.83, color: '#ffffff', hat: '#fb7185', delay: 2300, scale: 1.1 }
      ];

      function renderKittensScene(now) {
        const elapsed = now - kittensStartTime;
        ctx.clearRect(0, 0, w, h);

        // Cream Wall & Warm Wooden Floor
        ctx.fillStyle = '#fdf6ec';
        ctx.fillRect(0, 0, w, h * 0.56);

        // Baseboard molding
        ctx.fillStyle = '#e7d8c9';
        ctx.fillRect(0, h * 0.50, w, h * 0.06);

        // Warm Honey Wood Floor
        const floorGrad = ctx.createLinearGradient(0, h * 0.56, 0, h);
        floorGrad.addColorStop(0, '#b45309');
        floorGrad.addColorStop(1, '#78350f');
        ctx.fillStyle = floorGrad;
        ctx.fillRect(0, h * 0.56, w, h * 0.44);

        // Floorboard lines
        ctx.strokeStyle = 'rgba(69, 26, 3, 0.35)';
        ctx.lineWidth = 1;
        for (let i = 1; i < 6; i++) {
          ctx.beginPath();
          ctx.moveTo(0, h * 0.56 + i * 26);
          ctx.lineTo(w, h * 0.56 + i * 26);
          ctx.stroke();
        }

        // Tiny Wooden Mouse/Kitten Doorway in center wall
        const doorW = 58;
        const doorH = 88;
        const doorX = (w - doorW) / 2;
        const doorY = h * 0.56 - doorH;

        // Door Frame
        ctx.fillStyle = '#d6ccc2';
        ctx.fillRect(doorX - 6, doorY - 6, doorW + 12, doorH + 6);

        // Warm Golden Interior Glow inside doorway
        ctx.fillStyle = '#fef08a';
        ctx.fillRect(doorX, doorY, doorW, doorH);

        // Swinging Wooden Door
        const doorOpenProgress = Math.min(1, elapsed / 750);
        const swungWidth = doorW * Math.cos(doorOpenProgress * Math.PI * 0.44);
        ctx.fillStyle = '#92400e';
        ctx.fillRect(doorX, doorY, Math.max(8, swungWidth), doorH);

        // Top Banner inside scene
        ctx.fillStyle = '#be123c';
        ctx.font = 'bold 14px "Playfair Display", serif';
        ctx.textAlign = 'center';
        ctx.fillText('Happy Birthday Jayshree! 🎂', w / 2, 28);

        // Draw Kittens marching out of tiny doorway
        kittens.forEach((k, idx) => {
          if (elapsed > k.delay) {
            const t = Math.min(1, (elapsed - k.delay) / 900);
            const ease = 1 - Math.pow(1 - t, 3);
            const startX = w / 2;
            const startY = h * 0.54;
            const curX = startX + (k.tx - startX) * ease;
            const curY = startY + (k.ty - startY) * ease;
            drawCuteKitten(ctx, curX, curY, k.scale, k.color, k.hat, elapsed * 0.008 + idx);
          }
        });

        kittensAnimId = requestAnimationFrame(renderKittensScene);
      }

      kittensAnimId = requestAnimationFrame(renderKittensScene);
    }

    document.getElementById('kittens-toggle-btn').addEventListener('click', () => {
      startKittensAnimation();
      sound.playSparkle();
    });
    document.getElementById('kittens-next-btn').addEventListener('click', () => {
      cancelAnimationFrame(kittensAnimId);
      goToScreen(9);
    });

    /*************************************************************************
     * 12. SCREEN 9: GRAND FINALE TYPEWRITER, GIFT BOX & LETTER CARD
     *************************************************************************/
    const FINALE_LINES = [
      'happy birthday to you jayshree 🌷',
      'Mahadev bless you all time 😇',
      'Today is your 🌿🌀',
      'Injoy your day special wishes to me 🫠🫣'
    ];
    let typewriterTimers = [];

    function startFinaleSequence() {
      // Reset views
      const giftView = document.getElementById('finale-gift-view');
      const letterView = document.getElementById('finale-letter-view');
      const giftLid = document.getElementById('finale-gift-lid');
      const twBox = document.getElementById('typewriter-box');

      giftView.classList.remove('hidden');
      letterView.classList.add('hidden');
      letterView.classList.remove('flex');
      giftLid.style.transform = 'translateY(0) rotate(0deg)';
      twBox.innerHTML = '';

      typewriterTimers.forEach(t => clearTimeout(t));
      typewriterTimers = [];

      // Launch initial fireworks
      spawnBurst(window.innerWidth * 0.3, window.innerHeight * 0.25, 45, 'firework');
      spawnBurst(window.innerWidth * 0.7, window.innerHeight * 0.22, 45, 'firework');
      sound.playSparkle();

      // Typewriter lines one by one
      let cumulativeDelay = 300;
      FINALE_LINES.forEach((lineText) => {
        const p = document.createElement('p');
        p.className = 'opacity-0 transition-opacity duration-300';
        twBox.appendChild(p);

        const lineStart = cumulativeDelay;
        typewriterTimers.push(setTimeout(() => {
          p.classList.remove('opacity-0');
        }, lineStart));

        const chars = Array.from(lineText);
        chars.forEach((ch, cIdx) => {
          typewriterTimers.push(setTimeout(() => {
            p.textContent += ch;
          }, lineStart + cIdx * 34));
        });

        cumulativeDelay += chars.length * 34 + 320;
      });
    }

    // Tap Gift Box to Pop Lid & Reveal Lined Paper Letter
    document.getElementById('open-gift-btn').addEventListener('click', () => {
      const giftLid = document.getElementById('finale-gift-lid');
      const giftView = document.getElementById('finale-gift-view');
      const letterView = document.getElementById('finale-letter-view');

      giftLid.style.transform = 'translateY(-28px) rotate(-16deg)';
      sound.playSparkle();

      // Shower of floating heart balloons & confetti
      spawnBurst(window.innerWidth / 2, window.innerHeight * 0.55, 38, 'heart');
      spawnBurst(window.innerWidth / 2, window.innerHeight * 0.45, 50, 'confetti');

      setTimeout(() => {
        giftView.classList.add('hidden');
        letterView.classList.remove('hidden');
        letterView.classList.add('flex');
      }, 520);
    });

    // Watch Again Button -> Full Reset to Screen 1
    document.getElementById('watch-again-btn').addEventListener('click', () => {
      // Reset Screen 1 PIN
      pinInput.value = '';
      pinFeedback.textContent = '';

      // Reset Screen 4 Cake
      cakeStage = 1;
      document.querySelectorAll('.candle-flames').forEach(el => el.classList.add('hidden'));
      document.querySelectorAll('.candle-smoke').forEach(el => el.classList.add('hidden'));
      cakeSubtitle.textContent = 'Pop a candle on top 🕯️';
      cakeWishBanner.classList.add('opacity-0', 'translate-y-2');
      cakeActionBtn.textContent = 'Light the candles';

      // Reset Screen 5 Balloons
      poppedCount = 0;
      document.querySelectorAll('.balloon-item').forEach(b => b.classList.remove('popped'));
      reasonsContainer.innerHTML = `
        <p id="balloon-prompt" class="text-center text-rose-200/60 text-xs italic my-auto">
          Tap each balloon above to reveal why you're so special...
        </p>
      `;
      balloonsNextBtn.classList.add('hidden');

      // Reset Screen 6 Polaroids
      activePolaroidIdx = 0;

      // Reset Screen 7 Voice Note
      voiceElapsed = 0;
      document.getElementById('voice-current-time').textContent = '00:00';
      waveformContainer.querySelectorAll('.wave-bar').forEach(b => b.classList.remove('active-bar'));

      goToScreen(1);
    });

    /*************************************************************************
     * 13. WINDOW ONLOAD BOOTSTRAP
     *************************************************************************/
    window.onload = function () {
      resizeCanvases();
      animateGlobalCanvases();
    };
  </script>
</body>
</html>
```
