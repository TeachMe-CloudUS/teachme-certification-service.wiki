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



### Tecnologías


- **Base de Datos:** MongoDB para almacenar metadatos y enlaces a los certificados.
- **Almacenamiento en la Nube:** Azure Blob Storage para asegurar la disponibilidad y escalabilidad de los certificados.
- **Control de Versiones:** Gestión del código fuente con GitHub.
- **Automatización de Pruebas:** Uso de GitHub Actions para pruebas unitarias e integración.
- **Contenedores:** Docker para crear una imagen del servicio y garantizar despliegues consistentes.
- **Notificaciones:** Kafka para generar eventos que se integran con Notification-Service.

### Arquitectura
![image](https://github.com/user-attachments/assets/e20f8a14-9df1-41bc-866f-d1fa8c911f8d)
---

### **Interacción del usuario**
- Un estudiante o usuario interactúa con la aplicación web (frontend) por medio de una solicitud HTTP.
- Estas solicitudes pueden incluir acciones como la consulta de certificados existentes, la descarga de certificados, o la generación de nuevos certificados tras completar un curso.


### **Certificación y almacenamiento**
- El **Certification-Service** procesa estas solicitudes. Este servicio incluye varios componentes:
  - **Certificate Generator**: Genera certificados en formato PDF para los estudiantes que completan los cursos con éxito.
  - **PDF Signer**: Firma digitalmente los certificados para garantizar su autenticidad.
- Los metadatos (información del estudiante, curso y enlace al certificado) se almacenan en **MongoDB**.
- Los certificados en formato PDF se almacenan físicamente en **Azure Blob Storage**, garantizando su disponibilidad y seguridad.

### **Eventos Kafka**
- El Certification-Service está conectado a **Kafka**, que se utiliza como sistema de mensajería.
  - Cuando un estudiante completa un curso, se genera un evento **course-completed** que se publica en Kafka.
  - Cuando se crea un nuevo certificado, se genera un evento **certificate-created** que también se publica en Kafka.

### **Consumidores de Kafka**
- **Student-Service**:
  - Consume eventos **course-completed** para identificar cuando un estudiante finaliza un curso.
  - Consume eventos **certificate-created** para actualizar su información y permitir al estudiante acceder a sus certificados.
- **Notification-Service**:
  - Consume eventos **certificate-created** para enviar notificaciones al estudiante, informándole que su nuevo certificado está disponible.

---
### Pruebas e Integraciones
La ejecución de **GitHub Actions** permite la validación automatizada de las funcionalidades principales del servicio. Se realizan pruebas de componentes para validar las APIs y la base de datos con casos positivos y negativos, además de pruebas de integración que verifican la interacción con MongoDB. Estas pruebas aseguran que todas las partes del sistema operen de manera consistente y sin errores.

<img width="1000" alt="GitHub-Actions" src="https://github.com/user-attachments/assets/2b206f9b-7b83-4b3a-9453-64e80d14d4cd" /> <br>
La imagen muestra la ejecución del flujo de trabajo de **GitHub Actions** con pruebas automáticas, incluyendo tanto pruebas de componentes como pruebas de integración.

Además, se implementaron modelos de validación para garantizar la integridad de los datos de estudiantes y cursos. Para la interfaz de usuario, se utilizaron pruebas automatizadas con Cypress, lo que asegura que todas las funcionalidades relacionadas con la visualización y acceso a los certificados operen correctamente.

<img width="1000" alt="UI-E-E-Test" src="https://github.com/user-attachments/assets/aaad1695-acee-4c56-95cb-c6f1548675b4" /> <br>
La imagen anterior muestra una **prueba de extremo a extremo** ejecutada con Cypress, que simula el flujo completo del usuario desde el registro hasta la página final donde se muestran todos los certificados. Estas pruebas garantizan que los usuarios puedan navegar y acceder a sus certificados de manera fluida y sin problemas.

También se realizaron pruebas específicas para componentes clave de la interfaz, como el botón de descarga de certificados. Estas pruebas aseguran que los certificados se muestren correctamente y que el botón de descarga funcione como se espera, fortaleciendo la experiencia de usuario.

<img width="1000" alt="UI-Component-Test" src="https://github.com/user-attachments/assets/3277c286-f9a6-4080-a5a5-5e7e5a39c2ad" /> <br>
La imagen anterior muestra una **prueba de componente** ejecutada con Cypress para validar la funcionalidad específica de la descarga de certificados.



### Integración con TeachMe
El servicio está completamente integrado con la plataforma TeachMe. Los estudiantes pueden:
- Ver sus certificados en la vista de cursos completados.
- Descargar certificados directamente desde la aplicación.
- Recibir notificaciones en tiempo real sobre nuevos certificados disponibles.
