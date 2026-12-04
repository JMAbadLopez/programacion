# Mini-Retos (UD4): Combinando estructuras de datos

**Objetivo:** Practicar el uso combinado de las estructuras de datos de la Unidad 4 para resolver problemas reales.

**RA6:** Escribe programas que manipulen información seleccionando y utilizando tipos avanzados de datos.

---

## **Reto 1:** El recuento de votos

### Enunciado

En una clase se está realizando una votación para elegir al representante de la clase. Cada alumno escribe el nombre del candidato que desea en un papel. Los votos se recogen en una urna y se leen uno a uno.

Tu programa debe leer todos los votos y mostrar, **ordenado de más a menos votos**, qué candidatos han recibido votos y cuántos. Si dos candidatos empatan, aparece primero el que tiene el nombre alfabéticamente menor.

### Entrada

- Un entero `n` con el número de votos (`1 ≤ n ≤ 1000`).
- A continuación, `n` líneas con un nombre cada una.

Los nombres no distinguen mayúsculas: `Ana` y `ANA` cuentan como el mismo voto.

### Salida

Una línea por candidato con el formato `nombre: X votos`, ordenada según lo indicado.

### Ejemplo

**Entrada:**

```
* Escribe el número de votos: 7
Ana
Luis
Ana
Maria
luis
ANA
Maria
```

**Salida:**

```
ana: 3 votos
luis: 2 votos
maria: 2 votos
```

---

## **Reto 2:** La lista de acceso

### Enunciado

Un servidor de videojuegos registra, al final de cada día, dos cosas: la lista de **usuarios con cuenta VIP** (de pago) y el **historial de conexiones** del día, con el nombre de cada jugador cada vez que se ha conectado. Un mismo jugador puede aparecer varias veces si se ha desconectado y vuelto a entrar.

El administrador quiere saber tres cosas:

1. ¿Cuántas conexiones ha habido en total durante el día?
2. ¿Cuántos jugadores distintos han jugado hoy?
3. De esos jugadores distintos, ¿cuántos tienen cuenta Premium?

### Entrada

- Un entero `numVIP`, seguido de `numVIP` nombres de usuarios VIP (uno por línea).
- Un entero `numLog`, seguido de `numLog` nombres del log de conexiones (uno por línea).

Los nombres distinguen mayúsculas (`admin` y `Admin` son distintos).

### Salida

Tres líneas con el formato exacto del ejemplo.

### Ejemplo

**Entrada:**

```
* Escribe el número de usuarios VIP: 3
ProGamer
StreamerX
AdminBot
* Escribe el número de conexiones: 5
ProGamer
CasualPlayer
ProGamer
StreamerX
CasualPlayer
```

**Salida:**

```
Conexiones totales: 5
Jugadores únicos: 3
Jugadores únicos VIP: 2
```

---

### Entrega

Resuelve los dos retos en un único fichero llamado `ud4_retos_[tu_nombre].java`, con una clase por reto y un `main` en cada una.
