<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="referrer" content="no-referrer">
<meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data:; base-uri 'none'; form-action 'none'">
<title>USB Stick Vault</title>
<style>
:root{--bg:#f6f7f9;--panel:#fff;--ink:#14171c;--mut:#6a7280;--line:#e2e5ea;--acc:#2f5bea;--acc-ink:#fff;--bad:#c62828;--ok:#1b7f43;--soft:#eef1f6}
@media(prefers-color-scheme:dark){:root{--bg:#0f1216;--panel:#171b21;--ink:#e8ebf0;--mut:#8b94a3;--line:#262c35;--acc:#6b8cff;--acc-ink:#0b0e14;--bad:#ff6b6b;--ok:#4cd08a;--soft:#1e242c}}
*{box-sizing:border-box}
html,body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.45 system-ui,-apple-system,Segoe UI,Roboto,sans-serif}
header{display:flex;align-items:center;gap:10px;padding:12px 20px;border-bottom:1px solid var(--line);background:var(--panel)}
.brand{font-weight:700;font-size:17px;letter-spacing:.2px;margin-right:auto}
.brand span{color:var(--acc)}
main{max-width:1100px;margin:0 auto;padding:20px}
.card{background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:24px;max-width:560px;margin:40px auto}
.card h1{margin:0 0 6px;font-size:22px}
.card p{color:var(--mut);margin:8px 0}
.btn{appearance:none;border:1px solid var(--line);background:var(--panel);color:var(--ink);padding:8px 14px;border-radius:8px;font:inherit;cursor:pointer}
.btn:hover{background:var(--soft)}
.btn.pri{background:var(--acc);color:var(--acc-ink);border-color:var(--acc);font-weight:600}
.btn.pri:hover{filter:brightness(1.08)}
.btn.bad{color:var(--bad);border-color:var(--bad)}
.btn.big{padding:12px 18px;font-size:16px;width:100%;margin-top:12px}
.btn:disabled{opacity:.5;cursor:not-allowed}
.mini{appearance:none;border:1px solid var(--line);background:var(--panel);color:var(--ink);padding:3px 9px;border-radius:6px;font:inherit;font-size:13px;cursor:pointer}
.mini:hover{background:var(--soft)}
.inp,textarea,select{width:100%;padding:8px 10px;border:1px solid var(--line);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit}
textarea{min-height:90px;resize:vertical}
.lbl{display:block;font-size:12px;text-transform:uppercase;letter-spacing:.5px;color:var(--mut);margin:14px 0 4px}
.status{margin-top:14px;padding:10px 12px;border-radius:8px;font-size:14px;background:var(--soft)}
.status.error{color:var(--bad);border:1px solid var(--bad)}
.status.ok{color:var(--ok);border:1px solid var(--ok)}
.status.busy::before{content:"";display:inline-block;width:10px;height:10px;margin-right:8px;border-radius:50%;background:var(--acc);animation:p 1s infinite}
@keyframes p{50%{opacity:.2}}
.small{font-size:13px;color:var(--mut)}
.warn{font-size:13px;padding:10px 12px;border-radius:8px;border:1px solid var(--line);background:var(--soft);margin:12px 0}
.linkbtn{background:none;border:0;color:var(--acc);cursor:pointer;font:inherit;padding:0;text-decoration:underline}
.grid{display:grid;grid-template-columns:320px 1fr;gap:16px;align-items:start}
@media(max-width:760px){.grid{grid-template-columns:1fr}}
.panel{background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:16px}
.list{display:flex;flex-direction:column;gap:4px;margin-top:12px;max-height:60vh;overflow:auto}
.item{display:flex;gap:10px;align-items:center;padding:8px 10px;border-radius:8px;cursor:pointer;border:1px solid transparent}
.item:hover{background:var(--soft)}
.item.sel{border-color:var(--acc);background:var(--soft)}
.badge{width:32px;height:32px;border-radius:8px;display:grid;place-items:center;font-weight:700;color:#fff;flex:none;font-size:14px}
.item .t{font-weight:600;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.item .s{font-size:12px;color:var(--mut)}
.row{display:grid;grid-template-columns:130px 1fr auto;gap:10px;align-items:center;padding:10px 0;border-bottom:1px solid var(--line)}
.row .k{color:var(--mut);font-size:13px}
.row .v{word-break:break-all}
.mono{font-family:ui-monospace,SFMono-Regular,Menlo,monospace}
.acts{display:flex;gap:6px}
.notes{white-space:pre-wrap;margin-top:6px;padding:10px;background:var(--bg);border-radius:8px}
.hd{display:flex;align-items:center;gap:12px;margin-bottom:6px}
.hd h2{margin:0;font-size:20px;flex:1}
.frow{display:grid;grid-template-columns:1fr 1.6fr;gap:8px;margin-top:8px}
.fopts{grid-column:1/-1;display:flex;gap:8px;align-items:center;flex-wrap:wrap;font-size:13px;color:var(--mut)}
.fopts label{display:flex;gap:4px;align-items:center}
.bar{display:flex;gap:8px;margin-top:18px;flex-wrap:wrap}
.overlay{position:fixed;inset:0;background:rgba(0,0,0,.5);display:grid;place-items:center;padding:16px;z-index:10}
.modal{background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:20px;width:100%;max-width:520px;max-height:90vh;overflow:auto}
.modal h3{margin:14px 0 6px}
.modal h3:first-child{margin-top:0}
#toast{position:fixed;bottom:20px;left:50%;transform:translateX(-50%);background:var(--ink);color:var(--bg);padding:8px 16px;border-radius:8px;font-size:14px;opacity:0;pointer-events:none;transition:opacity .2s;z-index:20}
#toast.on{opacity:1}
.empty{color:var(--mut);text-align:center;padding:60px 0}
.steps{color:var(--mut);font-size:14px;padding-left:20px;margin:8px 0}
</style>
</head>
<body>
<div id="app"></div>
<div id="toast"></div>
<script>
(() => {
'use strict';

// ---------- config ----------
const APP = 'usb-stick-vault', FILE_V = 3;
const IDLE_MS = 5 * 60 * 1000;   // auto-lock after 5 minutes without activity
const CLIP_MS = 20 * 1000;       // clear clipboard 20s after copying
const WATCH_MS = 1500;           // how often we check that the USB stick is still there
const WATCH_FAILS = 3;           // lock only after this many failed checks in a row (avoids false locks)
const FILE_TYPES = [{ description: 'USB Stick Vault file', accept: { 'application/octet-stream': ['.vault'] } }];

const TYPES = {
  login: { label: 'Login',       color: '#2f5bea', fields: [['Website', false], ['Username', false], ['Password', true]] },
  card:  { label: 'Card',        color: '#c2410c', fields: [['Cardholder', false], ['Card number', true], ['Expiry', false], ['CVV', true], ['PIN', true]] },
  wifi:  { label: 'Wi-Fi',       color: '#0f766e', fields: [['Network name', false], ['Password', true]] },
  note:  { label: 'Secure note', color: '#7c3aed', fields: [] },
  other: { label: 'Other',       color: '#475569', fields: [] },
};

// ---------- helpers ----------
const enc = new TextEncoder(), dec = new TextDecoder();
const rand = n => crypto.getRandomValues(new Uint8Array(n));
const b64 = {
  enc(buf) { const u = new Uint8Array(buf); let s = ''; for (let i = 0; i < u.length; i++) s += String.fromCharCode(u[i]); return btoa(s).replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, ''); },
  dec(str) { str = str.replace(/-/g, '+').replace(/_/g, '/'); while (str.length % 4) str += '='; const s = atob(str); const u = new Uint8Array(s.length); for (let i = 0; i < s.length; i++) u[i] = s.charCodeAt(i); return u; },
};
function h(tag, props, ...kids) {
  const el = document.createElement(tag);
  if (props) for (const [k, v] of Object.entries(props)) {
    if (k === 'class') el.className = v;
    else if (k.startsWith('on')) el.addEventListener(k.slice(2).toLowerCase(), v);
    else if (k === 'value' || k === 'checked' || k === 'disabled') el[k] = v;
    else if (v !== false && v != null) el.setAttribute(k, v === true ? '' : v);
  }
  for (const kid of kids.flat()) { if (kid == null || kid === false) continue; el.append(kid.nodeType ? kid : document.createTextNode(String(kid))); }
  return el;
}
const uid = () => b64.enc(rand(9));
const fmt = ts => new Date(ts).toLocaleString();
function genPassword(len = 22) {
  const cs = 'ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz23456789!@#$%^&*-_=+?';
  const max = Math.floor(256 / cs.length) * cs.length;
  let out = '';
  while (out.length < len) for (const x of rand(64)) if (x < max && out.length < len) out += cs[x % cs.length];
  return out;
}
let toastT;
function toast(msg) { const t = document.getElementById('toast'); t.textContent = msg; t.className = 'on'; clearTimeout(toastT); toastT = setTimeout(() => t.className = '', 2500); }
let clipT;
async function copy(text, label) {
  try {
    await navigator.clipboard.writeText(text);
    toast(label + ' copied — clipboard clears in 20s');
    clearTimeout(clipT);
    clipT = setTimeout(() => navigator.clipboard.writeText('').catch(() => {}), CLIP_MS);
  } catch { toast('Copy failed'); }
}

// IndexedDB only remembers WHERE the vault file was last found (a file handle) so unlocking is one click.
// The vault itself lives in the file on the USB stick, not in the browser.
const idb = {
  open: () => new Promise((res, rej) => { const r = indexedDB.open('usbstickvault3', 1); r.onupgradeneeded = () => r.result.createObjectStore('h'); r.onsuccess = () => res(r.result); r.onerror = () => rej(r.error); }),
  async get(k) { const db = await this.open(); return new Promise((res, rej) => { const q = db.transaction('h').objectStore('h').get(k); q.onsuccess = () => res(q.result); q.onerror = () => rej(q.error); }); },
  async set(k, v) { const db = await this.open(); return new Promise((res, rej) => { const t = db.transaction('h', 'readwrite'); t.objectStore('h').put(v, k); t.oncomplete = () => res(); t.onerror = () => rej(t.error); }); },
  async del(k) { const db = await this.open(); return new Promise((res, rej) => { const t = db.transaction('h', 'readwrite'); t.objectStore('h').delete(k); t.oncomplete = () => res(); t.onerror = () => rej(t.error); }); },
};

// ---------- state ----------
let vault = null;     // decrypted { entries: [] }, only in memory while unlocked
let session = null;   // { handle, key, secret, pw, pwSalt } while unlocked
const ui = { sel: null, editing: false, isNew: false, draft: null, q: '', type: 'all', status: null, busy: false, reveal: new Set(), modal: null,
  mode: 'unlock', hasLast: null, pending: null,
  form: { pass: '', pass2: '', unlockPass: '', newPass: '', newPass2: '' } };

// ---------- crypto + file ----------
async function deriveKey(secretBytes, passphrase, pwSalt) {
  let ikm = secretBytes;
  if (passphrase) {
    const pk = await crypto.subtle.importKey('raw', enc.encode(passphrase), 'PBKDF2', false, ['deriveBits']);
    const bits = new Uint8Array(await crypto.subtle.deriveBits({ name: 'PBKDF2', hash: 'SHA-256', salt: pwSalt, iterations: 600000 }, pk, 256));
    ikm = new Uint8Array(secretBytes.length + bits.length); ikm.set(secretBytes); ikm.set(bits, secretBytes.length);
  }
  const base = await crypto.subtle.importKey('raw', ikm, 'HKDF', false, ['deriveKey']);
  return crypto.subtle.deriveKey(
    { name: 'HKDF', hash: 'SHA-256', salt: new Uint8Array(32), info: enc.encode('usbstickvault key v3') },
    base, { name: 'AES-GCM', length: 256 }, false, ['encrypt', 'decrypt']);
}
async function seal() {
  const iv = rand(12);
  const ct = await crypto.subtle.encrypt({ name: 'AES-GCM', iv }, session.key, enc.encode(JSON.stringify(vault)));
  return JSON.stringify({ app: APP, v: FILE_V, secret: session.secret, pw: session.pw, pwSalt: session.pwSalt, iv: b64.enc(iv), ct: b64.enc(ct) });
}
async function ensureWrite(handle) {
  const o = { mode: 'readwrite' };
  if ((await handle.queryPermission(o)) === 'granted') return;
  if ((await handle.requestPermission(o)) !== 'granted') throw new Error('Allow editing so changes can be saved to your USB stick.');
}
async function writeVerified(handle, text) {
  const w = await handle.createWritable();
  await w.write(text);
  await w.close();
  const back = await (await handle.getFile()).text();
  if (back !== text) throw new Error('The save could not be verified on the USB stick. Try again.');
}
async function persist() {
  await ensureWrite(session.handle);
  await writeVerified(session.handle, await seal());
}

function errMsg(e) {
  const n = e && e.name;
  if (n === 'AbortError') return 'Cancelled.';
  if (n === 'NotFoundError') return 'Can’t find the vault file. Is the USB stick plugged in?';
  if (n === 'NotReadableError') return 'Couldn’t read the USB stick. Unplug it, plug it back in and try again.';
  if (n === 'NoModificationAllowedError') return 'The USB stick is read-only or busy. Try again.';
  if (n === 'NotAllowedError') return 'The browser was not allowed to access the vault file.';
  if (n === 'SecurityError') return 'The browser needs a fresh click. Press “Browse for vault file…”.';
  return (e && e.message) || String(e);
}

// ---------- vault actions ----------
async function createVault() {
  const f = ui.form;
  if (f.pass !== f.pass2) throw new Error('The two passphrases do not match.');
  setStatus('In the Save dialog, choose your USB stick and save the vault file there…', 'busy');
  const handle = await window.showSaveFilePicker({ suggestedName: 'usbvault.vault', types: FILE_TYPES });
  const existing = await handle.getFile();
  if (existing.size > 0) throw new Error('That file already exists, so nothing was changed. To open an existing vault, go back and use “Open vault from USB stick”. To make a new one, pick a new file name.');
  setStatus('Creating your encrypted vault…', 'busy');
  const secret = rand(32), pw = !!f.pass, pwSalt = pw ? rand(16) : null;
  const key = await deriveKey(secret, f.pass, pwSalt);
  session = { handle, key, secret: b64.enc(secret), pw, pwSalt: pwSalt ? b64.enc(pwSalt) : null };
  vault = { entries: [] };
  try { await persist(); }
  catch (e) { session = null; vault = null; throw e; }
  await idb.set('last', handle).catch(() => {});
  ui.hasLast = true; ui.mode = 'unlock'; f.pass = f.pass2 = '';
  startWatch();
}
async function openVault(handle) {
  const text = await (await handle.getFile()).text();
  let o;
  try { o = JSON.parse(text); } catch { o = null; }
  if (!o || o.app !== APP || o.v !== FILE_V || !o.secret || !o.iv || !o.ct) throw new Error('That is not a USB Stick Vault file (usbvault.vault).');
  if (o.pw && !ui.form.unlockPass) { ui.pending = handle; throw new Error('Enter your passphrase, then press Unlock.'); }
  setStatus('Unlocking…', 'busy');
  const key = await deriveKey(b64.dec(o.secret), o.pw ? ui.form.unlockPass : '', o.pwSalt ? b64.dec(o.pwSalt) : null);
  let pt;
  try { pt = await crypto.subtle.decrypt({ name: 'AES-GCM', iv: b64.dec(o.iv) }, key, b64.dec(o.ct)); }
  catch { if (o.pw) ui.pending = handle; throw new Error(o.pw ? 'Wrong passphrase.' : 'This vault file could not be opened.'); }
  vault = JSON.parse(dec.decode(pt));
  session = { handle, key, secret: o.secret, pw: !!o.pw, pwSalt: o.pwSalt || null };
  ui.pending = null; ui.form.unlockPass = '';
  await idb.set('last', handle).catch(() => {});
  ui.hasLast = true;
  startWatch();
}
async function unlockAction(browse) {
  let handle = ui.pending || null;
  if (!handle && !browse) {
    try {
      const last = await idb.get('last');
      if (last && (await last.requestPermission({ mode: 'readwrite' })) === 'granted') { await last.getFile(); handle = last; }
    } catch { handle = null; }
  }
  if (!handle) {
    setStatus('Pick usbvault.vault on your USB stick…', 'busy');
    [handle] = await window.showOpenFilePicker({ types: FILE_TYPES, multiple: false });
  }
  await openVault(handle);
}
async function saveCopy() {
  const handle = await window.showSaveFilePicker({ suggestedName: 'usbvault-copy.vault', types: FILE_TYPES });
  if (await handle.isSameEntry(session.handle)) throw new Error('Choose a different place than your main vault file.');
  await writeVerified(handle, await seal());
}
async function changePassphrase() {
  const f = ui.form;
  if (f.newPass !== f.newPass2) throw new Error('The two passphrases do not match.');
  const old = { key: session.key, pw: session.pw, pwSalt: session.pwSalt };
  const pw = !!f.newPass, salt = pw ? rand(16) : null;
  session.key = await deriveKey(b64.dec(session.secret), f.newPass, salt);
  session.pw = pw; session.pwSalt = salt ? b64.enc(salt) : null;
  try { await persist(); } catch (e) { Object.assign(session, old); throw e; }
  f.newPass = f.newPass2 = '';
}

let watchT, watching = false, failCount = 0;
function startWatch() {
  stopWatch(); failCount = 0;
  watchT = setInterval(async () => {
    if (!vault || !session || watching) return;
    watching = true;
    try { const file = await session.handle.getFile(); await file.slice(0, 1).arrayBuffer(); failCount = 0; }
    catch (e) { failCount++; if (failCount >= WATCH_FAILS) lock('USB stick not found, so the vault was locked (' + ((e && e.name) || 'error') + ').'); }
    finally { watching = false; }
  }, WATCH_MS);
}
function stopWatch() { clearInterval(watchT); }
function lock(msg) {
  vault = null; session = null; stopWatch();
  Object.assign(ui, { sel: null, editing: false, isNew: false, draft: null, q: '', type: 'all', modal: null, pending: null, mode: 'unlock' });
  ui.reveal.clear(); ui.form.unlockPass = '';
  ui.status = msg ? { text: msg, kind: 'info' } : null;
  render();
}
let idleT;
function bump() { clearTimeout(idleT); if (vault) idleT = setTimeout(() => lock('Locked after inactivity.'), IDLE_MS); }
['mousemove', 'keydown', 'click', 'touchstart'].forEach(ev => addEventListener(ev, bump, { passive: true }));

// ---------- UI plumbing ----------
function setStatus(text, kind) { ui.status = text ? { text, kind } : null; render(); }
async function run(fn) {
  ui.busy = true; render();
  try { await fn(); ui.status = ui.status && ui.status.kind === 'ok' ? ui.status : null; }
  catch (e) { ui.status = { text: errMsg(e), kind: 'error' }; }
  finally { ui.busy = false; bump(); render(); }
}
const statusEl = () => ui.status ? h('div', { class: 'status ' + (ui.status.kind || '') }, ui.status.text) : null;
const bind = (obj, key, props) => Object.assign({ value: obj[key], oninput: e => { obj[key] = e.target.value; } }, props);

// ---------- screens ----------
function setupScreen() {
  const f = ui.form;
  return h('div', { class: 'card' },
    h('h1', null, 'Create your vault'),
    h('p', null, 'You only do this once. Your encrypted vault and its key are saved together in one file on your USB stick. After this, you just plug the stick in and unlock.'),
    h('ol', { class: 'steps' },
      h('li', null, 'Plug in your USB stick.'),
      h('li', null, 'Optionally set a passphrase below.'),
      h('li', null, 'Click the button. In the Save dialog, choose the USB stick and save “usbvault.vault” there.')),
    h('label', { class: 'lbl' }, 'Passphrase (optional, strongly recommended)'),
    h('input', bind(f, 'pass', { class: 'inp', type: 'password', autocomplete: 'new-password', placeholder: 'Needed together with the stick' })),
    h('input', bind(f, 'pass2', { class: 'inp', type: 'password', autocomplete: 'new-password', placeholder: 'Repeat passphrase', style: 'margin-top:8px' })),
    h('div', { class: 'warn' }, 'Without a passphrase, anyone who gets your stick can open the vault. With one, a lost stick is not enough. If you set a passphrase and forget it, nobody can recover the vault, so write it down somewhere safe.'),
    h('button', { class: 'btn pri big', disabled: ui.busy, onclick: () => run(createVault) }, 'Create vault and save to USB stick'),
    statusEl(),
    h('p', { class: 'small', style: 'margin-top:16px' }, h('button', { class: 'linkbtn', onclick: () => { ui.mode = 'unlock'; ui.status = null; render(); } }, '← Back')));
}
function lockedScreen() {
  const first = ui.hasLast === false;
  const go = browse => run(() => unlockAction(browse));
  return h('div', { class: 'card' },
    h('h1', null, first ? 'Welcome' : 'Vault locked'),
    h('p', null, first ? 'Create your vault once, on your USB stick. After that, just plug the stick in and unlock.' : 'Plug in your USB stick and unlock.'),
    first ? h('button', { class: 'btn pri big', disabled: ui.busy, onclick: () => { ui.mode = 'create'; ui.status = null; render(); } }, 'Create my vault (first time only)') : null,
    !first || ui.pending ? h('div', null, h('label', { class: 'lbl' }, 'Passphrase (only if you set one)'),
      h('input', bind(ui.form, 'unlockPass', { class: 'inp', type: 'password', autocomplete: 'current-password', onkeydown: e => { if (e.key === 'Enter' && !ui.busy) go(false); } }))) : null,
    h('button', { class: 'btn big' + (first ? '' : ' pri'), disabled: ui.busy, onclick: () => go(first && !ui.pending) },
      first ? 'Open vault from USB stick' : 'Unlock with USB stick'),
    !first ? h('div', { class: 'small', style: 'margin-top:10px' }, h('button', { class: 'linkbtn', disabled: ui.busy, onclick: () => { ui.pending = null; go(true); } }, 'Browse for vault file…'), ' (if the stick is on a different drive or the quick unlock fails)') : null,
    statusEl(),
    ui.hasLast ? h('p', { class: 'small', style: 'margin-top:16px' }, h('button', { class: 'linkbtn', onclick: async () => {
      if (!confirm('Forget this USB stick on this computer? Your vault file on the stick is NOT deleted; you can open it again with “Open vault from USB stick”.')) return;
      await idb.del('last').catch(() => {}); ui.hasLast = false; ui.pending = null; render();
    } }, 'Forget this stick on this computer')) : null);
}

function matches(e) {
  if (ui.type !== 'all' && e.type !== ui.type) return false;
  const q = ui.q.trim().toLowerCase();
  if (!q) return true;
  const hay = [e.title, e.notes, ...e.fields.map(f => f.label), ...e.fields.filter(f => !f.secret).map(f => f.value)].join(' ').toLowerCase();
  return hay.includes(q);
}
function vaultScreen() {
  const list = vault.entries.filter(matches).sort((a, b) => a.title.localeCompare(b.title));
  const side = h('div', { class: 'panel' },
    h('div', { style: 'display:flex;gap:8px' },
      h('input', { class: 'inp', placeholder: 'Search…', value: ui.q, oninput: e => { ui.q = e.target.value; renderList(); } }),
      h('button', { class: 'btn pri', onclick: () => newEntry('login') }, '+ New')),
    h('select', { style: 'margin-top:8px', onchange: e => { ui.type = e.target.value; render(); } },
      h('option', { value: 'all' }, 'All types'),
      Object.entries(TYPES).map(([k, t]) => h('option', { value: k, selected: ui.type === k }, t.label))),
    h('div', { class: 'list', id: 'list' }, listItems(list)),
    h('div', { class: 'small', style: 'margin-top:10px' }, vault.entries.length + ' item' + (vault.entries.length === 1 ? '' : 's')));
  const e = vault.entries.find(x => x.id === ui.sel);
  let detail;
  if (ui.editing) detail = editor();
  else if (e) detail = viewer(e);
  else detail = h('div', { class: 'panel empty' }, vault.entries.length ? 'Select an item' : 'Your vault is empty. Click “+ New” to add your first item.');
  return h('div', { class: 'grid' }, side, detail);
}
function listItems(list) {
  if (!list.length) return [h('div', { class: 'small', style: 'padding:8px' }, 'No matches')];
  return list.map(e => h('div', { class: 'item' + (e.id === ui.sel && !ui.isNew ? ' sel' : ''), onclick: () => { ui.sel = e.id; ui.editing = false; ui.reveal.clear(); render(); } },
    h('div', { class: 'badge', style: 'background:' + TYPES[e.type].color }, (e.title[0] || '?').toUpperCase()),
    h('div', null, h('div', { class: 't' }, e.title || '(untitled)'), h('div', { class: 's' }, TYPES[e.type].label))));
}
function renderList() { const l = document.getElementById('list'); if (!l) return; l.replaceChildren(...listItems(vault.entries.filter(matches).sort((a, b) => a.title.localeCompare(b.title)))); }

function newEntry(type) {
  ui.sel = null; ui.isNew = true; ui.editing = true;
  ui.draft = { id: uid(), type, title: '', fields: TYPES[type].fields.map(([label, secret]) => ({ label, value: '', secret })), notes: '', created: Date.now(), updated: Date.now() };
  render();
}
function viewer(e) {
  const rows = e.fields.map((f, i) => {
    const key = e.id + ':' + i, shown = !f.secret || ui.reveal.has(key);
    return h('div', { class: 'row' },
      h('div', { class: 'k' }, f.label || '(unnamed)'),
      h('div', { class: 'v' + (f.secret ? ' mono' : '') }, shown ? (f.value || '—') : '••••••••••'),
      h('div', { class: 'acts' },
        f.secret ? h('button', { class: 'mini', onclick: () => { shown ? ui.reveal.delete(key) : ui.reveal.add(key); render(); } }, shown ? 'Hide' : 'Show') : null,
        f.value ? h('button', { class: 'mini', onclick: () => copy(f.value, f.label || 'Value') }, 'Copy') : null));
  });
  return h('div', { class: 'panel' },
    h('div', { class: 'hd' },
      h('div', { class: 'badge', style: 'background:' + TYPES[e.type].color }, (e.title[0] || '?').toUpperCase()),
      h('h2', null, e.title || '(untitled)'),
      h('button', { class: 'btn', onclick: () => { ui.editing = true; ui.isNew = false; ui.draft = JSON.parse(JSON.stringify(e)); render(); } }, 'Edit')),
    h('div', { class: 'small' }, TYPES[e.type].label),
    rows,
    e.notes ? h('div', null, h('label', { class: 'lbl' }, 'Notes'), h('div', { class: 'notes' }, e.notes)) : null,
    h('div', { class: 'small', style: 'margin-top:16px' }, 'Created ' + fmt(e.created) + ' · Updated ' + fmt(e.updated)),
    h('div', { class: 'bar' }, h('button', { class: 'btn bad', onclick: () => run(async () => {
      if (!confirm('Delete “' + (e.title || 'untitled') + '”? This cannot be undone.')) return;
      const before = vault.entries;
      vault.entries = vault.entries.filter(x => x.id !== e.id);
      try { await persist(); } catch (err) { vault.entries = before; throw err; }
      ui.sel = null; toast('Deleted');
    }) }, 'Delete')),
    statusEl());
}
function editor() {
  const d = ui.draft;
  const fieldRows = d.fields.map((f, i) => h('div', { class: 'frow' },
    h('input', { class: 'inp', placeholder: 'Label', value: f.label, oninput: e => f.label = e.target.value }),
    h('input', { class: 'inp' + (f.secret ? ' mono' : ''), type: f.secret && !f._show ? 'password' : 'text', placeholder: 'Value', autocomplete: 'off', value: f.value, oninput: e => f.value = e.target.value }),
    h('div', { class: 'fopts' },
      h('label', null, h('input', { type: 'checkbox', checked: f.secret, onchange: e => { f.secret = e.target.checked; render(); } }), 'Hidden'),
      f.secret ? h('button', { class: 'mini', onclick: () => { f._show = !f._show; render(); } }, f._show ? 'Hide' : 'Show') : null,
      f.secret ? h('button', { class: 'mini', onclick: () => { f.value = genPassword(); f._show = true; render(); } }, 'Generate') : null,
      h('button', { class: 'mini', onclick: () => { d.fields.splice(i, 1); render(); } }, 'Remove field'))));
  return h('div', { class: 'panel' },
    h('div', { class: 'hd' }, h('h2', null, ui.isNew ? 'New item' : 'Edit item')),
    ui.isNew ? h('div', null, h('label', { class: 'lbl' }, 'Type'),
      h('select', { onchange: e => { const t = e.target.value; d.type = t; d.fields = TYPES[t].fields.map(([label, secret]) => ({ label, value: '', secret })); render(); } },
        Object.entries(TYPES).map(([k, t]) => h('option', { value: k, selected: d.type === k }, t.label)))) : null,
    h('label', { class: 'lbl' }, 'Title'),
    h('input', { class: 'inp', placeholder: 'e.g. GitHub', value: d.title, oninput: e => d.title = e.target.value }),
    h('label', { class: 'lbl' }, 'Fields'),
    fieldRows,
    h('div', { style: 'margin-top:10px' }, h('button', { class: 'btn', onclick: () => { d.fields.push({ label: '', value: '', secret: false }); render(); } }, '+ Add field')),
    h('label', { class: 'lbl' }, 'Notes'),
    h('textarea', { oninput: e => d.notes = e.target.value, value: d.notes }),
    h('div', { class: 'bar' },
      h('button', { class: 'btn pri', disabled: ui.busy, onclick: () => run(async () => {
        const clean = { id: d.id, type: d.type, title: d.title.trim() || 'Untitled', notes: d.notes, created: d.created, updated: Date.now(),
          fields: d.fields.filter(f => f.label || f.value).map(f => ({ label: f.label, value: f.value, secret: !!f.secret })) };
        const before = vault.entries.slice();
        const i = vault.entries.findIndex(x => x.id === clean.id);
        if (i >= 0) vault.entries[i] = clean; else vault.entries.push(clean);
        try { await persist(); } catch (err) { vault.entries = before; throw err; }
        ui.sel = clean.id; ui.editing = false; ui.isNew = false; ui.draft = null; toast('Saved to your USB stick');
      }) }, 'Save'),
      h('button', { class: 'btn', onclick: () => { ui.editing = false; ui.isNew = false; ui.draft = null; ui.status = null; render(); } }, 'Cancel')),
    statusEl());
}

// ---------- vault file menu ----------
function fileModal() {
  const f = ui.form;
  return h('div', { class: 'modal' },
    h('h3', null, 'Your vault file'),
    h('p', { class: 'small' }, 'Your vault is saved in “' + session.handle.name + '” on your USB stick. It is encrypted, and every change is saved to the stick right away.'),
    h('h3', null, 'Save a copy'),
    h('p', { class: 'small' }, 'Makes an exact copy of the vault file (for example on a second USB stick). A copy includes the key, so keep it as safe as the stick itself. Make a new copy after big changes.'),
    h('div', { class: 'bar', style: 'margin-top:8px' }, h('button', { class: 'btn pri', disabled: ui.busy, onclick: () => run(async () => { await saveCopy(); ui.status = { text: 'Copy saved.', kind: 'ok' }; }) }, 'Save a copy…')),
    h('h3', null, 'Passphrase'),
    h('p', { class: 'small' }, session.pw ? 'A passphrase is set. Enter a new one below, or leave both boxes empty to remove it.' : 'No passphrase is set. Add one so a lost stick alone can’t open your vault.'),
    h('input', bind(f, 'newPass', { class: 'inp', type: 'password', autocomplete: 'new-password', placeholder: 'New passphrase' })),
    h('input', bind(f, 'newPass2', { class: 'inp', type: 'password', autocomplete: 'new-password', placeholder: 'Repeat new passphrase', style: 'margin-top:8px' })),
    h('div', { class: 'bar', style: 'margin-top:8px' }, h('button', { class: 'btn', disabled: ui.busy, onclick: () => run(async () => { await changePassphrase(); ui.status = { text: 'Passphrase updated.', kind: 'ok' }; }) }, 'Update passphrase')),
    statusEl(),
    h('div', { class: 'bar' }, h('button', { class: 'btn', onclick: () => { ui.modal = null; ui.status = null; render(); } }, 'Close')));
}

// ---------- root ----------
function render() {
  const app = document.getElementById('app');
  const unlocked = !!vault;
  const hdr = h('header', null,
    h('div', { class: 'brand' }, 'USB Stick ', h('span', null, 'Vault')),
    unlocked ? [
      h('button', { class: 'btn', onclick: () => { ui.modal = 'file'; ui.status = null; render(); } }, 'Vault file'),
      h('button', { class: 'btn pri', onclick: () => lock() }, 'Lock')] : null);
  let body;
  const unsupported = !window.showOpenFilePicker || !window.showSaveFilePicker || !crypto.subtle || !window.indexedDB;
  if (unsupported) body = h('div', { class: 'card' }, h('h1', null, 'Can’t run here'),
    h('p', null, 'This app needs desktop Chrome or Edge (it reads and saves your vault file on the USB stick using the File System Access API).'));
  else if (unlocked) body = vaultScreen();
  else if (ui.mode === 'create') body = setupScreen();
  else body = lockedScreen();
  const overlay = unlocked && ui.modal ? h('div', { class: 'overlay', onclick: e => { if (e.target.classList.contains('overlay')) { ui.modal = null; render(); } } }, fileModal()) : null;
  app.replaceChildren(hdr, h('main', null, body), overlay);
}
render();
// Find out whether this computer already remembers a vault stick (decides whether to offer "create" or just "unlock").
idb.get('last').then(v => { ui.hasLast = !!v; render(); }).catch(() => { ui.hasLast = false; render(); });
})();
</script>
</body>
</html>
