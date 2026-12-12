---
title: "03 · Bifurcaciones"
layout: default
nav_order: 3
permalink: /una-dimension/bifurcaciones/
parent: "01 · Dinámica en una dimensión"
---
# 03 · Bifurcaciones: cuando un parámetro cambia el comportamiento

**Duración sugerida:** 90–110 minutos.

**Requisitos previos:** clases 01 y 02; resolver una ecuación de segundo grado.

**Herramientas:** papel, lápiz y calculadora; Python recomendado.

## Qué aprenderás

- Explicar qué es una bifurcación y por qué importa en sistemas reales.
- Reconocer tres bifurcaciones básicas: silla-nodo, transcrítica y tridente.
- Dibujar un diagrama de bifurcación, con los puntos fijos en función del parámetro.
- Calcular el umbral de un colapso en un modelo de pesca.
- Explicar el **cuello de botella**: por qué el sistema se vuelve lento justo después de una bifurcación.

## 1. Intuición: cambios suaves, efectos bruscos

Casi todo sistema dinámico depende de un **parámetro**: cuánto se pesca en un lago, qué corriente se inyecta a una neurona, qué tan fuerte es una conexión. Muchas veces, mover un poco el parámetro mueve un poco los puntos fijos y nada más. Pero hay valores especiales en los que un cambio pequeño crea o destruye puntos fijos o cambia su estabilidad. Esos cambios cualitativos se llaman **bifurcaciones**.

Las bifurcaciones explican por qué algunos sistemas colapsan de golpe: un lago que pasa de agua clara a turbia, una pesquería que se agota o una neurona que empieza a disparar cuando la corriente pasa de cierto valor.

## 2. Silla-nodo: dos puntos fijos chocan y desaparecen

El ejemplo más simple es

$$
x' = r + x^2.
$$

Los puntos fijos son x\* = ±√(−r), que solo existen si r ≤ 0:

- Si r < 0, hay dos puntos fijos. Como f′(x) = 2x, el negativo es estable y el positivo es inestable.
- Si r = 0, los dos se juntan en x\* = 0.
- Si r > 0, no hay puntos fijos: x′ es siempre positiva y el estado crece sin parar.

En la **bifurcación silla-nodo**, un punto fijo estable y uno inestable chocan y se aniquilan. Es la forma más común de aparecer o desaparecer un equilibrio.

## 3. Transcrítica y tridente

La **bifurcación transcrítica** aparece en x′ = rx − x². Siempre hay un punto fijo en 0 y otro en x\* = r. Cuando r cruza 0, los dos se cruzan e intercambian su estabilidad. Es típica de poblaciones: el 0, la extinción, siempre es un equilibrio, y deja de ser estable cuando la tasa de crecimiento r se vuelve positiva.

La **bifurcación tridente** aparece en sistemas con simetría, por ejemplo

$$
x' = rx - x^3.
$$

Para r < 0 el único punto fijo es 0 y es estable. Para r > 0, el 0 se vuelve inestable y nacen dos puntos fijos estables en ±√r. El diagrama tiene forma de tridente. El sistema de la clase 01, x′ = x − x³, es el caso r = 1: el interruptor de dos estados nace en esta bifurcación.

## 4. El diagrama de bifurcación

Un **diagrama de bifurcación** pone el parámetro en el eje horizontal y los puntos fijos en el vertical, con línea continua los estables y punteada los inestables. Para la silla-nodo es una parábola acostada: la rama de abajo es continua, la de arriba es punteada, y se juntan en r = 0. A la derecha de ese punto no hay nada.

## 5. Ejemplo a mano: cuánto se puede pescar

Retoma el modelo de la clase 01, con la población escalada para que la capacidad del lago valga 1 y h la cantidad que se pesca por unidad de tiempo:

$$
x' = x(1 - x) - h.
$$

Los puntos fijos cumplen x² − x + h = 0, así que

$$
x^* = \frac{1 \pm \sqrt{1 - 4h}}{2}.
$$

- Con h = 0.2: x\* = 0.276, inestable, y x\* = 0.724, estable. La población se mantiene en 0.724.
- Con h = 0.25: el discriminante es cero y los dos se juntan en x\* = 0.5.
- Con h > 0.25: no hay puntos fijos y la población se extingue, empiece donde empiece.

Es una silla-nodo con h como parámetro. La lección para el manejo de recursos es dura: al subir la pesca de 0.2 a 0.25, la población estable solo baja de 0.724 a 0.5, nada alarmante, y un poco más allá desaparece de golpe. Además, regresar h a 0.2 después del colapso no la recupera si ya bajó del umbral inestable.

## 6. El cuello de botella

Justo después de una silla-nodo, el punto fijo ya no existe, pero la velocidad cerca de donde estaba es muy pequeña. El estado pasa por ahí muy despacio, como si el punto fijo dejara un **fantasma**. Con h = 0.26, una población que empieza en 0.9 tarda unas 27 unidades de tiempo en extinguirse, casi todo ese tiempo cerca de x = 0.5. El tiempo de paso crece como 1/√(h − 1/4): cuanto más cerca de la bifurcación, más lento. Esto hace que los colapsos sean engañosos, porque al principio parece que nada malo pasa.

## 7. Ejemplo en Python sin dependencias

El código recorre valores del parámetro, busca los puntos fijos y marca cada uno con E si es estable o I si es inestable. Al final busca con bisección la pesca más grande con la que la población sobrevive.

```python
def biseccion(f, a, b, tol=1e-12):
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

def puntos_fijos(f, a, b, n=2000):
    raices = []
    h = (b - a) / n
    for i in range(n):
        x0, x1 = a + i * h, a + (i + 1) * h
        if f(x0) == 0:
            raices.append(x0)
        elif f(x0) * f(x1) < 0:
            raices.append(biseccion(f, x0, x1))
    return raices

def derivada(f, x, h=1e-6):
    return (f(x + h) - f(x - h)) / (2 * h)

def diagrama(familia, parametros, a=-3.0013, b=3.0007):
    for r in parametros:
        f = familia(r)
        fila = []
        for p in puntos_fijos(f, a, b):
            marca = "E" if derivada(f, p) < 0 else "I"
            fila.append(f"{round(p, 3) + 0.0:.3f}{marca}")
        print(f"r = {r:5.2f}:", ", ".join(fila) or "sin puntos fijos")

print("Silla-nodo: x' = r + x^2")
diagrama(lambda r: (lambda x: r + x * x), [-1.0, -0.25, 0.25])
# r = -1.00: -1.000E, 1.000I
# r = -0.25: -0.500E, 0.500I
# r =  0.25: sin puntos fijos

print("Tridente: x' = r x - x^3")
diagrama(lambda r: (lambda x: r * x - x**3), [-1.0, 1.0, 4.0])
# r = -1.00: 0.000E
# r =  1.00: -1.000E, 0.000I, 1.000E
# r =  4.00: -2.000E, 0.000I, 2.000E

def pesca(h):
    return lambda x: x * (1 - x) - h

def sobrevive(h, x0=0.9, dt=0.01, t_final=200):
    f = pesca(h)
    x = x0
    for _ in range(int(t_final / dt)):
        x += dt * f(x)
        if x <= 0:
            return False
    return True

a, b = 0.0, 1.0
for _ in range(30):
    m = (a + b) / 2
    if sobrevive(m):
        a = m
    else:
        b = m
print("pesca crítica aprox.", round(a, 3))
# pesca crítica aprox. 0.25
```

La simulación encuentra el mismo umbral que la fórmula. Si aumentas mucho el tiempo de simulación, el valor se acerca todavía más a 0.25; con poco tiempo, el cuello de botella engaña a la simulación y parece que la población sobrevive con un poco más de pesca.

## 8. Ejercicios

1. Para x′ = r − x², encuentra los puntos fijos y su estabilidad. ¿Para qué valores de r existen?
2. Para x′ = rx − x², clasifica los puntos fijos con r = −1 y con r = 1. Explica en qué sentido "intercambian" la estabilidad.
3. En el modelo de pesca, ¿cuál es la población estable con h = 0.16?
4. Si el lago está en su equilibrio con h = 0.2 y una sequía baja la población a 0.25, ¿qué pasa?
5. Usa la función `diagrama` con x′ = r + x − x³ para r = −1, 0 y 1. ¿Cuántos puntos fijos hay en cada caso? ¿En qué valores de r crees que ocurre una silla-nodo?
6. ¿Por qué no se puede detectar un colapso inminente solo mirando que la población "va bien"? Responde con el cuello de botella.

## 9. Respuestas razonadas

1. x\* = ±√r, solo para r ≥ 0. Como f′(x) = −2x, el positivo es estable y el negativo es inestable. Es otra silla-nodo, ahora con los puntos fijos naciendo cuando r crece.
2. Los puntos fijos son 0 y r, y f′(x) = r − 2x. Con r = −1: en 0 la derivada vale −1, estable, y en −1 vale 1, inestable. Con r = 1: en 0 vale 1, inestable, y en 1 vale −1, estable. Los dos puntos fijos se cruzan en r = 0 y cada uno se queda con la estabilidad que tenía el otro.
3. x\* = (1 + √(1 − 0.64))/2 = (1 + 0.6)/2 = 0.8.
4. El umbral inestable con h = 0.2 es 0.276. Si la población baja a 0.25, queda por debajo del umbral y se extingue aunque la pesca no cambie.
5. Con r = −1 y r = 1 hay un solo punto fijo estable, cerca de −1.32 y de 1.32. Con r = 0 hay tres: −1 y 1 estables y 0 inestable. Las silla-nodo ocurren donde el punto inestable choca con uno de los estables. Eso pasa en r = ±2/(3√3) ≈ ±0.385, como puedes comprobar probando valores cercanos. Al variar r de un extremo a otro, el sistema salta de una rama a otra y no regresa por el mismo camino: eso se llama **histéresis**.
6. Antes de la bifurcación, la población estable baja poco, y después de ella, el estado pasa mucho tiempo cerca del fantasma del punto fijo, cambiando muy despacio. En los dos casos las mediciones parecen tranquilas. Por eso la investigación busca **señales tempranas de alerta**, como que el sistema tarde cada vez más en recuperarse de un empujón.

## 10. Conexión con la investigación

Las bifurcaciones son el lenguaje con el que la neurociencia clasifica cómo empieza a disparar una neurona. Si al aumentar la corriente aparece una silla-nodo, la neurona puede disparar a frecuencias tan bajas como se quiera, porque el cuello de botella hace cada espiga lenta. Si aparece una bifurcación de Hopf, que veremos en el módulo 04, la neurona empieza a disparar de golpe con una frecuencia mínima. Esta clasificación viene de Hodgkin en 1948 y está desarrollada en el libro de Izhikevich citado abajo. En ecología y clima, las mismas ideas sirven para estudiar los **puntos de inflexión**, como el colapso de una pesquería o el deshielo de una capa de hielo.

## Recursos para profundizar

**Gratuitos**

- [Steven Strogatz, *Nonlinear Dynamics and Chaos*, clases en video](https://cosmolearning.org/courses/nonlinear-dynamics-chaos/) — las clases sobre la cuenta en un aro giratorio y el brote de insectos tratan bifurcaciones en una dimensión con ejemplos físicos y biológicos (inglés).

**Libros comerciales opcionales**

- Strogatz, *Nonlinear Dynamics and Chaos* — el capítulo 3 trata estas bifurcaciones y el modelo del brote de insectos (inglés).
- Izhikevich, *Dynamical Systems in Neuroscience* — explica cómo las bifurcaciones deciden el tipo de disparo de una neurona (inglés).
