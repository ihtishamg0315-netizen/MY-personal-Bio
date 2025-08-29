<!DOCTYPE html>
<html lang="en">
<meta charset="UTF-8">
<title>Personal Bio Page</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap" rel="stylesheet">

<head>
  
  <style>
    
    body {
      font-family: "Poppins", sans-serif;
      margin: 0;
      padding: 0;
      background-color: #f0f4ff;
      color: #222;
      line-height: 1.6;
      transition: all 0.3s ease;
    }

    h1, h2 {
      font-weight: 600;
      margin-bottom: 10px;
    }

    p {
      font-size: 1.1em;
    }

    /* ------------------ Navbar Styling ------------------ */
    .navbar { 
      display: flex;
      justify-content: center;
      gap: 30px;
      background: linear-gradient(90deg, #4f46e5, #6d28d9);
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      padding: 15px;
      z-index: 1000;
      box-shadow: 0 4px 6px rgba(0,0,0,0.2);
    }

    .navbar a {
      color: white;
      text-decoration: none;
      font-weight: 600;
      font-size: 1.1em;
      padding: 8px 14px;
      border-radius: 8px;
      transition: all 0.3s ease;
    }

    .navbar a:hover {
      background-color: white;
      color: #4f46e5;
    }

    /* ------------------ Header Section ------------------ */
    header {
      text-align: center;
      padding: 120px 20px 70px;
      background: linear-gradient(135deg, #dbeafe, #f3f4f6);
      text-decoration: underline;
      font-style: italic;
    }

    header h1 {
      font-size: 3em;
      margin-bottom: 20px;
      color: #24242d;
    }

    header img {
      width: 220px;
      height: 220px;
      border-radius: 50%;
      margin-top: 15px;
      border: 4px solid #4f46e5;
      box-shadow: 0 6px 12px rgba(0,0,0,0.2);
      background-image: url(PIC.jpeg);
      background-position: center;
      background-size: cover;
      background-repeat: no-repeat;
      
    }

    /* ------------------ Section Styling ------------------ */
    section {
      padding: 60px 20px;
      max-width: 900px;
      margin: auto;
    }

    .card {
      background: white;
      padding: 30px;
      border-radius: 16px;
      box-shadow: 0 6px 12px rgba(0,0,0,0.1);
      margin-bottom: 30px;
      transition: transform 0.3s ease;
    }

    .card:hover {
      transform: translateY(-5px);
    }

    ul {
      list-style: none;
      padding: 0;
    }

    ul li {
      background: #e0e7ff;
      margin: 8px 0;
      padding: 12px;
      border-radius: 8px;
      font-size: 1.05em;
    }

    ul li:hover {
      background: #c7d2fe;
      transition: background 0.3s;
    }

    a.social-link {
      color: #4f46e5;
      font-weight: 600;
      text-decoration: none;
    }

    a.social-link:hover {
      text-decoration: underline;
    }

    /* ------------------ Footer ------------------ */
    footer {
      text-align: center;
      padding: 25px;
      background-color: #1e1e2f;
      color: white;
      margin-top: 40px;
    }

    /* ------------------ Light & Dark Theme ------------------ */
    .light-theme {
      background-color: #f0f4ff;
      color: #222;
    }

    .dark-theme {
      background-color: #121212;
      color: #e5e5e5;
    }

    .dark-theme .card {
      background: #1e1e2f;
      color: #e5e5e5;
    }

    .dark-theme ul li {
      background: #2a2a3b;
    }

    .dark-theme ul li:hover {
      background: #3a3a4d;
    }

    /* Buttons for theme */
    .theme-buttons {
      text-align: center;
      margin: 20px;
    }

    .theme-buttons button {
      padding: 10px 20px;
      margin: 10px;
      font-size: 1em;
      cursor: pointer;
      border: none;
      border-radius: 8px;
      background: #4f46e5;
      color: white;
      font-weight: 600;
      transition: background 0.3s ease;
    }

    .theme-buttons button:hover {
      background: #3730a3;
    }
  </style>
</head>
<body class="light-theme">
  
  <!-- Navigation Bar -->
  <nav class="navbar">
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#hobbies">Hobbies</a>
    <a href="#contact">Contact</a>
  </nav>

  <!-- Header -->
  <header id="home">
    <h1>MALIK IHTISHAM</h1>
    <img src="" alt="">
  </header>

  <section id="about">
    <div class="card">
      <h2>About Me</h2>
      <p>
        Hi! My name is Malik ihtisham . I am a beginner web developer learning HTML, CSS, 
        and JavaScript. I enjoy building projects and improving my skills 
        step by step. This is my practice portfolio website designed with a 
        clean, modern look.
      </p>
    </div>
  </section>

  <section id="hobbies">
    <div class="card">
      <h2>My Hobbies</h2>
      <ul>
        <li>📖 Reading Books</li>
        <li>💻 Coding Small Projects</li>
        <li>⚽ Playing Football</li>
        <li>🎶 Listening to Music</li>
      </ul>
    </div>
  </section>

  <section id="contact">
    <div class="card">
      <h2>Connect with Me</h2>
      <p>
        You can visit my 
        <a class="social-link" href="https://www.linkedin.com/in/ihtisham417/" target="_blank">LinkedIn Profile</a>.
      </p>
    </div>
  </section>

  <!-- Theme Switcher -->
  <div class="theme-buttons">
    <button onclick="setLightTheme()">Light Theme (Method A)</button>
    <button onclick="setDarkTheme()">Dark Theme (Method A)</button>
    <button onclick="applyLight()">Light Theme txt   (Method B)</button>
    <button onclick="applyDark()">Dark Theme txt (Method B)</button>
  </div>

  <footer>
    <p>&copy; 2025 Malik ihtisham. All rights reserved.</p>
  </footer>

  <!-- JavaScript -->
  <script>
    function setLightTheme() {
      document.body.style.backgroundColor = "#f0f4ff";
      document.body.style.color = "#222";
    }

    function setDarkTheme() {
      document.body.style.backgroundColor = "#121212";
      document.body.style.color = "#e5e5e5";
    }

    function applyLight() {
      document.body.className = "light-theme";
    }

    function applyDark() {
      document.body.className = "dark-theme";
    }
  </script>

</body>
</html>
