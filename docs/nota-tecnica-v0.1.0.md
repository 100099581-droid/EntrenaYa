# Nota técnica de la versión v0.1.0

| Dato | Valor |
|---|---|
| Sistema | EntrenaYa |
| Versión | **v0.1.0** (versión inicial controlada) |
| Fecha | 3 de diciembre de 2026 |
| Rama | main |
| Cambios integrados por | [Pull request #6](https://github.com/100099581-droid/EntrenaYa/pull/6) |
| Sitio publicado | https://0entrenaya0.netlify.app |

[← Volver al README](../README.md) · [CHANGELOG](../CHANGELOG.md)

## 1. Qué contiene esta versión

- **Sistema publicado:** el sitio en Netlify con registro e inicio de sesión, perfil del entrenador y publicación de planes, búsqueda y filtrado de entrenadores, reserva de planes y pago por transferencia con confirmación.
- **Evidencias técnicas en el repositorio:** [requisitos](requisitos.md), [modelos UML](modelos-uml.md), [arquitectura](arquitectura.md), [gestión del proyecto](gestion-del-proyecto.md) y [comunicación con interesados](comunicacion.md).
- **README** renovado con objetivo, problema que resuelve, arquitectura, organización frontend y backend, herramientas y estado actual.
- **Seguimiento:** tablero de GitHub Projects al día y cuatro Issues con la etiqueta *seguimiento* (#1, #2, #3 y #5).

## 2. Cambios controlados

Todos los cambios de esta versión entraron por una rama (cierre-tecnico-v0.1.0), con un commit por documento y un pull request que los agrupa. Después de fusionar a main se creó la etiqueta **v0.1.0** y su release. No se tocó el código del sitio publicado: esta versión congela el estado técnico y documental.

## 3. Pendiente

| Elemento | Estado | Nota |
|---|---|---|
| HU-01 Mensajería (RF-01) | En progreso | Depende de T-03 y T-04 |
| HU-02 Avisos y pagos (RF-02, RF-06) | En progreso | T-05 en desarrollo y T-06 en revisión |
| HU-03 Certificaciones (RF-03) | Por hacer | T-07, depende de T-03 |
| HU-05 Avance del atleta (RF-05) | Por hacer | T-08 |
| HU-04 Sesión de prueba gratis (RF-04) | Backlog | Fuera de la etapa actual |
| Pruebas automatizadas de los nuevos flujos | Backlog | T-09 |

## 4. Riesgos abiertos

Los riesgos R-01 a R-06 están en [gestión del proyecto](gestion-del-proyecto.md#4-riesgos-del-proyecto). Los más urgentes son el tiempo disponible frente al alcance (R-01) y la fiabilidad de los avisos por correo (R-03).

## 5. Próximo paso técnico

Terminar **T-03: tablas para mensajes, avisos y certificaciones** (fecha estimada: 10 de diciembre de 2026). Es el primer paso porque de esa estructura de datos dependen T-04 (interfaz de mensajería), T-05 (avisos por correo) y T-07 (certificaciones). En paralelo, cerrar la revisión de T-06 (motivo obligatorio al rechazar un pago, fecha estimada 5 de diciembre).
