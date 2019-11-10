# DIFERENCIA ENTRE  Next(); y Next.Line();

La diferencia básica entre next( ); y nextLine( ); es la siguiente:

* _**next( );**_ solo lee hasta donde encuentra un espacio (para de leer en el primer espacio).
* _**nextLine( );**_ lee todo incluyendo espacios (para de leer en el salto de línea).

## EJEMPLO:

Un usuario introduce un saludo por la línea de comando:

**System.out.println("Introduce un saludo");**

Asignamos a este String **saludo** lo que introduce el usuario mediante un next();

**String saludo = scanner.next();**

Si el usuario introduce **“Buenos días”** el String saludo tendrá como valor únicamente **“Buenos”** ya que deja de leer cuando encuentra un espacio.

Para solucionar esto hemos de utilizar **nextLine();**, que leerá todo lo que introduzca el usuario hasta el salto de línea.



## BIBLIOGRAFÍA
[https://javacodebasics.blogspot.com/2013/03/diferencia-entre-next-y-nextline-en-java.html](https://javacodebasics.blogspot.com/2013/03/diferencia-entre-next-y-nextline-en-java.html)
[https://respuestasit.wordpress.com/2015/06/13/cual-es-la-diferencia-entre-next-y-nextline-en-java/](https://respuestasit.wordpress.com/2015/06/13/cual-es-la-diferencia-entre-next-y-nextline-en-java/)