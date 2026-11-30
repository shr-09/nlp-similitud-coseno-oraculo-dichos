# NLP: Oráculo de Dichos con Similitud de Coseno

Este es un microproyecto de Procesamiento de Lenguaje Natural (NLP) que actúa como un oráculo interactivo, donde el usuario escribe un pensamiento en lenguaje cotidiano, y el sistema le responde con el dicho o refrán que mejor se adapta a su situación.

### Ejemplo
* **Tú escribes:** *"estoy quebrado y no tengo plata para nada"*
* **El oráculo responde:** *"Estar en la olla"*

## ¿Cómo funciona? (El modelo matemático)

En este proyecto los dichos usan un lenguaje metafórico (ej. *"No dar papaya"* o *"Camarón que se duerme..."*), el cual casi nunca comparte palabras con lo que escribe el usuario (ej. *"tengo miedo de que me roben"* o *"me distraje y perdí mi oportunidad"*).

Para resolverlo, el sistema usa las siguientes técnicas:

1. **Vectorización por palabras clave (Bag-of-Words):** En lugar de vectorizar la frase literal del dicho, el dataset incluye etiquetas en lenguaje cotidiano para cada uno (ej. `["descuido", "exponerse al peligro", "robo"]`). Tanto estas etiquetas como el texto del usuario se convierten en vectores numéricos contando la frecuencia de cada palabra.
2. **Similitud de Coseno:** Se calcula el ángulo entre el vector del usuario y el vector de cada dicho usando la fórmula:
   $$ \cos(\theta) = \frac{u \cdot v}{\lVert u \rVert \, \lVert v \rVert} $$
   El sistema busca el dicho con la menor distancia (el vector más paralelo al pensamiento del usuario).

## Características adicionales

* **Manejo de empates:** Si varios dichos quedan igual de cerca del pensamiento del usuario, el sistema elige uno al azar entre los empatados.
* **Manejo de vectores vacíos:** Si el usuario escribe algo que no comparte ninguna palabra con el vocabulario del dataset, el modelo evita la división por cero y le avisa al usuario que la respuesta es aleatoria porque no hubo coincidencias.
* **Interfaz interactiva:** Incluye una demo funcional construida con **Gradio**.