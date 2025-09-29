# Ariuka
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>For ariuka ❤️</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: #f98ba6; /* Soft romantic pink */
      height: 100vh;
      width: 100vw;
      display: flex;
      justify-content: center;
      align-items: center;
      overflow: hidden;
      font-family: 'Dancing Script', cursive, sans-serif;
      color: #d00040;
      position: fixed;
      top: 0;
      left: 0;
    }

    /* Floating background hearts */
    .bg-heart {
      position: absolute;
      font-size: 24px;
      opacity: 0.15;
      z-index: 0;
      animation: floatHeart 25s infinite ease-in-out;
      color: #ff6b9d;
    }

    @keyframes floatHeart {
      0% { transform: translateY(0) translateX(0) rotate(0deg); }
      25% { transform: translateY(-100px) translateX(80px) rotate(20deg); }
      50% { transform: translateY(-200px) translateX(-60px) rotate(-10deg); opacity: 0.25; }
      75% { transform: translateY(-300px) translateX(100px) rotate(30deg); }
      100% { transform: translateY(-400px) translateX(0) rotate(0deg); }
    }

    /* "Click me" text above heart */
    #clickText {
      position: absolute;
      top: 52%;
      left: 50%;
      transform: translate(-50%, -100%);
      font-size: 2.2rem;
      color: #a0003a;
      text-shadow: 0 2px 6px rgba(255, 255, 255, 0.8);
      z-index: 9;
      opacity: 0.9;
      animation: bounce 2s infinite;
      pointer-events: none;
    }

    @keyframes bounce {
      0%, 100% { transform: translate(-50%, -100%); }
      50% { transform: translate(-50%, -110%); }
    }

    /* Big Heart */
    #bigHeart {
      font-size: 14rem;
      cursor: pointer;
      user-select: none;
      z-index: 10;
      animation: heartbeat 2s infinite;
      color: #d00040;
      text-shadow: 0 0 25px rgba(255, 107, 157, 0.7);
    }

    @keyframes heartbeat {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.08); }
    }

    #bigHeart.clicked {
      animation: popOut 0.6s forwards;
    }

    @keyframes popOut {
      0% { transform: scale(1); opacity: 1; }
      50% { transform: scale(1.4); }
      100% { transform: scale(0); opacity: 0; }
    }

    /* Content after click */
    #content {
      position: absolute;
      top: 60px;
      left: 50%;
      transform: translateX(-50%) scale(0.8);
      opacity: 0;
      z-index: 30;
      text-align: center;
      transition: all 1.2s cubic-bezier(0.175, 0.885, 0.32, 1.275);
      max-width: 90%;
    }

    #topImage {
      max-width: 100%;
      max-height: 40vh;
      border-radius: 16px;
      box-shadow: 0 8px 25px rgba(208, 0, 64, 0.3);
      margin-bottom: 20px;
      border: 3px solid #ff6b9d;
    }

    #loveWords {
      font-size: 2rem;
      color: #a0003a;
      text-shadow: 0 2px 4px rgba(255, 255, 255, 0.8);
      line-height: 1.4;
      margin-top: 15px;
      padding: 0 10px;
      font-weight: bold;
    }

    /* Petals */
    .petal {
      position: absolute;
      font-size: 20px;
      opacity: 0;
      pointer-events: none;
      z-index: 5;
    }

    /* Overlay */
    #overlay {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(255, 255, 255, 0.4);
      z-index: 1;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.7s ease;
    }
  </style>

  <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&display=swap" rel="stylesheet">
</head>
<body>
  <!-- Floating background hearts -->
  <div id="bg-hearts"></div>

  <!-- "Click me" instruction -->
  <div id="clickText">Click me 🖤</div>

  <!-- Big Heart -->
  <div id="bigHeart">🖤</div>

  <!-- Content that appears after click -->
  <div id="content">
    <img id="topImage" src="cute.png" alt="Our Love">
    <div id="loveWords">Only for you 🖤</div>
    <div id="loveWords">Date 2025.9.29 🖤</div>
  </div>

  <!-- Overlay -->
  <div id="overlay"></div>

  <script>
    // Create floating background hearts
    const bgContainer = document.getElementById('bg-hearts');
    for (let i = 0; i < 25; i++) {
      const heart = document.createElement('div');
      heart.className = 'bg-heart';
      heart.innerHTML = '🖤';
      heart.style.left = `${Math.random() * 100}vw`;
      heart.style.top = `${Math.random() * 100}vh`;
      heart.style.fontSize = `${16 + Math.random() * 20}px`;
      heart.style.animationDuration = `${20 + Math.random() * 15}s`;
      heart.style.animationDelay = `${Math.random() * 5}s`;
      bgContainer.appendChild(heart);
    }

    // Heart interaction
    const heart = document.getElementById('bigHeart');
    const content = document.getElementById('content');
    const overlay = document.getElementById('overlay');
    const clickText = document.getElementById('clickText');

    heart.addEventListener('click', () => {
      // Hide "Click me" text
      clickText.style.opacity = '50';
      clickText.style.pointerEvents = 'none';
      clickText.classList.add('clicked');
      

      // Animate heart pop-out
      heart.classList.add('clicked');

      // Show overlay
      overlay.style.opacity = '1';
      overlay.style.pointerEvents = 'auto';

      // Reveal your image + words
      setTimeout(() => {
        content.style.opacity = '1';
        content.style.transform = 'translateX(-50%) scale(1)';
      }, 600);

      // Create falling petals
      createPetals();
    });

    function createPetals() {
      const petalCount = 70;
      const flowers = ['🌹', '🌸', '🌺'];
      for (let i = 0; i < petalCount; i++) {
        const petal = document.createElement('div');
        petal.className = 'petal';
        petal.textContent = flowers[Math.floor(Math.random() * flowers.length)];
        
        const startX = Math.random() * window.innerWidth;
        const duration = 4 + Math.random() * 6;
        const delay = Math.random() * 2;

        petal.style.left = `${startX}px`;
        petal.style.top = '-30px';
        petal.style.opacity = '0.9';
        petal.style.fontSize = `${14 + Math.random() * 12}px`;
        petal.style.color = Math.random() > 0.5 ? '#d00040' : '#ff6b9d';

        document.body.appendChild(petal);

        setTimeout(() => {
          petal.style.transition = `top ${duration}s ease-out, transform ${duration}s ease-out, opacity 1s`;
          petal.style.top = `${window.innerHeight + 50}px`;
          petal.style.transform = `rotate(${Math.random() * 360}deg) translateX(${(Math.random() - 0.5) * 80}px)`;
          petal.style.opacity = '0';
        }, delay * 100);

        setTimeout(() => petal.remove(), (duration + delay) * 1000);
      }
    }
  </script>
<style>
    /* CSS */
#clickText {
    position: absolute;
    top: 32%;
    left: 50%;
    transform: translate(-50%, -100%);
    font-size: 2.2rem;
    color: #a0003a;
    text-shadow: 0 2px 6px rgba(255,255,255,0.8);
    z-index: 9;
    font-family: 'Dancing Script', cursive;
    pointer-events: none;
    opacity: 1; /* Start visible */
    transition: opacity 0.4s ease; /* Smooth fade */
  }
</style>
</body>
</html>
