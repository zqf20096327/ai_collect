# BioRAG — Memoria Cognitiva Biomimética y Simbólica para Agentes de IA

**MemoryBioRAG es una memoria persistente local para agentes de IA.** Guarda recuerdos en SQLite y permite recuperarlos por texto, señales semánticas y conexiones del grafo, desde la CLI o un cliente MCP. «Biomimética» describe la inspiración del diseño, no una simulación de un cerebro humano.

**Versión de trabajo: v36.3 (`36.3.0`), integrada en `master`.** Este es el repositorio de desarrollo. Si buscas una distribución publicada, consulta [MemoryBioRAG-Stable](https://github.com/dennysjmarquez/MemoryBioRAG-Stable). El merge de v36.3 no publicó una versión en ese canal.

[Instalar en Windows, macOS o Linux](#instalación-recomendada-windows-macos-y-linux) · [Usar el MCP](#servidor-mcp-model-context-protocol) · [Validación v36.3](#v363--corte-operativo-y-bitácora-de-validación) · [Historial](#historial-de-versiones)

### Tres piezas, tres momentos

| Pieza | Qué hace | Qué no hace |
|---|---|---|
| 🧠 **Neurona de ranking** | Reordena resultados de búsqueda cuando la memoria tiene un modelo entrenado compatible. | No ordena las asociaciones de cada resultado. |
| 🧠 **[Estrella C3](#-estrella-c3--neurona-de-ordenamiento-de-asociaciones)** | Ordena los vecinos del Canal 2. En MCP es el modo predeterminado cuando se piden asociaciones. | No crea enlaces ni demuestra que un vecino responda a la consulta. |
| **[Fuerza de vínculo](#fuerza-de-vínculo--estado-actual)** | Asigna el peso inicial de nuevas coocurrencias automáticas. | No decide qué pares se conectan ni reescribe los enlaces existentes. |

**Resultado de referencia, no garantía general:** en el gate del corte operativo se cargaron 921 casos; los 875 de recuperación obtuvieron 100 % en Top 5 y 93,03 % en Top 1, con 0/40 falsos positivos en el conjunto de negativos. El gate no mide por sí solo la calidad de los vecinos de C3, las citas de un agente ni el rendimiento en otras memorias.

**Para orientarte:** usa `biorag --help` o `python3 biorag.py --help` para ver la CLI (ayuda en inglés, identificadores de comandos existentes sin cambio). Para ensayar sin tocar tus datos, usa `BIORAG_PATH` con una base desechable. La [perspectiva temporal experimental](docs/PROTOTIPO_PERSPECTIVA_TEMPORAL.md) está apagada por defecto. Las integraciones externas opcionales no son necesarias para consultar la memoria local.

---

## 📊 Resultados históricos de la suite oficial (baseline v33.0 · 2026-10-14)

> **v34.0:** con una DB nueva, o sin campeón, la neurona no actúa y estos números se mantienen **idénticos** (son el piso). Con el campeón ya aprendido sobre la copia del snapshot (`despertar_neurona.sh`, 500 ciclos), la misma suite da **Recall@5 100.00 % · Recall@1 94.06 % (823/875) · MRR 0.964 · FP 0/40**, sin ninguna categoría por debajo del piso. Detalle en [La Neurona de BioRAG](#-novedades-de-la-versión-v340--la-neurona-de-biorag).
>
> **v35.0:** la QA oficial sale **idéntica** antes y después de todos los cambios de la v35 (Recall@5 100.00 % · Recall@1 91.89 % · MRR 0.950 · FP 0/40, misma máquina y semilla). Detalle en [La Neurona Asociativa](#-novedades-de-la-versión-v350--la-neurona-asociativa-sináptica).
>
> **Validación de v36.0 en copias temporales:** no se usó la DB viva. El recuento de pytest procede de una corrida aislada registrada previamente; la QA oficial se repitió sobre una copia fresca del snapshot durante esta revisión.
> - **Pruebas unitarias (registro previo):** `PYTHONHASHSEED=0 python -m pytest tests/` — 852 passed, 18 skipped (870 recopilados; 240.19 s), Python 3.11.2.
> - **QA oficial (re-ejecución aislada):** `bash scripts/run_qa_suite.sh --qa-only`, con `BIORAG_QA_GATE=1` y `PYTHONHASHSEED` sin fijar — 921 casos (875 de recuperación, 40 negativos y 6 ambiguos fuera del denominador global). R@5 **100.00% (875/875)**, R@1 **93.03% (814/875)**, MRR **0.9566**, FP **0/40**; `[GATE] OK` (719.53 s). El artefacto de esta corrida está en `scripts/qa_metrics.json`.
> - La copia medida no tenía un campeón de la neurona de ranking, así que esta no actuó. El archivo aislado `scripts/casos_fallidos.jsonl` contiene dos entradas de categoría `ambiguo`, aparte de las métricas globales de recuperación.
> - El snapshot de referencia es `snapshots/qa_escape_qcr_20260811.db` (SHA-256 `104dd2902aaf24c3ce93624492ea95a719acbdcca50f4f6bc123ac8317749796`); la QA se ejecutó sobre una copia temporal. La tabla siguiente conserva métricas históricas del baseline v33.0, no resultados de v36.0. La integración y el tag de v36.0 en `master` siguen pendientes.
>
> **Cada base tiene su propia neurona.** La neurona aprende con los recuerdos de la base donde vive y se guarda dentro de ella. Esta tabla mide una copia del snapshot oficial, que no trae neurona entrenada: por eso muestra la fórmula a mano sola (el piso), aunque tu neurona esté trabajando en tu DB viva. La QA ahora lo dice antes de medir y nombra el parámetro para verla: `python scripts/evaluar_qa.py --con-neurona`. Detalle en [La neurona en la QA](#la-neurona-en-la-qa-cada-base-tiene-la-suya).

Evaluación sobre el snapshot congelado oficial canónico (**921 casos totales en suite QA**):
- **Archivo:** `snapshots/qa_escape_qcr_20260811.db`
- **SHA-256:** `104dd2902aaf24c3ce93624492ea95a719acbdcca50f4f6bc123ac8317749796` (Git blob `ecc15b7513ff6ddd1356e934a0aa13821337bca4`).
- **Composición del dataset:** **875 consultas de recuperación** evaluadas para Recall y MRR, **40 controles negativos** evaluados para tasa de falsos positivos, y **6 casos ambiguos** (consultas con etiquetas contradictorias) analizados por separado fuera del denominador de recuperación global.

| Métrica | Resultado observado | Contexto y Significado Científico |
|---|---:|---|
| **Recall@5 global** | **100.00% (875/875)** | **100% de cobertura en ventana de trabajo**: todo recuerdo gold ingresa al Top-5 del agente sin fallos de recuperación (0 fallos). |
| **Recall@1 (Top-1)** | **91.77% (803/875)** | **Precisión de primer resultado**: 803 de 875 casos quedan en primer lugar directo (métrica complementaria observada en benchmark). |
| **MRR (Mean Reciprocal Rank)** | **0.950** | Posición recíproca promedio ponderada (0.9497 sin redondear; métrica complementaria observada). |
| **Falsos positivos** | **0/40 (0.00%)** | Calibración conforme efectiva en los 40 controles negativos del benchmark (FP rate observada 0.00%). |
| **Casos ambiguos (contradictorios)** | **6 casos (2 con cobertura parcial)** | Evaluados por separado del Recall global; 2 casos no cubren al menos una de las etiquetas contradictorias. |
| **Pruebas unitarias de v36.0** | **852 passed · 18 skipped** | `PYTHONHASHSEED=0 python -m pytest tests/` en copia aislada (870 recopilados; 240.19 s; Python 3.11.2). Resultado registrado para el cierre. |
| **Smoke de Concept Hub (5 paráfrasis)** | **5/5 TOP-1** | Repetido sobre una copia aislada del snapshot oficial (851 nodos activos, 6 hubs y 30 puentes); evidencia focal, no sustituto de las pruebas de escala. |
| **Abismo léxico (EXP-Q)** | **3/3 Pool · 2/3 Top-5 · 1/3 Top-1** | 3/3 descubiertos en pool de grafo; 2/3 en Top-5 (pos #1 y #4) y 1/3 en Top-1 (pos #1). |
| **Sinónimos · Recall@5 / Recall@1** | **100% (55/55) / 56.36%** | Cobertura total en Top-5; el 43.64% restante queda entre Top-2 y Top-5. |
| **Por tema · Recall@5 / Recall@1** | **100% (65/65) / 63.08%** | Cobertura total en Top-5; ordenamiento Top-1 guiado por Jaccard y PPMI-SVD (MRR: 0.772). |
| **Pregunta natural · R@5 / R@1** | **100% (65/65) / 93.85%** | Alta precisión Top-1 en formulaciones conversacionales. |
| **Cruce de idioma · R@5 / R@1** | **100% (8/8) / 62.50%** | Rescate bilingüe en Top-5; Top-1 asistido por WordNet y Concept Hubs. |
| **Smoke multicampo en DB local** | **Objetivo #2 → #1** | Promoción de `version_actual_biorag` de #2 a #1 por convergencia multicampo. |
| **Tiempo de la evaluación global** | **~877 s** | Ejecución determinista de la suite QA de 921 casos en CPU local (sin GPUs ni APIs). |

> **Aclaración Metodológica — Umbrales de Gate vs. Métricas Observadas:**
> - Los **umbrales formales del Gate** de calidad (`_evaluar_gate()` en `scripts/evaluar_qa.py`) exigen: Recall@5 $\ge$ 97.0%, Fallos $\le$ 24, Tasa de Falsos Positivos $\le$ 15.0%.
> - **Recall@1 (91.77%)** y **MRR (0.9497)** son métricas complementarias observadas en el benchmark sobre este corpus congelado, no umbrales que el gate imponga ni garantías universales para cualquier consulta arbitraria.
> - **R@5 = 100.00% (875/875):** Demuestra empíricamente que el conjunto híbrido (FTS5 BM25 + Sustantivos Clave + Grafo Sináptico Hebbiano + PPMI-SVD + Concept Hubs + Reranker Multicampo) logra **cobertura completa (875/875) dentro de la ventana Top-5 de trabajo del agente en este corpus evaluado**.
> - **R@1 = 91.77% (803/875):** Refleja la precisión exacta del primer candidato. En tareas con solapamiento léxico directo (`literal`, `pregunta_natural`), R@1 supera el 95%–99%. En tareas donde el vocabulario difiere radicalmente (`sinonimo` 56.36%, `por_tema` 63.08%), el sistema ubica el recuerdo dentro del Top-5 pero no siempre en Top-1. R@1 representa el área de optimización continua para el desempate fino sin embeddings densos.

---

## v36.3 — Corte operativo y bitácora de validación

**Producción v1** congela la base `0e403a7` (v36.2) como referencia operativa;
**v36.3** registra el cierre en DEV, no cambia la fórmula ni publica Stable.
La [nota de producción](docs/releases/PRODUCCION-v1.md) fija
`BIORAG_CANAL2_MODO=ancla_c3` y `BIORAG_NEURONA_ASOCIATIVA=1`. C3 ordena
Canal 2 con un modelo lineal congelado de 17 entradas (ver
[Estrella C3](#-estrella-c3--neurona-de-ordenamiento-de-asociaciones)); Fuerza solo decide el peso inicial
cuando las reglas ya decidieron que nace una co-ocurrencia. No altera tipo,
creación ni refuerzo. Los controles y reversión están en [`.env.example`](.env.example).

| Frente | Resultado que queda en la bitácora |
|---|---|
| Gate canónico | En v36.2, 921 cargados, 875 de recuperación: R@5 100 %, R@1 93,03 %, MRR .9566, 0/40 falsos positivos canónicos; C3 y Fuerza activos, sin campeón de re-ranqueo entrenado. También pasaron 27 pruebas dirigidas del cierre. |
| Comunicaciones y fuentes | En Tevrana la puerta de capacidad en sombra conservó las plazas y recuperó el fragmento en dos llamadas. La validación amplia de nacimientos, el seguimiento de fuentes etiquetadas y los efectos de refuerzos quedan separados. |
| Dormidos | La búsqueda profunda despertó 11/15 dormidos en el control; 4 de 103 raíces mostraron un recién despertado en C3 y 1 perdió un vecino no manual. No equivale a pérdida de evidencia demostrada. |
| Pista opcional y dos saltos | Una pista fuera de un top‑5 lleno llegó al fragmento por MCP sin desplazar vecinos en una sonda. Si el contexto de dos saltos ya devuelve el fragmento, no se cuenta como rescate adicional. Presupuesto de QA: hasta tres llamadas. |
| Pertinencia | El piloto mixto ganó `tempfile` pero introdujo falso respaldo en `budget`. Ni el filtro léxico ni la corroboración por score superaron el criterio en el conjunto CPython nuevo. Se quedan en QA, igual que la pista opcional; no se entrenó una neurona para este fin. |
| Comparación | Piloto con BM25, denso, grafo aleatorio e HippoRAG oficial, con victorias y derrotas por caso. La comparación completa misma máquina 1×/10×/100× y el tramo pendiente de comunicaciones se difieren a Producción v1.1. |

[Informe integral, trazas, cifras y procedimiento para un futuro paquete Stable](docs/CIERRE_VERSION_36_3.md).
`biorag update` actualiza una instalación desde su canal; **no construye ni
publica** el paquete Stable. `stage_stable.py` aplica el manifiesto, no copia
la memoria viva ni todo el checkout; `release_stable.py` empaqueta únicamente
el árbol revisado. Los recursos de inferencia de C3 ya viven en el producto:
`core/memory/c3_data/*.json` (verificados por SHA-256 al cargarse), declarados en
`pyproject.toml` (`package-data`) y en `release_manifest.toml`, junto con
`core/memory/anchor_c2.py`, `c3_inference.py` y `c3_units.py`. Ya no dependen de
`docs/` (`ebcfa31`). Este corte no publicó Stable. El [ensayo local posterior](docs/releases/ENSAYO_STABLE_V12.md) comprobó C3 desde el wheel y el ZIP instalados, y restauración sobre una base sintética pequeña; no sustituye el ensayo representativo.

---

## 🛡️ v36.0 — Motor robusto, operación y evaluación

> **Resumen del cierre y estado para integración:** [Cierre técnico de v36.0](docs/CIERRE_VERSION_36.md).
>
> **En una frase:** v36 reúne correcciones acotadas de escala para la búsqueda y los Concept Hubs, herramientas de evaluación y cambios operativos: destino canónico en `~/.biorag/memory_biorag.db`, configuración MCP y daemon opt-in. v35.1, v35.2 y v35.3 no fueron releases publicadas; los rótulos que aún aparezcan en algunos artefactos son referencias de trabajo. Los cambios aceptados se documentan juntos aquí bajo v36.0. Las mediciones se limitan a sus copias y benchmarks; no prometen invariancia universal ni equivalencia literal con un cerebro.

| Pieza | Estado en v36.0 |
|---|---|
| **Recuperación a escala** | Cuatro correcciones para casos concretos de crecimiento: fallback guiado por términos desconocidos, ventanas de candidatos por parecido trigram, límite al escape de dimensiones inferidas y protección de palabras reales contra falsos matches difusos. `BIORAG_ESCALA=1` por defecto; límites y benchmark debajo. |
| **BM25 de referencia** | Cuando las tablas FTS de referencia están disponibles, la expresión BM25 se conserva con independencia de `BIORAG_ESCALA`; ese interruptor apaga solo las ayudas de escala, no todo el ranking ni la búsqueda textual. |
| **Concept Hubs a escala** | Motor `escala` e índice invertido por defecto; pondera la frecuencia de los puentes y compite por recuerdo. Las palabras de función aportan como máximo 1 bit, no abren candidaturas por sí solas y el ángulo `ingenuo` no penaliza. `BIORAG_HUB_ESCALA=0` es una ablación. |
| **Diagnósticos de QA y hub** | `scripts/diagnostico_fallos.py` y `scripts/diagnostico_hub.py` copian la base de entrada a un directorio temporal; no escriben en la base fuente. Pueden generar archivos de informe, así que su salida también debe dirigirse a una ubicación elegida. |
| **QA clásica y honesta** | La QA clásica conserva el gate; el análisis honesto separa etiquetas obsoletas/ambiguas y sus métricas suplementarias. La medición con ruido es una línea distinta y no forma parte de la QA normal registrada aquí. E2c/E2e fueron rechazadas/revertidas, no son funciones activas de v36. |
| **Cortex desacoplado (`~/.biorag/`)** | Ruta canónica de usuario fuera del repo; el instalador intenta migrar la base legacy y, si ya existe destino, crea copias de respaldo antes de resolver el conflicto. `BIORAG_PATH` y el fallback legacy siguen aplicando. |
| **Instalador (`install.py`)** | Automatiza la detección y escritura de configuración para clientes compatibles; el resultado depende del entorno y debe validarse en cada plataforma. |
| **Detección de API OpenCode** | Comprueba los paquetes locales y el schema disponible; si no hay evidencia, usa el fallback definido en código. |
| **QA de neurona de ranking** | `--con-neurona` compara el orden de la fórmula y el de la neurona; si la copia no tiene neurona, pregunta antes de entrenarla sobre esa copia. `--si` permite confirmarlo de forma no interactiva. No entrena en la base original. |
| **Compatibilidad Python** | El paquete requiere Python `>=3.11`; CI contempla Python 3.11 y 3.12. |
| **Transporte Antigravity** | La configuración MCP generada usa `stdio`; esta versión no instala un servicio SSE de systemd. |
| **Control del daemon (`La Hormiguita`)** | `BIORAG_DAEMON_ENABLED=0` por defecto; el servidor MCP solo intenta iniciarlo si se habilita explícitamente. Esto controla el proceso de mantenimiento; no implica borrar asociaciones, apagar SDM ni cambiar su fallback predeterminado. |
| **Comando de parada (`--stop`)** | Solicita `SIGTERM`, espera hasta 30 s y puede recurrir a `SIGKILL` si el proceso no termina. No es una garantía de cierre limpio en todos los casos. |
| **Pruebas unitarias y QA** | Pytest registrado en copia aislada: 852 passed/18 skipped. QA oficial re-ejecutada en copia fresca del snapshot: 921 casos, `[GATE] OK` (R@5 100.00%, R@1 93.03%, MRR 0.9566, FP 0/40); resultados en `scripts/qa_metrics.json`. Ninguna corrida usó la DB viva; el match/tag final queda a cargo del usuario. |

### Evidencia de escala en copias controladas

**Buscador (`BIORAG_NEURONA=0`, `PYTHONHASHSEED=1`, QA de 921 casos).** La comparación emparejada de cada copia, antes y después de las cuatro correcciones, no encontró categorías que bajaran frente a su propio control sin arreglos. Estos son los resultados posteriores a las correcciones:

| Copia | Recuerdos | R@1 | R@5 | MRR | FP |
|---|---:|---:|---:|---:|---:|
| S0 | 866 | 92.57% | 100.00% | 0.954 | 0/40 |
| A640 | 1506 | 93.03% | 99.77% | 0.956 | 0/40 |
| T1000r | 1866 | 92.80% | 99.89% | 0.955 | 0/40 |
| T3000r | ~3866 | 92.57% | 99.54% | 0.953 | 0/40 |

El relleno temático no copiaba las preguntas de la QA. El resultado no garantiza invariancia para toda memoria: siguen documentados empates en consultas de una palabra y dos fallos de ranking en T3000r donde un recuerdo que repite una palabra vence al que cubre todas las palabras de la pregunta. Ver [informe](scripts/experimentos/escala_recall_20261025/README.md), [tabla completa](scripts/experimentos/escala_recall_20261025/tabla_final.txt) y pruebas [`test_escala.py`](tests/test_escala.py) / [`test_escala_motor.py`](tests/test_escala_motor.py).

**Concept Hubs (`BIORAG_NEURONA=0`, `PYTHONHASHSEED=1`, misma QA).** H-mitad y H-todos se construyeron en copias con puentes derivados heurísticamente del contenido, no de paráfrasis redactadas por un agente. La tabla recoge la configuración final, después de neutralizar el multiplicador del ángulo `ingenuo` en 1.0:

| Copia | Hubs | R@1 | R@5 | MRR | Fallos | FP |
|---|---:|---:|---:|---:|---:|---:|
| S0 | 6 | 93.14% | 100.00% | 0.9573 | 0 | 0/40 |
| H-mitad | 436 | 93.03% | 100.00% | 0.9569 | 0 | 0/40 |
| H-todos | 866 | 93.83% | 100.00% | 0.9619 | 0 | 0/40 |

En el diagnóstico de **hub solo** sobre 921 consultas, los errores con confianza ≥0.8 bajaron de 255 a 3 en H-todos y de 216 a 11 en H-mitad; el tiempo medido por consulta pasó de ~593 a ~8 ms y de ~284 a ~4 ms, respectivamente. Es una prueba acotada a esas copias, no una latencia de producción. Límite importante: en H-todos la categoría `sinonimo` bajó en R@1 de 65.45% a 58.18% aunque R@5 subió de 98.18% a 100%; el informe atribuye los casos perdidos a empates que antes se resolvían por orden alfabético. No se oculta esa diferencia. Ver [informe](scripts/experimentos/hub_escala_20261025/README.md) y [resultado final](scripts/experimentos/hub_escala_20261025/tabla_final.txt); las pruebas [`test_hub_escala.py`](tests/test_hub_escala.py) ejercitan competencia sintética de hasta 3.000 hubs.

---

### 1. Aislamiento Físico del Cortex (`~/.biorag/memory_biorag.db`)

Las versiones anteriores podían resolver la base dentro del árbol del proyecto. En esta versión, el destino canónico de una instalación nueva está en `~/.biorag/memory_biorag.db`, lo que reduce la exposición accidental a operaciones sobre el repositorio; no impide que un argumento explícito o `BIORAG_PATH` seleccione otra ubicación.

La implementación actual:
* **Migración legacy:** `install.py` busca `MemoryBioRAG_Data/memory_biorag.db` e intenta `PRAGMA wal_checkpoint(TRUNCATE)`; si el checkpoint falla, emite una advertencia y continúa. Si el destino no existe, mueve la base sin crear primero una copia de respaldo. Si el destino ya existe, copia ambas bases a `~/.biorag/backups/`; luego conserva el destino cuando su tamaño no es menor, o lo reemplaza por la base legacy si esta es mayor. No combina las dos bases ni compara su contenido.
* **Límite de la migración:** el movimiento de `.db`, `-wal` y `-shm` no constituye una transacción atómica de conjunto. No debe describirse como migración atómica ni como garantía absoluta contra pérdida de datos.
* **Resolución de rutas (`core/paths.py`):** argumento explícito → `BIORAG_PATH` → base de usuario existente → base legacy existente → destino predeterminado de usuario.
* **QA:** la QA oficial usa su snapshot de referencia; esta descripción no implica que se haya ejecutado el gate completo para cada árbol de trabajo.

---

### 2. Instalador de configuraciones MCP para clientes compatibles

El instalador `python3 install.py` automatiza la detección y escritura de configuración para las plataformas que reconoce. La instalación y el handshake deben verificarse en cada entorno compatible; el código no garantiza que cualquier cliente o configuración local quede operativo sin intervención.
* **Transporte MCP:** las entradas generadas usan `stdio` (OpenCode tiene un formato de configuración propio).
* **OpenCode:** detecta la API de plugin a partir de paquetes locales y del schema disponible, con un fallback definido en código.
* **Antigravity:** genera una entrada MCP `stdio`; esta versión no instala un servicio SSE ni una unidad de `systemd --user`.
* **Hermes:** incluye un parcheador para la sección `mcp_servers.biorag` en YAML.
* **Otros clientes:** las rutas y claves configuradas están definidas en `install.py`; la existencia de una entrada escrita no sustituye una prueba real de conexión.

---

### 3. Detección de API de OpenCode: Los Tres Guardias en Cascada

En lugar de parsear la salida de texto de `opencode --version` (que puede cambiar de formato entre releases), el instalador inspecciona el contrato real:
1. **Guardia 1 (Módulos instalados en disco):** Comprueba si existe `~/.config/opencode/node_modules/@opencode/plugin` (API v2) o `@opencode-ai/plugin` (API v1 legacy).
2. **Guardia 2 (Schema formal):** Lee el atributo `$schema` de `cli.json` (ej: `https://opencode.ai/v2/cli.json` → API v2).
3. **Guardia 3 (Fallback seguro):** Asume por defecto la versión moderna (v2) para garantizar compatibilidad hacia adelante.

---

### 4. Protocolo de Parada Prudente y Control de La Hormiguita

* **Desactivada por defecto:** `BIORAG_DAEMON_ENABLED=0`. El servidor MCP ya no spawnea procesos de fondo a espaldas del usuario a menos que se configure explícitamente en el entorno (`BIORAG_DAEMON_ENABLED=1`).
* **Nuevo comando CLI `--stop`:**
  ```bash
  python3 graph_maintenance_daemon.py --stop
  ```
* **Parada solicitada con límite:**
  Si el demonio se encuentra a mitad de una transacción reflexiva o podado de sinapsis en SQLite (`self.en_ciclo = True`), la señal `SIGTERM` solicita el cierre ordenado, pero no garantiza que el ciclo termine dentro del timeout. El ciclo en curso puede concluir antes de que venza la espera; si el proceso sigue vivo a los 30 segundos, el código intenta `SIGKILL`, por lo que no se garantiza un cierre limpio en todos los casos. Durante la espera, el comando imprime avisos periódicos.

---

## Correcciones contextuales — v36.2

También desde terminal: `biorag correcciones registrar`, `revisar` y `confirmar`,
con el mismo servicio del MCP. Empieza con `biorag correcciones --help` y la
[guía CLI paso a paso](docs/CORRECCIONES_CLI.md). Registrar no aprueba: revisa evidencia
y confirma explícitamente con digest y request-id.

El MCP real incorpora `registrar_correccion`, `revisar_correccion` y `confirmar_correccion`. `recordar` y `buscar` aceptan `contexto_vigencia` explícito: priorizan evidencia aprobada sin quitar históricos ni alterar scores. Las correcciones están habilitadas por defecto únicamente en stdio local confiable (`BIORAG_CORRECTIONS=0` las desactiva); no se habilitan sobre SSE. El agente suministra contexto, valores y fechas explícitos; el motor no interpreta el idioma del mensaje. Ledger y aristas `ctx_*` se confirman en una transacción de la misma DB (compatible con WAL), sin sobrescribir `largo_plazo` ni `sinapsis`.

Configuración, seguridad, bootstrap sin fixtures y límites: [Guía v36.2](docs/CORE_V36_2.md). No se infiere intención libre ni se aprueba por mera lectura. La QA del laboratorio es antecedente, no una certificación automática de esta integración.

## 🧭 Recorrido de versiones: qué está integrado y qué queda abierto

Este README es también una bitácora. Las cifras, diagramas y fragmentos de código de versiones anteriores describen su corte original; no son instrucciones de instalación ni prueba del estado actual.

| Versión | Qué incorporó | Cómo leerla hoy |
|---|---|---|
| **v34.0–v34.1** | Neurona de ranking final con la fórmula manual como referencia; mejoras en su aprendizaje local. | No es Estrella C3: reordena resultados de búsqueda cuando hay un modelo compatible entrenado. |
| **v35.0** | Evaluación de la neurona asociativa y protección de enlaces manuales. | Antecedente experimental de Fuerza de vínculo. No describe el cableado actual del Canal 2. |
| **v36.0** | Robustez de búsqueda y Concept Hubs, diagnósticos, aislamiento de datos y operación del MCP. | Cierre histórico; sus benchmarks no equivalen al gate de v36.3. |
| **v36.1** | Infraestructura del canal Stable: staging, empaquetado, instalación y comprobación de actualizaciones. | Hito de infraestructura, no número de release del canal Stable. |
| **v36.2** | Propuesta, revisión y aprobación de contexto explícito en core y MCP. | Base del corte operativo documentado en [Producción v1](docs/releases/PRODUCCION-v1.md). |
| **v36.3** | C3 congelada, Fuerza de vínculo, evidencia de QA y preparación trazable de cortes Stable. | Integrada en `master` mediante el [PR #32](https://github.com/dennysjmarquez/MemoryBioRAG/pull/32), con suites Python 3.11/3.12 y smokes de instalación/MCP en Linux, macOS y Windows aprobados. No fue una publicación Stable. |

**Planes, no versiones publicadas.** Memoria episódica persistente y recuperación por intención se documentaron como propuesta bajo v37; no deben confundirse con las señales temporales que ya existen. v38 fue una etiqueta tentativa para trabajo neuronal posterior, no un compromiso de entrega. En el Canal 2 se mantiene C3 congelada; 4A.4 sigue sellada y la rareza local no se activó. La revisión de enlaces después de nacer no forma parte del corte operativo.

---

### Comandos de QA: suite, gate y sondas

| Comando | Qué ejecuta |
|---|---|
| `./scripts/run_qa_suite.sh` | Suite normal: incluye el resumen del piloto C3 y la sonda de Fuerza antes del gate canónico. |
| `./scripts/run_qa_suite.sh --qa-only` | Solo el evaluador canónico de 921 casos; omite ambos bloques exploratorios. |
| `./scripts/run_qa_suite.sh --canal2` | Solo el piloto sintético de Estrella C3 por MCP; emite trazas JSON y no ejecuta el gate. |
| `./scripts/run_qa_suite.sh --fuerza-vinculo` | Solo la sonda sintética de peso inicial y visibilidad en C3; no evalúa recuperación de fuentes ni ejecuta el gate. |

`--canal2` y `--fuerza-vinculo` se usan solos. Las sondas no cambian el veredicto del gate ni prueban protección en producción.

Para retomar decisiones, resultados y límites de las piezas de memoria, ver la [bitácora de decisiones](docs/BITACORA_DECISIONES_MEMORIA.md).

## Fuerza de vínculo — estado actual

**Activa por defecto. Su única función es poner el peso de nacimiento de nuevas sinapsis `co_ocurrencia`**, tanto de sesión como de comunicaciones. El motor decide primero si el enlace nace, sus extremos y su tipo; solo entonces le pide a Fuerza un peso. Esto no se aplica a los enlaces existentes, los manuales ni los demás tipos de enlace.

- **Peso inicial:** cinco señales producen una fuerza `f`; el peso neuronal es `0,50 + 0,50 × f`, redondeado y limitado a `0,90`. Si el cálculo no está disponible o falla, se usa el peso histórico de esa ruta.
- **Fuera de su función:** no decide qué enlazar, no poda, no reescribe pesos antiguos, no modifica el refuerzo posterior y no reordena resultados ni vecinos directamente. Un peso de nacimiento sí puede cambiar qué vecinos alcanzan el umbral de visibilidad de Estrella C3. C3 es una pieza distinta.
- **Configuración:** `BIORAG_NEURONA_ASOCIATIVA=0` y reinicio recuperan el cálculo histórico para nacimientos futuros, sin cambiar pesos ya guardados.
- **Evidencia:** el [piloto pareado por MCP](docs/PILOTO_FUERZA_VINCULO_MCP.md) observó rescates y una pérdida protegida. La protección enlace por enlace se probó en sombra y **no está integrada**. La sonda rápida aparece en `./scripts/run_qa_suite.sh`; aislarla con `./scripts/run_qa_suite.sh --fuerza-vinculo`. No sustituye el gate de 921 casos.

## 🧬 Novedades de la Versión v35.0 — La Neurona Asociativa (sináptica)

> **Archivo histórico.** La ilustración, el estado y las propuestas de esta sección corresponden al cierre de v35.0. Para el comportamiento vigente, ver [Fuerza de vínculo — estado actual](#fuerza-de-vínculo--estado-actual).

<p align="center">
  <img src="docs/Mi%20neurona%20en%20el%20sistema/imagenes/neurona_asociativa_biorag.jpg" alt="La neurona asociativa de BioRAG: un cuerpo dentro de la silueta de un hipocampo, cinco dendritas que tocan dos recuerdos y un puente de luz que nace entre ellos" width="100%">
</p>
<p align="center"><em>La neurona asociativa de BioRAG (ilustración). El cuerpo vive dentro de la silueta de un hipocampo, la parte del cerebro que decide qué se une con qué. Sus cinco dendritas representan señales de texto, tiempo y etiquetas. El puente de luz simboliza el enlace: la imagen no describe quién decide el nacimiento ni garantiza distinguir el ruido.</em></p>

> **Contexto histórico (v35):** este bloque documenta el prototipo de la **neurona asociativa**, antes de su integración como Fuerza de vínculo. Mira dos recuerdos y responde una sola pregunta: **¿de verdad tienen que ver?** Nace calibrada de fábrica, no aprende de tu memoria, puntúa pares con señales acotadas y se examinó también mediante revisión humana.

**Estado honesto al cerrar la v35.** La neurona está **construida, calibrada, examinada y cerrada**, pero **todavía no decide nada dentro del motor**:
- Se probó que pusiera el peso de nacimiento de cada sinapsis (`dd85fcf`). La búsqueda dio exactamente igual, así que **se revirtió** (`76fe11c`).
- Se probó en una simulación que cortara sinapsis al nacer. **Baja el recall con cualquier umbral**, así que se descartó.
- Su lugar natural, ya medido en una copia, es **elegir qué asociaciones ve el agente**. Queda para la próxima versión, medido antes y después.

La v35 sí cambia dos cosas en el motor (ver [Otros cambios de la v35.0](#otros-cambios-de-la-v350)):
- los **enlaces que hace el agente** ya **no los borra nunca** el sistema;
- el servidor MCP **ya no le sugiere** al agente qué vincular ni qué desvincular.

| Pieza | Estado en v35.0 |
|---|---|
| Neurona asociativa (`core/neurona_asociativa.py`) | ✅ Construida, cerrada (no aprende), con pruebas propias |
| ¿Decide dentro del motor? | ⏸️ Todavía no. Probado y revertido (peso); probado y descartado (cortar) |
| Enlaces del agente (`manual`, `manual_v7`) | ✅ **Intocables** para el sistema; solo `desvincular` los borra |
| Sugerencias MCP de vincular / desvincular | ✅ **Quitadas** (las herramientas `vincular` y `desvincular` siguen) |
| QA oficial antes y después de todos los cambios | ✅ **Idéntica**: Recall@5 100.00 % · Recall@1 91.89 % · MRR 0.950 · FP 0/40 · `[GATE] OK` |
| Pruebas | ✅ **430/430** |

![El viaje de la neurona asociativa](docs/Mi%20neurona%20en%20el%20sistema/experimento_13_enlaces_del_agente_y_ruido/figuras/02_el_viaje.png)

### 1. Por qué existe

BioRAG guarda recuerdos y los **une** con sinapsis (el grafo). En la memoria de Dennys hay **851 recuerdos activos y 13,342 conexiones**. Casi todas las crean **cinco reglas automáticas**:

| Regla automática | Sinapsis que creó |
|---|---:|
| `sinonimo_explicito` (comparten un sinónimo) | 5,863 (42 %) |
| `pmi_hebbiano` (aparecen juntas) | 2,359 |
| `co_ocurrencia` | 2,108 |
| `co_nombre` (se parecen en el nombre) | 1,558 |
| `co_semantica` | 1,226 |

Esas reglas unen por coincidencias. Ninguna se pregunta **si los dos recuerdos de verdad tienen que ver**. Lo medimos de tres formas:

1. **Examen a mano.** Dennys juzgó 99 pares de su memoria. Entre las sinapsis automáticas, cerca del **45 % son buenas** (margen 32–59 %). Más o menos la mitad es ruido.
2. **El peso de hoy no separa nada.** Con el peso que reciben hoy, los 381 enlaces hechos por personas quedan **por debajo** del resto (AUC **0.271**, peor que tirar una moneda).
3. **En el experimento de v35**, la Hormiguita usaba Gemini como juez de poda. Es una API externa: cuesta dinero, necesita internet, puede responder distinto ante el mismo par y además se equivoca. De 15 pares que Gemini sacó, Dennys dijo que **6 sí tenían que ver**.

**En el cerebro**, quien decide qué se une con qué es el **hipocampo**. Funciona por partes:
- la **corteza entorrinal** le trae las señales;
- el **giro dentado** separa lo que se parece pero no es lo mismo;
- **CA3** guarda la red de asociaciones;
- **CA1** compara y decide.

BioRAG ya tenía la entrada (las señales) y la red (el grafo y la SDM). **Le faltaba el juez.** Esta neurona es ese juez.

![De tu hipocampo a la neurona](docs/Mi%20neurona%20en%20el%20sistema/experimento_11_neurona_asociativa/figuras/02_hipocampo.png)

### 2. Qué tipo de neurona es

| Pregunta | Respuesta |
|---|---|
| **Arquitectura** | **Una neurona logística**: 5 entradas ("agujas") → Σ → curva sigmoide → **fuerza** de 0 a 1. Son **6 números** en total (un sesgo y 5 pesos). |
| **Qué responde** | ¿Los recuerdos A y B tienen que ver? `fuerza ≥ 0.6` = sí con confianza; `< 0.6` = dudoso. |
| **De dónde salen sus pesos** | **De fábrica**. Se calibraron a mano sobre **7 memorias públicas** muy distintas (noticias en inglés y en español, un diccionario, relatos, código Python, un chat real y la obra de Machado de Assis en portugués). Cada una trae su propia verdad, por ejemplo "mismo tema" o "misma clase". |
| **Qué aprende de tu memoria** | **Nada.** Es **cerrada**: nace calibrada, como las neuronas con las que nacemos. No memoriza tu memoria ni la de nadie. |
| **Qué sí mide de cada memoria** | Solo lo necesario para leerla: la rareza de cada raíz, un espacio semántico de 100 dimensiones y **dos llaves**. Las llaves dicen si en *esa* memoria el tiempo y las etiquetas coinciden con el texto. Todo se mide solo, sin respuestas correctas. |
| **Idiomas** | El prototipo no usa listas por idioma. La evidencia se limita a las memorias del experimento; no garantiza igual calidad en cualquier idioma. |
| **Cuánto cuesta** | La fórmula puntúa un par con un número fijo de señales; preparar el estado o recorrer candidatos no tiene costo constante. El estado se arma una vez sobre un máximo de **2,000 recuerdos** y se rehace cuando la memoria crece un 10 %. Solo usa numpy, sin GPU ni APIs. |
| **Dónde vive** | `core/neurona_asociativa.py` (versión `asoc-1`). El artefacto se guarda en dos tablas propias: `neurona_asociativa_estado` y `neurona_asociativa_raices`. |
| **Interruptor** | `BIORAG_NEURONA_ASOCIATIVA=0` la apaga. Al cierre de v35 el motor no la llamaba. Para el efecto vigente, ver el estado actual arriba. |

![Modelo asociativo de v35: cinco señales para puntuar un par](docs/Mi%20neurona%20en%20el%20sistema/experimento_13_enlaces_del_agente_y_ruido/figuras/01_neurona_del_motor.png)

La figura presenta la puntuación del par en v35. Su marca `0,60` corresponde al examen de esa etapa: **no es un filtro de nacimiento en v36.3**. El peso inicial en el motor actual sigue la regla descrita en [Fuerza de vínculo](#fuerza-de-vínculo--estado-actual).

**La inspiración biológica (es inspiración, no simulación):**

| En el cerebro | En la neurona asociativa |
|---|---|
| Corteza entorrinal (trae la información) | Las **agujas**: lo que se mide del par |
| Giro dentado (separa lo parecido de lo igual) | `rareza_max`: compartir una pista **rara** vale más que compartir una palabra común |
| Corteza (significado) | `parecido` y `semantica` |
| **Células de tiempo** (lo que se vive junto se une) | `episodio`: guardados cerca en el tiempo. Es la aguja que más pesa (×4) |
| Esquemas de la corteza prefrontal | `etiquetas`: dims compartidas |
| CA1 (compara y decide) | El Σ y la curva: la **fuerza** |
| CA3 (la red de asociaciones) | El grafo y la SDM que **ya existían** en BioRAG |
| Homeostasis (no dejar que algo domine todo) | Las **llaves**: el tiempo y las etiquetas valen solo si en esa memoria coinciden con el texto |

### 3. La fórmula: un piso a mano, calibrado y cerrado

```
z      = −1 + 2·parecido + 1·semantica + 1·rareza_max + 4·episodio·llave_tiempo + 1·etiquetas·llave_dims
fuerza = 1 / (1 + e^−z)
```

| Aguja | Pregunta que hace | Peso | Por qué ese peso |
|---|---|---:|---|
| `parecido` | ¿Usan las mismas palabras? (coseno tf-idf de raíces) | 2 | La señal más estable en las 7 memorias |
| `semantica` | ¿Significan lo mismo? (LSA, 100 dimensiones) | 1 | Rescata pares que dicen lo mismo con otras palabras |
| `rareza_max` | ¿Comparten una pista muy rara? | 1 | Compartir "nefrona" dice más que compartir "sistema" |
| `episodio` | ¿Se guardaron cerca en el tiempo? | 4 | Es lo que más pesa en el cerebro. Solo vale si la llave dice que en *esa* memoria el tiempo coincide con el texto (en la de Dennys, la llave vale 0.48). Si pasaron más de 7 días reales, no cuenta. |
| `etiquetas` | ¿Comparten dims? | 1 | Igual, con su propia llave (0.36 en la de Dennys) |

**Un par real, paso a paso.** Es uno de los enlaces que Dennys puso a mano. Casi no comparten palabras (`parecido` 0.04), pero comparten una pista rara (0.50) y se guardaron cerca en el tiempo (0.44, ya pasado por la llave). La suma da z = 1.65, y eso da una **fuerza de 0.84**. A la izquierda se ven las 12 agujas medidas; en la suma entran solo las 5 de la fórmula. La nota de abajo ("top 10") viene de la competencia del experimento, que el motor no usa.

![Un par real, paso a paso](docs/Mi%20neurona%20en%20el%20sistema/experimento_11_neurona_asociativa/figuras/03_un_par_paso_a_paso.png)

**Las llaves: cada memoria decide sola si confía en el reloj y en las etiquetas.** La llave compara qué tan parecidos son, por texto, los recuerdos que el reloj (o las etiquetas) junta, contra pares al azar. No usa ninguna respuesta correcta. Si no hay relación, la llave se cierra: con un reloj al azar da casi 0, y una prueba automática lo verifica. Por eso el tiempo cuenta casi entero en un chat (llave 0.74), casi nada en noticias (0.10) y a la mitad en la memoria de Dennys (0.48).

![Las llaves de auto-regulación](docs/Mi%20neurona%20en%20el%20sistema/experimento_11_neurona_asociativa/figuras/06_auto_regulacion.png)

Se midieron **12 agujas**. Solo 5 entran en la fórmula, porque las otras 7 no ayudaban en las 7 memorias a la vez. También se descartaron, con pruebas:
- **Competencia** (cada recuerdo se queda con sus K socios más fuertes): conserva pares débiles y suelta buenos.
- **Coacceso** (recuerdos que se piden juntos): AUC 0.459, no separa.

La neurona **tiene una parte que puede aprender, pero queda apagada.** Probamos una corrección aprendida sobre la fórmula:
- con cada memoria por separado ganaba hasta +4.55 puntos;
- con todas juntas, lo que una ganaba otra lo perdía (la "balanza").

Para servir en cualquier memoria, **la fórmula a mano es mejor**. La corrección queda en escala 0, por decisión de Dennys: la neurona asociativa **no aprende**.

![El banco de agujas](docs/Mi%20neurona%20en%20el%20sistema/experimento_11_neurona_asociativa/figuras/04_banco_agujas.png)

![La balanza: por qué la parte que aprende queda apagada](docs/Mi%20neurona%20en%20el%20sistema/experimento_11_neurona_asociativa/figuras/11_balanza_aprender.png)

### 4. Cómo se examinó

**4.1. En memorias que nunca vio.** Para cada memoria se volvió a calibrar la fórmula **sin mirarla** (con las otras 6) y después se le tomó examen. La AUC es la probabilidad de que un par que sí tiene que ver saque más fuerza que uno que no: 0.5 es azar y 1.0 es perfecto.

| Memoria | Idioma | Pares | Sí tienen que ver | Regla simple (Jaccard) | **Neurona** |
|---|---|---:|---:|---:|---:|
| noticias (Reuters) | en | 47,175 | 26.5 % | 0.834 | **0.882** |
| diccionario (WordNet) | en | 40,225 | 2.9 % | 0.843 | **0.902** |
| relatos (Brown) | en | 27,195 | 5.8 % | 0.915 | **0.994** |
| código (librería de Python) | Python | 31,223 | 6.9 % | 0.900 | **0.927** |
| chat real (NPS) | en | 24,746 | 23.2 % | 0.627 | **0.911** |
| noticias (EFE) | es | 16,359 | 6.4 % | 0.915 | **0.997** |
| Machado de Assis | pt | 25,782 | 8.9 % | 0.758 | **0.962** |

Promedio **0.939**; el peor caso es **0.882**. En las 7 memorias, la neurona supera a la regla simple.

![Examen en memorias nunca vistas](docs/Mi%20neurona%20en%20el%20sistema/experimento_11_neurona_asociativa/figuras/07_examen_nunca_vista.png)

**4.2. En la memoria real de Dennys, que tampoco vio.** En la DB hay dos jueces: lo que unió una persona o el agente (381 enlaces) y lo que juzgó Gemini.

| Prueba | Peso de hoy | **Neurona** |
|---|---:|---:|
| Enlaces humanos vs el resto (AUC) | 0.271 | **0.868** |
| Enlaces humanos vs lo que Gemini sacó (AUC) | — | **0.930** |
| Fuerza típica (mediana): humanos / Gemini confirmó / Gemini sacó | — | **0.75** / 0.45 / 0.40 |

![Tu memoria: tres jueces](docs/Mi%20neurona%20en%20el%20sistema/experimento_11_neurona_asociativa/figuras/08_tu_memoria_tres_jueces.png)

**La huella:** para cada aguja, el valor típico de los enlaces humanos (verde) y el de lo que Gemini sacó (rojo). Cuanto más larga la barra, más ayuda esa aguja a distinguirlos. Las que más separan son `pistas_raras`, `mutuo` y `semantica`.

![La huella en tu memoria](docs/Mi%20neurona%20en%20el%20sistema/experimento_11_neurona_asociativa/figuras/05_huella_en_tu_memoria.png)

**4.3. Examen a mano.** Dennys leyó los 100 pares con el texto completo de cada recuerdo y contestó 99.

| Resultado | Valor |
|---|---|
| AUC de la fuerza en los 99 pares | **0.73** (margen 0.62–0.83) |
| Pares con fuerza **≥ 0.6** | 31 «sí» de 42 (74 %) |
| Pares con fuerza **< 0.6** | 16 «sí» de 44 (36 %) |
| Sinapsis que **ya existen** con fuerza ≥ 0.6 | **13 buenas, 1 mala** |
| Sinapsis existentes: neurona vs peso de hoy (AUC) | **0.77** vs 0.63 |
| Pares que **no existen** y la neurona propone | **12 «sí» de 15** (80 %) |
| Sinapsis automáticas buenas (estimado) | ~45 % (32–59 %) |

La neurona no es perfecta, pero **juzga como una persona mucho mejor que el peso de hoy**, y encuentra enlaces buenos que hoy no existen.

### 5. Qué se probó en el motor de v35 — evidencia histórica

Todo se midió con la QA oficial (875 búsquedas), en **copias** del snapshot. Nunca se tocó la DB real.

**5.1. Poner el peso de nacimiento (experimento 12) → revertido.** Con la neurona fijando el peso de cada sinapsis nueva, la QA salió **idéntica**, incluso repesando todas las sinapsis automáticas de una copia. La búsqueda casi no mira ese peso. Ordenar mejor los enlaces no es buscar mejor. Como no se podía demostrar una mejora, Dennys pidió revertirlo (`76fe11c`).

**5.2. Cortar sinapsis al nacer (experimento 13) → descartado.** Se simuló la neurona dejando nacer solo las sinapsis con fuerza suficiente, con la hormiguita apagada:

| Escenario | Sinapsis automáticas | Recall@5 | Recall@1 | MRR | Fallos | Pares del examen que quedan (buenos / malos) |
|---|---:|---:|---:|---:|---:|---|
| Hoy (con hormiguita) | 13,114 | **100.00 %** | 91.89 % | 0.950 | 0 | 26 / 29 |
| Hormiguita apagada | 15,864 | **100.00 %** | **92.00 %** | **0.951** | 0 | 30 / 36 |
| La neurona corta < 0.40 | 10,261 | 99.89 % | 91.77 % | 0.949 | 1 | 27 / 28 |
| La neurona corta < 0.50 | 3,847 | 99.66 % | 91.77 % | 0.948 | 3 | 18 / 11 |
| La neurona corta < 0.60 | 1,684 | 99.43 % | 91.66 % | 0.947 | 5 | 15 / 8 |
| Sin sinapsis automáticas | 0 | 99.43 % | 91.77 % | 0.948 | 5 | — |

![¿El ruido ayuda a buscar?](docs/Mi%20neurona%20en%20el%20sistema/experimento_13_enlaces_del_agente_y_ruido/figuras/03_el_ruido_y_la_busqueda.png)

Lo que enseñó:
- **El "ruido" ayuda a buscar.** Sin las sinapsis automáticas se pierden 5 búsquedas.
- **Cortar baja el recall con cualquier umbral.** La regla de BioRAG es que el recall nunca baja, así que la neurona **no debe borrar**.
- **Apagar la hormiguita no bajó nada** (incluso sube un poco el primer puesto: por tema pasa de 63.08 % a 64.62 %). Es una simulación; la hormiguita **sigue igual en v35**.

**5.3. Su lugar: lo que ve el agente (medido, todavía no aplicado).** Junto a cada resultado, BioRAG le muestra al agente las **asociaciones** del recuerdo (el "canal 2"). Eso **no toca el ranking**. Si la neurona eligiera cuáles mostrar:

| Asociaciones mostradas | Total | Automáticas | Del agente | Recuerdos sin vecinos | Pares del examen visibles (buenos / malos) |
|---|---:|---:|---:|---:|---|
| Hoy | 3,173 | 2,466 | 691 | 22 | 5 / 8 |
| La neurona filtra ≥ 0.50 | 2,588 | 1,876 | 694 | 103 | **9 / 1** |
| La neurona filtra ≥ 0.60 | 2,024 | 1,303 | 698 | 225 | 10 / 1 |

![Lo que ve el agente](docs/Mi%20neurona%20en%20el%20sistema/experimento_13_enlaces_del_agente_y_ruido/figuras/04_lo_que_ve_el_agente.png)

La muestra es chica (10 a 13 pares) y parte del examen se eligió con la fuerza de la neurona. Fue una **señal** del experimento v35, no una prueba firme ni una evaluación de Estrella C3.

### 6. Mapa histórico de v35 y contraste con v36.3

El mapa histórico muestra lo que funcionaba en v35 (línea llena) y los tres lugares donde la neurona puede entrar (línea punteada violeta). Eran propuestas de esa etapa, no funciones de la implementación actual.

![Diagrama histórico de v35: propuestas de integración, no estado actual](docs/Mi%20neurona%20en%20el%20sistema/experimento_13_enlaces_del_agente_y_ruido/figuras/05_donde_va_en_el_motor.png)

1. **Propuesta histórica: reducir la dependencia de Gemini.** En ese diseño, la limpieza dependía de una API externa que cuesta, necesita internet y no siempre responde lo mismo. El cálculo del modelo era local y determinista; eso no establece un costo constante para recorrer un grafo. Además separa los enlaces humanos de lo que Gemini sacó con AUC **0.930**.
2. **Para que el agente vea asociaciones buenas.** Hoy, de los pares del examen que el agente llega a ver, hay más malos que buenos (5 / 8). Con la neurona filtrando, 9 / 1.
3. **Para proponer lo que falta.** El 31 % de los enlaces humanos nunca llega a ser candidato de ninguna regla automática. De los pares que la neurona propuso y no existían, Dennys aprobó el **80 %**.
4. **Para arreglar `vincular_por_sinonimos`**, la regla que más sinapsis crea (42 %). Con sus 5 mejores por recuerdo, la neurona encuentra **148** de los 381 enlaces humanos (fuerza media 0.711). Un arreglo a mano encontraba 122 (0.536).
5. **Porque cualquier memoria la puede usar desde el día uno.** Viene calibrada de fábrica y no necesita QA, ni respuestas correctas, ni entrenamiento. Sirve para una DB vacía de un tercero.

Estas eran motivaciones del laboratorio de v35, no un plan de ejecución vigente. En v36.3, **Fuerza de vínculo** asigna el peso inicial de coocurrencias nuevas y **Estrella C3** ordena los vecinos del Canal 2. Ninguna de las dos reemplaza a la Hormiguita.

### Otros cambios de la v35.0

**Los enlaces del agente son intocables (`8c7d476`).** Lo que une el agente (`vincular`, o `vincular_con` en `aprender`/`guardar`; tipos `manual` y `manual_v7`) es una decisión informada: el agente buscó antes de guardar (`busqueda_previa`). Antes, 9 de esos enlaces habían bajado de 0.5 por el decaimiento. Ahora el sistema los salta en todos los procesos que pueden debilitar o borrar:

| Proceso | Antes | v35 |
|---|---|---|
| Decaimiento del peso | Bajaba | No los toca |
| Borrado por peso < 0.05 | Podía borrarlos | No los toca |
| Poda LTD guiada | Podía podarlos | No los toca |
| Hormiguita: prefiltro, cuarentena, borrar o repesar | Podía sacarlos | No los toca |
| `desvincular` (el agente lo pide) | Borra | **Borra** (la decisión sigue siendo del agente) |

**El MCP ya no sugiere qué vincular ni qué desvincular (`0182ad4`).** Se quitaron los mensajes que empujaban al agente a crear o borrar enlaces. Las herramientas `vincular` y `desvincular` siguen en el MCP, y `vincular_con` en `aprender` no cambió. El agente decide solo, con lo que encontró en su búsqueda previa.

**Pruebas nuevas:**
- `tests/test_neurona_asociativa_motor.py` (fiel al experimento 11, costo constante, techo de la muestra y que guardar sigue usando los pesos a mano);
- `tests/test_enlaces_del_agente_intocables.py` (9 pruebas);
- `tests/test_sin_sugerencias_de_enlace.py` (4 pruebas).

Total: **430/430**. La QA oficial quedó **idéntica** antes y después de todos los cambios v35, con el mismo snapshot y la misma semilla (`PYTHONHASHSEED=1`).

### Límites (lo que no está probado)

- Se calibró con 7 memorias públicas y se examinó con **una** memoria personal. Faltan más memorias reales.
- El examen a mano lo hizo **una persona** con 99 pares. Parte de los pares se eligió con la propia fuerza de la neurona, lo que puede favorecerla.
- La QA oficial mide si el recuerdo correcto sale en la búsqueda, **no** la calidad de las asociaciones ni el peso. Por eso el experimento 12 salió "igual".
- Lo de la hormiguita apagada y el filtro del canal 2 se midió **en copias**. Ninguno está en el motor.
- No se comparó todavía *agente + BioRAG* contra *agente + base de datos vectorial*.
- El hipocampo es **inspiración**, no simulación.

En el corpus de ese experimento, el 69 % de los enlaces manuales tenía un par candidato automático. El 31 % restante no entraba al conjunto de candidatos. **Ser candidato no significa que el motor lo enlace ni que C3 lo muestre**:

![Cobertura de candidatos y límites del prototipo de v35](docs/Mi%20neurona%20en%20el%20sistema/experimento_11_neurona_asociativa/figuras/12_lo_que_falta.png)

### Dónde está todo

| Qué | Dónde |
|---|---|
| Diseño: el molde y dónde nacen las sinapsis | [Experimento 10 — Neuronas del motor](docs/Mi%20neurona%20en%20el%20sistema/experimento_10_neuronas_del_motor/) |
| Construcción, calibración, exámenes y las 12 figuras | [Experimento 11 — La neurona asociativa](docs/Mi%20neurona%20en%20el%20sistema/experimento_11_neurona_asociativa/) |
| Peso de nacimiento (revertido) | [Experimento 12 — La neurona en el motor](docs/Mi%20neurona%20en%20el%20sistema/experimento_12_neurona_en_el_motor/) |
| Enlaces del agente, ruido, cortar al nacer, canal 2 y cierre | [Experimento 13 — Enlaces del agente y ruido](docs/Mi%20neurona%20en%20el%20sistema/experimento_13_enlaces_del_agente_y_ruido/) |
| La neurona | `core/neurona_asociativa.py` |

Las figuras se redibujan sin ninguna DB:
- `python dibujar.py` en la carpeta del experimento 11;
- `python dibujar.py` en la carpeta del experimento 13.

**Con esto, el tema de la neurona asociativa queda cerrado en la v35.**

---

## 🌱 Novedades de la Versión v34.1 — La neurona aprende sola de verdad

> **En una frase:** con v34.0, una memoria **nueva** casi nunca llegaba a encender la neurona. Con v34.1 lo logra en unas **20 consolidaciones**, sin perder nada en la QA oficial.

### Cuánto tarda en aprender sola (v34.1)

La neurona practica **1 vez por cada consolidación** de la memoria (`consolidar`, `sueno` o cerrar sesión con `contexto_fin`). `aprender` deja el recuerdo en corto plazo y todavía no cuenta: 10 `aprender` + 1 `consolidar` = 1 práctica.

En v34.0 cada práctica hacía **2 preguntas a 2 recuerdos**: usaba 0.4 s de los 3 s que tiene permitidos. Medido con una memoria nueva que crece (5 recuerdos y 1 consolidación por sesión), en 80 sesiones juntó 20 preguntas de estudio y 7 de control. Necesita 150 y 40, así que **nunca** se encendía.

v34.1 cambia solo **qué practica en cada consolidación**:

1. **Usa el tiempo que ya tenía:** hasta **8 recuerdos × 7 preguntas**, siempre dentro de los mismos **3 s**. El costo sigue fijo: no crece con el tamaño de la memoria.
2. **Pregunta a lo ancho:** primero la 1.ª pregunta de los 8 recuerdos, luego la 2.ª de los 8... Si los 3 s se acaban (memoria grande, búsquedas más lentas), las preguntas quedan repartidas entre muchos recuerdos distintos y no amontonadas en dos. Así conoce más recuerdos y no se acostumbra a pocos.
3. **Repasa primero lo que le falta:** al elegir recuerdos al azar, empieza por el grupo del examen (estudio o control) al que más le faltan preguntas.

| Memoria nueva, 5 recuerdos por sesión | v34.0 | **v34.1** |
|---|---|---|
| Examen listo (150 estudio + 40 control) | nunca | **sesión 16** |
| La neurona empieza a trabajar | nunca | **sesión 21** |
| Sesiones trabajando (de 80) | 0 | **60** (0 retiros) |
| Tiempo por consolidación | 0.65 s | 2.15 s (tope 3 s) |

**¿Se pierde algo? No.** QA oficial sobre una copia del snapshot, con el mismo número de prácticas (561):

| | R@5 | R@1 | MRR | FP | Agente (MCP) R@1 / R@5 |
|---|---|---|---|---|---|
| Fórmula a mano (piso) | 99.89 | 91.66 | .949 | 0/40 | 92.34 / 99.09 |
| v34.0 | 100 | 94.86 | .969 | 0/40 | 94.97 / 99.54 |
| **v34.1** | **100** | **94.74** | **.968** | **0/40** | **94.74 / 99.54** |

La diferencia es 1 caso de 875, el ruido normal entre dos entrenamientos. Ninguna categoría queda por debajo de la fórmula y el GATE da OK.

**Lo honesto:**
- **Primer intento descartado:** el primer diseño (8 × 7 preguntando recuerdo por recuerdo) bajó la QA a R@1 93.26: conocía un tercio menos de recuerdos. De ahí sale "a lo ancho".
- **Memoria muy chica:** con solo 2 recuerdos por sesión, el motor duerme los que no se usan y quedan ~25 despiertos. Con tan pocos la fórmula alcanza y la neurona no se enciende, que es lo correcto.
- **Despertar:** a igual tiempo hace menos prácticas (cada una usa sus 3 s). `despertar_neurona.sh` mantiene su default de 500 prácticas (ahora ~22 min con ~900 recuerdos).

Todo el detalle, con las salidas textuales: [Experimento 09 — Que aprenda sola de verdad](docs/Mi%20neurona%20en%20el%20sistema/experimento_09_aprende_sola_de_verdad/). Pruebas nuevas en `tests/test_neurona.py`: preferencia por el grupo que falta, recién consolidados primero y nunca dormidos, costo fijo al elegir (DB de 50 o 50 000 recuerdos) y preguntas a lo ancho.

---

## Neurona cortical-hipocampal — recuperación por corrección

**Candidato local, encendido por defecto; no publicado.** La CLI y el MCP local por stdio pueden añadir sugerencias separadas a partir de correcciones que hayas confirmado. No se habilita por HTTP/SSE. `evidencia-sombra` sigue siendo el comando de auditoría de pasajes sobre respaldos aislados.

```sh
python -m core.lifecycle
biorag rutas confirmar ID_DEL_RECUERDO --fallo 'alerta de espacio' --exito 'volumen agotado' --contexto 'servidor'
biorag rutas listar
biorag buscar 'volumen nuevo' --contexto-ruta 'servidor'
biorag buscar 'volumen nuevo' --sin-rutas
biorag rutas revocar ID_DE_CONFIRMACION
```

Los comandos usan `BIORAG_PATH` o la memoria configurada. Para operar sobre una copia ya preparada, añade `--db /ruta/copia.db` a `rutas confirmar`, `rutas listar` o `rutas revocar`; `confirmar` imprime el ID que luego recibe `revocar`. Las sugerencias aparecen solo en la primera página de la búsqueda por frase normal, incluso si la página ya está llena, sin reemplazar ni reordenar resultados. La ruta no despierta un recuerdo: si está dormido lo omite; si vuelve a activo, solo será elegible si conserva el sello original. Si una lista de pistas supera el límite o no se pueden examinar todas las rutas dentro del techo operativo, la CLI se abstiene en lugar de elegir por el orden de los IDs. El interruptor solo controla las lecturas, no el registro ni la revocación.

**Para agentes MCP:** `recordar` (y su alias `buscar`) activa `usar_correcciones: true` por defecto en stdio. Pasa `contexto_ruta: "servidor"` si esa pista ya se conoce; si lo omites, se consideran los `sustantivos_clave` y las `parafrasis` explícitas de esa llamada, sin usar `cat` como pista ni inventar contexto. Apaga una llamada con `usar_correcciones: false` o todas con `BIORAG_RUTAS_CORRECCION=0`. Ninguno borra confirmaciones.

Si hay coincidencia, aparece una clave hermana de `resultados` en el JSON:

```json
{
  "sugerencias_confirmadas": [
    {"concepto": "id_original", "contenido": "Vista previa…", "evidencia": [
      {"confirmacion": "id_confirmacion", "palabras_consulta": ["volumen"], "palabras_contexto": ["servidor"]}
    ]}
  ]
}
```

En la primera página con el canal activo, si no aplica la clave vale `[]`. `trazabilidad.rutas_correccion.estado` distingue `consulta_no_elegible`, `sin_coincidencia`, `con_sugerencias` y `error_lectura`. Este último indica un fallo interno al leer las rutas: `aportadas: 0`, sin detalles de la excepción. No equivale a una búsqueda sin coincidencias. Con el canal apagado, no se añaden estos campos. No cambia `resultados`, `total` ni la paginación. Solo propone recuerdos activos que superan el filtro de categoría; respeta la vista previa o `completo`. Para filtros de fecha, autor, dimensiones, rol o vigencia, búsqueda profunda, modo estricto u orden cronológico, omite sugerencias en lugar de saltarse el filtro. Un respaldo sin esquema sigue devolviendo la búsqueda normal.

**¿Para qué existe?** Si la consulta A no muestra el recuerdo buscado y una reformulación B permite identificarlo, la búsqueda normal no aprende por sí sola de esa corrección. La ruta guarda el episodio **confirmado** para que una tercera consulta, C, pueda recibir una propuesta independiente con su evidencia. No inventa recuerdos ni deduce que dos frases son equivalentes solo porque una precedió a la otra.

![Anatomía: agujas de consulta, contexto e identidad, con salida suplementaria](docs/Mi%20neurona%20en%20el%20sistema/imagenes/anatomia_cortical_hipocampal.svg)

### Agujas y algoritmo

| Aguja | Señal | Función |
|---|---|---|
| Consulta | Palabras compartidas con la formulación fallida o con la reformulación confirmada. | Abre sondas del índice invertido. Se excluyen palabras vacías y tokens de menos de tres caracteres de estas señales. |
| Contexto | Una coincidencia de contexto independiente: no vale repetir la misma pista de la consulta o de la formulación guardada. | Ayuda a distinguir el mismo texto en episodios distintos. Sin apoyo suficiente, la ruta se abstiene. |
| Identidad y procedencia | Confirmación explícita, ámbito y sello del nodo SQLite original. | Controla que la ruta siga vinculada al mismo recuerdo; un candidato no confirmado, revocado o incompatible no se convierte en evidencia. |

La vía de rutas guarda correcciones revocables en SQLite. Normaliza consulta y contexto, consulta hasta **8 listas de 8 entradas** (64 lecturas de entradas como máximo) y examina hasta **16 rutas distintas** en ese tramo. Vota por coincidencias léxicas respaldadas por contexto y aparta rutas rivales cuya evidencia observada no las distingue. Ordena por votos y devuelve hasta cinco IDs suplementarios, con las pistas y la confirmación que los respaldan. Estos límites no cubren el SQL del motor base ni garantizan que toda colisión sea visible. No requiere LLM ni GPU.

El **scorer cortical experimental** es otro brazo, no el algoritmo de esta ruta: compara consulta y contexto, por separado, con firma del recuerdo y contenido mediante cuatro señales de trigramas. Se ensayó preselección híbrida de palabras de firma y trigramas ponderados, hasta **32 sondas / 256 entradas / 64 evaluaciones** y umbral de ensayo **0,30**. No confundir esos controles con el camino que abre el pasaje en la CLI.

![Arquitectura en sombra: búsqueda base separada de la propuesta y acceso al original bajo autorización](docs/Mi%20neurona%20en%20el%20sistema/imagenes/flujo_cortical_hipocampal.svg)

### Salida y alcance de la evidencia

La página base se devuelve intacta: la salida suplementaria no rellena huecos ni desplaza resultados. En la auditoría `evidencia-sombra`, con una política local y referencias explícitas se puede abrir el fragmento original verificando su identidad y hash, comprobar vigencia declarada cuando la política lo exige y reportar qué requisitos están respaldados y cuáles faltan. Una propuesta no equivale a una respuesta confirmada ni a una declaración de autoridad o cobertura general.

En un episodio del respaldo real previo al último endurecimiento de pistas se verificaron **0 → 1 → 0 pasajes** (sin ruta, activa, revocada) sin cambios de página base. Se usó una política estática. No demuestra vigencia dinámica real, rescate fuera del pool bruto, transferencia a episodios inéditos ni invariancia ante todas las colisiones. Tampoco sustituye una QA del candidato exacto.

[Uso y ciclo de vida](docs/RUTAS_CORRECCION.md) · [Scorer y experimentos](docs/NEURONA_CORTICAL_SOMBRA.md) · [QA y límites de prepublicación](docs/QA_CORTICAL_PREPUBLICACION.md)

## 🧠 Estrella C3 — neurona de ordenamiento de asociaciones

**Qué hace.** En cada respuesta de `recordar`, el campo `asociaciones_enriquecidas` (Canal 2) muestra, para cada
recuerdo del top, algunos vecinos ya enlazados en el grafo. C3 decide **en qué orden** aparecen esos vecinos antes
del corte. No crea ni borra enlaces, no cambia los resultados principales (Canal 1), no recibe la pregunta y no
decide qué respuesta es verdadera: solo intenta que una pista útil no quede fuera de la lista por culpa de un
enlace fuerte pero poco informativo. El agente toma la pista, reformula y verifica contra la fuente.

**Cómo puntúa.** Es un **modelo lineal congelado de 17 entradas**: los coeficientes están fijos; las entradas se
calculan para cada candidato.
- 9 entradas *one-hot* del tipo de enlace y 1 con el peso crudo de la arista;
- 7 «agujas» de texto entre la raíz y el vecino: `C_tfidf`, `R_max`, `R_pistas`, `X_r0_max`, `X_r0_min`,
  `S_tem_idf` y `B_r0`. Usan una tabla de rareza congelada (`rareza_EV.json`), no las frecuencias de tu base;
- puntaje = `w · ((x − μ) / σ)`, sin capa oculta, sin bono posicional (ε = 0) y sin reentrenamiento en servicio.

Los pesos (`pesos_congelados_ciclo3.json`) se entrenaron en el laboratorio con bases de control públicas en
es/en/zh/ja, sin usar la base privada. Su huella SHA-256 se comprueba al cargarlos.

**Topes que conserva.**
- Los enlaces `manual` y `manual_v7` quedan arriba de todo y fuera del modelo.
- Se muestran hasta 5 vecinos por raíz, con un máximo de 2 `sinonimo_explicito`.
- Solo entran vecinos activos con peso de arista ≥ 0,50.

**Si algo falla.** Si C3 no puede hidratar o puntuar cualquiera de las raíces, **toda** la respuesta de Canal 2
vuelve al orden histórico; nunca se mezclan órdenes. C3 solo lee la base (consultas `SELECT` en lotes de 400).

**Configuración.** `BIORAG_CANAL2_MODO=ancla_c3` (por defecto en el MCP), `historico` (sin C3) o
`manual_estable` (control sin inferencia). Reiniciar el servidor MCP tras cambiarlo. La llamada Python
`obtener_asociaciones_enriquecidas(...)` conserva `ancla_c3=False` por defecto: el modo de entorno lo aplica el
servidor MCP.

**Lo demostrado y sus límites.**
- En la prueba sellada del laboratorio, el modelo mejoró el MRR@5 sobre el orden histórico en los 4 idiomas
  (Ciclo 3). Es evidencia de laboratorio en bases de control, no una certificación sobre tu memoria.
- En el Paso 4 ningún retador con capa oculta superó a este modelo en Validación (4A.3); por eso se sirve el
  lineal congelado. La prueba final 4A.4 queda sellada y sin ejecutar.
- La rareza es la del corpus de laboratorio: un término muy frecuente en tu base pero ausente de esa tabla
  cuenta como raro. El [experimento de rareza local](docs/Mi%20neurona%20en%20el%20sistema/neurona_sinaptica_estrella/rareza_local/RESULTADOS_RAREZA_LOCAL.md) terminó sin activación: hubo mejoras en el arnés, pero el costo superó el límite acordado y aparecieron pérdidas de posición en la base evaluada.
- El gate canónico de 921 casos mide Canal 1; no valida por sí solo el orden de Canal 2.

Detalle técnico, anatomía y evidencia: [Neurona Sináptica Estrella](docs/Mi%20neurona%20en%20el%20sistema/neurona_sinaptica_estrella/README.md).

### Canal 2: ordenar pistas, no resultados principales

La [neurona C3](docs/Mi%20neurona%20en%20el%20sistema/neurona_sinaptica_estrella/README.md) ordena los vecinos de cada recuerdo en `asociaciones_enriquecidas`. BioRAG ya recorría su grafo sin ella; C3 existe para evitar que un vínculo fuerte pero poco útil desplace la pista con la que el agente podría reformular y verificar su respuesta. Sus **17 entradas y pesos congelados** son distintos de la neurona de 29 entradas y seis unidades ocultas del canal 1, descrita abajo.

![Estrella C3: modelo lineal de 17 entradas y límites del Canal 2](docs/Mi%20neurona%20en%20el%20sistema/imagenes/anatomia_c3_canal2.svg)

**Comparación por MCP, con y sin C3:** `./scripts/run_qa_suite.sh --canal2` usa copias equivalentes de un episodio sintético. Emite JSON con las pistas que vio cada brazo, las consultas adicionales y si verificó la respuesta. En el episodio del telescopio, el histórico verificó **1/2 con 6 llamadas** y C3 **2/2 con 5**; la variante con selector no mejoró ese resultado. El comando no sustituye el gate canónico de 921 casos ni prueba superioridad general. El histórico sigue disponible con `BIORAG_CANAL2_MODO=historico`; C3 está activa por defecto en esta rama.

## 🧠 Novedades de la Versión v34.0 — La Neurona de BioRAG

<p align="center">
  <img src="docs/Mi%20neurona%20en%20el%20sistema/imagenes/neurona_biorag.jpg" alt="La neurona de BioRAG: 29 agujas que convergen en un cuerpo con 6 neuronas ocultas, protegido por un escudo, cuyo axón ordena los resultados" width="100%">
</p>
<p align="center"><em>La neurona de BioRAG (ilustración). Agujas doradas: las señales de la fórmula. Agujas celestes: lo que aporta el agente. Los seis orbes: las neuronas ocultas. El escudo: las capas de protección. Las tarjetas: los resultados que ordena.</em></p>

> **En una frase:** BioRAG ahora tiene una pequeña neurona que **aprende sola, mientras se usa, a ordenar mejor los primeros resultados**. Empieza siendo exactamente la fórmula a mano y **nunca puede quedar por debajo de ella**.

La versión **v34.0** es mayor porque cambia el **comportamiento del ranking**: por primera vez una pieza aprendida puede mover el orden de lo que recibe el agente. También cambian tres valores por defecto del servidor MCP (ver [Otros cambios de la v34.0](#otros-cambios-de-la-v340)). La API no se rompe: las llamadas MCP son las mismas.

### 1. Por qué existe

La fórmula de BioRAG suma 17 señales ("agujas") con **pesos fijos puestos a mano**: BM25 vale 0.25, el Concept Hub 0.20, PPMI 0.15… Esos pesos son buenos en promedio, pero **la importancia de cada aguja depende del contexto**:
- En una búsqueda literal manda BM25.
- En una búsqueda por sinónimo, BM25 casi no aporta y pesan más los sinónimos, el PPMI y el grafo.
- Cuando el agente manda `sustantivos_clave`, la evidencia en ese campo vale más que una coincidencia suelta en el contenido.

Un peso fijo no puede capturar eso. Por eso la fórmula llegaba al Top-5 en el 100 % de los casos, pero el **primer lugar** fallaba en las categorías difíciles: sinónimo 56 %, por tema 63 %.

La neurona aprende **cuánto vale cada aguja según el contexto** y corrige el orden **solo cuando está segura**.

### 2. Qué tipo de neurona es

| Pregunta | Respuesta |
|---|---|
| **Arquitectura** | Perceptrón multicapa chico: **29 entradas → 6 neuronas ocultas (tanh) → 1 salida**. **186 pesos** en total (W 6×29, b 6, v 6). |
| **Qué produce** | Una **corrección residual** c(x) que se **suma** al score de la fórmula. Con c(x) = 0 el motor es idéntico al de siempre: los pesos a mano son el **ancla** y el **piso**. |
| **Qué aprende** | *Learning to rank* por lista: entropía cruzada sobre el softmax del top-k, es decir, "que la respuesta correcta quede primera". |
| **De dónde saca las respuestas correctas** | **Autosupervisión**. Cuando un recuerdo se consolida, la respuesta correcta se conoce: es ese recuerdo. El recuerdo se hace sus propias preguntas y el motor las responde en silencio. |
| **Cuándo aprende** | **Al consolidar** (cuando un recuerdo pasa de corto a largo plazo: `consolidar`, `sueno` o `contexto_fin`), nunca al buscar. Así la búsqueda no paga el entrenamiento. Una práctica por consolidación, sin importar cuántos `aprender` hubo antes. |
| **Cómo decide si lo aprendido sirve** | **Campeón y retador**: el retador estudia; solo reemplaza al campeón si gana en un examen que **nunca estudió** (la guardia) y no daña ninguna categoría. |
| **Cuánto cuesta** | **Fijo por operación**: hasta 8 recuerdos × 7 preguntas por ciclo, siempre dentro de un tope de 3 s, y memoria de examen de tamaño fijo. El costo no crece con el tamaño de la memoria. |
| **Dónde vive** | `core/memory/neurona.py` (la neurona) y `core/memory/neurona_examen.py` (el autoexamen). Su estado se guarda en la tabla `neurona_estado` de la misma DB. |

**La inspiración biológica (es inspiración, no simulación):**

| En el cerebro | En BioRAG |
|---|---|
| Dendritas que reciben señales | Las **29 agujas**: 17 de la fórmula y 12 de lo que pasó después y de lo que aporta el agente |
| Interneuronas | Las **6 neuronas ocultas**, que combinan agujas (por ejemplo: "sinónimo alto + BM25 bajo + vino del agente") |
| Axón que modula | La **corrección** que reordena el top-k |
| Consolidación durante el sueño (*replay* del hipocampo) | Aprende **al consolidar**, repasando recuerdos |
| *Primum non nocere* | El **margen "primero no dañar"** |
| Homeostasis | **Piso** (no bajar de la fórmula) y **techo** (dejar de entrenar cuando ya no mejora y despertar si algo cambia) |

### 3. Anatomía exacta

<p align="center"><img src="docs/Mi%20neurona%20en%20el%20sistema/imagenes/anatomia_neurona.png" alt="Anatomía de la neurona: 29 señales con sus nombres, 6 neuronas ocultas tanh, suma de corrección y regla de orden" width="100%"></p>

**Las 17 agujas de la fórmula a mano** (las mismas que suma `_calcular_score_hibrido`):

| Aguja (`código`) | Qué mide |
|---|---|
| BM25 léxico (`bm25_norm`) | Coincidencia de palabras (FTS5), normalizada |
| dimensiones (`dim_score`) | Coincidencia en los 13 ejes semánticos |
| palabras en el nombre (`concepto_ratio`) | Cuánto de la consulta está en el nombre del recuerdo |
| sinónimos (`sinonimos_ratio`) | Cuánto de la consulta está en sus sinónimos |
| latente / cadena (`latcad`) | Conexiones latentes o en cadena del grafo (la mayor de las dos) |
| grupo (`grupo_score`) | Pertenencia a un grupo temático |
| temático (`tematico_g`) | Afinidad temática (solo cuenta si hay evidencia léxica) |
| asociaciones (`asoc`) | Grado en el grafo sináptico (asociaciones / 20, tope 1) |
| predicados (`pred_score`) | Roles semánticos (SRL) |
| PPMI-SVD (`ppmi_score`) | Similitud vectorial PPMI+SVD (100 dims) |
| Concept Hub (`hub_match`) | Coincidencia por puentes de 5 ángulos |
| compresión (`ncd_score`) | Distancia de compresión normalizada |
| episodio (`episodio_score`) | Cercanía temporal (mismo episodio) |
| campo semántico (`campo_score`) | Atracción del campo semántico |
| Jensen-Shannon (`jsd`) | Divergencia de distribuciones |
| match exacto (`match_exacto`) | La consulta es el nombre del recuerdo |
| sinónimo casi exacto (`sin95`) | Sinónimos ≥ 0.95 |

**Las 12 señales de la vista y del agente** (lo que pasa *después* de la fórmula y el contexto de la búsqueda):

| Señal (`código`) | Qué mide |
|---|---|
| bono de convergencia (`bono_conv`) | Bono multicampo que recibió, normalizado (/0.085, tope 1.5) |
| evidencia por campo (`ev_concepto`, `ev_sinonimos`, `ev_sustantivos`, `ev_contenido`) | En qué campos del recuerdo apareció la consulta, incluidos los `sustantivos_clave` |
| peso sináptico (`peso`) | El peso del recuerdo (0–1) |
| ¿score con peso? (`con_peso`) | Si el score servido incluye el peso (camino MCP) |
| ¿vino del agente? (`con_agente`) | Si la búsqueda trae `sustantivos_clave` del agente |
| origen (`or_lexico`, `or_hub`, `or_no_literal`) | Por dónde llegó el candidato: léxico aprendido, Concept Hub o un camino no literal |
| sin rasgos (`sin_rasgos`) | Bandera: candidato inyectado sin pasar por la fórmula (sus 17 agujas van en 0) |

### 4. La matemática, paso a paso

**Símbolos**

| Símbolo | Significado |
|---|---|
| $k$ | Cuántos resultados ve quien busca: 5 por defecto, 10 por el MCP (tope `topk_max` = 10) |
| $x_i \in \mathbb{R}^{29}$ | Las 29 señales del resultado en el puesto $i$ |
| $\text{score}_i$ | El score que la fórmula a mano le dio y que se sirvió |
| $W, b, v$ | Los pesos de la neurona ($6 \times 29$, $6$, $6$) |
| $c(x)$ | La corrección que propone la neurona |
| $\varepsilon$ | El margen "primero no dañar" |
| $y$ | El puesto donde está la respuesta correcta (en el autoexamen) |

**1) La escala de la fórmula.** El score se lleva a logit, que es la escala natural para sumar evidencias. Por encima de 1 se prolonga en recta para que los matches exactos (que superan 1) no se recorten:

$$
g(s)=\begin{cases}\ln\dfrac{s}{1-s} & s<1-\epsilon_0\\[6pt] \ln\dfrac{1-\epsilon_0}{\epsilon_0}+\dfrac{s-(1-\epsilon_0)}{\epsilon_0(1-\epsilon_0)} & s\ge 1-\epsilon_0\end{cases}\qquad \epsilon_0=10^{-4},\quad s\in[10^{-4},\,50]
$$

**2) La corrección de la neurona:**

$$
c(x)=v^{\top}\tanh(Wx+b)
$$

**3) Cómo sirve (reordena el top-k).** Cada resultado del top-k recibe una clave, y el top-k se ordena por esa clave de mayor a menor:

$$
\text{clave}_i \;=\; g(\text{score}_i)\;+\;c(x_i)\;+\;\varepsilon\,(k-i),\qquad i=0,\dots,k-1
$$

El término $\varepsilon(k-i)$ es la **ventaja de la fórmula**: para subir un puesto, la neurona tiene que ganar por más de $\varepsilon$. Después del reorden, **los recuerdos y los scores son los mismos**: el score más alto se le asigna al nuevo primero, el segundo al nuevo segundo, y así. Por eso ningún umbral absoluto del motor (abstención, GABA, ráfaga, certeza, falsos positivos) ve números distintos.

**Regla de identidad:** si la consulta *es* el nombre de un recuerdo (con "_" = espacio) y la fórmula ya lo puso primero, sigue primero.

**4) Cómo aprende.** En el autoexamen se conoce el puesto $y$ de la respuesta correcta. La probabilidad que la neurona le da es un softmax sobre el top-k servido:

$$
p_i=\frac{e^{\,g(\text{score}_i)+c(x_i)}}{\sum_{j<k} e^{\,g(\text{score}_j)+c(x_j)}},\qquad
\mathcal{L}=-\frac{1}{n}\sum_{\text{casos}}\ln p_y\;+\;\frac{\lambda}{2}\lVert\theta\rVert^2,\quad \lambda=10^{-3}
$$

El gradiente se calcula a mano (retropropagación exacta, con $\partial\mathcal{L}/\partial s_i = p_i-\mathbb{1}[i=y]$) y se aplica con **Adam**: $\beta_1=0.9$, $\beta_2=0.999$, tasa $0.03$, **30 pasos por ciclo**. Si un paso produce NaN, infinito o pesos mayores a $10^3$, se descarta y se vuelve a los pesos anteriores.

**5) La guardia (el examen que nunca se estudia).** Un recuerdo es de guardia si

$$
\text{sha256}(\text{nombre})_{[0:8]} \bmod 5 = 0
$$

Eso es el **20 %**, siempre los mismos y sin azar. Sus preguntas nunca entran al entrenamiento: solo sirven para juzgar.

**6) ¿Asciende el retador? (la calibración "primero no dañar").** Se prueban los márgenes $\varepsilon \in \{0, 0.25, 0.5, 1, 1.5, 2, 3, 5, 8\}$ de menor a mayor. Se elige el **menor** con el que se cumplen **todas** estas condiciones:

1. **Cero pérdidas en la guardia:** ningún caso de guardia que la fórmula ponía primero deja de estarlo.
2. **Pérdidas totales ≤ 5 % de las ganancias** (en primer lugar).
3. **El Top-5 tampoco baja:** ningún caso de guardia sale del Top-5 y, en total, salen como mucho el 5 % de los que entran.
4. **Piso por categoría y por camino:** ninguna categoría del examen baja en R@1, MRR ni R@5, ni por el camino del agente ni por el crudo.
5. **Gana de verdad:** supera a la fórmula, o al campeón actual, en aciertos totales y no empeora la guardia.
6. **Piso contra el campeón** *(experimento 08)*: no le quita al campeón saliente lo que ya lograba. En ninguna categoría y camino puede quedar por debajo de él por más de $\tau$ casos, en ninguna de las tres métricas:

$$
m_{\text{retador}}(\text{cat}) \;\ge\; m_{\text{campeón}}(\text{cat}) - \tau,\qquad m\in\{\text{aciertos \#1},\ \textstyle\sum 1/\text{puesto},\ \text{aciertos top-5}\},\quad \tau=1
$$

   La tolerancia de un caso evita que la neurona se trabe por el ruido de un solo caso; dos o más casos cedidos en una categoría vetan el ascenso.


Si ningún margen cumple, no asciende. Si el **campeón** deja de cumplir algún día (porque la memoria cambió), **se retira** y vuelve la fórmula a mano.

**7) Anti-memorización:**

$$
\text{brecha}=\big(\text{acierto}_{\text{estudio}}-\text{acierto}_{\text{guardia}}\big)_{\text{retador}}-\big(\text{acierto}_{\text{estudio}}-\text{acierto}_{\text{guardia}}\big)_{\text{fórmula}}
$$

Si la brecha supera 0.05, el retador está memorizando lo que estudió en vez de generalizar. Entonces **no asciende** (aunque un margen grande lo deje "sin dañar") y se reinicia.

**8) Techo y despertar.** Tras **12 ciclos** sin mejorar, la neurona queda "tranquila": solo vigila, con la mitad del costo. Cuando entran **150 preguntas nuevas**, despierta y vuelve a estudiar.

### 5. El ciclo de vida

<p align="center"><img src="docs/Mi%20neurona%20en%20el%20sistema/imagenes/ciclo_de_vida.png" alt="Ciclo de vida de la neurona: consolidar, autoexamen, búsqueda silenciosa, vista, examen 80/20, estudio, ascenso, campeón en servicio, techo y despertar" width="100%"></p>

**El autoexamen.** Cada recuerdo genera sus propias preguntas, de forma determinista (el azar se siembra con su nombre):
- **variante gramatical** ("leccion backup bases datos");
- **typo** ("leccion backpu bkase dyatos");
- **sinónimo** ("leccion backup base informacion");
- **cruce de idioma** ("insight backup repository inputs");
- **pregunta natural** ("¿Cómo se hace leccion backup base datos?");
- **por tema** ("restaurar probando cada");
- **contenido**: como pregunta alguien que no sabe el nombre ("¿copia cada noche?").

No genera preguntas literales ni de dormidos, porque esas el motor ya las resuelve.

**Los dos caminos.** La neurona practica por los dos caminos reales, alternando:
- **agente**: como llega por el MCP `recordar`. Pide 3× candidatos, aplica convergencia sobre los 10 que verá el agente, usa el peso sináptico y los `sustantivos_clave` que un agente sacaría de la consulta.
- **crudo**: el motor solo, como la QA.

El piso es **por categoría y por camino**: ninguno de los dos puede bajar.

**Desfase 0.** Una sola función, `vista()`, arma lo que ve la neurona **desde la página tal como se sirve**. El autoexamen guarda esa vista y el servicio corrige esa misma vista, así que lo que se aprende y lo que se usa es idéntico **por construcción**. Medido: 0 de 289 consultas reales con desfase (la v4 tenía 46.7 %).

### 6. Las capas de protección

Cada capa cubre una falla concreta de "una neurona viva dentro de una memoria". Cada una tiene su prueba en `tests/test_neurona.py`.

| Falla posible | Capa que la cubre |
|---|---|
| Aprender de una búsqueda distinta a la que se sirve | **Vista única** (desfase 0) |
| Memorizar en vez de aprender | **Guardia del 20 %** + regla anti-memorización |
| Empeorar alguna categoría | **Piso** por categoría y camino (R@1, MRR, R@5); el campeón que daña se **retira** |
| Un retador gana en total cediendo una categoría que el campeón ya resolvía | **Piso contra el campeón**: más de 1 caso cedido en cualquier categoría y camino veta el ascenso |
| Cambiar el orden con poca seguridad | **Margen "primero no dañar"** auto-calibrado |
| Sacar un buen resultado del Top-5 (vista de 10) | Piso de R@5 + cero salidas de guardia del Top-5 |
| Cambiar los números que miran los umbrales | **Invariante de reorden**: mismos nodos y mismos scores; si no se cumple, se sirve la página original. Los mapas de score del MCP se permutan igual |
| Romper búsquedas literales | **Regla de identidad** |
| Entrenamiento que diverge (NaN, infinito) | **Pesos sanos**: se descartan y vuelven los anteriores |
| Errores repetidos | **Disyuntor**: 3 fallas seguidas → esa parte se pausa 1 h; el motor sigue igual |
| Dos aprendizajes a la vez (sueño + consolidar) | **Candado no bloqueante**: si está ocupada, se salta el ciclo |
| El autoexamen ensucia logs, accesos o el DMN | **Silencio por hilo**; otro hilo que busca a la vez no queda en silencio |
| Cambia la fórmula del motor (otra versión) | **Huella del motor**: lo aprendido se descarta y se empieza de cero |
| Estado corrupto en la DB | **Estado estricto**: si no se puede leer, se arranca limpio |
| Varios procesos sobre la misma DB (MCP + CLI) | **Refresco** por marca de tiempo |
| Un recuerdo acapara el examen | **Tope por recuerdo** (4) y memoria de tamaño fijo |
| Recuerdos borrados o dormidos en el examen | **Purga** al azar (20 por ciclo, costo fijo) |
| DB vacía o con pocos datos | Sin campeón: **el motor responde idéntico al de siempre** |

### 7. Resultados (para auditar)

Todo se midió sobre **copias** del snapshot canónico (nunca sobre el original ni sobre la DB viva) y está versionado en `docs/Mi neurona en el sistema/`.

<p align="center"><img src="docs/Mi%20neurona%20en%20el%20sistema/imagenes/curva_aprendizaje.png" alt="Curva de aprendizaje: aciertos en la guardia de la fórmula contra la neurona durante 500 ciclos, y latencia por ciclo" width="100%"></p>

<p align="center"><img src="docs/Mi%20neurona%20en%20el%20sistema/imagenes/qa_por_categoria.png" alt="QA oficial por categoría: piso de la fórmula a mano contra la neurona" width="100%"></p>

**Cómo leer las dos figuras:** la curva muestra la ejecución de laboratorio de 500 ciclos con **7 ascensos** (guardia: 74,5 % → 83,2 %); la gráfica por categoría acompaña la corrida de QA descrita abajo. Son mediciones distintas y ninguna es el gate de v36.3.

**QA oficial histórica (921 casos) sobre una copia del snapshot, después de `./scripts/despertar_neurona.sh` (500 ciclos, 17 min, 6 ascensos, 0 retiros):**

| Categoría (n) | R@5 piso → neurona | R@1 piso → neurona | MRR piso → neurona |
|---|---|---|---|
| cruce_idioma (8) | 100 → 100 | 62.50 → **75.00** | .740 → **.875** |
| dormido (65) | 100 → 100 | 100 → 100 | 1.000 → 1.000 |
| literal (487) | 100 → 100 | 99.59 → 99.59 | .998 → .998 |
| por_tema (65) | 100 → 100 | 63.08 → **78.46** | .772 → **.872** |
| pregunta_natural (65) | 100 → 100 | 93.85 → **96.92** | .964 → **.985** |
| sinonimo (55) | 100 → 100 | 56.36 → **60.00** | .721 → **.742** |
| typo (65) | 98.46 → **100** | 87.69 → **93.85** | .924 → **.964** |
| variante_gramatical (65) | 100 → 100 | 87.69 → **90.77** | .932 → **.947** |
| **GLOBAL (875)** | 99.89 → **100.00** | 91.66 → **94.06** | .949 → **.964** |
| negativos (40) | FP 0/40 → **0/40** | | |

*Piso = la tabla oficial con la fórmula a mano (la misma que da una DB sin campeón). Ninguna categoría baja en ninguna de las tres métricas; GATE OK. Salida textual: `docs/Mi neurona en el sistema/experimento_07_la_neurona_escucha/resultados/despertar/`.*

<p align="center"><img src="docs/Mi%20neurona%20en%20el%20sistema/imagenes/camino_mcp_y_desfase.png" alt="Camino real del agente por MCP y desfase v4 contra v5" width="100%"></p>

| Medición | Resultado |
|---|---|
| **Camino real del agente** (`recordar` por MCP, 875 casos) | R@1 **92.34 → 94.97**, R@5 99.09 → 99.31, MRR .951 → .967. En el primer lugar: +24 casos mejoran, 1 empeora |
| **Corpus nunca visto** (python-docs-es, por MCP) | Neutra: R@1 45.68 → 45.06, R@5 59.88 → 60.49 (+0 / −1 en el primer lugar) |
| **Desfase** (lo que estudia frente a lo que sirve) | **0 de 289** (la v4 tenía 46.7 %) |
| **Invariantes** (120 búsquedas MCP con y sin neurona) | **0 violaciones**: mismos nodos, mismos números, mismos umbrales |
| **Costo por ciclo** | p50 1,6 s y p95 3,5 s en la ejecución documentada; no establece latencia independiente del tamaño de la memoria |
| **Pruebas** | 407 pruebas unitarias aprobadas (50 de la neurona + 6 del despertar; v34.0: 402) |

**Lo que NO logra (dicho claro):**
- **No es "cero pérdidas" en consultas nunca vistas.** Por el camino del agente, 1 caso baja del primer lugar y 1 sale del Top-5 (del 3 al 6), frente a 24 que suben. En python-docs-es pierde 1 caso.
- **En un corpus que nunca vio, es neutra.** La gran mejora en ese corpus (R@1 31 → 46 %) vino del arreglo del MCP, no de la neurona.
- **En una DB nueva no hace nada al principio.** Necesita juntar un examen mínimo (150 casos de estudio y 40 de guardia) antes de poder ascender un campeón. Mientras tanto el motor es exactamente la fórmula a mano.

### 8. Cómo se usa

- **Viene encendida** y no requiere nada: aprende sola cada vez que se consolida la memoria (consolidar, dormir o cerrar sesión). Guardar con `aprender` deja el recuerdo en corto plazo; la práctica llega al consolidar.
- **Apagarla del todo:** `BIORAG_NEURONA=0` (el motor vuelve a ser exactamente la fórmula a mano).
- **Memorias que ya tienen muchos recuerdos:** ver [Despertar la neurona](#despertar-la-neurona-práctica-acelerada).
- **Ver su estado:** `./scripts/despertar_neurona.sh --estado`.
- **Borrar lo aprendido:** `./scripts/despertar_neurona.sh --olvidar --si`.

| Variable | Default | Qué controla |
|---|---|---|
| `BIORAG_NEURONA` | `1` | `0` = apagada del todo |
| `BIORAG_NEURONA_NODOS` / `_PREGUNTAS` | `8` / `7` | Recuerdos y preguntas por ciclo (topes; el presupuesto de 3 s corta antes si las búsquedas son lentas). Hasta v34.0 eran `2` / `2` |
| `BIORAG_NEURONA_PRESUPUESTO_S` | `3.0` | Tope de tiempo por ciclo (no empieza preguntas que no caben) |
| `BIORAG_NEURONA_TOPK` / `_TOPK_MAX` | `5` / `10` | Vista por defecto y tope de la vista |
| `BIORAG_NEURONA_LIMITE_AGENTE` | `10` | Cuántos ve el agente por el MCP (camino "agente") |
| `BIORAG_NEURONA_MIN_ESTUDIO` / `_MIN_GUARDIA` | `150` / `40` | Examen mínimo para empezar a entrenar |
| `BIORAG_NEURONA_MAX_ESTUDIO` / `_MAX_GUARDIA` | `1200` / `300` | Tamaño fijo de la memoria de examen |
| `BIORAG_NEURONA_TOPE_POR_NODO` | `4` | Máximo de casos de un mismo recuerdo |
| `BIORAG_NEURONA_PASOS` / `_LR` / `_L2` | `30` / `0.03` / `0.001` | Entrenamiento por ciclo (Adam) |
| `BIORAG_NEURONA_PACIENCIA` / `_DESPERTAR` | `12` / `150` | Ciclos sin mejora hasta el techo / preguntas nuevas para despertar |
| `BIORAG_NEURONA_MARGEN` | (auto) | Forzar el margen ε (≥ 0) |
| `BIORAG_NEURONA_TOL_CAMPEON` | `1` | Casos que un retador puede ceder frente al campeón en una categoría (τ) |
| `BIORAG_NEURONA_PAUSA_S` / `_REFRESCO_S` | `3600` / `30` | Pausa del disyuntor / cada cuánto mira si otro proceso escribió |

**Simbología de los dibujos:**
- 🟡 **dorado**: las 17 agujas de la fórmula a mano;
- 🔵 **celeste**: las 12 señales de la vista y del agente;
- 🟣 **violeta**: las 6 neuronas ocultas (tanh), el examen y el estudio;
- 🟢 **verde**: la corrección, el ascenso y el campeón en servicio;
- 🔴 **rojo**: lo que estaba mal antes (MCP con auto-paráfrasis, desfase de la v4) o un límite (presupuesto de tiempo).

### 9. La historia: trece experimentos (01–09 esta neurona; 10–13 la [neurona asociativa](#-novedades-de-la-versión-v350--la-neurona-asociativa-sináptica))

| # | Experimento | Qué se aprendió |
|---|---|---|
| 01 | [Pesos aprendidos](docs/Mi%20neurona%20en%20el%20sistema/experimento_01_pesos_aprendidos/) | Los pesos a mano no son óptimos: aprenderlos mejora el R@1 |
| 02 | [Examen sellado](docs/Mi%20neurona%20en%20el%20sistema/experimento_02_examen_sellado/) | Medir sobre casos nunca vistos; sin eso, una "mejora" puede ser memoria |
| 03 | [Ideas de la conversación](docs/Mi%20neurona%20en%20el%20sistema/experimento_03_ideas_conversacion/) | En una búsqueda real nadie dice cuál era la respuesta correcta → hace falta autoexamen |
| 04 | [Autoaprendizaje](docs/Mi%20neurona%20en%20el%20sistema/experimento_04_autoaprendizaje/) | El recuerdo se pregunta a sí mismo; campeón y retador con guardia |
| 05 | [Neurona cableada](docs/Mi%20neurona%20en%20el%20sistema/experimento_05_neurona_cableada/) | Aprende en vivo al consolidar, con costo fijo |
| 06 | [Capas de protección](docs/Mi%20neurona%20en%20el%20sistema/experimento_06_capas_de_proteccion/) | 21 modos de falla cubiertos; margen "primero no dañar" |
| 07 | [La neurona escucha](docs/Mi%20neurona%20en%20el%20sistema/experimento_07_la_neurona_escucha/) | Desfase 0, los dos caminos, vista de 10, piso de R@5; y el camino MCP arreglado |
| 08 | [Piso contra el campeón](docs/Mi%20neurona%20en%20el%20sistema/experimento_08_piso_contra_el_campeon/) | Un retador ya no puede ganar cediendo una categoría; A/B determinista: en datos reales la regla nunca tuvo que actuar |
| 09 | [Que aprenda sola de verdad](docs/Mi%20neurona%20en%20el%20sistema/experimento_09_aprende_sola_de_verdad/) | v34.1: 1 práctica por consolidación; preguntar a lo ancho dentro de los 3 s. Una DB nueva enciende la neurona en ~20 consolidaciones; la QA queda igual |
| 10 | [Neuronas del motor](docs/Mi%20neurona%20en%20el%20sistema/experimento_10_neuronas_del_motor/) | v35: el molde de las neuronas modulares y el mapa de dónde nacen las sinapsis; se estudió la hormiguita (Gemini) |
| 11 | [La neurona asociativa](docs/Mi%20neurona%20en%20el%20sistema/experimento_11_neurona_asociativa/) | v35: 5 agujas calibradas de fábrica en 7 memorias; AUC 0.88–0.997 en memorias nunca vistas; examen a mano de Dennys AUC 0.73; la parte que aprende queda apagada |
| 12 | [La neurona en el motor](docs/Mi%20neurona%20en%20el%20sistema/experimento_12_neurona_en_el_motor/) | v35: poner el peso de nacimiento deja la QA idéntica → revertido |
| 13 | [Enlaces del agente y ruido](docs/Mi%20neurona%20en%20el%20sistema/experimento_13_enlaces_del_agente_y_ruido/) | v35: los enlaces del agente, intocables; el ruido ayuda a buscar; cortar al nacer baja el recall; se investigó qué asociaciones podría ver el agente. Cierre histórico de v35 |

Las figuras se regeneran con `python "docs/Mi neurona en el sistema/imagenes/generar_figuras.py"`: los nombres de las señales salen del código y las curvas de los resultados versionados.

### Otros cambios de la v34.0

- **MCP `recordar`: auto-paráfrasis y auto-dimensiones apagadas por defecto.** Medido por el camino real del agente, bajaban el recall: con ellas, 39 casos quedaban fuera del Top-5. Se reactivan con `BIORAG_MCP_AUTO_PARAFRASIS=1` y `BIORAG_MCP_AUTO_DIMS=1`, que ahora son deterministas. Las paráfrasis y dimensiones que manda el agente se usan siempre.
- **MCP stdio limpio.** Los `print()` del motor iban al canal JSON-RPC y podían corromper la sesión del IDE: tras 120 `vincular`, 77 líneas no eran JSON. Ahora van a stderr: 0 líneas corruptas.
- **Sin corte por antigüedad por defecto** (`BIORAG_STALE_HARD_CUTOFF=0`). BioRAG es memoria de largo plazo y no esconde recuerdos por fecha salvo que se pida. Antes el valor era 365, pero nunca llegaba a aplicarse por un JOIN a una tabla mal nombrada; ahora no puede encenderse solo.
- **Nuevo script** `scripts/despertar_neurona.sh` (ver la zona de operaciones).

---

## 🚀 Novedades de la Versión v33.0 — Protocolo Cognitivo Simétrico de Sustantivos Clave

La versión **v33.0** introduce un cambio arquitectónico y contractual mayor en el subsistema de ingestión y recuperación de BioRAG: la formalización del **protocolo cognitivo simétrico de `sustantivos_clave`** con validación anticipada (*fail-fast*) previa a la base de datos en todas las herramientas MCP del ciclo de vida de la memoria.

### 🧠 1. El Contrato Cognitivo de `sustantivos_clave`

En BioRAG, los `sustantivos_clave` **no constituyen un inventario sintáctico o automático de todas las palabras nominales** presentes en un texto, sino un **anclaje semántico de alto nivel que responde a la pregunta cognitiva fundamental:**

> *"¿De qué conceptos temáticos trata centralmente este recuerdo o esta intención de búsqueda?"*

- **Propósito:** Anclar los recuerdos en el conectoma asociativo y permitir el cruce de evidencia multicampo (FTS5 + Sustantivos + Grafo + PPMI-SVD).
- **Pauta Cognitiva Recomendada:** Entre **2 y 4 términos centrales** de alta carga conceptual.
- **Rango Técnico Aceptado:** El motor admite un rango más amplio (hasta 10 términos) para acomodar intenciones complejas o dominios con terminología multifacética, preservando la agilidad del agente.
- **Normalización Automática:** Los términos se sanean de forma determinista (conversión a minúsculas, eliminación de espacios superfluos, deduplicación preservando orden).

---

### ⚖️ 2. Diferenciación Simétrica: Escritura vs. Búsqueda Textual

El motor distingue con rigor matemático la asimetría funcional entre la fase de almacenamiento de conocimiento y la fase de consulta:

| Operación | Herramientas MCP Afectadas | Rango de Términos Únicos | Justificación Cognitiva |
|---|---|:---:|---|
| **Escritura / Ingestión** | `aprender`, `guardar`, `agregar_sustantivos` | **2 a 10** | Un recuerdo persistente requiere al menos dos anclas conceptuales para poder integrarse en el conectoma y permitir el cierre asociativo triádico. |
| **Búsqueda Textual** | `recordar`, `buscar` | **1 a 10** | Una consulta del usuario puede ser genuinamente atómica (ej. *"vacaciones"*, *"arquitectura"*, *"hipertensión"*), por lo que exigir un mínimo de dos términos bloquearía intenciones válidas. |
| **Consultas Estructurales / Cronológicas** | `recordar(limite=N)` (sin texto) | **0 (Exento)** | Consultas puramente de exploración cronológica o navegacional sobre la memoria no requieren términos temáticos. |
| **Consultas Dimensionales Puras** | `buscar(dimensiones=...)` (sin texto) | **0 (Exento)** | Filtrado estricto por coordenadas espaciales o ejes semánticos sin texto libre. |

---

### 🛡️ 3. Validación Fail-Fast Antes de la Base de Datos (Pre-DB)

Toda llamada MCP que involucre texto de búsqueda o almacenamiento es interceptada y validada **antes de abrir transacciones, solicitar locks o emitir I/O contra SQLite**. Si los términos clave no cumplen el contrato, la herramienta rechaza la ejecución de inmediato y responde con un **error estructurado normalizado**.

**El parámetro `sustantivos_clave` es de tipo `Optional[str]`** — una cadena de texto con términos separados por comas (ej. `"arquitectura, componentes, biorag"`). No es una lista/array JSON.

Los códigos de error son **distintos según la operación**:

| Código | Emitido por | Condición |
|---|---|---|
| **`SUSTANTIVOS_CLAVE_REQUERIDOS`** | `recordar`, `buscar` (búsqueda textual) | Parámetro omitido o vacío en consulta con texto libre. |
| **`SUSTANTIVOS_CLAVE_AUSENTES`** | `aprender`, `guardar`, `agregar_sustantivos` (escritura) | Parámetro omitido o vacío en operación de ingestión. |
| **`SUSTANTIVOS_CLAVE_CANTIDAD_INVALIDA`** | Todas las herramientas | Términos únicos fuera del rango permitido (< 2 en escritura, < 1 en búsqueda, > 10 en ambas). |
| **`SUSTANTIVOS_CLAVE_FORMATO_INVALIDO`** | Todas las herramientas | Algún término individual no cumple el formato (2–15 chars, sin espacios, solo alfanuméricos y guion bajo). |

Este diseño *fail-fast* garantiza que el agente reciba retroalimentación diagnóstica inmediata sin degradar el rendimiento del motor ni dejar conexiones pendientes en el motor de persistencia.

---

### 🏷️ 4. Regla Ontológica sobre el Nombre del Nodo

El identificador o nombre canónico de un nodo (ej. `biorag_v33_0_arquitectura_core`) cumple una función de clave única de identificación en el grafo, no de metadato asociativo:

1. **Prohibición de copia indiscriminada:** No se debe volcar el slug o identificador técnico completo (con guiones bajos o numeración de versión) como una etiqueta monolítica.
2. **Extracción temática autorizada:** Sí se autoriza y aconseja extraer palabras o raíces individuales del nombre cuando representen conceptos sustantivos reales del recuerdo (ej. `["biorag", "arquitectura"]`).

---

### ⚠️ 5. Compatibilidad y Guía de Migración MCP (Breaking Change v33.0)

> [!WARNING]
> **CAMBIO DE CONTRATO INCOMPATIBLE (BREAKING CHANGE):**
> En versiones anteriores (`v32.x`), las herramientas de búsqueda textual (`recordar` y `buscar`) permitían consultas con solo el parámetro `query` o `texto`. A partir de **v33.0**, omitir `sustantivos_clave` en una búsqueda textual provoca un rechazo inmediato en tiempo de ejecución. Los clientes e integraciones MCP deben actualizarse.

#### Ejemplos de Llamadas MCP Actualizadas

##### 1. Búsqueda en memoria (`recordar`)
```json
// LLAMADA VÁLIDA (v33.0) — sustantivos_clave es una cadena, no un array
{
  "name": "recordar",
  "arguments": {
    "query": "¿Cuáles son los componentes de la arquitectura de BioRAG?",
    "sustantivos_clave": "arquitectura, componentes, biorag",
    "limite": 5
  }
}
```

##### 2. Búsqueda general (`buscar`)
```json
// LLAMADA VÁLIDA (v33.0) — sustantivos_clave es una cadena, no un array
{
  "name": "buscar",
  "arguments": {
    "texto": "protocolo de calibración conforme con percentil adaptativo",
    "sustantivos_clave": "calibracion, percentil, conforme",
    "limite": 5
  }
}
```

##### 3. Ingestión de memoria (`aprender` / `guardar`)
```json
// LLAMADA VÁLIDA (v33.0) — sustantivos_clave es una cadena, no un array
{
  "name": "aprender",
  "arguments": {
    "concepto": "protocolo_sustantivos_clave_v33",
    "contenido": "Reglas de validación fail-fast para términos temáticos en búsquedas e ingestión.",
    "sustantivos_clave": "protocolo, validacion, sustantivos",
    "busqueda_previa": true,
    "bridges": [
      {"text": "protocolo cognitivo temático de búsqueda", "angle": "sinonimo"},
      {"text": "búsqueda sin términos clave falla silenciosamente", "angle": "problema"},
      {"text": "validacion fail-fast pre-db con errores estructurados", "angle": "solucion"},
      {"text": "agente necesita anclar conceptualmente la búsqueda", "angle": "situacion"},
      {"text": "qué palabras clave debo poner al buscar en BioRAG", "angle": "ingenuo"}
    ]
  }
}
```

##### 4. Enriquecimiento posterior (`agregar_sustantivos`)
```json
// LLAMADA VÁLIDA (v33.0) — sustantivos como lista de strings
{
  "name": "agregar_sustantivos",
  "arguments": {
    "concepto": "protocolo_sustantivos_clave_v33",
    "sustantivos": ["arquitectura", "contrato"]
  }
}
```

---

## 🚀 Novedades de la Versión v32.4

### 🌐 1. DimensionHub — Semántica de Mundo Abierto para Valores de Dimensión (`catalog_methods.py`)

**Por qué se hizo:**
El sistema de dimensiones semánticas tenía un modelo de **mundo cerrado rígido**: si un agente enviaba un valor de dimensión que no existía exactamente en el catálogo (ej: `"preocupacion_leve"` en lugar del valor registrado `"preocupacion"`), el sistema lo descartaba silenciosamente como inválido. Esto forzaba a los modelos a memorizar el catálogo exacto y rompía la recuperabilidad cuando el vocabulario del agente difería mínimamente del catálogo oficial.

**Qué se cambió:**

#### 1.1 Nueva función `_normalizar_nombre_dimension(nombre)` — Paso de sanitización universal
- Aplica normalización **NFD + eliminación de diacríticos** → elimina tildes y cedillas automáticamente.
- Convierte a **snake_case** ASCII: espacios, guiones y puntos → guión bajo; elimina todo carácter no alfanumérico.
- Colapsa guiones bajos múltiples, elimina guiones al inicio/fin, trunca a 80 chars.
- Valida integridad: retorna `None` si el resultado es vacío, menor a 2 chars, o empieza con dígito.
- **Invariante de dominio-agnóstico garantizada**: la función no conoce ningún vocabulario de dominio; opera 100% a nivel de caracteres.

#### 1.2 Refactoring de `_resolver_dimension_ids` y Unicidad por Eje (`tipo_id, name`)
- **Antes**: buscaba solo dimensiones **YA existentes** con `WHERE name IN (...)` sin filtrar por tipo de eje, y descartaba las que no encontraba. Además, el esquema usaba `name TEXT UNIQUE NOT NULL` global.
- **Ahora** (mundo abierto con aislamiento por eje):
  - Normaliza cada nombre vía `_normalizar_nombre_dimension`.
  - Búsqueda e inserción con scope por eje: `WHERE name = ? AND tipo_id = ?` respaldado por el constraint `UNIQUE(tipo_id, name)` y migración automática. Dos ejes distintos (ej. `emocion` y `cualidad`) pueden albergar el mismo valor sin colisión cruzada.
  - Si el valor **ya existe** en ese eje → reutiliza su ID.
  - Si **no existe** → lo **auto-crea** en dicho eje con `auto_generada=1, confianza=0.7` y retorna su nuevo ID.
  - Si el nombre es **innormalizable** (emoji puro, cadena numérica, vacío) → lo agrega a la lista `invalidos`.
- **Retorno ampliado**: retorna `(ids_validos, invalidos, creadas)` — el tercer elemento lista los nombres auto-creados para trazabilidad en logs.
- **Alcance y gobernanza ontológica**: DimensionHub elimina el descarte silencioso y hace recuperables los valores fuera del catálogo predeterminado. El control de fragmentación semántica se gestiona mediante el protocolo *catálogo-first* en los prompts y herramientas de consulta (`listar_dimensiones`).

#### 1.3 Actualización de callers y pruebas unitarias
- [`core/memory/ingest.py`](core/memory/ingest.py): desempaquetado actualizado de `ids_validos, _, _ = _resolver_dimension_ids(...)`.
- [`test_memory.py`](test_memory.py): cuatro llamadas directas en el test de ráfagas de dimensiones actualizadas a 3 valores.
- Corrección de pruebas en `tests/test_sustantivos_clave_validacion.py` y `tests/test_sustantivos_clave_tools.py` ajustadas a la ampliación de rango de `sustantivos_clave` (2 a 10 términos).

---

### 🧩 2. Saneamiento Ontológico del Auto-Clustering y Migraciones (`core/auto_clustering.py`)

**Por qué se hizo:**
El algoritmo de detección de comunidades (clustering sobre el conectoma) introducía dos fuentes de **ruido ontológico** en el catálogo de dimensiones:
1. Los nombres de clusters autodetectados usaban el prefijo crudo `auto_` (ej. `auto_cluster_1`), generando entradas poco legibles y confusas al listarse en herramientas como `listar_dimensiones` o en el árbol sugerido de `aprender`.
2. Las banderas de control de migraciones internas (como `migration_autoclustering_v1`) se guardaban como si fuesen "dimensiones semánticas" dentro de la tabla `dimensiones_semanticas`, mezclando el estado operativo de la infraestructura con el conocimiento ontológico real del dominio.

**Qué se cambió:**
- **Prefijo Semántico `tema_`:** Las dimensiones emergentes detectadas por clustering ahora reciben de forma consistente el prefijo legible `tema_` (ej: `tema_cluster_3`), indicando claramente que agrupan una afinidad temática emergente.
- **Tabla dedicada `migraciones_ejecutadas`:** Se desacopló completamente el estado operativo del catálogo semántico. Las marcas de migraciones ejecutadas 