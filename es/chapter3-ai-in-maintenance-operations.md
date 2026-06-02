# Capítulo 3 — IA en Operaciones de Mantenimiento

Ahora que comprende los fundamentos de la IA (Capítulo 1) y el mantenimiento predictivo (Capítulo 2), este capítulo explora formas específicas en que se despliega la IA en las operaciones de mantenimiento. Estas aplicaciones van más allá de predecir fallas: ayudan a diagnosticar problemas, encontrar causas raíz, optimizar horarios y crear réplicas virtuales de sistemas físicos.

---

## 3.1 Diagnóstico de Fallas

El **diagnóstico de fallas** es el proceso de identificar *qué* ha salido mal en un sistema. Mientras que la predicción responde a la pregunta *"¿cuándo fallará?"*, el diagnóstico responde a *"¿qué está mal en este momento?"*.

### El Flujo de Diagnóstico

1. **Detección de fallas** — determinar que existe una falla (sí/no)
2. **Aislamiento de fallas** — identificar el tipo o la ubicación específica de la falla
3. **Cuantificación de fallas** — estimar la gravedad

### Métodos de IA para el Diagnóstico de Fallas

#### Modelos de Clasificación

El diagnóstico de fallas se formula naturalmente como un **problema de clasificación**. Dadas las mediciones de los sensores, el modelo asigna el sistema a una categoría de falla:

| Modelo | Cuándo Usarlo |
|-------|-------------|
| Random Forest | Buena opción predeterminada para datos tabulares de sensores; maneja relaciones no lineales |
| Support Vector Machines | Efectivo con conjuntos de datos de tamaño moderado |
| Redes Neuronales | Mejor opción cuando se dispone de conjuntos de datos grandes o datos de señal sin procesar |
| k-Nearest Neighbours | Línea base simple; útil para conjuntos de datos pequeños |

**Ejemplo:** Un espectro de vibración se alimenta en un clasificador entrenado para distinguir entre seis condiciones de rodamientos: normal, falla en la pista interior, falla en la pista exterior, falla en el elemento rodante, falla en la jaula y desalineación.

#### Árboles de Decisión para la Interpretabilidad

Los árboles de decisión producen reglas que los técnicos pueden comprender:

```
SI vibración curtosis > 4.5
  Y temperatura > 75°C
  Y pico_frecuencia ∈ [120, 130] Hz
ENTONCES diagnosticar: "defecto en la pista exterior del rodamiento"
```

Aunque son menos precisos que los métodos de ensemble, los árboles de decisión suelen preferirse en la práctica porque los técnicos pueden validar la lógica.

#### Desafíos en el Diagnóstico de Fallas

- **Múltiples fallas simultáneas** — la mayoría de los modelos se entrenan con escenarios de falla única
- **Condiciones operativas variables** — una firma de falla a plena carga se ve diferente a carga parcial
- **Nuevos tipos de falla** — los modelos no pueden diagnosticar modos de falla en los que no fueron entrenados
- **Calidad de las etiquetas** — las etiquetas de entrenamiento provienen de registros de mantenimiento, que pueden estar incompletos o ser incorrectos

---

## 3.2 Detección de Anomalías

Mientras que el diagnóstico de fallas identifica tipos de falla *conocidos*, la **detección de anomalías** marca *cualquier* comportamiento inusual, incluyendo modos de falla previamente no vistos.

### Por Qué Importa la Detección de Anomalías

En muchos entornos industriales:

- No todos los modos de falla son conocidos ni están catalogados
- Los datos de falla etiquetados son extremadamente escasos
- El nuevo equipo no tiene historial de fallas

La detección de anomalías aborda estas lagunas aprendiendo cómo se ve **"normal"** y generando una alerta cuando las observaciones se desvían significativamente.

### Enfoques para la Detección de Anomalías

| Método | Cómo Funciona | Mejor Para |
|--------|-------------|----------|
| **Gráficos de control estadístico** | Marcan valores fuera de ±3 desviaciones estándar | Monitoreo univariado de un solo sensor |
| **Autoencoders** | Red neuronal entrenada para reconstruir datos normales; alto error de reconstrucción = anomalía | Múltiples sensores, patrones normales complejos |
| **One-Class SVM** | Aprende un límite alrededor de los datos normales | Conjuntos de datos de tamaño moderado |
| **Isolation Forest** | Las anomalías son "más fáciles de aislar" en particiones aleatorias | Datos tabulares de alta dimensión |
| **Autoencoders recurrentes** | Autoencoders que procesan secuencias; detectan anomalías temporales | Datos de sensores en series de tiempo |

### Autoencoders — Una Mirada Más Cercana

Un autoencoder es una red neuronal con dos partes:

1. **Encoder (Codificador)** — comprime la entrada en una representación de menor dimensión
2. **Decoder (Decodificador)** — reconstruye la entrada a partir de la representación comprimida

La red se entrena *solo con datos normales*. Cuando se le presenta datos anómalos (por ejemplo, una falla en desarrollo), no puede reconstruirlos bien y el error de reconstrucción es alto.

```
Entrada normal → Encoder → Comprimido → Decoder → Buena reconstrucción (bajo error)
Entrada anómala → Encoder → Comprimido → Decoder → Mala reconstrucción (alto error)
```

> **Nota práctica:** El umbral para lo que se considera "anómalo" generalmente requiere ajuste con expertos del dominio. Demasiado bajo → demasiadas alarmas falsas. Demasiado alto → fallas tempranas no detectadas.

### De la Anomalía a la Acción

Detectar una anomalía es solo el primer paso. El desafío operativo es:

1. **Alertar** — notificar a la persona correcta en el momento adecuado
2. **Contextualizar** — mostrar tendencias relevantes, mantenimiento reciente y condiciones operativas
3. **Priorizar** — clasificar las anomalías por gravedad y criticidad del activo
4. **Actuar** — iniciar inspección, programar mantenimiento o continuar el monitoreo

Los sistemas de IA que solo alertan sin contexto sufren de **fatiga de alertas**: los operadores los ignoran después de demasiadas alarmas falsas.

---

## 3.3 Análisis de Causa Raíz

Cuando ocurre una falla o anomalía, los equipos de mantenimiento necesitan determinar la **causa raíz**: la razón subyacente, no solo el síntoma.

### Análisis Tradicional de Causa Raíz

Técnicas como los **5 Por Qués** y los **Diagramas de Ishikawa (Espina de Pescado)** son métodos estructurados para rastrear efectos hasta sus causas. Dependen de la experiencia humana y la investigación.

### Cómo Ayuda la IA

La IA puede complementar el análisis de causa raíz mediante:

#### Minería de Correlación y Causalidad

- Analizar datos históricos para encontrar qué variables preceden consistentemente a las fallas
- Identificar relaciones temporales (por ejemplo, "los picos de temperatura ocurren 48 horas antes de cada falla de rodamiento")

#### Métodos Basados en Grafos

- Construir grafos causales a partir de datos de sensores y registros de mantenimiento
- Propagar fallas a través del grafo para identificar los nodos raíz

**Ejemplo:** Se registra una falla de bomba. El grafo causal muestra:
```
Flujo de agua de enfriamiento reducido → Temperatura del motor aumentada → Degradación del sello → Falla de la bomba
```
La causa raíz es el flujo reducido de agua de enfriamiento, no el sello en sí.

#### Análisis de Lenguaje Natural de Informes

- Explorar informes históricos de mantenimiento para encontrar patrones recurrentes de causa-efecto
- Agrupar fallas similares entre activos para identificar problemas sistémicos

### Limitaciones

El análisis de causa raíz basado en IA sigue siendo un área emergente. Los desafíos clave son:

- **Correlación ≠ causación** — las asociaciones estadísticas no demuestran relaciones causales
- **Interacciones complejas** — los sistemas reales tienen bucles de retroalimentación y dependencias no lineales
- **Lagunas de datos** — los datos de sensores faltantes o los registros de mantenimiento incompletos rompen las cadenas de razonamiento

La IA debe **apoyar** a los investigadores humanos, no reemplazarlos.

---

## 3.4 Optimización de la Programación de Mantenimiento

Saber *qué* necesita mantenimiento y *cuándo* podría fallar no es suficiente: las organizaciones deben decidir **qué tareas realizar, en qué orden y con qué recursos**.

### El Problema de Programación

La programación de mantenimiento es un problema de optimización complejo con múltiples restricciones:

| Restricción | Ejemplo |
|------------|---------|
| Disponibilidad del activo | Algunos equipos no pueden apagarse durante la producción |
| Disponibilidad del equipo | Número limitado de técnicos calificados |
| Repuestos | Las piezas pueden no estar en stock; los tiempos de entrega varían |
| Habilidades | Ciertas tareas requieren personal certificado |
| Ventanas | Las inspecciones regulatorias tienen plazos fijos |
| Clima | El trabajo al aire libre depende de las condiciones |
| Costos | Minimizar el costo total (mano de obra + piezas + tiempo de inactividad) |

### Enfoques de IA para la Programación

#### Optimización Matemática

- Formular como un problema de programación entera mixta (MIP)
- Usar resolvedores (Gurobi, CPLEX, alternativas de código abierto) para encontrar horarios óptimos
- Mejor opción cuando el problema puede modelarse claramente con restricciones y objetivos

#### Métodos Heurísticos y Metaheurísticos

- Algoritmos genéticos, recocido simulado, búsqueda tabú
- Útiles para problemas grandes y complejos donde la optimización exacta es intratable
- Soluciones buenas y rápidas, pero sin garantía de optimalidad

#### Aprendizaje por Refuerzo

- Aprender políticas de programación simulando muchos escenarios de mantenimiento
- El agente recibe recompensas por cumplir plazos y penalizaciones por conflictos o costos
- Se adapta a condiciones cambiantes mejor que la optimización estática

#### Paneles Visuales de Programación

Muchas organizaciones combinan predicciones de IA con herramientas visuales de programación:

1. Los modelos predictivos clasifican los activos por riesgo de falla
2. Las restricciones (equipo, piezas, ventanas) se ingresan en el sistema
3. El sistema propone un horario
4. Los planificadores humanos revisan, ajustan y confirman

> **Idea clave:** Los mejores sistemas de programación son **con el humano en el ciclo**. La IA propone, los humanos disponen. Los técnicos suelen tener conocimiento contextual (una pieza que está "en stock" pero que se sabe que está defectuosa, un miembro del equipo que es habilidoso pero sobrecargado) que el modelo no captura.

---

## 3.5 Gemelos Digitales

Un **gemelo digital** es una representación virtual y dinámica de un activo, proceso o sistema físico. Se actualiza continuamente con datos en tiempo real de su contraparte física.

### Componentes del Gemelo Digital

```
Activo Físico ←── datos de sensores ──→ Gemelo Digital
                                            │
                                            ├── Motor de simulación
                                            ├── Modelos de IA/ML
                                            ├── Almacenamiento de datos históricos
                                            └── Interfaz de visualización
```

### Cómo los Gemelos Digitales Apoyan el Mantenimiento

| Capacidad | Descripción |
|------------|-------------|
| **Monitoreo de salud en tiempo real** | El gemelo refleja la condición actual del activo; se destacan las desviaciones del comportamiento esperado |
| **Simulación de escenarios hipotéticos** | Probar estrategias de mantenimiento en el gemelo virtual antes de aplicarlas al activo físico |
| **Modelado predictivo** | Ejecutar modelos de degradación hacia adelante en el tiempo para prever estados futuros |
| **Capacitación** | Usar el gemelo para capacitar técnicos de mantenimiento en equipo virtual |
| **Preservación del conocimiento** | Encapsular el conocimiento experto en los modelos y reglas del gemelo |

### Niveles de Madurez de los Gemelos Digitales

No todos los gemelos digitales son igualmente sofisticados:

| Nivel | Descripción |
|-------|-------------|
| 1. Modelo estático | Modelo CAD 3D o esquema; sin datos en vivo |
| 2. Gemelo descriptivo | Muestra el estado actual (lo que está sucediendo ahora) |
| 3. Gemelo diagnóstico | Explica por qué está sucediendo algo |
| 4. Gemelo predictivo | Predice lo que va a suceder |
| 5. Gemelo prescriptivo | Recomienda acciones a tomar |

La mayoría de los gemelos digitales industriales actuales se encuentran en los niveles 2-3. Los niveles 4-5 son el objetivo y requieren una integración madura de IA.

### Ejemplo: Gemelo Digital de una Turbina

Un gemelo digital de turbina de gas podría:

- Recibir datos en tiempo real de más de 200 sensores (temperatura, presión, vibración, composición de gases)
- Comparar el rendimiento real contra un modelo de rendimiento basado en física
- Detectar una degradación de eficiencia del 2 % — por debajo de cualquier umbral de alarma, pero estadísticamente significativa
- Simular el impacto de continuar la operación versus limpiar las álabes ahora versus programar la limpieza en 2 semanas
- Recomendar el tiempo óptimo de limpieza considerando costos de combustible, horario de producción y disponibilidad del equipo

> **Pregunta para debate:** ¿Podría construir un gemelo digital de un sistema con el que trabaja? ¿Qué datos necesitaría? ¿Cuál sería la parte más difícil: los datos, el modelo de física o la integración?

---

## Resumen del Capítulo

| Aplicación | Qué Hace | Métodos Clave de IA |
|-------------|-------------|----------------|
| Diagnóstico de fallas | Identifica tipos de falla conocidos | Modelos de clasificación, árboles de decisión |
| Detección de anomalías | Marca comportamiento inusual | Autoencoders, isolation forests, métodos estadísticos |
| Análisis de causa raíz | Rastrea efectos hasta causas subyacentes | Grafos causales, minería de correlación, NLP en informes |
| Optimización de programación | Planifica tareas de mantenimiento | Optimización matemática, aprendizaje por refuerzo, heurísticas |
| Gemelos digitales | Réplicas virtuales de activos físicos | Simulación, modelado en tiempo real, IA predictiva |

**A continuación:** El Capítulo 4 explora la frontera: IA explicable, aprendizaje por transferencia, IA en el borde (edge AI), IA generativa y sistemas autónomos de mantenimiento.
