
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#080d0b">
  <title>ClanZone | Tu comunidad Free Fire</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: Arial, sans-serif;
      background: #080d0b;
      color: white;
    }

    header {
      padding: 20px 7%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-bottom: 1px solid #1d2923;
    }

    .logo {
      font-size: 25px;
      font-weight: bold;
    }

    .logo span {
      color: #24e68a;
    }

    nav a {
      color: #ccc;
      text-decoration: none;
      margin-left: 20px;
      font-size: 14px;
    }

    .hero {
      min-height: 570px;
      padding: 100px 8%;
      display: flex;
      flex-direction: column;
      justify-content: center;
      background: radial-gradient(ellipse at 80% 40%, #12442d 0%, #080d0b 60%);
    }

    .tag {
      color: #24e68a;
      font-size: 13px;
      margin-bottom: 20px;
      letter-spacing: 2px;
    }

    h1 {
      font-size: clamp(42px, 7vw, 75px);
      max-width: 750px;
      line-height: 1.05;
      margin-bottom: 25px;
    }

    h1 span {
      color: #24e68a;
    }

    .hero p {
      color: #aaa;
      font-size: 17px;
      max-width: 550px;
      line-height: 1.7;
      margin-bottom: 30px;
    }

    .btn {
      display: inline-block;
      width: fit-content;
      padding: 15px 25px;
      background: #24e68a;
      color: #07130c;
      text-decoration: none;
      font-weight: bold;
      border-radius: 8px;
    }

    section {
      padding: 75px 8%;
    }

    h2 {
      font-size: 32px;
      margin-bottom: 15px;
    }

    .description {
      color: #999;
      margin-bottom: 35px;
      line-height: 1.6;
    }

    .features {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
    }

    .feature {
      background: #111a15;
      border: 1px solid #24352b;
      padding: 28px;
      border-radius: 12px;
    }

    .feature h3 {
      color: #24e68a;
      margin-bottom: 12px;
    }

    .feature p {
      color: #aaa;
      line-height: 1.6;
    }

    .join {
      text-align: center;
      background: #101a14;
    }

    footer {
      text-align: center;
      padding: 30px;
      color: #777;
      border-top: 1px solid #1d2923;
      font-size: 13px;
    }

    @media (max-width: 600px) {
      header {
        padding: 18px 5%;
      }

      nav a {
        margin-left: 10px;
        font-size: 12px;
      }

      .hero {
        padding: 80px 6%;
      }

      section {
        padding: 60px 6%;
      }
    }
  </style>
</head>

<body>

  <header>
    <div class="logo">CLAN<span>ZONE</span></div>
    <nav>
      <a href="#inicio">Inicio</a>
      <a href="#funciones">Funciones</a>
      <a href="#comunidad">Comunidad</a>
    </nav>
  </header>

  <main>
    <div class="hero" id="inicio">
      <div class="tag">LA COMUNIDAD GLOBAL DE CLANES</div>

      <h1>Tu clan. Tu equipo. <span>Tu zona.</span></h1>

      <p>
        Encuentra jugadores, descubre clanes, organiza tu equipo
        y lleva tu experiencia de Free Fire al siguiente nivel.
      </p>

      <a href="#funciones" class="btn">Explorar ClanZone</a>
    </div>

    <section id="funciones">
      <h2>Todo para tu clan</h2>
      <p class="description">
        Las herramientas que necesitas para hacer crecer tu comunidad.
      </p>

      <div class="features">
        <div class="feature">
          <h3>⚔️ Clanes</h3>
          <p>Crea tu propio clan y administra a tus integrantes.</p>
        </div>

        <div class="feature">
          <h3>🎮 Jugadores</h3>
          <p>Encuentra compañeros y conoce nuevos jugadores.</p>
        </div>

        <div class="feature">
          <h3>🏆 Torneos</h3>
          <p>Organiza competencias y reúne a tu equipo.</p>
        </div>

        <div class="feature">
          <h3>🌎 Comunidad</h3>
          <p>Conecta con clanes y jugadores de diferentes países.</p>
        </div>
      </div>
    </section>

    <section class="join" id="comunidad">
      <h2>Tu comunidad comienza aquí</h2>
      <p class="description">
        ClanZone está construyendo un espacio para los clanes de todo el mundo.
      </p>
      <a href="#inicio" class="btn">Conocer ClanZone</a>
    </section>
  </main>

  <footer>
    ClanZone © 2026 · Proyecto independiente.
    No afiliado oficialmente a Garena ni a Free Fire.
  </footer>

</body>
</html>

