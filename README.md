<!DOCTYPE html>
<html lang="fr">
<head>
  /* ===== STICKY LOGO ===== */
.sticky-logo {
  position: fixed;
  top: 16px;
  left: 24px;
  z-index: 9999;
  opacity: 0;
  transform: translateY(-20px);
  transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1);
  pointer-events: none;
}
.sticky-logo.visible {
  opacity: 1;
  transform: translateY(0);
  pointer-events: auto;
}
.sticky-logo a {
  display: flex;
  align-items: center;
  gap: 10px;
  background: rgba(11, 17, 32, 0.9);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  padding: 8px 16px 8px 12px;
  border-radius: 50px;
  text-decoration: none;
  transition: all 0.3s ease;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
}
.sticky-logo a:hover {
  background: rgba(11, 17, 32, 1);
  border-color: var(--accent);
  transform: scale(1.05);
}
.sticky-logo img {
  height: 36px;
  width: auto;
  border-radius: 50%;
}
.sticky-logo span {
  color: white;
  font-size: 0.85rem;
  font-weight: 700;
}
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CoinCarrière — Recrutez vos téléconseillers en 48h | Plateforme spécialisée centres d'appel</title>
<meta name="description" content="CoinCarrière : plateforme de recrutement intelligente spécialisée centres d'appel au Maroc. Téléconseillers qualifiés en 24-48h. Gratuit pour commencer.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
<style>
:root{--primary:#0077B6;--primary-dark:#005a8c;--primary-light:#e6f4fa;--accent:#b4dc02;--accent-dark:#9bc200;--text:#0f172a;--text-light:#475569;--text-muted:#94a3b8;--bg:#ffffff;--bg-light:#f8fafc;--bg-dark:#f0f4f8;--border:#e2e8f0;--success:#10b981;--radius:16px;--radius-sm:10px;--shadow:0 1px 3px rgba(0,0,0,0.05),0 4px 20px rgba(0,0,0,0.04);--shadow-lg:0 10px 40px rgba(0,0,0,0.08);}
*{margin:0;padding:0;box-sizing:border-box;}html{scroll-behavior:smooth;}body{font-family:'Inter',-apple-system,BlinkMacSystemFont,sans-serif;color:var(--text);background:var(--bg);line-height:1.6;overflow-x:hidden;}
@keyframes fadeInUp{from{opacity:0;transform:translateY(40px);}to{opacity:1;transform:translateY(0);}}
@keyframes pulse{0%,100%{transform:scale(1);}50%{transform:scale(1.05);}}
.animate{opacity:0;}.animate.visible{animation:fadeInUp 0.8s cubic-bezier(0.16,1,0.3,1) forwards;}
.animate-delay-1{animation-delay:0.1s;}.animate-delay-2{animation-delay:0.2s;}.animate-delay-3{animation-delay:0.3s;}.animate-delay-4{animation-delay:0.4s;}

/* ===== STICKY LOGO BUTTON ===== */
.sticky-logo{position:fixed;top:16px;left:16px;z-index:9999;}
.sticky-logo a{display:flex;align-items:center;gap:8px;background:var(--primary);color:white;font-size:0.8rem;font-weight:700;padding:8px 14px;border-radius:50px;text-decoration:none;transition:all 0.3s ease;box-shadow:0 2px 12px rgba(0,119,182,0.3);}
.sticky-logo a:hover{background:var(--primary-dark);transform:scale(1.05);box-shadow:0 4px 20px rgba(0,119,182,0.4);}
.sticky-logo img{height:24px;width:auto;border-radius:50%;}

/* ===== HERO LIGHT ===== */
.hero{background:var(--bg-dark);color:var(--text);padding:120px 20px 100px;text-align:center;position:relative;overflow:hidden;min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;}
.hero-video-container{position:absolute;top:0;left:0;width:100%;height:100%;overflow:hidden;z-index:0;}
.hero-video-container video{position:absolute;top:50%;left:50%;min-width:100%;min-height:100%;width:auto;height:auto;transform:translate(-50%,-50%);object-fit:cover;}
.hero-video-overlay{position:absolute;top:0;left:0;width:100%;height:100%;background:rgba(240,244,248,0.88);z-index:1;}
.hero-badge{display:inline-flex;align-items:center;gap:8px;background:rgba(0,119,182,0.08);border:1px solid rgba(0,119,182,0.15);color:var(--primary);font-size:0.82rem;font-weight:600;padding:8px 20px;border-radius:50px;margin-bottom:24px;position:relative;z-index:2;letter-spacing:0.3px;}
.hero-badge::before{content:'';width:8px;height:8px;background:var(--accent);border-radius:50%;animation:pulse 2s infinite;}
.hero h1{font-size:clamp(2.2rem,5.5vw,4rem);font-weight:900;line-height:1.08;max-width:900px;margin:0 auto 20px;position:relative;z-index:2;color:var(--text);}
.hero h1 .highlight{color:var(--primary);}.hero h1 .highlight-secondary{color:var(--accent);background:linear-gradient(120deg,transparent 0%,rgba(180,220,2,0.25) 15%,rgba(180,220,2,0.25) 85%,transparent 100%);padding:0 8px;border-radius:4px;}
.hero-subtitle{font-size:clamp(1.05rem,2vw,1.3rem);color:var(--text-light);max-width:680px;margin:0 auto 36px;position:relative;z-index:2;line-height:1.7;}
.hero-cta{display:inline-flex;align-items:center;gap:12px;background:var(--accent);color:var(--text);font-size:1.15rem;font-weight:800;padding:20px 44px;border-radius:var(--radius);text-decoration:none;transition:all 0.35s cubic-bezier(0.16,1,0.3,1);box-shadow:0 4px 24px rgba(180,220,2,0.35);position:relative;z-index:2;letter-spacing:-0.2px;}
.hero-cta:hover{background:var(--accent-dark);transform:translateY(-3px) scale(1.02);box-shadow:0 12px 40px rgba(180,220,2,0.45);}
.hero-cta svg{width:22px;height:22px;transition:transform 0.3s;}.hero-cta:hover svg{transform:translateX(4px);}
.hero-free{margin-top:18px;font-size:0.92rem;color:var(--text-muted);position:relative;z-index:2;}.hero-free span{color:var(--primary);font-weight:700;}
.hero-stats{display:flex;flex-wrap:wrap;justify-content:center;gap:50px;margin-top:50px;position:relative;z-index:2;}
.hero-stat{text-align:center;}.hero-stat-number{font-size:2.6rem;font-weight:900;color:var(--primary);line-height:1;}.hero-stat-label{font-size:0.85rem;color:var(--text-muted);margin-top:6px;}

.trust-bar{padding:28px 20px;background:var(--bg-light);border-bottom:1px solid var(--border);}
.trust-inner{max-width:1100px;margin:0 auto;display:flex;flex-wrap:wrap;align-items:center;justify-content:center;gap:16px 40px;}
.trust-label{font-size:0.75rem;font-weight:700;color:var(--text-muted);text-transform:uppercase;letter-spacing:1.5px;}
.trust-logo{font-weight:800;font-size:1rem;color:var(--text-muted);opacity:0.5;transition:opacity 0.3s;}.trust-logo:hover{opacity:0.8;}

section{padding:100px 20px;}.section-header{text-align:center;max-width:700px;margin:0 auto 70px;}
.section-tag{display:inline-block;background:var(--primary-light);color:var(--primary);font-size:0.72rem;font-weight:800;padding:7px 16px;border-radius:50px;text-transform:uppercase;letter-spacing:1.2px;margin-bottom:18px;}
.section-title{font-size:clamp(1.9rem,4vw,2.8rem);font-weight:900;line-height:1.15;margin-bottom:16px;}
.section-desc{color:var(--text-light);font-size:1.08rem;line-height:1.7;}
.container{max-width:1140px;margin:0 auto;}

.pain-section{background:var(--bg-light);}.pain-grid{display:grid;grid-template-columns:1fr 1fr;gap:60px;align-items:center;max-width:1100px;margin:0 auto;}
.pain-text h3{font-size:1.6rem;font-weight:800;margin-bottom:20px;color:var(--text);}
.pain-text p{color:var(--text-light);margin-bottom:16px;line-height:1.8;}
.pain-highlight{background:linear-gradient(120deg,transparent 0%,rgba(180,220,2,0.2) 15%,rgba(180,220,2,0.2) 85%,transparent 100%);padding:2px 6px;font-weight:700;}
.pain-chart img{width:100%;border-radius:var(--radius);box-shadow:var(--shadow-lg);}
.pain-stat-box{display:grid;grid-template-columns:repeat(3,1fr);gap:20px;margin-top:40px;}
.pain-stat-item{background:white;padding:24px;border-radius:var(--radius-sm);text-align:center;box-shadow:var(--shadow);border-top:3px solid var(--primary);}
.pain-stat-item .num{font-size:1.8rem;font-weight:900;color:var(--primary);}.pain-stat-item .lbl{font-size:0.82rem;color:var(--text-light);margin-top:4px;}

.cout-section{background:var(--bg);}.cout-grid{display:grid;grid-template-columns:1fr 1fr;gap:60px;align-items:center;max-width:1100px;margin:0 auto;}
.cout-chart img{width:100%;border-radius:var(--radius);box-shadow:var(--shadow-lg);}
.cout-text h3{font-size:1.6rem;font-weight:800;margin-bottom:20px;color:var(--text);}
.cout-text p{color:var(--text-light);margin-bottom:16px;line-height:1.8;}
.cout-highlight{background:linear-gradient(120deg,transparent 0%,rgba(180,220,2,0.2) 15%,rgba(180,220,2,0.2) 85%,transparent 100%);padding:2px 6px;font-weight:700;}

.postes-section{background:var(--bg);}.postes-grid{display:grid;grid-template-columns:1fr 1fr;gap:60px;align-items:center;max-width:1100px;margin:0 auto;}
.postes-chart img{width:100%;border-radius:var(--radius);box-shadow:var(--shadow-lg);}
.postes-text h3{font-size:1.5rem;font-weight:800;margin-bottom:20px;}
.postes-list{list-style:none;display:flex;flex-direction:column;gap:14px;}
.postes-list li{display:flex;align-items:center;gap:14px;background:var(--bg-light);padding:16px 20px;border-radius:var(--radius-sm);border-left:4px solid var(--primary);transition:all 0.3s;}
.postes-list li:hover{transform:translateX(6px);box-shadow:var(--shadow);}
.postes-list .icon{width:36px;height:36px;background:var(--primary-light);border-radius:8px;display:flex;align-items:center;justify-content:center;color:var(--primary);font-weight:800;font-size:0.9rem;flex-shrink:0;}
.postes-list .info{flex:1;}.postes-list .info strong{display:block;font-size:0.95rem;color:var(--text);}.postes-list .info span{font-size:0.82rem;color:var(--text-light);}
.postes-list .badge{background:var(--accent);color:var(--text);font-size:0.7rem;font-weight:800;padding:4px 10px;border-radius:50px;white-space:nowrap;}

.testimonials-section{background:#0f1d32;color:white;}.testimonials-section .section-title{color:white;}.testimonials-section .section-desc{color:#94a3b8;}
.testimonials-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(320px,1fr));gap:28px;max-width:1100px;margin:0 auto;}
.testimonial-card{background:rgba(255,255,255,0.04);border:1px solid rgba(255,255,255,0.08);padding:36px;border-radius:var(--radius);transition:all 0.4s;position:relative;}
.testimonial-card:hover{background:rgba(255,255,255,0.07);transform:translateY(-6px);box-shadow:0 20px 60px rgba(0,0,0,0.3);}
.testimonial-card::before{content:'"';position:absolute;top:16px;left:24px;font-size:4rem;color:var(--accent);opacity:0.3;line-height:1;font-family:Georgia,serif;}
.testimonial-text{font-size:1.05rem;line-height:1.8;margin-bottom:24px;color:#e2e8f0;position:relative;z-index:1;}
.testimonial-author{display:flex;align-items:center;gap:14px;}
.testimonial-avatar{width:48px;height:48px;border-radius:50%;background:var(--primary);display:flex;align-items:center;justify-content:center;font-weight:800;color:white;font-size:1.1rem;}
.testimonial-name{font-weight:700;font-size:0.95rem;}.testimonial-role{font-size:0.82rem;color:#94a3b8;}.testimonial-stars{color:var(--accent);font-size:0.9rem;margin-top:4px;}

.process-section{background:var(--bg-light);}.steps{display:grid;grid-template-columns:repeat(4,1fr);gap:24px;max-width:1100px;margin:0 auto;position:relative;}
.steps::before{content:'';position:absolute;top:32px;left:12%;right:12%;height:3px;background:linear-gradient(90deg,var(--primary) 0%,var(--accent) 100%);border-radius:3px;z-index:0;}
.step{background:white;padding:40px 24px;border-radius:var(--radius);text-align:center;box-shadow:var(--shadow);transition:all 0.4s;position:relative;z-index:1;}
.step:hover{transform:translateY(-8px);box-shadow:var(--shadow-lg);}
.step-number{width:64px;height:64px;background:var(--primary);color:white;font-size:1.6rem;font-weight:900;border-radius:50%;display:flex;align-items:center;justify-content:center;margin:0 auto 24px;box-shadow:0 8px 24px rgba(0,119,182,0.3);position:relative;}
.step-number::after{content:'';position:absolute;inset:-4px;border-radius:50%;border:2px solid var(--accent);opacity:0;transition:opacity 0.3s;}
.step:hover .step-number::after{opacity:1;}.step-title{font-size:1.15rem;font-weight:800;margin-bottom:10px;}.step-desc{font-size:0.9rem;color:var(--text-light);line-height:1.7;}

.benefits-section{background:var(--bg);}.benefits-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:24px;max-width:1100px;margin:0 auto;}
.benefit-card{padding:36px;border-radius:var(--radius);background:var(--bg-light);transition:all 0.4s;border:1px solid transparent;}
.benefit-card:hover{background:white;border-color:var(--border);box-shadow:var(--shadow-lg);transform:translateY(-4px);}
.benefit-icon{width:56px;height:56px;background:var(--primary-light);border-radius:14px;display:flex;align-items:center;justify-content:center;margin-bottom:20px;color:var(--primary);transition:all 0.3s;}
.benefit-card:hover .benefit-icon{background:var(--primary);color:white;transform:scale(1.1);}.benefit-icon svg{width:26px;height:26px;}
.benefit-title{font-size:1.1rem;font-weight:800;margin-bottom:10px;}.benefit-desc{font-size:0.9rem;color:var(--text-light);line-height:1.7;}

.comparison-section{background:var(--bg-light);}.comparison-grid{display:grid;grid-template-columns:1fr 1fr;gap:60px;align-items:center;max-width:1100px;margin:0 auto;}
.comparison-chart img{width:100%;border-radius:var(--radius);box-shadow:var(--shadow-lg);}
.comparison-text h3{font-size:1.6rem;font-weight:800;margin-bottom:24px;}
.comparison-list{list-style:none;display:flex;flex-direction:column;gap:16px;}
.comparison-list li{display:flex;align-items:flex-start;gap:14px;}
.comparison-list .check{width:28px;height:28px;background:var(--accent);border-radius:50%;display:flex;align-items:center;justify-content:center;flex-shrink:0;margin-top:2px;}
.comparison-list .check svg{width:14px;height:14px;}.comparison-list strong{display:block;color:var(--text);}.comparison-list span{color:var(--text-light);font-size:0.92rem;}

.video-section{background:#0f1d32;text-align:center;}.video-section .section-title{color:white;}.video-section .section-desc{color:#94a3b8;}
.video-container{max-width:800px;margin:50px auto 0;position:relative;border-radius:var(--radius);overflow:hidden;aspect-ratio:16/9;background:#1a2d4d;display:flex;align-items:center;justify-content:center;border:1px solid rgba(255,255,255,0.08);}
.video-placeholder{text-align:center;color:#94a3b8;}.play-btn{width:90px;height:90px;background:var(--accent);border-radius:50%;display:flex;align-items:center;justify-content:center;margin:0 auto 20px;cursor:pointer;transition:all 0.4s;box-shadow:0 8px 32px rgba(180,220,2,0.3);}
.play-btn:hover{transform:scale(1.15);box-shadow:0 12px 40px rgba(180,220,2,0.5);}.play-btn svg{width:32px;height:32px;margin-left:4px;fill:#0f1d32;}

.mid-cta{background:linear-gradient(135deg,var(--primary) 0%,var(--primary-dark) 100%);padding:80px 20px;text-align:center;color:white;}
.mid-cta h2{font-size:clamp(1.8rem,4vw,2.6rem);font-weight:900;margin-bottom:12px;}.mid-cta p{font-size:1.1rem;color:rgba(255,255,255,0.8);margin-bottom:32px;max-width:600px;margin-left:auto;margin-right:auto;}
.mid-cta .hero-cta{background:white;color:var(--primary);box-shadow:0 8px 32px rgba(0,0,0,0.2);}.mid-cta .hero-cta:hover{background:var(--bg-light);box-shadow:0 12px 40px rgba(0,0,0,0.3);}

.faq-section{background:var(--bg);}.faq-list{max-width:800px;margin:0 auto;display:flex;flex-direction:column;gap:16px;}
.faq-item{background:var(--bg-light);border-radius:var(--radius-sm);overflow:hidden;border:1px solid var(--border);transition:all 0.3s;}.faq-item:hover{border-color:var(--primary);}
.faq-question{display:flex;align-items:center;justify-content:space-between;padding:22px 28px;cursor:pointer;font-weight:700;font-size:1rem;color:var(--text);background:none;border:none;width:100%;text-align:left;}
.faq-question::after{content:'+';font-size:1.4rem;color:var(--primary);font-weight:400;transition:transform 0.3s;}.faq-item.active .faq-question::after{transform:rotate(45deg);}
.faq-answer{max-height:0;overflow:hidden;transition:max-height 0.4s ease,padding 0.4s ease;padding:0 28px;color:var(--text-light);line-height:1.8;font-size:0.95rem;}
.faq-item.active .faq-answer{max-height:300px;padding:0 28px 24px;}

.cta-final{padding:120px 20px;background:var(--bg-light);text-align:center;position:relative;overflow:hidden;}
.cta-final::before{content:'';position:absolute;top:-50%;left:50%;transform:translateX(-50%);width:800px;height:800px;background:radial-gradient(circle,rgba(0,119,182,0.06) 0%,transparent 70%);border-radius:50%;}
.cta-final h2{font-size:clamp(2rem,5vw,3.2rem);font-weight:900;margin-bottom:16px;position:relative;z-index:1;}
.cta-final p{font-size:1.15rem;color:var(--text-light);margin-bottom:40px;max-width:600px;margin-left:auto;margin-right:auto;position:relative;z-index:1;}
.cta-final .hero-cta{font-size:1.2rem;padding:22px 48px;position:relative;z-index:1;}
.cta-final .guarantees{display:flex;flex-wrap:wrap;justify-content:center;gap:30px;margin-top:32px;position:relative;z-index:1;}
.cta-final .guarantee{display:flex;align-items:center;gap:8px;font-size:0.9rem;color:var(--text-light);}.cta-final .guarantee svg{width:18px;height:18px;color:var(--success);}

.footer{padding:50px 20px 30px;background:#0f1d32;color:#64748b;text-align:center;}
.footer-top{max-width:1100px;margin:0 auto 40px;display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:40px;text-align:left;}
.footer-col h4{color:white;font-size:0.95rem;margin-bottom:16px;font-weight:700;}
.footer-col a{display:block;color:#94a3b8;text-decoration:none;font-size:0.88rem;margin-bottom:10px;transition:color 0.3s;}.footer-col a:hover{color:var(--accent);}
.footer-bottom{border-top:1px solid rgba(255,255,255,0.06);padding-top:24px;font-size:0.82rem;}

@media(max-width:900px){.pain-grid,.postes-grid,.comparison-grid,.cout-grid{grid-template-columns:1fr;gap:40px;}.steps{grid-template-columns:1fr;}.steps::before{display:none;}.benefits-grid{grid-template-columns:1fr;}.hero-stats{gap:30px;}.hero-stat-number{font-size:2rem;}.pain-stat-box{grid-template-columns:1fr;}section{padding:70px 20px;}}
@media(max-width:600px){.hero{padding:80px 16px 60px;min-height:auto;}.hero h1{font-size:1.9rem;}.hero-cta{padding:16px 28px;font-size:1rem;width:100%;justify-content:center;}.testimonials-grid{grid-template-columns:1fr;}.footer-top{text-align:center;}.sticky-logo{top:12px;left:12px;}.sticky-logo a{padding:6px 12px;font-size:0.75rem;}}
</style>
<base target="_blank">
</head>
<body>
