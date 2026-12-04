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