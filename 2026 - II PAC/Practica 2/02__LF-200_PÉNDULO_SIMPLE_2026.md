# Práctica #3: Péndulo simple

**Universidad Nacional Autónoma de Honduras**  
**Departamento de Física | UNAH-Cortés**  
**FS200**

---

## Objetivos

1. Determinar el periodo en función de la longitud ($L$) del hilo para pequeñas desviaciones.
2. Calcular de forma experimental el valor de la aceleración de la gravedad.
3. Determinar el periodo en función de la desviación angular.

## Aparatos y materiales

- Esfera metálica
- Hilo
- Metro graduado
- Soporte
- Cronómetro

---

## Marco teórico

Consideremos un péndulo simple, como el representado en la **Figura 1**. Si desplazamos la partícula desde la posición de equilibrio hasta que el hilo forme un ángulo $\theta$ con la vertical, y luego la abandonamos partiendo del reposo, el péndulo oscilará en un plano vertical bajo la acción de la gravedad.

Las oscilaciones tendrán lugar entre las posiciones extremas $\theta$ y $-\theta$, simétricas respecto a la vertical, a lo largo de un arco de circunferencia cuyo radio es la longitud del hilo $L$. El movimiento es periódico, pero no podemos asegurar que sea armónico.

> **Figura 1.** Diagrama de fuerzas para un péndulo simple.

Para determinar la naturaleza de las oscilaciones se debe escribir la ecuación del movimiento de la partícula. La partícula se mueve sobre un arco de circunferencia bajo la acción de dos fuerzas: su propio peso ($mg$) y la tensión del hilo ($T$), siendo la fuerza motriz la componente tangencial del peso.

Aplicando la segunda ley de Newton obtenemos:

$$
F_t = -mg\sin\theta = ma_t
$$

El signo negativo indica que la fuerza tangencial tiene siempre sentido opuesto al desplazamiento, por lo que actúa como fuerza restauradora.

Al tratarse de un movimiento circular, podemos escribir la aceleración tangencial en términos de la aceleración angular y la longitud del péndulo:

$$
a_t = \ell\ddot{\theta}
$$

Por lo tanto, la ecuación diferencial del movimiento es:

$$
-mg\sin\theta = m\ell\ddot{\theta}
\tag{1}
$$

$$
\ell\ddot{\theta} + g\sin\theta = 0
\tag{2}
$$

### Pequeñas oscilaciones

La ecuación diferencial anterior no corresponde a un movimiento armónico simple (M.A.S.) debido a la presencia de la función seno. Por ello, en general, el movimiento del péndulo simple no es armónico simple.

Si consideramos únicamente oscilaciones de pequeña amplitud, de modo que el ángulo $\theta$ sea siempre suficientemente pequeño, entonces el valor de $\sin\theta$ será muy próximo al valor de $\theta$ expresado en radianes.

**Tabla 1. Comparación entre $\theta$ y $\sin\theta$ para diversos ángulos**

| $\theta$ (°) | $\theta$ (rad) | $\sin\theta$ | Dif. % |
|------------:|---------------:|-------------:|-------:|
| 0  | 0.00000 | 0.00000 | 0.00 |
| 2  | 0.03491 | 0.03490 | 0.02 |
| 5  | 0.08727 | 0.08716 | 0.13 |
| 10 | 0.17453 | 0.17365 | 0.51 |
| 15 | 0.26180 | 0.25882 | 1.15 |
| 20 | 0.34907 | 0.34202 | 2.06 |
| 25 | 0.43633 | 0.42262 | 3.25 |
| 30 | 0.52360 | 0.50000 | 4.72 |

Por lo tanto, para oscilaciones pequeñas podemos decir que:

$$
\sin\theta \approx \theta
$$

Así, la ecuación diferencial se reduce a:

$$
\ddot{\theta} + \frac{g}{\ell}\theta = 0
\tag{3}
$$

Esta ecuación diferencial es matemáticamente idéntica a la ecuación diferencial correspondiente al M.A.S., aunque ahora nos referimos al movimiento angular en lugar del movimiento rectilíneo. Su solución es:

$$
\theta(t) = \theta_{\max}\sin(\omega t + \phi)
\tag{4}
$$

donde $\omega$ es la frecuencia angular de las oscilaciones. A partir de ella se determina el periodo:

$$
\omega = \sqrt{\frac{g}{\ell}}
\tag{5}
$$

$$
T = 2\pi\sqrt{\frac{\ell}{g}}
\tag{6}
$$

Las magnitudes $\theta_{\max}$ y $\phi$ son constantes determinadas por las condiciones iniciales; corresponden a la amplitud angular y a la fase inicial del movimiento. Ambas tienen dimensiones de ángulo plano.

En general, para un cuerpo oscilando:

$$
T = \frac{t(s)}{N^\circ\text{ de oscilaciones}}
$$

### Oscilaciones de mayor amplitud

Para oscilaciones con una amplitud muy grande no se puede asumir que $\sin\theta \approx \theta$. Por lo tanto, la ecuación para el periodo se ve afectada por la desviación angular que se le imparta al sistema.

La ecuación para calcular el periodo se vuelve:

$$
T(\theta) = T_0\left[1 + \frac{1}{2^2}\sin^2\left(\frac{\theta}{2}\right) + \left(\frac{1\times3}{2\times4}\right)^2\sin^4\left(\frac{\theta}{2}\right) + \cdots \right]
$$

También puede expresarse como:

$$
T(\theta) = T_0\sum_{n=0}^{\infty}\left[\frac{(2n)!}{2^{2n}(n!)^2}\right]^2\sin^{2n}\left(\frac{\theta}{2}\right)
$$

De esta expresión solo nos interesan los primeros dos términos, debido a que son los que más afectan el valor del periodo. A partir del tercer término, las aportaciones no son significativas. Por ello, la ecuación del periodo queda aproximadamente como:

$$
T(\theta) = T_0\left[1 + \frac{1}{4}\sin^2\left(\frac{\theta}{2}\right)\right]
\tag{7}
$$

Medir esta desviación angular podría ser difícil sin un transportador. Sin embargo, se pueden utilizar relaciones trigonométricas. A partir de la **Figura 2** se obtiene:

$$
\sin\theta = \frac{X}{L}
\tag{8}
$$

$$
\theta = \arcsin\left(\frac{X}{L}\right)
\tag{9}
$$

> **Figura 2.** Relación geométrica entre $X$, $L$ y $\theta$.

---

## Procedimiento experimental

### Oscilaciones pequeñas

Con el péndulo ya montado en el soporte, como lo muestra la **Figura 1**, se debe medir el periodo de oscilación en función de la longitud. Si el hilo es nuevo, será conveniente dejar suspendida la esfera durante algunos minutos para que el hilo se alargue.

> **Figura 3.** Montaje de un péndulo simple de longitud $L$.

1. Mida la longitud del péndulo y anótela en la **Tabla 2**.
2. Levante la esfera y dele un pequeño desplazamiento; trate de no superar los $15^\circ$ y asegúrese de que esté bien alineada con su posición de equilibrio.
3. Suelte la esfera y tome el tiempo que le toma al péndulo completar **20 oscilaciones**, con ayuda de un cronómetro digital.
4. Verifique que el péndulo haya oscilado en línea recta y no formando una elipse. Si ocurrió esto último, repita la medición.
5. Cambie la longitud del péndulo y realice nuevas mediciones hasta completar la **Tabla 2**.

### Oscilaciones de mayor amplitud

Ahora se medirá cómo varía el periodo a mayor amplitud. Para esto, se mantendrá fija la longitud del péndulo y se variará la desviación angular.

1. Mida la longitud del péndulo y anote el valor debajo de la **Tabla 3**.
2. Alce la masa colgante hasta que se haya movido una distancia horizontal ($X$) igual a **5 cm**, tal como lo muestra la **Figura 2**. Esta distancia debe medirse con la regla colocada horizontalmente.
3. Suelte la masa y tome el tiempo que le toma al péndulo completar **10 oscilaciones**, con ayuda de un cronómetro digital.
4. Verifique que el péndulo haya oscilado en línea recta y no formando una elipse. Si ocurrió esto último, repita la medición. Registre los valores en la **Tabla 3**.
5. Alce la masa 5 cm más horizontalmente y realice nuevas mediciones hasta completar la **Tabla 3**.

---

## Tablas de datos

**Tabla 2. Periodo en función de la longitud del péndulo**

Número de oscilaciones: **20**

| N.° | $L$ (m) | $t$ (s) | $T$ (s) |
|----:|--------|--------:|--------:|
| 1 | 0,20 | 18,11 | 0,9055 |
| 2 | 0,40 | 24,64 | 1,2320 |
| 3 | 0,60 | 30,43 | 1,5215 |
| 4 | 0,80 | 35,32 | 1,7660 |
| 5 | 1,00 | 39,81 | 1,9905 |

El periodo se calculó mediante:

$$
T = \frac{t}{20}
$$

**Tabla 3. Periodo en función de la variación angular**

Número de oscilaciones: **10**  
Longitud fija: $L = 1,00\ \text{m}$

| N.° | $X$ (m) | $t$ (s) | $T$ (s) | $\theta$ (°) | $\sin^2(\theta/2)$ |
|----:|--------|--------:|--------:|-------------:|--------------------:|
| 1 | 0,05 | 19,80 | 1,980 | 2,87° | 0,000625 |
| 2 | 0,10 | 20,11 | 2,011 | 5,74° | 0,002506 |
| 3 | 0,15 | 20,21 | 2,021 | 8,63° | 0,005661 |
| 4 | 0,20 | 20,16 | 2,016 | 11,54° | 0,010102 |
| 5 | 0,25 | 20,30 | 2,030 | 14,48° | 0,015382 |
| 6 | 0,30 | 20,31 | 2,031 | 17,46° | 0,023036 |

El periodo y el ángulo se calcularon mediante:

$$
T = \frac{t}{10}
$$

$$
\theta = \sin^{-1}\left(\frac{X}{L}\right)
$$

Los valores de $\sin^2(\theta/2)$ se transcribieron tal como aparecen en la pizarra.

---

## Cálculos

### 1. Gráfico de $T$ en función de $L$

Con los datos de la **Tabla 2**, se grafica el periodo $T$ en función de la longitud $L$ del péndulo.

**Tabla para la gráfica 1: $T$ en función de $L$**

| $L$ (m) | $T$ (s) |
|--------:|--------:|
| 0,20 | 0,9055 |
| 0,40 | 1,2320 |
| 0,60 | 1,5215 |
| 0,80 | 1,7660 |
| 1,00 | 1,9905 |

Al graficar estos puntos se observa que el periodo aumenta cuando aumenta la longitud del péndulo. Esta relación no es completamente lineal, ya que teóricamente:

$$
T = 2\pi\sqrt{\frac{L}{g}}
$$

Por lo tanto, $T$ depende de la raíz cuadrada de $L$.

### 2. Linealización de los datos

Para linealizar la relación se eleva al cuadrado la ecuación del periodo:

$$
T = 2\pi\sqrt{\frac{L}{g}}
$$

$$
T^2 = \frac{4\pi^2}{g}L
$$

De esta forma, se grafica $T^2$ en función de $L$.

**Tabla para la gráfica 2: $T^2$ en función de $L$**

| $L$ (m) | $T$ (s) | $T^2$ (s²) |
| ------: | ------: | ---------: |
|    0,20 |  0,9055 |     0,8199 |
|    0,40 |  1,2320 |     1,5178 |
|    0,60 |  1,5215 |     2,3150 |
|    0,80 |  1,7660 |     3,1188 |
|    1,00 |  1,9905 |     3,9621 |

Los valores de $T$ se obtuvieron dividiendo el tiempo medido entre el número de oscilaciones usadas en la tabla:

$$
T = \frac{t}{20}
$$

Por ejemplo, para la cuarta medición:

$$
T = \frac{35,32}{20} = 1,766\ \text{s}
$$

$$
T^2 = (1,766)^2 = 3,1188\ \text{s}^2
$$

### 3. Ajuste lineal para $T^2$ en función de $L$

Según la ecuación teórica del péndulo simple:

$$
T^2 = \frac{4\pi^2}{g}L
$$

esta relación tiene la forma:

$$
y = Bx
$$

Es decir, corresponde al modelo lineal **sin intercepto** indicado en la guía de regresión:

$$
B = \frac{\sum x_i y_i}{\sum x_i^2}
$$

Para este caso:

$$
x = L
$$

$$
y = T^2
$$

Por lo tanto, la pendiente experimental es:

$$
B = \frac{\sum L_iT_i^2}{\sum L_i^2}
$$

Se construye la siguiente tabla auxiliar:

| $L$ (m) | $T^2$ (s²) | $LT^2$ | $L^2$ |
|--------:|-----------:|-------:|------:|
| 0,20 | 0,8199 | 0,1640 | 0,0400 |
| 0,40 | 1,5178 | 0,6071 | 0,1600 |
| 0,60 | 2,3150 | 1,3890 | 0,3600 |
| 0,80 | 3,1188 | 2,4950 | 0,6400 |
| 1,00 | 3,9621 | 3,9621 | 1,0000 |
| **Total** | | **8,6172** | **2,2000** |

Sustituyendo en la fórmula:

$$
B = \frac{8,6172}{2,2000}
$$

$$
B = 3,917\ \text{s}^2/\text{m}
$$

Así, la ecuación de mejor ajuste queda:

$$
T^2 = 3,917L
$$

Para la incertidumbre de la pendiente se usa:

$$
\sigma_B = \frac{\sigma_y}{\sqrt{\sum x_i^2}}
$$

con:

$$
\sigma_y = \sqrt{\frac{\sum (y_i - Y_i)^2}{N - 1}}
$$

El ajuste da:

$$
\sigma_y = 0,0425
$$

$$
\sigma_B = \frac{0,0425}{\sqrt{2,2000}} = 0,029\ \text{s}^2/\text{m}
$$

Por lo tanto:

$$
B = (3,917 \pm 0,029)\ \text{s}^2/\text{m}
$$

### 4. Valor de la aceleración de la gravedad usando la pendiente

De la ecuación linealizada:

$$
T^2 = \frac{4\pi^2}{g}L
$$

La pendiente cumple que:

$$
B = \frac{4\pi^2}{g}
$$

Despejando $g$:

$$
g = \frac{4\pi^2}{B}
$$

Sustituyendo la pendiente experimental:

$$
g = \frac{4\pi^2}{3,917}
$$

$$
g = 10,08\ \text{m/s}^2
$$

Considerando la incertidumbre obtenida del ajuste lineal:

   $$
   g = (10,08 \pm 0,07)\ \text{m/s}^2
   $$

### 5. Gráfico de $T$ en función de $\sin^2(\theta/2)$

Con los datos de la **Tabla 3**, se grafica el periodo $T$ en función de $\sin^2(\theta/2)$.

**Tabla para la gráfica 3: $T$ en función de $\sin^2(\theta/2)$**

| $\sin^2(\theta/2)$ | $T$ (s) |
|-------------------:|--------:|
| 0,000625 | 1,980 |
| 0,002506 | 2,011 |
| 0,005661 | 2,021 |
| 0,010102 | 2,016 |
| 0,015382 | 2,030 |
| 0,023036 | 2,031 |

Se observa que el periodo aumenta ligeramente conforme aumenta la amplitud angular. Esto concuerda con la teoría, ya que para amplitudes mayores el periodo deja de ser exactamente igual al periodo de pequeñas oscilaciones.

### 6. Ajuste lineal para $T$ en función de $\sin^2(\theta/2)$

La ecuación (7) puede reescribirse como:

   $$
   T = T_0 + \frac{T_0}{4}\sin^2\left(\frac{\theta}{2}\right)
   $$

Comparando con la ecuación de una recta:

$$
y = mx + b
$$

se tiene que:

$$
y = T
$$

$$
x = \sin^2\left(\frac{\theta}{2}\right)
$$

$$
b = T_0
$$

Para mostrar de dónde sale el intercepto, se usa el ajuste lineal por mínimos cuadrados:

$$
m = \frac{n\sum xy - \sum x\sum y}{n\sum x^2 - (\sum x)^2}
$$

$$
b = \frac{\sum y - m\sum x}{n}
$$

donde:

$$
x = \sin^2\left(\frac{\theta}{2}\right)
$$

$$
y = T
$$

La tabla auxiliar para el ajuste es:

| $x = \sin^2(\theta/2)$ | $y = T$ (s) | $xy$ | $x^2$ |
|------------------------:|------------:|-----:|------:|
| 0,000625 | 1,980 | 0,001238 | 0,00000039 |
| 0,002506 | 2,011 | 0,005040 | 0,00000628 |
| 0,005661 | 2,021 | 0,011441 | 0,00003205 |
| 0,010102 | 2,016 | 0,020366 | 0,00010205 |
| 0,015382 | 2,030 | 0,031225 | 0,00023661 |
| 0,023036 | 2,031 | 0,046786 | 0,00053066 |
| **Total** | **12,089** | **0,116095** | **0,00090803** |

Además:

$$
\sum x = 0,057312
$$

$$
n = 6
$$

Sustituyendo:

$$
m = \frac{6(0,116095) - (0,057312)(12,089)}{6(0,00090803) - (0,057312)^2}
$$

$$
m = 1,722
$$

Luego:

$$
b = \frac{12,089 - (1,722)(0,057312)}{6}
$$

$$
b = 1,998\ \text{s}
$$

Como $b = T_0$, entonces:

$$
T_0 = 1,998\ \text{s}
$$

El ajuste lineal de los datos experimentales da:

$$
T = 1,722\sin^2\left(\frac{\theta}{2}\right) + 1,998
$$

con:

$$
m = 1,722\ \text{s}
$$

$$
b = 1,998\ \text{s}
$$

$$
R^2 = 0,608
$$

Ahora se compara este resultado con la ecuación teórica:

$$
T = T_0 + \frac{T_0}{4}\sin^2\left(\frac{\theta}{2}\right)
$$

De esta comparación se identifica que:

$$
b = T_0
$$

y que la pendiente teórica debe ser:

$$
m = \frac{T_0}{4}
$$

Como el intercepto experimental fue:

$$
T_0 = 1,998\ \text{s}
$$

entonces la pendiente teórica esperada sería:

$$
m_{\text{teórica}} = \frac{1,998}{4}
$$

$$
m_{\text{teórica}} = 0,4995\ \text{s}
$$

Sin embargo, la pendiente experimental obtenida del ajuste fue:

$$
m_{\text{experimental}} = 1,722\ \text{s}
$$

La diferencia entre la pendiente experimental y la pendiente teórica indica que los datos de amplitud presentan dispersión experimental. Esto también se observa en el valor de $R^2 = 0,608$, que muestra que el ajuste lineal no representa los datos con tanta precisión como en el primer método. Aun así, el intercepto permite estimar el periodo para amplitudes pequeñas, por lo que se toma:

$$
T_0 = 1,998\ \text{s}
$$

### 7. Valor del periodo $T_0$ a partir del intercepto

El intercepto de la recta representa el periodo $T_0$ para pequeñas oscilaciones:

$$
T_0 = b
$$

La incertidumbre de $T_0$ corresponde a la incertidumbre del intercepto $b$ del ajuste lineal. Para calcularla se usa:

$$
\sigma_b = s\sqrt{\frac{1}{n} + \frac{\bar{x}^2}{\sum (x_i - \bar{x})^2}}
$$

donde:

$$
s = \sqrt{\frac{\sum (y_i - Y_i)^2}{n - 2}}
$$

Para este ajuste:

$$
\sum (y_i - Y_i)^2 = 0,000689
$$

$$
n = 6
$$

Por lo tanto:

$$
s = \sqrt{\frac{0,000689}{6 - 2}} = 0,0131
$$

Además:

$$
\bar{x} = 0,009552
$$

$$
\sum (x_i - \bar{x})^2 = 0,0003606
$$

Sustituyendo:

$$
\sigma_b = 0,0131\sqrt{\frac{1}{6} + \frac{(0,009552)^2}{0,0003606}}
$$

$$
\sigma_b = 0,0085\ \text{s}
$$

Redondeando:

$$
\sigma_b \approx 0,009\ \text{s}
$$

Por lo tanto:

   $$
   T_0 = (1,998 \pm 0,009)\ \text{s}
   $$

### 8. Valor de la aceleración de la gravedad usando $T_0$

De la ecuación:

$$
T_0 = 2\pi\sqrt{\frac{L}{g}}
$$

Se despeja $g$:

$$
g = \frac{4\pi^2L}{T_0^2}
$$

Usando:

$$
L = 1,00\ \text{m}
$$

$$
T_0 = 1,998\ \text{s}
$$

se obtiene:

$$
g = \frac{4\pi^2(1,00)}{(1,998)^2}
$$

$$
g = 9,89\ \text{m/s}^2
$$

Considerando la incertidumbre del intercepto:

Como $g$ depende de $T_0$, la incertidumbre se propaga a partir de:

$$
g = \frac{4\pi^2L}{T_0^2}
$$

Si se considera que la incertidumbre principal proviene de $T_0$, entonces:

$$
\delta g = g\left(2\frac{\delta T_0}{T_0}\right)
$$

Usando:

$$
g = 9,89\ \text{m/s}^2
$$

$$
T_0 = 1,998\ \text{s}
$$

$$
\delta T_0 = 0,0085\ \text{s}
$$

se obtiene:

$$
\delta g = 9,89\left(2\frac{0,0085}{1,998}\right)
$$

$$
\delta g = 0,084\ \text{m/s}^2
$$

Redondeando:

$$
\delta g \approx 0,08\ \text{m/s}^2
$$

   $$
   g = (9,89 \pm 0,08)\ \text{m/s}^2
   $$

---

## Análisis de resultados

Para comparar los valores experimentales de la gravedad obtenidos con los dos métodos, se utiliza como referencia el valor teórico de la gravedad en San Pedro Sula.

> **Nota:** El valor de la gravedad en San Pedro Sula es de $9.78\ \text{m/s}^2$.

El error relativo se calcula mediante:

$$
E_R = \frac{|V_r - V_m|}{|V_r|}
$$

donde:

- $V_r$ es el valor real o teórico.
- $V_m$ es el valor medido o experimental.

### Comparación de resultados

| Método | Valor experimental de $g$ (m/s²) | Error relativo | Error porcentual |
|-------|----------------------------------:|---------------:|-----------------:|
| Método 1: pendiente de $T^2$ vs. $L$ | 10,08 | 0,0306 | 3,06 % |
| Método 2: intercepto $T_0$ | 9,89 | 0,0108 | 1,08 % |

### Error del primer método

Para el primer método se obtuvo:
$$
V_r = 9,78\ \text{m/s}^2
$$

$$
V_m = 10,08\ \text{m/s}^2
$$
Error relativo:

$$
E_R = \frac{|9,78 - 10,08|}{|9,78|}=0,0306
$$

Finalmente, el error porcentual es:

$$
E\% = 0,0306 \times 100=3,06\%
$$
### Error del segundo método

Para el segundo método se obtuvo:

$$
V_r = 9,78\ \text{m/s}^2
$$

$$
V_m = 9,89\ \text{m/s}^2
$$

Primero se calcula el error absoluto:

$$
E_A = |V_r - V_m|
$$

Sustituyendo valores:

$$
E_A = |9,78 - 9,89|
$$

$$
E_A = |-0,11|
$$

$$
E_A = 0,11\ \text{m/s}^2
$$

Luego se calcula el error relativo:

$$
E_R = \frac{E_A}{|V_r|}
$$

Sustituyendo:

$$
E_R = \frac{0,11}{9,78}
$$

$$
E_R = 0,0108
$$

Finalmente, el error porcentual es:

$$
E\% = E_R \times 100
$$

$$
E\% = 0,0108 \times 100
$$

$$
E\% = 1,08\%
$$

Los dos valores experimentales son cercanos al valor teórico de $9,78\ \text{m/s}^2$. Sin embargo, ambos quedaron por encima del valor esperado.

El método que presentó menor error relativo fue el **método 2**, donde se obtuvo $g = 9,89\ \text{m/s}^2$ con un error porcentual de **1,08 %**. Este método dio un valor más cercano al valor teórico de San Pedro Sula.

El primer método presentó un error de **3,06 %**. Aunque este método usa varias longitudes y se basa directamente en la ecuación teórica $T^2 = (4\pi^2/g)L$, el valor experimental quedó ligeramente más alejado del valor real. Esto pudo deberse principalmente a errores en el cronometraje manual, al redondeo de los periodos y a la medición de la longitud efectiva del péndulo.

### Fuentes de error

Las principales fuentes de error que pudieron influir en las mediciones fueron:

- Tiempo de reacción al iniciar y detener el cronómetro.
- Dificultad para soltar la esfera sin empujarla.
- Movimiento del péndulo en forma de elipse en lugar de una línea recta.
- Error al medir la longitud del hilo desde el punto de suspensión hasta el centro de la esfera.
- Error al medir la distancia horizontal $X$ para calcular el ángulo.
- Rozamiento con el aire y fricción en el punto de suspensión.
- Posible estiramiento del hilo durante la práctica.

### Cómo minimizar los errores

Para reducir estos errores en futuras prácticas se recomienda:

- Repetir cada medición varias veces y trabajar con promedios.
- Usar sensores o fotopuertas en lugar de un cronómetro manual.
- Medir cuidadosamente la longitud desde el punto de suspensión hasta el centro de masa de la esfera.
- Asegurar que el péndulo oscile en un solo plano.
- Evitar impulsos iniciales al soltar la esfera.
- Usar amplitudes pequeñas cuando se quiera aplicar el modelo de pequeñas oscilaciones.

En general, los resultados experimentales fueron aceptables para una práctica de laboratorio, ya que los errores porcentuales fueron menores al 5 %. Esto indica que el modelo del péndulo simple describe adecuadamente el comportamiento observado, aunque las mediciones estuvieron afectadas por errores experimentales propios del montaje y del cronometraje manual.

---

## Conclusiones

1. Se comprobó que el periodo del péndulo aumenta al incrementar la longitud del hilo. Al linealizar la relación mediante una gráfica de $T^2$ en función de $L$, se obtuvo una relación compatible con el modelo teórico $T^2 = (4\pi^2/g)L$, confirmando que el comportamiento experimental sigue la tendencia esperada para un péndulo simple.

2. A partir del método de pequeñas oscilaciones se obtuvo una aceleración de la gravedad de $(10,08 \pm 0,07)\ \text{m/s}^2$, mientras que con el método de mayor amplitud se obtuvo $(9,89 \pm 0,08)\ \text{m/s}^2$. Ambos valores son cercanos al valor teórico de San Pedro Sula, $9,78\ \text{m/s}^2$, con errores porcentuales de 3,06 % y 1,08 %, respectivamente.

3. El método basado en el intercepto $T_0$ presentó el menor error relativo, por lo que resultó más cercano al valor teórico en esta práctica. Las diferencias con el valor esperado pueden atribuirse principalmente al cronometraje manual, errores en la medición de la longitud y la amplitud, fricción en el soporte y posibles desviaciones del movimiento ideal del péndulo.
