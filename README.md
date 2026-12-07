<!-- Debeatzgh Slim Palmstore-Style Floating Banner -->
<style>
  #dbz-float-dock {
    position: fixed;
    top: 14px;
    left: 50%;
    transform: translateX(-50%);
    width: calc(100% - 24px);
    max-width: 640px;
    height: 54px;
    background: rgba(15, 18, 25, 0.92);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
    border: 1px solid rgba(255, 255, 255, 0.12);
    border-radius: 14px;
    box-shadow: 0 10px 28px rgba(0, 0, 0, 0.45);
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 10px 0 12px;
    z-index: 99999;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    box-sizing: border-box;
    transition: transform 0.3s ease, opacity 0.3s ease;
  }

  #dbz-float-dock.dbz-hidden {
    transform: translate(-50%, 100px);
    opacity: 0;
    pointer-events: none;
  }

  .dbz-left {
    display: flex;
    align-items: center;
    gap: 10px;
    min-width: 0;
  }

  .dbz-icon {
    width: 34px;
    height: 34px;
    border-radius: 9px;
    background: linear-gradient(135deg, #00e676, #00b0ff);
    color: #0b0f17;
    font-weight: 800;
    font-size: 14px;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    letter-spacing: -0.5px;
  }

  .dbz-meta {
    display: flex;
    flex-direction: column;
    min-width: 0;
  }

  .dbz-title-row {
    display: flex;
    align-items: center;
    gap: 6px;
  }

  .dbz-title {
    color: #ffffff;
    font-size: 13px;
    font-weight: 600;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .dbz-badge {
    font-size: 9px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.4px;
    color: #00e676;
    background: rgba(0, 230, 118, 0.14);
    border: 1px solid rgba(0, 230, 118, 0.35);
    padding: 1px 5px;
    border-radius: 4px;
    flex-shrink: 0;
  }

  .dbz-sub {
    color: #9ca3af;
    font-size: 11px;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .dbz-actions {
    display: flex;
    align-items: center;
    gap: 6px;
    flex-shrink: 0;
  }

  .dbz-oembed-btn {
    display: inline-flex;
    align-items: center;
    gap: 5px;
    height: 32px;
    padding: 0 13px;
    border-radius: 999px;
    background: linear-gradient(90deg, #00e676, #00c853);
    color: #09110d;
    font-size: 12px;
    font-weight: 700;
    text-decoration: none;
    white-space: nowrap;
    box-shadow: 0 2px 10px rgba(0, 230, 118, 0.3);
    transition: transform 0.15s ease, filter 0.15s ease;
  }

  .dbz-oembed-btn:hover {
    filter: brightness(1.08);
    transform: scale(1.02);
  }

  .dbz-oembed-btn svg {
    width: 13px;
    height: 13px;
    fill: currentColor;
  }

  .dbz-close {
    background: transparent;
    border: none;
    color: #6b7280;
    font-size: 16px;
    line-height: 1;
    cursor: pointer;
    padding: 4px 6px;
    border-radius: 6px;
    transition: color 0.15s ease, background 0.15s ease;
  }

  .dbz-close:hover {
    color: #ffffff;
    background: rgba(255, 255, 255, 0.08);
  }

  @media (max-width: 420px) {
    .dbz-sub {
      display: none;
    }
    .dbz-oembed-btn {
      padding: 0 10px;
      font-size: 11px;
    }
  }
</style>

<div id="dbz-float-dock" role="region" aria-label="Debeatzgh Premium Content">
  <div class="dbz-left">
    <div class="dbz-icon">DBZ</div>
    <div class="dbz-meta">
      <div class="dbz-title-row">
        <span class="dbz-title">Premium pages</span>
        <span class="dbz-badge">Build</span>
      </div>
      <span class="dbz-sub">AI Tools, Templates &amp; Digital Hub</span>
    </div>
  </div>

  <div class="dbz-actions">
    <!-- Replace href with your exact debeatzgh.io GitHub/Cloudflare Pages URL -->
    <a class="dbz-oembed-btn" href="https://github.io" target="_blank" rel="noopener noreferrer" data-oembed="https://github.io">
      <svg viewbox="0 0 24 24" aria-hidden="true"><path d="M14 3h7v7h-2V6.41l-9.29 9.3-1.42-1.42 9.3-9.29H14V3zM5 5h6v2H5v12h12v-6h2v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V7a2 2 0 0 1 2-2z"/></path></svg>
      <span>Open Hub</span>
    </a>
    <button class="dbz-close" type="button" aria-label="Dismiss banner" onclick="document.getElementById('dbz-float-dock').classList.add('dbz-hidden')">&times;</button>
  </div>
</div>

<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#09090b">
  <meta name="description" content="Explore Debeatzgh creator tools, digital products, AI-inspired ideas, and apps.">
  <title>Debeatzgh — Creator & Digital Growth Hub</title>

  <style>
    :root {
      color-scheme: dark;
      --bg: #09090b;
      --surface: #121216;
      --surface-2: #18181d;
      --border: #2a2a31;
      --text: #f4f4f5;
      --muted: #a1a1aa;
      --gold: #fbbf24;
      --gold-dark: #f59e0b;
      --green: #34d399;
      --radius: 20px;
      --shadow: 0 18px 55px rgba(0, 0, 0, .35);
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont,
        "Segoe UI", sans-serif;
    }

    * { box-sizing: border-box; }

    html { scroll-behavior: smooth; }

    body {
      min-width: 320px;
      margin: 0;
      overflow-x: hidden;
      color: var(--text);
      background:
        radial-gradient(ellipse at 50% -18%, rgba(245, 158, 11, .13), transparent 50%),
        var(--bg);
    }

    a { color: inherit; }

    button, input, select { font: inherit; }

    button, a { -webkit-tap-highlight-color: transparent; }

    a:focus-visible, button:focus-visible, input:focus-visible, select:focus-visible {
      outline: 3px solid #fcd34d;
      outline-offset: 3px;
    }

    .container {
      width: min(1120px, calc(100% - 36px));
      margin-inline: auto;
    }

    .site-header {
      position: sticky;
      top: 0;
      z-index: 10;
      border-bottom: 1px solid rgba(255,255,255,.08);
      background: rgba(9, 9, 11, .82);
      backdrop-filter: blur(16px);
    }

    .nav {
      min-height: 70px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 18px;
    }

    .brand {
      display: inline-flex;
      align-items: center;
      gap: 11px;
      text-decoration: none;
      font-size: 1.15rem;
      font-weight: 850;
      letter-spacing: -.04em;
    }

    .brand-mark {
      display: grid;
      width: 38px;
      height: 38px;
      place-items: center;
      border-radius: 12px;
      color: #111;
      background: linear-gradient(135deg, #fde68a, var(--gold-dark));
      box-shadow: 0 8px 24px rgba(245, 158, 11, .2);
    }

    .brand-accent { color: var(--gold); }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 22px;
      color: #d4d4d8;
      font-size: .88rem;
    }

    .nav-links a {
      text-decoration: none;
      transition: color .2s ease;
    }

    .nav-links a:hover { color: var(--gold); }

    .button {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      min-height: 42px;
      padding: 10px 15px;
      border: 1px solid var(--border);
      border-radius: 12px;
      color: var(--text);
      background: var(--surface-2);
      font-size: .88rem;
      font-weight: 750;
      text-decoration: none;
      cursor: pointer;
      transition: transform .18s ease, border-color .18s ease, background .18s ease;
    }

    .button:hover { transform: translateY(-1px); border-color: #52525b; }

    .button-gold {
      border-color: transparent;
      color: #17120a;
      background: linear-gradient(135deg, #fcd34d, var(--gold-dark));
    }

    .button-gold:hover { background: #fcd34d; }

    .button-small { min-height: 38px; padding: 8px 12px; font-size: .82rem; }

    .hero {
      display: grid;
      grid-template-columns: minmax(0, 1.2fr) minmax(270px, .8fr);
      align-items: center;
      gap: 40px;
      padding-block: clamp(58px, 10vw, 105px) 72px;
    }

    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      margin-bottom: 18px;
      padding: 8px 12px;
      border: 1px solid rgba(245, 158, 11, .3);
      border-radius: 999px;
      color: #fcd34d;
      background: rgba(245, 158, 11, .08);
      font-size: .76rem;
      font-weight: 800;
      letter-spacing: .04em;
    }

    .eyebrow-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--green);
      box-shadow: 0 0 12px rgba(52, 211, 153, .6);
    }

    h1, h2, h3, p { margin-top: 0; }

    h1 {
      max-width: 760px;
      margin-bottom: 20px;
      font-size: clamp(2.6rem, 6vw, 5rem);
      line-height: 1.02;
      letter-spacing: -.065em;
    }

    .gradient-text {
      color: transparent;
      background: linear-gradient(90deg, #fde68a, #f59e0b 55%, #fb923c);
      background-clip: text;
      -webkit-background-clip: text;
    }

    .hero-copy {
      max-width: 680px;
      margin-bottom: 25px;
      color: var(--muted);
      font-size: clamp(1rem, 2vw, 1.15rem);
      line-height: 1.75;
    }

    .hero-actions { display: flex; flex-wrap: wrap; gap: 11px; }

    .hero-card {
      position: relative;
      overflow: hidden;
      padding: 26px;
      border: 1px solid rgba(245, 158, 11, .25);
      border-radius: 25px;
      background:
        radial-gradient(circle at 85% 12%, rgba(245, 158, 11, .15), transparent 38%),
        linear-gradient(145deg, #19191d, #101014);
      box-shadow: var(--shadow);
    }

    .hero-card::after {
      position: absolute;
      right: -45px;
      bottom: -100px;
      width: 220px;
      height: 220px;
      border: 1px solid rgba(245, 158, 11, .2);
      border-radius: 50%;
      content: "";
      box-shadow: 0 0 0 22px rgba(245, 158, 11, .025), 0 0 0 45px rgba(245, 158, 11, .02);
    }

    .card-label {
      color: var(--gold);
      font-size: .76rem;
      font-weight: 850;
      letter-spacing: .12em;
      text-transform: uppercase;
    }

    .hero-card h2 {
      position: relative;
      z-index: 1;
      margin: 16px 0 10px;
      font-size: 1.55rem;
      letter-spacing: -.035em;
    }

    .hero-card p {
      position: relative;
      z-index: 1;
      margin-bottom: 20px;
      color: var(--muted);
      line-height: 1.65;
    }

    .section { padding-block: 36px 68px; }

    .section-heading {
      display: flex;
      align-items: end;
      justify-content: space-between;
      gap: 18px;
      margin-bottom: 22px;
    }

    .section-heading h2 {
      margin-bottom: 7px;
      font-size: clamp(1.7rem, 4vw, 2.4rem);
      letter-spacing: -.05em;
    }

    .section-heading p {
      max-width: 660px;
      margin-bottom: 0;
      color: var(--muted);
      line-height: 1.65;
    }

    .toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 20px;
    }

    .field {
      min-height: 42px;
      padding: 10px 13px;
      border: 1px solid var(--border);
      border-radius: 12px;
      color: var(--text);
      background: var(--surface);
    }

    .search-field {
      flex: 1 1 240px;
      min-width: 180px;
    }

    .filter-field { min-width: 150px; }

    .app-grid {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 17px;
    }

    .app-card {
      display: flex;
      flex-direction: column;
      min-width: 0;
      overflow: hidden;
      border: 1px solid var(--border);
      border-radius: var(--radius);
      background: linear-gradient(160deg, #17171b, #101013);
      box-shadow: 0 12px 30px rgba(0, 0, 0, .16);
      transition: transform .2s ease, border-color .2s ease, box-shadow .2s ease;
    }

    .app-card:hover {
      transform: translateY(-4px);
      border-color: rgba(245, 158, 11, .5);
      box-shadow: var(--shadow);
    }

    .app-image-wrap {
      position: relative;
      height: 165px;
      overflow: hidden;
      background: #222228;
    }

    .app-image {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform .35s ease;
    }

    .app-card:hover .app-image { transform: scale(1.04); }

    .app-tag {
      position: absolute;
      top: 12px;
      left: 12px;
      padding: 6px 9px;
      border: 1px solid rgba(255,255,255,.16);
      border-radius: 999px;
      color: #fff;
      background: rgba(9, 9, 11, .78);
      font-size: .67rem;
      font-weight: 850;
      letter-spacing: .06em;
      text-transform: uppercase;
      backdrop-filter: blur(8px);
    }

    .favorite {
      position: absolute;
      top: 10px;
      right: 10px;
      display: grid;
      width: 36px;
      height: 36px;
      place-items: center;
      border: 1px solid rgba(255,255,255,.2);
      border-radius: 50%;
      color: white;
      background: rgba(9, 9, 11, .75);
      font-size: 1.1rem;
      cursor: pointer;
    }

    .favorite[aria-pressed="true"] { color: #fda4af; }

    .app-content {
      display: flex;
      flex: 1;
      flex-direction: column;
      padding: 17px;
    }

    .app-content h3 { margin-bottom: 8px; font-size: 1.05rem; }

    .app-content p {
      flex: 1;
      margin-bottom: 16px;
      color: var(--muted);
      font-size: .88rem;
      line-height: 1.6;
    }

    .app-actions { display: flex; gap: 8px; }
    .app-actions .button { flex: 1; padding-inline: 9px; }

    .empty-state {
      display: none;
      padding: 32px;
      border: 1px dashed var(--border);
      border-radius: var(--radius);
      color: var(--muted);
      text-align: center;
    }

    .idea-panel {
      display: grid;
      grid-template-columns: minmax(0, 1fr) minmax(260px, .8fr);
      gap: 22px;
      padding: clamp(20px, 4vw, 32px);
      border: 1px solid rgba(245, 158, 11, .25);
      border-radius: 24px;
      background:
        radial-gradient(circle at 100% 0, rgba(16, 185, 129, .1), transparent 34%),
        linear-gradient(145deg, #17171b, #101013);
      box-shadow: var(--shadow);
    }

    .idea-panel h2 {
      margin: 12px 0 10px;
      font-size: clamp(1.6rem, 4vw, 2.2rem);
      letter-spacing: -.045em;
    }

    .idea-panel p { color: var(--muted); line-height: 1.65; }

    .idea-controls { display: flex; flex-wrap: wrap; gap: 9px; margin-top: 16px; }
    .idea-controls select { flex: 1 1 150px; }

    .idea-result {
      min-height: 190px;
      padding: 20px;
      border: 1px solid var(--border);
      border-radius: 17px;
      background: rgba(9, 9, 11, .55);
    }

    .idea-result h3 { margin-bottom: 10px; color: #fde68a; font-size: 1.15rem; }
    .idea-result p { margin-bottom: 0; font-size: .92rem; }

    .note {
      margin-top: 12px;
      color: #71717a;
      font-size: .75rem;
      line-height: 1.5;
    }

    .connect-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 14px;
    }

    .connect-card {
      padding: 20px;
      border: 1px solid var(--border);
      border-radius: 17px;
      background: var(--surface);
    }

    .connect-card h3 { margin-bottom: 8px; font-size: 1rem; }
    .connect-card p { margin-bottom: 15px; color: var(--muted); font-size: .87rem; line-height: 1.55; }

    .site-footer {
      padding-block: 24px 38px;
      border-top: 1px solid var(--border);
      color: #71717a;
      font-size: .82rem;
      text-align: center;
    }

    .modal {
      position: fixed;
      inset: 0;
      z-index: 30;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      background: rgba(0, 0, 0, .82);
      backdrop-filter: blur(9px);
    }

    .modal.is-open { display: flex; }

    .modal-card {
      display: flex;
      flex-direction: column;
      width: min(100%, 1100px);
      height: min(90vh, 850px);
      overflow: hidden;
      border: 1px solid #3f3f46;
      border-radius: 20px;
      background: #111114;
      box-shadow: 0 25px 90px rgba(0, 0, 0, .55);
    }

    .modal-header, .modal-footer {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 12px 16px;
      background: #18181d;
    }

    .modal-header { border-bottom: 1px solid var(--border); }
    .modal-footer { border-top: 1px solid var(--border); color: var(--muted); font-size: .8rem; }

    .modal-title { margin: 0; font-size: .95rem; }

    .modal-controls { display: flex; gap: 8px; }

    .icon-button {
      display: grid;
      width: 38px;
      height: 38px;
      place-items: center;
      border: 1px solid var(--border);
      border-radius: 10px;
      color: var(--text);
      background: var(--surface);
      cursor: pointer;
    }

    .preview-frame {
      flex: 1;
      width: 100%;
      min-height: 0;
      border: 0;
      background: white;
    }

    .sr-only {
      position: absolute;
      width: 1px;
      height: 1px;
      padding: 0;
      overflow: hidden;
      clip: rect(0, 0, 0, 0);
      white-space: nowrap;
      border: 0;
    }

    @media (max-width: 900px) {
      .app-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .hero { grid-template-columns: 1fr; }
      .hero-card { max-width: 580px; }
    }

    @media (max-width: 680px) {
      .nav { min-height: 62px; }
      .nav-links { display: none; }
      .nav .button { min-height: 38px; padding: 8px 11px; font-size: .78rem; }
      .section-heading { align-items: flex-start; flex-direction: column; }
      .idea-panel { grid-template-columns: 1fr; }
      .connect-grid { grid-template-columns: 1fr; }
    }

    @media (max-width: 480px) {
      .container { width: min(100% - 26px, 1120px); }
      .app-grid { grid-template-columns: 1fr; }
      .app-image-wrap { height: 190px; }
      .hero { padding-top: 48px; }
      .hero-actions .button { width: 100%; }
      .modal-footer { align-items: flex-start; flex-direction: column; }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        scroll-behavior: auto !important;
        animation-duration: .01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: .01ms !important;
      }
    }
  </style>
</head>

<body>
  <header class="site-header">
    <div class="container nav">
      <a class="brand" href="#" aria-label="Debeatzgh home">
        <span class="brand-mark" aria-hidden="true">✦</span>
        <span>Debeatz<span class="brand-accent">gh</span></span>
      </a>

      <nav class="nav-links" aria-label="Main navigation">
        <a href="#apps">Apps</a>
        <a href="#ideas">Ideas</a>
        <a href="#connect">Explore</a>
      </nav>

      <a class="button button-gold" href="https://paystack.shop/debeatzgh"
         target="_blank" rel="noopener noreferrer">
        Visit the store <span aria-hidden="true">↗</span>
      </a>
    </div>
  </header>

  <main>
    <section class="container hero">
      <div>
        <div class="eyebrow"><span class="eyebrow-dot"></span> Creator tools · Digital growth · Music</div>
        <h1>Build, create, and grow with <span class="gradient-text">Debeatzgh.</span></h1>
        <p class="hero-copy">
          Discover creator resources, practical digital tools, online business ideas,
          and projects built to help you explore what’s possible on the web.
        </p>
        <div class="hero-actions">
          <a class="button button-gold" href="#apps">Explore the app hub <span aria-hidden="true">↓</span></a>
          <a class="button" href="#ideas">Get an idea suggestion <span aria-hidden="true">✦</span></a>
        </div>
      </div>

      <aside class="hero-card" aria-label="Featured creator resource">
        <span class="card-label">Featured destination</span>
        <h2>Creator tools, in one place.</h2>
        <p>Browse the app collection, save favorites on this device, and get a fresh project idea.</p>
        <a class="button button-gold" href="https://debeatzgh1.github.io/Home-/"
           target="_blank" rel="noopener noreferrer">Open creator hub <span aria-hidden="true">↗</span></a>
      </aside>
    </section>

    <section class="container section" id="apps">
      <div class="section-heading">
        <div>
          <h2>Explore the app hub</h2>
          <p>Search the collection, filter by category, save favorites, or preview an app.</p>
        </div>
      </div>

      <div class="toolbar" role="search">
        <label class="sr-only" for="app-search">Search apps</label>
        <input class="field search-field" id="app-search" type="search" placeholder="Search apps and tools…">

        <label class="sr-only" for="category-filter">Filter by category</label>
        <select class="field filter-field" id="category-filter">
          <option value="all">All categories</option>
          <option value="tools">AI &amp; tools</option>
          <option value="business">Business</option>
          <option value="creator">Creator hub</option>
          <option value="store">Digital store</option>
        </select>

        <button class="button button-small" id="favorites-filter" type="button" aria-pressed="false">
          ♡ Favorites
        </button>
      </div>

      <div class="app-grid" id="app-grid">
        <article class="app-card" data-category="tools" data-search="techshop ai tools productivity resources creators">
          <div class="app-image-wrap">
            <img class="app-image" loading="lazy"
              src="https://debeatzgh.wordpress.com/wp-content/uploads/2025/07/imagine_14268752983581284557979788324544592.jpg"
              alt="TechShop digital tools and resources">
            <span class="app-tag">Popular</span>
            <button class="favorite" type="button" aria-label="Save TechShop to favorites"
              aria-pressed="false" data-favorite="techshop">♡</button>
          </div>
          <div class="app-content">
            <h3>TechShop</h3>
            <p>AI tools, productivity resources, and digital solutions for creators.</p>
            <div class="app-actions">
              <button class="button button-small preview-button" type="button"
                data-title="TechShop" data-url="https://www.socialcreator.com/techshop">Preview</button>
              <a class="button button-gold button-small" href="https://www.socialcreator.com/techshop"
                target="_blank" rel="noopener noreferrer">Open ↗</a>
            </div>
          </div>
        </article>

        <article class="app-card" data-category="business" data-search="sidehustle hub income business monetization">
          <div class="app-image-wrap">
            <img class="app-image" loading="lazy"
              src="https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/minimalistbusinessiconthemealaptopwithdollarsignsorgrowtharrows4197483127374475983.jpg"
              alt="Laptop and business growth illustration">
            <span class="app-tag">Business</span>
            <button class="favorite" type="button" aria-label="Save SideHustle Hub to favorites"
              aria-pressed="false" data-favorite="sidehustle">♡</button>
          </div>
          <div class="app-content">
            <h3>SideHustle Hub</h3>
            <p>Explore online business resources, income ideas, and monetization tools.</p>
            <div class="app-actions">
              <button class="button button-small preview-button" type="button"
                data-title="SideHustle Hub" data-url="https://www.socialcreator.com/sidehustle">Preview</button>
              <a class="button button-gold button-small" href="https://www.socialcreator.com/sidehustle"
                target="_blank" rel="noopener noreferrer">Open ↗</a>
            </div>
          </div>
        </article>

        <article class="app-card" data-category="creator" data-search="debeatzgh smart links creator hub social profiles">
          <div class="app-image-wrap">
            <img class="app-image" loading="lazy"
              src="https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/wp-17550753355015215823208011315422.jpg"
              alt="Debeatzgh creator links preview">
            <span class="app-tag">Creator hub</span>
            <button class="favorite" type="button" aria-label="Save Smart Links to 
