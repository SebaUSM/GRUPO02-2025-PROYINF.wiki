Para evaluar el cumplimiento de los objetivos definidos en las Historias de Usuario (HUs), se realizaron pruebas sobre las funcionalidades implementadas, contrastando los resultados obtenidos con los *atributos de calidad* priorizados y las *decisiones arquitectónicas* tomadas previamente.

---

## HU: Notificaciones de actualizaciones (HUB02)

- **Criterios evaluados:** Disponibilidad de envío, recepción oportuna y contenido correcto.
- **Resultado:**  
  Las notificaciones fueron entregadas correctamente mediante la infraestructura de colas. Se logró garantizar entrega en casos con y sin conexión del receptor, validando la resiliencia mediante reintentos. La observabilidad fue verificada con métricas expuestas.
- **Impacto arquitectónico:**  
  Se confirmó que la arquitectura basada en colas persistentes con reintentos, acuses de recibo (**ACKs**) e idempotencia, satisface el atributo de **Availability** definido como prioritario.

---

## HU: Respaldo de datos y boletines (HUB06)

- **Criterios evaluados:** Ejecución automática del respaldo cada 24h, cifrado y almacenamiento seguro, notificación del resultado.
- **Resultado:**  
  Se validó el correcto funcionamiento del proceso de **backup automático**. Las pruebas simularon fallos y casos exitosos, verificando que los respaldos se almacenan correctamente y que las notificaciones fueron enviadas al responsable del sistema por correo.
- **Impacto arquitectónico:**  
  Se ratificó la validez de la decisión de usar almacenamiento cifrado con pruebas de recuperación exitosas. El monitoreo de estado permitió detectar fallos, alineándose con el atributo de **Availability**.

---

## HU: Encriptación de contraseñas (HUB03)

- **Criterios evaluados:** Hashing seguro, transmisión en canales seguros, separación de responsabilidades.
- **Resultado:**  
  Las contraseñas fueron correctamente encriptadas con **bcrypt**. La transmisión de datos se realizó bajo **HTTPS** con redirección automática desde HTTP. El módulo de autenticación fue validado de manera aislada del resto del sistema.
- **Impacto arquitectónico:**  
  Se confirmó la pertinencia de separar la autenticación en un módulo dedicado y utilizar algoritmos de hashing robustos, cumpliendo con el atributo de **Security**.
