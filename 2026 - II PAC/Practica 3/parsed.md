# Ondas Transversales en Cuerdas

**Universidad Nacional Autónoma de Honduras**  
**Departamento de Física | UNAH-CORTÉS**  
**Práctica #3 — FS200**

## Procedimiento experimental

### Parte A: Exploración cualitativa de ondas

1. Se utilizó el simulador PhET *Wave on a String*: <https://phet.colorado.edu/es/simulations/wave-on-a-string>.
2. Se configuró el simulador en modo **Oscilar**, **Sin Extremo**, **Amortiguamiento = Ninguno** y **Tensión = 80 %**.
3. Se activó la **Cámara Lenta** y se observó el movimiento de un punto verde durante varios ciclos completos.
4. Se varió la amplitud de 0.20 cm a 1.00 cm manteniendo fija la frecuencia en 1.00 Hz.
5. Se varió la frecuencia de 0.50 Hz a 3.00 Hz manteniendo fija la amplitud en 0.50 cm.
6. Finalmente, se configuró **Amortiguamiento = Medio** y se observó el comportamiento de la amplitud durante 15 s.

**Figura 1:** Ajustes utilizados en el simulador.

### Preguntas Parte A

**A1. ¿El punto verde se mueve horizontal o verticalmente?**  
El punto verde se mueve verticalmente, ya que solamente sube y baja alrededor de su posición de equilibrio.

**A2. Dibuje la trayectoria del punto verde.**

```text
↑
│
│
↓
```

La trayectoria es vertical; el punto no se traslada horizontalmente con la onda.

**A3. Al aumentar la amplitud, ¿cambian λ o v? ¿Por qué?**  
No cambian. La longitud de onda depende de la velocidad y la frecuencia, mientras que la velocidad depende de las propiedades del medio, principalmente la tensión y la densidad lineal de la cuerda. La amplitud solo modifica la energía transportada.

**A4. ¿Qué ocurre con la amplitud tras 15 s con amortiguamiento medio?**  
La amplitud disminuye poco a poco, porque el amortiguamiento disipa parte de la energía mecánica de la onda hasta reducir su movimiento.

## Parte B: Medición de propiedades de onda vs. frecuencia

**Configuración base:** Amplitud = 0.50 cm, Amortiguamiento = Ninguno, Tensión = 80 %, Sin Extremo. Se activaron regla, cronómetro y línea de referencia.

Para cada frecuencia se midió la longitud de onda λ y el período T. Luego se calculó:

$$
f_{calc}=\frac{1}{T}
$$

$$
v=\lambda f
$$

$$
\delta v=v\sqrt{\left(\frac{\delta\lambda}{\lambda}\right)^2+\left(\frac{\delta f}{f}\right)^2}
$$

| f (Hz) | λ (cm) | T (s) | fcalc (Hz) | v (cm/s) | δv (cm/s) |
| -----: | -----: | ----: | ---------: | -------: | --------: |
|   1.00 |   6.20 |  1.00 |       1.00 |     6.20 |      0.07 |
|   1.50 |   4.20 |  0.67 |       1.49 |     6.30 |      0.12 |
|   2.00 |   3.00 |  0.50 |       2.00 |     6.00 |      0.16 |
|   2.50 |   2.60 |  0.40 |       2.50 |     6.50 |      0.21 |
|   3.00 |   2.10 |  0.33 |       3.03 |     6.30 |      0.24 |

**Tabla 1:** Propiedades de onda para diferentes frecuencias con tensión alta.

## Parte C: Efecto de la tensión

**Configuración:** f = 2.00 Hz, Amplitud = 0.50 cm, Amortiguamiento = Ninguno, Sin Extremo.

| Tensión | λ (cm) | T (s) | v (cm/s) | % cambio respecto a alta |
|---|---:|---:|---:|---:|
| Alta (80 %) | 3.00 | 0.50 | 6.00 | — |
| Media (40 %) | 1.60 | 0.50 | 3.20 | 46.67 % |
| Baja (20 %) | 0.60 | 0.50 | 1.20 | 80.00 % |

**Tabla 2:** Efecto de la tensión sobre la velocidad de la onda.

El cambio porcentual se calculó mediante:

$$
\%Cambio=\frac{|v_{Alta}-v_{nueva}|}{v_{Alta}}\times100\%
$$

## Parte D: Efecto de la amplitud sobre la energía

**Configuración:** f = 2.00 Hz, Tensión = Alta, Amortiguamiento = Ninguno, Sin Extremo.

La energía relativa se calculó como:

$$
E_{rel}=A^2
$$

| A (cm) | λ (cm) | v (cm/s) | Erel = A² (cm²) |
|---:|---:|---:|---:|
| 0.20 | 3.10 | 6.20 | 0.04 |
| 0.40 | 3.10 | 6.20 | 0.16 |
| 0.60 | 3.10 | 6.20 | 0.36 |
| 0.80 | 3.10 | 6.20 | 0.64 |
| 1.00 | 3.10 | 6.20 | 1.00 |

**Tabla 3:** Efecto de la amplitud sobre λ, v y la energía relativa.

**Pregunta guía:** ¿Cambia la velocidad de la onda al variar la amplitud?  
No cambia. La velocidad depende del medio, no de la amplitud. Una onda con mayor amplitud no viaja más rápido, pero sí transporta más energía.

## Cálculos

### 1. Datos para graficar en Excel: λ vs. T

Use esta tabla para generar el gráfico de longitud de onda contra período en Excel.

| T (s) | λ (cm) |
| ----: | -----: |
|  1.00 |   6.20 |
|  0.67 |   4.20 |
|  0.50 |   3.00 |
|  0.40 |   2.60 |
|  0.33 |   2.10 |

**Gráfico requerido:** Longitud de onda λ en el eje vertical y período T en el eje horizontal.

### 2. Ecuación empírica del gráfico

La relación entre λ y T es aproximadamente lineal:

$$
\lambda=mT+b
$$

Con los datos experimentales:

$$
\sum T=2.90,\qquad \sum \lambda=18.10,\qquad \sum T^2=1.9678,\qquad \sum T\lambda=12.2470
$$

La pendiente se obtiene con:

$$
m=\frac{n\sum T\lambda-(\sum T)(\sum\lambda)}{n\sum T^2-(\sum T)^2}
$$

$$
m=\frac{5(12.2470)-(2.90)(18.10)}{5(1.9678)-(2.90)^2}=6.12\ \text{cm/s}
$$

El intercepto es:

$$
b=\frac{\sum\lambda-m\sum T}{n}=0.07\ \text{cm}
$$

Por tanto, la ecuación empírica es:

$$
\lambda=6.12T+0.07
$$

### 3. Significado de la pendiente

La pendiente representa la velocidad de propagación de la onda, porque:

$$
v=\frac{\lambda}{T}
$$

Sus unidades son cm/s.

## Análisis de resultados

### Parte A

1. **¿La amplitud afecta la longitud de onda o la velocidad?**  
   No. La amplitud solo afecta la energía de la onda. La velocidad depende de la tensión y la densidad lineal del medio, mientras que la longitud de onda depende de la velocidad y la frecuencia.

2. **¿Qué representa físicamente la trayectoria del punto verde?**  
   Representa el movimiento de una partícula de la cuerda. Es un movimiento de oscilación vertical, no de traslación.

3. **¿Por qué la amplitud disminuye con amortiguamiento? ¿A dónde va esa energía?**  
   Disminuye porque el amortiguamiento simula fuerzas de fricción. La energía mecánica se transforma principalmente en calor.

### Parte B

1. **Comparación entre frecuencia ajustada y frecuencia calculada:**

| f ajustada (Hz) | fcalc (Hz) | Error porcentual |
|---:|---:|---:|
| 1.00 | 1.00 | 0.00 % |
| 1.50 | 1.49 | 0.67 % |
| 2.00 | 2.00 | 0.00 % |
| 2.50 | 2.50 | 0.00 % |
| 3.00 | 3.03 | 1.00 % |

2. **Velocidad promedio con incertidumbre:**

$$
\bar{v}=\frac{6.20+6.30+6.00+6.50+6.30}{5}=6.26\ \text{cm/s}
$$

$$
\bar{v}\pm\sigma_v=6.26\pm0.18\ \text{cm/s}
$$

### Parte C

1. **¿La velocidad aumenta o disminuye al reducir la tensión?**  
   Disminuye. Esto es consistente con:

   $$
   v=\sqrt{\frac{T}{\mu}}
   $$

   Si la tensión disminuye y la densidad lineal permanece constante, la velocidad también disminuye.

2. **Si la razón entre la velocidad alta y baja es k, ¿qué implica sobre la tensión?**

   Como:

   $$
   v\propto\sqrt{T}
   $$

   entonces:

   $$
   \frac{v_{Alta}}{v_{Baja}}=\sqrt{\frac{T_{Alta}}{T_{Baja}}}
   $$

   Si:

   $$
   \frac{v_{Alta}}{v_{Baja}}=k
   $$

   entonces:

   $$
   \frac{T_{Alta}}{T_{Baja}}=k^2
   $$

3. **Aplicación real: afinación de una guitarra.**  
   Un guitarrista ajusta la tensión de las cuerdas para cambiar la frecuencia del sonido. Al aumentar la tensión, el sonido se vuelve más agudo; al disminuirla, se vuelve más grave.

### Parte D

1. **¿Cambia la velocidad al variar la amplitud?**  
   No. La velocidad se mantiene constante aunque cambie la amplitud. Esto confirma que la velocidad es independiente de la amplitud y depende de las propiedades del medio.

## Preguntas

1. **¿Cómo se comparan las condiciones “Sin Extremo” y “Extremo Fijo” con escenarios reales?**  
   La condición **Extremo Fijo** se puede comparar con una cuerda de guitarra o una cuerda amarrada a un poste, donde la onda se refleja. La condición **Sin Extremo** se parece a una onda que viaja sin reflejarse, como algunas ondas sonoras en espacios abiertos.

2. **¿Qué factores no explorados podrían afectar la velocidad de la onda en una cuerda real?**  
   La deformación del material, la rigidez de la cuerda, la temperatura ambiente, la humedad y errores de medición pueden alterar la velocidad de propagación.

3. **Explique cómo el amortiguamiento representa la disipación de energía en sistemas físicos reales.**  
   El amortiguamiento representa la pérdida de energía mecánica por fricción o resistencia. En el sonido, parte de la energía se disipa en el aire; en puentes o estructuras, las vibraciones se reducen porque la energía se transforma en calor.

## Conclusiones

- Las propiedades de una onda transversal varían según la amplitud, frecuencia, tensión y amortiguamiento, factores que influyen en su energía, longitud de onda y velocidad.
- Mediante el simulador se midieron la amplitud, longitud de onda, período, frecuencia y velocidad, confirmando la relación $v=\lambda f$.
- Se verificó que la velocidad de propagación depende principalmente de la tensión y la densidad lineal de la cuerda, no de la frecuencia ni de la amplitud.
