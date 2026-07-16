# Práctica #5 — Ley de Ohm

**Universidad Nacional Autónoma de Honduras**  
**Departamento de Física | UNAH-CORTÉS**  
**FS200**

---

## Objetivos

1. Verificar la ley de Ohm e investigar los factores de los cuales depende la resistencia de un conductor metálico.
2. Calcular de forma experimental el valor de resistividad para distintos materiales y comparar estos valores con los teóricos ya establecidos.
3. Interpretar los gráficos de voltaje en función de corriente y de resistencia en función de longitud para los distintos conductores.

## Aparatos y materiales

- Tornillo micrométrico.
- Fuente regulable de voltaje.
- Voltímetro.
- Amperímetro.
- Multímetro.
- Tablero de resistencias con alambres de: nicromo, constantan, chromel y cobre.

## Marco teórico

Para un conductor de longitud \(\ell\), sección transversal uniforme \(A\) y corriente \(I\), la densidad de corriente se define como:

$$
J = \frac{I}{A}
$$

En materiales óhmicos, la densidad de corriente es proporcional al campo eléctrico:

$$
J = \sigma E
$$

La resistividad \(\rho\) es el recíproco de la conductividad:

$$
\rho = \frac{1}{\sigma}
$$

Si se aplica una diferencia de potencial \(\Delta V\) entre los extremos del conductor:

$$
\Delta V = E\ell
$$

Al combinar las relaciones anteriores:

$$
\Delta V = \left(\frac{\rho \ell}{A}\right)I
$$

La resistencia del conductor es:

$$
R = \frac{\rho \ell}{A}
$$

Por tanto, la ley de Ohm se expresa como:

$$
\Delta V = IR
$$

Para un conductor circular, el área de sección transversal es:

$$
A = \frac{\pi D^2}{4}
$$

---

## Procedimiento experimental

### Variación de la corriente manteniendo constante la resistencia

1. Armar el circuito con la fuente de voltaje en serie con la resistencia.
2. Conectar el amperímetro en serie para medir la corriente.
3. Conectar el voltímetro en paralelo con el conductor.
4. Ajustar la corriente desde \(0,1\ \text{A}\) hasta \(0,5\ \text{A}\), aumentando de \(0,1\ \text{A}\) en \(0,1\ \text{A}\).
5. Registrar el voltaje para cada corriente y repetir para cada material.

### Variación de potencial a lo largo de un alambre de resistencia

1. Conectar el conductor a la fuente con el amperímetro en serie.
2. Mantener constante la corriente en \(0,5\ \text{A}\).
3. Medir el voltaje para longitudes de \(0,20\ \text{m}\), \(0,40\ \text{m}\), \(0,60\ \text{m}\), \(0,80\ \text{m}\) y \(1,00\ \text{m}\).
4. Repetir para nicromo, constantan y chromel.
5. Para cobre, medir el voltaje cada \(2,0\ \text{m}\) hasta \(10,0\ \text{m}\).

---

## Registro de datos experimentales

> Nota para Excel: las tablas usan coma decimal porque la configuración regional usada reconoce `0,133` como número y puede tratar `0.133` como texto.

### Tabla 1: Medición de voltajes con longitud constante

> Nota experimental: para el cobre se trabajó con \(L = 10\ \text{m}\).

| Material | 0,1 A | 0,2 A | 0,3 A | 0,4 A | 0,5 A |
| -------- | ----: | ----: | ----: | ----: | ----: |
| Nicromo | 2,190 V | 4,330 V | 6,520 V | 8,770 V | 11,190 V |
| Constantan | 1,020 V | 2,050 V | 3,090 V | 4,170 V | 5,280 V |
| Chromel | 0,133 V | 0,266 V | 0,405 V | 0,536 V | 0,674 V |
| Cobre | 0,177 V | 0,358 V | 0,536 V | 0,720 V | 0,906 V |

### Tabla 2: Medición de voltajes con longitud variable

Corriente constante:

$$
I = 0,5\ \text{A}
$$

| Conductor | 0,20 m | 0,40 m | 0,60 m | 0,80 m | 1,00 m |
| --------- | -----: | -----: | -----: | -----: | -----: |
| Nicromo | 2,310 V | 4,460 V | 6,600 V | 8,840 V | 11,210 V |
| Constantan | 1,100 V | 2,100 V | 3,090 V | 4,070 V | 5,200 V |
| Chromel | 0,170 V | 0,290 V | 0,419 V | 0,560 V | 0,695 V |

### Tabla 3: Medición de voltajes para cobre

Corriente constante:

$$
I = 0,5\ \text{A}
$$

| Longitud (m) | Voltaje (V) |
| -----------: | ----------: |
| 2,0 | 0,201 |
| 4,0 | 0,375 |
| 6,0 | 0,550 |
| 8,0 | 0,726 |
| 10,0 | 0,907 |

### Tabla 4: Diámetros de conductores

| Material | Diámetro D (mm) | Diámetro D (m) | Área A (m²) |
| -------- | ------------------: | -----------------: | --------------: |
| Nicromo | 0,26 | 0,00026 | 5,309e-8 |
| Constantan | 0,26 | 0,00026 | 5,309e-8 |
| Chromel | 0,83 | 0,00083 | 5,411e-7 |
| Cobre | 0,39 | 0,00039 | 1,195e-7 |

---

## Cálculos y análisis de resultados

### Variación del voltaje en función de la corriente

### 1. Utilizando los datos de la Tabla 1, genere una gráfica en Excel que muestre la variación de los Voltajes vs. Corrientes para los materiales Nicromo, Constantan y Chromel. Incluir las tres curvas en el mismo gráfico, utilizando colores diferentes para cada material. Además, etiquete cada curva con el nombre correspondiente para facilitar su identificación.

#### Procedimiento

Para esta gráfica se colocan las corrientes en el eje horizontal y los voltajes medidos en el eje vertical. No se genera la gráfica real en Excel; se deja la tabla lista para graficar.

| Corriente I (A) | Nicromo V (V) | Constantan V (V) | Chromel V (V) |
| ------------------: | ----------------: | -------------------: | ----------------: |
| 0,1 | 2,190 | 1,020 | 0,133 |
| 0,2 | 4,330 | 2,050 | 0,266 |
| 0,3 | 6,520 | 3,090 | 0,405 |
| 0,4 | 8,770 | 4,170 | 0,536 |
| 0,5 | 11,190 | 5,280 | 0,674 |
#### Configuración de la gráfica

- Eje X: corriente \(I\) en amperios.
- Eje Y: voltaje \(V\) en voltios.
- Series: Nicromo, Constantan y Chromel.
- Tipo de gráfica: dispersión XY.

### 2. Usando los datos de la Tabla 1, cree una gráfica que muestre la relación entre los Voltajes y las Corrientes para el material Cobre. Asegúrese de que la curva refleje adecuadamente la variación de estos parámetros.

#### Procedimiento

Para cobre se usa la misma relación `V` contra `I`. La longitud usada para cobre fue `L = 10 m`.

| Corriente I (A) | Cobre V (V) |
| ------------------: | --------------: |
| 0,1 | 0,177 |
| 0,2 | 0,358 |
| 0,3 | 0,536 |
| 0,4 | 0,720 |
| 0,5 | 0,906 |

#### Configuración de la gráfica

- Eje X: corriente \(I\) en amperios.
- Eje Y: voltaje \(V\) en voltios.
- Serie: Cobre.
- Tipo de gráfica: dispersión XY.

### 3. Si el gráfico obtenido es lineal, calcule la pendiente `B` para cada curva utilizando el método de regresión lineal. Exprese el resultado en la forma `B = <B> ± δB`, donde `<B>` es el valor de la pendiente y `δB` es el error asociado al parámetro. Recuerde aplicar un ajuste de la forma `Y = Bx`, sin intercepto.

#### Procedimiento

Se aplicó el modelo sin intercepto:

$$
Y = Bx
$$

Para este caso:

$$
\begin{aligned}
x &= I \\
Y &= V \\
B = R
\end{aligned}
$$

La pendiente se calcula con:

$$
B = \frac{\sum x_i y_i}{\sum x_i^2}
$$

El error asociado se calcula con:

$$
\sigma_y = \sqrt{\frac{1}{N - 1}\sum (y_i - Y_i)^2}
$$

$$
\sigma_B = \frac{\sigma_y}{\sqrt{\sum x_i^2}}
$$

Sustituyendo para cada conductor:

$$
B_{nicromo} = \frac{(0,1)(2,190)+(0,2)(4,330)+(0,3)(6,520)+(0,4)(8,770)+(0,5)(11,190)}{(0,1)^2+(0,2)^2+(0,3)^2+(0,4)^2+(0,5)^2} = 22,080\ \Omega
$$

$$
B_{constantan} = \frac{(0,1)(1,020)+(0,2)(2,050)+(0,3)(3,090)+(0,4)(4,170)+(0,5)(5,280)}{(0,1)^2+(0,2)^2+(0,3)^2+(0,4)^2+(0,5)^2} = 10,449\ \Omega
$$

$$
B_{chromel} = \frac{(0,1)(0,133)+(0,2)(0,266)+(0,3)(0,405)+(0,4)(0,536)+(0,5)(0,674)}{(0,1)^2+(0,2)^2+(0,3)^2+(0,4)^2+(0,5)^2} = 1,344\ \Omega
$$

$$
B_{cobre} = \frac{(0,1)(0,177)+(0,2)(0,358)+(0,3)(0,536)+(0,4)(0,720)+(0,5)(0,906)}{(0,1)^2+(0,2)^2+(0,3)^2+(0,4)^2+(0,5)^2} = 1,802\ \Omega
$$

#### Resultados

| Material | B = R (Ω) | δB (Ω) | Resultado |
| -------- | --------: | -----: | --------- |
| Nicromo | 22,080 | 0,143 | B = 22,080 ± 0,143 Ω |
| Constantan | 10,449 | 0,058 | B = 10,449 ± 0,058 Ω |
| Chromel | 1,344 | 0,003 | B = 1,344 ± 0,003 Ω |
| Cobre | 1,802 | 0,005 | B = 1,802 ± 0,005 Ω |

### 4. Interprete el significado físico de esta curva. ¿Qué representa la pendiente `B`? ¿Por qué es físicamente apropiado un modelo sin intercepto (`Y = Bx`) para describir la relación entre voltaje y corriente en un conductor óhmico?

#### Desarrollo

La curva representa la relación entre voltaje y corriente. Para un conductor óhmico:

$$
V = IR
$$

Comparando con:

$$
Y = Bx
$$

se obtiene:

$$
B = R
$$

La pendiente \(B\) representa la resistencia eléctrica del conductor. El modelo sin intercepto es apropiado porque si no hay corriente, idealmente no debe existir caída de voltaje en el conductor.

---

## Variación de la resistencia en función de la longitud

### 5. Usar los voltajes y corrientes anotados en la Tabla 2 y Tabla 3 para calcular las resistencias respectivas de los diferentes alambres en cada longitud, despejando `R` de la ecuación (5).

#### Procedimiento

De la ley de Ohm:

$$
V = IR
$$

Despejando:

$$
R = \frac{V}{I}
$$

Como la corriente fue constante:

$$
I = 0,5\ \text{A}
$$

Sustituyendo para la primera longitud de cada conductor:

$$
R_{nicromo} = \frac{2,310}{0,5} = 4,620\ \Omega
$$

$$
R_{constantan} = \frac{1,100}{0,5} = 2,200\ \Omega
$$

$$
R_{chromel} = \frac{0,170}{0,5} = 0,340\ \Omega
$$

$$
R_{cobre} = \frac{0,201}{0,5} = 0,402\ \Omega
$$

#### Resistencias para Nicromo, Constantan y Chromel

| Longitud ℓ (m) | Nicromo R (Ω) | Constantan R (Ω) | Chromel R (Ω) |
| --------------------: | ----------------: | -------------------: | ----------------: |
| 0,20 | 4,620 | 2,200 | 0,340 |
| 0,40 | 8,920 | 4,200 | 0,580 |
| 0,60 | 13,200 | 6,180 | 0,838 |
| 0,80 | 17,680 | 8,140 | 1,120 |
| 1,00 | 22,420 | 10,400 | 1,390 |

#### Resistencias para Cobre

| Longitud ℓ (m) | Voltaje V (V) | Cobre R (Ω) |
| --------------------: | ----------------: | --------------: |
| 2,0 | 0,201 | 0,402 |
| 4,0 | 0,375 | 0,750 |
| 6,0 | 0,550 | 1,100 |
| 8,0 | 0,726 | 1,452 |
| 10,0 | 0,907 | 1,814 |

### 6. Genere una gráfica que muestre la relación entre la Resistencia y la Longitud, utilizando los datos obtenidos en el inciso anterior para los materiales Nicromo, Constantan y Chromel. Incluya las tres curvas en el mismo gráfico con colores distintos y etiquete cada una con el nombre del material.

#### Procedimiento

Para graficar en Excel:

| Longitud ℓ (m) | Nicromo R (Ω) | Constantan R (Ω) | Chromel R (Ω) |
| --------------------: | ----------------: | -------------------: | ----------------: |
| 0,20 | 4,620 | 2,200 | 0,340 |
| 0,40 | 8,920 | 4,200 | 0,580 |
| 0,60 | 13,200 | 6,180 | 0,838 |
| 0,80 | 17,680 | 8,140 | 1,120 |
| 1,00 | 22,420 | 10,400 | 1,390 |

#### Configuración de la gráfica

- Eje X: longitud \(\ell\) en metros.
- Eje Y: resistencia \(R\) en ohmios.
- Series: Nicromo, Constantan y Chromel.
- Tipo de gráfica: dispersión XY.

### 7. Genere una gráfica que muestre la relación entre la Resistencia y la Longitud utilizando los datos obtenidos en el inciso anterior para el material Cobre.

#### Procedimiento

Para graficar en Excel:

| Longitud ℓ (m) | Cobre R (Ω) |
| -------------: | ----------: |
|            2,0 |       0,402 |
|            4,0 |       0,750 |
|            6,0 |       1,100 |
|            8,0 |       1,452 |
|           10,0 |       1,814 |

#### Configuración de la gráfica

- Eje X: longitud \(\ell\) en metros.
- Eje Y: resistencia \(R\) en ohmios.
- Serie: Cobre.
- Tipo de gráfica: dispersión XY.

### 8. Interprete el significado físico de esta curva. ¿Qué representa la pendiente de la recta `R` vs. `ℓ`? ¿Por qué es apropiado un modelo sin intercepto para este sistema?

#### Desarrollo

La resistencia de un conductor uniforme está dada por:

$$
R = \frac{\rho \ell}{A}
$$

Comparando con una recta sin intercepto:

$$
R = m\ell
$$

se obtiene:

$$
m = \frac{\rho}{A}
$$

La pendiente representa la resistencia por unidad de longitud. El modelo sin intercepto es apropiado porque si la longitud del conductor tiende a cero, la resistencia del tramo también debe tender a cero.

### 9. Calcule la pendiente de cada uno de los gráficos anteriores para un modelo sin intercepto, usando las fórmulas del inciso 3.

#### Procedimiento

Para el gráfico \(R\) vs. \(\ell\):

$$
R = m\ell
$$

La pendiente se calcula con:

$$
m = \frac{\sum \ell_i R_i}{\sum \ell_i^2}
$$

Y su incertidumbre:

$$
\sigma_m = \frac{\sigma_R}{\sqrt{\sum \ell_i^2}}
$$

Sustituyendo para cada conductor:

$$
m_{nicromo} = \frac{(0,20)(4,620)+(0,40)(8,920)+(0,60)(13,200)+(0,80)(17,680)+(1,00)(22,420)}{(0,20)^2+(0,40)^2+(0,60)^2+(0,80)^2+(1,00)^2} = 22,262\ \Omega/\text{m}
$$

$$
m_{constantan} = \frac{(0,20)(2,200)+(0,40)(4,200)+(0,60)(6,180)+(0,80)(8,140)+(1,00)(10,400)}{(0,20)^2+(0,40)^2+(0,60)^2+(0,80)^2+(1,00)^2} = 10,336\ \Omega/\text{m}
$$

$$
m_{chromel} = \frac{(0,20)(0,340)+(0,40)(0,580)+(0,60)(0,838)+(0,80)(1,120)+(1,00)(1,390)}{(0,20)^2+(0,40)^2+(0,60)^2+(0,80)^2+(1,00)^2} = 1,404\ \Omega/\text{m}
$$

$$
m_{cobre} = \frac{(2,0)(0,402)+(4,0)(0,750)+(6,0)(1,100)+(8,0)(1,452)+(10,0)(1,814)}{(2,0)^2+(4,0)^2+(6,0)^2+(8,0)^2+(10,0)^2} = 0,1825\ \Omega/\text{m}
$$

#### Resultados

| Material | m (Ω/m) | δm (Ω/m) | Resultado |
| -------- | ----------: | -----------------: | --------- |
| Nicromo | 22,262 | 0,104 | m = 22,262 ± 0,104 Ω/m |
| Constantan | 10,336 | 0,070 | m = 10,336 ± 0,070 Ω/m |
| Chromel | 1,404 | 0,022 | m = 1,404 ± 0,022 Ω/m |
| Cobre | 0,1825 | 0,0015 | m = 0,1825 ± 0,0015 Ω/m |

### 10. Del valor obtenido de la pendiente calcule los distintos valores de resistividad de forma experimental para cada conductor. Apóyese en la ecuación (6) para calcular el área de sección transversal de cada conductor y en la ecuación (4) para despejar `ρ`. Exprese cada valor de la forma: `ρ = <ρ> ± δρ`.

#### Procedimiento

De la relación:

$$
R = \frac{\rho \ell}{A}
$$

como \(m = \rho/A\), entonces:

$$
\rho = mA
$$

La incertidumbre se calculó con:

$$
\delta \rho = A\delta m
$$

Sustituyendo para cada conductor:

$$
\rho_{nicromo} = (22,262)(5,309\times 10^{-8}) = 1,182\times 10^{-6}\ \Omega\cdot\text{m}
$$

$$
\rho_{constantan} = (10,336)(5,309\times 10^{-8}) = 5,488\times 10^{-7}\ \Omega\cdot\text{m}
$$

$$
\rho_{chromel} = (1,404)(5,411\times 10^{-7}) = 7,596\times 10^{-7}\ \Omega\cdot\text{m}
$$

$$
\rho_{cobre} = (0,1825)(1,195\times 10^{-7}) = 2,181\times 10^{-8}\ \Omega\cdot\text{m}
$$

#### Resultados

| Material | Área A (m²) | m (Ω/m) | ρ experimental (Ω·m) | δρ (Ω·m) |
| -------- | --------------: | ----------: | --------------------------: | --------------------: |
| Nicromo | 5,309e-8 | 22,262 | 1,182e-6 | 5,510e-9 |
| Constantan | 5,309e-8 | 10,336 | 5,488e-7 | 3,715e-9 |
| Chromel | 5,411e-7 | 1,404 | 7,596e-7 | 1,163e-8 |
| Cobre | 1,195e-7 | 0,1825 | 2,181e-8 | 1,791e-10 |

Por tanto:

$$
\rho_{nicromo} = (1,182\times 10^{-6} \pm 5,510\times 10^{-9})\ \Omega\cdot\text{m}
$$

$$
\rho_{constantan} = (5,488\times 10^{-7} \pm 3,715\times 10^{-9})\ \Omega\cdot\text{m}
$$

$$
\rho_{chromel} = (7,596\times 10^{-7} \pm 1,163\times 10^{-8})\ \Omega\cdot\text{m}
$$

$$
\rho_{cobre} = (2,181\times 10^{-8} \pm 1,791\times 10^{-10})\ \Omega\cdot\text{m}
$$

### 11. Encuentre el error porcentual de la resistividad de cada alambre comparando con los valores teóricos de la Tabla 5.

#### Procedimiento

El error porcentual se calcula con:

$$
\%E = \frac{|\rho_{ref} - \langle\rho\rangle|}{\rho_{ref}}\times 100\%
$$

Sustituyendo para cada conductor:

$$
\%E_{nicromo} = \frac{|1,10\times 10^{-6} - 1,182\times 10^{-6}|}{1,10\times 10^{-6}}\times 100\% = 7,45\%
$$

$$
\%E_{constantan} = \frac{|4,90\times 10^{-7} - 5,488\times 10^{-7}|}{4,90\times 10^{-7}}\times 100\% = 12,00\%
$$

$$
\%E_{chromel} = \frac{|6,00\times 10^{-7} - 7,596\times 10^{-7}|}{6,00\times 10^{-7}}\times 100\% = 26,61\%
$$

$$
\%E_{cobre} = \frac{|1,68\times 10^{-8} - 2,181\times 10^{-8}|}{1,68\times 10^{-8}}\times 100\% = 29,80\%
$$

#### Resultados

| Material | ρ_ref (Ω·m) | ρ_exp (Ω·m) | Error porcentual |
| -------- | -------------------: | -------------------: | ----------------: |
| Nicromo | 1,10e-6 | 1,182e-6 | 7,45% |
| Constantan | 4,90e-7 | 5,488e-7 | 12,00% |
| Chromel | 6,00e-7 | 7,596e-7 | 26,61% |
| Cobre | 1,68e-8 | 2,181e-8 | 29,80% |

---

## Conclusiones

- El comportamiento de los conductores fue mayormente óhmico: al aumentar la corriente o la longitud, las mediciones crecieron de forma ordenada y proporcional, sin cambios bruscos.
- Nicromo y constantan fueron los materiales con resultados más cercanos a los valores teóricos, mientras que chromel y cobre presentaron mayores desviaciones experimentales.
- Las diferencias obtenidas son razonables para un montaje real, donde influyen la resistencia de contacto, el calentamiento del alambre y pequeñas incertidumbres al medir longitudes, diámetros y voltajes.
