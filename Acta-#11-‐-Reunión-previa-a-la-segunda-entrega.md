#### [Inicio](https://github.com/Adr1anGonz/ISO25-ISO2-BC7/wiki) / [Actas de reunión](https://github.com/Adr1anGonz/ISO25-ISO2-BC7/wiki/Actas-de-reuni%C3%B3n) / [Reunión previa a la segunda entrega](https://github.com/Adr1anGonz/ISO25-ISO2-BC7/wiki/Acta-%2311-%E2%80%90-Reuni%C3%B3n-previa-a-la-segunda-entrega)
---
# #11 - Reunión previa a la segunda entrega
## Fecha y hora
18 de diciembre de 2025 a las 16:00
## Asistentes
- Diego Oliver Ortiz
- Miguel Cruz Ureña
- Adrián González Ruiz
- Asier Lizcano Castaño
- Raúl Grey Corredor
## Orden del día
### 1. Filosofía de trabajo en las iteraciones
Diego explica al equipo cómo se trabajará durante el desarrollo de las iteraciones, para evitar confusiones y asegurar la coordinación entre todo el equipo, haciendo hincapié en cómo trabajar con commits, ramas y git. También explica como subir el código de los tres problemas del segundo enunciado, para la entrega de mañana.
La metodología de trabajo será la siguiente:
#### Metodología de trabajo e iteraciones
- El trabajo se agrupará **por componentes**.
- En el **Problema 1**, los casos de uso **29** y **31** corresponden a las **iteraciones 1 y 2**.
- Cada iteración debe quedar reflejada en la **wiki**, del mismo modo que se hizo con la **iteración 0**, incluyendo:
  - Descripción de la iteración
  - Requisitos abordados
  - Análisis
  - Diseño (diagramas)
  - Implementación
---
#### Gestión de ramas (Git)
- No se trabajará directamente sobre la **rama principal**.
- La estructura de ramas será la siguiente:
  - Rama principal (`main` o `release`)
  - Rama `develop`, donde se integrarán los cambios de cada iteración
  - Subramas por componente o problema, por ejemplo:
    - `feature/problema1-iteracion1`
    - `feature/problema1-iteracion2`
##### Flujo de trabajo
1. Crear una rama de *feature* a partir de `develop`
2. Desarrollar en esa rama la iteración correspondiente
3. Realizar *merge* a `develop` cuando la iteración esté terminada
4. Cuando se vaya a sacar una versión, hacer *merge* de `develop` a `release`

Este flujo permite subir las iteraciones de forma ordenada y dejar clara la evolución del proyecto.

---
#### Documentación por iteraciones
- El **documento de requisitos** será subido por **Asier** y **José**, respetando siempre la solución ya implementada.
- En cada iteración se deberá añadir:
  - Documento de análisis, reutilizando y adaptando la información de la iteración 0
  - Diagrama de casos de uso correspondiente a la iteración
- La documentación debe seguir la **estructura ya definida en la wiki de la iteración 0**.

---
#### Diagramas y modelo
En la fase de análisis se deben incluir:
- Diagramas de casos de uso
- Diagramas de comunicación o secuencia  
  - Cortos
  - Centrados en los escenarios clave
##### Herramientas
- Los diagramas deben realizarse con la **herramienta indicada por el profesor** (Visual Paradigm versión de escritorio, no la versión web).
- Al exportar los diagramas:
  - La herramienta añade una marca de agua
  - Será necesario retocarla con un editor de imágenes, o disimularla para que no aparezca en la memoria final
---
#### Implementación
- En la fase de implementación es suficiente con incluir el **código Java (`.java`)** del problema dentro del proyecto.
- Cada problema debe subirse como un **proyecto Maven**, incluyendo la estructura estándar:
  - `pom.xml`
  - `src/main/java`
  - `src/test/java`

Si hay cualquier duda con todo esto a fin de no cometer más errores, se pide que se comunique al resto de miembros.
## Dudas
No hay dudas en el momento
## Errores cometidos hasta la fecha
Todos los errores que habíamos cometido se han subsanado y se ha justificado cualquier cambio.
## Próximas tareas
- Realizar una reunión el lunes 22 para revisar avances y comprobar que todo está bien subido al repositorio.