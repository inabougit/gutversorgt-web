# gutversorgt.app — statisches Hosting (GitHub Pages)

Dieses Repo hostet die öffentliche Website unter **https://gutversorgt.app**:

- `index.html` — Mini-Landingpage („Demnächst verfügbar" + Impressum)
- `notfall/index.html` — die login-lose Notfallpass-Webansicht der
  Gutversorgt-App (aufgerufen über den QR-Code, `…/notfall/?token=…`)

**Quelle der Wahrheit** für die Notfall-Seite ist
`web_static/emergency-view/index.html` im (privaten) Haupt-Repo
`inabougit/gutversorgt`. Änderungen dort vornehmen und die Datei
hierher kopieren — nicht umgekehrt.

Die Seite enthält bewusst nur den öffentlichen Supabase-Publishable-Key;
der Zugriffsschutz liegt serverseitig (Token-Prüfung + Protokollierung
in `get_emergency_record`).
