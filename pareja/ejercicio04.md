
# Ejercicio 4. Diseño de un sistema completo

## Plataforma de gestión de videojuegos

### Clases concretas

- VideojuegoDigital
- VideojuegoFisico
- VideojuegoSuscripcion
- Usuario
- Pedido
- LineaPedido
- ListaFavoritos

### Clase abstracta

- Videojuego

### Interfaz

- Descargable

## Relaciones y multiplicidades

| Clases | Relación | Multiplicidades |
|---|---|---|
| Usuario - Pedido | Asociación | 1 - 0..* |
| Pedido - LineaPedido | Composición | 1 - 1..* |
| LineaPedido - Videojuego | Asociación | 0..* - 1 |
| Usuario - ListaFavoritos | Composición | 1 - 0..* |
| ListaFavoritos - Videojuego | Agregación | 0..* - 0..* |

## Justificación de las decisiones de diseño

1. Videojuego es una clase abstracta porque no se pueden crear videojuegos genéricos y así podemos reutilizar los atributos comunes.

2. Utilizamos la interfaz Descargable porque los videojuegos digitales tienen la funcionalidad de descargarse.

3. Entre Pedido y LineaPedido utilizamos composición porque las líneas dependen del pedido y no pueden existir sin él.

4. Entre ListaFavoritos y Videojuego utilizamos agregación porque al eliminar una lista los videojuegos siguen existiendo.

5. Los atributos son privados para respetar la encapsulación.

## Ampliación voluntaria

Hemos añadido la clase VideojuegoSuscripcion, que hereda de Videojuego y contiene la cuota mensual y la fecha de renovación.

Esto está relacionado con el principio Open/Closed de SOLID, porque podemos ampliar el sistema añadiendo una clase sin modificar innecesariamente las que ya existen.

## Código PlantUML

[Ver código del diagrama](../diagramas/ejercicio04.puml)

## Diagrama UML

![Diagrama de clases](../img/ejercicio04.png)
