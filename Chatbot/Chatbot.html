<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Safe Travels — Rule-based Chatbot</title>
<style>
  :root{
    --bg:#0f1724; --card:#0b1220; --accent:#00b4d8; --muted:#9aa9b7;
    --glass: rgba(255,255,255,0.03);
    font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
  }
  *{box-sizing:border-box}
  body{margin:0; background:linear-gradient(180deg,#071021,#081424); color:#e6f2f8; min-height:100vh; display:flex; align-items:stretch; padding:18px;}
  .app{width:100%; max-width:1200px; margin:0 auto; display:grid; grid-template-columns:340px 1fr; gap:18px;}
  .panel{background:var(--card); border-radius:14px; padding:14px; box-shadow: 0 6px 20px rgba(0,0,0,0.6);}
  .left{display:flex; flex-direction:column; gap:12px;}
  h2{margin:0 0 6px 0; font-size:16px}
  small{color:var(--muted)}
  .section{background:var(--glass); padding:10px; border-radius:10px}
  .contacts-list, .geofence-list, .logs-list{max-height:280px; overflow:auto; margin-top:8px; display:flex; flex-direction:column; gap:8px;}
  .contact, .geofence, .log{background:rgba(255,255,255,0.02); padding:10px; border-radius:8px; display:flex; justify-content:space-between; align-items:center; gap:8px;}
  .btn{background:linear-gradient(90deg,var(--accent),#0077b6); border:none; color:#02121a; padding:8px 10px; border-radius:8px; cursor:pointer; font-weight:600}
  .btn.ghost{background:transparent; border:1px solid rgba(255,255,255,0.06); color:var(--muted)}
  .main{display:flex; flex-direction:column; gap:12px;}
  .chat-area{display:flex; flex-direction:column; height:66vh; border-radius:12px; overflow:hidden;}
  .chat-window{flex:1; padding:16px; background:linear-gradient(180deg, rgba(255,255,255,0.02), transparent);}
  .composer{display:flex; gap:8px; padding:12px; background:rgba(0,0,0,0.08); align-items:center;}
  .input{flex:1; padding:10px 12px; border-radius:10px; border:1px solid rgba(255,255,255,0.04); background:transparent; color:inherit}
  .msg{max-width:78%; padding:10px 12px; border-radius:12px; margin-bottom:10px; box-shadow: 0 6px 18px rgba(0,0,0,0.4);}
  .msg.bot{background:linear-gradient(180deg,#072634,#06323d); align-self:flex-start; color:#d6f6ff}
  .msg.user{background:linear-gradient(180deg,#05213a,#012135); align-self:flex-end; color:#bfe8ff}
  .meta{font-size:11px; color:var(--muted); margin-top:6px}
  .actions{display:flex; gap:8px; margin-top:8px; flex-wrap:wrap}
  .small{font-size:13px; padding:6px 8px; border-radius:8px}
  .panic{background:linear-gradient(90deg,#ff6b6b,#ff3b3b); color:#fff; padding:10px 14px; border-radius:12px; font-weight:700; box-shadow:0 6px 20px rgba(255,70,70,0.18)}
  footer small{color:var(--muted)}
  label{font-size:13px; color:var(--muted)}
  input[type="number"], input[type="text"], input[type="tel"], select, textarea{width:100%; padding:8px; border-radius:8px; background:transparent; border:1px solid rgba(255,255,255,0.04); color:inherit}
  .row{display:flex; gap:8px}
  .col{flex:1}
  .hint{font-size:12px; color:var(--muted)}
  .hidden{display:none}
  .topbar{display:flex; justify-content:space-between; align-items:center; gap:8px; margin-bottom:8px}
  .map-link{font-size:13px; color:#bdefff; text-decoration:underline}
</style>
</head>
<body>
<div class="app">
  <aside class="panel left" aria-label="Controls">
    <div class="topbar">
      <div>
        <h2>Safe Travels — Controls</h2>
        <small>Rule-based safety assistant</small>
      </div>
      <button id="panicQuick" class="panic" title="Hold 1.5s for silent SOS">PANIC</button>
    </div>

    <div class="section">
      <strong>Contacts</strong>
      <div style="margin-top:8px;">
        <small>Emergency contacts (click to Call / SMS / Email). Add your own.</small>
      </div>
      <div class="contacts-list" id="contactsList"></div>

      <div style="display:flex; gap:8px; margin-top:8px;">
        <button class="btn" id="addContactBtn">+ Add</button>
        <button class="btn ghost" id="importSampleBtn">Import sample</button>
      </div>
    </div>

    <div class="section">
      <strong>Geofences</strong>
      <div class="geofence-list" id="geofenceList"></div>
      <div style="margin-top:8px;">
        <button class="btn" id="addGeoBtn">+ Add geofence</button>
        <button class="btn ghost" id="toggleWatchBtn">Start watch</button>
      </div>
      <div class="hint" style="margin-top:8px">Auto-alert on enter can be configured for each geofence.</div>
    </div>

    <div class="section">
      <strong>Evidence</strong>
      <div style="margin-top:8px">
        <input id="evidenceFile" type="file" />
        <div class="hint" id="evidenceHash">No evidence hashed yet.</div>
        <div style="margin-top:8px">
          <button class="btn ghost" id="downloadEvidenceBtn">Download last evidence</button>
        </div>
      </div>
    </div>

    <div class="section">
      <strong>Logs</strong>
      <div class="logs-list" id="logsList"></div>
      <div style="margin-top:8px"><button class="btn" id="exportLogsBtn">Export logs</button></div>
    </div>

  </aside>

  <main class="panel main" aria-label="Chat main">
    <header>
      <h2>Chat</h2>
      <small>Type or use voice (browser permitting). The bot is rule-based but designed for emergency escalation.</small>
    </header>

    <div class="chat-area">
      <div id="chatWindow" class="chat-window"></div>

      <div class="composer">
        <input id="userInput" class="input" placeholder="Say something — e.g., 'I need help', 'I'm being followed', 'add contact'..." />
        <button id="sendBtn" class="btn">Send</button>
        <button id="voiceBtn" class="btn ghost">🎤</button>
        <button id="helpBtn" class="btn ghost">Quick help</button>
      </div>
    </div>

    <footer style="margin-top:6px"><small>Tip: Try saying "sos", "help", "attack", or press PANIC. Replace sample contacts with real numbers. For automatic SMS/email delivery integrate a backend (notes below).</small></footer>
  </main>
</div>

<!-- Modal / lightweight panels -->
<div id="modalRoot" class="hidden"></div>

<script>
/* ===========================
   Simple rule-based Safe Travels chatbot
   - Single-file demo app (client-side)
   - Replace sample contacts & configure backend to enable automatic dispatch
   =========================== */

/* ---------- Utilities ---------- */
const byId = id => document.getElementById(id);
const nowISO = () => (new Date()).toISOString();
const speak = (text) => {
  if(!window.speechSynthesis) return;
  const ut = new SpeechSynthesisUtterance(text);
  ut.lang = 'en-US';
  speechSynthesis.cancel(); // interrupt previous
  speechSynthesis.speak(ut);
};
const hexFromBuffer = buf => Array.from(new Uint8Array(buf)).map(b=>b.toString(16).padStart(2,'0')).join('');

/* ---------- Storage keys ---------- */
const STORAGE = {
  CONTACTS: 'safe_contacts_v1',
  GEOFENCES: 'safe_geofences_v1',
  LOGS: 'safe_logs_v1',
  SETTINGS: 'safe_settings_v1',
  LAST_EVIDENCE: 'safe_last_evidence_v1'
};

/* ---------- Default samples (replace them!) ---------- */
const SAMPLE_CONTACTS = [
  {id:crypto.randomUUID(), name:'Local Police', phone:'112', email:'police@example.com', priority:1},
  {id:crypto.randomUUID(), name:'Ambulance', phone:'102', email:'ambulance@example.com', priority:1},
  {id:crypto.randomUUID(), name:'Consulate / Embassy', phone:'', email:'embassy@example.com', priority:2}
];

/* ---------- App state ---------- */
let contacts = load(STORAGE.CONTACTS) || [];
let geofences = load(STORAGE.GEOFENCES) || [];
let logs = load(STORAGE.LOGS) || [];
let lastEvidence = load(STORAGE.LAST_EVIDENCE) || null;
let watchId = null;
let speechRec = null;
let quickPanicPresses = 0;

/* ---------- Chat UI helpers ---------- */
const chatWin = byId('chatWindow');
function addMessage(who, text, opts={}){
  const m = document.createElement('div');
  m.className = 'msg ' + (who==='user'?'user':'bot');
  m.innerHTML = `<div>${text}</div>`;
  if(opts.meta) {
    const meta = document.createElement('div');
    meta.className = 'meta';
    meta.textContent = opts.meta;
    m.appendChild(meta);
  }
  if(opts.actions){
    const actions = document.createElement('div');
    actions.className = 'actions';
    opts.actions.forEach(a=>{
      const b = document.createElement('button');
      b.className = 'small';
      b.textContent = a.label;
      b.onclick = a.onClick;
      actions.appendChild(b);
    });
    m.appendChild(actions);
  }
  chatWin.appendChild(m);
  chatWin.scrollTop = chatWin.scrollHeight;
}

/* ---------- Logging ---------- */
function logEvent(type, detail){
  const entry = {id:crypto.randomUUID(), time:nowISO(), type, detail};
  logs.unshift(entry);
  save(STORAGE.LOGS, logs);
  renderLogs();
}

/* ---------- Persistence helpers ---------- */
function save(key, data){ localStorage.setItem(key, JSON.stringify(data)); }
function load(key){ try{ const v=localStorage.getItem(key); return v?JSON.parse(v):null }catch(e){return null} }

/* ---------- Contacts UI ---------- */
const contactsList = byId('contactsList');
function renderContacts(){
  contactsList.innerHTML = '';
  if(!contacts.length) contactsList.innerHTML = '<div class="hint">No contacts yet. Click "Add".</div>';
  contacts.forEach(c=>{
    const el = document.createElement('div');
    el.className='contact';
    el.innerHTML = `<div>
        <strong>${escapeHtml(c.name)}</strong><div class="hint">${c.phone || 'no phone'} • ${c.email || 'no email'}</div>
      </div>`;
    const actions = document.createElement('div');
    actions.style.display='flex'; actions.style.gap='6px';
    if(c.phone){
      const call = document.createElement('button'); call.className='small'; call.textContent='Call';
      call.onclick = ()=> location.href = `tel:${c.phone}`;
      const sms = document.createElement('button'); sms.className='small'; sms.textContent='SMS';
      sms.onclick = ()=> openSms(c.phone, defaultSosMessage());
      actions.append(call,sms);
    }
    if(c.email){
      const mail = document.createElement('button'); mail.className='small'; mail.textContent='Email';
      mail.onclick = ()=> location.href = `mailto:${encodeURIComponent(c.email)}?subject=${encodeURIComponent('SOS – Need help')}&body=${encodeURIComponent(defaultSosMessage())}`;
      actions.appendChild(mail);
    }
    const edit = document.createElement('button'); edit.className='small'; edit.textContent='Edit';
    edit.onclick = ()=> openContactEditor(c);
    const del = document.createElement('button'); del.className='small ghost'; del.textContent='Delete';
    del.onclick = ()=> { contacts = contacts.filter(x=>x.id!==c.id); save(STORAGE.CONTACTS, contacts); renderContacts(); logEvent('contact.delete', c); };
    actions.append(edit,del);
    el.appendChild(actions);
    contactsList.appendChild(el);
  });
}

/* ---------- Geofence UI ---------- */
const geofenceList = byId('geofenceList');
function renderGeofences(){
  geofenceList.innerHTML = '';
  if(!geofences.length) geofenceList.innerHTML = '<div class="hint">No geofences. Add one to auto-alert when entering a risky area.</div>';
  geofences.forEach(g=>{
    const el = document.createElement('div'); el.className='geofence';
    el.innerHTML = `<div><strong>${escapeHtml(g.name)}</strong><div class="hint">${g.lat.toFixed(5)}, ${g.lng.toFixed(5)} • r=${g.radius}m</div></div>`;
    const actions = document.createElement('div');
    const del = document.createElement('button'); del.className='small ghost'; del.textContent='Delete';
    del.onclick = ()=> { geofences = geofences.filter(x=>x.id!==g.id); save(STORAGE.GEOFENCES, geofences); renderGeofences(); logEvent('geofence.delete', g); };
    const toggle = document.createElement('button'); toggle.className='small'; toggle.textContent = g.auto?'AutoOn':'AutoOff';
    toggle.onclick = ()=> { g.auto = !g.auto; save(STORAGE.GEOFENCES, geofences); renderGeofences(); };
    actions.append(toggle, del);
    el.appendChild(actions);
    geofenceList.appendChild(el);
  });
}

/* ---------- Logs UI ---------- */
const logsList = byId('logsList');
function renderLogs(){
  logsList.innerHTML = '';
  if(!logs.length) logsList.innerHTML = '<div class="hint">No logs yet.</div>';
  logs.slice(0,40).forEach(l=>{
    const el = document.createElement('div'); el.className='log';
    el.innerHTML = `<div><div style="font-weight:600">${escapeHtml(l.type)}</div><div class="hint">${escapeHtml(l.detail?.message||JSON.stringify(l.detail||{}))}</div></div><div class="hint">${new Date(l.time).toLocaleString()}</div>`;
    logsList.appendChild(el);
  });
}

/* ---------- Evidence hashing ---------- */
const evidenceFile = byId('evidenceFile');
const evidenceHashLabel = byId('evidenceHash');
const downloadEvidenceBtn = byId('downloadEvidenceBtn');

evidenceFile.addEventListener('change', async (ev)=>{
  const f = ev.target.files[0];
  if(!f) return;
  evidenceHashLabel.textContent = 'Calculating SHA-256...';
  try{
    const ab = await f.arrayBuffer();
    const digest = await crypto.subtle.digest('SHA-256', ab);
    const hex = hexFromBuffer(digest);
    lastEvidence = {time: nowISO(), name: f.name, size: f.size, hash: hex};
    save(STORAGE.LAST_EVIDENCE, lastEvidence);
    evidenceHashLabel.textContent = `Hashed: ${hex} (${f.name})`;
    logEvent('evidence.add', {name:f.name, hash:hex});
  }catch(e){
    evidenceHashLabel.textContent = 'Error hashing';
    console.error(e);
  }
});

downloadEvidenceBtn.addEventListener('click', ()=>{
  if(!lastEvidence) return alert('No evidence recorded yet.');
  downloadJson(`evidence-${lastEvidence.time}.json`, lastEvidence);
});

/* ---------- Helpers: download json / escape ---------- */
function downloadJson(filename, obj){
  const blob = new Blob([JSON.stringify(obj, null, 2)], {type:'application/json'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url; a.download = filename; document.body.appendChild(a); a.click(); a.remove();
  setTimeout(()=>URL.revokeObjectURL(url), 2000);
}
function escapeHtml(s){ return String(s).replaceAll('&','&amp;').replaceAll('<','&lt;').replaceAll('>','&gt;'); }

/* ---------- Chat rule engine ---------- */
const RULES = [
  {name:'greeting', re:/\b(hi|hello|hey)\b/i, action: (t)=>basicReply("Hello — I'm SafeTravels. If you're in danger type 'sos' or press PANIC. I can help call or SMS your emergency contacts.")},
  {name:'thanks', re:/\b(thanks|thank you)\b/i, action: (t)=>basicReply("You're welcome — stay safe!")},
  {name:'emergencyKeywords', re:/\b(sos|help|emergency|attack|being followed|danger|i'm being attacked|i'm in danger|please help)\b/i, action: (t)=>emergencyDialog(t)},
  {name:'addContact', re:/\b(add contact|new contact|save contact)\b/i, action: (t)=> openContactEditor()},
  {name:'evidence', re:/\b(evidence|hash|hash file|upload proof)\b/i, action: (t)=> { basicReply("Use the Evidence panel to upload a photo or file. I'll compute a SHA-256 hash for tamper-aware verification."); showPanel('evidence'); }},
  {name:'geofence', re:/\b(geofence|danger zone|zone)\b/i, action: (t)=> { basicReply("Open the Geofences panel to add areas to watch. You can enable auto-alert on enter."); showPanel('geofence'); }},
  {name:'unknown', re:/.*/i, action: (t)=>basicReply("I can help with emergencies (say 'sos'), add contacts, track geofences, and hash evidence. Try 'add contact' or 'I need help'.")}
];

function evaluateRules(text){
  for(const r of RULES){
    if(r.re.test(text)) { r.action(text); return; }
  }
}

/* ---------- Chat actions ---------- */
function basicReply(message){
  addMessage('bot', message, {meta:'SafeTravels'});
  speak(message);
  logEvent('bot.reply', {message});
}

/* Emergency dialog flow */
function emergencyDialog(text){
  addMessage('bot', "I detect a possible emergency. Are you in immediate danger?", {
    actions:[
      {label:'Yes — send SOS', onClick: ()=> openSosPrompt({implicitReason:text})},
      {label:'No — need advice', onClick: ()=> basicReply("If not immediate danger, consider moving to a safe public place and calling local authorities. I can still send alerts to your contacts.")},
      {label:'Call Police', onClick: ()=> { const police = contacts.find(c=>/police/i.test(c.name)) || contacts[0]; if(police && police.phone) location.href=`tel:${police.phone}`; else alert('No police contact found — add one.');}}
    ]
  });
  speak('I detected the word help. Do you want me to send an SOS?');
  logEvent('emergency.detect', {text});
}

/* Build default SOS message */
function defaultSosMessage(customNote){
  const note = customNote ? `\nNote: ${customNote}` : '';
  return `SOS — I need immediate assistance.\nTime: ${new Date().toLocaleString()}\n${getLocationLinkSync() || 'Location unavailable'}${note}\nSent via SafeTravels.`;
}

/* Get last known coords synchronously if we stored them; otherwise return placeholder */
function getLocationLinkSync(){
  const lat = load('safe_last_lat');
  const lng = load('safe_last_lng');
  if(lat && lng) return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`;
  return null;
}

/* Open SMS with a prepared message (mobile) */
function openSms(phone, body){
  const encoded = encodeURIComponent(body);
  // sms: format differs across platforms; this is best-effort
  location.href = `sms:${phone}?body=${encoded}`;
}

/* ---------- SOS prompt UI (modal) ---------- */
function openSosPrompt({implicitReason} = {}){
  const modal = createModal('Send SOS', `
    <div style="display:flex;flex-direction:column;gap:8px">
      <label>Select contacts to notify:</label>
      <div id="modalContacts" style="display:flex;flex-direction:column;gap:6px;max-height:180px;overflow:auto"></div>
      <label>Include note (optional)</label>
      <textarea id="sosNote" rows="2" placeholder="Short message...">${implicitReason||''}</textarea>
      <div style="display:flex;gap:8px;align-items:center">
        <label><input id="silentToggle" type="checkbox" /> Silent mode (prepare SMS / email links)</label>
      </div>
      <div style="display:flex;gap:8px;justify-content:flex-end;margin-top:8px">
        <button id="cancelSos" class="btn ghost">Cancel</button>
        <button id="sendSosBtn" class="btn">Send SOS</button>
      </div>
    </div>
  `);

  const modalContacts = modal.querySelector('#modalContacts');
  contacts.forEach(c=>{
    const id = c.id;
    const div = document.createElement('div');
    div.style.display='flex'; div.style.justifyContent='space-between'; div.style.alignItems='center';
    div.innerHTML = `<div><strong>${escapeHtml(c.name)}</strong><div class="hint">${c.phone||'no phone'} • ${c.email||'no email'}</div></div>`;
    const chk = document.createElement('input'); chk.type='checkbox'; chk.checked=true; chk.dataset.cid = id;
    div.appendChild(chk);
    modalContacts.appendChild(div);
  });

  modal.querySelector('#cancelSos').onclick = ()=> closeModal(modal);
  modal.querySelector('#sendSosBtn').onclick = async ()=>{
    const note = modal.querySelector('#sosNote').value;
    const silent = modal.querySelector('#silentToggle').checked;
    const selectedIds = Array.from(modalContacts.querySelectorAll('input[type=checkbox]')).filter(i=>i.checked).map(i=>i.dataset.cid);
    const selected = contacts.filter(c=>selectedIds.includes(c.id));
    closeModal(modal);
    await sendSOS(selected, {note, silent});
  };
}

/* ---------- SOS sending flow ---------- */
async function sendSOS(targetContacts, opts={note:'', silent:true}){
  addMessage('bot', 'Preparing SOS — acquiring location...');
  speak('Preparing SOS message and attempting to get your location.');
  // try to get location
  try{
    const pos = await getCurrentPositionPromise({enableHighAccuracy:true,timeout:8000});
    save('safe_last_lat', pos.coords.latitude);
    save('safe_last_lng', pos.coords.longitude);
    const mapLink = `https://www.google.com/maps/search/?api=1&query=${pos.coords.latitude},${pos.coords.longitude}`;
    const message = `SOS — I need immediate assistance.\nTime: ${new Date().toLocaleString()}\nLocation: ${mapLink}\nNote: ${opts.note || ''}\nSent via SafeTravels.`;
    addMessage('bot', `Location acquired: <a class="map-link" href="${mapLink}" target="_blank">Open map</a>`);
    logEvent('sos.prepare', {contacts:targetContacts.map(c=>c.name), note:opts.note, coords:pos.coords});
    // present actionable buttons
    const actions = [];
    targetContacts.forEach(c=>{
      if(c.phone){
        actions.push({label:`Call ${c.name}`, onClick:()=> location.href=`tel:${c.phone}`});
        actions.push({label:`SMS ${c.name}`, onClick:()=> openSms(c.phone, message)});
      }
      if(c.email) actions.push({label:`Email ${c.name}`, onClick:()=> location.href = `mailto:${encodeURIComponent(c.email)}?subject=${encodeURIComponent('SOS – Need help')}&body=${encodeURIComponent(message)}`});
    });
    actions.push({label:'Copy message', onClick:()=> { navigator.clipboard.writeText(message); alert('Copied SOS message to clipboard'); }});
    actions.push({label:'Download SOS package', onClick:()=> {
      const pkg = {time:nowISO(), coords:pos.coords, message, evidence:lastEvidence};
      downloadJson(`sos-${nowISO()}.json`, pkg);
      logEvent('sos.export', pkg);
    }});
    addMessage('bot', 'SOS ready. Use the actions below to notify your contacts (or integrate a backend to send automatically).', {actions});
    speak('SOS prepared. Choose a way to notify your contacts.');
    // Optionally: if a backend url is set in settings, POST the payload automatically. See deployment notes below.
  }catch(err){
    console.warn('Location failed:', err);
    const message = `SOS — I need immediate assistance.\nTime: ${new Date().toLocaleString()}\nLocation: unavailable\nNote: ${opts.note || ''}\nSent via SafeTravels.`;
    addMessage('bot', 'Could not get precise location. Use the actions below to notify contacts.', {
      actions: [
        ...targetContacts.flatMap(c => {
          const arr=[];
          if(c.phone) arr.push({label:`Call ${c.name}`, onClick:()=> location.href=`tel:${c.phone}`}, {label:`SMS ${c.name}`, onClick:()=> openSms(c.phone, message)});
          if(c.email) arr.push({label:`Email ${c.name}`, onClick:()=> location.href=`mailto:${encodeURIComponent(c.email)}?subject=${encodeURIComponent('SOS – Need help')}&body=${encodeURIComponent(message)}`});
          return arr;
        }),
        {label:'Copy message', onClick:()=> { navigator.clipboard.writeText(message); alert('Copied SOS message'); }},
        {label:'Download SOS package', onClick:()=> downloadJson(`sos-${nowISO()}.json`, {time:nowISO(), message, evidence:lastEvidence})}
      ]
    });
    speak('Could not determine location. You can still call or message your contacts.');
    logEvent('sos.location_failed', {error: (err && err.message)||String(err)});
  }
}

/* ---------- Geofence watch ---------- */
function startWatchPosition(){
  if(!navigator.geolocation) return alert('Geolocation not supported in this browser.');
  if(watchId) return;
  watchId = navigator.geolocation.watchPosition(pos=>{
    save('safe_last_lat', pos.coords.latitude);
    save('safe_last_lng', pos.coords.longitude);
    checkGeofencesOnPosition(pos);
  }, err=>{
    console.warn('watchPos error', err);
  }, {enableHighAccuracy:true, maximumAge:5000, timeout:10000});
  byId('toggleWatchBtn').textContent = 'Stop watch';
  logEvent('watch.start', {});
}
function stopWatchPosition(){
  if(!watchId) return;
  navigator.geolocation.clearWatch(watchId);
  watchId = null;
  byId('toggleWatchBtn').textContent = 'Start watch';
  logEvent('watch.stop', {});
}
function checkGeofencesOnPosition(pos){
  const lat = pos.coords.latitude, lng = pos.coords.longitude;
  geofences.forEach(g=>{
    const d = distanceBetween(lat,lng,g.lat,g.lng);
    if(d <= g.radius){
      // Entered geofence
      logEvent('geofence.enter', {name:g.name, distance:d});
      addMessage('bot', `Entered geofence "${g.name}". Distance ${Math.round(d)} m.`);
      if(g.auto){
        // auto-alert: offer to send SOS
        addMessage('bot', `This geofence is flagged auto-alert. Do you want to send SOS?`, {
          actions:[
            {label:'Send SOS now', onClick:()=> openSosPrompt({implicitReason:`Auto-alert: entered ${g.name}`})},
            {label:'Dismiss', onClick:()=> {}}
          ]
        });
        speak(`You entered a flagged zone: ${g.name}. Do you want to send an SOS?`);
      }
    }
  });
}

/* ---------- Utilities: coords distance ---------- */
function distanceBetween(lat1,lon1,lat2,lon2){
  // haversine (meters)
  const R = 6371000;
  const toRad = v => v*Math.PI/180;
  const dLat = toRad(lat2-lat1), dLon = toRad(lon2-lon1);
  const a = Math.sin(dLat/2)**2 + Math.cos(toRad(lat1))*Math.cos(toRad(lat2))*Math.sin(dLon/2)**2;
  const c = 2*Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
  return R*c;
}

/* ---------- Modals / panels ---------- */
function createModal(title, innerHtml){
  const root = document.createElement('div');
  root.style.position='fixed'; root.style.inset='0'; root.style.display='flex'; root.style.alignItems='center'; root.style.justifyContent='center';
  root.style.background='rgba(0,0,0,0.45)'; root.style.zIndex=9999;
  const card = document.createElement('div');
  card.style.background='#02121a'; card.style.padding='16px'; card.style.borderRadius='12px'; card.style.width='min(720px,96%)';
  card.innerHTML = `<h3 style="margin:0 0 8px 0">${escapeHtml(title)}</h3>${innerHtml}`;
  const close = ()=> { root.remove(); };
  root.appendChild(card);
  document.body.appendChild(root);
  root.addEventListener('click', (e)=>{ if(e.target===root) close(); });
  root.close = close;
  return root;
}
function closeModal(m){ if(m && m.close) m.close(); }
function openContactEditor(existing){
  const e = existing || {id:crypto.randomUUID(), name:'', phone:'', email:''};
  const modal = createModal(existing? 'Edit contact':'Add contact', `
    <div style="display:flex;flex-direction:column;gap:8px">
      <label>Name<input id="ctName" type="text" value="${escapeHtml(e.name)}" /></label>
      <label>Phone<input id="ctPhone" type="tel" value="${escapeHtml(e.phone)}" /></label>
      <label>Email<input id="ctEmail" type="text" value="${escapeHtml(e.email)}" /></label>
      <div style="display:flex;gap:8px;justify-content:flex-end">
        <button id="cancelCt" class="btn ghost">Cancel</button>
        <button id="saveCt" class="btn">Save</button>
      </div>
    </div>
  `);
  modal.querySelector('#cancelCt').onclick = ()=> closeModal(modal);
  modal.querySelector('#saveCt').onclick = ()=>{
    const n = modal.querySelector('#ctName').value.trim();
    const p = modal.querySelector('#ctPhone').value.trim();
    const em = modal.querySelector('#ctEmail').value.trim();
    if(!n) return alert('Name required.');
    e.name = n; e.phone = p; e.email = em;
    // upsert
    const idx = contacts.findIndex(x=>x.id===e.id);
    if(idx>=0) contacts[idx] = e; else contacts.unshift(e);
    save(STORAGE.CONTACTS, contacts);
    renderContacts();
    closeModal(modal);
    logEvent(existing ? 'contact.update':'contact.add', e);
  };
}
function createGeofenceEditor(){
  const modal = createModal('Add Geofence', `
    <div style="display:flex;flex-direction:column;gap:8px">
      <label>Name<input id="gfName" type="text" /></label>
      <div class="row">
        <div class="col"><label>Latitude<input id="gfLat" type="number" step="any" /></label></div>
        <div class="col"><label>Longitude<input id="gfLng" type="number" step="any" /></label></div>
      </div>
      <label>Radius (meters)<input id="gfRad" type="number" value="200" /></label>
      <label><input id="gfAuto" type="checkbox" /> Auto-alert on enter</label>
      <div style="display:flex;gap:8px;justify-content:flex-end">
        <button id="cancelGf" class="btn ghost">Cancel</button>
        <button id="saveGf" class="btn">Save</button>
      </div>
    </div>
  `);
  modal.querySelector('#cancelGf').onclick = ()=> closeModal(modal);
  modal.querySelector('#saveGf').onclick = ()=>{
    const name = modal.querySelector('#gfName').value.trim();
    const lat = parseFloat(modal.querySelector('#gfLat').value);
    const lng = parseFloat(modal.querySelector('#gfLng').value);
    const rad = parseFloat(modal.querySelector('#gfRad').value);
    const auto = modal.querySelector('#gfAuto').checked;
    if(!name || isNaN(lat) || isNaN(lng) || isNaN(rad)) return alert('Fill all fields');
    geofences.unshift({id:crypto.randomUUID(), name, lat, lng, radius:rad, auto});
    save(STORAGE.GEOFENCES, geofences);
    renderGeofences();
    closeModal(modal);
    logEvent('geofence.add', {name, lat, lng, rad, auto});
  };
}

/* ---------- Quick UI helpers ---------- */
function showPanel(name){
  if(name==='evidence') evidenceFile.focus();
  if(name==='geofence') createGeofenceEditor();
}

/* ---------- Small helpers ---------- */
function openModalHtml(html){ return createModal('Info', html); }

/* ---------- Simple speech recognition toggle ---------- */
function toggleSpeechRec(){
  if(!('webkitSpeechRecognition' in window || 'SpeechRecognition' in window)){
    return alert('Speech recognition not supported in this browser.');
  }
  const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
  if(!speechRec){
    speechRec = new SR();
    speechRec.lang='en-US';
    speechRec.interimResults = false;
    speechRec.onresult = (e)=> {
      const t = e.results[0][0].transcript;
      byId('userInput').value = t;
      handleUserInput();
      stopSpeechRec();
    };
    speechRec.onerror = (e)=> { console.warn('sr err',e); stopSpeechRec(); };
    speechRec.onend = ()=> { stopSpeechRec(); };
    speechRec.start();
    byId('voiceBtn').textContent = '🎙️ ON';
  } else {
    stopSpeechRec();
  }
}
function stopSpeechRec(){ if(!speechRec) return; try{ speechRec.stop(); }catch(e){} speechRec=null; byId('voiceBtn').textContent='🎤'; }

/* ---------- Helpers: getCurrentPosition as promise ---------- */
function getCurrentPositionPromise(options){
  return new Promise((resolve, reject)=>{
    if(!navigator.geolocation) return reject(new Error('Geolocation not supported'));
    navigator.geolocation.getCurrentPosition(resolve, reject, options);
  });
}

/* ---------- Basic UI wiring ---------- */
byId('sendBtn').onclick = handleUserInput;
byId('voiceBtn').onclick = toggleSpeechRec;
byId('helpBtn').onclick = ()=> basicReply("I can: send SOS, call contacts, hash evidence, watch geofences. Say 'add contact' or 'I need help'.");

byId('addContactBtn').onclick = ()=> openContactEditor();
byId('importSampleBtn').onclick = ()=> { contacts = SAMPLE_CONTACTS.slice(); save(STORAGE.CONTACTS, contacts); renderContacts(); logEvent('contacts.import_sample', {}); };
byId('addGeoBtn').onclick = ()=> createGeofenceEditor();
byId('toggleWatchBtn').onclick = ()=> { if(watchId) stopWatchPosition(); else startWatchPosition(); };
byId('exportLogsBtn').onclick = ()=> downloadJson('safe-travels-logs.json', logs);

/* Quick panic behavior: hold or triple key press */
const panicBtn = byId('panicQuick');
let panicTimeout = null;
panicBtn.addEventListener('mousedown', ()=>{ panicTimeout = setTimeout(()=>{ // hold 1.5s triggers silent SOS
  addMessage('bot', 'Quick panic (hold) detected — creating silent SOS...');
  openSosPrompt({implicitReason:'Panic button (hold)'}); }, 1500); });
panicBtn.addEventListener('mouseup', ()=>{ clearTimeout(panicTimeout); });
document.addEventListener('keydown', (e)=>{
  if(e.key.toLowerCase()==='p'){ quickPanicPresses++; setTimeout(()=> quickPanicPresses = Math.max(0, quickPanicPresses-1), 2000); if(quickPanicPresses>=3){ quickPanicPresses=0; addMessage('bot','Triple P detected — Quick SOS'); openSosPrompt({implicitReason:'Quick key SOS (PPP)'}); }}});
/* Also detect ESC x3 as silent trigger */
let escCount = 0; document.addEventListener('keydown', (e)=>{ if(e.key==='Escape'){ escCount++; setTimeout(()=> escCount = Math.max(0, escCount-1), 2000); if(escCount>=3){ escCount=0; openSosPrompt({implicitReason:'Quick key SOS (Esc x3)'}); } }});

/* ---------- Input handler ---------- */
function handleUserInput(){
  const el = byId('userInput');
  const text = el.value.trim();
  if(!text) return;
  addMessage('user', escapeHtml(text));
  el.value = '';
  evaluateRules(text);
}

/* ---------- Small helpers for sample default message in contacts/actions ---------- */
function defaultSosMessage(){
  return `SOS — Need immediate help. Time: ${new Date().toLocaleString()}. Location: ${getLocationLinkSync() || 'unknown'}. Sent via SafeTravels.`;
}

/* ---------- Boot & render ---------- */
function boot(){
  contacts = load(STORAGE.CONTACTS) || [];
  geofences = load(STORAGE.GEOFENCES) || [];
  logs = load(STORAGE.LOGS) || [];
  lastEvidence = load(STORAGE.LAST_EVIDENCE) || null;
  renderContacts(); renderGeofences(); renderLogs();
  // boot greeting
  addMessage('bot', 'Hello — SafeTravels is active. Type "sos" if you need help or press PANIC.', {meta:'system'});
  speak('Safe Travels is ready. If you need help type help or press panic.');
}
boot();

/* ---------- Small safety & deployment notes displayed inline ---------- */
addMessage('bot', 'Notes: This demo prepares SMS/email links and packages. To automatically dispatch SMS or email without user interaction, connect a backend (e.g., Twilio) and POST the SOS packages to it. See below for integration hints.', {meta:'system'});

/* ---------- Utility functions at bottom (exposed if needed) ---------- */
function saveLastLocation(lat,lng){ save('safe_last_lat', lat); save('safe_last_lng', lng); }
function saveContactsToStorage(){ save(STORAGE.CONTACTS, contacts); renderContacts(); }
function saveGeofencesToStorage(){ save(STORAGE.GEOFENCES, geofences); renderGeofences(); }

/* ---------- Helpers to show panels quickly ---------- */
function showPanel(name){
  if(name==='evidence') evidenceFile.focus();
  if(name==='geofence') createGeofenceEditor();
  if(name==='contacts') renderContacts();
}

/* ---------- small helper: openContactEditor accessible from outside ---------- */
window.openContactEditor = openContactEditor;

/* ---------- End of script ---------- */
</script>

</body>
</html>
