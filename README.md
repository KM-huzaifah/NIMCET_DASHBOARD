<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1">
<title>NIMCET 2027 | Preparation Dashboard</title>
<style>
:root{--bg:#f4f6fb;--panel:#fff;--ink:#172033;--muted:#667085;--line:#e6e9f0;--blue:#3157d5;--green:#16865b;--amber:#b76a08;--soft:#eef2ff}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.5 system-ui,-apple-system,Segoe UI,Roboto,Arial}
header{background:linear-gradient(120deg,#172554,#3157d5);color:white;padding:30px 20px}
.wrap{max-width:1120px;margin:auto;padding:0 16px}h1{font-size:clamp(25px,4vw,36px);margin:0 0 6px}header p{margin:0;color:#dbe4ff}
main{padding:22px 0 50px}.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:12px}.card,.section{background:var(--panel);border:1px solid var(--line);border-radius:15px;padding:17px;box-shadow:0 3px 14px #17255408}
.stat small,.muted{color:var(--muted)}.stat strong{display:block;font-size:26px;margin-top:4px}
.section{margin-top:16px}.section h2{font-size:20px;margin:0 0 12px}.section h3{font-size:16px;margin:0 0 7px}
.tabs{display:flex;gap:8px;overflow:auto;margin:18px 0 12px}.tab,button{border:0;border-radius:9px;padding:10px 14px;font-weight:650;cursor:pointer}.tab{background:#e9edf7;color:#344054;white-space:nowrap}.tab.active{background:var(--blue);color:#fff}
.panel{display:none}.panel.active{display:block}
.bar{height:10px;background:#edf0f5;border-radius:20px;overflow:hidden}.bar span{display:block;height:100%;background:var(--green);width:0%}
.row{display:flex;justify-content:space-between;gap:12px;align-items:center}.pill{font-size:12px;padding:3px 8px;border-radius:20px;background:#eef2ff;color:#3448a5;font-weight:700}.high{background:#e7f6ee;color:#13734d}.med{background:#fff4df;color:#945600}
table{width:100%;border-collapse:collapse}th,td{text-align:left;padding:10px 8px;border-bottom:1px solid var(--line);vertical-align:top}th{font-size:12px;text-transform:uppercase;color:var(--muted)}
.checklist{display:grid;grid-template-columns:repeat(2,1fr);gap:8px}.task{display:flex;gap:9px;align-items:flex-start;padding:10px;border:1px solid var(--line);border-radius:10px}.task input{margin-top:4px;accent-color:var(--green)}.task.done span{text-decoration:line-through;color:var(--muted)}
button.primary{background:var(--blue);color:white}button.secondary{background:#edf0f5;color:#344054}
input[type=number]{width:90px;padding:8px;border:1px solid var(--line);border-radius:8px}
.week{border:1px solid var(--line);border-radius:11px;padding:12px;margin:8px 0}.week summary{cursor:pointer;font-weight:700}.note{background:#fff8e8;border-left:4px solid #d99a32;padding:12px;border-radius:8px;color:#68440e}
footer{color:var(--muted);font-size:12px;margin-top:18px}
@media(max-width:760px){.grid{grid-template-columns:repeat(2,1fr)}.checklist{grid-template-columns:1fr}table{font-size:13px}th,td{padding:8px 5px}}
</style></head>
<body>
<header><div class="wrap"><h1>NIMCET 2027 Preparation Dashboard</h1><p>Beginner pathway · 5 hours/day · Target 600+/1000</p></div></header>
<main class="wrap">
<div class="grid">
 <div class="card stat"><small>Preparation plan</small><strong>24 weeks</strong><small>Adjust to official exam date</small></div>
 <div class="card stat"><small>Daily commitment</small><strong>5 hours</strong><small>Focused study time</small></div>
 <div class="card stat"><small>Target score</small><strong>600+</strong><small>Stretch target, not guarantee</small></div>
 <div class="card stat"><small>Chapters completed</small><strong id="completed">0 / 0</strong><small id="percent">0% overall progress</small></div>
</div>
<div class="section">
 <div class="row"><h2>Overall syllabus progress</h2><strong id="progressText">0%</strong></div>
 <div class="bar"><span id="progressBar"></span></div>
 <p class="muted">Tick a chapter only after you understand it and can solve practice questions without help.</p>
</div>
<div class="tabs">
 <button class="tab active" data-tab="roadmap">Roadmap</button><button class="tab" data-tab="maths">Mathematics tracker</button><button class="tab" data-tab="other">Other subjects</button><button class="tab" data-tab="daily">Daily timetable</button><button class="tab" data-tab="score">Score planner</button>
</div>
<section id="roadmap" class="panel active section">
<h2>24-week roadmap</h2>
<div class="note"><b>Start from fundamentals.</b> The sequence is designed for a very weak mathematics foundation. If a topic is not clear, spend extra time before moving on.</div>
<div id="weeks"></div>
</section>
<section id="maths" class="panel section">
<h2>Mathematics chapter tracker</h2><p class="muted">Priorities are study recommendations, not guaranteed question counts. Topics follow the revised NIMCET 2026 syllabus and your uploaded compilation where applicable.</p>
<div id="mathGroups"></div>
</section>
<section id="other" class="panel section">
<h2>Other subjects</h2><p class="muted">Do not postpone these subjects until mathematics is complete.</p>
<div id="otherGroups"></div>
</section>
<section id="daily" class="panel section">
<h2>Daily five-hour timetable</h2>
<table><thead><tr><th>Time</th><th>Task</th><th>How to use it</th></tr></thead><tbody>
<tr><td>2 hours</td><td>Mathematics concepts</td><td>Learn theory, formulas and worked examples.</td></tr>
<tr><td>1 hour</td><td>Mathematics practice</td><td>Solve basic-to-moderate questions independently.</td></tr>
<tr><td>1 hour</td><td>Reasoning</td><td>Learn a topic and practise timed questions.</td></tr>
<tr><td>30 min</td><td>Computer awareness</td><td>Study concepts and practise MCQs.</td></tr>
<tr><td>20 min</td><td>English</td><td>Grammar, vocabulary and reading.</td></tr>
<tr><td>10 min</td><td>Recall and error log</td><td>Review formulas and mistakes.</td></tr></tbody></table>
<h3 style="margin-top:18px">Weekly routine</h3><ul><li>Monday–Friday: follow the daily timetable.</li><li>Saturday: chapter tests and previous-year questions.</li><li>Sunday: revise, analyse mistakes and take a short test.</li></ul>
</section>
<section id="score" class="panel section">
<h2>600+ score planner</h2><p class="muted">2026 official pattern: Mathematics 600, Reasoning 240, Computer Awareness 120, English 40.</p>
<table><thead><tr><th>Section</th><th>Target marks</th><th>Maximum</th></tr></thead><tbody>
<tr><td>Mathematics</td><td><input type="number" min="0" max="600" value="390" id="m"></td><td>600</td></tr>
<tr><td>Reasoning</td><td><input type="number" min="0" max="240" value="145" id="r"></td><td>240</td></tr>
<tr><td>Computer awareness</td><td><input type="number" min="0" max="120" value="80" id="c"></td><td>120</td></tr>
<tr><td>English</td><td><input type="number" min="0" max="40" value="25" id="e"></td><td>40</td></tr></tbody></table>
<div class="row" style="margin-top:14px"><b>Your planned score</b><strong id="total" style="font-size:28px">640 / 1000</strong></div>
<div class="bar"><span id="scoreBar" style="width:64%"></span></div><p id="scoreMsg" class="muted">Your target allocation is above 600.</p>
<p class="note">This is a planning calculator, not a rank predictor. Negative marking and actual paper difficulty affect your final score.</p>
</section>
<footer>Progress is stored in this browser on this device. The app is a study planner, not an official NIMCET website. Verify the 2027 brochure when published.</footer>
</main>
<script>
const groups=[
["Foundation", "Essential",["Number systems and operations","Fractions and decimals","LCM, HCF and divisibility","Ratio, proportion and percentages","Powers, roots and exponents","Algebraic expressions and identities","Factorisation","Linear equations","Quadratic equations and inequalities","Functions and graphs","Logarithms and exponentials"]],
["Algebra", "Very high",["Sequences and progressions (AP, GP, HP)","Binomial theorem","Permutations and combinations","Matrices","Determinants and simultaneous equations","Complex numbers"]],
["Probability, Statistics, Sets & Logic","Very high",["Set theory and operations","Relations and functions","Mathematical logic and truth tables","Probability: events and independence","Conditional probability and Bayes' theorem","Statistics: mean, median and mode","Variance, standard deviation and frequency distributions"]],
["Trigonometry","High",["Angles, ratios and identities","Trigonometric equations","Inverse trigonometric functions","Properties and solution of triangles","Heights and distances"]],
["Calculus","Very high",["Limits and continuity","Differentiation","Applications of derivatives: tangents, normals, maxima and minima","Indefinite integration","Definite integration","Area under curves"]],
["Coordinate Geometry","High",["Cartesian coordinates and distance formula","Straight lines and pair of straight lines","Circle","Parabola","Ellipse and hyperbola","Tangents and normals to circles and conics"]]
];
const others=[
["Analytical Ability & Logical Reasoning",["Blood relations","Coding-decoding","Direction tests","Seating arrangements","Puzzles","Input-output","Syllogisms","Alphanumeric series","Statements, conclusions and arguments","Mirror images and figure reasoning","Deductive and inductive reasoning","Problem solving and critical thinking","Data interpretation, numerical reasoning and data sufficiency"]],
["Computer Awareness",["Computer organisation, CPU and instructions","Input/output and storage devices","Memory: RAM, ROM and cache","Number systems and data representation","Binary arithmetic and two's complement","Boolean algebra","Operating systems and system software","Application software, utilities and drivers","Internet, email and web browsing","Online security and basic cyber threats"]],
["General English",["Reading comprehension","Vocabulary and word usage","Grammar and sentence forms","Word formation","Technical writing and English expressions"]]
];
const roadmap=[
["Weeks 1–4 · Foundation","Arithmetic, fractions, percentages, ratio, powers, algebra basics, equations and graphs."],
["Weeks 5–8 · Algebra and core topics","Sets, functions, logarithms, progressions, matrices, determinants, binomial theorem and complex numbers."],
["Weeks 9–12 · Counting and trigonometry","Permutations, combinations, probability, statistics and core trigonometry."],
["Weeks 13–16 · Calculus","Limits, continuity, differentiation, applications of derivatives and integration."],
["Weeks 17–19 · Coordinate geometry","Straight lines, circles, conics, tangents and normals; close remaining syllabus gaps."],
["Weeks 20–21 · Other subjects and PYQs","Consolidate reasoning, computer awareness and English; solve previous-year papers."],
["Weeks 22–24 · Mock and revision","Timed full mocks, error analysis, formula revision and targeted weak-topic practice."]
];
function key(s){return "nimcet27_"+s.toLowerCase().replace(/[^a-z0-9]+/g,"_")}
function makeTasks(container,arr,prefix){let el=document.getElementById(container);el.innerHTML="";arr.forEach((g,i)=>{let box=document.createElement("div");box.className="week";let title=document.createElement("h3");title.textContent=g[0];box.appendChild(title);if(g[1]){let p=document.createElement("p");p.className="muted";p.textContent=g[1];box.appendChild(p)}let list=document.createElement("div");list.className="checklist";g[2].forEach((t,j)=>{let lab=document.createElement("label");lab.className="task";let cb=document.createElement("input");cb.type="checkbox";cb.checked=localStorage.getItem(key(prefix+"_"+i+"_"+j))==="1";let span=document.createElement("span");span.textContent=t;if(cb.checked)lab.classList.add("done");cb.addEventListener("change",()=>{localStorage.setItem(key(prefix+"_"+i+"_"+j),cb.checked?"1":"0");lab.classList.toggle("done",cb.checked);update()});lab.append(cb,span);list.appendChild(lab)});box.appendChild(list);el.appendChild(box)})}
function update(){let all=[...document.querySelectorAll('.task input')],n=all.filter(x=>x.checked).length,p=all.length?Math.round(n/all.length*100):0;document.getElementById("completed").textContent=n+" / "+all.length;document.getElementById("percent").textContent=p+"% overall progress";document.getElementById("progressText").textContent=p+"%";document.getElementById("progressBar").style.width=p+"%"}
function makeWeeks(){let el=document.getElementById("weeks");roadmap.forEach(w=>{let d=document.createElement("details");d.className="week";let s=document.createElement("summary");s.textContent=w[0];let p=document.createElement("p");p.textContent=w[1];d.append(s,p);el.appendChild(d)})}
function makeOther(){let el=document.getElementById("otherGroups");others.forEach(g=>{let d=document.createElement("details");d.className="week";d.open=true;let s=document.createElement("summary");s.textContent=g[0];d.appendChild(s);let list=document.createElement("div");list.className="checklist";g[1].forEach((t,j)=>{let lab=document.createElement("label");lab.className="task";let cb=document.createElement("input");cb.type="checkbox";cb.checked=localStorage.getItem(key("other_"+g[0]+"_"+j))==="1";let span=document.createElement("span");span.textContent=t;if(cb.checked)lab.classList.add("done");cb.onchange=()=>{localStorage.setItem(key("other_"+g[0]+"_"+j),cb.checked?"1":"0");lab.classList.toggle("done",cb.checked);update()};lab.append(cb,span);list.appendChild(lab)});d.appendChild(list);el.appendChild(d)})}
document.querySelectorAll(".tab").forEach(b=>b.onclick=()=>{document.querySelectorAll(".tab").forEach(x=>x.classList.toggle("active",x===b));document.querySelectorAll(".panel").forEach(x=>x.classList.toggle("active",x.id===b.dataset.tab))});
makeWeeks();makeTasks("mathGroups",groups,"math");makeOther();update();
function calc(){let vals=["m","r","c","e"].map(id=>{let x=Number(document.getElementById(id).value)||0;let max={m:600,r:240,c:120,e:40}[id];return Math.max(0,Math.min(max,x))});let sum=vals.reduce((a,b)=>a+b,0);document.getElementById("total").textContent=sum+" / 1000";document.getElementById("scoreBar").style.width=(sum/10)+"%";document.getElementById("scoreMsg").textContent=sum>=600?"Your planned allocation reaches 600+.": "You need "+(600-sum)+" more planned marks to reach 600."}
["m","r","c","e"].forEach(id=>document.getElementById(id).addEventListener("input",calc));
</script></body></html>
