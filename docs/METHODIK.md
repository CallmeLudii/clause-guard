# Bedienung, Methodik und Grenzen

## Demo bedienen

| Bereich | Was du tun kannst | Ergebnis |
|---|---|---|
| [Interaktiver Einstieg](https://callmeludii.github.io/clause-guard/) | Regler ziehen oder per Tab und Pfeiltasten bedienen | Musterseite und markierte Fundstellen vergleichen |
| [Quick test](https://callmeludii.github.io/clause-guard/#test) | Beispiel laden oder Text einfügen, dann **Check** drücken | Aktuelle Regelprüfung der eingefügten Klauseln, ohne Modellanfrage |
| [Examples](https://callmeludii.github.io/clause-guard/#samples) | NDA, Agenturvertrag oder englischen Dienstleistungsvertrag wählen | Gespeicherter Bericht mit Ergebnissen der Regel- und Modellprüfung |
| Antwortentwurf | Im gespeicherten Bericht **Copy draft** auswählen | Bearbeitbarer Entwurf für eine Rückfrage |

Für den Schnelltest kannst du die Abschnitte mit `§ 1` oder `1.` und einer Überschrift gliedern. Er nimmt Klartext bis 200.000 Zeichen entgegen. Die Seite verarbeitet Eingaben im Browser und sendet sie bei der Prüfung nicht an einen Dienst. Über **Clear** lässt sich das Eingabefeld leeren. Wer die Demo lokal öffnen möchte, kann das Repo herunterladen und `index.html` mit den Verzeichnissen `img/` und `fonts/` daneben im Browser starten.

## Prüfkategorien und Bewertungslogik

Die neun Kategorien sind Zahlungsziel, unbegrenzte Haftung, Rechteübergang vor Zahlung, Wettbewerbsverbot, Vertragsstrafe ohne Obergrenze, unbefristete Geheimhaltung, automatische Verlängerung, ausländisches Recht oder Gerichtsstand und einseitige Vertragsänderungen. Die Regeln suchen nach sprachlichen Mustern und, wo möglich, prüfen sie Beträge und Fristen. Die Schwellen sind bewusst einfach gewählt. Ein Zahlungsziel von 90 Tagen liegt beispielsweise über der gesetzten roten Schwelle von 60 Tagen.

Ein roter Treffer heißt, dass die Demo eine vertiefte Sichtung priorisiert. Gelb markiert einen Prüfpunkt. Grün zeigt an, dass die angewendete Prüfung keinen entsprechenden Hinweis gesetzt hat. Die Farben eignen sich als Hilfe zum Navigieren im Vertrag.

Die private Vollversion ergänzt Textgewinnung aus PDF, DOCX und TXT, lokale Analyse mit Ollama, HTML- und JSON-Berichte sowie einen n8n-Anschluss. Gescannte PDFs ohne Textschicht brauchen eine vorgelagerte Texterkennung. In der Modellstufe werden Zitate für Heraufstufungen programmatisch mit dem Vertragstext abgeglichen. Dieser Abgleich prüft, ob die zitierte Stelle vorkommt. Die fachliche Tragfähigkeit der Begründung bleibt Gegenstand menschlicher Prüfung.

## Dokumentierte Versuche

| Aufbau im Entwicklungsprojekt | Eingebaute Auffälligkeiten gefunden | Markierungen bei 34 als unkritisch eingestuften Klauseln |
|---|---:|---:|
| Überarbeitete Regeln | 20 von 20 | 0 von 34 |
| Überarbeitete Regeln und Modell mit Prompt v1 | 20 von 20 | 11 von 34 |
| Überarbeitete Regeln und Modell mit Prompt v2 | 20 von 20 | 1 von 34 |

Die Vergleichswerte stammen aus sechs synthetischen Verträgen und zuvor festgelegten Projektannotationen. Die Annotationen wurden fachlich nicht unabhängig verifiziert. Die Regeln und der zweite Prompt wurden mit Kenntnis dieser Fälle weiterentwickelt. Auf drei damals neuen Verträgen hatten die ursprünglichen Regeln beim ersten Durchlauf **4 von 10** eingebauten Auffälligkeiten gefunden. Diese Differenz zeigt, warum die verbesserten Werte keine Trefferquote für unbekannte Verträge sind.

Die lokalen Tests prüften die Implementierung. Der Abgleich von Browser- und Python-Regeln umfasste 10 Texte mit 69 Klauseln und 31 Treffern, mit identischen Ergebnissen in den verglichenen Fällen. Die Prüfung deckt das Verhalten auf den beschriebenen Eingaben ab. Für Entscheidungen über reale Verträge dient ClauseGuard als Lesehilfe. Es bietet keine Rechtsberatung.
