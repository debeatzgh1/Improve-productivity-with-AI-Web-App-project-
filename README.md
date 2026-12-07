<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Debeatzgh — Digital Growth Hub, Web Apps & Music Production</title>
  <meta name="description" content="Empowering the next generation of digital entrepreneurs with AI guides, open-source web apps, business templates, and music production." />

  <!-- Google Fonts: Plus Jakarta Sans & Space Grotesk -->
  <link rel="preconnect" href="https://googleapis.com">
  <link rel="preconnect" href="https://gstatic.com" crossorigin>
  <link href="https://googleapis.com" rel="stylesheet">

  <!-- Tailwind CSS CDN -->
  <script src="https://tailwindcss.com"></script>

  <!-- Lucide Premium Icons CDN -->
  <script src="https://unpkg.com"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Plus Jakarta Sans"', 'sans-serif'],
            display: ['"Space Grotesk"', 'sans-serif'],
          },
          colors: {
            brand: {
              dark: '#09090b',
              card: '#121216',
              border: '#27272a',
              gold: '#f59e0b',
              amber: '#fbbf24',
              accent: '#10b981'
            }
          }
        }
      }
    }
  </script>

  <style>
    body {
      background-color: #09090b;
      color: #f4f4f5;
      overflow-x: hidden;
    }

    /* Glassmorphism Utilities */
    .glass {
      background: rgba(18, 18, 22, 0.72);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border: 1px solid rgba(255, 255, 255, 0.08);
    }

    .glass-gold {
      background: linear-gradient(135deg, rgba(245, 158, 11, 0.12), rgba(18, 18, 22, 0.85));
      border: 1px solid rgba(245, 158, 11, 0.3);
    }

    /* Hero Auto-Slide Transitions */
    .hero-slide {
      opacity: 0;
      transform: translateY(16px);
      transition: opacity 0.7s ease, transform 0.7s ease;
      position: absolute;
      inset: 0;
      pointer-events: none;
    }
    .hero-slide.active {
      opacity: 1;
      transform: translateY(0);
      position: relative;
      pointer-events: auto;
    }

    /* Infinite Auto-Scroll Marquee */
    @keyframes marqueeScroll {
      0% { transform: translateX(0%); }
      100% { transform: translateX(-50%); }
    }
    .marquee-track {
      display: flex;
      width: max-content;
      animation: marqueeScroll 32s linear infinite;
    }
    .marquee-wrapper:hover .marquee-track {
      animation-play-state: paused;
    }

    /* Smooth Horizontal Carousel */
    .carousel-track {
      display: flex;
      transition: transform 0.55s cubic-bezier(0.22, 1, 0.36, 1);
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #09090b;
    }
    ::-webkit-scrollbar-thumb {
      background: #27272a;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #f59e0b;
    }
  </style>
</head>
<body class="antialiased selection:bg-amber-500 selection:text-black">

  <!-- Ambient Top Glow -->
  <div class="fixed top-0 left-1/2 -translate-x-1/2 w-[900px] h-[380px] bg-amber-500/10 blur-[140px] rounded-full pointer-events-none -z-10"></div>

  <!-- Sticky Navigation -->
  <header class="sticky top-0 z-50 glass border-b border-zinc-800/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
      <a href="#" class="flex items-center gap-2.5 group">
        <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-amber-400 to-orange-600 flex items-center justify-center text-black font-bold shadow-lg shadow-amber-500/20">
          <i data-lucide="zap" class="w-5 h-5 fill-current"></i>
        </div>
        <span class="font-display text-xl font-bold tracking-tight text-white">
          Debeatz<span class="text-amber-400">gh</span>
        </span>
      </a>

      <nav class="hidden md:flex items-center gap-7 text-sm font-medium text-zinc-300">
        <a href="#pillars" class="hover:text-amber-400 transition">Ecosystem</a>
        <a href="#carousel-showcase" class="hover:text-amber-400 transition">Digital Store</a>
        <a href="#github-embeds" class="hover:text-amber-400 transition">GitHub Apps</a>
        <a href="#music-studio" class="hover:text-amber-400 transition">Beats & Audio</a>
        <a href="#connect" class="hover:text-amber-400 transition">Hubs</a>
      </nav>

      <div class="flex items-center gap-3">
        <a href="https://paystack.shop/debeatzgh" target="_blank" rel="noopener"
           class="inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-amber-500 hover:bg-amber-400 text-zinc-950 font-semibold text-sm transition shadow-lg shadow-amber-500/20">
          <i data-lucide="shopping-bag" class="w-4 h-4"></i>
          <span>Paystack Store</span>
        </a>
      </div>
    </div>
  </header>

  <!-- HERO SECTION WITH AUTO-SLIDING SHOWCASE -->
  <section class="relative pt-16 pb-20 lg:pt-24 lg:pb-28 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
    <div class="grid lg:grid-cols-12 gap-12 items-center">
      
      <!-- Left Column: Auto-Sliding Value Propositions -->
      <div class="lg:col-span-7 relative min-h-[340px] flex flex-col justify-between">
        <div id="hero-slider" class="relative">
          
          <!-- Slide 1 -->
          <div class="hero-slide active">
            <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full glass-gold text-amber-300 text-xs font-semibold mb-6">
              <i data-lucide="sparkles" class="w-3.5 h-3.5"></i>
              <span>Ghana's Digital Entrepreneurship & Tech Hub</span>
            </div>
            <h1 class="font-display text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-white leading-[1.1] mb-6">
              Empowering the Next Generation of <span class="text-transparent bg-clip-text bg-gradient-to-r from-amber-300 via-amber-500 to-orange-500">Digital Creators</span>
            </h1>
            <p class="text-zinc-400 text-lg sm:text-xl leading-relaxed mb-8 max-w-2xl">
              Your one-stop destination for AI prompt playbooks, ready-to-deploy web templates, open-source GitHub tools, and original Afrobeats & hip-hop instrumentals.
            </p>
            <div class="flex flex-wrap gap-4">
              <a href="https://paystack.shop/debeatzgh" target="_blank" rel="noopener"
                 class="inline-flex items-center gap-2.5 px-6 py-3.5 rounded-xl bg-amber-500 hover:bg-amber-400 text-black font-bold transition">
                <span>Explore Digital Guides</span>
                <i data-lucide="arrow-up-right" class="w-4 h-4"></i>
              </a>
              <a href="#github-embeds"
                 class="inline-flex items-center gap-2.5 px-6 py-3.5 rounded-xl glass hover:border-amber-500/40 text-white font-semibold transition">
                <i data-lucide="code-2" class="w-4 h-4 text-amber-400"></i>
                <span>Launch Interactive Apps</span>
              </a>
            </div>
          </div>

          <!-- Slide 2 -->
          <div class="hero-slide">
            <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full glass-gold text-amber-300 text-xs font-semibold mb-6">
              <i data-lucide="bot" class="w-3.5 h-3.5"></i>
              <span>AI Prompt Engineering & Side-Hustle Blueprints</span>
            </div>
            <h1 class="font-display text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-white leading-[1.1] mb-6">
              Work Smarter with <span class="text-transparent bg-clip-text bg-gradient-to-r from-emerald-300 to-teal-500">Practical AI & Web Systems</span>
            </h1>
            <p class="text-zinc-400 text-lg sm:text-xl leading-relaxed mb-8 max-w-2xl">
              Skip months of trial and error. Access actionable digital guides (GHS 50–100) covering business validation, blogging, remote work, and AI automation.
            </p>
            <div class="flex flex-wrap gap-4">
              <a href="https://wordpress.com" target="_blank" rel="noopener"
                 class="inline-flex items-center gap-2.5 px-6 py-3.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-black font-bold transition">
                <span>Visit Tech & AI Hub</span>
                <i data-lucide="external-link" class="w-4 h-4"></i>
              </a>
              <a href="https://youtube.com" target="_blank" rel="noopener"
                 class="inline-flex items-center gap-2.5 px-6 py-3.5 rounded-xl glass hover:border-emerald-500/40 text-white font-semibold transition">
                <i data-lucide="play-circle" class="w-4 h-4 text-emerald-400"></i>
                <span>Watch Video Tutorials</span>
              </a>
            </div>
          </div>

          <!-- Slide 3 -->
          <div class="hero-slide">
            <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full glass-gold text-amber-300 text-xs font-semibold mb-6">
              <i data-lucide="headphones" class="w-3.5 h-3.5"></i>
              <span>Original Instrumentals & Sound Design</span>
            </div>
            <h1 class="font-display text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-white leading-[1.1] mb-6">
              Crisp Beats, Synth Tracks & <span class="text-transparent bg-clip-text bg-gradient-to-r from-purple-400 to-amber-400">Studio Production</span>
            </h1>
            <p class="text-zinc-400 text-lg sm:text-xl leading-relaxed mb-8 max-w-2xl">
              Stream hip-hop instrumentals, Afro-fusion grooves, and exclusive producer mixes crafted for artists, content creators, and filmmakers.
            </p>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<title>Digital Portfolio – SocialCreator Apps</title>

<style>
:root{
  --primary:#16a34a;
  --dark:#0f172a;
  --light:#f8fafc;
  --badge:#f59e0b;
}
*{box-sizing:border-box;margin:0;padding:0}
body{
  font-family:system-ui,-apple-system,Segoe UI,Roboto,sans-serif;
  background:var(--light);
  color:#1e293b;
}
header{
  padding:40px 16px;
  text-align:center;
}
header h1{
  font-size:clamp(24px,5vw,38px);
  margin-bottom:10px;
}
header p{
  max-width:720px;
  margin:auto;
  opacity:.85;
}
.carousel-wrap{
  max-width:1200px;
  margin:auto;
  padding:20px 16px 60px;
}
.carousel{
  display:flex;
  gap:20px;
  overflow-x:auto;
  scroll-snap-type:x mandatory;
}
.carousel::-webkit-scrollbar{height:8px}
.carousel::-webkit-scrollbar-thumb{
  background:#cbd5e1;
  border-radius:20px;
}
.card{
  min-width:280px;
  max-width:320px;
  background:#fff;
  border-radius:20px;
  box-shadow:0 10px 25px rgba(0,0,0,.08);
  overflow:hidden;
  scroll-snap-align:start;
  display:flex;
  flex-direction:column;
  position:relative;
}
.badge{
  position:absolute;
  top:14px;
  left:14px;
  background:var(--badge);
  color:#fff;
  font-size:11px;
  font-weight:700;
  padding:6px 12px;
  border-radius:999px;
  z-index:2;
}
.card img{
  width:100%;
  height:180px;
  object-fit:cover;
}
.card-content{
  padding:18px;
  display:flex;
  flex-direction:column;
  flex:1;
}
.card h3{
  font-size:18px;
  margin-bottom:8px;
}
.card p{
  font-size:14px;
  opacity:.85;
  flex:1;
}
.btns{
  display:flex;
  gap:10px;
  margin-top:14px;
}
.btn{
  flex:1;
  padding:10px;
  border-radius:20px;
  font-size:13px;
  font-weight:600;
  cursor:pointer;
  border:none;
}
.preview{background:var(--dark);color:#fff}
.install{background:var(--primary);color:#fff}
#overlay{
  position:fixed;
  inset:0;
  background:#fff;
  display:none;
  z-index:99999;
}
.overlay-controls{
  position:fixed;
  top:12px;
  left:12px;
  display:flex;
  gap:10px;
  z-index:100000;
}
.ctrl-btn{
  background:#111;
  color:#fff;
  padding:8px 14px;
  border-radius:999px;
  font-size:13px;
  cursor:pointer;
  border:none;
}
#viewer{
  width:100%;
  height:100%;
  border:none;
}
</style>
</head>

<body>

<header>
  <h1>🚀 SocialCreator Apps Hub</h1>
  <p>Explore popular AI tools, digital products, side-hustle platforms, and creator resources.</p>
</header>

<section class="carousel-wrap">
  <div class="carousel">

    <!-- TechShop -->
    <div class="card">
      <span class="badge">POPULAR</span>
      <img src="https://debeatzgh.wordpress.com/wp-content/uploads/2025/07/imagine_14268752983581284557979788324544592.jpg">
      <div class="card-content">
        <h3>TechShop</h3>
        <p>AI tools, productivity resources, and smart digital solutions for creators.</p>
        <div class="btns">
          <button class="btn preview" onclick="openPreview('https://www.socialcreator.com/techshop')">Preview</button>
          <button class="btn install" onclick="openInstall('https://www.socialcreator.com/techshop')">Open</button>
        </div>
      </div>
    </div>

    <!-- SideHustle Hub -->
    <div class="card">
      <span class="badge">POPULAR</span>
      <img src="https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/minimalistbusinessiconthemealaptopwithdollarsignsorgrowtharrows4197483127374475983.jpg">
      <div class="card-content">
        <h3>SideHustle Hub</h3>
        <p>Proven income ideas, online business tools, and AI-powered monetization.</p>
        <div class="btns">
          <button class="btn preview" onclick="openPreview('https://www.socialcreator.com/sidehustle')">Preview</button>
          <button class="btn install" onclick="openInstall('https://www.socialcreator.com/sidehustle')">Open</button>
        </div>
      </div>
    </div>

    <!-- Debeatzgh Smart Links -->
    <div class="card">
      <span class="badge">CREATOR HUB</span>
      <img src="https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/wp-17550753355015215823208011315422.jpg">
      <div class="card-content">
        <h3>Debeatzgh Smart Links</h3>
        <p>All-in-one creator bio link featuring apps, projects, social profiles, and offers.</p>
        <div class="btns">
          <button class="btn preview" onclick="openPreview('https://debeatzgh1.github.io/Home-/')">Preview</button>
          <button class="btn install" onclick="openInstall('[https://debeatzgh1.github.io/Home-/](https://debeatzgh1.github.io/Home-/')">Open</button>
        </div>
      </div>
    </div>

    <!-- MB Online -->
    <div class="card">
      <span class="badge">POPULAR</span>
      <img src="https://debeatzgh.wordpress.com/wp-content/uploads/2025/09/asleekandmoderngoogleclassroombannerfortechaihubfeaturingfuturisticdigitalelements261807892942313727.jpg">
      <div class="card-content">
        <h3>MB Online Store</h3>
        <p>Digital products, affiliate tools, online income resources, and creator deals.</p>
        <div class="btns">
          <button class="btn preview" onclick="openPreview('https://debeatzgh1.github.io/MB--online-/')">Preview</button>
          <button class="btn install" onclick="openInstall('https://debeatzgh1.github.io/MB--online-/')">Open</button>
        </div>
      </div>
    </div>

  </div>
</section>

<div id="overlay">
  <div class="overlay-controls">
    <button class="ctrl-btn" onclick="closePreview()">✖ Close</button>
    <button class="ctrl-btn" onclick="toggleFullscreen()">⛶ Fullscreen</button>
  </div>
  <iframe id="viewer" sandbox="allow-scripts allow-same-origin allow-forms allow-popups"></iframe>
</div>

<script>
const STORAGE_KEY = "lastOpenedSocialCreatorApp";

function openPreview(url){
  viewer.src = url;
  overlay.style.display = "block";
  localStorage.setItem(STORAGE_KEY, url);
}
function closePreview(){
  viewer.src = "";
  overlay.style.display = "none";
  localStorage.removeItem(STORAGE_KEY);
}
function toggleFullscreen(){
  if (!document.fullscreenElement) {
    viewer.requestFullscreen().catch(()=>{});
  } else {
    document.exitFullscreen();
  }
}
function openInstall(url){
  window.open(url, "_blank");
}
window.addEventListener("load", () => {
  const last = localStorage.getItem(STORAGE_KEY);
  if (last) openPreview(last);
});
</script>

</body>
</html>
