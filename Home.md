# **BLUCLES EN JAVASCRIPT**
En JavaScript  como en otros lenguajes vamos a prestar atención a lo bucles. Una de la forma más común de usar estos bucles es que JavaScript recorre colecciones de datos.  

Hay tres tipos de bucles; los tradicionales, el bucle for... in y el bucle funcional forEarch.  

En JavaScript los bucles (loops) son utilizados para realizar tareas repetitivas con base en una condición. Las condiciones típicamente devuelven true (verdadero) o false(falso) al ser evaluados. El bucle continuará ejecutándose hasta que la condición devuelva false.  

## **for in**  

~~~ 
var players = [
    'Pedri',
    'Gabi',
    'Raphina',
    'Lamine'
];

for (player in players) {
  console.log(players[player]);
}
~~~  

Esto nos devolvería los cuatro nombres de nuestros jugadores.

   Pedri 
   Gabi
   Raphina
   Lamine 
Aquí player no representa el valor, representa el índice. Si dijéramos solo console.log (player) nos daría como resultado:

[ '0' ]
[ '1' ]
[ '2' ]
[ '3' ]  

  



## **for**  

El bucle **_for_** se utiliza para repetir una o más instrucciones un determinado número de veces. De entre todos los bucles, el FOR se suele utilizar cuando sabemos seguro el número de veces que queremos que se ejecute.

La sintaxis de **_for_** es que dentro y entre paréntesis hay que incluir una expresión completa con tres argumentos (un valor inicial, una condición y una expresión final o acción). Ponemos tres expresiones y una declaración final. 

El primer elemento dentro del bucle se ejecuta solamente al empezar la iteración 

Puedes interrumpir el bucle utilizando la sentencia _break_. Además, también puedes saltar a la siguiente iteración del bucle mediante la sentencia _continue_.  

En el siguiente ejemplo recorremos un array que contiene varias letras y mostramos en la consola tanto la letra como el índice de la iteración actual.  



~~~
const letras = ['a', 'b', 'c', 'd', 'e'];

for (let i = 0; i < letras.length; i++) {
  
  // Muestra la letra actual
  console.log(letras[i]);

  // Muestra el índice actual
  console.log(i);
}
~~~  
Esto nos daría como resultado.  

a
0
b
1
c
2
d
3
e
4  

Primero ponemos una variable que se usará durante el bucle, luego una condición que significa que queremos que el bucle continúe hasta que no se cumpla la condición y finalmente un incrementador.  

Otro ejemplo con la lista de jugadores de antes dentro de la variable players:
~~~
var players = [
    'Pedri',
    'Gabi',
    'Raphina',
    'Lamine'
];
~~~  



Creamos otra variable:  


~~~
for var i = 0
~~~  


Dentro de ella creamos una condición (  
  

 

 

