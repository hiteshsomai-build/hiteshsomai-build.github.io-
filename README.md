<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ads&amp;Co. — Social Ad Strategy for NZ Businesses</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=Inter:wght@300;400;500;600&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --white: #FFFFFF;
    --off-white: #F5F5F3;
    --light-grey: #EBEBEA;
    --mid-grey: #C8C8C5;
    --slate: #888885;
    --dark: #1A1A18;
    --black: #0D0D0C;
    --green: #00E87A;
    --green-dim: rgba(0,232,122,0.12);
    --green-dark: #00C268;
    --border: #E2E2E0;
    --border-dark: rgba(0,0,0,0.08);
    --card-bg: #FAFAF9;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }

  body {
    background: var(--white);
    color: var(--black);
    font-family: 'Inter', sans-serif;
    font-size: 16px;
    line-height: 1.6;
    overflow-x: hidden;
  }

  /* ── NAV ── */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 20px 52px;
    background: rgba(255,255,255,0.92);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid var(--border);
  }

  .nav-logo {
    font-family: 'Syne', sans-serif;
    font-weight: 800;
    font-size: 1.2rem;
    letter-spacing: -0.03em;
    color: var(--black);
    text-decoration: none;
  }
  .nav-logo span { color: var(--green-dark); }

  .nav-links { display: flex; gap: 36px; list-style: none; }
  .nav-links a {
    color: var(--slate);
    text-decoration: none;
    font-size: 0.875rem;
    font-weight: 500;
    transition: color 0.2s;
  }
  .nav-links a:hover { color: var(--black); }

  .nav-cta {
    background: var(--black) !important;
    color: var(--white) !important;
    padding: 10px 22px;
    border-radius: 6px;
    font-weight: 600 !important;
    transition: background 0.2s !important;
  }
  .nav-cta:hover { background: var(--dark) !important; }

  /* ── HERO ── */
  .hero {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 140px 52px 80px;
    position: relative;
    overflow: hidden;
    background: var(--white);
  }

  .hero-grid-bg {
    position: absolute;
    inset: 0;
    background-image:
      linear-gradient(var(--border) 1px, transparent 1px),
      linear-gradient(90deg, var(--border) 1px, transparent 1px);
    background-size: 60px 60px;
    opacity: 0.5;
    pointer-events: none;
  }

  .hero-green-blob {
    position: absolute;
    top: -120px; right: -100px;
    width: 500px; height: 500px;
    background: radial-gradient(circle, rgba(0,232,122,0.18) 0%, transparent 70%);
    pointer-events: none;
  }

  .hero-eyebrow {
    font-family: 'DM Mono', monospace;
    font-size: 0.72rem;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: var(--green-dark);
    margin-bottom: 24px;
    display: flex;
    align-items: center;
    gap: 10px;
    position: relative;
  }
  .hero-eyebrow::before {
    content: '';
    display: inline-block;
    width: 28px; height: 2px;
    background: var(--green-dark);
  }

  .hero h1 {
    font-family: 'Syne', sans-serif;
    font-weight: 800;
    font-size: clamp(2.8rem, 6vw, 5.4rem);
    line-height: 1.03;
    letter-spacing: -0.04em;
    max-width: 860px;
    margin-bottom: 28px;
    position: relative;
    color: var(--black);
  }
  .hero h1 em {
    font-style: normal;
    color: var(--green-dark);
    position: relative;
  }

  .hero-sub {
    font-size: 1.08rem;
    color: var(--slate);
    max-width: 500px;
    line-height: 1.75;
    margin-bottom: 44px;
    position: relative;
  }

  .hero-actions {
    display: flex;
    gap: 14px;
    flex-wrap: wrap;
    align-items: center;
    position: relative;
  }

  .btn-primary {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: var(--black);
    color: var(--white);
    padding: 15px 28px;
    border-radius: 8px;
    font-weight: 600;
    font-size: 0.92rem;
    text-decoration: none;
    transition: background 0.2s, transform 0.15s;
    border: none;
    cursor: pointer;
  }
  .btn-primary:hover { background: var(--dark); transform: translateY(-1px); }

  .btn-secondary {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: transparent;
    color: var(--black);
    padding: 15px 28px;
    border-radius: 8px;
    font-weight: 500;
    font-size: 0.92rem;
    text-decoration: none;
    border: 1.5px solid var(--border);
    transition: border-color 0.2s, background 0.2s;
  }
  .btn-secondary:hover { border-color: var(--black); }

  /* Platform ticker */
  .platform-bar {
    margin-top: 80px;
    border-top: 1.5px solid var(--border);
    border-bottom: 1.5px solid var(--border);
    padding: 16px 0;
    overflow: hidden;
    position: relative;
  }
  .platform-bar::before,
  .platform-bar::after {
    content: '';
    position: absolute;
    top: 0; bottom: 0;
    width: 80px;
    z-index: 2;
  }
  .platform-bar::before { left: 0; background: linear-gradient(to right, var(--white), transparent); }
  .platform-bar::after  { right: 0; background: linear-gradient(to left, var(--white), transparent); }

  .ticker-track {
    display: flex;
    gap: 52px;
    animation: ticker 22s linear infinite;
    width: max-content;
    align-items: center;
  }
  @keyframes ticker { from { transform: translateX(0); } to { transform: translateX(-50%); } }

  .ticker-item {
    display: flex;
    align-items: center;
    gap: 8px;
    font-family: 'DM Mono', monospace;
    font-size: 0.75rem;
    letter-spacing: 0.1em;
    color: var(--slate);
    white-space: nowrap;
    text-transform: uppercase;
  }
  .ticker-dot {
    width: 6px; height: 6px;
    border-radius: 50%;
    background: var(--green-dark);
    flex-shrink: 0;
  }

  /* ── SECTIONS ── */
  section { padding: 100px 52px; }

  .section-eyebrow {
    font-family: 'DM Mono', monospace;
    font-size: 0.7rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--green-dark);
    margin-bottom: 14px;
  }

  .section-title {
    font-family: 'Syne', sans-serif;
    font-weight: 800;
    font-size: clamp(1.9rem, 4vw, 3rem);
    letter-spacing: -0.03em;
    line-height: 1.1;
    margin-bottom: 18px;
    color: var(--black);
  }

  .section-sub {
    font-size: 0.98rem;
    color: var(--slate);
    max-width: 540px;
    line-height: 1.75;
    margin-bottom: 60px;
  }

  /* ── PROOF BAR ── */
  .proof-bar {
    background: var(--black);
    padding: 0 52px;
  }
  .proof-bar-inner {
    max-width: 1100px;
    margin: 0 auto;
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 0;
    padding: 52px 0;
  }
  .proof-stat {
    padding: 0 48px;
    border-right: 1px solid rgba(255,255,255,0.1);
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  .proof-stat:first-child { padding-left: 0; }
  .proof-stat:last-child { border-right: none; }

  .proof-number {
    font-family: 'Syne', sans-serif;
    font-weight: 800;
    font-size: 2.8rem;
    letter-spacing: -0.04em;
    color: var(--white);
    line-height: 1;
  }
  .proof-number span { color: var(--green); }
  .proof-label {
    font-size: 0.84rem;
    color: rgba(255,255,255,0.45);
    line-height: 1.45;
  }

  /* ── PRODUCTS ── */
  .products-section { background: var(--off-white); }

  .products-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 18px;
    max-width: 1180px;
    margin: 0 auto;
  }

  .product-card {
    background: var(--white);
    border: 1.5px solid var(--border);
    border-radius: 16px;
    padding: 36px;
    display: flex;
    flex-direction: column;
    gap: 18px;
    transition: border-color 0.2s, box-shadow 0.2s, transform 0.2s;
  }
  .product-card:hover {
    border-color: var(--black);
    box-shadow: 0 8px 32px rgba(0,0,0,0.07);
    transform: translateY(-2px);
  }
  .product-card.featured {
    border-color: var(--black);
    background: var(--black);
    color: var(--white);
  }
  .product-card.featured .product-desc,
  .product-card.featured .product-features li { color: rgba(255,255,255,0.6); }
  .product-card.featured .product-name { color: var(--white); }
  .product-card.featured:hover { border-color: var(--green); }

  .featured-badge {
    display: inline-block;
    background: var(--green);
    color: var(--black);
    font-family: 'DM Mono', monospace;
    font-size: 0.63rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    padding: 4px 10px;
    border-radius: 20px;
    font-weight: 500;
    width: fit-content;
    margin-bottom: -4px;
  }

  .product-icon {
    width: 46px; height: 46px;
    border-radius: 10px;
    background: var(--off-white);
    border: 1.5px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.25rem;
    flex-shrink: 0;
  }
  .featured .product-icon { background: rgba(255,255,255,0.08); border-color: rgba(255,255,255,0.12); }

  .product-name {
    font-family: 'Syne', sans-serif;
    font-weight: 700;
    font-size: 1.2rem;
    letter-spacing: -0.02em;
    color: var(--black);
  }

  .product-price {
    display: flex;
    align-items: baseline;
    gap: 5px;
  }
  .price-amount {
    font-family: 'Syne', sans-serif;
    font-weight: 800;
    font-size: 2rem;
    letter-spacing: -0.04em;
    color: var(--green-dark);
  }
  .featured .price-amount { color: var(--green); }
  .price-period {
    font-size: 0.78rem;
    color: var(--slate);
    font-family: 'DM Mono', monospace;
  }
  .featured .price-period { color: rgba(255,255,255,0.4); }

  .product-desc {
    font-size: 0.88rem;
    color: var(--slate);
    line-height: 1.65;
    flex: 1;
  }

  .product-features { list-style: none; display: flex; flex-direction: column; gap: 9px; }
  .product-features li {
    font-size: 0.85rem;
    color: var(--slate);
    display: flex;
    align-items: flex-start;
    gap: 9px;
    line-height: 1.4;
  }
  .product-features li::before {
    content: '→';
    color: var(--green-dark);
    flex-shrink: 0;
    font-family: 'DM Mono', monospace;
    font-size: 0.78rem;
    margin-top: 1px;
  }
  .featured .product-features li::before { color: var(--green); }

  .product-cta {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    background: var(--off-white);
    color: var(--black);
    border: 1.5px solid var(--border);
    padding: 12px 22px;
    border-radius: 8px;
    font-weight: 600;
    font-size: 0.88rem;
    text-decoration: none;
    transition: all 0.2s;
    cursor: pointer;
    margin-top: auto;
  }
  .product-cta:hover { background: var(--black); color: var(--white); border-color: var(--black); }
  .featured .product-cta {
    background: var(--green);
    color: var(--black);
    border-color: var(--green);
  }
  .featured .product-cta:hover { background: var(--green-dark); border-color: var(--green-dark); }

  /* ── PLATFORMS ── */
  .platforms-section { background: var(--white); padding: 80px 52px; }

  .platforms-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(130px, 1fr));
    gap: 12px;
    max-width: 1100px;
    margin: 0 auto;
  }

  .platform-pill {
    background: var(--card-bg);
    border: 1.5px solid var(--border);
    border-radius: 10px;
    padding: 18px 14px;
    text-align: center;
    font-family: 'DM Mono', monospace;
    font-size: 0.72rem;
    letter-spacing: 0.07em;
    color: var(--slate);
    text-transform: uppercase;
    transition: all 0.2s;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 9px;
  }
  .platform-pill:hover { border-color: var(--black); color: var(--black); background: var(--white); }
  .platform-pill-icon { font-size: 1.4rem; }

  /* ── HOW IT WORKS ── */
  .how-section { background: var(--off-white); }

  .steps-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 28px;
    max-width: 1100px;
    margin: 0 auto;
  }
  .step-card { display: flex; flex-direction: column; gap: 14px; }
  .step-num {
    font-family: 'DM Mono', monospace;
    font-size: 0.68rem;
    letter-spacing: 0.15em;
    color: var(--green-dark);
    text-transform: uppercase;
  }
  .step-title {
    font-family: 'Syne', sans-serif;
    font-weight: 700;
    font-size: 1.05rem;
    letter-spacing: -0.02em;
    color: var(--black);
  }
  .step-desc { font-size: 0.86rem; color: var(--slate); line-height: 1.65; }

  /* ── CASE STUDY ── */
  .case-section { background: var(--white); padding: 100px 52px; }

  .case-card {
    max-width: 1100px;
    margin: 0 auto;
    background: var(--black);
    border-radius: 20px;
    padding: 60px;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 60px;
    align-items: center;
  }

  .case-tag {
    font-family: 'DM Mono', monospace;
    font-size: 0.68rem;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: var(--green);
    background: rgba(0,232,122,0.1);
    border: 1px solid rgba(0,232,122,0.2);
    display: inline-block;
    padding: 5px 12px;
    border-radius: 20px;
    margin-bottom: 20px;
  }
  .case-title {
    font-family: 'Syne', sans-serif;
    font-weight: 800;
    font-size: 2rem;
    letter-spacing: -0.03em;
    line-height: 1.15;
    margin-bottom: 16px;
    color: var(--white);
  }
  .case-desc { font-size: 0.92rem; color: rgba(255,255,255,0.5); line-height: 1.7; margin-bottom: 32px; }

  .case-metrics { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
  .metric-block {
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(255,255,255,0.08);
    border-radius: 12px;
    padding: 20px;
  }
  .metric-val {
    font-family: 'Syne', sans-serif;
    font-weight: 800;
    font-size: 1.9rem;
    letter-spacing: -0.04em;
    color: var(--white);
    line-height: 1;
    margin-bottom: 4px;
  }
  .metric-val .up { color: var(--green); }
  .metric-lbl { font-size: 0.73rem; color: rgba(255,255,255,0.35); font-family: 'DM Mono', monospace; letter-spacing: 0.06em; text-transform: uppercase; }

  .case-quote-block { display: flex; flex-direction: column; gap: 24px; justify-content: center; }
  .case-quote {
    font-family: 'Syne', sans-serif;
    font-size: 1.3rem;
    font-weight: 600;
    line-height: 1.48;
    letter-spacing: -0.02em;
    color: var(--white);
  }
  .case-quote::before {
    content: '"';
    color: var(--green);
    font-size: 3rem;
    line-height: 0.5;
    display: block;
    margin-bottom: 14px;
    font-family: Georgia, serif;
  }
  .case-attrib { font-size: 0.8rem; color: rgba(255,255,255,0.35); display: flex; flex-direction: column; gap: 2px; }
  .case-attrib strong { color: rgba(255,255,255,0.7); font-weight: 600; font-size: 0.86rem; }

  /* ── SESSION ── */
  .session-section { background: var(--off-white); padding: 100px 52px; }

  .session-card {
    max-width: 820px;
    margin: 0 auto;
    background: var(--white);
    border: 1.5px solid var(--border);
    border-radius: 20px;
    padding: 56px;
    display: flex;
    flex-direction: column;
    gap: 30px;
    position: relative;
    overflow: hidden;
  }
  .session-card::before {
    content: '';
    position: absolute;
    top: -60px; right: -60px;
    width: 220px; height: 220px;
    background: radial-gradient(circle, rgba(0,232,122,0.14), transparent 70%);
    pointer-events: none;
  }
  .session-header { display: flex; align-items: flex-start; justify-content: space-between; gap: 20px; flex-wrap: wrap; }
  .session-title { font-family: 'Syne', sans-serif; font-weight: 800; font-size: 1.7rem; letter-spacing: -0.03em; color: var(--black); }
  .session-badge {
    background: var(--green-dim);
    border: 1px solid rgba(0,194,104,0.25);
    color: var(--green-dark);
    font-family: 'DM Mono', monospace;
    font-size: 0.68rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    padding: 6px 14px;
    border-radius: 20px;
    flex-shrink: 0;
    margin-top: 6px;
  }
  .session-pricing { display: flex; align-items: baseline; gap: 8px; flex-wrap: wrap; }
  .session-price-from { font-size: 0.82rem; color: var(--slate); font-family: 'DM Mono', monospace; }
  .session-price-val { font-family: 'Syne', sans-serif; font-weight: 800; font-size: 2.6rem; letter-spacing: -0.04em; color: var(--black); line-height: 1; }
  .session-price-dur { font-size: 0.82rem; color: var(--slate); }
  .session-body { font-size: 0.93rem; color: var(--slate); line-height: 1.72; }

  .session-topics { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  .topic-chip {
    background: var(--off-white);
    border: 1.5px solid var(--border);
    border-radius: 8px;
    padding: 12px 14px;
    font-size: 0.83rem;
    color: var(--black);
    display: flex;
    align-items: center;
    gap: 10px;
  }

  /* ── CTA ── */
  .cta-section { background: var(--black); padding: 120px 52px; text-align: center; }
  .cta-inner { max-width: 600px; margin: 0 auto; }
  .cta-title {
    font-family: 'Syne', sans-serif;
    font-weight: 800;
    font-size: clamp(2rem, 5vw, 3.4rem);
    letter-spacing: -0.035em;
    line-height: 1.08;
    margin-bottom: 20px;
    color: var(--white);
  }
  .cta-title span { color: var(--green); }
  .cta-sub { font-size: 0.98rem; color: rgba(255,255,255,0.45); margin-bottom: 40px; line-height: 1.7; }
  .cta-actions { display: flex; gap: 14px; justify-content: center; flex-wrap: wrap; }
  .btn-cta-primary {
    display: inline-flex;
    align-items: center;
    background: var(--green);
    color: var(--black);
    padding: 15px 30px;
    border-radius: 8px;
    font-weight: 700;
    font-size: 0.92rem;
    text-decoration: none;
    transition: background 0.2s, transform 0.15s;
  }
  .btn-cta-primary:hover { background: var(--green-dark); transform: translateY(-1px); }
  .btn-cta-secondary {
    display: inline-flex;
    align-items: center;
    background: transparent;
    color: var(--white);
    padding: 15px 30px;
    border-radius: 8px;
    font-weight: 500;
    font-size: 0.92rem;
    text-decoration: none;
    border: 1.5px solid rgba(255,255,255,0.15);
    transition: border-color 0.2s;
  }
  .btn-cta-secondary:hover { border-color: rgba(255,255,255,0.4); }

  /* ── FOOTER ── */
  footer {
    padding: 36px 52px;
    border-top: 1px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 18px;
    background: var(--white);
  }
  .footer-logo {
    font-family: 'Syne', sans-serif;
    font-weight: 800;
    font-size: 1rem;
    letter-spacing: -0.02em;
    color: var(--black);
    text-decoration: none;
  }
  .footer-logo span { color: var(--green-dark); }
  .footer-copy { font-size: 0.75rem; color: var(--slate); font-family: 'DM Mono', monospace; }
  .footer-links { display: flex; gap: 26px; list-style: none; }
  .footer-links a { font-size: 0.8rem; color: var(--slate); text-decoration: none; transition: color 0.2s; }
  .footer-links a:hover { color: var(--black); }

  /* ── RESPONSIVE ── */
  @media (max-width: 768px) {
    nav { padding: 16px 20px; }
    .nav-links { display: none; }
    section, .hero, .platforms-section, .session-section, .case-section, .cta-section, .proof-bar { padding-left: 20px; padding-right: 20px; }
    .proof-bar-inner { grid-template-columns: 1fr; padding: 36px 0; }
    .proof-stat { border-right: none; border-bottom: 1px solid rgba(255,255,255,0.1); padding: 20px 0; }
    .proof-stat:last-child { border-bottom: none; }
    .case-card { grid-template-columns: 1fr; padding: 32px; gap: 36px; }
    .session-card { padding: 30px; }
    .session-topics { grid-template-columns: 1fr; }
    footer { flex-direction: column; text-align: center; }
  }

  @media (prefers-reduced-motion: reduce) {
    .ticker-track { animation: none; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <a class="nav-logo" href="#">Ads<span>&amp;Co.</span></a>
  <ul class="nav-links">
    <li><a href="#products">Products</a></li>
    <li><a href="#platforms">Platforms</a></li>
    <li><a href="#results">Results</a></li>
    <li><a href="#session">Strategy Session</a></li>
    <li><a class="nav-cta" href="#cta">Book a Call</a></li>
  </ul>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-grid-bg"></div>
  <div class="hero-green-blob"></div>

  <div class="hero-eyebrow">Paid Social &amp; Digital Ad Specialists · New Zealand</div>

  <h1>Your business deserves to be <em>seen</em> by the right people.</h1>

  <p class="hero-sub">
    We build and run ad systems for NZ businesses — on Meta, Google, TikTok, TVNZ, Spotify and more. No vague retainers. Clear products, measurable results.
  </p>

  <div class="hero-actions">
    <a href="#products" class="btn-primary">See our products →</a>
    <a href="#session" class="btn-secondary">Book a strategy session</a>
  </div>

  <div class="platform-bar">
    <div class="ticker-track">
      <div class="ticker-item"><span class="ticker-dot"></span>Meta Ads</div>
      <div class="ticker-item"><span class="ticker-dot"></span>Google Ads</div>
      <div class="ticker-item"><span class="ticker-dot"></span>TikTok Ads</div>
      <div class="ticker-item"><span class="ticker-dot"></span>Snapchat Ads</div>
      <div class="ticker-item"><span class="ticker-dot"></span>Spotify Ads</div>
      <div class="ticker-item"><span class="ticker-dot"></span>TVNZ AdHub</div>
      <div class="ticker-item"><span class="ticker-dot"></span>Instagram</div>
      <div class="ticker-item"><span class="ticker-dot"></span>YouTube Ads</div>
      <div class="ticker-item"><span class="ticker-dot"></span>Pinterest Ads</div>
      <div class="ticker-item"><span class="ticker-dot"></span>LinkedIn Ads</div>
      <!-- duplicate for seamless loop -->
      <div class="ticker-item"><span class="ticker-dot"></span>Meta Ads</div>
      <div class="ticker-item"><span class="ticker-dot"></span>Google Ads</div>
      <div class="ticker-item"><span class="ticker-dot"></span>TikTok Ads</div>
      <div class="ticker-item"><span class="ticker-dot"></span>Snapchat Ads</div>
      <div class="ticker-item"><span class="ticker-dot"></span>Spotify Ads</div>
      <div class="ticker-item"><span class="ticker-dot"></span>TVNZ AdHub</div>
      <div class="ticker-item"><span class="ticker-dot"></span>Instagram</div>
      <div class="ticker-item"><span class="ticker-dot"></span>YouTube Ads</div>
      <div class="ticker-item"><span class="ticker-dot"></span>Pinterest Ads</div>
      <div class="ticker-item"><span class="ticker-dot"></span>LinkedIn Ads</div>
    </div>
  </div>
</section>

<!-- PROOF BAR -->
<div class="proof-bar">
  <div class="proof-bar-inner">
    <div class="proof-stat">
      <div class="proof-number">3<span>×</span></div>
      <div class="proof-label">Average increase in social-driven enquiries for clients within 90 days</div>
    </div>
    <div class="proof-stat">
      <div class="proof-number">7<span>+</span></div>
      <div class="proof-label">Ad platforms we actively manage and optimise for NZ businesses</div>
    </div>
    <div class="proof-stat">
      <div class="proof-number">100<span>%</span></div>
      <div class="proof-label">NZ-focused strategy — built for local audiences, not templated from overseas playbooks</div>
    </div>
  </div>
</div>

<!-- PRODUCTS -->
<section class="products-section" id="products">
  <div style="max-width:1180px;margin:0 auto;">
    <div class="section-eyebrow">What we offer</div>
    <h2 class="section-title">Products, not promises.</h2>
    <p class="section-sub">Every engagement is scoped as a clear deliverable. You know what you're getting, what it costs, and what success looks like — before we start.</p>

    <div class="products-grid">

      <!-- 1: Presence Audit -->
      <div class="product-card">
        <div class="product-icon">🔍</div>
        <div>
          <div class="product-name">Presence Audit</div>
          <div class="product-price">
            <span class="price-amount">$497</span>
            <span class="price-period">/ one-off</span>
          </div>
        </div>
        <p class="product-desc">A deep diagnostic of where your business stands online today versus where it needs to be. We map your gaps across organic, paid, and platform presence — and hand you a prioritised action plan.</p>
        <ul class="product-features">
          <li>Audit across up to 4 platforms</li>
          <li>Competitor landscape snapshot</li>
          <li>Gap analysis: current vs desired state</li>
          <li>Prioritised 30-day roadmap PDF</li>
          <li>60-min debrief call with our founder</li>
        </ul>
        <a href="#cta" class="product-cta">Get the Audit</a>
      </div>

      <!-- 2: Launch Pack — FEATURED -->
      <div class="product-card featured">
        <div class="featured-badge">Most Popular</div>
        <div class="product-icon">🚀</div>
        <div>
          <div class="product-name">Launch Pack</div>
          <div class="product-price">
            <span class="price-amount">$1,490</span>
            <span class="price-period">/ campaign</span>
          </div>
        </div>
        <p class="product-desc">Everything you need to take a new product, service, or promotion from zero to live on paid social — built and ready to convert. Perfect for NZ businesses launching anything new.</p>
        <ul class="product-features">
          <li>Platform selection &amp; audience strategy</li>
          <li>Ad creative briefs + copywriting</li>
          <li>Campaign build across 1–2 platforms</li>
          <li>First 30 days of optimisation included</li>
          <li>Performance dashboard setup</li>
          <li>Handover session + documentation</li>
        </ul>
        <a href="#cta" class="product-cta">Get the Launch Pack</a>
      </div>

      <!-- 3: Growth Retainer -->
      <div class="product-card">
        <div class="product-icon">📈</div>
        <div>
          <div class="product-name">Growth Retainer</div>
          <div class="product-price">
            <span class="price-amount">$990</span>
            <span class="price-period">/ month</span>
          </div>
        </div>
        <p class="product-desc">Ongoing management of your paid social presence. We test, optimise, and scale what works — while you focus on running the business. Month-to-month, no lock-in.</p>
        <ul class="product-features">
          <li>Active management on up to 3 platforms</li>
          <li>Weekly reporting &amp; insights</li>
          <li>Monthly strategy review call</li>
          <li>New creative testing each month</li>
          <li>Audience refresh &amp; retargeting</li>
          <li>No lock-in — cancel anytime</li>
        </ul>
        <a href="#cta" class="product-cta">Start Growing</a>
      </div>

      <!-- 4: Website Build -->
      <div class="product-card">
        <div class="product-icon">🌐</div>
        <div>
          <div class="product-name">Website Build</div>
          <div class="product-price">
            <span class="price-amount">$2,490</span>
            <span class="price-period">/ project</span>
          </div>
        </div>
        <p class="product-desc">A fast, conversion-focused website built to support your ad campaigns. We design and build sites that are purpose-built for NZ businesses — not generic templates. Ads work harder when the landing page does too.</p>
        <ul class="product-features">
          <li>Up to 6 pages, mobile-first design</li>
          <li>Built for speed and SEO basics</li>
          <li>Integrated with your ad pixels &amp; tracking</li>
          <li>Contact forms, booking links &amp; CTAs</li>
          <li>Delivered in 3–4 weeks</li>
          <li>30-day post-launch support included</li>
        </ul>
        <a href="#cta" class="product-cta">Build My Website</a>
      </div>

    </div>
  </div>
</section>

<!-- PLATFORMS -->
<section class="platforms-section" id="platforms">
  <div style="max-width:1100px;margin:0 auto;">
    <div class="section-eyebrow">Platforms we work on</div>
    <h2 class="section-title" style="margin-bottom:14px;">We speak the language of every major ad platform.</h2>
    <p class="section-sub">Not just familiar — we actively run campaigns and stay current across all of these, including NZ-specific channels like TVNZ AdHub.</p>

    <div class="platforms-grid">
      <div class="platform-pill"><span class="platform-pill-icon">📘</span>Meta / Facebook</div>
      <div class="platform-pill"><span class="platform-pill-icon">📷</span>Instagram</div>
      <div class="platform-pill"><span class="platform-pill-icon">🔍</span>Google Ads</div>
      <div class="platform-pill"><span class="platform-pill-icon">▶️</span>YouTube</div>
      <div class="platform-pill"><span class="platform-pill-icon">🎵</span>TikTok Ads</div>
      <div class="platform-pill"><span class="platform-pill-icon">👻</span>Snapchat</div>
      <div class="platform-pill"><span class="platform-pill-icon">🎧</span>Spotify Ads</div>
      <div class="platform-pill"><span class="platform-pill-icon">📺</span>TVNZ AdHub</div>
      <div class="platform-pill"><span class="platform-pill-icon">📌</span>Pinterest</div>
      <div class="platform-pill"><span class="platform-pill-icon">💼</span>LinkedIn</div>
    </div>
  </div>
</section>

<!-- HOW IT WORKS -->
<section class="how-section">
  <div style="max-width:1100px;margin:0 auto;">
    <div class="section-eyebrow">How it works</div>
    <h2 class="section-title">Simple from day one.</h2>
    <p class="section-sub">No drawn-out onboarding. No mysterious processes. Here's how every engagement starts.</p>

    <div class="steps-grid">
      <div class="step-card">
        <div class="step-num">Step 01</div>
        <div class="step-title">Book a free 20-min intro call</div>
        <p class="step-desc">Tell us about your business, your goals, and where you feel stuck. We'll tell you honestly whether we can help and which product makes the most sense to start with.</p>
      </div>
      <div class="step-card">
        <div class="step-num">Step 02</div>
        <div class="step-title">Choose your product</div>
        <p class="step-desc">Pick the package that matches where you're at. Starting fresh? The Presence Audit. Ready to run? Jump straight into the Launch Pack or Growth Retainer.</p>
      </div>
      <div class="step-card">
        <div class="step-num">Step 03</div>
        <div class="step-title">We get to work</div>
        <p class="step-desc">No lengthy questionnaires. We gather what we need efficiently, then execute. You stay in the loop with clear updates — never chasing us for an answer.</p>
      </div>
      <div class="step-card">
        <div class="step-num">Step 04</div>
        <div class="step-title">You see real results</div>
        <p class="step-desc">Every product has a defined outcome. You know what done looks like — and we don't consider it done until those outcomes are delivered and you can see them in the numbers.</p>
      </div>
    </div>
  </div>
</section>

<!-- CASE STUDY -->
<section class="case-section" id="results">
  <div style="max-width:1100px;margin:0 auto;">
    <div class="section-eyebrow" style="margin-bottom:36px;">Client result</div>
    <div class="case-card">
      <div>
        <div class="case-tag">Salon · Auckland, NZ</div>
        <h3 class="case-title">From invisible to fully booked.</h3>
        <p class="case-desc">
          This Auckland salon had great service but almost no digital presence. We built their social ad foundation from scratch — establishing their brand voice, running targeted Meta and Instagram campaigns, and growing an audience that converts into bookings.
        </p>
        <div class="case-metrics">
          <div class="metric-block">
            <div class="metric-val"><span class="up">↑</span>340%</div>
            <div class="metric-lbl">Profile reach increase</div>
          </div>
          <div class="metric-block">
            <div class="metric-val"><span class="up">↑</span>4.2×</div>
            <div class="metric-lbl">Enquiries per month</div>
          </div>
          <div class="metric-block">
            <div class="metric-val">90</div>
            <div class="metric-lbl">Days to see results</div>
          </div>
          <div class="metric-block">
            <div class="metric-val">$0</div>
            <div class="metric-lbl">Wasted on broad untargeted ads</div>
          </div>
        </div>
      </div>
      <div class="case-quote-block">
        <blockquote class="case-quote">
          The difference in just a few months has been night and day. Our social presence actually brings people through the door now — not just likes.
        </blockquote>
        <div class="case-attrib">
          <strong>Salon Owner</strong>
          <span>Auckland, New Zealand</span>
        </div>
        <a href="#cta" class="btn-cta-primary" style="margin-top:8px;width:fit-content;">Get results like this →</a>
      </div>
    </div>
  </div>
</section>

<!-- STRATEGY SESSION -->
<section class="session-section" id="session">
  <div style="max-width:820px;margin:0 auto;">
    <div class="section-eyebrow" style="margin-bottom:36px;">For founders &amp; entrepreneurs</div>
    <div class="session-card">
      <div class="session-header">
        <div>
          <h2 class="session-title">One-on-One Founder Session</h2>
          <p style="color:var(--slate);font-size:0.86rem;margin-top:6px;">Direct access to our founder — no account managers, no filters.</p>
        </div>
        <div class="session-badge">Limited spots</div>
      </div>
      <div class="session-pricing">
        <span class="session-price-from">from</span>
        <span class="session-price-val">$199</span>
        <span class="session-price-dur">for 30 min &nbsp;·&nbsp; $349 for 60 min</span>
      </div>
      <p class="session-body">
        Sometimes you just need to talk strategy with someone who's been in the rooms, run the ads, and seen what works for NZ businesses. Book a focused session with our founder to work through whatever you're stuck on — whether that's a launch, a pivot, a specific product, or building your first paid social presence.
      </p>
      <div class="session-topics">
        <div class="topic-chip"><span>🚀</span> Launching a new service or product</div>
        <div class="topic-chip"><span>🎯</span> Targeting the right NZ audience</div>
        <div class="topic-chip"><span>📣</span> Promoting a specific offer or campaign</div>
        <div class="topic-chip"><span>🗺️</span> Building a 90-day growth roadmap</div>
        <div class="topic-chip"><span>💡</span> Platform selection — where to spend first</div>
        <div class="topic-chip"><span>📊</span> Reading and acting on your ad data</div>
      </div>
      <a href="#cta" class="btn-primary" style="width:fit-content;">Book your session →</a>
    </div>
  </div>
</section>

<!-- CTA -->
<section class="cta-section" id="cta">
  <div class="cta-inner">
    <div class="section-eyebrow" style="text-align:center;color:var(--green);">Ready?</div>
    <h2 class="cta-title">Let's put your business in front of the <span>right people.</span></h2>
    <p class="cta-sub">Book a free 20-minute intro call. No pitch, no pressure — just an honest conversation about whether we're the right fit for your business.</p>
    <div class="cta-actions">
      <a href="mailto:hello@adsandco.nz" class="btn-cta-primary">Book a free intro call →</a>
      <a href="#products" class="btn-cta-secondary">Browse products</a>
    </div>
    <p style="margin-top:24px;font-size:0.75rem;color:rgba(255,255,255,0.25);font-family:'DM Mono',monospace;">hello@adsandco.nz &nbsp;·&nbsp; Based in New Zealand</p>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <a class="footer-logo" href="#">Ads<span>&amp;Co.</span></a>
  <ul class="footer-links">
    <li><a href="#products">Products</a></li>
    <li><a href="#results">Results</a></li>
    <li><a href="#session">Strategy Session</a></li>
    <li><a href="#cta">Contact</a></li>
  </ul>
  <div class="footer-copy">© 2025 Ads&amp;Co. · New Zealand</div>
</footer>

</body>
</html>
