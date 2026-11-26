# index.html
Prototype de saas de clipping viral
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ClipViral — Colle ton lien. On trouve les moments qui buzzent.</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#08080C;
    --bg-2:#0E0E15;
    --surface:#12121C;
    --surface-2:#191926;
    --border:rgba(255,255,255,.08);
    --border-strong:rgba(255,255,255,.14);
    --text:#F4F4F8;
    --muted:#9A9AAE;
    --violet:#7C3AED;
    --fuchsia:#EC4899;
    --cyan:#22D3EE;
    --green:#22C55E;
    --amber:#F59E0B;
    --grad:linear-gradient(135deg,#7C3AED 0%,#EC4899 100%);
    --grad-soft:linear-gradient(135deg,rgba(124,58,237,.18),rgba(236,72,153,.18));
    --radius:18px;
    --shadow:0 24px 60px -20px rgba(124,58,237,.45);
  }
  *{margin:0;padding:0;box-sizing:border-box}
  html{scroll-behavior:smooth}
  body{
    font-family:'Inter',system-ui,-apple-system,sans-serif;
    background:var(--bg);
    color:var(--text);
    -webkit-font-smoothing:antialiased;
    overflow-x:hidden;
  }
  /* ambient glow */
  body::before{
    content:"";position:fixed;inset:0;pointer-events:none;z-index:0;
    background:
      radial-gradient(900px 500px at 15% -10%, rgba(124,58,237,.22), transparent 60%),
      radial-gradient(700px 500px at 90% 0%, rgba(236,72,153,.16), transparent 60%),
      radial-gradient(800px 600px at 50% 110%, rgba(34,211,238,.10), transparent 60%);
  }
  .wrap{max-width:1180px;margin:0 auto;padding:0 24px;position:relative;z-index:1}
  a{color:inherit;text-decoration:none}
  button{font-family:inherit;cursor:pointer;border:none;background:none;color:inherit}

  /* ============ NAV ============ */
  nav{
    position:sticky;top:0;z-index:100;
    backdrop-filter:blur(20px);
    background:rgba(8,8,12,.72);
    border-bottom:1px solid var(--border);
  }
  .nav-inner{display:flex;align-items:center;justify-content:space-between;height:72px}
  .logo{display:flex;align-items:center;gap:10px;font-weight:800;font-size:19px;letter-spacing:-.02em}
  .logo-mark{
    width:32px;height:32px;border-radius:10px;background:var(--grad);
    display:grid;place-items:center;font-size:16px;box-shadow:0 8px 24px -8px rgba(124,58,237,.8);
  }
  .nav-links{display:flex;gap:32px;font-size:14.5px;font-weight:500;color:var(--muted)}
  .nav-links a{transition:color .2s}
  .nav-links a:hover{color:var(--text)}
  .nav-cta{display:flex;gap:12px;align-items:center}

  .btn{
    display:inline-flex;align-items:center;justify-content:center;gap:8px;
    padding:12px 22px;border-radius:12px;font-weight:600;font-size:14.5px;
    transition:transform .18s, box-shadow .25s, background .2s, border-color .2s;
    white-space:nowrap;
  }
  .btn:active{transform:scale(.97)}
  .btn-primary{
    background:var(--grad);color:#fff;
    box-shadow:0 10px 30px -8px rgba(124,58,237,.75);
  }
  .btn-primary:hover{box-shadow:0 14px 40px -8px rgba(236,72,153,.8);transform:translateY(-1px)}
  .btn-ghost{
    background:rgba(255,255,255,.04);border:1px solid var(--border-strong);color:var(--text);
  }
  .btn-ghost:hover{background:rgba(255,255,255,.08)}
  .btn-lg{padding:16px 30px;font-size:16px;border-radius:14px}

  /* ============ HERO ============ */
  header.hero{padding:90px 0 70px;text-align:center}
  .pill{
    display:inline-flex;align-items:center;gap:8px;
    padding:7px 16px;border-radius:100px;font-size:13px;font-weight:500;
    background:rgba(124,58,237,.12);border:1px solid rgba(124,58,237,.35);
    color:#C4B5FD;margin-bottom:26px;
  }
  .pill .dot{width:7px;height:7px;border-radius:50%;background:var(--green);box-shadow:0 0 10px var(--green)}
  h1{
    font-size:clamp(38px,6.2vw,72px);line-height:1.04;letter-spacing:-.035em;
    font-weight:800;max-width:900px;margin:0 auto 22px;
  }
  .grad-text{background:var(--grad);-webkit-background-clip:text;background-clip:text;color:transparent}
  .hero-sub{
    font-size:clamp(16px,2vw,19px);color:var(--muted);max-width:620px;
    margin:0 auto 40px;line-height:1.6;
  }

  /* URL input */
  .url-box{
    max-width:680px;margin:0 auto;
    background:var(--surface);
    border:1px solid var(--border-strong);
    border-radius:20px;padding:10px;
    display:flex;gap:10px;
    box-shadow:0 30px 80px -30px rgba(124,58,237,.5);
    transition:border-color .25s, box-shadow .25s;
  }
  .url-box:focus-within{border-color:rgba(124,58,237,.6);box-shadow:0 30px 90px -25px rgba(124,58,237,.75)}
  .url-box input{
    flex:1;background:transparent;border:none;outline:none;color:var(--text);
    font-size:15.5px;padding:0 16px;font-family:inherit;
  }
  .url-box input::placeholder{color:#5E5E75}
  .url-box .btn{flex-shrink:0}
  .hero-note{margin-top:18px;font-size:13.5px;color:#6F6F88}
  .hero-stats{
    display:flex;gap:38px;justify-content:center;flex-wrap:wrap;
    margin-top:56px;font-size:14px;color:var(--muted);
  }
  .hero-stats span{display:flex;align-items:center;gap:8px}

  /* ============ SECTIONS ============ */
  section{padding:100px 0;position:relative}
  .section-head{text-align:center;max-width:680px;margin:0 auto 60px}
  .eyebrow{
    font-size:13px;font-weight:700;letter-spacing:.14em;text-transform:uppercase;
    color:#A78BFA;margin-bottom:16px;
  }
  h2{
    font-size:clamp(28px,4vw,44px);line-height:1.15;letter-spacing:-.03em;
    font-weight:800;margin-bottom:18px;
  }
  .section-head p{color:var(--muted);font-size:17px;line-height:1.65}

  /* Problem */
  .problem-card{
    max-width:860px;margin:0 auto;padding:48px;
    background:linear-gradient(180deg,rgba(236,72,153,.06),rgba(124,58,237,.03));
    border:1px solid var(--border);border-radius:24px;text-align:center;
  }
  .problem-card h3{font-size:clamp(22px,3vw,30px);line-height:1.3;letter-spacing:-.02em;margin-bottom:20px}
  .problem-card p{color:var(--muted);font-size:16.5px;line-height:1.75}
  .problem-card p + p{margin-top:14px}
  .problem-card strong{color:var(--text);font-weight:600}
  .problem-kicker{margin-top:28px;font-size:17px;font-weight:700;color:#E9D5FF}

  /* Steps */
  .steps{display:grid;grid-template-columns:repeat(4,1fr);gap:20px}
  .step{
    background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);
    padding:28px 24px;transition:transform .3s, border-color .3s, background .3s;
    position:relative;overflow:hidden;
  }
  .step:hover{transform:translateY(-4px);border-color:rgba(124,58,237,.4);background:var(--surface-2)}
  .step-num{
    width:38px;height:38px;border-radius:11px;background:var(--grad-soft);
    border:1px solid rgba(124,58,237,.35);display:grid;place-items:center;
    font-weight:800;font-size:15px;color:#C4B5FD;margin-bottom:18px;
  }
  .step h4{font-size:16.5px;font-weight:700;margin-bottom:10px;letter-spacing:-.01em}
  .step p{font-size:14px;color:var(--muted);line-height:1.6}

  /* Features */
  .features{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
  .feature{
    background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);
    padding:30px;transition:transform .3s, border-color .3s;
  }
  .feature:hover{transform:translateY(-4px);border-color:rgba(236,72,153,.35)}
  .feature-icon{
    width:46px;height:46px;border-radius:13px;background:var(--grad-soft);
    border:1px solid rgba(124,58,237,.3);display:grid;place-items:center;
    font-size:21px;margin-bottom:20px;
  }
  .feature h4{font-size:17px;font-weight:700;margin-bottom:10px;letter-spacing:-.01em}
  .feature p{font-size:14.5px;color:var(--muted);line-height:1.65}
  .feature.span2{grid-column:span 2}

  /* Preview / clip mock */
  .preview-grid{display:grid;grid-template-columns:1.15fr .85fr;gap:40px;align-items:center}
  .clip-showcase{
    display:flex;gap:18px;justify-content:center;flex-wrap:wrap;
  }
  .clip-mock{
    width:200px;aspect-ratio:9/16;border-radius:20px;
    background:linear-gradient(160deg,#1B1B2E,#12121C);
    border:1px solid var(--border-strong);
    position:relative;overflow:hidden;flex-shrink:0;
    box-shadow:0 30px 70px -30px rgba(0,0,0,.9);
    transition:transform .35s;
  }
  .clip-mock:nth-child(2){transform:translateY(-22px) scale(1.04);border-color:rgba(124,58,237,.5)}
  .clip-mock:hover{transform:translateY(-8px) scale(1.03)}
  .clip-mock:nth-child(2):hover{transform:translateY(-28px) scale(1.06)}
  .clip-mock::before{
    content:"";position:absolute;inset:0;
    background:radial-gradient(circle at 50% 35%,rgba(124,58,237,.45),transparent 65%);
  }
  .clip-badge{
    position:absolute;top:12px;left:12px;z-index:2;
    padding:5px 10px;border-radius:8px;font-size:11px;font-weight:700;
    background:rgba(34,197,94,.18);color:#4ADE80;border:1px solid rgba(34,197,94,.35);
    backdrop-filter:blur(8px);
  }
  .clip-play{
    position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);
    width:52px;height:52px;border-radius:50%;background:rgba(255,255,255,.14);
    backdrop-filter:blur(10px);border:1px solid rgba(255,255,255,.25);
    display:grid;place-items:center;font-size:17px;
  }
  .clip-caption{
    position:absolute;bottom:56px;left:12px;right:12px;z-index:2;
    font-size:12.5px;font-weight:800;line-height:1.4;text-align:center;
    text-shadow:0 2px 12px rgba(0,0,0,.9);letter-spacing:-.01em;
  }
  .clip-caption em{font-style:normal;background:var(--grad);padding:1px 5px;border-radius:4px;color:#fff}
  .clip-foot{
    position:absolute;bottom:0;left:0;right:0;padding:10px 12px;z-index:2;
    display:flex;justify-content:space-between;align-items:center;
    font-size:10.5px;color:#B9B9CE;font-weight:600;
    background:linear-gradient(transparent,rgba(8,8,12,.9));
  }

  .preview-copy h3{font-size:clamp(24px,3vw,34px);line-height:1.2;letter-spacing:-.03em;margin-bottom:16px;font-weight:800}
  .preview-copy > p{color:var(--muted);font-size:16px;line-height:1.7;margin-bottom:26px}
  .check-list{list-style:none;display:flex;flex-direction:column;gap:14px}
  .check-list li{display:flex;gap:12px;font-size:15px;align-items:flex-start;line-height:1.5}
  .check-list .ck{
    flex-shrink:0;width:22px;height:22px;border-radius:50%;
    background:rgba(34,197,94,.16);border:1px solid rgba(34,197,94,.4);
    display:grid;place-items:center;font-size:11px;color:#4ADE80;margin-top:1px;
  }

  /* Pricing */
  .pricing{display:grid;grid-template-columns:repeat(2,1fr);gap:22px;max-width:820px;margin:0 auto}
  .price-card{
    background:var(--surface);border:1px solid var(--border);border-radius:22px;
    padding:36px 32px;display:flex;flex-direction:column;
    transition:transform .3s, border-color .3s;
  }
  .price-card:hover{transform:translateY(-4px)}
  .price-card.hot{
    background:linear-gradient(180deg,rgba(124,58,237,.14),rgba(236,72,153,.06));
    border-color:rgba(124,58,237,.45);box-shadow:var(--shadow);position:relative;
  }
  .hot-tag{
    position:absolute;top:-13px;left:50%;transform:translateX(-50%);
    background:var(--grad);padding:5px 16px;border-radius:100px;
    font-size:11.5px;font-weight:800;letter-spacing:.05em;text-transform:uppercase;
    box-shadow:0 8px 20px -6px rgba(236,72,153,.8);white-space:nowrap;
  }
  .price-name{font-size:14px;font-weight:700;letter-spacing:.06em;text-transform:uppercase;color:#A78BFA;margin-bottom:14px}
  .price-amount{font-size:40px;font-weight:800;letter-spacing:-.04em;margin-bottom:6px}
  .price-amount small{font-size:15px;font-weight:500;color:var(--muted);letter-spacing:0}
  .price-desc{font-size:14px;color:var(--muted);margin-bottom:26px;line-height:1.5}
  .price-list{list-style:none;display:flex;flex-direction:column;gap:12px;margin-bottom:30px;flex:1}
  .price-list li{font-size:14.5px;display:flex;gap:10px;align-items:flex-start;line-height:1.45}
  .price-list li::before{content:"✓";color:#4ADE80;font-weight:800;flex-shrink:0}

  /* FAQ */
  .faq{max-width:760px;margin:0 auto;display:flex;flex-direction:column;gap:12px}
  .faq-item{
    background:var(--surface);border:1px solid var(--border);border-radius:14px;
    overflow:hidden;transition:border-color .25s;
  }
  .faq-item:hover{border-color:var(--border-strong)}
  .faq-q{
    width:100%;padding:20px 24px;display:flex;justify-content:space-between;
    align-items:center;gap:16px;font-size:15.5px;font-weight:600;text-align:left;
  }
  .faq-q .ico{color:#A78BFA;font-size:20px;transition:transform .3s;flex-shrink:0;font-weight:400}
  .faq-item.open .faq-q .ico{transform:rotate(45deg)}
  .faq-a{
    max-height:0;overflow:hidden;transition:max-height .35s ease, padding .35s ease;
    padding:0 24px;color:var(--muted);font-size:14.5px;line-height:1.7;
  }
  .faq-item.open .faq-a{max-height:200px;padding:0 24px 22px}

  /* Final CTA */
  .final-cta{
    text-align:center;padding:70px 40px;border-radius:28px;
    background:linear-gradient(150deg,rgba(124,58,237,.16),rgba(236,72,153,.08));
    border:1px solid rgba(124,58,237,.3);position:relative;overflow:hidden;
  }
  .final-cta::before{
    content:"";position:absolute;top:-100px;left:50%;transform:translateX(-50%);
    width:500px;height:300px;background:radial-gradient(circle,rgba(124,58,237,.4),transparent 70%);
    filter:blur(50px);
  }
  .final-cta > *{position:relative}

  footer{border-top:1px solid var(--border);padding:40px 0;margin-top:60px}
  .foot-inner{display:flex;justify-content:space-between;align-items:center;gap:24px;flex-wrap:wrap;font-size:13.5px;color:#6F6F88}
  .foot-links{display:flex;gap:26px}
  .foot-links a:hover{color:var(--text)}

  /* ============ APP VIEW ============ */
  .view{display:none}
  .view.active{display:block}

  .app-shell{padding:40px 0 80px;min-height:calc(100vh - 72px)}
  .app-head{display:flex;justify-content:space-between;align-items:flex-end;gap:20px;margin-bottom:34px;flex-wrap:wrap}
  .app-head h1{font-size:clamp(26px,3.5vw,34px);letter-spacing:-.03em;margin:0 0 8px;font-weight:800;text-align:left}
  .app-head p{color:var(--muted);font-size:15px}

  .tabs{display:flex;gap:8px;background:var(--surface);border:1px solid var(--border);padding:5px;border-radius:12px}
  .tab{padding:9px 18px;border-radius:8px;font-size:14px;font-weight:600;color:var(--muted);transition:.2s}
  .tab.active{background:rgba(124,58,237,.2);color:#C4B5FD;border:1px solid rgba(124,58,237,.35)}
  .tab:hover:not(.active){color:var(--text)}

  .app-grid{display:grid;grid-template-columns:1fr 340px;gap:24px;align-items:start}

  .card{
    background:var(--surface);border:1px solid var(--border);border-radius:20px;padding:28px;
  }
  .card-title{font-size:16px;font-weight:700;margin-bottom:6px;letter-spacing:-.01em}
  .card-sub{font-size:13.5px;color:var(--muted);margin-bottom:20px;line-height:1.5}

  .drop{
    border:1.5px dashed rgba(124,58,237,.4);border-radius:16px;
    padding:36px 24px;text-align:center;background:rgba(124,58,237,.04);
    transition:.25s;margin-bottom:18px;
  }
  .drop:hover{border-color:rgba(124,58,237,.7);background:rgba(124,58,237,.08)}
  .drop-ico{font-size:32px;margin-bottom:12px;opacity:.85}
  .drop p{font-size:14.5px;color:var(--muted);margin-bottom:4px}
  .drop .tiny{font-size:12.5px;color:#5E5E75}

  .app-input-row{display:flex;gap:10px;margin-top:18px}
  .app-input{
    flex:1;background:var(--bg-2);border:1px solid var(--border-strong);
    border-radius:12px;padding:14px 16px;color:var(--text);
    font-family:inherit;font-size:14.5px;outline:none;transition:.2s;
  }
  .app-input:focus{border-color:rgba(124,58,237,.7);box-shadow:0 0 0 4px rgba(124,58,237,.12)}
  .app-input::placeholder{color:#5E5E75}

  .side-stat{
    display:flex;justify-content:space-between;align-items:center;
    padding:14px 0;border-bottom:1px solid var(--border);font-size:14px;
  }
  .side-stat:last-child{border-bottom:none}
  .side-stat span:first-child{color:var(--muted)}
  .side-stat span:last-child{font-weight:700}

  /* processing */
  .proc-steps{display:flex;flex-direction:column;gap:2px}
  .proc-step{
    display:flex;align-items:center;gap:16px;padding:16px 0;
    font-size:15px;color:#5E5E75;transition:color .3s;
  }
  .proc-step.active{color:var(--text)}
  .proc-step.done{color:#4ADE80}
  .proc-dot{
    width:26px;height:26px;border-radius:50%;flex-shrink:0;
    border:2px solid #2A2A3C;display:grid;place-items:center;
    font-size:12px;transition:.3s;
  }
  .proc-step.active .proc-dot{
    border-color:var(--violet);background:rgba(124,58,237,.2);
    animation:pulse 1.4s ease-in-out infinite;
  }
  .proc-step.done .proc-dot{border-color:var(--green);background:rgba(34,197,94,.15)}
  @keyframes pulse{0%,100%{box-shadow:0 0 0 0 rgba(124,58,237,.5)}50%{box-shadow:0 0 0 10px rgba(124,58,237,0)}}
  .proc-bar{height:6px;background:var(--bg-2);border-radius:100px;overflow:hidden;margin-top:26px}
  .proc-fill{height:100%;width:0%;background:var(--grad);border-radius:100px;transition:width .5s ease}

  /* results */
  .clips-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:18px}
  .clip-card{
    background:var(--surface-2);border:1px solid var(--border);border-radius:16px;
    padding:20px;transition:.3s;
  }
  .clip-card:hover{border-color:rgba(124,58,237,.45);transform:translateY(-2px)}
  .clip-top{display:flex;justify-content:space-between;align-items:center;margin-bottom:14px}
  .clip-label{font-size:12px;font-weight:700;color:#A78BFA;letter-spacing:.05em;text-transform:uppercase}
  .score{
    display:flex;align-items:center;gap:7px;padding:5px 11px;border-radius:100px;
    font-size:12.5px;font-weight:800;
    background:rgba(34,197,94,.14);color:#4ADE80;border:1px solid rgba(34,197,94,.3);
  }
  .score.mid{background:rgba(245,158,11,.14);color:#FBBF24;border-color:rgba(245,158,11,.3)}
  .clip-quote{font-size:14.5px;line-height:1.55;margin-bottom:14px;font-weight:500}
  .clip-meta{font-size:12.5px;color:var(--muted);margin-bottom:16px;display:flex;gap:10px;flex-wrap:wrap}
  .clip-meta span::after{content:"·";margin-left:10px;color:#3A3A50}
  .clip-meta span:last-child::after{content:""}
  .clip-actions{display:flex;gap:8px}
  .mini-btn{
    padding:8px 14px;border-radius:9px;font-size:12.5px;font-weight:600;
    background:rgba(255,255,255,.05);border:1px solid var(--border-strong);
    transition:.2s;color:var(--text);
  }
  .mini-btn:hover{background:rgba(255,255,255,.1)}
  .mini-btn.primary{background:var(--grad);border:none;box-shadow:0 6px 18px -6px rgba(124,58,237,.7)}
  .mini-btn.primary:hover{box-shadow:0 8px 24px -6px rgba(236,72,153,.8)}

  .lib-item{
    display:flex;justify-content:space-between;align-items:center;gap:18px;
    padding:20px;background:var(--surface-2);border:1px solid var(--border);
    border-radius:14px;margin-bottom:12px;transition:.25s;flex-wrap:wrap;
  }
  .lib-item:hover{border-color:rgba(124,58,237,.4)}
  .lib-thumb{
    width:52px;height:52px;border-radius:12px;background:var(--grad-soft);
    border:1px solid rgba(124,58,237,.3);display:grid;place-items:center;
    font-size:22px;flex-shrink:0;
  }
  .lib-body{flex:1;min-width:180px}
  .lib-body h5{font-size:14.5px;font-weight:600;margin-bottom:5px}
  .lib-body p{font-size:12.5px;color:var(--muted)}

  .back-link{
    display:inline-flex;align-items:center;gap:8px;font-size:14px;color:var(--muted);
    margin-bottom:24px;transition:.2s;font-weight:500;
  }
  .back-link:hover{color:var(--text)}

  .toast{
    position:fixed;bottom:28px;left:50%;transform:translateX(-50%) translateY(120%);
    background:var(--surface-2);border:1px solid rgba(34,197,94,.4);
    padding:14px 24px;border-radius:12px;font-size:14px;font-weight:600;
    box-shadow:0 20px 50px -15px rgba(0,0,0,.9);z-index:999;
    transition:transform .4s cubic-bezier(.16,1,.3,1);
    display:flex;align-items:center;gap:10px;
  }
  .toast.show{transform:translateX(-50%) translateY(0)}

  /* ============ RESPONSIVE ============ */
  @media(max-width:980px){
    .steps{grid-template-columns:repeat(2,1fr)}
    .features{grid-template-columns:repeat(2,1fr)}
    .feature.span2{grid-column:span 2}
    .preview-grid{grid-template-columns:1fr;gap:50px}
    .app-grid{grid-template-columns:1fr}
    .nav-links{display:none}
  }
  @media(max-width:680px){
    .wrap{padding:0 18px}
    .hero{padding:60px 0 40px}
    section{padding:70px 0}
    .url-box{flex-direction:column;padding:12px}
    .url-box input{padding:14px 8px}
    .url-box .btn{width:100%}
    .steps{grid-template-columns:1fr}
    .features{grid-template-columns:1fr}
    .feature.span2{grid-column:span 1}
    .pricing{grid-template-columns:1fr}
    .clips-grid{grid-template-columns:1fr}
    .app-input-row{flex-direction:column}
    .hero-stats{gap:20px;font-size:13px}
    .nav-cta .btn-ghost{display:none}
    .problem-card{padding:32px 22px}
    .final-cta{padding:50px 22px}
    .clip-mock{width:150px}
    .foot-inner{flex-direction:column;text-align:center}
  }
</style>
</head>
<body>

<!-- ==================== NAV ==================== -->
<nav>
  <div class="wrap nav-inner">
    <a href="#" class="logo" onclick="showView('landing');return false;">
      <div class="logo-mark">✂</div> ClipViral
    </a>
    <div class="nav-links">
      <a href="#how">Comment ça marche</a>
      <a href="#features">Fonctionnalités</a>
      <a href="#pricing">Tarifs</a>
      <a href="#faq">FAQ</a>
    </div>
    <div class="nav-cta">
      <button class="btn btn-ghost" onclick="showView('app')">Se connecter</button>
      <button class="btn btn-primary" onclick="showView('app')">Essayer gratuitement</button>
    </div>
  </div>
</nav>

<!-- ==================== LANDING ==================== -->
<div id="view-landing" class="view active">

  <header class="hero">
    <div class="wrap">
      <div class="pill"><span class="dot"></span> Propulsé par l'IA · Nouveau</div>
      <h1>Colle ton lien.<br><span class="grad-text">On trouve les moments qui peuvent buzzer.</span></h1>
      <p class="hero-sub">
        Transforme tes vidéos longues en extraits courts, sous-titrés et prêts à poster
        sur TikTok, Reels et Shorts. Sans montage.
      </p>

      <div class="url-box">
        <input type="text" id="heroUrl" placeholder="Colle ici le lien de ta vidéo YouTube, podcast ou webinaire…">
        <button class="btn btn-primary" onclick="startFromHero()">Découper ma vidéo</button>
      </div>
      <p class="hero-note">Aucun montage à faire. On s'occupe du cut, des sous-titres et du format vertical.</p>

      <div class="hero-stats">
        <span>⚡ Analyse en quelques minutes</span>
        <span>🎬 Clips verticaux 9:16</span>
        <span>💬 Sous-titres automatiques</span>
        <span>📈 Score de viralité</span>
      </div>
    </div>
  </header>

  <section>
    <div class="wrap">
      <div class="problem-card">
        <h3>Ta meilleure vidéo est déjà tournée.<br>Elle est juste trop longue pour être vue.</h3>
        <p>Tu produis des podcasts, interviews, webinaires ou vidéos YouTube.<br>
        Mais découper les meilleurs passages à la main prend des heures.</p>
        <p>Et sans sous-titres, sans format vertical et sans hook, <strong>les extraits ne performant pas</strong>.</p>
        <p class="problem-kicker">ClipViral fait ce travail pour toi.</p>
      </div>
    </div>
  </section>

  <section id="how">
    <div class="wrap">
      <div class="section-head">
        <div class="eyebrow">Comment ça marche</div>
        <h2>De ton lien à tes clips,<br>en 4 étapes.</h2>
      </div>
      <div class="steps">
        <div class="step">
          <div class="step-num">01</div>
          <h4>Colle ton lien</h4>
          <p>YouTube, podcast, interview, webinaire… Un seul lien suffit.</p>
        </div>
        <div class="step">
          <div class="step-num">02</div>
          <h4>L'IA analyse</h4>
          <p>On scanne la transcription et l'audio pour repérer les hooks et les moments forts.</p>
        </div>
        <div class="step">
          <div class="step-num">03</div>
          <h4>On fait le cut</h4>
          <p>Les extraits sont découpés, sous-titrés et recadrés en 9:16.</p>
        </div>
        <div class="step">
          <div class="step-num">04</div>
          <h4>Télécharge et poste</h4>
          <p>Récupère tes clips prêts à publier sur TikTok, Reels et Shorts.</p>
        </div>
      </div>
    </div>
  </section>

  <section id="features">
    <div class="wrap">
      <div class="section-head">
        <div class="eyebrow">Fonctionnalités</div>
        <h2>Tout ce qu'il faut pour<br>poster dans la minute.</h2>
      </div>
      <div class="features">
        <div class="feature span2">
          <div class="feature-icon">🎯</div>
          <h4>Détection des moments viraux</h4>
          <p>L'IA identifie les passages à fort potentiel — hooks, punchlines, émotions — et leur attribue un score de viralité pour que tu saches par quoi commencer.</p>
        </div>
        <div class="feature">
          <div class="feature-icon">💬</div>
          <h4>Sous-titres animés</h4>
          <p>Des sous-titres lisibles, synchronisés mot à mot et personnalisables, pensés pour les réseaux.</p>
        </div>
        <div class="feature">
          <div class="feature-icon">📱</div>
          <h4>Recadrage vertical</h4>
          <p>Le locuteur reste centré en 9:16, sans déformation. Format natif TikTok, Reels, Shorts.</p>
        </div>
        <div class="feature">
          <div class="feature-icon">⬇️</div>
          <h4>Export direct</h4>
          <p>Télécharge tes clips en MP4, sans watermark sur les offres payantes.</p>
        </div>
        <div class="feature">
          <div class="feature-icon">📚</div>
          <h4>Bibliothèque de clips</h4>
          <p>Retrouve tous tes extraits, leurs scores et leurs statuts au même endroit.</p>
        </div>
      </div>
    </div>
  </section>

  <section>
    <div class="wrap">
      <div class="preview-grid">
        <div class="preview-copy">
          <div class="eyebrow">Résultat</div>
          <h3>Tes clips sont prêts.<br>Il ne reste plus qu'à poster.</h3>
          <p>Chaque extrait est livré avec son score viral, son hook et son format prêt à l'emploi.</p>
          <ul class="check-list">
            <li><span class="ck">✓</span> Score de viralité sur 10 pour prioriser</li>
            <li><span class="ck">✓</span> Sous-titres animés inclus</li>
            <li><span class="ck">✓</span> Format vertical 9:16 natif</li>
            <li><span class="ck">✓</span> Téléchargement en un clic</li>
          </ul>
        </div>
        <div class="clip-showcase">
          <div class="clip-mock">
            <div class="clip-badge">8,1/10</div>
            <div class="clip-play">▶</div>
            <div class="clip-caption">La phrase qui résume <em>toute sa stratégie</em></div>
            <div class="clip-foot"><span>28 s</span><span>9:16</span></div>
          </div>
          <div class="clip-mock">
            <div class="clip-badge">8,7/10</div>
            <div class="clip-play">▶</div>
            <div class="clip-caption">Pourquoi il a failli <em>tout arrêter</em></div>
            <div class="clip-foot"><span>42 s</span><span>9:16</span></div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="pricing">
    <div class="wrap">
      <div class="section-head">
        <div class="eyebrow">Tarifs</div>
        <h2>Commence gratuitement.<br>Passe à la vitesse supérieure ensuite.</h2>
      </div>
      <div class="pricing">
        <div class="price-card">
          <div class="price-name">Gratuit</div>
          <div class="price-amount">0 €<small> / mois</small></div>
          <p class="price-desc">Pour tester et voir la magie opérer.</p>
          <ul class="price-list">
            <li>1 vidéo offerte</li>
            <li>3 clips générés</li>
            <li>Sous-titres inclus</li>
            <li>Format vertical 9:16</li>
          </ul>
          <button class="btn btn-ghost" onclick="showView('app')">Commencer</button>
        </div>
        <div class="price-card hot">
          <div class="hot-tag">Le plus populaire</div>
          <div class="price-name">Pro</div>
          <div class="price-amount">29 €<small> / mois</small></div>
          <p class="price-desc">Pour les créateurs qui publient régulièrement.</p>
          <ul class="price-list">
            <li>Vidéos illimitées ou crédits mensuels</li>
            <li>Export sans watermark</li>
            <li>Score viral avancé</li>
            <li>Bibliothèque complète</li>
          </ul>
          <button class="btn btn-primary" onclick="showView('app')">Passer au Pro</button>
        </div>
      </div>
    </div>
  </section>

  <section id="faq">
    <div class="wrap">
      <div class="section-head">
        <div class="eyebrow">FAQ</div>
        <h2>Les questions qu'on nous pose.</h2>
      </div>
      <div class="faq">
        <div class="faq-item">
          <button class="faq-q" onclick="toggleFaq(this)">Puis-je utiliser des vidéos YouTube ? <span class="ico">+</span></button>
          <div class="faq-a">Oui, tu peux coller un lien YouTube ou importer ta propre vidéo (MP4, MP3). Le système récupère la source et lance l'analyse automatiquement.</div>
        </div>
        <div class="faq-item">
          <button class="faq-q" onclick="toggleFaq(this)">Est-ce que les clips sont prêts à poster ? <span class="ico">+</span></button>
          <div class="faq-a">Oui : format vertical 9:16, sous-titres animés inclus et export MP4. Tu télécharges et tu publies directement sur TikTok, Reels ou Shorts.</div>
        </div>
        <div class="faq-item">
          <button class="faq-q" onclick="toggleFaq(this)">Combien de temps ça prend ? <span class="ico">+</span></button>
          <div class="faq-a">Quelques minutes selon la durée de la vidéo. L'analyse, le cut, les sous-titres et le recadrage sont entièrement automatisés.</div>
        </div>
        <div class="faq-item">
          <button class="faq-q" onclick="toggleFaq(this)">Puis-je personnaliser les sous-titres ? <span class="ico">+</span></button>
          <div class="faq-a">Oui, tu peux changer la police, les couleurs et le style de surlignage des mots-clés depuis l'éditeur de style.</div>
        </div>
      </div>
    </div>
  </section>

  <section>
    <div class="wrap">
      <div class="final-cta">
        <h2 style="margin-bottom:16px">Ta prochaine vidéo peut devenir 10 clips.</h2>
        <p style="color:var(--muted);font-size:17px;margin-bottom:32px">Colle ton lien. On s'occupe du reste.</p>
        <button class="btn btn-primary btn-lg" onclick="showView('app')">Découper ma vidéo</button>
      </div>
    </div>
  </section>

  <footer>
    <div class="wrap foot-inner">
      <div>© 2026 ClipViral — Transforme tes vidéos longues en clips courts prêts à buzzer.</div>
      <div class="foot-links">
        <a href="#">Mentions légales</a>
        <a href="#">Confidentialité</a>
        <a href="#">Contact</a>
      </div>
    </div>
  </footer>
</div>

<!-- ==================== APP ==================== -->
<div id="view-app" class="view">
  <div class="wrap app-shell">

    <!-- DASHBOARD -->
    <div id="app-dashboard">
      <a href="#" class="back-link" onclick="showView('landing');return false;">← Retour au site</a>
      <div class="app-head">
        <div>
          <h1>Bonjour 👋</h1>
          <p>Prêt à transformer ta prochaine vidéo ?</p>
        </div>
        <div class="tabs">
          <button class="tab active" onclick="switchTab(this,'app-dashboard')">Découper</button>
          <button class="tab" onclick="switchTab(this,'app-library')">Bibliothèque</button>
        </div>
      </div>

      <div class="app-grid">
        <div class="card">
          <div class="card-title">Colle ton lien</div>
          <div class="card-sub">YouTube, podcast, interview, webinaire… Un seul lien suffit.</div>

          <div class="drop">
            <div class="drop-ico">🔗</div>
            <p>Glisse-dépose ta vidéo ici</p>
            <div class="tiny">MP4, MP3 ou lien YouTube · max 2 h</div>
          </div>

          <div class="app-input-row">
            <input class="app-input" id="appUrl" placeholder="Colle ici le lien de ta vidéo…">
            <button class="btn btn-primary" onclick="startProcessing()">Découper ma vidéo</button>
          </div>
        </div>

        <div class="card">
          <div class="card-title">Ton activité</div>
          <div class="card-sub">Un coup d'œil rapide.</div>
          <div class="side-stat"><span>Vidéos analysées</span><span>0</span></div>
          <div class="side-stat"><span>Clips générés</span><span>0</span></div>
          <div class="side-stat"><span>Meilleur score viral</span><span>—</span></div>
          <div class="side-stat"><span>Plan actuel</span><span style="color:#A78BFA">Gratuit</span></div>
        </div>
      </div>
    </div>

    <!-- PROCESSING -->
    <div id="app-processing" style="display:none">
      <div class="app-head">
        <div>
          <h1>On analyse ta vidéo…</h1>
          <p>Ça arrive… on prépare tes clips.</p>
        </div>
      </div>
      <div class="app-grid">
        <div class="card">
          <div class="proc-steps">
            <div class="proc-step" data-step="0"><div class="proc-dot">✓</div> Lien reconnu</div>
            <div class="proc-step" data-step="1"><div class="proc-dot">2</div> Analyse de la vidéo</div>
            <div class="proc-step" data-step="2"><div class="proc-dot">3</div> Détection des moments forts</div>
            <div class="proc-step" data-step="3"><div class="proc-dot">4</div> Découpage des clips</div>
            <div class="proc-step" data-step="4"><div class="proc-dot">5</div> Ajout des sous-titres</div>
            <div class="proc-step" data-step="5"><div class="proc-dot">6</div> Recadrage vertical 9:16</div>
          </div>
          <div class="proc-bar"><div class="proc-fill" id="procFill"></div></div>
        </div>
        <div class="card">
          <div class="card-title">En cours</div>
          <div class="card-sub" id="procLabel">Analyse de la vidéo…</div>
          <div style="margin-top:20px;font-size:44px;text-align:center" id="procPct">0%</div>
        </div>
      </div>
    </div>

    <!-- RESULTS -->
    <div id="app-results" style="display:none">
      <a href="#" class="back-link" onclick="backToDash();return false;">← Nouvelle vidéo</a>
      <div class="app-head">
        <div>
          <h1>Tes clips sont prêts 🎬</h1>
          <p>Voici les extraits sélectionnés par l'IA, classés par potentiel viral.</p>
        </div>
        <button class="btn btn-primary" onclick="toast('Les 5 clips ont été téléchargés')">Télécharger tous les clips</button>
      </div>

      <div class="clips-grid" id="clipsGrid"></div>
    </div>

    <!-- LIBRARY -->
    <div id="app-library" style="display:none">
      <a href="#" class="back-link" onclick="backToDash();return false;">← Nouvelle vidéo</a>
      <div class="app-head">
        <div>
          <h1>Ma bibliothèque de clips</h1>
          <p>Retrouve tous tes extraits générés.</p>
        </div>
      </div>
      <div class="card">
        <div class="lib-item">
          <div class="lib-thumb">🎬</div>
          <div class="lib-body">
            <h5>Interview — Stratégie de croissance</h5>
            <p>5 clips générés · Meilleur score : 8,7/10</p>
          </div>
          <button class="mini-btn primary" onclick="showResults()">Voir les clips</button>
        </div>
      </div>
    </div>

  </div>
</div>

<div class="toast" id="toast"><span>✓</span><span id="toastMsg">C'est fait</span></div>

<script>
/* ---------- VIEWS ---------- */
function showView(name){
  document.querySelectorAll('.view').forEach(v=>v.classList.remove('active'));
  document.getElementById('view-'+name).classList.add('active');
  window.scrollTo({top:0,behavior:'instant'});
}

/* ---------- NAV / TABS ---------- */
function switchTab(el,target){
  document.querySelectorAll('.tab').forEach(t=>t.classList.remove('active'));
  el.classList.add('active');
  ['app-dashboard','app-processing','app-results','app-library'].forEach(id=>{
    document.getElementById(id).style.display='none';
  });
  document.getElementById(target).style.display='block';
  if(target==='app-library'){/* noop */}
}

function backToDash(){
  document.getElementById('app-dashboard').style.display='block';
  document.getElementById('app-library').style.display='none';
  document.getElementById('app-results').style.display='none';
  document.querySelectorAll('.tab').forEach((t,i)=>t.classList.toggle('active',i===0));
}

/* ---------- FAQ ---------- */
function toggleFaq(btn){
  const item=btn.parentElement;
  const isOpen=item.classList.contains('open');
  document.querySelectorAll('.faq-item').forEach(i=>i.classList.remove('open'));
  if(!isOpen) item.classList.add('open');
}

/* ---------- TOAST ---------- */
let toastTimer;
function toast(msg){
  const t=document.getElementById('toast');
  document.getElementById('toastMsg').textContent=msg;
  t.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer=setTimeout(()=>t.classList.remove('show'),2800);
}

/* ---------- FLOW ---------- */
function startFromHero(){
  const url=document.getElementById('heroUrl').value.trim();
  showView('app');
  setTimeout(()=>{
    if(url) document.getElementById('appUrl').value=url;
    startProcessing();
  },250);
}

const PROC_LABELS=[
  'Lien reconnu',
  'Analyse de la vidéo…',
  'Détection des moments forts…',
  'Découpage des clips…',
  'Ajout des sous-titres…',
  'Recadrage vertical 9:16…'
];

function startProcessing(){
  document.getElementById('app-dashboard').style.display='none';
  document.getElementById('app-library').style.display='none';
  document.getElementById('app-results').style.display='none';
  document.getElementById('app-processing').style.display='block';

  const steps=document.querySelectorAll('.proc-step');
  steps.forEach((s,i)=>{
    s.classList.remove('active','done');
    s.querySelector('.proc-dot').textContent=(i===0?'1':(i+1));
  });

  const fill=document.getElementById('procFill');
  const pct=document.getElementById('procPct');
  const label=document.getElementById('procLabel');
  fill.style.width='0%';

  let current=0;
  const total=steps.length;

  function tick(){
    if(current>=total){
      fill.style.width='100%';
      pct.textContent='100%';
      label.textContent='Terminé ✓';
      setTimeout(showResults,700);
      return;
    }
    steps.forEach((s,i)=>{
      s.classList.remove('active');
      if(i<current) s.classList.add('done');
    });
    const s=steps[current];
    s.classList.add('active');
    s.querySelector('.proc-dot').textContent='●';

    const p=Math.round(((current+1)/total)*100);
    fill.style.width=p+'%';
    pct.textContent=p+'%';
    label.textContent=PROC_LABELS[current]||'';

    current++;
    setTimeout(tick,900+Math.random()*500);
  }
  tick();
}

const CLIPS=[
  {score:8.7,mid:false,quote:"Le passage où il explique pourquoi il a failli tout arrêter.",dur:"42 s"},
  {score:8.1,mid:false,quote:"La phrase qui résume toute sa stratégie en 10 secondes.",dur:"28 s"},
  {score:7.4,mid:false,quote:"Le conseil qu'il aurait aimé recevoir à ses débuts.",dur:"35 s"},
  {score:6.9,mid:true,quote:"L'anecdote qui a changé sa vision du business.",dur:"51 s"},
  {score:6.2,mid:true,quote:"La réponse cash à la question que tout le monde se pose.",dur:"24 s"}
];

function showResults(){
  document.getElementById('app-processing').style.display='none';
  document.getElementById('app-dashboard').style.display='none';
  document.getElementById('app-library').style.display='none';
  document.getElementById('app-results').style.display='block';
  document.querySelectorAll('.tab').forEach(t=>t.classList.remove('active'));
  renderClips();
}

function renderClips(){
  const grid=document.getElementById('clipsGrid');
  grid.innerHTML='';
  CLIPS.forEach((c,i)=>{
    const card=document.createElement('div');
    card.className='clip-card';
    card.innerHTML=`
      <div class="clip-top">
        <span class="clip-label">Clip ${i+1}</span>
        <span class="score ${c.mid?'mid':''}">▲ ${c.score.toFixed(1)}/10</span>
      </div>
      <div class="clip-quote">“${c.quote}”</div>
      <div class="clip-meta">
        <span>Durée : ${c.dur}</span><span>Format : 9:16</span><span>Sous-titres inclus</span>
      </div>
      <div class="clip-actions">
        <button class="mini-btn" onclick="toast('Aperçu du clip ${i+1}')">Aperçu</button>
        <button class="mini-btn primary" onclick="toast('Clip ${i+1} téléchargé')">Télécharger</button>
        <button class="mini-btn" onclick="toast('Nouveau cut généré')">Regénérer</button>
      </div>
    `;
    grid.appendChild(card);
  });
}
</script>
</body>
</html>