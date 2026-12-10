# Mini-Reto (UD4): Serpiente de dominó

**Fuente:** [aceptaelreto.com · Problema 845](https://aceptaelreto.com/problem/statement.php?id=845&cat=23)

**Objetivo:** Aplicar las estructuras de datos dinámicas de la Unidad 4 —en especial `HashMap`— para resolver un problema real de programación competitiva.

**Resultados de Aprendizaje (RAs) Trabajados:**

* **RA4: Desarrolla programas organizando la información disponible mediante estructuras de datos dinámicas.**
* **RA2: Escribe y depura código, analizando y utilizando las estructuras de control del lenguaje.**

---

### Enunciado

Un juego de dominó estándar tiene **28 fichas únicas**: todas las parejas posibles de los números del 0 al 6. El orden de los extremos no importa —la ficha `1·2` y la `2·1` son la misma pieza física—, así que cada par solo aparece una vez por juego.

Paz monta "serpientes de dominó": coloca fichas de pie en fila para que, al caer la primera, golpee a la siguiente y se produzca una reacción en cadena. Para que todo funcione correctamente, las fichas deben seguir las **reglas del juego original**:

> La **mitad inferior** de cada ficha debe coincidir con la **mitad superior** de la ficha siguiente.

Paz puede necesitar más de un juego si la serpiente contiene fichas repetidas, ya que dentro de un mismo juego no puede haber duplicados.

**Tu programa debe:**

1. Leer una secuencia de fichas y comprobar si la serpiente es válida.
2. Si lo es, calcular cuántos juegos de dominó ha tenido que comprar Paz.

---

### El formato de las fichas

Cada ficha se representa con un número de **dos dígitos**:

| Código | Mitad superior | Mitad inferior |
|--------|---------------|---------------|
| `12`   | `1`           | `2`           |
| `04`   | `0`           | `4`           |
| `66`   | `6`           | `6`           |

Las fichas se leen de izquierda a derecha, pero la **primera ficha de la lista es la que cae antes** (está colocada detrás de la segunda).

---

### Entrada y salida

**Entrada:** varios casos de prueba. Cada uno comienza con `n` (número de fichas, `1 ≤ n ≤ 300.000`), seguido de `n` códigos de ficha en la misma línea. La entrada termina con un `0`.

**Salida:** por cada caso, `ERROR` si la serpiente no es válida, o el número mínimo de juegos de dominó necesarios si lo es.

---

### Ejemplo

**Entrada:**
```
4
12 20 04 45
3
12 32 34
5
12 21 11 13 31
0
```

**Salida:**
```
1
ERROR
2
```

**¿Por qué?**

| Fichas | ¿Válida? | Razonamiento |
|--------|----------|--------------|
| `12 20 04 45` | ✅ | `2→2`, `0→0`, `4→4`. Todas distintas → 1 juego. |
| `12 32 34` | ❌ | `12` termina en `2`, pero `32` empieza en `3`. No encajan. |
| `12 21 11 13 31` | ✅ | Válida, pero `{1,2}` y `{1,3}` aparecen 2 veces → 2 juegos. |

---

### Tu Tarea

1. Copia el esqueleto de código en un fichero `SerpienteDomino.java`.
2. **¡No modifiques el método `main`!** Solo completa los métodos marcados con `TO-DO`.
3. Implementa los tres métodos siguiendo su documentación Javadoc.

---

## Recordatorio: Herramientas que necesitarás

!!! tip "Normalizar una ficha"
    La ficha `12` y la ficha `21` son la misma pieza física. Para tratarlas como iguales, puedes representarlas siempre con el número menor primero:

    ```java
    // Ficha con superior=a, inferior=b
    String clave = Math.min(a, b) + "-" + Math.max(a, b);
    // "12" y "21" producen la misma clave: "1-2"
    ```

!!! tip "Contar ocurrencias con HashMap"
    Para saber cuántas veces aparece cada ficha, usa un `HashMap<String, Integer>`:

    ```java
    HashMap<String, Integer> contador = new HashMap<>();

    // Añadir o incrementar una ficha:
    contador.put(clave, contador.getOrDefault(clave, 0) + 1);

    // Obtener el máximo valor:
    int maximo = Collections.max(contador.values());
    ```

!!! tip "Leer cada ficha de la línea"
    Puedes dividir la línea de fichas con `split(" ")` y luego extraer sus dígitos:

    ```java
    String[] partes = linea.split(" ");
    for (String parte : partes) {
        int superior = parte.charAt(0) - '0';
        int inferior = parte.charAt(1) - '0';
    }
    ```

---

## Esqueleto de Código para Rellenar

Copia este código en tu IDE. **Solo debes modificar el cuerpo de los métodos marcados con `TO-DO`**.

```java
import java.util.*;

/**
 * Mini-Reto Unidad 4: Serpiente de dominó.
 *
 * OBJETIVO: Implementar los tres métodos marcados con TO-DO para que
 * el programa lea secuencias de fichas de dominó, compruebe su validez
 * y calcule el número mínimo de juegos necesarios.
 */
public class SerpienteDomino {

    public static void main(String[] args) {
        Scanner teclado = new Scanner(System.in);

        while (teclado.hasNextInt()) {
            int n = teclado.nextInt();
            if (n == 0) break;

            String[] fichas = new String[n];
            for (int i = 0; i < n; i++) {
                fichas[i] = teclado.next();
            }

            if (!esValida(fichas)) {
                System.out.println("ERROR");
            } else {
                System.out.println(contarJuegos(fichas));
            }
        }
    }


    // ################################################################
    // TU TRABAJO COMIENZA AQUÍ
    // ################################################################

    /**
     * Comprueba si la serpiente de dominó es válida según las reglas del juego.
     * La mitad inferior de cada ficha debe coincidir con la mitad superior
     * de la ficha siguiente.
     *
     * @param fichas Array de fichas en formato de dos dígitos (p. ej. "12", "04").
     *               La primera ficha es la que cae antes (está al final de la fila).
     * @return true si la secuencia es válida, false en caso contrario.
     */
    public static boolean esValida(String[] fichas) {
        // TO-DO: Recorre el array y compara la mitad inferior de fichas[i]
        //        con la mitad superior de fichas[i+1].
        //        Recuerda: charAt(0) es la mitad superior, charAt(1) es la inferior.
        return false; // Valor provisional. Cámbialo.
    }

    /**
     * Calcula el número mínimo de juegos de dominó necesarios para montar
     * la serpiente. Cada juego tiene 28 fichas únicas; si una ficha se repite,
     * hace falta un juego adicional.
     *
     * @param fichas Array de fichas válidas (ya se ha comprobado que la serpiente es correcta).
     * @return El número mínimo de juegos de dominó necesarios.
     */
    public static int contarJuegos(String[] fichas) {
        // TO-DO: Usa un HashMap<String, Integer> para contar cuántas veces
        //        aparece cada ficha. Normaliza cada ficha antes de contarla
        //        (el extremo menor va primero) para que "12" y "21" sean la misma clave.
        //        El resultado es el valor máximo del mapa.
        return 0; // Valor provisional. Cámbialo.
    }

    /**
     * Normaliza una ficha de dominó para que el extremo menor siempre vaya primero.
     * Así, "21" y "12" producen la misma clave y se tratan como la misma pieza.
     *
     * @param ficha Código de la ficha en formato de dos dígitos (p. ej. "21").
     * @return      Una cadena con los dígitos ordenados de menor a mayor (p. ej. "1-2").
     */
    public static String normalizar(String ficha) {
        // TO-DO: Extrae los dos dígitos de la ficha con charAt() y construye
        //        la clave con el menor primero, separados por "-".
        return ""; // Valor provisional. Cámbialo.
    }
}
```

---

### Entrega

* Nombra tu fichero como `ud4_domino_[tu_nombre].java`.
