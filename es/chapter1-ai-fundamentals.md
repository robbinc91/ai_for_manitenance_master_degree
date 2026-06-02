# Capítulo 1 — Fundamentos de la IA

Este capítulo proporciona los conocimientos previos sobre inteligencia artificial y aprendizaje automático que necesitarás para el resto del cuaderno de trabajo. Si ya tienes una sólida formación en IA, puedes hojear este capítulo y volver a él como repaso. Si provienes de un ámbito puramente de mantenimiento, tómate tu tiempo con él.

---

## 1.1 ¿Qué es la Inteligencia Artificial?

**La Inteligencia Artificial (AI)** es un término paraguas para las técnicas que permiten a los ordenadores realizar tareas que normalmente requieren inteligencia humana. Estas tareas incluyen:

- Reconocer patrones en los datos (imágenes, texto, señales de sensores)
- Tomar predicciones o decisiones en condiciones de incertidumbre
- Comprender y generar lenguaje natural
- Planificar y optimizar acciones

La IA **no** es una única tecnología. Es una colección de métodos, algoritmos y sistemas que comparten el objetivo de imitar aspectos del comportamiento inteligente.

### Una Breve Cronología

| Era | Hito |
|-----|-----------|
| Años 50 | Se propone la Prueba de Turing; se acuña el término "inteligencia artificial" |
| Años 70-80 | Sistemas expertos: programas basados en reglas que codifican el conocimiento humano |
| Años 90-2000 | El aprendizaje automático estadístico se vuelve dominante |
| Años 2010 | Revolución del aprendizaje profundo (reconocimiento de imágenes, voz, NLP) |
| Años 2020 | Modelos de lenguaje de gran escala, IA generativa, IA en la industria a gran escala |

El salto desde el aprendizaje profundo de los años 2010 hasta la IA actual fue impulsado por tres factores: **más datos**, **más potencia de cálculo** y **algoritmos mejores**.

---

## 1.2 Aprendizaje Automático vs. Aprendizaje Profundo

Una forma útil de entender la IA es pensar en ella como categorías anidadas:

```
Inteligencia Artificial
└── Aprendizaje Automático (ML)
    └── Aprendizaje Profundo (DL)
```

### Aprendizaje Automático

**El Aprendizaje Automático** es el subconjunto de la IA donde los ordenadores aprenden patrones a partir de datos en lugar de ser programados explícitamente. En lugar de escribir reglas como `"si temperatura > 100 °C, entonces alarma"`, se alimenta al sistema con datos históricos (temperaturas, resultados) y se le deja descubrir las reglas por sí mismo.

### Aprendizaje Profundo

**El Aprendizaje Profundo** es un subconjunto del aprendizaje automático basado en redes neuronales artificiales con muchas capas (redes "profundas"). El aprendizaje profundo destaca en aprender a partir de datos sin procesar y no estructurados (imágenes, audio, texto) sin requerir una ingeniería manual de características.

**Diferencia clave:** el ML tradicional suele necesitar características elaboradas a mano (por ejemplo, "calcular la frecuencia media de vibración"). El aprendizaje profundo puede aprender características útiles directamente a partir de datos sin procesar de sensores.

---

## 1.3 Tipos de Aprendizaje Automático

Tres paradigmas de aprendizaje principales dominan el campo:

### Aprendizaje Supervisado

El modelo aprende a partir de datos **etiquetados**: cada ejemplo de entrenamiento incluye tanto la entrada como la salida correcta.

| Ejemplos de Entradas | Salida Correcta (Etiqueta) |
|----------------------|-----------------------------|
| Lecturas de sensores de vibración | "Normal" / "Defectuoso" |
| Registros de mantenimiento anteriores | Días hasta la próxima falla |
| Imágenes de equipos | Tipo de defecto |

**Tareas comunes:**
- **Clasificación** — predecir una categoría (por ejemplo, tipo de falla)
- **Regresión** — predecir un valor continuo (por ejemplo, vida útil restante en horas)

> **Conexión con el mantenimiento:** el aprendizaje supervisado es la herramienta fundamental del mantenimiento predictivo. Necesitas datos históricos que incluyan tanto las lecturas de sensores como los eventos de falla conocidos.

### Aprendizaje No Supervisado

El modelo recibe datos **sin etiquetar** y debe encontrar estructura por sí mismo.

**Tareas comunes:**
- **Agrupación (Clustering)** — agrupar puntos de datos similares (por ejemplo, segmentar máquinas por patrón de operación)
- **Reducción de dimensionalidad** — comprimir datos mientras se preserva la información importante
- **Detección de anomalías** — señalar puntos de datos que no encajan en ningún patrón aprendido

> **Conexión con el mantenimiento:** el aprendizaje no supervisado es valioso cuando se dispone de datos de sensores pero no de un historial de fallas etiquetado. Aún se puede detectar que "algo inusual está ocurriendo" incluso sin saber exactamente qué modos de falla existen.

### Aprendizaje por Refuerzo

Un **agente** aprende a tomar decisiones interactuando con un entorno. Recibe recompensas por las acciones buenas y penalizaciones por las malas, y aprende una política que maximiza la recompensa a largo plazo.

| Componente | Descripción |
|------------|-------------|
| Agente | El tomador de decisiones (por ejemplo, un programador de mantenimiento) |
| Entorno | El mundo en el que actúa el agente (por ejemplo, una planta de fabricación) |
| Recompensa | Señal de retroalimentación (por ejemplo, +1 por completar el mantenimiento a tiempo, -1 por tiempo de inactividad inesperado) |

> **Conexión con el mantenimiento:** el aprendizaje por refuerzo se utiliza para optimizar horarios de mantenimiento, asignar equipos de reparación y gestionar el inventario de piezas de repuesto.

---

## 1.4 Redes Neuronales: una Introducción Suave

Las redes neuronales son los bloques de construcción del aprendizaje profundo. Están inspiradas (de forma aproximada) en el funcionamiento de las neuronas biológicas.

### Cómo Funciona una Red Neuronal Sencilla

1. **Capa de entrada** — recibe los datos (por ejemplo, lecturas de sensores)
2. **Capa(s) oculta(s)** — cada neurona calcula una suma ponderada de sus entradas, aplica una función de activación no lineal y transmite el resultado hacia adelante
3. **Capa de salida** — produce la predicción (por ejemplo, probabilidad de falla)

```
Entrada → [Capa Oculta 1] → [Capa Oculta 2] → Salida
(sensor)    (aprende patrones)  (aprende patrones    (probabilidad
 lecturas)             de nivel superior)   de falla)
```

El **entrenamiento** ajusta los pesos mediante un algoritmo de optimización (generalmente descenso de gradiente) para que las predicciones de la red coincidan con las etiquetas conocidas.

### Arquitecturas Especializadas

| Arquitectura | Ideal Para | Uso en Mantenimiento |
|-------------|------------|----------------------|
| Red Neuronal Feedforward | Datos tabulares | Predecir fallas a partir de resúmenes de sensores |
| Red Neuronal Convolucional (CNN) | Imágenes | Inspeccionar componentes mediante cámaras |
| Red Neuronal Recurrente (RNN) / LSTM | Secuencias a lo largo del tiempo | Modelar datos de sensores en series temporales |
| Transformer | Secuencias, especialmente las largas | Analizar registros de mantenimiento, combinar múltiples flujos de datos |

---

## 1.5 Procesamiento del Lenguaje Natural (NLP)

**El NLP** permite a los ordenadores comprender, interpretar y generar lenguaje humano.

### Por Qué el NLP es Importante para el Mantenimiento

Una gran parte del conocimiento sobre mantenimiento existe en formato **texto**:

- Registros de mantenimiento y órdenes de trabajo
- Informes de fallas redactados por técnicos
- Manuales de equipo y normas
- Hilos de correo electrónico e informes de incidentes

Las técnicas de NLP pueden:

- **Clasificar** informes por tipo de falla o urgencia
- **Extraer** entidades (nombres de componentes, códigos de error) de texto libre
- **Resumir** historiales largos de mantenimiento
- **Buscar** en documentos técnicos de forma semántica (no solo por coincidencia de palabras clave)

Los modernos modelos de lenguaje de gran escala (LLMs) como Claude, GPT y alternativas de código abierto han hecho que las capacidades de NLP sean accesibles sin necesidad de entrenar modelos desde cero: se puede usar **prompting** (envío de indicaciones) o **fine-tuning** (ajuste fino) para adaptarlos al dominio del mantenimiento.

---

## 1.6 Visión por Computador

**La Visión por Computador** permite a los ordenadores interpretar información visual (imágenes y vídeo).

### Aplicaciones en Mantenimiento

- **Inspección visual** — detectar grietas, corrosión o fugas a partir de imágenes de cámara
- **Análisis de imagen térmica** — identificar componentes sobrecalentados
- **Vigilancia de la seguridad de trabajadores** — detectar EPI faltantes o situaciones peligrosas
- **Lectura de medidores y diales** — extraer automáticamente valores de paneles de instrumentos

Las Redes Neuronales Convolucionales (CNN) son la arquitectura estándar para tareas de visión por computador. Los modelos preentrenados (entrenados en grandes conjuntos de datos de imágenes de propósito general) a menudo pueden ajustarse fino (fine-tuning) sobre un pequeño conjunto de datos específico del mantenimiento.

---

## 1.7 Consideraciones Éticas y Prácticas

La IA en el mantenimiento no es solo un desafío técnico. Varios asuntos éticos y prácticos merecen atención:

### Sesgo y Equidad

Los modelos entrenados con datos de una planta o región pueden no generalizar a otras. Un modelo que aprende patrones de mantenimiento en un clima cálido puede fallar en uno frío. Cuestiona siempre: *¿cuyos datos se utilizaron y cuyas situaciones están subrepresentadas?*

### Seguridad y Responsabilidad

Cuando un modelo de IA recomienda (o no recomienda) mantenimiento, ¿quién es responsable si la recomendación es incorrecta? En dominios críticos para la seguridad (aviación, nuclear, médico), las recomendaciones de IA típicamente complementan —nunca reemplazan— el juicio humano.

### Privacidad de Datos

Los sistemas de mantenimiento recopilan cada vez más datos de dispositivos conectados que también pueden capturar información sobre trabajadores (ubicación, comportamiento). Se aplican normativas de privacidad (por ejemplo, GDPR).

### Transparencia

Las partes interesadas (técnicos, directivos, reguladores) necesitan comprender por qué un sistema de IA hace ciertas recomendaciones. Un modelo que dice "realizar mantenimiento ahora" sin explicación se encontrará con resistencia por parte de técnicos experimentados.

> **Pregunta para debatir:** En tu propio ámbito de trabajo o investigación, ¿qué te haría confiar o desconfiar de una recomendación de IA sobre mantenimiento? ¿Qué información te gustaría ver?

---

## Resumen del Capítulo

| Concepto | Idea Clave |
|----------|------------|
| IA | Término paraguas para sistemas que realizan tareas inteligentes |
| Aprendizaje Automático | Aprende patrones a partir de datos en lugar de reglas codificadas a mano |
| Aprendizaje Profundo | Redes neuronales con muchas capas; destaca con datos sin procesar |
| Aprendizaje Supervisado | Necesita datos etiquetados; se usa para clasificación y regresión |
| Aprendizaje No Supervisado | Encuentra patrones sin etiquetas; útil para detección de anomalías |
| Aprendizaje por Refuerzo | Aprende decisiones mediante señales de recompensa |
| NLP | Trabajo con datos de texto (registros, informes, manuales) |
| Visión por Computador | Trabajo con datos de imagen/vídeo (inspecciones, imagen térmica) |
| Ética | El sesgo, la seguridad, la privacidad y la transparencia importan en la práctica |

**A continuación:** el Capítulo 2 explora cómo estos conceptos de IA se combinan en el mantenimiento predictivo.