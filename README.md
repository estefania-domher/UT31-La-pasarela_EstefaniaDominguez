# 🎮 UT3.1 · La pasarela

**Motores de Videojuegos · 2.º DAM · Godot 4 · Plataformas 2D**

> **Objetivo:** cruzar el hueco, aterrizar en la plataforma derecha y llegar a la meta. En la escena con obstáculo hay un segundo salto, por encima de un bloque naranja.

## 🕹️ Cómo jugar

Importa `project.godot` en Godot y pulsa **F5**. Cuando completes el recorrido aparecerá el mensaje **Meta alcanzada**.

| Tecla | Acción |
| :---: | --- |
| <kbd>←</kbd> <kbd>→</kbd> | Mover al personaje |
| <kbd>Espacio</kbd> | Saltar |
| <kbd>R</kbd> | Volver a la salida |

| Escena | Qué encontrarás |
| --- | --- |
| [`laboratorio_obstaculo.tscn`](laboratorio_obstaculo.tscn) | **F5.** Salta el hueco, aterriza y vuelve a saltar para superar el bloque naranja. |
| [`laboratorio.tscn`](laboratorio.tscn) | **F6** con la escena abierta. Es el recorrido original donde se hizo la comparación A/B. |

## 🧪 Prueba A/B

| Apartado | Qué se probó |
| --- | --- |
| **Qué hice y dónde** | En `laboratorio.tscn`, salí de la plataforma izquierda y mantuve la dirección hacia la derecha. Hice dos intentos con A antes del cambio. Tras aterrizar cerca del borde en el primer intento, retrasé el salto en el segundo. En B repetí cada intento desde la misma salida y con el mismo punto de salto que en A. |
| **Parámetro inicial → nuevo** | **Jugador → Inspector → Velocidad Salto** (`velocidad_salto`), de **365** a **420**. |
| **Qué esperaba** | Que el impulso vertical mantuviera al personaje más tiempo en el aire y que, al seguir pulsando derecha, aterrizara más adentro de la plataforma. |
| **Qué ocurrió en A · 365** | En el **intento 1**, saltó en x ≈ 192, aterrizó en x ≈ 412, cerca del borde de la plataforma derecha, y llegó a la meta. En el **intento 2**, saltó más tarde, en x ≈ 228, aterrizó en x ≈ 454 y llegó a la meta. |
| **Qué ocurrió en B · 420** | En el **intento 1**, saltó en x ≈ 192 y aterrizó en x ≈ 444. En el **intento 2**, saltó en x ≈ 228 y aterrizó en x ≈ 486. Llegó a la meta en ambos. Las posiciones se redondearon al píxel más cercano. |
| **Qué dejaría y por qué** | Conservaría **420**. El personaje aterrizó unos **33 píxeles más adentro** con el mismo punto de salto en cada par de intentos. Ese margen permite saltar antes y llegar con más espacio entre el personaje y el borde. |

> [!NOTE]
> Los cuatro intentos son una prueba de referencia ejecutada en Godot con entradas automatizadas. La IA sugirió probar **420**. Para comprobar la sugerencia, se repitieron los dos puntos de salto con cada valor y se registraron el aterrizaje y la llegada a meta.

## 🔁 Cómo repetir la prueba

1. Abre `laboratorio.tscn` y selecciona **Jugador** en el árbol de la escena.
2. Pon **Velocidad Salto** en **365** y pulsa **F6**. Haz dos intentos con <kbd>R</kbd> entre ellos. Para aproximarte a la prueba, salta una vez algo después de la mitad de la primera plataforma y la otra cerca de sus dos tercios.
3. Detén la escena y cambia solo **Velocidad Salto** a **420**. Pulsa **F6** y repite los dos intentos, usando las mismas referencias para saltar.
4. Anota dónde aterrizas y si llegas a la meta. Guarda la escena con <kbd>Ctrl</kbd> + <kbd>S</kbd> al terminar.
