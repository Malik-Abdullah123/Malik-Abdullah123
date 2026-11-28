<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Muhammad Abdullah · AI Engineer in Progress</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;800&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{--bg:#050816;--panel:rgba(255,255,255,.045);--bd:rgba(255,255,255,.1);--tx:#e8ecf8;--mu:#93a0c2;--a:#38bdf8;--b:#8b5cf6;--c:#22d3ee;--navbg:rgba(5,8,22,.72);--star:.9;--glow:.35;color-scheme:dark;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:light){:root:not([data-theme="dark"]){--bg:#f3f5fc;--panel:rgba(255,255,255,.75);--bd:rgba(15,23,42,.12);--tx:#0f172a;--mu:#53607f;--a:#0284c7;--b:#6d28d9;--c:#0891b2;--navbg:rgba(243,245,252,.8);--star:0;--glow:.18;color-scheme:light}}
:root[data-theme="light"]{--bg:#f3f5fc;--panel:rgba(255,255,255,.75);--bd:rgba(15,23,42,.12);--tx:#0f172a;--mu:#53607f;--a:#0284c7;--b:#6d28d9;--c:#0891b2;--navbg:rgba(243,245,252,.8);--star:0;--glow:.18;color-scheme:light}
*,*::before,*::after{box-sizing:border-box}
html{scroll-behavior:smooth;scroll-padding-top:calc(env(safe-area-inset-top,0px) + 72px)}
body{margin:0;background:var(--bg);color:var(--tx);font:400 16px/1.65 Inter,system-ui,sans-serif;overflow-x:hidden}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);z-index:10;background:var(--navbg);backdrop-filter:blur(14px)}
.bg{position:fixed;inset:0;z-index:-1;background:
radial-gradient(60% 50% at 80% 0%,rgba(139,92,246,var(--glow)),transparent 70%),
radial-gradient(50% 45% at 5% 40%,rgba(34,211,238,var(--glow)),transparent 70%),
radial-gradient(45% 40% at 70% 100%,rgba(79,70,229,var(--glow)),transparent 70%)}
.stars{position:fixed;inset:0;z-index:-1;opacity:var(--star);background-image:radial-gradient(1.2px 1.2px at 12% 18%,#fff,transparent),radial-gradient(1px 1px at 28% 72%,#bcd,transparent),radial-gradient(1.4px 1.4px at 47% 33%,#fff,transparent),radial-gradient(1px 1px at 63% 81%,#cdf,transparent),radial-gradient(1.2px 1.2px at 78% 24%,#fff,transparent),radial-gradient(1px 1px at 91% 58%,#bcd,transparent),radial-gradient(1px 1px at 35% 8%,#fff,transparent),radial-gradient(1.2px 1.2px at 7% 90%,#cdf,transparent);background-size:420px 420px;animation:tw 6s ease-in-out infinite alternate}
@keyframes tw{to{opacity:calc(var(--star)*.45)}}
a{color:inherit;text-decoration:none}
.wrap{max-width:1120px;margin:0 auto;padding:0 22px}
nav{position:sticky;top:env(safe-area-inset-top,0px);z-index:9;background:var(--navbg);backdrop-filter:blur(14px);border-bottom:1px solid var(--bd)}
nav .wrap{display:flex;align-items:center;justify-content:space-between;height:60px}
.logo{font:600 15px 'JetBrains Mono',monospace;color:var(--a)}
.links{display:flex;gap:22px;align-items:center;font-size:14px;color:var(--mu)}
.links a:hover{color:var(--tx)}
.tg{border:1px solid var(--bd);background:var(--panel);color:var(--tx);border-radius:10px;padding:5px 10px;cursor:pointer;font-size:14px}
@media(max-width:700px){.links a.h{display:none}}
section{padding:84px 0 20px}
.eyebrow{font:600 12px 'JetBrains Mono',monospace;letter-spacing:.22em;color:var(--a);text-transform:uppercase}
h2{font-size:clamp(28px,4vw,40px);line-height:1.15;margin:8px 0 34px;font-weight:800;letter-spacing:-.02em}
.glass{background:var(--panel);border:1px solid var(--bd);border-radius:22px;backdrop-filter:blur(18px);box-shadow:0 20px 60px -30px rgba(0,0,0,.6)}
.hero{display:grid;grid-template-columns:1.15fr .85fr;gap:28px;align-items:center;padding-top:56px}
@media(max-width:860px){.hero{grid-template-columns:1fr}}
.card1{padding:42px 38px}
.card1 h1{font-size:clamp(44px,8vw,82px);line-height:1;margin:14px 0 14px;font-weight:800;letter-spacing:-.04em;background:linear-gradient(120deg,var(--tx) 30%,var(--a) 70%,var(--b));-webkit-background-clip:text;background-clip:text;color:transparent}
.role{font-size:clamp(18px,2.4vw,24px);color:var(--mu);margin:0 0 18px}
.mono{font:400 14px 'JetBrains Mono',monospace;color:var(--b);letter-spacing:.04em}
.typed{color:var(--a);font:600 15px 'JetBrains Mono',monospace;min-height:26px;margin:16px 0 26px}
.typed::after{content:"▍";animation:bl 1s steps(2) infinite}
@keyframes bl{50%{opacity:0}}
.btns{display:flex;gap:12px;flex-wrap:wrap}
.btn{padding:12px 22px;border-radius:12px;font-weight:600;font-size:14px;border:1px solid var(--bd);transition:.25s}
.btn.p{background:linear-gradient(120deg,var(--a),var(--b));color:#fff;border-color:transparent;box-shadow:0 10px 30px -10px var(--a)}
.btn:hover{transform:translateY(-3px)}
.term{overflow:hidden}
.term .bar{display:flex;gap:7px;padding:13px 16px;border-bottom:1px solid var(--bd);align-items:center}
.term .bar i{width:11px;height:11px;border-radius:50%;background:#ff5f57}.term .bar i:nth-child(2){background:#febc2e}.term .bar i:nth-child(3){background:#28c840}
.term .bar span{margin-left:8px;font:12px 'JetBrains Mono',monospace;color:var(--mu)}
pre{margin:0;padding:22px;font:13.5px/1.8 'JetBrains Mono',monospace;overflow-x:auto;color:var(--tx)}
.k{color:var(--b)}.s{color:var(--c)}.f{color:var(--a)}
.badge{display:inline-block;margin:0 8px 8px 0;padding:5px 12px;border-radius:99px;font-size:12px;border:1px solid var(--bd);background:var(--panel);color:var(--mu)}
.badge b{color:#34d399}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:16px;margin-top:32px}
@media(max-width:700px){.stats{grid-template-columns:repeat(2,1fr)}.card1{padding:30px 24px}}
.stat{padding:22px;text-align:center}
.stat strong{display:block;font-size:34px;font-weight:800;background:linear-gradient(120deg,var(--a),var(--b));-webkit-background-clip:text;background-clip:text;color:transparent}
.stat span{font-size:13px;color:var(--mu)}
.grid3{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
@media(max-width:900px){.grid3{grid-template-columns:repeat(2,1fr)}}
@media(max-width:600px){.grid3{grid-template-columns:1fr}}
.focus{padding:26px;transition:.3s}
.focus:hover,.proj:hover{transform:translateY(-6px);border-color:var(--a)}
.focus .ic{font-size:28px}
.focus h3{margin:10px 0 6px;font-size:18px}
.focus p{margin:0;color:var(--mu);font-size:14px}
.skills{display:grid;grid-template-columns:repeat(2,1fr);gap:18px}
@media(max-width:700px){.skills{grid-template-columns:1fr}}
.sk{padding:24px}
.sk h3{margin:0 0 14px;font:600 13px 'JetBrains Mono',monospace;color:var(--a);letter-spacing:.1em;text-transform:uppercase}
.chip{display:inline-block;margin:0 6px 8px 0;padding:6px 13px;border-radius:10px;font-size:13px;background:rgba(139,92,246,.12);border:1px solid rgba(139,92,246,.28)}
.tabs{display:flex;gap:10px;flex-wrap:wrap;margin:-10px 0 26px}
.tab{padding:8px 18px;border-radius:99px;border:1px solid var(--bd);background:var(--panel);color:var(--mu);cursor:pointer;font:600 13px Inter,sans-serif;transition:.25s}
.tab.on{background:linear-gradient(120deg,var(--a),var(--b));color:#fff;border-color:transparent}
.proj{overflow:hidden;display:flex;flex-direction:column;transition:.3s}
.proj.hide{display:none}
.thumb{height:130px;display:grid;place-items:center;font-size:46px;position:relative;background:var(--g)}
.thumb::after{content:"";position:absolute;inset:0;background:repeating-linear-gradient(0deg,rgba(255,255,255,.05) 0 1px,transparent 1px 14px),repeating-linear-gradient(90deg,rgba(255,255,255,.05) 0 1px,transparent 1px 14px)}
.thumb span{position:relative;z-index:1;filter:drop-shadow(0 6px 14px rgba(0,0,0,.4))}
.pb{padding:20px 22px 22px;display:flex;flex-direction:column;gap:10px;flex:1}
.pb em{font:600 10.5px 'JetBrains Mono',monospace;letter-spacing:.14em;color:var(--a);font-style:normal}
.pb h3{margin:0;font-size:18px}
.pb p{margin:0;color:var(--mu);font-size:14px;flex:1}
.pb .tags{font:12px 'JetBrains Mono',monospace;color:var(--b)}
.pb a{font-weight:600;font-size:14px;color:var(--a)}
.road{display:grid;grid-template-columns:repeat(4,1fr);gap:14px;counter-reset:r}
@media(max-width:800px){.road{grid-template-columns:repeat(2,1fr)}}
.road div{padding:18px;counter-increment:r;font-size:14px;font-weight:600}
.road div::before{content:"0" counter(r);display:block;font:600 12px 'JetBrains Mono',monospace;color:var(--b);margin-bottom:6px}
.win{padding:34px;text-align:center;background:linear-gradient(135deg,rgba(251,191,36,.12),rgba(139,92,246,.1))}
.win .m{font-size:46px}
.win h3{margin:8px 0 4px;font-size:22px}
.win p{margin:0;color:var(--mu)}
.contact{text-align:center;padding:44px 24px}
.contact h2{margin-bottom:10px}
.contact p{color:var(--mu);margin:0 0 26px}
.contact .btns{justify-content:center}
footer{text-align:center;color:var(--mu);font-size:13px;padding:50px 0 40px}
.rv{opacity:0;transform:translateY(26px);transition:opacity .7s,transform .7s}
.rv.in{opacity:1;transform:none}
@media(prefers-reduced-motion:reduce){.rv{opacity:1;transform:none}.stars{animation:none}}
</style>
</head>
<body>
<div class="bg"></div><div class="stars"></div>

<nav><div class="wrap">
<a class="logo" href="#top">&lt;abdullah /&gt;</a>
<div class="links"><a class="h" href="#about">About</a><a class="h" href="#skills">Skills</a><a href="#projects">Projects</a><a href="#contact">Contact</a><button class="tg" id="tg" aria-label="Toggle theme">◐</button></div>
</div></nav>

<main id="top" class="wrap">

<div class="hero">
  <div class="glass card1 rv">
    <div class="eyebrow">Portfolio</div>
    <h1>Muhammad Abdullah</h1>
    <p class="role">Building Intelligent AI Systems</p>
    <div class="mono">Python · LangGraph · RAG · MCP · FastAPI</div>
    <div class="typed" id="typed"></div>
    <div class="btns">
      <a class="btn p" href="#projects">View Projects</a>
      <a class="btn" href="https://github.com/Malik-Abdullah123">GitHub</a>
      <a class="btn" href="https://www.linkedin.com/in/malik-abdullah-511a27374">LinkedIn</a>
    </div>
  </div>
  <div class="rv">
    <div class="glass term">
      <div class="bar"><i></i><i></i><i></i><span>abdullah.py</span></div>
<pre><span class="k">class</span> <span class="f">Abdullah</span>:
    role   = <span class="s">"AI Engineer (in progress)"</span>
    degree = <span class="s">"BSCS · University of Lahore"</span>
    stack  = [<span class="s">"LangGraph"</span>, <span class="s">"RAG"</span>,
              <span class="s">"MCP"</span>, <span class="s">"FastAPI"</span>]
    status = <span class="s">"Open to AI internships"</span></pre>
    </div>
    <div style="margin-top:16px">
      <span class="badge">🎓 5th Semester</span><span class="badge">📍 Lahore, Pakistan</span><span class="badge"><b>●</b> Available for internships</span>
    </div>
  </div>
</div>

<div class="stats">
  <div class="glass stat rv"><strong>3.91</strong><span>CGPA</span></div>
  <div class="glass stat rv"><strong>6+</strong><span>AI &amp; ML projects</span></div>
  <div class="glass stat rv"><strong>🥇 1st</strong><span>Speed Coding Hackathon</span></div>
  <div class="glass stat rv"><strong>5th</strong><span>Semester, BSCS</span></div>
</div>

<section id="about">
  <div class="eyebrow rv">About</div>
  <h2 class="rv">Turning ideas into intelligent applications.</h2>
  <div class="grid3">
    <div class="glass focus rv"><div class="ic">🧠</div><h3>Machine Learning</h3><p>Model training and evaluation with scikit-learn, from regression to random forests.</p></div>
    <div class="glass focus rv"><div class="ic">🤖</div><h3>Generative AI</h3><p>LLM-powered apps, prompt engineering and RAG pipelines that answer from real data.</p></div>
    <div class="glass focus rv"><div class="ic">🔗</div><h3>Agentic AI</h3><p>LangGraph workflows, tool calling and MCP integration for agents that take action.</p></div>
    <div class="glass focus rv"><div class="ic">🔥</div><h3>Deep Learning</h3><p>Exploring ANN, CNN, RNN and LSTM with PyTorch and TensorFlow.</p></div>
    <div class="glass focus rv"><div class="ic">📚</div><h3>RAG Engineering</h3><p>Embeddings, retrieval and generation, built into chatbots with memory.</p></div>
    <div class="glass focus rv"><div class="ic">⚙️</div><h3>Backend &amp; Deploy</h3><p>FastAPI and Flask services, containerized with Docker.</p></div>
  </div>
</section>

<section id="skills">
  <div class="eyebrow rv">Tech Stack</div>
  <h2 class="rv">Tools I build with.</h2>
  <div class="skills">
    <div class="glass sk rv"><h3>Languages</h3><span class="chip">Python</span><span class="chip">C++</span><span class="chip">SQL</span><span class="chip">HTML</span><span class="chip">CSS</span></div>
    <div class="glass sk rv"><h3>Data &amp; ML</h3><span class="chip">NumPy</span><span class="chip">Pandas</span><span class="chip">Matplotlib</span><span class="chip">Scikit-learn</span></div>
    <div class="glass sk rv"><h3>GenAI &amp; Agents</h3><span class="chip">LangChain</span><span class="chip">LangGraph</span><span class="chip">LangSmith</span><span class="chip">RAG</span><span class="chip">MCP</span><span class="chip">Tool Calling</span></div>
    <div class="glass sk rv"><h3>Backend &amp; Data</h3><span class="chip">FastAPI</span><span class="chip">Flask</span><span class="chip">Streamlit</span><span class="chip">MySQL</span><span class="chip">SQLite</span><span class="chip">MongoDB</span></div>
    <div class="glass sk rv"><h3>Deep Learning</h3><span class="chip">TensorFlow</span><span class="chip">PyTorch</span><span class="chip">Keras</span></div>
    <div class="glass sk rv"><h3>Tools</h3><span class="chip">Git &amp; GitHub</span><span class="chip">Docker</span><span class="chip">VS Code</span><span class="chip">PyCharm</span></div>
  </div>
</section>

<section id="projects">
  <div class="eyebrow rv">Featured Work</div>
  <h2 class="rv">Projects that speak.</h2>
  <div class="tabs" id="tabs">
    <button class="tab on" data-f="all">All</button><button class="tab" data-f="genai">Generative AI</button><button class="tab" data-f="ml">Machine Learning</button><button class="tab" data-f="backend">Backend</button>
  </div>
  <div class="grid3" id="pg">
    <article class="glass proj rv" data-c="genai"><div class="thumb" style="--g:linear-gradient(135deg,#4c1d95,#0e7490)"><span>🤖</span></div><div class="pb"><em>GENERATIVE AI</em><h3>YouTube RAG Chatbot</h3><p>Chats with YouTube video content and gives context-aware answers using retrieval-augmented generation.</p><div class="tags">Python · LangChain · RAG</div><a href="https://github.com/Malik-Abdullah123/youtube-ai-chatbot">View project →</a></div></article>
    <article class="glass proj rv" data-c="genai"><div class="thumb" style="--g:linear-gradient(135deg,#1e3a8a,#6d28d9)"><span>🧠</span></div><div class="pb"><em>AGENTIC AI</em><h3>LangGraph PDF Chatbot</h3><p>PDF-based RAG with multiple chat sessions, SQLite memory, web search, tool calling and MCP integration.</p><div class="tags">LangGraph · Streamlit · SQLite · MCP</div><a href="https://github.com/Malik-Abdullah123/Langgraph_chatbot-">View project →</a></div></article>
    <article class="glass proj rv" data-c="ml backend"><div class="thumb" style="--g:linear-gradient(135deg,#065f46,#0e7490)"><span>⚙️</span></div><div class="pb"><em>MACHINE LEARNING</em><h3>Insurance Premium API</h3><p>An ML prediction model served through a FastAPI backend and containerized with Docker.</p><div class="tags">Scikit-learn · FastAPI · Docker</div><a href="https://hub.docker.com/r/abdullah12345678/insurance-premuim">Docker image →</a></div></article>
    <article class="glass proj rv" data-c="ml genai"><div class="thumb" style="--g:linear-gradient(135deg,#92400e,#9d174d)"><span>🔍</span></div><div class="pb"><em>NLP APPLICATION</em><h3>Duplicate Question Detector</h3><p>Finds semantically similar and duplicate question pairs using NLP and text classification.</p><div class="tags">NLP · Scikit-learn · Streamlit</div><a href="https://github.com/Malik-Abdullah123/-Duplicate_Question_Pairs">View project →</a></div></article>
    <article class="glass proj rv" data-c="ml"><div class="thumb" style="--g:linear-gradient(135deg,#0c4a6e,#1d4ed8)"><span>🎬</span></div><div class="pb"><em>RECOMMENDATION SYSTEM</em><h3>Movie Recommender</h3><p>Content-based engine that suggests similar movies from dataset features.</p><div class="tags">Python · Pandas · Scikit-learn</div><a href="https://github.com/Malik-Abdullah123/movie-recommender-system">View project →</a></div></article>
    <article class="glass proj rv" data-c="backend"><div class="thumb" style="--g:linear-gradient(135deg,#134e4a,#312e81)"><span>🚀</span></div><div class="pb"><em>BACKEND ENGINEERING</em><h3>FastAPI Demo API</h3><p>REST API with request validation, structured JSON responses and auto-generated documentation.</p><div class="tags">Python · FastAPI · REST</div></div></article>
  </div>
</section>

<section>
  <div class="eyebrow rv">Roadmap</div>
  <h2 class="rv">What I’m learning next.</h2>
  <div class="road">
    <div class="glass rv">Deep Learning with PyTorch</div>
    <div class="glass rv">Transformers &amp; Advanced RAG</div>
    <div class="glass rv">AI Agents &amp; Practical MCP</div>
    <div class="glass rv">Deployment &amp; LLM Evaluation</div>
  </div>
</section>

<section>
  <div class="glass win rv"><div class="m">🏆</div><h3>1st Place · Speed Coding Hackathon</h3><p>University of Lahore</p></div>
</section>

<section id="contact">
  <div class="glass contact rv">
    <div class="eyebrow">Contact</div>
    <h2>Let’s build something amazing.</h2>
    <p>Open to AI and ML internships, collaborations and conversations.</p>
    <div class="btns">
      <a class="btn p" href="mailto:70172138@student.uol.edu.pk">Email me</a>
      <a class="btn" href="https://www.linkedin.com/in/malik-abdullah-511a27374">LinkedIn</a>
      <a class="btn" href="https://github.com/Malik-Abdullah123">GitHub</a>
    </div>
  </div>
</section>

</main>
<footer>Designed &amp; built by Abdullah · Building today, innovating tomorrow.</footer>

<script>
(function(){
var io=new IntersectionObserver(function(es){es.forEach(function(e){if(e.isIntersecting){e.target.classList.add('in');io.unobserve(e.target)}})},{threshold:.12});
document.querySelectorAll('.rv').forEach(function(el,i){el.style.transitionDelay=(i%3)*80+'ms';io.observe(el)});
document.getElementById('tabs').addEventListener('click',function(e){var t=e.target.closest('.tab');if(!t)return;
document.querySelectorAll('.tab').forEach(function(x){x.classList.toggle('on',x===t)});
var f=t.dataset.f;document.querySelectorAll('.proj').forEach(function(p){p.classList.toggle('hide',f!=='all'&&p.dataset.c.split(' ').indexOf(f)<0)})});
var words=['Machine Learning · Deep Learning','Generative AI & LLM Apps','LangChain · LangGraph · MCP','Building production-ready AI'],wi=0,ci=0,del=false,el=document.getElementById('typed');
function tick(){var w=words[wi];ci+=del?-1:1;el.textContent=w.slice(0,ci);var d=del?35:70;
if(!del&&ci===w.length){del=true;d=1400}else if(del&&ci===0){del=false;wi=(wi+1)%words.length;d=300}setTimeout(tick,d)}
tick();
var r=document.documentElement,tg=document.getElementById('tg');
try{var s=localStorage.getItem('theme');if(s)r.setAttribute('data-theme',s)}catch(e){}
tg.addEventListener('click',function(){var cur=r.getAttribute('data-theme')||(matchMedia('(prefers-color-scheme: light)').matches?'light':'dark');var n=cur==='dark'?'light':'dark';r.setAttribute('data-theme',n);try{localStorage.setItem('theme',n)}catch(e){}});
})();
</script>
</body>
</html>
