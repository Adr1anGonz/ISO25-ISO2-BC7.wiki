#### [Inicio](https://github.com/Adr1anGonz/ISO25-ISO2-BC7/wiki) / [Iteraciones](https://github.com/Adr1anGonz/ISO25-ISO2-BC7/wiki/Iteraciones) / [Iteración 1](https://github.com/Adr1anGonz/ISO25-ISO2-BC7/wiki/Iteraci%C3%B3n-1)
---
## Iniciada: 15/12/2025 - Terminada: 22/12/2025
# Introducción
La Iteración 1 comienza tras 35 días laborables de retraso, los primeros 15 días laborables (los días iniciales de reunión no se avanzaba en el proyecto) corresponden a la Fase de Inicio la cual se estimó en un principio a 5 días laborables terminando originalmente el 21 de octubre, sin embargo se terminó retrasando hasta el 14 de noviembre lo que supone un retraso de 24 días naturales, recordemos que el sobrecoste que esto implicó fue de 3000€ (obtenidos de extrapolar el coste de 1000€ en 5 días de la planificación original viendo el coste/día laborable). Los otros 20 se debieron a nuestros errores, mala organización y reorganización del proyecto mencionadas en el documento de justificación de la reestructuración del proyecto, en días naturales supone 31 días. No supuso ningún sobrecoste económico pues nuestro equipo no estuvo desarrollando iteraciones como tal.
Por lo tanto damos comienzo a esta Iteración 1 con los siguientes sobrecostes: 3000€, 35 días laborables de retraso y 55 días naturales de retraso.

El objetivo original de la Iteración 1 era desarrollar el RF29, sin embargo se tomo de forma unánime la decisión de realizar en primer lugar el RF31, el cual se iba a realizar originalmente en la Iteración 2. El motivo de este cambio es la relevancia e importancia del sistema de inicio de sesión, al realizar la planificación en la Iteración 0 no se tuvo en cuenta de forma completa (sí parcialmente pues se le asignó una alta prioridad y se conocía lo fundamental que era el sistema), a la hora de empezar con el desarrollo de la iteración el equipo al completo vio rápidamente que era inviable continuar realizando el RF29 como parte de la primera iteración y consideramos que era esencial cambiar lo antes posible al desarrollo del elemento más fundamental, siendo la gestión de usuarios, este cambio se hizo de forma tan anticipada que no ha supuesto sobrecostes de tiempo dinero, la iteración se terminó retrasando posteriormente, pero por motivos ajenos a este cambio.
En conclusión en la Iteración 1 se ha realizado el RF31 correspondiente al CU31, el cual en la Iteración 0 determinamos que era: "Al acceder al sistema cualquier usuario no identificado debe iniciar sesión". Se planificarán los elementos necesarios de forma directa para este inicio de sesión como los indirectos como los tipos de usuarios por ejemplo.

La carga de trabajo en la planificación original, nótese como originalmente era la Iteración 2, se distribuyó de la siguiente forma:

<img width="436" height="242" alt="image" src="https://github.com/user-attachments/assets/e0d4fbb5-e097-484e-a621-44cad5d9aad3" />

Para esta iteración se estuvo trabajando con repositorios locales, en físico o compartiendo la información de forma directa, no se subió nada al repositorio hasta la reunión del día 22 de diciembre donde se subió todo de forma coordinada para que todos los miembros aprendieran la metodología de trabajo con github. Una vez en la reunión se subió todo de forma secuencial y respetando el orden real de trabajo que habíamos estado teniendo. Se subieron los documentos a sus carpetas correspondientes, donde todos los diagramas o código se encuentran disponibles para todos, esto aplica para toda futura iteración.


# Requisitos
### Responsables:
- Asier Lizcano Castaño (3 horas)
- José Díaz-Malaguilla Serrano de la Cruz (2 horas)

La fase de requisitos transcurrió según la planificación y no hubo ningún tipo de retraso ni imprevisto, trabajaron en paralelo durante el primer día de la iteración y realizaron los diagramas de casos de uso tanto para cliente como para servidor del RF31
- Diagrama Cliente
<img width="578" height="227" alt="image" src="https://github.com/user-attachments/assets/abb6c007-0496-4aff-ba1d-933598c5b638" />

- Diagrama Servidor
<img width="428" height="375" alt="image" src="https://github.com/user-attachments/assets/621627b6-ebc2-499d-9a32-c61be7174094" />


# Análisis
### Responsables:
- Asier Lizcano Castaño (7 horas)
- José Díaz-Malaguilla Serrano de la Cruz (7 horas)

La fase de requisitos transcurrió también según lo planeado, trabajaron Asier y José en paralelo el primer día tras acabar la fase de requisitos, se decidió que crearían diagramas de comunicación tanto en vista estática como dinámica para representar mejor el flujo de trabajo.
- Diagrama Cliente
<img width="607" height="670" alt="image" src="https://github.com/user-attachments/assets/f0227775-ba81-4efc-9fdf-a3bd55d671a6" />

- Diagrama Servidor
<img width="897" height="796" alt="image" src="https://github.com/user-attachments/assets/171f64db-b0a9-4eef-82a5-bc09373604e6" />


# Diseño
### Responsables:
- Adrián González Ruiz (13 horas)
- Miguel Cruz Ureña (14 horas)

La fase de diseño fue la primera en sufrir un retraso de dos horas por responsable, esto se debió que se quiso priorizar el crear un buen y robusto diagrama para que la implementación fuera igual de robusta y al ser esta una de las partes más criticas del sistema se quiso asegurar que mantenían un alto nivel de calidad. Al ser dos horas por responsable y estando aún fuera del periodo vacacional estas horas no cuentan como horas extra por lo tanto solo han supuesto un sobrecoste de 48€. Los diagramas que realizaron se muestran a continuación:
- Diagrama Cliente
<img width="501" height="425" alt="image" src="https://github.com/user-attachments/assets/fd610e17-b6d0-47ee-8bc9-53272b310098" />

-Diagrama Servidor
<img width="596" height="128" alt="image" src="https://github.com/user-attachments/assets/0e5fa687-6b76-4424-8831-8baf2b0bb0fc" />


# Implementación
### Responsables:
- Diego Oliver Ortiz (24 horas)
- Raúl Grey Corredor (24 horas)

La fase de implementación sufrió el retraso más grande al ser la parte más crítica para este requisito funcional, fue la primera fase que trabajó en el horario vacacional que se había establecido originalmente y que fue eliminado posteriormente por el retraso, las horas extras que se han tenido que hacer para esta fase han sido además todas en el periodo vacacional siendo 8 horas cada uno que con el coste de 24€/h en periodo vacacional supone un sobrecoste de: 384€.
El código generado por esta fase está en la sección de implementación (por parte de servidor y cliente) y es accesible en release en el componente 1, aquí mostraremos las clases creadas unicamente:
- Clases  Cliente
<img width="1570" height="392" alt="image" src="https://github.com/user-attachments/assets/de9f85b8-47ed-4832-a193-f0629e8382f6" />

- Clases Servidor
<img width="1567" height="221" alt="image" src="https://github.com/user-attachments/assets/ff38df2d-0952-4eee-80cd-cb74bb6ed7b9" />


# Pruebas
### Responsables:
- Asier Lizcano Castaño (11 horas)
- José Díaz-Malaguilla Serrano de la Cruz (12 horas)
- Adrián González Ruiz (10 horas)
- Miguel Cruz Ureña (9 horas)

Todas las pruebas se hicieron en periodo vacacional así que todas irán en sobrecostes, también todos tardaron 6 horas más de lo planificado en realizar todas las pruebas debido a la complejidad estas, por tanto el desglose de sobrecostes es: 18 horas de trabajo secuencial x 12€/h (coste adicional por estar horas extra) + 24 horas de trabajo secuencial adicional x 24€/h coste de hacer exclusivamente horas extra = 792€ de sobrecostes para las pruebas.
La fase de pruebas implementó clases de prueba que al igual que en la fase anterior su código se puede ver dentro de las carpetas correspondientes, aquí mostraremos las clases de prueba creadas:
- Clases de pruebas Cliente
<img width="1571" height="390" alt="image" src="https://github.com/user-attachments/assets/2a02e321-5d95-41e2-a31b-0a066bec699c" />

- Clases de pruebas Servidor
<img width="1562" height="217" alt="image" src="https://github.com/user-attachments/assets/ee4f97fa-55ca-4fb5-b8f0-092bef0a6bad" />


# Resumen y desglose de costes
En conclusión la Iteración 1 solo se extendió dos días adicionales a la planificación original (tanto laborables como naturales), sin embargo los sobrecostes se han engordado mucho por realizar parte de la iteración en el periodo vacacional. En cuanto a como está realizada para el proyecto ha sido un éxito.

### Sobrecostes Iteración 1:
- Horas trabajadas en iteraciones adicionales: 16
- Días laborables adicionales: 2 (todos los días del periodo vacacional navideño se considerarán laborables por las modificaciones)
- Días naturales adicionales totales: 2
- Dinero adicional: 1224€

### Sobrecostes acumulados:
- Horas trabajadas en iteraciones adicionales: 16
- Días laborables adicionales: 37
- Días naturales adicionales: 57
- Dinero adicional: 4224€