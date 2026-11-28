
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Govind Narayan Tripathi | AI/ML Developer</title>

    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

    <style>

        /* RESET */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background: #0b1020;
            color: #f1f5f9;
            line-height: 1.7;
        }

        /* HEADER */
        header {
            min-height: 75vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 60px 20px;

            background:
                radial-gradient(circle at top, #25205a, transparent 55%),
                #0b1020;
        }

        header h1 {
            font-size: clamp(2.5rem, 7vw, 4.5rem);
            font-weight: 800;
            letter-spacing: -2px;

            background: linear-gradient(90deg, #a78bfa, #38bdf8);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        header p {
            color: #cbd5e1;
            font-size: 1.1rem;
            margin-top: 12px;
        }

        .tag {
            display: inline-block;
            padding: 7px 18px;
            border: 1px solid #64748b;
            border-radius: 30px;
            color: #a78bfa;
            margin-bottom: 20px;
            font-size: 0.85rem;
        }

        /* HERO BUTTONS */
        .hero-buttons {
            display: flex;
            gap: 15px;
            margin-top: 30px;
            flex-wrap: wrap;
            justify-content: center;
        }

        .btn {
            display: inline-block;
            text-decoration: none;
            padding: 12px 25px;
            border-radius: 8px;
            font-weight: 600;
            transition: 0.3s;
        }

        .primary {
            color: white;
            background: linear-gradient(90deg, #7c3aed, #2563eb);
        }

        .secondary {
            color: #c4b5fd;
            border: 1px solid #8b5cf6;
        }

        .btn:hover {
            transform: translateY(-4px);
            box-shadow: 0 8px 25px #7c3aed55;
        }

        /* MAIN CONTENT */
        main {
            max-width: 1000px;
            margin: auto;
            padding: 50px 20px;
        }

        section {
            background: rgba(30, 41, 59, 0.65);
            border: 1px solid #334155;
            border-radius: 16px;
            padding: 35px;
            margin-bottom: 30px;
            transition: 0.3s;
        }

        section:hover {
            border-color: #8b5cf6;
            transform: translateY(-4px);
        }

        h2 {
            font-size: 1.7rem;
            color: #a78bfa;
            margin-bottom: 18px;
        }

        section p {
            color: #cbd5e1;
        }

        /* SKILLS */
        .skills-list {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            list-style: none;
        }

        .skills-list li {
            background: #312e81;
            color: #e0e7ff;
            border: 1px solid #6366f1;
            padding: 9px 18px;
            border-radius: 30px;
            font-size: 0.9rem;
            transition: 0.3s;
        }

        .skills-list li:hover {
            background: #7c3aed;
            transform: scale(1.05);
        }

        /* PROJECTS */
        .project-link {
            display: inline-block;
            margin-top: 12px;
            color: #38bdf8;
            text-decoration: none;
            font-weight: 600;
        }

        .project-link:hover {
            color: #a78bfa;
            text-decoration: underline;
        }

        /* RESUME SECTION */
        #resume {
            text-align: center;

            background: linear-gradient(
                135deg,
                rgba(49, 46, 129, 0.45),
                rgba(30, 41, 59, 0.8)
            );
        }

        #resume p {
            margin-bottom: 25px;
        }

        .resume-btn {
            display: inline-block;
        }

        /* FOOTER */
        footer {
            text-align: center;
            padding: 25px;
            color: #94a3b8;
            border-top: 1px solid #334155;
            font-size: 0.9rem;
        }

        /* MOBILE RESPONSIVE */
        @media (max-width: 600px) {

            header {
                min-height: 65vh;
            }

            section {
                padding: 25px 20px;
            }

            h2 {
                font-size: 1.4rem;
            }

            header p {
                font-size: 0.95rem;
            }

            .hero-buttons {
                flex-direction: column;
                width: 100%;
                max-width: 250px;
            }

            .hero-buttons .btn {
                text-align: center;
            }
        }

    </style>

</head>

<body>

    <!-- HEADER / HERO -->
    <header>

        <span class="tag">Aspiring AI/ML Developer</span>

        <h1>Govind Narayan Tripathi</h1>

        <p>Final-year BCA (AI/ML) Student · Bengaluru</p>

        <div class="hero-buttons">

            <a href="#about" class="btn primary">
                Explore My Portfolio
            </a>

            <a
                href="https://github.com/Govindtripathi14"
                target="_blank"
                rel="noopener noreferrer"
                class="btn secondary"
            >
                GitHub ↗
            </a>

        </div>

    </header>


    <!-- MAIN CONTENT -->
    <main>

        <!-- ABOUT ME -->
        <section id="about">

            <h2>About Me</h2>

            <p>
                I am a passionate BCA student specializing in
                Artificial Intelligence and Machine Learning.
                I enjoy building machine learning models and
                exploring ways to deploy them as interactive
                web applications. I am continuously learning
                and improving my technical skills.
            </p>

        </section>


        <!-- SKILLS -->
        <section id="skills">

            <h2>My Skills</h2>

            <ul class="skills-list">

                <li>Python</li>
                <li>Pandas</li>
                <li>Scikit-learn</li>
                <li>HTML</li>
                <li>CSS</li>

            </ul>

        </section>


        <!-- PROJECTS -->
        <section id="projects">

            <h2>Projects</h2>

            <p>
                I am currently working on improving my
                development skills and building projects
                in Artificial Intelligence, Machine Learning
                and Web Development.
            </p>

            <a
                href="https://github.com/Govindtripathi14"
                target="_blank"
                rel="noopener noreferrer"
                class="project-link"
            >
                View My GitHub Projects →
            </a>

        </section>


        <!-- RESUME -->
        <section id="resume">

            <h2>My Resume</h2>

            <p>
                Interested in knowing more about my education,
                technical skills and experience?
                Check out my resume below.
            </p>

            <a
                href="https://drive.google.com/file/d/1d9lC_k7ohAYesggOBDIe47rvt0agsVSS/view?usp=sharing"
                target="_blank"
                rel="noopener noreferrer"
                class="btn primary resume-btn"
            >
                View My Resume ↗
            </a>

        </section>

    </main>


    <!-- FOOTER -->
    <footer>

        © 2026 Govind Narayan Tripathi. All Rights Reserved.

    </footer>

</body>

</html>
