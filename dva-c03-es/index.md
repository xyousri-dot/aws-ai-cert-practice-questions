---
title: "Examen DVA-C03: preguntas en español 2026 con respuestas"
description: "Preguntas del examen DVA-C03 en español 2026, gratis y con respuestas explicadas. 10 preguntas originales de AWS Developer Associate."
last_modified_at: 2026-12-13
---

# DVA-C03 (español): 10 preguntas de práctica con explicación

10 preguntas originales para el examen **AWS Certified Developer – Associate, en español**, escritas a partir de la [guía oficial del examen](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03.html). Cada pregunta tiene la explicación de todas las opciones y un enlace a la documentación de AWS. No son preguntas reales del examen.

## Preguntas

### Pregunta 1 (Desarrollo con servicios de AWS)

Una función Lambda debe generar un informe de ventas cada día laborable a las 07:00, hora de Europe/Brussels, gestionando correctamente los cambios de horario de verano. ¿Qué solución es la más sencilla?

- **A.** Configurar una cola de retraso de SQS con un retraso de 24 horas.
- **B.** Ejecutar un trabajo cron en una instancia de Amazon EC2 dedicada que invoque la función mediante la AWS CLI a las 07:00 hora local cada día laborable.
- **C.** Colocar dentro de la función Lambda un bucle con sleep() que espere hasta las 07:00.
- **D.** Crear una programación cron de EventBridge Scheduler en la zona horaria Europe/Brussels que tenga la función como destino.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: D**

EventBridge Scheduler es el programador sin servidor para invocaciones únicas y recurrentes, con soporte de zonas horarias.

- **A:** Incorrecto. El retraso máximo de SQS es de 15 minutos.
- **B:** Incorrecto. Esto añade un servidor que administrar y un punto único de error.
- **C:** Incorrecto. Lambda tiene un tiempo de espera máximo de 15 minutos, y la espera inactiva es un desperdicio.
- **D:** Correcto. EventBridge Scheduler admite expresiones cron y rate con zona horaria, y gestiona el horario de verano.

Fuente: https://docs.aws.amazon.com/es_es/scheduler/latest/UserGuide/schedule-types.html

</details>

### Pregunta 2 (Desarrollo con servicios de AWS)

Un asistente de viajes creado con la API Converse de Amazon Bedrock debe consultar precios de vuelos en tiempo real en una API interna cuando el usuario pregunta por precios. ¿Cómo debe permitir el desarrollador que el modelo use esta API?

- **A.** Poner la URL de la API interna en el prompt del sistema para que el modelo pueda llamar a la API por sí mismo.
- **B.** Establecer una temperatura más alta para que el modelo pueda estimar precios de vuelos realistas.
- **C.** Definir la API como herramienta en toolConfig, ejecutarla cuando el modelo devuelva una solicitud toolUse y enviar de vuelta un toolResult.
- **D.** Ajustar el modelo cada hora con los precios de vuelos más recientes de la API interna.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: C**

El uso de herramientas (llamada a funciones) permite que el modelo solicite acciones externas, que la aplicación ejecuta antes de continuar la conversación.

- **A:** Incorrecto. Los modelos no hacen llamadas de red; la aplicación debe ejecutar las herramientas.
- **B:** Incorrecto. Una temperatura más alta aumenta la aleatoriedad y lleva a precios inventados.
- **C:** Correcto. Con el uso de herramientas, el modelo pide a la aplicación que llame a la herramienta, y la aplicación devuelve el resultado al modelo.
- **D:** Incorrecto. El ajuste fino es lento y caro, y no puede proporcionar datos en tiempo real.

Fuente: https://docs.aws.amazon.com/es_es/bedrock/latest/userguide/tool-use.html

</details>

### Pregunta 3 (Desarrollo con servicios de AWS)

Un error en un destino de EventBridge provocó que los eventos de pedidos de las últimas 6 horas se procesaran de forma incorrecta. Tras la corrección, el equipo quiere volver a enviar esos mismos eventos al destino. ¿Qué debería haber configurado el desarrollador y qué debe hacer ahora?

- **A.** Eventos de datos de CloudTrail para EventBridge; volver a enviar los eventos registrados con PutEvents.
- **B.** Una política de reintentos más larga en la regla para que EventBridge vuelva a enviar los eventos más tarde.
- **C.** Una cola de mensajes fallidos en la regla; redirigir todos los mensajes de la cola.
- **D.** Un archivo de eventos en el bus de eventos; iniciar una reproducción para el intervalo de 6 horas.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: D**

El archivo y la reproducción de EventBridge permiten volver a procesar eventos pasados, por ejemplo, después de corregir un error.

- **A:** Incorrecto. CloudTrail no registra el contenido completo de los eventos personalizados para su reproducción.
- **B:** Incorrecto. Los reintentos solo se aplican a las entregas fallidas, no a los eventos entregados correctamente.
- **C:** Incorrecto. Una DLQ solo contiene los eventos cuya entrega falló, no los eventos que se entregaron y se procesaron de forma incorrecta.
- **D:** Correcto. Los archivos almacenan eventos, y las reproducciones los devuelven al bus para el intervalo de tiempo elegido.

Fuente: https://docs.aws.amazon.com/es_es/eventbridge/latest/userguide/eb-archive.html

</details>

### Pregunta 4 (Seguridad)

Los usuarios móviles obtienen credenciales de un grupo de identidades de Cognito. Cada usuario solo debe leer y escribir objetos bajo su propio prefijo en un bucket de S3 compartido. ¿Cómo puede lograrlo una sola política para todos los usuarios?

- **A.** Crear un rol de IAM por usuario con una política que indique el prefijo de ese usuario.
- **B.** Usar una política de bucket que permita a todos los usuarios autenticados acceder a todos los prefijos.
- **C.** Comprobar el prefijo en la aplicación móvil antes de cada carga.
- **D.** Usar la variable de política ${cognito-identity.amazonaws.com:sub} en el ARN del recurso.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: D**

Las variables de las políticas de IAM crean permisos por usuario en una sola política.

- **A:** Incorrecto. Esto no escala.
- **B:** Incorrecto. Los usuarios podrían leer los datos de los demás.
- **C:** Incorrecto. Las comprobaciones en el lado del cliente pueden eludirse.
- **D:** Correcto. La variable se sustituye por el ID de identidad de cada usuario cuando se evalúa la política.

Fuente: https://docs.aws.amazon.com/es_es/IAM/latest/UserGuide/reference_policies_variables.html

</details>

### Pregunta 5 (Seguridad)

Las aplicaciones de una VPC llegan a S3 mediante un endpoint de gateway. Seguridad quiere impedir que los datos se copien a buckets ajenos a la empresa a través de este endpoint. ¿Qué debe agregar el desarrollador?

- **A.** Una regla de NACL que bloquee los rangos de IP de otros buckets.
- **B.** Un grupo de seguridad en el endpoint de gateway que bloquee todo el tráfico saliente hacia otros buckets.
- **C.** S3 Transfer Acceleration en los buckets de la empresa.
- **D.** Una política de endpoint que solo permita los buckets de la empresa.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: D**

Las políticas de endpoints de VPC ayudan a evitar la exfiltración de datos a través de los endpoints.

- **A:** Incorrecto. Todos los buckets comparten los mismos rangos de IP de S3.
- **B:** Incorrecto. Los endpoints de gateway no usan grupos de seguridad.
- **C:** Incorrecto. La aceleración no restringe el acceso.
- **D:** Correcto. Las políticas de endpoint limitan los recursos a los que se puede acceder a través del endpoint.

Fuente: https://docs.aws.amazon.com/es_es/vpc/latest/privatelink/vpc-endpoints-access.html

</details>

### Pregunta 6 (Seguridad)

Una función Lambda se invoca mediante notificaciones de eventos de S3. Su política basada en recursos permite s3.amazonaws.com sin condiciones. Seguridad quiere asegurarse de que solo el bucket de la empresa en su propia cuenta pueda invocar la función. ¿Qué debe agregarse?

- **A.** Condiciones aws:SourceArn y aws:SourceAccount en la política de recursos de la función.
- **B.** Un tiempo de espera más largo para la función.
- **C.** Un usuario de IAM para S3 con claves de acceso.
- **D.** Una configuración de VPC en la función para que S3 la llame de forma privada.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: A**

Use aws:SourceArn y aws:SourceAccount al conceder acceso a recursos a entidades principales de servicio.

- **A:** Correcto. Estas condiciones evitan el problema del suplente confuso al limitar el bucket y la cuenta de origen.
- **B:** Incorrecto. Los tiempos de espera no son controles de acceso.
- **C:** Incorrecto. Los servicios no usan usuarios de IAM.
- **D:** Incorrecto. La configuración de VPC no controla quién invoca la función.

Fuente: https://docs.aws.amazon.com/es_es/lambda/latest/dg/access-control-resource-based.html

</details>

### Pregunta 7 (Pruebas e implementación)

Una implementación de CodeDeploy en EC2 falla con un error que indica que no se encuentra el archivo AppSpec. El archivo se llama appspec.yml y está en una carpeta config/ de la revisión. ¿Qué debe hacer el desarrollador?

- **A.** Agregar la ruta del archivo como variable de entorno en el grupo de implementación.
- **B.** Cargar el archivo por separado en la carpeta del agente de CodeDeploy.
- **C.** Cambiar el nombre del archivo a appspec.json.
- **D.** Mover appspec.yml a la raíz de la revisión.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: D**

Coloque appspec.yml en el directorio raíz de las revisiones de EC2/on-premises.

- **A:** Incorrecto. No existe ese ajuste.
- **B:** Incorrecto. El agente lee el archivo de la revisión.
- **C:** Incorrecto. El problema es la ubicación.
- **D:** Correcto. En las implementaciones de EC2/on-premises, el archivo AppSpec debe estar en la raíz de la revisión.

Fuente: https://docs.aws.amazon.com/es_es/codedeploy/latest/userguide/application-revisions-appspec-file.html

</details>

### Pregunta 8 (Pruebas e implementación)

Las compilaciones de CodeBuild tardan mucho porque las mismas dependencias se descargan al inicio de cada compilación. ¿Qué debe configurar el desarrollador?

- **A.** Un proyecto de compilación nuevo para cada compilación.
- **B.** La caché de compilación (caché de S3 o local) para las carpetas de dependencias.
- **C.** El modo privilegiado para el entorno de compilación.
- **D.** Un tiempo de espera de compilación más largo.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: B**

CodeBuild admite la caché de S3 y la caché local (de origen, de capas de Docker y personalizada) para acelerar las compilaciones.

- **A:** Incorrecto. Esto elimina la reutilización.
- **B:** Correcto. Las compilaciones posteriores reutilizan las dependencias almacenadas en caché.
- **C:** Incorrecto. El modo privilegiado es para compilaciones de Docker; no almacena dependencias en caché.
- **D:** Incorrecto. Permite compilaciones lentas, pero no las acelera.

Fuente: https://docs.aws.amazon.com/es_es/codebuild/latest/userguide/build-caching.html

</details>

### Pregunta 9 (Solución de problemas y optimización)

Un equipo ejecuta una función Lambda de Python que hace un uso intensivo de la CPU y tiene un gran volumen de invocaciones. Sus dependencias son de Python puro. Quiere reducir el costo por invocación sin reescribir el código. ¿Qué DOS acciones debe considerar? (Seleccione DOS).

- **A.** Trasladar la función a una VPC para que use capacidad de red privada más barata.
- **B.** Aumentar el tiempo de espera de la función al máximo de 15 minutos para todas las invocaciones.
- **C.** Ajustar el tamaño de la memoria con mediciones, por ejemplo de AWS Compute Optimizer.
- **D.** Cambiar la función a la arquitectura arm64 (Graviton) después de probarla.
- **E.** Habilitar la simultaneidad aprovisionada para la función a su nivel de simultaneidad máximo.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuestas correctas: C, D**

Graviton (arm64) y el ajuste del tamaño de la memoria son las principales palancas para la relación precio-rendimiento de Lambda.

- **A:** Incorrecto. La configuración de VPC no reduce el costo de cómputo de Lambda.
- **B:** Incorrecto. El tiempo de espera no reduce el costo; solo permite que las funciones se ejecuten durante más tiempo.
- **C:** Correcto. Más memoria añade CPU y puede acortar la duración; la mejor configuración minimiza el costo por invocación.
- **D:** Correcto. Las funciones arm64 tienen un precio por GB-segundo más bajo y, a menudo, una mejor relación precio-rendimiento.
- **E:** Incorrecto. La simultaneidad aprovisionada añade costo; reduce los arranques en frío, no el precio.

Fuente: https://docs.aws.amazon.com/es_es/lambda/latest/dg/foundation-arch.html

</details>

### Pregunta 10 (Solución de problemas y optimización)

Una tabla de DynamoDB limita solicitudes de vez en cuando, y el equipo sospecha que unas pocas claves de partición reciben la mayor parte del tráfico. ¿Cómo puede el desarrollador identificar las claves más accedidas y más limitadas?

- **A.** Ejecutar un Scan completo de la tabla y contar los elementos de cada valor de clave de partición.
- **B.** Habilitar CloudWatch Contributor Insights for DynamoDB en la tabla.
- **C.** Habilitar DynamoDB Streams y contar las claves en una función Lambda.
- **D.** Habilitar la recuperación a un momento dado y comparar las copias de seguridad realizadas en distintos momentos.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: B**

CloudWatch Contributor Insights for DynamoDB identifica las claves calientes y los patrones de tráfico.

- **A:** Incorrecto. El recuento de elementos no muestra el tráfico de solicitudes.
- **B:** Correcto. Contributor Insights muestra las claves más accedidas y más limitadas de la tabla y sus índices.
- **C:** Incorrecto. Streams solo contiene escrituras, no lecturas ni solicitudes limitadas.
- **D:** Incorrecto. Las copias de seguridad muestran datos, no patrones de acceso.

Fuente: https://docs.aws.amazon.com/es_es/amazondynamodb/latest/developerguide/contributorinsights_HowItWorks.html

</details>

## Más práctica

Curso completo con 6 exámenes de práctica: [AWS Developer Associate DVA-C03: 6 Exámenes de Práctica (Udemy)](https://www.udemy.com/course/aws-developer-associate-dva-c03-6-examenes-de-practica/?referralCode=17288BC687ADC6DF289A)

*Aviso: el curso es nuestro. No está afiliado ni respaldado por AWS. Preguntas escritas con ayuda de IA y comprobadas con la documentación oficial.*

## Más práctica de DVA-C03 y SAP-C03

- [Preguntas de práctica DVA-C03 en español (dev.to)](https://dev.to/getnivaro/preguntas-de-practica-dva-c03-2026-8-preguntas-del-aws-developer-associate-con-explicacia3n-1po9)
- [DVA-C03 practice questions in English](../dva-c03/)
- [SAP-C03 preguntas en español](../sap-c03-es/)
- [Exámenes de práctica DVA-C03 en español: 6 exámenes completos (Udemy)](https://www.udemy.com/course/aws-developer-associate-dva-c03-6-examenes-de-practica/?referralCode=17288BC687ADC6DF289A)

## Preguntas frecuentes sobre el DVA-C03

**¿Se puede hacer el examen DVA-C03 en español?**
Sí. El DVA-C03 está disponible en español (Latinoamérica), además de inglés, japonés, coreano, portugués (Brasil) y chino simplificado.

**¿Cuántas preguntas tiene el DVA-C03?**
65 preguntas en 130 minutos. 50 cuentan para la nota y 15 no. La nota mínima para aprobar es 720 sobre 1000.

**¿Son gratis estas preguntas de práctica?**
Sí. Las 10 preguntas de esta página son gratis y cada una explica la respuesta correcta y por qué fallan las demás opciones.

**¿Dónde encuentro exámenes de práctica completos del DVA-C03?**
Los 6 exámenes de práctica del DVA-C03 en español de Rayan Alami en Udemy explican todas las opciones de cada pregunta.

<script type="application/ld+json">
{"@context": "https://schema.org", "@type": "FAQPage", "mainEntity": [{"@type": "Question", "name": "¿Se puede hacer el examen DVA-C03 en español?", "acceptedAnswer": {"@type": "Answer", "text": "Sí. El DVA-C03 está disponible en español (Latinoamérica), además de inglés, japonés, coreano, portugués (Brasil) y chino simplificado."}}, {"@type": "Question", "name": "¿Cuántas preguntas tiene el DVA-C03?", "acceptedAnswer": {"@type": "Answer", "text": "65 preguntas en 130 minutos. 50 cuentan para la nota y 15 no. La nota mínima para aprobar es 720 sobre 1000."}}, {"@type": "Question", "name": "¿Son gratis estas preguntas de práctica?", "acceptedAnswer": {"@type": "Answer", "text": "Sí. Las 10 preguntas de esta página son gratis y cada una explica la respuesta correcta y por qué fallan las demás opciones."}}, {"@type": "Question", "name": "¿Dónde encuentro exámenes de práctica completos del DVA-C03?", "acceptedAnswer": {"@type": "Answer", "text": "Los 6 exámenes de práctica del DVA-C03 en español de Rayan Alami en Udemy explican todas las opciones de cada pregunta."}}]}
<\/script>

[← Todas las certificaciones](../README.md)
