---
title: "01 · Flujos en la recta"
layout: default
nav_order: 1
permalink: /una-dimension/flujos-en-la-recta/
parent: "01 · Dinámica en una dimensión"
---
# 01 · Flujos en la recta: puntos fijos y estabilidad

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones.

**Requisitos previos:** derivadas; saber leer la gráfica de una función. Ayuda haber visto la función exponencial y el logaritmo natural.

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

Esta es la clase que fija el método de todo el curso: en lugar de resolver una ecuación diferencial, se mira el signo de la velocidad y se deduce el comportamiento a largo plazo. La primera mitad presenta la técnica con un ejemplo limpio, x′ = x − x³. La segunda mitad la aplica al problema que dio origen a los modelos dinámicos de poblaciones, el de Thomas Malthus en 1798, y sigue su historia hasta el modelo logístico de Pierre-François Verhulst y el efecto Allee de la ecología moderna.

En la sección 8 hay una lectura del *Ensayo sobre el principio de la población* de Malthus, que es de dominio público. La traducción al español es propia, desde el inglés original. Lee el fragmento antes del comentario e intenta escribir en lenguaje de ecuaciones lo que Malthus dice en palabras; es un buen ejercicio de modelación.

El código de la sección 7 usa solo Python estándar. Las secciones 9 a 12 añaden cálculos que puedes hacer a mano o con la misma función simular del programa.

## Qué aprenderás

- Escribir un sistema dinámico en una dimensión como x′ = f(x).
- Dibujar la línea de fase de un sistema y leer en ella hacia dónde va cada estado.
- Encontrar los puntos fijos y decidir si son estables con el signo de la derivada.
- Estimar qué tan rápido se acerca el sistema a un punto fijo estable.
- Explicar por qué un sistema en una dimensión nunca oscila.
- Traducir el argumento de Malthus a ecuaciones y explicar qué parte de él es un flujo en la recta y qué parte no.
- Resolver el modelo logístico de Verhulst, adimensionalizarlo y calcular cuánto tarda una población en llegar a la mitad de su capacidad.
- Reconocer cuándo la solución de x′ = f(x) es única y qué pasa cuando no lo es.
- Analizar el efecto Allee, un modelo con un umbral de extinción.

## 1. Intuición: predecir sin resolver

Un **sistema dinámico** es una regla que dice cómo cambia un estado con el tiempo. El estado puede ser el tamaño de una población, la temperatura de una taza de café o el voltaje de una neurona. En este módulo el estado es un solo número x, y la regla tiene la forma

$$
\frac{dx}{dt} = f(x).
$$

La ecuación dice: si ahora el estado vale x, en este instante crece con velocidad f(x). Si f(x) es positiva, x aumenta; si es negativa, disminuye; si es cero, x se queda quieto.

La idea central del curso es que muchas veces no hace falta resolver la ecuación para saber qué va a pasar. Basta con mirar el signo de f.

Fíjate en una propiedad de la ecuación que es fácil pasar por alto: f depende solo de x, no del tiempo t. Eso significa que la regla de cambio es la misma hoy que mañana. A los sistemas con esta propiedad se les llama **autónomos**. Una taza de café que se enfría en un cuarto a temperatura constante es autónoma; si el cuarto se calienta durante el día, ya no lo es, porque la velocidad de enfriamiento depende también de la hora. Todo este módulo trata de sistemas autónomos, y casi todo el curso también.

## 2. La línea de fase

Dibuja la recta de los valores de x. En cada punto, pon una flecha hacia la derecha si f(x) es positiva y hacia la izquierda si es negativa. Esa recta con flechas es la **línea de fase**. Un estado se mueve siguiendo las flechas, como una partícula arrastrada por la corriente de un río. Por eso a la solución se le llama **flujo**.

Los puntos donde f(x) = 0 son especiales: ahí no hay corriente. Se llaman **puntos fijos** o puntos de equilibrio, y se escriben x\*.

La línea de fase no dice cuándo llega el estado a cada lugar, solo adónde va y en qué orden pasa por los valores. Esa pérdida de información es el precio de no resolver la ecuación, y casi siempre vale la pena pagarlo: para saber si una población se extingue o sobrevive no hace falta saber en qué año exacto alcanzará cada tamaño. Cuando sí hace falta el tiempo, se integra la ecuación, a mano si se puede o numéricamente, como en la clase 02.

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

A este procedimiento se le llama **linealización**, y es la herramienta más usada de todo el curso. En el módulo 02 la verás en dos dimensiones, donde la derivada se convierte en una matriz y el número λ en sus valores propios. La idea es siempre la misma: cerca de un punto fijo, el sistema se parece a uno lineal, y los sistemas lineales se resuelven exactamente.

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

Este argumento tiene una consecuencia práctica que conviene retener. Si en los datos de un fenómeno ves oscilaciones, como las poblaciones de liebres y linces que suben y bajan en ciclos de unos diez años, sabes de inmediato que ningún modelo autónomo de una sola variable puede explicarlas. Hace falta una segunda variable, como los depredadores, o un retraso, como el tiempo que tarda una cría en llegar a la edad reproductiva, o un forzamiento externo, como las estaciones. Lo verás de nuevo en la lectura de Malthus, que describe oscilaciones en las poblaciones humanas sin notar que su propio modelo no puede producirlas.

## 6. Potencial

Todo sistema en una dimensión se puede escribir como x′ = −V′(x) para alguna función V, que se llama **potencial**. El estado se comporta como una canica en un terreno muy viscoso: siempre rueda cuesta abajo. Los puntos fijos estables son los valles de V y los inestables son las cimas. Para f(x) = x − x³, el potencial es

$$
V(x) = -\frac{x^2}{2} + \frac{x^4}{4},
$$

un terreno con dos valles en ±1 y una loma en 0.

El potencial da otra manera de ver por qué no hay oscilaciones. A lo largo de una solución, el potencial solo puede bajar, porque su derivada respecto al tiempo es V′(x) x′ = −x′², que nunca es positiva. Una canica que solo baja no puede volver a una altura en la que ya estuvo, y por eso no puede repetir un estado. En el módulo 03 verás que en dos dimensiones no todo sistema tiene un potencial, y esa es justamente la puerta por la que entran las oscilaciones.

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

## 8. Lectura: Malthus, *Ensayo sobre el principio de la población*

**Contexto.** Thomas Robert Malthus era un clérigo y economista inglés. En 1798 publicó, sin firmarlo, un ensayo para responder a dos pensadores optimistas de la época, William Godwin y el marqués de Condorcet, que creían posible una sociedad sin pobreza gracias al progreso de la razón. Malthus sostuvo que esa sociedad era imposible por una razón matemática: la población tiende a crecer más rápido que los alimentos. El ensayo tuvo una influencia enorme; entre otros, Charles Darwin contó en su autobiografía que leerlo le dio la idea de la selección natural. Lo que sigue son fragmentos de los dos primeros capítulos. Léelos como lo haría un modelador: busca las variables, las tasas y las hipótesis, y separa lo que se puede escribir como ecuación de lo que es opinión del autor.

> Admitidos entonces mis postulados, digo que el poder de la población es indefinidamente mayor que el poder de la tierra para producir la subsistencia del hombre. La población, cuando no encuentra obstáculos, aumenta en progresión geométrica. La subsistencia aumenta solo en progresión aritmética. Un ligero conocimiento de los números mostrará la inmensidad del primer poder en comparación con el segundo. Por aquella ley de nuestra naturaleza que hace necesario el alimento para la vida del hombre, los efectos de estos dos poderes desiguales deben mantenerse iguales. Esto implica un obstáculo fuerte y constante a la población, que nace de la dificultad de la subsistencia.
>
> [...] En los Estados Unidos de América, donde los medios de subsistencia han sido más abundantes [...], se ha encontrado que la población se duplica en veinticinco años. Este ritmo de aumento, aunque no alcanza todo el poder de la población, lo tomaremos, como resultado de la experiencia efectiva, por regla, y diremos que la población, cuando no encuentra obstáculos, se duplica cada veinticinco años, o aumenta en progresión geométrica. [...] Tomando la población del mundo en cualquier número, mil millones por ejemplo, la especie humana aumentaría en la proporción de 1, 2, 4, 8, 16, 32, 64, 128, 256, 512, etcétera, y la subsistencia como 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, etcétera. En dos siglos y cuarto, la población sería a los medios de subsistencia como 512 a 10; en tres siglos, como 4096 a 13; y en dos mil años la diferencia sería casi incalculable.
>
> — Malthus, *Ensayo sobre el principio de la población*, caps. I y II, 1798 (traducción propia desde el inglés)

Más adelante, Malthus describe cómo actúa el obstáculo:

> Supongamos que los medios de subsistencia de un país son justamente iguales al sostén holgado de sus habitantes. El esfuerzo constante hacia el aumento de la población [...] hace crecer el número de personas antes de que aumenten los medios de subsistencia. El alimento que antes sostenía a siete millones debe repartirse ahora entre siete millones y medio u ocho millones. Los pobres, en consecuencia, tienen que vivir mucho peor [...]. Durante esta época de penuria, los obstáculos al matrimonio y la dificultad de criar una familia son tan grandes que la población se detiene. Mientras tanto, la baratura del trabajo, la abundancia de trabajadores y la necesidad de una mayor laboriosidad entre ellos animan a los agricultores a emplear más trabajo en sus tierras [...], hasta que finalmente los medios de subsistencia vuelven a estar en la misma proporción con la población que en el momento del que partimos. Siendo entonces de nuevo tolerablemente cómoda la situación del trabajador, los obstáculos a la población se aflojan en algún grado, y se repiten los mismos movimientos de retroceso y avance. Esta especie de oscilación no la notarán los observadores superficiales, y quizá sea difícil incluso para la mente más penetrante calcular sus períodos.
>
> — Malthus, cap. II (traducción propia)

**Preguntas guía.**

1. Escribe como ecuación la "progresión geométrica" de la población y la "aritmética" de la subsistencia, primero en tiempo discreto, con períodos de 25 años, y después como ecuaciones diferenciales. ¿Cuál de las dos es un flujo en la recta de la forma x′ = f(x)?
2. Si la población se duplica cada 25 años, ¿cuál es su tasa de crecimiento r en la ecuación x′ = r x? Calcúlala.
3. Comprueba las cuentas de Malthus: ¿cuántos períodos de 25 años hay en dos siglos y cuarto y en tres siglos? ¿Da 512 a 10 y 4096 a 13?
4. Malthus dice que los efectos de los dos poderes "deben mantenerse iguales" por un "obstáculo constante". ¿Qué término habría que añadir a la ecuación x′ = r x para representar ese obstáculo?
5. En el segundo fragmento, Malthus describe una oscilación. Según la sección 5, ¿puede un modelo de una sola variable producirla? ¿Qué variables usa Malthus, sin decirlo, para explicar el ciclo?

**Comentario.** La primera mitad del argumento de Malthus es un flujo en la recta, y uno muy simple. La población sin obstáculos cumple x′ = r x, cuya solución es x(t) = x(0) e^(rt): una exponencial, que en períodos discretos es la progresión geométrica 1, 2, 4, 8. Si la población se duplica cada 25 años, entonces e^(25r) = 2 y r = ln 2 / 25, unas 0.0277 por año, un 2.8 % anual. El único punto fijo es x\* = 0, y es inestable: cualquier población positiva crece sin límite. La subsistencia, en cambio, sigue la ecuación s′ = c, con c constante, cuya solución es una recta: es la progresión aritmética 1, 2, 3, 4. Esta segunda ecuación no tiene ningún punto fijo, porque su velocidad nunca es cero. Las cuentas de Malthus son correctas: dos siglos y cuarto son nueve períodos de 25 años, y 2 elevado a 9 es 512, mientras que la subsistencia llega a 1 + 9 = 10; tres siglos son doce períodos, con 4096 contra 13.

La conclusión de Malthus, que una exponencial siempre termina superando a cualquier recta, es matemáticamente impecable, y por eso su argumento fue tan difícil de rebatir. Lo discutible son las hipótesis: que la población crezca sin cambio de tasa hasta chocar con el límite, y que la producción de alimentos solo pueda crecer de manera aritmética. La segunda hipótesis no tenía ningún fundamento cuantitativo; Malthus la presentó como lo más generoso que se podía conceder, y la historia de los dos siglos siguientes, con la mecanización y los fertilizantes, la desmintió durante largos períodos. La primera, en cambio, es casi verdadera para poblaciones pequeñas con recursos abundantes, y es la base de todos los modelos posteriores.

Lo que Malthus no hizo fue escribir el obstáculo como una ecuación. Dijo que existe y que es constante, pero no que dependa del tamaño de la población de una manera precisa. Ese paso lo dio Pierre-François Verhulst cuarenta años después, y es el tema de la sección siguiente.

El segundo fragmento es el más interesante desde el punto de vista de esta clase. Malthus describe un ciclo: la población crece, el alimento por persona baja, la población se detiene, la agricultura se expande, el alimento por persona sube, la población vuelve a crecer. Pero, como viste en la sección 5, un modelo autónomo de una sola variable no puede oscilar. El ciclo de Malthus necesita al menos dos variables que se influyan mutuamente, la población y la producción de alimentos, o bien un retraso, porque los matrimonios que se posponen hoy reducen la población solo una generación después. Malthus describió con palabras un sistema de dos dimensiones, aunque solo tenía herramientas para pensar en una. En el módulo 03 verás modelos de este tipo, como el de depredador y presa de Lotka y Volterra, y en el ejercicio 10 se te pide pensar qué variables harían falta.

## 9. De Malthus a Verhulst: el modelo logístico

En 1838, el matemático belga Pierre-François Verhulst, alumno del astrónomo y estadístico Adolphe Quetelet, publicó una nota breve en la que propuso escribir el obstáculo de Malthus como un término que crece con la población. Quetelet había sugerido que la resistencia al crecimiento debía aumentar con el tamaño de la población, como la resistencia del aire aumenta con la velocidad de un objeto. Verhulst eligió la forma más sencilla que cumple esa condición, y siete años después, en una memoria más larga, llamó a la curva resultante "logística". Su modelo es

$$
\frac{dx}{dt} = r\,x\left(1 - \frac{x}{K}\right),
$$

donde r es la tasa de crecimiento cuando la población es pequeña y K es la **capacidad de carga**, el tamaño que el ambiente puede sostener. Cuando x es mucho menor que K, el paréntesis vale casi 1 y el modelo se reduce al de Malthus. Cuando x se acerca a K, el paréntesis se acerca a 0 y el crecimiento se frena.

La línea de fase se obtiene como en la sección 4. Los puntos fijos son x\* = 0 y x\* = K. La derivada de f(x) = r x (1 − x/K) es f′(x) = r (1 − 2x/K), que vale r en 0 y −r en K. El punto 0 es inestable y K es estable: cualquier población positiva termina en la capacidad de carga. Fíjate en que la tasa con la que la población se acerca a K, en valor absoluto, es la misma r con la que se aleja de 0. El tiempo característico cerca de la capacidad de carga es 1/r.

A diferencia de x − x³, la ecuación logística se puede resolver exactamente, separando variables. La solución con x(0) = x₀ es

$$
x(t) = \frac{K}{1 + \dfrac{K - x_0}{x_0}\, e^{-r t}}.
$$

Puedes comprobarla derivando, o simplemente notando que cumple lo que dice la línea de fase: en t = 0 vale x₀, y cuando t crece la exponencial se va a cero y x(t) se acerca a K. La curva tiene forma de S: crece casi exponencialmente al principio, tiene un punto de inflexión en x = K/2, donde el crecimiento es más rápido, y se aplana al final.

Una pregunta natural es cuánto tarda una población en llegar a la mitad de su capacidad. Igualando x(t) = K/2 y despejando, el tiempo es

$$
t_{1/2} = \frac{1}{r}\,\ln\!\left(\frac{K - x_0}{x_0}\right).
$$

Con la tasa de Malthus, r = ln 2 / 25, y una población que empieza en la décima parte de su capacidad, el tiempo es 25 ln 9 / ln 2, unos 79 años.

Verhulst comparó su modelo con los censos de Francia, Bélgica y otros países, pero los datos de su época cubrían un período demasiado corto para distinguir una curva logística de una exponencial, y su trabajo quedó casi olvidado. En 1920, los estadounidenses Raymond Pearl y Lowell Reed redescubrieron la misma curva al ajustar los censos de Estados Unidos, y desde entonces es uno de los modelos más usados de la biología, la epidemiología y la economía.

## 10. Adimensionalizar: menos parámetros, la misma dinámica

El modelo logístico tiene dos parámetros, r y K. Hay un truco que muestra que, en realidad, todas las ecuaciones logísticas son la misma. Mide la población en unidades de la capacidad de carga, u = x/K, y el tiempo en unidades del tiempo característico, τ = r t. Con ese cambio, la ecuación se convierte en

$$
\frac{du}{d\tau} = u\,(1 - u).
$$

Ya no quedan parámetros. Esto significa que la forma de la curva en S es universal: una población de bacterias con r grande y K pequeña y una población humana con r pequeña y K enorme siguen la misma curva, solo que dibujada en otras unidades. A este procedimiento se le llama **adimensionalización**, y es el primer paso en el análisis de casi cualquier modelo. Reduce el número de parámetros, muestra cuáles combinaciones de ellos importan de verdad y evita repetir el mismo análisis para cada valor numérico. El ejercicio 1 de esta clase es, de hecho, la ecuación logística ya adimensionalizada.

## 11. Existencia y unicidad de las soluciones

Toda la sección 5 se apoya en una propiedad que dimos por hecha: que desde cada estado inicial sale una sola solución. Si dos soluciones distintas pudieran salir del mismo punto, una podría quedarse quieta y otra moverse, y el razonamiento de las flechas dejaría de valer. Conviene saber cuándo esa propiedad está garantizada.

El resultado clásico, llamado teorema de existencia y unicidad, dice que si f tiene derivada continua, entonces por cada estado inicial pasa exactamente una solución, al menos durante algún tiempo. Todas las funciones de esta clase, como x − x³ o r x (1 − x/K), cumplen esa condición. La unicidad es la que garantiza que dos soluciones no se cruzan, que una solución no puede alcanzar un punto fijo en un tiempo finito, porque se juntaría con la solución que se queda quieta en él, y que el futuro del sistema está determinado por su presente.

Hay dos maneras en que esto falla, y las dos aparecen en los ejercicios. La primera es que la solución deje de existir: en x′ = x², del ejercicio 3, la solución con x(0) = 1 escapa al infinito en el tiempo t = 1. El teorema solo garantiza la existencia durante algún tiempo, y aquí ese tiempo es finito. La segunda es que la solución deje de ser única cuando f no tiene derivada finita en algún punto. El ejemplo clásico es x′ = √x, para x ≥ 0, con x(0) = 0: la función constante x(t) = 0 es solución, pero también lo es x(t) = t²/4 para t ≥ 0, porque su derivada t/2 es igual a la raíz de t²/4. El estado puede quedarse en 0 para siempre o salir en cualquier momento, y la ecuación no decide. En la práctica, los modelos que se usan en física y biología casi siempre tienen derivadas continuas, pero el ejemplo muestra que el determinismo de un sistema dinámico es una propiedad de las ecuaciones, no un hecho automático.

## 12. Un umbral de extinción: el efecto Allee

El modelo logístico dice que cualquier población positiva, por pequeña que sea, llega a la capacidad de carga. Para muchas especies eso es falso. Cuando hay muy pocos individuos, les cuesta encontrar pareja, defenderse en grupo o cazar juntos, y la tasa de crecimiento se vuelve negativa. El ecólogo estadounidense Warder Clyde Allee documentó este fenómeno en los años treinta, y hoy se llama **efecto Allee**. Un modelo que lo incluye es

$$
\frac{dx}{dt} = r\,x\left(\frac{x}{A} - 1\right)\left(1 - \frac{x}{K}\right),
$$

con 0 < A < K. El nuevo factor es negativo cuando x < A y positivo cuando x > A. Los puntos fijos son 0, A y K. Con la línea de fase: por debajo de A, la velocidad es negativa y la población se extingue; entre A y K, es positiva y la población crece hasta K; por encima de K, es negativa y la población baja a K. Los puntos 0 y K son estables y A es inestable. El número A es un **umbral de extinción**: una población que cae por debajo de él desaparece aunque el ambiente pueda sostener muchos más individuos.

Compara este modelo con el de la sección 4: tiene la misma estructura de dos estables separados por un inestable, el interruptor biestable que aparecerá una y otra vez en el curso. Y compáralo con el ejercicio 7, el de la pesca: allí también aparece un umbral, pero por otra razón, porque se quita una cantidad fija de peces por unidad de tiempo. Los dos mecanismos producen el mismo tipo de línea de fase, lo cual es una lección general: la línea de fase no te dice por qué el sistema se comporta como se comporta, solo cómo. Para distinguir un mecanismo de otro hace falta saber algo más del sistema.

## 13. Ejercicios

1. Para x′ = x(1 − x), encuentra los puntos fijos, dibuja la línea de fase y clasifícalos.
2. Para x′ = sen x en el intervalo de −4 a 4, encuentra los puntos fijos y su estabilidad.
3. Para x′ = x², ¿qué dice la derivada en el punto fijo? Dibuja la línea de fase y clasifícalo. Con x(0) = 1, comprueba que x(t) = 1/(1 − t) es solución. ¿Qué pasa en t = 1?
4. En el ejemplo de la clase, si empiezas cerca de x\* = 1, ¿cuánto tarda la distancia a 1 en reducirse a la mitad?
5. Comprueba que V(x) = −x²/2 + x⁴/4 cumple −V′(x) = x − x³.
6. Explica con la línea de fase por qué una solución de x′ = f(x) no puede pasar de x = 0.5 a x = 2 y luego regresar a x = 0.5.
7. Cambia el código para el modelo de pesca x′ = x(1 − x) − 0.2, donde 0.2 es lo que se pesca por unidad de tiempo. ¿Qué puntos fijos encuentra y qué pasa si la población empieza en 0.1?
8. Una población sigue el modelo logístico con r = 0.5 por año y empieza en la cuarta parte de su capacidad de carga. ¿Cuánto tarda en llegar a la mitad de la capacidad? Comprueba tu resultado con la fórmula de la solución exacta.
9. Para el modelo con efecto Allee con r = 1, A = 0.2 y K = 1, escribe f(x) como un polinomio, calcula f′ en cada punto fijo y clasifícalos. ¿Cuál es el tiempo característico cerca de K?
10. El ciclo que describe Malthus en la lectura no puede salir de un flujo en la recta. Propón dos variables y escribe, en palabras o en ecuaciones, cómo influiría cada una en el cambio de la otra para que pudiera aparecer una oscilación.


## 14. Respuestas razonadas

1. x(1 − x) = 0 da x\* = 0 y x\* = 1. La derivada es 1 − 2x: vale 1 en 0, inestable, y −1 en 1, estable. Es el crecimiento logístico: una población pequeña crece hasta la capacidad del ambiente, que aquí vale 1.
2. Los puntos fijos son −π, 0 y π. La derivada es cos x: vale −1 en ±π, estables, y 1 en 0, inestable.
3. f′(0) = 0, así que la derivada no decide. x² es positiva a los dos lados, así que las flechas apuntan a la derecha en todas partes: desde la izquierda el estado llega a 0 y desde la derecha se aleja. Es semiestable. La derivada de 1/(1 − t) es 1/(1 − t)², que es igual a x², y vale 1 en t = 0. En t = 1 la solución se va al infinito: el estado escapa en un tiempo finito.
4. λ = f′(1) = −2, así que la distancia se comporta como e^(−2t). Se reduce a la mitad cuando e^(−2t) = 1/2, es decir t = ln 2 / 2 ≈ 0.35.
5. V′(x) = −x + x³, así que −V′(x) = x − x³.
6. Para ir de 0.5 a 2 el estado tiene que subir, y para regresar tiene que bajar pasando otra vez por los mismos valores. Pero en cada valor de x la velocidad f(x) es una sola, así que en el mismo punto no puede subir en un momento y bajar en otro. Además, en el ejemplo de la clase, una solución que empieza en 0.5 nunca pasa de 1.
7. x − x² − 0.2 = 0 da x\* = (1 ± √0.2)/2, es decir 0.2764 y 0.7236. El primero es inestable y el segundo es estable. Una población que empieza en 0.1 está por debajo del umbral 0.2764: decrece y llega a 0, es decir, se extingue. En la clase 03 veremos qué pasa si se pesca más.
8. Con x₀ = K/4, el cociente (K − x₀)/x₀ vale 3, así que t₁/₂ = ln 3 / 0.5 = 2 ln 3, unos 2.2 años. Comprobación: en ese tiempo, e^(−rt) = e^(−ln 3) = 1/3, y la solución vale K/(1 + 3 · 1/3) = K/2.
9. f(x) = x(x/0.2 − 1)(1 − x) = 5x(x − 0.2)(1 − x), que desarrollado da −5x³ + 6x² − x. La derivada es f′(x) = −15x² + 12x − 1: vale −1 en 0, estable; 0.8 en 0.2, inestable; y −4 en 1, estable. Cerca de K = 1, el tiempo característico es 1/4: la población se recupera de una pequeña perturbación en un cuarto de unidad de tiempo, cuatro veces más rápido que en el modelo logístico con la misma r, porque el factor de Allee multiplica la pendiente en K por 1/A − 1 = 4.
10. Una posibilidad es usar la población x y el alimento disponible por persona s. La población crece cuando s es alto y se detiene o decrece cuando es bajo, así que x′ depende de s. El alimento por persona baja cuando la población crece, pero la escasez hace que se cultiven más tierras, de modo que s′ depende negativamente de x y positivamente de la escasez pasada. Con dos variables que se empujan en sentidos opuestos, el estado puede dar vueltas: mucha población, poco alimento, población estancada, más cultivo, más alimento, más población. Otra posibilidad es una sola variable con un retraso, x′(t) = r x(t)(1 − x(t − T)/K), donde la población de hoy responde a la escasez de hace T años; este modelo, que el ecólogo G. Evelyn Hutchinson estudió en 1948, oscila cuando el retraso es suficientemente largo. Ninguno de los dos es un flujo en la recta: el primero tiene dos dimensiones y el segundo necesita recordar el pasado.

## 15. Conexión con la investigación

La línea de fase parece un juguete, pero es la base de cómo se piensa la dinámica de una neurona. Un sistema con dos puntos fijos estables separados por uno inestable, como el de esta clase, es el modelo más simple de un **interruptor biestable**: se usa para describir memorias de corto plazo, la decisión entre dos opciones y la activación de genes en una célula. En la neurociencia, el modelo de integración y disparo del curso [Neurocomputación desde Cero](https://wowito68.github.io/neuro-desde-cero/neurona/integra-y-dispara/) es exactamente un flujo en la recta con un punto fijo estable, al que se le agrega un reinicio cuando el voltaje cruza un umbral.

En ecología, el efecto Allee de la sección 12 es una preocupación práctica de la conservación. Si una especie amenazada tiene un umbral de extinción, no basta con que el ambiente pueda sostenerla: hay que mantener la población por encima del umbral, y una pesca o una caza que la empuje por debajo puede ser irreversible aunque después se detenga. En epidemiología, el modelo logístico describe la primera fase de muchas epidemias y de la adopción de tecnologías, y la pregunta de cuándo una curva exponencial empieza a doblarse hacia su capacidad de carga es una de las más difíciles de responder con datos tempranos, exactamente el problema que tuvo Verhulst con los censos de su época.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Malthus, *An Essay on the Principle of Population*, en Project Gutenberg](https://www.gutenberg.org/ebooks/4239) — la primera edición de 1798; los capítulos I y II contienen el argumento de las dos progresiones (inglés).

**Gratuitos**

- [MIT OpenCourseWare, 18.03 Differential Equations](https://ocw.mit.edu/courses/18-03-differential-equations-spring-2010/) — las primeras clases tratan las ecuaciones autónomas de primer orden y su estabilidad (inglés).
- [Steven Strogatz, *Nonlinear Dynamics and Chaos*, clases en video](https://cosmolearning.org/courses/nonlinear-dynamics-chaos/) — las primeras clases cubren justo los flujos en la recta (inglés).

**Libro comercial opcional**

- Strogatz, *Nonlinear Dynamics and Chaos* — el capítulo 2 es la referencia clásica de este tema, con el modelo logístico, la existencia y unicidad y muchos ejercicios (inglés).
