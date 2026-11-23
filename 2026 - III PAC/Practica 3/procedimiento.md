# Práctica #3 — Ondas transversales en cuerdas

**Universidad Nacional Autónoma de Honduras**  
**Departamento de Física | UNAH-CORTÉS**  
**FS200 — Práctica #3**

---

## Objetivos

1. Medir las propiedades de ondas transversales (amplitud, longitud de onda, período, frecuencia, velocidad) con el simulador PhET Wave on a String.
2. Verificar experimentalmente la relación $v=\lambda f$ mediante regresión lineal en Excel.
3. Cuantificar el efecto de la tensión y el amortiguamiento sobre la velocidad y energía de la onda.
4. Analizar dos variables adicionales (densidad lineal y número de armónicos) para explorar la relación $v=\sqrt{T/\mu}$.
5. Calcular y propagar incertidumbres en todas las mediciones, reportando resultados con error.

---

## Marco Teórico

### Propiedades fundamentales

Una onda transversal periódica se describe mediante:

| Propiedad | Símbolo / Unidad | Definición |
|---|---|---|
| Amplitud | $A$ [cm] | Desplazamiento máximo desde el equilibrio. |
| Longitud de onda | $\lambda$ [m] | Distancia entre dos crestas consecutivas |
| Período | $T$ [s] | Tiempo de una oscilación completa; $T=1/f$ |
| Frecuencia | $f$ [Hz] | Oscilaciones por segundo; $f=1/T$ |
| Velocidad de fase | $v$ [$\mathrm{m\,s^{-1}}$] | $v=\lambda f$ |
| Densidad lineal | $\mu$ [$\mathrm{kg\,m^{-1}}$] | Masa por unidad de longitud de la cuerda |

*Figura 1: Propiedades características de una onda*

### Ecuaciones clave

La velocidad de una onda transversal en una cuerda bajo tensión $T$ y densidad lineal $\mu$ es:

$$
v=\sqrt{\frac{T}{\mu}}\tag{1}
$$

Para ondas estacionarias con condición de extremo fijo, las frecuencias de resonancia (armónicos) son:

$$
f_n=\frac{n}{2L}\sqrt{\frac{T}{\mu}},\qquad n=1,2,3,\ldots\tag{2}
$$

La ecuación diferencial de onda es:

$$
\frac{\partial^2 y}{\partial x^2}=\frac{1}{v^2}\frac{\partial^2 y}{\partial t^2}\tag{3}
$$

> **Importante**  
> La velocidad de la onda no depende de la frecuencia ni de la amplitud; depende exclusivamente de las propiedades del medio ($T$ y $\mu$). Esto significa que al variar $f$, cambia $\lambda$ pero $v$ permanece constante.

La energía mecánica transportada por una onda en una cuerda es la suma de energía cinética y potencial. La energía promedio por unidad de longitud es:

$$
E=\frac{1}{2}\mu\omega^2 A^2\tag{4}
$$

donde:

- $\mu$ = densidad lineal
- $\omega$ = frecuencia angular ($\omega=2\pi f$)
- $A$ = amplitud
- $v$ = velocidad de la onda

---

## Procedimiento Experimental

### Parte A: Exploración Cualitativa de Ondas

1. Simulador: PhET Wave on a String — https://phet.colorado.edu/es/simulations/wave-on-a-string.
2. Abra el simulador. Configure: **Oscilar**, **Sin Extremo**, Amortiguamiento = **Ninguno**, Tensión = **80 %**.
3. Active la vista de **Cámara Lenta**. Seleccione un punto verde y observelo durante varios ciclos completos.
4. Varíe la **Amplitud** de 0.20 a 1.00 cm manteniendo $f=1.00$ Hz fija. Registre observaciones cuantitativas (¿cambia $\lambda$? ¿cambia $v$?).
5. Varíe la **Frecuencia** de 0.50 a 3.00 Hz manteniendo $A=0.50$ cm fija. Registre cómo cambia $\lambda$.
6. Configure Amortiguamiento = **Medio**. Deje correr 15 s y describa el comportamiento de la amplitud en el tiempo.

#### Preguntas Parte A

##### A1. ¿El punto verde se mueve horizontal o verticalmente?

El punto verde se mueve **verticalmente**, subiendo y bajando alrededor de su posición de equilibrio. Aunque la onda se propaga horizontalmente por la cuerda, el punto no avanza junto con ella, sino que oscila en su lugar.

##### A2. Dibuje la trayectoria del punto verde (esquema en el espacio a continuación):

La trayectoria del punto verde es una **línea vertical**, ya que oscila hacia arriba y hacia abajo en torno a su posición de equilibrio.

```text
       ↑
       │
       ●  Punto verde
       │
───────┼─────── Posición de equilibrio
       │
       ↓
```

##### A3. Al aumentar la amplitud, ¿cambian $\lambda$ o $v$? ¿Por qué?

No. Al aumentar la amplitud de **0.20 cm a 1.00 cm**, manteniendo la frecuencia en **1.00 Hz** y la tensión en **80 %**, observamos que **la longitud de onda (λ) y la velocidad de propagación (v) permanecen constantes**. La velocidad de propagación depende de la tensión y de las propiedades de la cuerda, no de la amplitud.

Sin embargo, notamos que los puntos de la cuerda suben y bajan más rápidamente al aumentar la amplitud. Esa es la **velocidad de oscilación de las partículas**, que es distinta de la velocidad de propagación de la onda.

##### A4. Describa cualitativamente qué ocurre con la amplitud tras 15 s con amortiguamiento medio:

Al configurar un **amortiguamiento medio** y observar la simulación durante **15 segundos**, noté que la amplitud era mayor cerca del extremo izquierdo, donde se encuentra el oscilador, y **disminuía progresivamente conforme la onda avanzaba hacia la derecha**. Esto sucede porque el amortiguamiento disipa parte de la energía transportada por la onda.

---

### Parte B: Medición de propiedades de onda vs. frecuencia

**Configuración base:** Amplitud = 0.50 cm, Amortiguamiento = Ninguno, Tensión = 80 %, Sin Extremo. Active Regla, Cronómetro y Línea de Referencia.

Para cada frecuencia indicada:

- **Longitud de onda $\lambda$:** Pause el simulador; alinee la línea de referencia con una cresta; mida la distancia hasta la siguiente cresta con la regla ($\delta\lambda=0.05$ cm).
- **Período $T$:** En cámara lenta, mida el tiempo de tres oscilaciones completas y divida entre 3 para reducir el error ($\delta T=0.01$ s).
- Calcule $f_{\mathrm{calc}}=1/T$, la velocidad $v=\lambda f$, y el error propagado:

$$
\delta v=v\sqrt{\left(\frac{\delta\lambda}{\lambda}\right)^2+\left(\frac{\delta f}{f}\right)^2}\tag{5}
$$

#### Datos registrados de las capturas

Se utilizaron los tiempos corregidos de tres oscilaciones completas de `anexos.pdf`; las distancias entre crestas proceden de las lecturas de la regla del simulador.


| $f$ ajustada (Hz) | $\lambda$ (cm) | $t_3$ (s) |
| --- | --- | --- |
| 1,00 | 6,22 | 3,02 |
| 1,50 | 4,16 | 2,00 |
| 2,00 | 3,12 | 1,51 |
| 2,50 | 2,50 | 1,20 |
| 3,00 | 2,08 | 1,02 |

#### Procedimientos para completar la Tabla 1

##### 1. Cálculo del período $T$

El período corresponde al tiempo de una oscilación completa. Como el cronómetro registró tres oscilaciones, se divide su tiempo entre tres:


$$
T=\frac{t_3}{3}
$$

| $f$ ajustada (Hz) | Sustitución | $T$ (s) |
| --- | --- | --- |
| 1,00 | ${3,02}/3$ | 1,0067 |
| 1,50 | ${2,00}/3$ | 0,6667 |
| 2,00 | ${1,51}/3$ | 0,5033 |
| 2,50 | ${1,20}/3$ | 0,4000 |
| 3,00 | ${1,02}/3$ | 0,3400 |

##### 2. Cálculo de la frecuencia experimental $f_{\mathrm{calc}}$

La frecuencia calculada se obtiene del período que se midió, no del valor nominal del control:


$$
f_{\mathrm{calc}}=\frac{1}{T}=\frac{3}{t_3}
$$

| $f$ ajustada (Hz) | Sustitución | $f_{\mathrm{calc}}$ (Hz) |
| --- | --- | --- |
| 1,00 | $3/{3,02}$ | 0,9934 |
| 1,50 | $3/{2,00}$ | 1,5000 |
| 2,00 | $3/{1,51}$ | 1,9868 |
| 2,50 | $3/{1,20}$ | 2,5000 |
| 3,00 | $3/{1,02}$ | 2,9412 |

##### 3. Cálculo de la velocidad de propagación $v$

La expresión $v=\lambda f$ se aplica usando la frecuencia experimental $f_{\mathrm{calc}}$, calculada a partir del tiempo medido:


$$
v=\lambda f_{\mathrm{calc}}=\frac{\lambda}{T}=\frac{3\lambda}{t_3}
$$

| $f$ ajustada (Hz) | Sustitución $3\lambda/t_3$ | $v$ (cm/s) |
| --- | --- | --- |
| 1,00 | $3({6,22})/{3,02}$ | 6,18 |
| 1,50 | $3({4,16})/{2,00}$ | 6,24 |
| 2,00 | $3({3,12})/{1,51}$ | 6,20 |
| 2,50 | $3({2,50})/{1,20}$ | 6,25 |
| 3,00 | $3({2,08})/{1,02}$ | 6,12 |

##### 4. Cálculo de la incertidumbre de la velocidad $\delta v$

Las incertidumbres indicadas por la guía son:


$$
\delta\lambda=0{,}05\ \mathrm{cm},\qquad \delta T=0{,}01\ \mathrm{s}
$$
Como la frecuencia calculada depende del inverso del período, la propagación produce:


$$
\delta f=\left|\frac{d(1/T)}{dT}\right|\delta T=\frac{\delta T}{T^2}
$$

| $f$ ajustada (Hz) | Sustitución | $\delta f$ (Hz) |
| --- | --- | --- |
| 1,00 | $0,01/({3,02}/3)^2$ | 0,0099 |
| 1,50 | $0,01/({2,00}/3)^2$ | 0,0225 |
| 2,00 | $0,01/({1,51}/3)^2$ | 0,0395 |
| 2,50 | $0,01/({1,20}/3)^2$ | 0,0625 |
| 3,00 | $0,01/({1,02}/3)^2$ | 0,0865 |

La expresión indicada en la práctica es:


$$
\delta v=v\sqrt{\left(\frac{\delta\lambda}{\lambda}\right)^2+\left(\frac{\delta f}{f_{\mathrm{calc}}}\right)^2}
$$
Como $f_{\mathrm{calc}}=1/T$, también se cumple $\delta f/f_{\mathrm{calc}}=\delta T/T$. De este modo:


$$
\delta v=v\sqrt{\left(\frac{0{,}05}{\lambda}\right)^2+\left(\frac{0{,}01}{T}\right)^2}
$$
**Ejemplo para $f={1,00}\ \mathrm{Hz}$:**


$$
T=\frac{{3,02}}{3}={1,006667}\ \mathrm{s}
$$

$$
f_{\mathrm{calc}}=\frac{3}{{3,02}}={0,993377}\ \mathrm{Hz}
$$

$$
v=\frac{3({6,22})}{{3,02}}={6,17881}\ \mathrm{cm/s}
$$

$$
\delta v={6,17881}\sqrt{\left(\frac{0{,}05}{{6,22}}\right)^2+\left(\frac{0{,}01}{{1,006667}}\right)^2}={0,07896}\ \mathrm{cm/s}
$$
Aplicando la misma expresión a todas las mediciones:


| $f$ ajustada (Hz) | Sustitución de $\delta v$ | $\delta v$ (cm/s) |
| --- | --- | --- |
| 1,00 | ${6,1788}\sqrt{(0,05/{6,22})^2+(0,01/{1,0067})^2}$ | 0,08 |
| 1,50 | ${6,2400}\sqrt{(0,05/{4,16})^2+(0,01/{0,6667})^2}$ | 0,12 |
| 2,00 | ${6,1987}\sqrt{(0,05/{3,12})^2+(0,01/{0,5033})^2}$ | 0,16 |
| 2,50 | ${6,2500}\sqrt{(0,05/{2,50})^2+(0,01/{0,4000})^2}$ | 0,20 |
| 3,00 | ${6,1176}\sqrt{(0,05/{2,08})^2+(0,01/{0,3400})^2}$ | 0,23 |

**Tabla 1: Propiedades de onda para diferentes frecuencias (Tensión Alta).**


| $f$ (Hz) | $\lambda$ (cm) | $T$ (s) | $f_{\mathrm{calc}}$ (Hz) | $v$ (cm s$^{-1}$) | $\delta v$ (cm s$^{-1}$) |
| --- | --- | --- | --- | --- | --- |
| 1,00 | 6,22 | 1,0067 | 0,9934 | 6,18 | 0,08 |
| 1,50 | 4,16 | 0,6667 | 1,5000 | 6,24 | 0,12 |
| 2,00 | 3,12 | 0,5033 | 1,9868 | 6,20 | 0,16 |
| 2,50 | 2,50 | 0,4000 | 2,5000 | 6,25 | 0,20 |
| 3,00 | 2,08 | 0,3400 | 2,9412 | 6,12 | 0,23 |

*Los valores se calcularon sin redondeos intermedios y se redondearon únicamente para su presentación.*

---

### Parte C: Efecto de la tensión

Configure: $f=2.00$ Hz, Amplitud = 0.50 cm, Amortiguamiento = Ninguno, Sin Extremo.

Mida $\lambda$, $T$ y calcule $v$ para los tres niveles de tensión disponibles:

#### Datos registrados de las capturas


| Tensión | $\lambda$ (cm) | $t_3$ (s) |
| --- | --- | --- |
| Alta (80 %) | 3,12 | 1,54 |
| Media (40 %) | 1,64 | 1,50 |
| Baja (20 %) | 0,62 | 1,49 |

#### Procedimientos para completar la Tabla 2

##### 1. Cálculo del período $T$

Se divide el tiempo de tres oscilaciones completas entre tres:


$$
T=\frac{t_3}{3}
$$

| Tensión | Sustitución | $T$ (s) |
| --- | --- | --- |
| Alta (80 %) | ${1,54}/3$ | 0,5133 |
| Media (40 %) | ${1,50}/3$ | 0,5000 |
| Baja (20 %) | ${1,49}/3$ | 0,4967 |

##### 2. Cálculo de la velocidad de propagación $v$

Se calcula con el período de cada ensayo:


$$
v=\lambda f=\frac{\lambda}{T}=\frac{3\lambda}{t_3}
$$
**Tensión alta (80 %):**


$$
v_{\mathrm{alta}}=\frac{3({3,12})}{{1,54}}={6,07792}\ \mathrm{cm/s}\approx{6,08}\ \mathrm{cm/s}
$$
**Tensión media (40 %):**


$$
v_{\mathrm{media}}=\frac{3({1,64})}{{1,50}}={3,28000}\ \mathrm{cm/s}\approx{3,28}\ \mathrm{cm/s}
$$
**Tensión baja (20 %):**


$$
v_{\mathrm{baja}}=\frac{3({0,62})}{{1,49}}={1,24832}\ \mathrm{cm/s}\approx{1,25}\ \mathrm{cm/s}
$$
##### 3. Cálculo del cambio porcentual respecto a la tensión alta

El cambio porcentual se calcula como:


$$
\%\mathrm{Cambio}=\frac{|v_{\mathrm{Alta}}-v_{\mathrm{nueva}}|}{v_{\mathrm{Alta}}}\times100\%
$$
**Tensión media (40 %):**


$$
\%\mathrm{Cambio}=\frac{|{6,077922}-{3,280000}|}{{6,077922}}\times100\%={46,03}\%
$$
**Tensión baja (20 %):**


$$
\%\mathrm{Cambio}=\frac{|{6,077922}-{1,248322}|}{{6,077922}}\times100\%={79,46}\%
$$
**Tabla 2: Efecto de la tensión sobre la velocidad de la onda ($f=2.00$ Hz).**


| Tensión | $\lambda$ (cm) | $T$ (s) | $v$ (cm s$^{-1}$) | % Cambio respecto a Alta |
| --- | --- | --- | --- | --- |
| Alta (80 %) | 3,12 | 0,5133 | 6,08 | — |
| Media (40 %) | 1,64 | 0,5000 | 3,28 | 46,03 % |
| Baja (20 %) | 0,62 | 0,4967 | 1,25 | 79,46 % |

---

### Parte D: Efecto de la amplitud sobre la energía

Configure: $f=2.00$ Hz, Tensión = Alta, Amortiguamiento = Ninguno, Sin Extremo.

Varíe la amplitud según la tabla. Para cada caso, mida $\lambda$ y $v$, y calcule la energía relativa $E_{\mathrm{rel}}=A^2$.

#### Datos registrados de las capturas


| $A$ (cm) | $\lambda$ (cm) |
| --- | --- |
| 0,20 | $\approx 3,13$ |
| 0,40 | $\approx 3,12$ |
| 0,60 | $\approx 3,13$ |
| 0,80 | $\approx 3,12$ |
| 1,00 | $\approx 3,13$ |

#### Procedimientos para completar la Tabla 3

##### 1. Medición de la longitud de onda $\lambda$

Se identifica la posición de dos crestas consecutivas y se calcula su separación:


$$
\lambda=x_2-x_1
$$
**Ejemplo para $A=0{,}20\ \mathrm{cm}$:** con la regla, las crestas se estimaron aproximadamente en $x_1=0{,}75$ cm y $x_2=3{,}88$ cm:


$$
\lambda\approx3{,}88-0{,}75=3{,}13\ \mathrm{cm}
$$
##### 2. Cálculo de la velocidad de propagación $v$

Como la frecuencia se mantiene en $2{,}00$ Hz, se usa:


$$
v=\lambda f=2{,}00\lambda
$$

| $A$ (cm) | Sustitución $\lambda f$ | $v$ (cm/s) |
| --- | --- | --- |
| 0,20 | ${3,13}\times 2,00$ | $\approx 6,26$ |
| 0,40 | ${3,12}\times 2,00$ | $\approx 6,24$ |
| 0,60 | ${3,13}\times 2,00$ | $\approx 6,26$ |
| 0,80 | ${3,12}\times 2,00$ | $\approx 6,24$ |
| 1,00 | ${3,13}\times 2,00$ | $\approx 6,26$ |

##### 3. Cálculo de la energía relativa $E_{\mathrm{rel}}$

Se emplea la expresión establecida en la guía:


$$
E_{\mathrm{rel}}=A^2
$$

| $A$ (cm) | Sustitución | $E_{\mathrm{rel}}$ (cm²) |
| --- | --- | --- |
| 0,20 | $({0,20})^2$ | 0,04 |
| 0,40 | $({0,40})^2$ | 0,16 |
| 0,60 | $({0,60})^2$ | 0,36 |
| 0,80 | $({0,80})^2$ | 0,64 |
| 1,00 | $({1,00})^2$ | 1,00 |

**Tabla 3: Efecto de la amplitud sobre $\lambda$, $v$ y energía relativa.**


| $A$ (cm) | $\lambda$ (cm) | $v$ (cm s$^{-1}$) | $E_{\mathrm{rel}}=A^2$ (cm²) |
| --- | --- | --- | --- |
| 0,20 | $\approx 3,13$ | $\approx 6,26$ | 0,04 |
| 0,40 | $\approx 3,12$ | $\approx 6,24$ | 0,16 |
| 0,60 | $\approx 3,13$ | $\approx 6,26$ | 0,36 |
| 0,80 | $\approx 3,12$ | $\approx 6,24$ | 0,64 |
| 1,00 | $\approx 3,13$ | $\approx 6,26$ | 1,00 |

> **Importante**  
> Pregunta guía: ¿Cambia la velocidad de la onda al variar la amplitud? ¿Qué implica esto sobre la relación entre energía y amplitud?

**Respuesta:** La velocidad se mantiene alrededor de 6,24–6,26 cm/s a pesar del incremento de amplitud. La energía relativa, en cambio, aumenta en proporción al cuadrado de la amplitud; pasa de 0,04 a 1,00 cm² al variar $A$ entre 0,20 y 1,00 cm.

---

## Cálculos

### 1. Grafique en excel $\lambda$ vs. $T$ (Parte B). Presente el gráfico en el espacio proporcionado.

Se prepara la tabla con **$T$ en el eje X** y **$\lambda$ en el eje Y**, usando las mediciones de la Tabla 1. No se inserta aquí la gráfica, solamente los datos necesarios para elaborarla en Excel.

**Tabla para la gráfica: $\lambda$ vs. $T$ (solo columnas XY).**


| $T$ (s) — X | $\lambda$ (cm) — Y |
| ----------- | ------------------ |
| 1,0067      | 6,22               |
| 0,6667      | 4,16               |
| 0,5033      | 3,12               |
| 0,4000      | 2,50               |
| 0,3400      | 2,08               |

### 2. Calcule la constantes de la ecuación que representa este gráfico. Presente la ecuación empírica.

El modelo lineal empírico que ajustamos a los puntos es:


$$
\lambda=mT+b
$$
Las constantes de la recta de mínimos cuadrados son:


$$
m=\frac{n\sum T_i\lambda_i-\left(\sum T_i\right)\left(\sum\lambda_i\right)}{n\sum T_i^2-\left(\sum T_i\right)^2}
$$

$$
b=\frac{\sum\lambda_i-m\sum T_i}{n}
$$
Se construye la tabla auxiliar (sin alterar los datos experimentales):


| $T_i$ (s) | $\lambda_i$ (cm) | $T_i^2$ (s²) | $T_i\lambda_i$ (cm·s) |
| --- | --- | --- | --- |
| 1,006667 | 6,22 | 1,013378 | 6,261467 |
| 0,666667 | 4,16 | 0,444444 | 2,773333 |
| 0,503333 | 3,12 | 0,253344 | 1,570400 |
| 0,400000 | 2,50 | 0,160000 | 1,000000 |
| 0,340000 | 2,08 | 0,115600 | 0,707200 |
| **Total** | **18,0800** | **1,986767** | **12,312400** |

También se obtiene:


$$
n=5,\qquad \sum T_i={2,916667}\ \mathrm{s},\qquad \sum\lambda_i={18,0800}\ \mathrm{cm}
$$
Sustituyendo para la pendiente:


$$
m=\frac{5({12,312400})-({2,916667})({18,0800})}{5({1,986767})-({2,916667})^2}={6,18735}\ \mathrm{cm/s}
$$
Ahora calculamos el intercepto:


$$
b=\frac{{18,0800}-({6,18735})({2,916667})}{5}={0,00671}\ \mathrm{cm}
$$
La ecuación empírica resultante es:


$$
\boxed{\lambda=({6,1874}\ \mathrm{cm/s})T + {0,0067}\ \mathrm{cm}}
$$
Para comprobar la calidad del ajuste se calcula el coeficiente de determinación:


$$
R^2=1-\frac{\sum\left(\lambda_i-\widehat\lambda_i\right)^2}{\sum\left(\lambda_i-\overline\lambda\right)^2}={0,999789}
$$
Siguiendo el criterio de la práctica del péndulo, la dispersión alrededor de la recta y las incertidumbres de las constantes pueden estimarse con:


$$
s=\sqrt{\frac{\sum(\lambda_i-\widehat\lambda_i)^2}{n-2}}
$$

$$
\sigma_m=\frac{s}{\sqrt{\sum(T_i-\overline T)^2}},\qquad \sigma_b=s\sqrt{\frac{1}{n}+\frac{\overline T^2}{\sum(T_i-\overline T)^2}}
$$

$$
s={0,02771}\ \mathrm{cm},\quad \sigma_m={0,05186}\ \mathrm{cm/s},\quad \sigma_b={0,03269}\ \mathrm{cm}
$$
Por lo tanto:


$$
m=({6,187}\pm{0,052})\ \mathrm{cm/s},\quad b=({0,007}\pm{0,033})\ \mathrm{cm}
$$
El intercepto pequeño es compatible con la relación ideal $\lambda=vT$, cuya recta pasa por el origen. En la ecuación **empírica** se conserva el intercepto obtenido por regresión, en lugar de imponerlo igual a cero.

### 3. ¿Qué representa la pendiente de este gráfico y en qué unidades?

De la relación $v=\lambda f$ y $f=1/T$ se obtiene:


$$
v=\frac{\lambda}{T}\qquad\Rightarrow\qquad\lambda=vT
$$
Al comparar con $\lambda=mT+b$, la pendiente $m$ representa la **velocidad de propagación de la onda**. Como el eje vertical está en centímetros y el horizontal en segundos, sus unidades son **cm/s**.

Para este ensayo, la pendiente estimada es:


$$
m={6,1874}\ \mathrm{cm/s}
$$
---

## ANÁLISIS DE RESULTADOS

### Parte A

#### 1. ¿La amplitud afecta la longitud de onda o la velocidad? Justifique.

No. En las pruebas mantuvimos constantes la tensión y la frecuencia; cambiar la amplitud solo modificó la altura de las crestas. Además, la Parte D mostró longitudes de onda de aproximadamente 3,12–3,13 cm y velocidades cercanas a 6,24–6,26 cm/s, aun cuando $A$ pasó de 0,20 a 1,00 cm.

#### 2. ¿Qué representa físicamente la trayectoria del punto verde? ¿Es movimiento de traslación o de oscilación?

La trayectoria es el desplazamiento transversal de una porción particular de la cuerda alrededor del equilibrio. Es un **movimiento de oscilación**, no de traslación a lo largo de la cuerda: la onda avanza horizontalmente, pero la pelotita vuelve repetidamente a la misma posición horizontal.

#### 3. ¿Por qué la amplitud disminuye con amortiguamiento? ¿A dónde va esa energía?

El amortiguamiento extrae energía de la onda mediante fuerzas disipativas. Al propagarse, la perturbación entrega parte de su energía al entorno; esa energía termina principalmente como calor y otras vibraciones, por lo que las crestas alcanzan alturas menores lejos del oscilador.

### Parte B

#### 1. Compare $f$ ajustado con $f_{\mathrm{calc}}=1/T$. Calcule el error porcentual para cada fila.

El error porcentual respecto a la frecuencia ajustada se calcula mediante:


$$
\%E_f=\frac{\left|f_{\mathrm{ajustada}}-f_{\mathrm{calc}}\right|}{f_{\mathrm{ajustada}}}\times100\%
$$
**Ejemplo para $f=1{,}50$ Hz:**


$$
\%E_f=\frac{|1{,}50-{1,500000}|}{1{,}50}\times100\%={0,00}\%
$$

| $f$ ajustada (Hz) | $f_{\mathrm{calc}}$ (Hz) | Error porcentual |
| --- | --- | --- |
| 1,00 | 0,9934 | 0,66 % |
| 1,50 | 1,5000 | 0,00 % |
| 2,00 | 1,9868 | 0,66 % |
| 2,50 | 2,5000 | 0,00 % |
| 3,00 | 2,9412 | 1,96 % |

#### 2. Reporte la velocidad promedio con su incertidumbre: $\bar v\pm\sigma_v=$ __________ cm s$^{-1}$.

Se calcula el promedio de las cinco velocidades experimentales y su **desviación estándar muestral** $\sigma_v$ (dispersión entre mediciones):


$$
\overline v=\frac{1}{n}\sum_{i=1}^{n}v_i
$$

$$
\sigma_v=\sqrt{\frac{\sum_{i=1}^n(v_i-\overline v)^2}{n-1}}
$$
Sustituyendo los valores experimentales sin redondear:


$$
\overline v=\frac{{6,17881} + {6,24000} + {6,19868} + {6,25000} + {6,11765}}{5}={6,19703}\ \mathrm{cm/s}
$$

| $v_i$ (cm/s) | $v_i-\bar v$ (cm/s) | $(v_i-\bar v)^2$ (cm²/s²) |
| --- | --- | --- |
| 6,17881 | -0,01822 | 0,0003319 |
| 6,24000 | 0,04297 | 0,0018468 |
| 6,19868 | 0,00165 | 0,0000027 |
| 6,25000 | 0,05297 | 0,0028062 |
| 6,11765 | -0,07938 | 0,0063010 |


$$
\sigma_v=\sqrt{\frac{{0,0112886}}{5-1}}={0,05312}\ \mathrm{cm/s}
$$
**Resultado:**


$$
\boxed{\overline v\pm\sigma_v=({6,20}\pm {0,05})\ \mathrm{cm/s}}
$$
Esta $\sigma_v$ corresponde a la dispersión de las cinco velocidades; no debe confundirse con $\delta v$ de cada medición de la Tabla 1.

### Parte C

#### 1. ¿La velocidad aumenta o disminuye al reducir la tensión? ¿Es consistente con la ecuación (1)?

Disminuye: pasó de 6,08 cm/s con tensión alta a 3,28 cm/s con tensión media y 1,25 cm/s con tensión baja. Esto concuerda cualitativamente con la ecuación (1), $v=\sqrt{T/\mu}$, pues al disminuir la fuerza tensora y mantenerse la cuerda, la propagación debe volverse más lenta. Los porcentajes del control no son medidas directas de fuerza en newtons.

#### 2. Si $v_{\mathrm{Alta}}/v_{\mathrm{Baja}}=k$, ¿qué implica sobre la razón $T_{\mathrm{Alta}}/T_{\mathrm{Baja}}$? (Recuerde que $v\propto\sqrt{T}$.)

Para una misma densidad lineal:


$$
\frac{v_{\mathrm{Alta}}}{v_{\mathrm{Baja}}}=\sqrt{\frac{T_{\mathrm{Alta}}}{T_{\mathrm{Baja}}}}=k
$$
Elevando al cuadrado:


$$
\frac{T_{\mathrm{Alta}}}{T_{\mathrm{Baja}}}=k^2
$$
Con las velocidades medidas:


$$
k=\frac{{6,077922}}{{1,248322}}={4,8689}
$$

$$
\boxed{\frac{T_{\mathrm{Alta}}}{T_{\mathrm{Baja}}}=({4,8689})^2\approx {23,71}}
$$
La razón obtenida se refiere a las tensiones físicas inferidas a partir de las velocidades y no a la división directa de los porcentajes mostrados por el simulador.

#### 3. Mencione una aplicación real: ¿cómo usa un guitarrista esta relación para afinar su instrumento?

El guitarrista ajusta las clavijas para modificar la tensión de las cuerdas. Al tensar una cuerda, las ondas se propagan más rápido y la frecuencia de sus modos de vibración aumenta, produciendo un sonido más agudo; al aflojarla, el tono baja.

### Parte D

#### 1. ¿Cambia $v$ al variar $A$? ¿Qué dice esto sobre la independencia entre velocidad y amplitud?

No se aprecia un cambio relevante: $v$ se encuentra alrededor de 6,24–6,26 cm/s para las cinco amplitudes. Esto reafirma que la velocidad de una onda en la cuerda está determinada por las propiedades del medio, mientras que el aumento de amplitud incrementa la energía relativa.

### Preguntas

#### 1. ¿Cómo se comparan las condiciones “Sin Extremo” y “Extremo Fijo” con escenarios del mundo real? Dé dos ejemplos concretos.

En **Sin Extremo**, las perturbaciones salen de la zona visible sin reflejarse perceptiblemente, como puede aproximarse en una cuerda muy larga o en un sistema con terminación absorbente. En **Extremo Fijo**, la cuerda está sujeta a un soporte rígido y la onda reflejada invierte su desplazamiento, como ocurre en una cuerda amarrada firmemente a una pared.

#### 2. ¿Qué factores no explorados en esta práctica podrían afectar la velocidad de la onda en una cuerda real?

La **densidad lineal** (masa por unidad de longitud), los cambios de material o de grosor, una tensión que no sea uniforme y las variaciones de temperatura que modifiquen la tensión o las propiedades de la cuerda. La ecuación $v=\sqrt{T/\mu}$ muestra explícitamente que la densidad lineal es importante.

#### 3. Explique cómo el amortiguamiento representa la disipación de energía en sistemas físicos reales (sonido en el aire, vibraciones en puentes, etc.).

En un sistema real, la amplitud disminuye cuando las vibraciones transfieren energía al entorno. El sonido pierde energía por absorción y procesos viscosos del aire, mientras que las vibraciones de un puente disminuyen por la fricción interna del material, las uniones estructurales y los dispositivos amortiguadores. En ambos casos, la energía mecánica se transforma principalmente en calor.

---

## CONCLUSIONES

1. Al variar la frecuencia de 1,00 a 3,00 Hz y mantener la tensión alta, la longitud de onda se redujo de 6,22 a 2,08 cm, mientras la rapidez promedio se mantuvo próxima a **6,20 cm/s**.
2. La regresión lineal de $\lambda$ frente a $T$ permitió obtener una pendiente de **6,187 cm/s** con $R^2=0,99979$, respaldando experimentalmente la relación $\lambda=vT$.
3. Al reducir la tensión de alta a baja, la velocidad disminuyó de **6,08 a 1,25 cm/s**, un cambio de **79,46 %**, consistente cualitativamente con $v=\sqrt{T/\mu}$.
4. El aumento de amplitud no modificó de manera apreciable la longitud de onda ni la velocidad de propagación; el indicador de energía relativa $A^2$ aumentó de **0,04 a 1,00 cm²**.
5. La observación del punto de la cuerda evidenció un movimiento transversal oscilatorio; con amortiguamiento, la amplitud disminuyó porque parte de la energía de la onda se disipó durante su recorrido.

$W=nRT\ln\left(\frac{V_{f}}{V_{i}}\right)$
$P_{f}V_{f}\ln\left(\frac{V_{f}}{V_{i}}\right)$
$P_{i}V_{i}\ln\left(\frac{V_{f}}{V_{i}}\right)$
$W_{BC} (KJ)$

