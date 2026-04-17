<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Experiencias Villuendas</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;700&family=Inter:wght@300;400;600&display=swap" rel="stylesheet">
  <style>
    body {
      margin: 0;
      font-family: 'Inter', sans-serif;
      background: linear-gradient(180deg, #020617, #0f172a);
      color: #f8fafc;
      overflow-x: hidden;
    }
    .hero {
      height: 90vh;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      background: url('https://images.unsplash.com/photo-1544966503-7cc5ac882d5f') center/cover no-repeat;
      position: relative;
    }
    .hero::after {
      content: '';
      position: absolute;
      inset: 0;
      background: rgba(2,6,23,0.6);
    }
    .hero-content {
      position: relative;
      z-index: 2;
      animation: fadeIn 1.5s ease;
    }
    h1 {
      font-family: 'Playfair Display', serif;
      font-size: 3rem;
      margin-bottom: 10px;
    }
    p {
      font-size: 1.1rem;
      line-height: 1.6;
    }
    .container {
      max-width: 900px;
      margin: 0 auto;
      padding: 60px 20px;
    }
    .card {
      background: rgba(30,41,59,0.6);
      backdrop-filter: blur(10px);
      border-radius: 20px;
      padding: 25px;
      margin: 30px 0;
      display: flex;
      gap: 20px;
      align-items: center;
      animation: fadeUp 1s ease;
    }
    .card img {
      width: 120px;
      height: 120px;
      object-fit: cover;
      border-radius: 16px;
    }
    .cta {
      text-align: center;
      margin-top: 60px;
    }
    button {
      background: linear-gradient(90deg, #38bdf8, #6366f1);
      border: none;
      padding: 16px 30px;
      font-size: 1.1rem;
      border-radius: 999px;
      cursor: pointer;
      color: white;
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }
    button:hover {
      transform: translateY(-3px);
      box-shadow: 0 10px 25px rgba(99,102,241,0.4);
    }
    .footer {
      margin-top: 80px;
      text-align: center;
      color: #94a3b8;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px);} 
      to { opacity: 1; transform: translateY(0);} 
    }
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(40px);} 
      to { opacity: 1; transform: translateY(0);} 
    }
  </style>
</head>
<body>

  <section class="hero">
    <div class="hero-content">
      <h1>✨ Tu experiencia de hoy</h1>
      <p>No es un plan. Es una historia que empieza esta tarde.</p>
    </div>
  </section>

  <div class="container">
    <p>Hola Alba,</p>
    <p>Esto no es una cita cualquiera. Es una experiencia diseñada para compensar semanas intensas, decisiones no tomadas… y alguna que otra piparra del pasado.</p>

    <div class="card">
      <img src="https://images.unsplash.com/photo-1578926375605-eaf7559b1458" />
      <div>
        <h2>🎨 Arte</h2>
        <p>Centro de Arte Hortensia Herrero. Para reconectar con lo bonito.</p>
      </div>
    </div>

    <div class="card">
      <img src="https://images.unsplash.com/photo-1559339352-11d035aa65de" />
      <div>
        <h2>🍽️ Cena secreta</h2>
        <p>Un sitio elegido por adelantado. Esta vez, todo juega a favor.</p>
      </div>
    </div>

    <div class="card">
      <img src="https://images.unsplash.com/photo-1514361892635-e955890c1b0c" />
      <div>
        <h2>🍸 Brindis</h2>
        <p>Por un mes… y por lo que está empezando.</p>
      </div>
    </div>

    <div class="card">
      <img src="https://images.unsplash.com/photo-1566665797739-1674de7a421a" />
      <div>
        <h2>🛎️ Final</h2>
        <p>Un cierre a la altura. Sin improvisar.</p>
      </div>
    </div>

    <div class="cta">
      <p><strong>Confirma tu asistencia respondiendo al email con:</strong></p>
      <p><em>"Sí, me apetece muchísimo y no pienso perdérmelo"</em></p>
      <button onclick="alert('Sabíamos que dirías que sí 😏')">Confirmar experiencia</button>
    </div>

    <div class="footer">
      Experiencias Villuendas — donde todo mejora en la segunda cita
    </div>
  </div>

</body>
</html>
