Welcome to the Proyecto-I_DII_C- wiki!
***

## a. Breve descripción del problema
En este proyecto se busca implementar un pseudo lenguaje basado en C con el nombre de C!. Este lenguaje tiene la misma sintaxis que C, con algunas excepciones como los procedimientos o funciones. C! se divide en dos partes, el IDE y el manejador de memoria. El manejador de memoria se ejecuta en un servidor aparte del IDE y se encarga de controlar toda la memoria automáticamente. El C! IDE y el manejador de memoria se comunican por medio de sockets y utilizando JSON. C! IDE tiene el editor de código, una salida estándar para que sea usada por el código, un espacio para el log y la vista en directo de la operación de memoria.

***


## b. Diagrama de clases

[[https://github.com/LuisDiego1010/Proyecto-I_DII_C-/blob/main/Diagrama%20de%20clases.png]]

***

## d. Descripción de las estructuras de datos desarrolladas.
### d.1 Singleton
El Singleton es una estructura que busca obtener un unico objeto como representacion de una clase. Esto implica que en cada instanciacion se realiza un procedimiento para que el objeto devuelto por la instanciacion se corresponda al mismo objeto. Dentro de C! los singletons fueron usados para representar tres elemento del servidor: El controlador de memoria, el interprete y el recolector de basura, ya que estos se esperan que sean los mismo independientemente del momento de ejecucion del servidor.


### d.2 Memory pool
El memory pool es una estructura que representa el almacenamiento de almacenamiento. En este almacenamiento es donde se va guardar los valores solicitados por C! IDE. El Memory pool en el caso de C! se corresponde a el controlador de memoria. El controlador de memoria a diferencia de otros métodos para declaración de memoria debe realizar los cálculos offset por el mismo, esto se realiza trabajando con punteros de dirección de memoria.

### d.3 Interprete
El interprete es una estructura que busca representar una gramática en forma de un conjunto de problemas que pueda ser entendido y realizado por una programa. En el caso de C! el interprete es llamado Parser, se encuentra tanto en C! IDE como en el servidor. El de C! IDE determina el tipo de operación de realizar y la transforma en un Json con un formato según el tipo, este Json es mandado por el socket al servidor, donde el Parser del servidor detecta las partes que se han separado y el tipo de operación y ejecuta todas las operaciones auxiliares que sean necesarias para poder realizar la operación.

### d.4 Linked List
Las linked list son un tipo de estructura dinámica para almacenar objetos, en este caso C! hace uso de dos linked list una representa el Scope, que trabaja como una linked list de nodos bidireccional y otra es Llist, la cual opera como una lista FIFO unidireccional. Scope es bidireccional para permitir cambios rápido entre scope durante los algoritmos de búsqueda. Mientras Llist es LIFO ya que se espera que cuando se declare una variable esta sea utilizada en un corto periodo de tiempo. Dentro de los Scopes se almacenan Llist como si de nodos se tratasen y dentro de Llist se almacenan nodos con los metadatos de las variables declaradas.

## e. Algoritmos desarrollados
### e.1 Offsets en punteros
Este algoritmo consiste en un proceso algebraico en el cual por medio de operaciones matemáticas simples (sumas, restas y multiplicaciones) se puede obtener la cantidad de espacio que requiere un puntero. En C! este se encuentra en Memory Controller para calcular el espacio que tiene y requiere cada cada scope. 

### e.2 Búsqueda secuencial
Este es un método de búsqueda simple, en el cual se comprueba secuencialmente cada elemento de una lista hasta encontrar el elemento objetivo o hasta comparar todos los elementos de la estructura. En C! es utilizado dentro de la clase Scope para validar que no existan dos datos con el mismo tag de variable dentro del mismo Scope.

### e.3 Conversión a JSON
JSON es un formato de texto para intercambio de datos de forma ligera. C! utiliza JSON para enviar toda la información al servidor, desde el código digitado en stdout hasta lo que ocurre internamente con el logger y manejo de memoria. De esta forma todos estos datos pueden utilizarse para otras funciones, por ejemplo en la interface para distribuir los mensajes del logger en el Application Log y la información de memoria en el Ram Live Viewer.
