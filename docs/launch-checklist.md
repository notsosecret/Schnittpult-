# Launch-Checkliste: Schnittpult mit Abo

Alles, was die Inhaberin oder der Inhaber selbst tun muss. Entwurf vom 15.12.2026, keine Rechts- oder Steuerberatung.
Legende: **Du** = Inhaber:in, **Claude** = kann ich im Code umsetzen, **Extern** = Anwalt, Steuerberatung oder Rechtstexte-Dienst.
„Blockiert“ nennt, was ohne diesen Punkt nicht weitergeht.

## Reihenfolge

### Phase 0: Grundlagen (sofort, parallel starten)

1. **Gewerbe anmelden** (Gewerbeanmeldung beim Gewerbeamt). Du. Blockiert 2, 11 und das Impressum.
2. **Steuerliche Erfassung** (Fragebogen im ELSTER-Konto). Du, nach 1. Blockiert die USt-IdNr. für das Impressum.
3. **Fragen an die Steuerberatung** (Extern, Termin jetzt buchen):
   - Wie ändert ein Merchant of Record (Stripe Managed Payments / Paddle) meine Umsatzsteuer-Lage? Ich verkaufe dann an Stripe bzw. Paddle, nicht an Verbraucher.
   - Passt die Kleinunternehmerregelung, und was heißt das für Rechnungen und Impressum?
   - Wie verbuche ich Einnahmen und die Kosten für fal.ai, Anthropic, Cloudflare in USD?
   - Aufbewahrungsfristen für Zahlungs- und Credit-Daten (für die Datenschutzerklärung).
4. **Eigene Domain kaufen** (z. B. `schnittpult.…`) und per CNAME/Custom Domain auf GitHub Pages zeigen lassen (Repo-Einstellungen, Pages, HTTPS erzwingen). Du, Claude kann die `CNAME`-Datei ergänzen. Blockiert 14, 15 und die öffentlichen Rechtstexte, weil Google die Datenschutz-URL auf der verifizierten Domain verlangt.
5. **Rechtstexte prüfen lassen** (Extern: Anwalt oder Dienst wie IT-Recht Kanzlei, Händlerbund). Entwürfe liegen als `impressum.html`, `datenschutz.html`, `agb.html`, `widerruf.html`, `kuendigen.html` im Repo. Blockiert 15 und 17.

### Phase 1: Konten und Verträge

6. **Cloudflare**: Auftragsverarbeitungsvertrag (DPA) im Dashboard annehmen. Du. Dann **D1-Datenbank anlegen** (`wrangler d1 create …`) und an den Worker binden (Du legst an, Claude schreibt Schema und Migration). Blockiert die Konten- und Credit-Funktion.
7. **Worker-Secrets setzen** (`wrangler secret put …`): Zahlungs-Schlüssel, Webhook-Secret, Google-Client-ID, Session-Signing-Key. Du. Niemals ins Repo. Blockiert Login und Zahlung.
8. **fal.ai**: DPA samt Standardvertragsklauseln in den fal-Bedingungen bestätigen; prüfen, dass Kling, xAI und ElevenLabs den Weiterverkauf der Ergebnisse erlauben. Du, bei Zweifel Extern. fal bleibt auf Prepaid ohne Auto-Aufladung (oder gedeckelt). Blockiert den bezahlten Start.
9. **Anthropic**: DPA über die kommerziellen Bedingungen bestätigen; prüfen, dass die API-Daten nicht zum Training genutzt werden. Du.
10. **Verarbeitungsverzeichnis** (Art. 30 DSGVO) kurz anlegen und die Löschroutine (Konto löschen = R2-Präfix und D1-Zeilen) festhalten. Du, Claude liefert die Löschroutine im Worker.

### Phase 2: Zahlung

11. **Stripe-Konto** anlegen (Geschäftsstandort Deutschland, Gewerbe aus 1) und die **Eignungsprüfung für Managed Payments** beantragen. Produktkategorie: KI als Dienstleistung. Du. Bei Ablehnung Paddle als Ausweichlösung. Blockiert den Checkout und die Webhooks.
12. **Checkout für Deutschland prüfen**: Bestellbutton „zahlungspflichtig bestellen“ (§ 312j BGB), Kästchen für sofortigen Beginn und Verlust des Widerrufsrechts (§ 356 BGB), Preise inklusive USt. Du testest, Claude baut es, Extern prüft den Wortlaut.
13. **„Verträge hier kündigen“** (§ 312k BGB) funktionsfähig machen: `kuendigen.html` mit dem Kundenportal oder einer Kündigung in der App verbinden. Extern klärt, ob das Portal des Merchant of Record genügt.

### Phase 3: Google und YouTube

14. **Google-Cloud-Projekt** für die App anlegen, **OAuth-Zustimmungsbildschirm** einrichten (extern, App-Name „Schnittpult“, Support-E-Mail, Logo, Domain). Du. Ohne Verifizierung dürfen nur eingetragene Testnutzer verbinden, daher beim Start nur auf Einladung.
15. **Verifizierung der sensiblen Bereiche** (`youtube.upload`, `youtube.readonly`, `yt-analytics.readonly`) beantragen. Du reichst ein, Claude liefert Texte. Google verlangt:
   - **Startseite** der App auf deiner Domain (öffentlich erreichbar, beschreibt die App, zeigt den Namen).
   - **Datenschutzerklärung-URL** auf derselben Domain, mit YouTube-Abschnitt (liegt als Entwurf in `datenschutz.html` vor, muss vorher fertig und ohne Platzhalter sein), Link zu Googles Datenschutzerklärung und Hinweis zum Widerruf des Zugriffs.
   - **Domain-Inhaberschaft** in der Google Search Console bestätigen (DNS-TXT-Eintrag).
   - **Begründung je Bereich** (englisch, siehe Vorlage unten).
   - **Demovideo** (YouTube, nicht gelistet) mit dem Ablauf unten.
   - Antworten auf Rückfragen von Google rechtzeitig geben (oft mehrere Runden, Wochen).
16. **YouTube-API-Kontingent**: Standard 100 Uploads pro Tag für alle Nutzer zusammen. Mehr braucht ein YouTube-API-Compliance-Audit; erst nach Start beantragen, wenn es eng wird.

### Phase 4: Start

17. Alle Platzhalter in den Rechtstexten ersetzen, Entwurfshinweis und `noindex` entfernen, Links im Footer der App einbauen (Claude, nach Freigabe von 5). **Blockiert den öffentlichen Start.**
18. Einladungsbasierter Start mit bis zu 100 Nutzern, Testzahlung in echt, Tageslimit und Kill-Switch testen.

### Landingpage-Statistik (anonym, ohne Cookie-Banner)

`landing.html` zählt Aufrufe und Klicks auf die wichtigsten Buttons über den eigenen Worker (`POST /analytics/collect`). Gespeichert werden nur Tageszähler in D1 (Tabelle `analytics_daily`, Migration 3, wird beim ersten Aufruf automatisch angelegt, auch im Test-Worker). Keine IP, kein User-Agent, keine Kennung, keine Cookies, kein localStorage, keine Skripte von Dritten.

- [ ] **Worker-Adresse eintragen**: in `landing.html` ganz unten im Skript `var WORKER='';` auf `https://….workers.dev` setzen (öffentlich, kein Geheimnis). Solange das leer ist, sendet die Seite nichts.
- [ ] Voraussetzung im Worker: `SUBSCRIPTIONS_ENABLED=1` und die D1-Datenbank (wie für Login). Ohne das antwortet der Endpunkt nur leer.
- [ ] **Datenschutz**: Abschnitt 5a in `datenschutz.html` (Server-Protokolle und Reichweitenmessung, Art. 6 Abs. 1 lit. f DSGVO) mit der Rechtsprüfung (Punkt 5) abstimmen; Platzhalter für die Dauer der Server-Logs füllen. Verarbeitungsverzeichnis (Punkt 10) um die Reichweitenmessung ergänzen.
- [ ] Prüfen, dass auf `landing.html` weiterhin keine Cookies, kein localStorage und keine fremden Hosts im Netzwerk-Tab auftauchen (nur der eigene Worker).
- Lesen: App, Tab Übersicht, Karte „Landingpage-Statistik“ (nur für den Inhaber, erscheint erst, wenn es Daten gibt; 7, 30 oder 90 Tage). Rohdaten: `GET /admin/analytics` mit dem App-Passwort oder Admin-Anmeldung.
- Grenzen: Es gibt keine „einzelnen Besucher“ (dafür wäre eine Kennung nötig). „Klicks pro Aufruf“ ist eine Näherung, ein Besucher kann mehrfach klicken. Eigene Besuche lassen sich ohne Cookie oder Speicher nicht herausfiltern; schalte in deinem Browser „Do Not Track“ oder „Global Privacy Control“ ein, dann wird nichts gezählt.

## Was blockiert was

| Punkt | Blockiert |
|---|---|
| 1 Gewerbe | 2, 3, 11, Impressum |
| 4 Domain | 14, 15, öffentliche Rechtstexte |
| 5 Rechtstexte | 15, 17 |
| 6 und 7 Cloudflare, Secrets | Login, Credits, Zahlung |
| 11 Stripe | Checkout, 12, 13 |
| 14 und 15 Google | Start ohne Einladungsbeschränkung |
| 17 Platzhalter | öffentlicher Start |

## Vorlage: Begründung je Bereich (für Google, englisch)

- **youtube.upload**: "Schnittpult lets a user create short videos with AI and, only after the user presses the upload button, publish or schedule them on the user's own YouTube channel. The scope is used for no other purpose."
- **youtube.readonly**: "Schnittpult shows the user their own channel's videos and playlists (titles, view counts, publish dates) in a personal overview so they can pick what to refine or re-publish. Data is shown only to that user and is not shared, sold or used for advertising."
- **yt-analytics.readonly**: "Schnittpult shows the user their own channel analytics (views, watch time, subscribers) in the same overview. The data is shown only to the user."
- Data handling: access tokens stay in the user's browser; revoke any time at https://myaccount.google.com/permissions; deletion on request. {Nach der Umsetzung prüfen und anpassen.}

## Skript für das Demovideo (ca. 3 bis 4 Minuten, Bildschirmaufnahme mit Sprecherstimme auf Englisch)

1. Startseite der App auf deiner Domain zeigen; Name „Schnittpult“ und Link zur Datenschutzerklärung zeigen.
2. „Mit Google anmelden“ klicken. **Die Adressleiste muss die Domain zeigen**, und der Zustimmungsbildschirm mit App-Name, Domain und allen drei angefragten Bereichen muss vollständig sichtbar sein. Sprich dazu: "This is the consent screen. The app asks for these three permissions."
3. Bereiche bestätigen und zurück in die App wechseln.
4. Ein kurzes Video erzeugen (Grok Lite, wenige Sekunden) und es in der Liste zeigen.
5. **youtube.upload**: Titel eintragen, Upload klicken, danach das Video im YouTube-Studio des Kanals zeigen. Dazu sagen, dass nichts ohne Klick hochgeladen wird.
6. **youtube.readonly und yt-analytics.readonly**: Übersichtsseite öffnen, Kanalname, Videoliste und Statistik zeigen und jeweils sagen, wofür die Daten angezeigt werden.
7. Zeigen, wie der Zugriff widerrufen wird: Google-Konto, Drittanbieter-Apps, Schnittpult entfernen. Zeigen, wie ein Konto in der App gelöscht wird {nach Umsetzung}.
8. Video bei YouTube „nicht gelistet“ hochladen und den Link in den Antrag einfügen.

## Hinweise

- Texte: Die fünf Seiten sind **ungeprüfte Entwürfe**, mit gelben Platzhaltern für alles, was nur du weißt. Keine Angaben sind erfunden.
- Die Seiten sind `noindex` und aus der App **nicht** verlinkt, bis Punkt 17 erledigt ist.
