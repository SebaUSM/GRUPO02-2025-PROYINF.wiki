
Los concerns identificados generan una serie de requisitos no funcionales que afectan directamente al diseño del sistema. A continuación, se detallan los principales requisitos derivados y cómo se abordan:

---

### Modifiability

- **Requisito:** El sistema debe permitir la incorporación o modificación de funcionalidades sin impactar el resto de la arquitectura.
- **Diseño propuesto:** Arquitectura basada en módulos con bajo acoplamiento y uso de patrones como *Strategy* o *Adapter* para facilitar la integración de nuevos componentes.

---

### Performance

- **Requisito:** El sistema debe garantizar tiempos de respuesta dentro de rangos aceptables, especialmente bajo condiciones de carga elevada.
- **Diseño propuesto:** Uso de cachés en puntos críticos, procesamiento asincrónico y monitoreo de tiempos de respuesta en endpoints relevantes.

---

### Availability

- **Requisito:** El sistema debe ser capaz de continuar operando frente a fallos parciales, como caída de servicios o errores de red.
- **Diseño propuesto:** Implementación de mecanismos de tolerancia a fallos, como réplica de servicios, retry policies, y monitoreo de estado con alertas.

---


###  Availability
Concern 1: Notificaciones de actualizaciones


Requisitos derivados del diseño:

1. El sistema debe garantizar que las notificaciones de actualización se entreguen en tiempo real a todos los destinatarios relevantes.
   - Cumplido mediante WebSockets o RabbitMQ, que permiten comunicaciones asincrónicas en tiempo real.

2. El sistema debe asegurar la entrega de las notificaciones incluso si el destinatario no está conectado en el momento del envío.
   - Se necesitan colas persistentes con lógica de reintento automático y almacenamiento temporal de mensajes.

3. El sistema debe monitorear el estado de entrega de cada notificación enviada.
   - Es recomendable integrar herramientas de observabilidad como Prometheus o Elastic Stack para lograrlo.

4. El sistema debe garantizar la alta disponibilidad del canal de notificaciones.
   - RabbitMQ en clúster o balanceo de carga en WebSocket asegurarán disponibilidad continua.

5. El sistema debe evitar la duplicación o pérdida de mensajes en caso de fallas de red o reconexiones.
   - Requiere implementación de mecanismos de idempotencia y confirmaciones (ACKs).
