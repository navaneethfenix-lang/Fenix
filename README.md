# Fenix

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Fenix AI Learning | Navaneeth Fenix</title>
    <!-- Modern Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=Inter:wght@300;400;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --black: #000000;
            --white: #FFFFFF;
            --orange: #FF8C00;
            --red: #FF0000;
            --gray: #111111;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background-color: var(--black);
            color: var(--white);
            font-family: 'Inter', sans-serif;
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* Animated Glow Background */
        .glow {
            position: fixed;
            top: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 100%;
            height: 100%;
            background: radial-gradient(circle at 50% -10%, rgba(255, 62, 0, 0.15), transparent 70%);
            z-index: -1;
        }

        header {
            padding: 40px 10%;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-family: 'Orbitron', sans-serif;
            font-size: 1.8rem;
            font-weight: 700;
            letter-spacing: 2px;
            color: var(--white);
        }

        .logo span {
            color: var(--red);
            text-shadow: 0 0 10px var(--orange);
        }

        /* Hero Section */
        .hero {
            padding: 100px 10%;
            text-align: center;
        }

        .hero h1 {
            font-family: 'Orbitron', sans-serif;
            font-size: clamp(2.5rem, 6vw, 5rem);
            margin-bottom: 20px;
            text-transform: uppercase;
        }

        .hero h1 .highlight-orange { color: var(--orange); }
        .hero h1 .highlight-red { color: var(--red); }

        .hero p {
            font-size: 1.2rem;
            color: #aaa;
            max-width: 800px;
            margin: 0 auto 40px;
        }

        .cta-button {
            display: inline-block;
            padding: 18px 45px;
            background: linear-gradient(90deg, var(--red), var(--orange));
            color: white;
            text-decoration: none;
            font-weight: bold;
            border-radius: 5px;
            text-transform: uppercase;
            letter-spacing: 1px;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .cta-button:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(255, 62, 0, 0.4);
        }

        /* Grid Section */
        .services {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            padding: 80px 10%;
        }

        .card {
            background: var(--gray);
            padding: 40px;
            border-radius: 10px;
            border: 1px solid #222;
            transition: 0.3s;
        }

        .card:hover {
            border-color: var(--red);
        }

        .card h3 {
            color: var(--orange);
            font-family: 'Orbitron', sans-serif;
            margin-bottom: 15px;
        }

        /* Contact Section */
        .contact-section {
            padding: 100px 10%;
            background: #050505;
        }

        .contact-section h2 {
            text-align: center;
            font-family: 'Orbitron', sans-serif;
            font-size: 2.5rem;
            margin-bottom: 50px;
        }

        .contact-form {
            max-width: 600px;
            margin: 0 auto;
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        .contact-form input, .contact-form textarea {
            width: 100%;
            padding: 15px;
            background: #111;
            border: 1px solid #333;
            color: white;
            border-radius: 4px;
            font-size: 1rem;
        }

        .contact-form input:focus {
            border-color: var(--orange);
            outline: none;
        }

        .submit-btn {
            background: var(--white);
            color: var(--black);
            padding: 15px;
            border: none;
            font-weight: bold;
            text-transform: uppercase;
            cursor: pointer;
            transition: 0.3s;
        }

        .submit-btn:hover {
            background: var(--red);
            color: white;
        }

        /* Footer */
        footer {
            padding: 60px 10%;
            border-top: 1px solid #222;
            text-align: center;
        }

        .owner-credit {
            font-family: 'Orbitron', sans-serif;
            font-size: 1.2rem;
            letter-spacing: 3px;
            color: var(--white);
            margin-bottom: 10px;
        }

        .owner-credit span {
            color: var(--orange);
        }

        .copyright {
            color: #555;
            font-size: 0.8rem;
        }

        @media (max-width: 768px) {
            header { text-align: center; justify-content: center; }
        }
    </style>
</head>
<body>

    <div class="glow"></div>

    <header>
        <div class="logo">FENIX<span>AI</span></div>
    </header>

    <section class="hero">
        <h1>Rising with <span class="highlight-orange">Generative</span> <span class="highlight-red">AI</span></h1>
        <p>The premier learning hub for next-generation intelligence. From prompt engineering to neural architecture, Fenix AI Learning is your gateway to the future.</p>
        <a href="#conduct" class="cta-button">Begin Your Journey</a>
    </section>

    <section class="services">
        <div class="card">
            <h3>AI Fundamentals</h3>
            <p>Master the core principles of Large Language Models and how they are reshaping the global industry.</p>
        </div>
        <div class="card">
            <h3>Creative Synthesis</h3>
            <p>Learn to leverage Generative AI for art, code, and high-level strategy execution.</p>
        </div>
        <div class="card">
            <h3>Neural Ethics</h3>
            <p>Conducting AI research with a focus on safety, ethics, and long-term human-AI harmony.</p>
        </div>
    </section>

    <section class="contact-section" id="conduct">
        <h2>System <span style="color:var(--red)">Conduct</span></h2>
        
        <!-- EMAIL SYSTEM -->
        <!-- Replace 'your-email@example.com' with your real email -->
        <form action="https://formsubmit.co/your-email@example.com" method="POST" class="contact-form">
            <input type="text" name="name" placeholder="Your Name" required>
            <input type="email" name="email" placeholder="Your Official Email" required>
            <textarea name="message" rows="5" placeholder="Inquiry regarding AI Learning or Conduct..." required></textarea>
            
            <!-- Honeypot anti-spam -->
            <input type="hidden" name="_captcha" value="false">
            
            <button type="submit" class="submit-btn">Transmit Message</button>
        </form>
    </section>

    <footer>
        <div class="owner-credit">
            OWNER: <span>NAVANEETH FENIX</span>
        </div>
        <div class="copyright">
            &copy; 2024 FENIX AI LEARNING. ALL SYSTEMS OPERATIONAL.
        </div>
    </footer>

</body>
</html>
