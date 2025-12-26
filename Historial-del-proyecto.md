#### [Inicio](https://github.com/Adr1anGonz/ISO25-ISO2-BC7/wiki) / [Historial del proyecto](https://github.com/Adr1anGonz/ISO25-ISO2-BC7/wiki/Historial-del-proyecto)
---
## Contexto y objetivo del trabajo

Este proyecto simula el desarrollo de un **Sistema de Gestión de Biblioteca Universitaria**, documentando el proceso mediante **wiki** y **repositorios**, aplicando el **Proceso Unificado de Desarrollo (PUD)**.  
Posteriormente, se abordaron los **tres problemas** del segundo enunciado, incluyendo **diseño de pruebas** e **implementación** en repositorios separados.
Desde el inicio, el equipo persiguió dos objetivos simultáneos:
1. **Realismo del proyecto**: documentación por iteraciones, trazabilidad, criterios de calidad y estructura de repositorio.
2. **Entregas evaluables**: avanzar pese a tutorías, cambios de enunciado y carga académica.
---
## Línea temporal del proyecto
### 15/10/2025 — Reunión inicial: arranque, roles y lectura del enunciado
- Lectura del enunciado y construcción de una interpretación común.
- Definición de **supuestos** para completar el enunciado.
- Asignación de roles iniciales (coordinación, documentación, planificación, UML, GitHub/configuración, Maven).
Se definió “quién empuja qué” desde el primer día, aunque aún quedaba por madurar la **documentación** (actas vs. iteraciones) y la **planificación PUD**.
---
### 18/10/2025 — Diagrama de Casos de Uso: visión global y reparto por bloques
- Creación del **diagrama de casos de uso** para tener visión completa del sistema.
- Reparto por rangos de casos para paralelizar el trabajo.
- Planificación de tutoría para validar diagrama, supuestos y enfoque.
Marca el paso de “entender el enunciado” a “modelar el sistema”.
---
### 24/10/2025 — Tutoría con Moisés: corrección de rumbo
- Aclaración de **qué entra en la Entrega 1**.
- Detección de problemas en el **diagrama inicial** (relaciones y organización).
- Revisión de roles: demasiado orientados a **herramientas** y no a **procesos**.
- Corrección clave: **las actas no deben ser issues**, sino páginas de wiki.
Primer “reset”: se conserva lo útil y se redefine el marco de trabajo para hacerlo evaluable.
---
### 06/11/2025 — Consolidación metodológica
- **Actas** como registro de decisiones.
- **Iteraciones** como evidencia de avance.
- Estructuración del trabajo en **issues**.
- Reasignación de roles (Git, Maven, coordinación, secretaría).
Al convertir confusión en **estructura**, el equipo avanza mejor.
---
### 09/11/2025 — Revisión de Iteración 0: supuestos, esfuerzo y calidad
- Supuestos adicionales (inicio = primera reunión; reparto equitativo de horas extra).
- Calidad como trabajo real: **15% del total**, distribuido por iteraciones.
- Regla sana: quien implementa **no testea** su propia funcionalidad.
---
### 12/11/2025 — Cierre de Iteración 0
- Planificación final y hoja de cálculo.
- Gestión de configuración y diseño inicial de ramas.
- Gestión de calidad y ampliación de requisitos no funcionales.
- Avances de wiki/documentación.
La Iteración 0 queda como **base del proyecto**.
---
### 20/11/2025 — Tras Entrega 1: enunciado 2 y error de arquitectura
- Publicación del **enunciado 2** y dudas sobre el alcance.
- Detección de un error grave: la arquitectura requerida era **cliente/servidor**.
- Solicitud de tutoría para aclarar el alcance real.
Inicio del tramo crítico: riesgo de retraso y dudas de dirección.
---
### 26/11/2025 — Tutoría con Moisés #2: aclaración definitiva
- El enunciado 2 **sustituye parcialmente** al primero.
- No se requiere replantear la planificación.
- Los **tres problemas** deben resolverse en **repositorios adicionales** enlazados.
- En teórica: **código y diseño de pruebas**; en prácticas: **implementación**.
Camino claro hacia entregables concretos.
---
### 10/12/2025 — Reunión de crisis
- Iteraciones no iniciadas a tiempo.
- Persistencia del problema de arquitectura.
- Falta de claridad sobre qué subir por iteración.
Se consulta al profesor de prácticas (Jared) para validar márgenes de maniobra.
---
### 14/12/2025 — Respuesta de Jared: retraso y priorización
- Retraso oficial de la entrega al **26/12/2025**.
- Prioridad: cerrar **entrega teórica** y después iteraciones.
- Parejas para los problemas:
  - Raúl + Asier
  - Adrián + Miguel
  - Diego + José
Segundo “reset”: del caos a un plan realista.
---
### 18/12/2025 — Método definitivo de trabajo
- Trabajo por **componentes**.
- Para el Problema 1: **CU29** y **CU31** → Iteraciones 1 y 2.
- Flujo Git: `develop` + ramas `feature/*` (prohibido trabajar en main).
- Documentación por iteración con estructura fija:
  - Descripción
  - Requisitos
  - Análisis
  - Diseño
  - Implementación
- Diagramas con herramienta de escritorio.
- Subida de cada problema como **esqueleto Maven**.
---
### 22/12/2025 — Subida coordinada y empuje final
- Subida coordinada de la Iteración 1.
- Reparto de carga para cerrar antes del 26/12.
- Implementación de **gestión de mantenimiento** como complemento.
---
## Decisiones clave del proyecto
### 1) Separar “acta” de “avance”
- **Actas**: decisiones, acuerdos y próximos pasos.
- **Iteraciones**: evidencias de avance (análisis, diseño, implementación, tests).
Reduce el caos y mejora la trazabilidad.
---
### 2) Flujo real de trabajo con Git
- Rama principal para releases.
- `develop` para integrar iteraciones.
- `feature/*` por iteración o componente.
Disciplina de merges solo con iteraciones cerradas.
---
### 3) Corrección del error de arquitectura sin romper la planificación
- Mantener planificación.
- Reutilizar el colchón de sobreestimación.
- Repartir esfuerzo entre cliente y servidor.
Estrategia de “salvar el proyecto sin reescribirlo”.
---
### 4) Retrasos convertidos en reglas explícitas
- Subestimación inicial de Iteración 0.
- Inicio tardío de iteraciones.
- Nuevas políticas: trabajo en fines de semana y festivos.
Los fallos se documentan y se vuelven **decisiones trazables**.
---
## Gestión de mantenimiento
Objetivo: mejorar calidad interna sin alterar funcionalidad.
Herramientas y acciones:
- Análisis estático: **PMD**, **Checkstyle**, **FindBugs**
- Cobertura: **JaCoCo**
- Pruebas unitarias: **JUnit / Surefire**
- Informes: **Maven Site**
Cambios identificados (C1–C5) y priorizados, con foco en manejo de errores y ampliación de pruebas.  
Resultado final: **mejoras en avisos, estilo, cobertura y robustez**, manteniendo el comportamiento funcional.

---
## Aprendizaje del equipo
- **Planificación y estructura** reducen interferencias (Adrián).
- **Testing como trabajo real**, no solo asserts (Asier).
- **Organización personal** evita picos de estrés (Miguel).
- **Liderazgo temprano** podría haber mitigado retrasos (Diego).

- **Qué hicimos bien**: estructura, trazabilidad, corrección de rumbo, flujo Git, mantenimiento con herramientas.
- **Qué salió mal**: arquitectura detectada tarde, retrasos por carga externa, iteraciones iniciadas tarde.
- **Qué haríamos distinto**: validar arquitectura desde el día 1, mini-entregas semanales, CI con quality gates, evitar páginas de iteración vacías.

Conclusión: en proyectos grandes no basta el talento técnico; es clave **convertir el trabajo en un sistema** (planificación, roles, evidencias, flujo de ramas, disciplina de pruebas y documentación).