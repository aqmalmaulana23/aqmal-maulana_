<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Sensor Kata Positif</title>

  <style>
    body {
      margin: 0;
      padding: 0;
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #1e1e2f, #3b3b98);
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      color: white;
    }

    .container {
      width: 90%;
      max-width: 600px;
      background: rgba(255,255,255,0.1);
      padding: 25px;
      border-radius: 20px;
      backdrop-filter: blur(10px);
      box-shadow: 0 0 20px rgba(0,0,0,0.4);
      text-align: center;
    }

    h1 {
      margin-bottom: 10px;
      color: #ffd32a;
    }

    p {
      margin-bottom: 20px;
    }

    textarea {
      width: 100%;
      height: 180px;
      padding: 15px;
      border: none;
      border-radius: 15px;
      font-size: 16px;
      resize: none;
      outline: none;
      background: #f1f2f6;
      color: #2f3542;
    }

    .hasil {
      margin-top: 20px;
      padding: 15px;
      min-height: 80px;
      background: rgba(255,255,255,0.08);
      border-radius: 15px;
      text-align: left;
      font-size: 18px;
      line-height: 1.7;
    }

    .glow {
      color: #00ffcc;
      font-weight: bold;
      text-shadow:
        0 0 5px #00ffcc,
        0 0 10px #00ffcc,
        0 0 20px #00ffcc;
      animation: glowAnim 1.5s infinite alternate;
    }

    @keyframes glowAnim {
      from {
        text-shadow:
          0 0 5px #00ffcc,
          0 0 10px #00ffcc;
      }

      to {
        text-shadow:
          0 0 10px #00ffcc,
          0 0 20px #00ffcc,
          0 0 40px #00ffcc;
      }
    }
  </style>
</head>

<body>

  <div class="container">
    <h1>✨ Sensor Kata Positif ✨</h1>
    <p>Tulis kekhawatiranmu tentang masa depan di bawah ini.</p>

    <textarea id="inputText" placeholder="Contoh: Saya takut gagal dan merasa bodoh..."></textarea>

    <div class="hasil" id="outputText"></div>
  </div>

  <script>
    const textarea = document.getElementById("inputText");
    const output = document.getElementById("outputText");

    const kataPositif = {
      "gagal": "sukses",
      "takut": "berani",
      "bodoh": "pintar",
      "malas": "rajin",
      "sedih": "bahagia",
      "lemah": "kuat",
      "putus asa": "semangat"
    };

    textarea.addEventListener("input", () => {
      let text = textarea.value;

      for (let negatif in kataPositif) {
        let positif = kataPositif[negatif];

        let regex = new RegExp(negatif, "gi");

        text = text.replace(regex,
          `<span class="glow">${positif}</span>`
        );
      }

      output.innerHTML = text;
    });
  </script>

</body>
</html>
