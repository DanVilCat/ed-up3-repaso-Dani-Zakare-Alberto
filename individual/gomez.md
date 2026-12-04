
# Actividad integradora de repaso

**Alumno:** Alberto Gómez

## Ejercicio 1. Validación de conocimientos

### 1. ¿Qué diferencia existe entre una clase y un objeto?

Una clase es una plantilla que define los atributos y métodos. Un objeto es una instancia de esa clase.

Por ejemplo, Coche sería la clase y un coche rojo concreto sería un objeto.

### 2. ¿Puede una clase abstracta contener únicamente métodos concretos?

Sí, una clase abstracta puede tener únicamente métodos concretos, pero no se pueden crear objetos directamente de ella.

### 3. ¿Qué diferencia existe entre una clase abstracta y una interfaz?

Una clase abstracta puede tener atributos, constructores y métodos abstractos o concretos. Una interfaz define un contrato que deben cumplir las clases que la implementan.

### 4. ¿Qué representan los símbolos de visibilidad?

- + Público (public).
- - Privado (private).
- # Protegido (protected).
- ~ Visibilidad de paquete.

### 5. ¿Puede una subclase acceder directamente a un atributo privado de su superclase?

No, tendría que acceder mediante métodos accesibles, como los getters y setters.

### 6. ¿Qué diferencia existe entre agregación y composición?

En la agregación, las partes pueden existir independientemente del conjunto. En la composición, las partes dependen del conjunto y se eliminan junto con él.

### 7. ¿Qué diferencia existe entre dependencia y realización de una interfaz?

La dependencia ocurre cuando una clase utiliza temporalmente otra clase. La realización ocurre cuando una clase implementa una interfaz.

### 8. ¿Qué significan las multiplicidades?

- 0..1: cero o uno.
- 0..*: cero o muchos.
- 1..*: uno o muchos.

### 9. ¿Permite Java la herencia múltiple de clases?

No. Una clase solo puede heredar de una clase, pero puede implementar varias interfaces.

### 10. ¿Todos los sustantivos deben convertirse en clases?

No, algunos pueden ser atributos. Por ejemplo, el color de un coche puede ser un atributo de la clase Coche.

### 11. Firma UML de un método público

`+ ingresar(cantidad: double): double`

### 12. ¿Es correcto que Coche herede de Motor?

No, porque un coche no es un motor, sino que tiene un motor. Utilizaría una relación de composición si el motor depende del ciclo de vida del coche.
