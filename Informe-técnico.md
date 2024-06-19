## Scope

* Programa escrito en C
* El usuario ingresa una frase a través de una interfaz gráfica
* El programa recibe un conjunto de archivos .pdf
* El programa busca la frase en los archivos, sin distinguir mayúsculas y minúsculas y sin distinguir tildes.
* A través de la interfaz gráfica, el programa imprime los resultados de la búsqueda.
* Los resultados incluyen el archivo donde encontró la frase y la página del archivo.

## Librerías utilizadas

* Poppler
* Raylib

## Implementación

### getPhraseAndAddress()

Esta función le solicita al usuario ingresar dos datos mediante una GUI: la frase que desea buscar en los archivos pdf, y la dirección donde se encuentran dichos archivos. Tras guardar los datos, el programa continúa con la ejecución del algoritmo de búsqueda.