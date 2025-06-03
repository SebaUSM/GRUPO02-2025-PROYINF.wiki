
En esta sección se presentan los principales trade-offs y riesgos identificados a partir de los concerns tratados.

## Availability: Notificaciones de actualizaciones

### Trade-offs

- **Disponibilidad vs. Complejidad del sistema**  
  Implementar mecanismos como colas persistentes, lógica de reintento, balanceo de carga y control de idempotencia mejora la disponibilidad, pero añade complejidad arquitectónica, tanto en su técnica como operatividad.

- **Entrega garantizada vs. Latencia**  
  Asegurar la entrega de todas las notificaciones, incluso en caso de fallos, requiere confirmaciones (ACKs), almacenamiento temporal y reintentos, lo que puede aumentar la latencia promedio de entrega.

- **Observabilidad vs. Rendimiento**  
  Integrar herramientas como Prometheus o Elastic Stack para monitorear el estado de entrega permite detectar fallos, pero puede generar sobrecarga si el volumen de eventos es alto y no se optimiza el logging y sus métricas correspondientes.

- **Alta disponibilidad vs. Costos de infraestructura**  
  Ejecutar servicios como RabbitMQ en clúster o balanceo de carga en WebSocket requiere de más recursos, lo cual aumenta los costos operacionales y puede demandar personal adicional para su mantenimiento.

---

### Riesgos

- **Riesgo 1:** Pérdida de mensajes si el destinatario está desconectado y no existen colas persistentes ni lógica de reintento implementada correctamente.

- **Riesgo 2:** Duplicación de notificaciones en escenarios con múltiples reintentos sin mecanismos de idempotencia, lo que puede generar errores funcionales en el receptor.

- **Riesgo 3:** Cuellos de botella causados por colas saturadas, errores en la configuración de reintentos o caídas de nodos de mensajería.

- **Riesgo 4:** Dependencia excesiva en sistemas de observabilidad (como Prometheus o Kibana) que, si no están bien configurados o replicados, podrían dejar sin trazabilidad al sistema en momentos críticos.

- **Riesgo 5:** Entregas fuera de orden o inconsistentes si el balanceo de carga o la persistencia de sesión no están bien manejadas en WebSocket o mensajería distribuida.

---
## Security: Sistema de encriptación de contraseñas
