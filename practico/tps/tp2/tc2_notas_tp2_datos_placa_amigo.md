# Datos de la placa de mi amigo (TP2, señal de campo)

Es la misma placa y el mismo esquemático que la mía. Las diferencias:

- El trimpot es de **5 kΩ** (el del diseño), así que Vctrl va de 0,86 V a 5,14 V (3,4 a 20,6 mA).
- Al principio, R17 y R18 del restador estaban desapareadas: **R17 = 10,11 kΩ y R18 = 9,79 kΩ**. Las cambió y repitió dos puntos.

Fórmulas, con el multímetro en volts de continua:

- Iin (shunt) = (V_TP1 − V_TP2) / 250 Ω
- Iout = (V_H2 − V_TP6) / 250 Ω
- Error = (Iout − Iin) / Iin

## Límite inferior del trimpot

| V_H3 | V_TP2 | V_TP1 | Iin |
|---|---|---|---|
| 0,853 V | 0,853 V | 1,710 V | 3,43 mA |

Coincide con el mínimo teórico de 0,857 V (3,4 mA). Mi placa, con el trimpot de 10k, bajó hasta 0,73 V.

## Estático con R17 y R18 desapareadas

| V_H3 [V] | V_TP2 [V] | V_TP1 [V] | V_TP3 [V] | V_TP4 [V] | V_TP5 [V] | V_H2 − V_TP6 [V] | Iin [mA] | Iout [mA] | Error |
|---|---|---|---|---|---|---|---|---|---|
| 1,007 | 0,999 | 2,00 | 0,96 | 0,96 | 0,96 | 0,96 | 4,00 | 3,84 | −4,1 % |
| 2,0001 | 1,99 | 3,98 | 1,92 | 1,92 | 1,92 | 1,92 | 7,96 | 7,68 | −3,5 % |
| 2,99 | 2,97 | 5,96 | 2,88 | 2,88 | 2,88 | 2,88 | 11,96 | 11,52 | −3,7 % |
| 3,99 | 3,96 | 7,95 | 3,85 | 3,85 | 3,85 | 3,85 | 15,96 | 15,40 | −3,5 % |
| 4,99 | 4,96 | 9,94 | 4,81 | 4,81 | 4,81 | 4,81 | 19,92 | 19,24 | −3,4 % |

- **Etapas 2 y 3:** TP3, TP4, TP5 y H2 − TP6 dan lo mismo en todos los puntos, así que el filtro y el conversor V → I funcionaban bien. Todo el error estaba en la etapa 1 (el restador).
- **Etapa 1:** la ganancia medida fue V_TP3 / (V_TP1 − V_TP2) ≈ 0,964 en todo el rango. Es un error de ganancia constante, no un offset.

### Por qué

Como en esta placa LAZO+ vale exactamente el doble que LAZO−, la salida del restador es:

V_TP3 = V_LAZO− · [2b(1 + k) − k], con b = R18 / (R17 + R18) y k = R19 / R16

- Con b = 1/2 la ganancia es 1, cualquiera sea k.
- Con R17 = 10,11k y R18 = 9,79k, b = 0,4920, un 1,6 % menos que 1/2. Con k ≈ 1 la ganancia queda en 1 + 2·(−1,6 %) ≈ **0,968**.

Se midió **0,964**: la diferencia es la resolución del multímetro (dos decimales) y el resto de las tolerancias. El error de ganancia es aproximadamente (R18 − R17) / 10 kΩ = −3,2 %.

## Estático después de cambiar la resistencia

| V_H3 [V] | V_TP2 [V] | V_TP1 [V] | V_TP3 [V] | V_TP4 [V] | V_TP5 [V] | V_H2 − V_TP6 [V] | Iin [mA] | Iout [mA] | Error |
|---|---|---|---|---|---|---|---|---|---|
| 1,003 | 0,99 | 1,99 | 0,99 | 0,99 | 0,99 | 0,99 | 4,00 | 3,96 | −1,0 % |
| 3,99 | 3,97 | 7,94 | 3,97 | 3,97 | 3,97 | 3,97 | 15,88 | 15,88 | 0,0 % |

- A 16 mA el error desaparece.
- A 4 mA, el −1 % es la resolución del multímetro: con dos decimales, 0,01 V sobre 1 V ya es el 1 %. Si Iin se calcula por Rs (V_TP2 / 250 Ω = 3,96 mA), el error da 0 %.

**Falta:** repetir la tabla completa (1, 2, 3, 4 y 5 V) con la resistencia cambiada y con más dígitos (escala de 2 V o 20 V con tres decimales), para tener los cinco puntos como en mi placa.

## Dinámico

Se midieron los dos parámetros que pide la consigna. El resto de la curva se toma de la respuesta teórica y simulada.

| Parámetro | Teórico | Simulado | Placa del amigo | Mi placa |
|---|---|---|---|---|
| fc (−3 dB) | 9,70 Hz | 9,7 Hz | **9,8 Hz** (medido −3,19 dB) | 10,83 Hz |
| \|H\| a 50 Hz | −28,5 dB | −28,6 dB | **−27,82 dB** | −27,8 dB |

- **fc:** la de su placa queda a 1 % de la teórica. A 9,8 Hz midió −3,19 dB, así que la fc a −3 dB exactos queda apenas por debajo de 9,8 Hz. Para un Butterworth, 0,19 dB equivalen a unos 0,1 Hz, así que da unos 9,7 Hz.
- **50 Hz:** la atenuación da 0,7 dB menos que la teórica, igual que en mi placa. Como en las dos placas aparece la misma diferencia, probablemente venga de la medición de amplitudes chicas en el osciloscopio (unos 115 mVpp a la salida) y no de los componentes.
