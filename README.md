
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#fff0f5">

<title>The Shabeer Chronicles 🐼</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&family=Pacifico&display=swap" rel="stylesheet">

<style>
:root {
  --pink: #f5b8ce;
  --rose: #d879a0;
  --dark: #65465a;
  --cream: #fffaf3;
  --light: #fff0f5;
  --soft: #fce0e9;
}

* {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  font-family: 'Nunito', sans-serif;
  background: linear-gradient(135deg,#fff5f8,#ffe8f0,#fff9ef);
  color: var(--dark);
  overflow-x: hidden;
}

button {
  font: inherit;
}

/* NAVIGATION */

nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 7%;
  background: rgba(255,255,255,.75);
  position: sticky;
  top: 0;
  z-index: 5;
  backdrop-filter: blur(12px);
  border-bottom: 1px solid #f8dce7;
}

.logo {
  font-family: Pacifico,cursive;
  font-size: 19px;
  color: var(--rose);
}

.music-button {
  border: 1px solid #f3c2d4;
  background: white;
  border-radius: 30px;
  color: var(--rose);
  padding: 9px 15px;
  cursor: pointer;
  font-weight: 900;
}

/* HERO */

.hero {
  text-align: center;
  padding: 65px 18px 45px;
  position: relative;
}

.hero h1 {
  font-family: Pacifico,cursive;
  font-size: clamp(32px,6vw,57px);
  color: var(--rose);
  margin: 10px 0;
}

.hero p {
  max-width: 570px;
  margin: 15px auto;
  line-height: 1.9;
  color: #96758a;
}

.hero-panda {
  font-size: 105px;
  display: inline-block;
  animation: float 2.5s ease-in-out infinite;
  filter: drop-shadow(0 8px 8px #e6a9c2);
}

@keyframes float {
  0%,100% { transform: translateY(0); }
  50% { transform: translateY(-16px); }
}

.tag {
  display: inline-block;
  background: white;
  color: #c76f96;
  border-radius: 30px;
  padding: 10px 20px;
  margin-top: 10px;
  font-size: 13px;
  font-weight: 900;
  box-shadow: 0 5px 15px #e9c6d3;
}

/* INTRODUCTION */

.intro {
  max-width: 750px;
  margin: 10px auto 35px;
  padding: 25px;
  width: 90%;
  background: rgba(255,255,255,.75);
  border: 1px solid #f4d4df;
  border-radius: 25px;
  text-align: center;
  line-height: 1.8;
}

.intro h2 {
  color: var(--rose);
  font-family: Pacifico,cursive;
}

/* LETTER CARDS */

.section-heading {
  text-align: center;
  font-family: Pacifico,cursive;
  color: var(--rose);
  font-size: clamp(23px,4vw,32px);
  margin: 45px 10px 25px;
}

.letters {
  max-width: 1050px;
  margin: auto;
  padding: 15px 20px 60px;
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(220px,1fr));
  gap: 20px;
}

.letter-card {
  background: rgba(255,255,255,.9);
  border: 2px solid #f7d7e3;
  border-radius: 25px;
  text-align: center;
  padding: 26px 15px;
  cursor: pointer;
  box-shadow: 0 8px 20px rgba(180,110,140,.08);
  transition: transform .25s, box-shadow .25s;
  -webkit-tap-highlight-color: transparent;
}

.letter-card:hover {
  transform: translateY(-8px) rotate(-1deg);
  box-shadow: 0 15px 30px #ebc4d4;
}

.letter-card:active {
  transform: scale(.96);
}

.card-icon {
  font-size: 49px;
  margin-bottom: 8px;
}

.letter-card h3 {
  color: #bf6e91;
  margin: 7px 0;
  font-size: 19px;
}

.letter-card p {
  color: #9b8292;
  font-size: 13px;
}

.open-hint {
  color: #ce7c9f;
  font-weight: 900;
  font-size: 13px;
  margin-top: 15px;
}

/* DELIVERY MODAL */

.delivery {
  display: none;
  position: fixed;
  inset: 0;
  z-index: 20;
  background: rgba(67,39,57,.62);
  justify-content: center;
  align-items: center;
  padding: 15px;
  overflow-y: auto;
}

.delivery.active {
  display: flex;
}

.delivery-box {
  position: relative;
  width: min(480px,100%);
  max-height: 94vh;
  overflow-y: auto;
  background: var(--cream);
  border: 3px solid #f4d1de;
  border-radius: 30px;
  padding: 22px;
  text-align: center;
  box-shadow: 0 20px 60px rgba(0,0,0,.2);
  animation: pop .4s ease;
}

@keyframes pop {
  from { opacity: 0; transform: scale(.8); }
  to { opacity: 1; transform: scale(1); }
}

.close-x {
  position: absolute;
  top: 10px;
  right: 13px;
  border: none;
  background: #fbe3ec;
  color: #b66c8d;
  border-radius: 50%;
  width: 35px;
  height: 35px;
  cursor: pointer;
  font-weight: 900;
  font-size: 18px;
}

.delivery-stage {
  height: 155px;
  background: linear-gradient(180deg,#fff0f5,#fff9f0);
  border-radius: 20px;
  position: relative;
  overflow: hidden;
  margin: 20px 0 10px;
  display: flex;
  align-items: center;
}

.ground {
  position: absolute;
  bottom: 17px;
  width: 100%;
  border-bottom: 3px dashed #edc4d4;
}

.panda-walker {
  position: absolute;
  bottom: 19px;
  left: -100px;
  font-size: 65px;
  z-index: 2;
  white-space: nowrap;
  transform: scaleX(1);
}

.panda-walker.walking {
  animation: walkAcross 2.6s ease-in-out forwards;
}

@keyframes walkAcross {
  0% { left: -95px; transform: scaleX(1) rotate(-4deg); }
  25% { transform: scaleX(1) rotate(4deg); }
  50% { transform: scaleX(1) rotate(-4deg); }
  75% { transform: scaleX(1) rotate(4deg); }
  100% { left: calc(100% - 82px); transform: scaleX(1); }
}

.panda-envelope {
  display: inline-block;
  font-size: 24px;
  position: absolute;
  top: -5px;
  right: -9px;
  animation: bounce 0.35s infinite alternate;
}

@keyframes bounce {
  to { transform: translateY(-5px) rotate(8deg); }
}

.status {
  color: #c27698;
  font-weight: 900;
  margin: 12px 0;
}

.letter-content {
  display: none;
  text-align: left;
  background: white;
  border: 2px dashed #eab7cb;
  border-radius: 20px;
  padding: 23px;
  margin-top: 17px;
  line-height: 1.85;
  white-space: pre-line;
  max-height: 42vh;
  overflow-y: auto;
}

.letter-content.show {
  display: block;
  animation: pop .5s ease;
}

.letter-content h2 {
  font-family: Pacifico,cursive;
  color: #c77396;
  font-size: 23px;
  text-align: center;
  margin-top: 0;
}

.letter-signature {
  text-align: center;
  color: #c8799c;
  font-weight: 900;
  margin-top: 20px;
}

.actions {
  margin: 15px 0 5px;
}

.btn {
  border: none;
  background: #df91b1;
  color: white;
  border-radius: 30px;
  padding: 12px 20px;
  font-weight: 900;
  margin: 5px;
  cursor: pointer;
}

.btn:hover {
  background: #c76f96;
}

.btn.secondary {
  background: #8d7387;
}

.hidden {
  display: none !important;
}

/* CERTIFICATE */

.certificate {
  background: linear-gradient(135deg,#fff0f5,#fffaf0);
  border: 3px double #d98cac;
  padding: 20px;
  border-radius: 16px;
  text-align: center;
}

.certificate h2 {
  font-family: Pacifico,cursive;
  color: #c76f96;
}

/* FLOATING DECORATIONS */

.floating {
  position: fixed;
  pointer-events: none;
  z-index: 1;
  opacity: .45;
  animation: drift 9s linear forwards;
}

@keyframes drift {
  from { transform: translateY(105vh) rotate(0deg); }
  to { transform: translateY(-10vh) rotate(360deg); }
}

/* FOOTER */

footer {
  background: #f8dce7;
  text-align: center;
  padding: 35px 15px;
  color: #946d81;
  line-height: 1.9;
}

.footer-panda {
  font-size: 40px;
}

/* MOBILE */

@media(max-width:600px) {
  nav { padding: 12px 4%; }
  .logo { font-size: 16px; }
  .hero { padding-top: 45px; }
  .letters { grid-template-columns: repeat(2,minmax(0,1fr)); gap: 12px; padding: 10px 12px 45px; }
  .letter-card { padding: 20px 8px; }
  .card-icon { font-size: 39px; }
  .letter-card h3 { font-size: 16px; }
  .letter-card p { font-size: 11px; }
  .delivery-box { padding: 18px 13px; }
}

@media(prefers-reduced-motion:reduce) {
  *, *::before, *::after {
    animation-duration: .01ms !important;
    animation-iteration-count: 1 !important;
    scroll-behavior: auto !important;
  }
}
</style>
</head>

<body>

<nav>
  <div class="logo">🐼 Shabeer Chronicles</div>
  <button class="music-button" id="musicButton">
    🎵 Music: OFF
  </button>
</nav>

<!-- HERO -->

<section class="hero">

  <div class="hero-panda">🐼</div>

  <h1>Hey Shabeer! 💗</h1>

  <p>
    Welcome to your very own private panda post office.
    A place where scientific achievements are questioned,
    sleeping records are celebrated,
    and friendship is delivered with love.
  </p>

  <div class="tag">
    💌 SPECIAL DELIVERY SERVICE FOR ONE HUMAN ONLY
  </div>

</section>

<!-- INTRODUCTION -->

<section class="intro">

  <h2>Dear Mr. Shabeer,</h2>

  <p>
    Your personal panda courier has arrived from
    the International Department of Friendship.

    We have prepared some extremely important letters
    concerning your life, achievements and
    questionable sleeping habits.

    Please open them one by one.
    The panda has already started walking.
  </p>

  <div style="font-size:35px">🐼 💌 🌸</div>

</section>

<h2 class="section-heading">
  Your Letters Are Waiting ✉️
</h2>

<div class="letters" id="letterGrid"></div>

<!-- DELIVERY WINDOW -->

<div class="delivery" id="delivery">

  <div class="delivery-box">

    <button class="close-x" id="closeX" aria-label="Close">×</button>

    <h3 style="color:#c27698;font-family:Pacifico,cursive">
      Panda Post Office 🐼
    </h3>

    <div class="delivery-stage">

      <div class="ground"></div>

      <div class="panda-walker" id="pandaWalker">
        🐼
        <span class="panda-envelope">💌</span>
      </div>

    </div>

    <div class="status" id="status">
      Your panda courier is preparing...
    </div>

    <div class="letter-content" id="letterContent">

      <h2 id="letterTitle"></h2>

      <div id="letterText"></div>

      <div class="letter-signature">
        With love and panda hugs,<br>
        🐼 Your Personal Panda Courier
      </div>

    </div>

    <div class="actions hidden" id="actions">

      <button class="btn" id="replayButton">
        🐼 Deliver again
      </button>

      <button class="btn secondary" id="backButton">
        Return to letters
      </button>

    </div>

  </div>

</div>

<!-- FOOTER -->

<footer>

  <div class="footer-panda">🐼💗🐼</div>

  <strong>The Shabeer Chronicles</strong>

  <br>

  An exclusive friendship project.

  <br>

  Made with kindness, affection and unlimited teasing.

  <br>

  <small>© The Panda Post Office · Established for Shabeer</small>

</footer>

<script>

/* ===================================
   PERSONALIZED LETTERS
=================================== */

const letters = [

{
 icon:"🔬",
 title:"The PhD Scientist",
 subtitle:"Research is loading...",
 heading:"Dear Dr. Almost-There! 😂",
 message:`Dear Shabeer,

We need to discuss something extremely serious.

You are doing a PhD in sensors.

You spend your days studying sensors,
analysing materials, conducting experiments
and investigating scientific mysteries.

But I have one question.

Has anyone successfully developed a sensor
that detects when Shabeer is about to sleep?

Because that would be a groundbreaking invention.

Imagine your next research paper:

"Detection and Characterisation of a
Highly Sleepy PhD Scholar."

Applications:
1. Laboratory monitoring.
2. Academic research.
3. Detecting when the researcher disappears
   during working hours.

Anyway, future Dr. Shabeer,
may your experiments always work,
your instruments never malfunction,
and your supervisor always be happy.

Keep going, scientist!

🐼`
},

{
 icon:"😴",
 title:"The Sleeping Legend",
 subtitle:"World record contender",
 heading:"Dear Professional Sleeper! 💤",
 message:`Dear Shabeer,

Some people sleep because they are tired.

Some people sleep because it is night.

But YOU?

You have elevated sleeping
to an extraordinary lifestyle.

Your bed deserves an award.
Your pillow deserves a medal.
Your blanket deserves a lifetime achievement award.

Even your alarm clock must be exhausted.

I suspect that if sleeping were an Olympic sport,
you would represent Kerala
and bring home multiple gold medals.

A little advice:

Please wake up occasionally.
The world is beautiful.
Your plants need you.
Your football needs you.

And your friends are waiting for a reply!

Lots of sleepy panda hugs.

🐼`
},

{
 icon:"⚽",
 title:"Football Superstar",
 subtitle:"The unofficial champion",
 heading:"Dear Football Addict! ⚽",
 message:`Dear Shabeer,

Breaking news!

A football has been spotted
waiting patiently for you.

Apparently, it misses you.

We have a very important question.

If football and sleeping happen at the same time,
which one wins?

Please conduct this experiment
and submit your findings.

We are expecting a detailed research report.

But seriously,
keep playing, keep enjoying,
and keep scoring those goals.

May your passes be accurate,
your goals be spectacular,
and your favourite team always win.

Unless they lose.

Then we blame the referee.

Your panda football fan!

🐼`
},

{
 icon:"🌱",
 title:"The Plant Daddy",
 subtitle:"Gardening department",
 heading:"Dear Mr. Gardener! 🌿",
 message:`Dear Shabeer,

We have received reports that
you are secretly running a botanical kingdom.

You water your plants,
take care of them,
and help them grow.

That's actually adorable.

But we have one small concern.

Do your plants know that their owner
is a professional sleeper?

Imagine your plants waiting for water
while you are enjoying
your 14th consecutive dream.

One day they might organise a protest.

"JUSTICE FOR THE THIRSTY PLANTS!"

Anyway, your little green kingdom
is lucky to have you.

May your plants flourish,
your flowers bloom,
and your garden always remain beautiful.

Panda Garden Society.

🐼`
},

{
 icon:"🌴",
 title:"The Kerala Boy",
 subtitle:"God's Own Country edition",
 heading:"Dear Kerala Superstar! 🌴",
 message:`Dear Shabeer,

Greetings from the Panda Post Office!

We have identified a very interesting personality.

Origin: Kerala.

Occupation: PhD scholar.

Special abilities:
Playing football,
sleeping professionally,
and growing plants.

Current research:
How to manage all these activities
without sacrificing nap time.

We are still investigating.

Perhaps this is a secret Kerala superpower!

Wherever life takes you,
never lose your beautiful smile
and your kind heart.

Sending you warm panda hugs!

🐼`
},

{
 icon:"❤️",
 title:"A Little Thank You",
 subtitle:"From the heart",
 heading:"Dear Shabeer, ❤️",
 message:`Hey Shabeer,

Okay, enough teasing.

I wanted to tell you something
that I genuinely mean.

Thank you for being such a kind,
generous and wonderful friend.

Sometimes, we meet people
who make our lives a little brighter
without even realising it.

You are one of those people.

I appreciate your kindness,
your generosity,
and the way you make friendship meaningful.

I hope you achieve everything
you have been working so hard for.

I hope your PhD journey brings success,
your dreams become reality,
your garden keeps blooming,
and your life is filled with happiness.

You deserve good things.

And despite your extraordinary
sleeping abilities,
you really are a wonderful human being.

Thank you for being YOU.

With affection,
Your friend ❤️`
},

{
 icon:"🎁",
 title:"The Secret Surprise",
 subtitle:"A special final delivery",
 heading:"SURPRISE, SHABEER! 🎉",
 message:`HELLOOOOO SHABEER!

Congratulations!

You have successfully completed
your personal panda letter collection.

Your official friendship report:

Kindness: 100/100
Generosity: 100/100
Football enthusiasm: 100/100
Gardening skills: 100/100
Sleeping skills: UNMEASURABLE
PhD progress: UNDER INVESTIGATION
Friendship value: PRICELESS ❤️

FINAL VERDICT:

You are officially certified
as a wonderful human being.

Issued by:
THE INTERNATIONAL PANDA FRIENDSHIP COUNCIL.

Valid for a lifetime.

And remember:

Keep smiling.
Keep growing.
Keep playing.
Keep chasing your dreams.

Never lose that kind and generous heart.

And PLEASE...

GET UP SOMETIMES.

Your bed is getting too attached to you.

Lots of love and panda hugs!

🐼💗`
}

];


/* ===================================
   CREATE LETTER CARDS
=================================== */

const grid = document.getElementById("letterGrid");

let currentLetter = 0;
let deliveryTimer = null;

letters.forEach((letter,index)=>{

  const card = document.createElement("button");

  card.type = "button";
  card.className = "letter-card";

  const icon = document.createElement("div");
  icon.className = "card-icon";
  icon.textContent = letter.icon;

  const title = document.createElement("h3");
  title.textContent = letter.title;

  const subtitle = document.createElement("p");
  subtitle.textContent = letter.subtitle;

  const hint = document.createElement("div");
  hint.className = "open-hint";
  hint.textContent = "Open your letter 💌";

  card.append(icon,title,subtitle,hint);

  card.addEventListener("click",()=>{
    openLetter(index);
  });

  grid.appendChild(card);

});


/* ===================================
   PANDA DELIVERY SYSTEM
=================================== */

const modal = document.getElementById("delivery");
const walker = document.getElementById("pandaWalker");
const statusText = document.getElementById("status");
const content = document.getElementById("letterContent");
const actions = document.getElementById("actions");

function openLetter(index){

  currentLetter = index;

  // Start music after the user's interaction.
  if (!musicStarted) {
    startMusic();
  }

  modal.classList.add("active");

  deliverLetter();

}

function deliverLetter(){

  clearTimeout(deliveryTimer);

  const letter = letters[currentLetter];

  content.classList.remove("show");
  actions.classList.add("hidden");

  document.getElementById("letterTitle").textContent = "";
  document.getElementById("letterText").textContent = "";

  walker.classList.remove("walking");

  // Reset panda position.
  walker.style.left = "-100px";

  statusText.textContent =
    "🐼 Panda courier is getting your letter ready...";

  // Force a fresh CSS animation.
  void walker.offsetWidth;

  deliveryTimer = setTimeout(()=>{

    statusText.textContent =
      "🐼 Your fluffy panda is walking towards Shabeer!";

    walker.classList.add("walking");

  },500);

  deliveryTimer = setTimeout(()=>{

    statusText.textContent =
      "📬 Delivery successful! Your letter has arrived.";

  },3000);

  deliveryTimer = setTimeout(()=>{

    document.getElementById("letterTitle").textContent =
      letter.heading;

    document.getElementById("letterText").textContent =
      letter.message;

    statusText.textContent =
      "💗 A special letter has arrived for Shabeer!";

    content.classList.add("show");

    actions.classList.remove("hidden");

  },3400);

}

function closeLetter(){

  clearTimeout(deliveryTimer);

  modal.classList.remove("active");

  content.classList.remove("show");

  walker.classList.remove("walking");

}

document.getElementById("closeX")
  .addEventListener("click",closeLetter);

document.getElementById("backButton")
  .addEventListener("click",closeLetter);

document.getElementById("replayButton")
  .addEventListener("click",deliverLetter);

modal.addEventListener("click",(event)=>{

  if(event.target === modal){
    closeLetter();
  }

});


/* ===================================
   ORIGINAL BACKGROUND MUSIC
   Generated locally using Web Audio.
=================================== */

let audioContext = null;
let musicTimer = null;
let musicStarted = false;
let musicEnabled = false;
let masterGain = null;
let nextNoteTime = 0;
let noteIndex = 0;

const melody = [
  523.25, 659.25, 783.99, 659.25,
  587.33, 698.46, 880.00, 698.46,
  523.25, 659.25, 783.99, 1046.50,
  880.00, 783.99, 659.25, 587.33
];

function playNote(frequency,time,duration){

  if(!audioContext || !masterGain) return;

  const oscillator = audioContext.createOscillator();
  const volume = audioContext.createGain();

  oscillator.type = "sine";
  oscillator.frequency.setValueAtTime(frequency,time);

  volume.gain.setValueAtTime(0,time);
  volume.gain.linearRampToValueAtTime(.055,time+.12);
  volume.gain.exponentialRampToValueAtTime(
    .001,time+duration
  );

  oscillator.connect(volume);
  volume.connect(masterGain);

  oscillator.start(time);
  oscillator.stop(time+duration+.05);

}

function musicLoop(){

  if(!audioContext || !musicEnabled) return;

  const now = audioContext.currentTime;

  while(nextNoteTime < now + .7){

    const frequency = melody[noteIndex % melody.length];

    playNote(frequency,nextNoteTime,1.2);

    // Soft harmony notes.
    if(noteIndex % 4 === 0){
      playNote(frequency/2,nextNoteTime,1.7);
    }

    nextNoteTime += .48;

    noteIndex++;

  }

}

async function startMusic(){

  if(musicStarted) return;

  try{

    const AudioContextClass =
      window.AudioContext || window.webkitAudioContext;

    if(!AudioContextClass) {
      statusText.textContent =
        "Your browser does not support background music.";
      return;
    }

    audioContext = new AudioContextClass();

    if(audioContext.state === "suspended"){
      await audioContext.resume();
    }

    masterGain = audioContext.createGain();

    masterGain.gain.value = .7;

    masterGain.connect(audioContext.destination);

    musicEnabled = true;
    musicStarted = true;

    nextNoteTime = audioContext.currentTime + .1;

    musicTimer = setInterval(musicLoop,200);

    updateMusicButton();

  }catch(error){

    musicEnabled = false;
    updateMusicButton();

  }

}

function updateMusicButton(){

  document.getElementById("musicButton").textContent =
    musicEnabled ? "🎵 Music: ON" : "🎵 Music: OFF";

}

async function toggleMusic(){

  if(!musicStarted){

    await startMusic();
    return;

  }

  musicEnabled = !musicEnabled;

  if(musicEnabled){

    try{
      await audioContext.resume();
      nextNoteTime = audioContext.currentTime + .1;
      musicLoop();
    }catch(error){
      musicEnabled = false;
    }

  }else{

    masterGain.gain.setTargetAtTime(
      0,
      audioContext.currentTime,
      .08
    );

    // Restore volume on next activation.
    setTimeout(()=>{
      if(masterGain && audioContext){
        masterGain.gain.value = .7;
      }
    },250);

  }

  updateMusicButton();

}

document.getElementById("musicButton")
  .addEventListener("click",toggleMusic);


/* ===================================
   FLOATING HEARTS AND STARS
=================================== */

const decorations = ["♡","✦","🌸","♥","🐼"];

function createDecoration(){

  const item = document.createElement("div");

  item.className = "floating";

  item.textContent =
    decorations[Math.floor(Math.random()*decorations.length)];

  item.style.left = Math.random()*100 + "%";

  item.style.fontSize =
    (14+Math.random()*17) + "px";

  item.style.animationDuration =
    (7+Math.random()*6) + "s";

  document.body.appendChild(item);

  setTimeout(()=>{
    item.remove();
  },14000);

}

// Keep a small number of decorations on screen.
setInterval(createDecoration,1400);


/* ===================================
   ESCAPE KEY
=================================== */

document.addEventListener("keydown",(event)=>{

  if(event.key === "Escape"){
    closeLetter();
  }

});

</script>

</body>
</html>

