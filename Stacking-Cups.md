### **¿Qué es Stacking Cups?**

Stacking Cups es un problema de la programación internacional de 2025, donde se pueden apilar vasos y tapas en una torre. Pero esta vez, se creará un simulador inspirado en el lenguaje de programación orientad a objetos Java.

<img width="264" height="313" alt="image" src="https://github.com/user-attachments/assets/8149b791-b6b3-4786-89c4-2bacd1e4c80f" />

### **Requisitos de Diseño**

<img width="302" height="315" alt="image" src="https://github.com/user-attachments/assets/7887fbce-fff9-4709-8312-b24b42e9111c" />

<img width="784" height="142" alt="image" src="https://github.com/user-attachments/assets/95f9f597-b4bc-4f08-9555-a508f63e0768" />

### **Requisitos Funcionales**

1. Crear una torre dada la altura y el ancho.

2. Agregar o eliminar una taza de la torre.

3. Agregar o eliminar una tapa de la torre.

4. Ordenar de mayor a menor los elementos de la torre (solo incluir los que quepan).

5. Colocar los elementos de la torre en orden inverso (solo incluir los que quepan).

6. Consultar la altura de los elementos apilados.

7. Consultar la información de las tazas tapadas y de los elementos apilados (tipo y número).

8. Hacer visible o invisible el simulador (debe poder funcionar en modo invisible).

9. Terminar el simulador.

### **Requisitos de Usabilidad**

1. Todos los elementos deben tener una representación visual adecuada.

2. Las tazas deben tener colores diferentes.

3. Las tapas deben ser del mismo color de la taza.

4. La torre debe tener marcados los centímetros de altura. No deben adicionar números.

5. Si la acción no se puede realizar se le debe presentar un mensaje especial al usuario, 
usando un _JOptionPane_, sólo si el simulador está visible.

### **Requisitos de Construcción**

* En su desarrollo debe respetar las decisiones de diseño de  la clase principal. 
_Deben diseñar las clases adicionales necesarias._

* Las clases se deben construir reutilizando los componentes del proyecto shapes.

* El paquete shapes puede ser extendido, si se requieren otras funcionalidades.

* Las clases se deben construir en BlueJ. El nombre del nuevo proyecto debe ser 
stackingItems.