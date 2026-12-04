# Ejercicio 1: Validación de conocimientos

1. **Diferencia entre clase y objeto:** La clase es la plantilla o molde que define atributos y métodos; el objeto es una instancia concreta creada a partir de esa clase. *Ejemplo:* `Coche` es la clase y un Seat Ibiza rojo con matrícula `1234ABC` es un objeto.
2. **Clase abstracta con solo métodos concretos:** Sí, en Java/UML es totalmente válido declarar una clase como `abstract` aunque todos sus métodos tengan implementación, simplemente para evitar que se puedan crear instancias directas de ella.
3. **Diferencia entre clase abstracta e interfaz:** Una clase abstracta puede tener atributos con estado y métodos implementados, y solo admite herencia simple (`extends`). Una interfaz define un contrato de comportamiento (métodos abstractos por defecto) y una clase puede implementar varias (`implements`).
4. **Símbolos de visibilidad:**
   * `+` Público (`public`)
   * `-` Privado (`private`)
   * `#` Protegido (`protected`)
   * `~` Paquete / por defecto (`package`)
5. **Acceso de una subclase a atributo privado:** No de forma directa; debe hacerlo a través de métodos públicos o protegidos de la superclase (como *getters* y *setters*).
6. **Diferencia entre agregación y composición:** Ambas indican una relación "tiene un" (todo-parte), pero en la **agregación** las partes pueden existir de forma independiente si se destruye el todo (rombo hueco), mientras que en la **composición** el ciclo de vida de las partes depende totalmente del todo y se eliminan con él (rombo relleno).
7. **Diferencia entre dependencia y realización:** La **dependencia** (flecha discontinua) indica que una clase usa temporalmente a otra (por ejemplo, como parámetro de un método). La **realización** (flecha discontinua con triángulo hueco) indica que una clase implementa el contrato definido por una interfaz.
8. **Multiplicidades:**
   * `0..1`: Cero o uno (opcional).
   * `0..*`: Cero o muchos (sin límite).
   * `1..*`: Uno o muchos (al menos uno obligatorio).
9. **Herencia múltiple en Java:** No permite herencia múltiple de clases para evitar ambigüedades (problema del diamante). Como alternativa, permite implementar múltiples interfaces (`implements`).
10. **Sustantivos como clases:** No todos; algunos sustantivos son atributos de una clase, actores externos o datos irrelevantes para el sistema. *Ejemplo:* En "El usuario introduce su nombre y correo", `Usuario` es la clase, mientras que `nombre` y `correo` son sus atributos.
11. **Firma UML del método:** `+ ingresar(cantidad: double): double` *(o `float`/`BigDecimal`)*.
12. **¿`Coche` hereda de `Motor`?:** No es correcto, porque la herencia representa una relación *"es un"* (un coche no es un motor). La alternativa correcta es usar **composición** (un `Coche` *tiene un* `Motor`)[cite: 2].
---

# Ejercicio 3: Relaciones y cardinalidades

* **Caso A (`Factura` y `LineaFactura`):**
  * **Relación:** Composición (`Factura` ◆── `LineaFactura`).
  * **Multiplicidades:** `1` en `Factura` y `1..*` en `LineaFactura`.
  * **Justificación:** La factura está formada por líneas que no tienen sentido ni existencia fuera de ella; si se borra la factura, desaparecen sus líneas.

* **Caso B (`Equipo` y `Jugador`):**
  * **Relación:** Agregación (`Equipo` ◇── `Jugador`).
  * **Multiplicidades:** `0..1` en `Equipo` y `0..*` en `Jugador`.
  * **Justificación:** El equipo agrupa jugadores, pero el jugador puede existir de forma independiente sin pertenecer a ningún equipo.

* **Caso C (`Profesor` y `Alumno`):**
  * **Relación:** Asociación (`Profesor` ─── `Alumno`).
  * **Multiplicidades:** `0..*` en `Profesor` y `0..*` en `Alumno`.
  * **Justificación:** Relación muchos a muchos entre entidades independientes que pueden existir en el sistema sin estar vinculadas entre sí.

* **Caso D (`Impresora` y `Documento`):**
  * **Relación:** Dependencia (`Impresora` - - -> `Documento`).
  * **Multiplicidades:** No aplica en dependencias.
  * **Justificación:** La impresora usa el documento de forma puntual como parámetro en `imprimir()`, sin guardarlo como atributo.

* **Caso E (`PatineteElectrico`, `TelefonoMovil` y `Recargable`):**
  * **Relación:** Realización de interfaz (`PatineteElectrico` - - -▷ `Recargable` y `TelefonoMovil` - - -▷ `Recargable`).
  * **Multiplicidades:** No aplica.
  * **Justificación:** Ambas clases implementan el contrato de operaciones definido por la interfaz `Recargable`.

* **Caso F (`Pelicula`, `Serie` y `ContenidoAudiovisual`):**
  * **Relación:** Herencia / Generalización (`Pelicula` ───▷ `ContenidoAudiovisual` y `Serie` ───▷ `ContenidoAudiovisual`).
  * **Multiplicidades:** No aplica.
  * **Justificación:** Tanto película como serie son especializaciones ("es un") de contenido audiovisual.

* **Caso G (`Usuario` y `Perfil`):**
  * **Relación:** Asociación (o Composición si el perfil no existe sin usuario) (`Usuario` ─── `Perfil`).
  * **Multiplicidades:** `1` en `Usuario` y `0..1` en `Perfil`.
  * **Justificación:** Un usuario puede no tener perfil o tener uno solo, y cada perfil está asociado obligatoriamente a un único usuario.

* **Caso H (`Proyecto` y `Alumno`):**
  * **Relación:** Agregación (`Proyecto` ◇── `Alumno`).
  * **Multiplicidades:** `0..1` en `Proyecto` y `2..4` en `Alumno`.
  * **Justificación:** El proyecto se compone de un grupo de 2 a 4 alumnos, pero los alumnos existen aunque no estén asignados a ningún proyecto (`0..1`).

---

# Ejercicio 6: Reflexión final

1. **¿Por qué `Videojuego` es abstracta?** Porque el enunciado prohíbe crear videojuegos genéricos y cada subtipo (`VideojuegoDigital` y `VideojuegoFisico`) calcula su precio final de manera diferente, obligando a definir `calcularPrecioFinal()` como método abstracto.
2. **¿Por qué `Descargable` es interfaz y no clase abstracta?** Porque define una capacidad o comportamiento puntual (`descargar()`) que solo aplica a ciertos tipos de videojuegos (los digitales) y podría aplicarse a otros productos futuros sin comprometer la jerarquía de herencia simple.
3. **Relación entre `Pedido` y `LineaPedido`:** Es una **composición** con multiplicidad `1` en `Pedido` y `1..*` en `LineaPedido`. Un pedido necesita al menos una línea para existir, y las líneas no pueden existir de forma independiente fuera del pedido.
4. **¿Por qué `ListaFavoritos` y `Videojuego` no usan composición?** Porque si el usuario elimina una lista de favoritos, los videojuegos deben seguir existiendo en la plataforma (por tanto es una **agregación** o asociación `0..*` a `0..*`).
5. **Si un pedido pudiera pertenecer a varios usuarios:** Cambiaría la multiplicidad en el extremo de `Usuario` de `1` a `1..*` (relación muchos a muchos con `Pedido` en `0..*`).
6. **Error o aspecto mejorable detectado en la auditoría:** *(Rellenar tras intercambiar el diagrama con la otra pareja en el Ejercicio 5; por ejemplo: faltaba encapsular atributos con `-` o faltaba indicar alguna multiplicidad en los extremos de la asociación).*
