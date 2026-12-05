<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Kanu Makvana — Sr. SEO Executive | GEO &amp; AEO Specialist</title>
  <meta name="description" content="Kanu Makvana — Sr. SEO Executive &amp; GEO/AEO Specialist with 3.8+ years of experience in Technical SEO, Local/International/E-commerce SEO, Looker Studio, and AI SEO automation in Ahmedabad, Gujarat." />
  <meta name="robots" content="index, follow" />

  <!-- Google Fonts: Inter & Plus Jakarta Sans -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet" />

  <style>
    :root {
      --blue-dark: #0b2559;
      --blue-primary: #1d4ed8;
      --blue-bright: #2563eb;
      --purple-accent: #6d28d9;
      --bg-page: #f8fafc;
      --bg-surface: #ffffff;
      --bg-tint: #eef4ff;
      --text-dark: #0f172a;
      --text-body: #475569;
      --text-muted: #64748b;
      --border-light: #e2e8f0;
      --shadow-sm: 0 4px 16px rgba(15, 23, 42, 0.05);
      --shadow-md: 0 12px 30px rgba(15, 23, 42, 0.08);
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Inter', sans-serif;
      background-color: var(--bg-page);
      color: var(--text-dark);
      line-height: 1.65;
    }

    h1, h2, h3, h4, .logo {
      font-family: 'Plus Jakarta Sans', sans-serif;
      letter-spacing: -0.02em;
    }

    a {
      text-decoration: none;
      color: inherit;
    }

    .container {
      max-width: 1140px;
      margin: 0 auto;
      padding: 0 24px;
    }

    /* Top Utility Bar */
    .top-bar {
      background: var(--blue-dark);
      color: #e2e8f0;
      font-size: 0.82rem;
      padding: 8px 0;
    }

    .top-bar-inner {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
    }

    .top-bar-right {
      display: flex;
      gap: 18px;
      flex-wrap: wrap;
    }

    .top-bar-right a:hover {
      color: #ffffff;
      text-decoration: underline;
    }

    /* Main Navbar */
    header {
      position: sticky;
      top: 0;
      z-index: 100;
      background: rgba(255, 255, 255, 0.96);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border-light);
    }

    .nav-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      height: 72px;
    }

    .logo {
      font-size: 1.25rem;
      font-weight: 800;
      color: var(--blue-dark);
    }

    .logo span {
      color: var(--blue-bright);
    }

    nav ul {
      display: flex;
      list-style: none;
      gap: 22px;
    }

    nav a {
      font-size: 0.9rem;
      font-weight: 600;
      color: var(--text-body);
      transition: color 0.2s;
    }

    nav a:hover {
      color: var(--blue-bright);
    }

    .btn-cta {
      background: var(--blue-bright);
      color: #ffffff;
      font-weight: 600;
      font-size: 0.88rem;
      padding: 10px 20px;
      border-radius: 8px;
      transition: background 0.2s, transform 0.2s;
      display: inline-block;
    }

    .btn-cta:hover {
      background: var(--blue-primary);
      transform: translateY(-1px);
    }

    /* Hero Banner */
    .hero {
      background: linear-gradient(135deg, #0b2559 0%, #1d4ed8 65%, #5b21b6 100%);
      color: #ffffff;
      padding: 76px 0 88px;
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1.35fr 0.9fr;
      gap: 40px;
      align-items: center;
    }

    .hero-pill {
      display: inline-block;
      background: rgba(255, 255, 255, 0.14);
      border: 1px solid rgba(255, 255, 255, 0.25);
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 600;
      margin-bottom: 18px;
    }

    .hero h1 {
      font-size: clamp(2.1rem, 4.2vw, 3.2rem);
      font-weight: 800;
      line-height: 1.15;
      margin-bottom: 12px;
    }

    .hero-role {
      font-size: 1rem;
      font-weight: 700;
      letter-spacing: 0.04em;
      color: #bfdbfe;
      margin-bottom: 16px;
    }

    .hero p {
      font-size: 0.98rem;
      color: #e2e8f0;
      margin-bottom: 26px;
    }

    .hero-actions {
      display: flex;
      gap: 14px;
      flex-wrap: wrap;
    }

    .btn-white {
      background: #ffffff;
      color: var(--blue-dark);
      font-weight: 700;
      font-size: 0.92rem;
      padding: 12px 24px;
      border-radius: 8px;
      transition: transform 0.2s;
      display: inline-block;
    }

    .btn-white:hover {
      transform: translateY(-1px);
    }

    .btn-ghost-light {
      background: rgba(255, 255, 255, 0.12);
      color: #ffffff;
      border: 1px solid rgba(255, 255, 255, 0.35);
      font-weight: 600;
      font-size: 0.92rem;
      padding: 12px 24px;
      border-radius: 8px;
      display: inline-block;
    }

    /* Quick Contact Card in Hero */
    .hero-card {
      background: #ffffff;
      color: var(--text-dark);
      border-radius: 16px;
      padding: 28px;
      box-shadow: var(--shadow-md);
    }

    .hero-card h3 {
      font-size: 1.15rem;
      color: var(--blue-dark);
      margin-bottom: 6px;
    }

    .hero-card p.card-sub {
      font-size: 0.88rem;
      color: var(--text-body);
      margin-bottom: 18px;
    }

    .info-list {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 12px;
      font-size: 0.9rem;
    }

    .info-list li {
      padding: 10px 14px;
      background: var(--bg-page);
      border: 1px solid var(--border-light);
      border-radius: 10px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }

    .info-label {
      color: var(--text-muted);
      font-weight: 600;
      flex-shrink: 0;
    }

    .info-val {
      color: var(--text-dark);
      font-weight: 600;
      text-align: right;
      word-break: break-word;
    }

    .info-val a {
      color: var(--blue-bright);
    }

    .info-val a:hover {
      text-decoration: underline;
    }

    /* Highlights Strip */
    .highlights-strip {
      background: var(--bg-surface);
      border-bottom: 1px solid var(--border-light);
      padding: 28px 0;
    }

    .highlights-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 20px;
      text-align: center;
    }

    .highlight-box strong {
      display: block;
      font-size: 1.35rem;
      color: var(--blue-bright);
      font-family: 'Plus Jakarta Sans', sans-serif;
    }

    .highlight-box span {
      font-size: 0.88rem;
      color: var(--text-body);
      font-weight: 500;
    }

    /* Sections */
    section {
      padding: 72px 0;
    }

    .section-alt {
      background: var(--bg-surface);
      border-top: 1px solid var(--border-light);
      border-bottom: 1px solid var(--border-light);
    }

    .section-header {
      text-align: center;
      max-width: 740px;
      margin: 0 auto 44px;
    }

    .eyebrow {
      display: inline-block;
      font-size: 0.78rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--blue-bright);
      background: var(--bg-tint);
      padding: 5px 12px;
      border-radius: 999px;
      margin-bottom: 10px;
    }

    .section-header h2 {
      font-size: 2rem;
      font-weight: 800;
      color: var(--text-dark);
      margin-bottom: 10px;
    }

    .section-header p {
      color: var(--text-body);
      font-size: 0.96rem;
    }

    /* Skills & Tools Grid */
    .two-col {
      display: grid;
      grid-template-columns: 1.35fr 1fr;
      gap: 32px;
      align-items: start;
    }

    .box-card {
      background: var(--bg-surface);
      border: 1px solid var(--border-light);
      border-radius: 14px;
      padding: 28px;
      box-shadow: var(--shadow-sm);
    }

    .box-card h3 {
      font-size: 1.15rem;
      color: var(--blue-dark);
      margin-bottom: 18px;
      padding-bottom: 10px;
      border-bottom: 1px solid var(--border-light);
    }

    .skills-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
    }

    .skill-chip {
      background: var(--bg-page);
      border: 1px solid var(--border-light);
      border-radius: 8px;
      padding: 10px 13px;
      font-size: 0.88rem;
      font-weight: 600;
      color: var(--text-dark);
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .skill-chip::before {
      content: "•";
      color: var(--blue-bright);
      font-size: 1.15rem;
      line-height: 1;
    }

    .tools-list {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
    }

    .tool-badge {
      background: var(--bg-tint);
      color: var(--blue-dark);
      border: 1px solid #dbeafe;
      border-radius: 8px;
      padding: 11px 13px;
      font-size: 0.87rem;
      font-weight: 600;
    }

    /* Gradient Banner Callout */
    .gradient-band {
      background: linear-gradient(90deg, #1d4ed8 0%, #6d28d9 100%);
      color: #ffffff;
      padding: 44px 0;
    }

    .gradient-band-inner {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 20px;
    }

    .gradient-band h3 {
      font-size: 1.45rem;
      font-weight: 800;
      margin-bottom: 6px;
    }

    .gradient-band p {
      color: #e0e7ff;
      font-size: 0.94rem;
    }

    /* Experience Timeline */
    .exp-stack {
      display: flex;
      flex-direction: column;
      gap: 22px;
    }

    .exp-item {
      background: var(--bg-surface);
      border: 1px solid var(--border-light);
      border-left: 4px solid var(--blue-bright);
      border-radius: 12px;
      padding: 26px 28px;
      box-shadow: var(--shadow-sm);
    }

    .exp-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 14px;
    }

    .exp-title {
      font-size: 1.15rem;
      font-weight: 700;
      color: var(--text-dark);
    }

    .exp-org {
      font-size: 0.94rem;
      font-weight: 600;
      color: var(--blue-bright);
    }

    .exp-period {
      background: var(--bg-tint);
      color: var(--blue-dark);
      font-size: 0.84rem;
      font-weight: 700;
      padding: 5px 12px;
      border-radius: 999px;
    }

    .exp-bullets {
      padding-left: 18px;
      color: var(--text-body);
      font-size: 0.92rem;
    }

    .exp-bullets li {
      margin-bottom: 6px;
    }

    /* How I Work - SEO Workflow Grid */
    .workflow-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 22px;
    }

    .workflow-card {
      background: var(--bg-surface);
      border: 1px solid var(--border-light);
      border-radius: 14px;
      padding: 24px;
      box-shadow: var(--shadow-sm);
      transition: transform 0.2s, border-color 0.2s;
    }

    .workflow-card:hover {
      transform: translateY(-2px);
      border-color: var(--blue-bright);
    }

    .step-num {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 32px;
      height: 32px;
      border-radius: 8px;
      background: var(--bg-tint);
      color: var(--blue-bright);
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-weight: 800;
      font-size: 0.9rem;
      margin-bottom: 14px;
    }

    .workflow-card h3 {
      font-size: 1.05rem;
      font-weight: 700;
      color: var(--text-dark);
      margin-bottom: 8px;
    }

    .workflow-card p {
      font-size: 0.9rem;
      color: var(--text-body);
    }

    /* Proven Results Case Studies Grid */
    .cases-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 24px;
    }

    .case-card {
      background: var(--bg-surface);
      border: 1px solid var(--border-light);
      border-radius: 14px;
      padding: 26px;
      box-shadow: var(--shadow-sm);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 14px;
    }

    .case-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    .case-index {
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-size: 0.82rem;
      font-weight: 800;
      color: var(--blue-bright);
      background: var(--bg-tint);
      padding: 4px 10px;
      border-radius: 999px;
    }

    .case-industry {
      font-size: 0.82rem;
      font-weight: 600;
      color: var(--text-muted);
    }

    .case-card h3 {
      font-size: 1.2rem;
      font-weight: 800;
      color: var(--blue-dark);
    }

    .case-detail {
      font-size: 0.91rem;
      color: var(--text-body);
      margin-bottom: 8px;
    }

    .case-detail strong {
      color: var(--text-dark);
    }

    .case-ref {
      font-size: 0.84rem;
      font-weight: 600;
      color: var(--blue-bright);
      padding-top: 10px;
      border-top: 1px solid var(--border-light);
    }

    /* Footer */
    footer {
      background: var(--blue-dark);
      color: #cbd5e1;
      padding: 44px 0 24px;
    }

    .footer-grid {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 20px;
      padding-bottom: 24px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.12);
    }

    .footer-brand {
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-size: 1.2rem;
      font-weight: 800;
      color: #ffffff;
    }

    .footer-links {
      display: flex;
      gap: 20px;
      flex-wrap: wrap;
      font-size: 0.9rem;
    }

    .footer-links a:hover {
      color: #ffffff;
      text-decoration: underline;
    }

    .footer-bottom {
      padding-top: 18px;
      text-align: center;
      font-size: 0.84rem;
      color: #94a3b8;
    }

    @media (max-width: 960px) {
      .hero-grid, .two-col, .workflow-grid, .cases-grid {
        grid-template-columns: 1fr;
      }
      .highlights-grid {
        grid-template-columns: repeat(2, 1fr);
      }
      nav ul {
        display: none;
      }
    }

    @media (max-width: 600px) {
      .skills-grid, .tools-list, .highlights-grid {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>

  <!-- Top Contact Strip -->
  <div class="top-bar">
    <div class="container top-bar-inner">
      <span>Ahmedabad, Gujarat, India</span>
      <div class="top-bar-right">
        <a href="tel:+917096375913">+91 70963 75913</a>
        <a href="mailto:kanksinhmakvana@gmail.com">kanksinhmakvana@gmail.com</a>
        <a href="https://www.linkedin.com/in/kanu-makvana/" target="_blank" rel="noopener noreferrer">LinkedIn</a>
      </div>
    </div>
  </div>

  <!-- Main Header -->
  <header>
    <div class="container nav-inner">
      <a href="#" class="logo">KANU MAKVANA<span>.</span></a>
      <nav>
        <ul>
          <li><a href="#summary">Summary</a></li>
          <li><a href="#skills">Skills &amp; Tools</a></li>
          <li><a href="#experience">Experience</a></li>
          <li><a href="#workflow">SEO Workflow</a></li>
          <li><a href="#case-studies">Case Studies</a></li>
          <li><a href="#contact">Contact</a></li>
        </ul>
      </nav>
      <a href="#contact" class="btn-cta">Contact Me</a>
    </div>
  </header>

  <!-- Hero Section -->
  <section class="hero" id="summary">
    <div class="container hero-grid">
      <div>
        <span class="hero-pill">SEO • GEO • AEO • AI SEO Automation</span>
        <h1>Kanu Makvana</h1>
        <div class="hero-role">SR. SEO EXECUTIVE | GEO &amp; AEO SPECIALIST</div>
        <p>
          Digital Marketing Executive with 3.8+ years of experience in Search Engine Optimization (SEO), specializing in Technical SEO, On-Page SEO, Off-Page SEO, Local SEO, International SEO, and E-commerce SEO. Experienced in keyword research, competitor analysis, website performance optimization, and organic search performance analysis. Knowledge of Generative Engine Optimization (GEO), Answer Engine Optimization (AEO), AI search visibility, Looker Studio dashboard development, and AI-powered SEO automation workflows. Proficient in Google Search Console, Bing Webmaster Tools, GA4, Google Tag Manager, SEMrush, Ahrefs, Screaming Frog, PageSpeed Insights, and GTmetrix, with a focus on data-driven optimization, reporting, and search visibility.
        </p>
        <div class="hero-actions">
          <a href="#case-studies" class="btn-white">Proven Results</a>
          <a href="#workflow" class="btn-ghost-light">SEO Workflow</a>
        </div>
      </div>

      <div class="hero-card" id="contact">
        <h3>Profile &amp; Direct Contact</h3>
        <p class="card-sub">Sr. SEO Executive | GEO &amp; AEO Specialist</p>
        <ul class="info-list">
          <li>
            <span class="info-label">Location</span>
            <span class="info-val">Ahmedabad, Gujarat</span>
          </li>
          <li>
            <span class="info-label">Phone</span>
            <span class="info-val"><a href="tel:+917096375913">+91 70963 75913</a></span>
          </li>
          <li>
            <span class="info-label">Email</span>
            <span class="info-val"><a href="mailto:kanksinhmakvana@gmail.com">kanksinhmakvana@gmail.com</a></span>
          </li>
          <li>
            <span class="info-label">LinkedIn</span>
            <span class="info-val"><a href="https://www.linkedin.com/in/kanu-makvana/" target="_blank" rel="noopener noreferrer">linkedin.com/in/kanu-makvana</a></span>
          </li>
        </ul>
      </div>
    </div>
  </section>

  <!-- Quick Highlights Strip -->
  <div class="highlights-strip">
    <div class="container highlights-grid">
      <div class="highlight-box">
        <strong>3.8+ Years</strong>
        <span>SEO &amp; Search Growth</span>
      </div>
      <div class="highlight-box">
        <strong>GEO &amp; AEO</strong>
        <span>AI Search Visibility</span>
      </div>
      <div class="highlight-box">
        <strong>Looker &amp; GA4</strong>
        <span>Analytics &amp; Dashboards</span>
      </div>
      <div class="highlight-box">
        <strong>Apps Script</strong>
        <span>AI SEO Automation</span>
      </div>
    </div>
  </div>

  <!-- Skills & Tools Section -->
  <section id="skills">
    <div class="container">
      <div class="section-header">
        <span class="eyebrow">Core Competencies</span>
        <h2>SEO, GEO/AEO Skills &amp; Tools</h2>
        <p>Comprehensive capabilities across search optimization, AI answer visibility, technical performance, reporting, and workflow automation.</p>
      </div>

      <div class="two-col">
        <div class="box-card">
          <h3>Core SEO &amp; Digital Marketing Skills</h3>
          <div class="skills-grid">
            <div class="skill-chip">Technical SEO</div>
            <div class="skill-chip">On-Page SEO</div>
            <div class="skill-chip">Off-Page SEO &amp; Link Building</div>
            <div class="skill-chip">Local SEO</div>
            <div class="skill-chip">International SEO</div>
            <div class="skill-chip">E-commerce SEO</div>
            <div class="skill-chip">Generative Engine Optimization (GEO)</div>
            <div class="skill-chip">Answer Engine Optimization (AEO)</div>
            <div class="skill-chip">AI Search Visibility Optimization</div>
            <div class="skill-chip">Keyword Research &amp; Mapping</div>
            <div class="skill-chip">Competitor &amp; SERP Analysis</div>
            <div class="skill-chip">Crawlability &amp; Indexability</div>
            <div class="skill-chip">Core Web Vitals</div>
            <div class="skill-chip">Website Speed Optimization</div>
            <div class="skill-chip">Internal Linking &amp; Architecture</div>
            <div class="skill-chip">XML Sitemap &amp; Robots.txt</div>
            <div class="skill-chip">Canonical Tags &amp; Redirects</div>
            <div class="skill-chip">SEO Content Optimization</div>
            <div class="skill-chip">Structured Data &amp; Schema</div>
            <div class="skill-chip">Google Business Profile</div>
            <div class="skill-chip">SEO Reporting &amp; Analytics</div>
            <div class="skill-chip">Sheets &amp; Apps Script</div>
            <div class="skill-chip">AI SEO Automation Workflows</div>
          </div>
        </div>

        <div class="box-card">
          <h3>Tools &amp; Platforms</h3>
          <div class="tools-list">
            <div class="tool-badge">Google Search Console</div>
            <div class="tool-badge">Bing Webmaster Tools</div>
            <div class="tool-badge">GA4</div>
            <div class="tool-badge">Google Tag Manager</div>
            <div class="tool-badge">Looker Studio Dashboards</div>
            <div class="tool-badge">SEMrush</div>
            <div class="tool-badge">Ahrefs</div>
            <div class="tool-badge">Screaming Frog</div>
            <div class="tool-badge">PageSpeed Insights</div>
            <div class="tool-badge">GTmetrix</div>
            <div class="tool-badge">Google Sheets &amp; Apps Script</div>
            <div class="tool-badge">ChatGPT, Gemini &amp; Perplexity</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Gradient Callout Band -->
  <div class="gradient-band">
    <div class="container gradient-band-inner">
      <div>
        <h3>Data-Driven Search &amp; AI Visibility Strategy</h3>
        <p>Focused on organic growth, structured visibility across AI search platforms, and automated reporting.</p>
      </div>
      <a href="https://www.linkedin.com/in/kanu-makvana/" target="_blank" rel="noopener noreferrer" class="btn-white">Connect on LinkedIn</a>
    </div>
  </div>

  <!-- Professional Experience Section -->
  <section id="experience" class="section-alt">
    <div class="container">
      <div class="section-header">
        <span class="eyebrow">Career History</span>
        <h2>Professional Experience</h2>
        <p>Role-by-role breakdown of SEO strategy, technical audits, GEO/AEO optimization, analytics, and automation.</p>
      </div>

      <div class="exp-stack">
        <div class="exp-item">
          <div class="exp-top">
            <div>
              <div class="exp-title">SR. SEO Executive</div>
              <div class="exp-org">iFlair Web Technologies Pvt. Ltd. · Ahmedabad, Gujarat</div>
            </div>
            <span class="exp-period">Oct 2023 – Present</span>
          </div>
          <ul class="exp-bullets">
            <li>Execute end-to-end SEO strategies across Technical SEO, On-Page SEO, Off-Page SEO, Local SEO, International SEO, and E-commerce SEO campaigns.</li>
            <li>Conduct technical SEO audits to identify crawlability, indexability, metadata, canonical, XML sitemap, robots.txt, redirect, and website performance issues.</li>
            <li>Perform keyword research, search intent analysis, keyword mapping, and content optimization to improve organic search visibility.</li>
            <li>Analyze Google Search Console and Bing Webmaster Tools data to monitor search performance, indexing status, clicks, impressions, search queries, and optimization opportunities.</li>
            <li>Implement Generative Engine Optimization (GEO) strategies to improve website discoverability and opportunities for brand mentions and citations across AI-powered search platforms.</li>
            <li>Apply Answer Engine Optimization (AEO) techniques to optimize content for conversational queries, direct answers, featured snippets, and AI-generated search responses.</li>
            <li>Research AI search visibility across platforms such as ChatGPT, Google Gemini, Perplexity, and other AI-powered search experiences.</li>
            <li>Optimize content structure, headings, FAQs, entity relevance, and structured data to support search engine understanding and answer-oriented content discovery.</li>
            <li>Analyze Google Search Console and GA4 data to monitor organic clicks, impressions, CTR, keyword positions, landing-page performance, and user engagement.</li>
            <li>Develop and maintain Looker Studio dashboards to visualize SEO KPIs, organic traffic trends, Google Search Console metrics, GA4 performance, and available website analytics data.</li>
            <li>Use GA4 and Google Tag Manager to support event tracking, measurement, and performance reporting.</li>
            <li>Explore and develop AI-powered SEO automation workflows using Google Sheets, Google Apps Script, and AI tools to streamline repetitive SEO tasks, reporting, data organization, and GEO visibility tracking.</li>
            <li>Organize AI search query tracking and visibility logs to monitor whether target websites or pages appear in selected AI-generated responses.</li>
            <li>Monitor Core Web Vitals and website performance using PageSpeed Insights, GTmetrix, and other technical SEO tools.</li>
            <li>Conduct competitor and SERP analysis to identify keyword gaps, content opportunities, backlink opportunities, and potential areas for organic growth.</li>
            <li>Optimize internal linking, website architecture, metadata, headings, and other on-page elements to improve crawlability, relevance, and user experience.</li>
          </ul>
        </div>

        <div class="exp-item">
          <div class="exp-top">
            <div>
              <div class="exp-title">SEO Executive</div>
              <div class="exp-org">Media NV · Ahmedabad, Gujarat</div>
            </div>
            <span class="exp-period">May 2023 – Nov 2023</span>
          </div>
          <ul class="exp-bullets">
            <li>Managed on-page and off-page SEO activities for multiple websites.</li>
            <li>Conducted keyword research and competitor analysis to identify organic growth opportunities.</li>
            <li>Optimized website content, title tags, meta descriptions, headings, and internal linking.</li>
            <li>Executed link-building and off-page SEO activities to strengthen website authority and search visibility.</li>
            <li>Monitored organic search performance through Google Search Console and analytics tools.</li>
            <li>Identified website optimization opportunities and supported ongoing SEO campaigns.</li>
          </ul>
        </div>

        <div class="exp-item">
          <div class="exp-top">
            <div>
              <div class="exp-title">SEO Executive</div>
              <div class="exp-org">Kashtbhanjan Digital · Ahmedabad, Gujarat</div>
            </div>
            <span class="exp-period">Nov 2022 – May 2023</span>
          </div>
          <ul class="exp-bullets">
            <li>Implemented on-page and technical SEO strategies to improve organic search visibility.</li>
            <li>Conducted keyword research, competitor analysis, and search intent analysis.</li>
            <li>Optimized website content, metadata, headings, internal linking, and website structure.</li>
            <li>Managed link-building campaigns and off-page SEO activities.</li>
            <li>Identified website speed and performance issues affecting user experience and search performance.</li>
            <li>Created and optimized XML sitemaps to support website crawlability and indexability.</li>
            <li>Monitored keyword rankings, organic traffic trends, and search performance.</li>
            <li>Prepared SEO performance reports and identified opportunities for continuous optimization.</li>
          </ul>
        </div>

        <div class="exp-item">
          <div class="exp-top">
            <div>
              <div class="exp-title">Junior SEO Executive</div>
              <div class="exp-org">Dev TechnoLabs · Ahmedabad, Gujarat</div>
            </div>
            <span class="exp-period">Jan 2022 – Aug 2022</span>
          </div>
          <ul class="exp-bullets">
            <li>Performed on-page SEO optimization and keyword research.</li>
            <li>Executed off-page SEO activities, including business listings, profile creation, content submissions, and link-building.</li>
            <li>Conducted competitor research to identify relevant keywords and SEO opportunities.</li>
            <li>Assisted with metadata optimization, website content improvements, and link-building activities.</li>
            <li>Supported SEO campaigns focused on improving organic visibility and website authority.</li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  <!-- How I Work – SEO Workflow Section -->
  <section id="workflow">
    <div class="container">
      <div class="section-header">
        <span class="eyebrow">Process &amp; Execution</span>
        <h2>How I Work – SEO Workflow</h2>
        <p>A structured 9-step methodology from initial discovery and technical auditing to tracking, reporting, and continuous optimization.</p>
      </div>

      <div class="workflow-grid">
        <div class="workflow-card">
          <span class="step-num">1</span>
          <h3>Business &amp; Website Understanding</h3>
          <p>Understand the business model, target audience, services, website structure and business goals.</p>
        </div>

        <div class="workflow-card">
          <span class="step-num">2</span>
          <h3>SEO Audit &amp; Analysis</h3>
          <p>Review technical SEO, on-page SEO, website performance, crawlability, indexability and existing issues.</p>
        </div>

        <div class="workflow-card">
          <span class="step-num">3</span>
          <h3>Keyword &amp; Competitor Research</h3>
          <p>Research relevant keywords, search intent, competitors and organic search opportunities.</p>
        </div>

        <div class="workflow-card">
          <span class="step-num">4</span>
          <h3>SEO Strategy Development</h3>
          <p>Create a practical SEO strategy based on business goals, keyword opportunities and competitor analysis.</p>
        </div>

        <div class="workflow-card">
          <span class="step-num">5</span>
          <h3>On-Page &amp; Technical Optimization</h3>
          <p>Improve website structure, metadata, content, internal linking, technical health and user experience.</p>
        </div>

        <div class="workflow-card">
          <span class="step-num">6</span>
          <h3>Content &amp; Off-Page SEO</h3>
          <p>Identify content opportunities and build relevant, ethical backlink opportunities.</p>
        </div>

        <div class="workflow-card">
          <span class="step-num">7</span>
          <h3>Local &amp; International SEO</h3>
          <p>Improve local search visibility, Google Business Profile optimization and international targeting where relevant.</p>
        </div>

        <div class="workflow-card">
          <span class="step-num">8</span>
          <h3>Performance Tracking &amp; Reporting</h3>
          <p>Monitor organic traffic, impressions, clicks, rankings and conversions using Google Search Console and GA4.</p>
        </div>

        <div class="workflow-card">
          <span class="step-num">9</span>
          <h3>Continuous Improvement</h3>
          <p>Analyze performance, identify new opportunities and refine the SEO strategy.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Proven Results Case Studies Section -->
  <section id="case-studies" class="section-alt">
    <div class="container">
      <div class="section-header">
        <span class="eyebrow">Portfolio Highlights</span>
        <h2>Proven Results Case Studies</h2>
        <p>Industry-focused SEO work across recruitment, e-commerce, healthcare, dental, hospitality, and photography.</p>
      </div>

      <div class="cases-grid">
        <div class="case-card">
          <div>
            <div class="case-top">
              <span class="case-index">01</span>
              <span class="case-industry">Industry: Recruitment &amp; Hospitality</span>
            </div>
            <h3>Rent Awesome People</h3>
            <p class="case-detail"><strong>Goal:</strong> Improve organic visibility and attract relevant businesses and job seekers through search engines.</p>
            <p class="case-detail"><strong>SEO Focus:</strong> Keyword research, on-page SEO, service-page optimization, technical SEO, and organic search visibility.</p>
            <p class="case-detail"><strong>Results:</strong> The website presents dedicated information for both employers and job seekers, with clearly defined recruitment services and job categories. This creates relevant entry points for different recruitment-related search intents.</p>
          </div>
          <div class="case-ref">rent-awesome-people.de</div>
        </div>

        <div class="case-card">
          <div>
            <div class="case-top">
              <span class="case-index">02</span>
              <span class="case-industry">Industry: E-commerce &amp; EMF Protection Products</span>
            </div>
            <h3>ESMOG-Shop</h3>
            <p class="case-detail"><strong>Goal:</strong> Increase organic visibility and attract potential customers searching for EMF protection products.</p>
            <p class="case-detail"><strong>SEO Focus:</strong> E-commerce SEO, product and category page optimization, transactional keyword targeting, and technical SEO.</p>
            <p class="case-detail"><strong>Results:</strong> The website has an extensive product-category structure covering shielding products, fabrics, clothing, measuring equipment, and accessories. German and English versions also provide opportunities to target different language-based search audiences.</p>
          </div>
          <div class="case-ref">ESMOG-Shop</div>
        </div>

        <div class="case-card">
          <div>
            <div class="case-top">
              <span class="case-index">03</span>
              <span class="case-industry">Industry: Dental &amp; Healthcare</span>
            </div>
            <h3>32 Dental Practice</h3>
            <p class="case-detail"><strong>Goal:</strong> Improve local search visibility and attract potential patients for dental services.</p>
            <p class="case-detail"><strong>SEO Focus:</strong> Local SEO, dental service-page optimization, location-based keywords, and Google Business Profile optimization.</p>
            <p class="case-detail"><strong>Results:</strong> The website provides dedicated contact and appointment information for its Brookstone and Chastain Road locations, supporting location-specific search intent and patient enquiries.</p>
          </div>
          <div class="case-ref">32 Dental Practice</div>
        </div>

        <div class="case-card">
          <div>
            <div class="case-top">
              <span class="case-index">04</span>
              <span class="case-industry">Industry: Restaurant &amp; Hospitality</span>
            </div>
            <h3>Riverside Bingen</h3>
            <p class="case-detail"><strong>Goal:</strong> Improve local search visibility and attract customers searching for restaurants and dining experiences.</p>
            <p class="case-detail"><strong>SEO Focus:</strong> Local SEO, on-page optimization, location-based keywords, and restaurant-related search queries.</p>
            <p class="case-detail"><strong>Results:</strong> The website includes location-specific restaurant information, menu-related content, FAQs, event information, and table reservation options. These elements support local discovery and customer booking journeys.</p>
          </div>
          <div class="case-ref">Riverside</div>
        </div>

        <div class="case-card">
          <div>
            <div class="case-top">
              <span class="case-index">05</span>
              <span class="case-industry">Industry: Dental &amp; Healthcare</span>
            </div>
            <h3>Lovelace Family Dentistry</h3>
            <p class="case-detail"><strong>Goal:</strong> Increase organic visibility and attract local patients searching for family dental care.</p>
            <p class="case-detail"><strong>SEO Focus:</strong> Local SEO, dental service keywords, website content optimization, and location-based targeting.</p>
            <p class="case-detail"><strong>Results:</strong> The website establishes a clear local presence around Ponte Vedra Beach and Nocatee, with business contact details, appointment options, operating hours, and nearby service-area information.</p>
          </div>
          <div class="case-ref">Lovelace Family Dentistry</div>
        </div>

        <div class="case-card">
          <div>
            <div class="case-top">
              <span class="case-index">06</span>
              <span class="case-industry">Industry: Photography</span>
            </div>
            <h3>Tourbier Fotografie</h3>
            <p class="case-detail"><strong>Goal:</strong> Improve search visibility for photography services and attract relevant local customers.</p>
            <p class="case-detail"><strong>SEO Focus:</strong> Local SEO, service-page optimization, image SEO, and photography-related keyword targeting.</p>
            <p class="case-detail"><strong>Results:</strong> The website showcases dedicated photography categories, including maternity, newborn, cake smash, and family photography, supported by customer testimonials. This helps address specific photography-related search intent.</p>
          </div>
          <div class="case-ref">Tourbier</div>
        </div>

        <div class="case-card">
          <div>
            <div class="case-top">
              <span class="case-index">07</span>
              <span class="case-industry">Industry: Dental Implants &amp; Healthcare</span>
            </div>
            <h3>Peninsula Dental Implant Center</h3>
            <p class="case-detail"><strong>Goal:</strong> Improve organic visibility for dental implant treatments and generate relevant patient enquiries.</p>
            <p class="case-detail"><strong>SEO Focus:</strong> Dental implant keyword research, treatment-page optimization, local SEO, and technical SEO.</p>
            <p class="case-detail"><strong>Results:</strong> The website provides treatment-specific content for dental implants, All-on-4, bone grafting, teeth-in-a-day, and other procedures. Additionally, the domain appeared as a cited source in a publicly reported Google AI Overview snapshot for dental implant cost-related searches.</p>
          </div>
          <div class="case-ref">Peninsula Dental Implant Center</div>
        </div>

        <div class="case-card">
          <div>
            <div class="case-top">
              <span class="case-index">08</span>
              <span class="case-industry">Industry: Dental &amp; Healthcare</span>
            </div>
            <h3>Pinewood Dentistry</h3>
            <p class="case-detail"><strong>Goal:</strong> Improve local search visibility and attract patients across its service locations.</p>
            <p class="case-detail"><strong>SEO Focus:</strong> Multi-location local SEO, dental service-page optimization, location-based keywords, and Google Business Profile optimization.</p>
            <p class="case-detail"><strong>Results:</strong> The website has dedicated location information for Cumming and Sandy Springs, alongside service-specific content covering dental implants, same-day crowns, cosmetic dentistry, oral surgery, and other treatments. It also displays more than 700 five-star reviews as a visible trust signal.</p>
          </div>
          <div class="case-ref">Pinewood Dentistry</div>
        </div>
      </div>
    </div>
  </section>

  <!-- Footer -->
  <footer>
    <div class="container">
      <div class="footer-grid">
        <div class="footer-brand">Kanu Makvana</div>
        <div class="footer-links">
          <a href="mailto:kanksinhmakvana@gmail.com">kanksinhmakvana@gmail.com</a>
          <a href="tel:+917096375913">+91 70963 75913</a>
          <a href="https://www.linkedin.com/in/kanu-makvana/" target="_blank" rel="noopener noreferrer">LinkedIn</a>
          <span>Ahmedabad, Gujarat</span>
        </div>
      </div>
      <div class="footer-bottom">
        © 2026 Kanu Makvana · Hosted on GitHub Pages
      </div>
    </div>
  </footer>

</body>
</html>
