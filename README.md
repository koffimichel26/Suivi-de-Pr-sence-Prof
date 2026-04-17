<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="theme-color" content="#0a6640">
<title>LMT — Absences Professeurs</title>
<link href="https://fonts.googleapis.com/css2?family=Lora:wght@600;700&family=Nunito:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<style>
:root {
  --vt:#0a6640;--vtc:#12a05e;--vtbg:#e8f5ee;
  --org:#e85d04;--orgbg:#fff1e6;
  --rge:#c1121f;--rgebg:#fce4e4;
  --bleu:#1d3557;--bleubg:#e8edf4;
  --bg:#f0f5f2;--card:#fff;
  --txt:#1a2e23;--txt2:#4a6358;--txt3:#8aa89a;
  --bord:#dde8e2;
  --r:16px;--rs:10px;
  --sh:0 2px 16px rgba(10,102,64,.09);
}
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
body{font-family:'Nunito',sans-serif;background:var(--bg);color:var(--txt);min-height:100dvh;overscroll-behavior:none}

/* HEADER */
.hdr{background:linear-gradient(135deg,#063a25 0%,#0a6640 55%,#12a05e 100%);color:#fff;padding:0 14px;height:62px;display:flex;align-items:center;justify-content:space-between;position:sticky;top:0;z-index:200;box-shadow:0 3px 16px rgba(0,0,0,.25)}
.hdr-left{display:flex;align-items:center;gap:10px}
.hdr-logo{width:40px;height:40px;border-radius:9px;background:#fff;padding:3px;display:flex;align-items:center;justify-content:center;flex-shrink:0;box-shadow:0 2px 8px rgba(0,0,0,.2)}
.hdr-logo img{width:100%;height:100%;object-fit:contain}
.hdr-info h1{font-family:'Lora',serif;font-size:.84rem;line-height:1.2}
.hdr-info span{font-size:.62rem;opacity:.75;letter-spacing:.06em;text-transform:uppercase}
.hdr-clock{font-size:.76rem;background:rgba(255,255,255,.15);padding:5px 9px;border-radius:20px;font-variant-numeric:tabular-nums}

/* BOTTOM NAV */
.bnav{position:fixed;bottom:0;left:0;right:0;z-index:200;background:#fff;border-top:1px solid var(--bord);display:flex;height:58px;box-shadow:0 -4px 20px rgba(10,102,64,.1);padding-bottom:env(safe-area-inset-bottom,0)}
.bni{flex:1;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:2px;border:none;background:none;cursor:pointer;position:relative;transition:all .15s;padding:5px 3px}
.bni .ico{font-size:1.25rem;transition:transform .2s}
.bni .lbl{font-size:.56rem;font-weight:700;color:var(--txt3);letter-spacing:.04em;text-transform:uppercase}
.bni.active .ico{transform:translateY(-2px)}
.bni.active .lbl{color:var(--vt)}
.bni .bdg{position:absolute;top:4px;right:calc(50% - 18px);background:var(--rge);color:#fff;font-size:.52rem;font-weight:800;padding:1px 5px;border-radius:10px;min-width:15px;text-align:center}
.bni .pip{position:absolute;bottom:3px;left:50%;transform:translateX(-50%);width:18px;height:3px;border-radius:2px;background:var(--vtc);opacity:0;transition:opacity .15s}
.bni.active .pip{opacity:1}

/* MAIN */
main{padding:14px 12px 76px}
.page{display:none;animation:fadeUp .22s ease}
.page.active{display:block}
@keyframes fadeUp{from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:translateY(0)}}

/* PAGE TITLE */
.ptitle{display:flex;align-items:center;justify-content:space-between;margin-bottom:12px}
.ptitle h2{font-family:'Lora',serif;font-size:1.25rem;color:var(--bleu)}
.ptitle p{font-size:.72rem;color:var(--txt2);margin-top:1px}

/* STAT CARDS */
.sgrid{display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-bottom:14px}
.sc{background:var(--card);border-radius:var(--r);padding:12px;box-shadow:var(--sh);display:flex;align-items:center;gap:9px;border-left:4px solid transparent;transition:transform .2s}
.sc:active{transform:scale(.97)}
.sc.g{border-color:var(--vtc)}.sc.o{border-color:var(--org)}.sc.r{border-color:var(--rge)}.sc.b{border-color:var(--bleu)}
.sc-ico{width:38px;height:38px;border-radius:9px;display:flex;align-items:center;justify-content:center;font-size:1rem;flex-shrink:0}
.sc.g .sc-ico{background:var(--vtbg)}.sc.o .sc-ico{background:var(--orgbg)}.sc.r .sc-ico{background:var(--rgebg)}.sc.b .sc-ico{background:var(--bleubg)}
.sc-val{font-size:1.5rem;font-weight:800;line-height:1}
.sc-lbl{font-size:.65rem;color:var(--txt2);font-weight:600;margin-top:2px}

/* CARD */
.card{background:var(--card);border-radius:var(--r);box-shadow:var(--sh);margin-bottom:12px;overflow:hidden}
.card-hd{padding:12px 13px 9px;border-bottom:1px solid var(--bord);display:flex;align-items:center;justify-content:space-between}
.card-hd h3{font-size:.88rem;font-weight:800;color:var(--bleu)}
.card-hd a{font-size:.73rem;color:var(--vtc);font-weight:700}

/* ABS ITEMS */
.abs-item{padding:11px 13px;border-bottom:1px solid #f0f5f2;display:flex;gap:9px;align-items:flex-start}
.abs-item:last-child{border-bottom:none}
.abs-dot{width:8px;height:8px;border-radius:50%;background:var(--vtc);margin-top:5px;flex-shrink:0}
.abs-dot.org{background:var(--org)}.abs-dot.red{background:var(--rge)}
.abs-name{font-size:.83rem;font-weight:700;line-height:1.2}
.abs-sub{font-size:.7rem;color:var(--txt2);margin-top:2px}
.abs-tags{display:flex;flex-wrap:wrap;gap:4px;margin-top:4px}
.abs-meta{margin-left:auto;text-align:right;flex-shrink:0}
.abs-date{font-size:.66rem;color:var(--txt3);font-weight:600}

/* TAGS */
.tag{display:inline-flex;align-items:center;padding:2px 7px;border-radius:20px;font-size:.63rem;font-weight:700}
.tg{background:var(--vtbg);color:var(--vt)}.to{background:var(--orgbg);color:var(--org)}.tr{background:var(--rgebg);color:var(--rge)}.tb{background:var(--bleubg);color:var(--bleu)}

/* FORM */
.fgrp{display:flex;flex-direction:column;gap:4px;margin-bottom:11px}
.fgrp label{font-size:.73rem;font-weight:700;color:var(--txt2);letter-spacing:.02em}
input,select,textarea{border:1.5px solid var(--bord);border-radius:var(--rs);padding:11px 11px;font-family:'Nunito',sans-serif;font-size:.88rem;color:var(--txt);background:var(--bg);width:100%;appearance:none;-webkit-appearance:none;transition:border .2s,box-shadow .2s;outline:none}
input:focus,select:focus,textarea:focus{border-color:var(--vtc);box-shadow:0 0 0 3px rgba(18,160,94,.12);background:#fff}
.chips{display:flex;flex-wrap:wrap;gap:6px}
.chip{padding:7px 10px;border:1.5px solid var(--bord);border-radius:20px;font-size:.72rem;font-weight:700;cursor:pointer;background:#fff;user-select:none;transition:all .15s;touch-action:manipulation}
.chip:active{transform:scale(.95)}
.chip.on{background:var(--vt);color:#fff;border-color:var(--vt)}

/* BUTTONS */
.btn{padding:12px 18px;border-radius:var(--rs);font-family:'Nunito',sans-serif;font-size:.86rem;font-weight:800;cursor:pointer;border:none;display:flex;align-items:center;justify-content:center;gap:6px;transition:all .2s;touch-action:manipulation;width:100%}
.btn:active{transform:scale(.97)}
.bp{background:var(--vt);color:#fff}.bo{background:var(--org);color:#fff}.bs{background:var(--bg);color:var(--txt2);border:1.5px solid var(--bord)}.br{background:var(--rge);color:#fff}.bwa{background:#25d366;color:#fff}.bsms{background:var(--org);color:#fff}.bprov{background:var(--bleu);color:#fff}
.g2{display:grid;grid-template-columns:1fr 1fr;gap:7px}
.g1{display:flex;flex-direction:column;gap:7px}

/* ALERTE BLOCK */
.alerte-block{background:linear-gradient(135deg,var(--vt) 0%,var(--vtc) 100%);border-radius:var(--r);padding:15px;margin-top:12px;color:#fff}
.alerte-block h3{font-size:.92rem;font-weight:800;margin-bottom:3px}
.alerte-block p{font-size:.76rem;opacity:.85;margin-bottom:11px}
.alerte-block .btn{background:rgba(255,255,255,.18);color:#fff;border:1px solid rgba(255,255,255,.3)}
.alerte-block .bwa{background:#1db954;border-color:#1db954}
.alerte-block .bsms{background:rgba(232,93,4,.9);border-color:transparent}
.alerte-block .bprov{background:rgba(29,53,87,.9);border-color:transparent}
.alerte-block .borg-api{background:#ff6600;border-color:transparent}

/* RATTRAPAGE BOX */
.rt-box{background:#fffbf0;border:1.5px dashed #f4a261;border-radius:var(--rs);padding:12px 13px;margin-top:9px}
.rt-box h4{font-size:.76rem;font-weight:800;color:var(--org);margin-bottom:8px;display:flex;align-items:center;gap:5px}
.rt-info{display:flex;align-items:center;gap:5px;margin-top:5px;padding:5px 8px;background:#fffbf0;border-radius:6px;font-size:.7rem;color:var(--org);font-weight:700;border-left:3px solid var(--org)}

/* DESTINATAIRE WA */
.dest-card{background:var(--card);border-radius:var(--r);box-shadow:var(--sh);padding:14px;margin-bottom:12px}
.dest-card h3{font-size:.88rem;font-weight:800;color:var(--bleu);margin-bottom:12px;display:flex;align-items:center;gap:6px}
.dest-item{display:flex;align-items:center;gap:9px;padding:9px 0;border-bottom:1px solid var(--bord)}
.dest-item:last-child{border-bottom:none}
.dest-info{flex:1;min-width:0}
.dest-name{font-size:.82rem;font-weight:700}
.dest-role{font-size:.68rem;color:var(--txt2)}
.dest-tel{font-size:.74rem;color:var(--vtc);font-weight:600;margin-top:1px}

/* CONVOCATION */
.conv-box{background:#e8edf4;border-radius:var(--rs);padding:12px 13px;margin-top:10px;border-left:4px solid var(--bleu)}
.conv-box h4{font-size:.76rem;font-weight:800;color:var(--bleu);margin-bottom:8px}

/* STATS */
.bar-row{display:flex;align-items:center;gap:7px;margin-bottom:9px;font-size:.75rem}
.bar-lbl{width:105px;flex-shrink:0;color:var(--txt2);overflow:hidden;text-overflow:ellipsis;white-space:nowrap;font-weight:600}
.bar-track{flex:1;height:7px;background:var(--bg);border-radius:4px;overflow:hidden}
.bar-fill{height:100%;border-radius:4px;transition:width 1s ease}
.bar-val{width:20px;text-align:right;font-weight:800;color:var(--txt);font-size:.72rem}
.top-item{display:flex;align-items:center;gap:9px;padding:9px 11px;background:var(--bg);border-radius:var(--rs);margin-bottom:7px}
.top-rank{font-size:1rem;width:22px}
.top-nm{font-size:.78rem;font-weight:700;flex:1}
.top-ct{font-size:.95rem;font-weight:800;color:var(--org)}

/* TOAST */
#toasts{position:fixed;bottom:68px;left:12px;right:12px;z-index:999;display:flex;flex-direction:column;gap:7px}
.toast{background:#1a2e23;color:#fff;padding:11px 13px;border-radius:var(--rs);font-size:.8rem;line-height:1.4;display:flex;align-items:flex-start;gap:8px;box-shadow:0 8px 24px rgba(0,0,0,.22);border-left:4px solid var(--vtc);animation:toastIn .3s ease}
.toast.o{border-left-color:var(--org)}.toast.r{border-left-color:var(--rge)}
@keyframes toastIn{from{transform:translateY(16px);opacity:0}to{transform:translateY(0);opacity:1}}

/* MODAL */
.modal-bg{display:none;position:fixed;inset:0;background:rgba(10,30,20,.6);z-index:500;align-items:flex-end;justify-content:center;backdrop-filter:blur(3px)}
.modal-bg.open{display:flex}
.modal{background:#fff;border-radius:var(--r) var(--r) 0 0;padding:22px 18px;width:100%;max-height:82vh;overflow-y:auto;animation:slideUp .3s ease}
@keyframes slideUp{from{transform:translateY(100%)}to{transform:translateY(0)}}
.modal-handle{width:38px;height:4px;background:var(--bord);border-radius:2px;margin:0 auto 14px}
.modal h3{font-family:'Lora',serif;font-size:1.05rem;color:var(--bleu);margin-bottom:7px}
.modal p{font-size:.82rem;color:var(--txt2);margin-bottom:14px;line-height:1.5}
.modal-btns{display:flex;gap:7px}
.modal-btns .btn{flex:1}

/* SEARCH */
.sbar{display:flex;gap:7px;margin-bottom:11px;align-items:center}
.sbar input{flex:1}
.sbar select{width:auto;min-width:120px;font-size:.76rem;padding:10px 7px}

/* SETTINGS */
.scard{background:var(--card);border-radius:var(--r);box-shadow:var(--sh);padding:14px;margin-bottom:11px}
.scard h3{font-size:.88rem;font-weight:800;color:var(--bleu);margin-bottom:13px;display:flex;align-items:center;gap:6px}
.api-st{display:flex;align-items:center;gap:5px;font-size:.76rem;padding:7px 11px;border-radius:var(--rs);background:var(--vtbg);color:var(--vt);font-weight:700;margin-bottom:9px}
.api-st.off{background:var(--rgebg);color:var(--rge)}
.empty{text-align:center;padding:28px 14px;color:var(--txt3)}
.empty-ico{font-size:2.2rem;margin-bottom:7px;opacity:.5}
.empty p{font-size:.8rem}

/* ════ RAPPORT PRINT ════ */
@media print {
  .hdr,.bnav,#toasts,.modal-bg,.alerte-block,.sbar,.btn,
  #pg-bord,#pg-saisie,#pg-stats,#pg-contacts,#pg-params { display:none!important }
  body{background:#fff;font-size:11pt;font-family:Arial,sans-serif}
  main{padding:0}
  #pg-historique{display:block!important}
  .page{display:block!important}
  .print-wrap{display:block!important}
  .card{box-shadow:none;border:none}
  .abs-item,.rapport-item{break-inside:avoid}
}
.print-wrap{display:none}

/* Tableau rapport */
.rpt-page { font-family: Arial, sans-serif; }
.rpt-entete {
  border: 2px solid #000; padding: 10px 14px; margin-bottom: 14px; text-align: center;
}
.rpt-entete .lycee { font-size: 13pt; font-weight: bold; text-transform: uppercase; letter-spacing: .05em; }
.rpt-entete .annee { font-size: 10pt; margin-top: 3px; }
.rpt-entete .titre { font-size: 11pt; font-weight: bold; margin-top: 5px; text-decoration: underline; }
.rpt-table { width: 100%; border-collapse: collapse; font-size: 9pt; }
.rpt-table th { background: #0a6640; color: #fff; padding: 6px 5px; text-align: center; border: 1px solid #555; font-size: 8.5pt; }
.rpt-table td { padding: 5px 5px; border: 1px solid #aaa; text-align: center; vertical-align: middle; }
.rpt-table tr:nth-child(even) td { background: #f5faf7; }
.rpt-footer { margin-top: 24px; display: flex; justify-content: space-between; font-size: 9pt; }
.rpt-footer .sig { text-align: center; min-width: 180px; }
.rpt-footer .sig .sig-line { border-top: 1px solid #333; margin-top: 40px; padding-top: 4px; font-weight: bold; font-size: 8.5pt; }
</style>
</head>
<body>

<header class="hdr">
  <div class="hdr-left">
    <div class="hdr-logo"><img id="logoImg" src="" alt="LMT"/></div>
    <div class="hdr-info">
      <h1>Lycée Moderne de Treichville</h1>
      <span>Suivi Absences · Professeurs</span>
    </div>
  </div>
  <div id="clock" class="hdr-clock">--:--</div>
</header>

<main>

  <!-- ░░ TABLEAU DE BORD ░░ -->
  <div class="page active" id="pg-bord">
    <div class="ptitle">
      <div><h2>Tableau de bord</h2><p id="date-txt">…</p></div>
      <button class="btn bp" style="width:auto;padding:8px 13px;font-size:.76rem" onclick="goPage('saisie')">➕ Signaler</button>
    </div>
    <div class="sgrid">
      <div class="sc g"><div class="sc-ico">📅</div><div><div class="sc-val" id="s-auj">0</div><div class="sc-lbl">Aujourd'hui</div></div></div>
      <div class="sc o"><div class="sc-ico">📆</div><div><div class="sc-val" id="s-sem">0</div><div class="sc-lbl">Cette semaine</div></div></div>
      <div class="sc r"><div class="sc-ico">📊</div><div><div class="sc-val" id="s-mois">0</div><div class="sc-lbl">Ce mois</div></div></div>
      <div class="sc b"><div class="sc-ico">👨‍🏫</div><div><div class="sc-val" id="s-profs">0</div><div class="sc-lbl">Prof. concernés</div></div></div>
    </div>
    <div class="card">
      <div class="card-hd"><h3>🕐 Absences récentes</h3><a href="#" onclick="goPage('historique');return false">Tout voir →</a></div>
      <div id="list-recent"></div>
    </div>
    <div class="card">
      <div class="card-hd"><h3>🔄 Rattrapages planifiés</h3><span class="tag tg" id="rt-count">0</span></div>
      <div id="list-rt"></div>
    </div>
  </div>

  <!-- ░░ SAISIE ░░ -->
  <div class="page" id="pg-saisie">
    <div class="ptitle"><div><h2>Signaler absence</h2><p>Remplir et envoyer alertes</p></div></div>
    <div class="card" style="padding:15px">
      <div class="fgrp"><label>Date *</label><input type="date" id="f-date"></div>
      <div class="fgrp"><label>Professeur *</label><select id="f-prof"><option value="">— Choisir —</option></select></div>
      <div class="fgrp"><label>Discipline *</label>
        <select id="f-disc"><option value="">— Choisir —</option>
          <option>Français</option><option>Anglais</option><option>Espagnol</option><option>Allemand</option>
          <option>Histoire/Géographie</option><option>Philosophie</option><option>Mathématiques</option>
          <option>Physique/Chimie</option><option>SVT</option><option>Arts Plastiques</option>
          <option>Musique</option><option>EPS</option><option>EDHC</option><option>TIC</option>
        </select>
      </div>
      <div class="fgrp"><label>Classe *</label>
        <select id="f-classe"><option value="">— Choisir —</option>
          <optgroup label="6ème"><option>6e1</option><option>6e2</option><option>6e3</option><option>6e4</option><option>6e5</option><option>6e6</option></optgroup>
          <optgroup label="5ème"><option>5e1</option><option>5e2</option><option>5e3</option><option>5e4</option><option>5e5</option><option>5e6</option></optgroup>
          <optgroup label="4ème"><option>4e1</option><option>4e2</option><option>4e3</option><option>4e4</option><option>4e5</option><option>4e6</option></optgroup>
          <optgroup label="3ème"><option>3e1</option><option>3e2</option><option>3e3</option><option>3e4</option><option>3e5</option><option>3e6</option><option>3e7</option><option>3e8</option></optgroup>
          <optgroup label="Seconde"><option>2ndeA1</option><option>2ndeA2</option><option>2ndeC1</option><option>2ndeC2</option><option>2ndeC3</option><option>2ndeC4</option><option>2ndeC5</option></optgroup>
          <optgroup label="Première"><option>1èreA</option><option>1èreC</option><option>1èreD1</option><option>1èreD2</option><option>1èreD3</option><option>1èreD4</option><option>1èreD5</option></optgroup>
          <optgroup label="Terminale"><option>TleA</option><option>TleC</option><option>TleD1</option><option>TleD2</option><option>TleD3</option><option>TleD4</option><option>TleD5</option></optgroup>
        </select>
      </div>
      <div class="fgrp"><label>Motif</label>
        <select id="f-motif"><option value="">Non précisé</option>
          <option>Maladie</option><option>Absence injustifiée</option>
          <option>Mission officielle</option><option>Autorisation spéciale</option><option>Autre</option>
        </select>
      </div>
      <div class="fgrp">
        <label>Plages horaires d'absence *</label>
        <div class="chips">
          <span class="chip" onclick="tog(this)" data-v="07h30-08h25">07h30–08h25</span>
          <span class="chip" onclick="tog(this)" data-v="08h25-09h20">08h25–09h20</span>
          <span class="chip" onclick="tog(this)" data-v="09h20-10h15">09h20–10h15</span>
          <span class="chip" onclick="tog(this)" data-v="10h30-11h25">10h30–11h25</span>
          <span class="chip" onclick="tog(this)" data-v="11h25-12h20">11h25–12h20</span>
          <span class="chip" onclick="tog(this)" data-v="12h40-13h35">12h40–13h35</span>
          <span class="chip" onclick="tog(this)" data-v="13h35-14h30">13h35–14h30</span>
          <span class="chip" onclick="tog(this)" data-v="14h30-15h25">14h30–15h25</span>
          <span class="chip" onclick="tog(this)" data-v="15h25-16h20">15h25–16h20</span>
        </div>
      </div>
      <div class="rt-box">
        <h4>🔄 Planifier le rattrapage</h4>
        <div class="fgrp"><label>Date de rattrapage</label><input type="date" id="f-rt-date"></div>
        <div class="fgrp"><label>Plage horaire de rattrapage</label>
          <select id="f-rt-plage"><option value="">— Choisir —</option>
            <option>07h30-08h25</option><option>08h25-09h20</option><option>09h20-10h15</option>
            <option>10h30-11h25</option><option>11h25-12h20</option><option>12h40-13h35</option>
            <option>13h35-14h30</option><option>14h30-15h25</option><option>15h25-16h20</option>
          </select>
        </div>
        <div class="fgrp"><label>Salle de rattrapage</label><input type="text" id="f-rt-salle" placeholder="Ex: Salle 12, CDI…"></div>
      </div>
      <div class="fgrp" style="margin-top:10px"><label>Observations</label><textarea id="f-obs" rows="2" placeholder="Remarques complémentaires…"></textarea></div>
      <div style="margin-top:12px;display:flex;gap:7px">
        <button class="btn bs" style="flex:0 0 auto;width:auto;padding:11px 14px" onclick="resetForm()">↺</button>
        <button class="btn bp" onclick="enregistrer()">💾 Enregistrer</button>
      </div>
    </div>

    <div class="alerte-block" id="bloc-alerte" style="display:none">
      <h3>📣 Envoyer les alertes</h3>
      <p>Absence enregistrée. Sélectionnez le mode d'envoi.</p>
      <div class="g2" style="margin-bottom:7px">
        <button class="btn bsms" onclick="envSMS('prof')">📱 SMS Prof.</button>
        <button class="btn bwa" onclick="envWA('prof')">💬 WA Prof.</button>
        <button class="btn bprov" onclick="envSMS('prov')">🏫 SMS Prov.</button>
        <button class="btn bwa" onclick="envWA('prov')">💬 WA Prov.</button>
      </div>
      <button class="btn" style="margin-bottom:7px;background:#1a237e;border-color:transparent" onclick="envConvocation()">📨 Envoyer convocation WA (tous destinataires)</button>
      <button class="btn borg-api" onclick="envAPIorange()">📡 Orange CI API — Auto SMS</button>
    </div>
  </div>

  <!-- ░░ HISTORIQUE / RAPPORT ░░ -->
  <div class="page" id="pg-historique">
    <div class="ptitle">
      <div><h2>Historique</h2><p>Absences enregistrées</p></div>
      <div style="display:flex;gap:6px">
        <button class="btn bs" style="width:auto;padding:8px 11px;font-size:.73rem" onclick="exportCSV()">📥</button>
        <button class="btn bp" style="width:auto;padding:8px 11px;font-size:.73rem" onclick="printRapport()">🖨️ PDF</button>
      </div>
    </div>
    <div class="sbar">
      <input type="text" id="rech" placeholder="🔍 Chercher…" oninput="filtrer()">
      <select id="filt-disc" onchange="filtrer()">
        <option value="">Toutes</option>
        <option>Français</option><option>Mathématiques</option><option>Anglais</option>
        <option>Physique/Chimie</option><option>SVT</option><option>Histoire/Géographie</option>
      </select>
    </div>
    <div id="list-historique"></div>

    <!-- RAPPORT IMPRIMABLE -->
    <div class="print-wrap" id="rapport-print"></div>
  </div>

  <!-- ░░ CONTACTS / DESTINATAIRES ░░ -->
  <div class="page" id="pg-contacts">
    <div class="ptitle"><div><h2>Destinataires</h2><p>Numéros WhatsApp &amp; convocations</p></div></div>

    <div class="dest-card">
      <h3>📋 Paramètres de convocation</h3>
      <div class="fgrp"><label>Nom de l'ACE (Adjoint au Chef d'Établissement)</label><input type="text" id="d-ace-nom" placeholder="M./Mme Nom Prénom"></div>
      <div class="fgrp"><label>WhatsApp ACE</label><input type="tel" id="d-ace-wa" placeholder="+225 07 …"></div>
      <div class="fgrp"><label>Date de convocation (par défaut)</label><input type="date" id="d-conv-date"></div>
      <div class="fgrp"><label>Heure de convocation</label>
        <select id="d-conv-heure">
          <option value="">— Choisir l'heure —</option>
          <option>07h30</option><option>08h00</option><option>09h00</option><option>10h00</option>
          <option>11h00</option><option>12h00</option><option>13h00</option><option>14h00</option>
          <option>15h00</option><option>16h00</option>
        </select>
      </div>
      <button class="btn bp" onclick="saveContacts()">💾 Sauvegarder</button>
    </div>

    <div class="dest-card">
      <h3>➕ Ajouter un destinataire</h3>
      <div class="fgrp"><label>Nom et prénom</label><input type="text" id="nd-nom" placeholder="Nom Prénom…"></div>
      <div class="fgrp"><label>Rôle / Fonction</label>
        <select id="nd-role">
          <option>Proviseur</option><option>Proviseur Adjoint / ACE</option>
          <option>Directeur des études</option><option>Censeur</option>
          <option>Chef de département</option><option>Autre</option>
        </select>
      </div>
      <div class="fgrp"><label>Numéro WhatsApp</label><input type="tel" id="nd-wa" placeholder="+225 07 …"></div>
      <div class="fgrp"><label>Numéro SMS</label><input type="tel" id="nd-sms" placeholder="+225 07 …"></div>
      <button class="btn bp" onclick="ajouterDest()">➕ Ajouter</button>
    </div>

    <div id="liste-dests"></div>
  </div>

  <!-- ░░ STATS ░░ -->
  <div class="page" id="pg-stats">
    <div class="ptitle"><div><h2>Statistiques</h2><p>Analyse des données</p></div></div>
    <div class="card" style="padding:15px;margin-bottom:12px">
      <h3 style="font-size:.78rem;font-weight:800;color:var(--txt2);text-transform:uppercase;letter-spacing:.07em;margin-bottom:11px">📚 Par discipline</h3>
      <div id="ch-disc"></div>
    </div>
    <div class="card" style="padding:15px;margin-bottom:12px">
      <h3 style="font-size:.78rem;font-weight:800;color:var(--txt2);text-transform:uppercase;letter-spacing:.07em;margin-bottom:11px">🏆 Top 5 professeurs</h3>
      <div id="ch-top"></div>
    </div>
    <div class="card" style="padding:15px;margin-bottom:12px">
      <h3 style="font-size:.78rem;font-weight:800;color:var(--txt2);text-transform:uppercase;letter-spacing:.07em;margin-bottom:11px">🕐 Par plage horaire</h3>
      <div id="ch-hr"></div>
    </div>
  </div>

  <!-- ░░ PARAMÈTRES ░░ -->
  <div class="page" id="pg-params">
    <div class="ptitle"><div><h2>Paramètres</h2><p>Configuration</p></div></div>
    <div class="scard">
      <h3>🏫 Établissement</h3>
      <div class="fgrp"><label>Année scolaire</label><input type="text" id="p-annee" placeholder="Ex: 2025-2026"></div>
      <div class="fgrp"><label>Nom du Proviseur</label><input type="text" id="p-prov-nom" placeholder="M./Mme …"></div>
      <div class="fgrp"><label>Tél. Proviseur (SMS)</label><input type="tel" id="p-tel" placeholder="+225 07 …"></div>
      <div class="fgrp"><label>WhatsApp Proviseur</label><input type="tel" id="p-wa" placeholder="+225 07 …"></div>
      <button class="btn bp" onclick="saveParams()">💾 Sauvegarder</button>
    </div>
    <div class="scard">
      <h3>📡 API Orange CI</h3>
      <div id="api-st" class="api-st off">⚠️ API non configurée</div>
      <p style="font-size:.76rem;color:var(--txt2);margin-bottom:11px;line-height:1.5">Obtenez vos identifiants sur <strong>developer.orange.com</strong> → SMS Messaging API.</p>
      <div class="fgrp"><label>Client ID</label><input type="text" id="p-cid" placeholder="Votre Client ID"></div>
      <div class="fgrp"><label>Client Secret</label><input type="password" id="p-csec" placeholder="••••••••"></div>
      <div class="fgrp"><label>Numéro expéditeur</label><input type="tel" id="p-sender" placeholder="+225 …"></div>
      <div class="g2">
        <button class="btn bs" onclick="testerAPI()">🔔 Tester</button>
        <button class="btn bp" onclick="saveParams()">💾 Sauvegarder</button>
      </div>
    </div>
    <div class="scard">
      <h3>⚠️ Données</h3>
      <button class="btn br" onclick="confirmReset()">🗑️ Effacer toutes les données</button>
    </div>
  </div>

</main>

<!-- BOTTOM NAV -->
<nav class="bnav">
  <button class="bni active" id="bn-bord" onclick="goPage('bord')"><span class="ico">📊</span><span class="lbl">Bord</span><span class="pip"></span></button>
  <button class="bni" id="bn-saisie" onclick="goPage('saisie')"><span class="ico">➕</span><span class="lbl">Saisir</span><span class="pip"></span></button>
  <button class="bni" id="bn-historique" onclick="goPage('historique')"><span class="ico">📋</span><span class="lbl">Rapport</span><span class="bdg" id="bdb">0</span><span class="pip"></span></button>
  <button class="bni" id="bn-contacts" onclick="goPage('contacts')"><span class="ico">👥</span><span class="lbl">Contacts</span><span class="pip"></span></button>
  <button class="bni" id="bn-stats" onclick="goPage('stats')"><span class="ico">📈</span><span class="lbl">Stats</span><span class="pip"></span></button>
</nav>

<div class="modal-bg" id="modal">
  <div class="modal">
    <div class="modal-handle"></div>
    <h3 id="m-title"></h3><p id="m-body"></p>
    <div class="modal-btns">
      <button class="btn bs" onclick="closeModal()">Annuler</button>
      <button class="btn br" id="m-ok">Confirmer</button>
    </div>
  </div>
</div>

<div id="toasts"></div>

<script>
// ══════════════════ CONSTANTES ══════════════════
const PROFS=["Adjé Aguieby Joseph Louis P.","Ahouma Hervé","Aké N'guessan Parfait","Amankou Née Brou Sialou Arsène Geneviève","Andoh N'guessan Ghislain-Paul","Anoh Paul Emile","Assandé Hamiam César","Attry Koffi Julien","Bah Bi Ya Blaise","Balla Dembélé","Bamba Idrissa","Bandaman née Konan Ahou Clémentine","Biegoua Djoman Emmanuel","Boni Kamenan Jacques","Boni Nguessan Arsene","Brou Bangah Marcel","Camara née Gbané Awa","Cisse née Kone Fatoumata","Cisse Sarah Myriam","Cissé Ibrahima","Coulibaly Bakary","Coulibaly née Ouattara Rokia","Daro Djibril","Dey Noélie Nadège","Diallo Aichata","Diarassouba Inza","Diomande Sra Gouane","Djirieoulou Juldas","Eba née Kouame Ouassara Aya Jeanne","Eby Kouah Laurent","Effi Assande Eric","Ehoussou Hermann Michel","Ehui Konin Yves Pacôme","Essoubo Anouman Aime","Ettien Gnigouan Desire","Fadiga Mouhamed dit Douty","Fagoma Coulibaly","Fofana nee Gbahi Georgette","Gah epse Touré Kleon Marthe Esther","Gaudet Gaubaud Jean Marc","Gbaka Justine","Godehi Gnahoré Serge","Gomeu Minson Peguy","Guei Kelagnon Celestin","Gueu née Gogon Audrez","Guia Zouheudy Ghislain","Hugues Silvere Monnet","Kadjo Monson Jeanne d'Arc Epouse N'goran","Kamagate Adama","Klioua Cyrille Parfait","Kobenan Kra Akossua Kan Benedicte","Koffi Kablan Ferdinand","Koffi Konan Eric","Koffi Kouadio Anselme","Koko N'guessan Francois","Konan Kouame Williams","Kone Kassoum","Koné Lassana","Koné N'gorogoh Soumaila","Koua Anouma Cyrille","Kouadio Adou Thierry","Kouadio Epouse Yao Apo Jeannette","Kouadio Sery Christian","Kouakou Adjoumane","Kouakou Khofi Serge","Kouakou Koffi Ben","Kouakou Kouame David","Kouame Marnu Kouakou","Kouao Kouamé Norbert","Kouassi Odje Gobey Diane Marie Sylvestre","Kouyaté Kassoum","Kpla Kouadio Jean Fiacre Hermann","Kplohi née Diouga Mireille Joelle","Kra née Kahouma Nicole","Legbey Kouhonon Odile","Loba Kpassi Guillaume","Loukou Kouakou Urbain","Louoba Tiahue Adolphe","Mahan Hortense","Mel Mira Juliana","Mme Adom née Miézan Obrou Félicité","Mme Nahounou A. K. Sonia Valérie","Monnet Monnet","Monney Achiboni Romain","Monsekea nee Kouassi Akoua Ange","Monssan Eric Varèze","N'doua Konan Yves","N'guessan Kouamé Germain","N'guessan Kouassi Jérémi","Nabi Nongassida Isaac","Nando Oro Anne-Nathalie","Onamon Goua Christophe","Ouabio Stephane Serge","Ouattara Grâce Magnon Sita","Ouattara Yelanfi Cecile","Oulai Epse Yoman Keadjouhi Prudence","Oumar Fall","Ouol Lazeni Touré","Oussou Kouame Medard","Paul Yao Celestin","Quenum Elida Zita Valerie","Rebiere-Idiado Cheick Amed Andre","Saliou Fatahou","Samake Madous","Segui Agoh Françoise Micheline","Sekongo Ibrahim Kiklotialema","Siapo Kouassi","Silue Wakourgo Fanta","Siro Serges Hubert","Soffo Bertin","Soro Lacina","Soro Tchohona Valy","Soumahoro Seidou","Tano Serge","Tiene Mamadou","Touali Paulin","Toure Mamaro","Touré Bangaly","Touré Dramane Jean-François","Traore Epse Egue Mariame","Traore Fanta","Traore Ramatou","Yao Blé Larissa","Yao Dago Hubert","Yao Yao Alain-Claude","Yao Yves Cesar","Yatte Acho Gilles","Yoboue Atchelo Pascal","Yoboué Ahou Lucie Murielle Pulchérie","Zamblé Bi Boni Clermont","Zianeie Dethod Elodie","Zobo Epse Koudou Atte Felicite","Zoma Lydie Louise"];

let absences = JSON.parse(localStorage.getItem('lmt3-abs')||'[]');
let params   = JSON.parse(localStorage.getItem('lmt3-params')||'{}');
let notifs   = JSON.parse(localStorage.getItem('lmt3-notifs')||'[]');
let dests    = JSON.parse(localStorage.getItem('lmt3-dests')||'[]');
let contacts = JSON.parse(localStorage.getItem('lmt3-contacts')||'{}');
let lastId   = null;
let reportNo = parseInt(localStorage.getItem('lmt3-rptno')||'1');

const LOGO_B64 = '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';

// ══════════════════ INIT ══════════════════
function init(){
  document.getElementById('logoImg').src='data:image/jpeg;base64,'+LOGO_B64;
  const tick=()=>{ document.getElementById('clock').textContent=new Date().toLocaleTimeString('fr-FR',{hour:'2-digit',minute:'2-digit'}); };
  tick(); setInterval(tick,1000);
  document.getElementById('date-txt').textContent=new Date().toLocaleDateString('fr-FR',{weekday:'long',day:'numeric',month:'long',year:'numeric'}).replace(/^\w/,c=>c.toUpperCase());
  const sel=document.getElementById('f-prof');
  PROFS.forEach(p=>{ const o=document.createElement('option'); o.value=p; o.textContent=p; sel.appendChild(o); });
  document.getElementById('f-date').value=new Date().toISOString().split('T')[0];
  loadParams(); loadContacts();
  refreshAll();
}

function loadParams(){
  if(params.annee) document.getElementById('p-annee').value=params.annee;
  if(params.provNom) document.getElementById('p-prov-nom').value=params.provNom;
  if(params.tel) document.getElementById('p-tel').value=params.tel;
  if(params.wa) document.getElementById('p-wa').value=params.wa;
  if(params.clientId) document.getElementById('p-cid').value=params.clientId;
  if(params.clientSecret) document.getElementById('p-csec').value=params.clientSecret;
  if(params.sender) document.getElementById('p-sender').value=params.sender;
  updateAPIst();
}

function loadContacts(){
  if(contacts.aceNom) document.getElementById('d-ace-nom').value=contacts.aceNom;
  if(contacts.aceWa) document.getElementById('d-ace-wa').value=contacts.aceWa;
  if(contacts.convDate) document.getElementById('d-conv-date').value=contacts.convDate;
  if(contacts.convHeure) document.getElementById('d-conv-heure').value=contacts.convHeure;
  renderDests();
}

// ══════════════════ NAVIGATION ══════════════════
function goPage(id){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.bni').forEach(b=>b.classList.remove('active'));
  document.getElementById('pg-'+id).classList.add('active');
  document.getElementById('bn-'+id).classList.add('active');
  if(id==='stats') renderStats();
  if(id==='historique') renderHistorique();
  if(id==='bord'){ renderRecent(); renderRT(); }
  if(id==='contacts') renderDests();
  window.scrollTo(0,0);
}

// ══════════════════ FORM ══════════════════
function tog(el){ el.classList.toggle('on'); }
function resetForm(){
  document.getElementById('f-date').value=new Date().toISOString().split('T')[0];
  ['f-prof','f-disc','f-classe','f-motif','f-rt-plage'].forEach(id=>document.getElementById(id).value='');
  ['f-rt-date','f-rt-salle','f-obs'].forEach(id=>document.getElementById(id).value='');
  document.querySelectorAll('.chip.on').forEach(c=>c.classList.remove('on'));
  document.getElementById('bloc-alerte').style.display='none';
  lastId=null;
}

function enregistrer(){
  const date=document.getElementById('f-date').value;
  const prof=document.getElementById('f-prof').value;
  const disc=document.getElementById('f-disc').value;
  const classe=document.getElementById('f-classe').value;
  const horaires=[...document.querySelectorAll('.chip.on')].map(c=>c.dataset.v);
  if(!date||!prof||!disc||!classe||!horaires.length){ toast('⚠️ Remplissez tous les champs obligatoires (*).','r'); return; }
  const abs={
    id:Date.now(), date, prof, disc, classe, horaires,
    motif:document.getElementById('f-motif').value,
    obs:document.getElementById('f-obs').value,
    rattrapage:{
      date:document.getElementById('f-rt-date').value,
      plage:document.getElementById('f-rt-plage').value,
      salle:document.getElementById('f-rt-salle').value
    },
    alertes:[], ts:new Date().toISOString()
  };
  absences.unshift(abs); save(); lastId=abs.id; refreshAll();
  document.getElementById('bloc-alerte').style.display='block';
  toast('✅ Absence de '+prof.split(' ').pop()+' enregistrée.');
  setTimeout(()=>document.getElementById('bloc-alerte').scrollIntoView({behavior:'smooth'}),100);
}

// ══════════════════ ALERTES ══════════════════
function getAbs(){ return lastId ? absences.find(a=>a.id===lastId) : null; }

function buildMsgAbs(abs,dest){
  const d=fmtDate(abs.date);
  const rt=abs.rattrapage?.date?`\n📅 Rattrapage prévu le ${fmtDate(abs.rattrapage.date)}${abs.rattrapage.plage?' à '+abs.rattrapage.plage:''}${abs.rattrapage.salle?' — Salle: '+abs.rattrapage.salle:''}` :'';
  if(dest==='prov') return `🏫 *LMT — TREICHVILLE*\n📌 SIGNALEMENT D'ABSENCE\n\n${params.provNom?'M./Mme '+params.provNom+',':''}\n\nLe Professeur *${abs.prof}* (${abs.disc}) était absent(e) le ${d} en ${abs.classe}.\nPlages: ${abs.horaires.join(', ')}\nMotif: ${abs.motif||'Non précisé'}${rt}\n\n${abs.obs?'Obs: '+abs.obs+'\n\n':''}Cordialement,\n_Surveillance Générale — LMT_`;
  return `🏫 *LMT — TREICHVILLE*\n\nCher(e) *${abs.prof}*,\n\nVotre absence du ${d} pour ${abs.disc} en ${abs.classe} (${abs.horaires.join(', ')}) a été enregistrée.\n${rt}\nVous êtes prié(e) de régulariser auprès du Proviseur.\n\n_Surveillance Générale — LMT_`;
}

function buildConvocation(abs){
  const d=fmtDate(abs.date);
  const aceNom=contacts.aceNom||'l\'ACE';
  const convDate=contacts.convDate?fmtDate(contacts.convDate):'';
  const convHeure=contacts.convHeure||'';
  const civilite=abs.prof.startsWith('Mme')||abs.prof.startsWith('Mlle')?'Madame':'Monsieur';
  return `🏫 *LYCÉE MODERNE DE TREICHVILLE*\n\n${civilite} *${abs.prof}*,\n\nVous êtes convoqué(e) au bureau de l'Adjoint au Chef d'Établissement${aceNom!=='l\'ACE'?' ('+aceNom+')':''}${convDate?' le '+convDate:''}${convHeure?' à '+convHeure:''}.\n\n*Motif :* Absence au cours de *${abs.disc}* en classe *${abs.classe}* le ${d}\nPlage(s) horaire(s) : ${abs.horaires.join(', ')}\n\nMerci de vous présenter muni(e) de votre justificatif.\n\n_L'Administration — LMT_`;
}

function envSMS(dest){
  const abs=getAbs(); if(!abs){toast('Aucune absence active.','r');return;}
  const tel=dest==='prov'?(params.tel||''):'';
  const msg=encodeURIComponent(buildMsgAbs(abs,dest).replace(/\*/g,'').replace(/_/g,''));
  window.location.href=`sms:${tel}?body=${msg}`;
  logN(abs,dest,'SMS');
  toast(`📱 SMS ${dest==='prov'?'au Proviseur':'au Professeur'} préparé.`,'o');
}

function envWA(dest){
  const abs=getAbs(); if(!abs){toast('Aucune absence active.','r');return;}
  logN(abs,dest,'WhatsApp');
  const tel=(dest==='prov'?(params.wa||''):'').replace(/\D/g,'');
  const msg=encodeURIComponent(buildMsgAbs(abs,dest));
  window.open(tel?`https://wa.me/${tel}?text=${msg}`:`https://wa.me/?text=${msg}`,'_blank');
  toast(`💬 WA ${dest==='prov'?'au Proviseur':'au Professeur'} préparé.`,'o');
}

function envConvocation(){
  const abs=getAbs(); if(!abs){toast('Aucune absence active.','r');return;}
  if(!dests.length&&!contacts.aceWa){toast('Aucun destinataire configuré. Allez dans Contacts.','r');return;}
  const msg=encodeURIComponent(buildConvocation(abs));
  // Envoyer à l'ACE
  if(contacts.aceWa){
    const tel=contacts.aceWa.replace(/\D/g,'');
    window.open(`https://wa.me/${tel}?text=${msg}`,'_blank');
  }
  // Envoyer aux destinataires ayant WhatsApp
  setTimeout(()=>{
    dests.filter(d=>d.wa).forEach((d,i)=>{
      setTimeout(()=>{
        const tel=d.wa.replace(/\D/g,'');
        window.open(`https://wa.me/${tel}?text=${encodeURIComponent(buildConvocation(abs))}`,'_blank');
      },i*800);
    });
  },600);
  logN(abs,'tous','Convocation WA');
  toast('📨 Convocations WhatsApp envoyées à tous les destinataires.');
}

async function envAPIorange(){
  const abs=getAbs(); if(!abs){toast('Aucune absence active.','r');return;}
  if(!params.clientId||!params.clientSecret){toast('⚠️ Configurez l\'API Orange dans Paramètres.','r');goPage('params');return;}
  toast('📡 Connexion API Orange CI…','o');
  try{
    const tr=await fetch('https://api.orange.com/oauth/v3/token',{method:'POST',headers:{'Content-Type':'application/x-www-form-urlencoded','Authorization':'Basic '+btoa(params.clientId+':'+params.clientSecret)},body:'grant_type=client_credentials'});
    if(!tr.ok) throw new Error('Token refusé ('+tr.status+')');
    const td=await tr.json(); const token=td.access_token;
    const send=async(tel,msg)=>{
      const snd=params.sender.replace(/\D/g,'');
      await fetch('https://api.orange.com/smsmessaging/v1/outbound/'+encodeURIComponent('tel:+'+snd)+'/requests',{
        method:'POST',headers:{'Content-Type':'application/json','Authorization':'Bearer '+token},
        body:JSON.stringify({outboundSMSMessageRequest:{address:'tel:+'+tel,outboundSMSTextMessage:{message:msg},senderAddress:'tel:+'+snd}})
      });
    };
    const dest1=(params.tel||'').replace(/\D/g,'');
    if(dest1) await send(dest1,buildMsgAbs(abs,'prov').replace(/\*/g,'').replace(/_/g,''));
    dests.filter(d=>d.sms).forEach(async d=>{ const t=d.sms.replace(/\D/g,''); if(t) await send(t,buildConvocation(abs).replace(/\*/g,'').replace(/_/g,'')); });
    logN(abs,'tous','OrangeAPI');
    toast('✅ SMS envoyés automatiquement via Orange CI !');
  }catch(e){ toast('❌ Erreur API: '+e.message,'r'); }
}

async function testerAPI(){
  if(!params.clientId||!params.clientSecret){toast('Remplissez Client ID et Secret.','r');return;}
  toast('📡 Test…','o');
  try{
    const r=await fetch('https://api.orange.com/oauth/v3/token',{method:'POST',headers:{'Content-Type':'application/x-www-form-urlencoded','Authorization':'Basic '+btoa(params.clientId+':'+params.clientSecret)},body:'grant_type=client_credentials'});
    if(r.ok){toast('✅ Connexion Orange API réussie !');updateAPIst(true);}
    else throw new Error(r.status);
  }catch(e){toast('❌ Échec: '+e.message,'r');}
}

function logN(abs,dest,type){
  notifs.unshift({id:Date.now(),dt:new Date().toLocaleString('fr-FR'),dest,type,prof:abs.prof,statut:'Envoyé'});
  abs.alertes.push(dest+'/'+type); save();
}

function updateAPIst(ok){
  const el=document.getElementById('api-st');
  const has=params.clientId&&params.clientSecret;
  if(ok||has){el.className='api-st';el.textContent='✅ API Orange CI configurée';}
  else{el.className='api-st off';el.textContent='⚠️ API non configurée';}
}

// ══════════════════ DESTINATAIRES ══════════════════
function ajouterDest(){
  const nom=document.getElementById('nd-nom').value.trim();
  const role=document.getElementById('nd-role').value;
  const wa=document.getElementById('nd-wa').value.trim();
  const sms=document.getElementById('nd-sms').value.trim();
  if(!nom){toast('Entrez un nom.','r');return;}
  dests.push({id:Date.now(),nom,role,wa,sms});
  save();
  ['nd-nom','nd-wa','nd-sms'].forEach(id=>document.getElementById(id).value='');
  renderDests();
  toast('✅ Destinataire ajouté.');
}

function suppDest(id){
  dests=dests.filter(d=>d.id!==id); save(); renderDests(); toast('Destinataire supprimé.','o');
}

function renderDests(){
  const el=document.getElementById('liste-dests');
  if(!dests.length){el.innerHTML=`<div class="dest-card">${emptyHTML('Aucun destinataire ajouté')}</div>`;return;}
  el.innerHTML=`<div class="dest-card"><h3>📋 Destinataires enregistrés</h3>${dests.map(d=>`
    <div class="dest-item">
      <div class="dest-info">
        <div class="dest-name">${d.nom}</div>
        <div class="dest-role">${d.role}</div>
        ${d.wa?`<div class="dest-tel">💬 ${d.wa}</div>`:''}
        ${d.sms?`<div class="dest-tel">📱 ${d.sms}</div>`:''}
      </div>
      <button style="background:var(--rgebg);color:var(--rge);border:none;border-radius:8px;padding:7px 10px;font-size:.82rem;cursor:pointer" onclick="suppDest(${d.id})">🗑</button>
    </div>`).join('')}</div>`;
}

function saveContacts(){
  contacts={
    aceNom:document.getElementById('d-ace-nom').value,
    aceWa:document.getElementById('d-ace-wa').value,
    convDate:document.getElementById('d-conv-date').value,
    convHeure:document.getElementById('d-conv-heure').value
  };
  localStorage.setItem('lmt3-contacts',JSON.stringify(contacts));
  toast('✅ Contacts sauvegardés.');
}

// ══════════════════ RENDER ══════════════════
function renderRecent(){
  const el=document.getElementById('list-recent');
  const list=absences.slice(0,6);
  if(!list.length){el.innerHTML=emptyHTML();return;}
  el.innerHTML=list.map(a=>`
    <div class="abs-item">
      <div class="abs-dot ${a.alertes.length?'':'org'}"></div>
      <div style="flex:1;min-width:0">
        <div class="abs-name">${a.prof}</div>
        <div class="abs-sub">${a.disc} · ${a.classe}</div>
        <div class="abs-tags">
          <span class="tag tb">${a.horaires.length}h</span>
          ${a.motif?`<span class="tag to">${a.motif}</span>`:''}
          ${a.alertes.length?`<span class="tag tg">${a.alertes.length} alertes</span>`:`<span class="tag tr">Non alerté</span>`}
        </div>
      </div>
      <div class="abs-meta"><div class="abs-date">${fmtDateShort(a.date)}</div><div style="font-size:.85rem;margin-top:2px">${a.rattrapage?.date?'🔄':''}</div></div>
    </div>`).join('');
}

function renderRT(){
  const list=absences.filter(a=>a.rattrapage?.date);
  document.getElementById('rt-count').textContent=list.length;
  const el=document.getElementById('list-rt');
  if(!list.length){el.innerHTML=emptyHTML('Aucun rattrapage planifié');return;}
  el.innerHTML=list.slice(0,4).map(a=>`
    <div class="abs-item">
      <div class="abs-dot org"></div>
      <div style="flex:1">
        <div class="abs-name">${a.prof}</div>
        <div class="abs-sub">${a.disc} · ${a.classe} · absent le ${fmtDateShort(a.date)}</div>
        <div class="rt-info">🔄 ${fmtDate(a.rattrapage.date)}${a.rattrapage.plage?' · '+a.rattrapage.plage:''}${a.rattrapage.salle?' · '+a.rattrapage.salle:''}</div>
      </div>
    </div>`).join('');
}

function renderHistorique(){
  const rech=document.getElementById('rech').value.toLowerCase();
  const disc=document.getElementById('filt-disc').value.toLowerCase();
  const list=absences.filter(a=>
    (!rech||a.prof.toLowerCase().includes(rech)||a.classe.toLowerCase().includes(rech))&&
    (!disc||a.disc.toLowerCase().includes(disc))
  );
  const el=document.getElementById('list-historique');
  if(!list.length){el.innerHTML=`<div class="card" style="padding:0">${emptyHTML()}</div>`;return;}
  el.innerHTML=`<div class="card">${list.map((a,i)=>`
    <div class="abs-item" style="flex-direction:column;gap:6px">
      <div style="display:flex;justify-content:space-between;align-items:flex-start;width:100%">
        <div>
          <div class="abs-name">${i+1}. ${a.prof}</div>
          <div class="abs-sub">${fmtDate(a.date)} · ${a.disc} · ${a.classe}</div>
          <div class="abs-sub">${a.horaires.join(', ')}${a.motif?' · '+a.motif:''}</div>
          ${a.rattrapage?.date?`<div class="rt-info">🔄 ${fmtDate(a.rattrapage.date)}${a.rattrapage.plage?' · '+a.rattrapage.plage:''}${a.rattrapage.salle?' · '+a.rattrapage.salle:''}</div>`:''}
        </div>
        <div style="display:flex;gap:4px;flex-shrink:0;margin-left:8px">
          <button style="background:var(--orgbg);color:var(--org);border:none;border-radius:8px;padding:6px 9px;font-size:.8rem;cursor:pointer" onclick="reEnvoyer(${a.id})" title="Renvoyer alertes">📱</button>
          <button style="background:var(--rgebg);color:var(--rge);border:none;border-radius:8px;padding:6px 9px;font-size:.8rem;cursor:pointer" onclick="suppAbs(${a.id})" title="Supprimer">🗑</button>
        </div>
      </div>
    </div>`).join('')}</div>`;
}

function renderStats(){
  const byD={},byP={},byH={},byJ={1:0,2:0,3:0,4:0,5:0};
  const colors=['#0a6640','#12a05e','#e85d04','#1d3557','#c1121f','#6a4c93','#f4a261'];
  absences.forEach(a=>{
    byD[a.disc]=(byD[a.disc]||0)+1;
    byP[a.prof]=(byP[a.prof]||0)+1;
    a.horaires.forEach(h=>byH[h]=(byH[h]||0)+1);
    const j=new Date(a.date+'T12:00:00').getDay();if(j>=1&&j<=5)byJ[j]++;
  });
  const dS=Object.entries(byD).sort((a,b)=>b[1]-a[1]).slice(0,6);
  const mD=dS[0]?.[1]||1;
  document.getElementById('ch-disc').innerHTML=dS.length?dS.map(([d,v],i)=>`<div class="bar-row"><div class="bar-lbl">${d}</div><div class="bar-track"><div class="bar-fill" style="width:${v/mD*100}%;background:${colors[i%colors.length]}"></div></div><div class="bar-val">${v}</div></div>`).join(''):emptyHTML('Aucune donnée');
  const pS=Object.entries(byP).sort((a,b)=>b[1]-a[1]).slice(0,5);
  const medals=['🥇','🥈','🥉','4️⃣','5️⃣'];
  document.getElementById('ch-top').innerHTML=pS.length?pS.map(([p,v],i)=>`<div class="top-item"><div class="top-rank">${medals[i]}</div><div class="top-nm">${p}</div><div class="top-ct">${v}</div></div>`).join(''):emptyHTML('Aucune donnée');
  const hS=Object.entries(byH).sort((a,b)=>b[1]-a[1]);
  const mH=hS[0]?.[1]||1;
  document.getElementById('ch-hr').innerHTML=hS.length?hS.map(([h,v])=>`<div class="bar-row"><div class="bar-lbl">${h}</div><div class="bar-track"><div class="bar-fill" style="width:${v/mH*100}%;background:#1d3557"></div></div><div class="bar-val">${v}</div></div>`).join(''):emptyHTML('Aucune donnée');
}

// ══════════════════ RAPPORT PDF ══════════════════
function printRapport(){
  const annee=params.annee||'____-____';
  const aceNom=contacts.aceNom||'________________________';
  const today=new Date().toLocaleDateString('fr-FR',{day:'2-digit',month:'long',year:'numeric'});
  const rech=document.getElementById('rech').value.toLowerCase();
  const disc=document.getElementById('filt-disc').value.toLowerCase();
  const list=absences.filter(a=>
    (!rech||a.prof.toLowerCase().includes(rech)||a.classe.toLowerCase().includes(rech))&&
    (!disc||a.disc.toLowerCase().includes(disc))
  );

  const lignes=list.map((a,i)=>`
    <tr>
      <td>${i+1}</td>
      <td>${fmtDate(a.date)}</td>
      <td style="text-align:left">${a.prof}</td>
      <td>${a.disc}</td>
      <td>${a.classe}</td>
      <td>${a.horaires.join('<br>')}</td>
      <td>${a.rattrapage?.date?fmtDate(a.rattrapage.date)+(a.rattrapage.plage?'<br>'+a.rattrapage.plage:'')+(a.rattrapage.salle?'<br>Salle: '+a.rattrapage.salle:''):'-'}</td>
      <td style="text-align:left">${a.obs||'-'}</td>
    </tr>`).join('');

  const html=`
    <div class="rpt-page">
      <div class="rpt-entete">
        <div class="lycee">Lycée Moderne de Treichville — Abidjan</div>
        <div class="annee">Année scolaire : ${annee}</div>
        <div class="titre">Suivi des contrôles de présence aux cours — N° ${reportNo}</div>
      </div>
      <table class="rpt-table">
        <thead>
          <tr>
            <th style="width:30px">N°</th>
            <th style="width:80px">Date</th>
            <th style="width:160px">Noms et prénoms</th>
            <th style="width:90px">Discipline</th>
            <th style="width:55px">Classe</th>
            <th style="width:90px">Heure(s) à rattraper</th>
            <th style="width:110px">Heure(s) rattrapée(s)<br><small>(Jour / Salle)</small></th>
            <th>Observations</th>
          </tr>
        </thead>
        <tbody>${lignes||'<tr><td colspan="8" style="text-align:center;padding:20px;color:#999">Aucune absence enregistrée</td></tr>'}</tbody>
      </table>
      <div class="rpt-footer">
        <div class="sig">
          <div>Fait à Abidjan, le ${today}</div>
          <div class="sig-line">L'Adjoint au Chef d'Établissement<br>${aceNom}</div>
        </div>
        <div style="font-size:8pt;color:#777;text-align:right;align-self:flex-end">
          Imprimé le ${today}<br>Rapport N° ${reportNo}
        </div>
      </div>
    </div>`;

  document.getElementById('rapport-print').innerHTML=html;
  document.getElementById('rapport-print').style.display='block';
  document.querySelectorAll('.print-wrap').forEach(e=>e.style.display='block');

  // Incrémenter le numéro de rapport
  reportNo++;
  localStorage.setItem('lmt3-rptno', reportNo);

  setTimeout(()=>{
    window.print();
    setTimeout(()=>{ document.getElementById('rapport-print').style.display='none'; },500);
  },200);
}

// ══════════════════ UTILS ══════════════════
function refreshAll(){
  const tod=new Date().toISOString().split('T')[0];
  const mon=tod.substring(0,7);
  const wk=getMonday();
  document.getElementById('s-auj').textContent=absences.filter(a=>a.date===tod).length;
  document.getElementById('s-sem').textContent=absences.filter(a=>a.date>=wk).length;
  document.getElementById('s-mois').textContent=absences.filter(a=>a.date.startsWith(mon)).length;
  document.getElementById('s-profs').textContent=new Set(absences.map(a=>a.prof)).size;
  document.getElementById('bdb').textContent=absences.length;
  renderRecent(); renderRT();
}

function getMonday(){
  const d=new Date();const day=d.getDay();
  const diff=d.getDate()-day+(day===0?-6:1);
  return new Date(d.setDate(diff)).toISOString().split('T')[0];
}

function save(){
  localStorage.setItem('lmt3-abs',JSON.stringify(absences));
  localStorage.setItem('lmt3-notifs',JSON.stringify(notifs));
  localStorage.setItem('lmt3-dests',JSON.stringify(dests));
}

function saveParams(){
  params={
    annee:document.getElementById('p-annee').value,
    provNom:document.getElementById('p-prov-nom').value,
    tel:document.getElementById('p-tel').value,
    wa:document.getElementById('p-wa').value,
    clientId:document.getElementById('p-cid').value,
    clientSecret:document.getElementById('p-csec').value,
    sender:document.getElementById('p-sender').value
  };
  localStorage.setItem('lmt3-params',JSON.stringify(params));
  updateAPIst(); toast('✅ Paramètres sauvegardés.');
}

function fmtDate(d){return new Date(d+'T12:00:00').toLocaleDateString('fr-FR',{day:'2-digit',month:'long',year:'numeric'});}
function fmtDateShort(d){return new Date(d+'T12:00:00').toLocaleDateString('fr-FR',{day:'2-digit',month:'short'});}
function emptyHTML(msg='Aucune donnée'){return `<div class="empty"><div class="empty-ico">📭</div><p>${msg}</p></div>`;}

function filtrer(){renderHistorique();}

function reEnvoyer(id){
  lastId=id; goPage('saisie');
  document.getElementById('bloc-alerte').style.display='block';
  setTimeout(()=>document.getElementById('bloc-alerte').scrollIntoView({behavior:'smooth'}),200);
  toast('Sélectionnez l\'alerte à renvoyer.','o');
}

function suppAbs(id){
  openModal('Supprimer cette absence ?','Cette action est irréversible.',()=>{
    absences=absences.filter(a=>a.id!==id); save(); refreshAll(); renderHistorique();
    toast('🗑️ Supprimée.','o');
  });
}

function confirmReset(){
  openModal('Effacer toutes les données ?','Toutes les absences et notifications seront supprimées.',()=>{
    absences=[];notifs=[];localStorage.removeItem('lmt3-abs');localStorage.removeItem('lmt3-notifs');
    save();refreshAll();renderHistorique();toast('🗑️ Données effacées.','o');
  });
}

function exportCSV(){
  const h=['Date','Professeur','Discipline','Classe','Horaires','Motif','Observations','Date rattrapage','Plage rattrapage','Salle rattrapage'];
  const rows=absences.map(a=>[a.date,`"${a.prof}"`,a.disc,a.classe,`"${a.horaires.join(', ')}"`,a.motif||'',`"${a.obs||''}"`,a.rattrapage?.date||'',a.rattrapage?.plage||'',a.rattrapage?.salle||'']);
  const csv=[h,...rows].map(r=>r.join(',')).join('\n');
  const blob=new Blob(['\uFEFF'+csv],{type:'text/csv;charset=utf-8;'});
  const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download=`absences-LMT-${new Date().toISOString().split('T')[0]}.csv`;a.click();
  toast('📥 CSV téléchargé.');
}

function openModal(title,body,cb){
  document.getElementById('m-title').textContent=title;
  document.getElementById('m-body').textContent=body;
  document.getElementById('m-ok').onclick=()=>{cb();closeModal();};
  document.getElementById('modal').classList.add('open');
}
function closeModal(){document.getElementById('modal').classList.remove('open');}

function toast(msg,type='g'){
  const tc=document.getElementById('toasts');
  const t=document.createElement('div');
  t.className='toast '+(type==='r'?'r':type==='o'?'o':'');
  t.innerHTML=`<span>${type==='r'?'⚠️':type==='o'?'📣':'✅'}</span><span>${msg}</span>`;
  tc.appendChild(t);
  setTimeout(()=>{t.style.opacity='0';t.style.transform='translateY(8px)';t.style.transition='.3s';setTimeout(()=>t.remove(),300);},4200);
}

init();
</script>
</body>
</html>
