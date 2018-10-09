Se requiere desarrollar un juego side scroller. El jugador maneja a un caballero medieval montado en un grifo que vuela durante todo el juego y este se puede mover hacia cualquier dirección, pero el juego avanza únicamente hacia la derecha. El grifo escupe fuego que se utiliza para atacar a los enemigos.

Los enemigos son oleadas de dragones pequeños que lanzan fuego hacia la izquierda tratando de derribar al caballero y estos avanzan hacia la izquierda. Si más de 3 dragones logran esquivar al caballero, el jugador pierde la partida.

Los dragones tienen diferentes características. Es posible darle click a un dragón y ver en una esquina, sus características:
* Nombre
* Velocidad de recarga de fuego
* Edad
* Resistencia
* Clase (comandante, capitán o infantería)
* Padre

 La oleada inicial empieza con 100 dragones y cada nivel aumenta la oleada anterior en 20%.

Cuando el jugador derriba a un dragón, la oleada cambia de alineación:
1. Inicialmente aparecen en completo desorden
2. Selection sort según edad
3. Insertion sort por velocidad
4. Quick Sort por edad
5. Arbol binario por familias. Visualmente se debe ver la alineación de los dragones como un árbol. Si el padre de uno o más dragones mueren, se les busca un reemplazo.
6. Árbol AVL por edades

Cuando se llega a la última alineación, se reinicia a la alineación por selection sort.

Cuando se aplica la alineación se debe ver de forma animada el proceso de ordenamiento y acomodo en pantalla e indicar la alineación actual.

En todo momento, el jugador puede ver un árbol B con todos los dragones de la oleada ordenado
por nombre y este se mantiene actualizado

El juego es cliente servidor. El único propósito del servidor es generar y ordenar las oleadas. El servidor provee un REST API que se ejecuta en WebSphere Application Server Liberty.

El juego tiene un log de eventos que muestra todo lo que está ocurriendo. De igual forma el server
tiene un log de eventos (en la consola del server) que muestra todos los ordenamientos resultantes
y toda la actividad del mismo.

