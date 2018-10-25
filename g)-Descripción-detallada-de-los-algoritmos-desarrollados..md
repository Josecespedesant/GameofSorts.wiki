## Archivos XML
Para crearlos primero se instancian Dragones y se van posicionando en un arreglo. Luego se serializa el contenido del arreglo utilizando el metodo "serializarOleada()" de la clase "WaveXML"; este metodo recibe como parámetro un objeto de tipo Document que se utiliza para generar un elemento XML que lo represente y se almacena en memoria.
Se crea un archivo; con un DOMSource y un StreamResult como parametros en un metodo de la clase transformer, toma el xml en memoria y lo pasa al archivo creado.

Para instanciar los dragones a partir de un xml se usan dos metodos, uno que recibe un parámetro de tipo Node del cual se obtienen atributos para instanciar a un solo dragon; en el otro método se instancia cada dragon de acuerdo a los datos del xml y los agrega a un array 

## Algoritmos de ordenamiento
Son los métodos de ordenamiento comunes adaptados para comparar características como la edad y la velocidad para ordenarlos  
con base en esos datos.

