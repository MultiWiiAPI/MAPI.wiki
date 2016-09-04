Hoy en día, el desarrollo de aplicaciones para drones es algo que se ha puesto de moda, y no faltan motivos, ya que cada día ayudan a facilitar la vida de muchas personas. Esta API permitirá a aquellos que lo deseen, empezar de manera relativamente sencilla, a desarrollar aplicaciones para drones. 

Para poder desarrollar aplicaciones, es preciso recalcar que se requiere un drone que acepte el protocolo MultiWii a modo de comunicación y control. El protocolo MultiWii es un protocolo de comunicación que contiene funciones básicas para el movimiento, la recogida de información y configuración de un drone.

La API está realizada (por ahora, más adelante esperamos poder hacerla multiplataforma) para desarrollo en C#. Lo que implica que se necesita un entorno operativo en C# para poder utilizar la API.

El motivo y la realización de esta API, es el de proveer funciones a los desarrolladores que les permitan desarrollar aplicaciones para MultiWii sin tener que conocer en profundidad dicho protocolo. Para ello, el objetivo es que todo este código sea abierto, es decir que cualquier persona pueda modificar y añadir nuevas funcionalidades. 
También, como parte del trabajo de futuro, radica en constituir una licencia de software libre que permita usar el código de forma gratuita para uso personal y comercial indistintamente.

La API desarrollada hasta ahora (ya que el objetivo es el de la actualización de ésta continua), ofrece las siguientes características:

* Funciones del protocolo MultiWii al completo.
* Funciones básicas que permiten acelerar, mover y rotar al drone.
* Funciones generales para el despegue, el aterrizaje y pequeñas tareas.
* Mision de prueba para comprobar que el vuelo autónomo es posible con esta API.
* Funciones de procesamiento de imágenes para la recogida de video del drone.
* Funciones de reconocimiento de imágenes para que el drone sea capaz de reconocer una imagen y actuar en consecuencia.
* Funciones de seguridad (hasta ahora Abort Missions, armado y desarmado del drone).
* Video en directo y capacidad de hacer capturas.
* Control mediante joysticks.

No obstante, al ser una API abierta, estará en continua actualización y cualquier función que alguien desee desarrollar podrá subirla a la página web.
