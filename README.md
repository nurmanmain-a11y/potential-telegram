<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>XI TKJ 2 — SMK Walisongo 2 Gempol 🌌</title>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Rajdhani:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<style>
/* ════════════════════════════════════════════
   ROOT & RESET
════════════════════════════════════════════ */
:root {
  --bg:        #03000f;
  --bg2:       #07021a;
  --purple:    #7c3aed;
  --violet:    #a78bfa;
  --cyan:      #22d3ee;
  --pink:      #ec4899;
  --gold:      #f59e0b;
  --white:     #e8eeff;
  --dim:       rgba(232,238,255,0.45);
  --card:      rgba(255,255,255,0.04);
  --border:    rgba(167,139,250,0.22);
  --glow-p:    rgba(124,58,237,0.5);
  --glow-c:    rgba(34,211,238,0.5);
}
*, *::before, *::after { margin:0; padding:0; box-sizing:border-box; }
html { scroll-behavior:smooth; }
body {
  background: var(--bg);
  color: var(--white);
  font-family: 'Rajdhani', sans-serif;
  font-weight: 400;
  overflow-x: hidden;
  cursor: default;
}
::-webkit-scrollbar { width:5px; }
::-webkit-scrollbar-track { background:var(--bg); }
::-webkit-scrollbar-thumb { background:rgba(124,58,237,.5); border-radius:99px; }

/* ════════════════════════════════════════════
   CANVAS STARFIELD (fixed, full-screen)
════════════════════════════════════════════ */
#canvas-stars {
  position: fixed;
  inset: 0;
  z-index: 0;
  pointer-events: none;
}

/* ════════════════════════════════════════════
   NEBULA BLOBS
════════════════════════════════════════════ */
.neb {
  position: fixed;
  border-radius: 50%;
  filter: blur(130px);
  pointer-events: none;
  z-index: 0;
}
.neb-a { width:650px; height:650px; background:#5b21b6; opacity:.13; top:-180px; left:-180px;
          animation: nd 22s ease-in-out infinite alternate; }
.neb-b { width:550px; height:550px; background:#0e7490; opacity:.12; bottom:-150px; right:-150px;
          animation: nd 18s ease-in-out infinite alternate-reverse; }
.neb-c { width:380px; height:380px; background:#9d174d; opacity:.10; top:45%; left:55%;
          animation: nd 14s ease-in-out infinite alternate; }
@keyframes nd {
  0%   { transform: translate(0,0) scale(1); }
  100% { transform: translate(50px,35px) scale(1.1); }
}

/* ════════════════════════════════════════════
   WRAPPER
════════════════════════════════════════════ */
.page { position:relative; z-index:1; }

/* ════════════════════════════════════════════
   HERO
════════════════════════════════════════════ */
.hero {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 60px 20px 80px;
  position: relative;
}

.hero-eyebrow {
  font-family: 'Orbitron', sans-serif;
  font-size: .65rem;
  letter-spacing: .5em;
  color: var(--cyan);
  text-transform: uppercase;
  border: 1px solid rgba(34,211,238,.3);
  padding: 6px 22px;
  border-radius: 999px;
  margin-bottom: 32px;
  background: rgba(34,211,238,.06);
  animation: fadeUp .8s .2s both;
}

.hero-school {
  font-family: 'Orbitron', sans-serif;
  font-size: clamp(.9rem, 2.5vw, 1.15rem);
  font-weight: 700;
  letter-spacing: .25em;
  color: var(--dim);
  text-transform: uppercase;
  margin-bottom: 14px;
  animation: fadeUp .8s .35s both;
}

.hero-class {
  font-family: 'Orbitron', sans-serif;
  font-size: clamp(3.8rem, 16vw, 10rem);
  font-weight: 900;
  line-height: .95;
  letter-spacing: .04em;
  background: linear-gradient(130deg, #fff 0%, #a78bfa 35%, #22d3ee 70%, #ec4899 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  filter: drop-shadow(0 0 50px rgba(167,139,250,.6));
  animation: fadeUp .8s .5s both, heroPulse 5s 1.3s ease-in-out infinite alternate;
}
@keyframes heroPulse {
  from { filter: drop-shadow(0 0 35px rgba(167,139,250,.5)); }
  to   { filter: drop-shadow(0 0 70px rgba(34,211,238,.7)); }
}

.hero-sub {
  font-size: clamp(1rem, 2.5vw, 1.3rem);
  font-weight: 500;
  color: var(--dim);
  letter-spacing: .2em;
  text-transform: uppercase;
  margin-top: 18px;
  animation: fadeUp .8s .7s both;
}

.hero-divider {
  display: flex;
  align-items: center;
  gap: 16px;
  margin: 40px auto 0;
  animation: fadeUp .8s .9s both;
}
.hero-divider i { font-size: 1.4rem; animation: twink 2.4s infinite alternate; }
.hero-divider i:nth-child(2) { animation-delay:.5s; font-size:1rem; }
.hero-divider i:nth-child(3) { animation-delay:1s; }
.hero-divider::before, .hero-divider::after {
  content:''; flex:1; width:100px; height:1px;
  background: linear-gradient(90deg, transparent, rgba(167,139,250,.6), transparent);
}
@keyframes twink { from{opacity:.3;transform:scale(.8);} to{opacity:1;transform:scale(1.15);} }

.scroll-hint {
  position: absolute;
  bottom: 30px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  color: rgba(232,238,255,.25);
  font-size: .7rem;
  letter-spacing: .2em;
  text-transform: uppercase;
  animation: bounceY 2s infinite;
}
.scroll-hint::after {
  content: '↓';
  font-size: 1.1rem;
}
@keyframes bounceY {
  0%,100%{transform:translateX(-50%) translateY(0);}
  50%{transform:translateX(-50%) translateY(8px);}
}

@keyframes fadeUp {
  from { opacity:0; transform:translateY(28px); }
  to   { opacity:1; transform:translateY(0); }
}

/* ════════════════════════════════════════════
   SECTION SHARED
════════════════════════════════════════════ */
.section { padding: 80px 20px; position:relative; }
.section-inner { max-width: 1280px; margin: 0 auto; }

.sec-label {
  font-family: 'Orbitron', sans-serif;
  font-size: .6rem;
  letter-spacing: .45em;
  color: var(--cyan);
  text-transform: uppercase;
  text-align: center;
  margin-bottom: 8px;
  opacity: .7;
}
.sec-title {
  font-family: 'Orbitron', sans-serif;
  font-size: clamp(1.3rem, 4vw, 2rem);
  font-weight: 700;
  text-align: center;
  letter-spacing: .08em;
  margin-bottom: 52px;
  color: var(--white);
  position: relative;
}
.sec-title::after {
  content:'';
  display:block;
  width:72px; height:3px;
  background: linear-gradient(90deg, var(--purple), var(--cyan));
  border-radius:99px;
  margin:14px auto 0;
  box-shadow: 0 0 14px var(--glow-c);
}

/* ════════════════════════════════════════════
   WALI KELAS
════════════════════════════════════════════ */
.wali-wrap {
  display: flex;
  justify-content: center;
}

.wali-card {
  background: linear-gradient(145deg, rgba(124,58,237,.12), rgba(34,211,238,.06));
  border: 1px solid rgba(167,139,250,.35);
  border-radius: 28px;
  padding: 38px 48px 32px;
  text-align: center;
  backdrop-filter: blur(20px);
  box-shadow: 0 0 60px rgba(124,58,237,.18), inset 0 1px 0 rgba(255,255,255,.07);
  transition: transform .4s cubic-bezier(.34,1.56,.64,1), box-shadow .4s;
  position: relative;
  overflow: hidden;
  max-width: 280px;
  width: 100%;
}
.wali-card::before {
  content:'';
  position:absolute; inset:0;
  background: radial-gradient(ellipse at top, rgba(167,139,250,.08) 0%, transparent 65%);
  pointer-events:none;
}
.wali-card:hover { transform:translateY(-10px); box-shadow:0 24px 80px rgba(124,58,237,.32); }

.crown-icon { font-size:2rem; display:block; margin-bottom:10px; animation:floatUp 3s ease-in-out infinite; }
@keyframes floatUp { 0%,100%{transform:translateY(0);} 50%{transform:translateY(-7px);} }

/* Spinning ring around wali photo */
.wali-ring {
  position:relative; width:148px; height:148px; margin:0 auto 18px;
}
.wali-ring::before {
  content:'';
  position:absolute; inset:-5px; border-radius:50%;
  background: conic-gradient(#7c3aed, #22d3ee, #ec4899, #f59e0b, #7c3aed);
  animation: spin 4s linear infinite;
  z-index:0;
}
.wali-ring::after {
  content:'';
  position:absolute; inset:-1px; border-radius:50%;
  background: var(--bg);
  z-index:1;
}
@keyframes spin { to{transform:rotate(360deg);} }

/* ── PHOTO PLACEHOLDER STYLE ── */
.photo-wali {
  width:148px; height:148px; border-radius:50%;
  object-fit:cover;
  position:relative; z-index:2;
  display:block; margin:0 auto;
  border:4px solid var(--bg);
  background: linear-gradient(135deg,#1a0a3a,#0d1a3a);
}

.wali-badge {
  font-family:'Orbitron', sans-serif;
  font-size:.58rem; letter-spacing:.35em;
  color:var(--gold); text-transform:uppercase;
  margin-bottom:6px; opacity:.9;
}
.wali-name {
  font-size:1.2rem; font-weight:700;
  color:var(--white); margin-bottom:4px; line-height:1.3;
}
.wali-mapel {
  font-size:.85rem; color:var(--dim);
  font-style:italic; font-weight:300;
}

/* ════════════════════════════════════════════
   STUDENTS GRID
════════════════════════════════════════════ */
.students-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
  gap: 22px;
}

.student-card {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: 22px;
  padding: 26px 14px 20px;
  text-align: center;
  backdrop-filter: blur(12px);
  position: relative;
  overflow: hidden;
  transition: transform .35s cubic-bezier(.34,1.56,.64,1), box-shadow .35s, border-color .35s;
}
.student-card::before {
  content:''; position:absolute; top:0; left:0; right:0; height:2px;
  background: linear-gradient(90deg, var(--purple), var(--cyan), var(--pink));
  opacity:0; transition:opacity .35s;
}
.student-card::after {
  content:''; position:absolute; inset:0;
  background: radial-gradient(ellipse at top, rgba(167,139,250,.06) 0%, transparent 70%);
  pointer-events:none;
}
.student-card:hover { transform:translateY(-10px) scale(1.03); box-shadow:0 18px 55px rgba(124,58,237,.25); border-color:rgba(167,139,250,.5); }
.student-card:hover::before { opacity:1; }

/* Photo container */
.photo-ring {
  position:relative; width:96px; height:96px; margin:0 auto 14px;
}
.photo-ring::before {
  content:''; position:absolute; inset:-3px; border-radius:50%;
  background: linear-gradient(135deg, var(--purple), var(--cyan));
  opacity:0; transition:opacity .35s; z-index:0;
}
.student-card:hover .photo-ring::before { opacity:1; }

/* ── STUDENT PHOTO — ganti src="foto-murid/1.jpg" dengan foto asli ── */
.photo-murid {
  width:96px; height:96px; border-radius:50%;
  object-fit:cover; display:block;
  position:relative; z-index:1;
  border:3px solid var(--bg);
  background: linear-gradient(135deg,#1a0a3a,#0d1a3a);
  transition: border-color .35s;
}
.student-card:hover .photo-murid { border-color:var(--bg); }

.stu-num {
  font-family:'Orbitron',sans-serif;
  font-size:.52rem; letter-spacing:.25em;
  color:var(--cyan); margin-bottom:5px;
}
.stu-name {
  font-size:.92rem; font-weight:600;
  color:var(--white); line-height:1.3;
}

/* ════════════════════════════════════════════
   QUOTES — GRAVITY TEXT
════════════════════════════════════════════ */
.quotes-outer {
  max-width: 860px;
  margin: 0 auto;
}

.quotes-box {
  position: relative;
  background: linear-gradient(145deg, rgba(10,5,35,.85), rgba(5,10,30,.85));
  border: 1px solid rgba(167,139,250,.2);
  border-radius: 28px;
  padding: 52px 44px 44px;
  backdrop-filter: blur(16px);
  box-shadow: 0 0 80px rgba(124,58,237,.12), inset 0 1px 0 rgba(255,255,255,.05);
  overflow: hidden;
  cursor: crosshair;
  min-height: 280px;
}
/* big decorative quote mark */
.quotes-box::before {
  content:'\201C';
  position:absolute; top:-30px; left:20px;
  font-size:11rem; line-height:1;
  color:rgba(124,58,237,.08);
  font-family:Georgia, serif;
  pointer-events:none; user-select:none;
}
.quotes-box::after {
  content:'\201D';
  position:absolute; bottom:-60px; right:20px;
  font-size:11rem; line-height:1;
  color:rgba(34,211,238,.06);
  font-family:Georgia, serif;
  pointer-events:none; user-select:none;
}

#gravity-text {
  font-size: clamp(.92rem, 2vw, 1.08rem);
  line-height: 2.1;
  font-weight: 400;
  color: rgba(232,238,255,.82);
  letter-spacing: .01em;
  user-select: none;
  position: relative;
  z-index: 1;
}
#gravity-text .w {
  display: inline-block;
  will-change: transform;
  padding: 0 2px;
  transition: color .2s;
}

.quotes-hint {
  text-align:center; margin-top:20px;
  font-size:.76rem; letter-spacing:.15em;
  color:rgba(232,238,255,.25); font-style:italic;
}

/* ════════════════════════════════════════════
   SOCIAL SECTION
════════════════════════════════════════════ */
.social-section {
  padding: 70px 20px 100px;
  text-align: center;
}

/* horizontal divider */
.sol-divider {
  display:flex; align-items:center; gap:20px;
  max-width:500px; margin:0 auto 52px;
}
.sol-divider::before, .sol-divider::after {
  content:''; flex:1; height:1px;
  background:linear-gradient(90deg,transparent,rgba(167,139,250,.35),transparent);
}
.sol-divider span {
  font-family:'Orbitron',sans-serif;
  font-size:.55rem; letter-spacing:.4em;
  color:rgba(232,238,255,.35); text-transform:uppercase; white-space:nowrap;
}

.social-cards {
  display:flex; justify-content:center; gap:22px; flex-wrap:wrap;
}

/* Instagram card */
.sc-ig {
  display:flex; flex-direction:column; align-items:center; gap:16px;
  background: linear-gradient(145deg, rgba(131,58,180,.18), rgba(253,29,29,.12), rgba(252,176,69,.1));
  border:1px solid rgba(253,100,100,.25);
  border-radius:24px; padding:32px 40px;
  text-decoration:none; color:var(--white);
  backdrop-filter:blur(14px);
  transition:transform .35s cubic-bezier(.34,1.56,.64,1), box-shadow .35s;
  min-width:220px;
  box-shadow: 0 8px 40px rgba(253,29,29,.12);
}
.sc-ig:hover { transform:translateY(-8px) scale(1.04); box-shadow:0 20px 60px rgba(253,29,29,.28); }

/* TikTok card */
.sc-tt {
  display:flex; flex-direction:column; align-items:center; gap:16px;
  background: linear-gradient(145deg, rgba(1,1,1,.5), rgba(105,201,208,.1), rgba(238,29,82,.08));
  border:1px solid rgba(105,201,208,.25);
  border-radius:24px; padding:32px 40px;
  text-decoration:none; color:var(--white);
  backdrop-filter:blur(14px);
  transition:transform .35s cubic-bezier(.34,1.56,.64,1), box-shadow .35s;
  min-width:220px;
  box-shadow:0 8px 40px rgba(238,29,82,.1);
}
.sc-tt:hover { transform:translateY(-8px) scale(1.04); box-shadow:0 20px 60px rgba(105,201,208,.25); }

.sc-icon { width:54px; height:54px; }
.sc-platform {
  font-family:'Orbitron',sans-serif; font-size:.6rem;
  letter-spacing:.3em; color:var(--dim); text-transform:uppercase;
}
.sc-handle { font-size:1.2rem; font-weight:700; letter-spacing:.04em; }
.sc-tag {
  font-size:.78rem; color:var(--dim); font-weight:300;
  font-style:italic; letter-spacing:.05em;
}

/* Footer bar */
.footer-bar {
  text-align:center; padding:32px 20px;
  font-size:.72rem; letter-spacing:.25em;
  color:rgba(232,238,255,.18); text-transform:uppercase;
}

/* ════════════════════════════════════════════
   SHOOTING STAR
════════════════════════════════════════════ */
.sstar {
  position:fixed; pointer-events:none; z-index:0;
  border-radius:99px; transform-origin:left center;
}
</style>
</head>
<body>

<!-- Starfield canvas -->
<canvas id="canvas-stars"></canvas>

<!-- Nebula blobs -->
<div class="neb neb-a"></div>
<div class="neb neb-b"></div>
<div class="neb neb-c"></div>

<div class="page">

  <!-- ══════ HERO ══════ -->
  <section class="hero">
    <div class="hero-eyebrow">✦ Tahun Ajaran 2024 / 2025 ✦</div>
    <div class="hero-school">SMK Walisongo 2 Gempol</div>
    <h1 class="hero-class">XI TKJ 2</h1>
    <p class="hero-sub">Teknik Komputer & Jaringan</p>
    <div class="hero-divider">
      <i>★</i><i>✦</i><i>★</i>
    </div>
    <div class="scroll-hint">Scroll</div>
  </section>

  <!-- ══════ WALI KELAS ══════ -->
  <section class="section">
    <div class="section-inner">
      <p class="sec-label">✦ Navigator Galaksi ✦</p>
      <h2 class="sec-title">Wali Kelas</h2>
      <div class="wali-wrap">
        <div class="wali-card">
          <span class="crown-icon">👑</span>
          <div class="wali-ring">
            <!--
              ╔══════════════════════════════════════╗
              ║  GANTI src di bawah dengan foto      ║
              ║  wali kelas. Contoh:                  ║
              ║  src="foto/walikelas.jpg"             ║
              ╚══════════════════════════════════════╝
            -->
            <img class="photo-wali"
                 src="https://placehold.co/148x148/1a0a3a/7c3aed?text=📷+Wali"
                 alt="Foto Wali Kelas"
                 onerror="this.src='https://placehold.co/148x148/1a0a3a/7c3aed?text=Wali+Kelas'">
          </div>
          <div class="wali-badge">Wali Kelas XI TKJ 2</div>
          <div class="wali-name">[ YANUAR KRISTIAN S.KOM ]</div>
          <div class="wali-mapel">[ TKJ ]</div>
        </div>
      </div>
    </div>
  </section>

  <!-- ══════ STUDENTS ══════ -->
  <section class="section" style="padding-top:20px;">
    <div class="section-inner">
      <p class="sec-label">✦ 21 Bintang ✦</p>
      <h2 class="sec-title">Galaksi Murid XI TKJ 2</h2>
      <div class="students-grid">

        <!--
        ╔══════════════════════════════════════════════════════════╗
        ║  CARA MENGGANTI FOTO:                                     ║
        ║  Ubah bagian src="..." di setiap <img> di bawah          ║
        ║  menjadi path foto kamu. Contoh:                          ║
        ║  src="foto/1-ahmad.jpg"                                   ║
        ║  Ubah juga teks "[ Nama Murid ]" sesuai nama aslinya.     ║
        ╚══════════════════════════════════════════════════════════╝
        -->

        <!-- MURID 1 -->
        <div class="student-card">
          <div class="photo-ring">
            <img class="photo-murid" src="https://placehold.co/96x96/0d0820/7c3aed?text=📷" alt="Murid 1">
          </div>
          <div class="stu-num">✦ 01 ✦</div>
          <div class="stu-name">[ ARIF ]</div>
        </div>

        <!-- MURID 2 -->
        <div class="student-card">
          <div class="photo-ring">
            <img class="photo-murid" src="c:\Users\Nur MuhammadSulaiman\OneDrive\Gambar\WhatsApp Image 2026-05-08 at 10.22.14.jpeg">
          </div>
          <div class="stu-num">✦ 02 ✦</div>
          <div class="stu-name">[ HABI ]</div>
        </div>

        <!-- MURID 3 -->
        <div class="student-card">
          <div class="photo-ring">
            <img class="photo-murid" src="https://placehold.co/96x96/0d0820/7c3aed?text=📷" alt="Murid 3">
          </div>
          <div class="stu-num">✦ 03 ✦</div>
          <div class="stu-name">[ IQBAL ]</div>
        </div>

        <!-- MURID 4 -->
        <div class="student-card">
          <div class="photo-ring">
            <img class="photo-murid" src="https://placehold.co/96x96/0d0820/7c3aed?text=📷" alt="Murid 4">
          </div>
          <div class="stu-num">✦ 04 ✦</div>
          <div class="stu-name">[ ARFA ]</div>
        </div>

        <!-- MURID 5 -->
        <div class="student-card">
          <div class="photo-ring">
            <img class="photo-murid" src="c:\Users\Nur MuhammadSulaiman\OneDrive\Gambar\WhatsApp Image 2026-05-08 at 10.23.03.jpeg" alt="Murid 5">
          </div>
          <div class="stu-num">✦ 05 ✦</div>
          <div class="stu-name">[ HAIDAR ]</div>
        </div>

        <!-- MURID 6 -->
        <div class="student-card">
          <div class="photo-ring">
            <img class="photo-murid" src="https://placehold.co/96x96/0d0820/7c3aed?text=📷" alt="Murid 6">
          </div>
          <div class="stu-num">✦ 06 ✦</div>
          <div class="stu-name">[ RAFI ]</div>
        </div>

        <!-- MURID 7 -->
        <div class="student-card">
          <div class="photo-ring">
            <img class="photo-murid" src="https://placehold.co/96x96/0d0820/7c3aed?text=📷" alt="Murid 7">
          </div>
          <div class="stu-num">✦ 07 ✦</div>
          <div class="stu-name">[ YASIRU ]</div>
        </div>

        <!-- MURID 8 -->
        <div class="student-card">
          <div class="photo-ring">
            <img class="photo-murid" src="c:\Users\Nur MuhammadSulaiman\OneDrive\Gambar\WhatsApp Image 2026-05-03 at 20.45.08.jpeg" alt="Murid 8">
          </div>
          <div class="stu-num">✦ 08 ✦</div>
          <div class="stu-name">[ ZAIDAN ]</div>
        </div>

        <!-- MURID 9 -->
        <div class="student-card">
          <div class="photo-ring">
            <img class="photo-murid" src="c:\Users\Nur MuhammadSulaiman\OneDrive\Gambar\WhatsApp Image 2026-05-08 at 10.20.25.jpeg" alt="Murid 9">
          </div>
          <div class="stu-num">✦ 09 ✦</div>
          <div class="stu-name">[ ASRAFIL ]</div>
        </div>

        <!-- MURID 10 -->
        <div class="student-card">
          <div class="photo-ring">
            <img class="photo-murid" src="c:\Users\Nur MuhammadSulaiman\OneDrive\Gambar\WhatsApp Image 2026-05-03 at 20.42.14.jpeg" alt="Murid 10">
          </div>
          <div class="stu-num">✦ 10 ✦</div>
          <div class="stu-name">[ NADHIFA ]</div>
        </div>

        <!-- MURID 11 -->
        <div class="student-card">
          <div class="photo-ring">
            <img class="photo-murid" src="c:\Users\Nur MuhammadSulaiman\OneDrive\Gambar\WhatsApp Image 2026-05-03 at 20.15.04(1).jpeg" alt="Murid 11">
          </div>
          <div class="stu-num">✦ 11 ✦</div>
          <div class="stu-name">[ NURMAN ]</div>
        </div>

        <!-- MURID 12 -->
        <div class="student-card">
          <div class="photo-ring">
            <img class="photo-murid" src="c:\Users\Nur MuhammadSulaiman\OneDrive\Gambar\WhatsApp Image 2026-05-08 at 17.36.17.jpeg" alt="Murid 12">
          </div>
          <div class="stu-num">✦ 12 ✦</div>
          <div class="stu-name">[ RAKA CIS ]</div>
        </div>

        <!-- MURID 13 -->
        <div class="student-card">
          <div class="photo-ring">
            <img class="photo-murid" src="https://placehold.co/96x96/0d0820/7c3aed?text=📷" alt="Murid 13">
          </div>
          <div class="stu-num">✦ 13 ✦</div>
          <div class="stu-name">[ RAMA  ]</div>
        </div>

        <!-- MURID 14 -->
        <div class="student-card">
          <div class="photo-ring">
            <img class="photo-murid" src="c:\Users\Nur MuhammadSulaiman\OneDrive\Gambar\WhatsApp Image 2026-05-03 at 20.03.39.jpeg" alt="Murid 14">
          </div>
          <div class="stu-num">✦ 14 ✦</div>
          <div class="stu-name">[ REISA ]</div>
        </div>

        <!-- MURID 15 -->
        <div class="student-card">
          <div class="photo-ring">
            <img class="photo-murid" src="https://placehold.co/96x96/0d0820/7c3aed?text=📷" alt="Murid 15">
          </div>
          <div class="stu-num">✦ 15 ✦</div>
          <div class="stu-name">[ RESTU ]</div>
        </div>

        <!-- MURID 16 -->
        <div class="student-card">
          <div class="photo-ring">
            <img class="photo-murid" src="https://placehold.co/96x96/0d0820/7c3aed?text=📷" alt="Murid 16">
          </div>
          <div class="stu-num">✦ 16 ✦</div>
          <div class="stu-name">[ RICHA ]</div>
        </div>

        <!-- MURID 17 -->
        <div class="student-card">
          <div class="photo-ring">
            <img class="photo-murid" src="c:\Users\Nur MuhammadSulaiman\OneDrive\Gambar\WhatsApp Image 2026-05-08 at 10.09.14.jpeg" alt="Murid 17">
          </div>
          <div class="stu-num">✦ 17 ✦</div>
          <div class="stu-name">[ RIZQY AKH ]</div>
        </div>

        <!-- MURID 18 -->
        <div class="student-card">
          <div class="photo-ring">
            <img class="photo-murid" src="https://placehold.co/96x96/0d0820/7c3aed?text=📷" alt="Murid 18">
          </div>
          <div class="stu-num">✦ 18 ✦</div>
          <div class="stu-name">[ DINDA ]</div>
        </div>

        <!-- MURID 19 -->
        <div class="student-card">
          <div class="photo-ring">
            <img class="photo-murid" src="https://placehold.co/96x96/0d0820/7c3aed?text=📷" alt="Murid 19">
          </div>
          <div class="stu-num">✦ 19 ✦</div>
          <div class="stu-name">[ SATRIA ]</div>
        </div>

        <!-- MURID 20 -->
        <div class="student-card">
          <div class="photo-ring">
            <img class="photo-murid" src="https://placehold.co/96x96/0d0820/7c3aed?text=📷" alt="Murid 20">
          </div>
          <div class="stu-num">✦ 20 ✦</div>
          <div class="stu-name">[ NOVA ]</div>
        </div>

        <!-- MURID 21 -->
        <div class="student-card">
          <div class="photo-ring">
            <img class="photo-murid" src="c:\Users\Nur MuhammadSulaiman\OneDrive\Gambar\WhatsApp Image 2026-05-03 at 21.50.51.jpeg" alt="Murid 21">
          </div>
          <div class="stu-num">✦ 21 ✦</div>
          <div class="stu-name">[ VIOLA ]</div>
        </div>

      </div><!-- /students-grid -->
    </div>
  </section>

  <!-- ══════ QUOTES + GRAVITY TEXT ══════ -->
  <section class="section" style="padding-top:30px;">
    <div class="section-inner">
      <p class="sec-label">✦ Semangat Kelas ✦</p>
      <h2 class="sec-title">Kata-Kata Kelas XI TKJ 2</h2>
      <div class="quotes-outer">
        <div class="quotes-box" id="qbox">
          <div id="gravity-text"></div>
        </div>
        <p class="quotes-hint">✦ Gerakkan kursor di atas teks — rasakan gravitasinya ✦</p>
      </div>
    </div>
  </section>

  <!-- ══════ SOCIAL MEDIA KELAS ══════ -->
  <section class="social-section">
    <div class="sol-divider"><span>✦ Follow Sosmed Kelas Kami ✦</span></div>
    <div class="social-cards">

      <!-- INSTAGRAM — ganti href dengan link IG kelas -->
      <a href="https://www.instagram.com/eleventwoclas__?utm_source=ig_web_button_share_sheet&igsh=ZDNlZDc0MzIxNw==" target="_blank" class="sc-ig">
        <svg class="sc-icon" viewBox="0 0 24 24" fill="none">
          <defs>
            <linearGradient id="ig-g" x1="0%" y1="100%" x2="100%" y2="0%">
              <stop offset="0%" stop-color="#f09433"/>
              <stop offset="25%" stop-color="#e6683c"/>
              <stop offset="50%" stop-color="#dc2743"/>
              <stop offset="75%" stop-color="#cc2366"/>
              <stop offset="100%" stop-color="#bc1888"/>
            </linearGradient>
          </defs>
          <rect width="24" height="24" rx="6" fill="url(#ig-g)"/>
          <circle cx="12" cy="12" r="4" stroke="white" stroke-width="1.8" fill="none"/>
          <circle cx="17.5" cy="6.5" r="1.1" fill="white"/>
          <rect x="3" y="3" width="18" height="18" rx="5" stroke="white" stroke-width="1.5" fill="none"/>
        </svg>
        <div class="sc-platform">Instagram</div>
        <div class="sc-handle">@elventwoclass</div>
        <div class="sc-tag">Instagram Kelas XI TKJ 2</div>
      </a>

      <!-- TIKTOK — ganti href dengan link TikTok kelas -->
      <a href="https://www.tiktok.com/@offclasstkjtwoo_?is_from_webapp=1&sender_device=pc" target="_blank" class="sc-tt">
        <svg class="sc-icon" viewBox="0 0 24 24" fill="none">
          <rect width="24" height="24" rx="6" fill="#010101"/>
          <path d="M19 8.5a4.5 4.5 0 01-3.5-3.5h-2.5v10a2.5 2.5 0 11-2.5-2.5c.18 0 .35.02.5.06V10a5 5 0 105 5V9.5a6.5 6.5 0 003.5 1V8.5z" fill="white"/>
          <path d="M19 8.5a4.5 4.5 0 01-3.5-3.5h-2.5v10a2.5 2.5 0 11-2.5-2.5c.18 0 .35.02.5.06V10a5 5 0 105 5V9.5a6.5 6.5 0 003.5 1V8.5z" fill="#69c9d0" opacity=".5" transform="translate(-1,1)"/>
          <path d="M19 8.5a4.5 4.5 0 01-3.5-3.5h-2.5v10a2.5 2.5 0 11-2.5-2.5c.18 0 .35.02.5.06V10a5 5 0 105 5V9.5a6.5 6.5 0 003.5 1V8.5z" fill="#ee1d52" opacity=".5" transform="translate(1,-1)"/>
        </svg>
        <div class="sc-platform">TikTok</div>
        <div class="sc-handle">@elventwoclass</div>
        <div class="sc-tag">TikTok Kelas XI TKJ 2</div>
      </a>

    </div>
  </section>

  <div class="footer-bar">
    ✦ XI TKJ 2 — SMK Walisongo 2 Gempol — Bersinar Seperti Bintang Di Langit ✦
  </div>

</div><!-- /page -->

<!-- ══════════════════════════════════════════
     JAVASCRIPT
══════════════════════════════════════════ -->
<script>
/* ── 1. STARFIELD ────────────────────────── */
(function(){
  const C  = document.getElementById('canvas-stars');
  const cx = C.getContext('2d');
  let W, H, stars = [];

  function resize(){
    W = C.width  = window.innerWidth;
    H = C.height = window.innerHeight;
  }

  function mkStars(){
    stars = [];
    const N = Math.floor((W * H) / 3800);
    for(let i=0; i<N; i++){
      const sz = Math.random()*2.4 + .2;
      stars.push({
        x  : Math.random()*W,
        y  : Math.random()*H,
        sz,
        op : Math.random(),
        dop: (Math.random()*.012+.003) * (Math.random()<.5?1:-1),
        hue: Math.random()<.15 ? (Math.random()<.5?200:290) : -1,
      });
    }
  }

  function draw(){
    cx.clearRect(0,0,W,H);
    for(const s of stars){
      s.op += s.dop;
      if(s.op>1){s.op=1;s.dop*=-1;}
      if(s.op<.05){s.op=.05;s.dop*=-1;}
      cx.save();
      cx.globalAlpha = s.op;
      if(s.hue>0){
        cx.shadowColor = `hsl(${s.hue},80%,70%)`;
        cx.shadowBlur  = s.sz*7;
        cx.fillStyle   = `hsl(${s.hue},80%,92%)`;
      } else {
        cx.shadowColor = 'rgba(255,255,255,.8)';
        cx.shadowBlur  = s.sz*3;
        cx.fillStyle   = '#fff';
      }
      cx.beginPath();
      cx.arc(s.x, s.y, s.sz, 0, 6.2832);
      cx.fill();
      cx.restore();
    }
    requestAnimationFrame(draw);
  }

  window.addEventListener('resize',()=>{ resize(); mkStars(); });
  resize(); mkStars(); draw();
})();

/* ── 2. SHOOTING STARS ───────────────────── */
function shootingStar(){
  const el = document.createElement('div');
  el.className = 'sstar';
  const len   = Math.random()*100+60;
  const angle = Math.random()*20+5;
  el.style.cssText = [
    `top:${Math.random()*50}%`,
    `left:-${len}px`,
    `width:${len}px`,
    `height:1px`,
    `background:linear-gradient(90deg,transparent,rgba(255,255,255,.9))`,
    `transform:rotate(${angle}deg)`,
    `opacity:0`,
  ].join(';');
  document.body.appendChild(el);
  const dur = Math.random()*900+500;
  const kf  = [
    {transform:`translateX(0) rotate(${angle}deg)`,opacity:0},
    {opacity:1,offset:.08},
    {transform:`translateX(${window.innerWidth+200}px) rotate(${angle}deg)`,opacity:0},
  ];
  el.animate(kf,{duration:dur,easing:'ease-in'}).onfinish=()=>el.remove();
}
setInterval(shootingStar, 3800);
setTimeout(shootingStar, 600);

/* ── 3. STUDENT CARD ENTRANCE ANIMATION ─── */
window.addEventListener('load', ()=>{
  const io = new IntersectionObserver((entries,obs)=>{
    entries.forEach(e=>{
      if(e.isIntersecting){
        e.target.style.transition='opacity .5s ease, transform .55s cubic-bezier(.34,1.56,.64,1)';
        e.target.style.opacity='1';
        e.target.style.transform='translateY(0)';
        obs.unobserve(e.target);
      }
    });
  },{threshold:.1});
  document.querySelectorAll('.student-card').forEach((c,i)=>{
    c.style.opacity='0';
    c.style.transform='translateY(30px)';
    c.style.transitionDelay=`${i*40}ms`;
    io.observe(c);
  });
});

/* ── 4. GRAVITY TEXT ─────────────────────── */
(function(){
  const QUOTE = `Kelas XI TKJ 2 SMK Walisongo 2 Gempol bukan sekadar ruangan biasa — ini adalah orbit tempat dua puluh satu bintang muda berkumpul untuk belajar, bertumbuh, dan saling bersinar bersama. Di sini, kami belajar lebih dari sekadar teknik komputer dan jaringan — kami belajar tentang arti persahabatan sejati, tentang kerja keras yang tidak mengenal waktu, dan tentang mimpi-mimpi besar yang harus terus diperjuangkan setiap harinya. TKJ bukan hanya singkatan — TKJ adalah identitas kami, semangat kami, dan api yang membara di dada setiap murid kelas ini. Setiap pagi kami datang membawa semangat baru, setiap sore kami pulang membawa ilmu baru. Wali kelas kami adalah kompas terpercaya yang selalu menunjukkan arah yang benar ketika kami mulai tersesat di antara tugas yang menumpuk dan ujian yang menguras pikiran. Beliau bukan hanya seorang guru — beliau adalah bagian penting dari keluarga besar XI TKJ 2. Kami percaya bahwa masa depan cerah ada di tangan kami sendiri. Dunia digital terus berkembang dengan sangat pesat, dan kami lahir untuk menjadi bagian dari revolusi teknologi itu. SMK Walisongo 2 Gempol telah memberikan pondasi yang sangat kuat bagi kami — fondasi ilmu pengetahuan, fondasi karakter yang baik, dan fondasi iman yang teguh. Dari Gempol, kami akan melangkah jauh — ke kota-kota besar, ke perusahaan-perusahaan teknologi terkemuka, meraih impian yang selama ini hanya kami bisikkan dalam doa malam hari. Persahabatan yang lahir di kelas ini tidak akan pernah pudar oleh waktu dan jarak. Setiap momen bersama — canda tawa di sela pelajaran, drama kecil yang bikin kenangan, perjuangan keras saat praktikum, dan semangat membara saat presentasi — semuanya adalah harta tak ternilai yang akan selalu kami jaga. XI TKJ 2, kami bangga dan bersyukur menjadi bagian dari keluarga kecil yang luar biasa ini. Teruslah bersinar seperti bintang-bintang di langit malam yang tak pernah padam.`;

  const el = document.getElementById('gravity-text');
  if(!el) return;

  // Wrap each word in a span
  QUOTE.split(' ').forEach(w=>{
    const s = document.createElement('span');
    s.className='w';
    s.textContent = w+' ';
    el.appendChild(s);
  });

  const spans = Array.from(el.querySelectorAll('.w'));
  // Physics state per word
  const state = spans.map(s=>({el:s, ox:0,oy:0, cx:0,cy:0, vx:0,vy:0}));

  function initPos(){
    const br = document.getElementById('qbox').getBoundingClientRect();
    state.forEach(s=>{
      const r = s.el.getBoundingClientRect();
      s.ox = r.left + r.width/2  - br.left;
      s.oy = r.top  + r.height/2 - br.top;
      s.cx = s.ox; s.cy = s.oy;
      s.el.style.transform='';
    });
  }

  let mx=-9999, my=-9999;
  const box = document.getElementById('qbox');

  box.addEventListener('mousemove', e=>{
    const r = box.getBoundingClientRect();
    mx = e.clientX-r.left;
    my = e.clientY-r.top;
  });
  box.addEventListener('mouseleave',()=>{ mx=-9999; my=-9999; });
  box.addEventListener('touchmove', e=>{
    e.preventDefault();
    const r  = box.getBoundingClientRect();
    const t  = e.touches[0];
    mx = t.clientX-r.left;
    my = t.clientY-r.top;
  },{passive:false});

  const RADIUS  = 85;
  const POWER   = 0.012;
  const SPRING  = 0.07;
  const DAMP    = 0.76;

  function tick(){
    state.forEach(s=>{
      const dx   = mx - s.cx;
      const dy   = my - s.cy;
      const dist = Math.sqrt(dx*dx+dy*dy)||1;

      if(dist < RADIUS){
        const f = ((RADIUS-dist)/RADIUS)**2;
        s.vx -= dx/dist * f * POWER * RADIUS;
        s.vy -= dy/dist * f * POWER * RADIUS;
      }

      // Spring back
      s.vx += (s.ox - s.cx) * SPRING;
      s.vy += (s.oy - s.cy) * SPRING;

      s.vx *= DAMP;
      s.vy *= DAMP;

      s.cx += s.vx;
      s.cy += s.vy;

      const tx = (s.cx - s.ox).toFixed(2);
      const ty = (s.cy - s.oy).toFixed(2);
      s.el.style.transform = `translate(${tx}px,${ty}px)`;
    });
    requestAnimationFrame(tick);
  }

  // Init after fonts + layout settle
  setTimeout(()=>{ initPos(); tick(); }, 500);
  window.addEventListener('resize', initPos);
})();
</script>
</body>
</html>
