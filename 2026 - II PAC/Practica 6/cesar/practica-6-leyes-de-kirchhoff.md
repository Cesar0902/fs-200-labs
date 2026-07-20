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
4. Se ajustó la fuente para suministrar aproximadamente 5 V al circuito.
5. Se conectó el multímetro en serie para medir la corriente total.
6. Se cambió el multímetro a modo voltímetro y se midió la caída de voltaje en cada resistor, conectándolo en paralelo.

### Resistores en paralelo

1. Se colocaron tres resistores en paralelo, uniendo sus terminales de entrada y de salida en nodos comunes.
2. Se midió la resistencia equivalente entre los dos nodos principales.
3. Se conectó la fuente de voltaje entre los nodos comunes y se ajustó a 5 V.
4. Se midió el voltaje común de las ramas.
5. Se midió la corriente en cada rama abriendo la conexión correspondiente y colocando el multímetro en serie.

### Circuito de dos mallas

1. Se montó el circuito de dos mallas indicado en el manual usando protoboard y cables de conexión.
2. Se ajustaron las fuentes DC a 12 V.
3. Se midieron las diferencias de potencial en cada resistencia con el multímetro en paralelo.
4. Se midieron las corrientes de cada resistencia abriendo la rama correspondiente y colocando el multímetro en serie.

---

## Registro de datos experimentales

> Nota: se usa coma decimal en las tablas finales para mantener el formato regional del informe.

### Tabla 1: Conexión en serie

| Resistor | R (Ω) | V (V) | I (A) |
| -------- | ----: | ----: | ----: |
| R1 | 27 | 0,55 | 0,0216 |
| R2 | 56 | 1,17 | 0,0216 |
| R3 | 150 | 3,19 | 0,0216 |
| Req | 240 | 4,91 | 0,0216 |

### Tabla 2: Conexión en paralelo

| Resistor | R (Ω) | V (V) | I (A) |
| -------- | ----: | ----: | ----: |
| R1 | 27 | 5,00 | 0,1784 |
| R2 | 56 | 5,00 | 0,0833 |
| R3 | 150 | 5,00 | 0,0314 |
| Req | 20 | 5,00 | 0,2931 |

### Tabla 3: Circuito de dos mallas

| Resistor | R (Ω) | V (V) | I (A) |
| -------- | ----: | ----: | ----: |
| Ra | 27 | 4,38 | 0,1642 |
| Rb | 150 | 4,93 | 0,0337 |
| Rc | 27 | 5,13 | 0,1986 |
| Rd | 15 | 2,36 | 0,1635 |
| Re | 56 | 1,83 | 0,0334 |

Fuentes del circuito de Kirchhoff:

$$
V_1 = 12\ \text{V}, \qquad V_2 = 12\ \text{V}
$$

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
R_{eq} = 27\ \Omega + 56\ \Omega + 150\ \Omega = 233\ \Omega
$$

#### Resultado

$$
R_{eq,teo} = 233\ \Omega
$$

### 2. Calcule la corriente total en este circuito de forma teórica aplicando la Ley de Ohm.

#### Procedimiento

Para la conexión en serie se tomó el voltaje de fuente como:

$$
V = 5\ \text{V}
$$

Por Ley de Ohm:

$$
i_{total} = \frac{V}{R_{eq}}
$$

Sustituyendo:

$$
i_{total} = \frac{5}{233} = 0,02146\ \text{A}
$$

#### Resultado

$$
i_{total,teo} = 0,02146\ \text{A}
$$

### 3. Calcule los voltajes en cada resistor.

#### Procedimiento

En serie, la corriente es la misma en todos los resistores:

$$
V_n = i_{total}R_n
$$

Sustituyendo:

$$
V_1 = (0,02146)(27) = 0,579\ \text{V}
$$

$$
V_2 = (0,02146)(56) = 1,202\ \text{V}
$$

$$
V_3 = (0,02146)(150) = 3,219\ \text{V}
$$

#### Resultados

| Resistor | V teórico (V) | V experimental (V) |
| -------- | ------------: | -----------------: |
| R1 | 0,579 | 0,55 |
| R2 | 1,202 | 1,17 |
| R3 | 3,219 | 3,19 |

### 4. Calcule el error porcentual entre los valores experimentales y los teóricos para Req, V1, V2, V3 e itotal.

#### Procedimiento

$$
\%E = \frac{|V_{teórico} - V_{experimental}|}{V_{teórico}}\times 100\%
$$

Sustituyendo:

$$
E_{Req} = \frac{|233 - 240|}{233}\times 100\% = 3,00\%
$$

$$
E_{i total} = \frac{|0,02146 - 0,0216|}{0,02146}\times 100\% = 0,66\%
$$

$$
E_{V1} = \frac{|0,579 - 0,55|}{0,579}\times 100\% = 5,07\%
$$

$$
E_{V2} = \frac{|1,202 - 1,17|}{1,202}\times 100\% = 2,64\%
$$

$$
E_{V3} = \frac{|3,219 - 3,19|}{3,219}\times 100\% = 0,90\%
$$

#### Resultados

| Magnitud | Valor teórico | Valor experimental | Error porcentual |
| -------- | ------------: | -----------------: | ----------------: |
| Req | 233 Ω | 240 Ω | 3,00 % |
| itotal | 0,02146 A | 0,0216 A | 0,66 % |
| V1 | 0,579 V | 0,55 V | 5,07 % |
| V2 | 1,202 V | 1,17 V | 2,64 % |
| V3 | 3,219 V | 3,19 V | 0,90 % |

---

### Resistores en paralelo

### 5. Calcule la resistencia equivalente de forma teórica aplicando la ecuación 2 y utilizando los valores de resistencia obtenidos por código de color, para la conexión en paralelo.

#### Procedimiento

$$
\frac{1}{R_{eq}} = \frac{1}{R_1} + \frac{1}{R_2} + \frac{1}{R_3}
$$

Sustituyendo:

$$
\frac{1}{R_{eq}} = \frac{1}{27} + \frac{1}{56} + \frac{1}{150}
$$

$$
\frac{1}{R_{eq}} = 0,03704 + 0,01786 + 0,00667 = 0,06156
$$

$$
R_{eq} = \frac{1}{0,06156} = 16,244\ \Omega
$$

#### Resultado

$$
R_{eq,teo} = 16,244\ \Omega
$$

### 6. Calcule las corrientes en cada resistor.

#### Procedimiento

En paralelo, el voltaje es el mismo en cada rama:

$$
V = 5\ \text{V}
$$

Por Ley de Ohm:

$$
i_n = \frac{V}{R_n}
$$

Sustituyendo:

$$
i_1 = \frac{5}{27} = 0,18519\ \text{A}
$$

$$
i_2 = \frac{5}{56} = 0,08929\ \text{A}
$$

$$
i_3 = \frac{5}{150} = 0,03333\ \text{A}
$$

La corriente total teórica queda:

$$
i_{total} = 0,18519 + 0,08929 + 0,03333 = 0,30780\ \text{A}
$$

#### Resultados

| Resistor | Corriente teórica (A) | Corriente experimental (A) |
| -------- | --------------------: | -------------------------: |
| R1 | 0,18519 | 0,1784 |
| R2 | 0,08929 | 0,0833 |
| R3 | 0,03333 | 0,0314 |

### 7. Calcule el error porcentual entre los valores experimentales y los teóricos para Req, i1, i2, i3, usando la misma fórmula del inciso 4.

#### Procedimiento

$$
\%E = \frac{|V_{teórico} - V_{experimental}|}{V_{teórico}}\times 100\%
$$

Sustituyendo:

$$
E_{Req} = \frac{|16,244 - 20|}{16,244}\times 100\% = 23,12\%
$$

$$
E_{i1} = \frac{|0,18519 - 0,1784|}{0,18519}\times 100\% = 3,66\%
$$

$$
E_{i2} = \frac{|0,08929 - 0,0833|}{0,08929}\times 100\% = 6,70\%
$$

$$
E_{i3} = \frac{|0,03333 - 0,0314|}{0,03333}\times 100\% = 5,80\%
$$

#### Resultados

| Magnitud | Valor teórico | Valor experimental | Error porcentual |
| -------- | ------------: | -----------------: | ----------------: |
| Req | 16,244 Ω | 20 Ω | 23,12 % |
| i1 | 0,18519 A | 0,1784 A | 3,66 % |
| i2 | 0,08929 A | 0,0833 A | 6,70 % |
| i3 | 0,03333 A | 0,0314 A | 5,80 % |

---

### Leyes de Kirchhoff

Para el circuito de dos mallas se usó la convención indicada en el montaje del usuario:

- Corriente de la malla izquierda: \(I_x\), en sentido antihorario.
- Corriente de la malla derecha: \(I_y\), en sentido horario.
- Corriente de la rama central: \(I_z\), hacia abajo por \(R_c\).
- Relación de nodo: \(I_z = I_x + I_y\).
- Polaridades: \(R_a\) con \(+\) izquierda y \(-\) derecha; \(R_b\) con \(-\) izquierda y \(+\) derecha; \(R_c\) con \(+\) arriba y \(-\) abajo; \(R_d\) con \(-\) izquierda y \(+\) derecha; \(R_e\) con \(+\) izquierda y \(-\) derecha.

Como la extracción del PDF no muestra con suficiente claridad la polaridad gráfica de las fuentes, se toma la convención de que cada fuente de 12 V entrega energía a su malla correspondiente. Con esta convención, las caídas resistivas de cada malla se comparan contra 12 V y el sentido positivo de \(I_z\) es hacia abajo por \(R_c\).

### 8. Usar los datos de voltajes de la Tabla 3 y el voltaje de la fuente para comprobar la ley de voltajes de Kirchhoff en las tres mallas del circuito.

#### Malla izquierda

La malla izquierda contiene \(V_1\), \(R_a\), \(R_c\) y \(R_d\). Tomando la fuente como elevación de potencial y las resistencias como caídas:

$$
V_1 - V_{Ra} - V_{Rc} - V_{Rd} = 0
$$

Sustituyendo:

$$
12 - 4,38 - 5,13 - 2,36 = 0,13\ \text{V}
$$

El residuo experimental de la malla izquierda fue:

$$
\Delta V_{izq} = 0,13\ \text{V}
$$

#### Malla derecha

La malla derecha contiene \(V_2\), \(R_b\), \(R_c\) y \(R_e\). Con la misma convención:

$$
V_2 - V_{Rb} - V_{Rc} - V_{Re} = 0
$$

Sustituyendo:

$$
12 - 4,93 - 5,13 - 1,83 = 0,11\ \text{V}
$$

El residuo experimental de la malla derecha fue:

$$
\Delta V_{der} = 0,11\ \text{V}
$$

#### Malla exterior

La malla exterior rodea el contorno del circuito y no pasa por \(R_c\). Al combinar las dos mallas internas, la rama central se cancela; por eso la malla exterior no es independiente. Una forma equivalente de verificarla es:

$$
(V_1 - V_2) - V_{Ra} - V_{Rd} + V_{Rb} + V_{Re} = 0
$$

Sustituyendo:

$$
(12 - 12) - 4,38 - 2,36 + 4,93 + 1,83 = 0,02\ \text{V}
$$

El residuo experimental de la malla exterior fue:

$$
\Delta V_{ext} = 0,02\ \text{V}
$$

Solo dos de las tres mallas son linealmente independientes porque la ecuación de la malla exterior se obtiene al combinar algebraicamente las ecuaciones de las dos mallas internas. Es decir, no agrega una condición física nueva; solo reescribe la conservación de energía en el contorno externo.

### 9. Comprobar la Ley de Corrientes de Kirchhoff para el nodo b haciendo uso de los datos de corrientes medidas.

#### Procedimiento

En el nodo \(b\), la corriente de la rama central debe ser igual a la suma de las corrientes de las dos mallas:

$$
I_z = I_x + I_y
$$

Con los datos experimentales:

$$
I_x \approx I_{Ra} = 0,1642\ \text{A}
$$

$$
I_y \approx I_{Rb} = 0,0337\ \text{A}
$$

$$
I_z \approx I_{Rc} = 0,1986\ \text{A}
$$

Sustituyendo:

$$
I_x + I_y = 0,1642 + 0,0337 = 0,1979\ \text{A}
$$

Comparando:

$$
I_z - (I_x + I_y) = 0,1986 - 0,1979 = 0,0007\ \text{A}
$$

#### Resultado

La Ley de Corrientes de Kirchhoff se cumple con una diferencia experimental de:

$$
0,0007\ \text{A} = 0,7\ \text{mA}
$$

Esta diferencia es pequeña y puede atribuirse a tolerancias de resistencias, resistencia interna del multímetro, variaciones de contacto en la protoboard y al hecho de que para medir corriente se debe abrir la rama del circuito.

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

La malla izquierda contiene \(R_a\), \(R_d\) y la rama central \(R_c\):

$$
V_1 - I_xR_a - I_zR_c - I_xR_d = 0
$$

Sustituyendo \(I_z = I_x + I_y\):

$$
V_1 - I_xR_a - (I_x + I_y)R_c - I_xR_d = 0
$$

Agrupando:

$$
(R_a + R_c + R_d)I_x + R_cI_y = V_1
$$

Sustituyendo valores:

$$
(27 + 27 + 15)I_x + 27I_y = 12
$$

$$
69I_x + 27I_y = 12
$$

#### Malla derecha

La malla derecha contiene \(R_b\), \(R_e\) y la misma rama central \(R_c\):

$$
V_2 - I_yR_b - I_zR_c - I_yR_e = 0
$$

Sustituyendo \(I_z = I_x + I_y\):

$$
V_2 - I_yR_b - (I_x + I_y)R_c - I_yR_e = 0
$$

Agrupando:

$$
R_cI_x + (R_b + R_c + R_e)I_y = V_2
$$

Sustituyendo valores:

$$
27I_x + (150 + 27 + 56)I_y = 12
$$

$$
27I_x + 233I_y = 12
$$

#### Sistema de ecuaciones

$$
69I_x + 27I_y = 12
$$

$$
27I_x + 233I_y = 12
$$

Resolviendo:

$$
I_x = 0,16106\ \text{A}
$$

$$
I_y = 0,03284\ \text{A}
$$

Por la relación de nodo:

$$
I_z = I_x + I_y = 0,16106 + 0,03284 = 0,19390\ \text{A}
$$

#### Comprobación de caídas teóricas

$$
V_{Ra} = I_xR_a = (0,16106)(27) = 4,349\ \text{V}
$$

$$
V_{Rd} = I_xR_d = (0,16106)(15) = 2,416\ \text{V}
$$

$$
V_{Rb} = I_yR_b = (0,03284)(150) = 4,926\ \text{V}
$$

$$
V_{Re} = I_yR_e = (0,03284)(56) = 1,839\ \text{V}
$$

$$
V_{Rc} = I_zR_c = (0,19390)(27) = 5,235\ \text{V}
$$

#### Resultados

| Corriente | Definición | Valor teórico |
| --------- | ---------- | ------------: |
| I1 | \(I_x\), malla izquierda antihoraria | 0,16106 A |
| I2 | \(I_y\), malla derecha horaria | 0,03284 A |
| I3 | \(I_z\), rama central hacia abajo | 0,19390 A |

### 11. Calcular el error porcentual para las corrientes en el circuito, comparando las obtenidas de forma experimental con las calculadas de forma teórica.

#### Procedimiento

$$
\%E = \frac{|I_{teórica} - I_{experimental}|}{I_{teórica}}\times 100\%
$$

Sustituyendo:

$$
E_{I1} = \frac{|0,16106 - 0,1642|}{0,16106}\times 100\% = 1,95\%
$$

$$
E_{I2} = \frac{|0,03284 - 0,0337|}{0,03284}\times 100\% = 2,62\%
$$

$$
E_{I3} = \frac{|0,19390 - 0,1986|}{0,19390}\times 100\% = 2,42\%
$$

#### Resultados

| Corriente | Valor teórico (A) | Valor experimental (A) | Error porcentual |
| --------- | ----------------: | ---------------------: | ----------------: |
| I1 | 0,16106 | 0,1642 | 1,95 % |
| I2 | 0,03284 | 0,0337 | 2,62 % |
| I3 | 0,19390 | 0,1986 | 2,42 % |

---

## Análisis de resultados

### 1. ¿Se cumple la Ley de Conservación de la Carga en cada nodo? ¿En qué nodo se encuentra la mayor diferencia? ¿A qué cree que se deba?

Sí, la Ley de Conservación de la Carga se cumple de forma aceptable. En el nodo \(b\), la corriente medida en la rama central fue \(0,1986\ \text{A}\), mientras que la suma de las corrientes de las ramas laterales fue \(0,1979\ \text{A}\). La diferencia fue de apenas \(0,0007\ \text{A}\), equivalente a \(0,7\ \text{mA}\).

La mayor diferencia se observa en el nodo donde se unen las tres ramas, porque allí se acumulan los efectos de varias mediciones: la corriente de la rama izquierda, la corriente de la rama derecha y la corriente de la rama central. Además, medir corriente exige abrir el circuito e insertar el multímetro en serie; ese proceso puede cambiar ligeramente la resistencia total de la rama por la resistencia interna del instrumento, los cables, los puntos de contacto y la presión de conexión en la protoboard.

### 2. ¿Qué diferencias se encontraron entre las corrientes calculadas mediante las Leyes de Kirchhoff y las medidas con el multímetro? ¿Qué factores experimentales podrían explicar estas diferencias?

Las corrientes experimentales fueron cercanas a las teóricas: para \(I_x\) el error fue \(1,95\%\), para \(I_y\) fue \(2,62\%\) y para \(I_z\) fue \(2,42\%\). Esto indica que el modelo de Kirchhoff describe bien el circuito real, pero no de manera perfecta porque el circuito físico no está formado por componentes ideales.

Las diferencias pueden explicarse por la tolerancia de las resistencias de carbón, la resistencia interna de las fuentes, pequeñas pérdidas en conectores y cables, y la resistencia interna del amperímetro. También influye que el voltaje real debe comprobarse en las terminales de las resistencias y no solo en la fuente, porque una caída interna en la fuente o un mal contacto puede hacer que el voltaje efectivo del circuito sea levemente distinto. En el circuito de dos mallas, la rama central \(R_c\) es especialmente importante porque por ella circula \(I_z = I_x + I_y\); por eso cualquier variación en sus conexiones afecta simultáneamente a ambas mallas.

### 3. Al aumentar el valor de una de las resistencias, ¿cómo se afecta la distribución de las corrientes en el circuito?

Al aumentar una resistencia, la corriente de la rama o malla asociada tiende a disminuir porque, para un mismo voltaje de fuente, la Ley de Ohm exige una menor corriente cuando aumenta \(R\). En una red de dos mallas, el efecto no queda aislado en una sola rama: también cambia la corriente de la rama central porque \(I_z\) depende de la suma \(I_x + I_y\).

Por ejemplo, si aumentara \(R_b\) o \(R_e\), la corriente \(I_y\) de la malla derecha disminuiría. Entonces la contribución de esa malla a \(I_z\) también bajaría y la caída de voltaje en \(R_c\) se modificaría. Como \(R_c\) pertenece a las dos ecuaciones de malla, ese cambio redistribuye los voltajes y puede alterar también la corriente de la malla izquierda. Esta redistribución es justamente lo que muestran las Leyes de Kirchhoff: las corrientes se ajustan para conservar carga en los nodos y energía en cada trayectoria cerrada.

---

## Conclusiones

- En serie, la corriente se mantuvo prácticamente constante y el voltaje se distribuyó según el valor de cada resistencia.
- En paralelo, el voltaje fue común en las ramas y la corriente mayor pasó por la resistencia menor.
- En el circuito de dos mallas, Kirchhoff permitió predecir la corriente central como suma de las corrientes laterales con errores menores al 3 %.
