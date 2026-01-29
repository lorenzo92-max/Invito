<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Lorenzo & Simona - Matrimonio</title>

  <style>
    body {
      font-family: "Georgia", serif;
      background-color: #f7f4f1;
      color: #333;
      text-align: center;
      padding: 20px;
    }

    .box {
      background: white;
      padding: 25px;
      border-radius: 16px;
      max-width: 520px;
      margin: auto;
      box-shadow: 0 6px 15px rgba(0,0,0,0.1);
    }

    h1 {
      font-size: 40px;
      margin-bottom: 5px;
    }

    h2 {
      font-weight: normal;
      margin-bottom: 25px;
    }

    a {
      display: block;
      margin: 12px 0;
      color: #8a6d3b;
      text-decoration: none;
      font-size: 18px;
    }

    a:hover {
      text-decoration: underline;
    }

    .countdown {
      font-size: 20px;
      margin: 20px 0;
      color: #8a6d3b;
    }

    iframe {
      width: 100%;
      height: 250px;
      border: 0;
      border-radius: 12px;
      margin-top: 10px;
    }

    .section {
      margin-top: 30px;
    }

    .qr img {
      margin-top: 15px;
      width: 160px;
    }

    @media (max-width: 480px) {
      h1 {
        font-size: 32px;
      }
    }
  </style>
</head>

<body>

  <div class="box">
    <h1>Lorenzo & Simona</h1>
    <h2>21 agosto 2027</h2>

    <!-- COUNTDOWN -->
    <div class="countdown" id="countdown"></div>

    <!-- CERIMONIA -->
    <div class="section">
      <a href="https://goo.gl/maps/5uZ2sLw1tJjQ52Bn6" target="_blank">
        📍 Chiesa Madre di San Marco Evangelista, Rionero in Vulture
      </a>

      <!-- MAPPA CERIMONIA -->
      <iframe
        src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d2892.926040200981!2d15.666441215273238!3d40.92468147928852!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x133b1ae672231df9%3A0x46cc9b0b52ff6767!2sChiesa%20Madre%20di%20San%20Marco%20Evangelista%2C%20Via%20Umberto%20I%2C%2085028%20Rionero%20in%20Vulture%20PZ%2C%20Italia!5e0!3m2!1sit!2sit!4v1706640000000"
        loading="lazy">
      </iframe>
    </div>

    <!-- RISTORANTE -->
    <div class="section">
      <a href="https://www.giardinodelmago.eu/" target="_blank">
        🍽 Ristorante – Il Giardino del Mago
      </a>

      <!-- MAPPA RISTORANTE -->
      <iframe
        src="https://www.google.com/maps?q=Il+Giardino+del+Mago&output=embed"
        loading="lazy">
      </iframe>
    </div>

    <!-- RSVP -->
    <div class="section">
      <a href="mailto:lorenzofreestyler@hotmail.it?subject=RSVP Matrimonio Lorenzo e Simona">
        ✉️ Conferma la tua presenza (RSVP)
      </a>
    </div>

    <!-- QR CODE -->
    <div class="section qr">
      <p>Scansiona il QR code per aprire l’invito</p>
      <img src="https://api.qrserver.com/v1/create-qr-code/?size=300x300&data=INSERISCI_LINK_DEL_SITO" alt="QR Code">
    </div>

    <p style="margin-top:30px;">
      Siamo felici di condividere con voi questo giorno speciale 🤍
    </p>
  </div>

  <!-- SCRIPT COUNTDOWN -->
  <script>
    const weddingDate = new Date("August 21, 2027 00:00:00").getTime();

    const countdown = setInterval(() => {
      const now = new Date().getTime();
      const distance = weddingDate - now;

      const days = Math.floor(distance / (1000 * 60 * 60 * 24));

      document.getElementById("countdown").innerHTML =
        "⏳ Mancano " + days + " giorni al grande giorno";

      if (distance < 0) {
        clearInterval(countdown);
        document.getElementById("countdown").innerHTML =
          "💍 Oggi è il grande giorno!";
      }
    }, 1000);
  </script>

</body>
</html>
