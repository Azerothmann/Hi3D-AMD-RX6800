# Hi3D 1024 on AMD Radeon RX 6800

[English](README.md) | [Français](README.fr.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Italiano](README.it.md)

### Présentation

Cette expérimentation du 26 octobre 2026 étudie le fonctionnement local de Hi3D v1.0, initialement orienté NVIDIA/CUDA, sur une AMD Radeon RX 6800. Les poids officiels sont conservés. Les convolutions creuses et l’attention utilisent des remplacements expérimentaux PyTorch, avec voxelisation CPU. Aucun service externe de génération ni API payante.

### Environnement et méthode

- AMD Radeon RX 6800 (16 Go de VRAM), Windows.
- Environnement PyTorch ROCm existant, mentionné dans les rapports.
- ZLUDA également utilisé selon mon souvenir ; sa version exacte et son rôle dans ces essais restent à confirmer.
- Convolutions submanifold et attention exacte par blocs bornés.
- Voxelisation et réparation locale du maillage sur CPU.
- Environnement isolé, inférence hors ligne, installations existantes préservées.
- Superviseur indépendant, deux threads CPU, priorité basse, plafond RAM processus de 14 Gio, minimum de 8 Gio disponibles sur le système et plafond allocateur GPU PyTorch de 6 Gio pour les essais 1024.

### Premier essai 512

Le parcours complet de raffinement d’un cube à partir d’une image et d’un maillage initial a abouti : DINOv2/CLIP, voxelisation, Transformer officiel, VAE, FlexiCubes et export OBJ/GLB. Le Transformer contenait 1 805 497 888 paramètres. Ce premier test réduit utilisait deux étapes et 56 points de support effectifs.

- Durée totale : 52,66 s.
- Pic GPU PyTorch alloué/réservé : 3,63/3,87 Gio.
- Pic RAM processus : 7,68 Gio.
- Sortie : 3 201 sommets, 6 398 triangles, maillage fermé selon Trimesh.

### Résultats 1024

Transformer officiel `transformer_1024`, passe directe `refine_voxels`, structure 128, 25 étapes, graine 261026. Entrées : maillage d’un vase et image de référence.

| Budget support | Points effectifs | Durée supervisée (s) | VRAM réservée PyTorch (Gio) | Triangles réparés | IoU silhouette (deux vues) |
|---:|---:|---:|---:|---:|---:|
| 3072 | 2756 | 155,78 | 3,990 | 389288 | 0,98657 / 0,98632 |
| 4096 | 3708 | 160,28 | 4,066 | 503352 | 0,98132 / 0,98001 |
| 5120 | 4748 | 180,62 | 4,125 | 635436 | 0,97718 / 0,97877 |
| 6144 | 5312 | 226,71* | — | 705806 | 0,988806 / 0,988578 |
| 8192 | 7892 | 283,92 | 4,391 | 1000006 | 0,977151 / 0,979799 |

*6144 : cumul du processus initial et de la reprise du décodage, hors réparation et comparaison. Le décodeur repris seul a réservé 1,328 Gio. À 5120, le watchdog a arrêté le processus pendant sa fermeture après export ; les fichiers ont été contrôlés et réparés sur CPU. Les autres durées excluent également les réparations et comparaisons séparées.

Le meilleur résultat de silhouette mesuré est obtenu au budget 6144. Le palier 8192 produit 500 005 sommets et 1 000 006 triangles après réparation, mais une silhouette moins fidèle. Pic VRAM allouée : 3,871 Gio ; pic RAM processus : 9,017 Gio.

### Limites et reproductibilité

- Résolution nominale 1024 avec support réduit par rapport aux 90 000 points standards ; chaîne complète 512 puis 1024 non validée.
- Hi3D v1.0 raffine un maillage existant conditionné par une image ; ce n’est pas une génération 3D à partir d’une image seule.
- L’IoU de silhouette sur deux vues ne mesure pas toute la qualité 3D. Fermeture et orientation vérifiées après réparation, mais imprimabilité et auto-intersections non certifiées.
- Les compteurs PyTorch excluent la mémoire supplémentaire du pilote et du contexte. Fluidité du Bureau non mesurée.
- Aucune revendication de parité complète avec NVIDIA, ni de validation de l’entraînement.
- Les versions exactes des dépendances, journaux, modifications sources et maillages ne sont pas joints à cette première publication. Il s’agit d’un bilan expérimental, pas d’un guide d’installation reproductible ni d’une version officielle de Hi3D.

Fichiers utiles pour une publication ultérieure : `amd_reference.py`, `cpu_voxel.py`, `test_complete.py`, `test_decode.py`, `supervise_decode.py`, `Objet-execution.log`, `Objet-resultats.json`, `Supervision-objet.json` et les sorties OBJ/GLB. Les licences et notices d’origine devront être conservées en cas de publication du code.
