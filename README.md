<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Madam Jiii Proposal 💖</title>
<style>
  :root{
    --bg1:#ff9a9e;
    --bg2:#fad0c4;
    --cta:#4CAF50;
    --danger:#f44336;
    --text:#ffffff;
    --shadow:0 8px 24px rgba(0,0,0,.18);
  }
  *{box-sizing:border-box}
  html,body{
    height:100%;
    margin:0;
  }
  body{
    min-height:100dvh; /* better on mobile */
    font-family: "Comic Sans MS", system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
    background:linear-gradient(135deg,var(--bg1),var(--bg2));
    color:var(--text);
    display:flex;
    align-items:center;
    justify-content:center;
    padding:24px;
    overflow:hidden; /* main page fixed; overlays will scroll */
  }

  .wrap{
    width:100%;
    max-width:680px;
    display:flex;
    flex-direction:column;
    align-items:center;
    text-align:center;
    gap:16px;
  }

  h1{
    margin:0;
    font-size:clamp(28px,5vw,44px);
    text-shadow:2px 2px 6px rgba(0,0,0,.3);
    line-height:1.2;
  }

  .front-image{
    width:220px;
    height:220px;
    border-radius:50%;
    object-fit:cover;
    margin-top:12px;
    box-shadow:var(--shadow);
    border:4px solid rgba(255,255,255,.25);
    user-select:none;
    -webkit-user-drag:none;
  }

  .button-row{
    margin-top:18px;
    display:flex;
    gap:18px;
    position:relative; /* so no-btn can switch to absolute later if needed */
    align-items:center;
    justify-content:center;
    flex-wrap:wrap;
  }

  button{
    padding:14px 26px;
    font-size:18px;
    border:none;
    border-radius:12px;
    cursor:pointer;
    transition:.15s transform ease,.2s box-shadow ease;
    box-shadow:var(--shadow);
    user-select:none;
  }
  button:active{ transform:scale(.98) }

  #yesBtn{ background:#2ecc71; color:#fff }
  #noBtn{
    background:var(--danger);
    color:#fff;
    position:relative; /* ✅ default me relative = overlap nahi */
    z-index:2;
    touch-action:none; /* for better mobile handling */
  }

  .msg{
    min-height:40px;
    font-size:18px;
    margin-top:8px;
    text-shadow:1px 1px 2px rgba(0,0,0,.25);
  }

  /* Overlay pages */
  .love-page{
    position:fixed;
    inset:0;
    background:linear-gradient(135deg,#ffdde1,#ee9ca7);
    display:flex;
    flex-direction:column;
    align-items:center;
    justify-content:center;
    padding:24px;
    animation:fadeIn .5s ease;
    z-index:99;
    overflow:auto;          /* ✅ now scrolls if content tall */
    -webkit-overflow-scrolling:touch;
  }
  .love-box{
    width:min(720px,92%);
    background:rgba(255,255,255,.12);
    border:2px solid rgba(255,255,255,.25);
    border-radius:20px;
    padding:24px;
    box-shadow:var(--shadow);
    text-align:center;
  }
  .love-text{
    font-size:clamp(22px,4.8vw,36px);
    line-height:1.25;
    margin:0;
  }
  .love-img{
    width:220px;
    height:auto;
    border-radius:18px;
    margin:20px auto 8px;
    box-shadow:var(--shadow);
    display:block;
  }

  .about-box{
    width:min(780px,94%);
    background:#fff;
    color:#333;
    border-radius:18px;
    padding:28px 22px;
    box-shadow:var(--shadow);
    text-align:left;
    margin:24px auto;
  }
  .about-box h2{
    margin:0 0 10px 0;
    font-size:28px;
    text-align:center;
    color:#e91e63;
  }
  .about-box p{
    margin:10px 0;
    line-height:1.65;
    font-size:18px;
  }
  .about-actions{
    display:flex;
    gap:12px;
    justify-content:center;
    margin-top:14px;
    flex-wrap:wrap;
  }
  .about-actions button{
    background:#e91e63;
    color:#fff;
    border-radius:10px;
    padding:10px 18px;
    font-size:16px;
  }

  @keyframes fadeIn{ from{opacity:0} to{opacity:1} }


  .sr{ position:absolute; left:-9999px }
</style>
</head>
<body>

  <main class="wrap" aria-live="polite">
    <h1>Can you be my Madam Jiii? ❤️</h1>

  
    <img
      class="front-image"
      src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSR1fTvEnbN_8sBMGx3QzmQOggRRWIkB7fuPpGQhT9wmYjBuZM8jh_BQuEHVy1yfgwfgz8&usqp=CAU"
      alt="Cute love vibe"
      draggable="false"
    >

    <div class="button-row" id="btnRow">
      <button id="yesBtn" type="button" aria-label="Yes">Yes</button>
      <button id="noBtn"  type="button" aria-label="No">No</button>
    </div>

    <div class="msg" id="msg"></div>
  </main>

<script>
  const noBtn = document.getElementById('noBtn');
  const yesBtn = document.getElementById('yesBtn');
  const msg   = document.getElementById('msg');
  const btnRow= document.getElementById('btnRow');

 
  const funnyMessages = [
    "Arrey Madam Ji, man jao na... 🥺",
    "Bas ek coffee date? ☕",
    "Aapke bina zindagi adhoori hai 💔",
    "Yes daba do, khushi double ho jayegi 😍",
    "Dil se bol raha hu, Madam Ji ❤️",
    "Tumhari muskaan meri battery charge hai 🔋😊",
    "Ab bhaagna band karo, haan keh do 😘",
    "Madam Ji, aap hi meri duniya ho 🌍",
    "Promise karta hu boring kabhi nahi hone dunga 🤞",
    "Aankhon se keh diya, ab button se bhi keh do 😉",
    "Aaj No dabaya to kal pakka yes bulwaunga 😎",
    "Mujhe sirf tum chahiye… bas. 💫"
  ];

  const loveMessages = [
    "Awww ❤️",
    "Kuchu Puchu 😘",
    "You are my everything 💕",
    "Forever Together 🥰",
    "Madam Ji, I Love You 🌹",
  ];

  let funnyIdx = 0;
  let noFloating = false;   
  let moving = false;

  function nextFunny(){
    msg.textContent = funnyMessages[funnyIdx % funnyMessages.length];
    funnyIdx++;
  }


  function startFloatingIfNeeded(){
    if(noFloating) return;
    noFloating = true;
   
    noBtn.style.position = 'fixed';
    const rect = noBtn.getBoundingClientRect();
    noBtn.style.left = rect.left + 'px';
    noBtn.style.top  = rect.top  + 'px';
  }

  function jumpAway(clientX, clientY){
  
    const pad = 24;
    const w = Math.max(160, noBtn.offsetWidth);
    const h = Math.max(56, noBtn.offsetHeight);
    let nx = Math.random() * (window.innerWidth  - w  - pad*2) + pad;
    let ny = Math.random() * (window.innerHeight - h  - pad*2) + pad;

   
    const dx = nx - clientX;
    const dy = ny - clientY;
    const dist = Math.hypot(dx,dy);
    if(dist < 140){
      nx += (dx/dist) * 160;
      ny += (dy/dist) * 160;
      nx = Math.min(Math.max(pad,nx), window.innerWidth - w - pad);
      ny = Math.min(Math.max(pad,ny), window.innerHeight - h - pad);
    }

    noBtn.style.left = nx + 'px';
    noBtn.style.top  = ny + 'px';
  }

  noBtn.addEventListener('mouseenter', (e)=>{
    startFloatingIfNeeded();
    nextFunny();
    jumpAway(e.clientX, e.clientY);
  });

  noBtn.addEventListener('mousemove', (e)=>{
    if(!noFloating || moving) return;
    moving = true;
    requestAnimationFrame(()=>{
      jumpAway(e.clientX, e.clientY);
      moving = false;
    });
  });


  noBtn.addEventListener('touchstart', (e)=>{
    const t = e.touches[0];
    startFloatingIfNeeded();
    nextFunny();
    jumpAway(t.clientX, t.clientY);
  }, {passive:true});


  noBtn.addEventListener('click', (e)=>{
    e.preventDefault();
    nextFunny();
  });


  yesBtn.addEventListener('click', showLovePages);

  function showLovePages(){
    let i = 0;
    const show = ()=>{
      if(i >= loveMessages.length){ showAbout(); return; }
      const page = document.createElement('section');
      page.className = 'love-page';
      page.innerHTML = `
        <div class="love-box">
          <p class="love-text">${loveMessages[i]}</p>
          <img class="love-img" src="https://media.tenor.com/28G0EVh-CKkAAAAC/cute-cat.gif" alt="cute love cat">
          <p class="love-text" style="font-size:20px;opacity:.85;margin-top:6px">Loading surprises…</p>
        </div>
      `;
      document.body.appendChild(page);
      setTimeout(()=>{ page.remove(); i++; show(); }, 1800);
    };
    show();
  }

  function showAbout(){
    const overlay = document.createElement('section');
    overlay.className = 'love-page';
    overlay.setAttribute('role','dialog');
    overlay.setAttribute('aria-label','About our love');

    overlay.innerHTML = `
      <div class="about-box">
        <h2>Meri Pyari Madam Ji ❤️</h2>
        <p>Main tumse dil se pyar karta hu.</p>
        <p>Har pal, har lamha tumhare saath bitana chahta hu.</p>
        <p>Tum meri zindagi ka sabse khoobsurat hissa ho.</p>
        <p>Tumhari har muskuraahat mere din ko roshan kar deti hai.</p>
        <p>Main wada karta hu: respect, care, aur hamesha support karunga. 💫</p>
        <p>Bas itna puchna hai… will you accept my proposal? 💍</p>

        <div class="about-actions">
          <button type="button" id="btnHug">Virtual Hug 🤗</button>
          <button type="button" id="btnKiss">Cute Kiss 😘</button>
          <button type="button" id="btnDance">Happy Dance 💃</button>
        </div>

        <p style="text-align:center;margin-top:16px;color:#666">
          (Scroll kar sakti ho aur niche aur pyaari lines bhi hain 💖)
        </p>

        <p>Mujhe tumhaare saath ye sab plan karna hai — trips, long drives, late-night talks, aur choti choti khushiyan.</p>
        <p>I LOVE YOUUU SO MUCHH OMI . i will wait for your answer.</p>
        <p>tumhara jo bhi jawab hoga i will accept it but you will bi my forever chintiii❤️. Aur jab tum ‘haan’ kahogi, meri duniya poori ho jayegi. ❤️</p>
      </div>
    `;

    document.body.appendChild(overlay);

    overlay.querySelector('#btnHug').addEventListener('click', ()=>{
      toast("Hug sent… tightly! 🤗");
    });
    overlay.querySelector('#btnKiss').addEventListener('click', ()=>{
      toast("Muaah! 😘");
    });
    overlay.querySelector('#btnDance').addEventListener('click', ()=>{
      toast("Naacho! 💃🕺");
    });

    function toast(text){
      const t = document.createElement('div');
      t.style.position='fixed';
      t.style.left='50%';
      t.style.bottom='20px';
      t.style.transform='translateX(-50%)';
      t.style.background='#000';
      t.style.color='#fff';
      t.style.padding='10px 14px';
      t.style.borderRadius='10px';
      t.style.boxShadow='var(--shadow)';
      t.style.fontSize='14px';
      t.style.opacity='0';
      t.style.transition='opacity .15s ease';
      t.textContent = text;
      overlay.appendChild(t);
      requestAnimationFrame(()=>{ t.style.opacity='1'; });
      setTimeout(()=>{ t.style.opacity='0'; setTimeout(()=>t.remove(), 180); }, 1200);
    }
  }
</script>
</body>
</html>
