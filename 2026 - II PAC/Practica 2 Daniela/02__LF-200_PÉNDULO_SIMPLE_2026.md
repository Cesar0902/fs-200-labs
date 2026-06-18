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

| N.° | $L$ (m) | $t$ (s) | $T$ (s) |
|----:|--------|--------:|--------:|
| 1 | 0,20 | 12,67 | 0,84 |
| 2 | 0,40 | 18,25 | 1,22 |
| 3 | 0,60 | 23,09 | 1,54 |
| 4 | 0,80 | 26,60 | 1,77 |
| 5 | 1,00 | 29,23 | 1,95 |

**Tabla 3. Periodo en función de la variación angular**

| N.° | $X$ (m) | $t$ (s) | $T$ (s) | $\theta$ (°) | $\sin^2(\theta/2)$ |
|----:|--------|--------:|--------:|-------------:|--------------------:|
| 1 | 0,05 | 15,23 | 1,523 | 4,78° | 0,001739 |
| 2 | 0,10 | 15,30 | 1,530 | 9,59° | 0,006987 |
| 3 | 0,15 | 15,38 | 1,538 | 14,48° | 0,015883 |
| 4 | 0,20 | 15,40 | 1,540 | 19,47° | 0,028592 |
| 5 | 0,25 | 15,46 | 1,546 | 24,62° | 0,045455 |
| 6 | 0,30 | 15,52 | 1,552 | 30,00° | 0,066987 |

$L = 0,60\ \text{m}$

---

## Cálculos

### 1. Muestre el gráfico de $T$ en función de $L$ usando los datos de la Tabla 2. Recuerde colocar título, ejes y unidades en su gráfico.

Con los datos de la **Tabla 2**, se grafica el periodo $T$ en función de la longitud $L$ del péndulo.

| $L$ (m) | $T$ (s) |
|--------:|--------:|
| 0,20 | 0,84 |
| 0,40 | 1,22 |
| 0,60 | 1,54 |
| 0,80 | 1,77 |
| 1,00 | 1,95 |

Al graficar estos puntos se observa que el periodo aumenta cuando aumenta la longitud del péndulo. Esta relación no es completamente lineal, ya que teóricamente:

$$
T = 2\pi\sqrt{\frac{L}{g}}
$$

Por lo tanto, $T$ depende de la raíz cuadrada de $L$.

### 2. Linealice los datos anteriores y grafique

Para linealizar la relación se eleva al cuadrado la ecuación del periodo:

$$
T = 2\pi\sqrt{\frac{L}{g}}
$$

$$
T^2 = \frac{4\pi^2}{g}L
$$

De esta forma, se grafica $T^2$ en función de $L$.

| $L$ (m) | $T$ (s) | $T^2$ (s²) |
|--------:|--------:|-----------:|
| 0,20 | 0,845 | 0,7135 |
| 0,40 | 1,217 | 1,4803 |
| 0,60 | 1,539 | 2,3695 |
| 0,80 | 1,773 | 3,1447 |
| 1,00 | 1,949 | 3,7973 |

Los valores de $T$ se obtuvieron dividiendo el tiempo medido entre el número de oscilaciones usadas en la tabla:

$$
T = \frac{t}{15}
$$

Por ejemplo, para la cuarta medición corregida:

$$
T = \frac{26,60}{15} = 1,773\ \text{s}
$$

$$
T^2 = (1,773)^2 = 3,1447\ \text{s}^2
$$

### 3. Muestre los procedimientos para el ajuste lineal y presente la ecuación de la recta de mejor ajuste.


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
| 0,20 | 0,7135 | 0,1427 | 0,0400 |
| 0,40 | 1,4803 | 0,5921 | 0,1600 |
| 0,60 | 2,3695 | 1,4217 | 0,3600 |
| 0,80 | 3,1447 | 2,5158 | 0,6400 |
| 1,00 | 3,7973 | 3,7973 | 1,0000 |
| **Total** | | **8,4696** | **2,2000** |

Sustituyendo en la fórmula:

$$
B = \frac{8,4696}{2,2000}
$$

$$
B = 3,850\ \text{s}^2/\text{m}
$$

Así, la ecuación de mejor ajuste queda:

$$
T^2 = 3,850L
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
\sigma_y = 0,0657
$$

$$
\sigma_B = \frac{0,0657}{\sqrt{2,2000}} = 0,044\ \text{s}^2/\text{m}
$$

Por lo tanto:

$$
B = (3,850 \pm 0,044)\ \text{s}^2/\text{m}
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
g = \frac{4\pi^2}{3,850}
$$

$$
g = 10,25\ \text{m/s}^2
$$

Considerando la incertidumbre obtenida del ajuste lineal:

   $$
   g = (10,25 \pm 0,12)\ \text{m/s}^2
   $$

### 5. Gráfico de $T$ en función de $\sin^2(\theta/2)$

Con los datos de la **Tabla 3**, se grafica el periodo $T$ en función de $\sin^2(\theta/2)$.

| $\sin^2(\theta/2)$ | $T$ (s) |
|-------------------:|--------:|
| 0,001739 | 1,523 |
| 0,006987 | 1,530 |
| 0,015883 | 1,538 |
| 0,028592 | 1,540 |
| 0,045455 | 1,546 |
| 0,066987 | 1,552 |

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

El ajuste lineal de los datos experimentales da:

$$
T = 0,403\sin^2\left(\frac{\theta}{2}\right) + 1,527
$$

con:

$$
m = 0,403\ \text{s}
$$

$$
b = 1,527\ \text{s}
$$

$$
R^2 = 0,910
$$

### 7. Valor del periodo $T_0$ a partir del intercepto

El intercepto de la recta representa el periodo $T_0$ para pequeñas oscilaciones:

$$
T_0 = b
$$

Por lo tanto:

La incertidumbre de $T_0$ corresponde a la incertidumbre del intercepto de la regresión lineal. Para el ajuste:

$$
y = mx + b
$$

se tiene que:

$$
T_0 = b
$$

por lo tanto:

$$
\delta T_0 = \delta b
$$

La incertidumbre del intercepto se calcula con:

$$
\delta b = s\sqrt{\frac{1}{n}+\frac{\bar{x}^2}{\sum (x_i-\bar{x})^2}}
$$

donde:

$$
s = \sqrt{\frac{\sum (y_i-y_{\text{ajuste}})^2}{n-2}}
$$

Usando los datos de la Tabla 3:

$$
n = 6
$$

$$
\bar{x} = 0,027607
$$

$$
\sum (x_i-\bar{x})^2 = 0,003102
$$

$$
s = 0,003532\ \text{s}
$$

Entonces:

$$
\delta b = 0,003532\sqrt{\frac{1}{6}+\frac{(0,027607)^2}{0,003102}}
$$

$$
\delta b = 0,00227\ \text{s} \approx 0,002\ \text{s}
$$

Así:

   $$
   T_0 = (1,527 \pm 0,002)\ \text{s}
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
L = 0,60\ \text{m}
$$

$$
T_0 = 1,527\ \text{s}
$$

se obtiene:

$$
g = \frac{4\pi^2(0,60)}{(1,527)^2}
$$

$$
g = 10,16\ \text{m/s}^2
$$

Considerando la incertidumbre del intercepto:

   $$
   g = (10,16 \pm 0,03)\ \text{m/s}^2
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
| Método 1: pendiente de $T^2$ vs. $L$ | 10,25 | 0,0481 | 4,81 % |
| Método 2: intercepto $T_0$ | 10,16 | 0,0386 | 3,86 % |

### Error del primer método

Para el primer método se obtuvo:

$$
V_r = 9,78\ \text{m/s}^2
$$

$$
V_m = 10,25\ \text{m/s}^2
$$

Primero se calcula el error absoluto:

$$
E_A = |V_r - V_m|
$$

Sustituyendo valores:

$$
E_A = |9,78 - 10,25|
$$

$$
E_A = |-0,47|
$$

$$
E_A = 0,47\ \text{m/s}^2
$$

Luego se calcula el error relativo:

$$
E_R = \frac{E_A}{|V_r|}
$$

Sustituyendo:

$$
E_R = \frac{0,47}{9,78}
$$

$$
E_R = 0,0481
$$

Finalmente, el error porcentual es:

$$
E\% = E_R \times 100
$$

$$
E\% = 0,0481 \times 100
$$

$$
E\% = 4,81\%
$$

### Error del segundo método

Para el segundo método se obtuvo:

$$
V_r = 9,78\ \text{m/s}^2
$$

$$
V_m = 10,158\ \text{m/s}^2
$$

Primero se calcula el error absoluto:

$$
E_A = |V_r - V_m|
$$

Sustituyendo valores:

$$
E_A = |9,78 - 10,158|
$$

$$
E_A = |-0,378|
$$

$$
E_A = 0,378\ \text{m/s}^2
$$

Luego se calcula el error relativo:

$$
E_R = \frac{E_A}{|V_r|}
$$

Sustituyendo:

$$
E_R = \frac{0,378}{9,78}
$$

$$
E_R = 0,0386
$$

Finalmente, el error porcentual es:

$$
E\% = E_R \times 100
$$

$$
E\% = 0,0386 \times 100
$$

$$
E\% = 3,86\%
$$

Los dos valores experimentales son cercanos al valor teórico de $9,78\ \text{m/s}^2$. Sin embargo, ambos quedaron por encima del valor esperado.

El método que presentó menor error relativo fue el **método 2**, donde se obtuvo $g = 10,16\ \text{m/s}^2$ con un error porcentual de **3,86 %**. Este método dio un valor ligeramente más cercano al valor teórico de San Pedro Sula.

El primer método presentó un error de **4,81 %**. Aunque este método usa varias longitudes y se basa directamente en la ecuación teórica $T^2 = (4\pi^2/g)L$, el valor experimental quedó más alejado del valor real. Esto pudo deberse principalmente a errores en el cronometraje manual, al redondeo de los periodos y a la medición de la longitud efectiva del péndulo.

**¿Qué tan cercanos son los valores de la gravedad obtenidos por los dos métodos al valor teórico de $9,78\ \text{m/s}^2$ en San Pedro Sula? ¿Cuál método presentó menor error relativo y por qué crees que fue así?**

Los valores obtenidos por ambos métodos fueron relativamente cercanos al valor teórico de San Pedro Sula, aunque los dos quedaron por encima de $9,78\ \text{m/s}^2$. Con el primer método se obtuvo $g = 10,25\ \text{m/s}^2$, con un error porcentual de **4,81 %**. Con el segundo método se obtuvo $g = 10,16\ \text{m/s}^2$, con un error porcentual de **3,86 %**.

El método que presentó menor error relativo fue el **método 2**, basado en el intercepto $T_0$ de la gráfica de $T$ en función de $\sin^2(\theta/2)$. Esto pudo ocurrir porque en este método se mantuvo fija la longitud del péndulo, reduciendo la influencia de errores asociados a medir diferentes longitudes. Además, los valores del periodo fueron muy cercanos entre sí, lo que produjo un ajuste lineal más estable para estimar $T_0$.

**¿Qué fuentes de error pueden haber influido en las mediciones del periodo y la longitud del péndulo? ¿Cómo podrían minimizarse estos errores en futuras prácticas?**

Las principales fuentes de error pudieron ser el tiempo de reacción al iniciar y detener el cronómetro, pequeñas variaciones en el punto exacto desde donde se soltó el péndulo, errores al medir la longitud efectiva desde el punto de suspensión hasta el centro de masa de la esfera, rozamiento en el soporte, resistencia del aire y posibles desviaciones del movimiento en un plano único.

Para minimizar estos errores en futuras prácticas se podría medir el tiempo de un mayor número de oscilaciones, repetir cada medición varias veces y usar el promedio, emplear sensores o fotoceldas en lugar de cronometraje manual, medir cuidadosamente la longitud efectiva del péndulo y soltar la esfera sin empujarla. También sería conveniente verificar que el péndulo oscile en un solo plano y que la amplitud inicial sea pequeña cuando se aplique el modelo de pequeñas oscilaciones.

## Conclusiones

1. Se comprobó que el periodo del péndulo aumenta al incrementar la longitud del hilo. Al linealizar la relación mediante una gráfica de $T^2$ en función de $L$, se obtuvo una relación compatible con el modelo teórico $T^2 = (4\pi^2/g)L$, confirmando que el comportamiento experimental sigue la tendencia esperada para un péndulo simple.

2. A partir del método de pequeñas oscilaciones se obtuvo una aceleración de la gravedad de $(10,25 \pm 0,12)\ \text{m/s}^2$, mientras que con el método de mayor amplitud se obtuvo $(10,16 \pm 0,03)\ \text{m/s}^2$. Ambos valores son cercanos al valor teórico de San Pedro Sula, $9,78\ \text{m/s}^2$, con errores porcentuales de 4,81 % y 3,86 %, respectivamente.

3. El método basado en el intercepto $T_0$ presentó el menor error relativo, por lo que resultó ligeramente más cercano al valor teórico en esta práctica. Las diferencias con el valor esperado pueden atribuirse principalmente al cronometraje manual, errores en la medición de la longitud y la amplitud, fricción en el soporte y posibles desviaciones del movimiento ideal del péndulo.
