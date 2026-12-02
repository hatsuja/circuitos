

https://github.com/user-attachments/assets/daa6a8a1-4884-4454-90a2-60ccb7a74000

# Semana 7: Latches y Señal de Reloj

En esta semana pasamos de hacer circuitos que solo reaccionan al momento a crear circuitos que tienen **memoria**, es decir, que pueden guardar un dato (un `1` o un `0`) aunque dejemos de presionar el botón.

---

## 1. Circuitos Combinacionales vs. Secuenciales

* **Combinacionales :** La salida depende únicamente de lo que esté pasando en las entradas en ese preciso instante, si se suelta el botón, el circuito se olvida y vuelve a como estaba.
* **Secuenciales:** La salida depende de lo que entra ahorita más lo que el circuito tenía guardado de antes. Para lograr esto se usa la **realimentación**, que básicamente es conectar la salida del circuito de vuelta hacia su propia entrada para que el dato se quede dando vueltas y no se pierda.

---

## 2. El lazo: dos inversores que se sostienen

Si conectamos dos compuertas inversoras (`NOT`) en círculo (una detrás de la otra formando un lazo cerrado):
* Si entra un `1`, el primero lo vuelve `0` y el segundo lo regresa a `1`. El valor se sostiene solo y queda guardado (**1 bit de memoria**). A esto se le llama **biestable** porque tiene dos estados estables posibles (guardar un `1` o guardar un `0`).
* Si conectamos un número **par** de inversores en círculo, el dato vuelve igual y el circuito **memoriza**. Si conectamos un número **impar**, el dato vuelve al revés una y otra vez, nunca se queda quieto y se convierte en un **oscilador** (parpadea sin parar).

---

## 3. El Latch SR 

Como los inversores solos no nos dejan cambiar el dato desde afuera, usamos compuertas `NOR` o `NAND` que funcionan como inversores con un "interruptor" para controlar qué guardamos. Así nace el **Latch SR**, que funciona como un interruptor de encendido y apagado con dos entradas: **S** (*Set* = guardar un 1) y **R** (*Reset* = borrar / poner en 0), y dos salidas opuestas (**Q** y **Q'**).

### Versión con compuertas NOR (se activan con `1`)
* **S = 0, R = 0 (Reposo / Memoria):** No tocamos nada, el circuito mantiene guardado el último valor que tenía.
* **S = 1, R = 0 (Set):** Guardamos un `1` en la salida `Q`. Si luego volvemos a `0, 0`, el `1` se queda guardado.
* **S = 0, R = 1 (Reset):** Borramos el dato y ponemos `Q` en `0`.
* **S = 1, R = 1 (¡Prohibido!):** Si activamos ambos a la vez, obligamos a las dos salidas (`Q` y `Q'`) a valer `0` al mismo tiempo (rompiendo la regla de que deben ser opuestas). Si luego los soltamos al mismo tiempo, el circuito entra en una "carrera" y termina guardando un `1` o un `0` completamente al azar.

### Ejemplo

#### 1. Latch SR (con NOR): Alarma silenciosa de una tienda
Tiene dos botones: **S** (encender alarma) y **R** (apagar alarma). La salida **Q** es la luz roja.

* **S = 0, R = 0 (Memoria):** Nadie toca nada, la luz se queda como estaba.
* **S = 1, R = 0 (Set):** Presiono S un segundo y se enciende la luz (`Q = 1`). Si suelto el botón (`0, 0`), **la luz sigue prendida** porque recordó la alerta.
* **S = 0, R = 1 (Reset):** Presiono R y la luz se apaga (`Q = 0`).
* **S = 1, R = 1 (Prohibido):** Si presiono ambos a la vez, el circuito se confunde al pedirle prender y apagar al mismo tiempo.


### Versión con compuertas NAND (Latch S'R')
Hace exactamente lo mismo, pero funciona al revés (**activo en bajo**, es decir, se activa con `0`):
* En reposo debe estar en `1, 1` para mantener la memoria.
* Con `0` en `S'` guarda un `1` (Set), y con `0` en `R'` borra a `0` (Reset).
* Aquí el estado **prohibido** es poner ambos en `0, 0`.

### Ejemplo

#### 2. Latch S'R' (con NAND): Freno de emergencia de un tren
Funciona igual pero **al revés** (se activa con `0`, como cuando se corta un cable).

* **S' = 1, R' = 1 (Reposo):** Todo normal, los cables tienen señal y el freno está suelto (`Q = 0`).
* **S' = 0, R' = 1 (Set):** Jalo la palanca y corto la señal de `S'`. El freno se activa (`Q = 1`). Aunque la palanca vuelva a su sitio (`1, 1`), **el tren sigue frenado**.
* **S' = 1, R' = 0 (Reset):** Mando un pulso en `0` a `R'` con la llave de reinicio y el freno se suelta (`Q = 0`).
* **S' = 0, R' = 0 (Prohibido):** Ambos en cero al mismo tiempo no se debe usar.


---

## 4. El Latch D

Para evitar cometer el error de activar `S` y `R` al mismo tiempo, se inventó el **Latch D** (de *Dato*). Se arma con 4 compuertas NAND (un solo integrado **74LS00**) y tiene dos entradas: **D** (el dato que queremos guardar) y **EN** (*Enable*, que funciona como una compuerta o permiso).

* **Si EN = 0 (Cerrado):** El circuito ignora lo que pase en `D` y retiene lo que ya tenía guardado.
* **Si EN = 1 (Transparente):** La salida `Q` copia exactamente lo que haya en `D` en ese momento. Cuando `EN` vuelve a `0`, el último dato queda atrapado y guardado.

## Ejemplo

### 3. Latch D: Tomar una foto con ventana de permiso
Aquí no hay estado prohibido. **D** es lo que pasa frente al lente, **EN** es el botón del obturador (`1` = abierto, `0` = cerrado) y **Q** es la imagen en pantalla.

* **EN = 0 (Cerrado):** No importa si pasan cosas por `D` (`1` o `0`), la pantalla **Q** no cambia; retiene la última foto que tomó.
* **EN = 1 (Transparente):** Mientras mantengo abierto el obturador, la salida `Q` copia en vivo todo lo que pasa por `D`.
* **De EN = 1 a EN = 0:** En el instante en que suelto el botón (`EN` baja a `0`), el último valor de `D` queda congelado y guardado en `Q`.

---

## 5. La Señal de Reloj

En circuitos más grandes necesitamos que todos los componentes guarden sus datos al mismo ritmo. Para eso usamos una **señal de reloj**, que es una onda cuadrada que sube a `1` y baja a `0` de forma constante.

### Conceptos básicos del reloj:
* **Período ($T$):** El tiempo que tarda en completarse un ciclo (una subida y una bajada).
* **Frecuencia ($f$):** Cuántos ciclos ocurren en un segundo ($f = 1 / T$).
* **Ciclo de trabajo ($D$):** Qué porcentaje del tiempo la señal pasa encendida en `1` ($D = (t_H / T) \times 100\%$).
* **Flancos:** El momento exacto en que la señal sube de `0` a `1` (**flanco de subida**) o baja de `1` a `0` (**flanco de bajada**).

### Tiempos críticos que hay que respetar:
1. **Tiempo de propagación ($t_{pd}$):** El pequeño retraso que tarda el circuito en cambiar su salida después de que cambiamos la entrada.
2. **Tiempo de preparación ($t_{su}$):** El dato `D` debe quedarse quieto un ratito *antes* de que se cierre el permiso (`EN` baje).
3. **Tiempo de retención ($t_h$):** El dato `D` debe seguir quieto un ratito *después* de que se cerró el permiso. Si no respetamos estos tiempos, el circuito puede quedarse indeciso entre `0` y `1`.

---

## 6. Actividad Práctica N.º6 Grupal

Montaje físico:





https://github.com/user-attachments/assets/094f2539-29b6-48a8-bb16-2cb203d2d803




---

[**Volver al Inicio**](https://github.com/hatsuja/circuitos/tree/main)
