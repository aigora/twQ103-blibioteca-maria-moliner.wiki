Welcome to the twQ103-blibioteca-maria-moliner wiki!



El programa consiste en una biblioteca , la cual comienza con una serie de funciones . La primera función se basa en registrar un libro , la segunda se trata de mostrarlos , la tercera de buscarlos según el autor , género , año , título ; la cuarta función se basa en ordenar dichos libros según las características mencionadas anteriormente , y la quinta función se basa en salir del programa cuando el usuario lo desee.


La primera función se centra en registrar un libro que el usuario introduzca y para ello , el programa crea un archivo de texto .txt donde se guardan todos los libros que registre según el año , género, etc... En el caso de que el usuario no introduzca ninguna de estas características , el programa volverá a la pantalla de inicio donde se encontrarán las cinco funciones principales.

Después de rellenar las características, el programa nos pide el estado del libro(usado, nuevo, deteriorado), al igual que antes si no se especifica el estado del libro, volverá a preguntarlo. en este caso se usa un switch-case dentro de un do-while.

En la segunda función mostrará un archivo , en el cual están contenidos todos los libros registrados.Con una estructura if-else. Cada línea que muestre el archivo de texto , aparecerá el título , el autor , el género y el año , los cuales estarán organizados en diferentes columnas.

En la tercera función el programa permitirá al usuario buscar un libro según el año de publicación , el género , el autor , y el título. En esta parte , se emplea las estructuras : if-else, for, y while , que en conjunto buscarán linea a linea del archivo de texto aquellas palabras clave que haya facilitado el usuario para buscar. 

En la cuarta función , el programa ordena todos los libros según el parámetro escogido por el usuario, ya sea : título , año, autor, y género. Las estructuras empleadas son las mismas que la función anterior. Analizará una a una y se mostrará en pantalla el orden que se haya elegido.

Por último , en la quinta función , el programa pedirá al usuario salir de él en el momento que desee. Está función estará dentro de la estructura switch case del menú principal.

Para finalizar , este programa es bastante útil para introducirlo en las bibliotecas ; debido a que es un programa muy sencillo a nivel de usuario. Además a grandes rasgos cumple con las funciones básicas que proporciona una biblioteca.

