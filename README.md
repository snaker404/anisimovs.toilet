<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Анисимов и Сыновья | Прецизионный фарфор и сантехника</title>
    <style>
        :root {
            --primary: #1e3a8a;
            --secondary: #3b82f6;
            --accent: #06b6d4;
            --light: #f8fafc;
            --dark: #0f172a;
            --gray: #64748b;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
        }

        body {
            background-color: var(--light);
            color: var(--dark);
            line-height: 1.6;
        }

        header {
            background-color: var(--primary);
            color: white;
            padding: 1.5rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 800;
            letter-spacing: 1px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin-left: 2rem;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav a:hover {
            color: var(--accent);
        }

        .hero {
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            color: white;
            text-align: center;
            padding: 6rem 5%;
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .hero p {
            font-size: 1.25rem;
            max-width: 720px;
            margin: 0 auto 2rem;
            opacity: 0.9;
        }

        .btn {
            background-color: var(--accent);
            color: var(--dark);
            padding: 0.85rem 2.2rem;
            border: none;
            border-radius: 50px;
            font-size: 1rem;
            font-weight: 700;
            cursor: pointer;
            text-decoration: none;
            display: inline-block;
            transition: transform 0.2s, box-shadow 0.2s;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(6, 182, 212, 0.4);
        }

        .section {
            padding: 5rem 5%;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            font-size: 2.2rem;
            color: var(--primary);
            margin-bottom: 3rem;
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .card {
            background: white;
            border-radius: 12px;
            padding: 2rem;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
            border: 1px solid #e2e8f0;
            transition: transform 0.3s;
        }

        .card:hover {
            transform: translateY(-5px);
        }

        .card h3 {
            color: var(--primary);
            margin-bottom: 0.75rem;
            font-size: 1.4rem;
        }

        .card p {
            color: var(--gray);
        }

        .card .tag {
            display: inline-block;
            background: #e0f2fe;
            color: var(--primary);
            padding: 0.25rem 0.75rem;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 600;
            margin-bottom: 1rem;
        }

        .history-box {
            background: white;
            border-left: 5px solid var(--secondary);
            padding: 2.5rem;
            border-radius: 0 12px 12px 0;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
        }

        .history-box h3 {
            color: var(--primary);
            font-size: 1.5rem;
        }

        .history-box p {
            margin-top: 1rem;
            color: var(--dark);
        }

        .interactive-flush {
            text-align: center;
            background: #e0f2fe;
            padding: 3rem;
            border-radius: 12px;
            margin-top: 3rem;
        }

        .interactive-flush h3 {
            color: var(--primary);
            font-size: 1.6rem;
        }

        .interactive-flush p.desc {
            margin: 0.5rem 0 1.5rem;
            color: var(--gray);
        }

        #flush-status {
            margin-top: 1.25rem;
            font-weight: bold;
            color: var(--primary);
            min-height: 24px;
            font-size: 1.1rem;
        }

        footer {
            background-color: var(--dark);
            color: white;
            text-align: center;
            padding: 2rem 5%;
            margin-top: 4rem;
        }

        @media (max-width: 768px) {
            header {
                flex-direction: column;
                gap: 1rem;
            }
            nav a {
                margin: 0 0.75rem;
            }
            .hero h1 {
                font-size: 2.2rem;
            }
        }
    </style>
</head>
<body>

    <header>
        <div class="logo">🚽 САНТЕХНИКА АНИСИМОВЫХ</div>
        <nav>
            <a href="#heritage">Наследие Анисимовых</a>
            <a href="#models">Линейка фарфора</a>
            <a href="#tech">Гидротехнологии</a>
        </nav>
    </header>

    <section class="hero">
        <h1>Инженерия королевского трона с 1924 года</h1>
        <p>Семья Анисимовых на протяжении четырёх поколений совершенствует гидродинамику, эргономику посадки и бесшумные системы смыва.</p>
        <a href="#models" class="btn">Смотреть коллекцию</a>
    </section>

    <section id="heritage" class="section">
        <h2 class="section-title">Сантехническая династия Анисимовых</h2>
        <div class="history-box">
            <h3>От мастеров-водопроводчиков до пионеров фарфора</h3>
            <p>
                Основанная мастером-сантехником Михаилом Анисимовым, семейная мастерская начиналась с одной миссии: избавить дома от шумных и неэкономичных сливных бачков начала XX века. Сегодня фамилия Анисимовых — это синоним высокоскоростного сифонного смыва, антибактериальной глазури и геометрии чаши без единого всплеска.
            </p>
        </div>
    </section>

    <section id="models" class="section">
        <h2 class="section-title">Фирменные унитазы Анисимовых</h2>
        <div class="grid">
            <div class="card">
                <span class="tag">Флагманская модель</span>
                <h3>Анисимов Империал-X</h3>
                <p>Оснащён технологией двойного циклонного смыва, эргономичным сиденьем с подогревом и автоматическим открыванием крышки. Сертифицирован на производительность смыва 1000 г по стандарту MaP.</p>
            </div>
            <div class="card">
                <span class="tag">Эко-серия</span>
                <h3>Гидро-Сейвер 3000</h3>
                <p>Расходует всего 3 литра воды за смыв без потери мощности очищения чаши. Спроектирован Дмитрием Анисимовым для современных экологичных домов.</p>
            </div>
            <div class="card">
                <span class="tag">Коммерческий класс</span>
                <h3>Титан Подвесной</h3>
                <p>Скрытая система инсталляции с усиленной чугунной несущей рамой, выдерживающей нагрузку до 400 кг. Лаконичный дизайн, максимальная гигиеничность и лёгкая уборка.</p>
            </div>
        </div>

        <div id="tech" class="interactive-flush">
            <h3>Протестируйте вихревой смыв Анисимовых™</h3>
            <p class="desc">Оцените наш запатентованный бесшумный сифонный цикл длительностью 1,2 секунды.</p>
            <button class="btn" onclick="triggerFlush()">Нажать рычаг смыва</button>
            <p id="flush-status">Система готова — Бачок полон (4,8 л)</p>
        </div>
    </section>

    <footer>
        <p>&copy; 2026 Компания «Анисимов Сантехника и Фарфор». Все права защищены.</p>
    </footer>

    <script>
        function triggerFlush() {
            const status = document.getElementById('flush-status');
            status.textContent = "🌊 Запуск двойного вихревого сифона...";
            setTimeout(() => {
                status.textContent = "💧 Бесшумное наполнение бачка через клапан...";
            }, 1200);
            setTimeout(() => {
                status.textContent = "✅ Система готова — Чаша продезинфицирована, бачок полон";
            }, 2800);
        }
    </script>
</body>
</html>
