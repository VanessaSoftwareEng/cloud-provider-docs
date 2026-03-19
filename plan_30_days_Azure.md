# 🗓️ Plan de 30 Días: Azure Developer Associate (AZ-204)

**Objetivo:** Aprobar el examen oficial AZ-204 integrando el estudio en tu rutina diaria (aprox. 1 - 1.5 horas al día).  
**Requisito previo:** Tener bases de programación y entender conceptos básicos de nube (AZ-900 recomendado).  
**Material principal:** [Microsoft Learn - Ruta AZ-204](https://learn.microsoft.com/en-us/credentials/certifications/azure-developer/) (Gratis) y una Azure Free Account para laboratorios.

---

## 💻 Semana 1: Cómputo y Serverless (Donde vive tu código)
*El objetivo es dominar las formas principales de ejecutar aplicaciones en Azure sin administrar servidores.*

### Lunes: Azure App Service (1.5 hrs)
*   **Conceptos:** App Service Plans (escalabilidad y costos), Web Apps y despliegue continuo (CI/CD).
*   **Tip de examen:** Dominar los **Deployment Slots** (espacios de implementación) para despliegues *Blue/Green* o pruebas A/B.

### Martes: Azure Functions (1.5 hrs)
*   **Conceptos:** Serverless puro. Triggers (Desencadenadores) y Bindings (Enlaces de entrada/salida). Planes de alojamiento (Consumption vs Premium).

### Miércoles: Durable Functions (1 hr)
*   **Conceptos:** Orquestación de funciones Serverless con código. Patrones clave: *Chaining, Fan-out/Fan-in, Human Interaction*. **¡Tema de alta prioridad!**

### Jueves: Contenedores (1 hr)
*   **Conceptos:** **Azure Container Instances (ACI)** para despliegues rápidos de Docker y grupos de contenedores.

### Viernes: Máquinas Virtuales (1 hr)
*   **Conceptos:** IaaS básico. Creación de VMs, plantillas **ARM** (Azure Resource Manager) y extensiones de VM para automatización.

### 🏖️ Fin de semana
*   **Laboratorio:** Desplegar una API simple en App Service y conectarla a un repositorio de GitHub para despliegue automático.

---

## 🗄️ Semana 2: Datos y Almacenamiento
*Azure ofrece opciones SQL y NoSQL. El examen se enfoca fuertemente en el ecosistema NoSQL moderno.*

### Lunes: Azure Cosmos DB - Parte 1 (1.5 hrs)
*   **Conceptos:** APIs disponibles (NoSQL, MongoDB, Cassandra). 
*   **Tip de examen:** Dominar los **Niveles de Consistencia** (*Strong, Bounded Staleness, Session, Consistent Prefix, Eventual*). Es pregunta fija.

### Martes: Azure Cosmos DB - Parte 2 (1 hr)
*   **Conceptos:** Particionamiento (claves lógicas y físicas) y **Unidades de Solicitud (RUs)** para medir costos y rendimiento.

### Miércoles: Azure Blob Storage (1 hr)
*   **Conceptos:** Tipos de blobs (Block, Append, Page). Niveles de acceso: **Hot, Cool, Cold, Archive**.

### Jueves: Seguridad y Ciclo de Vida (1 hr)
*   **Conceptos:** Firmas de acceso compartido (**SAS tokens**) y políticas de administración del ciclo de vida de los datos.

### Viernes: Azure SQL Database (1.5 hrs)
*   **Conceptos:** Modelos de compra (DTU vs vCore), Serverless SQL y Elastic Pools para bases de datos relacionales.

### 🏖️ Fin de semana
*   **Repaso:** Revisar la documentación oficial sobre el cálculo de RUs en Cosmos DB.

---

## 🔐 Semana 3: Seguridad, Mensajería y Monitoreo
*Conexión segura de microservicios y observabilidad en producción.*

### Lunes: Identidad con Microsoft Entra ID (1.5 hrs)
*   **Conceptos:** Autenticación vs Autorización, **App Registrations** (registro para OAuth2/OIDC) y **MSAL** (librería para login en Java/.NET/Node).
*   **Clave:** La identidad en Azure vive en Entra ID (cerebro central), separada de la infraestructura.

### Martes: Managed Identities y Key Vault (1 hr)
*   **Conceptos:** Identidades Administradas (*System-assigned vs User-assigned*). **RBAC** (Role-Based Access Control) y jerarquía de permisos (**Suscripción > Grupo de Recursos > Recurso**).
*   **Foco:** Conectar servicios usando el "usuario invisible" del código para eliminar contraseñas de los archivos `.env` o `.config`.

### Miércoles: Mensajería Avanzada (1.5 hrs)
*   **Conceptos:** **Azure Service Bus** (Colas y Temas para transacciones de alto valor) vs **Azure Queue Storage** (mensajes masivos simples).

### Jueves: Eventos (1 hr)
*   **Conceptos:** **Event Grid** (reacción a cambios de estado) vs **Event Hubs** (telemetría de Big Data y streaming en tiempo real).

### Viernes: Monitoreo y Caché (1 hr)
*   **Conceptos:** **Application Insights** (telemetría y rastreo), Azure Monitor y **Azure Cache for Redis** (patrón Cache-aside).

### 🏖️ Fin de semana
*   **Repaso estratégico:** Asegurarse de entender las diferencias entre Service Bus y Event Grid.

---

## 🎯 Semana 4: Modo "Exam Readiness" (Simulacros)
*Refinamiento de la estrategia de examen y práctica con escenarios reales.*

### Lunes y Martes: SDKs y CLI (2 hrs)
*   Repasar comandos clave de **Azure CLI** (`az group create`, `az webapp up`) y las librerías principales de los SDKs para C#/.NET, Python o Node.js.

### Miércoles: Simulacro Oficial (1.5 hrs)
*   Realizar el **Practice Assessment** oficial en la página de Microsoft Learn. Identificar áreas con puntaje inferior al 70%.

### Jueves: Refuerzo y Microsoft Learn Sandbox (1.5 hrs)
*   **Estrategia:** El examen permite consultar Microsoft Learn. Practica la búsqueda rápida de documentación técnica durante los simulacros.

### Viernes: Tips Finales (1 hr)
*   Repaso de comparativas técnicas: Service Bus vs Event Grid vs Event Hubs.

### 🚀 Fin de semana
*   Descanso mental. ¡Agendar y presentar el examen oficial!

---

## 💡 3 Pro-Tips para el AZ-204

1.  **Entra ID es Azure AD:** Microsoft renombró su servicio de identidad. No te confundas si encuentras material con el nombre antiguo; los conceptos son idénticos.
2.  **La respuesta es "Managed Identity":** Si una pregunta trata sobre conectar servicios de Azure (ej. App Service a SQL) de forma segura y sin contraseñas en el código, la solución casi siempre involucra **Managed Identity + RBAC**.
3.  **Examen a Libro Abierto:** El AZ-204 permite acceder a la documentación oficial de Microsoft Learn en pantalla dividida. No memorices cada parámetro JSON, pero sí aprende a navegar la documentación velozmente.

---

## 🧠 Clave para el Coder: Identidad en Azure
*¿Por qué no veo "Usuarios" desde el Día 1 como en AWS?*

1.  **La Identidad vive fuera:** Azure gestiona recursos, **Microsoft Entra ID** gestiona la identidad. Es el cerebro que conecta Office 365, Teams y Azure.
2.  **Enfoque en Managed Identities:** Al examen no le importa el usuario "Juan Pérez", sino que tu aplicación tenga permiso (vía Identidad Administrada) para hablar con la Base de Datos sin contraseñas.
3.  **MSAL + App Registrations:** Para el desarrollador, el trabajo es registrar la App en el directorio y usar la librería MSAL para manejar el login.

**Dato Curioso:** En el examen AZ-204, las preguntas de identidad no son sobre "cómo crear un usuario", sino sobre "qué librería de código usar para que el usuario pueda hacer login". 🚀
