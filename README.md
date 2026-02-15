# Eu-te-amo
<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta property="og:title" content="Coração de Corações 💖">
  <meta property="og:description" content="Uma animação linda de corações pulsantes">
  <meta property="og:image" content="https://raw.githubusercontent.com/seu-usuario/seu-repo/main/preview.png">
  <title>Coração de Corações</title>

  <style>
    body {
      margin: 0;
      height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      background: #f7f7f7;
      overflow: hidden;
      font-family: Arial, sans-serif;
    }

    .love {
      position: relative;
      width: 500px;
      height: 400px;
      margin-bottom: 30px;
    }

    .heart {
      width: 40px;
      height: 40px;
      position: absolute;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 30px;
      animation: pulse 1.5s infinite;
    }

    @keyframes pulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.2); }
    }

    .share-btn {
      padding: 12px 24px;
      font-size: 16px;
      background: #ff6b6b;
      color: white;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      transition: background 0.3s;
    }

    .share-btn:hover {
      background: #ff5252;
    }

    .copy-feedback {
      margin-top: 10px;
      color: #666;
      font-size: 14px;
    }
  </style>
</head>

<body>

  <div class="love" id="love"></div>
  
  <button class="share-btn" onclick="compartilhar()">📤 Compartilhar</button>
  <div class="copy-feedback" id="feedback"></div>

  <script>
    const love = document.getElementById("love");

    const heartShape = [
      "  ***   ***  ",
      " ***** ***** ",
      "*************",
      "*************",
      " *********** ",
      "  *********  ",
      "   *******   ",
      "    *****    ",
      "     ***     ",
      "      *      "
    ];

    const size = 40;

    heartShape.forEach((row, y) => {
      [...row].forEach((char, x) => {
        if (char === "*") {
          const heart = document.createElement("div");
          heart.classList.add("heart");
          heart.textContent = "❤️";

          heart.style.left = x * size + "px";
          heart.style.top = y * size + "px";
          heart.style.animationDelay = (Math.random() * 1.5) + "s";

          love.appendChild(heart);
        }
      });
    });

    function compartilhar() {
      const url = window.location.href;
      const texto = "Olha que lindo! 💖 Coração de Corações";

      // Tenta usar Web Share API (mobile)
      if (navigator.share) {
        navigator.share({
          title: 'Coração de Corações',
          text: texto,
          url: url
        });
      } else {
        // Fallback: copia para clipboard
        navigator.clipboard.writeText(url).then(() => {
          document.getElementById("feedback").textContent = "✅ Link copiado!";
          setTimeout(() => {
            document.getElementById("feedback").textContent = "";
          }, 2000);
        });
      }
    }
  </script>

</body>
</html>
