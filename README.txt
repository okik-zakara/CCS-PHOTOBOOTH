EMJB Christmas Party Photobooth
======================
index.html + style.css + app.js + frames/ + logo.png = the full app.
Open it from a local server (camera access needs localhost or HTTPS):
    python3 -m http.server 8000     then visit http://localhost:8000

Edit in app.js:
  CONFIG.strip.caption   the text at the bottom of the strips (EMJB Christmas Party 2026)
  CONFIG.logo            logo path and on/off
  LAYOUTS                every Camera Club Custom Strip is a twin strip (copies: 2)
                         add a design: drop a transparent PNG/WebP in frames/ and copy an entry
