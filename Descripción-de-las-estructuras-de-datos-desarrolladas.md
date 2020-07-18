# Estructuras de datos jerárquicas
A continuación se encuentra la descripción de las estructuras de datos implementadas en el proyectos, se analizará cada uno de los casos  respondiendo a las siguientes preguntas, ¿qué es?, ¿porque la implementamos?, ¿cómo la implementamos?

***

# Árbol Binario de Búsqueda

***
### ¿Qué es?
Un árbol binario de búsqueda(ABB) es una estructura de datos donde cada nodo tiene máximo dos hijos: el de la izquierda (que es menor que el padre) y el de la derecha (mayor que el padre). Los demás árboles son variaciones de este, con diferentes propiedades adicionales que acomodan al árbol en maneras particulares. Este no tiene ninguna condición de ordenamiento. Por lo cual pueden darse situaciones de desequilibrio por el posicionamiento de los valores del árbol.

### ¿Porqué la implementamos?
Para la gestión de usuarios es necesario encontrar una forma más eficiente para encontrar a los usuarios y retornarlos

### ¿Cómo lo implementamos?
Primeramente hay que definir que se crearon los datos que componen al árbol, sus nodos, se crearon los Nodos binarios de búsqueda, estos poseen una sección que contiene un elemento y también tiene dos espacios para otros nodos.

Inicialmente se planeó el uso de árbol para elementos genéricos, pero debido a problemas en la implementación se limitó su uso a Usuarios únicamente,
el árbol empieza por asignar una raíz si esta se encuentra vacía, y posteriormente ingresa valores desde un JSONArray comparando si este valor es mayor o 
 menor al contenido por la raíz, de ser mayor, irá al hijo derecho y si no existe lo crea, de igual manera realiza lo mismo si es menor. Implementamos dos tipos de árboles binarios, uno ordenado según el nombre de los usuarios y otro según su ID (número de identificación único)

Véase en el método insert:

       int comparacion = elemento.compareTo((Usuario) nodo.getElemento(),porID); //porID es un boleano que indica si la busqueda será por ID o por nombre

            if (comparacion < 0) //si el producto de la comparación es menor que cero quiere decir que es menor
                {
                    nodo.setNodoIzquierdo(insert(elemento, nodo.getNodoIzquierdo(),porID));}
            else if (comparacion > 0) //si es mayor que cero quiere decir que el valor es mayor, por lo tanto irá al nodo derecho
                {
                    nodo.setNodoDerecho(insert(elemento, nodo.getNodoDerecho(),porID));}
`

(Basado en las presentaciones vistas en clase)


***
# Árbol AVL
***
### ¿Qué es?
Un árbol binario de búsqueda es el que se balancea según el ingreso de sus nuevos nodos, lo que le da la cualidad de siempre estar balanceado, lo que significa que sus nodos hoja (nodos  sin hijos) solo pueden estar a un nivel de diferencia  máximo (por ejemplo, si la altura del árbol es 6, solo pueden haber nodos hoja en los niveles 5 y 6).


### ¿Porqué la implementamos?

Para la gestión de las recetas, este árbol es mucho más eficiente a la hora de realizar búsquedas

### ¿Cómo lo implementamos?
Este árbol al agregar o eliminar una receta del árbol, revisa el factor de balance de cada nodo que recorre hasta llegar al lugar que corresponda. El factor de balance se obtiene al obtener la diferencia de la profundidad del nodo derecho y el nodo izquierdo del nodo. Si la diferencia está fuera del rango [-1, 1] significa que se requiere hacer una rotación derecha (si es menor que -1) o izquierda (si es mayor que 1).



```
  private int factorBalance(NodoAVL<T> nodo) 

    {
        int L = getProfundidad(nodo.getNodoIzquierdo());  //nodo izquierdo

        int R = getProfundidad(nodo.getNodoDerecho());  //nodo derecho

        if (L - R >= 2)     si (izquierdo menos derecho es mayor o igual que dos) el factor de balance es de menos 1

            return -1;

        else if (L - R <= -2)  si es menor que dos el factor de balance es 1

            return 1;

        return 0;
    }

```

[Referencia](https://gist.github.com/antonio081014/5939018)

***

# Árbol Splay

***

### ¿Qué es?
Un árbol binario de búsqueda es el que utiliza el principio de localidad, lo que significa que hace que el último nodo que fue accesado pase a ser la raíz, ya sea en una inserción, eliminación o búsqueda de un nodo.

### ¿Por qué lo implementamos?
Para el acceso de las empresas se requiere saber cuales son las más visitadas para así facilitar la búsqueda de esa información

### ¿Cómo lo implementamos?
Siempre que se agrega una nueva empresa se realiza el método splay para que el valor agregado pase a ser la nueva raíz. El método splay realiza una serie de movimientos zig, zig-zag, o zig-zag (que básicamente son como las rotaciones del árbol AVL), hasta que este valor agregado pase a ser la nueva raíz

Ejemplo de inserción:
```
    public boolean insert(T element) {
        if (raiz == null) {
            raiz = new NodoArbolBusqueda<T>(element);
            return true;
        }
        splay(element);

        final int comparacion = element.compareTo(raiz.getElemento());
        if (comparacion == 0) {
            return false;
        }

        NodoArbolBusqueda<T> nodoNuevo = new NodoArbolBusqueda<T>(element);
        if (comparacion < 0) {
            nodoNuevo.setNodoIzquierdo(raiz.getNodoIzquierdo());
            nodoNuevo.setNodoDerecho(raiz);
            raiz.setNodoIzquierdo(null);
        } else {
            nodoNuevo.setNodoDerecho(raiz.getNodoDerecho());
            nodoNuevo.setNodoIzquierdo(raiz);
            raiz.setNodoDerecho(null);
        }
        raiz = nodoNuevo;
        return true;
    }
```
Versión simplificada de splay (rotación derecha):
```
    private void splay(T element) {
        while(true) {
                if (element.compareTo(nuevaRaiz.getNodoIzquierdo().getElemento()) < 0) {
                    temp = nuevaRaiz.getNodoIzquierdo();
                    nuevaRaiz.setNodoIzquierdo(temp.getNodoDerecho());
                    temp.setNodoDerecho(nuevaRaiz);
                    nuevaRaiz = temp;
                    if (nuevaRaiz.getNodoIzquierdo() == null) {
                        break;
                    }
                }

        }
        hijoIzquierdo.setNodoDerecho(nuevaRaiz.getNodoIzquierdo());
        hijoDerecho.setNodoIzquierdo(nuevaRaiz.getNodoDerecho());
        nuevaRaiz.setNodoIzquierdo(aux.getNodoDerecho());
        nuevaRaiz.setNodoDerecho(aux.getNodoIzquierdo());
        raiz = nuevaRaiz;
    }
```

[Referencia](https://github.com/cpdomina/SplayTree/blob/master/core/src/net/cpdomina/splaytree/SplayTree.java)