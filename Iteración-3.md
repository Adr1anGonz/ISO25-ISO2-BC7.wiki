#### [Inicio](https://github.com/Adr1anGonz/ISO25-ISO2-BC7/wiki) / [Iteraciones](https://github.com/Adr1anGonz/ISO25-ISO2-BC7/wiki/Iteraciones) / [Iteración 3](https://github.com/Adr1anGonz/ISO25-ISO2-BC7/wiki/Iteraci%C3%B3n-3)
---
## Iniciada: 24/12/2025 - Terminada: 25/12/2025
# Introducción
Al inicio de esta iteración Adrián dándole un repaso a la iteración anterior descubrió el error mencionado en el apartado de la wiki correspondiente a la Iteración 2, esto supuso que había que hacer el RF29 fuera de orden, alterando su orden original por segunda vez, a mayores se debía corregir el Componente 1 donde ya se había incluido la Iteración 2 con el requisito funcional equivocado, el plan de acción para corregirlo fue el siguiente: una vez terminada la Iteración 3 seguiría su ciclo natural, de develop se mandaría a testing para hacer las pruebas y de ahí tras las pruebas de vuelta a develop y de normal se quedaría en develop a no ser que fuera a formar un componente pero dado que su componente ya estaba formado no tocaba llevárselo a release, sin embargo había que arreglar el Componente 1 así que se llevó a release donde se llevó toda la rama a hacerle un hotfix ahí se distribuyeron correctamente los elementos y se arregló con éxito el Componente 1, además para no dejar "suelto al contenido de la Iteración 2" se le creó de forma anticipada el Componente 2, finalmente tras aplicar el parche se devolvió resuelto a release, esta tarea fue realizada por Diego.

En cuanto a la Iteración y su requisito funcional, por fin realizamos el RF29 que debe resolver el caso de uso 29 el cual dice: "Los administradores del sistema deben de poder crear reportes de uso a nivel institucional, rendimiento del sistema, datos históricos, métricas, etc…".

La carga de trabajo en la planificación original, nótese como originalmente era la Iteración 1, se distribuyó de la siguiente forma:

<img width="441" height="243" alt="image" src="https://github.com/user-attachments/assets/effa2a55-ed6e-44ed-88aa-095151aa2c7b" />

Al igual que la iteración anterior se logró ahorrar tiempo y días de trabajo gracias de nuevo a la experiencia acumulada, aunque sí que es cierto que de nuevo se trabajó menos con github esta vez y más con visual paradigm online u otras herramientas más rápidas debido a que era Nochebuena y Navidad, motivo también por el que se tardó en subir el contenido a github, aún así logramos ganar tiempo pero se sigue trabajando en periodo vacacional lo que aumenta el coste haciendo que el desglose se quede así:


# Requisitos
### Responsables:
- Asier Lizcano Castaño (1 hora)
- José Díaz-Malaguilla Serrano de la Cruz (1 hora)

La fase de requisitos transcurrió ligeramente más rápido de lo que se estimó, se logró reducir el tiempo de requisitos a una hora por participante (por horas vacacionales 24€ extra totales). Esto hizo que Asier ahorrase 2 horas y José 1 (36€ de ahorro), hicieron los siguientes diagramas:
- Diagrama Cliente
<img width="412" height="465" alt="image" src="https://github.com/user-attachments/assets/5eac8ed5-4725-4dc2-8732-8be8702a9c93" />

- Diagrama Servidor
<img width="640" height="437" alt="image" src="https://github.com/user-attachments/assets/07e0fe3b-cfab-4a71-9cda-f4ae753fb6f9" />


# Análisis
### Responsables:
- Asier Lizcano Castaño (2 horas)
- José Díaz-Malaguilla Serrano de la Cruz (2 horas)

También se pudo ahorrar tiempo en esta fase reduciendo 5 horas a cada uno, teniendo que pagarles 48€ de forma adicional entre los dos, pero reduciendo gastos en 120€, diseñaron para esta fase los siguientes diagramas:
- Diagrama Cliente
<img width="823" height="643" alt="image" src="https://github.com/user-attachments/assets/f7c4a0be-1dfc-4777-be29-348e9ea315f6" />

- Diagrama Servidor
<img width="835" height="622" alt="image" src="https://github.com/user-attachments/assets/f8572fd4-56d1-4c3f-911b-285cd89b99a2" />


# Diseño
### Responsables:
- Adrián González Ruiz (4 horas)
- Miguel Cruz Ureña (4 horas)

La fase de diseño ha sufrido un ahorro de 8 horas para Adrián y 7 para miguel, sus horas de trabajo han costado 96€ adicionales, pero se ha ahorrado 180€ gracias a haber terminado antes, los diagramas que han generado han sido los siguientes:
- Diagrama Cliente
<img width="757" height="356" alt="image" src="https://github.com/user-attachments/assets/9307ae9b-454b-4e63-bfa5-3d09106bd69a" />

-Diagrama Servidor
<img width="570" height="260" alt="image" src="https://github.com/user-attachments/assets/14a8ee07-2718-4578-9b85-ba2d6d9caba3" />


# Implementación
### Responsables:
- Diego Oliver Ortiz (5 horas)
- Raúl Grey Corredor (5 horas)

La fase de implementación al hacerse bajo horas extra ha supuesto un sobrecoste de 120€, pero se han ahorrado 22 horas de trabajo totales que suponen un ahorro monetario de 264€.
El código generado por esta fase está en la sección de implementación (por parte de servidor y cliente) y es accesible en release en el componente 1 gracias a la corrección, aquí solo mostraremos las clases creadas:
- Clases  Cliente
<img width="1563" height="297" alt="image" src="https://github.com/user-attachments/assets/f268fd75-7a1e-4ea4-a7ec-64ec126cf805" />

- Clases Servidor
<img width="1562" height="217" alt="image" src="https://github.com/user-attachments/assets/6b402739-2c29-443c-8daa-5a1d4e86f637" />


# Pruebas
### Responsables:
- Asier Lizcano Castaño (2 horas)
- José Díaz-Malaguilla Serrano de la Cruz (2 horas)
- Adrián González Ruiz (2 horas)
- Miguel Cruz Ureña (2 horas)

También en las pruebas se ha ahorrado tiempo, especialmente para José que ahorra 4 horas, el ahorro total ha sido de 11 horas de trabajo acumulado, en coste supondrá el adicional del periodo vacacional quedando a 96€, pero se consigue ahorrar 132€, las clases de prueba que han creado se muestran a continuación: 
- Clases de prueba Cliente
<img width="1567" height="302" alt="image" src="https://github.com/user-attachments/assets/d51dff1b-f823-4235-8177-8f686e611215" />

- Clases de prueba Servidor
<img width="1561" height="218" alt="image" src="https://github.com/user-attachments/assets/79cc84b6-1f5b-472a-a0fe-3a03d52bd162" />


# Resumen y desglose de costes
En conclusión la creación de la Iteración 3 ha sido un éxito teniendo en cuenta los múltiples retrasos que ha sufrido la inclusión del requisito funcional 29 y teniendo en cuenta nuestro error en la iteración anterior, nos hemos sabido adaptar al cambio y hemos conseguido corregir el componente. Es importante mencionar como de nuevo se ha conseguido ahorrar mucho tiempo y dinero, si se sigue con esta dinámica se podría compensar en gran parte las perdidas iniciales.

### Ahorros Iteración 3:
- Horas ahorradas: 49
- Días laborables ahorrados: 4
- Días naturales ahorrados totales: 4
- Dinero ahorrado: 204€

### Sobrecostes y ahorros acumulados:
- Horas ahorradas trabajadas en iteraciones: 64
- Días laborables adicionales: 31
- Días naturales adicionales: 51
- Dinero adicional: 3816€