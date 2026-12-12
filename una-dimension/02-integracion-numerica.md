---
title: "02 · Integración numérica"
layout: default
nav_order: 2
permalink: /una-dimension/integracion-numerica/
parent: "01 · Dinámica en una dimensión"
---
# 02 · Integración numérica: Euler, Runge–Kutta y el tamaño del error

**Duración sugerida:** 90–110 minutos.

**Requisitos previos:** clase 01; la serie de Taylor de una función hasta el segundo término.

**Herramientas:** calculadora; Python recomendado.

## Qué aprenderás

- Simular x′ = f(x) con el método de Euler y explicar de dónde sale.
- Medir el error de un método comparándolo con una solución exacta.
- Reconocer el **orden** de un método al reducir el paso a la mitad.
- Usar los métodos del punto medio y de Runge–Kutta de orden 4.
- Explicar por qué un paso demasiado grande puede hacer explotar una simulación estable.

## 1. Intuición: avanzar a pasos

La mayoría de los sistemas dinámicos no tienen una fórmula cerrada para su solución. La computadora los resuelve avanzando a pasos pequeños de tamaño Δt: conoce el estado ahora, estima cuánto cambia en el siguiente Δt y repite. Todos los métodos de esta clase siguen esa idea; se distinguen en qué tan bien estiman el cambio.

## 2. El método de Euler

Si el paso es pequeño, la velocidad casi no cambia durante el paso. Entonces el estado avanza más o menos la velocidad por el tiempo:

$$
x_{n+1} = x_n + \Delta t \, f(x_n).
$$

Es lo que usamos sin explicarlo en la clase 01. Geométricamente, Euler sigue la recta tangente durante todo el paso. Si la solución se curva, la recta se separa de ella, y ese error se acumula paso tras paso.

## 3. Ejemplo a mano

Toma x′ = x con x(0) = 1. La solución exacta es x(t) = eᵗ, así que en t = 1 vale e ≈ 2.71828.

Con Euler y Δt = 0.5 hacen falta dos pasos:

- Paso 1: x = 1 + 0.5 · 1 = 1.5.
- Paso 2: x = 1.5 + 0.5 · 1.5 = 2.25.

El error es 2.71828 − 2.25 ≈ 0.47. Con Δt = 0.1 hacen falta diez pasos, cada uno multiplica por 1.1, y el resultado es 1.1¹⁰ ≈ 2.5937, con error 0.1245. Al dividir el paso entre cinco, el error se dividió entre casi cuatro: Euler mejora, pero despacio.

## 4. Orden de un método

Un método es de **orden p** si, al dividir el paso entre dos, el error al final se divide entre 2ᵖ, más o menos. Euler es de orden 1: su error es proporcional a Δt. La razón es la serie de Taylor:

$$
x(t + \Delta t) = x(t) + \Delta t\, x'(t) + \frac{\Delta t^2}{2}\, x''(t) + \cdots
$$

Euler se queda con los dos primeros términos y comete un error de tamaño Δt² en cada paso. Como para llegar a un tiempo fijo hacen falta 1/Δt pasos, el error total es de tamaño Δt.

## 5. Métodos mejores: punto medio y Runge–Kutta

El **método del punto medio** primero da medio paso de Euler para estimar la velocidad a la mitad del paso, y luego usa esa velocidad para el paso completo:

$$
k_1 = f(x_n), \qquad k_2 = f\!\left(x_n + \tfrac{\Delta t}{2} k_1\right), \qquad x_{n+1} = x_n + \Delta t\, k_2.
$$

Es de orden 2. El método de **Runge–Kutta de orden 4**, conocido como RK4, combina cuatro estimaciones de la velocidad con pesos 1, 2, 2 y 1:

$$
\begin{aligned}
k_1 &= f(x_n), & k_2 &= f\!\left(x_n + \tfrac{\Delta t}{2} k_1\right),\\
k_3 &= f\!\left(x_n + \tfrac{\Delta t}{2} k_2\right), & k_4 &= f(x_n + \Delta t\, k_3),
\end{aligned}
$$

$$
x_{n+1} = x_n + \frac{\Delta t}{6}\,(k_1 + 2k_2 + 2k_3 + k_4).
$$

Un solo paso de RK4 con Δt = 1 en x′ = x da k₁ = 1, k₂ = 1.5, k₃ = 1.75 y k₄ = 2.75, así que x = 1 + 10.25/6 ≈ 2.7083. Con un solo paso enorme, el error es 0.0099, casi 50 veces menor que el de Euler con dos pasos.

## 6. Estabilidad numérica

Hay un segundo problema, distinto del error. Toma x′ = −10x con x(0) = 1. La solución exacta decae rápido a 0. Un paso de Euler multiplica el estado por 1 − 10Δt:

- Con Δt = 0.05, el factor es 0.5: el estado decae, como debe.
- Con Δt = 0.15, el factor es −0.5: decae, pero cambiando de signo en cada paso, algo que la solución real nunca hace.
- Con Δt = 0.25, el factor es −1.5: el estado crece y explota, aunque el sistema real es estable.

En general, para x′ = λx con λ < 0, Euler solo es estable si Δt < −2/λ. Un sistema con escalas de tiempo muy distintas, una muy rápida y otra lenta, obliga a usar pasos diminutos. Esos sistemas se llaman **rígidos** y tienen métodos especiales, que veremos en el módulo 06.

## 7. Ejemplo en Python sin dependencias

```python
import math

def paso_euler(f, x, dt):
    return x + dt * f(x)

def paso_punto_medio(f, x, dt):
    k1 = f(x)
    k2 = f(x + dt / 2 * k1)
    return x + dt * k2

def paso_rk4(f, x, dt):
    k1 = f(x)
    k2 = f(x + dt / 2 * k1)
    k3 = f(x + dt / 2 * k2)
    k4 = f(x + dt * k3)
    return x + dt / 6 * (k1 + 2 * k2 + 2 * k3 + k4)

def integrar(paso, f, x0, t_final, dt):
    x = x0
    for _ in range(round(t_final / dt)):
        x = paso(f, x, dt)
    return x

def f(x):
    return x

# Error en t = 1 con tres pasos, y cuántas veces baja al dividir el paso entre 2.
exacto = math.e
for nombre, paso in [("Euler", paso_euler), ("Punto medio", paso_punto_medio), ("RK4", paso_rk4)]:
    errores = []
    for dt in [0.1, 0.05, 0.025]:
        errores.append(abs(integrar(paso, f, 1.0, 1.0, dt) - exacto))
    razones = [errores[i] / errores[i + 1] for i in range(2)]
    print(nombre, ["%.2e" % e for e in errores], [round(r, 2) for r in razones])
# Euler ['1.25e-01', '6.50e-02', '3.32e-02'] [1.92, 1.96]
# Punto medio ['4.20e-03', '1.09e-03', '2.78e-04'] [3.85, 3.93]
# RK4 ['2.08e-06', '1.36e-07', '8.67e-09'] [15.35, 15.67]

# Estabilidad: Euler en x' = -10x con tres pasos distintos.
def g(x):
    return -10 * x

for dt in [0.05, 0.15, 0.25]:
    print(dt, [round(integrar(paso_euler, g, 1.0, k * dt, dt), 4) for k in range(1, 5)])
# 0.05 [0.5, 0.25, 0.125, 0.0625]
# 0.15 [-0.5, 0.25, -0.125, 0.0625]
# 0.25 [-1.5, 2.25, -3.375, 5.0625]
```

Las razones se acercan a 2, 4 y 16 = 2⁴: el código confirma los órdenes 1, 2 y 4. Fíjate también en el costo. RK4 evalúa f cuatro veces por paso, así que con Δt = 0.1 hace 40 evaluaciones, las mismas que Euler con Δt = 0.025. Con el mismo trabajo, RK4 tiene un error de 2 × 10⁻⁶ y Euler de 3 × 10⁻².

## 8. Ejercicios

1. Haz a mano tres pasos de Euler con Δt = 0.1 para x′ = −2x, x(0) = 1. Compara con la solución exacta e^(−2t) en t = 0.3.
2. Si el error de un método baja de 8 × 10⁻³ a 1 × 10⁻³ al dividir el paso entre 2, ¿de qué orden es?
3. Haz a mano un paso del método del punto medio con Δt = 1 para x′ = x, x(0) = 1.
4. Para x′ = −50x, ¿cuál es el paso más grande con el que Euler no explota?
5. En el código, integra x′ = x − x³ desde x(0) = 0.1 hasta t = 10 con Euler y con RK4 usando Δt = 0.5. ¿Llegan los dos a 1?
6. ¿Por qué no basta con usar Δt muy pequeño con Euler para todo? Da dos razones.

## 9. Respuestas razonadas

1. Cada paso multiplica por 1 − 0.2 = 0.8: x = 0.8, 0.64 y 0.512. La solución exacta es e^(−0.6) ≈ 0.5488, así que el error es 0.037.
2. El error se dividió entre 8 = 2³: el método es de orden 3.
3. k₁ = 1, el medio paso llega a 1.5, k₂ = 1.5 y x = 1 + 1 · 1.5 = 2.5. El error, 0.22, queda entre el de Euler con dos pasos y el de RK4 con uno.
4. Δt < 2/50 = 0.04.
5. Los dos llegan a 1: este sistema es tranquilo y Δt = 0.5 está dentro del límite de estabilidad, porque cerca de 1 la derivada vale −2 y el límite es 2/2 = 1. Con Δt = 1.2, Euler ya no se acerca bien a 1.
6. Primero, el costo: para dividir el error de Euler entre 1000 hay que dar 1000 veces más pasos. Segundo, con millones de pasos, los errores de redondeo de la computadora se acumulan y llega un momento en que reducir el paso empeora el resultado.

## 10. Conexión con la investigación

Toda simulación del cerebro, desde una neurona de Hodgkin–Huxley hasta redes de millones de neuronas, depende de estas decisiones. Los simuladores como NEURON y Brian dejan elegir el método y el paso, y un paso mal elegido puede crear espigas que no existen o perder las que sí. En el curso [Neurocomputación desde Cero](https://wowito68.github.io/neuro-desde-cero/neurona/hodgkin-huxley/) usamos Euler con pasos de centésimas de milisegundo justo por eso: las corrientes de sodio cambian en una escala de tiempo muy rápida. Las bibliotecas modernas, como `solve_ivp` de SciPy, eligen el paso solas, haciendo grande el paso donde la solución es suave y pequeño donde cambia rápido.

## Recursos para profundizar

**Gratuitos**

- [Fjordholm, *Numerical methods for ordinary differential equations*, Universidad de Oslo (PDF)](https://uio.no/studier/emner/matnat/math/MAT3440/v18/pensumliste/numerical_methods.pdf) — notas cortas sobre Euler, sistemas rígidos y métodos de Runge–Kutta con su orden y estabilidad (inglés).
- [MIT OpenCourseWare, 18.03 Differential Equations](https://ocw.mit.edu/courses/18-03-differential-equations-spring-2010/) — incluye una introducción a los métodos numéricos con ejemplos (inglés).

**Libro comercial opcional**

- Hairer, Nørsett y Wanner, *Solving Ordinary Differential Equations I* — la referencia clásica de los métodos de Runge–Kutta (inglés).
