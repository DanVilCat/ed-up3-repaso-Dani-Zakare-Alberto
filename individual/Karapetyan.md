# Ejercicios Individuales - Zakare Karapetyan

## Ejercicio 1

1. **Diferencia entre clase y objeto:** La clase es la plantilla donde pones los atributos y los métodos, y el objeto es ya un elemento concreto creado a partir de esa clase. Por ejemplo, `Coche` sería la clase y un Seat Ibiza rojo con matrícula `1234ABC` sería un objeto.
2. **¿Puede una clase abstracta tener solo métodos concretos?** Sí, en Java puedes poner `abstract` en la clase aunque todos sus métodos tengan código, simplemente para que no se puedan crear objetos directamente de ella con `new`.
3. **Diferencia entre clase abstracta e interfaz:** Una clase abstracta puede tener atributos y métodos ya programados, pero en Java solo puedes heredar de una (`extends`). Una interfaz solo dice qué métodos hay que implementar y una clase puede implementar varias (`implements`).
4. **Símbolos de visibilidad:**
   - `+` public (público)
   - `-` private (privado)
   - `#` protected (protegido)
   - `~` package (paquete / por defecto)
5. **¿Puede una subclase acceder a un atributo privado de su superclase?** Directamente no, porque es `private`. Tiene que hacerlo usando getters o setters públicos o protegidos de la clase padre.
6. **Diferencia entre agregación y composición:** En las dos una clase contiene a otra, pero en la agregación si borras la clase principal las partes siguen existiendo (rombo hueco), y en la composición si borras la principal se borran también sus partes (rombo relleno).
7. **Diferencia entre dependencia y realización:** La dependencia (flecha discontinua) es cuando una clase usa a otra de forma puntual, por ejemplo pasándola como parámetro en un método. La realización (flecha discontinua con triángulo hueco) es cuando una clase implementa una interfaz.
8. **Multiplicidades:**
   - `0..1`: cero o uno
   - `0..*`: cero o muchos
   - `1..*`: uno o muchos (mínimo uno)
9. **Herencia múltiple en Java:** Java no deja heredar de varias clases a la vez para evitar problemas si dos clases padre tienen un método con el mismo nombre. Para eso están las interfaces, que sí puedes implementar varias.
10. **¿Todos los sustantivos del enunciado son clases?** No, muchos son simples atributos de una clase o cosas que no hace falta meter en el diagrama. Por ejemplo, si dice "el usuario mete su nombre y correo", `Usuario` es la clase pero `nombre` y `correo` son atributos.
11. **Firma UML del método:** `+ ingresar(cantidad: double): double`
12. **¿Es correcto que Coche herede de Motor?** No, porque la herencia es "es un" y un coche no es un motor. Ahí va una composición porque el coche tiene un motor.

---

## Ejercicio 3

- **Caso A (`Factura` y `LineaFactura`):** Composición (`1` en `Factura` y `1..*` en `LineaFactura`). Una factura tiene varias líneas y si borras la factura las líneas no tienen sentido por separado.
- **Caso B (`Equipo` y `Jugador`):** Agregación (`0..1` en `Equipo` y `0..*` en `Jugador`). Un equipo tiene jugadores, pero un jugador puede estar sin equipo perfectamente.
- **Caso C (`Profesor` y `Alumno`):** Asociación (`0..*` en `Profesor` y `0..*` en `Alumno`). Es una relación muchos a muchos entre dos clases que existen por separado.
- **Caso D (`Impresora` y `Documento`):** Dependencia (sin multiplicidades). La impresora solo usa el documento al llamar a `imprimir()`, no se lo queda guardado.
- **Caso E (`PatineteElectrico`, `TelefonoMovil` y `Recargable`):** Realización de interfaz (sin multiplicidades). Las dos clases implementan el método de la interfaz `Recargable`.
- **Caso F (`Pelicula`, `Serie` y `ContenidoAudiovisual`):** Herencia (sin multiplicidades). Tanto una película como una serie son tipos de contenido audiovisual.
- **Caso G (`Usuario` y `Perfil`):** Asociación (`1` en `Usuario` y `0..1` en `Perfil`). Cada perfil es de un usuario concreto y el usuario puede tener uno o ninguno.
- **Caso H (`Proyecto` y `Alumno`):** Agregación (`0..1` en `Proyecto` y `2..4` en `Alumno`). El proyecto lo forman entre 2 y 4 alumnos, pero los alumnos siguen existiendo aunque no tengan proyecto asignado.

---

## Ejercicio 6

1. **¿Por qué `Videojuego` es abstracta?** Porque el enunciado dice que no se pueden crear videojuegos genéricos y cada tipo calcula su precio final de una forma distinta, así que `calcularPrecioFinal()` tiene que ser abstracto.
2. **¿Por qué `Descargable` es interfaz y no clase abstracta?** Porque descargar es algo que solo hacen los juegos digitales y no los físicos, y haciéndolo interfaz no gastamos la herencia única de Java.
3. **Relación entre `Pedido` y `LineaPedido`:** Composición con multiplicidad `1` en `Pedido` y `1..*` en `LineaPedido`. Un pedido tiene como mínimo una línea y las líneas no existen fuera de su pedido.
4. **¿Por qué `ListaFavoritos` y `Videojuego` no son composición?** Porque si borras una lista de favoritos los juegos no se borran de la tienda, siguen ahí. Por eso es agregación.
5. **¿Qué cambiaría si un pedido pudiera ser de varios usuarios?** Que la multiplicidad en el lado de `Usuario` pasaría de `1` a `1..*`, quedando una relación muchos a muchos.
6. **Error detectado en la auditoría:** En el diagrama del otro grupo pusieron asociación simple en vez de composición entre `Usuario` y `ListaFavoritos`, y además faltaban los getters y setters en las clases con atributos privados (y tenían los atributos de `Videojuego` como `protected` en vez de `private`).