# Ejercicio 2: Detectives UML

## Errores detectados y justificación

1. **`ContenidoMultimedia` no es abstracta:** El enunciado dice que no se pueden crear contenidos multimedia genéricos, pero está puesta como clase normal. Tiene que ser `abstract`.
2. **El método `reproducir()` no es abstracto:** Como cada contenido se reproduce de una forma distinta, `reproducir()` en `ContenidoMultimedia` tiene que ser abstracto para obligar a `Cancion` y `Podcast` a implementarlo.
3. **Falta de encapsulación:** En `ContenidoMultimedia`, `titulo` y `duracion` están públicos (`+`), cuando el enunciado pide que los atributos estén encapsulados. Deben ir en privado (`-`).
4. **Atributos duplicados:** `Cancion` y `Podcast` vuelven a declarar `-titulo: String` y `-duracion: int`, pero ya los heredan de `ContenidoMultimedia`, así que sobran en las subclases.
5. **Relación mal dibujada con `Descargable`:** Han puesto una línea continua normal hacia la interfaz `Descargable` en vez de una realización de interfaz (flecha discontinua con triángulo hueco `..|>`).
6. **Faltan getters en la superclase:** Al poner `titulo` y `duracion` en privado en `ContenidoMultimedia`, hacen falta métodos públicos como `getTitulo()` y `getDuracion()` para poder consultarlos desde fuera o desde las subclases.

## Diagrama corregido (PlantUML)

```plantuml
@startuml
abstract class ContenidoMultimedia {
  - titulo: String
  - duracion: int
  + {abstract} reproducir(): void
  + pausar(): void
  + getTitulo(): String
  + getDuracion(): int
}

class Cancion {
  - artista: String
  + reproducir(): void
  + descargar(): void
}

class Podcast {
  - presentador: String
  + reproducir(): void
  + descargar(): void
}

interface Descargable {
  + descargar(): void
}

ContenidoMultimedia <|-- Cancion
ContenidoMultimedia <|-- Podcast
Descargable <|.. Cancion
Descargable <|.. Podcast
@enduml