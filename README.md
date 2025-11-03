<!doctype html>

<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>SIMASTAR TECHNOLOGIES — Electrical & Solar Solutions</title>
  <meta name="description" content="SIMASTAR TECHNOLOGIES — Electrical, Solar Installation & Maintenance | 4E Jajeri Street, Misau | +234 810 508 0472">
  <style>
    :root{--green:#a8d83a;--dark:#0b0b0b;--muted:#6b7280;--card:#0f1720}
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter,ui-sans-serif,system-ui,Segoe UI,Roboto,'Helvetica Neue',Arial;background:var(--dark);color:#fff;line-height:1.5}
    header{display:flex;align-items:center;justify-content:space-between;padding:18px 28px;background:linear-gradient(90deg,#071014 0%, rgba(7,16,20,0.8) 100%);position:sticky;top:0;z-index:40;border-bottom:1px solid rgba(255,255,255,0.03)}
    .brand{display:flex;align-items:center;gap:12px}
    .brand img{height:56px;width:auto}
    .brand h1{font-size:20px;margin:0;letter-spacing:1px}
    .contact{display:flex;flex-direction:column;align-items:flex-end;font-size:13px}
    .contact a{color:var(--green);text-decoration:none;font-weight:600}
    nav{display:flex;gap:12px}
    .navlink{color:#cbd5e1;text-decoration:none;padding:8px 12px;border-radius:8px}
    .navlink:hover{background:rgba(255,255,255,0.03)}
    .hero{display:grid;grid-template-columns:1fr 420px;gap:30px;padding:56px 6%;align-items:center}
    .hero-left h2{color:var(--green);margin:0;font-size:18px}
    .hero-left h1{font-size:40px;margin:12px 0 16px}
    .hero p{color:var(--muted);max-width:60%}
    .cta{display:flex;gap:12px;margin-top:18px}
    .btn{padding:12px 18px;border-radius:8px;font-weight:700;border:0;cursor:pointer}
    .btn-call{background:var(--green);color:#04110a}
    .btn-whatsapp{background:#1f6b2f;color:#fff}
    .hero-right{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));padding:18px;border-radius:12px}
    .card{background:rgba(255,255,255,0.02);padding:16px;border-radius:10px;margin-bottom:12px}
    section{padding:56px 6%}
    h3{color:var(--green);margin-bottom:12px}
    .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:16px}
    .service{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));padding:18px;border-radius:10px}
    .service h4{margin:0 0 8px}
    footer{padding:30px 6%;border-top:1px solid rgba(255,255,255,0.03);display:flex;gap:20px;flex-wrap:wrap;align-items:flex-start}
    .small{font-size:13px;color:var(--muted)}
    .gallery img{width:100%;height:180px;object-fit:cover;border-radius:8px}
    .reviews .review{background:rgba(255,255,255,0.02);padding:14px;border-radius:8px}
    .products .item{background:rgba(255,255,255,0.02);padding:14px;border-radius:8px}
    form{display:grid;gap:8px}
    input,textarea,select{padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.06);background:transparent;color:#fff}
    .whatsapp-float{position:fixed;right:20px;bottom:20px;background:#25d366;color:#fff;border-radius:50%;width:56px;height:56px;display:flex;align-items:center;justify-content:center;box-shadow:0 6px 18px rgba(0,0,0,0.4);z-index:60}
    @media(max-width:900px){.hero{grid-template-columns:1fr;padding:30px 5%}.hero p{max-width:100%}}
  </style>
</head>
<body>
  <header>
    <div class="brand">
      <!-- Replace assets/logo.png with your logo file (suggested 500x500 PNG) -->
      <img src="assets/logo.png" alt="SIMASTAR TECHNOLOGIES logo" />
      <div>
        <h1>SIMASTAR TECHNOLOGIES</h1>
        <div class="small">Electrical • Solar Installation • Maintenance</div>
      </div>
    </div>
    <div style="display:flex;align-items:center;gap:20px">
      <nav>
        <a class="navlink" href="#home">Home</a>
        <a class="navlink" href="#about">About</a>
        <a class="navlink" href="#services">Services</a>
        <a class="navlink" href="#gallery">Gallery</a>
        <a class="navlink" href="#products">Products</a>
        <a class="navlink" href="#reviews">Reviews</a>
        <a class="navlink" href="#contact">Contact</a>
      </nav>
      <div class="contact">
        <a href="tel:+2348105080472">+234 810 508 0472</a>
        <div class="small">4E Jajeri Street, Misau</div>
      </div>
    </div>
  </header>  <main>
    <section id="home" class="hero">
      <div class="hero-left">
        <h2>Powering Homes & Businesses</h2>
        <h1>Smart Electrical & Solar Solutions</h1>
        <p>SIMASTAR TECHNOLOGIES provides professional electrical installations, solar system design, and ongoing maintenance for residential and commercial customers. Based in Misau, we build systems that save energy and last.</p>
        <div class="cta">
          <a class="btn btn-call" href="tel:+2348105080472">Call Now</a>
          <button class="btn btn-whatsapp" onclick="openWhatsApp()">WhatsApp</button>
        </div>
      </div><aside class="hero-right">
    <div class="card">
      <strong>Fast Quotes</strong>
      <p class="small">Send project details and we'll reply with a free quote within 24 hours.</p>
    </div>
    <div class="card">
      <strong>Licensed Technicians</strong>
      <p class="small">Experienced installers and certified maintenance professionals.</p>
    </div>
    <div class="card">
      <strong>Service Areas</strong>
      <p class="small">Misau and surrounding communities.</p>
    </div>
  </aside>
</section>

<section id="about">
  <h3>About SIMASTAR TECHNOLOGIES</h3>
  <div class="card">
    <p>SIMASTAR TECHNOLOGIES is a local leader in electrical and solar services. We design, install and maintain solar PV systems, batteries, inverters and all related electrical work. Our goal is to give affordable, safe and durable energy solutions using high-quality components and workmanship.</p>
    <ul>
      <li>Founded to bring reliable energy to homes and businesses</li>
      <li>Skilled technicians and professional installation</li>
      <li>Safety-first approach with proper testing and commissioning</li>
    </ul>
  </div>
</section>

<section id="services">
  <h3>Our Services</h3>
  <div class="grid">
    <div class="service">
      <h4>Solar System Design & Installation</h4>
      <p class="small">Grid-tied and off-grid solar systems, panel mounting, inverters, and battery integration.</p>
    </div>
    <div class="service">
      <h4>Electrical Installation</h4>
      <p class="small">Full electrical wiring, lighting, switchgear, distribution boards and troubleshooting.</p>
    </div>
    <div class="service">
      <h4>Preventive Maintenance</h4>
      <p class="small">Scheduled checks for solar panels, batteries, and inverters to prolong system life and performance.</p>
    </div>
    <div class="service">
      <h4>Battery & Inverter Servicing</h4>
      <p class="small">Testing, replacement, and balancing of batteries; inverter configuration and firmware updates.</p>
    </div>
    <div class="service">
      <h4>Fault Finding & Repairs</h4>
      <p class="small">Fast response to electrical faults and system failures with transparent pricing.</p>
    </div>
    <div class="service">
      <h4>Commercial Projects</h4>
      <p class="small">Design and implementation for shops, offices, and agricultural setups.</p>
    </div>
  </div>
</section>

<section id="gallery">
  <h3>Gallery</h3>
  <div class="grid gallery">
    <!-- Replace placeholders with real project images in assets/gallery/ -->
    <img src="assets/gallery1.jpg" alt="Project 1">
    <img src="assets/gallery2.jpg" alt="Project 2">
    <img src="assets/gallery3.jpg" alt="Project 3">
    <img src="assets/gallery4.jpg" alt="Project 4">
  </div>
</section>

<section id="products">
  <h3>Products (For Sale)</h3>
  <div class="grid products">
    <div class="item">
      <h4>Solar Panel — 300W</h4>
      <p class="small">High-efficiency monocrystalline panel. Warranty options available.</p>
    </div>
    <div class="item">
      <h4>Battery — 12V 200Ah</h4>
      <p class="small">Deep-cycle tubular battery for reliable energy storage.</p>
    </div>
    <div class="item">
      <h4>Hybrid Inverter 3kVA</h4>
      <p class="small">Supports PV input, battery charging and grid synchronization.</p>
    </div>
  </div>
</section>

<section id="reviews">
  <h3>Customer Reviews</h3>
  <div class="grid reviews">
    <div class="review">
      <strong>Fatima A.</strong>
      <p class="small">"Quick installation and great workmanship — our house now runs on solar most hours of the day."</p>
    </div>
    <div class="review">
      <strong>Musa K.</strong>
      <p class="small">"Very professional and they fixed our inverter the same day. Highly recommended."</p>
    </div>
  </div>
</section>

<section id="contact">
  <h3>Contact Us</h3>
  <div style="display:grid;grid-template-columns:1fr 360px;gap:20px">
    <div>
      <form id="contactForm" onsubmit="handleContact(event)">
        <input type="text" id="name" placeholder="Your name" required />
        <input type="tel" id="phone" placeholder="Phone number" required />
        <input type="email" id="email" placeholder="Email (optional)" />
        <select id="service">
          <option value="">Select a service</option>
          <option>Solar Installation</option>
          <option>Maintenance</option>
          <option>Electrical Work</option>
          <option>Product Inquiry</option>
        </select>
        <textarea id="message" rows="5" placeholder="Describe your request"></textarea>
        <button class="btn btn-call" type="submit">Request Quote</button>
      </form>
    </div>

    <aside>
      <div class="card">
        <strong>Visit Us</strong>
        <p class="small">4E Jajeri Street, Misau</p>
        <p class="small">Phone: <a href="tel:+2348105080472">+234 810 508 0472</a></p>
        <p class="small">Working Hours: Mon - Sat, 8:00 — 18:00</p>
      </div>
      <div class="card">
        <strong>Quick Chat</strong>
        <p class="small">Click the green WhatsApp button at the bottom-right to start a chat now.</p>
      </div>
    </aside>
  </div>
</section>

  </main>  <footer>
    <div style="flex:1">
      <img src="assets/logo.png" alt="logo" style="height:44px;display:block;margin-bottom:12px">
      <div class="small">SIMASTAR TECHNOLOGIES — 4E Jajeri Street, Misau</div>
      <div class="small">Phone: <a href="tel:+2348105080472" style="color:var(--green)">+234 810 508 0472</a></div>
    </div>
    <div style="min-width:220px">
      <strong>Services</strong>
      <ul class="small">
        <li>Solar Installation</li>
        <li>Electrical Works</li>
        <li>Maintenance & Repairs</li>
      </ul>
    </div>
    <div style="min-width:220px">
      <strong>Follow Us</strong>
      <p class="small">(Add social links here)</p>
    </div>
  </footer>  <a class="whatsapp-float" href="https://wa.me/2348105080472" target="_blank" aria-label="Chat on WhatsApp">
    <svg width="26" height="26" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M20.52 3.48A11.95 11.95 0 0012 0C5.37 0 0 5.37 0 12c0 2.12.56 4.16 1.61 5.95L0 24l6.31-1.63A11.94 11.94 0 0012 24c6.63 0 12-5.37 12-12 0-3.2-1.25-6.18-3.48-8.52zM12 21.5c-1.02 0-2.02-.14-2.98-.41l-.21-.06-3.74.97.98-3.63-.06-.22C5.14 16.02 5 14.52 5 13c0-3.86 3.14-7 7-7s7 3.14 7 7c0 3.86-3.14 7-7 7z" fill="#fff"/></svg>
  </a>  <script>
    function openWhatsApp(){
      // opens WhatsApp chat with number and a default message
      const number = '2348105080472';
      const text = encodeURIComponent('Hello SIMASTAR TECHNOLOGIES, I would like a quote for...');
      window.open('https://wa.me/' + number + '?text=' + text, '_blank');
    }

    function handleContact(e){
      e.preventDefault();
      const name = document.getElementById('name').value;
      const phone = document.getElementById('phone').value;
      const service = document.getElementById('service').value;
      const message = document.getElementById('message').value;
      // For a simple site, we forward to WhatsApp with prefilled message
      const full = encodeURIComponent(`Name: ${name}\nPhone: ${phone}\nService: ${service}\nMessage: ${message}`);
      window.open('https://wa.me/2348105080472?text=' + full, '_blank');
    }

    // Smooth scroll for nav links
    document.querySelectorAll('a.navlink').forEach(a=>{
      a.addEventListener('click', e=>{
        e.preventDefault();
        const id = a.getAttribute('href').substring(1);
        const el = document.getElementById(id);
        if(el) el.scrollIntoView({behavior:'smooth',block:'start'});
      })
    })
  </script></body>
</html>
