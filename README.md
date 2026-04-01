<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Lesson 1 — Prose vs. Poetry Sort</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: 'Segoe UI', Arial, sans-serif; background: #1E1B4B; min-height: 100vh; color: #fff; }

  header { background: #3730A3; padding: 18px 24px; display: flex; align-items: center; justify-content: space-between; box-shadow: 0 3px 12px #00000055; }
  header h1 { font-size: 1.3rem; font-weight: 800; letter-spacing: 0.5px; }
  header .badge { background: #D97706; color: #fff; font-size: 0.85rem; font-weight: 700; padding: 5px 14px; border-radius: 20px; }

  .score-bar { display: flex; justify-content: center; gap: 32px; padding: 14px; background: #2d2a6e; font-size: 0.95rem; font-weight: 600; }
  .score-bar span { color: #C7D2FE; } .score-bar b { color: #FFD700; font-size: 1.1rem; }

  .game-area { max-width: 960px; margin: 0 auto; padding: 24px 16px; }

  .instruction { text-align: center; background: #3730A3; border-radius: 12px; padding: 14px 20px; margin-bottom: 24px; font-size: 1rem; color: #C7D2FE; }
  .instruction b { color: #FFD700; }

  .zones { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; margin-bottom: 28px; }
  .drop-zone { border: 3px dashed #6366F1; border-radius: 14px; min-height: 160px; padding: 14px; transition: all 0.2s; }
  .drop-zone.prose-zone { border-color: #3730A3; background: #1a1860; }
  .drop-zone.poetry-zone { border-color: #D97706; background: #2a1800; }
  .drop-zone.hover { transform: scale(1.02); box-shadow: 0 0 0 3px #FFD70088; }
  .drop-zone h3 { text-align: center; font-size: 1rem; font-weight: 800; padding: 8px 0 12px; letter-spacing: 1px; }
  .prose-zone h3 { color: #A5B4FC; } .poetry-zone h3 { color: #FCD34D; }
  .dropped-cards { display: flex; flex-wrap: wrap; gap: 8px; min-height: 60px; }

  .cards-pool { display: flex; flex-wrap: wrap; gap: 12px; justify-content: center; margin-bottom: 24px; }
  .card { background: #312e81; border: 2px solid #6366F1; border-radius: 10px; padding: 12px 16px; cursor: grab; user-select: none; font-size: 0.88rem; max-width: 200px; text-align: center; transition: all 0.2s; color: #E0E7FF; line-height: 1.45; }
  .card:hover { background: #4338ca; transform: translateY(-3px) scale(1.03); border-color: #FFD700; box-shadow: 0 6px 18px #00000066; }
  .card.dragging { opacity: 0.4; }
  .card.dropped-prose { background: #1e3a8a; border-color: #93C5FD; color: #BFDBFE; cursor: default; font-size: 0.82rem; padding: 8px 12px; max-width: 160px; }
  .card.dropped-poetry { background: #78350f; border-color: #FCD34D; color: #FEF3C7; cursor: default; font-size: 0.82rem; padding: 8px 12px; max-width: 160px; }
  .card.correct { border-color: #22c55e !important; background: #14532d !important; }
  .card.wrong { border-color: #ef4444 !important; background: #450a0a !important; }

  .btn { padding: 12px 28px; border-radius: 10px; border: none; font-size: 1rem; font-weight: 700; cursor: pointer; transition: all 0.2s; }
  .btn-check { background: #D97706; color: #fff; } .btn-check:hover { background: #B45309; }
  .btn-reset { background: #4B5563; color: #fff; } .btn-reset:hover { background: #374151; }
  .btn-row { display: flex; gap: 14px; justify-content: center; margin-bottom: 22px; }

  .feedback { text-align: center; padding: 16px 20px; border-radius: 12px; font-size: 1rem; font-weight: 600; display: none; margin-bottom: 16px; }
  .feedback.show { display: block; }
  .feedback.success { background: #14532d; color: #86efac; border: 2px solid #22c55e; }
  .feedback.partial { background: #78350f; color: #fde68a; border: 2px solid #f59e0b; }

  .stanza-section { background: #252260; border-radius: 14px; padding: 22px; margin-top: 10px; }
  .stanza-section h2 { font-size: 1.1rem; color: #FCD34D; margin-bottom: 14px; font-weight: 800; }
  .stanza-q { margin-bottom: 18px; }
  .stanza-q p { font-size: 0.95rem; color: #C7D2FE; margin-bottom: 8px; }
  .stanza-q .poem-line { background: #1E1B4B; border-left: 4px solid #D97706; padding: 10px 14px; border-radius: 0 8px 8px 0; font-style: italic; font-size: 0.9rem; color: #E0E7FF; margin-bottom: 8px; line-height: 1.7; }
  .stanza-q select { background: #312e81; color: #fff; border: 2px solid #6366F1; border-radius: 8px; padding: 8px 12px; font-size: 0.9rem; width: 100%; }
  .stanza-q input { background: #312e81; color: #fff; border: 2px solid #6366F1; border-radius: 8px; padding: 8px 12px; font-size: 0.9rem; width: 100%; }

  .final-score { background: linear-gradient(135deg, #3730A3, #D97706); border-radius: 16px; padding: 28px; text-align: center; display: none; margin-top: 20px; }
  .final-score.show { display: block; }
  .final-score h2 { font-size: 2rem; margin-bottom: 8px; }
  .final-score p { color: #E0E7FF; font-size: 1rem; }
</style>
</head>
<body>
<header>
  <h1>🏷️ Lesson 1 — Prose vs. Poetry Sort</h1>
  <span class="badge">Grade 5 ELA · Poetry Module</span>
</header>
<div class="score-bar">
  <span>Sort Score: <b id="sortScore">0</b>/10</span>
  <span>Quiz Score: <b id="quizScore">0</b>/6</span>
  <span>Total: <b id="totalScore">0</b>/16</span>
</div>

<div class="game-area">
  <div class="instruction">
    <b>Part 1:</b> Drag each card into the correct bucket — <b style="color:#A5B4FC">📖 PROSE</b> or <b style="color:#FCD34D">✍️ POETRY</b>. Then check your answers!
  </div>

  <div class="cards-pool" id="cardsPool"></div>

  <div class="zones">
    <div class="drop-zone prose-zone" id="proseZone">
      <h3>📖 PROSE</h3>
      <div class="dropped-cards" id="proseCards"></div>
    </div>
    <div class="drop-zone poetry-zone" id="poetryZone">
      <h3>✍️ POETRY</h3>
      <div class="dropped-cards" id="poetryCards"></div>
    </div>
  </div>

  <div class="btn-row">
    <button class="btn btn-check" onclick="checkSort()">✅ Check Sort</button>
    <button class="btn btn-reset" onclick="resetSort()">🔄 Reset</button>
  </div>
  <div class="feedback" id="sortFeedback"></div>

  <!-- Part 2: Stanza questions -->
  <div class="stanza-section">
    <h2>📜 Part 2 — Narrative Poetry: Stanza Analysis</h2>
    <p style="color:#C7D2FE; margin-bottom:16px; font-size:0.92rem;">Read the poem stanzas, then answer the questions below.</p>

    <div class="stanza-q">
      <div class="poem-line">
        "Old Miguel rose before the dawn,<br>
        His boots still wet from yesterday.<br>
        He hauled his nets out, one by one,<br>
        And watched the silver fishes play."
      </div>
      <p>1. This stanza is written in <b>lines and stanzas</b> — this tells us it is:</p>
      <select id="q1">
        <option value="">— choose —</option>
        <option value="prose">Prose</option>
        <option value="poetry">Poetry</option>
        <option value="nonfiction">Nonfiction</option>
      </select>
    </div>

    <div class="stanza-q">
      <div class="poem-line">
        "A storm cloud gathered, dark and wide,<br>
        The waves began to pound and roar."
      </div>
      <p>2. What STORY ELEMENT does this stanza introduce?</p>
      <select id="q2">
        <option value="">— choose —</option>
        <option value="setting">Setting — introduces the location</option>
        <option value="conflict">Conflict / Problem — danger appears</option>
        <option value="resolution">Resolution — the problem is solved</option>
      </select>
    </div>

    <div class="stanza-q">
      <p>3. A group of lines in a poem (like a paragraph in prose) is called a:</p>
      <select id="q3">
        <option value="">— choose —</option>
        <option value="stanza">Stanza</option>
        <option value="verse">Verse foot</option>
        <option value="chapter">Chapter</option>
      </select>
    </div>

    <div class="stanza-q">
      <div class="poem-line">
        "By noon the sky had softened blue,<br>
        The sun came out, the sea was still.<br>
        Old Miguel smiled and set his course,<br>
        His nets were full — his heart, more full."
      </div>
      <p>4. This final stanza provides the story's:</p>
      <select id="q4">
        <option value="">— choose —</option>
        <option value="conflict">Rising conflict</option>
        <option value="climax">Climax</option>
        <option value="resolution">Resolution — the problem is solved and Miguel is happy</option>
      </select>
    </div>

    <div class="stanza-q">
      <p>5. In a narrative poem, how is each stanza LIKE a paragraph in prose?</p>
      <select id="q5">
        <option value="">— choose —</option>
        <option value="wrong1">They both have exactly 4 sentences</option>
        <option value="correct">Each stanza moves the story forward, just like a paragraph does</option>
        <option value="wrong2">Both use quotation marks for dialogue</option>
      </select>
    </div>

    <div class="stanza-q">
      <p>6. Which is a feature of PROSE but NOT poetry?</p>
      <select id="q6">
        <option value="">— choose —</option>
        <option value="wrong1">Written in lines</option>
        <option value="correct">Written in sentences and paragraphs</option>
        <option value="wrong2">Uses rhythm and rhyme</option>
      </select>
    </div>

    <div class="btn-row" style="margin-top:18px;">
      <button class="btn btn-check" onclick="checkQuiz()">✅ Check Quiz</button>
    </div>
    <div class="feedback" id="quizFeedback"></div>
  </div>

  <div class="final-score" id="finalScore">
    <h2 id="finalEmoji">🌟</h2>
    <h2 id="finalText"></h2>
    <p id="finalSub"></p>
  </div>
</div>

<script>
const cards = [
  { text: "Written in sentences and paragraphs", type: "prose" },
  { text: "Uses stanzas and line breaks", type: "poetry" },
  { text: "Follows standard grammar rules", type: "prose" },
  { text: "Rhythm and rhyme shape the words", type: "poetry" },
  { text: "Example: Charlotte's Web", type: "prose" },
  { text: "A narrator tells the story in continuous text", type: "prose" },
  { text: "Lines are chosen for sound and feeling", type: "poetry" },
  { text: "Example: 'Paul Revere's Ride'", type: "poetry" },
  { text: "Organized into chapters and paragraphs", type: "prose" },
  { text: "May use rhyme, repetition, and rhythm", type: "poetry" },
];

let shuffled = [...cards].sort(() => Math.random() - 0.5);
let sortChecked = false;

function renderCards() {
  const pool = document.getElementById('cardsPool');
  pool.innerHTML = '';
  shuffled.forEach((card, i) => {
    const el = document.createElement('div');
    el.className = 'card';
    el.textContent = card.text;
    el.draggable = true;
    el.dataset.index = i;
    el.addEventListener('dragstart', e => { e.dataTransfer.setData('text/plain', i); el.classList.add('dragging'); });
    el.addEventListener('dragend', () => el.classList.remove('dragging'));
    pool.appendChild(el);
  });
}

['proseZone','poetryZone'].forEach(zoneId => {
  const zone = document.getElementById(zoneId);
  zone.addEventListener('dragover', e => { e.preventDefault(); zone.classList.add('hover'); });
  zone.addEventListener('dragleave', () => zone.classList.remove('hover'));
  zone.addEventListener('drop', e => {
    e.preventDefault();
    zone.classList.remove('hover');
    const idx = e.dataTransfer.getData('text/plain');
    const card = shuffled[idx];
    const container = zone.id === 'proseZone' ? document.getElementById('proseCards') : document.getElementById('poetryCards');
    const el = document.querySelector(`[data-index="${idx}"]`);
    if (!el || el.parentElement !== document.getElementById('cardsPool')) return;
    const newEl = el.cloneNode(true);
    newEl.className = `card ${zone.id === 'proseZone' ? 'dropped-prose' : 'dropped-poetry'}`;
    newEl.draggable = false;
    newEl.dataset.type = zone.id === 'proseZone' ? 'prose' : 'poetry';
    newEl.addEventListener('click', () => { newEl.remove(); el.style.display=''; });
    container.appendChild(newEl);
    el.style.display = 'none';
  });
});

function checkSort() {
  if (sortChecked) return;
  let correct = 0;
  ['proseCards','poetryCards'].forEach(id => {
    const zone = id === 'proseCards' ? 'prose' : 'poetry';
    document.querySelectorAll(`#${id} .card`).forEach(el => {
      const idx = el.dataset.index || [...document.querySelectorAll(`#${id} .card`)].indexOf(el);
      const text = el.textContent;
      const original = shuffled.find(c => c.text === text);
      if (original && original.type === zone) { el.classList.add('correct'); correct++; }
      else { el.classList.add('wrong'); }
    });
  });
  sortChecked = true;
  document.getElementById('sortScore').textContent = correct;
  updateTotal();
  const fb = document.getElementById('sortFeedback');
  fb.className = `feedback show ${correct >= 8 ? 'success' : 'partial'}`;
  fb.textContent = correct === 10 ? `🎉 Perfect! All 10 sorted correctly!` : correct >= 7 ? `⭐ Great job! ${correct}/10 correct. Review the ones marked red.` : `Keep going! ${correct}/10 correct — try again after reviewing your notes.`;
}

function resetSort() {
  sortChecked = false;
  document.getElementById('proseCards').innerHTML = '';
  document.getElementById('poetryCards').innerHTML = '';
  document.getElementById('sortFeedback').className = 'feedback';
  document.getElementById('sortScore').textContent = '0';
  shuffled.forEach((_, i) => { const el = document.querySelector(`[data-index="${i}"]`); if(el) el.style.display=''; });
}

const answers = { q1:'poetry', q2:'conflict', q3:'stanza', q4:'resolution', q5:'correct', q6:'correct' };
function checkQuiz() {
  let correct = 0;
  Object.keys(answers).forEach(id => {
    const sel = document.getElementById(id);
    if (sel.value === answers[id]) { sel.style.border='2px solid #22c55e'; correct++; }
    else { sel.style.border='2px solid #ef4444'; }
  });
  document.getElementById('quizScore').textContent = correct;
  updateTotal();
  const fb = document.getElementById('quizFeedback');
  fb.className = `feedback show ${correct >= 5 ? 'success' : 'partial'}`;
  fb.textContent = correct === 6 ? '🌟 All 6 quiz questions correct!' : `${correct}/6 correct — red outlines show which to review.`;
  showFinal();
}

function updateTotal() {
  const s = parseInt(document.getElementById('sortScore').textContent)||0;
  const q = parseInt(document.getElementById('quizScore').textContent)||0;
  document.getElementById('totalScore').textContent = s + q;
}

function showFinal() {
  const total = parseInt(document.getElementById('totalScore').textContent)||0;
  const el = document.getElementById('finalScore');
  el.className = 'final-score show';
  document.getElementById('finalEmoji').textContent = total >= 14 ? '🏆' : total >= 10 ? '⭐' : '📚';
  document.getElementById('finalText').textContent = `${total}/16 — ${total >= 14 ? 'Outstanding!' : total >= 10 ? 'Great Work!' : 'Keep Practicing!'}`;
  document.getElementById('finalSub').textContent = 'You sorted prose vs. poetry AND analyzed narrative poem stanzas!';
}

renderCards();
</script>
</body>
</html>
