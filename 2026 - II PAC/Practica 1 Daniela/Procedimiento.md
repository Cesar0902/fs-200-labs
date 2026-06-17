# Práctica 1: Movimiento de torsión y momentos de inercia

## Datos experimentales usados

Los tiempos registrados corresponden a diez mediciones de semiperíodo $t_{1/2}$ para cada cuerpo. El período completo se obtiene como:

$$
T = 2\overline{t}_{1/2}
$$

| Cuerpo | $t_1$ | $t_2$ | $t_3$ | $t_4$ | $t_5$ | $t_6$ | $t_7$ | $t_8$ | $t_9$ | $t_{10}$ | $\overline{t}_{1/2}$ (s) | $T$ (s) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Esfera | 0,980 | 0,960 | 0,970 | 0,960 | 0,980 | 0,970 | 0,970 | 0,980 | 0,980 | 0,980 | 0,9730 | 1,9460 |
| Disco | 0,890 | 0,890 | 0,890 | 0,890 | 0,890 | 0,890 | 0,890 | 0,890 | 0,890 | 0,890 | 0,8900 | 1,7800 |
| Cilindro | 0,500 | 0,500 | 0,480 | 0,480 | 0,520 | 0,500 | 0,500 | 0,500 | 0,500 | 0,500 | 0,4980 | 0,9960 |
| Varilla | 1,440 | 1,440 | 1,440 | 1,430 | 1,430 | 1,430 | 1,440 | 1,430 | 1,430 | 1,440 | 1,4350 | 2,8700 |

Las magnitudes geométricas y masas usadas para los momentos de inercia teóricos fueron:

| Cuerpo | Masa $M$ (kg) | Radio $R$ (m) | Longitud $L$ (m) |
|---|---:|---:|---:|
| Esfera | 0,8600 | 0,0700 | — |
| Disco | 0,2810 | 0,1000 | — |
| Cilindro | 0,3910 | 0,0400 | — |
| Varilla | 0,1330 | — | 0,6000 |

Incertidumbres instrumentales usadas:

| Magnitud | Incertidumbre |
|---|---:|
| Masa | $\delta M = 0,001\ \text{kg}$ |
| Radio | $\delta R = 0,001\ \text{m}$ |
| Longitud | $\delta L = 0,001\ \text{m}$ |
| Brazo de palanca | $r = 0,150\ \text{m}$ |

## 1. Cálculo del período experimental

Para cada cuerpo se calculó el promedio del semiperíodo:

$$
\overline{t}_{1/2}=\frac{1}{N}\sum_{i=1}^{N}t_i
$$

Luego se calculó la desviación estándar muestral:

$$
\sigma_t=\sqrt{\frac{\sum(t_i-\overline{t}_{1/2})^2}{N-1}}
$$

La desviación estándar de la media fue:

$$
\sigma_{\overline{t}}=\frac{\sigma_t}{\sqrt{N}}
$$

Como el período completo es $T=2\overline{t}_{1/2}$, la incertidumbre del período se propagó como:

$$
\delta T=2\sigma_{\overline{t}}
$$

### Esfera

Promedio del semiperíodo:

$$
\overline{t}_{1/2}=\frac{0{,}980+0{,}960+0{,}970+0{,}960+0{,}980+0{,}970+0{,}970+0{,}980+0{,}980+0{,}980}{10}=0{,}9730\ \text{s}
$$

Período:

$$
T=2(0{,}9730)=1{,}9460\ \text{s}
$$

Suma cuadrática:

$$
\sum(t_i-\overline{t})^2=0{,}000610\ \text{s}^2
$$

Desviación estándar:

$$
\sigma_t=\sqrt{\frac{0{,}000610}{9}}=0{,}008233\ \text{s}
$$

Desviación estándar de la media:

$$
\sigma_{\overline{t}}=\frac{0{,}008233}{\sqrt{10}}=0{,}002603\ \text{s}
$$

Incertidumbre del período:

$$
\delta T=2(0{,}002603)=0{,}005207\ \text{s}
$$

Resultado:

$$
T_{\text{esfera}}=(1{,}9460\pm0{,}0052)\ \text{s}
$$

### Disco

Promedio del semiperíodo:

$$
\overline{t}_{1/2}=\frac{0{,}890+0{,}890+0{,}890+0{,}890+0{,}890+0{,}890+0{,}890+0{,}890+0{,}890+0{,}890}{10}=0{,}8900\ \text{s}
$$

Período:

$$
T=2(0{,}8900)=1{,}7800\ \text{s}
$$

Como todas las mediciones fueron iguales en la tabla, la dispersión estadística registrada fue cero:

$$
\sum(t_i-\overline{t})^2=0
$$

$$
\sigma_t=0,\qquad \sigma_{\overline{t}}=0,\qquad \delta T=0
$$

Resultado:

$$
T_{\text{disco}}=(1{,}7800\pm0{,}0000)\ \text{s}
$$

### Cilindro

Promedio del semiperíodo:

$$
\overline{t}_{1/2}=\frac{0{,}500+0{,}500+0{,}480+0{,}480+0{,}520+0{,}500+0{,}500+0{,}500+0{,}500+0{,}500}{10}=0{,}4980\ \text{s}
$$

Período:

$$
T=2(0{,}4980)=0{,}9960\ \text{s}
$$

Suma cuadrática:

$$
\sum(t_i-\overline{t})^2=0{,}001160\ \text{s}^2
$$

Desviación estándar:

$$
\sigma_t=\sqrt{\frac{0{,}001160}{9}}=0{,}01135\ \text{s}
$$

Desviación estándar de la media:

$$
\sigma_{\overline{t}}=\frac{0{,}01135}{\sqrt{10}}=0{,}003590\ \text{s}
$$

Incertidumbre del período:

$$
\delta T=2(0{,}003590)=0{,}007180\ \text{s}
$$

Resultado:

$$
T_{\text{cilindro}}=(0{,}9960\pm0{,}0072)\ \text{s}
$$

### Varilla

Promedio del semiperíodo:

$$
\overline{t}_{1/2}=\frac{1{,}440+1{,}440+1{,}440+1{,}430+1{,}430+1{,}430+1{,}440+1{,}430+1{,}430+1{,}440}{10}=1{,}4350\ \text{s}
$$

Período:

$$
T=2(1{,}4350)=2{,}8700\ \text{s}
$$

Suma cuadrática:

$$
\sum(t_i-\overline{t})^2=0{,}000250\ \text{s}^2
$$

Desviación estándar:

$$
\sigma_t=\sqrt{\frac{0{,}000250}{9}}=0{,}005270\ \text{s}
$$

Desviación estándar de la media:

$$
\sigma_{\overline{t}}=\frac{0{,}005270}{\sqrt{10}}=0{,}001667\ \text{s}
$$

Incertidumbre del período:

$$
\delta T=2(0{,}001667)=0{,}003333\ \text{s}
$$

Resultado:

$$
T_{\text{varilla}}=(2{,}8700\pm0{,}0033)\ \text{s}
$$

### Resumen de períodos

| Cuerpo   | $\overline{t}_{1/2}$ (s) | $\sum(t_i-\overline{t})^2$ (s²) | $\sigma_t$ (s) | $\sigma_{\overline{t}}$ (s) |    $T\pm\delta T$ (s) |
| -------- | -------------------------: | --------------------------------: | ---------------: | ----------------------------: | ----------------------: |
| Esfera   |                     0,9730 |                          0,000610 |         0,008233 |                      0,002603 | $1{,}9460\pm0{,}0052$ |
| Disco    |                     0,8900 |                          0,000000 |         0,000000 |                      0,000000 | $1{,}7800\pm0{,}0000$ |
| Cilindro |                     0,4980 |                          0,001160 |          0,01135 |                      0,003590 | $0{,}9960\pm0{,}0072$ |
| Varilla  |                     1,4350 |                          0,000250 |         0,005270 |                      0,001667 | $2{,}8700\pm0{,}0033$ |

## 2. Constante torsional por regresión lineal

Para obtener la constante torsional $\kappa$, se usó la relación lineal entre torque y ángulo:

$$
\tau=\kappa\theta+b
$$

El torque se calculó como:

$$
\tau=Fr
$$

con brazo de palanca $r=0{,}150\ \text{m}$.

Los datos usados en el ajuste fueron:

| $i$ | $\theta$ (rad) | $F$ (N) | $\tau=Fr$ (N·m) | $\theta^2$ | $\theta\tau$ |
|---:|---:|---:|---:|---:|---:|
| 1 | $\pi/2=1{,}5708$ | 0,300 | 0,0450 | 2,4674 | 0,07069 |
| 2 | $\pi=3{,}1416$ | 0,400 | 0,0600 | 9,8696 | 0,1885 |
| 3 | $3\pi/2=4{,}7124$ | 0,500 | 0,0750 | 22,2066 | 0,3534 |
| 4 | $2\pi=6{,}2832$ | 0,600 | 0,0900 | 39,4784 | 0,5655 |

Sumatorias:

$$
\sum\theta=15{,}7080,
\qquad
\sum\tau=0{,}2700
$$

$$
\sum\theta^2=74{,}0220,
\qquad
\sum\theta\tau=1{,}1781
$$

La pendiente de la recta se calculó con:

$$
m=\frac{N\sum\theta\tau-(\sum\theta)(\sum\tau)}{N\sum\theta^2-(\sum\theta)^2}
$$

Sustituyendo:

$$
m=\frac{4(1{,}1781)-(15{,}7080)(0{,}2700)}{4(74{,}0220)-(15{,}7080)^2}
$$

$$
m=0{,}009549\ \text{N·m/rad}
$$

Por tanto:

$$
\kappa=0{,}009549\ \text{N·m/rad}
$$

El intercepto del ajuste fue:

$$
b=0{,}0300\ \text{N·m}
$$

La ecuación de ajuste queda:

$$
\tau=0{,}009549\theta+0{,}0300
$$

Con los datos del ajuste, la incertidumbre de la pendiente fue muy pequeña porque los puntos caen prácticamente sobre una recta:

$$
\delta\kappa=2{,}9435\times10^{-17}\ \text{N·m/rad}
$$

El coeficiente de correlación fue:

$$
r\approx1{,}0000
$$

Resultado de la constante torsional:

$$
\kappa=(0{,}009549\pm2{,}9435\times10^{-17})\ \text{N·m/rad}
$$

## 3. Momento de inercia experimental

La ecuación del péndulo de torsión es:

$$
T=2\pi\sqrt{\frac{I}{\kappa}}
$$

Despejando el momento de inercia:

$$
I=\frac{\kappa T^2}{4\pi^2}
$$

La incertidumbre se propagó con:

$$
\delta I=I\sqrt{\left(\frac{\delta\kappa}{\kappa}\right)^2+\left(\frac{2\delta T}{T}\right)^2}
$$

Como $\delta\kappa$ es extremadamente pequeña frente a $\kappa$, la contribución dominante en $\delta I$ proviene de $\delta T$.


### Esfera

$$
I=\frac{(0{,}009549)(1{,}9460)^2}{4\pi^2}
$$

$$
I=9{,}160\times10^{-4}\ \text{kg·m}^2
$$

Propagación:

$$
\delta I=(9{,}160\times10^{-4})\sqrt{\left(\frac{2{,}9435\times10^{-17}}{0{,}009549}\right)^2+\left(\frac{2(0{,}005207)}{1{,}9460}\right)^2}
$$

$$
\delta I=4{,}902\times10^{-6}\ \text{kg·m}^2
$$

Resultado:

$$
I_{\text{exp, esfera}}=(0{,}916\pm0{,}005)\times10^{-3}\ \text{kg·m}^2
$$

### Disco

$$
I=\frac{(0{,}009549)(1{,}7800)^2}{4\pi^2}
$$

$$
I=7{,}664\times10^{-4}\ \text{kg·m}^2
$$

Como $\delta T=0$ para el disco en los datos registrados:

$$
\delta I\approx0
$$

Resultado:

$$
I_{\text{exp, disco}}=(0{,}766\pm0{,}000)\times10^{-3}\ \text{kg·m}^2
$$

### Cilindro

$$
I=\frac{(0{,}009549)(0{,}9960)^2}{4\pi^2}
$$

$$
I=2{,}400\times10^{-4}\ \text{kg·m}^2
$$

Propagación:

$$
\delta I=(2{,}400\times10^{-4})\sqrt{\left(\frac{2{,}9435\times10^{-17}}{0{,}009549}\right)^2+\left(\frac{2(0{,}007180)}{0{,}9960}\right)^2}
$$

$$
\delta I=3{,}460\times10^{-6}\ \text{kg·m}^2
$$

Resultado:

$$
I_{\text{exp, cilindro}}=(0{,}240\pm0{,}003)\times10^{-3}\ \text{kg·m}^2
$$

### Varilla

$$
I=\frac{(0{,}009549)(2{,}8700)^2}{4\pi^2}
$$

$$
I=1{,}992\times10^{-3}\ \text{kg·m}^2
$$

Propagación:

$$
\delta I=(1{,}992\times10^{-3})\sqrt{\left(\frac{2{,}9435\times10^{-17}}{0{,}009549}\right)^2+\left(\frac{2(0{,}003333)}{2{,}8700}\right)^2}
$$

$$
\delta I=4{,}628\times10^{-6}\ \text{kg·m}^2
$$

Resultado:

$$
I_{\text{exp, varilla}}=(1{,}992\pm0{,}005)\times10^{-3}\ \text{kg·m}^2
$$

### Resumen de momentos experimentales

| Cuerpo | $T$ (s) | $\delta T$ (s) | $I_{\text{exp}}$ (kg·m²) | $\delta I_{\text{exp}}$ (kg·m²) |
|---|---:|---:|---:|---:|
| Esfera | 1,9460 | 0,0052 | $0{,}916\times10^{-3}$ | $0{,}005\times10^{-3}$ |
| Disco | 1,7800 | 0,0000 | $0{,}766\times10^{-3}$ | $0{,}000\times10^{-3}$ |
| Cilindro | 0,9960 | 0,0072 | $0{,}240\times10^{-3}$ | $0{,}003\times10^{-3}$ |
| Varilla | 2,8700 | 0,0033 | $1{,}992\times10^{-3}$ | $0{,}005\times10^{-3}$ |

## 4. Momento de inercia teórico

Se usaron las expresiones teóricas estándar para cuerpos rígidos con eje de rotación central:

| Cuerpo | Ecuación teórica |
|---|---|
| Esfera sólida | $I=\frac{2}{5}MR^2$ |
| Disco | $I=\frac{1}{2}MR^2$ |
| Cilindro | $I=\frac{1}{2}MR^2$ |
| Varilla | $I=\frac{1}{12}ML^2$ |

Para esfera, disco y cilindro, la incertidumbre se propagó como:

$$
\delta I=I\sqrt{\left(\frac{\delta M}{M}\right)^2+\left(\frac{2\delta R}{R}\right)^2}
$$

Para la varilla:

$$
\delta I=I\sqrt{\left(\frac{\delta M}{M}\right)^2+\left(\frac{2\delta L}{L}\right)^2}
$$

### Esfera

$$
I=\frac{2}{5}(0{,}8600)(0{,}0700)^2
$$

$$
I=1{,}686\times10^{-3}\ \text{kg·m}^2
$$

Propagación:

$$
\delta I=(1{,}686\times10^{-3})\sqrt{\left(\frac{0{,}001}{0{,}8600}\right)^2+\left(\frac{2(0{,}001)}{0{,}0700}\right)^2}
$$

$$
\delta I=4{,}820\times10^{-5}\ \text{kg·m}^2
$$

Resultado:

$$
I_{\text{teo, esfera}}=(1{,}686\pm0{,}048)\times10^{-3}\ \text{kg·m}^2
$$

### Disco

$$
I=\frac{1}{2}(0{,}2810)(0{,}1000)^2
$$

$$
I=1{,}405\times10^{-3}\ \text{kg·m}^2
$$

Propagación:

$$
\delta I=(1{,}405\times10^{-3})\sqrt{\left(\frac{0{,}001}{0{,}2810}\right)^2+\left(\frac{2(0{,}001)}{0{,}1000}\right)^2}
$$

$$
\delta I=2{,}854\times10^{-5}\ \text{kg·m}^2
$$

Resultado:

$$
I_{\text{teo, disco}}=(1{,}405\pm0{,}029)\times10^{-3}\ \text{kg·m}^2
$$

### Cilindro

$$
I=\frac{1}{2}(0{,}3910)(0{,}0400)^2
$$

$$
I=3{,}128\times10^{-4}\ \text{kg·m}^2
$$

Propagación:

$$
\delta I=(3{,}128\times10^{-4})\sqrt{\left(\frac{0{,}001}{0{,}3910}\right)^2+\left(\frac{2(0{,}001)}{0{,}0400}\right)^2}
$$

$$
\delta I=1{,}566\times10^{-5}\ \text{kg·m}^2
$$

Resultado:

$$
I_{\text{teo, cilindro}}=(0{,}313\pm0{,}016)\times10^{-3}\ \text{kg·m}^2
$$

### Varilla

$$
I=\frac{1}{12}(0{,}1330)(0{,}6000)^2
$$

$$
I=3{,}990\times10^{-3}\ \text{kg·m}^2
$$

Propagación:

$$
\delta I=(3{,}990\times10^{-3})\sqrt{\left(\frac{0{,}001}{0{,}1330}\right)^2+\left(\frac{2(0{,}001)}{0{,}6000}\right)^2}
$$

$$
\delta I=3{,}282\times10^{-5}\ \text{kg·m}^2
$$

Resultado:

$$
I_{\text{teo, varilla}}=(3{,}990\pm0{,}033)\times10^{-3}\ \text{kg·m}^2
$$

### Resumen de momentos teóricos

| Cuerpo | $I_{\text{teo}}$ (kg·m²) | $\delta I_{\text{teo}}$ (kg·m²) |
|---|---:|---:|
| Esfera | $1{,}686\times10^{-3}$ | $0{,}048\times10^{-3}$ |
| Disco | $1{,}405\times10^{-3}$ | $0{,}029\times10^{-3}$ |
| Cilindro | $0{,}313\times10^{-3}$ | $0{,}016\times10^{-3}$ |
| Varilla | $3{,}990\times10^{-3}$ | $0{,}033\times10^{-3}$ |

## 5. Inciso 6: Comparación entre momentos de inercia teóricos y experimentales

Para comparar los momentos de inercia obtenidos experimentalmente con los valores teóricos, se calcularon dos porcentajes:

1. La incertidumbre porcentual del valor experimental, que indica qué tan grande es la incertidumbre experimental respecto al valor medido.
2. El error porcentual, que indica qué tan separado está el valor experimental del valor teórico.

La incertidumbre porcentual se calculó comparando la incertidumbre del valor teórico con el valor experimental obtenido:

$$
I_p=\frac{\delta I_{\text{teo}}}{I_{\text{exp}}}\times100\%
$$

El error porcentual entre el valor experimental y el valor teórico se calculó con:

$$
E\%=\left|\frac{I_{\text{exp}}-I_{\text{teo}}}{I_{\text{teo}}}\right|100\%
$$

Como ejemplo, para la esfera:

$$
I_p=\frac{0{,}0482\times10^{-3}}{0{,}916\times10^{-3}}\times100\%=5{,}2632\%
$$

$$
E\%=\left|\frac{0{,}916\times10^{-3}-1{,}686\times10^{-3}}{1{,}686\times10^{-3}}\right|100\%=45{,}66\%
$$

El mismo procedimiento se aplicó para los demás cuerpos.

**Tabla 5: Comparación entre momentos de inercia teóricos y experimentales.**

| Cuerpo | $I_{\text{teo}}$ (kg·m²) | $I_{\text{exp}}$ (kg·m²) | $I_p$ (%) | $E\%$ (%) |
|---|---:|---:|---:|---:|---:|
| Esfera | 0,0016856 | 0,000916 | 5,26322059 | 45,657102 |
| Disco | 0,001405 | 0,00076639 | 3,724116159 | 45,4524404 |
| Cilindro | 0,0003128 | 0,00023996 | 6,530575051 | 23,2879519 |
| Varilla | 0,00399 | 0,00199239 | 1,647063084 | 50,0652887 |

Los valores experimentales resultaron menores que los teóricos en todos los cuerpos. Esto indica que existe una diferencia sistemática y no solo una dispersión aleatoria de los tiempos. La causa más probable no es la repetibilidad del cronometraje, porque algunas incertidumbres estadísticas son pequeñas; más bien puede estar asociada a la calibración de $\kappa$, al uso del intercepto en la regresión, a la alineación del eje de rotación, a rozamiento del sistema o a que las dimensiones efectivas de rotación no coincidan exactamente con las medidas geométricas usadas en los cálculos teóricos.

## 6. Análisis de resultados

### Pregunta 1

**Enunciado:** Con base en la ecuación (3), analice cómo afectaría al período de oscilación $T$ duplicar el momento de inercia $I$ de un cuerpo, manteniendo la constante de restauración $\kappa$ fija. Exprese el nuevo período $T'$ en términos del original $T$ y verifique su respuesta usando uno de los valores experimentales obtenidos en el cálculo 4.

**Respuesta:**

La ecuación del péndulo de torsión es:

$$
T=2\pi\sqrt{\frac{I}{\kappa}}
$$

Si la constante de restauración $\kappa$ se mantiene fija y se duplica el momento de inercia del cuerpo, entonces:

$$
I'=2I
$$

El nuevo período será:

$$
T'=2\pi\sqrt{\frac{I'}{\kappa}}
$$

Sustituyendo $I'=2I$:

$$
T'=2\pi\sqrt{\frac{2I}{\kappa}}
$$

Separando el factor $2$:

$$
T'=\sqrt{2}\left(2\pi\sqrt{\frac{I}{\kappa}}\right)
$$

Como:

$$
T=2\pi\sqrt{\frac{I}{\kappa}}
$$

entonces:

$$
T'=\sqrt{2}\,T
$$

Esto significa que, si el momento de inercia se duplica, el período no se duplica; aumenta por un factor de $\sqrt{2}$, aproximadamente:

$$
\sqrt{2}=1{,}4142
$$

Verificación usando el valor experimental de la esfera obtenido en el cálculo 4:

$$
T_{\text{esfera}}=1{,}9460\ \text{s}
$$

Si se duplicara su momento de inercia, el nuevo período sería:

$$
T'=\sqrt{2}(1{,}9460)
$$

$$
T'=2{,}7511\ \text{s}
$$

Por tanto, para la esfera el período pasaría de $1{,}9460\ \text{s}$ a aproximadamente $2{,}7511\ \text{s}$, manteniendo fija la constante $\kappa$.

### Pregunta 2

**Enunciado:** El disco y el cilindro macizo comparten la misma fórmula teórica para el momento de inercia:

$$
I=\frac{1}{2}MR^2
$$

Sin embargo, en el experimento los valores medidos de $T$ para ambos cuerpos son diferentes. Con base en sus resultados:

**a)** Explique a qué se debe esa diferencia, considerando las dimensiones y masas registradas en la Tabla 2.

**b)** Determine cuál de los dos cuerpos tiene mayor momento de inercia experimental y justifique si ese resultado es consistente con lo esperado teóricamente.

**Respuesta a):**

Aunque el disco y el cilindro macizo usan la misma expresión teórica,

$$
I=\frac{1}{2}MR^2
$$

sus momentos de inercia no tienen por qué ser iguales, porque dependen directamente de la masa $M$ y del cuadrado del radio $R^2$. Según la Tabla 2:

| Cuerpo | Masa $M$ (kg) | Radio $R$ (m) |
|---|---:|---:|
| Disco | 0,2810 | 0,1000 |
| Cilindro | 0,3910 | 0,0400 |

El disco tiene menor masa que el cilindro, pero posee un radio mucho mayor. Como el radio está elevado al cuadrado, este factor pesa bastante en el momento de inercia. Por eso, aunque el cilindro sea más masivo, su radio menor hace que su momento de inercia sea menor que el del disco.

Esto también explica la diferencia entre sus períodos experimentales. Como:

$$
T=2\pi\sqrt{\frac{I}{\kappa}}
$$

si $\kappa$ se mantiene fija, un mayor momento de inercia produce un mayor período de oscilación. Experimentalmente se obtuvo:

$$
T_{\text{disco}}=1{,}7800\ \text{s}
$$

$$
T_{\text{cilindro}}=0{,}9960\ \text{s}
$$

Por tanto, el disco tarda más en oscilar porque presenta mayor resistencia rotacional que el cilindro.

**Respuesta b):**

El cuerpo con mayor momento de inercia experimental es el disco. De los resultados experimentales:

$$
I_{\text{exp, disco}}=0{,}766\times10^{-3}\ \text{kg·m}^2
$$

$$
I_{\text{exp, cilindro}}=0{,}240\times10^{-3}\ \text{kg·m}^2
$$

Como:

$$
0{,}766\times10^{-3}>0{,}240\times10^{-3}
$$

el disco tiene mayor momento de inercia experimental.

Este resultado sí es consistente con lo esperado teóricamente. Los momentos de inercia teóricos fueron:

$$
I_{\text{teo, disco}}=1{,}405\times10^{-3}\ \text{kg·m}^2
$$

$$
I_{\text{teo, cilindro}}=0{,}313\times10^{-3}\ \text{kg·m}^2
$$

También teóricamente el disco resulta mayor que el cilindro. Por lo tanto, aunque los valores experimentales no coinciden exactamente con los teóricos, la tendencia física sí se conserva: el disco tiene mayor momento de inercia porque su radio es considerablemente mayor.

### Pregunta 3

**Enunciado:** Con base en los valores de $E\%$ e $I_p$ obtenidos, ¿cuál de los dos métodos resultó más preciso para determinar el momento de inercia? Justifique su respuesta.

**Respuesta:**

Para comparar los métodos se revisaron los valores de incertidumbre porcentual $I_p$ y de error porcentual $E\%$. El valor de $I_p$ indica la incertidumbre relativa asociada al cálculo, mientras que $E\%$ muestra qué tan alejado quedó el valor experimental respecto al valor teórico.

De acuerdo con la Tabla 5, los valores de $I_p$ fueron relativamente bajos para todos los cuerpos: 5,2632 % para la esfera, 3,7241 % para el disco, 6,5306 % para el cilindro y 1,6471 % para la varilla. Esto indica que, desde el punto de vista de la incertidumbre porcentual, el método presenta una precisión aceptable.

Sin embargo, los valores de $E\%$ fueron considerablemente mayores: 45,6571 % para la esfera, 45,4524 % para el disco, 23,2880 % para el cilindro y 50,0653 % para la varilla. Esto significa que, aunque la incertidumbre porcentual no fue muy grande, los valores experimentales quedaron bastante alejados de los valores teóricos.

Por tanto, el método con menor $I_p$ fue más preciso en términos de incertidumbre relativa; en este caso, la varilla presentó el menor $I_p$ con 1,6471 %. No obstante, si se considera la cercanía al valor teórico mediante $E\%$, el cilindro fue el resultado más cercano, con 23,2880 %. Esta diferencia muestra que precisión y exactitud no son lo mismo: un resultado puede tener baja incertidumbre porcentual, pero aun así estar alejado del valor teórico por errores sistemáticos en el montaje, la constante $\kappa$ o las mediciones geométricas.

### Comentario general de los resultados

La regresión lineal entre $\tau$ y $\theta$ presentó un coeficiente de correlación prácticamente igual a 1, por lo que los datos de torque y ángulo siguen una tendencia lineal. La pendiente obtenida fue $\kappa=0{,}009549\ \text{N·m/rad}$, que se usó como constante torsional del sistema.

Al comparar los momentos de inercia, el cilindro fue el cuerpo con menor error porcentual, aproximadamente 23,29 %. La esfera, el disco y la varilla presentaron errores cercanos o superiores al 45 %. Además, todos los momentos experimentales quedaron por debajo de los momentos teóricos, lo que refuerza la posibilidad de un error sistemático en la determinación de $\kappa$, en las medidas geométricas efectivas o en las condiciones de montaje.

## 7. Conclusiones

Se determinó la constante torsional del sistema mediante ajuste lineal de torque contra ángulo, obteniendo:

$$
\kappa=(0{,}009549\pm2{,}9435\times10^{-17})\ \text{N·m/rad}
$$

Se calcularon los períodos experimentales de la esfera, disco, cilindro y varilla a partir del promedio de diez semiperíodos. La incertidumbre del período se obtuvo mediante desviación estándar de la media y propagación por el factor $2$.

Los momentos de inercia experimentales obtenidos fueron:

$$
I_{\text{esfera}}=(0{,}916\pm0{,}005)\times10^{-3}\ \text{kg·m}^2
$$

$$
I_{\text{disco}}=(0{,}766\pm0{,}000)\times10^{-3}\ \text{kg·m}^2
$$

$$
I_{\text{cilindro}}=(0{,}240\pm0{,}003)\times10^{-3}\ \text{kg·m}^2
$$

$$
I_{\text{varilla}}=(1{,}992\pm0{,}005)\times10^{-3}\ \text{kg·m}^2
$$

Los momentos teóricos fueron mayores que los experimentales en todos los casos. Esta diferencia apunta a una fuente sistemática de error, especialmente porque la tendencia se repite para todos los cuerpos. Para mejorar el experimento convendría revisar la calibración de la constante torsional, repetir la medición de torque contra ángulo, considerar la incertidumbre instrumental del cronómetro y verificar que el eje de rotación coincida con el eje usado en las fórmulas teóricas.

En general, la práctica permitió aplicar el modelo del péndulo de torsión, estimar momentos de inercia experimentales, propagar incertidumbres y contrastar los resultados con expresiones teóricas para cuerpos rígidos.
