#### [Inicio](https://github.com/Adr1anGonz/ISO25-ISO2-BC7/wiki) / [Gestión de mantenimiento](https://github.com/Adr1anGonz/ISO25-ISO2-BC7/wiki/Gesti%C3%B3n-de-mantenimiento)
---
# Introducción
Este documento describe el plan de mantenimiento definido y ejecutado sobre el proyecto general de la **Biblioteca**, desarrollado en **Java** y validado mediante **pruebas unitarias**.

El sistema proporciona las funcionalidades principales asociadas a la gestión bibliotecaria, tales como:
- Administración de libros  
- Gestión de usuarios  
- Préstamos  
- Devoluciones  

El objetivo de esta fase es aplicar técnicas de:
- Mantenimiento **preventivo**
- Mantenimiento **correctivo**
- Mantenimiento **perfectivo**

Todo ello apoyándose en herramientas de **análisis estático** y **testing automatizado** integradas en **Maven**, con el fin de:
- Mejorar la calidad interna del software  
- Facilitar su mantenibilidad  
- Aumentar la fiabilidad ante futuras modificaciones o ampliaciones  

---
# Estado inicial del sistema (evaluación)
Antes de ejecutar el plan de mantenimiento, el proyecto contaba con una versión funcional que cubría correctamente los requisitos básicos del dominio del problema.

El sistema era estable y permitía realizar las operaciones principales esperadas. No obstante, tras integrar herramientas de análisis estático y generación de informes, se realizó una evaluación inicial más exhaustiva para detectar debilidades internas no apreciables únicamente desde el uso funcional.
## 2.1 Resultados del análisis inicial
El análisis del estado inicial del sistema se basó en los informes generados mediante plugins integrados en Maven.
### PMD
El análisis con **PMD** permitió identificar:
- Métodos con complejidad condicional mejorable  
- Código correcto pero susceptible de simplificación para mejorar legibilidad  
- Oportunidades de refactorización para facilitar el mantenimiento futuro  
### FindBugs
El análisis realizado por **FindBugs**:
- No detectó errores críticos ni defectos graves  
- Señaló algunos anti-patrones potenciales de bajo impacto  
### Checkstyle
El uso de **Checkstyle** reveló:
- Pequeñas inconsistencias de estilo  
- Diferencias de nomenclatura y formato que dificultan la lectura  
### JaCoCo
Los informes de cobertura mostraron que:
- La cobertura de pruebas era adecuada, pero no completa  
- Existían escenarios y casos límite no cubiertos  
### Testing (JUnit / Surefire)
Las pruebas unitarias existentes:
- Se ejecutan correctamente y todas pasan  
- Cubren los casos principales  
- No contemplan todos los escenarios límite o entradas inválidas  

> **Conclusión de la evaluación inicial:**  
> El sistema funciona correctamente, pero existen claras oportunidades de mejora desde el punto de vista del mantenimiento preventivo.

---
# Identificación de cambios posibles
A partir del análisis del estado inicial, se identificaron los siguientes cambios potenciales:

| ID | Tipo de mantenimiento | Descripción |
|----|----------------------|-------------|
| C1 | Preventivo | Ampliar el conjunto de pruebas unitarias |
| C2 | Preventivo | Incrementar la cobertura de código según JaCoCo |
| C3 | Preventivo | Reducir avisos de estilo y mejorar legibilidad |
| C4 | Correctivo | Revisar manejo de errores y excepciones |
| C5 | Perfectivo | Mejorar organización y estructura de módulos |

Estos cambios se consideran coherentes con los objetivos del proyecto y adecuados a su tamaño y complejidad.

---
# Análisis de impacto y viabilidad
Para cada cambio identificado se realizó un análisis de impacto y viabilidad, con las siguientes conclusiones generales:
- **Impacto en el sistema:** Bajo  
- **Riesgo asociado:** Bajo  
- **Código productivo afectado:** Mínimo  
- **Coste de implementación:** Bajo  
- **Beneficio esperado:** Alto  

Dado que los cambios no afectan significativamente a la funcionalidad existente y aportan beneficios claros a medio y largo plazo, todos fueron considerados **viables y recomendables**.

---
# Priorización de los cambios

| Cambio | Prioridad | Justificación |
|------|----------|---------------|
| C4 | Alta | Aumenta la robustez mediante mejor gestión de errores |
| C1 | Alta | Incrementa la fiabilidad del sistema |
| C2 | Media | Mejora la calidad interna |
| C5 | Media | Facilita la evolución futura |
| C3 | Baja | Mejora la legibilidad y uniformidad |

---
# Plan de mantenimiento definido
Con base en los análisis anteriores, se definió el siguiente plan:
- **Rama de trabajo:** Mantenimiento  
- **Responsable:** Equipo del proyecto  
- **Cambios incluidos:** C1, C2, C3, C4 y C5  
- **Fecha de inicio:** Definida durante la práctica  
- **Fecha de finalización estimada:** Definida durante la práctica  
- **Estado del plan:** Aprobado  

Este plan se considera adecuado y proporcionado para el alcance del proyecto.

---
# Ejecución del plan de mantenimiento
El plan se ejecutó conforme a lo establecido. Las principales acciones fueron:
- Ampliación y reorganización de pruebas unitarias  
- Mejora de la cobertura de código  
- Revisión del manejo de errores y excepciones  
- Aplicación de recomendaciones de estilo  
- Generación de informes mediante `mvn site:site`

---
# Estado final del sistema
Tras la ejecución del plan, el sistema presenta los siguientes resultados:
- **PMD:** Reducción de avisos relevantes  
- **FindBugs:** Sin errores críticos  
- **Checkstyle:** Mayor consistencia de estilo  
- **JaCoCo:** Incremento de cobertura  
- **Testing:** Todas las pruebas pasan correctamente  

El sistema es ahora más robusto, claro y preparado para su evolución futura.

---
# Comparativa estado inicial vs estado final

| Aspecto             | Estado inicial | Estado final |
| ------------------- | -------------- | ------------ |
| Conjunto de pruebas | Básico         | Ampliado     |
| Cobertura           | Media          | Mayor        |
| Manejo de errores   | Parcial        | Más completo |
| Mantenibilidad      | Correcta       | Mejorada     |

---
# Conclusión
El mantenimiento realizado ha permitido mejorar significativamente la **calidad interna** del proyecto de la Biblioteca sin alterar su funcionalidad.

El uso de herramientas de análisis estático junto con un plan de mantenimiento estructurado ha contribuido a aumentar:
- Fiabilidad  
- Testabilidad  
- Mantenibilidad  

Este enfoque preventivo reduce el coste de mantenimiento futuro y facilita la evolución del proyecto, cumpliendo plenamente los objetivos planteados en la práctica de **Gestión del Mantenimiento**.
