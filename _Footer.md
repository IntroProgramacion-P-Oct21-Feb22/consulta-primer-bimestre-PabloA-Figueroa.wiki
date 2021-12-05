# Lenguaje de Programación Python
## Concepto
Python es un lenguaje de Programación interpretado, de tipado dinámico, cuya filosofía destaca en una sintaxis que favorezca a un código legible. Además Python es un lenguaje de programación multiparadigma y multiplataforma, dicho de manera sencilla, Python es:
***

**Interpretado:** Porque se ejecuta sin necesidad de ser procesado por el compilador y se detectan los errores en tiempo de ejecución.


**De tipado dinámico:** Porque las variables se comprueban en tiempo de ejecución.


**Multiplataforma:** Porque está disponible para plataformas Windows, Linux o MAC.

**Multiparadigma:** Porque soporta programación funcional, programación imperativa y programación orientada a objetos.
***


Cuando se programa en Python, es necesario tener un editor de texto o un entorno de desarrollo integrado (IDE), donde se escribirá el código que se ejecutará más adelante para ver la funcionalidad del programa.

Algunos ejemplos de editores son:

* Sublime Text
* PyCharm
* PyDev


Una característica importante de Python es la resolución dinámica de nombres; es decir, lo que enlaza un método y un nombre de variable durante la ejecución del programa (también llamado enlace dinámico de métodos).

Otro objetivo del diseño del lenguaje es la facilidad de extensión. Se pueden escribir nuevos módulos fácilmente en C o C++. Python puede incluirse en aplicaciones que necesitan una interfaz programable.

Aunque la programación en Python podría considerarse en algunas situaciones hostil a la programación funcional tradicional del Lisp, existen bastantes analogías entre Python y los lenguajes minimalistas de la familia Lisp como puede ser Scheme.

## Sintaxis

Python está destinado a ser un lenguaje de fácil lectura. Su formato es visualmente ordenado y, a menudo, usa palabras clave en inglés donde otros idiomas usan puntuación. A diferencia de muchos otros lenguajes, no utiliza corchetes para delimitar bloques y se permiten puntos y coma después de las declaraciones, pero rara vez, si es que alguna vez, se utilizan. Tiene menos excepciones sintácticas y casos especiales que C o Pascal.

Diseñado para ser leído con facilidad, una de sus características es el uso de palabras donde otros lenguajes utilizarían símbolos. Por ejemplo, los operadores lógicos !, || y && en Python se escriben not, or y and, respectivamente. Curiosamente el lenguaje Pascal es junto con COBOL uno de los lenguajes con muy clara sintaxis y ambos son de la década del 70. La idea del código claro y legible no es algo nuevo. 

El contenido de los bloques de código (bucles, funciones, clases, etc.) es delimitado mediante espacios o tabuladores, conocidos como indentación, antes de cada línea de órdenes pertenecientes al bloque.27​ Python se diferencia así de otros lenguajes de programación que mantienen como costumbre declarar los bloques mediante un conjunto de caracteres, normalmente entre llaves {}.28​29​ Se pueden utilizar tanto espacios como tabuladores para sangrar el código, pero se recomienda no mezclarlos.

**Ejemplo:**

def factorial(x):

    assert x >= 0 and x % 1 == 0, "x debe ser un entero mayor o igual a 0."
    if x == 0:
        return 1
    else:
        return x * factorial(x - 1)


## Ventajas
Las ventajas de usar Python son:

* **Realmente fácil de aprender:** Python simplifica mucho la programación, y es que es fácil y sencillo de aprender. Si comprendes Python, podrás entender más fácilmente otros lenguajes de programación. Esto quiere decir que es una excelente opción si apenas incursionan en el mundo de los desarrolladores.

* **Es portable:** Python es un lenguaje muy portable (ya sea en Mac, Linux o Windows) en comparación con otros lenguajes. La filosofía de baterías incluidas, son las librerías que más se necesita al día a día de programación, ya están dentro del interprete, no tiene la necesidad de instalarlas adicionalmente con en otros lenguajes.

* **Su comunidad:** Gracias a su popularidad, cuenta con una amplia comunidad que organiza eventos, conferencias, reuniones y colabora en materia de códigos e información.

* **Ordenado y limpio:** El orden que mantiene Python, es de lo que más le gusta a sus usuarios, es muy legible, cualquier otro programador lo puede leer y trabajar sobre el programa escrito en Python. Los módulos están bien organizados, a diferencia de otros lenguajes.

* **Empresas de alto prestigio lo utilizan:** Python se encuentra en multitud de aplicaciones y servicios que usamos habitualmente. Ostenta una gran lista de usuarios de gran calibre como Google, YouTube o Facebook, los cuales utilizan este lenguaje de programación. Poco a poco Python va ganando territorio y, entre los entendidos, se ha convertido en uno de los lenguajes más solicitados y, sobretodo, más esenciales del momento. Esto nos demuestra que programar en Python es la opción más viable y efectiva que hay ahora mismo en el mercado.


## Desventajas

* **Hosting:** La mayoría de los servidores no tienen soporte a Python, y si lo soportan, la configuración es un poco difícil.

* **Consumo de memoria:** En el caso de que una tarea requiera mucha memoria, Python no es la mejor opción. El consumo de memoria de Python es muy alto, y esto se debe a la flexibilidad de los tipos de datos.

* **Desarrollo móvil:** Python es ideal para plataformas de escritorio y servidor, pero para el desarrollo móvil no es un lenguaje muy adecuado. Por este motivo, apenas vemos aplicaciones móviles desarrolladas con Python.

* **Lentitud:** La lentitud de Python se debe principalmente a su naturaleza dinámica y versatilidad. No obstante, hay formas de optimizar las aplicaciones de Python aprovechando la sincronización, entendiendo las herramientas de creación de perfiles y considerando el uso de múltiples intérpretes.

# Empresas que usan Python como herramienta:

### Quora:

Los creadores de Quora siguieron el ejemplo de Google y decidieron utilizar Python, que facilitó la escritura y la lectura, y aplicó C ++ para mejorar el rendimiento. 
Esta plataforma de preguntas y respuestas tomó parte de su valioso tiempo para decidir qué idioma querían usar. Charlie Cheever, uno de los fundadores, redujo las opciones a Python, C #, Java y Scala. Su principal preocupación con Python era la ausencia y la lentitud comparativa de la verificación de tipos.

<img src="https://github.com/IntroProgramacion-P-Oct21-Feb22/consulta-primer-bimestre-fsjimenez/blob/6e41995341b89257137f468b63c3ac29ff6e8d00/quora.png" width="400">

### Spotify

Spotify, otra empresa de primer nivel, ahora confía y utiliza Python para servicios de back-end y análisis de datos . Además, Spotify dispone de multitud de servicios diferentes vinculados mediante el protocolo de mensajería desarrollado en su empresa. 

Entonces, aproximadamente el 80% de estos servicios se basan en Python, el 20% restante en Java (en su mayoría) y lenguajes C o C ++ . 

<img src="https://github.com/IntroProgramacion-P-Oct21-Feb22/consulta-primer-bimestre-fsjimenez/blob/6e41995341b89257137f468b63c3ac29ff6e8d00/Spotify.png" width="400">

### Netflix

Netflix ha estado usando Python de una manera muy idéntica a Spotify. Netflix permite a sus ingenieros de software seleccionar el idioma en el que quieren codificar y ha visto un aumento significativo en la cantidad de aplicaciones de Python. Además, Python se ha convertido en una parte esencial de los otros servicios de Netflix, ya que es muy fácil de construir.

<img src="https://github.com/IntroProgramacion-P-Oct21-Feb22/consulta-primer-bimestre-fsjimenez/blob/6e41995341b89257137f468b63c3ac29ff6e8d00/netflix.png" width="400">

### Reddit

Reddit es una plataforma de noticias sociales que permite a las personas discutir y votar sobre el contenido que otras personas han enviado.

Cada mes durante 2017, el sitio web tuvo 542 millones de visitantes , lo que lo convierte en el cuarto sitio web más visitado del mundo y el séptimo más popular en los Estados Unidos. En 2015 se publicaron 73,15 millones de entradas y 82,54 mil millones de páginas vistas . Y Python fue la columna vertebral detrás de todo este software. 

<img src="https://github.com/IntroProgramacion-P-Oct21-Feb22/consulta-primer-bimestre-fsjimenez/blob/6e41995341b89257137f468b63c3ac29ff6e8d00/reddit.png" width="200">

### Stripe

Stripe es una startup Fintech que permite a las empresas aceptar pagos en línea. La empresa utilizó Python para diseñar API para aplicaciones móviles y sitios web. 
Stripe está siendo utilizado por los principales actores de la industria como Salesforce, Lyft, Amazon y muchos más y tiene un valor de $ 9 mil millones. Se sabe que Python juega un papel importante en el éxito de la plataforma. 

Debido a su eficiencia en las tareas financieras, muchas startups Fintech eligieron Python, que se adapta instintivamente a los productos Fintech vinculados a datos y cálculos. Otra razón detrás de esto es que Python es el lenguaje más fácil de aprender para los especialistas en finanzas .

<img src="https://github.com/IntroProgramacion-P-Oct21-Feb22/consulta-primer-bimestre-fsjimenez/blob/6e41995341b89257137f468b63c3ac29ff6e8d00/stripe.png" width="400">



### Proceso de Instalación

Python puede instalarse en Windows, Mac o Linux; en esta guía solo se dará a conocer el proceso en Mac y Linux.

## Paso 1
Hay que dirigirnos a la página oficial de Python y entrar al apartado que dice downloads, aquí se debe elegir el sistema operativo de nuestro dispositivo. Es recomendable dar click en la versión recomendada que está justo  la derecha del sistema operativo, ya que es la última versión y es la más óptima para comenzar


<img src="https://github.com/IntroProgramacion-P-Oct21-Feb22/consulta-primer-bimestre-fsjimenez/blob/36cd7a19f7ff0e601cad6bafb68ac806d0001662/Guia1.png" width="1000">

<img src="https://github.com/IntroProgramacion-P-Oct21-Feb22/consulta-primer-bimestre-fsjimenez/blob/36cd7a19f7ff0e601cad6bafb68ac806d0001662/Guia2.png" width="1000">

## Paso 2
Se ejecuta como administrador el .exe y se da clic en aceptar todas las veces que sean necesarias(se debe tener en cuenta el directorio en el que se va a instalar Python, ya que puede ser muy importante después).

<img src="https://github.com/IntroProgramacion-P-Oct21-Feb22/consulta-primer-bimestre-fsjimenez/blob/27506ce74718491741377618ff2bf6f0867671d0/Guia3.png" width="1000">

<img src="https://github.com/IntroProgramacion-P-Oct21-Feb22/consulta-primer-bimestre-fsjimenez/blob/27506ce74718491741377618ff2bf6f0867671d0/Guia4.png" width="800">

## Paso 3

Este paso es opcional, y es que se puede usar el IDE propio de Python, pero también existen otras opciones para la IDE como PyCharm o KDevelop. El proceso de instalación es muy parecido al anterior y solo hay que ir a la página oficial del IDE, descargar el .exe y aceptar todas las condiciones.

<img src="https://github.com/IntroProgramacion-P-Oct21-Feb22/consulta-primer-bimestre-fsjimenez/blob/2ec06104f3e5080055020c36c4ecd8799ec092f6/KDevelop.png" width="1000">

<img src="https://github.com/IntroProgramacion-P-Oct21-Feb22/consulta-primer-bimestre-fsjimenez/blob/2ec06104f3e5080055020c36c4ecd8799ec092f6/PyCharm.png" width="600">