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

Al combinar estas relaciones:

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

Para un conductor circular:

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
3. Medir el voltaje para diferentes longitudes del conductor.
4. Repetir para nicromo, constantan y chromel.
5. Para cobre, medir el voltaje cada \(2,0\ \text{m}\) hasta \(10,0\ \text{m}\).

---

## Registro de datos experimentales

> Nota para Excel: las tablas usan coma decimal porque la configuración regional usada reconoce `0,133` como número y puede tratar `0.133` como texto.

### Tabla 1: Medición de voltajes con longitud constante

| Material   | Diámetro D (mm) | L (m) |   0,1 A |   0,2 A |   0,3 A |   0,4 A |   0,5 A |
| ---------- | --------------: | ----: | ------: | ------: | ------: | ------: | ------: |
| Nicromo    |            0,26 |     1 |  1,82 V |  4,07 V |  6,23 V |  8,52 V | 10,76 V |
| Constantan |            0,25 |     1 |  0,96 V |  1,94 V |  2,99 V |  4,00 V |  5,03 V |
| Chromel    |            0,81 |     1 | 0,124 V | 0,252 V | 0,378 V | 0,502 V | 0,640 V |
| Cobre      |            0,39 |    10 | 0,013 V | 0,028 V | 0,047 V | 0,063 V | 0,081 V |

### Tabla 2: Medición de voltajes con longitud variable

$$
I = 0,5\ \text{A}
$$

| Material | 0,20 m | 0,40 m | 0,60 m | 0,80 m | 1,00 m |
| -------- | -----: | -----: | -----: | -----: | -----: |
| Nicromo | 2,10 V | 4,22 V | 6,37 V | 8,50 V | 10,62 V |
| Constantan | 1,08 V | 2,05 V | 3,05 V | 4,05 V | 5,03 V |
| Chromel | 0,05 V | 0,118 V | 0,256 V | 0,35 V | 0,55 V |

### Tabla 3: Medición de voltajes para cobre

$$
I = 0,5\ \text{A}
$$

| Longitud (m) | Voltaje (V) |
| -----------: | ----------: |
| 2,0 | 0,042 |
| 4,0 | 0,145 |
| 6,0 | 0,214 |
| 8,0 | 0,368 |
| 10,0 | 0,720 |

### Tabla 4: Diámetros de conductores

| Material | Diámetro D (mm) | Diámetro D (m) | Área A (m²) |
| -------- | --------------: | -------------: | ----------: |
| Nicromo | 0,26 | 0,00026 | 5,309e-8 |
| Constantan | 0,25 | 0,00025 | 4,909e-8 |
| Chromel | 0,81 | 0,00081 | 5,153e-7 |
| Cobre | 0,39 | 0,00039 | 1,195e-7 |

---

## Cálculos y análisis de resultados

### Variación del voltaje en función de la corriente

### 1. Utilizando los datos de la Tabla 1, genere una gráfica en Excel que muestre la variación de los Voltajes vs. Corrientes para los materiales Nicromo, Constantan y Chromel. Incluir las tres curvas en el mismo gráfico, utilizando colores diferentes para cada material. Además, etiquete cada curva con el nombre correspondiente para facilitar su identificación.

#### Procedimiento

| Corriente I (A) | Nicromo V (V) | Constantan V (V) | Chromel V (V) |
| --------------: | ------------: | ---------------: | ------------: |
|             0,1 |          1,82 |             0,96 |         0,124 |
|             0,2 |          4,07 |             1,94 |         0,252 |
|             0,3 |          6,23 |             2,99 |         0,378 |
|             0,4 |          8,52 |             4,00 |         0,502 |
|             0,5 |         10,76 |             5,03 |         0,640 |

#### Configuración de la gráfica

- Eje X: corriente \(I\) en amperios.
- Eje Y: voltaje \(V\) en voltios.
- Series: Nicromo, Constantan y Chromel.
- Tipo de gráfica: dispersión XY.

### 2. Usando los datos de la Tabla 1, cree una gráfica que muestre la relación entre los Voltajes y las Corrientes para el material Cobre. Asegúrese de que la curva refleje adecuadamente la variación de estos parámetros.

#### Procedimiento

| Corriente I (A) | Cobre V (V) |
| --------------: | ----------: |
|             0,1 |       0,013 |
|             0,2 |       0,028 |
|             0,3 |       0,047 |
|             0,4 |       0,063 |
|             0,5 |       0,081 |

#### Configuración de la gráfica

- Eje X: corriente \(I\) en amperios.
- Eje Y: voltaje \(V\) en voltios.
- Serie: Cobre.
- Tipo de gráfica: dispersión XY.

### 3. Si el gráfico obtenido es lineal, calcule la pendiente `B` para cada curva utilizando el método de regresión lineal. Exprese el resultado en la forma `B = <B> ± δB`, donde `<B>` es el valor de la pendiente y `δB` es el error asociado al parámetro. Recuerde aplicar un ajuste de la forma `Y = Bx`, sin intercepto.

#### Procedimiento

$$
Y = Bx
$$

$$
B = \frac{\sum x_i y_i}{\sum x_i^2}
$$

$$
\sigma_B = \frac{\sigma_y}{\sqrt{\sum x_i^2}}
$$

Sustituyendo:

$$
B_{nicromo} = \frac{(0,1)(1,82)+(0,2)(4,07)+(0,3)(6,23)+(0,4)(8,52)+(0,5)(10,76)}{(0,1)^2+(0,2)^2+(0,3)^2+(0,4)^2+(0,5)^2} = 21,187\ \Omega
$$

$$
B_{constantan} = \frac{(0,1)(0,96)+(0,2)(1,94)+(0,3)(2,99)+(0,4)(4,00)+(0,5)(5,03)}{(0,1)^2+(0,2)^2+(0,3)^2+(0,4)^2+(0,5)^2} = 9,993\ \Omega
$$

$$
B_{chromel} = \frac{(0,1)(0,124)+(0,2)(0,252)+(0,3)(0,378)+(0,4)(0,502)+(0,5)(0,640)}{(0,1)^2+(0,2)^2+(0,3)^2+(0,4)^2+(0,5)^2} = 1,267\ \Omega
$$

$$
B_{cobre} = \frac{(0,1)(0,013)+(0,2)(0,028)+(0,3)(0,047)+(0,4)(0,063)+(0,5)(0,081)}{(0,1)^2+(0,2)^2+(0,3)^2+(0,4)^2+(0,5)^2} = 0,158\ \Omega
$$

#### Resultados

| Material | B = R (Ω) | δB (Ω) | Resultado |
| -------- | --------: | -----: | --------- |
| Nicromo | 21,187 | 0,272 | B = 21,187 ± 0,272 Ω |
| Constantan | 9,993 | 0,053 | B = 9,993 ± 0,053 Ω |
| Chromel | 1,267 | 0,006 | B = 1,267 ± 0,006 Ω |
| Cobre | 0,158 | 0,003 | B = 0,158 ± 0,003 Ω |

### 4. Interprete el significado físico de esta curva. ¿Qué representa la pendiente `B`? ¿Por qué es físicamente apropiado un modelo sin intercepto (`Y = Bx`) para describir la relación entre voltaje y corriente en un conductor óhmico?

#### Desarrollo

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

La pendiente representa la resistencia eléctrica del conductor. El modelo sin intercepto es adecuado porque si no hay corriente, idealmente no debe existir caída de voltaje en el conductor.

---

## Variación de la resistencia en función de la longitud

### 5. Usar los voltajes y corrientes anotados en la Tabla 2 y Tabla 3 para calcular las resistencias respectivas de los diferentes alambres en cada longitud, despejando `R` de la ecuación (5).

#### Procedimiento

$$
R = \frac{V}{I}
$$

$$
I = 0,5\ \text{A}
$$

Sustituyendo para la primera longitud de cada conductor:

$$
R_{nicromo} = \frac{2,10}{0,5} = 4,200\ \Omega
$$

$$
R_{constantan} = \frac{1,08}{0,5} = 2,160\ \Omega
$$

$$
R_{chromel} = \frac{0,05}{0,5} = 0,100\ \Omega
$$

$$
R_{cobre} = \frac{0,042}{0,5} = 0,084\ \Omega
$$

#### Resistencias para Nicromo, Constantan y Chromel

| Longitud ℓ (m) | Nicromo R (Ω) | Constantan R (Ω) | Chromel R (Ω) |
| -------------: | ------------: | ---------------: | ------------: |
|           0,20 |         4,200 |            2,160 |         0,100 |
|           0,40 |         8,440 |            4,100 |         0,236 |
|           0,60 |        12,740 |            6,100 |         0,512 |
|           0,80 |        17,000 |            8,100 |         0,700 |
|           1,00 |        21,240 |           10,060 |         1,100 |

#### Resistencias para Cobre

| Longitud ℓ (m) | Voltaje V (V) | Cobre R (Ω) |
| -------------: | ------------: | ----------: |
|            2,0 |         0,042 |       0,084 |
|            4,0 |         0,145 |       0,290 |
|            6,0 |         0,214 |       0,428 |
|            8,0 |         0,368 |       0,736 |
|           10,0 |         0,720 |       1,440 |

### 6. Genere una gráfica que muestre la relación entre la Resistencia y la Longitud, utilizando los datos obtenidos en el inciso anterior para los materiales Nicromo, Constantan y Chromel. Incluya las tres curvas en el mismo gráfico con colores distintos y etiquete cada una con el nombre del material.

#### Procedimiento

| Longitud ℓ (m) | Nicromo R (Ω) | Constantan R (Ω) | Chromel R (Ω) |
| -------------: | ------------: | ---------------: | ------------: |
| 0,20 | 4,200 | 2,160 | 0,100 |
| 0,40 | 8,440 | 4,100 | 0,236 |
| 0,60 | 12,740 | 6,100 | 0,512 |
| 0,80 | 17,000 | 8,100 | 0,700 |
| 1,00 | 21,240 | 10,060 | 1,100 |

#### Configuración de la gráfica

- Eje X: longitud \(\ell\) en metros.
- Eje Y: resistencia \(R\) en ohmios.
- Series: Nicromo, Constantan y Chromel.
- Tipo de gráfica: dispersión XY.

### 7. Genere una gráfica que muestre la relación entre la Resistencia y la Longitud utilizando los datos obtenidos en el inciso anterior para el material Cobre.

#### Procedimiento

| Longitud ℓ (m) | Cobre R (Ω) |
| -------------: | ----------: |
| 2,0 | 0,084 |
| 4,0 | 0,290 |
| 6,0 | 0,428 |
| 8,0 | 0,736 |
| 10,0 | 1,440 |

#### Configuración de la gráfica

- Eje X: longitud \(\ell\) en metros.
- Eje Y: resistencia \(R\) en ohmios.
- Serie: Cobre.
- Tipo de gráfica: dispersión XY.

### 8. Interprete el significado físico de esta curva. ¿Qué representa la pendiente de la recta `R` vs. `ℓ`? ¿Por qué es apropiado un modelo sin intercepto para este sistema?

#### Desarrollo

$$
R = \frac{\rho\ell}{A}
$$

Comparando con:

$$
R = m\ell
$$

se obtiene:

$$
m = \frac{\rho}{A}
$$

La pendiente representa la resistencia por unidad de longitud. El modelo sin intercepto es apropiado porque un tramo de longitud cero tendría resistencia idealmente cero.

### 9. Calcule la pendiente de cada uno de los gráficos anteriores para un modelo sin intercepto, usando las fórmulas del inciso 3.

#### Procedimiento

$$
m = \frac{\sum \ell_i R_i}{\sum \ell_i^2}
$$

Sustituyendo:

$$
m_{nicromo} = \frac{(0,20)(4,200)+(0,40)(8,440)+(0,60)(12,740)+(0,80)(17,000)+(1,00)(21,240)}{(0,20)^2+(0,40)^2+(0,60)^2+(0,80)^2+(1,00)^2} = 21,227\ \Omega/\text{m}
$$

$$
m_{constantan} = \frac{(0,20)(2,160)+(0,40)(4,100)+(0,60)(6,100)+(0,80)(8,100)+(1,00)(10,060)}{(0,20)^2+(0,40)^2+(0,60)^2+(0,80)^2+(1,00)^2} = 10,124\ \Omega/\text{m}
$$

$$
m_{chromel} = \frac{(0,20)(0,100)+(0,40)(0,236)+(0,60)(0,512)+(0,80)(0,700)+(1,00)(1,100)}{(0,20)^2+(0,40)^2+(0,60)^2+(0,80)^2+(1,00)^2} = 0,946\ \Omega/\text{m}
$$

$$
m_{cobre} = \frac{(2,0)(0,084)+(4,0)(0,290)+(6,0)(0,428)+(8,0)(0,736)+(10,0)(1,440)}{(2,0)^2+(4,0)^2+(6,0)^2+(8,0)^2+(10,0)^2} = 0,1099\ \Omega/\text{m}
$$

#### Resultados

| Material | m (Ω/m) | δm (Ω/m) | Resultado |
| -------- | ------: | -------: | --------- |
| Nicromo | 21,227 | 0,024 | m = 21,227 ± 0,024 Ω/m |
| Constantan | 10,124 | 0,054 | m = 10,124 ± 0,054 Ω/m |
| Chromel | 0,946 | 0,081 | m = 0,946 ± 0,081 Ω/m |
| Cobre | 0,1099 | 0,0162 | m = 0,1099 ± 0,0162 Ω/m |

### 10. Del valor obtenido de la pendiente calcule los distintos valores de resistividad de forma experimental para cada conductor. Apóyese en la ecuación (6) para calcular el área de sección transversal de cada conductor y en la ecuación (4) para despejar `ρ`. Exprese cada valor de la forma: `ρ = <ρ> ± δρ`.

#### Procedimiento

$$
\rho = mA
$$

$$
\delta\rho = A\delta m
$$

Sustituyendo:

$$
\rho_{nicromo} = (21,227)(5,309\times 10^{-8}) = 1,127\times 10^{-6}\ \Omega\cdot\text{m}
$$

$$
\rho_{constantan} = (10,124)(4,909\times 10^{-8}) = 4,969\times 10^{-7}\ \Omega\cdot\text{m}
$$

$$
\rho_{chromel} = (0,946)(5,153\times 10^{-7}) = 4,876\times 10^{-7}\ \Omega\cdot\text{m}
$$

$$
\rho_{cobre} = (0,1099)(1,195\times 10^{-7}) = 1,313\times 10^{-8}\ \Omega\cdot\text{m}
$$

#### Resultados

| Material | Área A (m²) | m (Ω/m) | ρ experimental (Ω·m) | δρ (Ω·m) |
| -------- | ----------: | ------: | -------------------: | --------: |
| Nicromo | 5,309e-8 | 21,227 | 1,127e-6 | 1,286e-9 |
| Constantan | 4,909e-8 | 10,124 | 4,969e-7 | 2,646e-9 |
| Chromel | 5,153e-7 | 0,946 | 4,876e-7 | 4,193e-8 |
| Cobre | 1,195e-7 | 0,1099 | 1,313e-8 | 1,936e-9 |

Por tanto:

$$
\rho_{nicromo} = (1,127\times 10^{-6} \pm 1,286\times 10^{-9})\ \Omega\cdot\text{m}
$$

$$
\rho_{constantan} = (4,969\times 10^{-7} \pm 2,646\times 10^{-9})\ \Omega\cdot\text{m}
$$

$$
\rho_{chromel} = (4,876\times 10^{-7} \pm 4,193\times 10^{-8})\ \Omega\cdot\text{m}
$$

$$
\rho_{cobre} = (1,313\times 10^{-8} \pm 1,936\times 10^{-9})\ \Omega\cdot\text{m}
$$

### 11. Encuentre el error porcentual de la resistividad de cada alambre comparando con los valores teóricos de la Tabla 5.

#### Procedimiento

$$
\%E = \frac{|\rho_{ref}-\rho_{exp}|}{\rho_{ref}}\times 100\%
$$

Sustituyendo:

$$
\%E_{nicromo} = \frac{|1,10\times 10^{-6}-1,127\times 10^{-6}|}{1,10\times 10^{-6}}\times 100\% = 2,46\%
$$

$$
\%E_{constantan} = \frac{|4,90\times 10^{-7}-4,969\times 10^{-7}|}{4,90\times 10^{-7}}\times 100\% = 1,42\%
$$

$$
\%E_{chromel} = \frac{|6,00\times 10^{-7}-4,876\times 10^{-7}|}{6,00\times 10^{-7}}\times 100\% = 18,74\%
$$

$$
\%E_{cobre} = \frac{|1,68\times 10^{-8}-1,313\times 10^{-8}|}{1,68\times 10^{-8}}\times 100\% = 21,83\%
$$

#### Resultados

| Material | ρ_ref (Ω·m) | ρ_exp (Ω·m) | Error porcentual |
| -------- | ----------: | ----------: | ----------------: |
| Nicromo | 1,10e-6 | 1,127e-6 | 2,46% |
| Constantan | 4,90e-7 | 4,969e-7 | 1,42% |
| Chromel | 6,00e-7 | 4,876e-7 | 18,74% |
| Cobre | 1,68e-8 | 1,313e-8 | 21,83% |

---

## Conclusiones

- Nicromo y constantan fueron los materiales más confiables del experimento, ya que sus resistividades experimentales quedaron muy cerca de los valores teóricos.
- Las mediciones de cobre fueron las más sensibles a pequeñas variaciones de voltaje, porque su resistencia es baja; por eso cualquier error de contacto o lectura afecta más el resultado final.
- El experimento muestra que no solo importa el material del conductor, sino también su geometría: al cambiar la longitud o el diámetro, cambia directamente la resistencia medida.
