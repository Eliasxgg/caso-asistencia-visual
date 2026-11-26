# Arquitectura y recorrido

## Separación de responsabilidades

```mermaid
flowchart LR
    S[Persona que solicita ayuda] --> W[Interfaz web]
    V[Voluntario] --> W
    W --> A[Firebase Authentication]
    W --> F[Cloud Firestore: salas]
    W --> R[Agora RTC: audio y video]
    H[Firebase Hosting histórico] -. frontend .-> W
```

La arquitectura académica principal combina una interfaz HTML/CSS/JavaScript, autenticación anónima y documentos en Firestore con un canal de Agora. La presencia de Hosting en el esquema corresponde al alojamiento histórico, no a una nueva publicación de la recuperación.

| Componente | Responsabilidad | Ejemplo del recorrido |
|---|---|---|
| Interfaz | Presentar opciones, escuchar eventos y comunicar el estado | Elegir pedir/ofrecer ayuda y utilizar controles. |
| Authentication | Dar una identidad técnica anónima a cada participante | Saber qué identidad solicita o acepta una sala. |
| Firestore | Conservar y validar estado y asignación | Espera, asignación de un ayudante y cierre. |
| Agora | Publicar y suscribir pistas de audio/video en un canal | Ver y escuchar al otro participante. |
| Servidor local de preparación | Servir archivos y configuración de cliente | Abrir la versión comprobada desde localhost. |

Firestore no almacena ni retransmite la llamada. El servidor local tampoco actúa como servidor de medios.

## Ciclo de sala de la recuperación de 2026

```mermaid
flowchart LR
    C[Crear sala] --> E[En espera]
    E --> T[Asignar un ayudante por transacción]
    T --> L[Conectar y publicar pistas en Agora]
    L --> F[Finalizar y detener pistas]
    F --> X[Sala cerrada]
    E --> X
```

El documento identifica al solicitante y al ayudante, el estado, el número de participantes y las fechas. Una transacción evita asignar dos ayudantes a la misma sala. La marca de ayuda completada se activa al finalizar; la duración lógica es limitada y no implica borrado físico automático.

El código histórico tenía un ID numérico y un ciclo de contadores diferente. La recuperación corrigió ese comportamiento conservando las tecnologías de integración. No se presenta el esquema nuevo como si fuera idéntico al de 2024.

## Acceso y límites

Ambos participantes son anónimos en la versión principal. Las reglas restringen las operaciones del documento a los papeles previstos, pero no verifican que un voluntario sea idóneo ni sustituyen la autorización del canal RTC. La configuración recuperada conserva el modo heredado con App ID y sin tokens; no es una propuesta de seguridad para un servicio público con datos personales.

No se incorporan credenciales, endpoints de cuenta, documentos originales ni código de la implementación en este repositorio.
