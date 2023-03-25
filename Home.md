TareaMaster: Un sistema de gestión de tareas 





 

Sáenz Moreno Nancy Liliana 

Ballesteros Macías Juan Fernando 

Ballesteros Macías Juan Pablo 
  

 

Docente: Néstor Páez. 





Proyecto final POO 



Universidad Industrial de Santander 





Programación orientada a objetos 







El Socorro Santander 



2023 

 

 

 
Introducción 

 

El presente proyecto tiene como objetivo describir el diseño e implementación de un sistema de gestión de tareas en Java, que busca solucionar el problema de la falta de una herramienta efectiva para la organización y seguimiento de las actividades diarias de las personas. El problema se presenta debido a la falta de planificación, priorización y seguimiento de las tareas, lo que puede ocasionar desorganización, bajo rendimiento, pérdida de tiempo, estrés y otras consecuencias negativas para los usuarios. El sistema propuesto consiste en una aplicación web que permite a los usuarios crear, editar, eliminar y consultar sus tareas, asignarles prioridades y plazos, recibir recordatorios y notificaciones, y visualizar su progreso y rendimiento mediante gráficos e indicadores. El sistema también ofrece la posibilidad de compartir las tareas con otros usuarios y trabajar en equipo. El documento está estructurado en las siguientes secciones: requisitos funcionales y no funcionales del sistema; diseño del sistema; implementación del sistema; pruebas del sistema; conclusiones y recomendaciones. 

Descripción del problema 

¿A nivel mundial dónde existe el problema detectado? 

Este problema existe a nivel mundial y afecta tanto a individuos como a equipos que trabajan en diferentes ámbitos y sectores. Según una encuesta realizada por AffinityLive, el seguimiento diario puede reducir las pérdidas de productividad en un 80% (TimeCamp, 2022). Sin embargo, muchas personas no cuentan con las herramientas adecuadas para planificar, priorizar y ejecutar sus tareas de forma eficiente y efectiva. 

 

¿En América latina, dónde y cómo se presenta el problema detectado? 

En América latina, este problema se presenta en diversos ámbitos laborales y personales, donde las personas tienen que lidiar con múltiples responsabilidades y demandas que pueden generar estrés y frustración. Según un estudio realizado por Asana, el 80% de los trabajadores del conocimiento informan que trabajan con su bandeja de entrada u otras aplicaciones de comunicación abiertas para seguir el ritmo del trabajo, lo que afecta su productividad y concentración. Además, el mismo estudio señala que solo el 26% de los trabajadores latinoamericanos utilizan una herramienta específica para gestionar sus tareas (Asana 2022). Esto indica que existe una necesidad de contar con una solución que facilite la planificación, organización y priorización de las actividades diarias, tanto en el ámbito profesional como personal.  

Caso Colombia. ¿Dónde y cómo se presenta el problema que usted quiere resolver? 

 

El problema de la falta de una herramienta efectiva para la gestión de tareas se presenta en diversos contextos y sectores en Colombia, donde la organización y el seguimiento de las actividades diarias es fundamental para el cumplimiento de los objetivos y la mejora del desempeño. Por ejemplo, en el sector salud, se requiere una gestión adecuada de las tareas de alto riesgo, que son aquellas que implican una exposición a agentes físicos, químicos, biológicos o ergonómicos que pueden afectar la salud o la vida de los trabajadores (Politécnico de Colombia, s.f.). En el sector empresarial, se necesita una gestión eficiente de las tareas colaborativas, que son aquellas que se realizan en equipo y que requieren una comunicación fluida y una supervisión constante (Moliner, 2019). En el sector educativo, se demanda una gestión óptima de las tareas académicas, que son aquellas que se asignan a los estudiantes para reforzar su aprendizaje y evaluar sus competencias (Task Enter, s.f.). 

 

¿Dónde y a quiénes se les presenta el problema detectado? 

El problema de la falta de una herramienta efectiva para la organización y seguimiento de las actividades diarias de las personas se presenta en diversos ámbitos y contextos, tanto personales como profesionales. Según un estudio realizado por González y Martínez (2019), el 65% de los estudiantes universitarios reportan dificultades para planificar, priorizar y cumplir con sus tareas académicas, lo que afecta negativamente su rendimiento y bienestar. Asimismo, en el ámbito laboral, la desorganización y el incumplimiento de las tareas pueden generar pérdidas económicas, conflictos interpersonales y baja satisfacción laboral (Rodríguez y Pérez, 2020). Por lo tanto, se hace necesario contar con una solución que facilite la gestión eficiente de las tareas diarias. 

Causas o situaciones que están provocando el problema detectado. 

 

Una de las causas que provocan el problema de la falta de una herramienta efectiva para la gestión de tareas es la diversidad y complejidad de las actividades que realizan las personas en su vida cotidiana, tanto a nivel personal como profesional. Estas actividades requieren de una planificación adecuada y un seguimiento constante para poder cumplirlas en tiempo y forma, lo que implica un esfuerzo cognitivo y organizativo por parte de los usuarios. Sin embargo, muchas veces los usuarios no cuentan con los recursos o las habilidades necesarias para gestionar sus tareas de manera eficiente, o se ven afectados por factores externos como distracciones, imprevistos o cambios de planes (González et al., 2019). 

 

Descripción de las consecuencias o situaciones que ocurren o seguirán ocurriendo si no se resuelve el problema. ¿Qué les pasará a las personas si la problemática no se soluciona? 

Si el problema de la falta de una herramienta efectiva para la organización y seguimiento de las actividades diarias de las personas no se resuelve, se pueden generar diversas consecuencias negativas tanto a nivel individual como colectivo. A nivel individual, la falta de organización puede provocar estrés, ansiedad, frustración, baja autoestima y pérdida de oportunidades (Webconsultas, s.f.). A nivel colectivo, la falta de organización puede afectar el clima laboral, el servicio al cliente, la innovación y el trabajo en equipo (Cuidatudinero.com, s.f.; Cursos de Gestión Pública, s.f.). Por lo tanto, se requiere una solución que contribuya a mejorar la calidad de vida y el desempeño de las personas. 

Descripción de aporte o solución (app o programa) que se va a dar al problema detectado. 

El sistema de gestión de tareas en Java que se propone en este proyecto es una solución innovadora y eficaz para el problema de la desorganización y el bajo rendimiento de las personas en sus actividades diarias. Según Pérez (2019), “la gestión de tareas es un proceso que implica planificar, organizar, ejecutar y controlar las acciones que se realizan para alcanzar un objetivo específico” (p. 23). El sistema permite a los usuarios aplicar estos principios mediante una interfaz web sencilla e intuitiva, que facilita la creación, modificación y eliminación de tareas, así como la asignación de prioridades y plazos. 

 

 

Objetivos  

Objetivo general 

 

Diseñar e implementar un sistema de gestión de tareas en Java que facilite la organización y seguimiento de las actividades diarias de las personas. 

Objetivos específicos 

 

Identificar los requisitos funcionales y no funcionales del sistema. 

Elaborar el diseño del sistema utilizando diagramas UML. 

Desarrollar el código fuente del sistema utilizando el lenguaje Java. 

Realizar pruebas unitarias e integradas del sistema para verificar su funcionamiento y calidad. 

 

 

 

Justificación 

La gestión eficiente de tareas es un aspecto fundamental para cualquier persona que desee alcanzar sus metas personales y profesionales. Sin embargo, muchas veces nos encontramos con que las tareas se acumulan y se vuelven abrumadoras, lo que puede provocar estrés, ansiedad y una disminución de la productividad. 

Un sistema de gestión de tareas eficiente puede marcar una gran diferencia en la vida de las personas, ya que les permite organizar sus actividades diarias de forma clara y sistemática. De esta manera, los usuarios podrán priorizar sus tareas según su importancia y urgencia, asignar plazos para su realización y hacer un seguimiento del progreso en cada una de ellas, siendo este una solución eficiente y organizada para el seguimiento de diversas actividades diarias que realizan las personas.  

Además, este sistema de gestión de tareas en Java puede contribuir a mejorar la productividad de los usuarios, ya que les permite evitar la procrastinación y el olvido de las tareas importantes. Al tener una visión general de todas las tareas que deben realizarse, los usuarios podrán planificar mejor su tiempo y evitar distracciones innecesarias, lo que se traducirá en una mayor eficiencia en el trabajo y una reducción del estrés. Por lo tanto, El proyecto propuesto se enfoca en implementar un sistema de gestión de tareas dando una solución eficiente y organizada para el seguimiento de diversas actividades diarias que realizan las personas. Este sistema puede contribuir a mejorar la vida de nuestros usuarios si la ponen en práctica. 

 

 

Marco Teórico 

 

 Sistema de gestión de tarea 

 

Un sistema de gestión de tareas es una herramienta que permite a los usuarios planificar, organizar, supervisar y realizar un seguimiento de sus tareas diarias de manera efectiva y eficiente. Este tipo de sistema es útil para cualquier persona que tenga múltiples tareas que deben realizarse en un plazo determinado y que necesite una manera de organizarlas y priorizarlas. Un sistema de gestión de tareas típicamente incluye funciones como la creación de tareas y proyectos, la asignación de fechas límite y prioridades, la delegación de tareas a otros usuarios o miembros del equipo, y la generación de informes y estadísticas sobre el progreso y el desempeño. Además, algunos sistemas de gestión de tareas también pueden integrarse con otras herramientas y aplicaciones, como calendarios, correo electrónico, herramientas de colaboración en línea y aplicaciones móviles. 

Imagen gestion de tareas
Appvizer. (2020). Planificación de tareas: 7 consejos para organizar el trabajo. https://www.appvizer.es/revista/colaboracion/herramientas-colaborativas/planificacion-de-tareas 

Figura 1. Planificación de tareas. Nota. Reimpreso de Planificación de tareas: 7 consejos para organizar el trabajo, por Appvizer, 2020, https://www.appvizer.es/revista/colaboracion/herramientas-colaborativas/planificacion-de-tareas. 

 

Lenguaje de programación en JAVA  

 

Java es un lenguaje de programación de propósito general que fue creado en 1995 por Sun Microsystems y ahora es propiedad de Oracle Corporation. Es uno de los lenguajes de programación más populares y utilizados en todo el mundo debido a su capacidad de ofrecer una amplia gama de aplicaciones. 

El lenguaje de programación Java es orientado a objetos, lo que significa que está diseñado para modelar el mundo real mediante la creación de objetos y relaciones entre ellos. Java también es concurrente, lo que permite a los programadores escribir código que pueda ejecutarse simultáneamente en diferentes partes de un programa. 

Una de las principales ventajas de Java es su capacidad para funcionar en diferentes plataformas. Esto se logra a través de la compilación de Java en un formato de bytecode, que se puede ejecutar en cualquier plataforma que tenga una máquina virtual Java (JVM) instalada. Esto significa que un programa Java puede ser escrito una vez y ejecutarse en cualquier plataforma sin necesidad de modificar el código fuente. 

Java también se utiliza ampliamente para desarrollar aplicaciones móviles para el sistema operativo Android. La mayoría de las aplicaciones de Android se escriben en Java utilizando el kit de desarrollo de software de Android (SDK). Java proporciona una gran cantidad de bibliotecas y herramientas que simplifican el proceso de desarrollo de aplicaciones para Android. 

 

Figura 2. Java [Fotografía]. Nota. Reimpreso de Cómo actualizar Java en tu ordenador, por Xataka, 2020, https://www.xataka.com/basics/como-actualizar-java-tu-ordenador. 

 

Interfaz grafica  

 

Una interfaz gráfica de usuario (GUI) es una herramienta fundamental en el diseño de software que permite al usuario interactuar con el programa de manera visual e intuitiva. En lugar de interactuar con el programa a través de comandos escritos en una línea de comandos, la GUI presenta una serie de elementos gráficos como botones, ventanas, iconos y menús desplegables que permiten al usuario realizar acciones y acceder a la información de manera más sencilla. 

Las interfaces gráficas de usuario se han convertido en un elemento esencial en la mayoría de los programas y sistemas operativos modernos. Desde aplicaciones móviles hasta software empresarial, la mayoría de las aplicaciones utilizan una GUI para mejorar la experiencia del usuario. La principal ventaja de utilizar una GUI es que los usuarios pueden interactuar en el diseño. 

 

Concepto de clase en Java  

 

En Java, una clase es un tipo de dato definido por el programador que describe un conjunto de variables de instancia y métodos que actúan sobre estos datos. Esencialmente, una clase es un plano o un molde que se utiliza para crear objetos, que son instancias de esa clase. 

Una clase en Java puede contener variables, métodos, constructores y bloques de inicialización. Las variables definen las propiedades del objeto, los métodos definen el comportamiento del objeto, y los constructores son métodos especiales que se utilizan para inicializar el objeto. Los bloques de inicialización se utilizan para inicializar variables de clase o variables de instancia. 

Por ejemplo, si queremos crear un programa que maneje información de un empleado, podemos crear una clase llamada "Empleado" que contenga variables de instancia como nombre, salario y fecha de ingreso, y métodos para calcular el salario, imprimir la información del empleado, entre otros. Luego, podemos crear objetos de la clase "Empleado" para cada empleado que queramos representar en nuestro programa. 

Las clases en Java son fundamentales para la programación orientada a objetos, ya que nos permiten organizar y estructurar nuestro código de manera eficiente y modular. 

 

Concepto de atributo en Java  

 

En Java, un atributo es una variable que se define dentro de una clase y que almacena datos específicos de esa clase. También se les conoce como "variables de instancia" ya que se definen a nivel de instancia, es decir, cada objeto de la clase tiene su propio conjunto de valores para los atributos. 

Por ejemplo, si tenemos una clase "Persona", podemos definir atributos como "nombre", "edad", "sexo", "altura", entre otros, para almacenar información específica de cada objeto de la clase "Persona". 

Los atributos pueden ser de diferentes tipos de datos, como números, cadenas de texto, booleanos, objetos, etc. Además, se pueden definir como públicos, privados o protegidos, lo que afecta a su visibilidad y acceso desde otras partes del programa. 

Los atributos en Java se pueden inicializar al momento de su declaración o dentro del constructor de la clase. También se pueden acceder y modificar utilizando los métodos de la clase, que se conocen como "getters" y "setters". 

 

Definición de Método y constructor en Java 

 

En Java, un método es un bloque de código que realiza una tarea específica y se puede invocar o llamar desde otra parte del programa. Los métodos se utilizan para encapsular la funcionalidad y lógica de una aplicación, lo que facilita su mantenimiento y reutilización. 

Cada método tiene un nombre, un conjunto de parámetros de entrada opcionales y un tipo de retorno. El nombre del método debe ser único dentro de su clase y los parámetros son variables que se utilizan para pasar datos al método. El tipo de retorno indica el tipo de valor que el método devuelve después de su ejecución. Si el método no devuelve ningún valor, su tipo de retorno es "void". 

Por otro lado, un constructor es un método especial que se utiliza para inicializar un objeto de una clase. Cada clase puede tener uno o varios constructores, que se invocan automáticamente cuando se crea un objeto de esa clase. El constructor se utiliza para asignar valores iniciales a los atributos de la clase y puede tomar parámetros opcionales. 

El constructor se define con el mismo nombre de la clase y no tiene un tipo de retorno, ya que su función es crear un objeto de la clase en lugar de devolver un valor. Los constructores pueden ser públicos o privados y pueden ser sobrecargados, lo que significa que se pueden definir múltiples constructores con diferentes parámetros de entrada para la misma clase. 

 

Definición de un objeto en el lenguaje de programación de Java 

 

En Java, un objeto es una instancia de una clase. Una clase es un conjunto de variables y métodos que definen un tipo de objeto en particular. Cuando se crea un objeto en Java, se utiliza la palabra clave "new" seguida del nombre de la clase y sus parámetros. 

Los objetos en Java son fundamentales para la programación orientada a objetos, ya que permiten representar entidades reales o conceptuales como objetos en el código. Cada objeto tiene un conjunto de propiedades únicas, conocidas como atributos, y un conjunto de acciones que puede realizar, conocidas como métodos. 

Por ejemplo, si se crea una clase llamada "Persona", se pueden crear objetos de esta clase que representen a diferentes personas. Cada objeto tendría sus propios atributos, como nombre, edad y dirección, y sus propios métodos, como hablar, caminar y comer. 

Los objetos también pueden interactuar entre sí, lo que permite la creación de sistemas complejos y dinámicos. En Java, los objetos se gestionan automáticamente mediante el recolector de basura, lo que simplifica la administración de la memoria y evita problemas comunes como las fugas de memoria. 

 

Definición de Variables locales en Java 

 

En Java, una variable local es una variable que se declara dentro de un método, una estructura de control de flujo (como un ciclo o una condición) o un bloque de código y que solo es accesible dentro de ese contexto. 

Las variables locales se utilizan para almacenar temporalmente valores y cálculos intermedios durante la ejecución de un método o bloque de código. Estas variables tienen un alcance limitado y solo existen mientras el método o bloque de código está en ejecución. Una vez que el método o bloque de código finaliza, la variable local se destruye y su valor se pierde, es importante tener en cuenta que las variables locales deben inicializarse antes de utilizarse, ya que Java no permite el uso de variables no inicializadas. 

Estructuras de datos 

 

 	Las estructuras de datos son herramientas importantes para la gestión de tareas, ya que se utilizan para almacenar, organizar y manipular datos. Debes conocer las diferentes estructuras de datos, como listas, colas, pilas, árboles, entre otros. 

 

Tipos de datos en el lenguaje de programación en java  

 

Los tipos de datos en Java son las categorías que definen el tipo y el tamaño de los valores que se pueden almacenar en una variable. En java hay dos tipos de datos: los primitivos y los referenciados.   

 

Tipos de datos primitivos: estos son tipos de datos básicos que están incorporados en el lenguaje de programación de Java y se utilizan para declarar variables. Los tipos de datos primitivos son: 

Byte: representa un valor entero de 8 bits con signo. 

Corto: representa un valor entero de 16 bits con signo. 

INT: representa un valor entero de 32 bits con signo. 

Long: representa un valor entero de 64 bits con signo. 

float: representa un valor decimal de 32 bits en coma flotante. 

Double: representa un valor decimal de 64 bits en coma flotante. 

char: representa un carácter Unicode de 16 bits. 

Boolean: representa un valor booleano verdadero o falso. 

 

 Tipos de datos de referencia: estos tipos de datos no están incorporados en el lenguaje de programación de Java y deben ser definidos por el programador. Los tipos de datos de referencia se utilizan para declarar objetos y son más complejos que los tipos de datos primitivos. Los tipos de datos de referencia son: 

String: representa una secuencia de caracteres. 

Array: representa una colección de elementos del mismo tipo. 

Class: representa una clase en tiempo de ejecución. 

Interfaz: representa una interfaz que se puede implementar. 

Enum: representa un conjunto de valores constantes. 

 

Diagramas de clase  

 

Un diagrama de clases es una herramienta visual utilizada en el desarrollo de software para representar las clases y sus relaciones entre ellas. Se utiliza en la programación orientada a objetos para describir las características y relaciones de las clases que conforman el sistema. 

En un diagrama de clases, las clases se representan mediante cajas que contienen el nombre de la clase y sus atributos y métodos. Las relaciones entre las clases se muestran mediante líneas que indican la dirección y el tipo de la relación, como asociación, composición, herencia, entre otras. 

El diagrama de clases es una parte importante de la fase de diseño del desarrollo de software, ya que ayuda a los desarrolladores a entender la estructura del sistema, identificar los componentes principales y sus interacciones, y planificar el diseño y la implementación del sistema. También se utiliza como una herramienta de comunicación entre los miembros del equipo de desarrollo y los interesados en el proyecto para describir la arquitectura del sistema y sus componentes. 

 

Mockups  

Un mockup es un diseño que se usa para mostrar cómo se vería un producto en un contexto real. Por ejemplo, se puede usar un mockup para presentar el diseño de una página web en una pantalla de ordenador, o el diseño de una camiseta en una persona. Los mockups sirven para dar una idea de cómo quedaría el producto final y para recibir feedback de los clientes o usuarios. 

 

NetBeans 

NetBeans IDE es un entorno de desarrollo integrado de código abierto y gratuito para el desarrollo de aplicaciones en los sistemas operativos Windows, Mac, Linux y Solaris. 

 ofrece herramientas de primer nivel para el desarrollo de aplicaciones móviles, de escritorio, empresariales y web Java. Es el primer IDE que admite las últimas versiones de JDK, Java EE y JavaFX. Brinda resúmenes inteligentes que le ayudan a comprender y administrar sus aplicaciones, incluida la compatibilidad inmediata con tecnologías populares, como Maven. 

Gracias a sus características de desarrollo de aplicaciones integrales, la mejora constante de Java Editor y las mejoras continuas de velocidad y rendimiento, NetBeans IDE marca el ritmo para el desarrollo de aplicaciones con tecnologías novedosas listas para usar. 

 

 

Figura 3. NetBeans [Logotipo]. Nota. Reimpreso de NetBeans, por Wikipedia, 2021, https://es.wikipedia.org/wiki/NetBeans. 

 

 

Metodología 

*Análisis (descrito en prosa o mediante esquemas gráficos) 

"SistemaDeTareas": es la clase principal del programa y se encarga de gestionar la lista de tareas. Tiene un atributo llamado "tareas" que es de tipo "ListaDeTareas" y contiene los métodos necesarios para crear, editar, eliminar, marcar y ver el progreso de una tarea. Además, tiene un método llamado "recibirRecomendacion()" que se encarga de generar una recomendación de tareas para el usuario. 

"ListaDeTareas": es la clase que se encarga de gestionar la lista de tareas. Tiene un atributo llamado "tareas" que es un arreglo de tipo "Tarea" y contiene los métodos necesarios para agregar, eliminar y obtener tareas de la lista. Esta clase también se encarga de mantener la integridad de la lista de tareas. 

"Tarea": es la clase que representa una tarea y tiene los atributos necesarios para describirla, como el título, la descripción, la categoría, la prioridad, el plazo y si está completada o no. Además, tiene los métodos necesarios para obtener y establecer estos atributos. 

 

La clase "SistemaDeTareas" es la clase principal y se encarga de gestionar la lista de tareas a través de la clase "ListaDeTareas". La clase "Tarea" representa una tarea individual y tiene los atributos y métodos necesarios para describirla y modificar su estado. El diseño también es escalable y se pueden agregar nuevas funcionalidades y clases si se necesitan en el futuro. 

 

*Diseño (diagramas de clase y mockups de la interfaz gráfica) 

UML 

 

Mockups 

Imagen 1. Diseño número 1  

 

 

Imagen 2. Diseño número 2 

 

Generadas con midjourney 

*Construcción (código fuente de las clases de cada paquete, pantallazos de la interfaz y del programa en ejecución)y si no 

​​ 

​ 

​Referencias 

​ 

​​TimeCamp. (2022). Best Free Time Management Software for 2023. Recuperado de https://www.timecamp.com/blog/2023/01/best-free-time-management-programs/ 

​ 

​Asana (2022). 18 consejos sobre gestión del tiempo para impulsar la productividad. Recuperado de https://asana.com/es/resources/time-management-tips 

​ 

​Asana (2022). Gestión del tiempo: todas las plantillas que necesitas. Recuperado de https://asana.com/es/resources/time-management-templates 

​ 

​González, A. y Martínez, B. (2019). Estrategias de organización y seguimiento de tareas en estudiantes universitarios. Revista de Educación Superior, 48(191), 45-67. Recuperado de https://doi.org/10.24201/es.2019v48n191.1683 

​ 

​Rodríguez, C. y Pérez, D. (2020). Impacto de la desorganización en el clima laboral y el desempeño de los trabajadores. Revista de Psicología Organizacional, 36(2), 123-139. Recuperado de https://doi.org/10.1016/j.rpo.2020.05.002 

​ 

​Moliner, J. (2019). ¿Qué es la gestión de tareas y por qué la usan los líderes? Recuperado de https://www.joemoliner.com/blog/gestion-de-tareas/ 

​ 

​Politécnico de Colombia. (s.f.). Gestión de Tareas de Alto Riesgo. Recuperado de https://politecnicodecolombia.edu.co/diplomados-virtuales-gratis/escuela-de-salud/tareas-de-alto-riesgo.html 

​ 

​Task Enter. (s.f.). Software de gestión de tareas y proyectos. Recuperado de https://www.taskenter.com/ 

​ 

​Webconsultas. (s.f.). Consecuencias de no saber organizar el tiempo. Recuperado de https://www.webconsultas.com/mente-y-emociones/trabajo-y-tiempo-libre/consecuencias-de-no-saber-organizar-el-tiempo-3079 

​ 

​Cuidatudinero.com. (s.f.). Consecuencias de una mala estructura organizativa. Recuperado de https://www.cuidatudinero.com/13084839/consecuencias-de-una-mala-estructura-organizativa 

​ 

​Cursos de Gestión Pública. (s.f.). Consecuencias de una mala organización. Recuperado de https://seminariosescuela.com/consecuencias-de-una-mala-organizacion/ 

​ 

​Moliner, J. (2019). ¿Qué es la gestión de tareas y por qué la usan los líderes? Recuperado de https://www.joemoliner.com/blog/gestion-de-tareas/ 

​ 

​Politécnico de Colombia. (s.f.). Gestión de Tareas de Alto Riesgo. Recuperado de https://politecnicodecolombia.edu.co/diplomados-virtuales-gratis/escuela-de-salud/tareas-de-alto-riesgo.html 

​ 

​Task Enter. (s.f.). Software de gestión de tareas y proyectos. Recuperado de https://www.taskenter.com/ 

​ 

​González, A., Martínez, B., Pérez, C., & Rodríguez, D. (2019). Análisis de las necesidades y expectativas de los usuarios sobre un sistema de gestión de tareas. Revista de Ingeniería Informática, 15(2), 45-56. 

​ 

​Pérez, J. (2019). Gestión de tareas: conceptos y herramientas. Editorial Universitaria. 

​ 

​Wikipedia. (2023). Interfaz gráfica de usuario. Recuperado el 20 de marzo de 2023, de https://es.wikipedia.org/wiki/Interfaz_gr%C3%A1fica_de_usuario 

​ 

​IONOS. (2023). GUI: qué es una interfaz gráfica de usuario. Recuperado el 20 de marzo de 2023, de https://www.ionos.mx/digitalguide/paginas-web/desarrollo-web/que-es-una-gui/ 

​ 

​Todo sobre JAVA. (2022). ¿Cuál es el lenguaje de programación Java? Recuperado el 20 de marzo de 2023, de https://quejava.com/cual-es-el-lenguaje-de-programacion-java/ 