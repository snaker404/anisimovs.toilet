<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GRAND THEFT 2D — Розыск и полиция</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Courier New', Courier, monospace;
        }

        body {
            background-color: #111;
            overflow: hidden;
            color: white;
            user-select: none;
            width: 100vw;
            height: 100vh;
        }

        canvas {
            display: block;
            width: 100%;
            height: 100%;
            cursor: crosshair;
            outline: none;
        }

        /* Главное меню в ретро-стиле GTA 1 */
        #menu {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle, #2a2a2a 0%, #0d0d0d 100%);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 20px;
            z-index: 10;
        }

        #menu h1 {
            font-size: clamp(36px, 8vw, 68px);
            color: #ffcc00;
            text-shadow: 4px 4px 0px #cc0000, 7px 7px 0px #000;
            margin-bottom: 12px;
            letter-spacing: 5px;
        }

        #menu p {
            color: #bbb;
            margin-bottom: 36px;
            font-size: clamp(14px, 2.5vw, 18px);
            letter-spacing: 1px;
        }

        .menu-actions {
            display: flex;
            flex-wrap: wrap;
            gap: 18px;
            justify-content: center;
        }

        .btn {
            padding: 16px 40px;
            font-size: clamp(18px, 3vw, 22px);
            font-weight: bold;
            color: #111;
            background-color: #ffcc00;
            border: 4px solid #fff;
            border-radius: 6px;
            box-shadow: 0 6px 0 #997a00, 0 10px 24px rgba(0, 0, 0, 0.6);
            cursor: pointer;
            text-transform: uppercase;
            transition: transform 0.1s, background-color 0.2s, box-shadow 0.1s;
        }

        .btn:hover {
            background-color: #ffaa00;
            transform: translateY(-2px);
            box-shadow: 0 8px 0 #997a00, 0 14px 28px rgba(0, 0, 0, 0.7);
        }

        .btn:active {
            transform: translateY(4px);
            box-shadow: 0 2px 0 #997a00, 0 4px 10px rgba(0, 0, 0, 0.5);
        }

        .btn-secondary {
            background-color: #ef4444;
            color: #fff;
            box-shadow: 0 6px 0 #991b1b, 0 10px 24px rgba(0, 0, 0, 0.6);
        }

        .btn-secondary:hover {
            background-color: #dc2626;
            box-shadow: 0 8px 0 #991b1b, 0 14px 28px rgba(0, 0, 0, 0.7);
        }

        /* Подсказка управления в левом верхнем углу */
        #hud {
            position: absolute;
            top: 20px;
            left: 20px;
            display: none;
            background: rgba(12, 14, 18, 0.82);
            padding: 12px 16px;
            border-left: 4px solid #ffcc00;
            border-radius: 4px;
            font-size: 13px;
            line-height: 1.55;
            pointer-events: none;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.45);
            z-index: 5;
        }

        #hud b {
            color: #ffcc00;
            font-size: 14px;
        }

        /* Кнопка возврата в меню в правом верхнем углу */
        #menuBtn {
            position: absolute;
            top: 20px;
            right: 20px;
            display: none;
            padding: 8px 14px;
            font-size: 14px;
            font-weight: bold;
            color: #111;
            background-color: #ffcc00;
            border: 2px solid #fff;
            border-radius: 4px;
            box-shadow: 0 3px 0 #997a00;
            cursor: pointer;
            z-index: 5;
            transition: background-color 0.15s, transform 0.1s;
        }

        #menuBtn:hover {
            background-color: #ffaa00;
        }

        #menuBtn:active {
            transform: translateY(2px);
        }

        /* Счетчик денег, здоровья, розыска и статуса транспорта */
        #stats {
            position: absolute;
            top: 20px;
            right: 155px;
            display: none;
            background: rgba(12, 14, 18, 0.88);
            padding: 10px 16px;
            border-right: 4px solid #44dd66;
            border-radius: 4px;
            text-align: right;
            pointer-events: none;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.45);
            z-index: 5;
            min-width: 196px;
        }

        #moneyDisplay {
            color: #44dd66;
            font-size: 22px;
            font-weight: bold;
            text-shadow: 2px 2px 0 #000;
            letter-spacing: 1px;
        }

        #healthWrap {
            margin-top: 5px;
            margin-bottom: 5px;
            display: flex;
            align-items: center;
            justify-content: flex-end;
            gap: 8px;
        }

        #healthLabel {
            font-size: 11px;
            color: #f87171;
            font-weight: bold;
        }

        #healthBarBg {
            width: 108px;
            height: 9px;
            background: #27272a;
            border: 1px solid #52525b;
            border-radius: 2px;
            overflow: hidden;
        }

        #healthBarFill {
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, #dc2626, #ef4444);
            transition: width 0.12s ease-out;
        }

        #wantedStars {
            font-size: 18px;
            letter-spacing: 3px;
            margin: 3px 0;
            line-height: 1.1;
            text-shadow: 1px 1px 0 #000;
        }

        #evadeWrap {
            display: none;
            margin-top: 4px;
            margin-bottom: 4px;
        }

        #evadeLabel {
            font-size: 10px;
            font-weight: bold;
            color: #93c5fd;
            letter-spacing: 0.5px;
            margin-bottom: 2px;
        }

        #evadeBarBg {
            width: 100%;
            height: 6px;
            background: #1e293b;
            border: 1px solid #475569;
            border-radius: 2px;
            overflow: hidden;
        }

        #evadeBarFill {
            width: 0%;
            height: 100%;
            background: linear-gradient(90deg, #3b82f6, #60a5fa);
            transition: width 0.08s linear;
        }

        #modeDisplay {
            color: #ffcc00;
            font-size: 12px;
            margin-top: 3px;
            text-transform: uppercase;
        }
    </style>
</head>
<body>

    <!-- Главное меню -->
    <div id="menu">
        <h1>GRAND THEFT 2D</h1>
        <p>Классический вид сверху • Город, свидетели, розыск и погоня полиции</p>
        <div class="menu-actions">
            <button class="btn" id="startBtn">Начать игру</button>
            <button class="btn btn-secondary" id="restartBtn" style="display: none;">Заново</button>
        </div>
    </div>

    <!-- Подсказка управления -->
    <div id="hud">
        <b>УПРАВЛЕНИЕ:</b><br>
        [Мышь] — Взгляд и прицел<br>
        [W A S D / ↑↓←→] — Движение / Газ и руль<br>
        [Shift] — Бег / Ручник (дрифт в авто)<br>
        [F / Enter] — Сесть / Выйти из машины<br>
        [ESC] — В главное меню
    </div>

    <!-- Статус денег, здоровья, звезд розыска и транспорта -->
    <div id="stats">
        <div id="moneyDisplay">$000000</div>
        <div id="healthWrap">
            <span id="healthLabel">HP 100</span>
            <div id="healthBarBg">
                <div id="healthBarFill"></div>
            </div>
        </div>
        <div id="wantedStars">☆☆☆☆☆</div>
        <div id="evadeWrap">
            <div id="evadeLabel">СКРЫТИЕ ОТ ПОГОНИ</div>
            <div id="evadeBarBg">
                <div id="evadeBarFill"></div>
            </div>
        </div>
        <div id="modeDisplay">Пешком</div>
    </div>

    <!-- Кнопка возврата в меню -->
    <button id="menuBtn">Меню [ESC]</button>

    <!-- Игровое поле -->
    <canvas id="gameCanvas" tabindex="0"></canvas>

    <script>
        (function () {
            const canvas = document.getElementById('gameCanvas');
            const ctx = canvas.getContext('2d');
            const menu = document.getElementById('menu');
            const hud = document.getElementById('hud');
            const stats = document.getElementById('stats');
            const moneyDisplay = document.getElementById('moneyDisplay');
            const healthLabel = document.getElementById('healthLabel');
            const healthBarFill = document.getElementById('healthBarFill');
            const wantedStarsEl = document.getElementById('wantedStars');
            const evadeWrap = document.getElementById('evadeWrap');
            const evadeBarFill = document.getElementById('evadeBarFill');
            const modeDisplay = document.getElementById('modeDisplay');
            const startBtn = document.getElementById('startBtn');
            const restartBtn = document.getElementById('restartBtn');
            const menuBtn = document.getElementById('menuBtn');

            // Состояние игры: 'MENU' или 'PLAYING'
            let gameState = 'MENU';
            let hasStartedOnce = false;
            let playerMoney = 0;

            // Система розыска и ухода от полиции
            let wantedLevel = 0;          // 0..5 звезд
            let evadeProgress = 0;        // 0..1 (1 = звезды полностью спадают)
            let isEvading = false;        // Игрок вне поля зрения и дистанции поиска полиции
            let sirenTick = 0;
            let policeSpawnCooldown = 0;

            const EVADE_DURATION_FRAMES = 420; // 7 секунд вне видимости копов (60 FPS)
            const POLICE_SPOT_RADIUS = 680;    // Радиус обнаружения игрока полицией

            // Конфигурация игрового мира (2400x2400 пикселей)
            const ROAD_CENTERS = [150, 675, 1200, 1725, 2250];
            const ROAD_HALF_WIDTH = 90;
            const LANE_OFFSET = 38;

            const world = {
                width: 2400,
                height: 2400,
                roadWidth: ROAD_HALF_WIDTH * 2,
                sidewalkWidth: 32
            };

            const roadX = ROAD_CENTERS;
            const roadY = ROAD_CENTERS;

            // Векторы направлений по сетке перекрестков: 0=Вправо, 1=Вниз, 2=Влево, 3=Вверх
            const DIR_VECTORS = [
                { dx: 1, dy: 0, angle: 0 },
                { dx: 0, dy: 1, angle: Math.PI / 2 },
                { dx: -1, dy: 0, angle: Math.PI },
                { dx: 0, dy: -1, angle: -Math.PI / 2 }
            ];

            // Массивы городских объектов
            const blocks = [];
            const buildings = [];
            const parks = [];

            // Сущности трафика, пешеходов, следов и денег
            const cars = [];
            const pedestrians = [];
            const skidMarks = [];
            const splatters = [];
            const moneyPickups = [];

            // Генерация кварталов, парков со скамейками и 2.5D-зданий
            function generateCity() {
                blocks.length = 0;
                buildings.length = 0;
                parks.length = 0;

                const roofPalettes = [
                    { wall: '#4b443c', roof: '#6e6459', trim: '#85796c', detail: '#524a42' },
                    { wall: '#3c454f', roof: '#566373', trim: '#6d7c8f', detail: '#434d59' },
                    { wall: '#543b38', roof: '#7a5551', trim: '#946863', detail: '#5e403d' },
                    { wall: '#46464a', roof: '#636369', trim: '#7a7a82', detail: '#4b4b50' },
                    { wall: '#4f4837', roof: '#73684f', trim: '#8c7f61', detail: '#59503d' }
                ];

                for (let ix = 0; ix < roadX.length - 1; ix++) {
                    for (let iy = 0; iy < roadY.length - 1; iy++) {
                        const bx = roadX[ix] + ROAD_HALF_WIDTH;
                        const by = roadY[iy] + ROAD_HALF_WIDTH;
                        const bw = (roadX[ix + 1] - ROAD_HALF_WIDTH) - bx;
                        const bh = (roadY[iy + 1] - ROAD_HALF_WIDTH) - by;

                        if (bw <= 60 || bh <= 60) continue;

                        blocks.push({ x: bx, y: by, w: bw, h: bh });

                        const pad = world.sidewalkWidth;
                        const innerX = bx + pad;
                        const innerY = by + pad;
                        const innerW = bw - pad * 2;
                        const innerH = bh - pad * 2;

                        if (innerW <= 20 || innerH <= 20) continue;

                        // Два квартала превращаем в зеленые городские парки
                        if ((ix === 1 && iy === 1) || (ix === 2 && iy === 2)) {
                            parks.push({ x: innerX, y: innerY, w: innerW, h: innerH });
                            continue;
                        }

                        const gap = 14;
                        const splitX = innerW > 200;
                        const splitY = innerH > 200;

                        const cols = splitX ? 2 : 1;
                        const rows = splitY ? 2 : 1;
                        const cellW = (innerW - gap * (cols - 1)) / cols;
                        const cellH = (innerH - gap * (rows - 1)) / rows;

                        for (let cx = 0; cx < cols; cx++) {
                            for (let cy = 0; cy < rows; cy++) {
                                const paletteIndex = (ix * 7 + iy * 13 + cx * 3 + cy * 5) % roofPalettes.length;
                                const heightFactor = 0.048 + ((ix + iy + cx + cy) % 4) * 0.018;
                                const bldX = innerX + cx * (cellW + gap);
                                const bldY = innerY + cy * (cellH + gap);

                                const details = [];
                                if (cellW > 75 && cellH > 75) {
                                    details.push({
                                        type: 'vent',
                                        rx: 0.18 + ((cx + iy) % 3) * 0.14,
                                        ry: 0.18 + ((cy + ix) % 3) * 0.14,
                                        rw: 0.22,
                                        rh: 0.22
                                    });
                                    if ((ix + cy) % 2 === 0) {
                                        details.push({
                                            type: 'hatch',
                                            rx: 0.58,
                                            ry: 0.56,
                                            rw: 0.22,
                                            rh: 0.22
                                        });
                                    }
                                }

                                buildings.push({
                                    x: bldX,
                                    y: bldY,
                                    w: cellW,
                                    h: cellH,
                                    palette: roofPalettes[paletteIndex],
                                    heightFactor: heightFactor,
                                    details: details
                                });
                            }
                        }
                    }
                }
            }
            generateCity();

            // Параметры игрока
            const player = {
                x: 675,
                y: 675,
                vx: 0,
                vy: 0,
                radius: 14,
                angle: -Math.PI / 2,
                walkSpeed: 1.75,
                runSpeed: 3.15,
                accel: 0.28,
                health: 100,
                maxHealth: 100,
                invulnTimer: 0,
                color: '#ffcc00',
                stepPhase: 0,
                inCar: null,
                nearestCar: null
            };

            // Типы автомобилей (полицейские крузеры сбалансированы по скорости, чтобы от них можно было уйти)
            const CAR_TYPES = [
                {
                    name: 'Седан',
                    w: 54,
                    h: 28,
                    maxSpeed: 7.6,
                    reverseSpeed: 3.2,
                    accel: 0.17,
                    turnSpeed: 0.050,
                    grip: 0.90,
                    colors: ['#2b6cb0', '#c53030', '#2f855a', '#d69e2e', '#718096', '#805ad5']
                },
                {
                    name: 'Спорткар',
                    w: 56,
                    h: 27,
                    maxSpeed: 9.4,
                    reverseSpeed: 3.8,
                    accel: 0.23,
                    turnSpeed: 0.056,
                    grip: 0.87,
                    colors: ['#e53e3e', '#dd6b20', '#ecc94b', '#3182ce', '#f7fafc']
                },
                {
                    name: 'Такси',
                    w: 54,
                    h: 28,
                    maxSpeed: 7.9,
                    reverseSpeed: 3.4,
                    accel: 0.18,
                    turnSpeed: 0.051,
                    grip: 0.90,
                    isTaxi: true,
                    colors: ['#f6ad55']
                },
                {
                    name: 'Полиция',
                    w: 56,
                    h: 28,
                    maxSpeed: 5.5,
                    reverseSpeed: 2.8,
                    accel: 0.13,
                    turnSpeed: 0.048,
                    grip: 0.91,
                    isPolice: true,
                    colors: ['#1a202c']
                },
                {
                    name: 'Фургон',
                    w: 64,
                    h: 31,
                    maxSpeed: 6.4,
                    reverseSpeed: 2.8,
                    accel: 0.13,
                    turnSpeed: 0.040,
                    grip: 0.93,
                    isVan: true,
                    colors: ['#edf2f7', '#4a5568', '#2b6cb0', '#744210']
                }
            ];

            // Проверка прямой видимости между двумя точками (не перекрывается ли зданиями)
            function hasLineOfSight(x1, y1, x2, y2) {
                const dist = Math.hypot(x2 - x1, y2 - y1);
                const steps = Math.max(2, Math.ceil(dist / 24));
                for (let s = 1; s < steps; s++) {
                    const t = s / steps;
                    const px = x1 + (x2 - x1) * t;
                    const py = y1 + (y2 - y1) * t;
                    for (let i = 0; i < buildings.length; i++) {
                        const b = buildings[i];
                        if (px >= b.x && px <= b.x + b.w && py >= b.y && py <= b.y + b.h) {
                            return false;
                        }
                    }
                }
                return true;
            }

            // Возвращает список допустимых направлений движения из узла (ix, iy) без выхода за границы [0..4]
            function getValidDirections(ix, iy, currentDir) {
                const maxIdx = ROAD_CENTERS.length - 1;
                const oppositeDir = (currentDir + 2) % 4;
                const allValid = [];

                if (ix < maxIdx) allValid.push(0); // Вправо
                if (iy < maxIdx) allValid.push(1); // Вниз
                if (ix > 0) allValid.push(2);      // Влево
                if (iy > 0) allValid.push(3);      // Вверх

                const nonUturn = allValid.filter((d) => d !== oppositeDir);
                return nonUturn.length > 0 ? nonUturn : allValid;
            }

            // Вычисляет мировые координаты центра полосы при движении в направлении dir от узла (ix, iy)
            function getLanePosition(ix, iy, dir, alongOffset) {
                const cx = ROAD_CENTERS[ix];
                const cy = ROAD_CENTERS[iy];
                if (dir === 0) return { x: cx + alongOffset, y: cy + LANE_OFFSET };
                if (dir === 1) return { x: cx - LANE_OFFSET, y: cy + alongOffset };
                if (dir === 2) return { x: cx - alongOffset, y: cy - LANE_OFFSET };
                return { x: cx + LANE_OFFSET, y: cy - alongOffset };
            }

            // Возврат AI-машины на ближайшую безопасную внутреннюю полосу
            function snapCarToValidRoute(car) {
                let bestIx = 1;
                let bestIy = 1;
                let bestDist = Infinity;

                for (let ix = 0; ix < ROAD_CENTERS.length; ix++) {
                    for (let iy = 0; iy < ROAD_CENTERS.length; iy++) {
                        const d = Math.hypot(car.x - ROAD_CENTERS[ix], car.y - ROAD_CENTERS[iy]);
                        if (d < bestDist) {
                            bestDist = d;
                            bestIx = ix;
                            bestIy = iy;
                        }
                    }
                }

                const validDirs = getValidDirections(bestIx, bestIy, 0);
                const dir = validDirs[Math.floor(Math.random() * validDirs.length)];
                const vec = DIR_VECTORS[dir];
                const tx = bestIx + vec.dx;
                const ty = bestIy + vec.dy;
                const nextValid = getValidDirections(tx, ty, dir);
                const nextDir = nextValid[Math.floor(Math.random() * nextValid.length)];

                const pos = getLanePosition(bestIx, bestIy, dir, 105);
                car.ix = bestIx;
                car.iy = bestIy;
                car.tx = tx;
                car.ty = ty;
                car.dir = dir;
                car.nextDir = nextDir;
                car.x = pos.x;
                car.y = pos.y;
                car.angle = vec.angle;
                car.vx = Math.cos(car.angle) * car.cruiseSpeed;
                car.vy = Math.sin(car.angle) * car.cruiseSpeed;
                car.stuckFrames = 0;
            }

            // Создание объекта автомобиля
            function createCarObject(seg, along, type, color, isDispatchUnit) {
                const startPos = getLanePosition(seg.ix, seg.iy, seg.dir, along);
                const vec = DIR_VECTORS[seg.dir];
                const tx = seg.ix + vec.dx;
                const ty = seg.iy + vec.dy;
                const nextDirs = getValidDirections(tx, ty, seg.dir);
                const nextDir = nextDirs[Math.floor(Math.random() * nextDirs.length)];

                return {
                    x: startPos.x,
                    y: startPos.y,
                    vx: 0,
                    vy: 0,
                    angle: vec.angle,
                    ix: seg.ix,
                    iy: seg.iy,
                    tx: tx,
                    ty: ty,
                    dir: seg.dir,
                    nextDir: nextDir,
                    w: type.w,
                    h: type.h,
                    radius: Math.max(type.w, type.h) * 0.44,
                    maxSpeed: type.maxSpeed,
                    reverseSpeed: type.reverseSpeed,
                    accel: type.accel,
                    turnSpeed: type.turnSpeed,
                    grip: type.grip,
                    color: color,
                    name: type.name,
                    isTaxi: Boolean(type.isTaxi),
                    isPolice: Boolean(type.isPolice),
                    isVan: Boolean(type.isVan),
                    isDispatchUnit: Boolean(isDispatchUnit),
                    cruiseSpeed: 2.7 + Math.random() * 0.85,
                    braking: false,
                    stuckFrames: 0,
                    sirenPhase: Math.random() * 10,
                    lastKnownX: player.x,
                    lastKnownY: player.y
                };
            }

            // Создание трафика автомобилей на всех проспектах
            function spawnCars() {
                cars.length = 0;
                const maxIdx = ROAD_CENTERS.length - 1;
                const segments = [];

                for (let ix = 0; ix <= maxIdx; ix++) {
                    for (let iy = 0; iy <= maxIdx; iy++) {
                        const dirs = getValidDirections(ix, iy, -1);
                        for (let d = 0; d < dirs.length; d++) {
                            segments.push({ ix, iy, dir: dirs[d] });
                        }
                    }
                }

                for (let i = segments.length - 1; i > 0; i--) {
                    const r = Math.floor(Math.random() * (i + 1));
                    const tmp = segments[i];
                    segments[i] = segments[r];
                    segments[r] = tmp;
                }

                const count = Math.min(22, segments.length);
                for (let i = 0; i < count; i++) {
                    const seg = segments[i];
                    const along = 140 + (i % 3) * 110;
                    const testPos = getLanePosition(seg.ix, seg.iy, seg.dir, along);
                    if (Math.hypot(testPos.x - player.x, testPos.y - player.y) < 140) continue;

                    const type = CAR_TYPES[i % CAR_TYPES.length];
                    const color = type.colors[Math.floor(Math.random() * type.colors.length)];
                    cars.push(createCarObject(seg, along, type, color, false));
                }
            }

            // Вызов полицейского подкрепления за пределами экрана при уровне розыска > 0
            function dispatchPoliceUnit() {
                const policeType = CAR_TYPES.find((t) => t.isPolice);
                const maxIdx = ROAD_CENTERS.length - 1;
                const candidates = [];

                for (let ix = 0; ix <= maxIdx; ix++) {
                    for (let iy = 0; iy <= maxIdx; iy++) {
                        const dirs = getValidDirections(ix, iy, -1);
                        for (let d = 0; d < dirs.length; d++) {
                            const pos = getLanePosition(ix, iy, dirs[d], 140);
                            const distToPlayer = Math.hypot(pos.x - player.x, pos.y - player.y);
                            // Спавним за пределами экрана, но в пределах города (520..1200px)
                            if (distToPlayer > 520 && distToPlayer < 1250) {
                                let clear = true;
                                for (let c = 0; c < cars.length; c++) {
                                    if (Math.hypot(cars[c].x - pos.x, cars[c].y - pos.y) < 120) {
                                        clear = false;
                                        break;
                                    }
                                }
                                if (clear) {
                                    candidates.push({ ix, iy, dir: dirs[d], dist: distToPlayer });
                                }
                            }
                        }
                    }
                }

                if (candidates.length > 0) {
                    candidates.sort((a, b) => a.dist - b.dist);
                    const pick = candidates[Math.floor(Math.random() * Math.min(4, candidates.length))];
                    const copCar = createCarObject(pick, 140, policeType, '#1a202c', true);
                    copCar.lastKnownX = player.x;
                    copCar.lastKnownY = player.y;
                    cars.push(copCar);
                }
            }

            // Повышение уровня розыска и оповещение полиции
            function addWantedStar(levels) {
                wantedLevel = Math.min(5, wantedLevel + levels);
                evadeProgress = 0;
                isEvading = false;

                // Обновляем последнюю известную позицию игрока для всех патрулей
                for (let i = 0; i < cars.length; i++) {
                    if (cars[i].isPolice) {
                        cars[i].lastKnownX = player.x;
                        cars[i].lastKnownY = player.y;
                    }
                }
            }

            // Создание 45 спокойных пешеходов на тротуарах и в парках
            const PED_SHIRTS = ['#e53e3e', '#38a169', '#3182ce', '#d69e2e', '#805ad5', '#dd6b20', '#ed64a6', '#4fd1c5', '#cbd5e0'];
            const PED_HAIR = ['#1a202c', '#744210', '#d69e2e', '#a0aec0', '#9b2c2c'];

            function spawnPedestrians() {
                pedestrians.length = 0;
                const totalPeds = 45;

                for (let i = 0; i < totalPeds; i++) {
                    let px = 400;
                    let py = 400;

                    if (i < 10 && parks.length > 0) {
                        const park = parks[i % parks.length];
                        px = park.x + 25 + Math.random() * (park.w - 50);
                        py = park.y + 25 + Math.random() * (park.h - 50);
                    } else if (blocks.length > 0) {
                        const b = blocks[i % blocks.length];
                        const side = i % 4;
                        const margin = 14;
                        if (side === 0) {
                            px = b.x + margin + Math.random() * (b.w - margin * 2);
                            py = b.y + margin;
                        } else if (side === 1) {
                            px = b.x + b.w - margin;
                            py = b.y + margin + Math.random() * (b.h - margin * 2);
                        } else if (side === 2) {
                            px = b.x + margin + Math.random() * (b.w - margin * 2);
                            py = b.y + b.h - margin;
                        } else {
                            px = b.x + margin;
                            py = b.y + margin + Math.random() * (b.h - margin * 2);
                        }
                    }

                    const baseAngle = Math.random() * Math.PI * 2;
                    pedestrians.push({
                        x: px,
                        y: py,
                        vx: 0,
                        vy: 0,
                        radius: 12,
                        angle: baseAngle,
                        walkSpeed: 0.72 + Math.random() * 0.42,
                        runSpeed: 2.35 + Math.random() * 0.5,
                        shirtColor: PED_SHIRTS[i % PED_SHIRTS.length],
                        hairColor: PED_HAIR[i % PED_HAIR.length],
                        stepPhase: Math.random() * Math.PI * 2,
                        wanderTimer: 40 + Math.floor(Math.random() * 140),
                        panicTimer: 0,
                        panicSourceX: 0,
                        panicSourceY: 0
                    });
                }
            }

            // Оповещение свидетелей в радиусе 450px при убийстве пешехода
            function triggerWitnessPanic(crimeX, crimeY) {
                const witnessRadius = 450;
                for (let i = 0; i < pedestrians.length; i++) {
                    const ped = pedestrians[i];
                    const dist = Math.hypot(ped.x - crimeX, ped.y - crimeY);
                    if (dist <= witnessRadius) {
                        ped.panicTimer = 300; // 5 секунд паники
                        ped.panicSourceX = crimeX;
                        ped.panicSourceY = crimeY;
                        ped.angle = Math.atan2(ped.y - crimeY, ped.x - crimeX);
                    }
                }
            }

            // Полный сброс игровой сессии (кнопка "Заново")
            function resetGame() {
                playerMoney = 0;
                wantedLevel = 0;
                evadeProgress = 0;
                isEvading = false;
                policeSpawnCooldown = 0;

                skidMarks.length = 0;
                splatters.length = 0;
                moneyPickups.length = 0;

                player.x = 675;
                player.y = 675;
                player.vx = 0;
                player.vy = 0;
                player.angle = -Math.PI / 2;
                player.health = player.maxHealth;
                player.invulnTimer = 0;
                player.stepPhase = 0;
                player.inCar = null;
                player.nearestCar = null;

                camera.x = player.x - canvas.width / 2;
                camera.y = player.y - canvas.height / 2;

                spawnCars();
                spawnPedestrians();
                updateStatsHUD();
            }

            spawnCars();
            spawnPedestrians();

            // Состояние мыши и курсора
            const mouse = {
                screenX: window.innerWidth / 2,
                screenY: window.innerHeight / 2 - 120,
                worldX: 675,
                worldY: 555,
                isDown: false
            };

            // Камера
            const camera = {
                x: player.x - window.innerWidth / 2,
                y: player.y - window.innerHeight / 2
            };

            function resizeCanvas() {
                canvas.width = window.innerWidth;
                canvas.height = window.innerHeight;
                if (gameState === 'PLAYING') {
                    draw();
                }
            }
            window.addEventListener('resize', resizeCanvas);

            canvas.addEventListener('mousemove', (e) => {
                const rect = canvas.getBoundingClientRect();
                mouse.screenX = e.clientX - rect.left;
                mouse.screenY = e.clientY - rect.top;
            });

            canvas.addEventListener('mousedown', (e) => {
                if (e.button === 0 && gameState === 'PLAYING') {
                    canvas.focus();
                }
            });

            window.addEventListener('blur', () => {
                for (const code in keys) {
                    keys[code] = false;
                }
            });

            // Вход и выход из автомобиля (по F или Enter)
            function handleEnterExitVehicle() {
                if (gameState !== 'PLAYING') return;

                if (player.inCar) {
                    const car = player.inCar;
                    const sideAngle = car.angle - Math.PI / 2;
                    let exitX = car.x + Math.cos(sideAngle) * (car.h * 0.5 + player.radius + 10);
                    let exitY = car.y + Math.sin(sideAngle) * (car.h * 0.5 + player.radius + 10);

                    let blocked = exitX < 20 || exitX > world.width - 20 || exitY < 20 || exitY > world.height - 20;
                    if (!blocked) {
                        for (let i = 0; i < buildings.length; i++) {
                            const b = buildings[i];
                            if (exitX > b.x - 10 && exitX < b.x + b.w + 10 && exitY > b.y - 10 && exitY < b.y + b.h + 10) {
                                blocked = true;
                                break;
                            }
                        }
                    }

                    if (blocked) {
                        const rightAngle = car.angle + Math.PI / 2;
                        exitX = car.x + Math.cos(rightAngle) * (car.h * 0.5 + player.radius + 10);
                        exitY = car.y + Math.sin(rightAngle) * (car.h * 0.5 + player.radius + 10);
                    }

                    snapCarToValidRoute(car);

                    player.x = exitX;
                    player.y = exitY;
                    player.vx = 0;
                    player.vy = 0;
                    player.angle = car.angle;
                    player.inCar = null;
                    updateStatsHUD();
                } else if (player.nearestCar) {
                    player.inCar = player.nearestCar;
                    player.inCar.braking = false;
                    player.vx = 0;
                    player.vy = 0;
                    updateStatsHUD();
                }
            }

            // Обновление текста денег, здоровья, звезд розыска и полосы скрытия
            function updateStatsHUD() {
                const formatted = '$' + String(playerMoney).padStart(6, '0');
                moneyDisplay.textContent = formatted;

                const hp = Math.max(0, Math.round(player.health));
                healthLabel.textContent = `HP ${hp}`;
                healthBarFill.style.width = `${(hp / player.maxHealth) * 100}%`;

                // Звезды розыска: при активной погоне мигают красно-синим, при скрытии — мигают серым
                let starsStr = '';
                for (let s = 1; s <= 5; s++) {
                    starsStr += s <= wantedLevel ? '★' : '☆';
                }
                wantedStarsEl.textContent = starsStr;

                if (wantedLevel > 0) {
                    const blink = Math.sin(sirenTick * 0.25) > 0;
                    if (isEvading) {
                        wantedStarsEl.style.color = blink ? '#94a3b8' : '#475569';
                        evadeWrap.style.display = 'block';
                        evadeBarFill.style.width = `${Math.min(100, Math.round(evadeProgress * 100))}%`;
                    } else {
                        wantedStarsEl.style.color = blink ? '#ef4444' : '#3b82f6';
                        evadeWrap.style.display = 'none';
                    }
                } else {
                    wantedStarsEl.style.color = '#52525b';
                    evadeWrap.style.display = 'none';
                }

                if (player.inCar) {
                    const kmh = Math.round(Math.hypot(player.inCar.vx, player.inCar.vy) * 18);
                    modeDisplay.textContent = `${player.inCar.name} • ${kmh} км/ч`;
                } else {
                    modeDisplay.textContent = 'Пешком';
                }
            }

            // События клавиатуры
            const keys = {};
            window.addEventListener('keydown', (e) => {
                const wasDown = keys[e.code];
                keys[e.code] = true;

                if (e.code === 'Escape' && gameState === 'PLAYING') {
                    toggleMenu(true);
                }

                if ((e.code === 'KeyF' || e.code === 'Enter') && !wasDown && gameState === 'PLAYING') {
                    e.preventDefault();
                    handleEnterExitVehicle();
                }
            });

            window.addEventListener('keyup', (e) => {
                keys[e.code] = false;
            });

            function toggleMenu(showMenu) {
                if (showMenu) {
                    gameState = 'MENU';
                    mouse.isDown = false;
                    if (hasStartedOnce) {
                        startBtn.textContent = 'Продолжить';
                        restartBtn.style.display = 'inline-block';
                    }
                    menu.style.display = 'flex';
                    hud.style.display = 'none';
                    stats.style.display = 'none';
                    menuBtn.style.display = 'none';
                } else {
                    hasStartedOnce = true;
                    gameState = 'PLAYING';
                    menu.style.display = 'none';
                    hud.style.display = 'block';
                    stats.style.display = 'block';
                    menuBtn.style.display = 'block';
                    mouse.screenX = canvas.width / 2;
                    mouse.screenY = canvas.height / 2 - 120;
                    updateStatsHUD();
                    canvas.focus();
                }
            }

            startBtn.addEventListener('click', () => toggleMenu(false));
            restartBtn.addEventListener('click', () => {
                resetGame();
                toggleMenu(false);
            });
            menuBtn.addEventListener('click', () => toggleMenu(true));

            function normalizeAngle(a) {
                while (a > Math.PI) a -= Math.PI * 2;
                while (a < -Math.PI) a += Math.PI * 2;
                return a;
            }

            function isOnSidewalkOrPark(x, y) {
                for (let i = 0; i < parks.length; i++) {
                    const p = parks[i];
                    if (x >= p.x && x <= p.x + p.w && y >= p.y && y <= p.y + p.h) {
                        return true;
                    }
                }
                for (let i = 0; i < blocks.length; i++) {
                    const b = blocks[i];
                    if (x >= b.x + 6 && x <= b.x + b.w - 6 && y >= b.y + 6 && y <= b.y + b.h - 6) {
                        return true;
                    }
                }
                return false;
            }

            function resolveCircleRectCollision(circle, rect) {
                const closestX = Math.max(rect.x, Math.min(circle.x, rect.x + rect.w));
                const closestY = Math.max(rect.y, Math.min(circle.y, rect.y + rect.h));

                const dx = circle.x - closestX;
                const dy = circle.y - closestY;
                const distSq = dx * dx + dy * dy;

                if (distSq < circle.radius * circle.radius) {
                    const dist = Math.sqrt(distSq);
                    if (dist > 0.0001) {
                        const nx = dx / dist;
                        const ny = dy / dist;
                        const overlap = circle.radius - dist;
                        circle.x += nx * overlap;
                        circle.y += ny * overlap;
                        return { nx, ny };
                    } else {
                        const leftPen = Math.abs(circle.x - rect.x);
                        const rightPen = Math.abs(rect.x + rect.w - circle.x);
                        const topPen = Math.abs(circle.y - rect.y);
                        const bottomPen = Math.abs(rect.y + rect.h - circle.y);
                        const minPen = Math.min(leftPen, rightPen, topPen, bottomPen);

                        if (minPen === leftPen) { circle.x = rect.x - circle.radius; return { nx: -1, ny: 0 }; }
                        if (minPen === rightPen) { circle.x = rect.x + rect.w + circle.radius; return { nx: 1, ny: 0 }; }
                        if (minPen === topPen) { circle.y = rect.y - circle.radius; return { nx: 0, ny: -1 }; }
                        circle.y = rect.y + rect.h + circle.radius;
                        return { nx: 0, ny: 1 };
                    }
                }
                return null;
            }

            // Поиск ближайшего перекрестка для маршрутизации полиции при объезде кварталов
            function findNearestRoadNode(x, y) {
                let bestIx = 0;
                let bestIy = 0;
                let bestDist = Infinity;
                for (let ix = 0; ix < ROAD_CENTERS.length; ix++) {
                    for (let iy = 0; iy < ROAD_CENTERS.length; iy++) {
                        const d = Math.hypot(x - ROAD_CENTERS[ix], y - ROAD_CENTERS[iy]);
                        if (d < bestDist) {
                            bestDist = d;
                            bestIx = ix;
                            bestIy = iy;
                        }
                    }
                }
                return { ix: bestIx, iy: bestIy };
            }

            // Обновление системы розыска, спавна патрулей и таймера скрытия от полиции
            function updateWantedSystem() {
                sirenTick++;

                if (wantedLevel <= 0) {
                    isEvading = false;
                    evadeProgress = 0;
                    // Удаляем лишние машины подкрепления, когда розыск снят
                    for (let i = cars.length - 1; i >= 0; i--) {
                        if (cars[i].isDispatchUnit && player.inCar !== cars[i]) {
                            const d = Math.hypot(cars[i].x - player.x, cars[i].y - player.y);
                            if (d > 800) {
                                cars.splice(i, 1);
                            }
                        }
                    }
                    return;
                }

                // Поддерживаем нужное количество патрулей (от 1 до 4 машин в зависимости от звезд)
                const desiredCops = Math.min(4, 1 + Math.floor(wantedLevel * 0.7));
                let activeCops = 0;
                let anyCopSeesPlayer = false;

                for (let i = 0; i < cars.length; i++) {
                    const car = cars[i];
                    if (!car.isPolice || player.inCar === car) continue;
                    activeCops++;

                    const dist = Math.hypot(player.x - car.x, player.y - car.y);
                    // Полиция замечает игрока, если он в радиусе поиска и в прямой видимости (или совсем вплотную < 180px)
                    if (dist < 180 || (dist < POLICE_SPOT_RADIUS && hasLineOfSight(car.x, car.y, player.x, player.y))) {
                        anyCopSeesPlayer = true;
                        car.lastKnownX = player.x;
                        car.lastKnownY = player.y;
                    }
                }

                if (policeSpawnCooldown > 0) {
                    policeSpawnCooldown--;
                } else if (activeCops < desiredCops && !isEvading) {
                    dispatchPoliceUnit();
                    policeSpawnCooldown = 180; // 3 секунды между вызовами подкрепления
                }

                if (anyCopSeesPlayer) {
                    isEvading = false;
                    evadeProgress = Math.max(0, evadeProgress - 0.02);
                } else {
                    isEvading = true;
                    evadeProgress += 1 / EVADE_DURATION_FRAMES;
                    if (evadeProgress >= 1) {
                        // Игрок успешно скрылся от полиции — звезды пропадают
                        wantedLevel = 0;
                        evadeProgress = 0;
                        isEvading = false;
                    }
                }
            }

            // Физика и Lookahead-навигация всех автомобилей (включая сбалансированную погоню полиции)
            function updateCars() {
                for (let i = 0; i < cars.length; i++) {
                    const car = cars[i];
                    if (car.isPolice) {
                        car.sirenPhase += wantedLevel > 0 ? 0.35 : 0.15;
                    }

                    if (player.inCar === car) {
                        // === УПРАВЛЕНИЕ ИГРОКОМ В СТИЛЕ GTA 1 ===
                        const forwardX = Math.cos(car.angle);
                        const forwardY = Math.sin(car.angle);
                        const rightX = -forwardY;
                        const rightY = forwardX;

                        let forwardSpeed = car.vx * forwardX + car.vy * forwardY;
                        let lateralSpeed = car.vx * rightX + car.vy * rightY;

                        const gas = Boolean(keys['KeyW'] || keys['ArrowUp']);
                        const brakeOrRev = Boolean(keys['KeyS'] || keys['ArrowDown']);
                        const steerLeft = Boolean(keys['KeyA'] || keys['ArrowLeft']);
                        const steerRight = Boolean(keys['KeyD'] || keys['ArrowRight']);
                        const handbrake = Boolean(keys['ShiftLeft'] || keys['ShiftRight']);

                        car.braking = false;

                        if (gas) {
                            if (forwardSpeed < -0.2) {
                                forwardSpeed += car.accel * 2.2;
                                car.braking = true;
                            } else {
                                forwardSpeed = Math.min(car.maxSpeed, forwardSpeed + car.accel);
                            }
                        } else if (brakeOrRev) {
                            if (forwardSpeed > 0.25) {
                                forwardSpeed -= car.accel * 2.3;
                                car.braking = true;
                            } else {
                                forwardSpeed = Math.max(-car.reverseSpeed, forwardSpeed - car.accel * 0.85);
                            }
                        } else {
                            forwardSpeed *= 0.975;
                            if (Math.abs(forwardSpeed) < 0.03) forwardSpeed = 0;
                        }

                        if (handbrake) {
                            forwardSpeed *= 0.94;
                            car.braking = true;
                        }

                        const speedRatio = Math.min(1, Math.abs(forwardSpeed) / 2.2);
                        if (speedRatio > 0.05) {
                            const reverseFactor = forwardSpeed >= 0 ? 1 : -1;
                            const driftTurnBoost = handbrake ? 1.28 : 1.0;
                            if (steerLeft) {
                                car.angle -= car.turnSpeed * speedRatio * reverseFactor * driftTurnBoost;
                            }
                            if (steerRight) {
                                car.angle += car.turnSpeed * speedRatio * reverseFactor * driftTurnBoost;
                            }
                        }

                        const activeGrip = handbrake ? 0.965 : car.grip;
                        lateralSpeed *= activeGrip;

                        if (Math.abs(lateralSpeed) > 1.35 || (handbrake && Math.abs(forwardSpeed) > 2.5)) {
                            const rearX = car.x - Math.cos(car.angle) * (car.w * 0.36);
                            const rearY = car.y - Math.sin(car.angle) * (car.w * 0.36);
                            const wheelSpan = car.h * 0.36;
                            const perpX = -Math.sin(car.angle) * wheelSpan;
                            const perpY = Math.cos(car.angle) * wheelSpan;

                            skidMarks.push(
                                { x: rearX + perpX, y: rearY + perpY, alpha: 0.42 },
                                { x: rearX - perpX, y: rearY - perpY, alpha: 0.42 }
                            );
                            if (skidMarks.length > 420) {
                                skidMarks.splice(0, 2);
                            }
                        }

                        const newForwardX = Math.cos(car.angle);
                        const newForwardY = Math.sin(car.angle);
                        const newRightX = -newForwardY;
                        const newRightY = newForwardX;

                        car.vx = newForwardX * forwardSpeed + newRightX * lateralSpeed;
                        car.vy = newForwardY * forwardSpeed + newRightY * lateralSpeed;
                    } else if (car.isPolice && wantedLevel > 0) {
                        // === СБАЛАНСИРОВАННАЯ ПОГОНЯ ПОЛИЦИИ ===
                        const distToPlayer = Math.hypot(player.x - car.x, player.y - car.y);
                        const canSee = distToPlayer < 180 || (distToPlayer < POLICE_SPOT_RADIUS && hasLineOfSight(car.x, car.y, player.x, player.y));

                        let targetX = car.lastKnownX;
                        let targetY = car.lastKnownY;

                        if (canSee) {
                            targetX = player.x;
                            targetY = player.y;
                        } else {
                            // Если игрок скрылся за зданием — патруль едет по сетке перекрестков к последней известной точке
                            const copNode = findNearestRoadNode(car.x, car.y);
                            const targetNode = findNearestRoadNode(car.lastKnownX, car.lastKnownY);
                            let nextIx = copNode.ix;
                            let nextIy = copNode.iy;

                            if (copNode.ix !== targetNode.ix) {
                                nextIx += Math.sign(targetNode.ix - copNode.ix);
                            } else if (copNode.iy !== targetNode.iy) {
                                nextIy += Math.sign(targetNode.iy - copNode.iy);
                            }

                            const nodeX = ROAD_CENTERS[nextIx];
                            const nodeY = ROAD_CENTERS[nextIy];
                            if (Math.hypot(nodeX - car.x, nodeY - car.y) > 45) {
                                targetX = nodeX;
                                targetY = nodeY;
                            }
                        }

                        const desiredAngle = Math.atan2(targetY - car.y, targetX - car.x);
                        const angleDiff = normalizeAngle(desiredAngle - car.angle);
                        car.angle = normalizeAngle(car.angle + Math.sign(angleDiff) * Math.min(Math.abs(angleDiff), 0.055));

                        // Максимальная скорость копов ограничена (4.4 .. 5.4), чтобы игрок мог оторваться
                        const chaseTopSpeed = Math.min(car.maxSpeed, 4.35 + wantedLevel * 0.22);
                        let desiredSpeed = chaseTopSpeed;
                        if (Math.abs(angleDiff) > 0.45) {
                            desiredSpeed *= 0.65;
                        }

                        // Слегка сбавляем темп при поиске вслепую
                        if (!canSee) {
                            desiredSpeed *= 0.78;
                        }

                        // Если игрок пешком, полиция тормозит рядом для ареста/блокировки, а не давит насмерть с разгона
                        if (!player.inCar && distToPlayer < 85) {
                            desiredSpeed = 1.4;
                            car.braking = true;
                        } else {
                            car.braking = false;
                        }

                        const curSpeed = Math.hypot(car.vx, car.vy);
                        const nextSpeed = curSpeed + (desiredSpeed - curSpeed) * 0.08;
                        car.vx = Math.cos(car.angle) * nextSpeed;
                        car.vy = Math.sin(car.angle) * nextSpeed;

                        if (nextSpeed < 0.35) {
                            car.stuckFrames++;
                            if (car.stuckFrames > 40) {
                                snapCarToValidRoute(car);
                            }
                        } else {
                            car.stuckFrames = 0;
                        }
                    } else {
                        // === ОБЫЧНЫЙ ГОРОДСКОЙ ТРАФИК (LOOKAHEAD ДУГОВОЙ ПОВОРОТ) ===
                        const targetCenterX = ROAD_CENTERS[car.tx];
                        const targetCenterY = ROAD_CENTERS[car.ty];
                        const distToIntersection = Math.hypot(targetCenterX - car.x, targetCenterY - car.y);

                        const inTurnZone = distToIntersection <= ROAD_HALF_WIDTH;
                        let steerTarget;

                        if (inTurnZone) {
                            steerTarget = getLanePosition(car.tx, car.ty, car.nextDir, 95);

                            if (Math.hypot(steerTarget.x - car.x, steerTarget.y - car.y) < 42) {
                                car.ix = car.tx;
                                car.iy = car.ty;
                                car.dir = car.nextDir;
                                const vec = DIR_VECTORS[car.dir];
                                car.tx = Math.max(0, Math.min(ROAD_CENTERS.length - 1, car.ix + vec.dx));
                                car.ty = Math.max(0, Math.min(ROAD_CENTERS.length - 1, car.iy + vec.dy));
                                const validNext = getValidDirections(car.tx, car.ty, car.dir);
                                car.nextDir = validNext[Math.floor(Math.random() * validNext.length)];
                            }
                        } else {
                            steerTarget = getLanePosition(car.tx, car.ty, car.dir, -ROAD_HALF_WIDTH * 0.55);
                        }

                        const desiredAngle = Math.atan2(steerTarget.y - car.y, steerTarget.x - car.x);
                        const angleDiff = normalizeAngle(desiredAngle - car.angle);
                        const maxTurnRate = inTurnZone ? 0.085 : 0.065;
                        car.angle = normalizeAngle(car.angle + Math.sign(angleDiff) * Math.min(Math.abs(angleDiff), maxTurnRate));

                        const isTurning = car.nextDir !== car.dir;
                        let desiredSpeed = car.cruiseSpeed;
                        if (isTurning && distToIntersection < ROAD_HALF_WIDTH + 65) {
                            desiredSpeed = 2.15;
                        }
                        if (Math.abs(angleDiff) > 0.25) {
                            desiredSpeed = Math.min(desiredSpeed, 2.0);
                        }

                        car.braking = false;
                        const fx = Math.cos(car.angle);
                        const fy = Math.sin(car.angle);

                        let blockedByTraffic = false;
                        for (let j = 0; j < cars.length; j++) {
                            if (i === j) continue;
                            const other = cars[j];
                            const dx = other.x - car.x;
                            const dy = other.y - car.y;
                            const dist = Math.hypot(dx, dy);
                            if (dist < 130) {
                                const forwardDot = (dx * fx + dy * fy) / (dist || 1);
                                const sideDot = Math.abs(-dx * fy + dy * fx);
                                if (forwardDot > 0.74 && sideDot < 32) {
                                    desiredSpeed = 0;
                                    car.braking = true;
                                    blockedByTraffic = true;
                                    break;
                                }
                            }
                        }

                        if (!player.inCar) {
                            const pdx = player.x - car.x;
                            const pdy = player.y - car.y;
                            const pdist = Math.hypot(pdx, pdy);
                            if (pdist < 110) {
                                const forwardDot = (pdx * fx + pdy * fy) / (pdist || 1);
                                const sideDot = Math.abs(-pdx * fy + pdy * fx);
                                if (forwardDot > 0.75 && sideDot < 30) {
                                    desiredSpeed = 0;
                                    car.braking = true;
                                    blockedByTraffic = true;
                                }
                            }
                        }

                        const curSpeed = Math.hypot(car.vx, car.vy);
                        const nextSpeed = curSpeed + (desiredSpeed - curSpeed) * 0.1;
                        car.vx = Math.cos(car.angle) * nextSpeed;
                        car.vy = Math.sin(car.angle) * nextSpeed;

                        if (nextSpeed < 0.3 && !blockedByTraffic) {
                            car.stuckFrames++;
                        } else if (nextSpeed < 0.3 && blockedByTraffic) {
                            car.stuckFrames += 0.25;
                        } else {
                            car.stuckFrames = 0;
                        }

                        if (car.stuckFrames > 36) {
                            snapCarToValidRoute(car);
                        }
                    }

                    // Перемещение автомобиля
                    car.x += car.vx;
                    car.y += car.vy;

                    // Коллизии автомобиля со зданиями
                    for (let bIdx = 0; bIdx < buildings.length; bIdx++) {
                        const hit = resolveCircleRectCollision(car, buildings[bIdx]);
                        if (hit) {
                            if (player.inCar === car || (car.isPolice && wantedLevel > 0)) {
                                const vn = car.vx * hit.nx + car.vy * hit.ny;
                                if (vn < 0) {
                                    car.vx -= hit.nx * vn * 1.25;
                                    car.vy -= hit.ny * vn * 1.25;
                                }
                                if (car.isPolice && wantedLevel > 0) {
                                    // Скольжение вдоль стены при погоне
                                    car.angle = normalizeAngle(car.angle + 0.12);
                                }
                            } else {
                                snapCarToValidRoute(car);
                            }
                        }
                    }

                    // Границы карты для машин
                    if (
                        car.x < car.radius ||
                        car.x > world.width - car.radius ||
                        car.y < car.radius ||
                        car.y > world.height - car.radius
                    ) {
                        if (player.inCar === car) {
                            if (car.x < car.radius) { car.x = car.radius; car.vx *= -0.4; }
                            if (car.x > world.width - car.radius) { car.x = world.width - car.radius; car.vx *= -0.4; }
                            if (car.y < car.radius) { car.y = car.radius; car.vy *= -0.4; }
                            if (car.y > world.height - car.radius) { car.y = world.height - car.radius; car.vy *= -0.4; }
                        } else {
                            snapCarToValidRoute(car);
                        }
                    }
                }

                // Столкновения автомобилей друг с другом
                for (let i = 0; i < cars.length; i++) {
                    for (let j = i + 1; j < cars.length; j++) {
                        const c1 = cars[i];
                        const c2 = cars[j];
                        const dx = c2.x - c1.x;
                        const dy = c2.y - c1.y;
                        const dist = Math.hypot(dx, dy);
                        const minDist = c1.radius + c2.radius - 4;

                        if (dist > 0.001 && dist < minDist) {
                            const nx = dx / dist;
                            const ny = dy / dist;
                            const overlap = (minDist - dist) * 0.5;

                            c1.x -= nx * overlap;
                            c1.y -= ny * overlap;
                            c2.x += nx * overlap;
                            c2.y += ny * overlap;

                            const rvx = c2.vx - c1.vx;
                            const rvy = c2.vy - c1.vy;
                            const velAlongNormal = rvx * nx + rvy * ny;

                            if (velAlongNormal < 0) {
                                const impulse = -1.25 * velAlongNormal * 0.5;
                                c1.vx -= impulse * nx;
                                c1.vy -= impulse * ny;
                                c2.vx += impulse * nx;
                                c2.vy += impulse * ny;
                            }
                        }
                    }
                }
            }

            // Обновление пешеходов: спокойные по умолчанию, паникуют (!) только став свидетелями убийства
            function updatePedestrians() {
                for (let i = pedestrians.length - 1; i >= 0; i--) {
                    const ped = pedestrians[i];

                    // Распространение паники от других бегущих свидетелей поблизости
                    if (ped.panicTimer === 0) {
                        for (let j = 0; j < pedestrians.length; j++) {
                            if (i === j) continue;
                            const other = pedestrians[j];
                            if (other.panicTimer > 120 && Math.hypot(ped.x - other.x, ped.y - other.y) < 120) {
                                ped.panicTimer = 180;
                                ped.panicSourceX = other.panicSourceX;
                                ped.panicSourceY = other.panicSourceY;
                                ped.angle = Math.atan2(ped.y - ped.panicSourceY, ped.x - ped.panicSourceX);
                                break;
                            }
                        }
                    }

                    // Проверка наезда автомобилями
                    for (let c = 0; c < cars.length; c++) {
                        const car = cars[c];
                        const carSpeed = Math.hypot(car.vx, car.vy);
                        const dist = Math.hypot(ped.x - car.x, ped.y - car.y);

                        if (dist < ped.radius + car.radius - 3 && carSpeed > 3.1) {
                            const crimeX = ped.x;
                            const crimeY = ped.y;

                            splatters.push({ x: crimeX, y: crimeY, r: 14 + Math.random() * 6 });
                            if (splatters.length > 50) splatters.shift();

                            moneyPickups.push({
                                x: crimeX + (Math.random() - 0.5) * 16,
                                y: crimeY + (Math.random() - 0.5) * 16,
                                amount: (1 + Math.floor(Math.random() * 5)) * 25,
                                pulse: 0
                            });

                            // Оповещаем свидетелей в радиусе 450px
                            triggerWitnessPanic(crimeX, crimeY);

                            // Если за рулем был игрок — начисляем звезду розыска и вызываем полицию
                            if (player.inCar === car) {
                                addWantedStar(1);
                            }

                            const b = blocks[Math.floor(Math.random() * blocks.length)];
                            ped.x = b.x + 14;
                            ped.y = b.y + 14;
                            ped.panicTimer = 0;
                            break;
                        } else if (dist < ped.radius + car.radius + 12) {
                            // Спокойный шаг в сторону, только если авто проезжает вплотную (< 42px)
                            const awayAngle = Math.atan2(ped.y - car.y, ped.x - car.x);
                            ped.x += Math.cos(awayAngle) * 1.1;
                            ped.y += Math.sin(awayAngle) * 1.1;
                        }
                    }

                    let speed = ped.walkSpeed;
                    if (ped.panicTimer > 0) {
                        ped.panicTimer--;
                        speed = ped.runSpeed;
                        ped.angle = Math.atan2(ped.y - ped.panicSourceY, ped.x - ped.panicSourceX);
                    } else {
                        ped.wanderTimer--;
                        if (ped.wanderTimer <= 0) {
                            ped.wanderTimer = 70 + Math.floor(Math.random() * 140);
                            const cardinal = Math.floor(Math.random() * 4) * (Math.PI / 2);
                            ped.angle = cardinal + (Math.random() - 0.5) * 0.25;
                        }
                    }

                    const nextX = ped.x + Math.cos(ped.angle) * speed;
                    const nextY = ped.y + Math.sin(ped.angle) * speed;

                    if (ped.panicTimer === 0 && isOnSidewalkOrPark(ped.x, ped.y) && !isOnSidewalkOrPark(nextX, nextY)) {
                        ped.angle = normalizeAngle(ped.angle + Math.PI / 2);
                    } else {
                        ped.x = nextX;
                        ped.y = nextY;
                    }

                    ped.stepPhase += speed * 0.14;

                    for (let bIdx = 0; bIdx < buildings.length; bIdx++) {
                        const hit = resolveCircleRectCollision(ped, buildings[bIdx]);
                        if (hit) {
                            ped.angle = normalizeAngle(ped.angle + Math.PI / 2);
                        }
                    }

                    ped.x = Math.max(ped.radius + 10, Math.min(world.width - ped.radius - 10, ped.x));
                    ped.y = Math.max(ped.radius + 10, Math.min(world.height - ped.radius - 10, ped.y));
                }
            }

            // Обновление игровой логики
            function update() {
                if (gameState !== 'PLAYING') return;

                if (player.invulnTimer > 0) player.invulnTimer--;

                // 1. Обновляем трафик, полицию, розыск и пешеходов
                updateCars();
                updateWantedSystem();
                updatePedestrians();

                // 2. Обновляем игрока (пешком или в автомобиле)
                if (player.inCar) {
                    player.x = player.inCar.x;
                    player.y = player.inCar.y;
                    player.angle = player.inCar.angle;
                    player.nearestCar = null;
                } else {
                    mouse.worldX = mouse.screenX + camera.x;
                    mouse.worldY = mouse.screenY + camera.y;

                    const dxToCursor = mouse.worldX - player.x;
                    const dyToCursor = mouse.worldY - player.y;
                    if (Math.hypot(dxToCursor, dyToCursor) > 1) {
                        player.angle = Math.atan2(dyToCursor, dxToCursor);
                    }

                    const isSprinting = Boolean(keys['ShiftLeft'] || keys['ShiftRight']);
                    const currentSpeed = isSprinting ? player.runSpeed : player.walkSpeed;

                    let moveX = 0;
                    let moveY = 0;
                    if (keys['KeyW'] || keys['ArrowUp']) moveY -= 1;
                    if (keys['KeyS'] || keys['ArrowDown']) moveY += 1;
                    if (keys['KeyA'] || keys['ArrowLeft']) moveX -= 1;
                    if (keys['KeyD'] || keys['ArrowRight']) moveX += 1;

                    const inputLen = Math.hypot(moveX, moveY);
                    if (inputLen > 0) {
                        moveX /= inputLen;
                        moveY /= inputLen;
                    }

                    const targetVx = moveX * currentSpeed;
                    const targetVy = moveY * currentSpeed;

                    player.vx += (targetVx - player.vx) * player.accel;
                    player.vy += (targetVy - player.vy) * player.accel;

                    if (Math.abs(player.vx) < 0.02) player.vx = 0;
                    if (Math.abs(player.vy) < 0.02) player.vy = 0;

                    player.x += player.vx;
                    player.y += player.vy;

                    const speedMag = Math.hypot(player.vx, player.vy);
                    if (speedMag > 0.15) {
                        player.stepPhase += speedMag * 0.11;
                    } else {
                        player.stepPhase = 0;
                    }

                    for (let i = 0; i < buildings.length; i++) {
                        resolveCircleRectCollision(player, buildings[i]);
                    }

                    player.nearestCar = null;
                    let bestCarDist = 66;

                    for (let i = 0; i < cars.length; i++) {
                        const car = cars[i];
                        const dx = player.x - car.x;
                        const dy = player.y - car.y;
                        const dist = Math.hypot(dx, dy);

                        if (dist < bestCarDist) {
                            bestCarDist = dist;
                            player.nearestCar = car;
                        }

                        const minDist = player.radius + car.radius - 4;
                        if (dist > 0.001 && dist < minDist) {
                            const nx = dx / dist;
                            const ny = dy / dist;
                            player.x += nx * (minDist - dist);
                            player.y += ny * (minDist - dist);

                            const carSpeed = Math.hypot(car.vx, car.vy);
                            if (carSpeed > 2.5 && player.invulnTimer === 0) {
                                player.health = Math.max(0, player.health - Math.round(carSpeed * 4));
                                player.invulnTimer = 45;
                                player.vx += nx * 4;
                                player.vy += ny * 4;

                                if (player.health <= 0) {
                                    // Сброс розыска при потере сознания и возрождении в центре
                                    player.health = player.maxHealth;
                                    wantedLevel = 0;
                                    evadeProgress = 0;
                                    isEvading = false;
                                    player.x = 675;
                                    player.y = 675;
                                    player.vx = 0;
                                    player.vy = 0;
                                }
                            }
                        }
                    }

                    player.x = Math.max(player.radius, Math.min(world.width - player.radius, player.x));
                    player.y = Math.max(player.radius, Math.min(world.height - player.radius, player.y));
                }

                // 3. Подбор денег
                const pickupRadius = player.inCar ? 38 : 26;
                for (let i = moneyPickups.length - 1; i >= 0; i--) {
                    const m = moneyPickups[i];
                    m.pulse += 0.1;
                    if (Math.hypot(player.x - m.x, player.y - m.y) < pickupRadius) {
                        playerMoney += m.amount;
                        moneyPickups.splice(i, 1);
                    }
                }

                // 4. Плавное слежение камеры за игроком
                const targetCamX = player.x - canvas.width / 2;
                const targetCamY = player.y - canvas.height / 2;
                camera.x += (targetCamX - camera.x) * 0.18;
                camera.y += (targetCamY - camera.y) * 0.18;

                mouse.worldX = mouse.screenX + camera.x;
                mouse.worldY = mouse.screenY + camera.y;

                updateStatsHUD();
            }

            // Отрисовка дорог, разметки, пешеходных переходов и внешнего тротуара
            function drawRoads() {
                const halfRoad = ROAD_HALF_WIDTH;
                const laneOffset = halfRoad * 0.48;

                ctx.fillStyle = '#26282b';
                ctx.fillRect(0, 0, world.width, world.height);

                const outerMargin = ROAD_CENTERS[0] - halfRoad;
                ctx.fillStyle = '#6f747a';
                ctx.fillRect(0, 0, world.width, outerMargin);
                ctx.fillRect(0, world.height - outerMargin, world.width, outerMargin);
                ctx.fillRect(0, 0, outerMargin, world.height);
                ctx.fillRect(world.width - outerMargin, 0, outerMargin, world.height);

                ctx.strokeStyle = '#45494e';
                ctx.lineWidth = 3;
                ctx.strokeRect(
                    outerMargin,
                    outerMargin,
                    world.width - outerMargin * 2,
                    world.height - outerMargin * 2
                );

                ctx.strokeStyle = 'rgba(255, 255, 255, 0.03)';
                ctx.lineWidth = 1;
                for (let x = outerMargin; x <= world.width - outerMargin; x += 100) {
                    ctx.beginPath();
                    ctx.moveTo(x, outerMargin);
                    ctx.lineTo(x, world.height - outerMargin);
                    ctx.stroke();
                }
                for (let y = outerMargin; y <= world.height - outerMargin; y += 100) {
                    ctx.beginPath();
                    ctx.moveTo(outerMargin, y);
                    ctx.lineTo(world.width - outerMargin, y);
                    ctx.stroke();
                }

                for (let i = 0; i < roadY.length; i++) {
                    const ry = roadY[i];
                    for (let j = 0; j < roadX.length - 1; j++) {
                        const startX = roadX[j] + halfRoad;
                        const endX = roadX[j + 1] - halfRoad;
                        if (endX <= startX) continue;

                        drawCrosswalkVertical(startX + 8, ry - halfRoad + 14, world.roadWidth - 28);
                        drawCrosswalkVertical(endX - 30, ry - halfRoad + 14, world.roadWidth - 28);

                        const lineStart = startX + 38;
                        const lineEnd = endX - 38;
                        if (lineEnd <= lineStart) continue;

                        ctx.strokeStyle = '#e6b800';
                        ctx.lineWidth = 2.5;
                        ctx.setLineDash([]);
                        ctx.beginPath();
                        ctx.moveTo(lineStart, ry - 3);
                        ctx.lineTo(lineEnd, ry - 3);
                        ctx.moveTo(lineStart, ry + 3);
                        ctx.lineTo(lineEnd, ry + 3);
                        ctx.stroke();

                        ctx.strokeStyle = 'rgba(255, 255, 255, 0.65)';
                        ctx.lineWidth = 2;
                        ctx.setLineDash([22, 22]);
                        ctx.beginPath();
                        ctx.moveTo(lineStart, ry - laneOffset);
                        ctx.lineTo(lineEnd, ry - laneOffset);
                        ctx.moveTo(lineStart, ry + laneOffset);
                        ctx.lineTo(lineEnd, ry + laneOffset);
                        ctx.stroke();
                    }
                }

                for (let i = 0; i < roadX.length; i++) {
                    const rx = roadX[i];
                    for (let j = 0; j < roadY.length - 1; j++) {
                        const startY = roadY[j] + halfRoad;
                        const endY = roadY[j + 1] - halfRoad;
                        if (endY <= startY) continue;

                        drawCrosswalkHorizontal(rx - halfRoad + 14, startY + 8, world.roadWidth - 28);
                        drawCrosswalkHorizontal(rx - halfRoad + 14, endY - 30, world.roadWidth - 28);

                        const lineStart = startY + 38;
                        const lineEnd = endY - 38;
                        if (lineEnd <= lineStart) continue;

                        ctx.strokeStyle = '#e6b800';
                        ctx.lineWidth = 2.5;
                        ctx.setLineDash([]);
                        ctx.beginPath();
                        ctx.moveTo(rx - 3, lineStart);
                        ctx.lineTo(rx - 3, lineEnd);
                        ctx.moveTo(rx + 3, lineStart);
                        ctx.lineTo(rx + 3, lineEnd);
                        ctx.stroke();

                        ctx.strokeStyle = 'rgba(255, 255, 255, 0.65)';
                        ctx.lineWidth = 2;
                        ctx.setLineDash([22, 22]);
                        ctx.beginPath();
                        ctx.moveTo(rx - laneOffset, lineStart);
                        ctx.lineTo(rx - laneOffset, lineEnd);
                        ctx.moveTo(rx + laneOffset, lineStart);
                        ctx.lineTo(rx + laneOffset, lineEnd);
                        ctx.stroke();
                    }
                }
                ctx.setLineDash([]);
            }

            function drawCrosswalkVertical(x, y, height) {
                ctx.fillStyle = 'rgba(240, 240, 240, 0.78)';
                for (let offset = 0; offset < height - 10; offset += 20) {
                    ctx.fillRect(x, y + offset, 22, 10);
                }
            }

            function drawCrosswalkHorizontal(x, y, width) {
                ctx.fillStyle = 'rgba(240, 240, 240, 0.78)';
                for (let offset = 0; offset < width - 10; offset += 20) {
                    ctx.fillRect(x + offset, y, 10, 22);
                }
            }

            function drawSkidMarks() {
                for (let i = 0; i < skidMarks.length; i++) {
                    const s = skidMarks[i];
                    ctx.fillStyle = `rgba(15, 15, 18, ${s.alpha})`;
                    ctx.fillRect(s.x - 2, s.y - 2, 4, 4);
                }
            }

            function drawMoneyPickups() {
                for (let i = 0; i < moneyPickups.length; i++) {
                    const m = moneyPickups[i];
                    const scale = 1 + Math.sin(m.pulse) * 0.14;

                    ctx.save();
                    ctx.translate(m.x, m.y);
                    ctx.scale(scale, scale);

                    ctx.fillStyle = 'rgba(0, 0, 0, 0.4)';
                    ctx.fillRect(-7, -4, 16, 10);

                    ctx.fillStyle = '#38a169';
                    ctx.fillRect(-8, -5, 16, 10);
                    ctx.strokeStyle = '#9ae6b4';
                    ctx.lineWidth = 1.2;
                    ctx.strokeRect(-8, -5, 16, 10);

                    ctx.fillStyle = '#f0fff4';
                    ctx.font = 'bold 9px Courier New';
                    ctx.textAlign = 'center';
                    ctx.textBaseline = 'middle';
                    ctx.fillText('$', 0, 0.5);

                    ctx.restore();
                }
            }

            function drawSidewalksAndParks() {
                for (let i = 0; i < blocks.length; i++) {
                    const b = blocks[i];

                    ctx.fillStyle = '#8b9096';
                    ctx.fillRect(b.x, b.y, b.w, b.h);

                    ctx.strokeStyle = '#55595e';
                    ctx.lineWidth = 3;
                    ctx.strokeRect(b.x + 1.5, b.y + 1.5, b.w - 3, b.h - 3);

                    ctx.strokeStyle = 'rgba(0, 0, 0, 0.14)';
                    ctx.lineWidth = 1;
                    ctx.strokeRect(
                        b.x + world.sidewalkWidth,
                        b.y + world.sidewalkWidth,
                        b.w - world.sidewalkWidth * 2,
                        b.h - world.sidewalkWidth * 2
                    );
                }

                for (let i = 0; i < parks.length; i++) {
                    const p = parks[i];

                    ctx.fillStyle = '#2d5a36';
                    ctx.fillRect(p.x, p.y, p.w, p.h);

                    ctx.strokeStyle = '#487a52';
                    ctx.lineWidth = 4;
                    ctx.strokeRect(p.x + 2, p.y + 2, p.w - 4, p.h - 4);

                    ctx.fillStyle = '#9e9788';
                    ctx.fillRect(p.x + p.w / 2 - 14, p.y + 8, 28, p.h - 16);
                    ctx.fillRect(p.x + 8, p.y + p.h / 2 - 14, p.w - 16, 28);

                    ctx.fillStyle = '#6b4226';
                    ctx.fillRect(p.x + p.w / 2 + 18, p.y + 55, 8, 24);
                    ctx.fillRect(p.x + p.w / 2 - 26, p.y + p.h - 79, 8, 24);

                    const treeOffsets = [
                        [0.22, 0.22], [0.78, 0.22],
                        [0.22, 0.78], [0.78, 0.78],
                        [0.5, 0.5]
                    ];
                    for (let t = 0; t < treeOffsets.length; t++) {
                        const tx = p.x + p.w * treeOffsets[t][0];
                        const ty = p.y + p.h * treeOffsets[t][1];

                        ctx.fillStyle = 'rgba(0, 0, 0, 0.35)';
                        ctx.beginPath();
                        ctx.arc(tx + 5, ty + 5, 22, 0, Math.PI * 2);
                        ctx.fill();

                        ctx.fillStyle = '#3b7a47';
                        ctx.beginPath();
                        ctx.arc(tx, ty, 22, 0, Math.PI * 2);
                        ctx.fill();

                        ctx.fillStyle = '#4c965a';
                        ctx.beginPath();
                        ctx.arc(tx - 4, ty - 4, 13, 0, Math.PI * 2);
                        ctx.fill();
                    }
                }
            }

            // Отрисовка пешеходов и индикатора паники (!) у свидетелей
            function drawPedestrians() {
                for (let i = 0; i < splatters.length; i++) {
                    const sp = splatters[i];
                    ctx.fillStyle = 'rgba(135, 18, 18, 0.72)';
                    ctx.beginPath();
                    ctx.arc(sp.x, sp.y, sp.r, 0, Math.PI * 2);
                    ctx.fill();
                }

                for (let i = 0; i < pedestrians.length; i++) {
                    const ped = pedestrians[i];
                    ctx.save();
                    ctx.translate(ped.x, ped.y);
                    ctx.rotate(ped.angle + Math.sin(ped.stepPhase) * 0.12);

                    ctx.fillStyle = 'rgba(0, 0, 0, 0.4)';
                    ctx.beginPath();
                    ctx.arc(2.5, 2.5, ped.radius, 0, Math.PI * 2);
                    ctx.fill();

                    ctx.fillStyle = ped.shirtColor;
                    ctx.beginPath();
                    ctx.ellipse(0, 0, ped.radius * 0.65, ped.radius * 1.05, 0, 0, Math.PI * 2);
                    ctx.fill();
                    ctx.strokeStyle = 'rgba(0,0,0,0.45)';
                    ctx.lineWidth = 1.2;
                    ctx.stroke();

                    ctx.fillStyle = '#fbd38d';
                    ctx.beginPath();
                    ctx.arc(1.5, 0, ped.radius * 0.5, 0, Math.PI * 2);
                    ctx.fill();

                    ctx.fillStyle = ped.hairColor;
                    ctx.beginPath();
                    ctx.arc(-0.5, 0, ped.radius * 0.45, Math.PI * 0.55, Math.PI * 1.45);
                    ctx.fill();

                    ctx.restore();

                    // Красный индикатор свидетеля (!) над головой при панике
                    if (ped.panicTimer > 0) {
                        ctx.save();
                        ctx.fillStyle = '#ef4444';
                        ctx.strokeStyle = '#000';
                        ctx.lineWidth = 2.5;
                        ctx.font = 'bold 16px Courier New';
                        ctx.textAlign = 'center';
                        ctx.strokeText('!', ped.x, ped.y - 18);
                        ctx.fillText('!', ped.x, ped.y - 18);
                        ctx.restore();
                    }
                }
            }

            // Отрисовка автомобилей с тенями, фарами, стеклами и псевдо-3D объемом
            function drawCars() {
                for (let i = 0; i < cars.length; i++) {
                    const car = cars[i];
                    const hw = car.w / 2;
                    const hh = car.h / 2;

                    ctx.save();
                    ctx.translate(car.x, car.y);
                    ctx.rotate(car.angle);

                    ctx.fillStyle = 'rgba(0, 0, 0, 0.48)';
                    ctx.fillRect(-hw + 4, -hh + 5, car.w, car.h);

                    ctx.fillStyle = '#111';
                    ctx.fillRect(-hw + 8, -hh - 2, 11, 3);
                    ctx.fillRect(hw - 19, -hh - 2, 11, 3);
                    ctx.fillRect(-hw + 8, hh - 1, 11, 3);
                    ctx.fillRect(hw - 19, hh - 1, 11, 3);

                    ctx.fillStyle = car.color;
                    ctx.fillRect(-hw, -hh, car.w, car.h);
                    ctx.strokeStyle = '#111';
                    ctx.lineWidth = 1.6;
                    ctx.strokeRect(-hw, -hh, car.w, car.h);

                    if (car.isPolice) {
                        ctx.fillStyle = '#f7fafc';
                        ctx.fillRect(-hw * 0.35, -hh + 1, car.w * 0.38, car.h - 2);
                    }

                    ctx.fillStyle = '#1e293b';
                    if (car.isVan) {
                        ctx.fillRect(hw - 16, -hh + 3, 9, car.h - 6);
                        ctx.fillStyle = 'rgba(255, 255, 255, 0.14)';
                        ctx.fillRect(-hw + 4, -hh + 4, car.w - 23, car.h - 8);
                    } else {
                        ctx.fillRect(hw - 20, -hh + 3, 9, car.h - 6);
                        ctx.fillRect(-hw + 8, -hh + 3, 7, car.h - 6);

                        ctx.fillStyle = car.color;
                        ctx.fillRect(-hw + 16, -hh + 4, car.w - 37, car.h - 8);
                        ctx.strokeStyle = 'rgba(255, 255, 255, 0.25)';
                        ctx.lineWidth = 1;
                        ctx.strokeRect(-hw + 16, -hh + 4, car.w - 37, car.h - 8);
                    }

                    if (car.isTaxi) {
                        ctx.fillStyle = '#111';
                        ctx.fillRect(-3, -6, 6, 12);
                        ctx.fillStyle = '#fefcbf';
                        ctx.fillRect(-2, -5, 4, 10);
                    } else if (car.isPolice) {
                        const flash = Math.sin(car.sirenPhase) > 0;
                        ctx.fillStyle = flash ? '#ef4444' : '#3b82f6';
                        ctx.fillRect(-2, -7, 5, 7);
                        ctx.fillStyle = flash ? '#3b82f6' : '#ef4444';
                        ctx.fillRect(-2, 0, 5, 7);
                    }

                    ctx.fillStyle = '#fef08a';
                    ctx.fillRect(hw - 2, -hh + 3, 3, 5);
                    ctx.fillRect(hw - 2, hh - 8, 3, 5);

                    ctx.fillStyle = car.braking ? '#ff2222' : '#991b1b';
                    ctx.fillRect(-hw - 1, -hh + 3, 2.5, 5);
                    ctx.fillRect(-hw - 1, hh - 8, 2.5, 5);

                    ctx.restore();

                    if (!player.inCar && player.nearestCar === car) {
                        ctx.save();
                        ctx.font = 'bold 12px Courier New';
                        const label = `[F] ${car.name}`;
                        const textW = ctx.measureText(label).width;
                        ctx.fillStyle = 'rgba(0, 0, 0, 0.78)';
                        ctx.fillRect(car.x - textW / 2 - 6, car.y - 38, textW + 12, 18);
                        ctx.strokeStyle = '#ffcc00';
                        ctx.lineWidth = 1;
                        ctx.strokeRect(car.x - textW / 2 - 6, car.y - 38, textW + 12, 18);
                        ctx.fillStyle = '#ffcc00';
                        ctx.textAlign = 'center';
                        ctx.textBaseline = 'middle';
                        ctx.fillText(label, car.x, car.y - 29);
                        ctx.restore();
                    }
                }
            }

            // Отрисовка зданий с псевдо-3D перспективой крыш
            function drawBuildings() {
                const screenCenterX = camera.x + canvas.width / 2;
                const screenCenterY = camera.y + canvas.height / 2;

                for (let i = 0; i < buildings.length; i++) {
                    const b = buildings[i];
                    const bCenterX = b.x + b.w / 2;
                    const bCenterY = b.y + b.h / 2;

                    const maxShift = 44;
                    const shiftX = Math.max(-maxShift, Math.min(maxShift, (bCenterX - screenCenterX) * b.heightFactor));
                    const shiftY = Math.max(-maxShift, Math.min(maxShift, (bCenterY - screenCenterY) * b.heightFactor));

                    const rx = b.x + shiftX;
                    const ry = b.y + shiftY;

                    ctx.fillStyle = 'rgba(0, 0, 0, 0.42)';
                    ctx.fillRect(b.x + 8, b.y + 8, b.w, b.h);

                    ctx.fillStyle = b.palette.wall;
                    ctx.strokeStyle = '#1b1b1b';
                    ctx.lineWidth = 1.5;

                    if (shiftX > 0) {
                        ctx.beginPath();
                        ctx.moveTo(b.x, b.y);
                        ctx.lineTo(rx, ry);
                        ctx.lineTo(rx, ry + b.h);
                        ctx.lineTo(b.x, b.y + b.h);
                        ctx.closePath();
                        ctx.fill();
                        ctx.stroke();
                    } else if (shiftX < 0) {
                        ctx.beginPath();
                        ctx.moveTo(b.x + b.w, b.y);
                        ctx.lineTo(rx + b.w, ry);
                        ctx.lineTo(rx + b.w, ry + b.h);
                        ctx.lineTo(b.x + b.w, b.y + b.h);
                        ctx.closePath();
                        ctx.fill();
                        ctx.stroke();
                    }

                    if (shiftY > 0) {
                        ctx.beginPath();
                        ctx.moveTo(b.x, b.y);
                        ctx.lineTo(b.x + b.w, b.y);
                        ctx.lineTo(rx + b.w, ry);
                        ctx.lineTo(rx, ry);
                        ctx.closePath();
                        ctx.fill();
                        ctx.stroke();
                    } else if (shiftY < 0) {
                        ctx.beginPath();
                        ctx.moveTo(b.x, b.y + b.h);
                        ctx.lineTo(b.x + b.w, b.y + b.h);
                        ctx.lineTo(rx + b.w, ry + b.h);
                        ctx.lineTo(rx, ry + b.h);
                        ctx.closePath();
                        ctx.fill();
                        ctx.stroke();
                    }

                    ctx.fillStyle = b.palette.roof;
                    ctx.fillRect(rx, ry, b.w, b.h);

                    ctx.strokeStyle = b.palette.trim;
                    ctx.lineWidth = 4;
                    ctx.strokeRect(rx + 2, ry + 2, b.w - 4, b.h - 4);

                    ctx.strokeStyle = '#1a1a1a';
                    ctx.lineWidth = 1.5;
                    ctx.strokeRect(rx, ry, b.w, b.h);

                    for (let d = 0; d < b.details.length; d++) {
                        const det = b.details[d];
                        const dx = rx + b.w * det.rx;
                        const dy = ry + b.h * det.ry;
                        const dw = b.w * det.rw;
                        const dh = b.h * det.rh;

                        if (det.type === 'vent') {
                            ctx.fillStyle = b.palette.detail;
                            ctx.fillRect(dx, dy, dw, dh);
                            ctx.strokeStyle = '#222';
                            ctx.lineWidth = 1.5;
                            ctx.strokeRect(dx, dy, dw, dh);

                            ctx.beginPath();
                            ctx.arc(dx + dw / 2, dy + dh / 2, Math.min(dw, dh) * 0.32, 0, Math.PI * 2);
                            ctx.stroke();
                        } else if (det.type === 'hatch') {
                            ctx.fillStyle = '#3c5a6e';
                            ctx.fillRect(dx, dy, dw, dh);
                            ctx.strokeStyle = '#222';
                            ctx.lineWidth = 1.5;
                            ctx.strokeRect(dx, dy, dw, dh);
                        }
                    }
                }
            }

            // Отрисовка персонажа и линии взгляда к курсору (только когда игрок пешком)
            function drawPlayer() {
                if (player.inCar) return;

                ctx.save();
                const grad = ctx.createLinearGradient(player.x, player.y, mouse.worldX, mouse.worldY);
                grad.addColorStop(0, 'rgba(255, 204, 0, 0.42)');
                grad.addColorStop(1, 'rgba(255, 60, 60, 0.22)');
                ctx.strokeStyle = grad;
                ctx.lineWidth = 1.8;
                ctx.setLineDash([7, 7]);
                ctx.beginPath();
                ctx.moveTo(player.x, player.y);
                ctx.lineTo(mouse.worldX, mouse.worldY);
                ctx.stroke();
                ctx.setLineDash([]);
                ctx.restore();

                ctx.save();
                ctx.translate(player.x, player.y);
                ctx.rotate(player.angle + Math.sin(player.stepPhase) * 0.08);

                ctx.fillStyle = 'rgba(0, 0, 0, 0.45)';
                ctx.beginPath();
                ctx.arc(3, 3, player.radius, 0, Math.PI * 2);
                ctx.fill();

                ctx.fillStyle = '#3366cc';
                ctx.beginPath();
                ctx.ellipse(0, 0, player.radius * 0.7, player.radius * 1.12, 0, 0, Math.PI * 2);
                ctx.fill();
                ctx.strokeStyle = '#1b3873';
                ctx.lineWidth = 1.5;
                ctx.stroke();

                ctx.fillStyle = player.color;
                ctx.beginPath();
                ctx.arc(2, 0, player.radius * 0.54, 0, Math.PI * 2);
                ctx.fill();

                ctx.fillStyle = '#111';
                ctx.fillRect(player.radius * 0.4, -3, 6, 6);

                ctx.restore();
            }

            function drawCrosshair() {
                if (player.inCar) return;

                const cx = mouse.screenX;
                const cy = mouse.screenY;
                const r = 12;

                ctx.save();
                ctx.translate(cx, cy);

                ctx.strokeStyle = 'rgba(255, 204, 0, 0.9)';
                ctx.lineWidth = 2;
                ctx.beginPath();
                ctx.arc(0, 0, r, 0, Math.PI * 2);
                ctx.stroke();

                ctx.beginPath();
                ctx.moveTo(-r - 5, 0);
                ctx.lineTo(-r + 4, 0);
                ctx.moveTo(r - 4, 0);
                ctx.lineTo(r + 5, 0);
                ctx.moveTo(0, -r - 5);
                ctx.lineTo(0, -r + 4);
                ctx.moveTo(0, r - 4);
                ctx.lineTo(0, r + 5);
                ctx.stroke();

                ctx.fillStyle = '#ff3333';
                ctx.beginPath();
                ctx.arc(0, 0, 2.2, 0, Math.PI * 2);
                ctx.fill();

                ctx.restore();
            }

            // Отрисовка мини-карты (радара) с отображением зон поиска полиции
            function drawRadar() {
                const size = 160;
                const pad = 20;
                const rx = canvas.width - size - pad;
                const ry = canvas.height - size - pad;
                const scale = size / world.width;

                ctx.save();
                ctx.beginPath();
                ctx.rect(rx, ry, size, size);
                ctx.clip();

                ctx.fillStyle = 'rgba(10, 14, 18, 0.88)';
                ctx.fillRect(rx, ry, size, size);

                ctx.fillStyle = '#474c52';
                for (let i = 0; i < blocks.length; i++) {
                    const b = blocks[i];
                    ctx.fillRect(rx + b.x * scale, ry + b.y * scale, b.w * scale, b.h * scale);
                }

                ctx.fillStyle = '#2d5a36';
                for (let i = 0; i < parks.length; i++) {
                    const p = parks[i];
                    ctx.fillRect(rx + p.x * scale, ry + p.y * scale, p.w * scale, p.h * scale);
                }

                ctx.fillStyle = '#7c766e';
                for (let i = 0; i < buildings.length; i++) {
                    const b = buildings[i];
                    ctx.fillRect(rx + b.x * scale, ry + b.y * scale, b.w * scale, b.h * scale);
                }

                // Радиусы поиска патрулей при активном розыске
                if (wantedLevel > 0) {
                    const searchR = POLICE_SPOT_RADIUS * scale;
                    for (let i = 0; i < cars.length; i++) {
                        const car = cars[i];
                        if (!car.isPolice || car === player.inCar) continue;
                        const cx = rx + car.x * scale;
                        const cy = ry + car.y * scale;
                        ctx.fillStyle = 'rgba(59, 130, 246, 0.14)';
                        ctx.beginPath();
                        ctx.arc(cx, cy, searchR, 0, Math.PI * 2);
                        ctx.fill();
                        ctx.strokeStyle = 'rgba(96, 165, 250, 0.45)';
                        ctx.lineWidth = 1;
                        ctx.stroke();
                    }
                }

                ctx.fillStyle = '#cbd5e0';
                for (let i = 0; i < pedestrians.length; i++) {
                    const ped = pedestrians[i];
                    ctx.fillRect(rx + ped.x * scale - 0.8, ry + ped.y * scale - 0.8, 1.6, 1.6);
                }

                ctx.fillStyle = '#48bb78';
                for (let i = 0; i < moneyPickups.length; i++) {
                    const m = moneyPickups[i];
                    ctx.fillRect(rx + m.x * scale - 1.5, ry + m.y * scale - 1.5, 3, 3);
                }

                for (let i = 0; i < cars.length; i++) {
                    const car = cars[i];
                    if (car === player.inCar) continue;
                    ctx.fillStyle = car.isPolice ? '#3b82f6' : (car.isTaxi ? '#f6ad55' : '#ef4444');
                    ctx.fillRect(rx + car.x * scale - 1.8, ry + car.y * scale - 1.8, 3.6, 3.6);
                }

                const px = rx + player.x * scale;
                const py = ry + player.y * scale;
                ctx.translate(px, py);
                ctx.rotate(player.angle);
                ctx.fillStyle = '#ffcc00';
                ctx.beginPath();
                ctx.moveTo(6, 0);
                ctx.lineTo(-4, -4);
                ctx.lineTo(-2, 0);
                ctx.lineTo(-4, 4);
                ctx.closePath();
                ctx.fill();

                ctx.restore();

                // Рамка радара поверх обрезанной области
                ctx.strokeStyle = '#ffcc00';
                ctx.lineWidth = 2.5;
                ctx.strokeRect(rx, ry, size, size);
            }

            // Главная функция отрисовки кадра
            function draw() {
                ctx.fillStyle = '#1a1a1a';
                ctx.fillRect(0, 0, canvas.width, canvas.height);

                if (gameState !== 'PLAYING') return;

                ctx.save();
                ctx.translate(-camera.x, -camera.y);

                drawRoads();
                drawSkidMarks();
                drawSidewalksAndParks();
                drawMoneyPickups();
                drawPedestrians();
                drawCars();
                drawPlayer();
                drawBuildings();

                ctx.strokeStyle = '#cc0000';
                ctx.lineWidth = 10;
                ctx.strokeRect(0, 0, world.width, world.height);

                ctx.restore();

                drawCrosshair();
                drawRadar();
            }

            // Главный игровой цикл
            function gameLoop() {
                update();
                draw();
                requestAnimationFrame(gameLoop);
            }

            window.addEventListener('load', () => {
                resizeCanvas();
                gameLoop();
            });
        })();
    </script>
</body>
</html>
