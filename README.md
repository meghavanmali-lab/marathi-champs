<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>माझी मराठी शाळा | Majhi Marathi Shala</title>
<style>
:root{--navy:#24315e;--pink:#ff6f91;--orange:#ffad5a;--yellow:#ffe28a;--teal:#4ecdc4;--cream:#fffaf2;--ink:#29304a;--muted:#68708a;--white:#fff}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;font-family:Arial,"Noto Sans Devanagari",sans-serif;background:var(--cream);color:var(--ink);line-height:1.6}
header{position:sticky;top:0;z-index:20;background:rgba(255,250,242,.95);backdrop-filter:blur(10px);box-shadow:0 3px 18px #24315e12}
.nav{max-width:1150px;margin:auto;padding:12px 22px;display:flex;align-items:center;justify-content:space-between;gap:16px}
.brand{display:flex;align-items:center;gap:10px;text-decoration:none;color:var(--navy);font-weight:900;font-size:1.05rem}
.brand-icon{width:42px;height:42px;border-radius:14px;background:linear-gradient(135deg,var(--pink),var(--orange));display:grid;place-items:center;color:white;font-size:1.5rem}
nav{display:flex;gap:18px;align-items:center}
nav a{color:var(--navy);text-decoration:none;font-size:.92rem;font-weight:700}
nav a:hover{color:#e64f78}
.menu-btn{display:none;border:0;background:var(--navy);color:white;border-radius:10px;padding:9px 12px;font-size:1.1rem}
.hero{max-width:1150px;margin:28px auto 0;padding:25px 22px 48px;display:grid;grid-template-columns:1.1fr .9fr;gap:30px;align-items:center}
.eyebrow{display:inline-block;background:#ffe8ee;color:#c83e67;padding:7px 13px;border-radius:30px;font-size:.82rem;font-weight:800}
h1{font-size:clamp(2.4rem,6vw,4.7rem);line-height:1.08;color:var(--navy);margin:18px 0}
h1 span{color:#ec5b80}
.hero p{font-size:1.1rem;color:var(--muted);max-width:560px}
.actions{display:flex;gap:12px;flex-wrap:wrap;margin-top:24px}
.btn{display:inline-block;border:0;border-radius:14px;padding:12px 19px;font-weight:800;text-decoration:none;cursor:pointer;font-size:.95rem}
.btn-primary{background:var(--pink);color:white;box-shadow:0 8px 18px #ff6f9133}
.btn-light{background:white;color:var(--navy);border:1px solid #e8e5e0}
.hero-art{min-height:340px;border-radius:34px;background:linear-gradient(145deg,#ffe28a,#ffb5c5 58%,#a5e9e1);display:grid;place-items:center;position:relative;overflow:hidden}
.book{width:230px;height:185px;background:white;border-radius:18px 18px 24px 24px;box-shadow:0 22px 35px #5d47702a;transform:rotate(-7deg);display:grid;place-items:center;text-align:center;border-bottom:12px solid #e9edf8}
.book strong{font-size:5rem;color:#ed6687;line-height:1}
.book small{font-weight:800;color:var(--navy)}
.float{position:absolute;background:white;border-radius:18px;padding:12px 16px;box-shadow:0 10px 25px #29304a18;font-weight:900;color:var(--navy)}
.f1{top:35px;left:25px;transform:rotate(-8deg)}.f2{right:20px;top:95px;transform:rotate(8deg)}.f3{bottom:25px;left:35px;transform:rotate(5deg)}
.spark{position:absolute;font-size:2rem}
.s1{right:55px;bottom:40px}.s2{left:45%;top:25px}
.section{padding:62px 22px}
.section-inner{max-width:1100px;margin:auto}
.section-head{text-align:center;max-width:650px;margin:0 auto 32px}
.kicker{color:#e45c80;font-weight:900;text-transform:uppercase;letter-spacing:1.4px;font-size:.76rem}
h2{font-size:clamp(1.8rem,4vw,2.6rem);color:var(--navy);margin:8px 0}
.section-head p{color:var(--muted);margin:0}
.cards{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
.card{background:white;padding:23px;border-radius:22px;box-shadow:0 8px 25px #24315e0b;border:1px solid #f0eee9;transition:.2s}
.card:hover{transform:translateY(-4px);box-shadow:0 14px 30px #24315e12}
.card-icon{width:55px;height:55px;border-radius:17px;display:grid;place-items:center;font-size:1.8rem;margin-bottom:14px}
.pink{background:#ffe8ee}.yellow{background:#fff2c9}.teal{background:#ddf8f3}.purple{background:#eee8ff}.peach{background:#ffeadb}.blue{background:#e5efff}
.card h3{color:var(--navy);margin:0 0 6px}.card p{color:var(--muted);font-size:.94rem;margin:0 0 14px}
.text-link{color:#d94f75;text-decoration:none;font-weight:900}
.soft{background:#f2f7ff}
.alphabet-box{background:white;border-radius:25px;padding:25px;box-shadow:0 8px 25px #24315e0b}
.tabs{display:flex;gap:9px;flex-wrap:wrap;margin-bottom:18px}
.tab{border:1px solid #e4e6ee;background:white;color:var(--navy);padding:9px 16px;border-radius:30px;font-weight:800;cursor:pointer}
.tab.active{background:var(--navy);color:white}
.letters{display:grid;grid-template-columns:repeat(auto-fit,minmax(65px,1fr));gap:10px}
.letter{background:#fff7eb;border-radius:14px;padding:13px 5px;text-align:center;font-size:1.7rem;color:#d95d7d;font-weight:900;border:1px solid #ffebd2}
.letter small{display:block;font-size:.68rem;color:var(--muted);font-weight:600}
.practice{display:grid;grid-template-columns:1fr 1fr;gap:20px;align-items:stretch}
.practice-panel{border-radius:25px;padding:26px;background:var(--navy);color:white}
.practice-panel h3{font-size:1.45rem;margin:0 0 8px}.practice-panel p{color:#e0e5fa}
.prompt{background:#ffffff18;border:1px solid #ffffff35;border-radius:16px;padding:16px;margin:16px 0;font-size:1.2rem}
.quiz-panel{background:white;border-radius:25px;padding:26px;box-shadow:0 8px 25px #24315e0b}
.quiz-panel h3{margin-top:0;color:var(--navy)}
.answers{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.answer{padding:12px;border:1px solid #e6e8ef;background:#fbfcff;border-radius:12px;cursor:pointer;font-weight:800;color:var(--navy)}
.answer:hover{border-color:var(--pink);background:#fff3f6}
#quizFeedback{min-height:28px;font-weight:800;margin-top:12px}
.tip{margin-top:18px;background:#fff5d9;border-radius:16px;padding:14px;color:#66512a}
footer{background:var(--navy);color:white;padding:38px 22px}
.footer-inner{max-width:1100px;margin:auto;display:flex;justify-content:space-between;gap:25px;flex-wrap:wrap}
footer p{color:#d9def2;margin:7px 0}
footer a{color:#ffe28a;text-decoration:none}
.small{font-size:.84rem;color:#d9def2}
#topBtn{position:fixed;right:18px;bottom:18px;border:0;background:var(--pink);color:white;border-radius:50%;width:45px;height:45px;font-size:1.2rem;cursor:pointer;box-shadow:0 8px 20px #24315e25}
@media(max-width:760px){
 .hero{grid-template-columns:1fr;padding-top:22px}.hero-art{min-height:260px}
 nav{display:none;position:absolute;left:12px;right:12px;top:68px;background:white;padding:18px;border-radius:16px;box-shadow:0 12px 25px #24315e22;flex-direction:column;align-items:flex-start}
 nav.open{display:flex}.menu-btn{display:block}
 .cards{grid-template-columns:1fr 1fr}.practice{grid-template-columns:1fr}
}
@media(max-width:480px){.cards{grid-template-columns:1fr}.hero{padding-left:18px;padding-right:18px}.section{padding:48px 18px}.hero-art{min-height:230px}.book{width:190px;height:155px}.book strong{font-size:4rem}}
</style>
</head>
<body>
<header>
 <div class="nav">
  <a class="brand" href="#home"><span class="brand-icon">अ</span><span>माझी मराठी शाळा<br><small style="font-size:.68rem;color:#737b96">MAJHI MARATHI SHALA</small></span></a>
  <button class="menu-btn" id="menuBtn" aria-label="Open menu">☰</button>
  <nav id="navLinks">
   <a href="#home">Home</a><a href="#learn">Learn</a><a href="#alphabet">Alphabet</a><a href="#practice">Practice</a><a href="#quiz">Quiz</a>
  </nav>
 </div>
</header>

<main>
<section class="hero" id="home">
 <div>
  <span class="eyebrow">🌈 Learn • Explore • Enjoy</span>
  <h1>नमस्कार!<br>Welcome to <span>Marathi</span></h1>
  <p>Discover the beautiful Marathi language through fun activities, new words, stories, speaking practice and games. चला, मराठी शिकूया!</p>
  <div class="actions"><a class="btn btn-primary" href="#learn">Start Learning →</a><a class="btn btn-light" href="#alphabet">Explore अक्षरमाला</a></div>
 </div>
 <div class="hero-art" aria-label="Illustration of a Marathi learning book">
  <span class="float f1">शिका 📚</span><span class="float f2">खेळा 🎨</span><span class="float f3">बोला 💬</span>
  <span class="spark s1">✨</span><span class="spark s2">⭐</span>
  <div class="book"><div><strong>अ</strong><br><small>माझी मराठी शाळा</small></div></div>
 </div>
</section>

<section class="section" id="learn">
 <div class="section-inner">
  <div class="section-head"><span class="kicker">Explore and learn</span><h2>आज आपण काय शिकणार?</h2><p>Choose a learning zone and begin your Marathi adventure.</p></div>
  <div class="cards">
   <article class="card"><div class="card-icon pink">🔤</div><h3>वर्णमाला</h3><p>Learn स्वर, व्यंजन and Marathi letters step by step.</p><a class="text-link" href="#alphabet">Explore letters →</a></article>
   <article class="card"><div class="card-icon yellow">🧠</div><h3>शब्दसंग्रह</h3><p>Build your vocabulary with everyday Marathi words.</p><a class="text-link" href="#vocabulary">Learn new words →</a></article>
   <article class="card"><div class="card-icon teal">📖</div><h3>वाचन</h3><p>Read short passages, stories and simple sentences.</p><a class="text-link" href="#practice">Start reading →</a></article>
   <article class="card"><div class="card-icon purple">✍️</div><h3>लेखन</h3><p>Practise letters, words and sentence building.</p><a class="text-link" href="#practice">Try writing →</a></article>
   <article class="card"><div class="card-icon peach">🎤</div><h3>बोलण्याचा सराव</h3><p>Speak about yourself, your family and daily life.</p><a class="text-link" href="#practice">Start speaking →</a></article>
   <article class="card"><div class="card-icon blue">🎮</div><h3>खेळ आणि प्रश्नमंजुषा</h3><p>Test what you know with a quick interactive quiz.</p><a class="text-link" href="#quiz">Play a quiz →</a></article>
  </div>
 </div>
</section>

<section class="section soft" id="alphabet">
 <div class="section-inner">
  <div class="section-head"><span class="kicker">Marathi basics</span><h2>मराठी वर्णमाला</h2><p>Select a group to explore the letters. Say each letter aloud!</p></div>
  <div class="alphabet-box">
   <div class="tabs"><button class="tab active" data-group="vowels">स्वर (Vowels)</button><button class="tab" data-group="consonants">व्यंजन (Consonants)</button></div>
   <div class="letters" id="letterGrid"></div>
  </div>
 </div>
</section>

<section class="section" id="vocabulary">
 <div class="section-inner">
  <div class="section-head"><span class="kicker">Everyday Marathi</span><h2>नवे शब्द शिकूया</h2><p>Learn useful words that you can use every day.</p></div>
  <div class="cards">
   <article class="card"><div class="card-icon pink">🌞</div><h3>नमस्कार</h3><p>Hello / Greetings</p></article>
   <article class="card"><div class="card-icon yellow">💧</div><h3>पाणी</h3><p>Water</p></article>
   <article class="card"><div class="card-icon teal">📚</div><h3>पुस्तक</h3><p>Book</p></article>
   <article class="card"><div class="card-icon purple">🏠</div><h3>घर</h3><p>House / Home</p></article>
   <article class="card"><div class="card-icon peach">🌸</div><h3>फूल</h3><p>Flower</p></article>
   <article class="card"><div class="card-icon blue">मित्र</div><h3>मित्र</h3><p>Friend</p></article>
  </div>
 </div>
</section>

<section class="section soft" id="practice">
 <div class="section-inner">
  <div class="section-head"><span class="kicker">Speak with confidence</span><h2>चला, बोलण्याचा सराव करूया!</h2><p>Read the prompts aloud. You can practise with a partner, too.</p></div>
  <div class="practice">
   <div class="practice-panel">
    <h3>🎤 माझी ओळख</h3><p>Introducing myself</p>
    <div class="prompt">नमस्कार! माझे नाव ______ आहे.</div>
    <div class="prompt">मी ______ इयत्तेत शिकतो / शिकते.</div>
    <div class="prompt">मला मराठी शिकायला आवडते.</div>
    <p class="small">Tip: Fill in the blanks and speak clearly.</p>
   </div>
   <div class="quiz-panel">
    <h3>✏️ वाक्य पूर्ण करा</h3>
    <p>Choose the correct word:</p>
    <p><strong>मला ______ प्यायला आवडते.</strong></p>
    <div class="answers">
     <button class="answer" data-correct="false">पुस्तक (Book)</button>
     <button class="answer" data-correct="true">पाणी (Water)</button>
     <button class="answer" data-correct="false">फूल (Flower)</button>
     <button class="answer" data-correct="false">घर (Home)</button>
    </div>
    <div id="practiceFeedback" aria-live="polite"></div>
   </div>
  </div>
 </div>
</section>

<section class="section" id="quiz">
 <div class="section-inner">
  <div class="section-head"><span class="kicker">Quick challenge</span><h2>मराठी प्रश्नमंजुषा</h2><p>Choose the correct English meaning of the Marathi word.</p></div>
  <div class="quiz-panel" style="max-width:650px;margin:auto">
   <h3 id="quizQuestion">What does “पुस्तक” mean?</h3>
   <div class="answers" id="quizAnswers">
    <button class="answer" data-answer="Flower">Flower</button><button class="answer" data-answer="Book">Book</button><button class="answer" data-answer="Water">Water</button><button class="answer" data-answer="Friend">Friend</button>
   </div>
   <div id="quizFeedback" aria-live="polite"></div>
   <button class="btn btn-primary" id="nextQuestion" style="margin-top:12px">Next question →</button>
  </div>
  <div class="tip" style="max-width:650px;margin:20px auto 0">💡 <strong>Learning tip:</strong> रोज थोडा मराठी बोलण्याचा प्रयत्न करा. Little practice every day makes a big difference!</div>
 </div>
</section>
</main>

<footer>
 <div class="footer-inner">
  <div><h2 style="color:white;margin:0">माझी मराठी शाळा</h2><p>Learn Marathi with joy, curiosity and confidence.</p></div>
  <div><strong>Explore</strong><p><a href="#alphabet">Alphabet</a> · <a href="#vocabulary">Vocabulary</a> · <a href="#practice">Speaking</a> · <a href="#quiz">Quiz</a></p></div>
  <div class="small">© 2026 Majhi Marathi Shala<br>Made for young Marathi learners 💛</div>
 </div>
</footer>
<button id="topBtn" title="Back to top" aria-label="Back to top">↑</button>

<script>
const vowelLetters=["अ","आ","इ","ई","उ","ऊ","ऋ","ए","ऐ","ओ","औ","अं","अः"];
const consonantLetters=["क","ख","ग","घ","ङ","च","छ","ज","झ","ञ","ट","ठ","ड","ढ","ण","त","थ","द","ध","न","प","फ","ब","भ","म","य","र","ल","व","श","ष","स","ह","ळ","क्ष","ज्ञ"];
const grid=document.getElementById("letterGrid");
function showLetters(group){
 const list=group==="vowels"?vowelLetters:consonantLetters;
 grid.innerHTML=list.map(letter=>`<div class="letter">${letter}<small>${group==="vowels"?"Swar":"Vyanjan"}</small></div>`).join("");
}
showLetters("vowels");
document.querySelectorAll(".tab").forEach(tab=>tab.addEventListener("click",()=>{
 document.querySelectorAll(".tab").forEach(t=>t.classList.remove("active"));
 tab.classList.add("active");showLetters(tab.dataset.group);
}));
document.getElementById("menuBtn").addEventListener("click",()=>document.getElementById("navLinks").classList.toggle("open"));
document.querySelectorAll("#navLinks a").forEach(a=>a.addEventListener("click",()=>document.getElementById("navLinks").classList.remove("open")));
document.querySelectorAll("#practice .answer").forEach(btn=>btn.addEventListener("click",()=>{
 const feedback=document.getElementById("practiceFeedback");
 feedback.textContent=btn.dataset.correct==="true"?"बरोबर! छान केले! 🎉":"पुन्हा प्रयत्न करा. Try again!";
 feedback.style.color=btn.dataset.correct==="true"?"#16845d":"#d94f75";
}));
const questions=[
 {word:"पुस्तक",correct:"Book",options:["Flower","Book","Water","Friend"]},
 {word:"पाणी",correct:"Water",options:["House","Water","Friend","Book"]},
 {word:"फूल",correct:"Flower",options:["Flower","Water","House","Hello"]},
 {word:"मित्र",correct:"Friend",options:["Book","Hello","Friend","Flower"]},
 {word:"घर",correct:"House",options:["Water","House","Book","Flower"]}
];
let qIndex=0,answered=false;
function renderQuestion(){
 const q=questions[qIndex];answered=false;
 document.getElementById("quizQuestion").textContent=`What does “${q.word}” mean?`;
 document.getElementById("quizFeedback").textContent="";
 document.getElementById("quizAnswers").innerHTML=q.options.map(option=>`<button class="answer" data-answer="${option}">${option}</button>`).join("");
 document.querySelectorAll("#quizAnswers .answer").forEach(btn=>btn.addEventListener("click",()=>{
  if(answered)return;answered=true;
  const good=btn.dataset.answer===q.correct;
  document.getElementById("quizFeedback").textContent=good?"Correct! शाब्बास! 🎉":"Not quite. The answer is "+q.correct+". Keep practising!";
  document.getElementById("quizFeedback").style.color=good?"#16845d":"#d94f75";
 }));
}
document.getElementById("nextQuestion").addEventListener("click",()=>{qIndex=(qIndex+1)%questions.length;renderQuestion()});
renderQuestion();
document.getElementById("topBtn").addEventListener("click",()=>window.scrollTo({top:0,behavior:"smooth"}));
</script>
</body>
</html>
