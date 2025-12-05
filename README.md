<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Vocabulary Game: English Practice</title>

<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

<style>
/* --- GENERAL STYLING (same as your style) --- */
* { margin: 0; padding: 0; box-sizing: border-box; }

body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: linear-gradient(135deg, #009688 0%, #4CAF50 100%);
    min-height: 100vh;
    padding: 20px;
    color: #2c3e50;
    display: flex;
    justify-content: center;
    align-items: center;
}

.container {
    max-width: 1000px;
    width: 100%;
    background: white;
    border-radius: 20px;
    box-shadow: 0 15px 35px rgba(0,0,0,0.2);
    overflow: hidden;
}

.header {
    background: linear-gradient(135deg, #00796b, #009688);
    color: white;
    padding: 30px;
    text-align: center;
}

.nav-buttons {
    display: flex;
    justify-content: center;
    gap: 10px;
    padding: 20px;
    background: #f8f9fa;
    flex-wrap: wrap;
}

.nav-btn {
    padding: 12px 24px;
    border: none;
    border-radius: 25px;
    cursor: pointer;
    font-size: 16px;
    font-weight: bold;
    transition: all .3s ease;
    background: white;
}
.nav-btn.active {
    background: linear-gradient(135deg, #00796b, #009688);
    color: white;
}

.game-section { display: none; padding: 30px; }
.game-section.active { display: block; }

/* word bank + cards */
.word-bank {
    background: #e0f2f1;
    padding: 20px;
    border-radius: 15px;
    margin-bottom: 25px;
    border: 2px solid #009688;
}

.word-option {
    background: #009688;
    color: white;
    padding: 10px 18px;
    border-radius: 20px;
    font-weight: bold;
}

/* fill blanks */
.fill-blank {
    border: 2px solid #ddd;
    padding: 6px 10px;
    border-radius: 8px;
    min-width: 110px;
}

/* pronunciation blanks */
.fill-blank-pron {
    border-bottom: 2px solid #00796b;
    padding: 4px 2px;
    font-weight: bold;
}

/* feedback */
.feedback {
    margin-top: 10px;
    padding: 12px;
    border-radius: 10px;
    font-weight: bold;
    display: none;
}
.feedback.correct {
    background: #E8F5E9;
    color: #2E7D32;
}
.feedback.incorrect {
    background: #FFEBEE;
    color: #C62828;
}

.check-btn, .reset-btn {
    padding: 12px 24px;
    border-radius: 25px;
    border: none;
    cursor: pointer;
    font-size: 16px;
    margin-top: 10px;
}

.check-btn { background: #009688; color: white; }
.reset-btn { background: #F44336; color: white; }

/* score badge */
.score {
    position: fixed;
    top: 20px;
    right: 20px;
    background: #00796b;
    color: white;
    padding: 12px 20px;
    border-radius: 25px;
    font-weight: bold;
}

/* vocabulary list */
.vocabulary-list .vocabulary-item {
    background: #f8f9fa;
    padding: 20px;
    border-radius: 10px;
    margin-bottom: 18px;
}
</style>
</head>

<body>

<div class="score">Score: <span id="score">0</span>/15</div>

<div class="container">
    <div class="header">
        <h1>Vocabulary Game: English Practice</h1>
        <p>Practice the vocabulary you learned in class!</p>
    </div>

    <div class="nav-buttons">
        <button class="nav-btn active" onclick="showSection('vocabulary')">Vocabulary List</button>
        <button class="nav-btn" onclick="showSection('fill-gaps')">Fill in the Gaps</button>
        <button class="nav-btn" onclick="showSection('matching')">Match Definitions</button>
        <button class="nav-btn" onclick="showSection('pronunciation')">Fill in the Gaps (Pronunciation)</button>
    </div>

    <!-- --------------------------------------- -->
    <!-- VOCABULARY LIST SECTION -->
    <!-- --------------------------------------- -->
    <div id="vocabulary" class="game-section active">
        <h2 style="text-align:center; margin-bottom:20px;">Vocabulary List</h2>

        <div class="vocabulary-list">

            <div class="vocabulary-item">
                <h3>dive (tuffarsi)
                    <button onclick="speakWord('dive')">▶️ Hear</button>
                </h3>
                <p><strong>Italian meaning:</strong> tuffarsi</p>
                <p class="example">I love to dive into the sea.</p>
            </div>

            <div class="vocabulary-item">
                <h3>clean (pulire)
                    <button onclick="speakWord('clean')">▶️ Hear</button>
                </h3>
                <p><strong>Italian meaning:</strong> pulire</p>
                <p class="example">I need to clean my room.</p>
            </div>

            <div class="vocabulary-item">
                <h3>bit (un po')
                    <button onclick="speakWord('bit')">▶️ Hear</button>
                </3>
                <p><strong>Italian meaning:</strong> un po'</p>
                <p class="example">Can you speak a bit slower?</p>
            </div>

            <div class="vocabulary-item">
                <h3>how long ago (quanto tempo fa)
                    <button onclick="speakWord('how long ago')">▶️ Hear</button>
                </h3>
                <p><strong>Italian meaning:</strong> quanto tempo fa</p>
                <p class="example">How long ago did you move here?</p>
            </div>

            <div class="vocabulary-item">
                <h3>both (entrambi)
                    <button onclick="speakWord('both')">▶️ Hear</button>
                </h3>
                <p><strong>Italian meaning:</strong> entrambi</p>
                <p class="example">Both of my friends came to visit.</p>
            </div>

        </div>
    </div>

    <!-- --------------------------------------- -->
    <!-- FILL IN THE GAPS (WRITING) -->
    <!-- --------------------------------------- -->
    <div id="fill-gaps" class="game-section">
        <div class="word-bank">
            <h3>Word Bank</h3>
            <span class="word-option">dive</span>
            <span class="word-option">clean</span>
            <span class="word-option">bit</span>
            <span class="word-option">how long ago</span>
            <span class="word-option">both</span>
        </div>

        <div id="writing-container"></div>
        <button class="check-btn" onclick="checkWriting()">Check Answers</button>
        <button class="reset-btn" onclick="resetWriting()">Reset</button>
    </div>

    <!-- --------------------------------------- -->
    <!-- MATCH DEFINITIONS -->
    <!-- --------------------------------------- -->
    <div id="matching" class="game-section">
        <h2 style="text-align:center;">Match Definitions</h2>

        <div class="matching-container" style="margin-top:20px;">
            <div>
                <h3>Words</h3>
                <div class="match-item" data-word="dive" onclick="selectMatch(this)">dive</div>
                <div class="match-item" data-word="clean" onclick="selectMatch(this)">clean</div>
                <div class="match-item" data-word="bit" onclick="selectMatch(this)">bit</div>
                <div class="match-item" data-word="how long ago" onclick="selectMatch(this)">how long ago</div>
                <div class="match-item" data-word="both" onclick="selectMatch(this)">both</div>
            </div>

            <div>
                <h3>Definitions</h3>
                <div id="definitions-container"></div>
            </div>
        </div>

        <button class="reset-btn" onclick="resetMatching()">Reset</button>
    </div>

    <!-- --------------------------------------- -->
    <!-- PRONUNCIATION FILL IN THE GAPS -->
    <!-- --------------------------------------- -->
    <div id="pronunciation" class="game-section">
        <h2 style="text-align:center;">Fill in the Gaps (Pronunciation)</h2>
        <div id="pron-gaps-container"></div>
    </div>

</div>

<script>
/* ---------------------- SPEECH SYNTHESIS ---------------------- */
function speakWord(word) {
    const u = new SpeechSynthesisUtterance(word);
    u.lang = "en-US";
    speechSynthesis.speak(u);
}

/* ---------------------- WRITING SECTION ---------------------- */
const writingSentences = [
    { text: "I want to <input class='fill-blank' data-answer='dive'> into the water.", answer:"dive" },
    { text: "Please <input class='fill-blank' data-answer='clean'> your room.", answer:"clean" },
    { text: "Can you wait a <input class='fill-blank' data-answer='bit'>?", answer:"bit" },
    { text: "<input class='fill-blank' data-answer='how long ago'> did you visit London?", answer:"how long ago" },
    { text: "<input class='fill-blank' data-answer='both'> my parents are teachers.", answer:"both" }
];

function loadWriting() {
    let container = document.getElementById("writing-container");
    container.innerHTML = "";
    writingSentences.forEach((s,i)=>{
        container.innerHTML += `
            <div class="question">
            <p>${s.text}</p>
            <div class="feedback" id="write-feed-${i}"></div>
            </div>
        `;
    });
}
loadWriting();

function checkWriting() {
    let correct = 0;
    writingSentences.forEach((s,i)=>{
        let blank = document.querySelectorAll(".fill-blank")[i];
        let val = blank.value.toLowerCase().trim();
        let feed = document.getElementById(`write-feed-${i}`);
        if(val === s.answer) {
            feed.innerHTML = "✔️ Correct!";
            feed.className = "feedback correct";
            feed.style.display = "block";
            correct++;
        } else {
            feed.innerHTML = "❌ Incorrect. Correct: " + s.answer;
            feed.className = "feedback incorrect";
            feed.style.display = "block";
        }
    });
    writingCorrect = correct;
    updateScore();
}

function resetWriting() {
    document.querySelectorAll(".fill-blank").forEach(i=>i.value="");
    document.querySelectorAll("#fill-gaps .feedback").forEach(f=>f.style.display="none");
    writingCorrect = 0;
    updateScore();
}

/* ---------------------- MATCHING SECTION ---------------------- */

const definitions = [
    { word:"dive", text:"to jump into water" },
    { word:"clean", text:"to remove dirt" },
    { word:"bit", text:"a small amount" },
    { word:"how long ago", text:"asks how much time has passed" },
    { word:"both", text:"refers to two things together" }
];

function loadDefinitions() {
    let cont = document.getElementById("definitions-container");
    cont.innerHTML = "";
    shuffle([...definitions]).forEach(d=>{
        cont.innerHTML += `<div class="match-item" data-meaning="${d.word}" onclick="selectMatch(this)">${d.text}</div>`;
    });
}
loadDefinitions();

let selectedWord = null;
let selectedDef = null;
let matched = [];

function selectMatch(el) {
    if(el.dataset.word){
        selectedWord = el;
        el.style.background = "#B2DFDB";
    } else {
        selectedDef = el;
        el.style.background = "#B2DFDB";
    }
    if(selectedWord && selectedDef){
        if(selectedWord.dataset.word === selectedDef.dataset.meaning){
            selectedWord.style.background = "#4CAF50";
            selectedWord.style.color = "white";
            selectedDef.style.background = "#4CAF50";
            selectedDef.style.color = "white";
            matched.push(selectedWord.dataset.word);
        } else {
            selectedWord.style.background = "#FFCDD2";
            selectedDef.style.background = "#FFCDD2";
        }
        selectedWord = null;
        selectedDef = null;
        matchingCorrect = matched.length;
        updateScore();
    }
}

function resetMatching() {
    matched = [];
    matchingCorrect = 0;
    updateScore();
    loadDefinitions();
    document.querySelectorAll("[data-word]").forEach(i=>{ i.style = ""; });
    document.querySelectorAll("[data-meaning]").forEach(i=>{ i.style = ""; });
}

/* ---------------------- PRONUNCIATION SECTION ---------------------- */

const pronSentences = [
    { before:"I want to ___ into the sea.", answer:"dive" },
    { before:"Can you ___ your desk?", answer:"clean" },
    { before:"Wait a ___, please.", answer:"bit" },
    { before:"___ did you see him?", answer:"how long ago" },
    { before:"___ of them arrived early.", answer:"both" }
];

let pronunciationRecognition = new webkitSpeechRecognition();
pronunciationRecognition.lang = "en-US";
pronunciationRecognition.interimResults = false;

function loadPronunciation() {
    let shuffled = shuffle([...pronSentences]);
    window.activePron = shuffled;

    let cont = document.getElementById("pron-gaps-container");
    cont.innerHTML = "";

    shuffled.forEach((s,i)=>{
        cont.innerHTML += `
        <div class="question">
            <p>${s.before.replace("___", `<span id="pron-${i}" class="fill-blank-pron">______</span>`)}
                <button onclick="recordPron(${i})"><i class="fas fa-microphone"></i> Speak</button>
            </p>
            <div class="feedback" id="pron-feed-${i}"></div>
        </div>`;
    });
}
loadPronunciation();

function recordPron(i) {
    pronunciationRecognition.start();
    pronunciationRecognition.onresult = function(e) {
        let spoken = e.results[0][0].transcript.toLowerCase().trim();
        let expected = activePron[i].answer.toLowerCase();

        let feed = document.getElementById(`pron-feed-${i}`);
        let blank = document.getElementById(`pron-${i}`);

        if(spoken === expected){
            feed.innerHTML = "✔️ Correct!";
            feed.className = "feedback correct";
            feed.style.display = "block";
            blank.innerHTML = expected;
            blank.style.color = "green";
            pronCorrect[i] = true;
        } else {
            feed.innerHTML = `❌ Said: "${spoken}"`;
            feed.className = "feedback incorrect";
            feed.style.display = "block";
        }

        pronunciationCorrect = pronCorrect.filter(x=>x).length;
        updateScore();
    };
}

let pronCorrect = [false,false,false,false,false];

/* ---------------------- HELPERS ---------------------- */
function shuffle(a){
    for(let i=a.length-1; i>0; i--){
        let j = Math.floor(Math.random()*(i+1));
        [a[i],a[j]]=[a[j],a[i]];
    }
    return a;
}

/* ---------------------- SCORE ---------------------- */
let writingCorrect = 0;
let matchingCorrect = 0;
let pronunciationCorrect = 0;

function updateScore(){
    let total = writingCorrect + matchingCorrect + pronunciationCorrect;
    document.getElementById("score").innerText = total;
}

/* ---------------------- NAVIGATION ---------------------- */
function showSection(id){
    document.querySelectorAll(".game-section").forEach(sec=>sec.classList.remove("active"));
    document.getElementById(id).classList.add("active");
    
    document.querySelectorAll(".nav-btn").forEach(btn=>btn.classList.remove("active"));
    event.target.classList.add("active");

    if(id === "pronunciation"){
        pronCorrect = [false,false,false,false,false];
        loadPronunciation();
    }
}
</script>
</body>
</html>
