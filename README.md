[portfolio.html](https://github.com/user-attachments/files/28917277/portfolio.html)# Trabalho-final

[Uploadin<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Eduardo Bernardo · Portfólio</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=DM+Mono:wght@400;500&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --bg:        #0C0F14;
    --surface:   #13171E;
    --border:    #1E2530;
    --muted:     #3A4455;
    --text-dim:  #7A8BA0;
    --text:      #C8D6E8;
    --text-hi:   #EEF4FF;
    --accent:    #4F8EF7;
    --accent2:   #7B5CF0;
    --accent3:   #00D4AA;
    --glow:      rgba(79,142,247,0.18);
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'Inter', sans-serif;
    font-size: 16px;
    line-height: 1.7;
    overflow-x: hidden;
  }

  /* ─── NOISE OVERLAY ─── */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events: none;
    z-index: 0;
    opacity: 0.4;
  }

  /* ─── NAV ─── */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1.2rem 3rem;
    background: rgba(12,15,20,0.85);
    backdrop-filter: blur(16px);
    border-bottom: 1px solid var(--border);
  }

  .nav-logo {
    font-family: 'DM Mono', monospace;
    font-size: 0.85rem;
    color: var(--accent);
    letter-spacing: 0.08em;
    text-decoration: none;
  }

  .nav-links {
    display: flex;
    gap: 2rem;
    list-style: none;
  }

  .nav-links a {
    font-family: 'DM Mono', monospace;
    font-size: 0.75rem;
    color: var(--text-dim);
    text-decoration: none;
    letter-spacing: 0.06em;
    transition: color 0.2s;
  }

  .nav-links a:hover { color: var(--text-hi); }

  /* ─── HERO ─── */
  #hero {
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
    padding: 6rem 2rem 4rem;
    text-align: center;
  }

  .hero-glow {
    position: absolute;
    width: 700px;
    height: 700px;
    border-radius: 50%;
    background: radial-gradient(ellipse at center, rgba(79,142,247,0.12) 0%, transparent 70%);
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    pointer-events: none;
  }

  .hero-glow-2 {
    position: absolute;
    width: 400px;
    height: 400px;
    border-radius: 50%;
    background: radial-gradient(ellipse at center, rgba(123,92,240,0.1) 0%, transparent 70%);
    top: 35%; left: 60%;
    transform: translate(-50%, -50%);
    pointer-events: none;
  }

  .hero-inner { position: relative; z-index: 1; max-width: 780px; }

  .hero-eyebrow {
    font-family: 'DM Mono', monospace;
    font-size: 0.75rem;
    color: var(--accent);
    letter-spacing: 0.18em;
    text-transform: uppercase;
    margin-bottom: 1.5rem;
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
  }

  .hero-eyebrow::before, .hero-eyebrow::after {
    content: '';
    display: block;
    width: 28px;
    height: 1px;
    background: var(--accent);
    opacity: 0.6;
  }

  h1 {
    font-family: 'DM Serif Display', serif;
    font-size: clamp(3rem, 8vw, 6rem);
    line-height: 1.05;
    color: var(--text-hi);
    letter-spacing: -0.02em;
    margin-bottom: 0.3em;
  }

  h1 em {
    font-style: italic;
    background: linear-gradient(135deg, var(--accent) 0%, var(--accent2) 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .hero-subtitle {
    font-size: 1.1rem;
    color: var(--text-dim);
    max-width: 520px;
    margin: 1.5rem auto 2.5rem;
    font-weight: 300;
  }

  .hero-ctas {
    display: flex;
    gap: 1rem;
    justify-content: center;
    flex-wrap: wrap;
  }

  .btn {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.75rem 1.75rem;
    border-radius: 8px;
    font-size: 0.875rem;
    font-weight: 500;
    text-decoration: none;
    transition: all 0.2s;
    cursor: pointer;
    border: none;
  }

  .btn-primary {
    background: var(--accent);
    color: #fff;
  }

  .btn-primary:hover {
    background: #3a7ef0;
    transform: translateY(-1px);
    box-shadow: 0 8px 24px rgba(79,142,247,0.35);
  }

  .btn-ghost {
    background: transparent;
    color: var(--text);
    border: 1px solid var(--border);
  }

  .btn-ghost:hover {
    border-color: var(--accent);
    color: var(--accent);
    transform: translateY(-1px);
  }

  /* ─── SCROLL INDICATOR ─── */
  .scroll-hint {
    position: absolute;
    bottom: 2.5rem;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
    color: var(--muted);
    font-family: 'DM Mono', monospace;
    font-size: 0.65rem;
    letter-spacing: 0.12em;
    animation: bounce 2.2s ease-in-out infinite;
  }

  .scroll-hint svg { width: 16px; opacity: 0.5; }

  @keyframes bounce {
    0%, 100% { transform: translateX(-50%) translateY(0); }
    50% { transform: translateX(-50%) translateY(6px); }
  }

  /* ─── SECTIONS ─── */
  section {
    padding: 7rem 2rem;
    position: relative;
    z-index: 1;
  }

  .container {
    max-width: 960px;
    margin: 0 auto;
  }

  .section-label {
    font-family: 'DM Mono', monospace;
    font-size: 0.7rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--accent);
    margin-bottom: 1rem;
  }

  h2 {
    font-family: 'DM Serif Display', serif;
    font-size: clamp(2rem, 4vw, 3rem);
    color: var(--text-hi);
    line-height: 1.1;
    margin-bottom: 2.5rem;
  }

  /* ─── SOBRE ─── */
  #sobre .grid {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 1.5rem;
    margin-top: 3rem;
  }

  .card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 1.75rem;
    transition: border-color 0.25s, transform 0.25s;
  }

  .card:hover {
    border-color: var(--accent);
    transform: translateY(-3px);
  }

  .card-icon {
    font-size: 1.5rem;
    margin-bottom: 0.75rem;
    display: block;
  }

  .card h3 {
    font-size: 0.85rem;
    font-weight: 600;
    color: var(--text-hi);
    letter-spacing: 0.04em;
    margin-bottom: 0.5rem;
    text-transform: uppercase;
  }

  .card p {
    font-size: 0.9rem;
    color: var(--text-dim);
    line-height: 1.6;
  }

  /* ─── APRESENTAÇÃO ─── */
  #apresentacao { background: var(--surface); border-top: 1px solid var(--border); border-bottom: 1px solid var(--border); }

  .pres-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.5rem;
    margin-top: 2rem;
  }

  .pres-card {
    background: var(--bg);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 2rem 1.75rem;
    transition: border-color 0.25s, transform 0.25s;
    position: relative;
    overflow: hidden;
  }

  .pres-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 2px;
    opacity: 0;
    transition: opacity 0.25s;
  }

  .pres-card.yt::before { background: #ff4444; }
  .pres-card.slides::before { background: var(--accent2); }
  .pres-card.cv::before { background: var(--accent3); }

  .pres-card:hover { transform: translateY(-3px); }
  .pres-card:hover::before { opacity: 1; }
  .pres-card:hover.yt { border-color: #ff4444; }
  .pres-card:hover.slides { border-color: var(--accent2); }
  .pres-card:hover.cv { border-color: var(--accent3); }

  .pres-tag {
    font-family: 'DM Mono', monospace;
    font-size: 0.65rem;
    letter-spacing: 0.16em;
    text-transform: uppercase;
    margin-bottom: 1rem;
    padding: 0.3rem 0.6rem;
    border-radius: 4px;
    display: inline-block;
  }

  .pres-card.yt .pres-tag { color: #ff4444; background: rgba(255,68,68,0.1); }
  .pres-card.slides .pres-tag { color: var(--accent2); background: rgba(123,92,240,0.1); }
  .pres-card.cv .pres-tag { color: var(--accent3); background: rgba(0,212,170,0.1); }

  .pres-card h3 {
    font-family: 'DM Serif Display', serif;
    font-size: 1.25rem;
    color: var(--text-hi);
    margin-bottom: 0.75rem;
    line-height: 1.25;
  }

  .pres-card p { font-size: 0.875rem; color: var(--text-dim); margin-bottom: 1.5rem; }

  .pres-link {
    font-family: 'DM Mono', monospace;
    font-size: 0.75rem;
    text-decoration: none;
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
    transition: gap 0.2s;
  }

  .pres-card.yt .pres-link { color: #ff4444; }
  .pres-card.slides .pres-link { color: var(--accent2); }
  .pres-card.cv .pres-link { color: var(--accent3); }
  .pres-link:hover { gap: 0.7rem; }

  /* ─── HABILIDADES ─── */
  #habilidades .skills-list {
    display: flex;
    flex-direction: column;
    gap: 1.25rem;
    margin-top: 2rem;
  }

  .skill-row {
    display: grid;
    grid-template-columns: 140px 1fr 40px;
    align-items: center;
    gap: 1rem;
  }

  .skill-name {
    font-size: 0.875rem;
    color: var(--text);
    font-weight: 500;
  }

  .skill-bar-bg {
    height: 4px;
    background: var(--border);
    border-radius: 2px;
    overflow: hidden;
  }

  .skill-bar-fill {
    height: 100%;
    border-radius: 2px;
    background: linear-gradient(90deg, var(--accent), var(--accent2));
    width: 0%;
    transition: width 1.2s cubic-bezier(0.22, 1, 0.36, 1);
  }

  .skill-pct {
    font-family: 'DM Mono', monospace;
    font-size: 0.7rem;
    color: var(--text-dim);
    text-align: right;
  }

  .skills-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 0.6rem;
    margin-top: 3rem;
  }

  .tag {
    font-family: 'DM Mono', monospace;
    font-size: 0.72rem;
    padding: 0.35rem 0.75rem;
    border: 1px solid var(--border);
    border-radius: 100px;
    color: var(--text-dim);
    letter-spacing: 0.04em;
    transition: all 0.2s;
  }

  .tag:hover {
    border-color: var(--accent);
    color: var(--accent);
  }

  /* ─── CONTATO ─── */
  #contato { background: var(--surface); border-top: 1px solid var(--border); }

  .contact-wrap {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 5rem;
    align-items: start;
    margin-top: 2rem;
  }

  .contact-info p {
    color: var(--text-dim);
    max-width: 380px;
    margin-bottom: 2rem;
    font-size: 0.95rem;
  }

  .social-links {
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }

  .social-link {
    display: inline-flex;
    align-items: center;
    gap: 0.75rem;
    text-decoration: none;
    color: var(--text);
    font-size: 0.9rem;
    padding: 0.75rem 1rem;
    border: 1px solid var(--border);
    border-radius: 8px;
    transition: all 0.2s;
    background: var(--bg);
  }

  .social-link:hover {
    border-color: var(--accent);
    color: var(--accent);
    transform: translateX(4px);
  }

  .social-icon {
    font-size: 1rem;
    width: 20px;
    text-align: center;
  }

  .contact-form-area {
    background: var(--bg);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 2rem;
  }

  .form-group { margin-bottom: 1.25rem; }

  .form-group label {
    display: block;
    font-family: 'DM Mono', monospace;
    font-size: 0.7rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--text-dim);
    margin-bottom: 0.5rem;
  }

  .form-group input,
  .form-group textarea {
    width: 100%;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.75rem 1rem;
    font-family: 'Inter', sans-serif;
    font-size: 0.9rem;
    color: var(--text-hi);
    outline: none;
    transition: border-color 0.2s;
    resize: none;
  }

  .form-group input:focus,
  .form-group textarea:focus {
    border-color: var(--accent);
  }

  .form-group input::placeholder,
  .form-group textarea::placeholder {
    color: var(--muted);
  }

  /* ─── FOOTER ─── */
  footer {
    padding: 2rem 3rem;
    border-top: 1px solid var(--border);
    display: flex;
    justify-content: space-between;
    align-items: center;
    position: relative;
    z-index: 1;
  }

  footer p {
    font-family: 'DM Mono', monospace;
    font-size: 0.7rem;
    color: var(--muted);
    letter-spacing: 0.06em;
  }

  footer a { color: var(--accent); text-decoration: none; }

  /* ─── DIVIDER ─── */
  .divider {
    width: 100%;
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--border), transparent);
    margin: 0 auto;
  }

  /* ─── ANIMATIONS ─── */
  .fade-up {
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 0.6s ease, transform 0.6s ease;
  }

  .fade-up.visible {
    opacity: 1;
    transform: translateY(0);
  }

  /* ─── MOBILE ─── */
  @media (max-width: 768px) {
    nav { padding: 1rem 1.25rem; }
    .nav-links { gap: 1rem; }
    .nav-links a { font-size: 0.7rem; }
    section { padding: 5rem 1.25rem; }
    #sobre .grid { grid-template-columns: 1fr; }
    .pres-grid { grid-template-columns: 1fr; }
    .skill-row { grid-template-columns: 110px 1fr 36px; }
    .contact-wrap { grid-template-columns: 1fr; gap: 2.5rem; }
    footer { flex-direction: column; gap: 0.5rem; text-align: center; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <a href="#hero" class="nav-logo">EB.dev</a>
  <ul class="nav-links">
    <li><a href="#sobre">sobre</a></li>
    <li><a href="#habilidades">habilidades</a></li>
    <li><a href="#contato">contato</a></li>
  </ul>
</nav>

<!-- HERO -->
<section id="hero">
  <div class="hero-glow"></div>
  <div class="hero-glow-2"></div>
  <div class="hero-inner">
    <div class="hero-eyebrow">Bem-vindo ao meu portfólio</div>
    <h1>Eduardo<br><em>Bernardo.</em></h1>
    <p class="hero-subtitle">Estudante apaixonado por tecnologia. Explorando ideias, criando soluções e construindo um futuro.</p>
    <div class="hero-ctas">
      <a href="#habilidades" class="btn btn-primary">↓ Ver Habilidades</a>
      <a href="#contato" class="btn btn-ghost">✉ Contato</a>
    </div>
  </div>
  <div class="scroll-hint">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 5v14M5 12l7 7 7-7"/></svg>
    scroll
  </div>
</section>

<!-- SOBRE -->
<section id="sobre">
  <div class="container">
    <p class="section-label fade-up">01 — sobre mim</p>
    <h2 class="fade-up">Quem sou eu</h2>
    <div class="grid">
      <div class="card fade-up">
        <span class="card-icon">🎓</span>
        <h3>Formação</h3>
        <p>Estudante de Ciência da Computação no CEUB. Foco em aprendizado contínuo e desenvolvimento de habilidades técnicas e criativas.</p>
      </div>
      <div class="card fade-up">
        <span class="card-icon">🚀</span>
        <h3>Objetivos</h3>
        <p>Busco oportunidades na área de tecnologia, contribuindo com criatividade, rigor técnico e espírito colaborativo.</p>
      </div>
      <div class="card fade-up">
        <span class="card-icon">💡</span>
        <h3>Interesses</h3>
        <p>Tecnologia, inovação e desenvolvimento web. Sempre explorando novas perspectivas e desafios do mundo digital.</p>
      </div>
    </div>
  </div>
</section>



<div class="divider"></div>

<!-- HABILIDADES -->
<section id="habilidades">
  <div class="container">
    <p class="section-label fade-up">02 — habilidades</p>
    <h2 class="fade-up">O que sei fazer</h2>
    <div class="skills-list fade-up" id="skillsList">
      <div class="skill-row" data-pct="75">
        <span class="skill-name">HTML & CSS</span>
        <div class="skill-bar-bg"><div class="skill-bar-fill"></div></div>
        <span class="skill-pct">75%</span>
      </div>
      <div class="skill-row" data-pct="70">
        <span class="skill-name">Python</span>
        <div class="skill-bar-bg"><div class="skill-bar-fill"></div></div>
        <span class="skill-pct">70%</span>
      </div>
      <div class="skill-row" data-pct="75">
        <span class="skill-name">Design Web</span>
        <div class="skill-bar-bg"><div class="skill-bar-fill"></div></div>
        <span class="skill-pct">75%</span>
      </div>
      <div class="skill-row" data-pct="65">
        <span class="skill-name">Git & GitHub</span>
        <div class="skill-bar-bg"><div class="skill-bar-fill"></div></div>
        <span class="skill-pct">65%</span>
      </div>
      <div class="skill-row" data-pct="70">
        <span class="skill-name">Responsividade</span>
        <div class="skill-bar-bg"><div class="skill-bar-fill"></div></div>
        <span class="skill-pct">70%</span>
      </div>
    </div>
    <div class="skills-tags fade-up">
      <span class="tag">HTML5</span>
      <span class="tag">CSS3</span>
      <span class="tag">Python</span>
      <span class="tag">Git</span>
      <span class="tag">GitHub</span>
      <span class="tag">Design Responsivo</span>
      <span class="tag">UI/UX</span>
      <span class="tag">Google Workspace</span>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- CONTATO -->
<section id="contato">
  <div class="container">
    <p class="section-label fade-up">03 — contato</p>
    <h2 class="fade-up">Vamos conversar?</h2>
    <div class="contact-wrap">
      <div class="contact-info fade-up">
        <p>Estou aberto a oportunidades, parcerias e trocas de experiências. Envie uma mensagem!</p>
        <div class="social-links">
          <a href="mailto:eduardobdias08@gmail.com" class="social-link">
            <span class="social-icon">✉</span>
            <span>eduardobdias08@gmail.com</span>
          </a>
        </div>
      </div>
      <div class="contact-form-area fade-up">
        <div class="form-group">
          <label>Nome</label>
          <input type="text" placeholder="Seu nome completo">
        </div>
        <div class="form-group">
          <label>E-mail</label>
          <input type="email" placeholder="seu@email.com">
        </div>
        <div class="form-group">
          <label>Mensagem</label>
          <textarea rows="4" placeholder="Olá Eduardo, gostaria de..."></textarea>
        </div>
        <a href="mailto:eduardobdias08@gmail.com" class="btn btn-primary" style="width:100%;justify-content:center;">Enviar mensagem →</a>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <p>© 2025 Eduardo Bernardo · Feito com HTML, CSS & ❤️</p>
  <p>Hospedado no <a href="https://github.com/Dudsdsds" target="_blank">GitHub</a></p>
</footer>

<script>
  // Fade-up on scroll
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.classList.add('visible');
        // Animate skill bars when visible
        if (e.target.id === 'skillsList' || e.target.closest('#skillsList')) {
          document.querySelectorAll('.skill-row').forEach(row => {
            const pct = row.dataset.pct;
            row.querySelector('.skill-bar-fill').style.width = pct + '%';
          });
        }
      }
    });
  }, { threshold: 0.15 });

  document.querySelectorAll('.fade-up').forEach(el => observer.observe(el));

  // Animate skill bars when section is visible
  const skillSection = document.querySelector('#habilidades');
  const skillObserver = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        setTimeout(() => {
          document.querySelectorAll('.skill-row').forEach(row => {
            const pct = row.dataset.pct;
            row.querySelector('.skill-bar-fill').style.width = pct + '%';
          });
        }, 300);
      }
    });
  }, { threshold: 0.3 });

  skillObserver.observe(skillSection);

  // Smooth active nav
  const sections = document.querySelectorAll('section[id]');
  const navLinks = document.querySelectorAll('.nav-links a');

  window.addEventListener('scroll', () => {
    let current = '';
    sections.forEach(s => {
      if (window.scrollY >= s.offsetTop - 200) current = s.id;
    });
    navLinks.forEach(a => {
      a.style.color = a.getAttribute('href') === '#' + current ? 'var(--text-hi)' : '';
    });
  });
</script>

</body>
</html>
g portfolio.html…]()
