<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ENGWAU FIDEL</title>
    <style>
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            line-height: 1.6;
            color: #333;
            background-color: #f9f9f9;
            scroll-behavior: smooth;
        }

        nav {
            background: #1a252f;
            color: #fff;
            padding: 1rem;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        nav ul {
            display: flex;
            justify-content: center;
            list-style: none;
        }

        nav ul li {
            margin: 0 20px;
        }

        nav ul li a {
            color: #ecf0f1;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav ul li a:hover {
            color: #3498db;
        }

        /* Sections */
        section {
            padding: 100px 20px;
            max-width: 900px;
            margin: auto;
            text-align: center;
        }

        .hero {
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            background: linear-gradient(rgba(255,255,255,0.8), rgba(255,255,255,0.8)), 
                        url('https://images.unsplash.com/photo-1497215728101-856f4ea42174?auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
        }

        .profile-img {
            border-radius: 50%;
            width: 160px;
            height: 160px;
            object-fit: cover;
            margin-bottom: 20px;
            border: 4px solid #3498db;
            box-shadow: 0 4px 10px rgba(0,0,0,0.2);
        }

        h1 { font-size: 2.5rem; margin-bottom: 10px; }
        h2 { margin-bottom: 30px; color: #2c3e50; border-bottom: 2px solid #3498db; display: inline-block; padding-bottom: 5px; }

        .project-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 25px;
            margin-top: 20px;
        }

        .project-card {
            background: #fff;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
            transition: transform 0.3s;
        }

        .project-card:hover {
            transform: translateY(-5px);
        }

        .contact-links a {
            display: inline-block;
            margin: 10px;
            padding: 10px 20px;
            background: #3498db;
            color: white;
            text-decoration: none;
            border-radius: 5px;
            transition: background 0.3s;
        }

        .contact-links a:hover {
            background: #2980b9;
        }

        footer {
            text-align: center;
            padding: 20px;
            background: #1a252f;
            color: white;
            font-size: 0.9rem;
        }
    </style>
</head>
<body>

    <nav>
        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#projects">Projects</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>

    <section id="home" class="hero">
        <img src="C:\Users\FYDO\Desktop\pictures\WhatsApp Image 2025-12-14 at 15.00.47_84774986.jpg" alt="My Profile Picture" class="profile-img">
        <h1>Engwau Fidel</h1>
        <p>Aspiring Developer | Cyber security analyst | Tech Enthusiast</p>
    </section>

    <section id="about">
        <h2>About Me</h2>
        <p>
            Hello! I am a student pursuing my degree in information technology at Uganda Christian University. 
            I love turning complex problems into simple, beautiful, and intuitive designs. 
            My academic journey has provided me with a strong foundation in cyber security and web development.
        </p>
        <p style="margin-top: 15px;">
            In my free time, I enjoy exploring new web technologies, contributing to open-source projects, 
            and athletics.
        </p>
    </section>

    <section id="projects">
        <h2>My Projects</h2>
        <div class="project-grid">
            <div class="project-card">
                <h3>Task Manager App</h3>
                <p>A web application built with JavaScript that helps users organize their daily chores with local storage persistence.</p>
            </div>
            <div class="project-card">
                <h3>Weather Dashboard</h3>
                <p>A coursework project that fetches real-time data from a Weather API to display forecasts based on user location.</p>
            </div>
        </div>
    </section>

    <section id="contact">
        <h2>Connect With Me</h2>
        <p>I'm always open to discussing new projects or creative ideas.</p>
        <div class="contact-links">
            <a href="mailto:your.casiefidel@gmai.com">Email Me</a>
            <a href="https://github.com/FidelEngwau" target="_blank">GitHub</a>
            <a href="https://linkedin.com/in/Engwau Fidel" target="_blank">LinkedIn</a>
        </div>
    </section>

    <footer>
        &copy; 2026 Engwau Fidel. Built with passion.
    </footer>

    <script>
        // Smooth scrolling for navigation links
        document.querySelectorAll('nav a').forEach(link => {
            link.addEventListener('click', function(e) {
                e.preventDefault();
                const targetId = this.getAttribute('href');
                const targetSection = document.querySelector(targetId);
                
                window.scrollTo({
                    top: targetSection.offsetTop - 60,
                    behavior: 'smooth'
                });
            });
        });

        // Simple console greeting
        console.log("Welcome to my portfolio! Nice to meet you.");
    </script>

</body>
</html>
