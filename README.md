# ClauseGuard · Vertragsprüfung als interaktive Demo

![ClauseGuard – Hold your contract up to the light](docs/assets/banner.jpg)

**Welche Vertragsstellen sollte ich vor der Unterschrift genauer lesen?** ClauseGuard markiert potenziell auffällige Klauseln, zeigt ihre Fundstellen und macht sichtbar, welche Prüfregel angeschlagen hat. Die Live-Demo enthält einen Browser-Schnelltest und drei erfundene Verträge mit vorberechneten Ergebnissen.

**[Schnelltest öffnen](https://callmeludii.github.io/clause-guard/#test)** · [Drei Fallbeispiele ansehen](https://callmeludii.github.io/clause-guard/#samples) · [Fallstudie lesen](docs/FALLSTUDIE.md) · [Bedienung und Methodik](docs/METHODIK.md)

![HTML und JavaScript](https://img.shields.io/badge/JavaScript-Browser--Schnelltest-282c31?logo=javascript&logoColor=F7DF1E) ![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-Live--Demo-282c31?logo=github&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-dokumentierte_Beispiell%C3%A4ufe-8f302b)

*English summary: ClauseGuard is a contract-screening portfolio showcase. The browser check applies nine rules locally. Three fictional cases show previously recorded rule-and-model reports with clause references and draft responses.*

## In einer Minute ausprobieren

1. Öffne den [Schnelltest](https://callmeludii.github.io/clause-guard/#test). Klicke **Load sample: agency contract** und anschließend **Check**.
2. Lies die Meldung zu **90 Tagen Zahlungsziel** und öffne die Fundstelle. Prüfe danach, wie der Schnelltest den Übergang der Nutzungsrechte und das Wettbewerbsverbot einordnet.
3. Öffne unter [Examples](https://callmeludii.github.io/clause-guard/#samples) den **Agency framework contract**. Dort gibt es zusätzlich drei priorisierte Fundstellen, Klauseldetails und einen vorberechneten Antwortentwurf.

Im Schnelltest werden eigene Texte als Klartext im Browser verarbeitet. Die Analyse auf der Seite führt keine Live-Modellanfragen aus. Die hinterlegten Modellbeispiele wurden vorher lokal mit Ollama erzeugt. Die [Anleitung](docs/METHODIK.md#demo-bedienen) erklärt, wie du die beiden Ergebnisse auseinanderhältst.

## Drei Verträge, drei Prüfaufgaben

| Fiktives Beispiel | Was der gespeicherte Bericht zeigt | Textdatei |
|---|---|---|
| Geheimhaltungsvereinbarung | Auffällige Dauer, Haftung, Vertragsstrafe und Gerichtsstand | [NDA](examples/01_nda_fallenreich.txt) |
| Agenturrahmenvertrag | 90 Tage Zahlungsziel, Rechteübergang unabhängig von der Zahlung und ein Wettbewerbsverbot | [Agenturvertrag](examples/02_rahmenvertrag_agentur.txt) |
| Dienstleistungsvertrag auf Englisch | Automatische Verlängerung wird gelb markiert, obwohl das Modell die Klausel grün bewertet hat | [Services agreement](examples/03_services_clean.txt) |

Die Markierungen sind Hinweise für eine erste Sichtung. Sie beurteilen weder die rechtliche Wirksamkeit einer Klausel noch die Sicherheit des gesamten Vertrags. Die eingebauten Schwellen sind Projektannahmen.

## Wie ClauseGuard zu einer Markierung kommt

```mermaid
flowchart LR
    A["Vertragstext"] --> B["In Klauseln gliedern"]
    B --> C["Regelprüfung und Fundstellen"]
    B -. "lokale Vollversion" .-> D["Ollama liest die Klausel"]
    D --> E["Einstufung und Zitat abgleichen"]
    C --> F["Ampel und Klauselliste"]
    E --> F
    F -. "gespeicherte Fallberichte" .-> G["Prioritäten und Antwortentwurf"]
```

In der lokalen Vollversion darf das Modell eine Regelstufe bestätigen oder mit einer überprüfbaren Textstelle anheben. Ein niedrigeres Modellurteil lässt die Regelstufe bestehen. Die Browser-Demo führt die Regelprüfung selbst aus und zeigt die umfangreicheren Berichte anhand synthetischer Verträge.

## Was belegt ist

- **17 automatisierte Tests** aus der lokalen Vollversion sind im Vorbereitungslauf bestanden.
- Ein Vergleich der JavaScript- und Python-Regeln auf **10 Texten, 69 Klauseln und 31 Treffern** ergab keine Abweichungen zwischen den Implementierungen.
- Bei der Entwicklung wurden sechs erfundene Verträge verwendet. Die überarbeiteten Regeln fanden 20 von 20 eingebauten Auffälligkeiten. Dieselben Verträge waren Teil der Überarbeitung, daher ist der Wert ein Entwicklungsergebnis. [Versuchsaufbau und bekannte Fehlalarme](docs/METHODIK.md#dokumentierte-versuche)

## Umfang und Nutzungsrechte

Eigenprojekt von **Erik Rusert-Beck**. Öffentlich sind die statische Browser-Demo, die Fallberichte, synthetische Beispiele und diese Dokumentation. Der lokale Python-Kern, Modell-Prompts und der n8n-Workflow gehören zur privaten Vollversion. Der ausgelieferte Browser-Code ist einsehbar.

Für das Showcase wird keine Open-Source-Lizenz angeboten. Die mitgelieferten Schriften haben eigene [SIL-OFL-Lizenztexte](fonts/README.md). [Bildmaterial und Prompts](docs/BILDER.md)
