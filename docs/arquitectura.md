# Arquitectura

> Arquitectura seleccionada para **EntrenaYa** (Semana V) y su estado en la versión **v0.1.0**.

[← Volver al README](../README.md) · [Requisitos](requisitos.md) · [Modelos UML](modelos-uml.md)

## 1. Estilo arquitectónico

EntrenaYa usa una arquitectura **cliente-servidor por capas**. El **frontend** es un sitio estático (HTML, CSS y JavaScript) publicado en Netlify. El **backend** es Supabase, que aporta autenticación, API de datos, tiempo real y una base PostgreSQL con seguridad por fila (RLS). No existe un servidor propio que mantener.

```mermaid
flowchart TB
subgraph FRONTEND["FRONTEND · navegador, publicado en Netlify"]
UI["1. Presentación<br/>HTML · CSS · JavaScript"]
APP["2. Lógica de aplicación<br/>app.js · validación · sesión"]
SDK["Cliente Supabase JS"]
UI --> APP --> SDK
end
subgraph BACKEND["BACKEND · Supabase"]
SRV["3. Servicios<br/>Auth · API PostgREST · Realtime"]
RPC["4. Lógica de negocio<br/>funciones RPC en PostgreSQL"]
DB[("5. Datos<br/>PostgreSQL con RLS")]
SRV --> RPC --> DB
end
SDK -- "HTTPS + token JWT" --> SRV
SRV -. "WebSocket (Realtime)" .-> SDK
```

## 2. Capas y responsabilidades

| Capa | Parte | Responsabilidad | Tecnología | Estado |
|---|---|---|---|---|
| 1. Presentación | Frontend | Pantallas: Explorar, Perfil del entrenador, Reserva, Mis planes y Panel | HTML5, CSS3, JavaScript | Publicada |
| 2. Lógica de aplicación | Frontend | Controladores de pantalla (app.js), validación de formularios, estado de la sesión y acceso a los servicios con el cliente Supabase JS | JavaScript, Supabase JS | Publicada |
| 3. Servicios | Backend | Autenticación (correo y contraseña, Google), API de datos (PostgREST y llamadas RPC) y tiempo real (Realtime) | Supabase | Publicada |
| 3. Servicios (planificado) | Backend | Almacenamiento de fotos y certificados (RF-03) y función de avisos por correo con reintentos (RF-02) | Supabase Storage y Edge Function | En desarrollo |
| 4. Lógica de negocio | Backend | Reglas del negocio como funciones de la base de datos: reservar plan, reportar pago, confirmar o rechazar pago y calcular avance | Funciones RPC en PostgreSQL | Publicada |
| 5. Datos | Backend | Persistencia de usuarios, planes, reservas y pagos con seguridad por fila | PostgreSQL con RLS | Publicada |

## 3. Cómo se comunican frontend y backend

- **Solicitudes normales:** el navegador llama al backend por **HTTPS** con el cliente Supabase JS y envía el **token JWT** del usuario en cada petición.
- **Tiempo real:** para los mensajes (RF-01) el cliente mantiene un canal **WebSocket** con Realtime, que avisa cuando cambian los datos sin recargar la página.
- **Autenticación:** Supabase Auth entrega el token JWT tras el inicio de sesión con correo y contraseña o con Google (OAuth).
- **Seguridad:** el navegador no guarda claves secretas; solo usa la clave pública del proyecto y el token del usuario. Las políticas RLS deciden qué filas puede leer o escribir cada rol.

Ejemplo, reservar un plan:

```mermaid
sequenceDiagram
actor A as Atleta
participant UI as Interfaz web
participant SDK as Cliente Supabase JS
participant API as API (PostgREST y RPC)
participant DB as PostgreSQL con RLS
A->>UI: Pulsa Reservar plan
UI->>UI: Valida el formulario
UI->>SDK: reservar el plan elegido
SDK->>API: llamada RPC con el token JWT
API->>DB: ejecuta la función con la identidad del atleta
DB-->>API: reserva creada, esperando transferencia
API-->>SDK: respuesta correcta
SDK-->>UI: datos de la reserva
UI-->>A: muestra las instrucciones de transferencia
```

## 4. Decisión de arquitectura (ADR-01)

**Título:** Arquitectura cliente-servidor por capas sobre un backend gestionado (Supabase), sin microservicios.

**Estado:** Aceptada.

**Contexto:** EntrenaYa lo construye una sola persona, necesita publicarse pronto, proteger datos privados (mensajes, certificados, pagos) y funcionar bien en móviles dominicanos. No hay equipo para operar servidores.

**Decisión:** Usar un frontend estático en Netlify y Supabase como backend gestionado, con la lógica de negocio en funciones de la base de datos y la privacidad garantizada por RLS.

**Alternativas descartadas:**

- *Microservicios:* añaden despliegue, red y monitoreo que el tamaño del sistema no justifica.
- *Servidor propio (por ejemplo Node.js):* obliga a mantener servidor, autenticación y actualizaciones de seguridad.

**Consecuencias:**

- A favor: menos piezas que mantener, autenticación y tiempo real listos, y seguridad aplicada en la propia base de datos.
- En contra: dependencia de un proveedor (Supabase). Se reduce porque la base es PostgreSQL estándar y las reglas viven en SQL, que se puede llevar a otro servidor.

## 5. Riesgos técnicos de la arquitectura

| Riesgo | Efecto | Respuesta |
|---|---|---|
| Dependencia de Supabase | Un cambio de condiciones o una caída afectaría a todo el sistema | Usar PostgreSQL estándar, guardar el esquema como SQL y poder exportar los datos |
| Correo de avisos poco fiable (RF-02) | El entrenador tarda en confirmar pagos | Reintentos hasta 3 veces y aviso también en el panel |
| Certificados expuestos (RF-03) | Pérdida de privacidad del entrenador | Almacenamiento no público y acceso solo para el entrenador y el administrador |
| Pruebas de los nuevos flujos pendientes (T-09) | Errores sin detectar antes de publicar | Pruebas automatizadas antes de la siguiente versión |

## 6. Diagrama en PlantUML

<details>
<summary>Ver el código PlantUML del diagrama de arquitectura</summary>

```plantuml
@startuml
title Arquitectura inicial de EntrenaYa - Cliente-servidor por capas
skinparam shadowing false
skinparam defaultFontSize 13
skinparam componentStyle rectangle
skinparam package {
  BorderColor #2E6DA4
  FontColor #1F4E79
}
skinparam rectangle {
  BackgroundColor #EAF4FB
  BorderColor #2E6DA4
}
skinparam database {
  BackgroundColor #EAF4FB
  BorderColor #2E6DA4
}
skinparam cloud {
  BackgroundColor #FFFFFF
  BorderColor #7F7F7F
}
skinparam actorBorderColor #2E6DA4
skinparam rectangle<<planificado>> {
  BackgroundColor #FFF2CC
  BorderColor #BF9000
  BorderStyle dashed
}
skinparam ArrowColor #404040
skinparam nodesep 25
skinparam ranksep 45

actor "Atleta" as ATL
actor "Entrenador" as ENT
actor "Administrador" as ADM

package "FRONTEND (cliente) - navegador web, publicado en Netlify" as FE {
  package "1. Capa de presentación" as CP {
    rectangle "Interfaz web\nHTML5 · CSS3 · JavaScript\n(Explorar, Perfil, Reserva, Mis planes, Panel)" as UI
  }
  package "2. Capa de lógica de aplicación" as CL {
    rectangle "Controladores de pantalla (app.js)\nnavegación, validación de formularios,\nestado de la sesión" as APP
    rectangle "Cliente Supabase JS\n(acceso a los servicios)" as SDK
  }
}

package "BACKEND (servidor) - Supabase" as BE {
  package "3. Capa de servicios" as CS {
    rectangle "Almacenamiento\nfotos y certificados\n(RF-03)" <<planificado>> as ST
    rectangle "Tiempo real\nSupabase Realtime" as RT
    rectangle "API de datos\nPostgREST + llamadas RPC" as API
    rectangle "Autenticación\nSupabase Auth\n(correo y contraseña, Google)" as AUTH
    rectangle "Función de avisos\nEdge Function\n(RF-02)" <<planificado>> as EF
  }
  package "4. Capa de lógica de negocio" as CN {
    rectangle "Funciones de la base de datos (RPC)\nreservar plan, reportar pago,\nconfirmar o rechazar pago, calcular avance" as RPC
  }
  package "5. Capa de datos" as CD {
    database "PostgreSQL\ncon seguridad por fila (RLS)\nusuarios, planes, reservas, pagos" as DB
  }
}

cloud "Google\n(proveedor de identidad,\nsistema externo)" as GOO
cloud "Servicio de correo\n(sistema externo)" as MAIL

ATL --> UI : HTTPS
ENT --> UI : HTTPS
ADM --> UI : HTTPS
UI --> APP : eventos del usuario
APP --> SDK : solicitudes
SDK --> ST : subir archivos
SDK <--> RT : WebSocket
SDK --> API : HTTPS + JWT
SDK --> AUTH : inicio de sesión (token JWT)
AUTH -left-> GOO : OAuth
API --> RPC : ejecuta
RPC --> DB : lee y escribe
RT ..> DB : escucha cambios
DB .up.> EF : reserva o pago nuevo
EF -left-> MAIL : enviar correo
API -[hidden]down-> EF
EF -[hidden]down-> RPC
@enduml
```

</details>
