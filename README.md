# IT-Craft
"Innovative Tech Solutions for Everyone."
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SAMTECH INFO | IT Solutions & Data Analysis</title>
    <style>
        :root {
            --bg: #0d1117;
            --card-bg: #161b22;
            --accent: #00d4ff;
            --text: #ffffff;
            --text-dim: #8b949e;
        }

        body {
            margin: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg);
            color: var(--text);
            line-height: 1.6;
        }

        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 10%;
            border-bottom: 1px solid #30363d;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: bold;
            color: var(--accent);
            letter-spacing: 2px;
        }

        nav a {
            color: var(--text);
            text-decoration: none;
            margin-left: 25px;
            font-size: 0.9rem;
        }

        .hero {
            padding: 100px 10%;
            text-align: center;
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 20px;
        }

        .hero span {
            color: var(--accent);
        }

        .services {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            padding: 50px 10%;
        }

        .card {
            background: var(--card-bg);
            padding: 30px;
            border-radius: 10px;
            border: 1px solid #30363d;
            transition: 0.3s;
        }

        .card:hover {
            border-color: var(--accent);
            transform: translateY(-5px);
        }

        .card h3 {
            color: var(--accent);
            margin-top: 0;
        }

        .btn {
            background: var(--accent);
            color: var(--bg);
            padding: 12px 30px;
            border-radius: 5px;
            text-decoration: none;
            font-weight: bold;
            display: inline-block;
            margin-top: 20px;
        }
    </style>
</head>
<body>

<header>
    <div class="logo">SAMTECH INFO</div>
    <nav>
        <a href="#services">Services</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section class="hero">
    <h1>Your <span>Digital</span> Future, Built Today.</h1>
    <p style="color: var(--text-dim); max-width: 600px; margin: 0 auto;">
        Expert Web Development, Creative Web Design, and Advanced Data Analysis solutions tailored for your business success.
    </p>
    <a href="#contact" class="btn">Get Started</a>
</section>

<section class="services" id="services">
    <div class="card">
        <h3>Web Design</h3>
        <p>Creating stunning, user-friendly interfaces that capture your brand's essence.</p>
    </div>
    <div class="card">
        <h3>Web Development</h3>
        <p>Building scalable, high-speed web applications with modern tech stacks.</p>
    </div>
    <div class="card">
        <h3>Data Analysis</h3>
        <p>Turning complex data into clear, actionable business insights and reports.</p>
    </div>
    <div class="card">
        <h3>IT Services</h3>
        <p>Comprehensive tech support, cloud integration, and infrastructure management.</p>
    </div>
</section>

</body>
</html>
