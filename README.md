# Urban-edge-salon
 <!DOCTYPE html>  <html lang="en">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Urban Edge Salon | Redefine Your Style</title>  <link rel="preconnect" href="https://fonts.googleapis.com">  
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>  
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">  

<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">  

<style>  
    /* --- CSS VARIABLES & RESET --- */  
    :root {  
        --color-gold: #D4AF37;  
        --color-gold-hover: #b59226;  
        --color-black: #000000;  
        --color-dark-gray: #121212;  
        --color-white: #FFFFFF;  
        --color-light-gray: #f4f4f4;  
        --font-heading: 'Playfair Display', serif;  
        --font-body: 'Poppins', sans-serif;  
        --transition: all 0.3s ease-in-out;  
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
    }  

    h2 {  
        font-size: 2.5rem;  
        margin-bottom: 1rem;  
        text-align: center;  
    }  

    .gold-text {  
        color: var(--color-gold);  
    }  

    .section-title {  
        text-align: center;  
        margin-bottom: 3rem;  
    }  

    .section-title span {  
        display: block;  
        font-size: 1rem;  
        font-family: var(--font-body);  
        color: var(--color-gold);  
        letter-spacing: 2px;  
        text-transform: uppercase;  
        margin-bottom: 0.5rem;  
    }  

    /* --- BUTTONS --- */  
    .btn {  
        display: inline-block;  
        padding: 12px 30px;  
        font-size: 0.9rem;  
        font-weight: 500;  
        text-transform: uppercase;  
        letter-spacing: 1px;  
        text-decoration: none;  
        transition: var(--transition);  
        border: 1px solid var(--color-gold);  
        cursor: pointer;  
    }  

    .btn-primary {  
        background-color: var(--color-gold);  
        color: var(--color-black);  
    }  

    .btn-primary:hover {  
        background-color: var(--color-white);  
        border-color: var(--color-white);  
    }  

    .btn-outline {  
        background-color: transparent;  
        color: var(--color-gold);  
    }  

    .btn-outline:hover {  
        background-color: var(--color-gold);  
        color: var(--color-black);  
    }  

    /* --- HEADER & NAV --- */  
    header {  
        position: fixed;  
        top: 0;  
        width: 100%;  
        background: rgba(0, 0, 0, 0.9);  
        backdrop-filter: blur(10px);  
        z-index: 1000;  
        padding: 1rem 5%;  
        border-bottom: 1px solid rgba(212, 175, 55, 0.2);  
    }  

    nav {  
        display: flex;  
        justify-content: space-between;  
        align-items: center;  
    }  

    .logo {  
        font-family: var(--font-heading);  
        font-size: 1.5rem;  
        font-weight: 700;  
        color: var(--color-white);  
        text-decoration: none;  
    }  

    .logo span {  
        color: var(--color-gold);  
    }  

    .nav-links {  
        display: flex;  
        list-style: none;  
    }  

    .nav-links li {  
        margin-left: 2rem;  
    }  

    .nav-links a {  
        color: var(--color-white);  
        text-decoration: none;  
        font-size: 0.9rem;  
        text-transform: uppercase;  
        transition: var(--transition);  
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
        background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.8)), url('https://images.unsplash.com/photo-1585747860715-2ba37e788b70?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=80');  
        background-size: cover;  
        background-position: center;  
        display: flex;  
        align-items: center;  
        justify-content: center;  
        text-align: center;  
        padding: 0 1rem;  
    }  

    .hero-content {  
        max-width: 800px;  
        animation: fadeIn Up 1s ease-out;  
    }  

    .hero h1 {  
        font-size: 4rem;  
        margin-bottom: 1rem;  
        line-height: 1.1;  
    }  

    .hero p {  
        font-size: 1.2rem;  
        margin-bottom: 2rem;  
        color: #ddd;  
    }  

    .hero-buttons {  
        display: flex;  
        gap: 1rem;  
        justify-content: center;  
    }  

    /* --- STATS SECTION --- */  
    .stats {  
        background-color: var(--color-dark-gray);  
        padding: 3rem 5%;  
        display: flex;  
        justify-content: space-around;  
        flex-wrap: wrap;  
        border-bottom: 1px solid rgba(255,255,255,0.1);  
    }  

    .stat-item {  
        text-align: center;  
        margin: 1rem;  
    }  

    .stat-number {  
        font-family: var(--font-heading);  
        font-size: 2.5rem;  
        color: var(--color-gold);  
    }  

    .stat-label {  
        font-size: 0.9rem;  
        text-transform: uppercase;  
        letter-spacing: 1px;  
    }  

    /* --- ABOUT SECTION --- */  
    .section-pad {  
        padding: 5rem 5%;  
    }  

    .about-container {  
        display: grid;  
        grid-template-columns: 1fr 1fr;  
        gap: 4rem;  
        align-items: center;  
    }  

    .about-img {  
        width: 100%;  
        height: 400px;  
        object-fit: cover;  
        border-radius: 4px;  
        border: 1px solid var(--color-gold);  
    }  

    .features-list {  
        list-style: none;  
        margin-top: 2rem;  
        display: grid;  
        grid-template-columns: 1fr 1fr;  
        gap: 1rem;  
    }  

    .features-list li {  
        display: flex;  
        align-items: center;  
        font-size: 0.9rem;  
    }  

    .features-list i {  
        color: var(--color-gold);  
        margin-right: 10px;  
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
        padding: 2rem;  
        border: 1px solid rgba(255,255,255,0.05);  
        transition: var(--transition);  
        text-align: center;  
    }  

    .service-card:hover {  
        border-color: var(--color-gold);  
        transform: translateY(-5px);  
    }  

    .service-icon {  
        font-size: 2rem;  
        color: var(--color-gold);  
        margin-bottom: 1.5rem;  
    }  

    .service-card h3 {  
        margin-bottom: 1rem;  
        font-size: 1.2rem;  
    }  

    .price-tag {  
        color: var(--color-gold);  
        font-weight: 600;  
        margin-top: 1rem;  
        display: block;  
    }  

    /* --- GALLERY --- */  
    .gallery-grid {  
        display: grid;  
        grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));  
        gap: 10px;  
    }  

    .gallery-item {  
        position: relative;  
        height: 300px;  
        overflow: hidden;  
    }  

    .gallery-item img {  
        width: 100%;  
        height: 100%;  
        object-fit: cover;  
        transition: var(--transition);  
    }  

    .gallery-item:hover img {  
        transform: scale(1.1);  
        opacity: 0.7;  
    }  

    /* --- TEAM --- */  
    .team {  
        background-color: var(--color-dark-gray);  
    }  

    .team-grid {  
        display: grid;  
        grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));  
        gap: 2rem;  
    }  

    .team-card {  
        background: var(--color-black);  
        overflow: hidden;  
        text-align: center;  
        padding-bottom: 2rem;  
    }  

    .team-img {  
        width: 100%;  
        height: 300px;  
        object-fit: cover;  
        filter: grayscale(100%);  
        transition: var(--transition);  
    }  

    .team-card:hover .team-img {  
        filter: grayscale(0%);  
    }  

    .team-info {  
        padding: 1.5rem 1rem 0;  
    }  

    .team-role {  
        color: var(--color-gold);  
        font-size: 0.85rem;  
        text-transform: uppercase;  
    }  

    /* --- PRICING --- */  
    .pricing-container {  
        max-width: 800px;  
        margin: 0 auto;  
    }  

    .pricing-row {  
        display: flex;  
        justify-content: space-between;  
        padding: 1rem 0;  
        border-bottom: 1px solid rgba(255,255,255,0.1);  
    }  

    .pricing-item h4 {  
        font-size: 1.1rem;  
        font-family: var(--font-body);  
        font-weight: 500;  
    }  

    .pricing-cost {  
        color: var(--color-gold);  
        font-weight: 600;  
    }  

    /* --- TESTIMONIALS --- */  
    .testimonials {  
        background-color: var(--color-dark-gray);  
        text-align: center;  
    }  

    .review-card {  
        background: var(--color-black);  
        padding: 2rem;  
        max-width: 600px;  
        margin: 0 auto 2rem;  
        border-left: 3px solid var(--color-gold);  
    }  

    .stars {  
        color: var(--color-gold);  
        margin-bottom: 1rem;  
    }  

    .review-text {  
        font-style: italic;  
        margin-bottom: 1rem;  
    }  

    /* --- CONTACT --- */  
    .contact-container {  
        display: grid;  
        grid-template-columns: 1fr 1fr;  
        gap: 4rem;  
    }  

    .contact-info p {  
        margin-bottom: 1rem;  
        display: flex;  
        align-items: center;  
    }  

    .contact-info i {  
        color: var(--color-gold);  
        width: 30px;  
    }  

    form input, form select, form textarea {  
        width: 100%;  
        padding: 15px;  
        margin-bottom: 1rem;  
        background: transparent;  
        border: 1px solid #333;  
        color: #fff;  
        font-family: var(--font-body);  
    }  

    form input:focus, form select:focus, form textarea:focus {  
        outline: none;  
        border-color: var(--color-gold);  
    }  

    .hours-table {  
        width: 100%;  
        margin-top: 2rem;  
        border-collapse: collapse;  
    }  
    .hours-table td {  
        padding: 0.5rem 0;  
        border-bottom: 1px solid #222;  
    }  

    /* --- FOOTER --- */  
    footer {  
        background: #000;  
        padding: 3rem 5%;  
        text-align: center;  
        border-top: 1px solid #222;  
    }  

    .social-icons {  
        margin-bottom: 1.5rem;  
    }  

    .social-icons a {  
        color: #fff;  
        font-size: 1.2rem;  
        margin: 0 10px;  
        transition: var(--transition);  
    }  

    .social-icons a:hover {  
        color: var(--color-gold);  
    }  

    .footer-links {  
        margin-bottom: 1.5rem;  
    }  

    .footer-links a {  
        color: #888;  
        text-decoration: none;  
        margin: 0 10px;  
        font-size: 0.9rem;  
    }  

    /* --- RESPONSIVE --- */  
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
            font-size: 2.5rem;  
        }  

        .about-container, .contact-container {  
            grid-template-columns: 1fr;  
        }  

        .features-list {  
            grid-template-columns: 1fr;  
        }  
    }  

    /* --- ANIMATION UTILS --- */  
    .fade-in {  
        opacity: 0;  
        transform: translateY(20px);  
        transition: opacity 0.6s ease-out, transform 0.6s ease-out;  
    }  

    .fade-in.visible {  
        opacity: 1;  
        transform: translateY(0);  
    }  

</style>

</head>  
<body>  <header>  
    <nav>  
        <a href="#" class="logo">URBAN<span>EDGE</span></a>  
        <ul class="nav-links">  
            <li><a href="#home">Home</a></li>  
            <li><a href="#about">About</a></li>  
            <li><a href="#services">Services</a></li>  
            <li><a href="#gallery">Gallery</a></li>  
            <li><a href="#pricing">Pricing</a></li>  
            <li><a href="#contact">Contact</a></li>  
        </ul>  
        <div class="hamburger">  
            <i class="fas fa-bars"></i>  
        </div>  
    </nav>  
</header>  

<section id="home" class="hero">  
    <div class="hero-content">  
        <h1>Redefine Your <span class="gold-text">Style.</span></h1>  
        <p>Premium grooming, expert stylists & a luxury experience.</p>  
        <div class="hero-buttons">  
            <a href="#contact" class="btn btn-primary">Book Now</a>  
            <a href="#" class="btn btn-outline"><i class="fab fa-whatsapp"></i> WhatsApp</a>  
        </div>  
    </div>  
</section>  

<section class="stats">  
    <div class="stat-item fade-in">  
        <div class="stat-number">5+</div>  
        <div class="stat-label">Years Experience</div>  
    </div>  
    <div class="stat-item fade-in">  
        <div class="stat-number">1k+</div>  
        <div class="stat-label">Happy Clients</div>  
    </div>  
    <div class="stat-item fade-in">  
        <div class="stat-number">100%</div>  
        <div class="stat-label">Premium Products</div>  
    </div>  
</section>  

<section id="about" class="section-pad">  
    <div class="section-title fade-in">  
        <span>Our Story</span>  
        <h2>The Urban Edge Experience</h2>  
    </div>  
    <div class="about-container">  
        <div class="about-text fade-in">  
            <h3 class="gold-text">Delivering confidence through style.</h3>  
            <p style="margin-top: 1rem;">At Urban Edge, we believe grooming is not just about looking good—it's about feeling empowered. We combine traditional barbering techniques with modern style aesthetics in a hygienic, luxurious environment.</p>  
            <ul class="features-list">  
                <li><i class="fas fa-check-circle"></i> Certified Professionals</li>  
                <li><i class="fas fa-check-circle"></i> Top-tier Hygiene</li>  
                <li><i class="fas fa-check-circle"></i> Luxury Ambiance</li>  
                <li><i class="fas fa-check-circle"></i> Modern Equipment</li>  
            </ul>  
        </div>  
        <div class="about-image fade-in">  
            <img src="https://images.unsplash.com/photo-1503951914875-befbb7135952?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Salon Interior" class="about-img">  
        </div>  
    </div>  
</section>  

<section id="services" class="section-pad services">  
    <div class="section-title fade-in">  
        <span>What We Do</span>  
        <h2>Exclusive Services</h2>  
    </div>  
    <div class="services-grid">  
        <div class="service-card fade-in">  
            <i class="fas fa-cut service-icon"></i>  
            <h3>Precision Haircuts</h3>  
            <p>Tailored cuts for men and women matching face shape and trends.</p>  
            <span class="price-tag">Starting ₹249</span>  
        </div>  
        <div class="service-card fade-in">  
            <i class="fas fa-user-tie service-icon"></i>  
            <h3>Beard Grooming</h3>  
            <p>Sculpting, trimming, and styling for the perfect beard look.</p>  
            <span class="price-tag">Starting ₹149</span>  
        </div>  
        <div class="service-card fade-in">  
            <i class="fas fa-paint-brush service-icon"></i>  
            <h3>Hair Coloring</h3>  
            <p>Global colour, highlights, and touch-ups using ammonia-free products.</p>  
            <span class="price-tag">Starting ₹799</span>  
        </div>  
        <div class="service-card fade-in">  
            <i class="fas fa-spa service-icon"></i>  
            <h3>Facial & Spa</h3>  
            <p>Rejuvenating facials and relaxing hair spa treatments.</p>  
            <span class="price-tag">Starting ₹499</span>  
        </div>  
    </div>  
</section>  

<section id="gallery" class="section-pad">  
    <div class="section-title fade-in">  
        <span>Portfolio</span>  
        <h2>Visual Transformations</h2>  
    </div>  
    <div class="gallery-grid">  
        <div class="gallery-item fade-in"><img src="https://images.unsplash.com/photo-1621605815971-fbc98d665033?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Haircut"></div>  
        <div class="gallery-item fade-in"><img src="https://images.unsplash.com/photo-1599351431202-1e0f0137899a?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Beard Trim"></div>  
        <div class="gallery-item fade-in"><img src="https://images.unsplash.com/photo-1560066984-138dadb4c035?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Salon Tools"></div>  
        <div class="gallery-item fade-in"><img src="https://images.unsplash.com/photo-1562322140-8baeececf3df?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Styling"></div>  
    </div>  
</section>  

<section class="section-pad team">  
    <div class="section-title fade-in">  
        <span>The Experts</span>  
        <h2>Meet The Team</h2>  
    </div>  
    <div class="team-grid">  
        <div class="team-card fade-in">  
            <img src="https://images.unsplash.com/photo-1580618672591-eb180b1a973f?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Stylist" class="team-img">  
            <div class="team-info">  
                <h4>Aryan Sharma</h4>  
                <span class="team-role">Senior Stylist</span>  
            </div>  
        </div>  
        <div class="team-card fade-in">  
            <img src="https://images.unsplash.com/photo-1595152452543-e5cca283f588?ixlib=rb-4.0.3&auto=fo ab isko website kaise bana sakte hai
