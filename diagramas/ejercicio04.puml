@startuml
skinparam classAttributeIconSize 0

abstract class Videojuego {
  - codigo: String
  - titulo: String
  - precio: double
  - clasificacionEdades: int
  + {abstract} calcularPrecioFinal(): double
  + getCodigo(): String
  + getTitulo(): String
  + getPrecio(): double
}

class VideojuegoDigital {
  - tamanoGB: double
  + calcularPrecioFinal(): double
  + descargar(): void
}

class VideojuegoFisico {
  - unidadesDisponibles: int
  - costeEnvio: double
  + calcularPrecioFinal(): double
}

' Ampliacion voluntaria (Principio Open/Closed)
class VideojuegoSuscripcion {
  - cuotaMensual: double
  - fechaRenovacion: LocalDate
  + calcularPrecioFinal(): double
}

interface Descargable {
  + descargar(): void
}

class Usuario {
  - nombre: String
  - correo: String
  - contrasena: String
  + registrarse(): void
  + iniciarSesion(): boolean
}

class Pedido {
  - numeroIdentificativo: String
  - fecha: LocalDate
  - estado: String
  + calcularTotal(): double
}

class LineaPedido {
  - cantidad: int
  - precioUnitario: double
  + calcularSubtotal(): double
}

class ListaFavoritos {
  - nombre: String
  + agregarVideojuego(v: Videojuego): void
  + eliminarVideojuego(v: Videojuego): void
}

Videojuego <|-- VideojuegoDigital
Videojuego <|-- VideojuegoFisico
Videojuego <|-- VideojuegoSuscripcion
Descargable <|.. VideojuegoDigital

Usuario "1" -- "0..*" Pedido : realiza >
Pedido "1" *-- "1..*" LineaPedido : contiene >
LineaPedido "0..*" --> "1" Videojuego : refiere a >
Usuario "1" *-- "0..*" ListaFavoritos : crea >
ListaFavoritos "0..*" o-- "0..*" Videojuego : incluye >
@enduml