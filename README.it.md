# Hi3D 1024 on AMD Radeon RX 6800

[English](README.md) | [Français](README.fr.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Italiano](README.it.md)

### Panoramica

Esperimento del 26 ottobre 2026: esecuzione locale di Hi3D v1.0, con dipendenze orientate a NVIDIA/CUDA, su AMD Radeon RX 6800. Sono stati mantenuti i pesi ufficiali, utilizzando implementazioni sperimentali PyTorch per convoluzioni sparse e attenzione, con voxelizzazione su CPU. Nessun servizio esterno di generazione o API a pagamento.

### Ambiente e metodo

- RX 6800 (16 GB di VRAM), Windows, ambiente PyTorch ROCm esistente secondo i rapporti.
- Ricordo di aver utilizzato anche ZLUDA; versione e ruolo esatto in questi test non sono verificati.
- Convoluzioni submanifold e attenzione esatta a blocchi limitati; voxelizzazione e riparazione locale su CPU.
- Ambiente isolato, inferenza offline, installazioni esistenti inalterate.
- Watchdog indipendente, due thread CPU, priorità bassa, limite RAM del processo di 14 GiB, almeno 8 GiB di RAM di sistema disponibili e limite dell'allocatore GPU PyTorch di 6 GiB per i test 1024.

### Primo test 512

Completato il raffinamento di un cubo da immagine e mesh iniziale: DINOv2/CLIP, voxelizzazione, Transformer ufficiale (1.805.497.888 parametri), VAE, FlexiCubes ed esportazione OBJ/GLB. Test ridotto a due passaggi e 56 punti di supporto effettivi.

- Tempo totale: 52,66 s; memoria GPU PyTorch allocata/riservata: 3,63/3,87 GiB; RAM del processo: 7,68 GiB.
- Risultato: 3.201 vertici, 6.398 triangoli, mesh chiusa secondo Trimesh.

### Risultati 1024

Transformer ufficiale `transformer_1024`, passaggio diretto `refine_voxels`, risoluzione strutturale 128, 25 passaggi, seed 261026. Input: mesh di un vaso e immagine di riferimento.

| Budget supporto | Punti effettivi | Tempo supervisionato (s) | VRAM riservata PyTorch (GiB) | Triangoli riparati | IoU silhouette (due viste) |
|---:|---:|---:|---:|---:|---:|
| 3072 | 2756 | 155.78 | 3.990 | 389288 | 0.98657 / 0.98632 |
| 4096 | 3708 | 160.28 | 4.066 | 503352 | 0.98132 / 0.98001 |
| 5120 | 4748 | 180.62 | 4.125 | 635436 | 0.97718 / 0.97877 |
| 6144 | 5312 | 226.71* | — | 705806 | 0.988806 / 0.988578 |
| 8192 | 7892 | 283.92 | 4.391 | 1000006 | 0.977151 / 0.979799 |

*6144: somma del processo iniziale e della ripresa della decodifica, esclusi riparazione e confronto. Il solo decoder ripreso ha riservato 1,328 GiB. A 5120 il watchdog ha interrotto il processo durante la chiusura dopo l'esportazione; i file sono stati verificati e riparati su CPU. Anche gli altri tempi escludono riparazioni e confronti separati.

Il budget 6144 ha ottenuto la migliore corrispondenza delle silhouette. A 8192 sono stati prodotti 500.005 vertici e 1.000.006 triangoli dopo la riparazione, ma con minore fedeltà delle silhouette. Picco VRAM allocata: 3,871 GiB; RAM del processo: 9,017 GiB.

### Limiti e riproducibilità

- Risoluzione nominale 1024 con supporto ridotto rispetto ai 90.000 punti standard; catena completa da 512 a 1024 non validata.
- Hi3D v1.0 raffina una mesh esistente condizionata da un'immagine; non genera da una sola immagine.
- IoU delle silhouette su due viste non misura la qualità 3D globale. Chiusura e orientamento verificati dopo riparazione; stampabilità e autointersezioni non certificate.
- I contatori PyTorch escludono la memoria aggiuntiva del driver/contesto. Reattività del desktop non misurata.
- Nessuna dichiarazione di parità completa con NVIDIA; addestramento non testato.
- Versioni esatte delle dipendenze, log, modifiche al codice e mesh non inclusi. Rapporto sperimentale, non guida riproducibile né release ufficiale.

File utili per una futura pubblicazione: `amd_reference.py`, `cpu_voxel.py`, `test_complete.py`, `test_decode.py`, `supervise_decode.py`, `Objet-execution.log`, `Objet-resultats.json`, `Supervision-objet.json`, OBJ/GLB. Le licenze e le note originali devono essere conservate in caso di pubblicazione del codice.
