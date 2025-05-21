Este documento presenta las pruebas realizadas para los endpoints seleccionados, detallando su funcionamiento, pruebas unitarias, clases de equivalencia y resultados esperados.

---

## Endpoint 1: 

### Descripción
Escribe aquí lo que hace

### URI y Método
- **URI:** `/backup/trigger`
- **Método HTTP:** `POST` 

---

### Pruebas Unitarias (JavaScript)

#### Prueba 1: Servidor encendido y base de datos corriendo
| Input | Output Esperado | Contexto |
|-------|------------------|----------|
| POST /backup/trigger | Mensaje: "Status 200 OK, JSON con clave mensaje y archivos" | Funcionamiento correcto del servidor y la base de datos |

#### Prueba 2: Base de datos desconectada
| Input | Output Esperado | Contexto |
|-------|------------------|----------|
| POST /backup/trigger | Mensaje: "Status 500, JSON con clave error" | Error al conectar con la base de datos |

#### Prueba 3: El servidor está apagado
| Input | Output Esperado | Contexto |
|-------|------------------|----------|
| POST /backup/trigger | Mensaje: "Excepción ConnectionError, prueba marca como fallida con mensaje "No se pudo conectar al servidor..."" | Error al conectar el servidor |

---

### Estrategia de Pruebas

- Clases de equivalencia:
  - Respaldo exitoso (sistema operativo normal, sin errores)
  - Respaldo fallido (error de escritura, falta de espacio, etc.)

- Valores frontera:
  - Se simula la ejecución justo al cumplir 24h desde el último respaldo

---

### Framework y Organización (Endpoint de respaldo)

- **Lenguaje utilizado:** Python  
- **Framework:** unittest  
- **Estructura:**
  - Clase `TestRespaldo` prueba los escenarios funcionales  
  - Métodos separados para respaldo y notificación  
  - Uso de `setUpClass()` y `tearDownClass()` para setup y cleanup

---

### Código de ejecución en Python

```python
import unittest

class SistemaRespaldo:
    def __init__(self):
        self.ultimo_respaldo_ok = None

    def ejecutar_respaldo(self, simular_error=False):
        if simular_error:
            self.ultimo_respaldo_ok = False
            return "Respaldo fallido: Error de disco"
        else:
            self.ultimo_respaldo_ok = True
            return "Respaldo completado exitosamente"

    def notificar_admin(self):
        if self.ultimo_respaldo_ok:
            return "Notificación enviada: respaldo exitoso"
        else:
            return "Notificación enviada: respaldo fallido"


class TestRespaldo(unittest.TestCase):

    @classmethod
    def setUpClass(cls):
        cls.sistema = SistemaRespaldo()

    def test_respaldo_exitoso(self):
        resultado = self.sistema.ejecutar_respaldo()
        self.assertEqual(resultado, "Respaldo completado exitosamente")
        self.assertTrue(self.sistema.ultimo_respaldo_ok)

    def test_respaldo_fallido(self):
        resultado = self.sistema.ejecutar_respaldo(simular_error=True)
        self.assertEqual(resultado, "Respaldo fallido: Error de disco")
        self.assertFalse(self.sistema.ultimo_respaldo_ok)

    def test_notificacion_exito(self):
        self.sistema.ejecutar_respaldo()
        noti = self.sistema.notificar_admin()
        self.assertEqual(noti, "Notificación enviada: respaldo exitoso")

    def test_notificacion_fallo(self):
        self.sistema.ejecutar_respaldo(simular_error=True)
        noti = self.sistema.notificar_admin()
        self.assertEqual(noti, "Notificación enviada: respaldo fallido")

    @classmethod
    def tearDownClass(cls):
        del cls.sistema
```
## Endpoint 2: 

### Descripción


### URI y Método
- **URI:** `/backup/last`
- **Método HTTP:** `GET` 

---

### Pruebas Unitarias (JavaScript)

#### Prueba 1: Existe al menos un backup generado
| Input | Output Esperado | Contexto |
|-------|------------------|----------|
| GET a/backup/last | Mensaje: "Status 200 OK, JSON con clave users y pdf_files." | El respaldo se completó correctamente |

#### Prueba 2: No se generan backups
| Input | Output Esperado | Contexto |
|-------|------------------|----------|
| GET a/backup/last | Mensaje: "Status 404, JSON con clave "error: No hay backups disponibles"" | Se produjo un error durante el respaldo |

#### Prueba 3: El servidor está apagado
| Input | Output Esperado | Contexto |
|-------|------------------|----------|
| GET a/backup/last | Mensaje: "Excepción ConnectionError, prueba marca como fallida con mensaje "No se pudo conectar al servidor..."" | Se produjo un error durante la conexión al servidor |
---

### Estrategia de Pruebas

- Clases de equivalencia:
  - Entrada: `True` → éxito
  - Entrada: `False` → fallo

- Valores frontera:
  - Simulación inmediata tras cada tipo de respaldo (éxito o error)

---

### Framework y Organización (Endpoint de notificación)

- **Lenguaje utilizado:** Python  
- **Framework:** unittest  
- **Estructura:**
  - Método `notificar_admin()` representa el segundo endpoint  
  - Incluido en la clase `SistemaRespaldo`  
  - Pruebas unitarias específicas para cada caso

---

### Código de ejecución en python

> El siguiente código se encuentra integrado con el anterior, dentro de la clase `SistemaRespaldo`, pero puede interpretarse como un endpoint separado.

```python
def notificar_admin(self):
    if self.ultimo_respaldo_ok:
        return "Notificación enviada: respaldo exitoso"
    else:
        return "Notificación enviada: respaldo fallido"