<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Agrinho - Educação e Sustentabilidade</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background-color: #f4f9e8;
            color: #333;
        }

        header {
            background: #2e7d32;
            color: white;
            padding: 20px;
            text-align: center;
        }

        header h1 {
            font-size: 38px;
        }

        nav {
            background: #1b5e20;
            padding: 12px;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 0 15px;
            font-weight: bold;
        }

        nav a:hover {
            color: #ffeb3b;
        }

        .banner {
            background: linear-gradient(rgba(0, 80, 0, 0.5), rgba(0, 80, 0, 0.5)),
                        url("https://images.unsplash.com/photo-1500382017468-9049fed747ef");
            background-size: cover;
            background-position: center;
            height: 350px;

            display: flex;
            justify-content: center;
            align-items: center;
            text-align: center;
            color: white;
        }

        .banner h2 {
            font-size: 42px;
        }

        .conteudo {
            max-width: 1100px;
            margin: 40px auto;
            padding: 20px;
        }

        .conteudo h2 {
            color: #2e7d32;
            margin-bottom: 15px;
        }

        .cards {
            display: flex;
            gap: 20px;
            margin-top: 30px;
            flex-wrap: wrap;
        }

        .card {
            background: white;
            padding: 25px;
            border-radius: 10px;
            box-shadow: 0 3px 10px rgba(0,0,0,0.15);
            flex: 1;
            min-width: 250px;
        }

        .card h3 {
            color: #388e3c;
            margin-bottom: 10px;
        }

        .botao {
            display: inline-block;
            margin-top: 20px;
            background: #f9a825;
            color: white;
            padding: 12px 25px;
            border-radius: 8px;
            text-decoration: none;
            font-weight: bold;
        }

        .botao:hover {
            background: #f57f17;
        }

        footer {
            background: #1b5e20;
            color: white;
            text-align: center;
            padding: 20px;
            margin-top: 40px;
        }
    </style>
</head>

<body>

    <header>
        <h1>🌱 Agrinho</h1>
        <p>Educação, campo e sustentabilidade</p>
    </header>

    <nav>
        <a href="#inicio">Início</a>
        <a href="#sobre">Sobre</a>
        <a href="#projetos">Projetos</a>
        <a href="#contato">Contato</a>
    </nav>

    <section class="banner" id="inicio">
        <div>
            <h2>Construindo um futuro melhor</h2>
            <p>Educação e sustentabilidade para transformar o mundo.</p>
        </div>
    </section>

    <section class="conteudo" id="sobre">
        <h2>Sobre o Agrinho</h2>

        <p>
            O Agrinho é um programa educacional que aborda temas importantes
            relacionados à educação, cidadania, sustentabilidade e à relação
            entre o campo e a cidade.
        </p>

        <div class="cards">

            <div class="card">
                <h3>📚 Educação</h3>
                <p>
                    Incentivar o aprendizado e estimular os estudantes a
                    desenvolverem conhecimentos para o futuro.
                </p>
            </div>

            <div class="card">
                <h3>🌳 Sustentabilidade</h3>
                <p>
                    Promover atitudes responsáveis para preservar o meio
                    ambiente e utilizar os recursos naturais de forma consciente.
                </p>
            </div>

            <div class="card">
                <h3>🚜 Campo e Cidade</h3>
                <p>
                    Valorizar a importância da agricultura e mostrar a relação
                    entre as atividades rurais e a vida nas cidades.
                </p>
            </div>

        </div>

        <a href="#projetos" class="botao">Conheça os projetos</a>
    </section>

    <section class="conteudo" id="projetos">
        <h2>Projetos</h2>

        <p>
            Os estudantes podem desenvolver projetos, pesquisas, desenhos,
            textos e outras atividades relacionadas aos temas do Agrinho.
        </p>
    </section>

    <section class="conteudo" id="contato">
        <h2>Contato</h2>

        <p>
            Entre em contato com sua escola ou responsável pelo projeto para
            obter mais informações.
        </p>
    </section>

    <footer>
        <p>🌱 Projeto Agrinho - Educação e Sustentabilidade</p>
        <p>© 2026 - Página educativa</p>
    </footer>

</body>
</html>
