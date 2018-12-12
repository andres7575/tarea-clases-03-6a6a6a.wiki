MÉTODOS EN LENGUAJE DE PROGRAMACIÓN PYTHON

" Métodos de formato " 
Convertir a mayúscula la primera letra
Método: capitalize()
Retorna: una copia de la cadena con la primera letra en mayúsculas.



* Bienvenido a mi aplicación
Convertir una cadena a minúsculas
Método: lower()
Retorna: una copia de la cadena en minúsculas.



* Convertir una cadena a mayúsculas
Método: upper()

Retorna: una copia de la cadena en mayúsculas.



* Convertir mayúsculas a minúsculas y viceversa
Método: swapcase()
Retorna: una copia de la cadena convertidas las mayúsculas en minúsculas y viceversa.

cadena = "Hola Mundo" 
>>> print cadena.swapcase()
hOLA mUNDO

*  Convertir una cadena en Formato Título
Método: title()

Retorna: una copia de la cadena convertida.


* Centrar un texto
Método: center(longitud[, "caracter de relleno"])

Retorna: una copia de la cadena centrada.



* Alinear texto a la izquierda
Método: ljust(longitud[, "caracter de relleno"])

Retorna: una copia de la cadena alineada a la izquierda.



* Alinear texto a la derecha
Método: rjust(longitud[, "caracter de relleno"])

Retorna: una copia de la cadena alineada a la derecha.



* Rellenar un texto anteponiendo ceros
Método: zfill(longitud)

Retorna: una copia de la cadena rellena con ceros a la izquierda hasta alcanzar la longitud final indicada.


 " Métodos de Búsqueda "

* Contar cantidad de apariciones de una subcadena
Método: count("subcadena" [, posicion_inicio, posicion_fin])

Retorna: un entero representando la cantidad de apariciones de subcadena dentro de cadena.



* Buscar una subcadena dentro de una cadena
Método: find("subcadena" [, posicion_inicio, posicion_fin])

Retorna: un entero representando la posición donde inicia la subcadena dentro de cadena. Si no la encuentra, retorna -1.



" Métodos de Validación "

* Saber si una cadena comienza con una subcadena determinada
Método: startswith("subcadena" [, posicion_inicio, posicion_fin])

Retorna: True o False


* Saber si una cadena finaliza con una subcadena determinada
Método: endswith("subcadena" [, posicion_inicio, posicion_fin])

Retorna: True o False

* Saber si una cadena es alfanumérica
Método: isalnum()

Retorna: True o False


* Saber si una cadena es numérica
Método: isdigit()

Retorna: True o False


* Saber si una cadena contiene solo minúsculas
Método: islower()

Retorna: True o False


* Saber si una cadena contiene solo mayúsculas
Método: isupper()

Retorna: True o False


* Saber si una cadena contiene solo espacios en blanco
Método: isspace()

Retorna: True o False


* Saber si una cadena tiene Formato De Título
Método: istitle()

Retorna: True o False

" Métodos de Sustitución "
 
* Dar formato a una cadena, sustituyendo texto dinámicamente
Método: format(*args, **kwargs)

Retorna: la cadena formateada.

* Reemplazar texto en una cadena
Método: replace("subcadena a buscar", "subcadena por la cual reemplazar")

Retorna: la cadena reemplazada.

*Eliminar caracteres a la izquierda y derecha de una cadena
Método: strip(["caracter"])

Retorna: la cadena sustituida.

* Eliminar caracteres a la izquierda de una cadena
Método: lstrip(["caracter"])

Retorna: la cadena sustituida.

* Eliminar caracteres a la derecha de una cadena
Método: rstrip(["caracter"])

Retorna: la cadena sustituida.

" Métodos de unión y división "

* Unir una cadena de forma iterativa
Método: join(iterable)

Retorna: la cadena unida con el iterable (la cadena es separada por cada uno de los elementos del iterable).

* Partir una cadena en tres partes, utilizando un separador
Método: partition("separador")

Retorna: una tupla de tres elementos donde el primero es el contenido de la cadena previo al separador, el segundo, el separador mismo y el tercero, el contenido de la cadena posterior al separador.

* Partir una cadena en varias partes, utilizando un separador
Método: split("separador")

Retorna: una lista con todos elementos encontrados al dividir la cadena por un separador.

* Partir una cadena en en líneas
Método: splitlines()

Retorna: una lista donde cada elemento es una fracción de la cadena divida en líneas.



