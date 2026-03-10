# Practicas-
eh aquí mi repositorio para practicas 
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Para mi amada Stefannia Dayanna</title>
    <style>
        :root {
            --primary: #d00000;
            --accent: #ffb3c1;
            --gold: #ffca3a;
            --bear-color: #a67c52;
        }
body, html {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle at center, #2b0000 0%, #000000 100%);
            color: white;
            font-family: 'Georgia', serif;
            overflow: hidden;
            cursor: none;
        }
  #starCanvas {
            position: fixed;
            top: 0;
            left: 0;
            pointer-events: none;
            z-index: 9999;
        }
  .container {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            padding: 20px;
            box-sizing: border-box;
        }
  .love-letter {
           background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(15px);
            border: 1px solid rgba(255, 255, 255, 0.2);
            padding: 40px;
            border-radius: 30px;
            max-width: 600px;
            text-align: center;
            box-shadow: 0 0 50px rgba(255, 0, 0, 0.2);
            animation: fadeIn 2s ease-out;
            position: relative;
        }
 /* --- ESTILO DEL OSITO --- */
        .bear-box {
            display: none; /* Se activa con JS */
            width: 100px;
            height: 100px;
            margin: 0 auto 15px;
            cursor: pointer;
            position: relative;
            animation: bounce 2s infinite;
        }
  .bear-head {
            width: 80px;
            height: 70px;
            background: var(--bear-color);
            border-radius: 50% 50% 45% 45%;
            position: absolute;
            bottom: 10px;
            left: 10px;
        }
  .bear-head::before, .bear-head::after {
            content: '';
            position: absolute;
            width: 25px;
            height: 25px;
            background: var(--bear-color);
            border-radius: 50%;
            top: -8px;
        }
        .bear-head::before { left: -5px; }
        .bear-head::after { right: -5px; }
.eye {
            width: 8px;
            height: 8px;
            background: #000;
            border-radius: 50%;
            position: absolute;
            top: 30px;
        }
        .eye.left { left: 20px; }
        .eye.right { right: 20px; }
  .nose {
            width: 12px;
            height: 8px;
            background: #4a331f;
            border-radius: 50%;
            position: absolute;
            top: 42px;
            left: 34px;
        }
  @keyframes bounce {
            0%, 100% { transform: translateY(0) scale(1); }
            50% { transform: translateY(-10px) scale(1.05); }
        }
      h1 {
            font-size: 2.2rem;
            color: var(--accent);
            margin-bottom: 5px;
            text-shadow: 0 0 10px rgba(255, 179, 193, 0.5);
        }
 .full-name {
            font-size: 1.1rem;
            letter-spacing: 3px;
            color: var(--gold);
            display: block;
            margin-bottom: 20px;
            text-transform: uppercase;
        }
.message-content {
            font-size: 1.1rem;
            line-height: 1.6;
            color: #eee;
            max-height: 0;
            overflow: hidden;
            transition: max-height 1.5s ease-in-out;
        }
  .message-content.active {
            max-height: 1000px;
        }
  .btn-reveal {
            background: transparent;
            border: 2px solid var(--accent);
            color: var(--accent);
            padding: 12px 30px;
            font-size: 1rem;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3;
            margin-top: 20px;
            text-transform: uppercase;
            font-weight: bold;
        }
  .btn-reveal:hover {
            background: var(--accent);
            color: #000;
            box-shadow: 0 0 20px var(--accent);
        }
    @keyframes fadeIn {
            from { opacity: 0; transform: translateY(30px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>
  <canvas id="starCanvas"></canvas>
 <div class="container">
        <div class="love-letter">
            <div class="bear-box" id="bear" onclick="explodeHearts()">
                <div class="bear-head">
                    <div class="eye left"></div>
                    <div class="eye right"></div>
                    <div class="nose"></div>
                </div>
            </div>
  <h1>Para mi único amor</h1>
            <span class="full-name">Stefannia Dayanna Hidalgo Bermudes</span>
            
  <div class="message-content" id="msg">
                Querida Teffita,<br><br>
                Desde que llegaste a mi vida, el mundo ha cobrado un sentido que antes no conocía. No solo eres la mujer más hermosa que mis ojos han visto, sino el alma más noble y pura que he tenido la fortuna de encontrar. <br><br>
                <b>My Teffita</b>, cada letra de tu nombre resuena en mi pecho como una melodía eterna. Gracias por tu paciencia, por tus abrazos que sanan y por elegirme cada día. <br><br>
                Prometo cuidarte, respetarte y amarte con la intensidad de mil soles. <br><br>
                <i>¡Feliz San Valentín, mi reina!</i>
                <p style="font-size: 0.8rem; color: var(--accent);">(Toca al osito para una sorpresa)</p>
            </div>

   <button class="btn-reveal" id="btn" onclick="openLetter()">Lee el corazon de tu gordito</button>
        </div>
    </div>

  <script>
        // --- ESTRELLITAS DEL MOUSE ---
        const canvas = document.getElementById('starCanvas');
        const ctx = canvas.getContext('2d');
        let particles = [];

        function resize() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }
        window.addEventListener('resize', resize);
        resize();

        class Particle {
            constructor(x, y, isHeart = false) {
                this.x = x;
                this.y = y;
                this.isHeart = isHeart;
                this.size = Math.random() * 5 + 2;
                this.speedX = Math.random() * 6 - 3;
                this.speedY = Math.random() * 6 - 3;
                this.color = isHeart ? '#ff4d6d' : `hsl(${Math.random() * 60 + 330}, 100%, 70%)`;
                this.life = 1;
            }
            update() {
                this.x += this.speedX;
                this.y += this.speedY;
                this.life -= 0.015;
            }
            draw() {
                ctx.globalAlpha = this.life;
                if (this.isHeart) {
                    ctx.fillStyle = this.color;
                    ctx.font = "20px Arial";
                    ctx.fillText("❤️", this.x, this.y);
                } else {
                    ctx.fillStyle = this.color;
                    ctx.beginPath();
                    ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
                    ctx.fill();
                }
            }
        }

        window.addEventListener('mousemove', (e) => {
            for(let i=0; i<3; i++) particles.push(new Particle(e.x, e.y));
        });

        function animate() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            for(let i=0; i<particles.length; i++) {
                particles[i].update();
                particles[i].draw();
                if(particles[i].life <= 0) {
                    particles.splice(i, 1);
                    i--;
                }
            }
            requestAnimationFrame(animate);
        }
        animate();

        // --- FUNCIONES INTERACTIVAS ---
        function openLetter() {
            document.getElementById('msg').classList.add('active');
            document.getElementById('bear').style.display = 'block';
            document.getElementById('btn').style.display = 'none';
        }

        function explodeHearts() {
            const bear = document.getElementById('bear');
            const rect = bear.getBoundingClientRect();
            const centerX = rect.left + rect.width / 2;
            const centerY = rect.top + rect.height / 2;

            for(let i=0; i<20; i++) {
                particles.push(new Particle(centerX, centerY, true));
            }
        }
    </script>
</body>
</html>
