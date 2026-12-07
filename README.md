<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>DarpanSandeshOvhal / README.md — GitHub Live Preview</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Fira+Code:wght@500;600;700&family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --gh-bg: #0d1117;
      --gh-canvas-subtle: #161b22;
      --gh-border: #30363d;
      --gh-text: #e6edf3;
      --gh-muted: #8b949e;
      --cyan-glow: #38bdf8;
    }

    body {
      background-color: var(--gh-bg);
      color: var(--gh-text);
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
      overflow-x: hidden;
    }

    .font-mono-code {
      font-family: 'JetBrains Mono', 'Fira Code', monospace;
    }

    /* Animated Hero Wave Motion */
    @keyframes waveFloat {
      0%, 100% {
        transform: translateX(0) scaleY(1);
      }
      50% {
        transform: translateX(-2%) scaleY(1.04);
      }
    }

    @keyframes twinkleGlow {
      0%, 100% {
        opacity: 0.35;
        transform: scale(0.95);
      }
      50% {
        opacity: 0.95;
        transform: scale(1.18);
      }
    }

    .hero-wave-path {
      animation: waveFloat 7s ease-in-out infinite;
      transform-origin: center;
    }

    .star-twinkle {
      animation: twinkleGlow 3.2s ease-in-out infinite;
    }

    /* Animated Neon Gradient Divider */
    @keyframes neonFlow {
      0% {
        background-position: 0% 50%;
      }
      50% {
        background-position: 100% 50%;
      }
      100% {
        background-position: 0% 50%;
      }
    }

    .neon-divider {
      height: 3px;
      width: 100%;
      border-radius: 9999px;
      background: linear-gradient(90deg, #090d16, #0284c7, #38bdf8, #22d3ee, #818cf8, #0284c7, #090d16);
      background-size: 300% 300%;
      animation: neonFlow 4.5s ease infinite;
      box-shadow: 0 0 12px rgba(56, 189, 248, 0.35);
    }

    /* Blinking Terminal Cursor */
    @keyframes cursorBlink {
      0%, 49% { opacity: 1; }
      50%, 100% { opacity: 0; }
    }

    .cursor-blink {
      display: inline-block;
      width: 9px;
      height: 1.15em;
      background-color: #38bdf8;
      vertical-align: middle;
      margin-left: 3px;
      animation: cursorBlink 0.9s infinite;
    }

    /* Pipeline Node Hover & Active State */
    .pipeline-node {
      background: #0f172a;
      border: 2px solid #38bdf8;
      box-shadow: 0 0 14px rgba(56, 189, 248, 0.18);
      transition: transform 0.25s ease, box-shadow 0.25s ease, background-color 0.25s ease;
    }
    .pipeline-node:hover,
    .pipeline-node.active-stage {
      transform: translateY(-3px);
      background: #172554;
      box-shadow: 0 0 24px rgba(56, 189, 248, 0.52);
    }

    /* Skill Tile Hover & Filter Dimming */
    .skill-tile {
      background: #161b22;
      border: 1px solid #30363d;
      transition: all 0.22s ease;
    }
    .skill-tile:hover {
      border-color: #38bdf8;
      transform: translateY(-2px);
      box-shadow: 0 4px 14px rgba(56, 189, 248, 0.22);
    }
    .skill-tile.dimmed {
      opacity: 0.28;
      transform: scale(0.97);
    }
    .skill-tile.highlighted {
      border-color: #38bdf8;
      background: #0f172a;
      box-shadow: 0 0 14px rgba(56, 189, 248, 0.25);
    }

    /* Chart Point Hover */
    .chart-point {
      cursor: pointer;
      transition: r 0.18s ease, stroke-width 0.18s ease;
    }
    .chart-point:hover {
      r: 7;
      stroke-width: 3;
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #0d1117;
    }
    ::-webkit-scrollbar-thumb {
      background: #30363d;
      border-radius: 4px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #484f58;
    }
  </style>
</head>
<body class="min-h-screen pb-14">

  <!-- Top GitHub Navigation Context Bar -->
  <header class="w-full bg-[#010409] border-b border-[#30363d] sticky top-0 z-40">
    <div class="max-w-[1280px] mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <!-- GitHub Octocat SVG -->
        <svg height="28" viewBox="0 0 16 16" width="28" fill="#e6edf3" aria-hidden="true">
          <path d="M8 0c4.42 0 8 3.58 8 8a8.013 8.013 0 0 1-5.45 7.59c-.4.08-.55-.17-.55-.38 0-.27.01-1.13.01-2.2 0-.75-.25-1.23-.54-1.48 1.78-.2 3.65-.88 3.65-3.95 0-.88-.31-1.59-.82-2.15.08-.2.36-1.02-.08-2.12 0 0-.67-.22-2.2.82-.64-.18-1.32-.27-2-.27-.68 0-1.36.09-2 .27-1.53-1.03-2.2-.82-2.2-.82-.44 1.1-.16 1.92-.08 2.12-.51.56-.82 1.28-.82 2.15 0 3.06 1.86 3.75 3.64 3.95-.23.2-.44.55-.51 1.07-.46.21-1.61.55-2.33-.66-.15-.24-.6-.83-1.23-.82-.67.01-.27.38.01.53.34.19.73.9.82 1.13.16.45.68 1.31 2.69.94 0 .67.01 1.3.01 1.49 0 .21-.15.45-.55.38A7.995 7.995 0 0 1 0 8c0-4.42 3.58-8 8-8Z"></path>
        </svg>
        <div class="flex items-center text-sm sm:text-base">
          <span class="text-[#8b949e] hover:text-[#58a6ff] cursor-pointer font-medium">DarpanSandeshOvhal</span>
          <span class="mx-1.5 text-[#8b949e]">/</span>
          <span class="font-semibold text-[#e6edf3]">DarpanSandeshOvhal</span>
          <span class="ml-2.5 text-xs px-2 py-0.5 rounded-full border border-[#30363d] text-[#8b949e]">Public</span>
        </div>
      </div>

      <div class="flex items-center gap-2">
        <button id="replayBtn" onclick="restartAnimations()" class="px-3 py-1.5 text-xs sm:text-sm font-medium rounded-md bg-[#21262d] hover:bg-[#30363d] text-[#c9d1d9] border border-[#30363d] transition flex items-center gap-1.5 cursor-pointer">
          <svg class="w-4 h-4 text-[#38bdf8]" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/></svg>
          Replay Terminal
        </button>
        <button id="copyMarkdownBtn" onclick="copyRawMarkdown()" class="px-3.5 py-1.5 text-xs sm:text-sm font-semibold rounded-md bg-[#238636] hover:bg-[#2ea043] text-white border border-[rgba(240,246,252,0.1)] transition flex items-center gap-1.5 shadow-sm cursor-pointer">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 5H6a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2v-1M8 5a2 2 0 002 2h2a2 2 0 002-2M8 5a2 2 0 012-2h2a2 2 0 012 2m0 0h2a2 2 0 012 2v3m2 4H10m0 0l3-3m-3 3l3 3"/></svg>
          Copy Raw Markdown
        </button>
      </div>
    </div>
  </header>

  <!-- Toast Notification -->
  <div id="copyToast" class="fixed bottom-5 right-5 z-50 transform translate-y-20 opacity-0 transition-all duration-300 bg-[#161b22] border border-[#38bdf8] text-[#e6edf3] px-4 py-3 rounded-lg shadow-xl flex items-center gap-2.5">
    <span class="w-2.5 h-2.5 rounded-full bg-[#38bdf8] animate-ping"></span>
    <span id="toastMessage" class="text-sm font-medium">Raw GitHub README Markdown copied to clipboard!</span>
  </div>

  <!-- Main Centered GitHub Profile Container (~920px README Box) -->
  <main class="max-w-[920px] mx-auto px-3 sm:px-4 mt-6">

    <!-- Realistic GitHub README Card Wrapper -->
    <div class="border border-[#30363d] rounded-lg bg-[#0d1117] shadow-2xl overflow-hidden">

      <!-- README.md Top File Header with Preview / Raw Markdown Toggle -->
      <div class="bg-[#161b22] px-4 py-2.5 border-b border-[#30363d] flex flex-wrap items-center justify-between gap-2">
        <div class="flex items-center gap-3">
          <div class="flex items-center gap-2 text-xs sm:text-sm font-mono-code text-[#e6edf3]">
            <svg class="w-4 h-4 text-[#8b949e]" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h7"/></svg>
            <span>DarpanSandeshOvhal<span class="text-[#8b949e]">/</span><strong>README</strong>.md</span>
          </div>

          <!-- GitHub Preview / Code Tab Switcher -->
          <div class="inline-flex rounded-md bg-[#0d1117] p-0.5 border border-[#30363d]">
            <button id="tabPreviewBtn" onclick="switchReadmeTab('preview')" class="px-2.5 py-1 text-xs font-semibold rounded bg-[#21262d] text-white transition cursor-pointer">
              Preview
            </button>
            <button id="tabCodeBtn" onclick="switchReadmeTab('code')" class="px-2.5 py-1 text-xs font-medium rounded text-[#8b949e] hover:text-white transition cursor-pointer">
              Raw Markdown
            </button>
          </div>
        </div>
        <span class="text-xs text-[#8b949e] hidden sm:inline">Full-Width Scale Preview (896px Container)</span>
      </div>

      <!-- RAW MARKDOWN CODE VIEW (Hidden by Default) -->
      <div id="rawMarkdownPane" class="hidden p-4 sm:p-6 bg-[#0d1117]">
        <div class="flex items-center justify-between mb-3 pb-2 border-b border-[#30363d]">
          <span class="text-xs font-mono-code text-[#8b949e]">Complete GitHub Profile README.md (Ready to paste into your profile repo)</span>
          <button onclick="copyRawMarkdown()" class="px-3 py-1 text-xs font-semibold rounded bg-[#21262d] hover:bg-[#30363d] text-[#38bdf8] border border-[#30363d] transition cursor-pointer">
            Copy All
          </button>
        </div>
        <pre id="rawMarkdownDisplay" class="w-full max-h-[720px] overflow-auto p-4 rounded-lg bg-[#161b22] border border-[#30363d] text-xs sm:text-sm font-mono-code text-[#e6edf3] whitespace-pre-wrap leading-relaxed select-all"></pre>
      </div>

      <!-- LIVE VISUAL README BODY CONTENT -->
      <div id="visualPreviewPane" class="p-4 sm:p-8 space-y-7">

        <!-- 1. Richer Multi-Layered Animated Hero Banner (~325px) -->
        <div class="relative w-full h-[290px] sm:h-[325px] rounded-xl overflow-hidden select-none shadow-xl border border-[#38bdf8]/30">
          <svg viewBox="0 0 1000 325" preserveAspectRatio="none" class="w-full h-full block">
            <defs>
              <linearGradient id="heroGrad" x1="0%" y1="0%" x2="100%" y2="100%">
                <stop offset="0%" stop-color="#070B14" />
                <stop offset="35%" stop-color="#0F172A" />
                <stop offset="72%" stop-color="#1E3A8A" />
                <stop offset="100%" stop-color="#0284C7" />
              </linearGradient>
              <linearGradient id="waveOverlay" x1="0%" y1="0%" x2="100%" y2="0%">
                <stop offset="0%" stop-color="#06B6D4" stop-opacity="0.28" />
                <stop offset="50%" stop-color="#38BDF8" stop-opacity="0.16" />
                <stop offset="100%" stop-color="#3B82F6" stop-opacity="0.28" />
              </linearGradient>
              <pattern id="techGrid" width="40" height="40" patternUnits="userSpaceOnUse">
                <path d="M 40 0 L 0 0 0 40" fill="none" stroke="#38bdf8" stroke-width="0.6" stroke-opacity="0.12" />
              </pattern>
            </defs>

            <!-- Base Background & Subtle Tech Grid -->
            <rect width="1000" height="325" fill="url(#heroGrad)" />
            <rect width="1000" height="325" fill="url(#techGrid)" />

            <!-- Twinkling Stars / Nodes -->
            <circle cx="95" cy="45" r="2.6" fill="#bae6fd" class="star-twinkle" style="animation-delay: 0.2s;" />
            <circle cx="215" cy="92" r="2" fill="#7dd3fc" class="star-twinkle" style="animation-delay: 1.1s;" />
            <circle cx="790" cy="48" r="3" fill="#ffffff" class="star-twinkle" style="animation-delay: 0.6s;" />
            <circle cx="905" cy="98" r="2.4" fill="#38bdf8" class="star-twinkle" style="animation-delay: 1.8s;" />
            <circle cx="670" cy="34" r="2.2" fill="#bae6fd" class="star-twinkle" style="animation-delay: 2.3s;" />
            <circle cx="330" cy="32" r="2.3" fill="#38bdf8" class="star-twinkle" style="animation-delay: 0.9s;" />

            <!-- Animated Secondary Wave -->
            <path class="hero-wave-path" fill="url(#waveOverlay)" d="M0,235 C220,285 380,185 560,235 C740,285 860,200 1000,245 L1000,325 L0,325 Z" />

            <!-- Bottom Cutout Wave matching GitHub Dark Background (#0d1117) -->
            <path fill="#0d1117" d="M0,268 C260,328 450,228 720,278 C860,302 940,288 1000,268 L1000,325 L0,325 Z" />
          </svg>

          <!-- Centered Multi-Line Hero Information Overlay -->
          <div class="absolute inset-0 flex flex-col items-center justify-center text-center px-4 -mt-6 space-y-2.5">
            <span class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-[#0f172a]/85 border border-[#38bdf8]/45 text-[#7dd3fc] text-[11px] sm:text-xs font-mono-code tracking-wider uppercase shadow">
              <span class="w-2 h-2 rounded-full bg-[#38bdf8] animate-pulse"></span>
              Pune, Maharashtra, India &bull; Cloud &amp; Security Engineering
            </span>

            <h1 class="text-3xl sm:text-5xl md:text-6xl font-extrabold tracking-tight text-white drop-shadow-[0_4px_18px_rgba(0,0,0,0.55)]">
              DARPAN SANDESH OVHAL
            </h1>

            <p class="text-xs sm:text-lg md:text-xl font-semibold text-sky-100 tracking-wide drop-shadow max-w-3xl">
              MCA (Sem III) &bull; Cloud Infrastructure &bull; Linux Administration &bull; DevSecOps Engineering
            </p>

            <p class="text-[11px] sm:text-sm text-sky-200/85 font-mono-code max-w-2xl">
              Building Resilient Cloud Architectures, Automated CI/CD Pipelines &amp; Security-First Linux Systems
            </p>
          </div>
        </div>

        <!-- 2. Large Multi-Line Animated Typing Terminal Banner -->
        <div class="w-full rounded-lg bg-[#0d1117] py-1.5 flex flex-col items-center justify-center text-center">
          <div class="font-mono-code text-sm sm:text-xl md:text-2xl font-bold text-[#38bdf8] min-h-[36px] sm:min-h-[42px] flex items-center justify-center px-2">
            <span id="heroTypingLine"></span><span class="cursor-blink"></span>
          </div>
        </div>

        <!-- 3. Completed Action & Live Counter Badges -->
        <div class="flex flex-wrap items-center justify-center gap-2.5 sm:gap-3">
          <!-- LinkedIn Badge -->
          <a href="https://www.linkedin.com/in/darpan-ovhal" target="_blank" rel="noopener" class="inline-flex items-center h-9 rounded overflow-hidden shadow-md hover:opacity-90 transition">
            <span class="bg-[#084c91] px-2.5 h-full flex items-center">
              <svg class="w-4 h-4 fill-white" viewBox="0 0 24 24"><path d="M19 3a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14m-.5 15.5v-5.3a3.26 3.26 0 0 0-3.26-3.26c-.85 0-1.84.52-2.28 1.3v-1.11h-2.79v8.37h2.79v-4.93c0-.77.62-1.4 1.39-1.4a1.4 1.4 0 0 1 1.4 1.4v4.93h2.75M6.88 8.56a1.68 1.68 0 0 0 1.68-1.68c0-.93-.75-1.69-1.68-1.69a1.69 1.69 0 0 0-1.69 1.69c0 .93.76 1.68 1.69 1.68m1.39 9.94v-8.37H5.5v8.37h2.77z"/></svg>
            </span>
            <span class="bg-[#0A66C2] text-white text-xs font-bold tracking-wider uppercase px-3.5 h-full flex items-center">
              LINKEDIN &mdash; CONNECT WITH ME
            </span>
          </a>

          <!-- Repositories Badge -->
          <a href="https://github.com/DarpanSandeshOvhal?tab=repositories" target="_blank" rel="noopener" class="inline-flex items-center h-9 rounded overflow-hidden shadow-md border border-[#30363d] hover:border-[#38bdf8] transition">
            <span class="bg-[#161b22] px-2.5 h-full flex items-center">
              <svg class="w-4 h-4 fill-[#38bdf8]" viewBox="0 0 16 16"><path d="M8 0c4.42 0 8 3.58 8 8a8.013 8.013 0 0 1-5.45 7.59c-.4.08-.55-.17-.55-.38 0-.27.01-1.13.01-2.2 0-.75-.25-1.23-.54-1.48 1.78-.2 3.65-.88 3.65-3.95 0-.88-.31-1.59-.82-2.15.08-.2.36-1.02-.08-2.12 0 0-.67-.22-2.2.82-.64-.18-1.32-.27-2-.27-.68 0-1.36.09-2 .27-1.53-1.03-2.2-.82-2.2-.82-.44 1.1-.16 1.92-.08 2.12-.51.56-.82 1.28-.82 2.15 0 3.06 1.86 3.75 3.64 3.95-.23.2-.44.55-.51 1.07-.46.21-1.61.55-2.33-.66-.15-.24-.6-.83-1.23-.82-.67.01-.27.38.01.53.34.19.73.9.82 1.13.16.45.68 1.31 2.69.94 0 .67.01 1.3.01 1.49 0 .21-.15.45-.55.38A7.995 7.995 0 0 1 0 8c0-4.42 3.58-8 8-8Z"/></svg>
            </span>
            <span class="bg-[#0F172A] text-white text-xs font-bold tracking-wider uppercase px-3.5 h-full flex items-center">
              REPOSITORIES &mdash; EXPLORE BUILDS
            </span>
          </a>

          <!-- Profile Views Counter Badge -->
          <div class="inline-flex items-center h-9 rounded overflow-hidden shadow-md">
            <span class="bg-[#21262d] text-[#c9d1d9] text-xs font-bold tracking-wider uppercase px-3 h-full flex items-center">
              PROFILE VIEWS
            </span>
            <span class="bg-[#0284C7] text-white text-xs font-extrabold px-3 h-full flex items-center font-mono-code">
              1,248
            </span>
          </div>

          <!-- Completed 4th Focus / Status Badge -->
          <div class="inline-flex items-center h-9 rounded overflow-hidden shadow-md">
            <span class="bg-[#21262d] text-[#c9d1d9] text-xs font-bold tracking-wider uppercase px-3 h-full flex items-center gap-1.5">
              <span class="w-2 h-2 rounded-full bg-[#10B981] animate-pulse"></span>
              FOCUS
            </span>
            <span class="bg-[#10B981] text-[#052e16] text-xs font-extrabold tracking-wider uppercase px-3.5 h-full flex items-center">
              CLOUD &bull; DEVSECOPS &bull; SECURITY
            </span>
          </div>
        </div>

        <!-- Animated Neon Divider -->
        <div class="neon-divider"></div>

        <!-- 4. Restored Live Terminal Profile (`darpan@cloud-lab:~`) -->
        <section class="space-y-3">
          <div class="flex items-center justify-between">
            <h2 class="text-xl sm:text-2xl font-bold text-[#e6edf3]">
              🖥️ Live Terminal Profile (<code class="text-[#38bdf8] font-mono-code text-lg sm:text-xl">darpan@cloud-lab:~</code>)
            </h2>
            <button onclick="restartAnimations()" class="text-xs font-mono-code text-[#8b949e] hover:text-[#38bdf8] transition cursor-pointer">
              [rerun_session.sh]
            </button>
          </div>

          <!-- Authentic Terminal Window Frame -->
          <div class="rounded-xl overflow-hidden border border-[#30363d] bg-[#0b0f17] shadow-xl">
            <!-- Terminal Title Bar -->
            <div class="bg-[#161b22] px-4 py-2.5 border-b border-[#30363d] flex items-center justify-between">
              <div class="flex items-center gap-2">
                <span class="w-3 h-3 rounded-full bg-[#ff5f56]"></span>
                <span class="w-3 h-3 rounded-full bg-[#ffbd2e]"></span>
                <span class="w-3 h-3 rounded-full bg-[#27c93f]"></span>
                <span class="ml-2 text-xs font-mono-code text-[#8b949e]">bash &mdash; darpan@cloud-lab: ~/profile</span>
              </div>
              <span class="text-[11px] font-mono-code text-emerald-400">SSH: 3072-bit RSA Verified</span>
            </div>

            <!-- Terminal Output Body -->
            <div id="terminalOutputContainer" class="p-4 sm:p-6 font-mono-code text-xs sm:text-sm md:text-[15px] leading-relaxed space-y-2 min-h-[245px]">
              <!-- Lines typed dynamically via JS -->
            </div>
          </div>
        </section>

        <!-- Animated Neon Divider -->
        <div class="neon-divider"></div>

        <!-- 5. Interactive Technical Arsenal & Core Competencies -->
        <section class="space-y-5">
          <div class="flex flex-wrap items-center justify-between gap-3 pb-2 border-b border-[#30363d]">
            <h2 class="text-xl sm:text-2xl font-bold text-[#e6edf3]">
              🛠️ Technical Arsenal &amp; Core Competencies
            </h2>

            <!-- Interactive Domain Filter Pills -->
            <div class="flex flex-wrap gap-1.5" id="skillFilterBar">
              <button onclick="filterSkills('all', this)" class="filter-pill active px-2.5 py-1 rounded-md text-xs font-semibold bg-[#0284C7] text-white transition cursor-pointer">All (16)</button>
              <button onclick="filterSkills('cloud', this)" class="filter-pill px-2.5 py-1 rounded-md text-xs font-medium bg-[#161b22] text-[#8b949e] hover:text-white border border-[#30363d] transition cursor-pointer">Cloud &amp; IaC</button>
              <button onclick="filterSkills('devops', this)" class="filter-pill px-2.5 py-1 rounded-md text-xs font-medium bg-[#161b22] text-[#8b949e] hover:text-white border border-[#30363d] transition cursor-pointer">DevOps &amp; CI/CD</button>
              <button onclick="filterSkills('linux', this)" class="filter-pill px-2.5 py-1 rounded-md text-xs font-medium bg-[#161b22] text-[#8b949e] hover:text-white border border-[#30363d] transition cursor-pointer">Linux &amp; Net</button>
              <button onclick="filterSkills('lang', this)" class="filter-pill px-2.5 py-1 rounded-md text-xs font-medium bg-[#161b22] text-[#8b949e] hover:text-white border border-[#30363d] transition cursor-pointer">Languages</button>
            </div>
          </div>

          <!-- 16 Skill Icon Tiles (2 rows x 8 columns) -->
          <div class="grid grid-cols-4 sm:grid-cols-8 gap-3 max-w-[780px] mx-auto pt-1" id="skillTilesGrid">
            <!-- Row 1 -->
            <div data-domain="linux" class="skill-tile rounded-xl p-3 flex flex-col items-center justify-center gap-1.5" title="Linux">
              <span class="text-2xl">🐧</span>
              <span class="text-[11px] font-mono-code text-[#c9d1d9]">Linux</span>
            </div>
            <div data-domain="linux" class="skill-tile rounded-xl p-3 flex flex-col items-center justify-center gap-1.5" title="Ubuntu">
              <span class="w-7 h-7 rounded-full bg-[#E95420] text-white font-bold text-xs flex items-center justify-center">U</span>
              <span class="text-[11px] font-mono-code text-[#c9d1d9]">Ubuntu</span>
            </div>
            <div data-domain="linux" class="skill-tile rounded-xl p-3 flex flex-col items-center justify-center gap-1.5" title="Red Hat">
              <span class="w-7 h-7 rounded-full bg-[#EE0000] text-white font-bold text-xs flex items-center justify-center">RH</span>
              <span class="text-[11px] font-mono-code text-[#c9d1d9]">RedHat</span>
            </div>
            <div data-domain="linux" class="skill-tile rounded-xl p-3 flex flex-col items-center justify-center gap-1.5" title="Bash">
              <span class="w-7 h-7 rounded-md bg-[#293138] border border-[#4EAA25] text-[#4EAA25] font-mono-code font-bold text-xs flex items-center justify-center">$_</span>
              <span class="text-[11px] font-mono-code text-[#c9d1d9]">Bash</span>
            </div>
            <div data-domain="cloud" class="skill-tile rounded-xl p-3 flex flex-col items-center justify-center gap-1.5" title="AWS">
              <span class="w-7 h-7 rounded-md bg-[#232F3E] text-[#FF9900] font-bold text-[11px] flex items-center justify-center">AWS</span>
              <span class="text-[11px] font-mono-code text-[#c9d1d9]">AWS</span>
            </div>
            <div data-domain="devops" class="skill-tile rounded-xl p-3 flex flex-col items-center justify-center gap-1.5" title="Docker">
              <span class="text-2xl">🐳</span>
              <span class="text-[11px] font-mono-code text-[#c9d1d9]">Docker</span>
            </div>
            <div data-domain="devops" class="skill-tile rounded-xl p-3 flex flex-col items-center justify-center gap-1.5" title="Kubernetes">
              <span class="w-7 h-7 rounded-md bg-[#326CE5] text-white font-bold text-xs flex items-center justify-center">K8s</span>
              <span class="text-[11px] font-mono-code text-[#c9d1d9]">K8s</span>
            </div>
            <div data-domain="cloud" class="skill-tile rounded-xl p-3 flex flex-col items-center justify-center gap-1.5" title="Terraform">
              <span class="w-7 h-7 rounded-md bg-[#7B42BC] text-white font-bold text-xs flex items-center justify-center">TF</span>
              <span class="text-[11px] font-mono-code text-[#c9d1d9]">Terraform</span>
            </div>

            <!-- Row 2 -->
            <div data-domain="devops" class="skill-tile rounded-xl p-3 flex flex-col items-center justify-center gap-1.5" title="Git">
              <span class="w-7 h-7 rounded-md bg-[#F05032] text-white font-bold text-xs flex items-center justify-center">Git</span>
              <span class="text-[11px] font-mono-code text-[#c9d1d9]">Git</span>
            </div>
            <div data-domain="devops" class="skill-tile rounded-xl p-3 flex flex-col items-center justify-center gap-1.5" title="GitHub Actions">
              <span class="w-7 h-7 rounded-md bg-[#2088FF] text-white font-bold text-xs flex items-center justify-center">CI</span>
              <span class="text-[11px] font-mono-code text-[#c9d1d9]">Actions</span>
            </div>
            <div data-domain="devops" class="skill-tile rounded-xl p-3 flex flex-col items-center justify-center gap-1.5" title="Jenkins">
              <span class="w-7 h-7 rounded-full bg-[#D24939] text-white font-bold text-xs flex items-center justify-center">Jk</span>
              <span class="text-[11px] font-mono-code text-[#c9d1d9]">Jenkins</span>
            </div>
            <div data-domain="linux" class="skill-tile rounded-xl p-3 flex flex-col items-center justify-center gap-1.5" title="Nginx">
              <span class="w-7 h-7 rounded-md bg-[#009639] text-white font-bold text-xs flex items-center justify-center">N</span>
              <span class="text-[11px] font-mono-code text-[#c9d1d9]">Nginx</span>
            </div>
            <div data-domain="lang" class="skill-tile rounded-xl p-3 flex flex-col items-center justify-center gap-1.5" title="Python">
              <span class="w-7 h-7 rounded-md bg-[#3776AB] text-[#FFD43B] font-bold text-xs flex items-center justify-center">Py</span>
              <span class="text-[11px] font-mono-code text-[#c9d1d9]">Python</span>
            </div>
            <div data-domain="lang" class="skill-tile rounded-xl p-3 flex flex-col items-center justify-center gap-1.5" title="C++">
              <span class="w-7 h-7 rounded-md bg-[#00599C] text-white font-bold text-xs flex items-center justify-center">C++</span>
              <span class="text-[11px] font-mono-code text-[#c9d1d9]">C++</span>
            </div>
            <div data-domain="lang" class="skill-tile rounded-xl p-3 flex flex-col items-center justify-center gap-1.5" title="Rust">
              <span class="w-7 h-7 rounded-full bg-[#1f2328] border border-[#dea584] text-[#dea584] font-bold text-xs flex items-center justify-center">Rs</span>
              <span class="text-[11px] font-mono-code text-[#c9d1d9]">Rust</span>
            </div>
            <div data-domain="lang" class="skill-tile rounded-xl p-3 flex flex-col items-center justify-center gap-1.5" title="Java">
              <span class="w-7 h-7 rounded-md bg-[#EA2D2E] text-white font-bold text-xs flex items-center justify-center">Jv</span>
              <span class="text-[11px] font-mono-code text-[#c9d1d9]">Java</span>
            </div>
          </div>

          <!-- Full-Width 5-Domain Categorized Stack Table -->
          <div class="overflow-x-auto rounded-lg border border-[#30363d]">
            <table class="w-full text-left border-collapse">
              <tbody>
                <tr class="border-b border-[#30363d] bg-[#0d1117]">
                  <th class="w-full sm:w-[32%] p-4 text-sm sm:text-base font-bold text-[#e6edf3] border-r border-[#30363d] whitespace-nowrap">
                    ☁️ Cloud &amp; Infrastructure as Code
                  </th>
                  <td class="p-4">
                    <div class="flex flex-wrap gap-2">
                      <span class="px-3 py-1.5 rounded text-xs font-bold tracking-wider uppercase bg-[#232F3E] text-white border border-[#FF9900]/40">AWS</span>
                      <span class="px-3 py-1.5 rounded text-xs font-bold tracking-wider uppercase bg-[#7B42BC] text-white">TERRAFORM</span>
                      <span class="px-3 py-1.5 rounded text-xs font-bold tracking-wider uppercase bg-[#0284C7] text-white">EC2 | VPC | IAM | S3 | RDS | SECURITY GROUPS</span>
                    </div>
                  </td>
                </tr>
                <tr class="border-b border-[#30363d] bg-[#161b22]/60">
                  <th class="p-4 text-sm sm:text-base font-bold text-[#e6edf3] border-r border-[#30363d] whitespace-nowrap">
                    ⚙️ DevOps, CI/CD &amp; Orchestration
                  </th>
                  <td class="p-4">
                    <div class="flex flex-wrap gap-2">
                      <span class="px-3 py-1.5 rounded text-xs font-bold tracking-wider uppercase bg-[#2496ED] text-white">DOCKER</span>
                      <span class="px-3 py-1.5 rounded text-xs font-bold tracking-wider uppercase bg-[#326CE5] text-white">KUBERNETES</span>
                      <span class="px-3 py-1.5 rounded text-xs font-bold tracking-wider uppercase bg-[#FF9900] text-black">AWS EKS &amp; ECR</span>
                      <span class="px-3 py-1.5 rounded text-xs font-bold tracking-wider uppercase bg-[#2088FF] text-white">GITHUB ACTIONS</span>
                      <span class="px-3 py-1.5 rounded text-xs font-bold tracking-wider uppercase bg-[#D24939] text-white">JENKINS</span>
                      <span class="px-3 py-1.5 rounded text-xs font-bold tracking-wider uppercase bg-[#F05032] text-white">GIT</span>
                    </div>
                  </td>
                </tr>
                <tr class="border-b border-[#30363d] bg-[#0d1117]">
                  <th class="p-4 text-sm sm:text-base font-bold text-[#e6edf3] border-r border-[#30363d] whitespace-nowrap">
                    🐧 Linux Admin &amp; Networking
                  </th>
                  <td class="p-4">
                    <div class="flex flex-wrap gap-2">
                      <span class="px-3 py-1.5 rounded text-xs font-bold tracking-wider uppercase bg-[#E95420] text-white">UBUNTU</span>
                      <span class="px-3 py-1.5 rounded text-xs font-bold tracking-wider uppercase bg-[#EE0000] text-white">RHEL</span>
                      <span class="px-3 py-1.5 rounded text-xs font-bold tracking-wider uppercase bg-[#557C94] text-white">KALI LINUX</span>
                      <span class="px-3 py-1.5 rounded text-xs font-bold tracking-wider uppercase bg-[#4EAA25] text-white">BASH SCRIPTING</span>
                      <span class="px-3 py-1.5 rounded text-xs font-bold tracking-wider uppercase bg-[#009639] text-white">NGINX</span>
                      <span class="px-3 py-1.5 rounded text-xs font-bold tracking-wider uppercase bg-[#1E293B] text-sky-300 border border-[#38bdf8]/40">SSH | TCP/IP | CIDR | UFW / IPTABLES</span>
                    </div>
                  </td>
                </tr>
                <tr class="border-b border-[#30363d] bg-[#161b22]/60">
                  <th class="p-4 text-sm sm:text-base font-bold text-[#e6edf3] border-r border-[#30363d] whitespace-nowrap">
                    🛡️ Security &amp; DevSecOps
                  </th>
                  <td class="p-4">
                    <div class="flex flex-wrap gap-2">
                      <span class="px-3 py-1.5 rounded text-xs font-bold tracking-wider uppercase bg-[#0F766E] text-white">IAM LEAST PRIVILEGE</span>
                      <span class="px-3 py-1.5 rounded text-xs font-bold tracking-wider uppercase bg-[#1D4ED8] text-white">SSH KEY ISOLATION</span>
                      <span class="px-3 py-1.5 rounded text-xs font-bold tracking-wider uppercase bg-[#334155] text-emerald-300 border border-emerald-400/30">SOC &amp; BLUE TEAM FUNDAMENTALS</span>
                      <span class="px-3 py-1.5 rounded text-xs font-bold tracking-wider uppercase bg-[#0369A1] text-white">PIPELINE SECURITY</span>
                    </div>
                  </td>
                </tr>
                <tr class="bg-[#0d1117]">
                  <th class="p-4 text-sm sm:text-base font-bold text-[#e6edf3] border-r border-[#30363d] whitespace-nowrap">
                    💻 Programming &amp; Databases
                  </th>
                  <td class="p-4">
                    <div class="flex flex-wrap gap-2">
                      <span class="px-3 py-1.5 rounded text-xs font-bold tracking-wider uppercase bg-[#3776AB] text-white">PYTHON</span>
                      <span class="px-3 py-1.5 rounded text-xs font-bold tracking-wider uppercase bg-[#00599C] text-white">C++</span>
                      <span class="px-3 py-1.5 rounded text-xs font-bold tracking-wider uppercase bg-[#1F2328] text-orange-300 border border-orange-400/40">RUST</span>
                      <span class="px-3 py-1.5 rounded text-xs font-bold tracking-wider uppercase bg-[#EA2D2E] text-white">JAVA</span>
                      <span class="px-3 py-1.5 rounded text-xs font-bold tracking-wider uppercase bg-[#003B57] text-sky-200">SQLITE</span>
                    </div>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </section>

        <!-- Animated Neon Divider -->
        <div class="neon-divider"></div>

        <!-- 6. Interactive Engineering Roadmap -->
        <section class="space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2 pb-2 border-b border-[#30363d]">
            <h2 class="text-xl sm:text-2xl font-bold text-[#e6edf3]">
              🗺️ Engineering Roadmap
            </h2>
            <span class="text-xs font-mono-code text-[#38bdf8]">Click any stage to inspect lab focus</span>
          </div>

          <div class="bg-[#0b0f17] border border-[#30363d] rounded-xl p-5 space-y-4">
            <div class="overflow-x-auto pb-1">
              <div class="flex flex-col md:flex-row items-center justify-between gap-2 min-w-0 md:min-w-[780px]">
                <button onclick="selectRoadmapStage(0, this)" class="pipeline-node active-stage px-3 py-2.5 rounded-lg text-xs font-semibold text-[#f8fafc] text-center whitespace-nowrap cursor-pointer">
                  🐧 Linux &amp; Networking
                </button>
                <span class="text-[#38bdf8] font-bold text-base rotate-90 md:rotate-0">==></span>

                <button onclick="selectRoadmapStage(1, this)" class="pipeline-node px-3 py-2.5 rounded-lg text-xs font-semibold text-[#f8fafc] text-center whitespace-nowrap cursor-pointer">
                  ☁️ AWS Cloud
                </button>
                <span class="text-[#38bdf8] font-bold text-base rotate-90 md:rotate-0">==></span>

                <button onclick="selectRoadmapStage(2, this)" class="pipeline-node px-3 py-2.5 rounded-lg text-xs font-semibold text-[#f8fafc] text-center whitespace-nowrap cursor-pointer">
                  🐳 Containers
                </button>
                <span class="text-[#38bdf8] font-bold text-base rotate-90 md:rotate-0">==></span>

                <button onclick="selectRoadmapStage(3, this)" class="pipeline-node px-3 py-2.5 rounded-lg text-xs font-semibold text-[#f8fafc] text-center whitespace-nowrap cursor-pointer">
                  🔐 DevSecOps CI/CD
                </button>
                <span class="text-[#38bdf8] font-bold text-base rotate-90 md:rotate-0">==></span>

                <button onclick="selectRoadmapStage(4, this)" class="pipeline-node px-3 py-2.5 rounded-lg text-xs font-semibold text-[#f8fafc] text-center whitespace-nowrap cursor-pointer">
                  🏗️ Terraform IaC
                </button>
                <span class="text-[#38bdf8] font-bold text-base rotate-90 md:rotate-0">==></span>

                <button onclick="selectRoadmapStage(5, this)" class="pipeline-node px-3 py-2.5 rounded-lg text-xs font-semibold text-[#f8fafc] text-center whitespace-nowrap cursor-pointer">
                  🛡️ SOC &amp; Cloud Security
                </button>
              </div>
            </div>

            <!-- Interactive Stage Detail Drawer -->
            <div id="roadmapStageDetail" class="rounded-lg bg-[#161b22] border border-[#30363d] p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
              <div>
                <div class="text-xs font-mono-code text-[#38bdf8] uppercase tracking-wider" id="stageTag">Stage 01 &bull; Foundation</div>
                <h3 class="text-sm sm:text-base font-bold text-white mt-0.5" id="stageTitle">Linux System Administration &amp; Networking Hardening</h3>
                <p class="text-xs sm:text-sm text-[#c9d1d9] mt-1" id="stageDesc">User/group isolation, chmod/chown permissions, SSH RSA key-pair authentication, Bash scripting, UFW firewalls, and CIDR subnetting.</p>
              </div>
              <span class="shrink-0 px-3 py-1 rounded-full text-xs font-mono-code bg-emerald-500/15 text-emerald-300 border border-emerald-500/30" id="stageStatus">
                LFS101 Certified
              </span>
            </div>
          </div>
        </section>

        <!-- 7. Featured Hands-On Labs, Training & Credentials -->
        <section class="space-y-4">
          <h2 class="text-xl sm:text-2xl font-bold text-[#e6edf3] pb-2 border-b border-[#30363d]">
            📌 Featured Hands-On Labs, Training &amp; Credentials
          </h2>

          <ul class="space-y-3.5 text-sm sm:text-base text-[#c9d1d9] pl-1">
            <li class="flex items-start gap-2.5">
              <span class="text-lg leading-6">🔐</span>
              <span>
                <strong class="text-[#e6edf3]">AWS EC2 Multi-User SSH Architecture &amp; Permission Hardening:</strong> Configured custom 3072-bit RSA key-pair authentication, dedicated Linux user isolation, <code class="bg-[#161b22] px-1.5 py-0.5 rounded text-[#38bdf8] text-xs sm:text-sm font-mono-code border border-[#30363d]">chown</code>/<code class="bg-[#161b22] px-1.5 py-0.5 rounded text-[#38bdf8] text-xs sm:text-sm font-mono-code border border-[#30363d]">chmod</code> <code class="bg-[#161b22] px-1.5 py-0.5 rounded text-[#38bdf8] text-xs sm:text-sm font-mono-code border border-[#30363d]">authorized_keys</code> troubleshooting, and SCP key transfers on Ubuntu EC2 instances.
              </span>
            </li>
            <li class="flex items-start gap-2.5">
              <span class="text-lg leading-6">🏅</span>
              <span>
                <strong class="text-[#e6edf3]">Linux Foundation Certified — Introduction to Linux (LFS101):</strong> Verified completion of core Linux system administration, filesystem hierarchy, and shell fundamentals (Credly Verified Digital Badge).
              </span>
            </li>
            <li class="flex items-start gap-2.5">
              <span class="text-lg leading-6">⚙️</span>
              <span>
                <strong class="text-[#e6edf3]">NIELIT Delhi &times; Kyndryl Joint DevSecOps Program:</strong> Hands-on training across end-to-end CI/CD pipelines, Jenkins, Docker containerization, Kubernetes, Terraform IaC, and AWS security practices.
              </span>
            </li>
            <li class="flex items-start gap-2.5">
              <span class="text-lg leading-6">☁️</span>
              <span>
                <strong class="text-[#e6edf3]">Cloud Application Development &amp; Benchmarking (MIDC SDC &amp; Edupark):</strong> Achieved <strong>95% assessment accuracy</strong> on IT-ITeS &amp; Cloud Computing fundamentals alongside practical cloud deployment labs.
              </span>
            </li>
            <li class="flex items-start gap-2.5">
              <span class="text-lg leading-6">🛡️</span>
              <span>
                <strong class="text-[#e6edf3]">Cybersecurity &amp; Blue Team Operations:</strong> Completed SOC &amp; Blue Team security training under <strong>OWASP PCCOE &times; ThunderCipher</strong>, focusing on defensive monitoring and threat analysis.
              </span>
            </li>
          </ul>
        </section>

        <!-- Animated Neon Divider -->
        <div class="neon-divider"></div>

        <!-- 8. Live GitHub Telemetry & Contribution Pulse -->
        <section class="space-y-5">
          <h2 class="text-xl sm:text-2xl font-bold text-[#e6edf3] pb-2 border-b border-[#30363d]">
            📊 Live GitHub Telemetry &amp; Contribution Pulse
          </h2>

          <!-- Full-Width Area-Filled SVG Contribution Pulse Chart -->
          <div class="w-full rounded-xl bg-[#0D1117] border border-[#30363d] p-4 sm:p-5 shadow-md relative">
            <div class="flex items-center justify-between mb-2">
              <span class="text-xs font-mono-code text-[#8b949e]">2026 Commit Velocity</span>
              <span class="text-sm sm:text-base font-semibold text-[#38BDF8]">Contribution Activity Telemetry</span>
              <span id="chartHoverReadout" class="text-xs font-mono-code text-emerald-400">Hover nodes for daily commits</span>
            </div>
            <svg viewBox="0 0 840 210" class="w-full h-auto block overflow-visible">
              <defs>
                <linearGradient id="pulseFill" x1="0" y1="0" x2="0" y2="1">
                  <stop offset="0%" stop-color="#38BDF8" stop-opacity="0.42" />
                  <stop offset="100%" stop-color="#0284C7" stop-opacity="0.02" />
                </linearGradient>
              </defs>

              <!-- Horizontal Grid Lines -->
              <g stroke="#1e293b" stroke-width="1" stroke-dasharray="4 4">
                <line x1="45" y1="25" x2="815" y2="25" />
                <line x1="45" y1="65" x2="815" y2="65" />
                <line x1="45" y1="105" x2="815" y2="105" />
                <line x1="45" y1="145" x2="815" y2="145" />
                <line x1="45" y1="180" x2="815" y2="180" />
              </g>

              <!-- Y-Axis Labels -->
              <g fill="#64748b" font-size="11" font-family="JetBrains Mono, monospace">
                <text x="15" y="29">12</text>
                <text x="22" y="69">9</text>
                <text x="22" y="109">6</text>
                <text x="22" y="149">3</text>
                <text x="22" y="184">0</text>
              </g>

              <!-- Area Fill Path -->
              <path d="M55,155 L110,130 L165,142 L220,95 L275,115 L330,72 L385,88 L440,50 L495,78 L550,42 L605,68 L660,35 L715,58 L770,28 L810,45 L810,180 L55,180 Z" fill="url(#pulseFill)" />

              <!-- Line Path -->
              <path d="M55,155 L110,130 L165,142 L220,95 L275,115 L330,72 L385,88 L440,50 L495,78 L550,42 L605,68 L660,35 L715,58 L770,28 L810,45" fill="none" stroke="#0284C7" stroke-width="3" stroke-linecap="round" stroke-linejoin="round" />

              <!-- Glowing White Interactive Data Points -->
              <g fill="#ffffff" stroke="#38BDF8" stroke-width="2">
                <circle class="chart-point" cx="55" cy="155" r="4" onmouseenter="showPointInfo('Nov 10: 2 commits (Linux permissions lab)')" />
                <circle class="chart-point" cx="110" cy="130" r="4" onmouseenter="showPointInfo('Nov 13: 4 commits (Bash automation scripts)')" />
                <circle class="chart-point" cx="165" cy="142" r="4" onmouseenter="showPointInfo('Nov 15: 3 commits (Networking CIDR notes)')" />
                <circle class="chart-point" cx="220" cy="95" r="4" onmouseenter="showPointInfo('Nov 17: 7 commits (AWS EC2 SSH setup)')" />
                <circle class="chart-point" cx="275" cy="115" r="4" onmouseenter="showPointInfo('Nov 19: 5 commits (Security Group hardening)')" />
                <circle class="chart-point" cx="330" cy="72" r="4" onmouseenter="showPointInfo('Nov 21: 8 commits (Multi-user RSA keys)')" />
                <circle class="chart-point" cx="385" cy="88" r="4" onmouseenter="showPointInfo('Nov 24: 7 commits (NIELIT DevSecOps Cohort)')" />
                <circle class="chart-point" cx="440" cy="50" r="4.5" onmouseenter="showPointInfo('Nov 27: 10 commits (Docker container builds)')" />
                <circle class="chart-point" cx="495" cy="78" r="4" onmouseenter="showPointInfo('Nov 29: 8 commits (CI/CD workflow YAML)')" />
                <circle class="chart-point" cx="550" cy="42" r="4.5" onmouseenter="showPointInfo('Dec 01: 11 commits (Terraform VPC module)')" />
                <circle class="chart-point" cx="605" cy="68" r="4" onmouseenter="showPointInfo('Dec 03: 9 commits (DevOps pipeline testing)')" />
                <circle class="chart-point" cx="660" cy="35" r="4.5" onmouseenter="showPointInfo('Dec 04: 11 commits (IAM least-privilege audit)')" />
                <circle class="chart-point" cx="715" cy="58" r="4" onmouseenter="showPointInfo('Dec 05: 9 commits (Security challenge labs)')" />
                <circle class="chart-point" cx="770" cy="28" r="5" onmouseenter="showPointInfo('Dec 06: 12 commits (Cloud App Dev portfolio)')" />
                <circle class="chart-point" cx="810" cy="45" r="4.5" onmouseenter="showPointInfo('Dec 07: 10 commits (GitHub Profile README)')" />
              </g>

              <!-- X-Axis Dates -->
              <g fill="#64748b" font-size="10" font-family="JetBrains Mono, monospace" text-anchor="middle">
                <text x="55" y="198">Nov 10</text>
                <text x="220" y="198">Nov 17</text>
                <text x="385" y="198">Nov 24</text>
                <text x="550" y="198">Dec 01</text>
                <text x="715" y="198">Dec 05</text>
                <text x="810" y="198">Dec 07</text>
              </g>
            </svg>
          </div>

          <!-- Side-by-Side GitHub Stats & Streak Cards -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-3.5">
            <!-- GitHub Stats Card (Tokyo Night) -->
            <div class="rounded-xl bg-[#0D1117] border border-[#30363d] p-5 flex items-center justify-between">
              <div class="space-y-3">
                <h3 class="text-base sm:text-lg font-bold text-[#38BDF8]">Darpan's GitHub Stats</h3>
                <ul class="space-y-2 text-xs sm:text-sm text-[#c9d1d9] font-mono-code">
                  <li class="flex items-center gap-2.5">
                    <span class="text-[#38BDF8]">★</span>
                    <span>Total Stars Earned:</span>
                    <strong class="text-white">24</strong>
                  </li>
                  <li class="flex items-center gap-2.5">
                    <span class="text-[#38BDF8]">⏱</span>
                    <span>Total Commits (2026):</span>
                    <strong class="text-white">318</strong>
                  </li>
                  <li class="flex items-center gap-2.5">
                    <span class="text-[#38BDF8]">⎇</span>
                    <span>Total PRs &amp; Labs:</span>
                    <strong class="text-white">19</strong>
                  </li>
                  <li class="flex items-center gap-2.5">
                    <span class="text-[#38BDF8]">📦</span>
                    <span>Contributed to:</span>
                    <strong class="text-white">14 repos</strong>
                  </li>
                </ul>
              </div>

              <!-- Rank Circle -->
              <div class="relative w-20 h-20 flex items-center justify-center shrink-0">
                <svg class="w-full h-full -rotate-90" viewBox="0 0 80 80">
                  <circle cx="40" cy="40" r="34" fill="none" stroke="#1e293b" stroke-width="6" />
                  <circle cx="40" cy="40" r="34" fill="none" stroke="#38BDF8" stroke-width="6" stroke-dasharray="213" stroke-dashoffset="48" stroke-linecap="round" />
                </svg>
                <span class="absolute text-xl font-extrabold text-[#38BDF8]">A+</span>
              </div>
            </div>

            <!-- GitHub Streak Card (Tokyo Night) -->
            <div class="rounded-xl bg-[#0D1117] border border-[#30363d] p-5 grid grid-cols-3 divide-x divide-[#30363d] items-center text-center">
              <!-- Total Contributions -->
              <div class="px-2 space-y-1">
                <div class="text-xl sm:text-2xl font-extrabold text-white">482</div>
                <div class="text-xs font-semibold text-[#38BDF8]">Total Contributions</div>
                <div class="text-[11px] text-[#8b949e]">Jan 2026 &ndash; Present</div>
              </div>

              <!-- Current Streak Ring -->
              <div class="px-2 flex flex-col items-center justify-center space-y-1">
                <div class="relative w-16 h-16 rounded-full border-[3px] border-[#38BDF8] flex flex-col items-center justify-center shadow-[0_0_15px_rgba(56,189,248,0.3)]">
                  <span class="text-[10px] leading-none">🔥</span>
                  <span class="text-lg sm:text-xl font-extrabold text-white leading-tight">27</span>
                </div>
                <div class="text-xs font-bold text-[#38BDF8]">Current Streak</div>
                <div class="text-[11px] text-[#8b949e]">Nov 11 &ndash; Dec 7</div>
              </div>

              <!-- Longest Streak -->
              <div class="px-2 space-y-1">
                <div class="text-xl sm:text-2xl font-extrabold text-white">34</div>
                <div class="text-xs font-semibold text-[#38BDF8]">Longest Streak</div>
                <div class="text-[11px] text-[#8b949e]">Sep 14 &ndash; Oct 17</div>
              </div>
            </div>
          </div>
        </section>

        <!-- 9. Full-Width Animated Footer Wave Banner -->
        <div class="relative w-full h-[135px] sm:h-[150px] rounded-xl overflow-hidden select-none mt-4">
          <svg viewBox="0 0 1000 150" preserveAspectRatio="none" class="w-full h-full block">
            <defs>
              <linearGradient id="footerGrad" x1="0%" y1="0%" x2="100%" y2="0%">
                <stop offset="0%" stop-color="#06B6D4" />
                <stop offset="40%" stop-color="#1D4ED8" />
                <stop offset="75%" stop-color="#0F172A" />
                <stop offset="100%" stop-color="#090D16" />
              </linearGradient>
            </defs>
            <rect width="1000" height="150" fill="url(#footerGrad)" />
            <!-- Top Cutout Wave matching GitHub Dark Background (#0d1117) -->
            <path fill="#0d1117" d="M0,0 L1000,0 L1000,45 C780,95 560,15 320,65 C160,95 65,70 0,45 Z" />
          </svg>
        </div>

      </div>
    </div>
  </main>

  <!-- Hidden Exact Raw Markdown Template for Clipboard Copy & Raw Inspector -->
  <textarea id="rawMarkdownSource" class="hidden" aria-hidden="true"><!-- 1. Rich Multi-Layered Animated Hero Banner -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:070B14,35:0F172A,72:1E3A8A,100:0284C7&height=310&section=header&text=DARPAN%20SANDESH%20OVHAL&fontSize=56&fontColor=ffffff&animation=twinkling&fontAlignY=36&desc=MCA%20(Sem%20III)%20%E2%80%A2%20Cloud%20Infrastructure%20%E2%80%A2%20Linux%20Admin%20%E2%80%A2%20DevSecOps&descAlignY=58&descSize=20" width="100%" alt="Darpan Sandesh Ovhal Animated Banner"/>
</p>

<!-- 2. Multi-Line Animated Terminal Typing Banner -->
<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=23&duration=2600&pause=900&color=38BDF8&center=true&vCenter=true&multiline=true&repeat=true&width=1050&height=105&lines=%F0%9F%93%8D+Pune%2C+India+%E2%80%A2+Building+Resilient+Cloud+%26+Security+Automation;%F0%9F%8E%93+MCA+(Sem+III)+%40+NMIET+%7C+Linux+Foundation+LFS101+Certified;%E2%9A%99%EF%B8%8F+AWS+%E2%80%A2+Linux+Hardening+%E2%80%A2+Docker+%E2%80%A2+Kubernetes+%E2%80%A2+Terraform+%E2%80%A2+CI%2FCD" width="100%" alt="Animated Terminal Typing" />
  </a>
</p>

<!-- 3. Action & Live Counter Badges -->
<p align="center">
  <a href="https://www.linkedin.com/in/darpan-ovhal" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-Connect_With_Me-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" height="36" alt="LinkedIn" />
  </a>
  <a href="https://github.com/DarpanSandeshOvhal?tab=repositories" target="_blank">
    <img src="https://img.shields.io/badge/Repositories-Explore_Builds-0F172A?style=for-the-badge&logo=github&logoColor=38BDF8" height="36" alt="Repositories" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=DarpanSandeshOvhal&label=Profile%20Views&color=0284C7&style=for-the-badge" height="36" alt="Profile Views" />
  <img src="https://img.shields.io/badge/Focus-Cloud_%7C_DevSecOps_%7C_Security-10B981?style=for-the-badge&logo=statuspage&logoColor=white" height="36" alt="Focus" />
</p>

<!-- Animated Neon Divider -->
<p align="center">
  <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="Animated Divider" />
</p>

## 🖥️ Live Terminal Profile (`darpan@cloud-lab:~`)

<!-- Full-Width Large Animated SVG Terminal -->
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=1800&pause=600&color=22D3EE&background=0D1117&center=false&vCenter=true&multiline=true&width=1050&height=340&lines=%E2%9D%AF+cat+profile.yml;%E2%80%A2+Name%3A+Darpan+Sandesh+Ovhal;%E2%80%A2+Education%3A+MCA+(Sem+III)+%40+NMIET+(PCET)+%7C+BCA+Graduate+(YCMOU);%E2%80%A2+Location%3A+Pune%2C+Maharashtra%2C+India;%E2%80%A2+Programs%3A+NIELIT+Delhi+%C3%97+Kyndryl+DevSecOps+%7C+MIDC+SDC+Cloud+Dev+%7C+OWASP+PCCOE+SOC;%E2%80%A2+Certified%3A+Linux+Foundation+Introduction+to+Linux+(LFS101)+%E2%80%94+Credly+Verified;%E2%80%A2+Core+Focus%3A+AWS+Architecture%2C+Linux+Hardening%2C+Containers%2C+IaC%2C+CI%2FCD+Security" width="100%" alt="Animated Terminal Session" />
</p>

<!-- Animated Neon Divider -->
<p align="center">
  <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="Animated Divider" />
</p>

## 🛠️ Technical Arsenal & Core Competencies

<p align="center">
  <img src="https://skillicons.dev/icons?i=linux,ubuntu,redhat,bash,aws,docker,kubernetes,terraform,git,githubactions,jenkins,nginx,python,cpp,rust,java&perline=8" width="90%" alt="Tech Stack Icons" />
</p>

<br>

<table width="100%">
  <tr>
    <th width="32%" align="left"><h3>☁️ Cloud & Infrastructure as Code</h3></th>
    <td width="68%">
      <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" height="32" />
      <img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" height="32" />
      <img src="https://img.shields.io/badge/EC2_%7C_VPC_%7C_IAM_%7C_S3_%7C_RDS_%7C_SG-0284C7?style=for-the-badge" height="32" />
    </td>
  </tr>
  <tr>
    <th align="left"><h3>⚙️ DevOps, CI/CD & Orchestration</h3></th>
    <td>
      <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" height="32" />
      <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" height="32" />
      <img src="https://img.shields.io/badge/AWS_EKS_%26_ECR-FF9900?style=for-the-badge&logo=amazonaws&logoColor=black" height="32" />
      <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" height="32" />
      <img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white" height="32" />
      <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" height="32" />
    </td>
  </tr>
  <tr>
    <th align="left"><h3>🐧 Linux Admin & Networking</h3></th>
    <td>
      <img src="https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" height="32" />
      <img src="https://img.shields.io/badge/RHEL-EE0000?style=for-the-badge&logo=redhat&logoColor=white" height="32" />
      <img src="https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white" height="32" />
      <img src="https://img.shields.io/badge/Bash_Scripting-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" height="32" />
      <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" height="32" />
      <img src="https://img.shields.io/badge/SSH_%7C_TCP%2FIP_%7C_CIDR_%7C_UFW-1E293B?style=for-the-badge" height="32" />
    </td>
  </tr>
  <tr>
    <th align="left"><h3>🛡️ Security & DevSecOps</h3></th>
    <td>
      <img src="https://img.shields.io/badge/IAM_Least_Privilege-0F766E?style=for-the-badge" height="32" />
      <img src="https://img.shields.io/badge/SSH_Key_Isolation-1D4ED8?style=for-the-badge" height="32" />
      <img src="https://img.shields.io/badge/SOC_%26_Blue_Team_Fundamentals-334155?style=for-the-badge" height="32" />
      <img src="https://img.shields.io/badge/Pipeline_Security-0369A1?style=for-the-badge" height="32" />
    </td>
  </tr>
  <tr>
    <th align="left"><h3>💻 Programming & Databases</h3></th>
    <td>
      <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" height="32" />
      <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" height="32" />
      <img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white" height="32" />
      <img src="https://img.shields.io/badge/Java-EA2D2E?style=for-the-badge&logo=openjdk&logoColor=white" height="32" />
      <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" height="32" />
    </td>
  </tr>
</table>

<!-- Animated Neon Divider -->
<p align="center">
  <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="Animated Divider" />
</p>

## 🗺️ Engineering Roadmap

```mermaid
flowchart LR
    A["🐧 Linux & Networking"] ==> B["☁️ AWS Cloud"]
    B ==> C["🐳 Containers"]
    C ==> D["🔐 DevSecOps CI/CD"]
    D ==> E["🏗️ Terraform IaC"]
    E ==> F["🛡️ SOC & Cloud Security"]

    style A fill:#0F172A,stroke:#38BDF8,stroke-width:3px,color:#F8FAFC
    style B fill:#0F172A,stroke:#38BDF8,stroke-width:3px,color:#F8FAFC
    style C fill:#0F172A,stroke:#38BDF8,stroke-width:3px,color:#F8FAFC
    style D fill:#0F172A,stroke:#38BDF8,stroke-width:3px,color:#F8FAFC
    style E fill:#0F172A,stroke:#38BDF8,stroke-width:3px,color:#F8FAFC
    style F fill:#0F172A,stroke:#38BDF8,stroke-width:3px,color:#F8FAFC
```

## 📌 Featured Hands-On Labs, Training & Credentials

* 🔐 **AWS EC2 Multi-User SSH Architecture & Permission Hardening:** Configured custom 3072-bit RSA key-pair authentication, dedicated Linux user isolation, `chown`/`chmod` `authorized_keys` troubleshooting, and SCP key transfers on Ubuntu EC2 instances.
* 🏅 **Linux Foundation Certified — Introduction to Linux (LFS101):** Verified completion of core Linux system administration, filesystem hierarchy, and shell fundamentals (Credly Verified Digital Badge).
* ⚙️ **NIELIT Delhi × Kyndryl Joint DevSecOps Program:** Hands-on training across end-to-end CI/CD pipelines, Jenkins, Docker containerization, Kubernetes, Terraform IaC, and AWS security practices.
* ☁️ **Cloud Application Development & Benchmarking (MIDC SDC & Edupark):** Achieved **95% assessment accuracy** on IT-ITeS & Cloud Computing fundamentals alongside practical cloud deployment labs.
* 🛡️ **Cybersecurity & Blue Team Operations:** Completed SOC & Blue Team security training under **OWASP PCCOE × ThunderCipher**, focusing on defensive monitoring and threat analysis.

<!-- Animated Neon Divider -->
<p align="center">
  <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="Animated Divider" />
</p>

## 📊 Live GitHub Telemetry & Contribution Pulse

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=DarpanSandeshOvhal&bg_color=0D1117&color=38BDF8&line=0284C7&point=FFFFFF&area=true&hide_border=true&custom_title=Contribution%20Activity%20Telemetry" width="100%" alt="Activity Graph" />
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=DarpanSandeshOvhal&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=38BDF8&icon_color=38BDF8" width="49%" alt="GitHub Stats" />
  <img src="https://streak-stats.demolab.com?user=DarpanSandeshOvhal&theme=tokyonight&hide_border=true&background=0D1117&stroke=38BDF8&ring=38BDF8&fire=38BDF8&currStreakLabel=38BDF8" width="49%" alt="GitHub Streak" />
</p>

<!-- Animated Footer Wave -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:06B6D4,40:1D4ED8,75:0F172A,100:090D16&height=150&section=footer" width="100%" alt="Animated Footer"/>
</p></textarea>

  <script>
    // 1. Hero Cycling Typing Animation
    const heroLines = [
      "📍 Pune, India • Building Resilient Cloud & Security Automation",
      "🎓 MCA (Sem III) @ NMIET | Linux Foundation LFS101 Certified",
      "⚙️ AWS • Linux Hardening • Docker • Kubernetes • Terraform • CI/CD"
    ];
    let heroIdx = 0;
    let charIdx = 0;
    let isDeleting = false;
    const heroEl = document.getElementById("heroTypingLine");

    function runHeroTyping() {
      const currentText = heroLines[heroIdx];
      if (!isDeleting) {
        heroEl.textContent = currentText.slice(0, charIdx + 1);
        charIdx++;
        if (charIdx === currentText.length) {
          isDeleting = true;
          setTimeout(runHeroTyping, 2200);
          return;
        }
        setTimeout(runHeroTyping, 42);
      } else {
        heroEl.textContent = currentText.slice(0, charIdx - 1);
        charIdx--;
        if (charIdx === 0) {
          isDeleting = false;
          heroIdx = (heroIdx + 1) % heroLines.length;
          setTimeout(runHeroTyping, 350);
          return;
        }
        setTimeout(runHeroTyping, 22);
      }
    }

    // 2. Sequential Terminal Session Typing Animation
    const terminalLines = [
      { text: "❯ cat profile.yml", color: "text-emerald-400 font-bold" },
      { text: "• Name: Darpan Sandesh Ovhal", color: "text-[#22d3ee]" },
      { text: "• Education: MCA (Sem III) @ NMIET (PCET) | BCA Graduate (YCMOU)", color: "text-[#22d3ee]" },
      { text: "• Location: Pune, Maharashtra, India", color: "text-[#22d3ee]" },
      { text: "• Programs: NIELIT Delhi × Kyndryl DevSecOps | MIDC SDC Cloud Dev | OWASP PCCOE SOC", color: "text-[#22d3ee]" },
      { text: "• Certified: Linux Foundation Introduction to Linux (LFS101) — Credly Verified", color: "text-[#22d3ee]" },
      { text: "• Core Focus: AWS Architecture, Linux Hardening, Containers, IaC, CI/CD Security", color: "text-sky-300 font-semibold" }
    ];

    let terminalRunId = 0;

    async function runTerminalTyping() {
      const currentRun = ++terminalRunId;
      const container = document.getElementById("terminalOutputContainer");
      container.innerHTML = "";

      for (let i = 0; i < terminalLines.length; i++) {
        if (currentRun !== terminalRunId) return;
        const lineObj = terminalLines[i];
        const lineDiv = document.createElement("div");
        lineDiv.className = lineObj.color;
        container.appendChild(lineDiv);

        const textSpan = document.createElement("span");
        const cursorSpan = document.createElement("span");
        cursorSpan.className = "cursor-blink";
        lineDiv.appendChild(textSpan);
        lineDiv.appendChild(cursorSpan);

        for (let c = 0; c < lineObj.text.length; c++) {
          if (currentRun !== terminalRunId) return;
          textSpan.textContent += lineObj.text[c];
          await new Promise((r) => setTimeout(r, i === 0 ? 32 : 13));
        }

        if (i < terminalLines.length - 1) {
          cursorSpan.remove();
          await new Promise((r) => setTimeout(r, 140));
        }
      }
    }

    function restartAnimations() {
      runTerminalTyping();
      showToast("Replaying live terminal session...");
    }

    // 3. Interactive Skill Filter Pills
    function filterSkills(domain, btnEl) {
      document.querySelectorAll(".filter-pill").forEach((pill) => {
        pill.classList.remove("bg-[#0284C7]", "text-white", "font-semibold");
        pill.classList.add("bg-[#161b22]", "text-[#8b949e]", "font-medium", "border", "border-[#30363d]");
      });
      btnEl.classList.remove("bg-[#161b22]", "text-[#8b949e]", "font-medium", "border", "border-[#30363d]");
      btnEl.classList.add("bg-[#0284C7]", "text-white", "font-semibold");

      document.querySelectorAll("#skillTilesGrid .skill-tile").forEach((tile) => {
        if (domain === "all") {
          tile.classList.remove("dimmed", "highlighted");
        } else if (tile.dataset.domain === domain) {
          tile.classList.remove("dimmed");
          tile.classList.add("highlighted");
        } else {
          tile.classList.remove("highlighted");
          tile.classList.add("dimmed");
        }
      });
    }

    // 4. Interactive Roadmap Stage Details
    const roadmapStages = [
      {
        tag: "Stage 01 • Foundation",
        title: "Linux System Administration & Networking Hardening",
        desc: "User/group isolation, chmod/chown permissions, SSH RSA key-pair authentication, Bash scripting, UFW firewalls, and CIDR subnetting.",
        status: "LFS101 Certified"
      },
      {
        tag: "Stage 02 • Cloud Infrastructure",
        title: "Amazon Web Services (AWS) Core Architecture",
        desc: "Provisioning EC2 compute instances, VPC network segmentation, IAM least-privilege policies, S3 storage buckets, RDS, and Security Groups.",
        status: "95% Cloud Benchmark"
      },
      {
        tag: "Stage 03 • Containerization",
        title: "Docker Packaging & Kubernetes Orchestration",
        desc: "Multi-stage Dockerfiles, image hardening, AWS ECR registries, and deploying scalable workloads on Kubernetes & AWS EKS.",
        status: "Active Cohort Lab"
      },
      {
        tag: "Stage 04 • Automation & Security",
        title: "DevSecOps CI/CD Pipelines",
        desc: "Automated build, test, security scanning, and deployment pipelines powered by GitHub Actions, Jenkins, and AWS CodePipeline.",
        status: "NIELIT × Kyndryl"
      },
      {
        tag: "Stage 05 • Infrastructure as Code",
        title: "Declarative Cloud Provisioning with Terraform",
        desc: "Reusable Terraform modules, remote state management, and automated repeatable infrastructure deployments across AWS.",
        status: "In Progress"
      },
      {
        tag: "Stage 06 • Defensive Operations",
        title: "SOC Monitoring & Cloud Security Posture",
        desc: "Blue Team log analysis, threat detection fundamentals, IAM auditing, and continuous compliance monitoring.",
        status: "OWASP PCCOE Trained"
      }
    ];

    function selectRoadmapStage(index, btnEl) {
      document.querySelectorAll(".pipeline-node").forEach((node) => node.classList.remove("active-stage"));
      btnEl.classList.add("active-stage");

      const stage = roadmapStages[index];
      document.getElementById("stageTag").textContent = stage.tag;
      document.getElementById("stageTitle").textContent = stage.title;
      document.getElementById("stageDesc").textContent = stage.desc;
      document.getElementById("stageStatus").textContent = stage.status;
    }

    // 5. Interactive Telemetry Chart Readout
    function showPointInfo(text) {
      document.getElementById("chartHoverReadout").textContent = text;
    }

    // 6. Preview vs. Raw Markdown Tab Switcher
    function switchReadmeTab(tab) {
      const previewPane = document.getElementById("visualPreviewPane");
      const rawPane = document.getElementById("rawMarkdownPane");
      const previewBtn = document.getElementById("tabPreviewBtn");
      const codeBtn = document.getElementById("tabCodeBtn");

      if (tab === "preview") {
        previewPane.classList.remove("hidden");
        rawPane.classList.add("hidden");
        previewBtn.classList.add("bg-[#21262d]", "text-white", "font-semibold");
        previewBtn.classList.remove("text-[#8b949e]", "font-medium");
        codeBtn.classList.remove("bg-[#21262d]", "text-white", "font-semibold");
        codeBtn.classList.add("text-[#8b949e]", "font-medium");
      } else {
        previewPane.classList.add("hidden");
        rawPane.classList.remove("hidden");
        codeBtn.classList.add("bg-[#21262d]", "text-white", "font-semibold");
        codeBtn.classList.remove("text-[#8b949e]", "font-medium");
        previewBtn.classList.remove("bg-[#21262d]", "text-white", "font-semibold");
        previewBtn.classList.add("text-[#8b949e]", "font-medium");
      }
    }

    // 7. Reliable Clipboard Copy (using execCommand fallback for iFrame compatibility)
    function copyRawMarkdown() {
      try {
        const rawText = document.getElementById("rawMarkdownSource").value;
        const tempTextarea = document.createElement("textarea");
        tempTextarea.value = rawText;
        tempTextarea.style.position = "fixed";
        tempTextarea.style.left = "-9999px";
        document.body.appendChild(tempTextarea);
        tempTextarea.select();
        document.execCommand("copy");
        document.body.removeChild(tempTextarea);
        showToast("Complete GitHub README Markdown copied to clipboard!");
      } catch (err) {
        switchReadmeTab("code");
        showToast("Switched to Raw Markdown tab — press Ctrl+C to copy.");
      }
    }

    let toastTimer = null;
    function showToast(msg) {
      const toast = document.getElementById("copyToast");
      document.getElementById("toastMessage").textContent = msg;
      toast.classList.remove("translate-y-20", "opacity-0");
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.add("translate-y-20", "opacity-0");
      }, 3000);
    }

    // Initialize on Window Load
    window.onload = function () {
      document.getElementById("rawMarkdownDisplay").textContent =
        document.getElementById("rawMarkdownSource").value;
      runHeroTyping();
      runTerminalTyping();
    };
  </script>
</body>
</html>
