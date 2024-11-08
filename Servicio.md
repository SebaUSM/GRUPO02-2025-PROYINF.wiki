# Documentación de la API - Sección de Servicios

Esta documentación describe cómo utilizar la API en el contexto del proyecto. A continuación, se detallan las URI, los métodos HTTP, los parámetros de entrada y salida, y los códigos de respuesta para cada endpoint.

---

## Endpoint 1: Obtener lista de usuarios

- **URI**: `/api/v1/usuarios`
- **Método**: `GET`
- **Descripción**: Obtiene una lista de todos los usuarios registrados.

### Parámetros de Entrada
| Parámetro | Tipo   | Obligatorio | Descripción                        |
|-----------|--------|-------------|------------------------------------|
| page      | int    | No          | Número de página para la paginación |
| limit     | int    | No          | Cantidad de usuarios por página    |

### Respuesta
- **Código 200**: Éxito. Devuelve la lista de usuarios.
- **Código 404**: No encontrado. No hay usuarios en la base de datos.

```json
{
  "status": "success",
  "data": [
    {
      "id": 1,
      "nombre": "Juan Pérez",
      "email": "juan.perez@example.com"
    },
    {
      "id": 2,
      "nombre": "Ana Gómez",
      "email": "ana.gomez@example.com"
    }
  ]
}
