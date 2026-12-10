# Tarea 4.1: Análisis de expresión diferencial con microarreglos

**Curso:** Bioinformática e investigación reproducible para análisis genómicos  **Unidad 4:** Análisis de expresión diferencial  **Estudiante:** Camila Astorga  **Profesor:** Ricardo Verdugo  **Institución:** Facultad de Ciencias Químicas y Farmacéuticas, Universidad de Chile  
**Fecha:** 10-12-2026  **Repositorio:** <https://github.com/camipez/Tareas_BioinfRepro2026_CPA>

---

## Objetivos

### Objetivo general

Aplicar el flujo de análisis de expresión diferencial del tutorial del curso a una muestra aleatoria de 5000 sondas de un experimento con microarreglos de corazón de ratón, para evaluar el efecto de la variación genética del cromosoma Y, el efecto de la castración y la diferencia en la respuesta a la castración entre genotipos.

### Objetivos específicos

- Determinar la expresión diferencial entre genotipos (B y BY).
- Determinar la expresión diferencial entre tratamientos (castrados e intactos).
- Evaluar si la respuesta al tratamiento difiere entre los dos genotipos, es decir, el efecto de la interacción.
- Seleccionar 5000 sondas al azar de la matriz completa y repetir el análisis con los criterios que pide la tarea.
- Evaluar el enriquecimiento de procesos biológicos de Gene Ontology en los genes con efecto de interacción.

---

## Enunciado 

1.Obtener la matriz completa de datos, disponible en el archivo Illum_data.txt. Asegúrese tarmbién usar el archivo de anotaciones MouseRef-8_annot_full.txt que contiene todas las 25697 sondas. Ambos archivos están disponibles en la carpeta del tutorial.

2. Importar la matriz en R, seleccionar aleatoriamente 5000 filas y exportar el subset de datos en un archivo plano separado por tabulaciones.

3. Ejecute este tutorial, pero con algunos cambios:

 i.usando su matriz de datos en vez de la usada en la demostración.

ii. En vez de considerar un transcrito presente si la sonda lo detectó en el 50% de las muestras de cualquier grupo experimental, hágalo cuando se detectó en al menos el 25% de las muestras de todos grupos experimentales.

iii. En vez de usar 200 permutaciones, use 500.

iv. En vez de usar un FDR 0.2, use uno de 0.19.

v. En vez de seleccionar un gen si cualquier sonda asociada al gen está seleccionada, hágalo solo cuando todas las sondas lo están.

4. Genere un reporte usando Markdown o Rmarkdown si usa Rstudio.

5. En este documento se explica cada comando del tutorial pero esto no es necesario en su reporte. Éste, debe estar enfocado al análisis de los datos. Muestre los comandos más importantes y enfóquese en los resultados y en su interpretación correcta.

---

## Contenido de este directorio

| Ruta | Contenido |
|---|---|
| [`figura/`](figura/) | Gráficos del análisis. |
| [`resultados/`](resultados/) | Tabla completa de resultados (`DE_results.csv`) y tabla de enriquecimiento (`GO_BP_Table.csv`). |

---

## Desarrollo

### Metodología

El diseño tiene 16 arreglos, con cuatro réplicas en cada uno de los cuatro grupos experimentales (B.C, B.I, BY.C y BY.I). El análisis siguió el orden del tutorial.

Primero se leyeron los datos crudos del subconjunto y se anotaron las sondas con `MouseRef-8_annot_full.txt`. Se eliminaron las sondas con calidad de alineamiento `Bad` o `No match` según la reanotación de las sondas Illumina. Con los valores p de detección de BeadStudio se consideró presente una sonda con p < 0.04, y se conservaron las que estaban presentes en al menos una de las cuatro réplicas (25 %) de cada grupo.

Los datos se normalizaron por cuantiles con `preprocessCore` y se ajustó con `maanova` el modelo `~Group`. Se probaron nueve contrastes (genotipo, tratamiento, interacción, genotipo dentro de cada tratamiento, tratamiento dentro de cada genotipo y dos comparaciones cruzadas) con la prueba F con varianza contraída,, 500 permutaciones de las muestras y corrección FDR con el método adaptativo de `adjPval`. El umbral fue FDR ≤ 0.19.

Para contar genes, cada sonda se asignó a su gen de EntrezGene y las sondas sin gen se contaron como genes independientes, como indica el tutorial. Un gen se consideró seleccionado solo si todas sus sondas lo estaban. Los conteos se representaron con diagramas de Venn de `limma`. Por último, se probó el enriquecimiento de procesos biológicos de GO en los genes con interacción con `topGO`, con la prueba exacta de Fisher.

### Resultados

#### Filtrado de sondas

Del subconjunto de 5000 sondas, 244 se descartaron por calidad (235 `Bad` y 9 `No match`) y quedaron 4756. El filtro de detección dejó 2218 sondas, que corresponden a 2072 genes (2066 con EntrezGene y 6 sondas sin anotación contadas como genes). De esos genes, 142 tienen más de una sonda.

![Intensidades crudas por arreglo y calidad de sonda](figura/boxplot_raw_probe_qc.png)

**Figura 1.** *Diagramas de caja de las intensidades crudas en escala log2 de cada uno de los 16 arreglos, separadas por calidad de sonda.*

#### Prueba de expresión diferencial

![Densidad de valores p](figura/P-values%20Hist.png)

**Figura 2.** *Densidad de los valores p de los contrastes de genotipo (Geno), tratamiento (Trt) e interacción (Int) para las 2218 sondas. Ptab es el valor p tabular, Pvalperm el valor p por permutación, F1 la prueba F convencional y Fs la prueba F con contracción de varianza.*

Con FDR ≤ 0.19, el número de sondas significativas por contraste fue el siguiente.

| Contraste | Sondas |
|---|---|
| Genotipo | 813 |
| Tratamiento | 843 |
| Interacción | 137 |
| Genotipo en intactos | 197 |
| Genotipo en castrados | 756 |
| Tratamiento en B | 358 |
| Tratamiento en BY | 778 |

#### Genes diferencialmente expresados

De los 2072 genes, 723 tuvieron efecto de genotipo, 764 efecto de tratamiento y 124 interacción. Otros 849 genes no se seleccionaron en ningún contraste.

![Diagrama de Venn de genes diferencialmente expresados](figura/vennDiagram_DiffExprs.png)

**Figura 3.** *Genes diferencialmente expresados por efecto de genotipo (Geno), tratamiento (Trt) e interacción (Int), con FDR ≤ 0.19 y exigiendo que todas las sondas del gen estén seleccionadas.*

Entre las sondas con interacción significativa hay 136 genes. En el análisis por genotipo, 34 genes respondieron solo en intactos, 82 solo en castrados y 18 en ambos, y 2 no alcanzaron el umbral en ninguno. En el análisis por tratamiento, 23 genes respondieron solo en B, 88 solo en BY y 24 en ambos, y 1 no alcanzó el umbral en ninguno.

![Diagramas de Venn de genes con interacción](figura/vennDiagram_Int.png)

**Figura 4.** *Genes con interacción separados por efecto del genotipo en animales intactos (I) y castrados (C), a la izquierda, y por efecto del tratamiento en los genotipos B y BY, a la derecha. El número fuera de los círculos corresponde a genes sin efecto en ninguno de los dos niveles.*

#### Enriquecimiento de procesos biológicos

La tabla muestra los diez términos de GO con menor valor p del algoritmo `elim` entre los genes con interacciónj.

| GO | Término | Anotados | Significativos | Esperados | p (elim) |
|---|---|---|---|---|---|
| GO:2000379 | positive regulation of reactive oxygen s... | 13 | 5 | 0.78 | 0.00063 |
| GO:0001541 | ovarian follicle development | 9 | 4 | 0.54 | 0.00123 |
| GO:0043368 | positive T cell selection | 9 | 4 | 0.54 | 0.00123 |
| GO:0048641 | regulation of skeletal muscle tissue dev... | 5 | 3 | 0.30 | 0.00193 |
| GO:0043588 | skin development | 41 | 8 | 2.46 | 0.00240 |
| GO:0031669 | cellular response to nutrient levels | 60 | 10 | 3.60 | 0.00243 |
| GO:0046632 | alpha-beta T cell differentiation | 17 | 5 | 1.02 | 0.00248 |
| GO:0030336 | negative regulation of cell migration | 51 | 9 | 3.06 | 0.00268 |
| GO:0060253 | negative regulation of glial cell prolif... | 6 | 3 | 0.36 | 0.00370 |
| GO:1904706 | negative regulation of vascular associat... | 6 | 3 | 0.36 | 0.00370 |

#### Lectura de los resultados

Entre los genes con interacción, la mayoría responde  en animales castrados para el genotipo y en el genotipo BY para el tratamiento. Los términos de GO enriquecidos tienen pocos genes y valores p sin corregir, por lo que se podría decir que estos resultados son exploratorios.

---

## Discusión

El filtro de calidad eliminó 244 de las 5000 sondas y el de detección dejó 2218 de las 4756 restantes, así que más de la mitad de las sondas de buena calidad no estuvo presente en todos los grupos.

Cerca de un tercio de los 2072 genes tuvo efecto marginal de genotipo (723) o de tratamiento (764), y 291 genes tuvieron ambos. La interacción fue la señal más escasa, con 124 genes, lo que es esperable porque exige que la diferencia entre genotipos cambie según el tratamiento. Dentro de los genes con interacción, la castración afectó a más genes en BY (112) que en B (47), y las diferencias entre genotipos fueron más frecuentes en castrados (100) que en intactos (52). La mayoría de los genes con interacción responde en BY y no en B, pero que un gen no alcance el umbral en B no demuestra que no cambie en B. Con cuatro réplicas por grupo, parte de esos genes puede responder débilmente en ambos genotipos y aparecer como significativo solo en uno.

El enriquecimiento de GO debe leerse como exploratorio. El menor valor p es 0.00063, los valores no están corregidos y cada término tiene entre 3 y 10 genes significativos. Varios términos, como el desarrollo del folículo ovárico o la selección de linfocitos T, no tienen un vínculo evidente con el tejido cardíaco, y con tan pocos genes por término no puedo distinguir entre biología real y ruido. 

Hay otras limitaciones. El subconjunto contiene 5000 de las 25.697 sondas, el modelo solo incluye el grupo experimental y las diferencias de expresión observadas se asocian al genotipo y a la castración sin establecer por sí solas un mecanismo.

---

## Conclusión general

Después de los filtros de calidad y detección quedaron 2218 de las 5000 sondas, que corresponden a 2072 genes. Con un FDR de 0.19 y 500 permutaciones, 723 genes mostraron efecto de genotipo, 764 efecto de tratamiento y 124 interacción cuando todas sus sondas debían cumplirlo. Entre los genes con interacción, la castración afectó a más genes en BY que en B y las diferencias entre genotipos fueron más frecuentes en castrados. 

Esta tarea me costó más de lo que esperaba, sobre todo por la instalación de los paquetes. Estuve cerca de dos horas intentando instalarlos. El README del tutorial pide R 2.13, que es de 2011, y el paquete `maanova` ya no está disponible en Bioconductor, así que `install_packages.R` no sirvió. Tuve que instalarlo desde la rama  de Bioconductor y resolver tres errores de compilación en Windows antes de que maanova funcionara. Una vez instalado, el script corrió bien. Con el tutorial funcionando, lo más difícil fue entender cómo cambia el conteo de genes según se exija una sonda o todas, y notar que los resultados de la interacción varían de una corrida a otra.

---
