# Semana 9: Análisis y Diseño de Circuitos Secuenciales Sincrónicos

En esta semana se integran varios flip-flops para que operen de manera coordinada al ritmo de una misma señal de reloj. Esto permite construir circuitos con "memoria de proceso" que siguen pasos ordenados y toman decisiones según los eventos previos, conocidos como **Máquinas de Estados Finitos (FSM)**.

---

## 1. De un Flip-Flop al Estado de un Sistema

Un **circuito secuencial sincrónico** almacena su información en flip-flops y la actualiza únicamente cuando llega el flanco activo de una señal de reloj común (`CLK`). Sus componentes principales son: entradas externas ($X$), lógica combinacional, memoria (flip-flops), reloj (`CLK`), salidas ($Z$) y una señal de reinicio (`RESET`/`CLEAR`) para iniciar en un estado conocido.

* **Estado presente ($Q$):** Información que los flip-flops mantienen almacenada en el instante actual.
* **Estado siguiente ($Q^+$):** Valor que se almacenará justo después del próximo flanco de reloj. Se expresa como: $Q^+ = f(Q, X)$.

```mermaid
flowchart LR
    X["Entradas (X)"] --> L["Lógica Combinacional"]
    L --> M["Flip-Flops (Memoria)"]
    M -->|Estado presente Q| L
    CLK["Reloj (CLK)"] --> M
    L --> Z["Salidas (Z)"]
```

### ¿Cuántos flip-flops se necesitan?
Cada flip-flop almacena 1 bit. Con $n$ flip-flops es posible representar hasta $2^n$ estados distintos. Para calcular la cantidad mínima necesaria para $N$ estados, se aplica la fórmula:

$$n = \lceil \log_2(N) \rceil$$

*(Redondeando siempre hacia el entero superior).*

| Estados necesarios ($N$) | Flip-flops mínimos ($n$) | Ejemplo de códigos |
| :---: | :---: | :--- |
| **2** | 1 | `0`, `1` |
| **3 o 4** | 2 | `00`, `01`, `10`, `11` |
| **5 a 8** | 3 | `000` ... `111` |
| **9 a 16** | 4 | `0000` ... `1111` |

#### Ejemplo: El semáforo de una esquina
Un semáforo tiene 3 colores (Rojo, Verde, Amarillo). Con 1 flip-flop solo se obtendrían 2 estados (insuficiente), por lo que se requieren **2 flip-flops** (permiten hasta 4 combinaciones y se utilizan 3: `00` = Rojo, `01` = Verde, `10` = Amarillo).

---

## 2. Máquinas de Estados Finitos (FSM): Moore vs. Mealy

Una **FSM** (*Finite State Machine*) es un modelo que representa el comportamiento de un circuito mediante un número limitado de estados, transiciones, entradas y salidas. Existen dos modelos según de qué depende la salida ($Z$):

| Característica | Modelo de **Moore** | Modelo de **Mealy** |
| :--- | :--- | :--- |
| **Ecuación de salida** | $Z = g(Q)$ | $Z = g(Q, X)$ |
| **Dependencia de la salida** | **Solo** del estado actual | Del estado actual **y** de la entrada |
| **En el diagrama de estados** | Se escribe **dentro** del círculo (`Estado / Z`) | Se escribe **sobre la flecha** (`X / Z`) |
| **Momento de cambio de la salida** | Al cambiar de estado (con el reloj) | Apenas cambia la entrada (o el estado) |
| **Cantidad de estados** | Suele requerir más estados | Suele requerir menos estados |
| **Estabilidad** | Más estable (sin cambios bruscos por ruido en $X$) | Más rápida, pero susceptible a transitorios |

### Ejemplo: Una máquina expendedora de café
* **Estilo Moore:** La pantalla indica *"Entregando café"* únicamente cuando la máquina ya alcanzó el estado **Pagado**. No importa qué botón se presione en ese instante, la salida depende solo de ese estado.
* **Estilo Mealy:** Justo cuando la máquina está en el estado *"Falta 25¢"* y **se introduce la moneda** (entrada $X$), se activa la salida *"Soltar café"* ($Z$) en esa misma transición. La respuesta depende del estado y de la entrada actual.

---

## 3. Análisis de Circuitos Secuenciales

**Analizar** es el proceso inverso al diseño: se parte de un circuito ya armado para determinar qué hace. El procedimiento consta de los siguientes pasos:

1. Identificar entradas, salidas y el tipo de flip-flops utilizados.
2. Escribir las ecuaciones de entrada de cada flip-flop (por ejemplo, `D = ...`).
3. Reemplazarlas en la ecuación característica del flip-flop para hallar $Q^+$.
4. Construir la tabla de estados y dibujar el diagrama de estados.

### Ejemplo rápido de análisis
Dado un flip-flop **D** cuya entrada está definida por $D = Q \oplus X$. Como en el flip-flop D se cumple $Q^+ = D$, entonces $Q^+ = Q \oplus X$:

| Estado actual $Q$ | Entrada $X$ | Estado siguiente $Q^+$ | Comportamiento |
| :---: | :---: | :---: | :--- |
| 0 | 0 | 0 | Mantiene |
| 0 | 1 | 1 | Cambia |
| 1 | 0 | 1 | Mantiene |
| 1 | 1 | 0 | Cambia |

**Conclusión:** Cuando $X=0$ conserva el dato y cuando $X=1$ lo invierte. Este circuito se comporta de manera equivalente a un **flip-flop T**.

---

## 4. Procedimiento de Diseño Secuencial Sincrónico

**Diseñar** consiste en partir de una especificación en lenguaje natural y convertirla en un circuito digital. La ruta sistemática es la siguiente:

```mermaid
flowchart TD
    A["1. Entender el problema (entradas y salidas)"] --> B["2. Definir estados y diagrama de estados"]
    B --> C["3. Tabla de estados"]
    C --> D["4. Asignación binaria de estados"]
    D --> E["5. Elegir flip-flop y llenar tabla de excitación"]
    E --> F["6. Simplificar con mapas de Karnaugh"]
    F --> G["7. Dibujar el circuito y verificar con pruebas"]
```

---

## 5. Ejemplo Completo: Detector de Secuencia `101` (con solapamiento)

**Problema:** Diseñar un circuito que vigile una entrada en serie **`X`** (un bit por pulso de reloj) y active **`Z = 1`** cada vez que detecte **`101`**. Con **solapamiento**, el último `1` de una detección puede servir como el primer `1` de la siguiente:
* Entrada: `1 0 1 0 1`
* Salida:  `0 0 1 0 1` *(dos detecciones)*

### Versión A: Modelo de Mealy (con flip-flops D)

#### 1. Estados necesarios
* **`S0`:** No hay progreso en la secuencia (estado inicial).
* **`S1`:** Se ha recibido un `1`.
* **`S2`:** Se ha recibido `10`.

#### 2. Diagrama de estados (formato `X/Z`)

```mermaid
stateDiagram-v2
    [*] --> S0
    S0 --> S0: 0/0
    S0 --> S1: 1/0
    S1 --> S2: 0/0
    S1 --> S1: 1/0
    S2 --> S0: 0/0
    S2 --> S1: 1/1
```

*(Desde `S2`, al recibir un `1` se completa `101`, por lo que `Z = 1` y se pasa a `S1` dado que ese `1` puede iniciar una nueva secuencia).*

#### 3. Tabla de transición y asignación binaria
Al ser 3 estados, se requieren $n = \lceil \log_2(3) \rceil = 2$ flip-flops (`Q1`, `Q0`): **`S0` = `00`**, **`S1` = `01`**, **`S2` = `10`**, y **`11`** queda **sin utilizar**.

En flip-flops **D**, la excitación es directa: **$D_1 = Q_1^+$** y **$D_0 = Q_0^+$**.

| Estado actual | $Q_1 Q_0$ | Entrada $X$ | Estado siguiente | $D_1 = Q_1^+$ | $D_0 = Q_0^+$ | Salida $Z$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| S0 | `00` | 0 | S0 | 0 | 0 | 0 |
| S0 | `00` | 1 | S1 | 0 | 1 | 0 |
| S1 | `01` | 0 | S2 | 1 | 0 | 0 |
| S1 | `01` | 1 | S1 | 0 | 1 | 0 |
| S2 | `10` | 0 | S0 | 0 | 0 | 0 |
| S2 | `10` | 1 | S1 | 0 | 1 | **1** |
| *Sin usar* | `11` | 0 | *Depende del diseño* | `0` o `X` | `0` o `X` | `0` o `X` |
| *Sin usar* | `11` | 1 | *Depende del diseño* | `0` o `X` | `0` o `X` | `0` o `X` |

> **Manejo del estado no utilizado `11`:** Existen dos alternativas:
> 1. **Usarlo como `X` (*no importa*):** Simplifica al máximo las ecuaciones, pero si por un fallo el circuito cae en `11` y llega `X=1`, generaría una falsa detección (`Z=1`).
> 2. **Forzarlo a volver a `S0` (`00`) con `Z=0`:** Resulta más seguro porque evita falsas detecciones y el circuito se recupera automáticamente en un pulso de reloj.

#### 4. Mapas de Karnaugh y Ecuaciones (usando `X` / condiciones indiferentes)

| $D_1$ \ $Q_0 X$ | `00` | `01` | `11` | `10` |
| :---: | :---: | :---: | :---: | :---: |
| **$Q_1 = 0$** | 0 | 0 | 0 | **1** |
| **$Q_1 = 1$** | 0 | 0 | `X` | `X` |

| $D_0$ \ $Q_0 X$ | `00` | `01` | `11` | `10` |
| :---: | :---: | :---: | :---: | :---: |
| **$Q_1 = 0$** | 0 | **1** | **1** | 0 |
| **$Q_1 = 1$** | 0 | **1** | `X` | `X` |

| $Z$ \ $Q_0 X$ | `00` | `01` | `11` | `10` |
| :---: | :---: | :---: | :---: | :---: |
| **$Q_1 = 0$** | 0 | 0 | 0 | 0 |
| **$Q_1 = 1$** | 0 | 0 | `X` | `X` |

* **Ecuaciones mínimas (aprovechando `X`):**
  * $D_1 = Q_0 \cdot \overline{X}$
  * $D_0 = X$
  * $Z = Q_1 \cdot X$
* **Ecuaciones seguras (forzando `11` a ir a `00` con `Z = 0`):**
  * $D_1 = \overline{Q_1} \cdot Q_0 \cdot \overline{X}$
  * $D_0 = X \cdot \overline{Q_1 \cdot Q_0}$
  * $Z = Q_1 \cdot \overline{Q_0} \cdot X$

#### 5. Esquema lógico (versión mínima)
La implementación se realiza con los siguientes elementos:
* Dos flip-flops **D** (`Q1`, `Q0`) conectados al mismo reloj **`CLK`** y a una entrada **`CLEAR`** para iniciar en `S0` (`00`).
* La entrada **`X`** conectada directamente al pin **`D0`**.
* **`Q0`** y **`X'`** (a través de una compuerta `NOT`) ingresando a una compuerta **`AND`** conectada al pin **`D1`**.
* **`Q1`** y **`X`** ingresando a una compuerta **`AND`** para generar la salida **`Z`**.

#### 6. Comprobación paso a paso
Se evalúa la secuencia de entrada **`1 0 1 0 1 1 0 1`** partiendo del estado inicial `S0`:

| Pulso | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Entrada $X$** | `1` | `0` | `1` | `0` | `1` | `1` | `0` | `1` |
| **Estado actual** | S0 | S1 | S2 | S1 | S2 | S1 | S1 | S2 |
| **Salida $Z$** | `0` | `0` | **`1`** | `0` | **`1`** | `0` | `0` | **`1`** |
| **Estado siguiente** | S1 | S2 | S1 | S2 | S1 | S1 | S2 | S1 |

---

### Versión B: Alternativa en Modelo de Moore

Si el mismo detector `101` se implementa en el modelo de **Moore**, se requiere **1 estado adicional (`S3`)** únicamente para activar la salida `Z = 1` cuando se completa la secuencia:

```mermaid
stateDiagram-v2
    [*] --> S0
    state "S0 / Z=0" as S0
    state "S1 / Z=0" as S1
    state "S2 / Z=0" as S2
    state "S3 / Z=1" as S3
    S0 --> S0: 0
    S0 --> S1: 1
    S1 --> S2: 0
    S1 --> S1: 1
    S2 --> S0: 0
    S2 --> S3: 1
    S3 --> S2: 0
    S3 --> S1: 1
```

| Estado | Significado | Si $X=0$ | Si $X=1$ | Salida $Z$ |
| :---: | :--- | :---: | :---: | :---: |
| **S0** | Sin progreso | S0 | S1 | 0 |
| **S1** | Se recibió `1` | S2 | S1 | 0 |
| **S2** | Se recibió `10` | S0 | S3 | 0 |
| **S3** | Se recibió `101` | S2 | S1 | **1** |

| Comparativa | Detector Mealy | Detector Moore |
| :--- | :---: | :---: |
| **Estados usados** | 3 (`S0`, `S1`, `S2`) | 4 (`S0`, `S1`, `S2`, `S3`) |
| **Flip-flops mínimos** | 2 | 2 |
| **¿Usa solapamiento?** | Sí | Sí |

---

## 6. Aplicaciones y Resumen 

Las máquinas de estados finitos se emplean en sistemas que requieren seguir una secuencia lógica definida: **semáforos, máquinas expendedoras, detectores de claves o secuencias, unidades de control de procesadores y protocolos de comunicación**.

| Concepto | Idea clave |
| :--- | :--- |
| **Estado ($Q$)** | Dato almacenado en los flip-flops en el instante actual |
| **Estado siguiente ($Q^+$)** | Valor que se guardará tras el flanco del reloj |
| **Moore** | Salida dependiente solo del estado ($Z = g(Q)$) |
| **Mealy** | Salida dependiente del estado y la entrada ($Z = g(Q, X)$) |
| **Solapamiento** | El final de una secuencia sirve como inicio de la siguiente |

---

[**Volver al Inicio**](https://github.com/hatsuja/circuitos/tree/main)
