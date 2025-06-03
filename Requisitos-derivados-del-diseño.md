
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

