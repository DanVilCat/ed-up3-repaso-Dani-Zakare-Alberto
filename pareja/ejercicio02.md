# Ejercicio 2: Detectives UML

## 1 y 2. Errores detectados y justificación

1. **`ContenidoMultimedia` no es abstracta:** El enunciado exige que *"no se pueden crear contenidos multimedia genéricos"*, pero aparece como clase concreta (`C`). Debe declararse como `abstract`.
2. **El método `reproducir()` no es abstracto en la superclase:** Si *"cada tipo de contenido se reproduce de una manera diferente"*, `reproducir()` en `ContenidoMultimedia` debe ser abstracto para obligar a `Cancion` y `Podcast` a implementarlo.
3. **Falta de encapsulación en `ContenidoMultimedia`:** Los atributos `titulo` y `duracion` tienen visibilidad pública (`+`), incumpliendo que *"los atributos deben estar encapsulados"*. Deben ser privados (`-`) o protegidos (`#`).
4. **Duplicación de atributos en las subclases:** `Cancion` y `Podcast` vuelven a declarar `-titulo: String` y `-duracion: int`, cuando ya los heredan de `ContenidoMultimedia`. Deben eliminarse de ambas subclases.
5. **Relación incorrecta con la interfaz `Descargable`:** Se ha dibujado una línea continua (asociación) entre las subclases y `Descargable` en lugar de una **realización de interfaz** (flecha discontinua con triángulo hueco `..|>`).
6. **Faltan métodos de acceso (`getters`):** Al encapsular los atributos en privado (`-`), la superclase debería incluir `getTitulo()` y `getDuracion()` para que las subclases puedan consultarlos.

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