## API REST del Servicio de Certificación

### Responsabilidades Principales
El microservicio de Certificación gestiona la generación y administración de certificados para los estudiantes que completan un curso en la plataforma **TeachMe**. Sus principales responsabilidades incluyen:
- Creación de certificados en formato PDF, firmados digitalmente para asegurar su autenticidad.
- Almacenamiento seguro de certificados en Azure Blob Storage.
- Publicación de eventos para notificar sobre nuevos certificados.
- Integración con otros servicios de la plataforma, como Student-Service y Notification-Service.

### Funciones Principales
1. **Certificar Estudiante**
   - **Endpoint:** `POST /certify`
   - **Descripción:** Genera un certificado en formato PDF para un estudiante que haya completado un curso exitosamente.
   - **Lógica:** Crea el certificado firmado y almacena el enlace en MongoDB.

2. **Consultar Certificados**
   - **Endpoint:** `GET /certificates/{studentId}`
   - **Descripción:** Recupera todos los certificados asociados a un estudiante o un certificado específico de un curso.
   - **Lógica:** Valida la existencia del estudiante y retorna los certificados almacenados.

3. **Actualizar Certificado**
   - **Endpoint:** `PUT /certificates/{certificateId}`
   - **Descripción:** Actualiza un certificado existente, como en casos de corrección de apellidos.
   - **Lógica:** Genera un nuevo certificado con los nuevos apellidos y elimina el anterior.

4. **Eliminar Certificado**
   - **Endpoint:** `DELETE /certificates/{certificateId}`
   - **Descripción:** Elimina un certificado de la base de datos y su correspondiente archivo en el almacenamiento.

5. **Gestión de Eventos**
   - **Ejemplo:** `CertificateCreatedEvent` notifica al Notification-Service sobre la creación de un nuevo certificado.

6. **Escucha de Eventos**
   - **Ejemplo:** `CourseCompletedEvent` es recibido del Student-Service para iniciar automáticamente la creación de un certificado.

### Tecnologías y Arquitectura
- **Base de Datos:** MongoDB para almacenar metadatos y enlaces a los certificados.
- **Almacenamiento en la Nube:** Azure Blob Storage para asegurar la disponibilidad y escalabilidad de los certificados.
- **Control de Versiones:** Gestión del código fuente con GitHub.
- **Automatización de Pruebas:** Uso de GitHub Actions para pruebas unitarias e integración.
- **Contenedores:** Docker para crear una imagen del servicio y garantizar despliegues consistentes.
- **Notificaciones:** Kafka para generar eventos que se integran con Notification-Service.

### Pruebas e Integraciones
- **Pruebas de Componentes:** Validación de APIs y base de datos con casos positivos y negativos.
- **Pruebas de Integración:** Verificación de la interacción con MongoDB y Azure Blob Storage.
- **Pruebas End-to-End:** Uso de Cypress para validar la funcionalidad de visualización de certificados en la interfaz de usuario.
- **Validación de Datos:** Modelos robustos para garantizar la integridad de datos de estudiantes y cursos.

### Integración con TeachMe
El servicio está completamente integrado con la plataforma TeachMe. Los estudiantes pueden:
- Ver sus certificados en la vista de cursos completados.
- Descargar certificados directamente desde la aplicación.
- Recibir notificaciones en tiempo real sobre nuevos certificados disponibles.

### Publicación y Disponibilidad
- **Certificados Firmados:** Todos los certificados generados incluyen una firma digital para asegurar su autenticidad.
- **Escalabilidad:** La arquitectura está diseñada para manejar grandes volúmenes de solicitudes y datos.
- **Despliegue en la Nube:** Implementación optimizada para asegurar disponibilidad y rendimiento.