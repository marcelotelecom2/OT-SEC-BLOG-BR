¿Qué contramedida ayuda a satisfacer cada necesidad de seguridad? Esa es la pregunta que orienta la sección 5.3.6 de la **IEC TS 62351-1:2007**. La especificación describe las contramedidas como un conjunto de tecnologías y políticas interrelacionadas. Aplicarlas indiscriminadamente a todos los sistemas puede perjudicar el rendimiento y dificultar la operación. La selección comienza por las necesidades de protección de cada sistema y las condiciones en las que debe funcionar.

Las figuras 3 a 7 presentan ejemplos informativos de cómo se relacionan las amenazas, las tecnologías, los servicios y las prácticas de gestión. Las flechas ayudan a interpretar esas relaciones. Un mecanismo sirve de apoyo a otro, y la misma contramedida puede contribuir a más de un objetivo de seguridad.

## Figura 3 — Confidencialidad

![Figura 3 — Confidencialidad. IEC TS 62351-1:2007 (rótulos en inglés)](/images/articles/iec-62351-como-ler-figuras-contramedidas-figura-3.png)

La figura 3 parte de la amenaza de acceso no autorizado a la información. Muestra cómo la identificación de los usuarios, la autenticación y el control de acceso basado en roles ayudan a restringir quién puede consultar los datos. También presenta mecanismos como TLS y las VPN, que pueden proteger la información en tránsito cuando se configuran para ese fin.

En una subestación, esto significa examinar tanto quién puede abrir los archivos de ingeniería como la forma en que se transfieren. Si la protección del canal depende de certificados, su continuidad también depende de los procesos de emisión, renovación y revocación. Esa relación entre la tecnología y la gestión aparece en la base de la figura.

## Figura 4 — Integridad

![Figura 4 — Integridad. IEC TS 62351-1:2007 (rótulos en inglés)](/images/articles/iec-62351-como-ler-figuras-contramedidas-figura-4.png)

La figura 4 reúne controles que ayudan a preservar la integridad de la información. Los permisos restringen quién puede modificar datos o configuraciones. Los mecanismos criptográficos permiten verificar si el contenido recibido ha cambiado. La auditoría ayuda a reconstruir lo ocurrido cuando se detecta una modificación.

En un sistema de control eléctrico, la pregunta puede ser si la configuración cargada en un equipo corresponde a la versión aprobada. La figura también incluye el CRC, que ayuda a detectar errores accidentales. Cuando la amenaza es la manipulación deliberada, la protección requiere un mecanismo adecuado de integridad autenticada, como un código de autenticación de mensajes o una firma digital, según la aplicación.

## Figura 5 — Disponibilidad

![Figura 5 — Disponibilidad. IEC TS 62351-1:2007 (rótulos en inglés)](/images/articles/iec-62351-como-ler-figuras-contramedidas-figura-5.png)

La figura 5 trata la denegación de servicio y el impedimento del acceso autorizado. Relaciona medidas preventivas, como la limitación del tráfico y el control de acceso, con las capacidades de monitorización, respuesta a incidentes, copia de seguridad y recuperación. La disponibilidad depende tanto del comportamiento del sistema durante una interrupción como de la capacidad de restablecer sus funciones.

Si se instala un cortafuegos en una ruta de comunicación esencial, hay que evaluar su efecto durante el funcionamiento normal y en condiciones de fallo. Asimismo, el valor de una copia de seguridad para la disponibilidad solo puede evaluarse cuando se sabe qué funciones permite restaurar y cuánto tiempo requiere la recuperación.

## Figura 6 — No repudio

![Figura 6 — No repudio. IEC TS 62351-1:2007 (rótulos en inglés)](/images/articles/iec-62351-como-ler-figuras-contramedidas-figura-6.png)

La figura 6 aborda la capacidad de producir evidencias sobre una acción que alguien pueda negar o afirmar haber realizado. Relaciona la identidad, la autenticación, los registros de auditoría y las firmas digitales. La calidad de las evidencias depende de cómo se combinen y administren esos mecanismos.

Después de un cambio en un IED de protección, por ejemplo, puede ser necesario demostrar qué identidad realizó el cambio, en qué momento y qué versión se aplicó. Una cuenta compartida limita la atribución a una persona. Las identidades individuales, los registros protegidos y las marcas de tiempo coherentes refuerzan las evidencias. Cuando se utiliza una firma digital, también debe poder verificarse la asociación entre la clave y su titular.

## Figura 7 — La visión de conjunto

![Figura 7 — La visión de conjunto. IEC TS 62351-1:2007 (rótulos en inglés)](/images/articles/iec-62351-como-ler-figuras-contramedidas-figura-7.png)

La figura 7 presenta los cuatro objetivos uno al lado del otro y muestra la gestión de la seguridad en la base de la arquitectura. La evaluación de riesgos, las pruebas, la monitorización, el control de cambios, la gestión de certificados y la respuesta a incidentes sostienen los controles técnicos a lo largo del tiempo.

La presencia de la auditoría en varias figuras ilustra esa interdependencia. Un mismo registro puede ayudar a investigar una modificación indebida, reconstruir una interrupción y atribuir una acción a una identidad. Ese beneficio depende de la información que contiene el registro, de su conservación y de la posibilidad de recuperarlo cuando haga falta.

## De la lectura de las figuras a la decisión de ingeniería

Para aplicar la sección 5.3.6, empiece por la función del sistema y la amenaza que debe abordar. Después, identifique las contramedidas que contribuyen a ese objetivo y examine sus dependencias. Un control puede requerir gestión de identidades, renovación de certificados, capacidades de recuperación o cambios en los procedimientos del equipo. Estas condiciones forman parte de la decisión de arquitectura.

Una elección bien fundamentada debe responder a tres preguntas. **¿Qué necesidad satisface esta contramedida? ¿De qué tecnologías y procesos depende? ¿Cómo verificaremos que funciona en las condiciones reales de operación?** Las respuestas indican qué controles tienen sentido para el sistema y qué se necesita para mantener su eficacia durante su vida útil.

*Referencia — IEC TS 62351-1:2007, sección 5.3.6, «Security countermeasures», y figuras 3 a 7. [Publicación en el catálogo de la IEC](https://webstore.iec.ch/en/publication/6903).*
