# Practica 5 FS200: Ley de Ohm

Universidad Nacional Autonoma de Honduras, Departamento de Fisica, UNAH-CORTES.

## Objetivos

1. Verificar la ley de Ohm e investigar los factores de los cuales depende la resistencia de un conductor metalico.
2. Calcular experimentalmente la resistividad de distintos materiales y comparar con valores teoricos.
3. Interpretar graficos de voltaje en funcion de corriente y de resistencia en funcion de longitud para distintos conductores.

## Aparatos y materiales

- Tornillo micrometrico.
- Amperimetro.
- Fuente regulable de voltaje.
- Voltimetro.
- Multimetro.
- Tablero de resistencias con alambres de nicromo, constantan, chromel y cobre.

## Marco teorico

Para un conductor de longitud `l`, seccion transversal uniforme `A` y corriente `I`, la densidad de corriente es:

```text
J = I / A
```

En materiales ohmicos, la densidad de corriente es proporcional al campo electrico:

```text
J = sigma E
```

La resistividad `rho` es el reciproco de la conductividad `sigma`:

```text
rho = 1 / sigma
```

Si se aplica una diferencia de potencial `Delta V` entre los extremos de un conductor y el campo electrico es uniforme:

```text
E = Delta V / l
```

Al combinar estas relaciones:

```text
Delta V = (rho l / A) I
```

La resistencia del conductor es:

```text
R = rho l / A
```

Entonces la ley de Ohm queda:

```text
V = R I
```

La resistencia depende de la resistividad del material y de su geometria. Para un conductor circular, el area transversal es:

```text
A = pi (d/2)^2
```

## Procedimiento experimental

### Variacion de la corriente manteniendo constante la resistencia

1. Armar el circuito con fuente, amperimetro en serie, resistencia y voltimetro en paralelo.
2. Usar todo el cable de longitud `1.03 m`.
3. Ajustar la corriente a `0.1 A` y medir el voltaje.
4. Repetir cada `0.1 A` hasta llegar a `0.5 A`.
5. Repetir para nicromo, constantan, chromel y cobre.

### Variacion del potencial a lo largo de un alambre

1. Conectar el conductor con amperimetro en serie y fuente de voltaje.
2. Mantener una corriente de `0.5 A`.
3. Medir la caida de voltaje para longitudes de `0.2 m`, `0.4 m`, `0.6 m`, `0.8 m` y `1.0 m`.
4. Repetir para nicromo, constantan y chromel.
5. Para cobre, medir cada `2 m` hasta `10 m`.

## Tablas de datos del manual

### Tabla 1. Voltaje con longitud constante

| Material   | 0.1 A | 0.2 A | 0.3 A | 0.4 A | 0.5 A |
| ---------- | ----: | ----: | ----: | ----: | ----: |
| Nicromo    |       |       |       |       |       |
| Constantan |       |       |       |       |       |
| Chromel    |       |       |       |       |       |
| Cobre      |       |       |       |       |       |

### Tabla 2. Voltaje con longitud variable

| Material | 0.2 m | 0.4 m | 0.6 m | 0.8 m | 1.0 m |
|---|---:|---:|---:|---:|---:|
| Nicromo | | | | | |
| Constantan | | | | | |
| Chromel | | | | | |

### Tabla 3. Voltaje para cobre

| Longitud (m) | Voltaje (V) |
|---:|---:|
| 2.0 | |
| 4.0 | |
| 6.0 | |
| 8.0 | |
| 10.0 | |

### Tabla 4. Diametros de conductores

| Material | Diametro (mm) |
|---|---:|
| Constantan | 0.26 |
| Chromel | 0.83 |
| Nicromo | 0.26 |
| Cobre | 0.39 |

### Tabla 5. Resistividad teorica

| Material   | Resistividad teorica (ohm m) | Incertidumbre (ohm m) |
| ---------- | ---------------------------: | --------------------: |
| Nicromo    |                      1.10e-6 |               0.05e-6 |
| Constantan |                      4.90e-7 |               0.10e-7 |
| Chromel    |                      6.00e-7 |               0.20e-7 |
| Cobre      |                      1.68e-8 |               0.01e-8 |

## Calculos solicitados

1. Graficar voltaje vs. corriente para nicromo, constantan y chromel.
2. Graficar voltaje vs. corriente para cobre.
3. Calcular la pendiente `B` con ajuste `Y = Bx`; fisicamente `B = R`.
4. Calcular resistencias con `R = V / I`.
5. Graficar resistencia vs. longitud para nicromo, constantan y chromel.
6. Graficar resistencia vs. longitud para cobre.
7. Calcular pendientes de `R` vs. `l`; fisicamente la pendiente es `rho / A`.
8. Calcular resistividad experimental con `rho = pendiente * A`.
9. Calcular error porcentual contra los valores teoricos.

## Conclusiones esperadas

- En un conductor ohmico, el voltaje es proporcional a la corriente.
- La pendiente de `V` vs. `I` representa la resistencia electrica.
- La resistencia aumenta linealmente con la longitud del conductor.
- La pendiente de `R` vs. `l` depende de la resistividad y del area transversal.
