# Sistema de Gestión de Citas Médicas

Backend de la Tarea T02.03 de Ingeniería de Software. La API está desarrollada con **FastAPI** y documenta sus servicios mediante OpenAPI/Swagger.

## Requisitos

- Python 3.10 o superior.
- pip.

## Instalación y ejecución

```bash
python -m venv .venv

# Windows PowerShell
.venv\Scripts\Activate.ps1

# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt
uvicorn main:app --reload
```

La documentación interactiva se encuentra en `http://localhost:8000/docs` y la documentación alternativa en `http://localhost:8000/redoc`.

## Arquitectura

El backend se organiza en cuatro capas, de acuerdo con la Figura 1 de la guía T02.03:

```text
models/          Modelos y validaciones de datos
repositories/    Acceso y persistencia de datos
services/        Reglas de negocio y coordinación de operaciones
controllers/     Rutas HTTP y adaptación de solicitudes/respuestas
main.py          Creación de FastAPI e inclusión de routers
```

Flujo principal: **Cliente HTTP → Controller → Service → Repository → datos**. Los modelos se utilizan para validar y representar la información intercambiada entre las capas.

- **Models:** define las entidades y esquemas Pydantic (por ejemplo, Paciente, Médico, Cita y Consulta).
- **Repositories:** concentra las operaciones de almacenamiento y consulta. La capa de servicio no debe manipular directamente el mecanismo de persistencia.
- **Services:** implementa las reglas de negocio y coordina los repositorios. No debe depender de objetos HTTP ni contener rutas.
- **Controllers:** declara los endpoints, valida/recibe la petición, invoca los servicios y devuelve respuestas HTTP. No debe contener reglas de negocio ni acceder directamente a los repositorios.

> Estado de integración: `main.py` ya importa `paciente_controller`, `medico_controller`, `cita_controller` e `historial_controller` desde `controllers`. En el árbol revisado de la rama `main` esos módulos aún no estaban presentes; deben incorporarse al integrar los endpoints. Los archivos `__init__.py` y los README de las capas de este aporte establecen la estructura, no sustituyen los módulos funcionales.

## Distribución y seguimiento

La distribución de responsables, entregables y criterios de verificación se documenta en [`docs/DISTRIBUCION_TAREAS.md`](docs/DISTRIBUCION_TAREAS.md). El aporte asignado a Sebas se detalla en [`docs/SEBAS_APORTE.md`](docs/SEBAS_APORTE.md).

## Integrantes

- Steven Mateo Calapaqui Rodríguez
- Alejandro Nicolás Valencia Pazmiño
- Pedro Vinicio Alajo Huilcamaigua
- Jorge Sebastián Reinoso Reyes
- Jorge Andrés Burgos Galarza

## Convenciones de colaboración

- Crear una rama por tarea: `feature/<modulo>-<descripcion>`.
- Usar commits descriptivos, por ejemplo: `docs: documentar arquitectura por capas`.
- Abrir un Pull Request hacia `main` y solicitar revisión de otro integrante.
- No integrar cambios que rompan la ejecución de la API o las pruebas.
- No subir `.env`, contraseñas, tokens, entornos virtuales ni archivos temporales.

Ver [`CONTRIBUTING.md`](CONTRIBUTING.md) para el flujo de trabajo.
