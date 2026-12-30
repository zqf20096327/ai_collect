# SupraTransformer and Quantum Artificial Superintelligence

**Certified Representation Expansion, Non-Compensatory Verification, and Coherent Recovery Under a Common Witness**

# SupraTransformer y Superinteligencia Artificial Cuántica

**Expansión representacional certificada, verificación no compensatoria y recuperación coherente bajo un testigo común**

**v2.0.0 · Continuous scaling and universal quantum circuits / Escalado continuo y circuitos cuánticos universales**

Cristóbal Adolfo Cortés-Monroy Vicencio · XIMIOX LAB · Málaga, España  
[ORCID 0009-0008-8003-1398](https://orcid.org/0009-0008-8003-1398) · 24 December 2026 / 24 de diciembre de 2026

| Language / Idioma | Paper / Artículo | Standalone source / Fuente autónomo |
| --- | --- | --- |
| English | [English edition](SupraTransformer_and_Quantum_Artificial_Superintelligence_v2_2026_EN.pdf) | [LaTeX EN](SupraTransformer_and_Quantum_Artificial_Superintelligence_v2_2026_EN.tex) |
| Español | [Edición española](SupraTransformer_y_Superinteligencia_Artificial_Cuantica_v2_2026_ES.pdf) | [LaTeX ES](SupraTransformer_y_Superinteligencia_Artificial_Cuantica_v2_2026_ES.tex) |

[Python](verify_supratransformer_quantum_superintelligence_v2.py) · [Results / Resultados](verification.json) · [SHA-256](SHA256SUMS.txt) · [Citation / Cita](CITATION.cff) · [Zenodo](.zenodo.json)

### v1.0.0 → v2.0.0

[Original bilingual package / Paquete bilingüe original](SupraTransformer_Quantum_Artificial_Superintelligence_2026_Bilingual.zip) · [Provenance / Procedencia](provenance.json)

SHA-256 v1.0.0 · `632900281960d7ca1f78afb64edae17d38ed465cf75a7fc8b211049aeede47b2`

The original 43-page editions and their verifier remain together in the byte-identical parent ZIP. Sections 10 and 11 and Appendices E and F extend the two editions. The two earlier DOI records in the metadata are bibliographic references. The digest identifies the parent version.

El ZIP de procedencia conserva, byte a byte, las ediciones originales de 43 páginas y su verificador. Las secciones 10 y 11 y los apéndices E y F amplían ambas ediciones. Los dos DOI anteriores de los metadatos son referencias bibliográficas. La huella identifica la versión de origen.

## English

### The scientific question

When a reading merges states that require different answers, every decoder of the reading faces an accuracy ceiling. SupraTransformer locates conflicting pairs, searches the available probes, compiles a conservative extension and checks thirteen conditions before adoption. The quantum construction binds the new observation to reversible logical control and recovery on the specified error space. A two-bit example develops the joint witness from acquisition to the recovered logical state.

### Test D · A controlled comparison

We optimize all four projection matrices of one scaled dot-product attention head. The reference experiment uses 400 full-batch Adam updates, identical initial weights and 208 parameters in both access conditions. Each task uses its entire finite domain for fitting and evaluation. The measured quantity is exact realizability on that domain. Section 9 gives the inputs, the loss, the learned baseline, the matched-access control and the acceptance rules.

| Task | Ceiling with original reading | Fitted attention | Attention with selected bit | Compiled SupraTransformer | Changed protected outputs |
| --- | ---: | ---: | ---: | ---: | ---: |
| Noncommuting composition | 6/8 | 6/8 (75%) | 8/8 (100%) | 8/8 (100%) | 0/16 |
| Fourth-order parity | 8/16 | 8/16 (50%) | 16/16 (100%) | 16/16 (100%) | 0/32 |

The matched-access result isolates the effect of acquiring the missing bit. The expansion procedure also selects that bit, compiles the new function, checks old functions by projection and serializes the approved state. Each task tests missing and denied authorization, an invalid trust root, a stale proposal, a removed minterm and damage to an earlier function. The replay covers all 24 targets and all 48 prior outputs. The experiment evaluates a single attention head and a finite synthesis procedure. Generalization to unseen inputs requires a separate sampling design.

### Test E · Predicting order on unseen inputs

The task asks for the sign of a composition of negation and translation. The magnitude of a delay is shared by the two orders. Its sign selects the order. The two-layer Transformer uses two four-dimensional heads per layer, width 8, residual connections and a feed-forward network. Training, validation and test use 64, 32 and 128 different inputs.

At update 12 the detector finds 34 training pairs with opposite loss gradients within radius 0.1. Sixteen are exact collisions. Supplying the magnitude again leaves 22 pairs. Reading the signed delay in the orthogonal slot leaves zero. The compiler selects this read, the optimizer continues, and validation authorizes adoption. The program restores the committed state before it creates the test sample.

| Sensor | Parameters / Parámetros | Steps / Pasos | Correct / Aciertos | Loss / Pérdida | Changes / Cambios |
| --- | ---: | ---: | ---: | ---: | ---: |
| Magnitude / Magnitud | 804 | 72 | 96/128 (75%) | 0.34698079 | 0/256 |
| Signed from step 1 / Con signo desde el paso 1 | 804 | 72 | 128/128 (100%) | 0.00000234 | 0/256 |
| Adaptive / Adaptativa | 804 | 72 | 128/128 (100%) | 0.00260106 | 0/256 |

The gain over the original sensor is 25 percentage points. The model supplied with order from the outset matches the adaptive accuracy and has lower cross-entropy. Equal weights and updates refer to the budget. Probe search and validation are additional work. Two protected readouts return the original real-valued operands for every weight setting. The summary appears under `continuous_table`. Case E contains the pairs, derivative checks, training trace, three sets of predictions, gate evidence, negative controls and serialized weights.

### Test F · A seven-qubit code and a passive reference

The simulator acts on sparse density matrices with exact integer coefficients in the ring generated by √2, i and 1/2. The circuit uses H, S, T and CNOT. A uniform mixture of 32 explicit Kraus operators includes identity, all 21 single-site Pauli operators and ten specified two-site errors. The recovery instrument resolves 64 mutually orthogonal sectors. Noise follows the ideal encoded operation.

All four logical matrix units recover exactly. Each of six states gives squared fidelity 1 and zero residual, including a Bell pair with an external qubit. Individual Bell tests give 32 corrected representatives and 32 deterministic flags for the complementary sectors. A logical bit flip shares syndrome zero with the identity and gives zero overlap with the external target. A separate 14-wire calculation verifies four encoded CNOT columns and an encoded Bell density operator. See `quantum_table` and case F for the circuit, syndrome set and results.

### Reproduce the results

Use CPython 3.12.16 and the standard library from the unpacked directory. The programs generate all inputs locally. The first command checks the supplied files. The next two run the same suite in text and JSON modes.

```sh
sha256sum -c SHA256SUMS.txt
python3 verify_supratransformer_quantum_superintelligence_v2.py
python3 verify_supratransformer_quantum_superintelligence_v2.py -json > local-run.json
```

The alternative `--json` is equivalent. `ALL PASS` is the success line. Exit code 0 indicates success, 1 indicates a failed check, and 2 signals disabled assertions or an invalid command line. In the JSON object, `experimental_table` contains the two task rows. Under `cases`, entry D stores the domains, fitted matrices, loss traces, conflicting pairs, candidate, controls, gate decisions and serialized memory. SHA-256 binds the recorded execution to the exact program bytes.

### Mathematical and experimental scope

- The finite-model campaign covers 643,281 cases. The integrated quantum campaign records 382,616 exact checks. The interaction study records 6,373,376 phase evaluations. Table 4 identifies each campaign.
- Appendices A–C reproduce the five original listings. They include the 1,594,323 gate vectors, 50 rejected mutations, expansion from 20 monotone functions to 256 Boolean functions and 1,036 recovery checks across 259 channels. The spectral residual was `1.1102230246251565e-16`. The program reports the original strict tolerance `1e-12` and the observed upper bound `1.12e-16` separately.
- Appendix D supplies the controlled experiment. Its 13 gates refer to the finite contract described in Section 9. Robustness covers row reversal and duplication. Authorization concerns the local sandbox.

## Español

### Pregunta científica

Cuando una lectura reúne estados que exigen respuestas distintas, la exactitud de cualquier decodificador de esa lectura tiene un límite. SupraTransformer localiza los pares conflictivos, explora las sondas disponibles, compila una extensión conservadora y comprueba trece condiciones antes de adoptarla. La construcción cuántica vincula la nueva observación al control lógico reversible y la recuperación en el espacio de errores fijado. El ejemplo de dos bits desarrolla el testigo común desde la adquisición hasta el estado lógico recuperado.

### Prueba D · Comparación controlada

Optimizamos las cuatro matrices de proyección de una cabeza de atención por producto escalar escalado. El experimento utiliza 400 actualizaciones Adam sobre el lote completo, idénticos pesos iniciales y 208 parámetros en las dos condiciones de acceso. El ajuste y la evaluación emplean todo el dominio finito de cada tarea. Se mide la realizabilidad exacta en ese dominio. La sección 9 especifica entradas, pérdida, referencia ajustada, control a igual acceso y reglas de aceptación.

| Tarea | Techo con lectura inicial | Atención ajustada | Atención con el bit seleccionado | SupraTransformer compilado | Cambios protegidos |
| --- | ---: | ---: | ---: | ---: | ---: |
| Composición no conmutativa | 6/8 | 6/8 (75 %) | 8/8 (100 %) | 8/8 (100 %) | 0/16 |
| Paridad de cuarto orden | 8/16 | 8/16 (50 %) | 16/16 (100 %) | 16/16 (100 %) | 0/32 |

La comparación a igual acceso aísla el efecto de adquirir el bit perdido. El procedimiento de expansión también selecciona el bit, compila la nueva función, contrasta por proyección las funciones anteriores y serializa el estado aprobado. Cada tarea ensaya autorización pendiente y denegada, raíz de confianza incorrecta, propuesta caducada, eliminación de un minitérmino y alteración de una función previa. La reproducción abarca las 24 respuestas objetivo y las 48 salidas anteriores. El experimento evalúa una cabeza de atención y un procedimiento finito de síntesis. Generalizar a entradas inéditas requiere un diseño de muestreo propio.

### Prueba E · Predicción del orden en entradas inéditas

La tarea pide el signo de una composición de negación y traslación. Los dos órdenes comparten la magnitud del retardo. Su signo selecciona el orden. El Transformer de dos capas utiliza dos cabezas de dimensión cuatro por capa, anchura 8, conexiones residuales y una red de propagación directa. Entrenamiento, validación y prueba emplean 64, 32 y 128 entradas distintas.

Tras el paso 12 el detector encuentra 34 pares de entrenamiento con gradientes de pérdida opuestos dentro del radio 0,1. Dieciséis son colisiones exactas. Al aportar de nuevo la magnitud quedan 22 pares. Al leer el retardo con signo en la coordenada ortogonal quedan cero. El compilador elige la lectura, continúa la optimización y la validación autoriza la adopción. El programa restaura el estado aprobado antes de generar la muestra de prueba.

| Sensor | Parameters / Parámetros | Steps / Pasos | Correct / Aciertos | Loss / Pérdida | Changes / Cambios |
| --- | ---: | ---: | ---: | ---: | ---: |
| Magnitude / Magnitud | 804 | 72 | 96/128 (75%) | 0.34698079 | 0/256 |
| Signed from step 1 / Con signo desde el paso 1 | 804 | 72 | 128/128 (100%) | 0.00000234 | 0/256 |
| Adaptive / Adaptativa | 804 | 72 | 128/128 (100%) | 0.00260106 | 0/256 |

La mejora frente al sensor inicial es de 25 puntos porcentuales. El modelo que recibe el orden desde el inicio iguala la exactitud adaptativa y obtiene una entropía cruzada menor. El presupuesto iguala parámetros y pasos. La búsqueda y la validación añaden trabajo. Las dos salidas protegidas devuelven los operandos reales originales para cualquier valor de los pesos. La tabla queda en `continuous_table`. El caso E contiene pares, contrastes de derivadas, trayectoria, predicciones de los tres modelos, evidencias de las puertas, controles negativos y pesos serializados.

### Prueba F · Código de siete cúbits y referencia pasiva

El simulador opera con matrices de densidad dispersas y coeficientes enteros exactos en el anillo generado por √2, i y 1/2. El circuito emplea H, S, T y CNOT. La mezcla uniforme de 32 operadores de Kraus explícitos incluye la identidad, los 21 operadores de Pauli individuales y diez errores específicos de dos sitios. El instrumento de recuperación distingue 64 sectores ortogonales. El ruido se aplica tras la operación codificada ideal.

Las cuatro unidades matriciales lógicas se recuperan exactamente. Los seis estados dan fidelidad al cuadrado 1 y residuo cero, incluido un par de Bell con un cúbit externo. Los ensayos individuales de Bell dan 32 representantes corregidos y 32 alarmas deterministas para los sectores complementarios. Una inversión lógica de bit comparte el síndrome cero con la identidad y da solapamiento cero con el objetivo externo. Un cálculo independiente de 14 hilos verifica las cuatro columnas de la CNOT codificada y la matriz de densidad de Bell codificada. La tabla figura en `quantum_table` y el caso F incluye el circuito, los síndromes y los resultados.

### Reproducción

Ejecute desde el directorio descomprimido con CPython 3.12.16 y su biblioteca estándar. Los programas generan las entradas localmente. El primer comando comprueba los archivos y los dos siguientes ejecutan la misma batería en modo de texto y JSON.

```sh
sha256sum -c SHA256SUMS.txt
python3 verify_supratransformer_quantum_superintelligence_v2.py
python3 verify_supratransformer_quantum_superintelligence_v2.py -json > ejecucion-local.json
```

La opción `--json` es equivalente. La ejecución satisfactoria termina en `ALL PASS`. El código de salida 0 indica éxito, 1 señala un fallo y 2 indica aserciones desactivadas o argumentos incorrectos. En el informe JSON, `experimental_table` contiene las dos filas del ensayo. La entrada D de `cases` conserva dominios, matrices ajustadas, trayectorias de pérdida, pares conflictivos, propuesta, controles, puertas y memoria serializada. La huella SHA-256 vincula el informe a los bytes del programa.

### Alcance matemático y experimental

- La campaña del modelo finito comprende 643.281 casos. La integración cuántica registra 382.616 comprobaciones exactas. El estudio de interacciones comprende 6.373.376 evaluaciones de fase. La tabla 4 distingue las campañas.
- Los apéndices A–C reproducen los cinco listados originales. Incluyen 1.594.323 vectores de decisión, 50 mutaciones rechazadas, el paso de 20 funciones monótonas a 256 booleanas y 1.036 verificaciones de recuperación en 259 canales. El residuo espectral observado fue `1.1102230246251565e-16`. El programa separa la tolerancia estricta original `1e-12` de la cota observada `1.12e-16`.
- El apéndice D contiene la comparación controlada. Las trece puertas se aplican al contrato finito de la sección 9. La robustez cubre inversión y duplicación de filas. La autorización se limita al entorno local aislado.

## LaTeX · arXiv · Zenodo

Each source embeds its bibliography, monochrome vector diagrams, tables and code. To build a single language edition, select its corresponding `.tex` as the main document. The following commands build both with pdfLaTeX, Computer Modern (ae), Latin Modern (monospace) and TikZ in a full TeX Live installation.

Cada fuente contiene bibliografía, diagramas vectoriales monocromáticos, tablas y código. Para compilar un solo idioma, seleccione el `.tex` correspondiente como documento principal. Estos comandos generan ambos con pdfLaTeX, Computer Modern (ae), Latin Modern (monospace) y TikZ en una instalación completa de TeX Live.

```sh
mkdir -p build
for source in *_v2_2026_EN.tex *_v2_2026_ES.tex
do
  pdflatex -no-shell-escape -halt-on-error -interaction=nonstopmode -output-directory=build "$source"
  pdflatex -no-shell-escape -halt-on-error -interaction=nonstopmode -output-directory=build "$source"
done
```

The Zenodo metadata identify both editions and link earlier research records. The citation below refers to this bilingual preprint.  
Los metadatos de Zenodo identifican las dos ediciones y vinculan registros anteriores. La cita corresponde a esta prepublicación bilingüe.

```bibtex
@misc{CortesMonroyVicencio2026SupraTransformer,
  author = {Cortés-Monroy Vicencio, Cristóbal Adolfo},
  title = {{SupraTransformer} and {Quantum Artificial Superintelligence}: Certified Representation Expansion, Non-Compensatory Verification, and Coherent Recovery Under a Common Witness},
  year = {2026},
  month = dec,
  howpublished = {XIMIOX LAB, Málaga, Spain},
  note = {Version 2.0.0. Bilingual preprint, English and Spanish. ORCID 0009-0008-8003-1398}
}
```

[Creative Commons Attribution 4.0 International / Creative Commons Atribución 4.0 Internacional](https://creativecommons.org/licenses/by/4.0/)
