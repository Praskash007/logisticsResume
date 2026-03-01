<html lang="en">

<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Bhanu Prakash Portfolio</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
scroll-behavior:smooth;
}

body{
background:linear-gradient(135deg,#000000,#1a0000,#330000);
color:#f1f5f9;
}

/* NAVBAR */

nav{
display:flex;
justify-content:space-between;
align-items:center;
padding:20px 10%;
background:#000;
position:sticky;
top:0;
z-index:1000;
}

nav h2{
color:#ff2c2c;
}

nav ul{
display:flex;
gap:30px;
list-style:none;
flex-wrap:wrap;
}

nav a{
text-decoration:none;
color:white;
position:relative;
transition:.3s;
}

nav a:hover{
color:#ff2c2c;
}

nav a::after{
content:"";
position:absolute;
width:0;
height:2px;
background:#ff2c2c;
left:0;
bottom:-5px;
transition:.3s;
}

nav a:hover::after{
width:100%;
}

/* HERO */

.hero{
min-height:90vh;
display:flex;
align-items:center;
justify-content:center;
gap:60px;
padding:0 10%;
flex-wrap:wrap;
text-align:center;
}

/* IMAGE */

.hero img{
width:50px;
max-width:30%;
height:auto;
border-radius:15px;
animation:float 4s ease-in-out infinite;
}

@keyframes float{
0%{transform:translateY(0);}
50%{transform:translateY(-15px);}
100%{transform:translateY(0);}
}

/* HERO TEXT */

.hero-text h1{
font-size:clamp(32px,5vw,48px);
color:#ff2c2c;
}

.hero-text h3{
margin-top:10px;
font-weight:400;
font-size:clamp(16px,3vw,22px);
}

/* BUTTONS */

.buttons{
margin-top:25px;
display:flex;
gap:15px;
justify-content:center;
flex-wrap:wrap;
}

.btn{
padding:12px 25px;
border:none;
border-radius:30px;
background:#ff2c2c;
color:white;
font-weight:bold;
cursor:pointer;
transition:.3s;
}

.btn:hover{
transform:scale(1.07);
box-shadow:0 0 15px #ff2c2c;
}

.btn-outline{
background:transparent;
border:2px solid #ff2c2c;
}

/* SECTION */

section{
padding:80px 10%;
animation:fadeUp 1s ease;
}

.section-title{
font-size:32px;
margin-bottom:40px;
color:#ff2c2c;
position:relative;
}

.section-title::after{
content:"";
width:60px;
height:3px;
background:#ff2c2c;
display:block;
margin-top:8px;
}

@keyframes fadeUp{
from{
opacity:0;
transform:translateY(40px);
}
to{
opacity:1;
transform:translateY(0);
}
}

/* SKILLS */

.skills{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:20px;
}

.skill{
background:#1a1a1a;
padding:20px;
border-radius:10px;
transition:.3s;
}

.skill:hover{
background:#2a0000;
transform:translateY(-6px);
box-shadow:0 0 12px #ff2c2c;
}

/* EXPERIENCE */

.timeline{
border-left:3px solid #ff2c2c;
padding-left:20px;
}

.timeline-item{
margin-bottom:35px;
}

.timeline-item h3{
color:#ff2c2c;
}

/* CARDS */

.card-grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
}

.card{
background:#1a1a1a;
padding:20px;
border-radius:10px;
transition:.4s;
}

.card:hover{
transform:translateY(-10px) scale(1.02);
box-shadow:0 10px 30px rgba(255,0,0,0.3);
}

/* CONTACT */

.contact{
text-align:center;
}

.contact a{
color:#ff2c2c;
text-decoration:none;
}

footer{
text-align:center;
padding:20px;
background:#000;
}

/* MOBILE */

@media (max-width:768px){

nav{
flex-direction:column;
gap:15px;
}

nav ul{
justify-content:center;
gap:15px;
}

.hero{
flex-direction:column;
gap:40px;
padding-top:40px;
}

.hero img{
width:280px;
}

section{
padding:60px 8%;
}

.skills{
grid-template-columns:1fr;
}

.card-grid{
grid-template-columns:1fr;
}

}

/* TABLET */

@media (max-width:1024px){

.hero{
gap:40px;
}

.hero img{
width:340px;
}

section{
padding:70px 8%;
}

}

/* LARGE SCREEN */

@media (min-width:1400px){

.hero{
gap:120px;
}

.hero img{
width:500px;
}

.hero-text h1{
font-size:60px;
}

}

</style>

</head>

<body>

<nav>

<h2>Bhanu Prakash</h2>

<ul>
<li><a href="#about">About</a></li>
<li><a href="#skills">Skills</a></li>
<li><a href="#experience">Experience</a></li>
<li><a href="#education">Education</a></li>
<li><a href="#contact">Contact</a></li>
</ul>

</nav>

<section class="hero">

<img src="portfolio_img1.jpeg" alt="Bhanu Prakash">

<div class="hero-text">

<h1>Avula Bhanu Prakash</h1>
<h3>Operations & Logistics Executive</h3>

<div class="buttons">

<button class="btn" onclick="scrollToAbout()">Explore Portfolio</button>

<a href="Logistics_Resume_BhanuPrakash.pdf" download>
<button class="btn btn-outline">Download Resume</button>
</a>

</div>

</div>

</section>

<section id="about">

<h2 class="section-title">About Me</h2>

<p>
Detail-oriented Operations & Logistics professional with hands-on experience in supply 
chain coordination, inventory handling, documentation, reporting, and material movement 
tracking. Skilled in workflow management, vendor communication, issue resolution, and 
operational support.
</p>

</section>

<section id="skills">

<h2 class="section-title">Key Skills</h2>

<div class="skills">

<div class="skill">Supply Chain & Logistics Operations</div>
<div class="skill">Order / Shipment Tracking</div>
<div class="skill">Inventory & Material Handling</div>
<div class="skill">Vendor & Stakeholder Coordination</div>
<div class="skill">Operational Issue Resolution</div>
<div class="skill">Reporting & Documentation</div>
<div class="skill">MS Excel (Pivot Tables, Lookup)</div>
<div class="skill">Power BI Dashboards</div>
<div class="skill">SQL Data Handling</div>

</div>

</section>

<section id="experience">

<h2 class="section-title">Experience</h2>

<div class="timeline">

<div class="timeline-item">

<h3>Operations Intern — Hindustan Shipyard Ltd.</h3>
<p>Aug 2025 – Sep 2025</p>

<ul>
<li>Assisted bond store and commercial operations.</li>
<li>Tracked daily material movement.</li>
<li>Maintained inward/outward registers.</li>
<li>Prepared GRN documentation.</li>
<li>Created operational reports.</li>
</ul>

</div>

</div>

</section>

<section id="education">

<h2 class="section-title">Education</h2>

<div class="card-grid">

<div class="card">
<h3>PGDM – Logistics & Supply Chain Management</h3>
<p>International Institute of Business Studies</p>
<p>2024 – 2026 (Pursuing)</p>
</div>

<div class="card">
<h3>BCA</h3>
<p>KL University, Vijayawada</p>
<p>CGPA: 7.47 / 10</p>
<p>2021 – 2024</p>
</div>

</div>

</section>

<section id="contact" class="contact">

<h2 class="section-title">Contact</h2>

<p>Bangalore, India</p>
<p>📞 +91 6302126502</p>
<p>📧 abprakash444@gmail.com</p>

</section>

<footer>
<p>© 2026 Bhanu Prakash Portfolio</p>
</footer>

<script>

function scrollToAbout(){
document.getElementById("about").scrollIntoView({behavior:"smooth"});
}

</script>

</body>
</html>
