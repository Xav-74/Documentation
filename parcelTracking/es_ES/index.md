---
layout: default
title: Plugin de seguimiento de paquetes - Documentación
lang: es_ES
pluginId: parcelTracking
---

# Presentación

Este complemento te permite realizar el seguimiento de tus paquetes de las principales empresas de transporte francesas e internacionales (La Poste, Mondial Relay, Relais Colis, Colis Privé, Aliexpress, Shein, Amazon, eBay, FedEx, UPS, etc.) a través de tu cuenta de [**17Track**](https://www.17track.net/).

La cuenta gratuita de 17Track permite realizar el seguimiento de hasta **40 paquetes a la vez**, sin límite mensual: cada paquete archivado libera una plaza. El complemento archiva automáticamente los paquetes 15 días después de su entrega.

Algunas empresas de transporte (Mondial Relay, Colis Privé, etc.) solicitan un **código postal** para facilitar el seguimiento, información que la cuenta de 17Track no permite transmitir. Para estos transportistas, el complemento puede utilizar además la API de [**Ship24**](https://www.ship24.com) (opcional, con una oferta gratuita de 10 paquetes al mes).

> **Consejo**
>
> La **versión mínima de Jeedom** necesaria para que el complemento funcione correctamente es la **versión 4.4**
> El complemento ya es compatible con la **versión 4.6** de Jeedom, así como con las **versiones de Debian 12**

# Instalación

El complemento se instala como cualquier otro complemento en Jeedom, a través del Market.

# Configuración

## Configuración de 17track

1. Crea una cuenta gratuita en [www.17track.net](https://www.17track.net/) o utiliza tu cuenta actual
2. En la página de configuración del complemento, introduce el **correo electrónico** y la **contraseña** de tu cuenta de 17Track
3. Haz clic en el botón **Comprobar**: el complemento comprueba la conexión y muestra el número de envíos en seguimiento que hay actualmente en tu cuenta (40 como máximo)
4. La **lista de transportistas** procede directamente de 17Track. Se actualiza cada día mediante la tarea programada diaria, y puedes actualizarla en cualquier momento con el botón correspondiente.

## Parámetros de Ship24 (opcional)

Ship24 solo se utiliza para los transportistas que solicitan un código postal (Mondial Relay, Colis Privé, etc.). El resto de paquetes se siguen a través de 17Track.

1. Crea una cuenta gratuita en [www.ship24.com](https://www.ship24.com) y activa la oferta gratuita de la pestaña **Tracking API** (10 paquetes al mes, API incluida)
2. Copia tu clave API desde tu [panel de control de Ship24](https://dashboard.ship24.com/) y pégala en la configuración del plugin
3. Haz clic en el botón **Comprobar**: el complemento comprueba la clave y muestra el número de paquetes de Ship24 utilizados este mes
4. La **lista de transportistas de Ship24** se carga automáticamente al guardar la configuración y se actualiza a diario. El complemento asocia automáticamente los transportistas de 17Track a dicha lista. Puedes actualizarla en cualquier momento con el botón correspondiente.

> **Consejo**
>
> Solo la creación de un seguimiento consume la cuota de Ship24: las actualizaciones posteriores son gratuitas. Cuando se alcanza la cuota mensual, los nuevos paquetes se rastrean automáticamente a través de 17Track (sin código postal, el seguimiento podría ser incompleto).

## Parámetros opcionales del complemento

- **Objeto principal por defecto**: se añade automáticamente el objeto especificado al crear nuevos paquetes
- **Periodo de conservación del equipo tras la entrega (en días)**: eliminación automática del equipo X días después de su entrega

## Configuración de las notificaciones

Rellena estos campos si quieres recibir una notificación cada vez que se produzca un nuevo evento relacionado con tus paquetes.

- Las dos primeras líneas se refieren al envío de notificaciones mediante un comando de acción de tipo «mensaje».

Opción: puedes personalizar el mensaje utilizando las siguientes etiquetas: `#name#`, `#trackingId#`, `#carrier#`, `#status#`, `#lastState#`, `#date#`, `#time#`, `#location#` y `#url#`

Puedes comprobar que todo funciona correctamente enviando una notificación de prueba
- Las dos últimas líneas se refieren al envío de notificaciones a través de un escenario

Puedes utilizar las siguientes etiquetas: `#name#`, `#object#`, `#trackingId#`, `#carrier#`, `#status#`, `#lastState#`, `#date#`, `#time#`, `#location#` y `#url#`

Funcionan así: `nombredelseguimiento=#name#`, donde «nombredelseguimiento» es el nombre de la etiqueta y «#name#» es el valor de la etiqueta.

## Configuración del widget

4 opciones posibles:

- Sin widgets (solo recibirás notificaciones)
- Un widget por paquete
- Un widget único para todos los paquetes
- Un widget por paquete + el widget único

No olvides **guardar** la configuración.

![Configuración de parcelTracking](../images/config_parcelTracking.png)

> **Consejo**
>
> Para facilitar la solicitud de asistencia remota, se recomienda configurar los registros en **modo depuración**.

# Uso

1. Inicia el complemento que se encuentra en la categoría **Organización** del menú **Complementos**
2. Añade un dispositivo, como cualquier otro equipo en Jeedom, o directamente desde los widgets (icono <img src="../images/plus-solid.svg" class="inline-img" width="15" height="15">)
3. Indica el nombre de tu paquete, su número de seguimiento y, si lo sabes, su transportista. Para encontrar el transportista, escribe al menos 2 caracteres en el campo de búsqueda: se mostrará la lista de transportistas correspondientes (un marcador indica los transportistas que requieren un dato adicional).
4. Si la empresa de transporte solicita un código postal y se ha introducido una clave de Ship24, aparecerá el campo **Código postal**: introduce el código postal del destinatario
5. Antes de realizar el registro, la línea **Seguimiento** te indica a través de qué servicio se realizará el seguimiento del paquete (17Track o Ship24) y, en el caso de Ship24, el número de paquetes ya utilizados este mes
6. Guarda y, a continuación, inicia un **registro** para que se tenga en cuenta el paquete y comprueba que la acción se haya realizado correctamente (notificación verde). La línea **Fuente actual** indica entonces el servicio que realmente realiza el seguimiento del paquete

> **Consejo**
>
> Si la empresa de transporte solicita un dato distinto al código postal (las cuatro últimas cifras del número de teléfono, la fecha de envío, etc.), o si no se ha introducido ninguna clave de Ship24, aparecerá un aviso: el paquete se realiza el seguimiento a través de 17Track y es posible que el seguimiento no se pueda completar.

> **Consejo**
>
> Si, tras el primer **registro** **correcto**, necesitas cambiar el transportista, puedes hacerlo mediante el botón de actualización. Si añades o modificas el código postal, simplemente vuelve a realizar un **registro**: el paquete pasará a Ship24. Atención: a veces, tras una actualización, la información de seguimiento no se muestra de inmediato. Espera entre 1 y 2 horas. Transcurrido ese tiempo, es preferible eliminar el paquete y volver a crearlo **con todos los parámetros actualizados desde el primer registro**.

![Eqt parcelTracking](../images/eqt_parcelTracking.png)

# Controles

Actualmente existen varios comandos que se describen a continuación.

> **Consejo**
>
> Si la consulta devuelve «no disponible», significa que la información correspondiente no figura en el seguimiento del paquete.

## Información

| Control | Descripción |
|---|---|
| **Estado del paquete** | estado del paquete: NotFound (no encontrado), InfoReceived (recibido), InTransit (en tránsito), OutForDelivery (en entrega), AvailableForPickup (disponible para recogida), DeliveryFailure (entrega fallida), Delivered (entregado), Exception, Expired (caducado) |
| **Transportista** | nombre del transportista principal |
| **Origen** | país de origen del paquete |
| **Destino** | país de destino del paquete |
| **Estados** | lista de todas las etapas de la entrega |
| **Último evento** | Fecha y hora del último evento enviado por el transportista. Se utiliza para el envío de notificaciones |
| **Último estado** | último estado enviado por el transportista. Se utiliza para el envío de notificaciones |
| **Fecha de entrega** | solo está disponible cuando se ha entregado el paquete |
| **Fuente de seguimiento** | servicio que realiza el seguimiento del paquete: 17track o ship24 |

> **Consejo**
>
> Los estados **InfoReceived** y **OutForDelivery** solo se proporcionan para los paquetes cuyo seguimiento se realiza a través de Ship24. La cuenta de 17Track no transmite estas etapas.

## Acción

| Control | Descripción |
|---|---|
| **Actualizar** | actualiza toda la información del paquete |

# Panel de control

El plugin incluye dos widgets personalizados que permiten mostrar toda la información de los paquetes. Puedes elegir entre:

- un widget por paquete: transportista, ruta, fechas de envío y entrega, etapas y estado, último evento e historial completo

![widget](../images/widget.png)

- un único widget para todos los paquetes, con filtros por estado (en trámite, pendientes de recogida, con incidencias, entregados)

![widget global](../images/widget_global.png)

- los widgets anteriores en paralelo

En cada widget, el logotipo del servicio de seguimiento (17Track o Ship24) abre directamente su panel de control. En el widget único, este logotipo también aparece en cada paquete.

En cualquier caso, tienes la posibilidad de eliminar los paquetes (icono <img src="../images/trash-solid.svg" class="inline-img" width="15" height="15">) o añadir uno nuevo (icono <img src="../images/plus-solid.svg" class="inline-img" width="15" height="15">) directamente desde los widgets.

> **Atención**
>
> El widget único aparece en la página de dispositivos del complemento. No debe eliminarse bajo ningún concepto. Si se elimina por error, basta con forzar una reinstalación del complemento (sin pérdida de datos) y se volverá a crear.

# Actualización

## Automático

- La información sobre los paquetes se actualiza **cada 10 minutos**
- Una tarea CRON diaria archiva los paquetes entregados en los últimos 15 días (17Track y Ship24), elimina los paquetes según el periodo de conservación configurado y actualiza las listas de transportistas y los contadores de 17Track y Ship24.

## Manual

Puede utilizar en cualquier momento el comando **Actualizar** para actualizar la información de los paquetes.

# Hoja de ruta y asistencia técnica

Este complemento irá evolucionando con el tiempo en función de vuestras peticiones y de las posibilidades que ofrezcan las API de 17Track y Ship24.

> **Consejo**
>
> Puedes enviar tu solicitud de mejora creando una incidencia de «mejora» en [GitHub](https://github.com/Xav-74/parcelTracking/issues/new).
> ¡No dudes en venir a compartir tus opiniones sobre este complemento en la comunidad de Jeedom!

En caso de fallo, puedes crear directamente un tema en la Comunidad desde la página principal del complemento. La información relevante de Jeedom y del complemento se añade automáticamente. ¡No dudes en copiar también los registros de parcelTracking (modo depuración) para una resolución más rápida!

![Comunidad](../images/community.png)
