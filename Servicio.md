# Documentación de la API de Document Generation

**Descripción de la utilidad de la API al proyecto**: La API de Adobe Document Generation permite la generación automática de documentos en formato PDF a partir de plantillas y datos personalizados, facilitando la creación de boletines o reportes.

---

## Endpoint 1: Generación de Documento

- **URI**: `/document/generate`
- **Método**: `POST`
- **Descripción**: Genera un documento a partir de una plantilla y datos personalizados en formato JSON.

### Parámetros de Entrada

| Parámetro       | Tipo   | Obligatorio | Descripción                                                   |
|-----------------|--------|-------------|---------------------------------------------------------------|
| `template`      | file   | Sí          | Archivo de plantilla en formato compatible                    |
| `data`          | JSON   | Sí          | Objeto JSON con datos para rellenar en la plantilla           |
| `outputFormat`  | string | No          | Formato de salida del documento (ej. "pdf")                   |
| `metadataOptions` | JSON | No          | Configuración opcional para añadir metadatos al documento     |

### Respuesta

- **Código 200**: Éxito. Devuelve el documento generado.
- **Código 400**: Error en la solicitud. Verificar los parámetros enviados.
- **Código 401**: No autorizado. Problema con las credenciales o permisos.
- **Código 500**: Error interno del servidor. Intente nuevamente más tarde.

#### Ejemplo de Respuesta Exitosa

```json
{
  "status": "success",
  "documentUrl": "https://link.al.documento.generado.pdf",
  "metadata": {
    "size": "2MB",
    "pages": 3
  }
}
```

## Endpoint 2: Verificar Estado de Documento

- **URI**: `/document/status/{id}`
- **Método**: `GET`
- **Descripción**: Verifica el estado de procesamiento de un documento.

### Parámetros de Entrada

| Parámetro | Tipo   | Obligatorio | Descripción                                   |
|-----------|--------|-------------|-----------------------------------------------|
| `id`      | string | Sí          | Identificador único del documento solicitado  |

### Respuesta

- **Código 200**: Éxito. Devuelve el estado actual del documento.
- **Código 404**: Documento no encontrado. Verificar el ID proporcionado.

#### Ejemplo de Respuesta Exitosa

```json
{
  "status": "in_progress",
  "progress": "50%",
  "estimatedCompletion": "2 minutes"
}
```
