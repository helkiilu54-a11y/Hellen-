<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>YEGS RACING</title>
<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-database-compat.js"></script>
<style>
*{box-sizing:border-box}
body{background:linear-gradient(135deg,#0f0c29,#302b63,#24243e);color:#fff;font-family:sans-serif;text-align:center;padding:20px;margin:0;min-height:100vh}
body.light{background:linear-gradient(135deg,#f5f5f5,#e0e0e0);color:#222}
h1{font-size:36px;margin:10px 0;background:linear-gradient(90deg,#ff3b3b,#ffb800,#00ff88);-webkit-background-clip:text;-webkit-text-fill-color:transparent}
.card{background:rgba(255,255,255,.08);border:1px solid rgba(255,255,255,.2);border-radius:20px;padding:20px;margin:20px auto;max-width:420px;backdrop-filter:blur(10px);box-shadow:0 10px 30px rgba(0,0,0,.5)}
body.light .card{background:rgba(0,0,0,.05);border:1px solid rgba(0,0,0,.1)}
button{background:linear-gradient(90deg,#ff3b3b,#ff7b00);color:#fff;border:none;padding:14px 16px;margin:8px 4px;border-radius:14px;font-size:16px;font-weight:bold;width:85%;box-shadow:0 5px 15px rgba(255,59,59,.4)}
button:active{transform:scale(.95)}
input,textarea{width:85%;padding:14px;border-radius:14px;border:2px solid #ffb800;background:rgba(255,255,255,.1);color:#fff;font-size:14px;text-align:center;margin:10px 0}
.car{font-size:60px;animation:bounce 1s infinite alternate}
@keyframes bounce{from{transform:translateY(0)}to{transform:translateY(-10px)}}
.flag{font-size:24px;letter-spacing:5px}
.win{font-size:26px;color:#00ff88;text-shadow:0 0 15px #00ff88}
.small{font-size:14px;opacity:.8}
.upgrade{background:rgba(0,255,136,.15);border:1px solid #00ff88}
.timer{font-size:32px;font-weight:bold;color:#ffb800}
.power{background:rgba(255,184,0,.15);border:1px solid #ffb800}
.level{background:linear-gradient(90deg,#00ff88,#00bfff);color:#000}
.shop{background:linear-gradient(90deg,#ffb800,#ff3b3b);color:#fff}
.multi{background:linear-gradient(90deg,#9b00ff,#00bfff);color:#fff}
.ach{background:linear-gradient(90deg,#ffd700,#ff8c00);color:#000}
.set{background:linear-gradient(90deg,#666,#999);color:#fff}
.daily{background:linear-gradient(90deg,#00ff88,#ffb800);color:#000}
.login{background:linear-gradient(90deg,#00ff88,#00bfff);color:#000}
.profile{background:linear-gradient(90deg,#ff00ff,#00bfff);color:#fff}
.tourn{background:linear-gradient(90deg,#ff0000,#ffb800);color:#fff}
.sound{background:linear-gradient(90deg,#00ff88,#ff00ff);color:#fff}
.share{background:linear-gradient(90deg,#25D366,#128C7E);color:#fff}
.online{background:linear-gradient(90deg,#00bfff,#9b00ff);color:#fff}
.p1{color:#ff3b3b} .p2{color:#00bfff}
.badge{font-size:28px;margin:5px}
.locked{opacity:.3; filter:grayscale(100%)}
.toggle{background:linear-gradient(90deg,#00ff88,#00bfff);color:#000}
.avatar{font-size:40px;margin:5px;padding:10px;border-radius:15px;background:rgba(255,255,255,.1);border:2px solid transparent}
.avatar.selected{border-color:#00ff88; background:rgba(0,255,136,.2)}
</style>
</head>
<body>
<div class="flag">🏁🏁🏁</div>
<h1>YEGS RACING</h1>
<p>🔥 Online Leaderboard • Share • Tournament 🔥</p>
<div class="card" id="game">
<div class="car">🚗💨</div>
<p><b>Welcome!</b></p>
<p class="small" id="welcome">Enter your name to play</p>
<input id="playerName" placeholder="Enter your name...">
<button class="login" onclick="playClick(); login()">✅ Login / Save Name</button>
</div>
<script>
// 🔥 FIREBASE CONFIG - Replace this!
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  databaseURL: "https://YOUR_PROJECT-default-rtdb.firebaseio.com",
  projectId: "YOUR_PROJECT",
  storageBucket: "YOUR_PROJECT.appspot.com",
  messagingSenderId: "123456",
  appId: "1:123456:web:abc123"
};
let db = null;
try{ firebase.initializeApp(firebaseConfig); db = firebase.database(); }catch(e){ console.log("Firebase not configured - using local"); }

let audioCtx, car="", carEmoji="🚗", upgrades=[], coins=100, score=0, timer=0, timerInterval, leaderboard=[], track="", trackIcon="", weather="Sunny", powerup="", level=1, corner=0, totalCorners=1;
let ownedCars = [{name:"Supra", emoji:"🚗", price:0}, {name:"GTR", emoji:"🏎️", price:0}];
let shopCars = [{name:"Bugatti", emoji:"🐎", price:200}, {name:"Ferrari", emoji:"🏎️", price:300}, {name:"McLaren", emoji:"🚘", price:400}, {name:"Lambo", emoji:"🏎️", price:500}];
let p1={car:"Supra", emoji:"🚗", score:0}, p2={car:"GTR", emoji:"🏎️", score:0}, multiMode="2P", turn=1;
let settings = {sound:true, vibrate:true, theme:"dark"};
let playerName = "Player", avatar = "🚗";
let avatars = ["🚗","🏎️","🐎","🚘","🔥","⚡","🦁","🌊"];
let tournPlayers = [], tournRound = 0, tournMatch = 0;
let achievements = [
 {id:"first", icon:"🏁", name:"First Race", desc:"Play your first race", unlocked:false},
 {id:"winner", icon:"🏆", name:"Winner", desc:"Win a race - score 100+", unlocked:false},
 {id:"legend", icon:"🔥", name:"Legend", desc:"Score 200+", unlocked:false},
 {id:"collector", icon:"🛒", name:"Collector", desc:"Buy 3+ cars", unlocked:false},
 {id:"speed", icon:"⚡", name:"Speed Demon", desc:"Finish under 10s", unlocked:false},
 {id:"multi", icon:"👥", name:"Multiplayer Pro", desc:"Play multiplayer", unlocked:false},
 {id:"rich", icon:"💰", name:"Rich", desc:"Get 500+ coins", unlocked:false},
 {id:"level3", icon:"🎮", name:"Hardcore", desc:"Finish Level 3", unlocked:false},
 {id:"champ", icon:"👑", name:"Champion", desc:"Win tournament", unlocked:false}
];
try{ leaderboard = JSON.parse(localStorage.getItem('yegs_leaderboard')||'[]'); }catch(e){}
try{ let saved = JSON.parse(localStorage.getItem('yegs_owned')||'[]'); if(saved.length) ownedCars=saved; let savedCoins = parseInt(localStorage.getItem('yegs_coins')||'100'); coins=savedCoins; let savedAch = JSON.parse(localStorage.getItem('yegs_ach')||'[]'); savedAch.forEach(id=>{ let a=achievements.find(x=>x.id==id); if(a) a.unlocked=true; }); let savedSet = JSON.parse(localStorage.getItem('yegs_settings')||'null'); if(savedSet) settings=savedSet; let savedName = localStorage.getItem('yegs_player'); if(savedName){ playerName=savedName; document.getElementById('playerName').value=savedName; document.getElementById('welcome').innerText="Welcome back, " + savedName + "! 🔥"; } let savedAvatar = localStorage.getItem('yegs_avatar'); if(savedAvatar) avatar=savedAvatar; applyTheme(); }catch(e){}
function applyTheme(){ document.body.className = settings.theme=="light" ? "light" : ""; }
function saveSettings(){ try{ localStorage.setItem('yegs_settings', JSON.stringify(settings)); }catch(e){} }
function getAudio(){ if(!audioCtx) audioCtx=new (window.AudioContext||window.webkitAudioContext)(); return audioCtx; }
function vibrate(){ if(settings.vibrate && navigator.vibrate) navigator.vibrate(50); }
function playClick(){ if(!settings.sound) return; vibrate(); try{let ctx=getAudio();let o=ctx.createOscillator();let g=ctx.createGain();o.type='square';o.frequency.value=800;g.gain.value=0.1;o.connect(g);g.connect(ctx.destination);o.start();o.stop(ctx.currentTime+0.1);}catch(e){} }
function playEngine(){ if(!settings.sound) return; try{let ctx=getAudio();let o=ctx.createOscillator();let g=ctx.createGain();o.type='sawtooth';o.frequency.setValueAtTime(80,ctx.currentTime);o.frequency.exponentialRampToValueAtTime(300,ctx.currentTime+1);g.gain.setValueAtTime(0.15,ctx.currentTime);g.gain.exponentialRampToValueAtTime(0.01,ctx.currentTime+1.2);o.connect(g);g.connect(ctx.destination);o.start();o.stop(ctx.currentTime+1.2);}catch(e){} }
function playWin(){ if(!settings.sound) return; vibrate(); try{let ctx=getAudio();[523,659,784,1046].forEach((f,i)=>{let o=ctx.createOscillator();let g=ctx.createGain();o.type='triangle';o.frequency.value=f;g.gain.value=0.15;o.connect(g);g.connect(ctx.destination);o.start(ctx.currentTime+i*0.15);o.stop(ctx.currentTime+i*0.15+0.3);});}catch(e){} }
function playCrash(){ if(!settings.sound) return; vibrate(); try{let ctx=getAudio();let o=ctx.createOscillator();let g=ctx.createGain();o.type='sawtooth';o.frequency.setValueAtTime(200,ctx.currentTime);o.frequency.exponentialRampToValueAtTime(50,ctx.currentTime+0.5);g.gain.setValueAtTime(0.3,ctx.currentTime);g.gain.exponentialRampToValueAtTime(0.01,ctx.currentTime+0.5);o.connect(g);g.connect(ctx.destination);o.start();o.stop(ctx.currentTime+0.5);}catch(e){} }
function playDrift(){ if(!settings.sound) return; try{let ctx=getAudio();let o=ctx.createOscillator();let g=ctx.createGain();o.type='sine';o.frequency.setValueAtTime(1200,ctx.currentTime);o.frequency.exponentialRampToValueAtTime(400,ctx.currentTime+0.8);g.gain.setValueAtTime(0.12,ctx.currentTime);g.gain.exponentialRampToValueAtTime(0.01,ctx.currentTime+0.8);o.connect(g);g.connect(ctx.destination);o.start();o.stop(ctx.currentTime+0.8);}catch(e){} }
function playHorn(){ if(!settings.sound) return; try{let ctx=getAudio();[440,554].forEach(f=>{let o=ctx.createOscillator();let g=ctx.createGain();o.type='square';o.frequency.value=f;g.gain.value=0.08;o.connect(g);g.connect(ctx.destination);o.start();o.stop(ctx.currentTime+0.4);});}catch(e){} }
function playCountdown(){ if(!settings.sound) return; try{let ctx=getAudio();[3,2,1].forEach((n,i)=>{let o=ctx.createOscillator();let g=ctx.createGain();o.type='sine';o.frequency.value=600;g.gain.value=0.1;o.connect(g);g.connect(ctx.destination);o.start(ctx.currentTime+i*0.5);o.stop(ctx.currentTime+i*0.5+0.3);});}catch(e){} }
function saveCoins(){ try{ localStorage.setItem('yegs_coins', coins); localStorage.setItem('yegs_owned', JSON.stringify(ownedCars)); }catch(e){} }
function saveToFirebase(entry){
 if(!db) return;
 try{ db.ref('leaderboard').push(entry); }catch(e){}
}
function getFirebaseBoard(callback){
 if(!db){ callback(getOnlineBoard()); return; }
 try{
   db.ref('leaderboard').orderByChild('score').limitToLast(10).once('value', snap=>{
     let data = snap.val() || {};
     let board = Object.values(data).sort((a,b)=>b.score-a.score);
     callback(board);
   });
 }catch(e){ callback(getOnlineBoard()); }
}
function shareScore(s, t, c){
 let text = `🏁 YEGS RACING 🏁\n${avatar} ${playerName} scored ${s}pts on ${c} - ${t}!\n⏱️ ${timer}s | 💰 ${coins} coins\nPlay now! 🔥`;
 if(navigator.share){ navigator.share({title:'YEGS RACING', text:text}).catch(()=>{}); } else { try{ navigator.clipboard.writeText(text); alert("📋 Copied! Share now!"); }catch(e){ alert(text); } }
}
function shareWhatsApp(s, t, c){
 let text = `🏁 YEGS RACING 🏁\n${avatar} ${playerName} scored ${s}pts on ${c} - ${t}!\n⏱️ ${timer}s | 💰 ${coins} coins\nPlay now! 🔥`;
 window.open(`https://wa.me/?text=${encodeURIComponent(text)}`, '_blank');
}
function getOnlineBoard(){
 try{ return JSON.parse(localStorage.getItem('yegs_online')||'[]'); }catch(e){ return []; }
}
function saveOnlineBoard(board){ try{ localStorage.setItem('yegs_online', JSON.stringify(board)); }catch(e){} }
function showOnline(){
 document.getElementById('game').innerHTML=`<div class="car">🌐</div><h2>Online Leaderboard</h2><p class="small">Loading... ☁️</p>`;
 getFirebaseBoard(board=>{
   let merged = [...board];
   leaderboard.forEach(x=>{ if(!merged.find(m=>m.player==x.player && m.score==x.score)) merged.push(x); });
   merged.sort((a,b)=>b.score-a.score); merged=merged.slice(0,10); saveOnlineBoard(merged);
   let list = merged.length ? merged.map((x,i)=>`${i+1}. ${x.avatar||'🚗'} ${x.player} - ${x.score}pts - ${x.track||'Race'}`).join("<br>") : "No scores yet - play a race!";
   let code = btoa(JSON.stringify(merged)).slice(0,120) + "...";
   document.getElementById('game').innerHTML=`
   <div class="car">🌐</div><h2>Online Leaderboard</h2>
   <p class="small">Top 10 - ${avatar} ${playerName} | 💰 ${coins} | ${db?'☁️ Firebase':'📱 Local'}</p>
   <p>${list}</p>
   <p class="small">Code: ${code}</p>
   <button class="online" onclick="playClick(); exportBoard()">📤 Export Code</button>
   <button class="online" onclick="playClick(); showImport()">📥 Import Code</button>
   <button class="share" onclick="playClick(); shareScore(merged[0]?.score||0,'Online Leaderboard',playerName)">📤 Share Rank</button>
   <button onclick="playClick(); showHome()">🔙 Back</button>`;
 });
}
function exportBoard(){
 let board = getOnlineBoard();
 let code = btoa(JSON.stringify(board));
 try{ navigator.clipboard.writeText(code); alert("📋 Code copied! Send to a friend!"); }catch(e){ alert(code); }
}
function showImport(){
 document.getElementById('game').innerHTML=`
 <div class="car">📥</div><h2>Import Code</h2>
 <p class="small">Paste your friend's code</p>
 <textarea id="importCode" placeholder="Paste code here..."></textarea>
 <button class="online" onclick="playClick(); importBoard()">✅ Import</button>
 <button onclick="playClick(); showOnline()">🔙 Back</button>`;
}
function importBoard(){
 let code = document.getElementById('importCode').value.trim();
 try{
   let data = JSON.parse(atob(code));
   let board = getOnlineBoard();
   data.forEach(x=>{ if(!board.find(m=>m.player==x.player && m.score==x.score)) board.push(x); });
   board.sort((a,b)=>b.score-a.score); board=board.slice(0,10); saveOnlineBoard(board);
   playWin(); alert("✅ Imported! " + data.length + " scores!");
   showOnline();
 }catch(e){ alert("Bad code! Try again."); }
}
function login(){
 let name = document.getElementById('playerName').value.trim();
 if(!name){ alert("Enter your name first!"); return; }
 playerName = name;
 try{ localStorage.setItem('yegs_player', playerName); localStorage.setItem('yegs_avatar', avatar); }catch(e){}
 playWin(); showHome();
}
function showHome(){
 document.getElementById('game').innerHTML=`
 <div class="car">${avatar}💨</div><h2>Welcome, ${playerName}! 🔥</h2>
 <p class="small">💰 Coins: ${coins} | ${avatar} ${playerName} | ${db?'☁️ Online':'📱 Local'}</p>
 <button class="daily" onclick="playClick(); showDaily()">🎁 Daily Rewards</button>
 <button class="tourn" onclick="playClick(); showTournament()">🏆 Tournament</button>
 <button class="online" onclick="playClick(); showOnline()">🌐 Online Leaderboard</button>
 <button onclick="playClick(); showMode()">🎮 Single Player</button>
 <button class="multi" onclick="playClick(); showMultiMode()">👥 Multiplayer - 2P / AI</button>
 <button class="shop" onclick="playClick(); showShop()">🛒 SHOP - Buy Cars</button>
 <button class="ach" onclick="playClick(); showAchievements()">🏆 Achievements</button>
 <button class="profile" onclick="playClick(); showProfile()">👤 Profile</button>
 <button class="sound" onclick="playClick(); showSounds()">🔊 Sounds</button>
 <button class="set" onclick="playClick(); showSettings()">⚙️ Settings</button>`;
}
function showSounds(){
 document.getElementById('game').innerHTML=`
 <div class="car">🔊</div><h2>Sounds</h2>
 <p class="small">Try the sounds!</p>
 <button onclick="playEngine()">🔊 Engine</button>
 <button onclick="playCrash()">💥 Crash</button>
 <button onclick="playDrift()">💨 Drift</button>
 <button onclick="playHorn()">📯 Horn</button>
 <button onclick="playCountdown()">⏱️ Countdown</button>
 <button onclick="playWin()">🏆 Win</button>
 <button onclick="playClick(); showHome()">🔙 Back</button>`;
}
function showTournament(){
 tournPlayers = [
  {name: playerName, avatar: avatar, isPlayer:true, score:0},
  {name:"AI - Turbo", avatar:"🤖", isPlayer:false, score:0},
  {name:"AI - Speed", avatar:"⚡", isPlayer:false, score:0},
  {name:"AI - Drift", avatar:"💨", isPlayer:false, score:0}
 ];
 tournRound = 1; tournMatch = 0;
 document.getElementById('game').innerHTML=`
 <div class="car">🏆</div><h2>Tournament</h2>
 <p class="small">4 Players - Semi Final + Final</p>
 <p>${tournPlayers.map(p=>`${p.avatar} ${p.name}`).join("<br>")}</p>
 <button class="tourn" onclick="playClick(); startTournament()">🚀 Start Tournament</button>
 <button onclick="playClick(); showHome()">🔙 Back</button>`;
}
function startTournament(){
 tournRound=1; tournMatch=0; playCountdown();
 setTimeout(()=>{ nextTournMatch(); }, 1500);
}
function nextTournMatch(){
 if(tournRound==1 && tournMatch>=2){
   let winners = tournPlayers.filter(p=>p.wonSemi);
   tournPlayers = winners;
   tournRound=2; tournMatch=0;
 }
 if(tournRound==2 && tournMatch>=1){
   let champ = tournPlayers[0];
   coins+=200; saveCoins();
   if(champ.isPlayer) unlock("champ");
   playWin();
   document.getElementById('game').innerHTML=`
   <div class="car">👑</div><h2 class="win">🏆 CHAMPION: ${champ.avatar} ${champ.name}!</h2>
   <p class="small">💰 Coins: ${coins} (+200) | ${avatar} ${playerName}</p>
   <button class="share" onclick="playClick(); shareScore(200,'Tournament',champ.name)">📤 Share Champion!</button>
   <button class="share" onclick="playClick(); shareWhatsApp(200,'Tournament',champ.name)">💬 Share WhatsApp</button>
   <button onclick="playClick(); showHome()">🔄 Home</button>
   <button class="tourn" onclick="playClick(); showTournament()">🏆 Play Again</button>`;
   return;
 }
 let pA = tournPlayers[tournMatch*2];
 let pB = tournPlayers[tournMatch*2+1];
 let roundName = tournRound==1 ? "Semi-Final " + (tournMatch+1) : "FINAL";
 document.getElementById('game').innerHTML=`
 <div class="car">🏆</div><h2>${roundName}</h2>
 <p class="small">${pA.avatar} ${pA.name} VS ${pB.avatar} ${pB.name}</p>
 <p>⚡ Choose your move!</p>
 <button onclick="playClick(); tournResult('win')">A - Brake late 🔥</button>
 <button onclick="playClick(); tournResult('safe')">B - Safe ✅</button>
 <button onclick="playClick(); tournResult('drift')">C - Drift 💨</button>`;
}
function tournResult(r){
 let pA = tournPlayers[tournMatch*2];
 let pB = tournPlayers[tournMatch*2+1];
 let playerScore = r=='win' ? 100 : r=='drift' ? 50 : 20;
 let scoreA = pA.isPlayer ? playerScore : Math.floor(Math.random()*100)+20;
 let scoreB = pB.isPlayer ? playerScore : Math.floor(Math.random()*100)+20;
 let winner = scoreA > scoreB ? pA : pB;
 winner.wonSemi = true;
 if(tournRound==1){
   let loser = scoreA > scoreB ? pB : pA;
   loser.wonSemi = false;
 }
 if(r=='win') playWin(); else if(r=='drift') playDrift(); else playCrash();
 tournMatch++;
 setTimeout(()=>{ nextTournMatch(); }, 800);
}
function showProfile(){
 let best = leaderboard.length ? Math.max(...leaderboard.map(x=>x.score)) : 0;
 let races = leaderboard.length;
 document.getElementById('game').innerHTML=`
 <div class="car">${avatar}</div><h2>${playerName}</h2>
 <p class="small">💰 Coins: ${coins} | 🏆 Best Score: ${best} | 🏁 Races: ${races}</p>
 <p><b>Choose Avatar:</b></p>
 <div>${avatars.map(a=>`<span class="avatar ${a==avatar?'selected':''}" onclick="playClick(); avatar='${a}'; try{localStorage.setItem('yegs_avatar',avatar)}catch(e){}; showProfile()">${a}</span>`).join("")}</div>
 <p><b>Change Name:</b></p>
 <input id="newName" placeholder="New name" value="${playerName}">
 <button class="login" onclick="playClick(); let n=document.getElementById('newName').value.trim(); if(n){playerName=n; try{localStorage.setItem('yegs_player',n)}catch(e){}; showProfile();}">✅ Save Name</button>
 <button class="share" onclick="playClick(); shareScore(best,'Profile',playerName)">📤 Share Profile</button>
 <button onclick="playClick(); showHome()">🔙 Back</button>`;
}
function unlock(id){
 let a=achievements.find(x=>x.id==id);
 if(a && !a.unlocked){ a.unlocked=true; try{ localStorage.setItem('yegs_ach', JSON.stringify(achievements.filter(x=>x.unlocked).map(x=>x.id))); }catch(e){} playWin(); alert("🏆 Achievement Unlocked: " + a.icon + " " + a.name + "!"); }
}
function checkAchievements(){
 unlock("first");
 if(score>=100) unlock("winner");
 if(score>=200) unlock("legend");
 if(timer<10 && timer>0) unlock("speed");
 if(ownedCars.length>=3) unlock("collector");
 if(coins>=500) unlock("rich");
 if(level==3) unlock("level3");
}
function getDaily(){
 try{ return JSON.parse(localStorage.getItem('yegs_daily')||'{"last":0,"streak":0}'); }catch(e){ return {last:0, streak:0}; }
}
function showDaily(){
 let d = getDaily();
 let today = new Date().toDateString();
 let 
