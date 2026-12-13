---
title: "Holocracia agéntica — Cuando la evolución se vuelve inestabilidad"
description: "Adaptarse no es automáticamente mejorar: un sistema que se reorganiza ante cada desviación puede pasar más tiempo respondiendo al ruido que haciendo trabajo útil."
date: 2026-12-13
seriesPart:
  title: "Organizaciones agénticas evolutivas"
  slug: evolutionary-agentic-organizations
  number: 4
  total: 4
topics: ["Systems & Organizations", "Software Engineering"]
tags: ["Holacracy", "Agentic Systems", "Systems Thinking", "Conway's Law", "Mechanism Design"]
lang: es
translationOf: agentic-holacracy-when-evolution-becomes-instability
draft: false
---

Una organización capaz de cambiarse a sí misma parece más resiliente que una que no puede. Pero adaptarse no es automáticamente mejorar. Un sistema que se reorganiza cada vez que observa una desviación puede pasar más tiempo respondiendo al ruido que haciendo trabajo útil.

## Cuando la solución de ayer se convierte en el problema de hoy

Imaginemos una organización de CI que observa un aumento de los defectos que se escapan. Crea un nuevo rol de QA y asigna más recursos a la validación. La entrega se ralentiza. La siguiente evaluación reasigna recursos a Desarrollo y la validación se debilita. Los defectos vuelven a aumentar.

Cada decisión puede ser razonable a nivel local. Juntas, crean una oscilación. El problema no es la falta de inteligencia; es un sistema de retroalimentación que reacciona a señales retrasadas y ruidosas sin tener en cuenta las consecuencias de sus intervenciones anteriores.

La [teoría de control](https://fbsbook.org/) ofrece un conjunto útil de abstracciones. La histéresis introduce umbrales distintos para entrar en un estado y para salir de él. El amortiguamiento reduce la magnitud de las reacciones. La separación de escalas temporales evita que la adaptación lenta interfiera con la ejecución rápida. Son analogías de ingeniería y herramientas de diseño, no una demostración matemática de estabilidad para organizaciones de LLM.

## Tres bucles, tres tipos de autoridad

| Bucle | Cadencia de ejemplo | Autoridad |
|---|---|---|
| Ejecución | Por tarea | Decisiones locales del rol dentro de la política |
| Adaptación | Tras un lote de evidencias | Experimentos acotados sobre roles y flujos de trabajo |
| Constitución | Revisión humana o evento excepcional | Objetivos, invariantes, riesgo y contratos de evaluación |

La cadencia de ejemplo depende de la carga de trabajo y no es una recomendación universal. La propiedad esencial es que las desviaciones operativas ordinarias no reescriban de inmediato las reglas de funcionamiento.

## Diseñar la inercia organizativa

Exigiría una ventana mínima de evidencias antes de cambiar un rol, un periodo de enfriamiento tras la adopción, un límite de experimentos simultáneos y un tope a la cantidad de presupuesto discrecional que puede moverse en cada intervalo de adaptación. Los cambios llevan identificadores de versión y dependencias, para poder detectar experimentos que interactúan entre sí.

Por ejemplo, consideremos una regla de adopción ilustrativa: el límite inferior de confianza de la mejora de utilidad debe superar el 5 %; tras la adopción, una reversión normal requiere evidencia de una degradación superior al 2 %. Las unidades, las líneas base y los umbrales deben especificarse de antemano; estas cifras son solo ejemplos de diseño. Una violación de seguridad, en cambio, se salta el periodo de enfriamiento y provoca una contención o una reversión inmediatas.

Esto da a la organización cierto grado de inercia. La inercia no es necesariamente ineficiencia: permite que las consecuencias de las decisiones se puedan observar antes de tomar otras nuevas.

## La gobernanza también consume recursos

Un gestor de tensiones, un revisor y un evaluador consumen tokens, tiempo y llamadas a herramientas. Sus resultados pueden ser erróneos, contradictorios o vulnerables a la inyección. Más gobernanza amplía la superficie expuesta a fallos de coordinación.

Definir un presupuesto de gobernanza, por ejemplo el 10 % del presupuesto total del lote de tareas en un experimento inicial. Contar la recogida de evidencias, la negociación, la compilación de políticas y la evaluación independiente. Limitar las rondas de propuestas, deduplicar tensiones y dejar que los asuntos sin resolver caduquen o se escalen. Reservar aparte la capacidad de emergencia. Si se agota el presupuesto, conservar la última configuración estable autorizada en lugar de relajar las restricciones en silencio.

Medir el trabajo útil total, el coste por tarea aceptada, la latencia de las decisiones, los cambios de rol por intervalo, las reversiones de políticas, las tensiones sin resolver y el tiempo que se tarda en recuperarse tras una perturbación. Una tasa de cambio baja no es un éxito en sí misma: puede indicar que se están ignorando tensiones útiles.

## Cuándo no usar la holocracia

Un orquestador centralizado es una opción por defecto atractiva para tareas estables y secuenciales, con información disponible globalmente y criterios de éxito claros. También puede ser preferible cuando cada decisión necesita la misma aprobación, cuando hay demasiado pocas observaciones para evaluar cambios organizativos, o cuando los errores son irreversibles y no es posible experimentar con seguridad.

La gobernanza distribuida es una hipótesis que merece la pena probar cuando la información y la autoridad están repartidas de forma significativa, los conflictos se repiten, los requisitos cambian y los cambios pueden evaluarse y revertirse. Incluso entonces, si una arquitectura descentralizada fija ofrece los mismos beneficios con menor coste, la gobernanza adaptativa no se ha justificado.

La comparación relevante no es entre una organización adaptativa inteligente y un orquestador deliberadamente simplista. Es entre alternativas sólidas bajo las mismas restricciones.

**El objetivo no es construir una organización que pueda cambiarse a sí misma. Es construir una que sepa determinar cuándo cambiar es mejor que quedarse como está.**

## Referencias y lecturas recomendadas

- [Åström y Murray, Feedback Systems](https://fbsbook.org/) — retroalimentación, dinámica y estabilidad.
- [Kubernetes Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) — las ventanas de estabilización como analogía concreta de ingeniería.
- [Cemri et al., Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657).
- [March, Exploration and Exploitation in Organizational Learning](https://doi.org/10.1287/orsc.2.1.71).
