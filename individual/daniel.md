## Ejercicio 1.

### 1. ¿Qué diferencia existe entre una clase y un objeto? Pon un ejemplo.

Una clase es como un molde que sirve para crear objetos. Define qué características y funciones tendrán. Un objeto es un elemento creado a partir de esa clase.

### 2. ¿Puede una clase abstracta contener únicamente métodos concretos?

Sí. Una clase abstracta puede tener solamente métodos normales, sin necesidad de incluir métodos abstractos. Su principal característica es que no se pueden crear objetos directamente de ella.

### 3. ¿Qué diferencia existe entre una clase abstracta y una interfaz?

Una clase abstracta permite definir atributos y métodos que pueden tener código o estar sin implementar. Una interfaz sirve para indicar qué métodos debe tener una clase.

### 4. ¿Qué representan los símbolos de visibilidad +, -, # y ~?

-> + Público: se puede acceder desde cualquier clase.
-> - Privado: solo se puede utilizar dentro de su propia clase.
-> # Protegido: se puede utilizar desde la propia clase y sus clases hijas.
-> ~ De paquete: se puede utilizar desde otras clases del mismo paquete.

### 5. ¿Puede una subclase acceder directamente a un atributo privado de su superclase?

No, porque los atributos privados solo pueden utilizarse dentro de la clase donde se han creado. Para acceder a ellos se pueden utilizar métodos como los getters y setters.

### 6. ¿Qué diferencia existe entre agregación y composición?

La agregación ocurre cuando un objeto está relacionado con otro, pero ambos pueden existir por separado. Mientras que la composición es una relación más fuerte, ya que un objeto depende del otro para existir.

### 7. ¿Qué diferencia existe entre dependencia y realización de una interfaz?

La dependencia ocurre cuando una clase necesita utilizar otra para realizar alguna tarea. La realización sucede cuando una clase implementa una interfaz y debe incluir los métodos que esta establece.

### 8. ¿Qué significan las multiplicidades 0..1, 0..* y 1..*?

-> 0..1: Puede tener ningún elemento o solamente uno.
-> 0..*: Puede tener ninguno o tantos elementos como se necesiten.
-> 1..*: Tiene que haber como mínimo un elemento, pero puede haber más.

### 9. ¿Permite Java la herencia múltiple de clases? ¿Qué alternativas ofrece?

No, Java no permite que una clase herede de varias clases al mismo tiempo. Para conseguir algo parecido se pueden implementar varias interfaces o utilizar la composición.

### 10. ¿Todos los sustantivos de un enunciado deben convertirse en clases? Pon un ejemplo.

No, porque algunos sustantivos pueden representar características de una clase en lugar de ser clases independientes. Por ejemplo, en un programa de coches, "Coche" sería una clase, mientras que "color", "marca" y "modelo" serían atributos.

### 11. Escribe la firma UML de un método público que recibe una cantidad de dinero y devuelve el saldo actualizado.

-> + actualizarSaldo(cantidad: double): double

El método es público, recibe una cantidad de dinero de tipo double y devuelve el nuevo saldo, también de tipo double.

### 12. Un programador propone que Coche herede de Motor para reutilizar sus métodos. ¿Es correcto? ¿Qué alternativa propondrías?

No, porque un coche no es un motor, sino que tiene uno. Lo correcto sería crear la clase Motor y añadirla dentro de la clase Coche como un atributo.


