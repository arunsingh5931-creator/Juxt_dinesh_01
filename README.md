# Juxt_dinesh_01
Juxt_dinesh_01
Badhai — yeh raha ek simple, ready-to-publish static website ka code. Isko apne computer par ek folder mein rakh kar seedha Netlify / GitHub Pages / Vercel par upload kar sakte ho.

Main 3 files de raha hoon: index.html, style.css, script.js


---

index.html

<!doctype html>
<html lang="hi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Meri Site</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header class="site-header">
    <div class="container">
      <h1 class="logo">MeriSite</h1>
      <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>

  <main>
    <section id="home" class="hero">
      <div class="container hero-inner">
        <h2>Welcome! <span id="greet">—</span></h2>
        <p>Yeh ek simple static website ka template hai. Aap isse customize kar sakte ho.</p>
        <a class="btn" href="#contact">Contact karo</a>
      </div>
    </section>

    <section id="about" class="container about">
      <h3>About</h3>
      <p>Yeh demo page static HTML, CSS aur thoda JavaScript use karta hai. GitHub Pages ya Netlify par bahut aasani se host hota hai.</p>
      <ul>
        <li>Fast</li>
        <li>Free hosting compatible</li>
        <li>Mobile-friendly</li>
      </ul>
    </section>

    <section id="contact" class="container contact">
      <h3>Contact</h3>
      <form id="contactForm" onsubmit="return handleSubmit(event)">
        <label>
          Name
          <input type="text" id="name" required />
        </label>
        <label>
          Email
          <input type="email" id="email" required />
        </label>
        <label>
          Message
          <textarea id="message" rows="4" required></textarea>
        </label>
        <button class="btn" type="submit">Send</button>
        <p id="status" aria-live="polite"></p>
      </form>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container">
      <p>© <span id="year"></span> MeriSite. All rights reserved.</p>
    </div>
  </footer>

  <script src="script.js"></script>
</body>
</html>


---

style.css

/* Basic reset */
* { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: system-ui, -apple-system, "Segoe UI", Roboto, "Noto Sans", "Helvetica Neue", Arial; line-height:1.5; color:#111; background:#f7f7fb; }

/* Container */
.container { width: min(1000px, 94%); margin: 0 auto; padding: 24px 0; }

/* Header */
.site-header { background: #fff; border-bottom: 1px solid #e6e6ee; position: sticky; top: 0; z-index: 10; }
.site-header .container { display:flex; align-items:center; justify-content:space-between; gap:12px; }
.logo { font-weight:700; letter-spacing:0.6px; color:#222; }
nav a { margin-left:12px; text-decoration:none; color:#555; font-weight:600; }
nav a:hover { color:#000; }

/* Hero */
.hero { padding:48px 0; background: linear-gradient(180deg, #eef2ff, #ffffff); border-bottom: 1px solid #ececff; }
.hero-inner { text-align:left; }
.hero h2 { font-size: clamp(20px, 4vw, 36px); margin-bottom:8px; }
.hero p { margin-bottom:16px; color:#333; }

/* Buttons */
.btn {
  display: inline-block;
  padding: 10px 16px;
  border-radius: 10px;
  text-decoration: none;
  background:#111;
  color: #fff;
  font-weight:700;
}
.btn:hover { opacity:0.92; transform: translateY(-1px); transition: .15s; }

/* About & Contact */
.about { background: #fff; margin-top: 18px; padding: 28px; border-radius: 12px; box-shadow: 0 2px 8px rgba(17,17,25,0.03); }
.contact { margin: 18px 0 60px 0; background:#fff; padding: 20px; border-radius:12px; box-shadow: 0 2px 8px rgba(0,0,0,0.04); }
.contact form { display:flex; flex-direction:column; gap:10px; }
.contact label { display:flex; flex-direction:column; font-weight:600; color:#333; }
.contact input, .contact textarea { margin-top:6px; padding:10px; border-radius:8px; border:1px solid #ddd; font-size:14px; }
#status { color: #096; font-weight:700; margin-top:8px; }

/* Footer */
.site-footer { padding:18px 0; text-align:center; color:#666; font-size:14px; }

/* Responsive */
@media (max-width:600px){
  nav a { display:none; }
  .hero-inner { text-align:center; }
  .container { padding: 16px; }
}


---

script.js

// Basic interactive JS for the demo
document.getElementById('year').textContent = new Date().getFullYear();

// Simple greeting based on time
(function setGreeting(){
  const h = new Date().getHours();
  const greet = h < 12 ? "Good Morning" : (h < 18 ? "Good Afternoon" : "Good Evening");
  document.getElementById('greet').textContent = greet;
})();

function handleSubmit(e){
  e.preventDefault();
  const name = document.getElementById('name').value.trim();
  const status = document.getElementById('status');
  // Demo: we don't actually send; just show a message
  status.textContent = `Thanks ${name}! Message received (demo).`;
  // Clear fields
  document.getElementById('email').value = '';
  document.getElementById('message').value = '';
  return false;
}


---

Kaise publish kare (quick steps)

1. Ek folder banao (jaise my-site) aur upar wali 3 files us folder mein save karo.

index.html

style.css

script.js



2. Netlify (sabse simple)

https://www.netlify.com par account banao (GitHub se sign-in kar sakte ho).

Dashboard → “Add new site” → “Deploy manually” → apna folder (zip ya index.html) drag & drop karo.

Thodi der mein *.netlify.app URL mil jayega aur site live ho jayegi.



3. GitHub Pages (agar GitHub use karna ho)

GitHub par new repository banao (public).

Folder ki files commit karo (push).

Repo → Settings → Pages → Branch: main aur folder / (root) select karo → Save.

Thodi der baad https://yourusername.github.io/reponame par site live ho jayegi.



4. Vercel

Vercel account banao, GitHub repo connect karo → import project → deploy. Works well with frameworks too.





---

Agar aap chaho to main abhi:

Yeh files ek ZIP bana ke aapke liye prepare kar doon (aur download link du)?

Ya seedha Netlify ke liye drag & drop step-by-step screenshot style guide de doon?


Batao kaunsa chahoge — main turant kar dunga.
