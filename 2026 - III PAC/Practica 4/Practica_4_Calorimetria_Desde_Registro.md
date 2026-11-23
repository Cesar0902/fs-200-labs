# Práctica #4 — Calorimetría

## REGISTRO DE DATOS EXPERIMENTALES

### Primera muestra metálica

| $m_m$ (g) | $m_{cal}$ (g) |
|---:|---:|
| 100,0 | 25,0 |

**Tabla 1:** Mediciones de valores de masa para el calorímetro y la muestra metálica (Primera muestra metálica).

| $m_a$ (g) | $T_{ia}$ (°C) | $T_{im}$ (°C) | $T_f$ (°C) |
|---:|---:|---:|---:|
| 140,9 | 23 | 96 | 27 |

**Tabla 2:** Mediciones de masa del agua y temperaturas inicial y final de equilibrio (Primera muestra metálica).

### Segunda muestra metálica

| $m_m$ (g) | $m_{cal}$ (g) |
|---:|---:|
| 101,7 | 25,0 |

**Tabla 3:** Mediciones de valores de masa para el calorímetro y la muestra metálica (Segunda muestra metálica).

| $m_a$ (g) | $T_{ia}$ (°C) | $T_{im}$ (°C) | $T_f$ (°C) |
|---:|---:|---:|---:|
| 141,3 | 23 | 95 | 32 |

**Tabla 4:** Mediciones de masa del agua y temperaturas inicial y final de equilibrio (Segunda muestra metálica).

### Variables y constantes

1. $m_m$: Masa de la muestra.
2. $T_f$: Temperatura de equilibrio.
3. $m_a$: Masa del agua.
4. $m_{cal}$: Masa del calorímetro.
5. $T_{ia}$: Temperatura inicial del agua.
6. $c_a$: Calor específico del agua.
7. $c_{cal}$: Calor específico del calorímetro.
8. $T_{im}$: Temperatura inicial de la muestra.

$$
c_a=4{,}182\ \frac{\mathrm J}{\mathrm g\cdot{}^\circ\mathrm C}
\qquad
c_{cal}=0{,}896\ \frac{\mathrm J}{\mathrm g\cdot{}^\circ\mathrm C}
$$

Para ambos ensayos se considera que inicialmente el calorímetro y el agua están a la misma temperatura: $T_{i,cal}=T_{ia}$.

> **Alcance de los datos:** La fotografía registra **una medición para cada muestra**, aunque el procedimiento de la guía solicita repeticiones. Por ello, se pueden calcular los calores específicos de ambos ensayos, pero no se puede estimar su error estadístico ni su precisión repetitiva sin observaciones adicionales.

---

## CÁLCULOS

### 1. Plantee la ecuación de calorimetría para el calor específico del cilindro metálico.

En el modelo de calorímetro aislado, la suma algebraica del calor intercambiado es cero ($Q_{ganado}+Q_{perdido}=0$):

$$
Q_a+Q_{cal}+Q_m=0
$$

Usando $Q=mc\Delta T$

$$
m_a c_a(T_f-T_{ia})+m_{cal}c_{cal}(T_f-T_{ia})+m_m c_m(T_f-T_{im})=0
$$

Restando a ambos lados de la ecuación el calor del agua y del calorímetro:

$$
m_m c_m(T_f-T_{im})=-\left[m_a c_a(T_f-T_{ia})+m_{cal}c_{cal}(T_f-T_{ia})\right]
$$

Finalmente, se despeja el calor específico de la muestra:

$$
\boxed{c_m=-\frac{m_a c_a(T_f-T_{ia})+m_{cal}c_{cal}(T_f-T_{ia})}{m_m(T_f-T_{im})}}
$$

La muestra caliente tiene $T_f-T_{im}<0$; el agua y el calorímetro tienen $T_f-T_{ia}>0$. De este modo, el valor despejado de $c_m$ es positivo.

### 2. Con los datos registrados en sus tablas calcule el calor específico de las muestras metálicas desconocidas para cada medición.

#### Primera muestra metálica

$$
c_{m1}=-\frac{(140{,}9)(4{,}182)(27-23)+(25{,}0)(0{,}896)(27-23)}{(100{,}0)(27-96)}
$$

$$
c_{m1}=-\frac{2\,446{,}5752}{-6\,900}=0{,}354576\ \frac{\mathrm J}{\mathrm g\cdot{}^\circ\mathrm C}
$$

$$
\boxed{c_{m1}\approx0{,}355\ \frac{\mathrm J}{\mathrm g\cdot{}^\circ\mathrm C}}
$$

#### Segunda muestra metálica

$$
c_{m2}=-\frac{(141{,}3)(4{,}182)(32-23)+(25{,}0)(0{,}896)(32-23)}{(101{,}7)(32-95)}
$$

$$
c_{m2}=-\frac{5\,519{,}8494}{-6\,407{,}1}=0{,}861521\ \frac{\mathrm J}{\mathrm g\cdot{}^\circ\mathrm C}
$$

$$
\boxed{c_{m2}\approx0{,}862\ \frac{\mathrm J}{\mathrm g\cdot{}^\circ\mathrm C}}
$$

**Resumen de los valores experimentales:**

| Muestra  | calculado (J/(g·°C)) | Valor redondeado (J/(g·°C)) | Identificación aproximada | $c_{ref}$(J/(g·°C)) |
| :------- | -------------------: | --------------------------: | :------------------------ | ------------------- |
| $c_{m1}$ |             0,354576 |                       0,355 | Latón                     | 0.350               |
| $c_{m2}$ |             0,861521 |                       0,862 | Aluminio                  | 0.900               |

### 3. Calcule la media de los valores de calor específico obtenidos en el paso anterior (uno para cada muestra):

La expresión indicada en la guía es:

$$
\overline{c}_m=\frac{\sum_{i=1}^{N}c_{mi}}{N}
$$

Como únicamente se dispone de **un ensayo para cada muestra** ($N=1$), el promedio de los datos disponibles coincide con ese único resultado:

$$
\overline{c}_{m1}=\frac{0{,}354576}{1}=0{,}354576\ \frac{\mathrm J}{\mathrm g\cdot{}^\circ\mathrm C}
$$

$$
\overline{c}_{m2}=\frac{0{,}861521}{1}=0{,}861521\ \frac{\mathrm J}{\mathrm g\cdot{}^\circ\mathrm C}
$$

**Nota:** Estas son medias aritméticas de los datos disponibles, no promedios obtenidos a partir de ensayos repetidos. Para evaluar repetibilidad deben realizarse las mediciones adicionales solicitadas en la guía.

### 4. Calcule el error estadístico (error estándar de la media) del calor específico de cada muestra:

La guía proporciona la expresión:

$$
\delta\overline{c}_m=\frac{s}{\sqrt N}=\sqrt{\frac{1}{N(N-1)}\sum_{i=1}^{N}(\overline{c}_m-c_{mi})^2}
$$

Para las dos muestras, $N=1$. Entonces el denominador incluye:

$$
N(N-1)=1(1-1)=0
$$

Por tanto, **no es posible calcular numéricamente el error estándar de la media con una sola medición**. No debe registrarse como cero: su valor queda **pendiente de ensayos adicionales**.

### 5. Si la incertidumbre de cada medición de calor específico es igual a su error estadístico ($\delta x=\sigma_x$), reporte cada medición de la forma:

$$
\langle c_m\rangle=(\overline{c}_m\pm\delta\overline{c}_m)\ \frac{\mathrm J}{\mathrm g\cdot{}^\circ\mathrm C}
$$

Con los datos actuales, los valores centrales son:

$$
\overline{c}_{m1}=0{,}355\ \frac{\mathrm J}{\mathrm g\cdot{}^\circ\mathrm C}
\qquad
\overline{c}_{m2}=0{,}862\ \frac{\mathrm J}{\mathrm g\cdot{}^\circ\mathrm C}
$$

**No es posible completar el símbolo $\pm$ con un valor estadístico justificado hasta disponer de, al menos, dos ensayos por muestra.** La guía solicita cuatro mediciones por muestra (la inicial y tres repeticiones).

---

## ANÁLISIS DE RESULTADOS

### ¿Qué efecto tendría una pérdida de calor significativa en el cálculo del calor específico del cilindro metálico?

El modelo de cálculo supone que el calor cedido por el cilindro es igual al calor recibido por el agua y el calorímetro. Si parte del calor se pierde al ambiente, el incremento de temperatura registrado puede ser menor del esperado. En ese caso, atribuiríamos al metal una transferencia de calor menor que la real y su calor específico calculado podría resultar subestimado.

### Al sumergir el cilindro metálico en el calorímetro, ¿se considera que el calor perdido por el cilindro se transfiere completamente al agua? ¿Cómo se podría minimizar la pérdida de calor al ambiente?

En el modelo ideal, el calor perdido por el metal se transfiere **al conjunto formado por el agua y el calorímetro**, no únicamente al agua. Se desprecia la transferencia al ambiente. Para acercarse a esa condición, conviene colocar rápidamente la muestra caliente, mantener cerrado el calorímetro y reducir el tiempo durante el que el sistema permanece expuesto al aire, sin impedir la medición del equilibrio térmico.

### ¿Cómo influye el material del calorímetro en la eficiencia de la transferencia de calor dentro del sistema?

El material influye por su capacidad calorífica y su conductividad térmica. El calorímetro absorbe una parte del calor cedido por el metal; esa cantidad depende de $m_{cal}c_{cal}$. Por eso se incorpora explícitamente $Q_{cal}$ al balance energético. Además, el aislamiento del conjunto ayuda a reducir el intercambio de energía con el ambiente.

### Compare el resultado obtenido para el calor específico del metal desconocido $c_m$ con los datos teóricos proporcionados por el fabricante dados en la Tabla 5 para determinar el error porcentual $\%E$, para cada valor de calor específico calculado.

La guía establece:

$$
\%E=\frac{|c_{ref}-c_m|}{c_{ref}}\times100\%
$$

**Primera muestra: comparación con latón** ($c_{ref}=0{,}350\ \mathrm{J/(g\cdot{}^\circ C)}$).

$$
\%E_1=\frac{|0{,}350-0{,}354576|}{0{,}350}\times100\%=1{,}31\%
$$

**Segunda muestra: comparación con aluminio** ($c_{ref}=0{,}900\ \mathrm{J/(g\cdot{}^\circ C)}$).

$$
\%E_2=\frac{|0{,}900-0{,}861521|}{0{,}900}\times100\%=4{,}28\%
$$

| Muestra | $c_m$ experimental (J/(g·°C)) | Material de referencia | $c_{ref}$ (J/(g·°C)) | Error porcentual |
|:--|--:|:--|--:|--:|
| Primera | 0,354576 | Latón | 0,350 | 1,31 % |
| Segunda | 0,861521 | Aluminio | 0,900 | 4,28 % |

Estos errores describen la **diferencia con los valores de referencia** de la guía. No sustituyen la incertidumbre estadística de mediciones repetidas.

### ¿Qué tan buena es la precisión de este experimento? Determine la incertidumbre relativa porcentual $\%I_p$ para cada valor de calor específico calculado.

Se utiliza:

$$
\%I_p=\frac{\delta\overline{c}_m}{\overline{c}_m}\times100\%
$$

Dado que no es posible obtener $\delta\overline{c}_m$ con una única medición por muestra, **no se puede determinar numéricamente $\%I_p$ ni evaluar la precisión estadística del experimento**. Sí podemos comparar la cercanía a los valores de referencia: el primer resultado tiene un error del 1,31 % y el segundo del 4,28 %, pero esto se refiere a la exactitud respecto a la referencia, no a la repetibilidad.

**Tabla 5: Valores de referencia para el calor específico de los metales.**

| Cilindro | Material | $c_{ref}$ (J/(g·°C)) |
|:--:|:--|--:|
| A | Zinc | 0,390 |
| B | Aluminio | 0,900 |
| C | Acero Inoxidable | 0,450 |
| D | Cobre | 0,390 |
| E | Latón | 0,350 |

---

## CONCLUSIONES

1. Aplicando la conservación de la energía al agua, el calorímetro y la muestra metálica, se obtuvo un calor específico de **0,355 J/(g·°C)** para la primera muestra y de **0,862 J/(g·°C)** para la segunda.
2. Al comparar los resultados con los valores de referencia de la guía, la primera muestra resulta compatible con **latón** (error porcentual del **1,31 %**) y la segunda con **aluminio** (error porcentual del **4,28 %**).
3. El balance energético exige considerar tanto el calor absorbido por el agua como el absorbido por el calorímetro. Omitir esta contribución produciría resultados menos representativos del intercambio térmico.
4. Con un solo ensayo por muestra no puede determinarse el error estándar ni la incertidumbre relativa porcentual. Se requieren mediciones adicionales para evaluar la precisión estadística y reportar los resultados completos con incertidumbre.
