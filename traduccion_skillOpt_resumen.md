# SkillOpt: Estrategia Ejecutiva para Habilidades de Agente Auto-Evolutivas

## Resumen

La retroalimentación manual no es del todo un optimizador de aprendizaje para editar los skill de los agentes, los skill tienen que ser entrenados, de modo que el llm permanece sin cambios mientras el archivo de skills se prueba, testea y corrige usando datos reales.Asi como se mejoraria un modelo para hacerlo reproducible y que ante cambios responda adecuadamente (el optimizador no destruira el texto con cambios drásticos).

el modelo de optimizador convierte el historial (que ha recibido, que herramienta usó, que error hubo , respuesta final) en una accion (añadir ,eliminar , reemplazar) esta edición será acotada , el optimizador no reescribe todo el manual basándose en un par de últimos fallos. 

- El presupuesto de tasa de aprendizaje Textual(Lt) : numero máximo de modificaciones permitidas.
El algoritmo dice al modelo optimizador "tienes permisos con un presupuesto máximo de Lt = 2 cambios. El optimizador solo puede proponer añadir una regla y reemplazar un frase.Si propone reescribir todo el documento el algoritmo se bloquea.
- El buffer de ediciones rechazadas: si la propuesta del optimizador falla la compuerta de validacion, esta propuesta de edición se rechaza, pero se guarda en  este bufer.De tal manera que el sistema le pasa este bufer al optimizador para que este no cometa el mismo intento.
Es una retroalimentación negativa.

- La actualización lenta/Meta : mecanismo de sincronización a largo plazo,el entrenamiento se divide en épocas,mientras que las ediciones normales modifican según fallos inmediatos,la actulizacion lenta ocurre al final de la época. El optimizador analiza de forma global todo lo aprendido en el ciclo completo y consolida las lecciones mas abstractas y duraderas dentro de la sección <!-- SLOW.. --> Evitando que las ediciones rápidas del dia a dia borren los principios generales descubiertas a largo plazo.

Todo el proceso ocurre durante la fase de entrenamiento,
 al final solo sobrevive skill.md , cuando se implementa no hay ningún modelo optimizador corriendo de fondo.

La tabla 1 muestra el resultado de probar el skill.md que arroja el modelo optimizador(GPT 5-5) en los modelos dentro de 3 entornos de ejecución: sin entorno , codex y Claude. 

Como se observa SkillOpt supera a métodos tradicionales como el prompt engineering o textGrad.

Ademas los artefactos (skill.md) son tan buenos que se puede utilizar para situaciones no entrenadas originalmente.
1.  trasladarse entre escalas de modelo(cross-model) se entreno un modelo como gpt-5.4 quien obtuvo skill.md en un  tarea de hojas de calculo.Luego este archivo es ortorgado a Gpt-5.4-nano y este mejoró su rendimiento.
2. traslado entre Codex y Claude Code (cross-harness)
Se entrena dentro del entorno Codex luego el artefacto cambia a Claude Code, y funciona , demostrando que no se memorizó comandos específicos de codex, sino que aprendió reglas lógicas profundas del problema.
Cabe mencionar que el entrenamiento se ejecuta sobre un dominio especifico (benchmark)  "manipulación de hojas de calculo" "validación de documentación de AJE" etc.Se hace que el agente se vuelva un especialista en una tarea encomendada.

**AGENTS.md vs SKILL.md**


Algunas diferencias con AGENTS.md 
| Característica | `AGENTS.md` (El Marco de Trabajo) | `SKILL.md` (La Experiencia Acumulada) |
| :--- | :--- | :--- |
| **Definición** | Define el alcance y los límites del agente. | Define las tácticas, heurísticas y modos de fallo. |
| **Quién lo escribe** | **Tú (El Humano).** Son tus órdenes directas y el alcance del negocio. | **El Optimizador (El LLM Maestro)** de forma automática tras ver al agente fallar. |
| **Ejemplo de tu caso** | "Tu tarea es validar la documentación de AJE. Tienes prohibido mirar código fuente; concéntrate únicamente en analizar archivos `.md` mediante búsquedas de palabras clave." | "ERROR DETECTADO: El estudiante se quedó atrapado en un bucle buscando la palabra 'AJE' en minúsculas en archivos vacíos. NUEVA REGLA: Si un `.md` mide 0 bytes, omítelo. Convierte siempre las palabras clave a minúsculas antes de buscar." |
| **Estabilidad** | **Estático.** No cambia a menos que tú decidas cambiar las reglas del proyecto. | **Dinámico.** Cambia quirúrgicamente paso a paso durante el entrenamiento. |

## Introduccion


Queremos usar el modelo del mercado como un agente(los de frontera) pero no tenemos los pesos para hacer un fine-tuning
,entonces mejoramos los procedimientos para recopilar información.Esto lo plasmamos en skill.md(los skills del agente) en el paper "adapatacion procedural". Una habilidad es un "**artefacto de lenguaje natural portable que empaqueta procedimientos, heurísticas de dominio, políticas de herramientas, restricciones de salida y modos de fallo**" de modo que un agente (con un llm fijo) se adapte.
Otra vez, en lugar de adaptar los pesos (desconocidos en modelos cerrados y muy costosos en los abiertos), entrenamos el documento de habilidades.Debido a que los skill.md escritas manualmente o generados en un solo paso (prompt) son frágiles en dominios no específicos.

Si bien es cierto , ya existen sistemas que convierten EL HISTORIAL de ejecución en artefactos de texto reutilizable, dandonnos lecciones , refinando carpetas de skill analizando fallos previos, construyendo carpetas especificas de skills, optimizando prompts de retroalimentación(ósea el historial del chat) 

La pregunta es como deben optimizarse?

la modificación de skill.md se trata como una adaptación al contexto (dominio) gradual, controlado, no se cambian las todas reglas para resolver un problema especifico.El documento skill.md es el estado externo , el llm mas moderno como optimizador y controles para el entrenamiento, tamaño de paso , validación y dirección de actualización (aquí se usa las convenciones de aprendizaje automatico) 


SkillOpt es un optimizador de las reglas ( espacio de texto) .Tenemos un contexto (dominio objetivo) , una habilidad inicial y adaptaremos el modelo.
SkillOpt toma diferentes grupos de archivos desde el historial, analiza éxitos y fallos y pide al modelo optimizador que proponga cambios para editar skill.md 

Luego agrega y clasifica  los candidatos y solo se aplicaran Lt de los mejores , siendo Lt la tasa de aprendizaje textual, esto es cuantas reglas pueden añadirse/eliminarse/reemplazarse.
Evaluando cada skill(regla/habilidad) en una partición de selección reservada, ósea con preguntas que el optimiazador no ha vista , la data de test.Si la precisión sube , se confirma que la regla es generalizable agragandolo a skill.md

Las ediciones rechazadas se mantienen como retroalimentación negativa.Para que la regla rechazada no se analice nuevamente.
La actualización  lenta/meta por época preserva regularidades a mas largo plazo. 

FIGURA1 : bounded skill edits:
se tiene una habilidad inicial, se resuelven las pruebas (held-out selection gate)sorpresas , si una edición aumenta el error  se la rechaza, 
<p align="center">
<img src="imagenes/skillopt_figura1.png" width="80%">
</p>
las líneas discontinuas  son los cambios intutivos manuales  , son saltos a ciegas y aleatorias

Las líneas largas ocurre cuando dejamos al llm cambie los prompts de golpe,con saltos grandes el significado se vuelve inestable.Podriamos atascarnos en un mínimo local.

**Equivalencias**

| Optimización Tradicional (Numérica) | Equivalencia en SkillOpt (Espacio de Texto) | ¿Qué significa en la práctica? |
| :--- | :--- | :--- |
| **Parameter** (Parámetro / Peso) | `skill document` | Lo que se ajusta no son números, sino el documento de texto (`SKILL.md`). |
| **Gradient direction** (Dirección del gradiente) | `trajectory-derived edit direction` | El gradiente matemático se reemplaza por las instrucciones de edición (añadir/eliminar/reemplazar) deducidas al leer los historiales de error. |
| **Learning rate** (Tasa de aprendizaje) | `edit budget` | El tamaño del paso es el presupuesto de edición (máximo de líneas de texto modificadas). |
| **Validation check** (Chequeo de validación) | `held-out selection gate` | El control para ver si el cambio fue bueno se hace mediante la compuerta de selección con datos reservados. |
| **Stable training setting** (Entorno de entrenamiento estable) | `batch / minibatch / schedule / gate` | La estabilidad numérica se emula usando lotes de historiales, cronogramas de cambios y compuertas de filtrado. |

La analogía con el aprendizaje profundo no son circunstanciales, tienen que ver con como se opera.

Los tamaños de lote de rollout(cuantas ejecuciones en paralelo en enviamos a nuestro agente, las trayectorias pura "hice X y falló Y") .

Mientras que el lote de reflexión  es el bufer de entrada que recibe el LLM(optimizador) , el algoritmo  agrupa por ejemplo 4 trayectorias fallidas en un "lote de reflexión" y le pide al maestro que "lee estas 4 fallas juntas, reflexiona sobre el patron del error, y genera una hipótesis de edición"

Por su parte el Schduler (el programador de la tasa de aprendizaje) es la función que va reduciendo la tasa de aprendizaje a media quee pasan las épocas para que el modelo no altere bruscamente sus pesos cuando ya está cerca al optimo.

En SkillOpt se implementa en el bucle de control mediante disminución del presupuesto de edicion(Lt)
- en épocas tempranas(Exploracion): configura un Lt alto se permite cambiar hasta 10 linea .md o 3 reglas por iteración
- Epocas tardías(ajuste fino) a medida que se avanza, el scheduler reduce automáticamente el presupuesto Lt(máximo una linea o palabra por iteracion)
en config.yaml o scheduler.py 

Actualización lenta/meta (momentum) es el promedio móvil que hace que las reglas de skill.md que sobrevivieron de manera estable durante varias épocas tengan mas peso  y consistencia que un parche caliente de ultimo minuto.

Esta estabilidad es crucial, si las revisiones consecutivas se alejan demasiado  o en direcciones inconsistentes, las ediciones rechazadas o aceptadas no son optimas.Con actualizaciones acotadas y validadas, cada edición esta cercana a la anterior.Se aprende lo que ya ayudó , falló y cual obviar.


Se evalúa SkillOpt en 6 benchmarks que cubre QA, hojas de calculo, documentos, matemáticas y toma de desiciones incorporada, mediante 6 modelos desded GPt → Qwen a pequeña escala, en 3 entornos, chat directo, codex y Claude code.


Los artefactos aprendidos se transfieren mas allá del entorno de entrenamiento exacto.Algunas habilidades en GPT -5.4 mejora el desempeño de modelos mas pequeños.Mientras que una habilidad para hojas de calculo entrenada en Codex, se transfiere a Claude Code con una ganancia de casi 60 puntos.Otra habilidad de OlympiadBench produce ganancias en OmniMATH. Estos resultados resultados de transferencia son prueba del poder de generalización de las reglas.

<El texto menciona que una habilidad entrenada en OlympiadBench (un banco de pruebas de problemas de matemáticas de nivel olimpíada internacional) produjo ganancias en Omni-MATH (un benchmark enfocado en matemáticas universitarias y de investigación).> las reglas de markdown no eran atajos para problemas específicos sino que eran reglas profundas sobre como razonar matemáticamente.Las ganancias se mide como la diferencia neta entre el rendimiento del agente su  baseline y el potenciado.	
Las ablaciones (quitar una pieza del sistema para corroborar que hace lo que se debe y que su ausencia merma el indicador que optimiza)  El aprendizaje textual acotado (con gates de control, retroalimentacion negativa, scheduler, actualizacion lenta/meta)supera la escritura de reglas sin control.
La validación por compuertas evita que ediciones sin utilidad se acumulen , el buffer de pasos rechazados es retroalimentación negativa. La actualización lenta/meta por época mejora el rendimiento a lo largo del horizonte sin inflar niguna habilidad.

Contribuciones:
- El skill.md es un estado externo, es el artefacto a optimizar, no se tocaran los pesos del cerebro llm sino partes del .md , se introduce SkillOpt , un optimizador agnostico al conjunto de preguntas  , minilotes de reflexión (lee 4 fallas por ejemplo) y reflexiona sobre la lógica . Ediciones de añadir/eliminar/reemplazar, tasas de aprendizaje textuales, schedulers, aceptación reservada, buffers de ediciones rechazadas, actualización lenta/meta por época

- La tabla 1, muestra que SkillOpt supera a la modificación manual y otras técnicas de optimización de prompt (GEPA) 
- Se valida mediante ablacion de componentes y tres formas de transferencia (modelos, entornos , benchmarks) , el artefacto exportado es compacto, reutilizable y desplegable sin tocar los pesos del llm.




## Trabajo relacionado 

### Autoajuste de prompts y búsqueda de configuración de agentes

GEPA la retroalimentación de rutas (perguntas- respuestas- fallos - aciertos) guía la evolución reflexiva de prompts y supera el aprendizaje por refuerzo en varias tareas de agentes. ABSTRAK y Evotest extienden esta idea desde prompts individuales hacia documentos de diseño multiagente, sin gradiente ni fine-tunning.

Estos métodos ya tratan a los artefactos como objetos optmizables,pero se enfocan en prompts, diseños de sistemas  o configuraciones completas y no en adaptación a diferentes contextos para los cuales fueron entrenados

SkillOpt optimiza un documento de habilidad entrenado  , validado  y exportado , reutilizable con el modelo adaptado , aplicando controlabilidad a nivel de lenguaje sobre un estado de habilidad procedural estable( el archivo skill.md contiene procedimiento estructurado paso 1, paso 2, si ocurre A haz B; además este archivo es actúa como una memoria de persistencia "disco" para el agente, que almacena conocimiento consolidado de todo el entrenamiento, skill.md será estable no cambiando de forma caotica sino controlada).


### Construcción y evolución de las habilidades 

SkillBench y Sok sobre habilidades agenticas enmarcan las habilidades como pasos exactos que se pueden reutilizar , cubriendo políticas de herramientas, rutinas de ejecución y recursos de soporte.Con sistemas previos que construyen  esos skills a partir de experiencias previas extensas(recursos de dominios diversos)
Estos métodos son refinados analizando fallos, bucles de creacion-evaluacion-revision, generadores verificadores co-evolutivos, actualizaciones colectivas o aprendizaje por refuerzo.

Estos trabajos enfatizan descubrir habilidades, el crecimiento de repos, SKILLOPT estudia un problema mas acotado: como entrenar una habilidad de dominio compacta con controles al estilo del aprendizaje profundo.Con lotes de trayectoria, minilotes de reflexión, tasas de aprendizaje textuales, compuertas de validación , buffers de ediciones rechazadas y actualizaciones lentas/meta.

De modo que SkillOpt no descubre ni hace crecer una biblioteca de habilidades, entrena una sola habilidad compacta con la misma usando las convenciones del aprendizaje profundo:
- Mientras otros sistemas: cuando el agente comete un error, el sistema inventa un prompt nuevo y lo guarda en una base de datos como "habilidad_nueva_35.txt" , a medida que se avanza se tiene un archivo enorme con ej 500 .txt's , el agente se vuelve lento y confunde decidieno cual de los 500 archivos leer.

- En cambio SKILLOPT , en lugar de crear archivos nuevos , mantiene un solo skill.md , si el agente comete un error, el optimizador entra a este único .md y realiza las operaciones de ediciones. 

<p align="center">
<img src="imagenes/figura2.png" width="80%">
</p>
  
