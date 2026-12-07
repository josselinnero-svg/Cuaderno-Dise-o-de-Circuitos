# 🧠 Semana 7 · Latches y señal de reloj: el circuito que recuerda

> **Diseño de Circuitos · Unidad 2: Análisis de la lógica secuencial**
> Carrera de Computación · UNL · Docente: Luis Sinche Cueva

---

## 🎯 Objetivo

Explicar cómo un circuito con **realimentación** almacena un bit, construir el **latch SR** y el **latch D** con compuertas universales y trazar su **diagrama de tiempos**, incluida la señal de reloj generada con un **555**.

> **Resultado de aprendizaje R2:** diseña e implementa circuitos lógicos secuenciales utilizando técnicas de diseño clásico.

---

## 💡 Un reto para empezar

Un pulsador debe **encender una lámpara con el primer toque y apagarla con el segundo**. ¿Qué compuerta lógica lo hace?

- Con el pulsador suelto, ¿qué valor tiene la entrada en cada caso?
- Si la entrada es la misma, ¿cómo puede la salida ser distinta?

> 🔑 Ninguna compuerta sola lo logra: hace falta **memoria**. Como la salida depende de lo que ocurrió antes, el circuito es **secuencial**.

---

## ⚖️ Combinacional frente a secuencial

| | Combinacional | Secuencial |
|---|---|---|
| La salida depende de… | solo la entrada presente | la entrada **y** el estado guardado |
| Expresión | $Y = f(X)$ | $Y = f(X, \text{estado})$ |
| Cómo guarda estado | no guarda | con **realimentación** (la salida vuelve a entrar) |

🧮 **Analogía:** una calculadora de bolsillo (combinacional) frente a una libreta de notas (secuencial). La calculadora solo responde a lo que tecleas ahora; la libreta recuerda lo anotado antes.

---

## 🔁 El lazo: dos inversores que se sostienen

Dos inversores en lazo se sostienen mutuamente y dan **dos estados estables**: un **biestable**.

| Estado 1 | Estado 2 |
|:-:|:-:|
| Q = 1, Q' = 0 | Q = 0, Q' = 1 |

- Cada inversor **sostiene al otro**.
- Un biestable guarda **1 bit**.

🪑 **Analogía:** dos personas empujándose de espaldas. Cada una sostiene a la otra y ninguna cae mientras ambas empujen.

### 🔢 Par memoriza, impar oscila

| Número de inversores | Qué pasa | Resultado |
|:-:|---|---|
| **Par** | El valor vuelve igual: estable | 🧠 Memoria |
| **Impar** | Vuelve invertido: nunca se estabiliza | 🔔 Oscilador |

> Con 3 inversores: supones un 1 y vuelve un 0, lo que contradice el 1 supuesto. El cambio da otra vuelta y regresa invertido, así que nunca se estabiliza.

🕰️ **Analogía:** el lazo impar es un **metrónomo** que nunca descansa; el par es un **candado** que se queda en la posición donde lo dejaste.

---

## 🎚️ NOR y NAND: inversores con interruptor

| Compuerta | Reposo | Cuando se activa |
|:-:|---|---|
| **NOR** | Entrada en **0**: invierte a `A` | Entrada en **1**: fuerza la salida a **0** |
| **NAND** | Entrada en **1**: invierte a `A` | Entrada en **0**: fuerza la salida a **1** |

> 💡 Cada compuerta es un inversor con un **interruptor de control**. Ese interruptor permite poner o quitar el valor guardado.

---

## 🔒 Latch SR con compuertas NOR

Dos NOR realimentadas. Entradas **activas en 1**.

| S | R | Q⁺ | Q'⁺ | Acción |
|:-:|:-:|:-:|:-:|---|
| 0 | 0 | Q | Q' | 🧠 Memoria |
| 1 | 0 | 1 | 0 | ⬆️ Set |
| 0 | 1 | 0 | 1 | ⬇️ Reset |
| 1 | 1 | 0 | 0 | ⛔ **Prohibido** |

Ecuación característica (con $S \cdot R = 0$):

$$Q^{+} = S + \overline{R}\cdot Q$$

💡 **Analogía:** un **interruptor de pared con dos botones**: uno enciende (Set), otro apaga (Reset) y, si no tocas ninguno, la luz se queda como estaba.

### ❓ ¿Por qué S = R = 1 es prohibido?

- $Q = Q' = 0$: **dejan de ser complementarias**.
- $Q'$ ya no sale de un inversor: sale de otra compuerta con su propia entrada.
- Al soltar S y R a la vez hay una **carrera** y el resultado es al azar.

> 📏 **Regla de diseño:** $S \cdot R = 0$.

---

## 🔒 Latch S'R' con compuertas NAND

Dos NAND realimentadas. Entradas **activas en bajo**: el reposo es $S' = R' = 1$.

| S' | R' | Q⁺ | Q'⁺ | Acción |
|:-:|:-:|:-:|:-:|---|
| 1 | 1 | Q | Q' | 🧠 Memoria |
| 0 | 1 | 1 | 0 | ⬆️ Set |
| 1 | 0 | 0 | 1 | ⬇️ Reset |
| 0 | 0 | 1 | 1 | ⛔ **Prohibido** |

### 📊 Comparación NOR vs. NAND

| | Latch SR (NOR) | Latch S'R' (NAND) |
|---|:-:|:-:|
| Entradas activas en | **1** | **0** |
| Reposo (memoria) | S = R = 0 | S' = R' = 1 |
| Estado prohibido | S = R = 1 → Q = Q' = 0 | S' = R' = 0 → Q = Q' = 1 |

---

## 📈 Ejemplo: diagrama de tiempos del latch SR

| Intervalo | Entradas | Acción | Q |
|:-:|---|---|:-:|
| 1 | S = R = 0 | Inicio | ❓ desconocido |
| 2 | S = 1, R = 0 | ⬆️ Set | 1 |
| 3 | S = R = 0 | 🧠 Memoria | 1 |
| 4 | S = 0, R = 1 | ⬇️ Reset | 0 |
| 5 | S = R = 0 | 🧠 Memoria | 0 |
| 6 | S = R = 1 | ⛔ Prohibido | Q = Q' = 0 |
| 7 | S = R = 0 | Indefinido | ❓ |

> Al salir del estado prohibido soltando S y R a la vez, el estado final es **indefinido**.

### 🧪 Reto: diagrama de tiempos del latch S'R'

Completa Q y Q', escribe la acción de cada intervalo y marca el estado prohibido.

| Intervalo | S' | R' | Acción | Q | Q' |
|:-:|:-:|:-:|---|:-:|:-:|
| 1 | 1 | 1 | Inicio | ❓ | ❓ |
| 2 | 0 | 1 | ⬆️ Set | 1 | 0 |
| 3 | 1 | 1 | 🧠 Memoria | 1 | 0 |
| 4 | 1 | 0 | ⬇️ Reset | 0 | 1 |
| 5 | 1 | 1 | 🧠 Memoria | 0 | 1 |
| 6 | 0 | 1 | ⬆️ Set | 1 | 0 |
| 7 | 0 | 0 | ⛔ **Prohibido** | 1 | 1 |
| 8 | 1 | 0 | ⬇️ Reset | 0 | 1 |

> 🔍 **Clave:**
> - Intervalo 7: $Q = Q' = 1$ (prohibido).
> - Intervalo 8: $R'$ sigue en 0, así que es un reset definido: $Q = 0$.
> - Si se sueltan las dos a la vez, el resultado es indefinido.

---

## 🚪 Latch D: elimina el estado prohibido

Se agregan **dos NAND de control** delante de un latch S'R'. Las 4 compuertas NAND caben en **un solo `74LS00`**.

| EN | D | Q⁺ | Acción |
|:-:|:-:|:-:|---|
| 0 | x | Q | 🔒 Retiene |
| 1 | 0 | 0 | 📋 Copia D |
| 1 | 1 | 1 | 📋 Copia D |

- `EN = 1`: **transparente** (la salida sigue a D).
- `EN = 0`: **retiene**.
- **Sin estado prohibido**.

📷 **Analogía:** una **cámara con obturador**. Con el obturador abierto (`EN = 1`) ves en vivo lo que pasa; al cerrarlo (`EN = 0`) la foto queda guardada.

---

## ⏱️ La señal de reloj

El reloj es una onda cuadrada con período $T$, tiempo en alto $t_H$ y tiempo en bajo $t_L$, con **flancos de subida y de bajada**.

**Frecuencia:**

$$f = \frac{1}{T}$$

**Ciclo de trabajo:**

$$D = \frac{t_H}{T} \times 100\,\%$$

🥁 **Analogía:** el reloj es el **metrónomo** del circuito. Marca el ritmo con el que todos los elementos de memoria sabrán cuándo actuar.

---

## ⏳ Tiempos que limitan a un latch

| Parámetro | Significado |
|:-:|---|
| $t_{pd}$ | Retardo de propagación, de entrada a salida |
| $t_{su}$ | Tiempo de preparación: D debe estar **estable antes** de que EN baje |
| $t_h$ | Tiempo de mantenimiento: D debe estar **estable después** de que EN baje |
| Metaestabilidad | Si se violan $t_{su}$ o $t_h$, la salida puede quedar indecisa |

> 📸 Siguiendo la analogía de la cámara, $t_{su}$ y $t_h$ equivalen a **no moverse justo antes ni justo después del disparo**.

---

## 🔔 Generar el reloj: NE555 astable

Montaje con R1, R2 y C. Salida de reloj en el pin 3; se recomienda un capacitor de 10 nF en el pin 5.

$$t_H = 0{,}693\,(R_1 + R_2)\,C$$

$$t_L = 0{,}693\,R_2\,C$$

$$f = \frac{1{,}44}{(R_1 + 2R_2)\,C}$$

### 🧮 Ejemplo: R1 = 10 kΩ, R2 = 68 kΩ, C = 10 µF

| Resultado | Valor |
|---|:-:|
| Frecuencia | $f \approx 0{,}99$ Hz |
| Ciclo de trabajo | $D \approx 53\,\%$ |

> 💡 Un LED conectado a la salida **parpadea una vez por segundo**.

---

## 📋 Resumen

| Tema | Idea central |
|---|---|
| 🔁 Realimentación | Un lazo **par** guarda un bit; uno **impar** oscila |
| 🔒 Latch SR | NOR: activo en 1. NAND: activo en 0. Evitar S y R activos a la vez |
| 🚪 Latch D | Transparente con EN = 1, retiene con EN = 0. Un solo `74LS00` |
| ⏱️ Reloj | $T$, $f$, ciclo de trabajo, $t_{pd}$, $t_{su}$, $t_h$. NE555 astable |

---
