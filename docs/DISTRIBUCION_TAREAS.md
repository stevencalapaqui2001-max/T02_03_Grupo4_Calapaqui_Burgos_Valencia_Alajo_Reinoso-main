# Distribución de tareas del grupo – T02.03

La siguiente distribución es una **propuesta de organización** para que los cinco integrantes tengan actividades verificables. El documento de trabajo identifica expresamente a Pedro Vinicio Alajo como responsable de los servicios del backend y Swagger/OpenAPI; las demás asignaciones deben ser confirmadas por el grupo antes de considerarse definitivas.

| Integrante | Responsabilidad propuesta | Entregables verificables |
|---|---|---|
| **Jorge Sebastián Reinoso Reyes (Sebas)** | Configurar y documentar el repositorio; coordinar la distribución de tareas; definir la estructura y convenciones de las capas; apoyar la integración. | README, `.gitignore`, documentación de arquitectura, plan de trabajo, commits de organización e integración. |
| **Pedro Vinicio Alajo Huilcamaigua** | Implementación de endpoints, lógica de negocio y documentación Swagger/OpenAPI. Esta responsabilidad consta en el documento de avance del grupo. | Routers funcionales, servicios, documentación OpenAPI y evidencia de pruebas desde Swagger. |
| **Steven Mateo Calapaqui Rodríguez** | Desarrollo de modelos y esquemas de validación, coordinado con las reglas de negocio del sistema. | Modelos Pydantic para Paciente, Médico, Cita y Consulta; validaciones y pruebas asociadas. |
| **Alejandro Nicolás Valencia Pazmiño** | Desarrollo de repositorios y mecanismo de almacenamiento, manteniendo aislada la persistencia. | Repositorios para las entidades del sistema y pruebas de operaciones de datos. |
| **Jorge Andrés Burgos Galarza** | Pruebas de integración, verificación de requerimientos y apoyo en evidencias/documentación de uso responsable de IA. | Pruebas automatizadas, registro de resultados, evidencias y revisión de integración. |

## Reglas de seguimiento

1. Cada integrante debe trabajar en una rama propia o de su funcionalidad, evitando cambios simultáneos sobre el mismo archivo.
2. Cada tarea debe tener responsable, alcance, criterio de aceptación y evidencia de cierre.
3. Los cambios se proponen mediante Pull Request y son revisados por otro integrante.
4. El cierre de una tarea requiere comprobar que el código corresponde a la capa asignada y no duplica responsabilidades de otra capa.
5. La distribución final debe ajustarse a los acuerdos reales del grupo; esta tabla no sustituye la confirmación de los integrantes.

## Criterios mínimos de aceptación por capa

- **Models:** campos, tipos y validaciones coherentes con los requisitos del sistema.
- **Repositories:** operaciones de datos encapsuladas; sin lógica de presentación ni reglas de negocio.
- **Services:** reglas de negocio y manejo consistente de errores; sin declarar rutas HTTP.
- **Controllers:** rutas documentadas que delegan en servicios; sin acceso directo a repositorios.
- **Pruebas:** comprobar casos correctos, errores de validación y reglas de negocio relevantes.
