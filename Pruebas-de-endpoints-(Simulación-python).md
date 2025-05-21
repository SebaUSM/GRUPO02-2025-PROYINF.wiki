Este documento presenta las pruebas realizadas para los endpoints seleccionados, detallando su funcionamiento, pruebas unitarias, clases de equivalencia y resultados esperados.

---

## Endpoint 1: Respaldo Automático

### Descripción
Este endpoint simula el proceso de respaldo automático del sistema VIGIFIA, que se ejecuta cada 24 horas. Una vez finalizado, notifica al administrador si fue exitoso o no.

### URI y Método
- **URI:** `/api/respaldo`
- **Método HTTP:** `POST` (simulado)

---

### Pruebas Unitarias (Simulación en Python)

#### Prueba 1: Generación de respaldo exitoso
| Input | Output Esperado | Contexto |
|-------|------------------|----------|
| Solicitud de respaldo | Mensaje: "Respaldo completado exitosamente" | Sistema operativo sin errores, espacio suficiente |

#### Prueba 2: Error durante respaldo
| Input | Output Esperado | Contexto |
|-------|------------------|----------|
| Solicitud de respaldo | Mensaje: "Respaldo fallido: Error de disco" | Simulación de error al guardar el archivo |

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
## Endpoint 2: Notificación de Respaldo

### Descripción
Este endpoint notifica al administrador de la plataforma VIGIFIA el resultado del respaldo automático. Puede indicar éxito o fracaso según el estado reportado por el proceso de respaldo.

### URI y Método
- **URI:** `/api/notificacion-respaldo`
- **Método HTTP:** `POST` (simulado)

---

### Pruebas Unitarias (Simulación en Python)

#### Prueba 1: Notificación de respaldo exitoso
| Input | Output Esperado | Contexto |
|-------|------------------|----------|
| Estado respaldo: exitoso | Mensaje: "Notificación enviada: respaldo exitoso" | El respaldo se completó correctamente |

#### Prueba 2: Notificación de respaldo fallido
| Input | Output Esperado | Contexto |
|-------|------------------|----------|
| Estado respaldo: fallido | Mensaje: "Notificación enviada: respaldo fallido" | Se produjo un error durante el respaldo |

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
