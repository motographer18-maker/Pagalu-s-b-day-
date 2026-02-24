<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday Bestie!</title>
    <link href="https://fonts.googleapis.com/css2?family=Pacifico&family=Poppins:wght@300;600&display=swap" rel="stylesheet">
    <style>
        /* --- CSS STYLES --- */
        :root {
            --primary: #ff477e;
            --secondary: #ff85a1;
            --dark: #2b0e18;
            --glow: 0 0 15px rgba(255, 71, 126, 0.6);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background: radial-gradient(circle, var(--secondary), var(--primary));
            height: 100vh;
            overflow: hidden;
            display: flex;
            justify-content: center;
            align-items: center;
            color: white;
            text-align: center;
        }

        /* Container for the "Pages" */
        #app-container {
            width: 100%;
            max-width: 500px;
            height: 90vh;
            background: rgba(255, 255, 255, 0.15);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            border: 2px solid rgba(255, 255, 255, 0.3);
            position: relative;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }

        /* Page Logic */
        .page {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 20px;
            opacity: 0;
            pointer-events: none;
            transition: all 0.6s cubic-bezier(0.25, 1, 0.5, 1);
            transform: translateY(20px);
        }

        .page.active {
            opacity: 1;
            pointer-events: all;
            transform: translateY(0);
        }

        /* Typography */
        h1 {
            font-family: 'Pacifico', cursive;
            font-size: 3rem;
            margin-bottom: 20px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
            animation: pulse 2s infinite;
        }

        p {
            font-size: 1.2rem;
            margin-bottom: 30px;
            line-height: 1.6;
        }

        /* Dynamic Buttons */
        .btn {
            padding: 15px 40px;
            font-size: 1.2rem;
            border: none;
            border-radius: 50px;
            background: white;
            color: var(--primary);
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            position: relative;
            overflow: hidden;
        }

        .btn:hover {
            transform: scale(1.1) rotate(-2deg);
            box-shadow: var(--glow);
            background: var(--dark);
            color: white;
        }

        .btn::after {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: rgba(255,255,255,0.3);
            transform: rotate(45deg);
            transition: all 0.3s;
            opacity: 0;
        }

        .btn:active::after {
            opacity: 1;
        }

        /* Special effects classes */
        .heart {
            position: absolute;
            color: #ff4d6d;
            font-size: 2rem;
            animation: floatUp 2s linear forwards;
            pointer-events: none;
        }

        /* Image Placeholder */
        .photo-frame {
            width: 150px;
            height: 150px;
            background: white;
            border-radius: 50%;
            margin-bottom: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3rem;
            border: 5px solid white;
            box-shadow: 0 0 20px rgba(0,0,0,0.2);
            overflow: hidden;
        }
        
        .photo-frame img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        /* Animations */
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }

        @keyframes floatUp {
            0% { transform: translateY(0) scale(0.5); opacity: 1; }
            100% { transform: translateY(-100px) scale(1.2); opacity: 0; }
        }

        /* Confetti Canvas */
        #confetti-canvas {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 999;
        }
    </style>
</head>
<body>

    <canvas id="confetti-canvas"></canvas>

    <div id="app-container">
        
        <!-- PAGE 1: Intro -->
        <section id="page-1" class="page active">
            <div class="photo-frame">
                🎂
            </div>
            <h1>Hey Bestie!</h1>
            <p>Today is reserved for you.<br>Are you ready for a birthday experience?</p>
            <button class="btn" onclick="goToPage(2)">Enter the Vibe 💖</button>
        </section>

        <!-- PAGE 2: The Letter -->
        <section id="page-2" class="page">
            <h1>A Note For You</h1>
            <p>To the girl who makes every ordinary day feel like a movie. <br><br>You are gorgeous, funny, and slightly chaotic (in the best way). I'm so glad we survived another year together!</p>
            <button class="btn" onclick="goToPage(3); triggerSurprise()">Read My Mind 🔮</button>
        </section>

        <!-- PAGE 3: The Surprise -->
        <section id="page-3" class="page">
            <div class="photo-frame">
                <!-- Replace src with your friend's real photo URL -->
                <img src="https://images.unsplash.com/photo-1515934751635-c81c6bc9a2d8?auto=format&fit=crop&w=400&q=80" alt="Birthday Girl">
            </div>
            <h1>Look at you!</h1>
            <p>You are literally the brightest star in my sky. <br> Here is a virtual cake for you!</p>
            <div style="font-size: 4rem; margin-bottom: 20px;">🎂</div>
            <button class="btn" onclick="blowCandles()">Blow out candles 🕯️</button>
        </section>

        <!-- PAGE 4: The Finale -->
        <section id="page-4" class="page">
            <h1>Make a Wish!</h1>
            <p id="wish-text">Whatever you wish for, I hope it comes true (and involves travel and wine).</p>
            <button class="btn" onclick="finalSurprise()">One Last Thing 💋</button>
        </section>

    </div>

    <script>
        /* --- JAVASCRIPT LOGIC --- */

        // 1. Navigation Logic
        function goToPage(pageNumber) {
            // Hide all pages
            document.querySelectorAll('.page').forEach(page => {
                page.classList.remove('active');
            });
            
            // Show the target page
            const nextPage = document.getElementById(`page-${pageNumber}`);
            if(nextPage) {
                nextPage.classList.add('active');
            }
        }

        // 2. Heart/Confetti Explosion Effect
        function triggerSurprise() {
            createConfetti();
        }

        function finalSurprise() {
            // Creates a bunch of hearts
            for(let i=0; i<20; i++) {
                createHeart();
            }
            document.getElementById('wish-text').innerText = "I love you! Have the best year yet! 🥂";
        }

        function blowCandles() {
            const candle = document.querySelector('.btn');
            candle.innerHTML = "Mwaaah! 💨";
            createConfetti();
            setTimeout(() => {
                goToPage(4);
            }, 1500);
        }

        // Helper: Create Floating Hearts
        function createHeart() {
            const heart = document.createElement('div');
            heart.classList.add('heart');
            heart.innerHTML = '❤️';
            heart.style.left = Math.random() * 100 + 'vw';
            heart.style.top = '100vh';
            document.body.appendChild(heart);
            
            setTimeout(() => { heart.remove(); }, 2000);
        }

        // Helper: Confetti Logic (Vanilla JS - Lightweight)
        const canvas = document.getElementById('confetti-canvas');
        const ctx = canvas.getContext('2d');
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;

        let particles = [];

        function createConfetti() {
            for (let i = 0; i < 50; i++) {
                particles.push({
                    x: window.innerWidth / 2,
                    y: window.innerHeight / 2,
                    vx: (Math.random() - 0.5) * 10,
                    vy: (Math.random() - 0.5) * 10,
                    size: Math.random() * 8 + 2,
                    color: `hsl(${Math.random() * 360}, 100%, 50%)`,
                    life: 100
                });
            }
            animateConfetti();
        }

        function animateConfetti() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            
            particles.forEach((p, index) => {
                p.x += p.vx;
                p.y += p.vy;
                p.life -= 1;
                p.size *= 0.96;
                
                ctx.fillStyle = p.color;
                ctx.fillRect(p.x, p.y, p.size, p.size);

                if (p.life <= 0) particles.splice(index, 1);
            });

            if (particles.length > 0) requestAnimationFrame(animateConfetti);
        }

        // 3. Dynamic Button Hover Effects (Cursor Trail)
        document.addEventListener('mousemove', function(e) {
            // Add a heart every few pixels moved to create a trail
            if(Math.random() > 0.9) {
                const trail = document.createElement('div');
                trail.innerHTML = '💕';
                trail.style.position = 'fixed';
                trail.style.left = e.pageX + 'px';
                trail.style.top = e.pageY + 'px';
                trail.style.fontSize = (Math.random() * 15 + 10) + 'px';
                trail.style.pointerEvents = 'none';
                trail.style.transition = 'all 0.5s ease-out';
                document.body.appendChild(trail);
                
                setTimeout(() => {
                    trail.style.opacity = '0';
                    trail.style.transform = 'scale(0)';
                }, 50);
                
                setTimeout(() => {
                    trail.remove();
                }, 500);
            }
        });
    </script>
</body>
</html> 
