---
title: "Holocracia agéntica: ¿y si el conflicto fuera un mecanismo de evolución?"
description: "Una hipótesis: una organización de agentes podría mejorar no solo aprendiendo a ejecutar tareas, sino aprendiendo a organizarse."
date: 2026-12-13
seriesPart:
  title: "Organizaciones agénticas evolutivas"
  slug: evolutionary-agentic-organizations
  number: 1
  total: 4
topics: ["Systems & Organizations", "Software Engineering"]
tags: ["Holacracy", "Agentic Systems", "Systems Thinking", "Conway's Law", "Mechanism Design"]
lang: es
translationOf: agentic-holacracy
draft: false
---

Cuando pienso en la holocracia, me recuerda a esas ideas que parecen ideales sobre el papel, pero cuya aplicación práctica resulta mucho más complicada. Distribuir la autoridad, eliminar dependencias jerárquicas innecesarias y permitir que una organización se adapte a sus propias necesidades suena bien. Gestionarlo entre humanos es otra historia.

Pero ¿qué ocurriría si trasladáramos este modelo al mundo agéntico? ¿Y si algunas de sus dificultades fueran precisamente las que permitieran evolucionar al sistema?

No pretendo defender la holocracia como solución universal. Me interesa explorar una hipótesis: **una organización de agentes podría mejorar no solo aprendiendo a ejecutar tareas, sino aprendiendo a organizarse.**

## La ley de Conway: no podemos escapar de nuestras abstracciones

En 1968, Melvin Conway formuló lo que conocemos como [ley de Conway](https://www.fermatslibrary.com/s/how-do-committees-invent): los sistemas que diseñan las organizaciones tienden a reflejar sus estructuras de comunicación.

Una objeción habitual sería que estamos antropomorfizando los agentes al trasladarles modelos organizativos humanos. Pero ¿por qué debería ser eso necesariamente un problema?

La informática lleva décadas utilizando conceptos que podemos comprender: actores, mensajes, contratos, productores, consumidores, herencia o elecciones de líderes. No necesitamos que un sistema sea humano para que una abstracción humana resulte útil.

Además, los modelos agénticos se construyen sobre grandes cantidades de conocimiento humano. Es razonable utilizar ese conocimiento como punto de partida, aunque no como límite de diseño.

¿Representa realmente un sistema distribuido mejor una organización agéntica que un modelo organizativo humano? Creo que la pregunta plantea una falsa dicotomía. Un sistema distribuido describe cómo se coordina técnicamente la ejecución; la holocracia puede describir cómo se distribuye y modifica la autoridad. Son niveles de abstracción diferentes.

La ley de Conway tampoco demuestra que debamos replicar nuestras organizaciones. Nos advierte de que su estructura influye en lo que somos capaces de diseñar. Quizás una arquitectura agéntica sea una oportunidad para cuestionar esa estructura.

## Holocracia: distribuir autoridad, no eliminarla

La [holocracia](https://www.holacracy.org/constitution/5-0/) es un modelo de gobernanza basado en roles, propósitos, responsabilidades, dominios y círculos. No elimina toda jerarquía: sustituye parte de la autoridad personal por autoridad explícitamente asociada a roles.

Esta separación resulta especialmente interesante cuando un agente puede asumir varios roles, un rol puede ser desempeñado por diferentes agentes y la composición de una organización puede cambiar dinámicamente.

En lugar de crear un agente supervisor que decide cada paso, podríamos definir una constitución organizativa que establezca quién puede decidir qué, bajo qué condiciones y con qué límites.

Pero una constitución no garantiza una interpretación uniforme. El trabajo [Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657), publicado en NeurIPS 2025, identifica problemas de especificación, desalineación entre agentes y verificación de resultados. La gobernanza podría ayudar, pero no resuelve automáticamente estos problemas.

## La competencia por recursos: ¿problema o mecanismo de adaptación?

Imaginemos una organización de agentes de ingeniería de software. Producto quiere entregar valor, desarrollo quiere implementar funcionalidades, seguridad quiere reducir riesgos, calidad quiere evitar defectos y FinOps quiere reducir costes.

Todos pueden actuar correctamente dentro de sus responsabilidades y, sin embargo, perjudicar el resultado colectivo. Es el problema de la optimización local frente a la global.

En sistemas computacionales existen conceptos que ayudan a entender estas tensiones:

- **Resource contention (contención de recursos):** varios participantes compiten por capacidad limitada.
- **Starvation (inanición):** un participante queda indefinidamente privado de los recursos necesarios para progresar.
- **Noisy neighbor (vecino ruidoso):** el consumo de un participante degrada el servicio de otros.

Tradicionalmente intentamos controlar estos fenómenos. Pero no toda competencia es perjudicial. La asignación de recursos basada en mercados ya se estudiaba en sistemas multiagente hace décadas, como muestra [A Game-Theoretic Formulation of Multi-Agent Resource Allocation](https://cs.dartmouth.edu/dfk/research/bredin-game/index.html).

¿Qué pasaría si los agentes tuvieran que justificar el uso de tokens, capacidad computacional, tiempo o acceso a herramientas en función del valor que esperan aportar?

La escasez podría incentivar estrategias más eficientes, nuevas especializaciones, colaboraciones y propuestas de reorganización. No porque los agentes tengan un instinto de supervivencia, sino porque el sistema de asignación favorece determinadas estrategias.

La competencia no debería ser el objetivo. Debería ser uno de los mecanismos mediante los que la organización aprende a utilizar sus recursos.

## El riesgo: confundir supervivencia con valor

Aquí aparece la [ley de Goodhart](https://arxiv.org/abs/1803.04585): cuando convertimos una medida indirecta en un objetivo de optimización, podemos degradar su utilidad como indicador.

Supongamos que evaluamos cuatro agentes durante un mes:

| Agente | Resultado observado |
| --- | --- |
| Desarrollo | Implementa 50 funcionalidades. |
| Calidad | Detecta 30 defectos. |
| Seguridad | Previene una vulnerabilidad crítica. |
| Arquitectura | Evita una decisión que habría generado años de deuda técnica. |

¿A cuál asignamos más recursos?

El valor preventivo, las contribuciones compartidas y los resultados a largo plazo son difíciles de atribuir. Un agente puede mejorar su puntuación sin mejorar el sistema. En IA, este fenómeno está relacionado con el *specification gaming*, del que [DeepMind recoge ejemplos](https://deepmind.google/blog/specification-gaming-the-flip-side-of-ai-ingenuity/).

Existe además un bucle de retroalimentación peligroso: un agente recibe más recursos porque obtiene buenos resultados, y obtiene mejores resultados porque dispone de más recursos. Mientras tanto, otro puede quedar oculto sin haber tenido nunca una oportunidad comparable.

Por eso protegería las funciones críticas con presupuestos mínimos y reservaría capacidad para experimentar con alternativas. Es una aplicación del equilibrio entre **exploración y explotación**, estudiado por [James G. March](https://doi.org/10.1287/orsc.2.1.71) en el contexto del aprendizaje organizativo.

La selección natural no garantiza una mejora en la dirección que nosotros deseamos. Una organización agéntica tampoco debería confundir adaptación a sus incentivos con generación de valor.

## De la organización autónoma a la organización evolutiva

Propongo distinguir tres capacidades, no necesariamente etapas obligatorias de madurez:

| Modelo | Capacidad distintiva |
| --- | --- |
| Organización agéntica | Los agentes ejecutan tareas con autonomía. |
| Organización agéntica holocrática | La autoridad se distribuye por roles y la gobernanza puede adaptar sus responsabilidades. |
| Organización agéntica evolutiva | El sistema experimenta con cambios organizativos y conserva aquellos que mejoran sus resultados. |

El tercer modelo necesita algo más que agentes conversando: variación, evaluación, selección y conservación de cambios. Sin esos mecanismos, hablar de evolución sería solamente una metáfora.

Aquí convergen la holocracia, los sistemas distribuidos, la teoría de juegos, la cibernética, la computación evolutiva y el diseño de mecanismos (*mechanism design*). Este último se pregunta cómo diseñar reglas e incentivos para favorecer resultados colectivos deseados.

## ¿Cómo lo llevaría a la práctica?

No empezaría construyendo una empresa virtual llena de agentes que celebran reuniones. Empezaría con una arquitectura mínima:

- **Constitución:** objetivos globales, límites de autoridad y restricciones de seguridad.
- **Roles y círculos:** responsabilidades explícitas, interfaces y permisos acotados.
- **Asignación de recursos:** presupuestos dinámicos, mínimos garantizados para funciones críticas y capacidad de exploración.
- **Estado compartido:** decisiones, evidencias, dependencias y resultados observables.
- **Gobernanza adaptativa:** propuestas versionadas de modificación de roles, estrategias o estructura.
- **Evaluación independiente:** pruebas de regresión, métricas de resultados y mecanismos de reversión.

Separaría la capacidad de proponer un cambio de la de aprobarlo y ejecutarlo. Los agentes podrían experimentar dentro de límites preestablecidos, pero no ampliar unilateralmente sus permisos ni modificar sus propios criterios de éxito.

La analogía con Kubernetes sigue siendo útil: un estado deseado, políticas declarativas y bucles de reconciliación. La diferencia es que aquí también podríamos experimentar con la organización que intenta alcanzar ese estado, sin permitir que altere arbitrariamente el objetivo global.

Para validar la hipótesis compararía tres arquitecturas: una centralizada, una holocrática y una híbrida con gobernanza verificable. Utilizaría las mismas tareas, modelos y presupuestos, repetiría los experimentos y mediría calidad, coste, latencia, intervención humana, resiliencia y adaptación a cambios.

También incluiría escenarios donde competir no aporta valor. Si la coordinación descentralizada resulta más cara y no mejora los resultados, la hipótesis pierde fuerza. No hay razón para asumir que una estructura más compleja sea necesariamente mejor.

## ¿Quién define qué significa evolucionar a mejor?

En computación evolutiva, la función de aptitud o *fitness function* permite evaluar las soluciones candidatas. Trasladada a una organización agéntica, plantea una cuestión fundamental: ¿qué criterios determinan qué estructuras, estrategias y roles deben conservarse?

Probablemente no exista una única métrica capaz de representar el valor de toda una organización. Necesitaremos combinar objetivos, restricciones, evaluaciones independientes y diferentes horizontes temporales.

Quien define ese mecanismo de selección ejerce una forma de autoridad sobre el sistema. La jerarquía puede dejar de estar representada por personas o agentes superiores y pasar a estar codificada en las reglas, los presupuestos y los criterios de evaluación.

Quizás la verdadera oportunidad de la holocracia agéntica no sea conseguir que un modelo organizativo humano funcione por fin. Tampoco sustituirlo por una arquitectura distribuida convencional.

Quizás sea utilizar ambos como punto de partida para construir organizaciones capaces de cuestionar y mejorar su propia estructura.

**Hasta ahora hemos diseñado sistemas para alcanzar objetivos. ¿Y si el siguiente paso fuera diseñar sistemas capaces de aprender cómo organizarse para alcanzarlos?**

## Referencias y lecturas recomendadas

1. Melvin E. Conway (1968). [How Do Committees Invent?](https://www.fermatslibrary.com/s/how-do-committees-invent). *Datamation*. Fundamento de la ley de Conway.
2. HolacracyOne. [Holacracy Constitution, versión 5.0](https://www.holacracy.org/constitution/5-0/). Roles, círculos, autoridad y gobernanza.
3. Cemri et al. (2025). [Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657). NeurIPS 2025. Taxonomía de fallos multiagente.
4. Bredin et al. [A Game-Theoretic Formulation of Multi-Agent Resource Allocation](https://cs.dartmouth.edu/dfk/research/bredin-game/index.html). Asignación competitiva de recursos computacionales.
5. David Manheim y Scott Garrabrant (2018). [Categorizing Variants of Goodhart's Law](https://arxiv.org/abs/1803.04585). Riesgos de optimizar indicadores indirectos.
6. Google DeepMind (2020). [Specification gaming: the flip side of AI ingenuity](https://deepmind.google/blog/specification-gaming-the-flip-side-of-ai-ingenuity/). Ejemplos de desalineación entre especificación e intención.
7. James G. March (1991). [Exploration and Exploitation in Organizational Learning](https://doi.org/10.1287/orsc.2.1.71). *Organization Science*.
8. [Kubernetes: Controllers](https://kubernetes.io/docs/concepts/architecture/controller/). Bucles de control y reconciliación.
9. [Planificación de CPU: starvation](https://sercankulcu.github.io/files/os/notes/Chapter_05_CPU_Scheduling_Lecture_Notes.html). Conceptos de inanición y envejecimiento de prioridades.
10. [Premio Nobel de Economía 2007](https://www.nobelprize.org/prizes/economic-sciences/2007/summary/). Fundamentos del diseño de mecanismos.
