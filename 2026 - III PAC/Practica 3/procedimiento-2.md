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

El punto seleccionado cambia su posición **de arriba hacia abajo** alrededor de un nivel de equilibrio. Esto permite distinguir dos movimientos: la perturbación avanza por la cuerda en dirección horizontal, pero cada segmento de la cuerda oscila de manera transversal. Por ello, el punto no se traslada de un extremo al otro con la onda.

##### A2. Dibuje la trayectoria del punto verde (esquema en el espacio a continuación):

La trayectoria de una partícula concreta de la cuerda puede representarse como un segmento vertical:

```text
               ↑ Máximo positivo
               │
               ●  Partícula observada
               │
───────────────┼──────────── Posición de equilibrio
               │
               ↓ Máximo negativo
```

La partícula recorre repetidamente este trayecto, mientras la forma de la onda se desplaza horizontalmente.

##### A3. Al aumentar la amplitud, ¿cambian $\lambda$ o $v$? ¿Por qué?

Al variar la amplitud entre **0,20 cm y 1,00 cm** con una frecuencia de **1,00 Hz** y tensión de **80 %**, lo que cambia es la altura de las oscilaciones. La separación horizontal entre crestas no debería modificarse y tampoco la rapidez con que avanza la onda, porque la frecuencia y las propiedades de la cuerda permanecen constantes.

En otras palabras, **la amplitud determina cuánto se aleja cada partícula del equilibrio, pero no determina la rapidez de propagación**. Aunque las partículas pueden alcanzar mayores velocidades verticales al oscilar con más amplitud, eso no significa que la onda viaje más rápido a lo largo de la cuerda.

##### A4. Describa cualitativamente qué ocurre con la amplitud tras 15 s con amortiguamiento medio:

Con amortiguamiento medio, la onda pierde parte de su energía durante el recorrido. En una cuerda impulsada continuamente desde la izquierda, se espera que las oscilaciones sean más pronunciadas cerca del generador y progresivamente menores en los puntos alejados. Después de 15 s puede observarse esa atenuación espacial: **la onda continúa propagándose, pero llega con menor amplitud a las zonas distantes**.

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

Los datos corresponden a las cinco primeras capturas de `anexos-2.pdf`; las longitudes de onda son mediciones aproximadas con la regla.


| $f$ ajustada (Hz) | $\lambda$ (cm) | $t_3$ (s) |
| --- | --- | --- |
| 1,00 | 6,21 | 3,00 |
| 1,50 | 4,16 | 2,01 |
| 2,00 | 3,12 | 1,53 |
| 2,50 | 2,50 | 1,23 |
| 3,00 | 2,08 | 1,01 |

#### Procedimientos para completar la Tabla 1

##### 1. Cálculo del período $T$

El período corresponde al tiempo de una oscilación completa. Como el cronómetro registró tres oscilaciones, se divide su tiempo entre tres:


$$
T=\frac{t_3}{3}
$$

| $f$ ajustada (Hz) | Sustitución | $T$ (s) |
| --- | --- | --- |
| 1,00 | ${3,00}/3$ | 1,0000 |
| 1,50 | ${2,01}/3$ | 0,6700 |
| 2,00 | ${1,53}/3$ | 0,5100 |
| 2,50 | ${1,23}/3$ | 0,4100 |
| 3,00 | ${1,01}/3$ | 0,3367 |

##### 2. Cálculo de la frecuencia experimental $f_{\mathrm{calc}}$

La frecuencia calculada se obtiene del período que se midió, no del valor nominal del control:


$$
f_{\mathrm{calc}}=\frac{1}{T}=\frac{3}{t_3}
$$

| $f$ ajustada (Hz) | Sustitución | $f_{\mathrm{calc}}$ (Hz) |
| --- | --- | --- |
| 1,00 | $3/{3,00}$ | 1,0000 |
| 1,50 | $3/{2,01}$ | 1,4925 |
| 2,00 | $3/{1,53}$ | 1,9608 |
| 2,50 | $3/{1,23}$ | 2,4390 |
| 3,00 | $3/{1,01}$ | 2,9703 |

##### 3. Cálculo de la velocidad de propagación $v$

La expresión $v=\lambda f$ se aplica usando la frecuencia experimental $f_{\mathrm{calc}}$, calculada a partir del tiempo medido:


$$
v=\lambda f_{\mathrm{calc}}=\frac{\lambda}{T}=\frac{3\lambda}{t_3}
$$

| $f$ ajustada (Hz) | Sustitución $3\lambda/t_3$ | $v$ (cm/s) |
| --- | --- | --- |
| 1,00 | $3({6,21})/{3,00}$ | 6,21 |
| 1,50 | $3({4,16})/{2,01}$ | 6,21 |
| 2,00 | $3({3,12})/{1,53}$ | 6,12 |
| 2,50 | $3({2,50})/{1,23}$ | 6,10 |
| 3,00 | $3({2,08})/{1,01}$ | 6,18 |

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
| 1,00 | $0,01/({3,00}/3)^2$ | 0,0100 |
| 1,50 | $0,01/({2,01}/3)^2$ | 0,0223 |
| 2,00 | $0,01/({1,53}/3)^2$ | 0,0384 |
| 2,50 | $0,01/({1,23}/3)^2$ | 0,0595 |
| 3,00 | $0,01/({1,01}/3)^2$ | 0,0882 |

La expresión indicada en la práctica es:


$$
\delta v=v\sqrt{\left(\frac{\delta\lambda}{\lambda}\right)^2+\left(\frac{\delta f}{f_{\mathrm{calc}}}\right)^2}
$$
Como $f_{\mathrm{calc}}=1/T$, también se cumple $\delta f/f_{\mathrm{calc}}=\delta T/T$. De este modo:


$$
\delta v=v\sqrt{\left(\frac{0{,}05}{\lambda}\right)^2+\left(\frac{0{,}01}{T}\right)^2}
$$
**Ejemplo para $f={1,50}\ \mathrm{Hz}$:**


$$
T=\frac{{2,01}}{3}={0,670000}\ \mathrm{s}
$$

$$
f_{\mathrm{calc}}=\frac{3}{{2,01}}={1,492537}\ \mathrm{Hz}
$$

$$
v=\frac{3({4,16})}{{2,01}}={6,20896}\ \mathrm{cm/s}
$$

$$
\delta v={6,20896}\sqrt{\left(\frac{0{,}05}{{4,16}}\right)^2+\left(\frac{0{,}01}{{0,670000}}\right)^2}={0,11898}\ \mathrm{cm/s}
$$
Aplicando la misma expresión a todas las mediciones:


| $f$ ajustada (Hz) | Sustitución de $\delta v$ | $\delta v$ (cm/s) |
| --- | --- | --- |
| 1,00 | ${6,2100}\sqrt{(0,05/{6,21})^2+(0,01/{1,0000})^2}$ | 0,08 |
| 1,50 | ${6,2090}\sqrt{(0,05/{4,16})^2+(0,01/{0,6700})^2}$ | 0,12 |
| 2,00 | ${6,1176}\sqrt{(0,05/{3,12})^2+(0,01/{0,5100})^2}$ | 0,15 |
| 2,50 | ${6,0976}\sqrt{(0,05/{2,50})^2+(0,01/{0,4100})^2}$ | 0,19 |
| 3,00 | ${6,1782}\sqrt{(0,05/{2,08})^2+(0,01/{0,3367})^2}$ | 0,24 |

**Tabla 1: Propiedades de onda para diferentes frecuencias (Tensión Alta).**


| $f$ (Hz) | $\lambda$ (cm) | $T$ (s) | $f_{\mathrm{calc}}$ (Hz) | $v$ (cm s$^{-1}$) | $\delta v$ (cm s$^{-1}$) |
| --- | --- | --- | --- | --- | --- |
| 1,00 | 6,21 | 1,0000 | 1,0000 | 6,21 | 0,08 |
| 1,50 | 4,16 | 0,6700 | 1,4925 | 6,21 | 0,12 |
| 2,00 | 3,12 | 0,5100 | 1,9608 | 6,12 | 0,15 |
| 2,50 | 2,50 | 0,4100 | 2,4390 | 6,10 | 0,19 |
| 3,00 | 2,08 | 0,3367 | 2,9703 | 6,18 | 0,24 |

*Los valores se calcularon sin redondeos intermedios y se redondearon únicamente para su presentación.*

---

### Parte C: Efecto de la tensión

Configure: $f=2.00$ Hz, Amplitud = 0.50 cm, Amortiguamiento = Ninguno, Sin Extremo.

Mida $\lambda$, $T$ y calcule $v$ para los tres niveles de tensión disponibles:

#### Datos registrados de las capturas


| Tensión | $\lambda$ (cm) | $t_3$ (s) |
| --- | --- | --- |
| Alta (80 %) | 3,12 | 1,52 |
| Media (40 %) | 1,66 | 1,54 |
| Baja (20 %) | 0,62 | 1,52 |

#### Procedimientos para completar la Tabla 2

##### 1. Cálculo del período $T$

Se divide el tiempo de tres oscilaciones completas entre tres:


$$
T=\frac{t_3}{3}
$$

| Tensión | Sustitución | $T$ (s) |
| --- | --- | --- |
| Alta (80 %) | ${1,52}/3$ | 0,5067 |
| Media (40 %) | ${1,54}/3$ | 0,5133 |
| Baja (20 %) | ${1,52}/3$ | 0,5067 |

##### 2. Cálculo de la velocidad de propagación $v$

Se calcula con el período de cada ensayo:


$$
v=\lambda f=\frac{\lambda}{T}=\frac{3\lambda}{t_3}
$$
**Tensión alta (80 %):**


$$
v_{\mathrm{alta}}=\frac{3({3,12})}{{1,52}}={6,15789}\ \mathrm{cm/s}\approx{6,16}\ \mathrm{cm/s}
$$
**Tensión media (40 %):**


$$
v_{\mathrm{media}}=\frac{3({1,66})}{{1,54}}={3,23377}\ \mathrm{cm/s}\approx{3,23}\ \mathrm{cm/s}
$$
**Tensión baja (20 %):**


$$
v_{\mathrm{baja}}=\frac{3({0,62})}{{1,52}}={1,22368}\ \mathrm{cm/s}\approx{1,22}\ \mathrm{cm/s}
$$
##### 3. Cálculo del cambio porcentual respecto a la tensión alta

El cambio porcentual se calcula como:


$$
\%\mathrm{Cambio}=\frac{|v_{\mathrm{Alta}}-v_{\mathrm{nueva}}|}{v_{\mathrm{Alta}}}\times100\%
$$
**Tensión media (40 %):**


$$
\%\mathrm{Cambio}=\frac{|{6,157895}-{3,233766}|}{{6,157895}}\times100\%={47,49}\%
$$
**Tensión baja (20 %):**


$$
\%\mathrm{Cambio}=\frac{|{6,157895}-{1,223684}|}{{6,157895}}\times100\%={80,13}\%
$$
**Tabla 2: Efecto de la tensión sobre la velocidad de la onda ($f=2.00$ Hz).**


| Tensión | $\lambda$ (cm) | $T$ (s) | $v$ (cm s$^{-1}$) | % Cambio respecto a Alta |
| --- | --- | --- | --- | --- |
| Alta (80 %) | 3,12 | 0,5067 | 6,16 | — |
| Media (40 %) | 1,66 | 0,5133 | 3,23 | 47,49 % |
| Baja (20 %) | 0,62 | 0,5067 | 1,22 | 80,13 % |

---

### Parte D: Efecto de la amplitud sobre la energía

Configure: $f=2.00$ Hz, Tensión = Alta, Amortiguamiento = Ninguno, Sin Extremo.

Varíe la amplitud según la tabla. Para cada caso, mida $\lambda$ y $v$, y calcule la energía relativa $E_{\mathrm{rel}}=A^2$.

#### Datos registrados de las capturas


| $A$ (cm) | $\lambda$ (cm) |
| --- | --- |
| 0,20 | $\approx 3,13$ |
| 0,40 | $\approx 3,13$ |
| 0,60 | $\approx 3,13$ |
| 0,80 | $\approx 3,13$ |
| 1,00 | $\approx 3,13$ |

#### Procedimientos para completar la Tabla 3

##### 1. Medición de la longitud de onda $\lambda$

Se identifica la posición de dos crestas consecutivas y se calcula su separación:


$$
\lambda=x_2-x_1
$$
**Ejemplo de una captura:** dos crestas se leen aproximadamente en $x_1=1{,}00$ cm y $x_2=4{,}13$ cm:


$$
\lambda\approx4{,}13-1{,}00=3{,}13\ \mathrm{cm}
$$
##### 2. Cálculo de la velocidad de propagación $v$

Como la frecuencia se mantiene en $2{,}00$ Hz, se usa:


$$
v=\lambda f=2{,}00\lambda
$$

| $A$ (cm) | Sustitución $\lambda f$ | $v$ (cm/s) |
| --- | --- | --- |
| 0,20 | ${3,13}\times 2,00$ | $\approx 6,26$ |
| 0,40 | ${3,13}\times 2,00$ | $\approx 6,26$ |
| 0,60 | ${3,13}\times 2,00$ | $\approx 6,26$ |
| 0,80 | ${3,13}\times 2,00$ | $\approx 6,26$ |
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
| 0,40 | $\approx 3,13$ | $\approx 6,26$ | 0,16 |
| 0,60 | $\approx 3,13$ | $\approx 6,26$ | 0,36 |
| 0,80 | $\approx 3,13$ | $\approx 6,26$ | 0,64 |
| 1,00 | $\approx 3,13$ | $\approx 6,26$ | 1,00 |

> **Importante**  
> Pregunta guía: ¿Cambia la velocidad de la onda al variar la amplitud? ¿Qué implica esto sobre la relación entre energía y amplitud?

**Respuesta:** Los cinco valores de velocidad son aproximadamente 6,26 cm/s: el tamaño del movimiento transversal no altera la rapidez con que la perturbación avanza. Sí aumenta el indicador de energía $A^2$, que alcanza 25 veces su valor inicial al quintuplicar la amplitud.

---

## Cálculos

### 1. Grafique en excel $\lambda$ vs. $T$ (Parte B). Presente el gráfico en el espacio proporcionado.

Se prepara la tabla con **$T$ en el eje X** y **$\lambda$ en el eje Y**, usando las mediciones de la Tabla 1. No se inserta aquí la gráfica, solamente los datos necesarios para elaborarla en Excel.

**Tabla para la gráfica: $\lambda$ vs. $T$ (solo columnas XY).**


| $T$ (s) — X | $\lambda$ (cm) — Y |
| --- | --- |
| 1,0000 | 6,21 |
| 0,6700 | 4,16 |
| 0,5100 | 3,12 |
| 0,4100 | 2,50 |
| 0,3367 | 2,08 |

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
| 1,000000 | 6,21 | 1,000000 | 6,210000 |
| 0,670000 | 4,16 | 0,448900 | 2,787200 |
| 0,510000 | 3,12 | 0,260100 | 1,591200 |
| 0,410000 | 2,50 | 0,168100 | 1,025000 |
| 0,336667 | 2,08 | 0,113344 | 0,700267 |
| **Total** | **18,0700** | **1,990444** | **12,313667** |

También se obtiene:


$$
n=5,\qquad \sum T_i={2,926667}\ \mathrm{s},\qquad \sum\lambda_i={18,0700}\ \mathrm{cm}
$$
Sustituyendo para la pendiente:


$$
m=\frac{5({12,313667})-({2,926667})({18,0700})}{5({1,990444})-({2,926667})^2}={6,26131}\ \mathrm{cm/s}
$$
Ahora calculamos el intercepto:


$$
b=\frac{{18,0700}-({6,26131})({2,926667})}{5}={-0,05096}\ \mathrm{cm}
$$
La ecuación empírica resultante es:


$$
\boxed{\lambda=({6,2613}\ \mathrm{cm/s})T - {0,0510}\ \mathrm{cm}}
$$
Para comprobar la calidad del ajuste se calcula el coeficiente de determinación:


$$
R^2=1-\frac{\sum\left(\lambda_i-\widehat\lambda_i\right)^2}{\sum\left(\lambda_i-\overline\lambda\right)^2}={0,999858}
$$
Siguiendo el criterio de la práctica del péndulo, la dispersión alrededor de la recta y las incertidumbres de las constantes pueden estimarse con:


$$
s=\sqrt{\frac{\sum(\lambda_i-\widehat\lambda_i)^2}{n-2}}
$$

$$
\sigma_m=\frac{s}{\sqrt{\sum(T_i-\overline T)^2}},\qquad \sigma_b=s\sqrt{\frac{1}{n}+\frac{\overline T^2}{\sum(T_i-\overline T)^2}}
$$

$$
s={0,02266}\ \mathrm{cm},\quad \sigma_m={0,04302}\ \mathrm{cm/s},\quad \sigma_b={0,02714}\ \mathrm{cm}
$$
Por lo tanto:


$$
m=({6,261}\pm{0,043})\ \mathrm{cm/s},\quad b=({-0,051}\pm{0,027})\ \mathrm{cm}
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
m={6,2613}\ \mathrm{cm/s}
$$
---

## ANÁLISIS DE RESULTADOS

### Parte A

#### 1. ¿La amplitud afecta la longitud de onda o la velocidad? Justifique.

La amplitud no determina la distancia entre crestas ni la rapidez con que la perturbación viaja por la cuerda. En la Parte D, para todas las amplitudes se obtuvo $\lambda\approx3{,}13$ cm y $v\approx6{,}26$ cm/s. Lo que cambia visiblemente es la altura de las oscilaciones y la energía asociada.

#### 2. ¿Qué representa físicamente la trayectoria del punto verde? ¿Es movimiento de traslación o de oscilación?

Indica cómo vibra localmente el material de la cuerda a medida que pasa la perturbación. La pelotita describe una oscilación vertical periódica; no está siendo transportada desde el generador hasta el otro extremo.

#### 3. ¿Por qué la amplitud disminuye con amortiguamiento? ¿A dónde va esa energía?

Porque parte del trabajo realizado por el generador se disipa durante el movimiento, en lugar de seguir transportándose íntegramente por la cuerda. La energía se transfiere al medio y al ambiente, en forma de calor y pequeñas vibraciones; por eso la amplitud disminuye con la distancia.

### Parte B

#### 1. Compare $f$ ajustado con $f_{\mathrm{calc}}=1/T$. Calcule el error porcentual para cada fila.

El error porcentual respecto a la frecuencia ajustada se calcula mediante:


$$
\%E_f=\frac{\left|f_{\mathrm{ajustada}}-f_{\mathrm{calc}}\right|}{f_{\mathrm{ajustada}}}\times100\%
$$
**Ejemplo para $f=1{,}50$ Hz:**


$$
\%E_f=\frac{|1{,}50-{1,492537}|}{1{,}50}\times100\%={0,50}\%
$$

| $f$ ajustada (Hz) | $f_{\mathrm{calc}}$ (Hz) | Error porcentual |
| --- | --- | --- |
| 1,00 | 1,0000 | 0,00 % |
| 1,50 | 1,4925 | 0,50 % |
| 2,00 | 1,9608 | 1,96 % |
| 2,50 | 2,4390 | 2,44 % |
| 3,00 | 2,9703 | 0,99 % |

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
\overline v=\frac{{6,21000} + {6,20896} + {6,11765} + {6,09756} + {6,17822}}{5}={6,16248}\ \mathrm{cm/s}
$$

| $v_i$ (cm/s) | $v_i-\bar v$ (cm/s) | $(v_i-\bar v)^2$ (cm²/s²) |
| --- | --- | --- |
| 6,21000 | 0,04752 | 0,0022585 |
| 6,20896 | 0,04648 | 0,0021603 |
| 6,11765 | -0,04483 | 0,0020097 |
| 6,09756 | -0,06492 | 0,0042140 |
| 6,17822 | 0,01574 | 0,0002478 |


$$
\sigma_v=\sqrt{\frac{{0,0108902}}{5-1}}={0,05218}\ \mathrm{cm/s}
$$
**Resultado:**


$$
\boxed{\overline v\pm\sigma_v=({6,16}\pm {0,05})\ \mathrm{cm/s}}
$$
Esta $\sigma_v$ corresponde a la dispersión de las cinco velocidades; no debe confundirse con $\delta v$ de cada medición de la Tabla 1.

### Parte C

#### 1. ¿La velocidad aumenta o disminuye al reducir la tensión? ¿Es consistente con la ecuación (1)?

Los resultados muestran una reducción clara de velocidad: 6,16, 3,23 y 1,22 cm/s para los tres ajustes de tensión. El sentido de este cambio es consistente con la expresión $v=\sqrt{T/\mu}$, que relaciona mayor tensión con mayor velocidad, aunque los porcentajes de la interfaz no equivalen necesariamente a tensiones físicas proporcionales.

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
k=\frac{{6,157895}}{{1,223684}}={5,0323}
$$

$$
\boxed{\frac{T_{\mathrm{Alta}}}{T_{\mathrm{Baja}}}=({5,0323})^2\approx {25,32}}
$$
La razón obtenida se refiere a las tensiones físicas inferidas a partir de las velocidades y no a la división directa de los porcentajes mostrados por el simulador.

#### 3. Mencione una aplicación real: ¿cómo usa un guitarrista esta relación para afinar su instrumento?

Cuando una nota está grave respecto a la afinación deseada, el músico puede aumentar la tensión con la clavija y elevar su frecuencia de vibración. Si la nota está demasiado aguda, reduce la tensión. La longitud de la cuerda y su densidad lineal también influyen en el tono.

### Parte D

#### 1. ¿Cambia $v$ al variar $A$? ¿Qué dice esto sobre la independencia entre velocidad y amplitud?

La rapidez de propagación se mantuvo aproximadamente en 6,26 cm/s aun cuando la amplitud pasó de 0,20 a 1,00 cm. Por tanto, la velocidad es esencialmente independiente de la amplitud dentro de las condiciones de este simulador.

### Preguntas

#### 1. ¿Cómo se comparan las condiciones “Sin Extremo” y “Extremo Fijo” con escenarios del mundo real? Dé dos ejemplos concretos.

**Sin Extremo** representa una situación ideal en la que la onda continúa propagándose sin que la frontera devuelva una reflexión visible; un ejemplo aproximado es una cuerda larga que se extiende fuera del área de estudio. **Extremo Fijo** describe una cuerda con el extremo sujeto, como una cuerda de instrumento anclada en el puente, donde la perturbación se refleja.

#### 2. ¿Qué factores no explorados en esta práctica podrían afectar la velocidad de la onda en una cuerda real?

Entre los factores adicionales están el diámetro y la composición de la cuerda (que determinan $\mu$), la falta de uniformidad de la tensión, la elasticidad real del material y los cambios térmicos que alteran sus condiciones. Un medio que no sea homogéneo también puede producir velocidades distintas a lo largo del recorrido.

#### 3. Explique cómo el amortiguamiento representa la disipación de energía en sistemas físicos reales (sonido en el aire, vibraciones en puentes, etc.).

El amortiguamiento modela la disminución gradual de la energía disponible para sostener una vibración. En el aire, parte de la energía sonora se disipa por viscosidad y absorción; en un puente, las deformaciones internas y los amortiguadores convierten la energía vibratoria en calor, lo que reduce la amplitud y evita oscilaciones excesivas.

---

## CONCLUSIONES

1. El período y la frecuencia experimentales se relacionaron de forma inversa, mientras la velocidad promedio de las cinco mediciones resultó **6,16 cm/s**, con una dispersión muestral de **0,05 cm/s**.
2. Los cinco puntos de $\lambda$ frente a $T$ fueron casi lineales: la pendiente de **6,261 cm/s** y el coeficiente $R^2=0,99986$ muestran buena concordancia con la velocidad de propagación en una cuerda de tensión constante.
3. La reducción de la tensión mostró un descenso de rapidez desde **6,16 hasta 1,22 cm/s**, lo que confirma experimentalmente la dependencia de la propagación respecto a las propiedades del medio.
4. La energía relativa aumentó según $A^2$, aunque la rapidez se mantuvo aproximadamente en **6,26 cm/s** para las amplitudes estudiadas.
5. Se distinguió el movimiento vertical de las partículas del desplazamiento horizontal de la onda, y se reconoció la función del amortiguamiento como mecanismo de disipación de energía.
