
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>3 Keajaiban Tulip</title>
<link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
<style>
    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
    }
    body {
        background: linear-gradient(135deg, #ffe6e6, #ffb3c6, #ff8fab);
        background-size: 400% 400%;
        animation: gradientBG 10s ease infinite;
        font-family: 'Poppins', sans-serif;
        display: flex;
        justify-content: center;
        align-items: center;
        min-height: 100vh;
        overflow: hidden;
        position: relative;
        perspective: 1000px;
    }
    @keyframes gradientBG {
        0% { background-position: 0% 50%; }
        50% { background-position: 100% 50%; }
        100% { background-position: 0% 50%; }
    }
    .floating {
        position: absolute;
        font-size: 30px;
        animation: floatUp 8s linear infinite;
        bottom: -50px;
        z-index: 1;
        filter: drop-shadow(0 5px 10px rgba(255, 64, 129, 0.3));
        user-select: none;
    }
    @keyframes floatUp {
        0% { transform: translateY(0) rotate(0deg); opacity: 0; }
        10% { opacity: 1; }
        90% { opacity: 1; }
        100% { transform: translateY(-120vh) rotate(360deg); opacity: 0; }
    }
    .glass-card {
        background: rgba(255, 255, 255, 0.4);
        backdrop-filter: blur(15px);
        -webkit-backdrop-filter: blur(15px);
        border: 2px solid rgba(255, 255, 255, 0.8);
        border-radius: 30px;
        padding: 30px 20px;
        width: 320px;
        text-align: center;
        box-shadow: 0 20px 50px rgba(216, 27, 96, 0.2), inset 0 0 20px rgba(255, 255, 255, 0.5);
        z-index: 10;
        position: relative;
    }
    h1 {
        font-family: 'Dancing Script', cursive;
        color: #d81b60;
        font-size: 38px;
        margin-bottom: 20px;
        text-shadow: 1px 1px 2px rgba(255,255,255,0.8);
        line-height: 1.1;
    }
    .display-area {
        height: 120px;
        display: flex;
        justify-content: center;
        align-items: flex-end;
        margin-bottom: 20px;
        position: relative;
    }
    .stem {
        width: 6px;
        height: 0;
        background: #4caf50;
        border-radius: 3px;
        transition: height 1s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        position: relative;
    }
    .leaf {
        width: 20px;
        height: 10px;
        background: #4caf50;
        border-radius: 20px 0 20px 0;
        position: absolute;
        bottom: 20px;
        left: 6px;
        opacity: 0;
        transition: opacity 0.5s ease 0.5s;
    }
    .flower-bloom {
        font-size: 50px;
        position: absolute;
        bottom: 100px;
        transform: scale(0) translateY(20px);
        transition: all 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        opacity: 0;
        filter: drop-shadow(0 5px 10px rgba(216, 27, 96, 0.3));
    }
    .btn-group {
        display: flex;
        flex-direction: column;
        gap: 10px;
    }
    .btn {
        background: rgba(255, 255, 255, 0.6);
        color: #d81b60;
        border: 2px solid #d81b60;
        padding: 10px 15px;
        border-radius: 25px;
        font-weight: 600;
        font-size: 13px;
        cursor: pointer;
        transition: all 0.3s ease;
        font-family: 'Poppins', sans-serif;
        outline: none;
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 8px;
    }
    .btn:hover {
        background: #d81b60;
        color: #fff;
        transform: scale(1.05);
        box-shadow: 0 5px 15px rgba(216, 27, 96, 0.4);
    }
    .btn:active {
        transform: scale(0.95);
    }
    .petal-burst {
        position: absolute;
        pointer-events: none;
        font-size: 24px;
        z-index: 20;
        animation: burst 1.2s ease-out forwards;
    }
    @keyframes burst {
        0% { transform: translate(0, 0) scale(1); opacity: 1; }
        100% { transform: translate(var(--x), var(--y)) scale(0.2) rotate(360deg); opacity: 0; }
    }
    .rain-petal {
        position: fixed;
        top: -50px;
        pointer-events: none;
        z-index: 100;
        animation: rainFall linear forwards;
        filter: drop-shadow(0 5px 5px rgba(0,0,0,0.1));
    }
    @keyframes rainFall {
        0% { transform: translateY(0) rotate(0deg); opacity: 1; }
        100% { transform: translateY(110vh) rotate(360deg); opacity: 0; }
    }
</style>
</head>
<body>
<div class="floating" style="left: 10%; animation-duration: 6s; animation-delay: 0s;">🌷</div>
<div class="floating" style="left: 85%; animation-duration: 9s; animation-delay: 2s;">💖</div>
<div class="floating" style="left: 50%; animation-duration: 7s; animation-delay: 1s;">🌸</div>

<div class="glass-card">
    <h1>3 Keajaiban Tulip</h1>
    
    <div class="display-area">
        <div class="flower-bloom" id="bloomFlower">🌷</div>
        <div class="stem" id="stem">
            <div class="leaf" id="leaf"></div>
        </div>
    </div>

    <div class="btn-group">
        <button class="btn" onclick="keajaiban1(event)">✨ 1. Ledakan Kelopak</button>
        <button class="btn" onclick="keajaiban2()">🌱 2. Bunga Tumbuh</button>
        <button class="btn" onclick="keajaiban3()">🌧️ 3. Hujan Bunga</button>
    </div>
</div>

<script>
    function keajaiban1(e) {
        e.preventDefault();
        const emojis = ['🌷', '🌸', '💖', '✨', '💐'];
        const rect = e.target.getBoundingClientRect();
        const x = rect.left + rect.width / 2;
        const y = rect.top + rect.height / 2;

        for (let i = 0; i < 25; i++) {
            const p = document.createElement('div');
            p.classList.add('petal-burst');
            p.innerText = emojis[Math.floor(Math.random() * emojis.length)];
            
            const angle = Math.random() * Math.PI * 2;
            const dist = Math.random() * 200 + 50;
            
            p.style.setProperty('--x', `${Math.cos(angle) * dist}px`);
            p.style.setProperty('--y', `${Math.sin(angle) * dist}px`);
            p.style.left = `${x}px`;
            p.style.top = `${y}px`;

            document.body.appendChild(p);
            setTimeout(() => p.remove(), 1200);
        }
    }

    function keajaiban2() {
        const stem = document.getElementById('stem');
        const leaf = document.getElementById('leaf');
        const flower = document.getElementById('bloomFlower');

        stem.style.height = '0px';
        leaf.style.opacity = '0';
        flower.style.transform = 'scale(0) translateY(20px)';
        flower.style.opacity = '0';
        flower.innerText = '🌱'; // Mulai dari kecambah

        setTimeout(() => {
            stem.style.height = '80px';
            setTimeout(() => leaf.style.opacity = '1', 500);
        }, 100);

        setTimeout(() => {
            flower.innerText = '🌷'; // Mekar jadi tulip
            flower.style.transform = 'scale(1) translateY(0)';
            flower.style.opacity = '1';
        }, 1200);
    }

    function keajaiban3() {
        const emojis = ['🌷', '🌸', '💖', '✨', '💐', '🌺', '🥀'];
        
        for (let i = 0; i < 60; i++) {
            setTimeout(() => {
                const p = document.createElement('div');
                p.classList.add('rain-petal');
                p.innerText = emojis[Math.floor(Math.random() * emojis.length)];
                
                p.style.left = `${Math.random() * 100}vw`;
                p.style.fontSize = `${Math.random() * 20 + 15}px`;
                p.style.animationDuration = `${Math.random() * 2 + 2}s`;
                
                document.body.appendChild(p);
                
                setTimeout(() => p.remove(), 4000);
            }, i * 50);
        }
    }
</script>
</body>
</html>
