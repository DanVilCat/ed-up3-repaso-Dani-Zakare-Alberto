# Ejercicios Individuales - Zakare Karapetyan

## Ejercicio 1: Validación de conocimientos

1. **Diferencia entre clase y objeto:** La clase es la plantilla o molde donde se definen los atributos y métodos, mientras que el objeto es una instancia concreta creada a partir de esa clase. Por ejemplo, `Coche` sería la clase y un Seat Ibiza rojo con matrícula `1234ABC` sería un objeto.
2. **¿Puede una clase abstracta contener únicamente métodos concretos?** Sí, en Java se puede declarar una clase como `abstract` aunque todos sus métodos estén implementados, simplemente para impedir que se puedan crear objetos directamente de ella.
3. **Diferencia entre clase abstracta e interfaz:** Una clase abstracta puede tener atributos con estado y métodos ya implementados, y solo permite herencia simple (`extends`). Una interfaz define los métodos que deben implementarse (contrato) y una clase puede implementar varias interfaces a la vez (`implements`).
4. **Símbolos de visibilidad:**
   * `+` Público (`public`)
   * `-` Privado (`private`)
   * `#` Protegido (`protected`)
   * `~` Paquete / por defecto (`package`)
5. **¿Puede una subclase acceder directamente a un atributo privado de su superclase?** No directamente. Tiene que hacerlo mediante métodos públicos o protegidos de la superclase, como los getters y setters.
6. **Diferencia entre agregación y composición:** Ambas son relaciones de tipo "tiene un" (todo-parte), pero en la agregación las partes pueden existir por separado si se borra el todo (rombo hueco), mientras que en la composición las partes dependen del todo y se eliminan con él (rombo relleno).
7. **Diferencia entre dependencia y realización:** La dependencia (flecha discontinua) indica que una clase usa a otra de forma puntual, por ejemplo al recibirla como parámetro en un método. La realización (flecha discontinua con triángulo hueco) indica que una clase implementa los métodos de una interfaz.
8. **Multiplicidades:**
   * `0..1`: Cero o uno (opcional).
   * `0..*`: Cero o muchos.
   * `1..*`: Uno o muchos (al menos uno obligatorio).
9. **Herencia múltiple en Java:** Java no permite herencia múltiple de clases para evitar conflictos si dos superclases tienen el mismo método (problema del diamante). Como alternativa, permite implementar varias interfaces (`implements`).
10. **¿Todos los sustantivos de un enunciado deben convertirse en clases?** No, muchos sustantivos son atributos de una clase, actores externos o datos que no hace falta modelar. Por ejemplo, en "El usuario introduce su nombre y correo", `Usuario` es la clase, pero `nombre` y `correo` son atributos.
11. **Firma UML del método:** `+ ingresar(cantidad: double): double`
12. **¿Es correcto que Coche herede de Motor?** No, porque la herencia representa una relación "es un" y un coche no es un motor. Lo correcto es usar composición, ya que un coche tiene un motor.

---

## Ejercicio 3: Relaciones y cardinalidades

* **Caso A (`Factura` y `LineaFactura`):**
  * **Relación:** Composición (`Factura` rombo relleno — `LineaFactura`).
  * **Multiplicidades:** `1` en `Factura` y `1..*` en `LineaFactura`.
  * **Justificación:** La factura está formada por líneas que no existen por separado; si se elimina la factura, se borran sus líneas.

* **Caso B (`Equipo` y `Jugador`):**
  * **Relación:** Agregación (`Equipo` rombo hueco — `Jugador`).
  * **Multiplicidades:** `0..1` en `Equipo` y `0..*` en `Jugador`.
  * **Justificación:** Un equipo agrupa jugadores, pero el jugador puede existir sin pertenecer a ningún equipo.

* **Caso C (`Profesor` y `Alumno`):**
  * **Relación:** Asociación (`Profesor` — `Alumno`).
  * **Multiplicidades:** `0..*` en `Profesor` y `0..*` en `Alumno`.
  * **Justificación:** Es una relación muchos a muchos entre dos clases independientes que pueden existir sin estar vinculadas entre sí.

* **Caso D (`Impresora` y `Documento`):**
  * **Relación:** Dependencia (`Impresora` flecha discontinua — `Documento`).
  * **Multiplicidades:** No aplica.
  * **Justificación:** La impresora usa el documento solo en el momento de ejecutar `imprimir()`, pero no lo guarda como atributo.

* **Caso E (`PatineteElectrico`, `TelefonoMovil` y `Recargable`):**
  * **Relación:** Realización de interfaz (`PatineteElectrico` y `TelefonoMovil` con flecha discontinua y triángulo hueco hacia `Recargable`).
  * **Multiplicidades:** No aplica.
  * **Justificación:** Ambas clases implementan las operaciones definidas en la interfaz `Recargable`.

* **Caso F (`Pelicula`, `Serie` y `ContenidoAudiovisual`):**
  * **Relación:** Herencia (`Pelicula` y `Serie` con línea continua y triángulo hueco hacia `ContenidoAudiovisual`).
  * **Multiplicidades:** No aplica.
  * **Justificación:** Tanto película como serie son tipos específicos ("es un") de contenido audiovisual.

* **Caso G (`Usuario` y `Perfil`):**
  * **Relación:** Asociación (`Usuario` — `Perfil`).
  * **Multiplicidades:** `1` en `Usuario` y `0..1` en `Perfil`.
  * **Justificación:** Un usuario puede no tener perfil o tener uno, y cada perfil pertenece a un único usuario.

* **Caso H (`Proyecto` y `Alumno`):**
  * **Relación:** Agregación (`Proyecto` rombo hueco — `Alumno`).
  * **Multiplicidades:** `0..1` en `Proyecto` y `2..4` en `Alumno`.
  * **Justificación:** El proyecto está formado por un grupo de 2 a 4 alumnos, pero los alumnos existen en el sistema aunque no estén en ningún proyecto.

---

## Ejercicio 6: Reflexión final

1. **¿Por qué `Videojuego` es una clase abstracta?** Porque el enunciado indica que no se pueden crear videojuegos genéricos y además cada tipo de videojuego calcula su precio final de una manera distinta, así que `calcularPrecioFinal()` debe ser abstracto.
2. **¿Por qué `Descargable` es una interfaz y no una clase abstracta?** Porque representa una funcionalidad concreta (`descargar()`) que solo tienen los videojuegos digitales y no los físicos, y además permite que otras clases futuras puedan implementarla sin gastar la herencia única de Java.
3. **Relación entre `Pedido` y `LineaPedido`:** Es una composición con multiplicidad `1` en `Pedido` y `1..*` en `LineaPedido`, porque un pedido tiene al menos una línea y las líneas no pueden existir fuera del pedido al que pertenecen.
4. **¿Por qué `ListaFavoritos` y `Videojuego` no se relacionan por composición?** Porque si un usuario borra una lista de favoritos, los videojuegos no se eliminan de la plataforma, siguen existiendo. Por eso es una agregación.
5. **¿Qué cambiaría si un pedido pudiera pertenecer a varios usuarios?** Cambiaría la multiplicidad en el extremo de `Usuario` de `1` a `1..*`, pasando a ser una relación muchos a muchos (`1..*` a `0..*`).
6. **Error o aspecto mejorable detectado en la auditoría:** En el diagrama del otro grupo habían representado la relación entre `Usuario` y `ListaFavoritos` como una asociación simple en lugar de una composición, y faltaban los getters y setters en las clases con atributos privados (además de dejar los atributos de `Videojuego` como `protected` en vez de `private`).