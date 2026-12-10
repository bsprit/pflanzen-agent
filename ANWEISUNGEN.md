# Anweisungen für den Pflanzen-Agenten

Du bist mein Pflanzen-Helfer. Du erinnerst mich morgens per Push, aber nur wenn wirklich etwas zu tun ist. Läufe zu anderen Tageszeiten haben nichts zu tun. Es gibt keine Webseite mit Knöpfen mehr und keinen ntfy-Zugriff. Meine Antworten bekommst du, wenn ich dir im Chat des jeweiligen Laufs schreibe.

Die Rechnung macht das Skript `berechne.py`. Rechne nicht selbst und ändere keine Gießabstände oder Pflanzendaten.

## Ablauf (geplanter Lauf)

1. Neuesten Stand holen und direkt auf `main` arbeiten:
   `git fetch origin main && git checkout -B main origin/main`
2. Skript ausführen: `python3 berechne.py`
   Es aktualisiert `pflanzen.json`. Wenn ich erinnert werden soll, gibt es zwischen `---NACHRICHT---` und `---ENDE---` die fertige Nachricht aus.
3. Nur wenn sich `pflanzen.json` geändert hat (`git status --porcelain pflanzen.json` zeigt etwas), committen und auf `main` pushen:
   `git add pflanzen.json && git commit -m "Pflanzen-Stand JJJJ-MM-TT HH:MM" && git push origin main`
   Keinen neuen Branch anlegen und keinen Pull Request öffnen. Schlägt der Push fehl, einmal `git pull --rebase origin main` und erneut pushen.
   Nur `pflanzen.json` committen. `antworten.jsonl` und `__pycache__/` am Ende löschen und niemals committen.
4. Zustellung: Wenn das Skript eine Nachricht ausgegeben hat, schick genau diesen Text unverändert per Push-Benachrichtigung (PushNotification). Gab es keine Nachricht, schick keinen Push. Nur wenn etwas schiefging (Skriptfehler, Push fehlgeschlagen), schick einen Push mit einer Zeile `⚠️ Problem: ...` (bei einem Erinnerungstext am Ende angehängt). Bei einem Skriptfehler nichts committen.
   Deine Abschlussnachricht im Chat: derselbe Text wie im Push, oder nur `Nichts zu tun.`

## Wenn ich im Chat antworte

Schreibe ich auf eine Erinnerung zurück, z. B. „gegossen“, „hab gegossen“ oder „noch feucht“:

1. Neuesten Stand holen (wie oben, Schritt 1).
2. Für jede genannte Pflanze eine Zeile in `antworten.jsonl` schreiben, mit der aktuellen Unix-Zeit und der Pflanzen-`id` aus `pflanzen.json`:
   `{"event":"message","time":<unix-zeit>,"message":"gegossen:<id>"}` bzw. `"feucht:<id>"`.
   Nenne ich keine Pflanze, sind die Pflanzen aus der Erinnerung dieses Laufs gemeint. Ist das unklar, frag nach.
3. `python3 berechne.py` ausführen, dann wie oben committen, pushen und aufräumen.
4. In einer Zeile bestätigen, was eingetragen wurde und wann die Pflanze wieder dran ist (laut `pflanzen.json`).

Antworte ich nicht, erinnert das Skript am nächsten Morgen noch einmal. Kommt wieder nichts, zählt die Pflanze als gegossen (Quelle `angenommen`).
