# Evidencias y validación

Capturas tomadas el **25 de noviembre de 2026** en la aplicación y las consolas reales. No se crearon imágenes de interfaz con IA ni se sustituyeron estados para aparentar una integración. En Firebase y Agora se encuadró únicamente el contenido pertinente para excluir cuenta/credenciales.

| Archivo | Qué documenta | Alcance |
|---|---|---|
| [01 · Inicio](../assets/capturas/01-inicio.jpg) | Accesos para pedir u ofrecer ayuda | Identidad visual conservada. |
| [02 · Espera](../assets/capturas/02-sala-en-espera.jpg) | Solicitante conectado, esperando ayuda | Sesión real; medios generados. |
| [03 · Solicitante](../assets/capturas/03-vista-solicitante.jpg) | Video del voluntario y miniatura local | Rol identificado, conexión Agora real. |
| [04 · Voluntario](../assets/capturas/04-vista-voluntario.jpg) | Vista de quien ofrece ayuda | Misma llamada desde el otro papel. |
| [05 · Salida](../assets/capturas/05-fin-de-llamada.jpg) | Sesión finalizada y enlace de regreso | Diseño y navegación comprobados. |
| [06 · Firestore](../assets/capturas/06-firebase-reglas.jpg) | Versión publicada de reglas | Captura de la consola, sin zona de cuenta. |
| [07 · Agora](../assets/capturas/07-agora-proyecto.jpg) | Proyecto Videollamada y herramientas RTC | Área de credenciales fuera del encuadre. |
| [08 · Authentication](../assets/capturas/08-firebase-autenticacion.jpg) | Proveedor anónimo habilitado | Configuración técnica del acceso. |

## Comprobaciones

- Dos pestañas con identidades independientes crearon/asignaron una sala en Firestore real y publicaron/recibieron medios mediante Agora.
- Se observaron videos local y remoto con dimensiones no nulas y estado de reproducción disponible.
- Se probaron controles de cámara/micrófono, cierre desde ambos roles y enlace de vuelta al inicio.
- Pasaron 14 pruebas generales y de cierre, además de 14 pruebas de reglas con el emulador oficial de Firestore.
- La mejora visual de salida se comprobó en otra llamada real; no requirió cambiar reglas ni cuenta/plan de los servicios.

## Qué no demuestran estas imágenes

Los videos de las capturas son generados y están rotulados. No muestran personas reales ni acreditan pruebas con usuarios con discapacidad visual. No se certifican accesibilidad, seguridad integral, calidad de conversación humana o funcionamiento de una demo pública.

La recuperación se ejecuta en localhost utilizando los servicios de nube originales/configurados. Firebase Hosting mantiene código histórico que requiere actualización; no se enlaza como demo vigente. El código, la configuración, identificadores de cuenta, corpus documental de auditoría y archivos de implementación no forman parte de este caso público.

La implementación privada conserva las instrucciones de ejecución y las pruebas. Este repositorio público es documental y no necesita instalar dependencias ni introducir credenciales.
