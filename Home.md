# **BLUCLES EN JAVASCRIPT**  

Los bucles ofrecen una forma rápida y sencilla de hacer algo repetidamente. Puedes pensar en un bucle como un juego en el que dices a alguien que dé X pasos en una dirección y luego Y pasos en otra.  

Hay muchos diferentes tipos de bucles, pero esencialmente, todos hacen lo mismo: repiten una acción varias veces.


En JavaScript, como en otros lenguajes, vamos a prestar atención a los bucles. Una de la forma más común de usar estos bucles es que JavaScript recorre colecciones de datos.  

Hay tres tipos de bucles; los tradicionales, el bucle for... in y el bucle funcional forEarch.  

En JavaScript los bucles (loops) son utilizados para realizar tareas repetitivas con base en una condición. Las condiciones típicamente devuelven true (verdadero) o false(falso) al ser evaluados. El bucle continuará ejecutándose hasta que la condición devuelva false.  

## **for in**  

Permite obtener los índices de una estructura en cada iteración.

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

   Pedri<br>
   Gabi<br>
   Raphina<br>
   Lamine  

 
Aquí player no representa el valor, representa el índice. Si dijéramos solo console.log (player) nos daría como resultado:

[ '0' ]<br>
[ '1' ]<br>
[ '2' ]<br>
[ '3' ]  

 

  



## **for**  

El bucle **_for_** se utiliza para repetir una o más instrucciones un determinado número de veces. De entre todos los bucles, el **_for_** se suele utilizar cuando sabemos seguro el número de veces que queremos que se ejecute.

La sintaxis de **_for_** es que dentro y entre paréntesis hay que incluir una expresión completa con tres argumentos (un valor inicial, una condición y una expresión final o acción). Ponemos tres expresiones y una declaración final. 

El primer elemento dentro del bucle se ejecuta solamente al empezar la iteración.

 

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

a<br>
0<br> 
b<br>
1<br>
c<br>
2<br>
d<br>
3<br>
e<br>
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


Dentro de ella creamos una condición ( i tiene que ser menor que la longitud de la lista players)  Es el elemento que se debe cumplir para que continúe la ejecución del bucle.

~~~
for var i= 0; i<players.length;
~~~  

Esta condición al repetirse con cada iteración, comprobará si es verdadera. Si es así continuará y en cuanto sea falso saldrá del bucle.  

La longitud de nuestra lista es 4. Con el bucle recorremos toda la lista hasta que "i" (que empieza en 0) sea mayor o igual que la longitud de los jugadores. Mientras que "i" sea menor que 4 continuará.  

Para que cambie nos falta un elemento que será el incrementador ("i ++). Con cada iteración, cada vez que pasamos por el bucle ("i" empieza en 0), primero empieza en cero, la siguiente vez será uno, si todo sigue siendo cierto seguirá... hasta que "i" sea igual o mayor de 4 (que es la longitud de nuestra lista). El último elemento sirve para indicar los cambios que queramos ejecutar en las variables cada vez que termina la iteración del bucle, antes de comprobar si se debe seguir ejecutando. 

~~~
for (var i= 0; i<players.length; i ++) {
   console.log(players[i]);
}
~~~  


Puedes interrumpir el bucle utilizando la sentencia _break_. Además, también puedes saltar a la siguiente iteración del bucle mediante la sentencia _continue_. 

Este bucle es muy potente, ya que en una sola línea podemos indicar muchas cosas distintas y muy variadas, lo que permite una rápida configuración del bucle y una versatilidad enorme.  

## **forEach**  

Es un bucle más funcional, se llama a una colección y da la posibilidad de colocar dentro un objeto, o dentro de una función.  

El método **forEach()** ejecuta la función indicada una vez por cada elemento de la colección (array) y en orden.  

No hay forma de detener o cortar un bucle **forEach()** que no sea lanzar una excepción.  

Utilizando bucle **for** tradicional para recorrer una colección (array) sería así:  

~~~
const numeros = [1, 2, 3];
  for (i=0; i<numeros.lenght; i ++) {
  console.log(numeros[i]);
}
~~~  

Ahora, ¿porqué es diferente **forEach()** ?  

El método **forEach()**, como ya hemos dicho, también se utiliza para recorrer una colección pero utiliza una función diferente al clásico bucle **for**.  

**ForEach()** pasa una función anónima para cada elemento del array.  

~~~
numeros.forEach(function() {
  //código
});
~~~  

La función se ejecutará para cada elemento. Debe tomar al menos un parámetro que represente los elementos del array.  

~~~
numeros.forEach(function(número) {
  console.log(número);
});
~~~  

También podemos hacerlo con la función flecha para simplificar código.  

~~~
numeros.forEach(function(número => console.log(número));
~~~  

El resultado sería el mismo. 

1<br>
2<br>
3
 

    
En el ejemplo de `players = [ "Pedri", "Gabi", "Raphina", "Lamine"]`  


~~~
players.forEach(function(element) {
   console.log(element);

});
~~~  

## **While** 

Este bucle (y el siguiente que vamos a analizar **_do while_**) no es tan popular. Se utiliza mucho menos que los otros bucles.  
 
Este bucle no tiene el mismo tipo de configuración que tiene un bucle **_for_** tradicional, donde puedes poner la variable dentro de la propia expresión de la función.  

Ahora tendríamos que declarar la variable fuera `var x= 0;`. Puedes llamar a tu variable como quieras. 

Al declarar la variable fuera del bucle puedes tener acceso a ella siempre que quieras, incluso en otros momentos de tu programa. Aunque esto no es algo que seguramente quieras hacer de manera habitual.   

Una vez declarada la variable crear el bucle **_while_** es muy similar (su sintaxis) a crear un condicional con el bucle **_for_**.<br>  

Vamos a seguir con nuestro ejemplo de jugadores.  



```

var x=0;
While(x<players.lenght) {
  console.log(players[x])
};
```  

Coge el índice porque en este caso "x" está funcionando como índex.  

Si ejecutamos esto así, lanzará un bucle infinito porque no tenemos nada que cambie el valor de "x".  

Recordar que con el tradicional bucle **_for_** el último elemento era un incrementador, así que ahora también tenemos que crear manualmente un incrementador después de `players[x]`.  

```
var players = [
    'Pedri',
    'Gabi',
    'Raphina',
    'Lamine'
];
var x=0;
While(x<players.lenght) {
  console.log(players[x]; i ++)
};
```  

Así, cada vez que pase por el bucle va a aumentar, va a volver a subir a `while`, va a comprobar si es menor que la longitud de la variable "players" ( que como ya sabíamos era 4) y si es correcto va a seguir adelante. Tan pronto como el resultado sea igual o mayor que 4 se detendrá la ejecución.  

El resultado es el mismo que antes.  

   Pedri<br>
   Gabi<br>
   Raphina<br>
   Lamine 



  
  

 

 

