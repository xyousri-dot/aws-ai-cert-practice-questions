---
title: "Examen SAP-C03: preguntas en español 2026 con respuestas"
description: "Preguntas del examen SAP-C03 en español 2026, gratis y con respuestas explicadas. 10 preguntas originales de AWS Solutions Architect Professional."
last_modified_at: 2026-12-13
---

# SAP-C03 (español): 10 preguntas de práctica con explicación

10 preguntas originales para el examen **AWS Certified Solutions Architect – Professional, en español**, escritas a partir de la [guía oficial del examen](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html). Cada pregunta tiene la explicación de todas las opciones y un enlace a la documentación de AWS. No son preguntas reales del examen.

## Preguntas

### Pregunta 1 (Diseño e implementación de arquitecturas creadas para la nube)

Una empresa de streaming deportivo quiere difundir actualizaciones de resultados en directo a hasta dos millones de clientes web y móviles conectados que se suscriben a canales por partido. El equipo no quiere almacenar ni administrar los ID de conexión ni escribir código de distribución. ¿Qué opción sin servidor es la más adecuada?

- **A.** AWS AppSync Events con un espacio de nombres de canal por partido al que los clientes se suscriben mediante WebSockets.
- **B.** Una WebSocket API de API Gateway con una función Lambda que recorra todos los ID de conexión de DynamoDB.
- **C.** Notificaciones push móviles de Amazon SNS para cada cambio de resultado.
- **D.** Un Application Load Balancer con sesiones persistentes delante de instancias EC2 que ejecuten Socket.IO con un adaptador de Redis.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: A**

AWS AppSync Events ofrece publicación/suscripción en tiempo real administrada mediante WebSockets, con canales y distribución gestionados por el servicio.

- **A:** Correcto. AppSync Events proporciona publicación/suscripción administrada y sin servidor por WebSocket con canales, sin código de gestión de conexiones.
- **B:** Incorrecto. Funciona, pero obliga al equipo a administrar los ID de conexión y escribir la lógica de distribución a una escala muy alta.
- **C:** Incorrecto. Las notificaciones push no están diseñadas para suscripciones web continuas de baja latencia por canal.
- **D:** Incorrecto. Esto requiere ejecutar y escalar servidores, lo que el equipo quiere evitar.

Fuente: https://docs.aws.amazon.com/es_es/appsync/latest/eventapi/event-api-welcome.html

</details>

### Pregunta 2 (Diseño e implementación de arquitecturas creadas para la nube)

Un equipo de operaciones de ventas quiere que los datos de oportunidades de Salesforce y los tickets de Zendesk se copien en Amazon S3 cada hora para la analítica, con asignación y filtrado de campos, sin escribir ni alojar código de integración. ¿Qué servicio debe usar el arquitecto?

- **A.** AWS DataSync con Salesforce como ubicación de origen.
- **B.** Amazon AppFlow con flujos programados hacia S3.
- **C.** Una función Lambda por aplicación SaaS que llame a la API de cada proveedor, gestione la paginación y la actualización de tokens, y escriba los resultados en S3.
- **D.** Trabajos ETL de streaming de AWS Glue que lean la interfaz web de Salesforce.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: B**

Amazon AppFlow transfiere datos entre aplicaciones SaaS y servicios de AWS sin código.

- **A:** Incorrecto. DataSync traslada archivos entre sistemas de almacenamiento, no registros de aplicaciones SaaS.
- **B:** Correcto. AppFlow es un servicio de integración administrado para aplicaciones SaaS, con programación, asignación y filtrado.
- **C:** Incorrecto. Esto requiere escribir y mantener código de integración, algo que el equipo quiere evitar.
- **D:** Incorrecto. Glue no extrae datos de interfaces web, y los trabajos de streaming son innecesarios para lotes horarios.

Fuente: https://docs.aws.amazon.com/es_es/appflow/latest/userguide/what-is-appflow.html

</details>

### Pregunta 3 (Diseño e implementación de arquitecturas creadas para la nube)

Un bufete de abogados ejecuta una única base de conocimiento de Amazon Bedrock para documentos de cinco áreas de práctica. Los usuarios solo deben recibir respuestas basadas en documentos de su propia área, y el bufete no quiere cinco bases de conocimiento separadas. Cada documento ya tiene una etiqueta practice_group en su archivo de metadatos. ¿Qué debe implementar el arquitecto?

- **A.** Aumentar el número de resultados recuperados para que siempre se incluyan los documentos del grupo correcto.
- **B.** Crear un rol de IAM distinto por área de práctica con una política idéntica sobre la base de conocimiento y cambiar de rol en la aplicación.
- **C.** Anteponer a cada pregunta el área de práctica del usuario para que el modelo ignore los demás documentos.
- **D.** Un filtro de metadatos sobre practice_group, establecido a partir de los atributos del usuario, en cada llamada de recuperación.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: D**

Las bases de conocimiento admiten el filtrado por metadatos en el momento de la consulta, que suele usarse para el acceso a documentos por grupo o por inquilino en una base de conocimiento compartida.

- **A:** Incorrecto. Más resultados aumentan el costo y siguen incluyendo documentos de otros grupos.
- **B:** Incorrecto. IAM controla el acceso a la base de conocimiento en su conjunto, no a documentos individuales en los resultados de recuperación.
- **C:** Incorrecto. Las instrucciones de la solicitud no restringen qué fragmentos se recuperan y son fáciles de eludir.
- **D:** Correcto. El filtrado por metadatos restringe la recuperación a los fragmentos que coinciden con el filtro, antes de la generación.

Fuente: https://docs.aws.amazon.com/es_es/bedrock/latest/userguide/kb-test-config.html

</details>

### Pregunta 4 (Seguridad, cumplimiento y gobernanza)

Una empresa debe poder hacer que los datos sean ilegibles de inmediato en una emergencia eliminando el material de claves de AWS KMS, sin esperar el periodo mínimo de eliminación de claves de 7 días. Las claves deben poder usarse con el cifrado de S3 y RDS. ¿Qué debe recomendar el arquitecto?

- **A.** Deshabilitar las claves administradas por AWS.
- **B.** Cifrado SSE-S3 con políticas de bucket que denieguen todas las lecturas durante una emergencia y que se retiren cuando termine.
- **C.** Claves de KMS con material de claves importado (BYOK), cuyo material se puede eliminar de inmediato.
- **D.** Claves de KMS estándar con un periodo de eliminación de 7 días.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: C**

Con material de claves importado se puede eliminar el material bajo demanda, lo que hace que la clave de KMS quede inutilizable de inmediato.

- **A:** Incorrecto. Los clientes no pueden deshabilitar ni eliminar las claves administradas por AWS.
- **B:** Incorrecto. Cualquiera con permisos puede revertir las políticas; los datos no son ilegibles criptográficamente.
- **C:** Correcto. La eliminación del material de claves importado surte efecto de inmediato y puede volver a importarse más adelante si es necesario.
- **D:** Incorrecto. La eliminación programada tiene un periodo de espera mínimo de 7 días.

Fuente: https://docs.aws.amazon.com/es_es/kms/latest/developerguide/importing-keys.html

</details>

### Pregunta 5 (Seguridad, cumplimiento y gobernanza)

Un bucket de datos recibe objetos de cuentas de socios. Algunos objetos son propiedad de quienes los cargan, por lo que el propietario del bucket no puede leerlos, y el equipo de seguridad quiere que todo el acceso se controle solo mediante políticas, con cifrado bajo la clave de KMS de la empresa. ¿Qué DOS configuraciones debe aplicar el arquitecto? (Seleccione DOS.)

- **A.** Establecer S3 Object Ownership en "propietario del bucket obligatorio" (bucket owner enforced).
- **B.** Establecer el cifrado predeterminado SSE-KMS con la clave de la empresa y permitir que los socios usen la clave en su política de clave.
- **C.** Exigir a los socios que establezcan ACL public-read en las cargas.
- **D.** Habilitar S3 Transfer Acceleration.
- **E.** Replicar los objetos de cada socio en un segundo bucket propiedad de la empresa.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuestas correctas: A, B**

La opción de propietario del bucket obligatorio simplifica la propiedad, y el cifrado SSE-KMS predeterminado aplica la clave de la empresa a los objetos cargados.

- **A:** Correcto. Las ACL se deshabilitan y el propietario del bucket es propietario de todos los objetos.
- **B:** Correcto. Los objetos se cifran con la clave de la empresa al cargarse.
- **C:** Incorrecto. Esto expone los datos.
- **D:** Incorrecto. La aceleración no cambia la propiedad ni el cifrado.
- **E:** Incorrecto. La replicación añade costos y no corrige el bucket de origen.

Fuente: https://docs.aws.amazon.com/es_es/AmazonS3/latest/userguide/about-object-ownership.html

</details>

### Pregunta 6 (Seguridad, cumplimiento y gobernanza)

Un banco va a lanzar un chatbot para clientes en Amazon Bedrock. El bot debe rechazar los consejos de inversión, bloquear el contenido de odio o violento tanto en las solicitudes como en las respuestas y enmascarar los números de cuenta de los clientes en las respuestas. ¿Qué solución cumple estos requisitos con el MENOR código personalizado?

- **A.** Ajustar el modelo con conversaciones aprobadas.
- **B.** Escribir una función Lambda con expresiones regulares que examine cada respuesta antes de enviarla al cliente y reescriba cualquier contenido no deseado.
- **C.** Añadir instrucciones a la solicitud del sistema que pidan al modelo que se comporte.
- **D.** Una barrera de protección de Bedrock con un tema denegado para los consejos de inversión, filtros de contenido y enmascaramiento de los números de cuenta.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: D**

Amazon Bedrock Guardrails aplica temas denegados, filtros de contenido, filtros de palabras, filtros de información confidencial y comprobaciones de fundamentación a las solicitudes y respuestas.

- **A:** Incorrecto. El ajuste fino no garantiza el bloqueo y queda fuera del alcance.
- **B:** Incorrecto. Los filtros personalizados son difíciles de mantener y no detectan categorías semánticas como los consejos.
- **C:** Incorrecto. Las instrucciones de la solicitud pueden eludirse y no son un control fiable.
- **D:** Correcto. Las barreras de protección proporcionan temas denegados configurables, filtros de contenido y enmascaramiento de PII para las entradas y salidas.

Fuente: https://docs.aws.amazon.com/es_es/bedrock/latest/userguide/guardrails.html

</details>

### Pregunta 7 (Excelencia operativa y automatización)

Una empresa quiere una instrumentación independiente del proveedor para trazas y métricas en servicios Java y Python en EKS y Lambda, que envíe los datos a X-Ray y CloudWatch con la opción de cambiar de backend más adelante. ¿Qué debe recomendar el arquitecto?

- **A.** AWS Distro for OpenTelemetry (ADOT).
- **B.** Eventos de datos de CloudTrail.
- **C.** Registros de flujo de VPC.
- **D.** Un agente propietario por lenguaje escrito por el equipo interno, que debe mantenerse en cada actualización del runtime.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: A**

ADOT proporciona recopilación basada en OpenTelemetry para trazas y métricas con integraciones de AWS.

- **A:** Correcto. ADOT se basa en OpenTelemetry y puede exportar a varios backends.
- **B:** Incorrecto. CloudTrail no traza aplicaciones.
- **C:** Incorrecto. Los registros de flujo muestran el tráfico de red.
- **D:** Incorrecto. Los agentes personalizados añaden trabajo.

Fuente: https://docs.aws.amazon.com/es_es/xray/latest/devguide/xray-services-adot.html

</details>

### Pregunta 8 (Excelencia operativa y automatización)

Las métricas del backend de una aplicación web están en buen estado, pero los usuarios de algunos países informan de cargas lentas de las páginas y errores de JavaScript. El equipo quiere datos de rendimiento y errores del lado del cliente. ¿Qué debe añadir el arquitecto?

- **A.** CloudWatch RUM (monitoreo de usuarios reales).
- **B.** Registros de flujo de VPC.
- **C.** CloudTrail.
- **D.** Más instancias de backend en la región principal para reducir el tiempo de respuesta del servidor para todos los usuarios del mundo.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: A**

CloudWatch RUM ofrece visibilidad de la experiencia real de los usuarios en las aplicaciones web.

- **A:** Correcto. RUM recopila el rendimiento y los errores del lado del cliente de usuarios reales.
- **B:** Incorrecto. Los registros de flujo no muestran errores del navegador.
- **C:** Incorrecto. CloudTrail registra las llamadas a la API.
- **D:** Incorrecto. Escalar el backend no revela los problemas del cliente.

Fuente: https://docs.aws.amazon.com/es_es/AmazonCloudWatch/latest/monitoring/CloudWatch-RUM.html

</details>

### Pregunta 9 (Diseño de arquitecturas optimizadas en costos)

Las cargas de trabajo privadas transfieren 200 TB al mes desde y hacia Amazon S3 en la misma región a través de gateways NAT. Los cargos de procesamiento de datos de NAT son un costo importante. ¿Cuál es el cambio más rentable?

- **A.** Usar puntos de enlace de interfaz para S3 para todo el tráfico.
- **B.** Reemplazar las gateways NAT por instancias NAT en instancias EC2 grandes dimensionadas para el rendimiento máximo de S3.
- **C.** Trasladar las cargas de trabajo a subredes públicas.
- **D.** Añadir un punto de enlace de VPC de gateway para S3 a las tablas de enrutamiento.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: D**

Los puntos de enlace de VPC de gateway para S3 y DynamoDB son gratuitos y eliminan los cargos de procesamiento de datos de la gateway NAT para ese tráfico.

- **A:** Incorrecto. Los puntos de enlace de interfaz tienen cargos por hora y por GB, a diferencia de los puntos de enlace de gateway.
- **B:** Incorrecto. Las instancias NAT añaden trabajo de administración y siguen teniendo costos.
- **C:** Incorrecto. Esto expone las cargas de trabajo y cambia la postura de seguridad.
- **D:** Correcto. Los puntos de enlace de gateway para S3 no tienen cargos por hora ni por procesamiento de datos.

Fuente: https://docs.aws.amazon.com/es_es/vpc/latest/privatelink/vpc-endpoints-s3.html

</details>

### Pregunta 10 (Resiliencia, migración y continuidad del negocio)

Una empresa funciona en modo activo/pasivo en dos regiones. Durante un incidente anterior, las comprobaciones de estado oscilaron y Route 53 conmutó por error una y otra vez. La empresa quiere que los operadores controlen la conmutación por error de forma fiable aunque el plano de control de la región principal esté degradado. ¿Qué debe usar el arquitecto?

- **A.** Los controles de enrutamiento de Amazon Application Recovery Controller.
- **B.** Usar una función Lambda en la región principal para actualizar el DNS.
- **C.** Editar los registros DNS en la consola de Route 53 durante los incidentes, usando el proceso de gestión de cambios para aprobar cada cambio.
- **D.** Reducir el TTL del DNS a 1 segundo.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: A**

Los controles de enrutamiento de ARC proporcionan una conmutación por error fiable y controlada por los operadores mediante un plano de datos de alta disponibilidad.

- **A:** Correcto. Los controles de enrutamiento ofrecen un interruptor de plano de datos de alta disponibilidad para la conmutación por error.
- **B:** Incorrecto. La función depende de la región degradada.
- **C:** Incorrecto. La consola es una dependencia del plano de control y es lenta durante los incidentes.
- **D:** Incorrecto. El TTL no evita las oscilaciones ni los problemas del plano de control.

Fuente: https://docs.aws.amazon.com/es_es/r53recovery/latest/dg/routing-control.html

</details>

## Más práctica

Curso completo con 6 exámenes de práctica: [AWS Solutions Architect Pro SAP-C03: 6 Exámenes de Práctica (Udemy)](https://www.udemy.com/course/aws-solutions-architect-pro-sap-c03-6-examenes-de-practica/?referralCode=194042605C9382DE95DC)

*Aviso: el curso es nuestro. No está afiliado ni respaldado por AWS. Preguntas escritas con ayuda de IA y comprobadas con la documentación oficial.*

## Más práctica de SAP-C03 y DVA-C03

- [SAP-C03 en español: cómo leer los escenarios largos y 3 preguntas explicadas (dev.to)](https://dev.to/getnivaro/sap-c03-en-espanol-como-leer-los-escenarios-largos-y-3-preguntas-de-practica-explicadas-5afm)
- [SAP-C03 practice questions in English](../sap-c03/)
- [DVA-C03 preguntas en español](../dva-c03-es/)
- [Exámenes de práctica SAP-C03 en español: 6 exámenes completos (Udemy)](https://www.udemy.com/course/aws-solutions-architect-pro-sap-c03-6-examenes-de-practica/?referralCode=194042605C9382DE95DC)

## Preguntas frecuentes sobre el SAP-C03

**¿Se puede hacer el examen SAP-C03 en español?**
Sí. El SAP-C03 está disponible en español (Latinoamérica), además de inglés, japonés, coreano, portugués (Brasil) y chino simplificado.

**¿Cuántas preguntas tiene el SAP-C03?**
75 preguntas en 180 minutos. 65 cuentan para la nota y 10 no. La nota mínima para aprobar es 750 sobre 1000.

**¿Son gratis estas preguntas de práctica?**
Sí. Las 10 preguntas de esta página son gratis y cada una explica la respuesta correcta y por qué fallan las demás opciones.

**¿Dónde encuentro exámenes de práctica completos del SAP-C03 en español?**
Los 6 exámenes de práctica del SAP-C03 en español de Rayan Alami en Udemy tienen 75 preguntas cada uno, con explicación de todas las opciones.

<script type="application/ld+json">
{"@context": "https://schema.org", "@type": "FAQPage", "mainEntity": [{"@type": "Question", "name": "¿Se puede hacer el examen SAP-C03 en español?", "acceptedAnswer": {"@type": "Answer", "text": "Sí. El SAP-C03 está disponible en español (Latinoamérica), además de inglés, japonés, coreano, portugués (Brasil) y chino simplificado."}}, {"@type": "Question", "name": "¿Cuántas preguntas tiene el SAP-C03?", "acceptedAnswer": {"@type": "Answer", "text": "75 preguntas en 180 minutos. 65 cuentan para la nota y 10 no. La nota mínima para aprobar es 750 sobre 1000."}}, {"@type": "Question", "name": "¿Son gratis estas preguntas de práctica?", "acceptedAnswer": {"@type": "Answer", "text": "Sí. Las 10 preguntas de esta página son gratis y cada una explica la respuesta correcta y por qué fallan las demás opciones."}}, {"@type": "Question", "name": "¿Dónde encuentro exámenes de práctica completos del SAP-C03 en español?", "acceptedAnswer": {"@type": "Answer", "text": "Los 6 exámenes de práctica del SAP-C03 en español de Rayan Alami en Udemy tienen 75 preguntas cada uno, con explicación de todas las opciones."}}]}
<\/script>

[← Todas las certificaciones](../README.md)
