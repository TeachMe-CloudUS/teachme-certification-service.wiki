## Visión General

El **Servicio de Certificación** gestiona la creación, administración y eliminación de certificados para estudiantes que han completado un curso con éxito en la plataforma **TeachMe**. La API permite la generación de certificados digitales, su almacenamiento seguro y la interacción con otros servicios como **Student-Service** y **Notification-Service**.

### Responsabilidades Principales

- **Generación de Certificados**: Crear certificados digitales firmados en formato PDF para estudiantes que han completado un curso.
- **Disponibilidad de Certificados**: Proporcionar los certificados generados a los estudiantes para su descarga directa o mediante un enlace.
- **Modificación de Certificados**: Permitir modificar certificados ya emitidos, por ejemplo, para corregir nombres o apellidos.
- **Eliminación de Certificados**: Ofrecer la posibilidad de eliminar todos los certificados de un estudiante o certificados específicos de un curso.
- **Almacenamiento Seguro**: Los certificados se almacenan de manera segura en **Azure Blob Storage**.
- **Notificación de Eventos**: Enviar eventos como `CertificateCreatedEvent` para notificar a otros servicios como **Notification-Service**.
- **Integración con Otros Servicios**: Se integra con servicios como **Student-Service** para realizar un seguimiento del progreso de los estudiantes y enviar notificaciones.

### Endpoints de la API

#### 1. Certificar a un Estudiante

- **Endpoint**: `POST /api/v1/certify`
- **Descripción**: Genera un certificado para un estudiante que ha completado un curso con éxito.
- **Respuesta**:
  - **Éxito (201)**: Certificado creado correctamente.
  - **Error (409)**: El certificado ya existe.
  - **Error (400)**: Datos de solicitud inválidos.

#### 2. Obtener Todos los Certificados de un Estudiante

- **Endpoint**: `GET /api/v1/certificates/<student_id>`
- **Descripción**: Obtiene todos los certificados de un estudiante específico.
- **Respuesta**:
  - **Éxito (200)**: Lista de certificados.
  - **No encontrado (404)**: No se encontraron certificados para el estudiante.

#### 3. Obtener Certificado para un Curso Específico

- **Endpoint**: `GET /api/v1/certificates/<student_id>/<course_id>`
- **Descripción**: Obtiene el certificado de un estudiante para un curso específico.
- **Respuesta**:
  - **Éxito (200)**: Certificado.
  - **No encontrado (404)**: Certificado no encontrado.

#### 4. Eliminar Todos los Certificados de un Estudiante

- **Endpoint**: `DELETE /api/v1/certificates/<student_id>`
- **Descripción**: Elimina todos los certificados de un estudiante específico.
- **Respuesta**:
  - **Éxito (200)**: Número de certificados eliminados.
  - **No encontrado (404)**: No se encontraron certificados para el estudiante.
  - **Error (500)**: Error en el servidor al eliminar los certificados.

#### 5. Eliminar Certificado de un Curso Específico

- **Endpoint**: `DELETE /api/v1/certificate/<student_id>/<course_id>`
- **Descripción**: Elimina el certificado de un curso específico para un estudiante.
- **Respuesta**:
  - **Éxito (200)**: Certificado eliminado correctamente.
  - **No encontrado (404)**: Certificado no encontrado.
  - **Error (500)**: Error en el servidor al eliminar el certificado.

#### 6. Actualizar Certificado

- **Endpoint**: `PUT /api/v1/certificate/<student_id>/<course_id>`
- **Descripción**: Actualiza un certificado (por ejemplo, para corregir el nombre).
- **Respuesta**:
  - **Éxito (200)**: Certificado actualizado correctamente.
  - **Error (400)**: Error al actualizar el certificado.
  - **Error (500)**: Error en el servidor al actualizar el certificado.

### Manejo de Errores

- **400 Bad Request**: Si la solicitud contiene datos inválidos o incompletos.
- **404 Not Found**: Si no se encuentran certificados para el estudiante o curso indicado.
- **409 Conflict**: Si el certificado ya existe.
- **500 Internal Server Error**: Si ocurre un error en el servidor.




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



# **Frontend**

El frontend de la plataforma TeachMe proporciona una experiencia uniforme y consistente en toda la aplicación. A continuación, se describe el flujo del proceso, desde la visualización del curso hasta la obtención de los certificados, con imágenes que ilustran cada paso.

---

### **Vista del Curso**

Al seleccionar un curso en la plataforma, se muestra una vista detallada con la descripción del curso, las horas de contenido y las lecciones disponibles. El estudiante puede navegar por las lecciones, completarlas y, una vez terminado, marcar el curso como completado. Esto se logra haciendo clic en los tres puntos del curso para desplegar la opción, o directamente en el botón verde **"Complete Course"** que aparece al finalizar todas las lecciones.

<img width="1000" alt="Completed_Course_View" src="https://github.com/user-attachments/assets/a73e52e4-f5f8-45d6-99c3-6f1847ffbbc1" /><br>

En esta imagen, podemos observar la interfaz principal del curso **Fundamentals of Sleep Schedules**, con la posibilidad de completar el curso una vez que se han revisado todas las lecciones.

---

### **Finalización del Curso**

Una vez que el estudiante marca todas las lecciones como completadas, puede hacer clic en el botón "Complete Course". Esto activa una animación con confeti en la pantalla, indicando que el curso se completó exitosamente. Además, el estudiante recibe una notificación informándole que el certificado correspondiente ha sido generado y está disponible.

<img width="1000" alt="Completed_Course_View" src="https://github.com/user-attachments/assets/7bfdf5ef-8535-422b-acd3-166119493f02" /><br>
 <br>
La imagen muestra la animación de confeti que celebra la finalización del curso, lo que mejora la experiencia del usuario al darle un toque interactivo y motivador.

---

### **Vista de Certificados**

En la sección de certificados, el estudiante puede ver todos los certificados obtenidos. La interfaz presenta los certificados con un diseño limpio, y ofrece la opción de descargarlos directamente desde esta vista, proporcionando comodidad y accesibilidad.

<img width="1000" alt="Certificates View" src="https://github.com/user-attachments/assets/af207029-38ed-42d0-9f1d-6cf9f8894d9f" /> <br>
En esta imagen se observa la sección de certificados, donde el estudiante puede ver su certificado correspondiente al curso **Fundamentals of Sleep Schedules** y descargarlo en formato PDF.

---

### Documentación de las operaciones de la API con Swagger

Swagger API ha sido integrado en el servicio de certificación utilizando el paquete de Python **Flasgger**. Esto permite que las API sean documentadas y probadas de manera interactiva, mejorando la usabilidad para los desarrolladores.

---

<img width="1000" alt="Swagger Overview" src="https://github.com/user-attachments/assets/de795960-22dc-4a2c-bd03-d59018d19dd2" /> <br>
En esta imagen se puede observar el resumen de los endpoints disponibles en nuestro servicio de certificación.

---

<img width="1000" alt="Swagger Detail" src="https://github.com/user-attachments/assets/e9c356cc-30a0-406c-8151-fa2c9494b3bb" /> <br>
Esta imagen muestra el endpoint para recuperar los certificados, que incluye los parámetros `student_id` y `course_id`. Estos parámetros se utilizan para recuperar un certificado específico, y el endpoint puede ejecutarse directamente desde la interfaz de Swagger.


### Integración con TeachMe
El servicio está completamente integrado con la plataforma TeachMe. Los estudiantes pueden:
- Ver sus certificados en la vista de cursos completados.
- Descargar certificados directamente desde la aplicación.
- Recibir notificaciones en tiempo real sobre nuevos certificados disponibles.

## Desafíos en la Implementación

El proyecto fue desarrollado utilizando **Flask/Python**, lo que presentó algunas dificultades, especialmente en términos de integración con otros sistemas. Aunque Flask es un framework flexible y ligero, la implementación de múltiples integraciones manuales resultó ser más compleja de lo esperado. Esto incrementó la complejidad y los tiempos de desarrollo.

Para futuros proyectos, se recomienda considerar el uso de una tecnología diferente que proporcione una mejor integración y una estructura más sencilla. Un marco de trabajo más centrado en microservicios o una plataforma que ofrezca más soporte nativo para integraciones podría ser una opción más adecuada.

## Desafíos y Tiempo de Desarrollo

El tiempo invertido en el proyecto fue significativo debido a los desafíos en la implementación y a la falta de experiencia en proyectos similares. A continuación, se detallan los tiempos estimados dedicados por cada miembro del equipo:

- **Julian**: 95 horas
- **Lydia**: 120 horas

Debido a la menor experiencia en este tipo de proyectos, el **relación entre el tiempo invertido y el resultado obtenido** no fue óptima. Sin embargo, el proyecto brindó una gran oportunidad para aprender y mejorar las habilidades en el desarrollo de microservicios y la integración de sistemas. Estos desafíos nos sirvieron para ganar valiosa experiencia que será útil en futuros proyectos..


