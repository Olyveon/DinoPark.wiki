## Tips y consejos
Para agregar imagenes para los edificios tenemos que tener cuenta varias cosas, para empezar: el tamaño base utilizado para los sprites de los edificios y los terrenos es de 256x144px cuando hagamos un edificio intentar que se atengan a estas dimensiones

El tilemap es donde se maneja toda la parte grafica de cuadricula y otras propiedades, cuando intentemos agregar terreno o algo que querremos que se pueda construir encima lo haremos en la Layer 0 y cualquier elemento grafico que queremos que 1. se muestre por encima del terreno y 2. que obstruya los edificios se pondra en la Layer 1

![imagen](https://github.com/user-attachments/assets/eb2a98e4-3b55-4961-9359-6c1f1f2257be)
![imagen](https://github.com/user-attachments/assets/081a6998-f990-409d-b3a9-29678c236ecb)

## MUY IMPORTANTE
En el archivo llamado standard_buildings.png hay una parte que esta vacia
![imagen](https://github.com/user-attachments/assets/3abe95c6-84dc-4660-922d-58cd9751cab3)

esta parte se usa para definir donde estan los edificios, NO MODIFICAR DE NINGUNA MANERA sin consulta previa

## Temas 
Los temas o themes son la forma de modificar el aspecto grafico de botones, ventanas, etc. recomendable revisar un tutorial para familiarizarse con las bases de esta caracteristica de godot