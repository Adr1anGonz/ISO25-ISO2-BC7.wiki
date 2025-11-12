#### [Inicio](https://github.com/Adr1anGonz/ISO25-ISO2-BC7/wiki) / [Iteraciones](https://github.com/Adr1anGonz/ISO25-ISO2-BC7/wiki/Iteraciones) / [Iteración 0](https://github.com/Adr1anGonz/ISO25-ISO2-BC7/wiki/Iteraci%C3%B3n-0)
---
# Introducción
En esta iteración nuestro objetivo será establecer nuestra planificación del PUD, estimar la duración y coste del proyecto, y la agenda que seguiremos para el resto de iteraciones. 
Para llevar a cabo este objetivo:
- Hemos examinado el enunciado, identificando los todos los requisitos funcionales y no funcionales.
- Adicionalmente, hemos creado una serie de supuestos a fin de completar los datos del enunciado proporcionado.
- Estos requisitos han sido mapeados en un diagrama de casos de uso, asignándoles prioridad. 
- Hemos realizado la planificación del proyecto junto con la gestión de configuración y calidad, teniendo en cuenta los requisitos de mayor prioridad.
- Además hemos estimado los costes y la duración del proyecto, mediante una agenda.
# Supuestos para complementar el enunciado
A fin de completar el enunciado para tener todos los datos necesarios para realizar la planificación y la estimación de esfuerzo y costes, hemos decidido crear varios supuestos, tal y como hemos hecho en los ejercicios de clases de teoría. Los supuestos son:
- Un Requisito Funcional se mapeará en un Caso de Uso (1:1).
- Un Caso de Uso se realizará en una y sólo una iteración (1:1).
- El día que se termine un caso de uso no se podrá empezar otro distinto.
- La unidad de esfuerzo serán las horas. El esfuerzo que se supondrá para cada caso de uso será inversamente proporcional a la prioridad del requisito siguiendo la fórmula:  $$\frac{1}{\text{PRIORIDAD}} \times 90$$
- Asumimos que el coste por hora es equitativo para todos y al ser desarrolladores inexpertos será de 12€ a la hora.
- Asumimos una jornada laboral de 40 horas a la semana por miembro del equipo (8 al día). El equipo puede realizar horas extras (pagándose a 24€ cada hora) si es con el fin de evitar que queden horas de esfuerzo sueltas antes de finalizar un caso de uso, lo que ralentizaría el proyecto por tener que hacer solo esas horas el día siguiente.
- Para la planificación, no se trabajará los fines de semana (sábados y domingos) ni los días festivos. En caso de que el desarrollo se extienda, los empleados no trabajarán en periodo vacacional (del 20 de diciembre al 9 de enero ambos incluidos).
- Los días de reunión tampoco se podrá avanzar en el proyecto (con una excepción que mencionamos más adelante del párrafo). Las reuniones tendrán una duración variable según los temas a tratar y las dudas o desacuerdos del equipo, siendo el coste por reunión de 10€ por cada hora y participante. Este coste se duplica si el equipo tuviera que reunirse durante un fin de semana o festivo. Las reuniones que tengan lugar a partir del 14 de noviembre, serán complementarias a las iteraciones del proyecto, computándose como horas extra (24€ cada hora). Debido a que se desconoce cuantas reuniones se harán posteriores a ese día, supondremos, para realizar un presupuesto, que: 
	- Se harán 8 reuniones más.
	- Que en todas las reuniones participarán todos los miembros.
	- Que todas las reuniones serán de 2 horas.
	- Siendo el coste total de estas reuniones 1920€.
- Por simplicidad asumiremos que tendremos una Iteración 0 en la fase de inicio, varias iteraciones correspondientes a la realización de los diferentes casos de uso, y una última Iteración N, que se ejecutaría en la fase de transición y donde se realizarían tareas relacionadas con el cierre del proyecto, como la integración, las pruebas de integración, el despliegue, el manual de usuario, etcétera. Supondremos que el coste de la iteración 0 será de 1000 € , y el coste de la iteración N será de 2000 €.
- La prioridad de los requisitos funcionales se designará teniendo en cuenta el siguiente orden: 
	- 1º - Qué tanto se necesita el requisito para establecer la funcionalidad de otros requisitos (a más dependan de este se le dará mayor prioridad).
	- 2º - Importancia para el cliente: tendrán más importancia los requisitos para el funcionamiento básico de la aplicación (gestiones y controles) y posteriormente se le dará más importancia a elementos con interfaz ya que el cliente podrá ver mejor el progreso del sistema.
	- 3º - Dificultad, los requisitos más complejos como controles serán más difíciles que sistemas de interacción como recibir notificaciones o acceder a un buscador.
- Para el cálculo del esfuerzo en horas de cada fase de una iteración, se ha aproximado mediante porcentajes de tiempo de un caso de uso completo, basándonos en una media entre el porcentaje usado para los ejercicios y en un estudio por internet de las horas que emplean las empresas reales en cada fase, quedando estos porcentajes de acuerdo a los siguientes:
	 - Requisitos = 5% (a menos que sean más de 6 horas en cuyo caso se reparten las horas equitativamente entre el resto)
	- Análisis = 15%
	- Diseño = 25%
	- Implementación = 35%
	- Pruebas = 20%
- La fecha de inicio del proyecto es la fecha de la primera reunión realizada.
- En el PUD, las horas extras se repartirán de manera equitativa entre todos los miembros.
# Requisitos
## Requisitos funcionales
### Estudiantes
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
### Docentes e investigadores

|  ID  |                 Nombre                  | Descripción                                                           |
| :--: | :-------------------------------------: | --------------------------------------------------------------------- |
| RF12 |   Gestión de bibliografía recomendada   | Crear, editar y publicar listas de bibliografía para sus asignaturas. |
| RF13 | Gestión de bibliografía para proyectos  | Añadir y administrar referencias para investigaciones y proyectos.    |
| RF14 |      Gestión de grupos de estudio       | Crear o moderar grupos de estudio.                                    |
| RF15 |     Consulta de estadísticas de uso     | Consultar el uso de recursos por sus alumnos o investigadores.        |
| RF16 | Acceso ampliado a recursos restringidos | Acceder a material reservado para proyectos o investigación.          |
| RF17 |  Solicitud de estudios bibliométricos   | Pedir informes para acreditaciones o convocatorias (sexenios, ANECA). |
### Personal bibliotecario

|  ID  |               Nombre                | Descripción                                                         |
| :--: | :---------------------------------: | ------------------------------------------------------------------- |
| RF18 |         Gestión de usuarios         | Alta, baja y modificación de usuarios de tipo docente y estudiante. |
| RF19 | Gestión de recursos bibliográficos  | Alta, baja y modificación de libros y recursos.                     |
| RF20 | Gestión de préstamos y devoluciones | Registrar préstamos, devoluciones y penalizaciones.                 |
| RF21 | Control de reservas y renovaciones  | Revisar y aprobar solicitudes de reserva.                           |
| RF22 |  Inventario de materiales físicos   | Controlar el stock de libros, equipos y recursos.                   |
| RF23 |  Generación de informes operativos  | Crear reportes de uso de materiales físicos y digitales.            |
| RF24 |    Gestión de clubes de lectura     | Crear y moderar clubes de lectura                                   |
### Administradores del sistema

|  ID  |                    Nombre                     | Descripción                                                                                            |
| :--: | :-------------------------------------------: | ------------------------------------------------------------------------------------------------------ |
| RF25 |       Configuración general del sistema       | Definir políticas de préstamo, horarios y parámetros.                                                  |
| RF26 |          Gestión de roles y permisos          | Asignar permisos a los distintos tipos de usuarios.                                                    |
| RF27 |           Auditoría de actividades            | Registrar logs de acciones y operaciones del sistema.                                                  |
| RF28 | Integración con otros sistemas universitarios | Conectar con el sistema académico y el inicio de sesión único (SSO).                                   |
| RF29 |     Generación de estadísiticas globales      | Crear reportes de uso a nivel institucional, rendimiento del sistema, datos históricos, métricas, etc… |
| RF30 |          Gestión de actualizaciones           | Aplicar nuevas versiones y parches del software.                                                       |
### Usuario no identificado

|  ID  |     Nombre     |                                 Descripción                                  |
|:----:|:--------------:|:----------------------------------------------------------------------------:|
| RF31 | Validar sesión | Al acceder al sistema cualquier usuario no identificado debe iniciar sesión. |

## Requisitos no funcionales

|  ID  |               Nombre               | Descripción                                                                                                                     |
| :--: | :--------------------------------: | ------------------------------------------------------------------------------------------------------------------------------- |
| RNF1 | Compatibilidad e interoperabilidad | La aplicación debe integrarse fácilmente con otros servicios de la universidad (SSO, sistemas de gestión, etc.).                |
| RNF2 |            Arquitectura            | El sistema debe tener una arquitectura cliente-servidor.                                                                        |
| RNF3 |            Portabilidad            | Debe poder ejecutarse en distintos sistemas operativos (Windows, Linux, Mac, Android, iPhoneOS, iPadOS) y accederse por la web. |
| RNF4 |           Accesibilidad            | Se busca favorecer que cada persona pueda interactuar como desee con el sistema.                                                |
| RNF5 |           Mantenibilidad           | El sistema debe ser fácil de mantener, actualizar y mejorar en un futuro.                                                       |
# Diagrama de casos de uso

<img width="614" height="653" alt="Diagrama CDU v2" src="https://github.com/user-attachments/assets/f83b3c24-625b-47ef-9338-4c1991f259b2" />



---
# Mapeo de requisitos a casos de uso y prioridad
Tal y como hemos puesto en nuestros supuestos, cada requisitos será un caso de uso (1:1). Estos tendrán un nivel de prioridad del 1 al 10, siendo 1 la máxima y 10 la mínima asignado de acuerdo a 3 reglas:
- 1º - Qué tanto se necesita el requisito para establecer la funcionalidad de otros requisitos (a más dependencia de este se les dará mayor prioridad).
- 2º - Importancia para el cliente: tendrán más importancia los requisitos para el funcionamiento básico de la aplicación (gestiones y controles) y posteriormente se le dará más importancia a elementos con interfaz ya que el cliente podrá ver mejor el progreso del sistema.
- 3º - Dificultad, los requisitos más complejos como controles serán más difíciles que sistemas de interacción como recibir notificaciones o acceder a un buscador.

Para estimar el esfuerzo que cada uno de ellos supondrá y siguiendo una vez más nuestros supuestos, cada caso de uso tendrá una duración de horas según la siguiente fórmula especificada en nuestros supuestos:
$$\frac{1}{\text{PRIORIDAD}} \times 90$$
Además, las horas se repartirán de acuerdo con las siguientes proporciones:
- Requisitos = 5% (a menos que sean más de 6 horas en cuyo caso se reparten las horas equitativamente entre el resto)
- Análisis = 15%
- Diseño = 25%
- Implementación = 35%
- Pruebas = 20%

La justificación completa de la prioridad asignada a cada caso de uso, así como los cálculos, tablas y hojas de cálculo empleadas para la estimación del esfuerzo y la creación de la planificación se encuentran en estos documentos:
- [Anexo - Planificación](https://pruebasaluuclm-my.sharepoint.com/:w:/r/personal/jose_diaz5_alu_uclm_es/Documents/Justificaci%C3%B3n%20de%20la%20planificaci%C3%B3n.docx?d=w9350079b7781403bb4fafa0ed46a0fa5&csf=1&web=1&e=870d2h)
- [Anexo - Cálculo planificación y agenda](https://pruebasaluuclm-my.sharepoint.com/:x:/g/personal/diego_oliver_alu_uclm_es/EbrhhFMelWZDuykqVAdL6skBcA-OZ0-MskchFM5zt7-e7w?e=kqSM8i)

Con todo ello, nuestros requisitos han quedado con las siguientes prioridades y esfuerzos:

| ID Requisito | Caso de uso | Prioridad | Horas totales | Requisitos | Análisis | Diseño | Implementación | Pruebas |
|:------------:|:-----------:|:---------:|:-------------:|:----------:|:--------:|:------:|:--------------:|:-------:|
|     RF1      |     CU1     |     4     |     22,5      |     1      |    3     |   6    |       8        |    5    |
|     RF2      |     CU2     |     6     |      15       |     1      |    2     |   4    |       5        |    3    |
|     RF3      |     CU3     |     4     |     22,5      |     1      |    3     |   6    |       8        |    5    |
|     RF4      |     CU4     |     5     |      18       |     1      |    3     |   5    |       6        |    4    |
|     RF5      |     CU5     |    10     |       9       |     1      |    1     |   2    |       3        |    2    |
|     RF6      |     CU6     |     3     |      30       |     2      |    5     |   8    |       11       |    6    |
|     RF7      |     CU7     |     8     |     11,25     |     1      |    2     |   3    |       4        |    2    |
|     RF8      |     CU8     |     5     |      18       |     1      |    3     |   5    |       6        |    4    |
|     RF9      |     CU9     |     4     |     22,5      |     1      |    3     |   6    |       8        |    5    |
|     RF10     |    CU10     |     7     |     11,86     |     1      |    2     |   3    |       5        |    3    |
|     RF11     |    CU11     |     6     |      15       |     1      |    2     |   4    |       5        |    3    |
|     RF12     |    CU12     |     5     |      18       |     1      |    3     |   5    |       6        |    4    |
|     RF13     |    CU13     |     4     |     22,5      |     1      |    3     |   6    |       8        |    5    |
|     RF14     |    CU14     |     6     |      15       |     1      |    2     |   4    |       5        |    3    |
|     RF15     |    CU15     |     9     |      10       |     1      |    2     |   3    |       4        |    2    |
|     RF16     |    CU16     |     3     |      30       |     2      |    5     |   8    |       11       |    6    |
|     RF17     |    CU17     |     7     |     12,86     |     1      |    2     |   3    |       5        |    3    |
|     RF18     |    CU18     |     2     |      45       |     2      |    7     |   11   |       16       |    9    |
|     RF19     |    CU19     |     3     |      30       |     2      |    5     |   8    |       11       |    6    |
|     RF20     |    CU20     |     2     |      45       |     2      |    7     |   11   |       16       |    9    |
|     RF21     |    CU21     |     3     |      30       |     2      |    5     |   8    |       11       |    6    |
|     RF22     |    CU22     |     4     |     22,5      |     1      |    3     |   6    |       8        |    5    |
|     RF23     |    CU23     |     4     |     22,5      |     1      |    3     |   6    |       8        |    5    |
|     RF24     |    CU24     |     5     |      18       |     1      |    3     |   5    |       6        |    4    |
|     RF25     |    CU25     |     2     |      45       |     2      |    7     |   11   |       16       |    9    |
|     RF26     |    CU26     |     2     |      45       |     2      |    7     |   11   |       16       |    9    |
|     RF27     |    CU27     |     5     |      18       |     1      |    3     |   5    |       6        |    4    |
|     RF28     |    CU28     |     3     |      30       |     2      |    5     |   8    |       11       |    6    |
|     RF29     |    CU29     |     1     |      90       |     5      |    14    |   23   |       32       |   18    |
|     RF30     |    CU30     |     4     |     22,5      |     1      |    3     |   6    |       8        |    5    |
|     RF31     |    CU31     |     1     |      90       |     5      |    14    |   23   |       32       |   18    |

# Agenda del proyecto
## Composición del equipo
Nuestro equipo está formado por 6 integrantes, a los cuales se les ha asignado una especialidad:
- Especialistas en requisitos y análisis:
	- Asier Lizcano
	- José Díaz
- Especialistas en diseño:
	- Adrián González
	- Miguel Cruz
- Especialistas en implementación:
	- Diego Oliver
	- Raúl Grey
- Especialistas en pruebas:
	- Asier Lizcano
	- José Díaz
	- Adrián González
	- Miguel Cruz
# Gestión de configuración

# Gestión de calidad
