# TC2 – Unidad 6 (Filtros): cuestionario de práctica de la UV, con respuestas

Este archivo transcribe el cuestionario de práctica de la unidad 6 del campus virtual (UV) de la cátedra, con la respuesta correcta y su justificación. Sirve como **modelo del formato** de las preguntas: el parcial usa este mismo estilo, pero con preguntas más difíciles.

## Cómo son las preguntas de la UV

1. **Oración para completar con un desplegable de 4 opciones** (tipo *cloze*). Una sola es correcta y las otras son errores típicos (confundir aproximaciones, pulsación con frecuencia, ganancia con atenuación, etc.).
2. **Respuesta numérica corta** escrita en un casillero, con la unidad fija al lado (por ejemplo "… es de ____ Hz").
3. **Varios huecos sobre una figura** (las plantillas de atenuación de PB, PA, PBanda y EBanda), cada hueco con su desplegable.
4. **Problema de síntesis con varios ítems** (A, B, C…) a partir de una función de transferencia F(s) y un circuito con impedancias Z1, Z2. Pide **tres decimales significativos, sin redondeo**, y en cada ítem hay que elegir la unidad en otro desplegable ([Hz], [rad/seg], [Adim], [uF], [mH], [Ω]) y el tipo de elemento (R, L o C).

---

## Pregunta 1 (desplegable)
**Enunciado:** Un filtro activo se diferencia de uno pasivo principalmente porque utiliza ______.
- a) Amplificadores operacionales (u otros dispositivos activos) que pueden proporcionar ganancia ✅
- b) Únicamente resistencias y capacitores
- c) Únicamente inductores y capacitores
- d) Solo fuentes de alimentación duales

**Por qué:** un RC o un LC solos siguen siendo pasivos. Lo que lo hace activo es el elemento que aporta energía y ganancia.

## Pregunta 2 (desplegable)
**Enunciado:** De las aproximaciones clásicas, la que típicamente requiere un **mayor orden** para cumplir una misma especificación de selectividad (transición) es la de ______.
- a) Butterworth
- b) Chebyshev Tipo I
- c) Elíptica
- d) Bessel ✅

**Por qué:** Bessel prioriza la fase lineal y su caída es la más lenta. De menor a mayor orden necesario: Cauer < Chebyshev < Butterworth < Bessel.

## Pregunta 3 (desplegable)
**Enunciado:** La característica principal de un filtro Butterworth es que tiene una respuesta en la banda de paso ______.
- a) Máximamente plana (sin rizado) ✅
- b) Con rizado controlado (Chebyshev)
- c) Con fase lineal (Bessel)
- d) Con transición infinitamente abrupta

## Pregunta 4 (numérica)
**Enunciado:** Si en un filtro RC se tiene R = 1 kΩ y C = 100 nF, la frecuencia de corte aproximada es de ____ Hz.
**Respuesta:** f_c = 1/(2πRC) = **1591,5 Hz** (1592 si pide entero).
**Error típico:** poner 1/(RC) = 10 000, que es la *pulsación* en rad/s y no la frecuencia en Hz.

## Pregunta 5 (desplegable)
**Enunciado:** En un filtro pasa bajo ideal, la ganancia en la banda de rechazo (frecuencias altas) debería ser ______.
- a) 0 (atenuación infinita) ✅
- b) 1 (ganancia unitaria)
- c) 0.707
- d) Depende del orden del filtro

## Pregunta 6 (varios desplegables sobre las cuatro plantillas)
Figura: plantillas de atenuación (A en dB contra ω) de un pasa bajos, un pasa altos, un pasa banda y un elimina banda. Las zonas rayadas son prohibidas, las zonas verdes son las bandas de transición y la curva roja es una respuesta que cumple. Están marcados A_max_dB(ω_p), A_min_dB(ω_s), ω_p, ω_s, ω_1, ω_2, ω_0, ω_s1 y ω_s2.

| Hueco | Opciones | Correcta |
|---|---|---|
| La zona rayada es donde la ganancia del filtro ___ | no está permitida (zona de transición o rechazo estricto) / debe ser exactamente cero / debe ser máxima / no tiene restricciones | **no está permitida** |
| En el PB, ω_p representa la ___ | frecuencia de corte de la banda de paso / frecuencia de inicio de la banda de rechazo / frecuencia central / frecuencia de oscilación | **frecuencia de corte de la banda de paso** |
| … y ω_s es la frecuencia de inicio de la ___ | banda de rechazo / banda de paso / banda de transición / frecuencia de resonancia | **banda de rechazo** |
| La zona verde entre ω_p y ω_s se denomina ___ | banda de transición / banda de paso / banda de rechazo / ancho de banda | **banda de transición** |
| A_min_dB(ω_s) indica la ___ | atenuación mínima requerida en la banda de rechazo / ganancia máxima permitida en la banda de paso / ganancia en la frecuencia de corte / pendiente máxima del filtro | **atenuación mínima requerida en la banda de rechazo** |
| En el PA la banda de paso está en las frecuencias ___ | altas / bajas / centrales / nulas | **altas** |
| En el PBanda la banda de paso está delimitada por ___ | ω1 y ω2 / ωs1 y ωs2 / ωp y ωs | **ω1 y ω2** |
| En el PBanda, ω_0 representa la ___ | frecuencia central de la banda de paso / de corte inferior / de corte superior / de rechazo máximo | **frecuencia central de la banda de paso** (ω0 = √(ω1·ω2)) |
| En el EBanda, la zona rayada central indica ___ | la banda de rechazo / la banda de paso / la banda de transición / la frecuencia central | **la banda de rechazo** |
| En el EBanda, ωs1 y ωs2 delimitan la zona donde la ganancia debe ser ___ | menor o igual a Amin_dB / mayor o igual a Amax_dB / igual a 0 dB / igual a ω0 | **menor o igual a Amin_dB** (en atenuación: al menos A_min) |
| A_max_dB(ω_p) define ___ | la atenuación máxima permitida (o ganancia mínima) en la banda de paso / la atenuación mínima en la banda de rechazo / la pendiente máxima de la transición / el punto de −3 dB exacto | **la atenuación máxima permitida en la banda de paso** |

## Pregunta 7 (desplegable)
**Enunciado:** Un circuito RC con la salida tomada a través del capacitor se comporta como un filtro ______.
- a) Paso bajo ✅ — b) Paso alto — c) Paso banda — d) Rechaza banda

## Pregunta 8 (problema de síntesis, varios ítems)
**Enunciado:** Dada F(s) = 1,40625e+07 / (s² + 5303,301·s + 1,40625e+07), que corresponde a un filtro de **Butterworth** con una resistencia de carga de 100 Ω, determinar el tipo y valor de los componentes de un circuito pasivo con Z1 en serie y Z2 en paralelo con la carga (generador ideal). Responder con **tres decimales significativos, sin redondeo**, y prestar atención a las unidades.

| Ítem | Respuesta |
|---|---|
| A) Tipo de filtro (PASA-BAJOS / PASA-ALTOS / PASA_BANDA / ELIMINA-BANDA) | **PASA-BAJOS** (numerador constante) |
| B) Pulsación de corte ω_c | **3750,000 [rad/seg]** (√1,40625e7) |
| C) Frecuencia de corte f_c | **596,831 [Hz]** |
| D) Factor de mérito Q₀ | **0,707 [Adim]** (ω_c/5303,301 = 1/√2) |
| E) Tipo de Z1 (C / L / R) | **L** |
| F) Valor de Z1 | **37,712 [mH]** |
| G) Tipo de Z2 (R / C / L) | **C** |
| H) Valor de Z2 | **1,885 [uF]** |

**Resolución:** con L en serie y C en paralelo con R, Vo/Vi = (1/LC)/(s² + s/(RC) + 1/LC). De 1/(RC) = 5303,301 sale C = 1,885 µF, y de 1/(LC) = 1,40625e7 sale L = 37,712 mH. Con la tabla de la cátedra (Butterworth n = 2: L = 1,4142, C = 0,7071) y desnormalizando con R_o = 100 Ω y ω_c = 3750 rad/s se llega a lo mismo.
