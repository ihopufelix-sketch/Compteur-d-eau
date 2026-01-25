# Compteur-d-eau
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Compteur d’eau – Cuve 1700 L</title>

  <!-- PWA -->
  <link rel="manifest" href="manifest.json">
  <meta name="theme-color" content="#007bff">

  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f6f8;
      padding: 20px;
    }
    .card {
      max-width: 420px;
      margin: auto;
      background: #ffffff;
      padding: 20px;
      border-radius: 12px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    }
    h1 {
      font-size: 22px;
      margin-bottom: 10px;
      text-align: center;
    }
    .value {
      font-size: 28px;
      font-weight: bold;
      margin: 10px 0;
      text-align: center;
    }
    .info {
      color: #555;
      font-size: 14px;
      text-align: center;
    }
    button {
      width: 100%;
      padding: 12px;
      margin-top: 10px;
      font-size: 16px;
      border-radius: 8px;
      border: none;
      cursor: pointer;
    }
    .add {
      background: #007bff;
      color: white;
    }
    .reset {
      background: #dc3545;
      color: white;
    }
  </style>
</head>

<body>
  <div class="card">
    <h1>Compteur d’eau – Cuve 1700 L</h1>

    <div class="info">Volume consommé</div>
    <div class="value"><span id="litres">0</span> L</div>

    <div class="info">Montant à payer (3 €/m³)</div>
    <div class="value"><span id="euros">0.00</span> €</div>

    <button class="add" onclick="ajouterLitres()">+ 10 litres</button>
    <button class="reset" onclick="resetCompteur()">Remise à zéro (plein)</button>
  </div>

  <script>
    let litres = parseFloat(localStorage.getItem('litres')) || 0;

    function updateUI() {
      document.getElementById('litres').textContent = litres.toFixed(0);
      const m3 = litres / 1000;
      const euros = m3 * 3;
      document.getElementById('euros').textContent = euros.toFixed(2);
      localStorage.setItem('litres', litres);
    }

    function ajouterLitres() {
      litres += 10;
      updateUI();
    }

    function resetCompteur() {
      if (confirm('Confirmer la remise à zéro du compteur ?')) {
        litres = 0;
        updateUI();
      }
    }

    updateUI();

    if ('serviceWorker' in navigator) {
      navigator.serviceWorker.register('service-worker.js');
    }
  </script>
</body>
</html>
