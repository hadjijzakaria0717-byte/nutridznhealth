<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NutriDz n Health</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=Plus+Jakarta+Sans:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  :root {
    --green: #1D9E75;
    --green-light: #E1F5EE;
    --green-dark: #085041;
    --amber: #EF9F27;
    --amber-light: #FAEEDA;
    --coral: #D85A30;
    --coral-light: #FAECE7;
    --bg: #FAFDF9;
    --text: #0A1A13;
    --text-muted: #3B6D50;
    --white: #ffffff;
    --border: rgba(29,158,117,0.15);
  }
  body {
    font-family: 'Plus Jakarta Sans', sans-serif;
    background: var(--bg);
    color: var(--text);
    overflow-x: hidden;
  }
  /* NAV */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    display: flex; align-items: center; justify-content: space-between;
    padding: 1rem 2.5rem;
    background: rgba(250,253,249,0.92);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid var(--border);
  }
  .logo {
    font-family: 'Syne', sans-serif;
    font-weight: 800; font-size: 1.3rem;
    color: var(--green-dark);
    display: flex; align-items: center; gap: 0.5rem;
  }
  .logo-icon {
    width: 36px; height: 36px; background: var(--green);
    border-radius: 10px; display: flex; align-items: center; justify-content: center;
    font-size: 1.1rem;
  }
  .nav-links { display: flex; gap: 2rem; list-style: none; }
  .nav-links a { text-decoration: none; color: var(--text-muted); font-size: 0.9rem; font-weight: 500; transition: color 0.2s; }
  .nav-links a:hover { color: var(--green); }
  .nav-cta {
    background: var(--green); color: white; border: none; border-radius: 50px;
    padding: 0.6rem 1.4rem; font-size: 0.9rem; font-weight: 600; cursor: pointer;
    font-family: inherit; transition: background 0.2s, transform 0.15s;
  }
  .nav-cta:hover { background: var(--green-dark); transform: translateY(-1px); }

  /* HERO */
  .hero {
    min-height: 100vh;
    display: flex; align-items: center; justify-content: center;
    padding: 7rem 2rem 4rem;
    position: relative; overflow: hidden;
    background: linear-gradient(160deg, #E1F5EE 0%, #FAFDF9 50%, #FAEEDA 100%);
  }
  .hero-blobs {
    position: absolute; inset: 0; pointer-events: none; overflow: hidden;
  }
  .blob {
    position: absolute; border-radius: 50%; filter: blur(60px); opacity: 0.35;
    animation: float 8s ease-in-out infinite alternate;
  }
  .blob1 { width: 400px; height: 400px; background: var(--green); top: -100px; right: -100px; animation-delay: 0s; }
  .blob2 { width: 300px; height: 300px; background: var(--amber); bottom: -50px; left: 10%; animation-delay: 2s; }
  .blob3 { width: 200px; height: 200px; background: var(--coral); top: 40%; right: 20%; animation-delay: 4s; }
  @keyframes float { from { transform: translate(0,0) scale(1); } to { transform: translate(20px,30px) scale(1.08); } }

  .hero-inner {
    max-width: 900px; text-align: center; position: relative; z-index: 2;
  }
  .hero-badge {
    display: inline-flex; align-items: center; gap: 0.5rem;
    background: var(--white); border: 1px solid var(--border);
    border-radius: 50px; padding: 0.4rem 1rem; font-size: 0.82rem;
    color: var(--green-dark); font-weight: 600; margin-bottom: 1.5rem;
    box-shadow: 0 2px 12px rgba(29,158,117,0.12);
    animation: slideDown 0.6s ease both;
  }
  .badge-dot { width: 8px; height: 8px; border-radius: 50%; background: var(--green); animation: pulse 2s ease infinite; }
  @keyframes pulse { 0%,100%{opacity:1;transform:scale(1)} 50%{opacity:0.5;transform:scale(1.4)} }
  @keyframes slideDown { from{opacity:0;transform:translateY(-16px)} to{opacity:1;transform:translateY(0)} }

  .hero h1 {
    font-family: 'Syne', sans-serif;
    font-size: clamp(2.6rem, 6vw, 4.5rem);
    font-weight: 800; line-height: 1.1;
    color: var(--text);
    margin-bottom: 1.2rem;
    animation: slideUp 0.7s 0.1s ease both;
  }
  .hero h1 span { color: var(--green); }
  .hero p {
    font-size: 1.15rem; color: var(--text-muted); line-height: 1.75;
    max-width: 600px; margin: 0 auto 2.2rem;
    animation: slideUp 0.7s 0.2s ease both;
  }
  @keyframes slideUp { from{opacity:0;transform:translateY(20px)} to{opacity:1;transform:translateY(0)} }

  .hero-actions {
    display: flex; gap: 1rem; justify-content: center; flex-wrap: wrap;
    animation: slideUp 0.7s 0.3s ease both;
  }
  .btn-primary {
    background: var(--green); color: white; border: none;
    border-radius: 50px; padding: 0.85rem 2rem; font-size: 1rem;
    font-weight: 600; cursor: pointer; font-family: inherit;
    transition: all 0.2s; display: flex; align-items: center; gap: 0.5rem;
  }
  .btn-primary:hover { background: var(--green-dark); transform: translateY(-2px); box-shadow: 0 8px 24px rgba(29,158,117,0.3); }
  .btn-secondary {
    background: white; color: var(--green-dark); border: 1.5px solid var(--green);
    border-radius: 50px; padding: 0.85rem 2rem; font-size: 1rem;
    font-weight: 600; cursor: pointer; font-family: inherit;
    transition: all 0.2s;
  }
  .btn-secondary:hover { background: var(--green-light); transform: translateY(-2px); }

  /* PHONE MOCKUP */
  .hero-phone {
    margin: 3.5rem auto 0;
    width: 260px; height: 480px;
    background: var(--white);
    border-radius: 40px;
    border: 3px solid rgba(29,158,117,0.3);
    box-shadow: 0 30px 80px rgba(29,158,117,0.18), 0 8px 24px rgba(0,0,0,0.08);
    overflow: hidden; position: relative;
    animation: phoneFloat 6s ease-in-out infinite;
  }
  @keyframes phoneFloat { 0%,100%{transform:translateY(0) rotate(-1deg)} 50%{transform:translateY(-12px) rotate(1deg)} }
  .phone-notch {
    width: 80px; height: 20px; background: rgba(0,0,0,0.06);
    border-radius: 0 0 16px 16px; margin: 0 auto;
  }
  .phone-header {
    background: var(--green); padding: 1rem 1.2rem 0.8rem;
    color: white;
  }
  .phone-header h4 { font-family: 'Syne', sans-serif; font-size: 0.85rem; font-weight: 700; }
  .phone-header p { font-size: 0.65rem; opacity: 0.8; margin-top: 2px; }
  .phone-score-ring {
    width: 64px; height: 64px; border-radius: 50%;
    border: 4px solid rgba(255,255,255,0.4);
    display: flex; align-items: center; justify-content: center;
    margin: 0.5rem auto 0;
    background: rgba(255,255,255,0.15);
  }
  .phone-score-ring span { font-family: 'Syne', sans-serif; font-size: 1.3rem; font-weight: 800; color: white; }
  .phone-body { padding: 0.8rem 1rem; }
  .phone-meal {
    display: flex; align-items: center; gap: 0.6rem;
    background: var(--green-light); border-radius: 10px;
    padding: 0.5rem 0.7rem; margin-bottom: 0.5rem;
  }
  .meal-emoji { font-size: 1.2rem; }
  .meal-info { flex: 1; }
  .meal-name { font-size: 0.65rem; font-weight: 600; color: var(--green-dark); }
  .meal-kcal { font-size: 0.58rem; color: var(--text-muted); }
  .meal-bar { height: 4px; background: var(--border); border-radius: 2px; margin-top: 2px; overflow: hidden; }
  .meal-fill { height: 100%; background: var(--green); border-radius: 2px; }
  .phone-tip {
    background: var(--amber-light); border-radius: 10px;
    padding: 0.5rem 0.7rem; margin-top: 0.5rem;
    font-size: 0.6rem; color: #633806; font-weight: 500; line-height: 1.4;
  }

  /* STATS */
  .stats-bar {
    background: var(--green-dark); color: white;
    display: flex; justify-content: space-around; flex-wrap: wrap;
    padding: 2.5rem 2rem; gap: 2rem;
  }
  .stat { text-align: center; }
  .stat-num { font-family: 'Syne', sans-serif; font-size: 2.2rem; font-weight: 800; color: var(--amber); }
  .stat-label { font-size: 0.85rem; opacity: 0.8; margin-top: 0.2rem; }

  /* FEATURES */
  .features {
    padding: 5rem 2rem;
    max-width: 1100px; margin: 0 auto;
  }
  .section-label {
    font-size: 0.78rem; font-weight: 700; letter-spacing: 0.12em;
    text-transform: uppercase; color: var(--green); margin-bottom: 0.5rem;
  }
  .section-title {
    font-family: 'Syne', sans-serif; font-size: clamp(1.8rem, 3vw, 2.6rem);
    font-weight: 800; margin-bottom: 0.8rem; color: var(--text);
  }
  .section-sub { font-size: 1rem; color: var(--text-muted); max-width: 520px; line-height: 1.7; }
  .features-grid {
    display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 1.5rem; margin-top: 3rem;
  }
  .feat-card {
    background: var(--white); border: 1px solid var(--border);
    border-radius: 20px; padding: 1.8rem;
    transition: transform 0.2s, box-shadow 0.2s;
  }
  .feat-card:hover { transform: translateY(-4px); box-shadow: 0 16px 40px rgba(29,158,117,0.12); }
  .feat-icon {
    width: 52px; height: 52px; border-radius: 14px;
    display: flex; align-items: center; justify-content: center;
    font-size: 1.4rem; margin-bottom: 1rem;
  }
  .feat-card h3 { font-family: 'Syne', sans-serif; font-size: 1.05rem; font-weight: 700; margin-bottom: 0.5rem; }
  .feat-card p { font-size: 0.88rem; color: var(--text-muted); line-height: 1.65; }

  /* HOW IT WORKS */
  .how {
    background: var(--green-dark); padding: 5rem 2rem; color: white;
  }
  .how-inner { max-width: 900px; margin: 0 auto; }
  .how .section-label { color: var(--amber); }
  .how .section-title { color: white; }
  .how .section-sub { color: rgba(255,255,255,0.7); }
  .steps { display: flex; gap: 1.5rem; margin-top: 3rem; flex-wrap: wrap; }
  .step {
    flex: 1; min-width: 200px;
    background: rgba(255,255,255,0.07); border-radius: 20px;
    padding: 1.8rem; border: 1px solid rgba(255,255,255,0.12);
    position: relative;
  }
  .step-num {
    width: 40px; height: 40px; border-radius: 50%;
    background: var(--amber); display: flex; align-items: center; justify-content: center;
    font-family: 'Syne', sans-serif; font-weight: 800; color: #412402;
    margin-bottom: 1rem; font-size: 1rem;
  }
  .step h4 { font-family: 'Syne', sans-serif; font-size: 1rem; font-weight: 700; margin-bottom: 0.4rem; }
  .step p { font-size: 0.85rem; color: rgba(255,255,255,0.65); line-height: 1.6; }

  /* AUDIENCE */
  .audience { padding: 5rem 2rem; background: var(--green-light); }
  .audience-inner { max-width: 1100px; margin: 0 auto; }
  .audience-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 1.2rem; margin-top: 3rem; }
  .audience-card {
    background: var(--white); border-radius: 18px; padding: 1.6rem;
    border: 1px solid var(--border); text-align: center;
    transition: transform 0.2s;
  }
  .audience-card:hover { transform: translateY(-3px); }
  .audience-card .icon { font-size: 2.5rem; margin-bottom: 0.8rem; }
  .audience-card h4 { font-family: 'Syne', sans-serif; font-size: 1rem; font-weight: 700; margin-bottom: 0.4rem; }
  .audience-card p { font-size: 0.85rem; color: var(--text-muted); line-height: 1.6; }

  /* TEAM */
  .team { padding: 5rem 2rem; max-width: 1100px; margin: 0 auto; }
  .team-grid { display: flex; gap: 1rem; flex-wrap: wrap; justify-content: center; margin-top: 2.5rem; }
  .team-card {
    background: var(--white); border: 1px solid var(--border);
    border-radius: 16px; padding: 1.2rem 1.5rem;
    display: flex; align-items: center; gap: 0.9rem;
    min-width: 200px;
  }
  .team-avatar {
    width: 46px; height: 46px; border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-family: 'Syne', sans-serif; font-weight: 700;
    font-size: 0.9rem; flex-shrink: 0;
  }
  .team-info h5 { font-family: 'Syne', sans-serif; font-size: 0.9rem; font-weight: 700; }
  .team-info span { font-size: 0.75rem; color: var(--text-muted); }

  /* CTA */
  .cta-section {
    background: linear-gradient(135deg, var(--green) 0%, var(--green-dark) 100%);
    padding: 5rem 2rem; text-align: center; color: white;
  }
  .cta-section h2 { font-family: 'Syne', sans-serif; font-size: 2.2rem; font-weight: 800; margin-bottom: 1rem; }
  .cta-section p { font-size: 1rem; opacity: 0.85; max-width: 500px; margin: 0 auto 2rem; }
  .cta-btn {
    background: var(--amber); color: #412402; border: none;
    border-radius: 50px; padding: 1rem 2.5rem; font-size: 1rem;
    font-weight: 700; cursor: pointer; font-family: 'Syne', sans-serif;
    transition: all 0.2s; letter-spacing: 0.02em;
  }
  .cta-btn:hover { background: #FAC775; transform: translateY(-2px); box-shadow: 0 8px 28px rgba(0,0,0,0.2); }

  /* FOOTER */
  footer {
    background: var(--text); color: rgba(255,255,255,0.6);
    padding: 2.5rem 2rem; text-align: center;
  }
  footer .logo { justify-content: center; color: white; margin-bottom: 1rem; }
  footer p { font-size: 0.82rem; }
  footer a { color: var(--green); text-decoration: none; }
</style>
</head>
<body>

<nav>
  <div class="logo">
    <div class="logo-icon">🥗</div>
    NutriDz<span style="color:var(--green)">n</span>Health
  </div>
  <ul class="nav-links">
    <li><a href="#features">Fonctionnalités</a></li>
    <li><a href="#how">Comment ça marche</a></li>
    <li><a href="#team">Équipe</a></li>
  </ul>
  <button class="nav-cta">Télécharger</button>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-blobs">
    <div class="blob blob1"></div>
    <div class="blob blob2"></div>
    <div class="blob blob3"></div>
  </div>
  <div class="hero-inner">
    <div class="hero-badge">
      <div class="badge-dot"></div>
      Application nutritionnelle 100% algérienne 🇩🇿
    </div>
    <h1>Mangez mieux,<br><span>à l'algérienne</span></h1>
    <p>Suivez votre alimentation avec une base de données adaptée à la cuisine algérienne. Calculez votre score nutritionnel, découvrez vos carences et atteignez vos objectifs santé.</p>
    <div class="hero-actions">
      <button class="btn-primary">📱 Télécharger l'app</button>
      <button class="btn-secondary">En savoir plus →</button>
    </div>
    <div class="hero-phone">
      <div class="phone-notch"></div>
      <div class="phone-header">
        <h4>NutriDz n Health</h4>
        <p>Bilan du jour — Mercredi</p>
        <div class="phone-score-ring"><span>74</span></div>
      </div>
      <div class="phone-body">
        <div style="font-size:0.6rem;color:var(--text-muted);margin-bottom:0.4rem;font-weight:600">REPAS DU JOUR</div>
        <div class="phone-meal">
          <div class="meal-emoji">🍲</div>
          <div class="meal-info">
            <div class="meal-name">Chorba frik</div>
            <div class="meal-kcal">320 kcal · 18g protéines</div>
            <div class="meal-bar"><div class="meal-fill" style="width:65%"></div></div>
          </div>
        </div>
        <div class="phone-meal">
          <div class="meal-emoji">🥙</div>
          <div class="meal-info">
            <div class="meal-name">Galette + fromage</div>
            <div class="meal-kcal">210 kcal · 8g protéines</div>
            <div class="meal-bar"><div class="meal-fill" style="width:40%"></div></div>
          </div>
        </div>
        <div class="phone-tip">💡 <strong>Conseil :</strong> Ajoutez des légumineuses à votre dîner pour compléter vos apports en fibres.</div>
      </div>
    </div>
  </div>
</section>

<!-- STATS -->
<div class="stats-bar">
  <div class="stat"><div class="stat-num">500+</div><div class="stat-label">Aliments algériens référencés</div></div>
  <div class="stat"><div class="stat-num">3</div><div class="stat-label">Profils utilisateurs</div></div>
  <div class="stat"><div class="stat-num">NutriDz</div><div class="stat-label">Score nutritionnel adapté</div></div>
  <div class="stat"><div class="stat-num">100%</div><div class="stat-label">Adapté à la culture locale</div></div>
</div>

<!-- FEATURES -->
<section class="features" id="features">
  <div class="section-label">Fonctionnalités</div>
  <h2 class="section-title">Tout ce dont vous avez besoin</h2>
  <p class="section-sub">Une application conçue spécifiquement pour les habitudes alimentaires et les plats traditionnels algériens.</p>
  <div class="features-grid">
    <div class="feat-card">
      <div class="feat-icon" style="background:var(--green-light)">🥗</div>
      <h3>Base de données algérienne</h3>
      <p>Couscous, chorba, berkoukes, chakhchoukha… tous vos plats préférés sont dans notre base de données.</p>
    </div>
    <div class="feat-card">
      <div class="feat-icon" style="background:var(--amber-light)">📊</div>
      <h3>NutriDz Score</h3>
      <p>Un algorithme innovant qui évalue la qualité nutritionnelle de votre alimentation selon vos besoins personnels.</p>
    </div>
    <div class="feat-card">
      <div class="feat-icon" style="background:var(--coral-light)">🔔</div>
      <h3>Conseils personnalisés</h3>
      <p>Des recommandations adaptées à votre profil, vos objectifs et votre mode de vie.</p>
    </div>
    <div class="feat-card">
      <div class="feat-icon" style="background:var(--green-light)">📈</div>
      <h3>Suivi quotidien</h3>
      <p>Visualisez vos macros, micronutriments et l'évolution de vos habitudes alimentaires.</p>
    </div>
    <div class="feat-card">
      <div class="feat-icon" style="background:var(--amber-light)">👩‍⚕️</div>
      <h3>Espace professionnel</h3>
      <p>Les diététiciens peuvent suivre leurs patients et exporter des rapports nutritionnels détaillés.</p>
    </div>
    <div class="feat-card">
      <div class="feat-icon" style="background:var(--coral-light)">🎯</div>
      <h3>Objectifs santé</h3>
      <p>Perte de poids, prise de masse, équilibre alimentaire ou gestion d'une pathologie chronique.</p>
    </div>
  </div>
</section>

<!-- HOW IT WORKS -->
<section class="how" id="how">
  <div class="how-inner">
    <div class="section-label">Comment ça marche</div>
    <h2 class="section-title">Simple, rapide, efficace</h2>
    <p class="section-sub">En 3 étapes, commencez à mieux comprendre et améliorer votre alimentation.</p>
    <div class="steps">
      <div class="step">
        <div class="step-num">1</div>
        <h4>Créez votre profil</h4>
        <p>Renseignez votre âge, poids, objectifs et préférences alimentaires.</p>
      </div>
      <div class="step">
        <div class="step-num">2</div>
        <h4>Journalisez vos repas</h4>
        <p>Ajoutez vos plats algériens directement depuis notre base de données.</p>
      </div>
      <div class="step">
        <div class="step-num">3</div>
        <h4>Analysez & progressez</h4>
        <p>Consultez votre NutriDz Score et suivez vos conseils personnalisés.</p>
      </div>
    </div>
  </div>
</section>

<!-- AUDIENCE -->
<section class="audience">
  <div class="audience-inner">
    <div class="section-label">Pour qui ?</div>
    <h2 class="section-title">Une app pour tous</h2>
    <div class="audience-grid">
      <div class="audience-card">
        <div class="icon">👤</div>
        <h4>Grand public</h4>
        <p>Suivez votre alimentation quotidienne et adoptez de meilleures habitudes.</p>
      </div>
      <div class="audience-card">
        <div class="icon">👩‍⚕️</div>
        <h4>Diététiciens</h4>
        <p>Gérez vos patients et accédez à des rapports nutritionnels détaillés.</p>
      </div>
      <div class="audience-card">
        <div class="icon">🏃</div>
        <h4>Sportifs</h4>
        <p>Optimisez vos apports nutritionnels selon vos objectifs de performance.</p>
      </div>
      <div class="audience-card">
        <div class="icon">🏥</div>
        <h4>Professionnels de santé</h4>
        <p>Un outil clinique adapté au contexte alimentaire algérien.</p>
      </div>
    </div>
  </div>
</section>

<!-- TEAM -->
<section class="team" id="team">
  <div style="text-align:center">
    <div class="section-label">L'équipe</div>
    <h2 class="section-title">Développé par des étudiants USTHB</h2>
    <p class="section-sub" style="margin: 0 auto">Master 2 Nutrition Humaine et Diététique — Université des Sciences et de la Technologie Houari Boumediene, Alger (2025–2026)</p>
  </div>
  <div class="team-grid">
    <div class="team-card">
      <div class="team-avatar" style="background:var(--green-light);color:var(--green-dark)">BN</div>
      <div class="team-info"><h5>Bentahar Nazim</h5><span>Co-auteur</span></div>
    </div>
    <div class="team-card">
      <div class="team-avatar" style="background:var(--amber-light);color:#633806">AR</div>
      <div class="team-info"><h5>Aci Redha</h5><span>Co-auteur</span></div>
    </div>
    <div class="team-card">
      <div class="team-avatar" style="background:var(--coral-light);color:#712B13">HZ</div>
      <div class="team-info"><h5>Hadjij Zakaria</h5><span>Co-auteur</span></div>
    </div>
    <div class="team-card">
      <div class="team-avatar" style="background:#E6F1FB;color:#0C447C">BA</div>
      <div class="team-info"><h5>Boucherat Amine Mourad</h5><span>Co-auteur</span></div>
    </div>
    <div class="team-card">
      <div class="team-avatar" style="background:#EEEDFE;color:#3C3489">GI</div>
      <div class="team-info"><h5>Mme Gouaref Ines</h5><span>Encadrante principale</span></div>
    </div>
    <div class="team-card">
      <div class="team-avatar" style="background:#EAF3DE;color:#27500A">GS</div>
      <div class="team-info"><h5>M. Galleze Samy</h5><span>Algorithme NutriDz Score</span></div>
    </div>
  </div>
</section>

<!-- CTA -->
<section class="cta-section">
  <h2>Prêt à mieux manger ?</h2>
  <p>Rejoignez des milliers d'Algériens qui prennent soin de leur santé avec NutriDz n Health.</p>
  <button class="cta-btn">📱 Télécharger gratuitement</button>
</section>

<!-- FOOTER -->
<footer>
  <div class="logo">
    <div class="logo-icon">🥗</div>
    NutriDz n Health
  </div>
  <p>© 2025–2026 NutriDz n Health — USTHB, Alger 🇩🇿 &nbsp;|&nbsp; <a href="#">Contact</a></p>
</footer>

</body>
</html>
