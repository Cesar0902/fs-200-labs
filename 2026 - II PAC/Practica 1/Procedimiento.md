# CÁLCULOS Y ANÁLISIS DE RESULTADOS

## 1. Período de oscilación e incertidumbre $\delta T$

Para cada cuerpo se registraron $N=10$ valores de semiperíodo. El período completo se calcula como:

$$
T = 2T_{prom}
$$

donde $T_{prom}$ es el promedio de los 10 semiperíodos.

La incertidumbre del promedio corresponde a la desviación estándar de la media:

$$
\sigma_{\bar{t}}=\frac{\sigma_t}{\sqrt{N}}
$$

La desviación estándar $\sigma_t$ se calcula manualmente a partir de:

$$
\sigma_t=\sqrt{\frac{\sum (T_i-T_{prom})^2}{N-1}}
$$

Como $T=2T_{prom}$, se propaga la incertidumbre multiplicando por 2:

$$
\delta T = 2\sigma_{\bar{t}}
$$

### Cálculos
| Objeto   | T_prom | Σ(Ti - Tprom)^2 | σₜ    | σₜ̄   | δT    |
| -------- | ------ | --------------- | ----- | ----- | ----- |
| Esfera   | 0,968  | 0,001           | 0,008 | 0,002 | 0,005 |
| Disco    | 0,890  | 0,000           | 0,006 | 0,002 | 0,004 |
| Cilindro | 0,488  | 0,000           | 0,003 | 0,001 | 0,002 |
| Varilla  | 1,427  | 0,001           | 0,011 | 0,003 | 0,007 |
### Períodos experimentales

$$
T_{\text{esfera}} = 1,935 \pm 0,005\ \text{s}
$$

$$
T_{\text{disco}} = 1,779 \pm 0,004\ \text{s}
$$

$$
T_{\text{cilindro}} = 0,976 \pm 0,002\ \text{s}
$$

$$
T_{\text{varilla}} = 2,854 \pm 0,007\ \text{s}
$$


## 2. Gráfica de torque en función del ángulo

Para determinar la constante de restauración torsional se graficó el torque $\tau$ en función del ángulo de giro $\theta$.

Los valores usados fueron los de la Tabla 1:

| $\theta$ (rad) | $\tau$ (N·m) |
| -------------: | -----------: |
| 1,57           | 0,03         |
| 3,14           | 0,06         |
| 4,71           | 0,09         |
| 6,28           | 0,12         |

La gráfica obtenida muestra una relación lineal entre $\theta$ y $\tau$, lo cual coincide con el comportamiento esperado para un sistema torsional:

$$
\tau = \kappa\theta
$$

![[2026 - II PAC/Practica 1/Referencias/grafica.png]]

## 3. Determinación de la constante de restauración $\kappa$

La constante de restauración $\kappa$ corresponde a la pendiente de la recta obtenida al ajustar los datos experimentales de $\tau$ contra $\theta$.

El ajuste lineal tiene la forma:

$$
y = mx + b
$$

donde:

- $y$ representa el torque $\tau$;
- $x$ representa el ángulo $\theta$;
- $m$ es la pendiente de la recta;
- $b$ es el intercepto.

Según la plantilla de regresión lineal:

| Magnitud | Valor |
| -------- | ----: |
| $N$ | 4 |
| $m$ | 0,019099 |
| $\Delta m$ | 0,000000 |
| $b$ | 0,000000 |
| $r$ | 1,000000 |

Por tanto, la ecuación experimental queda:

$$
\tau = 0,0191\theta
$$

El intercepto indicado por la gráfica es aproximadamente $-7\times10^{-17}$, que se considera cero por ser despreciable frente a los valores medidos.

Como en el modelo torsional se cumple que $\tau = \kappa\theta$, entonces:

$$
\kappa = m
$$

Por la misma razón, la incertidumbre de la constante de restauración corresponde a la incertidumbre de la pendiente:

$$
\delta\kappa = \Delta m
$$

Por lo tanto:

$$
\kappa = 0,0191 \pm 0,0000\ \text{N·m/rad}
$$

El valor $\Delta m = 0,000000$ aparece porque los puntos experimentales usados en la plantilla se ajustan perfectamente a una recta. Por eso la plantilla no detecta dispersión respecto al ajuste lineal.

El coeficiente de correlación $r=1,000000$ confirma ese ajuste lineal perfecto para los datos utilizados.

![[regresion-lineal-simple.png]]

## 4. Momento de inercia experimental

Para calcular el momento de inercia experimental se parte de la ecuación del período de un sistema de torsión:

$$
T = 2\pi\sqrt{\frac{I}{\kappa}}
$$

Despejando el momento de inercia:

$$
I_{exp}=\frac{\kappa T^2}{4\pi^2}
$$

Como $I_{exp}$ depende de $\kappa$ y de $T$, su incertidumbre se propaga mediante:

$$
\delta I_{exp}=I_{exp}\sqrt{\left(\frac{\delta\kappa}{\kappa}\right)^2+\left(2\frac{\delta T}{T}\right)^2}
$$

En este caso se usan los valores obtenidos anteriormente:

$$
\kappa = 0,0191\ \text{N·m/rad}
$$

$$
\delta\kappa = 0,0000\ \text{N·m/rad}
$$

Como la plantilla de regresión lineal dio $\Delta m = 0,000000$, la contribución de $\delta\kappa$ queda nula en este cálculo. Por eso, la incertidumbre de $I_{exp}$ queda determinada por la incertidumbre del período $\delta T$.

Los cálculos de este inciso quedaron parametrizados en el archivo `inciso4_momento_inercia_experimental.xlsx`.

### Cálculos

| Cuerpo | $T$ (s) | $\delta T$ (s) | $I_{exp}$ (kg·m²) | $\delta I_{exp}$ (kg·m²) |
| ------ | ------: | -------------: | ----------------: | -----------------------: |
| Esfera | 1,935 | 0,005 | $1,811\times10^{-3}$ | $9,36\times10^{-6}$ |
| Disco | 1,779 | 0,004 | $1,531\times10^{-3}$ | $6,89\times10^{-6}$ |
| Cilindro | 0,976 | 0,002 | $4,608\times10^{-4}$ | $1,89\times10^{-6}$ |
| Varilla | 2,854 | 0,007 | $3,941\times10^{-3}$ | $1,93\times10^{-5}$ |

### Momentos de inercia experimentales

$$
I_{exp,\text{esfera}} = (1,811 \pm 0,009)\times10^{-3}\ \text{kg·m}^2
$$

$$
I_{exp,\text{disco}} = (1,531 \pm 0,007)\times10^{-3}\ \text{kg·m}^2
$$

$$
I_{exp,\text{cilindro}} = (4,608 \pm 0,019)\times10^{-4}\ \text{kg·m}^2
$$

$$
I_{exp,\text{varilla}} = (3,941 \pm 0,019)\times10^{-3}\ \text{kg·m}^2
$$

## 5. Momento de inercia teórico

Para calcular el momento de inercia teórico se usan los datos de masa, radio y longitud registrados en la Tabla 2, junto con las fórmulas del marco teórico para cada geometría.

Para la esfera:

$$
I_{teo}=\frac{2}{5}MR^2
$$

Para el disco y el cilindro macizo:

$$
I_{teo}=\frac{1}{2}MR^2
$$

Para la varilla:

$$
I_{teo}=\frac{1}{12}ML^2
$$

Como las variables medidas poseen incertidumbre, se propaga el error considerando que el momento de inercia depende de la masa y de una dimensión elevada al cuadrado. Para esfera, disco y cilindro:

$$
\delta I_{teo}=I_{teo}\sqrt{\left(\frac{\delta M}{M}\right)^2+\left(2\frac{\delta R}{R}\right)^2}
$$

Para la varilla:

$$
\delta I_{teo}=I_{teo}\sqrt{\left(\frac{\delta M}{M}\right)^2+\left(2\frac{\delta L}{L}\right)^2}
$$

Los valores utilizados fueron:

$$
\delta M = 0,001\ \text{kg}
$$

$$
\delta R = 0,001\ \text{m}
$$

$$
\delta L = 0,001\ \text{m}
$$

### Cálculos

| Cuerpo   | Fórmula usada      |    $I_{teo}$ (kg·m²) | $\delta I_{teo}$ (kg·m²) |
| -------- | ------------------ | -------------------: | -----------------------: |
| Esfera   | $\frac{2}{5}MR^2$  | $1,686\times10^{-3}$ |       $4,8\times10^{-5}$ |
| Disco    | $\frac{1}{2}MR^2$  | $1,571\times10^{-3}$ |       $3,0\times10^{-5}$ |
| Cilindro | $\frac{1}{2}MR^2$  |  $4,89\times10^{-4}$ |       $2,0\times10^{-5}$ |
| Varilla  | $\frac{1}{12}ML^2$ | $3,876\times10^{-3}$ |       $3,2\times10^{-5}$ |

### Momentos de inercia teóricos

$$
I_{teo,\text{esfera}} = (1,686 \pm 0,048)\times10^{-3}\ \text{kg·m}^2
$$

$$
I_{teo,\text{disco}} = (1,571 \pm 0,030)\times10^{-3}\ \text{kg·m}^2
$$

$$
I_{teo,\text{cilindro}} = (0,489 \pm 0,020)\times10^{-3}\ \text{kg·m}^2
$$

$$
I_{teo,\text{varilla}} = (3,876 \pm 0,032)\times10^{-3}\ \text{kg·m}^2
$$

## 6. Error porcentual e incertidumbre porcentual

En este inciso se comparan los momentos de inercia experimentales obtenidos en el inciso 4 con los momentos de inercia teóricos calculados en el inciso 5. La comparación se hace mediante dos cantidades porcentuales:

- el error porcentual, que indica qué tan alejado está el valor experimental del valor teórico;
- la incertidumbre porcentual, que expresa la incertidumbre del valor experimental en relación con su propio valor.

Primero se toma como referencia el momento de inercia teórico, ya que este representa el valor esperado según el modelo geométrico de cada cuerpo. Por eso, el error porcentual se calcula dividiendo la diferencia absoluta entre el valor teórico y el experimental entre el valor teórico:

$$
E_{\%}=\left|\frac{I_{teo}-I_{exp}}{I_{teo}}\right|\times100
$$

El valor absoluto se utiliza porque interesa la magnitud de la diferencia, no si el valor experimental resultó mayor o menor que el valor teórico.

Luego se calcula la incertidumbre porcentual del momento de inercia experimental. Para esto se divide la incertidumbre absoluta $\delta I_{exp}$ entre el momento de inercia experimental $I_{exp}$ y se multiplica por 100:

$$
I_p=\frac{\delta I_{exp}}{I_{exp}}\times100
$$

De esta forma, ambos resultados quedan expresados en porcentaje y se pueden comparar más fácilmente entre los distintos cuerpos.

### Desarrollo de cálculos

#### Esfera:

$$
I_{teo}=0,0016856\ \text{kg·m}^2
$$

$$
I_{exp}=0,0018121\ \text{kg·m}^2
$$

$$
\delta I_{exp}=4,8211\times10^{-5}\ \text{kg·m}^2
$$

Entonces, el error porcentual es:

$$
E_{\%}=\left|\frac{0,0016856-0,0018121}{0,0016856}\right|\times100
$$

$$
E_{\%}=7,505\%
$$

Y la incertidumbre porcentual es:

$$
I_p=\frac{4,8211\times10^{-5}}{0,0018121}\times100
$$

$$
I_p=2,661\%
$$

#### Disco

$$
I_{teo}=0,0015711\ \text{kg·m}^2
$$

$$
I_{exp}=0,0015311\ \text{kg·m}^2
$$

$$
\delta I_{exp}=3,0427\times10^{-5}\ \text{kg·m}^2
$$

Entonces, el error porcentual es:

$$
E_{\%}=\left|\frac{0,0015711-0,0015311}{0,0015711}\right|\times100
$$

$$
E_{\%}=2,546\%
$$

Y la incertidumbre porcentual es:

$$
I_p=\frac{3,0427\times10^{-5}}{0,0015311}\times100
$$

$$
I_p=1,987\%
$$

#### Cilindro:

$$
I_{teo}=0,0004888\ \text{kg·m}^2
$$

$$
I_{exp}=0,0004610\ \text{kg·m}^2
$$

$$
\delta I_{exp}=1,9600\times10^{-5}\ \text{kg·m}^2
$$

Entonces, el error porcentual es:

$$
E_{\%}=\left|\frac{0,0004888-0,0004610}{0,0004888}\right|\times100
$$

$$
E_{\%}=5,674\%
$$

Y la incertidumbre porcentual es:

$$
I_p=\frac{1,9600\times10^{-5}}{0,0004610}\times100
$$

$$
I_p=4,251\%
$$

#### Varilla:
Lo
$$
I_{teo}=0,0038755\ \text{kg·m}^2
$$

$$
I_{exp}=0,0039405\ \text{kg·m}^2
$$

$$
\delta I_{exp}=3,1849\times10^{-5}\ \text{kg·m}^2
$$

Entonces, el error porcentual es:

$$
E_{\%}=\left|\frac{0,0038755-0,0039405}{0,0038755}\right|\times100
$$

$$
E_{\%}=1,676\%
$$

Y la incertidumbre porcentual es:

$$
I_p=\frac{3,1849\times10^{-5}}{0,0039405}\times100
$$

$$
I_p=0,808\%
$$

### Cálculos

| Cuerpo   | $I_{teo}$ (kg·m²) | $I_{exp}$ (kg·m²) | $I_p$ (%) | $E_{\%}$ (%) |
| -------- | ----------------: | ----------------: | --------: | ------------: |
| Esfera   | 0,0016856         | 0,0018121         | 2,661     | 7,505         |
| Disco    | 0,0015711         | 0,0015311         | 1,987     | 2,546         |
| Cilindro | 0,0004888         | 0,0004610         | 4,251     | 5,674         |
| Varilla  | 0,0038755         | 0,0039405         | 0,808     | 1,676         |

### Resultados

$$
E_{\%,\text{esfera}}=7,505\%,\qquad I_{p,\text{esfera}}=2,661\%
$$

$$
E_{\%,\text{disco}}=2,546\%,\qquad I_{p,\text{disco}}=1,987\%
$$

$$
E_{\%,\text{cilindro}}=5,674\%,\qquad I_{p,\text{cilindro}}=4,251\%
$$

$$
E_{\%,\text{varilla}}=1,676\%,\qquad I_{p,\text{varilla}}=0,808\%
$$

# ANÁLISIS DE RESULTADOS

## 1. Efecto de duplicar el momento de inercia sobre el período

La ecuación del período para un sistema de torsión es:

$$
T=2\pi\sqrt{\frac{I}{\kappa}}
$$

Si se duplica el momento de inercia y la constante de restauración $\kappa$ se mantiene fija, entonces:

$$
I'=2I
$$

Sustituyendo en la ecuación del período:

$$
T'=2\pi\sqrt{\frac{I'}{\kappa}}
$$

$$
T'=2\pi\sqrt{\frac{2I}{\kappa}}
$$

Como el factor 2 está dentro de la raíz cuadrada:

$$
T'=\sqrt{2}\left(2\pi\sqrt{\frac{I}{\kappa}}\right)
$$

Por lo tanto:

$$
T'=\sqrt{2}\,T
$$

Esto significa que, al duplicar el momento de inercia, el período no se duplica, sino que aumenta por un factor de $\sqrt{2}\approx1,414$.

Usando como ejemplo la esfera, cuyo período experimental fue:

$$
T_{\text{esfera}}=1,935\ \text{s}
$$

El nuevo período sería:

$$
T'=\sqrt{2}(1,935)
$$

$$
T'=2,737\ \text{s}
$$

Por tanto, si el momento de inercia de la esfera se duplicara, su período aumentaría aproximadamente de $1,935\ \text{s}$ a $2,737\ \text{s}$.

## 2. Comparación entre el disco y el cilindro macizo

El disco y el cilindro macizo tienen la misma expresión teórica para el momento de inercia:

$$
I=\frac{1}{2}MR^2
$$

Sin embargo, sus períodos experimentales fueron diferentes:

$$
T_{\text{disco}}=1,779\ \text{s}
$$

$$
T_{\text{cilindro}}=0,976\ \text{s}
$$

### a) Causa de la diferencia en los períodos

La diferencia se debe a que, aunque ambos cuerpos obedecen la misma fórmula, sus masas y radios no son iguales. Según los datos de la Tabla 2:

| Cuerpo | Masa (kg) | Radio (m) |
| ------ | --------: | --------: |
| Disco | 0,285 | 0,105 |
| Cilindro | 0,391 | 0,050 |

El cilindro tiene mayor masa que el disco, pero su radio es mucho menor. Como el radio aparece elevado al cuadrado en la expresión del momento de inercia, el efecto del radio domina sobre el efecto de la masa.

Por eso, aunque el cilindro sea más masivo, su momento de inercia resulta menor que el del disco. Esto también explica que su período sea menor, ya que:

$$
T\propto\sqrt{I}
$$

Es decir, un cuerpo con menor momento de inercia presenta un menor período de oscilación.

### b) Mayor momento de inercia experimental

Los momentos de inercia experimentales fueron:

$$
I_{exp,\text{disco}}=1,5311\times10^{-3}\ \text{kg·m}^2
$$

$$
I_{exp,\text{cilindro}}=4,6102\times10^{-4}\ \text{kg·m}^2
$$

Por lo tanto, el disco tiene mayor momento de inercia experimental que el cilindro.

Este resultado es consistente con lo esperado teóricamente, porque los momentos de inercia teóricos fueron:

$$
I_{teo,\text{disco}}=1,5711\times10^{-3}\ \text{kg·m}^2
$$

$$
I_{teo,\text{cilindro}}=4,8875\times10^{-4}\ \text{kg·m}^2
$$

En ambos casos, tanto experimental como teóricamente, el disco presenta un momento de inercia mayor. Esto confirma que el radio mayor del disco influye de forma importante en la resistencia del cuerpo a cambiar su estado de rotación.

## 3. Precisión de los métodos

Para comparar la precisión de los resultados se consideran los valores de incertidumbre porcentual $I_p$ y los errores porcentuales $E_{\%}$ obtenidos.

Los errores porcentuales fueron:

| Cuerpo | $E_{\%}$ (%) |
| ------ | -----------: |
| Esfera | 7,505 |
| Disco | 2,546 |
| Cilindro | 5,674 |
| Varilla | 1,676 |

Estos valores muestran que existe una buena concordancia entre el método experimental y el método teórico, ya que todos los errores porcentuales son menores al 8 %. La varilla presentó la mejor concordancia, con un error de $1,676\%$, mientras que la esfera presentó la mayor diferencia, con $7,505\%$.

Las incertidumbres porcentuales experimentales fueron:

| Cuerpo | $I_p$ (%) |
| ------ | --------: |
| Esfera | 2,661 |
| Disco | 1,987 |
| Cilindro | 4,251 |
| Varilla | 0,808 |

En general, el método teórico resulta ligeramente más preciso porque depende principalmente de mediciones directas de masa, radio y longitud, cuyas incertidumbres instrumentales son pequeñas. El método experimental depende además del período de oscilación y de la constante de restauración del resorte, por lo que puede acumular más fuentes de incertidumbre.

Sin embargo, los resultados experimentales fueron bastante cercanos a los valores teóricos. Por eso, se puede afirmar que el método experimental fue consistente, aunque el método teórico presentó una precisión ligeramente mayor para la mayoría de los cuerpos.

# CONCLUSIONES

- Se comprobó que el período de oscilación de un sistema torsional depende del momento de inercia del cuerpo. Al aumentar el momento de inercia, el período también aumenta, siguiendo la relación $T\propto\sqrt{I}$.

- La constante de restauración del resorte se obtuvo a partir de la relación lineal entre el torque y el ángulo de giro. La gráfica confirmó que el torque aumenta proporcionalmente con el desplazamiento angular, de acuerdo con el modelo $\tau=\kappa\theta$.

- Los momentos de inercia experimentales presentaron buena concordancia con los momentos de inercia teóricos. Los errores porcentuales fueron relativamente bajos, siendo la varilla el cuerpo con menor error porcentual y la esfera el cuerpo con mayor diferencia entre ambos métodos.

- La diferencia entre el disco y el cilindro demuestra la importancia del radio en el momento de inercia. Aunque el cilindro tenía mayor masa, el disco presentó mayor momento de inercia debido a que su radio era mayor y esta variable influye cuadráticamente en la expresión $I=\frac{1}{2}MR^2$.

- El método teórico resultó ligeramente más preciso porque se basa en mediciones geométricas directas con incertidumbres pequeñas. Aun así, el método experimental permitió verificar adecuadamente el comportamiento torsional del sistema y produjo valores cercanos a los esperados.
