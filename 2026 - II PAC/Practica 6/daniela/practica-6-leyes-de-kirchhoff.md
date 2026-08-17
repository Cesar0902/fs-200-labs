# Práctica #6 — Leyes de Kirchhoff

**Universidad Nacional Autónoma de Honduras**  
**Departamento de Física | UNAH-VS**  
**FS200**

---

## Objetivos

1. Identificar y realizar conexiones de resistencias en serie y en paralelo sobre una placa de prueba, aplicando la Ley de Ohm para calcular voltajes y corrientes en cada configuración.
2. Construir y analizar un circuito de corriente directa con al menos dos mallas, verificando experimentalmente la Ley de Corrientes de Kirchhoff y la Ley de Voltajes de Kirchhoff.
3. Familiarizarse con el uso del multímetro como voltímetro, amperímetro y ohmímetro, comparando mediciones experimentales con valores teóricos.

## Aparatos y materiales

- Fuente de voltaje DC.
- Multímetro digital.
- Resistencias de carbón.
- Juego de conectores para las resistencias.
- Placa de prueba.

## Marco teórico

Un circuito de corriente directa es aquel en el que la corriente eléctrica fluye en un solo sentido de forma constante. En estos circuitos, los resistores limitan el flujo de corriente y producen caídas de voltaje según la Ley de Ohm:

$$
V = IR
$$

### Resistores en serie

Cuando los resistores se conectan uno a continuación del otro, la corriente que circula es la misma en todos ellos y el voltaje total se reparte entre cada resistor. La resistencia equivalente se calcula como:

$$
R_{eq} = R_1 + R_2 + R_3 + \cdots + R_n
$$

### Resistores en paralelo

Cuando los resistores se conectan entre los mismos dos nodos, el voltaje en cada resistor es el mismo y la corriente total se divide entre las ramas. La resistencia equivalente se calcula como:

$$
\frac{1}{R_{eq}} = \frac{1}{R_1} + \frac{1}{R_2} + \frac{1}{R_3} + \cdots + \frac{1}{R_n}
$$

### Leyes de Kirchhoff

La Ley de Corrientes de Kirchhoff establece que la suma de corrientes que entran a un nodo es igual a la suma de corrientes que salen de él:

$$
\sum I_{entrantes} = \sum I_{salientes}
$$

La Ley de Voltajes de Kirchhoff establece que la suma algebraica de las diferencias de potencial en una malla cerrada es igual a cero:

$$
\sum V_{malla} = 0
$$

Esto expresa conservación de energía: la energía entregada por las fuentes se consume como caídas de potencial en los elementos resistivos.

### Instrumentos de medición

Para medir voltaje, el multímetro se conecta en paralelo con el elemento. Para medir corriente, debe conectarse en serie, abriendo la rama donde se desea medir. Para medir resistencia, el circuito debe estar desenergizado y el multímetro se coloca directamente entre los extremos del componente.

---

## Procedimiento experimental

### Resistores en serie

1. Se colocaron tres resistores de diferentes valores en serie sobre la protoboard.
2. Con el multímetro en modo ohmímetro, se midió la resistencia equivalente entre las terminales.
3. Se conectó la fuente de voltaje a los extremos de la conexión de resistores.
4. Se conectó el multímetro en serie para medir la corriente total.
5. Se cambió el multímetro a modo voltímetro y se midió la caída de voltaje en cada resistor, conectándolo en paralelo.

### Resistores en paralelo

1. Se colocaron tres resistores en paralelo, uniendo sus terminales de entrada y de salida en nodos comunes.
2. Se midió la resistencia equivalente entre los dos nodos principales.
3. Se conectó la fuente de voltaje entre los nodos comunes.
4. Se midió el voltaje de las ramas.
5. Se midió la corriente en cada rama abriendo la conexión correspondiente y colocando el multímetro en serie.

### Circuito de dos mallas

1. Se montó el circuito de dos mallas indicado en el manual usando protoboard y cables de conexión.
2. Se midieron las diferencias de potencial en cada resistencia con el multímetro en paralelo.
3. Se midieron las corrientes de cada resistencia abriendo la rama correspondiente y colocando el multímetro en serie.

---

## Registro de datos experimentales

> Nota: se usa coma decimal en las tablas finales para mantener el formato regional del informe.

### Tabla 1: Conexión en serie

| Resistor | R (Ω) | V (V) | I (A) |
| -------- | ----: | ----: | ----: |
| R1 | 25 | 0,81 | 0,031 |
| R2 | 45 | 1,45 | 0,031 |
| R3 | 53 | 1,67 | 0,031 |
| Req | 128 | 3,93 | 0,031 |

### Tabla 2: Conexión en paralelo

| Resistor | R (Ω) | V (V) | I (A) |
| -------- | ----: | ----: | ----: |
| R1 | 25 | 1,67 | 0,0916 |
| R2 | 45 | 3,04 | 0,0675 |
| R3 | 53 | 3,21 | 0,0605 |
| Req | 12,33 | 1,67 | 0,2196 |

### Tabla 3: Circuito de dos mallas

| Resistor | R (Ω) | V (V) | I (A) |
| -------- | ----: | ----: | ----: |
| Ra | 25 | 0,0105 | 0,00042 |
| Rb | 45 | 0,0171 | 0,00038 |
| Rc | 53 | 0,0184 | 0,00035 |
| Rd | 153 | 0,0547 | 0,00036 |
| Re | 31 | 0,0117 | 0,00038 |

Fuentes consideradas para la comprobación experimental de las mallas:

$$
V_1 = 0,0836\ \text{V}, \qquad V_2 = 0,0472\ \text{V}
$$

Estos valores se obtienen sumando las caídas de potencial medidas en cada malla interna, ya que los datos proporcionados para el circuito de dos mallas están en el orden de los milivoltios.

---

## Cálculos y análisis de resultados

### Resistores en serie

### 1. Calcule la resistencia equivalente de forma teórica aplicando la ecuación 1 y utilizando los valores de resistencia obtenidos por código de color, para la conexión en serie.

#### Procedimiento

$$
R_{eq} = R_1 + R_2 + R_3
$$

Sustituyendo:

$$
R_{eq} = 25\ \Omega + 45\ \Omega + 53\ \Omega = 123\ \Omega
$$

#### Resultado

$$
R_{eq,teo} = 123\ \Omega
$$

### 2. Calcule la corriente total en este circuito de forma teórica aplicando la Ley de Ohm.

#### Procedimiento

Para la conexión en serie se tomó el voltaje de fuente como la suma aproximada de las caídas medidas:

$$
V \approx 4\ \text{V}
$$

Por Ley de Ohm:

$$
i_{total} = \frac{V}{R_{eq}}
$$

Sustituyendo:

$$
i_{total} = \frac{4}{123} = 0,03252\ \text{A}
$$

#### Resultado

$$
i_{total,teo} = 0,03252\ \text{A}
$$

### 3. Calcule los voltajes en cada resistor.

#### Procedimiento

En serie, la corriente es la misma en todos los resistores:

$$
V_n = i_{total}R_n
$$

Sustituyendo:

$$
V_1 = (0,03252)(25) = 0,813\ \text{V}
$$

$$
V_2 = (0,03252)(45) = 1,463\ \text{V}
$$

$$
V_3 = (0,03252)(53) = 1,724\ \text{V}
$$

#### Resultados

| Resistor | V teórico (V) | V experimental (V) |
| -------- | ------------: | -----------------: |
| R1 | 0,813 | 0,81 |
| R2 | 1,463 | 1,45 |
| R3 | 1,724 | 1,67 |

### 4. Calcule el error porcentual entre los valores experimentales y los teóricos para Req, V1, V2, V3 e itotal.

#### Procedimiento

$$
\%E = \frac{|V_{teórico} - V_{experimental}|}{V_{teórico}}\times 100\%
$$

Sustituyendo:

$$
E_{Req} = \frac{|123 - 128|}{123}\times 100\% = 4,07\%
$$

$$
E_{i total} = \frac{|0,03252 - 0,031|}{0,03252}\times 100\% = 4,68\%
$$

$$
E_{V1} = \frac{|0,813 - 0,81|}{0,813}\times 100\% = 0,37\%
$$

$$
E_{V2} = \frac{|1,463 - 1,45|}{1,463}\times 100\% = 0,92\%
$$

$$
E_{V3} = \frac{|1,724 - 1,67|}{1,724}\times 100\% = 3,11\%
$$

#### Resultados

| Magnitud | Valor teórico | Valor experimental | Error porcentual |
| -------- | ------------: | -----------------: | ----------------: |
| Req | 123 Ω | 128 Ω | 4,07 % |
| itotal | 0,03252 A | 0,031 A | 4,68 % |
| V1 | 0,813 V | 0,81 V | 0,37 % |
| V2 | 1,463 V | 1,45 V | 0,92 % |
| V3 | 1,724 V | 1,67 V | 3,11 % |

---

### Resistores en paralelo

### 5. Calcule la resistencia equivalente de forma teórica aplicando la ecuación 2 y utilizando los valores de resistencia obtenidos por código de color, para la conexión en paralelo.

#### Procedimiento

$$
\frac{1}{R_{eq}} = \frac{1}{R_1} + \frac{1}{R_2} + \frac{1}{R_3}
$$

Sustituyendo:

$$
\frac{1}{R_{eq}} = \frac{1}{25} + \frac{1}{45} + \frac{1}{53}
$$

$$
\frac{1}{R_{eq}} = 0,04000 + 0,02222 + 0,01887 = 0,08109
$$

$$
R_{eq} = \frac{1}{0,08109} = 12,332\ \Omega
$$

#### Resultado

$$
R_{eq,teo} = 12,332\ \Omega
$$

### 6. Calcule las corrientes en cada resistor.

#### Procedimiento

En paralelo, el voltaje debe ser el mismo en cada rama. Para el cálculo teórico se tomó como voltaje común el valor registrado en la primera rama:

$$
V = 1,67\ \text{V}
$$

Por Ley de Ohm:

$$
i_n = \frac{V}{R_n}
$$

Sustituyendo:

$$
i_1 = \frac{1,67}{25} = 0,06680\ \text{A}
$$

$$
i_2 = \frac{1,67}{45} = 0,03711\ \text{A}
$$

$$
i_3 = \frac{1,67}{53} = 0,03151\ \text{A}
$$

La corriente total teórica queda:

$$
i_{total} = 0,06680 + 0,03711 + 0,03151 = 0,13542\ \text{A}
$$

#### Resultados

| Resistor | Corriente teórica (A) | Corriente experimental (A) |
| -------- | --------------------: | -------------------------: |
| R1 | 0,06680 | 0,0916 |
| R2 | 0,03711 | 0,0675 |
| R3 | 0,03151 | 0,0605 |

### 7. Calcule el error porcentual entre los valores experimentales y los teóricos para Req, i1, i2, i3, usando la misma fórmula del inciso 4.

#### Procedimiento

$$
\%E = \frac{|V_{teórico} - V_{experimental}|}{V_{teórico}}\times 100\%
$$

Sustituyendo:

$$
E_{Req} = \frac{|12,332 - 12,33|}{12,332}\times 100\% = 0,02\%
$$

$$
E_{i1} = \frac{|0,06680 - 0,0916|}{0,06680}\times 100\% = 37,13\%
$$

$$
E_{i2} = \frac{|0,03711 - 0,0675|}{0,03711}\times 100\% = 81,89\%
$$

$$
E_{i3} = \frac{|0,03151 - 0,0605|}{0,03151}\times 100\% = 92,01\%
$$

#### Resultados

| Magnitud | Valor teórico | Valor experimental | Error porcentual |
| -------- | ------------: | -----------------: | ----------------: |
| Req | 12,332 Ω | 12,33 Ω | 0,02 % |
| i1 | 0,06680 A | 0,0916 A | 37,13 % |
| i2 | 0,03711 A | 0,0675 A | 81,89 % |
| i3 | 0,03151 A | 0,0605 A | 92,01 % |

Los errores altos en corriente indican que las mediciones de corriente no son consistentes con el voltaje común usado para el circuito paralelo. En una conexión paralela ideal, las tres ramas deben tener el mismo voltaje entre sus extremos.

---

### Leyes de Kirchhoff

Para el circuito de dos mallas se usó la siguiente convención:

- Corriente de la malla izquierda: \(I_x\), en sentido antihorario.
- Corriente de la malla derecha: \(I_y\), en sentido horario.
- Corriente de la rama central: \(I_z\), hacia abajo por \(R_c\).
- Relación de nodo: \(I_z = I_x + I_y\).
- Polaridades: \(R_a\) con \(+\) izquierda y \(-\) derecha; \(R_b\) con \(-\) izquierda y \(+\) derecha; \(R_c\) con \(+\) arriba y \(-\) abajo; \(R_d\) con \(-\) izquierda y \(+\) derecha; \(R_e\) con \(+\) izquierda y \(-\) derecha.

### 8. Usar los datos de voltajes de la Tabla 3 y el voltaje de la fuente para comprobar la ley de voltajes de Kirchhoff en las tres mallas del circuito.

#### Malla izquierda

La malla izquierda contiene \(V_1\), \(R_a\), \(R_c\) y \(R_d\). Tomando la fuente como elevación de potencial y las resistencias como caídas:

$$
V_1 - V_{Ra} - V_{Rc} - V_{Rd} = 0
$$

Sustituyendo:

$$
0,0836 - 0,0105 - 0,0184 - 0,0547 = 0,0000\ \text{V}
$$

El residuo experimental de la malla izquierda fue:

$$
\Delta V_{izq} = 0,0000\ \text{V}
$$

#### Malla derecha

La malla derecha contiene \(V_2\), \(R_b\), \(R_c\) y \(R_e\). Con la misma convención:

$$
V_2 - V_{Rb} - V_{Rc} - V_{Re} = 0
$$

Sustituyendo:

$$
0,0472 - 0,0171 - 0,0184 - 0,0117 = 0,0000\ \text{V}
$$

El residuo experimental de la malla derecha fue:

$$
\Delta V_{der} = 0,0000\ \text{V}
$$

#### Malla exterior

La malla exterior rodea el contorno del circuito y no pasa por \(R_c\). Al combinar las dos mallas internas, la rama central se cancela; por eso la malla exterior no es independiente. Una forma equivalente de verificarla es:

$$
(V_1 - V_2) - V_{Ra} - V_{Rd} + V_{Rb} + V_{Re} = 0
$$

Sustituyendo:

$$
(0,0836 - 0,0472) - 0,0105 - 0,0547 + 0,0171 + 0,0117 = 0,0000\ \text{V}
$$

El residuo experimental de la malla exterior fue:

$$
\Delta V_{ext} = 0,0000\ \text{V}
$$

Solo dos de las tres mallas son linealmente independientes porque la ecuación de la malla exterior se obtiene al combinar algebraicamente las ecuaciones de las dos mallas internas.

### 9. Comprobar la Ley de Corrientes de Kirchhoff para el nodo b haciendo uso de los datos de corrientes medidas.

#### Procedimiento

En el nodo \(b\), la corriente de la rama central debe ser igual a la suma de las corrientes de las dos mallas:

$$
I_z = I_x + I_y
$$

Con los datos experimentales:

$$
I_x \approx I_{Ra} = 0,00042\ \text{A}
$$

$$
I_y \approx I_{Rb} = 0,00038\ \text{A}
$$

$$
I_z \approx I_{Rc} = 0,00035\ \text{A}
$$

Sustituyendo:

$$
I_x + I_y = 0,00042 + 0,00038 = 0,00080\ \text{A}
$$

Comparando:

$$
I_z - (I_x + I_y) = 0,00035 - 0,00080 = -0,00045\ \text{A}
$$

#### Resultado

La diferencia experimental fue:

$$
0,00045\ \text{A} = 0,45\ \text{mA}
$$

Este resultado muestra una diferencia apreciable para corrientes tan pequeñas. La causa probable es la dificultad de medir corrientes del orden de microamperios o décimas de miliamperio, además de la resistencia interna del multímetro y variaciones de contacto al abrir las ramas del circuito.

### 10. Calcule las corrientes teóricas en el circuito, aplicando las Leyes de Kirchhoff en nodos y mallas y la convención de signos.

#### Definición de corrientes

Se definen:

$$
I_1 = I_x
$$

$$
I_2 = I_y
$$

$$
I_3 = I_z
$$

Por nodo:

$$
I_z = I_x + I_y
$$

#### Malla izquierda

$$
V_1 - I_xR_a - I_zR_c - I_xR_d = 0
$$

Sustituyendo \(I_z = I_x + I_y\):

$$
(R_a + R_c + R_d)I_x + R_cI_y = V_1
$$

Sustituyendo valores:

$$
(25 + 53 + 153)I_x + 53I_y = 0,0836
$$

$$
231I_x + 53I_y = 0,0836
$$

#### Malla derecha

$$
V_2 - I_yR_b - I_zR_c - I_yR_e = 0
$$

Sustituyendo \(I_z = I_x + I_y\):

$$
R_cI_x + (R_b + R_c + R_e)I_y = V_2
$$

Sustituyendo valores:

$$
53I_x + (45 + 53 + 31)I_y = 0,0472
$$

$$
53I_x + 129I_y = 0,0472
$$

#### Sistema de ecuaciones

$$
231I_x + 53I_y = 0,0836
$$

$$
53I_x + 129I_y = 0,0472
$$

Resolviendo por regla de Cramer, primero se calcula el determinante principal del sistema:

$$
\Delta =
\begin{vmatrix}
231 & 53 \\
53 & 129
\end{vmatrix}
=(231)(129)-(53)(53)
$$

$$
\Delta = 29799 - 2809 = 26990
$$

Para calcular \(I_x\), se reemplaza la primera columna por los términos independientes:

$$
\Delta I_x =
\begin{vmatrix}
0,0836 & 53 \\
0,0472 & 129
\end{vmatrix}
=(0,0836)(129)-(53)(0,0472)
$$

$$
\Delta I_x = 10,7844 - 2,5016 = 8,2828
$$

Por lo tanto:

$$
I_x = \frac{\Delta I_x}{\Delta} = \frac{8,2828}{26990} = 0,0003069\ \text{A}
$$

Para calcular \(I_y\), se reemplaza la segunda columna por los términos independientes:

$$
\Delta I_y =
\begin{vmatrix}
231 & 0,0836 \\
53 & 0,0472
\end{vmatrix}
=(231)(0,0472)-(53)(0,0836)
$$

$$
\Delta I_y = 10,9032 - 4,4308 = 6,4724
$$

Por lo tanto:

$$
I_y = \frac{\Delta I_y}{\Delta} = \frac{6,4724}{26990} = 0,0002398\ \text{A}
$$

Por la relación de nodo:

$$
I_z = I_x + I_y = 0,0003069 + 0,0002398 = 0,0005467\ \text{A}
$$

#### Comprobación de caídas teóricas

$$
V_{Ra} = I_xR_a = (0,0003069)(25) = 0,00767\ \text{V}
$$

$$
V_{Rd} = I_xR_d = (0,0003069)(153) = 0,04695\ \text{V}
$$

$$
V_{Rb} = I_yR_b = (0,0002398)(45) = 0,01079\ \text{V}
$$

$$
V_{Re} = I_yR_e = (0,0002398)(31) = 0,00743\ \text{V}
$$

$$
V_{Rc} = I_zR_c = (0,0005467)(53) = 0,02897\ \text{V}
$$

#### Resultados

| Corriente | Definición | Valor teórico |
| --------- | ---------- | ------------: |
| I1 | \(I_x\), malla izquierda antihoraria | 0,0003069 A |
| I2 | \(I_y\), malla derecha horaria | 0,0002398 A |
| I3 | \(I_z\), rama central hacia abajo | 0,0005467 A |

### 11. Calcular el error porcentual para las corrientes en el circuito, comparando las obtenidas de forma experimental con las calculadas de forma teórica.

#### Procedimiento

$$
\%E = \frac{|I_{teórica} - I_{experimental}|}{I_{teórica}}\times 100\%
$$

Sustituyendo:

$$
E_{I1} = \frac{|0,0003069 - 0,00042|}{0,0003069}\times 100\% = 36,86\%
$$

$$
E_{I2} = \frac{|0,0002398 - 0,00038|}{0,0002398}\times 100\% = 58,46\%
$$

$$
E_{I3} = \frac{|0,0005467 - 0,00035|}{0,0005467}\times 100\% = 35,98\%
$$

#### Resultados

| Corriente | Valor teórico (A) | Valor experimental (A) | Error porcentual |
| --------- | ----------------: | ---------------------: | ----------------: |
| I1 | 0,0003069 | 0,00042 | 36,86 % |
| I2 | 0,0002398 | 0,00038 | 58,46 % |
| I3 | 0,0005467 | 0,00035 | 35,98 % |

---

## Análisis de resultados

### 1. ¿Se cumple la Ley de Conservación de la Carga en cada nodo? ¿En qué nodo se encuentra la mayor diferencia? ¿A qué cree que se deba?

En el nodo analizado, la Ley de Corrientes de Kirchhoff no se verificó con la misma precisión que en un caso ideal. La corriente medida en la rama central fue 0,00035 A, mientras que la suma de las corrientes laterales fue 0,00080 A. La diferencia fue 0,00045 A.

Esta diferencia se encuentra en el nodo donde se unen las tres ramas. Puede deberse a la baja magnitud de las corrientes medidas, a la resistencia interna del multímetro, a falsos contactos en la protoboard y a errores al abrir el circuito para medir corriente en serie.

### 2. ¿Qué diferencias se encontraron entre las corrientes calculadas mediante las Leyes de Kirchhoff y las medidas con el multímetro? ¿Qué factores experimentales podrían explicar estas diferencias?

Las corrientes experimentales fueron mayores que las corrientes teóricas en las ramas laterales, mientras que la corriente central experimental fue menor que la corriente teórica. Los errores fueron 36,86 % para Ix, 58,46 % para Iy y 35,98 % para Iz.

Estas diferencias pueden explicarse por la dificultad de trabajar con voltajes y corrientes muy pequeñas, donde cualquier variación en el contacto eléctrico o en la escala del multímetro afecta de forma considerable el porcentaje de error.

### 3. Al aumentar el valor de una de las resistencias, ¿cómo se afecta la distribución de las corrientes en el circuito?

Al aumentar una resistencia, disminuye la corriente de la rama o malla donde se encuentra, porque para el mismo voltaje una mayor resistencia permite menor corriente.

En un circuito de dos mallas, ese cambio también afecta la rama central. Si aumenta una resistencia de la malla izquierda, disminuye \(I_x\) y cambia el valor de \(I_z\). Si aumenta una resistencia de la malla derecha, disminuye \(I_y\) y también se modifica la corriente central. Por eso las corrientes se redistribuyen para conservar carga en los nodos y energía en cada malla.

---

## Conclusiones

- En la conexión en serie, la corriente se mantuvo prácticamente constante y las caídas de voltaje fueron proporcionales al valor de cada resistencia.
- En la conexión en paralelo, la resistencia equivalente experimental coincidió muy bien con la resistencia equivalente teórica, aunque las corrientes medidas presentaron diferencias importantes respecto al voltaje común usado.
- En el circuito de dos mallas, las Leyes de Kirchhoff permitieron plantear el sistema de ecuaciones, pero las diferencias experimentales fueron altas debido a que las mediciones se realizaron con voltajes y corrientes muy pequeñas.
