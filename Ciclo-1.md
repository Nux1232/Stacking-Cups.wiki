Para el primer ciclo, se dividirá en mini-ciclos de forma que se pueda realizar el proyecto en una forma más ordenada y sencilla de entender:

## _**Mini-ciclo 1 - Definición de atributos para la clase Tower**_

Para definir la clase _Tower_ y cumpla con los requisitos necesarios de acuerdo al enunciado, se debe tener en cuenta que:

1. La altura máxima que puede tener una torre es definida por el usuario, se debe tener en cuenta que al apilar tazas y tapas, estas no deben de exceder el límite dado por el usuario al crear una torre. Por lo tanto se crea el atributo: _maxHeight_.

2. La anchura de la torre no tiene restricción por lo que puede el usuario decide qué anchura tendrá, exceptuando que debe usar enteros positivos. Para ello, se crea el atributo: _width_.

3. Dado que el simulador debe funcionar de modo que este sea visible o no, se crea un atributo para determinar que se pueda visualizar en la interfaz gráfica o no. De modo que se crea el atributo booleano _isVisible_.

4. El usuario podrá decidir qué item usar (taza o tapa) en la torre, para ello, deberá indicar el item y el número que este item tenga (si o si, esto lo debe saber el usuario). Ejemplo: se puede tener la taza 1 y tapa 1 (no se puede repetir a menos que se elimine de la torre). Se creó un atributo llamado _item_ donde es una ArrayList que contiene el item y número que es.

5. Finalmente, el usuario podrá comprobar si la última acción se pudo realizar. De modo que se crea un atributo booleano con el nombre lastOperationOk retornando True confirmando que se pudo realizar o False si la última acción no se pudo realizar.

<img width="283" height="465" alt="image" src="https://github.com/user-attachments/assets/6d5d23ac-2d6b-4078-8723-d1585f7ff2ea" />

## _**Mini-ciclo 2 - Definición de clases adicionales para el desarrollo del proyecto**_

Para que la clase Tower no tenga demasiada responsabilidad, se crean dos clases para que hagan la lógica interna de tazas y tapas en la torre:

1. _Cup:_ la clase Cup tiene como función crear una taza, esta tiene atributos como size y isVisible. Estos atributos fueron escogidos con el fin de determinar varias condiciones de los requisitos de diseño y usabilidad.

<img width="354" height="172" alt="image" src="https://github.com/user-attachments/assets/b032fd14-ee08-4d88-9661-7daea5fd15bc" />

2. _Lid:_ la clase Lid permite crear una tapa de modo que no exceda el límite que este debe tener (**1 cm**), además de tener atributos como size y view.

<img width="351" height="159" alt="image" src="https://github.com/user-attachments/assets/0eac614e-fe8a-485e-b25c-900610c4590d" />

Se debe tener en cuenta que el identificador significa el número que es la tapa o taza, de manera obligatoria, estas deben ser iguales o se le mostrará al usuario un mensaje de error. Por consiguiente, estas clases pueden moverse, cambiar de tamaño y cambiar de color; para aclarar, la taza y tapa deben de ser del mismo color o de lo contrario, como se dijo anteriormente, se mostrará un mensaje de error.

## _**Mini-ciclo 3 - Diagrama de secuencias de la clase principal**_

Dado que solo se pide el diagrama de secuencias de la clase principal, indica que el usuario que hace al interactuar con un objeto instanciado a partir de la clase _Tower_:

<img width="366" height="736" alt="image" src="https://github.com/user-attachments/assets/f395145e-a511-40fb-b883-725169737794" />

## _**Mini-ciclo 4 - Código en BlueJ**_

Esta sección se puede visualizar en el entorno de código que ofrece Github.

## **Retrospectiva**

_**1. ¿Cuáles fueron los mini-ciclos definidos? Justifíquenlos.**_

Los mini-ciclos definidos fueron 4:

* Definición de atributos para la clase Tower

* Definición de clases adicionales para el desarrollo del proyecto

* Diagrama de secuencias de la clase principal

* Código en BlueJ

Se definieron estos ciclos principalmente para entender el problema que se estaba dando a solucionar con el fin de poder organizar ideas y aclarar confusiones con respecto a qué se hacía en el simulador a realizar.

_**2. ¿Cuál es el estado actual del proyecto en términos de mini-ciclos? ¿por qué?**_

El estado actual del proyecto es incompleto, dado que creemos que era realizar todo el simulador pero no sabíamos ciertas restricciones por lo que nos demoramos en planear de manera estratégica la función que debe realizar el simulador.

_**3. ¿Cuál fue el tiempo total invertido por cada uno de ustedes? (Horas/Hombre)**_

El tiempo total invertido por cada uno fue de:

* **Juan Pablo Cuervo Contreras:** 72 horas.

* **David Felipe Ortiz Salcedo:** 72 horas.

_**4. ¿Cuál consideran fue el mayor logro? ¿Por qué?**_

Consideramos que el mayor logro fue tratar de estructurar el funcionamiento de cada una de las clases de modo que la clase Tower no tuviera tanta responsabilidad y dejar que cada clase adicional tuviera su propia funcionalidad.

_**5. ¿Cuál consideran que fue el mayor problema técnico? ¿Qué hicieron para resolverlo?**_

No hubo algún problema técnico durante la realización del ciclo 1.

_**6. ¿Qué hicieron bien como equipo? ¿Qué se comprometen a hacer para mejorar los resultados?**_

Corregir el uno y al otro de manera que se pudiera aclarar algún error que se cometiera. Nos comprometemos a mejorar nuestra comunicación y entender mejor el lenguaje con el fin de mejorar los resultados en el futuro.

_**7. Considerando las prácticas XP incluidas en los laboratorios.  ¿Cuál fue la más útil? ¿Por qué?**_

Consideramos que la práctica XP más útil fue _Planning: The project is divided into iterations_ porque con la planeación de dividir el trabajo en mini ciclos permite al estudiante ver con claridad de qué trata el problema y en cómo poder llegar a una solución en partes más pequeñas del proyecto.

_**8. ¿Qué referencias usaron? ¿Cuál fue la más útil?  Incluyan citas con estándares adecuados.**_

La referencia más usada sobre todo para entender el código en Java fue:

W3Schools. (s. f.). W3Schools — Tutoriales y recursos web.
https://www.w3schools.com/