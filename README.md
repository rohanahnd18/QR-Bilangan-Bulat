<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Eco-Marine Expedition: Eksplorasi Bilangan Bulat (Kelas 7 SMP)</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Plus Jakarta Sans & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@500;700&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Plus Jakarta Sans"', 'sans-serif'],
            mono: ['"JetBrains Mono"', 'monospace'],
          },
          colors: {
            ocean: {
              50: '#f0f9ff',
              100: '#e0f2fe',
              200: '#bae6fd',
              300: '#7dd3fc',
              400: '#38bdf8',
              500: '#0ea5e9',
              600: '#0284c7',
              700: '#0369a1',
              800: '#075985',
              900: '#0c4a6e',
              950: '#082f49',
            }
          }
        }
      }
    };
  </script>
  <style>
    body {
      background: linear-gradient(180deg, #e0f2fe 0%, #f0f9ff 40%, #e6f4f1 100%);
      min-height: 100vh;
      color: #0f172a;
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #e0f2fe;
    }
    ::-webkit-scrollbar-thumb {
      background: #0284c7;
      border-radius: 9999px;
    }

    /* Smooth animations */
    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-6px); }
    }
    @keyframes waveShift {
      0% { transform: translateX(0); }
      50% { transform: translateX(-15px); }
      100% { transform: translateX(0); }
    }
    @keyframes popStar {
      0% { transform: scale(0.4) rotate(-25deg); opacity: 0; }
      70% { transform: scale(1.25) rotate(8deg); opacity: 1; }
      100% { transform: scale(1) rotate(0deg); opacity: 1; }
    }

    .animate-float {
      animation: floatSlow 3.5s ease-in-out infinite;
    }
    .animate-wave {
      animation: waveShift 5s ease-in-out infinite;
    }
    .animate-star {
      animation: popStar 0.55s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
    }

    /* Range Slider Styling */
    input[type="range"].vertical-slider {
      writing-mode: bt-lr; /* IE */
      -webkit-appearance: slider-vertical; /* WebKit */
      width: 12px;
      height: 260px;
      cursor: pointer;
    }

    input[type="range"].horizontal-slider {
      -webkit-appearance: none;
      appearance: none;
      background: transparent;
      cursor: pointer;
    }
    input[type="range"].horizontal-slider::-webkit-slider-runnable-track {
      height: 10px;
      border-radius: 9999px;
      background: #cbd5e1;
    }
    input[type="range"].horizontal-slider::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      margin-top: -7px;
      height: 24px;
      width: 24px;
      border-radius: 9999px;
      border: 3px solid #ffffff;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.25);
    }
    input[type="range"].slider-a::-webkit-slider-thumb {
      background: #0284c7;
    }
    input[type="range"].slider-b::-webkit-slider-thumb {
      background: #ea580c;
    }

    .glass-card {
      background: rgba(255, 255, 255, 0.92);
      backdrop-filter: blur(10px);
      border: 1px solid rgba(186, 230, 253, 0.8);
      box-shadow: 0 10px 25px -5px rgba(3, 105, 161, 0.08), 0 4px 10px -2px rgba(3, 105, 161, 0.04);
    }
  </style>
</head>
<body class="antialiased selection:bg-ocean-200 selection:text-ocean-950">

  <!-- Toast / Floating Notification Box -->
  <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 max-w-sm pointer-events-none"></div>

  <!-- HEADER EXPEDITION -->
  <header class="bg-gradient-to-r from-ocean-950 via-ocean-900 to-teal-900 text-white shadow-xl border-b-4 border-amber-400">
    <div class="max-w-6xl mx-auto px-4 py-4 sm:py-5">
      <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-4">
        <!-- Brand & Title -->
        <div class="flex items-center gap-3.5">
          <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-gradient-to-br from-sky-400 to-teal-400 p-2 flex items-center justify-center shadow-lg shrink-0">
            <!-- SVG Compass / Expedition Emblem -->
            <svg viewBox="0 0 64 64" class="w-full h-full">
              <circle cx="32" cy="32" r="28" fill="#082f49" stroke="#fef08a" stroke-width="3" />
              <polygon points="32,10 38,32 32,28 26,32" fill="#f97316" />
              <polygon points="32,54 38,32 32,36 26,32" fill="#38bdf8" />
              <circle cx="32" cy="32" r="4" fill="#fef08a" />
            </svg>
          </div>
          <div>
            <div class="inline-flex items-center gap-2 px-2.5 py-0.5 rounded-full bg-ocean-800/80 border border-sky-400/30 text-sky-200 text-xs font-semibold tracking-wide mb-1">
              <span>MATEMATIKA SMP KELAS 7</span>
              <span>•</span>
              <span>GUIDED DISCOVERY</span>
            </div>
            <h1 class="text-xl sm:text-2xl font-extrabold tracking-tight text-white">
              Eco-Marine Expedition: <span class="text-amber-300">Bilangan Bulat</span>
            </h1>
          </div>
        </div>

        <!-- Explorer Profile Inputs & Star Counter -->
        <div class="flex flex-wrap items-center gap-3">
          <div class="flex items-center gap-2 bg-ocean-950/60 border border-ocean-700/70 rounded-xl px-3 py-2">
            <svg class="w-4 h-4 text-sky-300 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />
            </svg>
            <input id="explorer-name" type="text" placeholder="Nama Penjelajah (Opsional)"
              class="bg-transparent text-sm text-white placeholder-ocean-300/70 focus:outline-none w-36 sm:w-44" />
            <span class="text-ocean-600">|</span>
            <input id="explorer-class" type="text" placeholder="Kelas (7A)"
              class="bg-transparent text-sm text-white placeholder-ocean-300/70 focus:outline-none w-20" />
          </div>

          <!-- Star Counter Badge -->
          <div class="flex items-center gap-2.5 bg-gradient-to-r from-amber-500/20 to-yellow-500/20 border border-amber-400/60 rounded-xl px-4 py-2 shadow-inner">
            <div class="flex items-center gap-0.5" id="header-stars-icons">
              <!-- Stars rendered via JS -->
            </div>
            <div class="text-sm font-bold text-amber-300 font-mono">
              <span id="total-stars-count">0</span>/5 Bintang
            </div>
          </div>
        </div>
      </div>
    </div>
  </header>

  <!-- STEPPER NAVIGATION (5 POS EKSPEDISI) -->
  <nav class="max-w-6xl mx-auto px-4 mt-6">
    <div class="glass-card rounded-2xl p-3 sm:p-4">
      <div class="grid grid-cols-2 sm:grid-cols-5 gap-2.5" id="stepper-container">
        <!-- Stepper buttons rendered dynamically by JS -->
      </div>
    </div>
  </nav>

  <!-- MAIN CONTENT AREA -->
  <main class="max-w-6xl mx-auto px-4 py-6 pb-16">
    
    <!-- ========================================================= -->
    <!-- POS 1: PENEMUAN KONSEP BILANGAN BULAT                      -->
    <!-- ========================================================= -->
    <section id="stage-1" class="stage-section space-y-6">
      <div class="glass-card rounded-3xl p-5 sm:p-7">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-3 border-b border-ocean-100 pb-4 mb-6">
          <div>
            <span class="inline-block px-3 py-1 rounded-full bg-sky-100 text-ocean-800 text-xs font-bold uppercase tracking-wider mb-1">Pos 1 • Penemuan Konsep</span>
            <h2 class="text-xl sm:text-2xl font-extrabold text-ocean-950">Menjelajah Ketinggian, Kedalaman & Suhu</h2>
            <p class="text-sm text-slate-600 mt-1">
              Amati bagaimana posisi di atas permukaan laut, tepat di permukaan laut, dan di bawah permukaan laut dinyatakan dengan bilangan!
            </p>
          </div>
          <div id="badge-pos-1" class="self-start md:self-center"></div>
        </div>

        <!-- Sandbox Interaktif Vertikal + Termometer -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
          
          <!-- Left: Interactive Atmospheric & Marine Canvas -->
          <div class="lg:col-span-7 rounded-2xl overflow-hidden border-2 border-ocean-200 shadow-inner relative select-none" style="min-height: 410px;">
            <!-- Sky Zone (+50 m down to +1 m) -->
            <div class="h-[185px] bg-gradient-to-b from-sky-400 via-sky-200 to-sky-100 relative px-4 pt-3">
              <div class="flex justify-between items-start text-xs font-bold text-ocean-900/80 relative z-10">
                <span class="bg-white/80 px-2.5 py-1 rounded-lg shadow-sm">ZONA UDARA / DARATAN (+)</span>
                <span class="font-mono bg-white/80 px-2.5 py-1 rounded-lg shadow-sm">+50 m (Puncak)</span>
              </div>
              <!-- SVG Sun (shifted far left so it never overlaps +50 m label) & Mountain & Clouds -->
              <svg viewBox="0 0 500 185" preserveAspectRatio="none" class="absolute inset-0 w-full h-full pointer-events-none">
                <!-- Sun positioned safely on the left (cx=68) -->
                <circle cx="68" cy="56" r="20" fill="#fde047" opacity="0.95" />
                <circle cx="68" cy="56" r="29" fill="#fef08a" opacity="0.35" />
                <!-- Clouds -->
                <path d="M165,42 Q175,28 192,33 Q205,20 222,33 Q238,33 238,46 Q238,56 222,56 L170,56 Q155,56 155,46 Q155,40 165,42 Z" fill="#ffffff" opacity="0.82" />
                <path d="M310,48 Q320,35 335,40 Q348,29 362,40 Q375,40 375,51 Q375,59 362,59 L315,59 Q302,59 302,51 Q302,46 310,48 Z" fill="#ffffff" opacity="0.65" />
                <!-- Mountain Peak -->
                <polygon points="40,185 155,34 270,185" fill="#475569" />
                <polygon points="155,34 129,69 147,63 157,75 170,61 183,71" fill="#f8fafc" />
                <polygon points="180,185 265,78 350,185" fill="#64748b" />
                <polygon points="265,78 248,101 262,97 272,105 282,99" fill="#f1f5f9" />
              </svg>
            </div>

            <!-- Sea Level Line (0 m) -->
            <div class="h-[34px] bg-gradient-to-r from-cyan-400 via-sky-400 to-teal-400 border-y-2 border-white flex items-center justify-between px-4 relative z-10 shadow">
              <span class="text-xs font-extrabold text-ocean-950 tracking-wide flex items-center gap-1.5">
                <span class="w-2.5 h-2.5 rounded-full bg-amber-300 ring-2 ring-ocean-950"></span>
                PERMUKAAN LAUT (TITIK ACUAN = 0 m)
              </span>
              <span class="font-mono text-xs font-extrabold text-ocean-950 bg-white/80 px-2 py-0.5 rounded">0 m</span>
            </div>

            <!-- Deep Sea Zone (-1 m down to -50 m) -->
            <div class="h-[191px] bg-gradient-to-b from-ocean-600 via-ocean-800 to-ocean-950 relative px-4 py-3 text-white">
              <svg viewBox="0 0 500 191" preserveAspectRatio="none" class="absolute inset-0 w-full h-full pointer-events-none">
                <!-- Light rays -->
                <polygon points="100,0 160,0 220,191 60,191" fill="#38bdf8" opacity="0.08" />
                <polygon points="310,0 380,0 440,191 270,191" fill="#38bdf8" opacity="0.06" />
                <!-- Seabed & Corals -->
                <path d="M0,165 Q120,145 250,170 T500,160 L500,191 L0,191 Z" fill="#041e30" />
                <circle cx="80" cy="175" r="10" fill="#0d9488" opacity="0.6" />
                <circle cx="420" cy="172" r="14" fill="#0284c7" opacity="0.5" />
                <!-- Small fish silhouettes -->
                <path d="M360,75 Q372,68 382,75 Q372,82 360,75 M382,75 L388,70 L388,80 Z" fill="#7dd3fc" opacity="0.45" />
                <path d="M110,115 Q120,109 128,115 Q120,121 110,115 M128,115 L133,111 L133,119 Z" fill="#7dd3fc" opacity="0.35" />
              </svg>
              <div class="flex justify-between items-end h-full relative z-10 text-xs font-bold text-sky-200/90">
                <span class="bg-ocean-950/70 px-2.5 py-1 rounded-lg border border-sky-400/20">ZONA BAWAH LAUT (−)</span>
                <span class="font-mono bg-ocean-950/70 px-2 py-1 rounded-lg border border-sky-400/20">-50 m (Palung)</span>
              </div>
            </div>

            <!-- Moving Expedition Vehicle Marker -->
            <div id="pos1-vehicle" class="absolute left-1/2 -translate-x-1/2 z-20 transition-all duration-300 flex items-center gap-2.5" style="top: 174px;">
              <div id="pos1-vehicle-icon" class="w-14 h-12 bg-white rounded-2xl shadow-lg border-2 border-amber-400 flex items-center justify-center p-1.5 animate-float">
                <!-- Dynamic SVG injected by JS -->
              </div>
              <div class="bg-slate-900/90 text-white px-3 py-1.5 rounded-xl shadow-lg border border-white/20 whitespace-nowrap">
                <div class="text-[11px] text-sky-300 font-semibold" id="pos1-vehicle-label">Kapal Permukaan</div>
                <div class="font-mono text-base font-extrabold text-amber-300" id="pos1-altitude-badge">0 m</div>
              </div>
            </div>
          </div>

          <!-- Right: Controls, Thermometer & Concept Discovery Readout -->
          <div class="lg:col-span-5 flex flex-col justify-between gap-4">
            <!-- Controls Card -->
            <div class="bg-ocean-50/90 border border-ocean-200 rounded-2xl p-4 space-y-4">
              <div class="flex items-center justify-between">
                <label for="pos1-slider" class="text-sm font-bold text-ocean-950">Atur Posisi Ketinggian / Kedalaman:</label>
                <span id="pos1-slider-val" class="font-mono font-extrabold text-lg text-ocean-700">0 m</span>
              </div>

              <input id="pos1-slider" type="range" min="-50" max="50" value="0" step="5"
                class="w-full h-3 bg-ocean-200 rounded-lg appearance-none cursor-pointer accent-ocean-600" />

              <!-- Quick Preset Buttons (Ordered Left to Right: Palung -> Kapal Selam -> Laut -> Drone -> Puncak) -->
              <div class="grid grid-cols-3 sm:grid-cols-5 gap-1.5">
                <button type="button" onclick="setPos1Elevation(-50)" class="px-2 py-2 rounded-xl bg-indigo-900 hover:bg-indigo-950 text-white text-xs font-bold transition shadow-sm cursor-pointer">
                  Palung<br/><span class="font-mono">-50 m</span>
                </button>
                <button type="button" onclick="setPos1Elevation(-25)" class="px-2 py-2 rounded-xl bg-ocean-700 hover:bg-ocean-800 text-white text-xs font-bold transition shadow-sm cursor-pointer">
                  Kapal Selam<br/><span class="font-mono">-25 m</span>
                </button>
                <button type="button" onclick="setPos1Elevation(0)" class="px-2 py-2 rounded-xl bg-amber-500 hover:bg-amber-600 text-ocean-950 text-xs font-bold transition shadow-sm cursor-pointer">
                  Laut<br/><span class="font-mono">0 m</span>
                </button>
                <button type="button" onclick="setPos1Elevation(25)" class="px-2 py-2 rounded-xl bg-sky-600 hover:bg-sky-700 text-white text-xs font-bold transition shadow-sm cursor-pointer">
                  Drone<br/><span class="font-mono">+25 m</span>
                </button>
                <button type="button" onclick="setPos1Elevation(50)" class="px-2 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold transition shadow-sm cursor-pointer">
                  Puncak<br/><span class="font-mono">+50 m</span>
                </button>
              </div>
            </div>

            <!-- Live Discovery & Thermometer Panel -->
            <div class="bg-white border-2 border-ocean-200 rounded-2xl p-4 flex-1 flex flex-col justify-between gap-3">
              <div class="flex items-center justify-between gap-3 border-b border-slate-100 pb-3">
                <div>
                  <div class="text-xs font-bold uppercase tracking-wider text-slate-400">Jenis Bilangan Bulat</div>
                  <div id="pos1-category-title" class="text-lg font-extrabold text-amber-600 mt-0.5">Bilangan Nol (0)</div>
                </div>
                <!-- Thermometer Readout -->
                <div class="flex items-center gap-2 bg-slate-50 border border-slate-200 px-3 py-2 rounded-xl">
                  <svg class="w-6 h-6 text-rose-500" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M14 14.76V3.5a2.5 2.5 0 0 0-5 0v11.26a4.5 4.5 0 1 0 5 0z" />
                  </svg>
                  <div>
                    <div class="text-[10px] font-bold text-slate-400 uppercase">Suhu Sekitar</div>
                    <div id="pos1-temp-val" class="font-mono text-sm font-extrabold text-slate-800">25 °C</div>
                  </div>
                </div>
              </div>

              <p id="pos1-explanation" class="text-sm text-slate-700 leading-relaxed">
                Posisi <strong>0 m</strong> tepat berada di permukaan laut. Bilangan <strong>0</strong> adalah titik acuan (netral) yang memisahkan bilangan bulat positif dan bilangan bulat negatif.
              </p>

              <div class="bg-amber-50 border border-amber-200 rounded-xl p-3 text-xs text-amber-900">
                <strong>Temuan Utama:</strong> Bilangan bulat terdiri atas 3 kelompok: <strong>Bilangan Bulat Positif</strong> (di atas 0), <strong>Nol (0)</strong>, dan <strong>Bilangan Bulat Negatif</strong> (di bawah 0, selalu ditulis dengan tanda minus <code class="font-mono font-bold bg-amber-200/70 px-1 rounded">-</code>).
              </div>
            </div>
          </div>
        </div>

        <!-- MISI POS 1 -->
        <div class="mt-7 bg-gradient-to-r from-ocean-900 to-ocean-800 text-white rounded-2xl p-5 sm:p-6 shadow-lg">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-4">
            <div>
              <h3 class="text-lg font-extrabold text-amber-300 flex items-center gap-2">
                <span>🎯 Misi Pos 1: Terjemahkan Fenomena Ekspedisi</span>
              </h3>
              <p class="text-xs sm:text-sm text-sky-100">Pilih penulisan bilangan bulat yang paling tepat untuk setiap laporan lapangan berikut agar meraih <strong>Bintang 1</strong>.</p>
            </div>
            <span id="pos1-mission-status" class="text-xs font-bold px-3 py-1 rounded-full bg-white/10 text-sky-200 self-start">Belum Selesai</span>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-4" id="pos1-questions">
            <!-- Question 1 -->
            <div class="bg-white/10 border border-white/15 rounded-xl p-4 space-y-2.5">
              <div class="text-xs font-bold text-sky-300">Laporan 1</div>
              <p class="text-sm font-medium">Kapal selam menyelam hingga kedalaman <strong>18 meter di bawah permukaan laut</strong>.</p>
              <select id="p1-q1" class="w-full rounded-lg bg-ocean-950 border border-sky-400/40 text-white px-3 py-2 text-sm font-mono focus:outline-none focus:border-amber-400">
                <option value="">-- Pilih Bilangan --</option>
                <option value="18">18</option>
                <option value="0">0</option>
                <option value="-18">-18</option>
              </select>
            </div>

            <!-- Question 2 -->
            <div class="bg-white/10 border border-white/15 rounded-xl p-4 space-y-2.5">
              <div class="text-xs font-bold text-sky-300">Laporan 2</div>
              <p class="text-sm font-medium">Suhu udara di puncak gunung es pada malam hari mencapai <strong>6 °C di bawah nol</strong>.</p>
              <select id="p1-q2" class="w-full rounded-lg bg-ocean-950 border border-sky-400/40 text-white px-3 py-2 text-sm font-mono focus:outline-none focus:border-amber-400">
                <option value="">-- Pilih Bilangan --</option>
                <option value="-6">-6</option>
                <option value="6">6</option>
                <option value="0">0</option>
              </select>
            </div>

            <!-- Question 3 -->
            <div class="bg-white/10 border border-white/15 rounded-xl p-4 space-y-2.5">
              <div class="text-xs font-bold text-sky-300">Laporan 3</div>
              <p class="text-sm font-medium">Perahu peneliti mengapung <strong>tepat di permukaan air laut</strong>.</p>
              <select id="p1-q3" class="w-full rounded-lg bg-ocean-950 border border-sky-400/40 text-white px-3 py-2 text-sm font-mono focus:outline-none focus:border-amber-400">
                <option value="">-- Pilih Bilangan --</option>
                <option value="1">1</option>
                <option value="-1">-1</option>
                <option value="0">0</option>
              </select>
            </div>
          </div>

          <div id="pos1-feedback" class="mt-4 text-sm font-semibold hidden"></div>

          <div class="mt-5 flex flex-wrap items-center justify-between gap-3">
            <button type="button" onclick="checkPos1Mission()" class="px-5 py-2.5 rounded-xl bg-amber-400 hover:bg-amber-300 text-ocean-950 font-extrabold text-sm transition shadow-md cursor-pointer">
              Periksa Jawaban Misi 1
            </button>
            <button id="btn-next-1" type="button" onclick="goToStage(2)" disabled
              class="px-5 py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 disabled:bg-slate-600 disabled:text-slate-300 disabled:cursor-not-allowed text-white font-bold text-sm transition flex items-center gap-2">
              <span>Lanjut ke Pos 2</span>
              <span>→</span>
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- POS 2: NILAI & LETAK PADA GARIS BILANGAN                  -->
    <!-- ========================================================= -->
    <section id="stage-2" class="stage-section hidden space-y-6">
      <div class="glass-card rounded-3xl p-5 sm:p-7">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-3 border-b border-ocean-100 pb-4 mb-6">
          <div>
            <span class="inline-block px-3 py-1 rounded-full bg-sky-100 text-ocean-800 text-xs font-bold uppercase tracking-wider mb-1">Pos 2 • Nilai & Posisi</span>
            <h2 class="text-xl sm:text-2xl font-extrabold text-ocean-950">Garis Bilangan & Perbandingan Nilai</h2>
            <p class="text-sm text-slate-600 mt-1">
              Geser atau klik titik posisi <strong>Penjelajah A</strong> dan <strong>Penjelajah B</strong> pada garis bilangan untuk menemukan hubungan besar-kecilnya nilai bilangan bulat!
            </p>
          </div>
          <div id="badge-pos-2" class="self-start md:self-center"></div>
        </div>

        <!-- Sandbox Garis Bilangan Horizontal (-10 s.d. +10) -->
        <div class="bg-gradient-to-b from-sky-50 to-ocean-100/70 border-2 border-ocean-200 rounded-2xl p-4 sm:p-6 space-y-6">
          <!-- Direction Guide Banner -->
          <div class="flex flex-wrap items-center justify-between gap-2 text-xs font-bold">
            <span class="px-3 py-1.5 rounded-lg bg-rose-100 text-rose-800 border border-rose-200">← Semakin ke KIRI: Nilai semakin KECIL</span>
            <span class="px-3 py-1.5 rounded-lg bg-emerald-100 text-emerald-800 border border-emerald-200">Semakin ke KANAN: Nilai semakin BESAR →</span>
          </div>

          <!-- Interactive Number Line Container (Unified SVG Coordinate System for 100% Precision) -->
          <div class="bg-white rounded-2xl border border-ocean-200 p-3 sm:p-4 overflow-x-auto shadow-inner">
            <div class="min-w-[660px] select-none">
              <svg id="pos2-svg" viewBox="0 0 760 155" class="w-full h-auto block">
                <!-- Background Negative & Positive Zones -->
                <rect x="30" y="10" width="350" height="100" rx="8" fill="#fff1f2" opacity="0.55" />
                <rect x="380" y="10" width="350" height="100" rx="8" fill="#f0fdf4" opacity="0.55" />

                <!-- Main Horizontal Axis Line (x=30 is -10, x=380 is 0, x=730 is +10; step = 35px) -->
                <line x1="20" y1="108" x2="740" y2="108" stroke="#334155" stroke-width="3.5" stroke-linecap="round" />
                <!-- Left & Right Arrowheads -->
                <polygon points="14,108 24,103 24,113" fill="#334155" />
                <polygon points="746,108 736,103 736,113" fill="#334155" />

                <!-- Ticks & Clickable Hit Areas Layer -->
                <g id="pos2-ticks-layer"></g>

                <!-- Explorer A Marker Group (Blue) -->
                <g id="pos2-marker-a" transform="translate(170, 0)" class="transition-transform duration-300">
                  <line x1="0" y1="36" x2="0" y2="108" stroke="#0284c7" stroke-width="2.5" stroke-dasharray="4 3" />
                  <circle cx="0" cy="108" r="7" fill="#0284c7" stroke="#ffffff" stroke-width="2" />
                  <rect x="-26" y="8" width="52" height="24" rx="7" fill="#0284c7" />
                  <polygon points="0,37 -6,31 6,31" fill="#0284c7" />
                  <text id="pos2-svg-label-a" x="0" y="24" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="12" font-weight="800" fill="#ffffff">A = -6</text>
                </g>

                <!-- Explorer B Marker Group (Orange) -->
                <g id="pos2-marker-b" transform="translate(310, 0)" class="transition-transform duration-300">
                  <line x1="0" y1="68" x2="0" y2="108" stroke="#ea580c" stroke-width="2.5" stroke-dasharray="4 3" />
                  <circle cx="0" cy="108" r="6" fill="#ea580c" stroke="#ffffff" stroke-width="2" />
                  <rect x="-26" y="42" width="52" height="24" rx="7" fill="#ea580c" />
                  <polygon points="0,71 -6,65 6,65" fill="#ea580c" />
                  <text id="pos2-svg-label-b" x="0" y="58" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="12" font-weight="800" fill="#ffffff">B = -2</text>
                </g>
              </svg>
            </div>
            <p class="text-[11px] text-center text-slate-500 mt-1">
              💡 Tips: Geser slider di bawah atau <strong>klik langsung angka pada garis bilangan</strong> untuk memindahkan Penjelajah A (Biru) dan Penjelajah B (Oranye).
            </p>
          </div>

          <!-- Sliders & Quick Controls for A and B -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="bg-white rounded-xl p-4 border border-ocean-200 shadow-sm">
              <div class="flex justify-between items-center mb-2">
                <span class="text-sm font-extrabold text-ocean-700">Posisi Penjelajah A (Biru)</span>
                <span id="pos2-label-a" class="font-mono text-lg font-extrabold text-ocean-700">-6</span>
              </div>
              <input id="pos2-slider-a" type="range" min="-10" max="10" value="-6" class="w-full horizontal-slider slider-a" />
            </div>

            <div class="bg-white rounded-xl p-4 border border-orange-200 shadow-sm">
              <div class="flex justify-between items-center mb-2">
                <span class="text-sm font-extrabold text-orange-700">Posisi Penjelajah B (Oranye)</span>
                <span id="pos2-label-b" class="font-mono text-lg font-extrabold text-orange-700">-2</span>
              </div>
              <input id="pos2-slider-b" type="range" min="-10" max="10" value="-2" class="w-full horizontal-slider slider-b" />
            </div>
          </div>

          <!-- Real-time Comparison Box -->
          <div class="bg-white border-2 border-ocean-300 rounded-2xl p-4 sm:p-5 flex flex-col sm:flex-row items-center justify-between gap-4">
            <div class="flex items-center gap-3 font-mono text-2xl sm:text-3xl font-extrabold">
              <span class="px-3.5 py-1.5 rounded-xl bg-ocean-100 text-ocean-800" id="pos2-comp-a">-6</span>
              <span class="px-3.5 py-1.5 rounded-xl bg-amber-300 text-ocean-950 shadow-sm" id="pos2-comp-symbol">&lt;</span>
              <span class="px-3.5 py-1.5 rounded-xl bg-orange-100 text-orange-800" id="pos2-comp-b">-2</span>
            </div>
            <p id="pos2-comp-reason" class="text-sm sm:text-base text-slate-700 font-medium text-center sm:text-left flex-1">
              Karena <strong>-6</strong> berada di sebelah <strong>kiri</strong> dari <strong>-2</strong> pada garis bilangan, maka <strong>-6 &lt; -2</strong> (-6 lebih kecil dari -2).
            </p>
          </div>
        </div>

        <!-- MISI POS 2 -->
        <div class="mt-7 bg-gradient-to-r from-ocean-900 to-ocean-800 text-white rounded-2xl p-5 sm:p-6 shadow-lg">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-4">
            <div>
              <h3 class="text-lg font-extrabold text-amber-300">🎯 Misi Pos 2: Bandingkan & Urutkan Titik Ekspedisi</h3>
              <p class="text-xs sm:text-sm text-sky-100">Gunakan bantuan garis bilangan di atas jika ragu. Selesaikan ketiga tantangan untuk meraih <strong>Bintang 2</strong>.</p>
            </div>
            <span id="pos2-mission-status" class="text-xs font-bold px-3 py-1 rounded-full bg-white/10 text-sky-200 self-start">Belum Selesai</span>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
            <!-- Challenge 1 -->
            <div class="bg-white/10 border border-white/15 rounded-xl p-4 space-y-2.5">
              <div class="text-xs font-bold text-sky-300">Tantangan 1 (Dua Bilangan Negatif)</div>
              <p class="text-sm">Bandingkan <span class="font-mono font-bold text-amber-300">-9</span> dan <span class="font-mono font-bold text-amber-300">-4</span>:</p>
              <select id="p2-q1" class="w-full rounded-lg bg-ocean-950 border border-sky-400/40 text-white px-3 py-2 text-sm font-mono focus:outline-none focus:border-amber-400">
                <option value="">-- Pilih Tanda --</option>
                <option value="<">-9 &lt; -4 (-9 lebih kecil)</option>
                <option value=">">-9 &gt; -4 (-9 lebih besar)</option>
                <option value="=">-9 = -4 (sama besar)</option>
              </select>
            </div>

            <!-- Challenge 2 -->
            <div class="bg-white/10 border border-white/15 rounded-xl p-4 space-y-2.5">
              <div class="text-xs font-bold text-sky-300">Tantangan 2 (Negatif vs Nol)</div>
              <p class="text-sm">Bandingkan <span class="font-mono font-bold text-amber-300">0</span> dan <span class="font-mono font-bold text-amber-300">-5</span>:</p>
              <select id="p2-q2" class="w-full rounded-lg bg-ocean-950 border border-sky-400/40 text-white px-3 py-2 text-sm font-mono focus:outline-none focus:border-amber-400">
                <option value="">-- Pilih Tanda --</option>
                <option value="<">0 &lt; -5 (0 lebih kecil)</option>
                <option value=">">0 &gt; -5 (0 lebih besar)</option>
                <option value="=">0 = -5 (sama besar)</option>
              </select>
            </div>

            <!-- Challenge 3 -->
            <div class="bg-white/10 border border-white/15 rounded-xl p-4 space-y-2.5">
              <div class="text-xs font-bold text-sky-300">Tantangan 3 (Mengurutkan)</div>
              <p class="text-sm">Urutkan bilangan <span class="font-mono font-bold text-amber-300">3, -7, 0, -2</span> dari <strong>terkecil ke terbesar</strong>:</p>
              <select id="p2-q3" class="w-full rounded-lg bg-ocean-950 border border-sky-400/40 text-white px-3 py-2 text-sm font-mono focus:outline-none focus:border-amber-400">
                <option value="">-- Pilih Urutan --</option>
                <option value="wrong1">-2, -7, 0, 3</option>
                <option value="correct">-7, -2, 0, 3</option>
                <option value="wrong2">3, 0, -2, -7</option>
              </select>
            </div>
          </div>

          <div id="pos2-feedback" class="mt-4 text-sm font-semibold hidden"></div>

          <div class="mt-5 flex flex-wrap items-center justify-between gap-3">
            <button type="button" onclick="checkPos2Mission()" class="px-5 py-2.5 rounded-xl bg-amber-400 hover:bg-amber-300 text-ocean-950 font-extrabold text-sm transition shadow-md cursor-pointer">
              Periksa Jawaban Misi 2
            </button>
            <button id="btn-next-2" type="button" onclick="goToStage(3)" disabled
              class="px-5 py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 disabled:bg-slate-600 disabled:text-slate-300 disabled:cursor-not-allowed text-white font-bold text-sm transition flex items-center gap-2">
              <span>Lanjut ke Pos 3</span>
              <span>→</span>
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- POS 3: EKSPLORASI OPERASI PENJUMLAHAN & PENGURANGAN       -->
    <!-- ========================================================= -->
    <section id="stage-3" class="stage-section hidden space-y-6">
      <div class="glass-card rounded-3xl p-5 sm:p-7">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-3 border-b border-ocean-100 pb-4 mb-6">
          <div>
            <span class="inline-block px-3 py-1 rounded-full bg-sky-100 text-ocean-800 text-xs font-bold uppercase tracking-wider mb-1">Pos 3 • Operasi Hitung</span>
            <h2 class="text-xl sm:text-2xl font-extrabold text-ocean-950">Simulator Penjumlahan & Pengurangan Bilangan Bulat</h2>
            <p class="text-sm text-slate-600 mt-1">
              Atur posisi awal kapal selam, pilih operasi tambah (<code class="font-mono font-bold">+</code>) atau kurang (<code class="font-mono font-bold">-</code>), lalu amati arah pergerakan di garis bilangan!
            </p>
          </div>
          <div id="badge-pos-3" class="self-start md:self-center"></div>
        </div>

        <!-- Simulator Sandbox -->
        <div class="bg-gradient-to-b from-ocean-50 to-sky-100/70 border-2 border-ocean-200 rounded-2xl p-4 sm:p-6 space-y-6">
          <!-- Control Panel -->
          <div class="grid grid-cols-1 sm:grid-cols-4 gap-3 items-end bg-white p-4 rounded-2xl border border-ocean-200 shadow-sm">
            <div>
              <label for="op-start" class="block text-xs font-extrabold uppercase tracking-wider text-ocean-800 mb-1.5">1. Posisi Awal (a)</label>
              <select id="op-start" onchange="runOperationSimulation()" class="w-full rounded-xl border-2 border-ocean-300 bg-ocean-50 px-3 py-2.5 font-mono text-base font-extrabold text-ocean-950 focus:outline-none focus:border-amber-500">
                <!-- Populated by JS (-6 to 6) -->
              </select>
            </div>

            <div>
              <label for="op-sign" class="block text-xs font-extrabold uppercase tracking-wider text-ocean-800 mb-1.5">2. Operasi</label>
              <select id="op-sign" onchange="runOperationSimulation()" class="w-full rounded-xl border-2 border-amber-400 bg-amber-50 px-3 py-2.5 font-mono text-base font-extrabold text-ocean-950 focus:outline-none focus:border-ocean-600">
                <option value="+">+ (Tambah / Naik)</option>
                <option value="-">- (Kurang / Turun)</option>
              </select>
            </div>

            <div>
              <label for="op-second" class="block text-xs font-extrabold uppercase tracking-wider text-ocean-800 mb-1.5">3. Langkah (b)</label>
              <select id="op-second" onchange="runOperationSimulation()" class="w-full rounded-xl border-2 border-ocean-300 bg-ocean-50 px-3 py-2.5 font-mono text-base font-extrabold text-ocean-950 focus:outline-none focus:border-amber-500">
                <!-- Populated by JS (-6 to 6) -->
              </select>
            </div>

            <div>
              <button type="button" onclick="runOperationSimulation()" class="w-full py-2.5 px-4 rounded-xl bg-ocean-700 hover:bg-ocean-800 text-white font-extrabold text-sm shadow transition cursor-pointer">
                ▶ Jalankan Gerak
              </button>
            </div>
          </div>

          <!-- Visual Number Line (-12 to +12) with SVG Arrow Arcs -->
          <div class="bg-white rounded-2xl border border-ocean-200 p-4 overflow-x-auto">
            <div class="min-w-[680px]">
              <svg id="pos3-svg" viewBox="0 0 720 175" class="w-full h-auto select-none">
                <!-- Background Grid Zone -->
                <rect x="0" y="0" width="360" height="175" fill="#fff1f2" opacity="0.45" />
                <rect x="360" y="0" width="360" height="175" fill="#f0fdf4" opacity="0.45" />
                <line x1="360" y1="10" x2="360" y2="155" stroke="#94a3b8" stroke-dasharray="4 4" stroke-width="1.5" />
                
                <!-- Dynamic Arrows Group -->
                <g id="pos3-arrows-layer"></g>

                <!-- Number Line Base -->
                <line x1="20" y1="125" x2="700" y2="125" stroke="#1e293b" stroke-width="3" stroke-linecap="round" />
                
                <!-- Ticks Group -->
                <g id="pos3-ticks-layer"></g>

                <!-- Submarine / Explorer Marker -->
                <g id="pos3-sub-marker" transform="translate(360, 125)">
                  <circle cx="0" cy="0" r="9" fill="#f59e0b" stroke="#0f172a" stroke-width="2.5" />
                </g>
              </svg>
            </div>
          </div>

          <!-- Result & Conceptual Narrative -->
          <div class="grid grid-cols-1 md:grid-cols-12 gap-4 items-center bg-ocean-950 text-white rounded-2xl p-4 sm:p-5">
            <div class="md:col-span-5 text-center md:text-left border-b md:border-b-0 md:border-r border-ocean-800 pb-3 md:pb-0 md:pr-4">
              <div class="text-xs uppercase tracking-wider text-sky-300 font-bold mb-1">Bentuk Matematika</div>
              <div id="pos3-equation" class="font-mono text-2xl sm:text-3xl font-extrabold text-amber-300">
                -3 − (-5) = 2
              </div>
            </div>
            <div class="md:col-span-7 space-y-1.5">
              <div class="text-xs uppercase tracking-wider text-emerald-300 font-bold">Penjelasan Arah Gerak & Konteks Nyata</div>
              <p id="pos3-narrative" class="text-sm text-sky-100 leading-relaxed">
                Mulai dari posisi <strong>-3</strong>. Operasi pengurangan (<code class="font-mono">-</code>) membuat arah berbalik, lalu bilangan negatif (<code class="font-mono">-5</code>) melangkah mundur dari arah balik tersebut sehingga bergerak <strong>5 satuan ke kanan</strong> dan tiba di <strong>2</strong>.
              </p>
            </div>
          </div>
        </div>

        <!-- MISI POS 3 -->
        <div class="mt-7 bg-gradient-to-r from-ocean-900 to-ocean-800 text-white rounded-2xl p-5 sm:p-6 shadow-lg">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-4">
            <div>
              <h3 class="text-lg font-extrabold text-amber-300">🎯 Misi Pos 3: Uji Operasi Kapal Selam</h3>
              <p class="text-xs sm:text-sm text-sky-100">Gunakan simulator di atas untuk membantu menemukan hasilnya! Selesaikan ketiga kasus untuk meraih <strong>Bintang 3</strong>.</p>
            </div>
            <span id="pos3-mission-status" class="text-xs font-bold px-3 py-1 rounded-full bg-white/10 text-sky-200 self-start">Belum Selesai</span>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
            <!-- Case 1 -->
            <div class="bg-white/10 border border-white/15 rounded-xl p-4 space-y-2.5">
              <div class="text-xs font-bold text-sky-300">Kasus 1 (Penjumlahan Negatif)</div>
              <p class="text-sm">Kapal berada di kedalaman <span class="font-mono font-bold text-amber-300">-2</span> m, lalu menyelam lagi sejauh <span class="font-mono font-bold text-amber-300">4</span> m (<span class="font-mono">-2 + (-4)</span>):</p>
              <select id="p3-q1" class="w-full rounded-lg bg-ocean-950 border border-sky-400/40 text-white px-3 py-2 text-sm font-mono focus:outline-none focus:border-amber-400">
                <option value="">-- Pilih Hasil --</option>
                <option value="2">2</option>
                <option value="-2">-2</option>
                <option value="-6">-6</option>
                <option value="6">6</option>
              </select>
            </div>

            <!-- Case 2 -->
            <div class="bg-white/10 border border-white/15 rounded-xl p-4 space-y-2.5">
              <div class="text-xs font-bold text-sky-300">Kasus 2 (Pengurangan Melewati Nol)</div>
              <p class="text-sm">Suhu awal ruangan <span class="font-mono font-bold text-amber-300">3</span> °C, kemudian turun sebesar <span class="font-mono font-bold text-amber-300">7</span> °C (<span class="font-mono">3 - 7</span>):</p>
              <select id="p3-q2" class="w-full rounded-lg bg-ocean-950 border border-sky-400/40 text-white px-3 py-2 text-sm font-mono focus:outline-none focus:border-amber-400">
                <option value="">-- Pilih Hasil --</option>
                <option value="4">4</option>
                <option value="-4">-4</option>
                <option value="-10">-10</option>
                <option value="10">10</option>
              </select>
            </div>

            <!-- Case 3 -->
            <div class="bg-white/10 border border-white/15 rounded-xl p-4 space-y-2.5">
              <div class="text-xs font-bold text-sky-300">Kasus 3 (Pengurangan Bilangan Negatif)</div>
              <p class="text-sm">Hitunglah hasil dari operasi <span class="font-mono font-bold text-amber-300">-4 - (-6)</span>:</p>
              <select id="p3-q3" class="w-full rounded-lg bg-ocean-950 border border-sky-400/40 text-white px-3 py-2 text-sm font-mono focus:outline-none focus:border-amber-400">
                <option value="">-- Pilih Hasil --</option>
                <option value="-10">-10</option>
                <option value="-2">-2</option>
                <option value="2">2</option>
                <option value="10">10</option>
              </select>
            </div>
          </div>

          <div id="pos3-feedback" class="mt-4 text-sm font-semibold hidden"></div>

          <div class="mt-5 flex flex-wrap items-center justify-between gap-3">
            <button type="button" onclick="checkPos3Mission()" class="px-5 py-2.5 rounded-xl bg-amber-400 hover:bg-amber-300 text-ocean-950 font-extrabold text-sm transition shadow-md cursor-pointer">
              Periksa Jawaban Misi 3
            </button>
            <button id="btn-next-3" type="button" onclick="goToStage(4)" disabled
              class="px-5 py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 disabled:bg-slate-600 disabled:text-slate-300 disabled:cursor-not-allowed text-white font-bold text-sm transition flex items-center gap-2">
              <span>Lanjut ke Pos 4</span>
              <span>→</span>
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- POS 4: KESIMPULAN TERBIMBING (JURNAL PENEMUAN)            -->
    <!-- ========================================================= -->
    <section id="stage-4" class="stage-section hidden space-y-6">
      <div class="glass-card rounded-3xl p-5 sm:p-7">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-3 border-b border-ocean-100 pb-4 mb-6">
          <div>
            <span class="inline-block px-3 py-1 rounded-full bg-amber-100 text-amber-900 text-xs font-bold uppercase tracking-wider mb-1">Pos 4 • Jurnal Penemuan</span>
            <h2 class="text-xl sm:text-2xl font-extrabold text-ocean-950">Merumuskan Kesimpulan Eksplorasi</h2>
            <p class="text-sm text-slate-600 mt-1">
              Lengkapi catatan Jurnal Penjelajah berikut berdasarkan hasil pengamatanmu di Pos 1, Pos 2, dan Pos 3 untuk memperoleh <strong>Bintang 4</strong>!
            </p>
          </div>
          <div id="badge-pos-4" class="self-start md:self-center"></div>
        </div>

        <div class="bg-amber-50/70 border-2 border-amber-200 rounded-2xl p-5 sm:p-7 space-y-6">
          <!-- Kesimpulan 1 -->
          <div class="bg-white rounded-xl p-4 sm:p-5 border border-amber-200/80 shadow-sm space-y-2">
            <div class="flex items-center gap-2 text-xs font-extrabold uppercase tracking-wider text-ocean-700">
              <span class="w-6 h-6 rounded-full bg-ocean-600 text-white flex items-center justify-center">1</span>
              <span>Komposisi Bilangan Bulat</span>
            </div>
            <p class="text-sm sm:text-base text-slate-800 leading-loose">
              Himpunan bilangan bulat terdiri atas tiga bagian utama, yaitu bilangan bulat positif, bilangan
              <select id="j-1a" class="mx-1 rounded-lg border-2 border-ocean-300 bg-ocean-50 px-2.5 py-1 font-bold text-ocean-900 focus:outline-none focus:border-amber-500">
                <option value="">[pilih]</option>
                <option value="nol">nol (0)</option>
                <option value="pecahan">pecahan</option>
                <option value="desimal">desimal</option>
              </select>,
              dan bilangan bulat negatif yang penulisannya selalu diawali dengan tanda
              <select id="j-1b" class="mx-1 rounded-lg border-2 border-ocean-300 bg-ocean-50 px-2.5 py-1 font-bold text-ocean-900 focus:outline-none focus:border-amber-500">
                <option value="">[pilih]</option>
                <option value="plus">tambah (+)</option>
                <option value="minus">minus (-)</option>
                <option value="kali">kali (×)</option>
              </select>.
            </p>
            <div id="j-fb-1" class="text-xs font-semibold hidden"></div>
          </div>

          <!-- Kesimpulan 2 -->
          <div class="bg-white rounded-xl p-4 sm:p-5 border border-amber-200/80 shadow-sm space-y-2">
            <div class="flex items-center gap-2 text-xs font-extrabold uppercase tracking-wider text-ocean-700">
              <span class="w-6 h-6 rounded-full bg-ocean-600 text-white flex items-center justify-center">2</span>
              <span>Aturan Nilai pada Garis Bilangan</span>
            </div>
            <p class="text-sm sm:text-base text-slate-800 leading-loose">
              Pada garis bilangan mendatar, semakin ke <strong>kanan</strong> letak suatu bilangan maka nilainya semakin
              <select id="j-2a" class="mx-1 rounded-lg border-2 border-ocean-300 bg-ocean-50 px-2.5 py-1 font-bold text-ocean-900 focus:outline-none focus:border-amber-500">
                <option value="">[pilih]</option>
                <option value="besar">besar</option>
                <option value="kecil">kecil</option>
                <option value="sama">sama saja</option>
              </select>,
              sedangkan semakin ke <strong>kiri</strong> letak suatu bilangan maka nilainya semakin
              <select id="j-2b" class="mx-1 rounded-lg border-2 border-ocean-300 bg-ocean-50 px-2.5 py-1 font-bold text-ocean-900 focus:outline-none focus:border-amber-500">
                <option value="">[pilih]</option>
                <option value="besar">besar</option>
                <option value="kecil">kecil</option>
                <option value="netral">netral</option>
              </select>.
            </p>
            <div id="j-fb-2" class="text-xs font-semibold hidden"></div>
          </div>

          <!-- Kesimpulan 3 -->
          <div class="bg-white rounded-xl p-4 sm:p-5 border border-amber-200/80 shadow-sm space-y-2">
            <div class="flex items-center gap-2 text-xs font-extrabold uppercase tracking-wider text-ocean-700">
              <span class="w-6 h-6 rounded-full bg-ocean-600 text-white flex items-center justify-center">3</span>
              <span>Pola Operasi Penjumlahan & Pengurangan</span>
            </div>
            <p class="text-sm sm:text-base text-slate-800 leading-loose">
              Menjumlahkan dengan bilangan negatif (<span class="font-mono font-bold">a + (-b)</span>) menggerakkan posisi ke arah
              <select id="j-3a" class="mx-1 rounded-lg border-2 border-ocean-300 bg-ocean-50 px-2.5 py-1 font-bold text-ocean-900 focus:outline-none focus:border-amber-500">
                <option value="">[pilih]</option>
                <option value="kiri">kiri (berkurang)</option>
                <option value="kanan">kanan (bertambah)</option>
              </select>.
              Sebaliknya, mengurangkan dengan bilangan negatif (<span class="font-mono font-bold">a - (-b)</span>) membuat arah berbalik ke
              <select id="j-3b" class="mx-1 rounded-lg border-2 border-ocean-300 bg-ocean-50 px-2.5 py-1 font-bold text-ocean-900 focus:outline-none focus:border-amber-500">
                <option value="">[pilih]</option>
                <option value="kiri">kiri</option>
                <option value="kanan">kanan</option>
              </select>,
              sehingga hasilnya sama dengan <span class="font-mono font-bold text-ocean-800">a + b</span>.
            </p>
            <div id="j-fb-3" class="text-xs font-semibold hidden"></div>
          </div>

          <div id="pos4-overall-feedback" class="text-sm font-bold hidden"></div>

          <div class="flex flex-wrap items-center justify-between gap-3 pt-2">
            <button type="button" onclick="checkPos4Journal()" class="px-6 py-3 rounded-xl bg-amber-400 hover:bg-amber-300 text-ocean-950 font-extrabold text-sm transition shadow-md cursor-pointer">
              Validasi Jurnal Kesimpulan
            </button>
            <button id="btn-next-4" type="button" onclick="goToStage(5)" disabled
              class="px-6 py-3 rounded-xl bg-emerald-600 hover:bg-emerald-500 disabled:bg-slate-400 disabled:cursor-not-allowed text-white font-bold text-sm transition flex items-center gap-2">
              <span>Lanjut ke Evaluasi Akhir (Pos 5)</span>
              <span>→</span>
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- POS 5: EVALUASI AKHIR & APRESIASI BINTANG EKSPEDISI       -->
    <!-- ========================================================= -->
    <section id="stage-5" class="stage-section hidden space-y-6">
      <div class="glass-card rounded-3xl p-5 sm:p-7">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-3 border-b border-ocean-100 pb-4 mb-6">
          <div>
            <span class="inline-block px-3 py-1 rounded-full bg-emerald-100 text-emerald-900 text-xs font-bold uppercase tracking-wider mb-1">Pos 5 • Evaluasi Akhir</span>
            <h2 class="text-xl sm:text-2xl font-extrabold text-ocean-950">Uji Kompetensi Ekspedisi Bilangan Bulat</h2>
            <p class="text-sm text-slate-600 mt-1">
              Kerjakan 6 soal evaluasi mandiri berikut tanpa bantuan simulator. Raih skor minimal <strong>70</strong> untuk mendapatkan <strong>Bintang 5</strong>!
            </p>
          </div>
          <div id="badge-pos-5" class="self-start md:self-center"></div>
        </div>

        <!-- QUIZ CONTAINER -->
        <div id="quiz-active-panel" class="space-y-6">
          <!-- Question Number Pills -->
          <div class="flex flex-wrap items-center justify-between gap-3 bg-ocean-50 p-3.5 rounded-2xl border border-ocean-200">
            <div class="flex flex-wrap items-center gap-2" id="quiz-nav-pills">
              <!-- Pills 1-6 rendered by JS -->
            </div>
            <div class="text-xs font-bold text-ocean-800">
              Terjawab: <span id="quiz-answered-count" class="font-mono text-sm">0</span>/6 Soal
            </div>
          </div>

          <!-- Active Question Card -->
          <div class="bg-white border-2 border-ocean-200 rounded-2xl p-5 sm:p-6 shadow-sm space-y-5">
            <div class="flex items-center justify-between">
              <span id="quiz-q-badge" class="px-3 py-1 rounded-lg bg-ocean-900 text-white text-xs font-extrabold">Soal 1 dari 6</span>
              <span id="quiz-q-topic" class="text-xs font-bold text-ocean-600 uppercase tracking-wider">Konteks Nyata</span>
            </div>

            <p id="quiz-q-text" class="text-base sm:text-lg font-bold text-slate-900 leading-relaxed">
              <!-- Question text -->
            </p>

            <div id="quiz-options-list" class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <!-- Options rendered by JS -->
            </div>
          </div>

          <!-- Navigation Buttons -->
          <div class="flex flex-wrap items-center justify-between gap-3">
            <div class="flex items-center gap-2">
              <button id="quiz-prev-btn" type="button" onclick="prevQuizQuestion()"
                class="px-4 py-2.5 rounded-xl bg-slate-200 hover:bg-slate-300 text-slate-800 font-bold text-sm transition">
                ← Sebelumnya
              </button>
              <button id="quiz-next-btn" type="button" onclick="nextQuizQuestion()"
                class="px-4 py-2.5 rounded-xl bg-ocean-600 hover:bg-ocean-700 text-white font-bold text-sm transition">
                Selanjutnya →
              </button>
            </div>

            <button type="button" onclick="submitFinalEvaluation()"
              class="px-6 py-2.5 rounded-xl bg-gradient-to-r from-emerald-600 to-teal-600 hover:from-emerald-500 hover:to-teal-500 text-white font-extrabold text-sm shadow-lg transition cursor-pointer">
              ✓ Selesai Evaluasi & Lihat Hasil
            </button>
          </div>
        </div>

        <!-- REKAPITULASI HASIL & APRESIASI BINTANG (Hidden until submitted) -->
        <div id="quiz-result-panel" class="hidden space-y-6">
          <!-- Trophy & Score Banner -->
          <div class="bg-gradient-to-br from-ocean-950 via-ocean-900 to-teal-900 text-white rounded-3xl p-6 sm:p-8 border-2 border-amber-400 shadow-xl">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
              <div class="lg:col-span-7 space-y-3 text-center lg:text-left">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-400/20 border border-amber-400/50 text-amber-300 text-xs font-extrabold uppercase tracking-wider">
                  Sertifikat Capaian Ekspedisi
                </div>
                <h3 class="text-2xl sm:text-3xl font-extrabold text-white">
                  Selamat, <span id="res-explorer-name" class="text-amber-300">Penjelajah Hebat</span>!
                </h3>
                <p id="res-explorer-class" class="text-sm text-sky-200 font-medium">Kelas 7 SMP • Eco-Marine Expedition</p>
                <div class="pt-2 flex flex-wrap justify-center lg:justify-start gap-3">
                  <div class="bg-white/10 border border-white/15 rounded-2xl px-4 py-3">
                    <div class="text-xs text-sky-300 font-semibold">Predikat Penjelajah</div>
                    <div id="res-predicate" class="text-base sm:text-lg font-extrabold text-emerald-300">Navigator Utama</div>
                  </div>
                  <div class="bg-white/10 border border-white/15 rounded-2xl px-4 py-3">
                    <div class="text-xs text-sky-300 font-semibold">Total Bintang</div>
                    <div class="text-base sm:text-lg font-extrabold text-amber-300 font-mono"><span id="res-star-total">5</span> / 5 Bintang</div>
                  </div>
                </div>
              </div>

              <!-- Score Circle -->
              <div class="lg:col-span-5 flex flex-col items-center justify-center bg-white/10 border border-white/15 rounded-2xl p-5">
                <div class="text-xs uppercase tracking-widest text-sky-200 font-bold mb-1">Nilai Evaluasi Akhir</div>
                <div class="text-5xl sm:text-6xl font-black font-mono text-amber-300" id="res-score-number">100</div>
                <div class="text-xs text-sky-200 mt-1" id="res-correct-summary">Benar 6 dari 6 soal</div>
              </div>
            </div>

            <!-- 5 Stars Breakdown Grid -->
            <div class="mt-6 pt-5 border-t border-white/15">
              <div class="text-xs font-bold uppercase tracking-wider text-sky-200 mb-3 text-center lg:text-left">Rincian Perolehan Bintang Tiap Pos:</div>
              <div id="res-stars-breakdown" class="grid grid-cols-2 sm:grid-cols-5 gap-2.5">
                <!-- 5 Star badges rendered by JS -->
              </div>
            </div>
          </div>

          <!-- Full 5-Star Celebration & Expedition Replay Banner -->
          <div id="five-star-celebration-banner" class="hidden bg-gradient-to-r from-amber-400 via-yellow-300 to-amber-400 text-ocean-950 rounded-3xl p-5 sm:p-6 border-2 border-amber-500 shadow-xl">
            <div class="flex flex-col md:flex-row items-center justify-between gap-4">
              <div class="flex items-center gap-4 text-center md:text-left">
                <div class="w-14 h-14 rounded-2xl bg-ocean-950 text-amber-300 flex items-center justify-center text-3xl shadow-md shrink-0">
                  🏆
                </div>
                <div>
                  <div class="text-xs font-black uppercase tracking-wider text-ocean-800">Misi Ekspedisi Sempurna • 5/5 Bintang</div>
                  <h4 class="text-lg sm:text-xl font-extrabold text-ocean-950">Selamat! Kamu Berhasil Mengumpulkan Semua 5 Bintang!</h4>
                  <p class="text-xs sm:text-sm font-medium text-ocean-900 mt-0.5">
                    Seluruh pos penemuan konsep, garis bilangan, operasi hitung, jurnal, dan evaluasi telah kamu taklukkan.
                  </p>
                </div>
              </div>
              <button type="button" onclick="resetFullExpedition()"
                class="px-6 py-3 rounded-2xl bg-ocean-950 hover:bg-ocean-800 text-amber-300 font-extrabold text-sm shadow-lg transition shrink-0 cursor-pointer">
                🔄 Ulangi Ekspedisi dari Awal
              </button>
            </div>
          </div>

          <!-- Action Retry & Reset Buttons -->
          <div class="flex flex-wrap items-center justify-between gap-3 bg-ocean-50 border border-ocean-200 rounded-2xl p-4">
            <p class="text-sm text-slate-700 font-medium">
              Ingin mengulang kuis Pos 5 saja atau memulai ulang seluruh petualangan dari Pos 1?
            </p>
            <div class="flex flex-wrap items-center gap-2.5">
              <button type="button" onclick="retryFinalEvaluation()"
                class="px-4 py-2.5 rounded-xl bg-ocean-700 hover:bg-ocean-800 text-white font-bold text-sm transition cursor-pointer">
                ↻ Ulangi Evaluasi Pos 5
              </button>
              <button type="button" onclick="resetFullExpedition()"
                class="px-4 py-2.5 rounded-xl bg-amber-500 hover:bg-amber-400 text-ocean-950 font-extrabold text-sm transition shadow-sm cursor-pointer">
                🔄 Ulangi Ekspedisi
              </button>
            </div>
          </div>

          <!-- Detailed Answer Explanations -->
          <div class="space-y-4">
            <h4 class="text-lg font-extrabold text-ocean-950 flex items-center gap-2">
              <span>📘 Pembahasan Singkat Setiap Soal</span>
            </h4>
            <div id="res-explanations-list" class="space-y-3">
              <!-- Explanations rendered by JS -->
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <script>
    // =========================================================================
    // GLOBAL APPLICATION STATE
    // =========================================================================
    const state = {
      currentStage: 1,
      unlockedStage: 1,
      stars: [false, false, false, false, false], // Pos 1 to Pos 5
      quiz: {
        currentIdx: 0,
        userAnswers: [null, null, null, null, null, null],
        submitted: false
      }
    };

    const stageMeta = [
      { id: 1, short: "Pos 1", title: "Penemuan Konsep" },
      { id: 2, short: "Pos 2", title: "Garis Bilangan" },
      { id: 3, short: "Pos 3", title: "Operasi Hitung" },
      { id: 4, short: "Pos 4", title: "Jurnal Simpulan" },
      { id: 5, short: "Pos 5", title: "Evaluasi Akhir" }
    ];

    // Bank 6 Soal Evaluasi Akhir (Pos 5)
    const evalQuestions = [
      {
        topic: "Konteks Nyata Bilangan Bulat",
        question: "Sebuah kapal selam penelitian berada pada kedalaman 35 meter di bawah permukaan laut, sedangkan drone pemantau terbang 42 meter di atas permukaan laut. Penulisan bilangan bulat yang tepat untuk posisi kapal selam dan drone secara berturut-turut adalah ...",
        options: [
          "35 dan 42",
          "-35 dan 42",
          "35 dan -42",
          "-35 dan -42"
        ],
        correct: 1,
        explanation: "Permukaan laut adalah titik 0. Kedalaman di bawah permukaan laut dinyatakan dengan bilangan negatif (-35), sedangkan ketinggian di atas permukaan laut dinyatakan dengan bilangan positif (42)."
      },
      {
        topic: "Membandingkan Bilangan Bulat",
        question: "Perhatikan pernyataan perbandingan bilangan bulat berikut:\n(i) -8 > -3\n(ii) -5 < 0\n(iii) -12 < -7\n(iv) 4 < -9\nPernyataan yang benar adalah ...",
        options: [
          "(i) dan (ii)",
          "(i) dan (iv)",
          "(ii) dan (iii)",
          "(iii) dan (iv)"
        ],
        correct: 2,
        explanation: "Pada garis bilangan, -5 berada di sebelah kiri 0 sehingga -5 < 0 (benar), dan -12 berada di sebelah kiri -7 sehingga -12 < -7 (benar). Sebaliknya -8 lebih kecil dari -3."
      },
      {
        topic: "Mengurutkan Bilangan Bulat",
        question: "Suhu di empat kota ekspedisi tercatat sebagai berikut: Kota A (-4 °C), Kota B (5 °C), Kota C (-9 °C), dan Kota D (0 °C). Urutan kota dari yang suhunya paling dingin ke paling hangat adalah ...",
        options: [
          "Kota C, Kota A, Kota D, Kota B",
          "Kota A, Kota C, Kota D, Kota B",
          "Kota B, Kota D, Kota A, Kota C",
          "Kota C, Kota D, Kota A, Kota B"
        ],
        correct: 0,
        explanation: "Suhu paling dingin berarti bilangan terkecil. Urutan dari terkecil ke terbesar adalah -9 (Kota C), -4 (Kota A), 0 (Kota D), dan 5 (Kota B)."
      },
      {
        topic: "Penjumlahan Bilangan Bulat",
        question: "Hasil dari -11 + 6 adalah ...",
        options: [
          "-17",
          "-5",
          "5",
          "17"
        ],
        correct: 1,
        explanation: "Mulai dari titik -11 pada garis bilangan, kemudian ditambah 6 berarti bergerak 6 langkah ke kanan sehingga tiba di titik -5."
      },
      {
        topic: "Pengurangan Bilangan Negatif",
        question: "Hasil dari -7 - (-12) adalah ...",
        options: [
          "-19",
          "-5",
          "5",
          "19"
        ],
        correct: 2,
        explanation: "Mengurangkan dengan bilangan negatif sama dengan menjumlahkan lawannya: -7 - (-12) = -7 + 12 = 5."
      },
      {
        topic: "Pemecahan Masalah Kontekstual",
        question: "Suhu udara di puncak gunung pada pukul 04.00 pagi adalah -6 °C. Saat matahari terbit hingga siang hari, suhu naik sebesar 14 °C. Suhu di puncak gunung pada siang hari adalah ...",
        options: [
          "-20 °C",
          "-8 °C",
          "8 °C",
          "20 °C"
        ],
        correct: 2,
        explanation: "Suhu awal -6 °C naik 14 °C ditulis -6 + 14. Bergerak 14 satuan ke kanan dari -6 menghasilkan 8 °C."
      }
    ];

    // =========================================================================
    // UTILITY: TOAST NOTIFICATION (NO ALERT/CONFIRM)
    // =========================================================================
    function showToast(message, type = "info") {
      const container = document.getElementById("toast-container");
      const toast = document.createElement("div");
      const styles = {
        success: "bg-emerald-900 border-emerald-400 text-emerald-50",
        error: "bg-rose-900 border-rose-400 text-rose-50",
        info: "bg-ocean-950 border-sky-400 text-sky-50"
      };
      toast.className = `pointer-events-auto border-l-4 px-4 py-3 rounded-xl shadow-xl text-xs sm:text-sm font-semibold transition-all duration-300 ${styles[type] || styles.info}`;
      toast.innerHTML = message;
      container.appendChild(toast);

      setTimeout(() => {
        toast.style.opacity = "0";
        toast.style.transform = "translateY(8px)";
        setTimeout(() => toast.remove(), 300);
      }, 3600);
    }

    // =========================================================================
    // STAR & STEPPER RENDERING
    // =========================================================================
    function renderStarSVG(earned, sizeClass = "w-5 h-5") {
      if (earned) {
        return `<svg class="${sizeClass} text-amber-400 drop-shadow animate-star" fill="currentColor" viewBox="0 0 24 24">
          <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
        </svg>`;
      }
      return `<svg class="${sizeClass} text-slate-400/60" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
      </svg>`;
    }

    function updateHeaderAndStepper() {
      // Update Header Stars
      const totalEarned = state.stars.filter(Boolean).length;
      document.getElementById("total-stars-count").textContent = totalEarned;
      const headerIcons = document.getElementById("header-stars-icons");
      headerIcons.innerHTML = state.stars.map(s => renderStarSVG(s, "w-4 h-4 sm:w-5 sm:h-5")).join("");

      // Update Stepper Buttons
      const stepper = document.getElementById("stepper-container");
      stepper.innerHTML = stageMeta.map((st, idx) => {
        const isCurrent = state.currentStage === st.id;
        const isUnlocked = st.id <= state.unlockedStage;
        const hasStar = state.stars[idx];

        let cardStyle = "";
        if (isCurrent) {
          cardStyle = "bg-ocean-900 text-white border-2 border-amber-400 shadow-md";
        } else if (isUnlocked) {
          cardStyle = "bg-white hover:bg-ocean-50 text-ocean-950 border border-ocean-200 cursor-pointer";
        } else {
          cardStyle = "bg-slate-100/80 text-slate-400 border border-slate-200 cursor-not-allowed opacity-75";
        }

        return `
          <button type="button" onclick="goToStage(${st.id})" ${!isUnlocked ? "disabled" : ""}
            class="flex items-center justify-between gap-2 px-3 py-2.5 rounded-xl transition text-left ${cardStyle}">
            <div class="min-w-0">
              <div class="text-[11px] font-extrabold uppercase tracking-wider ${isCurrent ? "text-amber-300" : "text-ocean-600"}">
                ${st.short} ${!isUnlocked ? "🔒" : ""}
              </div>
              <div class="text-xs sm:text-sm font-bold truncate">${st.title}</div>
            </div>
            <div class="shrink-0">
              ${renderStarSVG(hasStar, "w-5 h-5")}
            </div>
          </button>
        `;
      }).join("");

      // Update Stage Corner Badges
      for (let i = 1; i <= 5; i++) {
        const badgeEl = document.getElementById(`badge-pos-${i}`);
        if (!badgeEl) continue;
        if (state.stars[i - 1]) {
          badgeEl.innerHTML = `<span class="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-full bg-amber-100 border border-amber-300 text-amber-900 text-xs font-extrabold">
            ${renderStarSVG(true, "w-4 h-4")} Bintang Pos ${i} Diraih!
          </span>`;
        } else {
          badgeEl.innerHTML = `<span class="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-full bg-slate-100 border border-slate-200 text-slate-500 text-xs font-bold">
            ${renderStarSVG(false, "w-4 h-4")} Bintang Pos ${i} Belum Diraih
          </span>`;
        }
      }
    }

    function goToStage(stageNum) {
      if (stageNum > state.unlockedStage) {
        showToast("Selesaikan misi pada pos saat ini terlebih dahulu untuk membuka pos berikutnya!", "info");
        return;
      }
      state.currentStage = stageNum;
      document.querySelectorAll(".stage-section").forEach(sec => sec.classList.add("hidden"));
      document.getElementById(`stage-${stageNum}`).classList.remove("hidden");
      updateHeaderAndStepper();
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    // =========================================================================
    // POS 1: SANDBOX ELEVATION & TEMPERATURE + MISSION
    // =========================================================================
    function setPos1Elevation(val) {
      const slider = document.getElementById("pos1-slider");
      slider.value = val;
      updatePos1Visuals(val);
    }

    function updatePos1Visuals(rawVal) {
      const val = parseInt(rawVal, 10);
      const formattedVal = val > 0 ? `+${val} m` : `${val} m`;
      document.getElementById("pos1-slider-val").textContent = formattedVal;
      document.getElementById("pos1-altitude-badge").textContent = formattedVal;

      // Map val (-50 to +50) to vertical pixel top (340px down to 16px)
      // At val = 0, top should sit right on the sea level line (~174px)
      const topPx = 174 - (val * 3.1);
      const vehicleEl = document.getElementById("pos1-vehicle");
      vehicleEl.style.top = `${Math.max(12, Math.min(345, topPx))}px`;

      const iconEl = document.getElementById("pos1-vehicle-icon");
      const labelEl = document.getElementById("pos1-vehicle-label");
      const catEl = document.getElementById("pos1-category-title");
      const expEl = document.getElementById("pos1-explanation");
      const tempEl = document.getElementById("pos1-temp-val");

      // Calculate realistic ambient temperature (°C)
      // Sea level = 25°C; higher altitude gets colder (down to -5°C at +50m peak); deep ocean gets colder (down to 2°C at -50m)
      let tempC = 25;
      if (val > 0) {
        tempC = Math.round(25 - val * 0.6); // +50m -> -5°C
      } else if (val < 0) {
        tempC = Math.round(25 + val * 0.46); // -50m -> 2°C
      }
      tempEl.textContent = `${tempC} °C`;

      if (val > 0) {
        labelEl.textContent = val >= 35 ? "Pos Puncak Gunung" : "Drone Pemantau Udara";
        catEl.textContent = `Bilangan Bulat Positif (+${val})`;
        catEl.className = "text-lg font-extrabold text-emerald-600 mt-0.5";
        expEl.innerHTML = `Ketinggian <strong>${val} meter di atas permukaan laut</strong> dinyatakan sebagai bilangan bulat positif <strong>${val}</strong> (atau <strong>+${val}</strong>). Nilainya lebih besar dari 0.`;
        iconEl.innerHTML = `
          <svg viewBox="0 0 48 48" class="w-full h-full">
            <rect x="14" y="20" width="20" height="8" rx="4" fill="#0284c7" />
            <line x1="6" y1="15" x2="20" y2="15" stroke="#0f172a" stroke-width="3" stroke-linecap="round" />
            <line x1="28" y1="15" x2="42" y2="15" stroke="#0f172a" stroke-width="3" stroke-linecap="round" />
            <line x1="14" y1="15" x2="18" y2="20" stroke="#475569" stroke-width="2" />
            <line x1="34" y1="15" x2="30" y2="20" stroke="#475569" stroke-width="2" />
            <circle cx="24" cy="24" r="3" fill="#fde047" />
          </svg>`;
      } else if (val === 0) {
        labelEl.textContent = "Kapal Permukaan Laut";
        catEl.textContent = "Bilangan Nol (0)";
        catEl.className = "text-lg font-extrabold text-amber-600 mt-0.5";
        expEl.innerHTML = `Posisi <strong>0 m</strong> tepat berada di permukaan laut. Bilangan <strong>0</strong> adalah titik acuan (netral) yang memisahkan bilangan bulat positif dan bilangan bulat negatif.`;
        iconEl.innerHTML = `
          <svg viewBox="0 0 48 48" class="w-full h-full">
            <polygon points="8,28 40,28 34,37 14,37" fill="#0369a1" />
            <rect x="17" y="19" width="14" height="9" rx="2" fill="#f8fafc" stroke="#0369a1" stroke-width="2" />
            <rect x="21" y="13" width="4" height="6" fill="#f97316" />
          </svg>`;
      } else {
        labelEl.textContent = val <= -35 ? "Kapal Selam Laut Dalam" : "Kapal Selam Peneliti";
        catEl.textContent = `Bilangan Bulat Negatif (${val})`;
        catEl.className = "text-lg font-extrabold text-ocean-700 mt-0.5";
        expEl.innerHTML = `Kedalaman <strong>${Math.abs(val)} meter di bawah permukaan laut</strong> ditulis menggunakan tanda minus menjadi <strong>${val}</strong>. Semakin dalam menyelam, bilangan negatifnya semakin kecil.`;
        iconEl.innerHTML = `
          <svg viewBox="0 0 48 48" class="w-full h-full">
            <rect x="10" y="20" width="28" height="14" rx="7" fill="#eab308" stroke="#0f172a" stroke-width="2" />
            <path d="M22,20 L22,13 L28,13" fill="none" stroke="#0f172a" stroke-width="2.5" stroke-linecap="round" />
            <circle cx="19" cy="27" r="2.5" fill="#38bdf8" />
            <circle cx="28" cy="27" r="2.5" fill="#38bdf8" />
            <polygon points="6,23 10,27 6,31" fill="#f97316" />
          </svg>`;
      }
    }

    function checkPos1Mission() {
      const a1 = document.getElementById("p1-q1").value;
      const a2 = document.getElementById("p1-q2").value;
      const a3 = document.getElementById("p1-q3").value;
      const fb = document.getElementById("pos1-feedback");

      if (!a1 || !a2 || !a3) {
        fb.className = "mt-4 text-sm font-semibold text-amber-300 block";
        fb.textContent = "⚠️ Lengkapi ketiga pilihan laporan lapangan terlebih dahulu sebelum memeriksa.";
        return;
      }

      if (a1 === "-18" && a2 === "-6" && a3 === "0") {
        fb.className = "mt-4 text-sm font-bold text-emerald-300 bg-emerald-950/60 border border-emerald-400/40 p-3 rounded-xl block";
        fb.textContent = "🎉 Luar biasa! Semua laporan tepat (-18, -6, dan 0). Kamu meraih Bintang 1 dan membuka Pos 2!";
        state.stars[0] = true;
        state.unlockedStage = Math.max(state.unlockedStage, 2);
        document.getElementById("btn-next-1").disabled = false;
        const stBadge = document.getElementById("pos1-mission-status");
        stBadge.textContent = "Tuntas ★";
        stBadge.className = "text-xs font-extrabold px-3 py-1 rounded-full bg-amber-400 text-ocean-950 self-start";
        updateHeaderAndStepper();
        showToast("Selamat! Kamu meraih Bintang Pos 1 ★", "success");
      } else {
        fb.className = "mt-4 text-sm font-semibold text-rose-200 bg-rose-950/60 border border-rose-400/40 p-3 rounded-xl block";
        fb.textContent = "💡 Masih ada yang belum tepat. Ingat: di bawah permukaan laut atau di bawah 0 °C selalu memakai tanda minus (-), sedangkan tepat di permukaan laut bernilai 0.";
        showToast("Periksa kembali tanda negatif (-) dan nol (0).", "error");
      }
    }

    // =========================================================================
    // POS 2: INTERACTIVE HORIZONTAL NUMBER LINE & COMPARISON + MISSION
    // =========================================================================
    let pos2ClickTurn = "A"; // Alternates A and B when clicking directly on ticks

    function initPos2NumberLine() {
      const layer = document.getElementById("pos2-ticks-layer");
      layer.innerHTML = "";
      // SVG coordinate mapping: x = 380 + n * 35 (for n in -10..10 => x in 30..730)
      for (let i = -10; i <= 10; i++) {
        const x = 380 + i * 35;
        const isZero = i === 0;
        const tickH = isZero ? 18 : 12;
        const textColor = isZero ? "#b45309" : i < 0 ? "#be123c" : "#047857";
        const lineColor = isZero ? "#d97706" : "#334155";

        const g = document.createElementNS("http://www.w3.org/2000/svg", "g");
        g.setAttribute("class", "cursor-pointer");
        g.addEventListener("click", () => {
          if (pos2ClickTurn === "A") {
            document.getElementById("pos2-slider-a").value = i;
            pos2ClickTurn = "B";
          } else {
            document.getElementById("pos2-slider-b").value = i;
            pos2ClickTurn = "A";
          }
          updatePos2Comparison();
        });

        g.innerHTML = `
          <rect x="${x - 16}" y="12" width="32" height="135" fill="transparent" />
          <line x1="${x}" y1="${108 - tickH / 2}" x2="${x}" y2="${108 + tickH / 2}" stroke="${lineColor}" stroke-width="${isZero ? 3.5 : 2}" />
          ${isZero ? `<rect x="${x - 11}" y="119" width="22" height="20" rx="5" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.5" />` : ""}
          <text x="${x}" y="133" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="12" font-weight="${isZero ? "800" : "700"}" fill="${textColor}">${i}</text>
        `;
        layer.appendChild(g);
      }
      updatePos2Comparison();
    }

    function updatePos2Comparison() {
      const a = parseInt(document.getElementById("pos2-slider-a").value, 10);
      const b = parseInt(document.getElementById("pos2-slider-b").value, 10);

      document.getElementById("pos2-label-a").textContent = a;
      document.getElementById("pos2-label-b").textContent = b;
      document.getElementById("pos2-svg-label-a").textContent = `A = ${a}`;
      document.getElementById("pos2-svg-label-b").textContent = `B = ${b}`;

      document.getElementById("pos2-comp-a").textContent = a;
      document.getElementById("pos2-comp-b").textContent = b;

      // Exact SVG coordinate matching the ticks: x = 380 + value * 35
      const xA = 380 + a * 35;
      const xB = 380 + b * 35;

      document.getElementById("pos2-marker-a").setAttribute("transform", `translate(${xA}, 0)`);
      document.getElementById("pos2-marker-b").setAttribute("transform", `translate(${xB}, 0)`);

      const symEl = document.getElementById("pos2-comp-symbol");
      const reasonEl = document.getElementById("pos2-comp-reason");

      if (a < b) {
        symEl.textContent = "<";
        reasonEl.innerHTML = `Karena <strong>${a}</strong> berada di sebelah <strong>kiri</strong> dari <strong>${b}</strong> pada garis bilangan, maka <strong>${a} &lt; ${b}</strong> (${a} lebih kecil dari ${b}).`;
      } else if (a > b) {
        symEl.textContent = ">";
        reasonEl.innerHTML = `Karena <strong>${a}</strong> berada di sebelah <strong>kanan</strong> dari <strong>${b}</strong> pada garis bilangan, maka <strong>${a} &gt; ${b}</strong> (${a} lebih besar dari ${b}).`;
      } else {
        symEl.textContent = "=";
        reasonEl.innerHTML = `Karena Penjelajah A dan B berada pada titik yang <strong>sama</strong> di <strong>${a}</strong>, maka nilainya sama besar (<strong>${a} = ${b}</strong>).`;
      }
    }

    function checkPos2Mission() {
      const q1 = document.getElementById("p2-q1").value;
      const q2 = document.getElementById("p2-q2").value;
      const q3 = document.getElementById("p2-q3").value;
      const fb = document.getElementById("pos2-feedback");

      if (!q1 || !q2 || !q3) {
        fb.className = "mt-4 text-sm font-semibold text-amber-300 block";
        fb.textContent = "⚠️ Selesaikan semua 3 tantangan perbandingan dan pengurutan terlebih dahulu.";
        return;
      }

      if (q1 === "<" && q2 === ">" && q3 === "correct") {
        fb.className = "mt-4 text-sm font-bold text-emerald-300 bg-emerald-950/60 border border-emerald-400/40 p-3 rounded-xl block";
        fb.textContent = "🎉 Hebat! Kamu sudah menguasai letak dan urutan bilangan bulat pada garis bilangan. Bintang 2 diraih!";
        state.stars[1] = true;
        state.unlockedStage = Math.max(state.unlockedStage, 3);
        document.getElementById("btn-next-2").disabled = false;
        const stBadge = document.getElementById("pos2-mission-status");
        stBadge.textContent = "Tuntas ★";
        stBadge.className = "text-xs font-extrabold px-3 py-1 rounded-full bg-amber-400 text-ocean-950 self-start";
        updateHeaderAndStepper();
        showToast("Selamat! Kamu meraih Bintang Pos 2 ★", "success");
      } else {
        fb.className = "mt-4 text-sm font-semibold text-rose-200 bg-rose-950/60 border border-rose-400/40 p-3 rounded-xl block";
        fb.textContent = "💡 Cek kembali pada garis bilangan di atas: -9 terletak lebih ke kiri daripada -4, sehingga -9 < -4, dan 0 selalu lebih besar dari semua bilangan negatif.";
        showToast("Ada jawaban perbandingan/urutan yang perlu diperbaiki.", "error");
      }
    }

    // =========================================================================
    // POS 3: OPERATIONS SIMULATOR (+ & -) + MISSION
    // =========================================================================
    function initPos3Controls() {
      const startSel = document.getElementById("op-start");
      const secondSel = document.getElementById("op-second");
      startSel.innerHTML = "";
      secondSel.innerHTML = "";

      for (let i = -6; i <= 6; i++) {
        const opt1 = document.createElement("option");
        opt1.value = i;
        opt1.textContent = i;
        if (i === -3) opt1.selected = true;
        startSel.appendChild(opt1);

        const opt2 = document.createElement("option");
        opt2.value = i;
        opt2.textContent = i < 0 ? `(${i})` : `${i}`;
        if (i === -5) opt2.selected = true;
        secondSel.appendChild(opt2);
      }

      document.getElementById("op-sign").value = "-";

      // Render static ticks -12 to +12 on SVG (x from 30 to 690 -> 660px / 24 = 27.5px per unit)
      const ticksLayer = document.getElementById("pos3-ticks-layer");
      ticksLayer.innerHTML = "";
      for (let n = -12; n <= 12; n++) {
        const x = 360 + n * 27.5;
        const isZero = n === 0;
        const tickH = isZero ? 16 : 10;
        const color = isZero ? "#d97706" : n < 0 ? "#be123c" : "#047857";
        ticksLayer.innerHTML += `
          <line x1="${x}" y1="${125 - tickH / 2}" x2="${x}" y2="${125 + tickH / 2}" stroke="${color}" stroke-width="${isZero ? 3 : 2}" />
          <text x="${x}" y="148" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" font-weight="${isZero ? '800' : '600'}" fill="${color}">${n}</text>
        `;
      }

      runOperationSimulation();
    }

    function runOperationSimulation() {
      const a = parseInt(document.getElementById("op-start").value, 10);
      const op = document.getElementById("op-sign").value;
      const b = parseInt(document.getElementById("op-second").value, 10);

      const result = op === "+" ? a + b : a - b;
      const netStep = result - a;

      const x0 = 360;
      const xStart = 360 + a * 27.5;
      const xEnd = 360 + result * 27.5;

      const arrowsLayer = document.getElementById("pos3-arrows-layer");
      arrowsLayer.innerHTML = "";

      // 1. Arrow from 0 to a (Start position)
      if (a !== 0) {
        const dir1 = a > 0 ? 1 : -1;
        arrowsLayer.innerHTML += `
          <line x1="${x0}" y1="95" x2="${xStart}" y2="95" stroke="#0284c7" stroke-width="3.5" />
          <polygon points="${xStart},95 ${xStart - dir1 * 9},90 ${xStart - dir1 * 9},100" fill="#0284c7" />
          <text x="${(x0 + xStart) / 2}" y="86" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" font-weight="700" fill="#0369a1">Awal: ${a}</text>
        `;
      }

      // 2. Curved Arc from a to result
      if (netStep !== 0) {
        const midX = (xStart + xEnd) / 2;
        const arcHeight = Math.min(55, Math.max(28, Math.abs(netStep) * 4.5));
        const ctrlY = 75 - arcHeight;
        const dir2 = netStep > 0 ? 1 : -1;
        const stepLabel = netStep > 0 ? `+${netStep} (Kanan)` : `${netStep} (Kiri)`;

        arrowsLayer.innerHTML += `
          <path d="M ${xStart} 75 Q ${midX} ${ctrlY} ${xEnd} 75" fill="none" stroke="#ea580c" stroke-width="3.5" stroke-dasharray="5 3" />
          <polygon points="${xEnd},75 ${xEnd - dir2 * 9},69 ${xEnd - dir2 * 9},81" fill="#ea580c" />
          <rect x="${midX - 48}" y="${Math.max(6, ctrlY + 6)}" width="96" height="18" rx="6" fill="#ffedd5" stroke="#fdba74" />
          <text x="${midX}" y="${Math.max(18, ctrlY + 18)}" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10.5" font-weight="800" fill="#9a3412">${stepLabel}</text>
        `;
      }

      // Move submarine dot to result
      const subMarker = document.getElementById("pos3-sub-marker");
      subMarker.setAttribute("transform", `translate(${xEnd}, 125)`);

      // Format equation & narrative
      const bFormatted = b < 0 ? `(${b})` : `${b}`;
      document.getElementById("pos3-equation").textContent = `${a} ${op} ${bFormatted} = ${result}`;

      const narrativeEl = document.getElementById("pos3-narrative");
      if (op === "+" && b >= 0) {
        narrativeEl.innerHTML = `Mulai di posisi <strong>${a}</strong>, ditambah bilangan positif <strong>${b}</strong> artinya bergerak maju <strong>${b} langkah ke kanan</strong> sehingga tiba di <strong>${result}</strong>.`;
      } else if (op === "+" && b < 0) {
        narrativeEl.innerHTML = `Mulai di posisi <strong>${a}</strong>, ditambah bilangan negatif <strong>(${b})</strong> artinya turun/mundur <strong>${Math.abs(b)} langkah ke kiri</strong> (sama dengan ${a} − ${Math.abs(b)}) sehingga tiba di <strong>${result}</strong>.`;
      } else if (op === "-" && b >= 0) {
        narrativeEl.innerHTML = `Mulai di posisi <strong>${a}</strong>, dikurangi bilangan positif <strong>${b}</strong> artinya bergerak <strong>${b} langkah ke kiri</strong> sehingga tiba di <strong>${result}</strong>.`;
      } else {
        narrativeEl.innerHTML = `Mulai di posisi <strong>${a}</strong>, dikurangi bilangan negatif <strong>(${b})</strong> artinya arah berbalik menjadi maju <strong>${Math.abs(b)} langkah ke kanan</strong> (sama dengan ${a} + ${Math.abs(b)}) sehingga tiba di <strong>${result}</strong>.`;
      }
    }

    function checkPos3Mission() {
      const q1 = document.getElementById("p3-q1").value;
      const q2 = document.getElementById("p3-q2").value;
      const q3 = document.getElementById("p3-q3").value;
      const fb = document.getElementById("pos3-feedback");

      if (!q1 || !q2 || !q3) {
        fb.className = "mt-4 text-sm font-semibold text-amber-300 block";
        fb.textContent = "⚠️ Pilih jawaban untuk ketiga kasus operasi terlebih dahulu.";
        return;
      }

      if (q1 === "-6" && q2 === "-4" && q3 === "2") {
        fb.className = "mt-4 text-sm font-bold text-emerald-300 bg-emerald-950/60 border border-emerald-400/40 p-3 rounded-xl block";
        fb.textContent = "🎉 Tepat sekali! Kamu berhasil menaklukkan operasi penjumlahan dan pengurangan bilangan bulat. Bintang 3 diraih!";
        state.stars[2] = true;
        state.unlockedStage = Math.max(state.unlockedStage, 4);
        document.getElementById("btn-next-3").disabled = false;
        const stBadge = document.getElementById("pos3-mission-status");
        stBadge.textContent = "Tuntas ★";
        stBadge.className = "text-xs font-extrabold px-3 py-1 rounded-full bg-amber-400 text-ocean-950 self-start";
        updateHeaderAndStepper();
        showToast("Selamat! Kamu meraih Bintang Pos 3 ★", "success");
      } else {
        fb.className = "mt-4 text-sm font-semibold text-rose-200 bg-rose-950/60 border border-rose-400/40 p-3 rounded-xl block";
        fb.textContent = "💡 Coba masukkan angka-angka soal tersebut ke dalam simulator di atas dan amati arah panahnya!";
        showToast("Belum semua benar. Gunakan simulator di atas untuk mengecek!", "error");
      }
    }

    // =========================================================================
    // POS 4: GUIDED CONCLUSION JOURNAL
    // =========================================================================
    function checkPos4Journal() {
      const j1a = document.getElementById("j-1a").value;
      const j1b = document.getElementById("j-1b").value;
      const j2a = document.getElementById("j-2a").value;
      const j2b = document.getElementById("j-2b").value;
      const j3a = document.getElementById("j-3a").value;
      const j3b = document.getElementById("j-3b").value;

      const overallFb = document.getElementById("pos4-overall-feedback");

      if (!j1a || !j1b || !j2a || !j2b || !j3a || !j3b) {
        overallFb.className = "text-sm font-bold text-amber-800 bg-amber-100 border border-amber-300 p-3 rounded-xl block";
        overallFb.textContent = "⚠️ Lengkapi seluruh kotak pilihan [pilih] pada poin 1, 2, dan 3 terlebih dahulu.";
        return;
      }

      const ok1 = j1a === "nol" && j1b === "minus";
      const ok2 = j2a === "besar" && j2b === "kecil";
      const ok3 = j3a === "kiri" && j3b === "kanan";

      const fb1 = document.getElementById("j-fb-1");
      fb1.className = `text-xs font-bold block ${ok1 ? "text-emerald-700" : "text-rose-600"}`;
      fb1.textContent = ok1
        ? "✓ Poin 1 Tepat: Bilangan bulat memuat bilangan positif, nol (0), dan bilangan negatif bertanda minus (-)."
        : "✗ Poin 1 Perlu Perbaikan: Ingat titik acuan permukaan laut (0) dan tanda negatif (-).";

      const fb2 = document.getElementById("j-fb-2");
      fb2.className = `text-xs font-bold block ${ok2 ? "text-emerald-700" : "text-rose-600"}`;
      fb2.textContent = ok2
        ? "✓ Poin 2 Tepat: Ke kanan semakin besar, ke kiri semakin kecil."
        : "✗ Poin 2 Perlu Perbaikan: Amati kembali arah panah pada garis bilangan Pos 2.";

      const fb3 = document.getElementById("j-fb-3");
      fb3.className = `text-xs font-bold block ${ok3 ? "text-emerald-700" : "text-rose-600"}`;
      fb3.textContent = ok3
        ? "✓ Poin 3 Tepat: Penjumlahan negatif bergerak ke kiri, sedangkan pengurangan negatif berbalik arah ke kanan."
        : "✗ Poin 3 Perlu Perbaikan: Ingat bahwa a - (-b) berbalik arah ke kanan menjadi a + b.";

      if (ok1 && ok2 && ok3) {
        overallFb.className = "text-sm font-bold text-emerald-900 bg-emerald-100 border border-emerald-300 p-3.5 rounded-xl block";
        overallFb.textContent = "🎉 Jurnal Penemuan Lengkap & Valid! Kamu meraih Bintang 4 dan siap menghadapi Evaluasi Akhir di Pos 5!";
        state.stars[3] = true;
        state.unlockedStage = Math.max(state.unlockedStage, 5);
        document.getElementById("btn-next-4").disabled = false;
        updateHeaderAndStepper();
        showToast("Selamat! Kamu meraih Bintang Pos 4 ★", "success");
      } else {
        overallFb.className = "text-sm font-bold text-rose-900 bg-rose-100 border border-rose-300 p-3.5 rounded-xl block";
        overallFb.textContent = "Masih ada bagian kesimpulan yang keliru. Perhatikan petunjuk merah di masing-masing poin lalu periksa lagi!";
        showToast("Periksa kembali bagian jurnal yang bertanda merah.", "error");
      }
    }

    // =========================================================================
    // POS 5: FINAL EVALUATION QUIZ & STAR REWARD SUMMARY
    // =========================================================================
    function renderQuizQuestion() {
      const idx = state.quiz.currentIdx;
      const q = evalQuestions[idx];

      // Update Pills
      const pillsEl = document.getElementById("quiz-nav-pills");
      pillsEl.innerHTML = evalQuestions.map((_, i) => {
        const isCurrent = i === idx;
        const isAnswered = state.quiz.userAnswers[i] !== null;
        let btnClass = "bg-white text-slate-700 border border-slate-300";
        if (isCurrent) {
          btnClass = "bg-ocean-900 text-amber-300 border-2 border-amber-400 font-extrabold";
        } else if (isAnswered) {
          btnClass = "bg-emerald-600 text-white border border-emerald-700 font-bold";
        }
        return `<button type="button" onclick="jumpQuizQuestion(${i})" class="w-9 h-9 rounded-xl text-xs transition cursor-pointer ${btnClass}">${i + 1}</button>`;
      }).join("");

      const answeredCount = state.quiz.userAnswers.filter(a => a !== null).length;
      document.getElementById("quiz-answered-count").textContent = answeredCount;

      document.getElementById("quiz-q-badge").textContent = `Soal ${idx + 1} dari ${evalQuestions.length}`;
      document.getElementById("quiz-q-topic").textContent = q.topic;
      document.getElementById("quiz-q-text").innerText = q.question;

      const letters = ["A", "B", "C", "D"];
      const optsEl = document.getElementById("quiz-options-list");
      optsEl.innerHTML = q.options.map((optText, optIdx) => {
        const selected = state.quiz.userAnswers[idx] === optIdx;
        return `
          <button type="button" onclick="selectQuizOption(${optIdx})"
            class="flex items-center gap-3 p-4 rounded-xl border-2 text-left transition cursor-pointer ${
              selected
                ? "bg-ocean-900 text-white border-amber-400 shadow-md"
                : "bg-slate-50 hover:bg-ocean-50 text-slate-800 border-slate-200"
            }">
            <span class="w-8 h-8 rounded-lg flex items-center justify-center font-mono font-extrabold text-sm shrink-0 ${
              selected ? "bg-amber-400 text-ocean-950" : "bg-white border border-slate-300 text-ocean-800"
            }">${letters[optIdx]}</span>
            <span class="text-sm sm:text-base font-semibold">${optText}</span>
          </button>
        `;
      }).join("");

      document.getElementById("quiz-prev-btn").disabled = idx === 0;
      document.getElementById("quiz-prev-btn").classList.toggle("opacity-50", idx === 0);
      document.getElementById("quiz-next-btn").disabled = idx === evalQuestions.length - 1;
      document.getElementById("quiz-next-btn").classList.toggle("opacity-50", idx === evalQuestions.length - 1);
    }

    function selectQuizOption(optIdx) {
      state.quiz.userAnswers[state.quiz.currentIdx] = optIdx;
      renderQuizQuestion();
    }

    function jumpQuizQuestion(idx) {
      state.quiz.currentIdx = idx;
      renderQuizQuestion();
    }

    function prevQuizQuestion() {
      if (state.quiz.currentIdx > 0) {
        state.quiz.currentIdx--;
        renderQuizQuestion();
      }
    }

    function nextQuizQuestion() {
      if (state.quiz.currentIdx < evalQuestions.length - 1) {
        state.quiz.currentIdx++;
        renderQuizQuestion();
      }
    }

    function submitFinalEvaluation() {
      const unanswered = state.quiz.userAnswers.filter(a => a === null).length;
      if (unanswered > 0) {
        showToast(`Masih ada ${unanswered} soal yang belum dijawab. Lengkapi semua nomor 1–6 terlebih dahulu!`, "error");
        return;
      }

      let correctCount = 0;
      evalQuestions.forEach((q, idx) => {
        if (state.quiz.userAnswers[idx] === q.correct) correctCount++;
      });

      const score = Math.round((correctCount / evalQuestions.length) * 100);
      const passedPos5 = score >= 70;
      if (passedPos5) {
        state.stars[4] = true;
      }

      updateHeaderAndStepper();

      // Populate Result Panel
      const rawName = document.getElementById("explorer-name").value.trim();
      const rawClass = document.getElementById("explorer-class").value.trim();
      document.getElementById("res-explorer-name").textContent = rawName || "Penjelajah Muda";
      document.getElementById("res-explorer-class").textContent = rawClass
        ? `Kelas ${rawClass} • Eco-Marine Expedition`
        : "Siswa Kelas 7 SMP • Eco-Marine Expedition";

      document.getElementById("res-score-number").textContent = score;
      document.getElementById("res-correct-summary").textContent = `Benar ${correctCount} dari ${evalQuestions.length} soal`;

      let predicate = "Penjelajah Pemula (Terus Berlatih!)";
      if (score === 100) predicate = "Kapten Samudra (Sempurna!)";
      else if (score >= 80) predicate = "Navigator Utama (Sangat Baik)";
      else if (score >= 70) predicate = "Penjelajah Tangguh (Lulus)";
      document.getElementById("res-predicate").textContent = predicate;

      const totalStars = state.stars.filter(Boolean).length;
      document.getElementById("res-star-total").textContent = totalStars;

      // Show or hide the 5-Star Full Completion Celebration Banner
      const fiveStarBanner = document.getElementById("five-star-celebration-banner");
      if (totalStars === 5) {
        fiveStarBanner.classList.remove("hidden");
      } else {
        fiveStarBanner.classList.add("hidden");
      }

      // Render 5 Stars Breakdown
      const breakdownEl = document.getElementById("res-stars-breakdown");
      breakdownEl.innerHTML = stageMeta.map((st, idx) => {
        const earned = state.stars[idx];
        return `
          <div class="rounded-xl p-3 border text-center flex flex-col items-center gap-1 ${
            earned ? "bg-amber-400/15 border-amber-400/60" : "bg-white/5 border-white/10 opacity-70"
          }">
            ${renderStarSVG(earned, "w-7 h-7")}
            <div class="text-xs font-extrabold text-white">${st.short}</div>
            <div class="text-[11px] text-sky-200">${st.title}</div>
          </div>
        `;
      }).join("");

      // Render Explanations
      const letters = ["A", "B", "C", "D"];
      const expListEl = document.getElementById("res-explanations-list");
      expListEl.innerHTML = evalQuestions.map((q, idx) => {
        const userAnsIdx = state.quiz.userAnswers[idx];
        const isCorrect = userAnsIdx === q.correct;
        return `
          <div class="rounded-2xl border-2 p-4 sm:p-5 ${
            isCorrect ? "bg-emerald-50/70 border-emerald-200" : "bg-rose-50/70 border-rose-200"
          }">
            <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
              <span class="text-xs font-extrabold uppercase tracking-wider px-2.5 py-1 rounded-lg ${
                isCorrect ? "bg-emerald-600 text-white" : "bg-rose-600 text-white"
              }">
                Soal ${idx + 1} • ${isCorrect ? "✓ Benar" : "✗ Kurang Tepat"}
              </span>
              <span class="text-xs font-bold text-slate-500">${q.topic}</span>
            </div>
            <p class="text-sm font-bold text-slate-900 mb-3 whitespace-pre-line">${q.question}</p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-xs mb-3">
              <div class="p-2.5 rounded-xl bg-white border border-slate-200">
                <span class="text-slate-500 font-semibold">Jawabanmu:</span>
                <span class="font-bold ${isCorrect ? "text-emerald-700" : "text-rose-700"}">
                  ${letters[userAnsIdx]}. ${q.options[userAnsIdx]}
                </span>
              </div>
              <div class="p-2.5 rounded-xl bg-white border border-emerald-300">
                <span class="text-slate-500 font-semibold">Kunci Jawaban:</span>
                <span class="font-bold text-emerald-700">
                  ${letters[q.correct]}. ${q.options[q.correct]}
                </span>
              </div>
            </div>
            <div class="text-xs sm:text-sm text-slate-700 bg-white/80 p-3 rounded-xl border border-slate-200">
              <strong class="text-ocean-900">Pembahasan:</strong> ${q.explanation}
            </div>
          </div>
        `;
      }).join("");

      document.getElementById("quiz-active-panel").classList.add("hidden");
      document.getElementById("quiz-result-panel").classList.remove("hidden");
      window.scrollTo({ top: 0, behavior: "smooth" });

      if (passedPos5) {
        showToast("Luar biasa! Kamu meraih Bintang 5 dan menuntaskan ekspedisi!", "success");
      } else {
        showToast("Evaluasi selesai! Pelajari pembahasannya, kamu bisa mengulang untuk meraih Bintang 5.", "info");
      }
    }

    function retryFinalEvaluation() {
      state.quiz.currentIdx = 0;
      state.quiz.userAnswers = [null, null, null, null, null, null];
      document.getElementById("quiz-result-panel").classList.add("hidden");
      document.getElementById("quiz-active-panel").classList.remove("hidden");
      renderQuizQuestion();
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    function resetFullExpedition() {
      // Reset overall state
      state.currentStage = 1;
      state.unlockedStage = 1;
      state.stars = [false, false, false, false, false];
      state.quiz.currentIdx = 0;
      state.quiz.userAnswers = [null, null, null, null, null, null];
      state.quiz.submitted = false;

      // Reset Pos 1
      setPos1Elevation(0);
      ["p1-q1", "p1-q2", "p1-q3"].forEach(id => (document.getElementById(id).value = ""));
      document.getElementById("pos1-feedback").classList.add("hidden");
      document.getElementById("btn-next-1").disabled = true;
      const st1 = document.getElementById("pos1-mission-status");
      st1.textContent = "Belum Selesai";
      st1.className = "text-xs font-bold px-3 py-1 rounded-full bg-white/10 text-sky-200 self-start";

      // Reset Pos 2
      document.getElementById("pos2-slider-a").value = -6;
      document.getElementById("pos2-slider-b").value = -2;
      updatePos2Comparison();
      ["p2-q1", "p2-q2", "p2-q3"].forEach(id => (document.getElementById(id).value = ""));
      document.getElementById("pos2-feedback").classList.add("hidden");
      document.getElementById("btn-next-2").disabled = true;
      const st2 = document.getElementById("pos2-mission-status");
      st2.textContent = "Belum Selesai";
      st2.className = "text-xs font-bold px-3 py-1 rounded-full bg-white/10 text-sky-200 self-start";

      // Reset Pos 3
      document.getElementById("op-start").value = -3;
      document.getElementById("op-sign").value = "-";
      document.getElementById("op-second").value = -5;
      runOperationSimulation();
      ["p3-q1", "p3-q2", "p3-q3"].forEach(id => (document.getElementById(id).value = ""));
      document.getElementById("pos3-feedback").classList.add("hidden");
      document.getElementById("btn-next-3").disabled = true;
      const st3 = document.getElementById("pos3-mission-status");
      st3.textContent = "Belum Selesai";
      st3.className = "text-xs font-bold px-3 py-1 rounded-full bg-white/10 text-sky-200 self-start";

      // Reset Pos 4
      ["j-1a", "j-1b", "j-2a", "j-2b", "j-3a", "j-3b"].forEach(id => (document.getElementById(id).value = ""));
      ["j-fb-1", "j-fb-2", "j-fb-3", "pos4-overall-feedback"].forEach(id => document.getElementById(id).classList.add("hidden"));
      document.getElementById("btn-next-4").disabled = true;

      // Reset Pos 5 UI
      document.getElementById("five-star-celebration-banner").classList.add("hidden");
      document.getElementById("quiz-result-panel").classList.add("hidden");
      document.getElementById("quiz-active-panel").classList.remove("hidden");
      renderQuizQuestion();

      // Return to Pos 1
      goToStage(1);
      showToast("Ekspedisi telah direset! Selamat memulai petualangan baru dari Pos 1.", "info");
    }

    // =========================================================================
    // INITIALIZATION ON LOAD
    // =========================================================================
    window.addEventListener("DOMContentLoaded", () => {
      // Pos 1 Slider listener
      document.getElementById("pos1-slider").addEventListener("input", (e) => {
        updatePos1Visuals(e.target.value);
      });
      updatePos1Visuals(0);

      // Pos 2 Number line & Sliders
      initPos2NumberLine();
      document.getElementById("pos2-slider-a").addEventListener("input", updatePos2Comparison);
      document.getElementById("pos2-slider-b").addEventListener("input", updatePos2Comparison);

      // Pos 3 Operations Simulator
      initPos3Controls();

      // Pos 5 Quiz
      renderQuizQuestion();

      // Render Stepper & Header
      updateHeaderAndStepper();
    });
  </script>
</body>
</html>
