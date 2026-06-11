<div class="slide title">

# IA y Mantenimiento

### Curso de Nivel de Maestría

Una introducción sobre cómo la inteligencia artificial está transformando la ingeniería de mantenimiento: desde predecir fallos de equipos antes de que ocurran hasta optimizar horarios de mantenimiento con machine learning.

</div>

<div class="slide" data-section="intro">
<div class="content"><span class="section-marker">Introduccion</span>

## Objetivos del Curso

Al finalizar este curso podrá:

1. Explicar las principales familias de IA/ML (aprendizaje supervisado, no supervisado, por refuerzo, aprendizaje profundo)
2. Describir el mantenimiento predictivo y cómo se diferencia de las estrategias tradicionales
3. Identificar al menos cuatro aplicaciones concretas de IA en operaciones de mantenimiento
4. Discutir tendencias emergentes: XAI, edge AI, aprendizaje por transferencia, IA generativa
5. Conectar estas ideas con su propia investigación o intereses profesionales

</div>
</div>

<div class="slide" data-section="intro">
<div class="content"><span class="section-marker">Introduccion</span>

## Puntos Clave

- **La IA es un conjunto de herramientas, no magia** — todo método parte de un problema claro y buenos datos
- **El mantenimiento predictivo se sitúa en un espectro** — reactivo → preventivo → predictivo
- **Los sensores y el IoT son la base** — sin datos de condición, la IA no tiene nada de lo cual aprender
- **La explicabilidad importa** — los modelos de caja negra no son suficientes para decisiones críticas
- **El campo avanza con rapidez** — gemelos digitales, edge AI, IA generativa tienen solo 2-5 años en la industria

</div>
</div>

<div class="slide" data-section="ch1">
<div class="content"><span class="section-marker">Capitulo 1 - Fundamentos de IA</span>

## ¿Qué es la IA?

**Inteligencia Artificial** — término paraguas para técnicas que permiten a los ordenadores realizar tareas que requieren inteligencia humana:

- Reconocer patrones en datos (imágenes, texto, señales de sensores)
- Tomar predicciones bajo incertidumbre
- Comprender y generar lenguaje natural
- Planificar y optimizar acciones

</div>
</div>

<div class="slide" data-section="ch1">
<div class="content"><span class="section-marker">Capitulo 1 - Fundamentos de IA</span>

## Cronología de la IA

| Era | Hito |
|-----|------|
| Años 50 | Prueba de Turing; se acuña el término "IA" |
| Años 70-80 | Sistemas expertos (basados en reglas) |
| Años 90-2000 | Aprendizaje automático estadístico |
| Años 2010 | Revolución del aprendizaje profundo |
| Años 2020 | Modelos de lenguaje de gran escala, IA generativa, IA a gran escala |

**Tres impulsores:** Más datos + Más potencia de cálculo + Algoritmos mejores

</div>
</div>

<div class="slide" data-section="ch1">
<div class="content"><span class="section-marker">Capitulo 1 - Fundamentos de IA</span>

## IA / ML / DL — Categorías Anidadas

```
Inteligencia Artificial
└── Aprendizaje Automático (ML)
    └── Aprendizaje Profundo (DL)
```

| Nivel | Definición | Diferencia Clave |
|-------|-----------|-----------------|
| **IA** | Sistemas que realizan tareas inteligentes | Término paraguas |
| **ML** | Aprende patrones a partir de datos en lugar de reglas codificadas | Basado en datos vs basado en reglas |
| **DL** | Redes neuronales con muchas capas | Aprende características directamente desde datos sin procesar |

> El ML tradicional necesita características elaboradas a mano. El aprendizaje profundo las aprende directamente desde datos crudos de sensores.

</div>
</div>

<div class="slide" data-section="ch1">
<div class="content"><span class="section-marker">Capitulo 1 - Fundamentos de IA</span>

## Tipos de Aprendizaje Automático

### Aprendizaje Supervisado
- **Datos etiquetados** — entrada + salida correcta
- Tareas: **Clasificación** (tipo de fallo), **Regresión** (RUL en horas)

### Aprendizaje No Supervisado
- **Datos sin etiquetar** — el modelo encuentra estructura por sí mismo
- Tareas: Agrupación (clustering), detección de anomalías

### Aprendizaje por Refuerzo
- **El agente aprende por prueba y error** con recompensas/penalizaciones
- Uso: Optimizar horarios, asignar equipos

</div>
</div>

<div class="slide" data-section="ch1">
<div class="content"><span class="section-marker">Capitulo 1 - Fundamentos de IA</span>

## Redes Neuronales

```
Entrada → [Capa Oculta 1] → [Capa Oculta 2] → Salida
(sensor)    (patrones de       (nivel superior)     (probabilidad
 lecturas)     bajo nivel)                      de falla)
```

1. **Capa de entrada** recibe los datos
2. **Capa(s) oculta(s)** calculan sumas ponderadas + activaciones no lineales
3. **Capa de salida** produce la predicción
4. **Entrenamiento** ajusta los pesos mediante descenso de gradiente

</div>
</div>

<div class="slide" data-section="ch1">
<div class="content"><span class="section-marker">Capitulo 1 - Fundamentos de IA</span>

## Arquitecturas Especializadas

| Arquitectura | Ideal Para | Uso en Mantenimiento |
|-------------|-----------|---------------------|
| Red Feedforward | Datos tabulares | Predicción de fallas desde resúmenes de sensores |
| CNN | Imágenes | Inspección visual de componentes |
| RNN / LSTM | Secuencias temporales | Datos de sensores en series de tiempo |
| Transformer | Secuencias largas | Registros de mantenimiento, datos multi-flujo |

</div>
</div>

<div class="slide" data-section="ch1">
<div class="content"><span class="section-marker">Capitulo 1 - Fundamentos de IA</span>

## NLP y Visión por Computador

### Procesamiento del Lenguaje Natural (NLP)
Mucho conocimiento de mantenimiento existe en **texto**: registros, informes de fallas, manuales, informes de incidentes.

El NLP puede: clasificar informes, extraer entidades, resumir historiales, buscar semánticamente.

### Visión por Computador
Permite a los ordenadores interpretar imágenes y vídeo:
- Inspección visual (grietas, corrosión, fugas)
- Análisis de imagen térmica (componentes sobrecalentados)
- Vigilancia de seguridad de trabajadores (EPI faltantes)
- Lectura automática de medidores y diales

</div>
</div>

<div class="slide" data-section="ch1">
<div class="content"><span class="section-marker">Capitulo 1 - Fundamentos de IA</span>

## Consideraciones Éticas

| Tema | Por Qué Importa |
|------|----------------|
| **Sesgo** | Los modelos de una planta/región pueden no generalizar |
| **Seguridad y Responsabilidad** | ¿Quién es responsable si la recomendación de la IA es incorrecta? |
| **Privacidad de Datos** | Los dispositivos conectados pueden capturar datos de trabajadores (GDPR) |
| **Transparencia** | Los técnicos resisten recomendaciones sin explicar |

> Las recomendaciones de IA **complementan** — nunca reemplazan — el juicio humano en dominios críticos para la seguridad.

</div>
</div>

<div class="slide" data-section="ch2">
<div class="content"><span class="section-marker">Capitulo 2 - Mantenimiento Predictivo</span>

## El Espectro de Mantenimiento

| Estrategia | ¿Cuándo se Actúa? | Ventajas | Desventajas |
|------------|-------------------|----------|-------------|
| **Reactivo** | Después de la avería | Sin coste previo | Paros no planificados, daño secundario |
| **Preventivo basado en tiempo** | Horario fijo (p. ej., cada 500h) | Sencillo de planificar | Sobre-mantenimiento, omite fallas |
| **Basado en condición** | Cuando condiciones superan umbral | Solo cuando es necesario | Requiere sensores + umbrales |
| **Predictivo** | Cuando el modelo predice falla | Optimiza momento, reduce paros | Necesita infraestructura de datos + modelado |

> El mantenimiento predictivo **no** sustituye a los demás — las organizaciones usan una combinación según la criticidad.

</div>
</div>

<div class="slide" data-section="ch2">
<div class="content"><span class="section-marker">Capitulo 2 - Mantenimiento Predictivo</span>

## Cómo va Más Allá el Mantenimiento Predictivo

### Basado en Tiempo
Reemplazar filtros de aceite cada 200 horas de vuelo.
**Problema:** Algunos fallan antes, otros sobreviven mucho más allá.

### Basado en Condición
Monitorizar vibración; alertar cuando > 4.5 mm/s RMS.
**Limitación:** Los umbrales estáticos pierden tendencias de degradación lenta.

### El Mantenimiento Predictivo Usa Modelos Para:
1. Detectar tendencias tempranas de degradación (antes de los umbrales)
2. Predecir **cuándo** es probable la falla
3. Recomendar la ventana de mantenimiento **óptima**

> Cambia de *«¿Está averiado?»* a *«¿Cuándo se va a averiar y qué debemos hacer?»*

</div>
</div>

<div class="slide" data-section="ch2">
<div class="content"><span class="section-marker">Capitulo 2 - Mantenimiento Predictivo</span>

## Sensores y Datos del IoT

| Sensor | Mide | Aplicación |
|--------|------|-----------|
| Acelerómetros de vibración | Frecuencia y amplitud | Defectos en rodamientos, desalineación |
| Termopares / RTDs | Temperatura | Motores sobrecalentados |
| Transductores de presión | Presión de fluidos/gases | Degradación de bombas |
| Sensores de corriente/potencia | Consumo eléctrico | Carga del motor, pérdida de eficiencia |
| Sensores de emisión acústica | Ondas sonoras de alta frecuencia | Propagación de grietas, fugas |
| Sensores de análisis de aceite | Partículas, viscosidad | Salud de cajas de cambios |
| Cámaras | Condición visual | Defectos superficiales, corrosión |

### Características de los Datos
- Alta frecuencia, multi-canal, serie temporal, ruidosos, **desbalanceados** (datos de falla escasos)

</div>
</div>

<div class="slide" data-section="ch2">
<div class="content"><span class="section-marker">Capitulo 2 - Mantenimiento Predictivo</span>

## Ingeniería de Características

Transformar datos crudos de sensores en entradas significativas para el modelo:

### Dominio del Tiempo
- Media, desviación estándar, RMS, factor de cresta, asimetría, curtosis

### Dominio de la Frecuencia (Transformada de Fourier)
- Picos de frecuencia dominante, análisis de bandas laterales, curtosis espectral

### Estadísticas y Tendencia
- Promedios móviles, tasa de cambio, correlaciones entre sensores

> El aprendizaje profundo puede aprender características automáticamente, pero las características elaboradas a mano suelen mejorar el rendimiento y la interpretabilidad.

</div>
</div>

<div class="slide" data-section="ch2">
<div class="content"><span class="section-marker">Capitulo 2 - Mantenimiento Predictivo</span>

## Vida Útil Restante (RUL)

El tiempo de operación estimado antes de que un componente alcance la falla.

```
Tiempo → |---- normal ----|-- degradación --|-- RUL --| X (falla)
              (pasado)        (actual)    (futuro)
```

**Se expresa como:** Estimación puntual (200h), distribución (200 ± 50h), o curva de supervivencia

### Por Qué Importa el RUL
- Mantenimiento justo a tiempo
- Planificación de repuestos
- Programación de producción
- Gestión de riesgos

</div>
</div>

<div class="slide" data-section="ch2">
<div class="content"><span class="section-marker">Capitulo 2 - Mantenimiento Predictivo</span>

## Enfoques de Modelado de RUL

| Enfoque | Ventajas | Desventajas |
|---------|----------|-------------|
| Física de la Falla | Interpretable, funciona con datos limitados | Necesita conocimiento del dominio |
| Basado en Datos (ML/DL) | Captura patrones complejos | Necesita grandes conjuntos de datos |
| Híbrido | Lo mejor de ambos | El más complejo de desarrollar |

</div>
</div>

<div class="slide" data-section="ch2">
<div class="content"><span class="section-marker">Capitulo 2 - Mantenimiento Predictivo</span>

## Estudios de Caso

### Monitorización de Rodamientos en Aerogeneradores
- Sensores de vibración → características de frecuencia → modelo ML → índice de salud + RUL
- **Resultado:** 20-30 % de reducción en paros no planificados

### Monitorización de Ruedas de Ferrocarril
- Sensores en la vía miden perfil de rueda, temperatura del rodamiento, fuerzas de impacto
- **Resultado:** El reemplazo basado en condición reduce costes y mejora seguridad

### Mantenimiento Predictivo de Ascensores
- Sensores IoT en motor, ciclos de puerta, vibración, temperatura
- Las predicciones se envían a tabletas de técnicos para inspecciones dirigidas

</div>
</div>

<div class="slide" data-section="ch3">
<div class="content"><span class="section-marker">Capitulo 3 - IA en Operaciones</span>

## Diagnóstico de Fallas

Identifica **qué** está mal (vs. predicción que responde **cuándo**).

### Flujo de Diagnóstico
1. **Detección** — ¿existe una falla? (sí/no)
2. **Aislamiento** — ¿qué tipo de falla / ubicación?
3. **Cuantificación** — ¿qué tan grave?

### Métodos de IA

| Modelo | Cuándo Usarlo |
|--------|--------------|
| Random Forest | Opción predeterminada para datos tabulares de sensores |
| SVM | Conjuntos de datos moderados |
| Redes Neuronales | Grandes conjuntos de datos o señales crudas |
| Árboles de Decisión | Cuando la interpretabilidad es clave |

### Desafíos
- Múltiples fallas simultáneas, condiciones variables, nuevos tipos de falla, calidad de etiquetas

</div>
</div>

<div class="slide" data-section="ch3">
<div class="content"><span class="section-marker">Capitulo 3 - IA en Operaciones</span>

## Detección de Anomalías

Marca **cualquier** comportamiento inusual — incluyendo modos de falla no vistos.

| Método | Cómo | Mejor Para |
|--------|------|-----------|
| Gráficos de control estadístico | Valores fuera de ±3σ | Monitoreo de un solo sensor |
| Autoencoders | Alto error de reconstrucción = anomalía | Múltiples sensores, patrones complejos |
| One-Class SVM | Límite alrededor de datos normales | Conjuntos de datos moderados |
| Isolation Forest | Las anomalías se aíslan más fácil | Datos de alta dimensión |
| Autoencoders recurrentes | Error de reconstrucción temporal | Datos de serie temporal |

> El umbral de anomalía requiere ajuste con expertos del dominio — demasiado bajo = alarmas falsas, demasiado alto = fallas no detectadas.

</div>
</div>

<div class="slide" data-section="ch3">
<div class="content"><span class="section-marker">Capitulo 3 - IA en Operaciones</span>

## Análisis de Causa Raíz

La IA complementa los métodos tradicionales (5 Por Qués, Diagramas de Ishikawa) mediante:
- Encontrar variables que preceden consistentemente a las fallas
- Construir grafos causales a partir de datos de sensores
- Explorar informes históricos para patrones causa-efecto

**Ejemplo:** Falla de bomba → degradación del sello → sobrecalentamiento del motor → **causa raíz: flujo reducido de agua de enfriamiento**

</div>
</div>

<div class="slide" data-section="ch3">
<div class="content"><span class="section-marker">Capitulo 3 - IA en Operaciones</span>

## Optimización de la Programación de Mantenimiento

Un problema complejo con restricciones: disponibilidad del activo, equipos, repuestos, habilidades, clima, costes.

| Enfoque | Descripción |
|---------|-------------|
| Optimización matemática (MIP) | Horarios óptimos con resolvedores |
| Heurísticas (algoritmos genéticos) | Soluciones buenas y rápidas |
| Aprendizaje por refuerzo | Se adapta a condiciones cambiantes |

> Los mejores sistemas son **con el humano en el ciclo**: la IA propone, los humanos disponen.

</div>
</div>

<div class="slide" data-section="ch3">
<div class="content"><span class="section-marker">Capitulo 3 - IA en Operaciones</span>

## Gemelos Digitales

Una **réplica virtual y dinámica** de un activo físico, actualizada continuamente con datos en tiempo real.

```
Activo Físico ←── datos de sensores ──→ Gemelo Digital
                                        ├── Motor de simulación
                                        ├── Modelos de IA/ML
                                        └── Interfaz de visualización
```

| Nivel | Capacidad |
|-------|-----------|
| 1. Modelo estático | CAD 3D; sin datos en vivo |
| 2. Gemelo descriptivo | Muestra el estado actual |
| 3. Gemelo diagnóstico | Explica por qué |
| 4. Gemelo predictivo | Predice lo que va a suceder |
| 5. Gemelo prescriptivo | Recomienda acciones |

> La mayoría de gemelos industriales actuales están en niveles 2-3. Los niveles 4-5 requieren integración madura de IA.

</div>
</div>

<div class="slide" data-section="ch4">
<div class="content"><span class="section-marker">Capitulo 4 - Tendencias Emergentes</span>

## Tendencia Emergente: IA Explicable (XAI)

En el mantenimiento, la explicabilidad es una **necesidad práctica**, no opcional.

| Técnica | Qué Hace |
|---------|---------|
| **SHAP** | Muestra qué características impulsaron cada predicción |
| **LIME** | Aproxima el modelo localmente con reglas simples |
| **Grafos de dependencia parcial** | Muestra el impacto de características en el conjunto de datos |
| **Visualización de atención** | Resalta en qué partes de la entrada se enfocó el modelo |

### La Compensación
Modelos complejos = más precisos pero más difíciles de explicar. Usar métodos XAI para explicar modelos complejos en lugar de volver a modelos más simples.

</div>
</div>

<div class="slide" data-section="ch4">
<div class="content"><span class="section-marker">Capitulo 4 - Tendencias Emergentes</span>

## Tendencia Emergente: Aprendizaje por Transferencia

Resuelve el problema de **escasez de datos** en la IA industrial.

```
Dominio de Origen         Transferencia          Dominio de Destino
(abundantes datos)  ────────────→  (datos limitados)
p. ej., 100 motores           afinar            p. ej., 3 motores nuevos
```

### Escenarios
- **Mismo equipo, sitios diferentes** — entrenar en Fábrica A, afinar en Fábrica B
- **Equipo similar, tarea diferente** — modelo de fallas de rodamientos adaptado para cajas de cambios
- **Simulación a realidad** — preentrenar con datos sintéticos, afinar con datos reales

### Beneficios
- Menos datos de falla etiquetados necesarios
- Desplegar IA en nuevos activos sin esperar años

</div>
</div>

<div class="slide" data-section="ch4">
<div class="content"><span class="section-marker">Capitulo 4 - Tendencias Emergentes</span>

## Tendencia Emergente: Edge AI

Ejecutar modelos de IA **en los dispositivos** en lugar de enviar todos los datos a la nube.

| Aspecto | Nube | Borde | Híbrido |
|---------|------|-------|---------|
| Latencia | Mayor | Milisegundos | Baja para alertas críticas |
| Ancho de banda | Alto | Mínimo | Optimizado |
| Privacidad | Datos salen del sitio | Datos en el sitio | Selectiva |
| Confiabilidad | Dependiente de red | Funciona sin conexión | Lo mejor de ambos |

### Optimización de Modelos para el Borde
- **Cuantización** — flotante de 32 bits → entero de 8 bits
- **Podado** — eliminar pesos poco importantes
- **Destilación de conocimiento** — pequeño estudiante imita a profesor grande

</div>
</div>

<div class="slide" data-section="ch4">
<div class="content"><span class="section-marker">Capitulo 4 - Tendencias Emergentes</span>

## Tendencia Emergente: IA Generativa

Modelos de lenguaje grandes para documentación de mantenimiento:

| Aplicación | Descripción |
|------------|-------------|
| Generación de órdenes de trabajo | Convertir alertas en órdenes estructuradas |
| Resumen de informes | Semanas de datos → informe legible para dirección |
| Consultas a base de conocimiento | Lenguaje natural: «¿Qué se hizo en la bomba P-101?» |
| Generación de procedimientos | Redactar procedimientos desde manuales + historial |

### Riesgo Clave: Alucinación
**Mitigación:** Usar **RAG** (Generación Aumentada con Recuperación) — primero recuperar documentos reales, luego sintetizar. Siempre requerir revisión humana.

</div>
</div>

<div class="slide" data-section="ch4">
<div class="content"><span class="section-marker">Capitulo 4 - Tendencias Emergentes</span>

## Tendencia Emergente: Robots Autónomos

| Tipo de Robot | Entorno | Tarea |
|---------------|---------|-------|
| Robots trepadores | Tuberías, tanques | Inspección interna |
| Drones (UAV) | Exterior, azoteas | Inspección visual y térmica |
| Robots sobre riel | Túneles, espacios reducidos | Inspección en espacios confinados |
| Robots con ruedas/orugas | Pisos de fábrica | Patrulla, detección de gases |
| ROV submarinos | Plataformas marinas, cascos | Inspección submarina |

### Capacidades de IA
- Navegación autónoma, detección de defectos a bordo, fusión de sensores, optimización de ruta

> **Futuro:** La convergencia de robots + edge AI + gemelos digitales → sistemas de mantenimiento totalmente autónomos.

</div>
</div>

<div class="slide" data-section="ch5">
<div class="content"><span class="section-marker">Capitulo 5 - Ejercicios</span>

## Resumen de Ejercicios

Cinco ejercicios conceptuales conectan la teoría con la práctica:

| # | Ejercicio | Enfoque |
|---|-----------|---------|
| 1 | Mapee su dominio al espectro de mantenimiento | ¿Dónde puede encajar la IA en sistemas que conoce? |
| 2 | Identifique un método de IA para un problema | Relacionar problemas con enfoques de IA |
| 3 | Diseñe una estrategia de monitoreo con sensores | Infraestructura de datos para mantenimiento predictivo |
| 4 | Escenario de explicabilidad | Generar confianza en las partes interesadas |
| 5 | Conecte con su investigación | Vincular conceptos con su trabajo de Maestría |

</div>
</div>

<div class="slide" data-section="ch5">
<div class="content"><span class="section-marker">Capitulo 5 - Ejercicios</span>

## Lista de Verificación de Autoevaluación

Al finalizar el curso, debería poder:

| Habilidad | Estado |
|-----------|--------|
| Explicar la diferencia entre aprendizaje supervisado, no supervisado y por refuerzo | □ |
| Describir el espectro de mantenimiento y dónde encaja el mantenimiento predictivo | □ |
| Nombrar 3+ tipos de sensores y qué miden | □ |
| Explicar qué es la RUL y por qué es útil | □ |
| Describir cómo la detección de anomalías difiere del diagnóstico de fallas | □ |
| Explicar qué es un gemelo digital | □ |
| Discutir al menos una tendencia emergente | □ |
| Conectar IA y mantenimiento con su propia investigación | □ |

</div>
</div>

<div class="slide" data-section="ch5">
<div class="content"><span class="section-marker">Capitulo 5 - Ejercicios</span>

## Resumen del Curso

### Lo que Cubrimos

| Capítulo | Tema | Mensaje Central |
|----------|------|----------------|
| 1 | Fundamentos de IA | IA/ML/DL son conjuntos de herramientas anidados para aprender de datos |
| 2 | Mantenimiento Predictivo | Los modelos predicen *cuándo* falla el equipo, permitiendo mantenimiento justo a tiempo |
| 3 | IA en Operaciones | Diagnóstico, detección de anomalías, causa raíz, programación, gemelos digitales |
| 4 | Tendencias Emergentes | XAI, aprendizaje por transferencia, edge AI, IA generativa, robots |
| 5 | Ejercicios | Conectar conceptos con su propio dominio |

### La Gran Imagen

La IA transforma el mantenimiento de **reactivo** a **proactivo** — pero el éxito requiere buenos datos, experiencia del dominio, modelos explicables y colaboración humano-IA.

</div>
</div>

<div class="slide end">

# Gracias

## Preguntas y Debate

### Recursos
- Cuaderno de trabajo disponible en inglés (`en/`) y español (`es/`)
- Generar PDFs con `md-to-pdf` (ver `README.md`)

</div>
