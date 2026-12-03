# Gestión del proyecto

> Cómo se organiza, se controla y se versiona el trabajo de **EntrenaYa**. Estado a la versión **v0.1.0**.

[← Volver al README](../README.md) · [Tablero del proyecto](https://github.com/users/100099581-droid/projects/1) · [Issues](https://github.com/100099581-droid/EntrenaYa/issues)

## 1. Método de trabajo

El proyecto sigue **Scrumban**: las tareas fluyen por un tablero Kanban con límites claros y las prioridades se revisan al terminar cada etapa. Las historias de usuario viven como **Issues** y se enlazan al tablero de **GitHub Projects**.

| Columna | Significado |
|---|---|
| Backlog | Idea o historia aceptada que todavía no se planifica |
| Por hacer | Planificada para la etapa actual |
| En progreso | Se está construyendo |
| En revisión | Terminada y pendiente de validar |
| Finalizado | Entregada y verificada |

Cada tarjeta tiene **Prioridad** (Alta, Media o Baja), **Responsable** (rol), **Tipo de tarea** y **Fecha estimada**. Como el proyecto lo desarrolla una sola persona, los roles (analista, arquitecto, desarrollador frontend o backend, tester, documentación) son sombreros que se alternan.

## 2. Estado del tablero en v0.1.0

### Funcionalidades base (ya publicadas)

| Tarjeta | Estado |
|---|---|
| Registro e inicio de sesión de usuarios | Finalizado |
| Diseño del modelo de base de datos | Finalizado |
| Perfil de entrenador y publicación de planes | Finalizado |
| Búsqueda y filtrado de entrenadores | Finalizado |
| Pago por transferencia y confirmación | Finalizado |
| Documentación de requisitos iniciales | Finalizado |

### Historias de usuario

| Historia | Issue | Estado |
|---|---|---|
| HU-01 Mensajes al entrenador antes de comprar un plan | [#1](https://github.com/100099581-droid/EntrenaYa/issues/1) | En progreso |
| HU-02 Aviso al entrenador cuando reservan o reportan un pago | [#2](https://github.com/100099581-droid/EntrenaYa/issues/2) | En progreso |
| HU-03 Foto y certificaciones verificadas | [#3](https://github.com/100099581-droid/EntrenaYa/issues/3) | Por hacer |
| HU-04 Sesión de prueba gratis | [#4](https://github.com/100099581-droid/EntrenaYa/issues/4) | Backlog |
| HU-05 Registro del progreso del atleta | [#5](https://github.com/100099581-droid/EntrenaYa/issues/5) | Por hacer |

### Tareas técnicas

| Tarea | Prioridad | Fecha estimada | Estado |
|---|---|---|---|
| T-01 Modelado UML de los requisitos seleccionados | Alta | 25 nov 2026 | Finalizado |
| T-02 Definición de arquitectura inicial | Alta | 26 nov 2026 | Finalizado |
| T-03 Tablas para mensajes, avisos y certificaciones (RF-01, RF-02, RF-03) | Alta | 10 dic 2026 | En progreso |
| T-04 Interfaz de mensajería en el perfil del entrenador y Mis planes (RF-01) | Alta | 12 dic 2026 | En progreso |
| T-05 Función de avisos por correo con reintentos (RF-02) | Alta | 15 dic 2026 | En progreso |
| T-06 Validación del motivo obligatorio al rechazar un pago (RF-06) | Alta | 5 dic 2026 | En revisión |
| T-07 Subida y verificación de certificaciones del entrenador (RF-03) | Alta | 18 dic 2026 | Por hacer |
| T-08 Registro de sesiones y cálculo del avance del plan (RF-05) | Media | 22 dic 2026 | Por hacer |
| T-09 Pruebas automatizadas de los nuevos flujos | Media | 8 ene 2027 | Backlog |
| T-10 Documentación técnica y actualización del README | Baja | 12 ene 2027 | Finalizado |

## 3. Control de versiones

| Aspecto | Regla |
|---|---|
| Rama estable | **main** siempre contiene una versión que funciona y está documentada |
| Cambios | Cada cambio se hace en una rama corta (por ejemplo cierre-tecnico-v0.1.0) y entra a main por **pull request** |
| Mensajes de commit | En español, con prefijo de tipo: docs, feat, fix o chore |
| Versiones | Numeración semántica **vMAYOR.MENOR.PARCHE**; mientras el sistema esté en construcción se usa v0.x |
| Publicación | Cada versión se marca con una etiqueta (tag) y una **release** en GitHub con su nota técnica |
| Seguimiento | Los Issues con la etiqueta *seguimiento* son los que se revisan al cerrar cada etapa |

Historial de versiones en [CHANGELOG.md](../CHANGELOG.md) y nota de la versión actual en [nota-tecnica-v0.1.0.md](nota-tecnica-v0.1.0.md).

## 4. Riesgos del proyecto

| ID | Riesgo | Probabilidad | Impacto | Respuesta |
|---|---|---|---|---|
| R-01 | Más funcionalidades que tiempo disponible | Alta | Alta | Priorizar las historias de prioridad Alta (HU-01, HU-02, HU-03) y dejar HU-04 en el backlog |
| R-02 | Dependencia de Supabase | Media | Alta | PostgreSQL estándar, esquema guardado como SQL y datos exportables |
| R-03 | Los avisos por correo fallan o tardan (RF-02) | Media | Alta | Reintentos hasta 3 veces y aviso también en el panel |
| R-04 | Fuga de certificados o mensajes privados | Baja | Alta | Políticas RLS y almacenamiento no público |
| R-05 | Nuevos flujos sin pruebas automatizadas | Media | Media | T-09 antes de la próxima versión |
| R-06 | Una sola persona desarrolla todo | Media | Media | Documentar cada decisión y mantener el repositorio como única fuente de verdad |

## 5. Issues en seguimiento

Al cierre de la versión v0.1.0 se dan seguimiento a cuatro Issues con la etiqueta *seguimiento*: [#1](https://github.com/100099581-droid/EntrenaYa/issues/1) (mensajería), [#2](https://github.com/100099581-droid/EntrenaYa/issues/2) (avisos y pagos), [#3](https://github.com/100099581-droid/EntrenaYa/issues/3) (certificaciones) y [#5](https://github.com/100099581-droid/EntrenaYa/issues/5) (avance del atleta). El Issue [#4](https://github.com/100099581-droid/EntrenaYa/issues/4) queda en el backlog por tener prioridad Media y no entrar en la etapa actual.
