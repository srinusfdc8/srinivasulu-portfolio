<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Srinivasulu CH | Salesforce Developer & Administrator</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300&display=swap" rel="stylesheet">
<style>
  :root {
    --sf-blue: #00A1E0;
    --sf-dark: #032D60;
    --sf-mid: #0176D3;
    --sf-light: #E8F4FD;
    --sf-gold: #FFB75D;
    --sf-green: #2E844A;
    --bg: #050E1A;
    --bg2: #0A1929;
    --bg3: #0D2137;
    --text: #E8F4FD;
    --text-muted: #8BAFC8;
    --border: rgba(0,161,224,0.15);
    --card: rgba(13,33,55,0.8);
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--bg);
    color: var(--text);
    overflow-x: hidden;
    cursor: none;
  }

  /* Custom cursor */
  .cursor {
    width: 12px; height: 12px;
    background: var(--sf-blue);
    border-radius: 50%;
    position: fixed; pointer-events: none; z-index: 9999;
    transform: translate(-50%,-50%);
    transition: transform 0.1s, width 0.2s, height 0.2s;
    mix-blend-mode: screen;
  }
  .cursor-ring {
    width: 36px; height: 36px;
    border: 1px solid rgba(0,161,224,0.4);
    border-radius: 50%;
    position: fixed; pointer-events: none; z-index: 9998;
    transform: translate(-50%,-50%);
    transition: transform 0.15s ease-out, width 0.2s, height 0.2s;
  }

  /* Grid background */
  body::before {
    content: '';
    position: fixed; inset: 0; z-index: 0;
    background-image:
      linear-gradient(rgba(0,161,224,0.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(0,161,224,0.04) 1px, transparent 1px);
    background-size: 60px 60px;
    pointer-events: none;
  }

  /* Glow orbs */
  .orb {
    position: fixed; border-radius: 50%; filter: blur(80px);
    pointer-events: none; z-index: 0;
  }
  .orb1 { width: 500px; height: 500px; top: -150px; right: -100px; background: rgba(0,161,224,0.08); }
  .orb2 { width: 400px; height: 400px; bottom: 10%; left: -100px; background: rgba(1,118,211,0.06); }

  /* Nav */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    display: flex; align-items: center; justify-content: space-between;
    padding: 1.2rem 5%;
    background: rgba(5,14,26,0.85);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid var(--border);
  }
  .nav-logo {
    font-family: 'Syne', sans-serif;
    font-weight: 800; font-size: 1.3rem;
    color: var(--sf-blue); letter-spacing: -0.5px;
  }
  .nav-logo span { color: var(--text); }
  .nav-links { display: flex; gap: 2rem; list-style: none; }
  .nav-links a {
    color: var(--text-muted); text-decoration: none;
    font-size: 0.9rem; font-weight: 400;
    transition: color 0.2s;
  }
  .nav-links a:hover { color: var(--sf-blue); }
  .nav-cta {
    padding: 0.5rem 1.2rem;
    border: 1px solid var(--sf-blue);
    border-radius: 4px;
    color: var(--sf-blue) !important;
    font-weight: 500 !important;
    transition: background 0.2s !important;
  }
  .nav-cta:hover { background: rgba(0,161,224,0.1) !important; }

  /* Sections */
  section { position: relative; z-index: 1; }

  /* Hero */
  #hero {
    min-height: 100vh;
    display: flex; flex-direction: column;
    justify-content: center; align-items: flex-start;
    padding: 8rem 8% 4rem;
  }
  .hero-tag {
    display: inline-flex; align-items: center; gap: 8px;
    background: rgba(0,161,224,0.1);
    border: 1px solid rgba(0,161,224,0.25);
    border-radius: 100px;
    padding: 0.35rem 1rem;
    font-size: 0.8rem; color: var(--sf-blue);
    margin-bottom: 2rem;
    animation: fadeUp 0.6s ease both;
  }
  .hero-tag::before {
    content: ''; width: 7px; height: 7px;
    background: var(--sf-blue); border-radius: 50%;
    animation: pulse 2s infinite;
  }
  @keyframes pulse {
    0%, 100% { opacity: 1; transform: scale(1); }
    50% { opacity: 0.5; transform: scale(0.8); }
  }
  .hero-name {
    font-family: 'Syne', sans-serif;
    font-weight: 800; font-size: clamp(3rem, 7vw, 6rem);
    line-height: 1.0; letter-spacing: -2px;
    animation: fadeUp 0.6s 0.1s ease both;
  }
  .hero-name .blue { color: var(--sf-blue); }
  .hero-title {
    font-size: clamp(1rem, 2.5vw, 1.4rem);
    color: var(--text-muted); margin-top: 1.2rem;
    font-weight: 300; letter-spacing: 0.5px;
    animation: fadeUp 0.6s 0.2s ease both;
  }
  .hero-title strong { color: var(--text); font-weight: 500; }
  .hero-desc {
    max-width: 600px; margin-top: 1.5rem;
    font-size: 1rem; line-height: 1.8;
    color: var(--text-muted);
    animation: fadeUp 0.6s 0.3s ease both;
  }
  .hero-actions {
    display: flex; gap: 1rem; margin-top: 2.5rem;
    animation: fadeUp 0.6s 0.4s ease both;
  }
  .btn-primary {
    padding: 0.8rem 2rem;
    background: var(--sf-blue);
    color: #fff; border: none;
    border-radius: 4px; font-family: 'DM Sans', sans-serif;
    font-size: 0.95rem; font-weight: 500;
    cursor: pointer; text-decoration: none;
    transition: background 0.2s, transform 0.2s;
    display: inline-block;
  }
  .btn-primary:hover { background: #0085bb; transform: translateY(-2px); }
  .btn-outline {
    padding: 0.8rem 2rem;
    background: transparent;
    color: var(--text); border: 1px solid rgba(255,255,255,0.2);
    border-radius: 4px; font-family: 'DM Sans', sans-serif;
    font-size: 0.95rem; font-weight: 500;
    cursor: pointer; text-decoration: none;
    transition: border-color 0.2s, transform 0.2s;
    display: inline-block;
  }
  .btn-outline:hover { border-color: var(--sf-blue); color: var(--sf-blue); transform: translateY(-2px); }

  .hero-stats {
    display: flex; gap: 3rem; margin-top: 4rem;
    padding-top: 2.5rem;
    border-top: 1px solid var(--border);
    animation: fadeUp 0.6s 0.5s ease both;
  }
  .stat-num {
    font-family: 'Syne', sans-serif;
    font-size: 2.5rem; font-weight: 800;
    color: var(--sf-blue); line-height: 1;
  }
  .stat-label { font-size: 0.8rem; color: var(--text-muted); margin-top: 4px; }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(24px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /* Section styles */
  .section-pad { padding: 6rem 8%; }
  .section-label {
    font-size: 0.75rem; font-weight: 500;
    color: var(--sf-blue); letter-spacing: 3px;
    text-transform: uppercase; margin-bottom: 0.8rem;
  }
  .section-title {
    font-family: 'Syne', sans-serif;
    font-weight: 700; font-size: clamp(2rem, 4vw, 3rem);
    letter-spacing: -1px; margin-bottom: 3rem;
  }
  .section-title span { color: var(--sf-blue); }

  /* Certs strip */
  #certs-strip {
    background: var(--bg2);
    border-top: 1px solid var(--border);
    border-bottom: 1px solid var(--border);
    padding: 1.5rem 8%;
    overflow: hidden;
  }
  .certs-inner {
    display: flex; gap: 3rem; align-items: center;
    animation: scroll 20s linear infinite;
    white-space: nowrap;
  }
  @keyframes scroll {
    from { transform: translateX(0); }
    to { transform: translateX(-50%); }
  }
  .cert-item {
    display: inline-flex; align-items: center; gap: 10px;
    font-size: 0.85rem; font-weight: 500; color: var(--text-muted);
    flex-shrink: 0;
  }
  .cert-dot { width: 8px; height: 8px; background: var(--sf-gold); border-radius: 50%; flex-shrink: 0; }

  /* About */
  #about .about-grid {
    display: grid; grid-template-columns: 1fr 1fr; gap: 5rem; align-items: center;
  }
  .about-img-area {
    position: relative;
  }
  .about-img-box {
    width: 100%; aspect-ratio: 4/5;
    background: linear-gradient(135deg, var(--bg3) 0%, var(--bg2) 100%);
    border: 1px solid var(--border);
    border-radius: 8px;
    display: flex; align-items: center; justify-content: center;
    overflow: hidden; position: relative;
  }
  .about-img-box svg { width: 60%; opacity: 0.15; }
  .about-initials {
    position: absolute;
    font-family: 'Syne', sans-serif;
    font-size: 8rem; font-weight: 800;
    color: rgba(0,161,224,0.12);
    letter-spacing: -5px;
  }
  .about-badge {
    position: absolute; bottom: -20px; right: -20px;
    background: var(--sf-blue);
    border-radius: 8px; padding: 1rem 1.5rem;
  }
  .about-badge .num {
    font-family: 'Syne', sans-serif;
    font-size: 2rem; font-weight: 800; color: #fff; line-height: 1;
  }
  .about-badge .lbl { font-size: 0.75rem; color: rgba(255,255,255,0.8); }
  .about-text p { color: var(--text-muted); line-height: 1.9; margin-bottom: 1.2rem; }
  .about-text p strong { color: var(--text); }

  /* Skills */
  #skills { background: var(--bg2); }
  .skills-grid {
    display: grid; grid-template-columns: repeat(3, 1fr); gap: 1.5rem;
  }
  .skill-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 1.5rem 1.8rem;
    transition: border-color 0.25s, transform 0.25s;
  }
  .skill-card:hover { border-color: rgba(0,161,224,0.4); transform: translateY(-4px); }
  .skill-card-icon {
    width: 42px; height: 42px;
    background: rgba(0,161,224,0.12);
    border-radius: 8px;
    display: flex; align-items: center; justify-content: center;
    margin-bottom: 1rem;
    font-size: 1.2rem;
  }
  .skill-card h3 {
    font-family: 'Syne', sans-serif;
    font-size: 1rem; font-weight: 600;
    margin-bottom: 0.8rem;
  }
  .skill-tags { display: flex; flex-wrap: wrap; gap: 6px; }
  .tag {
    font-size: 0.75rem; padding: 3px 10px;
    background: rgba(0,161,224,0.08);
    border: 1px solid rgba(0,161,224,0.18);
    border-radius: 100px; color: var(--text-muted);
  }

  /* Experience */
  .exp-timeline { position: relative; padding-left: 2rem; }
  .exp-timeline::before {
    content: '';
    position: absolute; left: 0; top: 8px; bottom: 8px;
    width: 1px; background: var(--border);
  }
  .exp-item { position: relative; margin-bottom: 3rem; }
  .exp-item::before {
    content: '';
    position: absolute; left: -2.4rem; top: 8px;
    width: 10px; height: 10px; border-radius: 50%;
    background: var(--sf-blue);
    border: 2px solid var(--bg);
  }
  .exp-period {
    font-size: 0.78rem; color: var(--sf-blue);
    font-weight: 500; letter-spacing: 1px;
    margin-bottom: 0.4rem;
  }
  .exp-role {
    font-family: 'Syne', sans-serif;
    font-size: 1.2rem; font-weight: 700; margin-bottom: 0.2rem;
  }
  .exp-company {
    font-size: 0.9rem; color: var(--text-muted);
    margin-bottom: 1rem;
  }
  .exp-list { list-style: none; }
  .exp-list li {
    font-size: 0.9rem; color: var(--text-muted);
    line-height: 1.7; padding: 0.3rem 0;
    padding-left: 1rem; position: relative;
  }
  .exp-list li::before {
    content: '→'; position: absolute; left: 0;
    color: var(--sf-blue); font-size: 0.8rem;
  }

  /* Projects */
  #projects { background: var(--bg2); }
  .projects-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; }
  .project-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 8px; padding: 2rem;
    transition: border-color 0.25s, transform 0.25s;
    position: relative; overflow: hidden;
  }
  .project-card::after {
    content: '';
    position: absolute; top: 0; left: 0; right: 0;
    height: 2px; background: var(--sf-blue);
    transform: scaleX(0); transform-origin: left;
    transition: transform 0.3s;
  }
  .project-card:hover { border-color: rgba(0,161,224,0.35); transform: translateY(-4px); }
  .project-card:hover::after { transform: scaleX(1); }
  .project-type {
    font-size: 0.72rem; font-weight: 500;
    color: var(--sf-blue); letter-spacing: 2px;
    text-transform: uppercase; margin-bottom: 0.8rem;
  }
  .project-card h3 {
    font-family: 'Syne', sans-serif;
    font-size: 1.3rem; font-weight: 700; margin-bottom: 0.8rem;
  }
  .project-card p { font-size: 0.9rem; color: var(--text-muted); line-height: 1.8; margin-bottom: 1.2rem; }
  .project-tech { display: flex; flex-wrap: wrap; gap: 6px; }

  /* Certifications */
  .certs-grid { display: grid; grid-template-columns: repeat(5, 1fr); gap: 1rem; }
  .cert-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 8px; padding: 1.5rem 1rem;
    text-align: center;
    transition: border-color 0.25s, transform 0.25s;
  }
  .cert-card:hover { border-color: rgba(255,183,93,0.4); transform: translateY(-4px); }
  .cert-icon {
    width: 48px; height: 48px; border-radius: 50%;
    background: rgba(255,183,93,0.12);
    display: flex; align-items: center; justify-content: center;
    margin: 0 auto 1rem; font-size: 1.4rem;
  }
  .cert-card h4 {
    font-size: 0.78rem; color: var(--text);
    font-weight: 500; line-height: 1.4;
  }
  .cert-card .issuer { font-size: 0.7rem; color: var(--sf-blue); margin-top: 0.4rem; }

  /* Contact */
  #contact {
    text-align: center;
    padding: 6rem 8%;
  }
  .contact-box {
    max-width: 700px; margin: 0 auto;
    background: var(--bg2);
    border: 1px solid var(--border);
    border-radius: 12px; padding: 4rem;
  }
  .contact-links {
    display: flex; justify-content: center; gap: 1.5rem; margin-top: 2rem; flex-wrap: wrap;
  }
  .contact-link {
    display: flex; align-items: center; gap: 8px;
    padding: 0.7rem 1.5rem;
    border: 1px solid var(--border);
    border-radius: 4px;
    color: var(--text-muted); text-decoration: none;
    font-size: 0.9rem;
    transition: border-color 0.2s, color 0.2s;
  }
  .contact-link:hover { border-color: var(--sf-blue); color: var(--sf-blue); }
  .contact-link .icon { font-size: 1.1rem; }

  /* Footer */
  footer {
    text-align: center; padding: 2rem;
    border-top: 1px solid var(--border);
    font-size: 0.8rem; color: var(--text-muted);
  }

  /* Scroll reveal */
  .reveal { opacity: 0; transform: translateY(30px); transition: opacity 0.6s ease, transform 0.6s ease; }
  .reveal.visible { opacity: 1; transform: translateY(0); }

  @media (max-width: 900px) {
    .nav-links { display: none; }
    #about .about-grid { grid-template-columns: 1fr; }
    .skills-grid { grid-template-columns: 1fr 1fr; }
    .projects-grid { grid-template-columns: 1fr; }
    .certs-grid { grid-template-columns: repeat(2, 1fr); }
    .hero-stats { gap: 2rem; }
  }
</style>
</head>
<body>

<div class="cursor" id="cursor"></div>
<div class="cursor-ring" id="cursorRing"></div>
<div class="orb orb1"></div>
<div class="orb orb2"></div>

<!-- Nav -->
<nav>
  <div class="nav-logo">S<span>rinivasulu</span></div>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#experience">Experience</a></li>
    <li><a href="#projects">Projects</a></li>
    <li><a href="#certifications">Certifications</a></li>
    <li><a href="#contact" class="nav-cta">Contact</a></li>
  </ul>
</nav>

<!-- Hero -->
<section id="hero">
  <div class="hero-tag">Available for new opportunities</div>
  <h1 class="hero-name">Srinivasulu<br><span class="blue">CH</span></h1>
  <p class="hero-title"><strong>Salesforce Developer</strong> & <strong>Administrator</strong> · Chennai, India</p>
  <p class="hero-desc">4+ years building scalable Salesforce solutions across banking, HR, and enterprise platforms. 5× certified, Trailhead Ranger, and hands-on with Apex, LWC, OmniStudio, and AI-powered bots.</p>
  <div class="hero-actions">
    <a href="#contact" class="btn-primary">Get in touch</a>
    <a href="#projects" class="btn-outline">View projects</a>
  </div>
  <div class="hero-stats">
    <div>
      <div class="stat-num">4+</div>
      <div class="stat-label">Years experience</div>
    </div>
    <div>
      <div class="stat-num">5×</div>
      <div class="stat-label">Certified</div>
    </div>
    <div>
      <div class="stat-num">7</div>
      <div class="stat-label">Superbadges</div>
    </div>
    <div>
      <div class="stat-num">2</div>
      <div class="stat-label">Enterprise projects</div>
    </div>
  </div>
</section>

<!-- Certs strip -->
<div id="certs-strip">
  <div class="certs-inner">
    <div class="cert-item"><div class="cert-dot"></div>Salesforce Certified Platform Administrator</div>
    <div class="cert-item"><div class="cert-dot"></div>Salesforce Certified Platform Developer</div>
    <div class="cert-item"><div class="cert-dot"></div>Salesforce Certified App Builder</div>
    <div class="cert-item"><div class="cert-dot"></div>Salesforce Platform Foundations</div>
    <div class="cert-item"><div class="cert-dot"></div>Salesforce AI Specialist</div>
    <div class="cert-item"><div class="cert-dot"></div>Trailhead Ranger · 7 Superbadges</div>
    <div class="cert-item"><div class="cert-dot"></div>Salesforce Certified Platform Administrator</div>
    <div class="cert-item"><div class="cert-dot"></div>Salesforce Certified Platform Developer</div>
    <div class="cert-item"><div class="cert-dot"></div>Salesforce Certified App Builder</div>
    <div class="cert-item"><div class="cert-dot"></div>Salesforce Platform Foundations</div>
    <div class="cert-item"><div class="cert-dot"></div>Salesforce AI Specialist</div>
    <div class="cert-item"><div class="cert-dot"></div>Trailhead Ranger · 7 Superbadges</div>
  </div>
</div>

<!-- About -->
<section id="about" class="section-pad">
  <div class="about-grid">
    <div class="about-img-area reveal">
      <div class="about-img-box">
        <div class="about-initials">SCH</div>
      </div>
      <div class="about-badge">
        <div class="num">500+</div>
        <div class="lbl">LinkedIn connections</div>
      </div>
    </div>
    <div class="about-text reveal">
      <div class="section-label">About me</div>
      <h2 class="section-title">Building the future<br>on <span>Salesforce</span></h2>
      <p>I'm a Salesforce Developer & Administrator with <strong>4+ years of hands-on experience</strong> delivering enterprise-grade CRM solutions on the Force.com platform.</p>
      <p>From designing a <strong>full HRMS application from scratch</strong> at IOPEX Technologies to implementing Salesforce for <strong>Standard Bank of South Africa</strong> — one of Africa's largest banks — I bring deep technical expertise to every project.</p>
      <p>I specialize in <strong>Apex, Lightning Web Components, OmniStudio, REST/Bulk/Metadata APIs</strong>, and intelligent automation with Einstein Bots and Flows. I'm passionate about clean, scalable architectures that solve real business problems.</p>
      <div style="margin-top: 2rem; display: flex; gap: 1rem;">
        <a href="mailto:csrini135@gmail.com" class="btn-primary">csrini135@gmail.com</a>
        <a href="tel:+919701522385" class="btn-outline">+91 9701522385</a>
      </div>
    </div>
  </div>
</section>

<!-- Skills -->
<section id="skills" class="section-pad">
  <div class="section-label reveal">Technical Skills</div>
  <h2 class="section-title reveal">What I work <span>with</span></h2>
  <div class="skills-grid">
    <div class="skill-card reveal">
      <div class="skill-card-icon">⚡</div>
      <h3>Platform & Development</h3>
      <div class="skill-tags">
        <span class="tag">Apex</span>
        <span class="tag">LWC</span>
        <span class="tag">SOQL</span>
        <span class="tag">SOSL</span>
        <span class="tag">Apex Triggers</span>
        <span class="tag">Force.com</span>
        <span class="tag">Salesforce Lightning</span>
      </div>
    </div>
    <div class="skill-card reveal">
      <div class="skill-card-icon">🔧</div>
      <h3>Admin & Configuration</h3>
      <div class="skill-tags">
        <span class="tag">Custom Objects</span>
        <span class="tag">Flows</span>
        <span class="tag">Process Builder</span>
        <span class="tag">Validation Rules</span>
        <span class="tag">Profiles & Roles</span>
        <span class="tag">Permission Sets</span>
        <span class="tag">Approval Processes</span>
      </div>
    </div>
    <div class="skill-card reveal">
      <div class="skill-card-icon">🌐</div>
      <h3>APIs & Integration</h3>
      <div class="skill-tags">
        <span class="tag">REST API</span>
        <span class="tag">Bulk API</span>
        <span class="tag">Metadata API</span>
        <span class="tag">Force.com API</span>
        <span class="tag">Workbench</span>
      </div>
    </div>
    <div class="skill-card reveal">
      <div class="skill-card-icon">🏗️</div>
      <h3>OmniStudio</h3>
      <div class="skill-tags">
        <span class="tag">OmniScript</span>
        <span class="tag">DataMapper</span>
        <span class="tag">FlexCard</span>
        <span class="tag">Integration Procedures</span>
      </div>
    </div>
    <div class="skill-card reveal">
      <div class="skill-card-icon">🤖</div>
      <h3>Service Cloud & AI</h3>
      <div class="skill-tags">
        <span class="tag">Einstein Bots</span>
        <span class="tag">Omni-Channel</span>
        <span class="tag">Case Management</span>
        <span class="tag">Entitlements</span>
        <span class="tag">Email-to-Case</span>
        <span class="tag">SLA Milestones</span>
      </div>
    </div>
    <div class="skill-card reveal">
      <div class="skill-card-icon">🚀</div>
      <h3>Deployment & Data</h3>
      <div class="skill-tags">
        <span class="tag">Copado</span>
        <span class="tag">Change Sets</span>
        <span class="tag">Apex Data Loader</span>
        <span class="tag">Dataloader.io</span>
        <span class="tag">Sandbox</span>
      </div>
    </div>
  </div>
</section>

<!-- Experience -->
<section id="experience" class="section-pad">
  <div class="section-label reveal">Experience</div>
  <h2 class="section-title reveal">Career <span>journey</span></h2>
  <div class="exp-timeline">
    <div class="exp-item reveal">
      <div class="exp-period">NOV 2024 — PRESENT</div>
      <div class="exp-role">Salesforce Administrator & Developer</div>
      <div class="exp-company">IOPEX Technologies · Chennai, India</div>
      <ul class="exp-list">
        <li>Designed & developed a full HRMS application from scratch covering employee management, payroll, attendance, recruitment, and performance appraisals</li>
        <li>Implemented Apex Triggers, Custom Objects, Validation Rules, Flows, and Approval Processes following best practices</li>
        <li>Hands-on with OmniStudio — OmniScript, DataMapper, FlexCard, and Integration Procedures</li>
        <li>Experienced with REST API, Bulk API, and Metadata API for integrations and deployments</li>
        <li>Data migration and cleansing using Apex Data Loader and Dataloader.io</li>
        <li>Prepared Reports and Dashboards; provided training and user support</li>
      </ul>
    </div>
    <div class="exp-item reveal">
      <div class="exp-period">JUL 2021 — JUN 2024</div>
      <div class="exp-role">Software Developer (Salesforce)</div>
      <div class="exp-company">HCL Technologies · Chennai, India</div>
      <ul class="exp-list">
        <li>Worked on Salesforce implementation for Standard Bank of South Africa (SBSA) — largest bank in Africa</li>
        <li>Configured Omni-Channel routing with Supervisor View, case priority routing, Presence Configurations and Status</li>
        <li>Developed Einstein Bots to handle customer interactions and answer frequent queries</li>
        <li>Set up Entitlements & Milestones for first response and resolution SLA tracking</li>
        <li>Configured Email-to-Case, Auto-Response Rules, Role Hierarchies, and Permission Sets</li>
        <li>Implemented Process Builder and Flows for business process automation</li>
      </ul>
    </div>
  </div>
</section>

<!-- Projects -->
<section id="projects" class="section-pad">
  <div class="section-label reveal">Key Projects</div>
  <h2 class="section-title reveal">Work I'm <span>proud of</span></h2>
  <div class="projects-grid">
    <div class="project-card reveal">
      <div class="project-type">HRMS · Internal Application</div>
      <h3>Human Resource Management System</h3>
      <p>Designed and developed a centralized HRMS application on Salesforce from scratch to automate core HR functions including employee management, payroll, attendance tracking, recruitment pipeline, performance appraisals, and training management.</p>
      <div class="project-tech">
        <span class="tag">Apex</span>
        <span class="tag">LWC</span>
        <span class="tag">Flows</span>
        <span class="tag">OmniStudio</span>
        <span class="tag">Custom Objects</span>
        <span class="tag">Reports & Dashboards</span>
      </div>
    </div>
    <div class="project-card reveal">
      <div class="project-type">SBSA · Banking · South Africa</div>
      <h3>Standard Bank of South Africa</h3>
      <p>Salesforce Service Cloud implementation for the largest bank in South Africa. Enabled omni-channel service for Consumer and Business customers across retail, corporate, commercial, and investment banking segments with intelligent case routing and AI-powered bots.</p>
      <div class="project-tech">
        <span class="tag">Service Cloud</span>
        <span class="tag">Einstein Bots</span>
        <span class="tag">Omni-Channel</span>
        <span class="tag">Entitlements</span>
        <span class="tag">Email-to-Case</span>
        <span class="tag">Process Builder</span>
      </div>
    </div>
  </div>
</section>

<!-- Certifications -->
<section id="certifications" class="section-pad" style="background: var(--bg2);">
  <div class="section-label reveal">Certifications</div>
  <h2 class="section-title reveal">5× Salesforce <span>Certified</span></h2>
  <div class="certs-grid">
    <div class="cert-card reveal">
      <div class="cert-icon">🛡️</div>
      <h4>Salesforce Certified Platform Administrator</h4>
      <div class="issuer">Salesforce</div>
    </div>
    <div class="cert-card reveal">
      <div class="cert-icon">💻</div>
      <h4>Salesforce Certified Platform Developer</h4>
      <div class="issuer">Salesforce</div>
    </div>
    <div class="cert-card reveal">
      <div class="cert-icon">🏗️</div>
      <h4>Salesforce Certified App Builder</h4>
      <div class="issuer">Salesforce</div>
    </div>
    <div class="cert-card reveal">
      <div class="cert-icon">🌐</div>
      <h4>Salesforce Platform Foundations</h4>
      <div class="issuer">Salesforce</div>
    </div>
    <div class="cert-card reveal">
      <div class="cert-icon">🤖</div>
      <h4>Salesforce AI Specialist</h4>
      <div class="issuer">Salesforce</div>
    </div>
  </div>
  <div style="text-align:center; margin-top: 2.5rem;">
    <div style="display:inline-flex; align-items:center; gap: 12px; background: rgba(255,183,93,0.08); border: 1px solid rgba(255,183,93,0.2); border-radius:8px; padding: 1rem 2rem;">
      <span style="font-size:1.5rem;">⭐</span>
      <div>
        <div style="font-family:'Syne',sans-serif; font-weight:700; color: var(--sf-gold);">Trailhead Ranger</div>
        <div style="font-size:0.8rem; color:var(--text-muted);">7 Superbadges earned</div>
      </div>
    </div>
  </div>
</section>

<!-- Contact -->
<section id="contact">
  <div class="contact-box reveal">
    <div class="section-label" style="text-align:center;">Contact</div>
    <h2 class="section-title" style="text-align:center; font-size:2rem;">Let's work <span>together</span></h2>
    <p style="color: var(--text-muted); text-align:center; margin-top: -1.5rem;">Open to Salesforce Developer / Senior Admin / Technical Consultant roles</p>
    <div class="contact-links">
      <a href="mailto:csrini135@gmail.com" class="contact-link">
        <span class="icon">✉️</span> csrini135@gmail.com
      </a>
      <a href="tel:+919701522385" class="contact-link">
        <span class="icon">📞</span> +91 9701522385
      </a>
      <a href="https://www.linkedin.com/in/srinivas-567362232/" class="contact-link" target="_blank">
        <span class="icon">💼</span> LinkedIn
      </a>
      <a href="https://www.salesforce.com/trailblazer/schemmarthi" class="contact-link" target="_blank">
        <span class="icon">⭐</span> Trailhead
      </a>
    </div>
  </div>
</section>

<footer>
  <p>© 2025 Srinivasulu CH · Salesforce Developer & Administrator · Chennai, India</p>
</footer>

<script>
  const cursor = document.getElementById('cursor');
  const ring = document.getElementById('cursorRing');
  let mx = 0, my = 0, rx = 0, ry = 0;
  document.addEventListener('mousemove', e => { mx = e.clientX; my = e.clientY; });
  (function loop() {
    rx += (mx - rx) * 0.15; ry += (my - ry) * 0.15;
    cursor.style.left = mx + 'px'; cursor.style.top = my + 'px';
    ring.style.left = rx + 'px'; ring.style.top = ry + 'px';
    requestAnimationFrame(loop);
  })();

  const observer = new IntersectionObserver(entries => {
    entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('visible'); });
  }, { threshold: 0.1 });
  document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

  document.querySelectorAll('a[href^="#"]').forEach(a => {
    a.addEventListener('click', e => {
      e.preventDefault();
      const t = document.querySelector(a.getAttribute('href'));
      if (t) t.scrollIntoView({ behavior: 'smooth' });
    });
  });
</script>
</body>
</html>
