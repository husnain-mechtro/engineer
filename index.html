<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Husnain Shaheen, Mechatronics Engineering</title>
<meta name="description" content="Portfolio of Husnain Shaheen, Mechatronics Engineering student at Air University, Islamabad. Featuring SenseSafe, an ESP32 gas detection prototype.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Archivo:wdth,wght@62..125,100..900&display=swap" rel="stylesheet">
<style>
@property --bg{syntax:'<color>';inherits:true;initial-value:#000}
@property --fg{syntax:'<color>';inherits:true;initial-value:#fff}
:root{--bg:#000;--fg:#fff;--pad:clamp(20px,4.5vw,72px);--dim:color-mix(in srgb,var(--fg) 58%,var(--bg));--line:color-mix(in srgb,var(--fg) 17%,var(--bg));transition:--bg .5s,--fg .5s}
:root.alarm{--bg:#fff;--fg:#000}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--fg);font:400 17px/1.6 Archivo,system-ui,sans-serif;-webkit-font-smoothing:antialiased;overflow-x:clip}
a{color:inherit;text-decoration:none}
a:focus-visible,button:focus-visible{outline:2px solid var(--fg);outline-offset:4px}
::selection{background:var(--fg);color:var(--bg)}

nav{position:fixed;inset:0 0 auto;z-index:9;display:flex;justify-content:space-between;align-items:center;padding:18px var(--pad);font-size:15px;background:color-mix(in srgb,var(--bg) 72%,transparent);backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px)}
nav div{display:flex;gap:clamp(16px,3vw,36px)}
nav div a{color:var(--dim)}nav a:hover{color:var(--fg)}
nav>a{font-weight:700}

.hero{position:relative;height:100svh;min-height:620px;display:flex;flex-direction:column;justify-content:flex-end;padding:90px var(--pad) 28px}
#gas{position:absolute;inset:0;width:100%;height:100%}
.hero>:not(#gas){position:relative}
h1{font-weight:850;font-stretch:125%;letter-spacing:-.045em;line-height:.82;text-transform:none;pointer-events:none}
h1 span{display:block;white-space:nowrap;width:max-content;font-size:14vw}
h1 span+span{font-weight:150}
.sub{display:flex;justify-content:space-between;gap:24px;flex-wrap:wrap;margin:32px 0 28px}
.sub p{max-width:30em;font-size:clamp(1.05rem,1.6vw,1.3rem);line-height:1.45}
.panel{display:grid;grid-template-columns:auto 1fr auto;gap:clamp(16px,4vw,56px);align-items:center;border-top:1px solid var(--line);padding-top:22px}
.num{font-size:clamp(2.6rem,5vw,4.2rem);font-weight:250;font-stretch:70%;line-height:1;font-variant-numeric:tabular-nums;min-width:2.3em}
.meter{position:relative;height:2px;background:var(--line)}
.meter i{position:absolute;left:0;top:0;height:2px;background:var(--fg)}
.meter b{position:absolute;left:80.6%;top:-9px;width:1px;height:20px;background:var(--fg)}
.meter small{position:absolute;left:80.6%;bottom:14px;transform:translateX(-50%);white-space:nowrap;font-size:13px;color:var(--dim)}
.status{font-size:14px;color:var(--dim);margin-top:12px}
.status strong{color:var(--fg)}
#hold{font:600 16px Archivo,system-ui,sans-serif;color:var(--fg);background:var(--bg);border:1.5px solid var(--fg);border-radius:99px;padding:18px 30px;cursor:pointer;user-select:none;-webkit-user-select:none;-webkit-touch-callout:none;touch-action:none}
#hold:hover,#hold.on{background:var(--fg);color:var(--bg)}
@media(max-width:700px){.panel{grid-template-columns:auto 1fr}#hold{grid-column:1/-1}}

.wrap{padding:0 var(--pad);max-width:1440px;margin:0 auto}
.say{font-size:clamp(2rem,5.2vw,4.6rem);line-height:1.12;letter-spacing:-.028em;font-weight:500;max-width:19em;padding:clamp(120px,22vh,240px) 0}
.say span{opacity:.16;transition:opacity .35s}.say span.lit{opacity:1}
h2{font-size:clamp(2.8rem,11vw,10rem);font-weight:850;font-stretch:125%;line-height:.9;letter-spacing:-.04em;overflow-wrap:anywhere}
h3{font-size:clamp(1.5rem,2.6vw,2.2rem);line-height:1.15;letter-spacing:-.015em;margin-bottom:14px}
.lead{max-width:30em;font-size:clamp(1.1rem,1.8vw,1.4rem);color:var(--dim);margin-top:24px}

.story{display:grid;grid-template-columns:1.25fr 1fr;gap:6vw;margin-top:72px}
.stage{position:sticky;top:76px;height:calc(100svh - 100px);display:flex;align-items:center;background:var(--bg)}
.stage svg{width:100%;height:auto;max-height:100%;overflow:visible;font-family:Archivo,system-ui,sans-serif}
.part{opacity:.2;transition:opacity .5s}.part.on{opacity:1}
.part rect,.part circle,.part path{fill:none;stroke:var(--fg);stroke-width:1.5}
.part text{fill:var(--fg);font-size:17px;font-weight:600;text-anchor:middle}
.part text.s{font-size:13px;font-weight:400;opacity:.65}
.part.on .wire{stroke-dasharray:7 7;animation:run .6s linear infinite}
@keyframes run{to{stroke-dashoffset:-14}}
.step{min-height:74svh;display:flex;flex-direction:column;justify-content:center;opacity:.25;transition:opacity .4s}
.step.on{opacity:1}
.step p{max-width:24em;font-size:1.15rem}
@media(max-width:860px){.story{display:block}.stage{height:44svh;top:58px;z-index:2;border-bottom:1px solid var(--line)}.step{min-height:56svh}}

.block{padding-top:clamp(100px,16vw,200px)}
.rows{margin-top:64px}
.row{display:grid;grid-template-columns:1fr 1.4fr;gap:24px;padding:44px 0;border-top:1px solid var(--line)}
.row p{max-width:32em;font-size:1.15rem}
@media(max-width:700px){.row{grid-template-columns:1fr;gap:4px;padding:32px 0}}
dl{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:1px;background:var(--line);border-block:1px solid var(--line);margin-top:40px}
dl div{background:var(--bg);padding:28px 24px 28px 0}
dt{color:var(--dim);font-size:14px}dd{font-size:1.2rem;font-weight:600;margin-top:6px;line-height:1.35}
.films{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,380px),1fr));gap:20px;margin-top:64px}
.film{border:1px solid var(--line);min-height:320px;padding:32px;display:flex;flex-direction:column;justify-content:space-between;transition:background .35s,color .35s}
.film:hover,.film:focus-visible{background:var(--fg);color:var(--bg)}
.film svg{width:64px;height:64px;transition:transform .35s}.film:hover svg{transform:scale(1.15)}
.film h3{margin:0}
.team{color:var(--dim);margin-top:32px}
footer{margin-top:clamp(120px,18vw,240px);border-top:1px solid var(--line);padding:56px var(--pad) 32px}
.big{display:inline-block;font-size:clamp(2.2rem,8.5vw,8rem);font-weight:200;line-height:1;letter-spacing:-.04em;border-bottom:2px solid var(--fg);padding-bottom:8px;overflow-wrap:anywhere;max-width:100%}
.base{display:flex;justify-content:space-between;flex-wrap:wrap;gap:12px;color:var(--dim);font-size:14px;margin-top:72px}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}html{scroll-behavior:auto}}
</style>
</head>
<body>
<nav>
  <a href="#top">Husnain Shaheen</a>
  <div><a href="#sensesafe">SenseSafe</a><a href="#about">About</a><a href="https://github.com/husnain-mechtro">GitHub</a></div>
</nav>

<header class="hero" id="top">
  <canvas id="gas" aria-hidden="true"></canvas>
  <h1><span>Husnain</span> <span>Shaheen</span></h1>
  <div class="sub">
    <p>Mechatronics Engineering student at Air University, Islamabad.</p>
    <p>Below is a simulation of my gas detector. Release some gas and watch it react.</p>
  </div>
  <div class="panel">
    <div class="num" id="num">1200</div>
    <div>
      <div class="meter"><i id="bar"></i><b></b><small>alarm at 3300</small></div>
      <div class="status" role="status" id="status">Air is <strong>normal</strong></div>
    </div>
    <button id="hold" type="button">Hold to release gas</button>
  </div>
</header>

<main>
<div class="wrap">
  <p class="say" id="say">I like the point where code meets the physical world: a sensor notices something, a controller decides, and something real happens.</p>

  <section id="sensesafe">
    <h2>SenseSafe</h2>
    <p class="lead">A low-cost IoT gas detection prototype on an ESP32, built by a team of three for CE-100 ICT, Fall 2026.</p>

    <div class="story">
      <div class="stage">
        <svg viewBox="0 0 560 520" role="img" aria-label="Signal path: MQ-2 sensor to ESP32, then to buzzer, LED and web dashboard">
          <g class="part" data-on="0"><circle cx="90" cy="130" r="62"/><circle cx="90" cy="130" r="44"/><path d="M62 112h56M54 130h72M62 148h56"/><text x="90" y="222">MQ-2 sensor</text><text class="s" x="90" y="242">gas and smoke</text></g>
          <g class="part" data-on="0 1"><path class="wire" d="M152 130H280V190"/><text class="s" x="216" y="118">analogue signal</text></g>
          <g class="part" data-on="1 2 3"><rect x="200" y="190" width="160" height="140" rx="10"/><path d="M200 215h-12M200 240h-12M200 265h-12M200 290h-12M360 215h12M360 240h12M360 265h12M360 290h12"/><text x="280" y="255">ESP32</text><text class="s" x="280" y="278">reading &gt; 3300?</text></g>
          <g class="part" data-on="2"><path class="wire" d="M360 230H470V166"/><path d="M430 166h80v-28a40 40 0 0 0-80 0z"/><path d="M522 112q16 18 0 40M535 100q28 30 0 64"/><text x="470" y="82">Buzzer</text></g>
          <g class="part" data-on="2"><path class="wire" d="M280 330V400H120"/><path d="M92 400v-20a14 14 0 0 1 28 0v40h-28zM84 366l-12-12M106 356v-18M128 366l12-12"/><text x="106" y="450">LED</text></g>
          <g class="part" data-on="3"><path class="wire" d="M360 290H450V372"/><rect x="368" y="372" width="164" height="104" rx="8"/><path d="M368 394h164M384 452l24-12 22 6 26-36 22 18 38-24"/><text x="450" y="506">Wi-Fi dashboard</text></g>
        </svg>
      </div>
      <div>
        <article class="step"><h3>It senses</h3><p>An MQ-2 sensor turns gas and smoke into an analogue signal. A voltage divider scales it to a safe level for the controller.</p></article>
        <article class="step"><h3>It decides</h3><p>The ESP32 reads the signal about every 100 ms and compares it with a threshold of 3300.</p></article>
        <article class="step"><h3>It warns</h3><p>A buzzer and LED switch on right at the device. No browser or internet is needed.</p></article>
        <article class="step"><h3>It reports</h3><p>The ESP32 creates its own Wi-Fi network and serves a dashboard that refreshes about every 500 ms.</p></article>
      </div>
    </div>

    <dl>
      <div><dt>Controller</dt><dd>ESP32 DevKit V1</dd></div>
      <div><dt>Sensor</dt><dd>MQ-2 on GPIO34</dd></div>
      <div><dt>Outputs</dt><dd>Buzzer on GPIO5, LED on GPIO15</dd></div>
      <div><dt>Software</dt><dd>Arduino, LittleFS, HTTP, HTML, CSS, JavaScript</dd></div>
    </dl>

    <div class="rows block">
      <div class="row"><h3>My role</h3><p>As team lead, I led overall coordination, guided key implementation decisions and coordinated the final integration of the hardware, firmware and dashboard.</p></div>
      <div class="row"><h3>What I learned</h3><p>Pin choice matters. The ESP32's ADC2 conflicts with Wi-Fi, so the sensor moved to an ADC1 pin. A working prototype also needs clear documentation.</p></div>
      <div class="row"><h3>What comes next</h3><p>Calibration, data logging and formal test records. Readings are raw values, not ppm, so this is a learning prototype and not a certified safety alarm.</p></div>
    </div>

    <div class="films">
      <a class="film" href="https://www.youtube.com/watch?v=TuSouZ4Ib_A"><svg viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true"><circle cx="32" cy="32" r="31"/><path d="M26 21l18 11-18 11z"/></svg><h3>Watch my presentation</h3></a>
      <a class="film" href="https://youtube.com/shorts/5cPJNIjSaE4"><svg viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true"><circle cx="32" cy="32" r="31"/><path d="M26 21l18 11-18 11z"/></svg><h3>See the hardware working</h3></a>
    </div>
    <p class="team">Team: Muhammad Waleed bin Mahmood, Minahil Masood and Husnain Shaheen. Supervised by Professor Umer Farooq.</p>
  </section>

  <section id="about" class="block">
    <h2>About</h2>
    <div class="rows">
      <div class="row"><h3>Studying</h3><p>B.E. Mechatronics Engineering at Air University, Islamabad. Batch of 2026, first semester.</p></div>
      <div class="row"><h3>Exploring</h3><p>Microcontrollers, sensors, and the link between hardware and the web.</p></div>
    </div>
  </section>
</div>
</main>

<footer>
  <a class="big" href="https://github.com/husnain-mechtro">Find me on GitHub</a>
  <div class="base"><span>Husnain Shaheen, 2026</span><a href="#top">Back to top</a></div>
</footer>

<script>
const $=s=>document.querySelector(s),root=document.documentElement;
const still=matchMedia('(prefers-reduced-motion: reduce)').matches;

/* name fills the width */
function fit(){
  const h=$('h1'),spans=h.querySelectorAll('span');
  const max=Math.min(h.clientWidth,1600),tall=innerHeight*.27;
  spans.forEach(s=>{s.style.fontSize='100px';s.style.fontSize=Math.min(100*max/s.offsetWidth*.99,tall)+'px'});
}

/* gas simulation */
const c=$('#gas'),x=c.getContext('2d'),hold=$('#hold');
let W,H,P=[],level=1200,on=false,alarm=false,mx=null,my=null,visible=true,t=0;
function size(){const r=Math.min(devicePixelRatio||1,2);W=c.clientWidth;H=c.clientHeight;c.width=W*r;c.height=H*r;x.setTransform(r,0,0,r,0,0);
  P=Array.from({length:Math.min(260,W/5|0)},()=>p(Math.random()*W,Math.random()*H,1e9))}
function p(px,py,life){return{x:px,y:py,vx:0,vy:0,r:Math.random()*1.6+.6,life}}
function frame(){
  t+=.004;
  level=on?Math.min(4095,level+22):level+(1200-level)*.018;
  if(on&&!still&&P.length<900)for(let i=0;i<6;i++){const q=p(mx??W*.72,my??H*.4,200);const a=Math.random()*7,s=Math.random()*3;q.vx=Math.cos(a)*s;q.vy=Math.sin(a)*s;P.push(q)}
  const n=Math.min(4095,Math.round(level+(still?0:Math.sin(t*60)*6)));
  if((n>3300)!==alarm){alarm=n>3300;root.classList.toggle('alarm',alarm);$('#status').innerHTML=alarm?'<strong>Warning.</strong> Buzzer and LED on':'Air is <strong>normal</strong>'}
  $('#num').textContent=n;$('#bar').style.width=n/4095*100+'%';
  if(visible){
    x.clearRect(0,0,W,H);x.fillStyle=getComputedStyle(root).getPropertyValue('--fg');
    for(let i=P.length;i--;){const q=P[i];
      if(!still){const a=Math.sin(q.x*.004+t)*3+Math.cos(q.y*.005-t)*3;
        q.vx=q.vx*.96+Math.cos(a)*.015;q.vy=q.vy*.96+Math.sin(a)*.015-.002;
        q.x+=q.vx;q.y+=q.vy;q.life--;
        if(q.life<=0){P.splice(i,1);continue}
        if(q.life>1e6){q.x=(q.x+W)%W;q.y=(q.y+H)%H}}
      x.globalAlpha=Math.min(q.life/120,1)*.5;x.beginPath();x.arc(q.x,q.y,q.r,0,7);x.fill();
    }
    x.globalAlpha=1;
  }
  requestAnimationFrame(frame);
}
function press(v){on=v;hold.classList.toggle('on',v)}
hold.addEventListener('pointerdown',e=>{mx=null;hold.setPointerCapture(e.pointerId);press(true)});
['pointerup','pointercancel','lostpointercapture','blur'].forEach(e=>hold.addEventListener(e,()=>press(false)));
hold.addEventListener('keydown',e=>{if(e.key===' '||e.key==='Enter'){e.preventDefault();mx=null;press(true)}});
hold.addEventListener('keyup',()=>press(false));
hold.addEventListener('contextmenu',e=>e.preventDefault());
c.addEventListener('pointerdown',e=>{if(e.pointerType==='mouse'){mx=e.offsetX;my=e.offsetY;press(true)}});
c.addEventListener('pointermove',e=>{if(on){mx=e.offsetX;my=e.offsetY}});
addEventListener('pointerup',()=>press(false));
new IntersectionObserver(e=>visible=e[0].isIntersecting).observe($('.hero'));

/* scroll: statement and circuit */
const say=$('#say');
say.innerHTML=say.textContent.split(' ').map(w=>'<span>'+w+'</span>').join(' ');
const words=say.querySelectorAll('span'),steps=[...document.querySelectorAll('.step')],parts=document.querySelectorAll('.part');
function scroll(){
  const r=say.getBoundingClientRect(),k=(innerHeight*.85-r.top)/(r.height*.75);
  words.forEach((w,i)=>w.classList.toggle('lit',still||i/words.length<k));
  const mid=innerHeight*(innerWidth>860?.5:.72);
  let a=0,best=1e9;
  steps.forEach((s,i)=>{const b=s.getBoundingClientRect(),d=Math.abs((b.top+b.bottom)/2-mid);if(d<best){best=d;a=i}});
  steps.forEach((s,i)=>s.classList.toggle('on',i===a));
  parts.forEach(g=>g.classList.toggle('on',g.dataset.on.split(' ').includes(String(a))));
}
addEventListener('scroll',scroll,{passive:true});
let lastW=innerWidth;
addEventListener('resize',()=>{if(innerWidth!==lastW){lastW=innerWidth;fit();size()}scroll()});
document.fonts.ready.then(fit);fit();size();scroll();frame();
</script>
</body>
</html>
