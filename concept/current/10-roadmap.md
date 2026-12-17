# 10 – Entwicklung, Prototyp und Tests

Alle folgenden Schritte sind Planungsvorschläge, keine zugesagten Termine oder technische Festlegungen. Ziel ist eine überprüfbare Kernmechanik, bevor große Karten und viele Spieler umgesetzt werden.

| Meilenstein | Ergebnis | Abnahmekriterium |
|---|---|---|
| M0 | Kleine Testkarte mit zwei HQs | Bewegung und beide sicheren HQs funktionieren |
| M1 | Zwei-Teams-Partie und serverseitige Uhr | drei 18/6-Zyklen; Partie endet korrekt |
| M2 | Infizierte und Tages-/Nacht-KI | tags Nähe/Lärm, nachts stärkere Bedrohung und FOB-Angriffe |
| M3 | Zivilisten und Evakuierung | lebender NPC erreicht HQ; einmalige Wertung, FOB zählt nicht |
| M4 | Fahrzeuge, FOB und Ressourcen | Spieler errichten Sammelstelle und transportieren Gruppen |
| M5 | Multiplayer, persönliche Wirtschaft und Anti-Griefing | mehrere Spieler kooperieren, Belohnungen und Sanktionen nachvollziehbar |
| M6 | Saisonprofil und zentrale Persistenz | XP bleibt bei Wechsel zwischen freigegebenen Servern erhalten |
| M7 | Suburbia als erste vollständige Karte | spielbarer kompletter Matchablauf mit unterschiedlichen Zonen |
| M8 | Heartland und Metropolitan | eigene Gameplay-Schwerpunkte, Fairness und Performance geprüft |

Mehrspieler- und Autoritätsentscheidungen bereits ab M0 berücksichtigen; nicht erst nach Fertigstellung eines Einzelspieler-Prototyps ergänzen.

## MVP

Eine kompakte Karte, zwei HQs, zwei Teams, ein Einsatzgebiet, Zivilisten, landbasierter Gruppentransport, wenige FOB-Module, Tag-/Nachtverhalten, Punkte am HQ, persönliche Grundwirtschaft und Basisskill-XP. Hubschrauber, zusätzliche Karten, umfangreiche Zerstörung und vollständige Saisonverwaltung bleiben Teil der Zielvision, können technisch gestaffelt umgesetzt werden.

## Testfälle

- Direkter Transport und Transport über FOB führen beide zur korrekten HQ-Wertung.
- Abbruch, Verlust eines NPC und mehrmaliges Umladen erzeugen keine unberechtigten Punkte.
- Nachtwechsel während einer Fahrt; gefährdete FOB und sicheres HQ.
- Spieler übernimmt Fahrzeug oder Rettungsaufgabe eines Teammitglieds.
- Beide Mannschaften können Zivilisten im Gebiet erreichen; niemand kann allein durch Angriffe auf das andere Team gewinnen.
- Verbindungsabbruch und erneuter Beitritt verlieren keine bestätigten Ergebnisse oder duplizieren XP.
- Saisonwechsel und unterschiedliche Serverregeln werden nachvollziehbar behandelt.

## Risiken und Messgrößen

NPC-Wegfindung in Gebäuden, viele gleichzeitige Infizierte, Netzwerk- und CPU-Last, lange Fahrzeiten, kompetitive Fairness, missbrauchbare Prämien, Griefing und Umfang der Karten. Erfassen: Server-Tickzeit, aktive NPC-Anzahl, Evakuierungsdauer, HQ-Fahrzeiten, Punkteverteilung, Anteil nicht kämpfender Beiträge, nächtlicher FOB-Verlust und Spielerabbrüche.

Unreal Engine 5 ist als Engine festgelegt (D14); realistischer, skalierbarer Grafikstil (D15). Konkrete Zielplattformen, Serverhosting, Backend, Zielspielerzahl und maximale NPC-Dichte bleiben offen. Frühzeitig Hardware- und Multiplayer-Lasttests durchführen. Siehe [Technik und Plattformen](11-technology.md).
