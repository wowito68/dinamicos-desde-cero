---
title: "02 · Integración numérica"
layout: default
nav_order: 2
permalink: /una-dimension/integracion-numerica/
parent: "01 · Dinámica en una dimensión"
---
# 02 · Integración numérica: Euler, Runge–Kutta y el tamaño del error

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** clase 01; la serie de Taylor de una función hasta el segundo término.

**Herramientas:** calculadora; Python recomendado.

## Cómo leer esta clase

Las secciones 1 a 7 son el núcleo: explican cómo una computadora avanza a pasos, cómo se mide el error y por qué un paso demasiado grande puede arruinar una simulación. Haz a mano las cuentas de las secciones 3 y 5 antes de correr el código; así sabrás qué esperar de él. La sección 8 es una lectura de Laplace, el texto más citado sobre el determinismo, y sirve para pensar qué significa predecir el futuro de un sistema cuando solo se puede calcular con error. Las secciones 9 a 12 amplían la parte técnica: la historia de los métodos, cómo estimar el error sin conocer la solución exacta, cómo elegir el paso de manera automática y qué hacer con los sistemas rígidos. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Simular x′ = f(x) con el método de Euler y explicar de dónde sale.
- Medir el error de un método comparándolo con una solución exacta.
- Reconocer el **orden** de un método al reducir el paso a la mitad.
- Usar los métodos del punto medio y de Runge–Kutta de orden 4.
- Explicar por qué un paso demasiado grande puede hacer explotar una simulación estable.
- Distinguir el error local, que se comete en un paso, del error global, que se acumula hasta el final.
- Estimar el error sin conocer la solución exacta, y mejorar un resultado con la extrapolación de Richardson.
- Explicar cómo funcionan los métodos que eligen el paso solos.
- Usar el método de Euler implícito y explicar por qué no explota en los sistemas rígidos.
- Leer el pasaje de Laplace sobre la inteligencia que conocería el futuro y relacionarlo con lo que puede y no puede hacer una simulación.

## 1. Intuición: avanzar a pasos

La mayoría de los sistemas dinámicos no tienen una fórmula cerrada para su solución. La computadora los resuelve avanzando a pasos pequeños de tamaño Δt: conoce el estado ahora, estima cuánto cambia en el siguiente Δt y repite. Todos los métodos de esta clase siguen esa idea; se distinguen en qué tan bien estiman el cambio.

La idea es antigua. Antes de que existieran las computadoras, los astrónomos calculaban las órbitas de los planetas y los cometas exactamente así, a mano, con tablas de logaritmos y equipos de calculistas que repartían el trabajo. Lo que cambió con las máquinas fue la escala: un paso que a mano tomaba minutos ahora toma nanosegundos, y eso permite dar miles de millones de pasos. Pero el problema de fondo es el mismo de entonces. Cada paso es una aproximación, y la pregunta central de esta clase es cuánto se aleja el resultado de la solución verdadera y cómo hacer que se aleje poco sin gastar demasiado trabajo.

## 2. El método de Euler

Si el paso es pequeño, la velocidad casi no cambia durante el paso. Entonces el estado avanza más o menos la velocidad por el tiempo:

$$
x_{n+1} = x_n + \Delta t \, f(x_n).
$$

Es lo que usamos sin explicarlo en la clase 01. Geométricamente, Euler sigue la recta tangente durante todo el paso. Si la solución se curva, la recta se separa de ella, y ese error se acumula paso tras paso.

Otra forma de verlo es reescribir la ecuación diferencial como una integral. Si x′ = f(x), entonces

$$
x(t_{n+1}) = x(t_n) + \int_{t_n}^{t_{n+1}} f\big(x(s)\big)\, ds.
$$

Esta igualdad es exacta, pero no sirve directamente, porque para calcular la integral habría que conocer x(s) durante todo el paso, que es justo lo que se busca. Euler aproxima la integral con un rectángulo: supone que el integrando vale todo el tiempo lo que vale al principio del paso. Los métodos mejores de la sección 5 usan, en esencia, reglas de integración más precisas, como la del punto medio o la de Simpson. Por eso a este tema se le llama integración numérica, aunque lo que se resuelve es una ecuación diferencial.

## 3. Ejemplo a mano

Toma x′ = x con x(0) = 1. La solución exacta es x(t) = eᵗ, así que en t = 1 vale e ≈ 2.71828.

Con Euler y Δt = 0.5 hacen falta dos pasos:

- Paso 1: x = 1 + 0.5 · 1 = 1.5.
- Paso 2: x = 1.5 + 0.5 · 1.5 = 2.25.

El error es 2.71828 − 2.25 ≈ 0.47. Con Δt = 0.1 hacen falta diez pasos, cada uno multiplica por 1.1, y el resultado es 1.1¹⁰ ≈ 2.5937, con error 0.1245. Al dividir el paso entre cinco, el error se dividió entre casi cuatro: Euler mejora, pero despacio.

Este ejemplo tiene algo especial: con N pasos de tamaño 1/N, Euler da (1 + 1/N)ᴺ. Es la misma expresión con la que Jacob Bernoulli encontró el número e en 1683, al preguntarse qué pasa con un préstamo si los intereses se cobran cada vez más seguido. Cuando N crece, (1 + 1/N)ᴺ se acerca a e, y eso es exactamente decir que Euler converge a la solución verdadera cuando el paso tiende a cero. La convergencia es lenta: con N = 1000 todavía hay un error de 0.0014.

## 4. Orden de un método

Un método es de **orden p** si, al dividir el paso entre dos, el error al final se divide entre 2ᵖ, más o menos. Euler es de orden 1: su error es proporcional a Δt. La razón es la serie de Taylor:

$$
x(t + \Delta t) = x(t) + \Delta t\, x'(t) + \frac{\Delta t^2}{2}\, x''(t) + \cdots
$$

Euler se queda con los dos primeros términos y comete un error de tamaño Δt² en cada paso. Como para llegar a un tiempo fijo hacen falta 1/Δt pasos, el error total es de tamaño Δt.

Conviene tener a mano lo que significa el orden en términos de trabajo. Si quieres dividir el error entre 1000, con un método de orden 1 necesitas mil veces más pasos; con uno de orden 2, unas 32 veces más, porque 32² es cerca de 1000; y con uno de orden 4, menos de 6 veces más, porque 6⁴ es 1296. Por eso, cuando se necesita precisión, los métodos de orden alto ganan aunque cada paso cueste más.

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

Los pesos 1, 2, 2 y 1 no son arbitrarios. Si la función f no dependiera del estado, sino solo del tiempo, el problema sería calcular una integral ordinaria, y RK4 se convierte en la regla de Simpson: la estimación del principio con peso 1, las dos de la mitad con peso 4 en total y la del final con peso 1, todo dividido entre 6. La regla de Simpson es exacta para polinomios de grado 3, y esa es una pista de por qué RK4 tiene orden 4. Fíjate también en que, para x′ = x, un paso de RK4 multiplica el estado por 1 + Δt + Δt²/2 + Δt³/6 + Δt⁴/24: son los cinco primeros términos de la serie de e^Δt. El método reproduce la solución exacta hasta el término de cuarto grado, y el error de cada paso empieza en el de quinto grado.

## 6. Estabilidad numérica

Hay un segundo problema, distinto del error. Toma x′ = −10x con x(0) = 1. La solución exacta decae rápido a 0. Un paso de Euler multiplica el estado por 1 − 10Δt:

- Con Δt = 0.05, el factor es 0.5: el estado decae, como debe.
- Con Δt = 0.15, el factor es −0.5: decae, pero cambiando de signo en cada paso, algo que la solución real nunca hace.
- Con Δt = 0.25, el factor es −1.5: el estado crece y explota, aunque el sistema real es estable.

En general, para x′ = λx con λ < 0, Euler solo es estable si Δt < −2/λ. Un sistema con escalas de tiempo muy distintas, una muy rápida y otra lenta, obliga a usar pasos diminutos. Esos sistemas se llaman **rígidos** y tienen métodos especiales, que veremos en el módulo 06.

La ecuación x′ = λx no se eligió al azar. Cerca de un punto fijo estable, cualquier sistema de la clase 01 se parece a ella, con λ igual a la derivada f′(x\*). Por eso el límite de estabilidad de Euler para un problema concreto se calcula con la derivada en sus puntos fijos: el paso tiene que ser menor que 2 dividido entre el valor absoluto de f′(x\*). Para RK4 el límite es un poco más amplio, cerca de 2.8 dividido entre ese valor, pero existe. Todos los métodos de esta clase son **explícitos**, porque calculan el estado nuevo directamente a partir del viejo, y todos tienen un límite así. La sección 12 presenta un método que no lo tiene.

## 7. Ejemplo en Python sin dependencias

El código implementa los tres métodos, mide el error de cada uno en x′ = x al dividir el paso entre dos y repite el experimento de estabilidad de la sección 6.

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

## 8. Lectura: Laplace, *Ensayo filosófico sobre las probabilidades*

**Contexto.** Pierre-Simon Laplace fue el matemático y astrónomo más influyente de la Francia de su tiempo. Su obra mayor, el *Tratado de mecánica celeste*, publicado en cinco volúmenes entre 1799 y 1825, mostró que las irregularidades de las órbitas de los planetas se explicaban con la ley de gravitación de Newton, sin necesidad de que nadie corrigiera el sistema solar de vez en cuando. En 1812 publicó una teoría matemática de las probabilidades, y en 1814 le añadió una introducción sin fórmulas, para el público general, que después circuló como libro aparte. De esa introducción viene el pasaje más citado sobre el determinismo, el de la inteligencia que conocería todo el futuro, que más tarde empezó a llamarse el demonio de Laplace. Los fragmentos siguen la edición de 1840. Léelos pensando en lo que viste en esta clase y en la sección 11 de la clase 01: qué hace falta, además de las ecuaciones, para predecir de verdad.

> Todos los acontecimientos, aun aquellos que por su pequeñez parecen no depender de las grandes leyes de la naturaleza, son una consecuencia de ellas tan necesaria como las revoluciones del Sol. En la ignorancia de los lazos que los unen al sistema entero del universo, se los ha hecho depender de las causas finales o del azar, según que ocurrieran y se sucedieran con regularidad o sin orden aparente; pero estas causas imaginarias han ido retrocediendo a medida que se ampliaban los límites de nuestros conocimientos, y desaparecen por completo ante la sana filosofía, que no ve en ellas más que la expresión de la ignorancia en que estamos de las verdaderas causas.
>
> [...] Debemos, pues, considerar el estado presente del universo como el efecto de su estado anterior y como la causa del que va a seguir. Una inteligencia que, en un instante dado, conociera todas las fuerzas que animan la naturaleza y la situación respectiva de los seres que la componen, si además fuera lo bastante vasta para someter estos datos al análisis, abarcaría en la misma fórmula los movimientos de los mayores cuerpos del universo y los del átomo más ligero: nada sería incierto para ella, y el porvenir, como el pasado, estaría presente ante sus ojos. El espíritu humano ofrece, en la perfección que ha sabido dar a la astronomía, un débil esbozo de esta inteligencia. [...] Todos estos esfuerzos en la búsqueda de la verdad tienden a acercarlo sin cesar a la inteligencia que acabamos de concebir, pero de la cual permanecerá siempre infinitamente alejado.
>
> — Laplace, *Ensayo filosófico sobre las probabilidades*, "De la probabilidad", 1814, edición de 1840 (traducción propia desde el francés)

Unas páginas después, Laplace da su ejemplo favorito:

> Halley, habiendo reconocido la identidad de este cometa con los de los años 1531, 1607 y 1682, anunció su próximo regreso para fines de 1758 o comienzos de 1759. [...] Clairaut emprendió entonces la tarea de someter al análisis las perturbaciones que el cometa había sufrido por la acción de los dos planetas más grandes, Júpiter y Saturno; después de cálculos inmensos, fijó su próximo paso por el perihelio hacia comienzos de abril de 1759, lo que la observación no tardó en verificar. La regularidad que la astronomía nos muestra en el movimiento de los cometas tiene lugar, sin duda alguna, en todos los fenómenos. La curva que describe una simple molécula de aire o de vapor está regulada de una manera tan cierta como las órbitas planetarias: no hay entre ellas más diferencia que la que pone nuestra ignorancia.
>
> La probabilidad es relativa en parte a esta ignorancia, en parte a nuestros conocimientos.
>
> — Laplace, *Ensayo filosófico sobre las probabilidades*, "De la probabilidad" (traducción propia)

**Preguntas guía.**

1. Laplace dice que el estado presente es el efecto del anterior y la causa del siguiente. ¿Qué propiedad de las ecuaciones diferenciales, vista en la clase 01, expresa esa idea con precisión?
2. Laplace pone tres condiciones a su inteligencia: conocer las fuerzas, conocer la situación de todos los seres y poder "someter estos datos al análisis". Traduce cada una al lenguaje de esta clase: ¿qué corresponde a f, qué al estado inicial y qué al método numérico?
3. El cálculo de Clairaut sobre el cometa de Halley se hizo a mano, a pasos. ¿Qué tipo de error de los que estudiaste en las secciones 3 a 6 pudo haber cometido, y por qué aun así acertó?
4. Supón que el estado inicial tiene un error muy pequeño. En la ecuación x′ = x, ¿cómo crece ese error con el tiempo? ¿Y en x′ = −x? ¿Qué te dice esto sobre cuándo es posible el "débil esbozo" de Laplace?
5. La última frase dice que la probabilidad depende en parte de la ignorancia y en parte del conocimiento. ¿En qué sentido una simulación numérica también es una mezcla de las dos cosas?

**Comentario.** La primera mitad del pasaje es una descripción exacta de un sistema dinámico. Que el estado presente sea "el efecto de su estado anterior y la causa del que va a seguir" es lo que garantiza el teorema de existencia y unicidad de la clase 01: si f es suave, el estado en un instante determina el estado en todos los demás, hacia el futuro y hacia el pasado. La inteligencia de Laplace es alguien que conoce f, conoce el estado inicial con precisión infinita y puede resolver la ecuación sin error. Ninguna de esas tres cosas está al alcance de una persona ni de una computadora, y por eso Laplace dice que el espíritu humano solo ofrece un "débil esbozo" de ella.

Esta clase trata de la tercera condición. Una simulación no resuelve la ecuación: avanza a pasos y comete un error en cada uno, como viste con Euler y con RK4. El cálculo de Clairaut es un ejemplo histórico de eso mismo. Con la ayuda del astrónomo Jérôme Lalande y de la calculista Nicole-Reine Lepaute, Clairaut integró a mano, durante meses, el efecto de Júpiter y de Saturno sobre la órbita del cometa, avanzando a pasos, más o menos como lo harías con un método de esta clase. El cometa pasó por el perihelio el 13 de marzo de 1759, alrededor de un mes antes de la fecha calculada, un error pequeño para una órbita que tarda unos 76 años en recorrerse. Acertó porque el problema era benigno: las perturbaciones son pequeñas y los errores de cada paso no se amplificaron de manera dramática.

Ahí está la clave de la cuarta pregunta. Un error pequeño en el estado inicial se comporta según la dinámica cerca de la solución. En x′ = x, dos soluciones que empiezan a distancia ε están a distancia ε eᵗ en el tiempo t, así que el error crece exponencialmente: un error de una millonésima se convierte en casi 500 en el tiempo 20. En x′ = −x, en cambio, el error se encoge: el sistema olvida sus condiciones iniciales y la predicción se vuelve más fácil con el tiempo. En una dimensión, el crecimiento exponencial solo dura mientras la solución se aleja de un punto fijo inestable; después la solución llega a un punto estable y el error deja de crecer. Pero en los sistemas caóticos de la clase 04 el crecimiento exponencial no termina nunca, y entonces hay un horizonte más allá del cual ninguna precisión práctica alcanza para predecir. Henri Poincaré lo vio con claridad a principios del siglo XX, y su texto es la lectura de esa clase.

La última frase del pasaje es menos citada, pero es la que Laplace quería defender. Si el universo es determinista, el azar no existe en las cosas, sino en lo que sabemos de ellas, y la probabilidad es la manera racional de razonar con un conocimiento incompleto. Una simulación numérica es una mezcla parecida: lo que se conoce es la ecuación y el método, y lo que se ignora es el tamaño exacto del error. Por eso un buen resultado numérico siempre viene con una estimación de su error, como las de las secciones 10 y 11.

## 9. Una historia breve: de Euler a Runge y Kutta

El método de la sección 2 aparece en el tratado de cálculo integral que Leonhard Euler publicó entre 1768 y 1770. Euler lo presentó como una manera de aproximar soluciones de ecuaciones que no se pueden integrar con fórmulas, y observó que la aproximación mejora cuando el paso se hace más pequeño. Durante más de un siglo, sin embargo, los astrónomos prefirieron otros métodos, basados en tablas de diferencias de los valores ya calculados, porque eran más eficientes para el trabajo a mano.

La idea de evaluar la velocidad varias veces dentro de cada paso es de finales del siglo XIX. En 1895, el matemático alemán Carl Runge publicó un artículo en el que construyó métodos de este tipo imitando las reglas de integración del punto medio y del trapecio. En 1900, Karl Heun extendió el método, y en 1901 Wilhelm Kutta publicó un estudio sistemático de las condiciones que deben cumplir los coeficientes para que un método tenga un orden dado. En ese trabajo de Kutta aparece el RK4 de la sección 5, con sus pesos 1, 2, 2 y 1, junto con otras variantes del mismo orden. Desde entonces, a toda esta familia se le llama métodos de Runge–Kutta. En la década de 1960, el matemático neozelandés John Butcher desarrolló una teoría algebraica completa de estos métodos, y la tabla con la que hoy se escriben sus coeficientes lleva su nombre.

## 10. Error local, error global y extrapolación de Richardson

Hay que distinguir dos errores. El **error local** es el que se comete en un solo paso, suponiendo que el paso empieza en el valor exacto. El **error global** es la diferencia entre el resultado final y la solución verdadera, después de todos los pasos. Para Euler en x′ = x con un paso de Δt = 0.1, el error local es e^0.1 − 1.1, unas 0.0052, muy cerca de Δt²/2 = 0.005, como predice la serie de Taylor. El error global en t = 1 es 0.1245, unas 24 veces más grande, porque se sumaron diez errores locales y cada uno se amplificó en los pasos siguientes. En general, un método con error local de tamaño Δt^(p+1) tiene error global de tamaño Δt^p. El orden de un método se refiere al error global.

Saber el orden permite algo muy útil: estimar el error sin conocer la solución exacta. Llama A(Δt) al resultado con paso Δt. Si el método es de orden p, entonces A(Δt) ≈ x + C Δt^p para alguna constante C desconocida. Con dos resultados, uno con Δt y otro con Δt/2, se puede eliminar C. El resultado es la **extrapolación de Richardson**, que lleva el nombre del meteorólogo inglés Lewis Fry Richardson, quien la usó y la popularizó a principios del siglo XX:

$$
x \approx \frac{2^p\, A(\Delta t/2) - A(\Delta t)}{2^p - 1},
\qquad
x - A(\Delta t/2) \approx \frac{A(\Delta t/2) - A(\Delta t)}{2^p - 1}.
$$

La primera fórmula mejora el resultado; la segunda estima el error del mejor de los dos. Con Euler en x′ = x, A(0.1) = 2.59374 y A(0.05) = 2.65330. Como p = 1, la extrapolación da 2 · 2.65330 − 2.59374 = 2.71286, con un error de 0.0054 en lugar de 0.065: doce veces mejor, sin un solo paso adicional. Y la estimación del error de A(0.05) es 2.65330 − 2.59374 = 0.0596, muy cerca del error verdadero, 0.0650. Lo importante es que la estimación no usó el valor de e. En un problema sin solución exacta, que es el caso normal, es la única manera de saber qué tan confiable es el resultado.

## 11. Elegir el paso de manera automática

Un paso fijo desperdicia trabajo. Donde la solución cambia despacio, un paso grande basta; donde cambia rápido, hace falta uno pequeño. Los programas modernos eligen el paso solos, y lo hacen con la idea de la sección anterior: en cada paso calculan dos aproximaciones de distinta precisión, usan su diferencia como estimación del error local y ajustan el paso.

La manera más simple es dar un paso de tamaño Δt y, por separado, dos pasos de tamaño Δt/2, y comparar. La manera más usada es más eficiente: los **pares encajados**, como los de Erwin Fehlberg, de 1969, y de John Dormand y Peter Prince, de 1980, combinan las mismas evaluaciones de f de dos maneras distintas para obtener a la vez una aproximación de orden 4 y otra de orden 5. Su diferencia estima el error sin evaluaciones extra. El programa compara esa estimación con una **tolerancia** que elige el usuario. Si el error es mayor, rechaza el paso y lo repite con uno más pequeño; si es menor, lo acepta y prueba uno más grande en el siguiente. Para un método cuyo error local es de tamaño Δt^(q), el paso nuevo se elige aproximadamente como

$$
\Delta t_{\text{nuevo}} = 0.9\,\Delta t \left(\frac{\text{tolerancia}}{\text{error estimado}}\right)^{1/q},
$$

donde el factor 0.9 es un margen de seguridad para no quedar justo en el límite.

El método `RK45` de la función `solve_ivp` de SciPy, el que usa por omisión, es el par de Dormand y Prince. Sus tolerancias por omisión son modestas, de 10⁻³ en error relativo, así que en un trabajo serio conviene fijarlas de manera explícita y comprobar que el resultado no cambia al hacerlas más estrictas. Ese es el equivalente automático de dividir el paso entre dos.

## 12. Métodos implícitos: Euler hacia atrás

La sección 6 mostró que Euler explota en x′ = −10x si el paso es mayor que 0.2. Hay una variante que no tiene ese problema. En lugar de usar la velocidad al principio del paso, el **método de Euler implícito**, o hacia atrás, usa la velocidad al final:

$$
x_{n+1} = x_n + \Delta t\, f(x_{n+1}).
$$

El estado nuevo aparece en los dos lados, así que hay que resolver una ecuación en cada paso. Para x′ = λx la ecuación es lineal y la solución es xₙ₊₁ = xₙ / (1 − λΔt). Si λ es negativo, el denominador es mayor que 1 para cualquier paso, así que el estado siempre decae, sin oscilar y sin explotar. Con λ = −10 y Δt = 0.25, el paso que hacía explotar a Euler, el factor es 1/3.5 y la sucesión es 0.2857, 0.0816, 0.0233 y 0.0067: decae hacia 0, como la solución verdadera.

Eso no significa que el resultado sea preciso. La solución exacta en t = 0.25 es e^(−2.5), unas 0.082, y el método da 0.2857. Euler implícito sigue siendo de orden 1; lo único que garantiza es que el error no crece sin control. Esa es justo la propiedad que importa en los sistemas rígidos. Cuando un sistema tiene una parte muy rápida que decae enseguida y otra lenta que interesa, la parte rápida obliga a un método explícito a dar pasos diminutos durante toda la simulación, aunque después de un instante ya no haga nada. Un método implícito puede usar pasos adaptados a la parte lenta y dejar que la rápida decaiga sola.

El precio es resolver una ecuación en cada paso. Cuando f no es lineal, se usa el método de Newton, que necesita la derivada de f. Para un sistema de muchas variables, eso significa resolver un sistema de ecuaciones lineales en cada paso, y por eso los métodos implícitos se reservan para los problemas que de verdad son rígidos. El módulo 06 vuelve a este tema con sistemas de varias variables.

## 13. Ejercicios

1. Haz a mano tres pasos de Euler con Δt = 0.1 para x′ = −2x, x(0) = 1. Compara con la solución exacta e^(−2t) en t = 0.3.
2. Si el error de un método baja de 8 × 10⁻³ a 1 × 10⁻³ al dividir el paso entre 2, ¿de qué orden es?
3. Haz a mano un paso del método del punto medio con Δt = 1 para x′ = x, x(0) = 1.
4. Para x′ = −50x, ¿cuál es el paso más grande con el que Euler no explota?
5. En el código, integra x′ = x − x³ desde x(0) = 0.1 hasta t = 10 con Euler y con RK4 usando Δt = 0.5. ¿Llegan los dos a 1?
6. ¿Por qué no basta con usar Δt muy pequeño con Euler para todo? Da dos razones.
7. Con Euler en x′ = x, los resultados en t = 1 son 2.59374 con Δt = 0.1 y 2.65330 con Δt = 0.05. Sin usar el valor de e, estima el error del segundo resultado y mejóralo con la extrapolación de Richardson. Después compara con e.
8. Aplica cuatro pasos de Euler implícito con Δt = 0.1 a x′ = −50x, x(0) = 1. ¿Qué pasaría con Euler explícito con el mismo paso?
9. En x′ = x, el estado inicial tiene un error de 10⁻⁶. ¿De qué tamaño es el error en t = 20? ¿Y en x′ = −x? Relaciona tu respuesta con la inteligencia de Laplace.
10. Calcula el error local de un paso de Euler en x′ = x, empezando en x = 1, con Δt = 0.1 y con Δt = 0.05. ¿Entre cuánto se divide al dividir el paso entre dos? ¿Por qué el error global se divide solo entre 2?


## 14. Respuestas razonadas

1. Cada paso multiplica por 1 − 0.2 = 0.8: x = 0.8, 0.64 y 0.512. La solución exacta es e^(−0.6) ≈ 0.5488, así que el error es 0.037.
2. El error se dividió entre 8 = 2³: el método es de orden 3.
3. k₁ = 1, el medio paso llega a 1.5, k₂ = 1.5 y x = 1 + 1 · 1.5 = 2.5. El error, 0.22, queda entre el de Euler con dos pasos y el de RK4 con uno.
4. Δt < 2/50 = 0.04.
5. Los dos llegan a 1: este sistema es tranquilo y Δt = 0.5 está dentro del límite de estabilidad, porque cerca de 1 la derivada vale −2 y el límite es 2/2 = 1. Con Δt = 1.2, Euler ya no se acerca bien a 1.
6. Primero, el costo: para dividir el error de Euler entre 1000 hay que dar 1000 veces más pasos. Segundo, con millones de pasos, los errores de redondeo de la computadora se acumulan y llega un momento en que reducir el paso empeora el resultado.
7. Con p = 1, el error estimado de A(0.05) es 2.65330 − 2.59374 = 0.05956, y la extrapolación da 2 · 2.65330 − 2.59374 = 2.71286. Comparado con e ≈ 2.71828, el error verdadero de A(0.05) es 0.0650, cerca de lo estimado, y el valor extrapolado tiene un error de solo 0.0054.
8. Cada paso divide entre 1 + 50 · 0.1 = 6, así que los valores son 1/6, 1/36, 1/216 y 1/1296, es decir 0.1667, 0.0278, 0.0046 y 0.0008. Con Euler explícito, el factor sería 1 − 5 = −4, fuera del límite de 0.04 del ejercicio 4: los valores serían −4, 16, −64 y 256, y la simulación explotaría.
9. En x′ = x, el error se multiplica por e²⁰, unos 4.85 × 10⁸, así que llega a unos 485: más grande que la solución en muchos instantes anteriores. En x′ = −x se multiplica por e⁻²⁰ y queda en unos 2 × 10⁻¹⁵, más pequeño que el error de redondeo de la computadora. La inteligencia de Laplace necesita precisión infinita justo en los sistemas que amplifican los errores; en los que los encogen, una precisión modesta basta para predecir muy lejos.
10. Con Δt = 0.1, el error local es e^0.1 − 1.1 ≈ 0.00517; con Δt = 0.05, es e^0.05 − 1.05 ≈ 0.00127. Se divide entre algo más de 4, porque es de tamaño Δt²/2. El error global se divide solo entre 2 porque, con el paso a la mitad, hay el doble de pasos: el doble de errores locales, cada uno cuatro veces más pequeño.


## 15. Conexión con la investigación

Toda simulación del cerebro, desde una neurona de Hodgkin–Huxley hasta redes de millones de neuronas, depende de estas decisiones. Los simuladores como NEURON y Brian dejan elegir el método y el paso, y un paso mal elegido puede crear espigas que no existen o perder las que sí. En el curso [Neurocomputación desde Cero](https://wowito68.github.io/neuro-desde-cero/neurona/hodgkin-huxley/) usamos Euler con pasos de centésimas de milisegundo justo por eso: las corrientes de sodio cambian en una escala de tiempo muy rápida. Las bibliotecas modernas, como `solve_ivp` de SciPy, eligen el paso solas, haciendo grande el paso donde la solución es suave y pequeño donde cambia rápido.

La pregunta de Laplace también está viva. En la predicción del tiempo, que fue el problema que llevó a Richardson a intentar el primer pronóstico numérico, hecho a mano en la década de 1910, hoy no se corre una sola simulación, sino un **ensamble** de decenas de simulaciones con estados iniciales ligeramente distintos. La dispersión entre ellas es una estimación de la incertidumbre del pronóstico, y es exactamente la mezcla de conocimiento e ignorancia de la que habla Laplace: la física se conoce bien, pero el estado inicial de la atmósfera solo se conoce con error, y ese error crece. En neurociencia computacional pasa algo parecido con las redes de neuronas: dos simulaciones de la misma red con pasos distintos pueden dar espigas en tiempos diferentes, y los investigadores comparan estadísticas, como la frecuencia de disparo, en lugar de trayectorias individuales.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Laplace, *Essai philosophique sur les probabilités*, edición de 1840, en Wikisource](https://fr.wikisource.org/wiki/Essai_philosophique_sur_les_probabilit%C3%A9s/1a) — el capítulo "De la probabilité", con el pasaje de la inteligencia y el del cometa de Halley (francés).
- [Laplace, *A Philosophical Essay on Probabilities*, en Project Gutenberg](https://www.gutenberg.org/ebooks/58881) — la traducción inglesa de 1902 del mismo libro (inglés).

**Gratuitos**

- [Fjordholm, *Numerical methods for ordinary differential equations*, Universidad de Oslo (PDF)](https://uio.no/studier/emner/matnat/math/MAT3440/v18/pensumliste/numerical_methods.pdf) — notas cortas sobre Euler, sistemas rígidos y métodos de Runge–Kutta con su orden y estabilidad (inglés).
- [MIT OpenCourseWare, 18.03 Differential Equations](https://ocw.mit.edu/courses/18-03-differential-equations-spring-2010/) — incluye una introducción a los métodos numéricos con ejemplos (inglés).

**Libro comercial opcional**

- Hairer, Nørsett y Wanner, *Solving Ordinary Differential Equations I* — la referencia clásica de los métodos de Runge–Kutta, con su historia y con los pares encajados de paso adaptativo (inglés).
