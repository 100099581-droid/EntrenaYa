<div align="center">

# 🏋️ EntrenaYa

### Encuentra al entrenador que te lleva al siguiente nivel

Plataforma web que conecta **atletas** con **entrenadores personales** en República Dominicana.
Los entrenadores publican sus planes con su propio precio y los atletas los contratan pagando por transferencia en **RD$**.

[![Sitio en línea](https://img.shields.io/badge/🌐_Sitio-en_línea-1E40AF?style=for-the-badge)](https://0entrenaya0.netlify.app)
[![Tablero](https://img.shields.io/badge/📋_Tablero-GitHub_Projects-0F1D4A?style=for-the-badge)](https://github.com/users/100099581-droid/projects/1)
[![Issues](https://img.shields.io/github/issues/100099581-droid/EntrenaYa?style=for-the-badge&label=Issues&color=F28C00)](https://github.com/100099581-droid/EntrenaYa/issues)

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
- [Arquitectura](#-arquitectura)
- [Tecnologías](#-tecnologías)
- [Seguridad y privacidad](#-seguridad-y-privacidad)
- [Calidad y pruebas](#-calidad-y-pruebas)
- [Hoja de ruta](#-hoja-de-ruta)
- [Gestión del proyecto](#-gestión-del-proyecto)
- [Autor](#-autor)

---

## 💡 Sobre el proyecto

Encontrar un buen entrenador personal suele depender de recomendaciones, y comparar precios, especialidades y opiniones es difícil. **EntrenaYa** reúne todo en un solo lugar:

- 🔎 Los **atletas** comparan entrenadores por especialidad, ciudad, modalidad, precio y calificación.
- 💼 Los **entrenadores** crean su perfil, publican sus planes y reciben pagos directo en su cuenta, sin intermediarios.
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

## 🧩 Arquitectura

```mermaid
flowchart LR
    U["👤 Atleta / Entrenador<br/>(navegador)"] -->|HTTPS| N["🌐 Netlify<br/>sitio estático"]
    N --> A["⚙️ app.js<br/>HTML · CSS · JavaScript"]
    A -->|Supabase JS| AUTH["🔑 Supabase Auth<br/>correo · Google · PKCE"]
    A -->|RPC + consultas| DB[("🗄️ PostgreSQL<br/>Row Level Security")]
    A <-->|tiempo real| RT["📡 Realtime<br/>cambios en vivo"]
    RT --- DB
```

- **Sin servidor propio:** la lógica sensible vive en **funciones de la base de datos** (RPC) con permisos por fila.
- **Tiempo real:** lo que hace un entrenador (por ejemplo, confirmar un pago) aparece en la pantalla del atleta sin recargar.

---

## 🧰 Tecnologías

| Capa | Tecnología |
|---|---|
| Interfaz | HTML5, CSS3 (variables, tema claro/oscuro), JavaScript sin frameworks |
| Autenticación | Supabase Auth: correo y contraseña, Google OAuth con PKCE |
| Base de datos | PostgreSQL en Supabase, con **Row Level Security** y funciones RPC |
| Publicación | Netlify, con cabeceras de seguridad y política CSP |
| Pruebas | Node.js, Playwright (Chromium) y pruebas de mutación |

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

| Issue | Historia de usuario | Prioridad |
|:---:|---|:---:|
| [#1](https://github.com/100099581-droid/EntrenaYa/issues/1) | 💬 Mensajes al entrenador antes de comprar un plan | 🔴 Alta |
| [#2](https://github.com/100099581-droid/EntrenaYa/issues/2) | 🔔 Aviso al entrenador cuando reservan o reportan un pago | 🔴 Alta |
| [#3](https://github.com/100099581-droid/EntrenaYa/issues/3) | 🎓 Foto y certificaciones verificadas en el perfil | 🔴 Alta |
| [#4](https://github.com/100099581-droid/EntrenaYa/issues/4) | 🎁 Sesión de prueba gratis | 🟡 Media |
| [#5](https://github.com/100099581-droid/EntrenaYa/issues/5) | 📈 Registro del progreso del atleta | 🟡 Media |

---

## 📋 Gestión del proyecto

El desarrollo se organiza con un enfoque **Scrumban** (Scrum + Kanban) en [GitHub Projects](https://github.com/users/100099581-droid/projects/1):

`Backlog` → `Por hacer` → `En progreso` → `En revisión` → `Finalizado`

Cada tarjeta tiene **prioridad** y **responsable**, y las historias de usuario se registran como Issues con sus criterios de aceptación.

> 📁 Este repositorio reúne la planificación, los requisitos y el seguimiento del proyecto.

---

## 👤 Autor

**Andrew** · Estudiante de Ingeniería en Software
Universidad Abierta para Adultos (UAPA) · República Dominicana

<div align="center">

Hecho con 💪 para atletas y entrenadores dominicanos

</div>
