---
title: "01 · Flujos en la recta"
layout: default
nav_order: 1
permalink: /una-dimension/flujos-en-la-recta/
parent: "01 · Dinámica en una dimensión"
---
# 01 · Flujos en la recta: puntos fijos y estabilidad

**Duración sugerida:** 80–100 minutos.

**Requisitos previos:** derivadas; saber leer la gráfica de una función.

**Herramientas:** papel y lápiz; Python recomendado.

## Qué aprenderás

- Escribir un sistema dinámico en una dimensión como x′ = f(x).
- Dibujar la línea de fase de un sistema y leer en ella hacia dónde va cada estado.
- Encontrar los puntos fijos y decidir si son estables con el signo de la derivada.
- Estimar qué tan rápido se acerca el sistema a un punto fijo estable.
- Explicar por qué un sistema en una dimensión nunca oscila.

## 1. Intuición: predecir sin resolver

Un **sistema dinámico** es una regla que dice cómo cambia un estado con el tiempo. El estado puede ser el tamaño de una población, la temperatura de una taza de café o el voltaje de una neurona. En este módulo el estado es un solo número x, y la regla tiene la forma

$$
\frac{dx}{dt} = f(x).
$$

La ecuación dice: si ahora el estado vale x, en este instante crece con velocidad f(x). Si f(x) es positiva, x aumenta; si es negativa, disminuye; si es cero, x se queda quieto.

La idea central del curso es que muchas veces no hace falta resolver la ecuación para saber qué va a pasar. Basta con mirar el signo de f.

## 2. La línea de fase

Dibuja la recta de los valores de x. En cada punto, pon una flecha hacia la derecha si f(x) es positiva y hacia la izquierda si es negativa. Esa recta con flechas es la **línea de fase**. Un estado se mueve siguiendo las flechas, como una partícula arrastrada por la corriente de un río. Por eso a la solución se le llama **flujo**.

Los puntos donde f(x) = 0 son especiales: ahí no hay corriente. Se llaman **puntos fijos** o puntos de equilibrio, y se escriben x\*.

## 3. Estabilidad

Un punto fijo es **estable** si las flechas de los dos lados apuntan hacia él: un estado cercano regresa. Es **inestable** si las flechas se alejan: cualquier empujón, por pequeño que sea, lo saca de ahí. Si de un lado llegan y del otro se van, se llama **semiestable**.

Hay una forma rápida de decidirlo con la derivada. Cerca de x\*, la función se parece a su recta tangente:

$$
f(x) \approx f'(x^*)\,(x - x^*).
$$

Si llamamos y = x − x\* a la distancia al punto fijo, queda y′ = λ y con λ = f′(x\*). La solución de esa ecuación es una exponencial:

$$
y(t) = y(0)\, e^{\lambda t}.
$$

Así que:

- Si λ < 0, la distancia se encoge y el punto fijo es estable.
- Si λ > 0, la distancia crece y el punto fijo es inestable.
- Si λ = 0, la derivada no decide y hay que mirar la línea de fase completa.

Además, el número 1/λ, en valor absoluto, es el **tiempo característico**: cuánto tarda la distancia en reducirse a una fracción 1/e, unos dos tercios menos, de su valor.

## 4. Ejemplo a mano

Toma f(x) = x − x³. Los puntos fijos son las soluciones de x − x³ = x(1 − x)(1 + x) = 0, es decir x\* = −1, 0 y 1.

El signo de f entre ellos:

| Intervalo | Valor de prueba | f | Flecha |
|---|---|---|---|
| x < −1 | −2 | 6 | derecha |
| −1 < x < 0 | −0.5 | −0.375 | izquierda |
| 0 < x < 1 | 0.5 | 0.375 | derecha |
| x > 1 | 2 | −6 | izquierda |

Las flechas apuntan hacia −1 y hacia 1, y se alejan de 0. Con la derivada, f′(x) = 1 − 3x² da f′(±1) = −2 y f′(0) = 1: los dos extremos son estables y el centro es inestable, como dicen las flechas.

La conclusión: cualquier estado negativo termina en −1 y cualquier estado positivo termina en 1. El sistema tiene **memoria** de un bit, que solo depende del signo del estado inicial. El intervalo de estados que terminan en un mismo punto fijo se llama su **cuenca de atracción**.

## 5. Por qué no hay oscilaciones

En una dimensión, un estado no puede pasar por encima de un punto fijo, porque ahí la velocidad es cero, y tampoco puede dar media vuelta, porque la flecha en cada punto apunta siempre al mismo lado. Así que cada solución es monótona: sube todo el tiempo o baja todo el tiempo, y termina en un punto fijo o se va al infinito. Para oscilar hace falta al menos una segunda variable. Eso lo veremos en el módulo 03.

## 6. Potencial

Todo sistema en una dimensión se puede escribir como x′ = −V′(x) para alguna función V, que se llama **potencial**. El estado se comporta como una canica en un terreno muy viscoso: siempre rueda cuesta abajo. Los puntos fijos estables son los valles de V y los inestables son las cimas. Para f(x) = x − x³, el potencial es

$$
V(x) = -\frac{x^2}{2} + \frac{x^4}{4},
$$

un terreno con dos valles en ±1 y una loma en 0.

## 7. Ejemplo en Python sin dependencias

El código busca los puntos fijos en un intervalo, los clasifica con la derivada numérica y simula el sistema desde varios estados iniciales. La simulación usa el método de Euler con un paso pequeño; la próxima clase explica ese método y su error.

```python
def f(x):
    return x - x**3

def biseccion(f, a, b, tol=1e-12):
    """Encuentra una raíz de f entre a y b si f cambia de signo."""
    fa = f(a)
    for _ in range(200):
        m = (a + b) / 2
        fm = f(m)
        if fm == 0 or (b - a) / 2 < tol:
            return m
        if (fa < 0) == (fm < 0):
            a, fa = m, fm
        else:
            b = m
    return (a + b) / 2

def puntos_fijos(f, a, b, n=1000):
    """Divide [a, b] en n pedazos y busca un cambio de signo en cada uno."""
    raices = []
    h = (b - a) / n
    for i in range(n):
        x0, x1 = a + i * h, a + (i + 1) * h
        y0, y1 = f(x0), f(x1)
        if y0 == 0:
            raices.append(x0)
        elif y0 * y1 < 0:
            raices.append(biseccion(f, x0, x1))
    return raices

def derivada(f, x, h=1e-6):
    return (f(x + h) - f(x - h)) / (2 * h)

def clasificar(f, x):
    d = derivada(f, x)
    if d < 0:
        return "estable"
    if d > 0:
        return "inestable"
    return "dudoso"

for p in puntos_fijos(f, -2.0037, 2.0029):
    print(round(p, 6) + 0.0, clasificar(f, p), round(derivada(f, p), 4))
# -1.0 estable -2.0
# 0.0 inestable 1.0
# 1.0 estable -2.0

def simular(f, x, t_final, dt=0.001):
    for _ in range(int(t_final / dt)):
        x = x + dt * f(x)
    return x

for x0 in [-1.5, -0.1, 0.1, 0.5, 2.0]:
    print(x0, "->", round(simular(f, x0, 10.0), 4))
# -1.5 -> -1.0
# -0.1 -> -1.0
# 0.1 -> 1.0
# 0.5 -> 1.0
# 2.0 -> 1.0
```

Los extremos del intervalo, −2.0037 y 2.0029, son raros a propósito: si uno de los cortes cayera justo en 0, el cambio de signo se vería en dos pedazos y el punto fijo saldría repetido. Un buen hábito es probar el código con otros intervalos y ver que la lista no cambia.

## 8. Ejercicios

1. Para x′ = x(1 − x), encuentra los puntos fijos, dibuja la línea de fase y clasifícalos.
2. Para x′ = sen x en el intervalo de −4 a 4, encuentra los puntos fijos y su estabilidad.
3. Para x′ = x², ¿qué dice la derivada en el punto fijo? Dibuja la línea de fase y clasifícalo. Con x(0) = 1, comprueba que x(t) = 1/(1 − t) es solución. ¿Qué pasa en t = 1?
4. En el ejemplo de la clase, si empiezas cerca de x\* = 1, ¿cuánto tarda la distancia a 1 en reducirse a la mitad?
5. Comprueba que V(x) = −x²/2 + x⁴/4 cumple −V′(x) = x − x³.
6. Explica con la línea de fase por qué una solución de x′ = f(x) no puede pasar de x = 0.5 a x = 2 y luego regresar a x = 0.5.
7. Cambia el código para el modelo de pesca x′ = x(1 − x) − 0.2, donde 0.2 es lo que se pesca por unidad de tiempo. ¿Qué puntos fijos encuentra y qué pasa si la población empieza en 0.1?

## 9. Respuestas razonadas

1. x(1 − x) = 0 da x\* = 0 y x\* = 1. La derivada es 1 − 2x: vale 1 en 0, inestable, y −1 en 1, estable. Es el crecimiento logístico: una población pequeña crece hasta la capacidad del ambiente, que aquí vale 1.
2. Los puntos fijos son −π, 0 y π. La derivada es cos x: vale −1 en ±π, estables, y 1 en 0, inestable.
3. f′(0) = 0, así que la derivada no decide. x² es positiva a los dos lados, así que las flechas apuntan a la derecha en todas partes: desde la izquierda el estado llega a 0 y desde la derecha se aleja. Es semiestable. La derivada de 1/(1 − t) es 1/(1 − t)², que es igual a x², y vale 1 en t = 0. En t = 1 la solución se va al infinito: el estado escapa en un tiempo finito.
4. λ = f′(1) = −2, así que la distancia se comporta como e^(−2t). Se reduce a la mitad cuando e^(−2t) = 1/2, es decir t = ln 2 / 2 ≈ 0.35.
5. V′(x) = −x + x³, así que −V′(x) = x − x³.
6. Para ir de 0.5 a 2 el estado tiene que subir, y para regresar tiene que bajar pasando otra vez por los mismos valores. Pero en cada valor de x la velocidad f(x) es una sola, así que en el mismo punto no puede subir en un momento y bajar en otro. Además, en el ejemplo de la clase, una solución que empieza en 0.5 nunca pasa de 1.
7. x − x² − 0.2 = 0 da x\* = (1 ± √0.2)/2, es decir 0.2764 y 0.7236. El primero es inestable y el segundo es estable. Una población que empieza en 0.1 está por debajo del umbral 0.2764: decrece y llega a 0, es decir, se extingue. En la clase 03 veremos qué pasa si se pesca más.

## 10. Conexión con la investigación

La línea de fase parece un juguete, pero es la base de cómo se piensa la dinámica de una neurona. Un sistema con dos puntos fijos estables separados por uno inestable, como el de esta clase, es el modelo más simple de un **interruptor biestable**: se usa para describir memorias de corto plazo, la decisión entre dos opciones y la activación de genes en una célula. En la neurociencia, el modelo de integración y disparo del curso [Neurocomputación desde Cero](https://wowito68.github.io/neuro-desde-cero/neurona/integra-y-dispara/) es exactamente un flujo en la recta con un punto fijo estable, al que se le agrega un reinicio cuando el voltaje cruza un umbral.

## Recursos para profundizar

**Gratuitos**

- [MIT OpenCourseWare, 18.03 Differential Equations](https://ocw.mit.edu/courses/18-03-differential-equations-spring-2010/) — las primeras clases tratan las ecuaciones autónomas de primer orden y su estabilidad (inglés).
- [Steven Strogatz, *Nonlinear Dynamics and Chaos*, clases en video](https://cosmolearning.org/courses/nonlinear-dynamics-chaos/) — las primeras clases cubren justo los flujos en la recta (inglés).

**Libro comercial opcional**

- Strogatz, *Nonlinear Dynamics and Chaos* — el capítulo 2 es la referencia clásica de este tema (inglés).
