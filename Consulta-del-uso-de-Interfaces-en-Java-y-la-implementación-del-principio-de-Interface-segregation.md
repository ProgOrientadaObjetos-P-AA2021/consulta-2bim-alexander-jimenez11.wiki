<p align="center">
  <img src="https://josefranciscoochoa1102.files.wordpress.com/2012/07/2680367717_7fd8311831.jpg" width="90" />
</p>

#  Universidad Técnica Particular de Loja

 **Nombre:** Gilmar Alexander Jiménez Medina

 **Fecha:** 14/04/2021

 **Aula:** “A”

 **Prof:** Ing. Rene Rolando Elizalde Solano

 **Tema:** 

## _1. Consultar a nivel de conceptos y ejemplos el uso de Interfaces en Java._
### * Qué es una interface en Java
Una interfaz es un conjunto de métodos abstractos y de constantes cuya funcionalidad es la de determinar el funcionamiento de una clase, es decir, funciona como un molde o como una plantilla. Al ser sus métodos abstractos estos no tiene funcionalidad alguna, sólo se definen su tipo, argumento y tipo de retorno.

Para implementar una interfaz, una clase debe proporcionar cuerpos (implementaciones) para los métodos descritos por la interfaz. Cada clase es libre de determinar los detalles de su propia implementación. Dos clases pueden implementar la misma interfaz de diferentes maneras, pero cada clase aún admite el mismo conjunto de métodos. Por lo tanto, el código que tiene conocimiento de la interfaz puede usar objetos de cualquier clase, ya que la interfaz con esos objetos es la misma.

<img src="https://i1.wp.com/dcodingames.com/wp-content/uploads/2020/03/clase_interfaz.fw_.png?w=1183&ssl=1" width="900">

### * Ejemplos:

<img src="http://1.bp.blogspot.com/-Wwrwmqqfn8E/UGxfK-Naf5I/AAAAAAAAAXg/Mn_WTUgmh5o/s1600/Interfaces1.jpg" width="300">

Esta interfaz contiene:
2 Atributos constantes NUMERO1 y NUMERO2. Observaréis que un atributo es declarado como "final" y otro no, pues bien, aunque no se lo pongamos, java nos lo incluye implícitamente, con lo cual, aunque o esté puesto, sigue siendo "final"
4 métodos. Dijimos anteriormente que los métodos de una interfaz deben ser "public" y "abstract", yo en este ejemplo no los he puesto, ya que, como en el caso de los atributos, java nos pone los métodos "public" y "abstract" implícitamente.

<img src="http://3.bp.blogspot.com/-1b1SPM9KGeA/UGxhAvDIPLI/AAAAAAAAAXo/JFo5iX9zZt4/s1600/Interfaces2.jpg" width="700">

Creamos una clase con método MAIN e implementamos la interfaz Operaciones.
Posteriormente deberemos redefinir sus métodos. Veréis que en el tipo de retorno obtengo los atributos de la interfaz Operaciones y puesto que no podemos crear objetos de la interfaz, ya que no utiliza constructores, hacemos su llamada a los atributos como:
Operaciones.NUMERO1 ,Operaciones.NUMERO2.
Esto es debido a que son estáticos e inmutables. Este tipo de llamada también la vimos en la clase Math
Posteriormente en la MAIN creamos un objeto de la clase Principal y llamamos a todos sus métodos y los mostramos por pantalla.
Una cosa que me gustaría dejar más o menos clara, y es que en la MAIN creamos un objeto de la clase Principal para llamar a sus métodos y no hacemos la llamada simplemente. Esto es debido a que la MAIN es un método estático y como tal solo puede aceptar atributos y métodos estáticos  como los métodos que redefinimos de la interfaz no pueden ser estáticos, creo un objeto de la propia clase y los voy llamando. En temas posteriores haré una entrada para explicar mejor la palabra reservada "static".

### * Conclusión
Como hemos visto el concepto de la Interface va un paso más alla en lo referente al concepto de la clase abstracta. Es una muy buena práctica de diseño la utilización de clases Interface para definir clases que tengan una misma forma, aunque en ellas realicen comportamientos distintos.

## _2. Consultar a nivel de conceptos y ejemplos la implementación del principio de Interface segregation._

### * Qué es una interface en JavaPrincipio de segregación de interfaz
Este principio establece que los clientes no deberían verse forzados a depender de interfaces que no usan.

Dicho de otra manera, cuando un cliente depende de una clase que implementa una interfaz cuya funcionalidad este cliente no usa, pero que otros clientes sí usan, este cliente estará siendo afectado por los cambios que fuercen otros clientes en dicha interfaz.

### * Ejemplos:
Por ejemplo, tendríamos loros, tucanes y halcones:

interface IAve {  
    void volar();
    void comer();
}

class Loro implements IAve{

    @Override
    public void volar() {
        //...
    }

    @Override
    public void comer() {
        //..
    }
}

class Tucan implements IAve{  
    @Override
    public void volar() {
        //...
    }

    @Override
    public void comer() {
        //..
    }
}

Hasta aquí todo bien. Pero ahora imaginemos que queremos añadir a los pingüinos. Estos son aves, pero además tienen la habilidad de nadar. Podríamos hacer esto:

interface IAve {  
    void volar();
    void comer();
    void nadar();
}

class Loro implements IAve{

    @Override
    public void volar() {
        //...
    }

    @Override
    public void comer() {
        //...
    }

    @Override
    public void nadar() {
        //...
    }
}

class Pinguino implements IAve{

    @Override
    public void volar() {
        //...
    }

    @Override
    public void comer() {
        //...
    }

    @Override
    public void nadar() {
        //...
    }
}

El problema es que el loro no nada, y el pingüino no vuela, por lo que tendríamos que añadir una excepción o aviso si se intenta llamar a estos métodos. Además, si quisiéramos añadir otro método a la interfaz IAve, tendríamos que recorrer cada una de las clases que la implementa e ir añadiendo la implementación de dicho método en todas ellas. Esto viola el principio de segregación de interfaz, ya que estas clases (los clientes) no tienen por qué depender de métodos que no usan.

Lo más correcto sería segregar más las interfaces, tanto como sea necesario. En este caso podríamos hacer lo siguiente:

interface IAve {  
    void comer();
}
interface IAveVoladora {  
    void volar();
}

interface IAveNadadora {  
    void nadar();
}

class Loro implements IAve, IAveVoladora{

    @Override
    public void volar() {
        //...
    }

    @Override
    public void comer() {
        //...
    }
}

class Pinguino implements IAve, IAveNadadora{

    @Override
    public void nadar() {
        //...
    }

    @Override
    public void comer() {
        //...
    }
}

Así, cada clase implementa las interfaces de la que realmente necesita implementar sus métodos. A la hora de añadir nuevas funcionalidades, esto nos ahorrará bastante tiempo, y además, cumplimos con el primer principio (Responsabilidad Única).

### * Conclusión
El principio de segregación de interfaces nos ayuda a no obligar a ninguna clase a implementar métodos que no utiliza. Esto nos evitará problemas que nos pueden llevar a errores inesperados y a dependencias no deseadas. Además nos ayuda a reutilizar código de forma más inteligente.

### Bibliografía

http://picarcodigo.blogspot.com/2012/10/interfaces.html

https://javadesdecero.es/intermedio/interfaces-ejemplos/

https://dcodingames.com/interfaces-en-java/

https://enmilocalfunciona.io/principios-solid/

https://devexperto.com/principio-de-segregacion-de-interfaces/
