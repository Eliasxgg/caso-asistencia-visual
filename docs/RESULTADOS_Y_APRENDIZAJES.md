# Resultados y aprendizajes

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

## Aprendizajes del caso

**Integrar servicios exige entender sus papeles.** Guardar un documento en Firestore no establece la llamada; entrar en Agora no resuelve por sí solo quién debe ocupar una sala. El recorrido permite explicar ambas piezas.

**El estado importa tanto como la interfaz.** Una sala debe pasar de espera a asignación y cierre de forma coherente. La recuperación corrigió una marca de ayuda completada que se activaba al unirse y un caso de cierre simultáneo.

**La navegación necesita algo más que sonidos.** Los botones deben tener nombres, foco visible y comportamiento nativo de teclado. El apoyo sonoro puede ayudar, pero no acredita accesibilidad validada por sí solo.

**Una demostración debe distinguir su evidencia.** Los roles se representan con medios generados y etiquetas; la conexión es real. Se documentan las correcciones posteriores y la asistencia de IA en lugar de atribuirlas retrospectivamente al equipo.

## Mejoras razonables

1. Probar dispositivos y navegadores reales con permiso de sus usuarios.
2. Evaluar el recorrido con lectores de pantalla y personas con discapacidad visual.
3. Añadir registro/verificación de voluntarios sin complicar el acceso del solicitante.
4. Emitir tokens RTC por usuario y canal antes de ofrecer un servicio público.
5. Definir atención de esperas, desconexiones y retención/limpieza de metadatos.
6. Actualizar Hosting solo después de revisar y aprobar la publicación.

Son propuestas posteriores, no características que se presenten como implementadas o medidas.
