bienvenido a la guia de programacion del juego 

el enunciado del proyecto fue el siguiente 

Lucas es el famoso monstruo come galletas (cookie Monster) y habita en un mundo rectangular de N filas por M columnas circundado por muros. El objetivo del juego es ayudar a Lucas a encontrar la galleta que se encuentra en el mundo, para que pueda comérsela.

Abelardo el enemigo de Lucas es un alienígena que habita en alguna casilla del mundo de Lucas. El mundo solo tiene una entrada llamada origen, en la posición 0,0. Se sabe que el alienígena se encuentra en alguna posición diferente al origen. En los cuadros adyacentes a donde se encuentra el alienígena (arriba, abajo, izquierda y derecha) se percibe un frío polar.

En algunos cuadros del mundo de Lucas existen abismos. En los cuadros adyacentes a cada abismo (arriba, abajo, izquierda y derecha) se percibe una brisa. No hay abismo ni en el origen, ni en donde habita el alienígena. Se sabe que en una de las casillas del mundo hay una GALLETA. En la casilla (no en las adyacentes) donde se encuentra la galleta se percibe un aroma. La galleta está donde no hay ni abismo ni alienígena. En el origen se encuentra Lucas, orientado hacia la derecha. Lucas lleva un solo láser consigo y puede ejecutar los siguientes movimientos:

- girar a la izquierda
- girar a la derecha
- avanzar una casilla en la dirección en que mira
- disparar el láser en la dirección en que mira
- recoger la galleta

El láser disparado avanza hasta matar al alienígena o diluirse en un muro. Si el láser mata al alienígena, se percibe un quejido en todo el mundo. Lucas tiene capacidades de percibir la brisa, el frío polar, el aroma y el quejido en el sitio en que esté y sólo en el momento en que se posiciona allí. Si Lucas ingresa a un cuadro donde hay un abismo o donde está el alienígena vivo, será destruido.

El objetivo del juego consiste en guiar a Lucas hasta la galleta, recogerla y guiarlo nuevamente hasta el origen sano y salvo. Sólo se podrá comer la galleta cuando regrese al origen. Se deben reportar los cambios en el estado de Lucas.
Una casa productora de software quiere sacar una versión del juego, y lo ha contactado a usted para que desarrolle algunas de las funciones que forman parte de la solución. Los diseñadores han decidido representar el mundo de Lucas como una tabla (matriz) NxM de enteros donde un 1 representa al alienígena, un 2 representa un abismo, un 3 representa la galleta y en las posiciones donde no hay alienígena ni abismo ni galleta se almacena un 0.

La información de Lucas en cada momento es:
- Posición en el mundo (coordenadas)
- Orientación de Lucas (arriba ‘A’, abajo ‘B’, izquierda ‘I’ o derecha ‘D’)
- Tiene la galleta? (falso o verdadero)
- Tiene el láser? (falso o verdadero)