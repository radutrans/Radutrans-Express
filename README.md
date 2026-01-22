<!DOCTYPE html>
<html lang="ro">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Radutrans Express | Transport marfă național & internațional</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, Helvetica, sans-serif;
      background: #f4f6f8;
      color: #222;
    }
    header {
      background: linear-gradient(135deg, #0b3c5d, #1d6fa5);
      color: white;
      padding: 40px 20px;
      text-align: center;
    }
    header h1 { margin: 0; font-size: 40px; }
    header p { font-size: 18px; margin-top: 10px; }

    .lang {
      position: absolute;
      top: 15px;
      right: 20px;
      color: white;
      font-size: 14px;
    }

    section {
      max-width: 1100px;
      margin: 40px auto;
      padding: 0 20px;
    }

    .services {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }

    .card {
      background: white;
      border-radius: 10px;
      padding: 25px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.08);
    }

    .card h3 { margin-top: 0; color: #1d6fa5; }

    footer {
      background: #0b3c5d;
      color: white;
      text-align: center;
      padding: 25px 15px;
      margin-top: 40px;
    }

    .whatsapp {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background: #25d366;
      color: white;
      padding: 15px 20px;
      border-radius: 50px;
      font-size: 16px;
      text-decoration: none;
      box-shadow: 0 5px 15px rgba(0,0,0,0.2);
    }

    .whatsapp:hover { background: #1ebe5d; }

    .en { display: none; }
  </style>
</head>
<body>

<div class="lang">
  RO | EN (demo)
</div>

<header>
  <h1>Radutrans Express</h1>
  <p>Transport marfă rapid și sigur, în România și Europa</p>
</header>

<section>
  <h2>Serviciile noastre</h2>
  <div class="services">
    <div class="card">
      <h3>Transport național</h3>
      <p>Livrări rapide și sigure pe tot teritoriul României.</p>
    </div>
    <div class="card">
      <h3>Transport internațional</h3>
      <p>Transport marfă în Europa, respectând termenele și siguranța.</p>
    </div>
    <div class="card">
      <h3>Profesionalism</h3>
      <p>Seriozitate, comunicare constantă și soluții adaptate fiecărui client.</p>
    </div>
  </div>
</section>

<section>
  <h2>Cere ofertă</h2>
  <form class="card" onsubmit="window.open('https://wa.me/40741211452?text=Cerere%20ofert%C4%83%20transport','_blank');">
    <p><input type="text" placeholder="Nume" style="width:100%;padding:10px;margin-bottom:10px;"></p>
    <p><input type="email" placeholder="Email" style="width:100%;padding:10px;margin-bottom:10px;"></p>
    <p><input type="text" placeholder="Rută transport" style="width:100%;padding:10px;margin-bottom:10px;"></p>
    <p><textarea placeholder="Detalii marfă" style="width:100%;padding:10px;height:100px;"></textarea></p>
    <p><button style="padding:12px 20px;background:#1d6fa5;color:white;border:none;border-radius:6px;">Trimite cererea</button></p>
  </form>
</section>

<section>
  <h2>Ce spun clienții noștri</h2>
  <div class="services">
    <div class="card"><p>"Colaborăm constant cu Radutrans Express pentru transport intern. De fiecare dată livrările au fost la timp și fără probleme."</p><strong>– Companie logistică, București</strong></div>
    <div class="card"><p>"Profesionalism, comunicare rapidă și marfă ajunsă în siguranță. Recomand cu încredere."</p><strong>– Client industrial, Cluj-Napoca</strong></div>
    <div class="card"><p>"Transport internațional fără stres. Seriozitate și respectarea termenelor."</p><strong>– Partener comercial, Germania</strong></div>
  </div>
</section>

<section>
  <h2>Unde ne găsești</h2>
  <div class="card">
    <p><strong>Sediu:</strong> Reteag nr. 608, județul Bistrița-Năsăud</p>
    <iframe src="https://www.google.com/maps?q=Reteag%20608%20Bistrita-Nasaud&output=embed" width="100%" height="300" style="border:0;border-radius:10px;"></iframe>
  </div>
</section>

<footer>
  © 2026 Radutrans.ro – Transport marfă național & internațional
</footer>

<a class="whatsapp" href="https://wa.me/40741211452" target="_blank">💬 WhatsApp</a>

</body>
</html>
