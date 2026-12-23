<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Anime Intro Screen</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: system-ui, -apple-system, sans-serif;
    }

    body {
      background: #0f172a;
      color: #f8fafc;
      min-height: 100vh;
      overflow: hidden;
    }

    /* Fullscreen Intro Overlay */
    .intro-overlay {
      position: fixed;
      inset: 0;
      background: radial-gradient(circle at center, #3b0764, #0f172a);
      display: flex;
      align-items: flex-end;
      justify-content: center;
      z-index: 100;
      transition: transform 0.6s cubic-bezier(0.77, 0, 0.175, 1), opacity 0.6s ease;
    }

    /* Cut/Wipe exit animation */
    .intro-overlay.cut-out {
      transform: translateY(-100%);
      opacity: 0;
      pointer-events: none;
    }

    <!-- Relative path (same folder or subfolder) -->
<img src="assets/banner.webp" alt="Product banner" width="800" height="450" loading="lazy" />

<!-- External URL -->
<img src=https://www.google.com/imgres?q=cute%20anime%20girl%20photo&imgurl=https%3A%2F%2Fimg.magnific.com%2Fpremium-photo%2Fanime-girl-galaxy-background_776894-198525.jpg%3Fsemt%3Dais_hybrid%26w%3D740%26q%3D80&imgrefurl=https%3A%2F%2Fwww.magnific.com%2Ffree-photos-vectors%2Fcute-anime-girl-wallpaper&docid=uBWzAquTnGM95M&tbnid=yuYt19rHEcQtMM&vet=12ahUKEwiCwIfs4OiYAxVde2wGHbhXIawQnPAOegQIahAA..i&w=740&h=415&hcb=2&ved=2ahUKEwiCwIfs4OiYAxVde2wGHbhXIawQnPAOegQIahAA" />

    .character-wrap {
      position: relative;
      display: flex;
      flex-direction: column;
      align-items: center;
      animation: slideIn 0.8s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    .anime-girl {
      max-height: 80vh;
      width: auto;
      display: block;
      filter: drop-shadow(0 12px 28px rgba(0, 0, 0, 0.6));
      animation: bobbing 2.2s ease-in-out infinite 0.8s;
    }

    /* Speech Bubble */
    .speech-bubble {
      position: absolute;
      top: 12%;
      right: -130px;
      background: #ffffff;
      color: #0f172a;
      font-size: 1.5rem;
      font-weight: 800;
      padding: 14px 24px;
      border-radius: 20px;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.35);
      opacity: 0;
      transform: scale(0.5);
      animation: popBubble 0.45s cubic-bezier(0.34, 1.56, 0.64, 1) forwards 0.7s;
    }

    .speech-bubble::after {
      content: "";
      position: absolute;
      left: -12px;
      bottom: 18px;
      border-width: 10px 14px 10px 0;
      border-style: solid;
      border-color: transparent #ffffff transparent transparent;
    }

    /* Skip Button */
    .skip-btn {
      position: fixed;
      top: 20px;
      right: 20px;
      z-index: 101;
      padding: 8px 16px;
      background: rgba(255, 255, 255, 0.15);
      color: #fff;
      border: 1px solid rgba(255, 255, 255, 0.35);
      border-radius: 999px;
      cursor: pointer;
    }

    /* Main Website Content */
    .main-app {
      min-height: 100vh;
      display: grid;
      place-items: center;
      text-align: center;
      padding: 24px;
    }

    /* Keyframes */
    @keyframes slideIn {
      from {
        opacity: 0;
        transform: translateY(120px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    @keyframes popBubble {
      to {
        opacity: 1;
        transform: scale(1);
      }
    }

    @keyframes bobbing {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-10px); }
    }
  </style>
</head>
<body>

  <!-- Intro Animation -->
  <div class="intro-overlay" id="intro">
    <button class="skip-btn" onclick="cutIntro()">Skip</button>
    <div class="character-wrap">
      <div class="speech-bubble">Hello!</div>
      <!-- Replace src with your transparent PNG image -->
      <img class="anime-girl" src="anime-girl.png" alt="Anime character saying hello" />
    </div>
  </div>

  <!-- Main Interface -->
  <main class="main-app">
    <div>
      <h1>Welcome to the Main Interface</h1>
      <p>The intro animation finished and cut smoothly into your page.</p>
    </div>
  </main>

  <script>
    function cutIntro() {
      const intro = document.getElementById("intro");
      intro.classList.add("cut-out");
      document.body.style.overflow = "auto";
    }

    // Auto-cut after 3 seconds
    setTimeout(cutIntro, 3000);
  </script>

</body>
</html>


<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>itMercadoshop-.com — Modern Storefront</title>
  <style>
    :root {
      --bg: #0b0f17;
      --surface: rgba(20, 27, 41, 0.72);
      --surface-solid: #141b29;
      --border: rgba(255, 255, 255, 0.1);
      --text: #f3f6fc;
      --muted: #9aa6bc;
      --accent: #38bdf8;
      --accent-2: #a855f7;
      --success: #22c55e;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background:
        radial-gradient(circle at 15% 15%, rgba(56, 189, 248, 0.16), transparent 40%),
        radial-gradient(circle at 85% 10%, rgba(168, 85, 247, 0.16), transparent 42%),
        var(--bg);
      color: var(--text);
      min-height: 100vh;
    }

    /* Navbar */
    header {
      position: sticky;
      top: 0;
      z-index: 20;
      backdrop-filter: blur(14px);
      background: rgba(11, 15, 23, 0.75);
      border-bottom: 1px solid var(--border);
    }
<img src="photo.jpg" alt="A mountain landscape at sunrise" width="600" />
    .nav {
      max-width: 1160px;
      margin: 0 auto;
      padding: 0.9rem 1.25rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
      flex-wrap: wrap;
    }

    .brand {
      font-weight: 800;
      font-size: 1.15rem;
      letter-spacing: 0.02em;
      background: linear-gradient(90deg, var(--accent), var(--accent-2));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      text-decoration: none;
    }

    .search-box {
      flex: 1;
      max-width: 380px;
      display: flex;
      align-items: center;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 999px;
      padding: 0.45rem 0.9rem;
    }

    .search-box input {
      width: 100%;
      background: transparent;
      border: none;
      outline: none;
      color: var(--text);
      font-size: 0.92rem;
    }

    .cart-btn {
      background: linear-gradient(135deg, var(--accent), var(--accent-2));
      color: #061018;
      border: none;
      border-radius: 999px;
      padding: 0.55rem 1rem;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.15s ease, filter 0.15s ease;
    }

    .cart-btn:hover { transform: translateY(-1px); filter: brightness(1.08); }

    /* Hero */
    .hero {
      max-width: 1160px;
      margin: 2.2rem auto 1.2rem;
      padding: 2.5rem 2rem;
      border-radius: 24px;
      background: var(--surface);
      border: 1px solid var(--border);
      display: grid;
      gap: 1rem;
    }

    .badge {
      display: inline-block;
      width: fit-content;
      font-size: 0.78rem;
      padding: 0.3rem 0.75rem;
      border-radius: 999px;
      background: rgba(56, 189, 248, 0.14);
      border: 1px solid rgba(56, 189, 248, 0.35);
      color: #7dd3fc;
    }

    h1 {
      font-size: clamp(1.8rem, 4vw, 3rem);
      line-height: 1.1;
      letter-spacing: -0.02em;
    }

    .hero p { color: var(--muted); max-width: 60ch; }

    /* Filters */
    .filters {
      max-width: 1160px;
      margin: 1rem auto;
      padding: 0 1.25rem;
      display: flex;
      gap: 0.5rem;
      flex-wrap: wrap;
    }

    .chip {
      background: var(--surface);
      color: var(--muted);
      border: 1px solid var(--border);
      padding: 0.45rem 0.9rem;
      border-radius: 999px;
      cursor: pointer;
      font-size: 0.88rem;
      transition: 0.15s ease;
    }

    .chip.active, .chip:hover {
      color: var(--text);
      border-color: var(--accent);
      background: rgba(56, 189, 248, 0.15);
    }

    /* Product Grid */
    .grid {
      max-width: 1160px;
      margin: 1rem auto 4rem;
      padding: 0 1.25rem;
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
      gap: 1.15rem;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 1.15rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 0.85rem;
      transition: transform 0.2s ease, border-color 0.2s ease;
    }

    .card:hover {
      transform: translateY(-4px);
      border-color: rgba(56, 189, 248, 0.45);
    }

    .thumb {
      height: 135px;
      border-radius: 14px;
      display: grid;
      place-items: center;
      font-size: 2.4rem;
      background: linear-gradient(135deg, rgba(56, 189, 248, 0.16), rgba(168, 85, 247, 0.18));
      border: 1px solid var(--border);
    }

    .meta { display: flex; justify-content: space-between; align-items: center; }
    .cat { font-size: 0.76rem; color: var(--muted); text-transform: uppercase; letter-spacing: 0.06em; }
    .price { font-weight: 700; color: #7dd3fc; }
    .card h3 { font-size: 1.05rem; }
    .card p { font-size: 0.88rem; color: var(--muted); }

    .add-btn {
      width: 100%;
      padding: 0.65rem;
      border-radius: 12px;
      border: 1px solid var(--border);
      background: rgba(255, 255, 255, 0.06);
      color: var(--text);
      font-weight: 600;
      cursor: pointer;
      transition: background 0.15s ease;
    }

    .add-btn:hover { background: rgba(56, 189, 248, 0.22); }

    /* Drawer */
    .drawer {
      position: fixed;
      top: 0;
      right: -380px;
      width: min(380px, 100vw);
      height: 100vh;
      background: var(--surface-solid);
      border-left: 1px solid var(--border);
      padding: 1.35rem;
      display: flex;
      flex-direction: column;
      gap: 1rem;
      z-index: 40;
      transition: right 0.25s ease;
    }

    .drawer.open { right: 0; }
    .drawer-head { display: flex; justify-content: space-between; align-items: center; }
    .close-btn { background: none; border: none; color: var(--text); font-size: 1.4rem; cursor: pointer; }
    .cart-items { flex: 1; overflow-y: auto; display: flex; flex-direction: column; gap: 0.7rem; }

    .cart-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 0.7rem;
      border-radius: 12px;
      background: rgba(255, 255, 255, 0.04);
      border: 1px solid var(--border);
      font-size: 0.9rem;
    }

    .checkout-btn {
      width: 100%;
      padding: 0.8rem;
      border: none;
      border-radius: 14px;
      background: var(--success);
      color: #052010;
      font-weight: 800;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <header>
    <nav class="nav">
      <a class="brand" href="#">itMercadoshop-.com</a>
      <div class="search-box">
        <input id="searchInput" type="search" placeholder="Search gear, drops, bundles..." />
      </div>
      <button class="cart-btn" id="openCart">Cart (<span id="cartCount">0</span>)</button>
    </nav>
  </header>

  <section class="hero">
    <span class="badge">DROP 04 • LIVE INTERFACE</span>
    <h1>Shop faster at <span style="color:#7dd3fc">itMercadoshop-.com</span></h1>
    <p>Clean glass panels, instant category filtering, and a live shopping cart—all in one lightweight page.</p>
  </section>

  <div class="filters" id="filters">
    <button class="chip active" data-cat="all">All</button>
    <button class="chip" data-cat="tech">Tech</button>
    <button class="chip" data-cat="audio">Audio</button>
    <button class="chip" data-cat="desk">Desk</button>
  </div>

  <main class="grid" id="productGrid"></main>

  <aside class="drawer" id="drawer">
    <div class="drawer-head">
      <h3>Your Cart</h3>
      <button class="close-btn" id="closeCart" aria-label="Close cart">&times;</button>
    </div>
    <div class="cart-items" id="cartItems"></div>
    <div>
      <p style="margin-bottom:0.75rem; font-weight:700;">Total: $<span id="cartTotal">0.00</span></p>
      <button class="checkout-btn" id="checkoutBtn">Checkout</button>
    </div>
  </aside>

  <script>
    const products = [
      { id: 1, name: "Pulse Wireless Buds", cat: "audio", price: 59, emoji: "🎧", desc: "Low-latency earbuds with crisp bass." },
      { id: 2, name: "Aero Mechanical Pad", cat: "desk", price: 44, emoji: "⌨️", desc: "Compact hot-swap macro deck." },
      { id: 3, name: "Volt GaN 65W Brick", cat: "tech", price: 39, emoji: "⚡", desc: "Pocket fast charger for laptop & phone." },
      { id: 4, name: "Halo Desk Lamp", cat: "desk", price: 49, emoji: "💡", desc: "Stepless warm/cool monitor bar." },
      { id: 5, name: "Studio DAC Dongle", cat: "audio", price: 35, emoji: "🎛️", desc: "USB-C lossless headphone amp." },
      { id: 6, name: "NVMe Pocket Dock", cat: "tech", price: 72, emoji: "💾", desc: "10Gbps SSD enclosure with cooling fins." }
    ];

    let activeCat = "all";
    let query = "";
    const cart = new Map();

    const grid = document.getElementById("productGrid");
    const drawer = document.getElementById("drawer");

    function renderProducts() {
      const filtered = products.filter(p =>
        (activeCat === "all" || p.cat === activeCat) &&
        (p.name.toLowerCase().includes(query) || p.desc.toLowerCase().includes(query))
      );

      grid.innerHTML = filtered.map(p => `
        <article class="card">
          <div class="thumb">${p.emoji}</div>
          <div class="meta">
            <span class="cat">${p.cat}</span>
            <span class="price">$${p.price.toFixed(2)}</span>
          </div>
          <h3>${p.name}</h3>
          <p>${p.desc}</p>
          <button class="add-btn" onclick="addToCart(${p.id})">Add to Cart</button>
        </article>
      `).join("") || `<p style="color:var(--muted)">No items match your search.</p>`;
    }

    function addToCart(id) {
      const item = products.find(p => p.id === id);
      const existing = cart.get(id) || { ...item, qty: 0 };
      existing.qty += 1;
      cart.set(id, existing);
      renderCart();
      drawer.classList.add("open");
    }

    function renderCart() {
      const items = [...cart.values()];
      const count = items.reduce((s, i) => s + i.qty, 0);
      const total = items.reduce((s, i) => s + i.qty * i.price, 0);

      document.getElementById("cartCount").textContent = count;
      document.getElementById("cartTotal").textContent = total.toFixed(2);
      document.getElementById("cartItems").innerHTML = items.length
        ? items.map(i => `
            <div class="cart-item">
              <div><strong>${i.name}</strong><br><small style="color:var(--muted)">Qty: ${i.qty}</small></div>
              <span>$${(i.qty * i.price).toFixed(2)}</span>
            </div>
          `).join("")
        : `<p style="color:var(--muted)">Your cart is empty.</p>`;
    }

    document.getElementById("filters").addEventListener("click", e => {
      if (!e.target.matches(".chip")) return;
      document.querySelectorAll(".chip").forEach(c => c.classList.remove("active"));
      e.target.classList.add("active");
      activeCat = e.target.dataset.cat;
      renderProducts();
    });

    document.getElementById("searchInput").addEventListener("input", e => {
      query = e.target.value.trim().toLowerCase();
      renderProducts();
    });

    document.getElementById("openCart").onclick = () => drawer.classList.add("open");
    document.getElementById("closeCart").onclick = () => drawer.classList.remove("open");
    document.getElementById("checkoutBtn").onclick = () => {
      if (!cart.size) return;
      alert("Order preview placed for itMercadoshop-.com!");
      cart.clear();
      renderCart();
      drawer.classList.remove("open");
    };

    renderProducts();
    renderCart();
  </script>
</body>
</html>
