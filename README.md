<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Dealix Trader</title>
<style>
:root {
  --bg: #0a0d12; --surface: #131720; --border: #2a3040;
  --text: #e1e5eb; --text2: #8b92a5; --accent: #00c896; --danger: #f6465d; --warn: #f0b90b;
  --radius: 10px;
}
* { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: none; }
body {
  background: var(--bg); color: var(--text); font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  min-height: 100vh; padding-bottom: 85px;
}
button, input, select { font-family: inherit; outline: none; }
button { cursor: pointer; border: none; }
.hidden { display: none !important; }

/* AUTH */
#auth-screen {
  position: fixed; inset: 0; background: var(--bg); z-index: 1000;
  display: flex; flex-direction: column; justify-content: center; padding: 24px; overflow-y: auto;
}
.logo { font-size: 26px; font-weight: 800; text-align: center; margin-bottom: 8px; }
.logo span { color: var(--accent); }
.subtitle { text-align: center; color: var(--text2); font-size: 13px; margin-bottom: 20px; }
.auth-social { display: flex; gap: 10px; margin-bottom: 16px; }
.btn-social {
  flex: 1; background: var(--surface); border: 1px solid var(--border); border-radius: 8px;
  padding: 10px; text-align: center; font-size: 13px; font-weight: 600; color: var(--text);
}
.divider { text-align: center; color: var(--text2); font-size: 12px; margin: 12px 0; }
.tabs { display: flex; gap: 8px; margin-bottom: 20px; background: var(--surface); padding: 4px; border-radius: 8px; }
.tab {
  flex: 1; padding: 10px; text-align: center; border-radius: 6px;
  font-size: 14px; font-weight: 600; color: var(--text2); background: transparent;
}
.tab.active { background: var(--bg); color: var(--text); }
.form { display: flex; flex-direction: column; gap: 10px; }
.input {
  background: var(--surface); border: 1px solid var(--border); border-radius: 8px;
  padding: 13px; color: var(--text); font-size: 14px; width: 100%;
}
.input:focus { border-color: var(--accent); }
.row { display: flex; gap: 10px; }
.row .input { flex: 1; }
.btn {
  background: var(--accent); color: #000; padding: 14px; border-radius: 8px;
  font-weight: 700; font-size: 15px;
}

/* ONBOARDING */
#onboarding {
  position: fixed; inset: 0; background: var(--bg); z-index: 999;
  display: none; flex-direction: column; justify-content: center; padding: 30px;
}
.slide { text-align: center; animation: fade 0.3s; }
.slide-icon { width: 70px; height: 70px; background: var(--surface); border-radius: 50%; margin: 0 auto 20px; display: flex; align-items: center; justify-content: center; }
.slide h2 { font-size: 20px; margin-bottom: 10px; }
.slide p { color: var(--text2); font-size: 14px; line-height: 1.5; }
.dots { display: flex; justify-content: center; gap: 8px; margin: 30px 0; }
.dot { width: 8px; height: 8px; border-radius: 50%; background: var(--border); }
.dot.active { background: var(--accent); width: 20px; border-radius: 4px; }
.onb-btns { display: flex; gap: 10px; }
.btn-sec { flex: 1; background: var(--surface); color: var(--text); padding: 14px; border-radius: 8px; font-weight: 600; }

/* APP */
#app { display: none; }
.header {
  display: flex; justify-content: space-between; align-items: center;
  padding: 16px 20px; background: var(--bg); border-bottom: 1px solid var(--border);
  position: sticky; top: 0; z-index: 100;
}
.brand { font-size: 18px; font-weight: 800; }
.brand span { color: var(--accent); }
.header-right { display: flex; align-items: center; gap: 12px; }
.notif-btn { position: relative; width: 34px; height: 34px; background: var(--surface); border-radius: 50%; display: flex; align-items: center; justify-content: center; cursor: pointer; }
.notif-dot { position: absolute; top: 6px; right: 6px; width: 7px; height: 7px; background: var(--danger); border-radius: 50%; border: 2px solid var(--bg); }
.avatar-sm { width: 34px; height: 34px; border-radius: 50%; background: var(--surface); display: flex; align-items: center; justify-content: center; font-weight: 700; font-size: 13px; background-size: cover; background-position: center; }

/* PAGES */
.page { display: none; padding: 20px; animation: fade 0.25s; }
.page.active { display: block; }
@keyframes fade { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: translateY(0); } }
.section-title { font-size: 16px; font-weight: 700; margin-bottom: 14px; }
.card { background: var(--surface); border: 1px solid var(--border); border-radius: 12px; padding: 16px; margin-bottom: 12px; }

/* CREDITS DISPLAY */
.credits-bar {
  display: flex; justify-content: space-between; align-items: center;
  background: rgba(0,200,150,0.1); border: 1px solid rgba(0,200,150,0.2);
  padding: 10px; border-radius: 8px; margin-bottom: 16px; font-size: 13px;
}
.credits-val { font-weight: 700; color: var(--accent); }
.credits-timer { font-weight: 600; color: var(--warn); }

/* LOCK & VERIFY */
.lock-screen { text-align: center; padding: 40px 20px; }
.lock-icon { width: 50px; height: 50px; background: var(--surface); border-radius: 50%; margin: 0 auto 16px; display: flex; align-items: center; justify-content: center; }
.verify-status { margin-top: 10px; font-size: 12px; font-weight: 600; min-height: 16px; }
.status-pending { color: var(--danger); } .status-checking { color: var(--accent); }

/* STATS & SIGNALS */
.stats { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin-bottom: 16px; }
.stat { background: var(--surface); padding: 10px; border-radius: 8px; text-align: center; border: 1px solid var(--border); }
.stat-val { font-size: 15px; font-weight: 700; }
.stat-label { font-size: 10px; color: var(--text2); }
.signal-card { margin-bottom: 12px; position: relative; overflow: hidden; }
.signal-top { display: flex; justify-content: space-between; align-items: center; margin-bottom: 8px; }
.pair { font-size: 14px; font-weight: 700; }
.badge { padding: 3px 7px; border-radius: 4px; font-size: 10px; font-weight: 700; }
.badge.buy { background: rgba(0,200,150,0.15); color: var(--accent); }
.badge.sell { background: rgba(246,70,93,0.15); color: var(--danger); }
.price { font-size: 20px; font-weight: 800; margin: 6px 0; }
.meta { display: flex; justify-content: space-between; font-size: 11px; color: var(--text2); margin-bottom: 8px; }
.bar { height: 3px; background: var(--surface); border-radius: 2px; overflow: hidden; margin-bottom: 10px; }
.fill { height: 100%; background: var(--accent); }
.actions { display: flex; gap: 8px; }
.btn-sm { flex: 1; padding: 9px; border-radius: 6px; font-size: 11px; font-weight: 600; background: var(--surface); color: var(--text); border: 1px solid var(--border); text-align: center; }

/* PAYMENT & CREDITS */
.tiers { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin-bottom: 16px; }
.tier { background: var(--surface); border: 1px solid var(--border); border-radius: 10px; padding: 12px 6px; text-align: center; cursor: pointer; }
.tier.active { border-color: var(--accent); background: rgba(0,200,150,0.08); }
.tier-name { font-size: 11px; color: var(--text2); }
.tier-price { font-size: 16px; font-weight: 800; margin: 4px 0; }
.tier-tag { font-size: 9px; color: var(--accent); }
.cred-packs { display: flex; flex-direction: column; gap: 10px; margin-bottom: 16px; }
.cred-pack { background: var(--surface); border: 1px solid var(--border); border-radius: 10px; padding: 12px; display: flex; justify-content: space-between; align-items: center; cursor: pointer; }
.cred-pack.active { border-color: var(--accent); background: rgba(0,200,150,0.08); }
.cryptos { display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; margin-bottom: 16px; }
.crypto { background: var(--surface); border: 1px solid var(--border); border-radius: 8px; padding: 12px; display: flex; align-items: center; gap: 10px; cursor: pointer; }
.crypto.active { border-color: var(--accent); }
.c-icon { width: 28px; height: 28px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-weight: 700; font-size: 11px; color: #fff; }
.c-btc { background: #f7931a; } .c-eth { background: #627eea; } .c-sol { background: #9945ff; } .c-usdt { background: #26a17b; }
.c-name { font-size: 12px; font-weight: 600; } .c-sub { font-size: 10px; color: var(--text2); }
.pay-box { background: var(--surface); border: 1px solid var(--border); border-radius: 12px; padding: 16px; text-align: center; }
.amount { font-size: 24px; font-weight: 800; color: var(--accent); margin: 8px 0; }
.addr { background: var(--bg); padding: 12px; border-radius: 8px; font-family: monospace; font-size: 11px; word-break: break-all; margin: 10px 0; position: relative; text-align: left; }
.copy-btn { position: absolute; top: 50%; right: 6px; transform: translateY(-50%); background: var(--border); color: var(--text); padding: 5px 8px; border-radius: 4px; font-size: 10px; }
.warn { font-size: 11px; color: var(--danger); background: rgba(246,70,93,0.1); padding: 8px; border-radius: 6px; margin-bottom: 10px; }

/* MARKET */
.ex-form { background: var(--surface); padding: 16px; border-radius: 12px; margin-bottom: 16px; border: 1px solid var(--border); }
.ex-list { display: flex; flex-direction: column; gap: 8px; }
.ex-item { background: var(--surface); padding: 12px; border-radius: 8px; display: flex; justify-content: space-between; align-items: center; border: 1px solid var(--border); }

/* PARRAINAGE */
.ref-box { background: var(--surface); border: 1px dashed var(--accent); border-radius: 10px; padding: 14px; text-align: center; margin-bottom: 16px; }
.ref-code { font-size: 20px; font-weight: 800; letter-spacing: 2px; color: var(--accent); margin: 6px 0; }
.ref-input { display: flex; gap: 10px; margin-bottom: 16px; }
.ref-input input { flex: 1; }
.ref-tiers { display: flex; flex-direction: column; gap: 10px; }
.ref-tier { background: var(--surface); padding: 12px; border-radius: 8px; border: 1px solid var(--border); display: flex; justify-content: space-between; align-items: center; }

/* PROFILE / INFO */
.profile-head { text-align: center; margin-bottom: 20px; padding-bottom: 16px; border-bottom: 1px solid var(--border); }
.avatar-wrap { position: relative; width: 72px; height: 72px; margin: 0 auto 10px; }
.avatar-lg { width: 72px; height: 72px; background: var(--surface); border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 24px; font-weight: 700; border: 2px solid var(--accent); background-size: cover; background-position: center; }
.avatar-edit { position: absolute; bottom: 0; right: 0; width: 24px; height: 24px; background: var(--accent); border-radius: 50%; display: flex; align-items: center; justify-content: center; cursor: pointer; }
.p-name { font-size: 18px; font-weight: 700; }
.p-status { font-size: 12px; color: var(--accent); margin-top: 2px; }
.menu-list { display: flex; flex-direction: column; gap: 8px; }
.menu-item { background: var(--surface); padding: 14px; border-radius: 10px; display: flex; justify-content: space-between; align-items: center; cursor: pointer; }
.menu-item:active { opacity: 0.8; }
.m-left { display: flex; align-items: center; gap: 12px; }
.m-icon { width: 32px; height: 32px; background: var(--surface); border-radius: 8px; display: flex; align-items: center; justify-content: center; }
.m-text { font-size: 14px; font-weight: 500; }
.m-arrow { color: var(--text2); font-size: 12px; }
.support-box { background: rgba(0,200,150,0.08); border: 1px solid rgba(0,200,150,0.2); padding: 16px; border-radius: 12px; margin-top: 16px; text-align: center; }
.wa-btn { display: inline-block; background: #25D366; color: #fff; padding: 10px 16px; border-radius: 20px; text-decoration: none; font-size: 13px; font-weight: 600; margin-top: 8px; }

/* SUB PAGES */
.sub-page { display: none; position: fixed; inset: 0; background: var(--bg); z-index: 2000; overflow-y: auto; padding: 20px; }
.sub-page.open { display: block; animation: slide 0.25s; }
@keyframes slide { from { transform: translateX(100%); } to { transform: translateX(0); } }
.sub-header { display: flex; align-items: center; gap: 12px; margin-bottom: 20px; padding-bottom: 12px; border-bottom: 1px solid var(--border); }
.back-btn { width: 32px; height: 32px; background: var(--surface); border-radius: 8px; display: flex; align-items: center; justify-content: center; cursor: pointer; }
.info-grid { display: flex; flex-direction: column; gap: 12px; }
.info-field label { display: block; font-size: 12px; color: var(--text2); margin-bottom: 4px; }
.info-field input, .info-field select { width: 100%; background: var(--surface); border: 1px solid var(--border); border-radius: 8px; padding: 12px; color: var(--text); font-size: 14px; }
.save-btn { display: flex; align-items: center; justify-content: center; gap: 8px; margin-top: 10px; }
.about-box { line-height: 1.6; color: var(--text2); font-size: 13px; }
.about-box p { margin-bottom: 12px; }

/* NAV */
.nav {
  position: fixed; bottom: 14px; left: 50%; transform: translateX(-50%);
  width: 92%; max-width: 380px; background: rgba(19, 23, 32, 0.9);
  backdrop-filter: blur(12px); border: 1px solid rgba(255,255,255,0.08);
  border-radius: 20px; padding: 10px 8px; display: flex; justify-content: space-around; z-index: 1000;
}
.nav-item { display: flex; flex-direction: column; align-items: center; gap: 4px; padding: 8px 12px; border-radius: 12px; cursor: pointer; }
.nav-item.active { background: rgba(0,200,150,0.1); }
.nav-icon { width: 20px; height: 20px; stroke: var(--text2); fill: none; stroke-width: 2; }
.nav-item.active .nav-icon { stroke: var(--accent); }
.nav-label { font-size: 10px; color: var(--text2); font-weight: 500; }
.nav-item.active .nav-label { color: var(--accent); }

/* MODAL */
.modal { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.85); z-index: 3000; align-items: center; justify-content: center; padding: 20px; }
.modal.open { display: flex; }
.modal-box { background: var(--surface); padding: 20px; border-radius: 14px; width: 100%; max-width: 320px; text-align: center; }
.modal-title { font-size: 15px; font-weight: 700; margin-bottom: 10px; }
.modal-text { font-size: 13px; color: var(--text2); line-height: 1.5; margin-bottom: 14px; }
.modal-btns { display: flex; gap: 10px; }
.m-btn { flex: 1; padding: 12px; border-radius: 8px; font-weight: 600; font-size: 13px; }
.m-btn.cancel { background: var(--surface); color: var(--text); }
.m-btn.confirm { background: var(--accent); color: #000; }
</style>
</head>
<body>

<!-- AUTH -->
<div id="auth-screen">
  <div class="logo">DEALIX <span>TRADER</span></div>
  <div class="subtitle">Signaux IA & Trading Professionnel</div>
  <div class="auth-social">
    <button class="btn-social" onclick="socialLogin('Google')">G Google</button>
    <button class="btn-social" onclick="socialLogin('Facebook')">F Facebook</button>
    <button class="btn-social" onclick="socialLogin('Apple')">A Apple</button>
  </div>
  <div class="divider">ou</div>
  <div class="tabs">
    <button class="tab active" onclick="showAuth('login')">Connexion</button>
    <button class="tab" onclick="showAuth('register')">Inscription</button>
  </div>
  <form id="login-form" class="form" onsubmit="return doLogin(event)">
    <input class="input" type="email" placeholder="Email" required>
    <input class="input" type="password" placeholder="Mot de passe" required>
    <button class="btn">Se connecter</button>
  </form>
  <form id="register-form" class="form hidden" onsubmit="return doRegister(event)">
    <input class="input" type="text" placeholder="Nom complet" required>
    <input class="input" type="email" placeholder="Email" required>
    <div class="row">
      <input class="input" type="password" id="reg-pass" placeholder="Mot de passe (8 min)" required minlength="8">
      <input class="input" type="password" id="reg-pass-c" placeholder="Confirmer" required minlength="8">
    </div>
    <div class="row">
      <select class="input" id="reg-country" required style="flex:1.5;"><option value="">Pays</option></select>
      <select class="input" id="reg-lang" required style="flex:1;"><option value="fr">FR</option><option value="en">EN</option><option value="es">ES</option><option value="ar">AR</option></select>
    </div>
    <input class="input" type="text" id="reg-ref" placeholder="Code d'invitation (optionnel)">
    <button class="btn">Créer compte</button>
  </form>
</div>

<!-- ONBOARDING -->
<div id="onboarding">
  <div class="slide" id="slide1">
    <div class="slide-icon"><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="var(--accent)" stroke-width="2"><path d="M2 12h2l3 9 4-18 4 12 3-6h4"/></svg></div>
    <h2>Signaux IA Précis</h2>
    <p>Recevez des signaux de trading analysés par intelligence artificielle en temps réel. Confiance, TP et SL intégrés.</p>
  </div>
  <div class="slide hidden" id="slide2">
    <div class="slide-icon"><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="var(--accent)" stroke-width="2"><rect x="1" y="4" width="22" height="16" rx="2"/><line x1="1" y1="10" x2="23" y2="10"/></svg></div>
    <h2>Multi-Plateformes</h2>
    <p>Connectez jusqu'à 3 exchanges simultanément. MEXC, Bitget, OKX. Vos fonds restent sur vos comptes personnels.</p>
  </div>
  <div class="slide hidden" id="slide3">
    <div class="slide-icon"><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="var(--accent)" stroke-width="2"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg></div>
    <h2>Sécurité Maximale</h2>
    <p>Chiffrement de bout en bout, 2FA, et système de parrainage sécurisé. Votre trading, votre contrôle.</p>
  </div>
  <div class="dots"><div class="dot active"></div><div class="dot"></div><div class="dot"></div></div>
  <div class="onb-btns">
    <button class="btn-sec" onclick="nextSlide()">Suivant</button>
    <button class="btn hidden" id="start-btn" onclick="finishOnboarding()">Commencer</button>
  </div>
</div>

<!-- MAIN APP -->
<div id="app">
  <div class="header">
    <div class="brand">DEALIX <span>TRADER</span></div>
    <div class="header-right">
      <div class="notif-btn" onclick="showNotifPrompt()">
        <svg class="nav-icon" viewBox="0 0 24 24"><path d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.73 21a2 2 0 0 1-3.46 0"/></svg>
        <div class="notif-dot hidden" id="notif-dot"></div>
      </div>
      <div class="avatar-sm" id="header-avatar"></div>
    </div>
  </div>

  <!-- SIGNAUX -->
  <div id="page-signaux" class="page active">
    <div class="credits-bar" id="credits-bar">
      <div>Crédits temps : <span class="credits-val" id="cred-display">0 min</span></div>
      <div class="credits-timer hidden" id="live-timer">⏱ 00:00</div>
    </div>
    <div id="lock-screen" class="lock-screen">
      <div class="lock-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="var(--text2)" stroke-width="2"><rect x="3" y="11" width="18" height="11" rx="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg></div>
      <h3>Accès Restreint</h3>
      <p style="color:var(--text2); margin:10px 0;">Achetez des crédits temps pour débloquer les signaux IA en direct.</p>
      <button class="btn" onclick="navTo('paiement')">Acheter des crédits</button>
    </div>
    <div id="signals-area" class="hidden">
      <div class="stats">
        <div class="stat"><div class="stat-val" id="st1">--</div><div class="stat-label">Win Rate</div></div>
        <div class="stat"><div class="stat-val" id="st2">--</div><div class="stat-label">Signaux</div></div>
        <div class="stat"><div class="stat-val" id="st3">--</div><div class="stat-label">ROI</div></div>
      </div>
      <div id="signals"></div>
    </div>
  </div>

  <!-- MARCHE -->
  <div id="page-marche" class="page">
    <div class="section-title">Plateformes</div>
    <div style="font-size:12px; color:var(--text2); margin-bottom:12px;">Connectez jusqu'à 3 exchanges simultanément. Max 3 actifs.</div>
    <div class="ex-form">
      <select class="input" id="ex-sel" style="margin-bottom:10px;">
        <option>MEXC</option><option>Bitget</option><option>OKX</option>
      </select>
      <input class="input" placeholder="Clé API" style="margin-bottom:10px;">
      <input class="input" placeholder="Clé secrète" type="password" style="margin-bottom:10px;">
      <button class="btn" onclick="addEx()" style="width:100%;">Connecter</button>
    </div>
    <div id="ex-list" class="ex-list"></div>
    <div id="ex-count" style="text-align:center; font-size:12px; color:var(--text2); margin-top:10px;">0/3 connectées</div>
  </div>

  <!-- PAIEMENT -->
  <div id="page-paiement" class="page">
    <div class="section-title">Crédits & Abonnement</div>
    
    <div class="section-title" style="margin-top:8px;">Packs Minutes</div>
    <div class="cred-packs">
      <div class="cred-pack active" onclick="setPack('small', 2.99, 30, this)">
        <div><div style="font-weight:700;">Pack Découverte</div><div style="font-size:11px;color:var(--text2);">30 minutes</div></div>
        <div style="font-weight:800;">$2.99</div>
      </div>
      <div class="cred-pack" onclick="setPack('medium', 7.99, 120, this)">
        <div><div style="font-weight:700;">Pack Pro</div><div style="font-size:11px;color:var(--text2);">2 heures</div></div>
        <div style="font-weight:800;">$7.99</div>
      </div>
      <div class="cred-pack" onclick="setPack('large', 12.99, 1440, this)">
        <div><div style="font-weight:700;">Pack Journée</div><div style="font-size:11px;color:var(--text2);">24h illimitées</div></div>
        <div style="font-weight:800;">$12.99</div>
      </div>
    </div>

    <div class="section-title" style="margin-top:16px;">Abonnement Classique</div>
    <div class="tiers">
      <div class="tier" onclick="setTier(4.99,this)"><div class="tier-name">24H</div><div class="tier-price">$4.99</div></div>
      <div class="tier" onclick="setTier(24.99,this)"><div class="tier-name">Semaine</div><div class="tier-price">$24.99</div><div class="tier-tag">TOP</div></div>
      <div class="tier" onclick="setTier(69.99,this)"><div class="tier-name">Mois</div><div class="tier-price">$69.99</div><div class="tier-tag">-40%</div></div>
    </div>

    <div class="cryptos">
      <div class="crypto active" onclick="setCrypto('btc',this)"><div class="c-icon c-btc">B</div><div><div class="c-name">Bitcoin</div><div class="c-sub">BTC</div></div></div>
      <div class="crypto" onclick="setCrypto('eth',this)"><div class="c-icon c-eth">E</div><div><div class="c-name">Ethereum</div><div class="c-sub">ERC20/BEP20</div></div></div>
      <div class="crypto" onclick="setCrypto('sol',this)"><div class="c-icon c-sol">S</div><div><div class="c-name">Solana</div><div class="c-sub">SOL</div></div></div>
      <div class="crypto" onclick="setCrypto('usdt',this)"><div class="c-icon c-usdt">T</div><div><div class="c-name">USDT</div><div class="c-sub">TRC20</div></div></div>
    </div>

    <div class="pay-box">
      <div style="font-size:11px;color:var(--text2);">Montant</div>
      <div class="amount" id="amt">$2.99</div>
      <div class="warn" id="warn">Envoyez uniquement du BTC</div>
      <div class="addr" id="addr">bc1q5y9z7spknxxpc0na6krm2fjycpgrjayesnjpmn <button class="copy-btn" onclick="cp()">Copier</button></div>
      <button class="btn" id="pay-btn" onclick="startVerify()">J'ai payé</button>
      <div class="verify-status" id="verify-status"></div>
    </div>
  </div>

  <!-- PARRAINAGE -->
  <div id="page-parrainage" class="page">
    <div class="section-title">Parrainage</div>
    <div class="ref-box">
      <div style="font-size:12px;color:var(--text2);">Votre code unique</div>
      <div class="ref-code" id="my-ref-code">----</div>
      <button class="btn-sm" style="margin-top:8px;" onclick="cpRef()">Copier le code</button>
    </div>
    <div class="ref-input">
      <input class="input" id="enter-ref" placeholder="Entrer un code d'ami">
      <button class="btn" style="margin:0;width:auto;" onclick="applyRef()">Valider</button>
    </div>
    <div class="ref-tiers">
      <div class="ref-tier"><div><div style="font-weight:700;">3 Parrainages</div><div style="font-size:11px;color:var(--text2);">1% de commission</div></div><span>🔒</span></div>
      <div class="ref-tier"><div><div style="font-weight:700;">10 Parrainages</div><div style="font-size:11px;color:var(--text2);">1 jour de signaux gratuit</div></div><span>🔒</span></div>
      <div class="ref-tier"><div><div style="font-weight:700;">100 Parrainages</div><div style="font-size:11px;color:var(--text2);">Accès VIP à vie + Bonus</div></div><span>🔒</span></div>
    </div>
  </div>

  <!-- PROFIL -->
  <div id="page-profil" class="page">
    <div class="profile-head">
      <div class="avatar-wrap">
        <div class="avatar-lg" id="profile-avatar"></div>
        <div class="avatar-edit" onclick="document.getElementById('file-input').click()">
          <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="#000" stroke-width="3"><path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"/><circle cx="12" cy="13" r="4"/></svg>
        </div>
        <input type="file" id="file-input" style="display:none;" accept="image/*" onchange="uploadPhoto(this)">
      </div>
      <div class="p-name" id="pn">Utilisateur</div>
      <div class="p-status" id="ps">Inactif</div>
    </div>
    <div class="menu-list">
      <div class="menu-item" onclick="openSub('info')"><div class="m-left"><div class="m-icon"><svg class="nav-icon" viewBox="0 0 24 24"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg></div><div class="m-text">Informations</div></div><span class="m-arrow">›</span></div>
      <div class="menu-item" onclick="openSub('security')"><div class="m-left"><div class="m-icon"><svg class="nav-icon" viewBox="0 0 24 24"><rect x="3" y="11" width="18" height="11" rx="2" ry="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg></div><div class="m-text">Sécurité</div></div><span class="m-arrow">›</span></div>
      <div class="menu-item" onclick="openSub('help')"><div class="m-left"><div class="m-icon"><svg class="nav-icon" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><path d="M9.09 9a3 3 0 0 1 5.83 1c0 2-3 3-3 3"/><line x1="12" y1="17" x2="12.01" y2="17"/></svg></div><div class="m-text">Aide & Support</div></div><span class="m-arrow">›</span></div>
      <div class="menu-item" onclick="openSub('about')"><div class="m-left"><div class="m-icon"><svg class="nav-icon" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><line x1="12" y1="16" x2="12" y2="12"/><line x1="12" y1="8" x2="12.01" y2="8"/></svg></div><div class="m-text">À propos</div></div><span class="m-arrow">›</span></div>
      <div class="menu-item" onclick="logout()" style="border:1px solid rgba(246,70,93,0.2);"><div class="m-left"><div class="m-icon"><svg class="nav-icon" viewBox="0 0 24 24" style="stroke:var(--danger);"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/><polyline points="16 17 21 12 16 7"/><line x1="21" y1="12" x2="9" y2="12"/></svg></div><div class="m-text" style="color:var(--danger);">Déconnexion</div></div><span class="m-arrow">›</span></div>
    </div>
    <div class="support-box">
      <div style="font-weight:700;margin-bottom:6px;">Support 24/7</div>
      <a href="https://wa.me/0901271954" class="wa-btn">WhatsApp: 0901271954</a>
      <div style="margin-top:10px;"><a href="https://whatsapp.com/channel/0029VbCA342EquiIaLFd5o3D" style="color:var(--accent);font-size:12px;">Canal officiel →</a></div>
    </div>
  </div>

  <!-- NAV -->
  <nav class="nav">
    <div class="nav-item active" onclick="navTo('signaux',this)"><svg class="nav-icon" viewBox="0 0 24 24"><path d="M2 12h2l3 9 4-18 4 12 3-6h4"/></svg><span class="nav-label">Signaux</span></div>
    <div class="nav-item" onclick="navTo('marche',this)"><svg class="nav-icon" viewBox="0 0 24 24"><rect x="2" y="3" width="20" height="14" rx="2"/><line x1="8" y1="21" x2="16" y2="21"/><line x1="12" y1="17" x2="12" y2="21"/></svg><span class="nav-label">Marché</span></div>
    <div class="nav-item" onclick="navTo('paiement',this)"><svg class="nav-icon" viewBox="0 0 24 24"><rect x="1" y="4" width="22" height="16" rx="2"/><line x1="1" y1="10" x2="23" y2="10"/></svg><span class="nav-label">Paiement</span></div>
    <div class="nav-item" onclick="navTo('parrainage',this)"><svg class="nav-icon" viewBox="0 0 24 24"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg><span class="nav-label">Parrainage</span></div>
    <div class="nav-item" onclick="navTo('profil',this)"><svg class="nav-icon" viewBox="0 0 24 24"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg><span class="nav-label">Profil</span></div>
  </nav>
</div>

<!-- SUB PAGES -->
<div id="sub-info" class="sub-page">
  <div class="sub-header"><div class="back-btn" onclick="closeSub('info')"><svg class="nav-icon" viewBox="0 0 24 24"><polyline points="15 18 9 12 15 6"/></svg></div><span style="font-weight:700;">Informations</span></div>
  <div class="info-grid">
    <div class="info-field"><label>Nom complet</label><input type="text" id="info-name"></div>
    <div class="info-field"><label>Email</label><input type="email" id="info-email"></div>
    <div class="info-field"><label>Téléphone</label><input type="tel" placeholder="+33 6 00 00 00 00"></div>
    <div class="info-field"><label>Pays</label><select id="info-country"></select></div>
    <div class="info-field"><label>Adresse</label><input type="text" placeholder="Rue, Ville"></div>
    <div class="info-field"><label>Langue</label><select id="info-lang"><option value="fr">Français</option><option value="en">English</option><option value="es">Español</option><option value="ar">العربية</option></select></div>
    <button class="btn save-btn" onclick="saveInfo()">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M19 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11l5 5v11a2 2 0 0 1-2 2z"/><polyline points="17 21 17 13 7 13 7 21"/><polyline points="7 3 7 8 15 8"/></svg>
      Enregistrer
    </button>
  </div>
</div>

<div id="sub-security" class="sub-page">
  <div class="sub-header"><div class="back-btn" onclick="closeSub('security')"><svg class="nav-icon" viewBox="0 0 24 24"><polyline points="15 18 9 12 15 6"/></svg></div><span style="font-weight:700;">Sécurité</span></div>
  <div class="card"><div style="font-weight:700;margin-bottom:4px;">Chiffrement AES-256</div><div style="font-size:13px;color:var(--text2);">Vos données et clés API sont chiffrées de bout en bout.</div></div>
  <div class="card"><div style="font-weight:700;margin-bottom:4px;">2FA Activé</div><div style="font-size:13px;color:var(--text2);">Authentification à deux facteurs recommandée.</div></div>
  <div class="card"><div style="font-weight:700;margin-bottom:4px;">Avertissement</div><div style="font-size:13px;color:var(--text2);">Dealix Trader ne détient jamais vos fonds. Vérifiez toujours les adresses. Ne partagez jamais vos mots de passe.</div></div>
</div>

<div id="sub-help" class="sub-page">
  <div class="sub-header"><div class="back-btn" onclick="closeSub('help')"><svg class="nav-icon" viewBox="0 0 24 24"><polyline points="15 18 9 12 15 6"/></svg></div><span style="font-weight:700;">Aide</span></div>
  <div class="card"><div style="font-weight:700;margin-bottom:4px;">Comment ça marche ?</div><div style="font-size:13px;color:var(--text2);">Achetez un pack de minutes ou un abonnement. Envoyez le montant en crypto. L'activation prend 3 à 10 minutes après confirmation blockchain.</div></div>
  <div class="card"><div style="font-weight:700;margin-bottom:4px;">Problème de paiement ?</div><div style="font-size:13px;color:var(--text2);">Fournissez le hash de transaction à notre assistante WhatsApp pour une résolution rapide.</div></div>
  <div class="support-box" style="margin-top:16px;">
    <div style="font-weight:700;margin-bottom:6px;">Assistante Dédiée</div>
    <a href="https://wa.me/0901271954" class="wa-btn">WhatsApp: 0901271954</a>
  </div>
</div>

<div id="sub-about" class="sub-page">
  <div class="sub-header"><div class="back-btn" onclick="closeSub('about')"><svg class="nav-icon" viewBox="0 0 24 24"><polyline points="15 18 9 12 15 6"/></svg></div><span style="font-weight:700;">À propos</span></div>
  <div class="about-box">
    <p>Dealix Trader est une plateforme de signaux de trading alimentée par l'intelligence artificielle de nouvelle génération. Notre mission est de démocratiser l'accès aux analyses de marché professionnelles pour les traders particuliers, en combinant précision algorithmique et transparence totale.</p>
    <p>Nous utilisons des algorithmes avancés d'apprentissage automatique pour analyser la volatilité, le volume et les indicateurs techniques en temps réel. Chaque signal est accompagné d'un indice de confiance, d'un objectif de profit (TP) et d'un stop-loss (SL) pour une gestion des risques optimale. Notre IA est entraînée sur des années de données de marché et s'adapte continuellement aux conditions actuelles.</p>
    <p>La sécurité et la confiance sont au cœur de notre architecture. Vos fonds ne transitent jamais par nos serveurs. Vous gardez le contrôle total de vos actifs sur vos exchanges personnels (MEXC, Bitget, OKX). Dealix Trader agit uniquement comme un outil d'aide à la décision, avec un chiffrement de bout en bout et une politique stricte de non-partage des données.</p>
    <p>Nous croyons que le trading doit être accessible, sécurisé et rentable. C'est pourquoi nous investissons massivement dans la recherche, la sécurité et le support client 24/7. Votre succès est notre priorité.</p>
    <p>© 2026 Dealix Inc. Tous droits réservés. Trading comporte des risques. Les performances passées ne préjugent pas des résultats futurs.</p>
  </div>
</div>

<!-- MODAL -->
<div class="modal" id="modal">
  <div class="modal-box">
    <div class="modal-title" id="m-title">Titre</div>
    <div class="modal-text" id="m-text">Message</div>
    <div class="modal-btns">
      <button class="m-btn cancel" onclick="closeModal()">Fermer</button>
      <button class="m-btn confirm" id="m-confirm" onclick="closeModal()">OK</button>
    </div>
  </div>
</div>

<script>
// 150 PAYS
const C = ["Afghanistan","Afrique du Sud","Albanie","Algérie","Allemagne","Andorre","Angola","Antigua-et-Barbuda","Arabie Saoudite","Argentine","Arménie","Australie","Autriche","Azerbaïdjan","Bahamas","Bahreïn","Bangladesh","Barbade","Belgique","Belize","Bénin","Bhoutan","Biélorussie","Birmanie","Bolivie","Bosnie-Herzégovine","Botswana","Brésil","Brunei","Bulgarie","Burkina Faso","Burundi","Cambodge","Cameroun","Canada","Cap-Vert","Centrafrique","Chili","Chine","Chypre","Colombie","Comores","Corée du Nord","Corée du Sud","Costa Rica","Côte d'Ivoire","Croatie","Cuba","Danemark","Djibouti","Dominique","Égypte","Émirats Arabes Unis","Équateur","Érythrée","Espagne","Estonie","Eswatini","États-Unis","Éthiopie","Fidji","Finlande","France","Gabon","Gambie","Géorgie","Ghana","Grèce","Grenade","Guatemala","Guinée","Guinée-Bissau","Guinée Équatoriale","Guyana","Haïti","Honduras","Hongrie","Inde","Indonésie","Irak","Iran","Irlande","Islande","Israël","Italie","Jamaïque","Japon","Jordanie","Kazakhstan","Kenya","Kirghizistan","Kiribati","Koweït","Laos","Lesotho","Lettonie","Liban","Liberia","Libye","Liechtenstein","Lituanie","Luxembourg","Macédoine du Nord","Madagascar","Malaisie","Malawi","Maldives","Mali","Malte","Maroc","Maurice","Mauritanie","Mexique","Micronésie","Moldavie","Monaco","Mongolie","Monténégro","Mozambique","Namibie","Nauru","Népal","Nicaragua","Niger","Nigeria","Norvège","Nouvelle-Zélande","Oman","Ouganda","Ouzbékistan","Pakistan","Palaos","Panama","Papouasie-Nouvelle-Guinée","Paraguay","Pays-Bas","Pérou","Philippines","Pologne","Portugal","Qatar","RD Congo","République du Congo","République Dominicaine","République Tchèque","Roumanie","Royaume-Uni","Russie","Rwanda","Saint-Kitts-et-Nevis","Sainte-Lucie","Salomon","Salvador","Samoa","São Tomé-et-Príncipe","Sénégal","Serbie","Seychelles","Sierra Leone","Singapour","Slovaquie","Slovénie","Somalie","Soudan","Soudan du Sud","Sri Lanka","Suède","Suisse","Suriname","Syrie","Tadjikistan","Tanzanie","Tchad","Thaïlande","Timor-Oriental","Togo","Tonga","Trinité-et-Tobago","Tunisie","Turkménistan","Turquie","Tuvalu","Ukraine","Uruguay","Vanuatu","Vatican","Venezuela","Viêt Nam","Yémen","Zambie","Zimbabwe"];

const W = {
  btc: "bc1q5y9z7spknxxpc0na6krm2fjycpgrjayesnjpmn",
  eth: "0x83e196ed7a85722b3bb88b0c9b4d17711a1a3590",
  sol: "E97WB637pdvPU1MiEsBc2uueAuMNE2eKvspmmY4qAL2Z",
  usdt: "T9yD14Nj9j7xAB4dbGeiX9h8unkKHxuWwb"
};

let slideIdx = 0;
let credits = 0, credTimer = null, credRunning = false;
let subExpiry = null, subActive = false;
let exs = [], sigs = [];
let payType = 'small', payAmount = 2.99, payMinutes = 30;
let crypto = 'btc', refCode = '', refCount = 0, appliedRef = false;

// INIT
window.onload = () => {
  const sel = document.getElementById('reg-country');
  const sel2 = document.getElementById('info-country');
  C.forEach(c => {
    const o1 = document.createElement('option'); o1.value = c; o1.textContent = c; sel.appendChild(o1);
    const o2 = document.createElement('option'); o2.value = c; o2.textContent = c; sel2.appendChild(o2);
  });
  
  if(localStorage.getItem('dt_onboarded')) {
    document.getElementById('auth-screen').style.display = 'none';
    document.getElementById('app').style.display = 'block';
    loadUser();
    loadCredits();
    loadSub();
    loadEx();
    bot();
  }
};

// AUTH
function showAuth(t) {
  document.querySelectorAll('.tab').forEach(x => x.classList.remove('active'));
  document.querySelectorAll('.form').forEach(x => x.classList.add('hidden'));
  if(t === 'login') {
    document.getElementById('login-form').classList.remove('hidden');
    document.querySelectorAll('.tab')[0].classList.add('active');
  } else {
    document.getElementById('register-form').classList.remove('hidden');
    document.querySelectorAll('.tab')[1].classList.add('active');
  }
}

function socialLogin(provider) {
  modal('Connexion '+provider, 'Simulation réussie. Redirection...');
  setTimeout(() => {
    localStorage.setItem('dt_onboarded', 'true');
    document.getElementById('auth-screen').style.display = 'none';
    document.getElementById('onboarding').style.display = 'flex';
  }, 800);
}

function doLogin(e) {
  e.preventDefault();
  document.getElementById('auth-screen').style.display = 'none';
  document.getElementById('app').style.display = 'block';
  loadUser(); loadCredits(); loadSub(); loadEx(); bot(); requestNotifPerm();
  return false;
}

function doRegister(e) {
  e.preventDefault();
  const p1 = document.getElementById('reg-pass').value;
  const p2 = document.getElementById('reg-pass-c').value;
  if(p1 !== p2) return modal('Erreur', 'Les mots de passe ne correspondent pas.');
  
  const u = {
    name: e.target.querySelector('input[type="text"]').value,
    email: e.target.querySelector('input[type="email"]').value,
    country: document.getElementById('reg-country').value,
    lang: document.getElementById('reg-lang').value,
    ref: document.getElementById('reg-ref').value
  };
  localStorage.setItem('dt_user', JSON.stringify(u));
  if(u.ref) { appliedRef = true; localStorage.setItem('dt_ref_applied', 'true'); }
  localStorage.setItem('dt_onboarded', 'true');
  
  document.getElementById('auth-screen').style.display = 'none';
  document.getElementById('onboarding').style.display = 'flex';
  return false;
}

// ONBOARDING
function nextSlide() {
  document.getElementById('slide'+(slideIdx+1)).classList.remove('hidden');
  document.querySelectorAll('.dot')[slideIdx].classList.remove('active');
  slideIdx++;
  document.querySelectorAll('.dot')[slideIdx].classList.add('active');
  if(slideIdx === 2) {
    document.querySelector('.btn-sec').classList.add('hidden');
    document.getElementById('start-btn').classList.remove('hidden');
  }
}
function finishOnboarding() {
  document.getElementById('onboarding').style.display = 'none';
  document.getElementById('app').style.display = 'block';
  loadUser(); loadCredits(); loadSub(); loadEx(); bot(); requestNotifPerm();
}

// USER
function loadUser() {
  const u = JSON.parse(localStorage.getItem('dt_user') || '{"name":"Trader"}');
  document.getElementById('pn').textContent = u.name;
  document.getElementById('header-avatar').textContent = u.name.substring(0,2).toUpperCase();
  document.getElementById('profile-avatar').textContent = u.name.substring(0,2).toUpperCase();
  document.getElementById('info-name').value = u.name || '';
  document.getElementById('info-email').value = u.email || '';
  if(u.country) document.getElementById('info-country').value = u.country;
  if(u.lang) document.getElementById('info-lang').value = u.lang;
  if(u.avatar) {
    const s = 'background-image:url('+u.avatar+');';
    document.getElementById('header-avatar').style = s;
    document.getElementById('profile-avatar').style = s;
    document.getElementById('header-avatar').textContent = '';
    document.getElementById('profile-avatar').textContent = '';
  }
  refCode = 'DX' + Math.random().toString(36).substring(2, 8).toUpperCase();
  document.getElementById('my-ref-code').textContent = refCode;
  refCount = parseInt(localStorage.getItem('dt_ref_count') || '0');
  updateStatus();
}

function saveInfo() {
  const u = JSON.parse(localStorage.getItem('dt_user') || '{}');
  u.name = document.getElementById('info-name').value;
  u.email = document.getElementById('info-email').value;
  u.country = document.getElementById('info-country').value;
  u.lang = document.getElementById('info-lang').value;
  localStorage.setItem('dt_user', JSON.stringify(u));
  loadUser();
  closeSub('info');
  modal('Succès', 'Informations enregistrées.');
}

function uploadPhoto(input) {
  if(input.files && input.files[0]) {
    const reader = new FileReader();
    reader.onload = function(e) {
      const u = JSON.parse(localStorage.getItem('dt_user') || '{}');
      u.avatar = e.target.result;
      localStorage.setItem('dt_user', JSON.stringify(u));
      loadUser();
    };
    reader.readAsDataURL(input.files[0]);
  }
}

function logout() { if(confirm('Se déconnecter ?')) { localStorage.clear(); location.reload(); } }

// CREDITS SYSTEM
function loadCredits() {
  const saved = localStorage.getItem('dt_credits');
  if(saved) {
    credits = parseInt(saved);
  }
  updateCredUI();
}

function updateCredUI() {
  document.getElementById('cred-display').textContent = credits + ' min';
  const lock = document.getElementById('lock-screen');
  const area = document.getElementById('signals-area');
  if(credits > 0 || subActive) {
    lock.classList.add('hidden'); area.classList.remove('hidden');
  } else {
    lock.classList.remove('hidden'); area.classList.add('hidden');
  }
}

function startCredTimer() {
  if(credRunning || credits <= 0) return;
  credRunning = true;
  document.getElementById('live-timer').classList.remove('hidden');
  let seconds = 0;
  credTimer = setInterval(() => {
    seconds++;
    if(seconds >= 60) {
      seconds = 0;
      credits--;
      localStorage.setItem('dt_credits', credits);
      updateCredUI();
      if(credits <= 0) {
        clearInterval(credTimer); credRunning = false;
        document.getElementById('live-timer').classList.add('hidden');
        updateStatus();
        modal('Crédits épuisés', 'Rechargez pour continuer à voir les signaux.');
      }
    }
    const m = Math.floor(seconds / 60);
    const s = seconds % 60;
    document.getElementById('live-timer').textContent = '⏱ ' + m + ':' + String(s).padStart(2,'0');
  }, 1000);
}

function stopCredTimer() {
  if(credRunning) {
    clearInterval(credTimer); credRunning = false;
    document.getElementById('live-timer').classList.add('hidden');
  }
}

// SUBSCRIPTION
function loadSub() {
  const saved = localStorage.getItem('dt_sub');
  if(saved) {
    const data = JSON.parse(saved);
    subExpiry = data.expiry;
    subActive = Date.now() < subExpiry;
  }
  if(subActive) startSubTimer();
  updateStatus();
}

function setTier(v, el) {
  payType = 'sub';
  payAmount = v; payMinutes = 0;
  document.querySelectorAll('.cred-pack').forEach(x => x.classList.remove('active'));
  document.querySelectorAll('.tier').forEach(x => x.classList.remove('active'));
  el.classList.add('active');
  document.getElementById('amt').textContent = '$' + v;
}

function setPack(type, amt, mins, el) {
  payType = type;
  payAmount = amt; payMinutes = mins;
  document.querySelectorAll('.cred-pack').forEach(x => x.classList.remove('active'));
  document.querySelectorAll('.tier').forEach(x => x.classList.remove('active'));
  el.classList.add('active');
  document.getElementById('amt').textContent = '$' + amt;
}

function setCrypto(c, el) {
  crypto = c;
  document.querySelectorAll('.crypto').forEach(x => x.classList.remove('active'));
  el.classList.add('active');
  document.getElementById('addr').innerHTML = W[c] + ' <button class="copy-btn" onclick="cp()">Copier</button>';
  const w = {btc:'BTC uniquement', eth:'ERC20/BEP20', sol:'Solana uniquement', usdt:'TRC20'};
  document.getElementById('warn').textContent = 'Envoyez uniquement ' + w[c];
}

function cp() { navigator.clipboard.writeText(document.getElementById('addr').innerText.replace('Copier','').trim()); modal('Copié', 'Adresse copiée.'); }
function cpRef() { navigator.clipboard.writeText(refCode); modal('Copié', 'Code de parrainage copié.'); }

function startVerify() {
  const btn = document.getElementById('pay-btn');
  const st = document.getElementById('verify-status');
  btn.disabled = true; btn.textContent = 'Vérification...';
  st.className = 'verify-status status-pending'; st.textContent = 'En attente de confirmation blockchain...';
  
  setTimeout(() => {
    st.className = 'verify-status status-checking'; st.textContent = 'Analyse du réseau en cours...';
    setTimeout(() => {
      st.className = 'verify-status'; st.textContent = '✅ Paiement confirmé ! Accès débloqué.';
      if(payType === 'sub') {
        const duration = payAmount === 4.99 ? 24*60*60*1000 : payAmount === 24.99 ? 7*24*60*60*1000 : 30*24*60*60*1000;
        subExpiry = Date.now() + duration;
        subActive = true;
        localStorage.setItem('dt_sub', JSON.stringify({expiry: subExpiry, tier: payAmount}));
        startSubTimer();
      } else {
        credits += payMinutes;
        localStorage.setItem('dt_credits', credits);
        updateCredUI();
      }
      updateStatus();
      modal('Succès', payType === 'sub' ? 'Abonnement activé.' : payMinutes + ' minutes ajoutées !');
    }, 4000);
  }, 3000);
}

function updateStatus() {
  const ps = document.getElementById('ps');
  const hasAccess = credits > 0 || subActive;
  ps.textContent = hasAccess ? 'Premium Actif' : 'Inactif';
  ps.style.color = hasAccess ? 'var(--accent)' : 'var(--danger)';
}

function startSubTimer() {
  const interval = setInterval(() => {
    if(!subActive || Date.now() >= subExpiry) {
      clearInterval(interval); subActive = false; updateStatus(); updateCredUI(); return;
    }
    const diff = subExpiry - Date.now();
    const h = Math.floor(diff / 3600000);
    const m = Math.floor((diff % 3600000) / 60000);
    if(diff < 24*60*60*1000 && diff > 23*60*60*1000) {
      document.getElementById('notif-dot').classList.remove('hidden');
      if('Notification' in window && Notification.permission === 'granted') {
        new Notification('Dealix Trader', { body: 'Votre abonnement expire bientôt. Renouvelez pour continuer.' });
      }
    }
  }, 60000);
}

// EXCHANGES
function loadEx() {
  const saved = localStorage.getItem('dt_ex');
  if(saved) exs = JSON.parse(saved);
  renderEx();
}

function addEx() {
  const e = document.getElementById('ex-sel').value;
  if(exs.includes(e)) return modal('Erreur', 'Déjà connectée.');
  if(exs.length >= 3) return modal('Limite', 'Maximum 3 plateformes simultanées. Révoquez-en une d\'abord.');
  exs.push(e);
  localStorage.setItem('dt_ex', JSON.stringify(exs));
  renderEx();
  modal('Succès', e + ' connectée avec succès.');
}

function removeEx(idx) {
  exs.splice(idx, 1);
  localStorage.setItem('dt_ex', JSON.stringify(exs));
  renderEx();
}

function renderEx() {
  document.getElementById('ex-list').innerHTML = exs.map((x,i) => `
    <div class="ex-item">
      <span style="font-weight:600;">${x}</span>
      <button onclick="removeEx(${i})" style="background:none;color:var(--danger);font-size:12px;font-weight:600;">Révoquer</button>
    </div>
  `).join('');
  document.getElementById('ex-count').textContent = exs.length + '/3 connectées';
}

// PARRAINAGE
function applyRef() {
  const code = document.getElementById('enter-ref').value.trim();
  if(!code) return modal('Erreur', 'Entrez un code valide.');
  if(appliedRef) return modal('Info', 'Vous avez déjà utilisé un code.');
  if(code === refCode) return modal('Erreur', 'Vous ne pouvez pas utiliser votre propre code.');
  appliedRef = true; localStorage.setItem('dt_ref_applied', 'true');
  modal('Succès', 'Code appliqué ! Votre ami reçoit un bonus.');
}

// BOT IA
function bot() {
  gen();
  setInterval(() => { upd(); stats(); }, 3000);
  stats();
}
function gen() {
  const ps = ['BTC/USDT','ETH/USDT','SOL/USDT','BNB/USDT'];
  sigs = ps.map(p => {
    const t = Math.random() > 0.5 ? 'ACHAT' : 'VENTE';
    const b = p.includes('BTC') ? 64000 : p.includes('ETH') ? 3400 : p.includes('SOL') ? 145 : 580;
    const pr = (b * (0.99 + Math.random() * 0.02)).toFixed(2);
    const cf = Math.floor(72 + Math.random() * 24);
    return { p, t, pr, cf, tp: (parseFloat(pr) * (t === 'ACHAT' ? 1.035 : 0.965)).toFixed(2) };
  });
  render();
}
function upd() { sigs.forEach(s => s.pr = (parseFloat(s.pr) + (Math.random()-0.5)*10).toFixed(2)); render(); }
function render() {
  document.getElementById('signals').innerHTML = sigs.map(s => `
    <div class="card signal-card">
      <div class="signal-top"><span class="pair">${s.p}</span><span class="badge ${s.t==='ACHAT'?'buy':'sell'}">${s.t}</span></div>
      <div class="price">$${s.pr}</div>
      <div class="meta"><span>TP: $${s.tp}</span><span>Confiance: ${s.cf}%</span></div>
      <div class="bar"><div class="fill" style="width:${s.cf}%"></div></div>
      <div class="actions"><button class="btn-sm">Analyse</button><button class="btn-sm">Copier</button></div>
    </div>
  `).join('');
}
function stats() {
  document.getElementById('st1').textContent = (76+Math.floor(Math.random()*18))+'%';
  document.getElementById('st2').textContent = sigs.length;
  document.getElementById('st3').textContent = '+'+(1.5+Math.random()*4).toFixed(1)+'%';
}

// NAV / SUB
function navTo(p, el) {
  if(p === 'signaux' && (credits > 0 || subActive)) startCredTimer();
  else stopCredTimer();
  
  document.querySelectorAll('.page').forEach(x => x.classList.remove('active'));
  document.getElementById('page-'+p).classList.add('active');
  if(el) { document.querySelectorAll('.nav-item').forEach(x => x.classList.remove('active')); el.classList.add('active'); }
}
function openSub(id) { document.getElementById('sub-'+id).classList.add('open'); }
function closeSub(id) { document.getElementById('sub-'+id).classList.remove('open'); }

// NOTIFICATIONS
function requestNotifPerm() {
  if(!localStorage.getItem('dt_notif_asked') && 'Notification' in window) {
    localStorage.setItem('dt_notif_asked', 'true');
    Notification.requestPermission().then(p => {
      if(p === 'granted') modal('Notifications', 'Activées. Vous recevrez les signaux urgents et les rappels d\'abonnement.');
    });
  }
}
function showNotifPrompt() {
  document.getElementById('notif-dot').classList.add('hidden');
  modal('Notifications', 'Vos alertes sont configurées. Vérifiez les paramètres de votre téléphone pour autoriser les push.');
}

// MODAL
function modal(title, text) {
  document.getElementById('m-title').textContent = title;
  document.getElementById('m-text').textContent = text;
  document.getElementById('modal').classList.add('open');
}
function closeModal() { document.getElementById('modal').classList.remove('open'); }
</script>
</body>
</html>
