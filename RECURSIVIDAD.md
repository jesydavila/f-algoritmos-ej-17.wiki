## FECHA: 11 DE OCTOBRE DE 2017
## TEMA: DIAGRAMA DE CLASES DIA UML
## DESARROLLLO
# RECURSIVIDAD EN JAVA
La recursividad es una técnica potente de programación que puede utilizarse en lugar de la iteración para resolver determinados tipos de problemas, en programación, una función es recursiva cuando se llama a sí misma.
La recursión permite programar algoritmos aparentemente complicados con un código simple y claro, ahorrando trabajo al programador. A simple vista parece la solución perfecta para muchos problemas, pero hay que tener en cuenta que en ocasiones ralentizará el programa en exceso.
Uno de los ejemplos más clásicos es el factorial de un número. Intenta seguir la explicación razonando cada paso. Para cualquier entero positivo N, el factorial de N (que se expresa como N!) es el producto (multiplicación) de todos los enteros menor a él:

* 1! = 1
* 2! = 1 x 2 = 2
* 3! = 1 x 2 x 3 = 6
* 4! = 1 x 2 x 3 x 4 = 24
* 5! = 1 x 2 x 3 x 4 x 5 = 120
* 6! = 1 x 2 x 3 x 4 x 5 x 6 = 720

Para cualquier entero N mayor a 1, podemos decir que el factorial de N es igual al factorial del número anterior a N multiplicado por N. La fórmula N! = (N-1)! x N. Vuelve a la lista de factoriales de 1 a 6. Busca en cada caso los términos que son factorial del número anterior para darte cuenta. Entonces se podria decir que una buena practica es encontrar el factor en el resultado que se repite.
## Forma recursiva
public class Factoriales {
     static int factorial(int numero){
          if ( numero <= 1 ) {
              return 1;
          } else {
              return numero*factorial(numero-1);
          }
     }
     public static void main(String args[]){
         System.out.println(factorial(5));
     }
 }
## Forma Iterativa
public class Factoriales{
     static int factorial(int numero){
          int resultado = 1;
          while(numero > 0){
            resultado = resultado*numero;
            número--;
          }
     }
     public static void main(String args[]){
         System.out.println(factorial(5));
     }
 }

CONCLUSIONES
la recursividad es un buen método para utilizar, pero es necesario saber cuando utilizarla y cuando no.

BIBLIOGRAFÍA

https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_Java/Funciones_recursivas
http://puntocomnoesunlenguaje.blogspot.com/2012/04/recursividad-en-java.html
http://picandocodigo.net/2008/recursividad-en-programacion/
ANEXOS