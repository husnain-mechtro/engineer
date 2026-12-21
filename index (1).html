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
:root{--bg:#000;--fg:#fff;--dim:#9a9a9a;--line:#2e2e2e;--pad:clamp(20px,5vw,72px)}
body.alarm{--bg:#fff;--fg:#000;--dim:#555;--line:#cfcfcf}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--fg);font:400 17px/1.6 Archivo,system-ui,sans-serif}
a{color:inherit;text-underline-offset:4px}
a:focus-visible,input:focus-visible{outline:2px solid var(--fg);outline-offset:4px}
.wrap{max-width:1180px;margin:0 auto;padding:0 var(--pad)}
nav{display:flex;justify-content:space-between;flex-wrap:wrap;gap:12px;padding-top:24px;font-size:15px}
nav div{display:flex;gap:24px}
nav a{text-decoration:none}nav a:hover{text-decoration:underline}
h1{font-size:clamp(3.4rem,14vw,11rem);line-height:.86;font-weight:850;font-stretch:118%;letter-spacing:-.035em;margin:clamp(56px,10vh,110px) 0 32px}
h1 span{display:block}
h1 span+span{font-weight:200;font-stretch:100%}
.intro{max-width:34em;font-size:clamp(1.1rem,2vw,1.35rem);line-height:1.5}

.scope{margin-top:64px;border-block:1px solid var(--line);padding:24px 0}
.readout{display:flex;justify-content:space-between;align-items:flex-end;flex-wrap:wrap;gap:16px}
.num{font-size:clamp(3rem,8vw,5.5rem);font-weight:300;font-stretch:75%;line-height:1;font-variant-numeric:tabular-nums}
.state{font-size:clamp(1.4rem,3vw,2.2rem);font-weight:800;font-stretch:125%}
canvas{display:block;width:100%;height:220px;margin:16px 0}
label{display:block;color:var(--dim);font-size:15px}
input[type=range]{width:100%;accent-color:var(--fg);height:36px;cursor:pointer}

section{padding-top:clamp(88px,13vw,160px)}
h2{font-size:clamp(2.6rem,8vw,6rem);line-height:.95;font-stretch:125%;font-weight:800;letter-spacing:-.025em;margin-bottom:24px;overflow-wrap:anywhere}
h3{font-size:1.3rem;font-weight:700;line-height:1.3;margin-bottom:8px}
.lead{max-width:36em;font-size:1.2rem}
.cols{display:grid;grid-template-columns:repeat(auto-fit,minmax(270px,1fr));gap:40px 56px;margin-top:56px}
p+p{margin-top:12px}
.dim{color:var(--dim)}

.flow{display:grid;grid-template-columns:repeat(4,1fr);list-style:none;margin-top:56px;border-top:2px solid var(--fg)}
.flow li{position:relative;padding:24px 24px 0 0}
.flow li::before{content:"";position:absolute;top:-7px;left:0;width:12px;height:12px;background:var(--fg);border-radius:50%}
@media(max-width:760px){.flow{grid-template-columns:1fr;border-top:0;border-left:2px solid var(--fg);margin-left:6px}.flow li{padding:0 0 32px 24px}.flow li::before{top:7px;left:-7px}}

dl{margin-top:56px;border-top:1px solid var(--line)}
dl div{display:grid;grid-template-columns:minmax(120px,240px) 1fr;gap:16px;padding:14px 0;border-bottom:1px solid var(--line)}
dt{color:var(--dim)}
pre{margin-top:56px;border:1px solid var(--line);padding:24px;overflow-x:auto;font:15px/1.7 ui-monospace,Menlo,Consolas,monospace}
.links{display:flex;flex-wrap:wrap;gap:16px;margin-top:40px}
.btn{border:1.5px solid var(--fg);padding:14px 24px;text-decoration:none;font-weight:600}
.btn:hover,.btn.solid{background:var(--fg);color:var(--bg)}
.btn.solid:hover{background:var(--bg);color:var(--fg)}
footer{margin-top:clamp(96px,14vw,170px);border-top:1px solid var(--line);padding:28px 0 40px;display:flex;justify-content:space-between;flex-wrap:wrap;gap:12px;color:var(--dim);font-size:15px}
@media(max-width:600px){dl div{grid-template-columns:96px 1fr}}
pre{white-space:pre-wrap}
@media(prefers-reduced-motion:reduce){html{scroll-behavior:auto}}
</style>
</head>
<body>
<div class="wrap">

<nav>
  <a href="#top">husnain-mechtro</a>
  <div><a href="#sensesafe">Project</a><a href="#about">About</a><a href="https://github.com/husnain-mechtro">GitHub</a></div>
</nav>

<header id="top">
  <h1><span>Husnain</span> <span>Shaheen</span></h1>
  <p class="intro">I'm a first-semester Mechatronics Engineering student at Air University, Islamabad. My first project here is SenseSafe, a gas detector that sounds an alarm and reports live readings over Wi-Fi.</p>

  <div class="scope">
    <div class="readout">
      <div><div class="num" id="num">1200</div><div class="dim">simulated sensor reading, 0 to 4095</div></div>
      <div class="state" id="state" role="status">Normal</div>
    </div>
    <canvas id="trace" aria-label="Moving graph of the simulated reading against the alarm threshold of 3300" role="img"></canvas>
    <label for="gas">Drag to add gas. Above 3300, SenseSafe raises the alarm.</label>
    <input type="range" id="gas" min="400" max="4095" value="1200">
  </div>
</header>

<main>
<section id="sensesafe">
  <h2>SenseSafe</h2>
  <p class="lead">A low-cost IoT gas detection prototype built on an ESP32, made for CE-100 ICT in Fall 2026.</p>

  <ol class="flow">
    <li><h3>Sense</h3><p>An MQ-2 gas and smoke sensor gives an analogue signal, scaled down through a voltage divider.</p></li>
    <li><h3>Decide</h3><p>The ESP32 samples it about every 100 ms and compares it with a threshold of 3300.</p></li>
    <li><h3>Warn</h3><p>A buzzer and LED switch on locally, with no browser or internet needed.</p></li>
    <li><h3>Report</h3><p>The ESP32 runs its own Wi-Fi network and a dashboard that refreshes about every 500 ms.</p></li>
  </ol>

  <dl>
    <div><dt>Controller</dt><dd>ESP32 DevKit V1</dd></div>
    <div><dt>Sensor</dt><dd>MQ-2 on GPIO34</dd></div>
    <div><dt>Outputs</dt><dd>Buzzer on GPIO5, LED on GPIO15</dd></div>
    <div><dt>Software</dt><dd>Arduino firmware, LittleFS, HTTP and JSON, HTML, CSS and JavaScript dashboard</dd></div>
  </dl>

  <pre><code>gasDetected = (gasValue &gt; THRESHOLD);   // THRESHOLD = 3300</code></pre>

  <div class="cols">
    <div><h3>My role: team lead</h3><p>I led overall coordination, guided key implementation decisions and coordinated the final integration of the hardware, firmware and dashboard.</p></div>
    <div><h3>What I learned</h3><p>Pin choice matters: the ESP32's ADC2 conflicts with Wi-Fi, so the sensor moved to an ADC1 pin. A working prototype also needs clear documentation.</p></div>
    <div><h3>Limits and next steps</h3><p>Readings are raw values, not calibrated ppm, so this is a learning prototype and not a certified safety alarm. Next: calibration, data logging and formal test records.</p></div>
  </div>

  <div class="links">
    <a class="btn solid" href="https://www.youtube.com/watch?v=TuSouZ4Ib_A">Watch my presentation</a>
    <a class="btn" href="https://youtube.com/shorts/5cPJNIjSaE4">See the hardware working</a>
  </div>
  <p class="dim" style="margin-top:32px">Team: Muhammad Waleed bin Mahmood, Minahil Masood and Husnain Shaheen. Supervised by Professor Umer Farooq.</p>
</section>

<section id="about">
  <h2>About</h2>
  <div class="cols">
    <div><h3>Studying</h3><p>B.E. Mechatronics Engineering<br>Air University, Islamabad<br>Batch of 2026, first semester</p></div>
    <div><h3>Working with</h3><p>Microcontrollers, sensors, and the link between hardware and the web.</p></div>
    <div><h3>Find me</h3><p><a href="https://github.com/husnain-mechtro">github.com/husnain-mechtro</a></p>
      <!-- Add more contacts here, for example:
      <p><a href="mailto:you@example.com">Email</a></p>
      <p><a href="https://www.linkedin.com/in/your-name">LinkedIn</a></p> -->
    </div>
  </div>
</section>
</main>

<footer><span>Husnain Shaheen, 2026</span><a href="#top">Back to top</a></footer>
</div>

<script>
const c=document.getElementById('trace'),x=c.getContext('2d'),g=document.getElementById('gas'),
num=document.getElementById('num'),st=document.getElementById('state');
const still=matchMedia('(prefers-reduced-motion: reduce)').matches;
let data=Array(160).fill(1200),v=1200;
function size(){const r=devicePixelRatio||1;c.width=c.clientWidth*r;c.height=c.clientHeight*r;x.setTransform(r,0,0,r,0,0);draw()}
function draw(){
  const w=c.clientWidth,h=c.clientHeight,y=n=>h-8-(n/4095)*(h-16),col=getComputedStyle(document.body).color;
  x.clearRect(0,0,w,h);x.strokeStyle=x.fillStyle=col;
  x.lineWidth=1;x.setLineDash([5,6]);x.beginPath();x.moveTo(0,y(3300));x.lineTo(w,y(3300));x.stroke();
  x.setLineDash([]);x.font='13px Archivo,sans-serif';x.fillText('threshold 3300',0,y(3300)-8);
  x.lineWidth=2.5;x.lineJoin='round';x.beginPath();
  data.forEach((n,i)=>x[i?'lineTo':'moveTo'](i/(data.length-1)*w,y(n)));x.stroke();
}
function tick(){
  const t=+g.value;v+=(t-v)*(still?1:.35);
  const n=Math.max(0,Math.min(4095,Math.round(v+(still?0:(Math.random()-.5)*50))));
  data.push(n);data.shift();
  const on=n>3300;
  num.textContent=n;
  if(st.textContent!==(on?'Warning':'Normal'))st.textContent=on?'Warning':'Normal';
  document.body.classList.toggle('alarm',on);
  draw();
}
addEventListener('resize',size);size();
g.addEventListener('input',()=>{if(still)tick()});
if(!still)setInterval(tick,100);
</script>
</body>
</html>
