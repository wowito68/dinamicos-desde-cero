---
title: "01 · Del péndulo al plano de fase"
layout: default
nav_order: 1
permalink: /plano-lineal/del-pendulo-al-plano/
parent: "02 · Sistemas lineales en el plano"
---
# 01 · Del péndulo al plano de fase: dos variables y un campo de velocidades

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** el módulo 01 completo, sobre todo la línea de fase y los métodos de Euler y Runge–Kutta; derivadas de seno y coseno; multiplicar una matriz de 2 por 2 por un vector.

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

El módulo 01 terminó con una limitación: un sistema de una sola variable nunca oscila. La clase 01 lo explicó con la línea de fase, y la lectura de Malthus mostró un ciclo que no cabía en ese marco. Esta clase da el paso que falta: dos variables, un plano en lugar de una recta y un campo de flechas en lugar de una línea con signos. El ejemplo que la guía es el más antiguo de la física matemática, el péndulo.

Las secciones 1 a 6 construyen las ideas: cómo convertir una ecuación de segundo orden en un sistema de dos ecuaciones, qué es un campo vectorial, qué es un sistema lineal y cómo se resuelve a mano el oscilador armónico. Haz las cuentas de la sección 5 antes de correr el código de la sección 7. La sección 8 es una lectura de Galileo, de 1638, sobre los péndulos, en traducción propia desde el italiano. Las secciones 9 a 12 examinan con el plano de fase tres afirmaciones de Galileo: que las oscilaciones grandes y pequeñas duran lo mismo, que un péndulo solo acepta su propio ritmo y que el corcho se detiene antes que el plomo.

## Qué aprenderás

- Escribir una ecuación de segundo orden como un sistema de dos ecuaciones de primer orden.
- Dibujar e interpretar el campo vectorial de un sistema en el plano.
- Escribir un sistema lineal en forma matricial y encontrar sus puntos fijos.
- Resolver el oscilador armónico y reconocer sus trayectorias como elipses de energía constante.
- Linealizar el péndulo cerca de su posición de reposo y saber cuándo deja de valer la aproximación.
- Comparar el método de Euler, Runge–Kutta y el método del salto de rana en un oscilador, midiendo cuánto conserva cada uno la energía.
- Leer el texto de Galileo sobre los péndulos y comprobar con el código cuánto tiene de razón.
- Explicar con el plano de fase la resonancia y el efecto del amortiguamiento.

## 1. Intuición: una recta no basta para oscilar

En un sistema de una variable, x′ = f(x), el estado se mueve sobre una recta y su velocidad depende solo de dónde está. Si en un punto la velocidad es positiva, cada vez que el sistema pase por ahí irá hacia la derecha. Para volver hacia la izquierda tendría que pasar por un punto donde la velocidad cambie de signo, es decir, por un punto fijo, y en un punto fijo se quedaría detenido para siempre. Por eso una variable sola nunca oscila.

Un péndulo, en cambio, pasa por la vertical una vez hacia la derecha y otra hacia la izquierda, sin detenerse en ella. Si solo miramos el ángulo, en el mismo lugar el péndulo va a veces en un sentido y a veces en el otro. Lo que decide el sentido no es el ángulo, sino el ángulo junto con la velocidad. El estado del péndulo son dos números, y su lugar natural no es una recta sino un plano: el **plano de fase**, con el ángulo en un eje y la velocidad en el otro.

## 2. De una ecuación de segundo orden a un sistema

La segunda ley de Newton es una ecuación de segundo orden: la fuerza fija la aceleración, que es la segunda derivada de la posición. Para un resorte ideal con una masa, la fuerza es proporcional al desplazamiento y opuesta a él:

$$
x'' = -\omega^2 x,
$$

donde ω² es la constante del resorte dividida entre la masa. El truco que convierte esta ecuación en un sistema de primer orden es tomar la velocidad v = x′ como una variable nueva. Entonces

$$
x' = v, \qquad v' = -\omega^2 x.
$$

Las dos ecuaciones juntas dicen lo mismo que la original, pero ahora la velocidad de cambio del estado (x, v) depende solo del estado. Es la misma forma que en el módulo 01, con un vector en lugar de un número. El truco sirve para cualquier ecuación de orden n: se toman como variables la posición y sus primeras n − 1 derivadas, y se obtiene un sistema de n ecuaciones de primer orden. Por eso los métodos numéricos y la teoría de este curso se escriben siempre para sistemas de primer orden.

## 3. El campo vectorial y las trayectorias

Un sistema en el plano tiene la forma

$$
x' = f(x, y), \qquad y' = g(x, y).
$$

En cada punto (x, y) del plano se puede dibujar una flecha con componentes f y g: es la velocidad con la que el estado pasaría por ese punto. El conjunto de esas flechas es el **campo vectorial** del sistema. Una solución es una curva que en cada punto es tangente a la flecha que hay ahí; se le llama **trayectoria** u órbita. Dibujar el campo con una cuadrícula de flechas da una imagen de todas las soluciones a la vez, sin resolver nada, igual que la línea de fase en una dimensión.

Dos propiedades heredadas del módulo 01 organizan el dibujo. La primera: si f y g son suaves, por cada punto pasa exactamente una trayectoria, así que dos trayectorias nunca se cruzan. La segunda: los **puntos fijos** son los puntos donde f y g valen cero a la vez; ahí la flecha tiene largo cero y el estado se queda quieto. Lo que cambia respecto de la recta es que ahora una trayectoria puede rodear un punto fijo sin tocarlo, y volver a pasar por el mismo lugar: una curva cerrada. Esa es la oscilación que una recta no permitía.

Para el resorte, en el punto (1, 0) la flecha es (0, −ω²): la masa está a la derecha y quieta, y empieza a acelerar hacia la izquierda. En el punto (0, 1) la flecha es (1, 0): la masa pasa por el centro moviéndose hacia la derecha. En el punto (−1, 0) la flecha es (0, ω²). Las flechas giran en el sentido de las manecillas del reloj alrededor del origen, que es el único punto fijo.

## 4. Sistemas lineales y la forma matricial

El sistema del resorte es **lineal**: f y g son combinaciones de x e y sin términos como x² o sen x. Todo sistema lineal en el plano se escribe como

$$
\begin{pmatrix} x \\ y \end{pmatrix}' = \begin{pmatrix} a & b \\ c & d \end{pmatrix} \begin{pmatrix} x \\ y \end{pmatrix},
$$

o, en forma compacta, X′ = A X, donde X es el vector de estado y A una matriz de 2 por 2. Para el resorte, a = 0, b = 1, c = −ω² y d = 0.

Los sistemas lineales tienen dos propiedades que no tienen los demás. La primera es que el origen siempre es un punto fijo, y si el determinante ad − bc no es cero, es el único: los puntos fijos son las soluciones de A X = 0. La segunda es el **principio de superposición**: si X₁(t) y X₂(t) son soluciones, cualquier combinación c₁ X₁(t) + c₂ X₂(t) también lo es. Basta encontrar dos soluciones independientes para tenerlas todas. Las clases 02 y 03 de este módulo sacan de ahí una clasificación completa de los sistemas lineales del plano según su matriz. Esta clase se concentra en un solo caso, el más importante.

## 5. Ejemplo a mano: el oscilador armónico

Se puede comprobar derivando que

$$
x(t) = x_0 \cos \omega t + \frac{v_0}{\omega} \sin \omega t, \qquad v(t) = -x_0\, \omega \sin \omega t + v_0 \cos \omega t
$$

cumple el sistema y empieza en x(0) = x₀, v(0) = v₀. La solución se repite cada 2π / ω unidades de tiempo: ese es el **periodo**, y no depende de x₀ ni de v₀. Una oscilación grande y una pequeña tardan lo mismo. Esta propiedad, el **isocronismo**, es la que Galileo atribuyó a los péndulos en la lectura de la sección 8.

La forma de las trayectorias sale sin usar la solución. Multiplicando la primera ecuación por ω² x y la segunda por v y sumando,

$$
\frac{d}{dt}\left( \tfrac{1}{2} v^2 + \tfrac{1}{2}\omega^2 x^2 \right) = v v' + \omega^2 x x' = -\omega^2 x v + \omega^2 x v = 0.
$$

La cantidad E = v²/2 + ω² x²/2, la energía por unidad de masa, no cambia a lo largo de una trayectoria. Las curvas donde E es constante son elipses centradas en el origen, con semiejes √(2E) / ω en x y √(2E) en v. Cada trayectoria es una de esas elipses, recorrida en el sentido de las manecillas del reloj. El origen, rodeado de curvas cerradas, se llama **centro**.

Un caso concreto: con ω = 2, x₀ = 1 y v₀ = 0, la energía es E = 2, la masa oscila entre −1 y 1, su velocidad máxima es 2 y el periodo es π ≈ 3.14. La trayectoria es la elipse con semiejes 1 y 2.

## 6. La linealización del péndulo

Un péndulo simple, una masa en el extremo de un hilo de largo L, cumple

$$
\theta'' = -\frac{g}{L} \sin \theta,
$$

donde θ es el ángulo con la vertical y g la aceleración de la gravedad. Como sistema, θ′ = ω y ω′ = −(g / L) sen θ, con ω la velocidad angular. No es lineal, por el seno. Pero cerca del reposo el ángulo es pequeño, y sen θ ≈ θ: con 20°, que son 0.349 radianes, el seno vale 0.342, un 2 % menos. Con esa aproximación el péndulo se vuelve un oscilador armónico con ω² = g / L, y su periodo es

$$
T_0 = 2\pi \sqrt{\frac{L}{g}}.
$$

Reemplazar un sistema por su aproximación lineal cerca de un punto fijo se llama **linealizar**, y es la herramienta central del módulo 03. La aproximación dice dos cosas que Galileo ya sabía: el periodo no depende de la masa, y es proporcional a la raíz del largo. Un hilo cuatro veces más largo tarda el doble. Lo que la aproximación no puede decir es qué pasa cuando el ángulo no es pequeño. Eso lo calcula el código.

## 7. Ejemplo en Python sin dependencias

El programa hace dos cosas. Primero integra el oscilador con ω = 2 durante 50 unidades de tiempo, con paso 0.05, con tres métodos, y compara la energía final con la inicial. Después mide el periodo del péndulo completo, con el seno, para varias amplitudes, y lo divide entre el periodo de las oscilaciones pequeñas.

```python
import math

W = 2.0  # frecuencia angular, rad/s

def campo(x, v):
    """Oscilador armónico: x' = v, v' = -W² x."""
    return v, -W * W * x

def energia(x, v):
    return 0.5 * v * v + 0.5 * W * W * x * x

def euler(x, v, h):
    dx, dv = campo(x, v)
    return x + h * dx, v + h * dv

def rk4(x, v, h):
    k1 = campo(x, v)
    k2 = campo(x + h / 2 * k1[0], v + h / 2 * k1[1])
    k3 = campo(x + h / 2 * k2[0], v + h / 2 * k2[1])
    k4 = campo(x + h * k3[0], v + h * k3[1])
    return (x + h / 6 * (k1[0] + 2 * k2[0] + 2 * k3[0] + k4[0]),
            v + h / 6 * (k1[1] + 2 * k2[1] + 2 * k3[1] + k4[1]))

def salto_de_rana(x, v, h):
    """Medio paso en la velocidad, paso entero en la posición, medio paso en la velocidad."""
    v = v + h / 2 * campo(x, v)[1]
    x = x + h * v
    v = v + h / 2 * campo(x, v)[1]
    return x, v

def simular(metodo, h=0.05, t_final=50.0):
    x, v = 1.0, 0.0
    for _ in range(round(t_final / h)):
        x, v = metodo(x, v, h)
    return energia(x, v) / energia(1.0, 0.0)

for nombre, metodo in (("Euler", euler), ("RK4", rk4), ("salto de rana", salto_de_rana)):
    print(nombre, round(simular(metodo), 6))
# Euler 20959.155638
# RK4 0.999986
# salto de rana 0.999448   (energía final entre energía inicial, tras 1000 pasos)

def periodo_pendulo(amplitud_grados, h=1e-4):
    """Tiempo entre dos pasos sucesivos por la vertical, multiplicado por 2, con g/L = 1."""
    th, w, t = math.radians(amplitud_grados), 0.0, 0.0
    cruces = []
    while len(cruces) < 2:
        th_viejo = th
        w += h / 2 * (-math.sin(th))
        th += h * w
        w += h / 2 * (-math.sin(th))
        t += h
        if th_viejo > 0 >= th or th_viejo < 0 <= th:
            cruces.append(t - h * th / (th - th_viejo))
    return 2 * (cruces[1] - cruces[0]) / (2 * math.pi)

for a in (4, 20, 50, 90, 170):
    print(a, round(periodo_pendulo(a), 4))
# 4 1.0003
# 20 1.0077
# 50 1.0498
# 90 1.1803
# 170 2.4394   (amplitud en grados, periodo entre el de oscilaciones pequeñas)
```

Los resultados de la primera parte son una advertencia. El método de Euler multiplica la energía por 1 + ω²h² en cada paso, exactamente: con ω = 2 y h = 0.05, por 1.01. Después de mil pasos la energía es casi 21,000 veces la inicial, y la trayectoria simulada es una espiral que se aleja del origen, cuando la verdadera es una elipse. Runge–Kutta de orden 4 conserva la energía con cinco cifras. El **salto de rana**, que actualiza la velocidad y la posición en pasos alternados, comete un error de energía mayor, de 5 diezmilésimas, pero ese error no crece: oscila alrededor de cero durante millones de pasos. Por esa propiedad, que se llama simplecticidad, es el método preferido para simular órbitas planetarias y moléculas durante tiempos muy largos.

La segunda parte responde la pregunta de la sección 6. Con 4° de amplitud, el periodo es solo 0.03 % mayor que el de las oscilaciones pequeñas. Con 20° es 0.8 % mayor, con 50° un 5 %, con 90° un 18 % y con 170°, casi de cabeza, dos veces y media. El péndulo no es isócrono: las oscilaciones grandes tardan más. Para amplitudes de pocos grados la diferencia es tan pequeña que habría sido imposible medirla con los relojes de 1638.

## 8. Lectura: Galileo, *Discursos y demostraciones matemáticas en torno a dos nuevas ciencias*

**Contexto.** Galileo Galilei publicó su último libro en 1638, en Leiden, cuando ya estaba condenado por la Inquisición a arresto domiciliario y casi ciego. Está escrito como un diálogo entre tres personajes durante cuatro jornadas: Salviati, que habla por Galileo; Sagredo, un aficionado inteligente; y Simplicio, defensor de la física de Aristóteles. Las dos ciencias nuevas del título son la resistencia de los materiales y el movimiento. Al final de la primera jornada, la discusión sobre la caída de los cuerpos lleva a los péndulos, que Galileo había estudiado desde joven. Los fragmentos que siguen contienen tres afirmaciones que esta clase examina con el plano de fase.

> **Salviati.** Separado el péndulo de plomo, por ejemplo, cincuenta grados de la vertical y soltado desde ahí, corre, y pasando más allá de la vertical casi otros cincuenta describe el arco de casi cien grados; y volviendo por sí mismo hacia atrás describe otro arco un poco menor, y continuando sus vibraciones, después de un gran número de ellas, se reduce finalmente al reposo. Cada una de esas vibraciones se hace en tiempos iguales, tanto la de noventa grados como la de cincuenta, o de veinte, de diez o de cuatro. […] El mismo efecto hace el corcho que cuelga de un hilo igual de largo, salvo que en menor número de vibraciones llega al reposo, por ser menos apto, a causa de su ligereza, para vencer el obstáculo del aire; con todo, todas las vibraciones, grandes y pequeñas, se hacen en tiempos iguales entre sí, e iguales también a los tiempos de las vibraciones del plomo.
>
> […] En cuanto a la proporción de los tiempos de las vibraciones de móviles que cuelgan de hilos de diferente largo, esos tiempos están en la proporción subduplicada de los largos de los hilos, o queremos decir que los largos están en la proporción duplicada de los tiempos, es decir, son como los cuadrados de los tiempos: de modo que si queremos, por ejemplo, que el tiempo de una vibración de un péndulo sea el doble del tiempo de una vibración de otro, es necesario que el largo de su cuerda sea cuatro veces el largo de la cuerda de este.
>
> **Sagredo.** Entonces, si he entendido bien, podré saber rápidamente el largo de una cuerda que cuelga de cualquier altura muy grande, aunque el extremo de arriba, donde está atada, me fuera invisible, y solo se viera el extremo de abajo. Porque si ato aquí abajo un peso bastante grave a esa cuerda y hago que vaya vibrando de aquí para allá, y un amigo va contando algunas de sus vibraciones, y yo en el mismo tiempo voy contando las vibraciones que hace otro móvil colgado de un hilo de largo exactamente de un brazo, a partir de los números de vibraciones de estos péndulos, hechas en el mismo tiempo, encontraré el largo de la cuerda. […]
>
> **Salviati.** Antes que cualquier otra cosa hay que advertir que cada péndulo tiene el tiempo de sus vibraciones tan limitado y prefijado que es imposible hacerlo moverse con otro periodo que el suyo natural, único. Tome quien quiera en la mano la cuerda de la que cuelga el peso, e intente cuanto le plazca aumentar o disminuir la frecuencia de sus vibraciones: será trabajo perdido. Pero, al contrario, a un péndulo, aunque sea pesado y esté en reposo, con solo soplarle le daremos movimiento, y movimiento bastante grande si repetimos los soplos, pero con el ritmo que es propiamente el de sus vibraciones: si con el primer soplo lo hemos apartado de la vertical medio dedo, añadiéndole el segundo después de que, habiendo vuelto hacia nosotros, comenzaría la segunda vibración, le daremos movimiento nuevo, y así sucesivamente con otros soplos, pero dados a tiempo, y no cuando el péndulo viene hacia nosotros (pues así le estorbaríamos, y no le ayudaríamos), y siguiendo con muchos impulsos le daremos tal ímpetu que hará falta mucha más fuerza que la de un soplo para detenerlo.
>
> — Galileo Galilei, *Discorsi e dimostrazioni matematiche intorno a due nuove scienze*, jornada primera, Leiden, 1638, pp. 85–86 y 95–98 (traducción propia desde el italiano)

**Preguntas guía.**

1. Galileo afirma que las vibraciones de noventa, cincuenta, veinte, diez y cuatro grados duran lo mismo. Compara esa afirmación con los periodos que calculó el código de la sección 7.
2. Sagredo cuenta 20 vibraciones de la cuerda larga mientras él cuenta 240 de un hilo de un brazo. Con la ley de los cuadrados, ¿cuánto mide la cuerda? En el texto completo, Sagredo da el resultado: compruébalo.
3. ¿Qué diferencia hay, en el plano de fase, entre la trayectoria del plomo y la del corcho? Dibuja las dos.
4. Salviati dice que es imposible hacer que un péndulo oscile con otro periodo que el suyo, pero que con soplos dados a tiempo se le puede dar mucho movimiento. ¿Qué pasaría con soplos dados cada periodo y medio?
5. ¿Qué tiene que ver la afirmación sobre el plomo y el corcho con la caída de los cuerpos, el tema del que viene la discusión?

**Comentario.** Los tres fragmentos contienen tres afirmaciones de distinto valor. La primera, que todas las vibraciones duran lo mismo, es la que hizo famoso a Galileo, y es falsa en sentido estricto. La sección 7 muestra que una vibración de 90° tarda un 18 % más que una de 4°. Galileo afirma haberlo visto por experiencia, pero con péndulos de amplitudes grandes el aire los frena rápido, y sus medidas de tiempo, hechas con el pulso o con relojes de agua, no distinguían diferencias de pocos por ciento. La afirmación es verdadera, en cambio, para amplitudes pequeñas, y ahí está su enorme valor: es la razón por la que un péndulo puede marcar el tiempo. Christiaan Huygens construyó el primer reloj de péndulo en 1656 y mostró en 1673, en su *Horologium oscillatorium*, que una masa que se mueve sobre una cicloide, y no sobre un círculo, sí es exactamente isócrona.

La segunda afirmación, la ley de los largos, es exacta dentro de la aproximación lineal. El periodo es 2π √(L / g), así que el largo es proporcional al cuadrado del periodo y, para un tiempo fijo, inversamente proporcional al cuadrado del número de vibraciones. Si en el mismo tiempo un hilo de un brazo hace 240 vibraciones y la cuerda larga 20, la razón de los números es 12 y la de los largos es 144: la cuerda mide 144 brazos, que es el resultado que da Sagredo. Con el brazo florentino, de unos 58 cm, son unos 84 metros.

La tercera afirmación, la de los soplos, es una descripción precisa de la **resonancia**, un siglo y medio antes de que tuviera nombre. La sección 11 la reproduce con el código y muestra también la versión negativa: soplos dados con el ritmo equivocado no acumulan nada. Y la observación del corcho, que se detiene antes que el plomo aunque oscila con el mismo periodo, separa con claridad dos cosas que en el plano de fase son distintas: el periodo, que depende del largo, y el amortiguamiento, que depende de la resistencia del aire en relación con el peso. La pregunta 5 apunta al argumento central de Galileo: si el aire no frenara, el plomo y el corcho caerían igual, y sus péndulos oscilarían igual para siempre.

## 9. El periodo exacto del péndulo

Para el péndulo completo también hay una energía que se conserva. Multiplicando la ecuación por θ′ y usando ω para la velocidad angular, se llega a que

$$
E = \tfrac{1}{2}\, \omega^2 - \frac{g}{L} \cos \theta
$$

es constante. Si el péndulo se suelta en reposo desde un ángulo θ₀, la energía es −(g / L) cos θ₀, y despejando la velocidad en función del ángulo se puede escribir el tiempo de un cuarto de oscilación como una integral. El resultado se expresa con una función especial llamada integral elíptica completa de primera especie, K:

$$
\frac{T}{T_0} = \frac{2}{\pi}\, K\!\left(\sin \frac{\theta_0}{2}\right).
$$

Para amplitudes pequeñas, una buena aproximación es T / T₀ ≈ 1 + θ₀² / 16, con θ₀ en radianes. Con 20°, eso da 1.0076, y el código dio 1.0077. Con 90°, la aproximación da 1.154 y el valor exacto es 1.180: la fórmula sencilla deja de servir cuando el ángulo ya no es pequeño.

¿Cuánto importa esto para un reloj? Un día tiene 86,400 segundos. Si la amplitud de un péndulo de reloj cambia de 4° a 5°, por ejemplo porque el resorte que lo impulsa se va aflojando, el periodo cambia en (5² − 4²) / 16 en unidades de radianes al cuadrado, es decir, en (0.0873² − 0.0698²) / 16 ≈ 0.00017, y el reloj se atrasa unos 15 segundos por día. Para los relojeros del siglo XVIII era un error grave, y por eso los mejores relojes de péndulo trabajaban con amplitudes muy pequeñas y constantes.

## 10. La energía como mapa del plano de fase

La conservación de la energía da algo más que el periodo: da el dibujo completo del plano de fase del péndulo. Las trayectorias son las curvas de nivel de E. Para energías bajas, cerca del mínimo −g / L, esas curvas son casi elipses, como las del oscilador armónico: el péndulo oscila alrededor de la vertical. Para energías altas, el péndulo tiene velocidad suficiente para pasar por arriba, y gira sin parar en un sentido; sus trayectorias son curvas onduladas que no se cierran en el plano, aunque sí lo hacen si se recuerda que θ y θ + 2π son el mismo ángulo.

Entre las dos familias hay una curva frontera, la **separatriz**, de energía exactamente g / L, la del péndulo detenido de cabeza. Una trayectoria sobre la separatriz tarda un tiempo infinito en llegar arriba, y por eso el periodo de la sección 7 crece sin límite cuando la amplitud se acerca a 180°. El punto de arriba, θ = π, es un punto fijo, pero distinto del de abajo: cerca de él las trayectorias se acercan por dos direcciones y se alejan por otras dos. Es una **silla**, y su linealización, que es el tema de la clase 03, da θ″ ≈ (g / L)(θ − π), con un signo más que hace que las pequeñas desviaciones crezcan en lugar de oscilar.

Para pasar por arriba partiendo de la vertical, el péndulo necesita que su energía supere g / L. En la vertical, cos θ = 1, así que hace falta una velocidad angular mayor que 2 √(g / L). Para un péndulo de un metro, con g = 9.81 m/s², eso son 6.26 radianes por segundo, una velocidad de 6.26 m/s en la masa. Es la misma cuenta que hace quien empuja un columpio para dar la vuelta completa.

## 11. Empujar a tiempo: la resonancia

La afirmación de Salviati sobre los soplos se puede poner a prueba con un oscilador de periodo 1 segundo, con un poco de amortiguamiento, al que cada soplo le suma 0.01 a la velocidad. El código siguiente, independiente del de la sección 7, da 20 soplos con distintos intervalos y mide la amplitud en el momento en que tocaría el soplo siguiente. Después da cada vez más soplos a tiempo.

```python
import math

W = 2 * math.pi     # periodo natural de 1 segundo
B = 0.05            # amortiguamiento: x'' + B x' + W² x = 0
DV = 0.01           # cada soplo suma 0.01 a la velocidad

def paso(x, v, h):
    """Un paso de RK4 del oscilador amortiguado."""
    def f(x, v):
        return v, -B * v - W * W * x
    k1 = f(x, v)
    k2 = f(x + h / 2 * k1[0], v + h / 2 * k1[1])
    k3 = f(x + h / 2 * k2[0], v + h / 2 * k2[1])
    k4 = f(x + h * k3[0], v + h * k3[1])
    return (x + h / 6 * (k1[0] + 2 * k2[0] + 2 * k3[0] + k4[0]),
            v + h / 6 * (k1[1] + 2 * k2[1] + 2 * k3[1] + k4[1]))

def soplar(cada, soplos, h=0.001):
    """Da un soplo cada 'cada' segundos y devuelve la amplitud final."""
    x, v, t, siguiente, dados = 0.0, 0.0, 0.0, 0.0, 0
    amplitud = 0.0
    while dados < soplos or t < siguiente:
        if dados < soplos and t >= siguiente - 1e-12:
            v += DV
            dados += 1
            siguiente += cada
        x, v = paso(x, v, h)
        t += h
        amplitud = math.sqrt(x * x + (v / W) ** 2)
    return amplitud

for cada in (1.0, 1.1, 1.25, 1.5, 2.0):
    print(cada, round(soplar(cada, 20) * 1000, 2))
# 1.0 24.74
# 1.1 1.1
# 1.25 0.52
# 1.5 0.41
# 2.0 19.62   (segundos entre soplos, amplitud en milésimas tras 20 soplos)

# Con muchos soplos a tiempo, la amplitud deja de crecer.
for soplos in (10, 50, 200, 1000):
    print(soplos, round(soplar(1.0, soplos) * 1000, 2))
# 10 13.91
# 50 44.86
# 200 62.45
# 1000 62.87   (soplos a tiempo, amplitud en milésimas)
```

Con soplos cada segundo, justo el periodo natural, la amplitud después de 20 soplos es de 24.7 milésimas. Sin amortiguamiento sería 20 · 0.01 / 2π ≈ 31.8, porque cada soplo agrega lo mismo; el aire, aquí representado por el término B x′, se come una parte. Con soplos cada 1.1 segundos la amplitud es de 1.1 milésimas, veinte veces menos, y con soplos cada 1.25 o 1.5 segundos, apenas medio milésimo: los soplos llegan unas veces a favor y otras en contra, y se cancelan. Es exactamente lo que dice Salviati sobre los soplos dados "cuando el péndulo viene hacia nosotros". Con soplos cada 2 segundos, en cambio, la amplitud vuelve a crecer, hasta 19.6: soplar una vez cada dos oscilaciones también llega siempre a tiempo.

En el plano de fase, cada soplo es un salto vertical, porque cambia la velocidad sin cambiar la posición. Si llega cuando el estado está en el punto más bajo de la elipse, moviéndose en la misma dirección, el salto lleva el estado a una elipse más grande. Si llega en el punto opuesto, a una más pequeña. La resonancia es la acumulación de saltos que caen siempre en el mismo lado.

La segunda parte del código muestra que la amplitud no crece sin límite. Con 10 soplos llega a 13.9, con 50 a 44.9 y con 200 a 62.5, y con mil se queda en 62.9. Cada soplo añade lo mismo, pero el amortiguamiento quita una fracción de lo que hay, y esa fracción crece con la amplitud. La amplitud se estabiliza cuando lo que quita el aire en un periodo iguala lo que agrega un soplo. Para el oscilador de este código, ese equilibrio es de unas 64 milésimas en una cuenta aproximada. La clase 04 de este módulo estudia la resonancia con una fuerza que empuja de manera continua, y muestra que la amplitud máxima es inversamente proporcional al amortiguamiento.

## 12. El corcho se detiene antes: el amortiguamiento lineal

La observación de Galileo sobre el corcho y el plomo tiene una versión cuantitativa sencilla. Si al resorte se le añade una fricción proporcional a la velocidad, la ecuación es

$$
x'' + B\, x' + \omega^2 x = 0.
$$

La energía ya no se conserva: derivándola como en la sección 5, su ritmo de cambio es −B v², siempre negativo. Si el amortiguamiento es pequeño comparado con ω, el sistema sigue oscilando con un periodo casi igual al de antes, pero la amplitud decae como e^(−Bt/2). En el plano de fase, la elipse se convierte en una espiral que se cierra hacia el origen. El origen deja de ser un centro y pasa a ser un **foco estable**.

El tiempo que tarda la amplitud en reducirse a la mitad es 2 ln 2 / B. En el código de la sección 11, con B = 0.05, son unos 28 segundos, es decir, unas 28 oscilaciones. Para un péndulo de plomo y uno de corcho del mismo tamaño, el aire ejerce casi la misma fuerza de frenado, pero el corcho, unas 50 veces más ligero, sufre una desaceleración 50 veces mayor. Si el plomo tarda en reducir su amplitud a la mitad 500 oscilaciones, el corcho lo hace en unas 10. Galileo observó justo eso: el mismo periodo y muchas menos vibraciones antes del reposo.

Con un amortiguamiento grande, mayor que 2ω, el sistema ya no oscila: vuelve al reposo sin cruzar el centro, como una puerta con un buen amortiguador. La frontera, B = 2ω, se llama amortiguamiento crítico. Los tres comportamientos, centro, foco y retorno sin oscilación, son tres casos de una clasificación que la clase 03 hace completa a partir de la matriz del sistema.

## 13. Ejercicios

1. Escribe la ecuación x‴ + x′ − x = 0 como un sistema de tres ecuaciones de primer orden.
2. Dibuja a mano el campo vectorial del sistema x′ = y, y′ = x en los puntos (1, 0), (0, 1), (−1, 0), (0, −1), (1, 1) y (1, −1). ¿En qué se parece y en qué se diferencia del campo del resorte?
3. Escribe el sistema x′ = 3x − y, y′ = x + 2y en forma matricial. ¿Cuál es su único punto fijo? ¿Por qué es único?
4. Comprueba derivando que la solución de la sección 5 cumple las dos ecuaciones del oscilador.
5. Un oscilador con ω = 3 empieza en x = 0 con velocidad 6. ¿Cuál es su energía, su amplitud y su periodo?
6. ¿Cuánto debe medir un péndulo para que su periodo, en oscilaciones pequeñas, sea de 2 segundos? Usa g = 9.81 m/s².
7. Con la aproximación T / T₀ ≈ 1 + θ₀² / 16, ¿con qué amplitud el periodo de un péndulo es un 1 % mayor que el de las oscilaciones pequeñas?
8. En el método de Euler aplicado al oscilador, comprueba que la cantidad ω² x² + v² se multiplica por 1 + ω²h² en cada paso.
9. Cambia el segundo programa para que el soplo se dé cada 0.5 segundos. ¿Qué esperas que pase y por qué? Compruébalo.
10. Un péndulo de plomo reduce su amplitud a la mitad en 300 oscilaciones. Con el modelo de la sección 12, ¿cuánto vale B / ω? ¿Cuántas oscilaciones tardaría en reducirse a la décima parte?

## 14. Respuestas razonadas

1. Con x₁ = x, x₂ = x′ y x₃ = x″, el sistema es x₁′ = x₂, x₂′ = x₃, x₃′ = x₁ − x₂.
2. Las flechas son (0, 1) en (1, 0), (1, 0) en (0, 1), (0, −1) en (−1, 0), (−1, 0) en (0, −1), (1, 1) en (1, 1) y (−1, 1) en (1, −1). En el resorte las flechas giran alrededor del origen; aquí, en la diagonal donde x = y, apuntan hacia afuera, y en la diagonal donde x = −y apuntan hacia adentro. El origen no es un centro sino una silla, la misma forma que el punto de arriba del péndulo.
3. La matriz tiene filas (3, −1) y (1, 2). Su determinante es 3 · 2 − (−1) · 1 = 7, distinto de cero, así que la única solución de A X = 0 es el origen.
4. Derivando x(t) se obtiene −x₀ ω sen ωt + v₀ cos ωt, que es v(t). Derivando v(t) se obtiene −x₀ ω² cos ωt − v₀ ω sen ωt, que es −ω² x(t). En t = 0, x = x₀ y v = v₀.
5. E = 6² / 2 + 0 = 18. La amplitud es el x donde v = 0: ω² x² / 2 = 18, así que x = √(36) / 3 = 2. El periodo es 2π / 3 ≈ 2.09.
6. T₀ = 2π √(L / g) = 2 da L = g / π² ≈ 0.994 m. Es el "péndulo que bate segundos", con una oscilación de ida de un segundo, que se propuso en el siglo XVII como unidad de largo.
7. θ₀² / 16 = 0.01 da θ₀ = 0.4 radianes, unos 23°. Con la fórmula exacta el 1 % se alcanza con unos 22.8°, casi lo mismo.
8. Euler da x₁ = x + h v y v₁ = v − h ω² x. Entonces ω² x₁² + v₁² = ω²(x² + 2hxv + h²v²) + (v² − 2hω²xv + h²ω⁴x²) = (ω²x² + v²)(1 + h²ω²), porque los términos cruzados se cancelan.
9. Soplar cada medio periodo significa soplar alternadamente en los dos puntos opuestos de la trayectoria: un soplo empuja a favor y el siguiente en contra. Los efectos se cancelan casi por completo. El programa da unas 0.17 milésimas, más de cien veces menos que con soplos cada segundo, y menos de lo que deja un solo soplo, que es 1.6.
10. La amplitud decae como e^(−Bt/2). En 300 oscilaciones pasan 300 · 2π / ω de tiempo, así que B / 2 · 300 · 2π / ω = ln 2 y B / ω = ln 2 / (300 π) ≈ 0.00074. Para la décima parte hace falta un tiempo ln 10 / ln 2 ≈ 3.32 veces mayor: unas 1,000 oscilaciones.

## 15. Conexión con la investigación

El paso del péndulo al plano de fase es el origen de la mecánica analítica. Joseph-Louis Lagrange en 1788 y William Rowan Hamilton en 1834 reformularon la mecánica de Newton de manera que el estado de cualquier sistema mecánico es un punto en un espacio de posiciones y velocidades, o de posiciones y momentos, y la conservación de la energía organiza las trayectorias. Henri Poincaré, a fines del siglo XIX, hizo del dibujo de esas trayectorias un método general, el que este curso sigue. Hoy el plano de fase es la herramienta básica para estudiar cualquier sistema que oscila, desde los circuitos eléctricos hasta las neuronas, como en la clase 05 del curso de neurocomputación.

Los integradores que conservan la estructura del problema, como el salto de rana, son un campo activo de la matemática numérica. Ernst Hairer, Christian Lubich y Gerhard Wanner explicaron por qué funcionan: un método simplectico conserva exactamente una energía ligeramente modificada, y por eso su error no se acumula. Las simulaciones del sistema solar que llegan a cientos de millones de años, y las de dinámica molecular que siguen millones de átomos, dependen de esa propiedad. Y el péndulo de Galileo sigue vivo en los relojes: los relojes de péndulo de precisión del siglo XX, como el de William Shortt en 1921, llegaron a errores de pocos milisegundos por día antes de que los relojes de cuarzo y luego los atómicos los reemplazaran.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Galileo, *Discorsi e dimostrazioni matematiche intorno a due nuove scienze*, en Wikisource](https://it.wikisource.org/wiki/Discorsi_e_dimostrazioni_matematiche_intorno_a_due_nuove_scienze) — la edición de 1638 transcrita página por página; los péndulos están al final de la jornada primera (italiano).

**Gratuitos**

- [MIT OpenCourseWare, 18.03 Differential Equations](https://ocw.mit.edu/courses/18-03-differential-equations-spring-2010/) — las clases sobre ecuaciones de segundo orden y sistemas lineales cubren el oscilador armónico y el amortiguamiento (inglés).
- [Steven Strogatz, *Nonlinear Dynamics and Chaos*, clases en video](https://cosmolearning.org/courses/nonlinear-dynamics-chaos/) — las clases sobre sistemas lineales y el plano de fase siguen el mismo orden que este módulo (inglés).

**Libro comercial opcional**

- Strogatz, *Nonlinear Dynamics and Chaos* — el capítulo 5 trata los sistemas lineales del plano y el capítulo 6 el péndulo y la conservación de la energía (inglés).
