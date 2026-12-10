# Ejercicio 5: Auditoría de software

## Ficha de revisión

| Criterio | Sí / No |
| :--- | :---: |
| Se han identificado todas las clases necesarias. | Sí |
| Se diferencian las clases concretas, abstractas e interfaces. | Sí |
| Los atributos y métodos tienen una sintaxis UML correcta. | Sí |
| Se aplica correctamente la encapsulación. | No |
| No se duplican atributos comunes. | Sí |
| Las relaciones de herencia están correctamente representadas. | Sí |
| Se diferencia asociación, agregación y composición. | No |
| La realización de interfaces está correctamente representada. | Sí |
| Las multiplicidades son correctas en ambos extremos. | Sí |
| El diagrama es legible y cumple los requisitos. | Sí |

## Observaciones razonadas

1. **Relación de asociación en lugar de composición entre `Usuario` y `ListaFavoritos`:** En el diagrama han puesto una asociación normal (`Usuario "1" -- "0..*" ListaFavoritos`) en vez de una composición (`*--`). Como una lista de favoritos pertenece exclusivamente a un usuario y deja de existir si se borra su cuenta, corresponde una relación de composición.
2. **Encapsulación incompleta (faltan getters y atributos en `protected`):** En `Videojuego` han declarado los atributos como protegidos (`#`) en lugar de privados (`-`), y en el resto de clases han puesto los atributos en privado (`-`) pero no han añadido los métodos públicos `get` y `set` necesarios para poder leer o actualizar esos valores desde fuera de cada clase.