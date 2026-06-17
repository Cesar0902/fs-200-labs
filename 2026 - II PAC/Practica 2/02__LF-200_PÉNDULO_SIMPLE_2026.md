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
| 4 | 0,80 | 26,66 | 1,77 |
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

1. Muestre el gráfico de $T$ en función de $L$ usando los datos de la **Tabla 2**. Recuerde colocar título, ejes y unidades en su gráfico.

2. Linealice los datos anteriores y grafique.

3. Muestre los procedimientos para el ajuste lineal y presente la ecuación de la recta de mejor ajuste.

4. Determine el valor de la aceleración de la gravedad a partir de la pendiente del ajuste. Exprese su respuesta de la forma:

   $$
   g = \langle g \rangle \pm \delta g\ \text{m/s}^2
   $$

5. Para los datos de la **Tabla 3**, grafique $T$ en función de $\sin^2(\theta/2)$.

6. Muestre los procedimientos para el ajuste lineal y presente la ecuación de la recta de mejor ajuste para este gráfico. Recuerde que la ecuación (7) puede reescribirse como:

   $$
   T = T_0 + \frac{T_0}{4}\sin^2\left(\frac{\theta}{2}\right)
   $$

7. Determine el valor del periodo $T_0$ a partir del intercepto del ajuste lineal. Exprese su respuesta de la forma:

   $$
   T_0 = \langle T_0 \rangle \pm \delta T_0\ \text{s}
   $$

8. Determine el valor de la aceleración de la gravedad a partir del valor de $T_0$ obtenido en el punto anterior. Para ello, despeje $g$ de la ecuación (6). Exprese su respuesta de la forma:

   $$
   g = \langle g \rangle \pm \delta g\ \text{m/s}^2
   $$

---

## Análisis de resultados

Compare, mediante el error relativo, los valores experimentales de la gravedad obtenidos con los dos métodos con el valor teórico de la gravedad en San Pedro Sula.

> **Nota:** El valor de la gravedad en San Pedro Sula es de $9.78\ \text{m/s}^2$.

El error relativo se calcula mediante:

$$
E_R = \frac{|V_r - V_m|}{|V_r|}
$$

donde:

- $V_r$ es el valor real o teórico.
- $V_m$ es el valor medido o experimental.

Responda:

1. ¿Qué tan cercanos son los valores de la gravedad obtenidos por los dos métodos al valor teórico de $9.78\ \text{m/s}^2$ en San Pedro Sula?
2. ¿Cuál método presentó menor error relativo y por qué cree que fue así?
3. ¿Qué fuentes de error pudieron haber influido en las mediciones del periodo y la longitud del péndulo?
4. ¿Cómo podrían minimizarse estos errores en futuras prácticas?

---

## Conclusiones

Escriba las conclusiones de la práctica considerando los resultados obtenidos, la comparación con el valor teórico de la gravedad y las principales fuentes de error experimental.
