<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>3D 擬真射箭大賽</title>
    <!-- 引入 Tailwind CSS 與 Three.js -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;700;900&display=swap" rel="stylesheet">
    <style>
        body, html {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            font-family: 'Noto Sans TC', sans-serif;
            background-color: #1a202c;
            user-select: none;
            -webkit-user-select: none;
            touch-action: none;
        }
        #game-canvas {
            display: block;
            width: 100%;
            height: 100%;
        }
        /* 準星與呼吸圓環動畫 */
        #crosshair-container {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            pointer-events: none;
            z-index: 10;
        }
        .glass-panel {
            background: rgba(15, 23, 42, 0.82);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.15);
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.4);
        }
        /* 按鈕美化 */
        .btn-game {
            background: linear-gradient(135deg, #f59e0b 0%, #d97706 100%);
            box-shadow: 0 4px 15px rgba(245, 158, 11, 0.4);
            transition: all 0.2s ease;
        }
        .btn-game:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(245, 158, 11, 0.6);
        }
        .btn-game:active {
            transform: translateY(1px);
        }
        .option-btn {
            border: 2px solid rgba(255, 255, 255, 0.15);
            background: rgba(30, 41, 59, 0.7);
            transition: all 0.2s ease;
        }
        .option-btn.active {
            border-color: #f59e0b;
            background: rgba(245, 158, 11, 0.2);
            color: #fbbf24;
        }
        /* 自訂調色盤樣式 */
        input[type="color"] {
            -webkit-appearance: none;
            border: none;
            width: 36px;
            height: 36px;
            border-radius: 50%;
            cursor: pointer;
            padding: 0;
            background: none;
        }
        input[type="color"]::-webkit-color-swatch-wrapper {
            padding: 0;
        }
        input[type="color"]::-webkit-color-swatch {
            border: 2px solid rgba(255,255,255,0.4);
            border-radius: 50%;
        }
        /* 自訂捲軸 */
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: rgba(15, 23, 42, 0.5);
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(245, 158, 11, 0.5);
            border-radius: 3px;
        }
    </style>
</head>
<body class="relative text-white">

    <!-- 3D 畫布容器 -->
    <div id="canvas-container" class="w-full h-full"></div>

    <!-- 動態準星 UI (瞄準器瞄到哪裡就射到哪裡) -->
    <div id="crosshair-container" class="hidden flex items-center justify-center">
        <svg id="aim-ring" width="120" height="120" viewBox="0 0 120 120" class="transition-transform duration-75">
            <!-- 外圈代表拉力與穩定度 -->
            <circle cx="60" cy="60" r="50" fill="none" stroke="rgba(255,255,255,0.3)" stroke-width="2" stroke-dasharray="4 4"/>
            <circle id="power-circle" cx="60" cy="60" r="45" fill="none" stroke="#f59e0b" stroke-width="3.5" stroke-dasharray="283" stroke-dashoffset="283" transform="rotate(-90 60 60)"/>
            <!-- 精準光學瞄準鏡十字與中心紅點 -->
            <circle cx="60" cy="60" r="14" fill="none" stroke="rgba(239, 68, 68, 0.6)" stroke-width="1.5"/>
            <line x1="60" y1="38" x2="60" y2="52" stroke="#ef4444" stroke-width="2"/>
            <line x1="60" y1="68" x2="60" y2="82" stroke="#ef4444" stroke-width="2"/>
            <line x1="38" y1="60" x2="52" y2="60" stroke="#ef4444" stroke-width="2"/>
            <line x1="68" y1="60" x2="82" y2="60" stroke="#ef4444" stroke-width="2"/>
            <circle cx="60" cy="60" r="2.5" fill="#ef4444"/>
        </svg>
    </div>

    <!-- 頂部 HUD 狀態列 -->
    <div class="absolute top-0 left-0 w-full p-4 flex flex-wrap justify-between items-start pointer-events-none z-20 gap-2">
        <!-- 左側：選手名稱、分數、箭矢數與靶距 -->
        <div class="glass-panel rounded-2xl p-3 sm:p-4 flex items-center gap-3 sm:gap-5">
            <div>
                <div class="text-xs text-slate-400 font-bold tracking-wider">選手</div>
                <div id="player-hud-display" class="text-sm sm:text-base font-black text-white truncate max-w-[90px] sm:max-w-[120px]">玩家</div>
            </div>
            <div class="h-8 w-px bg-slate-700"></div>
            <div>
                <div class="text-xs text-slate-400 font-bold tracking-wider">總得分</div>
                <div id="score-display" class="text-2xl sm:text-3xl font-black text-amber-400">0</div>
            </div>
            <div class="h-8 w-px bg-slate-700"></div>
            <div>
                <div class="text-xs text-slate-400 font-bold tracking-wider">剩餘箭矢</div>
                <div id="arrows-display" class="text-lg sm:text-xl font-bold text-white">6 箭</div>
            </div>
            <div class="h-8 w-px bg-slate-700"></div>
            <div>
                <div class="text-xs text-slate-400 font-bold tracking-wider">靶距 / 弓種</div>
                <div class="text-sm sm:text-base font-bold text-sky-400">
                    <span id="distance-display">30m</span> · <span id="bow-type-display" class="text-emerald-400">反曲弓</span>
                </div>
            </div>
        </div>

        <!-- 右側：大會廣播字幕條與風向儀 -->
        <div class="flex flex-col items-end gap-2">
            <div class="glass-panel rounded-2xl p-3 flex items-center gap-3">
                <div class="relative w-9 h-9 rounded-full bg-slate-800 border border-slate-600 flex items-center justify-center">
                    <svg id="wind-arrow" class="w-5 h-5 text-sky-400 transition-transform duration-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M5 10l7-7m0 0l7 7m-7-7v18"/>
                    </svg>
                </div>
                <div>
                    <div class="text-xs text-slate-400 font-bold">現場微風</div>
                    <div id="wind-speed-display" class="text-sm font-bold text-sky-300">0.0 m/s</div>
                </div>
            </div>
            <!-- 大會廣播器提示框 -->
            <div id="announcer-box" class="glass-panel rounded-xl px-4 py-2 border-l-4 border-amber-400 flex items-center gap-2 transition-all duration-300 opacity-90">
                <span class="text-amber-400 animate-pulse">📢</span>
                <span id="announcer-text" class="text-xs sm:text-sm font-bold text-slate-100">大會廣播：選手請就位，準備射擊！</span>
            </div>
        </div>
    </div>

    <!-- 命中分數飄字提示 -->
    <div id="hit-feedback" class="absolute top-1/3 left-1/2 transform -translate-x-1/2 -translate-y-1/2 pointer-events-none z-30 opacity-0 transition-all duration-500 text-center">
        <div id="hit-score-text" class="text-5xl sm:text-6xl font-black text-amber-400 drop-shadow-[0_4px_10px_rgba(0,0,0,0.8)]">+10</div>
        <div id="hit-desc-text" class="text-sm sm:text-base font-bold text-white bg-black/70 px-4 py-1 rounded-full mt-1">大會廣播：10分！正中紅心！</div>
    </div>

    <!-- 底部操作提示與控制按鈕 -->
    <div class="absolute bottom-4 left-0 w-full px-4 flex flex-col items-center pointer-events-none z-20">
        <div id="instruction-toast" class="glass-panel px-4 py-2 rounded-full text-xs sm:text-sm text-slate-200 mb-3 text-center">
            按住滑鼠左鍵（或觸控螢幕）拉弓，將紅點準星直接對準目標放開即可精準命中！
        </div>
        <div class="flex gap-3 pointer-events-auto">
            <button id="btn-open-setup" class="glass-panel hover:bg-slate-800 text-white px-4 py-2 rounded-xl text-sm font-bold transition">
                ⚙️ 更換距離與弓具
            </button>
            <button id="btn-sound" class="glass-panel hover:bg-slate-800 text-white px-4 py-2 rounded-xl text-sm font-bold transition">
                🔊 廣播與音效: 開
            </button>
        </div>
    </div>

    <!-- 賽前設定大廳 (距離、弓種、調色盤) -->
    <div id="setup-modal" class="fixed inset-0 bg-black/75 backdrop-blur-md flex items-center justify-center z-50 p-4 overflow-y-auto">
        <div class="glass-panel max-w-lg w-full rounded-3xl p-6 sm:p-8 border border-slate-700 my-auto">
            <div class="text-center mb-6">
                <span class="inline-block px-3 py-1 rounded-full bg-amber-500/20 text-amber-400 text-xs font-bold mb-2 border border-amber-500/30">
                    🎯 精準光學直瞄系統
                </span>
                <h1 class="text-2xl sm:text-3xl font-black text-white">3D 擬真射箭錦標賽</h1>
                <p class="text-slate-400 text-xs sm:text-sm mt-1">瞄準器紅點瞄到哪裡就會射到哪裡，請自訂您的比賽裝備！</p>
            </div>

            <div class="space-y-5 text-left">
                <!-- 1. 選手暱稱 (最上方顯眼區塊) -->
                <div class="bg-amber-500/10 border border-amber-500/40 rounded-2xl p-3.5">
                    <label for="player-name-input" class="block text-sm font-black text-amber-400 tracking-wider mb-1.5">
                        ✍️ 請填入選手暱稱 (將顯示於大會廣播與排行榜)
                    </label>
                    <div class="relative flex items-center">
                        <input id="player-name-input" type="text" maxlength="12" value="" placeholder="點此輸入你的專屬暱稱（例如：神箭手小王）..."
                            class="w-full bg-slate-950/90 border-2 border-amber-500/50 rounded-xl px-4 py-2.5 text-white font-bold placeholder-slate-400 focus:outline-none focus:border-amber-400 focus:ring-2 focus:ring-amber-400/30 transition">
                    </div>
                    <!-- 暱稱重複或空白提示訊息 -->
                    <p id="name-error-msg" class="hidden text-xs sm:text-sm font-bold text-rose-400 mt-2 flex items-center gap-1.5">
                        <span>⚠️</span>
                        <span id="name-error-text">已經有人輸入這名字，請輸入別的！</span>
                    </p>
                </div>

                <!-- 2. 選擇射擊距離 (10m ~ 50m) -->
                <div>
                    <label class="block text-xs font-bold text-slate-300 uppercase tracking-wider mb-2">2. 選擇比賽距離 (公尺)</label>
                    <div class="grid grid-cols-5 gap-2" id="distance-selector">
                        <button type="button" data-dist="10" class="option-btn py-2.5 rounded-xl font-black text-sm">10m</button>
                        <button type="button" data-dist="20" class="option-btn py-2.5 rounded-xl font-black text-sm">20m</button>
                        <button type="button" data-dist="30" class="option-btn active py-2.5 rounded-xl font-black text-sm">30m</button>
                        <button type="button" data-dist="40" class="option-btn py-2.5 rounded-xl font-black text-sm">40m</button>
                        <button type="button" data-dist="50" class="option-btn py-2.5 rounded-xl font-black text-sm">50m</button>
                    </div>
                </div>

                <!-- 3. 選擇弓的種類 -->
                <div>
                    <label class="block text-xs font-bold text-slate-300 uppercase tracking-wider mb-2">3. 選擇弓具種類</label>
                    <div class="grid grid-cols-2 gap-3" id="bow-selector">
                        <button type="button" data-bow="recurve" class="option-btn active p-3 rounded-xl text-left">
                            <div class="font-black text-base">🏹 奧運反曲弓</div>
                            <div class="text-xs text-slate-400 mt-0.5">經典流線弓臂，輕巧靈活</div>
                        </button>
                        <button type="button" data-bow="compound" class="option-btn p-3 rounded-xl text-left">
                            <div class="font-black text-base">⚙️ 競技複合弓</div>
                            <div class="text-xs text-slate-400 mt-0.5">雙偏心滑輪組，極致穩定省力</div>
                        </button>
                    </div>
                </div>

                <!-- 4. 自訂弓身調色盤 -->
                <div>
                    <label class="block text-xs font-bold text-slate-300 uppercase tracking-wider mb-2">4. 弓身專屬塗裝調色盤</label>
                    <div class="bg-slate-900/80 border border-slate-700/80 rounded-2xl p-3 flex flex-wrap items-center justify-between gap-3">
                        <div class="flex items-center gap-2" id="preset-colors">
                            <button type="button" data-color="#1e293b" class="w-7 h-7 rounded-full border-2 border-white/50" style="background:#1e293b" title="曜石黑"></button>
                            <button type="button" data-color="#dc2626" class="w-7 h-7 rounded-full border-2 border-white/50" style="background:#dc2626" title="烈焰紅"></button>
                            <button type="button" data-color="#0284c7" class="w-7 h-7 rounded-full border-2 border-white/50" style="background:#0284c7" title="極光藍"></button>
                            <button type="button" data-color="#10b981" class="w-7 h-7 rounded-full border-2 border-white/50" style="background:#10b981" title="翡翠綠"></button>
                            <button type="button" data-color="#f59e0b" class="w-7 h-7 rounded-full border-2 border-white/50" style="background:#f59e0b" title="榮耀金"></button>
                            <button type="button" data-color="#a855f7" class="w-7 h-7 rounded-full border-2 border-white/50" style="background:#a855f7" title="魅影紫"></button>
                        </div>
                        <div class="flex items-center gap-2 pl-2 border-l border-slate-700">
                            <span class="text-xs text-slate-400">自訂調色：</span>
                            <input type="color" id="bow-color-picker" value="#dc2626">
                        </div>
                    </div>
                </div>
            </div>

            <div class="mt-6 flex gap-3">
                <button id="btn-view-leaderboard" type="button" class="glass-panel hover:bg-slate-800 px-4 py-3.5 rounded-2xl font-bold text-sm text-amber-400 border border-amber-500/30 transition">
                    🏆 排行榜
                </button>
                <button id="btn-start-game" type="button" class="btn-game flex-1 py-3.5 rounded-2xl font-black text-lg text-slate-950 tracking-wide cursor-pointer">
                    進入賽場 (共 6 箭)
                </button>
            </div>
        </div>
    </div>

    <!-- 賽後結算與排行榜 Modal -->
    <div id="leaderboard-modal" class="hidden fixed inset-0 bg-black/80 backdrop-blur-md flex items-center justify-center z-50 p-4">
        <div class="glass-panel max-w-md w-full rounded-3xl p-6 sm:p-8 text-center border border-slate-700">
            <div class="text-4xl mb-2">🏆</div>
            <h2 id="lb-title" class="text-2xl font-black text-white mb-1">大會榮譽排行榜</h2>
            <p id="lb-subtitle" class="text-xs sm:text-sm text-slate-400 mb-4">滿分 60 分 (共 6 支箭)</p>

            <!-- 本局個人成績摘要 (比賽結束時顯示) -->
            <div id="current-match-summary" class="hidden bg-amber-500/15 border border-amber-500/40 rounded-2xl p-3.5 mb-4 text-left">
                <div class="flex justify-between items-center">
                    <div>
                        <div class="text-xs text-amber-300 font-bold">本局最終成績</div>
                        <div id="summary-player-info" class="text-sm font-bold text-white mt-0.5">選手 · 30m · 反曲弓</div>
                    </div>
                    <div id="summary-score" class="text-3xl font-black text-amber-400">0 分</div>
                </div>
            </div>

            <!-- 排行榜列表 -->
            <div class="bg-slate-900/90 rounded-2xl border border-slate-800 overflow-hidden mb-6">
                <div class="grid grid-cols-12 text-xs font-bold text-slate-400 bg-slate-800/80 py-2.5 px-3">
                    <div class="col-span-2 text-center">名次</div>
                    <div class="col-span-4 text-left">選手</div>
                    <div class="col-span-4 text-center">距離 / 弓種</div>
                    <div class="col-span-2 text-right">總分</div>
                </div>
                <div id="leaderboard-list" class="max-h-60 overflow-y-auto divide-y divide-slate-800/80 text-sm">
                    <!-- 動態生成排行榜項目 -->
                </div>
            </div>

            <div class="flex gap-3">
                <button id="btn-back-setup" class="glass-panel hover:bg-slate-800 flex-1 py-3 rounded-2xl font-bold text-sm text-white transition">
                    ⚙️ 調整裝備/距離
                </button>
                <button id="btn-play-again" class="btn-game flex-1 py-3 rounded-2xl font-black text-base text-slate-950">
                    再射一局
                </button>
            </div>
        </div>
    </div>

    <script>
        /**
         * 3D 擬真射箭錦標賽
         * 功能特色：
         * 1. 光學直瞄彈道校準：準星紅點所指即為箭矢落點 (自動進行零點歸零彈道補償)
         * 2. 賽前裝備自訂：10~50公尺距離選擇、反曲弓/複合弓模型切換、即時調色盤塗裝
         * 3. 大會語音廣播系統：整合 Web Speech API 中文語音播報與字幕提示
         * 4. 本地端持久化榮譽排行榜
         */

        // --- 遊戲與裝備狀態 ---
        const gameState = {
            isPlaying: false,
            playerName: '',
            selectedDistance: 30,    // 10, 20, 30, 40, 50 公尺
            bowType: 'recurve',      // 'recurve' 或 'compound'
            bowColor: '#dc2626',     // 弓身主色
            score: 0,
            totalArrows: 6,
            arrowsLeft: 6,
            windSpeed: 0,            // m/s
            windAngle: 0,            // 弧度
            soundEnabled: true,

            // 瞄準與拉弓狀態
            isAiming: false,
            drawPower: 0,            // 0 ~ 1
            drawStartTime: 0,
            aimYaw: 0,               // 水平偏轉角
            aimPitch: 0.02,          // 垂直仰角
            lastPointerX: 0,
            lastPointerY: 0,

            // 飛行中的箭矢狀態
            activeArrow: null,
            stuckArrows: [],

            // 預設排行榜紀錄
            leaderboard: []
        };

        // 初始化讀取本地排行榜
        function loadLeaderboard() {
            try {
                const saved = localStorage.getItem('archery_3d_leaderboard_v2');
                if (saved) {
                    gameState.leaderboard = JSON.parse(saved);
                } else {
                    gameState.leaderboard = [
                        { name: '奧運金牌林教練', distance: 50, bowType: 'compound', score: 58 },
                        { name: '風之神射手', distance: 40, bowType: 'recurve', score: 54 },
                        { name: '百步穿楊阿豪', distance: 30, bowType: 'compound', score: 51 },
                        { name: '精準小天后', distance: 20, bowType: 'recurve', score: 48 }
                    ];
                }
            } catch (e) {
                gameState.leaderboard = [];
            }
        }

        function saveLeaderboard() {
            try {
                localStorage.setItem('archery_3d_leaderboard_v2', JSON.stringify(gameState.leaderboard));
            } catch (e) {
                console.warn('無法儲存排行榜至 localStorage');
            }
        }

        // --- 音效與大會廣播引擎 ---
        class AudioAndAnnouncerEngine {
            constructor() {
                this.initialized = false;
                this.synth = null;
                this.noise = null;
            }

            async init() {
                if (this.initialized) return;
                try {
                    await Tone.start();
                    this.synth = new Tone.PolySynth(Tone.Synth).toDestination();
                    this.noise = new Tone.NoiseSynth({
                        noise: { type: 'brown' },
                        envelope: { attack: 0.05, decay: 0.2, sustain: 0 }
                    }).toDestination();
                    this.initialized = true;
                } catch (e) {
                    console.warn('音效初始化略過:', e);
                }
            }

            playDraw() {
                if (!gameState.soundEnabled || !this.initialized) return;
                try {
                    this.noise.volume.value = -18;
                    this.noise.triggerAttackRelease("8n");
                } catch (e) {}
            }

            playRelease() {
                if (!gameState.soundEnabled || !this.initialized) return;
                try {
                    const twang = new Tone.MembraneSynth({
                        pitchDecay: 0.05,
                        octaves: 3,
                        envelope: { attack: 0.001, decay: 0.25, sustain: 0 }
                    }).toDestination();
                    twang.volume.value = -8;
                    twang.triggerAttackRelease("G2", "16n");
                } catch (e) {}
            }

            playHitTarget(score) {
                if (!gameState.soundEnabled || !this.initialized) return;
                try {
                    const thud = new Tone.MembraneSynth().toDestination();
                    thud.volume.value = -4;
                    thud.triggerAttackRelease("C1", "8n");

                    if (score >= 9) {
                        this.synth.volume.value = -10;
                        this.synth.triggerAttackRelease(["C5", "E5", "G5"], "8n", "+0.05");
                    } else if (score >= 6) {
                        this.synth.volume.value = -12;
                        this.synth.triggerAttackRelease(["A4", "C5"], "8n", "+0.05");
                    }
                } catch (e) {}
            }

            // 大會即時語音與字幕廣播
            announce(text, speakText = null) {
                const box = document.getElementById('announcer-box');
                const label = document.getElementById('announcer-text');
                label.textContent = `大會廣播：${text}`;

                box.classList.remove('scale-100');
                box.classList.add('scale-105', 'bg-amber-950/90');
                setTimeout(() => {
                    box.classList.remove('scale-105', 'bg-amber-950/90');
                    box.classList.add('scale-100');
                }, 400);

                if (!gameState.soundEnabled) return;
                try {
                    if ('speechSynthesis' in window) {
                        window.speechSynthesis.cancel();
                        const utterance = new SpeechSynthesisUtterance(speakText || text);
                        utterance.lang = 'zh-TW';
                        utterance.rate = 1.08;
                        utterance.pitch = 1.05;
                        window.speechSynthesis.speak(utterance);
                    }
                } catch (e) {
                    console.warn('語音播報不支援:', e);
                }
            }
        }
        const audio = new AudioAndAnnouncerEngine();

        // --- Three.js 3D 場景初始化 ---
        const container = document.getElementById('canvas-container');
        const scene = new THREE.Scene();
        scene.background = new THREE.Color(0x87ceeb);
        scene.fog = new THREE.FogExp2(0x93c5fd, 0.0045);

        const camera = new THREE.PerspectiveCamera(45, window.innerWidth / window.innerHeight, 0.1, 500);
        const defaultCamPos = new THREE.Vector3(0.28, 1.58, 0.72);
        camera.position.copy(defaultCamPos);

        const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: "high-performance" });
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
        renderer.shadowMap.enabled = true;
        renderer.shadowMap.type = THREE.PCFSoftShadowMap;
        container.appendChild(renderer.domElement);

        // --- 燈光設定 ---
        const hemiLight = new THREE.HemisphereLight(0xffffff, 0x3f6212, 0.75);
        hemiLight.position.set(0, 50, 0);
        scene.add(hemiLight);

        const dirLight = new THREE.DirectionalLight(0xfffbeb, 1.15);
        dirLight.position.set(25, 45, 20);
        dirLight.castShadow = true;
        dirLight.shadow.mapSize.width = 2048;
        dirLight.shadow.mapSize.height = 2048;
        dirLight.shadow.camera.near = 0.5;
        dirLight.shadow.camera.far = 160;
        const d = 45;
        dirLight.shadow.camera.left = -d;
        dirLight.shadow.camera.right = d;
        dirLight.shadow.camera.top = d;
        dirLight.shadow.camera.bottom = -d;
        scene.add(dirLight);

        // --- 創建擬真草地與環境 ---
        function createGrassTexture() {
            const canvas = document.createElement('canvas');
            canvas.width = 512;
            canvas.height = 512;
            const ctx = canvas.getContext('2d');
            ctx.fillStyle = '#365314';
            ctx.fillRect(0, 0, 512, 512);
            for (let i = 0; i < 18000; i++) {
                ctx.fillStyle = Math.random() > 0.5 ? '#3f6212' : '#4d7c0f';
                ctx.fillRect(Math.random() * 512, Math.random() * 512, 2, 6);
            }
            const tex = new THREE.CanvasTexture(canvas);
            tex.wrapS = THREE.RepeatWrapping;
            tex.wrapT = THREE.RepeatWrapping;
            tex.repeat.set(45, 45);
            return tex;
        }

        const groundGeo = new THREE.PlaneGeometry(240, 240);
        const groundMat = new THREE.MeshStandardMaterial({
            map: createGrassTexture(),
            roughness: 0.9
        });
        const ground = new THREE.Mesh(groundGeo, groundMat);
        ground.rotation.x = -Math.PI / 2;
        ground.receiveShadow = true;
        scene.add(ground);

        // 射擊距離白線標記 (10m ~ 50m)
        const lineMat = new THREE.MeshBasicMaterial({ color: 0xffffff, transparent: true, opacity: 0.5 });
        [10, 20, 30, 40, 50].forEach(dist => {
            const lineGeo = new THREE.PlaneGeometry(14, 0.14);
            const line = new THREE.Mesh(lineGeo, lineMat);
            line.rotation.x = -Math.PI / 2;
            line.position.set(0, 0.01, -dist);
            scene.add(line);
        });

        // 遠景山脈與樹木裝飾
        function createEnvironmentProps() {
            const mountainMat = new THREE.MeshStandardMaterial({ color: 0x1e3a2f, roughness: 1 });
            for (let i = -5; i <= 5; i++) {
                const mGeo = new THREE.ConeGeometry(28 + Math.random() * 14, 30 + Math.random() * 18, 6);
                const m = new THREE.Mesh(mGeo, mountainMat);
                m.position.set(i * 34, 12, -135 - Math.random() * 25);
                scene.add(m);
            }
            const trunkMat = new THREE.MeshStandardMaterial({ color: 0x451a03 });
            const leafMat = new THREE.MeshStandardMaterial({ color: 0x14532d });
            for (let i = 0; i < 36; i++) {
                const tree = new THREE.Group();
                const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.3, 0.4, 2.5), trunkMat);
                trunk.position.y = 1.25;
                trunk.castShadow = true;
                const leaves = new THREE.Mesh(new THREE.ConeGeometry(2, 5.5, 7), leafMat);
                leaves.position.y = 4.5;
                leaves.castShadow = true;
                tree.add(trunk, leaves);
                const side = Math.random() > 0.5 ? 1 : -1;
                tree.position.set(side * (16 + Math.random() * 45), 0, -5 - Math.random() * 100);
                scene.add(tree);
            }
        }
        createEnvironmentProps();

        // --- 創建標準國際奧運箭靶 ---
        const targetGroup = new THREE.Group();
        const TARGET_RADIUS = 0.61; // 標準 122cm 靶面半徑
        const TARGET_CENTER_Y = 1.3;

        function createTargetFaceTexture() {
            const canvas = document.createElement('canvas');
            canvas.width = 1024;
            canvas.height = 1024;
            const ctx = canvas.getContext('2d');
            const cx = 512, cy = 512, maxR = 490;

            const rings = [
                { r: 1.0, color: '#ffffff', stroke: '#94a3b8' },
                { r: 0.9, color: '#ffffff', stroke: '#94a3b8' },
                { r: 0.8, color: '#1e293b', stroke: '#475569' },
                { r: 0.7, color: '#1e293b', stroke: '#475569' },
                { r: 0.6, color: '#0284c7', stroke: '#0369a1' },
                { r: 0.5, color: '#0284c7', stroke: '#0369a1' },
                { r: 0.4, color: '#dc2626', stroke: '#991b1b' },
                { r: 0.3, color: '#dc2626', stroke: '#991b1b' },
                { r: 0.2, color: '#facc15', stroke: '#ca8a04' },
                { r: 0.1, color: '#facc15', stroke: '#ca8a04' }
            ];

            rings.forEach(ring => {
                ctx.beginPath();
                ctx.arc(cx, cy, maxR * ring.r, 0, Math.PI * 2);
                ctx.fillStyle = ring.color;
                ctx.fill();
                ctx.lineWidth = 3;
                ctx.strokeStyle = ring.stroke;
                ctx.stroke();
            });

            // 內十環 X 標記
            ctx.beginPath();
            ctx.arc(cx, cy, maxR * 0.05, 0, Math.PI * 2);
            ctx.strokeStyle = '#ca8a04';
            ctx.lineWidth = 2;
            ctx.stroke();

            ctx.strokeStyle = '#713f12';
            ctx.lineWidth = 3;
            ctx.beginPath();
            ctx.moveTo(cx - 10, cy); ctx.lineTo(cx + 10, cy);
            ctx.moveTo(cx, cy - 10); ctx.lineTo(cx, cy + 10);
            ctx.stroke();

            return new THREE.CanvasTexture(canvas);
        }

        function buildTarget() {
            const standMat = new THREE.MeshStandardMaterial({ color: 0x78350f, roughness: 0.8 });
            const leg1 = new THREE.Mesh(new THREE.BoxGeometry(0.1, 2.2, 0.1), standMat);
            leg1.position.set(-0.45, 1.0, -0.2);
            leg1.rotation.z = -0.15;
            leg1.rotation.x = 0.15;
            leg1.castShadow = true;

            const leg2 = new THREE.Mesh(new THREE.BoxGeometry(0.1, 2.2, 0.1), standMat);
            leg2.position.set(0.45, 1.0, -0.2);
            leg2.rotation.z = 0.15;
            leg2.rotation.x = 0.15;
            leg2.castShadow = true;

            const legBack = new THREE.Mesh(new THREE.BoxGeometry(0.1, 2.2, 0.1), standMat);
            legBack.position.set(0, 1.0, -0.65);
            legBack.rotation.x = -0.35;
            legBack.castShadow = true;

            targetGroup.add(leg1, leg2, legBack);

            const strawGeo = new THREE.CylinderGeometry(TARGET_RADIUS + 0.06, TARGET_RADIUS + 0.06, 0.18, 32);
            const strawMat = new THREE.MeshStandardMaterial({ color: 0xd97706, roughness: 0.95 });
            const straw = new THREE.Mesh(strawGeo, strawMat);
            straw.rotation.x = Math.PI / 2;
            straw.position.set(0, TARGET_CENTER_Y, 0);
            straw.castShadow = true;
            straw.receiveShadow = true;
            targetGroup.add(straw);

            const faceGeo = new THREE.CircleGeometry(TARGET_RADIUS, 32);
            const faceMat = new THREE.MeshStandardMaterial({ map: createTargetFaceTexture(), roughness: 0.6 });
            const face = new THREE.Mesh(faceGeo, faceMat);
            face.position.set(0, TARGET_CENTER_Y, 0.095);
            face.receiveShadow = true;
            targetGroup.add(face);

            // 靶旁實體風向標
            const pole = new THREE.Mesh(new THREE.CylinderGeometry(0.02, 0.02, 2.4), new THREE.MeshStandardMaterial({ color: 0xe2e8f0 }));
            pole.position.set(1.25, 1.2, 0);
            targetGroup.add(pole);

            const flagGeo = new THREE.ConeGeometry(0.12, 0.65, 8);
            flagGeo.translate(0, 0.325, 0);
            flagGeo.rotateX(Math.PI / 2);
            const flagMat = new THREE.MeshStandardMaterial({ color: 0xef4444, side: THREE.DoubleSide });
            const windFlag = new THREE.Mesh(flagGeo, flagMat);
            windFlag.position.set(1.25, 2.3, 0);
            targetGroup.add(windFlag);
            targetGroup.userData.windFlag = windFlag;

            scene.add(targetGroup);
        }
        buildTarget();

        // --- 動態 3D 弓具系統 (支援反曲弓 / 複合弓與即時調色) ---
        const bowContainer = new THREE.Group();
        scene.add(bowContainer);

        let bowStringLine = null;
        let upperLimbMesh = null;
        let lowerLimbMesh = null;
        let upperCamMesh = null;
        let lowerCamMesh = null;
        let nockedArrowMesh = null;

        function buildBowModel() {
            // 清除舊模型
            while (bowContainer.children.length > 0) {
                bowContainer.remove(bowContainer.children[0]);
            }
            upperCamMesh = null;
            lowerCamMesh = null;

            const mainColor = new THREE.Color(gameState.bowColor);
            const riserMat = new THREE.MeshStandardMaterial({
                color: mainColor,
                roughness: 0.3,
                metalness: 0.65
            });
            const darkCarbonMat = new THREE.MeshStandardMaterial({
                color: 0x111827,
                roughness: 0.4,
                metalness: 0.3
            });
            const chromeMat = new THREE.MeshStandardMaterial({
                color: 0xe2e8f0,
                roughness: 0.2,
                metalness: 0.9
            });

            if (gameState.bowType === 'recurve') {
                // === 1. 奧運反曲弓 (Olympic Recurve Bow) ===
                const riserGeo = new THREE.CylinderGeometry(0.02, 0.025, 0.56, 12);
                const riser = new THREE.Mesh(riserGeo, riserMat);
                bowContainer.add(riser);

                // 平衡穩定桿 (塗裝同色末端配重)
                const stabGeo = new THREE.CylinderGeometry(0.01, 0.014, 0.65, 8);
                stabGeo.rotateX(Math.PI / 2);
                const stab = new THREE.Mesh(stabGeo, darkCarbonMat);
                stab.position.set(0, -0.05, -0.34);
                bowContainer.add(stab);

                const damper = new THREE.Mesh(new THREE.CylinderGeometry(0.02, 0.02, 0.06, 12), riserMat);
                damper.rotation.x = Math.PI / 2;
                damper.position.set(0, -0.05, -0.68);
                bowContainer.add(damper);

                // 反曲上下弓臂
                const upperCurve = new THREE.CatmullRomCurve3([
                    new THREE.Vector3(0, 0.26, 0),
                    new THREE.Vector3(0, 0.52, 0.09),
                    new THREE.Vector3(0, 0.76, 0.22)
                ]);
                upperLimbMesh = new THREE.Mesh(new THREE.TubeGeometry(upperCurve, 16, 0.015, 8, false), darkCarbonMat);
                bowContainer.add(upperLimbMesh);

                const lowerCurve = new THREE.CatmullRomCurve3([
                    new THREE.Vector3(0, -0.26, 0),
                    new THREE.Vector3(0, -0.52, 0.09),
                    new THREE.Vector3(0, -0.76, 0.22)
                ]);
                lowerLimbMesh = new THREE.Mesh(new THREE.TubeGeometry(lowerCurve, 16, 0.015, 8, false), darkCarbonMat);
                bowContainer.add(lowerLimbMesh);

                // 傳統針式瞄準器
                const sightPin = new THREE.Mesh(new THREE.CylinderGeometry(0.003, 0.003, 0.08), chromeMat);
                sightPin.rotation.z = Math.PI / 2;
                sightPin.position.set(0.04, 0.12, -0.05);
                bowContainer.add(sightPin);

                const sightDot = new THREE.Mesh(new THREE.SphereGeometry(0.005, 8, 8), new THREE.MeshBasicMaterial({ color: 0xef4444 }));
                sightDot.position.set(0.08, 0.12, -0.05);
                bowContainer.add(sightDot);

            } else {
                // === 2. 競技複合弓 (Target Compound Bow) ===
                // 雙橋式幾何弓把
                const riserMain = new THREE.Mesh(new THREE.BoxGeometry(0.032, 0.62, 0.045), riserMat);
                bowContainer.add(riserMain);

                // 減震橋架
                const bridge = new THREE.Mesh(new THREE.BoxGeometry(0.02, 0.45, 0.03), darkCarbonMat);
                bridge.position.set(0, 0, -0.045);
                bowContainer.add(bridge);

                // 短而強韌的平行弓臂
                const upperCurve = new THREE.CatmullRomCurve3([
                    new THREE.Vector3(0, 0.28, 0),
                    new THREE.Vector3(0, 0.44, 0.12),
                    new THREE.Vector3(0, 0.56, 0.24)
                ]);
                upperLimbMesh = new THREE.Mesh(new THREE.TubeGeometry(upperCurve, 12, 0.018, 8, false), darkCarbonMat);
                bowContainer.add(upperLimbMesh);

                const lowerCurve = new THREE.CatmullRomCurve3([
                    new THREE.Vector3(0, -0.28, 0),
                    new THREE.Vector3(0, -0.44, 0.12),
                    new THREE.Vector3(0, -0.56, 0.24)
                ]);
                lowerLimbMesh = new THREE.Mesh(new THREE.TubeGeometry(lowerCurve, 12, 0.018, 8, false), darkCarbonMat);
                bowContainer.add(lowerLimbMesh);

                // 上下偏心滑輪組 (Cams)
                const camGeo = new THREE.CylinderGeometry(0.065, 0.065, 0.016, 20);
                camGeo.rotateZ(Math.PI / 2);
                upperCamMesh = new THREE.Mesh(camGeo, riserMat);
                upperCamMesh.position.set(0, 0.56, 0.24);
                bowContainer.add(upperCamMesh);

                lowerCamMesh = new THREE.Mesh(camGeo, riserMat);
                lowerCamMesh.position.set(0, -0.56, 0.24);
                bowContainer.add(lowerCamMesh);

                // 副纜線 (Buss Cables)
                const cableMat = new THREE.LineBasicMaterial({ color: 0x94a3b8 });
                const cableGeo = new THREE.BufferGeometry().setFromPoints([
                    new THREE.Vector3(0.012, 0.56, 0.24),
                    new THREE.Vector3(0.012, -0.56, 0.24)
                ]);
                bowContainer.add(new THREE.Line(cableGeo, cableMat));

                // 光學圓筒瞄準鏡 (Scope)
                const scopeRing = new THREE.Mesh(new THREE.TorusGeometry(0.022, 0.004, 8, 20), riserMat);
                scopeRing.position.set(0.075, 0.11, -0.06);
                bowContainer.add(scopeRing);

                const scopeDot = new THREE.Mesh(new THREE.SphereGeometry(0.004, 8, 8), new THREE.MeshBasicMaterial({ color: 0xef4444 }));
                scopeDot.position.set(0.075, 0.11, -0.06);
                bowContainer.add(scopeDot);

                // 競技前平衡桿
                const stab = new THREE.Mesh(new THREE.CylinderGeometry(0.011, 0.014, 0.55, 8), darkCarbonMat);
                stab.rotation.x = Math.PI / 2;
                stab.position.set(0, -0.1, -0.29);
                bowContainer.add(stab);
            }

            // 弓弦
            const tipY = gameState.bowType === 'recurve' ? 0.76 : 0.56;
            const tipZ = gameState.bowType === 'recurve' ? 0.22 : 0.24;
            const stringMat = new THREE.LineBasicMaterial({ color: 0xf8fafc, linewidth: 2 });
            const stringGeo = new THREE.BufferGeometry().setFromPoints([
                new THREE.Vector3(0, tipY, tipZ),
                new THREE.Vector3(0, 0, tipZ),
                new THREE.Vector3(0, -tipY, tipZ)
            ]);
            bowStringLine = new THREE.Line(stringGeo, stringMat);
            bowContainer.add(bowStringLine);

            // 搭在弦上的箭矢 (使用玩家調色盤尾羽)
            nockedArrowMesh = createArrowMesh(gameState.bowColor);
            nockedArrowMesh.position.set(0.03, 0.04, -0.15);
            bowContainer.add(nockedArrowMesh);

            bowContainer.position.set(0.18, 1.44, 0.12);
        }

        // --- 箭矢 3D 模型生成 ---
        function createArrowMesh(fletchingHex = '#dc2626') {
            const arrow = new THREE.Group();

            // 碳纖維箭桿
            const shaftGeo = new THREE.CylinderGeometry(0.0042, 0.0042, 0.84, 8);
            shaftGeo.rotateX(Math.PI / 2);
            const shaftMat = new THREE.MeshStandardMaterial({ color: 0x0f172a, roughness: 0.35, metalness: 0.4 });
            const shaft = new THREE.Mesh(shaftGeo, shaftMat);
            arrow.add(shaft);

            // 鎢鋼靶箭頭
            const tipGeo = new THREE.ConeGeometry(0.006, 0.036, 8);
            tipGeo.rotateX(-Math.PI / 2);
            const tipMat = new THREE.MeshStandardMaterial({ color: 0xe2e8f0, metalness: 0.85, roughness: 0.2 });
            const tip = new THREE.Mesh(tipGeo, tipMat);
            tip.position.z = -0.435;
            arrow.add(tip);

            // 尾羽 (套用玩家調色盤顏色)
            const fletchGeo = new THREE.BoxGeometry(0.0015, 0.022, 0.085);
            const fletchMat = new THREE.MeshStandardMaterial({ color: fletchingHex, roughness: 0.6 });
            for (let i = 0; i < 3; i++) {
                const fletch = new THREE.Mesh(fletchGeo, fletchMat);
                const angle = (i * Math.PI * 2) / 3;
                fletch.position.set(Math.sin(angle) * 0.011, Math.cos(angle) * 0.011, 0.35);
                fletch.rotation.z = -angle;
                arrow.add(fletch);
            }

            // 亮光尾端方便觀察飛行軌跡
            const nock = new THREE.Mesh(
                new THREE.SphereGeometry(0.0055, 6, 6),
                new THREE.MeshBasicMaterial({ color: 0xfef08a })
            );
            nock.position.z = 0.42;
            arrow.add(nock);

            return arrow;
        }

        buildBowModel();

        // --- 賽局與環境更新 ---
        function setupMatchEnvironment() {
            // 清除上一局插在靶上的箭
            gameState.stuckArrows.forEach(a => scene.remove(a));
            gameState.stuckArrows = [];
            if (gameState.activeArrow) {
                scene.remove(gameState.activeArrow.mesh);
                gameState.activeArrow = null;
            }

            // 移動箭靶至玩家選擇的距離 (10m ~ 50m)
            const dist = gameState.selectedDistance;
            targetGroup.position.set(0, 0, -dist);

            // 生成微風 (光學瞄準器已校準落點，微風保留輕微挑戰感)
            gameState.windSpeed = +(Math.random() * 2.2).toFixed(1);
            gameState.windAngle = Math.random() * Math.PI * 2;

            // 讓靶心自動進入螢幕正中央視野
            const dz = -dist - camera.position.z;
            const dy = TARGET_CENTER_Y - camera.position.y;
            gameState.aimYaw = 0;
            gameState.aimPitch = Math.atan2(dy, -dz);

            buildBowModel();
            updateHUD();
        }

        // --- 光學直瞄「瞄哪射哪」彈道解算與發射 ---
        function fireArrow() {
            if (gameState.drawPower < 0.25) {
                resetAimState();
                return;
            }

            audio.playRelease();

            // 1. 取得準星紅點精確指向的世界目標點 (Raycasting)
            const raycaster = new THREE.Raycaster();
            raycaster.setFromCamera(new THREE.Vector2(0, 0), camera);

            // 目標平面為箭靶靶面所在 Z 平面
            const targetZ = -gameState.selectedDistance + 0.095;
            const targetPlane = new THREE.Plane(new THREE.Vector3(0, 0, 1), -targetZ);
            const aimWorldPoint = new THREE.Vector3();
            raycaster.ray.intersectPlane(targetPlane, aimWorldPoint);

            // 2. 箭矢發射起點 (相機前下方模擬眼睛與瞄準具連線)
            const startPos = camera.position.clone().add(new THREE.Vector3(0, -0.05, -0.4));

            // 3. 依據弓種與拉力計算真實箭速 (m/s)
            // 複合弓初速約 78 m/s，反曲弓約 62 m/s
            const baseSpeed = gameState.bowType === 'compound' ? 78 : 62;
            const speed = baseSpeed * (0.75 + 0.25 * gameState.drawPower);

            // 4. 精準彈道學歸零補償 (Ballistic Zeroing)
            // 計算重力下墜量並自動換算成所需的初始仰角速度，確保滿弓時「瞄哪射哪」
            const dx = aimWorldPoint.x - startPos.x;
            const dy = aimWorldPoint.y - startPos.y;
            const dz = aimWorldPoint.z - startPos.z;
            const horizontalDist = Math.hypot(dx, dz);
            const g = 9.81;

            // 飛行時間估算
            const flightTime = horizontalDist / speed;
            // 重力補償後的垂直初速：vy = (dy + 0.5 * g * t^2) / t
            const vy = (dy + 0.5 * g * flightTime * flightTime) / flightTime;

            // 輕微風偏影響 (若拉力不足則風偏稍大，滿弓則幾乎完全精準)
            const stabilityFactor = (1 - gameState.drawPower) * 0.6;
            const windDriftX = Math.sin(gameState.windAngle) * gameState.windSpeed * 0.035 * stabilityFactor;

            const vx = (dx / flightTime) - windDriftX;
            const vz = dz / flightTime;

            const velocity = new THREE.Vector3(vx, vy, vz);

            // 生成飛行中的 3D 箭矢
            const arrowMesh = createArrowMesh(gameState.bowColor);
            arrowMesh.position.copy(startPos);
            scene.add(arrowMesh);

            gameState.activeArrow = {
                mesh: arrowMesh,
                velocity: velocity,
                gravity: g,
                windForce: new THREE.Vector3(
                    Math.sin(gameState.windAngle) * gameState.windSpeed * 0.07 * stabilityFactor,
                    0,
                    0
                )
            };

            gameState.arrowsLeft--;
            nockedArrowMesh.visible = false;
            resetAimState();
            updateHUD();
        }

        function resetAimState() {
            gameState.isAiming = false;
            gameState.drawPower = 0;
            document.getElementById('crosshair-container').classList.add('hidden');
            document.getElementById('power-circle').style.strokeDashoffset = 283;
        }

        // --- 碰撞檢測與大會廣播計分 ---
        function checkArrowImpact(arrowObj) {
            const pos = arrowObj.mesh.position;
            const targetZ = -gameState.selectedDistance + 0.095;

            // 1. 檢查是否到達靶面 Z 平面
            if (pos.z <= targetZ) {
                const dx = pos.x - 0;
                const dy = pos.y - TARGET_CENTER_Y;
                const distFromCenter = Math.hypot(dx, dy);

                // 命中靶面半徑內 (含容錯 0.02m)
                if (distFromCenter <= TARGET_RADIUS + 0.02) {
                    pos.z = targetZ + 0.34;
                    arrowObj.mesh.position.copy(pos);
                    gameState.stuckArrows.push(arrowObj.mesh);
                    gameState.activeArrow = null;

                    const ringIndex = Math.floor((distFromCenter / TARGET_RADIUS) * 10);
                    const points = Math.max(1, 10 - ringIndex);

                    gameState.score += points;
                    audio.playHitTarget(points);

                    const shotNum = gameState.totalArrows - gameState.arrowsLeft;
                    let comment = '';
                    if (distFromCenter <= TARGET_RADIUS * 0.05) {
                        comment = '內十環 X！神乎其技！';
                    } else if (points === 10) {
                        comment = '10 分！正中紅心！';
                    } else if (points >= 8) {
                        comment = `${points} 分！非常精準！`;
                    } else if (points >= 5) {
                        comment = `${points} 分！穩健上靶！`;
                    } else {
                        comment = `${points} 分！擦邊上靶！`;
                    }

                    showHitFeedback(`+${points}`, `第 ${shotNum} 箭：${comment}`);
                    audio.announce(
                        `${gameState.playerName} 第 ${shotNum} 箭，${comment}`,
                        `第 ${shotNum} 箭，${points}分！`
                    );
                    advanceTurn();
                    return;
                }
            }

            // 2. 檢查是否落地或飛過頭
            if (pos.y <= 0.05 || pos.z < -gameState.selectedDistance - 15) {
                if (pos.y <= 0.05) pos.y = 0.05;
                gameState.stuckArrows.push(arrowObj.mesh);
                gameState.activeArrow = null;

                const shotNum = gameState.totalArrows - gameState.arrowsLeft;
                audio.playHitTarget(0);
                showHitFeedback('脫靶', `第 ${shotNum} 箭：0 分，偏離靶面！`);
                audio.announce(
                    `${gameState.playerName} 第 ${shotNum} 箭，脫靶，0 分！`,
                    `第 ${shotNum} 箭，脫靶，零分！`
                );
                advanceTurn();
            }
        }

        function advanceTurn() {
            updateHUD();
            setTimeout(() => {
                if (gameState.arrowsLeft > 0) {
                    nockedArrowMesh.visible = true;
                } else {
                    finishGame();
                }
            }, 1300);
        }

        function finishGame() {
            gameState.isPlaying = false;
            const bowLabel = gameState.bowType === 'compound' ? '複合弓' : '反曲弓';

            // 寫入排行榜並排序
            gameState.leaderboard.push({
                name: gameState.playerName,
                distance: gameState.selectedDistance,
                bowType: gameState.bowType,
                score: gameState.score,
                isCurrent: true
            });
            gameState.leaderboard.sort((a, b) => b.score - a.score || b.distance - a.distance);
            gameState.leaderboard = gameState.leaderboard.slice(0, 15);
            saveLeaderboard();

            // 大會總結廣播
            audio.announce(
                `比賽結束！恭喜選手 ${gameState.playerName} 在 ${gameState.selectedDistance} 公尺項目獲得總分 ${gameState.score} 分！`,
                `比賽結束！恭喜選手 ${gameState.playerName}，獲得總分 ${gameState.score} 分！`
            );

            // 顯示本局摘要與排行榜
            const summaryBox = document.getElementById('current-match-summary');
            summaryBox.classList.remove('hidden');
            document.getElementById('summary-player-info').textContent =
                `${gameState.playerName} · ${gameState.selectedDistance}m · ${bowLabel}`;
            document.getElementById('summary-score').textContent = `${gameState.score} 分`;

            renderLeaderboard();
            document.getElementById('leaderboard-modal').classList.remove('hidden');
        }

        function renderLeaderboard() {
            const listEl = document.getElementById('leaderboard-list');
            listEl.innerHTML = '';

            gameState.leaderboard.forEach((entry, idx) => {
                const rank = idx + 1;
                let rankBadge = `${rank}`;
                if (rank === 1) rankBadge = '🥇';
                else if (rank === 2) rankBadge = '🥈';
                else if (rank === 3) rankBadge = '🥉';

                const bowText = entry.bowType === 'compound' ? '複合弓' : '反曲弓';
                const row = document.createElement('div');
                row.className = `grid grid-cols-12 items-center py-2.5 px-3 ${
                    entry.isCurrent ? 'bg-amber-500/20 font-bold text-amber-200' : 'text-slate-200'
                }`;

                row.innerHTML = `
                    <div class="col-span-2 text-center font-black">${rankBadge}</div>
                    <div class="col-span-4 text-left truncate pr-1">${escapeHtml(entry.name)}</div>
                    <div class="col-span-4 text-center text-xs text-slate-400">${entry.distance}m · ${bowText}</div>
                    <div class="col-span-2 text-right font-black text-amber-400">${entry.score}</div>
                `;
                listEl.appendChild(row);
            });
        }

        function escapeHtml(str) {
            return String(str).replace(/[&<>"']/g, m => ({
                '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
            })[m]);
        }

        function showHitFeedback(mainText, subText) {
            const el = document.getElementById('hit-feedback');
            document.getElementById('hit-score-text').textContent = mainText;
            document.getElementById('hit-desc-text').textContent = subText;
            el.style.opacity = '1';
            el.style.transform = 'translate(-50%, -65%)';
            setTimeout(() => {
                el.style.opacity = '0';
                el.style.transform = 'translate(-50%, -50%)';
            }, 1800);
        }

        function updateHUD() {
            document.getElementById('player-hud-display').textContent = gameState.playerName || '神秘弓箭手';
            document.getElementById('score-display').textContent = gameState.score;
            document.getElementById('arrows-display').textContent = `${gameState.arrowsLeft} 箭`;
            document.getElementById('distance-display').textContent = `${gameState.selectedDistance}m`;
            document.getElementById('bow-type-display').textContent =
                gameState.bowType === 'compound' ? '複合弓' : '反曲弓';

            document.getElementById('wind-speed-display').textContent = `${gameState.windSpeed.toFixed(1)} m/s`;
            const deg = (gameState.windAngle * 180) / Math.PI;
            document.getElementById('wind-arrow').style.transform = `rotate(${deg}deg)`;
        }

        // --- 觸控與滑鼠瞄準互動 ---
        function onPointerDown(e) {
            if (!gameState.isPlaying || gameState.activeArrow || gameState.arrowsLeft <= 0) return;
            if (e.target.closest('button') || e.target.closest('input')) return;

            audio.init();
            gameState.isAiming = true;
            gameState.drawPower = 0;
            gameState.drawStartTime = performance.now();

            const clientX = e.touches ? e.touches[0].clientX : e.clientX;
            const clientY = e.touches ? e.touches[0].clientY : e.clientY;
            gameState.lastPointerX = clientX;
            gameState.lastPointerY = clientY;

            document.getElementById('crosshair-container').classList.remove('hidden');
            audio.playDraw();
        }

        function onPointerMove(e) {
            if (!gameState.isAiming) return;
            const clientX = e.touches ? e.touches[0].clientX : e.clientX;
            const clientY = e.touches ? e.touches[0].clientY : e.clientY;

            const deltaX = clientX - gameState.lastPointerX;
            const deltaY = clientY - gameState.lastPointerY;
            gameState.lastPointerX = clientX;
            gameState.lastPointerY = clientY;

            // 依據距離自動調整瞄準靈敏度，遠距離瞄準更細膩
            const distScale = 30 / Math.max(15, gameState.selectedDistance);
            const sensitivity = 0.0018 * distScale;

            gameState.aimYaw -= deltaX * sensitivity;
            gameState.aimPitch -= deltaY * sensitivity;

            gameState.aimYaw = Math.max(-0.45, Math.min(0.45, gameState.aimYaw));
            gameState.aimPitch = Math.max(-0.35, Math.min(0.45, gameState.aimPitch));
        }

        function onPointerUp() {
            if (!gameState.isAiming) return;
            fireArrow();
        }

        window.addEventListener('mousedown', onPointerDown);
        window.addEventListener('mousemove', onPointerMove);
        window.addEventListener('mouseup', onPointerUp);
        window.addEventListener('touchstart', onPointerDown, { passive: false });
        window.addEventListener('touchmove', onPointerMove, { passive: false });
        window.addEventListener('touchend', onPointerUp);

        // --- 賽前設定大廳 UI 互動 ---
        // 1. 距離按鈕切換
        document.querySelectorAll('#distance-selector button').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('#distance-selector button').forEach(b => b.classList.remove('active'));
                btn.classList.add('active');
                gameState.selectedDistance = parseInt(btn.dataset.dist, 10);
                setupMatchEnvironment();
            });
        });

        // 2. 弓具種類切換
        document.querySelectorAll('#bow-selector button').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('#bow-selector button').forEach(b => b.classList.remove('active'));
                btn.classList.add('active');
                gameState.bowType = btn.dataset.bow;
                buildBowModel();
                updateHUD();
            });
        });

        // 3. 調色盤預設色與自訂色彩選擇器
        const colorPicker = document.getElementById('bow-color-picker');
        document.querySelectorAll('#preset-colors button').forEach(btn => {
            btn.addEventListener('click', () => {
                const hex = btn.dataset.color;
                gameState.bowColor = hex;
                colorPicker.value = hex;
                buildBowModel();
            });
        });

        colorPicker.addEventListener('input', (e) => {
            gameState.bowColor = e.target.value;
            buildBowModel();
        });

        // 輸入暱稱時即時隱藏錯誤提示框
        const playerNameInput = document.getElementById('player-name-input');
        const nameErrorMsg = document.getElementById('name-error-msg');
        const nameErrorText = document.getElementById('name-error-text');

        playerNameInput.addEventListener('input', () => {
            nameErrorMsg.classList.add('hidden');
            playerNameInput.classList.remove('border-rose-500');
            playerNameInput.classList.add('border-amber-500/50');
        });

        // --- 遊戲流程控制 ---
        function startGame(isReplay = false) {
            audio.init();
            const rawName = playerNameInput.value.trim();

            // 1. 檢查是否未填寫暱稱
            if (!rawName) {
                nameErrorText.textContent = '請先輸入您的專屬選手暱稱喔！';
                nameErrorMsg.classList.remove('hidden');
                playerNameInput.classList.remove('border-amber-500/50');
                playerNameInput.classList.add('border-rose-500');
                playerNameInput.focus();
                return;
            }

            // 2. 檢查是否與排行榜上已有的名字重複 (忽略前後空白與大小寫差異)
            // 若是同一位玩家在結算畫面直接點「再射一局」，則允許沿用他剛才使用的名字
            const isDuplicate = gameState.leaderboard.some(
                entry => entry.name.trim().toLowerCase() === rawName.toLowerCase() && !(isReplay && entry.isCurrent)
            );

            if (isDuplicate) {
                nameErrorText.textContent = `已經有人輸入「${rawName}」這名字，請輸入別的！`;
                nameErrorMsg.classList.remove('hidden');
                playerNameInput.classList.remove('border-amber-500/50');
                playerNameInput.classList.add('border-rose-500');
                playerNameInput.focus();
                return;
            }

            // 清除上一局標記，確保新名字登錄獨立
            gameState.leaderboard.forEach(entry => delete entry.isCurrent);

            gameState.playerName = rawName;
            gameState.isPlaying = true;
            gameState.arrowsLeft = gameState.totalArrows;
            gameState.score = 0;

            document.getElementById('setup-modal').classList.add('hidden');
            document.getElementById('leaderboard-modal').classList.add('hidden');
            nockedArrowMesh.visible = true;

            setupMatchEnvironment();

            const bowLabel = gameState.bowType === 'compound' ? '競技複合弓' : '奧運反曲弓';
            audio.announce(
                `歡迎選手 ${gameState.playerName} 登場！挑戰距離 ${gameState.selectedDistance} 公尺，使用${bowLabel}，請開始射擊！`,
                `歡迎選手 ${gameState.playerName}，挑戰距離 ${gameState.selectedDistance} 公尺，請開始射擊！`
            );
        }

        document.getElementById('btn-start-game').addEventListener('click', () => startGame(false));
        document.getElementById('btn-play-again').addEventListener('click', () => startGame(true));

        // 支援在暱稱輸入框直接按 Enter 鍵開始遊戲
        playerNameInput.addEventListener('keydown', (e) => {
            if (e.key === 'Enter') {
                e.preventDefault();
                startGame(false);
            }
        });

        document.getElementById('btn-open-setup').addEventListener('click', () => {
            gameState.isPlaying = false;
            resetAimState();
            nameErrorMsg.classList.add('hidden');
            playerNameInput.classList.remove('border-rose-500');
            playerNameInput.classList.add('border-amber-500/50');
            document.getElementById('setup-modal').classList.remove('hidden');
        });

        document.getElementById('btn-back-setup').addEventListener('click', () => {
            document.getElementById('leaderboard-modal').classList.add('hidden');
            nameErrorMsg.classList.add('hidden');
            playerNameInput.classList.remove('border-rose-500');
            playerNameInput.classList.add('border-amber-500/50');
            document.getElementById('setup-modal').classList.remove('hidden');
        });

        document.getElementById('btn-view-leaderboard').addEventListener('click', () => {
            document.getElementById('current-match-summary').classList.add('hidden');
            renderLeaderboard();
            document.getElementById('leaderboard-modal').classList.remove('hidden');
        });

        document.getElementById('btn-sound').addEventListener('click', (e) => {
            gameState.soundEnabled = !gameState.soundEnabled;
            e.target.textContent = gameState.soundEnabled ? '🔊 廣播與音效: 開' : '🔇 廣播與音效: 關';
            if (!gameState.soundEnabled && 'speechSynthesis' in window) {
                window.speechSynthesis.cancel();
            }
        });

        // --- 視窗大小自適應 ---
        window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        });

        // --- 主動畫與物理更新迴圈 ---
        const clock = new THREE.Clock();

        function animate() {
            requestAnimationFrame(animate);
            const dt = Math.min(clock.getDelta(), 0.05);
            const elapsed = clock.getElapsedTime();

            // 1. 更新風向旗飄動
            if (targetGroup.userData.windFlag) {
                const flag = targetGroup.userData.windFlag;
                flag.rotation.y = -gameState.windAngle;
                flag.rotation.z = Math.sin(elapsed * (3 + gameState.windSpeed * 2)) * 0.12;
            }

            // 2. 更新拉弓力道與光學瞄準鏡縮放
            let shakeX = 0, shakeY = 0;
            const tipY = gameState.bowType === 'recurve' ? 0.76 : 0.56;
            const tipZ = gameState.bowType === 'recurve' ? 0.22 : 0.24;

            if (gameState.isAiming) {
                const holdDuration = (performance.now() - gameState.drawStartTime) / 1000;
                // 複合弓拉滿速度略快且省力
                const drawSpeed = gameState.bowType === 'compound' ? 1.5 : 1.25;
                gameState.drawPower = Math.min(1, holdDuration * drawSpeed);

                const circle = document.getElementById('power-circle');
                circle.style.strokeDashoffset = 283 - (283 * gameState.drawPower);

                // 複合弓滿弓省力 80%，幾乎不顫抖；反曲弓超過 3.2 秒會有輕微呼吸晃動
                const fatigueThreshold = gameState.bowType === 'compound' ? 5.0 : 3.2;
                const tremorAmp = gameState.bowType === 'compound' ? 0.0005 : 0.0018;
                if (holdDuration > fatigueThreshold) {
                    const fatigue = Math.min((holdDuration - fatigueThreshold) * tremorAmp, 0.008);
                    shakeX = Math.sin(elapsed * 22) * fatigue;
                    shakeY = Math.cos(elapsed * 26) * fatigue;
                }

                // 依據選擇的距離提供智慧光學變焦 (遠距離自動拉近視野)
                const maxZoomFov = Math.max(18, 36 - gameState.selectedDistance * 0.32);
                const targetFov = 45 - gameState.drawPower * (45 - maxZoomFov);
                camera.fov += (targetFov - camera.fov) * 0.14;
                camera.updateProjectionMatrix();

                // 更新弓弦拉開幾何與滑輪旋轉
                const pullZ = tipZ + gameState.drawPower * 0.42;
                const positions = bowStringLine.geometry.attributes.position.array;
                positions[3] = 0;
                positions[4] = 0;
                positions[5] = pullZ;
                bowStringLine.geometry.attributes.position.needsUpdate = true;

                if (upperCamMesh && lowerCamMesh) {
                    upperCamMesh.rotation.x = gameState.drawPower * 1.4;
                    lowerCamMesh.rotation.x = -gameState.drawPower * 1.4;
                }

                nockedArrowMesh.position.z = -0.15 + gameState.drawPower * 0.42;
            } else {
                camera.fov += (45 - camera.fov) * 0.12;
                camera.updateProjectionMatrix();

                const positions = bowStringLine.geometry.attributes.position.array;
                positions[3] = 0;
                positions[4] = 0;
                positions[5] = tipZ;
                bowStringLine.geometry.attributes.position.needsUpdate = true;

                if (upperCamMesh && lowerCamMesh) {
                    upperCamMesh.rotation.x *= 0.85;
                    lowerCamMesh.rotation.x *= 0.85;
                }

                nockedArrowMesh.position.z = -0.15;
            }

            // 3. 同步相機與手持弓箭朝向 (確保瞄準器對準螢幕正中央紅點)
            const euler = new THREE.Euler(gameState.aimPitch + shakeY, gameState.aimYaw + shakeX, 0, 'YXZ');
            camera.quaternion.setFromEuler(euler);

            const bowOffset = new THREE.Vector3(
                gameState.isAiming ? 0.08 : 0.19,
                gameState.isAiming ? -0.09 : -0.15,
                -0.55
            );
            bowOffset.applyQuaternion(camera.quaternion);
            bowContainer.position.copy(camera.position).add(bowOffset);
            bowContainer.quaternion.copy(camera.quaternion);

            // 4. 飛行中箭矢的拋物線運動與俯仰角更新
            if (gameState.activeArrow) {
                const arrow = gameState.activeArrow;
                arrow.velocity.y -= arrow.gravity * dt;
                arrow.velocity.x += arrow.windForce.x * dt;

                arrow.mesh.position.addScaledVector(arrow.velocity, dt);

                const lookTarget = arrow.mesh.position.clone().add(arrow.velocity);A
                arrow.mesh.lookAt(lookTarget);
                arrow.mesh.rotateY(Math.PI);

                checkArrowImpact(arrow);
            }

            renderer.render(scene, camera);
        }

        // 啟動遊戲與載入資料
        window.onload = function () {
            loadLeaderboard();
            setupMatchEnvironment();
            animate();
        };
    </script>
</body>
</html>
