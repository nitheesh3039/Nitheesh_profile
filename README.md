
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Personal Profile | Nitheesh B.</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: #f4f6f9;
            color: #222;
            line-height: 1.6;
        }

        header {
            background: #172554;
            color: white;
            text-align: center;
            padding: 55px 20px;
        }

        header h1 {
            font-size: 36px;
            margin-bottom: 10px;
        }

        header p {
            font-size: 17px;
            color: #cbd5e1;
        }

        nav {
            background: #1e293b;
            text-align: center;
            padding: 15px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 0 15px;
            font-size: 15px;
        }

        nav a:hover {
            color: #60a5fa;
        }

        .container {
            max-width: 900px;
            margin: 30px auto;
            padding: 0 20px;
        }

        section {
            background: white;
            padding: 25px;
            margin-bottom: 22px;
            border-radius: 10px;
            box-shadow: 0 3px 12px rgba(0,0,0,0.06);
        }

        h2 {
            color: #172554;
            margin-bottom: 15px;
            border-bottom: 2px solid #dbeafe;
            padding-bottom: 8px;
        }

        .skills span {
            display: inline-block;
            background: #dbeafe;
            color: #1e40af;
            padding: 8px 16px;
            margin: 6px;
            border-radius: 5px;
        }

        footer {
            background: #172554;
            color: white;
            text-align: center;
            padding: 20px;
            margin-top: 30px;
        }

        @media (max-width: 600px) {
            header h1 {
                font-size: 28px;
            }

            nav a {
                margin: 0 7px;
                font-size: 13px;
            }
        }
    </style>
</head>

<body>

    <header>
        <h1>Nitheesh B.</h1>
        <p>Computer Science Engineering Student</p>
        <p>Madras Institute of Technology</p>
    </header>

    <nav>
        <a href="#about">About</a>
        <a href="#education">Education</a>
        <a href="#skills">Skills</a>
        <a href="#interests">Interests</a>
        <a href="#contact">Contact</a>
    </nav>

    <div class="container">

        <section id="about">
            <h2>About Me</h2>
            <p>
                Hello! My name is Nitheesh B. I am a second-year
                Computer Science Engineering student at Madras
                Institute of Technology.
            </p>
            <p>
                I am passionate about programming, technology,
                and web development. I enjoy learning new concepts,
                exploring different technologies, and improving
                my technical skills.
            </p>
        </section>

        <section id="education">
            <h2>Education</h2>
            <h3>Madras Institute of Technology</h3>
            <p>B.E. Computer Science and Engineering</p>
            <p>Currently pursuing Second Year</p>
        </section>

        <section id="skills">
            <h2>Technical Skills</h2>
            <div class="skills">
                <span>HTML</span>
                <span>C++</span>
                <span>Java</span>
            </div>
        </section>

        <section id="interests">
            <h2>Areas of Interest</h2>
            <ul>
                <li>Web Development</li>
                <li>Programming</li>
                <li>Software Development</li>
                <li>Learning New Technologies</li>
            </ul>
        </section>

        <section id="contact">
            <h2>Contact & Social Profile</h2>
            <p>
                GitHub:
                <a href="https://github.com/nitheesh3039"
                   target="_blank">
                   github.com/nitheesh3039
                </a>
            </p>
        </section>

    </div>

    <footer>
        <p>&copy; 2026 Nitheesh B. All Rights Reserved.</p>
    </footer>

</body>
</html>
