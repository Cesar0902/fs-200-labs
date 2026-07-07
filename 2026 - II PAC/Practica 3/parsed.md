# Ondas Transversales en Cuerdas

**Universidad Nacional Autónoma de Honduras**  
**Departamento de Física | UNAH-CORTÉS**  
**Práctica #3 — FS200**

## Objetivos

1. Medir las propiedades de ondas transversales —amplitud, longitud de onda, período, frecuencia y velocidad— con el simulador PhET *Wave on a String*.
2. Verificar experimentalmente la relación \(v = \lambda f\) mediante regresión lineal en Excel.
3. Cuantificar el efecto de la tensión y el amortiguamiento sobre la velocidad y energía de la onda.
4. Analizar dos variables adicionales —densidad lineal y número de armónicos— para explorar la relación \(v = \sqrt{T/\mu}\).
5. Calcular y propagar incertidumbres en todas las mediciones, reportando resultados con error.

## Marco teórico

### Propiedades fundamentales

Una onda transversal periódica se describe mediante:

| Propiedad | Símbolo / Unidad | Definición |
|---|---|---|
| Amplitud | \(A\) [cm] | Desplazamiento máximo desde el equilibrio. |
| Longitud de onda | \(\lambda\) [m] | Distancia entre dos crestas consecutivas. |
| Período | \(T\) [s] | Tiempo de una oscilación completa; \(T = 1/f\). |
| Frecuencia | \(f\) [Hz] | Oscilaciones por segundo; \(f = 1/T\). |
| Velocidad de fase | \(v\) [m s\(^{-1}\)] | \(v = \lambda f\). |
| Densidad lineal | \(\mu\) [kg m\(^{-1}\)] | Masa por unidad de longitud de la cuerda. |

**Figura 1:** Propiedades características de una onda: cresta, valle, amplitud y longitud de onda.

### Ecuaciones clave

La velocidad de una onda transversal en una cuerda bajo tensión \(T\) y densidad lineal \(\mu\) es:

$$
v = \sqrt{\frac{T}{\mu}}
$$

Para ondas estacionarias con condición de extremo fijo, las frecuencias de resonancia —armónicos— son:

$$
f_n = \frac{n}{2L}\sqrt{\frac{T}{\mu}}, \qquad n = 1, 2, 3, \ldots
$$

La ecuación diferencial de onda es:

$$
\frac{\partial^2 y}{\partial x^2} = \frac{1}{v^2}\frac{\partial^2 y}{\partial t^2}
$$

> **Importante:** La velocidad de la onda no depende de la frecuencia ni de la amplitud; depende exclusivamente de las propiedades del medio \((T\ y\ \mu)\). Esto significa que al variar \(f\), cambia \(\lambda\), pero \(v\) permanece constante.

La energía mecánica transportada por una onda en una cuerda es la suma de energía cinética y potencial. La energía promedio por unidad de longitud es:

$$
E = \frac{1}{2}\mu\omega^2A^2
$$

donde:

- \(\mu\): densidad lineal.
- \(\omega\): frecuencia angular \((\omega = 2\pi f)\).
- \(A\): amplitud.
- \(v\): velocidad de la onda.

## Procedimiento experimental

### Parte A: Exploración cualitativa de ondas

1. Simulador: PhET *Wave on a String* — <https://phet.colorado.edu/es/simulations/wave-on-a-string>.
2. Abra el simulador. Configure: **Oscilar**, **Sin Extremo**, **Amortiguamiento = Ninguno**, **Tensión = 80 %**.
3. Active la vista de **Cámara Lenta**. Seleccione un punto verde y obsérvelo durante varios ciclos completos.
4. Varíe la **Amplitud** de 0.20 a 1.00 cm manteniendo \(f = 1.00\ \text{Hz}\) fija. Registre observaciones cuantitativas: ¿cambia \(\lambda\)? ¿cambia \(v\)?
5. Varíe la **Frecuencia** de 0.50 a 3.00 Hz manteniendo \(A = 0.50\ \text{cm}\) fija. Registre cómo cambia \(\lambda\).
6. Configure **Amortiguamiento = Medio**. Deje correr 15 s y describa el comportamiento de la amplitud en el tiempo.

**Figura 2:** Ajustes en simulador.

### Preguntas Parte A

**A1.** ¿El punto verde se mueve horizontal o verticalmente?

El punto verde se mueve **verticalmente**. No avanza junto con la onda; solamente oscila alrededor de su posición de equilibrio.

**A2.** Dibuje la trayectoria del punto verde —esquema en el espacio a continuación—.

La trayectoria del punto verde es una línea vertical, de arriba hacia abajo y de abajo hacia arriba:

```text
↑
│
│
↓
```

**A3.** Al aumentar la amplitud, ¿cambian \(\lambda\) o \(v\)? ¿Por qué?

Al aumentar la amplitud no deberían cambiar ni la longitud de onda \(\lambda\) ni la velocidad \(v\), siempre que la frecuencia, la tensión y la densidad lineal de la cuerda se mantengan constantes. La amplitud cambia la energía transportada por la onda, pero la velocidad depende de las propiedades del medio, principalmente de \(T\) y \(\mu\).

**A4.** Describa cualitativamente qué ocurre con la amplitud tras 15 s con amortiguamiento medio.

Con amortiguamiento medio, la amplitud disminuye progresivamente. Las crestas y los valles se reducen con el tiempo hasta que la onda casi deja de oscilar, porque parte de la energía mecánica se disipa por efectos de fricción y resistencia del medio.

### Parte B: Medición de propiedades de onda vs. frecuencia

**Configuración base:** Amplitud = 0.50 cm, Amortiguamiento = Ninguno, Tensión = 80 %, Sin Extremo. Active Regla, Cronómetro y Línea de Referencia.

Para cada frecuencia indicada:

- **Longitud de onda \(\lambda\):** pause el simulador; alinee la línea de referencia con una cresta; mida la distancia hasta la siguiente cresta con la regla \((\delta\lambda = 0.05\ \text{cm})\).
- **Período \(T\):** en cámara lenta, mida el tiempo de tres oscilaciones completas y divida entre 3 para reducir el error \((\delta T = 0.01\ \text{s})\).
- Calcule \(f_{calc} = 1/T\), la velocidad \(v = \lambda f\), y el error propagado:

$$
\delta v = v\sqrt{\left(\frac{\delta\lambda}{\lambda}\right)^2 + \left(\frac{\delta f}{f}\right)^2}
$$

| f (Hz) | λ (cm) | T (s) | fcalc (Hz) | v (cm s⁻¹) | δv (cm s⁻¹) |
|---:|---:|---:|---:|---:|---:|
| 1.00 | 6.15 | 1.02 | 0.98039216 | 6.02941176 | 0.077706516 |
| 1.50 | 4.10 | 0.64 | 1.56250000 | 6.40625000 | 0.101032270 |
| 2.00 | 3.10 | 0.51 | 1.96078431 | 6.07843137 | 0.115353459 |
| 2.50 | 2.50 | 0.40 | 2.50000000 | 6.25000000 | 0.139754249 |
| 3.00 | 2.15 | 0.33 | 3.03030303 | 6.51515152 | 0.164928958 |

**Tabla 1:** Propiedades de onda para diferentes frecuencias —Tensión Alta—.

### Parte C: Efecto de la tensión

Configure: \(f = 2.00\ \text{Hz}\), Amplitud = 0.50 cm, Amortiguamiento = Ninguno, Sin Extremo.

Mida \(\lambda\), \(T\) y calcule \(v\) para los niveles de tensión registrados:

| Tensión      | λ (cm) | T (s) | v (cm s⁻¹) | % Cambio respecto a Alta |
| ------------ | -----: | ----: | ---------: | -----------------------: |
| Alta (80 %)  |   3.10 |  0.50 |       6.20 |                        — |
| Media (40 %) |   1.43 |  0.50 |       2.87 |             53.7634409 % |
| Baja (20 %)  |   0.60 |  0.50 |       1.20 |             80.6451613 % |

**Tabla 2:** Efecto de la tensión sobre la velocidad de la onda, con frecuencia de 2.00 Hz.

El cambio porcentual se calcula como:

$$
\%\text{Cambio} = \frac{|v_{Alta} - v_{nueva}|}{v_{Alta}} \times 100\%
$$

Para tensión media:

$$
\%\text{Cambio}_{Media} = \frac{|6.20 - 2.87|}{6.20} \times 100 = 53.7634409\%
$$

Para tensión baja:

$$
\%\text{Cambio}_{Baja} = \frac{|6.20 - 1.20|}{6.20} \times 100 = 80.6451613\%
$$


### Parte D: Efecto de la amplitud sobre la energía

Configure: \(f = 2.00\ \text{Hz}\), Tensión = Alta, Amortiguamiento = Ninguno, Sin Extremo.

Varíe la amplitud según la tabla. Para cada caso, mida \(\lambda\) y \(v\), y calcule la energía relativa:

$$
E_{rel} = A^2
$$

| A (cm) | λ (cm) | v (cm s⁻¹) | Erel = A² (cm²) |
|---:|---:|---:|---:|
| 0.20 | 3.10 | 6.20 | 0.04 |
| 0.40 | 3.10 | 6.20 | 0.16 |
| 0.60 | 3.10 | 6.20 | 0.36 |
| 0.80 | 3.10 | 6.20 | 0.64 |
| 1.00 | 3.10 | 6.20 | 1.00 |

**Tabla 3:** Efecto de la amplitud sobre la longitud de onda, la velocidad y la energía relativa.

> **Importante:** Pregunta guía: ¿Cambia la velocidad de la onda al variar la amplitud? ¿Qué implica esto sobre la relación entre energía y amplitud?

## Cálculos

1. Grafique en Excel longitud de onda vs. período (Parte B). Presente el gráfico en el espacio proporcionado.

   Con los datos de la Parte B, se obtuvo una relación aproximadamente lineal entre la longitud de onda y el período.

2. Calcule las constantes de la ecuación que representa este gráfico. Presente la ecuación empírica.

   La ecuación empírica obtenida fue:

   $$
   \lambda = 5.8838T + 0.1874
   $$

   con:

   $$
   R^2 = 0.9968
   $$

3. La pendiente representa la velocidad de propagación de la onda. Como el eje vertical está en centímetros y el eje horizontal en segundos, sus unidades son:

   $$
   \frac{\text{cm}}{\text{s}}
   $$

   Por tanto, la velocidad estimada mediante la pendiente es:

   $$
   v \approx 5.8838\ \text{cm/s}
   $$

## Análisis de resultados

### Parte A

1. ¿La amplitud afecta la longitud de onda o la velocidad? Justifique.

   No. La amplitud modifica la altura de las crestas y valles, y por tanto la energía de la onda, pero no cambia directamente la longitud de onda ni la velocidad si la tensión y la densidad lineal permanecen constantes. La velocidad de la onda en una cuerda está determinada por:

   $$
   v = \sqrt{\frac{T}{\mu}}
   $$

2. ¿Qué representa físicamente la trayectoria del punto verde? ¿Es movimiento de traslación o de oscilación?

   La trayectoria del punto verde representa el movimiento local de una partícula de la cuerda. Es un movimiento de **oscilación vertical**, no de traslación horizontal. La onda se propaga a lo largo de la cuerda, pero cada punto de la cuerda solo sube y baja alrededor de su posición de equilibrio.

3. ¿Por qué la amplitud disminuye con amortiguamiento? ¿A dónde va esa energía?

   La amplitud disminuye porque el amortiguamiento disipa energía mecánica. Esa energía se transforma principalmente en calor por fricción interna de la cuerda, interacción con el aire y pérdidas en los soportes o extremos del sistema.

### Parte B

1. Compare la frecuencia ajustada con la frecuencia calculada. Calcule el error porcentual para cada fila.

   El error porcentual se calculó con:

   $$
   \%\text{error} = \frac{|f_{calc} - f|}{f} \times 100
   $$

   | f (Hz) | λ (cm) | T (s) | fcalc (Hz) | v (cm s⁻¹) | δV | f_error % |
   |---:|---:|---:|---:|---:|---:|---:|
   | 1.00 | 6.15 | 1.02 | 0.9803922 | 6.0294118 | 0.07770652 | 1.96078431 |
   | 1.50 | 4.10 | 0.64 | 1.5625000 | 6.4062500 | 0.10103227 | 4.16666667 |
   | 2.00 | 3.10 | 0.51 | 1.9607843 | 6.0784314 | 0.11535346 | 1.96078431 |
   | 2.50 | 2.50 | 0.40 | 2.5000000 | 6.2500000 | 0.13975425 | 0.00000000 |
   | 3.00 | 2.15 | 0.33 | 3.0303030 | 6.5151515 | 0.16492896 | 1.01010101 |

2. Reporte la velocidad promedio con su incertidumbre:

$$
\bar{v} \pm \sigma_v = 6.25584893 \pm 0.18581889\ \text{cm s}^{-1}
$$

### Parte C

1. ¿La velocidad aumenta o disminuye al reducir la tensión? ¿Es consistente con la ecuación (1)?

   Al reducir la tensión, la velocidad disminuye. Esto es consistente con la ecuación:

   $$
   v = \sqrt{\frac{T}{\mu}}
   $$

   Si la densidad lineal se mantiene constante, una menor tensión produce una menor velocidad de propagación.

2. Si la razón entre la velocidad alta y la velocidad baja es k, ¿qué implica sobre la razón entre la tensión alta y la tensión baja? Recuerde que la velocidad es proporcional a la raíz cuadrada de la tensión.

   Como la velocidad es proporcional a la raíz cuadrada de la tensión, entonces:

   $$
   \frac{v_{Alta}}{v_{Baja}} = \sqrt{\frac{T_{Alta}}{T_{Baja}}}
   $$

   Si la razón entre la velocidad alta y la velocidad baja es k, entonces:

   $$
   \frac{T_{Alta}}{T_{Baja}} = k^2
   $$

   Con los datos medidos:

   $$
   \frac{v_{Baja}}{v_{Alta}} = \frac{1.2}{6.2}
   $$

   $$
   \left(\frac{v_{Baja}}{v_{Alta}}\right)^2 = \left(\frac{1.2}{6.2}\right)^2 = 0.03746098
   $$

   Por tanto:

   $$
   \frac{T_{Baja}}{T_{Alta}} = 0.03746098
   $$

3. Mencione una aplicación real: ¿cómo usa un guitarrista esta relación para afinar su instrumento?

   Un guitarrista afina el instrumento ajustando la tensión de las cuerdas. Al tensar una cuerda, aumenta la velocidad de propagación de las ondas en ella y también aumenta la frecuencia de vibración, produciendo un sonido más agudo. Al aflojarla, disminuye la tensión, baja la frecuencia y el sonido se vuelve más grave.

### Parte D

1. ¿Cambia la velocidad al variar la amplitud? ¿Qué dice esto sobre la independencia entre velocidad y amplitud?

   No. Al variar la amplitud, la velocidad se mantiene aproximadamente constante. En la tabla se conserva una velocidad de 6.20 cm/s, porque la velocidad depende principalmente de la tensión y de la densidad lineal de la cuerda, no de la amplitud. Lo que sí cambia es la energía relativa, ya que aumenta con el cuadrado de la amplitud.

## Preguntas

1. ¿Cómo se comparan las condiciones “Sin Extremo” y “Extremo Fijo” con escenarios del mundo real? Dé dos ejemplos concretos.

   La condición **Sin Extremo** representa una onda viajera que prácticamente no se refleja. Puede compararse con una cuerda muy larga acoplada a un amortiguador o con una línea de transmisión bien adaptada.

   La condición **Extremo Fijo** representa una onda que se refleja en un punto fijo, generando inversión de fase y posibles ondas estacionarias. Ejemplos reales son una cuerda de guitarra fija en el puente y la cejuela, o una cuerda de laboratorio atada a un soporte rígido.

2. ¿Qué factores no explorados en esta práctica podrían afectar la velocidad de la onda en una cuerda real?

   Algunos factores no explorados son:

   - Cambios en la densidad lineal por humedad, temperatura o composición de la cuerda.
   - Rigidez de la cuerda, especialmente en cuerdas gruesas.
   - Amplitudes grandes que puedan introducir efectos no lineales.
   - Errores de medición en la regla, cronómetro o lectura de crestas.
   - Rozamiento con el aire o con los soportes.

3. Explique cómo el amortiguamiento representa la disipación de energía en sistemas físicos reales —sonido en el aire, vibraciones en puentes, etc.—.

   El amortiguamiento representa la pérdida gradual de energía mecánica. En una onda amortiguada, la amplitud disminuye con el tiempo aproximadamente como:

   $$
   A(t) = A_0 e^{-\gamma t}
   $$

   Como la energía es proporcional al cuadrado de la amplitud, al disminuir la amplitud también disminuye la energía transportada:

   $$
   E \propto A^2
   $$

   En sistemas reales, esa energía se transforma en calor, sonido o vibraciones internas. Por ejemplo, el sonido se desvanece en el aire y las vibraciones de un puente disminuyen por fricción interna, resistencia del aire y disipación estructural.

## Conclusiones

- Se comprobó experimentalmente la relación fundamental de las ondas transversales, verificando que la velocidad de propagación se mantiene aproximadamente constante al variar la frecuencia. Esto confirma la proporcionalidad inversa entre la longitud de onda y la frecuencia para una cuerda bajo tensión constante.
- Los resultados de la gráfica longitud de onda vs. período mostraron una relación lineal clara, con una pendiente de 5.8838 cm/s y un ajuste R² = 0.9968. Esto valida que la pendiente representa la velocidad de propagación de la onda.
- Se verificó que al disminuir la tensión de la cuerda, la velocidad de propagación también disminuye, de acuerdo con la relación entre velocidad, tensión y densidad lineal. Además, el amortiguamiento reduce la amplitud porque disipa energía mecánica del sistema.
- Al variar la amplitud, la velocidad de la onda se mantuvo aproximadamente constante, mientras que la energía relativa aumentó con el cuadrado de la amplitud. Esto confirma que una onda de mayor amplitud transporta más energía, aunque no necesariamente se propaga más rápido.
