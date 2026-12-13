# Cómo funciona el circuito (TP2, actividad 2.1)

Las conexiones salen de la netlist del esquemático `placa/placa.kicad_sch`. Los valores son los nominales: R16 a R19 de 10 kΩ, R20 de 8,2 kΩ, R21 de 15 kΩ, C3 de 2,2 µF y C4 de 1 µF.

## 1. Vista general

El circuito toma la corriente de un lazo de 4–20 mA, la convierte en tensión, la filtra para sacar el ruido de 50 Hz y la vuelve a convertir en corriente para el PLC. Como no hay un transmisor real, la placa genera su propia corriente de lazo con una fuente de prueba controlada por tensión.

```mermaid
flowchart LR
    A["Vctrl<br/>(trimpot o generador en H3)"] --> B["Fuente de prueba<br/>U1B + Q2<br/>Iin = Vctrl / 250 Ω"]
    B --> C["Shunt de entrada<br/>R14 + R13 = 250 Ω"]
    C --> D["Amp. de instrumentación<br/>U1A, U1C, U1D<br/>SALIDA1 = 250 Ω · Iin"]
    D --> E["Filtro Sallen-Key<br/>U2D, f0 ≈ 9,7 Hz<br/>SALIDA2"]
    E --> F["Conversor V → I<br/>U2A + Q1<br/>Iout = SALIDA2 / 250 Ω"]
    F --> G["Carga (PLC)<br/>R8 + R7 = 250 Ω"]
```

Toda la cadena tiene la misma escala: **1 V equivale a 4 mA** (250 Ω). Con 4 mA hay 1 V en SALIDA1 y en SALIDA2; con 20 mA, 5 V. Si todo funciona bien, en continua **Iout = Iin**.

| Red | Test point | Qué es | Valor típico (Iin de 4 a 20 mA) |
|---|---|---|---|
| +24V | H2 | Alimentación | 24 V |
| GND | H1 | Masa | 0 V |
| VCTRL | H3 | Entrada de control (trimpot o generador) | 1 a 5 V |
| LAZO+ | TP1 | Emisor de Q2, extremo alto del shunt | 2·Vctrl = 2 a 10 V |
| LAZO− | TP2 | Extremo bajo del shunt, arriba de Rs | Vctrl = 1 a 5 V |
| SALIDA1 | TP3 | Salida del restador (entrada del filtro) | 1 a 5 V |
| SALIDA2 | TP4 | Salida del filtro | 1 a 5 V |
| VE | TP5 | Emisor de Q1 | 1 a 5 V |
| VC | TP6 | Colector de Q1 | 23 a 19 V |

## 2. Fuente de corriente de prueba (U1B + Q2)

**Conexiones:**
- Divisor R2 (22k) – RV1 – R1 (1k), de +24 V a GND. El cursor de RV1 va por **R3** (10k) al pad **H3**.
- De H3, por **R4** (10k), a la entrada + de U1B (pin 5).
- La salida de U1B (pin 7) maneja la base de **Q2** por **R12** (1k).
- Q2: colector a +24 V, emisor en **LAZO+**.
- La corriente baja por LAZO+ → shunt R14 + R13 (250 Ω) → LAZO− → **Rs = R6 + R11** (250 Ω) → GND.
- La entrada − de U1B (pin 6) está en **LAZO−**: ahí se cierra la realimentación.

**Funcionamiento.** U1B ajusta la base de Q2 hasta que su entrada − iguala a la +. Por R4 no circula corriente (la entrada del LM324 es de alta impedancia), así que:

$$V_{LAZO-} = V_{H3} = V_{ctrl} \qquad I_{in} = \frac{V_{ctrl}}{R_s} = \frac{V_{ctrl}}{250\ \Omega}$$

La misma corriente pasa por el shunt, que también es de 250 Ω, así que:

$$V_{LAZO+} = V_{LAZO-} + 250\ \Omega \cdot I_{in} = 2\,V_{ctrl}$$

Q2 funciona como seguidor de emisor: el operacional solo tiene que dar la corriente de base (unos 0,1 mA), y los 20 mA los saca Q2 de +24 V. R12 limita la corriente de base si el lazo se abre y U1B satura.

**Para qué están R3 y R4:**
- **R3** aísla el cursor del trimpot. Cuando el generador se conecta en H3, impone su tensión sin pelearse con el divisor: el divisor ve 10k, contra los 50 Ω del generador.
- **R4** protege la entrada de U1B. Si el generador manda algo fuera de 0–24 V (por ejemplo, un offset negativo), limita la corriente que entra por los diodos de protección del integrado.

**Rango de Vctrl según el trimpot** (por R3 no circula corriente, así que el divisor queda descargado):

| RV1 | R2 | Vctrl mín. | Vctrl máx. | Iin |
|---|---|---|---|---|
| 5k (diseño, placa de tu amigo) | 22k | 0,86 V | 5,14 V | 3,4 a 20,6 mA |
| 10k (tu placa) | 22k | 0,73 V | 8,0 V | 2,9 a 32 mA |
| 10k | 39k | 0,48 V | 5,28 V | 1,9 a 21 mA |

Con el de 10k y R2 = 22k se puede pasar de 20 mA. Hasta 32 mA no se rompe nada (Q2 disipa unos 0,26 W y cada resistencia de 150 Ω, unos 0,15 W), pero se sale del rango del lazo. Si se pone R2 = 39k, vuelve a quedar en 4–20 mA.

**Disipación de Q2:**

$$P_{Q2} = (24 - 2V_{ctrl}) \cdot I_{in}$$

A 20 mA da (24 − 10) · 0,02 = 0,28 W, bien por debajo de los 0,5 W del BC547.

**Si Q2 se pone en corto (C–E):** LAZO+ se pega a +24 V y U1B pierde el control (no hay base que manejar). Queda la serie shunt + Rs (500 Ω) directo a la fuente: unos 48 mA, LAZO− ≈ 12 V. Por eso en tu placa LAZO+ saltó a 23 V y el trimpot ya no hacía nada. En ese estado cada resistencia de 150 Ω disipa unos 0,35 W, más que su ¼ W, así que no conviene dejarlo así.

## 3. Amplificador de instrumentación (U1A, U1C, U1D)

**Conexiones:**
- **U1A** (pines 1, 2 y 3) es seguidor de **LAZO−**, y **U1C** (pines 8, 9 y 10) es seguidor de **LAZO+**.
- **U1D** es un restador:
  - Desde U1A, por **R16**, a la entrada − (pin 13). **R19** va de la − a la salida (pin 14 = **SALIDA1**).
  - Desde U1C, por **R17**, a la entrada + (pin 12). **R18** va de la + a GND.

**Para qué sirven los seguidores.** El restador tiene resistencias de 10 a 20 kΩ en sus entradas. Si se conectara directo al shunt, le robaría corriente al lazo, y distinta de cada lado (LAZO+ y LAZO− están a tensiones distintas). Los seguidores tienen impedancia de entrada altísima: toda la corriente del lazo pasa por el shunt, y el restador recibe las tensiones sin cargarlas.

**El restador.** Con $k = R_{19}/R_{16}$ y $b = R_{18}/(R_{17}+R_{18})$:

$$V_{SALIDA1} = (1+k)\,b\,V_{LAZO+} - k\,V_{LAZO-}$$

Con las cuatro resistencias iguales, $k = 1$ y $b = 1/2$:

$$V_{SALIDA1} = V_{LAZO+} - V_{LAZO-} = 250\ \Omega \cdot I_{in}$$

Eso es la caída en el shunt, o sea, la corriente del lazo.

**Por qué importa tanto R17/R18.** En esta placa siempre se cumple que $V_{LAZO+} = 2V_{LAZO-}$, así que:

$$V_{SALIDA1} = V_{LAZO-}\,[\,2b(1+k) - k\,]$$

Con $b = 1/2$ da exactamente $V_{LAZO-}$, **cualquiera sea k**. Si $b = \frac{1}{2}(1+\delta)$, la salida queda multiplicada por $(1 + (1+k)\delta) \approx (1+2\delta)$. El error de ganancia es aproximadamente $(R_{18}-R_{17})/10\ \text{k}\Omega$.
- R16 y R19 casi no influyen.
- El apareamiento de R17 con R18 es lo crítico.

Ejemplo, la placa de tu amigo: con R17 = 10,11k y R18 = 9,79k, b = 0,4920 y δ = −1,6 %. La ganancia esperada era 0,968 y se midió 0,964 (−3,6 %). Al cambiar la resistencia, el error desapareció.

En general (sin la relación 2:1), un desapareamiento entre las cuatro resistencias también arruina el **rechazo de modo común**: el shunt está montado sobre 1–5 V de modo común, y esa tensión se colaría a la salida.

**Corrientes en las salidas.** Las tensiones en las entradas de U1D valen $b\,V_{LAZO+} = V_{LAZO-}$, la misma tensión que la salida de U1A. Entonces por R16 y R19 casi no circula corriente, y U1D no tiene que hundir corriente cerca de 0 V (que es el punto débil del LM324). U1C solo entrega $V_{LAZO+}/20\ \text{k}\Omega$, que es menos de 0,5 mA.

**R15 (1 MΩ, R_CM).** Va de LAZO− a GND. Le da al lazo un camino de continua a masa, para que el modo común que ven los seguidores quede definido aunque el lazo se abra o se conecte a un transmisor flotante. Acá queda en paralelo con Rs (250 Ω), así que su efecto sobre Iin es de 0,025 %: despreciable.

## 4. Filtro Sallen-Key pasabajos (U2D)

**Conexiones:**
- SALIDA1 → **R20** (8,2k) → nodo A → **R21** (15k) → entrada + de U2D (pin 12).
- **C4** (1 µF) va de la + a GND. **C3** (2,2 µF) va del nodo A a la salida (**SALIDA2**, pin 14).
- La entrada − (pin 13) está unida a la salida: **ganancia unitaria**.

**Funcionamiento.** Es un pasabajos de segundo orden. En continua los capacitores son circuitos abiertos y el operacional es un seguidor: **SALIDA2 = SALIDA1**. Por eso en el estático TP3 y TP4 dan lo mismo. C3 lleva la salida de vuelta al nodo A: esa realimentación positiva es la que levanta el Q por encima de 0,5, que es lo máximo que daría un RC-RC pasivo.

$$H(s) = \frac{1}{1 + s\,C_4(R_{20}+R_{21}) + s^2 R_{20}R_{21}C_3C_4}$$

$$f_0 = \frac{1}{2\pi\sqrt{R_{20}R_{21}C_3C_4}} \approx 9{,}67\ \text{Hz} \qquad Q = \frac{\sqrt{R_{20}R_{21}C_3C_4}}{C_4(R_{20}+R_{21})} \approx 0{,}709$$

Con $Q \approx 1/\sqrt{2}$ es prácticamente un **Butterworth**: plano en la banda de paso, sin sobrepico, y con $f_c(-3\ \text{dB}) \approx f_0$. Cae a −40 dB/década:

| f | Ganancia |
|---|---|
| 9,7 Hz | −3 dB |
| 50 Hz | ≈ −28,5 dB (el ruido de red baja unas 27 veces) |
| 100 Hz | ≈ −40 dB |

**Por qué C3 y C4 son de poliéster.**
- Necesitan un valor estable y poca fuga. Un electrolítico tiene una tolerancia de ±20 % o peor, fuga de continua (que pasaría por R20 y R21 y correría el nivel de SALIDA2) y polaridad. En este filtro la tensión sobre C3 cambia de signo con la señal, así que un electrolítico no sirve.
- La consigna lo pide explícitamente.
- La fc real depende de los valores reales de C3 y C4: para comparar con lo medido, conviene recalcular con lo que marque el capacímetro.

## 5. Conversor V → I (U2A + Q1)

**Conexiones:**
- Entrada + de U2A (pin 3) = **SALIDA2**.
- Entrada − (pin 2) = **VE**, el emisor de Q1.
- La salida (pin 1) maneja la base de Q1 por **R5** (1k).
- Emisor: **VE** → R9 + R10 (250 Ω) → GND.
- Colector: **VC** → R8 + R7 (250 Ω, **la carga, que simula la entrada del PLC**) → +24 V.

**Funcionamiento.** Es la misma idea que la fuente de prueba. U2A mueve la base hasta que VE = SALIDA2, entonces:

$$I_E = \frac{V_{SALIDA2}}{250\ \Omega} \qquad I_{out} = I_C = \alpha\,I_E = \frac{\beta}{\beta+1}\,I_E$$

Con un BC547B (β de 200 a 450), Iout es entre 0,2 y 0,5 % menor que Ie. En tu placa se midió −0,3 %. La corriente de colector no depende de la carga: el transistor es una fuente de corriente que "baja" desde +24 V. Por eso el PLC puede estar en el colector con cualquier resistencia, siempre que Q1 no se sature.

**Hasta cuánta carga regula.** Q1 sigue activo mientras $V_C > V_E + 0{,}3\ \text{V}$:

$$24\ \text{V} - I_{out} R_L > V_E + 0{,}3$$

A 20 mA, con VE = 5 V, la carga máxima es de unos 930 Ω. Con 250 Ω, VC queda en 19 V a 20 mA.

**Disipación de Q1:** $(V_C - V_E)\cdot I_C$. A 20 mA da (19 − 5) · 0,02 = 0,28 W, igual que Q2.

**Por qué la medición dinámica se hace en VE (TP5).** Iout se mide como (H2 − TP6) / 250, que es una medición flotante: no está referida a GND, y no se puede hacer con una punta de osciloscopio común. En cambio, VE = 250 Ω · Ie está referida a masa.

## 6. Alimentación y detalles de fuente simple

- **Fuente única de +24 V**, con el pin 4 de los LM324 a +24 V y el pin 11 a GND. No hace falta fuente partida, porque todas las señales viven entre 1 y 10 V (el lazo 4–20 mA nunca llega a 0 mA: el "cero vivo" de 4 mA también sirve para eso).
- **Desacople:** C1 (U1) y C2 (U2), de 100 nF cerámicos, pegados al pin 4 de cada integrado y con el retorno de masa corto hasta su pin 11. Filtran el ruido de alta frecuencia de la fuente y evitan que los operacionales oscilen.
- **Límites del LM324:**
  - **Entrada:** el modo común va desde 0 V hasta V+ − 1,5 V (22,5 V). LAZO+ llega a 10 V a 20 mA, así que está bien.
  - **Salida:** sube hasta unos V+ − 1,5 V, y U2A y U1B necesitan como mucho unos 6 y 11 V.
  - **Cerca de 0 V**, la salida solo puede hundir unos 50 µA. Ninguna salida de esta placa necesita hundir corriente a baja tensión, porque las señales nunca bajan de unos 0,7 V.
- **U2B y U2C sobrantes:** están conectadas como seguidores con la entrada + a GND (pines 5 y 10). Así no quedan con las entradas flotando, que puede hacerlas oscilar y meter ruido o consumo en las otras unidades del mismo integrado.

## 7. Cómo se mide cada cosa

**Corrientes, con el multímetro en volts de continua:**

| Magnitud | Fórmula | Dónde |
|---|---|---|
| Iin (fuente de prueba) | V(TP2) / 250 Ω | Entre TP2 y GND (caída en Rs) |
| Iin (por el shunt) | (V(TP1) − V(TP2)) / 250 Ω | Entre TP1 y TP2 |
| Ie | V(TP5) / 250 Ω | Entre TP5 y GND |
| Iout | (V(H2) − V(TP6)) / 250 Ω | Entre H2 y TP6 (caída en la carga) |

**Ensayo estático (trimpot):**
- Barrer Vctrl de 1 a 5 V (4 a 20 mA) y comparar Iout contra Iin. El error tiene que quedar en el orden del 1 %.
- Revisar que TP3 = TP4 = TP5, porque el filtro tiene ganancia 1 en continua.
- Si hay un error de ganancia parejo en todos los puntos, buscar en R17/R18. Si hay un error constante entre Ie e Iout, es α.

**Ensayo dinámico (generador en H3):**
- Senoidal con offset para que Vctrl quede entre 1 y 5 V (por ejemplo, 3 Vpp + 3 V de offset, con el generador en High-Z).
- CH1 en TP3 (entrada del filtro) y CH2 en TP4 (salida).
- Barrer de 1 a 100 Hz y calcular $20\log(V_{pp,TP4}/V_{pp,TP3})$.
- La fc real es donde el cociente vale 0,707. Ahí el desfase es de unos −90°.
- Medir la atenuación a 50 Hz y comparar con los ≈ −28,5 dB teóricos.
- La FFT en el osciloscopio muestra lo mismo en frecuencia: cuánto baja cada componente al pasar por el filtro.
