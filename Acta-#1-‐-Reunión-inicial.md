#### [Inicio](https://github.com/Adr1anGonz/ISO25-ISO2-BC7/wiki) / [Actas de reunión](https://github.com/Adr1anGonz/ISO25-ISO2-BC7/wiki/Actas-de-reuni%C3%B3n) / [Acta #1 - Reunión inicial](https://github.com/Adr1anGonz/ISO25-ISO2-BC7/wiki/Acta-%231-%E2%80%90-Reuni%C3%B3n-inicial)
---
# #1 - Reunión inicial - 15/10/25
## Asistentes
- Diego Oliver
- Miguel Cruz
- Adrián González

El resto de miembros del grupo no pudieron asistir debido a la incompatibilidad de horarios al ser de distintos grupos de clase.
## Orden del día
### 1. Creación y redacción de supuestos del problema
- Un Requisito Funcional se mapeará en un solo Caso de Uso (1:1).
- Un Caso de Uso se realizará en una y solo una iteración (1:1).
- La unidad de esfuerzo serán las horas, el esfuerzo que se supone para cada caso de uso es inversamente proporcional a la prioridad del requisito siguiendo la formula:  1/PRIORIDAD * 90
- Asumimos que el coste por hora es equitativo para todos y al ser desarrolladores inexpertos se nos asignará un sueldo de 12€/hora.
- Asumimos una jornada laboral de 40 horas/semana por miembro del equipo. El equipo puede realizar horas extras cobradas al doble si es con el fin de evitar que se quede una o dos horas de esfuerzo restantes para finalizar un requisito funcional lo que ralentizaría el proyecto por tener que hacer solo esas horas el día siguiente.
- En la planificación no se trabajará los fines de semana (sábados y domingos) ni los días festivos, en caso de que el desarrollo se extienda los empleados no trabajarán teniendo vacaciones en el periodo de navidad (del 20 de diciembre al 9 de enero ambos incluidos) ni en semana santa (del 27 de marzo al 6 de abril ambos incluidos). Como excepción se podrá trabajar en cualquiera de los días indicados si es para realizar una reunión (se especifica más abajo).
- La prioridad de los requisitos funcionales se designará teniendo en cuenta el siguiente orden: 1º que tanto se necesita el requisito para establecer la funcionalidad de otros requisitos (a más dependan de este se le dará mayor prioridad), 2º importancia para el cliente: tendrán más importancia los requisitos para el funcionamiento básico de la aplicación (gestiones y controles) y posteriormente se le dará más importancia a elementos con interfaz ya que el cliente podrá ver mejor el progreso del sistema, 3º dificultad, los requisitos más complejos como controles serán más difíciles que sistemas de interacción como recibir notificaciones o acceder a un buscador.
- Se ha hecho un cálculo aproximado del porcentaje de tiempo que llevará cada parte del PUD, el calculo está basado en el porcentaje usado para los ejercicios y nos hemos basado también en una media aproximada de las horas que emplean las empresas reales en cada parte, por tanto la carga total de trabajo se reparten con el siguiente porcentaje:
	 - Requisitos=5%, a menos que sean más de 6 horas en cuyo caso se reparten las horas equitativamente entre el resto 
	 - Analisis=15% 
	 - Diseño=25% 
	 - Implementación=35% 
	 - Pruebas=20%
- El día que se termine un caso de uso no se podrá empezar otro distinto.
- Los días de reunión tampoco se podrá avanzar en el proyecto (con una excepción que mencionamos al final del párrafo), las horas de cada reunión tendrán un nº de horas variables según lo que se tarde en ellas, el coste por reunión es fijo a 10€/hora*(participante en la reunión), este coste se duplica si el equipo se reúne en fin de semana o festivo (se consideran horas extra). Las reuniones a partir del 14 de noviembre se puede trabajar en el proyecto, pero será en horario extralaboral, por tanto serán horas extra (20€/hora al ser una reunión), debido a que se desconoce cuantas reuniones se harán posteriores a ese día se supone para realizar un presupuesto que: se harán 8 reuniones más, que en todas las reuniones participarán todos los miembros y finalmente que todas las reuniones serán de 2 horas, dando un coste total a sumar al final del proyecto de: 1920€
-Por simplicidad asumiremos que tendremos una Iteración 0 en la fase de inicio, varias iteraciones correspondientes a la realización de los diferentes casos de uso, y una última Iteración N, que se ejecutaría en la fase de transición y donde se realizarían tareas relacionadas con el cierre del proyecto, como la integración, las pruebas de integración, el despliegue, el manual de usuario, etcétera. Supongamos que el coste de la iteración 0 es de 1000 € , y el coste de la iteración N es de 2000 €.

### 2. Identificación de requisitos
#### 2.1. Requisitos funcionales
##### 2.1.1. Para los estudiantes

|  ID  |                   Nombre                    | Descripción                                                                                 |
| :--: | :-----------------------------------------: | ------------------------------------------------------------------------------------------- |
| RF1  | Búsqueda general del catálogo bibliográfico | Permitir buscar libros, revistas, tesis o recursos digitales por título, autor o categoría. |
| RF2  |    Búsqueda por asignaturas matriculadas    | Mostrar material relevante de las asignaturas en las que el estudiante está inscrito.       |
| RF3  |      Reserva y renovación de préstamos      | Permitir reservar libros y renovar préstamos activos desde su cuenta.                       |
| RF4  |       Acceso a recursos electrónicos        | Acceder a bases de datos, e-books y materiales digitales con control de permisos.           |
| RF5  |     Consulta de historial de préstamos      | Mostrar la lista de préstamos actuales, vencidos y pasados.                                 |
| RF6  |    Solicitud de adquisición de material     | Enviar solicitudes de compra de libros o recursos específicos.                              |
| RF7  |         Notificaciones automáticas          | Recibir avisos de vencimiento y disponibilidad de reservas.                                 |
| RF8  |         Reserva de espacios físicos         | Solicitar uso de salas de estudio o equipos compartidos.                                    |
| RF9  |            Préstamo de hardware             | Permitir pedir prestado material informático (portátiles, tablets, etc.).                   |
| RF10 |         Acceso a grupos de estudio          | Participar en grupos por asignaturas o intereses.                                           |
| RF11 |         Acceso a clubes de lectura          | Unirse a clubs generales o temáticos.                                                       |
##### 2.1.2. Para los docentes e investigadores

|  ID  |                 Nombre                  | Descripción                                                           |
| :--: | :-------------------------------------: | --------------------------------------------------------------------- |
| RF12 |   Gestión de bibliografía recomendada   | Crear, editar y publicar listas de bibliografía para sus asignaturas. |
| RF13 | Gestión de bibliografía para proyectos  | Añadir y administrar referencias para investigaciones y proyectos.    |
| RF14 |      Gestión de grupos de estudio       | Crear o moderar grupos de estudio.                                    |
| RF15 |     Consulta de estadísticas de uso     | Consultar el uso de recursos por sus alumnos o investigadores.        |
| RF16 | Acceso ampliado a recursos restringidos | Acceder a material reservado para proyectos o investigación.          |
| RF17 |  Solicitud de estudios bibliométricos   | Pedir informes para acreditaciones o convocatorias (sexenios, ANECA). |
##### 2.1.3. Para el personal bibliotecario

|  ID  |               Nombre                | Descripción                                                         |
| :--: | :---------------------------------: | ------------------------------------------------------------------- |
| RF18 |         Gestión de usuarios         | Alta, baja y modificación de usuarios de tipo docente y estudiante. |
| RF19 | Gestión de recursos bibliográficos  | Alta, baja y modificación de libros y recursos.                     |
| RF20 | Gestión de préstamos y devoluciones | Registrar préstamos, devoluciones y penalizaciones.                 |
| RF21 | Control de reservas y renovaciones  | Revisar y aprobar solicitudes de reserva.                           |
| RF22 |  Inventario de materiales físicos   | Controlar el stock de libros, equipos y recursos.                   |
| RF23 |  Generación de informes operativos  | Crear reportes de uso de materiales físicos y digitales.            |
| RF24 |    Gestión de clubes de lectura     | Crear y moderar clubes de lectura                                   |
##### 2.1.4. Para administradores del sistema

|  ID  |                    Nombre                     | Descripción                                                                                            |
| :--: | :-------------------------------------------: | ------------------------------------------------------------------------------------------------------ |
| RF25 |       Configuración general del sistema       | Definir políticas de préstamo, horarios y parámetros.                                                  |
| RF26 |          Gestión de roles y permisos          | Asignar permisos a los distintos tipos de usuarios.                                                    |
| RF27 |           Auditoría de actividades            | Registrar logs de acciones y operaciones del sistema.                                                  |
| RF28 | Integración con otros sistemas universitarios | Conectar con el sistema académico y el inicio de sesión único (SSO).                                   |
| RF29 |     Generación de estadísiticas globales      | Crear reportes de uso a nivel institucional, rendimiento del sistema, datos históricos, métricas, etc… |
| RF30 |          Gestión de actualizaciones           | Aplicar nuevas versiones y parches del software.       
| RF30 |          Validar sesión           | Al acceder al sistema cualquier usuario no identificado debe iniciar sesión.                                                 |
#### 2.2. Requisitos no funcionales

|  ID  |               Nombre               | Descripción                                                                                                                     |
| :--: | :--------------------------------: | ------------------------------------------------------------------------------------------------------------------------------- |
| RNF1 | Compatibilidad e interoperabilidad | La aplicación debe integrarse fácilmente con otros servicios de la universidad (SSO, sistemas de gestión, etc.).                |
| RNF2 |            Arquitectura            | El sistema debe tener una arquitectura cliente-servidor.                                                                        |
| RNF3 |            Portabilidad            | Debe poder ejecutarse en distintos sistemas operativos (Windows, Linux, Mac, Android, iPhoneOS, iPadOS) y accederse por la web. |
| RNF4 |           Accesibilidad            | Se busca favorecer que cada persona pueda interactuar como desee con el sistema.                                                |
| RNF5 |           Mantenibilidad           | El sistema debe ser fácil de mantener, actualizar y mejorar en un futuro.                                                       |

### 3. Asignación de roles inicial
- Coordinador general: Adrián González
- Responsable de Documentación y Wiki: Asier Lizcano
- Responsable de Planificación y Costes: Jose Diaz
- Responsable de UML / Visual Paradigm: Miguel Cruz
- Responsable de GitHub / Configuración: Diego Oliver
- Responsable de Maven / Planificación: Raul Grey
## Dudas
En esta reunión no surgieron dudas entre los miembros.
## Próximas tareas
- Para los próximos días debemos ir comenzando a crear el PUD y planificar cada requisito, pero antes debemos crear un diagrama de casos de uso para ver visualmente qué requisitos dependen de otros y así poder asignar prioridad a cada uno. 
- Reunirnos el día 20/10 para llevar a cabo el punto anterior y solventar dudas que tengamos entre nosotros estos días al leer el enunciado.
## Errores cometidos hasta la fecha a solventar
No hay errores al ser la primera reunión y el inicio del proyecto.
## Fecha y hora
15 de octubre de 2025, de 10:00 a 11:30