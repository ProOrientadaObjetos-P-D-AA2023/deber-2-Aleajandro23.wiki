Existen dos tipos de constructores: uno es el constructor por defecto, al cual no se puede agregar ningún argumento; mientras que el segundo constructor, el constructor parametrizado, cuando ingresa su primer parámetro siempre es el propio objeto, es decir, self.

Los constructores en Python son métodos especiales dentro de una clase que se utilizan para inicializar los objetos de esa clase. El constructor se llama automáticamente cuando se crea una instancia de la clase y se utiliza para establecer los valores iniciales de los atributos de la instancia.

En Python, el constructor se define mediante el método especial __init__().

`class MiClase:`

    `def __init__(self, parametro1, parametro2):`

        `self.atributo1 = parametro1`

        `self.atributo2 = parametro2`

Bibliografía:

https://www.tutorialspoint.com/python/python_classes_objects.htm)

https://keepcoding.io/blog/como-definir-un-constructor-en-python/#:~:text=Existen%20dos%20tipos%20de%20constructores,objeto%2C%20es%20decir%2C%20self.
