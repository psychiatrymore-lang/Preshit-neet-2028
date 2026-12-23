# Preshit-neet-2028
NEET 2028 question practice plateform
https://github.com/psychiatrymore-lang/Preshit-neet-2028.git
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Preshit NEET 2028 CBT</title>

<style>
*{box-sizing:border-box}

body{
 margin:0;
 background:#f2f5f9;
 color:#1d2935;
 font:16px Arial,sans-serif
}

header{
 background:#19364f;
 color:#fff;
 padding:16px 20px;
 display:flex;
 justify-content:space-between;
 align-items:center;
 gap:12px;
 flex-wrap:wrap
}

h1{font-size:20px;margin:0}

main{
 max-width:1180px;
 margin:22px auto;
 padding:0 14px
}

.panel{
 background:white;
 border-radius:11px;
 padding:20px;
 margin-bottom:16px;
 box-shadow:0 2px 9px #13283b12
}

button{
 border:0;
 border-radius:7px;
 padding:11px 15px;
 background:#1769aa;
 color:white;
 font-size:15px;
 cursor:pointer
}

button:disabled{opacity:.45;cursor:not-allowed}
.secondary{background:#64748b}
.warn{background:#bd7b13}
.danger{background:#c23d4b}

.muted{color:#637386;font-size:14px}

#timer{
 display:none;
 background:#fff;
 color:#19364f;
 border-radius:7px;
 padding:8px 13px;
 font-size:20px;
 font-weight:bold
}

#exam,#result{display:none}

.layout{
 display:grid;
 grid-template-columns:minmax(0,1fr) 285px;
 gap:16px
}

.qhead{
 display:flex;
 justify-content:space-between;
 gap:10px;
 flex-wrap:wrap;
 border-bottom:1px solid #e2e8ef;
 padding-bottom:12px
}

#qtext{
 white-space:pre-wrap;
 line-height:1.55;
 font-size:19px;
 margin:22px 0
}

.option{
 display:flex;
 gap:11px;
 padding:13px;
 border:1px solid #d7e0e9;
 border-radius:8px;
 margin:9px 0;
 cursor:pointer
}

.option:hover{background:#f5f9fd}
.option input{margin-top:3px}

.actions{
 display:flex;
 gap:8px;
 flex-wrap:wrap;
 margin-top:18px
}

.palette{
 display:grid;
 grid-template-columns:repeat(5,1fr);
 gap:7px;
 margin:12px 0
}

.palette button{
 padding:9px 0;
 background:#e4e9ef;
 color:#24374a
}

.palette .answered{
 background:#218653;
 color:white
}

.palette .marked{
 background:#8b5bb5;
 color:white
}

.palette .current{
 outline:3px solid #19364f;
 outline-offset:1px
}

.legend{
 font-size:12px;
 color:#526477;
 line-height:1.8
}

.score{
 font-size:34px;
 font-weight:bold;
 color:#19364f
}

.reviewitem{
 border-top:1px solid #e1e7ee;
 padding:13px 0;
 line-height:1.5
}

.ok{color:#218653;font-weight:bold}
.bad{color:#c23d4b;font-weight:bold}

@media(max-width:760px){
 .layout{grid-template-columns:1fr}
 h1{font-size:17px}
}
</style>
</head>

<body>

<header>
 <h1>Welcome, Preshit! · NEET 2028 CBT Practice</h1>
 <div id="timer">180:00</div>
</header>

<main>

<section id="setup" class="panel">

<h2>Your personal NEET question bank</h2>

<p>Select a JSON question file to begin.</p>

<input id="file" type="file" accept=".json,application/json">

<p id="status" class="muted">
No question file loaded yet.
</p>

<p class="muted">
Expected format: an array of questions or
{ "questions": [...] }.
Each question needs question, options (array),
and answer (0–3 or A–D).
Optional: explanation, subject, chapter, number.
</p>

<button id="start" disabled>Start Practice</button>

<p id="error" class="bad"></p>

</section>

<section id="exam">

<div class="layout">

<div class="panel">

<div class="qhead">
<strong id="qnum"></strong>
<span id="meta" class="muted"></span>
</div>

<div id="qtext"></div>

<div id="opts"></div>

<div class="actions">

<button id="prev" class="secondary">Previous</button>

<button id="next">Next</button>

<button id="mark" class="warn">
Mark for review
</button>

<button id="clear" class="secondary">
Clear response
</button>

</div>

</div>

<aside class="panel">

<h3>Question palette</h3>

<div id="palette" class="palette"></div>

<div class="legend">
Green: answered · Purple: marked for review · Grey: unanswered
</div>

<hr>

<p id="progress" class="muted"></p>

<button id="submit" class="danger" style="width:100%">
Submit test
</button>

</aside>

</div>

</section>

<section id="result" class="panel">

<h2>Test submitted</h2>

<div id="score" class="score"></div>

<p id="summary"></p>

<button id="review">
Review answers and explanations
</button>

<button id="again" class="secondary">
Load another paper
</button>

<div id="reviewbox" style="display:none;margin-top:18px"></div>

</section>

</main>

<script>

let qs=[];
let ans=[];
let marks=[];
let cur=0;
let left=10800;
let clock=null;
let done=false;

const el=id=>document.getElementById(id);


// Convert answer to option index

function answerIndex(q){

 let a=q.answer;

 if(Number.isInteger(a)) return a;

 if(typeof a==="string"){

  let s=a.trim().toUpperCase();

  if("ABCD".includes(s)&&s.length===1)
   return s.charCodeAt(0)-65;

  let n=Number(s);

  if(Number.isInteger(n)) return n;

  return (q.options||[]).findIndex(
   x=>String(x).trim()===a.trim()
  );

 }

 return -1;

}


// Validate question format

function normalize(q,i){

 let question=q.question??q.text??q.q;

 let options=q.options??q.choices;

 let a=answerIndex({...q,options});

 if(
  typeof question!=="string"||
  !Array.isArray(options)||
  options.length<2||
  a<0||
  a>=options.length
 ){

  throw Error(
   "Question "+(i+1)+
   ": check question text, options, and answer. "+
   "Answer must be 0–3 or A–D."
  );

 }

 return {
  ...q,
  question,
  options:options.map(String),
  answer:a
 };

}


// Upload JSON

el("file").onchange=async e=>{

 el("start").disabled=true;
 el("error").textContent="";

 let f=e.target.files[0];

 if(!f)return;

 try{

  let d=JSON.parse(await f.text());

  let arr=Array.isArray(d)?d:d.questions;

  if(!Array.isArray(arr)||!arr.length)
   throw Error(
    'JSON needs a non-empty questions array.'
   );

  qs=arr.map(normalize);

  ans=Array(qs.length).fill(null);

  marks=Array(qs.length).fill(false);

  el("status").textContent=
   `Loaded ${qs.length} questions from ${f.name}.`;

  el("start").disabled=false;

 }catch(err){

  qs=[];

  el("status").textContent="File could not be loaded.";

  el("error").textContent=err.message;

 }

};


// Start practice

el("start").onclick=()=>{

 if(!qs.length)return;

 cur=0;
 left=10800;
 done=false;

 el("setup").style.display="none";
 el("result").style.display="none";
 el("exam").style.display="block";
 el("timer").style.display="block";

 draw();
 runClock();

};


// Timer

function runClock(){

 clearInterval(clock);

 tick();

 clock=setInterval(()=>{

  left--;

  tick();

  if(left<=0){

   clearInterval(clock);

   finish(true);

  }

 },1000);

}


function tick(){

 el("timer").textContent=
  String(Math.floor(left/60)).padStart(3,"0")+
  ":"+
  String(left%60).padStart(2,"0");

 el("timer").style.color=
  left<=300?"#c23d4b":"#19364f";

}


// Display question

function draw(){

 let q=qs[cur];

 el("qnum").textContent=
  `Question ${cur+1} of ${qs.length}`;

 el("meta").textContent=[
  q.subject,
  q.chapter,
  q.number!=null?"Original Q"+q.number:""
 ].filter(Boolean).join(" · ");

 el("qtext").textContent=q.question;

 el("opts").innerHTML="";

 q.options.forEach((v,i)=>{

  let lab=document.createElement("label");

  lab.className="option";

  let r=document.createElement("input");

  r.type="radio";
  r.name="answer";
  r.checked=ans[cur]===i;
  r.disabled=done;

  r.onchange=()=>{

   ans[cur]=i;

   palette();

  };

  let s=document.createElement("span");

  s.textContent=
   String.fromCharCode(65+i)+". "+v;

  lab.append(r,s);

  el("opts").append(lab);

 });

 el("prev").disabled=cur===0;

 el("next").disabled=cur===qs.length-1;

 el("mark").textContent=
  marks[cur]?"Remove review mark":"Mark for review";

 palette();

}


// Question navigation palette

function palette(){

 el("palette").innerHTML="";

 qs.forEach((q,i)=>{

  let b=document.createElement("button");

  b.textContent=i+1;

  if(ans[i]!==null)
   b.classList.add("answered");

  if(marks[i])
   b.classList.add("marked");

  if(i===cur)
   b.classList.add("current");

  b.onclick=()=>{

   cur=i;

   draw();

  };

  el("palette").append(b);

 });

 el("progress").textContent=
  `Answered: ${ans.filter(x=>x!==null).length} / ${qs.length}`+
  ` · Unanswered: ${ans.filter(x=>x===null).length}`;

}


// Navigation controls

el("prev").onclick=()=>{

 if(cur>0){

  cur--;

  draw();

 }

};


el("next").onclick=()=>{

 if(cur<qs.length-1){

  cur++;

  draw();

 }

};


el("mark").onclick=()=>{

 marks[cur]=!marks[cur];

 draw();

};


el("clear").onclick=()=>{

 ans[cur]=null;

 draw();

};


el("submit").onclick=()=>finish(false);


// Submit and calculate score

function finish(auto){

 if(done)return;

 if(
  !auto&&
  !confirm("Submit this test? You will not be able to change answers.")
 )return;

 done=true;

 clearInterval(clock);

 let c=0,w=0,u=0;

 qs.forEach((q,i)=>{

  if(ans[i]===null)u++;

  else if(ans[i]===q.answer)c++;

  else w++;

 });

 el("exam").style.display="none";

 el("result").style.display="block";

 el("timer").style.display="none";

 el("score").textContent=
  `${c*4-w} / ${qs.length*4}`;

 el("summary").textContent=
  `Correct: ${c} · Incorrect: ${w} · Unanswered: ${u} · `+
  `Attempted accuracy: ${
   c+w?(100*c/(c+w)).toFixed(2):"0.00"
  }%`+
  (auto?" · Time expired.":"");

 el("reviewbox").style.display="none";

 el("reviewbox").innerHTML="";

}


// Answer review and explanations

el("review").onclick=()=>{

 let box=el("reviewbox");

 box.style.display=
  box.style.display==="none"?"block":"none";

 box.innerHTML="";

 qs.forEach((q,i)=>{

  let d=document.createElement("div");

  d.className="reviewitem";

  let h=document.createElement("div");

  h.innerHTML=`<b>Q${i+1}.</b> `;

  h.append(document.createTextNode(q.question));

  let p=document.createElement("p");

  let st=
   ans[i]===q.answer?
   '<span class="ok">Correct</span>':
   ans[i]===null?
   '<span class="bad">Unanswered</span>':
   '<span class="bad">Incorrect</span>';

  p.innerHTML=st+" · Your answer: ";

  p.append(document.createTextNode(
   ans[i]===null?"Not answered":q.options[ans[i]]
  ));

  let a=document.createElement("p");

  a.innerHTML="<b>Correct answer: </b>";

  a.append(document.createTextNode(q.options[q.answer]));

  d.append(h,p,a);

  if(q.explanation){

   let x=document.createElement("p");

   x.innerHTML="<b>Explanation: </b>";

   x.append(document.createTextNode(String(q.explanation)));

   d.append(x);

  }

  box.append(d);

 });

};


// Load another paper

el("again").onclick=()=>{

 clearInterval(clock);

 qs=[];
 ans=[];
 marks=[];

 el("file").value="";

 el("status").textContent=
  "No question file loaded yet.";

 el("start").disabled=true;

 el("result").style.display="none";

 el("setup").style.display="block";

};

</script>

</body>
</html>
