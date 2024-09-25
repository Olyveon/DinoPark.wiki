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


