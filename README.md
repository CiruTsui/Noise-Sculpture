<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Noise Sculptor 3D</title>
    <!-- Load Tailwind CSS --><script src="https://cdn.tailwindcss.com"></script>
    <!-- Load Inter Font --><style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #0a0a0a;
            color: #e5e5e5;
            overflow: hidden; /* Prevent scrolling */
        }
        /* Custom styles for the glassy/dark UI */
        .glass-panel {
            background-color: rgba(0, 0, 0, 0.85);
            backdrop-filter: blur(8px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.2);
        }
        /* Pulsing animation for active status dots */
        @keyframes pulse-green {
            0%, 100% { background-color: #4ade80; box-shadow: 0 0 5px #4ade80; }
            50% { background-color: #16a34a; box-shadow: 0 0 15px #16a34a; }
        }
        @keyframes pulse-red {
            0%, 100% { background-color: #f87171; box-shadow: 0 0 5px #f87171; }
            50% { background-color: #dc2626; box-shadow: 0 0 15px #dc2626; }
        }
        .dot-pulse-green {
            animation: pulse-green 2s infinite ease-in-out;
        }
        .dot-pulse-red {
            animation: pulse-red 2s infinite ease-in-out;
        }
        /* Style for the p5 canvas container */
        #p5-canvas-container {
            position: fixed;
            top: 0;
            left: 0;
            z-index: 0;
        }
        canvas {
            display: block;
        }
    </style>
    <!-- Load p5.js and p5.sound --><script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.6.0/p5.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.6.0/addons/p5.sound.min.js"></script>
</head>
<body>

    <!-- Container for the p5 canvas --><div id="p5-canvas-container"></div>

    <!-- Main UI Overlays (Tailwind) --><div class="fixed inset-0 p-4 pointer-events-none z-10">
        <!-- Top Left Status Panel (左上角状态面板) --><div id="status-panel" class="absolute top-4 left-4 w-64 p-4 rounded-xl glass-panel pointer-events-auto">
            <h1 class="text-2xl font-extrabold mb-3 bg-clip-text text-transparent bg-gradient-to-r from-blue-400 to-yellow-500">
                Noise Sculptor 3D
            </h1>
            <div class="space-y-2 text-sm">
                <p id="mic-status" class="flex items-center">
                    <span class="w-2 h-2 rounded-full mr-2 bg-red-500 dot-pulse-red"></span> Microphone: <span class="font-bold ml-1">OFF</span>
                </p>
                <p id="controller-status" class="flex items-center">
                    <span class="w-2 h-2 rounded-full mr-2 bg-red-500 dot-pulse-red"></span> Controller: <span class="font-bold ml-1">DISCONNECTED</span>
                </p>
                <p>Shapes: <span id="shape-count" class="font-mono ml-1">0</span></p>

                <!-- Volume Bar (音量条) --><div class="pt-2">
                    <p class="mb-1">Volume</p>
                    <div class="h-2 bg-gray-700 rounded-full overflow-hidden">
                        <div id="volume-bar" class="h-full transition-all duration-75" style="width: 0%; background-image: linear-gradient(to right, #667eea, #764ba2);"></div>
                    </div>
                </div>
                <p class="text-xs text-yellow-300">Hint: Volume = Shape Size!</p>
            </div>
        </div>

        <!-- Top Right Help Panel (右上角帮助面板) --><div id="help-panel" class="absolute top-4 right-4 w-72 p-4 rounded-xl glass-panel pointer-events-auto">
            <h2 class="text-lg font-bold mb-2 text-yellow-400">Controller Help (Pro)</h2>
            <div class="space-y-2 text-xs">
                <p><span class="font-bold text-blue-300">Left Stick:</span> Camera Orbit (X/Y)</p>
                <p><span class="font-bold text-blue-300">D-Pad:</span> Pan Canvas (X/Y)</p>
                <p><span class="font-bold text-blue-300">Right Stick (Y):</span> Size Multiplier/Zoom (0.1x - 5.0x)</p>
                <p><span class="font-bold text-blue-300">A/B/X/Y:</span> Select Color (Blue/Pink/Yellow/Green)</p>
                <p><span class="font-bold text-blue-300">L/R:</span> Cycle Shape Type</p>
                <p><span class="font-bold text-blue-300">ZL/ZR:</span> Cycle Material Type</p>
                <p class="pt-2 italic text-gray-400">Mouse Drag also controls camera. Space=Clear, U=Undo.</p>
            </div>
        </div>

        <!-- Top Center Palette Panel (上方中央调色板面板) --><div id="palette-panel" class="absolute top-4 left-1/2 transform -translate-x-1/2 p-3 rounded-xl glass-panel pointer-events-auto flex items-center space-x-4 text-xs font-semibold">
            <div class="flex items-center">
                <span class="w-2 h-2 rounded-full mr-2" id="palette-color-dot" style="background-color: rgb(240, 147, 251);"></span>
                Color: <span id="palette-color" class="ml-1 text-pink-400">PINK</span>
            </div>
            <div class="flex items-center">
                Shape: <span id="palette-shape" class="ml-1 text-yellow-300">SPHERE</span>
            </div>
            <div class="flex items-center">
                Material: <span id="palette-material" class="ml-1 text-blue-300">GLOW</span>
            </div>
            <div class="flex items-center">
                Multiplier: <span id="palette-multiplier" class="ml-1 text-green-300">1.00x</span>
            </div>
        </div>

        <!-- Bottom Center Action Buttons (底部居中操作按钮) --><div class="absolute bottom-4 left-1/2 transform -translate-x-1/2 flex space-x-4 pointer-events-auto">
            <button id="start-mic" onclick="p5Instance.startMicrophone()" class="px-6 py-3 rounded-xl font-bold transition duration-200 bg-green-600 hover:bg-green-700 text-white shadow-lg">
                Start Mic
            </button>
            <button id="detect-controller" onclick="p5Instance.detectController()" class="px-6 py-3 rounded-xl font-bold transition duration-200 bg-gray-700 hover:bg-gray-600 text-white shadow-lg">
                Detect Controller
            </button>
            <button onclick="p5Instance.clearSculpture()" class="px-6 py-3 rounded-xl font-bold transition duration-200 bg-red-600 hover:bg-red-700 text-white shadow-lg">
                Clear (Space)
            </button>
            <button onclick="p5Instance.undoShape()" class="px-6 py-3 rounded-xl font-bold transition duration-200 bg-orange-600 hover:bg-orange-700 text-white shadow-lg">
                Undo (U)
            </button>
        </div>
    </div>

    <script>
        // Global variables for the p5 sketch, accessible via p5Instance (用于 p5 sketch 的全局变量)
        let p5Instance;

        // p5.js Sketch
        const sketch = (p) => {
            // --- P5.JS & AUDIO GLOBALS ---
            let mic, fft;
            let shapes = [];
            let canvas;
            const SHAPE_TYPES = ['box', 'sphere', 'torus', 'cylinder', 'ellipsoid'];
            let currentShapeIndex = 1;

            // --- COLOR & MATERIAL GLOBALS ---
            const COLORS = {
                'Blue': [102, 126, 234, 255],
                'Pink': [240, 147, 251, 255],
                'Yellow': [255, 255, 0, 255], 
                'Green': [67, 233, 123, 255]
            };
            const MATERIAL_TYPES = ['Glow', 'Matte', 'Shiny']; 
            let currentMaterialIndex = 0; // Defaults to 'Glow'
            let currentColorName = 'Pink';
            let sizeMultiplier = 1.0;
            const SPAWN_COOLDOWN = 300; // ms
            let lastSpawnTime = 0;

            // --- GAMEPAD & CAMERA GLOBALS ---
            let gamepad = null;
            let prevButtons = {}; // For single press detection (用于单次按键检测)
            let camRotX = 0;
            let camRotY = 0;
            let targetRotX = 0;
            let targetRotY = 0;
            let panX = 0; // Pan/D-Pad X movement
            let panY = 0; // Pan/D-Pad Y movement
            let targetPanX = 0;
            let targetPanY = 0;
            let cameraZDistance = 800; // Initial camera distance
            const LERP_FACTOR = 0.1;
            const DEAD_ZONE = 0.15;
            const SHAPE_SPAWN_RADIUS = 0;
            let isMicActive = false;

            // --- SETUP ---
            p.setup = () => {
                const container = document.getElementById('p5-canvas-container');
                canvas = p.createCanvas(window.innerWidth, window.innerHeight, p.WEBGL);
                canvas.parent(container);

                p.angleMode(p.DEGREES);
                p.noStroke();
                p.frameRate(60);

                p.perspective(60, p.width / p.height, 1, 5000);

                targetRotX = 0;
                targetRotY = 0;
                camRotX = 0;
                camRotY = 0;

                // Set up microphone and FFT (设置麦克风和 FFT)
                mic = new p.constructor.AudioIn();
                fft = new p.constructor.FFT();
                fft.setInput(mic);

                // Initial UI update
                updateUI();
            };

            // --- DRAW LOOP ---
            p.draw = () => {
                // Resize canvas on window resize (窗口大小改变时调整画布大小)
                if (p.width !== window.innerWidth || p.height !== window.innerHeight) {
                    p.resizeCanvas(window.innerWidth, window.innerHeight);
                    p.perspective(60, p.width / p.height, 1, 5000);
                }

                // Black background (黑色背景)
                p.background(10, 10, 15);

                // Pan/Camera Movement Interpolation
                camRotX = p.lerp(camRotX, targetRotX, LERP_FACTOR);
                camRotY = p.lerp(camRotY, targetRotY, LERP_FACTOR);
                panX = p.lerp(panX, targetPanX, LERP_FACTOR);
                panY = p.lerp(panY, targetPanY, LERP_FACTOR);

                // Apply Camera Position/Zoom: Z distance is controlled by sizeMultiplier/right stick
                cameraZDistance = p.map(sizeMultiplier, 0.1, 5.0, 1500, 300); // 0.1x (small) = far zoom; 5.0x (large) = close zoom
                p.camera(panX, panY, cameraZDistance, panX, panY, 0, 0, 1, 0); // Position camera

                // Apply Rotation
                p.rotateX(camRotX);
                p.rotateY(camRotY);

                // --- LIGHTING (光照) ---
                p.ambientLight(100); // Base ambient light
                p.pointLight(255, 255, 255, -800, -800, 300); // Front-Top-Left Light
                p.pointLight(255, 255, 255, 800, 800, -300); // Back-Bottom-Right Light (Backlight for detail)

                // --- GAMEPAD / INPUT HANDLING (手柄/输入处理) ---
                updateGamepad();

                // --- DRAW FOUNDATION (DRAW TREE) ---
                drawTreeFoundation();

                // --- SHAPE GENERATION & AUDIO ANALYSIS (形状生成和音频分析) ---
                if (isMicActive) {
                    let vol = mic.getLevel();
                    let treble = fft.getEnergy("treble");

                    // Volume threshold check (Continuous sound -> Generates shapes every 300ms) (音量阈值检查)
                    if (vol > 0.03 && p.millis() > lastSpawnTime + SPAWN_COOLDOWN) {
                        spawnShape(vol, treble);
                        lastSpawnTime = p.millis();
                    }

                    // Update Volume Bar UI (更新音量条 UI)
                    const volBar = document.getElementById('volume-bar');
                    if(volBar) {
                        volBar.style.width = p.map(vol, 0, 0.5, 0, 100) + '%';
                    }
                } else {
                    const volBar = document.getElementById('volume-bar');
                    if(volBar) {
                        volBar.style.width = '0%';
                    }
                }

                // --- DRAW AND UPDATE SHAPES (绘制和更新形状) ---
                for (let i = shapes.length - 1; i >= 0; i--) {
                    let s = shapes[i];

                    p.push();
                    // Apply inverse of birth rotation and pan to keep shape fixed in world space
                    p.rotateY(-s.birthRotationY);
                    p.rotateX(-s.birthRotationX);
                    p.translate(s.pos.x + s.birthPanX, s.pos.y + s.birthPanY, s.pos.z); // Adjust position based on pan
                    drawShape(s);
                    p.pop();
                }

                // Update Shape Count UI (更新形状计数 UI)
                const shapeCountEl = document.getElementById('shape-count');
                if(shapeCountEl) {
                    shapeCountEl.textContent = shapes.length;
                }

                // Update UI settings (Palette)
                updateUI();
            };

            // --- FOUNDATION DRAWING (树干绘制 - Simplified Structure) ---
            const drawTreeFoundation = () => {
                p.push();
                p.ambientMaterial(255); // Pure white color for the foundation
                p.noStroke();

                // 180度旋转修复：将整个结构绕 X 轴旋转 180 度，实现上下的翻转
                p.rotateX(180); 

                const trunkHeight = 500; 
                const trunkRadius = 50;  
                const branchLength = 250; 
                const branchRadius = 40; 
                const branchTilt = 45; 

                // 1. Draw Main Trunk (Downwards)
                const connectionY = 0; 

                p.push();
                p.translate(0, -trunkHeight / 2, 0); 
                p.cylinder(trunkRadius, trunkHeight, 12, 1);
                p.pop();

                // 2. Draw Three Branches (Upwards)
                for (let i = 0; i < 3; i++) {
                    p.push();
                    
                    p.translate(0, connectionY, 0); 
                    
                    let angle = i * 120;
                    p.rotateY(angle);
                    
                    // TILT DOWNWARDS (which appears UPWARDS after the 180 rotation)
                    p.rotateX(-branchTilt); 

                    p.translate(0, branchLength / 2, 0); 

                    p.cylinder(branchRadius, branchLength, 12, 1);

                    p.pop();
                }

                p.pop();
            };


            // --- INPUT FUNCTIONS (输入函数) ---

            // Mouse Drag as backup for camera rotation (鼠标拖动作为摄像机旋转的备用方案)
            p.mouseDragged = () => {
                let dx = (p.mouseX - p.pwinMouseX) * 0.5;
                let dy = (p.mouseY - p.pwinMouseY) * 0.5;
                targetRotY += dx;
                targetRotX -= dy;
            };

            // Keyboard Shortcuts (键盘快捷键)
            p.keyPressed = () => {
                if (p.key === ' ') {
                    p.clearSculpture();
                } else if (p.key === 'u' || p.key === 'U') {
                    p.undoShape();
                }
            };

            // --- GAMEPAD LOGIC (手柄逻辑) ---
            p.detectController = () => {
                const gamepads = navigator.getGamepads();
                gamepad = null;
                for (let i = 0; i < gamepads.length; i++) {
                    if (gamepads[i] && gamepads[i].connected) {
                        // Check for common button counts (Nintendo Pro is often >= 16)
                        if (gamepads[i].buttons.length >= 16) {
                            gamepad = gamepads[i];
                            console.log("Controller detected:", gamepad.id);
                            break;
                        }
                    }
                }
                updateUI();
            };

            // Polling is done in draw (在 draw 循环中进行轮询)
            const updateGamepad = () => {
                const gamepads = navigator.getGamepads();
                let isConnected = false;

                if (gamepad && gamepad.connected) {
                    gamepad = gamepads[gamepad.index]; // Refresh data
                    isConnected = true;
                } else {
                    gamepad = null; // Ensure gamepad is null if disconnected
                    // Check for new connection
                    for (let i = 0; i < gamepads.length; i++) {
                         if (gamepads[i] && gamepads[i].connected && gamepads[i].buttons.length >= 16) {
                            gamepad = gamepads[i];
                            isConnected = true;
                            console.log("Controller reconnected:", gamepad.id);
                            break;
                        }
                    }
                }

                if (!isConnected || !gamepad) {
                    // Update previous button state to prevent accidental triggers on reconnection
                    prevButtons = {};
                    return;
                }

                const axes = gamepad.axes;
                const buttons = gamepad.buttons;

                // 1. Left Analog Stick: Camera Orbit (Axes 0 & 1) (左摇杆：摄像机轨道)
                const rotXInput = axes[0];
                const rotYInput = axes[1];
                if (p.abs(rotXInput) > DEAD_ZONE) {
                    targetRotY += rotXInput * 2.5; // Horizontal orbit (水平轨道)
                }
                if (p.abs(rotYInput) > DEAD_ZONE) {
                    targetRotX -= rotYInput * 2.5; // Vertical orbit (垂直轨道)
                }

                // 2. D-Pad: Canvas Pan (Buttons 12, 13, 14, 15)
                const panSpeed = 10;
                // Only access button[i].pressed if button[i] exists to prevent TypeError
                if (buttons[14] && buttons[14].pressed) targetPanX -= panSpeed; // Left
                if (buttons[15] && buttons[15].pressed) targetPanX += panSpeed; // Right
                if (buttons[12] && buttons[12].pressed) targetPanY -= panSpeed; // Up
                if (buttons[13] && buttons[13].pressed) targetPanY += panSpeed; // Down

                // 3. Right Analog Stick (Y): Size Multiplier and Zoom (Axis 3)
                const multiplierInput = axes[3];
                if (p.abs(multiplierInput) > DEAD_ZONE) {
                    // Map Y-axis (-1 Up, 1 Down) to multiplier (5.0 to 0.1)
                    sizeMultiplier = p.map(multiplierInput, -1, 1, 5.0, 0.1);
                    sizeMultiplier = p.constrain(sizeMultiplier, 0.1, 5.0);
                }

                // 4. Face Buttons (A/B/X/Y): Color Selection (功能键：颜色选择)
                const buttonMap = {
                    0: 'Blue', // A
                    1: 'Pink', // B
                    2: 'Yellow', // X
                    3: 'Green' // Y
                };

                for (let buttonIndex in buttonMap) {
                    if (checkButtonPress(buttons, buttonIndex)) {
                        currentColorName = buttonMap[buttonIndex];
                        break;
                    }
                }

                // 5. Shoulder Buttons (L/R): Shape Type (Buttons 4, 5)
                // L (4): Cycle Previous Shape
                if (checkButtonPress(buttons, 4)) {
                    currentShapeIndex = (currentShapeIndex - 1 + SHAPE_TYPES.length) % SHAPE_TYPES.length;
                }
                // R (5): Cycle Next Shape
                if (checkButtonPress(buttons, 5)) {
                    currentShapeIndex = (currentShapeIndex + 1) % SHAPE_TYPES.length;
                }

                // 6. Triggers (ZL/ZR): Material Type (Buttons 6, 7)
                // ZL (6): Cycle Previous Material
                if (checkButtonPress(buttons, 6)) {
                    currentMaterialIndex = (currentMaterialIndex - 1 + MATERIAL_TYPES.length) % MATERIAL_TYPES.length;
                }
                // ZR (7): Cycle Next Material
                if (checkButtonPress(buttons, 7)) {
                    currentMaterialIndex = (currentMaterialIndex + 1) % MATERIAL_TYPES.length;
                }

                // Update previous button state
                for (let i = 0; i < buttons.length; i++) {
                    if (buttons[i] && typeof buttons[i].pressed !== 'undefined') {
                        prevButtons[i] = buttons[i].pressed;
                    }
                }
            };

            const checkButtonPress = (buttons, index) => {
                const i = parseInt(index);
                if (!buttons[i] || typeof buttons[i].pressed === 'undefined') return false;
                // Check if button is currently pressed AND was NOT pressed last frame (single press)
                return buttons[i].pressed && !prevButtons[i];
            };


            // --- SHAPE & DRAWING FUNCTIONS ---

            const spawnShape = (volume, treble) => {
                // 声音大小/图形大小关联度增强: 0.02 -> 30, 0.5 -> 500 (范围拉高)
                let baseSize = p.map(volume, 0.02, 0.5, 30, 500, true);
                let finalSize = baseSize * sizeMultiplier;

                // Random position within a small sphere around the origin (the tree trunk)
                let xPos = p.random(-50, 50);
                let yPos = p.random(-50, 50);
                let zPos = p.random(-50, 50);

                // Store the current camera rotation and pan with the shape for fixed positioning
                const newShape = {
                    pos: p.createVector(xPos, yPos, zPos),
                    birthRotationX: camRotX,
                    birthRotationY: camRotY,
                    birthPanX: panX, // Store pan
                    birthPanY: panY, // Store pan
                    size: finalSize,
                    color: COLORS[currentColorName].slice(), // Copy array
                    shapeType: SHAPE_TYPES[currentShapeIndex],
                    material: MATERIAL_TYPES[currentMaterialIndex],
                    life: 255, 
                };

                shapes.push(newShape);
            };

            const drawShape = (s) => {
                let [r, g, b] = s.color;
                p.noStroke();

                const material = s.material;
                const size = s.size;
                const detail = 24; // Standard detail for smooth shapes

                if (material === 'Glow') {
                    p.ambientMaterial(r, g, b, 128);
                    p.emissiveMaterial(r, g, b);
                } else if (material === 'Matte') {
                    p.ambientMaterial(r, g, b); // No shininess/specular for matte look
                } else if (material === 'Shiny') {
                    // Shiny 材质修复：使用 specularMaterial 获得高光，并使用 fill 设置基色
                    p.fill(r, g, b); // Set the base color
                    p.specularMaterial(r, g, b);
                    p.shininess(150); // Increased shininess for a sharper look
                }

                // Draw the geometric shape
                switch (s.shapeType) {
                    case 'sphere':
                        p.sphere(size / 2, detail, detail);
                        break;
                    case 'box':
                        p.box(size);
                        break;
                    case 'torus':
                        p.torus(size / 3, size / 8, detail, detail);
                        break;
                    case 'cylinder':
                        p.cylinder(size / 3, size, detail, 1);
                        break;
                    case 'ellipsoid':
                        p.ellipsoid(size / 2, size / 3, size / 4, detail, detail);
                        break;
                }
            };


            // --- USER ACTION FUNCTIONS ---

            p.startMicrophone = () => {
                const micButton = document.getElementById('start-mic');
                if (!micButton) return;

                if (isMicActive) {
                    mic.stop();
                    isMicActive = false;
                    micButton.textContent = 'Start Mic';
                    micButton.classList.remove('bg-red-600', 'hover:bg-red-700');
                    micButton.classList.add('bg-green-600', 'hover:bg-green-700');
                } else {
                    // CRITICAL: Ensure audio context starts on user interaction
                    p.userStartAudio().then(() => {
                        mic.start(() => {
                            isMicActive = true;
                            micButton.textContent = 'Stop Mic';
                            micButton.classList.remove('bg-green-600', 'hover:bg-green-700', 'bg-gray-700');
                            micButton.classList.add('bg-red-600', 'hover:bg-red-700');
                        }, (err) => {
                            console.error("Microphone access denied or error:", err);
                            isMicActive = false;
                            micButton.textContent = 'Start Mic (Denied)';
                            micButton.classList.remove('bg-green-600', 'hover:bg-green-700', 'bg-red-600', 'hover:bg-red-700');
                            micButton.classList.add('bg-gray-700', 'hover:bg-gray-600');
                        });
                    }).catch(err => {
                        console.error("Audio Context failed to start:", err);
                        micButton.textContent = 'Start Mic (Error)';
                        micButton.classList.remove('bg-green-600', 'hover:bg-green-700', 'bg-red-600', 'hover:bg-red-700');
                        micButton.classList.add('bg-gray-700', 'hover:bg-gray-600');
                    });
                }
                updateUI();
            };

            p.clearSculpture = () => {
                shapes = [];
                console.log("Sculpture cleared.");
            };

            p.undoShape = () => {
                if (shapes.length > 0) {
                    shapes.pop();
                    console.log("Last shape undone.");
                } else {
                    console.log("No shapes to undo.");
                }
            };

            // --- UI UPDATE FUNCTION (UI 更新函数) ---
            const updateUI = () => {
                // Mic Status
                const micStatusEl = document.getElementById('mic-status');
                if (micStatusEl) {
                    const micDot = micStatusEl.querySelector('span');
                    const micTextEl = micStatusEl.lastElementChild;
                    if (micTextEl) micTextEl.textContent = isMicActive ? 'ACTIVE' : 'OFF';
                    if (micDot) micDot.className = `w-2 h-2 rounded-full mr-2 ${isMicActive ? 'bg-green-500 dot-pulse-green' : 'bg-red-500 dot-pulse-red'}`;
                }

                // Controller Status
                const ctrlStatusEl = document.getElementById('controller-status');
                if (ctrlStatusEl) {
                    const ctrlDot = ctrlStatusEl.querySelector('span');
                    const isConnected = !!gamepad;
                    const ctrlTextEl = ctrlStatusEl.lastElementChild;
                    if (ctrlTextEl) ctrlTextEl.textContent = isConnected ? 'CONNECTED' : 'DISCONNECTED';
                    if (ctrlDot) ctrlDot.className = `w-2 h-2 rounded-full mr-2 ${isConnected ? 'bg-green-500 dot-pulse-green' : 'bg-red-500 dot-pulse-red'}`;
                }

                // Palette Settings (中央调色板)
                const shapeName = SHAPE_TYPES[currentShapeIndex].toUpperCase();
                const materialName = MATERIAL_TYPES[currentMaterialIndex].toUpperCase();
                const multiplierValue = sizeMultiplier.toFixed(2) + 'x';
                const [r, g, b] = COLORS[currentColorName];

                if (document.getElementById('palette-shape')) document.getElementById('palette-shape').textContent = shapeName;
                if (document.getElementById('palette-material')) document.getElementById('palette-material').textContent = materialName;
                
                // 1. 颜色文本跟随颜色值变化
                if (document.getElementById('palette-color')) {
                    const colorEl = document.getElementById('palette-color');
                    colorEl.textContent = currentColorName.toUpperCase();
                    colorEl.style.color = `rgb(${r}, ${g}, ${b})`; 
                }
                
                if (document.getElementById('palette-color-dot')) document.getElementById('palette-color-dot').style.backgroundColor = `rgb(${r}, ${g}, ${b})`;
                if (document.getElementById('palette-multiplier')) document.getElementById('palette-multiplier').textContent = multiplierValue;
            };

            // Expose public functions to the p5 instance
            p.startMicrophone = p.startMicrophone;
            p.detectController = p.detectController;
            p.clearSculpture = p.clearSculpture;
            p.undoShape = p.undoShape;

            // Assign the p5 instance to the global variable
            p5Instance = p;
        };

        // Start the p5 sketch
        new p5(sketch);
    </script>
</body>
</html>
