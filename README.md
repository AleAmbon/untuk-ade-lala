
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Selamat Ulang Tahun, Ela Sari! Calon Farmasis Hebat 💊🎉</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(135deg, #4CAF50 0%, #2196F3 100%); /* Gradient hijau-biru tema farmasi */
            color: #333;
            margin: 0;
            padding: 0;
            text-align: center;
            line-height: 1.6;
            overflow-x: hidden; /* Untuk efek particles */
            animation: shimmer 3s ease-in-out infinite alternate;
        }
        @keyframes shimmer {
            0% { background-position: 0% 50%; }
            100% { background-position: 100% 50%; }
        }
        header {
            background: rgba(255, 255, 255, 0.9);
            padding: 40px 20px;
            border-radius: 0 0 50px 50px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            position: relative;
        }
        .photo {
            width: 200px;
            height: 200px;
            border-radius: 50%;
            object-fit: cover;
            margin: 20px auto;
            border: 5px solid #4CAF50;
            box-shadow: 0 8px 20px rgba(0,0,0,0.3);
            animation: fadeIn 2s ease-in-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: scale(0.8); }
            to { opacity: 1; transform: scale(1); }
        }
        h1 {
            font-size: 2.8em;
            margin: 10px 0;
            color: #4CAF50;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
            animation: slideIn 1s ease-out;
        }
        @keyframes slideIn {
            from { transform: translateY(-50px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }
        .container {
            max-width: 900px;
            margin: 0 auto;
            padding: 40px 20px;
        }
        .message {
            background: rgba(255, 255, 255, 0.95);
            border-radius: 20px;
            padding: 40px;
            margin: 30px 0;
            box-shadow: 0 10px 40px rgba(0,0,0,0.15);
            animation: fadeInUp 1.5s ease-out;
            position: relative;
            overflow: hidden;
        }
        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(30px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .pharmacy-icon {
            font-size: 5em;
            margin: 20px 0;
            color: #2196F3;
            animation: pulse 2s infinite;
        }
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }
        .pill {
            display: inline-block;
            width: 120px;
            height: 50px;
            background: linear-gradient(45deg, #ffeb3b, #ffc107);
            border-radius: 25px;
            margin: 15px;
            position: relative;
            animation: bounce 2s infinite, rotate 4s linear infinite;
            box-shadow: 0 4px 10px rgba(0,0,0,0.2);
            transition: transform 0.3s;
        }
        .pill:hover {
            transform: scale(1.1);
        }
        @keyframes bounce {
            0%, 20%, 50%, 80%, 100% { transform: translateY(0) rotate(0deg); }
            40% { transform: translateY(-15px) rotate(5deg); }
            60% { transform: translateY(-8px) rotate(-5deg); }
        }
        @keyframes rotate {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }
        .special-btn {
            background: #4CAF50;
            color: white;
            border: none;
            padding: 15px 30px;
            font-size: 1.2em;
            border-radius: 50px;
            cursor: pointer;
            margin: 20px;
            transition: all 0.3s;
            box-shadow: 0 5px 15px rgba(76, 175, 80, 0.3);
        }
        .special-btn:hover {
            background: #45a049;
            transform: translateY(-3px);
        }
        .hidden-message {
            display: none;
            margin-top: 20px;
            padding: 20px;
            background: #e8f5e8;
            border-radius: 10px;
            font-style: italic;
        }
        .recipe {
            background: #fff3cd;
            border-left: 5px solid #ffc107;
            padding: 20px;
            margin: 20px 0;
            border-radius: 10px;
        }
        /* Confetti Particles */
        .confetti {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: -1;
        }
        .particle {
            position: absolute;
            width: 10px;
            height: 10px;
            background: #ff6b6b;
            animation: fall linear infinite;
        }
        .particle:nth-child(2) { background: #4ecdc4; left: 20%; animation-delay: 1s; }
        .particle:nth-child(3) { background: #45b7d1; left: 40%; animation-delay: 2s; }
        .particle:nth-child(4) { background: #96ceb4; left: 60%; animation-delay: 0.5s; }
        .particle:nth-child(5) { background: #feca57; left: 80%; animation-delay: 1.5s; }
        @keyframes fall {
            to {
                transform: translateY(100vh) rotate(360deg);
                opacity: 0;
            }
        }
        footer {
            background: rgba(255, 255, 255, 0.9);
            color: #4CAF50;
            padding: 30px;
            margin-top: 50px;
            border-radius: 50px 50px 0 0;
            box-shadow: 0 -10px 30px rgba(0,0,0,0.1);
        }
        @media (max-width: 600px) {
            h1 { font-size: 2em; }
            .photo { width: 150px; height: 150px; }
            .pharmacy-icon { font-size: 4em; }
            .pill { width: 100px; height: 40px; }
        }
    </style>
</head>
<body>
    <!-- Confetti Background -->
    <div class="confetti">
        <div class="particle" style="left: 10%; animation-duration: 5s;"></div>
        <div class="particle" style="left: 30%; animation-duration: 6s;"></div>
        <div class="particle" style="left: 50%; animation-duration: 4s;"></div>
        <div class="particle" style="left: 70%; animation-duration: 7s;"></div>
        <div class="particle" style="left: 90%; animation-duration: 5.5s;"></div>
    </div>

    <!-- Audio Latar (Opsional - Hapus jika tidak mau) -->
    <audio id="https://youtu.be/mAJa4SF_VVI?si=cVTyldYcQlDH3_Zr" loop>
        <source src="https://www.soundjay.com/misc/sounds/bell-ringing-05.wav" type="audio/wav"> <!-- Ganti dengan link lagu ulang tahun free, misalnya dari freesound.org -->
        Browser Anda tidak mendukung audio.
    </audio>
    <button onclick="playMusic()" style="position: fixed; top: 20px; right: 20px; background: #4CAF50; color: white; border: none; padding: 10px; border-radius: 50%; cursor: pointer; z-index: 10;">🎵 Play Music</button>

    <header>
        <img src="lala_01.png" alt="Foto Ela Sari - Calon Farmasis Cantik" class="photo">
        <!-- GANTI SRC INI DENGAN FOTO ELA: src="ela-sari.jpg" -->
        <h1>🎉 Selamat Ulang Tahun, Adik Ela Sari! 🎉</h1>
        <p>Calon Farmasis yang Tercinta, Pintar, dan Penuh Semangat! 💊✨</p>
    </header>

    <div class="container">
        <div class="message">
            <div class="pharmacy-icon">💊🏥</div>
            <h2>Hai Ela Sari, Adikku yang Paling Cantik! 🌟</h2>
            <p>Selamat ulang tahun yang spesial! Hari ini adalah hari bahagiamu, calon farmasis yang kelihatan begitu cerdas dan berdedikasi. Kamu sedang mengejar gelar farmasi di kampus ternama Ambon – pasti penuh tantangan, tapi kakak yakin kamu bakal sukses besar! Tetap semangat ya, nanti jadi apoteker hebat yang menyelamatkan banyak nyawa. 🚀</p>
            
            <div class="recipe">
                <h3>Resep Bahagia dari Kakak untuk Ela: 💖</h3>
                <ul style="text-align: left; display: inline-block;">
                    <li>1 gelas semangat belajar farmasi</li>
                    <li>Segenggam tawa meski suka mengelawan (hehe! 😜)</li>
                    <li>Cukup istirahat untuk tetap sehat-sehat selalu</li>
                    <li>Sendok penuh cinta dari keluarga</li>
                </ul>
                <p><em>Campur rata, minum setiap hari. Efek: Sukses dan bahagia seumur hidup! 🥳</em></p>
            </div>

            <p>Sehat-sehat ya selalu, jaga dirimu yang lagi belajar ilmu kesehatan. Walaupun suka mengelawan, itu justru bikin kamu unik dan kuat! Kakak bangga banget sama kamu. Semoga tahun ini penuh keajaiban, nilai A+, dan mimpi indah terwujud. Love you tons! ❤️</p>
            
            <div style="margin: 30px 0;">
                <span class="pill">Pil Bahagia 💊</span>
                <span class="pill">Pil Semangat 🔥</span>
                <span class="pill">Pil Sukses 🌟</span>
            </div>

            <button class="special-btn" onclick="toggleMessage()">Klik untuk Pesan Spesial dari Kakak! 🎁</button>
            <div id="hiddenMsg" class="hidden-message">
                <p>Ela, kamu adalah adik terbaik yang pernah kakak punya. Teruslah bersinar di Ambon, dan ingat: Kakak selalu di sini buat dukung kamu. Selamat ulang tahun lagi! Hugs & Kisses 😘</p>
            </div>
        </div>
    </div>

    <footer>
        <p>&copy; 2023 Ucapan Spesial untuk Ela Sari. Dibuat dengan cinta penuh dari Kakak! 💚💊</p>
        <p>Bagikan ke Ela: <a href="#" style="color: #2196F3;">Kirim Link Ini</a></p>
    </footer>

    <script>
        function toggleMessage() {
            const msg = document.getElementById('hiddenMsg');
            msg.style.display = msg.style.display === 'none' ? 'block' : 'none';
            msg.style.animation = 'fadeInUp 0.5s ease-out';
        }
        
        function playMusic() {
            const audio = document.getElementById('birthdayMusic');
            audio.play().catch(e => alert('Klik allow audio di browser untuk musik!'));
        }
        
        // Auto-start confetti on load
        window.onload = function() {
            // Tambah lebih banyak particles jika mau
        };
    </script>
</body>
</html>
