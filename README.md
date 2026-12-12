# Sistemas Dinámicos Computacionales desde Cero

Curso abierto de sistemas dinámicos con código: flujos en la recta, integración numérica, bifurcaciones, mapas iterados, planos de fase, ciclos límite y caos, con aplicaciones en neurociencia.

## Publicación

Cada clase es un Markdown con encabezado de Jekyll. El tema es Just the Docs, el mismo de [Neurocomputación desde Cero](https://wowito68.github.io/neuro-desde-cero/) y [Topología Computacional desde Cero](https://wowito68.github.io/topologia-desde-cero/). Las fórmulas se escriben entre `$$` y KaTeX las dibuja en el navegador. El flujo `.github/workflows/pages.yml` compila con Jekyll y publica en GitHub Pages en cada push a `main`.

Para activar la publicación la primera vez: `Settings → Pages → Build and deployment → Source: GitHub Actions`.

## Desarrollo local

- `bundle install && bundle exec jekyll serve`
- El código de las clases usa solo Python estándar: `python3` basta para ejecutarlo.
