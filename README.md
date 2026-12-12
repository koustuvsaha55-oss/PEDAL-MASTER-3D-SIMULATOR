```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>PedalMaster 3D — 3-Pedal WebGL Driving Simulator</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Three.js r128 Core for True 3D Rendering -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@500;700&display=swap" rel="stylesheet">
    <style>
        * {
            box-sizing: border-box;
            user-select: none;
            -webkit-user-select: none;
            -webkit-touch-callout: none;
        }

        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100dvh;
            overflow: hidden;
            font-family: 'Inter', sans-serif;
            background-color: #0b0f19;
            color: #f8fafc;
            touch-action: none;
        }

        .font-mono-tech {
            font-family: 'JetBrains Mono', monospace;
        }

        /* Realistic Metallic Pedal Styling */
        .pedal-housing {
            background: linear-gradient(180deg, #161d2f 0%, #0d121d 100%);
            border: 1px solid #263147;
            box-shadow: inset 0 4px 12px rgba(0, 0, 0, 0.7), 0 4px 10px rgba(0, 0, 0, 0.4);
            position: relative;
            overflow: hidden;
            transition: border-color 0.15s ease, transform 0.08s ease;
        }

        .pedal-housing.active-pedal {
            border-color: #60a5fa;
            box-shadow: inset 0 6px 16px rgba(0, 0, 0, 0.85), 0 0 15px rgba(59, 130, 246, 0.25);
        }

        /* Rubber Grip Treads on Pedals */
        .pedal-treads {
            background-image: repeating-linear-gradient(
                0deg,
                rgba(255, 255, 255, 0.06) 0px,
                rgba(255, 255, 255, 0.06) 4px,
                transparent 4px,
                transparent 12px
            );
        }

        /* Bite Point Sweet Spot Zone on Clutch */
        .bite-zone-band {
            position: absolute;
            left: 0;
            right: 0;
            top: 42%;
            height: 20%;
            background: rgba(16, 185, 129, 0.22);
            border-top: 2px dashed #10b981;
            border-bottom: 2px dashed #10b981;
            pointer-events: none;
            z-index: 5;
        }

        /* Car Shudder Animation near Stall / Bite Point */
        @keyframes engineShudder {
            0% { transform: translate(0px, 0px); }
            25% { transform: translate(-1.5px, 1px); }
            50% { transform: translate(1.5px, -1px); }
            75% { transform: translate(-1px, -1.5px); }
            100% { transform: translate(1px, 1px); }
        }

        .shuddering {
            animation: engineShudder 0.09s infinite linear;
        }

        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="flex flex-col justify-between h-full w-full select-none">

    <!-- TOP BAR: Title, Mode Selector, Camera Angle, Audio & Reset -->
    <header class="w-full bg-slate-900/95 border-b border-slate-800 px-3 py-2 flex items-center justify-between gap-2 shrink-0 z-20">
        <div class="flex items-center gap-2 min-w-0">
            <div class="w-8 h-8 rounded-lg bg-gradient-to-br from-emerald-500 to-teal-700 flex items-center justify-center shadow-md shrink-0">
                <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M12 6v6l4 2m6-2a10 10 0 11-20 0 10 10 0 0120 0z"/>
                </svg>
            </div>
            <div class="truncate">
                <div class="flex items-center gap-1.5">
                    <h1 class="text-sm sm:text-base font-bold tracking-tight text-white leading-tight truncate">PedalMaster 3D</h1>
                    <span class="hidden sm:inline-block text-[9px] font-extrabold uppercase px-1.5 py-0.5 rounded bg-emerald-500/20 text-emerald-300 border border-emerald-500/30">WebGL</span>
                </div>
                <p class="text-[10px] sm:text-xs text-slate-400 leading-tight truncate">Clutch • Brake • Accelerator</p>
            </div>
        </div>

        <!-- Mode Dropdown & Action Buttons -->
        <div class="flex items-center gap-1.5 sm:gap-2">
            <select id="modeSelect" aria-label="Select Practice Mode"
                class="bg-slate-800 text-slate-100 text-xs sm:text-sm font-semibold rounded-lg px-2 py-1.5 border border-slate-700 focus:outline-none focus:border-emerald-500 cursor-pointer max-w-[140px] sm:max-w-none">
                <option value="free">1. Free Practice (Flat)</option>
                <option value="launch">2. Bite Point & Smooth Launch</option>
                <option value="hill">3. Hill Start Challenge (12%)</option>
                <option value="traffic">4. Bumper-to-Bumper Crawl</option>
                <option value="fly">5. Flying Car Mode (Sky Flight)</option>
            </select>

            <!-- 3D Camera View Switcher Button -->
            <button id="camToggleBtn" title="Switch 3D Camera View"
                class="px-2 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 active:scale-95 border border-slate-700 text-sky-300 text-xs font-bold transition flex items-center gap-1 shrink-0">
                <span>🎥</span>
                <span id="camLabelText" class="hidden sm:inline">Chase 3D</span>
            </button>

            <!-- Sound Toggle Button -->
            <button id="soundToggleBtn" title="Toggle Engine Sound"
                class="p-2 rounded-lg bg-slate-800 hover:bg-slate-700 active:scale-95 border border-slate-700 text-slate-200 transition shrink-0">
                <svg id="soundIconOn" class="w-4 h-4 hidden text-emerald-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M11 5L6 9H2v6h4l5 4V5zm4.54 3.46a5 5 0 010 7.07m2.83-9.9a9 9 0 010 12.73"/>
                </svg>
                <svg id="soundIconOff" class="w-4 h-4 text-rose-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M11 5L6 9H2v6h4l5 4V5zm10 4l-6 6m0-6l6 6"/>
                </svg>
            </button>

            <!-- Reset / Restart Engine Button -->
            <button id="resetBtn" title="Restart Engine & Reset Car"
                class="px-2.5 py-1.5 rounded-lg bg-emerald-600 hover:bg-emerald-500 active:scale-95 text-white text-xs sm:text-sm font-bold shadow transition flex items-center gap-1 shrink-0">
                <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/>
                </svg>
                <span class="hidden sm:inline">Reset</span>
            </button>
        </div>
    </header>

    <!-- 3D SIMULATION VIEWPORT + LIVE COACH BANNER -->
    <main class="relative flex-1 w-full min-h-0 flex flex-col justify-between bg-slate-950 overflow-hidden">
        
        <!-- Live Driving Coach / Drill Prompt Banner -->
        <div id="coachBanner" class="w-full px-3 py-2 bg-slate-900/90 backdrop-blur-md border-b border-slate-800/80 flex items-center justify-between gap-2 z-10 shrink-0">
            <div class="flex items-center gap-2.5 min-w-0">
                <span id="coachBadge" class="px-2 py-0.5 rounded-md text-[10px] sm:text-xs font-bold uppercase tracking-wider bg-emerald-500/20 text-emerald-400 border border-emerald-500/30 shrink-0">
                    READY
                </span>
                <p id="coachText" class="text-xs sm:text-sm font-medium text-slate-200 truncate">
                    Press Clutch (Left) + Brake (Mid) to start, or lift Clutch slowly to feel the bite point.
                </p>
            </div>
            <div id="drillProgressWrap" class="hidden items-center gap-1.5 shrink-0">
                <span id="drillScoreText" class="text-xs font-mono-tech font-bold text-amber-400">0%</span>
            </div>
        </div>

        <!-- 3D Three.js WebGL Viewport Container -->
        <div id="canvasContainer" class="relative flex-1 w-full min-h-0 overflow-hidden">
            <!-- Three.js renderer canvas mounts here -->

            <!-- Top-Left 3D Telemetry Pill (Grade / Altitude / Distance) -->
            <div id="telemetryBadge" class="hidden absolute top-3 left-3 z-10 px-2.5 py-1 rounded-lg bg-slate-900/80 backdrop-blur-md border border-slate-700/80 text-[11px] font-mono-tech font-bold text-amber-300 pointer-events-none shadow-lg">
                ⛰️ Uphill: 12% Grade
            </div>

            <!-- Center Overlay Alert (Stall / Success / Rollback Warning) -->
            <div id="statusOverlay" class="hidden absolute inset-0 bg-slate-950/75 backdrop-blur-sm flex items-center justify-center p-4 z-20">
                <div class="max-w-sm w-full bg-slate-900 border border-slate-700 rounded-2xl p-4 sm:p-5 text-center shadow-2xl">
                    <div id="overlayIcon" class="w-12 h-12 mx-auto mb-2.5 rounded-full bg-rose-500/20 text-rose-400 flex items-center justify-center text-2xl font-bold">
                        !
                    </div>
                    <h2 id="overlayTitle" class="text-base sm:text-lg font-extrabold text-white mb-1">Engine Stalled!</h2>
                    <p id="overlayDesc" class="text-xs sm:text-sm text-slate-300 mb-4 leading-relaxed">
                        You released the clutch too quickly without enough accelerator RPM.
                    </p>
                    <button id="overlayActionBtn"
                        class="w-full py-2.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-500 active:scale-98 text-white font-bold text-sm shadow-lg transition">
                        Restart Engine & Try Again
                    </button>
                </div>
            </div>
        </div>

        <!-- COMPACT INSTRUMENT CLUSTER (RPM, Speed, Gear, Bite Meter) -->
        <section class="w-full bg-slate-900/95 border-t border-slate-800 px-3 py-2 grid grid-cols-12 gap-2 items-center shrink-0 z-10">
            <!-- RPM Gauge -->
            <div class="col-span-5 sm:col-span-4 bg-slate-950/90 border border-slate-800 rounded-xl px-2.5 py-1.5">
                <div class="flex justify-between items-baseline mb-1">
                    <span class="text-[10px] font-bold uppercase tracking-wider text-slate-400">Engine RPM</span>
                    <span id="rpmValue" class="font-mono-tech text-xs sm:text-sm font-bold text-emerald-400">850</span>
                </div>
                <div class="w-full h-2 bg-slate-800 rounded-full overflow-hidden flex">
                    <div id="rpmBar" class="h-full bg-gradient-to-r from-emerald-500 via-amber-400 to-rose-500 transition-all duration-75" style="width: 12%"></div>
                </div>
                <div class="flex justify-between text-[9px] text-slate-500 font-mono-tech mt-0.5">
                    <span>0</span>
                    <span class="text-rose-400/80">Stall&lt;480</span>
                    <span>7k</span>
                </div>
            </div>

            <!-- Speed & Auto-Gear / Altitude Readout -->
            <div class="col-span-3 sm:col-span-4 bg-slate-950/90 border border-slate-800 rounded-xl px-2 py-1.5 flex items-center justify-around">
                <div class="text-center">
                    <div id="speedValue" class="font-mono-tech text-base sm:text-xl font-extrabold text-white leading-none">0</div>
                    <div class="text-[9px] uppercase tracking-wider text-slate-400 mt-0.5">km/h</div>
                </div>
                <div class="h-6 w-px bg-slate-800"></div>
                <div class="text-center">
                    <div id="gearValue" class="font-mono-tech text-base sm:text-xl font-extrabold text-amber-400 leading-none">1</div>
                    <div class="text-[9px] uppercase tracking-wider text-slate-400 mt-0.5">Gear</div>
                </div>
            </div>

            <!-- Clutch Engagement / Bite Indicator -->
            <div class="col-span-4 sm:col-span-4 bg-slate-950/90 border border-slate-800 rounded-xl px-2.5 py-1.5">
                <div class="flex justify-between items-baseline mb-1">
                    <span id="biteLabelTitle" class="text-[10px] font-bold uppercase tracking-wider text-slate-400">Clutch Bite</span>
                    <span id="biteStatusText" class="text-[10px] sm:text-xs font-bold text-sky-400">Disengaged</span>
                </div>
                <div class="w-full h-2 bg-slate-800 rounded-full overflow-hidden relative">
                    <div class="absolute top-0 bottom-0 left-[38%] right-[42%] bg-emerald-500/40 border-x border-emerald-400"></div>
                    <div id="engagementBar" class="h-full bg-sky-400 transition-all duration-75" style="width: 0%"></div>
                </div>
                <div id="biteScaleLabels" class="flex justify-between text-[9px] text-slate-500 mt-0.5">
                    <span>Pressed</span>
                    <span class="text-emerald-400 font-semibold">Bite Zone</span>
                    <span>Full</span>
                </div>
            </div>
        </section>
    </main>

    <!-- BOTTOM PEDAL BOX: 3 PROGRESSIVE MULTI-TOUCH PEDALS -->
    <footer class="w-full h-[38%] min-h-[205px] max-h-[300px] bg-slate-950 border-t-2 border-slate-800 px-2.5 sm:px-6 py-2.5 flex flex-col justify-between shrink-0 z-20">
        
        <!-- Quick Touch / Keyboard Hint Strip -->
        <div class="flex items-center justify-between text-[10px] sm:text-xs text-slate-400 px-1 mb-1.5">
            <span>👆 <strong>Touch & Slide Down</strong> (or Hold) on pedals • Multi-touch supported</span>
            <span class="hidden md:inline font-mono-tech text-slate-500">Keys: [A / Shift] Clutch • [S / ↓] Brake • [D / ↑] Gas</span>
        </div>

        <!-- Three Pedals Grid -->
        <div class="grid grid-cols-3 gap-2.5 sm:gap-5 flex-1 w-full max-w-4xl mx-auto min-h-0">
            
            <!-- 1. CLUTCH PEDAL (LEFT) -->
            <div id="pedalClutch" data-pedal="clutch"
                class="pedal-housing pedal-treads rounded-2xl flex flex-col justify-between p-2.5 sm:p-3 cursor-pointer">
                <div class="bite-zone-band flex items-center justify-center">
                    <span id="clutchZoneLabel" class="text-[9px] sm:text-[10px] font-extrabold uppercase tracking-widest text-emerald-300 bg-slate-950/75 px-1.5 py-0.5 rounded">
                        Bite Zone
                    </span>
                </div>

                <div id="fillClutch"
                    class="absolute top-0 left-0 right-0 bg-gradient-to-b from-sky-500/45 to-sky-400/20 border-b-2 border-sky-400 pointer-events-none transition-none"
                    style="height: 100%;">
                </div>

                <div class="relative z-10 flex justify-between items-start pointer-events-none">
                    <span class="text-xs sm:text-sm font-extrabold uppercase tracking-wider text-sky-300">Clutch</span>
                    <span id="pctClutch" class="font-mono-tech text-xs sm:text-sm font-bold text-white bg-slate-900/80 px-1.5 py-0.5 rounded">100%</span>
                </div>

                <div class="relative z-10 text-center pointer-events-none">
                    <span class="text-[10px] text-slate-400 block">Left Foot / Thumb</span>
                    <span class="hidden sm:inline-block text-[10px] font-mono-tech text-slate-500">[Key: A or Shift]</span>
                </div>
            </div>

            <!-- 2. BRAKE PEDAL (MIDDLE) -->
            <div id="pedalBrake" data-pedal="brake"
                class="pedal-housing pedal-treads rounded-2xl flex flex-col justify-between p-2.5 sm:p-3 cursor-pointer">
                <div id="fillBrake"
                    class="absolute top-0 left-0 right-0 bg-gradient-to-b from-rose-500/50 to-rose-500/20 border-b-2 border-rose-400 pointer-events-none transition-none"
                    style="height: 100%;">
                </div>

                <div class="relative z-10 flex justify-between items-start pointer-events-none">
                    <span class="text-xs sm:text-sm font-extrabold uppercase tracking-wider text-rose-300">Brake</span>
                    <span id="pctBrake" class="font-mono-tech text-xs sm:text-sm font-bold text-white bg-slate-900/80 px-1.5 py-0.5 rounded">100%</span>
                </div>

                <div class="relative z-10 text-center pointer-events-none">
                    <span class="text-[10px] text-slate-400 block">Right Foot / Thumb</span>
                    <span class="hidden sm:inline-block text-[10px] font-mono-tech text-slate-500">[Key: S or Down]</span>
                </div>
            </div>

            <!-- 3. ACCELERATOR PEDAL (RIGHT) -->
            <div id="pedalGas" data-pedal="gas"
                class="pedal-housing pedal-treads rounded-2xl flex flex-col justify-between p-2.5 sm:p-3 cursor-pointer">
                <div id="fillGas"
                    class="absolute top-0 left-0 right-0 bg-gradient-to-b from-emerald-500/50 to-emerald-400/20 border-b-2 border-emerald-400 pointer-events-none transition-none"
                    style="height: 0%;">
                </div>

                <div class="relative z-10 flex justify-between items-start pointer-events-none">
                    <span class="text-xs sm:text-sm font-extrabold uppercase tracking-wider text-emerald-300">Gas</span>
                    <span id="pctGas" class="font-mono-tech text-xs sm:text-sm font-bold text-white bg-slate-900/80 px-1.5 py-0.5 rounded">0%</span>
                </div>

                <div class="relative z-10 text-center pointer-events-none">
                    <span class="text-[10px] text-slate-400 block">Right Foot / Thumb</span>
                    <span class="hidden sm:inline-block text-[10px] font-mono-tech text-slate-500">[Key: D or Up]</span>
                </div>
            </div>

        </div>
    </footer>

    <script>
        /**
         * PEDALMASTER 3D — WEBGL THREE.JS 3-PEDAL DRIVING & FLYING SIMULATOR
         * True 3D Three.js world with sculpted 3D sports sedan, spinning 3D wheels,
         * dynamic brake/headlights, deployable glowing wings & jet thruster, 3D highway,
         * sloped hill incline, 3D traffic lead vehicle, floating sky rings, and 3 camera angles.
         */

        // --- DOM ELEMENTS ---
        const canvasContainer = document.getElementById('canvasContainer');
        const modeSelect = document.getElementById('modeSelect');
        const camToggleBtn = document.getElementById('camToggleBtn');
        const camLabelText = document.getElementById('camLabelText');
        const resetBtn = document.getElementById('resetBtn');
        const soundToggleBtn = document.getElementById('soundToggleBtn');
        const soundIconOn = document.getElementById('soundIconOn');
        const soundIconOff = document.getElementById('soundIconOff');

        const coachBadge = document.getElementById('coachBadge');
        const coachText = document.getElementById('coachText');
        const drillProgressWrap = document.getElementById('drillProgressWrap');
        const drillScoreText = document.getElementById('drillScoreText');
        const telemetryBadge = document.getElementById('telemetryBadge');

        const statusOverlay = document.getElementById('statusOverlay');
        const overlayIcon = document.getElementById('overlayIcon');
        const overlayTitle = document.getElementById('overlayTitle');
        const overlayDesc = document.getElementById('overlayDesc');
        const overlayActionBtn = document.getElementById('overlayActionBtn');

        const rpmValueEl = document.getElementById('rpmValue');
        const rpmBarEl = document.getElementById('rpmBar');
        const speedValueEl = document.getElementById('speedValue');
        const gearValueEl = document.getElementById('gearValue');
        const biteLabelTitleEl = document.getElementById('biteLabelTitle');
        const biteStatusTextEl = document.getElementById('biteStatusText');
        const biteScaleLabelsEl = document.getElementById('biteScaleLabels');
        const engagementBarEl = document.getElementById('engagementBar');
        const clutchZoneLabelEl = document.getElementById('clutchZoneLabel');

        const pedalEls = {
            clutch: document.getElementById('pedalClutch'),
            brake: document.getElementById('pedalBrake'),
            gas: document.getElementById('pedalGas')
        };

        const fillEls = {
            clutch: document.getElementById('fillClutch'),
            brake: document.getElementById('fillBrake'),
            gas: document.getElementById('fillGas')
        };

        const pctEls = {
            clutch: document.getElementById('pctClutch'),
            brake: document.getElementById('pctBrake'),
            gas: document.getElementById('pctGas')
        };

        // --- WEB AUDIO SYNTHESIZER FOR REALISTIC ENGINE HUM ---
        let audioCtx = null;
        let engineOsc1 = null;
        let engineOsc2 = null;
        let engineGain = null;
        let isSoundEnabled = false;

        function initAudio() {
            if (audioCtx) return;
            try {
                const AudioContext = window.AudioContext || window.webkitAudioContext;
                audioCtx = new AudioContext();

                engineOsc1 = audioCtx.createOscillator();
                engineOsc2 = audioCtx.createOscillator();
                engineGain = audioCtx.createGain();

                const filter = audioCtx.createBiquadFilter();
                filter.type = 'lowpass';
                filter.frequency.value = 240;

                engineOsc1.type = 'sawtooth';
                engineOsc2.type = 'triangle';
                engineOsc1.frequency.value = 42;
                engineOsc2.frequency.value = 84;

                engineGain.gain.value = 0.0;

                engineOsc1.connect(filter);
                engineOsc2.connect(filter);
                filter.connect(engineGain);
                engineGain.connect(audioCtx.destination);

                engineOsc1.start();
                engineOsc2.start();
            } catch (e) {
                console.warn('Web Audio not supported:', e);
            }
        }

        function toggleSound() {
            if (!audioCtx) initAudio();
            if (audioCtx && audioCtx.state === 'suspended') {
                audioCtx.resume();
            }
            isSoundEnabled = !isSoundEnabled;
            if (isSoundEnabled) {
                soundIconOn.classList.remove('hidden');
                soundIconOff.classList.add('hidden');
            } else {
                soundIconOn.classList.add('hidden');
                soundIconOff.classList.remove('hidden');
                if (engineGain && audioCtx) {
                    engineGain.gain.setTargetAtTime(0, audioCtx.currentTime, 0.05);
                }
            }
        }

        function updateEngineAudio(rpm, isRunning, shudderIntensity) {
            if (!audioCtx || !engineGain) return;
            if (!isSoundEnabled || !isRunning) {
                engineGain.gain.setTargetAtTime(0, audioCtx.currentTime, 0.06);
                return;
            }
            const baseFreq = 28 + (rpm / 7000) * 145;
            const wobble = shudderIntensity > 0 ? Math.sin(performance.now() * 0.08) * 6 * shudderIntensity : 0;
            engineOsc1.frequency.setTargetAtTime(baseFreq + wobble, audioCtx.currentTime, 0.03);
            engineOsc2.frequency.setTargetAtTime((baseFreq * 2) + wobble, audioCtx.currentTime, 0.03);

            const targetVol = 0.06 + (rpm / 7000) * 0.10;
            engineGain.gain.setTargetAtTime(targetVol, audioCtx.currentTime, 0.05);
        }

        function playStallSound() {
            if (!isSoundEnabled || !audioCtx) return;
            try {
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.type = 'sawtooth';
                osc.frequency.setValueAtTime(55, audioCtx.currentTime);
                osc.frequency.exponentialRampToValueAtTime(18, audioCtx.currentTime + 0.35);
                gain.gain.setValueAtTime(0.18, audioCtx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.38);
                osc.connect(gain);
                gain.connect(audioCtx.destination);
                osc.start();
                osc.stop(audioCtx.currentTime + 0.4);
            } catch (e) {}
        }

        // --- SIMULATION STATE ---
        const state = {
            mode: 'free', // 'free' | 'launch' | 'hill' | 'traffic' | 'fly'
            cameraView: 'chase', // 'chase' | 'side' | 'hood'
            clutch: 100,
            brake: 100,
            gas: 0,

            keys: { clutch: false, brake: false, gas: false },

            engineRunning: true,
            rpm: 850,
            speedKmh: 0,
            distanceMeters: 0,
            wheelRotation: 0,
            gear: 1,
            slopeDeg: 0,
            shudder: 0,

            // Traffic mode lead car
            leadCarDist: 14,
            leadCarSpeed: 0,
            trafficTimer: 0,

            // Drill tracking
            drillPhase: 0,
            drillCompleted: false,
            smoothLaunchTimer: 0,
            hillHoldTimer: 0,
            trafficCrawlTimer: 0,

            // Flying Car Mode State
            altitudeM: 0,
            verticalVel: 0,
            carPitchDeg: 0,
            wingDeploy: 0,
            skyRings: [],
            ringsCollected: 0,
            totalRings: 5,
            landingZoneDistM: 660
        };

        // --- THREE.JS 3D SCENE SETUP ---
        const scene = new THREE.Scene();
        scene.background = new THREE.Color(0x090f1d);
        scene.fog = new THREE.FogExp2(0x090f1d, 0.0075);

        const camera = new THREE.PerspectiveCamera(52, 16 / 9, 0.1, 450);
        const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' });
        renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
        renderer.shadowMap.enabled = true;
        renderer.shadowMap.type = THREE.PCFSoftShadowMap;
        renderer.toneMapping = THREE.ACESFilmicToneMapping;
        renderer.toneMappingExposure = 1.15;
        canvasContainer.insertBefore(renderer.domElement, canvasContainer.firstChild);

        // Lighting
        const hemiLight = new THREE.HemisphereLight(0x93c5fd, 0x1e293b, 0.85);
        scene.add(hemiLight);

        const dirLight = new THREE.DirectionalLight(0xffffff, 1.35);
        dirLight.position.set(18, 32, 20);
        dirLight.castShadow = true;
        dirLight.shadow.mapSize.width = 1024;
        dirLight.shadow.mapSize.height = 1024;
        dirLight.shadow.camera.near = 2;
        dirLight.shadow.camera.far = 110;
        const shadowSpan = 32;
        dirLight.shadow.camera.left = -shadowSpan;
        dirLight.shadow.camera.right = shadowSpan;
        dirLight.shadow.camera.top = shadowSpan;
        dirLight.shadow.camera.bottom = -shadowSpan;
        scene.add(dirLight);

        // World Tilt Group (tilts upward on Hill Start mode so the 3D road climbs realistically!)
        const worldSlopeGroup = new THREE.Group();
        scene.add(worldSlopeGroup);

        // --- 3D ASPHALT HIGHWAY, GUARDRAILS & SCENERY ---
        // Car travels along -Z direction in Three.js
        const roadLength = 900;
        const roadWidth = 10.5;

        const roadGeo = new THREE.PlaneGeometry(roadWidth, roadLength);
        const roadMat = new THREE.MeshStandardMaterial({
            color: 0x1e293b,
            roughness: 0.82,
            metalness: 0.12
        });
        const roadMesh = new THREE.Mesh(roadGeo, roadMat);
        roadMesh.rotation.x = -Math.PI / 2;
        roadMesh.position.z = -roadLength / 2 + 40;
        roadMesh.receiveShadow = true;
        worldSlopeGroup.add(roadMesh);

        // Side Shoulder / Grass Terrain
        const groundGeo = new THREE.PlaneGeometry(260, roadLength);
        const groundMat = new THREE.MeshStandardMaterial({
            color: 0x0b1324,
            roughness: 0.95
        });
        const groundMesh = new THREE.Mesh(groundGeo, groundMat);
        groundMesh.rotation.x = -Math.PI / 2;
        groundMesh.position.set(0, -0.04, -roadLength / 2 + 40);
        groundMesh.receiveShadow = true;
        worldSlopeGroup.add(groundMesh);

        // Yellow Solid Edge Lines
        [-4.6, 4.6].forEach((edgeX) => {
            const lineMesh = new THREE.Mesh(
                new THREE.PlaneGeometry(0.16, roadLength),
                new THREE.MeshBasicMaterial({ color: 0xf59e0b })
            );
            lineMesh.rotation.x = -Math.PI / 2;
            lineMesh.position.set(edgeX, 0.015, -roadLength / 2 + 40);
            worldSlopeGroup.add(lineMesh);
        });

        // Metallic Guardrails along both sides
        const railMat = new THREE.MeshStandardMaterial({ color: 0x64748b, metalness: 0.75, roughness: 0.35 });
        [-5.5, 5.5].forEach((gx) => {
            const railBeam = new THREE.Mesh(new THREE.BoxGeometry(0.14, 0.24, roadLength), railMat);
            railBeam.position.set(gx, 0.58, -roadLength / 2 + 40);
            worldSlopeGroup.add(railBeam);
        });

        // Repeating Scrolling Road Elements (Lane Dashes, Guardrail Posts, Trees, Streetlights)
        const scrollingObjects = [];
        const segmentCount = 36;
        const segmentSpacing = 12;

        const dashGeo = new THREE.PlaneGeometry(0.22, 4.2);
        const dashMat = new THREE.MeshBasicMaterial({ color: 0xe2e8f0 });
        const postGeo = new THREE.BoxGeometry(0.14, 0.75, 0.14);
        const trunkGeo = new THREE.CylinderGeometry(0.22, 0.32, 2.2, 8);
        const trunkMat = new THREE.MeshStandardMaterial({ color: 0x451a03, roughness: 0.9 });
        const foliageGeo = new THREE.ConeGeometry(1.75, 4.4, 8);
        const foliageMat = new THREE.MeshStandardMaterial({ color: 0x065f46, roughness: 0.85 });
        const poleGeo = new THREE.CylinderGeometry(0.08, 0.11, 6.2, 8);
        const lampBulbMat = new THREE.MeshBasicMaterial({ color: 0xfef08a });

        for (let i = 0; i < segmentCount; i++) {
            const segGroup = new THREE.Group();
            const zPos = 24 - i * segmentSpacing;
            segGroup.position.z = zPos;

            // Center dashed white stripe
            const dash = new THREE.Mesh(dashGeo, dashMat);
            dash.rotation.x = -Math.PI / 2;
            dash.position.y = 0.02;
            segGroup.add(dash);

            // Guardrail support posts
            [-5.55, 5.55].forEach((px) => {
                const post = new THREE.Mesh(postGeo, railMat);
                post.position.set(px, 0.38, 0);
                segGroup.add(post);
            });

            // Stylized Low-Poly Roadside Trees
            const treeSide = i % 2 === 0 ? -9.5 : 9.5;
            const tree = new THREE.Group();
            const trunk = new THREE.Mesh(trunkGeo, trunkMat);
            trunk.position.y = 1.1;
            const foliage = new THREE.Mesh(foliageGeo, foliageMat);
            foliage.position.y = 3.8;
            foliage.castShadow = true;
            tree.add(trunk, foliage);
            tree.position.set(treeSide + (i % 3) * 1.4, 0, 0);
            segGroup.add(tree);

            // Streetlights every 3rd segment
            if (i % 3 === 0) {
                const lampSide = i % 6 === 0 ? 6.1 : -6.1;
                const pole = new THREE.Mesh(poleGeo, railMat);
                pole.position.set(lampSide, 3.1, 0);
                const arm = new THREE.Mesh(new THREE.BoxGeometry(1.4, 0.08, 0.08), railMat);
                arm.position.set(lampSide > 0 ? lampSide - 0.6 : lampSide + 0.6, 6.15, 0);
                const bulb = new THREE.Mesh(new THREE.BoxGeometry(0.45, 0.08, 0.18), lampBulbMat);
                bulb.position.set(lampSide > 0 ? lampSide - 1.1 : lampSide + 1.1, 6.08, 0);
                segGroup.add(pole, arm, bulb);
            }

            worldSlopeGroup.add(segGroup);
            scrollingObjects.push(segGroup);
        }

        // --- 3D PLAYER SPORTS SEDAN + FLYING WINGS & THRUSTER ---
        function build3DCar(primaryHex, accentHex, isPlayer) {
            const carGroup = new THREE.Group();

            const bodyMat = new THREE.MeshStandardMaterial({
                color: primaryHex,
                metalness: 0.55,
                roughness: 0.22
            });
            const cabinMat = new THREE.MeshStandardMaterial({
                color: accentHex,
                metalness: 0.45,
                roughness: 0.25
            });
            const glassMat = new THREE.MeshStandardMaterial({
                color: 0x0f172a,
                metalness: 0.85,
                roughness: 0.1
            });
            const darkMat = new THREE.MeshStandardMaterial({
                color: 0x111827,
                roughness: 0.6
            });

            // Lower sculpted chassis
            const lowerBody = new THREE.Mesh(new THREE.BoxGeometry(1.86, 0.56, 4.3), bodyMat);
            lowerBody.position.set(0, 0.58, 0);
            lowerBody.castShadow = true;
            lowerBody.receiveShadow = true;
            carGroup.add(lowerBody);

            // Front sloped hood
            const hood = new THREE.Mesh(new THREE.BoxGeometry(1.78, 0.16, 1.35), bodyMat);
            hood.position.set(0, 0.86, -1.35);
            hood.rotation.x = 0.08;
            carGroup.add(hood);

            // Fastback Cabin Roof
            const cabin = new THREE.Mesh(new THREE.BoxGeometry(1.52, 0.48, 2.05), cabinMat);
            cabin.position.set(0, 1.08, 0.18);
            cabin.castShadow = true;
            carGroup.add(cabin);

            // Front & Rear Windshields
            const frontGlass = new THREE.Mesh(new THREE.PlaneGeometry(1.42, 0.68), glassMat);
            frontGlass.position.set(0, 1.08, -0.86);
            frontGlass.rotation.x = -Math.PI * 0.31;
            carGroup.add(frontGlass);

            const rearGlass = new THREE.Mesh(new THREE.PlaneGeometry(1.38, 0.62), glassMat);
            rearGlass.position.set(0, 1.09, 1.22);
            rearGlass.rotation.x = Math.PI * 0.33;
            carGroup.add(rearGlass);

            // Rear Spoiler Lip
            const spoiler = new THREE.Mesh(new THREE.BoxGeometry(1.68, 0.07, 0.22), darkMat);
            spoiler.position.set(0, 0.92, 2.04);
            carGroup.add(spoiler);

            // Front LED Headlights
            const headMat = new THREE.MeshStandardMaterial({
                color: 0xffffff,
                emissive: 0xfef9c3,
                emissiveIntensity: 2.2
            });
            [-0.66, 0.66].forEach((hx) => {
                const hl = new THREE.Mesh(new THREE.BoxGeometry(0.36, 0.11, 0.08), headMat);
                hl.position.set(hx, 0.66, -2.14);
                carGroup.add(hl);
            });

            // Rear LED Taillights / Brake Bar
            const tailMat = new THREE.MeshStandardMaterial({
                color: 0xff1e42,
                emissive: 0xff1e42,
                emissiveIntensity: 2.5
            });
            const tailBar = new THREE.Mesh(new THREE.BoxGeometry(1.66, 0.12, 0.08), tailMat);
            tailBar.position.set(0, 0.72, 2.15);
            carGroup.add(tailBar);

            // 4 Spinning 3D Wheels
            const wheels = [];
            const tireGeo = new THREE.CylinderGeometry(0.35, 0.35, 0.26, 20);
            tireGeo.rotateZ(Math.PI / 2);
            const tireMat = new THREE.MeshStandardMaterial({ color: 0x090d16, roughness: 0.8 });

            const rimGeo = new THREE.CylinderGeometry(0.21, 0.21, 0.27, 12);
            rimGeo.rotateZ(Math.PI / 2);
            const rimMat = new THREE.MeshStandardMaterial({ color: 0xcbd5e1, metalness: 0.8, roughness: 0.2 });

            const spokeGeo = new THREE.BoxGeometry(0.28, 0.36, 0.05);

            [
                [-0.92, 0.35, -1.32],
                [0.92, 0.35, -1.32],
                [-0.92, 0.35, 1.32],
                [0.92, 0.35, 1.32]
            ].forEach(([wx, wy, wz]) => {
                const wGroup = new THREE.Group();
                wGroup.position.set(wx, wy, wz);
                const tire = new THREE.Mesh(tireGeo, tireMat);
                tire.castShadow = true;
                const rim = new THREE.Mesh(rimGeo, rimMat);
                const spoke1 = new THREE.Mesh(spokeGeo, darkMat);
                const spoke2 = new THREE.Mesh(spokeGeo, darkMat);
                spoke2.rotation.x = Math.PI / 2;
                wGroup.add(tire, rim, spoke1, spoke2);
                carGroup.add(wGroup);
                wheels.push(wGroup);
            });

            // Deployable Flying Wings & Jet Thruster Cone (Player Car Only)
            let wingsGroup = null;
            let thrusterFlame = null;
            if (isPlayer) {
                wingsGroup = new THREE.Group();
                wingsGroup.position.set(0, 0.72, 0.2);

                const wingMat = new THREE.MeshStandardMaterial({
                    color: 0x0284c7,
                    emissive: 0x0ea5e9,
                    emissiveIntensity: 0.45,
                    metalness: 0.7,
                    roughness: 0.2
                });
                const neonTipMat = new THREE.MeshBasicMaterial({ color: 0x7dd3fc });

                [-1, 1].forEach((side) => {
                    const wing = new THREE.Mesh(new THREE.BoxGeometry(2.35, 0.06, 0.85), wingMat);
                    wing.position.set(side * 1.95, 0, 0.15);
                    wing.rotation.y = side * -0.22;
                    wing.rotation.z = side * 0.05;

                    const tip = new THREE.Mesh(new THREE.BoxGeometry(0.08, 0.26, 0.92), neonTipMat);
                    tip.position.set(side * 3.1, 0.1, 0.35);
                    wingsGroup.add(wing, tip);
                });

                wingsGroup.visible = false;
                carGroup.add(wingsGroup);

                // Rear Jet Thruster Cone
                const flameGeo = new THREE.ConeGeometry(0.32, 1.8, 16);
                flameGeo.rotateX(Math.PI / 2);
                const flameMat = new THREE.MeshBasicMaterial({
                    color: 0x38bdf8,
                    transparent: true,
                    opacity: 0.85
                });
                thrusterFlame = new THREE.Mesh(flameGeo, flameMat);
                thrusterFlame.position.set(0, 0.56, 3.0);
                thrusterFlame.visible = false;
                carGroup.add(thrusterFlame);
            }

            return { group: carGroup, wheels, tailMat, bodyMat, cabinMat, wingsGroup, thrusterFlame };
        }

        const playerCar = build3DCar(0x10b981, 0x34d399, true);
        playerCar.group.position.set(0, 0, 0);
        worldSlopeGroup.add(playerCar.group);

        // Traffic Mode Lead Vehicle
        const leadCar = build3DCar(0x64748b, 0x94a3b8, false);
        leadCar.group.visible = false;
        worldSlopeGroup.add(leadCar.group);

        // --- FLYING MODE 3D SKY RINGS, CLOUDS & RUNWAY LANDING ZONE ---
        const flightWorldGroup = new THREE.Group();
        flightWorldGroup.visible = false;
        worldSlopeGroup.add(flightWorldGroup);

        // Glowing 3D Runway Landing Pad
        const runwayPadGeo = new THREE.PlaneGeometry(11.2, 110);
        const runwayPadMat = new THREE.MeshBasicMaterial({
            color: 0x10b981,
            transparent: true,
            opacity: 0.35,
            side: THREE.DoubleSide
        });
        const runwayPadMesh = new THREE.Mesh(runwayPadGeo, runwayPadMat);
        runwayPadMesh.rotation.x = -Math.PI / 2;
        runwayPadMesh.position.set(0, 0.04, -660);
        flightWorldGroup.add(runwayPadMesh);

        // 3D Torus Sky Rings Pool
        const ringMeshes = [];
        const torusGeo = new THREE.TorusGeometry(4.2, 0.28, 14, 36);
        for (let i = 0; i < 5; i++) {
            const rMat = new THREE.MeshStandardMaterial({
                color: 0x38bdf8,
                emissive: 0x0284c7,
                emissiveIntensity: 1.4,
                roughness: 0.2
            });
            const rMesh = new THREE.Mesh(torusGeo, rMat);
            flightWorldGroup.add(rMesh);
            ringMeshes.push(rMesh);
        }

        // 3D Fluffy Low-Poly Sky Clouds
        const cloudMeshes = [];
        const puffGeo = new THREE.DodecahedronGeometry(2.6, 1);
        const cloudMat = new THREE.MeshStandardMaterial({
            color: 0xf8fafc,
            roughness: 0.9,
            transparent: true,
            opacity: 0.82
        });
        for (let i = 0; i < 16; i++) {
            const cGroup = new THREE.Group();
            const p1 = new THREE.Mesh(puffGeo, cloudMat);
            const p2 = new THREE.Mesh(puffGeo, cloudMat);
            p2.scale.set(0.8, 0.75, 0.8);
            p2.position.set(2.4, -0.4, 0.5);
            const p3 = new THREE.Mesh(puffGeo, cloudMat);
            p3.scale.set(0.75, 0.7, 0.75);
            p3.position.set(-2.2, -0.5, -0.4);
            cGroup.add(p1, p2, p3);

            const sideX = (i % 2 === 0 ? -1 : 1) * (12 + (i % 4) * 7);
            cGroup.position.set(sideX, 14 + (i % 5) * 9, -40 - i * 45);
            flightWorldGroup.add(cGroup);
            cloudMeshes.push(cGroup);
        }

        // --- RESET / MODE INITIALIZATION ---
        function resetSimulation(keepMode = true) {
            if (!keepMode) {
                state.mode = modeSelect.value;
            }
            statusOverlay.classList.add('hidden');
            canvasContainer.classList.remove('shuddering');
            telemetryBadge.classList.add('hidden');

            state.engineRunning = true;
            state.rpm = 850;
            state.speedKmh = 0;
            state.distanceMeters = 0;
            state.gear = 1;
            state.shudder = 0;
            state.drillPhase = 0;
            state.drillCompleted = false;
            state.smoothLaunchTimer = 0;
            state.hillHoldTimer = 0;
            state.trafficCrawlTimer = 0;

            // Reset flight state
            state.altitudeM = 0;
            state.verticalVel = 0;
            state.carPitchDeg = 0;
            state.wingDeploy = state.mode === 'fly' ? 1 : 0;
            state.ringsCollected = 0;
            state.skyRings = [];

            // Toggle 3D mode visuals
            leadCar.group.visible = state.mode === 'traffic';
            flightWorldGroup.visible = state.mode === 'fly';
            if (playerCar.wingsGroup) playerCar.wingsGroup.visible = state.mode === 'fly';
            if (playerCar.thrusterFlame) playerCar.thrusterFlame.visible = false;

            if (state.mode === 'fly') {
                playerCar.bodyMat.color.setHex(0x0284c7);
                playerCar.cabinMat.color.setHex(0x38bdf8);
                scene.background.setHex(0x071936);
                scene.fog.color.setHex(0x071936);
                scene.fog.density = 0.0042;
                biteLabelTitleEl.textContent = 'Wing Pitch';
                clutchZoneLabelEl.textContent = 'Hover / Climb';
                biteScaleLabelsEl.innerHTML = '<span>Dive</span><span class="text-emerald-400 font-semibold">Level Hover</span><span>Climb</span>';
            } else {
                playerCar.bodyMat.color.setHex(0x10b981);
                playerCar.cabinMat.color.setHex(0x34d399);
                scene.background.setHex(0x090f1d);
                scene.fog.color.setHex(0x090f1d);
                scene.fog.density = 0.0075;
                biteLabelTitleEl.textContent = 'Clutch Bite';
                clutchZoneLabelEl.textContent = 'Bite Zone';
                biteScaleLabelsEl.innerHTML = '<span>Pressed</span><span class="text-emerald-400 font-semibold">Bite Zone</span><span>Full</span>';
            }

            // Default safe starting stance: Clutch 100%, Brake 100%, Gas 0%
            setPedal('clutch', 100);
            setPedal('brake', 100);
            setPedal('gas', 0);

            if (state.mode === 'free') {
                state.slopeDeg = 0;
                drillProgressWrap.classList.add('hidden');
                setCoach('FREE DRIVE', 'bg-emerald-500/20 text-emerald-400 border-emerald-500/30',
                    'Release Brake, lift Clutch slowly into the green Bite Zone, and add gentle Gas.');
            } else if (state.mode === 'launch') {
                state.slopeDeg = 0;
                drillProgressWrap.classList.remove('hidden');
                drillProgressWrap.classList.add('flex');
                drillScoreText.textContent = 'Step 1/3';
                setCoach('STEP 1: RELEASE BRAKE', 'bg-sky-500/20 text-sky-400 border-sky-500/30',
                    'Keep Clutch pressed at 100% and release the Brake pedal to 0%.');
            } else if (state.mode === 'hill') {
                state.slopeDeg = 6.85; // 12% Uphill Incline
                telemetryBadge.classList.remove('hidden');
                telemetryBadge.textContent = '⛰️ Uphill: 12% Grade';
                drillProgressWrap.classList.remove('hidden');
                drillProgressWrap.classList.add('flex');
                drillScoreText.textContent = 'Step 1/3';
                setCoach('HILL START (12% GRADE)', 'bg-amber-500/20 text-amber-400 border-amber-500/30',
                    'Hold Brake + Clutch. Slowly lift Clutch to the Bite Zone (45–55%) until the car holds!');
            } else if (state.mode === 'traffic') {
                state.slopeDeg = 0;
                state.leadCarDist = 12;
                state.leadCarSpeed = 6;
                state.trafficTimer = 0;
                telemetryBadge.classList.remove('hidden');
                telemetryBadge.textContent = '🚗 Gap: 12.0m';
                drillProgressWrap.classList.remove('hidden');
                drillProgressWrap.classList.add('flex');
                drillScoreText.textContent = '0 / 10s';
                setCoach('TRAFFIC CRAWL', 'bg-purple-500/20 text-purple-400 border-purple-500/30',
                    'Creep slowly (3–9 km/h) behind the 3D car ahead using half-clutch and light brake!');
            } else if (state.mode === 'fly') {
                state.slopeDeg = 0;
                telemetryBadge.classList.remove('hidden');
                telemetryBadge.textContent = '✈️ Alt: 0m • Pitch: 0°';
                state.skyRings = [
                    { distM: 110, altM: 16, radiusM: 6.5, passed: false },
                    { distM: 215, altM: 30, radiusM: 6.5, passed: false },
                    { distM: 325, altM: 40, radiusM: 6.5, passed: false },
                    { distM: 435, altM: 28, radiusM: 6.5, passed: false },
                    { distM: 540, altM: 15, radiusM: 6.5, passed: false }
                ];
                state.landingZoneDistM = 660;
                ringMeshes.forEach((rm, idx) => {
                    rm.material.color.setHex(0x38bdf8);
                    rm.material.emissive.setHex(0x0284c7);
                    rm.position.set(0, state.skyRings[idx].altM, -state.skyRings[idx].distM);
                });
                runwayPadMesh.position.set(0, 0.04, -state.landingZoneDistM);

                drillProgressWrap.classList.remove('hidden');
                drillProgressWrap.classList.add('flex');
                drillScoreText.textContent = 'Rings 0/5';
                setCoach('SKY FLIGHT TAKEOFF', 'bg-cyan-500/20 text-cyan-300 border-cyan-500/30',
                    'Release Brake, hold Gas (60%+) to build airspeed, & press Clutch into green zone to pitch up & fly!');
            }
        }

        function setCoach(badge, badgeClasses, text) {
            coachBadge.textContent = badge;
            coachBadge.className = `px-2 py-0.5 rounded-md text-[10px] sm:text-xs font-bold uppercase tracking-wider border shrink-0 ${badgeClasses}`;
            coachText.textContent = text;
        }

        function showOverlay(type, title, desc, btnText) {
            statusOverlay.classList.remove('hidden');
            canvasContainer.classList.remove('shuddering');
            overlayTitle.textContent = title;
            overlayDesc.textContent = desc;
            overlayActionBtn.textContent = btnText;

            if (type === 'stall') {
                overlayIcon.className = 'w-12 h-12 mx-auto mb-2.5 rounded-full bg-rose-500/20 text-rose-400 flex items-center justify-center text-2xl font-bold';
                overlayIcon.textContent = '⚠️';
            } else if (type === 'success') {
                overlayIcon.className = 'w-12 h-12 mx-auto mb-2.5 rounded-full bg-emerald-500/20 text-emerald-400 flex items-center justify-center text-2xl font-bold';
                overlayIcon.textContent = '🏆';
            }
        }

        // --- PEDAL INPUT HANDLING (MULTI-TOUCH, MOUSE & KEYBOARD) ---
        function setPedal(name, val) {
            const clamped = Math.max(0, Math.min(100, Math.round(val)));
            state[name] = clamped;
            fillEls[name].style.height = `${clamped}%`;
            pctEls[name].textContent = `${clamped}%`;

            if (clamped > 5) {
                pedalEls[name].classList.add('active-pedal');
            } else {
                pedalEls[name].classList.remove('active-pedal');
            }
        }

        function computePressureFromY(el, clientY) {
            const rect = el.getBoundingClientRect();
            const relY = (clientY - rect.top) / rect.height;
            return 35 + Math.max(0, Math.min(1, relY)) * 65;
        }

        const activeTouches = new Map();

        Object.entries(pedalEls).forEach(([pedalName, el]) => {
            el.addEventListener('touchstart', (e) => {
                e.preventDefault();
                if (!audioCtx && isSoundEnabled) initAudio();
                for (let i = 0; i < e.changedTouches.length; i++) {
                    const t = e.changedTouches[i];
                    activeTouches.set(t.identifier, pedalName);
                    setPedal(pedalName, computePressureFromY(el, t.clientY));
                }
            }, { passive: false });

            el.addEventListener('touchmove', (e) => {
                e.preventDefault();
                for (let i = 0; i < e.changedTouches.length; i++) {
                    const t = e.changedTouches[i];
                    const targetPedal = activeTouches.get(t.identifier);
                    if (targetPedal && pedalEls[targetPedal]) {
                        setPedal(targetPedal, computePressureFromY(pedalEls[targetPedal], t.clientY));
                    }
                }
            }, { passive: false });

            const handleTouchEnd = (e) => {
                e.preventDefault();
                for (let i = 0; i < e.changedTouches.length; i++) {
                    const t = e.changedTouches[i];
                    const targetPedal = activeTouches.get(t.identifier);
                    if (targetPedal) {
                        activeTouches.delete(t.identifier);
                        let stillHeld = false;
                        activeTouches.forEach((p) => { if (p === targetPedal) stillHeld = true; });
                        if (!stillHeld) {
                            setPedal(targetPedal, 0);
                        }
                    }
                }
            };
            el.addEventListener('touchend', handleTouchEnd, { passive: false });
            el.addEventListener('touchcancel', handleTouchEnd, { passive: false });

            // Mouse support
            let mouseDownOnPedal = false;
            el.addEventListener('mousedown', (e) => {
                mouseDownOnPedal = true;
                setPedal(pedalName, computePressureFromY(el, e.clientY));
            });
            window.addEventListener('mousemove', (e) => {
                if (mouseDownOnPedal) {
                    setPedal(pedalName, computePressureFromY(el, e.clientY));
                }
            });
            window.addEventListener('mouseup', () => {
                if (mouseDownOnPedal) {
                    mouseDownOnPedal = false;
                    setPedal(pedalName, 0);
                }
            });
        });

        // Keyboard Support
        window.addEventListener('keydown', (e) => {
            if (e.repeat) return;
            const k = e.key.toLowerCase();
            if (k === 'a' || e.key === 'Shift') state.keys.clutch = true;
            if (k === 's' || e.key === 'ArrowDown') state.keys.brake = true;
            if (k === 'd' || e.key === 'ArrowUp' || e.code === 'Space') state.keys.gas = true;
            if (k === 'r') resetSimulation(true);
            if (k === 'c') cycleCameraView();
        });

        window.addEventListener('keyup', (e) => {
            const k = e.key.toLowerCase();
            if (k === 'a' || e.key === 'Shift') {
                state.keys.clutch = false;
                setPedal('clutch', 0);
            }
            if (k === 's' || e.key === 'ArrowDown') {
                state.keys.brake = false;
                setPedal('brake', 0);
            }
            if (k === 'd' || e.key === 'ArrowUp' || e.code === 'Space') {
                state.keys.gas = false;
                setPedal('gas', 0);
            }
        });

        // --- PHYSICS & DRILL LOGIC ---
        let lastTime = performance.now();

        function updatePhysics(dt) {
            ['clutch', 'brake', 'gas'].forEach((p) => {
                if (state.keys[p]) {
                    setPedal(p, Math.min(100, state[p] + 340 * dt));
                }
            });

            if (!state.engineRunning) {
                state.rpm = Math.max(0, state.rpm - 1800 * dt);
                const gravityAccel = -Math.sin((state.slopeDeg * Math.PI) / 180) * 9.81;
                const brakeDecel = (state.brake / 100) * 14;
                let vMs = state.speedKmh / 3.6;
                vMs += gravityAccel * dt;
                if (Math.abs(vMs) > 0.01) {
                    const sign = Math.sign(vMs);
                    vMs = sign * Math.max(0, Math.abs(vMs) - (brakeDecel + 0.4) * dt);
                } else if (state.brake > 15) {
                    vMs = 0;
                }
                state.speedKmh = vMs * 3.6;
                state.distanceMeters += vMs * dt;
                state.wheelRotation += (vMs * dt) / 0.35;
                updateEngineAudio(0, false, 0);
                return;
            }

            let engagement = 0;
            if (state.clutch >= 64) {
                engagement = 0;
            } else if (state.clutch <= 36) {
                engagement = 1;
            } else {
                engagement = (64 - state.clutch) / (64 - 36);
            }

            if (state.mode === 'fly') {
                updateFlightPhysics(dt);
                updateEngineAudio(state.rpm, state.engineRunning, 0);
                return;
            }

            engagementBarEl.style.width = `${Math.round(engagement * 100)}%`;
            if (engagement === 0) {
                biteStatusTextEl.textContent = 'Disengaged';
                biteStatusTextEl.className = 'text-[10px] sm:text-xs font-bold text-slate-400';
            } else if (engagement < 0.85) {
                biteStatusTextEl.textContent = 'BITE POINT!';
                biteStatusTextEl.className = 'text-[10px] sm:text-xs font-extrabold text-emerald-400';
            } else {
                biteStatusTextEl.textContent = 'Fully Engaged';
                biteStatusTextEl.className = 'text-[10px] sm:text-xs font-bold text-sky-400';
            }

            const absSpeed = Math.abs(state.speedKmh);
            if (absSpeed < 22) state.gear = 1;
            else if (absSpeed < 42) state.gear = 2;
            else if (absSpeed < 68) state.gear = 3;
            else state.gear = 4;

            const gearRatios = { 1: 3.6, 2: 2.1, 3: 1.4, 4: 1.0 };
            const currentRatio = gearRatios[state.gear];

            const idleRpm = 850;
            const maxRpm = 7000;
            const freeRevTarget = idleRpm + (state.gas / 100) * (maxRpm - idleRpm);
            const wheelRpm = Math.max(0, state.speedKmh) * 34 * currentRatio;
            const targetRpm = freeRevTarget * (1 - engagement) + Math.max(wheelRpm, freeRevTarget * 0.38) * engagement;
            state.rpm += (targetRpm - state.rpm) * Math.min(1, 9 * dt);

            let vMs = state.speedKmh / 3.6;
            const rpmFactor = Math.max(0.25, Math.min(1.3, state.rpm / 2200));
            const idleCreepTorque = 1.65;
            const throttleTorque = (state.gas / 100) * 5.8;
            const driveAccel = engagement * (idleCreepTorque + throttleTorque) * rpmFactor * (currentRatio / 2.6);

            const gravityAccel = -Math.sin((state.slopeDeg * Math.PI) / 180) * 9.81;
            const brakeForce = (state.brake / 100) * 14.5;
            const rollingDrag = 0.25 + 0.008 * vMs * vMs;

            let netAccel = driveAccel + gravityAccel;

            if (state.brake > 3) {
                if (Math.abs(vMs) < 0.08 && Math.abs(netAccel) < brakeForce) {
                    vMs = 0;
                    netAccel = 0;
                } else {
                    const motionSign = vMs !== 0 ? Math.sign(vMs) : Math.sign(netAccel);
                    netAccel -= motionSign * brakeForce;
                }
            } else {
                if (Math.abs(vMs) > 0.02) {
                    netAccel -= Math.sign(vMs) * rollingDrag;
                } else if (Math.abs(netAccel) < 0.15) {
                    vMs = 0;
                    netAccel = 0;
                }
            }

            vMs += netAccel * dt;
            vMs = Math.max(-18 / 3.6, Math.min(95 / 3.6, vMs));
            state.speedKmh = vMs * 3.6;
            state.distanceMeters += vMs * dt;
            state.wheelRotation += (vMs * dt) / 0.35;

            const loadStress = engagement * (1 - Math.min(1, Math.max(0, state.speedKmh) / 8)) * (1 + (state.brake / 100) * 1.4);
            if (loadStress > 0.35 && state.rpm < 680) {
                state.shudder = Math.min(1, (680 - state.rpm) / 220);
                canvasContainer.classList.add('shuddering');
            } else {
                state.shudder = 0;
                canvasContainer.classList.remove('shuddering');
            }

            if (state.rpm < 460 && engagement > 0.28) {
                triggerStall();
                return;
            }

            updateDrills(dt, engagement);
            updateEngineAudio(state.rpm, state.engineRunning, state.shudder);
        }

        function triggerStall() {
            state.engineRunning = false;
            state.rpm = 0;
            state.shudder = 0;
            playStallSound();
            showOverlay(
                'stall',
                'Engine Stalled!',
                'You released the clutch too quickly without enough accelerator RPM.',
                'Restart Engine & Try Again'
            );
        }

        function updateDrills(dt, engagement) {
            if (state.drillCompleted) return;

            if (state.mode === 'free') {
                if (state.speedKmh > 5 && engagement > 0.9) {
                    setCoach('CRUISING SMOOTHLY', 'bg-emerald-500/20 text-emerald-400 border-emerald-500/30',
                        `Speed: ${Math.round(state.speedKmh)} km/h. Practice coming to a stop: press Clutch first, then Brake!`);
                }
            } else if (state.mode === 'launch') {
                if (state.drillPhase === 0) {
                    if (state.brake < 5 && state.clutch > 70) {
                        state.drillPhase = 1;
                        drillScoreText.textContent = 'Step 2/3';
                        setCoach('STEP 2: FIND BITE POINT', 'bg-emerald-500/20 text-emerald-400 border-emerald-500/30',
                            'Slowly lift Clutch into the green Bite Zone (42–62%) and add ~20% Gas.');
                    }
                } else if (state.drillPhase === 1) {
                    if (state.speedKmh >= 8 && engagement > 0.3) {
                        state.drillPhase = 2;
                        drillScoreText.textContent = 'Step 3/3';
                        setCoach('STEP 3: RELEASE CLUTCH FULLY', 'bg-sky-500/20 text-sky-300 border-sky-500/30',
                            'Car is rolling! Smoothly release Clutch all the way (0%) and accelerate to 25 km/h.');
                    }
                } else if (state.drillPhase === 2) {
                    if (state.speedKmh >= 24 && state.clutch < 10) {
                        state.smoothLaunchTimer += dt;
                        if (state.smoothLaunchTimer >= 1.2) {
                            state.drillCompleted = true;
                            drillScoreText.textContent = '100%';
                            showOverlay('success', 'Smooth Launch Mastered!',
                                'Zero stalls and smooth clutch modulation through the bite zone!',
                                'Practice Again');
                        }
                    }
                }
            } else if (state.mode === 'hill') {
                if (state.speedKmh < -2.2) {
                    setCoach('⚠️ ROLLING BACKWARD!', 'bg-rose-500/25 text-rose-300 border-rose-500/40',
                        'Press Brake! Lift Clutch to the Bite Zone first until the car holds, then release Brake with Gas.');
                } else if (state.speedKmh >= 15 && state.clutch < 20) {
                    state.hillHoldTimer += dt;
                    drillScoreText.textContent = `${Math.min(100, Math.round((state.hillHoldTimer / 1.5) * 100))}%`;
                    if (state.hillHoldTimer >= 1.5) {
                        state.drillCompleted = true;
                        showOverlay('success', 'Hill Start Conquered!',
                            'You balanced the clutch bite point and throttle on a 12% incline without rolling back!',
                            'Repeat Hill Challenge');
                    }
                }
            } else if (state.mode === 'traffic') {
                state.trafficTimer += dt;
                state.leadCarSpeed = 5 + Math.sin(state.trafficTimer * 0.7) * 5;
                state.leadCarDist += ((state.leadCarSpeed - state.speedKmh) / 3.6) * dt;
                telemetryBadge.textContent = `🚗 Gap: ${Math.max(0, state.leadCarDist).toFixed(1)}m`;

                if (state.leadCarDist <= 4.6) {
                    state.engineRunning = false;
                    showOverlay('stall', 'Bumper Tap!',
                        'You got too close to the 3D car ahead. Feather the Clutch and Brake to creep slowly!',
                        'Retry Traffic Crawl');
                    return;
                }
                if (state.leadCarDist > 28) {
                    state.leadCarDist = 14;
                }
                if (state.speedKmh > 1.5 && state.leadCarDist >= 5.0 && state.leadCarDist <= 16.0) {
                    state.trafficCrawlTimer += dt;
                    drillScoreText.textContent = `${Math.min(10, state.trafficCrawlTimer).toFixed(1)} / 10s`;
                    if (state.trafficCrawlTimer >= 10) {
                        state.drillCompleted = true;
                        showOverlay('success', 'Traffic Crawl Complete!',
                            'Great low-speed clutch & brake modulation in bumper-to-bumper traffic!',
                            'Practice Again');
                    }
                }
            }
        }

        function updateFlightPhysics(dt) {
            state.wingDeploy += (1 - state.wingDeploy) * Math.min(1, 5 * dt);

            let desiredPitch = 0;
            if (state.clutch < 35) {
                desiredPitch = -15 * (1 - state.clutch / 35);
            } else if (state.clutch <= 65) {
                const t = (state.clutch - 35) / 30;
                desiredPitch = 1 + t * 10;
            } else {
                const t = (state.clutch - 65) / 35;
                desiredPitch = 11 + t * 13;
            }

            if (state.altitudeM <= 0.05 && desiredPitch < 0) {
                desiredPitch = 0;
            }

            state.carPitchDeg += (desiredPitch - state.carPitchDeg) * Math.min(1, 4.5 * dt);
            telemetryBadge.textContent = `✈️ Alt: ${Math.round(state.altitudeM)}m • Pitch: ${Math.round(state.carPitchDeg)}°`;

            const pitchNorm = Math.max(0, Math.min(1, (state.carPitchDeg + 15) / 39));
            engagementBarEl.style.width = `${Math.round(pitchNorm * 100)}%`;

            if (state.altitudeM <= 0.1 && state.speedKmh < 45) {
                biteStatusTextEl.textContent = 'Runway Roll';
                biteStatusTextEl.className = 'text-[10px] sm:text-xs font-bold text-slate-400';
            } else if (state.carPitchDeg > 13) {
                biteStatusTextEl.textContent = `Climb +${Math.round(state.carPitchDeg)}°`;
                biteStatusTextEl.className = 'text-[10px] sm:text-xs font-extrabold text-cyan-300';
            } else if (state.carPitchDeg >= -1) {
                biteStatusTextEl.textContent = `Hover +${Math.round(state.carPitchDeg)}°`;
                biteStatusTextEl.className = 'text-[10px] sm:text-xs font-extrabold text-emerald-400';
            } else {
                biteStatusTextEl.textContent = `Descend ${Math.round(state.carPitchDeg)}°`;
                biteStatusTextEl.className = 'text-[10px] sm:text-xs font-bold text-amber-400';
            }

            const targetRpm = 1100 + (state.gas / 100) * 5900;
            state.rpm += (targetRpm - state.rpm) * Math.min(1, 6 * dt);

            let vMs = state.speedKmh / 3.6;
            const thrustAccel = (state.gas / 100) * 11.5;
            const airbrakeDecel = (state.brake / 100) * (state.altitudeM > 0.1 ? 8.5 : 15.0);
            const aeroDrag = 0.0055 * vMs * vMs + 0.18;
            const pitchGravityEffect = -Math.sin((state.carPitchDeg * Math.PI) / 180) * 4.2;

            let netForwardAccel = thrustAccel - aeroDrag + pitchGravityEffect;

            if (state.brake > 3) {
                if (vMs < 0.1 && thrustAccel < airbrakeDecel) {
                    vMs = 0;
                    netForwardAccel = 0;
                } else {
                    netForwardAccel -= airbrakeDecel;
                }
            }

            vMs = Math.max(0, Math.min(145 / 3.6, vMs + netForwardAccel * dt));
            state.speedKmh = vMs * 3.6;
            state.distanceMeters += vMs * dt;
            if (state.altitudeM <= 0.1) {
                state.wheelRotation += (vMs * dt) / 0.35;
            }

            const liftFactor = Math.max(0, Math.min(1.4, (state.speedKmh - 42) / 55));
            const pitchRad = (state.carPitchDeg * Math.PI) / 180;
            const targetVerticalVel = liftFactor * Math.sin(pitchRad) * 18.5 - (1 - Math.min(1, liftFactor)) * 4.5;

            if (state.altitudeM <= 0 && targetVerticalVel <= 0) {
                state.altitudeM = 0;
                state.verticalVel = 0;
                state.carPitchDeg *= 0.85;
            } else {
                state.verticalVel += (targetVerticalVel - state.verticalVel) * Math.min(1, 3.8 * dt);
                state.altitudeM = Math.max(0, Math.min(95, state.altitudeM + state.verticalVel * dt));
            }

            if (!state.drillCompleted) {
                state.skyRings.forEach((ring, idx) => {
                    if (!ring.passed && Math.abs(state.distanceMeters - ring.distM) < 9.5) {
                        if (Math.abs(state.altitudeM - ring.altM) <= ring.radiusM + 2.5) {
                            ring.passed = true;
                            state.ringsCollected++;
                            drillScoreText.textContent = `Rings ${state.ringsCollected}/${state.totalRings}`;
                            if (ringMeshes[idx]) {
                                ringMeshes[idx].material.color.setHex(0x10b981);
                                ringMeshes[idx].material.emissive.setHex(0x059669);
                            }
                        }
                    }
                });

                const distToRunway = state.landingZoneDistM - state.distanceMeters;

                if (state.altitudeM < 1.5 && state.distanceMeters < 100) {
                    if (state.speedKmh < 48) {
                        setCoach('TAKEOFF ROLL', 'bg-cyan-500/20 text-cyan-300 border-cyan-500/30',
                            'Hold Gas (70%+) to reach 55 km/h, then press Clutch into the green zone to lift off!');
                    } else {
                        setCoach('ROTATE & CLIMB!', 'bg-emerald-500/20 text-emerald-400 border-emerald-500/30',
                            'Airspeed ready! Press Clutch into the green Hover/Climb zone to pitch nose up into the sky!');
                    }
                } else if (distToRunway > 90) {
                    setCoach(`ALTITUDE: ${Math.round(state.altitudeM)}m`, 'bg-sky-500/20 text-sky-300 border-sky-500/30',
                        `Fly through the 3D sky rings (${state.ringsCollected}/${state.totalRings})! Clutch controls pitch; Gas controls thrust.`);
                } else if (distToRunway > -45) {
                    setCoach(`LANDING ZONE (${Math.max(0, Math.round(distToRunway))}m)`, 'bg-amber-500/20 text-amber-400 border-amber-500/30',
                        'Release Clutch to pitch nose down, ease off Gas, and tap Brake to land on the glowing 3D Runway!');
                }

                if (state.distanceMeters >= state.landingZoneDistM - 45 && state.distanceMeters <= state.landingZoneDistM + 65) {
                    if (state.altitudeM <= 0.3 && state.speedKmh <= 28) {
                        state.drillCompleted = true;
                        drillScoreText.textContent = 'LANDED!';
                        showOverlay('success', 'Smooth Sky Landing!',
                            `You flew through ${state.ringsCollected}/${state.totalRings} sky rings and landed safely on the 3D runway!`,
                            'Fly Again');
                    }
                } else if (state.distanceMeters > state.landingZoneDistM + 75 && !state.drillCompleted) {
                    state.drillCompleted = true;
                    showOverlay('success', 'Flight Complete!',
                        `You flew ${Math.round(state.distanceMeters)}m and collected ${state.ringsCollected}/${state.totalRings} sky rings!`,
                        'Fly Again');
                }
            }
        }

        // --- HUD & 3D SCENE SYNCHRONIZATION ---
        function updateHUD() {
            const displayRpm = Math.round(state.rpm);
            rpmValueEl.textContent = displayRpm;
            rpmBarEl.style.width = `${Math.min(100, (displayRpm / 7000) * 100)}%`;

            if (displayRpm > 5200) {
                rpmValueEl.className = 'font-mono-tech text-xs sm:text-sm font-bold text-rose-400';
            } else if (displayRpm < 650 && state.engineRunning) {
                rpmValueEl.className = 'font-mono-tech text-xs sm:text-sm font-bold text-amber-400';
            } else {
                rpmValueEl.className = 'font-mono-tech text-xs sm:text-sm font-bold text-emerald-400';
            }

            const spd = Math.round(state.speedKmh);
            speedValueEl.textContent = spd < 0 ? `${spd}` : spd;
            speedValueEl.className = spd < 0
                ? 'font-mono-tech text-base sm:text-xl font-extrabold text-rose-400 leading-none'
                : 'font-mono-tech text-base sm:text-xl font-extrabold text-white leading-none';

            if (state.mode === 'fly') {
                gearValueEl.textContent = `${Math.round(state.altitudeM)}m`;
                gearValueEl.nextElementSibling.textContent = 'Alt';
            } else {
                gearValueEl.textContent = state.gear;
                gearValueEl.nextElementSibling.textContent = 'Gear';
            }
        }

        function update3DScene() {
            // 1. Tilt entire 3D world upward smoothly when on a hill
            const targetSlopeRad = (state.slopeDeg * Math.PI) / 180;
            worldSlopeGroup.rotation.x += (targetSlopeRad - worldSlopeGroup.rotation.x) * 0.12;

            // 2. Scroll repeating 3D highway segments seamlessly behind the car
            const totalSpan = segmentCount * segmentSpacing;
            const modDist = ((state.distanceMeters % totalSpan) + totalSpan) % totalSpan;
            for (let i = 0; i < segmentCount; i++) {
                const baseZ = 24 - i * segmentSpacing;
                let z = baseZ + modDist;
                if (z > 24) z -= totalSpan;
                scrollingObjects[i].position.z = z;
            }

            // 3. Player Car elevation, pitch, wheel spin, brake lights, and jet flame
            const carY = state.mode === 'fly' ? state.altitudeM : 0;
            playerCar.group.position.y = carY;

            const groundSuspensionPitch = (state.speedKmh > 0 ? 0.015 : 0) + (state.brake > 30 && state.speedKmh > 1 ? -0.025 : 0);
            const pitchRad = state.mode === 'fly'
                ? (state.carPitchDeg * Math.PI) / 180
                : groundSuspensionPitch;
            playerCar.group.rotation.x = pitchRad;

            playerCar.wheels.forEach((w) => {
                w.rotation.x = -state.wheelRotation;
            });

            // Brake light glow
            playerCar.tailMat.emissiveIntensity = state.brake > 10 ? 4.2 : 1.1;

            // Flying Car jet thruster cone
            if (state.mode === 'fly' && playerCar.thrusterFlame) {
                if (state.gas > 5 && state.engineRunning) {
                    playerCar.thrusterFlame.visible = true;
                    const scaleZ = 0.5 + (state.gas / 100) * 1.4 + Math.sin(performance.now() * 0.06) * 0.12;
                    playerCar.thrusterFlame.scale.set(1, 1, scaleZ);
                } else {
                    playerCar.thrusterFlame.visible = false;
                }
            }

            // 4. Traffic Mode Lead Car position & brake lights
            if (state.mode === 'traffic') {
                leadCar.group.position.set(0, 0, -state.leadCarDist);
                leadCar.tailMat.emissiveIntensity = state.leadCarSpeed < 1.5 ? 4.2 : 1.1;
                leadCar.wheels.forEach((w) => {
                    w.rotation.x -= (state.leadCarSpeed / 3.6) * 0.04;
                });
            }

            // 5. Flying Mode Sky Rings, Clouds & Runway relative Z positions
            if (state.mode === 'fly') {
                runwayPadMesh.position.z = -(state.landingZoneDistM - state.distanceMeters);
                state.skyRings.forEach((ring, idx) => {
                    const rm = ringMeshes[idx];
                    rm.position.z = -(ring.distM - state.distanceMeters);
                    rm.rotation.z += 0.025;
                });
                cloudMeshes.forEach((cm, idx) => {
                    const cloudZ = -40 - idx * 45 + ((state.distanceMeters * 0.45) % 720);
                    cm.position.z = cloudZ > 30 ? cloudZ - 720 : cloudZ;
                });
            }

            // 6. Dynamic 3D Camera Positioning (Chase 3D / Angled Side 3D / Hood Cockpit)
            const localCarPos = new THREE.Vector3(0, carY, 0);
            const worldCarPos = localCarPos.applyMatrix4(worldSlopeGroup.matrixWorld);

            let desiredCamOffset = new THREE.Vector3(3.4, 2.55, 6.4);
            let lookOffset = new THREE.Vector3(0, 1.05, -7.5);

            if (state.cameraView === 'side') {
                desiredCamOffset.set(7.8, 2.2, 1.4);
                lookOffset.set(0, 0.9, -2.5);
            } else if (state.cameraView === 'hood') {
                desiredCamOffset.set(0, 1.38, -0.35);
                lookOffset.set(0, 1.15, -14.0);
            }

            const targetCamPos = worldCarPos.clone().add(desiredCamOffset);
            camera.position.lerp(targetCamPos, 0.16);

            const targetLookAt = worldCarPos.clone().add(lookOffset);
            camera.lookAt(targetLookAt);
        }

        function cycleCameraView() {
            const views = [
                { id: 'chase', label: 'Chase 3D' },
                { id: 'side',  label: 'Side 3D' },
                { id: 'hood',  label: 'Hood Cam' }
            ];
            const nextIdx = (views.findIndex((v) => v.id === state.cameraView) + 1) % views.length;
            state.cameraView = views[nextIdx].id;
            camLabelText.textContent = views[nextIdx].label;
        }

        function resizeRenderer() {
            const rect = canvasContainer.getBoundingClientRect();
            if (rect.width === 0 || rect.height === 0) return;
            camera.aspect = rect.width / rect.height;
            camera.updateProjectionMatrix();
            renderer.setSize(rect.width, rect.height);
        }
        window.addEventListener('resize', resizeRenderer);

        // --- MAIN ANIMATION LOOP ---
        function gameLoop(now) {
            const dt = Math.min(0.05, (now - lastTime) / 1000);
            lastTime = now;

            updatePhysics(dt);
            updateHUD();
            update3DScene();
            renderer.render(scene, camera);

            requestAnimationFrame(gameLoop);
        }

        // Event Listeners for UI Controls
        modeSelect.addEventListener('change', () => resetSimulation(false));
        camToggleBtn.addEventListener('click', cycleCameraView);
        resetBtn.addEventListener('click', () => resetSimulation(true));
        overlayActionBtn.addEventListener('click', () => resetSimulation(true));
        soundToggleBtn.addEventListener('click', toggleSound);

        // Start on Window Load
        window.onload = function () {
            resizeRenderer();
            resetSimulation(false);
            lastTime = performance.now();
            requestAnimationFrame(gameLoop);
        };
    </script>
</body>
</html>
```
