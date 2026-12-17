# Konsolenunterstützung – Nintendo Switch 2, Xbox und PlayStation

- Datum: 2026-12-17
- Status: In Diskussion
- Bereich: Technik, Plattformen, Multiplayer
- Betroffene Dokumente: [Technik](../current/11-technology.md), [Roadmap](../current/10-roadmap.md)
- UE5 ist bestätigt; keine Konsolenveröffentlichung oder konkrete Zielwerte beschlossen.

## Idee

PC zuerst, aber Architektur von Beginn an portierbar halten. Spätere native Versionen für Nintendo Switch 2, PlayStation 5 und Xbox Series X/S prüfen, ggf. mit Crossplay und einem gemeinsamen Saisonprofil. Für die Switch 2 wären eigene Grafikprofile für Handheld und Dock erforderlich.

## Zielwerte (ungetestete Vorschläge)

- Stabile 30 FPS als erster Switch-2-Machbarkeitstest (33,3 ms Framebudget); 60 FPS als ambitioniertes optionales Ziel.
- Handheld: dynamische interne Auflösung, Ausgabe bis 1080p; Dock: dynamische Auflösung und Upscaling, kein verpflichtendes 4K.
- Plattformübergreifend gleiche Regeln, Zivilisten, Infiziertenzustände und Trefferlogik; Grafikqualität skalieren, nicht strategische Sichtbarkeit oder Missionsinhalte auf gemeinsamen Servern.
- Steam Deck als frühes PC-Optimierungsgerät nutzen, nicht als Ersatz für Switch-2-Devkit-Tests.

## Architektur

Dedicated Server simuliert verbindlich Spielzustand, KI, Evakuierungspunkte und Wirtschaft. Clients erhalten relevante Zustände und stellen sie je nach Hardware dar. Auch Clients benötigen CPU-Zeit für Animation, Physik und Netzwerksynchronisierung. Separates Rendering-/Simulations-/Netzwerk-LOD, HLOD, reduzierte Partikel, Schatten, Texturauflösung und Animationstiefe. Keine Abhängigkeit von einer für schwache Plattformen ungeeigneten Renderer-Funktion. MassEntity ist zu evaluieren, keine Garantie für große Horden.

Controller und Maus/Tastatur von Beginn an als gleichwertige Eingabemethoden berücksichtigen; remappbare Steuerung, Radialmenüs, Kartenbedienung, lesbare Handheld-UI. Crossplay, Cross-Progression, Account-Verknüpfungen, Plattformidentität, Moderation und Anti-Cheat gesondert untersuchen.

## Zugang und Veröffentlichung

Epic dokumentiert Switch-2-Unterstützung in UE5. Konsolen-Builds benötigen Herstellerfreigabe, NDA, passende SDK/Plattformerweiterungen und eine kompilierte Engine-Source-Version. Nintendo-Developer-Portal registrieren (auch Einzelpersonen möglich), Switch-2-Zugriff beantragen, wenn verfügbar, Entwicklungsgerät und Freigabe bei Epic organisieren. Danach Plattformtests, Alterskennzeichnung, Zertifizierung und eShop-Veröffentlichung. Stand der öffentlich zugänglichen Nintendo-Seite am 17.12.2026: derzeit keine Anträge für die Switch-2-Entwicklungsumgebung angenommen. Das ist ein externer Blocker; keine Zusage zu Kosten oder Zugang. Vertrauliche SDK-Dateien oder NDA-Informationen niemals in das öffentliche Repository aufnehmen.

## Validierung

Zuerst PC-Prototyp mit kleiner Karte, skalierbaren KI-Horden, gleichzeitig aktiven Spielern, FOBs und Fahrzeugen. CPU-/GPU-Framezeit, Speicher, Server-Tickzeit, Bandbreite, Stabilität während Nachtangriffen messen. Dann Steam Deck testen, später echte Konsolen-Devkits. Crossplay erst nach technischer und plattformseitiger Freigabe beschließen.

## Quellen

- [Epic: Konsolenentwicklung](https://dev.epicgames.com/community/learning/knowledge-base/B9xk/getting-started-with-console-development-for-unreal-engine-and-epic-online-services)
- [Epic: Nintendo Switch 2](https://dev.epicgames.com/documentation/en-us/unreal-engine/nintendo-switch-2)
- [Epic: Lumen Performance Guide](https://dev.epicgames.com/documentation/unreal-engine/lumen-performance-guide-for-unreal-engine)
- [Nintendo: Switch 2 Entwicklungszugang](https://developer.nintendo.com/home/developing-for-switch2)
- [Nintendo: Entwicklungsprozess](https://developer.nintendo.com/web/development/the-process)
- [Nintendo: Switch 2 Spezifikationen](https://www.nintendo.com/de-de/Hardware/Nintendo-Switch-2/Nintendo-Switch-2-Spezifikationen-2785627.html)

## Entscheidung

Offen: Plattformprioritäten, Crossplay, Ziel-FPS, Hardwareprofile, Nintendo-Zugang und Portierungsaufwand. Keine Release-Zusage.
