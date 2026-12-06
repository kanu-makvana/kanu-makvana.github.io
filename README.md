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
  <!-- Three.js for Lightweight 3D Hero Canvas -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r134/three.min.js"></script>
  <style>
    :root {
      --blue-dark: #0b2559;
      --blue-primary: #1d4ed8;
      --blue-bright: #2563eb;
      --purple-accent: #6d28d9;
      --cyan-glow: #38bdf8;
      --bg-page: #f8fafc;
      --bg-surface: #ffffff;
      --bg-tint: #eef4ff;
      --text-dark: #0f172a;
      --text-body: #475569;
      --text-muted: #64748b;
      --border-light: #e2e8f0;
      --shadow-sm: 0 4px 16px rgba(15, 23, 42, 0.05);
      --shadow-md: 0 12px 30px rgba(15, 23, 42, 0.08);
      --shadow-3d: 0 24px 48px rgba(11, 37, 89, 0.16);
    }
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      scroll-behavior: smooth;
    }
    html, body {
      font-family: 'Inter', sans-serif !important;
      background-color: var(--bg-page) !important;
      color: var(--text-dark) !important;
      line-height: 1.65;
      overflow-x: hidden;
      width: 100%;
    }
    #km-portfolio-root h1,
    #km-portfolio-root h2,
    #km-portfolio-root h3,
    #km-portfolio-root h4,
    #km-portfolio-root .logo {
      font-family: 'Plus Jakarta Sans', sans-serif !important;
      letter-spacing: -0.02em;
    }
    #km-portfolio-root a {
      text-decoration: none !important;
      color: inherit;
    }
    #km-portfolio-root .container {
      max-width: 1140px !important;
      width: 100% !important;
      margin: 0 auto !important;
      padding: 0 24px !important;
      position: relative;
      z-index: 2;
    }
    /* Top Utility Bar */
    #km-portfolio-root .top-bar {
      background: var(--blue-dark) !important;
      color: #e2e8f0 !important;
      font-size: 0.82rem;
      padding: 8px 0;
      position: relative;
      z-index: 101;
    }
    #km-portfolio-root .top-bar-inner {
      display: flex !important;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
    }
    #km-portfolio-root .top-bar-right {
      display: flex;
      gap: 18px;
      flex-wrap: wrap;
    }
    #km-portfolio-root .top-bar-right a {
      color: #e2e8f0 !important;
    }
    #km-portfolio-root .top-bar-right a:hover {
      color: #ffffff !important;
      text-decoration: underline !important;
    }
    /* Main Navbar */
    #km-portfolio-root header {
      position: sticky;
      top: 0;
      z-index: 100;
      background: rgba(255, 255, 255, 0.96) !important;
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border-light);
    }
    #km-portfolio-root .nav-inner {
      display: flex !important;
      align-items: center;
      justify-content: space-between;
      height: 72px;
    }
    #km-portfolio-root .logo {
      font-size: 1.25rem;
      font-weight: 800;
      color: var(--blue-dark) !important;
    }
    #km-portfolio-root .logo span {
      color: var(--blue-bright) !important;
    }
    #km-portfolio-root nav ul {
      display: flex !important;
      list-style: none !important;
      gap: 22px;
      margin: 0 !important;
      padding: 0 !important;
    }
    #km-portfolio-root nav a {
      font-size: 0.9rem;
      font-weight: 600;
      color: var(--text-body) !important;
      transition: color 0.2s;
    }
    #km-portfolio-root nav a:hover {
      color: var(--blue-bright) !important;
    }
    #km-portfolio-root .btn-cta {
      background: var(--blue-bright) !important;
      color: #ffffff !important;
      font-weight: 600;
      font-size: 0.88rem;
      padding: 10px 20px;
      border-radius: 8px;
      transition: transform 0.25s ease, box-shadow 0.25s ease, background 0.2s;
      display: inline-block;
    }
    #km-portfolio-root .btn-cta:hover {
      background: var(--blue-primary) !important;
      transform: translateY(-2px);
      box-shadow: 0 8px 20px rgba(37, 99, 235, 0.3);
    }
    /* 3D Hero Banner with Three.js Canvas */
    #km-portfolio-root .hero {
      position: relative;
      background: linear-gradient(135deg, #07193d 0%, #1d4ed8 65%, #4c1d95 100%) !important;
      color: #ffffff !important;
      padding: 80px 0 92px;
      min-height: auto !important;
      overflow: hidden;
      perspective: 1200px;
    }
    #hero-3d-canvas {
      position: absolute;
      top: 0;
      left: 0;
      width: 100% !important;
      height: 100% !important;
      z-index: 1;
      pointer-events: none;
      opacity: 0.85;
    }
    #km-portfolio-root .hero-grid {
      display: grid !important;
      grid-template-columns: 1.35fr 0.9fr !important;
      gap: 40px !important;
      align-items: center !important;
      width: 100% !important;
    }
    #km-portfolio-root .hero-grid > div {
      width: 100% !important;
      max-width: 100% !important;
      margin: 0 !important;
      float: none !important;
    }
    #km-portfolio-root .hero-pill {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: rgba(255, 255, 255, 0.14);
      border: 1px solid rgba(255, 255, 255, 0.28);
      backdrop-filter: blur(8px);
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 600;
      color: #ffffff !important;
      margin-bottom: 18px;
      animation: floatY 4s ease-in-out infinite;
    }
    #km-portfolio-root .hero-pill .pulse-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: #38bdf8;
      box-shadow: 0 0 10px #38bdf8;
    }
    #km-portfolio-root .hero h1 {
      font-size: clamp(2.1rem, 4.2vw, 3.2rem) !important;
      font-weight: 800;
      line-height: 1.15;
      color: #ffffff !important;
      margin-bottom: 12px;
      text-shadow: 0 6px 24px rgba(0, 0, 0, 0.25);
    }
    #km-portfolio-root .hero-role {
      font-size: 1rem;
      font-weight: 700;
      letter-spacing: 0.04em;
      color: #bfdbfe !important;
      margin-bottom: 16px;
    }
    #km-portfolio-root .hero p {
      font-size: 0.98rem;
      color: #e2e8f0 !important;
      margin-bottom: 26px;
    }
    #km-portfolio-root .hero-actions {
      display: flex;
      gap: 14px;
      flex-wrap: wrap;
    }
    #km-portfolio-root .btn-white {
      background: #ffffff !important;
      color: var(--blue-dark) !important;
      font-weight: 700;
      font-size: 0.92rem;
      padding: 12px 24px;
      border-radius: 8px;
      transition: transform 0.25s ease, box-shadow 0.25s ease;
      display: inline-block;
    }
    #km-portfolio-root .btn-white:hover {
      transform: translateY(-2px);
      box-shadow: 0 10px 24px rgba(0, 0, 0, 0.2);
    }
    #km-portfolio-root .btn-ghost-light {
      background: rgba(255, 255, 255, 0.12) !important;
      color: #ffffff !important;
      border: 1px solid rgba(255, 255, 255, 0.35);
      backdrop-filter: blur(6px);
      font-weight: 600;
      font-size: 0.92rem;
      padding: 12px 24px;
      border-radius: 8px;
      transition: transform 0.25s ease, background 0.2s;
      display: inline-block;
    }
    #km-portfolio-root .btn-ghost-light:hover {
      background: rgba(255, 255, 255, 0.2) !important;
      transform: translateY(-2px);
    }
    /* 3D Interactive Tilt Cards */
    #km-portfolio-root .tilt-3d {
      transform-style: preserve-3d;
      transition: transform 0.2s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.3s ease;
      will-change: transform;
    }
    #km-portfolio-root .tilt-3d:hover {
      box-shadow: var(--shadow-3d);
    }
    /* Quick Contact Card in Hero */
    #km-portfolio-root .hero-card {
      background: rgba(255, 255, 255, 0.98) !important;
      color: var(--text-dark) !important;
      border-radius: 18px;
      padding: 28px;
      box-shadow: 0 20px 50px rgba(7, 25, 61, 0.35);
      border: 1px solid rgba(255, 255, 255, 0.6);
      margin-top: 0 !important;
      align-self: center !important;
    }
    #km-portfolio-root .hero-card h3 {
      font-size: 1.15rem;
      color: var(--blue-dark) !important;
      margin-bottom: 6px;
      transform: translateZ(18px);
    }
    #km-portfolio-root .hero-card p.card-sub {
      font-size: 0.88rem;
      color: var(--text-body) !important;
      margin-bottom: 18px;
    }
    #km-portfolio-root .info-list {
      list-style: none !important;
      display: flex;
      flex-direction: column;
      gap: 12px;
      font-size: 0.9rem;
      margin: 0 !important;
      padding: 0 !important;
    }
    #km-portfolio-root .info-list li {
      padding: 10px 14px;
      background: var(--bg-page);
      border: 1px solid var(--border-light);
      border-radius: 10px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      transition: transform 0.2s ease, border-color 0.2s ease;
    }
    #km-portfolio-root .info-list li:hover {
      transform: translateZ(12px) translateX(3px);
      border-color: var(--blue-bright);
    }
    #km-portfolio-root .info-label {
      color: var(--text-muted);
      font-weight: 600;
      flex-shrink: 0;
    }
    #km-portfolio-root .info-val {
      color: var(--text-dark);
      font-weight: 600;
      text-align: right;
      word-break: break-word;
    }
    #km-portfolio-root .info-val a {
      color: var(--blue-bright) !important;
    }
    #km-portfolio-root .info-val a:hover {
      text-decoration: underline !important;
    }
    /* Highlights Strip with 3D Pop */
    #km-portfolio-root .highlights-strip {
      background: var(--bg-surface);
      border-bottom: 1px solid var(--border-light);
      padding: 28px 0;
      perspective: 1000px;
    }
    #km-portfolio-root .highlights-grid {
      display: grid !important;
      grid-template-columns: repeat(4, 1fr) !important;
      gap: 20px;
      text-align: center;
    }
    #km-portfolio-root .highlight-box {
      padding: 16px;
      border-radius: 12px;
      background: var(--bg-page);
      border: 1px solid var(--border-light);
      transition: transform 0.3s ease, box-shadow 0.3s ease, border-color 0.3s ease;
    }
    #km-portfolio-root .highlight-box:hover {
      transform: translateY(-6px) rotateX(6deg);
      box-shadow: var(--shadow-md);
      border-color: #bfdbfe;
    }
    #km-portfolio-root .highlight-box strong {
      display: block;
      font-size: 1.35rem;
      color: var(--blue-bright);
      font-family: 'Plus Jakarta Sans', sans-serif;
    }
    #km-portfolio-root .highlight-box span {
      font-size: 0.88rem;
      color: var(--text-body);
      font-weight: 500;
    }
    /* Sections */
    #km-portfolio-root section {
      padding: 76px 0;
      min-height: auto !important;
      perspective: 1200px;
    }
    #km-portfolio-root .section-alt {
      background: var(--bg-surface);
      border-top: 1px solid var(--border-light);
      border-bottom: 1px solid var(--border-light);
    }
    #km-portfolio-root .section-header {
      text-align: center;
      max-width: 740px;
      margin: 0 auto 44px;
    }
    #km-portfolio-root .eyebrow {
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
    #km-portfolio-root .section-header h2 {
      font-size: 2rem;
      font-weight: 800;
      color: var(--text-dark);
      margin-bottom: 10px;
    }
    #km-portfolio-root .section-header p {
      color: var(--text-body);
      font-size: 0.96rem;
    }
    /* 3D Isometric Architecture Visual Showcase */
    #km-portfolio-root .visual-3d-banner {
      background: linear-gradient(135deg, #0f172a 0%, #1e3a8a 100%);
      border-radius: 18px;
      padding: 28px 34px;
      margin-bottom: 34px;
      display: grid !important;
      grid-template-columns: 1.1fr 0.9fr !important;
      gap: 24px;
      align-items: center;
      color: #ffffff;
      box-shadow: var(--shadow-md);
      border: 1px solid rgba(56, 189, 248, 0.25);
    }
    #km-portfolio-root .visual-3d-copy h3 {
      font-size: 1.35rem;
      margin-bottom: 8px;
      color: #ffffff !important;
    }
    #km-portfolio-root .visual-3d-copy p {
      font-size: 0.92rem;
      color: #cbd5e1 !important;
      margin-bottom: 14px;
    }
    #km-portfolio-root .layer-tags {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }
    #km-portfolio-root .layer-tag {
      font-size: 0.78rem;
      font-weight: 600;
      padding: 5px 11px;
      border-radius: 999px;
      background: rgba(56, 189, 248, 0.16);
      border: 1px solid rgba(56, 189, 248, 0.35);
      color: #bae6fd;
    }
    #km-portfolio-root .iso-svg-wrap {
      display: flex;
      justify-content: center;
      align-items: center;
    }
    .iso-layer-1 { animation: floatLayer1 4.5s ease-in-out infinite; }
    .iso-layer-2 { animation: floatLayer2 4.5s ease-in-out infinite; }
    .iso-layer-3 { animation: floatLayer3 4.5s ease-in-out infinite; }
    .iso-orb { animation: pulseOrb 3s ease-in-out infinite; }
    @keyframes floatLayer1 { 0%, 100% { transform: translateY(0px); } 50% { transform: translateY(-7px); } }
    @keyframes floatLayer2 { 0%, 100% { transform: translateY(0px); } 50% { transform: translateY(-4px); } }
    @keyframes floatLayer3 { 0%, 100% { transform: translateY(0px); } 50% { transform: translateY(-2px); } }
    @keyframes pulseOrb { 0%, 100% { opacity: 0.85; transform: scale(1); } 50% { opacity: 1; transform: scale(1.06); } }
    @keyframes floatY { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-4px); } }
    /* Skills & Tools Grid */
    #km-portfolio-root .two-col {
      display: grid !important;
      grid-template-columns: 1.35fr 1fr !important;
      gap: 32px;
      align-items: start;
    }
    #km-portfolio-root .box-card {
      background: var(--bg-surface);
      border: 1px solid var(--border-light);
      border-radius: 14px;
      padding: 28px;
      box-shadow: var(--shadow-sm);
    }
    #km-portfolio-root .box-card h3 {
      font-size: 1.15rem;
      color: var(--blue-dark);
      margin-bottom: 18px;
      padding-bottom: 10px;
      border-bottom: 1px solid var(--border-light);
    }
    #km-portfolio-root .skills-grid {
      display: grid !important;
      grid-template-columns: repeat(2, 1fr) !important;
      gap: 10px;
    }
    #km-portfolio-root .skill-chip {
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
      transition: transform 0.2s ease, background 0.2s ease, border-color 0.2s ease;
    }
    #km-portfolio-root .skill-chip:hover {
      transform: translateY(-2px) translateZ(10px);
      background: #ffffff;
      border-color: var(--blue-bright);
    }
    #km-portfolio-root .skill-chip::before {
      content: "•";
      color: var(--blue-bright);
      font-size: 1.15rem;
      line-height: 1;
    }
    #km-portfolio-root .tools-list {
      display: grid !important;
      grid-template-columns: repeat(2, 1fr) !important;
      gap: 10px;
    }
    #km-portfolio-root .tool-badge {
      background: var(--bg-tint);
      color: var(--blue-dark);
      border: 1px solid #dbeafe;
      border-radius: 8px;
      padding: 11px 13px;
      font-size: 0.87rem;
      font-weight: 600;
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }
    #km-portfolio-root .tool-badge:hover {
      transform: translateY(-3px) scale(1.02);
      box-shadow: 0 8px 18px rgba(37, 99, 235, 0.14);
    }
    /* Gradient Banner Callout */
    #km-portfolio-root .gradient-band {
      background: linear-gradient(90deg, #1d4ed8 0%, #6d28d9 100%) !important;
      color: #ffffff !important;
      padding: 44px 0;
      position: relative;
      overflow: hidden;
    }
    #km-portfolio-root .gradient-band-inner {
      display: flex !important;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 20px;
    }
    #km-portfolio-root .gradient-band h3 {
      font-size: 1.45rem;
      font-weight: 800;
      color: #ffffff !important;
      margin-bottom: 6px;
    }
    #km-portfolio-root .gradient-band p {
      color: #e0e7ff !important;
      font-size: 0.94rem;
    }
    /* Experience Timeline with 3D Depth */
    #km-portfolio-root .exp-stack {
      display: flex;
      flex-direction: column;
      gap: 24px;
    }
    #km-portfolio-root .exp-item {
      background: var(--bg-surface);
      border: 1px solid var(--border-light);
      border-left: 5px solid var(--blue-bright);
      border-radius: 14px;
      padding: 26px 28px;
      box-shadow: var(--shadow-sm);
    }
    #km-portfolio-root .exp-top {
      display: flex !important;
      justify-content: space-between;
      align-items: flex-start;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 14px;
    }
    #km-portfolio-root .exp-title {
      font-size: 1.15rem;
      font-weight: 700;
      color: var(--text-dark);
    }
    #km-portfolio-root .exp-org {
      font-size: 0.94rem;
      font-weight: 600;
      color: var(--blue-bright);
    }
    #km-portfolio-root .exp-period {
      background: var(--bg-tint);
      color: var(--blue-dark);
      font-size: 0.84rem;
      font-weight: 700;
      padding: 5px 12px;
      border-radius: 999px;
    }
    #km-portfolio-root .exp-bullets {
      padding-left: 18px;
      color: var(--text-body);
      font-size: 0.92rem;
    }
    #km-portfolio-root .exp-bullets li {
      margin-bottom: 6px;
    }
    /* How I Work - SEO Workflow Grid */
    #km-portfolio-root .workflow-grid {
      display: grid !important;
      grid-template-columns: repeat(3, 1fr) !important;
      gap: 22px;
    }
    #km-portfolio-root .workflow-card {
      background: var(--bg-surface);
      border: 1px solid var(--border-light);
      border-radius: 14px;
      padding: 24px;
      box-shadow: var(--shadow-sm);
    }
    #km-portfolio-root .step-num {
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
    #km-portfolio-root .workflow-card h3 {
      font-size: 1.05rem;
      font-weight: 700;
      color: var(--text-dark);
      margin-bottom: 8px;
    }
    #km-portfolio-root .workflow-card p {
      font-size: 0.9rem;
      color: var(--text-body);
    }
    /* Proven Results Case Studies Grid */
    #km-portfolio-root .cases-grid {
      display: grid !important;
      grid-template-columns: repeat(2, 1fr) !important;
      gap: 24px;
    }
    #km-portfolio-root .case-card {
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
    #km-portfolio-root .case-top {
      display: flex !important;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
      margin-bottom: 8px;
    }
    #km-portfolio-root .case-index {
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-size: 0.82rem;
      font-weight: 800;
      color: var(--blue-bright);
      background: var(--bg-tint);
      padding: 4px 10px;
      border-radius: 999px;
    }
    #km-portfolio-root .case-industry {
      font-size: 0.82rem;
      font-weight: 600;
      color: var(--text-muted);
    }
    #km-portfolio-root .case-card h3 {
      font-size: 1.2rem;
      font-weight: 800;
      color: var(--blue-dark);
      margin-bottom: 10px;
    }
    #km-portfolio-root .case-detail {
      font-size: 0.91rem;
      color: var(--text-body);
      margin-bottom: 8px;
    }
    #km-portfolio-root .case-detail strong {
      color: var(--text-dark);
    }
    #km-portfolio-root .case-ref {
      font-size: 0.84rem;
      font-weight: 600;
      color: var(--blue-bright);
      padding-top: 10px;
      border-top: 1px solid var(--border-light);
    }
    /* Keep reveal elements visible so no empty space appears */
    #km-portfolio-root .reveal-3d {
      opacity: 1 !important;
      transform: none !important;
      transition: opacity 0.4s ease, transform 0.4s ease;
    }
    #km-portfolio-root .reveal-3d.is-visible {
      opacity: 1 !important;
      transform: none !important;
    }
    /* Footer */
    #km-portfolio-root footer {
      background: var(--blue-dark) !important;
      color: #cbd5e1 !important;
      padding: 44px 0 24px;
    }
    #km-portfolio-root .footer-grid {
      display: flex !important;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 20px;
      padding-bottom: 24px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.12);
    }
    #km-portfolio-root .footer-brand {
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-size: 1.2rem;
      font-weight: 800;
      color: #ffffff !important;
    }
    #km-portfolio-root .footer-links {
      display: flex;
      gap: 20px;
      flex-wrap: wrap;
      font-size: 0.9rem;
    }
    #km-portfolio-root .footer-links a {
      color: #cbd5e1 !important;
    }
    #km-portfolio-root .footer-links a:hover {
      color: #ffffff !important;
      text-decoration: underline !important;
    }
    #km-portfolio-root .footer-bottom {
      padding-top: 18px;
      text-align: center;
      font-size: 0.84rem;
      color: #94a3b8 !important;
    }

    /* Strip theme pseudo-elements that break CSS grids */
    #km-portfolio-root .hero-grid::before,
    #km-portfolio-root .hero-grid::after,
    #km-portfolio-root .highlights-grid::before,
    #km-portfolio-root .highlights-grid::after,
    #km-portfolio-root .two-col::before,
    #km-portfolio-root .two-col::after,
    #km-portfolio-root .workflow-grid::before,
    #km-portfolio-root .workflow-grid::after,
    #km-portfolio-root .cases-grid::before,
    #km-portfolio-root .cases-grid::after,
    #km-portfolio-root .visual-3d-banner::before,
    #km-portfolio-root .visual-3d-banner::after,
    #km-portfolio-root .skills-grid::before,
    #km-portfolio-root .skills-grid::after,
    #km-portfolio-root .tools-list::before,
    #km-portfolio-root .tools-list::after {
      content: none !important;
      display: none !important;
    }

    /* Clean up theme heading underlines and extra top spacers */
    #km-portfolio-root h1,
    #km-portfolio-root h2,
    #km-portfolio-root h3 {
      border: none !important;
      padding-bottom: 0 !important;
    }
    #km-portfolio-root h1::after,
    #km-portfolio-root h2::after {
      content: none !important;
      display: none !important;
    }
    .entry-header,
    .page-header,
    .site-header + .wp-block-spacer {
      display: none !important;
    }

    @media (max-width: 960px) {
      #km-portfolio-root .hero-grid,
      #km-portfolio-root .two-col,
      #km-portfolio-root .workflow-grid,
      #km-portfolio-root .cases-grid,
      #km-portfolio-root .visual-3d-banner {
        grid-template-columns: 1fr !important;
      }
      #km-portfolio-root .highlights-grid {
        grid-template-columns: repeat(2, 1fr) !important;
      }
      #km-portfolio-root nav ul {
        display: none !important;
      }
    }
    @media (max-width: 600px) {
      #km-portfolio-root .skills-grid,
      #km-portfolio-root .tools-list,
      #km-portfolio-root .highlights-grid {
        grid-template-columns: 1fr !important;
      }
    }
  </style>
</head>
<body>
  <div id="km-portfolio-root">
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
    <!-- Hero Section with Live 3D Particle Network -->
    <section class="hero" id="summary">
      <canvas id="hero-3d-canvas"></canvas>
      <div class="container hero-grid">
        <div>
          <span class="hero-pill"><span class="pulse-dot"></span> SEO • GEO • AEO • AI SEO Automation</span>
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
        <div class="hero-card tilt-3d" id="contact">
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
        <div class="highlight-box reveal-3d">
          <strong>3.8+ Years</strong>
          <span>SEO &amp; Search Growth</span>
        </div>
        <div class="highlight-box reveal-3d">
          <strong>GEO &amp; AEO</strong>
          <span>AI Search Visibility</span>
        </div>
        <div class="highlight-box reveal-3d">
          <strong>Looker &amp; GA4</strong>
          <span>Analytics &amp; Dashboards</span>
        </div>
        <div class="highlight-box reveal-3d">
          <strong>Apps Script</strong>
          <span>AI SEO Automation</span>
        </div>
      </div>
    </div>
    <!-- Skills & Tools Section -->
    <section id="skills">
      <div class="container">
        <div class="section-header reveal-3d">
          <span class="eyebrow">Core Competencies</span>
          <h2>SEO, GEO/AEO Skills &amp; Tools</h2>
          <p>Comprehensive capabilities across search optimization, AI answer visibility, technical performance, reporting, and workflow automation.</p>
        </div>
        <!-- 3D Isometric Search & AI Visibility Stack Visual -->
        <div class="visual-3d-banner tilt-3d reveal-3d">
          <div class="visual-3d-copy">
            <h3>3-Layer Search &amp; AI Visibility Architecture</h3>
            <p>Combining Technical SEO foundations with structured Answer Engine Optimization (AEO) and Generative Engine Optimization (GEO) for modern AI search ecosystems.</p>
            <div class="layer-tags">
              <span class="layer-tag">Layer 3: GEO &amp; LLM Citations</span>
              <span class="layer-tag">Layer 2: AEO &amp; Entity Schema</span>
              <span class="layer-tag">Layer 1: Technical &amp; Core Web Vitals</span>
            </div>
          </div>
          <div class="iso-svg-wrap">
            <svg width="310" height="215" viewBox="0 0 320 220" fill="none" xmlns="http://www.w3.org/2000/svg" aria-label="3D Isometric SEO GEO AEO Stack">
              <defs>
                <linearGradient id="gradTop" x1="60" y1="30" x2="260" y2="110" gradientUnits="userSpaceOnUse">
                  <stop offset="0%" stop-color="#38bdf8" />
                  <stop offset="100%" stop-color="#818cf8" />
                </linearGradient>
                <linearGradient id="gradMid" x1="60" y1="80" x2="260" y2="160" gradientUnits="userSpaceOnUse">
                  <stop offset="0%" stop-color="#2563eb" />
                  <stop offset="100%" stop-color="#7c3aed" />
                </linearGradient>
                <linearGradient id="gradBot" x1="60" y1="125" x2="260" y2="205" gradientUnits="userSpaceOnUse">
                  <stop offset="0%" stop-color="#1e3a8a" />
                  <stop offset="100%" stop-color="#312e81" />
                </linearGradient>
              </defs>
              <!-- Bottom Isometric Plate: Technical SEO -->
              <g class="iso-layer-3">
                <polygon points="160,122 265,160 160,198 55,160" fill="url(#gradBot)" stroke="#60a5fa" stroke-width="1.5" />
                <polygon points="55,160 160,198 160,208 55,170" fill="#172554" />
                <polygon points="265,160 160,198 160,208 265,170" fill="#1e1b4b" />
                <text x="160" y="164" text-anchor="middle" fill="#bfdbfe" font-family="Plus Jakarta Sans, sans-serif" font-size="11" font-weight="700">TECHNICAL SEO &amp; CRAWL</text>
              </g>
              <!-- Middle Isometric Plate: AEO & Schema -->
              <g class="iso-layer-2">
                <polygon points="160,78 265,116 160,154 55,116" fill="url(#gradMid)" stroke="#93c5fd" stroke-width="1.5" fill-opacity="0.92" />
                <polygon points="55,116 160,154 160,163 55,125" fill="#1d4ed8" />
                <polygon points="265,116 160,154 160,163 265,125" fill="#5b21b6" />
                <text x="160" y="120" text-anchor="middle" fill="#ffffff" font-family="Plus Jakarta Sans, sans-serif" font-size="11" font-weight="700">AEO &amp; ENTITY SCHEMA</text>
              </g>
              <!-- Top Isometric Plate: GEO & AI Search -->
              <g class="iso-layer-1">
                <polygon points="160,34 265,72 160,110 55,72" fill="url(#gradTop)" stroke="#e0f2fe" stroke-width="1.8" fill-opacity="0.95" />
                <polygon points="55,72 160,110 160,118 55,80" fill="#0284c7" />
                <polygon points="265,72 160,110 160,118 265,80" fill="#4f46e5" />
                <text x="160" y="76" text-anchor="middle" fill="#0f172a" font-family="Plus Jakarta Sans, sans-serif" font-size="11.5" font-weight="800">GEO &amp; AI VISIBILITY</text>
              </g>
              <!-- Floating 3D Signal Nodes -->
              <g class="iso-orb">
                <circle cx="160" cy="18" r="6" fill="#38bdf8" />
                <line x1="160" y1="24" x2="160" y2="34" stroke="#7dd3fc" stroke-width="1.5" stroke-dasharray="2 2" />
                <circle cx="42" cy="95" r="4" fill="#a78bfa" />
                <circle cx="278" cy="95" r="4" fill="#38bdf8" />
              </g>
            </svg>
          </div>
        </div>
        <div class="two-col">
          <div class="box-card tilt-3d reveal-3d">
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
          <div class="box-card tilt-3d reveal-3d">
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
        <div class="section-header reveal-3d">
          <span class="eyebrow">Career History</span>
          <h2>Professional Experience</h2>
          <p>Role-by-role breakdown of SEO strategy, technical audits, GEO/AEO optimization, analytics, and automation.</p>
        </div>
        <div class="exp-stack">
          <div class="exp-item tilt-3d reveal-3d">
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
          <div class="exp-item tilt-3d reveal-3d">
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
          <div class="exp-item tilt-3d reveal-3d">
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
          <div class="exp-item tilt-3d reveal-3d">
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
        <div class="section-header reveal-3d">
          <span class="eyebrow">Process &amp; Execution</span>
          <h2>How I Work – SEO Workflow</h2>
          <p>A structured 9-step methodology from initial discovery and technical auditing to tracking, reporting, and continuous optimization.</p>
        </div>
        <div class="workflow-grid">
          <div class="workflow-card tilt-3d reveal-3d">
            <span class="step-num">1</span>
            <h3>Business &amp; Website Understanding</h3>
            <p>Understand the business model, target audience, services, website structure and business goals.</p>
          </div>
          <div class="workflow-card tilt-3d reveal-3d">
            <span class="step-num">2</span>
            <h3>SEO Audit &amp; Analysis</h3>
            <p>Review technical SEO, on-page SEO, website performance, crawlability, indexability and existing issues.</p>
          </div>
          <div class="workflow-card tilt-3d reveal-3d">
            <span class="step-num">3</span>
            <h3>Keyword &amp; Competitor Research</h3>
            <p>Research relevant keywords, search intent, competitors and organic search opportunities.</p>
          </div>
          <div class="workflow-card tilt-3d reveal-3d">
            <span class="step-num">4</span>
            <h3>SEO Strategy Development</h3>
            <p>Create a practical SEO strategy based on business goals, keyword opportunities and competitor analysis.</p>
          </div>
          <div class="workflow-card tilt-3d reveal-3d">
            <span class="step-num">5</span>
            <h3>On-Page &amp; Technical Optimization</h3>
            <p>Improve website structure, metadata, content, internal linking, technical health and user experience.</p>
          </div>
          <div class="workflow-card tilt-3d reveal-3d">
            <span class="step-num">6</span>
            <h3>Content &amp; Off-Page SEO</h3>
            <p>Identify content opportunities and build relevant, ethical backlink opportunities.</p>
          </div>
          <div class="workflow-card tilt-3d reveal-3d">
            <span class="step-num">7</span>
            <h3>Local &amp; International SEO</h3>
            <p>Improve local search visibility, Google Business Profile optimization and international targeting where relevant.</p>
          </div>
          <div class="workflow-card tilt-3d reveal-3d">
            <span class="step-num">8</span>
            <h3>Performance Tracking &amp; Reporting</h3>
            <p>Monitor organic traffic, impressions, clicks, rankings and conversions using Google Search Console and GA4.</p>
          </div>
          <div class="workflow-card tilt-3d reveal-3d">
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
        <div class="section-header reveal-3d">
          <span class="eyebrow">Portfolio Highlights</span>
          <h2>Proven Results Case Studies</h2>
          <p>Industry-focused SEO work across recruitment, e-commerce, healthcare, dental, hospitality, and photography.</p>
        </div>
        <div class="cases-grid">
          <!-- 01 -->
          <div class="case-card tilt-3d reveal-3d">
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
          <!-- 02 -->
          <div class="case-card tilt-3d reveal-3d">
            <div>
              <div class="case-top">
                <span class="case-index">02</span>
                <span class="case-industry">Industry: E-commerce &amp; EMF Protection Products</span>
              </div>
              <h3>ESMOĞ-Shop</h3>
              <p class="case-detail"><strong>Goal:</strong> Increase organic visibility and attract potential customers searching for EMF protection products.</p>
              <p class="case-detail"><strong>SEO Focus:</strong> E-commerce SEO, product and category page optimization, transactional keyword targeting, and technical SEO.</p>
              <p class="case-detail"><strong>Results:</strong> The website has an extensive product-category structure covering shielding products, fabrics, clothing, measuring equipment, and accessories. German and English versions also provide opportunities to target different language-based search audiences.</p>
            </div>
            <div class="case-ref">ESMOĞ-Shop</div>
          </div>
          <!-- 03 -->
          <div class="case-card tilt-3d reveal-3d">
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
          <!-- 04 -->
          <div class="case-card tilt-3d reveal-3d">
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
          <!-- 05 -->
          <div class="case-card tilt-3d reveal-3d">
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
          <!-- 06 -->
          <div class="case-card tilt-3d reveal-3d">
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
          <!-- 07 -->
          <div class="case-card tilt-3d reveal-3d">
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
          <!-- 08 -->
          <div class="case-card tilt-3d reveal-3d">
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
            <a href="#summary">Summary</a>
            <a href="#skills">Skills &amp; Tools</a>
            <a href="#experience">Experience</a>
            <a href="#workflow">SEO Workflow</a>
            <a href="#case-studies">Case Studies</a>
            <a href="mailto:kanksinhmakvana@gmail.com">kanksinhmakvana@gmail.com</a>
            <a href="https://www.linkedin.com/in/kanu-makvana/" target="_blank" rel="noopener noreferrer">LinkedIn</a>
          </div>
        </div>
        <div class="footer-bottom">
          &copy; 2026 Kanu Makvana · Sr. SEO Executive | GEO &amp; AEO Specialist · Ahmedabad, Gujarat
        </div>
      </div>
    </footer>
  </div>
  <!-- 3D Interactions & Three.js Hero Animation Script -->
  <script>
    // 1. Three.js 3D Search & AI Knowledge Network in Hero Section
    (function initHero3D() {
      const canvas = document.getElementById('hero-3d-canvas');
      const hero = document.querySelector('#km-portfolio-root .hero');
      if (!canvas || !hero || typeof THREE === 'undefined') return;
      const scene = new THREE.Scene();
      const camera = new THREE.PerspectiveCamera(60, hero.clientWidth / hero.clientHeight, 0.1, 1000);
      camera.position.z = 32;
      const renderer = new THREE.WebGLRenderer({ canvas: canvas, alpha: true, antialias: true });
      renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
      renderer.setSize(hero.clientWidth, hero.clientHeight);
      // Wireframe 3D Icosahedron (Represents Global Search & AI Entity Graph)
      const group = new THREE.Group();
      scene.add(group);
      const geo = new THREE.IcosahedronGeometry(14, 1);
      const wireMat = new THREE.MeshBasicMaterial({
        color: 0x7dd3fc,
        wireframe: true,
        transparent: true,
        opacity: 0.22
      });
      const mesh = new THREE.Mesh(geo, wireMat);
      mesh.position.set(10, 0, -4);
      group.add(mesh);
      // Glowing Particles around the Sphere
      const particlesCount = 90;
      const positions = new Float32Array(particlesCount * 3);
      for (let i = 0; i < particlesCount * 3; i += 3) {
        positions[i] = (Math.random() - 0.5) * 58;
        positions[i + 1] = (Math.random() - 0.5) * 34;
        positions[i + 2] = (Math.random() - 0.5) * 28;
      }
      const partGeo = new THREE.BufferGeometry();
      partGeo.setAttribute('position', new THREE.BufferAttribute(positions, 3));
      const partMat = new THREE.PointsMaterial({
        color: 0xbae6fd,
        size: 0.35,
        transparent: true,
        opacity: 0.75
      });
      const particles = new THREE.Points(partGeo, partMat);
      group.add(particles);
      let mouseX = 0;
      let mouseY = 0;
      window.addEventListener('mousemove', (e) => {
        mouseX = (e.clientX / window.innerWidth - 0.5) * 0.6;
        mouseY = (e.clientY / window.innerHeight - 0.5) * 0.6;
      });
      window.addEventListener('resize', () => {
        camera.aspect = hero.clientWidth / hero.clientHeight;
        camera.updateProjectionMatrix();
        renderer.setSize(hero.clientWidth, hero.clientHeight);
      });
      function animate() {
        requestAnimationFrame(animate);
        mesh.rotation.y += 0.0025;
        mesh.rotation.x += 0.0012;
        particles.rotation.y -= 0.001;
        group.rotation.y += (mouseX - group.rotation.y) * 0.05;
        group.rotation.x += (mouseY - group.rotation.x) * 0.05;
        renderer.render(scene, camera);
      }
      animate();
    })();
    // 2. Interactive 3D Mouse Tilt on Cards
    document.querySelectorAll('#km-portfolio-root .tilt-3d').forEach((card) => {
      card.addEventListener('mousemove', (e) => {
        const rect = card.getBoundingClientRect();
        const x = e.clientX - rect.left;
        const y = e.clientY - rect.top;
        const centerX = rect.width / 2;
        const centerY = rect.height / 2;
        const rotateX = ((y - centerY) / centerY) * -4;
        const rotateY = ((x - centerX) / centerX) * 4;
        card.style.transform = `perspective(1000px) rotateX(${rotateX.toFixed(2)}deg) rotateY(${rotateY.toFixed(2)}deg) translateY(-4px)`;
      });
      card.addEventListener('mouseleave', () => {
        card.style.transform = 'perspective(1000px) rotateX(0deg) rotateY(0deg) translateY(0)';
      });
    });
    // 3. 3D Scroll Reveal Observer
    const observer = new IntersectionObserver((entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('is-visible');
        }
      });
    }, { threshold: 0.01 });
    document.querySelectorAll('#km-portfolio-root .reveal-3d').forEach((el) => observer.observe(el));
  </script>
</body>
</html>
