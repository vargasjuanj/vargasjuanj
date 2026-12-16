# Hola, soy Juan Vargas 👋
### Software Engineer | Desarrollador Java | Full Stack Developer

Desarrollador Full Stack con más de **5 años de experiencia**, especializado en el ecosistema **Java, Spring Boot y Angular**. Trayectoria en el diseño y desarrollo de servicios backend en los sectores **Fintech** (cheques electrónicos para entidades bancarias) y **Salud**, integrando comunicación segura con **mTLS**, mensajería con **RabbitMQ**, automatización de tareas con **Quartz Scheduler**, ingesta y procesamiento masivo de datos con **Apache POI**, reportes y credenciales digitales en **PDF (JasperReports y PDFBox)** y resolución de incidencias en producción (**Grafana y logs en Linux**). Desarrollo de **microservicios y APIs REST**, implementación del patrón **BFF (Backend for Frontend)**, seguridad con **Keycloak (OAuth2 / JWT)**, despliegues en entornos contenerizados (**OpenShift, Docker, Kubernetes**) y servicios Cloud (**AWS S3**), complementada con la aplicación de **Clean Code, SOLID, Patrones de Diseño** y la implementación de **Arquitectura Hexagonal (Ports & Adapters)** en proyectos de código abierto.

En mis proyectos personales combino **Harness Engineering** con rigor proporcional: **ODD** (*Outcome-Driven Development*) para cambios acotados y **SDD** (*Spec-Driven Development*) para funcionalidades o cambios arquitectónicos, con especificaciones, guardrails y verificación automatizada.

🌐 **[Portfolio Web](https://vargasjuanj.github.io)** &bull; 💼 **[LinkedIn](https://www.linkedin.com/in/juan-vargas-dev/)** &bull; 🎨 **[Behance](https://www.behance.net/juanvargas54)**

---

### 🧪 Proyecto destacado: QueryLand.IA

[![Plan EXPLAIN y B+Tree físico de QueryLand.IA](https://raw.githubusercontent.com/vargasjuanj/QueryLandIA/main/docs/screenshots/01-postgresql-local-pageinspect.png)](https://vargasjuanj.github.io/QueryLandIA/)

Laboratorio visual para analizar y optimizar consultas SQL reales en **PostgreSQL 17**, con inspección física B+Tree, conector externo Solo Lectura y asistente de tuning con IA opcional.

- **Arquitectura Hexagonal (Ports & Adapters):** núcleo Java 21 puro aislado de Spring, JDBC y Jackson, validado en cada build con **ArchUnit**; todos los proveedores externos viven detrás de puertos para **cambiar de proveedor de IA** (`LlmClientPort`, hoy Ollama local `qwen2.5-coder:3b`) o **intercambiar motores/runtimes SQL** (`DatabaseExplainPort`, `QueryEnginePort`) sin tocar la lógica de dominio.
- **Harness Engineering + SDD/ODD:** constitución técnica (`docs/constitution.md`), `AGENTS.md`, skills, comandos, especificaciones archivadas en `sdd/archive/` y gates automáticos (`verify.ps1` / `verify.sh`, Spotless, JUnit + Testcontainers, Vitest).
- **Evidencia real:** comparador empírico *Antes vs. Después* sobre PostgreSQL 17 (**`100 → 29 bloques`**, `-71% I/O` y hasta **`31 → 3 bloques`**, `-90,3% I/O` con `Index Only Scan` y `0 Heap Fetches`); inspección B+Tree vía `pageinspect` con degradación transparente a `pg_stats`.
- **Tres modos y seguridad:** demo **PGlite/WebAssembly** en navegador (sin IA ni servidor), monolito **Java 21 / Spring Boot 4 + Angular 21 (Material 3)** con conector externo **Solo Lectura + SSL** (`BEGIN READ ONLY` + `ROLLBACK` + AST), y perfil **Cloud-Sim** con microservicios, Resilience4j, SQS Emulator y Jaeger.

**Enlaces:** [Demo WebAssembly](https://vargasjuanj.github.io/QueryLandIA/) · [Repositorio](https://github.com/vargasjuanj/QueryLandIA) · [GIF recorrido completo](https://github.com/vargasjuanj/QueryLandIA/blob/main/docs/demos/querylandia-demo.gif) · [GIF WASM y BD externa](https://github.com/vargasjuanj/QueryLandIA/blob/main/docs/demos/querylandia-modos-wasm-externa.gif) · [GIF B+Tree](https://github.com/vargasjuanj/QueryLandIA/blob/main/docs/demos/querylandia-btree.gif)

---

### 🛠️ Stack Tecnológico

- **Backend & Mensajería:** `Java (8/11/17/21)` • `Spring Boot` • `Spring Security (OAuth2 / JWT)` • `Spring Cloud (Feign)` • `RabbitMQ` • `REST APIs` • `JBoss / WildFly`
- **Seguridad, Tareas & Archivos:** `mTLS (Certificados X.509)` • `Keycloak` • `Quartz Scheduler` • `Apache POI` • `JasperReports` • `Apache PDFBox`
- **Frontend:** `Angular` • `TypeScript` • `RxJS` • `Angular Material` • `Jest` • `HTML5 / CSS3`
- **Bases de Datos:** `PostgreSQL 17` • `IBM DB2` • `Microsoft SQL Server` • `MySQL` • `MongoDB`
- **Cloud, DevOps & Monitoreo:** `OpenShift (ConfigMaps, Secrets)` • `Docker` • `Kubernetes` • `AWS (S3 / Certified Cloud Practitioner)` • `Linux (SSH)` • `Grafana` • `CI/CD (Jenkins)` • `Git`
- **Arquitectura & Engineering:** `Clean Code & SOLID` • `Arquitectura Hexagonal` • `SDD` • `ODD` • `Harness Engineering` • `DDD` • `BFF`

---

### 🏛️ Proyectos de Arquitectura & Código Abierto

- 🏭 [**Factory Events Platform**](https://github.com/vargasjuanj/factory-events-platform)  
  Plataforma Full Stack de ingesta transaccional y auditoría de eventos. Frontend modular desacoplado con **componentes dinámicos genéricos reutilizables** (tabla CRUD dinámica y formularios basados en metadatos) utilizando **programación reactiva** (**RxJS Observables / Operators**) y **Angular 18 Standalone**. Backend transaccional desacoplado con **Spring Boot 3.3**, control de concurrencia e idempotencia (**409 Conflict**), transacciones atómicas (**@Transactional**) y ProblemDetail (**RFC 7807**).

- ☸️ [**KubeSynapse AI (KubeCKA-AI-Agent)**](https://github.com/vargasjuanj/kubesynapse-ai)  
  Motor Cloud-Native de observabilidad y diagnóstico automatizado de incidentes en clústeres de Kubernetes (`CrashLoopBackOff`, `OOMKilled 137`) alineado con estándares de administración CKA. Desarrollado con **Java 21**, **Spring Boot 3.3**, **Kubernetes Client API (Fabric8)** y mensajería reactiva con **RabbitMQ**, implementando **Arquitectura Hexagonal pura (Ports & Adapters)** con soporte multi-driver (Web UI y CLI terminal directo) y resiliencia.

- 🏦 [**Blue Bank Hexagonal API**](https://github.com/vargasjuanj/blue-bank-hexagonal-api)  
  Core bancario desarrollado con **Java 17** y **Spring Boot** bajo los principios de **Arquitectura Hexagonal (Ports & Adapters)**. Incluye transferencias con precisión monetaria (BigDecimal), transacciones ACID y persistencia desacoplada.

- ⚙️ [**TaskFlow Hexagonal API Template**](https://github.com/vargasjuanj/taskflow-hexagonal-api-template)  
  Plantilla base desacoplada para APIs empresariales con **Java 21** y **Spring Boot 3**. Implementa inversión de dependencias, adaptadores de persistencia intercambiables y contratos OpenAPI/Swagger.

- 🔄 [**Habit Journal: Evolution MVC to Hexagonal**](https://github.com/vargasjuanj/habit-journal-evolution-mvc-to-hexagonal)  
  Caso de estudio técnico sobre la refactorización progresiva de un modelo MVC monolítico hacia una arquitectura limpia hexagonal con tests unitarios independientes del framework.

- 🛒 [**Microservices E-Commerce API**](https://github.com/vargasjuanj/microservices-ecommerce)  
  Práctica de arquitectura distribuida basada en **Spring Cloud**, **API Gateway**, mensajería asíncrona con **RabbitMQ** y contenedores **Docker**.

---

### 🔐 Seguridad, DevOps & Creación de Contenido

- 🛡️ [**Keycloak Full Stack Security**](https://github.com/vargasjuanj/KeyCloak-Angular-Spring)  
  Implementación integral de autenticación y autorización corporativa conectando **Spring Boot** (Resource Server OAuth2/JWT) y **Angular** (Guards e Interceptores HTTP).  
  - 📺 [Ver serie práctica en YouTube (14 videos paso a paso)](https://www.youtube.com/playlist?list=PLxD7UVJ_L1lSoBUlvVzxP3wqGvuFS5S23)

- ⚙️ **Automatización & CI/CD:**  
  Configuración y demostración de pipelines automatizados de construcción y pruebas continuas.  
  - 📺 [Ver video demostrativo de CI/CD con Jenkins en YouTube](https://www.youtube.com/watch?v=vq5E6P1CLQ4)

- 🚀 **Mi Primer Cumple (Plataforma Full Stack):**  
  Desarrollo End-to-End con **Spring Boot**, persistencia híbrida (**MySQL** y **MongoDB Atlas**) y frontend reactivo en **Angular**, articulado con un diseño de producto centrado en el usuario.  
  - 🖼️ [Caso de estudio y diseño UX/UI en Behance](https://www.behance.net/juanvargas54)

- 🔬 [**Investigación I+D: AST Parser (ColmenaTec / UTN)**](https://github.com/vargasjuanj/java-ast-parser-antlr4)  
  Herramientas de análisis sintáctico y compilación mediante árboles de sintaxis abstracta (AST) y patrón Visitor con **ANTLR v4**.
