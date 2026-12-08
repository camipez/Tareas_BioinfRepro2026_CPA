# Tarea 3.3 — Predicción de complejos proteína-ligando

**Curso:** Bioinformática e investigación reproducible para análisis genómicos  **Sesión 3.3:** Predicción de complejos proteína-ligado  **Estudiante:** Camila Astorga  **Profesor:** Pablo Villalobos Navarro  **Institución:** Facultad de Ciencias Químicas y Farmacéuticas, Universidad de Chile
**Fecha:** 07-12-2026  **Repositorio:** <https://github.com/camipez/Tareas_BioinfRepro2026_CPA>

---

## Objetivos

### Objetivo general

Predecir la estructura del complejo entre la proteína adaptadora GRB2 y un inhibidor con Boltz-2, y la estructura de GRB2 sola con AlphaFold3, y evaluar la confiabilidad de ambos modelos con los puntajes de pLDDT, PAE y Binding Affinity Likelihood.

### Objetivos específicos

- Generar la predicción del complejo GRB2-inhibidor con el servidor de Boltz-2 implementado por NVIDIA, usando la secuencia de GRB2 (UniProt P62993) y el código CCD del inhibidor (ZLY).
- Evaluar la confiabilidad del complejo predicho con el pLDDT por residuo y el Binding Affinity Likelihood entregados por Boltz-2.
- Generar la predicción de la estructura de GRB2 sola con AlphaFold3.
- Comparar la confiabilidad de las predicciones de AlphaFold3 y Boltz-2 para GRB2 utilizando los puntajes pLDDT y PAE.
- Determinar si el sitio de unión del inhibidor en GRB2 es una región estructuralmente confiable.

---

## Contenido de este directorio

| Ruta | Contenido |
|---|---|
| `README.md` | Este informe |
| [`figuras/`](figuras/) | Capturas citadas en este informe |

---

## Desarrollo

### Pregunta 1 — Predicción del complejo GRB2-ZLY con Boltz-2

>*La proteína adaptadora GRB2 es una proteína multidominio involucrada en numerosas cascadas de señalización celular. Prediga utilizando Boltz-2 (http://build.nvidia.com/mit/boltz2) la estructura del complejo de GRB2-inhibidor (ácido (4-{(10R,11E,14S,18S)-18-(2-amino-2-oxoetil)-14-[(naftalen-1-il)metil]-8,17,20-trioxo-7,16,19-triazaspiro[5.14]icos-11-en-10-il}fenil)acético. Utilice el código CCD: ZLY para el inhibidor y la secuencia proteica de GRB2 disponible en Uniprot (código: P62993).*

#### Metodología

La secuencia canónica de GRB2 se descargó desde UniProt (accesión P62993, 217 residuos) y se cargó como entidad proteica en el formulario de Boltz-2. El inhibidor se ingresó como entidad de tipo ligando con el código CCD `ZLY`. Se activó el cálculo de afinidad seleccionando la cadena del ligando y la predicción se ejecutó sin MSA ni plantillas estructurales.

#### a) Captura de la predicción (5 pt)

>*Copie una captura de imagen de la predicción.*

![Figura 1. Interfaz y resultado del complejo GRB2-ZLY en Boltz-2. El panel de salida muestra IC50 = 8.13 y Binding Affinity Likelihood = 0.60, junto con la estructura 3D del complejo coloreada por pLDDT.](figuras/figura_1.png)

![Figura 2. Vista centrada del sitio de unión del complejo predicho. El inhibidor ZLY se observa en naranjo, alojado en un bolsillo de GRB2.](figuras/figura_2.png)

#### b) Confiabilidad de la predicción (2.5 pt)

>*Explique brevemente si la predicción del complejo proteína-inhibidor es confiable basándose en el test de distancias locales (pLDDT) y en la probabilidad de unión (Affinity Likelihood).*

El módulo de afinidad entregó IC50 = 8.13 y Binding Affinity Likelihood = 0.60.

El pLDDT es el test de distancias locales por residuo, un puntaje que evalúa la correctitud de las distancias locales de cada residuo sin requerir superposición estructural tipo RMSD. La escala define cuatro rangos, muy alto para pLDDT mayor a 90 en azul, confiado entre 70 y 90 en celeste, bajo entre 50 y 70 en amarillo, y muy bajo bajo 50 en naranjo.

En las figuras 1 y 2, GRB2 aparece predominantemente en amarillo-verde, lo que ubica a la mayoría de los residuos en la franja de confianza baja. Los residuos que rodean al ligando se mantienen en ese mismo rango, sin alcanzar el azul oscuro. La geometría local del bolsillo, por lo tanto, no se resuelve con la misma certeza que entregaría un pLDDT sobre 90, y los detalles finos de contacto residuo-ligando tienen una confianza limitada.

El Binding Affinity Likelihood es uno de los puntajes que entrega el módulo de afinidad de Boltz-2, con rango de 0 a 1. Un valor de 0.60 queda por encima de la mitad de la escala, de modo que el modelo se inclina a favor de la unión, pero con una confianza intermedia.

La lectura conjunta es que la predicción identifica una unión plausible y entrega una probabilidad de unión moderada, pero no alcanza la confianza suficiente para fijar con precisión la geometría del complejo.

---

### Pregunta 2 — Predicción de GRB2 con AlphaFold3

>*Prediga utilizando el servidor de AlphaFold-3 (http://alphafoldserver.com/) solo la estructura de GRB2. Recuerde que el servidor tiene capacidad limitada para el modelado de algunos ligandos, por lo que no es posible modelar la estructura del inhibidor.*

#### Metodología

La misma secuencia canónica de GRB2 (P62993, 217 residuos) se envió al servidor de AlphaFold3 en https://alphafoldserver.com como una única entidad proteica, sin ligandos ni plantillas. La semilla usada por el servidor fue 169737476.

#### a) Captura de la predicción (5 pt)

>*Copie una captura de imagen de la predicción de AlphaFold3.*

![Figura 3. Predicción de GRB2 por AlphaFold3 coloreada por pLDDT, con mapa de PAE a la derecha. La métrica global reportada es pTM = 0.69.](figuras/figura_3.png)

![Figura 4. Secuencia ingresada y semilla del job en AlphaFold3.](figuras/figura_4.png)

#### b) Confiabilidad y similitud entre los modelos de AlphaFold3 y Boltz-2 (1.5 pt)

>*Explique brevemente si los algoritmos de AlphaFold3 y Boltz-2 predicen modelos confiables y similares para toda la estructura de la proteína. Fundamente su respuesta utilizando los parámetros pLDDT y PAE de AlphaFold3 y pLDDT de Boltz-2.*

El pLDDT y el PAE evalúan cosas distintas. El pLDDT puntúa la correctitud de las distancias locales de cada residuo, mientras que el PAE evalúa la posición relativa de los aminoácidos y, por extensión, la orientación entre dominios. El PAE sirve para saber si los dominios están bien empacados internamente y también cómo se ubican unos respecto a otros.

En el modelo de AlphaFold3, el pTM global reportado es 0.69. El ipTM aparece como no definido porque esa métrica se usa para evaluar interfaces entre cadenas distintas, y GRB2 se modeló como una sola cadena. La estructura 3D de la figura 3 muestra dos lóbulos globulares casi completamente en azul oscuro, lo que ubica a esos residuos en el rango de pLDDT mayor a 90, conectados por un tramo corto en celeste, amarillo y naranjo con pLDDT descendente. El mapa de PAE presenta bloques verde oscuro a lo largo de la diagonal con errores de posición esperados bajos, y zonas fuera de esos bloques en verde más claro que indican mayor incertidumbre en la orientación entre dominios.

La comparación con Boltz-2 muestra una diferencia marcada en la confianza global. GRB2 en el complejo con ZLY aparece en Boltz-2 principalmente en amarillo-verde, con pLDDT entre 50 y 70, mientras que la misma proteína modelada sola por AlphaFold3 aparece casi completamente en azul oscuro, con pLDDT mayor a 90 en los lóbulos plegados. Ambos modelos concuerdan en la arquitectura general y en identificar los tramos conectores como regiones de menor confianza, pero AlphaFold3 resuelve la geometría interna con una certeza que Boltz-2 no alcanzó en esta corrida.

#### c) Confiabilidad estructural del sitio de unión del inhibidor (1 pt)

>*Considerando la estructura y la calidad de la predicción del sitio de unión del inhibidor en GRB2 predicho por Boltz-2 y la confiabilidad de la predicción de esa región en la estructura de GRB2 en AlphaFold-3, ¿es ese sitio una región estructuralmente confiable para la unión del inhibidor a GRB2?*

La región donde Boltz-2 ubica al inhibidor corresponde a uno de los lóbulos globulares de GRB2. En el modelo de AlphaFold3, esa misma región aparece en azul oscuro y forma parte de uno de los bloques diagonales del mapa de PAE con menor error de posición esperado. Es una zona con pLDDT mayor a 90 y PAE bajo, es decir, estructuralmente bien definida tanto a nivel local como en el empacado interno del dominio.

En Boltz-2, esa misma región cae en el rango amarillo-verde de pLDDT, con valores entre 50 y 70. La certeza estructural del bolsillo depende del modelo. AlphaFold3, sin el ligando, resuelve esa región con alta confianza, lo que indica que el sitio existe como estructura bien plegada en la proteína. Boltz-2, al incluir el ligando, muestra ese mismo sitio con menor certeza local, lo que afecta la precisión de la pose atómica predicha pero no contradice que la región sea un bolsillo real.

El sitio de unión es una región estructuralmente confiable para alojar un inhibidor según el modelo de AlphaFold3, y la predicción de Boltz-2 lo ubica ahí con una probabilidad de unión moderada. El sitio donde se une el ligando es confiable como región, pero la posición exacta en que queda acomodado no tanto. En esa parte Boltz-2 muestra menos confianza que en el resto de la proteína.

---

## Conclusión general

Esta tarea fue muy útil para entender cómo se usan en la práctica Boltz-2 y AlphaFold3, y cómo se leen los puntajes de pLDDT, PAE y Binding Affinity Likelihood. Al mismo tiempo, estuve bastante perdida al principio porque no pude conectarme a la clase, así que tuve que revisar los parámetros para interpretar lo que estaba haciendo.


