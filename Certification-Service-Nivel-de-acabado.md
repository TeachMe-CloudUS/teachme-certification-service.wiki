## Nivel de acabado

El servicio de certificación está diseñado con una arquitectura robusta y moderna, aprovechando diversas tecnologías para asegurar su funcionalidad y escalabilidad. **Así que hemos logrado un nivel hasta 9 puntos**:

- **Almacenamiento de Enlaces con MongoDB**: MongoDB, una base de datos NoSQL, se utiliza para almacenar todos los metadatos (datos de los estudiantes, datos de los cursos) y los enlaces a los certificados generados. Esto permite un acceso rápido y eficiente a los datos.
- **Almacenamiento de Certificados en Azure Blob Storage (API Externa)**: Los certificados en formato PDF se almacenan en Azure Blob Storage. Esta solución de almacenamiento en la nube garantiza la disponibilidad, seguridad y escalabilidad necesarias para manejar grandes volúmenes de datos.
- **Control de Versiones con GitHub**: El desarrollo del servicio se gestiona mediante GitHub, lo que facilita la colaboración entre los desarrolladores y mantiene un control preciso de las versiones del código fuente.
- **Pruebas Automáticas con GitHub Actions**: Para asegurar la calidad del software, se implementan pruebas automáticas utilizando GitHub Actions. Estas pruebas incluyen tanto pruebas unitarias como de integración, garantizando que cada componente del sistema funcione correctamente.
- **Implementación con Docker**: Se ha creado una imagen de Docker del servicio, la cual se despliega en DockerHub. Esto permite que el servicio sea fácilmente desplegable en diferentes entornos de manera consistente. El docker-image se puede acceder aquí: lydpayus/teachme-certification-service
- **Pruebas de Componentes**: Las principales componentes del servicio, como la base de datos (7 pruebas) y las APIs (20 pruebas). Son sometidas a pruebas tanto positivas como negativas para verificar su comportamiento en diversas situaciones.
- **Pruebas de Integración con la Base de Datos**: La integración con MongoDB es verificada automáticamente también como parte del flujo de trabajo de GitHub Actions, asegurando que el servicio interactúe correctamente con la base de datos.
- **Integración en la Aplicación TeachMe**: El servicio está completamente integrado en la aplicación TeachMe. Desde la vista de cursos completados de un estudiante, este puede ver los cursos que ha finalizado y, mediante un botón, acceder y descargar el certificado correspondiente.
- **Gestión de Certificados por Estudiante**: Los estudiantes tienen la posibilidad de consultar todos sus certificados o buscar un certificado específico de un curso en particular, ofreciendo flexibilidad y accesibilidad.(API Rest con GET, POST, PUT y DELETE). 
- **Documentación con Swagger**: El API REST es documentando con Swagger.
- **Generación de Eventos y Notificaciones**: Cada vez que se crea un certificado, el servicio genera un evento de Kafka. Este evento desencadena una notificación a través del Notification-Service, que se muestra en el frontend de la aplicación, informando al estudiante sobre el nuevo certificado disponible y también esto permite mandar un correo con esa información. 
- **Escucha de Eventos Course-Completed**: El servicio está configurado para escuchar el Kakfa-evento **Course-Completed** del Student-Service. Cuando un estudiante completa un curso, el servicio genera automáticamente el certificado correspondiente.
- **Validación de Datos de Estudiantes y Cursos**: El servicio incluye un modelo de datos para estudiantes y cursos que valida la integridad y precisión de los datos antes de su procesamiento, asegurando que los identificadores, los datos personales y los cursos sean correctos y estén completos.
- **Frontend con rutas y navegación**: El front end permite solicitar, llamar y visualizar certificados. A través del front end se accede a las principales funcionalidades del servicio. 
- **Pruebas de IU**: Las pruebas de interfaz de usuario se realizan con **Cypress** como pruebas de complementos y extremo a extremo (**End-to-End**), verificando específicamente la funcionalidad de visualización de certificados para garantizar el correcto funcionamiento de la interfaz.

## Desafíos en la Implementación

El proyecto fue desarrollado utilizando **Flask/Python**, lo que presentó algunas dificultades, especialmente en términos de integración con otros sistemas. Aunque Flask es un framework flexible y ligero, la implementación de múltiples integraciones manuales resultó ser más compleja de lo esperado. Esto incrementó la complejidad y los tiempos de desarrollo. Por ejemplo por la documentación con Swagger o otras librerías. 

Para futuros proyectos, se recomienda considerar el uso de una tecnología diferente que proporcione una mejor integración y una estructura más sencilla. Un marco de trabajo más centrado en microservicios o una plataforma que ofrezca más soporte nativo para integraciones podría ser una opción más adecuada.
Parece que una implementación con java habría sido más fácil. 

## Desafíos y Tiempo de Desarrollo

El tiempo invertido en el proyecto fue significativo debido a los desafíos en la implementación y a la falta de experiencia en proyectos similares. A continuación, se detallan los tiempos dedicados por cada miembro del equipo:

- **Julian**: 95 horas
- **Lydia**: 120 horas

Debido a la menor experiencia en este tipo de proyectos, el **relación entre el tiempo invertido y el resultado obtenido** no fue óptima. Al principio, trabajábamos mucho juntos a través de un PC. Más tarde, fue posible dividir mejor las tareas. Sin embargo, el proyecto brindó una gran oportunidad para aprender y mejorar las habilidades en el desarrollo de microservicios y la integración de sistemas. Estos desafíos nos sirvieron para ganar valiosa experiencia que será útil en futuros proyectos y trabajos. 