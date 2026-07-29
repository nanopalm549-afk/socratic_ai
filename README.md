# socratic_ai
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Socratic — Your AI Tutor</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,500&family=Space+Grotesk:wght@400;500;600;700&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
  :root{
    --void:#0a0714;
    --void-2:#120b23;
    --panel:#150e28;
    --line:#2b1f4a;
    --purple:#a855f7;
    --purple-soft:#c084fc;
    --blue:#38bdf8;
    --blue-soft:#7dd3fc;
    --ink:#ece7f7;
    --ink-dim:#9d93bd;
    --violet-deep:#7c3aed;
  }
  *{box-sizing:border-box; margin:0; padding:0;}
  html{scroll-behavior:smooth;}
  body{
    background:var(--void);
    color:var(--ink);
    font-family:'Space Grotesk', sans-serif;
    overflow-x:hidden;
    position:relative;
  }
  @media (prefers-reduced-motion: reduce){
    *{animation-duration:0.001ms !important; animation-iteration-count:1 !important; transition-duration:0.001ms !important; scroll-behavior:auto !important;}
  }

  /* ambient background */
  .bg-glow{
    position:fixed; inset:0; z-index:0; pointer-events:none;
    background:
      radial-gradient(ellipse 60% 40% at 20% 0%, rgba(168,85,247,0.20), transparent 60%),
      radial-gradient(ellipse 50% 40% at 85% 15%, rgba(56,189,248,0.16), transparent 60%),
      radial-gradient(ellipse 70% 50% at 50% 100%, rgba(124,58,237,0.14), transparent 60%);
  }
  .grid-floor{
    position:fixed; left:0; right:0; bottom:0; height:45vh; z-index:0; pointer-events:none;
    background-image:
      linear-gradient(rgba(168,85,247,0.12) 1px, transparent 1px),
      linear-gradient(90deg, rgba(168,85,247,0.12) 1px, transparent 1px);
    background-size:48px 48px;
    -webkit-mask-image:linear-gradient(to top, black, transparent);
    mask-image:linear-gradient(to top, black, transparent);
    transform:perspective(400px) rotateX(60deg);
    transform-origin:bottom;
    opacity:0.5;
  }

  section, header, footer{position:relative; z-index:1;}
  .wrap{max-width:1180px; margin:0 auto; padding:0 32px;}

  /* NAV */
  nav{
    display:flex; align-items:center; justify-content:space-between;
    padding:26px 32px; max-width:1180px; margin:0 auto;
  }
  .brand{
    display:flex; align-items:center; gap:12px;
    font-family:'Cormorant Garamond', serif; font-size:1.6rem; font-weight:600; letter-spacing:0.02em;
  }
  .brand .mark{
    width:34px; height:34px; border-radius:50%;
    border:1.5px solid var(--purple-soft);
    display:flex; align-items:center; justify-content:center;
    box-shadow:0 0 14px rgba(168,85,247,0.6), inset 0 0 8px rgba(56,189,248,0.4);
    font-size:1rem; color:var(--blue-soft);
  }
  .navlinks{display:flex; gap:34px; font-size:0.92rem; color:var(--ink-dim);}
  .navlinks a{color:var(--ink-dim); text-decoration:none; transition:color .2s;}
  .navlinks a:hover{color:var(--purple-soft);}
  .nav-cta{
    font-size:0.85rem; padding:10px 20px; border-radius:999px;
    border:1px solid var(--purple-soft); color:var(--ink);
    text-decoration:none; letter-spacing:0.02em;
    box-shadow:0 0 0 rgba(168,85,247,0); transition:box-shadow .25s, transform .2s;
  }
  .nav-cta:hover{box-shadow:0 0 22px rgba(168,85,247,0.55); transform:translateY(-1px);}

  /* HERO */
  .hero{padding:70px 32px 40px; text-align:center;}
  .eyebrow{
    font-family:'Space Mono', monospace; font-size:0.72rem; letter-spacing:0.32em;
    text-transform:uppercase; color:var(--blue-soft); opacity:0.85; margin-bottom:22px;
  }
  h1.title{
    font-family:'Cormorant Garamond', serif; font-weight:600;
    font-size:clamp(2.6rem, 7vw, 5.2rem); line-height:1.04; letter-spacing:0.005em;
    max-width:900px; margin:0 auto 22px;
  }
  h1.title em{
    font-style:italic; font-weight:500;
    background:linear-gradient(90deg, var(--purple-soft), var(--blue-soft));
    -webkit-background-clip:text; background-clip:text; color:transparent;
  }
  .subtitle{
    max-width:560px; margin:0 auto 40px; color:var(--ink-dim);
    font-size:1.05rem; line-height:1.65;
  }
  .hero-ctas{display:flex; gap:16px; justify-content:center; flex-wrap:wrap; margin-bottom:66px;}
  .btn-primary{
    background:linear-gradient(90deg, var(--violet-deep), var(--blue));
    color:#fff; border:none; padding:15px 32px; border-radius:999px;
    font-size:0.95rem; font-weight:600; letter-spacing:0.01em; cursor:pointer;
    box-shadow:0 0 28px rgba(124,58,237,0.5);
    transition:transform .2s, box-shadow .2s;
  }
  .btn-primary:hover{transform:translateY(-2px); box-shadow:0 0 40px rgba(56,189,248,0.55);}
  .btn-ghost{
    background:transparent; color:var(--ink); border:1px solid var(--line);
    padding:15px 30px; border-radius:999px; font-size:0.95rem; cursor:pointer;
    transition:border-color .2s, color .2s;
  }
  .btn-ghost:hover{border-color:var(--purple-soft); color:var(--purple-soft);}

  /* SIGNATURE: The Dialectic Console */
  .console{
    max-width:660px; margin:0 auto; text-align:left;
    background:linear-gradient(180deg, rgba(21,14,40,0.9), rgba(10,7,20,0.9));
    border:1px solid var(--line); border-radius:18px;
    box-shadow:0 0 60px rgba(124,58,237,0.18), inset 0 0 40px rgba(56,189,248,0.03);
    overflow:hidden;
  }
  .console-head{
    display:flex; align-items:center; gap:8px;
    padding:14px 18px; border-bottom:1px solid var(--line);
    font-family:'Space Mono', monospace; font-size:0.72rem; color:var(--ink-dim); letter-spacing:0.06em;
  }
  .dot{width:8px; height:8px; border-radius:50%;}
  .dot.p{background:var(--purple-soft); box-shadow:0 0 8px var(--purple-soft);}
  .dot.b{background:var(--blue-soft); box-shadow:0 0 8px var(--blue-soft);}
  .dot.g{background:#4b3f74;}
  .console-title{margin-left:8px;}
  .console-body{padding:22px 24px; min-height:150px; font-family:'Space Mono', monospace; font-size:0.9rem; line-height:1.75;}
  .line{margin-bottom:12px; opacity:0; animation:fadeIn .6s forwards;}
  .who{color:var(--blue-soft); margin-right:8px;}
  .who.student{color:var(--purple-soft);}
  .cursor{display:inline-block; width:7px; height:15px; background:var(--purple-soft); vertical-align:middle; animation:blink 1s step-end infinite; box-shadow:0 0 6px var(--purple-soft);}
  @keyframes fadeIn{to{opacity:1;}}
  @keyframes blink{50%{opacity:0;}}

  /* SECTIONS */
  .section-label{
    font-family:'Space Mono', monospace; font-size:0.72rem; letter-spacing:0.28em;
    text-transform:uppercase; color:var(--blue-soft); text-align:center; margin-bottom:14px;
  }
  .section-title{
    font-family:'Cormorant Garamond', serif; font-weight:600; text-align:center;
    font-size:clamp(1.9rem, 4vw, 2.7rem); max-width:640px; margin:0 auto 64px;
  }

  .features{padding:120px 32px 60px;}
  .feature-grid{
    display:grid; grid-template-columns:repeat(3, 1fr); gap:1px;
    background:var(--line); border:1px solid var(--line); border-radius:20px; overflow:hidden;
  }
  .feature{
    background:var(--void-2); padding:38px 30px; transition:background .3s;
    position:relative;
  }
  .feature:hover{background:var(--panel);}
  .feature .num{
    font-family:'Space Mono', monospace; font-size:0.72rem; color:var(--ink-dim); opacity:0.6; margin-bottom:26px; display:block;
  }
  .feature .ficon{
    width:44px; height:44px; margin-bottom:22px;
    display:flex; align-items:center; justify-content:center;
    border-radius:10px; border:1px solid var(--line);
    color:var(--purple-soft);
  }
  .feature h3{
    font-family:'Cormorant Garamond', serif; font-weight:600; font-size:1.45rem; margin-bottom:10px;
  }
  .feature p{color:var(--ink-dim); font-size:0.92rem; line-height:1.6;}

  /* HOW IT WORKS - dialectic steps */
  .method{padding:80px 32px 120px;}
  .method-inner{max-width:800px; margin:0 auto;}
  .step{
    display:flex; gap:26px; padding:30px 0; border-top:1px solid var(--line);
  }
  .step:last-child{border-bottom:1px solid var(--line);}
  .step-mark{
    font-family:'Cormorant Garamond', serif; font-style:italic; font-size:1.3rem; color:var(--blue-soft);
    min-width:60px;
  }
  .step-text h4{font-size:1.1rem; margin-bottom:6px; font-weight:600;}
  .step-text p{color:var(--ink-dim); font-size:0.92rem; line-height:1.6; max-width:520px;}

  /* CTA band */
  .cta-band{
    padding:100px 32px; text-align:center;
    border-top:1px solid var(--line);
  }
  .cta-band h2{
    font-family:'Cormorant Garamond', serif; font-weight:600;
    font-size:clamp(2rem, 5vw, 3rem); margin-bottom:20px;
  }
  .cta-band p{color:var(--ink-dim); margin-bottom:36px;}

  footer{
    border-top:1px solid var(--line); padding:40px 32px; text-align:center;
    color:var(--ink-dim); font-size:0.82rem; font-family:'Space Mono', monospace;
  }

  @media (max-width:860px){
    .navlinks{display:none;}
    .feature-grid{grid-template-columns:1fr;}
  }
  @media (max-width:600px){
    .hero{padding:50px 20px 20px;}
    .console{margin:0 8px;}
  }

  /* focus visibility */
  a:focus-visible, button:focus-visible{outline:2px solid var(--blue-soft); outline-offset:3px;}
</style>
</head>
<body>

<div class="bg-glow"></div>
<div class="grid-floor"></div>

<nav>
  <div class="brand"><span class="mark">Σ</span> Socratic</div>
  <div class="navlinks">
    <a href="#features">Features</a>
    <a href="#method">Method</a>
    <a href="#start">Begin</a>
  </div>
  <a class="nav-cta" href="#start">Enter the room</a>
</nav>

<header class="hero">
  <div class="eyebrow">An AI tutor built on questions, not answers</div>
  <h1 class="title">I cannot teach you<br><em>anything.</em> I can only<br>help you think.</h1>
  <p class="subtitle">Socratic is an AI tutor that guides instead of tells — pairing dialectic questioning with image generation, spoken instruction, and full exam simulation.</p>
  <div class="hero-ctas">
    <button class="btn-primary">Start a session</button>
    <button class="btn-ghost">Watch it teach</button>
  </div>

  <div class="console">
    <div class="console-head">
      <span class="dot p"></span><span class="dot b"></span><span class="dot g"></span>
      <span class="console-title">dialectic.log</span>
    </div>
    <div class="console-body">
      <div class="line" style="animation-delay:.1s"><span class="who student">student ›</span> Why does the moon change shape?</div>
      <div class="line" style="animation-delay:.9s"><span class="who">socratic ›</span> What do you think lies between the moon and the sun as it orbits us?</div>
      <div class="line" style="animation-delay:1.7s"><span class="who student">student ›</span> Maybe... the Earth's shadow?</div>
      <div class="line" style="animation-delay:2.5s"><span class="who">socratic ›</span> Close — let's test that. I'll draw the three bodies in orbit, and you tell me where the shadow actually falls.<span class="cursor"></span></div>
    </div>
  </div>
</header>

<section class="features" id="features">
  <div class="section-label">Capabilities</div>
  <h2 class="section-title">Five instruments, one line of inquiry</h2>
  <div class="wrap">
    <div class="feature-grid">
      <div class="feature">
        <span class="num">01</span>
        <div class="ficon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><path d="M21 15l-5-5L5 21"/></svg>
        </div>
        <h3>Image creation</h3>
        <p>Ask Socratic to draw the diagram, the timeline, or the reaction you can't picture — generated on the spot, tied to your question.</p>
      </div>
      <div class="feature">
        <span class="num">02</span>
        <div class="ficon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M12 1a3 3 0 0 0-3 3v8a3 3 0 0 0 6 0V4a3 3 0 0 0-3-3z"/><path d="M19 10v2a7 7 0 0 1-14 0v-2M12 19v4"/></svg>
        </div>
        <h3>AI voice teaching</h3>
        <p>A spoken tutor that explains, pauses, and questions aloud — built for listening on a walk, not just reading on a screen.</p>
      </div>
      <div class="feature">
        <span class="num">03</span>
        <div class="ficon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/></svg>
        </div>
        <h3>Illustrative studies</h3>
        <p>Dense subjects broken into visual study sheets — labeled figures, annotated processes, side-by-side comparisons.</p>
      </div>
      <div class="feature">
        <span class="num">04</span>
        <div class="ficon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M9 11l3 3L22 4"/><path d="M21 12v7a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11"/></svg>
        </div>
        <h3>Exam room</h3>
        <p>Timed, syllabus-matched mock exams with instant marking and a breakdown of exactly where your reasoning broke down.</p>
      </div>
      <div class="feature">
        <span class="num">05</span>
        <div class="ficon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"/><circle cx="12" cy="13" r="4"/></svg>
        </div>
        <h3>Photo editing</h3>
        <p>Mark up a photo of your homework, textbook page, or lab result, and edit it directly with Socratic to isolate the part you're stuck on.</p>
      </div>
      <div class="feature" style="display:flex; flex-direction:column; justify-content:center; align-items:flex-start;">
        <p style="font-family:'Cormorant Garamond', serif; font-style:italic; font-size:1.25rem; color:var(--ink-dim); line-height:1.5;">"The unexamined answer is not worth accepting."</p>
      </div>
    </div>
  </div>
</section>

<section class="method" id="method">
  <div class="section-label">The Method</div>
  <h2 class="section-title">Every session follows the same dialectic</h2>
  <div class="method-inner">
    <div class="step">
      <div class="step-mark">i.</div>
      <div class="step-text">
        <h4>You bring a question</h4>
        <p>Type it, speak it, or photograph the page it came from.</p>
      </div>
    </div>
    <div class="step">
      <div class="step-mark">ii.</div>
      <div class="step-text">
        <h4>Socratic asks one back</h4>
        <p>Instead of the answer, you get the next question — the one that narrows the gap in your own reasoning.</p>
      </div>
    </div>
    <div class="step">
      <div class="step-mark">iii.</div>
      <div class="step-text">
        <h4>The idea gets a shape</h4>
        <p>A generated diagram, a spoken explanation, or an illustrated study sheet — whichever form fits what you're stuck on.</p>
      </div>
    </div>
    <div class="step">
      <div class="step-mark">iv.</div>
      <div class="step-text">
        <h4>You're tested on it, honestly</h4>
        <p>The exam room checks whether the understanding actually held, not just whether the conversation felt good.</p>
      </div>
    </div>
  </div>
</section>

<section class="cta-band" id="start">
  <h2>Enter the room.</h2>
  <p>No lecture. No script. Just the next good question.</p>
  <button class="btn-primary">Start a session</button>
</section>

<footer>
  Socratic Ai Tutor — think first, answer second.
</footer>

</body>
</html>
