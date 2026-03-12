<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Anime Character Profile</title>
    <style>
        /* --- CSS STYLES --- */
        :root {
            --primary: #ff0055; /* Neon Pink */
            --secondary: #00e5ff; /* Cyan */
            --bg: #0f0f13;
            --card-bg: #1a1a24;
            --text: #ffffff;
        }

        body {
            margin: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg);
            color: var(--text);
            line-height: 1.6;
        }

        /* Hero Section with Background Image */
        header {
            height: 60vh;
            /* Replace the URL below with your main character wallpaper */
            background: linear-gradient(rgba(0,0,0,0.3), rgba(15,15,19,1)), url('https://placehold.co/1920x1080/222/fff?text=Character+Background');
            background-size: cover;
            background-position: center;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            border-bottom: 4px solid var(--primary);
        }

        /* Character Profile Image (Circular) */
        .profile-img-container {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            border: 4px solid var(--secondary);
            overflow: hidden;
            margin-bottom: 20px;
            box-shadow: 0 0 20px var(--secondary);
        }

        .profile-img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        h1 {
            font-size: 3.5rem;
            margin: 10px 0;
            text-transform: uppercase;
            letter-spacing: 3px;
            text-shadow: 0 0 10px var(--primary);
        }

        .subtitle {
            font-size: 1.2rem;
            color: var(--secondary);
            margin-bottom: 20px;
        }

        /* Container */
        .container {
            max-width: 1000px;
            margin: 0 auto;
            padding: 40px 20px;
        }

        /* Stats Grid */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-bottom: 50px;
        }

        .stat-card {
            background: var(--card-bg);
            padding: 20px;
            border-radius: 10px;
            border-left: 3px solid var(--secondary);
            box-shadow: 0 4px 6px rgba(0,0,0,0.3);
        }

        .stat-label {
            color: #888;
            font-size: 0.9rem;
            text-transform: uppercase;
        }

        .stat-value {
            font-size: 1.2rem;
            font-weight: bold;
            color: var(--secondary);
        }

        /* About Section */
        .about-section {
            background: var(--card-bg);
            padding: 40px;
            border-radius: 15px;
            margin-bottom: 50px;
            border: 1px solid #333;
        }

        h2 {
            color: var(--primary);
            border-bottom: 1px solid #333;
            padding-bottom: 10px;
            margin-top: 0;
        }

        /* Gallery Grid */
        .gallery-title {
            text-align: center;
            margin-bottom: 30px;
            font-size: 2rem;
            color: var(--text);
        }

        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
        }

        .gallery-item {
            position: relative;
            overflow: hidden;
            border-radius: 10px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.5);
            transition: transform 0.3s ease;
        }

        .gallery-item:hover {
            transform: translateY(-5px);
        }

        .gallery-item img {
            width: 100%;
            height: 350px;
            object-fit: cover;
            display: block;
            filter: grayscale(40%);
            transition: filter 0.3s ease;
        }

        .gallery-item:hover img {
            filter: grayscale(0%);
        }

        /* Footer */
        footer {
            text-align: center;
            padding: 40px;
            background: #000;
            color: #555;
            margin-top: 50px;
            border-top: 1px solid #333;
        }
    </style>
</head>
<body>

    <header>
        <!-- PROFILE PICTURE -->
        <div class="profile-img-container">
            <!-- REPLACE THIS LINK with your character's face image -->
            <img src="gojo.jpeg" alt="Character Face" class="profile-img">
        </div>

        <h1>THE GREAT GOD GOJO SATURU</h1>
        <div class="subtitle">The Hero of the New Era</div>
    </header>

    <div class="container">
        
        <!-- STATS SECTION -->
        <div class="stats-grid">
            <div class="stat-card">
                <div class="stat-label">Height</div>
                <div class="stat-value">175 cm</div>
            </div>
            <div class="stat-card">
                <div class="stat-label">Weight</div>
                <div class="stat-value">62 kg</div>
            </div>
            <div class="stat-card">
                <div class="stat-label">Birthday</div>
                <div class="stat-value">October 31st</div>
            </div>
            <div class="stat-card">
                <div class="stat-label">Affiliation</div>
                <div class="stat-value">Team 7</div>
            </div>
        </div>

        <!-- ABOUT SECTION -->
        <div class="about-section">
            <h2>Satoru Gojo is one of the most powerful and popular characters in the anime series Jujutsu Kaisen, created by Gege Akutami. He is a special-grade Jujutsu sorcerer and a teacher at Tokyo Jujutsu High, where he trains young sorcerers to fight dangerous curses. Gojo is famous for his extraordinary abilities such as the Limitless technique, Infinity, and the rare Six Eyes, which allow him to control space and cursed energy with incredible precision. His ultimate move, Domain Expansion: Unlimited Void, traps enemies in a dimension filled with infinite information that overwhelms their minds. Despite being extremely powerful, Gojo has a playful and confident personality and often jokes with his students, but in battle he becomes very serious and nearly unbeatable. He usually wears a blindfold or dark glasses to control the power of his Six Eyes, and he is widely considered the strongest sorcerer in the world of Jujutsu Kaisen.</h2>
        </div>

        <!-- GALLERY SECTION -->
        <h2 class="gallery-title">Gallery</h2>
        <div class="gallery">
            
            <!-- IMAGE 1 -->
            <div class="gallery-item">
                <!-- REPLACE THIS LINK with your art image -->
                <img src="GOJO6.jpeg" alt="Character Art 1">
            </div>

            <!-- IMAGE 2 -->
            <div class="gallery-item">
                <!-- REPLACE THIS LINK with your art image -->
                <img src="GOJO3.jpg" alt="Character Art 2">
            </div>

            <!-- IMAGE 3 -->
            <div class="gallery-item">
                <!-- REPLACE THIS LINK with your art image -->
                <img src="gojo.jpeg" alt="Character Art 3">
            </div>

        </div>

    </div>

    <footer>
        <p>Created for THE GREAT GOD GOJO Fan Page</p>
    </footer>

</body>
</html>
