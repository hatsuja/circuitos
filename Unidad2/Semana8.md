# Semana 8  Flip-Flops y Disparo por Flanco

---

## 1. Del Latch al Flip-Flop

El problema de los **latches** es que son sensibles al *nivel*: mientras su señal de habilitación está en `1`, dejan pasar cualquier cambio de la entrada hacia la salida. Si conecto varios seguidos, los datos se mezclan y el circuito se vuelve impredecible.

Los **flip-flops** solucionan esto porque son sensibles al **flanco** (el instante exacto en que cambia el reloj):
* **Flanco de subida ($\uparrow$):** Cuando el reloj pasa de $0 \rightarrow 1$.
* **Flanco de bajada ($\downarrow$):** Cuando el reloj pasa de $1 \rightarrow 0$.

| Característica | Latch D | Flip-Flop D |
| :--- | :--- | :--- |
| **¿Cuándo cambia la salida `Q`?** | Todo el tiempo que `EN = 1` | Solo en el instante del flanco del reloj |
| **Símbolo en el reloj** | Sin triángulo | **Con triángulo** (si tiene círculo, es de bajada) |
| **Uso en circuitos grandes** | Peligroso (los datos se propagan de más) | Seguro (todos cambian sincronizados una vez por ciclo) |

---

## 2. Los 3 tipos de Flip-Flops

Cada flip-flop decide cuál será su salida siguiente, $Q(t+1)$, justo en el flanco activo del reloj:

* **Flip-Flop D (Dato):** Copia exactamente lo que haya en `D` hacia la salida. ($Q(t+1) = D$)
  * Si $D = 0 \rightarrow Q = 0$ (Borra / *Reset*).
  * Si $D = 1 \rightarrow Q = 1$ (Pone en 1 / *Set*).
* **Flip-Flop JK (Universal):** Es la versión mejorada del *latch* SR porque **no tiene estados prohibidos**. ($Q(t+1) = J \cdot Q' + K' \cdot Q$)
  * $J=0, K=0 \rightarrow$ Mantiene el valor actual ($Q$).
  * $J=0, K=1 \rightarrow$ Borra a `0` (*Reset*).
  * $J=1, K=0 \rightarrow$ Pone en `1` (*Set*).
  * $J=1, K=1 \rightarrow$ **Invierte** el valor actual ($Q'$ / *Toggle*).
* **Flip-Flop T (Conmutador / *Toggle*):** Sirve para alternar estados. ($Q(t+1) = T \oplus Q$)
  * Si $T = 0 \rightarrow$ Mantiene el estado ($Q$).
  * Si $T = 1 \rightarrow$ Cambia al valor contrario ($Q'$).

---

## 3. Diseño inverso

Mientras la tabla normal me dice *qué va a salir*, la tabla de Diseño inverso me dice *qué debo poner en las entradas* para pasar de un estado actual $Q(t)$ al estado que quiero $Q(t+1)$. La `X` significa "no importa si es 0 o 1", lo cual ayuda mucho a simplificar circuitos.

| Estado actual $Q(t)$ | Estado deseado $Q(t+1)$ | Entrada $D$ | Entradas $J, K$ | Entrada $T$ |
| :---: | :---: | :---: | :---: | :---: |
| 0 | 0 | 0 | $0, \text{X}$ | 0 |
| 0 | 1 | 1 | $1, \text{X}$ | 1 |
| 1 | 0 | 0 | $\text{X}, 1$ | 1 |
| 1 | 1 | 1 | $\text{X}, 0$ | 0 |



---

## 4. Entradas asíncronas (`PRE'` y `CLR'`)

Son controles de emergencia que **ignoran al reloj** y actúan de inmediato. Se activan con un **`0` lógico** (por eso llevan círculo en el símbolo):

* **`PRE' = 0` y `CLR' = 1`:** Fuerza la salida a $Q = 1$ al instante (*Preset*).
* **`PRE' = 1` y `CLR' = 0`:** Borra la salida a $Q = 0$ al instante (*Clear*).
* **`PRE' = 1` y `CLR' = 1`:** Modo normal (el flip-flop obedece al reloj).
* **`PRE' = 0` y `CLR' = 0`:** **Prohibido** (genera conflicto en las salidas).

---

## 5. Circuitos integrados de la práctica (Hojas de datos)

En la Práctica APE N.º 07 comparamos dos chips comerciales muy usados (ambos trabajan a $5\text{ V}$):

| Dato técnico | **SN74LS74A** | **SN74LS112A** |
| :--- | :--- | :--- |
| **Contenido** | 2 flip-flops tipo **D** | 2 flip-flops tipo **JK** |
| **Disparo de reloj** | Flanco de **subida** ($\uparrow$) | Flanco de **bajada** ($\downarrow$) |
| **Entradas asíncronas** | `PRE'` y `CLR'` (activas en `0`) | `PRE'` y `CLR'` (activas en `0`) |
| **Cantidad de pines** | 14 pines (`VCC`: 14, `GND`: 7) | 16 pines (`VCC`: 16, `GND`: 8) |
| **Tiempos clave** | $t_{su} = 20\text{ ns}$, $t_h = 5\text{ ns}$ | $t_{su} = 20\text{ ns}$, $t_h = 0\text{ ns}$ |
| **Frecuencia máx. típica** | $33\text{ MHz}$ | $45\text{ MHz}$ |


---

## 6. Conversión entre tipos de flip-flops

Para implementar un flip-flop objetivo a partir de un flip-flop disponible se aplica el método sistemático basado en:

1. Plantear la tabla característica del flip-flop deseado.
2. Identificar la transición $Q(t) \rightarrow Q(t+1)$ en cada fila.
3. Consultar la tabla de excitación del flip-flop disponible para obtener sus entradas requeridas.
4. Simplificar las expresiones de entrada mediante mapas de Karnaugh o álgebra booleana.

| Flip-flop disponible | Flip-flop deseado | Ecuación de conversión | Principio lógico |
| :---: | :---: | :--- | :--- |
| **JK** | **T** | $J = K = T$ | Al unir ambas entradas, $T=0$ mantiene y $T=1$ conmuta |
| **JK** | **D** | $J = D, \; K = D'$ | Se envían niveles complementarios para forzar *set* o *reset* |
| **D** | **T** | $D = T \oplus Q$ | Una compuerta XOR invierte $Q$ solo cuando $T=1$ |
| **D** | **JK** | $D = J \cdot Q' + K' \cdot Q$ | La lógica combinacional previa implementa la ecuación del JK |
---


[**Volver al Inicio**](https://github.com/hatsuja/circuitos/tree/main)
