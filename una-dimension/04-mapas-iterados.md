---
title: "04 · Mapas iterados y caos"
layout: default
nav_order: 4
permalink: /una-dimension/mapas-iterados/
parent: "01 · Dinámica en una dimensión"
---
# 04 · Mapas iterados: el mapa logístico, la duplicación de periodo y el caos

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 6 y la segunda la lectura y las secciones 8 a 10.

**Requisitos previos:** clases 01 y 03; logaritmos.

**Herramientas:** calculadora; Python recomendado.

## Cómo leer esta clase

Las secciones 1 a 6 presentan los mapas iterados, el mapa logístico, la duplicación de periodo y el caos. Itera a mano el mapa en los ejemplos antes de correr el código, y dibuja el diagrama de telaraña de la sección 2 con lápiz: es la mejor manera de ver lo que hace un mapa. La sección 7 es una lectura de Henri Poincaré, quien en 1908 explicó con ejemplos sencillos por qué un sistema determinista puede ser impredecible. Las secciones 8 a 10 profundizan: la solución exacta del mapa logístico con r = 4, el teorema de que el periodo 3 implica caos y el cálculo del horizonte de predicción. Al final hay diez ejercicios con respuestas razonadas. Esta clase cierra el módulo 01.

## Qué aprenderás

- Explicar la diferencia entre un flujo, con tiempo continuo, y un mapa, con tiempo a saltos.
- Encontrar los puntos fijos de un mapa y decidir su estabilidad con la derivada.
- Seguir la duplicación de periodo del mapa logístico al subir el parámetro.
- Definir el caos como sensibilidad a las condiciones iniciales y medirlo con el exponente de Lyapunov.
- Explicar por qué un mapa en una dimensión puede ser caótico y un flujo en una dimensión no.
- Dibujar e interpretar un diagrama de telaraña.
- Calcular un ciclo de periodo 2 y decidir su estabilidad con la regla de la cadena.
- Resolver exactamente el mapa logístico con r = 4 y explicar el caos como pérdida de dígitos.
- Explicar el teorema "periodo tres implica caos" y la intermitencia cerca de una ventana periódica.
- Estimar el horizonte de predicción de un sistema caótico a partir de su exponente de Lyapunov.
- Leer el capítulo de Poincaré sobre el azar y distinguir el crecimiento lineal del error del crecimiento exponencial.

## 1. Intuición: el tiempo a saltos

Muchas cantidades se miden una vez por ciclo: el número de insectos de cada verano, el saldo de una cuenta cada mes, el voltaje de una neurona cada vez que recibe un pulso. Para ellas, la regla natural no dice cuánto cambia el estado en cada instante, sino cuál es el siguiente valor a partir del actual:

$$
x_{n+1} = g(x_n).
$$

Eso se llama **mapa iterado**. Parece lo mismo que un flujo, pero hay una diferencia de fondo: en un salto el estado puede pasar por encima de otros valores. Esa libertad, que un flujo en la recta no tiene, permite oscilaciones y caos con una sola variable.

Ya conoces un mapa, aunque no lo llamaste así. El método de Euler de la clase 02, xₙ₊₁ = xₙ + Δt f(xₙ), es un mapa con g(x) = x + Δt f(x). Cuando en esa clase el paso era demasiado grande y la simulación de x′ = −10x oscilaba cambiando de signo, lo que pasaba es que el mapa de Euler tenía un comportamiento que el flujo original no puede tener. Esta clase estudia los mapas por derecho propio, no como aproximaciones de un flujo, y muestra que ese comportamiento puede ser mucho más rico que una oscilación.

## 2. El mapa logístico

El ejemplo más estudiado es

$$
x_{n+1} = r\, x_n (1 - x_n),
$$

con x entre 0 y 1 y r entre 0 y 4. Es un modelo de población con generaciones separadas: si x es pequeña, la población se multiplica por r; si es grande, la competencia la frena.

Ejemplo a mano con r = 2 y el valor inicial 0.2: los siguientes valores son 0.32, 0.4352, 0.4916 y 0.4999. La población se acerca a 0.5.

Hay una manera gráfica de iterar un mapa, el **diagrama de telaraña**. Dibuja la curva y = g(x), que para el mapa logístico es una parábola invertida con su máximo r/4 en x = 1/2, y la diagonal y = x. Empieza en el punto x₀ del eje horizontal y sube verticalmente hasta la curva: la altura que alcanzas es x₁. Ahora muévete horizontalmente hasta la diagonal, que te pone de nuevo sobre el eje en la posición x₁, y vuelve a subir o bajar verticalmente hasta la curva para obtener x₂. Repite. Los puntos fijos son los cruces de la curva con la diagonal. Si la telaraña se enrosca hacia un cruce, el punto fijo es estable; si se aleja, es inestable. Con r = 2 la telaraña sube en escalera hasta 0.5. Con r = 2.8 se enrosca en espiral alrededor de 0.6429, y con r = 3.2 termina dando vueltas en un cuadrado, que es el ciclo de periodo 2 de la sección 4.

## 3. Puntos fijos y estabilidad en un mapa

Un punto fijo de un mapa cumple g(x\*) = x\*: el siguiente valor es el mismo. Para el mapa logístico, r x (1 − x) = x da x\* = 0 y x\* = 1 − 1/r.

La estabilidad se decide otra vez con la derivada, pero el criterio cambia. Si y es la distancia al punto fijo, cada salto la multiplica aproximadamente por g′(x\*):

$$
y_{n+1} \approx g'(x^*)\, y_n.
$$

Así que el punto fijo es estable si el valor absoluto de g′(x\*) es menor que 1, e inestable si es mayor que 1. Si g′(x\*) es negativa, el estado se acerca alternando de un lado al otro.

Para el mapa logístico, g′(x) = r(1 − 2x), y en x\* = 1 − 1/r da g′ = 2 − r. Ese punto fijo es estable para 1 < r < 3. Con r = 2, g′ = 0 y la convergencia es muy rápida, como en el ejemplo a mano.

Compara este criterio con el de los flujos. En un flujo, la frontera entre estable e inestable es f′ = 0; en un mapa hay dos fronteras, g′ = 1 y g′ = −1. Cruzar g′ = 1 produce bifurcaciones parecidas a las de la clase 03: silla-nodo, transcrítica o tridente. Por ejemplo, en r = 1 los puntos fijos 0 y 1 − 1/r se cruzan e intercambian estabilidad, una transcrítica. Cruzar g′ = −1 no tiene equivalente en los flujos de una dimensión, y produce la duplicación de periodo de la sección siguiente. Cuando g′(x\*) = 0, como con r = 2, se dice que el punto fijo es **superestable**: la distancia nueva es proporcional al cuadrado de la anterior, en lugar de multiplicarse por un factor fijo, y la convergencia es extraordinariamente rápida.

## 4. Duplicación de periodo

En r = 3 la derivada pasa por −1 y el punto fijo se vuelve inestable. No aparece otro punto fijo: aparece un **ciclo de periodo 2**, en el que la población alterna entre un valor alto y uno bajo. Con r = 3.2, el ciclo alterna entre 0.513 y 0.7995.

Los dos puntos del ciclo se pueden calcular. Un ciclo de periodo 2 está formado por puntos fijos del mapa aplicado dos veces, g(g(x)) = x, que no son puntos fijos de g. La ecuación g(g(x)) = x es de cuarto grado, pero dos de sus raíces ya se conocen, 0 y 1 − 1/r, y al dividirlas queda una ecuación de segundo grado cuyas soluciones son

$$
p,\ q = \frac{r + 1 \pm \sqrt{(r + 1)(r - 3)}}{2r}.
$$

Solo existen si r ≥ 3, como debía ser. Con r = 3.2 dan 0.7995 y 0.5130. La estabilidad del ciclo se decide con la derivada de g(g(x)), que por la regla de la cadena es g′(p) · g′(q): el producto de cuánto estira el mapa en cada uno de los dos puntos. Al sustituir p y q se obtiene un resultado limpio, g′(p) g′(q) = −r² + 2r + 4. Ese producto vale 1 en r = 3, donde nace el ciclo, y −1 en r = 1 + √6, donde muere: es exactamente la misma historia que la del punto fijo, ahora para el mapa aplicado dos veces. Así se entiende toda la cascada: cada ciclo nace cuando el anterior cruza el valor −1 del multiplicador, y el mapa aplicado 2, 4, 8 o 16 veces repite el mismo argumento.

Al subir r, el ciclo de periodo 2 se vuelve inestable en r = 1 + √6 ≈ 3.449 y nace uno de periodo 4. Luego viene uno de periodo 8, de 16, y así sigue, cada vez en intervalos más cortos de r. Las distancias entre duplicaciones se reducen por un factor que tiende a

$$
\delta \approx 4.669,
$$

la **constante de Feigenbaum**. Lo sorprendente es que el mismo número aparece en casi cualquier mapa con una sola joroba, y también en experimentos con fluidos y circuitos. Las duplicaciones se acumulan en r ≈ 3.5699; a partir de ahí, para la mayoría de los valores de r, el sistema ya no se repite.

La constante δ fue descubierta en 1975 por el físico estadounidense Mitchell Feigenbaum, quien hacía cálculos con una calculadora programable. Lo que la hace importante es su **universalidad**: no depende de los detalles del mapa, sino solo de que tenga un máximo cuadrático, como la parábola. Mapas como xₙ₊₁ = r sen(π xₙ) tienen la misma δ, y los experimentos con convección en un líquido calentado desde abajo, a finales de la década de 1970, encontraron cascadas de duplicación cuyos intervalos se reducían de manera compatible con ese número. Es un ejemplo de algo que el curso encontrará varias veces: el comportamiento cualitativo de un sistema depende de pocas propiedades de sus ecuaciones.

## 5. Caos y el exponente de Lyapunov

Un sistema es **caótico** si, siendo determinista, dos estados iniciales casi iguales se separan exponencialmente rápido. Con r = 4, dos poblaciones que difieren en 10⁻¹⁰ difieren en una cantidad del orden de 1 después de unas 40 generaciones. Ningún error de medición, por pequeño que sea, permite predecir a largo plazo.

El **exponente de Lyapunov** mide esa rapidez: es el promedio, a lo largo de la órbita, del logaritmo de cuánto estira el mapa:

$$
\lambda = \lim_{N \to \infty} \frac{1}{N} \sum_{n=0}^{N-1} \ln \lvert g'(x_n) \rvert.
$$

Si λ < 0, las distancias se encogen y la órbita termina en un punto fijo o un ciclo. Si λ > 0, las distancias crecen como e^(λn) y hay caos. Para r = 4 se sabe que λ = ln 2 ≈ 0.693: en promedio, cada generación duplica el error.

El exponente de Lyapunov no es lo mismo que la derivada en un punto. En algunos lugares el mapa estira mucho, cerca de los extremos del intervalo, donde la derivada vale casi r; en otros encoge, cerca de x = 1/2, donde la derivada es casi 0. Lo que cuenta es el promedio a lo largo de la órbita, y por eso el exponente se calcula siguiendo una trayectoria larga. Un exponente positivo no basta, por sí solo, para hablar de caos: también hace falta que la órbita se quede en una región acotada, como el intervalo de 0 a 1. Si una órbita se fuera al infinito, las distancias crecerían exponencialmente sin que hubiera nada caótico. Lo que caracteriza al caos es la combinación de estirar y doblar: el mapa logístico estira el intervalo y luego lo dobla sobre sí mismo, como un panadero que amasa.

## 6. Ejemplo en Python sin dependencias

El código busca los ciclos del mapa logístico para varios valores de r, calcula el exponente de Lyapunov y mide cómo se separan dos poblaciones que empiezan casi iguales.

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

Dos experimentos más te ayudarán con las secciones siguientes. Llama a `atractor` con r = 3.8282 y con r = 3.83: el primer valor está justo antes de la ventana de periodo 3 y da cientos de valores distintos, y el segundo está dentro de ella y da exactamente tres. Y con r = 4, guarda en una lista unos cien mil valores de la órbita y cuenta cuántos caen en cada décima del intervalo: verás que las décimas de los extremos reciben muchos más que las del centro, como predice la fórmula de la sección 8.

## 7. Lectura: Poincaré, "El azar"

**Contexto.** Henri Poincaré fue el matemático francés más importante de su generación y uno de los fundadores de la teoría de los sistemas dinámicos. En 1889 presentó a un concurso convocado por el rey Óscar II de Suecia una memoria sobre el problema de los tres cuerpos: cómo se mueven tres masas que se atraen por la gravedad. Al corregir un error de esa memoria descubrió que algunas trayectorias se enredan de una manera tan complicada que no se pueden describir con fórmulas, el primer atisbo de lo que hoy se llama caos. Años después escribió varios libros de divulgación sobre la ciencia. El capítulo "El azar" pertenece a *Ciencia y método*, de 1908, y empieza con la idea de Laplace que leíste en la clase 02: para una inteligencia que conociera todas las leyes, el azar no existiría. Poincaré se pregunta entonces qué es el azar para nosotros, que no somos esa inteligencia.

> Si un cono reposa sobre su punta, sabemos bien que va a caer, pero no sabemos de qué lado; nos parece que solo el azar lo decidirá. Si el cono fuera perfectamente simétrico, si su eje fuera perfectamente vertical, si no estuviera sometido a ninguna otra fuerza que la gravedad, no caería en absoluto. Pero el menor defecto de simetría lo hará inclinarse ligeramente hacia un lado o hacia el otro, y en cuanto se incline, por poco que sea, caerá del todo de ese lado. Aun si la simetría es perfecta, una trepidación muy ligera, un soplo de aire, podrá hacerlo inclinarse unos segundos de arco; eso bastará para determinar su caída e incluso el sentido de su caída, que será el de la inclinación inicial.
>
> Una causa muy pequeña, que se nos escapa, determina un efecto considerable que no podemos dejar de ver, y entonces decimos que ese efecto se debe al azar. Si conociéramos exactamente las leyes de la naturaleza y la situación del universo en el instante inicial, podríamos predecir exactamente la situación de ese mismo universo en un instante posterior. Pero, aun cuando las leyes naturales ya no tuvieran secretos para nosotros, solo podríamos conocer la situación inicial de manera aproximada. Si eso nos permite prever la situación posterior con la misma aproximación, es todo lo que necesitamos: decimos que el fenómeno ha sido previsto, que está regido por leyes. Pero no siempre es así; puede ocurrir que pequeñas diferencias en las condiciones iniciales engendren diferencias muy grandes en los fenómenos finales. Un pequeño error en las primeras produciría un error enorme en los últimos. La predicción se vuelve imposible, y tenemos el fenómeno fortuito.
>
> — Poincaré, *Ciencia y método*, libro I, cap. IV, "El azar", § II, 1908 (traducción propia desde el francés)

Poincaré da después varios ejemplos más. Dos de ellos:

> ¿Por qué a los meteorólogos les cuesta tanto predecir el tiempo con alguna certeza? [...] Vemos que las grandes perturbaciones se producen en general en las regiones donde la atmósfera está en equilibrio inestable. Los meteorólogos ven bien que el equilibrio es inestable, que un ciclón va a formarse en alguna parte; pero dónde, no están en condiciones de decirlo. Una décima de grado más o menos en un punto cualquiera, y el ciclón estalla aquí y no allá, y extiende sus estragos sobre comarcas que habría perdonado.
>
> [...] Imaginemos una aguja que puede girar alrededor de un eje, sobre un cuadrante dividido en cien sectores, alternativamente rojos y negros. Si se detiene en un sector rojo, ganamos; si no, perdemos. [...] Supongo que la aguja dará diez o veinte vueltas, pero se detendrá más o menos pronto según la fuerza del impulso que le haya dado. Basta una variación de una milésima o de una dosmilésima en el impulso para que mi aguja se detenga en un sector negro o en el siguiente, que es rojo. Son diferencias que el sentido muscular no puede apreciar y que escaparían incluso a instrumentos más delicados.
>
> — Poincaré, *Ciencia y método*, libro I, cap. IV, § II (traducción propia)

**Preguntas guía.**

1. El cono sobre su punta, ¿a qué objeto de las clases 01 y 03 corresponde? ¿Qué papel tiene el "soplo de aire"?
2. Compara el segundo párrafo con el pasaje de Laplace de la clase 02. ¿En qué está de acuerdo Poincaré con Laplace, y qué añade?
3. En la ruleta de Poincaré, ¿crece el efecto de un error en el impulso de manera exponencial, como en el mapa logístico con r = 4, o de otra manera?
4. Poincaré dice que los ciclones nacen donde la atmósfera está en equilibrio inestable. ¿Qué tendría que pasar con un error pequeño en esas regiones para que la predicción fuera imposible aunque las observaciones mejoraran mucho?
5. La ruleta de Poincaré es un aparato determinista, y sin embargo el rojo y el negro salen con probabilidades casi iguales. ¿Por qué? Piensa en qué pasa con una distribución suave de impulsos cuando cada sector corresponde a un intervalo de impulso muy angosto.

**Comentario.** El cono es el ejemplo más puro de punto fijo inestable, el mismo que Maxwell describió con la roca en la ladera en la lectura de la clase 03. El equilibrio existe, pero cualquier perturbación, por pequeña que sea, crece hasta llevar el sistema a uno de dos estados muy distintos. El "soplo de aire" es la condición inicial que nadie puede medir, y su signo decide el resultado. Cerca de un punto inestable, la inclinación crece como e^(λt), así que una inclinación de unos segundos de arco se vuelve una caída completa en un tiempo que solo depende del logaritmo de su tamaño.

El segundo párrafo acepta todo lo que dijo Laplace y le añade una sola observación, que lo cambia todo. Laplace ya sabía que nadie conoce el estado inicial con exactitud, pero suponía tácitamente que un error pequeño en los datos produce un error pequeño en la predicción. Poincaré señala que esa suposición, que Maxwell llamó el axioma de que causas semejantes producen efectos semejantes, puede fallar. Cuando falla, el determinismo de las ecuaciones sigue siendo verdadero, pero ya no sirve para predecir. El "fenómeno fortuito" de Poincaré no es un fenómeno sin causa, sino uno cuya causa es demasiado pequeña para medirla.

Los ejemplos de Poincaré mezclan dos mecanismos distintos, y conviene separarlos. En el cono y en los ciclones, el error crece exponencialmente, porque el sistema está cerca de una inestabilidad: es la sensibilidad que mide el exponente de Lyapunov. En la ruleta y en el ejemplo de los pequeños planetas que Poincaré da entre esos dos, el error crece de manera lineal. La aguja recorre una distancia proporcional al impulso; si da veinte vueltas, recorre dos mil sectores, así que un error relativo de una dosmilésima en el impulso cambia la posición en un sector, lo suficiente para cambiar el color. Con los planetas pasa algo parecido: según Poincaré, una diferencia de una milésima de segundo de arco en el movimiento diario de dos asteroides se convierte en un grado en unos diez mil años y en una vuelta completa en tres o cuatro millones de años, un tiempo pequeño comparado con la edad del sistema solar. En los dos casos el efecto es enorme porque se acumula durante mucho tiempo, no porque el sistema sea caótico. La diferencia importa: con un crecimiento lineal, mejorar la precisión mil veces alarga el horizonte de predicción mil veces; con un crecimiento exponencial, solo le suma una cantidad fija de pasos, como verás en la sección 10.

La última pregunta lleva a una idea que Poincaré desarrolla en el resto del capítulo y que es una de las contribuciones más hondas del texto. Cuando cada sector de la ruleta corresponde a un intervalo de impulso muy angosto, cualquier distribución suave de impulsos asigna casi la misma probabilidad a los sectores rojos que a los negros, porque dentro de cada intervalo la distribución es casi constante. El sistema es determinista, pero sus resultados obedecen leyes estadísticas precisas, y esas leyes no dependen de los detalles de lo que no sabemos. El caos tiene la misma propiedad: el mapa logístico con r = 4 es impredecible en cada paso, pero la fracción de tiempo que pasa en cada región del intervalo es perfectamente regular, como muestra la sección 8. Poincaré vio así, en 1908, por qué la probabilidad funciona en un mundo determinista. En 1961, el meteorólogo Edward Lorenz redescubrió de manera accidental la sensibilidad de los ciclones de Poincaré en un modelo simplificado de la atmósfera, y su sistema de tres ecuaciones es el tema del módulo 05.

## 8. El mapa con r = 4: una solución exacta del caos

Con r = 4, el mapa logístico se puede resolver. Escribe el estado como x = sen²(πθ), con θ entre 0 y 1. Por la identidad del ángulo doble, 4 sen²(πθ) cos²(πθ) = sen²(2πθ), así que un paso del mapa convierte θ en 2θ. Si 2θ pasa de 1, se le resta 1, porque sen²(π(θ − 1)) es igual a sen²(πθ). Repitiendo,

$$
x_n = \operatorname{sen}^2\!\left(2^n \pi \theta_0\right).
$$

Esta fórmula explica todo lo que viste en la sección 5. Si θ₀ se escribe en binario, por ejemplo 0.0110100…, duplicarlo y quitarle la parte entera es correr la coma un lugar a la derecha y tirar el primer dígito. Cada paso del mapa saca a la luz un dígito binario más de la condición inicial. Después de n pasos, el estado depende de los dígitos que estaban en el lugar n y siguientes, y dos condiciones iniciales que coincidían en sus primeros n dígitos ya no tienen nada en común. Por eso las distancias se duplican en cada paso y el exponente de Lyapunov es ln 2: el mapa consume un bit de información por paso. Una computadora que guarda los números con 53 dígitos binarios, como Python, pierde toda la información sobre la condición inicial en unos 53 pasos.

La misma fórmula muestra que el caos tiene una estructura muy ordenada. Las condiciones iniciales con θ₀ racional producen órbitas periódicas: θ₀ = 1/3 da el punto fijo x = 3/4, y θ₀ = 1/5 da el ciclo de periodo 2 formado por sen²(π/5) ≈ 0.3455 y sen²(2π/5) ≈ 0.9045. Como hay racionales en cualquier intervalo, hay órbitas periódicas tan cerca como se quiera de cualquier punto, pero todas son inestables, y una simulación nunca se queda en ellas. Y aunque cada órbita sea impredecible, la fracción del tiempo que una órbita típica pasa cerca de cada valor x sigue una ley fija, con densidad

$$
\rho(x) = \frac{1}{\pi \sqrt{x\,(1 - x)}},
$$

que se hace muy grande cerca de 0 y de 1. Es la regularidad estadística de la que hablaba Poincaré: impredecible en el detalle, exacta en el promedio.

## 9. Periodo tres, ventanas e intermitencia

Dentro de la región caótica del mapa logístico hay ventanas en las que reaparece un ciclo estable. La más ancha empieza en r = 1 + √8 ≈ 3.8284, con un ciclo de periodo 3. El ciclo no nace por duplicación, sino en una silla-nodo del mapa aplicado tres veces: la curva de g(g(g(x))) toca la diagonal en tres puntos a la vez, y cada contacto se parte en un punto estable y uno inestable, como en la clase 03.

Esa silla-nodo deja un fantasma, igual que en la sección 6 de la clase 03. Para r un poco menor que 3.8284, el ciclo todavía no existe, pero la órbita pasa largos tramos casi periódica, repitiendo tres valores, interrumpidos por estallidos caóticos cortos, después de los cuales vuelve a caer cerca del fantasma. A este comportamiento se le llama **intermitencia**, y la duración media de los tramos regulares crece como 1 dividido entre la raíz de la distancia a la bifurcación: es el tiempo del cuello de botella, aplicado ahora al mapa aplicado tres veces.

El periodo 3 tiene además una propiedad sorprendente. En 1975, Tien-Yien Li y James Yorke publicaron un artículo titulado "Periodo tres implica caos", en el que demostraron que si un mapa continuo del intervalo tiene un ciclo de periodo 3, entonces tiene ciclos de todos los periodos y un conjunto no numerable de órbitas que no son periódicas. Ese artículo popularizó la palabra caos en las matemáticas. Unos años antes, en 1964, el matemático ucraniano Oleksandr Sharkovskii había demostrado un resultado más general, que entonces se conocía poco fuera de la Unión Soviética: hay un orden de los números naturales que empieza con 3, 5, 7, 9 y sigue con los impares multiplicados por 2, por 4, y así, hasta terminar con las potencias de 2 en orden decreciente, …, 8, 4, 2, 1. Si un mapa continuo del intervalo tiene un ciclo de cierto periodo, tiene también ciclos de todos los periodos que vienen después en ese orden. El 3 es el primero, y por eso lo implica todo; el 1, un punto fijo, es el último, y no implica nada.

## 10. El horizonte de predicción

El ejercicio 6 de esta clase da la regla práctica. Si el error inicial es δ y crece como δ e^(λn), alcanza un tamaño Δ, que ya hace inútil la predicción, después de

$$
n^* \approx \frac{1}{\lambda}\,\ln\!\left(\frac{\Delta}{\delta}\right)
$$

pasos. Con λ = ln 2, δ = 10⁻¹⁰ y Δ = 1, el horizonte es de unos 33 pasos, del orden de lo que muestra la simulación de la sección 6. Lo importante de la fórmula es el logaritmo. Mejorar la precisión de la medición mil veces solo agrega ln 1000 / λ pasos, unos 10 con λ = ln 2; mejorarla un millón de veces agrega unos 20. Compara con el crecimiento lineal de la ruleta y los planetas de Poincaré, donde mejorar la precisión mil veces multiplica el horizonte por mil. Esta es la razón por la que la predicción del tiempo tiene un límite práctico de unos días o pocas semanas, aunque los modelos y las observaciones mejoren mucho.

Hay una pregunta incómoda que conviene hacerse: si una simulación del mapa con r = 4 pierde toda la información sobre su condición inicial en unos 53 pasos, ¿por qué confiar en el exponente de Lyapunov que calcula el código con cien mil pasos? La respuesta es que la órbita calculada no es la órbita verdadera que empieza en x₀, pero en muchos sistemas caóticos se puede demostrar que está muy cerca de alguna otra órbita verdadera, que empieza en un punto ligeramente distinto. A estos resultados se les llama teoremas de sombra. Las propiedades estadísticas, como el exponente o la densidad de la sección 8, son las mismas para casi todas las órbitas, así que la simulación las calcula bien aunque no siga ninguna trayectoria concreta. Es la misma lección que la ruleta de Poincaré: en un sistema caótico, lo que se puede predecir no es el resultado de cada jugada, sino las leyes de los resultados.

## 11. Ejercicios

1. Con r = 2.5 y valor inicial 0.5, calcula a mano los tres siguientes valores del mapa logístico. ¿A qué punto fijo se acercan?
2. ¿Para qué valores de r es estable el punto fijo x\* = 0? Usa g′(0).
3. Con r = 2.8, la derivada en el punto fijo es −0.8. ¿Cómo se acerca el estado: de un solo lado o alternando?
4. Comprueba con el código que con r = 3.2 los dos valores del ciclo cumplen que cada uno lleva al otro.
5. Cambia el código para calcular el exponente de Lyapunov con r = 3.83. ¿Qué tipo de comportamiento encuentras? Usa también `atractor`.
6. Si un sistema tiene λ = 0.5 y mides el estado inicial con un error de 10⁻⁶, ¿cuántos pasos puedes predecir antes de que el error llegue a 0.1?
7. Explica con tus palabras por qué un mapa en una dimensión puede tener un ciclo de periodo 2 y un flujo x′ = f(x) no.
8. Calcula el multiplicador g′(p) g′(q) del ciclo de periodo 2 con r = 3.2 y con r = 3.5, usando la fórmula de la sección 4. ¿En cuál de los dos valores es estable el ciclo? Compara con lo que encuentra `atractor`.
9. Con r = 4, toma θ₀ = 1/5 y calcula x₀ = sen²(π/5). Itera el mapa dos veces a mano o con calculadora y comprueba que regresas al mismo valor. Calcula el multiplicador del ciclo con la fórmula de la sección 4. ¿Por qué una simulación nunca encuentra este ciclo?
10. Retoma los ejemplos de Poincaré. a) Si dos asteroides difieren en una milésima de segundo de arco en su movimiento diario, ¿en cuántos años acumulan una diferencia de un grado? Un grado tiene 3600 segundos de arco. b) Si la aguja de la ruleta recorre veinte vueltas sobre cien sectores y la distancia es proporcional al impulso, ¿qué error relativo en el impulso la mueve un sector? c) En un mapa con λ = ln 2, ¿cuántos pasos tarda un error de 1/2000 en llegar a 1?


## 12. Respuestas razonadas

1. 2.5 · 0.5 · 0.5 = 0.625; luego 2.5 · 0.625 · 0.375 = 0.5859; luego 2.5 · 0.5859 · 0.4141 = 0.6065. Se acercan a x\* = 1 − 1/2.5 = 0.6, alternando por arriba y por abajo, porque g′ = 2 − 2.5 = −0.5 es negativa.
2. g′(0) = r, así que 0 es estable para r < 1: si cada individuo deja menos de un descendiente, la población se extingue.
3. Alternando: cada paso multiplica la distancia por −0.8, así que el signo cambia en cada salto mientras la distancia se reduce un 20 %.
4. logistico(3.2, 0.513) ≈ 0.7995 y logistico(3.2, 0.7995) ≈ 0.513, salvo el redondeo a cuatro cifras.
5. El exponente sale negativo y `atractor` encuentra un ciclo de periodo 3. Es una **ventana periódica**: dentro de la zona caótica hay intervalos de r con ciclos estables. La de periodo 3 es la más ancha.
6. El error crece como 10⁻⁶ · e^(0.5n). Llega a 0.1 cuando e^(0.5n) = 10⁵, es decir n = 2 ln(10⁵) ≈ 23 pasos. Mejorar la medición mil veces solo agrega unos 14 pasos más: en un sistema caótico, el horizonte de predicción crece con el logaritmo de la precisión.
7. Un ciclo de periodo 2 salta de un valor a otro y regresa. En un mapa eso es posible porque el salto no recorre los valores intermedios. En un flujo, el estado tendría que recorrer el camino de ida y luego el de regreso por los mismos valores, con velocidades de signo contrario en el mismo punto, y la clase 01 mostró que eso es imposible.
8. El multiplicador es −r² + 2r + 4. Con r = 3.2 vale −10.24 + 6.4 + 4 = 0.16, cuyo valor absoluto es menor que 1: el ciclo es estable, y `atractor` encuentra periodo 2. Con r = 3.5 vale −12.25 + 7 + 4 = −1.25, más allá de −1: el ciclo es inestable, y `atractor` encuentra periodo 4, el ciclo que nació cuando este murió en r = 1 + √6.
9. x₀ = sen²(π/5) ≈ 0.3455. Un paso da 4 · 0.3455 · 0.6545 ≈ 0.9045, y el siguiente 4 · 0.9045 · 0.0955 ≈ 0.3455: es un ciclo de periodo 2, el mismo que da la fórmula de la sección 4 con r = 4, (5 ± √5)/8. Su multiplicador es −16 + 8 + 4 = −4, así que es muy inestable: cualquier error de redondeo, por pequeño que sea, se multiplica por 4 cada dos pasos, y la simulación se aleja del ciclo en pocas decenas de pasos.
10. a) Se necesitan 3600 / 0.001 = 3.6 millones de días, casi diez mil años, de acuerdo con los diez mil años de Poincaré; la vuelta completa, 360 veces más, toma unos 3.5 millones de años. b) Veinte vueltas son dos mil sectores, así que un error relativo de 1/2000 mueve la aguja un sector, justo lo que dice Poincaré. c) Hacen falta ln 2000 / ln 2 ≈ 11 pasos. El crecimiento lineal necesitó diez mil años o veinte vueltas para amplificar el error; el exponencial lo hace en once pasos.


## 13. Conexión con la investigación

Robert May popularizó el mapa logístico en 1976 en un artículo de *Nature* que pedía enseñarlo en las clases de introducción, justamente porque reglas tan simples producen comportamientos tan complicados. En neurociencia, los mapas aparecen cuando se estudia una neurona que recibe pulsos periódicos: la fase de cada espiga respecto al pulso define un mapa de una fase a la siguiente, y en experimentos con células cardiacas y neuronas se han observado duplicaciones de periodo y caos. El exponente de Lyapunov también se usa para medir si una red neuronal artificial o biológica está en un régimen ordenado, caótico o en el borde entre los dos. El módulo 05 retoma el caos en sistemas continuos con tres variables, como el de Lorenz.

La lectura de Poincaré tiene una descendencia directa en la investigación actual. Los servicios meteorológicos usan el horizonte de la sección 10 para decidir cuántos días de pronóstico publicar y cuánta confianza darle a cada uno, y los métodos de ensamble que viste en la clase 02 nacieron de esa pregunta. En astronomía, el matemático Jacques Laskar mostró a finales de la década de 1980, con simulaciones de cientos de millones de años, que las órbitas de los planetas interiores del sistema solar son caóticas, con un tiempo de Lyapunov de unos cinco millones de años: el sistema solar, el ejemplo favorito de Laplace de un mecanismo predecible, resultó ser impredecible a largo plazo, como sospechaba Poincaré. Y en la teoría de la información, la idea de la sección 8, que un mapa caótico produce información a un ritmo fijo, se convirtió en la entropía de Kolmogorov y Sinai, y de ella derivan medidas que hoy se usan para comparar el grado de desorden de series de tiempo, como las de un electroencefalograma.

## Recursos para profundizar

**Texto de la lectura (gratuito, dominio público)**

- [Poincaré, "Chance", capítulo IV del libro I de *Science and Method*, transcrito por Cosma Shalizi (PDF)](https://www.stat.cmu.edu/~cshalizi/462/readings/Poincare.pdf) — el capítulo completo en la traducción inglesa de 1914, con el cono, los ciclones, los pequeños planetas y la ruleta (inglés).

**Gratuitos**

- [Steven Strogatz, *Nonlinear Dynamics and Chaos*, clases en video](https://cosmolearning.org/courses/nonlinear-dynamics-chaos/) — las clases sobre mapas en una dimensión y los aspectos universales de la duplicación de periodo tratan este tema con detalle (inglés).
- [Complexity Explorer, *Introduction to Dynamical Systems and Chaos*](https://www.complexityexplorer.org/courses/98-introduction-to-dynamical-systems-and-chaos/materials) — curso introductorio con videos sobre mapas iterados, bifurcaciones y caos (inglés).

**Libros comerciales opcionales**

- Strogatz, *Nonlinear Dynamics and Chaos* — el capítulo 10 trata los mapas en una dimensión, el mapa logístico, la intermitencia y la constante de Feigenbaum (inglés).
- Gleick, *Caos: la creación de una ciencia* — una historia de divulgación sobre Lorenz, Feigenbaum, Li y Yorke y otros protagonistas de esta clase.
