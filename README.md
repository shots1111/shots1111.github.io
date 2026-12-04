<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Neon Labyrinth 3D</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body, html {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            background-color: #000;
            font-family: 'Inter', sans-serif;
            user-select: none;
        }

        #game-container {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 1;
        }

        #ui-layer {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 10;
            pointer-events: none; /* Let clicks pass through to canvas when playing */
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .interactive-ui {
            pointer-events: auto; /* Re-enable pointer events for menus */
        }

        #crosshair {
            position: absolute;
            top: 50%;
            left: 50%;
            width: 20px;
            height: 20px;
            transform: translate(-50%, -50%);
            pointer-events: none;
            display: none;
        }

        #crosshair::before, #crosshair::after {
            content: '';
            position: absolute;
            background: rgba(0, 255, 255, 0.8);
            box-shadow: 0 0 5px cyan;
        }
        
        #crosshair::before { top: 9px; left: 0; width: 20px; height: 2px; }
        #crosshair::after { top: 0; left: 9px; width: 2px; height: 20px; }

        .glass-panel {
            background: rgba(10, 10, 20, 0.8);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(0, 255, 255, 0.3);
            box-shadow: 0 0 20px rgba(0, 255, 255, 0.1);
        }

        .neon-text {
            text-shadow: 0 0 5px currentColor, 0 0 10px currentColor;
        }

        .neon-btn {
            transition: all 0.3s ease;
            box-shadow: 0 0 10px rgba(0, 255, 255, 0.2);
        }
        .neon-btn:hover {
            box-shadow: 0 0 20px rgba(0, 255, 255, 0.6), inset 0 0 10px rgba(0,255,255,0.4);
            transform: translateY(-2px);
        }

        /* Damage overlay effect */
        #damage-overlay {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background: radial-gradient(circle, transparent 50%, rgba(255, 0, 0, 0.4) 100%);
            opacity: 0;
            transition: opacity 0.1s;
            pointer-events: none;
            z-index: 5;
        }
    </style>
</head>
<body class="text-white">

    <!-- WebGL Canvas Container -->
    <div id="game-container"></div>
    <div id="damage-overlay"></div>

    <!-- UI Overlay Layer -->
    <div id="ui-layer">
        
        <!-- Crosshair -->
        <div id="crosshair"></div>

        <!-- HUD (Heads Up Display) -->
        <div id="hud" class="w-full p-6 flex justify-between items-start hidden">
            <div class="flex flex-col gap-2 pointer-events-auto">
                <div class="flex items-center gap-3 glass-panel px-4 py-2 rounded-lg">
                    <span class="text-cyan-400 font-bold tracking-widest text-sm">HEALTH</span>
                    <div class="w-32 md:w-48 h-3 bg-gray-800 rounded-full overflow-hidden border border-cyan-900">
                        <div id="health-bar" class="h-full bg-cyan-400 w-full transition-all duration-200 shadow-[0_0_10px_cyan]"></div>
                    </div>
                    <span id="health-text" class="text-cyan-400 font-mono">100</span>
                </div>
                <div class="flex justify-between items-center gap-2">
                    <div class="glass-panel px-4 py-2 rounded-lg text-yellow-400 font-bold neon-text w-max">
                        CORES: <span id="score-text">0 / 5</span>
                    </div>
                    <!-- Mobile Pause Button -->
                    <button id="btn-pause-mobile" class="md:hidden glass-panel px-4 py-2 rounded-lg text-cyan-400 font-bold border border-cyan-500 active:bg-cyan-900">|| PAUSE</button>
                </div>
            </div>
            
            <div class="glass-panel px-4 py-2 rounded-lg text-right hidden md:block">
                <div class="text-xs text-gray-400 mb-1">CONTROLS</div>
                <div class="text-sm font-mono text-cyan-200">WASD - Move</div>
                <div class="text-sm font-mono text-cyan-200">SPACE - Jump</div>
                <div class="text-sm font-mono text-cyan-200">CLICK - Shoot</div>
            </div>
        </div>

        <!-- Main Menu Screen -->
        <div id="main-menu" class="absolute inset-0 flex items-center justify-center interactive-ui bg-black/60 backdrop-blur-sm z-50">
            <div class="glass-panel p-10 rounded-2xl flex flex-col items-center max-w-md w-full text-center">
                <h1 class="text-5xl font-black text-cyan-400 neon-text mb-2 tracking-tighter">NEON<br>LABYRINTH</h1>
                <p class="text-cyan-100/70 mb-8 mt-2 text-sm">Retrieve the 5 glowing data cores and survive the sentinel drones.</p>
                
                <button id="btn-start" class="neon-btn w-full py-4 rounded-xl border border-cyan-400 text-cyan-400 font-bold text-lg uppercase tracking-widest bg-cyan-950/30 hover:bg-cyan-900/50 hover:text-white">
                    Initialize Link
                </button>

                <!-- Removed the 'hidden' class so it always appears -->
                <button id="btn-install" class="neon-btn w-full mt-4 py-3 rounded-xl border border-pink-400 text-pink-400 font-bold text-sm uppercase tracking-widest bg-pink-950/30 hover:bg-pink-900/50 hover:text-white transition-opacity duration-500">
                    Install as App
                </button>
            </div>
        </div>

        <!-- Status / Pause Screen -->
        <div id="status-screen" class="absolute inset-0 flex items-center justify-center interactive-ui bg-black/80 backdrop-blur-md z-40 hidden">
            <div class="glass-panel p-10 rounded-2xl flex flex-col items-center max-w-md w-full text-center">
                <h1 id="status-title" class="text-5xl font-black text-cyan-400 neon-text mb-4 tracking-tighter">SYSTEM PAUSED</h1>
                <p id="status-desc" class="text-cyan-100/70 mb-8 mt-2 text-sm">Press Reboot to resume connection.</p>
                
                <button id="btn-restart" class="neon-btn w-full py-4 rounded-xl border border-cyan-400 text-cyan-400 font-bold text-lg uppercase tracking-widest bg-cyan-950/30 hover:bg-cyan-900/50 hover:text-white">
                    Reboot System
                </button>
            </div>
        </div>

        <!-- Mobile/Touch Controls -->
        <div id="mobile-controls" class="absolute bottom-8 left-0 w-full px-4 sm:px-8 flex justify-between items-end z-20 pointer-events-none hidden interactive-ui">
            <!-- D-Pad -->
            <div class="grid grid-cols-3 gap-2 pointer-events-auto">
                <div></div>
                <button id="btn-up" class="w-14 h-14 glass-panel rounded-lg text-cyan-400 font-bold bg-cyan-950/40 active:bg-cyan-400 active:text-black touch-none">W</button>
                <div></div>
                <button id="btn-left" class="w-14 h-14 glass-panel rounded-lg text-cyan-400 font-bold bg-cyan-950/40 active:bg-cyan-400 active:text-black touch-none">A</button>
                <button id="btn-down" class="w-14 h-14 glass-panel rounded-lg text-cyan-400 font-bold bg-cyan-950/40 active:bg-cyan-400 active:text-black touch-none">S</button>
                <button id="btn-right" class="w-14 h-14 glass-panel rounded-lg text-cyan-400 font-bold bg-cyan-950/40 active:bg-cyan-400 active:text-black touch-none">D</button>
            </div>
            <!-- Actions -->
            <div class="flex gap-4 pointer-events-auto">
                <button id="btn-jump" class="w-14 h-14 glass-panel rounded-full text-cyan-400 font-bold bg-cyan-950/40 active:bg-cyan-400 active:text-black touch-none">JMP</button>
                <button id="btn-shoot" class="w-16 h-16 glass-panel rounded-full text-red-400 font-bold border-red-400 active:bg-red-500 active:text-white border-2 bg-red-950/40 touch-none">FIRE</button>
            </div>
        </div>
        
    </div>

    <!-- Load Three.js from CDN -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    
    <script>
        // --- GAME CONFIGURATION & STATE ---
        const CONFIG = {
            gravity: 25,
            playerSpeed: 40,
            jumpForce: 15,
            mouseSensitivity: 0.002,
            wallSize: 10,
            playerHeight: 4,
            playerRadius: 1.5,
            maxHealth: 100,
            totalCores: 5
        };

        const STATE = {
            isRunning: false,
            health: CONFIG.maxHealth,
            cores: 0,
            velocity: new THREE.Vector3(),
            direction: new THREE.Vector3(),
            moveForward: false,
            moveBackward: false,
            moveLeft: false,
            moveRight: false,
            canJump: false,
            yaw: 0,
            pitch: 0,
            lastTime: performance.now()
        };

        // --- GLOBAL THREE.JS VARIABLES ---
        let scene, camera, renderer;
        let worldGroup, entitiesGroup;
        let projectiles = [];
        let enemies = [];
        let collectibles = [];
        let particles = [];
        let mapData = []; // To store collision data

        // DOM Elements
        const uiMainMenu = document.getElementById('main-menu');
        const uiStatusScreen = document.getElementById('status-screen');
        const uiHud = document.getElementById('hud');
        const uiCrosshair = document.getElementById('crosshair');
        const healthBar = document.getElementById('health-bar');
        const healthText = document.getElementById('health-text');
        const scoreText = document.getElementById('score-text');
        const statusTitle = document.getElementById('status-title');
        const statusDesc = document.getElementById('status-desc');
        const btnRestart = document.getElementById('btn-restart');
        const btnInstall = document.getElementById('btn-install');
        const damageOverlay = document.getElementById('damage-overlay');

        // --- PWA SETUP (Single File App Installation) ---
        let deferredPrompt;

        function initPWA() {
            // 1. Dynamically Create Web App Manifest
            // Create a simple SVG icon for the app
            const iconSvg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><rect width="100" height="100" fill="#020205"/><rect x="25" y="25" width="50" height="50" fill="none" stroke="#00ffff" stroke-width="5"/><circle cx="50" cy="50" r="10" fill="#ffaa00"/></svg>`;
            const iconBase64 = 'data:image/svg+xml;base64,' + btoa(iconSvg);
            
            const manifest = {
                name: "Neon Labyrinth 3D",
                short_name: "NeonLab",
                start_url: window.location.href.split('?')[0], // Clean URL
                display: "standalone",
                background_color: "#020205",
                theme_color: "#00ffff",
                icons: [{ src: iconBase64, sizes: "192x192", type: "image/svg+xml" }]
            };
            
            // Inject manifest into the DOM
            const manifestBlob = new Blob([JSON.stringify(manifest)], { type: 'application/manifest+json' });
            const manifestUrl = URL.createObjectURL(manifestBlob);
            const link = document.createElement('link');
            link.rel = 'manifest';
            link.href = manifestUrl;
            document.head.appendChild(link);

            // 2. Register an in-memory Service Worker (required for PWA installability)
            if ('serviceWorker' in navigator) {
                const swCode = `
                    self.addEventListener('install', e => self.skipWaiting());
                    self.addEventListener('activate', e => self.clients.claim());
                    self.addEventListener('fetch', e => {
                        // Pass-through fetch. Caching logic would go here for offline support.
                        e.respondWith(fetch(e.request).catch(() => new Response("Network error.")));
                    });
                `;
                const swBlob = new Blob([swCode], { type: 'application/javascript' });
                const swUrl = URL.createObjectURL(swBlob);
                
                navigator.serviceWorker.register(swUrl).catch(err => console.log('SW Reg failed:', err));
            }

            // 3. Listen for the browser's install prompt event
            window.addEventListener('beforeinstallprompt', (e) => {
                e.preventDefault(); // Prevent default browser prompt
                deferredPrompt = e;
            });

            // Handle install button click
            btnInstall.addEventListener('click', async () => {
                // Check if user is opening from a local downloaded file
                if (window.location.protocol === 'file:') {
                    alert("INSTALL BLOCKED: Chrome does not allow installing apps directly from downloaded files (file://). The game must be hosted on a secure website (https://) to be installed.\n\nYou can still play the game right here by clicking 'INITIALIZE LINK'!");
                    return;
                }

                if (deferredPrompt) {
                    deferredPrompt.prompt();
                    const { outcome } = await deferredPrompt.userChoice;
                    if (outcome === 'accepted') {
                        btnInstall.style.display = 'none';
                    }
                    deferredPrompt = null;
                } else {
                    alert("App installation is either already complete or not supported in this browser window. Look for the install icon in your URL address bar instead!");
                }
            });
        }

        // --- MAP DEFINITION ---
        // 1 = Wall, 0 = Empty floor, C = Core, E = Enemy
        const levelMap = [
            "11111111111111111111",
            "10001000C00010000001",
            "10101011111010111101",
            "101000000010001C0101",
            "10111111101111100101",
            "1000000E100000000101",
            "11111110101111111101",
            "1C000010101000000001",
            "10111010101011111111",
            "101E100010001C000E01",
            "10101111111110111101",
            "10000000000000000001",
            "11111111111111111111"
        ];
        const MAP_WIDTH = levelMap[0].length;
        const MAP_HEIGHT = levelMap.length;

        // --- INITIALIZATION ---
        function initEngine() {
            // 1. Setup Scene
            scene = new THREE.Scene();
            scene.background = new THREE.Color(0x020205);
            scene.fog = new THREE.FogExp2(0x020205, 0.02); // Add mysterious fog

            // 2. Setup Camera
            camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
            // Camera acts as the player head
            
            // 3. Setup Renderer
            renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: "high-performance" });
            renderer.setSize(window.innerWidth, window.innerHeight);
            renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
            renderer.shadowMap.enabled = true;
            renderer.shadowMap.type = THREE.PCFSoftShadowMap;
            document.getElementById('game-container').appendChild(renderer.domElement);

            // 4. Groups for organization
            worldGroup = new THREE.Group();
            entitiesGroup = new THREE.Group();
            scene.add(worldGroup);
            scene.add(entitiesGroup);

            // 5. Lighting
            const ambientLight = new THREE.AmbientLight(0x101020, 0.5);
            scene.add(ambientLight);

            const dirLight = new THREE.DirectionalLight(0x203050, 0.8);
            dirLight.position.set(50, 100, 50);
            dirLight.castShadow = true;
            dirLight.shadow.mapSize.width = 2048;
            dirLight.shadow.mapSize.height = 2048;
            dirLight.shadow.camera.near = 0.5;
            dirLight.shadow.camera.far = 300;
            const d = 100;
            dirLight.shadow.camera.left = -d;
            dirLight.shadow.camera.right = d;
            dirLight.shadow.camera.top = d;
            dirLight.shadow.camera.bottom = -d;
            scene.add(dirLight);

            // Event Listeners for window resize
            window.addEventListener('resize', onWindowResize, false);
        }

        // --- MATERIALS & TEXTURES ---
        function createGridTexture() {
            const canvas = document.createElement('canvas');
            canvas.width = 256;
            canvas.height = 256;
            const ctx = canvas.getContext('2d');
            
            ctx.fillStyle = '#050508';
            ctx.fillRect(0, 0, 256, 256);
            
            ctx.strokeStyle = '#00ffff';
            ctx.lineWidth = 2;
            ctx.globalAlpha = 0.3;
            
            ctx.beginPath();
            ctx.moveTo(0, 0); ctx.lineTo(256, 0);
            ctx.moveTo(0, 0); ctx.lineTo(0, 256);
            ctx.stroke();

            const tex = new THREE.CanvasTexture(canvas);
            tex.wrapS = THREE.RepeatWrapping;
            tex.wrapT = THREE.RepeatWrapping;
            return tex;
        }

        const materials = {
            floor: new THREE.MeshStandardMaterial({ 
                color: 0x111111, 
                roughness: 0.1, 
                metalness: 0.8,
                map: createGridTexture()
            }),
            wallBase: new THREE.MeshStandardMaterial({ color: 0x0a0a0a, roughness: 0.7, metalness: 0.3 }),
            wallEdge: new THREE.LineBasicMaterial({ color: 0x00ffff, transparent: true, opacity: 0.5 }),
            core: new THREE.MeshStandardMaterial({ color: 0xffaa00, emissive: 0xff6600, emissiveIntensity: 0.5, metalness: 1, roughness: 0.2 }),
            enemy: new THREE.MeshStandardMaterial({ color: 0xff0000, emissive: 0xaa0000, emissiveIntensity: 0.8 }),
            bulletPlayer: new THREE.MeshBasicMaterial({ color: 0x00ffff }),
            bulletEnemy: new THREE.MeshBasicMaterial({ color: 0xff0055 })
        };

        // --- LEVEL GENERATION ---
        function buildLevel() {
            // Clear existing
            while(worldGroup.children.length > 0){ 
                worldGroup.remove(worldGroup.children[0]); 
            }
            while(entitiesGroup.children.length > 0){ 
                entitiesGroup.remove(entitiesGroup.children[0]); 
            }
            enemies = [];
            collectibles = [];
            projectiles = [];
            particles = [];
            mapData = [];

            const wSize = CONFIG.wallSize;
            
            // Build Floor
            const floorGeo = new THREE.PlaneGeometry(MAP_WIDTH * wSize, MAP_HEIGHT * wSize);
            materials.floor.map.repeat.set(MAP_WIDTH, MAP_HEIGHT);
            const floor = new THREE.Mesh(floorGeo, materials.floor);
            floor.rotation.x = -Math.PI / 2;
            floor.receiveShadow = true;
            worldGroup.add(floor);

            // Parse Map
            const wallGeo = new THREE.BoxGeometry(wSize, wSize * 2, wSize);
            const edgesGeo = new THREE.EdgesGeometry(wallGeo);
            
            // Instanced mesh could be used here for performance, but for single file simplicity
            // and allowing distinct hitboxes, we use standard meshes but merge visually if possible.
            // Actually, individual meshes are fine for this scale.

            for (let z = 0; z < MAP_HEIGHT; z++) {
                mapData[z] = [];
                for (let x = 0; x < MAP_WIDTH; x++) {
                    const cell = levelMap[z][x];
                    mapData[z][x] = (cell === '1') ? 1 : 0; // Collision matrix

                    const posX = (x - MAP_WIDTH/2 + 0.5) * wSize;
                    const posZ = (z - MAP_HEIGHT/2 + 0.5) * wSize;

                    if (cell === '1') {
                        // Create Wall block
                        const wall = new THREE.Mesh(wallGeo, materials.wallBase);
                        wall.position.set(posX, wSize, posZ);
                        wall.castShadow = true;
                        wall.receiveShadow = true;
                        worldGroup.add(wall);

                        // Add neon edge
                        const edges = new THREE.LineSegments(edgesGeo, materials.wallEdge);
                        wall.add(edges);
                    } else if (cell === 'C') {
                        createCollectible(posX, posZ);
                    } else if (cell === 'E') {
                        createEnemy(posX, posZ);
                    }

                    // Place player at the first empty spot found if not set
                    if (cell === '0' && camera.position.y === 0) { // arbitrary uninitialized check
                        camera.position.set(posX, CONFIG.playerHeight, posZ);
                    }
                }
            }
            
            // Force player to specific start if needed, but let's find a guaranteed spot
            resetPlayerPosition();
        }

        // --- ENTITY CREATION ---
        function createCollectible(x, z) {
            const geo = new THREE.OctahedronGeometry(1.5, 0);
            const mesh = new THREE.Mesh(geo, materials.core);
            mesh.position.set(x, 3, z);
            mesh.castShadow = true;
            
            // Add point light to core
            const light = new THREE.PointLight(0xffaa00, 1, 15);
            mesh.add(light);

            entitiesGroup.add(mesh);
            collectibles.push({ mesh: mesh, active: true, startY: 3, time: Math.random() * 100 });
        }

        function createEnemy(x, z) {
            const geo = new THREE.BoxGeometry(3, 3, 3);
            const mesh = new THREE.Mesh(geo, materials.enemy);
            mesh.position.set(x, 4, z);
            mesh.castShadow = true;
            
            // Add eye/light indicator
            const eyeLight = new THREE.PointLight(0xff0000, 1.5, 20);
            mesh.add(eyeLight);

            entitiesGroup.add(mesh);
            enemies.push({ 
                mesh: mesh, 
                health: 30, 
                active: true,
                state: 'patrol', // patrol, chase, attack
                lastFire: 0,
                basePos: new THREE.Vector3(x, 4, z),
                patrolAngle: Math.random() * Math.PI * 2
            });
        }

        function spawnExplosion(pos, color) {
            const particleCount = 15;
            const geo = new THREE.BoxGeometry(0.5, 0.5, 0.5);
            const mat = new THREE.MeshBasicMaterial({ color: color });
            
            for(let i=0; i<particleCount; i++) {
                const mesh = new THREE.Mesh(geo, mat);
                mesh.position.copy(pos);
                
                // Random velocity
                const vel = new THREE.Vector3(
                    (Math.random() - 0.5) * 20,
                    (Math.random() - 0.5) * 20 + 10,
                    (Math.random() - 0.5) * 20
                );
                
                entitiesGroup.add(mesh);
                particles.push({ mesh: mesh, vel: vel, life: 1.0 });
            }
        }

        // --- INPUT & CONTROLS ---
        function setupControls() {
            const isTouch = ('ontouchstart' in window) || (navigator.maxTouchPoints > 0);

            // Show mobile controls on touch devices
            if (isTouch) {
                document.getElementById('mobile-controls').classList.remove('hidden');
                
                // Touch Drag for camera (Look around)
                let touchStartX, touchStartY;
                const gameContainer = document.getElementById('game-container');
                
                gameContainer.addEventListener('touchstart', (e) => {
                    if(!STATE.isRunning) return;
                    touchStartX = e.touches[0].pageX;
                    touchStartY = e.touches[0].pageY;
                }, {passive: false});

                gameContainer.addEventListener('touchmove', (e) => {
                    if (!STATE.isRunning) return;
                    e.preventDefault(); // Prevent scrolling
                    const dx = e.touches[0].pageX - touchStartX;
                    const dy = e.touches[0].pageY - touchStartY;
                    touchStartX = e.touches[0].pageX;
                    touchStartY = e.touches[0].pageY;
                    
                    STATE.yaw -= dx * 0.005;
                    STATE.pitch -= dy * 0.005;
                    STATE.pitch = Math.max(-Math.PI/2 + 0.1, Math.min(Math.PI/2 - 0.1, STATE.pitch));
                    camera.rotation.set(STATE.pitch, STATE.yaw, 0, 'YXZ');
                }, {passive: false});

                // Virtual Buttons Logic
                const bindTouch = (id, stateKey, isAction = false) => {
                    const btn = document.getElementById(id);
                    btn.addEventListener('touchstart', (e) => {
                        e.preventDefault();
                        if (isAction && stateKey === 'canJump' && STATE.canJump) {
                            STATE.velocity.y += CONFIG.jumpForce;
                            STATE.canJump = false;
                        } else if (isAction && stateKey === 'shoot') {
                            playerShoot();
                        } else {
                            STATE[stateKey] = true;
                        }
                    }, {passive: false});
                    btn.addEventListener('touchend', (e) => {
                        e.preventDefault();
                        if (!isAction) STATE[stateKey] = false;
                    }, {passive: false});
                };

                bindTouch('btn-up', 'moveForward');
                bindTouch('btn-down', 'moveBackward');
                bindTouch('btn-left', 'moveLeft');
                bindTouch('btn-right', 'moveRight');
                bindTouch('btn-jump', 'canJump', true);
                bindTouch('btn-shoot', 'shoot', true);

                document.getElementById('btn-pause-mobile').addEventListener('touchstart', (e) => {
                    e.preventDefault();
                    pauseGame();
                });
            }

            // Pointer Lock Setup
            document.getElementById('btn-start').addEventListener('click', () => {
                if (!isTouch) document.body.requestPointerLock();
                else {
                    if (!STATE.isRunning && STATE.health > 0) startGame();
                    else if (STATE.health <= 0) { resetGame(); startGame(); }
                }
            });
            btnRestart.addEventListener('click', () => {
                if (!isTouch) document.body.requestPointerLock();
                else {
                    if (STATE.health <= 0) { resetGame(); startGame(); }
                    else startGame();
                }
            });

            document.addEventListener('pointerlockchange', () => {
                if (document.pointerLockElement === document.body) {
                    // Lock engaged -> Start/Resume Game
                    if (!STATE.isRunning && STATE.health > 0) {
                        startGame();
                    } else if (STATE.health <= 0) {
                        resetGame();
                        startGame();
                    }
                } else {
                    // Lock released -> Pause Game
                    if(!isTouch) pauseGame();
                }
            });

            // Keyboard Setup
            document.addEventListener('keydown', (e) => {
                if(!STATE.isRunning) return;
                switch(e.code) {
                    case 'KeyW': STATE.moveForward = true; break;
                    case 'KeyA': STATE.moveLeft = true; break;
                    case 'KeyS': STATE.moveBackward = true; break;
                    case 'KeyD': STATE.moveRight = true; break;
                    case 'Space': 
                        if (STATE.canJump) {
                            STATE.velocity.y += CONFIG.jumpForce;
                            STATE.canJump = false;
                        }
                        break;
                }
            });

            document.addEventListener('keyup', (e) => {
                switch(e.code) {
                    case 'KeyW': STATE.moveForward = false; break;
                    case 'KeyA': STATE.moveLeft = false; break;
                    case 'KeyS': STATE.moveBackward = false; break;
                    case 'KeyD': STATE.moveRight = false; break;
                }
            });

            // Mouse Look Setup (Custom FPS Camera rotation)
            document.addEventListener('mousemove', (e) => {
                if (!STATE.isRunning || document.pointerLockElement !== document.body) return;
                
                STATE.yaw -= e.movementX * CONFIG.mouseSensitivity;
                STATE.pitch -= e.movementY * CONFIG.mouseSensitivity;
                
                // Clamp pitch to avoid looking backwards through legs
                STATE.pitch = Math.max(-Math.PI/2 + 0.1, Math.min(Math.PI/2 - 0.1, STATE.pitch));
                
                // Apply rotation to camera.
                // Camera rotation order is important: YXZ
                camera.rotation.set(STATE.pitch, STATE.yaw, 0, 'YXZ');
            });

            // Shooting
            document.addEventListener('mousedown', (e) => {
                if (!STATE.isRunning || e.button !== 0) return;
                playerShoot();
            });
        }

        // --- PHYSICS & COLLISION ---
        function checkCollision(pos) {
            const wSize = CONFIG.wallSize;
            const r = CONFIG.playerRadius;
            
            // Grid coordinates
            const gridX = Math.floor((pos.x + (MAP_WIDTH * wSize) / 2) / wSize);
            const gridZ = Math.floor((pos.z + (MAP_HEIGHT * wSize) / 2) / wSize);

            // Check surrounding cells
            for (let z = -1; z <= 1; z++) {
                for (let x = -1; x <= 1; x++) {
                    const cx = gridX + x;
                    const cz = gridZ + z;
                    
                    if (cz >= 0 && cz < MAP_HEIGHT && cx >= 0 && cx < MAP_WIDTH) {
                        if (mapData[cz][cx] === 1) {
                            // Wall AABB center
                            const wx = (cx - MAP_WIDTH/2 + 0.5) * wSize;
                            const wz = (cz - MAP_HEIGHT/2 + 0.5) * wSize;
                            
                            // AABB half sizes
                            const halfW = wSize / 2;
                            
                            // Find closest point on AABB to player
                            const closestX = Math.max(wx - halfW, Math.min(pos.x, wx + halfW));
                            const closestZ = Math.max(wz - halfW, Math.min(pos.z, wz + halfW));
                            
                            // Distance between closest point and player center
                            const dx = pos.x - closestX;
                            const dz = pos.z - closestZ;
                            const distSq = dx * dx + dz * dz;
                            
                            if (distSq < r * r && distSq > 0) {
                                // Collision resolution
                                const dist = Math.sqrt(distSq);
                                const overlap = r - dist;
                                
                                // Push out
                                const nx = dx / dist;
                                const nz = dz / dist;
                                
                                pos.x += nx * overlap;
                                pos.z += nz * overlap;
                            }
                        }
                    }
                }
            }
            return pos;
        }

        // --- COMBAT SYSTEM ---
        function playerShoot() {
            const geo = new THREE.SphereGeometry(0.3, 8, 8);
            const mesh = new THREE.Mesh(geo, materials.bulletPlayer);
            
            // Start at camera position
            mesh.position.copy(camera.position);
            
            // Offset slightly forward and down to look like it comes from a gun
            const dir = new THREE.Vector3(0, 0, -1).applyQuaternion(camera.quaternion).normalize();
            mesh.position.addScaledVector(dir, 2);
            mesh.position.y -= 0.5;

            // Add light to bullet
            const light = new THREE.PointLight(0x00ffff, 1, 10);
            mesh.add(light);

            entitiesGroup.add(mesh);
            
            projectiles.push({
                mesh: mesh,
                velocity: dir.multiplyScalar(100), // Speed
                isEnemy: false,
                life: 2.0 // Seconds
            });

            // Recoil effect (visual only)
            camera.rotation.x += 0.05;
            STATE.pitch += 0.05; 
        }

        function enemyShoot(enemy) {
            const geo = new THREE.SphereGeometry(0.4, 8, 8);
            const mesh = new THREE.Mesh(geo, materials.bulletEnemy);
            
            mesh.position.copy(enemy.mesh.position);
            
            // Direction towards player (target center mass)
            const target = camera.position.clone();
            target.y -= 1; // aim lower than eyes
            const dir = target.sub(enemy.mesh.position).normalize();

            // Add light to bullet
            const light = new THREE.PointLight(0xff0055, 1, 10);
            mesh.add(light);

            entitiesGroup.add(mesh);
            
            projectiles.push({
                mesh: mesh,
                velocity: dir.multiplyScalar(40), // Slower than player bullet
                isEnemy: true,
                life: 3.0
            });
        }

        // --- GAME LOGIC & STATE MANAGEMENT ---
        function resetPlayerPosition() {
            // Find start position (hardcoded roughly based on map, or scan for '0')
            // Top left area
            const wSize = CONFIG.wallSize;
            const startX = (1 - MAP_WIDTH/2 + 0.5) * wSize;
            const startZ = (1 - MAP_HEIGHT/2 + 0.5) * wSize;
            
            camera.position.set(startX, CONFIG.playerHeight, startZ);
            STATE.yaw = -Math.PI/4;
            STATE.pitch = 0;
            camera.rotation.set(STATE.pitch, STATE.yaw, 0, 'YXZ');
            STATE.velocity.set(0,0,0);
        }

        function resetGame() {
            STATE.health = CONFIG.maxHealth;
            STATE.cores = 0;
            STATE.velocity.set(0,0,0);
            STATE.moveForward = false; STATE.moveBackward = false;
            STATE.moveLeft = false; STATE.moveRight = false;
            
            updateHUD();
            buildLevel(); // Regenerate level to reset entities
        }

        function startGame() {
            STATE.isRunning = true;
            STATE.lastTime = performance.now();
            
            // Hide menus, show HUD
            uiMainMenu.classList.add('hidden');
            uiStatusScreen.classList.add('hidden');
            uiMainMenu.classList.remove('interactive-ui');
            uiStatusScreen.classList.remove('interactive-ui');
            
            uiHud.classList.remove('hidden');
            uiCrosshair.style.display = 'block';
            
            gameLoop();
        }

        function pauseGame() {
            STATE.isRunning = false;
            
            // Show pause menu if not dead
            if (STATE.health > 0 && STATE.cores < CONFIG.totalCores) {
                uiStatusScreen.classList.remove('hidden');
                uiStatusScreen.classList.add('interactive-ui');
                statusTitle.innerText = "SYSTEM PAUSED";
                statusTitle.className = "text-5xl font-black text-cyan-400 neon-text mb-4 tracking-tighter";
                statusDesc.innerText = "Press Reboot to resume connection.";
                btnRestart.innerText = "Resume Link";
                
                // Styling btn back to cyan
                btnRestart.className = "neon-btn w-full py-4 rounded-xl border border-cyan-400 text-cyan-400 font-bold text-lg uppercase tracking-widest bg-cyan-950/30 hover:bg-cyan-900/50 hover:text-white";
                
                uiHud.classList.add('hidden');
                uiCrosshair.style.display = 'none';
            }
        }

        function gameOver(win) {
            STATE.isRunning = false;
            document.exitPointerLock();
            
            uiHud.classList.add('hidden');
            uiCrosshair.style.display = 'none';
            
            uiStatusScreen.classList.remove('hidden');
            uiStatusScreen.classList.add('interactive-ui');
            
            if (win) {
                statusTitle.innerText = "LINK SECURED";
                statusTitle.className = "text-5xl font-black text-green-400 neon-text mb-4 tracking-tighter";
                statusDesc.innerText = "All data cores retrieved. Mission accomplished.";
                btnRestart.innerText = "Initialize New Link";
                btnRestart.className = "neon-btn w-full py-4 rounded-xl border border-green-400 text-green-400 font-bold text-lg uppercase tracking-widest bg-green-950/30 hover:bg-green-900/50 hover:text-white hover:shadow-[0_0_15px_green]";
            } else {
                statusTitle.innerText = "LINK LOST";
                statusTitle.className = "text-5xl font-black text-red-500 neon-text mb-4 tracking-tighter";
                statusDesc.innerText = "Critical damage taken. System failure.";
                btnRestart.innerText = "Reboot System";
                btnRestart.className = "neon-btn w-full py-4 rounded-xl border border-red-500 text-red-500 font-bold text-lg uppercase tracking-widest bg-red-950/30 hover:bg-red-900/50 hover:text-white hover:border-red-400 hover:shadow-[0_0_15px_red]";
            }
        }

        function takeDamage(amount) {
            if(STATE.health <= 0) return;
            STATE.health -= amount;
            
            // Visual feedback
            damageOverlay.style.opacity = '1';
            setTimeout(() => { damageOverlay.style.opacity = '0'; }, 150);
            
            updateHUD();
            
            if (STATE.health <= 0) {
                gameOver(false);
            }
        }

        function collectCore() {
            STATE.cores++;
            updateHUD();
            if (STATE.cores >= CONFIG.totalCores) {
                gameOver(true);
            }
        }

        function updateHUD() {
            healthBar.style.width = `${Math.max(0, STATE.health)}%`;
            healthText.innerText = Math.max(0, Math.floor(STATE.health));
            scoreText.innerText = `${STATE.cores} / ${CONFIG.totalCores}`;
            
            if(STATE.health < 30) {
                healthBar.classList.replace('bg-cyan-400', 'bg-red-500');
                healthBar.classList.replace('shadow-[0_0_10px_cyan]', 'shadow-[0_0_10px_red]');
                healthText.classList.replace('text-cyan-400', 'text-red-500');
            } else {
                healthBar.classList.replace('bg-red-500', 'bg-cyan-400');
                healthBar.classList.replace('shadow-[0_0_10px_red]', 'shadow-[0_0_10px_cyan]');
                healthText.classList.replace('text-red-500', 'text-cyan-400');
            }
        }

        // --- MAIN UPDATE LOOP ---
        function gameLoop() {
            if (!STATE.isRunning) return;
            requestAnimationFrame(gameLoop);

            const time = performance.now();
            const delta = (time - STATE.lastTime) / 1000;
            STATE.lastTime = time;

            // Physics limitations (prevent huge jumps if tabbed out)
            if (delta > 0.1) return;

            // --- 1. Player Movement ---
            // Apply Gravity
            STATE.velocity.y -= CONFIG.gravity * delta;

            // Determine Movement Direction based on camera yaw
            STATE.direction.z = Number(STATE.moveForward) - Number(STATE.moveBackward);
            STATE.direction.x = Number(STATE.moveRight) - Number(STATE.moveLeft);
            STATE.direction.normalize(); // Ensure diagonal movement isn't faster

            // Decelerate friction
            STATE.velocity.x -= STATE.velocity.x * 10.0 * delta;
            STATE.velocity.z -= STATE.velocity.z * 10.0 * delta;

            // Accelerate
            if (STATE.moveForward || STATE.moveBackward) STATE.velocity.z -= STATE.direction.z * CONFIG.playerSpeed * delta;
            if (STATE.moveLeft || STATE.moveRight) STATE.velocity.x -= STATE.direction.x * CONFIG.playerSpeed * delta;

            // Convert local velocity to global movement using yaw
            const moveX = (STATE.velocity.x * Math.cos(STATE.yaw) + STATE.velocity.z * Math.sin(STATE.yaw)) * delta;
            const moveZ = (STATE.velocity.z * Math.cos(STATE.yaw) - STATE.velocity.x * Math.sin(STATE.yaw)) * delta;

            // Create tentative new position
            let nextPos = camera.position.clone();
            nextPos.x += moveX;
            nextPos.z += moveZ;

            // Collision Check (X & Z)
            nextPos = checkCollision(nextPos);

            // Apply valid horizontal position
            camera.position.x = nextPos.x;
            camera.position.z = nextPos.z;

            // Apply vertical position and floor collision
            camera.position.y += STATE.velocity.y * delta;
            if (camera.position.y < CONFIG.playerHeight) {
                STATE.velocity.y = 0;
                camera.position.y = CONFIG.playerHeight;
                STATE.canJump = true;
            } else {
                STATE.canJump = false; // Falling
            }

            // Head bobbing effect
            if ((STATE.moveForward || STATE.moveBackward || STATE.moveLeft || STATE.moveRight) && STATE.canJump) {
                const bob = Math.sin(time * 0.01) * 0.1;
                camera.position.y += bob;
            }

            // --- 2. Update Collectibles ---
            for (let i = collectibles.length - 1; i >= 0; i--) {
                const c = collectibles[i];
                if (!c.active) continue;

                // Animation
                c.time += delta * 2;
                c.mesh.position.y = c.startY + Math.sin(c.time) * 0.5;
                c.mesh.rotation.y += delta;
                c.mesh.rotation.z += delta * 0.5;

                // Check player collision
                const distSq = c.mesh.position.distanceToSquared(camera.position);
                if (distSq < 9) { // radius ~3
                    c.active = false;
                    entitiesGroup.remove(c.mesh);
                    collectCore();
                    
                    // Visual pop
                    spawnExplosion(c.mesh.position, 0xffaa00);
                }
            }

            // --- 3. Update Enemies ---
            for (let i = enemies.length - 1; i >= 0; i--) {
                const e = enemies[i];
                if (!e.active) continue;

                // Distance to player
                const distToPlayer = e.mesh.position.distanceTo(camera.position);

                // Simple AI logic
                if (distToPlayer < 40) {
                    // Chase / Attack
                    e.state = 'attack';
                    e.mesh.lookAt(camera.position);
                    
                    // Move towards player slowly, hovering
                    const dir = camera.position.clone().sub(e.mesh.position).normalize();
                    dir.y = 0; // stay level
                    
                    // Maintain distance
                    if (distToPlayer > 15) {
                        e.mesh.position.addScaledVector(dir, 10 * delta);
                    }

                    // Hover animation
                    e.mesh.position.y = 4 + Math.sin(time * 0.005 + i) * 1;

                    // Shoot
                    if (time - e.lastFire > 1500) { // Fire every 1.5s
                        enemyShoot(e);
                        e.lastFire = time;
                    }
                } else {
                    // Patrol
                    e.state = 'patrol';
                    e.mesh.rotation.y += delta * 0.5;
                    e.mesh.position.x = e.basePos.x + Math.sin(time * 0.001 + e.patrolAngle) * 5;
                    e.mesh.position.z = e.basePos.z + Math.cos(time * 0.001 + e.patrolAngle) * 5;
                    e.mesh.position.y = 4 + Math.sin(time * 0.002) * 1;
                }
            }

            // --- 4. Update Projectiles ---
            for (let i = projectiles.length - 1; i >= 0; i--) {
                const p = projectiles[i];
                p.life -= delta;
                
                if (p.life <= 0) {
                    entitiesGroup.remove(p.mesh);
                    projectiles.splice(i, 1);
                    continue;
                }

                p.mesh.position.addScaledVector(p.velocity, delta);

                // Collision with walls (simplified via map checking)
                const wSize = CONFIG.wallSize;
                const gridX = Math.floor((p.mesh.position.x + (MAP_WIDTH * wSize) / 2) / wSize);
                const gridZ = Math.floor((p.mesh.position.z + (MAP_HEIGHT * wSize) / 2) / wSize);
                
                let hitWall = false;
                if (gridZ >= 0 && gridZ < MAP_HEIGHT && gridX >= 0 && gridX < MAP_WIDTH) {
                    if (mapData[gridZ][gridX] === 1 && p.mesh.position.y < wSize * 2) {
                        hitWall = true;
                    }
                }

                if (hitWall || p.mesh.position.y < 0) {
                    spawnExplosion(p.mesh.position, p.isEnemy ? 0xff0055 : 0x00ffff);
                    entitiesGroup.remove(p.mesh);
                    projectiles.splice(i, 1);
                    continue;
                }

                // Entity Collision
                if (p.isEnemy) {
                    // Check hit player
                    if (p.mesh.position.distanceToSquared(camera.position) < 4) { // player rad approx 2
                        takeDamage(15);
                        spawnExplosion(p.mesh.position, 0xff0000);
                        entitiesGroup.remove(p.mesh);
                        projectiles.splice(i, 1);
                    }
                } else {
                    // Check hit enemies
                    let hitEnemy = false;
                    for (let j = 0; j < enemies.length; j++) {
                        const e = enemies[j];
                        if (!e.active) continue;
                        
                        // Enemy AABB roughly 3x3x3 -> rad sq roughly 4.5
                        if (p.mesh.position.distanceToSquared(e.mesh.position) < 9) {
                            e.health -= 15;
                            hitEnemy = true;
                            
                            // Flash effect
                            e.mesh.material.emissiveIntensity = 2.0;
                            setTimeout(() => { if(e.mesh) e.mesh.material.emissiveIntensity = 0.8; }, 100);

                            if (e.health <= 0) {
                                e.active = false;
                                spawnExplosion(e.mesh.position, 0xff0000);
                                entitiesGroup.remove(e.mesh);
                            }
                            break;
                        }
                    }

                    if (hitEnemy) {
                        entitiesGroup.remove(p.mesh);
                        projectiles.splice(i, 1);
                    }
                }
            }

            // --- 5. Update Particles ---
            for (let i = particles.length - 1; i >= 0; i--) {
                const p = particles[i];
                p.life -= delta;
                
                if (p.life <= 0) {
                    entitiesGroup.remove(p.mesh);
                    particles.splice(i, 1);
                    continue;
                }

                p.vel.y -= CONFIG.gravity * delta; // Gravity
                p.mesh.position.addScaledVector(p.vel, delta);
                p.mesh.scale.setScalar(p.life); // Shrink
                
                // Floor bounce
                if (p.mesh.position.y < 0) {
                    p.mesh.position.y = 0;
                    p.vel.y *= -0.5;
                }
            }

            // Render Scene
            renderer.render(scene, camera);
        }

        function onWindowResize() {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        }

        // --- BOOTSTRAP ---
        window.onload = function() {
            initPWA();
            initEngine();
            buildLevel();
            setupControls();
            
            // Do an initial render to show background behind menus
            renderer.render(scene, camera);
        };
    </script>
</body>
</html>
