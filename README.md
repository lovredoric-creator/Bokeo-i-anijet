# Bokeo-i-anijet
Bokeo i Anijet
<!DOCTYPE html>
<html lang="hr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Boke i Anijet - Sinjska Legenda</title>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;700&family=Playfair+Display:ital,wght@0,400;1,700&display=swap" rel="stylesheet">
    <style>
        :root {
            --gold: #c5a059;
            --dark-red: #4a0404;
            --black: #0a0a0a;
        }

        body {
            margin: 0;
            padding: 0;
            background-color: var(--black);
            color: #e0e0e0;
            font-family: 'Playfair Display', serif;
            overflow-x: hidden;
        }

        /* Pozadina s česticama srca */
        #hearts-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
        }

        .heart {
            position: absolute;
            color: rgba(255, 0, 0, 0.3);
            font-size: 20px;
            animation: float 10s infinite linear;
        }

        @keyframes float {
            0% { transform: translateY(100vh) rotate(0deg); opacity: 0; }
            10% { opacity: 0.5; }
            90% { opacity: 0.5; }
            100% { transform: translateY(-10vh) rotate(360deg); opacity: 0; }
        }

        /* Hero sekcija */
        header {
            height: 100vh;
            background: linear-gradient(to bottom, rgba(0,0,0,0.3), var(--black)), url('boke.jpg');
            background-size: cover;
            background-position: center;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            position: relative;
            z-index: 2;
        }

        h1 {
            font-family: 'Cinzel', serif;
            font-size: 4rem;
            color: var(--gold);
            margin: 0;
            text-shadow: 2px 2px 10px rgba(0,0,0,0.8);
        }

        .subtitle {
            font-size: 1.5rem;
            font-style: italic;
            margin-top: 10px;
        }

        /* Audio Control */
        .audio-player {
            margin-top: 30px;
            background: rgba(197, 160, 89, 0.2);
            padding: 15px;
            border-radius: 50px;
            border: 1px solid var(--gold);
        }

        /* Sadržaj */
        .content {
            max-width: 800px;
            margin: 0 auto;
            padding: 80px 20px;
            position: relative;
            z-index: 2;
            line-height: 1.8;
        }

        .section-title {
            font-family: 'Cinzel', serif;
            color: var(--gold);
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 50px;
        }

        /* Timeline */
        .timeline {
            position: relative;
            border-left: 2px solid var(--gold);
            padding-left: 30px;
            margin-left: 20px;
        }

        .event {
            margin-bottom: 40px;
            position: relative;
        }

        .event::before {
            content: '';
            position: absolute;
            left: -41px;
            top: 5px;
            width: 20px;
            height: 20px;
            background: var(--dark-red);
            border: 2px solid var(--gold);
            border-radius: 50%;
        }

        .event h3 {
            color: var(--gold);
            margin: 0;
        }

        .tragedy {
            background: linear-gradient(45deg, #1a0202, #0a0a0a);
            padding: 40px;
            border: 1px solid var(--dark-red);
            border-radius: 10px;
            text-align: center;
            font-style: italic;
        }

        footer {
            text-align: center;
            padding: 40px;
            font-size: 0.9rem;
            color: var(--gold);
            border-top: 1px solid rgba(197, 160, 89, 0.3);
        }
    </style>
</head>
<body>

    <div id="hearts-container"></div>

    <header>
        <h1>BOKE & ANIJET</h1>
        <p class="subtitle">Sinjska legenda o ljubavi i vječnosti</p>
        
       <div class="audio-player">
    <audio id="bgMusic" loop>
        <source src="Voice 260330_142814.m4a" type="audio/mp4">
        <source src="glazba.mp3" type="audio/mpeg">
        Vaš preglednik ne podržava audio element.
    </audio>
    <button onclick="toggleMusic()" id="musicBtn" style="background: none; border: 1px solid var(--gold); color: var(--gold); padding: 10px 20px; border-radius: 20px; cursor: pointer; font-family: 'Cinzel', serif;">
        🎵 Pusti ljubavnu temu
    </button>
</div>
                ▶ Pokreni glazbu
            </button>
        </div>
    </header>

    <div class="content">
        <h2 class="section-title">Putokazi Ljubavi</h2>
        
        <div class="timeline">
            <div class="event">
                <h3>Susret na Pijaci</h3>
                <p>Sve je počelo pod suncem glavnog sinjskog trga. Pogledi su im se sreli među kamenim zidinama, a svijet oko njih je utihnuo.</p>
            </div>
            <div class="event">
                <h3>Šapat u Caffe Baru Alkar</h3>
                <p>Njihovi prvi razgovori, skriveni od znatiželjnih očiju, odvijali su se uz miris kave u Alkaru, gdje su kovali planove o zajedničkoj budućnosti.</p>
            </div>
            <div class="event">
                <h3>Zavjet pred Gospom</h3>
                <p>U tišini crkve Gospe Sinjske, pred oltarom su se zakleli na vječnu odanost, ne sluteći kakva ih sudbina čeka.</p>
            </div>
        </div>

        <div class="tragedy">
            <h2 style="color: var(--gold); font-style: normal;">Kraj Jedne Legende</h2>
            <p>Kada se Anijet razboljela, Boke nije napuštao njenu postelju. U trenu kada je izdahnula u njegovu naručju, on je, ne mogavši zamisliti život bez nje, ispio otrov. Skončao je s njom, ujedinjen u smrti kao što su bili u ljubavi.</p>
            <p>Do danas, na dan njihova odlaska, nitko se u Sinju ne vjenčava njima u čast. Legenda kaže da gradom tada vlada posebna tišina, sjećanje na dvoje mladih koji su voljeli do samog kraja.</p>
        </div>
    </div>

    <footer>
        <p>© 2026 - Posvećeno Bokeu i Anijet. Njihova priča živi vječno.</p>
    </footer>

    <script>
        // Funkcija za pokretanje/pauziranje glazbe
        function toggleMusic() {
            var audio = document.getElementById("bgMusic");
            var btn = document.getElementById("musicBtn");
            if (audio.paused) {
                audio.play();
                audio.volume = 0.4; // Lagana glasnoća
                btn.innerHTML = "⏸ Pauziraj glazbu";
            } else {
                audio.pause();
                btn.innerHTML = "▶ Pokreni glazbu";
            }
        }

        // Generiranje letećih srca
        function createHeart() {
            const container = document.getElementById('hearts-container');
            const heart = document.createElement('div');
            heart.classList.add('heart');
            heart.innerHTML = '❤';
            heart.style.left = Math.random() * 100 + 'vw';
            heart.style.animationDuration = (Math.random() * 5 + 5) + 's';
            heart.style.fontSize = (Math.random() * 20 + 10) + 'px';
            
            container.appendChild(heart);

            setTimeout(() => {
                heart.remove();
            }, 10000);
        }

        setInterval(createHeart, 500);
    </script>
</body>
</html>
