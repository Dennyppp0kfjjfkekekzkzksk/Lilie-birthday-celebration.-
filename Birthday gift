<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🎉 Happy Birthday Lilie! 🎉</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            overflow: hidden;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 25%, #f093fb 50%, #4facfe 75%, #00f2fe 100%);
            background-size: 400% 400%;
            animation: gradientShift 15s ease infinite;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            color: #fff;
        }

        @keyframes gradientShift {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        .container {
            position: relative;
            z-index: 10;
            text-align: center;
        }

        h1 {
            font-size: 4em;
            font-weight: 900;
            text-shadow: 0 0 30px rgba(255, 255, 255, 0.8), 0 0 60px rgba(255, 234, 0, 0.6);
            margin-bottom: 10px;
            animation: titlePulse 2s ease-in-out infinite;
            letter-spacing: 3px;
        }

        @keyframes titlePulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }

        .subtitle {
            font-size: 2em;
            text-shadow: 0 0 20px rgba(255, 255, 255, 0.9);
            margin-bottom: 30px;
            animation: subtitleFloat 3s ease-in-out infinite;
        }

        @keyframes subtitleFloat {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-20px); }
        }

        .button {
            padding: 18px 50px;
            font-size: 1.2em;
            background: linear-gradient(135deg, #ff6b9d 0%, #feca57 100%);
            color: white;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-weight: bold;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.3);
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        .button:hover {
            transform: scale(1.1);
            box-shadow: 0 15px 60px rgba(255, 107, 157, 0.6);
        }

        canvas {
            position: absolute;
            top: 0;
            left: 0;
        }

        .particles-container {
            position: absolute;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
        }

        .emoji-float {
            position: fixed;
            font-size: 3em;
            animation: float-up 6s ease-in infinite;
            pointer-events: none;
            z-index: 5;
        }

        @keyframes float-up {
            0% { 
                opacity: 1; 
                transform: translateY(0) rotateZ(0deg);
            }
            100% { 
                opacity: 0; 
                transform: translateY(-100vh) rotateZ(360deg);
            }
        }
    </style>
</head>
<body>
    <div class="particles-container">
        <canvas id="confetti"></canvas>
        <canvas id="fireworks"></canvas>
    </div>

    <div class="container">
        <h1>🎉 Happy Birthday 🎉</h1>
        <p class="subtitle">Lilie, Make a Wish! ✨</p>
        <button class="button" onclick="triggerSpecialCelebration()">🎂 Celebrate! 🎂</button>
    </div>

    <script>
        // ===== CONFETTI ANIMATION =====
        const canvas = document.getElementById('confetti');
        const ctx = canvas.getContext('2d');
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;

        class Confetti {
            constructor() {
                this.x = Math.random() * canvas.width;
                this.y = Math.random() * canvas.height - canvas.height;
                this.size = Math.random() * 15 + 5;
                this.speedY = Math.random() * 4 + 2;
                this.speedX = (Math.random() - 0.5) * 4;
                this.rotation = Math.random() * Math.PI * 2;
                this.rotationSpeed = (Math.random() - 0.5) * 0.1;
                this.shape = Math.floor(Math.random() * 3);
                const colors = ['#ff6b9d', '#feca57', '#48dbfb', '#ff9ff3', '#54a0ff', '#1dd1a1', '#ee5a6f', '#ffa502'];
                this.color = colors[Math.floor(Math.random() * colors.length)];
            }

            update() {
                this.y += this.speedY;
                this.x += this.speedX;
                this.rotation += this.rotationSpeed;
                this.speedY += 0.1;
                if (this.y > canvas.height) this.y = -this.size;
            }

            draw() {
                ctx.save();
                ctx.translate(this.x, this.y);
                ctx.rotate(this.rotation);
                ctx.fillStyle = this.color;

                if (this.shape === 0) {
                    ctx.beginPath();
                    ctx.arc(0, 0, this.size, 0, Math.PI * 2);
                    ctx.fill();
                } else if (this.shape === 1) {
                    ctx.fillRect(-this.size / 2, -this.size / 2, this.size, this.size);
                } else {
                    ctx.beginPath();
                    ctx.moveTo(0, -this.size);
                    ctx.lineTo(this.size, this.size);
                    ctx.lineTo(-this.size, this.size);
                    ctx.closePath();
                    ctx.fill();
                }
                ctx.restore();
            }
        }

        const confettis = [];
        for (let i = 0; i < 300; i++) confettis.push(new Confetti());

        function animateConfetti() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            confettis.forEach(c => { c.update(); c.draw(); });
            requestAnimationFrame(animateConfetti);
        }
        animateConfetti();

        // ===== FIREWORKS ANIMATION =====
        const fireCanvas = document.getElementById('fireworks');
        const fCtx = fireCanvas.getContext('2d');
        fireCanvas.width = window.innerWidth;
        fireCanvas.height = window.innerHeight;

        class Firework {
            constructor(x, y) {
                this.x = x || Math.random() * fireCanvas.width;
                this.y = y || Math.random() * fireCanvas.height / 2;
                this.particles = [];
                const particleCount = Math.random() * 100 + 80;
                const colors = ['#ff6b9d', '#feca57', '#48dbfb', '#ff9ff3', '#54a0ff', '#1dd1a1'];
                
                for (let i = 0; i < particleCount; i++) {
                    const angle = (Math.PI * 2 * i) / particleCount;
                    const velocity = Math.random() * 8 + 3;
                    this.particles.push({
                        x: this.x,
                        y: this.y,
                        dx: Math.cos(angle) * velocity,
                        dy: Math.sin(angle) * velocity,
                        color: colors[Math.floor(Math.random() * colors.length)],
                        life: Math.random() * 40 + 40,
                        maxLife: Math.random() * 40 + 40
                    });
                }
            }

            update() {
                this.particles.forEach(p => {
                    p.x += p.dx;
                    p.y += p.dy;
                    p.dy += 0.15;
                    p.life--;
                });
                this.particles = this.particles.filter(p => p.life > 0);
            }

            draw() {
                this.particles.forEach(p => {
                    const alpha = p.life / p.maxLife;
                    fCtx.fillStyle = p.color;
                    fCtx.globalAlpha = alpha;
                    fCtx.beginPath();
                    fCtx.arc(p.x, p.y, 3, 0, Math.PI * 2);
                    fCtx.fill();
                });
                fCtx.globalAlpha = 1;
            }
        }

        let fireworks = [];
        function animateFireworks() {
            fCtx.clearRect(0, 0, fireCanvas.width, fireCanvas.height);
            if (Math.random() < 0.03) fireworks.push(new Firework());
            fireworks.forEach(f => { f.update(); f.draw(); });
            fireworks = fireworks.filter(f => f.particles.length > 0);
            requestAnimationFrame(animateFireworks);
        }
        animateFireworks();

        // ===== FLOATING EMOJIS =====
        function createFloatingEmoji() {
            const emojis = ['🎂', '🎈', '🎉', '🎊', '✨', '⭐', '🌟', '💫', '🎁', '🎀', '🥳', '🍰'];
            const emoji = emojis[Math.floor(Math.random() * emojis.length)];
            const el = document.createElement('div');
            el.className = 'emoji-float';
            el.textContent = emoji;
            el.style.left = Math.random() * window.innerWidth + 'px';
            el.style.animationDuration = (Math.random() * 2 + 4) + 's';
            document.body.appendChild(el);
            setTimeout(() => el.remove(), 6000);
        }

        setInterval(createFloatingEmoji, 500);

        // ===== SPECIAL CELEBRATION =====
        function triggerSpecialCelebration() {
            for (let i = 0; i < 5; i++) {
                setTimeout(() => {
                    fireworks.push(new Firework(
                        Math.random() * fireCanvas.width,
                        Math.random() * fireCanvas.height / 2
                    ));
                }, i * 200);
            }
        }

        // ===== RESPONSIVENESS =====
        window.addEventListener('resize', () => {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
            fireCanvas.width = window.innerWidth;
            fireCanvas.height = window.innerHeight;
        });
    </script>
</body>
</html>
