<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dev Journal | [Seu Nome]</title>
    <style>
        /* --- Configurações Globais (Reset) --- */
        :root {
            --bg-color: #0d1117; /* Fundo escuro estilo GitHub Dark */
            --card-bg: #161b22;   /* Fundo dos cartões */
            --text-main: #c9d1d9; /* Texto claro */
            --text-muted: #8b949e; /* Texto secundário */
            --accent: #58a6ff;     /* Cor de destaque (Azul) */
            --accent-hover: #79c0ff;
            --border-color: #30363d;
            --font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: var(--font-family);
            background-color: var(--bg-color);
            color: var(--text-main);
            line-height: 1.6;
            padding-top: 70px; /* Espaço para a nav fixa */
        }

        a {
            text-decoration: none;
            color: inherit;
            transition: color 0.3s ease;
        }

        ul {
            list-style: none;
        }

        /* --- Barra de Navegação (Fixa) --- */
        .navbar {
            background-color: rgba(22, 27, 34, 0.95);
            border-bottom: 1px solid var(--border-color);
            padding: 0 2rem;
            height: 70px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: fixed;
            top: 0;
            width: 100%;
            z-index: 1000;
            backdrop-filter: blur(5px);
        }

        .nav-logo {
            font-size: 1.5rem;
            font-weight: bold;
            color: var(--accent);
            letter-spacing: -1px;
        }

        .nav-links {
            display: flex;
            gap: 1.5rem;
        }

        .nav-links a {
            font-size: 0.95rem;
            font-weight: 500;
        }

        .nav-links a:hover {
            color: var(--accent);
        }

        /* --- Cabeçalho Principal (Hero) --- */
        .hero {
            text-align: center;
            padding: 4rem 1rem;
            border-bottom: 1px solid var(--border-color);
            background: radial-gradient(circle at center, #161b22 0%, #0d1117 100%);
        }

        .hero h1 {
            font-size: 3rem;
            color: #fff;
            margin-bottom: 0.5rem;
            letter-spacing: -1px;
        }

        .hero p {
            font-size: 1.2rem;
            color: var(--text-muted);
            max-width: 600px;
            margin: 0 auto;
        }

        /* --- Container Principal --- */
        .container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 3rem 1rem;
        }

        /* --- Grelha de Postagens (CSS Grid) --- */
        .posts-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 2rem;
        }

        .post-card {
            background-color: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 2rem;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            display: flex;
            flex-direction: column;
        }

        .post-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.3);
            border-color: var(--accent);
        }

        .post-meta {
            font-size: 0.85rem;
            color: var(--text-muted);
            margin-bottom: 0.75rem;
            display: flex;
            gap: 10px;
        }

        .post-category {
            color: var(--accent);
            font-weight: bold;
            text-transform: uppercase;
            font-size: 0.75rem;
        }

        .post-card h2 {
            font-size: 1.5rem;
            color: #fff;
            margin-bottom: 1rem;
            line-height: 1.3;
        }

        .post-card p {
            color: var(--text-main);
            margin-bottom: 1.5rem;
            font-size: 0.95rem;
            flex-grow: 1; /* Garante que o texto ocupe o espaço */
        }

        .btn-read-more {
            display: inline-block;
            padding: 0.5rem 1rem;
            background-color: transparent;
            border: 1px solid var(--accent);
            color: var(--accent);
            border-radius: 6px;
            font-size: 0.9rem;
            font-weight: 600;
            text-align: center;
        }

        .btn-read-more:hover {
            background-color: var(--accent);
            color: #fff;
            text-decoration: none;
        }

        /* --- Rodapé --- */
        footer {
            text-align: center;
            padding: 2rem 1rem;
            border-top: 1px solid var(--border-color);
            margin-top: 2rem;
            font-size: 0.9rem;
            color: var(--text-muted);
        }

        /* --- Responsividade --- */
        @media (max-width: 768px) {
            .hero h1 { font-size: 2.2rem; }
            .navbar { padding: 0 1rem; }
            .nav-links { gap: 1rem; }
            .nav-links a { font-size: 0.85rem; }
        }
    </style>
</head>
<body>

    <nav class="navbar">
        <div class="nav-logo">Dev_Journal</div>
        <ul class="nav-links">
            <li><a href="#home">Início</a></li>
            <li><a href="#posts">Artigos</a></li>
            <li><a href="https://github.com/[SEU_USUARIO]" target="_blank">Projetos</a></li>
            <li><a href="#sobre">Sobre</a></li>
        </ul>
    </nav>

    <header id="home" class="hero">
        <h1>[Seu Nome]'s Code Blog</h1>
        <p>Explorando o desenvolvimento web, design e novas tecnologias, um commit de cada vez.</p>
    </header>

    <main id="posts" class="container">
        <div class="posts-grid">

            <article class="post-card">
                <div class="post-meta">
                    <span class="post-category">GitHub Pages</span>
                    <span>•</span>
                    <span>26 Maio 2026</span>
                </div>
                <h2>Dominando o Deploy Estático</h2>
                <p>Aprenda como transformar um simples repositório no GitHub em um site de alta performance usando o Pages. Rápido, seguro e gratuito.</p>
                <a href="#" class="btn-read-more">Ler Artigo →</a>
            </article>

            <article class="post-card">
                <div class="post-meta">
                    <span class="post-category">CSS Moderno</span>
                    <span>•</span>
                    <span>20 Maio 2026</span>
                </div>
                <h2>A Magia do CSS Grid</h2>
                <p>Esqueça os floats e tabelas. Entenda como o CSS Grid Layout facilita a criação de estruturas complexas e responsivas com poucas linhas de código.</p>
                <a href="#" class="btn-read-more">Ler Artigo →</a>
            </article>

            <article class="post-card">
                <div class="post-meta">
                    <span class="post-category">Carreira Dev</span>
                    <span>•</span>
                    <span>15 Maio 2026</span>
                </div>
                <h2>Documentando sua Jornada</h2>
                <p>Por que manter um blog técnico é uma das melhores estratégias para acelerar seu aprendizado e construir sua marca pessoal no mercado tech.</p>
                <a href="#" class="btn-read-more">Ler Artigo →</a>
            </article>

             <article class="post-card">
                <div class="post-meta">
                    <span class="post-category">JavaScript</span>
                    <span>•</span>
                    <span>10 Maio 2026</span>
                </div>
                <h2>Async/Await Sem Mistérios</h2>
                <p>Uma guia prático para lidar com operações assíncronas no JavaScript moderno, tornando seu código mais limpo e legível.</p>
                <a href="#" class="btn-read-more">Ler Artigo →</a>
            </article>

        </div>
    </main>

    <footer>
        <p>&copy; 2026 [Seu Nome]. Feito com ⚡ e HTML/CSS.</p>
    </footer>

</body>
</html>