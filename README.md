<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Happy Anniversary Sayangg 💕</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  
  <style>
    body {
      margin: 0;
      font-family: 'Comic Sans MS', 'Poppins', cursive;
      background: linear-gradient(180deg, #ffd6e8, #ff9aa2);
      color: #b30047;
      text-align: center;
      overflow-x: hidden;
    }

    .page {
      min-height: 100vh;
      display: none;
      justify-content: center;
      align-items: center;
      flex-direction: column;
      padding: 20px;
      animation: fadeIn 1.2s ease;
    }

    .page.active {
      display: flex;
    }

    h1 {
      font-size: 2.4em;
    }

    p {
      font-size: 1.1em;
      max-width: 600px;
    }

    button {
      background: #ff4d88;
      color: white;
      border: none;
      padding: 12px 25px;
      font-size: 1em;
      border-radius: 30px;
      cursor: pointer;
      margin-top: 20px;
      transition: transform 0.2s, background 0.2s;
    }

    button:hover {
      background: #ff1f6b;
      transform: scale(1.05);
    }

    .heart {
      position: fixed;
      font-size: 20px;
      animation: float 6s linear infinite;
      opacity: 0.8;
    }

    @keyframes float {
      0% {
        transform: translateY(100vh) scale(1);
        opacity: 0;
      }
      50% {
        opacity: 1;
      }
      100% {
        transform: translateY(-10vh) scale(1.3);
        opacity: 0;
      }
    }

    @keyframes fadeIn {
      from {
        opacity: 0;
        transform: translateY(15px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .box {
      background: rgba(255, 255, 255, 0.75);
      padding: 25px;
      border-radius: 20px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.15);
    }

    ul {
      text-align: left;
    }
  </style>
</head>

<body>

<!-- Background Music -->
<audio autoplay loop>
  <source src="music.mp3" type="audio/mpeg">
</audio>

<!-- Page 1: Welcome -->
<div class="page active" id="page1">
  <div class="box">
    <h1>💖 Happy Anniversary 💖</h1>
    <p>
      To my sayangg, kokkaaa, hubbyyy, babyyy, naaaa  
      <br><br>
      12th March 💕  
      <br><br>
      I made this just for you…  
      please click below 🥺💗
    </p>
    <button onclick="nextPage(2)">Click Me 💌</button>
  </div>
</div>

<!-- Page 2: Love Letter -->
<div class="page" id="page2">
  <div class="box">
    <h1>💌 A Little Love Letter</h1>
    <p>
      Hi sayangg…  
      <br><br>
      I get shy saying this out loud, so I’m letting this little website speak for me 🥹  
      Thank you for loving me gently, loudly, playfully, and even on days when I’m annoying.
      <br><br>
      Being with you feels safe, warm, and happy in a way I never knew before.  
      I’m so grateful you’re mine 💕
    </p>
    <button onclick="nextPage(3)">Next 🌸</button>
  </div>
</div>

<!-- Page 3: Reasons -->
<div class="page" id="page3">
  <div class="box">
    <h1>🌷 Why I Love You</h1>
    <ul>
      <li>You make me laugh even when I’m sad</li>
      <li>You’re patient with my moods 😌</li>
      <li>You care in ways you don’t even realize</li>
      <li>You feel like home</li>
      <li>You’re my favorite person, always</li>
    </ul>
    <button onclick="nextPage(4)">Inside Jokes 🤭</button>
  </div>
</div>

<!-- Page 4: Inside Jokes -->
<div class="page" id="page4">
  <div class="box">
    <h1>🤭 Just Us Things</h1>
    <p>
      The way you say my name  
      <br>
      The random sounds we make  
      <br>
      Our silly nicknames  
      <br>
      The jokes nobody else would get
      <br><br>
      And somehow… they’re my favorite memories 💞
    </p>
    <button onclick="nextPage(5)">Final 💗</button>
  </div>
</div>

<!-- Page 5: Final Message -->
<div class="page" id="page5">
  <div class="box">
    <h1>💖 Always You</h1>
    <p>
      Happy Anniversary, my love.  
      <br><br>
      I choose you.  
      On easy days.  
      On hard days.  
      On all days.  
      <br><br>
      Thank you for being mine 🥹💕
    </p>
  </div>
</div>

<script>
  function nextPage(num) {
    document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
    document.getElementById('page' + num).classList.add('active');
  }

  // Floating hearts
  const emojis = ['💖','💗','💕','🌸','✨','⭐'];
  setInterval(() => {
    const heart = document.createElement('div');
    heart.className = 'heart';
    heart.innerText = emojis[Math.floor(Math.random() * emojis.length)];
    heart.style.left = Math.random() * 100 + 'vw';
    heart.style.animationDuration = (4 + Math.random() * 4) + 's';
    document.body.appendChild(heart);
    setTimeout(() => heart.remove(), 7000);
  }, 400);
</script>

</body>
</html>
