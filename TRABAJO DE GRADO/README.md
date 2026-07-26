# Comparación de Random Forest, CNN y Vision Transformer para la Detección de Deforestación en Zonas de Aptitud Cafetera del Cauca (2020-2023)

Evaluación comparativa de tres arquitecturas de aprendizaje automático y profundo para la identificación de pérdida de cobertura boscosa en polígonos de alta aptitud cafetera del departamento del Cauca, Colombia, desarrollada en el marco de la Maestría en Ciencia de los Datos y Analítica de la Universidad EAFIT.

## Resumen

La deforestación asociada a cadenas de producción agrícola constituye uno de los principales desafíos ambientales contemporáneos, y adquiere una relevancia particular para la caficultura colombiana ante la entrada en vigor del Reglamento de la Unión Europea sobre Productos Libres de Deforestación (EUDR). Este proyecto entrena y compara tres modelos de clasificación supervisada, Random Forest, Convolutional Neural Network y Vision Transformer, para identificar pérdida de cobertura boscosa en polígonos de aptitud cafetera alta del Cauca, utilizando imágenes Landsat 8 y la capa de pérdida forestal Global Forest Change para el periodo 2020-2023. El modelo con mejor desempeño fue el Vision Transformer entrenado con bandas espectrales crudas, con una precisión del 67 por ciento, un recall del 83 por ciento y un AUC-ROC de 0,96.

## Contexto y motivación

El departamento del Cauca concentra una proporción relevante de los polígonos de aptitud cafetera alta del país y forma parte de una región en expansión productiva. La entrada en vigor de la EUDR exige a los productores de café trazabilidad verificable respecto al origen de sus predios, sin que existan actualmente herramientas geoespaciales focalizadas que permitan identificar, de manera oportuna y localizada, zonas de pérdida de cobertura boscosa dentro de este tipo específico de polígonos productivos. Los productos de monitoreo forestal de escala global, si bien constituyen un estándar técnico ampliamente utilizado, presentan limitaciones de omisión en regiones de alta nubosidad y no distinguen entre procesos permanentes de deforestación y perturbaciones temporales, lo que restringe su aplicabilidad directa a la verificación de trazabilidad cafetera. Este proyecto busca aportar evidencia metodológica que contribuya al monitoreo territorial de la deforestación en este contexto.

## Objetivos

**Objetivo general.** Determinar cuál de los modelos de inteligencia artificial evaluados identifica con mejor desempeño la pérdida de cobertura boscosa en zonas de aptitud alta en café en el departamento del Cauca.

**Objetivos específicos.**

- Entrenar diversos modelos de inteligencia artificial para identificar zonas deforestadas.
- Clasificar las zonas de aptitud cafetera alta como áreas deforestadas o conservadas, a partir de fuentes de información satelital e histórica.
- Comparar el desempeño de distintos modelos supervisados de aprendizaje automático para identificar aquel con mayor capacidad de clasificación.
- Evaluar el desempeño de los modelos mediante métricas adecuadas para clases desbalanceadas, incluyendo precisión, recall, F1-Score y AUC-ROC.

## Datos

El proyecto integra tres fuentes de información:

- **SIPRA-UPRA.** Polígonos de aptitud cafetera del departamento del Cauca, filtrados a la categoría de aptitud alta (28.026 polígonos), publicados por la Unidad de Planificación Rural Agropecuaria bajo el principio de datos abiertos del Estado colombiano.
- **Landsat 8 (Colección 2, Nivel 2).** Imágenes satelitales obtenidas mediante Google Earth Engine para el periodo 2020-2023, procesadas como composiciones anuales por mediana para mitigar el efecto de la alta nubosidad de la región. Se extrajeron seis bandas espectrales (B2 a B7) y cuatro índices derivados (NDVI, NBR, NDWI, EVI).
- **Global Forest Change (Hansen et al.).** Capa de pérdida forestal anual desarrollada por el laboratorio Global Land Analysis and Discovery de la Universidad de Maryland, utilizada como variable objetivo binaria de deforestación.

El área de estudio se organizó en 61 grillas de 512 por 512 píxeles, agrupadas posteriormente en 13 mosaicos para facilitar el procesamiento y la inspección visual.

## Metodología

Se evaluaron tres arquitecturas bajo tres configuraciones de variables independientes: bandas espectrales únicamente, índices derivados únicamente, y la combinación de ambas. La partición entre entrenamiento y prueba se realizó por mosaico geográfico completo, mosaicos 0 a 9 para entrenamiento y mosaicos 10 a 12 para prueba, con el fin de evitar autocorrelación espacial entre observaciones vecinas.

- **Random Forest.** Configurado con 100 árboles, profundidad máxima de 20 y pesos balanceados por clase, implementado con scikit-learn.
- **Convolutional Neural Network.** Arquitectura de dos bloques convolucionales con normalización por lotes y regularización por Dropout, entrenada sobre parches espaciales de 7 por 7 píxeles centrados en cada píxel de interés.
- **Vision Transformer.** Codificador de cuatro bloques con atención multi-cabeza, procesando los mismos parches de 7 por 7 píxeles mediante mecanismos de auto-atención en lugar de convoluciones. El entrenamiento se limitó a cinco épocas debido a restricciones de cómputo, condición documentada explícitamente como limitante en la interpretación de los resultados.

La evaluación se realizó mediante precisión, recall, F1-Score y AUC-ROC, con intervalos de confianza al 95 por ciento calculados mediante remuestreo bootstrap, dado el fuerte desbalance de clases presente en los datos (tasa de deforestación cercana al 0,09 por ciento del universo de píxeles).

## Estructura del repositorio

```
.
├── notebooks/
│   ├── RF__11_.ipynb              Entrenamiento y evaluación del modelo Random Forest
│   ├── CNN.ipynb                  Entrenamiento y evaluación del modelo Convolutional Neural Network
│   └── ViT.ipynb                  Entrenamiento y evaluación del modelo Vision Transformer
├── scripts/
│   └── bootstrap_umbral_rf.py     Análisis de estabilidad del umbral de decisión mediante remuestreo bootstrap
├── resultados/
│   ├── predicciones_rf.pkl        Probabilidades predichas por el Random Forest sobre el conjunto de prueba
│   └── resultado_bootstrap_umbral_rf.pkl
├── documento/
│   └── tesis.pdf                  Documento completo del proyecto de grado
└── README.md
```

La estructura anterior refleja los componentes centrales identificados durante el desarrollo del proyecto y puede ajustarse para reflejar con exactitud la organización final del repositorio.

## Requisitos

- Python 3.10 o superior
- numpy, pandas
- scikit-learn
- rasterio
- tensorflow (arquitecturas CNN y Vision Transformer)
- google-cloud-storage y google-auth (acceso a Google Cloud Storage)
- earthengine-api (extracción de imágenes desde Google Earth Engine)
- matplotlib, seaborn (visualización)

Adicionalmente, se requiere una cuenta de Google Cloud Platform con facturación activa y acceso a Google Earth Engine para reproducir la extracción de imágenes satelitales desde el origen.

## Reproducción

1. Configurar las credenciales de Google Earth Engine y Google Cloud Storage.
2. Ejecutar la extracción de imágenes Landsat 8 y de la capa Global Forest Change para el área de estudio y el periodo definido.
3. Ejecutar el notebook correspondiente a cada modelo (`RF__11_.ipynb`, `CNN.ipynb`, `ViT.ipynb`) para reproducir el entrenamiento y la evaluación bajo las tres configuraciones de variables.
4. Ejecutar `bootstrap_umbral_rf.py` sobre las predicciones guardadas para reproducir el análisis de estabilidad del umbral de decisión.

## Resultados principales

Métricas de validación para la clase de deforestación, modo de bandas espectrales, con intervalos de confianza del 95 por ciento calculados mediante bootstrap:

| Modelo | Precisión | Recall | F1 | AUC-ROC |
|---|---|---|---|---|
| Vision Transformer | 0,67 | 0,83 | 0,74 | 0,96 |
| Convolutional Neural Network | 0,58 | 0,83 | 0,69 | 0,95 |
| Random Forest | 0,16 | 0,08 | 0,11 | 0,71 |

Las configuraciones basadas únicamente en índices espectrales derivados, así como la configuración combinada, presentaron un desempeño sustancialmente inferior en los tres modelos, con valores de AUC-ROC cercanos al azar.

## Limitaciones

El principal limitante identificado en el proyecto es de naturaleza metodológica y no arquitectural: el fuerte desbalance entre píxeles de bosque y de deforestación dificulta que los modelos aprendan representaciones robustas de la clase minoritaria. Asimismo, el proyecto no incorporó inicialmente una partición de validación independiente para la calibración de umbrales de decisión, limitación identificada durante el proceso de evaluación por pares y documentada de forma explícita en la sección de limitaciones metodológicas del documento, junto con el análisis de estabilidad realizado como acción correctiva alternativa. El modelo Vision Transformer, adicionalmente, completó únicamente cinco épocas de entrenamiento debido a restricciones de cómputo, lo que sugiere un margen de mejora no explorado en el desempeño reportado.

## Autoría y afiliación

María del Rosario Castro Mantilla
Maestría en Ciencia de los Datos y Analítica, Universidad EAFIT
Asesora: Eleonora Dávalos Alvarez

## Citación

Castro Mantilla, M. del R. (2026). *Comparación de Random Forest, CNN y Vision Transformer para detectar deforestación en zonas de aptitud cafetera del Cauca (2020-2023): una aproximación desde la EUDR*. Proyecto de grado, Maestría en Ciencia de los Datos y Analítica, Universidad EAFIT.
