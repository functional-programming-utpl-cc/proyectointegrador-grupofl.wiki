# Documentación
Para el desarrollo del proyecto se debe utilizar el entorno [IntelliJ](https://www.jetbrains.com/es-es/idea/) y el lenguaje de programación [Scala](https://www.scala-lang.org/), que se utilizó en la materia de Programación Funcional y Reactiva. En lo que respecta a las visualizaciones se crearán páginas html utilizando [WebStrom](https://www.jetbrains.com/es-es/webstorm/), el cual es un entorno para JavaScript y html, pues permite levantar un servidor; y las gráficas estadísticas las realizaremos con [Vega-Lite](https://vega.github.io/vega-lite/), que es una gramática de alto nivel para gráficos interactivos.

El tratamiento de los datos se realizará utilizando una librería propia de Scala que es Kantan.
Para ya empezar a trabajar con esta librería, realizamos los importes convenientes de [Kantan](https://nrinaudo.github.io/kantan.csv/) y se ubicarán en el archivo con la extensión “.sbt” del proyecto las cuales nos permitirán el análisis y manejo de nuestro csv; en este archivo igualmente debemos realizar la importación:
```scala
 libraryDependencies += "com.lihaoyi" %% "upickle" % "0.9.0"
```
la cual es una biblioteca ligera de serialización JSON, que nos permitirá entender y analizar este formato de archivos.

Junto a estas importaciones, en la pestaña del proyecto también se debe hacer las importaciones de Kantan para poder trabajar con él, las cuales son:
+ kantan.csv._
+ kantan.csv.ops._ 
+ kantan.csv.generic._
+ kantan.csv.java8.localDateDecoder. 

Además, para realizar todos los procesos requeridos en este proyecto, es necesario hacer uso de varias librerías extra, las cuales serán: 
```scala
scala.util.{Try,Success, Failure}, 
```
El cuál permitirá realizar el manejo de excepciones gracias al operador Try
```scala
java.io.File
```
El cuál permitirá la lectura de archivos externos
```scala
java.time.localDateTime
```
El cuál permitirá trabajar con un tipo de dato especial para las fechas, siendo muy conveniente para el proyecto
```scala
java.time.format.DateTimeFormatter
```
El cuál permitirá definir un formato de tipo localDateTime. 

## Tratamiento del dataset
Al haber realizado las importaciones podemos generar una estructura de datos desde el dataset que se asignó. Se realizará lo siguiente:
* Guardamos la dirección del archivo local en el valor “path2DataFile” como una cadena de texto para utilizarla más adelante
```scala
val path2DataFile = "C:\\Users\\Usuario\\Documentos\\ods_1_3.csv"
```
* Definimos, gracias a las importaciones, un formato de dato que más adelante utilizaremos, y así poder trabajar con una estructura más simple de manejar. Esta consta de los atributos: día del mes que tendrá 2 dígitos, el número del mes, que igual poseerá 2 dígitos, el año que tendrá 4 dígitos; seguida estará la hora con un formato de horas, minutos y segundos, separados por dos puntos “:” y cada parámetro con 2 dígitos. Esta estructura la llamaremos formatDateTime
```scala
val formatDateTime = DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm:ss")
```
* Definimos nuestro case clase Tweet, el cual cada atributo será una de las columnas del dataset, y los valores serán los datos de estas. Por conveniencia la mayoría definimos como tipo de dato String, excepto “time” que será del tipo localDateTime y “userFollowersCount” y “userFriendsCount” que sean tipo Double.
```scala
case class Tweet(
                  idStr: String,
                  fromUser: String,
                  text: String,
                  createdAt: String,
                  time: LocalDateTime,
                  geoCoordinates: String,
                  userLang: String,
                  inReply2UserId: String,
                  inReply2ScreenName: String,
                  fromUserId: String,
                  inReply2StatusId: String,
                  source: String,
                  profileImageURL: String,
                  userFollowersCount: Double,
                  userFriendsCount: Double,
                  userLocation: String,
                  statusURL: String,
                  entitiesStr: String
                )
```
* Luego le codificaremos el formato que definimos en “formatDateTime” en el tipo de dato “LocalDateTime”.
```scala
implicit val decoder : CellDecoder[LocalDateTime] = localDateTimeDecoder(formatDateTime)
```
* En la siguiente línea del código leemos el archivo, en el que se nos generará una estructura con objetos de tipo Tweet como lo definimos, que estará dentro de un Right en caso de no presentar errores con los tipos de datos.
```scala
val dataSource = new File(path2DataFile).readCsv[List, Tweet](rfc.withHeader)
```
* Al final creamos un valor que tendrá una estructura de todos los datos que sean Right, los cuales los obtendremos aplicando un “map” a la estructura creada en la anterior línea, aplicándole un case para extraer solamente los datos de tipo Right.
```scala
val values = dataSource.collect({ case Right(tweet) => tweet }).toList
```
## Desarrollo de los resultados esperados
Al tener ya una estructura de datos sin errores almacenados en nuestro valor “values”, podemos proceder a obtener los resultados esperados utilizando los conocimientos adquiridos en la materia, aplicándolos a nuestro valor values.

**1.	Número de Tweets y ReTweets por día.**

Empezamos filtrando los datos que son solamente retweets, esto lo hacemos ocupando el método  ```.filter ``` 
y bajo la premisa de que todos los retweets empiezan su texto con “RT”, por lo que la condición será usando el método ```.startsWith()``` en el texto. Almacenando estas sentencias en un valor  nuestro código seria así: 
```scala
 val activeDayRetweet = values.filter(tweet => tweet.text.startsWith("RT"))
```
Ahora procedemos a aplicar un método ```.map ```, extrayendo solamente los datos del atributo “time” y el número del día que fue realizado cada Retweet, esto lo podemos hacer gracias a la estructura que definimos para “time”, pues uno de los parámetros era “dd” que representa el día del mes, y se lo puede extraer con el método ```.getDayOfMonth```. Quedando esta parte de la sentencia de la siguiente manera: 
 ```scala
 .map(tweet => tweet.getDayOfMonth)
```
Luego pasamos a agrupar a todos los datos que estén repetidos, pues esto nos indicara el número de Retweets que fueron hechos el mismo día, esto lo realizaremos por medio del método ```.groupBy()```el cual los agrupara a cada uno de los valores que sean idénticos y nos da una estructura de tipo Mapa en el cual la clave será el elemento que se repite, y el valor será una lista con cada uno de los elementos repetidos. Para contar cuantos Retweets hubo cada día simplemente debemos obtener el tamaño del valor de cada elemento del Mapa, que lo realizaremos con un ```.map``` por medio de un case, conservando el nombre de la clave y obteniendo el tamaño del valor de cada clave, lo cual lo haremos aplicando un método “length” a cada uno de los valores. 
```scala
 .groupBy(identity).map({case(k, v) => (k, v.length)})
```
Llegado a este punto ya tenemos los resultados deseados, que uniendo todas las sentencias quedaría así:
```scala
 val activeDayRetweet = values.filter(tweet => tweet.text.startsWith("RT")).map(tweet => tweet.time.
    getDayOfMonth).groupBy(identity).map({case(k, v) => (k, v.length)})
```
Teniendo ya este valor procedemos a generar un archivo temporal para realizar las visualizaciones:
* Primero gracias a la librería “java.io.File”, crearemos un archivo temporal mediante la función “createTempFile”, al cual le enviamos como parámetros el nombre que tendrá el archivo y su extensión.
```scala
 val outactiveDayRetweet = java.io.File.createTempFile("activedayRetweet.csv", "csv")
```
* Luego a este archivo le definiremos su contenido, el cual será de tuplas de 2 elementos tipo “Int” y tendrá los encabezados “Day” y “Count Re Tweet”
```scala
 val writerDayRetweet = outactiveDayRetweet.asCsvWriter[(Int, Int)](rfc.withHeader("Day", "Count ReTweet") )
```
* Finalmentesubiremos los datos de nuestro valor “activeDayRetweet” y al subirse cada uno de ellos cerraremos la escritura de nuestro archivo.
```scala
 activeDayRetweet.foreach(writerDayRetweet.write(_) )
 writerDayRetweet.close()
```
A partir de este archivo y utilizando Vega Lite procedemos a crear la pagina HTML en WebStorm, para ello definimos nuestro gráfico cuyos datos serán los del archivo, cuya ubicación le asignaremos a "url"
```html
 data : {
                        "url" : "data / activedayRetweet.csv"
                    }
```
A continuación definimos las proporciones que tendrá nuestro gráfico en ancho y largo, además el tipo de gráfico que sera de barra("bar")
```html
                    "width": 930,
                    "height": 650,
                    mark: 'bar',
```
Ahora procedemos a colocara las configuraciones de nuestro gráfico, es decir lo que colocaremos en las abscisas y las ordenadas. Donde **field** es el nombre de la cabecera, **type** el tipo de dato y **title** el titulo que se mostrara en la gráfica.
```html
      encoding: {
                        x: {
                            field: 'Day',
                            type: 'quantitative',
                            title: 'Dia',
                        },
                        y: {
                            field: 'Count ReTweet',
                            type: 'quantitative',
                            title: 'nro Retweet'
                        }
```

 La visualización que se genera a partir del código anterior será:
![Re Tweets por día](https://github.com/functional-programming-utpl-cc/proyectointegrador-grupofl/blob/master/img_vis/retweetdia.png)
De la misma manera, utilizando las mismas sentencias determinamos los tweets por día, con la única diferencia en el ```.filter```, que será reemplazado por un ```.filterNot```, para que nos deje con todos los tweets originales, es decir, que no inician su texto con “RT”.
```scala
 val activeDaystweet = values.filterNot(tweet => tweet.text.startsWith("RT")).map(tweet => tweet.time
    .getDayOfMonth).groupBy(identity).map({case(k, v) => (k, v.length)})
```
Así mismo crearemos un archivo temporal con estos datos obtenidos, simplemente cambiando el nombre del archivo y de los encabezados.
```scala
 val outactiveDaystweet = java.io.File.createTempFile("activedaytweet.csv", "csv")
 val writerActiveDaystweet = outactiveDaystweet.asCsvWriter[(Int, Int)](rfc.withHeader("Day", "Count Tweet") )
 activeDaystweet.foreach(writerActiveDaystweet.write(_) )
 writerActiveDaystweet.close()
```
Las sentencias que se usan para presentar este gráfico serán las mismas, pero con la diferencia que se debe cambiar la ubicación del archivo , las cabeceras, el tipo y titulo. 
La visualización de estos datos será:
![Tweets por día](https://github.com/functional-programming-utpl-cc/proyectointegrador-grupofl/blob/master/img_vis/tweetdia.png)
**2.	Número de Tweets y ReTweets por hora**

Se procede de la misma manera que en el enunciado anterior(Número de Tweets y ReTweets por día), con la diferencia de que la condicion del método ```.map``` se extraerá  el dato de la hora, en vez del día, es decir, se reemplazara el método ```.getDayOfMonth``` por ```.getHour```. Cuyas sentencias tanto para Tweet y Re Tweet queadrían así:

Tweet
```scala
 val countHoursTw = values.filterNot(tw => tw.text.startsWith("RT")).map(tweet => tweet.time.getHour).groupBy(identity)
    .map({case(k, v) => (k, v.length)})
```
Re Tweet
```scala
 val countHoursRtw = values.filter(tweet => tweet.text.startsWith("RT")).map(tweet => tweet.time.getHour).
    groupBy(identity).map({case(k, v) => (k, v.length)})
```
Así mismo debemos crear los archivos temporales tanto para Tweets como Re Tweets como vimos en el caso anterior:

Tweet
```scala
 val outCountHoursTw = java.io.File.createTempFile("countHoursTweet.csv", "csv")
 val writeCountHoursTw = outCountHoursTw.asCsvWriter[(Int, Int)](rfc.withHeader("Hour", "Count Tweet") )
 countHoursTw.foreach(writeCountHoursTw.write(_) )
 writeCountHoursTw.close()
```
Las sentencias que se usan para presentar este gráfico serán las mismas, pero con la diferencia que se debe cambiar la ubicación del archivo , las cabeceras, el tipo y titulo. 
Su visualización será:
![Tweets por hora](https://github.com/functional-programming-utpl-cc/proyectointegrador-grupofl/blob/master/img_vis/tweethora.png)
Re Tweet
```scala
 val outCountHoursRtw = java.io.File.createTempFile("countHoursRetweet.csv", "csv")
 val writeCountHoursRtw = outCountHoursRtw.asCsvWriter[(Int, Int)](rfc.withHeader("Hour", "Count ReTweet") )
 countHoursRtw.foreach(writeCountHoursRtw.write(_) )
 writeCountHoursRtw.close()
```
Su visualización será.
Las sentencias que se usan para presentar este gráfico serán las mismas, pero con la diferencia que se debe cambiar la ubicación del archivo , las cabeceras, el tipo y titulo. 
![Re Tweets por hora](https://github.com/functional-programming-utpl-cc/proyectointegrador-grupofl/blob/master/img_vis/retweethora.png)
**3.	Aplicaciones más utilizadas para publicar Tweets**

Al pedirnos la aplicación más usada de Tweets nos enfocamos en el atributo “source” el cual cuenta con la información necesaria, entonces aplicamos ```.filterNot``` para sacar solo los tweets y descartar los Re Tweet, como ya lo hemos hecho anteriormente.

A continuación aplicamos un ```.map``` para obtener los datos que están dentro de “source” de lo cual obtendremos una cadena de texto que representa un link, el cual contiene el nombre de la aplicación. Usamos el método ```.Split()``` que separa una cadena según el carácter que se coloque, por lo tanto obtendremos un arreglo que tendrá un link y el nombre de la aplicación con caracteres adicionales.
```scala
 values.filterNot(tweet => tweet.text.startsWith("RT")).
    map(tweet => tweet.source.split(">"))
```
Como necesitamos solo el nombre nos ubicamos en la ubicación del arreglo donde se encuentra el nombre y volvemos a realizar otro Split y así, finalmente tendremos solo en nombre de la aplicación.
```scala
 .map(tw=> tw(1).split("<")).map(tw=> tw(0))
```
Luego agrupamos y realizamos un último ```.map``` para obtener el nombre de la aplicación y el número de veces que ha sido usada, como ya hemos realizado anteriormente; asignando el resultado a un valor. Quedándonos le sentencia final de la siguiente forma:
```scala
 val usingApp = values.filterNot(tweet => tweet.text.startsWith("RT")).
    map(tweet => tweet.source.split(">")).map(tw=> tw(1).split("<")).map(tw=> tw(0)).
    groupBy(identity).map({case(k, v) => (k, v.length)})
```
Finalmente procedemos a crear un archivo temporal con el resultado, de la misma forma que en los casos anteriores cambiando simplemente los nombres y encabezados.
```scala
 val outUsingApp = java.io.File.createTempFile("appUsada.csv", "csv")
 val writeUsingApp = outUsingApp.asCsvWriter[(String , Int)](rfc.withHeader("Aplicacion", "nro VecesUsada"))
 usingApp.foreach(writeUsingApp.write(_))
 writeUsingApp.close()
```
Las sentencias que se usan para presentar este gráfico serán las mismas, pero con la diferencia que se debe cambiar la ubicación del archivo , las cabeceras, el tipo y titulo. 
Su visualización será:
![App más usada](https://github.com/functional-programming-utpl-cc/proyectointegrador-grupofl/blob/master/img_vis/retweethora.png)
**4.	Distribución de Hashtags.**

Para resolver este apartado nos centraremos en la última columna de nuestros datos(entitiesStr), pues la información necesaria se encuentra en el Json de cada tweet.

Para esto utilizaremos un método ```.map```, en el cual  leeremos los datos guardados en “entitiesStr” de nuestro “case class” con el método ```ujson.read()``` para poder navegar en el formato Json, y así extraeremos el objeto “hashtags” que consta en la estructura con el método ```.obj()```, para luego aplicar un ```.arr``` y tratarlo como un arreglo y poder sacar el tamaño con ```.length```; y de esta forma obtener el número de objetos hashtag que posee cada tweet.

Seguido de esto aplicaremos un ```.groupBy()``` como en los casos anteriores, y así agruparlos de acuerdo con el número de hashtags que tiene cada tweet en su texto, luego contaremos los elementos de cada agrupamiento mediante un case y todo esto almacenaremos en un valor, siendo este nuestro resultado:
```scala
 val hashtag= values.map(tweet => ujson.read(tweet.entitiesStr).obj("hashtags").arr.length).groupBy(identity).
  map({case (k, v) => (k, v.length)})
```
Finalmente procedemos a crear un archivo temporal con el resultado de la misma forma que en los casos anteriores, cambiando simplemente los nombres y encabezados.
```scala
 val out4 = java.io.File.createTempFile("nroHashtag.csv", "csv")
 val writertag = out4.asCsvWriter[(Int, Int)](rfc.withHeader("nroHashtag", "nroTweets") )
 hashtag.foreach(writertag.write(_) )
 writertag.close()
```
Las sentencias que se usan para presentar este gráfico serán las mismas, pero con la diferencia que se debe cambiar la ubicación del archivo , las cabeceras, el tipo y titulo. 
Su visualización será: 
![Distribución Hastags](https://github.com/functional-programming-utpl-cc/proyectointegrador-grupofl/blob/master/img_vis/distribucionhashtag.png)
**5.	Distribución de menciones**

Para encontrar la distribución de las menciones en los tweets se procede de la misma forma que el enunciado anterior, puesto que esta información también se encuentra en los datos del Json de cada tweet. El código es muy parecido, con la diferencia de que el objeto a extraerse de los Json no es “hashtags” si no “user_mentions” así extraeríamos el número de menciones que posee cada tweet en su texto.
```scala
 val mentions = values.map(tweet => ujson.read(tweet.entitiesStr).obj("user_mentions").arr.length).groupBy(identity).
  map({case (k, v) => (k, v.length)})
```
Finalmente procedemos a crear un archivo temporal con el resultado de la misma forma que en los casos anteriores, cambiando simplemente los nombres y encabezados.
```scala
 val outMentions = java.io.File.createTempFile("nroMentions.csv", "csv")
 val writeMentions = outMentions.asCsvWriter[(Int, Int)](rfc.withHeader("nroMentions", "nroTweets") )
 mentions.foreach(writeMentions.write(_) )
 writeMentions.close()
```
Las sentencias que se usan para presentar este gráfico serán las mismas, pero con la diferencia que se debe cambiar la ubicación del archivo , las cabeceras, el tipo y titulo. 
Su distribución será:
![Distribución Menciones](https://github.com/functional-programming-utpl-cc/proyectointegrador-grupofl/blob/master/img_vis/mencion.png)
**6.	Distribución de URLs**

Se procede de la misma manera que los dos enunciados anteriores, las diferencias son únicamente el nombre del valor en el que se almacenara el resultado y el objeto a extraerse de los datos Json que en este caso es “urls” para obtener así el número de urls que existen en el texto de cada tweet.
```scala
 val distribucionUrls = values.map(tweet => ujson.read(tweet.entitiesStr).obj("urls").arr.length).groupBy(identity).
  map({case (k, v) => (k, v.length)})
```
Finalmente procedemos a crear un archivo temporal con el resultado de la misma forma que en los casos anteriores, cambiando simplemente los nombres y encabezados.
```scala
 val outDistribucionUrls = java.io.File.createTempFile("nroUrls.csv", "csv")
 val writeDistribucionUrls = outDistribucionUrls.asCsvWriter[(Int, Int)](rfc.withHeader("nroUrls", "nroTweets") )
 distribucionUrls.foreach(writeDistribucionUrls.write(_) )
 writeDistribucionUrls.close()
```
Las sentencias que se usan para presentar este gráfico serán las mismas, pero con la diferencia que se debe cambiar la ubicación del archivo , las cabeceras, el tipo y titulo. 
Su visualización será:
![Distribución urls](https://github.com/functional-programming-utpl-cc/proyectointegrador-grupofl/blob/master/img_vis/url.png)
**7.	Distribución de media**

Para esta distribución en particular se debe proceder de una manera un tanto diferente, pues no todos los datos de cada tweet poseen el objeto “media” que es de nuestro interés ahora. Por tanto, si intentamos trabajar de la forma anterior nos saltaría un error puesto que el objeto “media” que se extraería no existiría en muchos casos, para evitar esto procederemos haciendo un manejo de excepciones.

Las excepciones las trataremos mediante un Try, que representa un cálculo que puede devolver una excepción (Failure) o un valor correcto (Success). 

Primero definimos un método llamado “excep”, el cual recibirá como parámetro un tweet, este método hará dentro de un Try{} la lectura de los datos Json, la extracción del objeto(“media”), la transformación a array(.arr) y finalmente nos dejara con el tamaño de ese arreglo(.length), que era lo que hacíamos antes en el primer método ```.map```
```scala
 def excep(t: Tweet) = Try{ ujson.read(t.entitiesStr).obj("media").arr.length}
```
Esto nos devolverá datos Success() con el número de objetos media que tenía el tweet o Failure() en caso de que el tweet no haya tenido dicho objeto. 

Luego ya definimos nuestro valor (distribucionMedia)  en el que se almacenara nuestro resultado final, como en los anteriores casos de distribución, aplicamos un método map al valor “values”, ya cada elemento de values lo mandamos al método ```excep```, que en caso de existir el objeto “media” nos retornara el número de objetos media que posee el tweet (igual que lo vimos en los anteriores ejemplos de distribución) pero dentro de un Success; en el caso de que no haya existido el objeto “media” nos retornara un Failure que contendrá la excepción que lanzo al no encontrar el objeto.

Por lo tanto hasta ese momento tendríamos una lista de Success y Failure, entonces a cada uno de esos datos le aplicaremos la sentencia “match” y de esta forma, en caso de ser Success(case Success( ) ) nos devuelva el valor que contiene, y en caso de ser   Failure( case Failure( ) ) nos devuelva cero, asumiendo que, si no existía el objeto media, es porque no contenía ningún elemento de media. Gracias a esto obtendremos una estructura igual a la de las anteriores distribuciones y a partir de aquí utilizaremos las mismas sentencias anteriores.
```scala
 val distribucionMedia = 
  values.map(tweet => excep(tweet) match{case Success(v) => v case Failure(e) => 0}).groupBy(identity).
  map({case (k, v) => (k, v.length)})
```
Finalmente procedemos a crear un archivo temporal con el resultado de la misma forma que en los casos anteriores, cambiando los nombres y encabezados.
```scala
 val outDistribucionMedia = java.io.File.createTempFile("distribucionMedia.csv", "csv")
 val writeDistribucionMedia = outDistribucionMedia.asCsvWriter[(Int, Int)](rfc.withHeader("nroMedia", "nroTweets") )
 distribucionMedia.foreach(writeDistribucionMedia.write(_) )
 writeDistribucionMedia.close()
```
Las sentencias que se usan para presentar este gráfico serán las mismas, pero con la diferencia que se debe cambiar la ubicación del archivo , las cabeceras, el tipo y titulo. 
Su visualización será:
![Distribución Media](https://github.com/functional-programming-utpl-cc/proyectointegrador-grupofl/blob/master/img_vis/media.png)
**8.	¿Existe una correlación entre el número de amigos y la cantidad de seguidores?**

Para realizar este apartado utilizaremos la correlación de Pearson. 

Primero debemos generar una estructura de datos conveniente, por medio del método ```.map```, en el cual de cada elemento tweet extraeremos los atributos de "userFollowersCount" y "userFriendsCount" en una tupla en el que cada uno de sus elementos será de tipo Double, la cual debe estar entre paréntesis y separar un elemento de otro por medio de comas; estos datos representan entonces, el número de seguidores y amigos que poseía el usuario al momento de realizar la publicación de cada tweet. Llamaremos a esta lista “tabla”.
```scala
 val tabla = values.map( tweet => (tweet.userFollowersCount, tweet.userFriendsCount))
```
Para fines prácticos desglosamos el procedimiento de obtención de la correlación en varias funciones.

* La función “x” recibirá una lista de tuplas de 2 elementos de tipo Double, a la cual le aplicará un ```.map```, extrayendo el primer elemento de cada tupa y así, retornar una lista de elementos tipo Double; que si le aplicamos a nuestro valor “tabla” solo contendrá a los seguidores. 
```scala
 val x = (tabla: List[(Double,Double)]) => tabla.map(x=> x._1)
```
* La siguiente función “y” es similar a “x” con la diferencia de que extrae el segundo elemento de cada tupla, que siendo aplicada al valor “tabla” nos devolverá una lista que contendrá solo a los amigos.
```scala
 val y = (tabla: List[(Double,Double)]) => tabla.map(x=> x._2)
```
* Definiremos una función “sumxy” que nos permitirá realizar la sumatoria del producto entre cada número de seguidores y amigos que posee un usuario; para ello la función debe recibir como parámetro una lista te tuplas de 2 elementos de tipo Double y aplicaremos un ```.map```, en el que cada elemento 1 de la tupla se multiplique con el elemento 2, formando así una lista de tipo Double para luego aplicarle la función “sum” y así obtener un Double que corresponderá al cálculo correspondiente.
```scala
 val sumxy = (tabla: List[(Double,Double)]) => tabla.map(x=> x._1 * x._2).sum
```
* La siguiente función será “media” la cual recibirá como parámetro una lista de tipo Double, a la cual le aplicará un ```.map```, en la que al parámetro le aplicará el método ```.sum``` y ese valor lo dividirá para su tamaño por medio de del método ```.length```. Esta función nos servirá para enviarle la lista de solo los seguidores o amigos y me calcule la media estadística de los datos.
```scala
 val media = (colum: List[Double])=> colum.sum.toDouble / colum.length
```
* Crearemos una función para calcular la desviación típica que la llamaremos “desviación”, la cual recibirá como parámetro un lista de tipo Double que llamaremos “colum”, al cual le aplicara la función de raíz cuadrada ```Math.sqrt()```a el resultado de “colum” haciéndole un ```.map``` y aplicándole a cada elemento la función ```Math.pow()```, siendo el primer parámetro cada elemento  de “colum” y el segundo parámetro el 2 ( es decir elevará al cuadrado a cada elemento de “colum”). A este resultado le aplicara el método  ```.sum```y lo dividirá para el tamaño de “colum”. Luego a todo esto le restamos el resultado de la función ```Math.pow()``` teniendo como primer parámetro a “colum” aplicado la función “media” y como segundo parámetro el numero 2 (es decir el cuadrado de la media de “colum”)
```scala
 val desviacion = (colum: List[Double]) => Math.sqrt( (colum.map(x => Math.pow(x, 2)).sum / colum.length ) - 
  Math.pow(media(colum), 2) )
```
* Luego tendremos la función “covar” la cual calculará la covarianza, ésta recibirá como parámetro una lista de tuplas de 2 elementos a la cual le aplicara el método ```.sumxy``` y lo dividiremos para el tamaño del parámetro; a este valor le restará la multiplicación de la media del parámetro aplicado la función “x” y de la media del parámetro aplicada la función”.
```scala
 val covar = (tabla: List[(Double,Double)]) => ( sumxy(tabla).toDouble / tabla.length) - ( media(x(tabla)) * 
  media(y(tabla)) )
```
* Como última función definiremos a “cPearson” la cual recibirá como parámetro igualmente una lista de tuplas de 2 elementos, al cual le aplicará la función “covar” y a este valor lo dividirá para la multiplicación de la desviación típica del parámetro aplicada la función “x” y de la desviación típica del parámetro aplicada la función “y”.
```scala
 val cPearson = (tabla: List[(Double, Double)]) => covar(tabla) / ( desviacion(x(tabla)) * desviacion(y(tabla)) )
```

Ahora, a la función “cPearson” le enviamos nuestro valor llamado “tabla” que definimos en un inicio, y nos calculara el coeficiente de correlación de Pearson.
```scala
 cPearson(tabla)
```
Finalmente procedemos a crear una nueva estructura, que será casi igual a la de "tabla" pero con sus valores transformados en tipo Int, con el método ```.toInt```, y crearemos un archivo temporal con él.
```scala
 val tabla1 = values.map({ case tweet => (tweet.userFollowersCount.toInt, tweet.userFriendsCount.toInt)})
 val outTabla1 = java.io.File.createTempFile("correlacion.csv", "csv")
 val writeTabla1 = outTabla1.asCsvWriter[(Int, Int)](rfc.withHeader("Seguidores", "Seguidos") )
 tabla1.foreach(writeTabla1.write(_))
 writeTabla1.close()
```
Su visualización será:

![Correlación](https://github.com/functional-programming-utpl-cc/proyectointegrador-grupofl/blob/master/img_vis/correlacion.png)

**9. El comportamiento de los usuarios. Por cada usuario se debe presentar: la cantidad de seguidores y de amigos, también el número de Tweets y re-tweets.**

Para este resultado empezamos creando un ```case class```, que tendrá 3 atributos, uno que será el usuario del tweet, otro el texto del tweet y el ultimo será de tipo booleano; este case class nos servirá más adelante. 
```scala
 case class UserTweet(username: String, text: String, isRT: Boolean)
```
A continuación, creamos un método llamado isReTwee” que reciba como parámetro un dato tipo “String”, al cual le aplicaremos el método ```startsWith("RT")```; este método devolverá un dato Booleano, que será “true” si el texto inicia con “RT” es decir que es un retweet, o “false” cuando el texto sea un tweet original. 
```scala
 def isReTweet(text: String): Boolean = text.startsWith("RT")
```
Luego creamos un valor llamado “textclass” que se generará a partir del valor “values”, al cual le aplicaremos un ```.map``` transformándolo al case class definido en la primera sentencia, siendo el primer parámetro “fromUser”, el segundo “text”, y el tercero será “text” pero aplicada la función ```isReTweet()``` el cual nos devolverá un dato Booleano. Seguido de esto, aplicamos el método ```.groupBy()``` tomando como parámetro el usuario y el booleano definido en nuestro case class, de esta forma los usuarios se agruparán según tantas veces se repitan junto con su elemento booleano, siendo éste “true” tweets y “false” retweet, y al final procedemos a obtener el tamaño del valor de cada elemento del mapa, que representara el número de tweets o retweets de cada usuario. Entonces la estructura será un mapa, en el cual la clave será una tupla que contenga el nombre del usuario y el booleano que indica si es tweet o retweet, y como valor tendrá el número de veces que se repitió.
```scala
 val textclass = values.map(tw => UserTweet(tw.fromUser, tw.text, isReTweet(tw.text)))
    .groupBy(us => (us.username, us.isRT)).map({case (k,v) => (k, v.length)})
```
Hasta aquí ya hemos tratado la parte del número de tweets y retweets por parte de cada usuario, ahora procederemos a tratar la parte de los seguidores y amigos. 

Ya que el número de seguidores y amigos es muy variante en Twiter, el número de estos varia casi en cada publicación diferente que el usuario haya hecho, sobre todo cuando las publicaciones fueron hechas entre un largo periodo de tiempo; para resolver esta discrepancia en los datos, hemos decidido optar por tomar como seguidores y amigos al número promedio de estos que tenga un usuario.

Primero creamos un método llamado “avfollfr”, el cual recibirá como parámetro una lista de tuplas de 3 elementos, de los cuales el primero será el usuario (String), el número de seguidores (Int) y el número de amigos (Int); y como segundo parámetro recibirá un dato booleano. Dentro de este método definiremos una función llamada “avg”, la cual recibirá como parámetro una lista de enteros y devolverá el promedio de los elementos de la lista. Luego, por comodidad, transformaremos a nuestro parámetro de llegada a una lista de tuplas de 2 elementos, los cuales serán únicamente los números de seguidores y de seguidos, a esta lista la llamaremos “countersList”. Procedemos ahora a realizar una sentencia “if” la cual dependerá del segundo parámetro que recibe el método, el cual en caso de ser “true” le aplicaremos a “countersList” el método “flatMap”, el cual es una combinación del método mapa y el método aplanamiento, es decir que nos dará una estructura sin agrupación interna, y extraeremos el primer elemento de cada tupla, y por la propiedad de este método se hará una lista de tipo “Int”, a la cual le aplicaremos la función “avg”; en el caso de ser “false”, se procede de la misma manera, con la diferencia de que a “counterList” se le extraerá el segundo elemento de cada tupla.
```scala
 def avfollfr(ffdata: List[Tuple3[String, Int, Int]], isFollowers: Boolean):Int = {
  val avg = (nums: List[Int]) => nums.sum / nums.length
  val countersList = ffdata.map(t3 => (t3._2, t3._3))
  if(isFollowers)
    avg(countersList.flatMap(t2 => List(t2._1)))
  else
    avg(countersList.flatMap(t2 => List(t2._2)))
}
```
Ahora ya pasaremos a la creación de nuestro resultado esperado, utilizando las funciones y métodos definidas anteriormente.

A nuestro valor “values” le aplicamos un método ```.map``` en el cual lo transformaremos a una lista de tuplas de 3 elementos, los cuales será “fromUser”, “userFollowersCount”, “userFriendsCount”. A estas tuplas les aplicaremos el método ```.groupBy()``` al primer parámetro de la tupla, es decir a los usuarios. El resultado de este método, como ya sabemos por resultados anteriores es un mapa que tendrá como clave el nombre del usuario
```scala
 val usuarios = values.map(tw => (tw.fromUser, tw.userFollowersCount.toInt, tw.userFriendsCount.toInt))
  .groupBy(_._1)
```
Ahora le aplicaremos nuevamente un método ```.map``` para ya formar nuestro resultado final.El mapa creará una tupla de 5 elementos de los cuales:
* El primero será la clave del mapa, es decir, el nombre del usuario
```scala
 kv._1
```
* El segundo será el valor de la función “avfollfr” enviándole como parámetro el valor del mapa y el dato “true”, lo cual como ya sabemos, nos retornara el promedio del segundo valor de nuestra tupla de 3 elementos, es decir, nos dará el promedio de los seguidores del usuario
```scala
 avfollfr(kv._2, true)
```
* El tercer elemento será igual el valor del mapa, pero esta vez acompañado del dato “false”, lo cual nos retornara el promedio de los amigos del usuario, siguiendo el proceso y mencionado
```scala
 avfollfr(kv._2, false)
```
* El cuarto elemento se generara a partir del valor “textclass”, que fue definido en un inicio; del cual extraeremos el valor por medio de “get” de la clave de nuestro mapa y del dato “false”, el cual como ya sabemos, almacena el número de tweets originales de cada usuario, y además se le aplica el método “getOrElse” para que retorne cero en caso de que no exista un usuario en nuestro valor “textclass”, lo que es completamente normal, pues no todos los usuarios son activos en tweets y retweets
```scala
 textclass.get((kv._1, false)).getOrElse(0)
```
* El cuarto elemento será semejante al cuarto, pero se acompañara a cada clave del mapa con el dato “true” para que así extraiga el número de retweets que este usuario realizo, y así mismo, devuelva un cero si no escribió ninguno.
```scala
 textclass.get((kv._1, true)).getOrElse(0)
```
Finalmente procedemos a crear un archivo temporal con el resultado de la misma forma que en los casos anteriores, cambiando simplemente los nombres y encabezados. 
```scala
 val outUsuarios = java.io.File.createTempFile("usuarios.csv", "csv")
 val writeUsuarios = outUsuarios.asCsvWriter[(String, Int, Int, Int, Int)](rfc.withHeader("Usuario", "Seguidores",
      "Seguidos", "nroTweets", "nroReTweets") )
 usuarios.foreach(writeUsuarios.write(_))
 writeUsuarios.close()
```
Su visualización será:
![Comportamiento Usuarios ](https://github.com/functional-programming-utpl-cc/proyectointegrador-grupofl/blob/master/img_vis/usuarios.png)
**10.	Cuántas veces se ha mencionado a un usuario**

El procedimiento para este caso es, hasta cierto punto, similar a la distribución de menciones; aquí utilizamos un ```.flatMap``` en lugar de un ```.map``` el cual realiza la función del map y además una de aplanamiento, leemos el dato como Json y extraemos el objeto “user-mentions” y le aplicamos un “arr”, pero aquí ya no utilizamos el método “length”, sino en cambio utilizamos un nuevo ```.map``` para realizar otra extracción usando el método ```.obj``` de “text”, el cual representa la cadena escrita en la mención, es decir el usuario mencionado. Ahora si procedemos a agrupar y sacar el número de veces que se repitió cada mención de la misma forma que hemos venido haciendo, es decir aplicando un ```.groupBy``` y un ```match```, pero además, para un mejor manejo de los datos, descartaremos aquellos que han sido mencionados menos de 70 veces, pues es un número muy pequeño en referencia a las demás; esto lo realizaremos por medio del método ```.filter``` considerando aquellos valores(el segundo elemento del mapa) que sean mayores a 70.
```scala
 val userMention = values.flatMap(tweet => ujson.read(tweet.entitiesStr).obj("user_mentions").arr)
    .map(tw => tw.obj("screen_name").str).groupBy(identity)
    .map({case (k, v) => (k, v.length)}).filter(_._2 > 70)
```
Finalmente procedemos a crear un archivo temporal con el resultado de la misma forma que en los casos anteriores, cambiando simplemente los nombres y encabezados.
```scala
val outUserMention = java.io.File.createTempFile("userMention.csv", "csv")
val writeUserMention = outUserMention.asCsvWriter[(String, Int)](rfc.withHeader("user", "nroMentions") )
userMention.foreach(writeUserMention.write(_) )
writeUserMention.close()
```
Las sentencias que se usan para presentar este gráfico serán las mismas, pero con la diferencia que se debe cambiar la ubicación del archivo , las cabeceras, el tipo y titulo. 
Su visualización será:
![Usuarios Mencionados](https://github.com/functional-programming-utpl-cc/proyectointegrador-grupofl/blob/master/img_vis/usuarios10.png)