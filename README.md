# englishlearningb1andb2
Learn English b1 and b2
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#173c35">
<title>Daily English Journey | B1–B2</title>
<style>
:root{--ink:#18332e;--muted:#65746e;--green:#1e5a4c;--mint:#e8f2ed;--cream:#fbfaf6;--gold:#d9a441;--line:#e3e8e3;--white:#fff;--red:#a94442}
*{box-sizing:border-box}body{margin:0;background:var(--cream);color:var(--ink);font:16px/1.55 system-ui,-apple-system,"Segoe UI",sans-serif}
header{background:linear-gradient(120deg,#173c35,#286b58);color:white;padding:24px 18px 20px}
.wrap{max-width:980px;margin:auto;padding:0 16px}
.top{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}
.brand{font-weight:800;letter-spacing:.3px;font-size:18px}.level{font-size:12px;border:1px solid #ffffff70;border-radius:30px;padding:5px 10px}
h1{font-size:clamp(26px,5vw,38px);line-height:1.12;margin:22px 0 8px}
header p{margin:0;color:#e0eee8;max-width:650px}
main{padding:18px 0 48px}
.nav{display:flex;gap:8px;overflow:auto;padding:4px 0 14px}
.nav button,.btn{border:0;border-radius:12px;padding:10px 14px;background:var(--mint);color:var(--green);font-weight:700;cursor:pointer;white-space:nowrap}
.nav button.active,.btn.primary{background:var(--green);color:white}
.card{background:white;border:1px solid var(--line);border-radius:18px;padding:18px;margin:12px 0;box-shadow:0 4px 18px #1d45340a}
.row{display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap}
h2{font-size:22px;margin:0 0 8px}h3{font-size:17px;margin:0 0 8px}
.small{font-size:13px;color:var(--muted)}.muted{color:var(--muted)}
.passage{font-size:18px;line-height:1.9}
.word{color:#17634e;font-weight:750;text-decoration:underline;text-decoration-style:dotted;text-underline-offset:4px;cursor:pointer}
.word:focus{outline:2px solid var(--gold);border-radius:3px}
.actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
button:focus-visible{outline:3px solid #e2b34c;outline-offset:2px}
.wordbox{background:#f1f7f3;border-left:4px solid var(--green);padding:14px;border-radius:10px;margin-top:14px}
.tag{font-size:12px;background:#f3f0e5;padding:4px 8px;border-radius:20px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:10px}
.stat{background:#f4f7f4;border-radius:14px;padding:14px}.stat strong{font-size:26px;display:block}
.progress{height:9px;background:#e8eee9;border-radius:10px;overflow:hidden}.progress span{display:block;height:100%;background:#3c8b6b;width:0}
.q{padding:14px 0;border-top:1px solid var(--line)}.q:first-child{border-top:0}
.option{display:block;border:1px solid var(--line);padding:10px 12px;border-radius:10px;margin:7px 0;cursor:pointer}
.option input{margin-right:8px;accent-color:var(--green)}
.feedback{font-weight:650;margin-top:8px}.correct{color:#23734f}.wrong{color:var(--red)}
input[type=text],select{padding:10px;border:1px solid var(--line);border-radius:10px;font:inherit;max-width:100%}
.listitem{padding:12px 0;border-top:1px solid var(--line)}.listitem:first-child{border-top:0}
footer{text-align:center;color:var(--muted);font-size:12px;padding:24px}
.hidden{display:none!important}
@media(min-width:700px){.card{padding:22px}.passage{font-size:19px}}
</style>
</head>
<body>
<header><div class="wrap">
  <div class="top"><div class="brand">✦ DAILY ENGLISH JOURNEY</div><div class="level">B1–B2 · British English</div></div>
  <h1>Grow your English,<br>one day at a time.</h1>
  <p>Read a little. Listen carefully. Learn useful words. Practise every day.</p>
</div></header>
<main class="wrap">
  <div class="nav" id="nav">
    <button class="active" data-tab="lesson">Today's lesson</button>
    <button data-tab="notebook">Vocabulary notebook</button>
    <button data-tab="progress">My progress</button>
    <button data-tab="guide">How to use</button>
  </div>
  <section id="lesson">
    <div class="row"><div><div class="small" id="dayLabel">DAY 1 OF 7 · READING</div><h2 id="lessonTitle">A Hectic Morning</h2></div><select id="lessonSelect" aria-label="Choose lesson"></select></div>
    <div class="card">
      <div class="row"><h3>Read and listen</h3><span class="tag">About 2–3 minutes</span></div>
      <p class="small">Tap an underlined word to see its meaning and translations.</p>
      <div id="passage" class="passage"></div>
      <div class="actions"><button class="btn primary" id="playPassage">▶ Listen to the passage</button><button class="btn" id="stopAudio">■ Stop</button></div>
      <p class="small" id="voiceStatus">Audio uses the speech voices available on your device. Choose an English (United Kingdom) voice if one is available in your browser settings.</p>
      <div id="wordDetail" class="wordbox hidden" aria-live="polite"></div>
    </div>
    <div class="card">
      <div class="row"><h3>Key vocabulary</h3><span class="small" id="wordCount"></span></div>
      <div id="vocabList" class="grid"></div>
    </div>
    <div class="card">
      <div class="row"><h3>Quick practice</h3><span class="tag">Instant feedback</span></div>
      <div id="quiz"></div>
      <div class="actions"><button class="btn primary" id="checkQuiz">Check my answers</button><button class="btn" id="resetQuiz">Try again</button></div>
      <div id="quizResult" class="feedback" aria-live="polite"></div>
    </div>
    <div class="row"><button class="btn" id="prevLesson">← Previous</button><button class="btn primary" id="completeLesson">Mark lesson complete ✓</button><button class="btn" id="nextLesson">Next lesson →</button></div>
  </section>
  <section id="notebook" class="hidden">
    <div class="card"><div class="row"><div><h2>My vocabulary notebook</h2><p class="small">Save useful words while you read. Your saved list stays on this device.</p></div><span class="tag" id="savedCount">0 words</span></div>
      <div class="row"><input id="searchWords" type="text" placeholder="Search saved words…" aria-label="Search saved words"><button class="btn" id="exportWords">Export words</button></div>
      <div id="savedWords" style="margin-top:12px"></div>
    </div>
  </section>
  <section id="progress" class="hidden">
    <div class="card"><h2>My learning progress</h2><div class="grid" style="margin:14px 0"><div class="stat"><strong id="doneCount">0/7</strong><span class="small">Lessons completed</span></div><div class="stat"><strong id="savedStat">0</strong><span class="small">Words saved</span></div><div class="stat"><strong id="quizStat">0%</strong><span class="small">Latest quiz score</span></div></div>
      <div class="row"><strong>Course progress</strong><span class="small" id="progressLabel">0%</span></div><div class="progress"><span id="progressBar"></span></div>
      <p class="small">Progress is stored locally in this browser. It may not automatically transfer to another device or browser.</p>
      <button class="btn" id="resetProgress">Reset my progress</button>
    </div>
  </section>
  <section id="guide" class="hidden">
    <div class="card"><h2>Your 10-minute daily routine</h2><ol><li><b>Read (3 min):</b> read the passage once without stopping.</li><li><b>Listen (2 min):</b> play the passage and notice the rhythm.</li><li><b>Learn (3 min):</b> tap new words, say them aloud and save useful ones.</li><li><b>Review (2 min):</b> answer the quiz and revisit saved words.</li></ol></div>
    <div class="card"><h3>About pronunciation audio</h3><p>This website uses your browser's built-in text-to-speech feature. On many Android devices, you can manage installed voices under your device's text-to-speech settings. Select an English (United Kingdom) voice where available. If no British voice is installed, the browser may use another available voice.</p><p>For clearer pronunciation, listen to a word, repeat it aloud, then listen again. Audio quality and voice availability depend on your device and browser.</p></div>
    <div class="card"><h3>Free and private</h3><p>No account or paid subscription is required. Your saved vocabulary and progress are stored in your browser on this device. Use “Export words” to keep a copy of your vocabulary list.</p></div>
  </section>
</main>
<footer>Daily English Journey · Starter course · B1–B2 · British English</footer>
<script>
const lessons = [
{title:"A Hectic Morning",topic:"Daily life",passage:"On Monday morning, Emma woke up later than usual. It was going to be a hectic day, and she had already fallen behind schedule. As she hurried towards the bus stop, commuters were jostling for space, seemingly oblivious to the people around them. Emma took a deep breath and checked her list. She had to submit a report, attend a meeting and collect a parcel. Although she felt overwhelmed, she decided to deal with one task at a time. By lunchtime, the worst of the rush had begun to peter out. She realised that staying calm had helped her make better decisions.",words:[
["hectic","very busy, full of activity, often in a stressful way","忙碌的；忙乱的","sibuk; kelam-kabut","The office was hectic before the deadline.","adjective"],
["fall behind schedule","to be later than planned","落后于进度；未按计划进行","ketinggalan jadual","We fell behind schedule because of the rain.","phrase"],
["jostle","to push or knock against someone in a crowd","（在人群中）推挤","bersesak-sesak; tolak-menolak","People jostled to get onto the train.","verb"],
["oblivious","not noticing or realising what is happening","未察觉的；浑然不知的","tidak menyedari; leka","He was oblivious to the noise outside.","adjective"],
["overwhelmed","feeling that something is too much to manage","不知所措的；难以应付的","berasa terbeban; kewalahan","She felt overwhelmed by her workload.","adjective"],
["peter out","to gradually become weaker or come to an end","逐渐减弱；慢慢停止","semakin reda; beransur-ansur berhenti","The applause gradually petered out.","phrasal verb"]],quiz:[
["What made Emma feel under pressure?","She had several tasks to complete.","She had missed her flight.","She had lost her phone.","A"],
["What does “oblivious” mean in the passage?","Very excited","Not aware of what is happening","Extremely tired","Ready to help","B"],
["What happened by lunchtime?","The crowd became larger.","Emma cancelled every task.","The rush began to decrease.","The report was rejected.","C"]]},
{title:"A Small Act of Kindness",topic:"People and relationships",passage:"When Daniel noticed an elderly man struggling with his shopping bags, he paused to offer assistance. The man initially declined, insisting that he could manage on his own. However, after a brief conversation, he accepted Daniel's help. They walked slowly towards the man's flat, exchanging stories along the way. Daniel discovered that the man had recently moved to the neighbourhood and knew very few people. Before saying goodbye, Daniel encouraged him to join the local community group. A simple gesture had turned an ordinary afternoon into a meaningful encounter.",words:[
["struggle","to have difficulty doing something","费力；挣扎","bergelut; menghadapi kesukaran","She struggled to carry the heavy box.","verb"],
["decline","to politely refuse something","婉拒；谢绝","menolak dengan sopan","He declined the invitation.","verb"],
["insist","to say firmly that something is true or must happen","坚持；坚决表示","bertegas; mendesak","She insisted on paying for lunch.","verb"],
["encounter","an unexpected or informal meeting","相遇；邂逅","pertemuan; perjumpaan","It was a pleasant encounter.","noun"],
["gesture","an action that shows a feeling or intention","表示；举动","isyarat; tindakan","Offering a seat was a kind gesture.","noun"]],quiz:[
["Why did Daniel stop?","He recognised an old friend.","He saw someone having difficulty.","He wanted to buy groceries.","He was waiting for a bus.","B"],
["What does “declined” mean?","Accepted happily","Forgot completely","Politely refused","Asked for more","C"],
["What is the main message?","Small acts of kindness can matter.","People should avoid neighbours.","Shopping is always difficult.","Community groups are expensive.","A"]]},
{title:"The Benefits of a Balanced Routine",topic:"Health and habits",passage:"A balanced routine does not have to be complicated. In fact, small and consistent habits are often more sustainable than dramatic changes. For example, taking a short walk after dinner can improve energy levels and provide time to unwind. Getting enough sleep is equally important, as it supports concentration and emotional well-being. It is also useful to set realistic goals rather than trying to change everything at once. When a routine allows room for rest and flexibility, people are more likely to maintain it over time.",words:[
["consistent","happening regularly and in the same way","持续的；始终如一的","konsisten; tetap","Consistent practice improves confidence.","adjective"],
["sustainable","able to continue over a long period","可持续的；能长期维持的","mampan; boleh dikekalkan","Choose a sustainable exercise routine.","adjective"],
["unwind","to relax after being busy or stressed","放松；松弛","berehat; menenangkan diri","I read to unwind before bed.","verb"],
["concentration","the ability to give attention to something","专注力","tumpuan; konsentrasi","Good sleep can improve concentration.","noun"],
["maintain","to keep something at the same level or condition","维持；保持","mengekalkan","It is difficult to maintain a healthy habit.","verb"]],quiz:[
["What kind of habits are described as sustainable?","Small and consistent habits","Sudden and extreme changes","Expensive habits","Habits that take no effort","A"],
["What does “unwind” mean?","Work harder","Relax","Exercise intensely","Make a plan","B"],
["Why should goals be realistic?","To avoid learning anything new","To make routines impossible","To make change more manageable","To finish everything in one day","C"]]},
{title:"Learning from a Setback",topic:"Growth mindset",passage:"Maya was disappointed when she did not pass her driving test. For a moment, she considered giving up. After reflecting on the experience, however, she recognised that nervousness had affected her judgement. Instead of treating the result as a failure, she viewed it as useful feedback. She asked her instructor to identify the areas that needed improvement and practised them carefully. A few weeks later, she felt more confident. The setback had reminded her that progress is rarely a straight line; patience and preparation make a difference.",words:[
["setback","a problem that delays progress","挫折；阻碍","kemunduran; halangan","The delay was a temporary setback.","noun"],
["reflect on","to think carefully about something","反思；认真思考","merenung kembali; memikirkan","Take time to reflect on your experience.","phrase"],
["recognise","to identify or understand something","认识到；意识到","menyedari; mengenali","She recognised the need to practise.","verb"],
["feedback","information about how well something is done","反馈；意见","maklum balas","The teacher gave helpful feedback.","noun"],
["straight line","a direct route without bends or changes","直线；一帆风顺的过程（比喻）","garis lurus","Learning is not always a straight line.","phrase"]],quiz:[
["How did Maya respond to the test result?","She refused to practise again.","She asked for feedback and practised.","She blamed her instructor.","She stopped driving permanently.","B"],
["A “setback” is…","a delay or problem","a celebration","a useful shortcut","a final achievement","A"],
["What does the passage suggest about progress?","It is always immediate.","It never requires effort.","It can include difficulties.","It depends only on luck.","C"]]},
{title:"A More Thoughtful Use of Technology",topic:"Technology",passage:"Technology makes it easier to stay connected, but constant notifications can interrupt our attention. Some people check their phones without even thinking about it. One practical solution is to create periods of focused time. During these periods, notifications can be silenced and the phone placed out of reach. This does not mean rejecting technology altogether. Rather, it means using digital tools intentionally instead of allowing them to control our habits. A few small boundaries can make daily life feel less distracted.",words:[
["constant","happening all the time","持续不断的","berterusan; sentiasa","Constant interruptions make work difficult.","adjective"],
["interrupt","to stop someone or something briefly","打断；中断","mengganggu; mencelah","Please do not interrupt the speaker.","verb"],
["focused","giving full attention to one thing","专注的","fokus; tertumpu","She needs focused time to study.","adjective"],
["intentionally","in a planned or deliberate way","有意地；刻意地","dengan sengaja","He intentionally left his phone at home.","adverb"],
["boundary","a limit that defines what is acceptable","界限；边界","batas; sempadan","Set a boundary for screen time.","noun"]],quiz:[
["What is one suggested solution to interruptions?","Keep every notification on.","Create periods of focused time.","Buy a second phone.","Avoid all technology.","B"],
["What does “altogether” mean here?","Completely","Occasionally","Quietly","Immediately","A"],
["What is the writer's main point?","Technology should be banned.","Phones are always harmful.","Use technology deliberately.","Notifications improve concentration.","C"]]},
{title:"A Weekend in the Countryside",topic:"Travel and nature",passage:"After several demanding weeks at work, the family decided to spend a weekend in the countryside. They rented a small cottage surrounded by rolling hills and walked along a quiet trail. The fresh air and peaceful scenery offered a welcome change from the noise of the city. On the second morning, they visited a local market, where they sampled homemade bread and spoke to the stallholders. The trip was not particularly luxurious, but it gave everyone an opportunity to slow down and reconnect.",words:[
["demanding","needing a lot of effort, time or energy","要求高的；费力的","mencabar; memerlukan banyak usaha","It was a demanding week at work.","adjective"],
["surrounded","having something or someone all around","被……环绕的","dikelilingi","The house is surrounded by trees.","adjective"],
["scenery","the natural features of a place","风景；景色","pemandangan","The mountain scenery was beautiful.","noun"],
["sample","to try a small amount of something","品尝；试用","mencuba; merasa","We sampled several local dishes.","verb"],
["reconnect","to build a connection again","重新联系；重新建立感情","berhubung semula","The holiday helped them reconnect.","verb"]],quiz:[
["Why did the family go away?","They wanted a change after busy weeks.","They had to attend a conference.","They were moving house.","They wanted to buy a car.","A"],
["Who did they speak to at the market?","Tourists","Stallholders","Hotel staff","Bus drivers","B"],
["What does “reconnect” mean?","To lose contact","To travel further","To connect again","To cancel a plan","C"]]},
{title:"Making a Difficult Decision",topic:"Decision-making",passage:"Choosing between two opportunities can be challenging, especially when both have advantages. Before making a decision, it helps to identify what matters most. One option may offer a higher salary, while the other provides more time for family and personal development. It is tempting to focus on what other people consider successful, but their priorities may be different from yours. Gathering reliable information, considering the long-term consequences and allowing yourself time to think can lead to a more confident choice.",words:[
["challenging","difficult in an interesting or demanding way","具有挑战性的","mencabar","The assignment was challenging but rewarding.","adjective"],
["advantage","a condition that makes something better","优势；有利条件","kelebihan","One advantage is the shorter journey.","noun"],
["tempting","attractive or inviting","诱人的；吸引人的","menggoda; menarik","It is tempting to postpone the task.","adjective"],
["priority","something considered more important","优先事项","keutamaan","Family is her top priority.","noun"],
["consequence","a result or effect of an action","后果；结果","akibat; kesan","Consider the consequences before acting.","noun"]],quiz:[
["What should someone identify before deciding?","What matters most to them","What their friends earn","The easiest option only","What looks impressive online","A"],
["What does “tempting” mean?","Difficult to understand","Attractive or inviting","Completely impossible","Already completed","B"],
["What may help someone make a confident choice?","Ignoring information","Rushing immediately","Considering long-term effects","Copying another person's priorities","C"]]}
];
const $=id=>document.getElementById(id);
let current=0, saved=JSON.parse(localStorage.getItem("dej_words")||"[]"), completed=JSON.parse(localStorage.getItem("dej_done")||"[]"), latestScore=Number(localStorage.getItem("dej_score")||0);
function persist(){localStorage.setItem("dej_words",JSON.stringify(saved));localStorage.setItem("dej_done",JSON.stringify(completed));localStorage.setItem("dej_score",String(latestScore));}
function escapeHTML(s){return s.replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));}
function renderLesson(){
 const L=lessons[current]; $("dayLabel").textContent=`DAY ${current+1} OF ${lessons.length} · ${L.topic.toUpperCase()}`;$("lessonTitle").textContent=L.title;$("lessonSelect").value=String(current);
 const map=new Map(L.words.map(w=>[w[0].toLowerCase(),w[0]]));
 const words=L.passage.split(/(\b[\w’'-]+\b)/g);
 $("passage").innerHTML=words.map(t=>{let k=t.toLowerCase().replace(/[’']/g,"'");let found=[...map.keys()].find(x=>x===k);return found?`<span class="word" tabindex="0" role="button" data-word="${escapeHTML(map.get(found))}">${escapeHTML(t)}</span>`:escapeHTML(t)}).join("");
 document.querySelectorAll(".word").forEach(el=>{const fn=()=>showWord(el.dataset.word);el.addEventListener("click",fn);el.addEventListener("keydown",e=>{if(e.key==="Enter"||e.key===" "){e.preventDefault();fn()}})});
 $("wordCount").textContent=L.words.length+" useful words";
 $("vocabList").innerHTML=L.words.map(w=>`<div class="stat"><b>${escapeHTML(w[0])}</b><div class="small">${escapeHTML(w[5])}</div><button class="btn" data-show="${escapeHTML(w[0])}">Meaning & sound</button></div>`).join("");
 document.querySelectorAll("[data-show]").forEach(b=>b.onclick=()=>showWord(b.dataset.show));
 $("wordDetail").classList.add("hidden");renderQuiz();$("quizResult").textContent="";
}
function showWord(word){const w=lessons[current].words.find(x=>x[0]===word);if(!w)return;
 $("wordDetail").classList.remove("hidden");
 $("wordDetail").innerHTML=`<div class="row"><h3>${escapeHTML(w[0])}</h3><button class="btn primary" id="sayWord">🔊 Hear word</button></div><p><b>English:</b> ${escapeHTML(w[1])}</p><p><b>中文：</b>${escapeHTML(w[2])}</p><p><b>Bahasa Melayu:</b> ${escapeHTML(w[3])}</p><p><b>Example:</b> ${escapeHTML(w[4])}</p><div class="actions"><button class="btn" id="saveWord">${saved.some(x=>x.word===w[0])?"Saved ✓":"＋ Save to notebook"}</button></div>`;
 $("sayWord").onclick=()=>speak(w[0]);$("saveWord").onclick=()=>{if(!saved.some(x=>x.word===w[0]))saved.push({word:w[0],meaning:w[1],zh:w[2],ms:w[3],example:w[4],lesson:lessons[current].title});persist();showWord(word);renderNotebook();renderProgress();};
}
function renderQuiz(){const qs=lessons[current].quiz;$("quiz").innerHTML=qs.map((q,i)=>`<div class="q"><b>${i+1}. ${escapeHTML(q[0])}</b>${q.slice(1,5).map((o,j)=>`<label class="option"><input type="radio" name="q${i}" value="${"ABCD"[j]}">${"ABCD"[j]}. ${escapeHTML(o)}</label>`).join("")}<div id="fb${i}" class="small"></div></div>`).join("");}
function checkQuiz(){const qs=lessons[current].quiz;let score=0,answered=0;qs.forEach((q,i)=>{const sel=document.querySelector(`input[name="q${i}"]:checked`);const fb=$("fb"+i);if(!sel){fb.textContent="Choose an answer to complete this question.";fb.className="small";return}answered++;if(sel.value===q[5]){score++;fb.textContent="✓ Well done! That's the best answer.";fb.className="feedback correct"}else{fb.textContent=`Not quite. The correct answer is ${q[5]}. Review the passage and try again.`;fb.className="feedback wrong"}});if(answered===qs.length){latestScore=Math.round(score/qs.length*100);persist();$("quizResult").textContent=`Your score: ${score}/${qs.length} (${latestScore}%). ${score===qs.length?"Excellent work!":"Keep practising — you are making progress."}`;renderProgress()}else $("quizResult").textContent="Please answer all questions to receive your score.";}
function speak(text){if(!("speechSynthesis" in window)){alert("Speech audio is not supported in this browser. Try Chrome or another modern browser.");return}speechSynthesis.cancel();const u=new SpeechSynthesisUtterance(text);u.lang="en-GB";u.rate=.88;const voices=speechSynthesis.getVoices();const british=voices.find(v=>/^en-GB/i.test(v.lang));if(british)u.voice=british;else $("voiceStatus").textContent="No en-GB voice was detected. Your device's default voice may be used; install a British English voice in device text-to-speech settings if available.";speechSynthesis.speak(u);}
function renderNotebook(){const term=$("searchWords").value.toLowerCase();const items=saved.filter(w=>(w.word+" "+w.meaning+" "+w.zh+" "+w.ms).toLowerCase().includes(term));$("savedCount").textContent=saved.length+" words";$("savedWords").innerHTML=items.length?items.map(w=>`<div class="listitem"><div class="row"><b>${escapeHTML(w.word)}</b><button class="btn" data-play="${escapeHTML(w.word)}">🔊</button></div><div>${escapeHTML(w.meaning)}</div><div class="small">中文：${escapeHTML(w.zh)} · Malay: ${escapeHTML(w.ms)}</div><div class="small">${escapeHTML(w.example)}</div><button class="btn" data-remove="${escapeHTML(w.word)}">Remove</button></div>`).join(""):"<p class='muted'>No saved words yet. Tap a word in a lesson and save it here.</p>";document.querySelectorAll("[data-play]").forEach(b=>b.onclick=()=>speak(b.dataset.play));document.querySelectorAll("[data-remove]").forEach(b=>b.onclick=()=>{saved=saved.filter(x=>x.word!==b.dataset.remove);persist();renderNotebook();renderProgress()});}
function renderProgress(){let pct=Math.round(completed.length/lessons.length*100);$("doneCount").textContent=`${completed.length}/${lessons.length}`;$("savedStat").textContent=saved.length;$("quizStat").textContent=latestScore+"%";$("progressLabel").textContent=pct+"%";$("progressBar").style.width=pct+"%";$("savedCount").textContent=saved.length+" words";}
function tab(name){document.querySelectorAll("main section").forEach(s=>s.classList.add("hidden"));$(name).classList.remove("hidden");document.querySelectorAll(".nav button").forEach(b=>b.classList.toggle("active",b.dataset.tab===name));if(name==="notebook")renderNotebook();if(name==="progress")renderProgress();}
document.querySelectorAll(".nav button").forEach(b=>b.onclick=()=>tab(b.dataset.tab));
lessons.forEach((l,i)=>{const o=document.createElement("option");o.value=i;o.textContent=`Day ${i+1}: ${l.title}`;$("lessonSelect").appendChild(o)});
$("lessonSelect").onchange=e=>{current=Number(e.target.value);renderLesson()};
$("playPassage").onclick=()=>speak(lessons[current].passage);$("stopAudio").onclick=()=>{if("speechSynthesis"in window)speechSynthesis.cancel()};
$("checkQuiz").onclick=checkQuiz;$("resetQuiz").onclick=()=>{renderQuiz();$("quizResult").textContent=""};
$("completeLesson").onclick=()=>{if(!completed.includes(current))completed.push(current);persist();renderProgress();$("completeLesson").textContent="Completed ✓";};
$("nextLesson").onclick=()=>{current=(current+1)%lessons.length;renderLesson();$("completeLesson").textContent="Mark lesson complete ✓";window.scrollTo({top:0,behavior:"smooth"})};
$("prevLesson").onclick=()=>{current=(current-1+lessons.length)%lessons.length;renderLesson();$("completeLesson").textContent="Mark lesson complete ✓";window.scrollTo({top:0,behavior:"smooth"})};
$("searchWords").oninput=renderNotebook;
$("exportWords").onclick=()=>{const blob=new Blob([["Word,English meaning,Chinese,Malay,Example"].concat(saved.map(w=>[w.word,w.meaning,w.zh,w.ms,w.example].map(x=>'"'+String(x).replace(/"/g,'""')+'"').join(","))).join("\n")],{type:"text/csv;charset=utf-8"});const a=document.createElement("a");a.href=URL.createObjectURL(blob);a.download="my-english-vocabulary.csv";a.click();URL.revokeObjectURL(a.href)};
$("resetProgress").onclick=()=>{if(confirm("Reset completed lessons, saved words and quiz score on this device?")){saved=[];completed=[];latestScore=0;persist();renderNotebook();renderProgress();}};
if("speechSynthesis"in window)speechSynthesis.onvoiceschanged=()=>{};
renderLesson();renderProgress();
</script>
</body></html>
