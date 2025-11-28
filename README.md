#URBAN EDGE SALON
            <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Urban Edge Salon | Redefine Your Style</title>
    
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">

    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <style>
        /* --- CSS VARIABLES & RESET --- */
        :root {
            --color-gold: #D4AF37;
            --color-gold-hover: #b59226;
            --color-black: #050505;
            --color-dark-gray: #121212;
            --color-white: #FFFFFF;
            --color-light-gray: #e0e0e0;
            --font-heading: 'Playfair Display', serif;
            --font-body: 'Poppins', sans-serif;
            --transition: all 0.4s ease;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: var(--font-body);
            background-color: var(--color-black);
            color: var(--color-light-gray);
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* --- TYPOGRAPHY --- */
        h1, h2, h3, h4 {
            font-family: var(--font-heading);
            color: var(--color-white);
            font-weight: 700;
        }

        h2 {
            font-size: 3rem;
            margin-bottom: 0.5rem;
            text-align: center;
        }

        .gold-text {
            color: var(--color-gold);
        }

        .section-title {
            text-align: center;
            margin-bottom: 3.5rem;
            position: relative;
        }

        .section-title span {
            display: block;
            font-size: 0.9rem;
            font-family: var(--font-body);
            color: var(--color-gold);
            letter-spacing: 3px;
            text-transform: uppercase;
            margin-bottom: 0.5rem;
        }

        /* --- BUTTONS --- */
        .btn {
            display: inline-block;
            padding: 14px 35px;
            font-size: 0.9rem;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1px;
            text-decoration: none;
            transition: var(--transition);
            border: 1px solid var(--color-gold);
            cursor: pointer;
            position: relative;
            overflow: hidden;
        }

        .btn-primary {
            background-color: var(--color-gold);
            color: var(--color-black);
        }

        .btn-primary:hover {
            background-color: var(--color-white);
            border-color: var(--color-white);
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(212, 175, 55, 0.2);
        }

        .btn-outline {
            background-color: transparent;
            color: var(--color-gold);
        }

        .btn-outline:hover {
            background-color: var(--color-gold);
            color: var(--color-black);
            transform: translateY(-3px);
        }

        /* --- HEADER & NAV --- */
        header {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(5, 5, 5, 0.95);
            backdrop-filter: blur(10px);
            z-index: 1000;
            padding: 1rem 5%;
            border-bottom: 1px solid rgba(212, 175, 55, 0.1);
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-family: var(--font-heading);
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--color-white);
            text-decoration: none;
            letter-spacing: -1px;
        }

        .logo span {
            color: var(--color-gold);
        }

        .nav-links {
            display: flex;
            list-style: none;
        }

        .nav-links li {
            margin-left: 2.5rem;
        }

        .nav-links a {
            color: var(--color-white);
            text-decoration: none;
            font-size: 0.85rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            transition: var(--transition);
            position: relative;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            width: 0;
            height: 1px;
            bottom: -5px;
            left: 0;
            background-color: var(--color-gold);
            transition: var(--transition);
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .nav-links a:hover {
            color: var(--color-gold);
        }

        .hamburger {
            display: none;
            cursor: pointer;
            color: var(--color-gold);
            font-size: 1.5rem;
        }

        /* --- HERO SECTION --- */
        .hero {
            height: 100vh;
            /* Eye-Catchy Image: Dark mood, sharp contrast, stylish man */
            background: linear-gradient(to right, rgba(0,0,0,0.9), rgba(0,0,0,0.4)), url('https://images.unsplash.com/photo-1605497788044-5a32c7078486?q=80&w=2574&auto=format&fit=crop');
            background-size: cover;
            background-position: center top;
            display: flex;
            align-items: center;
            justify-content: flex-start; /* Left align text */
            padding: 0 10%;
            position: relative;
        }

        .hero-content {
            max-width: 600px;
            animation: fadeIn Up 1s ease-out;
            position: relative;
            z-index: 2;
        }

        .hero h1 {
            font-size: 4.5rem;
            margin-bottom: 1.5rem;
            line-height: 1.1;
            text-shadow: 2px 2px 10px rgba(0,0,0,0.5);
        }

        .hero p {
            font-size: 1.3rem;
            margin-bottom: 2.5rem;
            color: #ddd;
            font-weight: 300;
        }

        .hero-buttons {
            display: flex;
            gap: 1.5rem;
        }

        /* --- STATS SECTION --- */
        .stats {
            background-color: var(--color-dark-gray);
            padding: 4rem 5%;
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            border-bottom: 1px solid rgba(255,255,255,0.05);
        }

        .stat-item {
            text-align: center;
            margin: 1rem;
        }

        .stat-number {
            font-family: var(--font-heading);
            font-size: 3rem;
            color: var(--color-gold);
            font-weight: 700;
            display: block;
        }

        .stat-label {
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            color: #888;
        }

        /* --- ABOUT SECTION --- */
        .section-pad {
            padding: 6rem 5%;
        }

        .about-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 5rem;
            align-items: center;
        }

        .about-img-wrapper {
            position: relative;
        }

        .about-img-wrapper::before {
            content: '';
            position: absolute;
            top: -20px;
            left: -20px;
            width: 100%;
            height: 100%;
            border: 2px solid var(--color-gold);
            z-index: 0;
        }

        .about-img {
            width: 100%;
            height: 500px;
            object-fit: cover;
            position: relative;
            z-index: 1;
            /* Eye-Catchy Image: Luxury Interior */
            content: url('https://images.unsplash.com/photo-1585747860715-2ba37e788b70?q=80&w=2674&auto=format&fit=crop');
            filter: brightness(0.9) contrast(1.1);
        }

        .features-list {
            list-style: none;
            margin-top: 2rem;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1.5rem;
        }

        .features-list li {
            display: flex;
            align-items: center;
            font-size: 1rem;
            color: #ccc;
        }

        .features-list i {
            color: var(--color-gold);
            margin-right: 12px;
            font-size: 1.2rem;
        }

        /* --- SERVICES --- */
        .services {
            background-color: var(--color-dark-gray);
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }

        .service-card {
            background: var(--color-black);
            padding: 3rem 2rem;
            border: 1px solid rgba(255,255,255,0.05);
            transition: var(--transition);
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .service-card::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            height: 3px;
            background: var(--color-gold);
            transform: scaleX(0);
            transition: transform 0.4s ease;
        }

        .service-card:hover::after {
            transform: scaleX(1);
        }

        .service-card:hover {
            transform: translateY(-10px);
            background: #0a0a0a;
        }

        .service-icon {
            font-size: 2.5rem;
            background: -webkit-linear-gradient(45deg, #D4AF37, #F2D06B);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 1.5rem;
        }

        .service-card h3 {
            margin-bottom: 1rem;
            font-size: 1.4rem;
        }

        .service-card p {
            color: #888;
            font-size: 0.95rem;
            margin-bottom: 1.5rem;
        }

        .price-tag {
            color: var(--color-white);
            font-weight: 600;
            display: inline-block;
            padding: 5px 15px;
            border: 1px solid rgba(255,255,255,0.2);
            border-radius: 50px;
        }

        /* --- GALLERY --- */
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
        }

        .gallery-item {
            position: relative;
            height: 350px;
            overflow: hidden;
            cursor: pointer;
        }

        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.6s ease;
        }

        .gallery-item:hover img {
            transform: scale(1.15);
        }

        .overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            background: linear-gradient(to top, rgba(0,0,0,0.8), transparent);
            padding: 20px;
            opacity: 0;
            transition: 0.4s;
        }

        .gallery-item:hover .overlay {
            opacity: 1;
        }

        /* --- TEAM --- */
        .team {
            background-color: var(--color-dark-gray);
        }

        .team-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2.5rem;
        }

        .team-card {
            background: var(--color-black);
            text-align: center;
            transition: var(--transition);
        }

        .team-card:hover {
            transform: translateY(-10px);
        }

        .team-img {
            width: 100%;
            height: 350px;
            object-fit: cover;
            filter: grayscale(100%);
            transition: var(--transition);
        }

        .team-card:hover .team-img {
            filter: grayscale(0%);
        }

        .team-info {
            padding: 1.5rem;
            border-bottom: 3px solid var(--color-gold);
        }

        /* --- PRICING --- */
        .pricing-container {
            max-width: 900px;
            margin: 0 auto;
            background: #0a0a0a;
            padding: 3rem;
            border: 1px solid #222;
        }

        .pricing-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1.2rem 0;
            border-bottom: 1px solid rgba(255,255,255,0.05);
        }

        .pricing-row:last-child {
            border-bottom: none;
        }

        .pricing-item h4 {
            font-size: 1.1rem;
            font-family: var(--font-body);
            font-weight: 500;
        }

        .pricing-item p {
            font-size: 0.8rem;
            color: #666;
        }

        .pricing-cost {
            color: var(--color-gold);
            font-weight: 600;
            font-size: 1.2rem;
            font-family: var(--font-heading);
        }

        /* --- CONTACT --- */
        .contact-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
        }

        .contact-info p {
            margin-bottom: 1.5rem;
            display: flex;
            align-items: center;
            font-size: 1.1rem;
        }

        .contact-info i {
            color: var(--color-gold);
            width: 40px;
            font-size: 1.2rem;
        }

        form input, form select, form textarea {
            width: 100%;
            padding: 18px;
            margin-bottom: 1.2rem;
            background: #0a0a0a;
            border: 1px solid #222;
            color: #fff;
            font-family: var(--font-body);
            font-size: 0.95rem;
            transition: 0.3s;
        }

        form input:focus, form select:focus, form textarea:focus {
            outline: none;
            border-color: var(--color-gold);
            background: #111;
        }

        /* --- FOOTER --- */
        footer {
            background: #000;
            padding: 4rem 5% 2rem;
            text-align: center;
            border-top: 1px solid #222;
        }

        .social-icons {
            margin-bottom: 2rem;
        }

        .social-icons a {
            color: #fff;
            font-size: 1.5rem;
            margin: 0 15px;
            transition: var(--transition);
        }

        .social-icons a:hover {
            color: var(--color-gold);
            transform: translateY(-3px);
        }

        .footer-links {
            margin-bottom: 2rem;
        }

        .footer-links a {
            color: #888;
            text-decoration: none;
            margin: 0 15px;
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .footer-links a:hover {
            color: var(--color-white);
        }

        /* --- RESPONSIVE --- */
        @media (max-width: 900px) {
            .gallery-grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 768px) {
            .nav-links {
                position: fixed;
                right: -100%;
                top: 70px;
                height: calc(100vh - 70px);
                background: var(--color-black);
                flex-direction: column;
                width: 100%;
                align-items: center;
                justify-content: center;
                transition: var(--transition);
                border-top: 1px solid #222;
            }

            .nav-links.active {
                right: 0;
            }

            .nav-links li {
                margin: 1.5rem 0;
            }

            .hamburger {
                display: block;
            }

            .hero h1 {
                font-size: 3rem;
            }

            .about-container, .contact-container {
                grid-template-columns: 1fr;
            }
            
            .about-img {
                height: 300px;
            }
            
            .pricing-container {
                padding: 1.5rem;
            }
        }

        /* --- ANIMATION UTILS --- */
        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            transition: opacity 0.8s ease-out, transform 0.8s ease-out;
        }

        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }

    </style>
</head>
<body>

    <header>
        <nav>
            <a href="#" class="logo">URBAN<span>EDGE</span></a>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#services">Services</a></li>
                <li><a href="#gallery">Portfolio</a></li>
                <li><a href="#pricing">Menu</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
            <div class="hamburger">
                <i class="fas fa-bars"></i>
            </div>
        </nav>
    </header>

    <section id="home" class="hero">
        <div class="hero-content">
            <span style="color:var(--color-gold); letter-spacing: 3px; font-size: 0.9rem; font-weight: 600;">EST. 2019</span>
            <h1>Redefine Your <br> <span class="gold-text">Signature Style.</span></h1>
            <p>Premium grooming. Expert stylists. The ultimate luxury experience.</p>
            <div class="hero-buttons">
                <a href="#contact" class="btn btn-primary">Book Appointment</a>
                <a href="#" class="btn btn-outline"><i class="fab fa-whatsapp"></i> WhatsApp</a>
            </div>
        </div>
    </section>

    <section class="stats">
        <div class="stat-item fade-in">
            <div class="stat-number">5+</div>
            <div class="stat-label">Years of Excellence</div>
        </div>
        <div class="stat-item fade-in">
            <div class="stat-number">2.5k</div>
            <div class="stat-label">Clients Served</div>
        </div>
        <div class="stat-item fade-in">
            <div class="stat-number">14</div>
            <div class="stat-label">Master Stylists</div>
        </div>
        <div class="stat-item fade-in">
            <div class="stat-number">4.9</div>
            <div class="stat-label">Star Rating</div>
        </div>
    </section>

    <section id="about" class="section-pad">
        <div class="section-title fade-in">
            <span>Our Philosophy</span>
            <h2>The Urban Edge Standard</h2>
        </div>
        <div class="about-container">
            <div class="about-text fade-in">
                <h3 class="gold-text">Where precision meets luxury.</h3>
                <p style="margin-top: 1rem; color: #aaa;">We don't just cut hair; we engineer confidence. Urban Edge was founded on the belief that a barbershop should be a sanctuary—a place where modern aesthetics merge with traditional craftsmanship.</p>
                <p style="margin-top: 1rem; color: #aaa;">Experience the difference of a salon that prioritizes your comfort, hygiene, and individual style above all else.</p>
                <ul class="features-list">
                    <li><i class="fas fa-certificate"></i> Certified Master Barbers</li>
                    <li><i class="fas fa-spray-can"></i> Premium Imported Products</li>
                    <li><i class="fas fa-couch"></i> Luxury Leather Seating</li>
                    <li><i class="fas fa-pump-soap"></i> Hospital-Grade Hygiene</li>
                </ul>
            </div>
            <div class="about-img-wrapper fade-in">
                <img class="about-img" al                   
