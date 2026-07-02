Práctica #3
|     | Universidad |     | Nacional | Autónoma | de  | Honduras |     |     |
| --- | ----------- | --- | -------- | -------- | --- | -------- | --- | --- |
FS200
|     | Departamento |       | de  | Física | UNAH-CORTÉS |         |     |     |     |
| --- | ------------ | ----- | --- | -------------------- | ------- | --- | --- | --- |
|     |              | ONDAS |     | TRANSVERSALES        |         |     |     |     |
|     |              |       |     | EN                   | CUERDAS |     |     |     |
Objetivos
1. Medir las propiedades de ondas transversales (amplitud, longitud de onda, período, frecuencia,
| velocidad) |     | con | el simulador | PhET | Wave | on a String. |     |     |
| ---------- | --- | --- | ------------ | ---- | ---- | ------------ | --- | --- |
2. Verificar experimentalmente la relación v = λf mediante regresión lineal en Excel.
3. Cuantificar el efecto de la tensión y el amortiguamiento sobre la velocidad y energía de la onda.
4. Analizar dos variables adicionales (densidad lineal y número de armónicos) para explorar la
(cid:112)
| relación |     | v = | T/µ. |     |     |     |     |     |
| -------- | --- | --- | ---- | --- | --- | --- | --- | --- |
5. Calcular y propagar incertidumbres en todas las mediciones, reportando resultados con error.
| Marco       |           | Teórico       |           |         |          |            |     |     |
| ----------- | --------- | ------------- | --------- | ------- | -------- | ---------- | --- | --- |
| Propiedades |           | fundamentales |           |         |          |            |     |     |
| Una         | onda      | transversal   | periódica | se      | describe | mediante:  |     |     |
|             | Propiedad |               |           | Símbolo | / Uni-   | Definición |     |     |
dad
|     | Amplitud |     |     | A [cm] |     | Desplazamiento | máximo | desde el equili- |
| --- | -------- | --- | --- | ------ | --- | -------------- | ------ | ---------------- |
brio.
Longitud de onda λ [m] Distancia entre dos crestas consecutivas
|     | Período |     |     | T [s] |     | Tiempo | de una oscilación | completa; |
| --- | ------- | --- | --- | ----- | --- | ------ | ----------------- | --------- |
T = 1/f
|     | Frecuencia |     |         | f [Hz]   |     | Oscilaciones | por segundo; | f = 1/T |
| --- | ---------- | --- | ------- | -------- | --- | ------------ | ------------ | ------- |
|     | Velocidad  |     | de fase | v [ms−1] |     | v = λf       |              |         |
Densidad lineal µ [kgm−1] Masa por unidad de longitud de la cuer-
da
1

Práctica #3
|     | Universidad |     | Nacional | Autónoma | de Honduras |     |     |     |     |     |
| --- | ----------- | --- | -------- | -------- | ----------- | --- | --- | --- | --- | --- |
FS200
|     | Departamento |     | de Física | | UNAH-CORTÉS |         |     |     |     |     |     |
| --- | ------------ | --- | --------- | ------------- | ------- | --- | --- | --- | --- | --- |
|     |              |     |           | Longitud      | de onda | (λ) |     |     |     |     |
y
Cresta
|     |     |     |     | Amplitud | (A) |     |     |     |     |     |
| --- | --- | --- | --- | -------- | --- | --- | --- | --- | --- | --- |
x
0
Valle
|            |     |       | Figura | 1: Propiedades |     | características |     | de una | onda |     |
| ---------- | --- | ----- | ------ | -------------- | --- | --------------- | --- | ------ | ---- | --- |
| Ecuaciones |     | clave |        |                |     |                 |     |        |      |     |
La velocidad de una onda transversal en una cuerda bajo tensión T y densidad lineal µ es:
(cid:115)
T
|     |     |     |     |     |     | v = |     |     |     | (1) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
µ
Para ondas estacionarias con condición de extremo fijo, las frecuencias de resonancia (armónicos)
son:
(cid:115)
|     |             |             |     |          | n T  |     |      |          |     |     |
| --- | ----------- | ----------- | --- | -------- | ---- | --- | ---- | -------- | --- | --- |
|     |             |             |     | f =      |      | , n | = 1, | 2, 3,... |     | (2) |
|     |             |             |     | n        | 2L µ |     |      |          |     |     |
|     | La ecuación | diferencial | de  | onda es: |      |     |      |          |     |     |
|     |             |             |     |          | ∂2y  | 1   | ∂2y  |          |     |     |
|     |             |             |     |          |      | =   |      |          |     | (3) |
|     |             |             |     |          | ∂x2  | v2  | ∂t2  |          |     |     |
Importante
Lavelocidaddelaondanodependedelafrecuencianidelaamplitud;dependeexclusivamente
delaspropiedadesdelmedio(T yµ).Estosignificaquealvariarf,cambiaλperov permanece
constante.
La energía mecánica transportada por una onda en una cuerda es la suma de energía cinética y
| potencial. | La  | energía | promedio | por | unidad | de  | longitud | es: |     |     |
| ---------- | --- | ------- | -------- | --- | ------ | --- | -------- | --- | --- | --- |
1
|     |     |     |     |     | E   | = µω2A2 |     |     |     | (4) |
| --- | --- | --- | --- | --- | --- | ------- | --- | --- | --- | --- |
2
donde:
|     | µ = densidad   |     | lineal  |           |     |     | A   | = amplitud |            |     |
| --- | -------------- | --- | ------- | --------- | --- | --- | --- | ---------- | ---------- | --- |
|     | ω = frecuencia |     | angular | (ω = 2πf) |     |     | v = | velocidad  | de la onda |     |
2

Práctica #3
|     | Universidad | Nacional | Autónoma | de Honduras |     |
| --- | ----------- | -------- | -------- | ----------- | --- |
FS200
|               | Departamento   | de  | Física | UNAH-CORTÉS |          |     |
| ------------- | -------------- | --- | -------------------- | -------- | --- |
| Procedimiento |                |     | Experimental         |          |     |
| Parte         | A: Exploración |     | Cualitativa          | de Ondas |     |
1. Simulador: PhET Wave on a String — https://phet.colorado.edu/es/simulations/
wave-on-a-string.
2. Abra el simulador. Configure: Oscilar, Sin Extremo, Amortiguamiento = Ninguno, Tensión
| =   | 80%. |     |     |     |     |
| --- | ---- | --- | --- | --- | --- |
3. Active la vista de Cámara Lenta. Seleccione un punto verde y observelo durante varios
| ciclos | completos. |     |     |     |     |
| ------ | ---------- | --- | --- | --- | --- |
4. Varíe la Amplitud de 0.20 a 1.00cm manteniendo f = 1.00Hz fija. Registre observaciones
| cuantitativas |     | (¿cambia | λ? ¿cambia | v?). |     |
| ------------- | --- | -------- | ---------- | ---- | --- |
5. Varíe la Frecuencia de 0.50 a 3.00Hz manteniendo A = 0.50cm fija. Registre cómo cambia
λ.
6. Configure Amortiguamiento = Medio. Deje correr 15s y describa el comportamiento de la
| amplitud |     | en el tiempo. |        |            |              |
| -------- | --- | ------------- | ------ | ---------- | ------------ |
|          |     |               | Figura | 2: Ajustes | en simualdor |
3

Práctica #3
| Universidad | Nacional | Autónoma | de Honduras |     |
| ----------- | -------- | -------- | ----------- | --- |
FS200
| Departamento  | de Física      | | UNAH-CORTÉS |                  |     |
| ------------- | -------------- | ------------- | ---------------- | --- |
| Preguntas     | Parte A        |               |                  |     |
| A1. ¿El punto | verde se mueve | horizontal    | o verticalmente? |     |
A2. Dibuje la trayectoria del punto verde (esquema en el espacio a continuación):
| A3. Al aumentar | la amplitud, | ¿cambian | λ o v? ¿Por | qué? |
| --------------- | ------------ | -------- | ----------- | ---- |
A4. Describa cualitativamente qué ocurre con la amplitud tras 15s con amortiguamiento
medio:
4

|     |     |             |     |          |     |          |     |          |     |     |     | Práctica | #3  |
| --- | --- | ----------- | --- | -------- | --- | -------- | --- | -------- | --- | --- | --- | -------- | --- |
|     |     | Universidad |     | Nacional |     | Autónoma | de  | Honduras |     |     |     |          |     |
FS200
|       |     | Departamento |     | de  | Física         | | UNAH-CORTÉS |     |     |      |                |     |     |     |
| ----- | --- | ------------ | --- | --- | -------------- | ------------- | --- | --- | ---- | -------------- | --- | --- | --- |
| Parte | B:  | Medición     |     |     | de propiedades |               |     | de  | onda | vs. frecuencia |     |     |     |
Configuración base: Amplitud = 0.50cm, Amortiguamiento = Ninguno, Tensión = 80%,
| Sin | Extremo. | Active |            | Regla,    | Cronómetro |     | y Línea |     | de Referencia. |     |     |     |     |
| --- | -------- | ------ | ---------- | --------- | ---------- | --- | ------- | --- | -------------- | --- | --- | --- | --- |
|     | Para     | cada   | frecuencia | indicada: |            |     |         |     |                |     |     |     |     |
Longitud de onda λ: Pause el simulador; alinee la línea de referencia con una cresta; mida
|     | la distancia |     | hasta | la  | siguiente | cresta | con | la  | regla | (δλ = 0.05cm). |     |     |     |
| --- | ------------ | --- | ----- | --- | --------- | ------ | --- | --- | ----- | -------------- | --- | --- | --- |
Período T: En cámara lenta, mida el tiempo de tres oscilaciones completas y divida
|     | entre   | 3 para | reducir |      | el error     | (δT | = 0.01s). |       |          |            |     |     |     |
| --- | ------- | ------ | ------- | ---- | ------------ | --- | --------- | ----- | -------- | ---------- | --- | --- | --- |
|     | Calcule | f      | =       | 1/T, | la velocidad |     | v =       | λf, y | el error | propagado: |     |     |     |
calc
(cid:115)
|     |     |     |        |     |        |     |       | (cid:18) | δλ (cid:19)2 | (cid:18) δf (cid:19)2 |            |     |     |
| --- | --- | --- | ------ | --- | ------ | --- | ----- | -------- | ------------ | --------------------- | ---------- | --- | --- |
|     |     |     |        |     |        |     | δv =  | v        |              | +                     |            |     | (5) |
|     |     |     |        |     |        |     |       |          | λ            | f                     |            |     |     |
|     |     |     | f (Hz) |     | λ (cm) |     | T (s) | f        | (Hz)         | v (cms−1)             | δv (cms−1) |     |     |
calc
1.00
1.50
2.00
2.50
3.00
Tabla 1: Propiedades de onda para diferentes frecuencias (Tensión Alta).
| Parte | C:  | Efecto |     | de  | la tensión |     |     |     |     |     |     |     |     |
| ----- | --- | ------ | --- | --- | ---------- | --- | --- | --- | --- | --- | --- | --- | --- |
Configure: f = 2.00Hz, Amplitud = 0.50cm, Amortiguamiento = Ninguno, Sin Extremo.
|     | Mida | λ, T    | y calcule | v   | para | los tres | niveles | de        | tensión | disponibles: |          |        |     |
| --- | ---- | ------- | --------- | --- | ---- | -------- | ------- | --------- | ------- | ------------ | -------- | ------ | --- |
|     |      | Tensión |           |     | λ    | (cm)     | T (s)   | v (cms−1) |         | % Cambio     | respecto | a Alta |     |
|     |      | Alta    | (80%)     |     |      |          |         |           |         |              | ——–      |        |     |
|     |      | Media   | (40%)     |     |      |          |         |           |         |              |          |        |     |
|     |      | Baja    | (20%)     |     |      |          |         |           |         |              |          |        |     |
5

Práctica #3
|     | Universidad |     | Nacional | Autónoma |     | de Honduras |     |     |     |
| --- | ----------- | --- | -------- | -------- | --- | ----------- | --- | --- | --- |
FS200
|     | Departamento |     | de Física |     | | UNAH-CORTÉS |     |     |     |     |
| --- | ------------ | --- | --------- | --- | ------------- | --- | --- | --- | --- |
Tabla 2: Efecto de la tensión sobre la velocidad de la onda (f = 2.00Hz).
| El cambio | porcentual |     | se calcula | como:   |     |        |     |             |     |
| --------- | ---------- | --- | ---------- | ------- | --- | ------ | --- | ----------- | --- |
|           |            |     |            |         |     | |v     | −v  | |           |     |
|           |            |     |            | %Cambio |     | = Alta |     | nueva ×100% |     |
v
Alta
| Parte | D: Efecto |     | de la | amplitud |     | sobre | la  | energía |     |
| ----- | --------- | --- | ----- | -------- | --- | ----- | --- | ------- | --- |
Configure: f = 2.00Hz, Tensión = Alta, Amortiguamiento = Ninguno, Sin Extremo.
Varíe la amplitud según la tabla. Para cada caso, mida λ y v, y calcule la energía relativa
A2.
E =
rel
|     |     |     | A   | (cm) | λ (cm) | v (cms−1) |     | E = | A2 (cm2) |
| --- | --- | --- | --- | ---- | ------ | --------- | --- | --- | -------- |
rel
0.20
0.40
0.60
0.80
1.00
|     |     |     | Tabla 3: | Efecto | de la | amplitud | sobre | λ, v y energía | relativa. |
| --- | --- | --- | -------- | ------ | ----- | -------- | ----- | -------------- | --------- |
Importante
Pregunta guía: ¿Cambia la velocidad de la onda al variar la amplitud? ¿Qué implica esto
| sobre | la relación | entre | energía |     | y amplitud? |     |     |     |     |
| ----- | ----------- | ----- | ------- | --- | ----------- | --- | --- | --- | --- |
6

Práctica #3
| Universidad | Nacional | Autónoma de Honduras |
| ----------- | -------- | -------------------- |
FS200
| Departamento | de Física | | UNAH-CORTÉS |
| ------------ | --------- | ------------- |
Cálculos
1. Grafique en excel λ vs. T (Parte B). Presente el gráfico en el espacio proporcionado.
2. Calcule la constantes de la ecuación que representa este gráfico. Presente la ecuación empírica.
7

Práctica #3
Universidad Nacional Autónoma de Honduras
FS200
Departamento de Física | UNAH-CORTÉS
3. ¿Qué representa la pendiente de este gráfico y en qué unidades?
ANÁLISIS DE RESULTADOS
Parte A
1. ¿La amplitud afecta la longitud de onda o la velocidad? Justifique.
2. ¿Qué representa físicamente la trayectoria del punto verde? ¿Es movimiento de traslación o
de oscilación?
3. ¿Por qué la amplitud disminuye con amortiguamiento? ¿A dónde va esa energía?
8

Práctica #3
Universidad Nacional Autónoma de Honduras
FS200
Departamento de Física | UNAH-CORTÉS
Parte B
1. Compare f ajustado con f = 1/T. Calcule el error porcentual para cada fila.
calc
2. Reporte la velocidad promedio con su incertidumbre: v¯±σ = cms−1.
v
Parte C
1. ¿La velocidad aumenta o disminuye al reducir la tensión? ¿Es consistente con la ecuación (1)?
√
2. Si v /v = k, ¿qué implica sobre la razón T /T ? (Recuerde que v ∝ T.)
Alta Baja Alta Baja
3. Mencione una aplicación real: ¿cómo usa un guitarrista esta relación para afinar su instru-
mento?
9

Práctica #3
| Universidad | Nacional | Autónoma | de Honduras |     |
| ----------- | -------- | -------- | ----------- | --- |
FS200
| Departamento | de  | Física | UNAH-CORTÉS |     |     |
| ------------ | --- | -------------------- | --- | --- |
Parte D
1. ¿Cambia v al variar A? ¿Qué dice esto sobre la independencia entre velocidad y amplitud?
Preguntas
1. ¿Cómo se comparan las condiciones “Sin Extremo” y “Extremo Fijo” con escenarios del mundo
| real? Dé dos | ejemplos | concretos. |     |     |
| ------------ | -------- | ---------- | --- | --- |
2. ¿Qué factores no explorados en esta práctica podrían afectar la velocidad de la onda en una
cuerda real?
3. Explique cómo el amortiguamiento representa la disipación de energía en sistemas físicos
| reales (sonido | en el aire, | vibraciones | en puentes, | etc.). |
| -------------- | ----------- | ----------- | ----------- | ------ |
10

Práctica #3
| Universidad | Nacional | Autónoma de Honduras |
| ----------- | -------- | -------------------- |
FS200
| Departamento | de Física | | UNAH-CORTÉS |
| ------------ | --------- | ------------- |
CONCLUSIONES
11
