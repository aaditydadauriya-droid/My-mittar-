<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#180b2c">
<title>FOR MY MITTAR</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@500;600;700&display=swap');
:root{--pink:#ff8bc9;--lav:#c7a5ff}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;color:#fff;font-family:'DM Sans',sans-serif;background:radial-gradient(ellipse at 12% 12%,#69265e 0,transparent 38%),radial-gradient(ellipse at 88% 80%,#43236f 0,transparent 40%),linear-gradient(145deg,#10091e,#241039 55%,#160b2b);overflow-x:hidden}
body:before{content:"";position:fixed;inset:0;pointer-events:none;opacity:.18;background-image:radial-gradient(#fff 1px,transparent 1px);background-size:38px 38px}
main{position:relative;z-index:1;min-height:100svh;display:grid;place-items:center;padding:24px 14px}
.screen{width:min(100%,600px);text-align:center;display:none;animation:enter .7s ease both}
.screen.active{display:block}
@keyframes enter{from{opacity:0;transform:translateY(18px) scale(.98)}to{opacity:1;transform:none}}
h1,h2,.serif{font-family:'Playfair Display',serif}
h1{font-size:clamp(39px,10vw,66px);line-height:1.04;margin:17px 0;color:#ffe4f4;text-shadow:0 0 32px #ff7bc477}
h2{font-size:clamp(29px,7vw,43px);margin:12px 0;color:#ffe1f2}
p{line-height:1.75;color:#eadcf4;font-size:15px}
.eyebrow{font-size:10px;letter-spacing:.25em;text-transform:uppercase;color:#e8c6ff;font-weight:700}
.glass{background:linear-gradient(145deg,#ffffff1e,#ffffff09);border:1px solid #ffc3e83d;box-shadow:0 24px 80px #08031377,inset 0 1px 0 #ffffff24;backdrop-filter:blur(18px);border-radius:28px;padding:clamp(23px,6vw,40px)}
.pill{display:inline-block;border:1px solid #ffc5e655;background:#ffb4dc14;color:#ffd7ee;padding:8px 13px;border-radius:99px;font-size:10px;letter-spacing:.1em}
button{font:700 14px 'DM Sans',sans-serif;color:#35132f;border:0;border-radius:99px;padding:15px 24px;background:linear-gradient(110deg,#ffd0e9,#ff82c6 55%,#d9b5ff);box-shadow:0 8px 28px #ff72bc55,inset 0 1px 0 #fff9;cursor:pointer;transition:.2s}
button:hover{transform:translateY(-3px);filter:brightness(1.08)}
button:active{transform:scale(.97)}
.secondary{background:#ffffff13;color:#ffe5f4;border:1px solid #ffffff3d;box-shadow:none}
.gift-wrap{width:190px;height:190px;margin:23px auto 19px;position:relative;display:grid;place-items:center;filter:drop-shadow(0 0 28px #ff6fbe66)}
.gift{width:142px;height:112px;position:relative;margin-top:35px;background:linear-gradient(135deg,#ff9dce,#b67bff);border-radius:12px 12px 18px 18px;box-shadow:inset -12px -10px 20px #612b8566,0 18px 35px #09031388;animation:bob 3s ease-in-out infinite}
.gift:before{content:"";position:absolute;left:-8px;right:-8px;top:-20px;height:30px;border-radius:9px;background:linear-gradient(110deg,#ffd5eb,#ff8ac8,#d4aaff)}
.gift:after{content:"";position:absolute;top:-20px;bottom:0;left:58px;width:25px;background:linear-gradient(90deg,#ffe3f1,#ffb5dc,#c99bff)}
.lid{position:absolute;z-index:2;width:160px;height:28px;top:29px;border-radius:9px;background:linear-gradient(110deg,#ffd5eb,#ff8ac8,#d4aaff);box-shadow:0 8px 14px #0d061b66;transform-origin:12% 90%;transition:transform .8s,opacity .5s}
.bow{position:absolute;z-index:3;top:5px;width:62px;height:36px;border:10px solid #ffb7dc;border-radius:50% 50% 8px 50%;transform:rotate(-16deg)}
.bow:after{content:"";position:absolute;width:62px;height:36px;border:10px solid #d8b2ff;border-radius:50% 50% 50% 8px;left:22px;top:-8px;transform:rotate(28deg)}
.gift-wrap.open .lid{transform:translate(-38px,-85px) rotate(-30deg);opacity:.65}
.gift-wrap.open .bow{opacity:0;transform:translate(-38px,-85px) rotate(-30deg)}
@keyframes bob{50%{transform:translateY(-9px)}}
.letter{max-width:470px;margin:22px auto 0;padding:24px 23px;text-align:left;border-radius:18px;background:linear-gradient(145deg,#fff0f8,#f3e5ff);color:#54274f;box-shadow:0 20px 55px #08031366;position:relative}
.letter:before{content:"";position:absolute;inset:8px;border:1px solid #d89cc8;border-radius:12px;pointer-events:none}
.letter h3{font:600 24px 'Playfair Display',serif;color:#8a3975;margin:0 0 10px;position:relative}
.letter p{color:#663b61;font-size:14px;line-height:1.75;margin:10px 0;position:relative}
.sign{font:600 19px 'Playfair Display',serif!important;text-align:right;color:#9d4b8a!important}
.heart{font-size:76px;display:block;filter:drop-shadow(0 0 24px #ff73be);animation:beat 1.4s infinite}
@keyframes beat{0%,100%{transform:scale(1)}15%{transform:scale(1.13)}30%{transform:scale(1)}45%{transform:scale(1.08)}}
.question{font:700 clamp(32px,8vw,51px) 'Playfair Display',serif;color:#ffe1f2;line-height:1.15;margin:18px 0}
.choices{display:flex;gap:12px;justify-content:center;flex-wrap:wrap;margin-top:24px}
.note{min-height:23px;color:#ffd2e9;font-size:13px;margin-top:15px}
.final-heart{font-size:88px;animation:beat 1.2s infinite;filter:drop-shadow(0 0 30px #ff70c2)}
.footer{font-size:10px;color:#cbb8dc;margin-top:23px;letter-spacing:.12em}
.float{position:fixed;z-index:0;bottom:-35px;left:var(--x);font-size:var(--s);opacity:0;pointer-events:none;animation:floatUp var(--t) linear forwards}
@keyframes floatUp{0%{transform:translateY(0) rotate(0);opacity:0}10%{opacity:.8}100%{transform:translateY(-110vh) rotate(35deg);opacity:0}}
.spark{position:fixed;z-index:0;width:4px;height:4px;border-radius:50%;background:#ffe1f3;box-shadow:0 0 12px 3px #ff8bc8;pointer-events:none;animation:twinkle 2.5s ease-in-out infinite alternate}
@keyframes twinkle{to{opacity:1;transform:scale(1.5)}}
@media(max-width:420px){.glass{border-radius:23px;padding:24px 18px}button{padding:14px 19px}}
@media(prefers-reduced-motion:reduce){*,*:before,*:after{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<main>
<section class="screen active" id="welcome">
 <div class="eyebrow">A little midnight magic · 2027</div>
 <div class="glass">
  <span class="pill">A SURPRISE MADE JUST FOR YOU</span>
  <h1>Hey, Mittar! 💗</h1>
  <p>Someone has a little surprise for you…<br>Ready to unwrap a little happiness?</p>
  <div class="gift-wrap" id="gift"><div class="bow"></div><div class="lid"></div><div class="gift"></div></div>
  <button id="openGift">🎁 Open your gift</button>
  <div class="footer">MADE WITH LOVE · FROM AADI</div>
 </div>
</section>
<section class="screen" id="letterScreen">
 <div class="eyebrow">A little note from my heart</div>
 <div class="glass">
  <span class="pill">JUST FOR YOU, ANKITA</span>
  <h2>Dear Mittar… 💌</h2>
  <div class="letter">
   <h3>My favourite person,</h3>
   <p>You were the best person I met in 2026, and I'm so glad our paths crossed. 💗</p>
   <p>I hope 2027 brings you all the happiness your heart wishes for.</p>
   <p>Here's to more smiles, sweet memories and lovely moments together. ✨</p>
   <p class="sign">Happy New Year, Mittar!<br>— Aadi ❤️</p>
  </div>
  <p style="margin:19px 0">One more little thing…</p>
  <button id="toQuestion">Tap for one last question ✨</button>
 </div>
</section>
<section class="screen" id="questionScreen">
 <div class="eyebrow"></div>
 <div class="glass">
  <span class="heart">💗</span>
  <div class="question">Mittar, do you love me? 🥺</div>
  <p>Just a little question from Aadi to you.</p>
  <div class="choices"><button id="yes">YESSS! ❤️</button><button class="secondary" id="ofcourse">Of course! 💕</button></div>
  <div class="note" id="choiceNote" aria-live="polite"></div>
 </div>
</section>
<section class="screen" id="finalScreen">
 <div class="glass">
  <div class="eyebrow">A new year · A sweet new chapter</div>
  <div class="final-heart">❤️‍🩹</div>
  <h1> MITTAR! </h1>
  <h2 style="font-size:clamp(25px,6vw,35px)">You made 2026 special.</h2>
  <p>Here's to making 2027 even more beautiful, with more smiles, memories and little moments to treasure. ✨</p>
  <p class="serif" style="font-size:25px;color:#ffc5e4">Happy New Year, Ankita!</p>
  <p style="font-weight:700;color:#ffe4f4">Lots of love, Your Futur Husband Aadi ❤️</p>
  <div class="footer">Where You Want To Go With Me ??</div>
 </div>
</section>
</main>
<script>
const screens=[...document.querySelectorAll('.screen')];
function show(id){screens.forEach(s=>s.classList.toggle('active',s.id===id));window.scrollTo({top:0,behavior:'smooth'});}
function floatHeart(){const e=document.createElement('span');e.className='float';e.textContent=['✨','💗','✦'][Math.floor(Math.random()*5)];e.style.setProperty('--x',Math.random()*100+'vw');e.style.setProperty('--s',(13+Math.random()*25)+'px');e.style.setProperty('--t',(5+Math.random()*5)+'s');document.body.appendChild(e);setTimeout(()=>e.remove(),10500)}
function burst(n=22){for(let i=0;i<n;i++)setTimeout(floatHeart,i*45)}
for(let i=0;i<30;i++){const s=document.createElement('i');s.className='spark';s.style.left=Math.random()*100+'vw';s.style.top=Math.random()*100+'vh';s.style.opacity=Math.random();s.style.animationDelay=Math.random()*3+'s';document.body.appendChild(s)}
setInterval(()=>{if(Math.random()>.25)floatHeart()},1000);
document.getElementById('openGift').addEventListener('click',()=>{document.getElementById('gift').classList.add('open');burst(32);const b=document.getElementById('openGift');b.disabled=true;b.textContent='Your surprise is opening…';setTimeout(()=>show('letterScreen'),950)});
document.getElementById('toQuestion').addEventListener('click',()=>{show('questionScreen');burst(12)});
function answer(){document.getElementById('choiceNote').textContent='You just made this surprise even sweeter! 💞';burst(28);setTimeout(()=>show('finalScreen'),1100)}
document.getElementById('yes').addEventListener('click',answer);
document.getElementById('ofcourse').addEventListener('click',answer);
document.getElementById('celebrate').addEventListener('click',()=>burst(45));
</script>
</body>
</html>
