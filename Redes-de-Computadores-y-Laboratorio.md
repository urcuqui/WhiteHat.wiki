# Redes de Computadores y Laboratorio      

La presente Wiki aborda los conceptos teóricos  acerca de la red de computadoras y el uso de la API de Java para la programación en la red.

## Contenido teórico 
- [Definición de Red](#definición-de-red)
  * [Clasificación de las redes](#clasificación-de-las-redes)
  * [Estructura de una red y topologías](#estructura-de-una-red)
- [Bibliografía](#bibliografía).

### Definición de Red
Las redes surgen de la necesidad de compartir información en el momento oportuno-

La red se puede definir cómo un **sistema de comunicación** que permite el intercambio de información entre los agentes (equipos) que lo integran, estos elementos cuentan con capacidad de procesamiento, también, pueden comunicarse con otros para el consumo de servicios y pueden estar en ubicados en lugares dispersos geográficamente. 

Los equipos pueden compartir distintos tipos de elementos, por ejemplo:
+ Información
+ Base de datos
+ Impresoras
+ Recursos de hardware

Algunas ventajas del trabajo en red se encuentran:
+ Reducción de costos y tiempo.
+ Estandarización en las aplicaciones, es decir, la comunicación.
+ Mejora en la integridad y disponibilidad de la información
+ Mejora los procesos de la organización y las comunicaciones 

Una red se encuentra compuesta por elementos físicos y lógicos (software). Los elementos físicos están conformados por nodos y enlaces (Figura 1). Por otra parte, los elementos lógicos se encuentran divididos en dos tipos y dependen de su función, en primer lugar, se encuentra el software dedicado al control y administración de la red, en segundo lugar, está el software básico de comunicaciones y control.

![alt text](https://image.slidesharecdn.com/networkanalysislecture-150320110618-conversion-gate01/95/network-analysis-lecture-9-638.jpg?cb=1426867653 "Network")
Figura 1. Red

En términos generales una red se encuentra integrada por los siguientes elementos:
+ _Servidores_: proporcionan recursos compartidos.
+ _Clientes_: solicitan y tienen acceso a recursos compartidos.
+ _Medios_: es la forma como se conectan los dispositivos.
+ _Recursos_: archivos, impresoras, datos u otros elementos que utilizan ya sea los servidores o los clientes. 

### Clasificación de las redes

Las redes pueden ser clasificadas teniendo en cuenta la distancia geográfica entre sus nodos, entre estas se encuentran:
+	_**Redes de área local: LAN (Local Area Network)**_
+	_**Redes de Área Amplia: WAN (Wide Area Network)**_
+	_**Redes Metropolitanas: MAN (Metropolitan Area Network)**_

__Las redes de área local (LAN)__

Los enlaces suelen pertenecer a la organización, emplean líneas de alta velocidad y tienen a ser de “buena calidad”. Este tipo de redes tienden a cubrir una casa o un edificio.

__Redes de área amplia (WAN)__

Debido a la necesidad de tener redes de mayor cobertura (por ejemplo, el caso de las empresas que tienen sedes en distintos puntos geográficos) la red LAN paso a convertirse en una red de área amplia (WAN), por ello el número de usuarios se incrementa. En una red WAN, los enlaces suelen ser lentos y propensos a errores. 

__Redes metropolitanas (MAN)__

Tienden a abarcar la distancia de un campus o una ciudad. Tienen un tamaño intermedio entre las LAN y WAN. En la actualidad este tipo de redes utilizan fibra óptica y otras tecnologías que permiten un intercambio rápido de la información como Gigabit Ethernet, ATM, FDDI o enlaces inalámbricos. 
No pertenece a una organización sino a un conjunto de grupo de usuarios, en donde su principal objetivo es compartir recursos a nivel regional. 

Un ejemplo de una MAN es la RUAV [6], organización académica avanzada conformada por instituciones universitarias y de investigación.

![alt text](http://erg.abdn.ac.uk/users/gorry/eg3561/images/man.gif "Metropolitan Area Networks (MANs)")

http://erg.abdn.ac.uk/users/gorry/eg3561/intro-pages/man.html

### Estructura de una red

El patrón geométrico que representa la conexión de los nodos y los enlaces se denomina topología.  
Dependiendo de la topología de red así será la forma de determinar su configuración y comunicación. Su estructura se encuentra compuesta por:
1. 	Máquinas **_hosts_**: máquinas que se interconectan
2. 	**_Subred_** de comunicaciones: su función es interconectar los hosts y transportar información entre ellos.  

Existen tres topologías base, estas son:
+ _**Bus**_
+ _**Estrella**_
+ _**Anillo**_

**_Topología en Bus_**

Es el método más sencillo y consiste de un solo cable llamado línea principal (o segmento principal) que conecta a todos los nodos a un solo canal de comunicación. Es usualmente utilizado en LAN y es muy difícil de detectar una falla en uno de los nodos.

![alt text](http://2.bp.blogspot.com/-YBOoI8Mos2I/TjGze6He5QI/AAAAAAAAAA0/I71qhwi86jc/s1600/BUS.png, "Topología en bus")

http://2.bp.blogspot.com/-YBOoI8Mos2I/TjGze6He5QI/AAAAAAAAAA0/I71qhwi86jc/s1600/BUS.png

**_Topología en Estrella_**

Los nodos son conectados a través de un componente central llamado concentrador (conocido también como __**Hub**__) o conmutador (también conocido como __**Switch**__). Para este tipo, todos los recursos enviados desde el emisor deben pasar por el componente central y luego serán transmitidos al destino. La principal desventaja de esta topología es que si el concentrador o el conmutador falla o se congestiona entonces cae completamente la red, además, la cantidad de nodos conectados depende de cuánto este soporta. Se utiliza muy a menudo en redes tipo LAN. 

![alt text](https://sites.google.com/site/telecomunicacionaa/_/rsrc/1468867220356/topologia-de-estrella/Estrella.png?height=195&width=200, "Topología en estrella")



### Bibliografía

[1] Reese, R. M. (2015). Learning Network Programming with Java. Packt Publishing Ltd.

[2] Arboleda, L. (2012). Programación en Red con Java.

[3] Nagappan, R., Skoczylas, R., & Sriganesh, R. P. (2003). Developing Java web services: architecting and developing secure web services using Java. John Wiley & Sons.

[4] Tanenbaum, A. S. (2003). Redes de computadoras. Pearson educación. Quinta edición.

[5] Harold, E. (2004). Java network programming. " O'Reilly Media, Inc.".

[6] https://ruav.edu.co/


