# 🗓️ Plan de 30 Días: AWS Certified Developer - Associate (DVA-C02)

**Objetivo:** Aprobar el examen oficial DVA-C02 integrando el estudio en tu rutina diaria (aprox. 1 - 1.5 horas al día).  
**Requisito previo:** Haber completado AWS Cloud Quest (Practitioner) o tener nociones básicas de la consola.  
**Material principal:** [AWS Skill Builder](https://explore.skillbuilder.aws/) (Gratis) y una cuenta AWS Free Tier para práctica real.

---

## 🌩️ Semana 1: Fundamentos del Desarrollador (Almacenamiento y Cómputo)
*El objetivo de esta semana es dominar dónde corre tu código y dónde se guardan tus datos.*

### Lunes: IAM y Seguridad Base (1 hr)
*   **Conceptos:** Roles de IAM vs. Usuarios, Políticas JSON, credenciales temporales (STS).
*   **Práctica:** Crear un Rol de IAM que permita a una instancia EC2 leer un bucket de S3.

### Martes: Cómputo Tradicional (1.5 hrs)
*   **Conceptos:** EC2, Auto Scaling y **Elastic Beanstalk** (muy importante para el examen).
*   **Tip de examen:** Entender estrategias de actualización en Beanstalk (*All at once, Rolling, Blue/Green*).

### Miércoles: Contenedores (1 hr)
*   **Conceptos:** Diferencia entre ECS y EKS. Cuándo usar **Fargate** (Serverless compute para contenedores).

### Jueves: Almacenamiento (1.5 hrs)
*   **Conceptos:** S3 avanzado, clases de almacenamiento, encriptación (SSE-S3, SSE-KMS), CORS, **Pre-signed URLs** (altamente evaluado).

### Viernes: Bases de Datos NoSQL (1 hr)
*   **Conceptos:** DynamoDB (Parte 1), Partition Keys, Sort Keys, RCUs y WCUs (capacidad de lectura/escritura).

### 🏖️ Fin de semana
*   **Repaso:** Configurar una tabla en DynamoDB desde la consola y realizar operaciones CRUD básicas.

---

## ⚡ Semana 2: El Mundo Serverless y Desacoplamiento
*AWS prioriza el enfoque Serverless. Gran parte del examen se centra en estos servicios.*

### Lunes: AWS Lambda a fondo (1.5 hrs)
*   **Conceptos:** Timeouts, capas (Layers), variables de entorno, concurrencia y **Cold starts** (inicios en frío).

### Martes: Amazon API Gateway (1.5 hrs)
*   **Conceptos:** APIs (REST, HTTP, WebSocket), integración con Lambda, Throttling, Caché y autorización con Cognito.

### Miércoles: DynamoDB Avanzado (1 hr)
*   **Conceptos:** Índices (GSI y LSI), DAX (Caché en memoria), DynamoDB Streams.

### Jueves: Mensajería y Eventos (1 hr)
*   **Conceptos:** SQS (Colas Standard vs FIFO), Visibility Timeout. SNS (Tópicos, Pub/Sub).
*   **Tip de examen:** Patrón **Fan-out** (SNS enviando a múltiples colas SQS).

### Viernes: Orquestación (1 hr)
*   **Conceptos:** **Step Functions** (máquinas de estado) y **EventBridge** (coreografía de microservicios).

### 🏖️ Fin de semana
*   **Laboratorio:** Crear una API en API Gateway que dispare una Lambda y guarde un registro en DynamoDB.

---

## 🔐 Semana 3: Seguridad, CI/CD y Monitoreo
*Automatización del despliegue y observabilidad en producción.*

### Lunes: Integración y Entrega Continua (1.5 hrs)
*   **Conceptos:** CodeCommit, CodeBuild, CodeDeploy y CodePipeline.
*   **Tip de examen:** Entender la estructura de los archivos `buildspec.yml` y `appspec.yml`.

### Martes: Infraestructura como Código (1 hr)
*   **Conceptos:** AWS CloudFormation y **SAM** (Serverless Application Model). Comandos básicos: `sam build`, `sam deploy`.

### Miércoles: Monitoreo y Logs (1 hr)
*   **Conceptos:** CloudWatch Metrics, Alarms y Logs. Diferencia clave entre **CloudWatch** (rendimiento) y **CloudTrail** (auditoría).

### Jueves: Trazabilidad (1 hr)
*   **Conceptos:** **AWS X-Ray**, rastreo de cuellos de botella, Daemons de X-Ray, anotaciones vs metadatos.

### Viernes: Seguridad y Cifrado (1.5 hrs)
*   **Conceptos:** KMS, Secrets Manager, Parameter Store. **Envelope Encryption** y AWS Cognito (User Pools vs Identity Pools).

### 🏖️ Fin de semana
*   **Repaso estratégico:** Revisar conceptos de seguridad y gobernanza.

---

## 🎯 Semana 4: Modo "Exam Readiness" (Simulacros)
*Esta semana el enfoque es la lógica del examen y la gestión del tiempo.*

### Lunes y Martes: Curso Oficial de Preparación (2 hrs)
*   Realizar el curso **Exam Readiness: AWS Certified Developer - Associate** en Skill Builder.

### Miércoles: FAQs y Documentación (1 hr)
*   Leer las preguntas frecuentes (FAQs) oficiales de AWS sobre **DynamoDB, Lambda y API Gateway**.

### Jueves: Simulacro de Examen (2 hrs)
*   Realizar el **Official Practice Question Set** en Skill Builder. 
*   **Nota:** Documentar cada pregunta fallida para estudio dirigido.

### Viernes: Refuerzo de Debilidades (1.5 hrs)
*   Estudiar únicamente los temas con bajo desempeño. Repasar sintaxis de políticas IAM y plantillas CloudFormation.

### 🚀 Fin de semana
*   Descanso total. Programar y presentar el examen oficial.

---

## 💡 3 Consejos de Éxito para los Coders

1.  **No memorices la consola:** La interfaz web cambia. Prioriza entender el **CLI/SDK** de AWS y cómo se integra en tu lenguaje (Java, Node, C#, etc.).
2.  **La simplicidad es clave:** Si una respuesta sugiere configuración manual compleja y otra propone un servicio administrado (Beanstalk, Fargate), AWS suele preferir la opción de **menor esfuerzo operativo**.
3.  **Aplica a tus proyectos:** Intenta desplegar tus proyectos del clan en la **Capa Gratuita**. Experimentar con errores reales fija el conocimiento mejor que cualquier curso.

---
*“Un desarrollador certificado por AWS no solo escribe código, diseña sistemas resilientes.”* 🚀
