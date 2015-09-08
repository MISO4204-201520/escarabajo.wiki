Para mayor resolución de las imágenes, dar click sobre estas.

<h2><i>Diagrama de Variabilidad</i></h2>

<a href="https://goo.gl/photos/AURhQjaoq7ZtNxcX9" target="_blank"><img src="http://i844.photobucket.com/albums/ab7/MARTIN3280/DiagramaVariabilidad3_0_zpsjb9bl8z4.png"/></a>



<h2><i>Análisis de Variabilidad</i></h2>

<table>
 <tr>
  <td>Número de Características</td>
  <td>31</td>
 </tr>
 <tr>
  <td>Número de Características Concretas</td>
  <td>30</td>
 </tr>
 <tr>
  <td>Número de Características Abstractas</td>
  <td>1</td>
 </tr>
 <tr>
  <td>Número de Características Ramas</td>
  <td>12</td>
 </tr>
 <tr>
  <td>Número de Características Hojas</td>
  <td>19</td>
 </tr>
 <tr>
  <td>Número de Restricciones</td>
  <td>6</td>
 </tr>
 <tr>
  <td>Número de Características en las Restricciones</td>
  <td>11</td>
 </tr>
 <tr>
  <td>Número Relativo de Características en las Restricciones</td>
  <td>0,354</td>
 </tr>
 <tr>
  <td>Número de Configuraciones</td>
  <td>318</td>
 </tr>
 <tr>
  <td>Factor de Variabilidad</td>
  <td>6,065368E-4</td>
 </tr>
</table>

<h2><i>Diagrama de Componentes</i></h2>

<a href="http://i754.photobucket.com/albums/xx188/hank8617/Diagramas%20Diseno%20v2/Component%20Model%20Escarabajo.png" target="_blank"><img src="http://i754.photobucket.com/albums/xx188/hank8617/Diagramas%20Diseno%20v2/Component%20Model%20Escarabajo.png"/></a>

<h2><i>Diagrama de Clases</i></h2>

<a href="http://i754.photobucket.com/albums/xx188/hank8617/Diagramas%20Diseno%20v2/Class%20Model%20Escarabajo.png" target="_blank"><img src="http://i754.photobucket.com/albums/xx188/hank8617/Diagramas%20Diseno%20v2/Class%20Model%20Escarabajo.png"/></a>

<h2><i>Diagrama de Despliegue</i></h2>

<a href="http://i754.photobucket.com/albums/xx188/hank8617/Diagramas%20Diseno%20v2/Diagrama%20de%20despliegue.jpg" target="_blank"><img src="http://i754.photobucket.com/albums/xx188/hank8617/Diagramas%20Diseno%20v2/Diagrama%20de%20despliegue.jpg"/></a>


<h2><i>Casos de Uso</i></h2>

<h3>Subsistema de Seguridad</h3>

<table>
 <tr>
   <td colspan="4"><b>Descripción del Subsistema</b></td>
 </tr>
 <tr>
  <td colspan="4"><p align="justify">Este subsistema es el encargado de velar por la seguridad de cada uno de los productos. Por ende es un subsistema kernel.
En específico se encarga de la seguridad a nivel de acceso(registro y login), autorizacion (validación de roles) y confidencialidad ( de canales y como servicio a otros subsistemas) de los datos que lo requieran.</p></td>
 </tr>
 <tr>
   <td colspan="4"><b>Casos de Uso</b></td>
 </tr> 
 <tr>
  <td>#</td>
  <td width="20%">Actor</td>
  <td width="25%">Nombre</td>
  <td width="55%">Descripción</td>
 </tr>
 <tr>
  <td>1</td>
  <td>Usuario móvil o web, Proveedor de Servicios o Artículos</td>
  <td>Registro (Kernel) - Registro local (Optional)</td>
  <td><p>Un usuario web tiene la posibilidad de registrarse en cualquiera de los productos de la línea utilizando una cuenta nueva. Todo tipo de usuarios puede conectar sus redes a la aplicación.</p></td>
 </tr>
<tr>
  <td>2</td>
  <td>Usuario móvil o web, Proveedor de Servicios o Artículos</td>
  <td>Registro (Kernel) - Registro usando red social (Kernel)</td>
  <td><p>Un usuario móvil o web tiene la posibilidad de registrarse en cualquiera de los productos de la línea utilizando una cuenta existente de una red social.</p></td>
 </tr>
<tr>
  <td>3</td>
  <td>Usuario móvil o web, Proveedor de Servicios o Artículos, Otro subsistema</td>
  <td>Registro (Kernel) - Cifrar mensaje o paquete (encriptación) (Kernel)</td>
  <td><p>Se debe garantizar que cuando un usuario inicie una actividad de registro, en cualquiera de los productos, está se realice utilizando un canal seguro.</p></td>
 </tr>
<tr>
  <td>4</td>
  <td>Usuario móvil o web, Proveedor de Servicios o Artículos</td>
  <td>Login (Kernel) - Validar credenciales (autenticación) (Kernel) - Autenticar local (Optional)</td>
  <td><p>Un usuario web tiene la posibilidad de ingresar en cualquiera de los productos de la línea utilizando una cuenta nueva. Se obliga al usuario móvil a utilizar autenticación utilizando una red social (no puede utlizar autenticación local)</p></td>
 </tr>
<tr>
  <td>5</td>
  <td>Usuario móvil o web, Proveedor de Servicios o Artículos</td>
  <td>Login (Kernel) - Validar credenciales (autenticación) (Kernel) - Autenticar usando red social (Kernel)</td>
  <td><p>Un usuario móvil o web tiene la posibilidad de ingresar en cualquiera de los productos de la línea utilizando una cuenta existente de una red social.</p></td>
 </tr>
<tr>
  <td>6</td>
  <td>Usuario móvil o web, Proveedor de Servicios o Artículos</td>
  <td>Login (Kernel) - Validar rol (autorización) (Kernel)</td>
  <td><p>Se debe garantizar que cuando un usuario inicie una actividad de ingreso, en cualquiera de los productos, este solo pueda acceder a los roles que tiene permiso/autorización</p></td>
 </tr>
<tr>
  <td>7</td>
  <td>Usuario móvil o web, Proveedor de Servicios o Artículos</td>
  <td>Login (Kernel) - Cifrar mensaje o paquete (encriptación) (Kernel)</td>
  <td><p>Se debe garantizar que cuando un usuario inicie una actividad de ingreso, en cualquiera de los productos, está se realice utilizando un canal seguro.</p></td>
 </tr>
<tr>
  <td>8</td>
  <td>Usuario móvil o web, Proveedor de Servicios o Artículos</td>
  <td>Logout (Kernel)</td>
  <td><p>Un usuario móvil o web tiene la posibilidad de cerras su sesión en cualquiera de los productos de la línea. Así como se deben manejar time-outs y periodos de expiracion para tokens de autenticación.</p></td>
 </tr>
<tr>
  <td>9</td>
  <td>Usuario móvil o web, Proveedor de Servicios o Artículos</td>
  <td>Recuperar contraseña (Kernel)</td>
  <td><p>Un usuario móvil o web tiene la posibilidad de recuperar su contraseña desde cualquiera de los productos de la línea. </p></td>
 </tr>
</table>


<h4>Diagrama de Caso de Uso</h4>
<a href="http://i844.photobucket.com/albums/ab7/MARTIN3280/Subsistema%20de%20Seguridad%20_zpsrf60iv5f.jpg" target="_blank"><img src="http://i844.photobucket.com/albums/ab7/MARTIN3280/Subsistema%20de%20Seguridad%20_zpsrf60iv5f.jpg"/></a>


<h3>Subsistema de Administración Social</h3>

<table>
 <tr>
   <td colspan="4"><b>Descripción del Subsistema</b></td>
 </tr>
 <tr>
  <td colspan="4"><p align="justify">A través de este subsistema el usuario va a poder comunicarse por medio de mensajes de texto con otros usuarios de la aplicación. El subsistema le permitirá añadir amigos que sean usuarios de la aplicación, crear grupos de amigos y compartir información como audio, video o urls. Este subsistema también proveerá un servicio a otros subsistemas para que se comparta contenido por medio del sistema de mensajes o a través de otras redes sociales.</p></td>
 </tr>
 <tr>
   <td colspan="4"><b>Casos de Uso</b></td>
 </tr> 
 <tr>
  <td>#</td>
  <td width="20%">Actor</td>
  <td width="25%">Nombre</td>
  <td width="55%">Descripción</td>
 </tr>
<tr>
  <td>1</td>
  <td>Usuario móvil o web</td>
  <td>Administración amigos (Kernel) - Añadir amigo (Kernel)</td>
  <td><p>El usuario va a añadir a otro usuario del sistema como un amigo por el cual podrá comunicarse mediante mensajes de texto y podrá compartir información (videos, audios, etc).</p></td>
 </tr>
<tr>
  <td>2</td>
  <td>Usuario móvil o web</td>
  <td>Administración amigos (Kernel) - Eliminar amigo (Kernel)</td>
  <td><p>El usuario podrá eliminar un contacto de su lista de amigos quitando la posibilidad de comunicarse con él a través del chat de la aplicación.</p></td>
 </tr>
<tr>
  <td>3</td>
  <td>Usuario móvil o web</td>
  <td>Administración grupos (Optional) - Crear grupo (Kernel)</td>
  <td><p>El usuario podrá crear un grupo de amigos de su lista de amigos especificando un nombre para el grupo.</p></td>
 </tr>
<tr>
  <td>4</td>
  <td>Usuario móvil o web</td>
  <td>Administración grupos (Optional) - Eliminar grupo (Kernel)</td>
  <td><p>El usuario podrá eliminar un grupo que haya creado anteriormente.</p></td>
 </tr>
<tr>
  <td>5</td>
  <td>Usuario móvil o web</td>
  <td>Administración grupos (Optional) - Añadir amigo al grupo (Kernel)</td>
  <td><p>Si el usuario ha creado un grupo anteriormente podrá añadir un amigo de su lista de contactos a ese grupo.</p></td>
 </tr>
<tr>
  <td>6</td>
  <td>Usuario móvil o web</td>
  <td>Administración grupos (Optional) - Eliminar amigo del grupo (Kernel)</td>
  <td><p>El usuario podrá sacar un amigo que se encuentre actualmente en uno de los grupos que tiene creados.</p></td>
 </tr>
<tr>
  <td>7</td>
  <td>Usuario móvil o web</td>
  <td>Administración grupos (Optional) - Editar perfil del grupo (Kernel)</td>
  <td><p>El usuario podrá cambiar la imagen o nombre de un grupo que el halla creado.</p></td>
 </tr>
<tr>
  <td>8</td>
  <td>Usuario móvil o web</td>
  <td>Escribir mensaje a amigo o grupo (Kernel)</td>
  <td><p>El usuario podrá escribir un mensaje a un amigo o grupo sea que la conversación ya estaba establecida o no.</p></td>
 </tr>
<tr>
  <td>9</td>
  <td>Usuario móvil o web</td>
  <td>Editar perfil (Kernel)</td>
  <td><p>El usuario podrá editar la información de su perfil que ven otros usuarios (imagen, nombre, teléfono).</p></td>
 </tr>
<tr>
  <td>10</td>
  <td>Usuario móvil o web</td>
  <td>Añadir red social (Optional)</td>
  <td><p>El usuario podrá añadir una red social (Facebook, WhatsApp) para invitar a los amigos que estén registrados a añadir la aplicación o para contactar automáticamente con otros amigos que estén en esa red social y que tengan descargada la aplicación.</p></td>
 </tr>
<tr>
  <td>11</td>
  <td>Usuario móvil o web</td>
  <td>Buscar amigo o grupo (Kernel)</td>
  <td><p>El usuario podrá buscar un amigo o grupo por nombre que se encuentre en su lista de contactos o de grupos.</p></td>
 </tr>
<tr>
  <td>12</td>
  <td>Usuario móvil o web, Otro subsistema</td>
  <td>Compartir imagen, audio, video o url a amigo o grupo por plataforma propia de la aplicación o por redes sociales. (Optional)</td>
  <td><p>El usuario o otro sistema podrá compartir una imagen, audio, video o url a un amigo o grupo ya sea por el sistema de mensajería de la aplicación o por una de las redes sociales que el usuario tiene añadidas.</p></td>
 </tr>
</table>

<h4>Diagrama de Caso de Uso</h4>
<a href=""http://i754.photobucket.com/albums/xx188/hank8617/Use%20Case%2002%20-%20Subsistema%20de%20Administracioacuten%20Social.jpg" target="_blank"><img src="http://i754.photobucket.com/albums/xx188/hank8617/Use%20Case%2002%20-%20Subsistema%20de%20Administracioacuten%20Social.jpg"/></a>

<h3>Subsistema de Ubicación Inteligente</h3>

<table>
 <tr>
   <td colspan="4"><b>Descripción del Subsistema</b></td>
 </tr>
 <tr>
  <td colspan="4"><p align="justify">Subsistema encargado de gestionar las operaciones asociadas con análisis y consumo de elementos en mapas (rutas, puntos de interés, zonas); así como de calcular y presentar de forma amigable métricas sobre rendimiento de los viajes/recorridos que haga un usuario.</p></td>
 </tr>
 <tr>
   <td colspan="4"><b>Casos de Uso</b></td>
 </tr> 
 <tr>
  <td>#</td>
  <td width="20%">Actor</td>
  <td width="25%">Nombre</td>
  <td width="55%">Descripción</td>
 </tr>
<tr>
  <td>1</td>
  <td>Usuario móvil</td>
  <td>Consultar ruta óptima  entre 2 puntos (Optional) - Optimización de rutas y resultados (cercanía, tiempo, favor ciclorutas) (Kernel)</td>
  <td><p>Un usuario móvil puede consultar la ruta óptima entre 2 puntos en base a una serie de parámetros para optimizarla. Decidiendo posteriormente por ejemplo, iniciar un viaje u organizar un recorrido.</p></td>
 </tr>
<tr>
  <td>2</td>
  <td>Usuario móvil o web</td>
  <td>Consultar puntos  de interés (alquiler, taller, tiendas, zonas inseguras) (Kernel) - Optimización de rutas y resultados (cercanía, tiempo, favor ciclorutas) (Kernel)</td>
  <td><p>Un usuario móvil o web, puede consultar puntos de interés con ciertas parametrizaciones, como que tipo de sitios quiere ver y filtros para optimizar la búsqueda y resultados presentados</p></td>
 </tr>
<tr>
  <td>3</td>
  <td>Usuario móvil</td>
  <td>Iniciar/terminar viaje o recorrido (Optional) - Viaje individual (Optional)</td>
  <td><p>Un usuario móvil inicia su recorrido, el sistema debe iniciar a recopilar datos de ubicacion y dispara tareas de recolección de Métricas e informar puntos de interés.</p></td>
 </tr>
<tr>
  <td>4</td>
  <td>Usuario móvil</td>
  <td>Iniciar/terminar viaje o recorrido (Optional) - Viaje grupal (Optional)</td>
  <td><p>Un conjunto de usuarios móviles inician un viaje en conjunto, como mínimo el sistema debe presentar a sus acompañantes en el recorrido y una forma de comunicacion (mensajeria instantanea, envio de audios)</p></td>
 </tr>
<tr>
  <td>5</td>
  <td>Usuario móvil</td>
  <td>Iniciar/terminar viaje o recorrido (Optional) - Informar puntos de interés cercanos (Optional)</td>
  <td><p>Tras iniciar un recorrido, un usuario móvil recibira información sobre puntos de interés cercanos antes y/o durante su recorrido</p></td>
 </tr>
<tr>
  <td>6</td>
  <td>Usuario móvil</td>
  <td>Guardar historial y Métricas de viaje (Optional)</td>
  <td><p>Tras finalizar un viaje o recorrido, un usuario móvil puede almacenar su historial y Métricas de viaje</p></td>
 </tr>
<tr>
  <td>7</td>
  <td>Usuario móvil</td>
  <td>Reportar zonas accidentadas o inseguras (Optional)</td>
  <td><p>Un usuario o conjunto de usuarios puede reportar sobre accidentes o incidentes de seguridad en una zonal de la ciudad/via</p></td>
 </tr>
<tr>
  <td>8</td>
  <td>Otro subsistema (disparado por información de direccion de los usuarios proveedores de productos y servicios)</td>
  <td>Administrar puntos de interés (Kernel)</td>
  <td><p>Se generan puntos de interés (marcadores sobre un mapa, con información asociada) apartir de información de perfiles como direcciones ( dadas por los proveedores de servicios y productos) o reportes de sitios o zonas (dados por los usuarios).</p></td>
 </tr>
<tr>
  <td>9</td>
  <td>Usuario móvil</td>
  <td>Iniciar/terminar viaje o recorrido (Optional) - Calcular Métricas (Optional)</td>
  <td><p>Calcular la Distancia, el Tiempo, las Calorías, la Velocidad y la Elevación de un recorrido.</p></td>
 </tr>
<tr>
  <td>10</td>
  <td>Usuario móvil</td>
  <td>Consultar Métricas (Optional)</td>
  <td><p>Consultar las métricas calculadas para un recorrido en particular.</p></td>
 </tr>
<tr>
  <td>11</td>
  <td>Usuario móvil</td>
  <td>Consultar Métricas Históricas (Optional)</td>
  <td><p>Consultar el historial de métricas de todos los recorridos, obteniendo promedios para cada métrica.</p></td>
 </tr>
</table>

<h4>Diagrama de Caso de Uso</h4>
<a href="http://i754.photobucket.com/albums/xx188/hank8617/Use%20Case%2006%20-%20Subsistema%20de%20Ubicacioacuten%20Inteligente.png" target="_blank"><img src="http://i754.photobucket.com/albums/xx188/hank8617/Use%20Case%2006%20-%20Subsistema%20de%20Ubicacioacuten%20Inteligente.png"/></a>


<h3>Subsistema de Administración de Recorridos</h3>

<table>
 <tr>
   <td colspan="4"><b>Descripción del Subsistema</b></td>
 </tr>
 <tr>
  <td colspan="4"><p align="justify">Este subsistema le permite a los usuarios organizar recorridos en bicicleta e invitar a un grupo de amigos a participar en este.</p></td>
 </tr>
 <tr>
   <td colspan="4"><b>Casos de Uso</b></td>
 </tr> 
 <tr>
  <td>#</td>
  <td width="20%">Actor</td>
  <td width="25%">Nombre</td>
  <td width="55%">Descripción</td>
 </tr>
<tr>
  <td>1</td>
  <td>Usuario móvil o web</td>
  <td>Programar salida (Kernel)</td>
  <td><p>El usuario ingresa los datos que describen un recorrido:

Nombre de ruta;
Inicio - fin;
Hora;
Fecha;
Tipo de ruta: corta, de medio dia, dia completo;
Los destinos, itinerarios o trayectos a recorrer;
Medidas a adoptar para preservar el entorno en el que la actividad se realiza;
Medidas de seguridad previstas.

Lo anterior con el fin de que otros usuarios lo conozcan y puedan participar. El recorrido puede quedar publico o privado.</p></td>
 </tr>
<tr>
  <td>3</td>
  <td>Usuario móvil o web</td>
  <td>Seleccionar personas a invitar (Kernel)</td>
  <td><p>Luego de describir el recorrido, el usuario puede enviar una invitación de participación a otros usuarios que formen parte de su grupo de amigos para que se unan al recorrido.</p></td>
 </tr>
<tr>
  <td>5</td>
  <td>Usuario móvil o web</td>
  <td>Confirmar asistencia (Kernel)</td>
  <td><p>Cuando el usuario ha sido invitado a participar en un recorrido, tendrá la opción de confirmar la asistencia, esto permitirá ir revisando las personas que harán parte del recorrido.</p></td>
 </tr>
<tr>
  <td>4</td>
  <td>Otro sistema</td>
  <td>Enviar notificaciones (Kernel)</td>
  <td><p>El sistema enviará notificaciones a los usuarios cuando han sido invitados a participar en un recorrido, o cuando el usuario ya ha confirmado su participación y se acerca la fecha de salida.</p></td>
 </tr>
<tr>
  <td>6</td>
  <td>Usuario móvil o web</td>
  <td>Consultar próximas salidas (Kernel)</td>
  <td><p>Para todos los usuarios estará disponible la lista rutas que han sido creadas como públicas, en donde tendrán la opción de unirse al recorrido.</p></td>
 </tr>
</table>

<h4>Diagrama de Caso de Uso</h4>
<a href="http://i754.photobucket.com/albums/xx188/hank8617/Use%20Case%2007%20-%20Subsistema%20de%20Administracioacuten%20de%20recorridos.jpg" target="_blank"><img src="http://i754.photobucket.com/albums/xx188/hank8617/Use%20Case%2007%20-%20Subsistema%20de%20Administracioacuten%20de%20recorridos.jpg"/></a>

<h3>Subsistema de Personalización de Bicicletas</h3>

<table>
 <tr>
   <td colspan="4"><b>Descripción del Subsistema</b></td>
 </tr>
 <tr>
  <td colspan="4"><p align="justify">Este subsistema permite a los usuarios armar estructuralmente una bicicleta , en el cual se seleccionara un core (marco) y sobre el se irán adaptando las diferentes partes al core. También se encargara de la gestión de compra de la bicicleta armada 				.</p></td>
 </tr>
 <tr>
   <td colspan="4"><b>Casos de Uso</b></td>
 </tr> 
 <tr>
  <td>#</td>
  <td width="20%">Actor</td>
  <td width="25%">Nombre</td>
  <td width="55%">Descripción</td>
 </tr>
 <tr>
  <td>1</td>
  <td>Usuario móvil o web, Proveedor de Servicios o Artículos</td>
  <td>Personalizador(optional) - selector de marco (Kernel)</td>
  <td><p>Permite al usuario adicionar partes de la bicicleta al marco(core) seleccionado</p></td>
 </tr>
<tr>
  <td>2</td>
  <td>Usuario móvil o web, Proveedor de Servicios o Artículos</td>
  <td>Personalizador(optional) - Gestion de productos(kernel)</td>
  <td><p>Permite al usuario gestionar los productos que selecciona para personalizar la bicicleta.</p></td>
 </tr>
<tr>
  <td>3</td>
  <td>Usuario móvil o web, Proveedor de Servicios o Artículos</td>
  <td>Personalizador(optional) - Administrar Configuración(kernel)</td>
  <td><p>Permite al usuario guardar una configuración de la bicicleta armada, para que pueda retomar la configuración y continué con la  personalización .</p></td>
 </tr>
<tr>
  <td>5</td>
  <td>Usuario móvil o web, Proveedor de Servicios o Artículos</td>
  <td>Personalizador(optional) - Consultar facturación (autenticación) (Kernel) - Autenticar usando red social (Kernel)</td>
  <td><p>Permite al usuario consultar las facturas de los productos que a adquirido a través de la aplicación.</p></td>
 </tr>
<tr>
  <td>6</td>
  <td>Proveedor de Servicios o Artículos</td>
  <td>Personalizador(optional) - Administrar productos (Kernel)</td>
  <td><p>Permite al proveedor de servicios administrar los productos que se esten publicados en la aplicación</p></td>
 </tr>
<tr>
</table>


<h4>Diagrama de Caso de Uso</h4>
<a href="http://i844.photobucket.com/albums/ab7/MARTIN3280/Use%20Case%20-%20Personalizacioacuten%20de%20Bicicletas_zpsioleazds.jpg" target="_blank"><img src="http://i844.photobucket.com/albums/ab7/MARTIN3280/Use%20Case%20-%20Personalizacioacuten%20de%20Bicicletas_zpsioleazds.jpg"/></a>



<h3>Subsistema de Gamification</h3>

<table>
 <tr>
   <td colspan="4"><b>Descripción del Subsistema</b></td>
 </tr>
 <tr>
  <td colspan="4"><p align="justify">Este subsistema permite que el usuario complemente la actividad del ciclismo, haciendo que cada recorrido sea un juego en el que se recompensa con puntos de acuerdo a las métricas obtenidas en: velocidad, tiempo recorrido, calorías quemadas, entre otros, permitiendo alcanzar logros o retos, con lo que se consigue descuentos o premios. Teniendo en cuenta que el usuario puede pertenecer a un grupo o varios grupos de amigos, se tiene un escalafón de logros obtenidos por cada miembro con el fin de motivar a los usuarios e incentivar en el alcance de los logros.				  </p></td>
 </tr>
 <tr>
   <td colspan="4"><b>Casos de Uso</b></td>
 </tr> 
 <tr>
  <td>#</td>
  <td width="20%">Actor</td>
  <td width="25%">Nombre</td>
  <td width="55%">Descripción</td>
 </tr>
 <tr>
  <td>1</td>
  <td>Administrator</td>
  <td>Parametrización de retos(Kernel)</td>
  <td><p>El administrador del sistema parametriza un conjunto de retos utilizando formulas sobre las métricas que toma/calcula el sistema.</p></td>
 </tr>
<tr>
  <td>2</td>
  <td>Sistema ( evento fin de viaje, tarea programada)</td>
  <td>Comparación metricas (Kernel)</td>
  <td><p>Tras finalizado un recorrido, el sistema compara las métricas del usuario contra los logros o retos parametrizados y evalúa el cumplimiento de uno o más retos por parte del usuario.</p></td>
 </tr>
<tr>
  <td>3</td>
  <td>Sistema ( evento fin de viaje, tarea programada)</td>
  <td>Comparación metricas (Kernel)</td>
  <td><p>El sistema compara los retos alcanzado por el usuario con el de su grupo de amigos y los presenta de forma ordenada</p></td>
 </tr>
<tr>
  <td>4</td>
  <td>Sistema ( evento fin de viaje, tarea programada)</td>
  <td>Puntuación retos (Kernel)</td>
  <td><p>Adicional a la satisfacción del cumplimiento del reto, el sistema puede asociarle a cada reto un conjunto de puntos que acumulados corresponden a recompensas (descuentos, boletas, bonos, etc.)</p></td>
 </tr>
<tr>
  <td>5</td>
  <td>Sistema ( evento fin de viaje, tarea programada)</td>
  <td>Notificación de retos (Kernel) - Validar credenciales (autenticación) (Kernel) - Autenticar usando red social (Kernel)</td>
  <td><p>El sistema notifica al usuario los retos alcanzados una vez evaluado el cumplimiento del reto.</p></td>
 </tr>
<tr>
  <td>6</td>
  <td>Usuario móvil</td>
  <td>Consultar retos(Kernel)</td>
  <td><p>Un usuario debe poder consultar los retos alcanzados o por alcanzar en el sistema.</p></td>
 </tr>
<tr>
  <td>7</td>
  <td>Usuario móvil</td>
  <td>Cambio de puntos(Kernel)</td>
  <td><p>De implementarse el caso de "recompensar a usuario por alcanzar reto", un usuario puede hacer efectivas sus recompensas cambiando puntos por la recompensa, ( ya se virtual o física).</p></td>
 </tr>
</table>


<h4>Diagrama de Caso de Uso</h4>
<a href="http://i754.photobucket.com/albums/xx188/hank8617/Use%20Cases%20v3/Use%20Case%20-%20Gamificacion%20Revisado.png" target="_blank"><img src="http://i754.photobucket.com/albums/xx188/hank8617/Use%20Cases%20v3/Use%20Case%20-%20Gamificacion%20Revisado.png"/></a>

<h3>Subsistema de Generación de Reportes</h3>

<table>
 <tr>
   <td colspan="4"><b>Descripción del Subsistema</b></td>
 </tr>
 <tr>
  <td colspan="4"><p align="justify">Subsistema encargado de la generación de reportes para consulta de métricas de los recorridos y sus estadísticas.</p></td>
 </tr>
 <tr>
   <td colspan="4"><b>Casos de Uso</b></td>
 </tr> 
 <tr>
  <td>#</td>
  <td width="20%">Actor</td>
  <td width="25%">Nombre</td>
  <td width="55%">Descripción</td>
 </tr>
 <tr>
  <td>1</td>
  <td>Usuario móvil</td>
  <td>Generar reportes (Kernel) - Registro local (Optional)</td>
  <td><p>Generar un reporte que permita conocer los kilómetros recorridos, lugares visitados (lugares origen y destino), horas del día de desplazamiento, tiempo empleado, calorías quemadas, paradas realizadas y velocidad promedio para todos los recorridos realizados durante un rango de fechas elegido por el usuario.</p></td>
 </tr>
</table>

<h4>Diagrama de Caso de Uso</h4>
<a href="http://i754.photobucket.com/albums/xx188/hank8617/Use%20Cases%20v3/Use%20Case%20-%20Gestioacuten%20de%20Reportes.png" target="_blank"><img src="http://i754.photobucket.com/albums/xx188/hank8617/Use%20Cases%20v3/Use%20Case%20-%20Gestioacuten%20de%20Reportes.png"/></a>

<h2><a href="https://docs.google.com/spreadsheets/d/1td20cNXDJB8wUVTCfeQihj4COliWPzPlcs0gSoXW1qA/pubhtml?gid=53809595&single=true" target="_blank">Matriz de Subsistemas vs Segmentos de Clientes</a></h2>