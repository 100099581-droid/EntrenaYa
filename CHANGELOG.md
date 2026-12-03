# Registro de cambios

Todos los cambios importantes de **EntrenaYa** se anotan aquí. El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y las versiones siguen el [versionado semántico](https://semver.org/lang/es/).

## [Sin publicar]

### En desarrollo

- Mensajería entre atleta y entrenador (RF-01): tareas T-03 y T-04.
- Avisos por correo con reintentos (RF-02): tarea T-05.
- Validación del motivo obligatorio al rechazar un pago (RF-06): tarea T-06, en revisión.

### Planificado

- Subida y verificación de certificaciones (RF-03): T-07.
- Registro de sesiones y avance del plan (RF-05): T-08.
- Pruebas automatizadas de los nuevos flujos: T-09.

## [0.1.0] - 2026-12-03

Primera versión controlada: congela el estado técnico y documental del sistema.

### Agregado

1. **Requisitos y trazabilidad.** [docs/requisitos.md](docs/requisitos.md) con seis requisitos funcionales, cinco no funcionales, cinco historias de usuario y la relación con los Issues y las tareas del tablero.
2. **Modelos UML y arquitectura.** [docs/modelos-uml.md](docs/modelos-uml.md) con los cinco diagramas en PlantUML y [docs/arquitectura.md](docs/arquitectura.md) con las cinco capas, la comunicación entre frontend y backend y la decisión ADR-01.
3. **Gestión y comunicación.** [docs/gestion-del-proyecto.md](docs/gestion-del-proyecto.md) con el método Scrumban, el control de versiones y el registro de riesgos, y [docs/comunicacion.md](docs/comunicacion.md) con los interesados y su matriz.

### Cambiado

4. **README renovado.** Ahora incluye objetivo, problema que resuelve, arquitectura seleccionada, organización del frontend y el backend, herramientas y estado actual.
5. **Seguimiento ajustado.** El tablero de GitHub Projects refleja el avance real y los Issues #1, #2, #3 y #5 quedan con la etiqueta *seguimiento*.

### Versionado

- Primera etiqueta y release **v0.1.0**, con la [nota técnica](docs/nota-tecnica-v0.1.0.md).

### Incluido desde antes (sitio publicado)

- Registro e inicio de sesión, perfil del entrenador y publicación de planes, búsqueda y filtrado de entrenadores, reserva de planes y pago por transferencia con confirmación.

[Sin publicar]: https://github.com/100099581-droid/EntrenaYa/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/100099581-droid/EntrenaYa/releases/tag/v0.1.0
