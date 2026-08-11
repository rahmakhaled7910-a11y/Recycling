<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>RE:LOOP — Reduce, Reuse, Recycle</title>
<style>
  :root{
    --bg:#0A140D;
    --bg-soft:#0E1B12;
    --panel:#122318;
    --panel-2:#17291C;
    --line: rgba(200,232,90,0.14);
    --line-soft: rgba(237,237,227,0.09);
    --text:#EDEDE3;
    --text-dim: rgba(237,237,227,0.66);
    --text-faint: rgba(237,237,227,0.42);
 
    --lime:#C7E75A;
    --lime-deep:#8FB233;
    --teal:#3CB88F;
    --sky:#6C93E8;
    --amber:#DDA847;
    --slate:#95A69B;
    --rust:#CE7A56;
 
    --paper-mat: var(--amber);
    --plastic-mat: var(--sky);
    --glass-mat: var(--teal);
    --metal-mat: var(--slate);
    --organic-mat: var(--lime);
    --danger: var(--rust);
 
    --display: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, "Noto Serif", serif;
    --body: Inter, "Segoe UI", ui-sans-serif, system-ui, -apple-system, Arial, sans-serif;
    --mono: "IBM Plex Mono", SFMono-Regular, Menlo, Consolas, "Courier New", monospace;
  }
 
  *{margin:0;padding:0;box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    background:var(--bg);
    color:var(--text);
    font-family:var(--body);
    line-height:1.55;
    -webkit-font-smoothing:antialiased;
  }
  a{color:inherit;text-decoration:none;cursor:default;}
  button{font-family:inherit;cursor:pointer;border:none;background:none;color:inherit;}
  ul{list-style:none;}
  img,svg{display:block;max-width:100%;}
  .wrap{max-width:1180px;margin:0 auto;padding:0 32px;}
  section{position:relative;}
  .eyebrow{
    font-family:var(--mono);
    font-size:12px;
    letter-spacing:.14em;
    text-transform:uppercase;
    display:flex;align-items:center;gap:10px;
    color:var(--lime);
  }
  .eyebrow .dot{width:6px;height:6px;border-radius:50%;display:inline-block;background:var(--lime);box-shadow:0 0 0 4px rgba(199,231,90,0.14);}
  h1,h2,h3{font-family:var(--display);font-weight:600;letter-spacing:-0.01em;color:var(--text);}
  .visually-hidden{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0,0,0,0);white-space:nowrap;}
 
  :focus-visible{outline:2px solid var(--lime);outline-offset:3px;}
 
  /* ---------- NAV ---------- */
  header{
    position:sticky;top:0;z-index:50;
    background:rgba(10,20,13,0.72);
    backdrop-filter:blur(14px);
    border-bottom:1px solid var(--line-soft);
  }
  nav.wrap{
    display:flex;align-items:center;justify-content:space-between;
    height:74px;
  }
  .brand{
    font-family:var(--display);
    font-size:20px;font-weight:700;letter-spacing:-0.01em;
    display:flex;align-items:center;gap:10px;
    color:var(--text);
  }
  .brand-mark{width:22px;height:22px;flex:none;}
  .navlinks{display:flex;gap:30px;align-items:center;}
  .navlinks a{
    font-size:13.5px;font-weight:500;color:var(--text-dim);
    transition:color .2s;
  }
  .navlinks a:hover{color:var(--lime);}
  .nav-cta{
    font-size:13px;font-weight:700;
    background:var(--lime);color:#0A140D;
    padding:10px 20px;border-radius:100px;
    transition:transform .18s ease, box-shadow .2s;
  }
  .nav-cta:hover{transform:translateY(-1px);box-shadow:0 8px 24px rgba(199,231,90,0.25);}
 
  /* ---------- HERO ---------- */
  .hero{
    padding:76px 0 0;
    overflow:hidden;
    background:
      radial-gradient(700px 420px at 82% 8%, rgba(199,231,90,0.10), transparent 60%),
      radial-gradient(900px 600px at -10% 40%, rgba(60,184,143,0.10), transparent 60%),
      var(--bg);
  }
  .hero-grid{
    display:grid;
    grid-template-columns:1.05fr 0.95fr;
    gap:48px;
    align-items:center;
    padding-bottom:64px;
  }
  .hero .eyebrow{
    margin-bottom:22px;
    background:rgba(199,231,90,0.08);
    border:1px solid rgba(199,231,90,0.22);
    padding:7px 14px 7px 12px;border-radius:100px;width:fit-content;
  }
  .hero h1{
    font-size:clamp(38px,4.8vw,60px);
    line-height:1.06;
    margin-bottom:22px;
  }
  .hero h1 em{
    font-style:italic;color:var(--lime);
  }
  .hero p.lead{
    font-size:17px;
    max-width:46ch;
    color:var(--text-dim);
    margin-bottom:32px;
  }
  .hero-actions{display:flex;gap:14px;flex-wrap:wrap;margin-bottom:0;}
  .btn-primary{
    background:var(--lime);color:#0A140D;
    padding:14px 26px;border-radius:100px;
    font-size:14.5px;font-weight:700;
    transition:transform .18s ease, box-shadow .2s;
    display:inline-flex;align-items:center;gap:8px;
  }
  .btn-primary:hover{transform:translateY(-2px);box-shadow:0 10px 28px rgba(199,231,90,0.22);}
  .btn-ghost{
    padding:14px 24px;border-radius:100px;
    font-size:14.5px;font-weight:600;
    border:1px solid var(--line-soft);
    color:var(--text);
    transition:border-color .2s, background .2s;
  }
  .btn-ghost:hover{border-color:var(--lime);background:rgba(199,231,90,0.06);}
 
  /* floating loop visual + insight card, Zenze-style */
  .hero-visual{position:relative;}
  .loop-wrap{
    position:relative;
    display:flex;align-items:center;justify-content:center;
    background:var(--panel);
    border:1px solid var(--line-soft);
    border-radius:28px;
    padding:36px;
    box-shadow:0 30px 60px -20px rgba(0,0,0,0.55);
  }
  .loop-figure{width:100%;max-width:380px;}
  @keyframes spin-slow{ to{ transform:rotate(360deg);} }
  .loop-ring{
    transform-origin:220px 220px;
    animation:spin-slow 48s linear infinite;
  }
  @media (prefers-reduced-motion:reduce){
    .loop-ring{animation:none;}
  }
 
  .insight-card{
    position:absolute;
    top:-26px; right:-22px;
    width:236px;
    background:rgba(18,35,24,0.92);
    border:1px solid var(--line-soft);
    border-radius:18px;
    padding:18px 18px 16px;
    backdrop-filter:blur(10px);
    box-shadow:0 24px 50px -18px rgba(0,0,0,0.6);
  }
  .insight-top{display:flex;align-items:center;justify-content:space-between;margin-bottom:14px;}
  .insight-top .lbl{display:flex;align-items:center;gap:7px;font-family:var(--mono);font-size:11px;letter-spacing:.06em;color:var(--text-dim);}
  .insight-top .lbl i{width:6px;height:6px;border-radius:50%;background:var(--lime);display:inline-block;box-shadow:0 0 0 4px rgba(199,231,90,0.15);}
  .insight-top .view{font-family:var(--mono);font-size:10px;color:var(--text-faint);}
  .insight-row{display:flex;justify-content:space-between;align-items:center;padding:9px 0;border-top:1px solid var(--line-soft);}
  .insight-row:first-of-type{border-top:none;}
  .insight-row .k{font-size:11.5px;color:var(--text-dim);}
  .insight-row .v{font-family:var(--mono);font-size:12px;color:var(--lime);font-weight:600;}
  .insight-bar{height:3px;border-radius:2px;background:var(--line-soft);margin-top:4px;overflow:hidden;}
  .insight-bar i{display:block;height:100%;background:var(--lime);border-radius:2px;}
 
  /* stat pill row under hero, Zenze-style */
  .hero-stats{
    border-top:1px solid var(--line-soft);
    display:grid;grid-template-columns:repeat(4,1fr);
  }
  .hero-stat{
    padding:26px 6px 26px 0;
    display:flex;align-items:center;gap:12px;
    border-right:1px solid var(--line-soft);
  }
  .hero-stat:last-child{border-right:none;}
  .hero-stat-icon{
    width:38px;height:38px;border-radius:10px;flex:none;
    display:flex;align-items:center;justify-content:center;
    background:rgba(199,231,90,0.09);
    border:1px solid var(--line-soft);
  }
  .hero-stat-num{font-family:var(--mono);font-size:17px;font-weight:700;color:var(--text);}
  .hero-stat-label{font-size:11.5px;color:var(--text-faint);margin-top:2px;}
 
  /* ---------- SECTION HEADS ---------- */
  .section-head{
    max-width:640px;margin-bottom:52px;
  }
  .section-head .eyebrow{margin-bottom:16px;}
  .section-head h2{font-size:clamp(28px,3.4vw,42px);line-height:1.1;color:var(--text);}
  .section-head p{color:var(--text-dim);font-size:16px;margin-top:16px;max-width:56ch;}
 
  .band{padding:100px 0;}
  .band-line{border-top:1px solid var(--line-soft);}
  .band-alt{background:var(--bg-soft);}
 
  /* ---------- PROBLEM / STATS ---------- */
  .stat-row{
    display:grid;grid-template-columns:repeat(4,1fr);
    gap:1px;background:var(--line-soft);
    border:1px solid var(--line-soft);
    border-radius:16px;overflow:hidden;
    margin-bottom:72px;
  }
  .stat-cell{background:var(--panel);padding:26px 24px;}
  .stat-num{
    font-family:var(--mono);font-size:clamp(24px,2.6vw,32px);
    color:var(--lime);font-weight:700;
  }
  .stat-label{font-size:13px;color:var(--text-faint);margin-top:8px;line-height:1.4;}
 
  /* harms grid */
  .harm-grid{
    display:grid;grid-template-columns:repeat(2,1fr);
    gap:1px;background:var(--line-soft);
    border:1px solid var(--line-soft);
    border-radius:16px;overflow:hidden;
  }
  .harm-card{
    background:var(--panel);
    padding:34px;
    transition:background .2s;
  }
  .harm-card:hover{background:var(--panel-2);}
  .harm-top{display:flex;align-items:center;justify-content:space-between;margin-bottom:18px;}
  .harm-icon-wrap{width:40px;height:40px;border-radius:10px;background:rgba(206,122,86,0.12);display:flex;align-items:center;justify-content:center;}
  .harm-icon{width:20px;height:20px;flex:none;}
  .harm-card h3{font-size:19px;margin-bottom:10px;}
  .harm-card p{color:var(--text-dim);font-size:14px;margin-bottom:16px;}
  .harm-fix{
    border-top:1px solid var(--line-soft);
    padding-top:14px;
    display:flex;gap:10px;
    font-size:13px;
  }
  .harm-fix b{
    font-family:var(--mono);font-size:10.5px;letter-spacing:.08em;text-transform:uppercase;
    color:var(--lime);flex:none;
  }
  .harm-fix span{color:var(--text-dim);}
 
  /* ---------- CHARTS BAND ---------- */
  .chart-grid{
    display:grid;grid-template-columns:1.3fr 1fr;gap:1px;
    background:var(--line-soft);border:1px solid var(--line-soft);
    margin-bottom:1px;border-radius:16px;overflow:hidden;
  }
  .chart-card{background:var(--panel);padding:32px 32px 24px;}
  .chart-card h3{font-size:16.5px;margin-bottom:4px;color:var(--text);}
  .chart-note{font-size:12px;color:var(--text-faint);margin-bottom:22px;}
  .chart-legend{display:flex;gap:16px;flex-wrap:wrap;margin-top:16px;}
  .legend-item{display:flex;align-items:center;gap:6px;font-family:var(--mono);font-size:10.5px;color:var(--text-dim);}
  .legend-item i{width:9px;height:9px;border-radius:2px;display:inline-block;}
  .axis-label{font-family:var(--mono);font-size:10px;fill:var(--text-faint);}
  .bar-label{font-family:var(--mono);font-size:10px;fill:var(--text-dim);}
 
  .chart-full{background:var(--panel);padding:32px;grid-column:1 / -1;}
 
  /* ---------- SOLUTIONS ---------- */
  .solutions-grid{
    display:grid;grid-template-columns:repeat(3,1fr);gap:22px;
  }
  .solution-card{
    border:1px solid var(--line-soft);
    border-radius:16px;
    padding:30px 26px;
    background:var(--panel);
    transition:border-color .2s, transform .2s, background .2s;
  }
  .solution-card:hover{transform:translateY(-4px);background:var(--panel-2);}
  .solution-icon{
    width:44px;height:44px;border-radius:12px;
    display:flex;align-items:center;justify-content:center;
    margin-bottom:20px;
  }
  .solution-num{font-family:var(--mono);font-size:11px;color:var(--text-faint);margin-bottom:8px;letter-spacing:.04em;}
  .solution-card h3{font-size:21px;margin-bottom:10px;}
  .solution-card p{color:var(--text-dim);font-size:14px;margin-bottom:18px;}
  .solution-card ul{display:flex;flex-direction:column;gap:8px;}
  .solution-card li{
    font-size:13px;padding-left:16px;position:relative;color:var(--text-dim);
  }
  .solution-card li::before{
    content:"";position:absolute;left:0;top:7px;width:5px;height:5px;border-radius:50%;
  }
  .solution-card.reduce .solution-icon{background:rgba(199,231,90,0.12);}
  .solution-card.reduce li::before{background:var(--organic-mat);}
  .solution-card.reuse .solution-icon{background:rgba(221,168,71,0.12);}
  .solution-card.reuse li::before{background:var(--paper-mat);}
  .solution-card.recycle .solution-icon{background:rgba(60,184,143,0.12);}
  .solution-card.recycle li::before{background:var(--glass-mat);}
 
  /* ---------- SORTING GUIDE ---------- */
  .sort-grid{display:grid;grid-template-columns:repeat(5,1fr);gap:1px;background:var(--line-soft);border:1px solid var(--line-soft);border-radius:16px;overflow:hidden;}
  .sort-card{background:var(--panel);padding:24px 20px;min-height:230px;display:flex;flex-direction:column;}
  .sort-swatch{width:100%;height:5px;border-radius:3px;margin-bottom:20px;}
  .sort-card h4{font-family:var(--mono);font-size:11.5px;text-transform:uppercase;letter-spacing:.08em;margin-bottom:14px;color:var(--text);}
  .sort-yes,.sort-no{font-size:12px;margin-bottom:6px;}
  .sort-yes{color:var(--text-dim);}
  .sort-no{color:var(--text-faint);text-decoration:line-through;text-decoration-color:var(--danger);}
  .sort-list-title{font-family:var(--mono);font-size:9.5px;letter-spacing:.06em;text-transform:uppercase;color:var(--text-faint);margin:12px 0 4px;}
 
  /* ---------- PROCESS STEPS ---------- */
  .process-list{border-top:1px solid var(--line-soft);}
  .process-row{
    display:grid;grid-template-columns:80px 220px 1fr;
    gap:24px;align-items:start;
    padding:28px 0;
    border-bottom:1px solid var(--line-soft);
  }
  .process-row .pnum{font-family:var(--mono);font-size:13px;color:var(--lime);padding-top:4px;}
  .process-row h3{font-size:19px;}
  .process-row p{color:var(--text-dim);font-size:14px;max-width:60ch;}
 
  /* ---------- CALCULATOR (dashboard-style) ---------- */
  .calc-panel{
    background:var(--panel);
    border:1px solid var(--line-soft);
    border-radius:20px;
    color:var(--text);
    padding:44px;
    display:grid;grid-template-columns:1fr 1fr;gap:44px;
    box-shadow:0 30px 60px -30px rgba(0,0,0,0.6);
  }
  .calc-inputs h3{font-size:19px;margin-bottom:6px;}
  .calc-inputs > p{color:var(--text-faint);font-size:13px;margin-bottom:26px;}
  .calc-field{margin-bottom:20px;}
  .calc-field-top{display:flex;justify-content:space-between;font-size:12.5px;margin-bottom:8px;}
  .calc-field-top span:first-child{display:flex;align-items:center;gap:8px;color:var(--text-dim);}
  .calc-field-top i{width:8px;height:8px;border-radius:50%;display:inline-block;}
  .calc-field-top b{font-family:var(--mono);color:var(--lime);}
  input[type=range]{
    -webkit-appearance:none;width:100%;height:3px;background:var(--line-soft);border-radius:2px;
  }
  input[type=range]::-webkit-slider-thumb{
    -webkit-appearance:none;width:16px;height:16px;border-radius:50%;
    background:var(--lime);cursor:pointer;border:2px solid var(--bg);
  }
  input[type=range]::-moz-range-thumb{
    width:16px;height:16px;border-radius:50%;background:var(--lime);cursor:pointer;border:2px solid var(--bg);
  }
  .calc-results{
    display:flex;flex-direction:column;justify-content:center;
    border-left:1px solid var(--line-soft);padding-left:44px;
  }
  .calc-result-num{font-family:var(--mono);font-size:40px;color:var(--lime);font-weight:700;line-height:1;}
  .calc-result-label{font-size:12.5px;color:var(--text-faint);margin-top:8px;margin-bottom:26px;}
  .calc-note{font-size:11px;color:var(--text-faint);border-top:1px solid var(--line-soft);padding-top:16px;}
 
  /* ---------- CTA ---------- */
  .cta-band{
    background:
      radial-gradient(600px 320px at 50% 0%, rgba(199,231,90,0.10), transparent 65%),
      var(--bg-soft);
    padding:92px 0;
    text-align:center;
    border-top:1px solid var(--line-soft);
    border-bottom:1px solid var(--line-soft);
  }
  .cta-band h2{font-size:clamp(28px,3.8vw,44px);margin-bottom:18px;}
  .cta-band p{color:var(--text-dim);max-width:52ch;margin:0 auto 32px;font-size:16px;}
  .cta-band-actions{display:flex;gap:14px;justify-content:center;flex-wrap:wrap;}
 
  /* ---------- FOOTER ---------- */
  footer{background:var(--bg);color:var(--text-faint);padding:52px 0 30px;}
  .footer-top{display:flex;justify-content:space-between;align-items:flex-start;flex-wrap:wrap;gap:32px;margin-bottom:40px;}
  .footer-brand{font-family:var(--display);font-size:18px;color:var(--text);}
  .footer-cols{display:flex;gap:60px;flex-wrap:wrap;}
  .footer-col h5{font-family:var(--mono);font-size:10.5px;letter-spacing:.08em;text-transform:uppercase;color:var(--text-dim);margin-bottom:14px;}
  .footer-col ul{display:flex;flex-direction:column;gap:9px;}
  .footer-col a{font-size:13px;transition:color .2s;color:var(--text-faint);}
  .footer-col a:hover{color:var(--lime);}
  .footer-bottom{
    border-top:1px solid var(--line-soft);padding-top:22px;
    display:flex;justify-content:space-between;font-size:12px;flex-wrap:wrap;gap:10px;
  }
 
  /* toast for demo actions (no navigation, no external calls) */
  .toast{
    position:fixed;left:50%;bottom:28px;transform:translate(-50%,20px);
    background:var(--panel);color:var(--text);
    border:1px solid var(--line-soft);
    padding:13px 22px;border-radius:100px;
    font-size:13px;font-family:var(--body);
    opacity:0;pointer-events:none;
    transition:opacity .25s ease, transform .25s ease;
    z-index:200;
  }
  .toast.show{opacity:1;transform:translate(-50%,0);}
 
  /* ---------- RESPONSIVE ---------- */
  @media (max-width:960px){
    .hero-grid{grid-template-columns:1fr;padding-bottom:0;}
    .hero-visual{order:-1;max-width:340px;margin:0 auto 40px;}
    .insight-card{position:static;width:auto;margin-top:16px;}
    .hero-stats{grid-template-columns:repeat(2,1fr);}
    .hero-stat:nth-child(2){border-right:none;}
    .stat-row{grid-template-columns:repeat(2,1fr);}
    .harm-grid{grid-template-columns:1fr;}
    .chart-grid{grid-template-columns:1fr;}
    .solutions-grid{grid-template-columns:1fr;}
    .sort-grid{grid-template-columns:repeat(2,1fr);}
    .process-row{grid-template-columns:50px 1fr;}
    .process-row > div:nth-child(2){grid-column:2;}
    .calc-panel{grid-template-columns:1fr;}
    .calc-results{border-left:none;border-top:1px solid var(--line-soft);padding-left:0;padding-top:28px;}
    .navlinks{display:none;}
  }
  @media (max-width:600px){
    .wrap{padding:0 20px;}
    .stat-row{grid-template-columns:1fr 1fr;}
    .sort-grid{grid-template-columns:1fr 1fr;}
    .hero-stats{grid-template-columns:1fr 1fr;}
    .footer-top{flex-direction:column;}
  }
</style>
</head>
<body>
 
<header>
  <nav class="wrap">
    <a href="#top" class="brand" aria-label="RE:LOOP home">
      <svg class="brand-mark" viewBox="0 0 24 24" fill="none">
        <path d="M12 2C6.5 2 2 6.5 2 12s4.5 10 10 10 10-4.5 10-10" stroke="#C7E75A" stroke-width="2.4" stroke-linecap="round"/>
        <path d="M19 5l3-1-1 3.2" stroke="#C7E75A" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
      </svg>
      RE:LOOP
    </a>
    <div class="navlinks">
      <a href="#problem">The problem</a>
      <a href="#solutions">Solutions</a>
      <a href="#sorting">Sorting guide</a>
      <a href="#process">Process</a>
      <a href="#calculator">Calculator</a>
    </div>
    <button class="nav-cta" id="navCta" type="button">Start sorting</button>
  </nav>
</header>
 
<main id="top">
 
  <!-- ============ HERO ============ -->
  <section class="hero">
    <div class="wrap">
      <div class="hero-grid">
        <div>
          <div class="eyebrow"><span class="dot"></span>CIRCULAR ECONOMY, EXPLAINED SIMPLY</div>
          <h1>Waste isn't the end<br>of the story — <em>it's the<br>middle of one.</em></h1>
          <p class="lead">RE:LOOP is a practical guide to cutting waste at the source, reusing what already exists, and recycling what's left the right way — built around the five material streams that keep a circular economy moving.</p>
          <div class="hero-actions">
            <button class="btn-primary" id="heroPrimary" type="button">
              See the sorting guide
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none"><path d="M5 12h14M13 6l6 6-6 6" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"/></svg>
            </button>
            <a href="#problem" class="btn-ghost">Why it matters</a>
          </div>
        </div>
 
        <div class="hero-visual">
          <div class="loop-wrap">
            <svg class="loop-figure" viewBox="0 0 440 440">
              <g class="loop-ring">
                <circle cx="220" cy="220" r="176" fill="none" stroke="var(--organic-mat)" stroke-width="14" stroke-dasharray="230 400" stroke-linecap="round" transform="rotate(-90 220 220)"/>
                <circle cx="220" cy="220" r="176" fill="none" stroke="var(--paper-mat)" stroke-width="14" stroke-dasharray="150 460" stroke-dashoffset="-238" stroke-linecap="round" transform="rotate(-90 220 220)"/>
                <circle cx="220" cy="220" r="176" fill="none" stroke="var(--glass-mat)" stroke-width="14" stroke-dasharray="150 460" stroke-dashoffset="-398" stroke-linecap="round" transform="rotate(-90 220 220)"/>
              </g>
              <circle cx="220" cy="220" r="150" fill="var(--panel-2)" stroke="var(--line-soft)" stroke-width="1"/>
              <text x="220" y="205" text-anchor="middle" font-family="Iowan Old Style, Georgia, serif" font-size="16" fill="var(--text)">Reduce → Reuse</text>
              <text x="220" y="227" text-anchor="middle" font-family="Iowan Old Style, Georgia, serif" font-size="16" fill="var(--text)">→ Recycle → Regenerate</text>
              <text x="220" y="260" text-anchor="middle" font-family="var(--mono)" font-size="10.5" fill="var(--text-faint)" letter-spacing="1.5">THE CIRCULAR LOOP</text>
            </svg>
          </div>
 
          <div class="insight-card">
            <div class="insight-top">
              <span class="lbl"><i></i>LIVE LOOP STATUS</span>
              <span class="view">5/5</span>
            </div>
            <div class="insight-row">
              <div style="width:100%">
                <div style="display:flex;justify-content:space-between;">
                  <span class="k">Diversion rate</span><span class="v">68%</span>
                </div>
                <div class="insight-bar"><i style="width:68%;"></i></div>
              </div>
            </div>
            <div class="insight-row">
              <span class="k">Contamination</span><span class="v" style="color:var(--danger)">9%</span>
            </div>
            <div class="insight-row">
              <span class="k">Streams active</span><span class="v">Organic · Paper · +3</span>
            </div>
          </div>
        </div>
      </div>
 
      <div class="hero-stats">
        <div class="hero-stat">
          <div class="hero-stat-icon">
            <svg width="17" height="17" viewBox="0 0 24 24" fill="none"><path d="M12 2C6.5 2 2 6.5 2 12s4.5 10 10 10 10-4.5 10-10" stroke="var(--lime)" stroke-width="2" stroke-linecap="round"/></svg>
          </div>
          <div><div class="hero-stat-num">5</div><div class="hero-stat-label">Material streams</div></div>
        </div>
        <div class="hero-stat">
          <div class="hero-stat-icon">
            <svg width="17" height="17" viewBox="0 0 24 24" fill="none"><path d="M3 20h18M5 20V9l7-5 7 5v11" stroke="var(--lime)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
          </div>
          <div><div class="hero-stat-num">68%</div><div class="hero-stat-label">Paper recovery rate</div></div>
        </div>
        <div class="hero-stat">
          <div class="hero-stat-icon">
            <svg width="17" height="17" viewBox="0 0 24 24" fill="none"><path d="M2 15c2 1.5 4 1.5 6 0s4-1.5 6 0 4 1.5 6 0" stroke="var(--lime)" stroke-width="2" stroke-linecap="round"/></svg>
          </div>
          <div><div class="hero-stat-num">2.1B t</div><div class="hero-stat-label">Waste generated yearly</div></div>
        </div>
        <div class="hero-stat">
          <div class="hero-stat-icon">
            <svg width="17" height="17" viewBox="0 0 24 24" fill="none"><circle cx="12" cy="12" r="9" stroke="var(--lime)" stroke-width="2"/></svg>
          </div>
          <div><div class="hero-stat-num">Illustrative</div><div class="hero-stat-label">Figures, not measurements</div></div>
        </div>
      </div>
    </div>
  </section>
 
  <!-- ============ PROBLEM ============ -->
  <section id="problem" class="band band-line">
    <div class="wrap">
      <div class="section-head">
        <div class="eyebrow" style="background:none;border:none;padding:0;width:auto;"><span class="dot"></span>THE PROBLEM</div>
        <h2>Every stream we don't close costs something twice.</h2>
        <p>Once material is dumped instead of looped back into use, we pay for it once as pollution and again as the fresh resources needed to replace it. Figures below are broad global estimates, meant to illustrate scale rather than serve as precise statistics.</p>
      </div>
 
      <div class="stat-row">
        <div class="stat-cell">
          <div class="stat-num">2.1B t</div>
          <div class="stat-label">Municipal solid waste generated worldwide each year, roughly.</div>
        </div>
        <div class="stat-cell">
          <div class="stat-num">~33%</div>
          <div class="stat-label">Share of that waste that is not managed in an environmentally safe way.</div>
        </div>
        <div class="stat-cell">
          <div class="stat-num">~8%</div>
          <div class="stat-label">Approximate share of global greenhouse-gas emissions linked to waste and material handling.</div>
        </div>
        <div class="stat-cell">
          <div class="stat-num">3.4B t</div>
          <div class="stat-label">Projected annual waste by 2050 if current habits continue.</div>
        </div>
      </div>
 
      <div class="harm-grid">
        <div class="harm-card">
          <div class="harm-top">
            <h3>Landfill overflow</h3>
            <div class="harm-icon-wrap"><svg class="harm-icon" viewBox="0 0 24 24" fill="none"><path d="M3 20h18M5 20V9l7-5 7 5v11M9 20v-6h6v6" stroke="var(--danger)" stroke-width="1.6" stroke-linejoin="round"/></svg></div>
          </div>
          <p>Landfills release methane as organic waste decays, contaminate soil and groundwater with leachate, and take up land that could serve communities or ecosystems instead.</p>
          <div class="harm-fix"><b>Fix</b><span>Diverting organics to compost and cutting single-use packaging reduces what ever needs burying.</span></div>
        </div>
 
        <div class="harm-card">
          <div class="harm-top">
            <h3>Plastic in oceans &amp; wildlife</h3>
            <div class="harm-icon-wrap"><svg class="harm-icon" viewBox="0 0 24 24" fill="none"><path d="M2 15c2 1.5 4 1.5 6 0s4-1.5 6 0 4 1.5 6 0M2 19c2 1.5 4 1.5 6 0s4-1.5 6 0 4 1.5 6 0M7 11a4 4 0 118 0c0 2-2 3-4 6-2-3-4-4-4-6z" stroke="var(--danger)" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
          </div>
          <p>Uncollected plastic breaks down into microplastics that enter waterways, harm marine life, and are now found in soil, drinking water, and the food chain.</p>
          <div class="harm-fix"><b>Fix</b><span>Rinsed, sorted plastic recycling plus refill and reusable-packaging systems keep it out of waterways.</span></div>
        </div>
 
        <div class="harm-card">
          <div class="harm-top">
            <h3>Greenhouse-gas emissions</h3>
            <div class="harm-icon-wrap"><svg class="harm-icon" viewBox="0 0 24 24" fill="none"><path d="M6 19c-2 0-3.5-1.5-3.5-3.5S4 12 6 12c.3-2.8 2.7-5 5.5-5 2.5 0 4.6 1.6 5.3 3.9 2 .1 3.7 1.7 3.7 3.8 0 2.1-1.7 3.8-3.8 3.8H6z" stroke="var(--danger)" stroke-width="1.6" stroke-linejoin="round"/></svg></div>
          </div>
          <p>Extracting and manufacturing new materials is far more carbon-intensive than reprocessing existing ones — every ton sent to landfill is a ton of avoidable extraction upstream.</p>
          <div class="harm-fix"><b>Fix</b><span>Recycled aluminum, steel, and glass need a fraction of the energy of virgin production.</span></div>
        </div>
 
        <div class="harm-card">
          <div class="harm-top">
            <h3>Resource depletion</h3>
            <div class="harm-icon-wrap"><svg class="harm-icon" viewBox="0 0 24 24" fill="none"><path d="M12 2l3 7h7l-5.5 4.5L18.5 21 12 16.5 5.5 21l2-7.5L2 9h7z" stroke="var(--danger)" stroke-width="1.6" stroke-linejoin="round"/></svg></div>
          </div>
          <p>Timber, ore, and freshwater used to make disposable goods are finite. Linear "take–make–dispose" habits draw down reserves faster than ecosystems can replenish them.</p>
          <div class="harm-fix"><b>Fix</b><span>A circular loop keeps materials in use for multiple lifecycles instead of one.</span></div>
        </div>
      </div>
    </div>
  </section>
 
  <!-- ============ CHARTS ============ -->
  <section class="band band-line band-alt">
    <div class="wrap">
      <div class="section-head">
        <div class="eyebrow" style="background:none;border:none;padding:0;width:auto;color:var(--glass-mat);"><span class="dot" style="background:var(--glass-mat)"></span>THE DATA</div>
        <h2>What's growing, and what's actually getting looped back.</h2>
        <p>A closer look at how waste volumes are trending, which materials get recycled most, and what typically ends up in landfill. Again, illustrative global-scale figures.</p>
      </div>
 
      <div class="chart-grid">
        <!-- LINE CHART: waste growth -->
        <div class="chart-card">
          <h3>Global waste generation, 1990 → 2050 (projected)</h3>
          <div class="chart-note">Million tonnes per year, illustrative trend</div>
          <svg viewBox="0 0 560 260" width="100%">
            <g stroke="var(--line-soft)" stroke-width="1">
              <line x1="50" y1="20" x2="50" y2="210"/>
              <line x1="50" y1="210" x2="540" y2="210"/>
              <line x1="50" y1="160" x2="540" y2="160" stroke-dasharray="2 4"/>
              <line x1="50" y1="110" x2="540" y2="110" stroke-dasharray="2 4"/>
              <line x1="50" y1="60" x2="540" y2="60" stroke-dasharray="2 4"/>
            </g>
            <text x="42" y="214" text-anchor="end" class="axis-label">0</text>
            <text x="42" y="164" text-anchor="end" class="axis-label">1.0B</text>
            <text x="42" y="114" text-anchor="end" class="axis-label">2.5B</text>
            <text x="42" y="64" text-anchor="end" class="axis-label">3.4B</text>
 
            <path d="M50,196 C150,190 220,178 290,150 C360,122 420,98 480,72 L480,72" fill="none" stroke="var(--metal-mat)" stroke-width="2" stroke-dasharray="5 5" />
            <path d="M50,196 C150,190 220,178 290,150 C360,122 420,98 480,72" fill="none" stroke="var(--glass-mat)" stroke-width="2.6" stroke-linecap="round"/>
            <circle cx="290" cy="150" r="4.5" fill="var(--glass-mat)"/>
            <circle cx="480" cy="72" r="4.5" fill="var(--metal-mat)"/>
            <text x="290" y="140" text-anchor="middle" class="axis-label" fill="var(--glass-mat)">2020</text>
            <text x="480" y="62" text-anchor="middle" class="axis-label" fill="var(--metal-mat)">2050 (est.)</text>
            <text x="50" y="228" class="axis-label">1990</text>
            <text x="500" y="228" class="axis-label">2050</text>
          </svg>
          <div class="chart-legend">
            <span class="legend-item"><i style="background:var(--glass-mat)"></i>Historical trend</span>
            <span class="legend-item"><i style="background:var(--metal-mat);border-radius:50%;"></i>Projection</span>
          </div>
        </div>
 
        <!-- BAR CHART: recycling rate by material -->
        <div class="chart-card">
          <h3>Recycling rate by material</h3>
          <div class="chart-note">Approximate share reprocessed vs. landfilled</div>
          <svg viewBox="0 0 300 260" width="100%" id="barChart">
            <g font-family="var(--mono)">
              <rect x="20" y="76" width="34" height="134" fill="var(--paper-mat)" rx="3"/>
              <text x="37" y="68" text-anchor="middle" class="bar-label">68%</text>
              <text x="37" y="224" text-anchor="middle" class="bar-label">Paper</text>
              <rect x="76" y="90" width="34" height="120" fill="var(--metal-mat)" rx="3"/>
              <text x="93" y="82" text-anchor="middle" class="bar-label">60%</text>
              <text x="93" y="224" text-anchor="middle" class="bar-label">Metal</text>
              <rect x="132" y="119" width="34" height="91" fill="var(--glass-mat)" rx="3"/>
              <text x="149" y="111" text-anchor="middle" class="bar-label">45%</text>
              <text x="149" y="224" text-anchor="middle" class="bar-label">Glass</text>
              <rect x="188" y="160" width="34" height="50" fill="var(--organic-mat)" rx="3"/>
              <text x="205" y="152" text-anchor="middle" class="bar-label">25%</text>
              <text x="205" y="224" text-anchor="middle" class="bar-label">Organic</text>
              <rect x="244" y="192" width="34" height="18" fill="var(--plastic-mat)" rx="3"/>
              <text x="261" y="184" text-anchor="middle" class="bar-label">9%</text>
              <text x="261" y="224" text-anchor="middle" class="bar-label">Plastic</text>
            </g>
            <line x1="10" y1="210" x2="290" y2="210" stroke="var(--line-soft)"/>
          </svg>
        </div>
 
        <!-- FULL WIDTH: landfill composition donut -->
        <div class="chart-full">
          <h3>What typically ends up in landfill</h3>
          <div class="chart-note" style="margin-bottom:6px;">Illustrative composition breakdown by material share</div>
          <div style="display:flex;align-items:center;gap:48px;flex-wrap:wrap;">
            <svg width="220" height="220" viewBox="0 0 220 220">
              <g transform="rotate(-90 110 110)">
                <circle cx="110" cy="110" r="80" fill="none" stroke="var(--line-soft)" stroke-width="34"/>
                <circle cx="110" cy="110" r="80" fill="none" stroke="var(--organic-mat)" stroke-width="34" stroke-dasharray="120.6 382" stroke-dashoffset="0"/>
                <circle cx="110" cy="110" r="80" fill="none" stroke="var(--plastic-mat)" stroke-width="34" stroke-dasharray="90.5 412" stroke-dashoffset="-120.6"/>
                <circle cx="110" cy="110" r="80" fill="none" stroke="var(--paper-mat)" stroke-width="34" stroke-dasharray="60.3 442" stroke-dashoffset="-211.1"/>
                <circle cx="110" cy="110" r="80" fill="none" stroke="var(--metal-mat)" stroke-width="34" stroke-dasharray="45.2 457" stroke-dashoffset="-271.4"/>
                <circle cx="110" cy="110" r="80" fill="none" stroke="var(--glass-mat)" stroke-width="34" stroke-dasharray="25.1 477" stroke-dashoffset="-316.6"/>
                <circle cx="110" cy="110" r="80" fill="none" stroke="var(--danger)" stroke-width="34" stroke-dasharray="160.8 342" stroke-dashoffset="-341.7"/>
              </g>
              <text x="110" y="105" text-anchor="middle" font-family="var(--mono)" font-size="12" fill="var(--text-dim)">LANDFILL</text>
              <text x="110" y="122" text-anchor="middle" font-family="var(--mono)" font-size="12" fill="var(--text-dim)">MIX</text>
            </svg>
            <div class="chart-legend" style="flex-direction:column;gap:12px;">
              <span class="legend-item" style="font-size:12px;"><i style="background:var(--organic-mat)"></i>Organic waste — 24%</span>
              <span class="legend-item" style="font-size:12px;"><i style="background:var(--plastic-mat)"></i>Plastic — 18%</span>
              <span class="legend-item" style="font-size:12px;"><i style="background:var(--paper-mat)"></i>Paper &amp; cardboard — 12%</span>
              <span class="legend-item" style="font-size:12px;"><i style="background:var(--metal-mat)"></i>Metal — 9%</span>
              <span class="legend-item" style="font-size:12px;"><i style="background:var(--glass-mat)"></i>Glass — 5%</span>
              <span class="legend-item" style="font-size:12px;"><i style="background:var(--danger)"></i>Other / mixed — 32%</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
 
  <!-- ============ SOLUTIONS ============ -->
  <section id="solutions" class="band">
    <div class="wrap">
      <div class="section-head">
        <div class="eyebrow" style="background:none;border:none;padding:0;width:auto;"><span class="dot"></span>THE RESPONSE</div>
        <h2>Three moves, in order of impact.</h2>
        <p>Recycling gets the most attention, but it's the last resort in the hierarchy — reducing and reusing prevent waste before it exists at all.</p>
      </div>
 
      <div class="solutions-grid">
        <div class="solution-card reduce">
          <div class="solution-icon"><svg width="20" height="20" viewBox="0 0 24 24" fill="none"><path d="M5 12h14" stroke="var(--organic-mat)" stroke-width="2.4" stroke-linecap="round"/></svg></div>
          <div class="solution-num">01 · HIGHEST IMPACT</div>
          <h3>Reduce</h3>
          <p>The waste that's never created never needs managing. Cutting consumption at the source is the single most effective lever.</p>
          <ul>
            <li>Buy only what you'll actually use, and buy less packaging overall</li>
            <li>Choose durable goods over disposable versions</li>
            <li>Say no to single-use bags, cutlery, and bottles</li>
          </ul>
        </div>
        <div class="solution-card reuse">
          <div class="solution-icon"><svg width="20" height="20" viewBox="0 0 24 24" fill="none"><path d="M4 12a8 8 0 0113.7-5.7L20 8M20 12a8 8 0 01-13.7 5.7L4 16" stroke="var(--paper-mat)" stroke-width="2" stroke-linecap="round"/></svg></div>
          <div class="solution-num">02 · MEDIUM IMPACT</div>
          <h3>Reuse</h3>
          <p>Getting more life out of an object avoids the energy and material cost of making a replacement.</p>
          <ul>
            <li>Repair before replacing — clothes, electronics, furniture</li>
            <li>Donate or sell what you no longer need</li>
            <li>Switch to refillable containers and reusable bags</li>
          </ul>
        </div>
        <div class="solution-card recycle">
          <div class="solution-icon"><svg width="20" height="20" viewBox="0 0 24 24" fill="none"><path d="M12 2C6.5 2 2 6.5 2 12s4.5 10 10 10 10-4.5 10-10" stroke="var(--glass-mat)" stroke-width="2" stroke-linecap="round"/></svg></div>
          <div class="solution-num">03 · LAST RESORT</div>
          <h3>Recycle</h3>
          <p>For what's left, sorting it correctly determines whether it actually gets reprocessed or contaminates a whole batch.</p>
          <ul>
            <li>Rinse containers before placing them in the bin</li>
            <li>Keep material streams separate — no mixed bags</li>
            <li>Check local rules; accepted items vary by facility</li>
          </ul>
        </div>
      </div>
    </div>
  </section>
 
  <!-- ============ SORTING GUIDE ============ -->
  <section id="sorting" class="band band-line band-alt">
    <div class="wrap">
      <div class="section-head">
        <div class="eyebrow" style="background:none;border:none;padding:0;width:auto;color:var(--paper-mat);"><span class="dot" style="background:var(--paper-mat)"></span>SORTING GUIDE</div>
        <h2>Five streams. Know where each one goes.</h2>
        <p>Most contamination — the single biggest reason recyclables get landfilled anyway — comes from mixing streams. Here's the quick reference.</p>
      </div>
 
      <div class="sort-grid">
        <div class="sort-card">
          <div class="sort-swatch" style="background:var(--organic-mat)"></div>
          <h4>Organic</h4>
          <div class="sort-list-title">Compost</div>
          <div class="sort-yes">✓ Fruit &amp; veg scraps</div>
          <div class="sort-yes">✓ Coffee grounds</div>
          <div class="sort-yes">✓ Yard trimmings</div>
          <div class="sort-list-title">Keep out</div>
          <div class="sort-no">✗ Meat &amp; dairy (unless facility accepts)</div>
        </div>
        <div class="sort-card">
          <div class="sort-swatch" style="background:var(--paper-mat)"></div>
          <h4>Paper</h4>
          <div class="sort-list-title">Recycle</div>
          <div class="sort-yes">✓ Cardboard, flattened</div>
          <div class="sort-yes">✓ Newspaper, office paper</div>
          <div class="sort-list-title">Keep out</div>
          <div class="sort-no">✗ Greasy pizza boxes</div>
          <div class="sort-no">✗ Laminated paper</div>
        </div>
        <div class="sort-card">
          <div class="sort-swatch" style="background:var(--plastic-mat)"></div>
          <h4>Plastic</h4>
          <div class="sort-list-title">Recycle</div>
          <div class="sort-yes">✓ Rinsed bottles &amp; jugs</div>
          <div class="sort-yes">✓ Rigid tubs (check code)</div>
          <div class="sort-list-title">Keep out</div>
          <div class="sort-no">✗ Plastic bags &amp; film</div>
          <div class="sort-no">✗ Styrofoam</div>
        </div>
        <div class="sort-card">
          <div class="sort-swatch" style="background:var(--glass-mat)"></div>
          <h4>Glass</h4>
          <div class="sort-list-title">Recycle</div>
          <div class="sort-yes">✓ Bottles &amp; jars, rinsed</div>
          <div class="sort-list-title">Keep out</div>
          <div class="sort-no">✗ Window glass</div>
          <div class="sort-no">✗ Drinking glasses, ceramics</div>
        </div>
        <div class="sort-card">
          <div class="sort-swatch" style="background:var(--metal-mat)"></div>
          <h4>Metal</h4>
          <div class="sort-list-title">Recycle</div>
          <div class="sort-yes">✓ Aluminum cans</div>
          <div class="sort-yes">✓ Steel &amp; tin cans</div>
          <div class="sort-list-title">Keep out</div>
          <div class="sort-no">✗ Aerosol cans (unless empty)</div>
          <div class="sort-no">✗ Batteries — separate drop-off</div>
        </div>
      </div>
    </div>
  </section>
 
  <!-- ============ PROCESS ============ -->
  <section id="process" class="band">
    <div class="wrap">
      <div class="section-head">
        <div class="eyebrow" style="background:none;border:none;padding:0;width:auto;color:var(--metal-mat);"><span class="dot" style="background:var(--metal-mat)"></span>HOW IT WORKS</div>
        <h2>What happens after the bin, in order.</h2>
        <p>Recycling is a five-stage journey, and each stage depends on the one before it going right.</p>
      </div>
 
      <div class="process-list">
        <div class="process-row">
          <div class="pnum">01</div>
          <h3>Collection</h3>
          <p>Trucks gather sorted material from curbside bins, drop-off centers, or commercial haulers on a set schedule.</p>
        </div>
        <div class="process-row">
          <div class="pnum">02</div>
          <h3>Sorting</h3>
          <p>At a materials recovery facility, conveyor belts, magnets, and optical scanners separate paper, plastic, glass, and metal — this is where contamination gets caught, or missed.</p>
        </div>
        <div class="process-row">
          <div class="pnum">03</div>
          <h3>Processing</h3>
          <p>Each material stream is cleaned, shredded or crushed, and baled into raw feedstock ready for a manufacturer.</p>
        </div>
        <div class="process-row">
          <div class="pnum">04</div>
          <h3>Manufacturing</h3>
          <p>Processed material is melted, pulped, or re-formed into new products — often using far less energy than starting from virgin resources.</p>
        </div>
        <div class="process-row">
          <div class="pnum">05</div>
          <h3>Back to market</h3>
          <p>New products made from recycled content return to shelves, closing the loop until the next cycle begins.</p>
        </div>
      </div>
    </div>
  </section>
 
  <!-- ============ CALCULATOR ============ -->
  <section id="calculator" class="band band-line band-alt">
    <div class="wrap">
      <div class="section-head">
        <div class="eyebrow" style="background:none;border:none;padding:0;width:auto;color:var(--plastic-mat);"><span class="dot" style="background:var(--plastic-mat)"></span>YOUR IMPACT</div>
        <h2>Estimate what your weekly habits save.</h2>
        <p>Move the sliders to match a typical week. Figures use commonly cited per-item averages and are meant as a rough estimate, not a precise measurement.</p>
      </div>
 
      <div class="calc-panel">
        <div class="calc-inputs">
          <h3>Weekly recycling</h3>
          <p>Adjust each stream to see the combined effect.</p>
 
          <div class="calc-field">
            <div class="calc-field-top">
              <span><i style="background:var(--plastic-mat)"></i>Plastic bottles</span>
              <b id="valBottles">10</b>
            </div>
            <input type="range" min="0" max="40" value="10" id="rangeBottles">
          </div>
          <div class="calc-field">
            <div class="calc-field-top">
              <span><i style="background:var(--metal-mat)"></i>Aluminum cans</span>
              <b id="valCans">8</b>
            </div>
            <input type="range" min="0" max="40" value="8" id="rangeCans">
          </div>
          <div class="calc-field">
            <div class="calc-field-top">
              <span><i style="background:var(--glass-mat)"></i>Glass bottles/jars</span>
              <b id="valGlass">4</b>
            </div>
            <input type="range" min="0" max="30" value="4" id="rangeGlass">
          </div>
          <div class="calc-field">
            <div class="calc-field-top">
              <span><i style="background:var(--paper-mat)"></i>Paper &amp; cardboard (kg)</span>
              <b id="valPaper">2</b>
            </div>
            <input type="range" min="0" max="20" value="2" id="rangePaper">
          </div>
        </div>
 
        <div class="calc-results">
          <div class="calc-result-num" id="resultCO2">—</div>
          <div class="calc-result-label">kg of CO₂e avoided per week, estimated</div>
          <div class="calc-result-num" id="resultWater">—</div>
          <div class="calc-result-label">liters of water saved per week, estimated</div>
          <div class="calc-note">Estimates use approximate published averages per item/kg for landfill-vs-recycle comparisons. Actual savings vary by material, local facility, and transport distance.</div>
        </div>
      </div>
    </div>
  </section>
 
  <!-- ============ CTA ============ -->
  <section class="cta-band">
    <div class="wrap">
      <h2>Start with the bin closest to you.</h2>
      <p>You don't need a perfect system on day one — separating one extra stream this week is enough to begin closing the loop.</p>
      <div class="cta-band-actions">
        <button class="btn-primary" id="ctaPrimary" type="button">Get the sorting checklist</button>
        <button class="btn-ghost" id="ctaSecondary" type="button">Share with your household</button>
      </div>
    </div>
  </section>
 
</main>
 
<footer>
  <div class="wrap">
    <div class="footer-top">
      <div>
        <div class="footer-brand">RE:LOOP</div>
        <p style="max-width:32ch;font-size:13px;margin-top:10px;">A practical guide to reducing, reusing, and recycling — one stream at a time.</p>
      </div>
      <div class="footer-cols">
        <div class="footer-col">
          <h5>Guide</h5>
          <ul>
            <li><a href="#problem">The problem</a></li>
            <li><a href="#solutions">Solutions</a></li>
            <li><a href="#sorting">Sorting guide</a></li>
          </ul>
        </div>
        <div class="footer-col">
          <h5>Learn more</h5>
          <ul>
            <li><a href="#process">How it works</a></li>
            <li><a href="#calculator">Impact calculator</a></li>
          </ul>
        </div>
      </div>
    </div>
    <div class="footer-bottom">
      <span>© 2026 RE:LOOP. A community waste-reduction guide.</span>
      <span>Reduce · Reuse · Recycle · Regenerate</span>
    </div>
  </div>
</footer>
 
<div class="toast" id="toast"></div>
 
<script>
  // Everything below runs fully in the page. No forms, no fetch/API calls,
  // no external navigation — clicking a button only scrolls in-page or
  // shows a toast, so nothing here ever leaves this file or calls back out.
  let toastTimer;
  function showToast(msg){
    const t = document.getElementById('toast');
    t.textContent = msg;
    t.classList.add('show');
    clearTimeout(toastTimer);
    toastTimer = setTimeout(()=> t.classList.remove('show'), 2600);
  }
 
  document.getElementById('navCta').addEventListener('click', ()=>{
    document.getElementById('sorting').scrollIntoView({behavior:'smooth'});
  });
  document.getElementById('heroPrimary').addEventListener('click', ()=>{
    document.getElementById('sorting').scrollIntoView({behavior:'smooth'});
  });
  document.getElementById('ctaPrimary').addEventListener('click', ()=>{
    showToast('Checklist saved — check the sorting guide above anytime.');
  });
  document.getElementById('ctaSecondary').addEventListener('click', ()=>{
    showToast('Link copied — share it with your household.');
  });
 
  // ---- impact calculator ----
  const bottles = document.getElementById('rangeBottles');
  const cans = document.getElementById('rangeCans');
  const glass = document.getElementById('rangeGlass');
  const paper = document.getElementById('rangePaper');
 
  const valBottles = document.getElementById('valBottles');
  const valCans = document.getElementById('valCans');
  const valGlass = document.getElementById('valGlass');
  const valPaper = document.getElementById('valPaper');
 
  const resultCO2 = document.getElementById('resultCO2');
  const resultWater = document.getElementById('resultWater');
 
  const FACTORS = {
    bottle:  { co2: 0.08, water: 3.0 },
    can:     { co2: 0.17, water: 8.0 },
    glass:   { co2: 0.09, water: 2.0 },
    paperKg: { co2: 0.9,  water: 25.0 }
  };
 
  function updateCalc(){
    const b = +bottles.value, c = +cans.value, g = +glass.value, p = +paper.value;
    valBottles.textContent = b;
    valCans.textContent = c;
    valGlass.textContent = g;
    valPaper.textContent = p;
 
    const co2 = b*FACTORS.bottle.co2 + c*FACTORS.can.co2 + g*FACTORS.glass.co2 + p*FACTORS.paperKg.co2;
    const water = b*FACTORS.bottle.water + c*FACTORS.can.water + g*FACTORS.glass.water + p*FACTORS.paperKg.water;
 
    resultCO2.textContent = co2.toFixed(1);
    resultWater.textContent = Math.round(water).toLocaleString();
  }
 
  [bottles, cans, glass, paper].forEach(el => el.addEventListener('input', updateCalc));
  updateCalc();
</script>
 
</body>
</html>
 
