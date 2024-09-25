## Creacion de Edificios
Para añadir un edificio al juego la mejor manera es copiando y pegando el edificio base llamado "building.tscn", y a partir de ahi cambiar sus propiedades. Voy a crear uno desde cero para mostrar como seria:

1. Empezamos por crear una nueva escena en godot, posteriormente arrastramos la escena base al campo vacio
<picture>
<img src="https://github.com/user-attachments/assets/0b0159a9-c2a0-4cfd-951b-2db9a21a88c6">
</picture>
<picture>
<img src="https://github.com/user-attachments/assets/da47ae18-e680-49a6-8600-4d554147b4e5">
</picture>

2. Despues guardamos esta escena con ctrl + s en la ubicacion donde queramos y con el nombre que queramos, despues de eso tendremos que hacer 2 cosas, primero eliminar la herencia de la base (esto se hace para evitar problemas al cambiar algo en el edificio base pero no es necesario)
<picture>
<img src="https://github.com/user-attachments/assets/c7e5968a-f367-4dbd-93f5-e403c32d2f42">
</picture>

y hacer un script unico para el edificio (esta parte si es necesaria si queremos darle propiedades unicas al edificio), con el nodo llamado building seleccionado, hacemos clic donde dice "Detach the script ..."

![quitar un script del edificio](https://github.com/user-attachments/assets/86a0d41a-c2bb-40e0-b64e-130fe31db23c)

una vez hecho esto, en la carpeta scripts vamos a hacer una copia de building.gd, lo renombramos y volvemos a hacer clic donde quitamos el script solo que esta vez vamos a agregar uno 

![imagen](https://github.com/user-attachments/assets/0a53637b-aad5-42cb-b57b-804fbda6cc62)

hecho esto tendremos un nuevo edificio con un script independiente que podremos cambiar a nuestra comodidad 

## Propiedades
Terminado el edificio base, revisemos las propiedades que trae el edificio, empezemos por sus hijos 

![imagen](https://github.com/user-attachments/assets/fc04ca52-92c1-4adf-96e7-4c143a3541db)

* Sprite2D es la imagen gráfica como tal del edificio si queremos cambiarla nos vamos a las propiedades de sprite2D y la cambiamos donde dice "texture" o "textura"
* Area2D es la hit-box del edificio es decir el area donde queremos si el jugador hace clic pase algo relacionado con el edificio, es posible editarlo
### Variables
dentro del script nos encontraremos unas variables tambien:

![imagen](https://github.com/user-attachments/assets/3e6d2f46-80ea-4d35-871c-291aab298353)

* cell_position es la posicion del edificio dentro de la cuadricula, actualmente esta se asigna automaticamente cuando construimos el edificio, y se usa para que el juego sepa donde hay y no hay edificios 
* building_name es el nombre del edificio este se muestra en la pantalla de informacion creada cuando hacemos clic sobre el edificio
* is_point_inside nos dice si el puntero del mouse esta dentro del area2D esto para que la funcion on_click() solo sirva si el mouse esta dentro del edificio
* cooldown define el tiempo en minutos in-game que demora el edificio en generar dinero
* target_minute y target_hour son variables que sirven para guardar el progreso de la generacion de dinero cuando guardamos y cargamos el juego 
* revenue define la cantidad de dinero generada cada vez que el tiempo definido en cooldown se acaba 
* tile_map es una referencia a la cuadricula base del juego

### Funciones

Tambien tenemos funciones, vamos a verlas brevemente

* _ready esta funcion se llama la primera vez que cargamos el juego o construimos un edificio nuevo
* _process esta funcion se llama cada frame que pasa del juego (actualmente revisa cada frame si el tiempo del temporizador interno ha pasado)
* _on_area_2d_mouse_entered y _on_area_2d_mouse_exited revisan cuando el mouse esta o no esta dentro de la area2D
* on_click maneja que pasa si se clicea dentro del area2D
* on_save_game define que variables queremos guardar
* on_before_load borra este y todos los edificios antes de cargar para evitar la redundancia 
* on_load_game asigna las variables con sus valores respectivos cuando cargamos el juego
* _timer es el temporizador interno que cambia las horas cuando queremos que se active on_time()
* on_time maneja que pasa cada vez que el temporizador se acaba

