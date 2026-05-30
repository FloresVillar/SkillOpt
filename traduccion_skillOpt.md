# SkillOpt: Estrategia Ejecutiva para Habilidades de Agente Auto-Evolutivas

**Yifan Yang¹·\*·‡ · Ziyang Gong² · Weiquan Huang³ · Qihao Yang² · Ziwei Zhou⁴**  
**Zisu Huang⁴ · Yan Li² · Xuemei Gao¹ · Qi Dai¹ · Bei Liu¹**  
**Kai Qiu¹ · Yuqing Yang¹ · Dongdong Chen¹ · Xue Yang²·‡ · Chong Luo¹**

¹ Microsoft · ² Universidad Jiao Tong de Shanghái · ³ Universidad Tongji · ⁴ Universidad Fudan

---

## Resumen

Las habilidades de los agentes hoy en día son elaboradas a mano, generadas en un solo paso, o
evolucionadas mediante auto-revisión poco controlada — ninguna de estas aproximaciones se comporta
como un optimizador de aprendizaje profundo para la habilidad, y ninguna mejora de forma confiable
sobre su punto de partida bajo retroalimentación. Argumentamos que la habilidad debería en cambio
ser *entrenada* como el estado externo de un agente congelado, con la misma disciplina que hace
que la optimización en el espacio de pesos sea reproducible.

**SkillOpt** es, a nuestro conocimiento, el primer optimizador de texto *controlable* y sistemático
para habilidades de agentes: un modelo optimizador separado convierte trayectorias con puntuación en
ediciones acotadas de tipo añadir/eliminar/reemplazar sobre un único documento de habilidad, y una
edición es aceptada solo cuando mejora estrictamente una puntuación de validación reservada.
Un presupuesto de tasa de aprendizaje textual, un buffer de ediciones rechazadas, y una actualización
lenta/meta por época hacen que el entrenamiento de habilidades sea estable sin añadir ninguna llamada
adicional al modelo en tiempo de inferencia durante el despliegue.

En seis benchmarks, siete modelos objetivo y tres entornos de ejecución (chat directo, Codex,
Claude Code), SkillOpt es el mejor o está empatado en las **52 celdas evaluadas (modelo, benchmark,
entorno)** y supera a todos los competidores por celda entre habilidades humanas, LLM de un solo paso,
Trace2Skill, TextGrad, GEPA y EvoSkill. En GPT-5.5 eleva la precisión promedio sin habilidad en
+23.5 puntos en chat directo, +24.8 dentro del bucle agéntico de Codex, y +19.1 dentro de Claude Code.
Los experimentos de transferencia demuestran además que los artefactos de habilidad optimizados retienen
valor al trasladarse entre escalas de modelos, entre entornos Codex y Claude Code, y hacia un benchmark
de matemáticas cercano sin optimización adicional.

**Código:** https://aka.ms/SkillOpt  
**Correspondencia:** yifanyang@microsoft.com · yangxue2019-sjtu@sjtu.edu.cn  

\* Contribución igual. ‡ Autores de correspondencia.<br>
**Resumen para el lector**


---

## 1. Introducción

Los modelos de lenguaje de frontera se despliegan cada vez más como agentes, desde invocadores de
un solo prompt hasta entornos de ejecución multi-paso con herramientas, archivos y verificadores [1–4].
En estos escenarios, la adaptación al dominio ya no se limita a los pesos del modelo ni a los prompts:
también requiere mejorar los *procedimientos* mediante los cuales el agente recopila evidencia, llama
herramientas, sigue convenciones del dominio y formatea salidas [5, 6].

Las **habilidades de agente** proporcionan una interfaz natural para esta adaptación procedural [7, 8]:
una habilidad es un artefacto de lenguaje natural portable que empaqueta procedimientos, heurísticas
de dominio, políticas de herramientas, restricciones de salida y modos de fallo, permitiendo que un
agente congelado se adapte mediante texto externo.

Si el objeto recurrente de adaptación es el procedimiento del agente, el documento de habilidad en sí
mismo debería ser entrenable. Sin embargo, la adaptación de pesos suele no estar disponible para
modelos de frontera cerrados y resulta costosa para los abiertos, mientras que las habilidades escritas
manualmente o generadas en un solo paso son frágiles en dominios o entornos objetivo específicos.

Sistemas recientes convierten la experiencia de ejecución en artefactos de texto reutilizables —
destilando lecciones de trayectorias, refinando carpetas de habilidades mediante análisis de fallos,
construyendo bibliotecas de habilidades específicas del dominio, u optimizando prompts desde
retroalimentación de trayectorias [9–13] — pero dejan abierta una pregunta más fundamental:
si las habilidades son la capa de adaptación, ¿cómo deberían optimizarse?

**Nuestra idea clave** es tratar la edición de habilidades como un proceso de adaptación de dominio
controlable, con el documento de habilidad como el estado externo, un modelo de frontera adicional
como el optimizador, y controles al estilo del entrenamiento sobre evidencia, tamaño de paso,
validación y dirección de actualización.

Presentamos **SkillOpt**, un optimizador en el espacio de texto para habilidades de agentes. Dado un
dominio objetivo, una habilidad inicial y el modelo que se está adaptando, SkillOpt muestrea
repetidamente lotes de trayectorias, analiza éxitos y fallos, y le solicita a un modelo optimizador de
frontera que proponga ediciones estructuradas de tipo añadir/eliminar/reemplazar. Luego agrega y
clasifica los candidatos de edición bajo un presupuesto de tasa de aprendizaje textual, aplica una
actualización acotada al documento de habilidad, y evalúa la habilidad candidata en una partición de
selección reservada antes de aceptarla.

Las ediciones rechazadas se retienen como retroalimentación negativa, mientras que la actualización
lenta/meta por época preserva regularidades a más largo plazo. La Figura 1 muestra una vista
esquemática de este bucle. La salida desplegada es un archivo compacto `best_skill.md` de
aproximadamente 300–2,000 tokens, manteniéndose el modelo adaptado y el entorno de ejecución fijos.
<p>
<img src="imagenes/skillopt_figura1.png" width="75%">
</p>
### La analogía con el aprendizaje profundo es operativa, no decorativa

| Concepto en DL         | Equivalente en SkillOpt                        |
|------------------------|------------------------------------------------|
| Parámetro              | Documento de habilidad                         |
| Dirección del gradiente| Dirección de edición derivada de la trayectoria|
| Tasa de aprendizaje    | Presupuesto de ediciones                       |
| Verificación de validación | Compuerta de selección reservada           |
| Configuración de entrenamiento estable | Lote / minilote / scheduler / compuerta |
| Resultado              | Mejor habilidad específica de la tarea         |

La analogia de aprendizaje profunda es operativa, no meramente decorativa.
Los tamaños del lote de rollout y de reflexión controlan el ruido en la evidencia utilizada para cada
edición; la tasa de aprendizaje textual y el scheduler controlan cuánto puede alejarse una versión de
habilidad de la anterior; la compuerta reservada juega el rol de la validación; y la actualización
lenta/meta por época actúa como un término de momentum, transportando direcciones de edición
estables a través de épocas.

Esta estabilidad es crucial: si las revisiones consecutivas de la habilidad se alejan demasiado o en
direcciones inconsistentes, las ediciones rechazadas y las ediciones previamente aceptadas ya no
proporcionan un historial de optimización significativo. Con actualizaciones acotadas y validadas,
cada revisión permanece suficientemente cerca de la anterior para que las llamadas posteriores al
optimizador puedan aprender de lo que ayudó, lo que falló y lo que debería preservarse.

Realizamos, a nuestro conocimiento, el primer estudio sistemático de la optimización de habilidades
como método de entrenamiento de adaptación de dominio para agentes de frontera. Evaluamos SkillOpt
en seis benchmarks que cubren QA, hojas de cálculo, documentos, matemáticas y toma de decisiones
incorporada, a través de siete modelos objetivo de GPT a escala de frontera hasta Qwen a pequeña escala,
y bajo tres modos de ejecución (chat directo, entorno Codex, entorno Claude Code).

De las 52 celdas evaluadas (modelo objetivo, benchmark, entorno), SkillOpt es el mejor o empatado
en las 52. Con GPT-5.5 en chat directo, eleva SearchQA de 77.7 a 87.3, SpreadsheetBench de 41.8 a
80.7, OfficeQA de 33.1 a 72.1, DocVQA de 78.8 a 91.2, LiveMathematicianBench de 37.6 a 66.9, y
ALFWorld de 83.6 a 95.5 (una ganancia promedio de +23.5 puntos sobre ninguna habilidad), y también
supera a la línea base más fuerte por celda entre habilidades humanas, LLM de un solo paso,
Trace2Skill, TextGrad, GEPA y EvoSkill por +5.4 puntos en promedio.

La misma interfaz de optimización es efectiva dentro de bucles de ejecución estilo Codex y Claude Code,
elevando GPT-5.5 en +24.8 y +19.1 puntos sobre ninguna habilidad respectivamente, y superando a
EvoSkill en +14.0 y +3.2 puntos.

Los artefactos aprendidos también se transfieren más allá del entorno de entrenamiento exacto. Una
habilidad de SpreadsheetBench entrenada en GPT-5.4 mejora cada variante GPT más pequeña que
probamos; una habilidad entrenada en Codex para hojas de cálculo se transfiere a Claude Code con una
ganancia de +59.7 puntos; y una habilidad de OlympiadBench produce ganancias positivas en
Omni-MATH. Estos resultados de transferencia son importantes para el valor de aplicación del paper:
una habilidad puede optimizarse una vez, auditarse como texto, y reutilizarse en modelos, entornos o
tareas relacionadas sin cambiar los pesos del modelo.

Nuestras ablaciones explican por qué esto funciona. El aprendizaje textual acotado supera a la
reescritura sin control; la validación por compuerta previene que propuestas dañinas se acumulen; el
buffer de pasos rechazados convierte las ediciones fallidas en retroalimentación negativa; y la
actualización lenta/meta por época mejora el refinamiento a largo horizonte sin inflar la habilidad
desplegada. Finalmente, los estudios de caso por benchmark muestran que las habilidades aprendidas
permanecen compactas (300–2,000 tokens después de solo 1–4 ediciones aceptadas), inspeccionables
y procedurales en lugar de específicas a instancias.

### Nuestras contribuciones son las siguientes:

- Formulamos el aprendizaje de habilidades de agente como optimización sobre un estado externo de
  lenguaje natural e introducimos **SkillOpt**, un optimizador agnóstico al entorno con lotes de
  rollout, minilotes de reflexión, ediciones de añadir/eliminar/reemplazar, tasas de aprendizaje
  textuales, schedulers, aceptación reservada, buffers de ediciones rechazadas y actualización
  lenta/meta por época.

- Proporcionamos un amplio estudio empírico en seis benchmarks, siete modelos objetivo y tres
  entornos de ejecución, mostrando que SkillOpt es el mejor o empatado en 52 de 52 celdas y
  supera a las líneas base de sin-habilidad, habilidad humana, habilidad LLM de un solo paso,
  optimización de prompts (TextGrad, GEPA) y evolución de habilidades (Trace2Skill, EvoSkill)
  bajo todos los modelos.

- Validamos el diseño de optimización mediante ablaciones de componentes y tres formas de
  transferencia (entre modelos, entre entornos, entre benchmarks), mostrando que el artefacto de
  habilidad exportado es compacto, reutilizable y desplegable sin actualizaciones de pesos del modelo.
> **En una frase:** SkillOpt trata el documento de habilidad como el parámetro entrenable de un agente congelado, optimizándolo con ediciones acotadas, compuerta de validación y actualización lenta/meta — logrando ganancias promedio de +23.5 puntos sin modificar ningún peso del modelo.

## 2. Trabajo Relacionado

### Autoajuste de prompts y búsqueda de configuración de agentes

**GEPA** demuestra que la retroalimentación de trayectorias puede guiar la evolución reflexiva de
prompts y superar al aprendizaje por refuerzo en varias tareas de agentes de lenguaje [13].
**ABSTRAL** y **EvoTest** extienden esta idea desde prompts individuales hacia documentos de diseño
multi-agente y evolución de sistemas agénticos en tiempo de prueba, sin gradientes ni fine-tuning
[15, 16].

Al tratar los artefactos de lenguaje como objetos optimizables, estos métodos pueden aprovechar
directamente la retroalimentación de ejecución, pero se enfocan principalmente en prompts, diseños
de sistemas o configuraciones completas, en lugar de en adaptación de dominio reutilizable.

**SkillOpt**, en cambio, optimiza un documento de habilidad persistente que puede ser entrenado,
validado, exportado y reutilizado con el modelo adaptado, aplicando controlabilidad a nivel de
lenguaje sobre un estado de habilidad procedural estable.

---

### Construcción y evolución de habilidades

**SkillsBench** y el **SoK sobre habilidades agénticas** enmarcan las habilidades como conocimiento
procedural reutilizable, cubriendo políticas de herramientas, condiciones de aplicabilidad, rutinas
de ejecución y recursos de soporte [7, 8].

Sistemas previos construyen tales habilidades a partir de experiencia de larga duración, lecciones
de trayectorias, bases de conocimiento de habilidades o recursos de dominio heterogéneos [9, 12,
17–19], y las refinan además mediante análisis de fallos, bucles de creación-evaluación-revisión,
generadores y verificadores co-evolutivos, actualizaciones colectivas o aprendizaje por refuerzo
[10, 11, 20–26].

Mientras estos trabajos enfatizan el descubrimiento de habilidades, el crecimiento de repositorios,
el intercambio, la búsqueda evolutiva o la optimización de políticas, **SkillOpt estudia un problema
más acotado**: cómo entrenar una habilidad de dominio compacta con controles al estilo del
aprendizaje profundo, tales como lotes de trayectorias, minilotes de reflexión, tasas de aprendizaje
textuales, compuertas de validación, buffers de ediciones rechazadas y actualizaciones lentas/meta.

Esto produce un procedimiento controlado y auditable para generar un `best_skill.md` portable
**sin cambiar los pesos del modelo**.

---


### Tabla comparativa de métodos relacionados

| Método | Objeto que optimiza | Usa validation gate | Ediciones acotadas | Reutilizable sin re-entrenar |
|---|---|---|---|---|
| TextGrad | Prompt individual | No | No | No |
| GEPA | Prompt / configuración | Parcial | No | No |
| Trace2Skill | Artefacto de texto | No | No | Sí |
| EvoSkill | Carpeta de habilidades | No | No | Parcial |
| **SkillOpt** | **Documento de habilidad** | **Sí (estricta)** | **Sí (budget L)** | **Sí** |

---

> **En una frase:** SkillOpt no descubre ni hace crecer una biblioteca de habilidades — entrena
> *una sola habilidad compacta* con la misma disciplina que hace reproducible la optimización de pesos,
> pero operando enteramente en el espacio de texto y sin modificar el modelo objetivo.

## 3. Método

### 3.1 Definición del Problema

Una habilidad `s` es una política en lenguaje natural insertada en el contexto del agente antes de
la ejecución, consistente con trabajos recientes que tratan las habilidades como conocimiento
procedural reutilizable para agentes [7, 8]. En benchmarks de chat directo, se antepone a la
instrucción de sistema o desarrollador; en entornos de uso de herramientas, se convierte en
memoria procedural persistente.

Usamos `M` para denotar el modelo objetivo congelado cuyo comportamiento se adapta mediante
optimización de habilidades. Para un entorno `h`, tarea `x` y habilidad `s`, la ejecución produce
una trayectoria `τ` y una puntuación escalar `r`:

```
(τ(s), r(s)) = h(M, x, s),     r(s) ∈ [0, 1]          ... (1)
```

Dadas las particiones de entrenamiento, selección y prueba `Dtr`, `Dsel`, `Dtest`, SkillOpt usa
`Dtr` para generar un conjunto de habilidades candidatas `C(Dtr)`, selecciona la mejor habilidad
en `Dsel`, y reporta el rendimiento final en `Dtest`:

```
s*_sel = argmax_{s ∈ C(Dtr)}  (1/|Dsel|) Σ_{x ∈ Dsel} r(s)          ... (2)

Test(s*_sel) = (1/|Dtest|) Σ_{x ∈ Dtest} r(s*_sel)                   ... (3)
```

La partición de entrenamiento suministra experiencia, la partición de selección controla las
actualizaciones, y la partición de prueba se usa únicamente para el reporte final. El estado del
optimizador contiene la habilidad actual, la mejor habilidad validada por la compuerta, hashes
de habilidades en caché, un buffer de pasos rechazados local a la época, y el estado opcional de
actualización lenta/meta. Solo la mejor habilidad aceptada se exporta como `best_skill.md`.

---

### 3.2 Paso Directo: Evidencia de Rollout

En cada paso de optimización, el modelo objetivo ejecuta un lote de rollout desde `Dtr` con la
habilidad actual. El entorno registra metadatos de la tarea, mensajes, llamadas a herramientas,
observaciones, salidas de comandos, respuestas finales, retroalimentación del verificador y
contexto específico del benchmark — como vistas previas de hojas de cálculo, referencias a
documentos, o trazas de ejecución compactas.

Este lote es la **unidad de evidencia**: lotes pequeños actualizan rápido pero con ruido, mientras
que lotes más grandes exponen patrones recurrentes más completos antes de que la habilidad cambie.
La implementación también soporta acumulación, donde varios lotes de rollout se reflejan por
separado y se fusionan en una sola actualización, desacoplando el throughput de ejecución de la
frecuencia de actualización.

---

### 3.3 Paso Inverso: Reflexión por Minilote

El modelo optimizador convierte las trayectorias en ediciones de habilidad, siguiendo la línea
más amplia de reflexión impulsada por trayectorias y evolución de prompts [13, 27, 28]. Primero
separa los fallos de los éxitos y divide cada grupo en minilotes de reflexión.

Esto importa porque las trayectorias individuales suelen producir correcciones anecdóticas,
mientras que los minilotes exponen errores procedurales reutilizables: el agente busca
consistentemente en la fuente incorrecta, escribe una respuesta en el formato equivocado, o falla
en verificar el resultado de una herramienta.

- Los **minilotes de fallos** proponen reglas faltantes o correctivas
- Los **minilotes de éxitos** preservan comportamientos que ya funcionan

Cada reflexión devuelve ediciones estructuradas de tipo añadir/eliminar/reemplazar, o en modo
reescritura un pequeño conjunto de sugerencias de reescritura.

Las propuestas locales se fusionan jerárquicamente: primero consolidando por separado las
ediciones impulsadas por fallos y por éxitos, luego combinándolas con prioridad en las
correcciones de fallos. Este paso filtra sugerencias duplicadas, contradictorias y específicas a
ejemplos antes de que el optimizador seleccione la actualización final acotada.

---

### 3.4 Actualizaciones de Texto Acotadas

El análogo de la tasa de aprendizaje en SkillOpt es el **presupuesto de ediciones** `Lt`: el número
máximo de ediciones de habilidad aplicadas en el paso `t`. Tras la agregación, el modelo
optimizador clasifica el pool de ediciones fusionadas por utilidad esperada y lo recorta a las
`Lt` ediciones superiores.

Esta es la **diferencia clave** frente a la reescritura ad hoc de prompts. Las reescrituras sin
límite pueden borrar reglas útiles, introducir instrucciones incompatibles, o sobreajustarse a un
fallo local; las actualizaciones acotadas preservan la continuidad mientras permiten que la
habilidad adquiera nuevos procedimientos.

SkillOpt soporta schedulers constante, lineal, coseno y autónomo. El scheduler coseno por
defecto comienza con ediciones más grandes y decae hacia pasos de consolidación más pequeños.

Las ediciones seleccionadas producen una habilidad candidata:
- En **modo parche**: las ediciones son operaciones localizadas (añadir al final, insertar después,
  reemplazar, eliminar)
- En **modo reescritura**: las sugerencias seleccionadas condicionan una reescritura completa de
  la habilidad

Las ediciones a nivel de paso no pueden sobreescribir el campo protegido de actualización lenta,
por lo que los cambios locales rápidos y la consolidación más lenta por época permanecen
separados.

---

### 3.5 Compuerta de Validación y Buffer de Ediciones Rechazadas

Cada habilidad candidata se evalúa en `Dsel` con el mismo modelo objetivo congelado y el mismo
entorno. Si mejora sobre la puntuación de selección actual, se convierte en la nueva habilidad
actual; si también supera la mejor puntuación hasta el momento, se convierte en `best_skill.md`.
De lo contrario, es rechazada.

Esta compuerta convierte la reflexión en **optimización de proponer-y-probar** en lugar de
auto-edición incondicional — lo cual es crucial porque diagnósticos textuales plausibles aún
pueden perjudicar al modelo objetivo real.

Las actualizaciones rechazadas siguen siendo útiles. El optimizador registra un buffer local a la
época que contiene los patrones de fallo observados y, para los pasos rechazados, las ediciones
que se intentaron y la caída de puntuación que causaron. Las llamadas de reflexión posteriores
en la misma época reciben este buffer, para que el modelo optimizador pueda evitar repetir
ediciones fallidas y enfocarse en los fallos no resueltos. Esto le da al bucle **retroalimentación
negativa durante el entrenamiento sin añadir costo en tiempo de inferencia**.

---

### 3.6 Actualización Lenta/Meta por Época

Las actualizaciones rápidas aprenden del lote actual; la **actualización lenta/meta por época**
aprende de épocas adyacentes. Al final de una época, SkillOpt muestrea los mismos ítems de
entrenamiento bajo la habilidad de la época anterior y la habilidad actual, luego los agrupa en:

- **Mejoras**
- **Regresiones**
- **Fallos persistentes**
- **Éxitos estables**

El modelo optimizador escribe un bloque de guía longitudinal conciso en un campo protegido de
actualización lenta, y este candidato aún pasa por la compuerta de validación. Así, la
actualización lenta captura **lecciones duraderas del dominio** preservando la misma verificación
de seguridad que las ediciones a nivel de paso.

La **meta-habilidad** es solo del lado del optimizador. Resume qué patrones de edición ayudaron,
cuáles fueron rechazados, y qué fallos persistieron a través de épocas. Esta guía meta se
antepone a los futuros prompts del optimizador para reflexión, fusión y clasificación, pero
**no se envía con el modelo objetivo**. La ventaja es la separación de responsabilidades: la
habilidad desplegada permanece compacta y portable, mientras que el entrenamiento se beneficia
de un registro más rico del proceso de edición.

---

### 3.7 Despliegue Agnóstico al Entorno

SkillOpt es agnóstico al entorno mediante una interfaz de adaptador ligera, siguiendo la tendencia
más amplia hacia agentes integrados en entornos de uso de herramientas y ejecución de software
[1, 2, 4]. Un adaptador construye lotes de entrenamiento/evaluación, inyecta la habilidad actual
en el contexto del agente, ejecuta el entorno nativo, y devuelve trayectorias con puntuación.

El mismo optimizador funciona por tanto para:
- QA directo
- Ejecución de hojas de cálculo
- Razonamiento sobre documentos
- QA multimodal
- Entornos incorporados
- Bucles de ejecución estilo Codex o Claude Code

Esta es la **principal ventaja práctica** de tratar las habilidades como la capa de adaptación:
un modelo optimizador más potente puede entrenar un artefacto de habilidad reutilizable sin
conexión, y el `best_skill.md` resultante puede desplegarse o probarse en modelos objetivo,
entornos y benchmarks cercanos **sin cambiar los pesos del modelo**.

---

> **En una frase:** SkillOpt optimiza un documento de habilidad mediante un ciclo de
> rollout→reflexión por minilote→ediciones acotadas→compuerta de validación→buffer de rechazados→
> actualización lenta/meta, donde cada componente tiene un análogo directo en el entrenamiento de
> redes neuronales y el resultado final es un `best_skill.md` compacto, portable y auditable.

## 4. Experimentos

Evaluamos **SkillOpt** como un optimizador en el espacio de texto para agentes congelados: el modelo objetivo ejecuta cada tarea con la habilidad actual, mientras que un modelo optimizador fuera de línea edita esa habilidad a partir de la evidencia de las ejecuciones (*rollout evidence*). Los experimentos responden a cuatro preguntas:
* (i) ¿Mejoran las habilidades optimizadas en comparación con las líneas base sin habilidad, habilidad humana, habilidad de LLM de un solo disparo (*one-shot*), optimización de instrucciones (*TextGrad*, *GEPA*) y evolución de habilidades (*Trace2Skill*, *EvoSkill*)?
* (ii) ¿Funciona el mismo bucle a través de los entornos (*harnesses*) de chat directo, *Codex* y *Claude Code*, y a través de siete modelos objetivo que van desde la escala frontera de *GPT* hasta el pequeño *Qwen*?
* (iii) ¿Qué controles del optimizador son importantes?
* (iv) ¿Cómo se ven las habilidades aprendidas y a qué costo?

**Configuración.** Reportamos la puntuación estricta nativa (*hard score*) de cada punto de referencia (*benchmark*) o la precisión de coincidencia exacta (*exact-match accuracy*) en divisiones de prueba reservadas (*held-out test splits*) a través de *SearchQA*, *SpreadsheetBench*, *OfficeQA*, *DocVQA*, *LiveMathematicianBench* (abreviado como *LiveMath* en las tablas) y *ALFWorld*, utilizando dos familias de modelos: *GPT* y *Qwen*. El conjunto de puntos de referencia es intencionalmente diverso: abarca desde preguntas y respuestas (*QA*) de una sola ronda (*SearchQA*, *DocVQA*, *LiveMathematicianBench MCQ*), bucles de uso de herramientas de múltiples turnos con hasta 24 llamadas a herramientas (*OfficeQA*), generación de código de múltiples rondas con hasta 30 turnos y un entorno de ejecución real de *openpyxl/pandas* (*SpreadsheetBench*, por defecto `mode=multi`), hasta interacción incorporada (*embodied*) de múltiples rondas con hasta 50 pasos por episodio (*ALFWorld*). Las ejecuciones respaldadas por conjuntos de datos utilizan divisiones deterministas de entrenamiento/selección/prueba derivadas de la misma semilla del conjunto de datos (`split_seed = 42`); la división de selección se utiliza únicamente para aceptar o rechazar ediciones candidatas de la habilidad, y todas las puntuaciones reportadas se computan en la división de prueba discontinua y reservada. Por lo tanto, las cifras reportadas miden la generalización, no el ajuste al conjunto de validación.

**Hiperparámetros predeterminados del optimizador.** A menos que se indique lo contrario, *SkillOpt* utiliza cuatro épocas, un tamaño de lote de ejecución (*rollout batch size*) de 40 por paso, un tamaño de minilote de reflexión de 8 (con 16 trabajadores analistas ejecutando reflexiones en paralelo y un tamaño de lote de fusión de 8), una tasa de aprendizaje textual $L_t = 4$ con decaimiento de coseno (piso $L_t = 2$, configuraciones programadas accesibles: constante, lineal, coseno, autónoma), compuerta de validación reservada (estrictamente mayor que la puntuación de selección actual; los empates se rechazan), actualización lenta con 20 tareas muestreadas por época comparando la habilidad del final de la época anterior y la de la época actual, una meta-habilidad del lado del optimizador que resume los patrones aceptados/rechazados en una guía exclusiva para el maestro, el modo de edición por parches (*patch edit mode*; la alternativa es `rewrite_from_suggestions`) y un búfer opcional de ediciones rechazadas de propuestas fallidas recientes. La reflexión del maestro se permite hasta un máximo de tres rondas de refinamiento por minilote. Tanto las llamadas del maestro como las del estudiante se configuran por defecto con un esfuerzo de razonamiento medio. Para los puntos de referencia con grupos de entrenamiento estrechamente acotados (*LiveMathematicianBench*: 35 elementos de entrenamiento por época con lote de ejecución de 200; *ALFWorld*: 39 tareas de entrenamiento con 140 entornos de selección y 134 de prueba), las configuraciones por punto de referencia escalan los tamaños de lote en consecuencia mientras mantienen la misma compuerta, programador y maquinaria de actualización lenta/meta. Los detalles adicionales de los puntos de referencia, las líneas base y el protocolo del optimizador se encuentran en el Apéndice C.

**Entornos (Harnesses).** El chat directo invoca al modelo objetivo a través de una única llamada de finalización de chat con la habilidad antepuesta a la instrucción del sistema. El entorno *Codex* conduce al objetivo a través de la CLI de *codex* en un entorno seguro (*sandbox*) de escritura en el espacio de trabajo; *SkillOpt* renderiza la habilidad actual en un archivo `SKILL.md` por tarea junto con los archivos de la tarea y lee de vuelta un resumen compacto de la traza de ejecución (`codex_trace_summary.txt`) que se incluye en el contexto de reflexión del maestro, de modo que el optimizador aprende de lo que el agente realmente hizo, no solo de su respuesta final. El entorno *Claude Code* refleja el mismo contrato de espacio de trabajo a través de la CLI de *claude*. Los tres modos consumen el mismo formato de archivo `best_skill.md`, que es lo que permite los experimentos de transferencia entre entornos de la Sección 4.3.

**Líneas base.** Nos comparamos contra siete líneas base que abarcan las familias de sin adaptación, escritas a mano, de un solo disparo y de aprendizaje:
* **Sin habilidad (No skill):** el modelo estudiante congelado se ejecuta con la instrucción del sistema predeterminada del punto de referencia.
* **Habilidad humana (Human skill):** un documento de habilidad escrito por expertos y curado por punto de referencia.
* **Habilidad de LLM de un disparo (LLM skill):** una única habilidad generada a partir de una descripción de tarea de alto nivel por *GPT-5.5* y nunca actualizada.
* **Trace2Skill:** destilación de habilidades a nivel de trayectoria.
* **TextGrad:** optimización automática de instrucciones en lenguaje natural al estilo de gradientes.
* **GEPA:** evolución de instrucciones reflexiva de Pareto.
* **EvoSkill:** se incluye al competidor del lado del entorno para la comparación respaldada por el entorno donde se dispone de una ejecución completada coincidente.

Todas las líneas base utilizan el mismo modelo objetivo, la misma división de prueba reservada y el mismo evaluador para cada punto de referencia, por lo que la comparación aísla la elección del procedimiento de adaptación en lugar de factores secundarios como la plantilla de la instrucción o el pipeline de evaluación.

### 4.1 Resultados Principales

La Tabla 1 es la matriz de resultados principales. Contando cada celda de (modelo objetivo, punto de referencia, entorno) como una comparison y al más fuerte de las líneas base (*no-skill*, *human-skill*, *LLM-skill*, *Trace2Skill*, *TextGrad*, *GEPA* y *EvoSkill*) como la competencia por celda, *SkillOpt* gana o empata el mejor resultado medido en 52 de las 52 celdas evaluadas. Esta dominancia es uniforme a través de las escalas de los modelos: *SkillOpt* es el mejor en cada punto de referencia para *GPT-5.5*, *GPT-5.4*, *GPT-5.4-mini*, *GPT-5.4-nano*, *GPT-5.2*, *Qwen3.5-4B* y *Qwen3.6-35B-A3B* en chat directo, y para *GPT-5.5* bajo los entornos tanto de *Codex* como de *Claude Code*.

La magnitud de las ganancias también es inusualmente grande para un método sin actualización de pesos. En el chat directo con *GPT-5.5*, el promedio de los seis puntos de referencia aumenta de 58.8 (sin habilidad) a 82.3 (*SkillOpt*), una mejora absoluta de +23.5 puntos, mientras que la mejor línea base por celda promedia solo 76.9, dejando a *SkillOpt* +5.4 puntos por encima de una línea base oráculo que selecciona el mejor de los seis métodos de la competencia por celda. Los deltas por punto de referencia sobre la ausencia de habilidad varían desde +9.6 en *SearchQA*, donde el modelo sin habilidad ya está cerca del techo, hasta +38.9 en *SpreadsheetBench* y +39.0 en *OfficeQA*, donde los estrictos requisitos de formato de respuesta y procedimentales exponen los límites de los modelos frontera zero-shot. Los puntos de referencia procedimentales muestran las mayores mejoras: *SpreadsheetBench* 41.8 $\rightarrow$ 80.7, *OfficeQA* 33.1 $\rightarrow$ 72.1, y *LiveMathematicianBench* 37.6 $\rightarrow$ 66.9 en *GPT-5.5*; *SpreadsheetBench* 9.3 $\rightarrow$ 23.9 ($\times$2.6) en *Qwen3.5-4B*; y *ALFWorld* 34.3 $\rightarrow$ 69.4 ($\times$2.0) en *GPT-5.4-nano*.

La mejora no es específica de los objetivos a escala frontera. Promediado sobre los seis puntos de referencia, *SkillOpt* eleva a *GPT-5.4* en +12.7 puntos, a *GPT-5.4-mini* en +15.4, a *GPT-5.4-nano* en +26.7, a *GPT-5.2* en +16.6, a *Qwen3.5-4B* en +19.2, y a *Qwen3.6-35B-A3B* en +9.1, lo que representa una mejora promedio de aproximadamente +17.6 puntos por modelo. Los modelos objetivo pequeños y débiles se benefician al máximo en términos relativos (por ejemplo, *GPT-5.4-nano* casi duplica su puntuación en *DocVQA* y la triplica en *ALFWorld*), lo cual es consistente con la visión de que un artefacto de habilidad compacto puede suministrar conocimiento procedimental que los modelos pequeños aún no poseen en sus pesos.

El mismo formato de optimización también es efectivo bajo la ejecución respaldada por herramientas. En el entorno de *Codex*, *SkillOpt* es el mejor en los cinco puntos de referencia evaluados para *GPT-5.5*, con una ganancia promedio de +24.8 puntos sobre la ausencia de habilidad y +14.0 sobre la siguiente mejor línea base (*EvoSkill*). En el entorno de *Claude Code*, es el mejor en los cinco puntos de referencia para *GPT-5.5*, con una ganancia promedio de +19.1 sobre la ausencia de habilidad y +3.2 sobre *EvoSkill*, mientras que *EvoSkill* por sí mismo ya eleva el promedio de los cinco puntos de referencia de 57.8 a 73.7. Las dos celdas de *ALFWorld* bajo las filas de los entornos se dejan en blanco porque *ALFWorld* requiere una interacción persistente con un entorno incorporado que no está representada en los adaptadores estándar de *Codex* / *Claude Code*; por lo tanto, reportamos los resultados de los entornos en búsqueda, hojas de cálculo, QA de documentos, QA multimodal y matemáticas.

En conjunto, la tabla respalda una sólida afirmación empírica: a través del chat directo y dos entornos de ejecución de herramientas, a través de siete modelos objetivo, y tanto en puntos de referencia procedimentales como fácticos, la optimización de un único artefacto de habilidad compacto bajo un entrenamiento acotado en el espacio de texto es la estrategia de adaptación sin actualización de pesos más fuerte entre las líneas base que consideramos. Las ganancias principales provienen de la edición de habilidades impulsada por la retroalimentación en lugar de una mejor instrucción de un solo disparo: las habilidades humanas y de LLM pueden ayudar cuando las instrucciones previas coinciden casualmente con el punto de referencia, pero no pueden corregir fallas después de observar las ejecuciones; *Trace2Skill* extrae lecciones de las trayectorias sin una compuerta de validación reservada; *TextGrad* y *GEPA* optimizan las instrucciones pero no un artefacto de habilidad persistente; y *EvoSkill*, el competidor más fuerte del lado del entorno, carece tanto de tasas de aprendizaje textual acotadas como de memoria de ediciones rechazadas. Estas comparaciones respaldan la elección de diseño central: mantener fijos el modelo objetivo, el entorno y el evaluador, y optimizar únicamente el artefacto de habilidad reutilizable.

**Explicaciones alternativas.** Las líneas base por celda aclaran qué impulsa las ganancias. El efecto no es simplemente la longitud de la instrucción: las habilidades humanas ya tienen entre 145 y 516 tokens de longitud y a menudo superan a la habilidad del LLM de un disparo, pero aun así son superadas en cada fila de modelos de chat directo mientras que los artefactos aprendidos se mantienen compactos (Tabla 6). Tampoco se debe únicamente a la capacidad del optimizador: *SkillOpt* lidera cada línea base incluso para *GPT-5.4-nano*, y el análisis de la fuerza del optimizador en la Tabla 5 muestra que un optimizador emparejado con el objetivo recupera gran parte de la ganancia. Finalmente, los resultados de los entornos muestran que el método no está simplemente explotando un formato de habilidad: *EvoSkill* ya mejora la celda de *SpreadsheetBench* en *Codex* de 27.5 a 67.5, pero *SkillOpt* añade otros +17.5 puntos (67.5 $\rightarrow$ 85.0). Las ganancias son mayores en los puntos de referencia procedimentales, donde las reglas reutilizables sobre el uso de herramientas y el formato de salida son más importantes, pero también aparecen en puntos de referencia fácticos y multimodales.

**Cifras destacadas en un solo lugar.** Para mayor comodidad, los agregados principales de la Tabla 1 son:
* (i) 52/52 celdas como el mejor o empatado con el mejor resultado medido;
* (ii) mejora promedio por modelo $\approx$ +17.6 puntos a través de los siete modelos objetivo de chat directo;
* (iii) mejora promedio de *GPT-5.5* de +23.5 (chat directo), +24.8 (*Codex*), +19.1 (*Claude Code*) sobre la ausencia de habilidad;
* (iv) una brecha con la línea base oráculo de *GPT-5.5* de +5.4 puntos (chat directo) computada como la diferencia entre el promedio de los seis puntos de referencia de *SkillOpt* (82.3) y un oráculo que selecciona el mejor de los seis métodos de la competencia por celda (76.9).

El resto de esta sección desglosa por qué aparecen estas ganancias (Sección 4.2), qué tan estables y transferibles son (Sección 4.3), y cómo se ve el artefacto aprendido (Sección 4.4).

> **Síntesis de Resultados Principales (4.1):** SkillOpt demuestra dominancia absoluta al ganar o empatar en las 52 celdas experimentales evaluadas a través de múltiples escalas de modelos (de GPT fronterizos a Qwen pequeños), entornos de ejecución (Codex, Claude Code) y tipologías de benchmarks. Supera sistemáticamente a todas las líneas base de optimización de prompts y destilación procedural (con un margen promedio de +5.4 frente a un oráculo combinado), mostrando impactos masivos de hasta +39 puntos en entornos procedimentales complejos y beneficiando sustancialmente a los modelos más pequeños al dotarlos de capacidades estructuradas externas.

### 4.2 Ablaciones

La Tabla 2, la Figura 3 y la Tabla 3 evalúan las elecciones de diseño en el optimizador utilizando *GPT-5.5* tanto como el objetivo como el optimizador. El mensaje general es que *SkillOpt* se beneficia de evidencia suficiente, una tasa de aprendizaje textual acotada, retroalimentación de ediciones rechazadas y una actualización lenta/meta por épocas. *SearchQA* tiene un margen de mejora limitado y, por lo tanto, es estable a través de muchas configuraciones (la mayoría de las celdas fluctúan dentro de una banda de $\pm$1.5 puntos), mientras que *SpreadsheetBench* y *LiveMathematicianBench* exponen el compromiso entre aprender procedimientos útiles y sobre-editar la habilidad.

**Evidencia y tamaños de lote (paneles a, b, c).** El panel (a) muestra que los puntos de referencia procedimentales recompensan una mayor evidencia de entrenamiento: *SpreadsheetBench* sube de 47.5 $\rightarrow$ 78.0 y *LiveMathematicianBench* sube de 59.1 $\rightarrow$ 70.5 a medida que el optimizador ve del 1 $\rightarrow$ 100% de la partición de entrenamiento, mientras que *SearchQA* se satura en aproximadamente 84-86 ya a partir del 20%. El panel (b) muestra la misma robustez en la otra dirección: variar el tamaño del minilote de reflexión de 1 a 32 mantiene a *SearchQA* dentro de 85.9-87.1 y a *SpreadsheetBench* dentro de 75.4-77.9, con el valor predeterminado $B_m=8$ en la cima o cerca de ella en los tres puntos de referencia. El panel (c) es igualmente plano en la dimensión del tamaño del lote de ejecución: moverse desde $B=8$ hasta una época completa mantiene a *SearchQA* dentro de 85.1-87.2 y a *SpreadsheetBench* dentro de 75.0-77.5. En conjunto, esto significa que las ganancias principales no son producto de un tamaño de lote de búsqueda de instrucciones frágil, sino un efecto genuino de contar con suficiente evidencia puntuada por actualización.

**Tasa de aprendizaje textual y programador (paneles d, e).** Los paneles (d) y (e) Hasan una comparación directa entre el aprendizaje textual acotado y configuraciones más libres. El barrido de $L_t \in \{1, 2, 4, 8, 16\}$ muestra que los presupuestos de edición pequeños o moderados son competitivos en todo momento: $L_t=4$ logra 86.5/78.2/56.5, la puntuación más alta de *LiveMath* pertenece a $L_t=8$ con 66.9, y la puntuación más baja a lo largo de las cinco configuraciones sigue siendo de 85.5 en *SearchQA*. El panel (e) confirma esto en el eje del programador: el decaimiento constante registra 87.3/80.7/62.1, el de coseno 87.1/77.5/61.3 y el lineal 87.2/72.9/62.9, por lo que la historia de la actualización acotada no depende de un único programador específico. Lo que importa es la afirmación cualitativa: cualquier presupuesto de edición moderado y acotado ya supera a las líneas base que reescriben la habilidad sin un presupuesto (Tabla 3, fila "without lr", 84.6/75.7/57.3).

**Actualización lenta/meta por épocas (panel f, Tabla 3, Figura 3).** La actualización lenta/meta proporciona una guía de horizonte más largo más allá del lote de ejecución actual. El muestreo de la actualización lenta (panel f) coloca el valor predeterminado en 20 ejemplos por época (87.1, 77.5 y 61.3), con 5, 10 y 40 cada uno dentro de un rango de $\pm$2.7 puntos. En la fila de componentes predeterminados emparejados, eliminar el búfer de ediciones rechazadas reduce las puntuaciones en 1.6, 4.6 y 2.4 puntos en *SearchQA*, *SpreadsheetBench* y *LiveMath*, respectivamente, lo que respalda su función como estabilizador para el bucle predeterminado en lugar de como un mecanismo adicional en el momento del despliegue. Las filas de ablación lenta/meta son más marcadas: eliminar tanto la meta-habilidad como la actualización lenta hace caer a *SpreadsheetBench* de 77.5 a 55.0 (−22.5 puntos), la mayor degradación en el conjunto de ablaciones. La Figura 3 complementa estas ablaciones numéricas: los puntos de control de validación siguen el rendimiento de la prueba reservada a lo largo de las épocas, confirmando que la compuerta tiende a seleccionar habilidades que generalizan en lugar de habilidades que solo se ajustan a la división de selección.

**Estrictez de la compuerta y observabilidad de las ediciones.** La compuerta de validación es intencionalmente estricta: una habilidad candidata se acepta solo cuando su puntuación en la división de selección es estrictamente mayor que la puntuación de selección actual, de modo que los empates se rechazan y la habilidad desplegada nunca se desvía silenciosamente. Esta condición conservadora convierte a las ediciones rechazadas en retroalimentación negativa informativa en lugar de en un estado oculto. Operacionalmente, cada paso también registra un archivo `edit_apply_report.json` que contiene el estado de aceptación/omisión por edición, de modo que el origen de cada cambio en `best_skill.md` es recuperable a posteriori. La actualización lenta/meta por épocas escribe en una región protegida delimitada por marcado del documento de habilidad que las ediciones a nivel de paso no pueden sobrescribir, separando la actualización rápida dentro de la época de la consolidación más lenta entre épocas; la meta-habilidad del lado del optimizador reside únicamente en el contexto de reflexión del maestro y nunca se envía con el artefacto desplegado. Estas elecciones de implementación explican por qué eliminar tanto la meta-habilidad como la actualización lenta es especialmente perjudicial en *SpreadsheetBench*: elimina el flujo de evidencia de horizonte largo y el contrato de región protegida que evita que las ediciones locales sobrescriban lecciones procedimentales duraderas.

En general, las ablaciones muestran que las ganancias son relativamente insensibles al lote de ejecución exacto, al minilote de reflexión o al programador de la tasa de aprendizaje, pero mucho más sensibles a la presencia del aprendizaje en el espacio de texto acotado, la compuerta de validación, la retroalimentación de ediciones rechazadas y la actualización lenta/meta por épocas—las elecciones de diseño que hacen que la edición de habilidades se comporte como un bucle de entrenamiento controlado.

> **Síntesis de Ablaciones (4.2):** Los experimentos de control demuestran que la robustez de SkillOpt reside en sus restricciones estructurales más que en el ajuste hiperparamétrico fino. El rendimiento es altamente inmune a fluctuaciones en el tamaño de los minilotes o los schedulers de tasa de aprendizaje; sin embargo, eliminar el presupuesto acotado ($L_t$) provoca inestabilidad por sobreescritura, y la ablación conjunta de la meta-habilidad y la actualización lenta degrada críticamente el desempeño procedural (caídas de hasta -22.5 puntos), confirmando la necesidad del aislamiento regional y la memoria de errores históricos.

### 4.3 Análisis y Transferencia

Las Tablas 4-4 plantean si una habilidad optimizada se comporta como un artefacto reutilizable en lugar de una instrucción específica de la tarea. Probamos tres cambios: desplegar una habilidad a través de escalas de modelos (Tabla 4), moverla a través de entornos de ejecución (Tabla 4) y aplicarla a puntos de referencia matemáticos cercanos, incluidos *OlympiadBench* y *Omni-MATH* (Tabla 4). La Tabla 5 luego plantea qué parte de la ganancia depende de la capacidad del optimizador al reemplazar el optimizador frontera con uno emparejado con el objetivo de la misma escala que el modelo desplegado.

**Transferencia entre modelos.** La Tabla 4(a) reporta cuatro transferencias genuinas entre modelos (las entradas de *GPT-5.4* $\rightarrow$ *GPT-5.4* se mantienen solo como referencias internas y se marcan con – en la columna de transferidos, dado que el origen y el objetivo coinciden): las habilidades de *SpreadsheetBench* entrenadas en *GPT-5.4* se transfieren a *GPT-5.4-mini* (+9.4) y a *GPT-5.4-nano* (+3.0), y las habilidades de *LiveMath* se transfieren a *GPT-5.4-mini* (+4.5) y a *GPT-5.4-nano* (+5.6). Las cuatro filas de transferencia entre modelos son positivas, y en una de ellas la habilidad transferida supera a la referencia interna de *SkillOpt* (*LiveMath GPT-5.4-nano*: 28.8 transferido frente a 27.2 interno), lo que sugiere que algunos procedimientos aprendidos son agnósticos al modelo objetivo. Las filas de transferencia restantes aún recuperan una fracción útil de la ganancia interna—por ejemplo, *SpreadsheetBench GPT-5.4-mini* retiene el 82% de la ganancia interna (+9.4 de +11.4)—y ninguna fila cae por debajo de la línea base sin habilidad del objetivo.

**Transferencia entre entornos.** Las filas de cambio de entorno en la Tabla 4(b) constituyen la señal de despliegue más clara. Una habilidad de *SpreadsheetBench* entrenada dentro del bucle de *Codex* se transfiere a *Claude Code* con una ganancia absoluta de +59.7 sobre la línea base sin habilidad de *Claude Code* (22.1 $\rightarrow$ 81.8, superando ligeramente a la referencia interna de *SkillOpt* en *Claude Code* de 80.4), y la transferencia simétrica de *Claude Code* $\rightarrow$ *Codex* añade +43.6 sobre la línea base de *Codex* (27.5 $\rightarrow$ 71.1). En *LiveMath*, la transferencia de *Codex* $\rightarrow$ *Claude Code* es menor (+1.6 sobre una línea base de 40.8) pero sigue siendo positiva, mientras que la transferencia de *Claude Code* $\rightarrow$ *Codex* añade +12.8 (35.2 $\rightarrow$ 48.0). Debido a que los dos entornos exponen diferentes APIs de herramientas/archivos y superficies de comandos, estas transferencias positivas sugieren que las reglas aprendidas no son solo recetas de comandos específicas del entorno. Especialmente en *SpreadsheetBench*, la habilidad transferida parece codificar procedimientos a nivel de libro de trabajo, tales como la inspección prioritaria de la estructura, la verificación consciente de las fórmulas y la materialización de valores estáticos, por lo que el costo de optimizar una habilidad en un entorno de ejecución puede amortizarse a través de entornos de despliegue relacionados.

**Transferencia entre puntos de referencia.** La transferencia entre puntos de referencia es el más estricto de los tres cambios: el punto de referencia de origen y el de objetivo comparten únicamente la familia de tareas general (matemáticas). En la dirección de *OlympiadBench* $\rightarrow$ *Omni-MATH* reportada en la Tabla 4(c), la habilidad transferida es positiva en las tres escalas de modelos que evaluamos, con ganancias de +3.7 en *GPT-5.4*, +1.8 en *GPT-5.4-mini* y +1.3 en *GPT-5.4-nano*. Estas filas son menores que las transferencias internas y entre entornos—lo cual no es sorprendente, ya que requieren que la habilidad optimizada retenga conocimiento procedimental útil después de que cambien tanto las instancias de prueba como las convenciones de formato de respuesta—pero se mantienen uniformemente positivas, respaldando la interpretación prevista de que la habilidad optimizada codifica un procedimiento matemático reutilizable en lugar de un formato memorizado específico del punto de referencia.

**Efecto de la fuerza del optimizador.** Debido a que el optimizador en *SkillOpt* se ejecuta solo durante el bucle de entrenamiento fuera de línea y nunca se invoca en el despliegue, la elección del optimizador es una palanca en el tiempo de entrenamiento: un optimizador más fuerte puede mejorar la habilidad desplegada sin elevar el costo de inferencia de usar esa habilidad. El artefacto desplegado sigue siendo un archivo estático `best_skill.md` que solo llama al modelo objetivo. La Tabla 5 cuantifica esta palanca al ejecutar el mismo bucle con dos regímenes de optimizador—un optimizador frontera fuerte (*GPT-5.5*) y un optimizador emparejado con el objetivo que comparte el modelo objetivo—mientras se mantienen idénticos los lotes de ejecución, la compuerta de validación, el presupuesto de edición acotado, el búfer de ediciones rechazadas y la actualización lenta/meta.

Se desprenden dos observaciones. Primero, el optimizador más fuerte produce mayores ganancias absolutas en cada celda de (punto de referencia, objetivo) que probamos: *GPT-5.4-nano* se eleva en +19.0 frente a +11.9 en *SpreadsheetBench* y +19.0 frente a +14.1 en *SearchQA*, y *GPT-5.4-mini* sigue el mismo orden (+11.4 frente a +7.1 en *SpreadsheetBench*, +4.3 frente a +2.4 en *SearchQA*). El bucle de edición acotada y validación filtrada es lo que hace que esto sea monótono: sin la compuerta, un optimizador más fuerte podría proponer con la misma facilidad reescrituras más grandes pero perjudiciales. Segundo, el optimizador emparejado con el objetivo está lejos de colapsar—recupera entre el 56 y el 74% de la ganancia del optimizador fuerte a lo largo de las cuatro celdas, confirmando que *SkillOpt* no es un pipeline de destilación de un maestro más fuerte a un estudiante más débil: el bucle de optimización por sí mismo aporta un valor sustancial por encima de lo que el optimizador ya puede hacer. La implicación práctica es que un optimizador frontera de alta capacidad es la opción predeterminada correcta siempre que esté disponible—cuesta solo llamadas a la API en el tiempo de entrenamiento y no añade nada al despliegue—mientras que el mismo bucle sigue siendo efectivo si el presupuesto obliga a usar un optimizador emparejado con el objetivo en su lugar.

> **Síntesis de Análisis y Transferencia (4.3):** Las habilidades de SkillOpt demuestran ser abstracciones de conocimiento reutilizables y portables. Son capaces de generalizar exitosamente en tres dimensiones críticas: entre escalas de modelos (con una retención de ganancia de hasta el 82%), entre infraestructuras agénticas radicalmente distintas (aportando un incremento de +59.7 puntos al transferir de Codex a Claude Code) y hacia subdominios de tareas no vistos (transferencia matemática trans-benchmark). Asimismo, se evidencia que emplear optimizadores frontera fuera de línea maximiza monotónicamente la calidad de la habilidad final sin alterar los costes computacionales en la fase final de despliegue.

### 4.4 Habilidades Aprendidas: Compacidad, Costo y Ejemplos

Una premisa central de *SkillOpt* es que el objeto entrenable debe seguir siendo un documento de texto pequeño e inspeccionable. Las Tablas 1-5 demuestran que el optimizador es efectivo; esta subsección plantea cómo se ve realmente su salida y cuánto cuesta. Caracterizamos el artefacto aprendido en tres ejes—compacidad, economía de edición y costo por punto—y luego mostramos una regla aprendida representativa por punto de referencia para ilustrar qué tipo de conocimiento procedimental sobrevive al bucle de actualización acotada.

**Compacidad.** Las habilidades finales son uniformemente pequeñas. A lo largo de los seis puntos de referencia en la Tabla 6, el archivo `best_skill.md` final varía desde 379 tokens (*LiveMathematicianBench*) hasta 1,995 tokens (*SpreadsheetBench*), con una mediana de aproximadamente 920 tokens. Incluso la habilidad aprendida más larga está muy por debajo del presupuesto típico de instrucción del sistema para los modelos frontera modernos, y la más corta cabe en una sola pantalla. El crecimiento desde la habilidad inicial a la final es moderado ($\times$2.5 a $\times$53 dependiendo de si la habilidad inicial era de una sola línea o un párrafo), pero el tamaño final en tokens absolutos se mantiene lo suficientemente pequeño como para que un profesional del dominio pueda leer, auditar y editar el artefacto desplegado en cuestión de minutos.

**Economía de edición.** Un segundo patrón sorprendente es que las ganancias provienen de muy pocas ediciones aceptadas. A lo largo de los seis puntos de referencia, el número de ediciones realmente aplicadas a `best_skill.md` durante la optimización se sitúa entre 1 y 4 (mediana 2.5). La ganancia de +29.3 puntos de *LiveMathematicianBench* sobre la ausencia de habilidad surge de una única edición aceptada, y la ganancia de +39.0 puntos de *OfficeQA* surge de manera similar de una edición aceptada. Esta es una evidencia directa de que la compuerta de validación realiza un trabajo real: el modelo optimizador propone muchas más ediciones por época, pero solo un puñado supera la verificación reservada y sobrevive en la habilidad desplegada. Por lo tanto, la mayor parte de la búsqueda en el espacio de texto del optimizador es rechazada, capturada por el búfer de ediciones rechazadas (Sección 3.5) para un uso futuro, y nunca llega al modelo objetivo. La habilidad desplegada es correspondentemente compacta en lugar de ser la unión de cada reflexión.

**Costo por punto de ganancia en el conjunto de prueba.** La columna de tokens de entrenamiento cuantifica el costo de operar el bucle. Dos regímenes son visibles. Los puntos de referencia procedimentales donde las ejecuciones son cortas y baratas—*SpreadsheetBench*, *OfficeQA*, *LiveMathematicianBench*—alcanzan entre 0.6M y 3.6M de tokens de entrenamiento por punto absoluto de prueba, a pesar de que las ganancias absolutas en estos puntos de referencia son las mayores (por ejemplo, +39.0 puntos en *OfficeQA* con 1.1M de tokens / punto, total 20.8M de tokens). Los puntos de referencia con trayectorias más largas o un contexto multimodal más rico—*SearchQA* (37.9M / punto) y *DocVQA* (46.4M / punto) — cuestan un orden de magnitud más por punto. La distinción importante para el despliegue es que este costo se paga una sola vez durante el entrenamiento de la habilidad; después de la exportación, el archivo `best_skill.md` optimizado no añade llamadas al optimizador, ni actualizaciones de pesos, y aporta únicamente un artefacto de texto compacto al agente objetivo.

**¿Qué dice realmente una habilidad aprendida?** La Figura 4 reproduce una regla aprendida representativa por punto de referencia, tomada textualmente del archivo `best_skill.md` final de cada caso de estudio de la Tabla 6. Destacan tres observaciones. Primero, las reglas son procedimentales en lugar de específicas de la instancia: ninguna de ellas nombra una pregunta, archivo o entidad en particular. Segundo, codifican consistentemente la disciplina de la que carecen los modelos frontera de forma zero-shot: restricciones de formato de respuesta (*OfficeQA*, *LiveMathematicianBench*), vinculación de evidencia a una región visual específica (*DocVQA*), razonamiento que prioriza la estructura del libro de trabajo (*SpreadsheetBench*), disciplina en la frontera de búsqueda (*ALFWorld*) y elección de entidad canónica (*SearchQA*). Tercero, se leen como reglas que un profesional humano reflexivo escribiría después de pasar un día con el punto de referencia — excepto que son producidas automáticamente por el optimizador y validadas edición por edición en datos reservados.

**Implicaciones.** En conjunto, las cuatro observaciones anteriores respaldan una versión más fuerte de la afirmación central. La compacidad ($<$ 2,000 tokens) y la economía de edición (1-4 ediciones aceptadas) significan que el artefacto desplegado es interpretable. El costo por punto (0.6M–46.4M de tokens / punto) muestra que el costo de entrenamiento es medible y se paga antes del despliegue. La forma de las reglas aprendidas — procedimentales, generalizables y consistentes con lo que escribiría un profesional humano reflexivo — es evidencia de que la optimización en el espacio de texto con actualizaciones acotadas y compuertas de validación descubre conocimiento procedimental transferible en lugar de simplemente sobreajustarse a la división de entrenamiento. Esto complementa la evidencia de transferencia entre modelos, entre entornos y entre puntos de referencia de la Sección 4.3: el artefacto se transfiere porque muchas de las reglas que codifica son intrínsecamente transferibles.

> **Síntesis de Propiedades de las Habilidades (4.4):** Los artefactos finales generados por SkillOpt son extremadamente compactos ($<$2000 tokens, con una mediana de ~920) y exhiben una estricta economía de edición (sólo 1 a 4 modificaciones aprobadas por la compuerta explican los saltos masivos de puntuación). El análisis textual revela que el optimizador evita la memorización de instancias concretas; en su lugar, sintetiza directrices puramente de control procedimental, disciplina de formato y mitigación de bucles heurísticos que emulan las decisiones de supervisores humanos expertos.

### 4.5 Evolución Cualitativa de las Habilidades

Inspeccionamos dos ejecuciones representativas para comprender qué aprende realmente la habilidad optimizada. El caso de *ALFWorld* utiliza *GPT-5.4-nano* como el estudiante y *GPT-5.5* como el maestro, mientras que el caso de *SpreadsheetBench* utiliza *GPT-5.5* tanto como el estudiante congelado como el modelo optimizador. En ambos casos, *SkillOpt* no reemplaza la habilidad inicial con una instrucción no relacionada. En su lugar, las ediciones aceptadas añaden restricciones procedimentales compactas en torno a los modos de falla recurrentes observados en las trayectorias de ejecución.

***ALFWorld*.** La habilidad inicial de *ALFWorld* ofrece un plan doméstico genérico: buscar el objeto objetivo, recogerlo, transformarlo si es necesario y colocarlo en el destino. Las ediciones aceptadas hacen que este plan sea más consciente del estado (*stateful*) y menos propenso a bucles. La habilidad optimizada aprende la coincidencia exacta de nombres de objetos, de modo que objetos relacionados como tazas, vasos, sartenes y ollas no se sustituyen entre sí. Añade memoria de ubicaciones visitadas, por lo que se prefieren los receptáculos y superficies no visitados antes que revisar repetidamente ubicaciones probables pero ya agotadas. También añade memoria de destino, bloqueos de progreso para recoger dos elementos y reglas de finalización directa: una vez que el agente puede limpiar, calentar, enfriar, colocar o completar de otro modo el siguiente subobjetivo, debe tomar esa acción admisible en lugar de examinar, cerrar o verificar de nuevo. Cualitativamente, la habilidad evoluciona desde una estrategia general de buscar-transformar-colocar hacia una política de ejecución de estados finitos con identidad de objetos, memoria de búsqueda, bloqueos de progreso y rompedores de bucles. En esta ejecución representativa, la habilidad seleccionada mejora el rendimiento de la prueba reservada de *ALFWorld* de 49.3 a 74.6.

***SpreadsheetBench*.** La habilidad inicial de *SpreadsheetBench* ya instruye al agente a utilizar librerías de hojas de cálculo de Python y preservar el contenido no relacionado del libro de trabajo. Las ediciones aceptadas convierten este flujo de trabajo de automatización genérico en una política de análisis forense de libros de trabajo. La habilidad optimizada aprende a inspeccionar el libro de trabajo real en lugar de confiar en las vistas previas, localizar encabezados y rangos objetivo a través de múltiples hojas, normalizar claves y tipos de celdas antes de realizar búsquedas o agregaciones, y preservar el formato durante las ediciones estructurales. También añade una regla clave para las instrucciones de tipo fórmula: cuando el calificador lee los valores de las celdas, el agente debe calcular y escribir valores estáticos evaluados, incluso si la instrucción menciona fórmulas como `INDEX/MATCH` o `XLOOKUP`. Ediciones posteriores requieren además rellenar rangos objetivo completos, incluyendo las celdas de resultados actualmente en blanco, mantener los cálculos auxiliares en Python en lugar de añadir artefactos al libro de trabajo, y reabrir el libro de trabajo guardado para comprobar las filas límite y los espacios en blanco restantes. En esta ejecución representativa, la habilidad seleccionada mejora el rendimiento de la prueba reservada de *SpreadsheetBench* de 40.4 a 78.9.

> **Síntesis de Evolución Cualitativa (4.5):** El rastreo cronológico de los artefactos muestra que SkillOpt no opera por reemplazo drástico, sino por acumulación de salvaguardas granulares. En tareas de toma de decisiones (*ALFWorld*), refina directrices difusas transformándolas en políticas estrictas de ejecución de autómatas de estados finitos con memoria de exploración; en tareas de automatización de código (*SpreadsheetBench*), transmuta flujos genéricos en metodologías minuciosas de análisis forense de datos, inyectando verificación de bordes y materialización estática obligatoria para neutralizar los errores zero-shot habituales de los modelos base.    
 
## 5 Conclusión

En este trabajo, presentamos **SkillOpt**, un optimizador en el espacio de texto sistemático y controlable para habilidades de agentes. Inspirándonos en la disciplina que hace reproducible la optimización en el espacio de pesos en el aprendizaje profundo, tratamos la edición de habilidades como un proceso de adaptación de dominio controlable, con el documento de habilidad como el estado externo entrenable y el modelo de lenguaje de frontera subyacente congelado. 

Al estructurar las actualizaciones de texto a través de lotes de ejecución (*rollout*), reflexión por minilotes, un presupuesto de tasa de aprendizaje textual acotado ($L_t$), una compuerta de validación reservada, un búfer de ediciones rechazadas y una actualización lenta/meta por épocas, logramos un entrenamiento de habilidades estable sin añadir ninguna llamada adicional al modelo en tiempo de inferencia durante el despliegue.

Nuestra evaluación empírica en 6 benchmarks, 7 modelos objetivo y 3 entornos de ejecución demuestra de manera contundente que SkillOpt es el mejor o está empatado en las 52 celdas evaluadas, superando a las habilidades humanas, a las habilidades de LLM de un solo paso, a la optimización de prompts y a los métodos de evolución de habilidades previos por un margen significativo. En GPT-5.5, eleva la precisión promedio en +23.5 puntos en chat directo y en +24.8 puntos dentro del bucle agéntico de Codex. 

Además, demostramos que los artefactos de habilidades optimizados retienen su valor y se transfieren con éxito a través de escalas de modelos, entre entornos de ejecución (Codex y Claude Code) y hacia benchmarks del mismo dominio no vistos, demostrando que el framework extrae reglas procedimentales abstractas de alto nivel en lugar de memorizar instancias específicas de las tareas. 

Al demostrar que los procedimientos de los agentes en lenguaje natural pueden ser entrenados de manera reproducible con una disciplina rigurosa al estilo del aprendizaje profundo, SkillOpt proporciona un camino viable y eficiente para la adaptación de dominios de agentes sin la necesidad de costosas actualizaciones de pesos en los modelos.