<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Number One Barber Shop</title>
  <style>
    :root {
      --bg: #0b0b0b;
      --panel: #131313;
      --panel-2: #1a1a1a;
      --gold: #d4af37;
      --gold-soft: #f1d67a;
      --text: #f5f5f5;
      --muted: #aaaaaa;
      --border: rgba(212, 175, 55, 0.22);
      --success: #1f7a4d;
      --danger: #9c2f2f;
      --shadow: 0 20px 45px rgba(0,0,0,0.35);
      --radius: 20px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: Arial, sans-serif;
      background:
        radial-gradient(circle at top right, rgba(212,175,55,0.08), transparent 25%),
        radial-gradient(circle at bottom left, rgba(212,175,55,0.06), transparent 20%),
        linear-gradient(135deg, #060606, #111111 55%, #0a0a0a);
      color: var(--text);
      min-height: 100vh;
    }

    .topbar {
      width: 100%;
      padding: 18px 22px;
      border-bottom: 1px solid var(--border);
      background: rgba(10, 10, 10, 0.75);
      backdrop-filter: blur(10px);
      position: sticky;
      top: 0;
      z-index: 20;
    }

    .topbar-inner {
      max-width: 1180px;
      margin: 0 auto;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 16px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 14px;
    }

    .brand-badge {
      width: 44px;
      height: 44px;
      border-radius: 50%;
      display: grid;
      place-items: center;
      border: 1px solid var(--border);
      color: var(--gold);
      font-weight: bold;
      background: linear-gradient(145deg, #171717, #0f0f0f);
      box-shadow: inset 0 0 20px rgba(212,175,55,0.06);
    }

    .brand-text h1 {
      font-size: 1.1rem;
      color: var(--gold);
      letter-spacing: 1.5px;
    }

    .brand-text p {
      font-size: 0.88rem;
      color: var(--muted);
      margin-top: 3px;
    }

    .cta-mini {
      color: var(--gold);
      border: 1px solid var(--border);
      padding: 10px 14px;
      border-radius: 999px;
      font-size: 0.9rem;
      background: rgba(212,175,55,0.05);
    }

    .hero {
      max-width: 1180px;
      margin: 0 auto;
      padding: 42px 22px 20px;
    }

    .hero-card {
      border: 1px solid var(--border);
      border-radius: 28px;
      overflow: hidden;
      box-shadow: var(--shadow);
      background:
        linear-gradient(to right, rgba(0,0,0,0.75), rgba(0,0,0,0.35)),
        url('[images.unsplash.com](https://images.unsplash.com/photo-1622286342621-4bd786c2447c?auto=format&fit=crop&w=1600&q=80)') center/cover;
      min-height: 290px;
      display: flex;
      align-items: center;
      padding: 36px;
    }

    .hero-content {
      max-width: 560px;
    }

    .hero-tag {
      display: inline-block;
      color: var(--gold-soft);
      border: 1px solid var(--border);
      padding: 8px 12px;
      border-radius: 999px;
      font-size: 0.86rem;
      margin-bottom: 16px;
      background: rgba(212,175,55,0.08);
    }

    .hero h2 {
      font-size: 2.6rem;
      line-height: 1.05;
      margin-bottom: 14px;
    }

    .hero h2 span {
      color: var(--gold);
    }

    .hero p {
      color: #d9d9d9;
      font-size: 1rem;
      line-height: 1.7;
      max-width: 500px;
    }

    .hero-actions {
      margin-top: 22px;
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
    }

    .btn-primary,
    .btn-secondary {
      border: none;
      cursor: pointer;
      padding: 14px 20px;
      border-radius: 14px;
      font-weight: bold;
      font-size: 0.96rem;
      transition: 0.2s ease;
      text-decoration: none;
    }

    .btn-primary {
      background: linear-gradient(145deg, #e2c25b, #c79b1e);
      color: #0a0a0a;
    }

    .btn-secondary {
      background: rgba(255,255,255,0.03);
      color: var(--text);
      border: 1px solid rgba(255,255,255,0.08);
    }

    .btn-primary:hover,
    .btn-secondary:hover {
      transform: translateY(-1px);
      opacity: 0.95;
    }

    .layout {
      max-width: 1180px;
      margin: 0 auto;
      padding: 24px 22px 40px;
      display: grid;
      grid-template-columns: 1.1fr 0.9fr;
      gap: 22px;
    }

    .panel {
      background: linear-gradient(180deg, rgba(24,24,24,0.96), rgba(14,14,14,0.96));
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 24px;
      box-shadow: var(--shadow);
    }

    .panel h3 {
      color: var(--gold);
      font-size: 1.2rem;
      margin-bottom: 18px;
    }

    .section-title {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 18px;
      gap: 12px;
    }

    .section-title span {
      color: var(--muted);
      font-size: 0.92rem;
    }

    .services {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 14px;
      margin-bottom: 22px;
    }

    .service {
      border: 1px solid rgba(255,255,255,0.08);
      border-radius: 18px;
      padding: 18px;
      background: linear-gradient(180deg, #1a1a1a, #131313);
      cursor: pointer;
      transition: 0.22s ease;
      position: relative;
      overflow: hidden;
    }

    .service::after {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(135deg, rgba(212,175,55,0.08), transparent 50%);
      opacity: 0;
      transition: 0.2s ease;
    }

    .service:hover::after,
    .service.active::after {
      opacity: 1;
    }

    .service:hover,
    .service.active {
      border-color: var(--gold);
      transform: translateY(-2px);
    }

    .service h4 {
      color: #fff;
      margin-bottom: 8px;
      font-size: 1rem;
    }

    .service p {
      color: #bcbcbc;
      font-size: 0.92rem;
      line-height: 1.5;
      margin-bottom: 10px;
    }

    .service-meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      color: var(--gold);
      font-weight: bold;
      font-size: 0.95rem;
    }

    .form-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 14px;
    }

    .field {
      margin-bottom: 14px;
    }

    .field.full {
      grid-column: 1 / -1;
    }

    label {
      display: block;
      margin-bottom: 8px;
      color: #dcdcdc;
      font-size: 0.92rem;
    }

    input,
    textarea {
      width: 100%;
      border: 1px solid rgba(255,255,255,0.08);
      background: #0f0f0f;
      color: white;
      border-radius: 14px;
      padding: 14px 15px;
      font-size: 0.98rem;
      outline: none;
    }

    input:focus,
    textarea:focus {
      border-color: var(--gold);
      box-shadow: 0 0 0 3px rgba(212,175,55,0.08);
    }

    .times {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
      margin-top: 8px;
      margin-bottom: 18px;
    }

    .time {
      text-align: center;
      padding: 12px 8px;
      border-radius: 14px;
      border: 1px solid rgba(255,255,255,0.08);
      background: #111111;
      color: #d9d9d9;
      cursor: pointer;
      transition: 0.2s ease;
      font-weight: 600;
    }

    .time:hover,
    .time.active {
      background: linear-gradient(145deg, #e2c25b, #c79b1e);
      color: #050505;
      border-color: #c89f22;
    }

    .submit-btn {
      width: 100%;
      margin-top: 8px;
      border: none;
      cursor: pointer;
      padding: 16px;
      border-radius: 16px;
      font-size: 1rem;
      font-weight: 700;
      background: linear-gradient(145deg, #e6c868, #bf9220);
      color: #090909;
      transition: 0.2s ease;
    }

    .submit-btn:hover {
      transform: translateY(-1px);
      opacity: 0.96;
    }

    .summary-box {
      background: linear-gradient(180deg, #171717, #111111);
      border: 1px solid rgba(212,175,55,0.15);
      border-radius: 18px;
      padding: 18px;
      margin-bottom: 18px;
    }

    .summary-item {
      display: flex;
      justify-content: space-between;
      gap: 12px;
      padding: 11px 0;
      border-bottom: 1px solid rgba(255,255,255,0.05);
    }

    .summary-item:last-child {
      border-bottom: none;
    }

    .summary-label {
      color: var(--muted);
    }

    .summary-value {
      color: #fff;
      font-weight: 600;
      text-align: right;
    }

    .gold {
      color: var(--gold);
    }

    .info-list {
      display: grid;
      gap: 12px;
      margin-top: 18px;
    }

    .info-card {
      border-radius: 16px;
      padding: 16px;
      background: #141414;
      border: 1px solid rgba(255,255,255,0.06);
    }

    .info-card h4 {
      color: var(--gold);
      margin-bottom: 6px;
      font-size: 0.98rem;
    }

    .info-card p {
      color: #c8c8c8;
      font-size: 0.93rem;
      line-height: 1.6;
    }

    .success {
      display: none;
      margin-top: 16px;
      padding: 14px 16px;
      border-radius: 14px;
      background: rgba(31,122,77,0.12);
      color: #9fdfb6;
      border: 1px solid rgba(31,122,77,0.45);
    }

    footer {
      max-width: 1180px;
      margin: 0 auto;
      padding: 0 22px 36px;
      color: #777;
      text-align: center;
      font-size: 0.92rem;
    }

    @media (max-width: 980px) {
      .layout {
        grid-template-columns: 1fr;
      }

      .hero h2 {
        font-size: 2rem;
      }
    }

    @media (max-width: 700px) {
      .services {
        grid-template-columns: 1fr;
      }

      .form-grid {
        grid-template-columns: 1fr;
      }

      .times {
        grid-template-columns: repeat(3, 1fr);
      }

      .hero-card {
        padding: 24px;
        min-height: 250px;
      }
    }

    @media (max-width: 460px) {
      .times {
        grid-template-columns: repeat(2, 1fr);
      }

      .hero h2 {
        font-size: 1.7rem;
      }

      .topbar-inner {
        align-items: flex-start;
        flex-direction: column;
      }
    }
  </style>
</head>
<body>
  <header class="topbar">
    <div class="topbar-inner">
      <div class="brand">
        <div class="brand-badge">N1</div>
        <div class="brand-text">
          <h1>NUMBER ONE BARBER SHOP</h1>
          <p>Réservation premium • coupe • barbe • style</p>
        </div>
      </div>
      <div class="cta-mini">Ouvert du lundi au samedi • 09:00 - 19:00</div>
    </div>
  </header>

  <section class="hero">
    <div class="hero-card">
      <div class="hero-content">
        <div class="hero-tag">Expérience barber haut de gamme</div>
        <h2>Réservez votre style chez <span>Number One</span></h2>
        <p>
          Une interface premium pour prendre rendez-vous rapidement, choisir votre prestation
          et réserver votre créneau en quelques secondes.
        </p>
        <div class="hero-actions">
          <a href="#reservation" class="btn-primary">Prendre rendez-vous</a>
          <a href="#infos" class="btn-secondary">Voir les infos du salon</a>
        </div>
      </div>
    </div>
  </section>

  <main class="layout">
    <section class="panel" id="reservation">
      <div class="section-title">
        <h3>Choisissez votre prestation</h3>
        <span>Sélectionnez votre service et votre créneau</span>
      </div>

      <div class="services" id="services">
        <div class="service active" data-service="Coupe classique" data-price="20€" data-duration="30 min">
          <h4>Coupe classique</h4>
          <p>Dégradé propre, contours nets et finition soignée pour un look impeccable.</p>
          <div class="service-meta">
            <span>20€</span>
            <span>30 min</span>
          </div>
        </div>

        <div class="service" data-service="Coupe + barbe" data-price="30€" data-duration="45 min">
          <h4>Coupe + barbe</h4>
          <p>Coupe complète avec taille de barbe, contours précis et résultat premium.</p>
          <div class="service-meta">
            <span>30€</span>
            <span>45 min</span>
          </div>
        </div>

        <div class="service" data-service="Barbe seule" data-price="15€" data-duration="20 min">
          <h4>Barbe seule</h4>
          <p>Taille, ligne, contour et finition propre pour une barbe nette et structurée.</p>
          <div class="service-meta">
            <span>15€</span>
            <span>20 min</span>
          </div>
        </div>

        <div class="service" data-service="Prestige premium" data-price="40€" data-duration="60 min">
          <h4>Prestige premium</h4>
          <p>Service complet haut de gamme avec coupe, barbe et finition premium.</p>
          <div class="service-meta">
            <span>40€</span>
            <span>60 min</span>
          </div>
        </div>
      </div>

      <form id="bookingForm">
        <div class="form-grid">
          <div class="field">
            <label for="fullname">Nom complet</label>
            <input type="text" id="fullname" placeholder="Ex : Karim Benali" required />
          </div>

          <div class="field">
            <label for="phone">Téléphone</label>
            <input type="tel" id="phone" placeholder="Ex : 06 12 34 56 78" required />
          </div>

          <div class="field">
            <label for="date">Date du rendez-vous</label>
            <input type="date" id="date" required />
          </div>

          <div class="field">
            <label for="barber">Barber</label>
            <input type="text" id="barber" placeholder="Ex : Hassan" />
          </div>

          <div class="field full">
            <label>Choisissez une heure</label>
            <div class="times" id="times">
              <div class="time active">09:00</div>
              <div class="time">10:00</div>
              <div class="time">11:00</div>
              <div class="time">12:00</div>
              <div class="time">14:00</div>
              <div class="time">15:00</div>
              <div class="time">16:00</div>
              <div class="time">17:00</div>
            </div>
          </div>

          <div class="field full">
            <label for="note">Précision pour le rendez-vous</label>
            <textarea id="note" rows="4" placeholder="Ex : taper fade, contours bien marqués, barbe courte..."></textarea>
          </div>
        </div>

        <button type="submit" class="submit-btn">Confirmer la réservation</button>
        <div class="success" id="successBox">Votre demande de rendez-vous a bien été enregistrée.</div>
      </form>
    </section>

    <aside class="panel" id="infos">
      <div class="section-title">
        <h3>Résumé de votre réservation</h3>
        <span>Vue instantanée</span>
      </div>

      <div class="summary-box">
        <div class="summary-item">
          <span class="summary-label">Salon</span>
          <span class="summary-value gold">Number One Barber Shop</span>
        </div>
        <div class="summary-item">
          <span class="summary-label">Service</span>
          <span class="summary-value" id="summaryService">Coupe classique</span>
        </div>
        <div class="summary-item">
          <span class="summary-label">Prix</span>
          <span class="summary-value" id="summaryPrice">20€</span>
        </div>
        <div class="summary-item">
          <span class="summary-label">Durée</span>
          <span class="summary-value" id="summaryDuration">30 min</span>
        </div>
        <div class="summary-item">
          <span class="summary-label">Date</span>
          <span class="summary-value" id="summaryDate">Non choisie</span>
        </div>
        <div class="summary-item">
          <span class="summary-label">Heure</span>
          <span class="summary-value" id="summaryTime">09:00</span>
        </div>
        <div class="summary-item">
          <span class="summary-label">Client</span>
          <span class="summary-value" id="summaryName">Non renseigné</span>
        </div>
        <div class="summary-item">
          <span class="summary-label">Téléphone</span>
          <span class="summary-value" id="summaryPhone">Non renseigné</span>
        </div>
      </div>

      <div class="info-list">
        <div class="info-card">
          <h4>Adresse</h4>
          <p>12 rue du Style, 59000 Lille</p>
        </div>

        <div class="info-card">
          <h4>Horaires</h4>
          <p>Lundi au samedi • 09:00 à 19:00</p>
        </div>

        <div class="info-card">
          <h4>Contact</h4>
          <p>06 00 00 00 00 • @numberonebarber</p>
        </div>

        <div class="info-card">
          <h4>Conseil pro</h4>
          <p>La version suivante idéale est de brancher ce formulaire à WhatsApp ou Firebase pour recevoir les réservations en direct.</p>
        </div>
      </div>
    </aside>
  </main>

  <footer>
    © 2026 Number One Barber Shop • Design premium noir & or
  </footer>

  <script>
    const services = document.querySelectorAll('.service');
    const times = document.querySelectorAll('.time');

    const summaryService = document.getElementById('summaryService');
    const summaryPrice = document.getElementById('summaryPrice');
    const summaryDuration = document.getElementById('summaryDuration');
    const summaryDate = document.getElementById('summaryDate');
    const summaryTime = document.getElementById('summaryTime');
    const summaryName = document.getElementById('summaryName');
    const summaryPhone = document.getElementById('summaryPhone');

    const fullname = document.getElementById('fullname');
    const phone = document.getElementById('phone');
    const date = document.getElementById('date');

    const bookingForm = document.getElementById('bookingForm');
    const successBox = document.getElementById('successBox');

    let selectedService = 'Coupe classique';
    let selectedPrice = '20€';
    let selectedDuration = '30 min';
    let selectedTime = '09:00';

    const today = new Date().toISOString().split('T')[0];
    date.min = today;

    services.forEach(service => {
      service.addEventListener('click', () => {
        services.forEach(s => s.classList.remove('active'));
        service.classList.add('active');

        selectedService = service.dataset.service;
        selectedPrice = service.dataset.price;
        selectedDuration = service.dataset.duration;

        summaryService.textContent = selectedService;
        summaryPrice.textContent = selectedPrice;
        summaryDuration.textContent = selectedDuration;
      });
    });

    times.forEach(time => {
      time.addEventListener('click', () => {
        times.forEach(t => t.classList.remove('active'));
        time.classList.add('active');
        selectedTime = time.textContent;
        summaryTime.textContent = selectedTime;
      });
    });

    fullname.addEventListener('input', () => {
      summaryName.textContent = fullname.value || 'Non renseigné';
    });

    phone.addEventListener('input', () => {
      summaryPhone.textContent = phone.value || 'Non renseigné';
    });

    date.addEventListener('input', () => {
      summaryDate.textContent = date.value || 'Non choisie';
    });

    bookingForm.addEventListener('submit', (e) => {
      e.preventDefault();

      const bookingData = {
        service: selectedService,
        price: selectedPrice,
        duration: selectedDuration,
        name: fullname.value,
        phone: phone.value,
        date: date.value,
        time: selectedTime,
        barber: document.getElementById('barber').value,
        note: document.getElementById('note').value
      };

      console.log('Réservation envoyée :', bookingData);

      successBox.style.display = 'block';

      setTimeout(() => {
        successBox.style.display = 'none';
      }, 4000);
    });
  </script>
</body>
</html>
