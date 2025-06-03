
En esta sección se identifican y analizan tres concerns principales junto con su impacto en los atributos de calidad del sistema y las decisiones arquitectónicas tomadas:

---

### Concern 1: Notificaciones de actualizaciones.

- **Atributo de calidad asociado:** *Availability*
- **Impacto:** La capacidad del sistema para notificar cambios o actualizaciones en tiempo y forma es crucial para mantener la disponibilidad del servicio. Si los usuarios o subsistemas no reciben notificaciones de manera oportuna, podrían operar sobre versiones obsoletas, provocar fallos o generar datos inconsistentes..
- **Decisión arquitectónica:** 
  - Incorporación de un sistema de notificaciones robusto (por ejemplo, mediante RabbitMQ, WebSockets o colas de eventos).
  - Registro y monitoreo de entrega de notificaciones para asegurar que los cambios llegan a todos los destinatarios relevantes.
  - Mecanismos de reintento y fallback en caso de que el destinatario esté temporalmente desconectado.

---

### Concern 2: Sistema de encriptación de contraseñas.

- **Atributo de calidad asociado:** *Performance*
- **Impacto:** Afecta decisiones relacionadas con la eficiencia en el procesamiento de solicitudes, el manejo de carga y la priorización de recursos.
- **Decisión arquitectónica:** 
  - Uso de cachés para reducir tiempos de acceso.
  - Procesamiento asincrónico para mejorar la concurrencia.
  - Balanceo de carga para distribuir eficientemente las solicitudes.

---

### Concern 3: Respaldo de datos y boletines.

- **Atributo de calidad asociado:** *Availability*
- **Impacto:** Requiere diseñar el sistema con tolerancia a fallos y mecanismos de recuperación ante eventos inesperados.
- **Decisión arquitectónica:** 
  - Réplicas de servicios para alta disponibilidad.
  - Detección y manejo automático de fallos.
  - Logs de auditoría para facilitar diagnóstico y recuperación.

---

Estos concerns se incorporan progresivamente en el diseño del sistema para asegurar que los atributos de calidad estén alineados con los objetivos del producto y los riesgos identificados en el contexto de desarrollo ágil.
