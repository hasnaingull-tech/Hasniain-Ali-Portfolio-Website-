<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hasnain Ali - SEO & Digital Marketing Specialist</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&family=Open+Sans:wght@400;500;600&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* Reset and Base Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        /* Color Themes */
        :root {
            --primary-color: #2563eb;
            --secondary-color: #1e40af;
            --accent-color: #3b82f6;
            --text-dark: #1f2937;
            --text-light: #6b7280;
            --light-bg: #f3f4f6;
            --white: #ffffff;
            --shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            --transition: all 0.3s ease;
        }

        /* Blue Theme (Default) */
        .theme-blue {
            --primary-color: #2563eb;
            --secondary-color: #1e40af;
            --accent-color: #3b82f6;
        }

        /* Green Theme */
        .theme-green {
            --primary-color: #10b981;
            --secondary-color: #059669;
            --accent-color: #34d399;
        }

        /* Purple Theme */
        .theme-purple {
            --primary-color: #8b5cf6;
            --secondary-color: #7c3aed;
            --accent-color: #a78bfa;
        }

        /* Red Theme */
        .theme-red {
            --primary-color: #ef4444;
            --secondary-color: #dc2626;
            --accent-color: #f87171;
        }

        /* Teal Theme */
        .theme-teal {
            --primary-color: #0d9488;
            --secondary-color: #0f766e;
            --accent-color: #2dd4bf;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Open Sans', sans-serif;
            line-height: 1.6;
            color: var(--text-dark);
            background-color: var(--white);
            transition: var(--transition);
        }

        h1, h2, h3, h4 {
            font-family: 'Poppins', sans-serif;
            font-weight: 600;
            line-height: 1.3;
            margin-bottom: 1rem;
        }

        h1 {
            font-size: 3rem;
        }

        h2 {
            font-size: 2.5rem;
            position: relative;
            display: inline-block;
            margin-bottom: 2.5rem;
        }

        h2:after {
            content: '';
            position: absolute;
            left: 0;
            bottom: -10px;
            width: 60px;
            height: 4px;
            background-color: var(--primary-color);
            transition: var(--transition);
        }

        h3 {
            font-size: 1.5rem;
        }

        p {
            margin-bottom: 1rem;
            color: var(--text-light);
        }

        section {
            padding: 5rem 1rem;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 1.5rem;
        }

        .btn {
            display: inline-block;
            background-color: var(--primary-color);
            color: var(--white);
            padding: 0.8rem 1.8rem;
            border-radius: 4px;
            text-decoration: none;
            font-weight: 500;
            border: none;
            cursor: pointer;
            transition: var(--transition);
            font-family: 'Poppins', sans-serif;
        }

        .btn:hover {
            background-color: var(--secondary-color);
            transform: translateY(-3px);
            box-shadow: var(--shadow);
        }

        .section-title-center {
            text-align: center;
        }

        .section-title-center h2:after {
            left: 50%;
            transform: translateX(-50%);
        }

        /* Theme Switcher */
        .theme-switcher {
            position: fixed;
            top: 100px;
            right: 20px;
            z-index: 1000;
            background: var(--white);
            border-radius: 50px;
            padding: 10px;
            box-shadow: var(--shadow);
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 10px;
        }

        .theme-btn {
            width: 30px;
            height: 30px;
            border-radius: 50%;
            border: 2px solid transparent;
            cursor: pointer;
            transition: var(--transition);
        }

        .theme-btn:hover {
            transform: scale(1.1);
            border-color: var(--text-dark);
        }

        .theme-btn.active {
            border-color: var(--text-dark);
            transform: scale(1.1);
        }

        .theme-btn.blue {
            background: linear-gradient(45deg, #2563eb, #3b82f6);
        }

        .theme-btn.green {
            background: linear-gradient(45deg, #10b981, #34d399);
        }

        .theme-btn.purple {
            background: linear-gradient(45deg, #8b5cf6, #a78bfa);
        }

        .theme-btn.red {
            background: linear-gradient(45deg, #ef4444, #f87171);
        }

        .theme-btn.teal {
            background: linear-gradient(45deg, #0d9488, #2dd4bf);
        }

        .theme-toggle {
            background: var(--primary-color);
            color: white;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            font-size: 1.2rem;
        }

        /* Header and Navigation */
        header {
            background-color: var(--white);
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            transition: var(--transition);
        }

        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1.2rem 1.5rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--primary-color);
            text-decoration: none;
            font-family: 'Poppins', sans-serif;
            transition: var(--transition);
        }

        .nav-links {
            display: flex;
            list-style: none;
        }

        .nav-links li {
            margin-left: 2rem;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--text-dark);
            font-weight: 500;
            transition: var(--transition);
            font-family: 'Poppins', sans-serif;
        }

        .nav-links a:hover {
            color: var(--primary-color);
        }

        .hamburger {
            display: none;
            cursor: pointer;
            font-size: 1.5rem;
            color: var(--text-dark);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, var(--light-bg) 0%, #e6f0ff 100%);
            padding: 8rem 1rem 5rem;
            text-align: center;
            transition: var(--transition);
        }

        .hero-content {
            max-width: 800px;
            margin: 0 auto;
        }

        .hero h1 {
            margin-bottom: 0.5rem;
            color: var(--text-dark);
        }

        .hero .title {
            font-size: 1.5rem;
            color: var(--primary-color);
            margin-bottom: 1.5rem;
            font-weight: 600;
            transition: var(--transition);
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 2.5rem;
            max-width: 700px;
            margin-left: auto;
            margin-right: auto;
        }

        /* About Section */
        .about {
            background-color: var(--white);
        }

        .about-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
        }

        .about-text h2 {
            margin-bottom: 1.5rem;
        }

        .about-text p {
            margin-bottom: 1.5rem;
        }

        .skills-list {
            list-style: none;
            margin-top: 1.5rem;
        }

        .skills-list li {
            margin-bottom: 0.8rem;
            display: flex;
            align-items: center;
        }

        .skills-list i {
            color: var(--primary-color);
            margin-right: 10px;
            font-size: 1.2rem;
            transition: var(--transition);
        }

        .about-image {
            text-align: center;
        }

        .profile-img {
            width: 100%;
            max-width: 400px;
            border-radius: 10px;
            box-shadow: var(--shadow);
        }

        /* Skills Section */
        .skills {
            background-color: var(--light-bg);
            transition: var(--transition);
        }

        .skills-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .skill-card {
            background-color: var(--white);
            border-radius: 8px;
            padding: 2rem;
            box-shadow: var(--shadow);
            transition: var(--transition);
            text-align: center;
        }

        .skill-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.15);
        }

        .skill-icon {
            font-size: 2.5rem;
            color: var(--primary-color);
            margin-bottom: 1.5rem;
            transition: var(--transition);
        }

        .skill-card h3 {
            margin-bottom: 1rem;
        }

        /* Experience Section */
        .experience {
            background-color: var(--white);
        }

        .experience-content {
            max-width: 800px;
            margin: 0 auto;
            text-align: center;
        }

        .experience-highlight {
            background-color: var(--light-bg);
            padding: 2rem;
            border-radius: 8px;
            margin-top: 2rem;
            box-shadow: var(--shadow);
            transition: var(--transition);
        }

        .experience-years {
            font-size: 3rem;
            color: var(--primary-color);
            font-weight: 700;
            margin-bottom: 0.5rem;
            transition: var(--transition);
        }

        .experience-details {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .experience-item {
            background-color: var(--light-bg);
            padding: 1.5rem;
            border-radius: 8px;
            transition: var(--transition);
        }

        .experience-item i {
            color: var(--primary-color);
            font-size: 2rem;
            margin-bottom: 1rem;
            transition: var(--transition);
        }

        /* Contact Section */
        .contact {
            background-color: var(--light-bg);
            transition: var(--transition);
        }

        .contact-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 3rem;
            margin-top: 3rem;
        }

        .contact-info {
            background-color: var(--white);
            padding: 2rem;
            border-radius: 8px;
            box-shadow: var(--shadow);
            transition: var(--transition);
        }

        .contact-info h3 {
            margin-bottom: 1.5rem;
            color: var(--primary-color);
            transition: var(--transition);
        }

        .contact-item {
            display: flex;
            align-items: center;
            margin-bottom: 1.5rem;
        }

        .contact-icon {
            background-color: var(--light-bg);
            width: 50px;
            height: 50px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-right: 1rem;
            color: var(--primary-color);
            font-size: 1.2rem;
            transition: var(--transition);
        }

        /* Footer */
        footer {
            background-color: var(--text-dark);
            color: var(--white);
            text-align: center;
            padding: 2rem 0;
            transition: var(--transition);
        }

        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 1.5rem;
        }

        .social-links {
            display: flex;
            justify-content: center;
            margin: 1.5rem 0;
        }

        .social-links a {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background-color: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            margin: 0 0.5rem;
            color: var(--white);
            font-size: 1.2rem;
            transition: var(--transition);
        }

        .social-links a:hover {
            background-color: var(--primary-color);
            transform: translateY(-5px);
        }

        .copyright {
            margin-top: 1rem;
            color: rgba(255, 255, 255, 0.7);
            font-size: 0.9rem;
        }

        /* Responsive Styles */
        @media (max-width: 992px) {
            h1 {
                font-size: 2.5rem;
            }
            
            h2 {
                font-size: 2rem;
            }
            
            .about-content {
                grid-template-columns: 1fr;
                gap: 3rem;
            }
            
            .about-image {
                order: -1;
            }
            
            .profile-img {
                max-width: 300px;
            }

            .theme-switcher {
                top: 80px;
                right: 10px;
                padding: 8px;
            }
        }

        @media (max-width: 768px) {
            .navbar {
                padding: 1rem;
            }
            
            .nav-links {
                position: fixed;
                top: 70px;
                left: 0;
                width: 100%;
                background-color: var(--white);
                flex-direction: column;
                align-items: center;
                padding: 2rem 0;
                box-shadow: 0 5px 10px rgba(0, 0, 0, 0.1);
                transform: translateY(-100%);
                opacity: 0;
                transition: var(--transition);
                z-index: 999;
            }
            
            .nav-links.active {
                transform: translateY(0);
                opacity: 1;
            }
            
            .nav-links li {
                margin: 1rem 0;
            }
            
            .hamburger {
                display: block;
            }
            
            .hero {
                padding: 7rem 1rem 4rem;
            }
            
            section {
                padding: 4rem 1rem;
            }
            
            .skills-container, .experience-details {
                grid-template-columns: 1fr;
            }

            .theme-switcher {
                flex-direction: row;
                bottom: 20px;
                top: auto;
                left: 50%;
                transform: translateX(-50%);
                width: auto;
                padding: 10px 15px;
            }
        }

        @media (max-width: 576px) {
            h1 {
                font-size: 2rem;
            }
            
            h2 {
                font-size: 1.8rem;
            }
            
            .hero .title {
                font-size: 1.2rem;
            }
            
            .hero p {
                font-size: 1rem;
            }
            
            .contact-container {
                grid-template-columns: 1fr;
            }

            .theme-switcher {
                padding: 8px 12px;
            }
            
            .theme-btn {
                width: 25px;
                height: 25px;
            }
        }
    </style>
</head>
<body class="theme-blue">
    <!-- Theme Switcher -->
    <div class="theme-switcher" id="themeSwitcher">
        <div class="theme-toggle" id="themeToggle">
            <i class="fas fa-palette"></i>
        </div>
        <div class="theme-btn blue active" data-theme="theme-blue"></div>
        <div class="theme-btn green" data-theme="theme-green"></div>
        <div class="theme-btn purple" data-theme="theme-purple"></div>
        <div class="theme-btn red" data-theme="theme-red"></div>
        <div class="theme-btn teal" data-theme="theme-teal"></div>
    </div>

    <!-- Header & Navigation -->
    <header>
        <nav class="navbar">
            <a href="#" class="logo">Hasnain Ali</a>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#skills">Skills</a></li>
                <li><a href="#experience">Experience</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
            <div class="hamburger" id="hamburger">
                <i class="fas fa-bars"></i>
            </div>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="container">
            <div class="hero-content">
                <h1>Hasnain Ali</h1>
                <div class="title">SEO, Digital Marketing & Microsoft Office Expert</div>
                <p>I specialize in helping businesses improve their online visibility, drive targeted traffic, and create professional documentation. With expertise in SEO, digital marketing, and Microsoft Office, I provide comprehensive solutions for digital growth and operational efficiency.</p>
                <a href="#contact" class="btn">Contact Me</a>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section class="about" id="about">
        <div class="container">
            <div class="about-content">
                <div class="about-text">
                    <h2>About Me</h2>
                    <p>I'm Hasnain Ali, a dedicated SEO & Digital Marketing Specialist with over 2 years of professional experience. My passion lies in helping businesses establish a strong online presence and achieve sustainable growth through effective digital strategies.</p>
                    <p>My expertise spans across search engine optimization, comprehensive digital marketing campaigns, and professional documentation using Microsoft Office suite. I believe in data-driven approaches to deliver measurable results for my clients.</p>
                    <ul class="skills-list">
                        <li><i class="fas fa-check-circle"></i> Search Engine Optimization (SEO)</li>
                        <li><i class="fas fa-check-circle"></i> Digital Marketing Strategy</li>
                        <li><i class="fas fa-check-circle"></i> Microsoft Office Expertise</li>
                        <li><i class="fas fa-check-circle"></i> Online Business Growth</li>
                    </ul>
                </div>
                <div class="about-image">
                    <div class="profile-img-placeholder" style="background-color: #e6f0ff; width: 100%; height: 400px; border-radius: 10px; display: flex; align-items: center; justify-content: center; color: var(--primary-color); font-size: 1.5rem;">
                        <i class="fas fa-user-tie" style="font-size: 5rem;"></i>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Skills Section -->
    <section class="skills" id="skills">
        <div class="container">
            <div class="section-title-center">
                <h2>My Skills</h2>
                <p>Specialized expertise across key digital marketing and productivity domains</p>
            </div>
            <div class="skills-container">
                <div class="skill-card">
                    <div class="skill-icon">
                        <i class="fas fa-search"></i>
                    </div>
                    <h3>Search Engine Optimization</h3>
                    <p>Comprehensive SEO strategies including keyword research, on-page optimization, technical SEO, and performance tracking to improve website rankings and organic visibility.</p>
                </div>
                <div class="skill-card">
                    <div class="skill-icon">
                        <i class="fas fa-bullhorn"></i>
                    </div>
                    <h3>Digital Marketing</h3>
                    <p>End-to-end digital marketing solutions covering social media marketing, content creation, email campaigns, PPC advertising, and online brand promotion.</p>
                </div>
                <div class="skill-card">
                    <div class="skill-icon">
                        <i class="fas fa-file-word"></i>
                    </div>
                    <h3>Microsoft Word</h3>
                    <p>Professional document creation, formatting, report preparation, and template design for business correspondence, proposals, and official documentation.</p>
                </div>
                <div class="skill-card">
                    <div class="skill-icon">
                        <i class="fas fa-file-excel"></i>
                    </div>
                    <h3>Microsoft Excel</h3>
                    <p>Advanced data management, analysis, formula implementation, pivot tables, and spreadsheet organization for business intelligence and reporting.</p>
                </div>
                <div class="skill-card">
                    <div class="skill-icon">
                        <i class="fas fa-file-powerpoint"></i>
                    </div>
                    <h3>Microsoft PowerPoint</h3>
                    <p>Design and creation of compelling presentations, slideshows, and visual materials for meetings, pitches, and corporate communications.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Experience Section -->
    <section class="experience" id="experience">
        <div class="container">
            <div class="section-title-center">
                <h2>My Experience</h2>
                <p>Professional journey and key accomplishments</p>
            </div>
            <div class="experience-content">
                <div class="experience-highlight">
                    <div class="experience-years">2+ Years</div>
                    <h3>SEO & Digital Marketing Executive</h3>
                    <p>Professional experience in managing websites, optimizing content, and handling social media marketing campaigns for diverse clients.</p>
                </div>
                
                <div class="experience-details">
                    <div class="experience-item">
                        <i class="fas fa-laptop-code"></i>
                        <h3>Website Management</h3>
                        <p>Managed multiple client websites, ensuring optimal performance, user experience, and technical SEO implementation.</p>
                    </div>
                    <div class="experience-item">
                        <i class="fas fa-chart-line"></i>
                        <h3>Content Optimization</h3>
                        <p>Optimized website content for search engines, resulting in improved rankings and increased organic traffic.</p>
                    </div>
                    <div class="experience-item">
                        <i class="fas fa-users"></i>
                        <h3>Social Media Marketing</h3>
                        <p>Developed and executed social media strategies across platforms to increase engagement and drive conversions.</p>
                    </div>
                    <div class="experience-item">
                        <i class="fas fa-file-contract"></i>
                        <h3>Office Documentation</h3>
                        <p>Created professional documents, reports, and presentations using Microsoft Office tools for business operations.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <div class="container">
            <div class="section-title-center">
                <h2>Contact Me</h2>
                <p>Let's discuss how I can help grow your business</p>
            </div>
            <div class="contact-container">
                <div class="contact-info">
                    <h3>Get In Touch</h3>
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-envelope"></i>
                        </div>
                        <div>
                            <h4>Email</h4>
                            <p>hasnain.ali@example.com</p>
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-phone"></i>
                        </div>
                        <div>
                            <h4>Phone</h4>
                            <p>+92 300 1234567</p>
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-map-marker-alt"></i>
                        </div>
                        <div>
                            <h4>Location</h4>
                            <p>Pakistan</p>
                        </div>
                    </div>
                </div>
                <div class="contact-info">
                    <h3>Send a Message</h3>
                    <p>I'm currently available for freelance projects and full-time opportunities. Feel free to reach out if you need help with SEO, digital marketing, or professional documentation.</p>
                    <p>I'll respond to your inquiry within 24 hours.</p>
                    <a href="mailto:hasnain.ali@example.com" class="btn" style="margin-top: 1.5rem;">Send Email</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <div class="logo" style="color: white; margin-bottom: 1rem;">Hasnain Ali</div>
            <p>SEO & Digital Marketing Specialist | Microsoft Office Expert</p>
            <div class="social-links">
                <a href="#"><i class="fab fa-linkedin-in"></i></a>
                <a href="#"><i class="fab fa-twitter"></i></a>
                <a href="#"><i class="fab fa-facebook-f"></i></a>
                <a href="#"><i class="fab fa-instagram"></i></a>
            </div>
            <div class="copyright">
                &copy; 2023 Hasnain Ali. All rights reserved.
            </div>
        </div>
    </footer>

    <!-- JavaScript -->
    <script>
        // Mobile Navigation Toggle
        const hamburger = document.getElementById('hamburger');
        const navLinks = document.querySelector('.nav-links');
        
        hamburger.addEventListener('click', () => {
            navLinks.classList.toggle('active');
            hamburger.innerHTML = navLinks.classList.contains('active') 
                ? '<i class="fas fa-times"></i>' 
                : '<i class="fas fa-bars"></i>';
        });
        
        // Close mobile menu when clicking a link
        document.querySelectorAll('.nav-links a').forEach(link => {
            link.addEventListener('click', () => {
                navLinks.classList.remove('active');
                hamburger.innerHTML = '<i class="fas fa-bars"></i>';
            });
        });
        
        // Smooth scrolling for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                if(targetId === '#') return;
                
                const targetElement = document.querySelector(targetId);
                if(targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                }
            });
        });
        
        // Header background on scroll
        window.addEventListener('scroll', () => {
            const header = document.querySelector('header');
            if(window.scrollY > 100) {
                header.style.backgroundColor = 'rgba(255, 255, 255, 0.95)';
                header.style.boxShadow = '0 5px 20px rgba(0, 0, 0, 0.1)';
            } else {
                header.style.backgroundColor = 'var(--white)';
                header.style.boxShadow = '0 2px 10px rgba(0, 0, 0, 0.1)';
            }
        });

        // Theme Switcher Functionality
        const themeButtons = document.querySelectorAll('.theme-btn');
        const themeToggle = document.getElementById('themeToggle');
        const themeSwitcher = document.getElementById('themeSwitcher');
        const body = document.body;
        
        // Set initial theme from localStorage or default to blue
        const savedTheme = localStorage.getItem('portfolio-theme') || 'theme-blue';
        body.className = savedTheme;
        
        // Update active button
        themeButtons.forEach(btn => {
            if(btn.dataset.theme === savedTheme) {
                btn.classList.add('active');
            } else {
                btn.classList.remove('active');
            }
        });
        
        // Theme change event
        themeButtons.forEach(button => {
            button.addEventListener('click', () => {
                const selectedTheme = button.dataset.theme;
                
                // Update body class
                body.className = selectedTheme;
                
                // Update active button
                themeButtons.forEach(btn => btn.classList.remove('active'));
                button.classList.add('active');
                
                // Save to localStorage
                localStorage.setItem('portfolio-theme', selectedTheme);
            });
        });
        
        // Toggle theme switcher visibility
        let isThemeSwitcherOpen = true;
        themeToggle.addEventListener('click', () => {
            const themeButtons = document.querySelectorAll('.theme-btn:not(.theme-toggle)');
            
            if(isThemeSwitcherOpen) {
                themeButtons.forEach(btn => {
                    btn.style.display = 'none';
                });
                themeToggle.innerHTML = '<i class="fas fa-chevron-left"></i>';
            } else {
                themeButtons.forEach(btn => {
                    btn.style.display = 'block';
                });
                themeToggle.innerHTML = '<i class="fas fa-palette"></i>';
            }
            
            isThemeSwitcherOpen = !isThemeSwitcherOpen;
        });

        // Auto-hide theme switcher on mobile after selection
        if(window.innerWidth <= 768) {
            themeButtons.forEach(button => {
                button.addEventListener('click', () => {
                    const themeButtons = document.querySelectorAll('.theme-btn:not(.theme-toggle)');
                    themeButtons.forEach(btn => {
                        btn.style.display = 'none';
                    });
                    themeToggle.innerHTML = '<i class="fas fa-chevron-left"></i>';
                    isThemeSwitcherOpen = false;
                });
            });
        }
    </script>
</body>
</html>
