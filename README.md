[gemini-code-1786719116162 (4).html](https://github.com/user-attachments/files/31077317/gemini-code-1786719116162.4.html)
# house-of-espresso1<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>House of Espresso | Luxury Coffee Lahore</title>
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600;700;800&family=Montserrat:wght@300;400;500;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --gold-light: #fbe8a6;
      --gold-main: #d4af37;
      --gold-dark: #997a15;
      --bg-dark: #050507;
      --card-bg: rgba(12, 12, 15, 0.88);
      --border-gold: rgba(212, 175, 55, 0.35);
      --text-light: #f8f8fa;
      --text-sub: #b8b8c0;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Montserrat', sans-serif;
      background-color: var(--bg-dark);
      color: var(--text-light);
      min-height: 100vh;
      overflow-x: hidden;
      /* Dark Marble Texture Visual Background */
      background-image: 
        radial-gradient(circle at 75% 35%, rgba(212, 175, 55, 0.15) 0%, transparent 50%),
        radial-gradient(circle at 15% 75%, rgba(25, 20, 15, 0.95) 0%, transparent 60%),
        linear-gradient(135deg, #030304 0%, #0c0c10 100%);
    }

    /* Fixed Navigation Bar */
    header {
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 18px 5%;
      background: linear-gradient(180deg, rgba(212, 175, 55, 0.25) 0%, rgba(5, 5, 7, 0.92) 100%);
      backdrop-filter: blur(12px);
      position: fixed;
      width: 100%;
      top: 0;
      z-index: 100;
      border-bottom: 1px solid var(--border-gold);
    }

    nav ul {
      display: flex;
      list-style: none;
      gap: 35px;
    }

    nav a {
      color: var(--text-light);
      text-decoration: none;
      font-size: 0.85rem;
      letter-spacing: 2.5px;
      text-transform: uppercase;
      font-weight: 500;
      transition: all 0.3s ease;
    }

    nav a.active, nav a:hover {
      color: var(--gold-main);
      text-shadow: 0 0 10px rgba(212, 175, 55, 0.5);
    }

    /* Main Section Container */
    .hero-wrapper {
      padding: 120px 5% 40px;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
    }

    /* Luxury Gold Bordered Inner Card Frame */
    .luxury-card {
      background: var(--card-bg);
      border: 1px solid var(--border-gold);
      border-radius: 16px;
      box-shadow: 0 0 60px rgba(0, 0, 0, 0.9), inset 0 0 35px rgba(212, 175, 55, 0.08);
      width: 100%;
      max-width: 1240px;
      padding: 55px 50px;
      display: flex;
      flex-direction: column;
      position: relative;
      overflow: hidden;
    }

    /* Brand Logo & Header */
    .card-header {
      text-align: center;
      margin-bottom: 35px;
    }

    .brand-title {
      font-family: 'Cinzel', serif;
      font-size: 3rem;
      font-weight: 800;
      letter-spacing: 5px;
      background: linear-gradient(135deg, #ffffff 10%, var(--gold-main) 60%, var(--gold-light) 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      text-transform: uppercase;
    }

    .brand-subtitle {
      font-family: 'Cinzel', serif;
      font-size: 0.85rem;
      letter-spacing: 6px;
      color: var(--gold-main);
      margin-top: 6px;
      text-transform: uppercase;
    }

    .card-body {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 30px;
      position: relative;
    }

    .hero-text-content {
      flex: 1;
      max-width: 520px;
      z-index: 2;
    }

    .hero-title {
      font-family: 'Cinzel', serif;
      font-size: 3.2rem;
      line-height: 1.15;
      font-weight: 700;
      color: var(--gold-main);
      margin-bottom: 20px;
      text-transform: uppercase;
    }

    .hero-description {
      color: var(--text-sub);
      font-size: 1rem;
      line-height: 1.8;
      margin-bottom: 35px;
      font-weight: 300;
    }

    /* Action Buttons */
    .btn-group {
      display: flex;
      gap: 18px;
    }

    .btn-primary {
      background: linear-gradient(135deg, var(--gold-main) 0%, var(--gold-dark) 100%);
      color: #000;
      padding: 15px 32px;
      border-radius: 4px;
      text-decoration: none;
      font-weight: 700;
      font-size: 0.82rem;
      letter-spacing: 2px;
      text-transform: uppercase;
      transition: all 0.3s ease;
      border: 1px solid var(--gold-main);
      box-shadow: 0 4px 15px rgba(212, 175, 55, 0.2);
    }

    .btn-primary:hover {
      box-shadow: 0 0 25px rgba(212, 175, 55, 0.6);
      transform: translateY(-2px);
    }

    .btn-secondary {
      background: transparent;
      color: var(--text-light);
      padding: 15px 32px;
      border-radius: 4px;
      text-decoration: none;
      font-weight: 500;
      font-size: 0.82rem;
      letter-spacing: 2px;
      text-transform: uppercase;
      border: 1px solid var(--border-gold);
      transition: all 0.3s ease;
    }

    .btn-secondary:hover {
      border-color: var(--gold-main);
      color: var(--gold-main);
      background: rgba(212, 175, 55, 0.1);
    }

    /* Realistic Floating 3D Cup Container */
    .cup-stage {
      flex: 1.2;
      display: flex;
      justify-content: center;
      align-items: center;
      position: relative;
      height: 420px;
    }

    .cup-3d-motion {
      position: relative;
      width: 380px;
      height: 380px;
      /* Continuous floating motion toward the right */
      animation: floatToRight 5.5s ease-in-out infinite alternate;
    }

    /* Realistic Cup Image Render */
    .real-cup-img {
      width: 100%;
      height: 100%;
      object-fit: contain;
      filter: drop-shadow(-25px 30px 25px rgba(0, 0, 0, 0.95)) brightness(1.05);
      transform: rotate(4deg);
    }

    /* Motion Trail & Light Streaks Behind Cup */
    .gold-trail {
      position: absolute;
      width: 120%;
      height: 100%;
      top: 10%;
      left: -20%;
      background: radial-gradient(ellipse at center, rgba(212, 175, 55, 0.3) 0%, rgba(212, 175, 55, 0.05) 50%, transparent 70%);
      filter: blur(25px);
      z-index: 0;
      pointer-events: none;
    }

    /* Animated Steam Particles */
    .steam-box {
      position: absolute;
      top: 15px;
      left: 50%;
      transform: translateX(-50%);
      display: flex;
      gap: 16px;
      z-index: 3;
    }

    .steam-p {
      width: 10px;
      height: 70px;
      background: linear-gradient(to top, rgba(255, 255, 255, 0.5), transparent);
      border-radius: 50%;
      filter: blur(6px);
      animation: riseSteam 3.2s infinite ease-out;
    }

    .steam-p:nth-child(2) { animation-delay: 1s; height: 90px; }
    .steam-p:nth-child(3) { animation-delay: 1.8s; height: 60px; }

    /* Bottom Contact Information Bar */
    .info-bar {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      border-top: 1px solid var(--border-gold);
      margin-top: 40px;
      padding-top: 25px;
      width: 100%;
      max-width: 1240px;
      text-align: center;
      gap: 20px;
    }

    .info-card h4 {
      font-size: 0.75rem;
      letter-spacing: 2px;
      color: var(--gold-main);
      text-transform: uppercase;
      margin-bottom: 8px;
    }

    .info-card p {
      font-size: 0.95rem;
      color: var(--text-light);
      font-weight: 400;
    }

    /* Smooth 3D Floating Motion Keyframes (Moving Right) */
    @keyframes floatToRight {
      0% {
        transform: translate(-10px, 0px) rotateX(6deg) rotateY(-8deg);
      }
      50% {
        transform: translate(50px, -22px) rotateX(-4deg) rotateY(10deg) scale(1.04);
      }
      100% {
        transform: translate(95px, 8px) rotateX(8deg) rotateY(-4deg);
      }
    }

    @keyframes riseSteam {
      0% {
        transform: translateY(0) scaleX(1);
        opacity: 0;
      }
      40% {
        opacity: 0.75;
      }
      100% {
        transform: translateY(-60px) scaleX(2.8);
        opacity: 0;
      }
    }

    @media (max-width: 980px) {
      .card-body {
        flex-direction: column;
        text-align: center;
      }
      .btn-group {
        justify-content: center;
      }
      .info-bar {
        grid-template-columns: 1fr;
        gap: 20px;
      }
    }
  </style>
</head>
<body>

  <header>
    <nav>
      <ul>
        <li><a href="#" class="active">Menu</a></li>
        <li><a href="#">Our Story</a></li>
        <li><a href="#">Reservations</a></li>
        <li><a href="#">Location</a></li>
        <li><a href="#">Gallery</a></li>
      </ul>
    </nav>
  </header>

  <div class="hero-wrapper">
    <div class="luxury-card">
      
      <div class="card-header">
        <h2 class="brand-title">House of Espresso</h2>
        <p class="brand-subtitle">Lahore — Est. 2025 | DHA Phase XII</p>
      </div>

      <div class="card-body">
        
        <div class="hero-text-content">
          <h1 class="hero-title">Experience Luxury.<br>Redefine Taste.</h1>
          <p class="hero-description">Indulge in Lahore's finest artisanal espresso. Crafted to perfection with rich golden crema and roasted bean blends for true coffee connoisseurs.</p>
          
          <div class="btn-group">
            <a href="tel:0300807378" class="btn-primary">Reserve Now</a>
            <a href="tel:0300807378" class="btn-secondary">Order Online</a>
          </div>
        </div>

        <div class="cup-stage">
          <div class="gold-trail"></div>

          <div class="cup-3d-motion">
            <div class="steam-box">
              <div class="steam-p"></div>
              <div class="steam-p"></div>
              <div class="steam-p"></div>
            </div>

            <img 
              src="https://images.unsplash.com/photo-1514432324607-a09d9b4aefdd?auto=format&fit=crop&w=800&q=80" 
              alt="Luxury 3D Espresso Cup" 
              class="real-cup-img"
            />
          </div>
        </div>

      </div>

    </div>

    <div class="info-bar">
      <div class="info-card">
        <h4>Call Us</h4>
        <p><strong>0300 807378</strong></p>
      </div>
      <div class="info-card">
        <h4>Find Us</h4>
        <p>DHA Phase XII, Canal Road, Lahore, Pakistan</p>
      </div>
      <div class="info-card">
        <h4>Opening Hours</h4>
        <p>7:00 AM – 12:00 AM</p>
      </div>
    </div>
  </div>

</body>
</html>
