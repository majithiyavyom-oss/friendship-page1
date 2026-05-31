# friendship-page1
Friend ship


<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>✨ For Riya — My Forever Person ✨</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;0,900;1,400&family=DM+Sans:wght@300;400;500&family=Dancing+Script:wght@600;700&display=swap" rel="stylesheet">
<style>
  :root {
    --rose: #f43f72;
    --blush: #ffd6e0;
    --lavender: #c084fc;
    --mint: #6ee7b7;
    --gold: #fbbf24;
    --sky: #38bdf8;
    --cream: #fff8f0;
    --deep: #1a0a2e;
    --mid: #3b1f5e;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--cream);
    color: var(--deep);
    overflow-x: hidden;
    cursor: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='24' height='24' viewBox='0 0 24 24'%3E%3Ctext y='20' font-size='20'%3E⭐%3C/text%3E%3C/svg%3E"), auto;
  }

  /* ── STARS CANVAS ── */
  #star-canvas {
    position: fixed; top: 0; left: 0;
    width: 100%; height: 100%;
    pointer-events: none; z-index: 0;
  }

  /* ── NAV ── */
  nav {
    position: fixed; top: 0; left: 0; right: 0;
    z-index: 100;
    display: flex; align-items: center; justify-content: center; gap: 1rem;
    padding: 1rem 2rem;
    background: rgba(255,248,240,0.85);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid rgba(244,63,114,0.15);
    flex-wrap: wrap;
  }

  nav a {
    text-decoration: none;
    font-size: 0.8rem; font-weight: 500; letter-spacing: 0.08em;
    color: var(--mid);
    padding: 0.35rem 0.9rem;
    border-radius: 999px;
    border: 1.5px solid transparent;
    transition: all 0.25s;
  }
  nav a:hover {
    border-color: var(--rose);
    color: var(--rose);
    background: rgba(244,63,114,0.07);
  }

  /* ── HERO ── */
  #hero {
    min-height: 100vh;
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    position: relative; z-index: 1;
    text-align: center;
    padding: 6rem 2rem 4rem;
  }

  .hero-badge {
    font-size: 0.75rem; letter-spacing: 0.2em; text-transform: uppercase;
    color: var(--rose);
    background: rgba(244,63,114,0.1);
    padding: 0.4rem 1.2rem; border-radius: 999px;
    border: 1px solid rgba(244,63,114,0.25);
    margin-bottom: 2rem;
    animation: fadeUp 0.8s ease both;
  }

  .hero-title {
    font-family: 'Playfair Display', serif;
    font-size: clamp(3.5rem, 12vw, 9rem);
    font-weight: 900;
    line-height: 0.95;
    background: linear-gradient(135deg, #f43f72 0%, #c084fc 40%, #fbbf24 80%);
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
    background-clip: text;
    animation: fadeUp 0.9s 0.1s ease both;
    margin-bottom: 0.5rem;
  }

  .hero-sub {
    font-family: 'Dancing Script', cursive;
    font-size: clamp(1.2rem, 4vw, 2rem);
    color: var(--lavender);
    animation: fadeUp 1s 0.2s ease both;
    margin-bottom: 2.5rem;
  }

  .hero-desc {
    max-width: 520px;
    font-size: 1rem; color: #7c6899; line-height: 1.8;
    animation: fadeUp 1.1s 0.3s ease both;
    margin-bottom: 3rem;
  }

  .hero-btns {
    display: flex; gap: 1rem; flex-wrap: wrap; justify-content: center;
    animation: fadeUp 1.2s 0.4s ease both;
  }

  .btn-primary {
    background: linear-gradient(135deg, var(--rose), var(--lavender));
    color: #fff; border: none; padding: 0.85rem 2rem;
    border-radius: 999px; font-size: 0.95rem; font-weight: 500;
    cursor: pointer; text-decoration: none;
    box-shadow: 0 8px 30px rgba(244,63,114,0.35);
    transition: transform 0.2s, box-shadow 0.2s;
  }
  .btn-primary:hover { transform: translateY(-3px); box-shadow: 0 12px 40px rgba(244,63,114,0.45); }

  .btn-outline {
    background: transparent; color: var(--rose);
    border: 2px solid var(--rose); padding: 0.83rem 2rem;
    border-radius: 999px; font-size: 0.95rem; font-weight: 500;
    cursor: pointer; text-decoration: none;
    transition: all 0.2s;
  }
  .btn-outline:hover { background: var(--rose); color: #fff; }

  .floating-emojis span {
    position: absolute;
    font-size: 2rem;
    animation: floatEmoji 6s ease-in-out infinite;
    pointer-events: none;
  }

  /* ── SECTIONS ── */
  section { position: relative; z-index: 1; padding: 6rem 2rem; }

  .section-label {
    font-size: 0.72rem; letter-spacing: 0.22em; text-transform: uppercase;
    color: var(--rose); margin-bottom: 0.75rem;
    font-weight: 500;
  }

  .section-title {
    font-family: 'Playfair Display', serif;
    font-size: clamp(2rem, 5vw, 3.5rem);
    font-weight: 700;
    line-height: 1.15;
    color: var(--deep);
    margin-bottom: 1.5rem;
  }

  .section-title em {
    font-style: italic;
    background: linear-gradient(135deg, var(--rose), var(--lavender));
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  /* ── PRAISES ── */
  #praises { background: linear-gradient(180deg, var(--cream) 0%, #f5e6ff 100%); }

  .praises-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 1.5rem;
    max-width: 1100px; margin: 3rem auto 0;
  }

  .praise-card {
    background: #fff;
    border-radius: 24px;
    padding: 2rem;
    box-shadow: 0 4px 30px rgba(192,132,252,0.12);
    border: 1px solid rgba(192,132,252,0.15);
    transition: transform 0.3s, box-shadow 0.3s;
    position: relative; overflow: hidden;
  }
  .praise-card::before {
    content: '';
    position: absolute; top: 0; left: 0; right: 0; height: 4px;
    background: var(--grad);
  }
  .praise-card:hover { transform: translateY(-6px); box-shadow: 0 16px 50px rgba(192,132,252,0.2); }

  .praise-emoji { font-size: 2.5rem; margin-bottom: 1rem; display: block; }
  .praise-title {
    font-family: 'Playfair Display', serif; font-size: 1.3rem; font-weight: 700;
    color: var(--deep); margin-bottom: 0.75rem;
  }
  .praise-text { font-size: 0.9rem; color: #7c6899; line-height: 1.75; }

  /* ── PROMISES ── */
  #promises { background: linear-gradient(180deg, #f5e6ff 0%, #ffe8f0 100%); }

  .promises-list {
    max-width: 750px; margin: 3rem auto 0;
    display: flex; flex-direction: column; gap: 1.25rem;
  }

  .promise-item {
    display: flex; align-items: flex-start; gap: 1.25rem;
    background: #fff; border-radius: 20px; padding: 1.75rem;
    box-shadow: 0 4px 20px rgba(244,63,114,0.08);
    border-left: 4px solid var(--rose);
    transition: transform 0.25s;
  }
  .promise-item:nth-child(even) { border-left-color: var(--lavender); }
  .promise-item:hover { transform: translateX(6px); }

  .promise-num {
    font-family: 'Playfair Display', serif; font-size: 2rem; font-weight: 900;
    color: var(--blush); line-height: 1; flex-shrink: 0; min-width: 2rem;
  }
  .promise-item:nth-child(even) .promise-num { color: #e9d5ff; }

  .promise-text { font-size: 0.95rem; color: var(--deep); line-height: 1.75; }
  .promise-text strong { color: var(--rose); }
  .promise-item:nth-child(even) .promise-text strong { color: var(--lavender); }

  /* ── GAMES ── */
  #games { background: linear-gradient(180deg, #ffe8f0 0%, #e8f5ff 100%); }

  .games-tabs {
    display: flex; gap: 0.75rem; flex-wrap: wrap; justify-content: center;
    margin: 2.5rem 0;
  }

  .game-tab {
    padding: 0.6rem 1.4rem; border-radius: 999px; border: 2px solid #e0d0f0;
    background: #fff; font-size: 0.85rem; font-weight: 500; cursor: pointer;
    transition: all 0.2s; color: var(--mid);
  }
  .game-tab.active {
    background: linear-gradient(135deg, var(--rose), var(--lavender));
    color: #fff; border-color: transparent;
    box-shadow: 0 6px 20px rgba(244,63,114,0.3);
  }

  .game-arena {
    max-width: 650px; margin: 0 auto;
    background: #fff; border-radius: 28px;
    padding: 2rem;
    box-shadow: 0 8px 50px rgba(192,132,252,0.15);
    border: 1px solid rgba(192,132,252,0.2);
    min-height: 380px;
    display: none;
  }
  .game-arena.active { display: block; }

  .game-title-bar {
    text-align: center; margin-bottom: 1.5rem;
  }
  .game-title-bar h3 {
    font-family: 'Playfair Display', serif; font-size: 1.6rem; color: var(--deep);
  }
  .game-title-bar p { font-size: 0.82rem; color: #9a82b8; margin-top: 0.25rem; }

  /* MEMORY GAME */
  #memory-grid {
    display: grid; grid-template-columns: repeat(4, 1fr); gap: 0.7rem;
    max-width: 380px; margin: 0 auto;
  }
  .mem-card {
    aspect-ratio: 1; border-radius: 12px; cursor: pointer;
    font-size: 1.5rem; display: flex; align-items: center; justify-content: center;
    background: linear-gradient(135deg, #f3e8ff, #fce7f3);
    border: 2px solid #e9d5ff; transition: transform 0.15s;
    user-select: none;
  }
  .mem-card:hover { transform: scale(1.05); }
  .mem-card.flipped { background: linear-gradient(135deg, var(--rose), var(--lavender)); border-color: transparent; }
  .mem-card.matched { background: linear-gradient(135deg, var(--mint), var(--sky)); border-color: transparent; cursor: default; }
  .mem-front { display: none; }
  .mem-card.flipped .mem-front, .mem-card.matched .mem-front { display: block; }
  .mem-back { font-size: 1rem; }
  .mem-card.flipped .mem-back, .mem-card.matched .mem-back { display: none; }

  /* BALLOON POP */
  #balloon-arena {
    position: relative; height: 320px;
    background: linear-gradient(180deg, #e0f2fe 0%, #bfdbfe 100%);
    border-radius: 18px; overflow: hidden;
  }
  .balloon {
    position: absolute; bottom: -80px;
    font-size: 2.2rem; cursor: pointer;
    animation: riseUp linear forwards;
    user-select: none; transition: transform 0.1s;
  }
  .balloon:hover { transform: scale(1.2); }
  .balloon.popped { animation: pop 0.3s ease forwards; pointer-events: none; }
  #balloon-score { text-align: center; font-size: 1.1rem; font-weight: 600; color: var(--mid); margin-bottom: 0.75rem; }

  /* TIC TAC TOE */
  #ttt-board {
    display: grid; grid-template-columns: repeat(3, 1fr);
    gap: 0.5rem; max-width: 270px; margin: 0 auto;
  }
  .ttt-cell {
    aspect-ratio: 1; border-radius: 14px;
    background: linear-gradient(135deg, #f3e8ff, #fce7f3);
    border: 2px solid #e9d5ff; font-size: 2rem;
    display: flex; align-items: center; justify-content: center;
    cursor: pointer; transition: all 0.2s;
    user-select: none;
  }
  .ttt-cell:hover:empty { background: linear-gradient(135deg, #fce7f3, #ede9fe); }
  .ttt-cell.win-cell { background: linear-gradient(135deg, var(--gold), #fde68a); border-color: var(--gold); }
  #ttt-status { text-align: center; font-size: 0.9rem; color: var(--mid); margin-bottom: 1rem; }

  /* CATCH STARS */
  #catch-arena {
    position: relative; height: 300px;
    background: linear-gradient(180deg, #1a0a2e 0%, #3b1f5e 100%);
    border-radius: 18px; overflow: hidden; cursor: none;
  }
  #catcher {
    position: absolute; bottom: 10px;
    width: 70px; height: 20px;
    background: linear-gradient(90deg, var(--gold), #fde68a);
    border-radius: 999px;
    box-shadow: 0 0 15px rgba(251,191,36,0.6);
    transform: translateX(-50%);
  }
  .falling-star {
    position: absolute; top: -30px; font-size: 1.5rem;
    animation: fallDown linear forwards;
    pointer-events: none; user-select: none;
  }
  #catch-score { text-align: center; font-size: 1.1rem; font-weight: 600; margin-bottom: 0.75rem; }
  #catch-lives { text-align: center; font-size: 1rem; margin-bottom: 0.75rem; color: var(--rose); }

  /* WORD SCRAMBLE */
  #scramble-word {
    font-family: 'Playfair Display', serif;
    font-size: 2.5rem; font-weight: 900; letter-spacing: 0.15em;
    text-align: center; margin: 1rem 0;
    background: linear-gradient(135deg, var(--rose), var(--lavender));
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
    background-clip: text;
  }
  #scramble-hint { text-align: center; font-size: 0.82rem; color: #9a82b8; margin-bottom: 1rem; }
  #scramble-input {
    width: 100%; padding: 0.85rem 1.25rem; border-radius: 14px;
    border: 2px solid #e9d5ff; font-size: 1rem; font-family: inherit;
    text-align: center; outline: none; transition: border 0.2s;
    letter-spacing: 0.1em;
  }
  #scramble-input:focus { border-color: var(--lavender); }
  #scramble-feedback {
    text-align: center; font-size: 0.9rem; margin-top: 0.75rem;
    min-height: 1.5rem; font-weight: 500;
  }
  #scramble-score-bar { text-align: center; font-size: 0.85rem; color: var(--mid); margin-bottom: 0.5rem; }

  /* COMMON GAME CONTROLS */
  .game-btn {
    display: block; margin: 1.25rem auto 0;
    padding: 0.65rem 1.8rem; border-radius: 999px;
    background: linear-gradient(135deg, var(--rose), var(--lavender));
    color: #fff; border: none; font-size: 0.9rem; font-weight: 500;
    cursor: pointer; box-shadow: 0 6px 20px rgba(244,63,114,0.3);
    transition: transform 0.15s;
  }
  .game-btn:hover { transform: scale(1.04); }
  .game-score {
    text-align: center; font-size: 1rem; color: var(--mid);
    font-weight: 600; margin-bottom: 0.5rem;
  }

  /* ── FOOTER ── */
  footer {
    background: var(--deep); color: #c4b0d9;
    text-align: center; padding: 4rem 2rem;
    position: relative; z-index: 1;
  }
  footer h2 {
    font-family: 'Dancing Script', cursive;
    font-size: clamp(2rem, 6vw, 4rem);
    color: #fff; margin-bottom: 1rem;
  }
  footer p { font-size: 0.9rem; line-height: 1.8; max-width: 480px; margin: 0 auto; }
  .footer-hearts {
    font-size: 2rem; margin-top: 2rem; letter-spacing: 0.5rem;
    animation: heartbeat 1.4s ease-in-out infinite;
  }

  /* ── CONFETTI ── */
  .confetti-piece {
    position: fixed; top: -10px; border-radius: 2px;
    animation: confettiFall linear forwards;
    pointer-events: none; z-index: 999;
  }

  /* ── ANIMATIONS ── */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(28px); }
    to { opacity: 1; transform: translateY(0); }
  }
  @keyframes floatEmoji {
    0%, 100% { transform: translateY(0) rotate(0deg); }
    50% { transform: translateY(-20px) rotate(10deg); }
  }
  @keyframes riseUp {
    to { bottom: 110%; }
  }
  @keyframes pop {
    0% { transform: scale(1); opacity: 1; }
    50% { transform: scale(1.5); opacity: 0.7; }
    100% { transform: scale(0); opacity: 0; }
  }
  @keyframes fallDown {
    to { top: 110%; }
  }
  @keyframes heartbeat {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.15); }
  }
  @keyframes confettiFall {
    to { top: 110vh; transform: rotate(720deg); }
  }

  /* ── RESPONSIVE ── */
  @media (max-width: 600px) {
    nav a { font-size: 0.72rem; padding: 0.3rem 0.7rem; }
    #memory-grid { grid-template-columns: repeat(4, 1fr); gap: 0.5rem; }
    .mem-card { font-size: 1.2rem; }
    .game-arena { padding: 1.25rem; }
    .praise-card { padding: 1.5rem; }
  }

  /* Scroll-reveal */
  .reveal { opacity: 0; transform: translateY(30px); transition: opacity 0.7s ease, transform 0.7s ease; }
  .reveal.visible { opacity: 1; transform: translateY(0); }

  /* Sparkle cursor trail */
  .cursor-sparkle {
    position: fixed; pointer-events: none; z-index: 9999;
    font-size: 1rem; animation: sparkleOut 0.7s ease forwards;
  }
  @keyframes sparkleOut {
    0% { opacity: 1; transform: scale(1) translateY(0); }
    100% { opacity: 0; transform: scale(0.3) translateY(-20px); }
  }
</style>
</head>
<body>

<canvas id="star-canvas"></canvas>

<!-- NAV -->
<nav>
  <a href="#hero">✨ Home</a>
  <a href="#praises">💖 She Is…</a>
  <a href="#promises">🌟 Promises</a>
  <a href="#games">🎮 Games</a>
</nav>

<!-- HERO -->
<section id="hero">
  <div class="floating-emojis">
    <span style="top:15%;left:8%;animation-delay:0s">🌸</span>
    <span style="top:20%;right:10%;animation-delay:0.8s">⭐</span>
    <span style="top:70%;left:5%;animation-delay:1.5s">🌺</span>
    <span style="top:75%;right:8%;animation-delay:0.4s">✨</span>
    <span style="top:40%;left:3%;animation-delay:2s">🦋</span>
    <span style="top:55%;right:4%;animation-delay:1.2s">🌙</span>
  </div>
  <div class="hero-badge">🎉 This page was made just for you</div>
  <h1 class="hero-title">RIYA</h1>
  <p class="hero-sub">The most wonderful person I know ✨</p>
  <p class="hero-desc">
    Hey Riya! This little corner of the internet is made entirely for you — because you deserve 
    your own universe, honestly. Get ready for some fun, some warmth, and a whole lot of ✨ <em>you</em>.
  </p>
  <div class="hero-btns">
    <a href="#praises" class="btn-primary">Read My Thoughts 💭</a>
    <a href="#games" class="btn-outline">Play Games 🎮</a>
  </div>
</section>

<!-- PRAISES -->
<section id="praises">
  <div style="max-width:1100px;margin:0 auto;">
    <p class="section-label reveal">things that make you extraordinary</p>
    <h2 class="section-title reveal">Everything that makes<br><em>Riya, Riya</em> 💫</h2>
    <div class="praises-grid">
      <div class="praise-card reveal" style="--grad: linear-gradient(90deg,#f43f72,#c084fc)">
        <span class="praise-emoji">✨</span>
        <div class="praise-title">Your Energy is Electric</div>
        <p class="praise-text">The moment you walk into a room, everything just gets brighter. You bring this infectious, unstoppable energy that makes everyone around you feel alive. That's such a rare, rare superpower.</p>
      </div>
      <div class="praise-card reveal" style="--grad: linear-gradient(90deg,#c084fc,#38bdf8)">
        <span class="praise-emoji">🧠</span>
        <div class="praise-title">Sharp Beyond Words</div>
        <p class="praise-text">The way your mind works is genuinely fascinating. You see connections others miss, say exactly the right thing at the right time, and somehow always know what's needed. Honestly, terrifyingly brilliant.</p>
      </div>
      <div class="praise-card reveal" style="--grad: linear-gradient(90deg,#38bdf8,#6ee7b7)">
        <span class="praise-emoji">💛</span>
        <div class="praise-title">The Kindest Heart</div>
        <p class="praise-text">You genuinely care, and not in a performative way — in the real, deep, "I'll show up for you at 2am" kind of way. The world is gentler because you're in it.</p>
      </div>
      <div class="praise-card reveal" style="--grad: linear-gradient(90deg,#fbbf24,#f43f72)">
        <span class="praise-emoji">😂</span>
        <div class="praise-title">Funniest Human Alive</div>
        <p class="praise-text">Your sense of humour is chef's kiss. The way you make jokes at the perfect moment, the timing, the delivery — no one can make me laugh the way you do. A true comedy genius.</p>
      </div>
      <div class="praise-card reveal" style="--grad: linear-gradient(90deg,#6ee7b7,#c084fc)">
        <span class="praise-emoji">🌺</span>
        <div class="praise-title">Effortlessly Beautiful</div>
        <p class="praise-text">Inside and out. Your warmth radiates through everything you do. And the confidence you carry yourself with? It's the most beautiful thing about you — you're just authentically, unapologetically you.</p>
      </div>
      <div class="praise-card reveal" style="--grad: linear-gradient(90deg,#c084fc,#fbbf24)">
        <span class="praise-emoji">🏆</span>
        <div class="praise-title">Strongest Person I Know</div>
        <p class="praise-text">You've faced things that would break most people, and you've come out the other side even more incredible. Your resilience, your strength — it genuinely amazes me every single day.</p>
      </div>
    </div>
  </div>
</section>

<!-- PROMISES -->
<section id="promises">
  <div style="max-width:750px;margin:0 auto;text-align:center;">
    <p class="section-label reveal">written from the heart</p>
    <h2 class="section-title reveal">My Promises to <em>You</em> 🌟</h2>
    <p class="reveal" style="font-size:0.95rem;color:#7c6899;line-height:1.8;">
      These aren't just words — they're commitments. Because you deserve someone who means what they say.
    </p>
  </div>
  <div class="promises-list">
    <div class="promise-item reveal">
      <div class="promise-num">01</div>
<p class="promise-text">I promise to always <strong>show up for you</strong> — whether you need a hug, a distraction, a pep talk, or someone to just sit in silence with. I'll be there, no questions asked, no matter when.</p>
    </div>
    <div class="promise-item reveal">
      <div class="promise-num">02</div>
      <p class="promise-text">I promise to <strong>celebrate every single one of your wins</strong> — the big ones, the tiny ones, and all the ones only you and I know about. Your joy is my joy, always.</p>
    </div>
    <div class="promise-item reveal">
      <div class="promise-num">03</div>
      <p class="promise-text">I promise to <strong>never let you doubt your worth</strong>. On the days you forget how extraordinary you are, I'll remind you — gently, loudly, annoyingly if I have to. 😄</p>
    </div>
    <div class="promise-item reveal">
      <div class="promise-num">04</div>
      <p class="promise-text">I promise to <strong>keep all your secrets</strong> locked up tighter than any vault. Your trust means everything to me, and I will never, ever betray it.</p>
    </div>
    <div class="promise-item reveal">
      <div class="promise-num">05</div>
      <p class="promise-text">I promise to <strong>grow with you</strong> — through every season, every change, every new version of you. You'll never have to pretend to be someone else around me. I'm here for all of it.</p>
    </div>
    <div class="promise-item reveal">
      <div class="promise-num">06</div>
      <p class="promise-text">I promise that <strong>this friendship is forever</strong>. Distance, time, life — none of it changes what you mean to me. You're stuck with me, Riya. Happily and forever. 🌸</p>
    </div>
  </div>
</section>

<!-- GAMES -->
<section id="games">
  <div style="max-width:700px;margin:0 auto;text-align:center;">
    <p class="section-label">let's have some fun!</p>
    <h2 class="section-title">Games Corner 🎮</h2>
    <p style="font-size:0.9rem;color:#7c6899;margin-bottom:0.5rem;">Pick a game and let's play!</p>
  </div>

  <div class="games-tabs">
    <button class="game-tab active" onclick="switchGame('memory')">🃏 Memory Match</button>
    <button class="game-tab" onclick="switchGame('balloon')">🎈 Balloon Pop</button>
    <button class="game-tab" onclick="switchGame('ttt')">⭕ Tic Tac Toe</button>
    <button class="game-tab" onclick="switchGame('catch')">⭐ Catch Stars</button>
    <button class="game-tab" onclick="switchGame('scramble')">🔤 Word Scramble</button>
  </div>

  <!-- MEMORY MATCH -->
  <div class="game-arena active" id="game-memory">
    <div class="game-title-bar">
      <h3>Memory Match 🃏</h3>
      <p>Find all the matching pairs!</p>
    </div>
    <div class="game-score" id="memory-score">Moves: 0 &nbsp;|&nbsp; Pairs: 0/8</div>
    <div id="memory-grid"></div>
    <button class="game-btn" onclick="initMemory()">🔄 New Game</button>
  </div>

  <!-- BALLOON POP -->
  <div class="game-arena" id="game-balloon">
    <div class="game-title-bar">
      <h3>Balloon Pop 🎈</h3>
      <p>Tap the balloons before they escape!</p>
    </div>
    <div id="balloon-score">Score: 0</div>
    <div id="balloon-arena"></div>
    <button class="game-btn" id="balloon-btn" onclick="startBalloon()">🎈 Start Game</button>
  </div>

  <!-- TIC TAC TOE -->
  <div class="game-arena" id="game-ttt">
    <div class="game-title-bar">
      <h3>Tic Tac Toe ⭕</h3>
      <p>You are ⭐ · Computer is 💜</p>
    </div>
    <div id="ttt-status">Your turn! Click a cell.</div>
    <div id="ttt-board"></div>
    <button class="game-btn" onclick="initTTT()">🔄 New Game</button>
  </div>

  <!-- CATCH STARS -->
  <div class="game-arena" id="game-catch">
    <div class="game-title-bar">
      <h3>Catch Stars ⭐</h3>
      <p>Move mouse/finger to catch the falling stars!</p>
    </div>
    <div id="catch-score">Score: 0</div>
    <div id="catch-lives">Lives: ❤️❤️❤️</div>
    <div id="catch-arena"></div>
    <button class="game-btn" id="catch-btn" onclick="startCatch()">⭐ Start Game</button>
  </div>

  <!-- WORD SCRAMBLE -->
  <div class="game-arena" id="game-scramble">
    <div class="game-title-bar">
      <h3>Word Scramble 🔤</h3>
      <p>Unscramble the word! (Riya-themed 💖)</p>
    </div>
    <div id="scramble-score-bar">Score: 0 / 10 words</div>
    <div id="scramble-word"></div>
    <div id="scramble-hint"></div>
    <input id="scramble-input" type="text" placeholder="Type your answer..." autocomplete="off" oninput="checkScramble()" />
    <div id="scramble-feedback"></div>
    <button class="game-btn" onclick="nextScramble(true)">⏭ Skip</button>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <h2>You're one in a billion, Riya ✨</h2>
  <p>This whole page exists because the world deserves to know just how incredible you are. Thank you for being you — unapologetically, beautifully, wonderfully you. 🌸</p>
  <div class="footer-hearts">💖 💛 💜 💙 🌸</div>
</footer>

<script>
// ── STAR CANVAS ──────────────────────────────────
const canvas = document.getElementById('star-canvas');
const ctx = canvas.getContext('2d');
let stars = [];

function resizeCanvas() {
  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;
}

function initStars() {
  stars = Array.from({length: 80}, () => ({
    x: Math.random() * canvas.width,
    y: Math.random() * canvas.height,
    r: Math.random() * 1.5 + 0.3,
    a: Math.random(),
    speed: Math.random() * 0.3 + 0.1,
    da: (Math.random() - 0.5) * 0.01
  }));
}

function drawStars() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  stars.forEach(s => {
    s.a += s.da;
    if (s.a < 0.1 || s.a > 1) s.da *= -1;
    ctx.beginPath();
    ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
    ctx.fillStyle = `rgba(192,132,252,${s.a})`;
    ctx.fill();
  });
  requestAnimationFrame(drawStars);
}

window.addEventListener('resize', () => { resizeCanvas(); initStars(); });
resizeCanvas(); initStars(); drawStars();

// ── CURSOR SPARKLE ────────────────────────────────
document.addEventListener('mousemove', e => {
  if (Math.random() > 0.7) {
    const s = document.createElement('div');
    s.className = 'cursor-sparkle';
    s.textContent = ['✨','⭐','🌸','💫','✦'][Math.floor(Math.random()*5)];
    s.style.left = e.clientX + 'px';
    s.style.top = e.clientY + 'px';
    document.body.appendChild(s);
    setTimeout(() => s.remove(), 700);
  }
});

// ── SCROLL REVEAL ─────────────────────────────────
const observer = new IntersectionObserver(entries => {
  entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('visible'); });
}, { threshold: 0.1 });
document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

// ── GAME SWITCHER ─────────────────────────────────
function switchGame(id) {
  document.querySelectorAll('.game-arena').forEach(a => a.classList.remove('active'));
  document.querySelectorAll('.game-tab').forEach(t => t.classList.remove('active'));
  document.getElementById('game-' + id).classList.add('active');
  event.target.classList.add('active');

  if (id === 'memory') initMemory();
  if (id === 'ttt') initTTT();
  if (id === 'scramble') initScramble();
}

// ── CONFETTI ──────────────────────────────────────
function launchConfetti() {
  const colors = ['#f43f72','#c084fc','#fbbf24','#6ee7b7','#38bdf8'];
  for (let i = 0; i < 60; i++) {
    const c = document.createElement('div');
    c.className = 'confetti-piece';
    c.style.cssText = `
      left: ${Math.random() * 100}vw;
      width: ${6 + Math.random() * 8}px;
      height: ${10 + Math.random() * 10}px;
      background: ${colors[Math.floor(Math.random() * colors.length)]};
      animation-duration: ${1.5 + Math.random() * 2}s;
      animation-delay: ${Math.random() * 0.5}s;
      transform: rotate(${Math.random() * 360}deg);
    `;
    document.body.appendChild(c);
    setTimeout(() => c.remove(), 3000);
  }
}

// ═══════════════════════════════════════════════════
// GAME 1: MEMORY MATCH
// ═══════════════════════════════════════════════════
const memEmojis = ['🌸','⭐','🦋','🌺','💫','🎀','🌈','✨'];
let memCards = [], memFlipped = [], memMoves = 0, memPairs = 0, memBusy = false;

function initMemory() {
  memMoves = 0; memPairs = 0; memFlipped = []; memBusy = false;
  const grid = document.getElementById('memory-grid');
  const doubles = [...memEmojis, ...memEmojis].sort(() => Math.random() - 0.5);
  grid.innerHTML = '';
  memCards = doubles.map((emoji, i) => {
    const card = document.createElement('div');
    card.className = 'mem-card';
    card.innerHTML = `<span class="mem-front">${emoji}</span><span class="mem-back">❓</span>`;
    card.dataset.emoji = emoji;
    card.dataset.idx = i;
    card.onclick = () => flipCard(card);
    grid.appendChild(card);
    return card;
  });
  updateMemScore();
}

function flipCard(card) {
  if (memBusy || card.classList.contains('flipped') || card.classList.contains('matched')) return;
  card.classList.add('flipped');
  memFlipped.push(card);
  if (memFlipped.length === 2) {
    memBusy = true; memMoves++;
    updateMemScore();
    const [a, b] = memFlipped;
    if (a.dataset.emoji === b.dataset.emoji) {
      a.classList.add('matched'); b.classList.add('matched');
      memPairs++;
      memFlipped = []; memBusy = false;
      updateMemScore();
      if (memPairs === 8) { setTimeout(() => { launchConfetti(); alert('🎉 Yay Riya! You matched them all! You\'re amazing!'); }, 300); }
    } else {
      setTimeout(() => {
        a.classList.remove('flipped'); b.classList.remove('flipped');
        memFlipped = []; memBusy = false;
      }, 900);
    }
  }
}

function updateMemScore() {
  document.getElementById('memory-score').textContent = `Moves: ${memMoves} | Pairs: ${memPairs}/8`;
}

initMemory();

// ═══════════════════════════════════════════════════
// GAME 2: BALLOON POP
// ═══════════════════════════════════════════════════
let balloonScore = 0, balloonInterval = null, balloonActive = false;
const balloonEmojis = ['🎈','🌸','⭐','🦋','🌺','💜','🌈'];

function startBalloon() {
  if (balloonActive) return;
  balloonActive = true; balloonScore = 0;
  document.getElementById('balloon-score').textContent = 'Score: 0';
  document.getElementById('balloon-btn').textContent = '⏹ Stop';
  document.getElementById('balloon-btn').onclick = stopBalloon;
  const arena = document.getElementById('balloon-arena');
  arena.innerHTML = '';
  balloonInterval = setInterval(() => spawnBalloon(arena), 800);
}

function spawnBalloon(arena) {
  const b = document.createElement('div');
  b.className = 'balloon';
  b.textContent = balloonEmojis[Math.floor(Math.random() * balloonEmojis.length)];
  b.style.left = (10 + Math.random() * 80) + '%';
  const dur = 2 + Math.random() * 2;
  b.style.animationDuration = dur + 's';
  b.onclick = () => {
    if (b.classList.contains('popped')) return;
    b.classList.add('popped');
    balloonScore++;
    document.getElementById('balloon-score').textContent = `Score: ${balloonScore}`;
    setTimeout(() => b.remove(), 300);
    if (balloonScore > 0 && balloonScore % 10 === 0) launchConfetti();
  };
  arena.appendChild(b);
  setTimeout(() => { if (b.parentNode) b.remove(); }, dur * 1000);
}

function stopBalloon() {
  clearInterval(balloonInterval); balloonActive = false;
  document.getElementById('balloon-btn').textContent = '🎈 Start Game';
  document.getElementById('balloon-btn').onclick = startBalloon;
  alert(`🎉 Great job, Riya! You popped ${balloonScore} balloons!`);
}

// ═══════════════════════════════════════════════════
// GAME 3: TIC TAC TOE
// ═══════════════════════════════════════════════════
let tttBoard, tttActive;

function initTTT() {
  tttBoard = Array(9).fill(null);
  tttActive = true;
  renderTTT();
  document.getElementById('ttt-status').textContent = 'Your turn! Click a cell.';
}

function renderTTT(winLine = []) {
  const board = document.getElementById('ttt-board');
  board.innerHTML = '';
  tttBoard.forEach((val, i) => {
    const cell = document.createElement('div');
    cell.className = 'ttt-cell' + (winLine.includes(i) ? ' win-cell' : '');
    cell.textContent = val === 'X' ? '⭐' : val === 'O' ? '💜' : '';
    if (!val && tttActive) cell.onclick = () => tttMove(i);
    board.appendChild(cell);
  });
}

function tttMove(i) {
  if (!tttActive || tttBoard[i]) return;
  tttBoard[i] = 'X';
  const win = checkWinTTT(tttBoard);
  if (win) {
    renderTTT(win.line);
    document.getElementById('ttt-status').textContent = '🎉 Riya wins! You\'re unstoppable!';
    tttActive = false; launchConfetti(); return;
  }
  if (tttBoard.every(c => c)) {
    renderTTT(); document.getElementById('ttt-status').textContent = '🤝 It\'s a draw!';
    tttActive = false; return;
  }
  renderTTT();
  document.getElementById('ttt-status').textContent = '🤖 Computer thinking…';
  setTimeout(() => {
    tttBoard = aiMoveTTT(tttBoard);
    const aiWin = checkWinTTT(tttBoard);
    if (aiWin) {
      renderTTT(aiWin.line);
      document.getElementById('ttt-status').textContent = '💜 Computer wins! Try again!';
      tttActive = false;
    } else if (tttBoard.every(c => c)) {
      renderTTT(); document.getElementById('ttt-status').textContent = '🤝 It\'s a draw!';
      tttActive = false;
    } else {
      renderTTT(); document.getElementById('ttt-status').textContent = 'Your turn! ⭐';
    }
  }, 500);
}

function checkWinTTT(b) {
  const lines = [[0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]];
  for (const l of lines) {
    if (b[l[0]] && b[l[0]] === b[l[1]] && b[l[1]] === b[l[2]]) return { winner: b[l[0]], line: l };
  }
  return null;
}

function minimax(b, isMax) {
  const win = checkWinTTT(b);
  if (win) return win.winner === 'O' ? 10 : -10;
  if (b.every(c => c)) return 0;
  let best = isMax ? -Infinity : Infinity;
  for (let i = 0; i < 9; i++) {
    if (!b[i]) {
      b[i] = isMax ? 'O' : 'X';
      const score = minimax(b, !isMax);
      b[i] = null;
      best = isMax ? Math.max(best, score) : Math.min(best, score);
    }
  }
  return best;
}

function aiMoveTTT(b) {
  const nb = [...b];
  let best = -Infinity, bestIdx = -1;
  for (let i = 0; i < 9; i++) {
    if (!nb[i]) {
      nb[i] = 'O';
      const score = minimax(nb, false);
      nb[i] = null;
      if (score > best) { best = score; bestIdx = i; }
    }
  }
  if (bestIdx !== -1) nb[bestIdx] = 'O';
  return nb;
}

initTTT();

// ═══════════════════════════════════════════════════
// GAME 4: CATCH STARS
// ═══════════════════════════════════════════════════
let catchScore = 0, catchLives = 3, catchActive = false;
let catchInterval = null, catcherX = 50;
const catchStarEmojis = ['⭐','🌟','💫','✨','🌠'];

function startCatch() {
  if (catchActive) return;
  catchScore = 0; catchLives = 3; catchActive = true;
  document.getElementById('catch-score').textContent = 'Score: 0';
  document.getElementById('catch-lives').textContent = 'Lives: ❤️❤️❤️';
  document.getElementById('catch-btn').style.display = 'none';

  const arena = document.getElementById('catch-arena');
  const catcher = document.createElement('div');
  catcher.id = 'catcher';
  catcher.style.left = '50%';
  arena.appendChild(catcher);

  // Mouse/touch control
  arena.onmousemove = e => {
    const rect = arena.getBoundingClientRect();
    catcherX = ((e.clientX - rect.left) / rect.width) * 100;
    catcherX = Math.max(5, Math.min(95, catcherX));
    catcher.style.left = catcherX + '%';
  };
  arena.ontouchmove = e => {
    e.preventDefault();
    const rect = arena.getBoundingClientRect();
    catcherX = ((e.touches[0].clientX - rect.left) / rect.width) * 100;
    catcherX = Math.max(5, Math.min(95, catcherX));
    catcher.style.left = catcherX + '%';
  };

  catchInterval = setInterval(() => spawnStar(arena, catcher), 900);
}

function spawnStar(arena, catcher) {
  if (!catchActive) return;
  const star = document.createElement('div');
  star.className = 'falling-star';
  star.textContent = catchStarEmojis[Math.floor(Math.random() * catchStarEmojis.length)];
  const leftPct = 5 + Math.random() * 90;
  star.style.left = leftPct + '%';
  const dur = 2 + Math.random() * 1.5;
  star.style.animationDuration = dur + 's';
  arena.appendChild(star);

  const checkHit = setInterval(() => {
    if (!star.parentNode) { clearInterval(checkHit); return; }
    const starRect = star.getBoundingClientRect();
    const catchRect = catcher.getBoundingClientRect();
    if (starRect.bottom >= catchRect.top && starRect.bottom <= catchRect.bottom + 20 &&
        starRect.right >= catchRect.left && starRect.left <= catchRect.right) {
      star.remove(); clearInterval(checkHit);
      catchScore++;
      document.getElementById('catch-score').textContent = `Score: ${catchScore}`;
      if (catchScore % 5 === 0) launchConfetti();
    }
  }, 50);

  setTimeout(() => {
    if (star.parentNode) {
      star.remove(); clearInterval(checkHit);
      catchLives--;
      const hearts = ['','❤️','❤️❤️','❤️❤️❤️'];
      document.getElementById('catch-lives').textContent = `Lives: ${hearts[catchLives] || ''}`;
      if (catchLives <= 0) endCatch(arena);
    }
  }, dur * 1000 + 200);
}

function endCatch(arena) {
  catchActive = false;
  clearInterval(catchInterval);
  arena.onmousemove = null;
  arena.ontouchmove = null;
  document.getElementById('catch-btn').style.display = 'block';
  document.getElementById('catch-btn').textContent = '🔄 Play Again';
  setTimeout(() => alert(`⭐ Riya scored ${catchScore} stars! Brilliant!`), 100);
}

// ═══════════════════════════════════════════════════
// GAME 5: WORD SCRAMBLE
// ═══════════════════════════════════════════════════
const scrambleWords = [
  { word: 'RIYA', hint: '💖 It\'s you!' },
  { word: 'SUNSHINE', hint: '☀️ What you bring everywhere' },
  { word: 'SPARKLE', hint: '✨ Your energy' },
  { word: 'BESTFRIEND', hint: '👯 What you are to me' },
  { word: 'WONDERFUL', hint: '🌟 One word that describes you' },
  { word: 'KINDNESS', hint: '💛 Your superpower' },
  { word: 'HAPPINESS', hint: '😄 What you give people' },
  { word: 'MAGICAL', hint: '🪄 You, basically' },
  { word: 'AMAZING', hint: '🏆 Yep, you' },
  { word: 'BEAUTIFUL', hint: '🌺 Inside and out' }
];

let scrambleIdx = 0, scrambleScore = 0, scrambleList = [];

function scramble(word) {
  let arr = word.split('');
  do { arr.sort(() => Math.random() - 0.5); } while (arr.join('') === word && word.length > 1);
  return arr.join('');
}

function initScramble() {
  scrambleScore = 0; scrambleIdx = 0;
  scrambleList = [...scrambleWords].sort(() => Math.random() - 0.5);
  nextScramble(false);
}

function nextScramble(skip) {
  if (skip && scrambleIdx < scrambleList.length) scrambleIdx++;
  if (scrambleIdx >= scrambleList.length) {
    document.getElementById('scramble-word').textContent = '🎉 Done!';
    document.getElementById('scramble-hint').textContent = `You got ${scrambleScore} out of 10!`;
    document.getElementById('scramble-input').style.display = 'none';
    launchConfetti();
    return;
  }
  const item = scrambleList[scrambleIdx];
  document.getElementById('scramble-word').textContent = scramble(item.word);
  document.getElementById('scramble-hint').textContent = `Hint: ${item.hint}`;
  document.getElementById('scramble-input').value = '';
  document.getElementById('scramble-input').style.display = '';
  document.getElementById('scramble-feedback').textContent = '';
  document.getElementById('scramble-score-bar').textContent = `Score: ${scrambleScore} / ${scrambleList.length} words`;
}

function checkScramble() {
  const input = document.getElementById('scramble-input').value.trim().toUpperCase();
  const correct = scrambleList[scrambleIdx].word;
  if (input === correct) {
    scrambleScore++;
    document.getElementById('scramble-feedback').textContent = '🎉 Correct! Brilliant!';
    document.getElementById('scramble-feedback').style.color = '#6ee7b7';
    scrambleIdx++;
    setTimeout(nextScramble, 900);
  } else if (input.length === correct.length) {
    document.getElementById('scramble-feedback').textContent = '❌ Not quite, try again!';
    document.getElementById('scramble-feedback').style.color = '#f43f72';
  }
}

initScramble();
</script>
</body>
</html>
