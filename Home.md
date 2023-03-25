Welcome to the Proyecto-Final wiki!
Universidad Industrial De Santander 
Sede El Socorro 


PROGRAMACIÓN ORIENTADA A OBJETOS
 
 
 
PRESENTACIÓN 
 
Integrantes: 
César Daniel Ávila Barbosa 
José Miguel Murillo Cediel  
John Anderson Sotelo Rueda 
 
Docente: 
Néstor Jesús Páez Sarmiento  




25/03/2023
El Socorro, Santander
Proyecto: 
Administración de credenciales para páginas web 
 
 















25/03/2023 
 
EL SOCORRO, SANTANDER 


CONTENIDO 
 
Introducción 
Título del proyecto.  
Descripción del problema. 
Objetivos. 
Objetivos generales.  
Objetivos específicos.  
Justificación. 
Marco teórico.  
Sobre el asunto del problema o necesidad de resolver. 
Sobre programación orientada a objetos. 
Encapsulación. 
Abstracción. 
Herencia.
Polimorfismos.
            6.3. Sobre el lenguaje java.
                       6.3.1. Variables java.
                                    6.3.1.1. Primitivos.
                                    6.3.1.2. Objetos  
                       6.3.2. Array. 
                       6.3.3. Ciclos; If, While, For. 
                                     6.3.3.1. For.
                                     6.3.3.2. If
                                     6.3.3.3. While
Metodología.  
Análisis. 
Diseño. 
Diagrama de las ventanas. 
Todas las ventanas.  
Contrición.  
Referencias.  
 
 
 
 
 
 
 
 
 

 
 
Introducción 
 
A medida que se tiene acceso a nuevos sitios web, aplicaciones o redes sociales, va creciendo la cantidad de credenciales que se debe usar para acceder a dichos sitios, estos en ocasiones, no permiten estandarizar el acceso con credenciales transversales para todos como lo es el uso de cuentas Gmail para registrarse y acceder a diferentes sitios web, lo que lleva a la necesidad de crear un nuevo usuario y contraseña que se va a sumar a la extensa lista de credenciales que una persona puede manejar hoy en dia.

Los sitios web que tienen una fuerte seguridad limitará los intentos erróneos de acceso, también dependiendo del nivel de seguridad del sitio limitará la cantidad de veces que se pueda solicitar el restablecimiento de la contraseña, algunos sitios de seguridad más baja o que no tienen la característica de recordar el usuario afectan en mayor medida el acceso lo que puede llevar a perder completamente la cuenta a la que se trata acceder.

Por medio de la programación es posible crear infinidad de herramientas que facilitan el uso de muchas nuevas tecnologías, así mismo con los sitios web, al desarrollar una aplicación en el lenguaje de programación Java que permita almacenar, consultar, modificar y borrar credenciales de páginas web que se usen regularmente se mitiga la pérdida de información y la necesidad de recordar una gran cantidad de usuarios y contraseñas para ingresar a dichos sitios.
 
Título del Proyecto: 
 Administración de credenciales para páginas web. 
 
 
 
Descripción del problema: 
La gran cantidad de plataformas digitales, aplicaciones y páginas web a las que se puede tener acceso hoy en día es abrumadora, tanto que para poder administrar la seguridad de muchos de estos sitios se debe acceder con credenciales únicas de usuario que generalmente están vinculadas a uno o varios correos electrónicos, en la gran mayoría de los casos no resulta ser dificultoso cambiar o restablecer las credenciales de dichos sitios, ahora a medida que va aumentando la cantidad de credenciales que administramos y la cantidad de correos electrónicos que usamos también crece la dificultad para recordar sus correspondientes credenciales así como se complica el proceso de restablecimiento de las mismas, a nivel global se observa una de estas problemáticas planteadas en el trabajo de grado: Sistema automatizado de gestión y almacenamiento de claves por Carlos Escudero de la Escuela técnica superior de ingenierías y sistemas de telecomunicación de Madrid, España, donde se plantea la problemática que representa administrar una gran cantidad de credenciales para una empresa ficticia, que puede presentar cualquier empresa a la cual se brinda una solucion por medio de el desarrollo de un software que permite administrar de manera ordenada y segur las credenciales de sus colaboradores. 

 A nivel de América latina podemos ver esta problemática planteada en el artículo publicado en revista científica: Herramienta single sign-on para optimizar el acceso a los servicios web en una universidad del departamento de Lambayeque por Karol Melissa Arbaiza Godos, donde la problemática se presenta en la Universidad del departamento de Lambayeque en Perú, ya que la comunidad universitaria tiene acceso a múltiples plataformas digitales de la Universidad las cuales tienen credenciales únicas, que dificulta recordarlas y aumenta la cantidad de credenciales usadas por los pertenecientes a esta universidad. 
 
En nuestro país ya se han realizado proyectos relacionados con esta problemática, en el trabajo de grado: Sistema centralizado de gestión de usuarios para la Universidad del Tolima por Francisco Andrade Navarro y Hernan Dario Mendieta en la Universidad Abierta y a Distancia de Colombia, se plantea la problemática que se tiene en la Universidad del Tolima donde se tienen múltiples aplicativos institucionales y que tienen credenciales independientes, se plantea la solución por medio de la centralización de las credenciales para unificarlas y que se tenga una mayor facilidad para su uso.

Esta problemática se puede observar también en la Universidad Industrial de Santander ya que muchos de los estudiantes y administrativos tienen credenciales para el acceso a múltiples plataformas y algunas de ellas tienen credenciales independientes, aunque están centralizadas en gran medida, no dejan de representar una cantidad más que agregar al listado de credenciales que usa cualquier miembro de esta comunidad en su diario vivir.
 
Como consecuencia hay plataformas o sitios que pueden ser dejados de usar o a los cuales se pierde el acceso de manera definitiva, bien sea universitarios, laborales, personales o de ocio, para evitar esta pérdida de acceso a los sitios que en algún momento se requiera usar, se plantea el desarrollo de un aplicativo que permita almacenar estas credenciales (usuario y contraseña), donde se podrá crear, ver, modificar y borrar las credenciales que sean necesarias, el acceso a esta aplicación estará restringido también por credenciales de acceso para mantener el nivel de seguridad para la información personal allí almacenada.
 
El funcionamiento del programa se basa en el lenguaje de programación Java, donde por medio de la programación orientada a objetos se crean interfaces gráficas que permitan realizar las acciones mencionadas anteriormente y presentarlas de una manera amigable para cualquier tipo de usuario. 
 


 
 OBJETIVOS: 
 
4.1. Objetivos generales: 
En cuanto a situaciones de la vida cotidiana, nos observamos delimitados globalmente por el uso de credenciales ya sea para iniciar sesión en una página que conozcamos y tengamos urgencia en cuanto a ingresar en ella. Es completamente diferente tener que ingresar a una página web que en algún momento iniciaste sesión con tus credenciales previamente guardadas a tener que hacerlo desde cero en páginas que consideres ya olvidadas con posibilidad a no recordar la contraseña de acceso. Ya que en el primer caso nuestra cuenta está en riesgo de bloqueos temporales, en un inicio por exceder el límite de intentos permitidos y el otro punto es no tener un correo enlazado a dicha cuenta para recuperarla. Por el contrario, en el primer caso nuestra cuenta se encuentra segura en cualquier instancia del tiempo asegurándonos que estará disponible para iniciar sesión. 

Pongamos por caso la cantidad de cuentas que están creadas y sin ser usadas, generalmente debido al olvido de sus contraseñas y una que otra vez por sus usuarios, el hecho de recuperar la contraseña no les sirve a todas las personas siempre, el uso de caracteres especiales incrementa esta falencia, ya que otorga seguridad pero a su vez implica un márgen más mínimo de error. ¿Cuál es la opción más adecuada para elegir, la primera o segunda? Tenemos como misión lograr que el estudiante tenga acceso total a sus credenciales guardadas y que pueda acceder a sus cuentas sin preocupación alguna de restricción, siempre y cuando recuerde periódicamente estar modificando los datos si lo requiere y efectúa. A dónde queremos llegar es a poder optimizar una plataforma que les facilite el acceso a los usuarios de una localidad en específica, para que así resuelva momentos de precisión de forma indirecta. 
 
Usaremos el programa Java para que sea posible llevar nuestra idea a la realidad para cubrir de forma amplia los escenarios que tengan lugar en un espacio universitario y se relacione más a la vida de una persona que ocupe acceso instantáneo y en su totalidad tengan un orden de seguir reglas y mantener el control. 
 
El programa se maneja en forma que su guardado se lleve a cabo por medio de matrices, las cuales establece el almacenamiento de la información brindada por el usuario al instante de guardar sus credenciales en esta, en el momento que el usuario brinde una nueva o actualice una información diferente a la actual, el programa automáticamente colocará en la matriz los nuevos datos correspondientes, los datos pueden volver a ser cambiados, dirigiendo a cual parte de la matriz se desea cambiar que considere o aprecie necesario. 
 
Olvidar datos es una realidad que nadie puede interferir, existen opciones de guardar información de manera escrita, pero corremos el riesgo de perder esa fuente, además que si intentamos adivinar ya sea usuario y/o contraseña tenemos un límite de intentos permitidos que si lo sobrepasamos, podemos inhabilitar por un tiempo nuestra cuenta.
El propósito es almacenar todas las credenciales que se ingresen y especificar hacia donde pertenece dicha cuenta para tenerla disponible en cualquier momento e iniciar sesión en la página web.
 
3.1.2 Objetivos específicos: 
El entorno laboral y académico de la uis, también se puede apreciar esta problemática con las diferentes personas que posean una variedad de cuentas y probablemente usen un tipo de usuario común para iniciar sesión en cada una, tenemos la costumbre de que siempre que no anotamos una credencial tendemos a recuperar siempre la contraseña y repetir lo mismo, ya sea por la urgencia de entrar a la misma página o por cuestiones de tiempo. 
 
Esto lo solucionaremos gracias a la aplicación que está en proceso de optimización, este aplicativo brindará un panel de acceso que el estudiante puede decidir qué hacer en ella, inicializando el programa con el registro del estudiante (usuario y contraseña). Después de iniciar sesión tendrá acceso a una página posterior que le dará opciones como crear, modificar y borrar una credencial para una página en específico, que te recuerde los datos de acceso al momento de ingresar.. 
 
JUSTIFICACIÓN. 
Por medio de este proyecto se optimizará la organización de las credenciales que utilizan los estudiantes de la Universidad Industrial de Santander, sin limitarse únicamente a los accesos de tipo institucional sino también de uso cotidiano, evitando su pérdida y  presentando de manera sencilla la visualización de usuarios y contraseñas de sitios web o aplicaciones de uso recurrente que no tengan un sistema de autenticación transversal o que no cuenten con el método de auto complementación, manteniendo el nivel se seguridad usando credenciales locales a la aplicación.

Con la creación de una aplicación donde se almacenen los usuarios y contraseñas de páginas web o aplicaciones se mitigan los procesos de restablecimiento de credenciales evitando pérdidas de tiempo e información en caso de que se bloquee una cuenta por superar el límite de intentos de acceso o de restablecimiento. Se mantiene una organización clara de las credenciales asignando un nombre del sitio web o de la aplicación que van a ser almacenadas ya que también permitirá modificarlas o borrarlas de ser necesario y así mantener actualizada la información.

A pesar de que existen herramientas que permiten almacenar, modificar y borrar información, la aplicación desarrollada se basará en los pares ordenados de usuarios y contraseñas que permite una visualización más clara asignando un nombre o etiqueta a cada par de credenciales facilitando su uso.
 
Marco teórico: 
  6.1. Sobre el asunto del problema o necesidad a resolver.
En relación a integridad personal, todo usuario posee un tipo de información característica que es de interés propio y se conserva en un solo lugar, la aplicación permitirá almacenar las credenciales que el usuario considere pertinentes y tendrá las opciones que permiten manipular dicha información, con el fin de mitigar los procesos de restablecimiento y facilitando al mismo recordar y mantener organizada sus credenciales de acceso a las páginas de uso frecuente. El inicio de sesión del aplicativo permite ingresar y habilitar las opciones que el usuario tenga a su alcance. En consecuencia, el deber de seguridad imparcial es mantener a salvo las cuentas de acceso, tener las mismas siempre disponibles para que cuando sea requerido ingresar, no sea necesario buscar las credenciales de acceso, por el contrario, solo con ingresar un “Usuario” que pueda recordar fácilmente, al igual la “Contraseña”. Con el fin de almacenar todo tipo de cuenta que involucre a un acceso de página web conservando su usuario y contraseña previamente establecidos que serán los seleccionados para ingresar a dicha página. Al mismo tiempo tendrá la opción de “Agregar”, “Modificar”, “Ver”, “Borrar” y “Salir”.

  6.2. Sobre Programación Orientada a Objetos. 
Es un método de organizador de datos u objetos, estos son campos que tienen comportamientos a atributos únicos, para los cual organiza su diseño de software, este se centra en la lógica de objetos que se manipulan no en la lógica necesaria para  manipularlos, este tipo de programación también hace hincapié en el desarrollo colaborativo, por lo que el trabajo se divide en grupos. Los beneficios de usar este tipo de programación es el hecho de reutilizar, la escalabilidad y también la eficiencia que obtiene en el código, el primer paso que se debe de tener en cuenta con la programación orientada a objetos es la recopilación de objetos para identificar cómo se relacionan entre sí, de esta forma se obtiene una idea más clara del programa al que se quiere modificar, esto se conoce como modelado de datos, una vez hecho este proceso se crea un método el  cual es una secuencia lógica que permite manipularlos. Sus principios son:

  6.2.1. Encapsulación: algunas clases de objetos tienen un método privado en ellos, esto hace que no se puedan usar estos mismo objetos en otras clases, al hacer esto crea una mejor seguridad al programa, ya que se ocultan datos aparte de evitar la corrupción.

  6.2.2. Abstracción: en el momento de programar, es un poco más fácil la realización de cambios al programa, esto es posible ya que es más fácil el ver o revelar los mecanismos internos para el uso del objeto los cuales son relevantes, ocultando cualquier código en la medida innecesario. 

   6.2.3. Herencia: tiene una relación entre objetos, esto permite mantener una cadena entre sí, creando una jerarquía la cual hace que los programadores no necesiten tanto tiempo de desarrollo y asegura un mejor nivel de precisión. 

  6.2.4. Polimorfismo: reduce la necesidad de duplicar un código al aplicar más de una forma a cada objeto dependiendo de la situación, el mismo programa determinará el uso de este .

  6.3. Sobre el lenguaje Java
Java es un lenguaje de programación ampliamente adaptado a diferentes dispositivos electrónicos así como también para el desarrollo de páginas web, inclusive incluye algunos dispositivos de smart tv, consola de videojuegos, dispositivos móviles entre otros. Tienen este lenguaje en su software programación orientada a objetos por la cual se maneja respectivamente, y debido a su portabilidad y de desarrollo de software mejorado tiene una amplia movilidad por el mercado. Java funciona por medio de instrucciones que es parte de un código de bytes, estos bytes puede efectuar en cualquier sistema operativo que admita JVM (Máquina virtual java) por lo que hace que el programa es tan efectivo a la hora de correr en cualquier lugar, la JVM analiza y ejecuta el código de java por medio de sus bytes,  

“En el momento de crear el lenguaje de programación java se tomó en cuanta 5 paradigmas a tener en cuenta:
Usar la síntesis de la programación orientada a objetos.
Permitir la ejecución de un mismo programa en múltiples sistemas operativos.
Incluir por defecto soporte para trabajo en red.
Diseñarse para ejecutar código en sistemas remotos de forma segura.
Fácil de usar y tomar lo mejor de otros lenguajes enfocados en objetos como C++”
   
    5.3.1. Variables java: las variables en java se pueden definir como espacio que se ocupa dentro de la memoria RAM, las cuales pueden cambiar en un futuro, se pueden dividir en dos tipos de variables.


    5.3.1.1. primitivos: las variables primitivas engloban los tipos de datos más sencillos, estos pueden llegar a ser como un número como un carácter, estas se deben de declarar la primera vez que se usan y se debe de tomar en cuenta que el valor que se le asigne a la variable sea compatible. los tipos de variables primitivas son:
byte: almacena un número entero desde -128 hasta 127.
short: almacena un número entero desde -32768 hasta 32767
int: almacena un número entero desde -2.127.483.648 hasta 2.147.468.647
long: almacena un número entero desde -9*10^18 hasta 9*10^18-1
float: almacena un número real desde -3.4*10^38 hasta 3.4*10^38-1
double: almacena un número real desde -1.79^308 hasta 1.79^308-1
boolean: almacena un valor lógico ya sea true o false
char: almacena un carácter  char a=”z”
   5.3.1.2. Objetos: es todo objeto que está en la memoria hasta que las llamas y le asignas un valor en específico, se pueden dividir en:
tipo de biblioteca estándar en java: se pueden tomar como string los cuales son cadenas de texto o también como un tipo de Scanner.
arrays: es una variables al que se puede introducir varios valores los cuales deben de ser del mismo tipo, más adelante indagaremos un poco más.
cualquier tipo de objeto primitivo que se empiece a usar como objetos y las que el propio programador puede definir.


   6.3.2. Array: es una estructura de datos que almacenan distintas cantidades del mismo, siempre y cuando sea del mismo tipo, su tamaño se debe declarar en el momento de crearlos y no se podrá cambiar, el funcionamiento de los arrays se basa por medio de matrices, con una cantidad determinada de columnas y filas las cuales depende del propio programador definir cuantas desea que tenga, después que el array sea creado se podrá guardar datos en él, a medida que se utilice el programa.


   6.3.3. Ciclos; for-if-while: los ciclos en java permiten repetir una o muchas instrucciones cuántas veces se desee, esto permite que en efecto no sea necesario llegar a escribir 1000 lineas de codigo para un solo programa, ya que al hacer una acción de manera repetitiva no es necesario hacer esta parte, con esta parte ya planteada de que es un ciclo hablaremos de los tres tipos más importantes de ciclos, los for, if y los while.
    6.3.3.1 For: son una estructura ciclica que permite ejecutar una o muchas líneas de código de una forma repetitiva, pero con un control de las interacciones dadas por el programador dando un valor inicial con el que empieza un ciclo hasta que se termine con algún valor deseado.


for(int i = valor inicial; i <= valor final; i = i + paso)
{
        ....
    Bloque de Instrucciones....
        ....
}
    5.3.3.2 If: es la estructura mas simple en cuanto a condiciones y ciclos, este toma una condición y la evalua, prácticamente la gran mayoría de programas, nos permite tener esta opción, de la misma forma que el for, nos ayuda a evitar escribir 1000 lineas de codigo para una simple secuencia, pero a diferencia de él mismo, es hasta que se cumpla cierta opción sin la necesidad de poner la suma de un valor.
if(condición)
{
    ejecutar();
}
else{
    ejecutar();
{ 
    5.3.3.3 While: este tipo tambien es ciclica, nos permite repetir una opcion sin necesidad de un valor, inclusive sin saber siquiera el valor final o inicial, no depende de valores numéricos, si no de valores booleanos, es decir se depende de una verdad la cual la justifique el programador y ya depende si es verdad o falsa.
while(condición de finalización) //por ejemplo número == 500
{
        ....
    Bloque de Instrucciones....
        ....
}

6. Metodología. 
6.1.Análisis.
EL programa utilizará un modelo de ventanas en cascada, donde después de la autenticación en la ventana de ingreso desplegará una ventana de dialogo donde se podrán visualizar y seleccionar las  opciones que tendrá la aplicación: “Agregar”, “Ver”, “Modificar”, “Borrar” y “Salir”, al seleccionar cada una de las opciones se mostrará una nueva ventana en la cual están disponibles las acciones según la opción escogida, la opción “Agregar” permite llenar los espacios de nombre de la página, usuario y contraseña, contará con un botón de guardar para que dichos datos sean almacenados y así regresar a la ventana de opciones, la opción “Ver” despliega una nueva ventana donde estará el listado de las páginas guardadas,  a su vez permitirá seleccionar una de las páginas creadas para consultar sus correspondientes credenciales, una vez seleccionada se despliega una nueva ventana donde se visualizan los datos de la página seleccionada y no permitirá modificarlas o seleccionarlas, va a tener un botón de volver para regresar al listado y así mismo a la ventana de opciones. La opción “Modificar” despliega nuevamente el listado de páginas guardadas y permite seleccionarlas, al seleccionar una de ellas despliega una nueva ventana donde se verán los datos de la página guardada y además permite modificar su contenido, contará con un botón para guardar los cambios y volver al listado de páginas guardadas y a su vez volver a la ventana de opciones. La opción borrar despliega de nuevo el listado de páginas guardadas y permite seleccionar una de ellas, al seleccionarla, despliega una nueva ventana donde se verán los datos de la página guardada sin permitirl modificarlos y al final un botón de confirmación para borrar dicha información. La opción “Salir” en la ventana de opciones cerrará completamente la aplicación. 
