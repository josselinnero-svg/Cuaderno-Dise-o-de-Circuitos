# 🔁 Semana 9: Circuitos secuenciales síncronos y máquinas de estados (Moore y Mealy)

![Curso](https://img.shields.io/badge/Materia-L%C3%B3gica_Digital-0F172A?style=for-the-badge)
![Semana](https://img.shields.io/badge/Semana-09-1E3A8A?style=for-the-badge)
![Tema](https://img.shields.io/badge/Tema-FSM_Moore_y_Mealy-475569?style=for-the-badge)

> En este apunte resumo lo que trabajamos en la **Semana 9** sobre cómo representar el estado de un sistema con flip-flops, las diferencias entre los modelos de **Moore** y **Mealy**, el flujo completo de diseño síncrono y un ejercicio resuelto con su tabla y ecuaciones.

---

## 1. Del flip-flop al estado del sistema

Ya sé que un flip-flop guarda 1 bit y que su tabla de excitación me dice qué entrada necesito para pasar de $Q$ a $Q^+$. Cuando junto varios flip-flops, armo la **memoria resumida** de lo que ya pasó en el circuito (el **estado**).

* **Moore (el escaparate tranquilo):** lo pienso como una pantalla que solo cambia según el estado actual. Su salida depende **únicamente del estado**, así que es más estable frente a ruidos en la entrada, aunque a veces me pide más estados.
* **Mealy (el reflejo rápido):** lo pienso como una respuesta inmediata al combinar lo que ya venía guardando con lo que llega ahora. Su salida depende del **estado actual y de la entrada actual**; reacciona antes, pero si la entrada tiene ruido o rebotes, se pueden colar a la salida.

| Aspecto | Modelo de Moore | Modelo de Mealy |
| :--- | :--- | :--- |
| **De qué depende la salida** | Solo del estado actual: $Z = f(Q)$ | Estado actual y entrada: $Z = f(Q, X)$ |
| **Dónde anoto la salida** | Dentro del estado (en el diagrama) | En las transiciones (`entrada / salida`) |
| **Respuesta al cambio de entrada** | En el siguiente ciclo (tras el reloj) | En el mismo ciclo (si cambia $X$) |
| **Sensibilidad a ruido** | Menor | Mayor |

---

## 2. Mi procedimiento de diseño secuencial síncrono

Cuando me toca diseñar un circuito desde cero, sigo este orden para no perderme:

1. **Diagrama de estados:** dibujo las burbujas (estados) y flechas de transición.
2. **Tabla de estados:** paso el grafo a filas con estado actual, entrada, estado siguiente y salida.
3. **Asignación de estados:** codifico cada estado en binario (por ejemplo, $S_0 = 0$, $S_1 = 1$).
4. **Tabla de excitación:** uso la tabla del flip-flop elegido para hallar lo que debe recibir cada entrada ($D$, $T$, $J$, $K$).
5. **Mapas de Karnaugh:** simplifico las ecuaciones de excitación y de salida.
6. **Esquema del circuito:** conecto las compuertas a las entradas de los flip-flops y comparto el mismo reloj (`CLK`).

> [!TIP]
> **Atajo con flip-flop D:** como su ecuación característica es $Q^+ = D$, la columna de excitación $D$ es idéntica a la del estado siguiente $Q^+$. Eso me ahorra un paso al armar la tabla.

---

## 3. Mi ejercicio resuelto: *Detector de racha `11` en un chat* 💬

### Planteamiento
Quiero diseñar un circuito **Mealy** con 1 flip-flop **D** ($Q$), entrada $x$ (cada bit que llega) y salida $z = 1$ cuando se completa la secuencia `11`, permitiendo solapamientos (por ejemplo, si llega `111`, quiero que marque `1` dos veces).

### Definición de estados
* **$S_0$ (`0`):** no vengo de un `1`.
* **$S_1$ (`1`):** vengo de ver un `1`.

### Tabla de estados y excitación (con flip-flop D)

| Estado actual ($Q$) | Entrada ($x$) | Siguiente estado ($Q^+$) | Entrada $D$ | Salida Mealy ($z$) |
| :---: | :---: | :---: | :---: | :---: |
| `0` ($S_0$) | `0` | `0` | `0` | `0` |
| `0` ($S_0$) | `1` | `1` | `1` | `0` |
| `1` ($S_1$) | `0` | `0` | `0` | `0` |
| `1` ($S_1$) | `1` | `1` | `1` | `1` |

### Ecuaciones y armado
* **Entrada del flip-flop:** $D = x$
* **Salida del detector:** $z = Q \cdot x$
* **Cómo lo conecto:** mando $x$ directo a $D$ y pongo una compuerta `AND` entre $Q$ y $x$ para obtener $z$.

```text
x ----+---------------------> [ D  FF  Q ] ----+
      |                         ^  |           |
      |                        CLK |           |
      +-------------\            |   +---[ & ]---+---> z
                     )-----------+
      Q ------------/
