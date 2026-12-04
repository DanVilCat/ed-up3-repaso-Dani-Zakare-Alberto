
# Actividad integradora de repaso

**Alumno:** Alberto Gómez Hernández

## Ejercicio 1. Validación de conocimientos

### 1. ¿Qué diferencia existe entre una clase y un objeto?

Una clase es una plantilla que define los atributos y métodos. Y un objeto es una instancia de esa clase.

Por ejemplo,  coche sería la clase y un coche rojo concreto sería un objeto.


### 2. ¿Puede una clase abstracta contener únicamente métodos concretos?

Sí, puede tener todos sus métodos concretos. Lo que no se puede hacer es crear un objeto directamente de esa clase.

### 3. ¿Qué diferencia existe entre una clase abstracta y una interfaz?

Una clase abstracta puede tener atributos, constructores y métodos. Una interfaz define las operaciones que deben cumplir las clases que la implementan.

### 4. ¿Qué representan los símbolos de visibilidad?

- `+` Público.
- `-` Privado.
- `#` Protegido.
- `~` Visibilidad de paquete.

### 5. ¿Puede una subclase acceder directamente a un atributo privado de su superclase?

No, porque es privado. Para acceder tendría que utilizar algún método accesible de la superclase, como un getter.

### 6. ¿Qué diferencia existe entre agregación y composición?

En la agregación las partes pueden existir por separado, mientras que en la composición dependen del conjunto.

Por ejemplo, un jugador puede existir sin un equipo, pero una línea de factura depende de su factura.

### 7. ¿Qué diferencia existe entre dependencia y realización de una interfaz?

La dependencia es cuando una clase necesita utilizar otra. La realización es cuando una clase implementa una interfaz.

### 8. ¿Qué significan las multiplicidades 0..1, 0..* y 1..*?

- `0..1`: cero o uno.
- `0..*`: cero o varios.
- `1..*`: uno o varios.

### 9. ¿Permite Java la herencia múltiple de clases? ¿Qué alternativas ofrece?

No, en Java una clase solo puede heredar de otra clase, pero sí puede implementar varias interfaces.

### 10. ¿Todos los sustantivos de un enunciado deben convertirse en clases?

No, depende de lo que representen. Por ejemplo, el color de un coche sería un atributo y no hace falta crear una clase para ello.

### 11. Escribe la firma UML de un método público que recibe una cantidad de dinero y devuelve el saldo actualizado.

`+ ingresar(cantidad: double): double`

### 12. ¿Es correcto que Coche herede de Motor?

No, porque un coche no es un tipo de motor, sino que contiene un motor. Utilizaría una agregación si el motor puede existir independientemente del coche.
