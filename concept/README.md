# Spielkonzept – Game Design Document

**Aktueller Stand:** Version 0.1 · Konzeptphase · 17.12.2026

Dieser Ordner ist die zentrale Dokumentation der Spielidee. Die aktuell gültige Konzeption liegt unter `current/`; neue Ideen und Änderungsvorschläge werden separat gesammelt, bis sie besprochen und angenommen sind.

## Ordnerstruktur

| Ordner | Zweck |
|---|---|
| [current/](current/README.md) | Aktueller GDD, thematisch gegliedert; auch ausdrücklich markierte vorläufige Annahmen |
| [ideas/](ideas/README.md) | Neue eigenständige Ideen, noch nicht in das Konzept übernommen |
| [revisions/](revisions/README.md) | Ausgearbeitete Überarbeitungen und Alternativen zu bestehenden Mechaniken |
| [decisions/](decisions/README.md) | Entscheidungsprotokoll und offene Fragen |
| [archive/](archive/README.md) | Historische Meilenstein-Stände und nicht weiterverfolgte Entwürfe |

## Arbeitsablauf

1. Neue Ideen mit der [Ideenvorlage](ideas/_template.md) ablegen.
2. Änderungen an bestehenden Systemen mit der [Überarbeitungsvorlage](revisions/_template.md) beschreiben und auf das betroffene aktuelle Dokument verweisen.
3. Vorschläge gemeinsam bewerten; Entscheidung im [Entscheidungsprotokoll](decisions/decision-log.md) festhalten.
4. Bei Annahme die betroffenen Dateien in `current/` aktualisieren und die Quelle als angenommen markieren. Es gibt nur einen aktuellen Konzeptstand.
5. Bei wesentlichen Meilensteinen kann ein Git-Tag gesetzt oder ein eingefrorener Stand in `archive/` abgelegt werden. Git erhält die gesamte Änderungshistorie; kleine Änderungen benötigen keine Dateikopien.

## Status und Regeln

- **Festgelegt:** vom Projektinitiator ausdrücklich bestätigt.
- **Vorläufig:** ausdrücklich genannte, noch veränderbare Zielwerte.
- **Vorschlag:** bisher diskutierte oder neu konkretisierte Option, noch nicht beschlossen.
- **Offen:** Entscheidung ausstehend.
- Neue Ideen und Überarbeitungen können zusätzlich den Bearbeitungsstatus „Entwurf“, „In Diskussion“, „Angenommen“, „Abgelehnt“ oder „Zurückgestellt“ tragen.

Keine vorgeschlagenen Zahlen, Features oder Namen ohne ausdrückliche Entscheidung als beschlossen behandeln. Die jüngste bestätigte Entscheidung hat Vorrang.

Dateinamen in Kleinbuchstaben mit Bindestrichen; neue Ideen und Überarbeitungen beginnen mit Datum im Format `YYYY-MM-DD-kurzer-name.md`. Bei Änderungen interne Links pflegen.

Der Repository-Name ist ein Arbeitstitel. Genre-Referenzen dienen der Orientierung an allgemeinen Mechaniken; das Projekt soll eigene Karten, Systeme, Figuren, Gestaltung und Assets entwickeln. Diese Dokumentation ist noch kein spielbarer Prototyp.
