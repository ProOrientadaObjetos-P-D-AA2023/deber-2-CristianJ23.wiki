# Constrcuctores

hay clases que deben o necesitan crear instancias de objetos con un estado inicial.

Esto se consigue implementando el método especial __init__(). Este método es conocido como el constructor de la clase y se invoca cada vez que se instancia un nuevo objeto.

El método __init__() establece un primer parámetro especial que se suele llamar self. Pero puede especificar otros parámetros siguiendo las mismas reglas que cualquier otra función.

El parámetro self debe estar presente en la definición del constructor de una clase en Python, ya que es una referencia al objeto actual que se está creando. El parámetro self se utiliza para acceder a los atributos y métodos de la instancia de la clase, y es necesario para que el objeto pueda interactuar correctamente con otros objetos de la misma clase. Ademas este parámetro debe ser el primer parámetro en la definición del constructor.

Si el parámetro self no se coloca como primer parámetro, Python generaría un error de sintaxis o un error al ejecutar el método.

* _Importante_
A diferencia de otros lenguajes, en los que está permitido implementar más de un constructor, en Python solo se puede definir un método __init__().

### Ejemplo de constructor para una clase llamada "Automovil"

        class Automovil:
        def __init__(self, marca, modelo, color):
        self.marca = marca
        self.modelo = modelo
        self.color = color

Crea un objeto de la clase "Automovil" llamado "Toyota" con la marca "Toyota", el modelo "Corolla" y el color "Rojo".
En la creacion del objeto se pasan todos los parametros que se declararon previamente en el constructor para inicializarlos.

        toyota = Automovil("Toyota", "Corolla", "Rojo")


***

### Fuentes Bibliograficas:

Gómez, J. J. (n.d.). J2logo. Retrieved from 

j2logo.com: https://j2logo.com/python/tutorial/programacion-orientada-a-objetos/#poo-clases-objeto

Data, R. (n.d.). W3schools. Retrieved from 

w3schools.com: https://www.w3schools.com/python/python_classes.asp

