<!doctype html>




WidgetRack UI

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


