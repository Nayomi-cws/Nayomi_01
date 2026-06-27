# Nayomi_01
01
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>像素大冒险 | Pixel Adventure</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; user-select: none; -webkit-user-select: none; touch-action: none; }
        body {
            background: #1a1a2e;
            color: #fff;
            font-family: 'Segoe UI', sans-serif;
            height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            overflow: hidden;
        }
        #game-container {
            position: relative;
            width: min(400px, 95vw);
            height: min(600px, 80vh);
            background: #16213e;
            border: 2px solid #0f3460;
            overflow: hidden;
        }
        canvas { display: block; width: 100%; height: 100%; }
        
        /* 顶部HUD */
        #hud {
            position: absolute; top: 10px; left: 10px; right: 10px;
            display: flex; justify-content: space-between;
            font-size: 1.2rem; font-weight: bold;
            text-shadow: 0 0 5px rgba(0,0,0,0.8);
            z-index: 5; pointer-events: none;
        }
        .timer { color: #e94560; }
        .level { color: #0f3460; background: #fff; padding: 0 8px; border-radius: 4px; }

        /* 虚拟按键 */
        .controls {
            position: absolute; bottom: 20px; left: 0; right: 0;
            display: flex; justify-content: space-between;
            padding: 0 20px; z-index: 5;
        }
        .btn-group { display: flex; gap: 15px; }
        .ctrl-btn {
            width: 60px; height: 60px;
            background: rgba(255,255,255,0.15);
            border: 2px solid rgba(255,255,255,0.3);
            border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            font-size: 1.5rem; color: #fff;
            backdrop-filter: blur(4px);
        }
        .ctrl-btn:active { background: rgba(255,255,255,0.4); transform: scale(0.95); }
        .jump-btn { width: 80px; height: 80px; font-size: 2rem; border-color: #e94560; color: #e94560; }

        /* 菜单/结算界面 */
        #menu {
            position: absolute; top: 0; left: 0; right: 0; bottom: 0;
            background: rgba(26, 26, 46, 0.95);
            display: flex; flex-direction: column;
            align-items: center; justify-content: center;
            z-index: 10; text-align: center;
        }
        #menu h1 { font-size: 2rem; margin-bottom: 10px; color: #e94560; }
        #menu p { margin-bottom: 20px; color: #aaa; font-size: 0.9rem; }
        
        .char-select {
            display: flex; gap: 10px; margin-bottom: 30px; flex-wrap: wrap; justify-content: center;
        }
        .char-card {
            width: 60px; height: 60px;
            background: #0f3460; border: 2px solid #16213e;
            border-radius: 8px; display: flex; align-items: center; justify-content: center;
            font-size: 1.8rem; cursor: pointer; transition: 0.2s;
        }
        .char-card.active { border-color: #e94560; box-shadow: 0 0 15px #e94560; transform: scale(1.1); }
        .char-card.locked { opacity: 0.4; cursor: not-allowed; filter: grayscale(1); }

        .action-btn {
            padding: 15px 40px;
            background: #e94560; border: none; border-radius: 30px;
            color: #fff; font-size: 1.2rem; font-weight: bold;
            cursor: pointer; box-shadow: 0 5px 20px rgba(233, 69, 96, 0.4);
        }
        .action-btn:active { transform: translateY(2px); }
    </style>
</head>
<body>

<div id="game-container">
    <canvas id="gameCanvas"></canvas>
    
    <div id="hud">
        <div class="level">关卡 <span id="levelNum">1</span></div>
        <div class="timer">⏱️ <span id="timeLeft">60</span>s</div>
    </div>

    <div class="controls">
        <div class="btn-group">
            <div class="ctrl-btn" id="btnLeft">◀</div>
            <div class="ctrl-btn" id="btnRight">▶</div>
        </div>
        <div class="btn-group">
            <div class="ctrl-btn jump-btn" id="btnJump">▲</div>
        </div>
    </div>

    <div id="menu">
        <h1 id="menuTitle">像素大冒险</h1>
        <p id="menuMsg">选择你的角色，在60秒内到达终点！</p>
        <div class="char-select" id="charSelect"></div>
        <button class="action-btn" id="actionBtn" onclick="handleAction()">开始冒险</button>
    </div>
</div>

<script>
    // --- 游戏配置 ---
    const CHARACTERS = [
        { id: 0, name: '勇者', emoji: '🧑‍🦰', color: '#e94560', unlocked: true },
        { id: 1, name: '忍者', emoji: '🥷', color: '#0f3460', unlocked: false },
        { id: 2, name: '机器人', emoji: '🤖', color: '#00b4d8', unlocked: false },
        { id: 3, name: '外星人', emoji: '👽', color: '#06d6a0', unlocked: false },
        { id: 4, name: '幽灵', emoji: '👻', color: '#fff', unlocked: false }
    ];

    const GRAVITY = 0.6;
    const JUMP_FORCE = -12;
    const MOVE_SPEED = 5;
    const LEVEL_TIME = 60; // 每关60秒

    // --- 状态管理 ---
    let canvas, ctx;
    let gameState = 'MENU'; // MENU, PLAYING, WIN, LOSE
    let currentLevel = 1;
    let selectedChar = 0;
    let timeLeft = LEVEL_TIME;
    let timerInterval = null;
    let keys = { left: false, right: false, jump: false };
    
    // 玩家对象
    let player = { x: 50, y: 0, w: 30, h: 30, vx: 0, vy: 0, onGround: false };
    
    // 关卡数据 (简单生成)
    let platforms = [];
    let goal = { x: 0, y: 0, w: 40, h: 40 };

    // --- 初始化 ---
    window.onload = () => {
        canvas = document.getElementById('gameCanvas');
        ctx = canvas.getContext('2d');
        resizeCanvas();
        window.addEventListener('resize', resizeCanvas);
        
        // 加载存档
        const saved = localStorage.getItem('pixelAdventureSave');
        if (saved) {
            const data = JSON.parse(saved);
            data.unlocked.forEach(id => CHARACTERS[id].unlocked = true);
            currentLevel = data.level;
        }

        renderMenu();
        setupControls();
        requestAnimationFrame(loop);
    };

    function resizeCanvas() {
        const container = document.getElementById('game-container');
        canvas.width = container.clientWidth;
        canvas.height = container.clientHeight;
    }

    // --- 菜单与角色选择 ---
    function renderMenu() {
        const selectDiv = document.getElementById('charSelect');
        selectDiv.innerHTML = '';
        CHARACTERS.forEach((char, idx) => {
            const card = document.createElement('div');
            card.className = `char-card ${idx === selectedChar ? 'active' : ''} ${!char.unlocked ? 'locked' : ''}`;
            card.textContent = char.unlocked ? char.emoji : '🔒';
            card.onclick = () => {
                if (char.unlocked) {
                    selectedChar = idx;
                    renderMenu();
                }
            };
            selectDiv.appendChild(card);
        });

        const title = document.getElementById('menuTitle');
        const msg = document.getElementById('menuMsg');
        const btn = document.getElementById('actionBtn');

        if (gameState === 'MENU') {
            title.textContent = '像素大冒险';
            msg.textContent = `第 ${currentLevel} 关 | 60秒内到达终点 🚩`;
            btn.textContent = '开始冒险';
        } else if (gameState === 'WIN') {
            title.textContent = '🎉 过关！';
            const newChar = CHARACTERS[currentLevel];
            if (newChar && !newChar.unlocked) {
                newChar.unlocked = true;
                msg.innerHTML = `解锁新角色：${newChar.emoji} ${newChar.name}`;
                saveGame();
            } else {
                msg.textContent = '准备进入下一关！';
            }
            btn.textContent = '下一关';
        } else if (gameState === 'LOSE') {
            title.textContent = '⏱️ 时间到！';
            msg.textContent = '别灰心，再试一次！';
            btn.textContent = '重新挑战';
        }
    }

    function handleAction() {
        if (gameState === 'MENU') startLevel();
        else if (gameState === 'WIN') {
            currentLevel++;
            saveGame();
            startLevel();
        }
        else if (gameState === 'LOSE') startLevel();
    }

    function saveGame() {
        const unlocked = CHARACTERS.filter(c => c.unlocked).map(c => c.id);
        localStorage.setItem('pixelAdventureSave', JSON.stringify({ level: currentLevel, unlocked }));
    }

    // --- 关卡生成 ---
    function startLevel() {
        gameState = 'PLAYING';
        document.getElementById('menu').style.display = 'none';
        timeLeft = LEVEL_TIME;
        document.getElementById('levelNum').textContent = currentLevel;
        document.getElementById('timeLeft').textContent = timeLeft;
        
        // 重置玩家
        player.x = 50;
        player.y = canvas.height - 100;
        player.vx = 0;
        player.vy = 0;
        player.onGround = false;

        // 生成平台 (难度随关卡增加)
        platforms = [];
        const groundH = 40;
        // 地面
        platforms.push({ x: 0, y: canvas.height - groundH, w: canvas.width, h: groundH, color: '#0f3460' });
        
        // 随机平台
        const platCount = 5 + currentLevel;
        const gap = (canvas.height - 150) / platCount;
        for (let i = 0; i < platCount; i++) {
            const w = 60 + Math.random() * 40;
            const x = Math.random() * (canvas.width - w);
            const y = canvas.height - groundH - (i + 1) * gap;
            platforms.push({ x, y, w, h: 15, color: '#533483' });
        }

        // 终点
        goal.x = canvas.width - 60;
        goal.y = canvas.height - groundH - 40;
        goal.w = 40;
        goal.h = 40;

        // 启动计时器
        clearInterval(timerInterval);
        timerInterval = setInterval(() => {
            if (gameState !== 'PLAYING') return;
            timeLeft--;
            document.getElementById('timeLeft').textContent = timeLeft;
            if (timeLeft <= 0) {
                gameState = 'LOSE';
                endGame();
            }
        }, 1000);
    }

    function endGame() {
        clearInterval(timerInterval);
        document.getElementById('menu').style.display = 'flex';
        renderMenu();
    }

    // --- 核心循环 ---
    function loop() {
        if (gameState === 'PLAYING') {
            update();
            draw();
        }
        requestAnimationFrame(loop);
    }

    function update() {
        // 移动
        if (keys.left) player.vx = -MOVE_SPEED;
        else if (keys.right) player.vx = MOVE_SPEED;
        else player.vx = 0;

        // 跳跃
        if (keys.jump && player.onGround) {
            player.vy = JUMP_FORCE;
            player.onGround = false;
        }

        // 物理
        player.vy += GRAVITY;
        player.x += player.vx;
        player.y += player.vy;

        // 边界
        if (player.x < 0) player.x = 0;
        if (player.x + player.w > canvas.width) player.x = canvas.width - player.w;

        // 平台碰撞
        player.onGround = false;
        platforms.forEach(p => {
            if (player.x < p.x + p.w && player.x + player.w > p.x &&
                player.y + player.h > p.y && player.y + player.h < p.y + p.h + 10 &&
                player.vy >= 0) {
                player.y = p.y - player.h;
                player.vy = 0;
                player.onGround = true;
            }
        });

        // 掉落死亡
        if (player.y > canvas.height + 50) {
            gameState = 'LOSE';
            endGame();
        }

        // 终点检测
        if (player.x < goal.x + goal.w && player.x + player.w > goal.x &&
            player.y < goal.y + goal.h && player.y + player.h > goal.y) {
            gameState = 'WIN';
            endGame();
        }
    }

    function draw() {
        // 清屏
        ctx.fillStyle = '#16213e';
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        // 画平台
        platforms.forEach(p => {
            ctx.fillStyle = p.color;
            ctx.fillRect(p.x, p.y, p.w, p.h);
        });

        // 画终点
        ctx.fillStyle = '#e94560';
        ctx.fillRect(goal.x, goal.y, goal.w, goal.h);
        ctx.fillStyle = '#fff';
        ctx.font = '20px Arial';
        ctx.textAlign = 'center';
        ctx.fillText('🚩', goal.x + goal.w/2, goal.y + goal.h/2 + 7);

        // 画玩家
        const charData = CHARACTERS[selectedChar];
        ctx.fillStyle = charData.color;
        ctx.fillRect(player.x, player.y, player.w, player.h);
        ctx.font = '20px Arial';
        ctx.textAlign = 'center';
        ctx.fillText(charData.emoji, player.x + player.w/2, player.y + player.h/2 + 7);
    }

    // --- 操控系统 ---
    function setupControls() {
        // 键盘
        window.addEventListener('keydown', e => {
            if (e.key === 'ArrowLeft' || e.key === 'a') keys.left = true;
            if (e.key === 'ArrowRight' || e.key === 'd') keys.right = true;
            if (e.key === 'ArrowUp' || e.key === 'w' || e.key === ' ') keys.jump = true;
        });
        window.addEventListener('keyup', e => {
            if (e.key === 'ArrowLeft' || e.key === 'a') keys.left = false;
            if (e.key === 'ArrowRight' || e.key === 'd') keys.right = false;
            if (e.key === 'ArrowUp' || e.key === 'w' || e.key === ' ') keys.jump = false;
        });

        // 触屏按钮
        const bindBtn = (id, key) => {
            const el = document.getElementById(id);
            el.addEventListener('touchstart', e => { e.preventDefault(); keys[key] = true; });
            el.addEventListener('touchend', e => { e.preventDefault(); keys[key] = false; });
            el.addEventListener('mousedown', e => { keys[key] = true; });
            el.addEventListener('mouseup', e => { keys[key] = false; });
        };
        bindBtn('btnLeft', 'left');
        bindBtn('btnRight', 'right');
        bindBtn('btnJump', 'jump');
    }
</script>
</body>
</html>
