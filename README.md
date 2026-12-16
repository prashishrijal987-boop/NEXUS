<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>NEXUS SYSTEMS. — Nexus Labs</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Anton&family=Inter:wght@300;400;500;600&family=JetBrains+Mono:wght@400;500;700&family=Orbitron:wght@600;700;800&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          colors: {
            nexusBlack: '#060608',
            nexusPanel: '#0c0c10',
            nexusLime: '#D4FF00',
            nexusBone: '#ECECE6',
            nexusMuted: '#888890',
          },
          fontFamily: {
            display: ['Anton', 'sans-serif'],
            brand: ['Orbitron', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
            sans: ['Inter', 'sans-serif'],
          }
        }
      }
    }
  </script>
  <style>
    * {
      box-sizing: border-box;
      -webkit-font-smoothing: antialiased;
    }

    html, body {
      background-color: #060608;
      color: #ECECE6;
      font-family: 'Inter', sans-serif;
      overflow-x: hidden;
      margin: 0;
      padding: 0;
    }

    /* Subtle technical grid background */
    .hud-grid-bg {
      background-image:
        linear-gradient(to right, rgba(255, 255, 255, 0.025) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(255, 255, 255, 0.025) 1px, transparent 1px);
      background-size: 96px 96px;
    }

    /* iOS-inspired transparent frosted glass pill */
    .ios-glass-pill {
      background: rgba(255, 255, 255, 0.045);
      backdrop-filter: blur(20px) saturate(160%);
      -webkit-backdrop-filter: blur(20px) saturate(160%);
      border: 1px solid rgba(255, 255, 255, 0.13);
      box-shadow:
        inset 0 1px 0 0 rgba(255, 255, 255, 0.14),
        0 8px 32px rgba(0, 0, 0, 0.45);
      transition: all 0.25s cubic-bezier(0.16, 1, 0.3, 1);
    }

    .ios-glass-pill:hover, .ios-glass-pill:focus-within {
      background: rgba(255, 255, 255, 0.075);
      border-color: rgba(255, 255, 255, 0.26);
      box-shadow:
        inset 0 1px 0 0 rgba(255, 255, 255, 0.22),
        0 0 24px rgba(212, 255, 0, 0.08);
    }

    /* LATEST / POPULAR toggle active glow */
    .tab-pill-active {
      background: rgba(255, 224, 178, 0.07);
      border: 1px solid rgba(242, 198, 140, 0.55);
      box-shadow: 0 0 16px rgba(242, 198, 140, 0.18), inset 0 0 8px rgba(242, 198, 140, 0.08);
      color: #F4EAD8;
    }

    /* Metallic wave thumbnail effect */
    .metallic-wave-thumb {
      background:
        repeating-linear-gradient(
          -38deg,
          #16161a 0px,
          #2c2c32 6px,
          #8c8c96 12px,
          #e4e4ec 15px,
          #3b3b42 20px,
          #121215 28px
        );
      position: relative;
      overflow: hidden;
    }

    .metallic-wave-thumb::after {
      content: '';
      position: absolute;
      inset: 0;
      background: linear-gradient(90deg, rgba(6,6,8,0.65) 0%, transparent 45%, rgba(6,6,8,0.75) 100%);
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #060608;
    }
    ::-webkit-scrollbar-thumb {
      background: #222228;
      border-radius: 999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #D4FF00;
    }

    /* Display Headline scaling */
    .hero-title {
      font-family: 'Anton', sans-serif;
      line-height: 0.88;
      letter-spacing: -0.015em;
      text-transform: uppercase;
    }

    @keyframes pulseGlow {
      0%, 100% { opacity: 0.65; transform: scale(1); }
      50% { opacity: 1; transform: scale(1.06); }
    }

    .animate-pulse-slow {
      animation: pulseGlow 3.2s ease-in-out infinite;
    }

    /* Modal Backdrop */
    .modal-backdrop {
      background: rgba(4, 4, 6, 0.78);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
    }
  </style>
</head>
<body class="hud-grid-bg min-h-screen selection:bg-nexusLime selection:text-black">

  <!-- Outer Viewport Frame Line (matches architectural HUD border in reference) -->
  <div class="fixed inset-2 sm:inset-3.5 border border-white/[0.07] pointer-events-none z-30 rounded-sm"></div>

  <!-- MAIN HERO STAGE (Full Viewport Desktop HUD) -->
  <div id="hero-stage" class="relative min-h-screen w-full flex flex-col justify-between px-5 sm:px-9 lg:px-12 py-6 sm:py-8 overflow-hidden">

    <!-- Background Interactive Canvas for Prismatic Silhouette & Orbital Geometry -->
    <canvas id="nexus-canvas" class="absolute inset-0 w-full h-full pointer-events-none z-0"></canvas>

    <!-- Subtle Vertical Center Hairline -->
    <div class="hidden lg:block absolute top-3.5 bottom-3.5 left-[48.5%] w-[1px] bg-white/[0.05] pointer-events-none z-10"></div>

    <!-- TOP HUD HEADER BAR -->
    <header class="relative z-20 w-full flex flex-wrap items-center justify-between gap-4">
      
      <!-- Left: NEXUS LABS Brand Wordmark -->
      <div class="flex items-center gap-6 lg:gap-14">
        <button onclick="openBrandModal()" class="group flex items-center gap-3 text-left focus:outline-none">
          <span class="font-brand font-bold text-base sm:text-lg tracking-[0.14em] text-nexusBone group-hover:text-nexusLime transition-colors">
            NEXUS LABS
          </span>
        </button>

        <!-- Research Module Meta Tag -->
        <div class="hidden xl:flex flex-col font-mono text-[10px] leading-[1.35] tracking-[0.14em] text-nexusMuted uppercase">
          <span>RESEARCH MODULE</span>
          <span id="module-number" class="text-white/70">002</span>
        </div>
      </div>

      <!-- Center-Left: LATEST / POPULAR Pill Switcher -->
      <div class="order-3 sm:order-2 flex items-center ios-glass-pill rounded-full p-1">
        <button
          id="tab-latest"
          onclick="switchFeedMode('latest')"
          class="tab-pill-active flex items-center gap-2 px-3.5 py-1.5 rounded-full font-mono text-[10px] sm:text-[11px] tracking-[0.12em] uppercase transition-all cursor-pointer">
          <span id="dot-latest" class="w-1.5 h-1.5 rounded-full bg-nexusLime shadow-[0_0_8px_#D4FF00]"></span>
          <span>LATEST</span>
        </button>
        <button
          id="tab-popular"
          onclick="switchFeedMode('popular')"
          class="flex items-center gap-2 px-3.5 py-1.5 rounded-full font-mono text-[10px] sm:text-[11px] tracking-[0.12em] uppercase text-white/55 hover:text-white transition-all cursor-pointer">
          <span id="dot-popular" class="w-1.5 h-1.5 rounded-full bg-transparent"></span>
          <span>POPULAR</span>
        </button>
      </div>

      <!-- Center-Right: Transparent iOS-Inspired Frosted Glass Search Bar -->
      <div class="order-4 lg:order-3 w-full lg:w-[340px] xl:w-[390px]">
        <div
          onclick="openSearchSpotlight()"
          class="ios-glass-pill rounded-full px-4 py-2 flex items-center justify-between gap-2.5 cursor-text group">
          <div class="flex items-center gap-2.5 min-w-0 flex-1">
            <!-- Magnifying Glass Icon -->
            <svg class="w-3.5 h-3.5 text-white/55 group-hover:text-white/90 shrink-0 transition-colors" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <circle cx="11" cy="11" r="7.5"></circle>
              <path stroke-linecap="round" d="M20 20l-3.8-3.8"></path>
            </svg>
            <input
              id="inline-search-trigger"
              type="text"
              readonly
              placeholder="Search anomalies, modules or logs..."
              class="bg-transparent border-none outline-none text-[12px] text-white/80 placeholder-white/45 w-full truncate cursor-text font-sans"
            />
          </div>

          <div class="flex items-center gap-2 shrink-0">
            <!-- Mic Icon -->
            <button
              type="button"
              onclick="event.stopPropagation(); triggerVoiceScan()"
              title="Voice Telemetry Query"
              class="p-1 text-white/50 hover:text-nexusLime transition-colors">
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                <rect x="9" y="2" width="6" height="11" rx="3"></rect>
                <path stroke-linecap="round" d="M5 10a7 7 0 0 0 14 0M12 17v4M8 21h8"></path>
              </svg>
            </button>
            <!-- ⌘K Shortcut Badge -->
            <span class="font-mono text-[10px] text-white/45 px-1.5 py-0.5 rounded bg-white/[0.04] border border-white/[0.08]">
              ⌘K
            </span>
          </div>
        </div>
      </div>

      <!-- Far Right: MENU + & Profile Icon Button -->
      <div class="order-2 sm:order-4 flex items-center gap-3.5 sm:gap-5">
        <button
          onclick="toggleMenuDrawer(true)"
          class="group flex items-center gap-2.5 font-mono text-[11px] tracking-[0.16em] text-nexusLime hover:text-white transition-colors cursor-pointer py-1.5 px-2">
          <span>MENU</span>
          <span class="text-white/55 group-hover:text-nexusLime group-hover:rotate-90 transition-transform duration-300 text-sm leading-none">+</span>
        </button>

        <!-- Circular Frosted Profile Icon Button -->
        <button
          onclick="toggleProfileModal(true)"
          aria-label="Researcher Profile"
          class="ios-glass-pill w-9 h-9 rounded-full flex items-center justify-center text-white/80 hover:text-nexusLime hover:border-nexusLime/50 transition-all cursor-pointer relative">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.75" viewBox="0 0 24 24">
            <circle cx="12" cy="8.5" r="3.5"></circle>
            <path stroke-linecap="round" d="M5.5 19.5c1.4-3.2 4-4.5 6.5-4.5s5.1 1.3 6.5 4.5"></path>
          </svg>
          <span class="absolute top-0.5 right-0.5 w-2 h-2 rounded-full bg-nexusLime border border-black"></span>
        </button>
      </div>
    </header>

    <!-- MIDDLE HERO CONTENT STAGE -->
    <main class="relative z-20 w-full grid grid-cols-1 lg:grid-cols-12 items-center my-auto py-8 lg:py-0 gap-8">
      
      <!-- Left Column: Massive Display Typography & Mission Tagline -->
      <div class="lg:col-span-6 flex flex-col justify-center">
        <div class="inline-flex items-center gap-2 mb-4 lg:hidden font-mono text-[10px] tracking-[0.16em] text-nexusMuted uppercase">
          <span class="w-1.5 h-1.5 rounded-full bg-nexusLime"></span>
          <span>RESEARCH MODULE 002 // ACTIVE</span>
        </div>

        <h1 class="hero-title text-[clamp(4.4rem,10.5vw,9.2rem)] text-nexusBone select-none">
          <span class="block">NEXUS</span>
          <span class="inline-flex items-baseline">
            <span>SYSTEMS</span>
            <span class="inline-block w-[0.17em] h-[0.17em] rounded-full bg-nexusLime ml-1.5 shadow-[0_0_24px_rgba(212,255,0,0.65)]"></span>
          </span>
        </h1>

        <p class="mt-5 sm:mt-6 font-mono text-[11px] sm:text-xs tracking-[0.16em] leading-[1.7] text-white/65 max-w-[330px] uppercase">
          EXPLORING THE UNSEEN FORCES<br />
          SHAPING OUR UNIVERSE.
        </p>

        <!-- Interactive Quick Action Pills for Mobile / Tablet -->
        <div class="mt-6 flex flex-wrap items-center gap-3 lg:hidden">
          <button
            onclick="toggleObservationMode()"
            class="px-4 py-2 rounded-full bg-nexusLime text-black font-mono text-[11px] font-bold tracking-[0.14em] uppercase">
            [OBSERVE ANOMALY]
          </button>
          <button
            onclick="openLogModal()"
            class="ios-glass-pill px-4 py-2 rounded-full font-mono text-[11px] tracking-[0.14em] text-white/85 uppercase">
            VIEW LOG ↗
          </button>
        </div>
      </div>

      <!-- Right Column: Floating HUD Telemetry Callouts over Canvas Silhouette -->
      <div class="lg:col-span-6 relative min-h-[340px] sm:min-h-[430px] lg:min-h-[500px] flex flex-col justify-between pointer-events-none">
        
        <!-- Floating Anomaly Callout Tag (Positioned to left of silhouette head) -->
        <div id="anomaly-callout" class="self-start lg:ml-2 mt-2 sm:mt-8 pointer-events-auto">
          <div class="inline-flex flex-col">
            <div class="font-mono text-[9px] sm:text-[10px] tracking-[0.15em] leading-[1.45] text-white/75 uppercase">
              <span id="callout-code" class="text-white/95">OBJECT: NX-01 //</span><br />
              <span id="callout-title" class="text-white/60">COGNITIVE ANOMALY</span>
            </div>
            <!-- Architectural callout line with white dot -->
            <div class="flex items-center mt-1.5">
              <div class="w-28 sm:w-36 h-[1px] bg-white/30"></div>
              <div class="w-1.5 h-1.5 rounded-full bg-white shadow-[0_0_8px_#fff]"></div>
            </div>
            <!-- Micro equalizer spectrum bar -->
            <div class="mt-2 flex items-end gap-[3px] h-3" id="micro-spectrum">
              <span class="w-[1.5px] h-1.5 bg-white/40"></span>
              <span class="w-[1.5px] h-2.5 bg-nexusLime"></span>
              <span class="w-[1.5px] h-1 bg-white/30"></span>
              <span class="w-[1.5px] h-3 bg-white/60"></span>
              <span class="w-[1.5px] h-2 bg-white/40"></span>
              <span class="w-[1.5px] h-1.5 bg-nexusLime"></span>
              <span class="w-[1.5px] h-2.5 bg-white/50"></span>
              <span class="w-[1.5px] h-1 bg-white/30"></span>
              <span class="w-[1.5px] h-2 bg-white/60"></span>
              <span class="w-[1.5px] h-3 bg-nexusLime"></span>
              <span class="w-[1.5px] h-1.5 bg-white/40"></span>
            </div>
          </div>
        </div>

        <!-- Live Cursor Coordinate Telemetry Pill -->
        <div class="hidden sm:flex self-end mr-10 mb-6 items-center gap-3 font-mono text-[10px] tracking-[0.14em] text-white/45">
          <span>AXIS</span>
          <span id="live-coords" class="text-white/75">X:048.2 // Y:112.9</span>
        </div>

      </div>
    </main>

    <!-- Right Edge Vertical Scale Ruler (Matches reference 001 — ruler) -->
    <div class="hidden md:flex flex-col items-end gap-2.5 fixed right-6 top-1/2 -translate-y-1/2 z-20 pointer-events-none select-none">
      <div class="w-2 h-[1px] bg-white/25"></div>
      <div class="w-2 h-[1px] bg-white/25"></div>
      <div class="w-2 h-[1px] bg-white/25"></div>
      <div class="w-2 h-[1px] bg-white/25"></div>
      <div class="w-2 h-[1px] bg-white/25"></div>
      <div class="w-2 h-[1px] bg-white/25"></div>
      <div class="flex items-center gap-2 my-0.5">
        <span id="ruler-index" class="font-mono text-[10px] tracking-[0.14em] text-white/80">001</span>
        <div class="w-3.5 h-[1.5px] bg-nexusLime shadow-[0_0_8px_#D4FF00]"></div>
      </div>
      <div class="w-2 h-[1px] bg-white/25"></div>
      <div class="w-2 h-[1px] bg-white/25"></div>
      <div class="w-2 h-[1px] bg-white/25"></div>
      <div class="w-2 h-[1px] bg-white/25"></div>
      <div class="w-2 h-[1px] bg-white/25"></div>
      <div class="w-2 h-[1px] bg-white/25"></div>
    </div>

    <!-- BOTTOM TELEMETRY BAR & FOOTER CONTROLS -->
    <footer class="relative z-20 w-full flex flex-col lg:flex-row lg:items-end justify-between gap-6 pt-2">
      
      <!-- Left Telemetry Widget Cluster -->
      <div class="flex flex-wrap sm:flex-nowrap items-end gap-5 sm:gap-7">
        
        <!-- 1. Node Action Button & Architectural Crosshair -->
        <div class="hidden sm:flex flex-col items-center justify-between h-[118px] pr-1">
          <button
            onclick="pulseAnomalyBurst()"
            title="Trigger Quantum Pulse"
            class="w-9 h-9 rounded-full border border-white/15 bg-white/[0.02] hover:border-nexusLime hover:bg-nexusLime/10 flex items-center justify-center text-white/75 hover:text-nexusLime transition-all cursor-pointer">
            <!-- Four-loop node emblem -->
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.6" viewBox="0 0 24 24">
              <path d="M12 12c-2-2.5-5-2.5-5 0s3 2.5 5 0zm0 0c2-2.5 5-2.5 5 0s-3 2.5-5 0zm0 0c-2.5-2-2.5-5 0-5s2.5 3 0 5zm0 0c-2.5 2-2.5 5 0 5s2.5-3 0-5z"/>
            </svg>
          </button>

          <!-- Faint Crosshair Marker -->
          <div class="relative w-7 h-7 flex items-center justify-center opacity-35">
            <div class="w-full h-[1px] bg-white/50"></div>
            <div class="h-full w-[1px] bg-white/50 absolute"></div>
          </div>
        </div>

        <!-- 2. LATEST LOG Card -->
        <div class="flex flex-col justify-between w-full sm:w-[195px]">
          <div>
            <div class="flex items-center gap-1.5 font-mono text-[10px] tracking-[0.14em] text-nexusLime uppercase">
              <span class="w-1.5 h-1.5 rounded-full bg-nexusLime"></span>
              <span id="log-badge-label">LATEST LOG</span>
            </div>
            <p id="log-headline" class="mt-2 font-mono text-[11px] leading-[1.45] tracking-[0.06em] text-white/85 uppercase">
              QUANTUM SIGNATURE DETECTED NEAR IC 1101
            </p>
            <button
              onclick="openLogModal()"
              class="mt-2 inline-flex items-center gap-1 font-mono text-[10px] tracking-[0.14em] text-nexusLime hover:underline uppercase cursor-pointer">
              <span>VIEW LOG</span>
              <span>↗</span>
            </button>
          </div>

          <!-- Monochrome Metallic Wave Thumbnail -->
          <div
            onclick="openLogModal()"
            class="metallic-wave-thumb mt-3 h-10 w-full rounded-[2px] border border-white/15 cursor-pointer hover:border-nexusLime/60 transition-colors">
          </div>
        </div>

        <!-- 3. Vibrant Neon Acid-Lime Topographic Radar Square -->
        <div
          id="radar-widget"
          onclick="pulseAnomalyBurst()"
          title="Click to Ping Topographic Radar"
          class="relative w-[116px] h-[116px] sm:w-[122px] sm:h-[122px] bg-nexusLime rounded-[2px] shrink-0 overflow-hidden cursor-pointer group shadow-[0_0_30px_rgba(212,255,0,0.16)]">
          <canvas id="radar-canvas" class="w-full h-full block"></canvas>
          <!-- Center Crosshair -->
          <div class="absolute inset-0 flex items-center justify-center pointer-events-none">
            <div class="w-3 h-[1.5px] bg-black"></div>
            <div class="h-3 w-[1.5px] bg-black absolute"></div>
          </div>
        </div>

        <!-- 4. CURRENT STATUS / COSMIC SYNC STRENGTH Card -->
        <div class="flex flex-col justify-between h-[118px] min-w-[165px]">
          <div>
            <div class="flex items-center gap-1.5 font-mono text-[10px] tracking-[0.14em] text-nexusLime uppercase">
              <span class="w-1.5 h-1.5 rounded-full bg-nexusLime"></span>
              <span>CURRENT STATUS</span>
            </div>
            <div class="mt-1.5 font-mono text-[10px] tracking-[0.1em] text-white/60 uppercase">
              COSMIC SYNC STRENGTH
            </div>
            <div id="sync-percentage" class="mt-0.5 font-sans font-normal text-3xl sm:text-[34px] leading-none tracking-tight text-nexusBone">
              94%
            </div>
          </div>

          <!-- Animated Neon Lime Oscillating Waveform -->
          <div class="w-full h-7">
            <canvas id="waveform-canvas" class="w-full h-full block"></canvas>
          </div>
        </div>

      </div>

      <!-- Right Footer: Copyright & [OBSERVE] Interactive Trigger -->
      <div class="flex items-end justify-between lg:justify-end gap-8 sm:gap-12 pt-2 lg:pt-0">
        <div class="font-mono text-[9px] sm:text-[10px] leading-[1.5] tracking-[0.13em] text-white/45 uppercase">
          © 2026 NEXUS LABS<br />
          ALL RIGHTS RESERVED
        </div>

        <button
          id="observe-btn"
          onclick="toggleObservationMode()"
          class="font-mono text-xs sm:text-[13px] tracking-[0.16em] text-nexusLime hover:bg-nexusLime hover:text-black px-3 py-1.5 rounded-[2px] border border-transparent hover:border-nexusLime transition-all cursor-pointer uppercase">
          [OBSERVE]
        </button>
      </div>
    </footer>
  </div>

  <!-- EXPANDABLE RESEARCH ARCHIVE SECTION (Smoothly revealed below or when scrolling / clicking [OBSERVE]) -->
  <section id="archive-section" class="relative z-20 max-w-7xl mx-auto px-5 sm:px-9 lg:px-12 py-16 border-t border-white/[0.08]">
    <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-10">
      <div>
        <div class="flex items-center gap-2 font-mono text-[11px] tracking-[0.16em] text-nexusLime uppercase">
          <span class="w-2 h-2 rounded-full bg-nexusLime animate-pulse"></span>
          <span id="archive-mode-label">TELEMETRY ARCHIVE // LATEST TRANSMISSIONS</span>
        </div>
        <h2 class="mt-2 font-display text-4xl sm:text-5xl tracking-tight text-nexusBone uppercase">
          ACTIVE ANOMALY LOGS<span class="text-nexusLime">.</span>
        </h2>
      </div>

      <div class="flex items-center gap-3">
        <button
          onclick="switchFeedMode('latest')"
          class="px-4 py-2 rounded-full border border-white/15 font-mono text-[11px] tracking-[0.12em] uppercase hover:border-nexusLime transition-colors cursor-pointer">
          LATEST (04)
        </button>
        <button
          onclick="switchFeedMode('popular')"
          class="px-4 py-2 rounded-full border border-white/15 font-mono text-[11px] tracking-[0.12em] uppercase hover:border-nexusLime transition-colors cursor-pointer">
          POPULAR (04)
        </button>
      </div>
    </div>

    <!-- Dynamic Grid of Telemetry Cards -->
    <div id="archive-cards-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-5">
      <!-- Populated dynamically via JS -->
    </div>
  </section>

  <!-- ===================================================================== -->
  <!-- INTERACTIVE OVERLAYS & MODALS                                         -->
  <!-- ===================================================================== -->

  <!-- 1. iOS SPOTLIGHT COMMAND & SEARCH MODAL (⌘K) -->
  <div id="search-modal" class="fixed inset-0 z-50 hidden items-start justify-center pt-20 sm:pt-28 px-4 modal-backdrop" onclick="closeSearchSpotlight(event)">
    <div class="w-full max-w-2xl rounded-3xl bg-[#111116]/90 border border-white/15 shadow-[0_24px_80px_rgba(0,0,0,0.85)] overflow-hidden backdrop-blur-2xl" onclick="event.stopPropagation()">
      <!-- Search Input Bar -->
      <div class="flex items-center gap-3.5 px-5 py-4 border-b border-white/10">
        <svg class="w-5 h-5 text-nexusLime shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <circle cx="11" cy="11" r="7.5"></circle>
          <path stroke-linecap="round" d="M20 20l-3.8-3.8"></path>
        </svg>
        <input
          id="spotlight-input"
          type="text"
          oninput="filterSpotlightResults(this.value)"
          placeholder="Search anomalies, modules, IC 1101, NX-01..."
          class="w-full bg-transparent text-white placeholder-white/40 text-sm sm:text-base outline-none font-sans"
        />
        <button onclick="closeSearchSpotlight()" class="font-mono text-[11px] text-white/50 hover:text-white px-2 py-1 rounded bg-white/5 border border-white/10 cursor-pointer">
          ESC
        </button>
      </div>

      <!-- Quick Filter Tags -->
      <div class="px-5 py-2.5 bg-white/[0.02] border-b border-white/[0.06] flex items-center gap-2 overflow-x-auto">
        <span class="font-mono text-[10px] text-white/40 uppercase mr-1">QUICK:</span>
        <button onclick="setSpotlightQuery('NX-01')" class="px-2.5 py-1 rounded-full bg-white/5 hover:bg-nexusLime hover:text-black font-mono text-[10px] text-white/75 transition-colors cursor-pointer">NX-01</button>
        <button onclick="setSpotlightQuery('IC 1101')" class="px-2.5 py-1 rounded-full bg-white/5 hover:bg-nexusLime hover:text-black font-mono text-[10px] text-white/75 transition-colors cursor-pointer">IC 1101</button>
        <button onclick="setSpotlightQuery('MODULE 002')" class="px-2.5 py-1 rounded-full bg-white/5 hover:bg-nexusLime hover:text-black font-mono text-[10px] text-white/75 transition-colors cursor-pointer">MODULE 002</button>
        <button onclick="setSpotlightQuery('PRISM')" class="px-2.5 py-1 rounded-full bg-white/5 hover:bg-nexusLime hover:text-black font-mono text-[10px] text-white/75 transition-colors cursor-pointer">PRISM AURA</button>
      </div>

      <!-- Results List -->
      <div id="spotlight-results" class="max-h-[340px] overflow-y-auto divide-y divide-white/[0.06]">
        <!-- Populated dynamically -->
      </div>
    </div>
  </div>

  <!-- 2. TECHNICAL MENU + DRAWER -->
  <div id="menu-drawer" class="fixed inset-0 z-50 hidden justify-end modal-backdrop" onclick="toggleMenuDrawer(false)">
    <div class="w-full max-w-md h-full bg-[#09090D] border-l border-white/12 p-7 sm:p-10 flex flex-col justify-between" onclick="event.stopPropagation()">
      <div>
        <div class="flex items-center justify-between pb-6 border-b border-white/10">
          <span class="font-brand font-bold text-sm tracking-[0.16em] text-nexusBone">NEXUS LABS // NAV</span>
          <button onclick="toggleMenuDrawer(false)" class="font-mono text-xs text-nexusLime hover:text-white tracking-[0.14em] cursor-pointer">
            [CLOSE ×]
          </button>
        </div>

        <nav class="mt-8 flex flex-col gap-5">
          <a href="#hero-stage" onclick="toggleMenuDrawer(false)" class="group flex items-baseline justify-between border-b border-white/[0.06] pb-3">
            <span class="font-display text-3xl tracking-wide text-nexusBone group-hover:text-nexusLime transition-colors">01. OBSERVATORY HUD</span>
            <span class="font-mono text-[10px] text-white/40">ACTIVE</span>
          </a>
          <a href="#archive-section" onclick="toggleMenuDrawer(false)" class="group flex items-baseline justify-between border-b border-white/[0.06] pb-3">
            <span class="font-display text-3xl tracking-wide text-nexusBone group-hover:text-nexusLime transition-colors">02. ANOMALY ARCHIVE</span>
            <span class="font-mono text-[10px] text-white/40">08 LOGS</span>
          </a>
          <button onclick="toggleMenuDrawer(false); openLogModal();" class="group flex items-baseline justify-between border-b border-white/[0.06] pb-3 text-left cursor-pointer">
            <span class="font-display text-3xl tracking-wide text-nexusBone group-hover:text-nexusLime transition-colors">03. QUANTUM TELEMETRY</span>
            <span class="font-mono text-[10px] text-nexusLime">94% SYNC</span>
          </button>
          <button onclick="toggleMenuDrawer(false); toggleProfileModal(true);" class="group flex items-baseline justify-between border-b border-white/[0.06] pb-3 text-left cursor-pointer">
            <span class="font-display text-3xl tracking-wide text-nexusBone group-hover:text-nexusLime transition-colors">04. CLEARANCE ID</span>
            <span class="font-mono text-[10px] text-white/40">LEVEL 05</span>
          </button>
        </nav>
      </div>

      <div class="p-4 rounded-xl bg-white/[0.03] border border-white/10 font-mono text-[11px] leading-relaxed text-white/65">
        <div class="text-nexusLime mb-1">● SYSTEM DIAGNOSTICS NOMINAL</div>
        DEEP SPACE INTERFEROMETER LOCKED ON SECTOR IC 1101. PRISMATIC RADIATION WITHIN SAFE CONTAINMENT.
      </div>
    </div>
  </div>

  <!-- 3. RESEARCHER PROFILE MODAL -->
  <div id="profile-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 modal-backdrop" onclick="toggleProfileModal(false)">
    <div class="w-full max-w-md rounded-2xl bg-[#0C0C10] border border-white/15 p-6 sm:p-7 shadow-2xl" onclick="event.stopPropagation()">
      <div class="flex items-center justify-between pb-4 border-b border-white/10">
        <div class="flex items-center gap-3">
          <div class="w-11 h-11 rounded-full bg-gradient-to-tr from-cyan-500 via-fuchsia-500 to-nexusLime p-[1.5px]">
            <div class="w-full h-full rounded-full bg-black flex items-center justify-center font-brand font-bold text-xs text-white">
              NX
            </div>
          </div>
          <div>
            <h3 class="font-mono text-xs font-bold tracking-[0.14em] text-white uppercase">DR. ARIS VANCE</h3>
            <p class="font-mono text-[10px] text-nexusLime tracking-[0.12em]">LEAD ASTRO-PHYSICIST // LVL 05</p>
          </div>
        </div>
        <button onclick="toggleProfileModal(false)" class="font-mono text-xs text-white/50 hover:text-white cursor-pointer">[×]</button>
      </div>

      <div class="mt-5 space-y-3 font-mono text-[11px]">
        <div class="flex justify-between py-2 border-b border-white/[0.06]">
          <span class="text-white/45">ASSIGNED MODULE</span>
          <span class="text-white">RESEARCH MODULE 002</span>
        </div>
        <div class="flex justify-between py-2 border-b border-white/[0.06]">
          <span class="text-white/45">OBSERVED SUBJECT</span>
          <span class="text-nexusLime">OBJECT: NX-01</span>
        </div>
        <div class="flex justify-between py-2 border-b border-white/[0.06]">
          <span class="text-white/45">NEURAL SYNC QUOTA</span>
          <span class="text-white">94.2% OPTIMAL</span>
        </div>
      </div>

      <div class="mt-6 flex items-center justify-end gap-3">
        <button onclick="toggleProfileModal(false); pulseAnomalyBurst();" class="w-full py-2.5 rounded-full bg-nexusLime text-black font-mono text-[11px] font-bold tracking-[0.14em] uppercase hover:opacity-90 transition-opacity cursor-pointer">
          RECALIBRATE SENSOR ARRAY
        </button>
      </div>
    </div>
  </div>

  <!-- 4. DETAILED QUANTUM LOG MODAL -->
  <div id="log-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 modal-backdrop" onclick="closeLogModal()">
    <div class="w-full max-w-xl rounded-2xl bg-[#0B0B0F] border border-white/15 p-6 sm:p-8 shadow-2xl" onclick="event.stopPropagation()">
      <div class="flex items-center justify-between">
        <span id="modal-log-tag" class="font-mono text-[10px] tracking-[0.16em] text-nexusLime uppercase">● TELEMETRY LOG // NX-01</span>
        <button onclick="closeLogModal()" class="font-mono text-xs text-white/50 hover:text-white cursor-pointer">[CLOSE ×]</button>
      </div>

      <h3 id="modal-log-title" class="mt-3 font-display text-3xl sm:text-4xl tracking-wide text-nexusBone uppercase">
        QUANTUM SIGNATURE DETECTED NEAR IC 1101
      </h3>

      <p id="modal-log-body" class="mt-4 text-sm leading-relaxed text-white/75">
        Spectral interferometry captured an ascending humanoid-scale thermal & chromatic plasma wake exhibiting non-baryonic harmonic resonance. Upward prismatic luminescence spans 380nm to 740nm simultaneously without thermal dissipation.
      </p>

      <div class="mt-5 grid grid-cols-3 gap-3 p-3.5 rounded-xl bg-white/[0.03] border border-white/10 font-mono text-[10px]">
        <div>
          <span class="text-white/40 block">COORDINATES</span>
          <span id="modal-log-coord" class="text-white mt-0.5 block">RA 15h 10m 56s</span>
        </div>
        <div>
          <span class="text-white/40 block">SYNC INDEX</span>
          <span id="modal-log-sync" class="text-nexusLime mt-0.5 block">94.0% LOCK</span>
        </div>
        <div>
          <span class="text-white/40 block">CLASSIFICATION</span>
          <span class="text-white mt-0.5 block">COGNITIVE-IV</span>
        </div>
      </div>

      <div class="mt-6 flex justify-between items-center">
        <button onclick="closeLogModal(); toggleObservationMode();" class="font-mono text-[11px] tracking-[0.14em] text-nexusLime hover:underline uppercase cursor-pointer">
          ACTIVATE LIVE OBSERVATION →
        </button>
        <button onclick="closeLogModal()" class="px-5 py-2 rounded-full ios-glass-pill font-mono text-[11px] text-white uppercase cursor-pointer">
          DONE
        </button>
      </div>
    </div>
  </div>

  <!-- Toast Notification Pill -->
  <div id="hud-toast" class="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 pointer-events-none opacity-0 translate-y-3 transition-all duration-300">
    <div class="ios-glass-pill px-4 py-2 rounded-full flex items-center gap-2.5 font-mono text-[11px] tracking-[0.12em] text-white">
      <span class="w-2 h-2 rounded-full bg-nexusLime"></span>
      <span id="hud-toast-text">TELEMETRY UPDATED</span>
    </div>
  </div>

  <script>
    // =========================================================================
    // DATA STORE: LATEST & POPULAR RESEARCH LOGS
    // =========================================================================
    const telemetryData = {
      latest: {
        module: '002',
        badge: 'LATEST LOG',
        headline: 'QUANTUM SIGNATURE DETECTED NEAR IC 1101',
        sync: '94%',
        calloutCode: 'OBJECT: NX-01 //',
        calloutTitle: 'COGNITIVE ANOMALY',
        ruler: '001',
        modalBody: 'Spectral interferometry captured an ascending humanoid-scale chromatic plasma wake exhibiting non-baryonic harmonic resonance near galaxy IC 1101. Prismatic vertical filaments remain phase-locked at 94% coherence.',
        modalCoord: 'RA 15h 10m 56s',
        logs: [
          {
            id: 'NX-01',
            tag: 'LATEST // 04M AGO',
            title: 'QUANTUM SIGNATURE DETECTED NEAR IC 1101',
            sync: '94%',
            coord: 'RA 15h 10m 56s',
            desc: 'Prismatic upward plasma trail measured at 14.2 TeV coherence with zero gravitational drag.'
          },
          {
            id: 'NX-02',
            tag: 'LATEST // 19M AGO',
            title: 'CHROMATIC FLAME DISPERSION IN VACUUM CHAMBER',
            sync: '89%',
            coord: 'SEC-09 // NODE B',
            desc: 'Multi-wavelength photonic cascade streaming vertically from dark-matter core silhouette.'
          },
          {
            id: 'NX-03',
            tag: 'LATEST // 42M AGO',
            title: 'SUB-HARMONIC PHASE SHIFT IN ORBITAL RING 04',
            sync: '91%',
            coord: 'DEC +05° 44′ 41″',
            desc: 'Diagonal laser interferometry detected micro-lensing across inner containment perimeter.'
          },
          {
            id: 'NX-04',
            tag: 'LATEST // 01H AGO',
            title: 'DARK SILHOUETTE TELEMETRY SYNCHRONIZATION',
            sync: '96%',
            coord: 'CORE // 002',
            desc: 'Luminous particulate droplets suspended along vertical boundary layer of Subject NX-01.'
          }
        ]
      },
      popular: {
        module: '004',
        badge: 'POPULAR LOG',
        headline: 'PRISMATIC ASCENSION EVENT IN SECTOR 09',
        sync: '99%',
        calloutCode: 'OBJECT: NX-07 //',
        calloutTitle: 'SINGULARITY WAKE',
        ruler: '007',
        modalBody: 'Most-cited Nexus Labs observation: full-spectrum iridescent ionization envelope surrounding an unidentified levitating form. Sync strength peaked at 99% during solar eclipse alignment.',
        modalCoord: 'RA 18h 36m 56s',
        logs: [
          {
            id: 'NX-07',
            tag: 'POPULAR // 14.8K VIEWS',
            title: 'PRISMATIC ASCENSION EVENT IN SECTOR 09',
            sync: '99%',
            coord: 'RA 18h 36m 56s',
            desc: 'Peak harmonic resonance achieved across all seven chromatic emission bands simultaneously.'
          },
          {
            id: 'NX-09',
            tag: 'POPULAR // 11.2K VIEWS',
            title: 'ZERO-POINT PHOTON DRIP PHENOMENON',
            sync: '97%',
            coord: 'CHAMBER 01',
            desc: 'High-speed capture of luminous micro-beads cascading down silhouette perimeter.'
          },
          {
            id: 'NX-12',
            tag: 'POPULAR // 9.4K VIEWS',
            title: 'IC 1101 HALO GRAVITATIONAL ECHO',
            sync: '92%',
            coord: 'DEEP FIELD // 11',
            desc: 'Echo pulse returned 0.004 seconds prior to transmission, indicating temporal curvature.'
          },
          {
            id: 'NX-15',
            tag: 'POPULAR // 8.1K VIEWS',
            title: 'NEURAL INTERFACE RESONANCE BENCHMARK',
            sync: '95%',
            coord: 'LAB NODE 05',
            desc: 'Direct cognitive telemetry bridge established with Research Module 002.'
          }
        ]
      }
    };

    let currentMode = 'latest';
    let observationMode = false;
    let burstEnergy = 0;
    let mouse = { x: 0.5, y: 0.5, targetX: 0.5, targetY: 0.5 };

    // =========================================================================
    // UI INTERACTION CONTROLLERS
    // =========================================================================
    function showToast(message) {
      const toast = document.getElementById('hud-toast');
      const text = document.getElementById('hud-toast-text');
      text.textContent = message;
      toast.classList.remove('opacity-0', 'translate-y-3');
      toast.classList.add('opacity-100', 'translate-y-0');
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => {
        toast.classList.add('opacity-0', 'translate-y-3');
        toast.classList.remove('opacity-100', 'translate-y-0');
      }, 2400);
    }

    function switchFeedMode(mode) {
      currentMode = mode;
      const data = telemetryData[mode];

      // Toggle Pill Styles
      const tabLatest = document.getElementById('tab-latest');
      const tabPopular = document.getElementById('tab-popular');
      const dotLatest = document.getElementById('dot-latest');
      const dotPopular = document.getElementById('dot-popular');

      if (mode === 'latest') {
        tabLatest.classList.add('tab-pill-active');
        tabLatest.classList.remove('text-white/55');
        dotLatest.classList.add('bg-nexusLime', 'shadow-[0_0_8px_#D4FF00]');
        dotLatest.classList.remove('bg-transparent');

        tabPopular.classList.remove('tab-pill-active');
        tabPopular.classList.add('text-white/55');
        dotPopular.classList.remove('bg-nexusLime', 'shadow-[0_0_8px_#D4FF00]');
        dotPopular.classList.add('bg-transparent');
      } else {
        tabPopular.classList.add('tab-pill-active');
        tabPopular.classList.remove('text-white/55');
        dotPopular.classList.add('bg-nexusLime', 'shadow-[0_0_8px_#D4FF00]');
        dotPopular.classList.remove('bg-transparent');

        tabLatest.classList.remove('tab-pill-active');
        tabLatest.classList.add('text-white/55');
        dotLatest.classList.remove('bg-nexusLime', 'shadow-[0_0_8px_#D4FF00]');
        dotLatest.classList.add('bg-transparent');
      }

      // Update HUD text elements
      document.getElementById('module-number').textContent = data.module;
      document.getElementById('log-badge-label').textContent = data.badge;
      document.getElementById('log-headline').textContent = data.headline;
      document.getElementById('sync-percentage').textContent = data.sync;
      document.getElementById('callout-code').textContent = data.calloutCode;
      document.getElementById('callout-title').textContent = data.calloutTitle;
      document.getElementById('ruler-index').textContent = data.ruler;
      document.getElementById('archive-mode-label').textContent =
        `TELEMETRY ARCHIVE // ${mode.toUpperCase()} TRANSMISSIONS`;

      renderArchiveCards();
      pulseAnomalyBurst();
      showToast(`SWITCHED TO ${mode.toUpperCase()} FEED`);
    }

    function renderArchiveCards() {
      const grid = document.getElementById('archive-cards-grid');
      const logs = telemetryData[currentMode].logs;
      grid.innerHTML = logs.map(log => `
        <article
          onclick="openSpecificLog('${log.id}')"
          class="group rounded-xl bg-white/[0.025] hover:bg-white/[0.05] border border-white/10 hover:border-nexusLime/60 p-5 flex flex-col justify-between transition-all cursor-pointer">
          <div>
            <div class="flex items-center justify-between font-mono text-[10px] tracking-[0.12em]">
              <span class="text-nexusLime">${log.tag}</span>
              <span class="text-white/45">${log.id}</span>
            </div>
            <h3 class="mt-3 font-mono text-xs font-bold leading-relaxed tracking-[0.06em] text-nexusBone group-hover:text-white uppercase">
              ${log.title}
            </h3>
            <p class="mt-2.5 text-xs leading-relaxed text-white/55">
              ${log.desc}
            </p>
          </div>
          <div class="mt-5 pt-3 border-t border-white/[0.07] flex items-center justify-between font-mono text-[10px]">
            <span class="text-white/45">${log.coord}</span>
            <span class="text-nexusLime">SYNC ${log.sync} ↗</span>
          </div>
        </article>
      `).join('');
    }

    function pulseAnomalyBurst() {
      burstEnergy = 1.0;
    }

    function toggleObservationMode() {
      observationMode = !observationMode;
      const btn = document.getElementById('observe-btn');
      if (observationMode) {
        btn.textContent = '[OBSERVING ●]';
        btn.classList.add('bg-nexusLime', 'text-black', 'font-bold');
        burstEnergy = 1.2;
        showToast('DEEP OBSERVATION MODE ENGAGED');
        document.getElementById('archive-section').scrollIntoView({ behavior: 'smooth' });
      } else {
        btn.textContent = '[OBSERVE]';
        btn.classList.remove('bg-nexusLime', 'text-black', 'font-bold');
        showToast('STANDARD HUD TELEMETRY');
      }
    }

    // Spotlight Search Modal Logic
    function openSearchSpotlight() {
      const modal = document.getElementById('search-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      const input = document.getElementById('spotlight-input');
      input.value = '';
      filterSpotlightResults('');
      setTimeout(() => input.focus(), 40);
    }

    function closeSearchSpotlight(e) {
      if (e && e.target !== document.getElementById('search-modal')) return;
      const modal = document.getElementById('search-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function setSpotlightQuery(q) {
      const input = document.getElementById('spotlight-input');
      input.value = q;
      filterSpotlightResults(q);
      input.focus();
    }

    function filterSpotlightResults(query) {
      const allLogs = [...telemetryData.latest.logs, ...telemetryData.popular.logs];
      const q = query.trim().toLowerCase();
      const filtered = q
        ? allLogs.filter(item =>
            item.title.toLowerCase().includes(q) ||
            item.id.toLowerCase().includes(q) ||
            item.desc.toLowerCase().includes(q) ||
            item.coord.toLowerCase().includes(q)
          )
        : allLogs.slice(0, 5);

      const container = document.getElementById('spotlight-results');
      if (!filtered.length) {
        container.innerHTML = `
          <div class="p-8 text-center font-mono text-xs text-white/45">
            NO TELEMETRY MATCHES FOR "${query.toUpperCase()}"
          </div>`;
        return;
      }

      container.innerHTML = filtered.map(item => `
        <button
          onclick="closeSearchSpotlight(); openSpecificLog('${item.id}');"
          class="w-full px-5 py-3.5 text-left hover:bg-white/[0.05] flex items-center justify-between gap-4 transition-colors cursor-pointer">
          <div>
            <div class="flex items-center gap-2 font-mono text-[10px] text-nexusLime">
              <span>${item.id}</span>
              <span class="text-white/30">•</span>
              <span class="text-white/50">${item.coord}</span>
            </div>
            <div class="mt-0.5 font-mono text-xs text-white">${item.title}</div>
          </div>
          <span class="font-mono text-[10px] text-white/50 shrink-0">${item.sync} ↗</span>
        </button>
      `).join('');
    }

    function triggerVoiceScan() {
      pulseAnomalyBurst();
      showToast('LISTENING FOR VOICE TELEMETRY QUERY...');
      setTimeout(() => {
        openSearchSpotlight();
        setSpotlightQuery('IC 1101');
      }, 650);
    }

    // Drawer & Modals
    function toggleMenuDrawer(open) {
      const drawer = document.getElementById('menu-drawer');
      if (open) {
        drawer.classList.remove('hidden');
        drawer.classList.add('flex');
      } else {
        drawer.classList.add('hidden');
        drawer.classList.remove('flex');
      }
    }

    function toggleProfileModal(open) {
      const modal = document.getElementById('profile-modal');
      if (open) {
        modal.classList.remove('hidden');
        modal.classList.add('flex');
      } else {
        modal.classList.add('hidden');
        modal.classList.remove('flex');
      }
    }

    function openBrandModal() {
      pulseAnomalyBurst();
      showToast('NEXUS SYSTEMS // MODULE 002 ONLINE');
    }

    function openLogModal() {
      const data = telemetryData[currentMode];
      document.getElementById('modal-log-tag').textContent = `● ${data.badge} // ${data.calloutCode.replace('//', '')}`;
      document.getElementById('modal-log-title').textContent = data.headline;
      document.getElementById('modal-log-body').textContent = data.modalBody;
      document.getElementById('modal-log-coord').textContent = data.modalCoord;
      document.getElementById('modal-log-sync').textContent = `${data.sync} LOCK`;

      const modal = document.getElementById('log-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function openSpecificLog(id) {
      const allLogs = [...telemetryData.latest.logs, ...telemetryData.popular.logs];
      const found = allLogs.find(l => l.id === id);
      if (!found) return;

      document.getElementById('modal-log-tag').textContent = `● TELEMETRY ARCHIVE // ${found.id}`;
      document.getElementById('modal-log-title').textContent = found.title;
      document.getElementById('modal-log-body').textContent = found.desc + ' Full spectral telemetry verified by Nexus Labs deep-space array.';
      document.getElementById('modal-log-coord').textContent = found.coord;
      document.getElementById('modal-log-sync').textContent = `${found.sync} LOCK`;

      const modal = document.getElementById('log-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeLogModal() {
      const modal = document.getElementById('log-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // Keyboard shortcut ⌘K / Ctrl+K & ESC
    window.addEventListener('keydown', (e) => {
      if ((e.metaKey || e.ctrlKey) && e.key.toLowerCase() === 'k') {
        e.preventDefault();
        openSearchSpotlight();
      } else if (e.key === 'Escape') {
        closeSearchSpotlight();
        toggleMenuDrawer(false);
        toggleProfileModal(false);
        closeLogModal();
      }
    });

    // Track mouse for parallax & live coordinates
    window.addEventListener('mousemove', (e) => {
      mouse.targetX = e.clientX / window.innerWidth;
      mouse.targetY = e.clientY / window.innerHeight;
      const coordEl = document.getElementById('live-coords');
      if (coordEl) {
        const rx = (mouse.targetX * 180).toFixed(1).padStart(5, '0');
        const ry = (mouse.targetY * 360).toFixed(1).padStart(5, '0');
        coordEl.textContent = `X:${rx} // Y:${ry}`;
      }
    });

    // =========================================================================
    // CANVAS 1: PRISMATIC ASCENSION SILHOUETTE & ORBITAL HUD GEOMETRY
    // =========================================================================
    const canvas = document.getElementById('nexus-canvas');
    const ctx = canvas.getContext('2d');

    let cw = 0, ch = 0, dpr = 1;
    const flameStrands = [];
    const dripParticles = [];

    function resizeMainCanvas() {
      dpr = Math.min(window.devicePixelRatio || 1, 2);
      cw = canvas.clientWidth;
      ch = canvas.clientHeight;
      canvas.width = cw * dpr;
      canvas.height = ch * dpr;
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    }

    // Initialize prismatic flame ribbons & cascading stardust beads
    function initPrismaticParticles() {
      flameStrands.length = 0;
      dripParticles.length = 0;

      const hues = [185, 275, 325, 42, 145, 210, 15, 295];
      for (let i = 0; i < 68; i++) {
        flameStrands.push({
          offsetX: (Math.random() - 0.5) * 150,
          width: 4 + Math.random() * 14,
          speed: 0.8 + Math.random() * 1.4,
          phase: Math.random() * Math.PI * 2,
          amp: 4 + Math.random() * 10,
          hue: hues[i % hues.length],
          alpha: 0.14 + Math.random() * 0.22
        });
      }

      for (let i = 0; i < 150; i++) {
        dripParticles.push({
          relX: (Math.random() - 0.5) * 145,
          relY: -60 + Math.random() * 340,
          vy: 0.35 + Math.random() * 0.95,
          size: 0.8 + Math.random() * 1.9,
          hue: hues[Math.floor(Math.random() * hues.length)],
          twinkle: Math.random() * Math.PI * 2
        });
      }
    }

    // Helper: Draw Humanoid Ascending Silhouette Path centered at (cx, cy)
    function traceSilhouettePath(ctx, cx, cy, scale) {
      ctx.beginPath();
      // Head dome
      ctx.arc(cx, cy - 155 * scale, 22 * scale, Math.PI, 0, false);
      // Neck & Right Shoulder
      ctx.lineTo(cx + 24 * scale, cy - 128 * scale);
      ctx.quadraticCurveTo(cx + 62 * scale, cy - 120 * scale, cx + 68 * scale, cy - 75 * scale);
      // Right Arm hanging slightly outward
      ctx.lineTo(cx + 76 * scale, cy + 12 * scale);
      ctx.quadraticCurveTo(cx + 72 * scale, cy + 28 * scale, cx + 60 * scale, cy + 22 * scale);
      ctx.lineTo(cx + 46 * scale, cy - 45 * scale);
      // Right Torso & Hip
      ctx.lineTo(cx + 40 * scale, cy + 35 * scale);
      // Right Leg (slightly trailing)
      ctx.lineTo(cx + 34 * scale, cy + 175 * scale);
      ctx.quadraticCurveTo(cx + 22 * scale, cy + 190 * scale, cx + 10 * scale, cy + 182 * scale);
      ctx.lineTo(cx + 4 * scale, cy + 62 * scale);
      // Inner Crotch to Left Leg
      ctx.lineTo(cx - 5 * scale, cy + 62 * scale);
      ctx.lineTo(cx - 12 * scale, cy + 188 * scale);
      ctx.quadraticCurveTo(cx - 25 * scale, cy + 195 * scale, cx - 34 * scale, cy + 178 * scale);
      // Left Hip & Torso
      ctx.lineTo(cx - 40 * scale, cy + 35 * scale);
      ctx.lineTo(cx - 46 * scale, cy - 45 * scale);
      // Left Arm
      ctx.lineTo(cx - 60 * scale, cy + 20 * scale);
      ctx.quadraticCurveTo(cx - 72 * scale, cy + 25 * scale, cx - 75 * scale, cy + 8 * scale);
      ctx.lineTo(cx - 66 * scale, cy - 75 * scale);
      // Left Shoulder & Neck
      ctx.quadraticCurveTo(cx - 60 * scale, cy - 120 * scale, cx - 24 * scale, cy - 128 * scale);
      ctx.closePath();
    }

    function renderMainScene(time) {
      const t = time * 0.001;
      mouse.x += (mouse.targetX - mouse.x) * 0.06;
      mouse.y += (mouse.targetY - mouse.y) * 0.06;
      burstEnergy *= 0.96;

      ctx.clearRect(0, 0, cw, ch);

      // Anchor silhouette on right side on desktop, centered-lower on mobile
      const isDesktop = cw >= 1024;
      const parallaxX = (mouse.x - 0.5) * 26;
      const parallaxY = (mouse.y - 0.5) * 18;
      const anchorX = (isDesktop ? cw * 0.70 : cw * 0.52) + parallaxX;
      const anchorY = (isDesktop ? ch * 0.51 : ch * 0.62) + parallaxY;
      const scale = isDesktop ? Math.min(cw / 1380, 1.12) : 0.72;

      // 1. Subtle Ambient Radial Glow Behind Figure
      const bgGlow = ctx.createRadialGradient(anchorX, anchorY - 50 * scale, 10, anchorX, anchorY, 340 * scale);
      bgGlow.addColorStop(0, `rgba(195, 140, 255, ${0.12 + burstEnergy * 0.12})`);
      bgGlow.addColorStop(0.45, 'rgba(65, 210, 220, 0.04)');
      bgGlow.addColorStop(1, 'rgba(6, 6, 8, 0)');
      ctx.fillStyle = bgGlow;
      ctx.fillRect(0, 0, cw, ch);

      // 2. Architectural Orbital HUD Rings & Crosshairs
      ctx.save();
      ctx.translate(anchorX, anchorY - 10 * scale);

      // Outer dashed circle
      ctx.save();
      ctx.rotate(t * 0.05);
      ctx.beginPath();
      ctx.setLineDash([2, 4]);
      ctx.arc(0, 0, 215 * scale, 0, Math.PI * 2);
      ctx.strokeStyle = 'rgba(212, 255, 0, 0.24)';
      ctx.lineWidth = 1;
      ctx.stroke();
      ctx.restore();

      // Inner solid technical ring
      ctx.beginPath();
      ctx.arc(0, 0, 162 * scale, 0, Math.PI * 2);
      ctx.strokeStyle = 'rgba(255, 255, 255, 0.08)';
      ctx.lineWidth = 1;
      ctx.stroke();

      // Horizontal & vertical technical cross-lines
      ctx.beginPath();
      ctx.moveTo(-360 * scale, 0);
      ctx.lineTo(270 * scale, 0);
      ctx.moveTo(-185 * scale, -180 * scale);
      ctx.lineTo(-185 * scale, 195 * scale);
      ctx.strokeStyle = 'rgba(255, 255, 255, 0.06)';
      ctx.stroke();

      // Glowing white node on right orbital perimeter
      ctx.beginPath();
      ctx.arc(215 * scale, 0, 3.2, 0, Math.PI * 2);
      ctx.fillStyle = '#FFFFFF';
      ctx.fill();
      ctx.restore();

      // 3. Upward Streaming Iridescent Prismatic Plasma Flames
      ctx.save();
      ctx.globalCompositeOperation = 'screen';

      const boost = observationMode ? 1.35 : 1.0 + burstEnergy * 0.5;

      flameStrands.forEach((s) => {
        const sx = anchorX + s.offsetX * scale;
        const baseRise = Math.abs(s.offsetX) < 35 ? 210 * scale : 135 * scale;
        const bottomY = anchorY + (Math.abs(s.offsetX) * 0.35) * scale;
        const topY = anchorY - baseRise - (ch * 0.34);

        const grad = ctx.createLinearGradient(sx, bottomY, sx, topY);
        const hueShift = (s.hue + t * 28) % 360;
        grad.addColorStop(0, `hsla(${hueShift}, 95%, 65%, 0)`);
        grad.addColorStop(0.28, `hsla(${hueShift}, 95%, 68%, ${s.alpha * boost})`);
        grad.addColorStop(0.55, `hsla(${(hueShift + 55) % 360}, 92%, 62%, ${s.alpha * 1.15 * boost})`);
        grad.addColorStop(0.85, `hsla(${(hueShift + 120) % 360}, 85%, 55%, ${s.alpha * 0.55})`);
        grad.addColorStop(1, 'rgba(0, 0, 0, 0)');

        ctx.beginPath();
        ctx.moveTo(sx - s.width * scale, bottomY);

        const steps = 10;
        for (let step = 0; step <= steps; step++) {
          const p = step / steps;
          const y = bottomY + (topY - bottomY) * p;
          const wave = Math.sin(p * 5 - t * s.speed * 2.5 + s.phase) * s.amp * scale * (0.4 + p * 0.8);
          const taper = 1 - p * 0.25;
          ctx.lineTo(sx + wave - s.width * scale * taper, y);
        }
        for (let step = steps; step >= 0; step--) {
          const p = step / steps;
          const y = bottomY + (topY - bottomY) * p;
          const wave = Math.sin(p * 5 - t * s.speed * 2.5 + s.phase) * s.amp * scale * (0.4 + p * 0.8);
          const taper = 1 - p * 0.25;
          ctx.lineTo(sx + wave + s.width * scale * taper, y);
        }
        ctx.closePath();
        ctx.fillStyle = grad;
        ctx.fill();
      });

      // Intense golden-white crown halo around head
      const crownGlow = ctx.createRadialGradient(
        anchorX, anchorY - 150 * scale, 4 * scale,
        anchorX, anchorY - 150 * scale, 88 * scale
      );
      crownGlow.addColorStop(0, 'rgba(255, 250, 220, 0.92)');
      crownGlow.addColorStop(0.35, 'rgba(255, 215, 110, 0.45)');
      crownGlow.addColorStop(0.7, 'rgba(220, 90, 255, 0.2)');
      crownGlow.addColorStop(1, 'rgba(0, 0, 0, 0)');
      ctx.fillStyle = crownGlow;
      ctx.beginPath();
      ctx.arc(anchorX, anchorY - 150 * scale, 88 * scale, 0, Math.PI * 2);
      ctx.fill();

      ctx.restore();

      // 4. Pitch-Black Ascending Humanoid Core Silhouette + Prismatic Rim
      ctx.save();
      traceSilhouettePath(ctx, anchorX, anchorY, scale);
      ctx.fillStyle = '#050507';
      ctx.fill();

      // Iridescent rim light along silhouette edge
      const rimGrad = ctx.createLinearGradient(anchorX - 70 * scale, anchorY - 170 * scale, anchorX + 70 * scale, anchorY + 180 * scale);
      rimGrad.addColorStop(0, 'rgba(110, 245, 255, 0.85)');
      rimGrad.addColorStop(0.35, 'rgba(255, 235, 150, 0.9)');
      rimGrad.addColorStop(0.7, 'rgba(240, 95, 220, 0.75)');
      rimGrad.addColorStop(1, 'rgba(212, 255, 0, 0.65)');
      ctx.strokeStyle = rimGrad;
      ctx.lineWidth = 1.6 * scale;
      ctx.stroke();

      // Subtle horizontal visor bands on head (matches reference image)
      ctx.strokeStyle = 'rgba(255, 255, 255, 0.55)';
      ctx.lineWidth = 1;
      ctx.beginPath();
      ctx.moveTo(anchorX - 18 * scale, anchorY - 162 * scale);
      ctx.lineTo(anchorX + 18 * scale, anchorY - 162 * scale);
      ctx.moveTo(anchorX - 20 * scale, anchorY - 157 * scale);
      ctx.lineTo(anchorX + 20 * scale, anchorY - 157 * scale);
      ctx.stroke();
      ctx.restore();

      // 5. Cascading Luminous Stardust Droplets & Vertical Filaments
      ctx.save();
      ctx.globalCompositeOperation = 'screen';
      dripParticles.forEach((p) => {
        p.relY += p.vy * (observationMode ? 1.5 : 1.0);
        if (p.relY > 210) {
          p.relY = -125 + Math.random() * 60;
        }
        const px = anchorX + p.relX * scale;
        const py = anchorY + p.relY * scale;
        const alpha = 0.35 + 0.55 * Math.sin(t * 4 + p.twinkle);

        // Vertical micro-filament tail
        ctx.beginPath();
        ctx.moveTo(px, py - 14 * scale);
        ctx.lineTo(px, py);
        ctx.strokeStyle = `hsla(${p.hue}, 90%, 72%, ${alpha * 0.45})`;
        ctx.lineWidth = 0.8;
        ctx.stroke();

        // Glowing bead
        ctx.beginPath();
        ctx.arc(px, py, p.size * scale, 0, Math.PI * 2);
        ctx.fillStyle = `hsla(${p.hue}, 95%, 82%, ${alpha})`;
        ctx.fill();
      });
      ctx.restore();

      // 6. Diagonal Golden-Lime Laser Scan Beam Slicing Across Figure
      ctx.save();
      const beamStartX = anchorX - 220 * scale;
      const beamStartY = anchorY + 235 * scale;
      const beamEndX = anchorX + 230 * scale;
      const beamEndY = anchorY - 225 * scale;

      const laserGrad = ctx.createLinearGradient(beamStartX, beamStartY, beamEndX, beamEndY);
      laserGrad.addColorStop(0, 'rgba(212, 255, 0, 0)');
      laserGrad.addColorStop(0.35, 'rgba(245, 255, 160, 0.55)');
      laserGrad.addColorStop(0.52, 'rgba(255, 255, 235, 0.95)');
      laserGrad.addColorStop(0.7, 'rgba(212, 255, 0, 0.45)');
      laserGrad.addColorStop(1, 'rgba(212, 255, 0, 0)');

      ctx.beginPath();
      ctx.moveTo(beamStartX, beamStartY);
      ctx.lineTo(beamEndX, beamEndY);
      ctx.strokeStyle = laserGrad;
      ctx.lineWidth = 2.2;
      ctx.shadowColor = '#D4FF00';
      ctx.shadowBlur = 14;
      ctx.stroke();
      ctx.restore();

      requestAnimationFrame(renderMainScene);
    }

    // =========================================================================
    // CANVAS 2: NEON ACID-LIME TOPOGRAPHIC CONTOUR RADAR WIDGET
    // =========================================================================
    const radarCanvas = document.getElementById('radar-canvas');
    const rCtx = radarCanvas.getContext('2d');

    function renderRadar(time) {
      const t = time * 0.0012;
      const size = 122;
      if (radarCanvas.width !== size * 2) {
        radarCanvas.width = size * 2;
        radarCanvas.height = size * 2;
        rCtx.setTransform(2, 0, 0, 2, 0, 0);
      }

      rCtx.clearRect(0, 0, size, size);
      const cx = size / 2;
      const cy = size / 2;

      rCtx.strokeStyle = 'rgba(10, 12, 5, 0.42)';
      rCtx.lineWidth = 0.85;

      // Concentric organic topographic contour rings
      const ringCount = 11;
      for (let r = 1; r <= ringCount; r++) {
        const baseRadius = r * 4.8 + ((t * 4) % 4.8);
        if (baseRadius > 55) continue;

        rCtx.beginPath();
        const segments = 48;
        for (let i = 0; i <= segments; i++) {
          const angle = (i / segments) * Math.PI * 2;
          const distortion =
            Math.sin(angle * 3 + t + r * 0.5) * 2.2 +
            Math.cos(angle * 5 - t * 0.8) * 1.3;
          const rad = baseRadius + distortion;
          const x = cx + Math.cos(angle) * rad;
          const y = cy + Math.sin(angle) * rad;
          if (i === 0) rCtx.moveTo(x, y);
          else rCtx.lineTo(x, y);
        }
        rCtx.closePath();
        rCtx.stroke();
      }

      requestAnimationFrame(renderRadar);
    }

    // =========================================================================
    // CANVAS 3: ANIMATED NEON-LIME OSCILLATING WAVEFORM
    // =========================================================================
    const waveCanvas = document.getElementById('waveform-canvas');
    const wCtx = waveCanvas.getContext('2d');

    function renderWaveform(time) {
      const t = time * 0.004;
      const w = 175;
      const h = 28;
      if (waveCanvas.width !== w * 2) {
        waveCanvas.width = w * 2;
        waveCanvas.height = h * 2;
        wCtx.setTransform(2, 0, 0, 2, 0, 0);
      }

      wCtx.clearRect(0, 0, w, h);
      wCtx.beginPath();
      wCtx.strokeStyle = '#D4FF00';
      wCtx.lineWidth = 1.25;

      const ampScale = observationMode ? 1.45 : 1.0 + burstEnergy * 0.7;

      for (let x = 0; x <= w; x += 2) {
        const norm = x / w;
        const envelope = Math.sin(norm * Math.PI);
        const y =
          h / 2 +
          (Math.sin(x * 0.16 + t * 2.2) * 5 +
            Math.sin(x * 0.37 - t * 3.1) * 3.5 +
            Math.cos(x * 0.09 + t) * 2.5) *
            envelope *
            ampScale;
        if (x === 0) wCtx.moveTo(x, y);
        else wCtx.lineTo(x, y);
      }
      wCtx.stroke();

      requestAnimationFrame(renderWaveform);
    }

    // Boot Application
    window.addEventListener('resize', resizeMainCanvas);
    window.onload = function () {
      resizeMainCanvas();
      initPrismaticParticles();
      renderArchiveCards();
      requestAnimationFrame(renderMainScene);
      requestAnimationFrame(renderRadar);
      requestAnimationFrame(renderWaveform);
    };
  </script>
</body>
</html>
