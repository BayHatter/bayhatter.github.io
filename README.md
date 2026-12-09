<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="Support BayHatter's independent browser extension development.">
  <title>BayHatter — Support Free Extensions</title>
  <style>
    :root {
      --navy: #101827;
      --gold: #f5a623;
      --gold-hover: #e99a17;
      --ink: #172033;
      --muted: #667085;
      --page: #ffffff;
      --soft: #f1f5f9;
      --blue: #e8f2ff;
      --pink: #fff0f4;
      --green: #eaf7ef;
      --radius: 16px;
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0; padding: 24px 16px 40px;
      background: var(--page); color: var(--ink);
      font-family: Arial, Helvetica, sans-serif;
    }
    .wrap { width: min(100%, 980px); margin: 0 auto; }
    .hero {
      background: var(--navy); color: white; border-radius: 20px;
      padding: 18px 18px 22px; box-shadow: 0 8px 24px rgba(16,24,39,.10);
    }
    .brand { display:flex; align-items:center; gap:10px; min-height:36px; }
    .brand-mark {
      display:grid; place-items:center; width:36px; height:36px;
      border-radius:10px; background:var(--gold); color:var(--navy);
      font-size:20px; font-weight:700;
    }
    .brand-name { font-size:14px; font-weight:800; letter-spacing:.35px; }
    .brand-pill { margin-left:auto; width:92px; height:15px; border-radius:99px; background:#09b95b; }
    .rule { height:1px; background:#465064; margin:14px 0 28px; }
    h1 { margin:0 0 8px; text-align:center; font-size:clamp(23px,4vw,30px); line-height:1.2; }
    .tagline { margin:0 0 9px; color:#f5c35c; text-align:center; font-weight:700; font-size:clamp(17px,3vw,21px); }
    .intro { max-width:790px; margin:0 auto 18px; color:#e2e8f0; text-align:center; line-height:1.55; font-size:14px; }
    .main-cta {
      display:flex; justify-content:center; align-items:center; gap:9px;
      width:100%; min-height:52px; padding:13px 18px; border-radius:12px;
      background:var(--gold); color:#172033; text-decoration:none;
      font-weight:800; transition:background .2s, transform .2s;
    }
    .main-cta:hover { background:var(--gold-hover); transform:translateY(-1px); }
    .payments { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:12px; margin:16px 0; }
    .card {
      min-height:126px; border-radius:14px; padding:17px;
      display:flex; flex-direction:column; align-items:flex-start; gap:8px;
    }
    .card.crypto { background:var(--soft); }
    .card.wise { background:var(--blue); }
    .card.patreon { background:var(--pink); }
    .card.bank { background:var(--green); }
    .symbol { font-size:23px; line-height:1; font-weight:700; }
    .crypto .symbol { color:#d99b20; }
    .wise .symbol { color:#2869b2; }
    .patreon .symbol { color:#c83b66; }
    .bank .symbol { color:#27834c; }
    .card h2 { margin:0; font-size:17px; font-weight:700; }
    .card p { margin:0; color:#667085; font-size:13px; line-height:1.4; }
    .card a { color:#225ca8; font-size:13px; font-weight:700; text-decoration:none; margin-top:auto; }
    .card a:hover { text-decoration:underline; }
    .thanks {
      background:var(--soft); border-radius:14px; padding:18px;
      margin-top:4px; line-height:1.55;
    }
    .thanks h2 { margin:0 0 7px; font-size:19px; }
    .thanks p { margin:0; color:#667085; font-size:14px; }
    .details { margin-top:18px; display:grid; gap:12px; }
    .detail {
      border:1px solid #e4e7ec; border-radius:14px; padding:18px;
      scroll-margin-top:20px;
    }
    .detail h3 { margin:0 0 10px; }
    .detail p { margin:6px 0; color:#475467; font-size:14px; }
    .placeholder { display:inline-block; min-width:64px; padding:4px 8px; border-radius:6px; background:#f2f4f7; color:#344054; font-family:monospace; }
    .copy {
      border:0; border-radius:8px; background:var(--navy); color:white;
      padding:8px 12px; cursor:pointer; font-weight:700; margin-top:8px;
    }
    footer { text-align:center; color:#667085; font-size:12px; padding:22px 8px 0; }
    @media (max-width:600px) {
      body { padding:12px 10px 28px; }
      .hero { padding:15px 13px 17px; border-radius:16px; }
      .rule { margin:12px 0 24px; }
      .payments { gap:9px; }
      .card { padding:13px; min-height:132px; }
      .card h2 { font-size:15px; }
      .card p, .card a { font-size:12px; }
    }
    @media (max-width:360px) { .payments { grid-template-columns:1fr; } }
  </style>

  <!-- Google Analytics: replace G-RG9SDSL496 with your GA4 Measurement ID. -->
  <script async src="https://www.googletagmanager.com/gtag/js?id=G-G-RG9SDSL496"></script>
  <script>
    window.dataLayer = window.dataLayer || [];
    function gtag(){dataLayer.push(arguments);}
    gtag('js', new Date());
    gtag('config', 'G-RG9SDSL496');
  </script>
</head>
<body>
  <main class="wrap">
    <section class="hero">
      <div class="brand">
        <div class="brand-mark" aria-hidden="true">☕</div>
        <div class="brand-name">BAYHATTER</div>
        <div class="brand-pill" aria-hidden="true"></div>
      </div>
      <div class="rule"></div>
      <h1>Support Free Extensions</h1>
      <p class="tagline">Keep Them Updated. Build More.</p>
      <p class="intro">I am an independent developer creating useful browser extensions. Your support helps me maintain existing extensions, add new features, fix bugs, and develop more free extensions for everyone.</p>
      <a class="main-cta" href="#payment-options">☕&nbsp; Support My Work</a>
    </section>

    <section class="payments" id="payment-options" aria-label="Payment options">
      <article class="card crypto">
        <div class="symbol" aria-hidden="true">₿</div>
        <h2>Cryptocurrency</h2>
        <p>Bitcoin, USDT and other supported networks</p>
        <a href="#crypto-details">View payment details →</a>
      </article>
      <article class="card wise">
        <div class="symbol" aria-hidden="true">◎</div>
        <h2>Wise</h2>
        <p>International transfers</p>
        <a href="#wise-details">View Wise details →</a>
      </article>
      <article class="card patreon">
        <div class="symbol" aria-hidden="true">♡</div>
        <h2>Patreon</h2>
        <p>Become a recurring supporter</p>
        <a href="https://www.patreon.com/BayHatter/membership" target="_blank" rel="noopener">Support on Patreon →</a>
      </article>
      <article class="card bank">
        <div class="symbol" aria-hidden="true">▤</div>
        <h2>Bank Transfer</h2>
        <p>Direct bank support</p>
        <a href="#bank-details">View bank details →</a>
      </article>
    </section>

    <section class="thanks">
      <h2>Every contribution matters</h2>
      <p>Thank you for supporting independent development. Your contribution helps keep useful extensions accessible to everyone.</p>
    </section>

    <section class="details" aria-label="Payment details">
      <article class="detail" id="crypto-details">
        <h3>Cryptocurrency payment details</h3>
        <p>Bitcoin address: <span class="placeholder">1</span></p>
        <p>USDT address: <span class="placeholder">1</span></p>
        <p>Network: <span class="placeholder">1</span></p>
        <p><strong>Important:</strong> Check the wallet address and network carefully before sending. Replace all placeholder values before publishing.</p>
      </article>
      <article class="detail" id="wise-details">
        <h3>Wise payment details</h3>
        <p>Wise payment link or tag: <span class="placeholder">1</span></p>
        <p>Replace the placeholder with your real Wise link before publishing.</p>
      </article>
      <article class="detail" id="bank-details">
        <h3>Bank transfer details</h3>
        <p>Bank name: <span class="placeholder">1</span></p>
        <p>Account holder: <span class="placeholder">1</span></p>
        <p>IBAN / account number: <span class="placeholder">1</span></p>
        <p>Replace these placeholders with the details you are comfortable making public.</p>
      </article>
    </section>

    <footer>Made with care by BayHatter</footer>
  </main>
</body>
</html>
