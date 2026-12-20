# Controllers

Esta capa publica los endpoints REST con FastAPI. Recibe parámetros y cuerpos de petición, utiliza esquemas de `models`, delega las operaciones a `services` y construye respuestas HTTP. No debe consultar repositorios directamente ni contener reglas de negocio.

`main.py` espera incorporar los routers `paciente_controller`, `medico_controller`, `cita_controller` e `historial_controller`. Estos módulos deben añadirse al implementar los endpoints; este archivo README no los simula ni reemplaza.
