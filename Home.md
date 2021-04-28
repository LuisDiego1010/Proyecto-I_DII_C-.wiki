Welcome to the Proyecto-I_DII_C- wiki!
***

## a. Breve descripción del problema
En este proyecto se busca implementar un pseudo lenguaje basado en C con el nombre de C!. Este lenguaje tiene la misma sintaxis que C, con algunas excepciones como los procedimientos o funciones. C! se divide en dos partes, el ide y el manejador de memoria. El manejador de memoria se ejecuta en un servidor aparte del IDE y se encarga de controlar toda la memoria automaticamente. El C!IDE y el manejador de memoria se comunican por medio de sockets y utilizando JSON. C! IDE tiene el editor de codigo, una salida estandar para que sea usada por el codigo, un espacio para el log y la vista en directo de la operacion de memoria.

***


## b. Diagrama de clases

[[https://github.com/LuisDiego1010/Proyecto-I_DII_C-/blob/main/Diagrama%20de%20clases.png]]

***

## d. Descripción de las estructuras de datos desarrolladas.
### d.1 Singleton
El Singleton es una estructura que busca obtener un unico objeto como representacion de una clase. Esto implica que en cada instanciacion se realiza un procedimiento para que el objeto devuelto por la instanciacion se corresponda al mismo objeto. Dentro de C! los singletons fueron usados para representar tres elemento del servidor: El controlador de memoria, el interprete y el recolector de basura, ya que estos se esperan que sean los mismo independientemente del momento de ejecucion del servidor.


### d.2 Memory pool
El memory pool es una estructura que representa el almacenamiento de almacenamiento. En este almacenamiento es donde se va guardar los valores solicitados por C! IDE. El Memory pool en el caso de C! se corresponde a el controlador de memoria. El controlador de memoria a diferencia de otros metodos para declaracion de memoria debe realizar los calculos offset por el mismo, esto se realiza trabajando con punteros de direccion de memoria.

### d.3 Interprete
El interprete es una estructura que busca representar una gramatica en forma de un conjunto de problemas que pueda ser entendido y realizado por una programa. En el caso de C! el interprete es llamado Parser, se encuentra tanto en C! IDE como en el servidor. El de C! IDE determina el tipo de operacion de realizar y la transforma en un Json con un formato segun el tipo, este Json es mandado por el socket al servidor, donde el Parser del servidor detecta las partes que se han separado y el tipo de operacion y ejecuta todas las operaciones auxiliares que sean necesarias para poder realizar la operacion.

### d.4 Linked List
Las linked list son un tipo de estructura dinamica para almacenar objetos, en este caso C! hace uso de dos linked list una representa el Scope, que trabaja como una linked list de nodos bidirecional y otra es Llist, la cual opera como una lista FIFO unidireccional. Scope es bidirecional para permitir cambios rapido entre scope durante los algoritmos de busqueda. Mientras Llist es LIFO ya que se espera que cuando se declare una variable esta sea utilizada en un corto periodo de tiempo. Dentro de los Scopes se almacenan Llist como si de nodos se tratasen y dentro de Llist se almacenan nodos con los metadatos de las variables declaradas.

## e. Algoritmos desarrollados
### e.1 Offsets en punteros
Este algoritmo consiste en un proceso algebraico en el cual por medio de operaciones matemáticas simples (sumas, restas y multiplicaciones) se puede obtener la cantidad de espacio que requiere un puntero. En C! este se encuentra en Memory Controller para calcular el espacio que tiene y requiere cada cada scope. 
### e.2 Búsqueda secuencial
### e.3 Conversión a JSON

## f. 
