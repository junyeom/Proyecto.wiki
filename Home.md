# Scope

* Programa escrito en C
* El usuario ingresa una frase a través de una interfaz gráfica
* El programa recibe un conjunto de archivos .pdf
* El programa busca la frase en los archivos, sin distinguir mayúsculas y minúsculas y sin distinguir tildes.
* A través de la interfaz gráfica, el programa imprime los resultados de la búsqueda.
* Los resultados incluyen el archivo donde encontró la frase y la página del archivo.

# Librerías utilizadas

* Poppler
* Raylib

# Instrucciones para el usuario

* Instale la librería raylib en su computadora siguiendo las instrucciones en:

~~~
https://github.com/raysan5/raylib/wiki/Working-on-GNU-Linux
~~~

* Una vez instalado, para compilar el código ejecute el siguiente comando:

~~~
cc nombre_del_archivo.c -lraylib -lGL -lm -lpthread -ldl -lrt -lX11
~~~

* Para verificar que ha instalado raylib correctamente, compile y ejecute el siguiente ejemplo:

~~~
https://github.com/raysan5/raylib/blob/master/examples/text/text_input_box.c
~~~