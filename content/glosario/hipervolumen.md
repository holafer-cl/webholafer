---
title: Hipervolumen
date: 2026-12-10
date_creacion: 2026-12-06T00:25:56
author: Fer Díaz-González
type: glosario
version: 1.0.0
tags:
  - ecología
aliases: []
---

Región definida por más de tres dimensiones [^1]; subconjunto de un espacio definido por un conjunto de *n* ejes independientes —es decir, una forma geométrica *n*-dimensional— delimitada por un conjunto de puntos o por una función de hipervolumen $h(x)$ que mapea desde un espacio euclidiano *n*-dimensional hacia un espacio euclidiano unidimensional de valores no negativos [^2][^3].

- **Formulación geométrica y conjuntista clásica (Allaby, 2010; Blonder et al., 2014; Blonder, 2017) [^1][^2][^3]:**
  - **Espacio de *n* ejes independientes:** Propuesto originalmente por Hutchinson (1957) para describir el nicho fundamental de una especie, el hipervolumen se define dentro de un espacio constituido por *n* variables o ejes independientes (como recursos limitantes, temperatura, tamaño de alimento, parámetros de competencia, clima o rasgos funcionales) aplicable a distintos sistemas y escalas (individuos, poblaciones, especies, comunidades, clados o regiones).
  - **Forma geométrica y límites:** Corresponde a una forma geométrica *n*-dimensional (un conjunto de puntos dentro del espacio *n*-dimensional) cuyos límites indican las condiciones o valores adecuados que permiten la persistencia, crecimiento o reproducción del sistema considerado.
- **Formulación matemática unificada y casos de $h(x)$ (Blonder, 2017) [^2]:**
  - **Función de hipervolumen, frontera y volumen:** Se define como una función $h(x)$ con integral finita $H$ que asigna a combinaciones de valores en el [[dominio]] (región finita del espacio euclidiano *n*-dimensional) estados no negativos (por ejemplo, ausente/presente, raro/prevalente o improbable/probable), normalizable como función de densidad de probabilidad. La *frontera* queda definida por un conjunto de nivel $q$ de $h(x)$, y el *volumen* por el tamaño de la región encerrada por dicha frontera. **Las muestras de datos permiten estimar $h(x)$, pero los datos no definen por sí mismos la función de hipervolumen**.
  - **Caso binario frente a caso continuo:** Si $h(x)$ es binaria (valores 0 o 1, como «ausente» o «presente»), existe un único valor $q$ no nulo, la densidad es uniforme y la región equivale directamente a una forma geométrica *n*-dimensional donde todos los puntos son igualmente probables o adecuados (formulación original de Hutchinson). Si $h(x)$ adopta un rango continuo de valores, existen múltiples valores posibles de $q$ (múltiples fronteras, volúmenes y formas según el $q$ elegido), permitiendo describir variaciones de probabilidad dentro del hipervolumen.
- **Operaciones matemáticas independientes de escala y elección de ejes (Blonder et al., 2014) [^3]:**
  - **Geometría, conjuntos y muestreo:** La operacionalización de hipervolúmenes aborda tres problemas matemáticos básicos: (1) *geometría* (inferir forma global, volumen total y presencia o ausencia de huecos a partir de observaciones); (2) *operaciones de conjuntos* entre múltiples hipervolúmenes (grado de solapamiento y porción única de cada uno); y (3) *muestreo* en el espacio *n*-dimensional (determinar si un punto candidato se encuentra dentro o fuera del hipervolumen) (**Fig.1**).

<div align="center">
  <img src="hipervolumen_modelo-3d.gif" style="max-width: 100%; height: auto;" />
</div>

**Figura 1. Hipervolumen funcional tridimensional de especies arbóreas en el Nuevo Mundo.** Estás viendo un nicho tridimensional, el hipervolumen funcional de las especies arbóreas en los biomas templados (azul) o tropicales (rojo) del Nuevo Mundo. El hipervolumen solapado está en naranja. Ahora podemos determinar exactamente qué recursos y estrategias son únicos o compartidos en distintas partes del mundo.

[^1]: Allaby, M. (2010). *A Dictionary of Ecology*. Hypervolume. Oxford University Press. https://doi.org/10.1093/acref/9780199567669.001.0001
[^2]: Blonder, B. (2017). Hypervolume concepts in niche‐ and trait‐based ecology. *Ecography*, 41(9), 1441–1455. https://doi.org/10.1111/ecog.03187
[^3]: Blonder, B., Lamanna, C., Violle, C., & Enquist, B. J. (2014). The n‐dimensional hypervolume. *Global Ecology and Biogeography*, 23(5), 595–609. https://doi.org/10.1111/geb.12146