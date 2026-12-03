# Requisitos del sistema

> Especificación de requisitos de **EntrenaYa**, levantada en la Semana III de Ingeniería de Software I (UAPA) y vigente en la versión **v0.1.0**.

[← Volver al README](../README.md)

## 1. Alcance

EntrenaYa conecta a atletas con entrenadores personales en la República Dominicana. Este documento reúne los requisitos funcionales (RF), los requisitos no funcionales (RNF) y las historias de usuario (HU) que los convierten en trabajo concreto del tablero y de los Issues del repositorio.

## 2. Requisitos funcionales

| ID | Requisito | Prioridad | Criterio medible |
|---|---|---|---|
| RF-01 | Mensajería entre atleta y entrenador antes de comprar un plan | Alta | El entrenador ve el mensaje en su panel en 5 s o menos, sin recargar |
| RF-02 | Aviso al entrenador por correo y por el panel cuando reservan o reportan un pago | Alta | Correo en 2 min o menos con atleta, plan, monto en RD$ y referencia |
| RF-03 | Foto y certificaciones del entrenador, verificadas por el administrador | Alta | La insignia *Certificación verificada* aparece solo con un certificado aprobado |
| RF-04 | Primera sesión gratis ofrecida por el entrenador | Media | Una sola sesión gratis por atleta con cada entrenador |
| RF-05 | Registro de sesiones completadas y avance del plan | Media | 4 de 8 sesiones completadas muestran 50 % de avance |
| RF-06 | Confirmar o rechazar un pago con motivo obligatorio al rechazar | Alta | No se puede rechazar un pago sin escribir el motivo |

## 3. Requisitos no funcionales

| ID | Atributo | Requisito |
|---|---|---|
| RNF-01 | Seguridad y privacidad | Políticas RLS en la base de datos: solo los participantes leen una conversación y los certificados no son públicos |
| RNF-02 | Rendimiento | Las acciones responden en 5 s o menos; la pantalla Explorar con 60 entrenadores carga en 2 s o menos |
| RNF-03 | Adaptabilidad e idioma | Interfaz en español, precios en RD$ y pantallas desde 360 hasta 1280 px de ancho |
| RNF-04 | Accesibilidad | Contraste WCAG AA (4.5:1) y controles táctiles de al menos 24 px |
| RNF-05 | Confiabilidad | Hasta 3 reintentos en el envío de correos; disponibilidad objetivo del 99 % |

## 4. Historias de usuario

Cada historia nace de un hallazgo (H1 a H5) y vive como Issue con criterios de aceptación.

| HU | Historia | Hallazgo | Prioridad | Requisitos | Issue |
|---|---|---|---|---|---|
| HU-01 | Mensajes al entrenador antes de comprar un plan | H1 | Alta | RF-01, RNF-01, RNF-02 | [#1](https://github.com/100099581-droid/EntrenaYa/issues/1) |
| HU-02 | Aviso al entrenador cuando reservan o reportan un pago | H4 | Alta | RF-02, RF-06, RNF-05 | [#2](https://github.com/100099581-droid/EntrenaYa/issues/2) |
| HU-03 | Foto y certificaciones verificadas en el perfil del entrenador | H2 | Alta | RF-03, RNF-01 | [#3](https://github.com/100099581-droid/EntrenaYa/issues/3) |
| HU-04 | Sesión de prueba gratis | H3 | Media | RF-04, RNF-03 | [#4](https://github.com/100099581-droid/EntrenaYa/issues/4) |
| HU-05 | Registro del progreso del atleta | H5 | Media | RF-05, RNF-03, RNF-04 | [#5](https://github.com/100099581-droid/EntrenaYa/issues/5) |

## 5. Trazabilidad requisito → historia → tarea

| Requisito | Historia (Issue) | Tareas del tablero | Estado en v0.1.0 |
|---|---|---|---|
| RF-01 | HU-01 (#1) | T-03, T-04 | En progreso |
| RF-02 | HU-02 (#2) | T-03, T-05 | En progreso |
| RF-06 | HU-02 (#2) | T-06 | En revisión |
| RF-03 | HU-03 (#3) | T-03, T-07 | Por hacer |
| RF-05 | HU-05 (#5) | T-08 | Por hacer |
| RF-04 | HU-04 (#4) | Sin tarea todavía | Backlog (fuera de la etapa actual) |

Las pruebas automatizadas de los nuevos flujos (T-09) cubrirán todas las historias cuando estén implementadas.

## 6. Documentos relacionados

- [Modelos UML](modelos-uml.md)
- [Arquitectura](arquitectura.md)
- [Gestión del proyecto](gestion-del-proyecto.md)
