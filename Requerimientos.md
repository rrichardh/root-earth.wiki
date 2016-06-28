**NOTA:** Se desarrollará un Demo Básico funcional del "Sistema de Transporte web en Tiempo Real con Geolocalización" que se está presentando en el curso de tesis. Este Demo tendrá los siguientes requerimientos y limitaciones.

**Requerimientos Funcionales:**
* Visualizar la ubicación en tiempo real de las unidades vehiculares registradas en el sistema. 
* Visualizar la ubicación en tiempo real de los usuarios registrados en el sistema.
* Monitorear a las unidades vehiculares en tiempo real en el mapa.

**Módulos para el usuario de transporte:**
* Registro: La persona que desea registrarse, entrará al módulo de registro para llenar todos los datos reales como: Apellidos y Nombres, Dni, celular, dirección de domicilio, entre otros datos de la persona y por ultimo usuario y contraseña	
* Login: Los usuarios tendrán que logearse para usar las funcionalidades del sistema, escribiendo su usuario y contraseña.
* Vista Principal: una vez que se ha logeado el usuario, podrá visualizar una pantalla que contendrá el mapa de su entorno de ubicación (el mapa de su localidad) y a las unidades vehiculares públicas registradas, las que se encuentren más cerca de su ubicación.
* Modo espera: Este módulo se reduce a una acción, que al ser activada, indicará que el usuario está en el paradero esperando el transporte, al ser desactivado regresara a la Vista Principal.

**Módulos para el usuario conductor:**
* Registro: La persona que desea registrarse como conductor, entrará al módulo de registro de conductor, para llenar los datos reales del chofer como: Apellidos y Nombres, Número de Dni, Número de licencia de conducir, celular, dirección de domicilio, entre otros. Una vez ingresado los datos del conductor, se abrirá otro formulario (ficha técnica) para llenar los datos del vehículo como: marca, modelo, color, número de serie del motor, año de fabricación, placa de rodaje, soat vigente, entre otros, luego procederá a insertar su ruta y por ultimo creará su usuario y contraseña.
* Login: El conductor tendrá que logearse para usar las funcionalidades del sistema, escribiendo su usuario y contraseña.
* Vista Principal: una vez que se ha logeado el usuario, automáticamente será visualizado por los usuarios de transporte, podrá visualizar una pantalla que contendrá el mapa de su entorno de ubicación (su ruta), los vehículos que están delante y atrás de él, y a los usuarios que están en el modo espera, en el paradero o punto más cercano a su ubicación. 

**Uso**
* El uso es libre, cualquier persona puede hacer uso del sistema, personas con necesidad de transportarse, todas las personas que sean conductores, las que tengan un vehículo e incluso empresas de transportes completas podrán registrar a todas sus unidades, para controlarlas y monitorearlas.

**Compatibilidad**
* El Sistema usa la tecnología multiplataforma Node.Js que es un entorno en tiempo de ejecución que usa el lenguaje de programación JavaScript, en otras palabras, es JavaScript en lado del servidor (BackEnd), el mismo que usa el motor de JavaScript v.8 de Google. En la actualidad todos los navegadores soportan JavaScript.


**Requerimientos No Funcionales:**
* Node.js - JavaScript.
* API Google Maps.
* MongoDB.
* Editor de Texto Sublime Text.
* Terminal de Linux.
* Dispositivo móvil, para pruebas de Ubicación.

**Detalles:**
* Como entrada de datos: serán coordenadas geográficas, para saber la ubicación real del usuario, para ello el dispositivo móvil, con la conexión de datos emitirá su ubicación actual. Previo a esto, la persona deberá registrarse para poder hacer uso del sistema.
* Como salida de datos: el sistema mostrará una vista de acuerdo a los datos de entrada y al tipo de usuario que es.
* Para el almacenamiento de datos, se usará MongoDB que es un NoSQL escalable que soporta grandes cantidades de datos, por ende es el más adecuado para el sistema.

El Demo en primera instancia será una aplicación web.
Se usará Node.Js V4.4.5

Desarrolador: Huamantingo Navarro Ricardo Richard.