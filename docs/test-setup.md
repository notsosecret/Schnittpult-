# Testaufbau: Abo-Modus testen, ohne die Live-App anzufassen

Stand 15.12.2026. Alles hier ist **vorbereitet, nichts ist angelegt**: Es gibt keine Cloudflare-Ressource, kein Stripe-Objekt und kein Geheimnis. Du legst die Dinge selbst an (Teil A bis D). Keine Schlüssel in Chat, Repo oder Code; Werte gibst du nur in Cloudflare, Stripe und der Konsole ein.

## So ist es gebaut

| | Live | Test |
| --- | --- | --- |
| Worker | `bruno-worker` (`wrangler.jsonc`, wird vom Cloudflare-Build aus `main` deployt) | `bruno-worker-test` (**eigene Datei** `wrangler.test.jsonc` im Worker-Repo, wird nur von Hand deployt) |
| Datenbank (D1) | `schnittpult` | `schnittpult-test` |
| Speicher (R2) | `schnittpult-videos` | `schnittpult-videos-test` |
| Secrets und Variablen | die bestehenden | eigene, nur für den Test-Worker (`SUBSCRIPTIONS_ENABLED=1` fest in `wrangler.test.jsonc`) |
| Stripe | nicht angeschlossen | nur **Testmodus** (der Worker lehnt Live-Schlüssel ohnehin ab) |
| App | `https://notsosecret.github.io/Schnittpult-/` | `https://notsosecret.github.io/Schnittpult-/test/` (lädt dieselbe `index.html`, aber mit eigenem Browser-Speicher, Banner **TESTMODUS** und `noindex`; nirgends verlinkt) |

Warum die Live-Seite unberührt bleibt:
- `wrangler.jsonc` ist **unverändert**. Der Cloudflare-Build liest nur diese Datei. Ein Probelauf `wrangler deploy --dry-run` mit ihr klappt wie vorher.
- Die Test-Seite `test/index.html` ändert die Live-App (`index.html`) nicht. Sie lädt sie und leitet dabei alle `localStorage`-/`sessionStorage`-Schlüssel auf das Präfix `TEST:` um. Deine Live-Anmeldung, Personas und die Live-Worker-Adresse im selben Browser werden weder gelesen noch überschrieben (geprüft mit einem Browsertest).
- Die Testseite verweigert die Adresse des Live-Workers und jede Adresse, deren Name nicht „test“ enthält.
- Google-Login: Die Test-Seite liegt auf **derselben Herkunft** (`https://notsosecret.github.io`) wie die Live-App. Du kannst deshalb die bestehende Google-OAuth-Client-ID weiterverwenden; es braucht keine neue autorisierte Herkunft.

### Kostenschutz (was ich gewählt habe)
Ich habe die Videoerzeugung **nicht** durch eine Attrappe ersetzt (das wäre ein Eingriff in den Worker-Code, und du willst den echten Ablauf sehen). Stattdessen drei Sperren:
1. In `wrangler.test.jsonc`: `DAILY_USD_CAP=2` (Notbremse für alle Testnutzer zusammen, höchstens 2 $ pro 24 Stunden), `DAILY_CREDIT_CAP=6` (pro Nutzer; jede Anfrage über 6 Credits wird abgelehnt, **bevor** etwas an fal geht), `MAX_RUNNING_JOBS=1`.
2. Nur Grok: Der Testablauf nutzt ausschließlich den 1-Sekunden-Testclip („Grok einrichten“, ca. 0,02 bis 0,03 $). Kling ist im Worker nicht gesperrt, wird im Test aber nie gewählt; ein Kling-Versuch wäre durch die 6 Credits ohnehin nicht möglich (5 Credits pro Sekunde, 3 Sekunden Minimum).
3. **Eigene Schlüssel** für fal und Anthropic, nur für den Test-Worker, damit du sie nach dem Test mit einem Klick widerrufen kannst. Setze, wenn du kannst, bei Anthropic einen Ausgabenlimit-Wert für den zugehörigen Workspace. Die fal-Guthabenschwelle (`FAL_BALANCE_FLOOR`) schützt hier **nicht**, weil sie ohne `FAL_BILLING_KEY` nicht greift. Bei fal am besten keine automatische Aufladung einschalten.

Erwartete Gesamtkosten des Testskripts unten: unter 0,10 $ (ein Grok-Clip, ein paar Claude-Aufrufe), Stripe im Testmodus kostet nichts.

---

## Teil A: Cloudflare (nur du)

Voraussetzung: Node.js, Konto bei Cloudflare, im Worker-Repo `npx wrangler login` (einmal im Browser bestätigen). Das Repo `bruno-worker` frisch holen (`git pull`), dann im Ordner:

1. **Test-Worker deployen** (legt ihn und die Ressourcen an):
   ```
   npx wrangler deploy -c wrangler.test.jsonc
   ```
   Wrangler legt dabei selbst die D1-Datenbank `schnittpult-test` und den R2-Bucket `schnittpult-videos-test` an (automatische Bereitstellung, wie beim Live-Worker bei der D1-Datenbank). Fragt Wrangler nach, mit „Ja“ bestätigen. Klappt das für den Bucket nicht, einmal `npx wrangler r2 bucket create schnittpult-videos-test` ausführen und das Deployen wiederholen. Am Ende steht die Adresse, etwa `https://bruno-worker-test.<dein-konto>.workers.dev`. **Notiere sie.**
   Wichtig: immer mit `-c wrangler.test.jsonc`. Ohne diesen Zusatz würdest du den Live-Worker deployen.
2. **Secrets setzen** (der Wert wird abgefragt oder per Pipe übergeben, er erscheint nirgends im Befehl). Immer mit `-c wrangler.test.jsonc`:

   | Name | Was |
   | --- | --- |
   | `SESSION_SECRET` | mindestens 32 Zufallszeichen: `openssl rand -hex 32 \| npx wrangler secret put SESSION_SECRET -c wrangler.test.jsonc` |
   | `APP_PASSWORD` | ein **eigenes** Test-Passwort für die Inhaber-Anmeldung (nicht das Live-Passwort) |
   | `GOOGLE_CLIENT_ID` | die OAuth-Client-ID (Teil B), keine Geheimzahl, aber so ablegen |
   | `FAL_KEY` | eigener fal-Schlüssel nur für den Test |
   | `ANTHROPIC_API_KEY` | eigener Anthropic-Schlüssel nur für den Test (am besten Workspace mit Ausgabenlimit) |
   | `STRIPE_SECRET_KEY` | Testschlüssel `sk_test_…` (Teil C) |
   | `STRIPE_WEBHOOK_SECRET` | `whsec_…` des Test-Webhooks (Teil C, Schritt 3) |
   | `STRIPE_PRICE_STARTER`, `STRIPE_PRICE_CREATOR`, `STRIPE_PRICE_PRO`, `STRIPE_PRICE_TOPUP` | die vier `price_…` aus dem Stripe-Testmodus. Es sind keine Geheimnisse, du kannst sie aber auch einfach als Secret ablegen. |

   Optional: `OWNER_EMAIL` (deine Google-Adresse, dann wird sie im Test zum Inhaber) und `STRIPE_CONSENT=0`, falls du den Pflicht-Haken im Checkout im Test überspringen willst (sonst muss in Stripe unter „öffentliche Angaben“ ein Link zu den Nutzungsbedingungen stehen, siehe `bruno-worker/docs/stripe-setup.md` Abschnitt 6). `STRIPE_MANAGED_PAYMENTS` im Test **nicht** setzen, außer du hast es im Testmodus aktiviert.
3. **Prüfen**: `https://<test-worker>/auth/config` im Browser öffnen. Erwartet: `{"enabled":true,"googleClientId":"…"}`.

## Teil B: Google-Login (nur du)

1. In der Google Cloud Console unter „APIs und Dienste“, „Anmeldedaten“ den **bestehenden** OAuth-Web-Client öffnen. Unter „Autorisierte JavaScript-Quellen“ muss `https://notsosecret.github.io` stehen (steht dort schon, wenn der Login der Live-App läuft). Es muss nichts Neues eingetragen werden.
2. Soll der Test einen **eigenen** Client bekommen: neuen Web-Client anlegen, Quelle `https://notsosecret.github.io` eintragen, die ID als `GOOGLE_CLIENT_ID` des Test-Workers setzen.
3. Steht der Zustimmungsbildschirm auf „Testing“: das **zweite Google-Konto** unter „Testnutzer“ eintragen, sonst lehnt Google es ab.

## Teil C: Stripe, nur Testmodus (nur du)

Oben im Stripe-Dashboard den **Testmodus** einschalten (ein Live-Schlüssel wird vom Worker ohnehin abgelehnt). Details und Texte: `bruno-worker/docs/stripe-setup.md`.
1. Vier Produkte mit Preisen anlegen (Starter 12 €/Monat, Creator 29 €/Monat, Pro 59 €/Monat, Top-up 10 € einmalig), die vier `price_…` notieren.
2. Entwickler, API-Schlüssel: Testschlüssel `sk_test_…` kopieren und als Secret setzen (Teil A).
3. Entwickler, Webhooks, Endpunkt hinzufügen: URL `https://<test-worker>/billing/webhook`; Ereignisse `checkout.session.completed`, `checkout.session.async_payment_succeeded`, `invoice.paid`, `customer.subscription.updated`, `customer.subscription.deleted`, `charge.refunded`, `charge.dispute.created`. Das Signing Secret `whsec_…` als `STRIPE_WEBHOOK_SECRET` setzen.
4. Kundenportal im Testmodus speichern (Abo kündigen am Ende des Zeitraums erlauben).

## Teil D: Test-Seite öffnen

1. `https://notsosecret.github.io/Schnittpult-/test/` öffnen (erst, wenn die Test-Seite auf `main` veröffentlicht ist; das ist der Fall, sobald du den Merge freigegeben hast).
2. Die Adresse des Test-Workers eintragen, „Testmodus starten“. Oben erscheint der gelb-schwarze Streifen **TESTMODUS**. Alternativ einmalig `…/test/?worker=https://<test-worker>`.
3. Test-Daten löschen: Knopf „Zurücksetzen“ im Streifen. Die Live-App bleibt unberührt.

## Testskript (Reihenfolge)

Vorher: Zahlungen nur mit Stripe-Testkarten (`4242 4242 4242 4242`, beliebiges Ablaufdatum in der Zukunft, beliebige CVC). Nutze für den Test ein zweites Google-Konto, das noch nie in der App war.

| # | Aktion | Erwartet |
| --- | --- | --- |
| 1 | Test-Seite öffnen, mit dem zweiten Google-Konto anmelden | Anmeldung klappt, Streifen **TESTMODUS** bleibt sichtbar |
| 2 | Ohne Abo Funktionen anklicken | Paywall: nur die Seite „Abo“ ist erreichbar, deutsche Meldung („Du hast kein aktives Abo …“) |
| 3 | „Starter“ wählen, Checkout, Haken setzen, mit `4242 …` zahlen | Rückkehr zur Test-Seite („Danke! Deine Zahlung wird verbucht“) |
| 4 | Einige Sekunden warten | Credits-Chip zeigt 120 Credits, Paywall verschwindet. Im Stripe-Dashboard beim Webhook: Lieferungen mit Status 200 |
| 5 | Einstellungen, „⚡ Grok einrichten“, den 1-Sekunden-Testclip starten (ca. 0,03 $) | Clip erscheint; die Credits sinken um etwa 1; der Verlauf zeigt die Buchung |
| 6 | Grok als Video-Modell wählen, ein Video von **10 Sekunden** anfordern | Abgelehnt mit „Tageslimit … höchstens 6 Credits“ (Code `daily_cap`), es entstehen keine Kosten |
| 7 | Stripe-Dashboard, Zahlungen, die Test-Zahlung öffnen, „Rückerstattung“ (voll) | Nach kurzer Zeit: Credits zurückgebucht (Chip 0), Plan „Kein Abo“, Paywall wieder da, Verlauf zeigt die Rückbuchung |
| 8 | Neues Abo mit Starter abschließen (wie 3), dann in der App „Abo verwalten“ (Kundenportal), „Abo kündigen“ | Anzeige „endet am …“; Credits bleiben bis dahin. Für sofortiges Ende im Stripe-Dashboard das Abo sofort kündigen: Paywall wieder da |
| 9 | Auf der Test-Seite „Abmelden“, dann unter „Inhaber / Admin“ mit `APP_PASSWORD` des Test-Workers anmelden | Inhaber-Ansicht ohne Paywall und ohne Credits-Chip, Dollar-Ansicht wie gehabt |
| 10 | **Live-App öffnen** (`…/Schnittpult-/`, ohne `/test/`) | Unverändert, kein Streifen, Anmeldung und Daten wie zuvor |

Läuft etwas anders als erwartet: Webhook-Lieferungen (Stripe), `npx wrangler tail -c wrangler.test.jsonc` (Live-Log des Test-Workers) und die Fehlermeldung aus der App an mich.

## Abbauen

1. Stripe (Testmodus): Webhook-Endpunkt löschen, Produkte archivieren, Testschlüssel bei Bedarf neu erzeugen.
2. fal und Anthropic: die Test-Schlüssel widerrufen.
3. Cloudflare, im Worker-Repo:
   ```
   npx wrangler delete -c wrangler.test.jsonc          # löscht den Test-Worker samt seiner Secrets
   npx wrangler d1 delete schnittpult-test
   ```
   Den R2-Bucket `schnittpult-videos-test` im Dashboard leeren (R2, Bucket, Objekte auswählen, löschen) und dann löschen (`npx wrangler r2 bucket delete schnittpult-videos-test`; Wrangler löscht nur leere Buckets). **Vorsicht bei den Namen**: Niemals `schnittpult` oder `schnittpult-videos` (die Live-Ressourcen) löschen.
4. Browser: Knopf „Zurücksetzen“ auf der Test-Seite.
5. Repos (optional, wenn nie wieder getestet wird): `test/` und `docs/test-setup.md` im App-Repo, `wrangler.test.jsonc` im Worker-Repo entfernen.
