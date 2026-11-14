Imagine que el cliente exige que los equipos de una subestación generen registros de eventos de seguridad. Los switches y los cortafuegos ya ofrecen esa capacidad. ¿Hace falta además un servidor syslog dedicado? La respuesta depende de una segunda pregunta: ¿existe un requisito para recopilar, conservar o analizar esos eventos de forma centralizada? Si existe, el equipo de ingeniería debe comprobar si la infraestructura del cliente puede satisfacer esa demanda o si queda alguna carencia por resolver.

Esta decisión ilustra el punto de partida de la sección 5.3.6 de la **IEC TS 62351-1:2007**. La especificación presenta las contramedidas como un conjunto interrelacionado de tecnologías y políticas. Aplicar todas las medidas indiscriminadamente puede hacer que el sistema sea lento o difícil de operar. La primera decisión de ingeniería consiste en identificar qué controles ayudan a satisfacer cada necesidad de seguridad. Las figuras 3 a 7 ilustran estas relaciones.

## Figura 3 — Confidencialidad

![Figura 3 de IEC TS 62351-1:2007 — contramedidas de confidencialidad (rótulos en inglés).](/images/articles/iec-62351-contramedidas-figura-3.png)

**¿Cómo limitar el acceso a información sensible?** La figura reúne dos grupos de medidas. Las identidades, las contraseñas, los certificados y el control de acceso basado en roles (RBAC) ayudan a definir quién puede consultar la información. Mecanismos como TLS y las VPN pueden proteger los datos en tránsito. La figura también muestra que la protección depende de actividades continuas como emitir, renovar y revocar certificados y gestionar claves.

En una estación de ingeniería, por ejemplo, el perfil de operación puede tener acceso a la supervisión, mientras que el personal de mantenimiento autorizado puede consultar los archivos de configuración. Si esos archivos deben pasar de una red a otra, un canal protegido reduce la exposición durante el tránsito. Los permisos de la estación determinan quién puede abrir o exportar los archivos. Son dos decisiones de diseño sobre la misma información.

## Figura 4 — Integridad

![Figura 4 de IEC TS 62351-1:2007 — contramedidas de integridad (rótulos en inglés).](/images/articles/iec-62351-contramedidas-figura-4.png)

**¿Cómo preservar la integridad de los comandos, los datos y las configuraciones?** La figura vincula el control de acceso, la protección criptográfica, las firmas digitales y la auditoría con distintas partes del problema. Restringir quién puede cambiar un parámetro reduce la posibilidad de una modificación indebida. Verificar criptográficamente una configuración ayuda a detectar cambios en su contenido. Registrar el cambio permite investigarlo más adelante.

En un sistema FACTS, una aplicación práctica consiste en controlar los cambios de parámetros del controlador y verificar que la configuración cargada coincide con la versión aprobada. La figura también incluye el **CRC**, útil para detectar errores accidentales. Detectar una manipulación deliberada requiere un mecanismo de integridad con autenticación, como un código de autenticación de mensajes (MAC) o una firma digital, según la aplicación. Las referencias criptográficas de la figura corresponden a la edición de 2007. Los proyectos actuales deben seguir los requisitos y perfiles aplicables a su implementación.

## Figura 5 — Disponibilidad

![Figura 5 de IEC TS 62351-1:2007 — contramedidas de disponibilidad (rótulos en inglés).](/images/articles/iec-62351-contramedidas-figura-5.png)

**¿Cómo mantener operativas las funciones esenciales y recuperarlas tras una interrupción?** La figura relaciona la limitación del tráfico, el control de acceso, la monitorización, las copias de seguridad y la recuperación. También incluye la gestión del incidente durante y después del suceso. En OT, la evaluación debe tener en cuenta el efecto del propio control sobre el rendimiento, la fiabilidad y la seguridad operativa.

Si un cortafuegos se encuentra en una ruta de comunicación crítica, el proyecto debe comprobar cómo se comporta la comunicación durante fallos, reinicios y, si hay redundancia, la conmutación entre equipos. En paralelo, una prueba de restauración debe demostrar qué funciones pueden recuperarse con las copias disponibles y cuánto tiempo se necesita. La posición del control en la arquitectura y la prueba de recuperación dan un sentido práctico a la disponibilidad.

## Figura 6 — No repudio

![Figura 6 de IEC TS 62351-1:2007 — contramedidas de no repudio (rótulos en inglés).](/images/articles/iec-62351-contramedidas-figura-6.png)

**¿Qué evidencias permiten atribuir una acción a su autor?** La figura conecta la identidad, la autenticación, los registros de auditoría y las firmas digitales. Cada elemento responde a una parte de la pregunta. Una identidad individual indica qué cuenta se utilizó. El registro recoge la acción y su hora. Una firma digital puede vincular el contenido firmado a una clave, cuya asociación con la persona responsable depende de la gestión de identidades, certificados y claves.

Tras un cambio en un IED de protección, por ejemplo, puede ser necesario investigar quién aprobó y quién ejecutó el cambio, además de qué versión se instaló y a qué hora. Una cuenta compartida puede indicar que se llevó a cabo una acción de ingeniería, pero limita su atribución a una persona. Las cuentas individuales, la sincronización horaria y la protección de los registros aumentan la fiabilidad de esa evidencia.

## Figura 7 — Cómo se sostienen los controles durante el ciclo de vida

![Figura 7 de IEC TS 62351-1:2007 — requisitos, amenazas, contramedidas y gestión de la seguridad (rótulos en inglés).](/images/articles/iec-62351-contramedidas-figura-7.png)

La figura 7 reúne los cuatro objetivos de seguridad y muestra cómo la gestión los sustenta. Incluye la evaluación de riesgos, la gestión de claves y certificados, las pruebas, el control de cambios, la respuesta a incidentes y los informes de cumplimiento. Algunas medidas aparecen en varias figuras porque pueden apoyar objetivos diferentes. Un registro de auditoría, por ejemplo, puede ayudar a investigar un cambio indebido y a atribuirlo a una identidad.

En el proyecto de una subestación, una capacidad puede provenir del propio equipo, de una infraestructura compartida o de un componente dedicado. La elección depende de dónde debe actuar el control, quién lo operará y cómo se comporta cuando falla una dependencia. Un servicio de registros existente puede satisfacer las necesidades de varios sistemas si cumple los requisitos de segregación, conservación y disponibilidad. Un servicio dedicado tiene sentido cuando existe una carencia demostrable.

## Del requisito a la arquitectura

En la revisión de un proyecto, cuatro preguntas ayudan a justificar cada contramedida:

1. **¿Qué capacidad se exige y qué riesgo cubre?** Generar, centralizar y correlacionar eventos son capacidades distintas.
2. **¿Qué ofrece ya la arquitectura existente?** Compruebe las funciones nativas de los equipos y los servicios disponibles en el entorno del cliente.
3. **¿Qué carencia queda por cubrir?** Puede requerir una configuración, una integración, un cambio de proceso o un componente nuevo.
4. **¿Cómo se demostrará y mantendrá el cumplimiento?** Defina qué evidencias aportarán las pruebas y quién será responsable de la operación, el mantenimiento y la recuperación.

Cada partida de la *lista de materiales* (BoM) puede vincularse así al requisito que motivó su inclusión. El mismo análisis permite determinar si una configuración o un servicio existente ya satisface un requisito. Esa trazabilidad ayuda a mantener una arquitectura proporcional al riesgo y viable para quienes la operan.

*Referencia principal — IEC TS 62351-1:2007, sección 5.3.6 y figuras 3 a 7. [Consultar la publicación en el catálogo de la IEC](https://webstore.iec.ch/en/publication/6903).*
