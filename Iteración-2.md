#### [Inicio](https://github.com/Adr1anGonz/ISO25-ISO2-BC7/wiki) / [Iteraciones](https://github.com/Adr1anGonz/ISO25-ISO2-BC7/wiki/Iteraciones) / [Iteración 2](https://github.com/Adr1anGonz/ISO25-ISO2-BC7/wiki/Iteraci%C3%B3n-2)
---
## Iniciada: 23/12/2025 - Terminada: 23/12/2025
# Introducción
No se desglosará de nuevo los sobrecostes previos ya que están explicados en la Iteración 1, sin embargo si vamos a mencionar que el equipo tuvo un error al desarrollar esta iteración que no fue descubierta hasta empezar la Iteración 3 y es que nuestro equipo debido a un error de comunicación hizo accidentalmente el RF18 correspondiente a la Iteración 3 original, recordemos que la Iteración 2 actual debía hacer el RF29 la cual se movió dejando de ser la Iteración 1 de la planificación a la Iteración 2 actual tal y como se explicó en la introducción de la iteración anterior, el mayor problema que ha supuesto este error, además de hacer la planificación fuera de orden, ha sido que el resultado de esta iteración se añadió también de forma accidental al Componente 1 (cuando era parte del Componente 2), ya una vez implementada la Iteración 3 con el RF29 este error se corrigió satisfactoriamente, este proceso se explica mejor en el apartado de la wiki correspondiente a la Iteración 3, lo que sí mencionaremos es que el error no fue detectado antes pues según se iba avanzando de fase los miembros que tenían que hacer la siguiente fase solo se fijaban en los diagramas que les tocaba adaptar en su fase sin conocer el origen, por ejemplo en la implementación el equipo tenía acceso a los diagramas previos y a lo que pedía implementar el RF pero desconocía el número del requisito al que correspondía y si era el que tocaba para esa iteración, lo mismo pasó con el resto de equipos incluido el primero, el de requisitos, ya que les llegó de forma errónea la información de que requisito funcional debían adaptar. El error no ha supuesto ningún sobrecoste ni de tiempo ni de dinero, pero sí supuso una mejora en la metodología de trabajo ya que a partir de ese entonces todos los miembros revisaban en múltiples ocasiones si estaban realizando el requisito funcional que tocaba realizar además de prestar más atención a las fases previas. Explicado el motivo del cambio, hablemos de la iteración en sí

La iteración 2 acabó implementando el RF18 correspondiente al caso de uso 18, este caso de uso buscaba lo siguiente: "Alta, baja y modificación de usuarios de tipo docente y estudiante.". Aunque como hemos mencionado se hiciese en orden equivocado se puede apreciar que el caso de uso a implementar tenía una alta relación con el caso de uso de la Iteración 1 lo que agilizó mucho el proceso para realizar este requisito funcional.

La carga de trabajo en la planificación original, nótese como originalmente era la Iteración 3, se distribuyó de la siguiente forma:

<img width="437" height="242" alt="image" src="https://github.com/user-attachments/assets/14141749-3744-4192-8aa8-48bdea528c1e" />

Esta iteración logró hacerse más rápido de lo esperado, se esperaba que fuera a tomar 22 horas concurrentes de esfuerzo, lo que supondría estar 3 días con la iteración, pero el hecho de haber trabajado en la 1 con elementos relacionados con esta redujeron la carga a 5 horas concurrentes, para esta iteración se trabajó más en la distancia haciendo un mayor uso de github gracias a la reunión de finalización de la Iteración 1, ahí nuestro equipo ganó mucha experiencia manejándose con la herramienta, pero se siguió haciendo cosas en local o presencial.


# Requisitos
### Responsables:
- Asier Lizcano Castaño (1 hora)
- José Díaz-Malaguilla Serrano de la Cruz (1 hora)

La fase de requisitos transcurrió según la planificación y no hubo ningún tipo de retraso ni imprevisto pero al haber trabajado en periodo vacacional han trabajado como horas extra lo que supone un gasto adicional de 24€, realizaron los diagramas de casos de uso tanto para cliente como para servidor.
- Diagrama Cliente
<img width="467" height="212" alt="image" src="https://github.com/user-attachments/assets/f10fc9a1-8c78-4859-b9aa-11dce5815508" />

- Diagrama Servidor
<img width="480" height="162" alt="image" src="https://github.com/user-attachments/assets/d570a9fe-77d2-4497-8d23-777413a0cfd6" />

Este requisito funcional es uno de los que más se ve influenciado por los requisitos no funcionales 2, 5, 6, 7 y 8, es por eso que nuestro equipo de requisitos creó junto a los diagramas un control de flujo para cliente y servidor.
-Flujo Cliente:
"ITERACIÓN 2 - CLIENTE
Caso de uso: Gestión de usuarios (RF18 / CU18)

Actor principal:
Personal bibliotecario

Precondiciones:
- El usuario ha iniciado sesión.
- El usuario tiene permisos de bibliotecario.

Postcondiciones:
- Se envía al servidor la solicitud de alta, baja o modificación de usuarios.

Flujo principal:
1. El bibliotecario accede a la gestión de usuarios.
2. El cliente muestra las opciones disponibles.
3. El bibliotecario introduce los datos del usuario.
4. El cliente valida los datos introducidos.
5. El cliente envía la solicitud al servidor.
6. El cliente recibe la respuesta del servidor.
7. El cliente muestra confirmación de la operación.

Flujos alternativos:
A1. Datos inválidos:
- El cliente muestra error y no envía la solicitud.

A2. Error del servidor:
- El cliente muestra mensaje de fallo."

-Flujo Servidor:
"ITERACIÓN 2 - SERVIDOR
Caso de uso: Gestión de usuarios (RF18 / CU18)

Actor principal:
Cliente

Actor secundario:
Base de datos

Precondiciones:
- El cliente envía una solicitud válida.

Postcondiciones:
- El usuario queda creado, modificado o eliminado.

Flujo principal:
1. El servidor recibe la solicitud.
2. El servidor valida los permisos.
3. El servidor procesa la operación solicitada.
4. El servidor actualiza la base de datos.
5. La base de datos confirma la operación.
6. El servidor responde OK al cliente.

Flujos alternativos:
B1. Permisos insuficientes:
- El servidor rechaza la operación.

B2. Error en base de datos:
- El servidor devuelve error."


# Análisis
### Responsables:
- Asier Lizcano Castaño (1 hora)
- José Díaz-Malaguilla Serrano de la Cruz (1 hora)

La fase de requisitos transcurrió más rápido de lo esperado gracias al buen diseño en la fase de requisitos, se consiguió que Asier ahorrase 3 horas y José 2, aunque estas horas realizadas fueron horas extra lo que supone un gasto adicional de 24€ es cierto que se ahorra con respecto a la planificación original 5 horas * 12€/h = 60€ (no lo tenemos en cuenta como horas extra porque no se planificaron así). Para las próximas secciones se mostrará un desglose del ahorro más resumido pero la lógica es la misma. Los diagramas generados en esta fase han sido los siguiente: 
- Diagrama Cliente
<img width="912" height="818" alt="image" src="https://github.com/user-attachments/assets/8bc8404f-704e-4ae4-b999-876c0e392b7e" />

- Diagrama Servidor
<img width="920" height="855" alt="image" src="https://github.com/user-attachments/assets/04e8a9e8-0ecf-4a23-af18-a7f587a2a056" />


# Diseño
### Responsables:
- Adrián González Ruiz (1 hora)
- Miguel Cruz Ureña (1 hora)

La fase de diseño ha sufrido un ahorro de 4 horas para Adrián y 5 para miguel, sus horas de trabajo han costado 24€ adicionales, pero se ha ahorrado 108€, los diagramas que han generado han sido los siguientes:
- Diagrama Cliente
<img width="467" height="316" alt="image" src="https://github.com/user-attachments/assets/763452ac-9d96-480e-a65d-fcd9903f3ec0" />

-Diagrama Servidor
<img width="452" height="291" alt="image" src="https://github.com/user-attachments/assets/8a2e8031-1b95-4e64-8bc7-209a22e03ea7" />


# Implementación
### Responsables:
- Diego Oliver Ortiz (2 horas)
- Raúl Grey Corredor (2 horas)

La fase de implementación al hacerse bajo horas extra ha supuesto un sobrecoste de 48€, pero se han ahorrado 12 horas de trabajo totales que suponen un ahorro monetario de 144€.
El código generado por esta fase está en la sección de implementación (por parte de servidor y cliente) y es accesible en release en el componente 2, aquí mostraremos únicamente las clases creadas:
- Clases  Cliente
<img width="1567" height="222" alt="image" src="https://github.com/user-attachments/assets/fb130006-6b39-49ab-82d6-23f220d3a531" />

- Clases Servidor
<img width="1570" height="187" alt="image" src="https://github.com/user-attachments/assets/2b37cec0-22d8-4a5a-9a5f-be32f547c4f9" />


# Pruebas
### Responsables:
- Asier Lizcano Castaño (1 hora)
- José Díaz-Malaguilla Serrano de la Cruz (1 hora)
- Adrián González Ruiz (1 hora)
- Miguel Cruz Ureña (1 horas)

Las 4 horas totales de pruebas se asumen como sobrecoste a 48€, pero se logra ahorrar 5 horas en esta fase que hace que podamos ahorrar 60€, las clases de prueba se citan a continuación:
- Clases de prueba Cliente
<img width="1563" height="217" alt="image" src="https://github.com/user-attachments/assets/42771ee6-8771-4209-876f-8e8603abd4c3" />

- Clases de prueba Servidor
<img width="1567" height="181" alt="image" src="https://github.com/user-attachments/assets/11681311-d890-4f9d-bfe5-c6eb43cbb8fe" />


# Resumen y desglose de costes
En conclusión la Iteración 2 se logró trabajar de forma más efectiva gracias a la practica acumulada durante la Iteración 1, esto se vio reflejado en como se han podido ahorrar horas sobre la planificación original, lo que ahorra un poco en el presupuesto que es esencial teniendo en cuenta el sobrecoste a causa de no haber progresado en los primeros días.

### Ahorros Iteración 2:
Los ahorros incluyen restar el sobrecoste que supone que se esté haciendo esta iteración en periodo vacacional
- Horas ahorradas: 31
- Días laborables ahorrados: 2
- Días naturales ahorrados totales: 2
- Dinero ahorrado: 204€

### Sobrecostes y ahorros acumulados:
A partir de ahora se empieza a descontar todos los ahorros también
- Horas ahorradas trabajadas en iteraciones: 15
- Días laborables adicionales: 35
- Días naturales adicionales: 55
- Dinero adicional: 4020€