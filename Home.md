Welcome to the tl1-tp3-2024-Guillecarrasco wiki!
¿Qué es una wiki?¿Para que suele usarse?

Una wiki es una sección para alojar documentación con la que viene equipado cada repositorio de github. Podemos utilizar la wiki de su repositorio para compartir contenido extenso sobre nuestro proyecto, como cómo usarlo, cómo lo diseño o sus principios básicos. Un archivo README indica rápidamente qué puede hacer su proyecto, mientras que puede usar una wiki para proporcionar documentación adicional.


Podemos editar wikis directamente en GitHub o podemos editar archivos wiki localmente. De forma predeterminada, solo las personas con acceso de escritura a nuestro repositorio pueden realizar cambios en los wikis.


¿cuál es la diferencia entre memoria dinámica y estática? ¿Cuáles son las características de cada una? ¿En qué casos
se debe usar cada una?

La diferencia está en que la memoria estática se pide en tiempo de compilación, mientras que la memoria dinámica se pide en tiempo de ejecución.
Las características de cada una son las siguientes:
Memoria Estática
Siempre asigna espacio de memoria antes de utilizar los datos concretos.
Existirá memoria en el tiempo de ejecución del programa que nunca será utilizada.
Es la memoria que se reserva en el momento de la compilación antes de comenzar a ejecutar el programa. Los objetos son creados al iniciar el programa y destruidos al finalizar el mismo. Mantienen la misma localización en memoria durante todo el transcurso del programa hasta que son destruidos.
Los objetos administrados de este modo son: variables globales, variables estáticas de funciones, miembros static de clases y literales de cualquier tipo.
El inconveniente de la reserva estática es que la cantidad de memoria se reserva siempre antes de conocer los datos concretos del problema.
Tampoco se adapta bien a la memoria real disponible del ordenador en que se está ejecutando el programa.

Es posible que no se pueda adaptar de manera correcta a la memoria real de la computadora en la que se ejecuta el programa.

No es posible destinar cantidad de bytes exactamente en almacenamiento de manera exacta a procedimientos y funciones recursivas.

Memoria Dinámica

Se realiza en tiempo de ejecución del programa después de haber leído los datos y conocer del tamaño exacto de memoria a solicitar. Tiene mejor adaptación el proceso de solución de necesidades sin desperdiciar. 

Es aquella que se reserva en tiempo de ejecución después de leer los datos y de conocer el tamaño exacto del problema a resolver. El sitio donde se almacenan los objetos se le denomina HEAP = MONTÍCULO pero el sitio preciso donde se encuentra tal montículo depende del compilador y el tipo de puntero utilizado en l reserva de memoria dinámica.


La elección entre usar memoria dinámica o memoria estática depende del tipo de programa que estés escribiendo y de tus necesidades en términos de manejo de memoria, eficiencia y flexibilidad. Aquí tienes una guía para saber cuándo usar cada tipo de memoria:

Memoria estática uso recomendado:
Cuando conoces la cantidad de memoria que necesitas en tiempo de compilación.
Cuando trabajas con variables cuyo tamaño y número no cambiarán durante la ejecución del programa.
Cuando necesitas un acceso rápido a las variables (la memoria estática tiende a ser más rápida).
Cuando estás programando en un entorno con recursos limitados y la gestión de la memoria dinámica podría causar problemas de fragmentación.

Memoria dinámica uso recomendado:

Cuando no sabes de antemano cuánta memoria necesitarás y debes asignar memoria en función de datos de entrada o cálculos.
Cuando trabajas con estructuras de datos que pueden cambiar de tamaño o cantidad, como listas enlazadas, árboles, o pilas dinámicas.
Cuando necesitas tener un control más preciso sobre la vida útil y el tamaño de los bloques de memoria.
Ejemplo: Asignar un array de tamaño variable durante la ejecución del programa como int *arr = malloc(n * sizeof(int)); en C.
Recuerda que si usas memoria dinámica, es importante liberar la memoria que ya no necesitas para evitar fugas de memoria. Por otro lado, si usas memoria estática, debes tener cuidado con el desbordamiento de pila si asignas demasiadas variables locales grandes.