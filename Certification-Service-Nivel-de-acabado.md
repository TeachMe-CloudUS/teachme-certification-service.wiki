El **Certification-Service** es responsable de la creación y gestión de certificados para estudiantes que han completado con éxito un curso en la plataforma **TeachMe**. Su función principal es certificar a los estudiantes mediante la generación de un certificado firmado en formato PDF. La información sobre los estudiantes, los cursos y el enlace al certificado PDF se almacena en MongoDB, mientras que los archivos de los certificados se guardan en Azure Blob Storage. El microservicio incluye diversas operaciones, como la certificación de un estudiante, la recuperación de certificados anteriores, la actualización del apellido de un estudiante y la eliminación de certificados. Además, el servicio cuenta con mecanismos de validación y control para garantizar que el proceso de certificación se lleve a cabo correctamente.

## Nivel de acabado

El servicio de certificación está diseñado con una arquitectura robusta y moderna, aprovechando diversas tecnologías para asegurar su funcionalidad y escalabilidad. **Así que hemos logrado un viel hasta 9 puntos**. (Las evidencias se pueden ver en la página de la documentación principal):

- **Almacenamiento de Enlaces con MongoDB**: MongoDB, una base de datos NoSQL, se utiliza para almacenar todos los metadatos (datos de los estudiantes, datos de los cursos) y los enlaces a los certificados generados. Esto permite un acceso rápido y eficiente a los datos.
- **Almacenamiento de Certificados en Azure Blob Storage**: Los certificados en formato PDF se almacenan en Azure Blob Storage. Esta solución de almacenamiento en la nube garantiza la disponibilidad, seguridad y escalabilidad necesarias para manejar grandes volúmenes de datos.
- **Control de Versiones con GitHub**: El desarrollo del servicio se gestiona mediante GitHub, lo que facilita la colaboración entre los desarrolladores y mantiene un control preciso de las versiones del código fuente.
- **Pruebas Automáticas con GitHub Actions**: Para asegurar la calidad del software, se implementan pruebas automáticas utilizando GitHub Actions. Estas pruebas incluyen tanto pruebas unitarias como de integración, garantizando que cada componente del sistema funcione correctamente.
- **Implementación con Docker**: Se ha creado una imagen de Docker del servicio, la cual se despliega en DockerHub. Esto permite que el servicio sea fácilmente desplegable en diferentes entornos de manera consistente.
- **Pruebas de Componentes**: Las principales componentes del servicio, como la base de datos y las APIs, son sometidas a pruebas tanto positivas como negativas para verificar su comportamiento en diversas situaciones.
- **Pruebas de Integración con la Base de Datos**: La integración con MongoDB es verificada automáticamente también como parte del flujo de trabajo de GitHub Actions, asegurando que el servicio interactúe correctamente con la base de datos.
- **Integración en la Aplicación TeachMe**: El servicio está completamente integrado en la aplicación TeachMe. Desde la vista de cursos completados de un estudiante, este puede ver los cursos que ha finalizado y, mediante un botón, acceder y descargar el certificado correspondiente.
- **Gestión de Certificados por Estudiante**: Los estudiantes tienen la posibilidad de consultar todos sus certificados o buscar un certificado específico de un curso en particular, ofreciendo flexibilidad y accesibilidad.(API Rest con GET, POST, PUT y DELETE)
- **Generación de Eventos y Notificaciones**: Cada vez que se crea un certificado, el servicio genera un evento de Kafka. Este evento desencadena una notificación a través del Notification-Service, que se muestra en el frontend de la aplicación, informando al estudiante sobre el nuevo certificado disponible.
- **Escucha de Eventos Course-Completed**: El servicio está configurado para escuchar el evento **Course-Completed** del Student-Service. Cuando un estudiante completa un curso, el servicio genera automáticamente el certificado correspondiente.
- **Validación de Datos de Estudiantes y Cursos**: El servicio incluye un modelo de datos para estudiantes y cursos que valida la integridad y precisión de los datos antes de su procesamiento, asegurando que los identificadores, los datos personales y los cursos sean correctos y estén completos.
- **Pruebas de IU**: Las pruebas de interfaz de usuario se realizan con **Cypress** como pruebas de complementos y extremo a extremo (**End-to-End**), verificando específicamente la funcionalidad de visualización de certificados para garantizar el correcto funcionamiento de la interfaz.

## Desafíos en la Implementación

El proyecto fue desarrollado utilizando **Flask/Python**, lo que presentó algunas dificultades, especialmente en términos de integración con otros sistemas. Aunque Flask es un framework flexible y ligero, la implementación de múltiples integraciones manuales resultó ser más compleja de lo esperado. Esto incrementó la complejidad y los tiempos de desarrollo.

Para futuros proyectos, se recomienda considerar el uso de una tecnología diferente que proporcione una mejor integración y una estructura más sencilla. Un marco de trabajo más centrado en microservicios o una plataforma que ofrezca más soporte nativo para integraciones podría ser una opción más adecuada.

## Desafíos y Tiempo de Desarrollo

El tiempo invertido en el proyecto fue significativo debido a los desafíos en la implementación y a la falta de experiencia en proyectos similares. A continuación, se detallan los tiempos estimados dedicados por cada miembro del equipo:

- **Julian**: 95 horas
- **Lydia**: 120 horas

Debido a la menor experiencia en este tipo de proyectos, el **relación entre el tiempo invertido y el resultado obtenido** no fue óptima. Sin embargo, el proyecto brindó una gran oportunidad para aprender y mejorar las habilidades en el desarrollo de microservicios y la integración de sistemas. Estos desafíos nos sirvieron para ganar valiosa experiencia que será útil en futuros proyectos..