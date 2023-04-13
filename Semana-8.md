Uno de los principales objetivos de esta semana era la documentación sobre cambios realizados en actividades para pasar a usar fragments, pero como ya nos habíamos adelantado a este hito registraremos los principales cambios que hemos realizado para la optimización en la gestión de estos fragmentos.

# Optimizaciones
## Main activity
Como ya habíamos comentado la semana pasada esta actividad permutaba 4 fragmentos los cuales destruía y construía a medida que navegábamos entre las distintas pantallas. Debido a que esto podía llegar a ser muy caro (computacionalmente hablando) decidimos ocultar los fragments y mostrar el correspondiente, esto se hace mediante una llamada al supportFragmentManager.fragments e iterando sobre el.

###onSaveInstanceState
Se han implementado estos métodos para almacenar los datos de los principales productos de cada fragmento para no tener que cargarlos de nuevo cada vez.

## Actividades y fragmentos añadidos
Anteriormente los filtros se aplicaban en la página principal sobre todos los elementos pero, previendo una alta cantidad de productos en el futuro, decidimos añadir una nueva actividad que cargase ese subconjunto de datos (el referente al filtro seleccionado) y que en este actividad se te muestren 2 fragmentos.

Fragmento de filtros: como en la pantalla anterior se te mostrarán una serie de filtros más específicos (precios, marcas, modelos...), algunos serán comunes entre los distintos filtros generales otros sin embargo serán específicos de cada caso.

Fragmento de productos específicos: Si en la pantalla anterior mostraremos los productos más populares independientemente de su categoría, en este fragmento de la misma forma mostraremos los productos más relevantes pero solo dentro del subgrupo seleccionado por el usuario.

### Login activity
Se ha añadido un botón de registro pasando así a tener dos botones, uno para hacer login y otro para registrarse. Con esto se controla el flujo hacia la pantalla de registro ya que antes no estaba implementado.

### ActionBar
Se ha añadido una actionbar a todas las pantallas (una vez ya has iniciado sesión en la aplicación) puesto que es indispensable para que los principales dispositivos móviles que copan el mercado puedan navegar libremente por nuestra pantalla.

En concreto hemos añadido un buscador cuando estamos en la página principal (home) sustituyendo al navegador que teníamos hasta este momento, con el fin de liberar espacio y mostrarle la máxima información posible al usuario.

También en las actividades hijas como puede ser ProductDetail se ha añadido una flecha para atrás para, como comentábamos previamente, que todos los dispositivos puedan volver a la página en la que se encontraban (poniendo el foco sobre todo en posibles usuarios iOS).

# MockUps