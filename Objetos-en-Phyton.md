# Objetos

Una clase es una entidad que define una serie de elementos que determinan un estado (datos) y un comportamiento (operaciones sobre los datos que modifican su estado).

Por su parte, un **objeto** es una concreción o instancia de una clase.

### Ejemplo de creacion de un objeto llamado "Automovil" y la creacion de un objeto llamado Toyota

En este ejemplo, la clase "Automovil" tiene un constructor que inicializa las propiedades "marca", "modelo" y "color"

    class Automovil:
    def __init__(self, marca, modelo, color):
        self.marca = marca
        self.modelo = modelo
        self.color = color

También tiene dos métodos llamados "encender" y "apagar" que imprimen un mensaje en la consola.

    def encender(self):
        print("El automóvil está encendido.")
        
    def apagar(self):
        print("El automóvil está apagado.")

Luego, se crea un objeto de la clase "Automovil" llamado "Toyota" con la marca "Toyota", el modelo "Corolla" y el color "Rojo".
Para crear un objeto solo debemos escribir el nombre de la clase, seguido de unos paréntesis.

    toyota = Automovil("Toyota", "Corolla", "Rojo")

    print(toyota.marca)
    print(toyota.modelo)
    print(toyota.color)

Finalmente, se imprimen las propiedades de "Toyota" y se llaman a los métodos "encender" y "apagar".

     toyota.encender()
     toyota.apagar()




