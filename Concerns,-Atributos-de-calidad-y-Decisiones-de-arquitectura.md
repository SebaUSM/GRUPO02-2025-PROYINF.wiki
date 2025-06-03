## 🧩 Concerns, Atributos de Calidad y Decisiones de Arquitectura

En esta sección se identifican y analizan tres concerns principales junto con su impacto en los atributos de calidad del sistema y las decisiones arquitectónicas tomadas:

---

### Concern 1: Anticipación de cambios en el software

- **Atributo de calidad asociado:** *Modifiability*
- **Impacto:** Influye directamente en decisiones de diseño orientadas a reducir el acoplamiento, favorecer la extensibilidad del sistema y permitir integración con tecnologías externas.
- **Decisión arquitectónica:** 
  - Uso de componentes modulares y configurables.
  - Separación de responsabilidades.
  - Interfaces bien definidas que faciliten la sustitución de componentes.

---

### Concern 2: Respuesta rápida ante solicitudes críticas

- **Atributo de calidad asociado:** *Performance*
- **Impacto:** Afecta decisiones relacionadas con la eficiencia en el procesamiento de solicitudes, el manejo de carga y la priorización de recursos.
- **Decisión arquitectónica:** 
  - Uso de cachés para reducir tiempos de acceso.
  - Procesamiento asincrónico para mejorar la concurrencia.
  - Balanceo de carga para distribuir eficientemente las solicitudes.

---

### Concern 3: Continuidad operativa ante fallos

- **Atributo de calidad asociado:** *Availability*
- **Impacto:** Requiere diseñar el sistema con tolerancia a fallos y mecanismos de recuperación ante eventos inesperados.
- **Decisión arquitectónica:** 
  - Réplicas de servicios para alta disponibilidad.
  - Detección y manejo automático de fallos.
  - Logs de auditoría para facilitar diagnóstico y recuperación.

---

Estos concerns se incorporan progresivamente en el diseño del sistema para asegurar que los atributos de calidad estén alineados con los objetivos del producto y los riesgos identificados en el contexto de desarrollo ágil.
