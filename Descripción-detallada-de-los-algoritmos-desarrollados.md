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

![](https://github.com/AdrianTEC/CookTime/blob/master/diag.png)
Figura 1: diagrama de implementación del Rest API

El algoritmo de consulta es el siguiente: dígase que el usuario quiere consultar al servidor por la información de una receta, usuario, empresa, entre otros, el usuario creará una entidad capaz de manejar conexiones HTTP (webClient, HTTPClient, ect), el usuario procede a introducir la información correspondiente, es decir parámetros de la petición, o el contenido que quiere publicar, la entidad anteriormente mencionada envía esa solicitud a una URL en específico, esto es posible ya que se utiliza un servidor local de APACHE TOMCAT que permite hospedar el servidor con sus servlets en un WEB server, cuando esta solicitud llega al servidor, este administra quién se encargará de manejar dicha petición, esto lo decide por medio del mapeo de url, (véase como un código postal), estos son los agregados /users, /recipes, /profiles, con dicha anotación el servidor administra a qué servlet en específico le tocará la tarea.

``
@WebServlet("/users")    Ejemplo del maeado, así se indica a donde irán las peticiones asignadas a /users
public class UsersServlet extends HttpServlet {...  Hereda de HTTPServlet  ``

Las tareas están denominadas por los verbos HTTP que son, entre mucho más: Get, Post, Put, la llamada  a los métodos get usualmente es para pedir alguna información en específico, los post, para agregar algo nuevo, los put pueden servir tanto para agregar nueva información como para remplazar ya existente.   Una vez el servlet haya cumplido su tarea, si la petición incluye retornar algo, le pide a AlmacenDeEstructuras la cual es una clase que **aplica el patrón de diseño singleton** por el árbol que contiene dicha información para posteriormente pasarle las indicaciones de la consulta para que este le retorne finalmente un archivo JSON


````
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


        }




````


***
## Recomendaciones
***





***
## Visualización de contenidos
***



***
## Guardado de información
***





***
