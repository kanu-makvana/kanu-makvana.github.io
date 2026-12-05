<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Kanu Makvana — Sr. SEO Executive | GEO &amp; AEO Specialist</title>
  <meta name="description" content="Portfolio of Kanu Makvana — Sr. SEO Executive &amp; GEO/AEO Specialist with 3.8+ years of experience in Technical SEO, Local/International/E-commerce SEO, Looker Studio, and AI SEO automation in Ahmedabad, Gujarat." />
  <meta name="robots" content="index, follow" />

  <!-- Google Fonts: Inter & Plus Jakarta Sans -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet" />

  <style>
    :root {
      --bg-primary: #0b1120;
      --bg-secondary: #111827;
      --bg-card: #162033;
      --bg-card-hover: #1e293b;
      --text-primary: #f8fafc;
      --text-secondary: #94a3b8;
      --text-muted: #64748b;
      --accent-blue: #2563eb;
      --accent-blue-hover: #1d4ed8;
      --accent-emerald: #10b981;
      --accent-emerald-bg: rgba(16, 185, 129, 0.12);
      --border-color: rgba(148, 163, 184, 0.15);
      --shadow: 0 10px 30px -10px rgba(0, 0, 0, 0.5);
      --nav-bg: rgba(11, 17, 32, 0.85);
    }

    [data-theme="light"] {
      --bg-primary: #f8fafc;
      --bg-secondary: #ffffff;
      --bg-card: #ffffff;
      --bg-card-hover: #f1f5f9;
      --text-primary: #0f172a;
      --text-secondary: #475569;
      --text-muted: #64748b;
      --accent-blue: #2563eb;
      --accent-blue-hover: #1d4ed8;
      --accent-emerald: #059669;
      --accent-emerald-bg: rgba(5, 150, 105, 0.1);
      --border-color: #e2e8f0;
      --shadow: 0 10px 25px -5px rgba(15, 23, 42, 0.08);
      --nav-bg: rgba(248, 250, 252, 0.9);
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Inter', sans-serif;
      background-color: var(--bg-primary);
      color: var(--text-primary);
      line-height: 1.6;
      transition: background-color 0.3s ease, color 0.3s ease;
    }

    h1, h2, h3, h4, .brand {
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

    /* Navbar */
    header {
      position: sticky;
      top: 0;
      z-index: 100;
      background: var(--nav-bg);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border-color);
    }

    .nav-wrapper {
      display: flex;
      align-items: center;
      justify-content: space-between;
      height: 72px;
    }

    .brand {
      font-size: 1.25rem;
      font-weight: 800;
      color: var(--text-primary);
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .brand span {
      color: var(--accent-emerald);
    }

    nav ul {
      display: flex;
      list-style: none;
      gap: 24px;
    }

    nav a {
      font-size: 0.9rem;
      font-weight: 500;
      color: var(--text-secondary);
      transition: color 0.2s;
    }

    nav a:hover {
      color: var(--text-primary);
    }

    .nav-actions {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .theme-btn {
      background: var(--bg-card);
      border: 1px solid var(--border-color);
      color: var(--text-primary);
      width: 38px;
      height: 38px;
      border-radius: 10px;
      cursor: pointer;
      display: grid;
      place-items: center;
      font-size: 1rem;
      transition: all 0.2s;
    }

    .theme-btn:hover {
      border-color: var(--accent-blue);
    }

    .btn-audit {
      background-color: var(--accent-emerald);
      color: #ffffff;
      font-weight: 600;
      font-size: 0.875rem;
      padding: 10px 18px;
      border-radius: 999px;
      transition: opacity 0.2s, transform 0.2s;
    }

    .btn-audit:hover {
      opacity: 0.92;
      transform: translateY(-1px);
    }

    /* Hero Section */
    .hero {
      padding: 84px 0 60px;
      text-align: center;
      background: radial-gradient(circle at top center, rgba(37, 99, 235, 0.14), transparent 60%);
    }

    .availability-badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: var(--accent-emerald-bg);
      color: var(--accent-emerald);
      border: 1px solid rgba(16, 185, 129, 0.25);
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 600;
      margin-bottom: 22px;
    }

    .dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--accent-emerald);
    }

    .hero h1 {
      font-size: clamp(2.3rem, 5vw, 3.6rem);
      font-weight: 800;
      line-height: 1.15;
      margin-bottom: 14px;
    }

    .hero .role-line {
      font-size: 1.1rem;
      font-weight: 600;
      color: var(--accent-emerald);
      margin-bottom: 14px;
    }

    .hero p.subtitle {
      font-size: 1.05rem;
      color: var(--text-secondary);
      max-width: 780px;
      margin: 0 auto 30px;
    }

    .hero-buttons {
      display: flex;
      justify-content: center;
      gap: 14px;
      flex-wrap: wrap;
      margin-bottom: 48px;
    }

    .btn-primary {
      background: var(--accent-blue);
      color: #ffffff;
      padding: 13px 26px;
      border-radius: 10px;
      font-weight: 600;
      font-size: 0.95rem;
      transition: background 0.2s;
    }

    .btn-primary:hover {
      background: var(--accent-blue-hover);
    }

    .btn-secondary {
      background: transparent;
      color: var(--text-primary);
      border: 1px solid var(--border-color);
      padding: 13px 26px;
      border-radius: 10px;
      font-weight: 600;
      font-size: 0.95rem;
      transition: background 0.2s;
    }

    .btn-secondary:hover {
      background: var(--bg-card);
    }

    .metrics-bar {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      background: var(--bg-card);
      border: 1px solid var(--border-color);
      border-radius: 14px;
      padding: 20px;
      box-shadow: var(--shadow);
    }

    .metric-item {
      padding: 8px 16px;
      border-right: 1px solid var(--border-color);
    }

    .metric-item:last-child {
      border-right: none;
    }

    .metric-value {
      font-size: 1.4rem;
      font-weight: 800;
      color: var(--text-primary);
      display: block;
    }

    .metric-label {
      font-size: 0.85rem;
      color: var(--text-secondary);
    }

    /* Section General */
    section {
      padding: 68px 0;
    }

    .section-tag {
      text-transform: uppercase;
      font-size: 0.78rem;
      font-weight: 700;
      letter-spacing: 0.08em;
      color: var(--accent-emerald);
      display: block;
      margin-bottom: 8px;
    }

    .section-title {
      font-size: 2rem;
      font-weight: 800;
      margin-bottom: 14px;
    }

    .section-desc {
      color: var(--text-secondary);
      max-width: 720px;
      margin-bottom: 36px;
    }

    /* Skills & Tools */
    .split-grid {
      display: grid;
      grid-template-columns: 1.4fr 1fr;
      gap: 32px;
      align-items: start;
    }

    .skills-matrix {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 12px;
    }

    .skill-item {
      background: var(--bg-card);
      border: 1px solid var(--border-color);
      border-radius: 10px;
      padding: 12px 15px;
      font-size: 0.9rem;
      font-weight: 500;
      color: var(--text-primary);
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .skill-item::before {
      content: "•";
      color: var(--accent-emerald);
      font-weight: 800;
      font-size: 1.1rem;
    }

    .card {
      background: var(--bg-card);
      border: 1px solid var(--border-color);
      border-radius: 14px;
      padding: 24px;
      transition: transform 0.2s, border-color 0.2s;
    }

    .card:hover {
      transform: translateY(-2px);
      border-color: rgba(37, 99, 235, 0.45);
    }

    .tools-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 12px;
    }

    .tool-pill {
      background: var(--bg-card);
      border: 1px solid var(--border-color);
      border-radius: 10px;
      padding: 13px 15px;
      font-weight: 600;
      font-size: 0.88rem;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .tool-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--accent-blue);
      flex-shrink: 0;
    }

    /* Experience Timeline */
    .timeline {
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    .exp-card {
      background: var(--bg-card);
      border: 1px solid var(--border-color);
      border-radius: 14px;
      padding: 26px 28px;
    }

    .exp-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 12px;
    }

    .exp-role {
      font-size: 1.15rem;
      font-weight: 700;
    }

    .exp-company {
      color: var(--accent-emerald);
      font-weight: 600;
      font-size: 0.95rem;
    }

    .exp-date {
      font-size: 0.85rem;
      color: var(--text-secondary);
      background: var(--bg-primary);
      padding: 5px 12px;
      border-radius: 999px;
      border: 1px solid var(--border-color);
    }

    .exp-list {
      margin-top: 10px;
      padding-left: 18px;
      color: var(--text-secondary);
      font-size: 0.92rem;
    }

    .exp-list li {
      margin-bottom: 6px;
    }

    /* Education Grid */
    .edu-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 20px;
    }

    .edu-year {
      display: inline-block;
      font-size: 0.8rem;
      font-weight: 700;
      color: var(--accent-emerald);
      background: var(--accent-emerald-bg);
      padding: 4px 10px;
      border-radius: 999px;
      margin-bottom: 10px;
    }

    .edu-degree {
      font-size: 1.05rem;
      font-weight: 700;
      margin-bottom: 6px;
    }

    .edu-inst {
      font-size: 0.9rem;
      color: var(--text-secondary);
      margin-bottom: 10px;
    }

    .edu-score {
      font-size: 0.92rem;
      font-weight: 700;
      color: var(--accent-blue);
    }

    /* Contact Section */
    .contact-box {
      background: var(--bg-card);
      border: 1px solid var(--border-color);
      border-radius: 18px;
      padding: 44px;
      text-align: center;
      box-shadow: var(--shadow);
    }

    .contact-links {
      display: flex;
      justify-content: center;
      gap: 14px;
      flex-wrap: wrap;
      margin-top: 28px;
    }

    .contact-pill {
      background: var(--bg-primary);
      border: 1px solid var(--border-color);
      padding: 12px 20px;
      border-radius: 10px;
      font-weight: 600;
      font-size: 0.92rem;
      transition: border-color 0.2s;
    }

    .contact-pill:hover {
      border-color: var(--accent-emerald);
    }

    footer {
      border-top: 1px solid var(--border-color);
      padding: 28px 0;
      text-align: center;
      font-size: 0.88rem;
      color: var(--text-muted);
    }

    @media (max-width: 900px) {
      .split-grid, .edu-grid {
        grid-template-columns: 1fr;
      }
      .metrics-bar {
        grid-template-columns: repeat(2, 1fr);
        gap: 16px;
      }
      .metric-item {
        border-right: none;
      }
      nav ul {
        display: none;
      }
    }

    @media (max-width: 600px) {
      .skills-matrix, .tools-grid, .metrics-bar {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>

  <!-- Header / Navigation -->
  <header>
    <div class="container nav-wrapper">
      <a href="#" class="brand">Kanu Makvana<span>.</span></a>
      <nav>
        <ul>
          <li><a href="#summary">Summary</a></li>
          <li><a href="#skills">Skills &amp; Tools</a></li>
          <li><a href="#experience">Experience</a></li>
          <li><a href="#education">Education</a></li>
          <li><a href="#contact">Contact</a></li>
        </ul>
      </nav>
      <div class="nav-actions">
        <button class="theme-btn" id="themeToggle" title="Toggle Dark/Light Mode" aria-label="Toggle Theme">🌓</button>
        <a href="#contact" class="btn-audit">Get in Touch</a>
      </div>
    </div>
  </header>

  <!-- Hero & Professional Summary -->
  <section class="hero" id="summary">
    <div class="container">
      <div class="availability-badge">
        <span class="dot"></span>
        Ahmedabad, Gujarat · +91 70963 75913
      </div>
      <h1>Kanu Makvana</h1>
      <div class="role-line">SR. SEO EXECUTIVE | GEO &amp; AEO SPECIALIST</div>
      <p class="subtitle">
        Digital Marketing Executive with 3.8+ years of experience in Search Engine Optimization (SEO), specializing in Technical SEO, On-Page SEO, Off-Page SEO, Local SEO, International SEO, and E-commerce SEO. Experienced in keyword research, competitor analysis, website performance optimization, and organic search performance analysis. Knowledge of Generative Engine Optimization (GEO), Answer Engine Optimization (AEO), AI search visibility, Looker Studio dashboard development, and AI-powered SEO automation workflows. Proficient in Google Search Console, Bing Webmaster Tools, GA4, Google Tag Manager, SEMrush, Ahrefs, Screaming Frog, PageSpeed Insights, and GTmetrix, with a focus on data-driven optimization, reporting, and search visibility.
      </p>
      <div class="hero-buttons">
        <a href="#experience" class="btn-primary">View Experience</a>
        <a href="#contact" class="btn-secondary">Contact Me</a>
      </div>

      <div class="metrics-bar">
        <div class="metric-item">
          <span class="metric-value">3.8+ Years</span>
          <span class="metric-label">SEO &amp; Search Experience</span>
        </div>
        <div class="metric-item">
          <span class="metric-value">GEO &amp; AEO</span>
          <span class="metric-label">AI Search Visibility</span>
        </div>
        <div class="metric-item">
          <span class="metric-value">Looker &amp; GA4</span>
          <span class="metric-label">Dashboards &amp; Analytics</span>
        </div>
        <div class="metric-item">
          <span class="metric-value">Sheets &amp; Apps Script</span>
          <span class="metric-label">AI SEO Automation</span>
        </div>
      </div>
    </div>
  </section>

  <!-- Skills & Tools -->
  <section id="skills">
    <div class="container">
      <span class="section-tag">Capabilities &amp; Stack</span>
      <h2 class="section-title">Core SEO, GEO/AEO &amp; Digital Marketing Skills</h2>
      <p class="section-desc">
        End-to-end execution across search engines, AI answer platforms, technical site health, analytics, and automated SEO workflows.
      </p>

      <div class="split-grid">
        <div>
          <h3 style="margin-bottom: 16px; font-size: 1.15rem;">Core SEO &amp; Digital Marketing Skills</h3>
          <div class="skills-matrix">
            <div class="skill-item">Technical SEO</div>
            <div class="skill-item">On-Page SEO</div>
            <div class="skill-item">Off-Page SEO &amp; Link Building</div>
            <div class="skill-item">Local SEO</div>
            <div class="skill-item">International SEO</div>
            <div class="skill-item">E-commerce SEO</div>
            <div class="skill-item">Generative Engine Optimization (GEO)</div>
            <div class="skill-item">Answer Engine Optimization (AEO)</div>
            <div class="skill-item">AI Search Visibility Optimization</div>
            <div class="skill-item">Keyword Research &amp; Mapping</div>
            <div class="skill-item">Competitor &amp; SERP Analysis</div>
            <div class="skill-item">Crawlability &amp; Indexability</div>
            <div class="skill-item">Core Web Vitals</div>
            <div class="skill-item">Website Speed Optimization</div>
            <div class="skill-item">Internal Linking &amp; Architecture</div>
            <div class="skill-item">XML Sitemap &amp; Robots.txt</div>
            <div class="skill-item">Canonical Tags &amp; Redirects</div>
            <div class="skill-item">SEO Content Optimization</div>
            <div class="skill-item">Structured Data &amp; Schema</div>
            <div class="skill-item">Google Business Profile</div>
            <div class="skill-item">SEO Reporting &amp; Analytics</div>
            <div class="skill-item">Sheets &amp; Apps Script</div>
            <div class="skill-item">AI SEO Automation Workflows</div>
          </div>
        </div>

        <div>
          <h3 style="margin-bottom: 16px; font-size: 1.15rem;">Platforms &amp; Tools</h3>
          <div class="tools-grid">
            <div class="tool-pill"><span class="tool-dot"></span>Google Search Console</div>
            <div class="tool-pill"><span class="tool-dot"></span>Bing Webmaster Tools</div>
            <div class="tool-pill"><span class="tool-dot"></span>GA4</div>
            <div class="tool-pill"><span class="tool-dot"></span>Google Tag Manager</div>
            <div class="tool-pill"><span class="tool-dot"></span>Looker Studio Dashboards</div>
            <div class="tool-pill"><span class="tool-dot"></span>SEMrush</div>
            <div class="tool-pill"><span class="tool-dot"></span>Ahrefs</div>
            <div class="tool-pill"><span class="tool-dot"></span>Screaming Frog</div>
            <div class="tool-pill"><span class="tool-dot"></span>PageSpeed Insights</div>
            <div class="tool-pill"><span class="tool-dot"></span>GTmetrix</div>
            <div class="tool-pill"><span class="tool-dot"></span>Google Sheets &amp; Apps Script</div>
            <div class="tool-pill"><span class="tool-dot"></span>ChatGPT, Gemini &amp; Perplexity</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Professional Experience -->
  <section id="experience">
    <div class="container">
      <span class="section-tag">Career Progression</span>
      <h2 class="section-title">Professional Experience</h2>
      <p class="section-desc">Hands-on experience across SEO strategy, technical audits, GEO/AEO optimization, reporting, and workflow automation.</p>

      <div class="timeline">
        <div class="exp-card">
          <div class="exp-header">
            <div>
              <div class="exp-role">SR. SEO Executive</div>
              <div class="exp-company">iFlair Web Technologies Pvt. Ltd. · Ahmedabad, Gujarat</div>
            </div>
            <span class="exp-date">Oct 2023 – Present</span>
          </div>
          <ul class="exp-list">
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

        <div class="exp-card">
          <div class="exp-header">
            <div>
              <div class="exp-role">SEO Executive</div>
              <div class="exp-company">Media NV · Ahmedabad, Gujarat</div>
            </div>
            <span class="exp-date">May 2023 – Nov 2023</span>
          </div>
          <ul class="exp-list">
            <li>Managed on-page and off-page SEO activities for multiple websites.</li>
            <li>Conducted keyword research and competitor analysis to identify organic growth opportunities.</li>
            <li>Optimized website content, title tags, meta descriptions, headings, and internal linking.</li>
            <li>Executed link-building and off-page SEO activities to strengthen website authority and search visibility.</li>
            <li>Monitored organic search performance through Google Search Console and analytics tools.</li>
            <li>Identified website optimization opportunities and supported ongoing SEO campaigns.</li>
          </ul>
        </div>

        <div class="exp-card">
          <div class="exp-header">
            <div>
              <div class="exp-role">SEO Executive</div>
              <div class="exp-company">Kashtbhanjan Digital · Ahmedabad, Gujarat</div>
            </div>
            <span class="exp-date">Nov 2022 – May 2023</span>
          </div>
          <ul class="exp-list">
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

        <div class="exp-card">
          <div class="exp-header">
            <div>
              <div class="exp-role">Junior SEO Executive</div>
              <div class="exp-company">Dev TechnoLabs · Ahmedabad, Gujarat</div>
            </div>
            <span class="exp-date">Jan 2022 – Aug 2022</span>
          </div>
          <ul class="exp-list">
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

  <!-- Education -->
  <section id="education">
    <div class="container">
      <span class="section-tag">Academic Background</span>
      <h2 class="section-title">Education</h2>
      <p class="section-desc">Academic qualifications across commerce and secondary education.</p>

      <div class="edu-grid">
        <div class="card">
          <span class="edu-year">2022</span>
          <div class="edu-degree">Bachelor of Commerce (B.Com)</div>
          <div class="edu-inst">Bhakta Kavi Narsinh Mehta University</div>
          <div class="edu-score">70.81%</div>
        </div>

        <div class="card">
          <span class="edu-year">2019</span>
          <div class="edu-degree">Class XII (HSC)</div>
          <div class="edu-inst">Gujarat Higher Secondary Education Board</div>
          <div class="edu-score">56.66%</div>
        </div>

        <div class="card">
          <span class="edu-year">2017</span>
          <div class="edu-degree">Class X (SSC)</div>
          <div class="edu-inst">Gujarat Secondary Education Board</div>
          <div class="edu-score">47.49%</div>
        </div>
      </div>
    </div>
  </section>

  <!-- Contact Section -->
  <section id="contact">
    <div class="container">
      <div class="contact-box">
        <span class="section-tag">Get in Touch</span>
        <h2 class="section-title">Kanu Makvana</h2>
        <p style="color: var(--text-secondary); max-width: 580px; margin: 0 auto;">
          Sr. SEO Executive | GEO &amp; AEO Specialist · Ahmedabad, Gujarat
        </p>
        <div class="contact-links">
          <a href="mailto:kanksinhmakvana@gmail.com" class="contact-pill">✉ kanksinhmakvana@gmail.com</a>
          <a href="tel:+917096375913" class="contact-pill">☎ +91 70963 75913</a>
          <a href="https://github.com/kanu-makvana" target="_blank" rel="noopener" class="contact-pill">⌥ GitHub</a>
        </div>
      </div>
    </div>
  </section>

  <footer>
    <div class="container">
      © 2026 Kanu Makvana · Ahmedabad, Gujarat · Hosted on GitHub Pages
    </div>
  </footer>

  <script>
    const themeToggle = document.getElementById('themeToggle');
    const htmlEl = document.documentElement;

    themeToggle.addEventListener('click', () => {
      const currentTheme = htmlEl.getAttribute('data-theme');
      const nextTheme = currentTheme === 'dark' ? 'light' : 'dark';
      htmlEl.setAttribute('data-theme', nextTheme);
    });
  </script>
</body>
</html>
