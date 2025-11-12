# Personal-profile- Nice — let’s build one complete, beginner-friendly website from scratch and I’ll give you all the files and steps. We’ll make a single-page personal portfolio that’s responsive, has a nav, hero section, projects, and a contact form. You’ll be able to open it locally and (optionally) publish it to GitHub Pages.

Save three files in one folder: index.html, styles.css, script.js. Follow the steps exactly.

1) Create the HTML — index.html

Save this as index.html:

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>My Portfolio</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <header class="site-header">
    <div class="container header-inner">
      <a class="logo" href="#">MyName</a>
      <button id="nav-toggle" class="nav-toggle" aria-label="Toggle navigation">☰</button>
      <nav id="nav" class="site-nav">
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>

  <main>
    <section id="home" class="hero">
      <div class="container hero-inner">
        <h1>Hello — I'm <span class="accent">Your Name</span></h1>
        <p class="lead">A beginner web developer building simple, beautiful websites.</p>
        <a href="#projects" class="btn">See my work</a>
      </div>
    </section>

    <section id="about" class="container about">
      <h2>About Me</h2>
      <div class="about-grid">
        <img src="https://via.placeholder.com/240" alt="A photo of me" />
        <div>
          <p>
            I build small web projects using HTML, CSS and JavaScript. I love learning
            and experimenting with new ideas. This is a simple portfolio to show what I can do.
          </p>
          <ul>
            <li>HTML & CSS basics</li>
            <li>Responsive design</li>
            <li>Vanilla JavaScript</li>
          </ul>
        </div>
      </div>
    </section>

    <section id="projects" class="container projects">
      <h2>Projects</h2>
      <div class="card-grid">
        <article class="card">
          <img src="https://via.placeholder.com/400x220" alt="Project 1" />
          <h3>Project One</h3>
          <p>Short description of the project and the tech used.</p>
          <div class="card-actions">
            <a href="#" target="_blank">View</a>
            <a href="#" target="_blank">Code</a>
          </div>
        </article>

        <article class="card">
          <img src="https://via.placeholder.com/400x220" alt="Project 2" />
          <h3>Project Two</h3>
          <p>Short description of the project and the tech used.</p>
          <div class="card-actions">
            <a href="#" target="_blank">View</a>
            <a href="#" target="_blank">Code</a>
          </div>
        </article>

        <article class="card">
          <img src="https://via.placeholder.com/400x220" alt="Project 3" />
          <h3>Project Three</h3>
          <p>Short description of the project and the tech used.</p>
          <div class="card-actions">
            <a href="#" target="_blank">View</a>
            <a href="#" target="_blank">Code</a>
          </div>
        </article>
      </div>
    </section>

    <section id="contact" class="container contact">
      <h2>Contact</h2>
      <p>If you'd like to get in touch, send me a quick message below.</p>

      <!-- This form doesn't have a backend — see step 5 for options -->
      <form id="contact-form" class="contact-form" action="#" novalidate>
        <label>
          <span>Name</span>
          <input type="text" id="name" name="name" required />
        </label>

        <label>
          <span>Email</span>
          <input type="email" id="email" name="email" required />
        </label>

        <label>
          <span>Message</span>
          <textarea id="message" name="message" rows="5" required></textarea>
        </label>

        <button type="submit" class="btn">Send message</button>
        <p id="form-status" class="form-status" aria-live="polite"></p>
      </form>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container">
      <small>© <span id="year"></span> Your Name — Built with ❤️</small>
    </div>
  </footer>

  <script src="script.js"></script>
</body>
</html>

2) Create the CSS — styles.css

Save this as styles.css:

/* Basic reset */
* { box-sizing: border-box; margin: 0; padding: 0; }
html, body { height: 100%; }
body { font-family: system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial; line-height: 1.5; color: #222; background: #fff; }

/* Layout helpers */
.container { max-width: 1000px; margin: 0 auto; padding: 24px; }

/* Header */
.site-header { background: #0f1724; color: #fff; position: sticky; top: 0; z-index: 20; }
.header-inner { display:flex; align-items:center; justify-content:space-between; gap:16px; }
.logo { font-weight:700; text-decoration:none; color:inherit; font-size:1.1rem; }
.nav-toggle { display:none; background:transparent; border:none; color:inherit; font-size:1.4rem; cursor:pointer; }
.site-nav a { color: #dbeafe; text-decoration:none; margin-left:20px; }

/* Hero */
.hero { background: linear-gradient(180deg, #0f1724 0%, #071029 60%); color: white; padding:72px 0; text-align:center; }
.hero-inner { padding:10px; }
.hero h1 { font-size:2.2rem; margin-bottom:12px; }
.lead { margin-bottom:18px; opacity:0.9; }
.btn { display:inline-block; padding:10px 16px; background:#06b6d4; color:#04263a; border-radius:8px; text-decoration:none; font-weight:600; }

/* About */
.about { padding:56px 0; }
.about-grid { display:grid; grid-template-columns: 240px 1fr; gap:20px; align-items:center; }
.about img { width:100%; border-radius:8px; }

/* Projects */
.projects { padding:56px 0; }
.card-grid { display:grid; gap:18px; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); }
.card { border:1px solid #e6edf3; border-radius:10px; overflow:hidden; background: #fff; box-shadow: 0 6px 18px rgba(10,20,30,0.04); }
.card img { width:100%; height:140px; object-fit:cover; display:block; }
.card h3 { padding:12px 16px 0 16px; }
.card p { padding:8px 16px 16px 16px; color:#334155; }
.card-actions { display:flex; gap:8px; padding:12px 16px 16px 16px; }
.card-actions a { text-decoration:none; padding:8px 12px; border-radius:6px; background:#eef2ff; color:#3730a3; font-weight:600; }

/* Contact */
.contact { padding:56px 0; }
.contact-form { display:grid; gap:12px; max-width:640px; }
.contact-form label span { display:block; margin-bottom:6px; font-weight:600; }
.contact-form input, .contact-form textarea {
  width:100%; padding:10px 12px; border:1px solid #cbd5e1; border-radius:8px; font-size:1rem;
}
.form-status { margin-top:6px; color: #065f46; }

/* Footer */
.site-footer { padding:20px 0; border-top:1px solid #e6edf3; }

/* Small screens */
@media (max-width:800px) {
  .about-grid { grid-template-columns: 1fr; text-align:center; }
  .site-nav { display:none; position:absolute; top:64px; right:16px; background:#0f1724; padding:12px; border-radius:8px; }
  .site-nav a { display:block; margin:6px 0; }
  .nav-toggle { display:block; }
  .hero h1 { font-size:1.6rem; }
}

3) Create the JavaScript — script.js

Save this as script.js:

// Mobile nav toggle
const navToggle = document.getElementById('nav-toggle');
const nav = document.getElementById('nav');

navToggle.addEventListener('click', () => {
  nav.classList.toggle('open');
  // toggle aria-expanded for accessibility
  const expanded = nav.classList.contains('open');
  navToggle.setAttribute('aria-expanded', expanded);
});

// Set footer year
document.getElementById('year').textContent = new Date().getFullYear();

// Simple client-side form validation & fake submit
const form = document.getElementById('contact-form');
const status = document.getElementById('form-status');

form.addEventListener('submit', (e) => {
  e.preventDefault();
  status.textContent = '';
  const name = form.name.value.trim();
  const email = form.email.value.trim();
  const message = form.message.value.trim();

  if (!name || !email || !message) {
    status.style.color = '#b91c1c';
    status.textContent = 'Please fill in all fields.';
    return;
  }

  // basic email pattern
  const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  if (!emailPattern.test(email)) {
    status.style.color = '#b91c1c';
    status.textContent = 'Please enter a valid email address.';
    return;
  }

  // Simulate submission (since there's no backend)
  status.style.color = '#065f46';
  status.textContent = 'Message sent — thank you! (This is a demo.)';
  form.reset();
});

4) How to view your site locally

1. Put the three files (index.html, styles.css, script.js) in the same folder.


2. Open index.html in your browser (double-click or right-click → Open with → Chrome/Firefox).


3. Resize the browser to see the responsive behavior.



5) Make the contact form actually send messages (two easy options)

Option A — Formspree / Getform / Netlify Forms: create a (free) account on a form provider and replace the <form action="#"> with the provider’s action="https://formspree.io/f/your-id" (they give you the exact URL). No backend coding required.

Option B — mailto fallback: change the form to action="mailto:you@example.com" (not ideal but easy).
(If you want, I can show exact code for Formspree.)


6) Publish online (fast and free)

GitHub Pages: create a GitHub repo, push your files, enable GitHub Pages from repo Settings → Pages → select main branch. Your site becomes https://<your-username>.github.io/<repo>/.

Netlify or Vercel: drag-and-drop the folder or connect the GitHub repo — they deploy automatically.


If you want step-by-step publishing instructions for GitHub Pages, I can give exact commands (git commands) and UI steps.

7) Next steps to improve the site

Replace placeholder images with your own.

Learn more CSS: Flexbox and Grid.

Add more pages (portfolio details) and link them.

Learn a CSS framework (Tailwind or Bootstrap) or a static site generator.

Add analytics (Google Analytics or Plausible) and SEO metadata.



---

Would you like me to:

1. Give the exact Git commands and steps to publish this to GitHub Pages, or


2. Replace the contact form with an exact Formspree example?



Pick one and I’ll drop in the exact commands / HTML you need.


