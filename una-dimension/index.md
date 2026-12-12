---
title: "01 · Dinámica en una dimensión"
layout: default
nav_order: 2
permalink: /una-dimension/
---
# 01 · Dinámica en una dimensión

Este módulo empieza por el caso más simple: una sola cantidad que cambia con el tiempo. Ahí ya aparecen casi todas las ideas del curso. Aprenderás a predecir el comportamiento a largo plazo sin resolver la ecuación, a simularla en la computadora sin engañarte con el error numérico, a reconocer cuándo un cambio pequeño en un parámetro cambia todo, y a ver cómo una regla muy simple, aplicada paso a paso, produce caos.

## Objetivos del módulo

Al terminar podrás encontrar los puntos fijos de un sistema en una dimensión y decidir si son estables, integrarlo con los métodos de Euler y Runge–Kutta midiendo su error, dibujar el diagrama de bifurcación de un sistema con un parámetro y calcular órbitas, ciclos y el exponente de Lyapunov del mapa logístico.

## Secuencia de clases

1. Flujos en la recta: puntos fijos y estabilidad.
2. Integración numérica: Euler, Runge–Kutta y el tamaño del error.
3. Bifurcaciones: cuando un parámetro cambia el comportamiento.
4. Mapas iterados: el mapa logístico, la duplicación de periodo y el caos.

## Convención de cada clase

Objetivos → intuición → definición → ejemplo a mano → código → ejercicios → respuestas → conexión con la investigación.

## Notación

x(t) es el estado en el tiempo t y su derivada se escribe dx/dt o x′. Un sistema en una dimensión es una ecuación x′ = f(x), donde f es una función conocida. Un punto fijo es un valor x\* con f(x\*) = 0. En los mapas iterados el tiempo avanza a saltos: el siguiente valor del estado es g aplicado al valor actual.

**Clases disponibles**

- [01 Flujos en la recta]({{ "/una-dimension/flujos-en-la-recta/" | relative_url }})
- [02 Integración numérica]({{ "/una-dimension/integracion-numerica/" | relative_url }})
- [03 Bifurcaciones]({{ "/una-dimension/bifurcaciones/" | relative_url }})
- [04 Mapas iterados y caos]({{ "/una-dimension/mapas-iterados/" | relative_url }})

Cada clase incluye lecturas gratuitas específicas y libros comerciales opcionales. No necesitas comprar libros para seguir el curso.

[Ir a la primera clase]({{ "/una-dimension/flujos-en-la-recta/" | relative_url }})
