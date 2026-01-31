<!DOCTYPE html>
<html lang="ro">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover" />
  <meta name="theme-color" content="#0b0b0c" />
  <title>ASU ROCO TRAVEL — Luxury Travel 2026</title>
  <meta name="description" content="ASU ROCO TRAVEL — luxury travel, itinerarii premium, resorturi 5★. Primești ofertă rapid pe WhatsApp." />

  <!-- Open Graph -->
  <meta property="og:title" content="ASU ROCO TRAVEL — Luxury Travel 2026" />
  <meta property="og:description" content="Luxury Travel • Oferte rapide pe WhatsApp • Destinații premium" />
  <meta property="og:type" content="website" />
  <!-- <meta property="og:image" content="https://siteul-tau.ro/og-cover.jpg" /> -->

  <!-- Favicon -->
  <link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Ctext y='0.9em' font-size='90'%3E%F0%9F%8C%8D%3C/text%3E%3C/svg%3E">

  <!-- Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;700&family=Montserrat:wght@300;400;500;600&display=swap" rel="stylesheet">

  <!-- Basic perf hints -->
  <link rel="preconnect" href="https://images.unsplash.com" crossorigin>

  <style>
    :root{
      --bg:#0b0b0c;
      --panel: rgba(255,255,255,.035);
      --panel2: rgba(255,255,255,.055);
      --text:#f2f2f5;
      --muted:#a9a9b2;
      --gold:#d4af37;
      --gold2:#f5d37a;
      --line: rgba(255,255,255,.10);
      --shadow: 0 18px 60px rgba(0,0,0,.55);
      --radius: 20px;
      --max: 980px;
      --speed: 220ms;
    }

    *{box-sizing:border-box}
    html{scroll-behavior:smooth}
    body{
      margin:0;
      color:var(--text);
      font-family:Montserrat, system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
      line-height:1.55;
      background:
        radial-gradient(1100px 520px at 50% -12%, rgba(212,175,55,.14), transparent 60%),
        radial-gradient(900px 520px at 10% 10%, rgba(212,175,55,.07), transparent 55%),
        radial-gradient(900px 520px at 90% 20%, rgba(255,255,255,.05), transparent 55%),
        var(--bg);
      overflow-x:hidden;
    }

    a{color:inherit;text-decoration:none}
    .wrap{max-width:var(--max);margin:0 auto;padding:18px}
    .muted{color:var(--muted)}
    .tiny{font-size:12px}

    /* Topbar */
    .top{
      position:sticky;top:0;z-index:50;
      backdrop-filter: blur(12px);
      background: rgba(10,10,12,.58);
      border-bottom:1px solid var(--line);
    }
    .topInner{
      max-width:var(--max);
      margin:0 auto;
      padding:12px 18px;
      display:flex;align-items:center;justify-content:space-between;gap:12px;
    }
    .brand{display:flex;align-items:center;gap:10px;min-width:0}
    .logo{
      width:44px;height:44px;border-radius:16px;
      display:grid;place-items:center;
      border:1px solid rgba(212,175,55,.45);
      background: linear-gradient(145deg, rgba(212,175,55,.22), rgba(212,175,55,.06));
      box-shadow: 0 12px 26px rgba(0,0,0,.38);
      color:var(--gold2);
      font-weight:800;letter-spacing:.5px;
      flex:0 0 auto;
    }
    .brandTxt{min-width:0}
    .brandTxt h1{
      margin:0;
      font-size:12px;
      letter-spacing:2.6px;
      text-transform:uppercase;
      white-space:nowrap;overflow:hidden;text-overflow:ellipsis;
    }
    .brandTxt p{
      margin:2px 0 0;
      font-size:11px;
      letter-spacing:1.2px;
      color:var(--muted);
      white-space:nowrap;overflow:hidden;text-overflow:ellipsis;
    }

    .nav{
      display:flex;align-items:center;gap:8px;flex-wrap:wrap;justify-content:flex-end;
    }

    .pill{
      display:inline-flex;align-items:center;gap:8px;
      padding:10px 12px;border-radius:999px;
      border:1px solid rgba(255,255,255,.12);
      background: rgba(255,255,255,.04);
      font-size:12px;
      letter-spacing:1.05px;
      text-transform:uppercase;
      white-space:nowrap;
      transition: transform var(--speed) ease, border-color var(--speed) ease, background var(--speed) ease;
    }
    .pill:hover{border-color: rgba(212,175,55,.35); transform: translateY(-1px)}
    .pill.gold{
      border-color: rgba(212,175,55,.65);
      background: linear-gradient(180deg, rgba(212,175,55,.26), rgba(255,255,255,.02));
    }
    .pill.gold:hover{border-color: rgba(212,175,55,.95)}

    /* Hero */
    .hero{
      border:1px solid var(--line);
      border-radius: var(--radius);
      overflow:hidden;
      box-shadow: var(--shadow);
      margin-top:14px;
      position:relative;
      isolation:isolate;
      background: rgba(255,255,255,.02);
    }
    .heroBg{
      position:absolute; inset:0;
      background:
        linear-gradient(115deg, rgba(0,0,0,.86), rgba(0,0,0,.15)),
        url("https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=2200&q=70");
      background-size:cover;
      background-position:center;
      filter: saturate(1.05) contrast(1.03);
      transform: scale(1.02);
      z-index:-2;
    }
    .heroGlow{
      position:absolute; inset:-40%;
      background: radial-gradient(circle at 30% 30%, rgba(212,175,55,.22), transparent 48%),
                  radial-gradient(circle at 70% 20%, rgba(255,255,255,.10), transparent 42%);
      z-index:-1;
      pointer-events:none;
      animation: floatGlow 10s ease-in-out infinite;
      opacity:.75;
    }
    @keyframes floatGlow{
      0%,100%{transform: translate3d(0,0,0)}
      50%{transform: translate3d(18px, -10px, 0)}
    }

    .heroInner{padding:18px}
    .kicker{
      display:inline-flex;align-items:center;gap:10px;
      color: rgba(212,175,55,.95);
      letter-spacing: 3px;
      text-transform:uppercase;
      font-size:12px;
      margin-bottom:10px;
    }
    .kicker .dot{
      width:6px;height:6px;border-radius:999px;background: rgba(212,175,55,.95);
      box-shadow: 0 0 0 6px rgba(212,175,55,.12);
    }
    .heroTitle{
      font-family:"Playfair Display", serif;
      font-size:42px;
      line-height:1.02;
      margin:0 0 10px;
      letter-spacing:.4px;
      max-width: 18ch;
    }
    .heroSub{
      margin:0 0 16px;
      color: rgba(240,240,242,.86);
      max-width: 60ch;
    }

    .ctaRow{
      display:flex; gap:10px; flex-wrap:wrap;
      margin-top:10px;
    }
    .btn{
      display:inline-flex;align-items:center;justify-content:center;gap:10px;
      padding:12px 14px;border-radius:16px;
      border:1px solid rgba(255,255,255,.12);
      background: rgba(255,255,255,.04);
      box-shadow: 0 12px 30px rgba(0,0,0,.35);
      font-size:13px;
      letter-spacing:1.1px;
      text-transform:uppercase;
      transition: transform var(--speed) ease, border-color var(--speed) ease, background var(--speed) ease;
    }
    .btn:hover{transform: translateY(-1px); border-color: rgba(212,175,55,.35)}
    .btn.gold{
      border-color: rgba(212,175,55,.70);
      background: linear-gradient(180deg, rgba(212,175,55,.26), rgba(255,255,255,.02));
    }
    .btn.gold:hover{border-color: rgba(212,175,55,.95)}
    .btn .arrow{color: rgba(212,175,55,.95); font-weight:800}

    .grid2{
      display:grid;
      grid-template-columns: 1.2fr .8fr;
      gap:14px;
      margin-top:14px;
    }

    /* Quick Quote card */
    .quote{
      border:1px solid rgba(212,175,55,.22);
      background: rgba(212,175,55,.06);
      border-radius:16px;
      padding:14px;
      box-shadow: 0 12px 35px rgba(0,0,0,.35);
    }
    .quote h3{
      margin:0 0 8px;
      font-size:13px;
      letter-spacing:1.4px;
      text-transform:uppercase;
      color: rgba(212,175,55,.95);
    }
    .quote form{display:grid; gap:10px; margin-top:10px}
    .row2{display:grid;grid-template-columns:1fr 1fr; gap:10px}
    label{font-size:11px; letter-spacing:1.2px; text-transform:uppercase; color: rgba(240,240,242,.78)}
    input, select, textarea{
      width:100%;
      padding:12px 12px;
      border-radius:14px;
      border:1px solid rgba(255,255,255,.12);
      background: rgba(10,10,12,.35);
      color: var(--text);
      outline:none;
      font: inherit;
    }
    textarea{min-height:92px; resize:vertical}
    input:focus, select:focus, textarea:focus{
      border-color: rgba(212,175,55,.55);
      box-shadow: 0 0 0 4px rgba(212,175,55,.10);
    }
    .mini{
      display:flex; gap:10px; flex-wrap:wrap; align-items:center; justify-content:space-between;
      margin-top:10px;
    }
    .mini .hint{color: rgba(240,240,242,.72); font-size:12px}
    .mini .hint b{color: rgba(212,175,55,.95)}

    /* Stats */
    .stats{
      display:grid;
      grid-template-columns: 1fr 1fr;
      gap:10px;
      align-content:start;
    }
    .stat{
      border:1px solid var(--line);
      background: rgba(255,255,255,.03);
      border-radius:16px;
      padding:14px;
      box-shadow: 0 12px 35px rgba(0,0,0,.35);
      position:relative;
      overflow:hidden;
    }
    .stat:before{
      content:"";
      position:absolute; inset:-80px -80px auto auto;
      width:180px; height:180px;
      background: radial-gradient(circle, rgba(212,175,55,.18), transparent 55%);
      transform: rotate(15deg);
    }
    .stat b{display:block; font-size:18px; letter-spacing:.5px}
    .stat span{
      display:block;
      margin-top:4px;
      font-size:11px;
      letter-spacing:1.2px;
      text-transform:uppercase;
      color: rgba(212,175,55,.90);
    }
    .stat p{margin:8px 0 0; color: var(--muted); font-size:13px}

    /* Sections */
    .section{
      margin-top:14px;
      border:1px solid var(--line);
      border-radius: var(--radius);
      background: var(--panel);
      box-shadow: 0 12px 40px rgba(0,0,0,.38);
      padding:16px;
    }
    .sectionTitle{
      display:flex;align-items:flex-end;justify-content:space-between;gap:10px;
      margin-bottom:12px;
    }
    .sectionTitle h2{
      margin:0;
      font-family:"Playfair Display", serif;
      font-size:22px;
      letter-spacing:.5px;
    }
    .sectionTitle p{margin:0;font-size:12px;color:var(--muted)}

    .cards{
      display:grid;
      grid-template-columns: repeat(3, 1fr);
      gap:10px;
    }
    .card{
      border:1px solid var(--line);
      background: rgba(10,10,12,.35);
      border-radius:16px;
      padding:14px;
      transition: transform var(--speed) ease, border-color var(--speed) ease;
      position:relative;
      overflow:hidden;
    }
    .card:hover{transform: translateY(-2px); border-color: rgba(212,175,55,.30)}
    .chip{
      display:inline-flex;align-items:center;
      padding:7px 10px;border-radius:999px;
      border:1px solid rgba(212,175,55,.28);
      background: rgba(212,175,55,.06);
      font-size:11px;
      letter-spacing:1.2px;
      text-transform:uppercase;
      color: rgba(212,175,55,.95);
      margin-bottom:10px;
      gap:8px;
    }
    .card h3{margin:0 0 8px; font-size:14px; letter-spacing:.2px}
    .card p{margin:0; font-size:13px; color: var(--muted)}
    .card .link{
      margin-top:12px;
      display:inline-flex; gap:8px; align-items:center;
      font-size:12px; text-transform:uppercase; letter-spacing:1.1px;
      color: rgba(212,175,55,.95);
    }

    /* Destinations tags */
    .tags{display:flex; flex-wrap:wrap; gap:8px; margin-top:10px}
    .tag{
      padding:9px 10px;
      border-radius:999px;
      border:1px solid rgba(255,255,255,.12);
      background: rgba(255,255,255,.03);
      font-size:12px;
      letter-spacing:1px;
      text-transform:uppercase;
      color: rgba(240,240,242,.82);
    }
    .tag.gold{border-color: rgba(212,175,55,.38); color: rgba(212,175,55,.95); background: rgba(212,175,55,.06)}

    /* Gallery */
    .gallery{
      display:grid;
      grid-template-columns: repeat(4, 1fr);
      gap:10px;
      margin-top:10px;
    }
    figure{
      margin:0;
      border-radius:16px;
      overflow:hidden;
      border:1px solid var(--line);
      background:#111;
      position:relative;
      min-height:140px;
    }
    figure img{
      width:100%; height:160px;
      object-fit:cover; display:block;
      filter: contrast(1.02) saturate(1.06);
      transform: scale(1.01);
      transition: transform var(--speed) ease;
    }
    figure:hover img{transform: scale(1.06)}
    figcaption{
      position:absolute; left:10px; right:10px; bottom:9px;
      font-size:11px; letter-spacing:1.3px; text-transform:uppercase;
      color: rgba(212,175,55,.95);
      text-shadow: 0 6px 18px rgba(0,0,0,.9);
    }

    /* Testimonials */
    .testis{display:grid; grid-template-columns: 1fr 1fr; gap:10px}
    .quoteCard{
      border:1px solid var(--line);
      background: rgba(10,10,12,.35);
      border-radius:16px;
      padding:14px;
    }
    .quoteCard .stars{color: rgba(212,175,55,.95); letter-spacing:2px}
    .quoteCard p{margin:8px 0 0; color: rgba(240,240,242,.86)}
    .quoteCard .who{margin-top:10px; color: var(--muted); font-size:12px; text-transform:uppercase; letter-spacing:1.1px}

    /* FAQ */
    details{
      border:1px solid var(--line);
      border-radius:16px;
      background: rgba(10,10,12,.32);
      padding:12px 14px;
    }
    details + details{margin-top:10px}
    summary{
      cursor:pointer;
      list-style:none;
      font-weight:600;
      letter-spacing:.2px;
    }
    summary::-webkit-details-marker{display:none}
    details p{margin:10px 0 0; color: var(--muted)}

    /* Footer */
    .footer{
      margin:14px 0 22px;
      color:#7f7f8a;
      font-size:12px;
      letter-spacing:1.2px;
      text-transform:uppercase;
      text-align:center;
    }

    /* Floating WhatsApp */
    .float{
      position:fixed; right:14px; bottom:14px; z-index:99;
    }
    .float a{
      display:flex; align-items:center; gap:10px;
      padding:12px 14px;
      border-radius:999px;
      border:1px solid rgba(212,175,55,.45);
      background: rgba(10,10,12,.70);
      backdrop-filter: blur(12px);
      box-shadow: 0 16px 40px rgba(0,0,0,.45);
      font-size:12px;
      letter-spacing:1.1px;
      text-transform:uppercase;
      color: var(--text);
      transition: transform var(--speed) ease, border-color var(--speed) ease;
    }
    .float a:hover{transform: translateY(-2px); border-color: rgba(212,175,55,.95)}
    .float b{color:var(--gold2)}

    /* Utilities */
    .sr{position:absolute;left:-9999px}
    .divider{height:1px;background: var(--line); margin:14px 0}
    .fadeUp{opacity:0; transform: translateY(10px); transition: opacity 520ms ease, transform 520ms ease}
    .fadeUp.show{opacity:1; transform:none}

    /* Responsive */
    @media (max-width: 980px){
      .cards{grid-template-columns: 1fr}
      .gallery{grid-template-columns: 1fr 1fr}
      .grid2{grid-template-columns: 1fr}
      .testis{grid-template-columns: 1fr}
      .heroTitle{font-size:38px}
    }
    @media (max-width: 380px){
      .heroTitle{font-size:32px}
      .row2{grid-template-columns:1fr}
      .gallery{grid-template-columns:1fr}
      .nav{display:none}
    }
  </style>

  <!-- JSON-LD (SEO) -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "TravelAgency",
    "name": "ASU ROCO TRAVEL",
    "description": "Luxury travel, oferte premium, itinerarii complete.",
    "email": "asuroco3@gmail.com",
    "telephone": "+407459512004",
    "areaServed": "RO",
    "sameAs": [
      "https://www.tiktok.com/@asuroco7",
      "https://www.instagram.com/asuroco"
    ]
  }
  </script>
</head>

<body>
  <div class="top" role="banner">
    <div class="topInner">
      <div class="brand" aria-label="ASU ROCO TRAVEL">
        <div class="logo">AR</div>
        <div class="brandTxt">
          <h1>ASU ROCO TRAVEL</h1>
          <p>Luxury Travel • 2026 Edition</p>
        </div>
      </div>

      <nav class="nav" aria-label="Navigație">
        <a class="pill" href="#pachete">Pachete</a>
        <a class="pill" href="#destinatii">Destinații</a>
        <a class="pill" href="#reviews">Review</a>
        <a class="pill" href="#faq">FAQ</a>
        <a class="pill gold" id="topWa" href="https://wa.me/407459512004">WhatsApp</a>
      </nav>
    </div>
  </div>

  <main class="wrap">
    <!-- HERO -->
    <section class="hero fadeUp" id="home" aria-label="Hero">
      <div class="heroBg" aria-hidden="true"></div>
      <div class="heroGlow" aria-hidden="true"></div>

      <div class="heroInner">
        <div class="kicker"><span class="dot"></span> Exclusive • Premium • Curated</div>
        <h2 class="heroTitle">Travel de lux, făcut simplu.</h2>
        <p class="heroSub">
          Îmi trimiți perioada + bugetul + stilul (resort / city / itinerariu), iar eu îți dau opțiuni premium —
          rapid și clar, direct pe WhatsApp.
        </p>

        <div class="ctaRow">
          <a class="btn gold" id="heroWa" href="https://wa.me/407459512004">
            💬 Cere ofertă pe WhatsApp <span class="arrow">→</span>
          </a>
          <a class="btn" href="https://www.tiktok.com/@asuroco7" rel="noopener">🎵 TikTok <span class="arrow">@asuroco7</span></a>
          <a class="btn" href="https://www.instagram.com/asuroco" rel="noopener">📷 Instagram <span class="arrow">@asuroco</span></a>
          <a class="btn" href="mailto:asuroco3@gmail.com?subject=Oferta%20ASU%20ROCO%20TRAVEL">📩 Email <span class="arrow">→</span></a>
        </div>

        <div class="grid2">
          <!-- Quick Quote -->
          <div class="quote fadeUp" id="oferta">
            <h3>Oferta rapidă (60 sec)</h3>
            <p class="muted" style="margin:0;">
              Completezi 3-4 câmpuri și îți deschid WhatsApp cu mesajul pregătit.
            </p>

            <form id="quoteForm" autocomplete="on">
              <div class="row2">
                <div>
                  <label for="dest">Destinație</label>
                  <input id="dest" name="dest" placeholder="ex: Dubai / Mauritius / Bali" required>
                </div>
                <div>
                  <label for="tip">Tip</label>
                  <select id="tip" name="tip" required>
                    <option value="Resort 5★">Resort 5★</option>
                    <option value="City break luxury">City break luxury</option>
                    <option value="Itinerariu complet">Itinerariu complet</option>
                    <option value="Honeymoon">Honeymoon</option>
                    <option value="Family premium">Family premium</option>
                  </select>
                </div>
              </div>

              <div class="row2">
                <div>
                  <label for="perioada">Perioadă</label>
                  <input id="perioada" name="perioada" placeholder="ex: 10–17 iunie" required>
                </div>
                <div>
                  <label for="buget">Buget (EUR)</label>
                  <input id="buget" name="buget" inputmode="numeric" placeholder="ex: 2500" required>
                </div>
              </div>

              <div>
                <label for="preferinte">Preferințe</label>
                <textarea id="preferinte" name="preferinte" placeholder="ex: plajă + mic dejun, vedere ocean, adult-only, transfer inclus..."></textarea>
              </div>

              <div class="mini">
                <div class="hint">Răspuns rapid • <b>premium options</b> • fără bătăi de cap</div>
                <button class="btn gold" type="submit">Generează WhatsApp <span class="arrow">→</span></button>
              </div>

              <p class="tiny muted" style="margin:10px 0 0;">
                
              </p>
            </form>
          </div>

          <!-- Stats -->
          <div class="stats">
            <div class="stat fadeUp">
              <b>Premium</b>
              <span>Selecție 5★</span>
              <p>Hoteluri, resorturi și experiențe filtrate pe calitate + poziție.</p>
            </div>
            <div class="stat fadeUp">
              <b>Rapid</b>
              <span>WhatsApp first</span>
              <p>Primești opțiuni clare: 2–4 variante, cu pro/contra.</p>
            </div>
            <div class="stat fadeUp">
              <b>Curated</b>
              <span>Stilul tău</span>
              <p>Spune vibe-ul: relax, party, honeymoon, family — îl facem perfect.</p>
            </div>
            <div class="stat fadeUp">
              <b>2026</b>
              <span>Upgrade</span>
              <p>Design modern, conversie mare pentru bio (TikTok/IG).</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- PACKAGES -->
    <section class="section fadeUp" id="pachete">
      <div class="sectionTitle">
        <h2>Pachete premium</h2>
        <p>3 opțiuni clare</p>
      </div>

      <div class="cards">
        <div class="card">
          <div class="chip">🏝️ Resort 5★</div>
          <h3>Relax & Luxury</h3>
          <p>Resort premium, plajă, mic dejun, transfer — 2–3 variante în bugetul tău.</p>
          <a class="link waLink" data-template="Vreau pachetul: Resort 5★ (Relax & Luxury)." href="#">Cere pe WhatsApp →</a>
        </div>

        <div class="card">
          <div class="chip">🌆 City break</div>
          <h3>Luxury City</h3>
          <p>Hotel super poziționat + experiențe: rooftop, fine dining, tururi private.</p>
          <a class="link waLink" data-template="Vreau pachetul: City break (Luxury City)." href="#">Cere pe WhatsApp →</a>
        </div>

        <div class="card">
          <div class="chip">🧭 Itinerariu</div>
          <h3>Plan complet</h3>
          <p>Zboruri, hoteluri, transfer, activități — organizate cap-coadă, fără stres.</p>
          <a class="link waLink" data-template="Vreau pachetul: Itinerariu (Plan complet)." href="#">Cere pe WhatsApp →</a>
        </div>
      </div>
    </section>

    <!-- DESTINATIONS -->
    <section class="section fadeUp" id="destinatii">
      <div class="sectionTitle">
        <h2>Destinații</h2>
        <p>Vibe-based</p>
      </div>

      <p class="muted" style="margin:0;">
        Spune-mi vibe-ul și îți dau opțiuni premium: insule, city, safari, Asia, US, Europa.
      </p>

      <div class="tags" aria-label="Destinații">
        <span class="tag gold">Dubai</span>
        <span class="tag gold">Mauritius</span>
        <span class="tag">Maldives</span>
        <span class="tag">Ibiza</span>
        <span class="tag">Singapore</span>
        <span class="tag">Thailand</span>
        <span class="tag">Vietnam</span>
        <span class="tag">Hong Kong</span>
        <span class="tag">New York</span>
        <span class="tag">Australia</span>
        <span class="tag">Bali</span>
        <span class="tag">London</span>
      </div>

      <div class="divider"></div>

      <div class="gallery" aria-label="Galerie">
        <figure>
          <img src="poze/dubai.jpg" alt="Dubai"
               loading="lazy"
               onerror="this.src='https://images.unsplash.com/photo-1512453979798-5ea266f8880c?auto=format&fit=crop&w=1600&q=70'">
          <figcaption>Dubai • Luxury</figcaption>
        </figure>

        <figure>
          <img src="poze/mauritius.jpg" alt="Mauritius"
               loading="lazy"
               onerror="this.src='https://images.unsplash.com/photo-1500375592092-40eb2168fd21?auto=format&fit=crop&w=1600&q=70'">
          <figcaption>Mauritius • Resort</figcaption>
        </figure>

        <figure>
          <img src="poze/newyork.jpg" alt="New York"
               loading="lazy"
               onerror="this.src='https://images.unsplash.com/photo-1496588152823-86ff7695b7b4?auto=format&fit=crop&w=1600&q=70'">
          <figcaption>New York • City</figcaption>
        </figure>

        <figure>
          <img src="poze/ibiza.jpg" alt="Ibiza"
               loading="lazy"
               onerror="this.src='https://images.unsplash.com/photo-1526779259212-939e64788e3c?auto=format&fit=crop&w=1600&q=70'">
          <figcaption>Ibiza • Summer</figcaption>
        </figure>
      </div>

      <p class="tiny muted" style="margin:10px 0 0;">
        Poze: creezi folder <b>poze</b> lângă <b>index.html</b> și pui: dubai.jpg, mauritius.jpg, newyork.jpg, ibiza.jpg.
      </p>
    </section>

    <!-- REVIEWS -->
    <section class="section fadeUp" id="reviews">
      <div class="sectionTitle">
        <h2>Ce zic oamenii</h2>
        <p>Social proof</p>
      </div>

      <div class="testis">
        <div class="quoteCard">
          <div class="stars">★★★★★</div>
          <p>“Am primit 3 opțiuni premium în aceeași zi. Super clar, fără stres, exact pe vibe-ul nostru.”</p>
          <div class="who">Client • Resort 5★</div>
        </div>
        <div class="quoteCard">
          <div class="stars">★★★★★</div>
          <p>“City break perfect. Hotel top location + recomandări fine dining. Merită 100%.”</p>
          <div class="who">Client • City luxury</div>
        </div>
      </div>

      <p class="tiny muted" style="margin:10px 0 0;">
        
      </p>
    </section>

    <!-- FAQ -->
    <section class="section fadeUp" id="faq">
      <div class="sectionTitle">
        <h2>Întrebări rapide</h2>
        <p>Claritate = conversie</p>
      </div>

      <details>
        <summary>Cât de repede primesc oferta?</summary>
        <p>De obicei rapid, pe WhatsApp. Dacă e itinerariu complex, îți trimit întâi 2–3 direcții și rafinăm.</p>
      </details>

      <details>
        <summary>Pot să-ți zic doar buget + perioadă?</summary>
        <p>Da. Îți propun opțiuni “best value” în zona premium, cu pro/contra.</p>
      </details>

      <details>
        <summary>Lucrezi și cu zboruri + transfer + activități?</summary>
        <p>Da — pot face plan complet cap-coadă, ca să nu pierzi timp.</p>
      </details>
    </section>

    <!-- CONTACT -->
    <section class="section fadeUp" id="contact">
      <div class="sectionTitle">
        <h2>Contact</h2>
        <p>Rapid & oficial</p>
      </div>

      <div class="cards" style="grid-template-columns:1fr 1fr 1fr;">
        <div class="card">
          <div class="chip">💬 WhatsApp</div>
          <h3>0745 951 2004</h3>
          <p>Cel mai rapid: destinație + perioadă + buget + preferințe.</p>
          <a class="link" id="contactWa" href="https://wa.me/407459512004">Scrie acum →</a>
        </div>

        <div class="card">
          <div class="chip">📷 Social</div>
          <h3>@asuroco</h3>
          <p>Conținut real, destinații, tips & vibe.</p>
          <a class="link" href="https://www.instagram.com/asuroco">Instagram →</a>
        </div>

        <div class="card">
          <div class="chip">📩 Email</div>
          <h3>asuroco3@gmail.com</h3>
          <p>Pentru ofertă completă sau cereri speciale.</p>
          <a class="link" href="mailto:asuroco3@gmail.com?subject=Oferta%20ASU%20ROCO%20TRAVEL">Trimite email →</a>
        </div>
      </div>

      <div class="divider"></div>
      <p class="tiny muted" style="margin:0;">
        © 2026 ASU ROCO TRAVEL • Luxury Travel Brand
      </p>
    </section>

    <div class="footer">Made for TikTok Bio • Fast • Premium • 2026</div>
  </main>

  <!-- Floating WhatsApp -->
  <div class="float" aria-label="WhatsApp rapid">
    <a id="floatWa" href="https://wa.me/407459512004">💬 <span>WhatsApp</span> <b>0745 951 2004</b></a>
  </div>

  <script>
    const WA_NUMBER = "407459512004"; // format international fără + (RO: 40...)
    const BRAND = "ASU ROCO TRAVEL";

    // Build WhatsApp URL with message
    function waUrl(message){
      const text = encodeURIComponent(message.trim());
      return `https://wa.me/${WA_NUMBER}?text=${text}`;
    }

    // Smooth reveal animations
    const obs = new IntersectionObserver((entries)=>{
      entries.forEach(e=>{
        if(e.isIntersecting){
          e.target.classList.add("show");
          obs.unobserve(e.target);
        }
      });
    }, {threshold: 0.12});
    document.querySelectorAll(".fadeUp").forEach(el=>obs.observe(el));

    // Quote form => open WhatsApp with prefilled message
    const form = document.getElementById("quoteForm");
    form?.addEventListener("submit", (ev)=>{
      ev.preventDefault();
      const dest = document.getElementById("dest").value.trim();
      const tip = document.getElementById("tip").value.trim();
      const perioada = document.getElementById("perioada").value.trim();
      const buget = document.getElementById("buget").value.trim();
      const pref = document.getElementById("preferinte").value.trim();

      const msg =
`Salut! Sunt interesat(ă) de o ofertă premium.
Brand: ${BRAND}
Destinație: ${dest}
Tip: ${tip}
Perioadă: ${perioada}
Buget: ${buget} EUR
Preferințe: ${pref || "—"}
Mulțumesc!`;

      window.open(waUrl(msg), "_blank", "noopener");
    });

    // Package buttons => WhatsApp quick
    document.querySelectorAll(".waLink").forEach(a=>{
      a.addEventListener("click", (e)=>{
        e.preventDefault();
        const t = a.getAttribute("data-template") || "Vreau o ofertă premium.";
        const msg = `Salut! ${t}\nPerioadă: \nBuget: \nDestinație/vibe: \nMulțumesc!`;
        window.open(waUrl(msg), "_blank", "noopener");
      });
    });

    // Ensure top CTA links point to WhatsApp
    ["topWa","heroWa","contactWa","floatWa"].forEach(id=>{
      const el = document.getElementById(id);
      if(el) el.href = `https://wa.me/${WA_NUMBER}`;
    });
  </script>
</body>
</html>
