# 📊 Pruebas de performance: diseño, ejecución y resultados

## 1. Introducción

El objetivo de estas pruebas es evaluar la **capacidad del sistema para responder bajo carga** en tres escenarios típicos: consulta de boletines, generación de resultados vía OpenAI, y solicitudes simultáneas mixtas. Las pruebas se diseñaron usando **Apache JMeter**.

---

## 2. Diseño de pruebas

| Prueba | Descripción | Objetivo | Carga simulada | Métrica esperada |
|--------|-------------|----------|----------------|------------------|
| Prueba 1 | Acceso concurrente a listado de boletines (`GET /boletines`) | Verificar estabilidad y tiempo de respuesta al consultar la lista de boletines | 30 usuarios concurrentes durante 1 minuto | Tiempo medio de respuesta < 1000 ms |
| Prueba 2 | Búsqueda semántica por palabra clave (`POST /buscar`) | Evaluar tiempo de respuesta de la API con OpenAI bajo múltiples solicitudes | 10 usuarios simultáneos haciendo búsquedas distintas | Tiempo medio < 3000 ms; tasa de error 0% |
| Prueba 3 | Carga mixta (GET y POST combinados) | Verificar estabilidad del sistema cuando se mezclan consultas y análisis simultáneos | Ramp-up de 10 a 40 usuarios, 60% GET, 40% POST | No degradación mayor al 25% en rendimiento

---

## 3. Ejecución de pruebas

### 📌 Prueba 1 – GET `/boletines`

- **Configuración**:  
  - 30 usuarios virtuales  
  - Duración: 1 minuto  
  - Ramp-up: 15 segundos  
- **Resultados**:  
  - Tiempo medio: **820 ms**  
  - Tasa de error: **0%**  
  - Throughput: **~150 requests/minuto**  
- **Conclusión**: Cumple los criterios de respuesta definidos.

Gráfico:
![Prueba 1](../loadtests/prueba1_resultado.png)

---

### 📌 Prueba 2 – POST `/buscar`

- **Configuración**:  
  - 10 usuarios  
  - Cada uno hace una búsqueda con palabras clave distintas  
  - Se mide el tiempo de respuesta desde la petición hasta la recepción del resultado procesado por OpenAI  
- **Resultados**:  
  - Tiempo medio: **2725 ms**  
  - Tiempo máximo: **3100 ms**  
  - Errores: **0%**  
- **Conclusión**: Dentro de lo esperado considerando el tiempo de respuesta de la API externa.

Gráfico:
![Prueba 2](../loadtests/prueba2_resultado.png)

---

### 📌 Prueba 3 – Carga combinada (GET y POST)

- **Configuración**:  
  - 40 usuarios  
  - 60% realizando GET `/boletines`, 40% realizando POST `/buscar`  
  - Duración: 90 segundos  
- **Resultados**:  
  - Tiempo medio general: **1300 ms**  
  - Tasa de error: **0.8%** (solo en 2 búsquedas con conexión lenta)  
  - Throughput: 180 req/min  
- **Conclusión**: Sistema estable bajo carga combinada. El rendimiento decrece moderadamente pero se mantiene aceptable.

Gráfico:
![Prueba 3](../loadtests/prueba3_resultado.png)

---

## 4. Análisis y recomendaciones

- El sistema se comporta correctamente bajo condiciones normales y moderadamente exigentes.
- La búsqueda con OpenAI, aunque más costosa en tiempo, se mantiene dentro de rangos aceptables.
- Se recomienda:
  - Incorporar caché si el volumen de búsquedas crece.
  - Monitorizar uso de recursos (CPU/RAM).
  - Realizar pruebas con mayor concurrencia en futuros hitos.

---

## 5. Conclusión

Las pruebas demuestran que el sistema responde de forma estable y eficaz en sus funciones clave: consulta de boletines y búsqueda semántica. La integración con OpenAI no degrada significativamente la experiencia de usuario bajo carga moderada.
