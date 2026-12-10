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


## Ejercicio 3. 

### A.

- Clases: Factura y LíneaFactura.
- Relación: Composición.
- Cardinalidad: Una Factura contiene de 1 a muchos (1..*) líneas. Cada línea pertenece a una única factura (1).
- Las líneas dependen de la factura y no pueden existir sin ella. Si se elimina la factura, también desaparecen sus líneas.

### B.

- Clases: Equipo y Jugador.
- Relación: Agregación.
- Cardinalidad: Un Equipo puede tener de 0 a muchos jugadores (0..*). Un Jugador puede pertenecer a 0 o 1 equipo (0..1).
- Los jugadores pueden existir independientemente de un equipo, por lo que no dependen de él.

### C.

- Clases: Profesor y Alumno.
- Relación: Asociación muchos a muchos.
- Cardinalidad: Un Profesor puede tener 0 o muchos alumnos (0..). Un Alumno puede tener 0 o muchos profesores (0..).
- Ambos pueden relacionarse con varios elementos del otro tipo y pueden existir sin estar relacionados.

### D.

- Clases: Impresora y Documento.
- Relación: Dependencia.
- Cardinalidad: No se establece una cardinalidad fija.
- La impresora utiliza el documento como parámetro del método imprimir(), pero no lo guarda ni mantiene una relación permanente con él.

### E.

- Clases: PatineteEléctrico y TeléfonoMóvil. Interfaz: Recargable.
- Relación: Implementación de interfaz.
- Cardinalidad: No se aplica.
- Ambas clases implementan las operaciones definidas en la interfaz Recargable.

### F.

- Clases: Película, Serie y ContenidoAudiovisual.
- Relación: Herencia.
- Cardinalidad: No se aplica.
- Película y Serie son tipos específicos de ContenidoAudiovisual y heredan sus características.

### G.

- Clases: Usuario y Perfil.
- Relación: Composición.
- Cardinalidad: Un Usuario puede tener de 0 a 1 perfil (0..1). Cada Perfil pertenece a un único Usuario (1).
- El perfil depende del usuario al que pertenece y no puede existir de forma independiente.

### H.

- Clases: Proyecto y Alumno.
- Relación: Asociación muchos a muchos con restricciones de cardinalidad.
- Cardinalidad: Un Proyecto debe tener entre 2 y 4 alumnos (2..4). Cada Alumno puede participar en 0 o 1 proyecto (0..1).
- Cada proyecto necesita como mínimo dos alumnos y puede tener un máximo de cuatro. Y un alumno no puede participar en más de un proyecto.

