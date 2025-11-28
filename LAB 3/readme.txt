<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Portfolio</title>
<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;}
body {
    font-family: "SF Pro";
    background-color: #e9e9e9;
    color: #333;
    line-height: 1.6;}
.container {
    width: 80%;
    margin: auto;}
nav {
    background-color: #0b4eb3;
    padding: 15px 20px;
    display: flex;
    justify-content: space-between;
    align-items: center;}
.brand {
    color: white;
    font-size: 1.6rem;
    font-weight: bold;}
nav ul {
    display: flex;
    list-style: none;}
nav ul li {
    margin: 0 15px;}
nav ul li a {
    color: white;
    font-size: 1.1rem;
    text-decoration: none;}
nav ul li a:hover {
    text-decoration: underline;}
header {
    padding: 50px 0;
    display: flex;
    justify-content: space-between;
    align-items: center;}
header h1 {
    font-size: 3rem;
    font-weight: bold;}
header h1 span {
    display: block;
    font-size: 3.5rem;
    color: #e74c3c;}
header p {
    margin-top: 15px;
    font-size: 1.2rem;}
.profile-img {
    width: 280px;
    height: 280px;
    border-radius: 50%;}
h2 {
    font-size: 2rem;
    margin: 40px 0 20px;}
.skills-list {
    display: flex;
    justify-content: space-between;}
.skill {
    width: 30%;
    background-color: #0b4eb3;
    padding: 25px;
    text-align: center;
    color: white;
    font-weight: bold;
    border-radius: 28px;}
.skill p {
    margin-top: 5px;
    font-size: 0.9rem;}
.project-card {
    background-color: white;
    padding: 40px;
    margin: 25px auto;
    width: 70%;
    border-radius: 10px;
    text-align: center;
    box-shadow: 0 0 15px rgba(0,0,0,0.15);}
.contact {
    padding: 40px 0;
    display: flex;
    justify-content: center;}
.form-card {
    background: white;
    width: 450px;
    padding: 30px;
    border-radius: 12px;
    box-shadow: 0 0 15px rgba(0,0,0,0.15);}
form {
    display: grid;
    gap: 15px;}
label {
    font-weight: bold;
    font-size: 0.9rem;}
input, textarea {
    width: 100%;
    padding: 11px;
    font-family: "SF Pro";
    border-radius: 6px;
    border: 2px solid #0b4eb3;
    font-size: 1rem;}
textarea {
    resize: none;
    height: 90px;}
button {
    background: #0b4eb3;
    padding: 10px;
    font-family: "SF pro";
    color: white;
    font-size: 1rem;
    border-radius: 25px;
    cursor: pointer;
    border: none;}
button:hover {
    background: #063a87;}
footer {
    background: #0b4eb3;
    text-align: center;
    padding: 12px 0;
    color: white;
    margin-top: 40px;}
.back-top-btn {
    position: fixed;
    bottom: 20px;
    right: 20px;
    background: #0b4eb3;
    color: white;
    padding: 10px 18px;
    border-radius: 6px;
    font-size: 0.9rem;
    text-decoration: none;}
.back-top-btn:hover {
    background: #063a87;}
</style>
</head>
<body>
<nav>
    <div class="brand">My Portfolio</div>
    <ul>
        <li><a href="#skills">Skills</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#contact">Contact</a></li>
    </ul>
</nav>
<header class="container">
   <div>
        <h1>Hi, I am <span>Full Stack Developer</span></h1>
        <p>Building modern web applications with MERN stack.</p>
    </div>
    <img src="c:\Users\LENOVO\OneDrive\Documentos\Pictures\Screenshots\Screenshot 2025-11-25 222037.png" class="profile-img" alt="profile">
</header>
<section class="container">
    <h2>About Me</h2>
    <p>Hello! My name is Harsh Yadav, and I am currently learning web development. This is my first portfolio website where I showcase my passion for creating interactive and responsive web pages. I am a student at KR Mangalam University, pursuing a B.Tech degree, and I am deeply interested in technology and coding. I love exploring new skills every day, and I always aim to improve my knowledge in the field of web development. With a hardworking and consistent mindset, I am determined to grow as a developer and build creative projects that make a real impact.</p>
</section>
<section id="skills" class="container">
    <h2>My Skills</h2>
    <div class="skills-list">
        <div class="skill"><h3>HTML</h3><p>Beginner</p></div>
        <div class="skill"><h3>CSS</h3><p>Beginner</p></div>
        <div class="skill"><h3>JavaScript</h3><p>Learning</p></div>
    </div>
</section>
<section id="projects" class="container">
    <h2>My Projects</h2>
    <div class="project-card">
        <h3>Project 1</h3>
        <p>A simple HTML & CSS webpage.</p>
    </div>
    <div class="project-card">
        <h3>Project 2</h3>
        <p>Another awesome mini project.</p>
    </div>
</section>
<section id="contact" class="contact">
    <div class="form-card">
        <h2>Contact Me</h2>
        <form>
            <div>
                <label>Name:</label>
                <input type="text" placeholder="Enter your name" required>
            </div>
            <div>
                <label>Email:</label>
                <input type="email" placeholder="Enter your email" required>
            </div>
            <div>
                <label>Message:</label>
                <textarea placeholder="Write your message" required></textarea>
            </div>
            <button type="submit">Send</button>
        </form>
    </div>
</section>
<footer>
    <p>© 2025 Harsh Yadav. All rights reserved.</p>
</footer>
<a href="#" class="back-top-btn">⬆ Back to Top</a>
</body>
</html>
