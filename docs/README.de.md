![DUEAVO — Adaptives Raytracing von SIDERIS RESEARCH](assets/dueavo.svg)

[English](../README.md) · [Entwurf](design.md) · [Messverfahren](benchmarking.md) · [Mitwirken](../CONTRIBUTING.md) · [MIT-Lizenz](../LICENSE)

# DUEAVO

**Wo kann ein Renderer Strahlen einsparen, ohne dass bei Bewegung Details verloren gehen?** DUEAVO ist ein Forschungsprojekt für einen herstellerübergreifenden Raytracing-Injector. Er soll in Spielen arbeiten, die bereits DirectX Raytracing (DXR) oder Vulkan-Raytracing nutzen.

**Stand · Entwurfsphase.** Hier findest du den Entwurf und das geplante Messverfahren. Es gibt noch keine installierbare Version, bestätigte Spielekompatibilität oder gemessenen Leistungsgewinne.

## Der erste Versuch

Eine bewegliche Leuchttafel spiegelt sich in einem glatten Spiegel und auf einer rauen Metallplatte. Bei einem Kameraschwenk verdeckt eine Säule das Spiegelbild der Tafel. Kann der Renderer auf der Metallplatte Strahlen sparen, während das Spiegelbild scharf bleibt und die Reflexion rechtzeitig verschwindet?

Wir wollen drei Varianten vergleichen. Zuerst läuft der unveränderte Renderer, dann DUEAVO mit ausgeschalteten Optimierungen und schließlich DUEAVO mit einer einzigen Methode zur adaptiven Strahlverteilung. Die Messung umfasst auch die Auswahl der Strahlen und die Rekonstruktion. Entscheidend ist, ob der **gesamte Frame** schneller fertig wird und die Bildqualität in Bewegung erhalten bleibt.

## Wo DUEAVO ansetzt

DUEAVO soll vor der Rekonstruktion eingreifen, wenn der Renderer die Strahlen auswählt. Das Spiel soll seinen Entrauscher und Upscaler beibehalten können. Auch die native Ausgabe ohne Upscaling ist vorgesehen.

| Bereich | Geplante Tests |
| --- | --- |
| Grafikschnittstellen | DirectX 12 mit DXR und Vulkan-Raytracing, jeweils separat |
| Hardware | AMD Radeon, NVIDIA GeForce und Intel Arc |
| Rekonstruktion | Native Ausgabe, DLSS einschließlich Ray Reconstruction, FSR und XeSS |
| Integration | Gemeinsamer Kern mit Profilen für geprüfte Renderdurchläufe. Unbekannte Durchläufe bleiben unverändert. |

DUEAVO ist unabhängig von RedScale, OptiScaler und RRBridge. Eine spätere Integration mit RedScale wäre optional.

## Forschungsplan

| Etappe | Prüfkriterium |
| --- | --- |
| **D001 · Ausgangsmessung** | Dieselbe Kamerafahrt wiederholen und die Zusatzkosten von DUEAVO bei abgeschalteten Optimierungen messen. |
| **D002 · Reflexionen** | Eine adaptive Strahlverteilung testen und die Framezeiten zusammen mit vergleichbaren Bildfolgen veröffentlichen. |
| **D003 · Übertragbarkeit** | Den Versuch mit einer zweiten Grafikschnittstelle und auf einer GPU eines anderen Herstellers wiederholen. |
| **D004 · Spielintegration** | Eine konkrete Spielversion prüfen und dokumentieren, wann DUEAVO auf den ursprünglichen Rendering-Ablauf zurückschaltet. |

Die [technischen Notizen](design.md) und das [Messverfahren](benchmarking.md) sind auf Englisch verfügbar. [Einen reproduzierbaren Versuch vorschlagen](https://github.com/SIDERIS-RESEARCH/DUEAVO/issues/new/choose).

---

**DUEAVO** steht für *Dynamic Unified Engine for Adaptive Visibility Optimization*. Ein Projekt von [SIDERIS;RESEARCH](https://github.com/SIDERIS-RESEARCH).
