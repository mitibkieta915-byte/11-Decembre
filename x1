<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Affiche 11 Décembre</title>
<meta name="description" content="Saisissez votre nom et prénom pour créer votre affiche de vœux de la célébration de l'indépendance du Burkina Faso, le 11 décembre.">
<meta name="theme-color" content="#007a3d">
<meta property="og:title" content="Votre affiche du 11 Décembre">
<meta property="og:description" content="Créez votre affiche de vœux pour la célébration de l'indépendance du Burkina Faso.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@700;800&family=Barlow:wght@400;500;600;700&display=swap">
<style>
:root {
  color-scheme: light;
  --bg: #f2f5f1;
  --surface: #ffffff;
  --fg: #16201a;
  --muted: #5b685f;
  --line: #d9e0d9;
  --red: #d8232a;
  --red-fg: #ffffff;
  --green: #007a3d;
  --yellow: #fcd116;
  --focus: #0b57d0;
  --font-display: "Barlow Condensed", "Arial Narrow", Arial, sans-serif;
  --font-body: "Barlow", system-ui, -apple-system, "Segoe UI", Arial, sans-serif;
}
@media (prefers-color-scheme: dark) {
  :root {
    --bg: #0e1410; --surface: #172019; --fg: #eef3ee; --muted: #9fb0a4; --line: #2b392f;
    --red: #e5373d; --red-fg: #ffffff; --green: #38c274; --yellow: #fcd116; --focus: #8ab4ff;
    color-scheme: dark;
  }
}

* { box-sizing: border-box; }
[hidden] { display: none !important; }
body {
  margin: 0;
  background: var(--bg);
  color: var(--fg);
  font-family: var(--font-body);
  font-size: 17px;
  line-height: 1.5;
  padding-block: 0 48px;
  padding-left: max(16px, env(safe-area-inset-left, 0px));
  padding-right: max(16px, env(safe-area-inset-right, 0px));
}
.stripe {
  height: 8px;
  margin-inline: calc(-1 * max(16px, env(safe-area-inset-left, 0px))) calc(-1 * max(16px, env(safe-area-inset-right, 0px)));
  background: linear-gradient(to bottom, var(--red) 0 50%, var(--green) 50% 100%);
}
.wrap { max-width: 1060px; margin: 0 auto; }
.top { padding-block: 28px 8px; }
.eyebrow {
  font-family: var(--font-display);
  font-weight: 700;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  font-size: 15px;
  color: var(--green);
  margin: 0 0 6px;
}
h1 {
  font-family: var(--font-display);
  font-weight: 800;
  font-size: clamp(38px, 7vw, 64px);
  line-height: 1;
  margin: 0 0 12px;
  text-wrap: balance;
}
.lead { color: var(--muted); max-width: 52ch; margin: 0; }

.grid {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(0, 460px);
  gap: 40px;
  align-items: start;
  margin-top: 28px;
}
@media (max-width: 820px) {
  .grid { grid-template-columns: minmax(0, 1fr); gap: 28px; }
}

form { display: grid; gap: 18px; min-width: 0; }
label { display: grid; gap: 6px; font-weight: 600; font-size: 15px; }
input {
  font: inherit;
  font-size: 20px;
  padding: 13px 14px;
  border: 2px solid var(--line);
  border-radius: 8px;
  background: var(--surface);
  color: var(--fg);
  width: 100%;
  min-width: 0;
}
input::placeholder { color: var(--muted); opacity: 0.7; }
input:focus-visible, button:focus-visible {
  outline: 3px solid var(--focus);
  outline-offset: 2px;
}
.actions { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 4px; }
button {
  font: inherit;
  font-weight: 700;
  font-size: 17px;
  padding: 13px 20px;
  border-radius: 8px;
  border: 2px solid var(--line);
  background: var(--surface);
  color: var(--fg);
  cursor: pointer;
}
button.primary { background: var(--red); border-color: var(--red); color: var(--red-fg); }
button:disabled { opacity: 0.45; cursor: not-allowed; }
.note { color: var(--muted); font-size: 15px; margin: 0; }
.msgbox {
  margin: 0;
  padding: 14px 16px;
  border-left: 6px solid var(--yellow);
  background: var(--surface);
  border-radius: 0 8px 8px 0;
  font-size: 17px;
  overflow-wrap: anywhere;
}
.status { min-height: 1.5em; color: var(--green); font-weight: 600; margin: 0; }

.poster {
  margin: 0;
  background: #fff;
  border-radius: 4px;
  box-shadow: 0 1px 0 var(--line), 0 18px 40px rgba(0, 0, 0, 0.18);
  line-height: 0;
  min-width: 0;
}
.poster img { display: block; width: 100%; height: auto; aspect-ratio: 4 / 5; }
.sticky { position: sticky; top: 20px; }
@media (max-width: 820px) { .sticky { position: static; } }

.credit {
  margin-top: 48px;
  padding-top: 16px;
  border-top: 2px solid var(--line);
  display: flex;
  justify-content: flex-end;
}
.credit-card {
  text-align: right;
  font-size: 15px;
  line-height: 1.6;
  color: var(--muted);
  min-width: 0;
  overflow-wrap: anywhere;
}
.credit-card .by {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 20px;
  letter-spacing: 0.04em;
  color: var(--fg);
}
.credit-card .by b { color: var(--green); font-weight: 800; }
.credit-card a { color: var(--fg); text-decoration-color: var(--line); text-underline-offset: 3px; }
.credit-card a:hover { text-decoration-color: var(--red); }
@media (max-width: 820px) {
  .credit { justify-content: flex-start; }
  .credit-card { text-align: left; }
}
</style>
</head>
<body>

<div class="stripe" aria-hidden="true"></div>
<div class="wrap">
  <header class="top">
    <p class="eyebrow">Burkina Faso · 11 Décembre</p>
    <h1>Votre affiche de la fête de l'indépendance</h1>
    <p class="lead">Écrivez votre nom et votre prénom. L'affiche de vœux se crée pendant que vous tapez.</p>
  </header>

  <main class="grid">
    <form id="form" autocomplete="off">
      <label for="nom">Nom
        <input id="nom" name="nom" type="text" maxlength="30" placeholder="Ex. PITROIPA" autocapitalize="characters" autocomplete="family-name">
      </label>
      <label for="prenom">Prénom
        <input id="prenom" name="prenom" type="text" maxlength="30" placeholder="Ex. Abdallah" autocapitalize="words" autocomplete="given-name">
      </label>

      <p class="msgbox" id="msg">Votre nom vous souhaite une bonne célébration de l'indépendance du Burkina Faso.</p>

      <div class="actions">
        <button type="button" class="primary" id="dl" disabled>Enregistrer l'affiche</button>
        <button type="button" id="sh" hidden disabled>Partager</button>
        <button type="button" id="cp" disabled>Copier le message</button>
      </div>
      <p class="status" id="status" role="status" aria-live="polite"></p>
      <p class="note">Sur téléphone, vous pouvez aussi appuyer longuement sur l'affiche pour l'enregistrer, puis la partager sur WhatsApp ou Facebook.</p>
    </form>

    <div class="sticky">
      <figure class="poster">
        <img id="affiche" alt="Affiche de vœux pour la célébration de l'indépendance du Burkina Faso, le 11 décembre" width="1080" height="1350">
      </figure>
    </div>
  </main>

  <footer class="credit">
    <div class="credit-card">
      <div class="by">Designed by <b>PITROIPA Abdallah</b></div>
      <div>Contact : <a href="tel:+22607593785">+226 07593785</a></div>
      <div>Email : <a href="mailto:mitibkieta915@gmail.com">mitibkieta915@gmail.com</a></div>
    </div>
  </footer>
</div>

<script>
(function () {
  var W = 1080, H = 1350;
  var RED = '#EF2B2D', GREEN = '#009A44', YEL = '#FCD116', INK = '#202226', DEEP = '#007A3A';
  var COND = '"Barlow Condensed","Arial Narrow",Arial,sans-serif';
  var SANS = 'Barlow,Arial,sans-serif';

  var cv = document.createElement('canvas');
  cv.width = W; cv.height = H;
  var g = cv.getContext('2d');

  function $(id) { return document.getElementById(id); }
  var nomEl = $('nom'), preEl = $('prenom'), img = $('affiche');
  var dl = $('dl'), sh = $('sh'), cp = $('cp'), msg = $('msg'), st = $('status');

  function fit(text, weight, family, maxPx, minPx, maxW) {
    for (var s = maxPx; s > minPx; s -= 2) {
      g.font = weight + ' ' + s + 'px ' + family;
      if (g.measureText(text).width <= maxW) return s;
    }
    return minPx;
  }

  function spaced(text, cx, y, sp) {
    var i, total = 0, widths = [];
    for (i = 0; i < text.length; i++) {
      var w = g.measureText(text[i]).width;
      widths.push(w); total += w;
    }
    total += sp * (text.length - 1);
    var x = cx - total / 2;
    g.textAlign = 'left';
    for (i = 0; i < text.length; i++) {
      g.fillText(text[i], x, y);
      x += widths[i] + sp;
    }
  }

  function star(cx, cy, R, r, color) {
    g.beginPath();
    for (var i = 0; i < 10; i++) {
      var a = -Math.PI / 2 + i * Math.PI / 5;
      var rad = i % 2 === 0 ? R : r;
      var x = cx + rad * Math.cos(a), y = cy + rad * Math.sin(a);
      if (i === 0) g.moveTo(x, y); else g.lineTo(x, y);
    }
    g.closePath();
    g.fillStyle = color;
    g.fill();
  }

  function lens(p0, p1, bulge, color) {
    var mx = (p0[0] + p1[0]) / 2, my = (p0[1] + p1[1]) / 2;
    var dx = p1[0] - p0[0], dy = p1[1] - p0[1];
    var len = Math.sqrt(dx * dx + dy * dy);
    var nx = -dy / len, ny = dx / len;
    g.beginPath();
    g.moveTo(p0[0], p0[1]);
    g.quadraticCurveTo(mx + nx * bulge, my + ny * bulge, p1[0], p1[1]);
    g.quadraticCurveTo(mx - nx * bulge, my - ny * bulge, p0[0], p0[1]);
    g.closePath();
    g.fillStyle = color;
    g.fill();
  }

  /* One "1" of the 11, split red over green like the flag. bx = left edge of the bar. */
  function one(bx, T, B) {
    var mid = (T + B) / 2;
    g.save();
    g.beginPath();
    g.moveTo(bx - 46, T + 46);
    g.lineTo(bx + 8, T);
    g.lineTo(bx + 54, T);
    g.lineTo(bx + 54, B);
    g.lineTo(bx, B);
    g.lineTo(bx, T + 92);
    g.closePath();
    g.clip();
    g.fillStyle = RED; g.fillRect(bx - 60, T - 2, 130, mid - T + 2);
    g.fillStyle = GREEN; g.fillRect(bx - 60, mid, 130, B - mid + 2);
    g.restore();
  }

  function emblem() {
    var cx = W / 2, cy = 330, rx = 272, ry = 285;

    // red crescent arc
    g.beginPath();
    g.ellipse(cx, cy, rx, ry, 0, Math.PI, 2 * Math.PI);
    g.ellipse(cx, cy, rx, ry - 34, 0, 2 * Math.PI, Math.PI, true);
    g.closePath();
    g.fillStyle = RED;
    g.fill();

    // the "11" in flag colours, with the star between the two strokes
    var T = 118, B = 298, mid = (T + B) / 2;
    one(cx - 70, T, B);
    one(cx + 54, T, B);
    star(cx - 8, mid, 34, 14, YEL);

    // DÉCEMBRE
    g.fillStyle = INK;
    g.font = '800 88px ' + COND;
    g.textBaseline = 'alphabetic';
    spaced('DÉCEMBRE', cx, 392, 4);

    // yellow pill
    var px = 262, py = 412, pw = 556, ph = 112, pr = 56;
    g.beginPath();
    g.moveTo(px + pr, py);
    g.lineTo(px + pw - pr, py);
    g.arc(px + pw - pr, py + pr, pr, -Math.PI / 2, Math.PI / 2);
    g.lineTo(px + pr, py + ph);
    g.arc(px + pr, py + pr, pr, Math.PI / 2, 3 * Math.PI / 2);
    g.closePath();
    g.fillStyle = YEL;
    g.fill();

    g.fillStyle = INK;
    g.textAlign = 'center';
    g.font = '700 42px ' + SANS;
    g.fillText('Célébration de', cx, 463);
    g.fillText('l’Indépendance', cx, 506);

    // leaves at both ends of the arc
    lens([268, 352], [342, 456], 28, GREEN);
    lens([W - 268, 352], [W - 342, 456], 28, GREEN);
    lens([262, 396], [304, 524], 11, '#26282c');
    lens([W - 262, 396], [W - 304, 524], 11, '#26282c');

    // BURKINA FASO
    g.fillStyle = INK;
    g.font = '600 36px ' + SANS;
    spaced('BURKINA FASO', cx, 586, 9);
  }

  function poster(nom, prenom) {
    var cx = W / 2;
    g.clearRect(0, 0, W, H);
    g.fillStyle = '#ffffff';
    g.fillRect(0, 0, W, H);
    g.strokeStyle = '#e3e7e2';
    g.lineWidth = 3;
    g.strokeRect(28, 28, W - 56, H - 56);

    emblem();

    // small flag-coloured divider
    g.fillStyle = RED; g.fillRect(cx - 100, 636, 64, 8);
    g.fillStyle = YEL; g.fillRect(cx - 32, 636, 64, 8);
    g.fillStyle = GREEN; g.fillRect(cx + 36, 636, 64, 8);

    // name
    var empty = !nom && !prenom;
    var full = empty ? 'VOTRE NOM' : (nom + ' ' + prenom).trim();
    g.textAlign = 'center';
    g.fillStyle = empty ? '#b9bfb9' : INK;

    var s1 = fit(full, 800, COND, 132, 40, 920);
    if (s1 >= 88 || !nom || !prenom) {
      g.font = '800 ' + s1 + 'px ' + COND;
      g.fillText(full, cx, 810);
    } else {
      var a = fit(nom, 800, COND, 118, 40, 920);
      var b = fit(prenom, 800, COND, 118, 40, 920);
      var s = Math.min(a, b);
      g.font = '800 ' + s + 'px ' + COND;
      g.fillText(nom, cx, 765);
      g.fillText(prenom, cx, 765 + s * 0.98);
    }

    // greeting
    g.fillStyle = INK;
    g.font = '500 56px ' + SANS;
    g.fillText('vous souhaite une bonne', cx, 992);

    var line = 'célébration de l’indépendance';
    var sz = fit(line, 800, COND, 96, 40, 940);
    g.fillStyle = DEEP;
    g.font = '800 ' + sz + 'px ' + COND;
    g.fillText(line, cx, 1078);

    g.fillStyle = '#5a615b';
    g.font = '600 30px ' + SANS;
    spaced('11 DÉCEMBRE 2026', cx, 1170, 8);

    // flag band at the bottom
    g.fillStyle = RED; g.fillRect(29, 1236, W - 58, 41);
    g.fillStyle = GREEN; g.fillRect(29, 1277, W - 58, 44);
    g.beginPath(); g.arc(cx, 1278, 46, 0, 2 * Math.PI);
    g.fillStyle = '#ffffff'; g.fill();
    star(cx, 1278, 38, 15, YEL);
    g.strokeStyle = '#e3e7e2'; g.lineWidth = 3;
    g.strokeRect(28, 28, W - 56, H - 56);
  }

  function clean(s) { return s.replace(/\s+/g, ' ').trim(); }

  function render() {
    var nom = clean(nomEl.value).toUpperCase();
    var prenom = clean(preEl.value).toUpperCase();
    poster(nom, prenom);
    try { img.src = cv.toDataURL('image/png'); } catch (e) {}
    var has = !!(nom || prenom);
    var full = (nom + ' ' + prenom).trim();
    msg.textContent = (has ? full : 'Votre nom') + ' vous souhaite une bonne célébration de l’indépendance du Burkina Faso.';
    dl.disabled = !has;
    sh.disabled = !has;
    cp.disabled = !has;
    return { has: has, full: full };
  }

  var timer = null;
  function schedule() {
    st.textContent = '';
    clearTimeout(timer);
    timer = setTimeout(render, 90);
  }
  nomEl.addEventListener('input', schedule);
  preEl.addEventListener('input', schedule);
  $('form').addEventListener('submit', function (e) { e.preventDefault(); render(); });

  render();
  if (document.fonts && document.fonts.load) {
    Promise.all([
      document.fonts.load('800 80px "Barlow Condensed"'),
      document.fonts.load('700 40px "Barlow"'),
      document.fonts.load('500 40px "Barlow"'),
      document.fonts.load('600 30px "Barlow"')
    ]).then(render, render);
  }

  function slug(s) {
    return s.normalize('NFD').replace(/[̀-ͯ]/g, '').replace(/[^A-Za-z0-9]+/g, '-').replace(/^-+|-+$/g, '');
  }
  function fileName(full) {
    return 'affiche-11-decembre-' + (slug(full) || 'burkina') + '.png';
  }

  /* Copy the greeting as text */
  cp.addEventListener('click', function () {
    var text = msg.textContent;
    function fallback() {
      var r = document.createRange();
      r.selectNodeContents(msg);
      var sel = window.getSelection();
      sel.removeAllRanges(); sel.addRange(r);
      st.textContent = 'Message sélectionné. Copiez-le avec votre clavier.';
    }
    try {
      navigator.clipboard.writeText(text).then(function () {
        st.textContent = 'Message copié.';
      }, fallback);
    } catch (e) { fallback(); }
  });

  /* Save the poster as a PNG */
  dl.addEventListener('click', function () {
    var r = render();
    if (!r.has) return;
    cv.toBlob(function (blob) {
      if (!blob) { st.textContent = 'Impossible de créer l’image.'; return; }
      var url = URL.createObjectURL(blob);
      var a = document.createElement('a');
      a.href = url;
      a.download = fileName(r.full);
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      setTimeout(function () { URL.revokeObjectURL(url); }, 5000);
      st.textContent = 'Affiche enregistrée.';
    }, 'image/png');
  });

  /* Share the poster image (WhatsApp, Facebook...) on phones that allow it */
  try {
    var probe = new File(['x'], 'a.png', { type: 'image/png' });
    if (navigator.canShare && navigator.canShare({ files: [probe] })) sh.hidden = false;
  } catch (e) {}
  sh.addEventListener('click', function () {
    var r = render();
    if (!r.has) return;
    cv.toBlob(function (blob) {
      if (!blob) return;
      var file = new File([blob], fileName(r.full), { type: 'image/png' });
      navigator.share({ files: [file], text: msg.textContent }).catch(function () {});
    }, 'image/png');
  });
})();
</script>
</body>
</html>
