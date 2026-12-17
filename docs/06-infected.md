# 06 – Infizierte, Tag und Nacht

## Festgelegt

Eine Partie umfasst drei Zyklen mit jeweils 18 Ingame-Stunden Tag und sechs Ingame-Stunden Nacht (75 % / 25 %). Der Wechsel beeinflusst das Verhalten der Infizierten erheblich und ist nicht nur kosmetisch.

| Eigenschaft | Tag | Nacht |
|---|---|---|
| Grundverhalten | passiv, nicht ständig auf Jagd | aggressiv |
| Wahrnehmung | reagiert bei Nähe oder lauten Geräuschen | deutlich bedrohlicher, weitere Details offen |
| Geschwindigkeit | niedriger als nachts | höher |
| Stärke | niedriger als nachts | höher |
| Gebäude und FOBs | keine regelmäßigen aktiven Angriffe als Grundverhalten | können aktiv angegriffen werden |
| Schwerpunkt | Erkundung, Rettung, Aufbau | Überleben, Verteidigung, riskante Rettung |

## KI-Konzept (Vorschlag)

Zustände: Umherwandern → Reiz wahrnehmen → untersuchen → verfolgen → angreifen → Ziel verlieren → zurück zur Suche. Nachts ergänzen Gruppenbildung und Angriffe auf geeignete Gebäude/FOBs den Ablauf.

Geräusche sind Spielparameter: Fahrzeuge, Hubschrauber, Generatoren und Kämpfe können abhängig vom Geräuschprofil mehr Infizierte aufmerksam machen. Die Tages-KI soll trotzdem Raum für geplante Rettung lassen. Verhaltensradien, Geschwindigkeiten, Schadenswerte und Hörschwellen bleiben Balancing-Parameter.

## Horden und Eskalation (Vorschläge)

Infizierte können sich zu dynamischen Horden zusammenschließen. Größere Gruppen sind besonders nachts gefährlich. Eine zunehmende Bedrohung von Nacht eins bis drei wurde diskutiert, ist aber nicht beschlossen. Horden sollen weder garantiert jede FOB zerstören noch dauerhaft einen unspielbaren Zustand erzeugen. Das HQ bleibt entsprechend der Kernregel vor Zombies sicher.

## Technische Fragen

Serverseitige Zustandsverwaltung, Navigation in Innenräumen, veränderliche Hindernisse durch FOB-Bau, NPC-Simulation bei großen Entfernungen, Last durch viele gleichzeitige Einheiten und Netzwerksynchronisierung. Vor der Festlegung einer maximalen Hordengröße sind Lasttests nötig.

## Offen

Zeitpunkte für Sonnenauf-/untergang, Übergang abrupt oder graduell, Nachtwahrnehmung, Hordenbildung, Spawn/Despawn, Verhalten in Gebäuden, unterschiedliche Infiziertentypen und genaue Zerstörungsmechanik.
