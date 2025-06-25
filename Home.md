<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Brecho044</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;700&display=swap" rel="stylesheet">
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Montserrat', sans-serif;
        }
        body {
            background-color: #fffaf7;
            color: #333;
        }
        header {
            background-color: #000;
            color: #fff;
            padding: 20px;
            text-align: center;
        }
        header h1 {
            font-size: 2.5rem;
        }
        header p {
            font-style: italic;
            margin-top: 5px;
        }
        .vitrine {
            padding: 40px 20px;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            max-width: 1200px;
            margin: auto;
        }
        .vitrine img {
            width: 100%;
            height: auto;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }
        .sobre, .contato {
            padding: 40px 20px;
            max-width: 800px;
            margin: auto;
        }
        .sobre h2, .contato h2 {
            margin-bottom: 20px;
            font-size: 1.8rem;
        }
        footer {
            background-color: #000;
            color: #fff;
            text-align: center;
            padding: 20px;
            margin-top: 40px;
        }
        .icones {
            display: flex;
            gap: 20px;
            justify-content: center;
            margin-top: 10px;
        }
        .icones span {
            background-color: #ddd;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.2rem;
        }
    </style>
</head>
<body>
    <header>
        <h1>Brecho044</h1>
        <p>"Sempre bem vestida!"</p>
    </header>

    <section class="vitrine">
        <img src="/mnt/data/camiseta_feminina_preta_renda_barra_brecho_777_1_fee34c7e9c86f8bd99f39176a52c4b91.webp" alt="Blusa preta com detalhe rendado">
        <img src="/mnt/data/Camiseta-Zara-Figura-Feminina-Preta-M-1.webp" alt="Camiseta com rosto estilizado">
        <img src="/mnt/data/como-montar-um-brecho.webp" alt="Araras de roupas com bolsas">
        <img src="/mnt/data/como-montar-um-brecho-online.jpg" alt="Araras coloridas">
        <img src="/mnt/data/e6a5979b926571fd09ae9f1e4ce45e73.jpg" alt="Looks montados com jeans e moletom">
        <img src="/mnt/data/images.jpeg" alt="Camiseta Iron Maiden estilo retrô">
    </section>

    <section class="sobre">
        <h2>Sobre o Brechó</h2>
        <p>
            O Brecho044 é um espaço pensado para quem ama moda consciente, peças únicas e estilo com personalidade. Trabalhamos com curadoria de roupas de qualidade, promovendo o reuso e a valorização da diversidade de estilos. Aqui você encontra o que precisa para se vestir bem, gastando pouco e colaborando com o meio ambiente.
        </p>
    </section>

    <section class="contato">
        <h2>Contato</h2>
        <p>Estamos localizados na Rua da Moda, 123 – Centro.</p>
        <div class="icones">
            <span>📸</span>
            <span>📧</span>
            <span>📍</span>
        </div>
    </section>

    <footer>
        <p>&copy; 2025 Brecho044. Todos os direitos reservados.</p>
    </footer>
</body>
</html>
