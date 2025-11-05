# #1 - Reunión inicial - 15/10/25
## Asistentes
- Diego Oliver
- Miguel Cruz
- Adrián González

El resto de miembros del grupo no pudieron asistir debido a la incompatibilidad de horarios al ser de distintos grupos de clase.
## Fecha y hora
15 de octubre de 2025, de 10:00 a 11:30
## Orden del día
### 1. Creación y redacción de supuestos del problema
- Un Requisito Funcional se mapeará en un solo Caso de Uso (1:1).
- Un Caso de Uso se realizará en una y solo una iteración (1:1).
- La unidad de esfuerzo serán las horas, el esfuerzo que se supone para cada caso de uso es inversamente proporcional a la prioridad del requisito siguiendo la formula:  1/PRIORIDAD * 90
- Asumimos que el coste por hora es equitativo para todos y al ser desarrolladores inexpertos se nos asignará un sueldo de 12€/hora.
- Asumimos una jornada laboral de 40 horas/semana por miembro del equipo. El equipo puede realizar horas extras cobradas al doble si es con el fin de evitar que se quede una o dos horas de esfuerzo restantes ralentizando el proyecto por tener que hacer solo esas horas el día siguiente.
- En la planificación no se trabajará los fines de semana (sábados y domingos) ni los días festivos (las reuniones sí podrán serlo), en caso de que el desarrollo se extienda los empleados no trabajarán teniendo vacaciones en el periodo de navidad (del 20 de diciembre al 9 de enero ambos incluidos) ni en semana santa (del 27 de marzo al 6 de abril ambos incluidos). Como excepción se podrá trabajar en cualquiera de los días indicados si es para realizar una reunión (se especifica más abajo).
- La prioridad se designará teniendo en cuenta el siguiente orden: 1º que tanto se necesita el requisito para establecer la funcionalidad de otros requisitos (a más dependan de este se le dará mayor prioridad), 2º importancia para el cliente (si no se especifica asumimos que el cliente le dará más importancia a los componentes que dispongan de una interfaz como logins), 3º dificultad, esta se establecerá en función de si para implementarlo solo hay que aplicar lógica y condicionales, o si hay que implementar una base de datos o si hay que establecer un sistema distribuido (seguid el orden de asignaturas de la carrera ejemplo: prog2<redes2<bbdd<inteligentes).
- De esas horas de carga total de trabajo se reparten con el siguiente porcentaje:
	- Requisitos=5%, a menos que sean más de 6 horas en cuyo caso se reparten las horas equitativamente entre el resto 
	 - Analisis=15% 
	 - Diseño=25% 
	 - Implementación=45% 
	 - Pruebas=10%
	 (Nota: estos porcentajes son orientativos y aún no son definitivos)
- El día que se termine un caso de uso no se podrá empezar otro distinto
- Los días de reunión tampoco se podrá avanzar en el proyecto, las horas de cada reunión tendrán un nº de horas variables según lo que se tarde en ellas, el coste por reunión es fijo a 10€/hora*\participante en la reunión, este coste se duplica si el equipo se reune en fin de semana o festivo (se consideran horas extra)-
	Por simplicidad asumiremos que tendremos una Iteración 0 en la fase de inicio, varias iteraciones correspondientes a la realización de los diferentes casos de uso, y una última Iteración N, que se ejecutaría en la fase de transición y donde se realizarían tareas relacionadas con el cierre del proyecto, como la integración, las pruebas de integración, el despliegue, el manual de usuario, etcétera. Supongamos que el coste de la iteración 0 es de 1000 € , y el coste de la iteración N es de 2000 €. Tened en cuenta que esos costes son los correspondientes a recursos humanos. Sería interesante discutir si hay algún coste más que se deba incluir (en esto pueden ayudar los miembros del equipo de trabajo que estén cursando la intensificación de tecnologías de información).
### 2. Identificación de requisitos
#### 2.1. Requisitos funcionales
##### 2.1.1 Para los estudiantes

|  ID  |                   Nombre                    | Descripción |
| :--: | :-----------------------------------------: | ----------- |
| RF1  | Búsqueda general del catálogo bibliográfico |             |
| RF2  |    Búsqueda por asignaturas matriculadas    |             |
| RF3  |      Reserva y renovación de préstamos      |             |
| RF4  |       Acceso a recursos electrónicos        |             |
| RF5  |     Consulta de historial de préstamos      |             |
| RF6  |    Solicitud de adquisición de material     |             |
| RF7  |         Notificaciones automáticas          |             |
| RF8  |         Reserva de espacios físicos         |             |
| RF9  |            Préstamo de hardware             |             |
| RF10 |         Acceso a grupos de estudio          |             |
| RF11 |         Acceso a clubes de lectura          |             |
##### Para los docentes e investigadores

|  ID  |                 Nombre                 | Descripción |
| :--: | :------------------------------------: | ----------- |
| RF12 |  Gestión de bibliografía recomendada   |             |
| RF13 | Gestión de bibliografía para proyectos |             |
| RF14 |      Gestión de grupos de estudio      |             |
| RF15 |                                        |             |
| RF16 |                                        |             |
| RF17 |                                        |             |

### 3. Asignación de roles inicial
- Coordinador general: Adrián González
- Responsable de Documentación y Wiki: Asier Lizcano
- Responsable de Planificación y Costes: Jose Diaz
- Responsable de UML / Visual Paradigm: Miguel Cruz
- Responsable de GitHub / Configuración: Diego Oliver
- Responsable de Maven / Planificación: Raul Grey