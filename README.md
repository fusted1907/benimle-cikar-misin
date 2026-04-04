<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.4.0/dist/confetti.browser.min.js"></script>
  <title>Benimle çıkar mısın?</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    
    body {
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      overflow: hidden;
    }
    
    .container {
      text-align: center;
      padding: 40px;
      background: rgba(255, 255, 255, 0.1);
      border-radius: 20px;
      backdrop-filter: blur(10px);
      box-shadow: 0 8px 32px rgba(0, 0, 0, 0.2);
      animation: slideIn 0.5s ease-out;
      transition: all 0.3s ease-out;
      z-index: 10;
      position: relative;
    }
    
    .container.fade-out {
      opacity: 0;
      transform: scale(0.9);
      pointer-events: none;
    }
    
    @keyframes slideIn {
      from {
        opacity: 0;
        transform: translateY(-30px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
    
    h1 {
      color: #fff;
      font-size: 42px;
      margin-bottom: 30px;
      text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
      letter-spacing: 1px;
    }
    
    p {
      color: rgba(255, 255, 255, 0.9);
      font-size: 18px;
      margin-bottom: 40px;
    }
    
    .buttons {
      display: flex;
      gap: 20px;
      justify-content: center;
      flex-wrap: wrap;
    }
    
    button {
      padding: 14px 32px;
      font-size: 16px;
      font-weight: 600;
      border: none;
      border-radius: 50px;
      cursor: pointer;
      transition: all 0.3s ease;
      box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
      text-transform: uppercase;
      letter-spacing: 1px;
    }
    
    #yesBtn {
      background: linear-gradient(135deg, #4CAF50 0%, #45a049 100%);
      color: white;
      min-width: 120px;
    }
    
    #yesBtn:hover {
      transform: translateY(-2px);
      box-shadow: 0 6px 20px rgba(76, 175, 80, 0.4);
    }
    
    #yesBtn:active {
      transform: translateY(0);
    }
    
    #noBtn {
      background: linear-gradient(135deg, #f44336 0%, #da190b 100%);
      color: white;
      position: relative;
      min-width: 120px;
    }
    
    #noBtn:hover {
      transform: translateY(-2px);
      box-shadow: 0 6px 20px rgba(244, 67, 54, 0.4);
    }
    
    #noBtn:active {
      transform: translateY(0);
    }
    
    .celebration {
      position: fixed;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      font-size: 48px;
      color: white;
      display: none;
      text-align: center;
      padding: 40px;
      z-index: 100;
      text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
      animation: celebrationPop 0.6s cubic-bezier(0.68, -0.55, 0.265, 1.55) forwards;
    }
    
    @keyframes celebrationPop {
      0% {
        transform: translate(-50%, -50%) scale(0);
        opacity: 0;
      }
      70% {
        transform: translate(-50%, -50%) scale(1.15);
      }
      100% {
        transform: translate(-50%, -50%) scale(1);
        opacity: 1;
      }
    }
    
    @media (max-width: 600px) {
      h1 {
        font-size: 32px;
      }
      
      p {
        font-size: 16px;
      }
      
      .container {
        padding: 30px 20px;
        border-radius: 15px;
      }
      
      button {
        padding: 12px 24px;
        font-size: 14px;
      }
      
      .buttons {
        gap: 15px;
      }
    }
  </style>
</head>
<body>
<div class="container" id="container">
  <h1>💖 Benimle çıkar mısın? 💖</h1>
  <p>Lütfen bir seçim yap...</p>
  
  <div class="buttons">
    <button id="yesBtn">Evet ❤️</button>
    <button id="noBtn">Hayır 😢</button>
  </div>
</div>

<div class="celebration" id="celebration">
  <div>🎉 Yaşasın! ❤️ 🎉</div>
  <div style="font-size: 24px; margin-top: 20px;">Harika bir kararı verdin!</div>
</div>

<script>
  const yesBtn = document.getElementById("yesBtn");
  const noBtn = document.getElementById("noBtn");
  const celebration = document.getElementById("celebration");
  const container = document.getElementById("container");

  let scale = 1;
  let firstAttempt = true;
  let isAnimating = false;

  function moveNoButton() {
    if (isAnimating) return;
    
    const maxX = window.innerWidth - noBtn.offsetWidth - 20;
    const maxY = window.innerHeight - noBtn.offsetHeight - 20;

    const x = Math.random() * maxX;
    const y = Math.random() * maxY;

    noBtn.style.position = "fixed";
    noBtn.style.left = x + "px";
    noBtn.style.top = y + "px";
  }

  noBtn.addEventListener("touchstart", (e) => {
    e.preventDefault();
    
    if (firstAttempt) {
      if (!confirm("Eminmisin? 😢")) {
        return;
      }
      firstAttempt = false;
    }

    scale += 0.3;
    yesBtn.style.transform = `scale(${scale})`;
    moveNoButton();

    if (scale > 3) {
      noBtn.style.display = "none";
    }
  });

  noBtn.addEventListener("mouseover", moveNoButton);

  noBtn.addEventListener("click", () => {
    if (firstAttempt) {
      if (!confirm("Eminmisin? 😢")) {
        return;
      }
      firstAttempt = false;
    }

    scale += 0.3;
    yesBtn.style.transform = `scale(${scale})`;
    moveNoButton();

    if (scale > 3) {
      noBtn.style.display = "none";
    }
  });

  yesBtn.addEventListener("click", () => {
    if (isAnimating) return;
    isAnimating = true;
    
    container.classList.add("fade-out");
    
    setTimeout(() => {
      container.style.display = "none";
      celebration.style.display = "block";
      
      confetti({
        particleCount: 150,
        spread: 100,
        origin: { y: 0.5 },
        startVelocity: 45
      });
      
      setTimeout(() => {
        confetti({
          particleCount: 100,
          spread: 80,
          origin: { y: 0.3 }
        });
      }, 200);
    }, 300);
  });

  window.addEventListener('load', () => {
    noBtn.style.position = "relative";
  });
</script>

</body>
</html>
