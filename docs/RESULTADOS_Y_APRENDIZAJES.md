# Resultados y aprendizajes

## Lo que aprendí

**Entender el recorrido de una llamada RTC.** Comprendí de forma básica que ambos participantes deben entrar al mismo canal, relacionado con un identificador de sala. Agora aporta las funciones para publicar y recibir audio y video; nuestro trabajo consistió en integrar y adaptar ese uso desde la web.

**Usar Firebase para algo concreto.** Tuve una primera experiencia con Firestore como base de datos de documentos: la información de una sala permite coordinar a quien solicita ayuda con quien puede atenderla. Los documentos contienen datos de la sala; el audio y el video se gestionan mediante Agora.

**Publicar una web con Hosting.** Aprendí que Firebase Hosting permite alojar los archivos del frontend y compartir una URL para abrir el proyecto desde un navegador. El alojamiento es distinto de la base de datos y del servicio de llamadas; no implica por sí solo que los datos se actualicen en tiempo real. La publicación histórica se conserva como antecedente y no se presenta como demo actualizada.

**Leer y modificar código básico.** Con mi equipo revisé fragmentos de JavaScript, HTML y CSS para entender los botones, los eventos y los cambios de interfaz. Usamos una base de tutorial y explicaciones y fragmentos generados por IA. Esta experiencia me ayudó a relacionar el código con lo que ocurría en la pantalla, sin atribuirme un dominio avanzado del lenguaje.

**Pensar en una navegación más sencilla.** Exploré el uso del teclado y del apoyo sonoro para orientar al usuario. Entendí que añadir sonidos no basta para asegurar accesibilidad: también importan los nombres de los controles, el foco y las pruebas con lectores de pantalla y usuarios.

Estos aprendizajes corresponden a una experiencia universitaria grupal. La recuperación asistida de 2026 permitió volver a comprobar la integración y documentar correcciones de estados y cierre; no convierte esas correcciones posteriores en trabajo original del equipo ni en evidencia de dominio independiente.

## Resultados observados

| Observación | Evidencia | Qué permite concluir |
|---|---|---|
| Dos accesos diferenciados | Captura de inicio | La interfaz propone pedir ayuda u ofrecerla sin añadir un formulario al solicitante. |
| Sala creada y asignada | Recorrido real con dos identidades anónimas | Firebase participa en la coordinación; no es solo una pantalla estática. |
| Video local y remoto | Capturas de solicitante y voluntario | La integración con Agora publica y recibe medios entre los dos participantes. |
| Controles y salida | Comprobación en navegador y captura de cierre | Los controles cambian estado y la sesión permite finalizar y volver al inicio. |
| Asignación única y límites de escritura | 14 pruebas de reglas en emulador oficial | Las operaciones probadas respetan campos, propietario, ayudante y transiciones. No es una auditoría integral. |
| Cierre simultáneo confirmado | Pruebas del cliente y repetición real | Si el otro participante ya cerró, se verifica el estado sin mostrar un fallo falso. |

La prueba de llamada utilizó medios generados. No se midieron tiempos de atención, satisfacción, mejoras de autonomía ni calidad de audio con participantes humanos. No se atribuyen impactos sociales medidos al prototipo.

## Mejoras razonables

1. Probar dispositivos y navegadores reales con permiso de sus usuarios.
2. Evaluar el recorrido con lectores de pantalla y personas con discapacidad visual.
3. Añadir registro/verificación de voluntarios sin complicar el acceso del solicitante.
4. Emitir tokens RTC por usuario y canal antes de ofrecer un servicio público.
5. Definir atención de esperas, desconexiones y retención/limpieza de metadatos.
6. Actualizar Hosting solo después de revisar y aprobar la publicación.

Son propuestas posteriores, no características que se presenten como implementadas o medidas.
