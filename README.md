# DigitalVision · Asistencia visual por videollamadas

Participé con mi equipo en un proyecto universitario de **UEES** que buscaba conectar a una persona con discapacidad visual con un voluntario para recibir apoyo en tareas cotidianas. Propusimos una web con dos opciones sencillas: **«Necesito ayuda»** y **«Quiero ayudar»**, controles de llamada y mensajes de audio para orientar la navegación.

El proyecto integra **Agora RTC** para la comunicación y **Firebase Authentication y Cloud Firestore** para el acceso anónimo y las salas. Este repositorio presenta el caso, su arquitectura, el recorrido y los aprendizajes; la implementación se conserva por separado en un repositorio privado.

[Arquitectura y recorrido](docs/ARQUITECTURA_Y_RECORRIDO.md) · [Resultados y aprendizajes](docs/RESULTADOS_Y_APRENDIZAJES.md) · [Contexto y participación](docs/CONTEXTO_Y_PARTICIPACION.md) · [Evidencias](docs/EVIDENCIAS_Y_VALIDACION.md)

## Utilidad del caso y aporte que puedo respaldar

El recorrido busca facilitar que una persona solicite apoyo visual y se conecte con un voluntario. Mi aporte permite revisar controles, estados de sala y conexión de servicios en un prototipo. La utilidad con personas reales y la accesibilidad requieren pruebas específicas; no se han acreditado con esta demostración.

**Tareas y base técnica:** Comprendí cómo salas y canales RTC coordinan una llamada y cómo Firestore conserva su estado. La lectura y adaptación guiada de JavaScript, HTML y CSS me permitió revisar botones, mensajes y conexión. Esa práctica ayuda a describir un problema del recorrido y comprobar ajustes, sin atribuirme el desarrollo del motor RTC.

**Cómo contrastarlo:** Ocho capturas y una prueba local conectada a Agora y Firebase reales. Se documentan creación y asignación de sala, recepción de medios y cierre de ambos roles. Consulta también la participación y las limitaciones documentadas en este repositorio.

## Qué aprendí con este proyecto

| Área | Lo que aprendí |
|---|---|
| Llamadas RTC y salas | Comprendí de forma básica cómo dos participantes se conectan a un mismo canal mediante un identificador de sala y comparten audio y video con Agora. |
| Firebase y Firestore | Tuve una primera experiencia con una base de datos de documentos para guardar y consultar la información de las salas. Aprendí a distinguir esos datos de la comunicación que gestiona Agora. |
| Publicación web | Aprendí a alojar el frontend con Firebase Hosting y acceder a él mediante una URL, sin tener que ejecutarlo únicamente en mi computadora. |
| JavaScript, HTML y CSS | Practiqué la lectura y modificación de fragmentos de código: eventos de botones, funciones, controles de llamada y cambios en la interfaz, con apoyo de un tutorial y de IA. |
| Navegación y apoyo sonoro | Exploré cómo facilitar el recorrido con teclado y mensajes de audio. Entendí la importancia de diseñar controles claros y comprobar su uso con las personas a quienes se dirige la propuesta. |

Mi aprendizaje fue **básico y académico**, centrado en comprender y adaptar la integración de servicios. Trabajamos en grupo sobre una base de tutorial; no desarrollamos un motor RTC desde cero.

## Resultado del proyecto

El resultado es un prototipo web con dos recorridos: solicitar asistencia y ofrecerla. Una sala coordina el encuentro y Agora permite la comunicación de audio y video. En la recuperación documentada se comprobó el recorrido de ambos roles con servicios reales y medios de prueba; las capturas muestran la entrada, la espera, la llamada y la salida.

## Qué queríamos resolver

Leer una etiqueta, identificar un objeto o interpretar un texto puede requerir apoyo visual. La propuesta era pedir ayuda desde el navegador y conversar con otra persona que pudiera describir lo que veía a través de la cámara.

Buscábamos un acceso sencillo para quien solicita ayuda: crear una sala sin llenar un registro y esperar a un voluntario. La interfaz incluía apoyo sonoro y navegación por teclado. La propuesta fue académica; no medimos su impacto mediante un estudio con usuarios.

## Cómo funciona

1. La persona selecciona **«Necesito ayuda»** y se crea una sala en Firestore.
2. Un voluntario selecciona **«Quiero ayudar»** y se le asigna una sala disponible mediante una transacción.
3. Ambos entran al mismo canal de Agora y publican/reciben audio y video.
4. Los controles permiten activar o silenciar las pistas y finalizar la llamada.
5. La sala queda cerrada y ambos pueden volver al inicio.

En la versión principal, ambos accesos utilizan autenticación anónima. No se implementó un registro ni una verificación de voluntarios; esa es una mejora posible para una etapa posterior.

## Tecnologías y responsabilidades

| Tecnología | Papel en el proyecto |
|---|---|
| HTML, CSS y Bootstrap | Pantalla de entrada, distribución y controles. |
| JavaScript | Eventos de interfaz, audio de apoyo e integración de los servicios. |
| Agora RTC Web SDK | Canal de llamada, publicación y suscripción a pistas locales y remotas. |
| Firebase Authentication | Identidades anónimas para operar con las salas. |
| Cloud Firestore | Documentos de sala, disponibilidad, asignación y cierre. |
| Firebase Hosting | Alojamiento histórico del frontend; la consola conserva una implementación de mayo de 2024. |

Firestore guarda los datos de la sala; Agora gestiona la comunicación de audio y video. El servidor local de la recuperación de 2026 sirve los archivos y la configuración de cliente; no transporta la llamada.

## Qué se comprobó en la recuperación

La versión principal se volvió a ejecutar en local con **Firebase y Agora reales**. Se verificaron creación y asignación de sala, recepción de video desde dos perspectivas, controles y cierre de ambos participantes. Las pruebas automáticas incluyen **14 de reglas Firestore y 14 generales y de cierre**.

Las capturas de llamada utilizan imagen y audio generados, rotulados como prueba. Permiten mostrar los dos roles sin usar dispositivos ni imágenes personales. La conexión con los servicios es real; no documentan una conversación entre personas ni validación con usuarios con discapacidad visual.

## Recorrido visual

### Entrada principal

Dos accesos para pedir u ofrecer ayuda, conservando la identidad visual del proyecto.

![Pantalla principal de DigitalVision](assets/capturas/01-inicio.jpg)

### Sala en espera

La persona que solicita asistencia ya está conectada a Agora y espera al otro participante.

![Sala del solicitante en espera](assets/capturas/02-sala-en-espera.jpg)

### Vista de quien solicita ayuda

El video del voluntario ocupa el espacio principal y la vista local queda como miniatura. Los rótulos muestran el papel de cada participante.

![Vista del solicitante durante la llamada](assets/capturas/03-vista-solicitante.jpg)

### Vista del voluntario

El voluntario recibe el video de quien solicita asistencia y conserva sus controles de cámara, micrófono y salida.

![Vista del voluntario durante la llamada](assets/capturas/04-vista-voluntario.jpg)

### Final de la llamada

La recuperación de 2026 incorpora una pantalla de cierre con un enlace legible para volver al inicio. Se comprobó su funcionamiento desde ambos roles.

![Pantalla de sesión finalizada y regreso al inicio](assets/capturas/05-fin-de-llamada.jpg)

<details>
<summary><strong>Ver la evidencia de Firebase y Agora</strong></summary>

### Cloud Firestore

Vista de la versión publicada de reglas que valida los participantes y los estados de la sala. La captura es de la consola real; se excluyó la zona de la cuenta.

![Reglas publicadas en Cloud Firestore](assets/capturas/06-firebase-reglas.jpg)

### Agora

Consola del proyecto propio **Videollamada**, con acceso a las herramientas RTC. El área de credenciales queda fuera del encuadre. Esta vista acredita el contexto de configuración; las capturas de llamada documentan el recorrido de la aplicación.

![Consola Agora del proyecto Videollamada](assets/capturas/07-agora-proyecto.jpg)

### Firebase Authentication

Proveedor anónimo habilitado para el acceso del prototipo.

![Autenticación anónima habilitada en Firebase](assets/capturas/08-firebase-autenticacion.jpg)

</details>

## Mi participación

Fue un trabajo grupal basado en un tutorial de YouTube. Conservamos su base y adaptamos fragmentos de salas, conexión e interfaz con explicaciones y código asistido por IA. No presento el motor RTC ni toda la aplicación como desarrollo individual desde cero. La referencia exacta del tutorial sigue pendiente de identificar.

Mi aporte estuvo en revisar y adaptar junto al equipo partes del recorrido de salas, la conexión y la interfaz. Para entender los cambios, preguntábamos qué hacía el código y modificábamos fragmentos concretos. Las correcciones, pruebas y preparación de 2026 también tuvieron asistencia de IA y están diferenciadas del trabajo original en [Contexto y participación](docs/CONTEXTO_Y_PARTICIPACION.md).

## Estado y alcance

Este es un **caso académico documental**, preparado para compartir en mi CV y futuro portafolio. La versión comprobada se sirve en local y utiliza los servicios en la nube; no se ofrece aquí una demo pública actualizada. El Hosting histórico mantiene código anterior y no se enlaza como demostración vigente.

Para una siguiente etapa propongo validar dispositivos y accesibilidad con usuarios, verificar voluntarios y autorizar el acceso RTC por usuario/canal. Los resultados de esta entrega corresponden a una prueba técnica del prototipo.
