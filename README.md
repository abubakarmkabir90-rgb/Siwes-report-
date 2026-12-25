<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SIWES Project - Student Report & Logbook</title>
    <style>
        /* Basic reset so everything lines up cleanly */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: Arial, Helvetica, sans-serif;
            line-height: 1.6;
            color: #222;
            background-color: #fff;
        }

        .container {
            width: 90%;
            max-width: 1000px;
            margin: 0 auto;
        }

        /* Header & Nav */
        .site-header {
            background: #1a2634;
            color: #fff;
            padding: 15px 0;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .nav-wrap {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .brand {
            color: #fff;
            text-decoration: none;
            font-size: 1.3rem;
            font-weight: bold;
        }

        .brand span {
            color: #38bdf8;
        }

        nav a {
            color: #e2e8f0;
            text-decoration: none;
            margin-left: 18px;
            font-size: 0.95rem;
        }

        nav a:hover {
            color: #38bdf8;
        }

        .menu-toggle {
            display: none;
            background: none;
            border: none;
            color: #fff;
            font-size: 1.5rem;
            cursor: pointer;
        }

        /* Hero Section */
        .hero {
            background: #0f172a;
            color: #fff;
            padding: 70px 0;
        }

        .tag {
            color: #38bdf8;
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 10px;
        }

        .hero h1 {
            font-size: 2rem;
            margin-bottom: 15px;
            max-width: 650px;
        }

        .subtitle {
            color: #cbd5e1;
            max-width: 580px;
            margin-bottom: 25px;
        }

        .btn {
            display: inline-block;
            background: #0284c7;
            color: #fff;
            padding: 10px 20px;
            border: none;
            border-radius: 4px;
            text-decoration: none;
            cursor: pointer;
            font-size: 0.95rem;
        }

        .btn:hover {
            background: #0369a1;
        }

        /* Sections */
        .section {
            padding: 55px 0;
        }

        .alt-bg {
            background: #f4f6f8;
        }

        .section-title {
            font-size: 1.5rem;
            margin-bottom: 10px;
            color: #1a2634;
        }

        .section-desc {
            color: #555;
            margin-bottom: 25px;
        }

        /* Grids */
        .info-grid,
        .card-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }

        .info-card,
        .project-card,
        .log-item {
            background: #fff;
            border: 1px solid #ddd;
            border-radius: 6px;
            padding: 18px;
        }

        .info-card h3,
        .project-card h3,
        .log-item h3 {
            margin-bottom: 8px;
            color: #0f172a;
        }

        /* Filter buttons & log list */
        .filter-bar {
            margin-bottom: 20px;
        }

        .filter-btn {
            background: #e2e8f0;
            border: none;
            padding: 7px 14px;
            margin-right: 8px;
            margin-bottom: 8px;
            border-radius: 4px;
            cursor: pointer;
            font-size: 0.9rem;
        }

        .filter-btn.active {
            background: #0284c7;
            color: #fff;
        }

        .log-list {
            display: grid;
            gap: 15px;
        }

        .week {
            display: inline-block;
            font-size: 0.8rem;
            font-weight: bold;
            color: #0284c7;
            margin-bottom: 4px;
        }

        .pill {
            display: inline-block;
            margin-top: 12px;
            font-size: 0.8rem;
            background: #e0f2fe;
            color: #0369a1;
            padding: 3px 10px;
            border-radius: 12px;
        }

        /* Form */
        .form-wrap {
            max-width: 600px;
        }

        form label {
            display: block;
            margin-top: 14px;
            margin-bottom: 5px;
            font-weight: bold;
            font-size: 0.9rem;
        }

        form input,
        form select,
        form textarea {
            width: 100%;
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 4px;
            font-family: inherit;
            font-size: 0.95rem;
        }

        form .btn {
            margin-top: 15px;
        }

        .form-status {
            margin-top: 12px;
            font-weight: bold;
            color: #0f766e;
        }

        /* Footer */
        .site-footer {
            background: #1a2634;
            color: #cbd5e1;
            text-align: center;
            padding: 18px 0;
            font-size: 0.9rem;
        }

        /* Mobile menu tweaks */
        @media (max-width: 700px) {
            .menu-toggle {
                display: block;
            }

            nav {
                display: none;
                flex-direction: column;
                position: absolute;
                top: 58px;
                left: 0;
                right: 0;
                background: #1a2634;
                padding: 10px 0;
            }

            nav.open {
                display: flex;
            }

            nav a {
                margin: 8px 20px;
            }
        }
    </style>
</head>
<body>

    <header class="site-header">
        <div class="container nav-wrap">
            <a href="#home" class="brand">SIWES<span>Portal</span></a>
            <button class="menu-toggle" id="menuBtn" aria-label="Toggle Menu">&#9776;</button>
            <nav id="navLinks">
                <a href="#home">Home</a>
                <a href="#about">Overview</a>
                <a href="#logbook">Weekly Log</a>
                <a href="#gallery">Projects</a>
                <a href="#contact">Feedback</a>
            </nav>
        </div>
    </header>

    <section id="home" class="hero">
        <div class="container hero-content">
            <p class="tag">Student Industrial Work Experience Scheme</p>
            <h1>Industrial Training Documentation & Web Report</h1>
            <p class="subtitle">
                A simple record of my practical training, daily tasks, and technical skills gained during my SIWES placement in Kano.
            </p>
            <a href="#logbook" class="btn">View Weekly Log</a>
        </div>
    </section>

    <section id="about" class="section">
        <div class="container">
            <h2 class="section-title">Training Overview</h2>
            <div class="info-grid">
                <div class="info-card">
                    <h3>Student Details</h3>
                    <p><strong>Institution:</strong> Northwest University, Kano</p>
                    <p><strong>Department:</strong> Computer Science</p>
                    <p><strong>Level:</strong> 300 Level (SIWES)</p>
                </div>
                <div class="info-card">
                    <h3>Placement Info</h3>
                    <p><strong>Organization:</strong> TrezTech</p>
                    <p><strong>Location:</strong> Plot 10, Gwarzo Road, Opp. BUK New Site</p>
                    <p><strong>Duration:</strong> 6 Months</p>
                </div>
                <div class="info-card">
                    <h3>Focus Areas</h3>
                    <p>Web Development (HTML, CSS, JS)</p>
                    <p>Python Scripting & Basics</p>
                    <p>Networking & System Maintenance</p>
                </div>
            </div>
        </div>
    </section>

    <section id="logbook" class="section alt-bg">
        <div class="container">
            <h2 class="section-title">Weekly Activity Log</h2>
            <p class="section-desc">Use the filter below to browse tasks logged during the training period.</p>

            <div class="filter-bar">
                <button class="filter-btn active" data-filter="all">All</button>
                <button class="filter-btn" data-filter="web">Web Dev</button>
                <button class="filter-btn" data-filter="python">Python</button>
                <button class="filter-btn" data-filter="hardware">Hardware/Net</button>
            </div>

            <div class="log-list" id="logList">
                <div class="log-item" data-category="web">
                    <span class="week">Week 1–2</span>
                    <h3>Orientation & Basic HTML/CSS</h3>
                    <p>Got introduced to the team, set up VS Code, and built simple static landing pages to practice layout and styling.</p>
                </div>
                <div class="log-item" data-category="hardware">
                    <span class="week">Week 3–4</span>
                    <h3>System Setup & Local Networking</h3>
                    <p>Assisted in crimping Ethernet cables, configuring local IP addresses, and troubleshooting basic Wi-Fi drops in the office.</p>
                </div>
                <div class="log-item" data-category="python">
                    <span class="week">Week 5–6</span>
                    <h3>Python Automation Scripts</h3>
                    <p>Wrote small Python scripts to organize CSV files and automate simple data entry checks under supervisor review.</p>
                </div>
                <div class="log-item" data-category="web">
                    <span class="week">Week 7–8</span>
                    <h3>Responsive Forms & JavaScript</h3>
                    <p>Added form validation and mobile navigation menus using vanilla JavaScript without relying on heavy libraries.</p>
                </div>
            </div>
        </div>
    </section>

    <section id="gallery" class="section">
        <div class="container">
            <h2 class="section-title">Tasks & Mini-Projects</h2>
            <div class="card-grid">
                <div class="project-card">
                    <h3>Student Attendance Form</h3>
                    <p>A clean HTML/CSS/JS form with instant validation to record daily check-ins for trainees.</p>
                    <span class="pill">Frontend</span>
                </div>
                <div class="project-card">
                    <h3>File Sorter Script</h3>
                    <p>A Python script that moves downloaded documents, images, and PDFs into separate folders automatically.</p>
                    <span class="pill">Python</span>
                </div>
                <div class="project-card">
                    <h3>Office LAN Guide</h3>
                    <p>Prepared a short troubleshooting checklist for basic router resets and printer sharing on Windows.</p>
                    <span class="pill">Networking</span>
                </div>
            </div>
        </div>
    </section>

    <section id="contact" class="section alt-bg">
        <div class="container form-wrap">
            <h2 class="section-title">Supervisor / Visitor Feedback</h2>
            <p class="section-desc">Drop a quick note or comment on the SIWES report below.</p>
            <form id="feedbackForm">
                <label for="name">Your Name</label>
                <input type="text" id="name" placeholder="e.g. Mr. Musa" required>

                <label for="role">Role</label>
                <select id="role">
                    <option value="Supervisor">Industry Supervisor</option>
                    <option value="Lecturer">School Supervisor</option>
                    <option value="Student">Fellow Student</option>
                </select>

                <label for="message">Comment</label>
                <textarea id="message" rows="4" placeholder="Write your feedback here..." required></textarea>

                <button type="submit" class="btn">Submit Note</button>
                <p id="formStatus" class="form-status"></p>
            </form>
        </div>
    </section>

    <footer class="site-footer">
        <div class="container">
            <p>&copy; 2026 SIWES Project Report — Built with HTML, CSS & JS.</p>
        </div>
    </footer>

    <script>
        // Mobile menu toggle
        const menuBtn = document.getElementById("menuBtn");
        const navLinks = document.getElementById("navLinks");

        menuBtn.addEventListener("click", () => {
            navLinks.classList.toggle("open");
        });

        // Close mobile menu when a link is clicked
        navLinks.querySelectorAll("a").forEach(link => {
            link.addEventListener("click", () => {
                navLinks.classList.remove("open");
            });
        });

        // Filter weekly log items
        const filterButtons = document.querySelectorAll(".filter-btn");
        const logItems = document.querySelectorAll(".log-item");

        filterButtons.forEach(btn => {
            btn.addEventListener("click", () => {
                // Update active button style
                filterButtons.forEach(b => b.classList.remove("active"));
                btn.classList.add("active");

                const target = btn.getAttribute("data-filter");

                logItems.forEach(item => {
                    const category = item.getAttribute("data-category");
                    if (target === "all" || category === target) {
                        item.style.display = "block";
                    } else {
                        item.style.display = "none";
                    }
                });
            });
        });

        // Handle feedback form submission locally
        const feedbackForm = document.getElementById("feedbackForm");
        const formStatus = document.getElementById("formStatus");

        feedbackForm.addEventListener("submit", (e) => {
            e.preventDefault();

            const name = document.getElementById("name").value.trim();
            const role = document.getElementById("role").value;

            if (!name) return;

            formStatus.textContent = `Thanks, ${name} (${role})! Your feedback note has been recorded.`;
            feedbackForm.reset();
        });
    </script>
</body>
</html>
