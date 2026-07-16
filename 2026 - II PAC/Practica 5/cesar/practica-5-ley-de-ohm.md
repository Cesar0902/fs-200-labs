# Práctica #5 — Ley de Ohm

Universidad Nacional Autónoma de Honduras  
Departamento de Física | UNAH-CORTÉS  
FS200

---

## Objetivos

1. Verificar la ley de Ohm e investigar los factores de los cuales depende la resistencia de un conductor metálico.
2. Calcular de forma experimental el valor de resistividad para distintos materiales y comparar estos valores con los teóricos ya establecidos.
3. Interpretar los gráficos de voltaje en función de corriente y de resistencia en función de longitud para los distintos conductores.

---

## Aparatos y materiales

- Tornillo micrométrico.
- Fuente regulable de voltaje.
- Voltímetro.
- Amperímetro.
- Multímetro.
- Tablero de resistencias con alambres de: nicromo, constantan, chromel y cobre.

---

## Marco teórico

Si consideramos un segmento de alambre conductor con sección transversal uniforme `A`, longitud `ℓ` que transporta corriente `I`, entonces, la densidad de corriente `J` en el conductor se define como corriente por unidad de área:

```text
J = I / A
```

En algunos materiales, la densidad de corriente es proporcional al campo eléctrico por una constante `σ`:

```text
J = σE
```

Esta constante de proporcionalidad `σ` se conoce como conductividad, y el recíproco de esta es la resistividad `ρ`:

```text
ρ = 1 / σ
```

Si se aplica una diferencia de potencial `ΔV = Vb - Va` entre las terminales del alambre conductor, se genera un campo eléctrico `E` y una corriente `I`. Si el campo es uniforme:

```text
ΔV = Eℓ
```

Al sustituir el campo eléctrico en función de la densidad de corriente y la resistividad:

```text
ΔV = Jρℓ
```

Como `J = I/A`, entonces:

```text
ΔV = (ρℓ/A) I
```

A la cantidad:

```text
R = ρℓ/A
```

se le conoce como resistencia. Esta relación demuestra que el valor de resistencia de una muestra depende de su geometría y su resistividad.

En función de la resistencia, la diferencia de potencial se reescribe como:

```text
R = ΔV/I
```

La ley de Ohm establece que, si la temperatura y otras condiciones físicas no cambian, la razón entre la diferencia de potencial y la corriente es una constante:

```text
ΔV = IR
```

Para calcular el área de los cables a utilizar, se usa su sección circular:

```text
A = πD²/4
```

---

## Procedimiento experimental

### Variación de la corriente manteniendo constante la resistencia

1. Armar el circuito como se muestra en la Figura 2. La fuente de voltaje `V0` en serie con la resistencia `R`.
2. Abrir el circuito y conectar el amperímetro `A` en serie con la resistencia, para medir la corriente que pasa a través del circuito.
3. Conectar el voltímetro en paralelo con la resistencia, usando todo el cable de `1.03 m`. Antes de encender la fuente, regular el botón central de voltaje al valor máximo y el botón exterior de corriente al valor mínimo.
4. Encender la fuente. Aumentar la corriente a un valor de `0.1 A` y medir el voltaje. Registrar el dato en la Tabla 1.
5. Tomar datos de voltaje cada `0.1 A` hasta llegar a `0.5 A`.
6. Repetir los pasos para cada tipo de cable.

### Variación de potencial a lo largo de un alambre de resistencia

1. Conectar la terminal positiva de la fuente de voltaje al amperímetro.
2. Conectar la otra terminal del amperímetro en la escala de `500 mA` hacia un extremo del primer conductor.
3. Desde el otro extremo del conductor conectar a la terminal negativa de la fuente de voltaje.
4. Regular la corriente a un valor de `500 mA = 0.5 A`.
5. Conectar el multímetro en paralelo con el conductor, midiendo desde el extremo izquierdo una longitud `ℓ1 = 20 cm`.
6. Medir la caída de voltaje para esa longitud y anotar el dato en la Tabla 2.
7. Realizar pruebas aumentando la longitud en `0.2 m` hasta llegar a `1.0 m`.
8. Repetir las mediciones para cada uno de los alambres.
9. Cambiar el tablero de conductores al del cobre y tomar datos de voltaje cada `2 m` de longitud. Registrar los datos en la Tabla 3.

---

## Tablas de datos

> Nota para Excel: las tablas usan coma decimal porque la configuración regional del Excel usado reconoce `0,133` como número y puede tratar `0.133` como texto.

### Tabla 1: Medición de voltajes con longitud constante

> Nota experimental: para el cobre se trabajó con `L = 10 m`.

| Material   |   0,1 A |   0,2 A |   0,3 A |   0,4 A |    0,5 A |
| ---------- | ------: | ------: | ------: | ------: | -------: |
| Nicromo    | 2,190 V | 4,330 V | 6,520 V | 8,770 V | 11,190 V |
| Constantan | 1,020 V | 2,050 V | 3,090 V | 4,170 V |  5,280 V |
| Chromel    | 0,133 V | 0,266 V | 0,405 V | 0,536 V |  0,674 V |
| Cobre      | 0,177 V | 0,358 V | 0,536 V | 0,720 V |  0,906 V |

### Tabla 2: Medición de voltajes con longitud variable

Corriente constante: `I = 0,5 A`.

| Conductor  |  0,20 m |  0,40 m |  0,60 m |  0,80 m |   1,00 m |
| ---------- | ------: | ------: | ------: | ------: | -------: |
| Nicromo    | 2,310 V | 4,460 V | 6,600 V | 8,840 V | 11,210 V |
| Constantan | 1,100 V | 2,100 V | 3,090 V | 4,070 V |  5,200 V |
| Chromel    | 0,170 V | 0,290 V | 0,419 V | 0,560 V |  0,695 V |

### Tabla 3: Medición de voltajes para cobre

Corriente constante: `I = 0,5 A`.

| Longitud (m) | Voltaje (V) |
| -----------: | ----------: |
|          2,0 |       0,201 |
|          4,0 |       0,375 |
|          6,0 |       0,550 |
|          8,0 |       0,726 |
|         10,0 |       0,907 |

### Tabla 4: Diámetros de conductores

| Material | Diámetro `D` (mm) | Diámetro `D` (m) | Área `A = πD²/4` (m²) |
|---|---:|---:|---:|
| Nicromo | 0,26 | 0,00026 | 5,309e-8 |
| Constantan | 0,26 | 0,00026 | 5,309e-8 |
| Chromel | 0,83 | 0,00083 | 5,411e-7 |
| Cobre | 0,39 | 0,00039 | 1,195e-7 |

---

# Cálculos y análisis de resultados

## Variación del voltaje en función de la corriente

### 1. Utilizando los datos de la Tabla 1, genere una gráfica en Excel que muestre la variación de los Voltajes vs. Corrientes para los materiales Nicromo, Constantan y Chromel. Incluir las tres curvas en el mismo gráfico, utilizando colores diferentes para cada material. Además, etiquete cada curva con el nombre correspondiente para facilitar su identificación.

#### Procedimiento

Para esta gráfica se colocan las corrientes en el eje horizontal y los voltajes medidos en el eje vertical. No se genera la gráfica real en Excel; se deja la tabla lista para graficar.

| Corriente `I` (A) | Nicromo `V` (V) | Constantan `V` (V) | Chromel `V` (V) |
| ----------------: | --------------: | -----------------: | --------------: |
|               0,1 |           2,190 |              1,020 |           0,133 |
|               0,2 |           4,330 |              2,050 |           0,266 |
|               0,3 |           6,520 |              3,090 |           0,405 |
|               0,4 |           8,770 |              4,170 |           0,536 |
|               0,5 |          11,190 |              5,280 |           0,674 |

#### Configuración de la gráfica

- Eje X: corriente `I` en amperios `(A)`.
- Eje Y: voltaje `V` en voltios `(V)`.
- Series: Nicromo, Constantan y Chromel.
- Tipo recomendado: dispersión XY con líneas o marcadores.

---

### 2. Usando los datos de la Tabla 1, cree una gráfica que muestre la relación entre los Voltajes y las Corrientes para el material Cobre. Asegúrese de que la curva refleje adecuadamente la variación de estos parámetros.

#### Procedimiento

Para cobre se usa la misma relación `V` contra `I`. La longitud usada para cobre fue `L = 10 m`.

| Corriente `I` (A) | Cobre `V` (V) |
| ----------------: | ------------: |
|               0,1 |         0,177 |
|               0,2 |         0,358 |
|               0,3 |         0,536 |
|               0,4 |         0,720 |
|               0,5 |         0,906 |

#### Configuración de la gráfica

- Eje X: corriente `I` en amperios `(A)`.
- Eje Y: voltaje `V` en voltios `(V)`.
- Serie: Cobre.
- Tipo recomendado: dispersión XY con líneas o marcadores.

---

### 3. Si el gráfico obtenido es lineal, calcule la pendiente `B` para cada curva utilizando el método de regresión lineal. Exprese el resultado en la forma `B = <B> ± δB`, donde `<B>` es el valor de la pendiente y `δB` es el error asociado al parámetro. Recuerde aplicar un ajuste de la forma `Y = Bx`, sin intercepto.

#### Procedimiento

Se aplicó el modelo sin intercepto:

```text
Y = Bx
```

Para este caso:

```text
x = I
Y = V
B = R
```

La pendiente se calcula con:

$$B = Σ(x_i y_i) / Σ(x_i²)$$

```

El error del ajuste se calcula con:

```text
σ_y = sqrt[ Σ(y_i - Y_i)² / (N - 1) ]
σ_B = σ_y / sqrt[Σ(x_i²)]
```

#### Resultados

| Material   | Pendiente `B = R` (Ω) | `δB` (Ω) | Resultado              |
| ---------- | --------------------: | -------: | ---------------------- |
| Nicromo    |                22,080 |    0,143 | `B = 22,080 ± 0,143 Ω` |
| Constantan |                10,449 |    0,058 | `B = 10,449 ± 0,058 Ω` |
| Chromel    |                 1,344 |    0,003 | `B = 1,344 ± 0,003 Ω`  |
| Cobre      |                 1,802 |    0,005 | `B = 1,802 ± 0,005 Ω`  |

---

### 4. Interprete el significado físico de esta curva. ¿Qué representa la pendiente `B`? ¿Por qué es físicamente apropiado un modelo sin intercepto (`Y = Bx`) para describir la relación entre voltaje y corriente en un conductor óhmico?

#### Desarrollo

La curva de voltaje contra corriente permite verificar la ley de Ohm. Para un conductor óhmico, el voltaje es directamente proporcional a la corriente:

```text
V = IR
```

Al comparar esta ecuación con el modelo de ajuste:

```text
Y = Bx
```

se identifica que:

```text
Y = V
x = I
B = R
```

Por lo tanto, la pendiente `B` representa la resistencia eléctrica del conductor.

#### Interpretación

El modelo sin intercepto es físicamente apropiado porque si la corriente es cero, la caída de voltaje ideal en el conductor también debe ser cero. Es decir, el punto `(I = 0, V = 0)` pertenece al comportamiento esperado de un conductor óhmico. Las pequeñas desviaciones experimentales se deben a resistencia de contacto, calentamiento del alambre, incertidumbre instrumental y lectura de datos.

---

## Variación de la resistencia en función de la longitud

### 5. Usar los voltajes y corrientes anotados en la Tabla 2 y Tabla 3 para calcular las resistencias respectivas de los diferentes alambres en cada longitud, despejando `R` de la ecuación (5).

#### Procedimiento

De la ley de Ohm:

```text
V = IR
```

se despeja:

```text
R = V/I
```

Como en las Tablas 2 y 3 la corriente se mantuvo constante en:

```text
I = 0,5 A
```

entonces cada resistencia se calculó dividiendo el voltaje medido entre `0,5 A`.

#### Resistencias para Nicromo, Constantan y Chromel

| Longitud `ℓ` (m) | Nicromo `R` (Ω) | Constantan `R` (Ω) | Chromel `R` (Ω) |
| ---------------: | --------------: | -----------------: | --------------: |
|             0,20 |           4,620 |              2,200 |           0,340 |
|             0,40 |           8,920 |              4,200 |           0,580 |
|             0,60 |          13,200 |              6,180 |           0,838 |
|             0,80 |          17,680 |              8,140 |           1,120 |
|             1,00 |          22,420 |             10,400 |           1,390 |

#### Resistencias para Cobre

| Longitud `ℓ` (m) | Voltaje `V` (V) | Resistencia `R = V/I` (Ω) |
|---:|---:|---:|
| 2,0 | 0,201 | 0,402 |
| 4,0 | 0,375 | 0,750 |
| 6,0 | 0,550 | 1,100 |
| 8,0 | 0,726 | 1,452 |
| 10,0 | 0,907 | 1,814 |

---

### 6. Genere una gráfica que muestre la relación entre la Resistencia y la Longitud, utilizando los datos obtenidos en el inciso anterior para los materiales Nicromo, Constantan y Chromel. Incluya las tres curvas en el mismo gráfico con colores distintos y etiquete cada una con el nombre del material.

#### Procedimiento

Se grafican las resistencias calculadas en el inciso anterior contra la longitud del conductor.

| Longitud `ℓ` (m) | Nicromo `R` (Ω) | Constantan `R` (Ω) | Chromel `R` (Ω) |
| ---------------: | --------------: | -----------------: | --------------: |
|             0,20 |           4,620 |              2,200 |           0,340 |
|             0,40 |           8,920 |              4,200 |           0,580 |
|             0,60 |          13,200 |              6,180 |           0,838 |
|             0,80 |          17,680 |              8,140 |           1,120 |
|             1,00 |          22,420 |             10,400 |           1,390 |

#### Configuración de la gráfica

- Eje X: longitud `ℓ` en metros `(m)`.
- Eje Y: resistencia `R` en ohmios `(Ω)`.
- Series: Nicromo, Constantan y Chromel.
- Tipo recomendado: dispersión XY con líneas o marcadores.

---

### 7. Genere una gráfica que muestre la relación entre la Resistencia y la Longitud utilizando los datos obtenidos en el inciso anterior para el material Cobre.

#### Procedimiento

Para cobre se usa la Tabla 3, donde las longitudes van de `2,0 m` a `10,0 m`.

| Longitud `ℓ` (m) | Cobre `R` (Ω) |
| ---------------: | ------------: |
|              2,0 |         0,402 |
|              4,0 |         0,750 |
|              6,0 |         1,100 |
|              8,0 |         1,452 |
|             10,0 |         1,814 |

#### Configuración de la gráfica

- Eje X: longitud `ℓ` en metros `(m)`.
- Eje Y: resistencia `R` en ohmios `(Ω)`.
- Serie: Cobre.
- Tipo recomendado: dispersión XY con líneas o marcadores.

---

### 8. Interprete el significado físico de esta curva. ¿Qué representa la pendiente de la recta `R` vs. `ℓ`? ¿Por qué es apropiado un modelo sin intercepto para este sistema?

#### Desarrollo

La resistencia de un conductor uniforme está dada por:

```text
R = ρℓ/A
```

Si el material y el área transversal permanecen constantes, entonces `ρ/A` también es constante. Por eso la relación entre resistencia y longitud puede escribirse como:

```text
R = mℓ
```

donde:

```text
m = ρ/A
```

#### Interpretación

La pendiente de la gráfica `R` vs. `ℓ` representa la resistencia por unidad de longitud del conductor. Esta pendiente depende de la resistividad del material y del área de sección transversal. El modelo sin intercepto es apropiado porque, idealmente, si la longitud del tramo de alambre tiende a cero, la resistencia asociada a ese tramo también debe tender a cero.

---

### 9. Calcule la pendiente de cada uno de los gráficos anteriores para un modelo sin intercepto, usando las fórmulas del inciso 3.

#### Procedimiento

Para los gráficos `R` vs. `ℓ`, se aplica el modelo:

```text
R = mℓ
```

con:

```text
m = Σ(ℓ_i R_i) / Σ(ℓ_i²)
```

La incertidumbre se calcula de forma equivalente al inciso 3:

```text
σ_R = sqrt[ Σ(R_i - mℓ_i)² / (N - 1) ]
σ_m = σ_R / sqrt[Σ(ℓ_i²)]
```

#### Resultados

| Material | Pendiente `m` (Ω/m) | `δm` (Ω/m) | Resultado |
|---|---:|---:|---|
| Nicromo | 22,262 | 0,104 | `m = 22,262 ± 0,104 Ω/m` |
| Constantan | 10,336 | 0,070 | `m = 10,336 ± 0,070 Ω/m` |
| Chromel | 1,404 | 0,022 | `m = 1,404 ± 0,022 Ω/m` |
| Cobre | 0,1825 | 0,0015 | `m = 0,1825 ± 0,0015 Ω/m` |

---

### 10. Del valor obtenido de la pendiente calcule los distintos valores de resistividad de forma experimental para cada conductor. Apóyese en la ecuación (6) para calcular el área de sección transversal de cada conductor y en la ecuación (4) para despejar `ρ`. Exprese cada valor de la forma: `ρ = <ρ> ± δρ`.

#### Procedimiento

De la ecuación:

```text
R = ρℓ/A
```

se obtiene que la pendiente de la gráfica `R` vs. `ℓ` es:

```text
m = ρ/A
```

Por tanto:

```text
ρ = mA
```

La incertidumbre de la resistividad se calcula como:

```text
δρ = A δm
```

El área transversal se calculó con:

```text
A = πD²/4
```

#### Resultados

| Material | Área `A` (m²) | Pendiente `m` (Ω/m) | Resistividad experimental `ρ` (Ω·m) | Incertidumbre `δρ` (Ω·m) |
|---|---:|---:|---:|---:|
| Nicromo | 5,309e-8 | 22,262 | 1,182e-6 | 5,510e-9 |
| Constantan | 5,309e-8 | 10,336 | 5,488e-7 | 3,715e-9 |
| Chromel | 5,411e-7 | 1,404 | 7,596e-7 | 1,163e-8 |
| Cobre | 1,195e-7 | 0,1825 | 2,181e-8 | 1,791e-10 |

Expresado en la forma solicitada:

```text
ρ_nicromo    = (1,182e-6 ± 5,510e-9) Ω·m
ρ_constantan = (5,488e-7 ± 3,715e-9) Ω·m
ρ_chromel    = (7,596e-7 ± 1,163e-8) Ω·m
ρ_cobre      = (2,181e-8 ± 1,791e-10) Ω·m
```

---

### 11. Encuentre el error porcentual de la resistividad de cada alambre comparando con los valores teóricos de la Tabla 5.

#### Procedimiento

El error porcentual se calcula mediante:

```text
%E = |ρ_ref - <ρ>| / ρ_ref × 100%
```

Valores teóricos de referencia:

| Material | Resistividad teórica `ρ_ref` (Ω·m) |
|---|---:|
| Nicromo | 1,10e-6 |
| Constantan | 4,90e-7 |
| Chromel | 6,00e-7 |
| Cobre | 1,68e-8 |

#### Resultados

| Material | `ρ_ref` (Ω·m) | `ρ_exp` (Ω·m) | Error porcentual |
|---|---:|---:|---:|
| Nicromo | 1,10e-6 | 1,182e-6 | 7,45% |
| Constantan | 4,90e-7 | 5,488e-7 | 12,00% |
| Chromel | 6,00e-7 | 7,596e-7 | 26,61% |
| Cobre | 1,68e-8 | 2,181e-8 | 29,80% |

```text
Error % Nicromo    = 7,45%
Error % Constantan = 12,00%
Error % Chromel    = 26,61%
Error % Cobre      = 29,80%
```

---

## Conclusiones

- Los datos experimentales verifican razonablemente la ley de Ohm, ya que el voltaje aumenta casi proporcionalmente con la corriente para cada conductor.
- La pendiente de la gráfica `V` vs. `I` representa la resistencia eléctrica del conductor. Por eso los materiales con mayor pendiente presentan mayor resistencia.
- La resistencia aumenta aproximadamente de forma lineal con la longitud del conductor, lo cual concuerda con la relación `R = ρℓ/A`.
- Las resistividades experimentales no coinciden exactamente con los valores teóricos. Las mayores diferencias se observan en Chromel y Cobre, con errores porcentuales de `26,61%` y `29,80%`, respectivamente.
- Las desviaciones pueden explicarse por resistencia de contacto, calentamiento del conductor, precisión limitada de los instrumentos, errores de lectura y posibles incertidumbres en la longitud o diámetro real de los conductores.
