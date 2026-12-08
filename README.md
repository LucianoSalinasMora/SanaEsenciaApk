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
<p align="center">
  <img src="https://github.com/user-attachments/assets/75ba1783-a9be-4527-954c-9b52797d33e9" width="220" alt="Login"/>
  <img src="https://github.com/user-attachments/assets/f9a4d03f-8c54-4bcf-a3ce-41bb871db672" width="220" alt="Login"/>
  <img src="https://github.com/user-attachments/assets/9253c358-7a18-42c5-8878-33858cb15fba" width="220" alt="Login"/>
  <img src="https://github.com/user-attachments/assets/0f938a14-0f1a-4696-98bd-7467ca875a8f" width="220" alt="Login"/>
  <img src="https://github.com/user-attachments/assets/e9fb40fc-ff16-4701-af40-270796ec9e48" width="220" alt="Login"/>
  <img src="https://github.com/user-attachments/assets/cf5fe899-47d6-4d18-a34b-cda86de04e95" width="220" alt="Login"/>
  <img src="https://github.com/user-attachments/assets/888a3764-6823-46d6-8939-c35400eeae59" width="220" alt="Login"/>
</p>

### 2. Panel de Paciente: Servicios, Catálogo Natural y Nosotros (GPS)
<p align="center">
  <img src="https://github.com/user-attachments/assets/a3b77c02-27c1-47fd-9e7c-1303f64b1fb2" width="220" alt="Login"/>
  <img src="https://github.com/user-attachments/assets/1895e709-f4de-4a62-afda-12c4f808d369" width="220" alt="Login"/>
  <img src="https://github.com/user-attachments/assets/7be0c0fb-9390-42fe-b4d1-d0cb78288025" width="220" alt="Login"/>
  <img src="https://github.com/user-attachments/assets/ad68726e-1698-498c-9fe5-956cc21c0711" width="220" alt="Login"/>
  <img src="https://github.com/user-attachments/assets/c3de87ac-89f4-4abb-b652-5e5ec35f9020" width="220" alt="Login"/>
  <img src="https://github.com/user-attachments/assets/8a7e97e1-10ca-4cc4-8245-e457b18195c2" width="220" alt="Login"/>
  <img src="https://github.com/user-attachments/assets/c3d7ccd6-cb02-44cf-8c89-d99fe178eacc" width="220" alt="Login"/>
  <img src="https://github.com/user-attachments/assets/266e8801-3db1-4bb4-aaf2-184539098bdf" width="220" alt="Login"/>
  <img src="https://github.com/user-attachments/assets/39d56ca3-7e22-4828-abd4-dcad9e9a86f2" width="220" alt="Login"/>
  <img src="https://github.com/user-attachments/assets/d6a16410-9359-4c93-9e04-759b2d2dc70b" width="220" alt="Login"/>
  <img src="https://github.com/user-attachments/assets/5d75eea5-fdb4-40db-8a74-1b0d6f118f38" width="220" alt="Login"/>
</p>

### 3. Vista de Profesional: Agenda de Turnos y Antecedentes de Pacientes
<p align="center">
  <img src="https://github.com/user-attachments/assets/68917937-440e-4e8a-a79a-fa0bb2bced5a" width="220" alt="Login"/>
  <img src="https://github.com/user-attachments/assets/b704a9b6-add0-46ee-82a9-8146f9df1718" width="220" alt="Login"/>
  <img src="https://github.com/user-attachments/assets/7c262ded-24b2-4983-9089-05c1afc0920b" width="220" alt="Login"/>
  <img src="https://github.com/user-attachments/assets/be5a01bf-7ab2-49f9-ae61-1fbf8604e31c" width="220" alt="Login"/>
  <img src="https://github.com/user-attachments/assets/622a6d73-49d7-4219-a28e-790706677472" width="220" alt="Login"/>
</p>

### 4. Vista de Administrador: Control de los 8 Boxes, Citas, Profesionales y Productos
<p align="center">
<img src="https://github.com/user-attachments/assets/a069e336-a3ba-457e-82ef-9524ed157bb1" width="220" alt="Login"/>
<img src="https://github.com/user-attachments/assets/7dc2b0d9-fa95-4946-8516-809a5f193271" width="220" alt="Login"/>
<img src="https://github.com/user-attachments/assets/10873223-9098-49aa-bdc0-485f3a2e5fae" width="220" alt="Login"/>
<img src="https://github.com/user-attachments/assets/f34fb039-e6bd-4629-9f5d-d61b644cbc7e" width="220" alt="Login"/>
<img src="https://github.com/user-attachments/assets/d5a7f13d-4844-49ec-866e-cb394e8d642c" width="220" alt="Login"/>
<img src="https://github.com/user-attachments/assets/29dd6c4d-c192-4792-b254-28d90aaf6c98" width="220" alt="Login"/>
<img src="https://github.com/user-attachments/assets/df92f8ba-0365-4b4c-8ff7-8b90c123264c" width="220" alt="Login"/>
<img src="https://github.com/user-attachments/assets/e940331e-5658-482e-ae83-7b7ae6f73690" width="220" alt="Login"/>
<img src="https://github.com/user-attachments/assets/34f8e806-204a-4baa-b59a-1c7c0bb33b1f" width="220" alt="Login"/>
<img src="https://github.com/user-attachments/assets/a4641447-f9b1-408f-9e8d-3d10544b99f5" width="220" alt="Login"/>
</p>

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

[> *(Ver video demostrativo)*](https://drive.google.com/file/d/1ZcAJKz0y3iEI5jQCqpNvUIM3xpP4ch0M/view?usp=sharing)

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
