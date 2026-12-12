---
title: "04 · Mapas iterados y caos"
layout: default
nav_order: 4
permalink: /una-dimension/mapas-iterados/
parent: "01 · Dinámica en una dimensión"
---
# 04 · Mapas iterados: el mapa logístico, la duplicación de periodo y el caos

**Duración sugerida:** 100–120 minutos.

**Requisitos previos:** clases 01 y 03; logaritmos.

**Herramientas:** calculadora; Python recomendado.

## Qué aprenderás

- Explicar la diferencia entre un flujo, con tiempo continuo, y un mapa, con tiempo a saltos.
- Encontrar los puntos fijos de un mapa y decidir su estabilidad con la derivada.
- Seguir la duplicación de periodo del mapa logístico al subir el parámetro.
- Definir el caos como sensibilidad a las condiciones iniciales y medirlo con el exponente de Lyapunov.
- Explicar por qué un mapa en una dimensión puede ser caótico y un flujo en una dimensión no.

## 1. Intuición: el tiempo a saltos

Muchas cantidades se miden una vez por ciclo: el número de insectos de cada verano, el saldo de una cuenta cada mes, el voltaje de una neurona cada vez que recibe un pulso. Para ellas, la regla natural no dice cuánto cambia el estado en cada instante, sino cuál es el siguiente valor a partir del actual:

$$
x_{n+1} = g(x_n).
$$

Eso se llama **mapa iterado**. Parece lo mismo que un flujo, pero hay una diferencia de fondo: en un salto el estado puede pasar por encima de otros valores. Esa libertad, que un flujo en la recta no tiene, permite oscilaciones y caos con una sola variable.

## 2. El mapa logístico

El ejemplo más estudiado es

$$
x_{n+1} = r\, x_n (1 - x_n),
$$

con x entre 0 y 1 y r entre 0 y 4. Es un modelo de población con generaciones separadas: si x es pequeña, la población se multiplica por r; si es grande, la competencia la frena.

Ejemplo a mano con r = 2 y el valor inicial 0.2: los siguientes valores son 0.32, 0.4352, 0.4916 y 0.4999. La población se acerca a 0.5.

## 3. Puntos fijos y estabilidad en un mapa

Un punto fijo de un mapa cumple g(x\*) = x\*: el siguiente valor es el mismo. Para el mapa logístico, r x (1 − x) = x da x\* = 0 y x\* = 1 − 1/r.

La estabilidad se decide otra vez con la derivada, pero el criterio cambia. Si y es la distancia al punto fijo, cada salto la multiplica aproximadamente por g′(x\*):

$$
y_{n+1} \approx g'(x^*)\, y_n.
$$

Así que el punto fijo es estable si el valor absoluto de g′(x\*) es menor que 1, e inestable si es mayor que 1. Si g′(x\*) es negativa, el estado se acerca alternando de un lado al otro.

Para el mapa logístico, g′(x) = r(1 − 2x), y en x\* = 1 − 1/r da g′ = 2 − r. Ese punto fijo es estable para 1 < r < 3. Con r = 2, g′ = 0 y la convergencia es muy rápida, como en el ejemplo a mano.

## 4. Duplicación de periodo

En r = 3 la derivada pasa por −1 y el punto fijo se vuelve inestable. No aparece otro punto fijo: aparece un **ciclo de periodo 2**, en el que la población alterna entre un valor alto y uno bajo. Con r = 3.2, el ciclo alterna entre 0.513 y 0.7995.

Al subir r, el ciclo de periodo 2 se vuelve inestable en r = 1 + √6 ≈ 3.449 y nace uno de periodo 4. Luego viene uno de periodo 8, de 16, y así sigue, cada vez en intervalos más cortos de r. Las distancias entre duplicaciones se reducen por un factor que tiende a

$$
\delta \approx 4.669,
$$

la **constante de Feigenbaum**. Lo sorprendente es que el mismo número aparece en casi cualquier mapa con una sola joroba, y también en experimentos con fluidos y circuitos. Las duplicaciones se acumulan en r ≈ 3.5699; a partir de ahí, para la mayoría de los valores de r, el sistema ya no se repite.

## 5. Caos y el exponente de Lyapunov

Un sistema es **caótico** si, siendo determinista, dos estados iniciales casi iguales se separan exponencialmente rápido. Con r = 4, dos poblaciones que difieren en 10⁻¹⁰ difieren en una cantidad del orden de 1 después de unas 40 generaciones. Ningún error de medición, por pequeño que sea, permite predecir a largo plazo.

El **exponente de Lyapunov** mide esa rapidez: es el promedio, a lo largo de la órbita, del logaritmo de cuánto estira el mapa:

$$
\lambda = \lim_{N \to \infty} \frac{1}{N} \sum_{n=0}^{N-1} \ln \lvert g'(x_n) \rvert.
$$

Si λ < 0, las distancias se encogen y la órbita termina en un punto fijo o un ciclo. Si λ > 0, las distancias crecen como e^(λn) y hay caos. Para r = 4 se sabe que λ = ln 2 ≈ 0.693: en promedio, cada generación duplica el error.

## 6. Ejemplo en Python sin dependencias

```python
import math

def logistico(r, x):
    return r * x * (1 - x)

def atractor(r, x0=0.2, transitorio=1000, muestras=64):
    """Descarta el transitorio y devuelve los valores que se repiten."""
    x = x0
    for _ in range(transitorio):
        x = logistico(r, x)
    valores = set()
    for _ in range(muestras):
        x = logistico(r, x)
        valores.add(round(x, 4))
    return sorted(valores)

for r in [2.8, 3.2, 3.5, 3.9]:
    v = atractor(r)
    if len(v) <= 8:
        print(r, "periodo", len(v), v)
    else:
        print(r, "sin periodo corto:", len(v), "valores distintos")
# 2.8 periodo 1 [0.6429]
# 3.2 periodo 2 [0.513, 0.7995]
# 3.5 periodo 4 [0.3828, 0.5009, 0.8269, 0.875]
# 3.9 sin periodo corto: 64 valores distintos

def lyapunov(r, x0=0.2, transitorio=1000, n=100000):
    x = x0
    for _ in range(transitorio):
        x = logistico(r, x)
    suma = 0.0
    for _ in range(n):
        suma += math.log(abs(r * (1 - 2 * x)))
        x = logistico(r, x)
    return suma / n

for r in [2.8, 3.2, 3.5, 3.9, 4.0]:
    print(r, round(lyapunov(r), 3))
# 2.8 -0.223
# 3.2 -0.916
# 3.5 -0.873
# 3.9 0.498
# 4.0 0.693

# Sensibilidad: dos poblaciones que empiezan a 1e-10 de distancia.
a, b = 0.3, 0.3 + 1e-10
for n in range(1, 61):
    a, b = logistico(4.0, a), logistico(4.0, b)
    if n % 10 == 0:
        print(n, f"{abs(a - b):.1e}")
# 10 4.6e-08
# 20 5.4e-05
# 30 3.8e-02
# 40 5.5e-01
# 50 1.7e-02
# 60 1.4e-01
```

Con r = 2.8, el exponente vale ln 0.8 = −0.223, porque la órbita se queda en el punto fijo y ahí la derivada vale 2 − 2.8 = −0.8. Con r = 4, el resultado coincide con ln 2. En la sensibilidad, la diferencia crece unas mil veces cada diez generaciones, como predice 2¹⁰ ≈ 1000, hasta que alcanza el tamaño del intervalo y ya no puede crecer más: a partir de ahí sube y baja sin orden.

## 7. Ejercicios

1. Con r = 2.5 y valor inicial 0.5, calcula a mano los tres siguientes valores del mapa logístico. ¿A qué punto fijo se acercan?
2. ¿Para qué valores de r es estable el punto fijo x\* = 0? Usa g′(0).
3. Con r = 2.8, la derivada en el punto fijo es −0.8. ¿Cómo se acerca el estado: de un solo lado o alternando?
4. Comprueba con el código que con r = 3.2 los dos valores del ciclo cumplen que cada uno lleva al otro.
5. Cambia el código para calcular el exponente de Lyapunov con r = 3.83. ¿Qué tipo de comportamiento encuentras? Usa también `atractor`.
6. Si un sistema tiene λ = 0.5 y mides el estado inicial con un error de 10⁻⁶, ¿cuántos pasos puedes predecir antes de que el error llegue a 0.1?
7. Explica con tus palabras por qué un mapa en una dimensión puede tener un ciclo de periodo 2 y un flujo x′ = f(x) no.

## 8. Respuestas razonadas

1. 2.5 · 0.5 · 0.5 = 0.625; luego 2.5 · 0.625 · 0.375 = 0.5859; luego 2.5 · 0.5859 · 0.4141 = 0.6065. Se acercan a x\* = 1 − 1/2.5 = 0.6, alternando por arriba y por abajo, porque g′ = 2 − 2.5 = −0.5 es negativa.
2. g′(0) = r, así que 0 es estable para r < 1: si cada individuo deja menos de un descendiente, la población se extingue.
3. Alternando: cada paso multiplica la distancia por −0.8, así que el signo cambia en cada salto mientras la distancia se reduce un 20 %.
4. logistico(3.2, 0.513) ≈ 0.7995 y logistico(3.2, 0.7995) ≈ 0.513, salvo el redondeo a cuatro cifras.
5. El exponente sale negativo y `atractor` encuentra un ciclo de periodo 3. Es una **ventana periódica**: dentro de la zona caótica hay intervalos de r con ciclos estables. La de periodo 3 es la más ancha.
6. El error crece como 10⁻⁶ · e^(0.5n). Llega a 0.1 cuando e^(0.5n) = 10⁵, es decir n = 2 ln(10⁵) ≈ 23 pasos. Mejorar la medición mil veces solo agrega unos 14 pasos más: en un sistema caótico, el horizonte de predicción crece con el logaritmo de la precisión.
7. Un ciclo de periodo 2 salta de un valor a otro y regresa. En un mapa eso es posible porque el salto no recorre los valores intermedios. En un flujo, el estado tendría que recorrer el camino de ida y luego el de regreso por los mismos valores, con velocidades de signo contrario en el mismo punto, y la clase 01 mostró que eso es imposible.

## 9. Conexión con la investigación

Robert May popularizó el mapa logístico en 1976 en un artículo de *Nature* que pedía enseñarlo en las clases de introducción, justamente porque reglas tan simples producen comportamientos tan complicados. En neurociencia, los mapas aparecen cuando se estudia una neurona que recibe pulsos periódicos: la fase de cada espiga respecto al pulso define un mapa de una fase a la siguiente, y en experimentos con células cardiacas y neuronas se han observado duplicaciones de periodo y caos. El exponente de Lyapunov también se usa para medir si una red neuronal artificial o biológica está en un régimen ordenado, caótico o en el borde entre los dos. El módulo 05 retoma el caos en sistemas continuos con tres variables, como el de Lorenz.

## Recursos para profundizar

**Gratuitos**

- [Steven Strogatz, *Nonlinear Dynamics and Chaos*, clases en video](https://cosmolearning.org/courses/nonlinear-dynamics-chaos/) — las clases sobre mapas en una dimensión y los aspectos universales de la duplicación de periodo tratan este tema con detalle (inglés).
- [Complexity Explorer, *Introduction to Dynamical Systems and Chaos*](https://www.complexityexplorer.org/courses/98-introduction-to-dynamical-systems-and-chaos/materials) — curso introductorio con videos sobre mapas iterados, bifurcaciones y caos (inglés).

**Libro comercial opcional**

- Strogatz, *Nonlinear Dynamics and Chaos* — el capítulo 10 trata los mapas en una dimensión, el mapa logístico y la constante de Feigenbaum (inglés).
