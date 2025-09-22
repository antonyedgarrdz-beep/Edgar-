<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mundo Gamer</title>
    <link rel="stylesheet" href="estilos.css">
    <style>
        body {
            font-family: 'Arial', sans-serif;
            background-color: #f0f0f0;
            color: #333;
            margin: 0;
            padding: 0;
            text-align: center;
        }

        header {
            background-color: #3a3a3a;
            color: #fff;
            padding: 10px 0;
            border-bottom: 5px solid #ff8c00;
        }

        nav ul {
            list-style: none;
            padding: 0;
            margin: 0;
            display: flex;
            justify-content: center;
        }

        nav ul li {
            margin: 0 20px;
        }

        nav ul li a {
            color: #fff;
            text-decoration: none;
            font-weight: bold;
            font-size: 1.1em;
            transition: color 0.3s;
        }

        nav ul li a:hover {
            color: #ff8c00;
        }

        #hero-section {
            padding: 50px 20px;
            background-color: #fff;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }

        #hero-section h1 {
            font-size: 3.5em;
            color: #ff8c00;
            margin: 0;
        }

        #hero-section p {
            font-size: 1.2em;
            color: #555;
            margin-top: 10px;
        }

        .mando-container {
            margin-top: 20px;
        }

        .mando-container img {
            width: 80%;
            max-width: 400px;
            height: auto;
        }

        #content-sections {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 20px;
            padding: 30px 20px;
        }

        .info-box {
            background-color: #fff;
            border: 1px solid #ddd;
            padding: 25px;
            width: 100%;
            max-width: 450px;
            text-align: left;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        .info-box h2 {
            color: #ff8c00;
            border-bottom: 2px solid #ff8c00;
            padding-bottom: 10px;
            margin-top: 0;
        }

        .info-box ul {
            list-style-type: none;
            padding: 0;
        }

        .info-box ul li {
            margin-bottom: 10px;
            position: relative;
            padding-left: 20px;
        }

        .info-box ul li::before {
            content: '🎮';
            position: absolute;
            left: 0;
            color: #ff8c00;
        }

        #about-us p {
            line-height: 1.6;
        }
    </style>
</head>
<body>

    <header>
        <nav>
            <ul>
                <li><a href="#inicio">inicio</a></li>
                <li><a href="#noticias">noticias</a></li>
                <li><a href="#juegos">juegos</a></li>
                <li><a href="#comunidad">comunidad</a></li>
                <li><a href="#contacto">contacto</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <section id="hero-section">
            <div class="mando-container">
                <h1>MUNDO GAMER</h1>
                <p>Bienvenido a nuestra Página de videojuegos</p>
                <img src="https://i.ibb.co/L95tF2f/control-gamer.png" alt="Logo de Mundo Gamer">
            </div>
        </section>

        <section id="content-sections">
            <div class="info-box" id="about-us">
                <h2>Sobre nosotros</h2>
                <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.</p>
            </div>

            <div class="info-box" id="services">
                <h2>Servicios</h2>
                <ul>
                    <li>Noticias</li>
                    <li>Reseñas</li>
                    <li>Foros de jugadores</li>
                </ul>
            </div>
        </section>
    </main>

</body>
</html>
