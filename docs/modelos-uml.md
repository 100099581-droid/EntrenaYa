# Modelos UML

> Modelado de los requisitos seleccionados de **EntrenaYa** (Semana IV). Los diagramas se mantienen como código **PlantUML** para poder versionarlos con Git; la versión dibujada está en [Visual Paradigm Online](https://online.visual-paradigm.com/community/share/entrenaya-modelado-uml-actividad-4--2s2s8l75l8).

[← Volver al README](../README.md) · [Requisitos](requisitos.md)

## Resumen

| Diagrama | Qué modela | Requisitos |
|---|---|---|
| Casos de uso | Quién usa el sistema y qué puede hacer | RF-01, RF-02, RF-03, RF-05, RF-06 |
| Clases | Entidades del dominio y sus relaciones | Todos |
| Secuencia | Cómo el entrenador verifica un pago reportado | RF-06, RF-02 |
| Colaboración | Los mismos mensajes del flujo principal, vistos como red de objetos | RF-06 |
| Actividades | Recorrido completo de contratar un plan: pago, verificación y seguimiento | RF-01, RF-02, RF-03, RF-05, RF-06 |

GitHub no dibuja PlantUML; para verlos, pega el código en [plantuml.com](https://www.plantuml.com/plantuml) o abre el enlace de Visual Paradigm. Para tener al menos un diagrama dibujado aquí mismo, la sección 3 repite el de secuencia en Mermaid.

## 1. Diagrama de casos de uso

```plantuml
@startuml
title Diagrama de casos de uso - EntrenaYa (RF-01, RF-02, RF-03, RF-05, RF-06)
left to right direction
skinparam packageStyle rectangle
skinparam shadowing false
skinparam usecase {
  BackgroundColor #EAF4FB
  BorderColor #2E6DA4
}
skinparam actorBorderColor #2E6DA4
skinparam rectangleBorderColor #2E6DA4

actor "Atleta" as A
actor "Entrenador" as E
actor "Administrador" as ADM
actor "Servicio de correo\n(sistema externo)" as MAIL

rectangle "Sistema EntrenaYa" {
  usecase "Reservar plan" as UCR
  usecase "Reportar pago\npor transferencia" as UCP
  usecase "Registrar sesión\ncompletada (RF-05)" as UC5
  usecase "Enviar mensaje\n(RF-01)" as UC1
  usecase "Verificar pago\n(RF-06)" as UC6
  usecase "Consultar avance\ndel atleta (RF-05)" as UC5B
  usecase "Subir foto y\ncertificaciones (RF-03)" as UC3
  usecase "Aprobar certificación\n(RF-03)" as UC3B
  usecase "Verificar sesión" as UCS
  usecase "Enviar aviso\n(RF-02)" as UC2
  usecase "Calcular avance\ndel plan" as UCAV
  usecase "Rechazar pago" as UC6R
  usecase "Registrar motivo\ndel rechazo" as UCM
}

A -- UCR
A -- UCP
A -- UC5
A -- UC1
E -- UC1
E -- UC6
E -- UC5B
E -- UC3
ADM -- UC3B

UCR ..> UCS : <<include>>
UC1 ..> UCS : <<include>>
UCR ..> UC2 : <<include>>
UCP ..> UC2 : <<include>>
UC5 ..> UCAV : <<include>>
UC5B ..> UCAV : <<include>>
UC6 ..> UC2 : <<include>>
UC6 ..> UCS : <<include>>
UC6 <.. UC6R : <<extend>>
UC6R ..> UCM : <<include>>
UC2 -- MAIL
@enduml
```

## 2. Diagrama de clases

```plantuml
@startuml
title Diagrama de clases - EntrenaYa
skinparam classAttributeIconSize 0
skinparam shadowing false
skinparam class {
  BackgroundColor #EAF4FB
  BorderColor #2E6DA4
  HeaderBackgroundColor #CFE3F5
}
hide empty members

abstract class Usuario {
  - id: UUID
  - nombre: String
  - correo: String
  + iniciarSesion(correo, clave): boolean
  + enviarMensaje(destino: Usuario, texto: String): Mensaje
}
class Atleta {
  - objetivo: String
  + reservarPlan(plan: PlanEntrenamiento): Reserva
  + reportarPago(reserva: Reserva, referencia: String): Pago
  + registrarSesion(reserva: Reserva): RegistroSesion
}
class Entrenador {
  - especialidad: String
  - fotoUrl: String
  - cuentaBancaria: String
  + subirCertificacion(archivo: String): Certificacion
  + confirmarPago(pago: Pago): void
  + rechazarPago(pago: Pago, motivo: String): void
  + consultarAvance(reserva: Reserva): int
}
class Administrador {
  + aprobarCertificacion(c: Certificacion): void
  + rechazarCertificacion(c: Certificacion): void
}
class Certificacion {
  - nombre: String
  - archivoUrl: String
  - verificada: boolean
  + marcarVerificada(): void
}
class Mensaje {
  - texto: String
  - fechaEnvio: DateTime
  - leido: boolean
  + enviar(): void
  + marcarLeido(): void
}
class PlanEntrenamiento {
  - titulo: String
  - precio: decimal
  - sesionesTotales: int
  + publicar(): void
}
class Reserva {
  - fecha: DateTime
  - estado: EstadoReserva
  + activar(): void
  + calcularAvance(): int
}
class Pago {
  - monto: decimal
  - referencia: String
  - estado: EstadoPago
  - motivoRechazo: String
  + confirmar(): void
  + rechazar(motivo: String): void
}
class RegistroSesion {
  - numeroSesion: int
  - fecha: Date
  + registrar(): void
}
class Notificacion {
  - tipo: String
  - canal: String
  - enviada: boolean
  + enviar(): void
  + reintentar(): void
}
enum EstadoReserva <<enumeration>> {
  ESPERANDO_TRANSFERENCIA
  PAGO_REPORTADO
  ACTIVO
  RECHAZADO
  CANCELADO
  COMPLETADO
}
enum EstadoPago <<enumeration>> {
  REPORTADO
  CONFIRMADO
  RECHAZADO
}

Usuario <|-- Atleta
Usuario <|-- Entrenador
Usuario <|-- Administrador
Usuario "1" -- "0..*" Mensaje : envía >
Usuario "1" -- "0..*" Notificacion : recibe >
Entrenador "1" *-- "0..*" Certificacion : tiene >
Administrador "1" -- "0..*" Certificacion : revisa >
Entrenador "1" *-- "0..*" PlanEntrenamiento : publica >
Atleta "1" -- "0..*" Reserva : realiza >
PlanEntrenamiento "1" -- "0..*" Reserva : se reserva en >
Reserva "1" *-- "0..*" Pago : tiene >
Reserva "1" *-- "0..*" RegistroSesion : registra >
Pago ..> Notificacion : genera
Reserva ..> EstadoReserva
Pago ..> EstadoPago
@enduml
```

## 3. Diagrama de secuencia: verificar el pago reportado

Antes de este flujo, al reportar el atleta la referencia, el sistema ya avisó al entrenador por correo y en su panel (RF-02). Si el entrenador rechaza el pago, el motivo es obligatorio (RF-06).

```mermaid
sequenceDiagram
actor EN as Entrenador
participant UI as PanelEntrenador
participant MOD as PagoController
participant LOG as ServicioPagos
participant BD as PostgreSQL
EN->>UI: 1 abrirPagosPorVerificar()
UI->>MOD: 2 listarPagosReportados(token)
MOD->>LOG: 3 obtenerPagosReportados(token)
LOG->>BD: 5 consultarPagos(idEntrenador, REPORTADO)
BD-->>LOG: 6 atleta, plan, monto RD$, referencia
LOG-->>MOD: 7 lista de pagos
MOD-->>UI: 8 mostrarPagos(lista)
alt la transferencia llegó a la cuenta
EN->>UI: 9 confirmarPago(idPago)
UI->>MOD: 10 confirmarPago(idPago)
MOD->>LOG: 11 confirmarPago(idPago)
LOG->>BD: 12 pago CONFIRMADO y reserva ACTIVO
LOG->>BD: 13 crearNotificacion(idAtleta, Plan activo)
LOG-->>UI: 15 mostrar Plan activo
else la transferencia no llegó
EN->>UI: 9a rechazarPago(idPago, motivo)
UI->>MOD: 10a rechazarPago(idPago, motivo)
MOD->>LOG: 11a rechazarPago(idPago, motivo)
alt motivo vacío
LOG-->>UI: 12a error: el motivo es obligatorio
else motivo indicado
LOG->>BD: 12b pago RECHAZADO con motivo
LOG->>BD: 13b crearNotificacion(idAtleta, motivo)
LOG-->>UI: 15b mostrar Pago rechazado
end
end
```

Código PlantUML del mismo diagrama:

```plantuml
@startuml
title Diagrama de secuencia - Verificar el pago reportado (RF-06 y RF-02)
skinparam shadowing false
hide footbox
skinparam sequenceMessageAlign left
skinparam responseMessageBelowArrow true
skinparam participant {
  BackgroundColor #EAF4FB
  BorderColor #2E6DA4
}
skinparam sequence {
  LifeLineBorderColor #2E6DA4
  GroupBorderColor #2E6DA4
  GroupBackgroundColor #F4F9FD
}

actor "Entrenador\n(usuario)" as EN
boundary "Interfaz web\n(PanelEntrenador)" as UI
control "Módulo de pagos\n(PagoController)" as MOD
participant "Lógica del sistema\n(ServicioPagos)" as LOG
database "Datos\n(BD PostgreSQL)" as BD

note over EN, UI : Antes, al reportar el atleta la referencia,\nel sistema avisó al entrenador por correo y en su panel (RF-02).

EN -> UI : 1: abrirPagosPorVerificar()
activate UI
UI -> MOD : 2: listarPagosReportados(token)
activate MOD
MOD -> LOG : 3: obtenerPagosReportados(token)
activate LOG
LOG -> LOG : 4: verificarSesion(token)
LOG -> BD : 5: consultarPagos(idEntrenador, REPORTADO)
activate BD
BD --> LOG : 6: atleta, plan, monto RD$, referencia
deactivate BD
LOG --> MOD : 7: lista de pagos
MOD --> UI : 8: mostrarPagos(lista)

alt la transferencia llegó a la cuenta
  EN -> UI : 9: confirmarPago(idPago)
  UI -> MOD : 10: confirmarPago(idPago)
  MOD -> LOG : 11: confirmarPago(idPago)
  LOG -> BD : 12: actualizar(pago CONFIRMADO, reserva ACTIVO)
  LOG -> BD : 13: crearNotificacion(idAtleta, "Plan activo")
  LOG --> MOD : 14: plan activado
  MOD --> UI : 15: mostrarEstado("Plan activo")
else la transferencia no llegó
  EN -> UI : 9a: rechazarPago(idPago, motivo)
  UI -> MOD : 10a: rechazarPago(idPago, motivo)
  MOD -> LOG : 11a: rechazarPago(idPago, motivo)
  alt motivo vacío
    LOG --> MOD : 12a: error: el motivo es obligatorio
    MOD --> UI : 13a: mostrarError("Escribe el motivo")
  else motivo indicado
    LOG -> BD : 12b: actualizar(pago RECHAZADO, motivo)
    LOG -> BD : 13b: crearNotificacion(idAtleta, motivo)
    LOG --> MOD : 14b: pago rechazado
    MOD --> UI : 15b: mostrarEstado("Pago rechazado")
  end
end
deactivate LOG
deactivate MOD
deactivate UI
@enduml
```

## 4. Diagrama de colaboración

Flujo principal (el entrenador confirma el pago). La numeración coincide con el diagrama de secuencia.

```plantuml
@startuml
title Diagrama de colaboración (comunicación) - Verificar el pago reportado (RF-06)
caption Flujo principal: el entrenador confirma el pago. La numeración coincide con el diagrama de secuencia.
skinparam shadowing false
skinparam rectangle {
  BackgroundColor #EAF4FB
  BorderColor #2E6DA4
}
skinparam database {
  BackgroundColor #EAF4FB
  BorderColor #2E6DA4
}
skinparam actorBorderColor #2E6DA4

actor "Entrenador" as EN
rectangle "<<boundary>>\n:PanelEntrenador" as UI
rectangle "<<control>>\n:PagoController" as MOD
rectangle ":ServicioPagos" as LOG
database ":BD PostgreSQL" as BD

EN -- UI : ↓ 1: abrirPagosPorVerificar()\l↓ 9: confirmarPago(idPago)\l
UI -- MOD : ↓ 2: listarPagosReportados(token)\l↑ 8: mostrarPagos(lista)\l↓ 10: confirmarPago(idPago)\l↑ 15: mostrarEstado(«Plan activo»)\l
MOD -- LOG : ↓ 3: obtenerPagosReportados(token)\l↑ 7: lista de pagos\l↓ 11: confirmarPago(idPago)\l↑ 14: plan activado\l
LOG -- BD : ↓ 5: consultarPagos(idEntrenador, REPORTADO)\l↑ 6: atleta, plan, monto RD$, referencia\l↓ 12: actualizar(pago CONFIRMADO, reserva ACTIVO)\l↓ 13: crearNotificacion(idAtleta, «Plan activo»)\l
LOG -- LOG : 4: verificarSesion(token)
@enduml
```

## 5. Diagrama de actividades

```plantuml
@startuml
title Diagrama de actividades - Contratar un plan: pago, verificación y seguimiento
skinparam shadowing false
skinparam activity {
  BackgroundColor #EAF4FB
  BorderColor #2E6DA4
  DiamondBackgroundColor #FFF6DB
  DiamondBorderColor #C9A227
}
skinparam swimlane {
  BorderColor #2E6DA4
  TitleFontStyle bold
}

|Atleta|
|Sistema EntrenaYa|
|Entrenador|
|Atleta|
start
:Ver el perfil del entrenador\n(foto y certificaciones, RF-03);
if (¿Tiene dudas sobre el plan?) then (sí)
  :Enviar mensaje al\nentrenador (RF-01);
  |Entrenador|
  :Responder el mensaje;
  |Atleta|
else (no)
endif
:Reservar el plan;
|Sistema EntrenaYa|
:Crear la reserva y avisar\nal entrenador (RF-02);
|Atleta|
repeat
  :Transferir y reportar\nla referencia;
  |Sistema EntrenaYa|
  :Registrar el pago\n(estado: Pago reportado);
  :Avisar al entrenador por\ncorreo y en su panel (RF-02);
  |Entrenador|
  :Revisar su cuenta bancaria;
  if (¿Recibió la transferencia?) then (sí)
    :Confirmar el pago (RF-06);
  else (no)
    repeat
      :Escribir el motivo del rechazo\n(obligatorio);
    repeat while (¿El motivo está vacío?) is (sí) not (no)
    |Sistema EntrenaYa|
    :Marcar «Pago rechazado»\ny avisar al atleta;
  endif
|Atleta|
repeat while (¿Pago rechazado y el atleta\nvuelve a reportarlo?) is (sí) not (no)
|Sistema EntrenaYa|
if (¿Pago confirmado?) then (no)
  :Cancelar la reserva;
  stop
else (sí)
  :Activar el plan y avisar\nal atleta;
endif
repeat
  |Atleta|
  :Completar y marcar una\nsesión (RF-05);
  |Sistema EntrenaYa|
  :Calcular el avance\n(sesiones hechas / total);
repeat while (¿Quedan sesiones del plan?) is (sí) not (no)
:Marcar el plan como completado;
|Atleta|
:Plan terminado;
stop
@enduml
```
