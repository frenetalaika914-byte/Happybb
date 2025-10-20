# Happybb
joyeux anniversaire mon amour 
<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Joyeux Anniversaire Naël  ❤️</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg: #0f1724;
    --card: #0b1220;
    --accent: #ff6b6b;
    --muted: #9aa4b2;
    --glass: rgba(255,255,255,0.04);
  }
  *{box-sizing:border-box}
  body{
    margin:0;
    font-family:'Poppins',system-ui,Segoe UI,Roboto,"Helvetica Neue",Arial;
    background: radial-gradient(1200px 600px at 10% 10%, rgba(255,107,107,0.06), transparent),
                linear-gradient(180deg, #061021 0%, var(--bg) 100%);
    color: #e6eef6;
    -webkit-font-smoothing:antialiased;
  }
  header{
    padding:28px 20px;
    display:flex;
    align-items:center;
    justify-content:space-between;
    gap:12px;
  }
  .brand{
    display:flex; align-items:center; gap:12px;
  }
  .logo{
    width:56px;height:56px;border-radius:12px;background:linear-gradient(135deg,var(--accent),#ff9a9a);
    display:grid;place-items:center;font-weight:700;color:#111;
    box-shadow:0 6px 20px rgba(0,0,0,0.4);
  }
  h1{margin:0;font-size:1.1rem}
  p.lead{margin:0;color:var(--muted);font-size:0.9rem}

  main{max-width:1100px;margin:18px auto;padding:18px;display:grid;gap:18px}
  .hero{
    display:grid;grid-template-columns:1fr 360px;gap:18px;
  }
  @media (max-width:900px){ .hero{grid-template-columns:1fr} .hero aside{order:2} }

  .card{
    background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
    border-radius:14px;padding:18px;box-shadow: 0 10px 30px rgba(2,6,23,0.6);
    border: 1px solid rgba(255,255,255,0.03);
  }

  .greeting{
    display:flex;gap:16px;align-items:center;
  }
  .avatar{
    width:110px;height:110px;border-radius:14px;flex-shrink:0;background-image:url('https://images.unsplash.com/photo-1524504388940-b1c1722653e1?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=000');
    background-size:cover;background-position:center;border:3px solid rgba(255,255,255,0.06)
  }
  .greeting h2{margin:0;font-size:1.6rem}
  .greeting p{margin:6px 0 0;color:var(--muted)}

  .countdown{display:flex;gap:12px;margin-top:14px}
  .countdown .unit{
    background:var(--glass);padding:12px 14px;border-radius:10px;text-align:center;min-width:72px;
  }
  .unit .n{font-size:1.35rem;font-weight:700}
  .unit .label{font-size:0.75rem;color:var(--muted);margin-top:6px}

  aside .surprise{
    display:flex;flex-direction:column;gap:12px;
  }
  .btn{
    display:inline-block;padding:10px 14px;border-radius:10px;font-weight:600;text-decoration:none;color:#071126;
    background:linear-gradient(90deg,var(--accent),#ff9a9a);cursor:pointer;border:none;
  }

  .gallery{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
  @media (max-width:700px){ .gallery{grid-template-columns:repeat(2,1fr)} }

  .gallery img{width:100%;height:120px;object-fit:cover;border-radius:10px;border:2px solid rgba(255,255,255,0.03)}

  .messages{
    display:flex;flex-direction:column;gap:12px;
  }
  .messages textarea{width:100%;min-height:90px;padding:12px;border-radius:10px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit;resize:vertical}
  .messages .controls{display:flex;gap:8px;align-items:center;flex-wrap:wrap}

  .list{max-height:300px;overflow:auto;padding:8px;border-radius:8px;background:rgba(255,255,255,0.02);border:1px solid rgba(255,255,255,0.03)}
  .entry{padding:10px;border-radius:8px;margin-bottom:8px;background:linear-gradient(180deg, rgba(255,255,255,0.01), transparent)}
  .entry time{display:block;color:var(--muted);font-size:0.8rem;margin-bottom:6px}

  footer{max-width:1100px;margin:10px auto;padding:10px 18px;color:var(--muted);font-size:0.9rem}
  .small{font-size:0.85rem;color:var(--muted)}

  /* small helper */
  .muted{color:var(--muted)}
</style>
</head>
<body>
<header>
  <div class="brand">
    <div class="logo">❤️</div>
    <div>
      <h1>Joyeux anniversaire — (Nom)</h1>
      <p class="lead">Un cadeau surprise créé avec amour.</p>
    </div>
  </div>
  <div class="small muted">Personnalise vite — tout est éditable</div>
</header>

<main>
  <section class="hero">
    <div class="card">
      <div class="greeting">
        <div class="avatar" id="heroAvatar" aria-hidden="true"></div>
        <div>
          <h2 id="toName">Pour toi, mon amour ❤️<img width="160" height="160" alt="image" src="https://github.com/user-attachments/assets/0a9d8c84-e289-4fea-94d5-b598f2b9ce9f" />
</h2>
          <p id="subtitle"> je veux que tu te rapelle que tu es la meilleure chose qui me soit arrivée.</p>
          <div class="countdown" aria-live="polite" title="Compte à rebours">
            <div class="unit"><div class="n" id="days">--</div><div class="label">Jours 0 </div></div>
            <div class="unit"><div class="n" id="hours">--</div><div class="label">Heures </div></div>
            <div class="unit"><div class="n" id="minutes 0">--</div><div class="label">Minutes</div></div>
            <div class="unit"><div class="n" id="seconds 0">--</div><div class="label">Secondes</div></div>
          </div>
          <div style="margin-top:12px">
            <button class="btn" id="revealBtn">Ouvre ta surprise ✨</button>
          </div>
        </div>
      </div>

      <hr style="border:none;border-top:1px solid rgba(255,255,255,0.03);margin:16px 0">

      <div>
        <h3 style="margin:0 0 8px 0">Playlist spéciale</h3>
        <!-- Remplacez l'URL de la playlist YouTube ci-dessous -->
        <iframe id="ytPlayer" width="100%" height="200" src="https://www.youtube.com/embed/5qap5aO4i9A?autoplay=0&rel=0" title="Playlist" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen style="border-radius:10px"></iframe>
      </div>
    </div>

    <aside>
      <div class="card surprise">
        <h3 style="margin:0">Surprise</h3>
        <p class="muted" style="margin:6px 0 0 0">Clique sur "Ouvre ta surprise" pour voir le message et les photos.</p>
        <button class="btn" id="openSurprise">Ouvrir la carte</button>
        <div style="margin-top:10px" class="small muted">Astuce : tu peux changer la date, les images et le texte directement dans le code.</div>
      </div>

      <div class="card" style="margin-top:12px">
        <h4 style="margin:0 0 8px 0">Galerie</h4>
        <div class="gallery" id="gallery">
          <!-- images par défaut, remplace les URLs -->
          <img src="https://images.unsplash.com/photo-1524504388940-b1c1722653e1?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=000" alt="photo 1">
          <img src="https://images.unsplash.com/photo-1502136969935-8d7f57f88f19?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=001" alt="photo 2">
          <img src="https://images.unsplash.com/photo-1519710164239-da123dc03ef4?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=002" alt="photo 3">
        </div>
      </div>
    </aside>
  </section>

  <section class="card">
    <h3 style="margin-top:0">Livre d'or — Laisse ton message 💗</h3>
    <div class="messages">
      <textarea id="msgText" placeholder="Écris un message, une blague, un souvenir..."></textarea>
      <div class="controls">
        <button class="btn" id="saveMsg">Envoyer</button>
        <button class="btn" id="downloadMsgs" style="background:linear-gradient(90deg,#7dd3fc,#60a5fa)">Télécharger les messages</button>
        <div style="flex:1" class="muted">Les messages sont stockés localement (dans ton navigateur).</div>
      </div>
      <div class="list" id="msgList" aria-live="polite"></div>
    </div>
  </section>

  <section class="card" id="surpriseCard" style="display:none">
    <h2 style="margin-top:0">Surprise 🎁</h2>
    <p id="surpriseText">Tu peux personnaliser ce message depuis le code : coucou bb si tu vois ce message c'est que suit syrment entrain de dormir parce que j'ai passer toute la nuit a coder parce que je voulais quelque chose de parfais pour mon copain parfais même si je sais que je suis agacante chiante et pas la plus belle je ceux vraiment que tu sache que tu trouvera mieux mais a mes yeux tu es le meilleur des copains et je suis tellement fiere de tout ce que tu fais tout les jours t'es une mersonne formidal et adorables un peu con sur les bords mais bon pas dig bref joyeux anniversaire mon corur je t'aurais bien dit chanton une chanson d'anniversaire mais tu connais surment pas les paroles comme 99% du temps bref je t'aime bb 
      signé ta copine enfin je crois :) .</p>
    <div style="display:flex;gap:12px;flex-wrap:wrap;margin-top:12px">
      <img src="https://images.unsplash.com/photo-1494790108377-be9c29b29330?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=003" alt="surprise 1" style="width:160px;height:110px;object-fit:cover;border-radius:10px">
      <img src="https://images.unsplash.com/photo-1517841905240-472988babdf9?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=004" alt="surprise 2" style="width:160px;height:110px;object-fit:cover;border-radius:10px">
      <img src="https://images.unsplash.com/photo-1524504388940-b1c1722653e1?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=005" alt="surprise 3" style="width:160px;height:110px;object-fit:cover;border-radius:10px">
    </div>
  </section>
</main>

<footer>
  <div class="small muted">Astuce: pour personnaliser — ouvre le fichier et modifie les variables en haut du script (nom, date, images, texte).</div>
</footer>

<script>
/* ========== CONFIG — modifie ici ========== */
const CONFIG = {
  recipientName: "Naël", // nom du copain affiché
  subtitle: "À mon amour — que cette journée soit magique.",
  avatarUrl: "", // laisse vide pour image par défaut (change l'URL pour custom)
  // date du compte à rebours: format ISO "YYYY-MM-DDTHH:MM:SS" ou "YYYY-MM-DD"
  eventDate: "2025-12-15T20:00:00",
  playlistEmbed: "https://youtu.be/eYG5Qg6RCyE",
  surpriseHtml: "<strong>Joyeux anniversaire, mon cœur !</strong><br/>Chaque jour avec toi est un cadeau. Je t'aime plus que les mots.",
 
/* ========== FIN CONFIG ========== */

document.getElementById('toName').innerText = `Pour toi, ${CONFIG.recipientName} ❤️`;
document.getElementById('subtitle').innerText = CONFIG.subtitle;
if(CONFIG.avatarUrl) document.getElementById('heroAvatar').style.backgroundImage = `url('${CONFIG.avatarUrl}')`;
document.getElementById('ytPlayer').src = CONFIG.playlistEmbed;
document.getElementById('surpriseText').innerHTML = CONFIG.surpriseHtml;

// build gallery
const gallery = document.getElementById('gallery');
gallery.innerHTML = "";
CONFIG.galleryImages.forEach(src=>{
  const img = document.createElement('img');
  img.src = src; img.alt = "photo";
  gallery.appendChild(img);
});

// countdown
function updateCountdown(){
  const target = new Date(CONFIG.eventDate);
  const now = new Date();
  let diff = Math.max(0, target - now);
  const days = Math.floor(diff / (1000*60*60*24)); diff -= days*(1000*60*60*24);
  const hours = Math.floor(diff / (1000*60*60)); diff -= hours*(1000*60*60);
  const minutes = Math.floor(diff / (1000*60)); diff -= minutes*(1000*60);
  const seconds = Math.floor(diff/1000);
  document.getElementById('days').textContent = String(days).padStart(2,'0');
  document.getElementById('hours').textContent = String(hours).padStart(2,'0');
  document.getElementById('minutes').textContent = String(minutes).padStart(2,'0');
  document.getElementById('seconds').textContent = String(seconds).padStart(2,'0');
}
updateCountdown(); setInterval(updateCountdown, 1000);

// reveal surprise
document.getElementById('revealBtn').addEventListener('click', ()=> {
  document.getElementById('surpriseCard').scrollIntoView({behavior:'smooth'});
  document.getElementById('surpriseCard').style.display = 'block';
});
document.getElementById('openSurprise').addEventListener('click', ()=>{
  document.getElementById('surpriseCard').style.display = 'block';
  document.getElementById('surpriseCard').scrollIntoView({behavior:'smooth'});
});

// mini livre d'or (localStorage)
const STORAGE_KEY = 'anniv_messages_v1';
function loadMessages(){
  const raw = localStorage.getItem(STORAGE_KEY);
  try{
    return raw ? JSON.parse(raw) : [];
  }catch(e){ return [];}
}
function saveMessages(arr){ localStorage.setItem(STORAGE_KEY, JSON.stringify(arr)); }

function renderMessages(){
  const list = document.getElementById('msgList');
  const msgs = loadMessages();
  if(msgs.length===0){ list.innerHTML = '<div class="muted">Aucun message — sois la première à écrire ❤️</div>'; return; }
  list.innerHTML = '';
  msgs.slice().reverse().forEach(m=>{
    const div = document.createElement('div'); div.className='entry';
    const t = document.createElement('time'); t.textContent = new Date(m.t).toLocaleString();
    const p = document.createElement('div'); p.innerHTML = m.text.replace(/\n/g,'<br>');
    div.appendChild(t); div.appendChild(p); list.appendChild(div);
  })
}
renderMessages();

document.getElementById('saveMsg').addEventListener('click', ()=> {
  const ta = document.getElementById('msgText');
  const text = ta.value.trim();
  if(!text) { alert('Écris un petit message avant d\'envoyer 😊'); ta.focus(); return; }
  const arr = loadMessages();
  arr.push({t: Date.now(), text});
  saveMessages(arr);
  ta.value=''; renderMessages();
  alert('Message ajouté — il est stocké localement dans ton navigateur.');
});

// download messages
document.getElementById('downloadMsgs').addEventListener('click', ()=>{
  const arr = loadMessages();
  if(arr.length===0){ alert('Aucun message à télécharger.'); return; }
  const blob = new Blob([arr.map(m=> `${new Date(m.t).toLocaleString()} —\n${m.text}\n\n`).join('')], {type:'text/plain;charset=utf-8'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a'); a.href = url; a.download = `messages_anniversaire_${CONFIG.recipientName || 'copain'}.txt`;
  document.body.appendChild(a); a.click(); a.remove(); URL.revokeObjectURL(url);
});
</script>
</body>
</html>
