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
- Asumimos una jornada laboral de 40 horas a la semana por miembro del equipo (8 al día). Para nuestros cálculos y planificación tendremos en cuenta que la oficina donde el equipo trabaja sólo puede abrir 8 horas al día, aunque se podrán realizar horas extras (pagándose a 24€ cada hora) si es con el fin de evitar que queden horas de esfuerzo sueltas antes de finalizar un caso de uso, lo que ralentizaría el proyecto por tener que hacer solo esas horas el día siguiente.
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
- Para el cálculo del esfuerzo en horas de cada fase de una iteración, se ha aproximado mediante porcentajes de tiempo de un caso de uso completo, basándonos en una media entre el porcentaje usado para los ejercicios y en un estudio por internet de las horas que emplean las empresas reales en cada fase, quedando estos porcentajes:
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

|  ID  |               Nombre               |                                                           Descripción                                                           |
| :--: | :--------------------------------: | :-----------------------------------------------------------------------------------------------------------------------------: |
| RNF1 | Compatibilidad e interoperabilidad |        La aplicación debe integrarse fácilmente con otros servicios de la universidad (SSO, sistemas de gestión, etc.).         |
| RNF2 |            Arquitectura            |                                    El sistema debe tener una arquitectura cliente-servidor.                                     |
| RNF3 |            Portabilidad            | Debe poder ejecutarse en distintos sistemas operativos (Windows, Linux, Mac, Android, iPhoneOS, iPadOS) y accederse por la web. |
| RNF4 |           Accesibilidad            |                        Se busca favorecer que cada persona pueda interactuar como desee con el sistema.                         |

### Requisitos no funcionales tras gestión de calidad

|  ID   |                                  Nombre                                  |                            Descripción                            |
| :---: | :----------------------------------------------------------------------: | :---------------------------------------------------------------: |
| RNF5  | Cifrado de contraseñas y datos sensibles en tránsito (HTTPS) y en reposo |       Define medidas concretas para proteger la información       |
| RNF6  |          Define medidas concretas para proteger la información           |          Garantiza la recuperación ante pérdida de datos          |
| RNF7  |              Logs de eventos y alertas ante fallos críticos              |        Permite detectar y gestionar errores en producción         |
| RNF8  |     Monitoreo en tiempo real del estado del servidor y base de datos     |        Controla el estado del sistema para prevenir caídas        |
| RNF9  |           Controla el estado del sistema para prevenir caídas            | Asegura que el sistema sea fácil de usar y evaluado objetivamente |
| RNF10 |                 Manual o guía integrada para el usuario                  |           Mejora la experiencia y reduce errores de uso           |
| RNF11 |           Accesibilidad (cumplimiento de normas WCAG básicas)            |       Garantiza acceso a usuarios con diversidad funcional        |
| RNF12 |         Adaptación responsive para distintos tamaños de pantalla         |          Mejora la experiencia en distintos dispositivos          |
| RNF13 |              Diseño modular que permita futuras extensiones              |    Facilita futuras mejoras sin alterar el núcleo del sistema     |


_Para más detalles y justificación de ellos, consultar más abajo en [Gestión de calidad](https://github.com/Adr1anGonz/ISO25-ISO2-BC7/wiki/Iteraci%C3%B3n-0#gesti%C3%B3n-de-calidad)_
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
- [Anexo - Planificación](https://pruebasaluuclm-my.sharepoint.com/:b:/g/personal/jose_diaz5_alu_uclm_es/IQAOmzUI3_aTT5-oiOo7f-J3AfJwOkQSkg5ubSUvZo9eocw?e=nN3LLC)
- [Anexo - Cálculo planificación y agenda]([Anexo - Cálculo planificación y agenda.xlsx](https://pruebasaluuclm-my.sharepoint.com/:x:/g/personal/jose_diaz5_alu_uclm_es/IQAeUPsFAc5VR5jV4LOtFa1TAeXtSW5a2dM6_gdWPntgheI?e=iqD3oq))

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

_Nota: Las totales no es igual a la suma de horas de requisitos, análisis, diseño, implementación y pruebas. Esto se debe a que horas totales está calculado mediante nuestra fórmula y las partes del PUD están calculadas mediante un porcentaje redondeado. A efectos prácticos para realizar el reparto de horas, asumimos que el cómputo real y total de horas es el de la suma de análisis, diseño, implementación y pruebas y las horas de dichas secciones son correctas y válidas._

# Equipo, reparto de horas y planificación de iteraciones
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
## Reparto de horas y planificación
Para el reparto de horas por iteración, lo hemos hecho con el fin de que todos los miembros tengan una carga de trabajo lo más parecida posible. Esta es la iteración 1, la cual tomaremos como ejemplo:

<img width="365" height="210" alt="it1" src="https://github.com/user-attachments/assets/e3c06f6c-329a-409e-b54e-2f2ca872a4d2" />



Cada tabla contiene en las filas de RRHH a cada individuo que puede trabajar en el PUD, las columnas representan la carga de horas de requisitos, análisis, diseño, implementación y pruebas respectivamente, el número que hay en la celda de intersección entre estos dos parámetros es el número de horas que cada individuo emplea durante la implementación de un requisito concreto.
Por otra parte, abajo existe un desglose con:
- **Total de horas:** es la suma de las horas que emplean todos los individuos en cada sección.
- **Total de coste:** es el coste de realizar dicha iteración, su valor se obtiene de multiplicar las horas por lo que cobran nuestros empleados.
- **Agenda:** que se divide en dos valores, el número de días y el total de horas para completar la iteración (teniendo en cuenta que paralelizamos el trabajo, siendo este valor la suma de la mayor inversión de horas de cada fase, es decir, la fase que más horas nos lleve). En cuanto al número de días, son los días que se tardaría en realizar esas horas teniendo en cuenta que hacemos 40 horas/semana a 8 al día y como no podemos empezar un RF el mismo día que se termina otro se redondea al alza el número resultante.
- **Sobrecoste:** indica el dinero que se gasta en pagar horas extra.

_Toda la planificación e iteraciones se encuentra en [Anexo - Cálculo planificación y agenda](https://pruebasaluuclm-my.sharepoint.com/:x:/g/personal/diego_oliver_alu_uclm_es/EbrhhFMelWZDuykqVAdL6skBcA-OZ0-MskchFM5zt7-e7w?e=kqSM8i)_
# Cálculo de costes del proyecto
Tras realizar la planificación, obtenemos el siguiente resultado en cuanto a costes:

<img width="213" height="136" alt="Captura de pantalla 2025-11-13 a las 11 59 52" src="https://github.com/user-attachments/assets/465fadeb-5ae3-4dcc-a017-78b684ab26f1" />




_Este cálculo de coste incluye también el coste de realizar todas las iteraciones, la Gestión de Calidad y las reuniones, además del dinero que se invierte en la fase de inicio y final._

_Para ver los costes en mayor detalle, consultar [Anexo - Cálculo planificación y agenda](https://pruebasaluuclm-my.sharepoint.com/:x:/g/personal/diego_oliver_alu_uclm_es/EbrhhFMelWZDuykqVAdL6skBcA-OZ0-MskchFM5zt7-e7w?e=kqSM8i)_
# Agenda del proyecto
Tras el reparto de horas y el cálculo de costes, así quedaría nuestra agenda para el desarrollo del proyecto:

<img width="679" height="441" alt="Agenda" src="https://github.com/user-attachments/assets/52abf891-ded0-4577-a92f-e202d4369b55" />




---
# Gestión de configuración
## Introducción
El objetivo del plan de la gestión de configuración es desarrollar una guía que nos permitirá poder identificar cada cambio que se va a hacer en el proyecto y conseguir la propiedad de trazabilidad que nos permite trazar el estado de cada actualización/cambio que se haga, desde el inicio hasta la incorporación definitiva. En resumen, nos va a permitir proteger la integridad del producto software que se va a desarrollar desde la identificación de requisitos hasta la retirada del software.

El alcance de este plan de gestión de configuración es el mismo que el del proyecto completo, el desarrollo de un software capaz de gestionar una biblioteca universitaria.

Este plan de CM nos ayudará a trabajar según la **ISO 12207** que indica como gestionar y controlar los elementos y configuraciones de un sistema durante la totalidad de su ciclo de vida. Y también nos alineará con el **estándar IEEE 829** lo que nos garantiza que la integridad de nuestro software estará protegida.

Algunos de los términos clave de este plan de CM son los siguientes:
- **Línea base:** colección de versiones de componentes que construyen un sistema.
- **Ramificación:** creación de una nueva línea base a partir de una versión ya existente.
- **Petición de cambio:** petición de un cliente para hacer un cambio en la línea base de la configuración.
- **Control de configuración:** elemento de CM, consistente en la evaluación, aprobación o desaprobación, y aplicación de los cambios en los elementos de configuración después de establecer formalmente su identificación.
- **Liberación**: conjunto de software publicado de una aplicación, que puede contener parcial o totalmente la aplicación.
## Criterios para la identificación de los elementos de configuración
Los elementos de configuración en este proyecto serán los componentes de software que se van a desarrollar. Estos componentes contendrán uno o varios casos de uso. En cada iteración sólo se podrá implementar un caso de uso, tal y como especificamos en nuestros supuestos.
## Limitaciones y suposiciones que afectan al plan
- Durante sábados, domingos y festivos el equipo no trabajará.
- El equipo está compuesto por 6 personas únicamente.
- La jornada laboral es de 8 horas al día (40 semanales).
- El resto de los supuestos tomados en el documento de planificación pueden afectar al plan.
## Responsabilidades y autoridades del plan
### Configuration Management Authority
Este rol lo ocupara el coordinador del proyecto Adrián González. Sus responsabilidades son:
- Asegurar la integridad de los elementos del CM.
- Asegurar el registro y documentación de los cambios realizados.
- Controlar las versiones de los elementos y las líneas base.
- Asegurar la implementación correcta de los cambios que ya han sido aprobados.
- Supervisar las actividades relacionadas con la gestión de configuración.
### Configuration Control Board (CCB)
Este grupo está formado por Diego Oliver y Asier Lizcano. Son responsables de:
- Evaluar cómo afectan los cambios propuestos al proyecto.
- Aceptar o rechazar los cambios propuestos a los elementos de configuración.    
- Evaluar y aceptar o rechazar todas las peticiones de cambios propuestos.
- Seguir el plan de CM y en el caso de necesitar realizar una modificación realizar una petición de cambio a la CCB.
- Garantizar la aplicación correcta de los cambios aprobados.
- No tienen ninguna autoridad en sí, pero pueden proponer cambios.
## Organización del proyecto
El equipo se organiza conforme a los roles y planificación descritos en el documento de planificación y la hoja de cálculo de este.

## Responsabilidades de CM
- **Identificar** que elementos estarán bajo el control del plan de CM.
- **Control de cambios:** Definir quien se encargará de aprobar o rechazar los cambios, y de que se implementen correctamente.
- **Control de versiones:** Garantizar que las versiones se desarrollen de manera correcta y preservando la integridad del proyecto.
- **Auditoria y verificación:** Realizar reuniones antes de realizar una liberación con el objetivo de verificar que se cumplen con los requisitos preestablecidos y que los elementos están controlados y documentados.

## Políticas aplicables, directivas y procedimientos
### Política de control de cambios
Todos los cambios propuestos deben documentarse a través de una **Petición de cambio**. Los cambios solo podrán implementarse si han sido aprobados previamente por la Configuration Management Authority o la CCB, dependiendo del impacto del cambio.
### Política de versionado
Para controlar el versionado y etiquetado se hará uso de Semantic Versioning. Formato: M.m.p
- M = Mayor: cambios incompatibles en la API.
- m = menor: cambios compatibles con versiones anteriores.
- p = parche: pequeños arreglos o correcciones compatibles con versiones anteriores.
### Proceso de almacenamiento de incrementos
Todos los cambios, incrementos y versiones se almacenan en un repositorio en GitHub.
### Diseño de ramas (Git Flow)
Usamos varias ramas para organizar el desarrollo del producto software:
- **Main**: Es la rama principal, donde se encuentran las versiones mayores del producto (la versión para la entrega final).
- **Release**: En esta rama almacenamos las versiones menores del producto.
- **Develop**: Existe una rama de este tipo por componente (11 en total), en las que se desarrolla de manera individual cada componente.
- **Testing**: De manera paralela a _develop_, se encuentran otras 11 ramas de este tipo para realizar el testing de cada componente antes de incluirlos en la rama _release_.
- **Hotfix**: Adicionalmente, se podrán encontrar estas ramas para solucionar errores encontrados una vez que el componente ha pasado a la rama _release_, para probar y corregir el error sin modificar la rama propiamente dicha.

![Imagen 1](https://github.com/user-attachments/assets/277fb727-2537-4162-8e20-618fba0b28ac)




### Normas y estándares
La gestión de configuración estará alineada con el estándar IEEE 828 y la norma ISO 12207.
## Actividades planificadas, agendas y recursos
### Agenda
La agenda es la misma que la contenida en la planificación del proyecto, las fechas de realización de cada componente coinciden con las fechas establecidas para los casos de uso con los que están asociados.
### Recursos
Para el control de versiones y asegurar la trazabilidad de los cambios se usará Git y GitHub. Para realizar un seguimiento de las solicitudes de cambio y su estado actual (aprobada, rechazada, implementada, en revisión) se empleará Microsoft Excel.
##  Construcción del sistema
Para llevar a cabo el desarrollo, hemos agrupado los casos de uso en componentes. Se ha decidido que cada componente estará formado por los casos de uso que compartan la misma prioridad.

|  Componente   |             Casos de uso              | Versión |                                                   Descripción                                                    |
| :-----------: | :-----------------------------------: | :-----: | :--------------------------------------------------------------------------------------------------------------: |
| Componente 1  |              CU29, CU31               |  0.1.0  |                                        Validar sesión e informes básicos.                                        |
| Componente 2  |        CU18, CU20, CU25, CU26         |  0.2.0  |                      Configuración del sistema y gestión de usuarios, préstamos y permisos.                      |
| Componente 3  |      CU6, CU16, CU19, CU21, CU28      |  0.3.0  |             Gestión de materiales y recursos, control de reservas e integración con otros sistemas.              |
| Componente 4  | CU1, CU3, CU9, CU13, CU22, CU23, CU30 |  0.4.0  |                  Búsqueda general, reservas, informes operativos y actualizaciones del sistema.                  |
| Componente 5  |      CU4, CU8, CU12, CU24, CU27       |  0.5.0  | Recursos electrónicos, gestión de bibliografía y clubes de lectura, auditoría de actividades y espacios físicos. |
| Componente 6  |            CU2, CU11, CU14            |  0.6.0  |               Acceso a clubes de lectura, búsqueda por asignaturas y gestión de grupos de estudio.               |
| Componente 7  |              CU10, CU17               |  0.7.0  |                        Acceso a grupos de estudio y solicitud de estudios bibliométricos.                        |
| Componente 8  |                  CU7                  |  0.8.0  |                                           Notificaciones automáticas.                                            |
| Componente 9  |                 CU15                  |  0.9.0  |                                         Consulta de estadísticas de uso.                                         |
| Componente 10 |                  CU5                  | 0.10.0  |                                       Consulta de historial de préstamos.                                        |
| Componente 11 |                Calidad                | 0.11.0  |                 Se implementan los requisitos de calidad seleccionados en la gestión de calidad.                 |


Como se ha definido anteriormente, para el versionado se usará Semantic Versioning (formato: M.m.p). Cada versión menor (m) implementa un caso de uso. Por ejemplo, la versión v0.1.0 equivale al desarrollo del conjunto de casos de uso formado por CU29 y CU31 que tienen prioridad 1 (componente 1), luego la versión v0.2.0 corresponde al conjunto de casos de uso de prioridad 2 (componente 2) y así sucesivamente hasta el último componente (el 11) que se nombrara como v0.11.0.

En caso de tener que realizar un cambio en un componente o corregir un error encontrado en el testing se realizará una nueva versión etiquetada de la siguiente forma: v.M.m.p+1. Por ejemplo, si el componente 2 tiene algún error, la nueva versión una vez arreglado este será v0.2.1.

Tras completar el desarrollo de todos los componentes, se realizará una reunión antes de realizar una liberación y si en esa reunión se aprueba la liberación la versión v0.11.0 se convertirá en la versión v1.0.0.

Los requisitos han sido aprobados por todos los integrantes del proyecto. El coordinador del proyecto (Adrián González) será el encargado de aprobar los componentes. Los responsables de cada componente los vemos reflejados en la siguiente tabla:

|    Componente     |   Responsable   |
| :---------------: | :-------------: |
| Componente 1 y 2  |  Asier Lizcano  |
| Componente 3 y 4  |  Diego Oliver   |
| Componente 5 y 6  |   Miguel Cruz   |
| Componente 7 y 8  |    Raúl Grey    |
| Componente 9 y 10 |    José Díaz    |
|   Componente 11   | Adrián González |
## Mantenimiento del Plan de CM
Para mantener el plan, se deben lanzar actualizaciones continuas con los casos de uso planificados y los posibles cambios que puedan sufrir estos. Este plan nos guiará durante el desarrollo para asegurar la correctitud de los cambios aplicados en el proyecto.

_Todo lo anterior está contenido en el documento [Anexo - Gestión de configuración.pdf](https://pruebasaluuclm-my.sharepoint.com/:b:/g/personal/jose_diaz5_alu_uclm_es/IQC6FUzm3RyNR5SJxZJIvDl5AfTRSA-SuHIx1E8vy8LGOyQ?e=Cg7xrU), como parte de la entrega 1 del trabajo teórico._

---
# Gestión de calidad
## Características seleccionadas
A continuación, explicaremos las 4 características que hemos considerado más adecuadas a nuestro proyecto. Estas son seguridad, fiabilidad, usabilidad y compatibilidad.
### Seguridad
Esta característica es fundamental en un sistema de gestión bibliotecaria universitaria, ya que maneja información sensible de los usuarios (datos personales, historiales de préstamos, solicitudes, recursos electrónicos, etc.). La seguridad garantiza que los datos estén protegidos y solo sean accesibles por las personas o roles autorizados (estudiantes, docentes, bibliotecarios o administradores). Para conseguirlo, se implementarán los siguientes principios:
- **Confidencialidad:** los datos solo podrán ser accedidos por usuarios autenticados y con permisos adecuados.
- **Integridad:** los datos no podrán ser modificados de forma indebida ni corrompidos durante las operaciones de préstamo o devolución.
- **Autenticidad:** el sistema validará la identidad de los usuarios mediante inicio de sesión único (SSO) de la UCLM.
- **Contabilidad:** todas las acciones quedarán registradas (auditorías, logs de acceso, historial de operaciones).

Esta característica de calidad es clave para cumplir normativas de protección de datos y mantener la confianza de los usuarios en el sistema universitario.
### Fiabilidad
La fiabilidad es esencial porque el sistema se usará constantemente por cientos de personas. No puede permitirse errores que provoquen pérdida de información o bloqueos en las reservas o préstamos. Para ello se trabajará en varios aspectos:
- **Madurez:** el sistema se someterá a pruebas exhaustivas antes del despliegue.
- **Disponibilidad:** el servicio debe estar siempre operativo; por ejemplo, ante el fallo de un servidor, otro debe seguir ofreciendo acceso.
- **Tolerancia a fallos:** si ocurre un error (por ejemplo, al acceder a la base de datos), el sistema deberá gestionarlo sin detener la ejecución.
- **Capacidad de recuperación:** se incluirán copias de seguridad automáticas y opciones de restauración de datos.

Una alta fiabilidad mejora la experiencia del usuario, refuerza la imagen de profesionalidad del sistema y reduce los costes de mantenimiento.
### Usabilidad
De poco serviría un sistema fiable y seguro si sus usuarios no saben usarlo. En este proyecto, hay distintos tipos de usuarios (estudiantes, docentes, bibliotecarios, administradores), por lo que la usabilidad es esencial para que todos puedan utilizar la aplicación con facilidad, sin necesidad de formación extensa. Se aplicarán los siguientes principios:
- **Aprendibilidad:** la interfaz debe ser intuitiva, con menús claros y accesos personalizados según el rol.
- **Operabilidad:** el usuario podrá realizar sus tareas (buscar, reservar, renovar, dar de alta registros) de forma rápida y eficaz.
- **Protección contra errores de usuario:** si un usuario comete un error (por ejemplo, intenta reservar un libro no disponible), el sistema le informará sin interrumpir la ejecución.
- **Estética de la interfaz y accesibilidad:** el diseño será visualmente agradable, con colores y elementos claros, y accesible para todo tipo de usuarios, incluyendo personas con limitaciones.

Una buena usabilidad reduce errores, mejora la satisfacción del usuario y facilita la adopción del sistema por toda la comunidad universitaria.
### Compatibilidad
El proyecto exige que el sistema se integre con otros servicios de la universidad (por ejemplo, el SSO, las bases de datos de alumnos y profesores, o sistemas académicos). Además, debe poder ejecutarse desde distintos entornos (web, móvil, escritorio).  Por tanto, esta característica se centrará en dos aspectos:
- **Interoperabilidad:** el sistema podrá intercambiar información con otros sistemas universitarios (p. ej., el sistema académico o de inventario).
- **Coexistencia:** el sistema podrá ejecutarse junto con otros servicios o aplicaciones sin conflictos, compartiendo el mismo entorno tecnológico.

La compatibilidad mejora la escalabilidad y facilita el mantenimiento, permitiendo que el sistema pueda crecer o integrarse con nuevas plataformas en el futuro.
## ¿Cómo afecta esto a la planificación del proyecto?
### Seguridad
#### Problemas, mejoras y soluciones
Implementar seguridad robusta afecta directamente al tiempo de desarrollo y pruebas. Añadir autenticación mediante el SSO institucional, cifrado de datos y trazabilidad de accesos requiere tiempo adicional en las iteraciones de análisis y diseño. Sin embargo, mejora la confianza del sistema, evita vulnerabilidades y garantiza el cumplimiento legal.  Además, este esfuerzo en implementar una buena seguridad puede ralentizar la usabilidad (p. ej., múltiples autenticaciones). Para equilibrarlo, se plantea usar un SSO centralizado y mantener sesiones persistentes según el rol, de forma que el usuario no tenga que autenticarse repetidamente. Además, la seguridad puede elevar costes, pero estos se compensan evitando incidencias legales o brechas de datos.
#### Impacto en la planificación
Se deberán destinar iteraciones específicas a la configuración de seguridad y validación. El equipo deberá incluir tareas de testing de penetración o simulación de ataques básicos para comprobar robustez.
#### Nuevos requisitos no funcionales
- Cifrado de contraseñas y datos sensibles en tránsito (HTTPS) y en reposo.
### Fiabilidad
#### Problemas, mejoras y soluciones
La fiabilidad exige una infraestructura estable y mecanismos de respaldo, lo cual incrementa los recursos necesarios (almacenamiento, servidores o servicios en la nube). Sin embargo, reduce las interrupciones y mejora la satisfacción de los usuarios, que confían en un servicio disponible y predecible. El coste y tiempo adicional podrían afectar a la entrega final. Para mitigar esto, se priorizarán los mecanismos más críticos de fiabilidad (por ejemplo, copias de seguridad y recuperación básica) y se documentará la ampliación futura en el plan de mantenimiento.
#### Impacto en la planificación
Se requerirá reservar una parte del calendario de desarrollo (en torno al 10–15% del tiempo total de la fase de implementación) para crear scripts de respaldo y validaciones automáticas. También habrá que planificar pruebas de estrés y recuperación dentro de las pruebas finales del sistema.
#### Nuevos requisitos no funcionales
- Copias de seguridad automáticas diarias de la base de datos.
- Logs de eventos y alertas ante fallos críticos.
- Monitoreo en tiempo real del estado del servidor y base de datos.
### Usabilidad
#### Problemas, mejoras y soluciones
Diseñar una interfaz personalizada para cada tipo de usuario puede aumentar el trabajo de diseño y las iteraciones de pruebas. No obstante, un sistema fácil de usar reduce errores y llamadas de soporte, y mejora la aceptación general del sistema. Además, puede chocar con la seguridad, ya que la personalización por roles exige filtrar funcionalidades visibles. Se resolverá mediante control dinámico de permisos: la interfaz mostrará u ocultará opciones según el perfil autenticado, evitando duplicar pantallas o código.
#### Impacto en la planificación
Durante la fase de diseño se deberán crear prototipos visuales (mockups) y validarlos antes de codificar. En la fase de pruebas se deberán incluir tests de interfaz y feedback de usuarios piloto. Esto puede extender la fase de elaboración, pero garantiza una mejor experiencia final.
#### Nuevos requisitos no funcionales
- Pruebas de usabilidad en distintas fases del PUD.
- Manual o guía integrada para el usuario.
- Accesibilidad (cumplimiento de normas WCAG básicas).
### Compatibilidad
#### Problemas, mejoras y soluciones
Garantizar la compatibilidad multiplataforma y la integración con sistemas externos incrementa la complejidad técnica. Hay que considerar versiones distintas de navegadores, dispositivos y sistemas operativos, así como diferencias entre entornos de producción y desarrollo. A cambio, se logra un sistema flexible y ampliable que puede usarse en la universidad a largo plazo. El principal conflicto es con la eficiencia del rendimiento, ya que la adaptación multiplataforma puede ralentizar la ejecución. Se resolverá utilizando frameworks de desarrollo multiplataforma como Spring Boot (backend) y Flutter o React (frontend), que garantizan coherencia y optimizan recursos. Además, se documentarán las dependencias externas en el plan de configuración para mantener controladas las versiones.
#### Impacto en la planificación
La compatibilidad afectará tanto al diseño de arquitectura (debe ser modular y desacoplado) como al testing (habrá que probar la aplicación en diferentes entornos). Esto requerirá definir entornos de prueba en Windows, Linux y Android, además de pruebas de integración con el SSO.
#### Nuevos requisitos no funcionales
- Adaptación responsive para distintos tamaños de pantalla (móvil, tablet, escritorio).
- Diseño modular que permita futuras extensiones.
## Relación con el Proceso Unificado de Desarrollo (PUD)
En cuanto a la planificación y desarrollo del proyecto según el Proceso Unificado de Desarrollo (PUD), los requisitos de calidad seleccionados (Seguridad, Fiabilidad, Usabilidad y Compatibilidad) se implementarán en las últimas iteraciones del desarrollo de nuestro producto software.

Suponemos que todos los requisitos de calidad tienen la misma prioridad, por lo que se desarrollarán en el orden en el que se presentan en este documento, siguiendo un enfoque incremental. De este modo:
- En las primeras iteraciones se abordarán los aspectos de Seguridad y Fiabilidad, que constituyen la base del sistema (protección de datos y estabilidad).
- Posteriormente, se trabajará en la Usabilidad, mejorando las interfaces y la interacción con los diferentes roles de usuario.
- Finalmente, se implementarán las medidas de Compatibilidad, asegurando la correcta integración con los sistemas de la UCLM y la ejecución en diferentes plataformas.

Esta estrategia permite mantener coherencia entre las fases de análisis, diseño, implementación y pruebas, y garantiza que la calidad se integre como un elemento transversal dentro del proceso de desarrollo, en lugar de tratarse como una tarea final.
### Estimación temporal de la gestión de calidad
Hemos decidido, en base a una estimación de proyectos reales, que el tiempo total necesario para la gestión de calidad será aproximadamente un 15% del tiempo total del proyecto.

Para implementarlo de forma estructurada, se realizarán cuatro iteraciones, en las que cada una representará el 25% del tiempo total dedicado a la calidad.  Cada iteración se corresponderá con una de las características principales:
1. Iteración 1 → Seguridad
2. Iteración 2 → Fiabilidad
3. Iteración 3 → Usabilidad
4. Iteración 4 → Compatibilidad

De esta forma, el trabajo de calidad estará distribuido uniformemente a lo largo del ciclo de vida del sistema, manteniendo el principio de mejora continua que caracteriza al PUD.
### Tablas de esfuerzo y distribución de horas
A continuación, se incluyen las tablas de calidad y la tabla de horas estimadas, donde se reflejan las métricas, pesos y tiempos asignados a cada una de las características de calidad seleccionadas.

<img width="1300" height="165" alt="Captura de pantalla 2025-11-13 a las 12 30 06" src="https://github.com/user-attachments/assets/2e27751c-1c0f-4464-9802-e8d376b31a6f" />




|    Aspecto     | Horas totales | Requisitos | Análisis | Diseño | Implementación | Pruebas |
| :------------: | :-----------: | :--------: | :------: | :----: | :------------: | :-----: |
|   Seguridad    |      133      |     7      |    20    |   33   |       47       |   27    |
|   Fiabilidad   |      133      |     7      |    20    |   33   |       47       |   27    |
|   Usabilidad   |      133      |     7      |    20    |   33   |       47       |   27    |
| Compatibilidad |      133      |     7      |    20    |   33   |       47       |   27    |

_Toda esta información acerca de la gestión de calidad puede ser consultada también en el  documento [Anexo - Gestión de calidad](https://pruebasaluuclm-my.sharepoint.com/:b:/g/personal/jose_diaz5_alu_uclm_es/IQBExnpRtYICTJwA8Oo6-7buATM1XnOTSIwnHmLju1BncRE?e=MAYOJQ)