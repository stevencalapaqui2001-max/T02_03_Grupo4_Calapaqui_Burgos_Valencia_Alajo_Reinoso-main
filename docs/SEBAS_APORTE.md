# Aporte de Sebas: configuración, organización y arquitectura

**Responsable:** Jorge Sebastián Reinoso Reyes (Sebas)  
**Tarea:** T02.03 – Construcción de aplicación de software.

## Objetivo de la responsabilidad

Preparar la organización del repositorio y la estructura base del backend para que los integrantes puedan desarrollar e integrar sus módulos de forma colaborativa, manteniendo la arquitectura modelo/repositorio/servicio/controlador solicitada en la Figura 1 de la guía.

## Actividades realizadas en este aporte

1. **Estructura del repositorio:** se documenta la organización de carpetas `models/`, `repositories/`, `services/` y `controllers/`, junto con `main.py`, `docs/` y los archivos de configuración del proyecto.
2. **Convenciones de colaboración:** se establece una pauta de ramas, commits y revisión mediante Pull Requests. Se incluye un `.gitignore` para evitar subir entornos virtuales, cachés, secretos y archivos locales.
3. **Distribución de tareas:** se documenta una propuesta de responsables y entregables para los cinco integrantes. La propuesta debe ser confirmada por el grupo y reflejarse en Issues, Pull Requests y commits reales.
4. **Separación por capas:** se describe la responsabilidad de cada capa y las dependencias permitidas para evitar que los controladores accedan directamente al almacenamiento o que los repositorios contengan reglas de negocio.
5. **Integración:** se identifican los routers que `main.py` espera incluir: pacientes, médicos, citas e historial clínico. Su implementación funcional se integra con el responsable de endpoints.

## Responsabilidad de cada capa

| Capa | Ubicación | Responsabilidad | No debe hacer |
|---|---|---|---|
| Modelo | `models/` | Representar entidades y esquemas; validar tipos, formatos y restricciones de datos. | Gestionar peticiones HTTP o conectarse directamente a la API. |
| Repositorio | `repositories/` | Encapsular altas, consultas, cambios y eliminaciones de datos. | Implementar el flujo HTTP o decidir reglas de negocio propias del servicio. |
| Servicio | `services/` | Aplicar reglas de negocio, coordinar operaciones y manejar excepciones del dominio. | Declarar endpoints ni depender de `Request`/`Response` como parte de la lógica central. |
| Controlador | `controllers/` | Publicar rutas REST, recibir parámetros/cuerpos, llamar al servicio y devolver códigos/respuestas HTTP. | Acceder directamente a los repositorios o concentrar reglas de negocio. |

## Flujo de una operación

Ejemplo: registrar un paciente.

1. El cliente envía `POST /pacientes`.
2. El controlador recibe la petición y valida el cuerpo con el esquema correspondiente.
3. El controlador invoca el método de registro de `PacienteService`.
4. El servicio aplica reglas de negocio, por ejemplo comprobar que la cédula no esté registrada.
5. El servicio utiliza `PacienteRepository` para consultar y guardar los datos.
6. El controlador transforma el resultado en la respuesta HTTP documentada por OpenAPI.

## Verificación pendiente antes de cerrar la tarea

- Confirmar la distribución propuesta con todos los integrantes.
- Comprobar que cada integrante tenga una tarea rastreable en GitHub y aporte commits o Pull Requests relacionados.
- Integrar los módulos de controladores que importa `main.py`.
- Verificar la ejecución con `uvicorn main:app --reload` y revisar `http://localhost:8000/docs`.
- Ejecutar las pruebas automáticas del proyecto cuando estén incorporadas.

## Evidencia de contribución

Este documento describe la responsabilidad y la estructura propuesta. Para demostrar participación individual en la rúbrica, registrar la contribución mediante commits y/o Pull Requests realizados desde la cuenta personal de GitHub. No declarar como implementados los módulos funcionales hasta que existan y hayan sido probados en el repositorio.
