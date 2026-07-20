<!-- page 1 -->

Universidad Nacional Autónoma de Honduras
Departamento de Física | UNAH-VS
Práctica #6
FS200
LEYES DE KIRCHHOFF
OBJETIVOS
1. Identificar y realizar conexiones de resistencias en serie y en paralelo sobre una placa de
prueba, aplicando los conceptos de la Ley de Ohm para calcular voltajes y corrientes en cada
configuración.
2. Construir y analizar un circuito de corriente directa con al menos dos mallas, verificando
experimentalmente la Ley de Kirchhoff de Corrientes y la Ley de Kirchhoff de Voltajes.
3. Familiarizarse con el uso de instrumentos de medición como el multímetro y el amperímetro,
realizando mediciones directas de voltaje y corriente en diferentes puntos del circuito para
comparar con los valores teóricos.
APARATOS Y MATERIALES
• Fuente de voltaje DC
• Multímetro digital
• Resistencias de carbón
• Juego de conectores para las resistencias
• Placa de prueba
MARCO TEÓRICO
Un circuito de corriente directa (CD) es aquel en el que la corriente eléctrica fluye en un
solo sentido de forma constante, gracias a una fuente de voltaje como una batería o una fuente
de alimentación de corriente continua. En estos circuitos, los electrones se mueven desde el polo
negativo de la fuente hacia el positivo, atravesando los diferentes componentes conectados.
Dentro de los elementos básicos de un circuito CD se encuentran los resistores, cuya función
principal es limitar el flujo de corriente y generar caídas de voltaje de acuerdo con la Ley de Ohm
(V = IR), donde V es el voltaje, I la corriente y R la resistencia.
1

<!-- page 2 -->

Universidad Nacional Autónoma de Honduras
Departamento de Física | UNAH-VS
Práctica #6
FS200
RESISTORES EN SERIE Y PARALELO
Resistores en Serie
Cuando los resistores se conectan uno a continuación del otro, se dice que están en serie. Esta es la
configuración:
Figura 1: R1, R2 y R3 están en serie.
La corriente que circula es la misma en todos los resistores.
El voltaje total de la fuente se reparte entre cada resistor.
La resistencia equivalente es la suma de todas las resistencias:
Req = R1 + R2 + R3 + · · · + Rn
(1)
Resistores en Paralelo
Cuando los resistores se conectan de modo que sus extremos coinciden en los mismos nodos, están
en paralelo. En este caso:
Figura 2: R1, R2 y R3 están en paralelo
La tensión (voltaje) en cada resistor es la misma.
La corriente total se divide entre los diferentes caminos.
La resistencia equivalente se calcula como:
1
Req
= 1
R1
+ 1
R2
+ 1
R3
+ · · · + 1
Rn
(2)
2

<!-- page 3 -->

Universidad Nacional Autónoma de Honduras
Departamento de Física | UNAH-VS
Práctica #6
FS200
LEYES DE KIRCHHOFF
Las Leyes de Kirchhoff son fundamentales para el análisis de circuitos eléctricos, especialmente
aquellos con múltiples mallas y nodos donde la Ley de Ohm por sí sola no es suficiente.
Ley de Corrientes o Nodos
También conocida como la Ley de los Nodos, establece que la suma de las corrientes que entran
a un nodo es igual a la suma de las corrientes que salen de él. Esta ley se basa en la conservación
de la carga eléctrica:
X
Ientrantes =
X
Isalientes
(3)
Ley de Voltajes o Mallas
Conocida también como la Ley de las Mallas, indica que la suma algebraica de todas las diferencias
de potencial (voltajes) en una malla cerrada es igual a cero. Esta ley se basa en la conservación de
la energía:
X
Vmalla = 0
(4)
Esto significa que la energía suministrada por las fuentes de voltaje se disipa completamente en
los elementos resistivos del circuito.
Pasos para aplicar la Ley de Mallas de Kirchhoff (LKV):
1. Asigna el sentido de corriente en cada ramal y dibújalo en el circuito.
2. Elige una malla y recórrela en un sentido (horario o antihorario).
3. Suma las fem y las caídas de voltaje (IR) según estas reglas:
Figura 3: Convención de signos
4. Escribe la ecuación de la malla e iguálala a cero:
X
(E −IR) = 0
5. Repite para cada malla del circuito.
3

<!-- page 4 -->

Universidad Nacional Autónoma de Honduras
Departamento de Física | UNAH-VS
Práctica #6
FS200
INSTRUMENTOS DE MEDICIÓN
Un multímetro o tester es un dispositivo portátil que permite medir diversas magnitudes eléctri-
cas como voltaje, corriente y resistencia en un circuito.
Para medir voltaje, se conecta el multímetro en paralelo entre dos puntos del circuito. Al
medir resistencia, se selecciona la escala con el símbolo Ωy se colocan las puntas en los extremos
del componente.
En cambio, para medir corriente, el multímetro debe conectarse en serie, lo que requiere
abrir el circuito para que la corriente fluya a través del instrumento.
Figura 4: Multímetro digital
Figura 5: Tabla con código de colores
Código de Color de Resistencias
El código de colores de resistores de carbón es un sistema de bandas de colores que indica el valor
de la resistencia y su tolerancia. Cada color representa un número según una tabla estándar. Las
primeras dos o tres bandas dan el valor base, la siguiente es el multiplicador y la última indica la
tolerancia. Se utiliza para identificar rápidamente la resistencia sin necesidad de medirla.
4

<!-- page 5 -->

Universidad Nacional Autónoma de Honduras
Departamento de Física | UNAH-VS
Práctica #6
FS200
PROCEDIMIENTO EXPERIMENTAL
Resistores en Serie
1. Coloca tres resistores de diferentes valores en serie sobre la protoboard (placa de prueba).
2. Con el multímetro en modo ohmímetro, mide la resistencia equivalente entre las terminales;
registra este dato en la Tabla 1.
3. Conecta la fuente de voltaje a los extremos de la conexión de los resistores.
4. Ajusta la fuente para suministrar 5 V al circuito. Conecta el multímetro en serie con los
resistores y mide la corriente total del circuito. Anota el valor en la Tabla 1.
5. Cambia el multímetro a modo voltímetro y mide el voltaje en cada resistor colocándolo en
paralelo sobre cada uno.
6. Registra los valores de voltaje medidos en la Tabla 1.
Resistores en Paralelo
1. Coloca tres resistores de diferentes valores en paralelo sobre la protoboard (placa de prueba),
asegurándote de conectar todas las entradas juntas y todas las salidas juntas.
2. Con el multímetro en modo ohmímetro, mide la resistencia equivalente entre las terminales.
Registra este dato en la Tabla 2.
3. Conecta la fuente de voltaje entre los terminales comunes de entrada y salida de los resistores.
4. Ajusta la fuente para suministrar 5 V al circuito. Registra el valor en la Tabla 2.
5. Configura el multímetro como voltímetro y mide la diferencia de potencial (voltaje) entre las
terminales comunes (entrada y salida). Registra el valor en la Tabla 2.
6. Configura el multímetro como amperímetro y conéctalo en serie con cada resistor, uno por
uno, para medir la corriente que pasa por cada uno. Recuerda abrir la conexión de cada rama
al medir.
7. Anota en la Tabla 2 las corrientes medidas en cada resistor y el voltaje común.
8. Verifica que el voltaje en cada resistor sea igual o muy similar, como corresponde a un circuito
en paralelo.
5

<!-- page 6 -->

Universidad Nacional Autónoma de Honduras
Departamento de Física | UNAH-VS
Práctica #6
FS200
Leyes de Kirchhoff
1. Proceder a montar el siguiente circuito haciendo uso de la base protoboard y cables de
conexión:
V1
Ra
Rb
V2
Rc
Rd
Re
b
2. Anotar los valores de las resistencias proporcionadas por su instructor en la Tabla 3.
3. Encender las fuentes de voltaje DC y ajustar su valor a 12 V.
Nota: Al ajustar el valor, comprobar el voltaje en las terminales de las resistencias,
no solamente en las terminales de la fuente.
4. Proceder a tomar los datos de diferencia de voltaje en cada una de las resistencias, asegurándose
de tener el multímetro en medición de voltaje de corriente directa y en un rango adecuado.
Anotar los datos en la Tabla 3.
Nota: Recuerde colocar en paralelo las terminales del multímetro con las de cada
resistencia.
5. Pasar el multímetro a medición de corriente DC y tomar los datos de corriente circulando en
cada resistencia. Anotar los datos en la Tabla 3.
Nota: El multímetro debe estar en serie con cada resistencia, por lo que el circuito
debe ser abierto.
6

<!-- page 7 -->

Universidad Nacional Autónoma de Honduras
Departamento de Física | UNAH-VS
Práctica #6
FS200
TABLAS DE DATOS
Resistor
R(Ω)
V(V)
I(A)
R1
R2
R3
Req
Tabla 1: Conexión en serie
Resistor
R(Ω)
V(V)
I(A)
R1
R2
R3
Req
Tabla 2: Conexión en paralelo
Resistores
R(Ω)
V(V)
I(A)
Ra
Rb
Rc
Rd
Re
Tabla 3: Circuito de dos mallas
7
27
56
150
240
1.17
3.19
0.55
0.0216
27
56
150
20
5
0.0833
0.0314
0.1784
27
150
27
15
56
4.38
5.13
2.36
1.83
4.93
0.1642
0.0337
0.1986
0.1635
0.0334

<!-- page 8 -->

Universidad Nacional Autónoma de Honduras
Departamento de Física | UNAH-VS
Práctica #6
FS200
CÁLCULOS
Resistores en Serie
1. Calcule la resistencia equivalente de forma teórica aplicando la ecuación 1 y utilizando los
valores de resistencia obtenidos por código de color, para la conexión en serie.
Req =
Ω
2. Calcule la corriente total en este circuito de forma teórica aplicando la Ley de Ohm.
itotal =
A
3. Calcule los voltajes en cada resistor.
V1 =
V
V2 =
V
V3 =
V
8

<!-- page 9 -->

Universidad Nacional Autónoma de Honduras
Departamento de Física | UNAH-VS
Práctica #6
FS200
4. Calcule el error porcentual entre los valores experimentales y los teóricos para Req, V1, V2, V3
e itotal, usando:
%E = |Vteórico −Vexperimental|
Vteórico
× 100 %
EReq =
%
Eitotal =
%
EV1 =
%
EV2 =
%
EV3 =
%
Resistores en Paralelo
5. Calcule la resistencia equivalente de forma teórica aplicando la ecuación 2 y utilizando los
valores de resistencia obtenidos por código de color, para la conexión en paralelo.
Req =
Ω
9

<!-- page 10 -->

Universidad Nacional Autónoma de Honduras
Departamento de Física | UNAH-VS
Práctica #6
FS200
6. Calcule las corrientes en cada resistor.
i1 =
A
i2 =
A
i3 =
A
10

<!-- page 11 -->

Universidad Nacional Autónoma de Honduras
Departamento de Física | UNAH-VS
Práctica #6
FS200
7. Calcule el error porcentual entre los valores experimentales y los teóricos para Req, i1, i2, i3,
usando la misma fórmula del inciso 4.
EReq =
%
Ei1 =
%
Ei2 =
%
Ei3 =
%
Leyes de Kirchhoff
8. Usar los datos de voltajes de la Tabla 3 y el voltaje de la fuente para comprobar la ley de
voltajes de Kirchhoff en las tres mallas del circuito (malla izquierda, malla derecha y malla
exterior). Recuerde que solo dos de las tres mallas son linealmente independientes.
9. Comprobar la Ley de corrientes de Kirchhoff para el nodo b haciendo uso de los datos de
corrientes medidas.
11

<!-- page 12 -->

Universidad Nacional Autónoma de Honduras
Departamento de Física | UNAH-VS
Práctica #6
FS200
10. Calcule las corrientes teóricas en el circuito, aplicando las Leyes de Kirchhoff en nodos y
mallas y la convención de signos. Muestre todos sus procedimientos y cálculos.
I1 =
A
I2 =
A
I3 =
A
12

<!-- page 13 -->

Universidad Nacional Autónoma de Honduras
Departamento de Física | UNAH-VS
Práctica #6
FS200
11. Calcular el error porcentual para las corrientes en el circuito, comparando las obtenidas de
forma experimental con las calculadas de forma teórica en el inciso anterior, usando la misma
fórmula del inciso 4.
EI1 =
%
EI2 =
%
EI3 =
%
13

<!-- page 14 -->

Universidad Nacional Autónoma de Honduras
Departamento de Física | UNAH-VS
Práctica #6
FS200
ANÁLISIS DE RESULTADOS
1. ¿Se cumple la Ley de Conservación de la Carga en cada nodo? ¿En qué nodo se encuentra la
mayor diferencia? ¿A qué cree que se deba?
2. ¿Qué diferencias se encontraron entre las corrientes calculadas mediante las Leyes de Kirchhoff y
las medidas con el multímetro? ¿Qué factores experimentales (resistencias internas, conexiones,
errores de medición) podrían explicar estas diferencias?
3. Al aumentar el valor de una de las resistencias, ¿cómo se afecta la distribución de las corrientes
en el circuito? Explique con base en la Ley de Mallas y la Ley de Nodos qué sucede y por qué.
14

<!-- page 15 -->

Universidad Nacional Autónoma de Honduras
Departamento de Física | UNAH-VS
Práctica #6
FS200
CONCLUSIONES
⋆
⋆
⋆
15
