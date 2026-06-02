# Capítulo 5 — Ejercicios

Estos ejercicios están diseñados para ayudarle a conectar los conceptos de los capítulos anteriores con su propia investigación, estudios o contexto profesional. Son conceptuales y reflexivos — no se requiere experiencia en programación.

Trabaje en ellos a su propio ritmo. Utilice sus respuestas como puntos de partida para discusiones, revisiones bibliográficas o propuestas de investigación.

---

## Ejercicio 1 — Mapee su dominio al espectro de mantenimiento

**Objetivo:** Comprender dónde podría encajar la IA en las prácticas de mantenimiento de un sistema que conozca.

### Instrucciones

1. Piense en un equipo, máquina o sistema relevante para su campo (por ejemplo, una máquina CNC, un aerogenerador, un ventilador hospitalario, un sistema de señalización ferroviaria).

2. Responda las siguientes preguntas:

   a. ¿Qué se hace actualmente para mantenerlo? Clasifique el enfoque actual en el espectro de mantenimiento: reactivo, preventivo basado en tiempo, basado en condición o predictivo.

   b. ¿Cuáles son los modos de fallo más comunes o costosos?

   c. ¿Qué datos ya se recopilan (registros, lecturas de sensores, informes de inspección)? ¿Qué datos *no* se recopilan pero podrían?

   d. ¿En qué punto del espectro de mantenimiento *debería* estar este sistema? ¿Qué se necesitaría para llegar allí?

### Ejemplo de respuesta (parcial)

> **Sistema:** Escáner de resonancia magnética (MRI) hospitalario
>
> **Enfoque actual:** Mayormente preventivo basado en tiempo (intervalos de servicio recomendados por el fabricante) con algunos elementos reactivos para fallos inesperados.
>
> **Fallos comunes:** Pérdida de criógeno, problemas en la bobina de gradiente, degradación del amplificador de RF.
>
> **Datos disponibles:** Registros de autodiagnóstico, registros de servicio. No existe monitoreo continuo de vibración ni térmico.
>
> **Objetivo:** El monitoreo basado en condición de los niveles de criógeno y la temperatura de la bobina de gradiente podría detectar problemas tempranamente. Los modelos predictivos sobre datos de registros de servicio podrían predecir fallos del amplificador de RF.

---

## Ejercicio 2 — Identifique un método de IA para un problema de mantenimiento

**Objetivo:** Relacionar un problema concreto de mantenimiento con un enfoque de IA del Capítulo 1.

### Instrucciones

1. Elija uno de los siguientes problemas de mantenimiento (o defina el suyo propio):

   - Predecir cuándo fallará un rodamiento basándose en datos de vibración
   - Clasificar el tipo de fallo a partir de una fotografía de un componente
   - Detectar patrones inusuales en el consumo de energía que indiquen degradación del equipo
   - Generar órdenes de trabajo de mantenimiento a partir de notas de voz de técnicos
   - Optimizar el programa semanal para un equipo de técnicos de mantenimiento

2. Para el problema elegido, responda:

   a. ¿Se trata de un problema de aprendizaje supervisado, aprendizaje no supervisado o aprendizaje por refuerzo? Justifique su respuesta.

   b. ¿Cuáles serían las características de entrada? ¿Cuál sería la salida/predicción?

   c. ¿Qué tipo de datos necesitaría recopilar y, aproximadamente, en qué cantidad?

   d. ¿Cuáles son los principales desafíos para obtener buenos datos para este problema?

### Orientación

Utilice los tipos de problema del Capítulo 1:

| Si su objetivo es... | Piense en... |
|--------------------|---------------|
| Predecir una categoría (tipo de fallo) | Clasificación supervisada |
| Predecir un número (RUL, costo) | Regresión supervisada |
| Encontrar patrones inusuales sin etiquetas | Detección de anomalías no supervisada |
| Tomar una secuencia de decisiones (programación) | Aprendizaje por refuerzo u optimización |
| Trabajar con texto (informes, notas) | NLP / modelos de lenguaje grandes |

---

## Ejercicio 3 — Diseñe una estrategia de monitoreo con sensores

**Objetivo:** Reflexionar sobre la infraestructura de datos necesaria para el mantenimiento predictivo.

### Instrucciones

Imagine que se le ha pedido configurar un programa de mantenimiento predictivo para una flota de bombas industriales. Diseñe una estrategia de monitoreo respondiendo:

a. **¿Qué sensores** instalaría en cada bomba? Justifique sus elecciones basándose en los modos de fallo que desea detectar.

b. **¿A qué tasa de muestreo** recopilaría datos de cada sensor? Considere la compensación entre detalle y volumen de datos.

c. **¿Dónde se procesarían los datos** — en el edge (en la bomba), en un servidor local o en la nube (cloud)? Justifique su elección de arquitectura.

d. **¿Cómo abordaría el problema del desbalance** — el hecho de que la mayoría de los datos provendrán de bombas en operación normal, con muy pocos ejemplos de fallo?

### Pistas

- El Capítulo 2 enumera los tipos de sensores más comunes y sus aplicaciones
- El Capítulo 4 discute el procesamiento edge frente a cloud y el transfer learning para conjuntos de datos pequeños
- No existe una única respuesta correcta — el ejercicio consiste en hacer compensaciones fundamentadas

---

## Ejercicio 4 — Escenario de explicabilidad

**Objetivo:** Reflexionar sobre el papel de la explicabilidad al generar confianza en las partes interesadas.

### Instrucciones

Lea el siguiente escenario y responda las preguntas:

> Ha desplegado un modelo de aprendizaje automático que predice cuáles de 200 rodamientos de motor en una fábrica fallarán en los próximos 30 días. El modelo alcanza una precisión del 94 % y una sensibilidad (recall) del 89 %. Esta semana, marca el rodamiento #147 en una línea de producción crítica para su reemplazo.
>
> La supervisora de mantenimiento, María, tiene 25 años de experiencia. Escucha el rodamiento con un estetoscopio, revisa la lectura de vibración en su dispositivo portátil y está convencida de que el rodamiento está bien. Le pregunta: *«¿Por qué cree tu modelo que este rodamiento va a fallar? No escucho nada raro y la vibración está dentro de especificación».*

Responda:

a. **¿Qué técnica(s) de explicabilidad** utilizaría para mostrarle a María lo que el modelo detectó? (Referirse a los métodos de la Sección 4.1: SHAP, LIME, gráficos de dependencia parcial, visualización de atención.)

b. **¿Qué podría ver el modelo que María no ve?** Piense en datos que no son visibles para la inspección humana (patrones de frecuencia sutiles, correlaciones entre múltiples sensores, tendencias tempranas de degradación).

c. **¿Qué debería hacer si María tiene razón y el modelo está equivocado?** ¿Cómo maneja este caso para mantener la confianza y mejorar el sistema?

d. **¿Qué debería hacer si el modelo tiene razón y María está equivocada?** ¿Cómo comunica esto de manera respetuosa y constructiva?

### Reflexión

Este ejercicio resalta que la IA en el mantenimiento no es solo un problema técnico — es un desafío de **colaboración humano-IA**. El mejor modelo técnico fracasa si las personas que necesitan actuar sobre sus recomendaciones no confían en él.

---

## Ejercicio 5 — Conecte con su tema de investigación

**Objetivo:** Vincular el contenido del libro de trabajo con su propia investigación de máster o intereses académicos.

### Instrucciones

Responda las siguientes preguntas en relación con su propio tema de investigación (o un tema que le gustaría explorar):

a. **Conexión con la investigación:** ¿Cómo se relacionan los temas de este libro de trabajo con su investigación? Identifique al menos dos conceptos, métodos o aplicaciones específicos de los capítulos que sean relevantes.

b. **Identificación de brechas:** ¿Qué *falta* en este libro de trabajo que sería útil para su investigación? ¿Qué temas, métodos o perspectivas no se cubrieron y que cree que deberían?

c. **Oportunidad emergente:** Basándose en el Capítulo 4 (Tendencias emergentes), ¿qué tendencia cree que tiene el mayor impacto potencial en su área de investigación? ¿Por qué?

d. **Pregunta de investigación:** Formule una pregunta de investigación que combine IA y mantenimiento, inspirada en algo que leyó en este libro de trabajo. No necesita ser el tema real de su tesis — solo es un ejercicio de pensamiento en la intersección de estos campos.

### Ejemplos de preguntas de investigación

- *«¿Cómo puede utilizarse el transfer learning para adaptar modelos de diagnóstico de fallos en rodamientos a diferentes condiciones de operación con datos etiquetados mínimos del dominio objetivo?»*
- *«¿Qué métodos de explicabilidad son más efectivos para generar confianza de los técnicos en sistemas de diagnóstico de fallos basados en IA?»*
- *«¿Puede la IA generativa mejorar la calidad y consistencia de la documentación de mantenimiento en entornos industriales multilingües?»*
- *«¿Cómo se degrada la precisión de los modelos de IA edge con el tiempo en entornos industriales y qué estrategias de reentrenamiento mitigan esta deriva?»*

### Uso de sus respuestas

Sus respuestas a este ejercicio pueden servir como:

- Puntos de partida para revisiones bibliográficas
- Material de discusión con su supervisor
- Lluvia de ideas para propuestas de investigación o temas de tesis
- Insumos para presentaciones de seminario o discusiones grupales

---

## Lista de verificación de autoevaluación

Tras completar el libro de trabajo y los ejercicios, evalúe su comprensión:

| Soy capaz de... | Sí | Parcialmente | Aún no |
|----------|-----|-----------|---------|
| Explicar la diferencia entre aprendizaje supervisado, no supervisado y por refuerzo | □ | □ | □ |
| Describir el espectro de mantenimiento y dónde encaja el mantenimiento predictivo | □ | □ | □ |
| Nombrar al menos tres tipos de sensores utilizados en el mantenimiento predictivo y qué miden | □ | □ | □ |
| Explicar qué es la RUL (Remaining Useful Life) y por qué es útil | □ | □ | □ |
| Describir cómo la detección de anomalías difiere del diagnóstico de fallos | □ | □ | □ |
| Explicar qué es un gemelo digital (digital twin) y cómo apoya el mantenimiento | □ | □ | □ |
| Discutir al menos una tendencia emergente (XAI, transfer learning, edge AI, IA generativa o robots) | □ | □ | □ |
| Conectar conceptos de IA y mantenimiento con mi propia investigación o intereses | □ | □ | □ |

Los elementos marcados como "Aún no" indican temas que quizás desee revisar o explorar con mayor profundidad.