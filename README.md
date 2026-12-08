


    <style>
        :root {
            --glass-bg: rgba(22, 27, 34, 0.9);
            --glass-border: rgba(48, 54, 61, 0.8);
            --accent-glow: #58a6ff;
            --premium-gold: #d29922;
        }

        /* 1. The Sparkle/Heartbeat Animation */
        #launch-sparkle {
            position: fixed;
            center: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 85px;
            height: 70px;
            background: radial-gradient(circle, var(--accent-glow) 0%, transparent 70%);
            border-radius: 50%;
            z-index: 9998;
            display: none;
            filter: blur(10px);
        }

        .heartbeat {
            animation: heartbeat-anim 0.6s ease-in-out infinite;
        }

        @keyframes heartbeat-anim {
            0% { transform: translate(-50%, -50%) scale(0.8); opacity: 0.5; }
            50% { transform: translate(-50%, -50%) scale(1.2); opacity: 1; }
            100% { transform: translate(-50%, -50%) scale(0.8); opacity: 0.5; }
        }

        /* 2. Modern Glass Banner */
        #promo-banner {
            position: fixed;
            bottom: 30px;
            left: 50%;
            transform: translateX(-50%) translateY(150%);
            width: 90%;
            max-width: 500px;
            background: var(--glass-bg);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid var(--glass-border);
            border-radius: 16px;
            padding: 20px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.5), 0 0 20px rgba(88, 166, 255, 0.2);
            z-index: 9999;
            transition: transform 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            cursor: pointer;
            text-align: center;
        }

        #promo-banner.active {
            transform: translateX(-50%) translateY(0);
        }

        #promo-banner p {
            margin: 0;
            font-size: 1rem;
            font-weight: 500;
            color: #ffffff;
            line-height: 1.4;
        }

        #promo-banner .highlight {
            color: var(--accent-glow);
            font-weight: bold;
        }

        /* 3. Close & Floating Buttons */
        .close-btn {
            position: absolute;
            top: -10px;
            right: -10px;
            background: #f85149;
            color: white;
            border: none;
            width: 28px;
            height: 28px;
            border-radius: 50%;
            cursor: pointer;
            font-weight: bold;
            box-shadow: 0 2px 10px rgba(0,0,0,0.3);
        }

        #floating-trigger {
            position: fixed;
            bottom: 20px;
            right: 20px;
            width: 50px;
            height: 50px;
            background: var(--accent-glow);
            border-radius: 50%;
            display: none;
            align-items: center;
            justify-content: center;
            color: white;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(88, 166, 255, 0.4);
            z-index: 9997;
            animation: bounce 2s infinite;
        }

        @keyframes bounce {
            0%, 20%, 50%, 80%, 100% {transform: translateY(0);}
            40% {transform: translateY(-10px);}
            60% {transform: translateY(-5px);}
        }
    </style>



    <div id="launch-sparkle" class="heartbeat"></div>

    <div id="promo-banner" onclick="window.open('https://debeatzgh1.github.io/Home-/', '_blank')">
        <button class="close-btn" onclick="closeBanner(event)">×</button>
        <p>
            Access your <span class="highlight">lifestyle</span>, productivity tools and ideas, 
            everything you need online in <span class="highlight">one place</span>.
        </p>
    </div>

    <div id="floating-trigger" onclick="showBannerSequence()">
        <svg width="24" height="24" viewbox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M15 3h6v6M9 21H3v-6M21 3l-7 7M3 21l7-7"/></path></svg>
    </div>

    <script>
        const banner = document.getElementById('promo-banner');
        const sparkle = document.getElementById('launch-sparkle');
        const fab = document.getElementById('floating-trigger');
        let autoLoop;

        function showBannerSequence() {
            // 1. Show sparkle first
            sparkle.style.display = 'block';
            fab.style.display = 'none';
            
            // 2. Hide sparkle and show banner after 800ms
            setTimeout(() => {
                sparkle.style.display = 'none';
                banner.classList.add('active');
            }, 800);
        }

        function closeBanner(event) {
            event.stopPropagation(); // Prevents link from opening
            banner.classList.remove('active');
            fab.style.display = 'flex';
            clearInterval(autoLoop); // Stops the 3-second auto loop once user closes it
        }

        // Auto-launch loop every 3 seconds if not already visible
        function startLoop() {
            autoLoop = setInterval(() => {
                if (!banner.classList.contains('active') && fab.style.display !== 'flex') {
                    showBannerSequence();
                }
            }, 3000);
        }

        // Start the process on page load
        window.onload = startLoop;
    </script>



<!-- Basic styles + layout -->
<style>
  body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f3f4f6;
    color: #111;
  }

  .grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px,1fr));
    gap: 16px;
    padding: 20px;
  }

  .card {
    background: #fff;
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 4px 12px rgba(0,0,0,0.08);
    transition: transform .2s, box-shadow .2s;
  }
  .card:hover {
    transform: translateY(-4px);
    box-shadow: 0 6px 18px rgba(0,0,0,0.12);
  }
  .card img {
    width: 100%;
    height: 150px;
    object-fit: cover;
  }
  .card-body {
    padding: 14px;
  }
  .card-title {
    font-size: 17px;
    font-weight: 600;
    margin-bottom: 8px;
  }
  .card-desc {
    font-size: 14px;
    color: #555;
    margin-bottom: 12px;
  }
  .btn-row {
    display: flex;
    gap: 8px;
  }
  .btn {
    flex: 1;
    padding: 8px 10px;
    border-radius: 8px;
    text-align: center;
    font-weight: 600;
    font-size: 13px;
    cursor: pointer;
    background: #16a34a;
    color: #fff;
    border: none;
    text-decoration: none;
  }
  .btn.secondary {
    background: #111827;
  }

  /* Floating launcher button — small, right center */
  #launcher-btn {
    position: fixed;
    right: 12px;
    top: 50%;
    transform: translateY(-50%);
    background: #10b981;
    color: white;
    padding: 10px 14px;
    border-radius: 8px;
    font-size: 14px;
    font-weight: bold;
    box-shadow: 0 4px 12px rgba(0,0,0,0.25);
    cursor: pointer;
    z-index: 99999;
  }

  /* Modal overlay for iframe */
  #iframe-modal {
    display: none;
    position: fixed;
    z-index: 99998;
    left: 0;
    top: 0;
    width: 100%;
    height: 100%;
    background: rgba(0,0,0,0.65);
    backdrop-filter: blur(5px);
  }
  .modal-box {
    position: relative;
    margin: 3% auto;
    width: 94%;
    height: 88%;
    background: white;
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 8px 24px rgba(0,0,0,0.3);
    animation: fadeIn .4s ease;
  }
  @keyframes fadeIn {
    0% { opacity: 0; transform: scale(0.97); }
    100% { opacity: 1; transform: scale(1); }
  }
  .close-btn {
    position: absolute;
    top: 14px;
    right: 18px;
    font-size: 28px;
    cursor: pointer;
    color: #333;
    z-index: 20;
  }
  .close-btn:hover {
    color: red;
  }
  iframe {
    width: 100%;
    height: 100%;
    border: none;
  }
</style>



<!-- Launcher Button -->
<div id="launcher-btn" title="Open WidgetRack">WR</div>

<!-- Widget Grid (hidden by default, shown after pressing launcher) -->
<div id="widget-grid" class="grid" style="display: none;">

  <!-- Widget 1: Build & design App) -->
  <div class="card">
    <img src="https://source.unsplash.com/featured/?form" alt="Widget" />
    <div class="card-body">
      <div class="card-title">order custom design– productivity</div>
      <div class="card-desc">Opens app install interface in iframe embed.</div>
      <div class="btn-row">
        <button class="btn" data-url="https://www.appcreator24.com/app3221514-9n1p8c">⬇️</button>
      </div>
    </div>
  </div>

  <!-- Widget 2: UI Block Kit Preview -->
  <div class="card">
    <img src="https://source.unsplash.com/featured/?ui,design" alt="Widget" />
    <div class="card-body">
      <div class="card-title">UI Block Kit Preview</div>
      <div class="card-desc">Preview UI components kit.</div>
      <div class="btn-row">
        <button class="btn" data-url="https://debeatzgh1.github.io/firebase-front-end-components/">Preview</button>
      </div>
    </div>
  </div>

  <!-- Widget 3: Smart Widget Editor -->
  <div class="card">
    <img src="https://source.unsplash.com/featured/?code,html" alt="Widget" />
    <div class="card-body">
      <div class="card-title">Smart Widget Editor</div>
      <div class="card-desc">HTML/JS live preview editor tool.</div>
      <div class="btn-row">
        <button class="btn" data-url="https://debeatzgh1.github.io/Blogger-iframe-embed-generator/">Open Editor</button>
      </div>
    </div>
  </div>

  <!-- Widget 4: Smart Floating Button Widget -->
  <div class="card">
    <img src="https://source.unsplash.com/featured/?button,ui" alt="Widget" />
    <div class="card-body">
      <div class="card-title">Floating Button Widget</div>
      <div class="card-desc">Get smart access to productivity tools and ideas designed for your niche.</div>
      <div class="btn-row">
        <button class="btn" data-url="https://www.socialcreator.com/techshop/?s=313857">Preview</button>
      </div>
    </div>
  </div>

  <!-- Widget 5: Carousel Slider -->
  <div class="card">
    <img src="https://source.unsplash.com/featured/?carousel,web" alt="Widget" />
    <div class="card-body">
      <div class="card-title">Carousel Slider</div>
      <div class="card-desc">Docs / content carousel for blogs & sites.</div>
      <div class="btn-row">
        <button class="btn" data-url="https://debeatzgh1.github.io/Digital-Creator-s-Essential-Guides-Tools/">Open </button>
      </div>
    </div>
  </div>

</div>

<!-- Iframe Modal -->
<div id="iframe-modal">
  <div class="modal-box">
    <span class="close-btn" onclick="closeModal()">&times;</span>
    <iframe id="modal-iframe" src=""></iframe>
  </div>
</div>

<script>
// Show / hide widget grid when launcher clicked
document.getElementById("launcher-btn").addEventListener("click", () => {
  const grid = document.getElementById("widget-grid");
  grid.style.display = (grid.style.display === "none" || grid.style.display === "") ? "grid" : "none";
});

// When widget button clicked → open URL in iframe modal
document.querySelectorAll(".btn[data-url]").forEach(btn => {
  btn.addEventListener("click", (e) => {
    const url = btn.getAttribute("data-url");
    const iframe = document.getElementById("modal-iframe");
    iframe.src = url;
    document.getElementById("iframe-modal").style.display = "block";
  });
});

// Close modal
function closeModal() {
  document.getElementById("iframe-modal").style.display = "none";
  document.getElementById("modal-iframe").src = "";
}
// Close modal if click outside iframe
document.getElementById("iframe-modal").addEventListener("click", (e) => {
  if (e.target.id === "iframe-modal") {
    closeModal();
  }
});
</script>


<style>
/* 1. RESET & VARIABLES */
:root {
  --dd-bg: #1a1c1e; /* Deep Dark */
  --dd-text: #f0f6fc;
  --dd-accent: #1877F2; /* Facebook Blue */
  --dd-border: rgba(240, 246, 252, 0.1);
  --dd-font: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
}

/* 2. MAIN CONTAINER (SLIM-FIT & FLOATING) */
.dd-banner-container {
  position: fixed;
  top: 10px; /* Slight offset for modern float */
  left: 50%;
  transform: translateX(-50%);
  width: 92%;
  max-width: 900px;
  height: 40px; /* Slim height */
  background-color: var(--dd-bg);
  background-image: radial-gradient(at 10% 10%, rgba(24, 119, 242, 0.15) 0px, transparent 50%),
                    radial-gradient(at 90% 90%, rgba(240, 246, 252, 0.05) 0px, transparent 50%);
  border: 1px solid var(--dd-border);
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 10px 0 15px;
  z-index: 999999; /* Ensure topmost */
  box-shadow: 0 10px 25px rgba(0,0,0,0.4);
  overflow: hidden;
  transition: all 0.3s ease;
  font-family: var(--dd-font);
}

.dd-banner-container:hover {
  border-color: var(--dd-accent);
  box-shadow: 0 10px 30px rgba(24, 119, 242, 0.2);
  transform: translateX(-50%) translateY(-2px);
}

/* 3. LEFT SECTION (BRAND & SLIDER) */
.dd-left {
  display: flex;
  align-items: center;
  gap: 12px;
  flex: 1;
  overflow: hidden;
}

.dd-brand {
  color: var(--dd-accent);
  font-size: 16px;
  display: flex;
  align-items: center;
}

/* AUTO-SLIDE TEXT LOGIC */
.dd-slider-box {
  flex: 1;
  height: 20px;
  overflow: hidden;
  position: relative;
}

.dd-slider-content {
  display: flex;
  flex-direction: column;
  animation: ddTextSlide 12s cubic-bezier(0.645, 0.045, 0.355, 1) infinite;
}

.dd-slider-content span {
  height: 20px;
  font-size: 11px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 1px;
  color: var(--dd-text);
  display: flex;
  align-items: center;
  white-space: nowrap;
}

.dd-highlight { color: var(--dd-accent); font-weight: 800; }

@keyframes ddTextSlide {
  0%, 20% { transform: translateY(0); }             /* Intro */
  25%, 45% { transform: translateY(-20px); }        /* Recommend 1 */
  50%, 70% { transform: translateY(-40px); }        /* Recommend 2 */
  75%, 95% { transform: translateY(-60px); }        /* Action */
  100% { transform: translateY(0); }                /* Reset loop */
}

/* 4. RIGHT SECTION (ACTION BUTTON) */
.dd-right {
  display: flex;
  align-items: center;
}

.dd-join-btn {
  background-color: var(--dd-accent);
  color: #ffffff;
  border: none;
  padding: 5px 12px;
  border-radius: 6px;
  font-size: 10px;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 1px;
  cursor: pointer;
  transition: all 0.2s ease;
  display: flex;
  align-items: center;
  gap: 6px;
  text-decoration: none;
}

.dd-join-btn:hover {
  background-color: #ffffff;
  color: #1877F2;
  transform: scale(1.05);
}

/* 5. MOBILE OPTIMIZATION */
@media (max-width: 600px) {
  .dd-banner-container { width: 96%; top: 5px; height: 36px; padding: 0 8px; }
  .dd-brand { font-size: 14px; }
  .dd-slider-content span { font-size: 9px; }
  .dd-join-btn { padding: 4px 8px; font-size: 9px; }
  .dd-btn-text { display: none; } /* Show only icon on mobile */
  .dd-join-btn i { font-size: 12px; margin: 0; }
}
</style>

<div class='dd-banner-container'>
  <div class='dd-left'>
    <div class='dd-brand'>
      <i class='fab fa-facebook-square'></i>
    </div>
    <div class='dd-slider-box'>
      <div class='dd-slider-content'>
        <span>Official Community: <strong class='dd-highlight'>&quot;Digital Dynamo&quot;</strong></span>
        <span>Recommended: Amplify our tech insights in the group.</span>
        <span>Deepen the discussion: Join the <strong class='dd-highlight'>Dynamo</strong> network.</span>
        <span>Action Required: Tap &#39; Join discuss &#39; to deepen Research.</span>
      </div>
    </div>
  </div>
  <div class='dd-right'>
    <a class='dd-join-btn' href='https://github.com/debeatzgh1/Debeatzgh-Collaborators-Hub/discussions/15' target='_blank'>
      <i class='fas fa-users'></i> <span class='dd-btn-text'>Contact support</span>
    </a>
  </div>
</div>

<script src='https://kit.fontawesome.com/0f6c123a31.js' crossorigin='anonymous'></script>
