# Hi3D 1024 on AMD Radeon RX 6800

[English](README.md) | [Français](README.fr.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Italiano](README.it.md)

### Presentación

Experimento del 26 de octubre de 2026: ejecución local de Hi3D v1.0, orientado a NVIDIA/CUDA, en una AMD Radeon RX 6800. Se conservaron los pesos oficiales y se utilizaron implementaciones experimentales de PyTorch para convoluciones dispersas y atención, con voxelización en CPU. Sin servicios externos de generación ni API de pago.

### Entorno y método

- RX 6800 (16 GB de VRAM), Windows y entorno PyTorch ROCm existente según los informes.
- También recuerdo haber utilizado ZLUDA; su versión y función exacta en estas pruebas no están verificadas.
- Convoluciones submanifold y atención exacta por bloques acotados; voxelización y reparación local en CPU.
- Entorno aislado, inferencia sin conexión, instalaciones existentes intactas.
- Supervisor independiente, dos hilos CPU, prioridad baja, límite de RAM del proceso de 14 GiB, mínimo de 8 GiB libres en el sistema y límite del asignador GPU de PyTorch de 6 GiB para las pruebas 1024.

### Primera prueba 512

Se completó el refinamiento de un cubo a partir de una imagen y una malla inicial: DINOv2/CLIP, voxelización, Transformer oficial (1.805.497.888 parámetros), VAE, FlexiCubes y exportación OBJ/GLB. Prueba reducida: dos pasos y 56 puntos efectivos de soporte.

- Tiempo total: 52,66 s; GPU PyTorch asignada/reservada: 3,63/3,87 GiB; RAM del proceso: 7,68 GiB.
- Salida: 3.201 vértices y 6.398 triángulos; malla cerrada según Trimesh.

### Resultados 1024

Transformer oficial `transformer_1024`, pasada directa `refine_voxels`, resolución de estructura 128, 25 pasos, semilla 261026. Entrada: malla de un jarrón e imagen de referencia.

| Presupuesto | Puntos efectivos | Tiempo supervisado (s) | VRAM reservada PyTorch (GiB) | Triángulos reparados | IoU silueta (dos vistas) |
|---:|---:|---:|---:|---:|---:|
| 3072 | 2756 | 155.78 | 3.990 | 389288 | 0.98657 / 0.98632 |
| 4096 | 3708 | 160.28 | 4.066 | 503352 | 0.98132 / 0.98001 |
| 5120 | 4748 | 180.62 | 4.125 | 635436 | 0.97718 / 0.97877 |
| 6144 | 5312 | 226.71* | — | 705806 | 0.988806 / 0.988578 |
| 8192 | 7892 | 283.92 | 4.391 | 1000006 | 0.977151 / 0.979799 |

*6144: suma del proceso inicial y la reanudación de la decodificación, sin reparación ni comparación. El decodificador reanudado reservó 1,328 GiB. En 5120 el supervisor detuvo el proceso durante el cierre, después de exportar; los archivos se comprobaron y repararon en CPU. Los demás tiempos tampoco incluyen reparación ni comparación separadas.

El presupuesto 6144 obtuvo la mejor coincidencia de silueta. Con 8192 se alcanzaron 500.005 vértices y 1.000.006 triángulos tras la reparación, pero con menor fidelidad de silueta. Pico de VRAM asignada: 3,871 GiB; RAM del proceso: 9,017 GiB.

### Límites y reproducibilidad

- Resolución nominal 1024 con soporte reducido respecto a los 90.000 puntos estándar; no se validó la cadena completa 512 a 1024.
- Hi3D v1.0 refina una malla existente condicionada por una imagen; no genera desde una imagen sola.
- IoU de dos siluetas no equivale a calidad 3D global. Se comprobó el cierre y la orientación tras reparar, no la imprimibilidad ni las autointersecciones.
- Los contadores PyTorch excluyen memoria adicional del controlador/contexto. No se midió la fluidez del escritorio.
- No se afirma paridad completa con NVIDIA ni se probó el entrenamiento.
- No se incluyen versiones exactas de dependencias, registros, cambios de código ni mallas. Es un informe experimental, no una guía reproducible ni una versión oficial.

Archivos útiles para una publicación futura: `amd_reference.py`, `cpu_voxel.py`, `test_complete.py`, `test_decode.py`, `supervise_decode.py`, `Objet-execution.log`, `Objet-resultats.json`, `Supervision-objet.json`, OBJ/GLB. Deben conservarse las licencias y avisos originales al publicar el código.
