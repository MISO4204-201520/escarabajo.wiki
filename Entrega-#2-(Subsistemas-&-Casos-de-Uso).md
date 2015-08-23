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


<h3>Caso de Uso</h3>
<img src="http://i754.photobucket.com/albums/xx188/hank8617/Use%20Case%2001%20-%20Subsistema%20de%20Seguridad%20.png">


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

<h3>Caso de Uso</h3>
<img src="http://i754.photobucket.com/albums/xx188/hank8617/Use%20Case%2002%20-%20Subsistema%20de%20Administracioacuten%20Social.jpg">
