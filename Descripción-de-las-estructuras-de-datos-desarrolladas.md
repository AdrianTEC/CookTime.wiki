# Estructuras de datos jerárquicas
A continuación se encuentra la descripción de las estructuras de datos implementadas en el proyectos, se analizará cada uno de los casos  respondiendo a las siguientes preguntas, ¿qué es?, ¿porque la implementamos?, ¿cómo la implementamos?

***

# Árbol Binario de Búsqueda

***
## ¿Qué es?
Un árbol binario de búsqueda(ABB) es una estructura de datos donde cada nodo tiene máximo dos hijos: el de la izquierda (que es menor que el padre) y el de la derecha (mayor que el padre). Los demás árboles son variaciones de este, con diferentes propiedades adicionales que acomodan al árbol en maneras particulares. Este no tiene ninguna condición de ordenamiento. Por lo cual pueden darse situaciones de desequilibrio por el posicionamiento de los valores del árbol.

##¿Porqué la implementamos?
Para la gestión de usuarios es necesario encontrar una forma más eficiente para encontrar a los usuarios y retornarlos

##¿Cómo lo implementamos?
Primeramente hay que definir que se crearon los datos que componen al árbol, sus nodos, se crearon los Nodos binarios de búsqueda, estos poseen una sección que contiene un elemento y también tiene dos espacios para otros nodos.

Inicialmente se planeó el uso de árbol para elementos genéricos, pero debido a problemas en la implementación se limitó su uso a Usuarios únicamente,
el árbol empieza por asignar una raíz si esta se encuentra vacía, y posteriormente ingresa valores desde un JSONArray comparando si este valor es mayor o 
 menor al contenido por la raíz, de ser mayor, irá al hijo derecho y si no existe lo crea, de igual manera realiza lo mismo si es menor. Implementamos dos tipos de árboles binarios, uno ordenado según el nombre de los usuarios y otro según su ID (número de identificación único)



`private NodoArbolBusqueda<T> insert(Usuario elemento, NodoArbolBusqueda<T> nodo,boolean porID) {
        if (nodo == null) {
            return new NodoArbolBusqueda<T>((T) elemento);}
        if(!porID)
        {   int comparacion = elemento.compareTo((Usuario) nodo.getElemento(),porID);
            if (comparacion < 0)
                {
                    nodo.setNodoIzquierdo(insert(elemento, nodo.getNodoIzquierdo(),porID));}
            else if (comparacion > 0)
                {
                    nodo.setNodoDerecho(insert(elemento, nodo.getNodoDerecho(),porID));}
        }
        else
            {       int comp=Integer.parseInt(  ((Usuario)nodo.getElemento()).getId()    );
                if(Integer.parseInt(elemento.getId())>comp )
                    {
                        nodo.setNodoDerecho(insert(elemento, nodo.getNodoDerecho(),porID));}
                else {
                    nodo.setNodoIzquierdo(insert(elemento, nodo.getNodoIzquierdo(),porID));}}`

***
## Árbol AVL
***
Árbol binario de búsqueda que siempre está balanceado, lo que significa que sus nodos hoja (nodos  sin hijos) solo pueden estar a un nivel de diferencia (por ejemplo, si la altura del árbol es 6, solo pueden haber nodos hoja en los niveles 5 y 6).

Al agregar o eliminar un nodo del árbol, revisa el factor de balance de cada nodo que recorre hasta llegar al lugar que corresponda. El factor de balance se obtiene al obtener la diferencia de la profundidad del nodo derecho y el nodo izquierdo del nodo. Si la diferencia está fuera del rango [-1, 1] significa que se requiere hacer una rotación derecha (si es menor que -1) o izquierda (si es mayor que 1).

## Árbol Splay

Árbol binario de búsqueda que utiliza el principio de localidad, lo que significa que hace que el último nodo que fue accesado pase a ser la raíz, ya sea en una inserción, eliminación o búsqueda de un nodo.


