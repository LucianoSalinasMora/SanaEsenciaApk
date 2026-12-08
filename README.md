# Centro Integrativo Sanaesencia — Aplicación Móvil Android (APK)

> **Propuesta de Sistema Móvil para la Gestión Integrativa de Citas, Boxes, Turnos, Productos Terapéuticos y Conectividad con Microservicios**

---



**Digitalización e Integración Operativa del Centro Integrativo Sanaesencia (Los Vilos): Agendamiento Inteligente, Control de Boxes/Turnos y Sincronización con Microservicios**

---

## Integrantes del Equipo



| *BASTIAN MARTINEZ* |
| *JOAQUIN ORELLANA* |
| *LUCIANO SALINAS* |

---

## Explicación del Caso Planteado

El **Centro Integrativo Sanaesencia**, ubicado en **Caupolicán 220, Los Vilos, Chile**, ofrece atención multidisciplinaria en salud mental infanto-juvenil, terapia familiar, fonoaudiología, terapia ocupacional, nutrición integrativa y terapias complementarias, además de comercializar productos naturales terapéuticos.

El centro opera bajo una modalidad híbrida:
- **Atención Presencial:** Distribuida en **8 boxes clínicos** en su sede física de Los Vilos.
- **Atención Online:** Disponible para pacientes de todo Chile y el extranjero.

### Problemática Identificada
Antes de la solución propuesta, la gestión del centro presentaba los siguientes desafíos:
1. **Fragmentación en el agendamiento:** Riesgo de colisiones horarias (*double booking*) tanto para los profesionales como para la disponibilidad física de los 8 boxes.
2. **Falta de trazabilidad por roles:** Ausencia de vistas diferenciadas para que los pacientes agenden con autonomía, los profesionales revisen antecedentes previos de sus turnos y los administradores controlen la ocupación de boxes e inventario.
3. **Dependencia de conectividad y contexto geográfico:** Los pacientes fuera de Los Vilos requerían orientación automática sobre si les conviene atención presencial u online, así como información climática actualizada al asistir a sede.
4. **Necesidad de interoperabilidad:** Requerimiento de sincronizar la aplicación móvil con microservicios propios y APIs externas sin perder continuidad operativa ante caídas de red.

---

## Explicación de la Solución Propuesta

Se diseñó y compiló una aplicación nativa para **Android (`SanaEscenciaApp`)** desarrollada en **Kotlin** y **Jetpack Compose** bajo el patrón arquitectónico **MVVM (Model–View–ViewModel) + Repository** con enfoque **Offline-First**.

### Pilares de la Solución
- **Acceso Multi-Rol Seguro:** Autenticación validada mediante algoritmo chileno de **RUN (Módulo 11)** y contraseñas cifradas con **JWT + BCrypt** en el backend Spring Boot, con respaldo local en Room.
- **Gestión de Boxes (`BoxEntity`) y Turnos (`TurnoEntity`):** Entidades dedicadas con estados `disponible` / `reservado`. Al confirmar o cancelar una cita presencial, el box (1 al 8) y el turno asociado se reservan o liberan automáticamente para evitar choques de agenda.
- **Consumo de API Externa (Open-Meteo):** Consulta en tiempo real de temperatura y condiciones climáticas de Los Vilos directamente en la pantalla de agendamiento.
- **Conexión con Microservicios Propios (Spring Boot + Retrofit):** Comunicación REST sobre HTTP/JSON para login, registro, sincronización de citas, boxes, turnos y catálogo de productos, con interceptor OkHttp para adjuntar tokens Bearer y registrar trazas.
- **Recursos Nativos del Dispositivo:**
  - **GPS (`FusedLocationProviderClient`):** Calcula la distancia en kilómetros a la sede en Los Vilos y sugiere atención presencial (< 20 km) u online (≥ 20 km), integrando acceso directo a Google Maps.
  - **Notificaciones Push Locales (`NotificationManager`):** Confirmación inmediata de reserva, alertas de seguimiento y novedades promocionales.

---

## Capturas de Pantalla

### 1. Inicio de Sesión, Registro y Recuperación de Contraseña
> *(IMAGEN ADJUNTA)*

### 2. Panel de Paciente: Servicios, Catálogo Natural y Nosotros (GPS)
> *(IMAGEN ADJUNTA)*

### 3. Agendamiento de Citas (Clima en Tiempo Real Los Vilos, Boxes y Modalidad)
> *(IMAGEN ADJUNTA)*

### 4. Vista de Profesional: Agenda de Turnos y Antecedentes de Pacientes
> *(IMAGEN ADJUNTA)*

### 5. Vista de Administrador: Control de los 8 Boxes, Citas, Profesionales y Productos
> *(IMAGEN ADJUNTA)*

---

## Diagramas de Arquitectura y Datos

### 1. Arquitectura General del Sistema (Offline-First)

```mermaid
flowchart TD
    UI["Capa Vista (Jetpack Compose + Material 3)"] --> VM["Capa ViewModel (StateFlow + FormStates)"]
    VM --> REPO["Capa Repositorios (Offline-First)"]
    REPO --> ROOM["Base de Datos Local (Room / SQLite)"]
    REPO --> RETROFIT["Cliente HTTP (Retrofit + OkHttp + JWT)"]
    RETROFIT --> SPRING["Microservicios Propios (Spring Boot 3 - Puerto 8080)"]
    RETROFIT --> METEO["API Externa (Open-Meteo Clima Los Vilos)"]
    SPRING --> DB["Base de Datos Remota (PostgreSQL / H2)"]
    UI --> NATIVE["Recursos Nativos (GPS Play Services + Notificaciones)"]
```

### 2. Flujo de Comunicación con APIs y Microservicios

```mermaid
sequenceDiagram
    participant App as App Android (Retrofit)
    participant Room as Room SQLite Local
    participant Spring as Backend Spring Boot
    participant Meteo as API Open-Meteo

    App->>Spring: POST /api/users/login (RUN + Password)
    Spring-->>App: 200 OK + Token JWT + Perfil Usuario
    App->>Meteo: GET /v1/forecast (Los Vilos Lat/Lon)
    Meteo-->>App: Clima actual (Temperatura y Viento)
    App->>Room: Guarda Cita y reserva Box (1..8) y Turno
    App->>Spring: POST /api/appointments (Bearer JWT)
    Spring-->>App: 201 Created (Actualiza Box y Turno en BD)
```

### 3. Modelo Entidad–Relación de Persistencia

```mermaid
erDiagram
    USER ||--o{ APPOINTMENT : "agenda o atiende"
    USER ||--o{ TURNO : "ofrece"
    BOX ||--o{ APPOINTMENT : "aloja presencialmente"
    BOX ||--o{ TURNO : "asignado a"
    TURNO ||--o| APPOINTMENT : "vinculado a"

    USER {
        string run PK
        string name
        string email
        string role
        string specialty
    }
    APPOINTMENT {
        long id PK
        string patientRun FK
        string professionalRun FK
        string date
        string timeSlot
        boolean isOnline
        int boxNumber FK
        string status
        string state
        long turnoId FK
    }
    BOX {
        int boxNumber PK
        string name
        string status
        long currentAppointmentId
    }
    TURNO {
        long id PK
        string date
        string timeSlot
        string professionalRun FK
        int boxNumber FK
        string status
        long appointmentId
    }
    PRODUCT {
        int id PK
        string name
        double price
        boolean isAvailable
        int stock
    }
```

---

## Flujos de Navegación

La navegación está estructurada con **Jetpack Navigation Compose** y transiciones animadas (`slideIntoContainer` / `fadeIn`), adaptando las pestañas del menú inferior según el rol autenticado (`PACIENTE`, `PROFESIONAL` o `ADMIN`):

```mermaid
flowchart TD
    LOGIN["LoginScreen"] -->|"Nuevo usuario"| SIGNUP["SignUpScreen"]
    LOGIN -->|"Olvido clave"| FORGOT["ForgotPasswordScreen"]
    SIGNUP -->|"Registro exitoso"| LOGIN
    FORGOT -->|"Clave actualizada"| LOGIN
    LOGIN -->|"Autenticacion exitosa (por Rol)"| MAIN["MainScreen"]

    MAIN -->|"Rol: PACIENTE"| P_INICIO["Inicio (Mis Citas)"]
    MAIN -->|"Rol: PACIENTE"| P_SERVICIOS["Servicios"]
    MAIN -->|"Rol: PACIENTE"| P_PROD["Productos"]
    MAIN -->|"Rol: PACIENTE"| P_NOSOTROS["Nosotros (GPS + Mapa)"]
    MAIN -->|"Rol: PACIENTE"| PROFILE["Perfil"]

    P_INICIO -->|"Nueva Cita"| BOOKING["BookingScreen (Agendar Cita + Clima)"]
    P_SERVICIOS -->|"Reservar Hora"| BOOKING
    BOOKING -->|"Confirmacion + Notificacion Push"| P_INICIO

    MAIN -->|"Rol: PROFESIONAL"| PR_INICIO["Inicio"]
    MAIN -->|"Rol: PROFESIONAL"| PR_TURNOS["Turnos"]
    MAIN -->|"Rol: PROFESIONAL"| PR_PACIENTES["Pacientes"]
    MAIN -->|"Rol: PROFESIONAL"| PROFILE

    MAIN -->|"Rol: ADMIN"| A_INICIO["Inicio"]
    MAIN -->|"Rol: ADMIN"| A_CITAS["Citas y Boxes (1 al 8)"]
    MAIN -->|"Rol: ADMIN"| A_GESTION["Gestion Profesionales"]
    MAIN -->|"Rol: ADMIN"| A_PROD["Gestion Productos"]
    MAIN -->|"Rol: ADMIN"| PROFILE

    MAIN -->|"Cerrar Sesion"| LOGIN
```

---

## Video Demostrativo (Hasta 120 segundos)

Demostración completa del flujo de usuario, consumo de API de clima, agendamiento con asignación de box/turno, notificaciones nativas y sincronización con el backend Spring Boot:

> *(IMAGEN ADJUNTA)*

---

## Instalación del APK y Credenciales de Prueba

### Requisitos del Dispositivo
- **Sistema Operativo:** Android 8.0 (API 26) o superior (`targetSdk 34`).
- **Permisos solicitados en tiempo de ejecución:** Ubicación (GPS) y Notificaciones (Android 13+).
- **Pasos de instalación:**
  1. Descargar el archivo `.apk` desde este repositorio.
  2. Habilitar la opción **"Instalar aplicaciones de orígenes desconocidos"** en el dispositivo Android.
  3. Abrir el archivo `.apk` e iniciar la aplicación **Sanaesencia**.

### Credenciales de Prueba (Datos Precargados)

| Rol | RUN / Usuario | Contraseña |
|---|---|---|
| **Administrador (Local)** | `admin` | `admin` |
| **Administrador (Backend Spring Boot)** | `11111111-1` | `Admin123` |
| **Profesional de Muestra** | `20000001-3` | `1234` |
| **Paciente de Prueba** | `20000100-1` | `1234` |

---

## Stack Tecnológico Resumido

- **Aplicación Móvil:** Kotlin · Jetpack Compose (Material 3) · Navigation Compose · Room Database · Retrofit 2 + OkHttp + Gson · Kotlin Coroutines & StateFlow · Google Play Services Location.
- **Backend & APIs:** Spring Boot 3 (Java 21) · Spring Security (JWT + BCrypt) · Spring Data JPA · H2 / PostgreSQL · Open-Meteo REST API.
- **Calidad:** Suite de 22 Pruebas Unitarias en JUnit 4 (validación de RUN, fechas, entidades, estados de formulario y mapeadores DTO).
