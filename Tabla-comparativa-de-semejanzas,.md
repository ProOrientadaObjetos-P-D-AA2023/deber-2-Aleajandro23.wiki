# Diferencias POO en Java y/o Python

La programación orientada a objetos (POO) en Java y Python comparten muchos conceptos fundamentales, pero también existen algunas diferencias importantes en cómo se implementa la POO en cada lenguaje. 
Algunas de las difentencias que encontré destacables son:

## Sintaxis:
 La sintaxis para definir clases, métodos y atributos en Java y Python es diferente. En Java, se utilizan llaves {} para delimitar bloques de código, mientras que en Python se utilizan indentaciones. Además, Java utiliza punto y coma (;) al final de cada declaración, mientras que Python no requiere punto y coma.

## Tipado: 
Java es un lenguaje fuertemente tipado, lo que significa que se debe declarar explícitamente el tipo de cada variable y se requiere una correspondencia estricta entre los tipos. En cambio, Python es un lenguaje dinámicamente tipado, lo que significa que las variables no tienen un tipo fijo y pueden cambiar de tipo durante la ejecución.

## Herencia:
Tanto Java como Python admiten la herencia, pero hay algunas diferencias sutiles. En Java, todas las clases heredan implícitamente de la clase Object, mientras que en Python no hay una clase base común predeterminada. Además, Java permite la herencia múltiple de interfaces, pero no de clases, mientras que Python permite la herencia múltiple tanto de clases como de interfaces.

## Encapsulación: 
Java tiene palabras clave específicas, como private, protected y public, para controlar el acceso a los miembros de una clase. En Python, no existen palabras clave explícitas para la encapsulación. Por convención, los miembros de una clase que comienzan con un guion bajo (_), se consideran privados y deben ser accedidos con cuidado.

Manejo de excepciones: En Java, se utiliza el bloque try-catch-finally para manejar las excepciones. En Python, se utiliza el bloque try-except-finally. La diferencia radica en la palabra clave utilizada y en la sintaxis específica para capturar y manejar las excepciones.

Constructores y destructores: En Java, se utilizan constructores para inicializar objetos y destructores (a través del método finalize()) para liberar recursos antes de que un objeto sea eliminado por el recolector de basura. En Python, los constructores se definen mediante el método especial __init__() y el recolector de basura de Python se encarga automáticamente de liberar los recursos sin necesidad de un destructor explícito.