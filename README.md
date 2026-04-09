## Realizado por Camilo Andres Lopez y Juan Jose Marquez Villareal
# Diseño y simulación de un controlador PID en Python usando SciPy

## Objetivo

Simular en Python el comportamiento de un sistema controlado con un controlador PID, utilizando `SciPy` para obtener la respuesta al escalón del sistema en lazo cerrado.

---

## 1. Modelo de la planta

Se trabajó con la siguiente función de transferencia de segundo orden:

$$
G(s) = \frac{1}{s^2 + 10s + 20}
$$

Esta planta representa un sistema dinámico de segundo orden que será controlado mediante un PID.

---

## 2. Controlador PID

El controlador PID ideal se define como:

$$
C(s) = K_p + \frac{K_i}{s} + K_d s
$$

donde:

- $K_p$: ganancia proporcional
- $K_i$: ganancia integral
- $K_d$: ganancia derivativa

Para la simulación se usaron los siguientes valores:

$$
K_p = 50,\qquad K_i = 100,\qquad K_d = 6
$$

Entonces, el controlador queda:

$$
C(s) = 50 + \frac{100}{s} + 6s
$$

Llevándolo a una sola fracción:

$$
C(s) = \frac{6s^2 + 50s + 100}{s}
$$

---

## 3. Sistema en lazo abierto

La función de transferencia en lazo abierto es el producto entre el controlador y la planta:

$$
L(s) = C(s)G(s)
$$

Sustituyendo:

$$
L(s) = \left(\frac{6s^2 + 50s + 100}{s}\right)\left(\frac{1}{s^2 + 10s + 20}\right)
$$

Por lo tanto:

$$
L(s) = \frac{6s^2 + 50s + 100}{s(s^2 + 10s + 20)}
$$

---

## 4. Sistema en lazo cerrado

Con realimentación unitaria, la función de transferencia en lazo cerrado está dada por:

$$
T(s) = \frac{L(s)}{1 + L(s)}
$$

Sustituyendo la expresión de $L(s)$:

$$
T(s) = \frac{6s^2 + 50s + 100}{s(s^2 + 10s + 20) + (6s^2 + 50s + 100)}
$$

Desarrollando:

$$
s(s^2 + 10s + 20) = s^3 + 10s^2 + 20s
$$

Entonces:

$$
T(s) = \frac{6s^2 + 50s + 100}{s^3 + 16s^2 + 70s + 100}
$$

Esta es la función de transferencia final del sistema controlado.

---

## 5. Simulación en SciPy

La simulación se realizó usando las siguientes librerías:

- `numpy`
- `scipy.signal`
- `matplotlib`

Con `SciPy` se construyó la función de transferencia del sistema en lazo cerrado y luego se simuló su respuesta al escalón.

El procedimiento fue:

1. Definir la planta $G(s)$
2. Definir las ganancias del PID
3. Formar matemáticamente el sistema en lazo cerrado
4. Crear la función de transferencia con `scipy.signal.TransferFunction`
5. Obtener la respuesta al escalón con `scipy.signal.step`
6. Graficar la salida del sistema

---
