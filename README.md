<style>
    :root {
        --primary: #0369a1;
        --secondary: #0284c7;
        --accent: #06b6d4;
        --light: #f8fafc;
        --dark: #0f172a;
        --gray: #475569;
    }

    * {
        box-sizing: border-box;
        margin: 0;
        padding: 0;
        font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    }

    html {
        scroll-behavior: smooth;
        scroll-padding-top: 90px;
    }

    body {
        background-color: var(--light);
        color: var(--dark);
        line-height: 1.6;
        display: flex;
        flex-direction: column;
        min-height: 100vh;
        overflow-x: hidden;
    }

    header {
        width: 100%;
        background-color: var(--primary);
        color: white;
        padding: 1.1rem 5%;
        position: sticky;
        top: 0;
        z-index: 100;
        box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
    }

    /* Внутренний ряд шапки выровнен ровно по 1200px как .section */
    .header-inner,
    header > div {
        max-width: 1200px;
        margin: 0 auto;
        display: flex;
        justify-content: space-between;
        align-items: center;
        gap: 1.5rem;
    }

    .logo {
        font-size: 1.35rem;
        font-weight: 800;
        letter-spacing: 0.5px;
        display: flex;
        align-items: center;
        gap: 10px;
        white-space: nowrap;
        flex-shrink: 0;
    }

    nav {
        display: flex;
        align-items: center;
        flex-wrap: nowrap;
        gap: 1.75rem;
    }

    nav a {
        color: white;
        text-decoration: none;
        font-weight: 500;
        white-space: nowrap;
        transition: color 0.3s;
    }

    nav a:hover {
        color: var(--accent);
    }

    .hero {
        width: 100%;
        background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
        color: white;
        text-align: center;
        padding: 5.5rem 5%;
    }

    .hero h1 {
        font-size: 2.8rem;
        max-width: 900px;
        margin: 0 auto 1.25rem;
        line-height: 1.2;
    }

    .hero p {
        font-size: 1.2rem;
        max-width: 720px;
        margin: 0 auto 2rem;
        opacity: 0.92;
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
        white-space: nowrap;
        transition: transform 0.2s, box-shadow 0.2s;
    }

    .btn:hover {
        transform: translateY(-2px);
        box-shadow: 0 5px 15px rgba(6, 182, 212, 0.4);
    }

    .section {
        width: 100%;
        max-width: 1200px;
        margin: 0 auto;
        padding: 4rem 5%;
    }

    .section-title {
        text-align: center;
        font-size: 2.1rem;
        color: var(--primary);
        margin-bottom: 2.5rem;
    }

    .grid {
        display: grid;
        grid-template-columns: repeat(3, minmax(0, 1fr));
        gap: 2rem;
        align-items: stretch;
    }

    .card {
        background: white;
        border-radius: 12px;
        padding: 2rem;
        box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
        border: 1px solid #e2e8f0;
        transition: transform 0.3s, box-shadow 0.3s;
        display: flex;
        flex-direction: column;
        align-items: flex-start;
    }

    .card:hover {
        transform: translateY(-5px);
        box-shadow: 0 10px 20px rgba(0, 0, 0, 0.08);
    }

    .card h3 {
        color: var(--primary);
        margin-bottom: 0.75rem;
        font-size: 1.35rem;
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
        white-space: nowrap;
    }

    .history-box {
        background: white;
        border-left: 5px solid var(--secondary);
        padding: 2.25rem;
        border-radius: 0 12px 12px 0;
        box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
    }

    .history-box h3 {
        color: var(--primary);
        font-size: 1.45rem;
    }

    .history-box p {
        margin-top: 1rem;
        color: var(--dark);
    }

    .interactive-flush {
        text-align: center;
        background: #e0f2fe;
        padding: 2.75rem 2rem;
        border-radius: 12px;
        margin-top: 3rem;
    }

    .interactive-flush h3 {
        color: var(--primary);
        font-size: 1.55rem;
    }

    .interactive-flush p.desc {
        margin: 0.5rem auto 1.5rem;
        max-width: 600px;
        color: var(--gray);
    }

    #flush-status {
        margin-top: 1.25rem;
        font-weight: bold;
        color: var(--primary);
        min-height: 28px;
        font-size: 1.05rem;
    }

    footer {
        width: 100%;
        background-color: var(--dark);
        color: white;
        text-align: center;
        padding: 2rem 5%;
        margin-top: auto;
    }

    @media (max-width: 992px) {
        .grid {
            grid-template-columns: repeat(2, minmax(0, 1fr));
        }
        nav {
            gap: 1.1rem;
        }
    }

    @media (max-width: 768px) {
        .header-inner,
        header > div {
            flex-direction: column;
            align-items: center;
            text-align: center;
        }
        nav {
            justify-content: center;
            flex-wrap: wrap;
            gap: 0.75rem 1.25rem;
        }
        .hero {
            padding: 4rem 5%;
        }
        .hero h1 {
            font-size: 2rem;
        }
        .grid {
            grid-template-columns: 1fr;
        }
    }
</style>
