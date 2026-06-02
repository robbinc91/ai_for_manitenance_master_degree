# Capítulo 2 — Mantenimiento predictivo

El mantenimiento predictivo es la estrategia de mantenimiento que la inteligencia artificial posibilita y transforma. Este capítulo explica en qué consiste, cómo encaja entre otros enfoques de mantenimiento y qué datos y técnicas lo sustentan.

---

## 2.1 El espectro de mantenimiento

Las estrategias de mantenimiento existen en un espectro que va desde lo reactivo hasta lo proactivo:

| Estrategia | ¿Cuándo actuáis? | Ventajas | Desventajas |
|------------|-----------------|----------|-------------|
| **Reactivo** (hasta la avería) | Después de que el equipo se rompe | Sin coste de mantenimiento previo | Paros no planificados, posible daño secundario |
| **Preventivo basado en tiempo** | Según un horario fijo (p. ej., cada 500 horas) | Sencillo de planificar, reduce las averías inesperadas | Sobre-mantenimiento (reemplazo de piezas que aún tienen vida útil), omite averías entre intervalos |
| **Basado en condición** | Cuando las condiciones monitorizadas superan un umbral | Mantenimiento solo cuando es necesario | Requiere sensores y definición de umbrales |
| **Predictivo** | Cuando un modelo predice una falla inminente | Optimiza el momento, reduce tanto el tiempo de inactividad como el sobre-mantenimiento | Requiere infraestructura de datos y experiencia en modelado |

### Idea clave

El mantenimiento predictivo **no** sustituye por completo a las demás estrategias. En la práctica, las organizaciones utilizan una combinación:

- Componentes críticos relacionados con la seguridad → basado en tiempo o basado en condición
- Activos costosos y monitorizados → predictivo
- Elementos de bajo coste y no críticos → hasta la avería

---

## 2.2 Mantenimiento basado en condición frente al basado en tiempo

### Mantenimiento basado en tiempo

También llamado **mantenimiento preventivo**. Se reemplazan o reparan componentes a intervalos fijos basándose en recomendaciones del fabricante o en promedios históricos.

**Ejemplo:** Reemplazar los filtros de aceite del motor de una aeronave cada 200 horas de vuelo.

**Problema:** Muchos componentes fallan *antes* de su vida esperada (fallas prematuras) y muchos sobreviven *mucho más allá* de ella. El mantenimiento basado en tiempo o bien no es suficiente o bien desperdicia recursos.

### Mantenimiento basado en condición

Se monitoriza la condición real del equipo mediante sensores y se realiza mantenimiento cuando los valores medidos superan umbrales predefinidos.

**Ejemplo:** Monitorizar la amplitud de vibración en un rodamiento de motor. Cuando supera 4.5 mm/s RMS (según la norma ISO 10816), se programa una inspección.

**Limitación:** Los umbrales suelen ser conservadores y estáticos. No tienen en cuenta las tendencias: una vibración que aumenta lentamente pero que aún está por debajo del umbral podría indicar una falla próxima.

### El mantenimiento predictivo va más allá

El mantenimiento predictivo utiliza modelos para:

1. Detectar tendencias tempranas de degradación (antes de que se crucen los umbrales)
2. Predecir **cuándo** es probable que ocurra la falla
3. Recomendar la ventana de mantenimiento **óptima**

Esto cambia la pregunta de *«¿Está el equipo averiado?»* a *«¿Cuándo se va a averiar y qué debemos al respecto?»*

---

## 2.3 Sensores y datos del IoT

El mantenimiento predictivo vive y muere según sus datos. Los entornos industriales modernos generan enormes cantidades de datos de condición a través del **Internet Industrial de las Cosas (IIoT)**.

### Tipos comunes de sensores en mantenimiento

| Sensor | Mide | Aplicación típica |
|--------|------|------------------|
| Acelerómetros de vibración | Frecuencia y amplitud de la vibración mecánica | Defectos en rodamientos, desalineación, desbalance |
| Termopares / RTDs | Temperatura | Motores sobrecalentados, conexiones eléctricas |
| Transductores de presión | Presión de fluidos o gases | Degradación de bombas, obstrucciones |
| Sensores de corriente/potencia | Consumo eléctrico | Cambios en la carga del motor, pérdida de eficiencia |
| Sensores de emisión acústica | Ondas sonoras de alta frecuencia | Propagación de grietas, fugas |
| Sensores de análisis de aceite | Recuento de partículas, viscosidad, contaminación | Salud de cajas de cambios y motores |
| Cámaras / sensores visuales | Condición visual | Defectos superficiales, corrosión, fugas |

### Características de los datos

Los datos de sensores industriales suelen presentar las siguientes propiedades:

- **Alta frecuencia** — lecturas cada milisegundo hasta cada minuto
- **Múltiples canales** — decenas a cientos de sensores por activo
- **Estructura de serie temporal** — cada lectura tiene marca de tiempo; la secuencia importa
- **Ruidosos** — las mediciones del mundo real contienen artefactos y valores atípicos
- **Desbalanceados** — los datos de falla son escasos en comparación con los datos de operación normal

> **Desafío:** El problema del desbalance significa que un modelo que siempre predice «sin falla» puede alcanzar un 99 % de precisión y resultar completamente inútil. Métricas de evaluación como la precisión (precision), la sensibilidad (recall) y la puntuación F1 tienen más importancia que la precisión bruta.

---

## 2.4 Ingeniería de características

Antes de alimentar datos de sensores a un modelo, normalmente se transforman en **características** significativas. La ingeniería de características es el proceso de crear estas entradas.

### Características en el dominio del tiempo

Calculadas directamente a partir de las lecturas del sensor durante una ventana de tiempo:

- Media, desviación estándar, mínimo, máximo
- **RMS** (Raíz Cuadrática Media) — energía total de vibración
- **Factor de cresta** — relación entre el pico y el RMS; valores altos indican impactos
- **Asimetría y curtosis** — describen la forma de la distribución de la señal

### Características en el dominio de la frecuencia

Obtenidas aplicando una **Transformada de Fourier** para convertir los datos de serie temporal en frecuencias:

- Picos de frecuencia dominante — indican velocidades de rotación específicas
- Análisis de bandas laterales — revela patrones de modulación procedentes de defectos
- Curtosis espectral — identifica bandas de frecuencia con actividad transitoria

> **Ejemplo:** Un defecto en un rodamiento en una ubicación específica produce vibración a una frecuencia característica. Al calcular la transformada de Fourier de los datos del acelerómetro, es posible detectar esa frecuencia incluso con baja amplitud — mucho antes de que el nivel general de vibración supere un umbral.

### Características estadísticas y de tendencia

- Promedios móviles y tendencias progresivas
- Tasa de cambio (derivada)
- Correlación entre sensores (p. ej., temperatura frente a vibración)

### Aprendizaje profundo e ingeniería de características

Los modelos de aprendizaje profundo (especialmente LSTMs y CNNs aplicados a series temporales) pueden aprender características útiles automáticamente a partir de datos sin procesar. No obstante, las características elaboradas manualmente a menudo siguen mejorando el rendimiento y ofrecen una interpretabilidad que los expertos del dominio valoran.

---

## 2.5 Pronósticos y vida útil restante (RUL)

Los **pronósticos** (prognostics) son el subcampo del mantenimiento predictivo centrado en predecir *cuánta vida útil permanece* en un componente o sistema.

### ¿Qué es el RUL?

La **Vida Útil Restante** (del inglés Remaining Useful Life, RUL) es la cantidad estimada de tiempo de operación adicional (o ciclos) antes de que un componente alcance un umbral de falla.

```
Tiempo de operación →  |---- normal ----|-- degradación --|-- RUL --| X (falla)
                               (pasado)        (actual)    (futuro)
```

El RUL se suele expresar como:

- Una estimación puntual: «RUL = 200 horas»
- Una distribución: «RUL = 200 ± 50 horas» (captura la incertidumbre)
- Una curva de supervivencia: probabilidad de sobrevivir más allá de cada punto temporal futuro

### Por qué importa el RUL

Conocer el RUL permite:

- **Mantenimiento justo a tiempo** — realizar mantenimiento próximo a cuando realmente es necesario, maximizando la utilización del componente
- **Planificación de repuestos** — solicitar piezas teniendo en cuenta el tiempo de entrega
- **Programación de producción** — planificar paros en períodos de baja demanda
- **Gestión de riesgos** — una incertidumbre elevada en el RUL puede activar una intervención anticipada

### Enfoques de modelado para el RUL

| Enfoque | Cómo funciona | Ventajas | Desventajas |
|---------|--------------|----------|-------------|
| **Física de la falla** | Modelos matemáticos de mecanismos de degradación (fatiga, desgaste, corrosión) | Interpretable, funciona con datos limitados | Requiere conocimiento detallado del dominio; los sistemas complejos son difíciles de modelar |
| **Basado en datos (ML/DL)** | Entrenar modelos con trayectorias históricas de degradación | Captura patrones complejos; no necesita física explícita | Requiere grandes conjuntos de datos etiquetados; puede no generalizar |
| **Híbrido** | Combinar modelos físicos con correcciones basadas en datos | Lo mejor de ambos mundos | El más complejo de desarrollar y mantener |

---

## 2.6 Estudios de caso

### Estudio de caso 1: Monitorización de rodamientos en aerogeneradores

Los operadores de aerogeneradores instalan sensores de vibración en los rodamientos de la caja de cambios. Analizando los espectros de vibración, pueden detectar:

- Defectos en la pista interior/exterior
- Daño en los elementos rodantes
- Desalineación

Un flujo de trabajo típico de mantenimiento predictivo:

1. Recopilar datos de vibración con una frecuencia de muestreo de 10 kHz
2. Calcular características en el dominio de la frecuencia cada hora
3. Alimentar las características en un modelo de aprendizaje automático entrenado con fallas históricas de rodamientos
4. El modelo produce un índice de salud y un RUL estimado
5. El equipo de mantenimiento programa el reemplazo del rodamiento durante un período planificado de poco viento

**Resultado:** Los operadores informan una reducción del 20-30 % en paros no planificados y ahorros significativos al evitar reemplazos completos de la caja de cambios (detectando problemas de rodamientos a tiempo).

### Estudio de caso 2: Monitorización de ruedas de ferrocarril

Los operadores ferroviarios monitorizan los juegos de ruedas mediante sensores instalados en la vía que miden:

- Perfil de la rueda (geometría)
- Temperatura del rodamiento
- Fuerzas de impacto

Los datos de miles de juegos de ruedas se analizan para predecir cuáles necesitan rectificado (reforma del perfil) o reemplazo. El modelo considera:

- Kilómetros acumulados
- Condiciones de operación (curvas, pendientes, cargas)
- Registros históricos de mantenimiento

**Resultado:** El reemplazo basado en condición reduce los costes de los juegos de ruedas y mejora la seguridad en comparación con las políticas de intervalo fijo.

### Estudio de caso 3: Mantenimiento predictivo de ascensores

Las empresas de ascensores instalan sensores IoT que monitorizan:

- Corriente y voltaje del motor
- Ciclos de operación de puertas y fuerza
- Vibración de carriles guía y cables
- Temperatura de armarios de control

Un modelo de aprendizaje automático procesa estos datos para predecir:

- Degradación del motor
- Fallas en el mecanismo de las puertas
- Indicadores de desgaste de cables

Las predicciones se envían a las tabletas de los planificadores de mantenimiento, lo que permite inspecciones dirigidas en lugar de revisiones rutinarias de todos los ascensores.

> **Pregunta para la reflexión:** Pensad en un sistema o pieza de equipo relevante para vuestro trabajo o estudios. ¿Qué sensores podrían usarse para monitorizarlo? ¿Qué modos de falla intentaríais predecir? ¿Qué datos tendríais que recopilar?

---

## Resumen del capítulo

| Concepto | Idea clave |
|----------|-----------|
| Espectro de mantenimiento | Reactivo → basado en tiempo → basado en condición → predictivo |
| Mantenimiento predictivo | Utiliza modelos para predecir *cuándo* ocurrirá la falla |
| Sensores y IoT | Base del mantenimiento predictivo; proporcionan datos de condición |
| Ingeniería de características | Transformar datos brutos de sensores en entradas para el modelo |
| RUL | Tiempo estimado de operación restante antes de la falla |
| Enfoques de modelado | Basados en física, basados en datos o híbridos |

**A continuación:** El capítulo 3 examina aplicaciones específicas de la inteligencia artificial en operaciones de mantenimiento — diagnóstico de fallas, detección de anomalías, planificación y gemelos digitales.