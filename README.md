{\rtf1\ansi\ansicpg1252\cocoartf2869
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fswiss\fcharset0 Helvetica;}
{\colortbl;\red255\green255\blue255;}
{\*\expandedcolortbl;;}
\paperw11900\paperh16840\margl1440\margr1440\vieww44600\viewh21520\viewkind0
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0

\f0\fs24 \cf0 El problema es que el CSS de `.result-banner` se cort\'f3 a mitad de la regla (`border`), lo que rompe todo el parseo de estilos posterior. Aqu\'ed est\'e1 el archivo completo y corregido:\
\
```html\
<!DOCTYPE html>\
<html lang="es">\
<head>\
<meta charset="UTF-8">\
<meta name="viewport" content="width=device-width, initial-scale=1.0">\
<title>Factores clave en la crianza de truchas</title>\
<link rel="preconnect" href="https://fonts.googleapis.com">\
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">\
<style>\
*,*::before,*::after\{margin:0;padding:0;box-sizing:border-box\}\
:root\{--primary:#005F73;--secondary:#0A9396;--accent:#94D2BD;--bg:#F0F7F4;--card-bg:#FFFFFF;--text:#1A2E35;--text-light:#4A6B74;--border:#C8E0D8;--shadow:rgba(0,95,115,0.08);--shadow-hover:rgba(0,95,115,0.18)\}\
html\{scroll-behavior:smooth;font-size:16px\}\
body\{font-family:'Inter',system-ui,sans-serif;background:var(--bg);color:var(--text);line-height:1.6;overflow-x:hidden\}\
.hero\{position:relative;min-height:100vh;display:flex;align-items:center;justify-content:center;text-align:center;padding:2rem 1.5rem;overflow:hidden;background:linear-gradient(160deg,var(--primary) 0%,#003844 40%,#0A9396 100%)\}\
.hero::before\{content:'';position:absolute;inset:0;background:radial-gradient(ellipse 600px 400px at 20% 80%,rgba(148,210,189,0.15),transparent),radial-gradient(ellipse 500px 500px at 80% 20%,rgba(10,147,150,0.2),transparent);pointer-events:none\}\
.hero-waves\{position:absolute;bottom:-2px;left:0;width:100%;overflow:hidden;line-height:0\}\
.hero-waves svg\{position:relative;display:block;width:calc(100% + 1.3px);height:80px\}\
.hero-bubble\{position:absolute;border-radius:50%;background:rgba(148,210,189,0.12);border:1px solid rgba(148,210,189,0.15);animation:float-up linear infinite;pointer-events:none\}\
@keyframes float-up\{0%\{transform:translateY(100vh) scale(0.3);opacity:0\}10%\{opacity:1\}90%\{opacity:0.6\}100%\{transform:translateY(-10vh) scale(1);opacity:0\}\}\
.hero-content\{position:relative;z-index:2;max-width:720px\}\
.hero-icon\{width:80px;height:80px;margin:0 auto 1.5rem;background:rgba(148,210,189,0.15);border:2px solid rgba(148,210,189,0.3);border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:2.2rem;animation:pulse-ring 3s ease-in-out infinite\}\
@keyframes pulse-ring\{0%,100%\{box-shadow:0 0 0 0 rgba(148,210,189,0.3)\}50%\{box-shadow:0 0 0 20px rgba(148,210,189,0)\}\}\
.hero h1\{font-size:clamp(1.8rem,5vw,3.2rem);font-weight:800;color:#FFF;line-height:1.15;margin-bottom:1rem;letter-spacing:-0.02em\}\
.hero h1 span\{color:var(--accent)\}\
.hero-subtitle\{font-size:clamp(0.95rem,2vw,1.15rem);font-weight:300;color:rgba(255,255,255,0.7);max-width:520px;margin:0 auto 2rem\}\
.hero-cta\{display:inline-flex;align-items:center;gap:0.5rem;padding:0.85rem 2rem;background:var(--accent);color:var(--primary);font-weight:600;font-size:0.9rem;text-decoration:none;border-radius:50px;border:none;cursor:pointer;transition:all 0.3s ease;letter-spacing:0.02em\}\
.hero-cta:hover\{background:#fff;transform:translateY(-2px);box-shadow:0 10px 30px rgba(0,0,0,0.2)\}\
.hero-cta svg\{width:18px;height:18px;transition:transform 0.3s\}\
.hero-cta:hover svg\{transform:translateY(3px)\}\
.section\{padding:4rem 1.5rem;max-width:1200px;margin:0 auto\}\
.section-label\{display:inline-flex;align-items:center;gap:0.4rem;font-size:0.7rem;font-weight:600;text-transform:uppercase;letter-spacing:0.12em;color:var(--secondary);background:rgba(10,147,150,0.08);padding:0.4rem 1rem;border-radius:50px;margin-bottom:1rem\}\
.section-title\{font-size:clamp(1.5rem,3.5vw,2.2rem);font-weight:700;color:var(--primary);margin-bottom:0.6rem;letter-spacing:-0.02em\}\
.section-desc\{font-size:1rem;color:var(--text-light);max-width:560px;margin-bottom:2.5rem;font-weight:300\}\
.cards-grid\{display:grid;grid-template-columns:1fr;gap:1rem\}\
@media(min-width:640px)\{.cards-grid\{grid-template-columns:repeat(2,1fr);gap:1.2rem\}\}\
@media(min-width:1024px)\{.cards-grid\{grid-template-columns:repeat(3,1fr);gap:1.5rem\}\}\
.card\{position:relative;background:var(--card-bg);border:1px solid var(--border);border-radius:16px;padding:1.5rem;cursor:pointer;transition:all 0.4s cubic-bezier(0.25,0.46,0.45,0.94);overflow:hidden;opacity:0;transform:translateY(30px)\}\
.card.visible\{opacity:1;transform:translateY(0)\}\
.card::before\{content:'';position:absolute;top:0;left:0;right:0;height:4px;background:linear-gradient(90deg,var(--secondary),var(--accent));transform:scaleX(0);transform-origin:left;transition:transform 0.4s ease\}\
.card:hover\{transform:translateY(-6px);box-shadow:0 20px 40px var(--shadow-hover);border-color:var(--accent)\}\
.card.visible:hover\{transform:translateY(-6px)\}\
.card:hover::before\{transform:scaleX(1)\}\
.card-icon\{width:52px;height:52px;border-radius:14px;display:flex;align-items:center;justify-content:center;font-size:1.5rem;margin-bottom:1rem;transition:transform 0.3s ease\}\
.card:hover .card-icon\{transform:scale(1.1) rotate(-3deg)\}\
.card-icon.water\{background:rgba(10,147,150,0.1)\}\
.card-icon.temp\{background:rgba(255,152,67,0.1)\}\
.card-icon.oxygen\{background:rgba(66,165,245,0.1)\}\
.card-icon.weight\{background:rgba(148,210,189,0.15)\}\
.card-icon.danger\{background:rgba(239,83,80,0.1)\}\
.card-icon.food\{background:rgba(255,193,7,0.1)\}\
.card-icon.ph\{background:rgba(171,71,188,0.1)\}\
.card-icon.time\{background:rgba(0,95,115,0.08)\}\
.card-icon.result\{background:rgba(76,175,80,0.1)\}\
.card-label\{font-size:0.72rem;font-weight:600;text-transform:uppercase;letter-spacing:0.1em;color:var(--text-light);margin-bottom:0.3rem\}\
.card-value\{font-size:1.6rem;font-weight:800;color:var(--primary);line-height:1.2;margin-bottom:0.4rem;letter-spacing:-0.02em\}\
.card-value .unit\{font-size:0.85rem;font-weight:500;color:var(--secondary);margin-left:2px\}\
.card-desc\{font-size:0.85rem;color:var(--text-light);font-weight:300;line-height:1.5\}\
.card-detail\{max-height:0;overflow:hidden;transition:max-height 0.5s ease,margin 0.3s ease,opacity 0.4s ease;opacity:0\}\
.card.expanded .card-detail\{max-height:200px;margin-top:1rem;opacity:1\}\
.card-detail-inner\{padding-top:0.8rem;border-top:1px dashed var(--border);font-size:0.8rem;color:var(--text-light);line-height:1.65\}\
.card-expand-hint\{display:flex;align-items:center;gap:0.3rem;font-size:0.7rem;color:var(--secondary);font-weight:500;margin-top:0.8rem;opacity:0.6;transition:opacity 0.3s\}\
.card:hover .card-expand-hint\{opacity:1\}\
.card.expanded .card-expand-hint .hint-text\{display:none\}\
.card:not(.expanded) .card-expand-hint .hint-close\{display:none\}\
.card-expand-hint svg\{width:14px;height:14px;transition:transform 0.3s\}\
.card.expanded .card-expand-hint svg\{transform:rotate(180deg)\}\
.card.featured\{grid-column:1/-1;background:linear-gradient(135deg,var(--primary),#003844);border-color:transparent;color:#fff;display:grid;grid-template-columns:1fr;gap:1.5rem;align-items:center;padding:2rem\}\
@media(min-width:640px)\{.card.featured\{grid-template-columns:auto 1fr\}\}\
.card.featured .card-label\{color:rgba(255,255,255,0.5)\}\
.card.featured .card-value\{color:#fff\}\
.card.featured .card-value .unit\{color:var(--accent)\}\
.card.featured .card-desc\{color:rgba(255,255,255,0.7)\}\
.card.featured::before\{background:linear-gradient(90deg,var(--accent),#E0F2EE)\}\
.card.featured .card-expand-hint\{color:var(--accent)\}\
.card.featured .card-detail-inner\{border-color:rgba(255,255,255,0.15);color:rgba(255,255,255,0.65)\}\
.featured-visual\{width:100px;height:100px;position:relative;margin:0 auto\}\
@media(min-width:640px)\{.featured-visual\{margin:0\}\}\
.featured-ring\{position:absolute;inset:0;border-radius:50%;border:3px solid rgba(148,210,189,0.25)\}\
.featured-ring-progress\{position:absolute;inset:0;border-radius:50%;border:3px solid transparent;border-top-color:var(--accent);border-right-color:var(--accent);animation:spin-ring 4s linear infinite\}\
@keyframes spin-ring\{to\{transform:rotate(360deg)\}\}\
.featured-ring-inner\{position:absolute;inset:12px;border-radius:50%;background:rgba(148,210,189,0.1);display:flex;align-items:center;justify-content:center;flex-direction:column\}\
.featured-ring-inner .num\{font-size:1.5rem;font-weight:800;color:var(--accent);line-height:1\}\
.featured-ring-inner .label\{font-size:0.55rem;text-transform:uppercase;letter-spacing:0.08em;color:rgba(255,255,255,0.5);margin-top:2px\}\
.stats-bar\{display:grid;grid-template-columns:repeat(2,1fr);gap:1rem;padding:3rem 1.5rem;max-width:1200px;margin:0 auto\}\
@media(min-width:768px)\{.stats-bar\{grid-template-columns:repeat(4,1fr);gap:1.5rem\}\}\
.stat-item\{text-align:center;padding:1.5rem 1rem;background:var(--card-bg);border:1px solid var(--border);border-radius:14px;transition:all 0.3s;opacity:0;transform:translateY(20px)\}\
.stat-item.visible\{opacity:1;transform:translateY(0)\}\
.stat-item:hover\{transform:translateY(-4px);box-shadow:0 12px 30px var(--shadow-hover)\}\
.stat-item.visible:hover\{transform:translateY(-4px)\}\
.stat-number\{font-size:clamp(1.5rem,3vw,2.2rem);font-weight:800;color:var(--primary);line-height:1.1;letter-spacing:-0.03em\}\
.stat-number .stat-suffix\{font-size:0.55em;font-weight:500;color:var(--secondary)\}\
.stat-label\{font-size:0.75rem;color:var(--text-light);font-weight:400;margin-top:0.3rem\}\
.timeline-section\{background:linear-gradient(180deg,var(--bg) 0%,#E8F4F0 100%)\}\
.timeline\{position:relative;padding:2rem 0\}\
.timeline::before\{content:'';position:absolute;left:20px;top:0;bottom:0;width:2px;background:linear-gradient(180deg,var(--secondary),var(--accent),transparent)\}\
@media(min-width:768px)\{.timeline::before\{left:50%;transform:translateX(-50%)\}\}\
.timeline-item\{position:relative;padding-left:56px;margin-bottom:2.5rem;opacity:0;transform:translateX(-20px);transition:all 0.6s ease\}\
.timeline-item.visible\{opacity:1;transform:translateX(0)\}\
@media(min-width:768px)\{.timeline-item\{padding-left:0;width:50%;margin-left:0\}.timeline-item:nth-child(even)\{margin-left:50%;padding-left:3rem\}.timeline-item:nth-child(odd)\{padding-right:3rem;text-align:right\}.timeline-item:nth-child(even)\{transform:translateX(20px)\}.timeline-item:nth-child(odd)\{transform:translateX(-20px)\}.timeline-item:nth-child(even).visible,.timeline-item:nth-child(odd).visible\{transform:translateX(0)\}\}\
.timeline-dot\{position:absolute;left:14px;top:4px;width:14px;height:14px;border-radius:50%;background:var(--card-bg);border:3px solid var(--secondary);z-index:2;transition:all 0.3s\}\
.timeline-item:hover .timeline-dot\{background:var(--secondary);box-shadow:0 0 0 6px rgba(10,147,150,0.15)\}\
@media(min-width:768px)\{.timeline-dot\{left:auto;right:-7px\}.timeline-item:nth-child(even) .timeline-dot\{left:-7px;right:auto\}\}\
.timeline-month\{font-size:0.7rem;font-weight:700;text-transform:uppercase;letter-spacing:0.1em;color:var(--secondary);margin-bottom:0.2rem\}\
.timeline-title\{font-size:1.05rem;font-weight:700;color:var(--primary);margin-bottom:0.3rem\}\
.timeline-text\{font-size:0.82rem;color:var(--text-light);font-weight:300;line-height:1.55\}\
.gauges-grid\{display:grid;grid-template-columns:repeat(2,1fr);gap:1.5rem\}\
@media(min-width:768px)\{.gauges-grid\{grid-template-columns:repeat(4,1fr)\}\}\
.gauge-card\{background:var(--card-bg);border:1px solid var(--border);border-radius:16px;padding:1.5rem;text-align:center;transition:all 0.3s;opacity:0;transform:scale(0.95)\}\
.gauge-card.visible\{opacity:1;transform:scale(1)\}\
.gauge-card:hover\{transform:translateY(-4px);box-shadow:0 15px 35px var(--shadow-hover)\}\
.gauge-card.visible:hover\{transform:translateY(-4px)\}\
.gauge-svg\{width:110px;height:110px;margin:0 auto 1rem;position:relative\}\
.gauge-bg\{fill:none;stroke:rgba(0,95,115,0.06);stroke-width:8\}\
.gauge-fill\{fill:none;stroke-width:8;stroke-linecap:round;transform:rotate(-90deg);transform-origin:center;transition:stroke-dashoffset 1.5s cubic-bezier(0.4,0,0.2,1)\}\
.gauge-center\{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center\}\
.gauge-val\{font-size:1.2rem;font-weight:800;color:var(--primary);line-height:1\}\
.gauge-unit\{font-size:0.6rem;font-weight:500;color:var(--text-light);text-transform:uppercase;letter-spacing:0.05em;margin-top:2px\}\
.gauge-label\{font-size:0.78rem;font-weight:600;color:var(--primary);margin-bottom:0.2rem\}\
.gauge-range\{font-size:0.7rem;color:var(--text-light);font-weight:300\}\
.result-banner\{background:linear-gradient(135deg,var(--primary),#003844,var(--secondary));border-radius:20px;padding:3rem 2rem;text-align:center;color:#fff;position:relative;overflow:hidden;margin-top:2rem\}\
.result-banner::before\{content:'';position:absolute;top:-50%;right:-20%;width:300px;height:300px;border-radius:50%;background:rgba(148,210,189,0.08);pointer-events:none\}\
.result-banner::after\{content:'';position:absolute;bottom:-30%;left:-10%;width:200px;height:200px;border-radius:50%;background:rgba(10,147,150,0.1);pointer-events:none\}\
.result-banner .r-icon\{font-size:2.5rem;margin-bottom:1rem;position:relative;z-index:1\}\
.result-banner h3\{font-size:clamp(1.2rem,3vw,1.6rem);font-weight:700;margin-bottom:0.6rem;position:relative;z-index:1\}\
.result-banner h3 span\{color:var(--accent)\}\
.result-banner p\{font-size:0.95rem;font-weight:300;color:rgba(255,255,255,0.7);max-width:500px;margin:0 auto;position:relative;z-index:1;line-height:1.65\}\
footer\{background:var(--primary);color:rgba(255,255,255,0.6);padding:2rem 1.5rem;text-align:center;font-size:0.75rem;line-height:1.8\}\
footer strong\{color:var(--accent);font-weight:500\}\
.scroll-top\{position:fixed;bottom:1.5rem;right:1.5rem;width:44px;height:44px;border-radius:50%;background:var(--primary);color:#fff;border:none;cursor:pointer;display:flex;align-items:center;justify-content:center;box-shadow:0 4px 15px rgba(0,95,115,0.3);opacity:0;transform:translateY(10px);transition:all 0.3s;z-index:100\}\
.scroll-top.show\{opacity:1;transform:translateY(0)\}\
.scroll-top:hover\{background:var(--secondary);transform:translateY(-2px)\}\
.scroll-top svg\{width:20px;height:20px\}\
.toast\{position:fixed;bottom:5rem;left:50%;transform:translateX(-50%) translateY(20px);background:var(--primary);color:#fff;padding:0.75rem 1.5rem;border-radius:12px;font-size:0.82rem;font-weight:500;box-shadow:0 10px 30px rgba(0,0,0,0.2);opacity:0;transition:all 0.4s ease;z-index:200;pointer-events:none;white-space:nowrap\}\
.toast.show\{opacity:1;transform:translateX(-50%) translateY(0)\}\
</style>\
</head>\
<body>\
\
<header class="hero" id="hero">\
  <div class="hero-content">\
    <div class="hero-icon">\uc0\u55357 \u56351 </div>\
    <h1>Factores clave en la crianza de <span>truchas</span></h1>\
    <p class="hero-subtitle">Infograf\'eda interactiva basada en datos cient\'edficos sobre los par\'e1metros \'f3ptimos para la producci\'f3n eficiente de truchas en estanques.</p>\
    <a href="#datos" class="hero-cta">Explorar datos<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M12 5v14M19 12l-7 7-7-7"/></svg></a>\
  </div>\
  <div class="hero-waves"><svg viewBox="0 0 1200 80" preserveAspectRatio="none"><path d="M0,40 C200,80 400,0 600,40 C800,80 1000,0 1200,40 L1200,80 L0,80 Z" fill="#F0F7F4"/></svg></div>\
</header>\
\
<div class="stats-bar" id="stats">\
  <div class="stat-item" data-delay="0"><div class="stat-number"><span class="counter" data-target="7">0</span><span class="stat-suffix"> meses</span></div><div class="stat-label">Tiempo de cosecha</div></div>\
  <div class="stat-item" data-delay="100"><div class="stat-number"><span class="counter" data-target="250">0</span><span class="stat-suffix"> g</span></div><div class="stat-label">Peso comercial</div></div>\
  <div class="stat-item" data-delay="200"><div class="stat-number"><span class="counter" data-target="45">0</span><span class="stat-suffix"> %</span></div><div class="stat-label">Prote\'edna en dieta</div></div>\
  <div class="stat-item" data-delay="300"><div class="stat-number"><span class="counter" data-target="20">0</span><span class="stat-suffix"> %</span></div><div class="stat-label">Mortalidad larval</div></div>\
</div>\
\
<section class="section" id="datos">\
  <div class="section-label">\uc0\u55357 \u56522  Par\'e1metros de crianza</div>\
  <h2 class="section-title">Condiciones \'f3ptimas del entorno</h2>\
  <p class="section-desc">Cada variable ambiental influye directamente en la supervivencia y el crecimiento de las truchas.</p>\
  <div class="cards-grid">\
    <div class="card" data-delay="0">\
      <div class="card-icon temp">\uc0\u55356 \u57121 \u65039 </div>\
      <div class="card-label">Temperatura ideal</div>\
      <div class="card-value">10\'9612<span class="unit">\'b0C</span></div>\
      <div class="card-desc">Rango \'f3ptimo para metabolismo eficiente.</div>\
      <div class="card-expand-hint"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M6 9l6 6 6-6"/></svg><span class="hint-text">Toca para m\'e1s info</span><span class="hint-close">Cerrar</span></div>\
      <div class="card-detail"><div class="card-detail-inner">Por debajo de 8\'b0C el crecimiento se detiene casi por completo. Por encima de 15\'b0C se generan estr\'e9s t\'e9rmico, menor consumo de alimento y mayor susceptibilidad a enfermedades.</div></div>\
    </div>\
    <div class="card" data-delay="100">\
      <div class="card-icon temp">\uc0\u55356 \u57121 \u65039 </div>\
      <div class="card-label">Temperatura m\'e1xima</div>\
      <div class="card-value">13<span class="unit">\'b0C</span></div>\
      <div class="card-desc">L\'edmite cr\'edtico superior del agua.</div>\
      <div class="card-expand-hint"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M6 9l6 6 6-6"/></svg><span class="hint-text">Toca para m\'e1s info</span><span class="hint-close">Cerrar</span></div>\
      <div class="card-detail"><div class="card-detail-inner">Superar los 13\'b0C reduce la concentraci\'f3n de ox\'edgeno disuelto y aumenta la carga bacteriana. Se recomienda seleccionar zonas de alta altitud (&gt;2800 m.s.n.m.) para mantener temperaturas estables.</div></div>\
    </div>\
    <div class="card" data-delay="200">\
      <div class="card-icon oxygen">\uc0\u55357 \u56487 </div>\
      <div class="card-label">Ox\'edgeno disuelto</div>\
      <div class="card-value">\uc0\u8805  6.5<span class="unit">mg/L</span></div>\
      <div class="card-desc">M\'ednimo para desarrollo saludable.</div>\
      <div class="card-expand-hint"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M6 9l6 6 6-6"/></svg><span class="hint-text">Toca para m\'e1s info</span><span class="hint-close">Cerrar</span></div>\
      <div class="card-detail"><div class="card-detail-inner">Niveles inferiores a 5 mg/L provocan asfixia y mortalidad masiva. Se recomienda usar aireadores en estanques de alta densidad y mantener renovaci\'f3n constante de agua.</div></div>\
    </div>\
    <div class="card" data-delay="300">\
      <div class="card-icon ph">\uc0\u55357 \u56620 </div>\
      <div class="card-label">pH del agua</div>\
      <div class="card-value">6\'969<span class="unit">pH</span></div>\
      <div class="card-desc">Rango tolerable para la especie.</div>\
      <div class="card-expand-hint"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M6 9l6 6 6-6"/></svg><span class="hint-text">Toca para m\'e1s info</span><span class="hint-close">Cerrar</span></div>\
      <div class="card-detail"><div class="card-detail-inner">El pH ideal se sit\'faa entre 6.5 y 8. Valores \'e1cidos (&lt;5) o alcalinos (&gt;9) da\'f1an las branquias y afectan la absorci\'f3n de nutrientes. Se debe monitorear semanalmente.</div></div>\
    </div>\
    <div class="card" data-delay="400">\
      <div class="card-icon food">\uc0\u55356 \u57213 \u65039 </div>\
      <div class="card-label">Prote\'edna en dieta</div>\
      <div class="card-value">40\'9645<span class="unit">%</span></div>\
      <div class="card-desc">Contenido proteico del alimento balanceado.</div>\
      <div class="card-expand-hint"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M6 9l6 6 6-6"/></svg><span class="hint-text">Toca para m\'e1s info</span><span class="hint-close">Cerrar</span></div>\
      <div class="card-detail"><div class="card-detail-inner">La dieta debe incluir harina de pescado como fuente principal de prote\'edna. En alevinos se requiere hasta 45%, reduci\'e9ndose gradualmente a 35% en la fase de engorde final.</div></div>\
    </div>\
    <div class="card" data-delay="500">\
      <div class="card-icon danger">\uc0\u55357 \u56467 </div>\
      <div class="card-label">Mortalidad larval</div>\
      <div class="card-value">~20<span class="unit">%</span></div>\
      <div class="card-desc">Tasa esperada en etapa de alevinaje.</div>\
      <div class="card-expand-hint"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M6 9l6 6 6-6"/></svg><span class="hint-text">Toca para m\'e1s info</span><span class="hint-close">Cerrar</span></div>\
      <div class="card-detail"><div class="card-detail-inner">Las principales causas son canibalismo, deficiencia de ox\'edgeno y fallas en la alimentaci\'f3n inicial. Con manejo t\'e9cnico adecuado, esta tasa puede reducirse al 10\'9612%.</div></div>\
    </div>\
    <div class="card" data-delay="600">\
      <div class="card-icon weight">\uc0\u9878 \u65039 </div>\
      <div class="card-label">Peso comercial</div>\
      <div class="card-value">250<span class="unit">g</span></div>\
      <div class="card-desc">Peso objetivo al momento de la cosecha.</div>\
      <div class="card-expand-hint"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M6 9l6 6 6-6"/></svg><span class="hint-text">Toca para m\'e1s info</span><span class="hint-close">Cerrar</span></div>\
      <div class="card-detail"><div class="card-detail-inner">A los 250g la trucha alcanza su mejor relaci\'f3n costo-beneficio. Pesos mayores requieren m\'e1s alimento con conversi\'f3n decreciente, encareciendo la producci\'f3n.</div></div>\
    </div>\
    <div class="card" data-delay="700">\
      <div class="card-icon time">\uc0\u9201 \u65039 </div>\
      <div class="card-label">Desarrollo</div>\
      <div class="card-value">Progresivo</div>\
      <div class="card-desc">Crecimiento continuo y sostenido.</div>\
      <div class="card-expand-hint"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M6 9l6 6 6-6"/></svg><span class="hint-text">Toca para m\'e1s info</span><span class="hint-close">Cerrar</span></div>\
      <div class="card-detail"><div class="card-detail-inner">El crecimiento no es lineal: es lento el primer mes, se acelera entre el segundo y quinto mes, y se estabiliza hacia el s\'e9ptimo. La tasa de conversi\'f3n alimenticia \'f3ptima es de 1.2\'961.5 kg de alimento por kg de trucha.</div></div>\
    </div>\
  </div>\
</section>\
\
<section class="section" id="indicadores">\
  <div class="section-label">\uc0\u55356 \u57263  Indicadores clave</div>\
  <h2 class="section-title">Medici\'f3n en tiempo real</h2>\
  <p class="section-desc">Par\'e1metros que deben monitorearse constantemente para garantizar una producci\'f3n exitosa.</p>\
  <div class="gauges-grid">\
    <div class="gauge-card" data-delay="0">\
      <div class="gauge-svg"><svg viewBox="0 0 120 120"><circle class="gauge-bg" cx="60" cy="60" r="48"/><circle class="gauge-fill" cx="60" cy="60" r="48" stroke="#0A9396" stroke-dasharray="301.6" stroke-dashoffset="301.6" data-percent="80"/></svg><div class="gauge-center"><div class="gauge-val">11\'b0C</div><div class="gauge-unit">Temp.</div></div></div>\
      <div class="gauge-label">Temperatura</div>\
      <div class="gauge-range">Rango: 10\'9612\'b0C</div>\
    </div>\
    <div class="gauge-card" data-delay="150">\
      <div class="gauge-svg"><svg viewBox="0 0 120 120"><circle class="gauge-bg" cx="60" cy="60" r="48"/><circle class="gauge-fill" cx="60" cy="60" r="48" stroke="#42A5F5" stroke-dasharray="301.6" stroke-dashoffset="301.6" data-percent="72"/></svg><div class="gauge-center"><div class="gauge-val">7.2</div><div class="gauge-unit">mg/L</div></div></div>\
      <div class="gauge-label">Ox\'edgeno</div>\
      <div class="gauge-range">M\'ednimo: 6.5 mg/L</div>\
    </div>\
    <div class="gauge-card" data-delay="300">\
      <div class="gauge-svg"><svg viewBox="0 0 120 120"><circle class="gauge-bg" cx="60" cy="60" r="48"/><circle class="gauge-fill" cx="60" cy="60" r="48" stroke="#94D2BD" stroke-dasharray="301.6" stroke-dashoffset="301.6" data-percent="60"/></svg><div class="gauge-center"><div class="gauge-val">7.5</div><div class="gauge-unit">pH</div></div></div>\
      <div class="gauge-label">pH del agua</div>\
      <div class="gauge-range">Rango: 6\'969</div>\
    </div>\
    <div class="gauge-card" data-delay="450">\
      <div class="gauge-svg"><svg viewBox="0 0 120 120"><circle class="gauge-bg" cx="60" cy="60" r="48"/><circle class="gauge-fill" cx="60" cy="60" r="48" stroke="#FFC107" stroke-dasharray="301.6" stroke-dashoffset="301.6" data-percent="88"/></svg><div class="gauge-center"><div class="gauge-val">42%</div><div class="gauge-unit">Prot.</div></div></div>\
      <div class="gauge-label">Prote\'edna en dieta</div>\
      <div class="gauge-range">Rango: 40\'9645%</div>\
    </div>\
  </div>\
</section>\
\
<section class="section" style="padding-top:0">\
  <div class="card featured" data-delay="0">\
    <div class="featured-visual">\
      <div class="featured-ring"></div>\
      <div class="featured-ring-progress"></div>\
      <div class="featured-ring-inner"><div class="num">7</div><div class="label">meses</div></div>\
    </div>\
    <div>\
      <div class="card-label">\uc0\u55357 \u56351  Producci\'f3n</div>\
      <div class="card-value">7 meses<span class="unit"> para cosecha</span></div>\
      <div class="card-desc">Desde la siembra de alevinos hasta alcanzar el peso comercial \'f3ptimo de 250 gramos.</div>\
      <div class="card-expand-hint"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M6 9l6 6 6-6"/></svg><span class="hint-text">Ver detalles</span><span class="hint-close">Cerrar</span></div>\
      <div class="card-detail"><div class="card-detail-inner">El ciclo productivo incluye: alevinaje (1 mes), cr\'eda (2 meses), engorde (3 meses) y finalizaci\'f3n (1 mes). La densidad recomendada es de 5\'968 truchas/m\'b2 en estanques con renovaci\'f3n de agua.</div></div>\
    </div>\
  </div>\
</section>\
\
<section class="timeline-section" id="cronologia">\
  <div class="section" style="padding-top:4rem;padding-bottom:4rem">\
    <div class="section-label">\uc0\u9201 \u65039  Cronolog\'eda de crecimiento</div>\
    <h2 class="section-title">Desarrollo progresivo</h2>\
    <p class="section-desc">Evoluci\'f3n del peso aproximado durante los 7 meses del ciclo productivo.</p>\
    <div class="timeline">\
      <div class="timeline-item" data-delay="0"><div class="timeline-dot"></div><div class="timeline-month">Mes 1 \'97 Alevinaje</div><div class="timeline-title">1\'965 gramos</div><div class="timeline-text">Etapa cr\'edtica con alta mortalidad. Alimentaci\'f3n con alimento finamente molido y alta frecuencia (6\'968 veces/d\'eda).</div></div>\
      <div class="timeline-item" data-delay="150"><div class="timeline-dot"></div><div class="timeline-month">Mes 2\'963 \'97 Cr\'eda</div><div class="timeline-title">5\'9640 gramos</div><div class="timeline-text">Crecimiento acelerado. Se reduce la frecuencia a 4 veces/d\'eda. Primer muestreo de biomasa para ajustar raci\'f3n.</div></div>\
      <div class="timeline-item" data-delay="300"><div class="timeline-dot"></div><div class="timeline-month">Mes 4\'965 \'97 Engorde</div><div class="timeline-title">40\'96150 gramos</div><div class="timeline-text">M\'e1xima tasa de crecimiento. Alimentaci\'f3n 3 veces/d\'eda con gr\'e1nulos de 4\'966 mm. Control sanitario semanal.</div></div>\
      <div class="timeline-item" data-delay="450"><div class="timeline-dot"></div><div class="timeline-month">Mes 6\'967 \'97 Finalizaci\'f3n</div><div class="timeline-title">150\'96250 gramos</div><div class="timeline-text">Crecimiento se desacelera. Se reduce prote\'edna al 35%. Ayuno de 24h antes de la cosecha para vaciar el tracto digestivo.</div></div>\
    </div>\
  </div>\
</section>\
\
<section class="section" style="padding-top:0">\
  <div class="result-banner">\
    <div class="r-icon">\uc0\u55357 \u56620 </div>\
    <h3>Mayor productividad con <span>control t\'e9cnico</span></h3>\
    <p>El seguimiento riguroso de cada par\'e1metro garantiza una producci\'f3n eficiente, reduce p\'e9rdidas y mejora la calidad del producto final. La diferencia entre producci\'f3n artesanal y t\'e9cnica puede superar el 40% de rendimiento.</p>\
  </div>\
</section>\
\
<footer>\
  <strong>Fuente:</strong> Choquehuayta Huaynacho, A. H. (2008). Manual de crianza de truchas en estanques y lombricultura.<br>\
  <strong>Dise\'f1ado por:</strong> Paola Lima\
</footer>\
\
<button class="scroll-top" id="scrollTop" aria-label="Volver arriba">\
  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M12 19V5M5 12l7-7 7 7"/></svg>\
</button>\
\
<div class="toast" id="toast"></div>\
\
<script>\
(function()\{\
  var hero=document.getElementById('hero');\
  for(var i=0;i<12;i++)\{\
    var b=document.createElement('div');\
    b.className='hero-bubble';\
    var size=Math.random()*30+8;\
    b.style.width=size+'px';\
    b.style.height=size+'px';\
    b.style.left=Math.random()*100+'%';\
    b.style.animationDuration=(Math.random()*8+6)+'s';\
    b.style.animationDelay=(Math.random()*10)+'s';\
    hero.appendChild(b);\
  \}\
\
  var toastEl=document.getElementById('toast');\
  var toastTimer;\
  function showToast(msg)\{\
    clearTimeout(toastTimer);\
    toastEl.textContent=msg;\
    toastEl.classList.add('show');\
    toastTimer=setTimeout(function()\{toastEl.classList.remove('show')\},2500);\
  \}\
\
  document.querySelectorAll('.card').forEach(function(card)\{\
    card.addEventListener('click',function()\{\
      var wasExpanded=card.classList.contains('expanded');\
      card.classList.toggle('expanded');\
      if(!wasExpanded) showToast('\uc0\u55357 \u56481  Informaci\'f3n ampliada');\
    \});\
  \});\
\
  function animateCounters()\{\
    document.querySelectorAll('.counter').forEach(function(counter)\{\
      if(counter.dataset.animated) return;\
      var target=parseInt(counter.dataset.target);\
      var duration=1500;\
      var startTime=null;\
      function step(timestamp)\{\
        if(!startTime) startTime=timestamp;\
        var progress=Math.min((timestamp-startTime)/duration,1);\
        var eased=1-Math.pow(1-progress,3);\
        counter.textContent=Math.floor(eased*target);\
        if(progress<1) requestAnimationFrame(step);\
        else counter.textContent=target;\
      \}\
      counter.dataset.animated='1';\
      requestAnimationFrame(step);\
    \});\
  \}\
\
  function animateGauges()\{\
    document.querySelectorAll('.gauge-fill').forEach(function(fill)\{\
      if(fill.dataset.animated) return;\
      var pct=parseInt(fill.dataset.percent)/100;\
      var circumference=301.6;\
      fill.style.strokeDashoffset=circumference-(circumference*pct);\
      fill.dataset.animated='1';\
    \});\
  \}\
\
  var observer=new IntersectionObserver(function(entries)\{\
    entries.forEach(function(entry)\{\
      if(entry.isIntersecting)\{\
        var el=entry.target;\
        var delay=parseInt(el.dataset.delay)||0;\
        setTimeout(function()\{\
          el.classList.add('visible');\
          if(el.classList.contains('stat-item')) animateCounters();\
          if(el.classList.contains('gauge-card')) animateGauges();\
        \},delay);\
        observer.unobserve(el);\
      \}\
    \});\
  \},\{threshold:0.15\});\
\
  document.querySelectorAll('.card,.stat-item,.gauge-card,.timeline-item').forEach(function(el)\{\
    observer.observe(el);\
  \});\
\
  var scrollBtn=document.getElementById('scrollTop');\
  window.addEventListener('scroll',function()\{\
    if(window.scrollY>400) scrollBtn.classList.add('show');\
    else scrollBtn.classList.remove('show');\
  \});\
  scrollBtn.addEventListener('click',function()\{window.scrollTo(\{top:0,behavior:'smooth'\})\});\
\})();\
</script>\
</body>\
</html>\
```}