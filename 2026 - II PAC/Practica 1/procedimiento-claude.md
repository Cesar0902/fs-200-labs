# Cálculos y Análisis de Resultados — Práctica #1: Oscilaciones de Torsión y Momento de Inercia

---

## 1. Período de oscilación e incertidumbre $\delta T$

Para cada cuerpo se registraron $N=10$ valores de semiperíodo. El período completo se calcula como:

$$T = 2,\langle t_{1/2} \rangle$$

La incertidumbre del promedio corresponde a la desviación estándar de la media:

$$\sigma_{\bar{t}} = \frac{\sigma_t}{\sqrt{N}}, \qquad \sigma_t = \sqrt{\frac{\sum_{i=1}^{N}(t_i - \langle t_{1/2}\rangle)^2}{N-1}}$$

Como $T = 2\langle t_{1/2}\rangle$, la incertidumbre se propaga multiplicando por 2:

$$\delta T = 2,\sigma_{\bar{t}}$$

### Cálculos

|Objeto|$\langle t_{1/2}\rangle$ (s)|$\sum(t_i-\bar{t})^2$|$\sigma_t$ (s)|$\sigma_{\bar{t}}$ (s)|$\delta T$ (s)|
|---|---|---|---|---|---|
|Esfera|0,968|0,000552|0,00784|0,00248|0,00495|
|Disco|0,890|0,000238|0,00515|0,00163|0,00325|
|Cilindro|0,488|0,000068|0,00275|0,00087|0,00174|
|Varilla|1,427|0,000688|0,00875|0,00277|0,00553|

### Períodos experimentales

$$T_{\text{esfera}} = 1{,}935 \pm 0{,}005 \text{ s}$$

$$T_{\text{disco}} = 1{,}779 \pm 0{,}003 \text{ s}$$

$$T_{\text{cilindro}} = 0{,}976 \pm 0{,}002 \text{ s}$$

$$T_{\text{varilla}} = 2{,}854 \pm 0{,}006 \text{ s}$$

---

## 2. Torque vs. ángulo y constante de restauración $\kappa$

El torque en cada punto se obtiene como $\tau = rF$, con $r = 0{,}10$ m.

### Tabla 1 completada

|$\theta$ (rad)|$\pi/2 \approx 1{,}571$|$\pi \approx 3{,}142$|$3\pi/2 \approx 4{,}712$|$2\pi \approx 6{,}283$|
|---|---|---|---|---|
|$F$ (N)|0,3|0,6|0,9|1,2|
|$\tau$ (N·m)|0,03|0,06|0,09|0,12|

La gráfica $\tau = f(\theta)$ es una línea recta que pasa por el origen, confirmando la Ley de Hooke torsional $\tau = \kappa\theta$.

### Regresión lineal forzada por el origen ($y = Bx$)

$$\kappa = \frac{\sum \theta_i,\tau_i}{\sum \theta_i^2} = \frac{(1{,}571)(0{,}03)+(3{,}142)(0{,}06)+(4{,}712)(0{,}09)+(6{,}283)(0{,}12)}{1{,}571^2+3{,}142^2+4{,}712^2+6{,}283^2}$$

$$\kappa = \frac{0{,}04712+0{,}18850+0{,}42412+0{,}75398}{2{,}467+9{,}870+22{,}207+39{,}478} = \frac{1{,}41372}{74{,}022} = 0{,}01910 \text{ N·m/rad}$$

Para la incertidumbre, se estima el error estándar del ajuste. Como los cuatro puntos son perfectamente colineales (los datos muestran una relación exactamente lineal), el error estándar residual es prácticamente nulo. Propagando la incertidumbre instrumental ($\delta\tau = r,\delta F = 0{,}10 \times 0{,}05 = 0{,}005$ N·m):

$$\delta\kappa \approx \frac{\delta\tau}{\theta_{\text{max}}} \approx \frac{0{,}005}{6{,}283} \approx 0{,}0008 \text{ N·m/rad}$$

$$\boxed{\kappa = \langle 0{,}0191 \rangle \pm 0{,}0008 \text{ N·m/rad}}$$

---

## 3. Constante de restauración (resumen del gráfico)

De la pendiente del gráfico $\tau$ vs. $\theta$ se confirma:

$$\kappa = \langle, 0{,}0191, \rangle \pm 0{,}0008 \text{ N·m/rad}$$

---

## 4. Momento de inercia experimental

A partir de $T = 2\pi\sqrt{I/\kappa}$, despejando:

$$I_{\text{exp}} = \frac{\kappa,T^2}{4\pi^2}$$

La propagación de incertidumbre con el método diferencial (variables: $\kappa$ y $T$):

$$\frac{\delta I}{I} = \sqrt{\left(\frac{\delta\kappa}{\kappa}\right)^2 + \left(2,\frac{\delta T}{T}\right)^2}$$

$$\delta I = I\sqrt{\left(\frac{\delta\kappa}{\kappa}\right)^2 + \left(\frac{2,\delta T}{T}\right)^2}$$

Con $\kappa = 0{,}0191$ N·m/rad, $\delta\kappa = 0{,}0008$ N·m/rad → $\delta\kappa/\kappa = 0{,}04188$.

### Esfera — $T = 1{,}935$ s, $\delta T = 0{,}005$ s

$$I = \frac{0{,}0191 \times (1{,}935)^2}{4\pi^2} = \frac{0{,}0191 \times 3{,}7442}{39{,}478} = \frac{0{,}071514}{39{,}478} = 1{,}811 \times 10^{-3} \text{ kg·m}^2$$

$$\frac{\delta I}{I} = \sqrt{(0{,}04188)^2 + \left(\frac{2 \times 0{,}005}{1{,}935}\right)^2} = \sqrt{0{,}001754+0{,}000027} = \sqrt{0{,}001781} = 0{,}04220$$

$$\delta I = 1{,}811\times10^{-3} \times 0{,}04220 = 7{,}6\times10^{-5} \text{ kg·m}^2$$

$$\boxed{I_{\text{esfera}} = (1{,}811 \pm 0{,}076) \times 10^{-3} \text{ kg·m}^2}$$

### Disco — $T = 1{,}779$ s, $\delta T = 0{,}003$ s

$$I = \frac{0{,}0191 \times (1{,}779)^2}{4\pi^2} = \frac{0{,}0191 \times 3{,}1649}{39{,}478} = \frac{0{,}060450}{39{,}478} = 1{,}531 \times 10^{-3} \text{ kg·m}^2$$

$$\frac{\delta I}{I} = \sqrt{(0{,}04188)^2 + \left(\frac{2 \times 0{,}003}{1{,}779}\right)^2} = \sqrt{0{,}001754+0{,}000011} = 0{,}04200$$

$$\delta I = 1{,}531\times10^{-3} \times 0{,}04200 = 6{,}4\times10^{-5} \text{ kg·m}^2$$

$$\boxed{I_{\text{disco}} = (1{,}531 \pm 0{,}064) \times 10^{-3} \text{ kg·m}^2}$$

### Cilindro — $T = 0{,}976$ s, $\delta T = 0{,}002$ s

$$I = \frac{0{,}0191 \times (0{,}976)^2}{4\pi^2} = \frac{0{,}0191 \times 0{,}9526}{39{,}478} = \frac{0{,}018195}{39{,}478} = 4{,}609 \times 10^{-4} \text{ kg·m}^2$$

$$\frac{\delta I}{I} = \sqrt{(0{,}04188)^2 + \left(\frac{2 \times 0{,}002}{0{,}976}\right)^2} = \sqrt{0{,}001754+0{,}000017} = 0{,}04202$$

$$\delta I = 4{,}609\times10^{-4} \times 0{,}04202 = 1{,}9\times10^{-5} \text{ kg·m}^2$$

$$\boxed{I_{\text{cilindro}} = (4{,}609 \pm 0{,}194) \times 10^{-4} \text{ kg·m}^2}$$

### Varilla — $T = 2{,}854$ s, $\delta T = 0{,}006$ s

$$I = \frac{0{,}0191 \times (2{,}854)^2}{4\pi^2} = \frac{0{,}0191 \times 8{,}1453}{39{,}478} = \frac{0{,}155576}{39{,}478} = 3{,}940 \times 10^{-3} \text{ kg·m}^2$$

$$\frac{\delta I}{I} = \sqrt{(0{,}04188)^2 + \left(\frac{2 \times 0{,}006}{2{,}854}\right)^2} = \sqrt{0{,}001754+0{,}000018} = 0{,}04202$$

$$\delta I = 3{,}940\times10^{-3} \times 0{,}04202 = 1{,}66\times10^{-4} \text{ kg·m}^2$$

$$\boxed{I_{\text{varilla}} = (3{,}940 \pm 0{,}166) \times 10^{-3} \text{ kg·m}^2}$$

---

## 5. Momento de inercia teórico

Se usan las fórmulas del marco teórico con los datos de la Tabla 2, y se propaga la incertidumbre con el método diferencial.

**Incertidumbres instrumentales:** $\delta M = 0{,}001$ kg, $\delta R = 0{,}001$ m, $\delta L = 0{,}001$ m.

### Esfera — $M = 0{,}8600$ kg, $R = 0{,}070$ m

$$I = \frac{2}{5}MR^2 = \frac{2}{5}(0{,}8600)(0{,}070)^2 = 0{,}4\times 0{,}8600\times 0{,}0049 = 1{,}685\times10^{-3} \text{ kg·m}^2$$

Propagación: $\dfrac{\delta I}{I} = \sqrt{\left(\dfrac{\delta M}{M}\right)^2 + \left(2\dfrac{\delta R}{R}\right)^2} = \sqrt{\left(\dfrac{0{,}001}{0{,}860}\right)^2+\left(\dfrac{2\times0{,}001}{0{,}070}\right)^2} = \sqrt{1{,}35\times10^{-6}+8{,}16\times10^{-4}} = 0{,}02857$

$$\delta I = 1{,}685\times10^{-3}\times 0{,}02857 = 4{,}8\times10^{-5} \text{ kg·m}^2$$

$$\boxed{I_{\text{esfera}} = (1{,}685 \pm 0{,}048) \times 10^{-3} \text{ kg·m}^2}$$

### Disco — $M = 0{,}285$ kg, $R = 0{,}105$ m

$$I = \frac{1}{2}MR^2 = \frac{1}{2}(0{,}285)(0{,}105)^2 = 0{,}5\times0{,}285\times0{,}011025 = 1{,}570\times10^{-3} \text{ kg·m}^2$$

$$\frac{\delta I}{I} = \sqrt{\left(\frac{0{,}001}{0{,}285}\right)^2+\left(\frac{2\times0{,}001}{0{,}105}\right)^2} = \sqrt{1{,}23\times10^{-5}+3{,}63\times10^{-4}} = 0{,}01940$$

$$\delta I = 1{,}570\times10^{-3}\times 0{,}01940 = 3{,}0\times10^{-5} \text{ kg·m}^2$$

$$\boxed{I_{\text{disco}} = (1{,}570 \pm 0{,}030) \times 10^{-3} \text{ kg·m}^2}$$

### Cilindro macizo — $M = 0{,}391$ kg, $R = 0{,}050$ m

$$I = \frac{1}{2}MR^2 = \frac{1}{2}(0{,}391)(0{,}050)^2 = 0{,}5\times0{,}391\times0{,}0025 = 4{,}888\times10^{-4} \text{ kg·m}^2$$

$$\frac{\delta I}{I} = \sqrt{\left(\frac{0{,}001}{0{,}391}\right)^2+\left(\frac{2\times0{,}001}{0{,}050}\right)^2} = \sqrt{6{,}54\times10^{-6}+1{,}60\times10^{-3}} = 0{,}04013$$

$$\delta I = 4{,}888\times10^{-4}\times 0{,}04013 = 1{,}96\times10^{-5} \text{ kg·m}^2$$

$$\boxed{I_{\text{cilindro}} = (4{,}888 \pm 0{,}196) \times 10^{-4} \text{ kg·m}^2}$$

### Varilla — $M = 0{,}1336$ kg, $L = 0{,}590$ m

$$I = \frac{1}{12}ML^2 = \frac{1}{12}(0{,}1336)(0{,}590)^2 = \frac{1}{12}\times0{,}1336\times0{,}3481 = 3{,}874\times10^{-3} \text{ kg·m}^2$$

$$\frac{\delta I}{I} = \sqrt{\left(\frac{0{,}001}{0{,}1336}\right)^2+\left(\frac{2\times0{,}001}{0{,}590}\right)^2} = \sqrt{5{,}60\times10^{-5}+1{,}15\times10^{-5}} = 0{,}00826$$

$$\delta I = 3{,}874\times10^{-3}\times 0{,}00826 = 3{,}2\times10^{-5} \text{ kg·m}^2$$

$$\boxed{I_{\text{varilla}} = (3{,}874 \pm 0{,}032) \times 10^{-3} \text{ kg·m}^2}$$

---

## 6. Tabla comparativa (Tabla 5)

$$I_p = \frac{\delta I_{\text{exp}}}{\langle I_{\text{exp}}\rangle}\times100%, \qquad E_% = \frac{|\langle I_{\text{teo}}\rangle - \langle I_{\text{exp}}\rangle|}{|\langle I_{\text{teo}}\rangle|}\times100%$$

|Cuerpo|$\langle I_{\text{teo}}\rangle$ (kg·m²)|$\langle I_{\text{exp}}\rangle$ (kg·m²)|$I_p$ (%)|$E_%$ (%)|
|---|---|---|---|---|
|Esfera|$1{,}685\times10^{-3}$|$1{,}811\times10^{-3}$|4,2|7,5|
|Disco|$1{,}570\times10^{-3}$|$1{,}531\times10^{-3}$|4,2|2,5|
|Cilindro|$4{,}888\times10^{-4}$|$4{,}609\times10^{-4}$|4,2|5,7|
|Varilla|$3{,}874\times10^{-3}$|$3{,}940\times10^{-3}$|4,2|1,7|

---

# Análisis de Resultados

## 1. Efecto de duplicar el momento de inercia sobre el período

Partiendo de la ecuación del período:

$$T = 2\pi\sqrt{\frac{I}{\kappa}}$$

Si $I' = 2I$ con $\kappa$ constante:

$$T' = 2\pi\sqrt{\frac{2I}{\kappa}} = \sqrt{2}\cdot 2\pi\sqrt{\frac{I}{\kappa}} = \sqrt{2},T$$

Por lo tanto, **duplicar el momento de inercia aumenta el período en un factor $\sqrt{2} \approx 1{,}414$**.

**Verificación con la esfera** ($T_{\text{esfera}} = 1{,}935$ s):

$$T' = \sqrt{2}\times1{,}935 = 2{,}736 \text{ s}$$

Se puede verificar usando $I' = 2\times1{,}811\times10^{-3} = 3{,}622\times10^{-3}$ kg·m²:

$$T' = 2\pi\sqrt{\frac{3{,}622\times10^{-3}}{0{,}0191}} = 2\pi\sqrt{0{,}18964} = 2\pi\times0{,}4355 = 2{,}736 \text{ s} \checkmark$$

---

## 2. Diferencia entre disco y cilindro (misma fórmula $I = \frac{1}{2}MR^2$)

### a) Causa de la diferencia en los períodos

Aunque el disco y el cilindro macizo comparten la misma expresión teórica $I = \frac{1}{2}MR^2$, sus momentos de inercia difieren porque los valores de masa y radio son distintos:

- **Disco:** $M = 0{,}285$ kg, $R = 0{,}105$ m → $I_{\text{teo}} = 1{,}570\times10^{-3}$ kg·m²
- **Cilindro:** $M = 0{,}391$ kg, $R = 0{,}050$ m → $I_{\text{teo}} = 4{,}888\times10^{-4}$ kg·m²

Aunque el cilindro es más masivo, su radio es aproximadamente la mitad del disco. Como $I \propto R^2$, la reducción del radio tiene un efecto cuadrático que predomina: el cilindro resulta con un momento de inercia considerablemente menor. Como $T \propto \sqrt{I}$, el disco oscila más lento ($T = 1{,}779$ s) que el cilindro ($T = 0{,}976$ s).

### b) ¿Cuál tiene mayor momento de inercia experimental?

El **disco** presenta mayor momento de inercia experimental ($1{,}531\times10^{-3}$ kg·m² vs. $4{,}609\times10^{-4}$ kg·m²), lo que es **consistente con la predicción teórica** ($1{,}570\times10^{-3}$ vs. $4{,}888\times10^{-4}$ kg·m²). En ambos métodos el disco supera al cilindro por un factor de aproximadamente 3, confirmando que el radio mayor del disco compensa su menor masa.

---

## 3. ¿Cuál método resultó más preciso?

El **método teórico** resultó más preciso en general. Sus incertidumbres porcentuales son menores (del orden de 1–4 %) comparadas con las del método experimental (todas cercanas al 4,2 %, dominadas por la incertidumbre de $\kappa$). Asimismo, los errores porcentuales $E_%$ son bajos (menores al 8 %), lo que indica buena concordancia entre ambos métodos.

Sin embargo, el método experimental tiene la ventaja de no requerir suposiciones geométricas ideales (homogeneidad, simetría perfecta), por lo que las discrepancias observadas reflejan principalmente la incertidumbre en la determinación de $\kappa$ más que errores sistemáticos en las mediciones de período. En experimentos donde la geometría del cuerpo no es perfectamente regular, el método dinámico (experimental) puede resultar más confiable que el teórico.