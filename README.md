!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vaishnavi Likhitkar | Portfolio</title>
    <style>
        /* Basic Reset & Typography */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        body {
            background-color: #f4f7f6;
            color: #333;
            line-height: 1.6;
        }
        a {
            text-decoration: none;
            color: #0066cc;
        }

        /* Header & Navigation */
        header {
            background-color: #1e293b;
            color: #fff;
            padding: 1rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
        }
        header h1 {
            font-size: 1.4rem;
        }
        nav a {
            color: #cbd5e1;
            margin-left: 1.5rem;
            font-weight: 500;
        }
        nav a:hover {
            color: #fff;
        }

        /* Hero Section */
        .hero {
            background-color: #0f172a;
            color: #fff;
            text-align: center;
            padding: 4rem 1rem;
        }
        .hero h2 {
            font-size: 2.5rem;
            margin-bottom: 0.5rem;
        }
        .hero p {
            font-size: 1.1rem;
            color: #94a3b8;
            max-width: 600px;
            margin: 0 auto 1.5rem;
        }
        .btn {
            display: inline-block;
            background-color: #3b82f6;
            color: #fff;
            padding: 0.7rem 1.5rem;
            border-radius: 5px;
            font-weight: bold;
        }
        .btn:hover {
            background-color: #2563eb;
        }

        /* Main Container */
        .container {
            max-width: 1000px;
            margin: 2rem auto;
            padding: 0 1.5rem;
        }
        section {
            margin-bottom: 3rem;
        }
        h3 {
            font-size: 1.8rem;
            margin-bottom: 1rem;
            color: #1e293b;
            border-bottom: 2px solid #3b82f6;
            display: inline-block;
            padding-bottom: 0.2rem;
        }

        /* Skills Grid */
        .skills-list {
            display: flex;
            flex-wrap: wrap;
            gap: 0.8rem;
        }
        .skill-tag {
            background-color: #e2e8f0;
            color: #1e293b;
            padding: 0.5rem 1.2rem;
            border-radius: 20px;
            font-weight: 600;
            font-size: 0.95rem;
        }

        /* Projects Grid */
        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 1.5rem;
        }
        .project-card {
            background: #fff;
            padding: 1.5rem;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        .project-card h4 {
            font-size: 1.25rem;
            margin-bottom: 0.5rem;
            color: #0f172a;
        }
        .project-card p {
            font-size: 0.95rem;
            color: #555;
            margin-bottom: 1rem;
        }

        /* Contact Box */
        .contact-info {
            background: #fff;
            padding: 1.5rem;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
        }
        .contact-info p {
            margin-bottom: 0.5rem;
        }

        /* Footer */
        footer {
            background-color: #1e293b;
            color: #cbd5e1;
            text-align: center;
            padding: 1.5rem;
            margin-top: 2rem;
        }
    </style>
</head>
<body>

    <!-- Navigation -->
    <header>
        <h1>Vaishnavi Likhitkar</h1>
        <nav>
            <a href="#about">About</a>
            <a href="#skills">Skills</a>
            <a href="#projects">Projects</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <!-- Hero Section -->
    <div class="hero">
        <h2>Hi, I'm Vaishnavi Likhitkar</h2>
        <p>B.Tech Computer Science Engineering Student | Learning C++ & HTML</p>
        <a href="#contact" class="btn">Get In Touch</a>
    </div>

    <div class="container">
        <!-- About Section -->
        <section id="about">
            <h3>About Me</h3>
            <p>Hello! I am Vaishnavi Likhitkar, an undergraduate student pursuing a B.Tech in Computer Science Engineering. I am currently building my foundation in programming with C++ and learning web development using HTML. I enjoy solving logical problems and creating clean web pages.</p>
        </section>

        <!-- Skills Section -->
        <section id="skills">
            <h3>Skills I'm Learning</h3>
            <div class="skills-list">
                <span class="skill-tag">C++</span>
                <span class="skill-tag">HTML</span>
                <span class="skill-tag">Object-Oriented Programming</span>
                <span class="skill-tag">Git & GitHub</span>
            </div>
        </section>

        <!-- Projects Section -->
        <section id="projects">
            <h3>Practice Projects</h3>
            <div class="projects-grid">
                <!-- Project 1 -->
                <div class="project-card">
                    <h4>Personal Portfolio Website</h4>
                    <p>My first responsive portfolio webpage built using HTML and CSS, hosted on GitHub Pages.</p>
                    <a href="https://github.com" target="_blank">View on GitHub &rarr;</a>
                </div>
                <!-- Project 2 -->
                <div class="project-card">
                    <h4>C++ Practice Programs</h4>
                    <p>A collection of C++ programs covering functions, classes, and object-oriented programming concepts.</p>
                    <a href="https://github.com" target="_blank">View on GitHub &rarr;</a>
                </div>
            </div>
        </section>

        <!-- Contact Section -->
        <section id="contact">
            <h3>Contact</h3>
            <div class="contact-info">
                <p>Feel free to reach out to me via email for learning collaborations or project feedback:</p>
                <p><strong>Email:</strong> <a href="mailto:vaishnavilikhitkar42@gmail.com">vaishnavilikhitkar42@gmail.com</a></p>
            </div>
        </section>
    </div>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 Vaishnavi Likhitkar. Hosted on GitHub Pages.</p>
    </footer>

</body>
</html>
