# _Clases_

Las clases proveen una forma de empaquetar datos y funcionalidad juntos. Al crear una nueva clase, se crea un nuevo tipo de objeto, permitiendo crear nuevas instancias de ese tipo. Cada instancia de clase puede tener atributos adjuntos para mantener su estado. Las instancias de clase también pueden tener métodos (definidos por su clase) para modificar su estado.

Las clases y los objetos sirven para crear tu propio tipo de datos (es decir, tipos de datos definidos por el usuario). Una clase es un tipo de dato definido por el usuario, y la crear instancias de una clase hace relación a la creación de objetos de ese tipo.

Comparado con otros lenguajes de programación, el mecanismo de clases de Python agrega clases con un mínimo de nuevas sintaxis y semánticas. Es una mezcla de los mecanismos de clases encontrados en C++ y Modula-3. Las clases de Python proveen todas las características normales de la Programación Orientada a Objetos: el mecanismo de la herencia de clases permite múltiples clases base, una clase derivada puede sobre escribir cualquier método de su(s) clase(s) base, y un método puede llamar al método de la clase base con el mismo nombre. Los objetos pueden tener una cantidad arbitraria de datos de cualquier tipo. Igual que con los módulos, las clases participan de la naturaleza dinámica de Python: se crean en tiempo de ejecución, y pueden modificarse luego de la creación.

La estructura de clase más simple en Python luciría de la siguiente manera:

    class ClassName:

    <statement-1>
    .
    .
    .
    <statement-N>

Como se puede notar, la definición de una clase comienza con la palabra clave class, y className sería el nombre de la clase

### Ejemplo de creacion de una clase llamada person:
    class Person:
    pass

### Para crear una instancia (objeto) de esta clase, simplemente haremos lo siguiente:
    jorge =  Person()

Esto significa que hemos creado un nuevo objeto jorge del tipo Person. Para crear un objeto solo debemos escribir el nombre de la clase, seguido de unos paréntesis.

# _Métodos_

Los métodos son cómo funciones en Python, ya que se definen con la palabra clave def y cuentan con el mismo formato que las funciones. En nuestra clase, vamos a definir un método que imprima el nombre (name) y la escuela (school) de una persona (Person). La clase se verá de la siguiente manera:

    class Person:
    name = ''
    school = ''
     
    def print_name(self):
        print self.name
         
    def print_school(self):
        print self.school`
     
    jorge = Person()

    jorge.name = 'Jorge'

    jorge.school = 'Universidad de la vida'

A pesar de que los metodos sean perecidos a funciones, la principal diferencia es que los métodos necesitan tener un argumento convenientemente llamado self, que se refiere al objeto del método que está siendo llamado (es decir jorge). Al hacer una llamada al método, no necesitamos pasar self como un argumento, Python se encargará de eso por nosotros

     jorge.print_name()

     jorge.print_school()

***

### Fuentes Bibliograficas:

* Ali, A.-R. (n.d.). Programacion.net. Retrieved from

 https://programacion.net/articulo/como_funcionan_las_clases_y_objetos_en_python_1505


* Fundation, P. S. (n.d.). Python. Retrieved from python.org:

 https://docs.python.org/es/3/tutorial/classes.html
