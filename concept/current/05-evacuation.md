# 05 – Zivilisten und Evakuierung

## Festgelegt

Zivilisten aus dem ausgewählten Gebiet müssen in ein befestigtes HQ gebracht werden. Eine FOB ist eine freiwillige Zwischenstation, an der mehrere Zivilisten gesammelt und beispielsweise in einen Gruppentransporter verladen werden können. Land- und Luftfahrzeuge einschließlich Hubschraubern sind möglich. Eine erfolgreiche Abgabe am HQ erzeugt die Mannschaftspunkte; die Mannschaft mit den meisten Evakuierungen gewinnt.

## Rettungskette

```mermaid
flowchart TD
    A[Zivilisten im Einsatzgebiet finden] --> B[Sichern und aufnehmen]
    B --> C[Direkter Transport]
    B --> D[FOB: sammeln und schützen]
    D --> E[Gruppentransport per Land oder Luft]
    C --> F[Befestigtes HQ]
    E --> F
    F --> G[Erfolgreiche Evakuierung zählt]
```

## Zivilistenverhalten (Vorschläge)

Zivilisten sind NPCs mit Zuständen wie verborgen, entdeckt, wartend, folgend, im Fahrzeug, in der FOB, evakuiert oder verstorben. Mögliche Merkmale: Verletzung, Mobilität, Panik, Gruppengröße. Unterstützung durch sichere Wege und medizinische Betreuung könnte ihre Rettung erleichtern. Die Mannschaft sollte klare Rückmeldungen über Anzahl, Zustand, Transportplätze und Ziel bekommen.

Beispiel: Eine Gruppe wird in mehreren Häusern gefunden. Zwei Spieler bringen sie zur FOB, ein weiterer behandelt Verletzte, ein Fahrer lädt sie in einen Bus und bringt sie ins HQ. Erst bei Ankunft werden die lebenden Zivilisten gezählt.

## Punkte und Beitragsbelohnung (Vorschlag)

Die Mannschaftswertung ist von persönlichen Geld- und XP-Belohnungen zu trennen. Jeder evakuierte NPC soll serverseitig eine eindeutige ID besitzen; erneute Abgabe oder wiederholtes Umladen darf keine weiteren Punkte oder Belohnungen erzeugen.

| Beitrag | Beispielanteil einer Rettungsprämie |
|---|---:|
| Auffinden und Sichern | 30 % |
| Betreuung/Medizin | 15 % |
| Transport zur FOB | 20 % |
| Transport zum HQ | 35 % |

Die Anteile sind ein ungetesteter Diskussionsvorschlag. Direkte Evakuierung darf nicht benachteiligt werden; bei fehlenden Zwischenschritten ist die Prämienverteilung anzupassen.

## Offen

Mannschaftszuordnung bei gemeinsamer Rettung, Wechsel zwischen Teams, Zivilisten ohne Transportplätze, NPC-Steuerung per Befehlen, Wiederbelebung/Verletzungen, Verteilung der Prämie, Rettung nach Partienende, Regeln gegen NPC-Blockaden und Zivilisten außerhalb des Einsatzgebiets.
