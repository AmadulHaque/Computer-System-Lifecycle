<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Computer System Lifecycle Visualization</title>
    <style>
        :root {
            --bg-color: #1a1b26;
            --text-color: #a9b1d6;
            --cpu-color: #3d59a1;
            --ram-color: #9ece6a;
            --disk-color: #e0af68;
            --gpu-color: #bb9af7;
            --bus-color: #565f89;
            --process-color: #f7768e;
            --kernel-color: #ff9e64;
            --highlight: #7dcfff;
            --panel-bg: #24283b;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            margin: 0;
            padding: 0;
            display: flex;
            flex-direction: column;
            height: 100vh;
            overflow: hidden;
        }

        header {
            background-color: var(--panel-bg);
            padding: 1rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid #414868;
            z-index: 10;
        }

        h1 {
            margin: 0;
            font-size: 1.2rem;
            color: var(--highlight);
        }

        .controls {
            display: flex;
            gap: 10px;
        }

        button {
            background-color: var(--cpu-color);
            color: white;
            border: none;
            padding: 8px 16px;
            border-radius: 4px;
            cursor: pointer;
            font-weight: bold;
            transition: background 0.2s;
        }

        button:hover {
            background-color: #2ac3de;
        }

        button:disabled {
            background-color: #565f89;
            cursor: not-allowed;
        }

        #main-container {
            display: flex;
            flex: 1;
            overflow: hidden;
        }

        #visualization-area {
            flex: 3;
            position: relative;
            background-color: #16161e;
            overflow: hidden;
        }

        #info-panel {
            flex: 1;
            background-color: var(--panel-bg);
            border-left: 1px solid #414868;
            padding: 1rem;
            display: flex;
            flex-direction: column;
            gap: 1rem;
            overflow-y: auto;
            max-width: 400px;
        }

        .panel-section {
            background: rgba(0,0,0,0.2);
            padding: 10px;
            border-radius: 6px;
            border: 1px solid #414868;
        }

        .panel-title {
            font-weight: bold;
            color: var(--highlight);
            margin-bottom: 5px;
            border-bottom: 1px solid #414868;
            padding-bottom: 5px;
        }

        #system-log {
            font-family: 'Consolas', 'Monaco', monospace;
            font-size: 0.85rem;
            height: 200px;
            overflow-y: auto;
            color: #c0caf5;
        }

        .log-entry {
            margin-bottom: 4px;
            border-left: 2px solid transparent;
            padding-left: 5px;
        }
        .log-info { border-color: var(--highlight); }
        .log-warn { border-color: var(--disk-color); }
        .log-error { border-color: var(--process-color); }
        .log-success { border-color: var(--ram-color); }

        /* SVG Styles */
        svg {
            width: 100%;
            height: 100%;
        }

        .component-box {
            fill: var(--panel-bg);
            stroke-width: 2;
            transition: fill 0.3s;
        }
        
        .component-label {
            fill: var(--text-color);
            font-size: 14px;
            font-weight: bold;
            pointer-events: none;
            text-anchor: middle;
        }

        .data-packet {
            fill: var(--highlight);
            filter: drop-shadow(0 0 2px var(--highlight));
        }

        .connection-line {
            stroke: var(--bus-color);
            stroke-width: 2;
            fill: none;
        }

        .active-line {
            stroke: var(--highlight);
            stroke-width: 3;
            filter: drop-shadow(0 0 3px var(--highlight));
        }
        
        /* Specific Component Colors */
        .cpu-stroke { stroke: var(--cpu-color); }
        .ram-stroke { stroke: var(--ram-color); }
        .disk-stroke { stroke: var(--disk-color); }
        .gpu-stroke { stroke: var(--gpu-color); }
        
        .tooltip {
            position: absolute;
            background: rgba(0, 0, 0, 0.9);
            color: white;
            padding: 5px 10px;
            border-radius: 4px;
            font-size: 12px;
            pointer-events: none;
            display: none;
            z-index: 100;
            border: 1px solid var(--highlight);
        }

        /* PCB Visualization */
        .pcb {
            fill: var(--process-color);
            opacity: 0.8;
        }
    </style>
</head>
<body>
    <header>
        <h1>Computer System Lifecycle</h1>
        <div class="controls">
            <button id="btn-power" onclick="app.powerOn()">⚡ Power On</button>
            <button id="btn-php" onclick="app.runPHP()" disabled>🐘 Run PHP</button>
            <button id="btn-reset" onclick="app.reset()">🔄 Reset</button>
            <span style="width: 20px"></span>
            <button onclick="app.togglePause()">⏯ Pause/Play</button>
            <div id="speed-control">
                Speed: <input type="range" min="1" max="10" value="5" onchange="app.setSpeed(this.value)">
            </div>
        </div>
    </header>

    <div id="main-container">
        <div id="visualization-area">
            <svg id="system-svg" viewBox="0 0 1000 600">
                <defs>
                    <marker id="arrowhead" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto">
                        <polygon points="0 0, 10 3.5, 0 7" fill="#565f89" />
                    </marker>
                    <filter id="glow">
                        <feGaussianBlur stdDeviation="2.5" result="coloredBlur"/>
                        <feMerge>
                            <feMergeNode in="coloredBlur"/>
                            <feMergeNode in="SourceGraphic"/>
                        </feMerge>
                    </filter>
                </defs>
                <!-- Groups for layers -->
                <g id="bus-layer"></g>
                <g id="hardware-layer"></g>
                <g id="animation-layer"></g>
                <g id="os-overlay-layer"></g>
            </svg>
            <div id="tooltip" class="tooltip"></div>
        </div>

        <div id="info-panel">
            <div class="panel-section">
                <div class="panel-title">Current State</div>
                <div id="current-state-display">System Off</div>
            </div>
            
            <div class="panel-section">
                <div class="panel-title">System Log</div>
                <div id="system-log"></div>
            </div>

            <div class="panel-section">
                <div class="panel-title">CPU Registers (Core 0)</div>
                <div id="cpu-registers" style="font-family: monospace; font-size: 0.8rem;">
                    PC: 0x0000<br>
                    IR: 0x0000<br>
                    AX: 0x0000<br>
                    SP: 0x0000
                </div>
            </div>

            <div class="panel-section">
                <div class="panel-title">Process Queue</div>
                <div id="process-queue-display" style="font-size: 0.8rem;">
                    Ready: []<br>
                    Running: -<br>
                    Waiting: []
                </div>
            </div>
        </div>
    </div>

    <script>
        // --- App Logic ---
        class SystemApp {
            constructor() {
                this.state = 'OFF'; // OFF, BOOTING, IDLE, RUNNING_PHP, SHUTTING_DOWN
                this.speed = 1;
                this.isPaused = false;
                this.svg = document.getElementById('system-svg');
                this.busLayer = document.getElementById('bus-layer');
                this.hwLayer = document.getElementById('hardware-layer');
                this.animLayer = document.getElementById('animation-layer');
                this.osLayer = document.getElementById('os-overlay-layer');
                this.logEl = document.getElementById('system-log');
                
                this.components = {};
                this.animations = [];
                this.lastFrameTime = 0;
                
                this.initLayout();
                this.log("System initialized. Waiting for power.");
            }

            log(msg, type = 'info') {
                const div = document.createElement('div');
                div.className = `log-entry log-${type}`;
                div.textContent = `[${new Date().toLocaleTimeString()}] ${msg}`;
                this.logEl.appendChild(div);
                this.logEl.scrollTop = this.logEl.scrollHeight;
            }

            initLayout() {
                // Define Hardware Layout
                const margin = 20;
                
                // CPU (Top Left)
                this.createComponent('cpu', 50, 50, 300, 200, 'CPU (4 Core / 8 Thread)', 'cpu-stroke');
                
                // RAM (Top Right)
                this.createComponent('ram', 650, 50, 300, 200, 'RAM (Memory)', 'ram-stroke');
                
                // Disk (Bottom Left)
                this.createComponent('disk', 50, 400, 250, 150, 'SSD / Storage', 'disk-stroke');
                
                // GPU (Bottom Right)
                this.createComponent('gpu', 700, 400, 250, 150, 'GPU / Output', 'gpu-stroke');

                // OS Kernel / Scheduler (Center Bottom)
                this.createOSInternals(350, 400, 300, 150);

                // Bus (Center)
                this.createBusSystem();
            }

            createOSInternals(x, y, w, h) {
                const g = document.createElementNS("http://www.w3.org/2000/svg", "g");
                g.setAttribute("id", "os-kernel");
                g.setAttribute("transform", `translate(${x}, ${y})`);
                
                // Container
                const rect = document.createElementNS("http://www.w3.org/2000/svg", "rect");
                rect.setAttribute("width", w);
                rect.setAttribute("height", h);
                rect.setAttribute("rx", 10);
                rect.setAttribute("class", "component-box");
                rect.setAttribute("stroke", "#ff9e64");
                rect.setAttribute("fill", "#24283b");
                g.appendChild(rect);
                
                const label = document.createElementNS("http://www.w3.org/2000/svg", "text");
                label.setAttribute("x", w/2);
                label.setAttribute("y", 20);
                label.setAttribute("class", "component-label");
                label.setAttribute("fill", "#ff9e64");
                label.textContent = "OS Kernel / Scheduler";
                g.appendChild(label);

                // Queues
                this.drawQueue(g, 20, 40, w-40, 30, "Ready Queue", "ready-queue");
                this.drawQueue(g, 20, 80, w-40, 30, "Waiting Queue", "waiting-queue");
                
                this.osLayer.appendChild(g);
                this.components['os'] = { x, y, w, h, cx: x + w/2, cy: y + h/2 };
            }

            drawQueue(g, x, y, w, h, label, id) {
                const group = document.createElementNS("http://www.w3.org/2000/svg", "g");
                group.setAttribute("id", id);
                
                const rect = document.createElementNS("http://www.w3.org/2000/svg", "rect");
                rect.setAttribute("x", x);
                rect.setAttribute("y", y);
                rect.setAttribute("width", w);
                rect.setAttribute("height", h);
                rect.setAttribute("rx", 4);
                rect.setAttribute("fill", "#1f2335");
                rect.setAttribute("stroke", "#414868");
                group.appendChild(rect);
                
                const text = document.createElementNS("http://www.w3.org/2000/svg", "text");
                text.setAttribute("x", x - 5);
                text.setAttribute("y", y + h/2 + 4);
                text.setAttribute("text-anchor", "end");
                text.setAttribute("fill", "#a9b1d6");
                text.setAttribute("font-size", "10");
                text.textContent = label;
                group.appendChild(text);
                
                g.appendChild(group);
            }

            createComponent(id, x, y, w, h, label, strokeClass) {
                const g = document.createElementNS("http://www.w3.org/2000/svg", "g");
                g.setAttribute("id", id);
                g.setAttribute("transform", `translate(${x}, ${y})`);
                
                const rect = document.createElementNS("http://www.w3.org/2000/svg", "rect");
                rect.setAttribute("width", w);
                rect.setAttribute("height", h);
                rect.setAttribute("rx", 10);
                rect.setAttribute("class", `component-box ${strokeClass}`);
                
                const text = document.createElementNS("http://www.w3.org/2000/svg", "text");
                text.setAttribute("x", w / 2);
                text.setAttribute("y", 25);
                text.setAttribute("class", "component-label");
                text.textContent = label;

                g.appendChild(rect);
                g.appendChild(text);
                
                // Add inner details based on component type
                if (id === 'cpu') this.drawCPUInternals(g, w, h);
                if (id === 'ram') this.drawRAMInternals(g, w, h);
                if (id === 'disk') this.drawDiskInternals(g, w, h);

                this.hwLayer.appendChild(g);
                
                // Store position for pathfinding
                this.components[id] = { x, y, w, h, cx: x + w/2, cy: y + h/2 };
            }

            drawCPUInternals(g, w, h) {
                // Draw 4 Cores with 2 Threads each
                const coreSize = 60;
                const gap = 10;
                const startX = (w - (coreSize * 4 + gap * 3)) / 2;
                const startY = 50;
                
                for(let i=0; i<4; i++) {
                    const coreGroup = document.createElementNS("http://www.w3.org/2000/svg", "g");
                    const cx = startX + i * (coreSize + gap);
                    const cy = startY;
                    
                    const core = document.createElementNS("http://www.w3.org/2000/svg", "rect");
                    core.setAttribute("x", cx);
                    core.setAttribute("y", cy);
                    core.setAttribute("width", coreSize);
                    core.setAttribute("height", coreSize);
                    core.setAttribute("rx", 4);
                    core.setAttribute("fill", "#292e42");
                    core.setAttribute("stroke", "#3d59a1");
                    coreGroup.appendChild(core);
                    
                    // Threads (2 small boxes per core)
                    for(let t=0; t<2; t++) {
                        const thread = document.createElementNS("http://www.w3.org/2000/svg", "rect");
                        thread.setAttribute("x", cx + 5 + t*(25+5));
                        thread.setAttribute("y", cy + 25);
                        thread.setAttribute("width", 20);
                        thread.setAttribute("height", 20);
                        thread.setAttribute("rx", 2);
                        thread.setAttribute("fill", "#1f2335");
                        thread.setAttribute("stroke", "#565f89");
                        thread.setAttribute("id", `cpu-core-${i}-thread-${t}`);
                        coreGroup.appendChild(thread);
                    }

                    const label = document.createElementNS("http://www.w3.org/2000/svg", "text");
                    label.setAttribute("x", cx + coreSize/2);
                    label.setAttribute("y", cy + 15);
                    label.setAttribute("text-anchor", "middle");
                    label.setAttribute("fill", "#7aa2f7");
                    label.setAttribute("font-size", "10");
                    label.textContent = `Core ${i}`;
                    coreGroup.appendChild(label);
                    
                    g.appendChild(coreGroup);
                }
                
                // Cache L3
                const l3 = document.createElementNS("http://www.w3.org/2000/svg", "rect");
                l3.setAttribute("x", startX);
                l3.setAttribute("y", startY + coreSize + 10);
                l3.setAttribute("width", (coreSize * 4 + gap * 3));
                l3.setAttribute("height", 20);
                l3.setAttribute("rx", 4);
                l3.setAttribute("fill", "#292e42");
                l3.setAttribute("stroke", "#565f89");
                g.appendChild(l3);
                
                const l3Label = document.createElementNS("http://www.w3.org/2000/svg", "text");
                l3Label.setAttribute("x", w/2);
                l3Label.setAttribute("y", startY + coreSize + 24);
                l3Label.setAttribute("text-anchor", "middle");
                l3Label.setAttribute("fill", "#565f89");
                l3Label.setAttribute("font-size", "9");
                l3Label.textContent = "L3 Cache";
                g.appendChild(l3Label);
            }

            drawRAMInternals(g, w, h) {
                // Draw Memory Layout
                const startY = 50;
                const totalH = h - 60;
                
                // Kernel Space
                const kernelH = 40;
                const kernel = document.createElementNS("http://www.w3.org/2000/svg", "rect");
                kernel.setAttribute("x", 20);
                kernel.setAttribute("y", startY);
                kernel.setAttribute("width", w - 40);
                kernel.setAttribute("height", kernelH);
                kernel.setAttribute("fill", "#292e42"); // Darker
                kernel.setAttribute("stroke", "#ff9e64");
                kernel.setAttribute("id", "ram-block-0"); // Treated as Kernel block
                g.appendChild(kernel);
                
                const kText = document.createElementNS("http://www.w3.org/2000/svg", "text");
                kText.setAttribute("x", w/2);
                kText.setAttribute("y", startY + 25);
                kText.setAttribute("text-anchor", "middle");
                kText.setAttribute("fill", "#ff9e64");
                kText.setAttribute("font-size", "12");
                kText.textContent = "Kernel Space";
                g.appendChild(kText);

                // User Space
                const userY = startY + kernelH + 10;
                const userH = totalH - kernelH - 10;
                
                const userSpace = document.createElementNS("http://www.w3.org/2000/svg", "rect");
                userSpace.setAttribute("x", 20);
                userSpace.setAttribute("y", userY);
                userSpace.setAttribute("width", w - 40);
                userSpace.setAttribute("height", userH);
                userSpace.setAttribute("fill", "#1f2335");
                userSpace.setAttribute("stroke", "#414868");
                g.appendChild(userSpace);

                // Segments
                this.drawRamSegment(g, 25, userY + 5, w-50, 20, "Text (Code)", "ram-block-1");
                this.drawRamSegment(g, 25, userY + 30, w-50, 20, "Data / BSS", "ram-block-2");
                this.drawRamSegment(g, 25, userY + 55, w-50, 30, "Heap (Dynamic) ⬇", "ram-block-3");
                
                // Stack at bottom
                this.drawRamSegment(g, 25, userY + userH - 35, w-50, 30, "Stack (Local Vars) ⬆", "ram-block-4");
            }
            
            drawRamSegment(g, x, y, w, h, label, id) {
                const rect = document.createElementNS("http://www.w3.org/2000/svg", "rect");
                rect.setAttribute("x", x);
                rect.setAttribute("y", y);
                rect.setAttribute("width", w);
                rect.setAttribute("height", h);
                rect.setAttribute("rx", 2);
                rect.setAttribute("fill", "#24283b");
                rect.setAttribute("stroke", "#565f89");
                rect.setAttribute("id", id);
                
                // Add hover
                rect.onmouseover = (e) => this.showTooltip(e, label);
                rect.onmouseout = () => this.hideTooltip();
                
                g.appendChild(rect);
                
                const text = document.createElementNS("http://www.w3.org/2000/svg", "text");
                text.setAttribute("x", x + w/2);
                text.setAttribute("y", y + h/2 + 4);
                text.setAttribute("text-anchor", "middle");
                text.setAttribute("fill", "#a9b1d6");
                text.setAttribute("font-size", "10");
                text.textContent = label;
                text.style.pointerEvents = "none";
                g.appendChild(text);
            }

            showTooltip(e, text) {
                const tt = document.getElementById('tooltip');
                tt.style.display = 'block';
                tt.textContent = text;
                tt.style.left = (e.pageX + 10) + 'px';
                tt.style.top = (e.pageY + 10) + 'px';
            }
            
            hideTooltip() {
                document.getElementById('tooltip').style.display = 'none';
            }


            drawDiskInternals(g, w, h) {
                 const disk = document.createElementNS("http://www.w3.org/2000/svg", "circle");
                 disk.setAttribute("cx", w/2);
                 disk.setAttribute("cy", h/2 + 10);
                 disk.setAttribute("r", 40);
                 disk.setAttribute("fill", "none");
                 disk.setAttribute("stroke", "#e0af68");
                 disk.setAttribute("stroke-width", "4");
                 g.appendChild(disk);
                 
                 const head = document.createElementNS("http://www.w3.org/2000/svg", "path");
                 head.setAttribute("d", `M ${w/2-50} ${h/2+10} L ${w/2-20} ${h/2+10}`);
                 head.setAttribute("stroke", "#a9b1d6");
                 head.setAttribute("stroke-width", "3");
                 g.appendChild(head);
            }

            createBusSystem() {
                // Simple star or bus topology
                // Center hub
                const hubX = 500;
                const hubY = 300;
                
                const connections = [
                    { to: 'cpu', x: 200, y: 150 }, // Approximation of edge points
                    { to: 'ram', x: 800, y: 150 },
                    { to: 'disk', x: 175, y: 400 },
                    { to: 'gpu', x: 825, y: 400 },
                    { to: 'os', x: 500, y: 400 }
                ];

                // Main System Bus (Horizontal)
                const busY = 300;
                const busStart = 175;
                const busEnd = 825;
                
                const mainBus = document.createElementNS("http://www.w3.org/2000/svg", "line");
                mainBus.setAttribute("x1", busStart);
                mainBus.setAttribute("y1", busY);
                mainBus.setAttribute("x2", busEnd);
                mainBus.setAttribute("y2", busY);
                mainBus.setAttribute("class", "connection-line");
                this.busLayer.appendChild(mainBus);

                // Vertical drops to components
                // CPU
                this.drawBusLine(200, 250, 200, 300);
                // RAM
                this.drawBusLine(800, 250, 800, 300);
                // Disk
                this.drawBusLine(175, 300, 175, 400);
                // GPU
                this.drawBusLine(825, 300, 825, 400);
                // OS
                this.drawBusLine(500, 300, 500, 400);
            }

            drawBusLine(x1, y1, x2, y2) {
                const line = document.createElementNS("http://www.w3.org/2000/svg", "line");
                line.setAttribute("x1", x1);
                line.setAttribute("y1", y1);
                line.setAttribute("x2", x2);
                line.setAttribute("y2", y2);
                line.setAttribute("class", "connection-line");
                this.busLayer.appendChild(line);
            }

            // --- Simulation Control ---

            powerOn() {
                if (this.state !== 'OFF') return;
                this.state = 'BOOTING';
                document.getElementById('btn-power').disabled = true;
                this.updateStateDisplay("Powering On...");
                
                this.runBootSequence();
            }

            async runBootSequence() {
                // 1. Electricity Flow
                this.log("Power button pressed. PSU stabilizing voltages...");
                await this.animatePulse('cpu');
                await this.wait(500);
                
                // 2. BIOS/POST
                this.log("CPU Reset vector accessed. Loading BIOS/UEFI...");
                this.updateStateDisplay("POST (Power-On Self Test)");
                await this.animateDataTransfer('cpu', 'ram', 'BIOS Code'); // Reading ROM maps to RAM space conceptually
                await this.wait(1000);
                
                this.log("POST: Checking Memory...");
                await this.animatePulse('ram');
                await this.wait(500);
                
                this.log("POST: Checking Storage...");
                await this.animatePulse('disk');
                await this.wait(500);
                
                // 3. Bootloader
                this.log("BIOS found bootloader on Disk. Loading into RAM...");
                await this.animateDataTransfer('disk', 'ram', 'Bootloader');
                await this.wait(1000);
                
                // 4. Kernel Load
                this.log("Bootloader loading Kernel...");
                this.updateStateDisplay("Loading OS Kernel");
                await this.animateDataTransfer('disk', 'ram', 'Kernel Image');
                await this.highlightRamBlock(0, '#ff9e64', 'Kernel');
                await this.wait(1000);
                
                // 5. OS Init
                this.log("Kernel initialized. Starting systemd/init...");
                this.state = 'IDLE';
                this.updateStateDisplay("System Ready");
                document.getElementById('btn-php').disabled = false;
                document.getElementById('btn-power').textContent = '🔴 Power Off';
                document.getElementById('btn-power').disabled = false;
                document.getElementById('btn-power').onclick = () => this.powerOff();
            }

            runPHP() {
                if (this.state !== 'IDLE') return;
                this.state = 'RUNNING_PHP';
                document.getElementById('btn-php').disabled = true;
                this.updateStateDisplay("Processing PHP Request");
                
                this.runPHPExecutionFlow();
            }

            async runPHPExecutionFlow() {
                // Scenario: <?php echo 'hello world'; ?>
                
                // 1. Request arrives
                this.log("New HTTP Request: GET /index.php");
                await this.animateDataTransfer('gpu', 'os', 'HTTP Request'); // Network input
                
                // 2. OS creates process
                this.log("OS: fork() -> Creating new process for PHP-FPM");
                const pid = 1001;
                await this.createProcess("php-fpm", pid);
                
                // 3. Scheduler picks process
                this.log("Scheduler: Context Switch to PID 1001");
                this.updateStateDisplay("Context Switching...");
                await this.movePCB(pid, 'cpu'); 
                
                // 4. Load PHP file (Instruction Fetch)
                this.log("CPU: Page Fault! Loading index.php from disk...");
                this.updateStateDisplay("I/O Wait");
                await this.movePCB(pid, 'waiting-queue');
                
                await this.animateDataTransfer('disk', 'ram', 'index.php');
                await this.highlightRamBlock(2, '#9ece6a', 'User: index.php');
                
                this.log("I/O Complete. Moving back to Ready Queue.");
                await this.movePCB(pid, 'ready-queue');
                
                this.log("Scheduler: Resuming PID 1001");
                await this.movePCB(pid, 'cpu');

                // 5. Execution
                this.updateStateDisplay("Executing Code");
                this.log("Zend Engine: Parsing & Compiling...");
                await this.animateProcessing('cpu');
                
                this.log("Zend Engine: Executing Opcodes...");
                this.updateRegisters('0x0040', 'ECHO', '"hello world"', '0x7FF0');
                await this.wait(1000);
                
                // 6. Output
                this.log("Syscall: write(1, ...)");
                await this.animateDataTransfer('cpu', 'ram', 'Output Buffer');
                await this.animateDataTransfer('ram', 'gpu', 'HTTP Response'); 
                
                alert("Output: hello world");
                
                // 7. Termination
                this.log("Process finished. exit(0)");
                this.removeProcess(pid);
                await this.clearRamBlock(2);
                
                this.state = 'IDLE';
                this.updateStateDisplay("System Ready");
                document.getElementById('btn-php').disabled = false;
            }

            powerOff() {
                location.reload(); // Simple reset for now
            }
            
            reset() {
                location.reload();
            }

            // --- Animation Helpers ---
            
            animateDataTransfer(fromId, toId, labelText) {
                return new Promise(resolve => {
                    const start = this.components[fromId];
                    const end = this.components[toId];
                    
                    // Create packet
                    const packet = document.createElementNS("http://www.w3.org/2000/svg", "circle");
                    packet.setAttribute("r", 6);
                    packet.setAttribute("class", "data-packet");
                    this.animLayer.appendChild(packet);
                    
                    // Simple pathing: Start -> Bus -> End
                    // This is simplified. We assume everything connects to the central bus line y=300
                    
                    const duration = 1500 / this.speed;
                    const startTime = performance.now();
                    
                    const animate = (time) => {
                        if (this.isPaused) {
                            requestAnimationFrame(animate);
                            return;
                        }

                        const elapsed = time - startTime;
                        const progress = Math.min(elapsed / duration, 1);
                        
                        // Calculate position
                        // 1. Move Y to bus level (300)
                        // 2. Move X to target X
                        // 3. Move Y to target Y
                        
                        let cx, cy;
                        const busY = 300;
                        
                        // Segment 1: Source to Bus
                        if (progress < 0.33) {
                            const p = progress / 0.33;
                            cx = start.cx;
                            cy = start.cy + (busY - start.cy) * p;
                        }
                        // Segment 2: Across Bus
                        else if (progress < 0.66) {
                            const p = (progress - 0.33) / 0.33;
                            cx = start.cx + (end.cx - start.cx) * p;
                            cy = busY;
                        }
                        // Segment 3: Bus to Target
                        else {
                            const p = (progress - 0.66) / 0.34;
                            cx = end.cx;
                            cy = busY + (end.cy - busY) * p;
                        }
                        
                        packet.setAttribute("cx", cx);
                        packet.setAttribute("cy", cy);
                        
                        if (progress < 1) {
                            requestAnimationFrame(animate);
                        } else {
                            packet.remove();
                            resolve();
                        }
                    };
                    
                    requestAnimationFrame(animate);
                });
            }

            animatePulse(id) {
                return new Promise(resolve => {
                    const el = document.querySelector(`#${id} .component-box`);
                    const originalFill = el.getAttribute("fill") || "#24283b"; // Fallback
                    
                    el.style.fill = "#414868"; // Highlight
                    setTimeout(() => {
                        el.style.fill = "";
                        resolve();
                    }, 300 / this.speed);
                });
            }
            
            animateProcessing(id) {
                return new Promise(resolve => {
                    const el = document.querySelector(`#${id} .component-box`);
                    let count = 0;
                    const interval = setInterval(() => {
                        el.style.fill = count % 2 === 0 ? "#3d59a1" : "";
                        count++;
                        if (count > 5) {
                            clearInterval(interval);
                            el.style.fill = "";
                            resolve();
                        }
                    }, 200 / this.speed);
                });
            }

            highlightRamBlock(index, color, text) {
                const block = document.getElementById(`ram-block-${index}`);
                if (block) {
                    block.setAttribute("fill", color);
                    // Add text label if needed
                }
            }
            
            clearRamBlock(index) {
                const block = document.getElementById(`ram-block-${index}`);
                if (block) {
                    block.setAttribute("fill", "#292e42");
                }
            }

            createProcess(name, pid) {
                return new Promise(resolve => {
                    this.updateStateDisplay(`Creating Process: ${name} (PID: ${pid})`);
                    
                    // Create PCB Visual
                    const pcb = document.createElementNS("http://www.w3.org/2000/svg", "g");
                    pcb.setAttribute("id", `pcb-${pid}`);
                    pcb.setAttribute("transform", "translate(0, 0)"); 
                    
                    const rect = document.createElementNS("http://www.w3.org/2000/svg", "rect");
                    rect.setAttribute("width", 80);
                    rect.setAttribute("height", 20);
                    rect.setAttribute("rx", 4);
                    rect.setAttribute("fill", "#f7768e");
                    rect.setAttribute("stroke", "#ff9e64");
                    pcb.appendChild(rect);
                    
                    const text = document.createElementNS("http://www.w3.org/2000/svg", "text");
                    text.setAttribute("x", 40);
                    text.setAttribute("y", 14);
                    text.setAttribute("text-anchor", "middle");
                    text.setAttribute("fill", "#1a1b26");
                    text.setAttribute("font-size", "10");
                    text.setAttribute("font-weight", "bold");
                    text.textContent = `${name}:${pid}`;
                    pcb.appendChild(text);

                    // Add to Ready Queue
                    const queue = document.getElementById('ready-queue');
                    const count = queue.childElementCount - 2; 
                    pcb.setAttribute("transform", `translate(${10 + count * 90}, 5)`);
                    
                    queue.appendChild(pcb);
                    
                    this.log(`OS: Process ${pid} created and added to Ready Queue.`);
                    
                    // Update Panel
                    const queueDisplay = document.getElementById('process-queue-display');
                    queueDisplay.innerHTML = `
                        Ready: [${name}(${pid})]<br>
                        Running: -<br>
                        Waiting: []
                    `;
                    
                    setTimeout(resolve, 500);
                });
            }

            async movePCB(pid, targetId) {
                const pcb = document.getElementById(`pcb-${pid}`);
                if (!pcb) return;

                const target = document.getElementById(targetId);
                
                const pcbRect = pcb.getBoundingClientRect();
                const targetRect = target.getBoundingClientRect();
                const svgRect = this.svg.getBoundingClientRect();
                
                // Convert to SVG coordinates
                const startX = pcbRect.left - svgRect.left;
                const startY = pcbRect.top - svgRect.top;
                const endX = targetRect.left - svgRect.left + 10; 
                const endY = targetRect.top - svgRect.top + 5;

                // Move to animation layer
                this.animLayer.appendChild(pcb);
                pcb.setAttribute("transform", `translate(${startX}, ${startY})`);
                
                return new Promise(resolve => {
                    const duration = 1000 / this.speed;
                    const startTime = performance.now();
                    
                    const animate = (time) => {
                         if (this.isPaused) {
                            requestAnimationFrame(animate);
                            return;
                        }
                        const elapsed = time - startTime;
                        const progress = Math.min(elapsed / duration, 1);
                        
                        const currX = startX + (endX - startX) * progress;
                        const currY = startY + (endY - startY) * progress;
                        
                        pcb.setAttribute("transform", `translate(${currX}, ${currY})`);
                        
                        if (progress < 1) {
                            requestAnimationFrame(animate);
                        } else {
                            if (targetId.includes('queue')) {
                                const count = target.childElementCount - 2;
                                target.appendChild(pcb);
                                pcb.setAttribute("transform", `translate(${10 + count * 90}, 5)`);
                            } else if (targetId.includes('cpu')) {
                                // Keep near CPU for visualization
                                // We'll just leave it in animLayer but positioned correctly or append to cpu group
                                // Ideally, append to CPU group but need relative coords. 
                                // For now, keep in animLayer is safest for visual consistency
                            }
                            resolve();
                        }
                    };
                    requestAnimationFrame(animate);
                });
            }
            
            removeProcess(pid) {
                const pcb = document.getElementById(`pcb-${pid}`);
                if (pcb) pcb.remove();
                
                const queueDisplay = document.getElementById('process-queue-display');
                queueDisplay.innerHTML = `
                    Ready: []<br>
                    Running: -<br>
                    Waiting: []
                `;
            }

            updateRegisters(pc, ir, ax, sp) {
                const el = document.getElementById('cpu-registers');
                el.innerHTML = `
                    PC: ${pc}<br>
                    IR: ${ir}<br>
                    AX: ${ax}<br>
                    SP: ${sp}
                `;
            }

            updateStateDisplay(text) {
                document.getElementById('current-state-display').textContent = text;
            }

            wait(ms) {
                return new Promise(resolve => setTimeout(resolve, ms / this.speed));
            }
            
            setSpeed(val) {
                this.speed = parseFloat(val);
            }
            
            togglePause() {
                this.isPaused = !this.isPaused;
            }
        }

        const app = new SystemApp();
    </script>
</body>
</html>
