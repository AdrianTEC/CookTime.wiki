# Estructuras de datos jerárquicas

## Árbol Binario de Búsqueda

Cada nodo en este árbol tiene máximo dos hijos: el de la izquierda (que es menor que el padre) y el de la derecha (mayor que el padre). Los demás árboles son variaciones de este con diferentes propiedades adicionales que acomodan al árbol en maneras particulares. Este no tiene ninguna condición de ordenamiento.

## Árbol AVL

Árbol binario de búsqueda que siempre está balanceado, lo que significa que sus nodos hoja (nodos  sin hijos) solo pueden estar a un nivel de diferencia (por ejemplo, si la altura del árbol es 6, solo pueden haber nodos hoja en los niveles 5 y 6).

Al agregar o eliminar un nodo del árbol, revisa el factor de balance de cada nodo que recorre hasta llegar al lugar que corresponda. El factor de balance se obtiene al obtener la diferencia de la profundidad del nodo derecho y el nodo izquierdo del nodo. Si la diferencia está fuera del rango [-1, 1] significa que se requiere hacer una rotación derecha (si es menor que -1) o izquierda (si es mayor que 1).

## Árbol Splay

Árbol binario de búsqueda que utiliza el principio de localidad, lo que significa que hace que el último nodo que fue accesado pase a ser la raíz, ya sea en una inserción, eliminación o búsqueda de un nodo.

# Estructuras de datos lineales

## Lista Simple

La única estructura de datos lineal que se utiliza en el proyecto. Guarda una serie de elementos en nodos, con cada nodo guardando una referencia hacia el siguiente.
