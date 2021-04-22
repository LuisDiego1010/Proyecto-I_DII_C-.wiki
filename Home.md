Welcome to the Proyecto-I_DII_C- wiki!
***

## a. Breve descripción del problema
Este trabajo corresponde a un videojuego al estilo de "Super Smash Bros." donde al menos dos jugadores (máximo 4) estarán en la red con modalidad todos contra todos. Como adición extra, existen tokens que caen del cielo los cuales tienen una forma y valor numérico específico. Los jugadores con estos tokens construirán sus propios árboles, los cuales dan puntos al completarlos. También, hay 3 poderes que caen cada cierto tiempo; el "force push" que permite empujar al otro jugador con fuerza, "shield" el cual es un escudo, y "air-jump" el cual hace que el jugador salte muy alto para recuperarse de una caída. Los jugadores podrán saltar en plataformas, pueden empujar a los otros jugadores a los precipicios con poderes temporales o por colisiones. El juego termina cuando el tiempo se acabe, gana el jugador con más puntos. El servidor estará escrito en Java, llevará el control de los árboles de cada jugador, crear los challenges, llevar el control del tiempo y enviar tokens aleatoriamente los tokens que caen desde el cielo. El cliente estará implementado en pygame y soportará mínimo 2 jugadores en la misma PC.

***


## b. Diagrama de clases

[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/Build-A-Tree%20%F0%9F%8C%B3_.png]]

***


## c. Diagrama de arquitectura en formato JPEG o PNG.

[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/Diagrama%20de%20arquitectura%20de%20datos.png]]

***


## d. Descripción de las estructuras de datos desarrolladas.
### d.1 Árboles
Los árboles son una de las estructuras de datos no lineales más utilizada. Sirve para representar estructuras de información jerárquicas y direcciones o etiquetas de una manera organizada.
Las partes que lo corresponden son: raíz, nodos, nodos hijos, nodos padres, nodo hermano, hojas y ramas.

[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/tiposdenodos.png]]

[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/nodospadrehijohermano.png]]

#### d.1.1 BST
El BST es un árbol binario que cumple que el subárbol izquierdo de cualquier nodo (si no está vacío) contiene valores menores que el que contiene dicho nodo, y el subárbol derecho (si no está vacío) contiene valores mayores.

Ventajas:
*Simplicidad de comprensión y gran potencia
*Acelera el proceso de búsqueda 

Desventaja:
*Ineficiencia de tiempo y memoria.

Una de las funciones más importantes en los árboles BST es el proceso de inserción ya que por medio de esta se debe cumplir con el principio de los BST. En Build-A-Tree se realizar la inserción a través de una función recursiva de la siguiente manera.

![Insertion BST](https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/BST%20(Insertion).PNG)

#### d.1.2 AVL
El árbol AVL es un árbol binario de búsqueda que satisface la condición de estar balanceado.
1. Por ser un Árbol Binario de Búsqueda respeta la propiedad de orden en todos sus nodos, es decir, todas las claves en su subárbol izquierdo son menores que la clave del nodo y todas las claves en el subárbol derecho son mayores.
2. La propiedad de balanceo dice que para cada nodo del árbol, la diferencia de altura entre el subárbol izquierdo y el subárbol derecho es a lo sumo 

Ventajas:
*Al estar equilibrado permite completar tareas de búsqueda con mayor rapidez y de forma fiable.

Desventajas:
* Algunas tareas como la inserción y eliminación son lentas.

El AVL al ser un árbol equilibrado requiere de ciertas funciones que permiten mantener el árbol equilibrado, esto es realizado mediante rotaciones como las que se muestran a continuación:

![Left Rotate](https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/AVL%20(left%20rotate).PNG)
![Right Rotate ](https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/AVL%20(right%20rotate).PNG)
 
#### d.1.3 Splay
Es un árbol de búsqueda binario con la propiedad adicional de que los elementos a los que se accedió recientemente son de acceso rápido nuevamente.

Ventajas:
*Rendimiento comparable: el rendimiento promedio de casos es tan eficiente como otros árboles. 
*Pequeña huella de memoria: los árboles Splay no necesitan almacenar ningún dato contable Árbol de extensión. 

Desventajas:
*Costo de operaciones son elevados.

El Splay es un árbol que al igual que el AVL debe mantenerse equilibrado y esto se realiza a través de rotaciones, en Build-A-Tree además de utilizar las rotaciones anteriores, añade una nueva rotación. En este fragmento de código se observa la función principal del árbol donde se ejecutan las principales operaciones de rotación.

![Principal Funtion SPLAY](https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/SPLAY%20(principal).PNG)

#### d.1.4 BTree
Estructura de datos de árbol autoequilibrada que mantiene los datos ordenados y permite búsquedas, acceso secuencial, inserciones y eliminaciones en tiempo logarítmico . El árbol B generaliza el árbol de búsqueda binaria , permitiendo nodos con más de dos hijos.

Ventajas:
*Las operaciones se realizan con mayor rapidez 
*Minimizan las operaciones en el Disco

Desventajas:
* Es complejo de implementar

El árbol B presenta distintas características en cuanto al orden y la cantidad de datos que se almacenan en sus hojas. El siguiente código permite insertar un elemento en una hoja cuando esta se encuentra vacía, misma es utilizada para realizar algunas operaciones de inserción.

![InsertNonFull](https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/BTree(InsertNonFull).PNG)

### d.2 Pygame
Pygame es un conjunto de módulos de Python, que permite la creación de videojuegos en dos dimensiones de una manera sencilla. Orientado al manejo de sprites, y se puede prototipar y desarrollar rápidamente. También se puede utilizar para crear programas multimedia o interfaces gráficas de usuario. Algunas implementaciones de pygame en este proyecto fueron:

#### d.2.1 Sprites
Un sprite es la posibilidad de generar una imagen y agregarla al código. En esta ocasión, los sprites se utilizaron para los personajes y las plataformas. 
##### Personajes
Las imágenes que se utilizaron para la implementación de los personajes son las siguientes:

[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/src/main/python/Interface/Player1.png]]
[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/src/main/python/Interface/Player2.png]]


##### Plataformas
Para las plataformas, se utiliza una sola imagen repartida por el escenario, la cual es la siguiente:
[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/src/main/python/Interface/Plataforma.png]]

#### d.2.2 Rects
Pygame utiliza los objetos Rects para manipular y almacenar áreas rectangulares. Estas se pueden crear con la combinación con valores como top, bottom, width o height. Las Rects se le asignó a los sprites para modificar las dimensiones, las coordenadas y detectar las colisiones de los sprites, como se muestra a continuación:

[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/Ejemplo%20de%20cambio%20de%20dimensiones.PNG]]
[[https://github.com/LuisDiego10/Build-A-Tree-/blob/main/Wiki/Ejemplo%20de%20cambio%20en%20rects.PNG]]