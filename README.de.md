# Hi3D 1024 on AMD Radeon RX 6800

[English](README.md) | [Français](README.fr.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Italiano](README.it.md)

### Überblick

Experiment vom 26. Oktober 2026: lokaler Betrieb von Hi3D v1.0 mit NVIDIA/CUDA-orientierten Abhängigkeiten auf einer AMD Radeon RX 6800. Die offiziellen Gewichte blieben erhalten. Experimentelle PyTorch-Implementierungen ersetzten dünnbesetzte Faltungen und Attention; die Voxelisierung erfolgte auf der CPU. Keine externen Generierungsdienste oder kostenpflichtigen APIs.

### Umgebung und Vorgehen

- RX 6800 (16 GB VRAM), Windows, vorhandene PyTorch-ROCm-Umgebung laut Berichten.
- Nach meiner Erinnerung wurde auch ZLUDA verwendet; genaue Version und Rolle in diesen Tests sind nicht verifiziert.
- Submanifold-Faltungen und exakte Attention in begrenzten Blöcken; CPU-Voxelisierung und lokale Netzreparatur.
- Isolierte Umgebung, Offline-Inferenz, bestehende Installationen unverändert.
- Unabhängiger Watchdog, zwei CPU-Threads, niedrige Priorität, 14 GiB Prozess-RAM-Limit, mindestens 8 GiB freier System-RAM und 6 GiB PyTorch-GPU-Allocator-Limit für die 1024-Tests.

### Erster 512-Test

Die vollständige Verfeinerung eines Würfels aus Bild und Ausgangsnetz gelang: DINOv2/CLIP, Voxelisierung, offizieller Transformer (1.805.497.888 Parameter), VAE, FlexiCubes und OBJ/GLB-Export. Reduzierter Test mit zwei Schritten und 56 effektiven Stützpunkten.

- Gesamtzeit: 52,66 s; PyTorch-GPU-Speicher belegt/reserviert: 3,63/3,87 GiB; Prozess-RAM: 7,68 GiB.
- Ergebnis: 3.201 Eckpunkte, 6.398 Dreiecke, geschlossenes Netz laut Trimesh.

### 1024-Messwerte

Offizieller `transformer_1024`, direkter `refine_voxels`-Durchlauf, Strukturauflösung 128, 25 Schritte, Seed 261026. Eingabe: Vasennetz und Referenzbild.

| Stützpunktbudget | Effektive Punkte | Überwachte Zeit (s) | Reservierter PyTorch-VRAM (GiB) | Dreiecke nach Reparatur | Silhouetten-IoU (zwei Ansichten) |
|---:|---:|---:|---:|---:|---:|
| 3072 | 2756 | 155.78 | 3.990 | 389288 | 0.98657 / 0.98632 |
| 4096 | 3708 | 160.28 | 4.066 | 503352 | 0.98132 / 0.98001 |
| 5120 | 4748 | 180.62 | 4.125 | 635436 | 0.97718 / 0.97877 |
| 6144 | 5312 | 226.71* | — | 705806 | 0.988806 / 0.988578 |
| 8192 | 7892 | 283.92 | 4.391 | 1000006 | 0.977151 / 0.979799 |

*6144: Summe aus initialem Prozess und fortgesetzter Dekodierung, ohne Reparatur und Vergleich. Der fortgesetzte Decoder reservierte allein 1,328 GiB. Bei 5120 stoppte der Watchdog den Prozess nach dem Export während der Beendigung; Dateien wurden auf der CPU geprüft und repariert. Auch die übrigen Zeiten schließen separate Reparatur und Vergleiche aus.

Budget 6144 erzielte die beste gemessene Silhouettenübereinstimmung. Bei 8192 entstanden nach Reparatur 500.005 Eckpunkte und 1.000.006 Dreiecke, jedoch mit geringerer Silhouettentreue. Maximal belegter VRAM: 3,871 GiB; Prozess-RAM: 9,017 GiB.

### Grenzen und Reproduzierbarkeit

- Nominelle Auflösung 1024 mit reduziertem Support gegenüber dem Standardbudget von 90.000 Punkten; vollständige Kette 512 zu 1024 nicht validiert.
- Hi3D v1.0 verfeinert ein vorhandenes Netz anhand eines Bildes; keine Generierung allein aus einem Bild.
- Silhouetten-IoU zweier Ansichten ist kein globales 3D-Qualitätsmaß. Geschlossenheit und Orientierung nach Reparatur geprüft, Druckbarkeit und Selbstüberschneidungen nicht zertifiziert.
- PyTorch-Zähler erfassen keinen zusätzlichen Treiber-/Kontextspeicher. Desktop-Reaktionsfähigkeit nicht gemessen.
- Keine Behauptung vollständiger NVIDIA-Parität; Training nicht getestet.
- Genaue Abhängigkeitsversionen, Logs, Quelländerungen und Netze fehlen. Experimenteller Bericht, keine reproduzierbare Installationsanleitung oder offizielle Veröffentlichung.

Nützliche Dateien für eine spätere Veröffentlichung: `amd_reference.py`, `cpu_voxel.py`, `test_complete.py`, `test_decode.py`, `supervise_decode.py`, `Objet-execution.log`, `Objet-resultats.json`, `Supervision-objet.json`, OBJ/GLB. Bei Veröffentlichung des Codes müssen die ursprünglichen Lizenzen und Hinweise erhalten bleiben.
