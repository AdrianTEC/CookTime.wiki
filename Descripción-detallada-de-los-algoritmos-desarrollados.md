A continuación se muestra la descripción de los algoritmos utilizados para la solución del proyecto

***

El sistema de cliente y servidor fue implementado por medio de la arquitectura REST Api, un rest api es un estilo de arquitectura de software para sistemas de web.

***

### ¿Cómo se implementó?

***

***
## Sistema cliente servidor por medio de REST API
***

En dos partes, la fundamental que es el servidor, capaz de recibir peticiones, por medio de los métodos HTTP (get, post, put) y el cliente capaz de enviar estas solicitudes con parámetros e información, el módulo del servidor está diseñada en el lenguaje de programación Java, y el cliente en c#.
El servidor está sostenido por un servidor local de APACHE TOMCAT lo cual permite que el usuario se pueda conectar al servidor por medio de una URL

![](https://github.com/AdrianTEC/CookTime/blob/master/diaggg.png)
Figura 1: diagrama de implementación del Rest API

El algoritmo de consulta es el siguiente: dígase que el usuario quiere consultar al servidor por la información de una receta, usuario, empresa, entre otros, el usuario creará una entidad capaz de manejar conexiones HTTP (webClient, HTTPClient, ect), el usuario procede a introducir la información correspondiente, es decir parámetros de la petición, o el contenido que quiere publicar, la entidad anteriormente mencionada envía esa solicitud a una URL en específico, esto es posible ya que se utiliza un servidor local de APACHE TOMCAT que permite hospedar el servidor con sus servlets en un WEB server, cuando esta solicitud llega al servidor, este administra quién se encargará de manejar dicha petición, esto lo decide por medio del mapeo de url, (véase como un código postal), estos son los agregados /users, /recipes, /profiles, con dicha anotación el servidor administra a qué servlet en específico le tocará la tarea.

``
@WebServlet("/users")    Ejemplo del maeado, así se indica a donde irán las peticiones asignadas a /users
public class UsersServlet extends HttpServlet {...  Hereda de HTTPServlet  ``

Las tareas están denominadas por los verbos HTTP que son, entre mucho más: Get, Post, Put, la llamada  a los métodos get usualmente es para pedir alguna información en específico, los post, para agregar algo nuevo, los put pueden servir tanto para agregar nueva información como para remplazar ya existente.   Una vez el servlet haya cumplido su tarea, si la petición incluye retornar algo, le pide a AlmacenDeEstructuras la cual es una clase que **aplica el patrón de diseño singleton** por el árbol que contiene dicha información para posteriormente pasarle las indicaciones de la consulta para que este le retorne finalmente un archivo JSON




   ``
 protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws IOException  //acá llegan las peticiones GET

        {
           if(req.getParameter("Nombre")!=null)          //accede a parámetro de la petición//

            {                                             //en este caso se pide por un usuario en específico
                resp.getWriter().write(AlmacenDeEstructuras.getUsers().lookForSome(req.getParameter("Nombre"), 15).toJSONString()); //escribe respuesta
            }

           else

                {
                    GeneralServlet x= new GeneralServlet();        //en este caso pide por todos los usuarios, entonces general servlet es capaz de 
                                                                    //retornarle facilmente todo el JSONArray
                    x.getting(getServletContext(),req,resp,"Users");
                }


        }``







***
## Recomendaciones
***

Como se debían realizar recomendaciones por una búsqueda se tenían que contemplar las enormes posibilidades de relación entre la búsqueda y los items buscados, por lo tanto se ideó un algoritmo de búsqueda que permite retornar de uno a muchos usuarios o recetas que tengan relación con la búsqueda.
El algoritmo funciona de la siguiente manera, se empieza en la raíz del árbol y se recorre realizando comparaciones normales hasta encontrar a un item que tenga relación con lo buscado, si es que lo hay, cuando por fin lo encuentra lo agrega a la respuesta (JSONArray) y pregunta a sus hijos, ¿ustedes contienen esto? (el objeto a buscar) si es así, llama por recursividad de pila a analizar los nodos siguientes.



![](https://github.com/AdrianTEC/CookTime/blob/master/dia2g.png)
Figura 2: Representación gráfica de algoritmo de recomendación

Precisamente por el esquema exponencial que tiene la amplificación de cantidad de nodos por seguridad ocupa un limitante, de otro modo el número de llamadas recursivas en el caso de un ABB de miles de usuarios balanceado correctamente sería el siguiente 4,8,16,32,64,128,256,512,102, siguiendo el orden 2 elevado a la x al punto donde la cantidad de llamadas recursivas es insostenible 
A continuación se presenta un fragmento del código



````````
   private JSONArray lookForSome(String thing, NodoArbolBusqueda puntero,int cantidad,JSONArray respuesta){

            if(cantidad>0)
                {
                    //si contiene lo que busco, o es igual, o tiene la primera letra....
                    if (((Usuario) puntero.getElemento()).getNombre().equals(thing) || ((Usuario) 
                         puntero.getElemento()).getNombreCompleto().contains(thing) )
                           cantidad-=1;//lo añado a mi respuesta
                            respuesta.add(new JSONManager(AlmacenDeEstructuras.getContexto()).convertToJSON(puntero.getElemento()));}

                    //si estoy en un nodo que no contiene lo que busco

                    else
                        {int comparacion= thing.compareTo(((Usuario) puntero.getElemento()).getNombreCompleto());
                            NodoArbolBusqueda newPuntero=puntero;              //COMPARO PARA DECIDIR PORQUÉ NODO ME IRÉ
                            if(comparacion>1)
                                {   if(puntero.getNodoDerecho()!=null){
                                    newPuntero= puntero.getNodoDerecho();}
                                }
                            else
                                {
                                    if(puntero.getNodoIzquierdo()!=null){
                                        newPuntero=puntero.getNodoIzquierdo();}
                                }
                            if(puntero!=null&&puntero!=newPuntero){
                            return lookForSome(thing,newPuntero,cantidad,respuesta);}
                            else {return respuesta;}


                        }



````````




***
## Visualización de contenidos
***



***
## Guardado de información
***
Para poder guardar la información agregada, el servidor de TOMCAT guarda un compilado de un archivo.JSON que sirve para almacenar toda la información que necesitamos, cuando se realiza una inserción, o un eliminado en algún árbol inmediatamente se procede a guardarlo en el documento para que la próxima vez que se reinicie el servidor, esa información se pueda acceder, el documento contiene una serie de JSONarrays, que contienen desde usuarios, recetas o compañías, entre otras entonces, si se quiere agregar un usuario nuevo por ejemplo, el cambio debe hacerse en el árbol correspondiente, y luego una clase especializada llamada JSONManager es instanciada para recuperar el archivo.JSON, y poder editar los arrays que lo conforman.

Cuando se quiere crear un usuario nuevo por ejemplo solamente el correo, contraseña nombre y apellidos son necesarios, pero un Usuario requiere de un perfil, id, y otras cosas, entonces para automatizar el agregado de estos componentes al JSON, se convierten los parámetros adquiridos del método POST (los cuales contienen los parámetros especificados en la línea anterior) a un objeto de la clase Usuario, al hacer esto se generan inmediatamente los atributos faltantes, entonces por último se devuelve el usuario creado a su forma de JSON gracias al método ConverToJSON() de JSONManager, y se agregan al array, por último se salva el documento formando un JSONObject  conformado por todos sus arrays y escribiendo sobre el texto.


````

              JSONParser parser = new JSONParser();
                JSONObject newJson= (JSONObject) parser.parse(String.valueOf(parametrosLeidos));

                //verifico que usuario tiene lo minimo para ingresar

                if(newJson.get("nombre") != null && newJson.get("contrasena")!=null &&newJson.get("edad")!=null && newJson.get("correo")!=null&& newJson.get("apellido1")!=null&&newJson.get("apellido2")!=null)
                    {   //Creo un nuevo usuario

                        Usuario nuevoUsuario= new Usuario(newJson);  //se crea un usuario a partir de la info brindada
                        AlmacenDeEstructuras.getUsers().insert( nuevoUsuario,false);  //se añade al ABB

                        //Agrego esos JSON al JSONFILE
                        manager.addToArray("Users",newJson);   //se pide el array "Users" y se le inserta el newJSON
                        manager.saveJSONfile();


***

    public void saveJSONfile()
        {
            try {
                FileWriter escritor= new FileWriter(datafile);
                escritor.write(jsonObject.toJSONString());
                escritor.flush();
                escritor.close();
            }catch (Exception ignored){}

        }


````






***


***
## Cliente
***
Cuando la aplicación inicia y se ingresa a la sección donde se encuentran el newsfeed y la visualización del perfil, la aplicación debe hacer la solicitud de un Json donde se encuentran los datos que se necesitan (las recetas, por ejemplo, en la newsfeed), finalmente la aplicacion se encarga de añadirlos a una lista y el Xamarin ya estaría configurado para que muestre esa lista como items que son objetos a los que se puede ingresar para conocer más detalles sobre cada una de las recetas, lo mismo ocurriría con la pestaña de perfil, solicita a el usuario su perfil para así poder ingresar a datos como su foto de perfil, luego la misma función de encarga de cargar la foto y el resto de la información que aparece en esta pestaña.
