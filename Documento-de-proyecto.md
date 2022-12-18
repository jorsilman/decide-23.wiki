# decide-single-terril-15
Grupo: 2
Curso: 2022/23
Asignatura: Evolución y Gestión de la Configuración

<b style="font-weight:normal;" id="docs-internal-guid-b30ad857-7fff-61b0-4be5-584817353476"><div dir="ltr" style="margin-left:0pt;" align="left">

Miembro | Implicación
-- | --
Caro Albarrán, Francisco Andrés | 9
Gallego Huerta, Alberto | 9
Martín Hernández, Juan Jesús | 9
Sillero Manchón, Jorge | 10
Ortega García, Manuel | 9

</div></b>

## Enlace al doc en google drive para ver las imagenes: https://docs.google.com/document/d/1nYLnYDUb9k27GZb-dt1K4deT0HoXlqSAG9Tzf3Ox-Sg/edit?usp=sharing

### Repositorio de código
https://github.com/jorsilman/decide-23.git

### Sistema desplegado


## Resumen ejecutivo 
Nuestro equipo ha mejorado el sistema en bastantes puntos de vista ya que al principio la plataforma decides era un software capaz de hacer 4 funciones básicas:

* Crear una votación simple con respuestas sencillas.
* Crear un censo manualmente, añadiendo cada votante uno por uno, una tarea muy tediosa
* Realizar la votación
* Obtener un visualizado de los resultados muy pobre, con la información mínima para que se reconociese que es un recoleccion de los resultados.

Podemos decir que nuestro equipo ha mejorado la aplicación llevándola a una mejora del sistema realmente notable. El grupo hemos realizado cambios en los siguientes módulos de la aplicación, ya sea porque se han incluido nuevas funcionalidades o porque las nuevas funcionalidades requerían de cambios en los demás módulos:

Booth
Census
Mixnet
Postproc
Store
Visualizer
Voting

Dentro de las funcionalidades implementadas tenemos:

La implementación de nuevos tipos de votaciones, hemos añadido al sistema dos nuevas votaciones, BinaryVoting, una votación binaria, dos únicas respuestas, si ó no,  era necesario para llevar a cabo votaciones muy simples de corta respuesta en las que no se tuviese que crear respuestas a preguntas con esas respuestas, sino que ya existiese un tipo de votación que lo recogiese. Por otra parte también se ha hecho lo mismo con las votaciones ScoreVoting, las cuales nos ofrecen como como respuesta a las preguntas valores numéricos, esto era necesario para por ejemplo votaciones en las cuales son requeridas respuestas numéricas y más tarde el tratado de ese bombo numérico (medias, desviaciones…)

Se a desarrollado una forma automática de realizar los censos de las votaciones, los censos de las distintas votaciones se creaban manualmente añadiendo a una ID de una votación las distintas IDs de los votantes una a una, mientras que en las nuevas funcionalidades que se han desarrollado, se puede hacer un censo de cualquier votación ya sea V, SV ó BV y de dos nuevas maneras, podemos rellenar el censo con todos los posibles votantes de una sola vez, nos ahorramos el tedioso problema de añadir uno a uno a los distintos usuarios a la votación, y podemos copiar censos y reutilizarlos, es decir, hay una votación la cual ya se hizo su censo hace tiempo y vamos a realizar una votación en la que queremos utilizar el mismo censo, pues esto ya se puede con la nueva funcionalidad.

Añadimos exportaciones de censo, en la antigua aplicación si querías exportar el censo de una o más votaciones no podias, si querias recoger esa información debías apuntarla en un papel copiando los datos desde el panel de admin, ahora si puedes, con la nueva funcionalidad podemos exportar censos filtrando por las distintas características que componen el censo, listándolos, eligiendo los que requiero y pudiendolos exportar en las distintas extensiones: JSON, XML y CSV.

Visualizado de gráficas, el recuento de votos siempre ha sido muy ambiguo y simple por lo que hemos decidido añadir movimiento y color al visualizado de resultados, al realizar el recuento, vamos al apartado de visualizer y podemos observar como las gráficas nos muestran los resultados de una manera mas amigable e intuitiva, además las gráficas son sensibles al tipo de votación que estan mostrando, cambian con respecto a ellas.


## Descripción del sistema 

El sistema ha incorporado diferentes funcionalidades, las cuales afectan a los siguientes módulos: voting,census,mixnet,store,booth,postproc.


-Votaciones de puntuación  y votaciones binarias: para implementar estas funcionalidades ha sido necesario modificar archivos de varios subsistemas distintos, como voting, census, mixnet o booth.

Han sido necesarios crear 3 modelos para poder implementar cada una de las funcionalidades





tomando como referencia los que ya traía el sistema. Aun así se han realizado modificaciones como añadir un nuevo atributo ‘type’ con la en los modelos de votaciones, para poder identificar la votación en el resto de módulos.



El otro cambio destacable en cuanto al modelo ha sido implementar en cada votación un método toJson ya que en views.py del módulo ‘booth’ se intentaba obtener el objeto en ese formato, daba un fallo y esta fue la manera de solucionarlo.





En cuanto al resto del módulo de Voting se ha modificado también views (principalmente para poder hacer posteriormente Tally ya que se necesitaba para hacer el postprocesado),admin y serializer. Estos han sido bastante sencillos ya que era repetir el proceso anterior de tomar como referencia lo que ya estaba y añadir el atributo ‘type’ donde fuera necesario y el modelo adecuado. Además se han añadido las urls correspondientes en el archivo urls.py. 






En el módulo de census, se ha añadido el tipo de votación, para poder diferenciar entre los tipos de votaciones. 


De tal forma, que ahora cuando vamos a añadir un usuario al censo para que pueda votar, hay que elegir también el tipo de votación. En el archivo views.py de census también se ha tenido que añadir el campo type, que es un desplegable que permite elegir el tipo de la votación. 


A la hora de realizar la votación, se ha modificado el archivo booth.html del módulo de booth, debido a que había un error porque el módulo store no recibía el atributo type, ya que este no estaba definido en la función encargada de enviar los datos del voto en booth.html.



Una vez hemos votado, el módulo store es el encargado de procesar nuestro voto, por lo que volvemos a añadir en el modelo de store.py el atributo votingTypes, que contiene los tres tipos de votaciones existentes. Por tanto, ahora un voto contendrá el id de la votación, el id del votante y el tipo de votación.



Igualmente modificamos el archivo views.py del módulo de Store, ya que ahora debemos pasarle como parámetro el tipo, las votaciones se identifican por tres factores:id del usuario, ide de la votación y el tipo de votación.





-Test de votaciones por puntuación y votaciones binarias: para probar el correcto funcionamiento del incremento funcional detallado anteriormente se realizan distintas pruebas. Se crea una votación completa, así como una pregunta nueva y un usuario para poder votar. Se añade al censo y se realiza la votación para posteriormente comprobar que el voto está correctamente emitido y que se puede hacer el recuento.

-Automatización en la creación del censo: 

	Se crean las funciones ReuseCensus y CensusForAll en estas funciones se recorren las distintas votaciones ya sea para rellenarlas de usuarios y crear los censos ForAll o ya sea para copiar un censo de una votación a otra seleccionando los ID de las votaciones mencionadas.

Empezamos con las implementaciones en las views, se han añadido seis funciones, una para cada tipo de de votación y tipo de funcionalidad, las funcionalidades descritas anteriormente y los tipo de votaciones Voting, BinaryVoting, SocreVoting:

ReuseCensus Voting:



ReuseCensus BinaryVoting:


ReuseCensus ScoreVoting:

CensusForAll Voting;

CensusForAll BinaryVoting:

CensusForAll ScoreVoting:

	

Todo esto ha sido direccionado con las distintas path descritas en el archivo de las urls del sistema census:



En las distintas funciones descritas anteriormente se hace referencia a archivos template para que todo esto tenga interfaz visual, empezamos por el index, un template para la página inicio de todas estas funcionalidades, también la página a la  cual eres redireccionado cuando crea el censo satisfactoriamente:

 
Este index te lleva con una navegación basada en botonera bastante simple a las distintas paginas de crear censos, los templates para reuseCensus y censusForAll son los mismos para todos los tipo de votaciones, lo que cambia es la variable que le llega desde la view, la cual varía dependiendo del tipo de votación que le llegue:



Todo esto con su hoja de estilos determinada para cada template.


Todo esto termina con sus respectivas pruebas unitarias, han sido realizados seis test para probar que todas las funcionalidades funcionan correctamente y efectivamente así es, estos son los test:



-Visualización y pintado de gráficas: para el desarrollo de este incremento, se han creado varias vistas diferentes según el tipo de votación al que estén relacionadas.


Se ha modificado el template de votaciones simples, de forma que muestra el resultado de la votación como venía de forma predefinida, y se le han añadido sprints para el pintado de gráficas:

Los scripts serían los siguientes:




Estos han sido los de las votaciones simples, para las votaciones binarias hay otro script, que crea una gráfica distinta, y para las votaciones por puntuación, también hay otro script.

Con respecto a las vistas, hemos tenido que obtener la votación según el tipo para poder mostrar una template u otra:







Y por último, las urls, que son diferentes para cada tipo de votación:


Estas son unas capturas que muestran las distintas gráficas que se han implementado:

Votación simple:



Votación por puntuación:


Votación binaria:



Con respecto a los test, se han creado tests para: la votaciones simples no comenzadas, las votaciones simples en curso, las votaciones simples correctas, las votaciones binarias correctas y las votaciones por puntuación correctas.

Para ello, primero se ha creado la votación que corresponda, es decir, se ha creado una votación simple, una votación binaria y una votación por puntuación. Luego, haciendo uso de selenium, se han realizado los siguientes tests:





-Listado de censos,exportación de censo (csv, Json y Xml), filtrado de censo según el votante o la votación y exportación de dicho censo filtrado a los formatos de csv, Json y Xml:

Se creó una función que lista todos los censo y dentro de esa función se tiene en cuenta si estamos filtrando por votación o por votante. En el caso de estar haciéndolo se cumplen unas condiciones y se ejecuta el form. De este modo solo se mostraría el listado de census a través de los que has filtrado. En el caso de que no se filtre se mostraría el listado de todos los censos.



 
Una vez tenemos la lista de los censos ya sea filtrada o no se crean diferentes métodos para la exportación, distinguiendo entre si vamos a exportar una lista filtrada o no:



Se ha creado el template census.html para la visualización de lo realizado:


También se ha creado  un form.py para validar las condiciones:


Y por último se han añadido las urls correspondientes:



-Test de exportación a csv, Json y XML:  Para probar el correcto funcionamiento de lo explicado anteriormente se han realizado las pruebas unitarias .
La prueba que se realiza es comprobar que cuando se descarga un archivo exportado en un formato concreto , dicho formato coincida con el que se desea:

Visión global del proceso de desarrollo

El proceso que hemos seguido para el desarrollo cuenta de varias partes, a continuación las explicaré de una forma detallada.

Primero se identificaría la funcionalidad que se desea añadir el sistema en cuestión, en este caso Decide. Para ello, vemos como funciona el sistema actualmente, probando todo lo que nos permite realizar y pensando en nuevas ideas para añadir. 

Una vez tenemos decidida la funcionalidad que vamos a implementar, debemos plantear el diseño de la misma. Con esto me refiero a pensar en las clases que vamos a añadir, las relaciones que tiene con los elementos que ya existen en el sistema, si hay que crear un nuevo modelo pensar cuáles serían sus atributos y restricciones. Para plantear el diseño, creamos un borrador del modelo de datos, para poder tener una visión más clara de lo que estamos diseñando. Una herramienta para realizar el modelo puede ser draw.io, que nos ofrece gran variedad de opciones a la hora de realizar nuestro diseño.

A continuación, debemos configurar el entorno de desarrollo para que Decide se despliegue correctamente, para ello, como comentaremos en el siguiente apartado, haremos uso de python, para crear el entorno virtual e instalar los requisitos necesarios para su correcto funcionamiento, también usaremos postgres, para crear
una base de datos para decide y por último, django, ya que es el framework en el que está desarrollada.

Después de tener configurado el entorno de desarrollo, creamos nuestro repositorio de código en GitHub, en el que subiremos todos los cambios que realicemos y así tendremos un control de versiones. En este punto, es la hora de definir la política de gestión del código. 

Comenzando por la estrategia de ramas, disponemos de la rama master, en la que se encuentra el sistema en producción, esta rama debe funcionar en todo momento. En segundo lugar, tenemos la rama develop, en las que se suben los últimos cambios que se han realizado en el proyecto y se han comprobado que funcionan. Y por último, cada desarrollador dispone de una o varias ramas para desarrollar sus funcionalidades. Para asegurarnos que los cambios que se suben a la rama develop funcionan, se crea una rama a partir de develop, a la cual se le hace un merge con la rama del desarrollador y se resuelven los conflictos.

Con respecto a la política de commits, a la hora de hacerlos, se declara una plantilla, la cual deben seguir todos los desarrolladores. El mensaje de commits constaría de las siguientes partes, un título, que está compuesto por una etiqueta, que es el tipo de commit, y el nombre de la tarea; y por un cuerpo, el cual describe que realiza el commit.

Si algún desarrollador tiene algún problema o quiere añadir una nueva tarea, debe seguir la política de gestión de incidencias, en la cual se describe la manera de crear una issue y se proporciona unas plantillas según el tipo de issue que sea, ya que si es una tarea tiene una plantilla diferente a si es un problema. Estas issues tienen unas etiquetas, una prioridad, asignaciones a personas, el milestone al que está relacionada y un estado. Una vez que se resuelve, se cierra.

En cuanto a la integración continua, hacemos uso de GitHub Actions, en la que creamos unos workflows que se ejecutan cada vez que se hace pull a las ramas master o develop. Estos workflows comprueban el correcto funcionamiento de la aplicación ejecutando todos los tests. También realizan una revisión del código para conocer su calidad, esto lo hacemos con la herramienta Codacy, la cual tenemos integrada en nuestro proyecto. También usamos GitHub actions para el despliegue, como comentaremos más adelante.

Una vez ya tenemos los nuevos cambios en master funcionando de forma correcta, es la hora de despegar la aplicación. Para ello hacemos uso de CleverCloud, una plataforma como servicio que nos permite desplegar nuestro producto en la nube. Para hacer esto debemos configurar los distintas ajustes de decide, la base de datos, y algo muy importante, dentro del workflow del que hemos hablado antes, integrar CleverCloud para que cada vez que se haga push a la rama master se despliegue decide con los nuevos cambios en CleverCloud.

Un ejemplo de un cambio que se le puede introducir al sistema podría ser el de votación por grupos. Este cambio consistiría en que dado un grupo de alumnos, uno de ellos votase en representación de los demás. 

Primero, se identificaría la funcionalidad, cosa que ya se ha hecho. Posteriormente, crearemos un borrador sobre el modelo de datos de las distintas entidades que se verían afectadas y de las que se crearían, en caso de que se cree alguna.

En cuanto tengamos claro el diseño, el siguiente paso sería configurar el entorno de desarrollo si no lo hemos hecho aún.

Lo que vendría a continuación, sería la etapa de desarrollar los cambios. En primer lugar, se crearía una rama para la tarea, a partir de develop, y ya se podría empezar a crear el código necesario. En esta fase del desarrollo se deberán aplicar las políticas de commits y gestión de incidencias. 

Cuando tengamos ya la funcionalidad desarrollada y testeada, subiremos los cambios a la rama develop, que ejecutará el workflow para comprobar la integración. Si no se producen errores, se podrán subir los nuevos cambios a la rama master, lo cual desplegará decide en CleverCloud como hemos explicado antes. Si al subir los cambios a develop se producen fallos en el workflow, se crea una issue siguiendo la política de gestión de incidencias y se solucionan para poder seguir con el proceso.



## Entorno de desarrollo 

En primer lugar para poder desplegar la aplicación se deberá tener instalado Ubuntu 22.4   y se necesita python, concretamente la versión 3.8.
Para iniciamos Ubuntu y abrimos una terminal en al que escribimos:
	-sudo apt install python3.8 python3.8-dev python3.8-venv python3-pip postgresql libpq-dev 

Para llevar a cabo este proyecto, todos los miembros del equipo han utilizado el entorno de desarrollo Visual Studio Code, con la versión 1.74.0 en sus ordenadores.
Por otro lado cada miembro ha estado desarrollando y testeando sus funcionalidades en un entorno virtual de python, el cual contiene todas las dependencias que vienen en ‘requirementx.txt’.

Para poder desplegar la aplicación debe hacer los siguientes pasos, Visual Studio sólo se usará para modificar el código por lo que solo para desplegarlo no será necesario:
1-Creamos una carpeta en la que alojaremos el proyecto
2-Dentro de la carpeta abrimos una terminal y clonamos el repositorio
3-Escribimos el comando git clone https://github.com/jorsilman/decide-23.git o bien lo descargamos desde github usando la anterior URL.
4-Ahora se instala el entorno virtual situandonos en otra carpeta en la que se guarde):
	-python3 -m venv pyEnv o python -m venv pyEnv
-source pyEnv/bin/activate
-sudo su - postgres
-psql -c "create user decide with password decide'"
-psql -c "create database decide owner decide"
-exit
5-Ahora entramos en la carpeta del proyecto y nos situamos donde se encuentre el requirements y escribimos:
	-pip3 install requirements.txt o pip install requirements.txt
6-Entramos en la carpeta deciden y nos creamos un usuario para poder acceder:
	-./manage.py createsuperuser(seguimos las instrucciones que nos den).
7-Ahora podemos arrancar la aplicación, no hay que configurar nada más ya que viene un documento de settings ya configurado.
	-./manage.py runserver
La aplicación se lanzará en la url: 'http://localhost:8000/'

Una vez tenemos todo instalado para volver a iniciar la aplicación solo tendremos que conectarnos al entorno virtual(source pyEnv/bin/activate),desde la carpeta en la que lo hayamos guardado  y hacer el paso 7.

Si tenemos conflicto con el puerto 8000 o simplemente deseamos escoger otro por algún motivo, podemos cambiarlo editando el archivo local_settings.py. Que se encuentra dentro de la carpeta raíz del proyecto.

El cambio consistiría en modificar la línea que pone:
BASEURL'http://localhost:8000/'; deberemos poner BASEURL='http://localhost:puertoQueDeseo

Tras realizar el cambio, ahora se accederá a la página entrando en la URL nueva, que será: [http://localhost:puertoQueDeseo/admin](about:blank).











## Ejercicio de propuesta de cambio
A continuación se detallarán los distintos pasos a seguir para poder implementar un incremento en nuestro proyecto.

Para comenzar, damos por hecho que ya tenemos creado e inicializado el repositorio, y que tenemos creado un entorno virtual en el que decide funcione correctamente. Una vez hecho eso, y teniendo pensado y elegido el incremento funcional que vamos a realizar; en este caso vamos a suponer que queremos implementar un tipo de votación el que puedas seleccionar múltiples respuestas.

A continuación, crearemos una rama a partir de develop en la cual vamos a implementar dicha funcionalidad. Además abriremos una nueva issue en GitHub, en la que se defina cuál será la funcionalidad a implementar, siguiendo el formato predefinido en el documento de gestión de incidencias. La issue tendría un formato similar al siguiente:

Título: Definición/Administración: Creación de una votación con respuesta múltiple.
Descripción: Se permitirá votar varias opciones a la vez.

Además, se asignará la persona encargada de desarrollar dicha funcionalidad, tendrá asociadas las etiquetas de feat y ALTA (la prioridad), el milestone al que está asociada y el proyecto al que pertenece.

Si durante el desarrollo surge alguna incidencia, se abrirá una issue nueva siguiendo también la plantilla de gestión de incidencias. Un ejemplo podría ser:

Título: Problema desarrollo votación múltiple
Descripción: Cuando intento crear una votación múltiple, me da un fallo porque no encuentra el tipo.
Pasos para recrear el problema: 
Iniciar decide
Acceder al módulo de multipleVoting
Inicializar una votación
Al darle a crear, nos saltará el error

-Posible solución: Creo que se debería crear un tipo nuevo de votación que sea multipleVoting ya que el tipo Voting normal no puede ser compatible.
-Sistema operativo: Ubuntu
-Rama: multipleVoting

A continuación se le asignan las etiquetas correspondientes (puede ser bug o blocked). Una vez se resuelva dicho problema, se cerrará la issue y preferiblemente, se escribirá un comentario explicando cuál ha sido la solución final por si le pasa algo parecido a algún compañero, que sepa resolverlo sin tener que crear otra nueva issue.

Una vez acabemos la funcionalidad, realizaremos un commit hacia la rama multipleVoting para subir los cambios. Para ello, se hará uso de los siguientes comandos:
git add .
git commit -a
Se nos abrirá la plantilla establecida para los commits, por ejemplo podría ser:
feat: Implementa la funcionalidad de votaciones múltiples
Permite elegir varias opciones de una votación
git push

Cuando se haya hecho el commit, pasaremos a realizar la integración. Para ello nos volveremos a crear otra nueva issue que seguirá el formato que hemos comentado con anterioridad. Esta integración se hará siguiendo los siguientes pasos: 
Crear una nueva rama a partir de develop, se llamará por ejemplo integracionMultipleVoting
Realizaremos una pull request desde la rama que contiene nuestra funcionalidad (multipleVoting) hacia la rama que acabamos de crear y donde se va a realizar la integración.
Se resolverán los conflictos.
Una vez merengadas ambas ramas, se hará un pull request a develop para terminar de completar la integración.

Finalmente, cerraremos la issue creada para la integración y quedará integrado nuestro incremento en el proyecto.












## Conclusiones y trabajo futuro

En primer lugar, a modo de conclusión sobre nuestro proyecto se puede decir que nos ha resultado complejo adaptarnos a trabajar de forma equilibrada. Es decir lo más difícil ha sido la coordinación entre los miembros del equipo. 
El momento de elegir la funcionalidad a desarrollar por cada miembro del equipo fue tedioso, ya que la inseguridad e incertidumbre que causaba la elección era bastante considerable. Hemos de decir que en muchas ocasiones durante la realización del proyecto nos hemos visto rodeados de dudas y una falta de información sobre lo que se deseaba implementar. Poco a poco se fueron disipando las dudas y cada miembro del equipo encontró la forma de adaptarse e ir adquiriendo los conocimientos necesarios para seguir avanzando a buen ritmo.

Gracias a este proyecto todo el equipo ha mejorado su manejo en Git Hub y se han interiorizado los  conceptos de integración continua, gestión de incidencias y trabajo en equipo.  En aspectos generales estamos satisfechos con el trabajo realizado y con los conocimientos adquiridos.





## Propuestas de mejora:
Se proponen principalmente dos funcionalidades: 
Desarrollar votación múltiple, se implementaría dicha funcionalidad porque si intentamos crear una votación múltiple nos da un fallo porque no encuentra el tipo por lo que la solución sería crear un tipo nuevo de votación que sea multipleVoting, ya que el Voting existente no puede ser compatible.

Filtrar por tipo de votación. Se implementaría dicha funcionalidad porque actualmente está implementado filtrar por votación y/o votante pero no por tipo que sería el otro atributo de la votación. Esto sería útil ya que dos votaciones pueden coincidir en un votante pero tener el tipo diferente.

