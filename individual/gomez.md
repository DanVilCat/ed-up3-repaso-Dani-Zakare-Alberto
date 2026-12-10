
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


## Ejercicio 3. Relaciones y cardinalidades

### Caso A. Factura y LineaFactura

**Relación:** Composición.

Una factura tiene una o varias líneas. Cada línea pertenece a una única factura y si se elimina la factura también se eliminan sus líneas.

```mermaid
classDiagram
Factura "1" *-- "1..*" LineaFactura
```

### Caso B. Equipo y Jugador

**Relación:** Agregación.

Un equipo puede tener varios jugadores o ninguno. Un jugador puede existir sin pertenecer a un equipo.

```mermaid
classDiagram
Equipo "0..1" o-- "0..*" Jugador
```

### Caso C. Profesor y Alumno

**Relación:** Asociación.

Un profesor puede tener varios alumnos y un alumno varios profesores. Ambos pueden existir sin estar relacionados.

```mermaid
classDiagram
Profesor "0..*" -- "0..*" Alumno
```

### Caso D. Impresora y Documento

**Relación:** Dependencia.

La impresora utiliza el documento para imprimirlo, pero no lo almacena.

```mermaid
classDiagram
Impresora ..> Documento
```

### Caso E. PatineteElectrico y TelefonoMovil

**Relación:** Realización.

Las dos clases implementan la interfaz Recargable.

```mermaid
classDiagram
class Recargable {
    <<interface>>
}
PatineteElectrico ..|> Recargable
TelefonoMovil ..|> Recargable
```

### Caso F. Pelicula y Serie

**Relación:** Herencia.

Una película y una serie son tipos de contenido audiovisual, por lo que heredan de esa clase.

```mermaid
classDiagram
ContenidoAudiovisual <|-- Pelicula
ContenidoAudiovisual <|-- Serie
```

### Caso G. Usuario y Perfil

**Relación:** Asociación.

Un usuario puede tener un perfil o ninguno, pero cada perfil pertenece a un único usuario.

```mermaid
classDiagram
Usuario "1" -- "0..1" Perfil
```

### Caso H. Proyecto y Alumno

**Relación:** Agregación.

Un proyecto está formado por entre dos y cuatro alumnos. Cada alumno puede participar como máximo en un proyecto.

```mermaid
classDiagram
Proyecto "0..1" o-- "2..4" Alumno
```


## Ejercicio 6. Reflexión final

### 1. ¿Por qué habéis decidido que Videojuego sea una clase abstracta?

Porque no queremos crear videojuegos genéricos, sino videojuegos físicos o digitales. Además, podemos reutilizar los atributos y métodos comunes.

### 2. ¿Por qué Descargable es una interfaz y no una clase abstracta?

Porque define una funcionalidad que pueden implementar distintas clases sin necesidad de heredar de una misma clase.

### 3. ¿Qué relación existe entre Pedido y LineaPedido?

Es una composición, porque las líneas de pedido no pueden existir sin su pedido. Cada pedido tiene una o varias líneas y cada línea pertenece a un único pedido.

Las multiplicidades son 1 y 1..*.

### 4. ¿Por qué ListaFavoritos y Videojuego no deberían relacionarse mediante composición?

Porque si eliminamos una lista de favoritos, los videojuegos deben seguir existiendo. Por eso sería más adecuada una agregación.

### 5. ¿Qué modificarías si un pedido pudiera pertenecer a varios usuarios?

Cambiaría la multiplicidad del lado de Usuario de 1 a 1..*, ya que un pedido podría pertenecer a varios usuarios. La relación sería de muchos a muchos.
