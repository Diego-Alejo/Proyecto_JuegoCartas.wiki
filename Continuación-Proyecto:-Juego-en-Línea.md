## **Actualización del código: Jugar desde diferentes dispositivos**

### Introducción
Como segundo proyecto, el profesor asignó un nuevo trabajo en el que se tendría que remodelar el código para que el juego de cartas, el mismo del primero proyecto, pudiera ser jugado desde diferentes dispositivos en línea, es decir, dos o más personas jugando simultáneamente. La misión era que al menos se pudiera jugar desde dispositivos diferentes, estuvieran en la misma red de conexión o no, y estos cambios (jugadas) cargaran para el otro jugador y que estén conectados.

Los principales cambios implementados para que el juego se pudiera hacer online, fueron la división del código en 2, el Servidor que se encarga de mantener el estado del juego, gestionar la lógica y las reglas establecidas, coordinar el turno entre jugadores, procesar el tiro de las cartas a la zona de batalla de cada jugador y notificar a los jugadores el estado del juego. Y el Cliente que a su vez se encarga de mostrar la interfaz al jugador, guardar y enviar las acciones de cada cliente al servidor, actualizar la visualización.
También se implementó la cominucación en red, con un sistema basado en sockets TCP/IP y usamos la biblioteca Winsok2 de windows, la comunicación se realizaría de la siguiente manera: 
Se ejecuta el servidor que esperará las conexiones, los jugadores se conectarán escribiendo la ip del servidor, el primer jugador recibe un ID = 0, el segundo jugador se conecta y recibe un ID = 1, cada uno envía su nombre o apodo al servidor. 

Método prepartida: 
1. El Servidor crea y baraja el mazo
2. El Servidor reparte las cartas a los jugadores
3. El Servidor envía las cartas a cada jugador
4. El Servidor decide aleatoriamente quién comienza

Desarrollo del juego: 
1. El Servidor indica de quién es el turno
2. El Cliente correspondiente muestra sus cartas y permite al jugador elegir una
3. El Cliente envía la carta elegida al servidor
4. El Servidor procesa la jugada y actualiza el estado
5. El proceso se repite hasta que se acaban las cartas

Finalización del juego:
1. El Servidor determina el ganador
2. El Servidor envía el resultado final a ambos clientes
3. Los Clientes muestran el resultado y terminan la ejecución