<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PXR ESPORT | Officiel</title>
    <style>
        :root {
            --noir: #0a0a0a;
            --orange: #FF8C00;
            --jaune: #FFD700;
            --blanc: #ffffff;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', sans-serif; }
        body { background-color: var(--noir); color: var(--blanc); overflow-x: hidden; }

        /* NAVIGATION */
        nav {
            background: #000; padding: 20px 5%; display: flex; justify-content: space-between;
            align-items: center; border-bottom: 2px solid var(--orange); position: fixed;
            width: 100%; top: 0; z-index: 1000;
        }
        .logo { font-size: 24px; font-weight: 900; text-transform: uppercase; cursor: pointer; }
        .logo span { color: var(--jaune); }
        nav ul { display: flex; list-style: none; }
        nav ul li { margin-left: 25px; }
        nav ul li a { color: white; text-decoration: none; font-weight: bold; text-transform: uppercase; cursor: pointer; }

        /* GESTION DES PAGES */
        .page { display: none; min-height: 100vh; padding-top: 80px; }
        .active-page { display: flex; flex-direction: column; }

        /* ACCUEIL AVEC IMAGE À 50% DE LUMINOSITÉ */
        #accueil {
            height: 100vh; padding-top: 0; align-items: center; justify-content: center;
            position: relative; text-align: center; overflow: hidden;
        }

        .bg-image {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background-image: url('file:///C:/Users/matyaubermas/Downloads/logo%20PXR%20ESPORT.png');
            background-size: cover;
            background-position: center;
            filter: brightness(0.5);
            z-index: 1;
        }
        
        .hero-content { position: relative; z-index: 2; }
        h1 { font-size: 70px; text-transform: uppercase; margin-bottom: 10px; }
        .slogan { color: var(--jaune); letter-spacing: 5px; margin-bottom: 40px; font-weight: bold; }

        /* BOUTONS */
        .btn {
            padding: 15px 40px; font-weight: bold; text-transform: uppercase;
            border-radius: 5px; transition: 0.3s; cursor: pointer; border: none; margin: 10px;
            display: inline-block; text-decoration: none;
        }
        .btn-yellow { background: var(--jaune); color: #000; }
        .btn-outline { border: 2px solid var(--jaune); background: transparent; color: var(--jaune); }
        .btn:hover { background: var(--orange); color: #000; transform: scale(1.05); }

        /* PAGE ATTENTE */
        #loading-boutique {
            background: var(--noir); justify-content: center; align-items: center; text-align: center;
        }
        #timer-text { 
            font-size: clamp(20px, 4vw, 40px); 
            color: var(--jaune); 
            font-weight: bold; 
            text-transform: uppercase;
            margin-top: 20px;
            letter-spacing: 2px;
        }

        /* BOUTIQUE */
        .container { padding: 60px 10%; text-align: center; width: 100%; }
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 30px; margin-top: 40px; }
        .card { background: #111; padding: 20px; border: 1px solid #333; border-radius: 10px; }
        .product-img { width: 100%; height: 250px; background: #222; border-radius: 5px; }

        /* STAFF AVEC ANIMATION BRILLANTE */
        .staff-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 30px; margin-top: 50px; }
        
        .staff-card { 
            background: #111; 
            padding: 30px; 
            border: 1px solid #333;
            border-bottom: 4px solid var(--orange); 
            text-align: center; 
            border-radius: 10px;
            transition: all 0.4s ease; /* Animation fluide */
            position: relative;
            overflow: hidden;
        }

        /* EFFET AU SURVOL (MOUSE OVER) */
        .staff-card:hover {
            transform: translateY(-10px) scale(1.02);
            border-color: var(--jaune);
            box-shadow: 0 0 25px rgba(255, 215, 0, 0.4); /* Brillance jaune */
        }

        .profile-pic {
            width: 120px;
            height: 120px;
            border-radius: 50%;
            border: 3px solid var(--jaune);
            margin: 0 auto 20px;
            background: #222;
            background-size: cover;
            background-position: center;
            transition: 0.4s;
        }

        .staff-card:hover .profile-pic {
            box-shadow: 0 0 15px var(--jaune);
            transform: scale(1.1);
        }

        .staff-card h3 { color: var(--blanc); text-transform: uppercase; letter-spacing: 1px; }
        .staff-card p { color: var(--jaune); font-weight: bold; margin-top: 5px; font-size: 14px; }
    </style>
</head>
<body>

    <nav>
        <div class="logo" onclick="showPage('accueil')">PXR<span>ESPORT</span></div>
        <ul>
            <li><a onclick="showPage('accueil')">Accueil</a></li>
            <li><a onclick="startBoutiqueTimer()">Boutique</a></li>
            <li><a onclick="showPage('staff')">Staff</a></li>
        </ul>
    </nav>

    <div id="accueil" class="page active-page">
        <div class="bg-image"></div>
        <div class="hero-content">
            <h1>PXR ESPORT</h1>
            <p class="slogan">DOMINER • VAINCRE • RECOUPER</p>
            <button class="btn btn-yellow" onclick="startBoutiqueTimer()">Boutique</button>
            <button class="btn btn-outline" onclick="showPage('staff')">Staff</button>
        </div>
    </div>

    <div id="loading-boutique" class="page">
        <div class="hero-content">
            <h2 style="text-transform: uppercase; letter-spacing: 3px; opacity: 0.8;">Lancement de la collection</h2>
            <div id="timer-text">Chargement du compte à rebours...</div>
        </div>
    </div>

    <div id="boutique" class="page">
        <div class="container">
            <h1>COLLECTION <span style="color:var(--orange)">2026</span></h1>
            <div class="grid">
                <div class="card"><div class="product-img"></div><h3 style="margin-top:15px">Maillot PXR</h3><p style="color:var(--jaune)">45€</p></div>
                <div class="card"><div class="product-img"></div><h3 style="margin-top:15px">Hoodie PXR</h3><p style="color:var(--jaune)">60€</p></div>
            </div>
        </div>
    </div>

    <div id="staff" class="page">
        <div class="container">
            <h1>NOTRE <span style="color:var(--orange)">STAFF</span></h1>
            <div class="staff-grid">
                <div class="staff-card">
                    <div class="profile-pic" style="background-image: url('file:///C:/Users/matyaubermas/Downloads/45e4b77447d0dd8649b06e7ddec6916d.jpg');"></div>
                    <h3>PXR VYRKO</h3>
                    <p>Fondateur / CEO</p>
                </div>
                <div class="staff-card">
                    <div class="profile-pic" style="background-image: url('https://media.discordapp.net/attachments/1502270087871205496/1502326701093421177/IMG_1610.jpg?ex=69ff4e45&is=69fdfcc5&hm=97f544de0ad20ed295ccf7cfd0153ba8f3c5f4ab18b87da36848a5db50511dc4&=&format=webp&width=566&height=930');"></div>
                    <h3>PXR LoEDY2k26</h3>
                    <p>Fondateur / CEO</p>
                </div>
            </div>
        </div>
    </div>

    <script>
        function showPage(pageId) {
            const pages = document.querySelectorAll('.page');
            pages.forEach(p => p.style.display = 'none');
            
            const target = document.getElementById(pageId);
            if (target) {
                if(pageId === 'accueil' || pageId === 'loading-boutique') {
                    target.style.display = 'flex';
                } else {
                    target.style.display = 'block';
                }
            }
            window.scrollTo(0,0);
        }

        function startBoutiqueTimer() {
            showPage('loading-boutique');
            let totalSeconds = 25 * 24 * 60 * 60;
            const timerDisplay = document.getElementById('timer-text');

            const countdown = setInterval(() => {
                totalSeconds--;
                if (totalSeconds <= 0) {
                    clearInterval(countdown);
                    showPage('boutique');
                    return;
                }
                const days = Math.floor(totalSeconds / (24 * 3600));
                const hours = Math.floor((totalSeconds % (24 * 3600)) / 3600);
                const minutes = Math.floor((totalSeconds % 3600) / 60);
                const seconds = totalSeconds % 60;
                timerDisplay.innerText = `Ouverture dans ${days}j ${hours}h ${minutes}m ${seconds}s`;
            }, 1000);
        }
    </script>
</body>
</html>
