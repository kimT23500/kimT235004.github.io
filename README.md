<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Kimscapes Best Landscaping Services | Design, Build & Maintain</title>
<meta name="description" content="Kimscapes Best Landscaping Services — expert landscape design, garden maintenance, lawn care, hardscaping and irrigation. Transform your outdoor space today." />
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=DM+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
/* ============================================================
   1. DESIGN TOKENS
   ============================================================ */
:root{
  --forest:#12372a;
  --green:#2d6a4f;
  --fresh:#52b788;
  --sage:#d8f3dc;
  --cream:#fbfaf7;
  --ink:#1a2822;
  --muted:#63756c;
  --gold:#e0b04a;
  --line:rgba(18,55,42,.12);
  --radius:18px;
  --radius-sm:12px;
  --shadow:0 20px 45px -22px rgba(18,55,42,.45);
  --shadow-soft:0 10px 30px -18px rgba(18,55,42,.35);
  --max:1180px;
  --ease:cubic-bezier(.22,.61,.36,1);
}

/* ============================================================
   2. RESET & BASE
   ============================================================ */
,::before,*::after{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth;scroll-padding-top:88px;-webkit-text-size-adjust:100%}
body{
  font-family:'DM Sans',system-ui,-apple-system,'Segoe UI',sans-serif;
  color:var(--ink);
  background:var(--cream);
  line-height:1.7;
  font-size:16px;
  overflow-x:hidden;
}
img{max-width:100%;display:block}
a{color:inherit;text-decoration:none}
ul{list-style:none}
button{font:inherit;cursor:pointer;border:none;background:none;color:inherit}
h1,h2,h3,h4{font-family:'Playfair Display',Georgia,serif;line-height:1.15;letter-spacing:-.015em;color:var(--forest)}
h1{font-size:clamp(2.4rem,5.5vw,4rem)}
h2{font-size:clamp(1.9rem,3.6vw,2.9rem)}
h3{font-size:clamp(1.1rem,1.6vw,1.35rem)}
p{color:var(--muted)}

.container{width:100%;max-width:var(--max);margin-inline:auto;padding-inline:22px}

/* ============================================================
   3. UTILITY / SHARED COMPONENTS
   ============================================================ */
.section{padding:clamp(64px,9vw,110px) 0}
.section--sage{background:linear-gradient(180deg,#f4faf5 0%,#eaf5ec 100%)}

.eyebrow{
  display:inline-flex;align-items:center;gap:9px;
  font-size:.74rem;font-weight:700;letter-spacing:.16em;text-transform:uppercase;
  color:var(--green);margin-bottom:16px;
}
.eyebrow::before{
  content:"";width:26px;height:2px;border-radius:2px;background:var(--fresh);
}
.section-head{max-width:640px;margin-bottom:clamp(36px,5vw,56px)}
.section-head.center{margin-inline:auto;text-align:center}
.section-head.center .eyebrow::before{display:none}
.section-head p{margin-top:14px;font-size:1.03rem}

.btn{
  display:inline-flex;align-items:center;justify-content:center;gap:10px;
  padding:15px 30px;border-radius:999px;font-weight:600;font-size:.95rem;
  transition:transform .3s var(--ease),box-shadow .3s var(--ease),background .3s,color .3s;
  will-change:transform;
}
.btn--primary{background:var(--green);color:#fff;box-shadow:0 12px 26px -12px rgba(45,106,79,.9)}
.btn--primary:hover{background:var(--forest);transform:translateY(-3px);box-shadow:0 18px 34px -14px rgba(18,55,42,.85)}
.btn--ghost{background:rgba(255,255,255,.1);color:#fff;border:1.5px solid rgba(255,255,255,.55);backdrop-filter:blur(6px)}
.btn--ghost:hover{background:#fff;color:var(--forest);border-color:#fff;transform:translateY(-3px)}
.btn--outline{background:transparent;color:var(--green);border:1.5px solid var(--line)}
.btn--outline:hover{background:var(--green);color:#fff;border-color:var(--green);transform:translateY(-3px)}

/* Scroll reveal */
.reveal{opacity:0;transform:translateY(28px);transition:opacity .8s var(--ease),transform .8s var(--ease)}
.reveal.in{opacity:1;transform:none}
.reveal[data-delay="1"]{transition-delay:.1s}
.reveal[data-delay="2"]{transition-delay:.2s}
.reveal[data-delay="3"]{transition-delay:.3s}
.reveal[data-delay="4"]{transition-delay:.4s}
@media (prefers-reduced-motion:reduce){
  .reveal{opacity:1;transform:none;transition:none}
  html{scroll-behavior:auto}
}

/* ============================================================
   4. HEADER / NAV
   ============================================================ */
.site-header{
  position:fixed;inset:0 0 auto 0;z-index:100;
  padding:18px 0;
  transition:background .35s var(--ease),box-shadow .35s var(--ease),padding .35s var(--ease);
}
.site-header.scrolled{
  background:rgba(251,250,247,.92);
  backdrop-filter:blur(14px);
  -webkit-backdrop-filter:blur(14px);
  box-shadow:0 6px 30px -18px rgba(18,55,42,.5);
  padding:11px 0;
}
.nav{display:flex;align-items:center;justify-content:space-between;gap:20px}

.logo{display:flex;align-items:center;gap:11px;font-family:'Playfair Display',serif;font-weight:700}
.logo__mark{
  width:42px;height:42px;flex:0 0 42px;border-radius:13px;
  background:linear-gradient(140deg,var(--green),var(--fresh));
  display:grid;place-items:center;box-shadow:0 8px 18px -8px rgba(45,106,79,.85);
}
.logo__mark svg{width:22px;height:22px;fill:#fff}
.logo__text{display:flex;flex-direction:column;line-height:1.1}
.logo__text strong{font-size:1.06rem;color:#fff;transition:color .35s;letter-spacing:-.01em}
.logo__text span{font-family:'DM Sans',sans-serif;font-size:.6rem;letter-spacing:.22em;text-transform:uppercase;color:var(--sage);font-weight:600;transition:color .35s}
.site-header.scrolled .logo__text strong{color:var(--forest)}
.site-header.scrolled .logo__text span{color:var(--green)}

.nav-list{display:flex;align-items:center;gap:6px}
.nav-list a{
  position:relative;padding:9px 14px;border-radius:999px;
  font-size:.9rem;font-weight:500;color:rgba(255,255,255,.9);
  transition:color .3s,background .3s;
}
.nav-list a::after{
  content:"";position:absolute;left:14px;right:14px;bottom:4px;height:1.5px;
  background:var(--fresh);transform:scaleX(0);transform-origin:left;
  transition:transform .35s var(--ease);border-radius:2px;
}
.nav-list a:hover::after,.nav-list a.active::after{transform:scaleX(1)}
.site-header.scrolled .nav-list a{color:var(--ink)}
.site-header.scrolled .nav-list a:hover,.site-header.scrolled .nav-list a.active{color:var(--green)}

.nav-cta{display:flex;align-items:center;gap:12px}
.nav-cta .btn{padding:12px 24px;font-size:.88rem}

.nav-toggle{
  display:none;width:46px;height:46px;border-radius:13px;
  border:1.5px solid rgba(255,255,255,.4);
  place-items:center;transition:background .3s,border-color .3s;
}
.site-header.scrolled .nav-toggle{border-color:var(--line)}
.nav-toggle span{
  display:block;width:20px;height:2px;background:#fff;border-radius:2px;
  position:relative;transition:background .3s;
}
.site-header.scrolled .nav-toggle span{background:var(--forest)}
.nav-toggle span::before,.nav-toggle span::after{
  content:"";position:absolute;left:0;width:20px;height:2px;background:inherit;border-radius:2px;
  transition:transform .3s var(--ease),top .3s var(--ease);
}
.nav-toggle span::before{top:-6px}
.nav-toggle span::after{top:6px}
.nav-toggle.open span{background:transparent}
.nav-toggle.open span::before{top:0;transform:rotate(45deg);background:var(--forest)}
.nav-toggle.open span::after{top:0;transform:rotate(-45deg);background:var(--forest)}

/* ============================================================
   5. HERO
   ============================================================ */
.hero{
  position:relative;min-height:100svh;display:flex;align-items:center;
  padding:130px 0 90px;overflow:hidden;
  background:var(--forest);
}
.hero__bg{
  position:absolute;inset:0;
  background:url('https://images.unsplash.com/photo-1591857177580-dc82b9ac4e1e?auto=format&fit=crop&w=1920&q=80') center/cover no-repeat;
  transform:scale(1.06);
  animation:heroZoom 18s var(--ease) forwards;
}
@keyframes heroZoom{to{transform:scale(1)}}
.hero__bg::after{
  content:"";position:absolute;inset:0;
  background:
    linear-gradient(105deg,rgba(9,32,23,.94) 0%,rgba(13,45,33,.82) 42%,rgba(18,55,42,.42) 78%,rgba(18,55,42,.28) 100%),
    linear-gradient(to top,rgba(9,32,23,.75),transparent 45%);
}
.hero__inner{position:relative;z-index:2;max-width:730px}
.hero .eyebrow{color:var(--sage)}
.hero .eyebrow::before{background:var(--gold)}
.hero h1{color:#fff;margin-bottom:22px}
.hero h1 em{font-style:italic;color:var(--fresh)}
.hero p{
  color:rgba(255,255,255,.86);font-size:clamp(1rem,1.6vw,1.12rem);
  max-width:540px;margin-bottom:36px;
}
.hero__actions{display:flex;flex-wrap:wrap;gap:14px}

.hero__badges{
  position:relative;z-index:2;display:flex;flex-wrap:wrap;gap:34px;
  margin-top:64px;padding-top:34px;border-top:1px solid rgba(255,255,255,.18);
}
.hero__badge strong{
  display:block;font-family:'Playfair Display',serif;font-size:clamp(1.6rem,3vw,2.1rem);
  color:#fff;line-height:1;
}
.hero__badge span{font-size:.76rem;letter-spacing:.13em;text-transform:uppercase;color:var(--sage);font-weight:600}

.hero__scroll{
  position:absolute;left:50%;bottom:26px;transform:translateX(-50%);z-index:3;
  display:flex;flex-direction:column;align-items:center;gap:8px;
  font-size:.66rem;letter-spacing:.24em;text-transform:uppercase;color:rgba(255,255,255,.65);
}
.hero__scroll i{
  display:block;width:1px;height:38px;background:linear-gradient(var(--fresh),transparent);
  animation:scrollLine 2s ease-in-out infinite;
}
@keyframes scrollLine{0%,100%{opacity:.3;transform:scaleY(.6)}50%{opacity:1;transform:scaleY(1)}}

/* ============================================================
   6. SERVICES
   ============================================================ */
.services-grid{
  display:grid;gap:22px;
  grid-template-columns:repeat(auto-fit,minmax(272px,1fr));
}
.service-card{
  position:relative;padding:34px 30px 32px;border-radius:var(--radius);
  background:#fff;border:1px solid var(--line);
  box-shadow:var(--shadow-soft);
  transition:transform .45s var(--ease),box-shadow .45s var(--ease),border-color .45s;
  overflow:hidden;
}
.service-card::before{
  content:"";position:absolute;inset:auto -40% -60% auto;width:210px;height:210px;border-radius:50%;
  background:radial-gradient(circle,rgba(82,183,136,.18),transparent 68%);
  transition:transform .6s var(--ease);
}
.service-card:hover{transform:translateY(-8px);box-shadow:var(--shadow);border-color:rgba(82,183,136,.5)}
.service-card:hover::before{transform:scale(1.5)}
.service-card__icon{
  width:56px;height:56px;border-radius:16px;display:grid;place-items:center;
  background:linear-gradient(150deg,var(--sage),#eafaf0);
  margin-bottom:22px;transition:background .4s,transform .4s var(--ease);
}
.service-card:hover .service-card__icon{
  background:linear-gradient(150deg,var(--green),var(--fresh));transform:rotate(-6deg) scale(1.05);
}
.service-card__icon svg{width:27px;height:27px;fill:var(--green);transition:fill .4s}
.service-card:hover .service-card__icon svg{fill:#fff}
.service-card h3{margin-bottom:10px}
.service-card p{font-size:.94rem}
.service-card__link{
  display:inline-flex;align-items:center;gap:7px;margin-top:18px;
  font-size:.85rem;font-weight:700;color:var(--green);
}
.service-card__link svg{width:15px;height:15px;fill:currentColor;transition:transform .3s var(--ease)}
.service-card:hover .service-card__link svg{transform:translateX(5px)}

/* ============================================================
   7. ABOUT
   ============================================================ */
.about{display:grid;grid-template-columns:1fr 1fr;gap:clamp(36px,6vw,80px);align-items:center}
.about__media{position:relative}
.about__media img{border-radius:var(--radius);box-shadow:var(--shadow);aspect-ratio:4/5;object-fit:cover;width:100%}
.about__media::after{
  content:"";position:absolute;inset:22px -22px -22px 22px;z-index:-1;
  border-radius:var(--radius);border:2px solid rgba(82,183,136,.4);
}
.about__tag{
  position:absolute;right:-14px;bottom:34px;
  background:#fff;border-radius:16px;padding:18px 22px;box-shadow:var(--shadow);
  display:flex;align-items:center;gap:14px;max-width:230px;
}
.about__tag svg{width:34px;height:34px;fill:var(--gold);flex:none}
.about__tag strong{display:block;font-size:.95rem;color:var(--forest);line-height:1.25}
.about__tag span{font-size:.76rem;color:var(--muted)}

.about__list{display:grid;gap:18px;margin:30px 0 34px}
.about__list li{display:flex;gap:14px;align-items:flex-start}
.about__list svg{
  width:24px;height:24px;flex:none;fill:var(--fresh);margin-top:3px;
}
.about__list strong{display:block;color:var(--forest);font-family:'DM Sans',sans-serif;font-size:.98rem}
.about__list p{font-size:.9rem;margin-top:2px}

/* ============================================================
   8. GALLERY
   ============================================================ */
.gallery-grid{
  display:grid;gap:16px;
  grid-template-columns:repeat(4,1fr);
  grid-auto-rows:180px;
}
.gallery-item{
  position:relative;overflow:hidden;border-radius:var(--radius-sm);
  cursor:pointer;background:var(--sage);
}
.gallery-item:nth-child(1){grid-column:span 2;grid-row:span 2}
.gallery-item:nth-child(4){grid-row:span 2}
.gallery-item img{
  width:100%;height:100%;object-fit:cover;
  transition:transform .7s var(--ease),filter .7s;
}
.gallery-item::after{
  content:"";position:absolute;inset:0;
  background:linear-gradient(to top,rgba(9,32,23,.82),rgba(9,32,23,.05) 58%,transparent);
  opacity:0;transition:opacity .45s var(--ease);
}
.gallery-item figcaption{
  position:absolute;left:20px;right:20px;bottom:18px;z-index:2;
  color:#fff;font-weight:600;font-size:.95rem;
  opacity:0;transform:translateY(12px);
  transition:opacity .45s var(--ease),transform .45s var(--ease);
}
.gallery-item figcaption span{display:block;font-size:.72rem;font-weight:500;letter-spacing:.1em;text-transform:uppercase;color:var(--sage);margin-top:3px}
.gallery-item:hover img{transform:scale(1.07)}
.gallery-item:hover::after,.gallery-item:hover figcaption{opacity:1;transform:none}

/* ============================================================
   9. TESTIMONIALS
   ============================================================ */
.testimonials-grid{display:grid;gap:22px;grid-template-columns:repeat(auto-fit,minmax(280px,1fr))}
.testimonial{
  background:#fff;border-radius:var(--radius);padding:34px 30px;
  border:1px solid var(--line);box-shadow:var(--shadow-soft);
  display:flex;flex-direction:column;gap:18px;
  transition:transform .45s var(--ease),box-shadow .45s var(--ease);
}
.testimonial:hover{transform:translateY(-6px);box-shadow:var(--shadow)}
.stars{display:flex;gap:3px}
.stars svg{width:17px;height:17px;fill:var(--gold)}
.testimonial blockquote{font-size:.98rem;color:var(--ink);line-height:1.75;font-style:italic}
.testimonial__author{display:flex;align-items:center;gap:13px;margin-top:auto;padding-top:6px}
.avatar{
  width:46px;height:46px;border-radius:50%;flex:none;display:grid;place-items:center;
  background:linear-gradient(140deg,var(--green),var(--fresh));
  color:#fff;font-weight:700;font-family:'Playfair Display',serif;font-size:1.05rem;
}
.testimonial__author strong{display:block;font-size:.9rem;color:var(--forest);line-height:1.3}
.testimonial__author span{font-size:.78rem;color:var(--muted)}

/* ============================================================
   10. CTA BANNER
   ============================================================ */
.cta-banner{
  position:relative;overflow:hidden;border-radius:26px;
  padding:clamp(44px,7vw,76px) clamp(26px,5vw,64px);
  background:linear-gradient(120deg,var(--forest),var(--green) 65%,#3d8f68);
  text-align:center;color:#fff;
}
.cta-banner::before,.cta-banner::after{
  content:"";position:absolute;border-radius:50%;pointer-events:none;
}
.cta-banner::before{
  width:420px;height:420px;top:-190px;right:-120px;
  background:radial-gradient(circle,rgba(82,183,136,.4),transparent 70%);
}
.cta-banner::after{
  width:340px;height:340px;bottom:-190px;left:-110px;
  background:radial-gradient(circle,rgba(224,176,74,.28),transparent 70%);
}
.cta-banner > *{position:relative;z-index:2}
.cta-banner h2{color:#fff}
.cta-banner p{color:rgba(255,255,255,.85);max-width:520px;margin:16px auto 32px}
.cta-banner .btn--primary{background:#fff;color:var(--forest);box-shadow:0 14px 30px -14px rgba(0,0,0,.6)}
.cta-banner .btn--primary:hover{background:var(--gold);color:var(--forest)}

/* ============================================================
   11. CONTACT
   ============================================================ */
.contact{display:grid;grid-template-columns:.9fr 1.1fr;gap:clamp(36px,5vw,64px);align-items:start}

.contact__info{display:grid;gap:14px;margin-top:32px}
.contact__item{
  display:flex;gap:16px;align-items:flex-start;padding:18px 20px;
  background:#fff;border-radius:var(--radius-sm);border:1px solid var(--line);
  transition:border-color .35s,transform .35s var(--ease);
}
.contact__item:hover{border-color:var(--fresh);transform:translateX(4px)}
.contact__item svg{width:22px;height:22px;fill:var(--green);flex:none;margin-top:3px}
.contact__item strong{display:block;font-size:.82rem;letter-spacing:.1em;text-transform:uppercase;color:var(--muted);font-weight:600}
.contact_item a,.contact_item p{font-size:.98rem;color:var(--forest);font-weight:500}
.contact__item a:hover{color:var(--green)}

.form-card{
  background:#fff;border-radius:var(--radius);padding:clamp(26px,4vw,42px);
  box-shadow:var(--shadow);border:1px solid var(--line);
}
.form-row{display:grid;grid-template-columns:1fr 1fr;gap:16px}
.field{margin-bottom:18px;position:relative}
.field label{
  display:block;font-size:.78rem;font-weight:700;letter-spacing:.09em;
  text-transform:uppercase;color:var(--muted);margin-bottom:8px;
}
.field input,.field select,.field textarea{
  width:100%;padding:14px 16px;font:inherit;font-size:.94rem;color:var(--ink);
  background:#fafcfb;border:1.5px solid var(--line);border-radius:var(--radius-sm);
  transition:border-color .3s,box-shadow .3s,background .3s;
}
.field textarea{resize:vertical;min-height:118px}
.field input::placeholder,.field textarea::placeholder{color:#a7b6ae}
.field input:focus,.field select:focus,.field textarea:focus{
  outline:none;border-color:var(--fresh);background:#fff;
  box-shadow:0 0 0 4px rgba(82,183,136,.16);
}
.field.error input,.field.error select,.field.error textarea{border-color:#d9534f;background:#fff7f7}
.field .err{
  display:none;font-size:.76rem;color:#c0392b;margin-top:6px;font-weight:600;
}
.field.error .err{display:block}

.form-note{font-size:.78rem;color:var(--muted);margin-top:14px;text-align:center}
.form-success{
  display:none;align-items:center;gap:12px;
  background:#eafaf0;border:1.5px solid var(--fresh);color:var(--green);
  padding:15px 18px;border-radius:var(--radius-sm);font-size:.9rem;font-weight:600;
  margin-bottom:20px;
}
.form-success.show{display:flex}
.form-success svg{width:20px;height:20px;fill:var(--green);flex:none}

/* ============================================================
   12. FOOTER
   ============================================================ */
.site-footer{background:var(--forest);color:rgba(255,255,255,.72);padding:70px 0 0;margin-top:0}
.footer-grid{
  display:grid;gap:40px;
  grid-template-columns:1.6fr 1fr 1fr 1.2fr;
  padding-bottom:52px;
}
.site-footer .logo__text strong{color:#fff}
.site-footer .logo__text span{color:var(--sage)}
.footer-about p{font-size:.9rem;color:rgba(255,255,255,.62);margin-top:18px;max-width:300px}
.socials{display:flex;gap:10px;margin-top:22px}
.socials a{
  width:38px;height:38px;border-radius:11px;display:grid;place-items:center;
  background:rgba(255,255,255,.08);transition:background .3s,transform .3s var(--ease);
}
.socials a:hover{background:var(--fresh);transform:translateY(-3px)}
.socials svg{width:17px;height:17px;fill:#fff}

.footer-col h4{
  font-family:'DM Sans',sans-serif;font-size:.78rem;letter-spacing:.16em;
  text-transform:uppercase;color:#fff;margin-bottom:18px;font-weight:700;
}
.footer-col ul{display:grid;gap:11px}
.footer-col a,.footer-col li{font-size:.9rem;color:rgba(255,255,255,.66);transition:color .3s,padding-left .3s}
.footer-col a:hover{color:var(--fresh);padding-left:4px}

.footer-bottom{
  border-top:1px solid rgba(255,255,255,.12);
  padding:24px 0;display:flex;justify-content:space-between;gap:16px;flex-wrap:wrap;
  font-size:.82rem;color:rgba(255,255,255,.5);
}
.footer-bottom a:hover{color:var(--fresh)}

/* ============================================================
   13. BACK TO TOP
   ============================================================ */
.to-top{
  position:fixed;right:22px;bottom:22px;z-index:90;
  width:48px;height:48px;border-radius:50%;
  background:var(--green);display:grid;place-items:center;
  box-shadow:0 12px 26px -10px rgba(45,106,79,.9);
  opacity:0;visibility:hidden;transform:translateY(14px);
  transition:opacity .35s var(--ease),transform .35s var(--ease),visibility .35s,background .3s;
}
.to-top.show{opacity:1;visibility:visible;transform:none}
.to-top:hover{background:var(--forest)}
.to-top svg{width:19px;height:19px;fill:#fff}

/* ============================================================
   14. RESPONSIVE
   ============================================================ */
@media (max-width:1024px){
  .about{grid-template-columns:1fr;gap:52px}
  .about__media img{aspect-ratio:16/11}
  .about__media::after{inset:18px -18px -18px 18px}
  .contact{grid-template-columns:1fr}
  .footer-grid{grid-template-columns:1fr 1fr;gap:36px}
  .gallery-grid{grid-template-columns:repeat(2,1fr);grid-auto-rows:170px}
  .gallery-item:nth-child(1){grid-column:span 2;grid-row:span 1}
  .gallery-item:nth-child(4){grid-row:span 1}
}

@media (max-width:860px){
  .nav-toggle{display:grid}
  .nav-cta .btn{display:none}
  .nav-list{
    position:fixed;inset:0 0 auto 0;top:0;
    flex-direction:column;align-items:stretch;gap:4px;
    background:var(--cream);padding:96px 22px 34px;
    box-shadow:0 24px 50px -26px rgba(18,55,42,.6);
    transform:translateY(-110%);transition:transform .5s var(--ease);
    border-radius:0 0 24px 24px;
  }
  .nav-list.open{transform:none}
  .nav-list a{
    color:var(--forest);font-size:1.02rem;padding:14px 16px;border-radius:12px;
  }
  .nav-list a::after{display:none}
  .nav-list a:hover,.nav-list a.active{background:var(--sage);color:var(--green)}
  .nav-toggle{position:relative;z-index:110}
  .logo{position:relative;z-index:110}
  .site-header.scrolled .logo__text strong{color:var(--forest)}

  .hero{padding-top:118px}
  .hero__badges{gap:26px;margin-top:48px}
  .hero__scroll{display:none}
}

@media (max-width:640px){
  .form-row{grid-template-columns:1fr}
  .footer-grid{grid-template-columns:1fr;gap:34px}
  .footer-about p{max-width:none}
  .hero__actions .btn{width:100%}
  .gallery-grid{grid-template-columns:1fr;grid-auto-rows:220px}
  .gallery-item:nth-child(1){grid-column:span 1}
  .about__tag{right:8px;bottom:-16px;padding:14px 18px}
  .footer-bottom{justify-content:center;text-align:center}
  .to-top{right:16px;bottom:16px;width:44px;height:44px}
}

/* ============================================================
   15. FALLBACK IF IMAGES FAIL
   ============================================================ */
.img-fallback{background:linear-gradient(140deg,var(--green),var(--fresh))}
</style>
</head>

<body>

<!-- ============================ HEADER ============================ -->
<header class="site-header" id="header">
  <div class="container">
    <nav class="nav" aria-label="Main navigation">

      <a href="#home" class="logo" aria-label="Kimscapes Best Landscaping Services home">
        <span class="logo__mark" aria-hidden="true">
          <svg viewBox="0 0 24 24"><path d="M12 22c-.6 0-1-.4-1-1v-6.2C6.6 14.2 3.5 10.7 3 6.1c0-.5.4-.9.9-.9 4.6.3 8.2 3.3 9 7.5.9-4.2 4.5-7.2 9.1-7.5.5 0 .9.4.9.9-.5 4.6-3.6 8.1-8 8.7V21c0 .6-.4 1-.9 1Z"/></svg>
        </span>
        <span class="logo__text">
          <strong>Kimscapes</strong>
          <span>Best Landscaping</span>
        </span>
      </a>

      <ul class="nav-list" id="navList">
        <li><a href="#home" class="active">Home</a></li>
        <li><a href="#services">Services</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#gallery">Gallery</a></li>
        <li><a href="#testimonials">Reviews</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>

      <div class="nav-cta">
        <a href="#contact" class="btn btn--primary">Free Quote</a>
        <button class="nav-toggle" id="navToggle" aria-label="Toggle menu" aria-expanded="false" aria-controls="navList">
          <span></span>
        </button>
      </div>

    </nav>
  </div>
</header>

<main>

<!-- ============================ HERO ============================ -->
<section class="hero" id="home">
  <div class="hero__bg" aria-hidden="true"></div>
  <div class="container">
    <div class="hero__inner">
      <span class="eyebrow">Serving the community since 2009</span>
      <h1>Beautiful Landscapes,<br><em>Built to Last.</em></h1>
      <p>
        From lush garden design to full hardscaping and year-round maintenance,
        Kimscapes Best Landscaping Services turns ordinary outdoor spaces into
        living works of art.
      </p>
      <div class="hero__actions">
        <a href="#contact" class="btn btn--primary">
          Get a Free Estimate
          <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M13.2 5.3a1 1 0 0 1 1.4 0l6 6a1 1 0 0 1 0 1.4l-6 6a1 1 0 0 1-1.4-1.4L17.6 13H4a1 1 0 1 1 0-2h13.6l-4.4-4.3a1 1 0 0 1 0-1.4Z"/></svg>
        </a>
        <a href="#gallery" class="btn btn--ghost">View Our Work</a>
      </div>
    </div>

    <div class="hero__badges">
      <div class="hero__badge"><strong>15+</strong><span>Years Experience</span></div>
      <div class="hero__badge"><strong>850+</strong><span>Projects Completed</span></div>
      <div class="hero__badge"><strong>4.9★</strong><span>Client Rating</span></div>
      <div class="hero__badge"><strong>100%</strong><span>Satisfaction Goal</span></div>
    </div>
  </div>
  <div class="hero__scroll" aria-hidden="true"><i></i>Scroll</div>
</section>

<!-- ============================ SERVICES ============================ -->
<section class="section" id="services">
  <div class="container">
    <div class="section-head center reveal">
      <span class="eyebrow">What We Do</span>
      <h2>Complete Landscaping Services</h2>
      <p>One trusted team for every stage of your outdoor project — from the first sketch to the final seasonal trim.</p>
    </div>

    <div class="services-grid">

      <article class="service-card reveal" data-delay="1">
        <div class="service-card__icon" aria-hidden="true">
          <svg viewBox="0 0 24 24"><path d="M12 2a1 1 0 0 1 1 1v1.3A7.5 7.5 0 0 1 19 11.6V13H5v-1.4A7.5 7.5 0 0 1 11 4.3V3a1 1 0 0 1 1-1Zm-7 13h14v2a3 3 0 0 1-3 3H8a3 3 0 0 1-3-3v-2Z"/></svg>
        </div>
        <h3>Landscape Design</h3>
        <p>Custom 2D plans and 3D visualisations that balance beauty, budget and the way you actually live outdoors.</p>
        <a href="#contact" class="service-card__link">Plan my landscape
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M13.2 5.3a1 1 0 0 1 1.4 0l6 6a1 1 0 0 1 0 1.4l-6 6a1 1 0 0 1-1.4-1.4L17.6 13H4a1 1 0 1 1 0-2h13.6l-4.4-4.3a1 1 0 0 1 0-1.4Z"/></svg>
        </a>
      </article>

      <article class="service-card reveal" data-delay="2">
        <div class="service-card__icon" aria-hidden="true">
          <svg viewBox="0 0 24 24"><path d="M20.6 3.4a1 1 0 0 0-1-.25C13.3 4.9 9.3 8.4 8 13.2l-1.3-1.3a1 1 0 0 0-1.4 1.4l2 2-2.9 2.9a1 1 0 1 0 1.4 1.4L8.7 16.7l2 2a1 1 0 1 0 1.4-1.4L10.8 16c4.8-1.3 8.3-5.3 10-11.6a1 1 0 0 0-.2-1Z"/></svg>
        </div>
        <h3>Garden &amp; Lawn Care</h3>
        <p>Scheduled mowing, edging, weeding, fertilising and seasonal clean-ups that keep your grounds pristine all year.</p>
        <a href="#contact" class="service-card__link">Book maintenance
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M13.2 5.3a1 1 0 0 1 1.4 0l6 6a1 1 0 0 1 0 1.4l-6 6a1 1 0 0 1-1.4-1.4L17.6 13H4a1 1 0 1 1 0-2h13.6l-4.4-4.3a1 1 0 0 1 0-1.4Z"/></svg>
        </a>
      </article>

      <article class="service-card reveal" data-delay="3">
        <div class="service-card__icon" aria-hidden="true">
          <svg viewBox="0 0 24 24"><path d="M3 9h18v9a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V9Zm2-5h14a2 2 0 0 1 2 2v1H3V6a2 2 0 0 1 2-2Zm3 10v4h2v-4H8Zm4 0v4h2v-4h-2Z"/></svg>
        </div>
        <h3>Hardscaping &amp; Patios</h3>
        <p>Paver patios, retaining walls, walkways, decking and fire pits engineered to look stunning and last decades.</p>
        <a href="#contact" class="service-card__link">Design my patio
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M13.2 5.3a1 1 0 0 1 1.4 0l6 6a1 1 0 0 1 0 1.4l-6 6a1 1 0 0 1-1.4-1.4L17.6 13H4a1 1 0 1 1 0-2h13.6l-4.4-4.3a1 1 0 0 1 0-1.4Z"/></svg>
        </a>
      </article>

      <article class="service-card reveal" data-delay="1">
        <div class="service-card__icon" aria-hidden="true">
          <svg viewBox="0 0 24 24"><path d="M12 2c3.6 3 5.5 6.2 5.5 9.6A5.5 5.5 0 0 1 12 17.1a5.5 5.5 0 0 1-5.5-5.5C6.5 8.2 8.4 5 12 2Zm0 17.5c1.4 0 2.7-.4 3.8-1.1A5.5 5.5 0 0 1 12 21a5.5 5.5 0 0 1-3.8-2.6c1.1.7 2.4 1.1 3.8 1.1Z"/></svg>
        </div>
        <h3>Irrigation &amp; Drainage</h3>
        <p>Smart sprinkler systems, drip lines and drainage solutions that save water and protect your plants and foundation.</p>
        <a href="#contact" class="service-card__link">Upgrade my system
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M13.2 5.3a1 1 0 0 1 1.4 0l6 6a1 1 0 0 1 0 1.4l-6 6a1 1 0 0 1-1.4-1.4L17.6 13H4a1 1 0 1 1 0-2h13.6l-4.4-4.3a1 1 0 0 1 0-1.4Z"/></svg>
        </a>
      </article>

      <article class="service-card reveal" data-delay="2">
        <div class="service-card__icon" aria-hidden="true">
          <svg viewBox="0 0 24 24"><path d="M12 3a1 1 0 0 1 1 1v3.2c2.8.8 5 3 5.8 5.8H21a1 1 0 1 1 0 2h-2.2A7 7 0 0 1 13 20.8V22a1 1 0 1 1-2 0v-1.2a7 7 0 0 1-5.8-5.8H3a1 1 0 1 1 0-2h2.2A7 7 0 0 1 11 7.2V4a1 1 0 0 1 1-1Zm0 6a4 4 0 1 0 0 8 4 4 0 0 0 0-8Z"/></svg>
        </div>
        <h3>Tree &amp; Shrub Trimming</h3>
        <p>Expert pruning, shaping and removal by certified arborists — safer trees, healthier growth, better views.</p>
        <a href="#contact" class="service-card__link">Schedule pruning
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M13.2 5.3a1 1 0 0 1 1.4 0l6 6a1 1 0 0 1 0 1.4l-6 6a1 1 0 0 1-1.4-1.4L17.6 13H4a1 1 0 1 1 0-2h13.6l-4.4-4.3a1 1 0 0 1 0-1.4Z"/></svg>
        </a>
      </article>

      <article class="service-card reveal" data-delay="3">
        <div class="service-card__icon" aria-hidden="true">
          <svg viewBox="0 0 24 24"><path d="M12 2 3 6.5v4h18v-4L12 2Zm-7 10v7.5a1 1 0 0 0 1 1h4V12H5Zm8 0v8.5h4a1 1 0 0 0 1-1V12h-5ZM2 20a1 1 0 1 0 0 2h20a1 1 0 1 0 0-2H2Z"/></svg>
        </div>
        <h3>Outdoor Lighting</h3>
        <p>Low-voltage path, accent and security lighting that extends your evenings and showcases your best features.</p>
        <a href="#contact" class="service-card__link">Light my yard
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M13.2 5.3a1 1 0 0 1 1.4 0l6 6a1 1 0 0 1 0 1.4l-6 6a1 1 0 0 1-1.4-1.4L17.6 13H4a1 1 0 1 1 0-2h13.6l-4.4-4.3a1 1 0 0 1 0-1.4Z"/></svg>
        </a>
      </article>

    </div>
  </div>
</section>

<!-- ============================ ABOUT ============================ -->
<section class="section section--sage" id="about">
  <div class="container">
    <div class="about">

      <div class="about__media reveal">
        <img src="https://images.unsplash.com/photo-1416879595882-3373a0480b5b?auto=format&fit=crop&w=900&q=80"
             alt="Landscaper planting and tending a garden bed" loading="lazy">
        <div class="about__tag">
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 2 15 9l7 .6-5.3 4.6L18.3 21 12 17.3 5.7 21l1.6-6.8L2 9.6 9 9 12 2Z"/></svg>
          <div>
            <strong>Award-Winning Team</strong>
            <span>Local &amp; family owned</span>
          </div>
        </div>
      </div>

      <div class="about__content reveal" data-delay="1">
        <span class="eyebrow">Who We Are</span>
        <h2>Rooted in Craft,<br>Grown on Trust</h2>
        <p>
          Kimscapes Best Landscaping Services began as a two-person crew with one
          borrowed mower and a simple belief: outdoor spaces should feel as good
          as they look. Fifteen years later, we're a full-service landscaping team
          trusted by hundreds of homeowners and businesses.
        </p>

        <ul class="about__list">
          <li>
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 2a10 10 0 1 0 0 20 10 10 0 0 0 0-20Zm4.7 7.7-5.4 5.4a1 1 0 0 1-1.4 0L7.3 12.5a1 1 0 0 1 1.4-1.4l1.9 1.9 4.7-4.7a1 1 0 1 1 1.4 1.4Z"/></svg>
            <div>
              <strong>Licensed &amp; Fully Insured</strong>
              <p>Complete peace of mind on every project, big or small.</p>
            </div>
          </li>
          <li>
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 2a10 10 0 1 0 0 20 10 10 0 0 0 0-20Zm4.7 7.7-5.4 5.4a1 1 0 0 1-1.4 0L7.3 12.5a1 1 0 0 1 1.4-1.4l1.9 1.9 4.7-4.7a1 1 0 1 1 1.4 1.4Z"/></svg>
            <div>
              <strong>Fixed, Transparent Pricing</strong>
              <p>Detailed written quotes — no surprises when the invoice arrives.</p>
            </div>
          </li>
          <li>
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 2a10 10 0 1 0 0 20 10 10 0 0 0 0-20Zm4.7 7.7-5.4 5.4a1 1 0 0 1-1.4 0L7.3 12.5a1 1 0 0 1 1.4-1.4l1.9 1.9 4.7-4.7a1 1 0 1 1 1.4 1.4Z"/></svg>
            <div>
              <strong>Satisfaction Guarantee</strong>
              <p>If it isn't right, we come back and fix it. That's the promise.</p>
            </div>
          </li>
        </ul>

        <a href="#contact" class="btn btn--primary">Start Your Project</a>
      </div>

    </div>
  </div>
</section>

<!-- ============================ GALLERY ============================ -->
<section class="section" id="gallery">
  <div class="container">
    <div class="section-head center reveal">
      <span class="eyebrow">Our Portfolio</span>
      <h2>Recent Transformations</h2>
      <p>A look at some of the outdoor spaces we've designed, built and cared for.</p>
    </div>

    <div class="gallery-grid reveal">
      <figure class="gallery-item">
        <img src="https://images.unsplash.com/photo-1558904541-efa843a96f01?auto=format&fit=crop&w=1000&q=80"
             alt="Landscaped garden with stone pathway" loading="lazy">
        <figcaption>Garden Pathway<span>Design &amp; Build</span></figcaption>
      </figure>

      <figure class="gallery-item">
        <img src="https://images.unsplash.com/photo-1585320806297-9794b3e4eeae?auto=format&fit=crop&w=700&q=80"
             alt="Freshly mowed striped lawn" loading="lazy">
        <figcaption>Lawn Renovation<span>Maintenance</span></figcaption>
      </figure>

      <figure class="gallery-item">
        <img src="https://images.unsplash.com/photo-1600240644455-3edc55c375fe?auto=format&fit=crop&w=700&q=80"
             alt="Lush flower and shrub planting" loading="lazy">
        <figcaption>Planting Beds<span>Softscaping</span></figcaption>
      </figure>

      <figure class="gallery-item">
        <img src="https://images.unsplash.com/photo-1591857177580-dc82b9ac4e1e?auto=format&fit=crop&w=700&q=80"
             alt="Backyard patio with seating" loading="lazy">
        <figcaption>Patio Retreat<span>Hardscaping</span></figcaption>
      </figure>

      <figure class="gallery-item">
        <img src="https://images.unsplash.com/photo-1584479898061-15742e14f50d?auto=format&fit=crop&w=700&q=80"
             alt="Greenhouse with potted plants" loading="lazy">
        <figcaption>Nursery Selection<span>Plant Sourcing</span></figcaption>
      </figure>

      <figure class="gallery-item">
        <img src="https://images.unsplash.com/photo-1416879595882-3373a0480b5b?auto=format&fit=crop&w=700&q=80"
             alt="Gardener planting new greenery" loading="lazy">
        <figcaption>Seasonal Care<span>Maintenance</span></figcaption>
      </figure>
    </div>
  </div>
</section>

<!-- ============================ TESTIMONIALS ============================ -->
<section class="section section--sage" id="testimonials">
  <div class="container">
    <div class="section-head center reveal">
      <span class="eyebrow">Client Love</span>
      <h2>What Our Clients Say</h2>
      <p>Real feedback from homeowners and businesses we've worked with.</p>
    </div>

    <div class="testimonials-grid">

      <article class="testimonial reveal" data-delay="1">
        <div class="stars" aria-label="5 out of 5 stars">
          <svg viewBox="0 0 24 24"><path d="M12 2l3 7 7 .6-5.3 4.6L18.3 21 12 17.3 5.7 21l1.6-6.8L2 9.6 9 9 12 2Z"/></svg>
          <svg viewBox="0 0 24 24"><path d="M12 2l3 7 7 .6-5.3 4.6L18.3 21 12 17.3 5.7 21l1.6-6.8L2 9.6 9 9 12 2Z"/></svg>
          <svg viewBox="0 0 24 24"><path d="M12 2l3 7 7 .6-5.3 4.6L18.3 21 12 17.3 5.7 21l1.6-6.8L2 9.6 9 9 12 2Z"/></svg>
          <svg viewBox="0 0 24 24"><path d="M12 2l3 7 7 .6-5.3 4.6L18.3 21 12 17.3 5.7 21l1.6-6.8L2 9.6 9 9 12 2Z"/></svg>
          <svg viewBox="0 0 24 24"><path d="M12 2l3 7 7 .6-5.3 4.6L18.3 21 12 17.3 5.7 21l1.6-6.8L2 9.6 9 9 12 2Z"/></svg>
        </div>
        <blockquote>“Our backyard was a muddy patch of dirt. Kimscapes turned it into the space we live in every single evening. The crew was on time, tidy, and genuinely cared about the details.”</blockquote>
        <div class="testimonial__author">
          <div class="avatar" aria-hidden="true">AM</div>
          <div><strong>Amanda M.</strong><span>Full Yard Renovation</span></div>
        </div>
      </article>

      <article class="testimonial reveal" data-delay="2">
        <div class="stars" aria-label="5 out of 5 stars">
          <svg viewBox="0 0 24 24"><path d="M12 2l3 7 7 .6-5.3 4.6L18.3 21 12 17.3 5.7 21l1.6-6.8L2 9.6 9 9 12 2Z"/></svg>
          <svg viewBox="0 0 24 24"><path d="M12 2l3 7 7 .6-5.3 4.6L18.3 21 12 17.3 5.7 21l1.6-6.8L2 9.6 9 9 12 2Z"/></svg>
          <svg viewBox="0 0 24 24"><path d="M12 2l3 7 7 .6-5.3 4.6L18.3 21 12 17.3 5.7 21l1.6-6.8L2 9.6 9 9 12 2Z"/></svg>
          <svg viewBox="0 0 24 24"><path d="M12 2l3 7 7 .6-5.3 4.6L18.3 21 12 17.3 5.7 21l1.6-6.8L2 9.6 9 9 12 2Z"/></svg>
          <svg viewBox="0 0 24 24"><path d="M12 2l3 7 7 .6-5.3 4.6L18.3 21 12 17.3 5.7 21l1.6-6.8L2 9.6 9 9 12 2Z"/></svg>
        </div>
        <blockquote>“We manage six commercial properties and Kimscapes handles all of them. Same crew, same standard, every visit. Their maintenance schedule is something we simply never have to worry about.”</blockquote>
        <div class="testimonial__author">
          <div class="avatar" aria-hidden="true">DR</div>
          <div><strong>Daniel R.</strong><span>Property Manager</span></div>
        </div>
      </article>

      <article class="testimonial reveal" data-delay="3">
        <div class="stars" aria-label="5 out of 5 stars">
          <svg viewBox="0 0 24 24"><path d="M12 2l3 7 7 .6-5.3 4.6L18.3 21 12 17.3 5.7 21l1.6-6.8L2 9.6 9 9 12 2Z"/></svg>
          <svg viewBox="0 0 24 24"><path d="M12 2l3 7 7 .6-5.3 4.6L18.3 21 12 17.3 5.7 21l1.6-6.8L2 9.6 9 9 12 2Z"/></svg>
          <svg viewBox="0 0 24 24"><path d="M12 2l3 7 7 .6-5.3 4.6L18.3 21 12 17.3 5.7 21l1.6-6.8L2 9.6 9 9 12 2Z"/></svg>
          <svg viewBox="0 0 24 24"><path d="M12 2l3 7 7 .6-5.3 4.6L18.3 21 12 17.3 5.7 21l1.6-6.8L2 9.6 9 9 12 2Z"/></svg>
          <svg viewBox="0 0 24 24"><path d="M12 2l3 7 7 .6-5.3 4.6L18.3 21 12 17.3 5.7 21l1.6-6.8L2 9.6 9 9 12 2Z"/></svg>
        </div>
        <blockquote>“The irrigation install cut our water bill by nearly a third and the lawn has never looked better. Fair quote, clear communication, zero mess left behind.”</blockquote>
        <div class="testimonial__author">
          <div class="avatar" aria-hidden="true">SK</div>
          <div><strong>Sarah K.</strong><span>Irrigation Upgrade</span></div>
        </div>
      </article>

    </div>
  </div>
</section>

<!-- ============================ CTA BANNER ============================ -->
<section class="section" style="padding-top:0">
  <div class="container">
    <div class="cta-banner reveal">
      <h2>Ready to Love Your Yard Again?</h2>
      <p>Book a free, no-obligation on-site consultation. We'll walk your property, listen to your ideas and send a clear written quote within 48 hours.</p>
      <a href="#contact" class="btn btn--primary">Request Your Free Quote</a>
    </div>
  </div>
</section>

<!-- ============================ CONTACT ============================ -->
<section class="section" id="contact" style="padding-top:0">
  <div class="container">
    <div class="contact">

      <div class="contact__left reveal">
        <span class="eyebrow">Get In Touch</span>
        <h2>Let's Talk About<br>Your Outdoor Space</h2>
        <p style="margin-top:14px">
          Tell us what you have in mind. Whether it's a single garden bed or a
          complete property overhaul, we'll get back to you within one business day.
        </p>

        <div class="contact__info">
          <div class="contact__item">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M6.6 10.8c1.4 2.8 3.8 5.2 6.6 6.6l2.2-2.2a1 1 0 0 1 1-.25c1.1.36 2.3.55 3.6.55a1 1 0 0 1 1 1V20a1 1 0 0 1-1 1A17 17 0 0 1 3 4a1 1 0 0 1 1-1h3.5a1 1 0 0 1 1 1c0 1.25.2 2.45.55 3.6a1 1 0 0 1-.25 1l-2.2 2.2Z"/></svg>
            <div>
              <strong>Phone</strong>
              <a href="tel:+15551234567">(555) 123-4567</a>
            </div>
          </div>

          <div class="contact__item">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3 5h18a1 1 0 0 1 1 1v12a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V6a1 1 0 0 1 1-1Zm9 7.2L4.4 6.9v10.2h15.2V6.9L12 12.2Zm0-2.3 7.3-3.9H4.7L12 9.9Z"/></svg>
            <div>
              <strong>Email</strong>
              <a href="mailto:hello@kimscapes.com">hello@kimscapes.com</a>
            </div>
          </div>

          <div class="contact__item">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 2a8 8 0 0 0-8 8c0 5.4 7 11.5 7.3 11.8a1 1 0 0 0 1.4 0C13 21.5 20 15.4 20 10a8 8 0 0 0-8-8Zm0 11a3 3 0 1 1 0-6 3 3 0 0 1 0 6Z"/></svg>
            <div>
              <strong>Service Area</strong>
              <p>Greater Metro Area &amp; Surrounding Suburbs</p>
            </div>
          </div>

          <div class="contact__item">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 2a10 10 0 1 0 0 20 10 10 0 0 0 0-20Zm1 5v5.4l4 2.4-.9 1.6-5.1-3V7h2Z"/></svg>
            <div>
              <strong>Hours</strong>
              <p>Mon – Sat: 7:00 AM – 6:00 PM</p>
            </div>
          </div>
        </div>
      </div>

      <div class="form-card reveal" data-delay="1">
        <div class="form-success" id="formSuccess" role="status" aria-live="polite">
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 2a10 10 0 1 0 0 20 10 10 0 0 0 0-20Zm4.7 7.7-5.4 5.4a1 1 0 0 1-1.4 0L7.3 12.5a1 1 0 0 1 1.4-1.4l1.9 1.9 4.7-4.7a1 1 0 1 1 1.4 1.4Z"/></svg>
          <span>Thanks! Your request has been sent — we'll reply within one business day.</span>
        </div>

        <form id="quoteForm" novalidate>
          <div class="form-row">
            <div class="field">
              <label for="name">Full Name</label>
              <input type="text" id="name" name="name" placeholder="Jane Doe" required>
              <span class="err">Please enter your name.</span>
            </div>
            <div class="field">
              <label for="phone">Phone</label>
              <input type="tel" id="phone" name="phone" placeholder="(555) 000-0000" required>
              <span class="err">Please enter a valid phone number.</span>
            </div>
          </div>

          <div class="field">
            <label for="email">Email Address</label>
            <input type="email" id="email" name="email" placeholder="jane@example.com" required>
            <span class="err">Please enter a valid email address.</span>
          </div>

          <div class="field">
            <label for="service">Service Needed</label>
            <select id="service" name="service" required>
              <option value="">Select a service…</option>
              <option>Landscape Design</option>
              <option>Garden &amp; Lawn Care</option>
              <option>Hardscaping &amp; Patios</option>
              <option>Irrigation &amp; Drainage</option>
              <option>Tree &amp; Shrub Trimming</option>
              <option>Outdoor Lighting</option>
              <option>Something else</option>
            </select>
            <span class="err">Please choose a service.</span>
          </div>

          <div class="field">
            <label for="message">Project Details</label>
            <textarea id="message" name="message" placeholder="Tell us about your space, your goals, and your rough budget…" required></textarea>
            <span class="err">Please tell us a little about your project.</span>
          </div>

          <button type="submit" class="btn btn--primary" style="width:100%">
            Send My Request
            <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M13.2 5.3a1 1 0 0 1 1.4 0l6 6a1 1 0 0 1 0 1.4l-6 6a1 1 0 0 1-1.4-1.4L17.6 13H4a1 1 0 1 1 0-2h13.6l-4.4-4.3a1 1 0 0 1 0-1.4Z"/></svg>
          </button>
          <p class="form-note">We never share your information. No spam, ever.</p>
        </form>
      </div>

    </div>
  </div>
</section>

</main>

<!-- ============================ FOOTER ============================ -->
<footer class="site-footer">
  <div class="container">
    <div class="footer-grid">

      <div class="footer-about">
        <a href="#home" class="logo">
          <span class="logo__mark" aria-hidden="true">
            <svg viewBox="0 0 24 24"><path d="M12 22c-.6 0-1-.4-1-1v-6.2C6.6 14.2 3.5 10.7 3 6.1c0-.5.4-.9.9-.9 4.6.3 8.2 3.3 9 7.5.9-4.2 4.5-7.2 9.1-7.5.5 0 .9.4.9.9-.5 4.6-3.6 8.1-8 8.7V21c0 .6-.4 1-.9 1Z"/></svg>
          </span>
          <span class="logo__text">
            <strong>Kimscapes</strong>
            <span>Best Landscaping</span>
          </span>
        </a>
        <p>
          Designing, building and maintaining beautiful outdoor spaces since 2009.
          Licensed, insured and proudly local.
        </p>
        <div class="socials">
          <a href="#" aria-label="Facebook">
            <svg viewBox="0 0 24 24"><path d="M13.5 22v-8h2.7l.4-3.1h-3.1V8.9c0-.9.25-1.5 1.55-1.5H16.7V4.6c-.3 0-1.3-.1-2.5-.1-2.5 0-4.2 1.5-4.2 4.3v2.1H7.3V14h2.7v8h3.5Z"/></svg>
          </a>
          <a href="#" aria-label="Instagram">
            <svg viewBox="0 0 24 24"><path d="M12 2.2c3.2 0 3.6 0 4.85.07 1.17.05 1.97.24 2.66.51.72.28 1.3.65 1.88 1.23a5 5 0 0 1 1.23 1.88c.27.69.46 1.49.51 2.66.06 1.25.07 1.65.07 4.85s0 3.6-.07 4.85c-.05 1.17-.24 1.97-.51 2.66a5 5 0 0 1-1.23 1.88 5 5 0 0 1-1.88 1.23c-.69.27-1.49.46-2.66.51-1.25.06-1.65.07-4.85.07s-3.6 0-4.85-.07c-1.17-.05-1.97-.24-2.66-.51a5 5 0 0 1-1.88-1.23 5 5 0 0 1-1.23-1.88c-.27-.69-.46-1.49-.51-2.66C2.2 15.6 2.2 15.2 2.2 12s0-3.6.07-4.85c.05-1.17.24-1.97.51-2.66A5 5 0 0 1 4.01 2.6 5 5 0 0 1 5.89 1.37c.69-.27 1.49-.46 2.66-.51C9.8 2.2 10.2 2.2 12 2.2Zm0 1.8c-3.15 0-3.5 0-4.73.07-1.14.05-1.76.24-2.17.4-.55.21-.94.47-1.35.88-.41.41-.67.8-.88 1.35-.16.41-.35 1.03-.4 2.17C2.4 10.1 2.4 10.45 2.4 12s0 1.9.07 3.13c.05 1.14.24 1.76.4 2.17.21.55.47.94.88 1.35.41.41.8.67 1.35.88.41.16 1.03.35 2.17.4 1.23.07 1.58.07 4.73.07s3.5 0 4.73-.07c1.14-.05 1.76-.24 2.17-.4.55-.21.94-.47 1.35-.88.41-.41.67-.8.88-1.35.16-.41.35-1.03.4-2.17.07-1.23.07-1.58.07-3.13s0-1.9-.07-3.13c-.05-1.14-.24-1.76-.4-2.17a3.6 3.6 0 0 0-.88-1.35 3.6 3.6 0 0 0-1.35-.88c-.41-.16-1.03-.35-2.17-.4C15.5 4 15.15 4 12 4Zm0 3.1a4.9 4.9 0 1 1 0 9.8 4.9 4.9 0 0 1 0-9.8Zm0 8.08a3.18 3.18 0 1 0 0-6.36 3.18 3.18 0 0 0 0 6.36Zm6.24-8.28a1.14 1.14 0 1 1-2.28 0 1.14 1.14 0 0 1 2.28 0Z"/></svg>
          </a>
          <a href="#" aria-label="Google Business">
            <svg viewBox="0 0 24 24"><path d="M21.6 12.2c0-.7-.06-1.35-.18-2H12v3.8h5.4a4.6 4.6 0 0 1-2 3v2.5h3.2c1.9-1.75 3-4.3 3-7.3ZM12 22c2.7 0 4.95-.9 6.6-2.4l-3.2-2.5c-.9.6-2.05.95-3.4.95-2.6 0-4.8-1.75-5.6-4.1H3.1v2.6A10 10 0 0 0 12 22ZM6.4 13.95a6 6 0 0 1 0-3.9V7.45H3.1a10 10 0 0 0 0 9.1l3.3-2.6ZM12 6c1.47 0 2.8.5 3.83 1.5l2.85-2.85A10 10 0 0 0 3.1 7.45l3.3 2.6C7.2 7.7 9.4 6 12 6Z"/></svg>
          </a>
        </div>
      </div>

      <div class="footer-col">
        <h4>Services</h4>
        <ul>
          <li><a href="#services">Landscape Design</a></li>
          <li><a href="#services">Garden &amp; Lawn Care</a></li>
          <li><a href="#services">Hardscaping</a></li>
          <li><a href="#services">Irrigation</a></li>
          <li><a href="#services">Outdoor Lighting</a></li>
        </ul>
      </div>

      <div class="footer-col">
        <h4>Company</h4>
        <ul>
          <li><a href="#about">About Us</a></li>
          <li><a href="#gallery">Our Work</a></li>
          <li><a href="#testimonials">Reviews</a></li>
          <li><a href="#contact">Contact</a></li>
          <li><a href="#contact">Careers</a></li>
        </ul>
      </div>

      <div class="footer-col">
        <h4>Contact</h4>
        <ul>
          <li><a href="tel:+15551234567">(555) 123-4567</a></li>
          <li><a href="mailto:hello@kimscapes.com">hello@kimscapes.com</a></li>
          <li>Mon – Sat: 7 AM – 6 PM</li>
          <li>Greater Metro Area</li>
        </ul>
      </div>

    </div>

    <div class="footer-bottom">
      <p>&copy; <span id="year">2025</span> Kimscapes Best Landscaping Services. All rights reserved.</p>
      <p><a href="#">Privacy Policy</a> &nbsp;·&nbsp; <a href="#">Terms of Service</a></p>
    </div>
  </div>
</footer>

<!-- ============================ BACK TO TOP ============================ -->
<button class="to-top" id="toTop" aria-label="Back to top">
  <svg viewBox="0 0 24 24"><path d="M12 4a1 1 0 0 1 .7.3l7 7a1 1 0 0 1-1.4 1.4L13 7.4V20a1 1 0 1 1-2 0V7.4l-5.3 5.3a1 1 0 0 1-1.4-1.4l7-7A1 1 0 0 1 12 4Z"/></svg>
</button>

<!-- ============================ SCRIPTS ============================ -->
<script>
(function () {
  'use strict';

  /* ---------- 1. Sticky header + back-to-top ---------- */
  const header = document.getElementById('header');
  const toTop  = document.getElementById('toTop');

  function onScroll() {
    const y = window.scrollY;
    header.classList.toggle('scrolled', y > 40);
    toTop.classList.toggle('show', y > 600);
  }
  window.addEventListener('scroll', onScroll, { passive: true });
  onScroll();

  toTop.addEventListener('click', function () {
    window.scrollTo({ top: 0, behavior: 'smooth' });
  });

  /* ---------- 2. Mobile navigation ---------- */
  const navToggle = document.getElementById('navToggle');
  const navList   = document.getElementById('navList');

  navToggle.addEventListener('click', function () {
    const open = navList.classList.toggle('open');
    navToggle.classList.toggle('open', open);
    navToggle.setAttribute('aria-expanded', String(open));
    document.body.style.overflow = open ? 'hidden' : '';
  });

  function closeNav() {
    navList.classList.remove('open');
    navToggle.classList.remove('open');
    navToggle.setAttribute('aria-expanded', 'false');
    document.body.style.overflow = '';
  }
  navList.querySelectorAll('a').forEach(function (a) {
    a.addEventListener('click', closeNav);
  });
  window.addEventListener('resize', function () {
    if (window.innerWidth > 860) closeNav();
  });

  /* ---------- 3. Scroll reveal ---------- */
  const revealEls = document.querySelectorAll('.reveal');

  if ('IntersectionObserver' in window) {
    const revealObserver = new IntersectionObserver(function (entries) {
      entries.forEach(function (entry) {
        if (entry.isIntersecting) {
          entry.target.classList.add('in');
          revealObserver.unobserve(entry.target);
        }
      });
    }, { threshold: 0.12, rootMargin: '0px 0px -60px 0px' });

    revealEls.forEach(function (el) { revealObserver.observe(el); });
  } else {
    revealEls.forEach(function (el) { el.classList.add('in'); });
  }

  /* ---------- 4. Active nav link on scroll ---------- */
  const sections = document.querySelectorAll('section[id]');
  const navLinks = document.querySelectorAll('.nav-list a');

  if ('IntersectionObserver' in window) {
    const spyObserver = new IntersectionObserver(function (entries) {
      entries.forEach(function (entry) {
        if (!entry.isIntersecting) return;
        const id = entry.target.getAttribute('id');
        navLinks.forEach(function (link) {
          link.classList.toggle('active', link.getAttribute('href') === '#' + id);
        });
      });
    }, { threshold: 0.4, rootMargin: '-90px 0px -50% 0px' });

    sections.forEach(function (s) { spyObserver.observe(s); });
  }

  /* ---------- 5. Contact form validation ---------- */
  const form    = document.getElementById('quoteForm');
  const success = document.getElementById('formSuccess');

  const emailRe = /^[^\s@]+@[^\s@]+\.[a-zA-Z]{2,}$/;
  const phoneRe = /^[+()\d\s\-.]{7,20}$/;

  function setError(field, hasError) {
    field.closest('.field').classList.toggle('error', hasError);
  }

  function validateField(input) {
    const value = input.value.trim();
    let invalid = false;

    if (input.type === 'email') {
      invalid = !emailRe.test(value);
    } else if (input.type === 'tel') {
      invalid = !phoneRe.test(value);
    } else if (input.tagName === 'SELECT') {
      invalid = value === '';
    } else {
      invalid = value.length < 2;
    }

    setError(input, invalid);
    return !invalid;
  }

  form.querySelectorAll('input, select, textarea').forEach(function (input) {
    input.addEventListener('blur', function () { validateField(input); });
    input.addEventListener('input', function () {
      if (input.closest('.field').classList.contains('error')) validateField(input);
    });
  });

  form.addEventListener('submit', function (e) {
    e.preventDefault();

    let valid = true;
    form.querySelectorAll('input, select, textarea').forEach(function (input) {
      if (!validateField(input)) valid = false;
    });

    if (!valid) {
      const firstError = form.querySelector('.field.error input, .field.error select, .field.error textarea');
      if (firstError) firstError.focus();
      return;
    }

    /* ---------------------------------------------------------
       DEMO ONLY — no backend attached.
       To go live, replace this block with one of:

       A) Formspree:
          fetch('https://formspree.io/f/YOUR_ID', {
            method: 'POST',
            headers: { 'Accept': 'application/json' },
            body: new FormData(form)
          })

       B) Netlify Forms:
          <form name="quote" method="POST" data-netlify="true">
          ...then just let the browser submit normally.

       C) Your own API endpoint via fetch().
       --------------------------------------------------------- */

    const btn = form.querySelector('button[type="submit"]');
    const original = btn.innerHTML;
    btn.disabled = true;
    btn.innerHTML = 'Sending…';

    setTimeout(function () {
      form.reset();
      btn.disabled = false;
      btn.innerHTML = original;
      success.classList.add('show');
      success.scrollIntoView({ behavior: 'smooth', block: 'center' });
      setTimeout(function () { success.classList.remove('show'); }, 8000);
    }, 900);
  });

  /* ---------- 6. Image fallback ---------- */
  document.querySelectorAll('img').forEach(function (img) {
    img.addEventListener('error', function () {
      img.classList.add('img-fallback');
      img.style.objectFit = 'cover';
    });
  });

  /* ---------- 7. Auto year ---------- */
  document.getElementById('year').textContent = new Date().getFullYear();

})();
</script>

</body>
</html>
