<h2>Subsistema de Seguridad</h2>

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
  <td><p>Un usuario web tiene la posibilidad de registrarse en cualquiera de los productos de la línea utilizando una cuenta nueva. Se obliga a un usuario móvil a utilizar registro utilizando una red social. (no puede registro local)</p></td>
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
  <td><p>Un usuario móvil o web tiene la posibilidad de cerras su sesión en cualquiera de los productos de la línea. Así como se deben manejar time-outs y periodos de expiracion para tokens de autenticacion.</p></td>
 </tr>
<tr>
  <td>9</td>
  <td>Usuario móvil o web, Proveedor de Servicios o Artículos</td>
  <td>Recuperar contraseña (Kernel)</td>
  <td><p>Un usuario móvil o web tiene la posibilidad de recuperar su contraseña desde cualquiera de los productos de la línea. </p></td>
 </tr>
</table>


<h3>Diagrama de Caso de Uso</h3>
<img src="http://i844.photobucket.com/albums/ab7/MARTIN3280/Subsistema%20de%20Seguridad%20_zpsrf60iv5f.jpg">

<h2>Subsistema de Recomendaciones</h2>

<table>
 <tr>
   <td colspan="4"><b>Descripción del Subsistema</b></td>
 </tr>
 <tr>
  <td colspan="4"><p align="justify">Este subsistema proporciona a los usuarios (Web o móvil) una serie de sugerencias personalizadas sobre proveedores, productos o servicios, por medio del procesamiento de datos sobre: calificaciones que se han realizado a proveedores o artículos, comentarios e información de perfil de los usuarios, con lo que se logra encuentrar un subconjunto de ítems que pueden resultar de interés para el usuario.</p></td>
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
  <td>Usuario móvil o webos</td>
  <td>Registro (Kernel) - Registro local (Optional)</td>
  <td><p> Luego de realizar una compra (subsistema venta/compra) el usuario puede dar una valoración entre 0 y 5 al producto, e ingresar un comentario que describa su opinión sobre el mismo.</p></td>
 </tr>
<tr>
  <td>2</td>
  <td>Usuario móvil o web, Proveedor de Servicios o Artículos</td>
  <td>Registro (Kernel) - Registro usando red social (Kernel)</td>
  <td><p> Luego de realizar una compra (subsistema venta/compra) el usuario puede dar una valoración entre 0 y 5 al proveedor, e ingresar un comentario que describa su opinión sobre el mismo.</p></td>
 </tr>
<tr>
  <td>3</td>
  <td>Otro subsistema</td>
  <td>Registro (Kernel) - Cifrar mensaje o paquete (encriptación) (Kernel)</td>
  <td><p> Cada periodo de tiempo se ejecutará una tarea para el procesamiento de datos (comentarios, valoraciones, perfil de usuario), que permita establecer grupos de usuarios con las mismas preferencias, con lo que se realizarán recomendaciones a cada usuario de acuerdo a sus gustos. </p></td>
 </tr>
<tr>
  <td>4</td>
  <td>Usuario móvil o web, Proveedor de Servicios o Artículos</td>
  <td>Login (Kernel) - Validar credenciales (autenticación) (Kernel) - Autenticar local (Optional)</td>
  <td><p>Cuando el usuario ingresa a la aplicación podrá observar la lista de productos que según su preferencias pueden ser de interés.</p></td>
 </tr>
  </table>

<h3>Diagrama de Caso de Uso</h3>
<img src="http://i754.photobucket.com/albums/xx188/hank8617/Use%20Case%2003%20-%20Subsistema%20de%20Recomendaciones.jpg">




<h2>Subsistema de  Compra/Venta</h2>

<table>
 <tr>
   <td colspan="4"><b>Descripción del Subsistema</b></td>
 </tr>
 <tr>
  <td colspan="4"><p align="justify">Este subsistema se encarga de la gestión de compra y venta de artículos, ya sea por parte de una persona natural o una persona juridica; a la vez permitirá a los proveedores llevar el control de sus ventas, así como toda la documentación relacionada con el cierre de una venta.</p></td>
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
  <td>Buscar producto(optional)</td>
  <td><p> El usuario podrá ingresar a la aplicación y filtrar los productos de acuerdo a una categoria  </p></td>
 </tr>
<tr>
  <td>2</td>
  <td>Usuario móvil o web</td>
  <td>Listrar productos (optional)</td>
  <td><p> el usuario podrá ver los productos que se ajustan de acuerdo a los criterios de búsqueda   </p></td>
 </tr>
<tr>
  <td>3</td>
  <td>Usuario móvil o web</td>
  <td>Iniciar carrito de venta (optional)</td>
  <td><p>El usuario podrá crear un carrito de compra en el cual se incluyen los productos que se seleccionan  </p></td>
 </tr>
<tr>
  <td>4</td>
  <td>Usuario móvil o web</td>
  <td>Agregar productos al carrito de compra(optional)</td>
  <td><p>El usuario podrá seleccionar un producto e ir agregandolo a su carritro de compras   </p></td>
 </tr>
<tr>
  <td>5</td>
  <td>Usuario móvil o web</td>
  <td>Eliminar productos (optional)</td>
  <td><p>El usuario podrá eliminar cualquier producto de su carrito de compra   </p></td>
 </tr>
<tr>
  <td>6</td>
  <td>Usuario móvil o web, Proveedor de Servicios o Artículos</td>
  <td>Compra de productos (optional)</td>
  <td><p>El usuario podrá concluir con el proceso de compra al pagar por los artículos que se encuentren en el carrito.</p></td>
 </tr>
<tr>
  <td>7</td>
  <td>Usuario móvil o web</td>
  <td>transacción bancaria (optional)</td>
  <td><p>El usuario podrá efectuar la transacción de pago de los productos que previamente han sido seleccionados.</p></td>
 </tr>
<tr>
  <td>8</td>
  <td> Proveedor de Servicios o bicicletas personalizadas (Vendedor)</td>
  <td>Solicitud de venta (optional)</td>
  <td><p>El proveedor de servicios podrá enviar la solicitud para que sus productos se exhiban en la aplicación.</p></td>
 </tr>
<tr>
  <td>9</td>
  <td>Proveedor de Servicios o bicicletas personalizadas (Vendedor)</td>
  <td>Crear productos (optional)</td>
  <td><p>El proveedor podrá modificar los productos que previamente ya han sido registrados.</p></td>
 </tr>

<tr>
  <td>9</td>
  <td>Proveedor de Servicios o bicicletas personalizadas (Vendedor)</td>
  <td>Modificar productos (Kernel)</td>
  <td><p>El proveedor podrá eliminar uno de sus productos que estan publicados.</p></td>
 </tr>

<tr>
  <td>9</td>
  <td>Proveedor de Servicios o bicicletas personalizadas (Vendedor)</td>
  <td>Eliminar productos (Kernel)</td>
  <td><p>El proveedor podrá recibir la solicitud de compra por parte de un usuario .</p></td>
 </tr>

<tr>
  <td>9</td>
  <td>Proveedor de Servicios o bicicletas personalizadas (Vendedor)</td>
  <td>Solicitud de Proceso de compra(Kernel)</td>
  <td><p>El proveedor podrá aprobar o negar la solicitud de compra de uno o varios artículos.</p></td>
 </tr>

<tr>
  <td>9</td>
  <td>Proveedor de Servicios o bicicletas personalizadas (Vendedor)</td>
  <td>Solicitud de compra (Kernel)</td>
  <td><p>El proveedor podrá aprobar o negar la solicitud de compra de uno o varios artículos.</p></td>
 </tr>

<tr>
  <td>9</td>
  <td>Proveedor de Servicios o bicicletas personalizadas (Vendedor)</td>
  <td>Certificados de Compra (Kernel)</td>
  <td><p>El proveedor podrá entregar certificados cuando se concreta una compra.</p></td>
 </tr>
</table>


<h3>Diagrama de Caso de Uso</h3>
<img src="http://i754.photobucket.com/albums/xx188/hank8617/Use%20Case%2004%20-%20Subsistema%20de%20Compra-Venta.png">








<h2>Subsistema de Noticias</h2>

<table>
 <tr>
   <td colspan="4"><b>Descripción del Subsistema</b></td>
 </tr>
 <tr>
  <td colspan="4"><p align="justify">Este subsistema se encarga de presentar las noticias del mundo del ciclismo a los usuarios de la aplicación dándole la opción de filtrarlas. También proporciona  al administrador del sistema la posibilidad de administrar las noticias que se presentan a los usuarios y definir los servicios proveedores de noticias.				  </p></td>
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
  <td>Usuario móvil o web,Otros susbsistemas</td>
  <td>Consultar noticias (Kernel)</td>
  <td><p>El usuario o otros subsistemas podrán consultar las últimas noticias del mundo del ciclismo.     </p></td>
 </tr>
<tr>
  <td>2</td>
  <td>Usuario móvil o web, Proveedor de Servicios o Artículos</td>
  <td>Busqueda especifica (optional)</td>
  <td><p>El usuario podrá realizar una búsqueda específica de noticias filtrando por nombre, fecha y/o país.    </p></td>
 </tr>
<tr>
  <td>3</td>
  <td>Administrador del sistema</td>
  <td>Noticias (Kernel) - Priorizar noticias  (Kernel)</td>
  <td><p> El administrador del sistema podrá priorizar las noticias que sean consultadas de servicios proveedores de noticias. Esta priorización podrá ser utilizada para definir el orden en el que aparecen las noticias. </p></td>
 </tr>
<tr>
  <td>4</td>
  <td>Administrador del sistema</td>
  <td>Noticias (Kernel) - publicar noticia(Kernel)</td>
  <td><p> El administrador del sistema podrá definir si una noticia consultada de los servicios proveedores de noticias es publicada para que la vean los usuarios de la aplicación.  </p></td>
 </tr>
<tr>
  <td>5</td>
  <td>Administrador del sistema</td>
  <td>Noticias (Kernel) - editar noticia (Kernel) - Autenticar usando red social (Kernel)</td>
  <td><p>El administrador podrá editar una noticia que haya sido consultada por medio de los servicios proveedores de noticias.   </p></td>
 </tr>
<tr>
  <td>6</td>
  <td>Administrador del sistema</td>
  <td>Noticias (Kernel) - eliminar noticia(Kernel)</td>
  <td><p>El administrador del sistema podrá eliminar un noticia para que ya no pueda ser ni editada ni visualizada por los usuarios.    </p></td>
 </tr>
<tr>
  <td>7</td>
  <td>Administrador del sistema</td>
  <td>Noticias (Kernel) - definir noticia  (Kernel)</td>
  <td><p> El administrador del sistema podrá definir cuales son los servicios proveedores de noticias de la aplicación.  </p></td>
 </tr>
</table>


<h3>Diagrama de Caso de Uso</h3>
<img src="http://i754.photobucket.com/albums/xx188/hank8617/Use%20Case%2005%20-%20Subsistema%20de%20Noticias.jpg">














<h2>Subsistema de Administración Social</h2>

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

<h3>Diagrama de Caso de Uso</h3>
<img src="http://i754.photobucket.com/albums/xx188/hank8617/Use%20Case%2002%20-%20Subsistema%20de%20Administracioacuten%20Social.jpg">

<h2>Subsistema de Ubicación Inteligente</h2>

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

<h3>Diagrama de Caso de Uso</h3>
<img src="http://i754.photobucket.com/albums/xx188/hank8617/Use%20Case%2006%20-%20Subsistema%20de%20Ubicacioacuten%20Inteligente.png">


<h2>Subsistema de Administración de Recorridos</h2>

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

<h3>Diagrama de Caso de Uso</h3>
<img src="http://i754.photobucket.com/albums/xx188/hank8617/Use%20Case%2007%20-%20Subsistema%20de%20Administracioacuten%20de%20recorridos.jpg">

<h2>Subsistema de PQR</h2>

<table>
 <tr>
   <td colspan="4"><b>Descripción del Subsistema</b></td>
 </tr>
 <tr>
  <td colspan="4"><p align="justify">Subsistema encargado de gestionar y respoder solicitudes de peticiones quejas o recursos , ante hechos que se consideren que afecta los intereses particulares de los usuarios de la aplicaciones movil y web.</p></td>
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
  <td>Queja por la atencion(optional)</td>
  <td><p>Enviar queja ante la insatisfacción de la conducta de un servidor.</p></td>
 </tr>
<tr>
  <td>2</td>
  <td>Usuario móvil o web</td>
  <td>Petición condiciones del servicio(optional) - Gestion de productos(kernel)</td>
  <td><p>Enviar solicitud cuando se requiere que se haga modificación a las condiciones del contrato establecido.</p></td>
 </tr>
<tr>
  <td>3</td>
  <td>Usuario móvil o web</td>
  <td>Envio de queja(optional)</td>
  <td><p>Enviar de queja ante la inconformidad con los servicios prestados</p></td>
 </tr>
<tr>
  <td>5</td>
  <td>Administrador del sistema</td>
  <td>Peticion(Kernel)</td>
  <td><p>Registro de petición hecha por un usuario en las diferentes plataformas.</p></td>
 </tr>
<tr>
  <td>6</td>
  <td>Administrador del sistema</td>
  <td>Analisis de la queja(Kernel)</td>
  <td><p>Analisis de la queja realizada y respuesta ante dicha queja</p></td>
 </tr>
<tr>
<tr>
  <td>6</td>
  <td>Administrador del sistema</td>
  <td>Modificar estado de queja(optional)</td>
  <td><p>Modificar el estado de la queja de pendiente a resuelta</p></td>
 </tr>
<tr>






<h2>Subsistema de Administración de datos maestro </h2>

<table>
 <tr>
   <td colspan="4"><b>Descripción del Subsistema</b></td>
 </tr>
 <tr>
  <td colspan="4"><p align="justify"> Subsistema encargado de gestionar las Entidades de Negocio, tales como Usuarios, Publicaciones y Roles y permisos. El Subsistema permite la creación, consulta, modificación y eliminación de dichas entidades.				 </p></td>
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
  <td>SuperAdmin, Otro subsistema (redes)</td>
  <td>Gestion de usuarios (Kernel)</td>
  <td><p>  Crear, Consultar, Modificar y Eliminar usuarios en el repositorio de datos.   </p></td>
 </tr>
<tr>
  <td>2</td>
  <td>SuperAdmin, Otro subsistema (compra y venta)</td>
  <td>Gestion de publicaciones (Kernel)</td>
  <td><p> Crear, Consultar, Modificar y Eliminar publicaciones en el repositorio de datos.   </p></td>
 </tr>
<tr>
  <td>3</td>
  <td>SuperAdmin, Otro Subsistema (seguridad)</td>
  <td>Gestor de permisos (Kernel)</td>
  <td><p>Crear, Consultar, Modificar y Eliminar roles y los permisos que estos tienen sobre las tablas en el repositorio de datos.  </p></td>
 </tr>
<tr>
  <td>4</td>
  <td>Usuario móvil o web, Proveedor de Servicios o Artículos</td>
  <td>Login (Kernel) - Validar credenciales (autenticación) (Kernel) - Autenticar local (Optional)</td>
  <td><p>   </p></td>
 </tr>

</table>


<h3>Diagrama de Caso de Uso</h3>
<img src="http://i844.photobucket.com/albums/ab7/MARTIN3280/Subsistema%20de%20Seguridad%20_zpsrf60iv5f.jpg">









</table>





<h3>Diagrama de Caso de Uso</h3>
<img src="http://i844.photobucket.com/albums/ab7/MARTIN3280/Use%20Case%20-%20Personalizacioacuten%20de%20Bicicletas_zpsioleazds.jpg">

<h2><a href="https://docs.google.com/spreadsheets/d/1td20cNXDJB8wUVTCfeQihj4COliWPzPlcs0gSoXW1qA/pubhtml?gid=1661146668&single=true" target="_blank">Matriz de Subsistemas vs Segmentos de Clientes</a></h2>