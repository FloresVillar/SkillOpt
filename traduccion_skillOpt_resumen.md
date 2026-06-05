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
  
## Metodo 

### Definicion del problema
- s
Una habilidad s es una politica en el lenguaje natural antes de la ejecucion,como lo mencionan los trabajos relacionados, son conocimientos organizados de que hacer. 
En benchmarks de chat directo: se da predileccion a la instruccion del desarrollador. En entornos estas habilidades son memoria de indicaciones persistente.
- M es el modelo objetivo cuyo comportamiento se modifica optimizando las habilidades.
- h , para un entorno de ejecucio
- una tarea X
La ejecucion de  X usando s produce una traectoria t y una puntuacion r

(t(s),r(s)) = h(M,x,s)   r(s) e [0,1]

Con las particiones DTR(entrenamiento)
Dval(seleccion/validacion) Dtest(prueba) 
SkillOPT usa Dtr para generar un  conjunto de habilidades candidatas(ediciones atomicas recomendadas)
Se selecciona la mejor habilidad en Dsel, y se reporta un rendimiento final en Dtest

De todas las ediciones candidatas(C) que el optmizador y el modifier diseñaron usando los errores de DTR , se quiere elegir el mejor.El ganador sera quien obtenga el promedio de calificacion mas alta,(SUMA r(s) entre el total de preguntas)

Una vez escogido el s*_sel ganador. con los Dtrs , la suma de sus aciertos / numero de preguntas, dara la precision final

### Paso Directo: Evidencia de rollout

En cada paso de optimizacion , el modelo ejecuta un lote de rollout desde DTR con la st actual. El entorno (sistema ) registra metadatos de la tarea, mensajes, llamadas a herramientas, observaciones , salidas de comandos, respuestas finales. retroalimentacion del verificador y contexto especifico del benchmark (vistas previas de hojas de calculo,referencia a documentos, trazas de ejecucion compacta)

Este lote es la es unidad de evidencia, lotes pequeños actualizan rapido pero con ruido mientras lotes mas grandes exponen patrones recurrentes mas completos antes de que la habilidad cambie.

<< Si se usan pequeños lotes ej 5 preguntas, el sistema corre el rollout y genera ediciones rapidas.Pero si 2 de esas 5 eran casos muy precisos o 'ruidosos' el bloque Aggregate se va a contaminar con reglas raras.La edicion rapida del manual podria cambiar hacia una direccion equivocada>>
<< Si se usan minilotes mas grandes 40 a 60 .El agente resuelve muchos ejercicios juntos .Al haber tantos , los erroers humanos o excepciones raras se diluyen , los patrones recurrentes reales(los errores de verdad se repiten. El bloque Aggregate recibe info mas clara de lo que esta fallando antes de editar skill.md)>>

La implementacion tambien soporta actualizacion acumulada , varios lotes del rollout se reflejan por separado y se fusionan en una sola actualizacion , desacoplando el throughput de ejecucion de la frecuencia de actualizacion.

<< esto es exactamente lo que en Deep Learning tradicional se conoce como Gradient Accumulation ,ejemplo: un escenario donde, por limitacionesde memoria de la computadora, no se puede meter 64 imagenes en la ram , asi que se inspeccionan 16, se suman sus gradientes ,y se repite el proceso hasta juntar 64 antes de modificar los pesos w y b>>

En SkillOPt esto resuelve el gran problema de costos y velocidad(throughput)
- Rollout fraccionado : En lugar de lanzar una llamada masiva a la API,para resolver 60 preguntas al mismo tiempo

- Reflexion en paralelo: los llms's analistas generan parches individuales de esos sub-lotes por separado y en paralelo.

- La fusion : en lugar de editar skill.md 3 veces seguidas ( micro actualizaciones inestables) el framework guarda todos los parches en un bufer temporal y los fusiona todos juntos en una sola actualizacion de Aggreggate.

### Paso inverso . Reflexion por minilotes

El modelo optimizador convierte las trayeectorias en ediciones de habilidad , siguiendo la linea mas amplia de reflexion (evolucion de prompts) , primero separa fallos de exitos y divide cada grupo en minilotes de reflexion.

Analisis de las trayectorias individuales (nivel micro) 1/6 Rollout y 2/6 , el sistema analiza cada trayectoria individual por separado
- si el minilote es de 40 tareas, el agente genera 40 trayectorias individuales
- el llm analista examina la trayectoria#1, #2,...
El problema (anecdotico) si el agente falló en la tarea #1(que consistia en buscar la poblacion de Paris) porque la herramienta de busqueda we wikipedia se cayó por un segundo, la trayecctoria se registraría como fallo. Si skillopt usara esa trayectoria individual directamente para editar para editar el manual general , el analista escrbiria una regla anecdotica como "si buscas Paris y wikipedia falla, intenta usar un diccionario de geografia francesa". edicion inutil para las otras 39 tareas   

la fusion en el minilote (nivel maacro)
3/6 en lugar de dejar que esas ediciones individuales alteren el manual de inmediato, el framework junta las 40 ediciones  , mira todos en un minilote de fallos , busca que tienen en comun.
- el sitema nota que la edicion de la #1 de la #7 y de la #5 dicen cosas distintas , pero exponen el mismo error procedural reutilizable, el agente no tiene un plan de respaldo cuando una herramienta web le da un codigo de error.

- al ver que el error se repite en varias trayectorias, el bloque Aggregate ignora los detalles anecdotico de "Paris"  o "wikipedia" y extrae una regla abstracta y reutilizable "si una herramienta de busqueda falla, el agente debe reintentar la accion cambiando terminos de busqueda o usando accion secundaria de respaldo"

El caso de minnilotes de exito 
: en las trayectorias donde el agente si hizo bien ? El analista tambien revidsa individualmente. Al agruparlas, el bloque aggregate identifica que instrucciones del manual actual son las responsbles de que el agente haya tenido exito en esas tareas, asegurandose de no borrarlas ni modificarlas durante la edicion rapido.Actuan como un ancla para preservar el conocimiento que ya funciona.

Cada reflexion devuelve ediciones estructuradas de tipo añadir/ eliminar / reemplazar o en modo reescritura  un pequeño conjunto de sugerencias de reescritura
Las propuestas locales es fusionen jerarquicamente , primero consolidando por separado las edicones impulsadas por fallos y por exitos, luego combinandolos con prioridad en las correciones de fallos.Este paso filtra sugerencias duplicadas , contradictorias antes de que el optimizador seleccione la actualizacion final acotada.

<< la unificacion semantica se acaba de discutir>>

<< los detalles de bajo nivel>>

A. El llm analista opera en dos modos estructurados parecidos a los comandos GIT 
- modo Diff/Git : Devuelve bloques estructurados de tipo añadir linea, eliminar linea o reemplazar linea x por y sobre skill.md
- modo reescritura : si el archivo es muy corto , simplemente sugiere un par de versiones reescritas completas

B. La fusion jerarquica (el orden de las carpetas) Aqui esta el nucleo algoritmo nuevo el.El bloque aggregate no mete llas 40 ediciones al mismo tiempo,sigue una jerarquia de 2 niveles
- paso 1 (separacion por bandejas) : el sistema crea dos carpetas temporales 
    - Bandeja A (minilote de fallos) junta los fallos para identificar error procedural
    - Bandeja B (minilote de exitos) Junta solo los parches de las tareas donde el agente ganó , el llm consolida para identifica que reglas proponer

- Paso 2 (fusion con prioridad de fallo) ,con los 2 bloques consolidados, los combinamos en un unico gradiente de texto, pero aplicando una regla de maxima prioridad  a las correciones de fallo

si es exito el manual esta perfecto en la seccion de formato, pero en la bandeja de fallos dice hay que modificar la seccion de formato porque el agente escribe cada vez en formato equivocado.El sistema prioriza resolver lo que estta roto antes de mantener intacto lo que funciona.


### Actualizacion de texto acotado
La tasa de aprendizaje es el presupuesto de ediciones Lt , el numero maximo de ediciones en el paso t, tras agregarlo el modelo optimizador clasifica el pool de ediciones  fusionadas por utilidad esperada y lo recorta a las ediciones Lt superiores

Esta es la diferencia frente a la rescritura ad hoc de prompts, las actualizacione acotadas preservan continuidad mientras permiten que un skill adquiera nuevos procedimientos

SkillOpt soporta schedulers constante, lineal, coseno y automatico.El scheduler coseno por defecto comienza con ediciones mas grandes y decae hacia pasos de consolidacion mas pequeños

Las ediciones seleccionadas producen una habilidad candidata
- En modo parche: las ediciones son operaciones localizadas(al final, insertar despues, reemplazar, eliminar)
- en modo reescritura : las sugerencias seleccionadas condicionan una reescritura completa de la habilidad.

Las ediciones a nivel de paso no pueden sobreescribir el campo protegido de actualizacion lenta, por lo que los cambios locales rapidos y la consolidacion mas lenta por epoca permanecen separados.

### Compuerta de Validacion y Buffer de Ediciones Rechazadas

Cada skill candidata se evalua en Dsel con el mismo modelo objetivo congelado y el mismo entorno.Si mejora sobre la puntuacion de seleccion actual , se convierte en la nueva habilidad actual, si tambien supera la mejor puntuacion hasta el momento,se convierte en best_skill.md
de lo contrario es rechazada

Esta compuerta convierte la reflexion en optimizacion de proponer-y-probar en lugar de auto-edicion incondicional (auto-edicion incondicional "el agente se eequivoco , revisa el error y edita el manual de instrucciones de inmediato para solucionarlo" el llm revisa el caso y tiene una idea logica y plausible del texto y escribe "nueva regla: siempre calcula dosis para niños, dividiendo el final entre 5 para asegurar que no te pases de mililitros" la explicacion suena posible pero arruina 95% de los otros casos, sobreajuste, el metodo optimizacion proponer-y-probar : (s*sel = argmax.. 1. la propuesta: el llm analista modifier ve el error y genera un nuevo manual, esto es el manual candidato 2. La prueba oculta (la compuerta) en ligar de guardarlo como el manual definitivo , skillopt lo bloquea en una zona de curentena llamado validacion gate, el framework toma un lote de ejercicio de validaciones Dsel, 3. El agente resuelve usando el manual candidato) 4. El veredicto : el sistema mide el rendimiento  real)porque diagnosticos textuales plausibles aun pueden perjudicar al modelo objetivo real.

La auto-edicion incondicional cambia todo sobreajustando skill, mientras que la optimizacion de proponer-y-probra de skillopr ajusta una nueva regla , pero es la compuerta que la somete a una prueba , si la regla tiene una buena un caso pero afecta a otros , se descarta.Solo si mejora el rendimiento general logra salir de la compuerta y guardarse en skill.md

Las actualizaciones rechazadas siguen siendo utiles, el optmizador los registra en un bufer local a la epoca que contiene los patrones de fallo observados. y para los pasos rechazados , las ediciones que se intentaron y la caida de puntuacion.Las llamadas de reflexion posteriores en la misma epoa reciben este buffer, para que el modelo optmizador pueda evitar repetir ediciones fallidas y enfocarse en los fallos no resueltos. Esto es retoralimentacion negativa duante el entrenamiento sin añadir tiempo de costo de inferencia.

### Actualizacion lenta/meta por epoca
Las actualizaciones rapidas aprenden del lote actual, la lenta/meta aprende por epocas adyacentes.Al final de cada epoca, sillopt muestrea los mismos items de entrenamiento bajo la habilidad de la epoca anterior y la habilidad actual , luego los agrupa en : mejoras, regresiones, fallos persistentes, exitos estables

el modelo optimizador escribe un bloque de guias de prompt quee se mejoran a lo largo del pipeline en un campo protegido de actualizacion lenta, y este candidato aun pasa por la compuerta de validacion.Asi, la actualziacion lenta captura **lecciones duraderas del dominio** preservando la misma verificacion de seguridad que las ediciones a nivel de paso.

La meta habilidad esta en el optimizador. Se detalla que patrones de edicion ayudaron , cuales fueron rechazadas  y que fallos persistieron a traves de epocas. Esta guia meta se antepone a los futuros prompts del optimizador para la reflexion, fusion , y clasficacion , pero **no se envia al modelo objetivo**.La ventaja es la separacion de responsabilidaes : la habilidad desplegada permanece compacta y portable, mmientras que el entrenamiento se beneficia en un registro rico del proceso de edicion.

El modelo objetivo solo resuelve por problemas del benchmark(yo*)  solo tiene la guia longitudinal conciso,,es portatil y compacto, si queremos llevar la ia a produccion , solo se exporta el argente con su archivo .md .Mientras que e optmizador es quien tiene la meta-habilidad 

No se envia esta habilidad al modelo objetivo por ahorro de tiempo  y espacio, no hace falta, es el skill.md final es que sera operativo.

### Despliegue agnostico al entorno 

Skillopt es agnostico mediante una interfaz de adaptador ligero, siguiendo la tendencia mas amplia hacia agentes integrados en entornos de uso de herramientas, osea es versatil, no esta atado a un entorno sino que se integra como una herramienta mas, y ejecucion de software . Un adaptador construye lotes de entrenamiento / evaluacion , inyecta la habilidad actual en el contexto del agente, ejecuta el entorno nativo y devuelve trayectorias con puntuacion .

El optmizador funciona tanto para: 
- QA directo, ejecucion de hojas de calculo, razonamiento sobre documentos, QA multimodal, Entornos incorporados ... Lo agnostico no es el skill.md final sino los scripts y la logica arquitectonica que conforma al optmizador. Eso es adaptable a cualquier tarea.

## Experimentos

Se evalua skillopt como un optimizador en el espacio de texto para agentes fijos. el modelo ejecuta cada tarea con la habilidad actual(st) mientras un modelo optimizador edita esa hbilidad a partir de la evidencia de las ejecuciones(rollout) los experimentos responden:
- Mejoran las habilidades en comparacion con las lineas sin habilidad, habilidad humana, habilidad LLM de un solo disparo(one-shot)en este contexto tiene mas bien muchos intentos., optimizacion de instrucciones (textGrad, GEPA) y evolucion de habilidades (trace2skill, evoskill)
- funciona el mismo bucle a traves de los entornos de chat directo  ,codex, claude code, y atraves de siete modelos que van desde la frontera GTP hasta Qwen?
- que controles de optimizador son importantes
- como se ven las habilidades aprendidas y a que costo ?

**configuracion** se reporta la puntuacion estricta nativa hard score de cada punto de referencia benchmark o la precision de coincidencia exacta exact-match accuracy(resultado correcto) en divisiones de pruebas reservadas (held-out test splits) las preguntas reservadas split, a traves de searchQA , SpreadsheetBench, officeQA , DocQa , LiveMathematicianBeanch (liveMath) y ALFWWorld  utilizando dos familias de modelos GPT y Qwen.El conjunto de puntos de referencia es intenciommalmente diverso: preguntas desde QA de una sola ronda (SearchQA DocQA DocVQA LiveMathemathicBench MCQ) bucle de uso de herramientas de multiples turnos con hata 24 llamadas a herramientas  (OfficeQA) generacion de codigo de multiples rondas con hasta 30 turnos y un entorno de ejecucion real de openpyxl/ pandas . Hasta iteracion incorporada (embodied) de multiples rondas con hata 50 pasos por episodio  TRADUCIDO: 
#### OfficeQA
el asistente de oficina complejo (24 llamadas a herramientas) si imaginamos que pedimos al agente "buscca en el sistema cual fue el cliente que mas comporo el mes pasado, encuentra su correo y mandale una plantilla de agradecimiento"
El agente no hace un one-shot sino un bucle de multples turnos 
    - llama a herramienta SQL para consultar la base de datos → recibe los datos
    - llama a herrmaienta de filtrado para ver el cliente top → recibe el nombre
    - llama al CRM para buscar el correo de ese cliente → recibe el email
    - llama a gestor de correos y .....

el paper indica que el agente llego a encadenar hasta 24 llamadas a herramientas para terminar una sola tarea, si falla en la llamada 15 el pedido se arruina(en el paso 14 la herramienta web devuelve una respuesta con un formato distinto DD/MM/AAAA en lugar de AAAA-MM-DD, el agente no  sae que hacer, improvisa el paso ALUCINA)

#### SpreadsheetBench
cientifico de datos automatizado (30 turnos en entorno real)
el agente no solo habla excel , sino que esta conectado a un entorno de ejecucion real de python  con pandas y openyxl.
- el usuario le da un archivo ecevel gigante y ruidoso y le pide limpiarlo y graficarlo
- el agente escribe en codigo python , lo ejecuta en la maquina virtual , la consola le devuelve un eerror, elagente lee el error , revisa su skill.md , corrige codigo y lo vuelve a ejecutar 
- hace este bucle de escribir-ejecutar-corregir durante hata 30 rondas seguidas(turnos). Al usar mode=multi , significa que el estado de la memoria se mantiene en turnos , simulando exactamente como trabaj un programador humano en el dia a dia.

#### ALFWorld : el robot en un mundo virtual (50 pasos por episodio)
Es un entorno de aprendizaje por refuerzo incorporado (embodied) , el agente controla el cuerpo de un robot virtual dentro de  una casa 3D.El objetivo " encuentra una manzana limpia y ponlo en la refrigeradora" 
- el robot tiene que dar ordenes paso a paso : ir a la cocina, abrir la alacena 1, examinar alacena 1, tomar manzana, ir al fregadero , lavar la manzana, ir al refri...
- cada una de estas acciones es un paso del episodio.El texto dice que el agente interactua durante hasta 50 pasos continuos para lograr la meta. Si el robot olvida como abrir el refrigerador o se confundio de habbitacion, el episodio fracasa

En bucles tan largos, 24, 30 0 50 el error es acumulativo, si el agente no tiene  instrucciones manuales skill.md rediculamente preciso y procedural , es matematicamente imposible que logre llegar al final del camino sin cometer errores.Sillopr es capas de pulir el manual del agente a tal ivel que este puede mantener el enfoque, la logica el contrl de herramientas durante interacciones larguisimas  y complejas.

Las ejecuciones respaldadas por conjuntos de datos usan divisiones deterministas  de entrenamiento/seleccion/prueba  derivada de la misma semilla del conjunto de datos (split_seed = 42) la , la division de seleccion se utiliza unicamente para aceptar o rechazar ediciones candidatas , y todas las puntuaciones reportadas se computan en la division de prueba discontinua y reservada.Se mide la generalizacion y no el ajuste al conjunto de validacion 
<< las ejecuciones se prueban con un  conjunto de preguntas del test, el conjunto de validacion es para las sugerencias de edicion de los minilotes, entonces se mide la generalizacion no el ajuste al conjunto de validacion >>

**Hiperparametros predeterminados del optimizador** a menos que se indique otra cosa, skillopt usa 4 epocas ,
- un tamaño de lote de ejecucion (rollout batch size) de 40 por paso.
- un tamaño de minilote de reflexion de 8 (con 16 trabajadores analista ejecutando reflexiones en paralelo y un tamaño de lote de fusion de 8)
- una tasa de aprendizaje textual Lt = 4 con decaimiento coseno(piso lt =2) 
- configuraciones programadas accesibles :constante, lineal, coseno, autonoma
- compuerta de validacion reservada (mayor que la puntuacion de seleccion actual, empates se rechazan)
- actualizacion lenta con 20 tareas muestreadas por epoca comparando la habilidad del final de la epoca anterior y la de la epoca actual.
- una meta-habilidad del lado del optimizador que resume los patrones aceptados/rechazados en una guia exclusiva para el maestro
- el modo de edicion por parches (patch edit mode) la alternativa es 'rewrite_from_suggestions' 
- un bufer opcional de ediciones rechazadas de propuestas, fallidas recientes

La reflexion del maestro se permite hasta un maximo de 3 rondas de refinamiento por minilote (ronda1 : "falto poner el paso X" ronda2:refinamiento "la idea anterior es buena, pero el paso X va a romper lo que se hizo en la pregunta anterior, vuelve a revisar" ronda 3 refinamiento final: se constrasta la idea para pulir los detalles, propuesta final de los parches). 

Tanto las llamadas del maestro cmo las del estudiante se configuran por defecto con un esfuerzo de razonamiento medio reasoning_effort="medium"

Para los puntos de referencia con grupos estrechamente acotados(pocas preguntas) se aumentan las preguntas (tamaño de lote, repitiendo o combinando las tareas disponibles) manteniendo las compuerta de validacion , programador y actaulizacion lenta/meta. Esto sucede en por ejemplo LivemathematicianBench :partiendo de 35 elementos de entrenamiento por epoca, se genera un lote de ejecucion de 200.

**entornos(harnesses)** 
- El chat directo invoca al modelo mediante una sola llamada junto con la habilidad st .
- En el entorno codex conduce al objetivo a traves de la CLI de codex en un entorno seguro sandbox de escritura en el entorno. skillopt renderiza la habilidad actual en un archivo skill.md por tarea y lee un resumen (codex_trace_summary.txt ) que es pasado al llm que analiza lo hecho por el ageente aprendiz, entonces este sabrá todo lo que hizo no solo la respuesta final.

- En el entorno claude , sucede algo similar.

Los 3 modos consumen el mismo formato de archivo 'best_skill.md' que permite el poder transferir entre entornos.

**lineas base** se comparan 7 llm sin adaptacion , escritas a mano de un solo disparo y de aprendizaje.
- **sin habilidad** el llm se ejecuta con el sistema predeterminado , osea le preguntamos al chat directamente
- **habilidad humana** un skill.md escrito por un experto y hecho especificamente para los requerimientos de cada benchmark.(entorno iteractivo como ALFWorld--para el dominio de la tarea, para conjuntos de preguntas estaticas como LiveMathematicianBench )
- **habilidad de llm de un disparo (llm skill)** una unica habilidad generado que resuelve un problema especifico(hecha por gpt 5-5 ) y nunca actualizada
- **trace2skill** destilacion de habilidades a nivel de trayectoria, osea analiza cientos de exitos en las tareas y un llm sintetiza en reglas.
No tiene un bucle de optimizacion iterativo.


- **TextGrad** optimizacion de instrucciones en lenguaje natural al estilo de gradientes (usa criticas en lenguaje natural como si fueran gradientes matematicas)
    - en redes neuronales (gradiente clasico) el algoritmo calcula un numero , un vector matematico , le dice al modelo "para reducir el error, mueve este peso exacto 0.001" hacia la izquierda, eso esi es una mdificacion atomica y numerica
    - en TextGrad ( gradiente de texto) el gradiente, no es un numero , es un parrafo de texto con una critica, si el agente comete un error , un llm evalua el resultado y genera un "gradiente de texto" que dice algo como "el razonamiento falló en la linea 3 porque asumiste que el numero era primo sin verificarlo, debes introducir un a regla que valide la condicion antes de operar "
Sufre de falta de memoria historica y retroalimentacion aislada. Al evaluarr un error, genera una critica en lenguaje natural basada unicamente en la ultima tarea fallida.Como no tiene una vision global del conjunto de datos ni recuerda los parches que ya intentó en el pasado , suele caer en un bucle destructivo.

SkillOpt usa minilotes, no altera basandose en instrucciones basandose en un unico ejemplo , analiza un lote completo, se fuerza al maestro/analista a proponer cambios equilibrados que ayuden a resolver multiples problemas a la vez.

Bufer de rechazos(step_buffer): tu codigo alamacena explicitamente en memoria propuestas fallidas recientes.Si una modificacion reduce el rendimiento , se registra en el bufer y se le advierte al LLM en el siguiente paso para evitar que se cometa el error dos veces.

- **GEPA** evolucion de instrucciones reflexiva de Pareto. (Trabaja como la teoria de la evolucion biologica, con mutaciones y seleccion natural).GEPA no mantiene un solo archivo skill.md , mantiene una poblacion de diferentes versiones del prompt la mismo tiempo.

    - el algoritmo hace mutar las instrucciones crea variantes usando un LLM que reflexiona contra los errores.
    - pone a competir a todas estas variantes de prompts entre si resolviendo las tareas del examen.
La frontera de Pareto  (multiples oobjetivos) en una optimizacion tradicional, solo se busca subir la precision(el score)  ,pero en la vida real , a veces se quiere optimizar varias cosas opuestas al mismo tiempo, ej: maxima precision contra menor costo/longitud del prompt.

Sufre de una baja eficiencia de muestreo y un costo computacional masivo.Al mantener poblaciones enteras de prompts que deben mutar y competir entre si a lo largo de varias generaciones biologicas simuladas, requiere lanzar miles de llamadas a la API(tokens) evaluadno variantes redundantes.Ademas, al enfocarse en la frontera de Patero (multiplos objetivos como la longitud del texto)  , a menudo conserva prompt que son eficientes pero que sacrifican la precision estricta necesaria para resolver tareas complejas

skillopt mantiene un unico skill.md que se va refinando paso a paso.Gates de validacion , mediante de evaluacion lenta/meta , la optimizacion esta guiada por el rendimiento real y no por la aleatoriedad de las mutaciones geneticas.
- **EvoSkill** es un competidor que no solo cambia el texto de las instrucciones sino que modifica las herramientas o las reglas del propio entorno de simulacion.Solo se incluyeron a EvoSkill en los examenes donde el creador original de evoSkill y ahabia dejado los resultados listos y publicados, para poder compararse contra ellos en igualdad de condiciones.

Como esta diseñado para alterar el entorno junto con las habilidades, si se intenta usar en un examen fisico estatico donde no se puede cambiar las reglas de juego, el metodo directamente no se puede aplicar.Su alcance es limitado

alta complejidad de ingenieria, se tiene que configurar manualmente e interfaces dentro del entorno de simulacion para quee el algoritmo pueda experimentar modificando las herramientas.

Skillopt es un optimizador de llenguaje natural que actua sobre skill.md unicamente, no toca codigo del entorno , del simulador, ni herramientas del sistema


Todas las lineas de base utilizan el mismo modelo objetivo, la misma division de prueba reservada y el mismo evaluador para cada benchmark .Por lo que comparacion aisla la eleccion del procedimiento de adaptacion  (el algoritmo de optimizacion) , se logra aislar este algoritmo , si skillopt tiene 90% de precision y textGrad saca un 70% la unica razon matematica es que el metodo skillopt es superior.

Dejando fuera factores secundarios como la plantilla(mejor prompt) de la instruccion o el pipeline de evaluacion(ni que se haga overfifting o trampa).El pipeline de evaluacion es el codigo externo que simplemente eecuta el examen recibe la respuesta final del agente y calcula la precision correctas/total preguntas.



### Resultados principales

La tabla 1 es la matriz de resultados principales. Contando cada linea (modelo objetivo, benchmark, entorno) como una comparacion 
LEER TABLA 1

La mejora no es exclusiva de los modelos mas potentes. 

Los modelos objetivo pequeños y debiles se benefician en terminos relativos, gpt 4-nano casi duplica su puntuacion en DocVQA y la triplica en AFLWorld, consistente con la vision de un artefacto de habilidad compacto que puede suministrar concocimientos procedimental que los modelos pequeños aun no poseen en sus pesos....

El mismo formato de optimizacion tambien es efectivo bajo la ejecucion respaladada por herramientas.En el entorno de codex skillopt es el mejor en los 5 benchmark evaluados por GPT 5-5 . En el entorno de claude code , es el mejor en los 5 benchmarks.
Las dos celdas de ALFWorld en las filas de los entornos se dejan en blanco porque ALFWorld. Es que AFLWorld es un entorno de simulacion incorporada (embodied environment)  el agente tiene que realizar una serie de acciones fisicas simuladas.
En el estudio codex y claude code no actuan como software comerciales que conocemos sino como entornos/ adaptadores estandar de ejecucion de codigo y APIS.Estan diseñados para flujos de trabajo de productividad digital: buscar archivos , ejecutar scripts. Osea no tienen una interfaz para conectarse con un simulador de fisica o robotica como AFLWorld.
AFLWorld necesita que el agente mantenga una sesion viva interactuando s a s en un mundo simulado, algo que se sale del proposito de los adaptadores de codigo estandar.

En conjunto , la tabla 1 respalda una solida afirmacion empirica: a traves del chat directo y dos entornos de ejecucion de herramientas, a traves de 7 modelos objetivo, y tanto en benchmarks procedimentales como facticos, la optimizacion de un unico artefacto bajo entrenamiento acotado en el espacio de texto es la estrategia sin adaptacion de pesos ,en comparacion con los demas metodos de entrenamiento de habilidades. 

Las ganancias se ven en la edicion de habilidades por retroalimentacion en lugar de instrucciones one-shot: las habilidades humanas y las de llm pueden coincidir a resolver un benchmark.pero no corrigen fallas despues de observar, son estaticos , no tienen un algoritmo que razone sobre el fallo.

**trace2skill** extrae lecciones de las trayectorias sin una compuerta de validacion reservada. **textGrad** y **GEPA** optimizan las instrucciones pero no un artefacto de habilidad persistente **Evoskill** el competidor mas fuerte del lado del entorno , carece de tasas de aprendizaje Lt como de bufer de ediciones rechazada (retroalimentaion negativa) 

Estas comparaciones respaldasn la eleccion de diseño central : mantener  fijo el modelo objetivo, el entorno y el evaluador ,y  optimizar unicamente el artefacto reutilizable.

**explicaciones alternativas** 

####  los metodos bases aclaran que es lo que impulsa las ganancias. El efecto no es solo la longitud de la instruccion:


| Benchmark | Initial (tok) | Final (tok) | Edits | Train tokens | Cost / pt |
|-----------|---------------|:-----------:|:-----:|:------------:|:---------:|
| SearchQA | 16 | 857 | 4 | 213.8M | 37.9M |
| SpreadsheetBench | 224 | 1,995 | 4 | 21.4M | 0.6M |
| OfficeQA | 145 | 883 | 1 | 20.8M | 1.1M |
| DocVQA | 81 | 959 | 3 | 188.2M | 46.4M |
| LiveMath | 154 | 379 | 1 | 23.2M | 3.6M |
| ALFWorld | 516 | 1,321 | 2 | 59.3M | 15.9M |

Pero que tiene que ver la longitud del prompt con que la habilidad manual ya tenga una longitud pero que aun asi sea superado por chat directo, aunque supere al one-shot de un llm?
veamos esta critica
" skillOpt sca mejores notas simplemente porque escribe manuales de habilidades mas extensas .Es obvio que si le das un prompt gingante con miles de palabras al estudiante , este va a  responder mejor . No es que tu algoritmo sea mas inteligente, es que tus prompts son enormes"

Esta acusacion es obsoleta.
- si el exito dependiera unicamente del tamaño del prompt = mejor resultado, entonces cualquier metodo con prompt largos deberia ganra.

- las habilidades humanas, se miden los manuales escritos por humanos, que ya son bastantes largos(145 - 516) , como son detallados superan los prompt de un solo disparo  del LLM. sin embargo ; es superado por artefactos generados por skillOpt en chat directo.

Entonces es mejor por estar mejor adaptado al dominio no por ser solo extensas.

#### tampoco se debe unicamente al optmizador
SkillOpt supera a cada "metodo" incluso incluso para GPT-5.4-nano  y el analisis del optimizador que un optimizador emparejaddo con el objetivo recupera gran parte de la ganancia 

| Benchmark | Target | Baseline | Strong optimizer (GPT–5.5) | Target-matched optimizer |
|-----------|--------|:--------:|:--------------------------:|:------------------------:|
| SpreadsheetBench | GPT–5.4-mini | 36.1 | **47.5** (+11.4) | 43.2 (+7.1) |
| | GPT–5.4-nano | 23.5 | **42.5** (+19.0) | 35.4 (+11.9) |
| SearchQA | GPT–5.4-mini | 75.9 | **80.2** (+4.3) | 78.3 (+2.4) |
| | GPT–5.4-nano | 55.8 | **74.8** (+19.0) | 69.9 (+14.1) |

Que es todo esto ? Para entender que es emparejar "target-matched optmizer", se ve como se diseña el experimento en la tabla 5(la anterior) , esto es que el mismo modelo de lenguaje para el rol estudiante (target) se usa tambien como rol de marestro (optimizer)
.

Normalmente el framework usa un modelo de frontera ultra inteligente cm GPT 5-5 como maestro, para corregir y entrenar a estudiantes mas pequeños(gpt-5.4-mini o GPT-5.4-nano) se podria argumentar "el metodo funciona solo porque el maestro es GPT-5.5 es muy inteligente, no por el algoritmo", para refutar esto se empareja
- Si el estudiante es el modelo pequeño **GPT-5.4-mini** quitamos al maestro inteligente y le ponen un maestro de su mismo nivel o el mismo.
- Si el estudiante es un modelo minusculo GPT-5.4-nano, es hace lo mismo que el paso anterior.

Recupera gran parte de la ganancia: quitando al maestro inteligente el rendimiento no se desploma.

#### resultados de los entornos
Muestran que el moetodo no esta simplemente explotando un formato de habilidad: **evoskill** ya mejora la celda de de spreadsheet en codex pero skillopt lo mejora aun mas

| Model | Configuration | SearchQA | SpreadsheetBench | OfficeQA | DocVQA | LiveMath | ALFWorld |
|:---|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| GPT–5.5 | No skill | 81.8 | 27.5 | 38.3 | 87.2 | 35.2 | — |
| | Human skill | 84.1 (+2.3) | 50.7 (+23.2) | 40.0 (+1.7) | 88.8 (+1.6) | 48.8 (+13.6) | — |
| | LLM skill | 83.4 (+1.6) | 25.0 (-2.5) | 34.3 (-4.0) | 89.8 (+2.6) | 45.6 (+10.4) | — |
| | EvoSkill | 61.4 (-20.4) | 67.5 (+40.0) | 42.4 (+4.1) | 89.3 (+2.1) | 63.2 (+28.0) | — |
| | **SkillOpt** | **87.3** (+5.5) | **85.0** (+57.5) | **51.1** (+12.8) | **92.2** (+5.0) | **78.4** (+43.2) | — |

las ganancias son mayores en los benchmarks procedimentales, donde las reglas reutilizables sobre el uso de herramientas y el formato de salida son mas importantes pero tambien aparecen en benchamarks de referencia facticos y multimodales..

En cristiano : No es que el algoritmo hay descubierto un "formato" de plantilla de markdown que a los llms les encanta. No se puede argumentar que cualquier metodo que use ese mismo diseño de archivo va a obtener las mismas notas geniales.El merito es del formato , no del codigo de optimizacion.Como se refuta
- mismo formato , diferente motor EvoSkill es un competidor directo que usa exactamente el mismo formato de habilidad,(escribe y edita un archivo de instrucciones similar)
- la diferencia en los resultados (spreadsheetbench): si el exito se debiera solo al formato , ambos metodos deberian "emapatar", como vimos en la tabla, el formato por si solo evoskill sube la nota , pero skillopt lo supera.

**cifras destacadas en un solo lugar** 

comodidad, los agregados principales de la Tabla 1 son:
* (i) 52/52 celdas como el mejor o empatado con el mejor resultado medido;
* (ii) mejora promedio por modelo $\approx$ +17.6 puntos a través de los siete modelos objetivo de chat directo;
* (iii) mejora promedio de *GPT-5.5* de +23.5 (chat directo), +24.8 (*Codex*), +19.1 (*Claude Code*) sobre la ausencia de habilidad;
* (iv) una brecha con la línea base oráculo de *GPT-5.5* de +5.4 puntos (chat directo) computada como la diferencia entre el promedio de los seis puntos de referencia de *SkillOpt* (82.3) y un oráculo que selecciona el mejor de los seis métodos de la competencia por celda (76.9).

### ABLACIONES

Tabla 2. 
### 2. Análisis de Hiperparámetros para el Optimizador de Texto

#### (a) Training set size
| Setting | SearchQA | Spreadsheet | LiveMath |
|---------|:--------:|:-----------:|:--------:|
| 1 example | 81.0 | 47.5 | 59.1 |
| 20% train | 84.1 | 69.0 | 65.9 |
| 40% train | **86.1** | 73.5 | 64.8 |
| 80% train | **86.1** | 77.6 | 67.0 |
| 100% train | 84.1 | **78.0** | **70.5** |

#### (b) Mini-batchsize
| Setting | SearchQA | Spreadsheet | LiveMath |
|---------|:--------:|:-----------:|:--------:|
| 1 | 85.9 | 75.4 | 60.5 |
| 2 | 86.3 | 77.1 | 54.8 |
| 4 | 86.9 | 75.4 | **64.5** |
| 8 | **87.1** | 77.5 | 61.3 |
| 16 | 87.0 | **77.9** | 61.3 |
| 32 | 86.9 | 77.5 | 58.9 |

#### (c) Batchsize
| Setting | SearchQA | Spreadsheet | LiveMath |
|---------|:--------:|:-----------:|:--------:|
| 8 | 85.1 | 76.8 | 58.1 |
| 24 | 86.4 | 77.1 | **62.9** |
| 40 | 87.1 | **77.5** | 61.3 |
| 56 | 86.5 | 76.8 | 56.5 |
| full epoch | **87.2** | 75.0 | 53.2 |

#### (d) Learning rate
| Setting | SearchQA | Spreadsheet | LiveMath |
|---------|:--------:|:-----------:|:--------:|
| lr=1 | 85.5 | 77.5 | 62.1 |
| lr=2 | 86.7 | 77.5 | 60.5 |
| lr=4 | 86.5 | **78.2** | 56.5 |
| lr=8 | **87.0** | 73.6 | **66.9** |
| lr=16 | 86.8 | **78.2** | 65.3 |

#### (e) Learning-rate scheduler
| Setting | SearchQA | Spreadsheet | LiveMath |
|---------|:--------:|:-----------:|:--------:|
| constant | **87.3** | **80.7** | 62.1 |
| cosine | 87.1 | 77.5 | 61.3 |
| linear | 87.2 | 72.9 | **62.9** |

#### (f) Slow-update samples
| Setting | SearchQA | Spreadsheet | LiveMath |
|---------|:--------:|:-----------:|:--------:|
| 5 | 86.8 | 76.4 | 64.5 |
| 10 | 86.4 | 74.3 | **65.3** |
| 20 | **87.1** | **77.5** | 61.3 |
| 40 | 86.9 | 75.4 | 54.8 |
**Tabla 2** Análisis de hiperparámetros para el optimizador de texto. Cada panel cambia un factor escalar o de planificación con respecto a la configuración por defecto, a menos que se indique lo contrario. El panel (a) fija la división en una proporción de 4:1:5 para entrenamiento/selección/prueba; las filas de 1 ejemplo, 20%, 40% y 80% utilizan subconjuntos de la partición de entrenamiento, y la fila del 100% reutiliza la ejecución completada con la proporción de división 4:1:5. El panel (b) realiza un barrido del tamaño de minilote de reflexión $B_m$; el panel (c) realiza un barrido del tamaño de lote de ejecución (*rollout*) $B$.

Figura 3

<p align="center">
    <img src="imagenes/figura3.png" width="80%">
</p>

**Figura 3** Tendencias de rendimiento a través de los puntos de control (*checkpoints*) de las épocas en tres tareas de referencia (*benchmarks*): (a) SpreadsheetBench, (b) SearchQA y (c) LiveMath. Para cada punto de control, se reporta la puntuación de la ejecución de entrenamiento (*training rollout score*), la mejor puntuación de selección en el conjunto de validación y el rendimiento final en el conjunto de prueba no visto (*unseen test set*). Los resultados muestran cómo evoluciona la calidad de la habilidad durante la optimización y si el punto de control preferido por la selección de validación se alinea con el punto de control que genera la mejor generalización en el conjunto de prueba.

Tabla 3

| Component | Setting | SearchQA | SpreadsheetBench | LiveMath |
|-----------|---------|:--------:|:----------------:|:--------:|
| Learning-rate form | lr=4 (default) | **87.1** | **77.5** | **61.3** |
| | dynamic lr | 85.8 | 71.8 | 54.0 |
| | without lr | 84.6 | 75.7 | 57.3 |
| Rejected buffer | with rejected buffer | **87.1** | **77.5** | **61.3** |
| | without rejected buffer | 85.5 | 72.9 | 58.9 |
| Slow/meta update | meta skill and slow update | **87.1** | **77.5** | **61.3** |
| | without meta skill | 85.1 | 75.7 | 58.1 |
| | without meta skill and slow update | 86.3 | 55.0 | 59.7 |

**Tabla 3** Ablaciones de componentes para la forma de la tasa de aprendizaje, el búfer de rechazos y la actualización lenta/meta por épocas. Las filas azul claro marcan la configuración por defecto dentro de cada grupo de componentes; el grupo de la tasa de aprendizaje utiliza la configuración por defecto lr=4. Los valores en negrita marcan el mejor resultado medido dentro de ese grupo y benchmark. La fila sin búfer de rechazos (without-rejected-buffer) utiliza la configuración de ablación emparejada sin búfer.

La tabla 2, figura 3 y la tabla 3 evaluan las elecciones de diseño en el optimizador. Skillopt se aprovecha de las mejoras que implementa. En searchQA tiene una mejora limitado y , por ello es estable a traves de muchas configuraciones...

**evidencia y tamaños de lotes (paneles) a,b,c** 
El panel a muestra que los benchmarks procedimentales se nutren mejor del  entrenamiento (SpreadsheetBench y LiveMathematicianBench) pero SearchQA solo sube poco.

En b variar el tamaño del minilote  de reflexion de 1 a 32 mantiene searchQA 

En el panel c se ve algo parecido

Entonces la ganancias principales no son producto de un tamaño de lote de busqueda de instrucciones fragil, sino tener suficiente evidencia puntuada por actualizacion..para editar se necesita tener edicones acotadas , bufer de rechazo, actualizacicon meta/lenta.

**tasa de aprendizaje textual y programador** los paneles d y e hacen una comparacion entre aprendizaje textual acotado y una configuracion mas libre.Los presupuestos de edicion pequeño son competitivos en todo momento
#### (d) Learning rate
| Setting | SearchQA | Spreadsheet | LiveMath |
|---------|:--------:|:-----------:|:--------:|
| lr=1 | 85.5 | 77.5 | 62.1 |
| lr=2 | 86.7 | 77.5 | 60.5 |
| lr=4 | 86.5 | **78.2** | 56.5 |
| lr=8 | **87.0** | 73.6 | **66.9** |
| lr=16 | 86.8 | **78.2** | 65.3 |

#### (e) Learning-rate scheduler
| Setting | SearchQA | Spreadsheet | LiveMath |
|---------|:--------:|:-----------:|:--------:|
| constant | **87.3** | **80.7** | 62.1 |
| cosine | 87.1 | 77.5 | 61.3 |
| linear | 87.2 | 72.9 | **62.9** |

El panel e 