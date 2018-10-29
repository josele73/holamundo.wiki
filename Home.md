# Scraping IBEX 35

## Recolección de cotizaciones del IBEX-35 en tiempo real.

***
![ibex35](http://www.fxprivilege.com/wp-content/uploads/2017/03/IBEX35-PORTADA.jpeg)
***
## Contexto

Los datos recogidos corresponden a las cotizaciones en la Bolsa de Madrid de los 35 valores del IBEX.
Loa valores son publicados a diario durante las sesiones de bolsa con un demora de 15  minutos, los precios
de las cotizaciones están publicados en euros y la columna _EFectivo_ en miles de euros.


***

## Contenido



Los datos recogidos corresponden a las cotizaciones en la Bolsa de Madrid de los 35 valores del IBEX. Loa valores son publicados a diario durante las sesiones de bolsa con un demora de 15 minutos, los precios de las cotizaciones están publicados en euros y la columna _EFectivo_ en miles de euros.

El dataset contiene 9 columnas:

Nombre: Nombre de la acción.
Últ: Ultimo valor de la cotización.
%Dif: El porcentaje de variación del valor respecto al cierre de la sesión anterior.
Máx: Valor máximo durante la sesión.   
Min: Valor mínimo durante la sesión.
Volumen: Total del numero de acciones compradas durante la sesión.
Efectivo: Total del valor en miles de euros de las compras de acciones durante la sesión.
Fecha: Fecha de la sesión.
Hora: Hora de publicación de los datos.


***



***

## Agradecimientos

A la bolsa de Madrid por la publicación de los datos [www.bolsamadrid.es](www.bolsamadrid.es)

***

## Inspiración

La importancia de la bolsa española en el peso de la economía nacional e internacional nos obliga a poder consultar 
de forma automatica y en tiempo casi real las cotizaciones de los valores en los que hemos invertido o estamos interesados en hacerlo.

***

## Licencia

El código python esta bajo licencia licencia GPL3, con permiso de modificación, incluso para uso comercial, distribución, etc.., pero con la exención de ninguna responsabilidad por su uso ni ninguna garantía.

***

# Código

## Evaluación inicial:

### Robots.txt 
No existe ningún tipo de robot en la web. La dirección[www.bolsamadrid.es/robots.txt](www.bolsamadrid.es/robots.txt) da error: **pagina no encontrada**


