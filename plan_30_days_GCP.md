# 🗓️ Plan de 30 Días: Google Cloud Associate Cloud Engineer (ACE)

**Objetivo:** Dominar el despliegue de aplicaciones en GCP y aprobar el examen ACE estudiando entre 1 y 1.5 horas al día.  
**Requisito previo:** Tener una cuenta en [Google Cloud Skills Boost](https://www.cloudskillsboost.google/) para realizar los laboratorios prácticos.  
**El Enfoque:** Google evalúa intensamente el conocimiento práctico tanto en la consola web como en la línea de comandos (`gcloud`, `kubectl`, `gsutil`, `bq`).

---

## 💻 Semana 1: Cómputo y Serverless (El Hogar de tu Código)
*Google Cloud destaca en la ejecución de contenedores. Esta semana definimos dónde residirá tu aplicación.*

### Lunes: IAM y Jerarquía de Recursos (1.5 hrs)
*   **Conceptos:** Usuarios, Grupos, Roles (Básicos, Predefinidos y Personalizados). Jerarquía: Organización > Carpeta > Proyecto > Recurso.
*   **Tip de examen:** Entender a fondo las **Service Accounts**. Son la clave para que las aplicaciones se autentiquen de forma segura sin usar llaves estáticas.

### Martes: Compute Engine (1.5 hrs)
*   **Conceptos:** Máquinas Virtuales (VMs), discos persistentes, **Instancias Spot** (Preemptible) y Grupos de Instancias con Auto Scaling.

### Miércoles: Cloud Run (1 hr)
*   **Conceptos:** Despliegue de contenedores sin administrar infraestructura (*Serverless containers*). Escalamiento a cero. **¡Ideal para los clanes de Node/Next y TypeScript!**

### Jueves: App Engine (1 hr)
*   **Conceptos:** Entorno Estándar vs. Entorno Flexible. Estrategias de **Traffic Splitting** para despliegues *Blue/Green* o *Canary*.

### Viernes: Cloud Functions (1 hr)
*   **Conceptos:** Funciones impulsadas por eventos (*Event-driven*). Triggers HTTP vs. Pub/Sub. Casos de uso: procesamiento de imágenes en buckets.

### 🏖️ Fin de semana
*   **Laboratorio:** Desplegar una API simple dockerizada en Cloud Run utilizando la CLI de `gcloud`.

---

## ☸️ Semana 2: Kubernetes y Datos
*El corazón de Google Cloud es Kubernetes (GKE) y su capacidad para el manejo masivo de datos.*

### Lunes: Google Kubernetes Engine - Parte 1 (1.5 hrs)
*   **Conceptos:** Clústeres **Autopilot** (administrado) vs. Standard. Nodos, Pods y Deployments. **¡Prioridad para el clan Java/Spring!**

### Martes: GKE Parte 2 y Artifact Registry (1.5 hrs)
*   **Conceptos:** Servicios (*ClusterIP, NodePort, LoadBalancer*). Comandos básicos de `kubectl`. Gestión de imágenes en Artifact Registry.

### Miércoles: Almacenamiento de Objetos (1 hr)
*   **Conceptos:** Cloud Storage. Clases: **Standard, Nearline, Coldline, Archive**. Control de acceso (IAM vs. ACLs) y políticas de ciclo de vida.

### Jueves: Bases de Datos Relacionales (1.5 hrs)
*   **Conceptos:** **Cloud SQL** (MySQL, PostgreSQL, SQL Server) para apps tradicionales. **Cloud Spanner** para escalabilidad global horizontal (pregunta fija de examen).

### Viernes: Bases de Datos NoSQL (1 hr)
*   **Conceptos:** **Firestore** (documentos, ideal para mobile/React Native) y **Bigtable** (analítica masiva de baja latencia).

### 🏖️ Fin de semana
*   **Repaso:** Diferencias técnicas y de casos de uso entre Spanner y Cloud SQL.

---

## 🌐 Semana 3: Redes, Seguridad y Monitoreo
*Conectividad global, seguridad de red y observabilidad de servicios.*

### Lunes: Virtual Private Cloud - VPC (1.5 hrs)
*   **Conceptos:** Subredes globales vs. regionales. Reglas de Firewall basadas en **Network Tags** o Cuentas de Servicio.

### Martes: Balanceo de Carga (1 hr)
*   **Conceptos:** Balanceadores Globales (HTTP/S) vs. Regionales (TCP/UDP). Diferencia entre Proxy y Passthrough.

### Miércoles: Observabilidad (1.5 hrs)
*   **Conceptos:** Cloud Operations (antes Stackdriver). **Cloud Logging** para registros y **Cloud Monitoring** para métricas y alertas.

### Jueves: Infraestructura como Código y CI/CD (1 hr)
*   **Conceptos:** **Cloud Build** (automatización de builds), Cloud Source Repositories y fundamentos de Terraform en GCP.

### Viernes: Facturación y Costos (1 hr)
*   **Conceptos:** Alertas de presupuesto (Budgets), cuotas de recursos y exportación de facturación a BigQuery para análisis.

### 🏖️ Fin de semana
*   **Repaso estratégico:** Revisar los conceptos de redes y topologías VPC.

---

## 🎯 Semana 4: Modo "Comandos y Simulacros"
*En el ACE, el dominio de la terminal es crítico. Esta semana se enfoca en la sintaxis técnica.*

### Lunes y Martes: La Trinidad de la CLI (2 hrs)
*   Repasar la sintaxis de las 3 herramientas principales:
    1.  `gcloud`: Recursos de infraestructura (`gcloud compute instances create`).
    2.  `gsutil`: Cloud Storage (`gsutil cp archivo.txt gs://mi-bucket`).
    3.  `kubectl`: Kubernetes (`kubectl get pods`).

### Miércoles: Simulacro Oficial (1.5 hrs)
*   Realizar el **Official Sample Questions** en la página de Google Cloud ACE.

### Jueves: Refuerzo Técnico (1.5 hrs)
*   Revisar dudas en Roles de IAM y configuración inicial del SDK (`gcloud init`, `gcloud auth login`).

### Viernes: Tips Finales y Jerarquía (1 hr)
*   Repasar la herencia de permisos en la jerarquía de recursos. Recordar que la facturación se gestiona a nivel de Proyecto.

### 🚀 Fin de semana
*   ¡Agendar el examen y certificar tu conocimiento!

---

## 💡 3 Pro-Tips para el ACE de Google

1.  **Seguridad con Service Accounts:** Si una pregunta menciona acceso seguro de una VM a un bucket, **nunca** elijas descargar llaves JSON. La respuesta correcta siempre es asignar una **Service Account** con los permisos mínimos necesarios a la instancia.
2.  **Prioriza Cloud Run:** Para escenarios que pidan "desplegar contenedores rápidamente, sin administración de servidores y escalando a cero", la respuesta ganadora es **Cloud Run**.
3.  **Patrón de Comandos:** El examen incluye comandos similares. Aprende el patrón estándar: `gcloud` + `[servicio]` + `[recurso]` + `[acción]` (ej. `gcloud compute instances start`).

---
*“Un Cloud Engineer no solo gestiona recursos, orquesta la infraestructura del mañana con precisión y código.”* 🚀
