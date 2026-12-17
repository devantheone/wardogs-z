# 11 – Technik und Plattformen

## Festgelegt

- Unreal Engine 5 als Game Engine (D14).
- Realistischer Grafikstil und breite PC-Kompatibilität (D15).
- Die konkrete Engine-Version, Hardwareanforderungen und Konsolenveröffentlichungen sind nicht beschlossen.

## Technische Richtung (Vorschläge)

C++ für leistungs- und netzwerkkritische Systeme; Blueprints für Iteration; World Partition und HLOD für große Karten; MassEntity/MassGameplay als zu prüfende Basis für KI-Skalierung; serverautoritatives Multiplayer-Modell mit relevanzbasierter Replikation. Rendering und Gameplay unabhängig voneinander skalieren. Kein verpflichtendes Hardware-Raytracing. Lumen, Nanite und Upscaling nur nach zielplattformspezifischen Tests; alternative Darstellung für niedrige Grafikstufen.

PC-Referenzziel: GTX 1660 / RX 590, 16 GB RAM, 1080p Low bei 60 FPS mit Upscaling, ohne Leistungsgarantie. Der Prototyp muss CPU-, GPU-, RAM- und Netzwerkbudgets unter typischer und maximaler Last messen.

## Plattformen (Prüfziele, keine Release-Zusage)

| Plattform | Vorschlag |
|---|---|
| Windows/Steam | zuerst entwickeln und testen |
| Steam Deck/SteamOS | früh als zusätzliches schwächeres Testgerät; Proton und Anti-Cheat-Kompatibilität prüfen |
| PlayStation 5, Xbox Series X/S | spätere Portierung, Zulassung und Zertifizierung prüfen |
| Nintendo Switch 2 | ambitioniertes späteres Ziel; Handheld- und Dock-Modus getrennt testen |

Konsolenspezifische Details und Machbarkeit: [Plattformkonzept](../ideas/2026-12-17-console-support.md).
