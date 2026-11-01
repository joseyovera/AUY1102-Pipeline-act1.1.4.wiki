# 00 · Entregables del ciclo de vida del software

**Actividad 1.1.2** · Caso de estudio: aplicación de gestión de biblioteca para una universidad.

## Qué se pidió

Identificar los principales **entregables** de cada etapa del Ciclo de Vida del Desarrollo de Software (SDLC). Un entregable es un resultado concreto que queda listo al cerrar una etapa y que sirve de base para la siguiente.

**Analogía:** construir una casa. Primero el presupuesto, luego la lista de lo que pide la familia, los planos, la construcción, la inspección y, por último, las reparaciones cuando ya viven ahí.

```mermaid
flowchart LR
    P[1. Planificación] --> A[2. Análisis]
    A --> D[3. Diseño]
    D --> I[4. Implementación]
    I --> T[5. Pruebas]
    T --> M[6. Mantenimiento]
    M -. mejoras: nueva versión .-> P
```

## Entregables principales por etapa

**1. Planificación:** acta de constitución del proyecto, documento de alcance, estudio de factibilidad, cronograma, presupuesto, asignación de roles, plan de riesgos y plan de comunicación.

**2. Análisis:** especificación de requisitos (ERS/SRS), requisitos funcionales y no funcionales, registro de entrevistas, casos de uso, historias de usuario y requisitos aprobados por el cliente.

**3. Diseño:** documento de arquitectura, modelo de base de datos, wireframes y mockups, prototipo navegable, diagramas UML, diseño de seguridad, especificación de APIs y guía de estilo visual.

**4. Implementación:** código fuente en un repositorio con control de versiones, base de datos implementada, incrementos funcionales, pruebas unitarias, documentación técnica, pipeline CI/CD y ambientes configurados.

**5. Pruebas:** plan de pruebas, casos de prueba, informes de pruebas funcionales, de seguridad y de rendimiento, pruebas de usabilidad, registro de defectos y acta de aceptación del usuario (UAT).

**6. Mantenimiento:** plan de despliegue, manual de usuario y capacitación, plan de mantenimiento, monitoreo, registro de incidencias, notas de versión, plan de respaldo e informes de mejora continua.

## Lo aprendido

- Los entregables **encadenan** las etapas: los requisitos guían el diseño, el diseño guía el código y las pruebas se comparan con los requisitos.
- La **especificación de requisitos** es el entregable más usado en todo el ciclo.
- El ciclo **no termina** en mantenimiento: las mejoras alimentan una nueva planificación.
- Esta conexión con el resto de la Wiki es directa: el **pipeline CI/CD** (página 04) automatiza parte de las etapas de implementación, pruebas y despliegue.
