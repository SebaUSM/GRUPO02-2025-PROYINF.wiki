
En esta sección se presentan los principales trade-offs y riesgos identificados a partir de los concerns tratados.

---

### Trade-offs

- **Modifiability vs. Performance**  
  Diseñar un sistema altamente modular y configurable puede introducir capas adicionales de abstracción, lo que impacta en el rendimiento en tiempo de ejecución.

- **Performance vs. Availability**  
  La optimización de tiempos de respuesta mediante cachés o ejecución paralela puede dificultar la implementación de mecanismos robustos de recuperación o sincronización de estado.

- **Modifiability vs. Deployability**  
  Los sistemas fácilmente modificables pueden generar desafíos en la gestión de dependencias y versiones, afectando el proceso de integración y despliegue continuo.

---

### Riesgos

- **Riesgo 1:** Integración con servicios externos puede generar puntos únicos de fallo o comportamientos impredecibles frente a errores de red o incompatibilidades futuras.
- **Riesgo 2:** Cambios en componentes críticos pueden tener un efecto cascada si no se controlan adecuadamente las dependencias.
- **Riesgo 3:** La falta de pruebas automatizadas específicas para atributos no funcionales (como rendimiento o disponibilidad) puede ocultar problemas hasta fases tardías del desarrollo.

---

> Para mitigar estos riesgos, se ha planificado incorporar monitoreo, testing automatizado no funcional y validación continua de decisiones arquitectónicas mediante revisión en retrospectivas ágiles.
