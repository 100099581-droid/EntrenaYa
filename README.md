<div align="center">

# 🏋️ EntrenaYa

### Encuentra al entrenador que te lleva al siguiente nivel

Plataforma web que conecta **atletas** con **entrenadores personales** en República Dominicana.
Los entrenadores publican sus planes con su propio precio y los atletas los contratan pagando por transferencia en **RD$**.

[![Sitio en línea](https://img.shields.io/badge/🌐_Sitio-en_línea-1E40AF?style=for-the-badge)](https://0entrenaya0.netlify.app)
[![Tablero](https://img.shields.io/badge/📋_Tablero-GitHub_Projects-0F1D4A?style=for-the-badge)](https://github.com/users/100099581-droid/projects/1)
[![Issues](https://img.shields.io/github/issues/100099581-droid/EntrenaYa?style=for-the-badge&label=Issues&color=F28C00)](https://github.com/100099581-droid/EntrenaYa/issues)
[![Versión](https://img.shields.io/github/v/release/100099581-droid/EntrenaYa?style=for-the-badge&label=Versión&color=0F1D4A)](https://github.com/100099581-droid/EntrenaYa/releases)

![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?logo=supabase&logoColor=white)
![Netlify](https://img.shields.io/badge/Hosting-Netlify-00C7B7?logo=netlify&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2022-F7DF1E?logo=javascript&logoColor=black)
![Playwright](https://img.shields.io/badge/Pruebas-Playwright-2EAD33?logo=playwright&logoColor=white)
![Idioma](https://img.shields.io/badge/Idioma-Español-C8102E)
![Moneda](https://img.shields.io/badge/Moneda-RD%24-002D62)

</div>

---

## 📌 Tabla de contenido

- [Sobre el proyecto](#-sobre-el-proyecto)
- [Funcionalidades](#-funcionalidades)
- [Cómo funciona una reserva](#-cómo-funciona-una-reserva)
- [Arquitectura seleccionada](#-arquitectura-seleccionada)
- [Organización del frontend y el backend](#-organización-del-frontend-y-el-backend)
- [Herramientas utilizadas](#-herramientas-utilizadas)
- [Estado actual](#-estado-actual)
- [Seguridad y privacidad](#-seguridad-y-privacidad)
- [Calidad y pruebas](#-calidad-y-pruebas)
- [Hoja de ruta](#-hoja-de-ruta)
- [Gestión del proyecto y versiones](#-gestión-del-proyecto-y-versiones)
- [Documentación técnica](#-documentación-técnica)
- [Autor](#-autor)

---

## 💡 Sobre el proyecto

**EntrenaYa** es un sistema web que reúne en un solo lugar a quienes buscan un entrenador personal y a quienes ofrecen sus servicios.

### 🎯 Objetivo

Facilitar que los **atletas** encuentren, comparen y contraten entrenadores personales en República Dominicana, y que los **entrenadores** publiquen sus planes y cobren directo en su cuenta, con un proceso claro, seguro y en español.

### 🧩 Problema que resuelve

Encontrar un buen entrenador suele depender de recomendaciones, y comparar precios, especialidades y opiniones es difícil. Además, el pago por transferencia se hace por fuera y el entrenador debe revisar su cuenta, sin un registro ordenado de quién pagó qué plan. EntrenaYa resuelve esto así:

- 🔎 Los **atletas** comparan entrenadores por especialidad, ciudad, modalidad, precio y calificación.
- 💼 Los **entrenadores** crean su perfil, publican sus planes y reciben pagos directo en su cuenta, sin intermediarios.
- 🧾 Cada reserva queda registrada con su estado (esperando transferencia, pago reportado, plan activo) y el pago se confirma o se rechaza dentro del sistema.
- 🇩🇴 Pensado para el medio local: **español**, precios en **RD$** y pago por **transferencia bancaria**.

---

## ✨ Funcionalidades

| 🏃 Atleta | 🧑‍🏫 Entrenador | 🛡️ Administrador |
|---|---|---|
| Explorar entrenadores con filtros y orden | Perfil con especialidades, ciudad y modalidad | Panel con estadísticas generales |
| Ver planes, precio por sesión y reseñas | Publicar, editar y eliminar planes (hasta 12) | Cargar y quitar entrenadores de ejemplo |
| Reservar un plan y ver la cuenta para transferir | Recibir reservas en su panel | Probar el flujo completo de punta a punta |
| Reportar la referencia de la transferencia | Confirmar el pago o indicar que no llegó | |
| Seguir el plan activo («Semana 4 de 8») | Ver ingresos, planes activos e historial | |
| Calificar el plan de 1 a 5 estrellas | | |

**Además:** cuentas con correo y contraseña o con **Google**, recuperación de contraseña, tema **claro y oscuro**, y diseño adaptable a **móvil y escritorio**.

---

## 🔄 Cómo funciona una reserva

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Esperando: El atleta reserva un plan
    Esperando: ⏳ Esperando transferencia
    Reportado: 📨 Pago reportado
    Activo: ✅ Plan activo
    Completado: 🏁 Plan completado
    Rechazado: ❌ Pago rechazado
    Cancelado: 🚫 Cancelado

    Esperando --> Reportado: Reporta la referencia
    Esperando --> Cancelado: El atleta cancela
    Esperando --> Activo: El entrenador confirma
    Reportado --> Activo: El entrenador confirma
    Reportado --> Rechazado: «No lo recibí» + motivo
    Activo --> Completado: Termina el plan
    Completado --> [*]: Reseña ⭐
```

> 💡 La reserva guarda el **precio y el nombre del plan del momento de la compra**, así que editar o borrar un plan después no altera las reservas ya hechas.

---

## 🏛️ Arquitectura seleccionada

EntrenaYa usa una arquitectura **cliente-servidor por capas** con un **backend gestionado (Supabase)**. Se descartaron los microservicios y un servidor propio porque el sistema lo construye una sola persona y necesita publicarse pronto (decisión **ADR-01**, ver [arquitectura](docs/arquitectura.md)).

| Capa | Parte | Qué contiene |
|---|---|---|
| 1. Presentación | Frontend | Interfaz web en HTML5, CSS3 y JavaScript |
| 2. Lógica de aplicación | Frontend | Controladores de pantalla (app.js), validación y cliente Supabase JS |
| 3. Servicios | Backend | Autenticación, API de datos (PostgREST y RPC) y tiempo real |
| 4. Lógica de negocio | Backend | Funciones RPC que validan cada paso de reservas, pagos y avance |
| 5. Datos | Backend | PostgreSQL con seguridad por fila (RLS) |

```mermaid
flowchart TB
    U["👤 Atleta / Entrenador / Administrador<br/>(navegador)"]
    subgraph FE["🖥️ FRONTEND · sitio estático en Netlify"]
        UI["1. Presentación<br/>HTML5 · CSS3 · JavaScript"]
        APP["2. Lógica de aplicación<br/>app.js · validación · sesión"]
        SDK["Cliente Supabase JS"]
        UI --> APP --> SDK
    end
    subgraph BE["☁️ BACKEND · Supabase"]
        SRV["3. Servicios<br/>Auth · API PostgREST y RPC · Realtime"]
        RPC["4. Lógica de negocio<br/>funciones RPC"]
        DB[("5. Datos<br/>PostgreSQL con RLS")]
        SRV --> RPC --> DB
    end
    U -->|HTTPS| UI
    SDK -->|"HTTPS + token JWT"| SRV
    SRV -.->|"WebSocket (Realtime)"| SDK
```

---

## 🔌 Organización del frontend y el backend

| Parte | Responsabilidad | Tecnologías | Dónde corre |
|---|---|---|---|
| 🖥️ **Frontend** | Mostrar las pantallas (Explorar, Perfil, Reserva, Mis planes y Panel), validar los formularios, guardar el estado de la sesión y llamar al backend | HTML5, CSS3, JavaScript sin frameworks, Supabase JS | En el navegador, publicado como sitio estático en Netlify |
| ☁️ **Backend** | Autenticar a los usuarios, aplicar las reglas del negocio, guardar los datos con permisos por fila y avisar los cambios en tiempo real | Supabase Auth, PostgREST, funciones RPC, PostgreSQL con RLS y Realtime | En Supabase (servicio gestionado, sin servidor propio) |

**¿Cómo se comunican?**

- 🔐 **HTTPS con token JWT:** el frontend llama a la API de datos y a las funciones RPC con el cliente Supabase JS; el token del usuario viaja en cada petición.
- 📡 **WebSocket (Realtime):** el frontend escucha cambios de la base de datos, y lo que hace un entrenador (por ejemplo, confirmar un pago) aparece en la pantalla del atleta sin recargar.
- 🧱 **Sin secretos en el navegador:** el frontend solo usa la clave pública del proyecto; quien decide qué filas puede ver o escribir cada persona es la base de datos (RLS).

Ejemplo, **reservar un plan**:

```mermaid
sequenceDiagram
    actor A as Atleta
    participant FE as Frontend (navegador)
    participant BE as Backend (Supabase)
    participant DB as PostgreSQL con RLS
    A->>FE: Pulsa Reservar plan
    FE->>FE: Valida el formulario
    FE->>BE: Llamada RPC con el token JWT
    BE->>DB: Ejecuta la función con la identidad del atleta
    DB-->>BE: Reserva creada, esperando transferencia
    BE-->>FE: Respuesta correcta
    FE-->>A: Muestra la cuenta para transferir
    BE-)FE: Aviso en tiempo real al entrenador (Realtime)
```

> En desarrollo: almacenamiento de fotos y certificados (RF-03) y función de avisos por correo (RF-02). Detalle completo en [docs/arquitectura.md](docs/arquitectura.md).

---

## 🧰 Herramientas utilizadas

| Para qué | Herramienta |
|---|---|
| Control de versiones y repositorio | **Git** y **GitHub** (ramas, pull requests, etiquetas y releases) |
| Requisitos e incidencias | **GitHub Issues** (historias de usuario con criterios de aceptación) |
| Planificación y seguimiento | **GitHub Projects** (tablero Scrumban) |
| Modelado | **Visual Paradigm Online** y **PlantUML** |
| Documentación | **Markdown** y **Mermaid** |
| Interfaz | HTML5, CSS3 y JavaScript sin frameworks |
| Backend y datos | **Supabase** (Auth, PostgreSQL, RPC y Realtime) |
| Publicación | **Netlify** |
| Pruebas | **Node.js** y **Playwright** (Chromium) |

---

## 📍 Estado actual

Versión **[v0.1.0](https://github.com/100099581-droid/EntrenaYa/releases/tag/v0.1.0)** (3 de diciembre de 2026).

| Área | Estado |
|---|---|
| Sitio publicado: registro, perfil y planes, búsqueda, reserva, pago por transferencia y reseñas | ✅ En línea |
| Documentación técnica y control de versiones | ✅ Incluida en v0.1.0 |
| Motivo obligatorio al rechazar un pago (RF-06, T-06) | 🔍 En revisión |
| Mensajería entre atleta y entrenador (RF-01, T-03 y T-04) | 🔨 En progreso |
| Avisos por correo con reintentos (RF-02, T-05) | 🔨 En progreso |
| Certificaciones verificadas (RF-03, T-07) | 📝 Por hacer |
| Registro del progreso del atleta (RF-05, T-08) | 📝 Por hacer |
| Primera sesión gratis (RF-04) | 🗂️ Backlog |

Detalle en la [nota técnica de la versión](docs/nota-tecnica-v0.1.0.md) y en el [CHANGELOG](CHANGELOG.md).

---

## 🔐 Seguridad y privacidad

- 🔒 **Seguridad por fila en todas las tablas:** cada atleta ve solo sus reservas y cada entrenador solo las suyas.
- 🏦 **Cuenta bancaria del entrenador:** solo la ve el atleta que reservó, y deja de verla si cancela.
- 📱 **WhatsApp del entrenador:** se muestra solo cuando el pago está confirmado.
- 🧾 **Sin escritura directa en tablas:** reservas, pagos y reseñas pasan por funciones que validan cada paso.
- 🛡️ **Navegador protegido:** política CSP sin scripts en línea, sin claves secretas en el sitio y textos de usuarios siempre escapados.

---

## ✅ Calidad y pruebas

Las pruebas usan un **PostgreSQL real** con el mismo esquema de producción y abren la página en **Chromium**, ejecutando cada consulta como la persona que la hace.

| Qué se probó | Resultado |
|---|:---:|
| Base de datos: permisos, validaciones y flujos | **23 / 23** ✅ |
| Página: recorridos, robustez, accesibilidad y aspecto | **57 / 57** ✅ |
| Fallos introducidos a propósito en la base y detectados | **15 / 15** ✅ |
| Fallos introducidos a propósito en la página y detectados | **18 / 18** ✅ |

📏 **Mediciones:** carga de 60 entrenadores en ~330 ms · contraste de texto WCAG AA en ambos temas · sin desborde horizontal de 360 a 1280 px.

---

## 🚀 Hoja de ruta

Próximas funciones, definidas a partir del análisis de requisitos ([ver Issues](https://github.com/100099581-droid/EntrenaYa/issues)):

| Issue | Historia de usuario | Prioridad | Estado |
|:---:|---|:---:|:---:|
| [#1](https://github.com/100099581-droid/EntrenaYa/issues/1) | 💬 Mensajes al entrenador antes de comprar un plan | 🔴 Alta | 🔨 En progreso |
| [#2](https://github.com/100099581-droid/EntrenaYa/issues/2) | 🔔 Aviso al entrenador cuando reservan o reportan un pago | 🔴 Alta | 🔨 En progreso |
| [#3](https://github.com/100099581-droid/EntrenaYa/issues/3) | 🎓 Foto y certificaciones verificadas en el perfil | 🔴 Alta | 📝 Por hacer |
| [#4](https://github.com/100099581-droid/EntrenaYa/issues/4) | 🎁 Sesión de prueba gratis | 🟡 Media | 🗂️ Backlog |
| [#5](https://github.com/100099581-droid/EntrenaYa/issues/5) | 📈 Registro del progreso del atleta | 🟡 Media | 📝 Por hacer |

Los Issues #1, #2, #3 y #5 llevan la etiqueta **seguimiento**: son los que se revisan al cerrar cada etapa.

---

## 📋 Gestión del proyecto y versiones

El desarrollo se organiza con un enfoque **Scrumban** (Scrum + Kanban) en [GitHub Projects](https://github.com/users/100099581-droid/projects/1):

`Backlog` → `Por hacer` → `En progreso` → `En revisión` → `Finalizado`

Cada tarjeta tiene **prioridad** y **responsable**, y las historias de usuario se registran como Issues con sus criterios de aceptación.

**Control de versiones:** `main` guarda siempre una versión estable; cada cambio entra por una rama y un **pull request**, y cada versión se marca con una etiqueta y una **release** (numeración vMAYOR.MENOR.PARCHE). Historial en el [CHANGELOG](CHANGELOG.md).

---

## 📚 Documentación técnica

| Documento | Contenido |
|---|---|
| [Requisitos](docs/requisitos.md) | Requisitos funcionales y no funcionales, historias de usuario y trazabilidad |
| [Modelos UML](docs/modelos-uml.md) | Casos de uso, clases, secuencia, colaboración y actividades |
| [Arquitectura](docs/arquitectura.md) | Capas, comunicación frontend y backend, ADR-01 y riesgos |
| [Gestión del proyecto](docs/gestion-del-proyecto.md) | Tablero, control de versiones y riesgos |
| [Comunicación](docs/comunicacion.md) | Interesados y matriz de comunicación |
| [Nota técnica v0.1.0](docs/nota-tecnica-v0.1.0.md) | Contenido de la versión, pendientes y próximo paso |
| [CHANGELOG](CHANGELOG.md) | Registro de cambios |

---

## 👤 Autor

**Andrew** · Estudiante de Ingeniería en Software
Universidad Abierta para Adultos (UAPA) · República Dominicana
Proyecto de la asignatura Ingeniería de Software I.

<div align="center">

Hecho con 💪 para atletas y entrenadores dominicanos

</div>
