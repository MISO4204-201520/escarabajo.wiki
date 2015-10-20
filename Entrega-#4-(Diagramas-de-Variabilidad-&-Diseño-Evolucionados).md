Para mayor resolución de las imágenes, dar click sobre estas.

<h2><i>Diagrama de Variabilidad</i></h2>

<a href="http://i754.photobucket.com/albums/xx188/hank8617/Diagramas%20Diseno%20v5/Diagrama%20variabilidad.png" target="_blank"><img src="http://i754.photobucket.com/albums/xx188/hank8617/Diagramas%20Diseno%20v5/Diagrama%20variabilidad.png"/></a>

<h2><i>Diagrama de Clases</i></h2>

<a href="http://i754.photobucket.com/albums/xx188/hank8617/Diagramas%20Diseno%20v5/Diagrama%20de%20clases.jpg" target="_blank"><img src="http://i754.photobucket.com/albums/xx188/hank8617/Diagramas%20Diseno%20v5/Diagrama%20de%20clases.jpg"/></a>

<h2><i>Diagrama de Componentes</i></h2>

<a href="http://i754.photobucket.com/albums/xx188/hank8617/Diagramas%20Diseno%20v5/Component%20Model%20Escarabajo.jpg" target="_blank"><img src="http://i754.photobucket.com/albums/xx188/hank8617/Diagramas%20Diseno%20v5/Component%20Model%20Escarabajo.jpg"/></a>

<h2><i>Diagrama de Despliegue</i></h2>

<a href="http://i754.photobucket.com/albums/xx188/hank8617/Diagrama%20Despliegue.png" target="_blank"><img src="http://i754.photobucket.com/albums/xx188/hank8617/Diagrama%20Despliegue.png"/></a>

<h2><i>Implementación de Variabilidad</i></h2>

<table>
 <tr>
  <td><b>Característica Variable</b></td>
  <td>Sitios -> Sitios Alquiler y Sitios Interés</td>
 <tr>
 <tr>
  <td><b>Tipo de Implementación</b></td>
  <td>Patrón de diseño</td>
 <tr>
 <tr>
  <td><b>Forma de Implementación</b></td>
  <td>Decorator / Interfaces</td>
 <tr>
 <tr>
  <td><b>Justificación</b></td>
  <td><p align="justify">El Proyecto Escarabajo provee la funcionalidad de ubicar sitios de alquiler de bicicletas (que previamente han sido cargados en el sistema) en un mapa, la variabilidad en éste componente se implementará a través de una interface (ISitio) en donde se definan características fijas para un sitio general y sea apta para cualquier tipo de sitio específico que necesite crearse en el sistema y no solo sitios de alquiler de bicicletas.<br>
  Clase que implemente una interfaz básica de sitio llamada ISitio.  Dicha clase la extendemos y la enriquecemos para crear un sitio específico de alquiler->Decorate. (esto crea una restricción de que alquiler requiere sitios).</p></td>
 <tr>
</table>
<br/>
<table>
 <tr>
  <td><b>Característica Variable</b></td>
  <td>Historial de Viajes</td>
 <tr>
 <tr>
  <td><b>Tipo de Implementación</b></td>
  <td>Patrón de diseño</td>
 <tr>
 <tr>
  <td><b>Forma de Implementación</b></td>
  <td>Decorator / Interfaces</td>
 <tr>
 <tr>
  <td><b>Justificación</b></td>
  <td><p align="justify">La aplicación provee la funcionalidad de consultar el historial de viajes realizados para cada usuario. La variabilidad para éste componente se implementará a través del patrón de diseño Decorator que permitirá extender la funcionalidad para incluir gráficas que permitan visualizar el comportamiento de determinadas métricas.</p></td>
 <tr>
</table>
<br/>
<table>
 <tr>
  <td><b>Característica Variable</b></td>
  <td>Gestión Usuario -> Redes Sociales ->  Enlazar proveedores de autenticación: Twitter y Facebook</td>
 <tr>
 <tr>
  <td><b>Tipo de Implementación</b></td>
  <td>Variability Realization Technique</td>
 <tr>
 <tr>
  <td><b>Forma de Implementación</b></td>
  <td>Optional Component Specialization</td>
 <tr>
 <tr>
  <td><b>Justificación</b></td>
  <td><p align="justify">El Proyecto Escarabajo provee la funcionalidad de registro a la aplicación a través de un formulario en donde se solicitan datos básicos al usuario, además puede o no ofrecer el registro a la aplicación a través de un enlace a proveedores como Twitter o Facebook. A través de esta técnica se busca reducir la dependencia con este tipo de componente.</p></td>
 <tr>
</table>
<br/>
<table>
 <tr>
  <td><b>Característica Variable</b></td>
  <td>Comunicación -> Compartir en redes sociales</td>
 <tr>
 <tr>
  <td><b>Tipo de Implementación</b></td>
  <td>Variability Realization Technique</td>
 <tr>
 <tr>
  <td><b>Forma de Implementación</b></td>
  <td>Aspectos</td>
 <tr>
 <tr>
  <td><b>Justificación</b></td>
  <td><p align="justify">En varios puntos de la aplicación es posible compartir un evento en redes sociales, por ejemplo: al iniciar un recorrido, al obtener una recompensa, al agregar a otra persona como amigo dentro de la aplicación, entre otros. Utilizar aspectos permitirá modificar cuando sea necesario la estructura de la notificación, su contenido, título, imagen o url.</p></td>
 <tr>
</table>
<br/>
<table>
 <tr>
  <td><b>Característica Variable</b></td>
  <td>Comunicación -> Notificaciones</td>
 <tr>
 <tr>
  <td><b>Tipo de Implementación</b></td>
  <td>Variability Realization Technique</td>
 <tr>
 <tr>
  <td><b>Forma de Implementación</b></td>
  <td>Optional architecture component<br>Interfaces<br>Lógica Condicional</td>
 <tr>
 <tr>
  <td><b>Justificación</b></td>
  <td><p align="justify">El Proyecto Escarabajo proveería una funcionalidad de manejo de notificaciones de eventos (inicio de recorrido, fecha de salida, invitación a recorrido) vía correo y popup.  Esta característica sería variable en la medida que sea incluida como componente en el aplicativo o no. De igual forma, el componente manejaría 2 proveedores de notificaciones que serían correo y popup que implementarán de un interfaz básica de notificación. Mediante lógica condicional se vería si el componente está o no incluido en la aplicación y de esta forma notificar de inmediato usando el componente.</p></td>
 <tr>
</table>
<br/>
<table>
 <tr>
  <td><b>Característica Variable</b></td>
  <td>Comunicación -> Gestión de Amigos</td>
 <tr>
 <tr>
  <td><b>Tipo de Implementación</b></td>
  <td>Variability Realization Technique</td>
 <tr>
 <tr>
  <td><b>Forma de Implementación</b></td>
  <td>Optional architecture component<br>Lógica Condicional</td>
 <tr>
 <tr>
  <td><b>Justificación</b></td>
  <td><p align="justify">La característica de gestión de amigos, dentro del Proyecto Escarabajo, consiste en definir listas de amigos que permitan acelerar el proceso de búsqueda e invitación de amigos a recorridos. Mediante un componente opcional y lógica condicional se espera lo siguiente: Si el componente está incluido, entonces se permiten crear listas de amigos, que se muestran en el proceso de invitación para hacerlo más simple. Si no está incluido, entonces el aplicativo muestra todos los usuarios, así quien crea el recorrido decide cuáles invitar uno a uno.</p></td>
 <tr>
</table>
<table>
 <tr>
  <td><b>Característica Variable</b></td>
  <td>Reportes</td>
 <tr>
 <tr>
  <td><b>Tipo de Implementación</b></td>
  <td>Patrón de diseño</td>
 <tr>
 <tr>
  <td><b>Forma de Implementación</b></td>
  <td>Desacoplamiento con interfaces</td>
 <tr>
 <tr>
  <td><b>Justificación</b></td>
  <td><p align="justify">Se plantea definir una interfaz IReporte, con los métodos básicos que debería soportar una clase, que genere reportes de un tipo específico (crear, presentar, guardar, etc.). Cada clase que genera reportes implementaría la interfaz básica de reportes y proveería la funcionalidad para un tipo de reporte específico.</p></td>
 <tr>
</table>
<table>
 <tr>
  <td><b>Característica Variable</b></td>
  <td>Configurador de Bicicletas</td>
 <tr>
 <tr>
  <td><b>Tipo de Implementación</b></td>
  <td>Variability Realization Technique</td>
 <tr>
 <tr>
  <td><b>Forma de Implementación</b></td>
  <td>Optional architecture component</td>
 <tr>
 <tr>
  <td><b>Justificación</b></td>
  <td><p align="justify">Proyecto Escarabajo provee la funcionalidad de configurar o personalizar bicicletas, esta funcionalidad puede estar presente o no en todos los productos. </p></td>
 <tr>
</table>