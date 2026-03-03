<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kenzodistaananta | Security Enthusiast Blog</title>
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;500;600&family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
    
    <style>
        /* --- CSS VARIABLES --- */
        :root {
            --bg-body: #0b0c10;
            --bg-card: #1f2833;
            --bg-nav: rgba(11, 12, 16, 0.95);
            --accent-cyan: #66fcf1;
            --accent-dark-cyan: #45a29e;
            --text-main: #ffffff;
            --text-muted: #c5c6c7;
            --border-color: #2c3e50;
            --font-main: 'Inter', sans-serif;
            --font-code: 'Fira Code', monospace;
            --transition-smooth: all 0.5s cubic-bezier(0.25, 0.8, 0.25, 1);
        }

        /* --- RESET & BASIC --- */
        * { margin: 0; padding: 0; box-sizing: border-box; }
        
        body {
            font-family: var(--font-main);
            background-color: var(--bg-body);
            color: var(--text-main);
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: var(--bg-body); }
        ::-webkit-scrollbar-thumb { background: var(--accent-dark-cyan); border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: var(--accent-cyan); }

        a { text-decoration: none; color: inherit; transition: var(--transition-smooth); }
        ul { list-style: none; }
        img { max-width: 100%; display: block; }

        /* --- PRELOADER --- */
        #preloader {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: var(--bg-body);
            z-index: 9999;
            display: flex;
            justify-content: center;
            align-items: center;
            transition: opacity 0.5s ease, visibility 0.5s;
        }
        .loader-content {
            text-align: center;
        }
        .spinner {
            width: 50px;
            height: 50px;
            border: 3px solid rgba(102, 252, 241, 0.1);
            border-radius: 50%;
            border-top-color: var(--accent-cyan);
            animation: spin 1s ease-in-out infinite;
            margin: 0 auto 1rem auto;
        }
        @keyframes spin { to { transform: rotate(360deg); } }

        /* --- ANIMATION CLASSES (SCROLL REVEAL) --- */
        .reveal {
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.8s ease-out;
        }
        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }

        /* --- UTILITIES --- */
        .container { max-width: 1200px; margin: 0 auto; padding: 0 20px; }
        
        .section-title {
            font-size: 1.8rem;
            margin-bottom: 2rem;
            border-left: 5px solid var(--accent-cyan);
            padding-left: 15px;
            display: flex;
            align-items: center;
            justify-content: space-between;
        }
        
        .view-all {
            font-size: 0.9rem;
            color: var(--accent-cyan);
            font-family: var(--font-code);
        }
        .view-all:hover { letter-spacing: 1px; }

        .badge {
            background: rgba(102, 252, 241, 0.1);
            color: var(--accent-cyan);
            padding: 4px 10px;
            border-radius: 4px;
            font-size: 0.75rem;
            font-family: var(--font-code);
            text-transform: uppercase;
            letter-spacing: 1px;
            display: inline-block;
            margin-bottom: 10px;
            border: 1px solid rgba(102, 252, 241, 0.2);
        }

        /* --- HEADER --- */
        header {
            position: sticky;
            top: 0;
            z-index: 1000;
            background-color: var(--bg-nav);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid var(--border-color);
            padding: 1rem 0;
            transition: all 0.3s ease;
        }

        .nav-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .brand {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo-icon {
            font-size: 1.5rem;
            color: var(--accent-cyan);
            animation: pulse-glow 3s infinite;
        }

        @keyframes pulse-glow {
            0% { text-shadow: 0 0 5px rgba(102, 252, 241, 0.2); }
            50% { text-shadow: 0 0 20px rgba(102, 252, 241, 0.6); }
            100% { text-shadow: 0 0 5px rgba(102, 252, 241, 0.2); }
        }

        .logo-text {
            font-size: 1.2rem;
            font-weight: 700;
            font-family: var(--font-code);
        }

        .nav-links { display: flex; gap: 2rem; }
        .nav-links a { 
            color: var(--text-muted); 
            font-size: 0.95rem; 
            font-weight: 500; 
            position: relative;
        }
        .nav-links a::after {
            content: '';
            position: absolute;
            width: 0;
            height: 2px;
            bottom: -5px;
            left: 0;
            background-color: var(--accent-cyan);
            transition: width 0.3s ease;
        }
        .nav-links a:hover::after, .nav-links a.active::after { width: 100%; }
        .nav-links a:hover, .nav-links a.active { color: var(--accent-cyan); }

        .btn-social {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: rgba(255,255,255,0.05);
            padding: 8px 16px;
            border-radius: 50px;
            border: 1px solid var(--border-color);
            color: var(--text-main);
            font-size: 0.85rem;
        }
        .btn-social:hover { 
            background: var(--accent-cyan); 
            color: var(--bg-body); 
            border-color: var(--accent-cyan);
            box-shadow: 0 0 15px rgba(102, 252, 241, 0.4);
        }

        /* --- HERO SECTION --- */
        .hero {
            padding: 6rem 0 4rem 0;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        /* Animated Background */
        .hero::before {
            content: '';
            position: absolute;
            top: -50%; left: -50%;
            width: 200%; height: 200%;
            background: radial-gradient(circle, rgba(102, 252, 241, 0.05) 0%, transparent 60%);
            animation: rotate-bg 20s linear infinite;
            z-index: -1;
        }
        @keyframes rotate-bg { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 0.5rem;
            line-height: 1.2;
            opacity: 0;
            animation: fadeInDown 1s ease forwards 0.5s;
        }

        .hero h1 span { 
            color: var(--accent-cyan);
            background: linear-gradient(90deg, var(--accent-cyan), #ffffff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .hero-subtitle {
            font-size: 1.1rem;
            color: var(--text-muted);
            margin-bottom: 2rem;
            font-family: var(--font-code);
            opacity: 0;
            animation: fadeInUp 1s ease forwards 0.8s;
        }

        @keyframes fadeInDown {
            from { opacity: 0; transform: translateY(-20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* --- AUTHOR CARD --- */
        .author-card {
            background: linear-gradient(145deg, var(--bg-card), #151b22);
            padding: 2.5rem;
            border-radius: 16px;
            border: 1px solid var(--border-color);
            display: flex;
            align-items: center;
            gap: 2rem;
            margin-bottom: 4rem;
            max-width: 900px;
            margin-left: auto;
            margin-right: auto;
            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
            transition: transform 0.3s ease;
        }
        .author-card:hover { transform: translateY(-5px); }

        .author-img {
            width: 130px;
            height: 130px;
            border-radius: 50%;
            border: 3px solid var(--accent-cyan);
            padding: 3px;
            flex-shrink: 0;
            background-color: #000;
            position: relative;
            animation: float 6s ease-in-out infinite;
        }
        
        .author-img::after {
            content: '';
            position: absolute;
            top: -10px; left: -10px; right: -10px; bottom: -10px;
            border-radius: 50%;
            border: 1px dashed var(--accent-dark-cyan);
            animation: spin-reverse 15s linear infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }
        @keyframes spin-reverse { to { transform: rotate(-360deg); } }
        
        .author-img img {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            object-fit: cover;
        }

        .author-info h3 { font-size: 1.6rem; margin-bottom: 0.2rem; letter-spacing: 0.5px; }
        .author-info .role { 
            color: var(--accent-cyan); 
            font-family: var(--font-code); 
            font-size: 0.9rem; 
            margin-bottom: 1rem; 
            display: block; 
            text-transform: uppercase;
            letter-spacing: 2px;
        }
        .author-info p { color: var(--text-muted); font-size: 0.95rem; margin-bottom: 1.5rem; max-width: 600px; }
        
        .author-socials a {
            margin-right: 15px;
            color: var(--text-muted);
            font-size: 1.2rem;
            transition: all 0.3s;
            display: inline-flex;
            justify-content: center;
            align-items: center;
            width: 40px; height: 40px;
            border-radius: 50%;
            background: rgba(255,255,255,0.05);
        }
        .author-socials a:hover { 
            background: var(--accent-cyan); 
            color: var(--bg-body); 
            transform: rotate(360deg);
        }

        /* --- GRID SYSTEM --- */
        .grid-3 {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2.5rem;
        }

        .post-card {
            background: var(--bg-card);
            border-radius: 12px;
            overflow: hidden;
            border: 1px solid var(--border-color);
            transition: var(--transition-smooth);
            display: flex;
            flex-direction: column;
            position: relative;
        }

        .post-card::before {
            content: '';
            position: absolute;
            top: 0; left: 0; width: 100%; height: 4px;
            background: linear-gradient(90deg, var(--accent-cyan), var(--accent-dark-cyan));
            transform: scaleX(0);
            transform-origin: left;
            transition: transform 0.4s ease;
            z-index: 2;
        }

        .post-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0,0,0,0.4);
        }
        .post-card:hover::before { transform: scaleX(1); }

        .card-img-wrapper {
            position: relative;
            height: 200px;
            overflow: hidden;
            background-color: #000;
        }

        .card-img-wrapper img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.7s cubic-bezier(0.25, 0.46, 0.45, 0.94);
            filter: grayscale(40%);
        }

        .post-card:hover .card-img-wrapper img {
            transform: scale(1.1);
            filter: grayscale(0%);
        }

        .card-body { padding: 1.8rem; flex-grow: 1; display: flex; flex-direction: column; position: relative; z-index: 1; background: var(--bg-card); }
        
        .card-body h3 {
            font-size: 1.2rem;
            margin-bottom: 0.8rem;
            line-height: 1.4;
            transition: color 0.3s;
        }

        .card-body h3 a:hover { color: var(--accent-cyan); }

        .card-body p {
            color: var(--text-muted);
            font-size: 0.9rem;
            margin-bottom: 1.5rem;
            flex-grow: 1;
            display: -webkit-box;
            -webkit-line-clamp: 3;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }

        .card-meta {
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 0.8rem;
            color: var(--text-muted);
            border-top: 1px solid rgba(255,255,255,0.05);
            padding-top: 1rem;
            font-family: var(--font-code);
        }

        .read-link {
            color: var(--accent-cyan);
            font-weight: 600;
            display: flex;
            align-items: center;
            gap: 5px;
        }
        .read-link i { transition: transform 0.3s; }
        .read-link:hover { gap: 10px; }
        .read-link:hover i { transform: translateX(5px); }

        /* --- SECTIONS --- */
        .section-spacer { padding: 2rem 0; }
        .bg-darker { background-color: #0f1115; position: relative; }
        .bg-darker::before {
            content: '';
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background: radial-gradient(circle at top right, rgba(69, 162, 158, 0.05), transparent 40%);
            pointer-events: none;
        }

        /* --- FOOTER --- */
        footer {
            background-color: #050505;
            padding: 4rem 0 2rem 0;
            border-top: 1px solid var(--border-color);
            margin-top: 4rem;
            position: relative;
        }

        .footer-content {
            display: grid;
            grid-template-columns: 2fr 1fr 1fr;
            gap: 3rem;
            margin-bottom: 3rem;
        }

        .footer-brand h2 {
            font-family: var(--font-code);
            color: var(--accent-cyan);
            margin-bottom: 1rem;
            position: relative;
            display: inline-block;
        }
        .footer-brand h2::after {
            content: '';
            position: absolute;
            bottom: -5px; left: 0; width: 0; height: 2px;
            background: var(--accent-cyan);
            transition: width 0.3s ease;
        }
        .footer-brand:hover h2::after { width: 100%; }

        .footer-brand p { color: var(--text-muted); max-width: 300px; font-size: 0.9rem; }
        
        .footer-contact-item {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-bottom: 0.8rem;
            color: var(--text-muted);
            font-size: 0.9rem;
            transition: transform 0.3s;
        }
        .footer-contact-item:hover { transform: translateX(5px); color: var(--text-main); }
        .footer-contact-item i { color: var(--accent-cyan); width: 20px; text-align: center; }

        .footer-links h4 { color: var(--text-main); margin-bottom: 1.2rem; }
        .footer-links ul li { margin-bottom: 0.6rem; }
        .footer-links ul li a { color: var(--text-muted); font-size: 0.9rem; display: inline-block; }
        .footer-links ul li a:hover { color: var(--accent-cyan); transform: translateX(5px); }

        .copyright-bar {
            text-align: center;
            padding-top: 2rem;
            border-top: 1px solid rgba(255,255,255,0.05);
            font-size: 0.8rem;
            color: #555;
            font-family: var(--font-code);
        }

        /* --- RESPONSIVE --- */
        @media (max-width: 768px) {
            .hero h1 { font-size: 2rem; }
            .author-card { flex-direction: column; text-align: center; padding: 2rem 1.5rem; }
            .footer-content { grid-template-columns: 1fr; text-align: center; }
            .footer-contact-item { justify-content: center; }
            .footer-brand h2::after { left: 50%; transform: translateX(-50%); }
            .nav-links { display: none; } 
        }
    </style>
</head>
<body>

    <!-- Preloader -->
    <div id="preloader">
        <div class="loader-content">
            <div class="spinner"></div>
            <p style="font-family: var(--font-code); color: var(--accent-cyan); font-size: 0.8rem; letter-spacing: 2px;">INITIALIZING SECURE CONNECTION...</p>
        </div>
    </div>

    <!-- Header -->
    <header>
        <div class="container nav-container">
            <div class="brand">
                <i class="fas fa-shield-halved logo-icon"></i>
                <span class="logo-text">KENZODISTA<span style="color:var(--accent-cyan)">ANANTA</span></span>
            </div>
            
            <nav>
                <ul class="nav-links">
                    <li><a href="#" class="active">Beranda</a></li>
                    <li><a href="#popular">Artikel Populer</a></li>
                    <li><a href="#latest">Tutorial Hacking</a></li>
                    <li><a href="#tools">Tools</a></li>
                </ul>
            </nav>

            <a href="https://instagram.com/kenzodistaananta" target="_blank" class="btn-social">
                <i class="fab fa-instagram"></i> Follow
            </a>
        </div>
    </header>

    <main>
        <!-- Hero -->
        <section class="hero">
            <div class="container">
                <span class="badge">Ethical Hacking & Cyber Security</span>
                <h1>Eksplorasi Kedalaman <br><span>Dunia Siber</span></h1>
                <p class="hero-subtitle">Membongkar keamanan, memahami serangan, dan membangun pertahanan yang lebih kuat.</p>
            </div>
        </section>

        <!-- Author Profile -->
        <section class="container">
            <div class="author-card reveal">
                <div class="author-img">
                    <img src="https://z-cdn-media.chatglm.cn/files/91db1a6a-0743-492b-b219-a5646ed85eda.png?auth_key=1872558429-a0122d6cdcee45ef8fa60643ee4e0ea4-0-8f9d403543444a22cd3e9bda9b16c308" alt="Kenzodistaananta Profile">
                </div>
                <div class="author-info">
                    <h3>kenzodistaananta</h3>
                    <span class="role">Security Enthusiast</span>
                    <p>Selamat datang di ruang digital saya. Di sini saya mendokumentasikan perjalanan saya dalam mempelajari keamanan jaringan, penetration testing, dan berbagai teknik hacking modern secara etis.</p>
                    <div class="author-socials">
                        <a href="https://instagram.com/kenzodistaananta" title="Instagram"><i class="fab fa-instagram"></i></a>
                        <a href="mailto:payakumbuhpediastoreid@gmail.com" title="Email"><i class="fas fa-envelope"></i></a>
                        <a href="#" title="GitHub"><i class="fab fa-github"></i></a>
                    </div>
                </div>
            </div>
        </section>

        <!-- Popular Articles -->
        <section id="popular" class="section-spacer">
            <div class="container">
                <div class="section-title reveal">
                    <span>Artikel Pilihan</span>
                    <a href="#" class="view-all">Lihat Semua <i class="fas fa-arrow-ri
