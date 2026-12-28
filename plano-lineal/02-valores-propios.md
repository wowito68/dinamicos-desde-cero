---
title: "02 · Valores y vectores propios"
layout: default
nav_order: 2
permalink: /plano-lineal/valores-propios/
parent: "02 · Sistemas lineales en el plano"
---
# 02 · Valores y vectores propios: las soluciones de un sistema lineal

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** la clase 01 de este módulo; resolver una ecuación de segundo grado; la función exponencial. Ayuda haber visto los números complejos, pero la sección 5 repasa lo necesario.

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

La clase 01 resolvió un solo sistema lineal, el oscilador armónico, adivinando la solución. Esta clase da un método que funciona para todos: buscar primero las soluciones más simples, las que no cambian de dirección y solo crecen o se encogen, y armar con ellas todas las demás. Esas soluciones simples vienen de los **valores y vectores propios** de la matriz del sistema, quizás la idea más usada de todo el álgebra lineal.

Las secciones 1 a 6 presentan el método con tres ejemplos: valores propios reales y distintos, complejos y repetidos. Haz a mano las cuentas de la sección 4 antes de correr el código de la sección 7. La sección 8 es una lectura de Joseph-Louis Lagrange, de su *Mecánica analítica*, donde aparece por primera vez este método para un sistema de cuerpos que oscilan, en traducción propia desde el francés. Las secciones 9 a 12 lo aplican a dos péndulos acoplados, examinan un error famoso de Lagrange y relacionan los valores propios con la estabilidad del equilibrio.

## Qué aprenderás

- Buscar soluciones de la forma e^(λt) v y explicar por qué llevan a la ecuación A v = λ v.
- Calcular los valores propios de una matriz de 2 por 2 con su traza y su determinante.
- Encontrar los vectores propios y escribir la solución general de un sistema lineal.
- Ajustar la solución general a una condición inicial.
- Interpretar valores propios complejos como oscilaciones y su parte real como crecimiento o decaimiento.
- Reconocer el caso de valores propios repetidos y los términos t e^(λt) que pueden aparecer.
- Leer el texto de Lagrange sobre las oscilaciones pequeñas y reconocer en él el método de esta clase.
- Calcular los modos normales de dos péndulos acoplados y el tiempo en que la energía pasa de uno al otro.

## 1. Intuición: soluciones que no cambian de dirección

En un sistema lineal X′ = A X, la velocidad en cada punto es la matriz aplicada a ese punto. En general, la matriz cambia la dirección del vector: el punto (1, 0) puede tener una velocidad que apunta hacia arriba, y entonces la trayectoria se curva. Pero puede haber direcciones especiales en las que la matriz no gira el vector, solo lo estira o lo encoge. Si el estado está en una de esas direcciones, su velocidad apunta en la misma dirección, y el estado se queda para siempre sobre esa recta, alejándose o acercándose al origen.

Esas rectas son la estructura del plano de fase lineal. Si se conocen las dos y cuánto se estira cada una, se conoce todo: cualquier otra trayectoria es una combinación de movimientos a lo largo de ellas. Lagrange lo dijo en 1788 de una manera que se lee en la sección 8: supongamos que las variables guardan entre sí razones constantes.

## 2. La idea: buscar soluciones e^(λt) v

Probemos una solución de la forma X(t) = e^(λt) v, donde v es un vector fijo y λ un número. Su derivada es λ e^(λt) v. Para que cumpla X′ = A X hace falta que

$$
\lambda\, e^{\lambda t} v = A\, e^{\lambda t} v,
$$

y como e^(λt) nunca es cero, que

$$
A v = \lambda v.
$$

Un vector v distinto de cero que cumple esta ecuación es un **vector propio** de A, y el número λ es su **valor propio**. La ecuación dice exactamente lo de la sección 1: aplicar A a v da un múltiplo de v. La solución e^(λt) v se mueve sobre la recta que pasa por el origen en la dirección de v; si λ es positivo se aleja del origen, si es negativo se acerca.

## 3. Cómo calcularlos: la traza y el determinante

La ecuación A v = λ v se puede escribir (A − λI) v = 0, donde I es la matriz identidad. Si la matriz A − λI tuviera inversa, la única solución sería v = 0. Para que haya un vector propio distinto de cero, A − λI no debe tener inversa, es decir, su determinante debe ser cero:

$$
\det \begin{pmatrix} a - \lambda & b \\ c & d - \lambda \end{pmatrix} = (a - \lambda)(d - \lambda) - bc = 0.
$$

Desarrollando,

$$
\lambda^2 - \tau \lambda + \Delta = 0, \qquad \tau = a + d, \quad \Delta = ad - bc.
$$

El número τ es la **traza** de la matriz, la suma de la diagonal, y Δ es su **determinante**. La ecuación se llama **ecuación característica**, y sus dos raíces son los valores propios:

$$
\lambda_{1,2} = \frac{\tau \pm \sqrt{\tau^2 - 4\Delta}}{2}.
$$

De la fórmula salen dos relaciones útiles: la suma de los valores propios es τ y su producto es Δ. Una vez conocido un valor propio λ, el vector propio se encuentra resolviendo (A − λI) v = 0; basta con una de las dos filas, porque la otra es múltiplo de ella. Si b no es cero, el vector (b, λ − a) cumple la primera fila.

Si τ² − 4Δ es positivo, hay dos valores propios reales distintos. Si es negativo, hay dos complejos conjugados. Si es cero, hay uno solo, repetido. Las tres secciones siguientes tratan cada caso.

## 4. Ejemplo a mano: dos valores propios reales

Sea el sistema x′ = x + y, y′ = 4x + y, con matriz de filas (1, 1) y (4, 1). La traza es 2 y el determinante es 1 − 4 = −3. La ecuación característica es λ² − 2λ − 3 = 0, con raíces λ₁ = 3 y λ₂ = −1.

Para λ₁ = 3, la primera fila de A − 3I es (−2, 1), así que el vector propio cumple −2 v₁ + v₂ = 0: por ejemplo, v = (1, 2). Para λ₂ = −1, la primera fila es (2, 1), y un vector propio es (1, −2). Comprobación: A aplicada a (1, 2) da (3, 6), que es 3 veces (1, 2); A aplicada a (1, −2) da (−1, 2), que es −1 veces (1, −2).

Por el principio de superposición de la clase 01, la solución general es

$$
X(t) = c_1\, e^{3t} \begin{pmatrix} 1 \\ 2 \end{pmatrix} + c_2\, e^{-t} \begin{pmatrix} 1 \\ -2 \end{pmatrix}.
$$

Para la condición inicial X(0) = (2, 0) hay que resolver c₁ + c₂ = 2 y 2c₁ − 2c₂ = 0, lo que da c₁ = c₂ = 1. Entonces x(t) = e^(3t) + e^(−t) e y(t) = 2e^(3t) − 2e^(−t). En t = 1, x ≈ 20.45 e y ≈ 39.44.

El dibujo del plano de fase sale de la fórmula. Sobre la recta de dirección (1, −2), las trayectorias se acercan al origen, porque e^(−t) decae. Sobre la recta de dirección (1, 2), se alejan. Cualquier otra trayectoria empieza acercándose por la componente que decae y termina alejándose a lo largo de la recta (1, 2), porque e^(3t) termina dominando. Es una **silla**, el mismo dibujo que el punto de arriba del péndulo de la clase 01.

## 5. Valores propios complejos: oscilaciones

Para el oscilador armónico, la matriz tiene filas (0, 1) y (−ω², 0). Su traza es 0 y su determinante ω², así que la ecuación característica es λ² + ω² = 0, sin raíces reales. Sus raíces son λ = ± iω, donde i es la unidad imaginaria, el número cuyo cuadrado es −1.

Para darle sentido a e^(iωt) se usa la fórmula de Euler:

$$
e^{i\theta} = \cos\theta + i \sin\theta.
$$

Con ella, e^(iωt) = cos ωt + i sen ωt, una combinación de las funciones que oscilan. La solución compleja e^(iωt) v, con v un vector propio complejo, tiene una parte real y una parte imaginaria, y cada una por separado es una solución real del sistema. De ahí salen el coseno y el seno de la clase 01.

El caso general es un valor propio α + iβ con α y β reales. Entonces

$$
e^{(\alpha + i\beta)t} = e^{\alpha t}\bigl(\cos \beta t + i \sin \beta t\bigr).
$$

La parte imaginaria β fija la frecuencia de la oscilación, y la parte real α decide si la amplitud crece o decae: si α es negativa, el estado gira y se acerca al origen en una espiral; si es positiva, se aleja; si es cero, gira en curvas cerradas. Así se lee el oscilador amortiguado de la clase 01. Con x″ + B x′ + 4x = 0, la matriz tiene filas (0, 1) y (−4, −B), traza −B y determinante 4. Con B = 1, los valores propios son −0.5 ± 1.936 i: una espiral que decae como e^(−t/2) y gira con una frecuencia algo menor que 2.

## 6. Valores propios repetidos

Si τ² = 4Δ, hay un solo valor propio, λ = τ / 2, repetido. Pueden pasar dos cosas. Si la matriz es λ veces la identidad, todo vector es propio y la solución es simplemente e^(λt) X(0): todas las trayectorias son rectas que salen del origen o llegan a él. Si no, solo hay una dirección propia, y una solución de la forma e^(λt) v no basta para armar todas. La segunda solución es de la forma

$$
X(t) = e^{\lambda t}\bigl( t\, v + w \bigr),
$$

donde w cumple (A − λI) w = v. El factor t es nuevo: aparece una potencia del tiempo multiplicando a la exponencial. Por ejemplo, con matriz de filas (−1, 1) y (0, −1), la solución con X(0) = (0, 1) es x(t) = t e^(−t), y(t) = e^(−t). La exponencial termina ganando y todo se acerca al origen, pero x primero crece, hasta 0.37 en t = 1, antes de decaer.

El oscilador amortiguado cae en este caso cuando B = 2ω, el **amortiguamiento crítico** de la clase 01: con ω = 2 y B = 4, el valor propio −2 es doble. Es la frontera entre la espiral y el retorno sin oscilación, y es justo la condición que buscan los ingenieros para que un sistema vuelva a su posición lo más rápido posible sin pasarse.

## 7. Ejemplo en Python sin dependencias

El programa calcula los valores y vectores propios del ejemplo de la sección 4, compara la solución exacta con una integración de Runge–Kutta y muestra cómo cambian los valores propios del oscilador amortiguado al aumentar el amortiguamiento. Usa el módulo cmath, que hace raíces cuadradas de números negativos.

```python
import cmath
import math

def valores_propios(a, b, c, d):
    """Raíces de λ² − τλ + Δ = 0 para la matriz de filas (a, b) y (c, d)."""
    tau, delta = a + d, a * d - b * c
    raiz = cmath.sqrt(tau * tau - 4 * delta)
    return (tau + raiz) / 2, (tau - raiz) / 2

def vector_propio(a, b, c, d, lam):
    """Un vector v con (A − λI) v = 0, usando la primera fila si se puede."""
    if abs(b) > 1e-12:
        return (b, lam - a)
    if abs(c) > 1e-12:
        return (lam - d, c)
    return (1, 0) if abs(a - lam) < 1e-12 else (0, 1)

A = (1.0, 1.0, 4.0, 1.0)
l1, l2 = valores_propios(*A)
print(l1.real, l2.real, vector_propio(*A, l1.real), vector_propio(*A, l2.real))
# 3.0 -1.0 (1.0, 2.0) (1.0, -2.0)

def exacta(t):
    """Solución con X(0) = (2, 0): suma de los dos modos con c1 = c2 = 1."""
    return (math.exp(3 * t) + math.exp(-t), 2 * math.exp(3 * t) - 2 * math.exp(-t))

def rk4(a, b, c, d, x, y, h, pasos):
    f = lambda x, y: (a * x + b * y, c * x + d * y)
    for _ in range(pasos):
        k1 = f(x, y)
        k2 = f(x + h / 2 * k1[0], y + h / 2 * k1[1])
        k3 = f(x + h / 2 * k2[0], y + h / 2 * k2[1])
        k4 = f(x + h * k3[0], y + h * k3[1])
        x += h / 6 * (k1[0] + 2 * k2[0] + 2 * k3[0] + k4[0])
        y += h / 6 * (k1[1] + 2 * k2[1] + 2 * k3[1] + k4[1])
    return x, y

xe, ye = exacta(1.0)
xn, yn = rk4(*A, 2.0, 0.0, 0.01, 100)
print(round(xe, 6), round(ye, 6), round(xn, 6), round(yn, 6))
# 20.453416 39.435315 20.453416 39.435314

# Oscilador amortiguado x'' + B x' + 4 x = 0: matriz de filas (0, 1) y (−4, −B).
for B in (0.0, 1.0, 4.0, 5.0):
    l1, l2 = valores_propios(0.0, 1.0, -4.0, -B)
    print(B, complex(round(l1.real, 3), round(l1.imag, 3)), complex(round(l2.real, 3), round(l2.imag, 3)))
# 0.0 2j -2j
# 1.0 (-0.5+1.936j) (-0.5-1.936j)
# 4.0 (-2+0j) (-2+0j)
# 5.0 (-1+0j) (-4+0j)
```

Los vectores propios que da el programa coinciden con los de la sección 4, y la solución exacta y la numérica coinciden en seis cifras en t = 1. La última parte recorre los tres casos de las secciones 5 y 6 sin cambiar de fórmula. Sin amortiguamiento, los valores propios son ±2i: un centro. Con B = 1, son complejos con parte real −0.5: una espiral estable. Con B = 4, el valor propio −2 se repite: el amortiguamiento crítico. Con B = 5, son reales y negativos, −1 y −4: el sistema vuelve al reposo sin oscilar, y lo hace con la lentitud del valor propio más cercano a cero, e^(−t). Con más amortiguamiento el regreso es más lento, no más rápido, porque uno de los valores propios se acerca a cero.

## 8. Lectura: Lagrange, *Mecánica analítica*

**Contexto.** Joseph-Louis Lagrange nació en Turín en 1736 y trabajó en Berlín y luego en París. Su *Mecánica analítica*, publicada en 1788, reescribió la mecánica de Newton sin figuras, solo con cálculo y álgebra; en el aviso inicial Lagrange presume de que en el libro "no se encontrará ninguna figura". La sección sexta de la segunda parte trata un problema que había ocupado a Daniel Bernoulli, a Euler y al propio Lagrange durante décadas: cómo oscila un sistema de muchos cuerpos unidos entre sí, como una cuerda cargada de pesos, cuando se lo aparta un poco de su equilibrio. Los fragmentos son de la segunda edición, de 1811, que Lagrange revisó poco antes de morir. Las letras ξ, ψ, φ son los pequeños desplazamientos de las distintas partes del sistema.

> Las ecuaciones diferenciales del movimiento de un sistema cualquiera de cuerpos son siempre integrables en el caso en que los cuerpos solo se apartan muy poco de sus puntos de equilibrio; y entonces se pueden determinar las leyes de las oscilaciones de todo el sistema. […]
>
> [Esas ecuaciones,] siendo de forma lineal con coeficientes constantes, pueden integrarse rigurosa y generalmente por los métodos conocidos. Se puede suponer primero que las variables, en este tipo de ecuaciones, guardan entre sí razones constantes; es decir, que se tenga ψ = fξ, φ = gξ, etcétera. […] El número de estas ecuaciones es, como se ve, igual al de las incógnitas f, g, etc., k; por consiguiente, ellas determinan exactamente esas incógnitas. […]
>
> Como la solución anterior se funda en la suposición de que las variables ξ, ψ, φ, etc., sean muy pequeñas, es necesario, para que sea legítima, que esa suposición tenga lugar en efecto; lo cual exige que las raíces k′, k″, etc., sean todas reales, positivas y desiguales, a fin de que el tiempo t, que crece al infinito, quede siempre encerrado bajo los signos de seno o coseno. Si algunas de esas raíces se volvieran negativas o imaginarias, introducirían en los senos o cosenos correspondientes exponenciales reales; y si se volvieran simplemente iguales, introducirían potencias algebraicas del arco. […]
>
> En este caso, el estado de equilibrio del que se ha apartado el sistema será estable, puesto que el sistema volverá a él, o tenderá siempre a volver a él por oscilaciones muy pequeñas; al menos no podrá jamás apartarse de él sino muy poco. […] Al contrario, en el caso del máximo, […] el equilibrio no podrá ser estable, pues apartándose de él el sistema por poco que sea, se alejará de él cada vez más.
>
> — Joseph-Louis Lagrange, *Mécanique analytique*, nueva edición, tomo I, París, 1811, segunda parte, sección VI, pp. 347, 353, 360 y 362–363 (traducción propia desde el francés)

**Preguntas guía.**

1. "Se puede suponer que las variables guardan entre sí razones constantes." ¿Qué tiene que ver esa suposición con la idea de vector propio de la sección 2? ¿Qué papel juegan f, g en la suposición de Lagrange?
2. Lagrange escribe las soluciones con sen(t √k + ε). ¿Qué relación hay entre su número k y el valor propio λ de esta clase? Piensa en el oscilador, donde k = ω².
3. Según Lagrange, si una raíz k es negativa aparecen "exponenciales reales". Compruébalo con la ecuación ξ″ + k ξ = 0 y k = −1.
4. ¿Qué quiere decir que el tiempo "quede encerrado bajo los signos de seno o coseno"? ¿Por qué eso garantiza que las oscilaciones sigan siendo pequeñas?
5. Lagrange dice que raíces iguales introducirían "potencias algebraicas del arco", es decir, términos como t sen t. Compáralo con la sección 6. ¿Es siempre cierto?

**Comentario.** El método de esta clase está entero en el texto de Lagrange, con otras palabras. Su suposición de que las variables guardan "razones constantes", ψ = f ξ, φ = g ξ, es la búsqueda de un vector propio: el vector (1, f, g, …) fija la forma del movimiento, y todas las partes del sistema se mueven juntas, en la misma proporción. Al sustituir esa forma en las ecuaciones, cada una se reduce a ξ″ + k ξ = 0, y la condición de que todas den el mismo k es la ecuación característica, que en la época se llamaba **ecuación secular**, porque Lagrange y Laplace la habían usado para calcular las variaciones lentas, seculares, de las órbitas de los planetas. Sus raíces k son los cuadrados de las frecuencias: para un sistema que oscila, λ = ± i √k.

La condición de estabilidad que pide Lagrange se lee con los valores propios. Si k es positivo, λ es imaginario puro y el movimiento es un seno. Si k es negativo, λ es real, uno positivo y otro negativo, y aparece una exponencial que crece: es la silla de la sección 4. Lagrange ve además la conexión con la energía: si la energía potencial tiene un mínimo en el equilibrio, todas las raíces son positivas y el equilibrio es estable; si tiene un máximo, el sistema se aleja. Es el llamado teorema de Lagrange y Dirichlet, porque la demostración de Lagrange tenía huecos que Peter Gustav Lejeune Dirichlet cerró en 1846.

La última frase del tercer fragmento contiene un error, y uno instructivo. Lagrange afirma que si dos raíces son iguales aparecen términos como t sen t, que crecen sin límite. Para matrices cualesquiera puede pasar, como muestra la sección 6. Pero para los sistemas que Lagrange estudiaba, con energías cinética y potencial cuadráticas, no pasa nunca. Dos péndulos idénticos sin acoplar tienen raíces iguales y oscilan con toda tranquilidad. Laplace repitió el error, y no fue corregido hasta 1858, cuando Karl Weierstrass demostró que en esos sistemas las raíces iguales no producen términos que crezcan. La sección 10 explica por qué.

## 9. Modos normales: dos péndulos acoplados

Dos péndulos iguales, con frecuencia ω₀, unidos por un resorte débil de constante κ, cumplen

$$
x_1'' = -\omega_0^2 x_1 + \kappa (x_2 - x_1), \qquad x_2'' = -\omega_0^2 x_2 + \kappa (x_1 - x_2).
$$

Siguiendo a Lagrange, busquemos movimientos en los que los dos guarden una razón constante, x₂ = f x₁. Sumando y restando las dos ecuaciones se ven dos soluciones. Si los dos péndulos se mueven juntos, x₁ = x₂, el resorte no se estira y cada uno oscila con su frecuencia propia ω₀. Si se mueven en contra, x₁ = −x₂, el resorte tira el doble y la frecuencia es √(ω₀² + 2κ), un poco mayor. Estos dos movimientos son los **modos normales** del sistema, con vectores propios (1, 1) y (1, −1).

Cualquier otro movimiento es una suma de los dos modos. Si se suelta solo el primer péndulo, el estado inicial (1, 0) es la mitad de (1, 1) más la mitad de (1, −1). Los dos modos empiezan en fase, pero como sus frecuencias son un poco distintas, se van desfasando. Al cabo de un tiempo π / (ω₂ − ω₁) están en oposición, y la suma deja quieto al primer péndulo y con toda la amplitud al segundo. Luego el proceso se invierte. La energía va y viene entre los dos péndulos: es el fenómeno de los **batidos**, que cualquiera puede ver con dos péndulos colgados de una misma cuerda floja. Huygens notó en 1665 que dos relojes de péndulo colgados de la misma viga terminaban oscilando en sincronía; era una versión de este acoplamiento, con amortiguamiento.

El código siguiente, independiente del de la sección 7, simula dos péndulos con ω₀ = 1 y κ = 0.05.

```python
import math

W0, K = 1.0, 0.05   # frecuencia de cada péndulo y fuerza del resorte que los une

w_fase = W0
w_contra = math.sqrt(W0 * W0 + 2 * K)
print(round(w_fase, 4), round(w_contra, 4), round(math.pi / (w_contra - w_fase), 1))
# 1.0 1.0488 64.4

def aceleraciones(x1, x2):
    return (-W0 * W0 * x1 + K * (x2 - x1), -W0 * W0 * x2 + K * (x1 - x2))

def energia(x, v):
    return 0.5 * v * v + 0.5 * W0 * W0 * x * x

# Se suelta solo el primer péndulo, desde x1 = 1, con el segundo en reposo.
x1, x2, v1, v2 = 1.0, 0.0, 0.0, 0.0
h, t = 0.01, 0.0
mejor_t, mejor_frac = 0.0, 0.0
while t < 80.0:
    a1, a2 = aceleraciones(x1, x2)
    v1 += h / 2 * a1
    v2 += h / 2 * a2
    x1 += h * v1
    x2 += h * v2
    a1, a2 = aceleraciones(x1, x2)
    v1 += h / 2 * a1
    v2 += h / 2 * a2
    t += h
    e1, e2 = energia(x1, v1), energia(x2, v2)
    if e2 / (e1 + e2) > mejor_frac:
        mejor_t, mejor_frac = t, e2 / (e1 + e2)
print(round(mejor_t, 1), round(mejor_frac, 4))
# 63.5 0.9998

# Si se sueltan los dos juntos, o en contra, cada modo se queda solo.
for x1, x2 in ((1.0, 1.0), (1.0, -1.0)):
    v1 = v2 = 0.0
    t = 0.0
    cruces = []
    signo = x1 > 0
    while len(cruces) < 3:
        a1, a2 = aceleraciones(x1, x2)
        v1 += h / 2 * a1
        v2 += h / 2 * a2
        x1 += h * v1
        x2 += h * v2
        a1, a2 = aceleraciones(x1, x2)
        v1 += h / 2 * a1
        v2 += h / 2 * a2
        t += h
        if (x1 > 0) != signo:
            signo = x1 > 0
            cruces.append(t)
    print(round(2 * math.pi / (cruces[2] - cruces[0]), 3), round(x1 / x2, 3))
# 1.001 1.0
# 1.049 -1.0
```

Las frecuencias de los modos son 1 y 1.0488, y la fórmula predice que la energía pasa por completo al segundo péndulo en un tiempo de 64.4. La simulación encuentra que el segundo péndulo llega al 99.98 % de la energía hacia t = 63.5; la pequeña diferencia viene de que una parte de la energía está en el resorte. Soltando los dos péndulos juntos o en contra, el movimiento se queda en un solo modo, con la frecuencia y la razón x₁ / x₂ que predicen los vectores propios, 1 y −1.

## 10. El error de Lagrange: raíces iguales sin términos que crecen

¿Por qué dos péndulos idénticos sin resorte, con raíces iguales, no producen términos t sen t? Porque su matriz tiene dos vectores propios independientes para la misma raíz: cada péndulo oscila por su cuenta, y cualquier combinación de los dos también es un modo. El término t aparece solo cuando falta un vector propio, como en el ejemplo de la sección 6, cuya matriz, de filas (−1, 1) y (0, −1), tiene un único vector propio, (1, 0).

Lo que demostró Weierstrass es que en los sistemas mecánicos de Lagrange nunca faltan vectores propios. La razón es una propiedad de simetría: la energía potencial cuadrática se escribe con una matriz simétrica, y la energía cinética con otra que además es positiva. Para ese tipo de problemas, Augustin Cauchy había probado en 1829 que las raíces son siempre reales, y Weierstrass probó que siempre hay tantos vectores propios independientes como variables, aunque haya raíces repetidas. El teorema que hoy se enseña con el nombre de **teorema espectral**, que toda matriz simétrica real tiene valores propios reales y una base de vectores propios perpendiculares, es el heredero de esos trabajos.

La lección práctica va más allá de la historia. La multiplicidad de un valor propio, por sí sola, no decide si aparecen términos que crecen; lo decide el número de vectores propios. En la ingeniería de vibraciones, las estructuras simétricas tienen a menudo frecuencias repetidas, por ejemplo una torre cuadrada que oscila igual de este a oeste que de norte a sur, y eso no las vuelve inestables.

## 11. Cambiar de coordenadas: desacoplar el sistema

Hay otra manera de ver lo que hacen los vectores propios. Si v₁ y v₂ son dos vectores propios independientes, se puede escribir cualquier estado como X = y₁ v₁ + y₂ v₂, con coordenadas nuevas y₁ e y₂. En esas coordenadas, el sistema X′ = A X se convierte en

$$
y_1' = \lambda_1 y_1, \qquad y_2' = \lambda_2 y_2,
$$

dos ecuaciones que no se mezclan: cada coordenada nueva es un flujo en la recta del módulo 01, con solución yᵢ(t) = yᵢ(0) e^(λᵢ t). Escribir el sistema así se llama **diagonalizar** la matriz, porque en la base de vectores propios A se convierte en una matriz que solo tiene números en la diagonal, los valores propios.

En el ejemplo de los péndulos, las coordenadas nuevas son la semisuma y la semidiferencia de los dos ángulos. En el de la sección 4, son las componentes del estado en las direcciones (1, 2) y (1, −2). Cuando la matriz no se puede diagonalizar, por falta de vectores propios, lo más cerca que se llega es la llamada forma de Jordan, con un 1 fuera de la diagonal, que es justo la matriz del ejemplo de la sección 6.

## 12. Valores propios y estabilidad

Juntando los casos de esta clase sale una regla simple. El origen de X′ = A X es **estable**, en el sentido de que toda trayectoria se acerca a él, si y solo si los dos valores propios tienen parte real negativa. Si alguno tiene parte real positiva, hay trayectorias que se alejan, y el origen es **inestable**. Si las partes reales son cero, como en el oscilador sin amortiguamiento, las trayectorias ni se acercan ni se alejan.

Con la traza y el determinante la regla se puede aplicar sin calcular los valores propios. Como la suma de los valores propios es τ y su producto es Δ, los dos tienen parte real negativa exactamente cuando τ < 0 y Δ > 0. El oscilador amortiguado, con τ = −B y Δ = ω², es estable para cualquier B positivo. El ejemplo de la sección 4, con Δ = −3, es inestable, porque un producto negativo exige un valor propio de cada signo. La clase 03 convierte esta observación en un mapa completo, el plano de la traza y el determinante, en el que cada punto es un tipo de comportamiento.

Esta regla es el fundamento de la **estabilidad lineal**, que se usa para todo sistema no lineal cerca de un punto fijo: se calcula la matriz de las derivadas en ese punto, se miran sus valores propios y se decide. Es lo que hizo Lagrange con su sistema de cuerpos y lo que hizo la clase 01 del módulo 01 con la derivada f′(x\*) en una dimensión, donde la matriz es un solo número y su único valor propio es ella misma.

## 13. Ejercicios

1. Calcula los valores y vectores propios de la matriz de filas (2, 0) y (0, −1). Dibuja el plano de fase.
2. Para la matriz de filas (4, 1) y (2, 3), calcula la traza, el determinante, los valores propios y un vector propio para cada uno.
3. Con la matriz del ejercicio 2, encuentra la solución de X′ = A X con X(0) = (1, 2).
4. Calcula los valores propios de la matriz de filas (0, −2) y (2, 0). ¿Cómo son las trayectorias?
5. Para la matriz de filas (−1, 3) y (−3, −1), calcula los valores propios. ¿Cuánto tarda la amplitud en reducirse a la mitad y cuál es el periodo de la rotación?
6. Demuestra a partir de la fórmula de la sección 3 que λ₁ + λ₂ = τ y λ₁ λ₂ = Δ.
7. Para x″ + B x′ + 9x = 0, ¿con qué valor de B se tiene el amortiguamiento crítico? Calcula los valores propios con B = 3.
8. Cambia el segundo programa para que κ = 0.2. ¿Cuáles son las frecuencias de los modos y cuánto tarda la energía en pasar de un péndulo al otro?
9. Comprueba que x(t) = t e^(−t), y(t) = e^(−t) cumple el sistema de la sección 6. ¿En qué momento alcanza x su valor máximo?
10. Un sistema mecánico cumple ξ″ = −ξ y ψ″ = ψ. Según el criterio de Lagrange, ¿es estable su equilibrio? ¿Qué forma tiene la energía potencial cerca del equilibrio?

## 14. Respuestas razonadas

1. La matriz ya es diagonal: los valores propios son 2 y −1, con vectores propios (1, 0) y (0, 1). Sobre el eje x las trayectorias se alejan del origen, sobre el eje y se acercan, y las demás son curvas con forma de hipérbola: una silla.
2. τ = 7 y Δ = 12 − 2 = 10, así que λ² − 7λ + 10 = 0 da λ = 5 y λ = 2. Para λ = 5, la primera fila de A − 5I es (−1, 1), y un vector propio es (1, 1). Para λ = 2, la primera fila es (2, 1), y un vector propio es (1, −2).
3. Hay que resolver c₁ (1, 1) + c₂ (1, −2) = (1, 2): c₁ + c₂ = 1 y c₁ − 2c₂ = 2, de donde c₂ = −1/3 y c₁ = 4/3. La solución es X(t) = (4/3) e^(5t) (1, 1) − (1/3) e^(2t) (1, −2).
4. τ = 0 y Δ = 4, así que λ = ± 2i. Las trayectorias son circunferencias recorridas con frecuencia 2: un centro. Aquí giran en sentido contrario al de las manecillas del reloj, porque en (1, 0) la velocidad es (0, 2).
5. τ = −2 y Δ = 1 + 9 = 10, así que λ = −1 ± 3i. La amplitud decae como e^(−t) y se reduce a la mitad en ln 2 ≈ 0.69. El periodo de la rotación es 2π / 3 ≈ 2.09.
6. Sumando las dos raíces, las raíces cuadradas se cancelan y queda 2τ / 2 = τ. Multiplicándolas, (τ² − (τ² − 4Δ)) / 4 = Δ.
7. El amortiguamiento crítico es B = 2ω = 6. Con B = 3, la ecuación característica es λ² + 3λ + 9 = 0, con raíces −1.5 ± √(9 − 2.25) i ≈ −1.5 ± 2.598 i.
8. Las frecuencias son 1 y √1.4 ≈ 1.183, y el tiempo de transferencia es π / 0.183 ≈ 17.1, casi cuatro veces menos que con κ = 0.05. Con un resorte más fuerte la energía va y viene más rápido.
9. x′ = e^(−t) − t e^(−t) = −x + y, y′ = −e^(−t) = −y, que es lo que pide la matriz. La derivada de x se anula cuando 1 − t = 0, así que el máximo es en t = 1, con x = e^(−1) ≈ 0.37.
10. Las raíces son k = 1 para ξ y k = −1 para ψ. Como una es negativa, ψ contiene una exponencial real e^t y el equilibrio es inestable. La energía potencial es (ξ² − ψ²) / 2, con un mínimo en la dirección de ξ y un máximo en la de ψ: el equilibrio está en un punto de silla de la energía, y Lagrange exige un mínimo en todas las direcciones.

## 15. Conexión con la investigación

Pocas ideas matemáticas tienen tantas aplicaciones como los valores propios. La palabra misma, del alemán "Eigenwert", la popularizó David Hilbert a comienzos del siglo XX en su teoría de las ecuaciones integrales, que pocos años después resultó ser el lenguaje de la mecánica cuántica: los niveles de energía de un átomo son los valores propios de un operador. En el análisis de datos, el análisis de componentes principales busca los vectores propios de una matriz de covarianzas, y el algoritmo con el que Google ordenaba las páginas web en sus inicios, PageRank, calcula un vector propio de una matriz gigantesca que describe los enlaces entre páginas.

En dinámica, los valores propios son la herramienta para decidir la estabilidad de cualquier equilibrio, desde un puente hasta una red de neuronas. Las redes neuronales recurrentes, tanto las del cerebro como las artificiales, se estudian mirando los valores propios de su matriz de conexiones: si alguno tiene parte real positiva, la actividad explota, y si todos son muy negativos, la red olvida enseguida. Calcular valores propios de matrices enormes de manera rápida y precisa es un problema central del cálculo numérico, resuelto en buena parte por el algoritmo QR, propuesto de manera independiente por John Francis y Vera Kublanovskaya alrededor de 1961.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Lagrange, *Mécanique analytique*, tomo I, 1811, en Internet Archive](https://archive.org/details/mcaniqueanalyt01lagr/) — la sección VI de la segunda parte, sobre las oscilaciones muy pequeñas, empieza en la página 347 (francés).

**Gratuitos**

- [MIT OpenCourseWare, 18.03 Differential Equations](https://ocw.mit.edu/courses/18-03-differential-equations-spring-2010/) — las clases sobre sistemas lineales de primer orden resuelven sistemas con valores y vectores propios, incluidos los casos complejo y repetido (inglés).
- [Steven Strogatz, *Nonlinear Dynamics and Chaos*, clases en video](https://cosmolearning.org/courses/nonlinear-dynamics-chaos/) — la clase sobre sistemas lineales del plano usa el mismo método de esta clase (inglés).

**Libro comercial opcional**

- Strogatz, *Nonlinear Dynamics and Chaos* — el capítulo 5 desarrolla los valores propios de sistemas de 2 por 2 con muchos ejemplos y ejercicios (inglés).
