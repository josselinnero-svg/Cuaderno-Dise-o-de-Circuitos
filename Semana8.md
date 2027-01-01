# ⚡ Semana 8: Flip-flops disparados por flanco (D, JK y T)

![Curso](https://img.shields.io/badge/Materia-L%C3%B3gica_Digital-0F172A?style=for-the-badge)
![Semana](https://img.shields.io/badge/Semana-08-1E3A8A?style=for-the-badge)
![Tema](https://img.shields.io/badge/Tema-Flip--Flops-475569?style=for-the-badge)

> En este apunte resumo lo que trabajamos en la **Semana 8** sobre flip-flops disparados por flanco, entradas asíncronas, tablas características y de excitación, conversión entre tipos y una prueba de escritorio con diagrama de tiempos.

---

## 1. Del *latch* al *flip-flop*: por qué me importa el flanco

Cuando empecé a armar circuitos secuenciales, entendí que guardar un bit no basta: necesito controlar **en qué instante exacto** cambia para que el sistema sea predecible.

* **Lo que me limita el *latch* (disparo por nivel):** lo pienso como un portero que deja anotar en una libreta *mientras* la luz verde está encendida. Si la entrada parpadea en ese tramo, se me cuelan cambios que no quería.
* **Lo que resuelve el *flip-flop* (disparo por flanco):** para mí es como tomar una **foto instantánea** justo cuando suena el obturador:
  * **Flanco de subida ($\uparrow$):** cuando pasa de $0 \rightarrow 1$.
  * **Flanco de bajada ($\downarrow$):** cuando pasa de $1 \rightarrow 0$.
  * Entre un disparo y otro, lo que pase en la entrada no me mueve el estado guardado.

> [!IMPORTANT]
> **Entradas asíncronas ($\overline{\text{PRE}}$ y $\overline{\text{CLR}}$):** las veo como el **botón de emergencia** porque no esperan al reloj (`CLK`).
> * **Preset (`PRE`):** me fuerza $Q = 1$ al instante.
> * **Clear / Reset (`CLR`):** me fuerza $Q = 0$ al instante.

---

## 2. Los tres tipos que uso: D, JK y T

En esta tabla anoto $Q$ como mi **estado actual** y $Q^+$ como el **estado siguiente** después del flanco activo:

| Tipo | Cómo lo recuerdo | Ecuación característica | Tabla de excitación ($Q \to Q^+$) |
| :---: | :--- | :---: | :--- |
| **D** *(Dato)* | Copia lo que tenga en `D` cuando llega el flanco. | $Q^+ = D$ | `0 → 0`: $D=0$<br>`0 → 1`: $D=1$<br>`1 → 0`: $D=0$<br>`1 → 1`: $D=1$ |
| **T** *(Toggle)* | Si $T=1$, invierte; si $T=0$, conserva. | $Q^+ = T \oplus Q$ | `0 → 0`: $T=0$<br>`0 → 1`: $T=1$<br>`1 → 0`: $T=1$<br>`1 → 1`: $T=0$ |
| **JK** *(Universal)* | `00`: conserva · `01`: limpia (`0`) · `10`: activa (`1`) · `11`: invierte. | $Q^+ = J\overline{Q} + \overline{K}Q$ | `0 → 0`: $J=0, K=X$<br>`0 → 1`: $J=1, K=X$<br>`1 → 0`: $J=X, K=1$<br>`1 → 1`: $J=X, K=0$ |

> [!TIP]
> **Cómo convierto un tipo en otro:** si no tengo el flip-flop exacto, le pongo lógica combinacional delante. Por ejemplo, para usar un **JK como D**, conecto:
> $$J = D, \qquad K = \overline{D}$$
> Así solo me quedan los casos `01` y `10` (copiando $D$) y evito el `11` de alternancia.

---

## 3. Mi ejercicio resuelto: *El semáforo de bolsillo de un robot* 🤖

### Planteamiento
Parto con el LED del robot apagado ($Q = 0$) y le mando **4 pulsos de reloj** a un flip-flop **T** disparado por **flanco de subida ($\uparrow$)**, con estas entradas:

* **Ciclo 1:** $T = 1$
* **Ciclo 2:** $T = 1$
* **Ciclo 3:** $T = 0$
* **Ciclo 4:** $T = 1$

Justo antes del flanco de subida del Ciclo 3 activo un pulso asíncrono de *Clear* (`CLR = 1`, activo en alto para este caso). Quiero ver cómo evoluciona $Q$ y su diagrama de tiempos.

### Prueba de escritorio

| Instante | Qué pasa | Qué hago con la regla | $Q$ resultante |
| :--- | :--- | :--- | :---: |
| Inicio | Arranque | Tomo el estado inicial | `0` |
| Flanco $\uparrow$ 1 | $T = 1$ | Invierto (`0 → 1`) | `1` |
| Flanco $\uparrow$ 2 | $T = 1$ | Invierto (`1 → 0`) | `0` |
| Entre ciclo 2 y 3 | `CLR = 1` *(asíncrono)* | Fuerzo a `0` | `0` |
| Flanco $\uparrow$ 3 | $T = 0$ | Mantengo el valor | `0` |
| Flanco $\uparrow$ 4 | $T = 1$ | Invierto (`0 → 1`) | `1` |

### Diagrama de tiempos

```text
CLK:   _|-|_|-|_|-|_|-|_|-|_|-|_
       1   2   3   4   5   6   7   8   (flancos ↑ en 1, 3, 5, 7)
T:     ---[ 1 ]---[ 1 ]---[ 0 ]---[ 1 ]---
CLR:   _______/--\_______________________
Q:     ___/-----\___________/------------
       0    1     0         0     1
