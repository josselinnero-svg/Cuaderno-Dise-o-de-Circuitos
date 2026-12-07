# 🔀 Semana 5 · Selección y codificación de datos

> **Diseño de Circuitos · Unidad 1: Lógica combinacional con diseño clásico**
> Decodificador · Codificador · MUX · DEMUX · BCD a 7 segmentos

---

## 🎯 Objetivo

Diseñar circuitos combinacionales con **bloques funcionales** (decodificador, codificador, MUX, DEMUX y BCD a 7 segmentos) y decidir **cuándo conviene usarlos frente a las compuertas**.

---

## 🧠 Cuatro bloques, dos parejas

| Situación cotidiana | Bloque | Qué hace |
|---|---|---|
| 🛗 Ascensor: marcas el piso 3 y se enciende solo el botón 3 | **Decodificador** | número → una línea |
| ⌨️ Teclado: presionas la tecla 5 y el sistema sabe cuál fue | **Codificador** | línea → número |
| 📺 Televisor: 4 canales, llega uno solo a la pantalla | **MUX** | varias entradas → una salida |
| 📬 Correo: una carta, varios buzones, llega a uno solo | **DEMUX** | una entrada → varias salidas |

> 💡 En cada pareja, **un bloque hace lo contrario del otro**.
> Convertir representaciones: decodificador ↔ codificador. Encaminar datos: MUX ↔ DEMUX.

---

## 🛗 Decodificador: número → una línea

Con $n$ entradas hay $2^n$ salidas, y **siempre hay una sola salida activa**.

| B | A | Número | Y0 | Y1 | Y2 | Y3 |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 2 | 0 | 0 | 1 | 0 |
| 1 | 1 | 3 | 0 | 0 | 0 | 1 |

🛗 **Analogía:** marcas el piso 2 (`10`) y se ilumina únicamente el botón 2.

### Cada salida es un minitérmino

| Salida | Vale 1 solo cuando… | Expresión | Minitérmino |
|:-:|---|:-:|:-:|
| Y0 | B = 0 y A = 0 | $\overline{B}\,\overline{A}$ | $m_0$ |
| Y1 | B = 0 y A = 1 | $\overline{B}A$ | $m_1$ |
| Y2 | B = 1 y A = 0 | $B\overline{A}$ | $m_2$ |
| Y3 | B = 1 y A = 1 | $BA$ | $m_3$ |

> 🔑 Toda función es una OR de minitérminos (semana 2). El decodificador ya los entrega hechos: solo falta unir con OR los que se necesitan.
> **Decodificador + OR = cualquier función lógica.**

---

## 🔌 El integrado 74LS138 (decodificador 3 a 8)

**Pines:** entradas `A`, `B`, `C`; habilitaciones `G1`, `G2A'`, `G2B'`; salidas `Y0'` … `Y7'`.

- Salidas **activas en bajo**: la elegida vale **0** y las demás valen **1**.
- El apóstrofo (`Y2'`) indica activo en bajo.

Ejemplo con `CBA = 010` (el 2):

| Y0' | Y1' | Y2' | Y3' | Y4' | Y5' | Y6' | Y7' |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 | 1 | **0** | 1 | 1 | 1 | 1 | 1 |

### 🔦 Las habilitaciones: el interruptor general

El chip trabaja solo si $G1 = 1$, $G2A' = 0$ y $G2B' = 0$. Internamente es una AND de 3 entradas:

$$E = G1 \cdot \overline{G2A} \cdot \overline{G2B}$$

| G1 | G2A' | G2B' | Estado | Salidas |
|:-:|:-:|:-:|---|---|
| 1 | 0 | 0 | ✅ Habilitado | Decodifica: una en 0 |
| 0 | x | x | ⛔ Deshabilitado | Todas en 1 |
| x | 1 | x | ⛔ Deshabilitado | Todas en 1 |
| x | x | 1 | ⛔ Deshabilitado | Todas en 1 |

*(x = no importa)*

> ⚠️ En TTL, una entrada flotante se lee como **1**. Un `G2A'` sin conectar **deshabilita el chip**.

---

## ⌨️ Codificador: línea → número

| Línea activa | B | A |
|:-:|:-:|:-:|
| I0 | 0 | 0 |
| I1 | 0 | 1 |
| I2 | 1 | 0 |
| I3 | 1 | 1 |

⌨️ **Analogía:** en un teclado de 4 teclas, presionas la tecla 2 y sale `10`.

❓ ¿Y si se presionan dos teclas a la vez? El codificador simple entrega un **código sin sentido**.

### 🥇 Codificador con prioridad · 74LS148

- **Regla:** si hay dos teclas presionadas, gana la de número **mayor**.
- La tecla presionada pone su entrada (`I0'` … `I7'`) en **0**.
- La salida (`A2'`, `A1'`, `A0'`) sale **invertida**: tecla 6 (`110`) → sale `001`.
- `GS' = 0` significa «hay una tecla presionada».

> 🧩 **Reto:** se presionan 3 y 6 a la vez. Gana el 6, así que en `A2'A1'A0'` sale `001`.

---

## 📺 Multiplexor (MUX) 4:1: varias entradas → una salida

| S1 | S0 | Sale por Y |
|:-:|:-:|:-:|
| 0 | 0 | I0 |
| 0 | 1 | I1 |
| 1 | 0 | I2 |
| 1 | 1 | I3 |

📺 **Analogía:** es el selector de canales. `S1S0` dice qué entrada pasa a la salida.

Ejemplo: `S1S0 = 10` con `I3I2I1I0 = 0110` da $Y = I_2 = 1$.

**Integrados:** `74LS153` (dos MUX 4:1) · `74LS151` (MUX 8:1).

---

## 📬 Demultiplexor (DEMUX) 1:4: una entrada → varias salidas

Con `S1S0 = 10` (salida 2):

| D | Y0 | Y1 | Y2 | Y3 |
|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | **1** | 0 |

- Solo `Y2` copia el dato `D`.
- `Y0`, `Y1` y `Y3` quedan **fijas en 0**.

📬 **Analogía:** el cartero con una carta; la dirección elige el buzón.

### 🔁 Decodificador con habilitación = DEMUX

Un decodificador con la entrada fija en 2 y un DEMUX con la selección en 2 producen **la misma tabla**. La habilitación `E` hace el papel del dato `D`.

| En el DEMUX | En el decodificador |
|---|---|
| Dato `D` | Habilitación `E` |
| Selección `S1S0` | Entradas `A`, `B`, `C` |

### 🔧 El 74LS138 como DEMUX en el montaje

| Señal en G1 | Estado del chip | Y2' (seleccionada) | Demás salidas |
|:-:|---|:-:|:-:|
| 1 | Habilitado | 0 | 1 |
| 0 | Deshabilitado | 1 | 1 |

- `Y2'` cambia al ritmo de `G1`; las demás nunca cambian.
- LED con **ánodo a 5 V** mediante 330 Ω y **cátodo a la salida**: enciende cuando la salida vale 0.
- Con una señal de **1 Hz** en `G1`, solo parpadea el LED seleccionado.

---

## 🔢 Decodificador BCD a 7 segmentos

Entra un número en BCD (4 bits, `DCBA`) y se encienden los segmentos que lo dibujan.

| N | DCBA | a | b | c | d | e | f | g |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | 0000 | 1 | 1 | 1 | 1 | 1 | 1 | 0 |
| 1 | 0001 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 2 | 0010 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| 3 | 0011 | 1 | 1 | 1 | 1 | 0 | 0 | 1 |
| 4 | 0100 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| 5 | 0101 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |

**Integrados:** `74LS47` · `74LS48` · `CD4511`.

### ⚖️ Ánodo común vs. cátodo común

| | Ánodo común | Cátodo común |
|---|---|---|
| Común conectado a | +5 V | GND |
| El segmento enciende con | **0** | **1** |
| Decodificador | `74LS47` | `74LS48` / `CD4511` |

Cálculo de la resistencia por segmento:

$$R = \frac{5\,\text{V} - 2\,\text{V}}{10\,\text{mA}} \approx 300\,\Omega \;\Rightarrow\; 330\,\Omega$$

> 🚫 **Una resistencia por segmento (7 en total)**, nunca una sola en el común.

---

## 🧩 Una función, cuatro formas

Función de ejemplo:

$$F(A,B,C) = \sum m(1,2,6,7)$$

«F vale 1 en las filas 1, 2, 6 y 7».

| Fila | A | B | C | F |
|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | **1** |
| 2 | 0 | 1 | 0 | **1** |
| 3 | 0 | 1 | 1 | 0 |
| 4 | 1 | 0 | 0 | 0 |
| 5 | 1 | 0 | 1 | 0 |
| 6 | 1 | 1 | 0 | **1** |
| 7 | 1 | 1 | 1 | **1** |

### 1️⃣ Compuertas (lo que ya sabemos)

Mapa de Karnaugh:

| A \ BC | 00 | 01 | 11 | 10 |
|:-:|:-:|:-:|:-:|:-:|
| **0** | 0 | 1 | 0 | 1 |
| **1** | 0 | 0 | 1 | 1 |

- Filas 6 y 7 → $AB$
- Filas 2 y 6 → $B\overline{C}$
- Fila 1 sola → $\overline{A}\,\overline{B}C$

$$F = AB + B\overline{C} + \overline{A}\,\overline{B}C$$

⚠️ Hay que simplificar primero, y luego usar ANDs, OR e inversores. Resultado: **varios integrados y mucho cableado**.

### 2️⃣ MUX 8:1 como «lector de tablas» 📖

`A`, `B`, `C` van a las selecciones y eligen la **fila**. En cada entrada se pone el valor de `F` de esa fila, es decir, se copia la columna `F` de la tabla.

| Fila (ABC) | F | Entrada del MUX |
|:-:|:-:|---|
| 0 | 0 | I0 = 0 (GND) |
| 1 | 1 | I1 = 1 (5 V) |
| 2 | 1 | I2 = 1 (5 V) |
| 3 | 0 | I3 = 0 (GND) |
| 4 | 0 | I4 = 0 (GND) |
| 5 | 0 | I5 = 0 (GND) |
| 6 | 1 | I6 = 1 (5 V) |
| 7 | 1 | I7 = 1 (5 V) |

Verificación: `ABC = 110` → fila 6 → pasa `I6 = 1` → $F = 1$ ✅. **No hay que simplificar nada.**

### 3️⃣ MUX 4:1 con variable residual

**Problema:** hay 3 variables pero solo 2 selecciones.
**Solución:** `A` y `B` seleccionan una **pareja de filas** y `C` entra por los datos.

| A | B | Filas | F con C=0 | F con C=1 | F se comporta… | Entrada |
|:-:|:-:|:-:|:-:|:-:|---|:-:|
| 0 | 0 | 0 y 1 | 0 | 1 | igual a C | $I_0 = C$ |
| 0 | 1 | 2 y 3 | 1 | 0 | al revés de C | $I_1 = \overline{C}$ |
| 1 | 0 | 4 y 5 | 0 | 0 | siempre 0 | $I_2 = 0$ |
| 1 | 1 | 6 y 7 | 1 | 1 | siempre 1 | $I_3 = 1$ |

Comprobación: `ABC = 011` → `AB = 01` elige $I_1 = \overline{C}$ → $C = 1$ → $F = 0$ ✅.

> Cada entrada solo puede ser **0, 1, C o C'**, así que basta un inversor.

### 4️⃣ 74LS138 + una NAND

El 138 entrega los 8 minitérminos y se necesitan $m_1, m_2, m_6, m_7$. Se toman las salidas `Y1'`, `Y2'`, `Y6'`, `Y7'`, que son **activas en bajo** (la activa vale 0). F vale 1 si **alguna** de las cuatro vale 0, y eso es una NAND:

$$F = \overline{Y_1' \cdot Y_2' \cdot Y_6' \cdot Y_7'}$$

| ABC | Salida en 0 | Entradas de la NAND | F |
|:-:|:-:|:-:|:-:|
| 011 (fila 3) | `Y3'` (no entra) | 1,1,1,1 → 0 | 0 ✅ |
| 110 (fila 6) | `Y6'` | …,0,… → 1 | 1 ✅ |

### ⚖️ ¿Cuál conviene?

| Forma | ¿Simplificar? | Integrados | Si la función cambia… |
|---|:-:|---|---|
| 1 · Compuertas | Sí | 3 o más | Rediseñar todo |
| 2 · MUX 8:1 | No | 1 | Cambiar cables de datos |
| 3 · MUX 4:1 | No | 1 + inversor | Cambiar cables de datos |
| 4 · 138 + NAND | No | 2 | Cambiar qué salidas entran a la NAND |

> 💬 Los bloques funcionales cambian «pensar el circuito» por **«conectar la tabla»**.

### 🧪 Reto de diseño: $G(A,B,C) = \sum m(0,3,5,6)$

Resuelto con el MUX 4:1 (`74LS153`):

| A | B | Filas | G con C=0 | G con C=1 | Entrada |
|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 y 1 | 1 | 0 | $I_0 = \overline{C}$ |
| 0 | 1 | 2 y 3 | 0 | 1 | $I_1 = C$ |
| 1 | 0 | 4 y 5 | 0 | 1 | $I_2 = C$ |
| 1 | 1 | 6 y 7 | 1 | 0 | $I_3 = \overline{C}$ |

En el mapa K no hay ningún grupo posible (las celdas con 1 están en forma de tablero de ajedrez). La función es la paridad par, $G = \overline{A \oplus B \oplus C}$, y para ella conviene el **MUX**.

---

## 📋 Resumen

| Situación | Bloque | Integrado |
|---|---|---|
| Ascensor: número → una línea | Decodificador | `74LS138` |
| Teclado: tecla → número | Codificador | `74LS148` |
| Televisor: elegir una entrada | MUX | `74LS153` / `74LS151` |
| Correo: un dato → un destino | DEMUX | `74LS138` (dato en `G1`) |
| Número → dígito visible | BCD a 7 seg | `74LS47` + ánodo común |
| Cualquier función sin simplificar | MUX o 138 + NAND | `74LS151` / `74LS153` / `74LS138` |

---
