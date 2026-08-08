

# V-Bridge: Conectando Conocimientos Previos Generativos de Video a una Restauración Versátil de Imágenes con Pocos Ejemplos

<p align="center">
  📄 <a href="https://arxiv.org/pdf/2603.13089" target="_blank">Artículo</a> &nbsp; | &nbsp;
  🤗 <a href="https://huggingface.co/desimfj/V-Bridge" target="_blank">Modelo</a> &nbsp; | &nbsp;
  🌐 <a href="https://zhengsh123.github.io/V-Bridge/" target="_blank">Sitio Web</a> &nbsp; | &nbsp;
</p>

Este repositorio contiene el código para el artículo V-Bridge: Conectando Conocimientos Previos Generativos de Video a una Restauración Versátil de Imágenes con Pocos Ejemplos.

## Descripción General

Los modelos generativos de video a gran escala se entrenan con grandes y diversos conjuntos de datos visuales, lo que les permite internalizar ricos conocimientos previos estructurales, semánticos y dinámicos del mundo visual. Aunque estos modelos han demostrado una capacidad de generación impresionante, su potencial como aprendices visuales de propósito general sigue siendo en gran medida inexplorado. En este trabajo, presentamos V-Bridge, un marco que conecta esta capacidad latente a tareas de restauración versátil de imágenes con pocos ejemplos. Reinterpretamos la restauración de imágenes no como un problema de regresión estática, sino como un proceso generativo progresivo, y aprovechamos los modelos de video para simular el refinamiento gradual desde entradas degradadas hasta salidas de alta fidelidad. Sorprendentemente, con solo 1.000 muestras de entrenamiento multi-tarea (menos del 2\% de los métodos de restauración existentes), los modelos de video preentrenados pueden inducirse para realizar una restauración de imágenes competitiva, logrando múltiples tareas con un solo modelo, rivalizando con arquitecturas especializadas diseñadas explícitamente para este propósito. Nuestros hallazgos revelan que los modelos generativos de video aprenden implícitamente conocimientos previos de restauración poderosos y transferibles que pueden activarse con datos extremadamente limitados, desafiando la frontera tradicional entre el modelado generativo y la visión por computadora de bajo nivel, y abriendo un nuevo paradigma de diseño para modelos base en tareas visuales.


<p align="center"><img src="img/teaser.png" style="width: 100%;"></p>
<p align="center">
  <em>Figura 1: Izquierda: La restauración de imágenes se formula como generación de video progresiva con corrección de deriva de fotogramas. Derecha: Aprovechar los conocimientos previos generativos de video conduce a una mayor generalización bajo datos limitados en comparación con los métodos actuales de restauración de imágenes.</em>
</p>

## Tareas Pendientes
- [x] Lanzar código de pruebas.
- [ ] Lanzar código de entrenamiento.
- [ ] Lanzar conjunto de datos de entrenamiento.
- [ ] Optimizar la velocidad de inferencia.

## Experimentos

### Evaluación
Por favor, consulte V-Bridge/README.md:

Los resultados visuales clave de V-Bridge son los siguientes:

<p align="center"><img src="img/results.png" style="width: 100%;"></p>

## Contacto

Si está interesado en nuestro trabajo, por favor contáctenos en:

\- Shenghe Zheng: shenghez.zheng@gmail.com

## Cita
```
@article{zheng2026V-Bridge,
  title={V-Bridge: Bridging Video Generative Priors to Versatile Few-shot Image Restoration},
  author={Zheng, Shenghe and Jiang, Junpeng and Li, Wenbo},
  journal={arXiv preprint arXiv.2603.13089},
  year={2026}
}
```

## Referencias

Agradecemos a los proyectos de código abierto [VideoX-Fun](https://github.com/aigc-apps/VideoX-Fun), [Wan-AI](https://huggingface.co/Wan-AI).
