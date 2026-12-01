```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Springcore Kawaii Desktop & Scrapbook 🍀✨</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400;500;600;700&family=VT323&display=swap" rel="stylesheet" />
  <style>
    :root {
      --lime-bg: #e7f6c9;
      --lime-dark: #93c44b;
      --lime-mid: #b8e06c;
      --cream: #fffdf2;
      --pink-soft: #ffd6e6;
      --pink-accent: #ff8fb8;
      --sky-soft: #d9f3ff;
      --sky-accent: #6ec4e8;
      --text-brown: #4f5938;
    }

    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
    }

    body {
      margin: 0;
      padding: 0;
      font-family: 'Fredoka', sans-serif;
      color: var(--text-brown);
      background-color: #dff3ba;
      background-image:
        radial-gradient(rgba(255, 255, 255, 0.75) 2px, transparent 2px),
        linear-gradient(90deg, rgba(169, 214, 94, 0.22) 50%, transparent 50%),
        linear-gradient(rgba(169, 214, 94, 0.22) 50%, transparent 50%);
      background-size: 24px 24px, 48px 48px, 48px 48px;
      overflow-x: hidden;
    }

    .pixel-font {
      font-family: 'VT323', monospace;
    }

    /* Y2K Bevel & Pixel Borders */
    .y2k-window {
      background: #f6fbe9;
      border: 2px solid #7aa33e;
      box-shadow:
        inset 2px 2px 0px #ffffff,
        inset -2px -2px 0px #b9d982,
        4px 4px 0px rgba(114, 153, 55, 0.28);
      border-radius: 14px;
    }

    .y2k-titlebar {
      background: linear-gradient(180deg, #c6ea7c 0%, #9fd04d 100%);
      border-bottom: 2px solid #7aa33e;
      border-radius: 11px 11px 0 0;
    }

    .y2k-btn {
      background: linear-gradient(180deg, #ffffff 0%, #eaf6d3 100%);
      border: 1.5px solid #7aa33e;
      box-shadow: inset 1px 1px 0 #fff, 0 2px 0 #8cb848;
      border-radius: 999px;
      transition: transform 0.08s ease, box-shadow 0.08s ease, background 0.15s ease;
    }

    .y2k-btn:hover {
      background: linear-gradient(180deg, #fff8fb 0%, #ffe3ef 100%);
      border-color: #d96b96;
      box-shadow: inset 1px 1px 0 #fff, 0 2px 0 #d96b96;
    }

    .y2k-btn:active {
      transform: translateY(2px);
      box-shadow: none;
    }

    .y2k-btn-pink {
      background: linear-gradient(180deg, #ffeaf2 0%, #ffc4dc 100%);
      border: 1.5px solid #d4638f;
      box-shadow: inset 1px 1px 0 #fff, 0 2px 0 #d4638f;
      border-radius: 999px;
    }

    /* Stationery Scrapbook Page */
    .stationery-canvas {
      background-color: #fffef6;
      background-image:
        radial-gradient(#ffd4e5 1.8px, transparent 1.8px),
        radial-gradient(#c6ea84 1.8px, transparent 1.8px),
        repeating-linear-gradient(
          0deg,
          transparent,
          transparent 27px,
          rgba(167, 211, 98, 0.24) 28px
        );
      background-size: 36px 36px, 36px 36px, 100% 28px;
      background-position: 0 0, 18px 18px, 0 12px;
      box-shadow:
        0 10px 25px rgba(105, 140, 48, 0.18),
        inset 0 0 0 6px #ffffff,
        inset 0 0 0 8px #cbe694;
    }

    /* Gingham header strip on stationery */
    .gingham-strip {
      background-color: #e4f5be;
      background-image:
        linear-gradient(90deg, rgba(164, 214, 86, 0.35) 50%, transparent 50%),
        linear-gradient(rgba(164, 214, 86, 0.35) 50%, transparent 50%);
      background-size: 16px 16px;
    }

    /* Placed Sticker Items */
    .placed-item {
      position: absolute;
      cursor: grab;
      touch-action: none;
      transform-origin: center center;
      transition: filter 0.15s ease;
    }

    .placed-item:active {
      cursor: grabbing;
    }

    .placed-item.selected {
      outline: 2px dashed #ff6fa5;
      outline-offset: 4px;
      border-radius: 12px;
      filter: drop-shadow(0 6px 10px rgba(255, 111, 165, 0.28));
    }

    .sticker-shadow {
      filter: drop-shadow(0px 4px 5px rgba(85, 112, 42, 0.22));
    }

    /* Floating sparkle animation */
    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px) rotate(0deg); }
      50% { transform: translateY(-5px) rotate(4deg); }
    }
    .float-slow {
      animation: floatSlow 3.6s ease-in-out infinite;
    }

    /* Custom scrollbar for sticker tray */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #eef8d8;
      border-radius: 999px;
    }
    ::-webkit-scrollbar-thumb {
      background: #aed668;
      border-radius: 999px;
      border: 2px solid #eef8d8;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #92c246;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Top Y2K Desktop Taskbar / Header -->
  <header class="sticky top-0 z-40 px-3 py-2 bg-[#f5fce6]/95 backdrop-blur-sm border-b-2 border-[#89b546] shadow-sm">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
      <!-- Brand / Title -->
      <div class="flex items-center gap-2">
        <div class="w-9 h-9 rounded-full bg-gradient-to-b from-[#d9f799] to-[#98cf44] border-2 border-[#6b9630] flex items-center justify-center shadow-inner">
          <span class="text-lg">🍀</span>
        </div>
        <div>
          <h1 class="text-base sm:text-lg font-bold tracking-tight text-[#4c6922] leading-none flex items-center gap-1.5">
            <span>Springcore Kawaii OS</span>
            <span class="pixel-font text-sm bg-[#ffd7e7] text-[#b83b6b] px-2 py-0.5 rounded-full border border-[#eb8eb2]">v2006.04</span>
          </h1>
          <p class="text-[11px] text-[#6d8744] font-medium">Heisei Retro Stationery &amp; Charm Collage Studio ✨</p>
        </div>
      </div>

      <!-- Action Controls -->
      <div class="flex flex-wrap items-center gap-1.5 sm:gap-2">
        <button id="toggle-buddy-btn" class="y2k-btn px-3 py-1.5 text-xs sm:text-sm font-semibold text-[#47631e] flex items-center gap-1.5">
          <span>💬</span>
          <span>BuddyBuddy 7.0</span>
        </button>
        <button id="add-note-btn" class="y2k-btn-pink px-3 py-1.5 text-xs sm:text-sm font-semibold text-[#9e2b58] flex items-center gap-1.5">
          <span>🏷️</span>
          <span>+ Love Bug Note</span>
        </button>
        <button id="randomize-btn" class="y2k-btn px-3 py-1.5 text-xs sm:text-sm font-semibold text-[#47631e] flex items-center gap-1.5">
          <span>🎲</span>
          <span>Auto Collage</span>
        </button>
        <button id="sound-toggle-btn" class="y2k-btn px-2.5 py-1.5 text-xs sm:text-sm font-semibold text-[#47631e]" title="Toggle Cute SFX">
          🔊
        </button>
        <button id="clear-canvas-btn" class="y2k-btn px-3 py-1.5 text-xs sm:text-sm font-semibold text-[#a84444] flex items-center gap-1">
          <span>🧹</span>
          <span class="hidden sm:inline">Clear</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Main Workspace -->
  <main class="flex-1 max-w-7xl w-full mx-auto p-3 sm:p-4 grid grid-cols-1 lg:grid-cols-12 gap-4 items-start">

    <!-- Left Column: Kawaii Sticker & Charm Tray -->
    <aside class="lg:col-span-4 y2k-window overflow-hidden flex flex-col">
      <div class="y2k-titlebar px-3 py-2 flex items-center justify-between">
        <div class="flex items-center gap-1.5">
          <span class="text-sm">🎀</span>
          <span class="font-bold text-sm text-[#395214]">Kawaii Charm &amp; Sticker Box</span>
        </div>
        <div class="flex gap-1">
          <span class="w-3 h-3 rounded-full bg-[#fff5b8] border border-[#7aa33e] inline-block"></span>
          <span class="w-3 h-3 rounded-full bg-[#ffc2dc] border border-[#7aa33e] inline-block"></span>
        </div>
      </div>

      <div class="p-3 bg-[#fcfff5] border-b border-[#d4e8af] text-xs text-[#5d7536] flex items-center justify-between">
        <span>✨ Tap or drag a charm onto the stationery page!</span>
        <span class="pixel-font text-sm bg-[#e6f5c8] px-2 py-0.5 rounded border border-[#b4d678]">10 CHARMS</span>
      </div>

      <!-- Sticker Grid -->
      <div id="sticker-palette" class="p-3 grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-2 gap-2.5 max-h-[540px] overflow-y-auto">
        <!-- Populated dynamically via JS -->
      </div>

      <!-- Mini Selected Item Inspector -->
      <div class="p-3 bg-[#f1fae0] border-t-2 border-[#b9d982]">
        <div class="flex items-center justify-between mb-2">
          <span class="text-xs font-bold text-[#49631f] flex items-center gap-1">
            <span>🪄</span> Selected Charm Controls
          </span>
          <span id="selected-label" class="pixel-font text-xs bg-white px-2 py-0.5 rounded border border-[#9cc45a] text-[#5c782c]">None selected</span>
        </div>
        <div class="grid grid-cols-4 gap-1.5">
          <button id="ctrl-smaller" class="y2k-btn py-1.5 text-xs font-bold text-[#47631e]" title="Shrink">➖ Size</button>
          <button id="ctrl-larger" class="y2k-btn py-1.5 text-xs font-bold text-[#47631e]" title="Grow">➕ Size</button>
          <button id="ctrl-rotate" class="y2k-btn py-1.5 text-xs font-bold text-[#47631e]" title="Rotate 15°">↻ Tilt</button>
          <button id="ctrl-delete" class="y2k-btn-pink py-1.5 text-xs font-bold text-[#9e2b58]" title="Remove">🗑️ Del</button>
        </div>
      </div>
    </aside>

    <!-- Center/Right Column: Interactive Springcore Scrapbook Page -->
    <section class="lg:col-span-8 flex flex-col gap-3">
      <div class="y2k-window p-2 sm:p-3">
        <!-- Scrapbook Top Washi Tape & Header -->
        <div class="gingham-strip rounded-t-xl border-2 border-b-0 border-[#b8db7c] px-4 py-2 flex flex-wrap items-center justify-between gap-2">
          <div class="flex items-center gap-2">
            <span class="bg-white/90 border border-[#96c44b] px-2.5 py-0.5 rounded-full text-xs font-bold text-[#4f6e20] shadow-xs">
              🍀 Prism Clover Diary
            </span>
            <span class="hidden sm:inline text-xs font-semibold text-[#5a7828]">
              ~ sweet melon &amp; lucky spring memories ~
            </span>
          </div>
          <div class="flex items-center gap-1.5 text-xs font-bold text-[#5a7828]">
            <span class="bg-[#ffd9e8] text-[#ad3464] border border-[#f296ba] px-2 py-0.5 rounded-full">
              ♡ Drag to move • Click to select
            </span>
          </div>
        </div>

        <!-- Main Interactive Collage Canvas -->
        <div id="scrapbook-canvas" class="stationery-canvas relative w-full h-[540px] sm:h-[620px] rounded-b-xl border-2 border-[#b8db7c] overflow-hidden">
          <!-- Decorative Corner Watermarks (Non-interactive background art) -->
          <div class="pointer-events-none absolute top-3 left-3 opacity-80 float-slow">
            <svg width="76" height="76" viewBox="0 0 100 100">
              <circle cx="50" cy="50" r="44" fill="#d9f0b4" stroke="#8ab844" stroke-width="3" stroke-dasharray="6 4"/>
              <circle cx="50" cy="50" r="14" fill="#ffffff" stroke="#8ab844" stroke-width="3"/>
              <circle cx="50" cy="50" r="6" fill="#bde07b"/>
              <text x="50" y="22" text-anchor="middle" font-size="9" font-weight="bold" fill="#527320">SPRING CD</text>
              <text x="50" y="84" text-anchor="middle" font-size="8" font-weight="bold" fill="#527320">2006 MIX ♡</text>
            </svg>
          </div>

          <div class="pointer-events-none absolute bottom-3 right-3 opacity-75 text-right">
            <div class="inline-flex items-center gap-1 bg-white/85 border border-[#b6db79] px-3 py-1 rounded-full text-xs font-bold text-[#61822d]">
              <span>🌱</span>
              <span>Happy Lucky Clover Time</span>
              <span>✨</span>
            </div>
          </div>

          <!-- Placed Stickers & Notes Container -->
          <div id="collage-layer" class="absolute inset-0 w-full h-full"></div>
        </div>
      </div>

      <!-- Custom Love Bug Note Composer Modal/Bar -->
      <div id="note-modal" class="hidden y2k-window p-3 bg-[#fff9fc] border-[#e07aa3]">
        <div class="flex flex-wrap items-center gap-2">
          <span class="text-sm font-bold text-[#a32e5d]">✂️ Magazine Cutout Text:</span>
          <input
            id="note-input"
            type="text"
            maxlength="24"
            placeholder="e.g. love bug, lucky day!, melon soda~"
            class="flex-1 min-w-[180px] px-3 py-1.5 rounded-full border-2 border-[#e895b7] bg-white text-sm font-semibold text-[#593342] focus:outline-none focus:border-[#c94b7e]"
          />
          <select id="note-style-select" class="px-2.5 py-1.5 rounded-full border-2 border-[#9ec959] bg-[#f5fce6] text-xs font-bold text-[#4a661e]">
            <option value="mint">Mint Cutout Tag</option>
            <option value="pink">Strawberry Label</option>
            <option value="clover">Clover Stamp Note</option>
          </select>
          <button id="confirm-note-btn" class="y2k-btn-pink px-4 py-1.5 text-xs sm:text-sm font-bold text-[#992453]">
            Stick It! ✨
          </button>
          <button id="cancel-note-btn" class="y2k-btn px-3 py-1.5 text-xs font-bold text-[#5c7532]">
            Close
          </button>
        </div>
      </div>
    </section>
  </main>

  <!-- Retro Draggable 'BUDDYBUDDY 7.0' Messenger Window -->
  <div
    id="buddy-window"
    class="y2k-window fixed z-30 w-[290px] sm:w-[320px] shadow-xl"
    style="top: 84px; right: 20px;"
  >
    <!-- Draggable Titlebar -->
    <div id="buddy-drag-handle" class="y2k-titlebar px-2.5 py-1.5 flex items-center justify-between cursor-move">
      <div class="flex items-center gap-1.5">
        <span class="text-sm">😊</span>
        <span class="pixel-font text-base font-bold tracking-wider text-[#2f470c]">BUDDYBUDDY 7.0</span>
      </div>
      <div class="flex items-center gap-1">
        <button id="buddy-stamp-to-page" class="bg-white/90 hover:bg-[#ffe3ef] text-[#45611b] border border-[#6e9932] rounded px-1.5 py-0.5 text-[10px] font-bold" title="Stamp doodle onto scrapbook!">
          📌 Pin
        </button>
        <button id="buddy-close-btn" class="w-5 h-5 rounded bg-[#ff9ec4] border border-[#9e3860] text-white text-xs font-bold flex items-center justify-center leading-none">
          ×
        </button>
      </div>
    </div>

    <!-- Korean Y2K Menu Strip -->
    <div class="bg-[#f4fbe6] px-2.5 py-1 border-b border-[#c5e094] flex justify-between text-[11px] font-semibold text-[#557029]">
      <span>파일(F)</span>
      <span>친구(B)</span>
      <span>기능(A)</span>
      <span>도구(T)</span>
      <span>도움말(H)</span>
    </div>

    <!-- User Profile Status Bar -->
    <div class="bg-white px-2.5 py-1.5 border-b border-[#d7ebb2] flex items-center justify-between">
      <div class="flex items-center gap-2">
        <div class="w-7 h-7 rounded-full bg-[#fff3a8] border border-[#b59e24] flex items-center justify-center text-sm shadow-xs">
          😄
        </div>
        <div>
          <div class="text-xs font-bold text-[#3c5219] flex items-center gap-1">
            <span>버디버디</span>
            <span class="text-[10px] text-[#7ca33e] font-normal">(접속중)</span>
          </div>
          <div class="text-[10px] text-[#e06395] font-semibold">★ cl♡ver~ spring mood!</div>
        </div>
      </div>
      <span class="text-base">🍀</span>
    </div>

    <!-- Messenger Doodle Body with Left Sidebar Icons + Pink Polka Canvas -->
    <div class="p-2 bg-[#f2fae1] flex gap-2">
      <!-- Left BuddyBuddy Icon Column -->
      <div class="flex flex-col gap-1.5 pt-1">
        <button data-tool="brush" class="buddy-tool-btn w-7 h-7 rounded-lg bg-[#d9f2a6] border border-[#7ea83e] flex items-center justify-center text-xs shadow-xs" title="Pastel Brush">
          ✏️
        </button>
        <button data-tool="clover" class="buddy-tool-btn w-7 h-7 rounded-lg bg-white border border-[#9ec462] flex items-center justify-center text-xs shadow-xs" title="Clover Stamp">
          🍀
        </button>
        <button data-tool="heart" class="buddy-tool-btn w-7 h-7 rounded-lg bg-white border border-[#9ec462] flex items-center justify-center text-xs shadow-xs" title="Heart Stamp">
          🩷
        </button>
        <button id="buddy-clear-doodle" class="w-7 h-7 rounded-lg bg-[#ffe6f0] border border-[#d6749b] flex items-center justify-center text-xs shadow-xs" title="Reset cl♡ver~ Doodle">
          🔄
        </button>
      </div>

      <!-- Pixel Art Doodle Canvas -->
      <div class="flex-1 flex flex-col gap-1.5">
        <div class="relative rounded-lg border-2 border-[#a9cf6b] overflow-hidden bg-[#ffdbe9] shadow-inner">
          <canvas id="buddy-doodle-canvas" width="230" height="165" class="block w-full h-[155px] cursor-crosshair touch-none"></canvas>
        </div>

        <!-- Brush Color Swatches -->
        <div class="flex items-center justify-between bg-white px-2 py-1 rounded-full border border-[#bddb86]">
          <span class="pixel-font text-xs text-[#5b782a]">COLOR:</span>
          <div class="flex items-center gap-1.5">
            <button class="swatch-btn w-4 h-4 rounded-full bg-[#36451e] ring-2 ring-[#88b83e]" data-color="#36451e" title="Pixel Ink"></button>
            <button class="swatch-btn w-4 h-4 rounded-full bg-[#9ce043] border border-[#689926]" data-color="#9ce043" title="Clover Lime"></button>
            <button class="swatch-btn w-4 h-4 rounded-full bg-[#ff75ab] border border-[#c44577]" data-color="#ff75ab" title="Berry Pink"></button>
            <button class="swatch-btn w-4 h-4 rounded-full bg-[#5ec8f2] border border-[#328eb3]" data-color="#5ec8f2" title="Sky Blue"></button>
            <button class="swatch-btn w-4 h-4 rounded-full bg-[#ffffff] border border-[#b5c991]" data-color="#ffffff" title="Cream White"></button>
          </div>
        </div>
      </div>
    </div>

    <!-- Bottom Search Bar Decoration -->
    <div class="bg-[#eaf5d3] px-2.5 py-1.5 border-t border-[#c5e094] rounded-b-xl flex items-center gap-1.5">
      <span class="text-xs">🔍</span>
      <div class="flex-1 bg-white border border-[#b3d17d] rounded px-2 py-0.5 text-[10px] text-[#6d8743] truncate">
        cl♡ver~ springcore_2006
      </div>
      <span class="pixel-font text-xs bg-[#d5edaa] border border-[#8bb548] px-1.5 rounded text-[#3f5916]">GO</span>
    </div>
  </div>

  <script>
    /**
     * Springcore Kawaii OS - Interactive Scrapbook & Virtual Desktop
     * Features Web Audio API chime/pop synthesizer, custom SVG charm catalog,
     * draggable/rotatable/resizable collage stickers, and BuddyBuddy 7.0 pixel doodle pad.
     */

    // ==========================================
    // 1. WEB AUDIO API CUTE SOUND EFFECTS
    // ==========================================
    let soundEnabled = true;
    let audioCtx = null;

    function playKawaiiSound(type = 'pop') {
      if (!soundEnabled) return;
      try {
        if (!audioCtx) {
          audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        }
        if (audioCtx.state === 'suspended') {
          audioCtx.resume();
        }

        const now = audioCtx.currentTime;
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.connect(gain);
        gain.connect(audioCtx.destination);

        if (type === 'pop') {
          // Cute bubble pop
          osc.type = 'sine';
          osc.frequency.setValueAtTime(420, now);
          osc.frequency.exponentialRampToValueAtTime(880, now + 0.09);
          gain.gain.setValueAtTime(0.16, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.1);
          osc.start(now);
          osc.stop(now + 0.11);
        } else if (type === 'chime') {
          // Sparkly high chime
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(784, now); // G5
          osc.frequency.setValueAtTime(1046.5, now + 0.07); // C6
          gain.gain.setValueAtTime(0.14, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.26);
          osc.start(now);
          osc.stop(now + 0.27);
        } else if (type === 'snip') {
          // Soft scissor/paper snip
          osc.type = 'square';
          osc.frequency.setValueAtTime(300, now);
          osc.frequency.exponentialRampToValueAtTime(160, now + 0.06);
          gain.gain.setValueAtTime(0.07, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.07);
          osc.start(now);
          osc.stop(now + 0.08);
        }
      } catch (e) {
        // Fallback silently if audio context blocked
      }
    }

    // ==========================================
    // 2. CUSTOM SVG KAWAII CHARMS CATALOG
    // ==========================================
    const KAWAII_CHARMS = [
      {
        id: 'flyte-butterfly',
        name: 'Flyte',
        category: 'Mascot',
        defaultSize: 120,
        svg: `
          <svg viewBox="0 0 140 140" class="w-full h-full overflow-visible">
            <!-- Left & Right Pastel Pink Wings with Clover Markings -->
            <path d="M58 66 C26 42, 12 46, 22 72 C28 86, 36 102, 58 92 Z" fill="#f7d7eb" stroke="#d49ec0" stroke-width="2.5" stroke-linejoin="round"/>
            <path d="M82 66 C114 42, 128 46, 118 72 C112 86, 104 102, 82 92 Z" fill="#f7d7eb" stroke="#d49ec0" stroke-width="2.5" stroke-linejoin="round"/>
            <!-- Wing Clover Details -->
            <circle cx="35" cy="66" r="5" fill="none" stroke="#e3a8cc" stroke-width="1.8"/>
            <circle cx="43" cy="70" r="5" fill="none" stroke="#e3a8cc" stroke-width="1.8"/>
            <circle cx="105" cy="66" r="5" fill="none" stroke="#e3a8cc" stroke-width="1.8"/>
            <circle cx="97" cy="70" r="5" fill="none" stroke="#e3a8cc" stroke-width="1.8"/>
            <!-- Cute Little Legs -->
            <rect x="61" y="106" width="6" height="18" rx="3" fill="#8ad4e8"/>
            <rect x="73" y="106" width="6" height="18" rx="3" fill="#8ad4e8"/>
            <!-- Teal Body & Flared Tunic -->
            <path d="M56 76 L84 76 L92 112 Q78 118 70 105 Q62 118 48 112 Z" fill="#189ab4" stroke="#117387" stroke-width="2" stroke-linejoin="round"/>
            <!-- Pink Scarf Collar -->
            <path d="M52 70 Q70 86 88 70 L84 82 Q70 96 56 82 Z" fill="#f294c9" stroke="#d46aa6" stroke-width="2" stroke-linejoin="round"/>
            <!-- Antennae with Teal Clover Tips -->
            <path d="M62 42 Q58 22 48 22" fill="none" stroke="#1e293b" stroke-width="3.2" stroke-linecap="round"/>
            <path d="M78 42 Q82 22 92 22" fill="none" stroke="#1e293b" stroke-width="3.2" stroke-linecap="round"/>
            <g transform="translate(46,22) rotate(-15)">
              <circle cx="-4" cy="-4" r="5" fill="#189ab4"/>
              <circle cx="4" cy="-4" r="5" fill="#189ab4"/>
              <circle cx="-4" cy="4" r="5" fill="#189ab4"/>
              <circle cx="4" cy="4" r="5" fill="#189ab4"/>
            </g>
            <g transform="translate(94,22) rotate(15)">
              <circle cx="-4" cy="-4" r="5" fill="#189ab4"/>
              <circle cx="4" cy="-4" r="5" fill="#189ab4"/>
              <circle cx="-4" cy="4" r="5" fill="#189ab4"/>
              <circle cx="4" cy="4" r="5" fill="#189ab4"/>
            </g>
            <!-- Pastel Sky Blue Head -->
            <ellipse cx="70" cy="58" rx="22" ry="20" fill="#a8e4f0" stroke="#68b8c9" stroke-width="2.2"/>
            <!-- Big Expressive Eyes -->
            <ellipse cx="60" cy="57" rx="7.5" ry="10.5" fill="#ffffff" stroke="#1e293b" stroke-width="2"/>
            <ellipse cx="80" cy="57" rx="7.5" ry="10.5" fill="#ffffff" stroke="#1e293b" stroke-width="2"/>
            <ellipse cx="61" cy="57" rx="5.5" ry="8.5" fill="#111827"/>
            <ellipse cx="79" cy="57" rx="5.5" ry="8.5" fill="#111827"/>
            <circle cx="59" cy="53" r="2.2" fill="#ffffff"/>
            <circle cx="77" cy="53" r="2.2" fill="#ffffff"/>
            <!-- Cute Eyebrow -->
            <path d="M76 43 Q81 40 85 44" fill="none" stroke="#1e293b" stroke-width="2" stroke-linecap="round"/>
          </svg>
        `
      },
      {
        id: 'green-apple-button',
        name: 'Jelly Apple Button',
        category: 'Charm',
        defaultSize: 96,
        svg: `
          <svg viewBox="0 0 120 120" class="w-full h-full overflow-visible">
            <!-- Stem & Glitter Leaf -->
            <path d="M58 34 Q56 22 62 18" fill="none" stroke="#88b83d" stroke-width="4" stroke-linecap="round"/>
            <path d="M60 28 Q76 12 92 22 Q86 38 60 32 Z" fill="#b8e86b" stroke="#85ba38" stroke-width="2"/>
            <circle cx="73" cy="23" r="1.3" fill="#ffffff"/>
            <circle cx="80" cy="25" r="1.5" fill="#ffffff"/>
            <circle cx="76" cy="28" r="1.1" fill="#ffffff"/>
            <!-- Translucent Green Apple Outer Rim -->
            <path d="M60 36 C44 26, 22 36, 22 62 C22 88, 42 104, 60 98 C78 104, 98 88, 98 62 C98 36, 76 26, 60 36 Z" fill="#b4e667" stroke="#87bd37" stroke-width="2.5"/>
            <!-- Glossy Rim Highlight -->
            <path d="M32 48 Q42 36 55 41" fill="none" stroke="#ffffff" stroke-width="3" stroke-linecap="round" opacity="0.85"/>
            <!-- Cream Inner Button Core -->
            <path d="M60 45 C48 38, 34 45, 34 63 C34 81, 47 92, 60 88 C73 92, 86 81, 86 63 C86 45, 72 38, 60 45 Z" fill="#f7f8c8" stroke="#9ac94b" stroke-width="2"/>
            <!-- 4 Button Holes -->
            <circle cx="52" cy="57" r="4.5" fill="#77a832"/>
            <circle cx="68" cy="57" r="4.5" fill="#77a832"/>
            <circle cx="52" cy="72" r="4.5" fill="#77a832"/>
            <circle cx="68" cy="72" r="4.5" fill="#77a832"/>
            <circle cx="52" cy="58" r="3" fill="#e5f5c6"/>
            <circle cx="68" cy="58" r="3" fill="#e5f5c6"/>
            <circle cx="52" cy="73" r="3" fill="#e5f5c6"/>
            <circle cx="68" cy="73" r="3" fill="#e5f5c6"/>
          </svg>
        `
      },
      {
        id: 'melon-jelly-pudding',
        name: 'Melon Jelly Pudding',
        category: 'Sweet',
        defaultSize: 100,
        svg: `
          <svg viewBox="0 0 120 120" class="w-full h-full overflow-visible">
            <!-- Scalloped Translucent Melon Jelly Base -->
            <path d="M34 48 Q60 40 86 48 L96 86 Q96 98 82 98 Q72 104 60 98 Q48 104 38 98 Q24 98 24 86 Z" fill="#89d94c" stroke="#62ad2b" stroke-width="2.2"/>
            <!-- Jelly Ridges & Translucent Shine -->
            <path d="M44 50 L38 95 M60 48 L60 97 M76 50 L82 95" stroke="#b9f584" stroke-width="2.5" stroke-linecap="round"/>
            <!-- Tiny Gold/Pink Star Sprinkles inside Jelly -->
            <text x="36" y="72" font-size="9" fill="#ff9ec4">★</text>
            <text x="53" y="84" font-size="10" fill="#fff59e">★</text>
            <text x="72" y="70" font-size="9" fill="#ff9ec4">★</text>
            <text x="65" y="91" font-size="8" fill="#ffffff">✦</text>
            <!-- Whipped Cream Swirl -->
            <path d="M36 48 C34 36, 48 32, 60 32 C72 32, 86 36, 84 48 C76 54, 44 54, 36 48 Z" fill="#fffdf5" stroke="#d9d2be" stroke-width="2"/>
            <path d="M44 43 Q60 49 76 43" fill="none" stroke="#e6dfc8" stroke-width="2" stroke-linecap="round"/>
            <!-- Glossy Maraschino Cherry -->
            <circle cx="60" cy="27" r="10.5" fill="#e82c4e" stroke="#b31733" stroke-width="2"/>
            <ellipse cx="56" cy="23" rx="3.5" ry="2" transform="rotate(-25 56 23)" fill="#ffffff" opacity="0.85"/>
          </svg>
        `
      },
      {
        id: 'sour-apple-rings',
        name: 'Sour Apple Gummies',
        category: 'Sweet',
        defaultSize: 96,
        svg: `
          <svg viewBox="0 0 120 120" class="w-full h-full overflow-visible">
            <!-- Bottom Gummy Ring (White Foam Base + Green Sugar Top) -->
            <g transform="translate(52, 74)">
              <ellipse cx="0" cy="5" rx="22" ry="16" fill="#f7fce8" stroke="#b7d97e" stroke-width="2"/>
              <ellipse cx="0" cy="0" rx="22" ry="15" fill="#8ce048" stroke="#67b52b" stroke-width="2"/>
              <ellipse cx="0" cy="0" rx="8" ry="5.5" fill="#fffef6" stroke="#67b52b" stroke-width="1.8"/>
              <circle cx="-12" cy="-3" r="1.2" fill="#ffffff"/>
              <circle cx="11" cy="3" r="1.2" fill="#ffffff"/>
              <circle cx="6" cy="-7" r="1" fill="#ffffff"/>
            </g>
            <!-- Right Gummy Ring -->
            <g transform="translate(76, 54)">
              <ellipse cx="0" cy="6" rx="22" ry="15" fill="#f7fce8" stroke="#b7d97e" stroke-width="2"/>
              <ellipse cx="0" cy="0" rx="22" ry="15" fill="#98e856" stroke="#67b52b" stroke-width="2"/>
              <ellipse cx="0" cy="0" rx="8" ry="5.5" fill="#fffef6" stroke="#67b52b" stroke-width="1.8"/>
              <circle cx="-11" cy="2" r="1.2" fill="#ffffff"/>
              <circle cx="12" cy="-2" r="1.2" fill="#ffffff"/>
            </g>
            <!-- Top Overlapping Gummy Ring -->
            <g transform="translate(46, 44) rotate(-12)">
              <ellipse cx="0" cy="5" rx="23" ry="16" fill="#f7fce8" stroke="#b7d97e" stroke-width="2"/>
              <ellipse cx="0" cy="0" rx="23" ry="16" fill="#7fd63c" stroke="#5da825" stroke-width="2"/>
              <ellipse cx="0" cy="0" rx="8.5" ry="6" fill="#fffef6" stroke="#5da825" stroke-width="1.8"/>
              <circle cx="-13" cy="-2" r="1.3" fill="#ffffff"/>
              <circle cx="10" cy="4" r="1.3" fill="#ffffff"/>
              <circle cx="0" cy="-10" r="1.2" fill="#ffffff"/>
            </g>
          </svg>
        `
      },
      {
        id: 'melon-cream-soda',
        name: 'Melon Cream Soda',
        category: 'Drink',
        defaultSize: 105,
        svg: `
          <svg viewBox="0 0 120 130" class="w-full h-full overflow-visible">
            <!-- Cherry Stem & Cherry -->
            <path d="M72 34 Q78 20 84 14" fill="none" stroke="#9e2a47" stroke-width="2.5" stroke-linecap="round"/>
            <circle cx="71" cy="36" r="6.5" fill="#eb3458" stroke="#b01937" stroke-width="1.5"/>
            <circle cx="69" cy="34" r="1.8" fill="#ffffff"/>
            <!-- Vanilla Ice Cream Scoop -->
            <path d="M42 42 C40 24, 76 24, 74 42 C76 47, 40 47, 42 42 Z" fill="#fffdf2" stroke="#dcd4bc" stroke-width="2"/>
            <!-- Parfait Glass Goblet -->
            <path d="M36 42 L84 42 L67 94 L53 94 Z" fill="#9df25c" stroke="#6cb832" stroke-width="2.2" stroke-linejoin="round"/>
            <!-- Ice Cubes & Fizzy Bubbles inside Soda -->
            <rect x="48" y="52" width="11" height="11" rx="2" transform="rotate(12 48 52)" fill="#d8ffba" opacity="0.75"/>
            <rect x="61" y="60" width="10" height="10" rx="2" transform="rotate(-10 61 60)" fill="#d8ffba" opacity="0.75"/>
            <circle cx="54" cy="76" r="2.2" fill="#ffffff" opacity="0.8"/>
            <circle cx="63" cy="82" r="1.8" fill="#ffffff" opacity="0.8"/>
            <circle cx="58" cy="48" r="2" fill="#ffffff" opacity="0.85"/>
            <!-- Glass Stem & Foot -->
            <rect x="56" y="94" width="8" height="14" fill="#e6f7d4" stroke="#6cb832" stroke-width="2"/>
            <ellipse cx="60" cy="110" rx="18" ry="6" fill="#e6f7d4" stroke="#6cb832" stroke-width="2"/>
          </svg>
        `
      },
      {
        id: 'hata-ramune',
        name: 'Melon Ramune Bottle',
        category: 'Drink',
        defaultSize: 108,
        svg: `
          <svg viewBox="0 0 110 140" class="w-full h-full overflow-visible">
            <!-- Plastic Cap -->
            <rect x="44" y="10" width="22" height="14" rx="4" fill="#ffffff" stroke="#99b870" stroke-width="2"/>
            <path d="M46 15 L64 19 M46 20 L64 14" stroke="#e63956" stroke-width="2"/>
            <!-- Codd-neck Glass Bottle Silhouette -->
            <path d="M45 24 L65 24 L65 36 Q71 42 65 49 L65 56 Q73 64 73 74 L73 118 Q73 126 63 126 L47 126 Q37 126 37 118 L37 74 Q37 64 45 56 L45 49 Q39 42 45 36 Z" fill="#a2f059" stroke="#62a827" stroke-width="2.2"/>
            <!-- Glass Marble in Neck -->
            <circle cx="55" cy="42" r="5.5" fill="#e3f9ff" stroke="#7ac5de" stroke-width="1.5"/>
            <!-- Green Label Wrapper -->
            <rect x="38" y="68" width="34" height="46" rx="2" fill="#76cf30" stroke="#4f9918" stroke-width="1.5"/>
            <text x="55" y="81" text-anchor="middle" font-size="9" font-weight="900" fill="#fff8b8">HATA</text>
            <text x="55" y="94" text-anchor="middle" font-size="10" font-weight="900" fill="#ffffff">ラムネ</text>
            <rect x="43" y="99" width="24" height="10" rx="2" fill="#ffffff"/>
            <text x="55" y="107" text-anchor="middle" font-size="6.5" font-weight="bold" fill="#3a7a0e">メロン味</text>
          </svg>
        `
      },
      {
        id: 'matcha-swiss-roll',
        name: 'Matcha Berry Roll',
        category: 'Sweet',
        defaultSize: 100,
        svg: `
          <svg viewBox="0 0 120 120" class="w-full h-full overflow-visible">
            <!-- Matcha Sponge Roll Body -->
            <path d="M26 62 C26 38, 94 38, 94 62 L94 94 C94 98, 86 98, 82 95 C68 92, 52 92, 38 95 C34 98, 26 98, 26 94 Z" fill="#99d948" stroke="#689e24" stroke-width="2.3"/>
            <!-- Inner Whipped Cream Circle -->
            <ellipse cx="60" cy="70" rx="23" ry="18" fill="#fffef7" stroke="#d4dec1" stroke-width="2"/>
            <!-- Sliced Strawberry Heart in Center -->
            <path d="M60 60 C50 60, 46 72, 60 81 C74 72, 70 60, 60 60 Z" fill="#ff5470" stroke="#cc2944" stroke-width="1.5"/>
            <path d="M60 64 C55 64, 53 71, 60 76 C67 71, 65 64, 60 64 Z" fill="#ffb8c4"/>
            <!-- Top Whipped Cream Dollop -->
            <path d="M40 44 C38 33, 82 33, 80 44 C74 50, 46 50, 40 44 Z" fill="#fffdf5" stroke="#dad3be" stroke-width="2"/>
            <!-- Whole Strawberry on Top -->
            <path d="M60 18 C48 18, 46 34, 60 39 C74 34, 72 18, 60 18 Z" fill="#eb2d4d" stroke="#ad1730" stroke-width="1.8"/>
            <!-- Strawberry Seeds & Green Calyx -->
            <circle cx="55" cy="26" r="1" fill="#ffe89e"/>
            <circle cx="64" cy="27" r="1" fill="#ffe89e"/>
            <circle cx="60" cy="32" r="1" fill="#ffe89e"/>
            <path d="M51 19 L60 22 L69 19 L63 14 L57 14 Z" fill="#77bd2a" stroke="#4d8214" stroke-width="1.2"/>
          </svg>
        `
      },
      {
        id: 'trio-mini-charms',
        name: 'Frog, Bunny & Cat Trio',
        category: 'Charm',
        defaultSize: 105,
        svg: `
          <svg viewBox="0 0 130 120" class="w-full h-full overflow-visible">
            <!-- Pastel Green Frog Charm (Top Left) -->
            <g transform="translate(36, 42)">
              <circle cx="-11" cy="-12" r="7" fill="#a8e35b" stroke="#6ea32b" stroke-width="2"/>
              <circle cx="11" cy="-12" r="7" fill="#a8e35b" stroke="#6ea32b" stroke-width="2"/>
              <ellipse cx="0" cy="0" rx="20" ry="15" fill="#a8e35b" stroke="#6ea32b" stroke-width="2"/>
              <circle cx="-11" cy="-12" r="2.2" fill="#2d3b18"/>
              <circle cx="11" cy="-12" r="2.2" fill="#2d3b18"/>
              <path d="M-5 3 Q0 7 5 3" fill="none" stroke="#2d3b18" stroke-width="2" stroke-linecap="round"/>
              <ellipse cx="-12" cy="2" rx="3" ry="1.8" fill="#ff9ec4" opacity="0.75"/>
              <ellipse cx="12" cy="2" rx="3" ry="1.8" fill="#ff9ec4" opacity="0.75"/>
            </g>
            <!-- Tiny Sparkle Star -->
            <polygon points="64,26 66,31 71,32 67,35 68,40 64,37 60,40 61,35 57,32 62,31" fill="#ffb8d9" stroke="#d96b9d" stroke-width="1.2"/>
            <!-- Pink Bunny Charm with Yellow Bow (Right) -->
            <g transform="translate(94, 54)">
              <ellipse cx="-8" cy="-22" rx="6" ry="15" transform="rotate(-8 -8 -22)" fill="#ffb5d6" stroke="#d46e9b" stroke-width="2"/>
              <ellipse cx="8" cy="-22" rx="6" ry="15" transform="rotate(8 8 -22)" fill="#ffb5d6" stroke="#d46e9b" stroke-width="2"/>
              <ellipse cx="0" cy="0" rx="20" ry="16" fill="#ffb5d6" stroke="#d46e9b" stroke-width="2"/>
              <!-- Yellow Ribbon Bow -->
              <path d="M4 -14 L14 -19 L14 -9 Z M14 -14 L24 -19 L24 -9 Z" fill="#ffe46b" stroke="#cfa91d" stroke-width="1.5"/>
              <circle cx="-8" cy="-1" r="2.2" fill="#3b1d2a"/>
              <circle cx="8" cy="-1" r="2.2" fill="#3b1d2a"/>
              <path d="M-2 3 L0 1 L2 3 M0 1 L0 5" fill="none" stroke="#3b1d2a" stroke-width="1.8" stroke-linecap="round"/>
            </g>
            <!-- Sky Blue Cat Charm (Bottom) -->
            <g transform="translate(60, 88)">
              <polygon points="-16,-8 -12,-22 -3,-12" fill="#b3e8ff" stroke="#5da9cc" stroke-width="2" stroke-linejoin="round"/>
              <polygon points="16,-8 12,-22 3,-12" fill="#b3e8ff" stroke="#5da9cc" stroke-width="2" stroke-linejoin="round"/>
              <ellipse cx="0" cy="0" rx="18" ry="14" fill="#b3e8ff" stroke="#5da9cc" stroke-width="2"/>
              <circle cx="-7" cy="-1" r="2" fill="#1e3847"/>
              <circle cx="7" cy="-1" r="2" fill="#1e3847"/>
              <path d="M-2 3 L0 1 L2 3" fill="none" stroke="#1e3847" stroke-width="1.8" stroke-linecap="round"/>
              <line x1="-17" y1="0" x2="-12" y2="1" stroke="#ff8cb8" stroke-width="1.6"/>
              <line x1="17" y1="0" x2="12" y2="1" stroke="#ff8cb8" stroke-width="1.6"/>
            </g>
          </svg>
        `
      },
      {
        id: 'love-bug-cutout',
        name: 'Love Bug Magazine Cutout',
        category: 'Sticker',
        defaultSize: 125,
        svg: `
          <svg viewBox="0 0 160 95" class="w-full h-full overflow-visible">
            <!-- Top Cutout Strip: "love" -->
            <g transform="translate(10, 8) rotate(-3)">
              <rect x="0" y="0" width="96" height="36" rx="3" fill="#d9eef2" stroke="#9fc4cc" stroke-width="2"/>
              <text x="48" y="26" text-anchor="middle" font-family="Georgia, serif" font-size="25" font-weight="bold" letter-spacing="3" fill="#46633b">love</text>
            </g>
            <!-- Bottom Cutout Strip: "bug" -->
            <g transform="translate(48, 46) rotate(2)">
              <rect x="0" y="0" width="92" height="36" rx="3" fill="#b7e35b" stroke="#85b32e" stroke-width="2"/>
              <text x="46" y="25" text-anchor="middle" font-family="Georgia, serif" font-size="25" font-weight="bold" letter-spacing="3" fill="#46633b">bug</text>
            </g>
            <!-- Silver Safety Pin Connecting Them -->
            <path d="M72 46 L98 30" stroke="#78858a" stroke-width="3.5" stroke-linecap="round"/>
            <circle cx="71" cy="47" r="3" fill="none" stroke="#78858a" stroke-width="2"/>
          </svg>
        `
      },
      {
        id: 'clover-postage-stamp',
        name: 'Lucky Clover Stamp',
        category: 'Sticker',
        defaultSize: 98,
        svg: `
          <svg viewBox="0 0 110 120" class="w-full h-full overflow-visible">
            <!-- Perforated Stamp Border -->
            <rect x="12" y="10" width="86" height="100" rx="6" fill="#ffffff" stroke="#8ec244" stroke-width="3" stroke-dasharray="5 3"/>
            <rect x="20" y="18" width="70" height="84" rx="3" fill="#9be048"/>
            <!-- Four Leaf Clover -->
            <g transform="translate(55, 56)">
              <path d="M0 0 C-14 -24, -28 -6, 0 0 Z" fill="#499918"/>
              <path d="M0 0 C14 -24, 28 -6, 0 0 Z" fill="#5bb524"/>
              <path d="M0 0 C-24 14, -6 28, 0 0 Z" fill="#5bb524"/>
              <path d="M0 0 C24 14, 6 28, 0 0 Z" fill="#499918"/>
              <circle cx="-9" cy="-9" r="9" fill="#499918"/>
              <circle cx="9" cy="-9" r="9" fill="#5bb524"/>
              <circle cx="-9" cy="9" r="9" fill="#5bb524"/>
              <circle cx="9" cy="9" r="9" fill="#499918"/>
              <!-- Tiny Ladybug on Clover -->
              <circle cx="10" cy="8" r="4.5" fill="#eb344f"/>
              <circle cx="10" cy="4" r="2" fill="#222"/>
              <line x1="10" y1="5" x2="10" y2="12" stroke="#222" stroke-width="1"/>
              <!-- Stem -->
              <path d="M0 6 Q-4 22 -14 26" fill="none" stroke="#3c8211" stroke-width="3" stroke-linecap="round"/>
            </g>
            <text x="55" y="96" text-anchor="middle" font-size="10" font-weight="bold" fill="#ffffff" letter-spacing="1">CLOVER STAMP</text>
          </svg>
        `
      }
    ];

    // ==========================================
    // 3. SCRAPBOOK COLLAGE STATE & INTERACTIONS
    // ==========================================
    const paletteEl = document.getElementById('sticker-palette');
    const collageLayer = document.getElementById('collage-layer');
    const scrapbookCanvas = document.getElementById('scrapbook-canvas');
    const selectedLabelEl = document.getElementById('selected-label');

    let selectedItemEl = null;
    let zIndexCounter = 10;

    // Populate Sticker Palette
    KAWAII_CHARMS.forEach((charm) => {
      const card = document.createElement('button');
      card.type = 'button';
      card.draggable = true;
      card.className =
        'group bg-white hover:bg-[#f6ffe6] border-2 border-[#c8e695] hover:border-[#ff8ab8] rounded-xl p-2 flex flex-col items-center justify-between gap-1 shadow-xs transition-all active:scale-95';
      card.innerHTML = `
        <div class="w-16 h-16 sm:w-20 sm:h-20 flex items-center justify-center sticker-shadow group-hover:scale-105 transition-transform">
          ${charm.svg}
        </div>
        <span class="text-[11px] font-bold text-[#4a6321] text-center leading-tight line-clamp-1">${charm.name}</span>
      `;

      // Click to stamp onto center-ish random position
      card.addEventListener('click', () => {
        const rect = scrapbookCanvas.getBoundingClientRect();
        const randX = Math.max(30, Math.min(rect.width - 130, rect.width * 0.25 + Math.random() * (rect.width * 0.45)));
        const randY = Math.max(30, Math.min(rect.height - 130, rect.height * 0.2 + Math.random() * (rect.height * 0.5)));
        addStickerToCanvas(charm, randX, randY);
        playKawaiiSound('pop');
      });

      // Drag start from tray
      card.addEventListener('dragstart', (e) => {
        e.dataTransfer.setData('text/plain', charm.id);
      });

      paletteEl.appendChild(card);
    });

    // Allow dropping from palette onto scrapbook canvas
    scrapbookCanvas.addEventListener('dragover', (e) => {
      e.preventDefault();
    });

    scrapbookCanvas.addEventListener('drop', (e) => {
      e.preventDefault();
      const charmId = e.dataTransfer.getData('text/plain');
      const charm = KAWAII_CHARMS.find((c) => c.id === charmId);
      if (!charm) return;
      const rect = scrapbookCanvas.getBoundingClientRect();
      const x = e.clientX - rect.left - charm.defaultSize / 2;
      const y = e.clientY - rect.top - charm.defaultSize / 2;
      addStickerToCanvas(charm, x, y);
      playKawaiiSound('chime');
    });

    // Deselect when clicking empty canvas background
    scrapbookCanvas.addEventListener('pointerdown', (e) => {
      if (e.target === scrapbookCanvas || e.target === collageLayer) {
        selectItem(null);
      }
    });

    function selectItem(el) {
      if (selectedItemEl) {
        selectedItemEl.classList.remove('selected');
      }
      selectedItemEl = el;
      if (selectedItemEl) {
        selectedItemEl.classList.add('selected');
        zIndexCounter++;
        selectedItemEl.style.zIndex = zIndexCounter;
        selectedLabelEl.textContent = selectedItemEl.dataset.name || 'Charm';
      } else {
        selectedLabelEl.textContent = 'None selected';
      }
    }

    function addStickerToCanvas(charm, x, y, customSize = null, customRotation = null) {
      const wrapper = document.createElement('div');
      const size = customSize || charm.defaultSize;
      const rotation = customRotation !== null ? customRotation : Math.floor(Math.random() * 16) - 8;

      wrapper.className = 'placed-item sticker-shadow';
      wrapper.dataset.name = charm.name;
      wrapper.dataset.size = size;
      wrapper.dataset.rotation = rotation;
      wrapper.style.width = `${size}px`;
      wrapper.style.height = `${size}px`;
      wrapper.style.left = `${x}px`;
      wrapper.style.top = `${y}px`;
      wrapper.style.transform = `rotate(${rotation}deg)`;
      zIndexCounter++;
      wrapper.style.zIndex = zIndexCounter;
      wrapper.innerHTML = charm.svg;

      makeInteractiveItem(wrapper);
      collageLayer.appendChild(wrapper);
      selectItem(wrapper);
      return wrapper;
    }

    // Add Custom Magazine Cutout Note or Pinned Buddy Doodle
    function addCustomElementToCanvas(htmlContent, label, x, y, widthPx = 150) {
      const wrapper = document.createElement('div');
      const rotation = Math.floor(Math.random() * 10) - 5;
      wrapper.className = 'placed-item sticker-shadow';
      wrapper.dataset.name = label;
      wrapper.dataset.size = widthPx;
      wrapper.dataset.rotation = rotation;
      wrapper.style.width = `${widthPx}px`;
      wrapper.style.left = `${x}px`;
      wrapper.style.top = `${y}px`;
      wrapper.style.transform = `rotate(${rotation}deg)`;
      zIndexCounter++;
      wrapper.style.zIndex = zIndexCounter;
      wrapper.innerHTML = htmlContent;

      makeInteractiveItem(wrapper);
      collageLayer.appendChild(wrapper);
      selectItem(wrapper);
    }

    // Pointer-based Dragging for Placed Stickers & Notes
    function makeInteractiveItem(el) {
      let isDragging = false;
      let startX = 0;
      let startY = 0;
      let origLeft = 0;
      let origTop = 0;

      el.addEventListener('pointerdown', (e) => {
        e.stopPropagation();
        selectItem(el);
        isDragging = true;
        startX = e.clientX;
        startY = e.clientY;
        origLeft = parseFloat(el.style.left) || 0;
        origTop = parseFloat(el.style.top) || 0;
        el.setPointerCapture(e.pointerId);
      });

      el.addEventListener('pointermove', (e) => {
        if (!isDragging) return;
        const dx = e.clientX - startX;
        const dy = e.clientY - startY;
        el.style.left = `${origLeft + dx}px`;
        el.style.top = `${origTop + dy}px`;
      });

      el.addEventListener('pointerup', (e) => {
        if (isDragging) {
          isDragging = false;
          el.releasePointerCapture(e.pointerId);
        }
      });
    }

    // Selected Item Controls (Resize, Rotate, Delete)
    document.getElementById('ctrl-smaller').addEventListener('click', () => {
      if (!selectedItemEl) return;
      const current = parseFloat(selectedItemEl.dataset.size) || 100;
      const next = Math.max(48, current - 14);
      selectedItemEl.dataset.size = next;
      selectedItemEl.style.width = `${next}px`;
      if (selectedItemEl.style.height) selectedItemEl.style.height = `${next}px`;
      playKawaiiSound('pop');
    });

    document.getElementById('ctrl-larger').addEventListener('click', () => {
      if (!selectedItemEl) return;
      const current = parseFloat(selectedItemEl.dataset.size) || 100;
      const next = Math.min(240, current + 14);
      selectedItemEl.dataset.size = next;
      selectedItemEl.style.width = `${next}px`;
      if (selectedItemEl.style.height) selectedItemEl.style.height = `${next}px`;
      playKawaiiSound('pop');
    });

    document.getElementById('ctrl-rotate').addEventListener('click', () => {
      if (!selectedItemEl) return;
      const currentRot = parseFloat(selectedItemEl.dataset.rotation) || 0;
      const nextRot = (currentRot + 15) % 360;
      selectedItemEl.dataset.rotation = nextRot;
      selectedItemEl.style.transform = `rotate(${nextRot}deg)`;
      playKawaiiSound('pop');
    });

    document.getElementById('ctrl-delete').addEventListener('click', () => {
      if (!selectedItemEl) return;
      selectedItemEl.remove();
      selectItem(null);
      playKawaiiSound('snip');
    });

    // ==========================================
    // 4. LOVE BUG NOTE COMPOSER & TOP ACTIONS
    // ==========================================
    const noteModal = document.getElementById('note-modal');
    const noteInput = document.getElementById('note-input');
    const noteStyleSelect = document.getElementById('note-style-select');

    document.getElementById('add-note-btn').addEventListener('click', () => {
      noteModal.classList.toggle('hidden');
      if (!noteModal.classList.contains('hidden')) {
        noteInput.focus();
        playKawaiiSound('pop');
      }
    });

    document.getElementById('cancel-note-btn').addEventListener('click', () => {
      noteModal.classList.add('hidden');
    });

    document.getElementById('confirm-note-btn').addEventListener('click', () => {
      const rawText = noteInput.value.trim() || 'love bug ♡';
      const safeText = rawText.replace(/[<>&"']/g, '');
      const style = noteStyleSelect.value;

      let badgeHtml = '';
      if (style === 'mint') {
        badgeHtml = `
          <div class="bg-[#d7f0f2] border-2 border-[#8fbec4] px-3 py-1.5 shadow-sm text-center">
            <span style="font-family: Georgia, serif;" class="text-lg font-bold tracking-widest text-[#3f5e32]">${safeText}</span>
          </div>
        `;
      } else if (style === 'pink') {
        badgeHtml = `
          <div class="bg-[#ffd6e7] border-2 border-dashed border-[#de6b9a] rounded-xl px-3 py-1.5 text-center">
            <span class="text-sm font-bold text-[#9e2656]">🍓 ${safeText} ✨</span>
          </div>
        `;
      } else {
        badgeHtml = `
          <div class="bg-[#b7e65c] border-2 border-[#76a828] rounded-md px-3 py-1.5 text-center">
            <span class="pixel-font text-lg font-bold text-[#2f4a0c]">🍀 ${safeText}</span>
          </div>
        `;
      }

      const rect = scrapbookCanvas.getBoundingClientRect();
      addCustomElementToCanvas(badgeHtml, `Note: ${safeText}`, rect.width * 0.35, rect.height * 0.38, 165);
      noteInput.value = '';
      noteModal.classList.add('hidden');
      playKawaiiSound('chime');
    });

    // Toggle Sound Button
    const soundBtn = document.getElementById('sound-toggle-btn');
    soundBtn.addEventListener('click', () => {
      soundEnabled = !soundEnabled;
      soundBtn.textContent = soundEnabled ? '🔊' : '🔇';
      if (soundEnabled) playKawaiiSound('chime');
    });

    // Clear Scrapbook Button
    document.getElementById('clear-canvas-btn').addEventListener('click', () => {
      collageLayer.innerHTML = '';
      selectItem(null);
      playKawaiiSound('snip');
    });

    // Auto Collage Generator (Curated Springcore Layout)
    function buildCuratedCollage() {
      collageLayer.innerHTML = '';
      selectItem(null);

      const rect = scrapbookCanvas.getBoundingClientRect();
      const w = rect.width || 640;
      const h = rect.height || 560;

      const presets = [
        { id: 'flyte-butterfly', x: w * 0.14, y: h * 0.18, size: 135, rot: -6 },
        { id: 'love-bug-cutout', x: w * 0.44, y: h * 0.12, size: 140, rot: -2 },
        { id: 'green-apple-button', x: w * 0.36, y: h * 0.32, size: 95, rot: 8 },
        { id: 'melon-jelly-pudding', x: w * 0.68, y: h * 0.22, size: 105, rot: 5 },
        { id: 'melon-cream-soda', x: w * 0.18, y: h * 0.56, size: 112, rot: -5 },
        { id: 'hata-ramune', x: w * 0.46, y: h * 0.52, size: 112, rot: 7 },
        { id: 'matcha-swiss-roll', x: w * 0.68, y: h * 0.54, size: 105, rot: -6 },
        { id: 'trio-mini-charms', x: w * 0.31, y: h * 0.72, size: 110, rot: 3 },
        { id: 'sour-apple-rings', x: w * 0.08, y: h * 0.40, size: 90, rot: -10 },
        { id: 'clover-postage-stamp', x: w * 0.74, y: h * 0.74, size: 96, rot: 9 }
      ];

      presets.forEach((p) => {
        const charm = KAWAII_CHARMS.find((c) => c.id === p.id);
        if (charm) {
          addStickerToCanvas(charm, p.x, p.y, p.size, p.rot);
        }
      });
      selectItem(null);
    }

    document.getElementById('randomize-btn').addEventListener('click', () => {
      buildCuratedCollage();
      playKawaiiSound('chime');
    });

    // ==========================================
    // 5. BUDDYBUDDY 7.0 MESSENGER & DOODLE PAD
    // ==========================================
    const buddyWindow = document.getElementById('buddy-window');
    const buddyDragHandle = document.getElementById('buddy-drag-handle');
    const doodleCanvas = document.getElementById('buddy-doodle-canvas');
    const dCtx = doodleCanvas.getContext('2d');

    let doodleTool = 'brush';
    let doodleColor = '#36451e';
    let isDrawing = false;

    // Make BuddyBuddy Window Draggable
    let winDragging = false;
    let winStartX = 0;
    let winStartY = 0;
    let winOrigX = 0;
    let winOrigY = 0;

    buddyDragHandle.addEventListener('pointerdown', (e) => {
      if (e.target.tagName === 'BUTTON') return;
      winDragging = true;
      winStartX = e.clientX;
      winStartY = e.clientY;
      const rect = buddyWindow.getBoundingClientRect();
      winOrigX = rect.left;
      winOrigY = rect.top;
      buddyDragHandle.setPointerCapture(e.pointerId);
    });

    buddyDragHandle.addEventListener('pointermove', (e) => {
      if (!winDragging) return;
      const nx = Math.max(4, Math.min(window.innerWidth - buddyWindow.offsetWidth - 4, winOrigX + (e.clientX - winStartX)));
      const ny = Math.max(54, Math.min(window.innerHeight - 80, winOrigY + (e.clientY - winStartY)));
      buddyWindow.style.left = `${nx}px`;
      buddyWindow.style.top = `${ny}px`;
      buddyWindow.style.right = 'auto';
    });

    buddyDragHandle.addEventListener('pointerup', (e) => {
      if (winDragging) {
        winDragging = false;
        buddyDragHandle.releasePointerCapture(e.pointerId);
      }
    });

    // Toggle BuddyBuddy Visibility
    document.getElementById('toggle-buddy-btn').addEventListener('click', () => {
      buddyWindow.classList.toggle('hidden');
      playKawaiiSound('pop');
    });

    document.getElementById('buddy-close-btn').addEventListener('click', () => {
      buddyWindow.classList.add('hidden');
      playKawaiiSound('snip');
    });

    // Draw Initial Nostalgic 'cl♡ver~' Pixel Art Scene
    function drawInitialBuddyDoodle() {
      // Soft pink background with white polka dots
      dCtx.fillStyle = '#ffdbe9';
      dCtx.fillRect(0, 0, doodleCanvas.width, doodleCanvas.height);

      dCtx.fillStyle = 'rgba(255, 255, 255, 0.72)';
      for (let y = 10; y < doodleCanvas.height; y += 22) {
        for (let x = (y % 44 === 10 ? 10 : 21); x < doodleCanvas.width; x += 22) {
          dCtx.beginPath();
          dCtx.arc(x, y, 4.2, 0, Math.PI * 2);
          dCtx.fill();
        }
      }

      // Draw pixel-art four-leaf clover helper
      function drawPixelClover(cx, cy, scale = 1) {
        dCtx.save();
        dCtx.translate(cx, cy);
        dCtx.scale(scale, scale);
        const leaves = [
          [-7, -7],
          [7, -7],
          [-7, 7],
          [7, 7]
        ];
        leaves.forEach(([lx, ly]) => {
          dCtx.fillStyle = '#263314';
          dCtx.beginPath();
          dCtx.arc(lx, ly, 7.5, 0, Math.PI * 2);
          dCtx.fill();

          dCtx.fillStyle = '#bdf261';
          dCtx.beginPath();
          dCtx.arc(lx, ly, 5.5, 0, Math.PI * 2);
          dCtx.fill();
        });
        // Stem
        dCtx.strokeStyle = '#263314';
        dCtx.lineWidth = 2.5;
        dCtx.beginPath();
        dCtx.moveTo(0, 4);
        dCtx.quadraticCurveTo(4, 16, 10, 22);
        dCtx.stroke();
        dCtx.restore();
      }

      // Draw pink swirl accents
      dCtx.strokeStyle = '#f29bc0';
      dCtx.lineWidth = 2.5;
      dCtx.beginPath();
      dCtx.arc(92, 86, 11, 0, Math.PI * 1.6);
      dCtx.stroke();
      dCtx.beginPath();
      dCtx.arc(36, 126, 9, 0, Math.PI * 1.6);
      dCtx.stroke();

      // Pixel Text: "cl [clover] ver~"
      dCtx.fillStyle = '#263314';
      dCtx.font = 'bold 28px "VT323", monospace';
      dCtx.fillText('cl', 14, 34);
      drawPixelClover(56, 25, 0.75);
      dCtx.fillText('ver~', 76, 34);

      // Decorative clovers matching the reference BuddyBuddy window
      drawPixelClover(28, 72, 0.72);
      drawPixelClover(84, 132, 0.72);
      drawPixelClover(162, 102, 1.55);
    }

    // Interactive Doodle Canvas Drawing & Stamping
    function getDoodleCoords(e) {
      const rect = doodleCanvas.getBoundingClientRect();
      return {
        x: ((e.clientX - rect.left) / rect.width) * doodleCanvas.width,
        y: ((e.clientY - rect.top) / rect.height) * doodleCanvas.height
      };
    }

    function stampOnDoodle(x, y, type) {
      if (type === 'clover') {
        const offsets = [
          [-5, -5],
          [5, -5],
          [-5, 5],
          [5, 5]
        ];
        offsets.forEach(([ox, oy]) => {
          dCtx.fillStyle = '#2d4014';
          dCtx.beginPath();
          dCtx.arc(x + ox, y + oy, 5.5, 0, Math.PI * 2);
          dCtx.fill();
          dCtx.fillStyle = '#a8eb49';
          dCtx.beginPath();
          dCtx.arc(x + ox, y + oy, 4, 0, Math.PI * 2);
          dCtx.fill();
        });
      } else if (type === 'heart') {
        dCtx.fillStyle = '#ff69a3';
        dCtx.font = '18px sans-serif';
        dCtx.fillText('♥', x - 7, y + 6);
      }
    }

    doodleCanvas.addEventListener('pointerdown', (e) => {
      const { x, y } = getDoodleCoords(e);
      if (doodleTool === 'brush') {
        isDrawing = true;
        dCtx.strokeStyle = doodleColor;
        dCtx.lineWidth = 3.5;
        dCtx.lineCap = 'round';
        dCtx.lineJoin = 'round';
        dCtx.beginPath();
        dCtx.moveTo(x, y);
      } else {
        stampOnDoodle(x, y, doodleTool);
        playKawaiiSound('pop');
      }
    });

    doodleCanvas.addEventListener('pointermove', (e) => {
      if (!isDrawing || doodleTool !== 'brush') return;
      const { x, y } = getDoodleCoords(e);
      dCtx.lineTo(x, y);
      dCtx.stroke();
    });

    doodleCanvas.addEventListener('pointerup', () => {
      isDrawing = false;
    });

    doodleCanvas.addEventListener('pointerleave', () => {
      isDrawing = false;
    });

    // Doodle Tool Buttons
    document.querySelectorAll('.buddy-tool-btn').forEach((btn) => {
      btn.addEventListener('click', () => {
        doodleTool = btn.dataset.tool;
        document.querySelectorAll('.buddy-tool-btn').forEach((b) => {
          b.classList.remove('bg-[#d9f2a6]', 'border-[#7ea83e]');
          b.classList.add('bg-white', 'border-[#9ec462]');
        });
        btn.classList.remove('bg-white', 'border-[#9ec462]');
        btn.classList.add('bg-[#d9f2a6]', 'border-[#7ea83e]');
        playKawaiiSound('pop');
      });
    });

    // Color Swatches
    document.querySelectorAll('.swatch-btn').forEach((btn) => {
      btn.addEventListener('click', () => {
        doodleColor = btn.dataset.color;
        doodleTool = 'brush';
        document.querySelectorAll('.swatch-btn').forEach((s) => s.classList.remove('ring-2', 'ring-[#88b83e]'));
        btn.classList.add('ring-2', 'ring-[#88b83e]');
        playKawaiiSound('pop');
      });
    });

    // Reset Doodle Button
    document.getElementById('buddy-clear-doodle').addEventListener('click', () => {
      drawInitialBuddyDoodle();
      playKawaiiSound('chime');
    });

    // Pin Current BuddyBuddy Doodle Snapshot onto the Scrapbook Canvas!
    document.getElementById('buddy-stamp-to-page').addEventListener('click', () => {
      const dataUrl = doodleCanvas.toDataURL('image/png');
      const snapshotHtml = `
        <div class="bg-[#f3fae3] p-1.5 rounded-xl border-2 border-[#82ad3e] shadow-md">
          <div class="bg-[#b2de64] px-2 py-0.5 rounded-t-md flex items-center justify-between text-[9px] font-bold text-[#2f470c]">
            <span>BUDDYBUDDY 7.0</span>
            <span>🍀</span>
          </div>
          <img src="${dataUrl}" alt="BuddyBuddy Doodle" class="w-full rounded-b-md border border-[#a3cf5b] pointer-events-none" />
        </div>
      `;
      const rect = scrapbookCanvas.getBoundingClientRect();
      addCustomElementToCanvas(snapshotHtml, 'BuddyBuddy Doodle', rect.width * 0.42, rect.height * 0.34, 165);
      playKawaiiSound('chime');
    });

    // ==========================================
    // 6. INITIALIZE ON WINDOW LOAD
    // ==========================================
    window.addEventListener('load', () => {
      drawInitialBuddyDoodle();
      buildCuratedCollage();

      // Position BuddyBuddy window neatly on smaller screens
      if (window.innerWidth < 1024) {
        buddyWindow.style.top = 'auto';
        buddyWindow.style.bottom = '14px';
        buddyWindow.style.right = '14px';
      }
    });
  </script>
</body>
</html>
```
