---
title: "Holocracia agéntica — ¿Quién controla la función de aptitud?"
description: "Si una organización puede cambiar su propia estructura, alguien sigue decidiendo qué cuenta como mejora."
date: 2026-12-13
seriesPart:
  title: "Organizaciones agénticas evolutivas"
  slug: evolutionary-agentic-organizations
  number: 3
  total: 4
topics: ["Systems & Organizations", "Software Engineering"]
tags: ["Holacracy", "Agentic Systems", "Systems Thinking", "Conway's Law", "Mechanism Design"]
lang: es
translationOf: agentic-holacracy-who-controls-the-fitness-function
draft: false
---

Si una organización puede cambiar su propia estructura, alguien sigue decidiendo qué cuenta como mejora. Puede que la jerarquía ya no se vea en un organigrama, pero sigue codificada en el mecanismo de selección.

## El mercado de los argumentos persuasivos

Imaginemos dos agentes que compiten por un presupuesto de tokens mayor. Uno tiene una estrategia realmente útil. El otro simplemente describe mejor los beneficios esperados de la suya. Si un LLM juzga sus propuestas escritas, el segundo puede ganar sin haber entregado nunca nada.

Es una forma de *cheap talk*: una afirmación no es informativa solo porque suene convincente. El [diseño de mecanismos](https://www.nobelprize.org/prizes/economic-sciences/2007/summary/) clásico suele estudiar participantes estratégicos con información privada; no deberíamos suponer que los agentes LLM tienen esas preferencias. Aquí, el análogo pertinente es una regla de asignación que opera sobre evidencias inciertas, disponibles localmente, y sobre afirmaciones generadas.

Una propuesta debería comprar la oportunidad de ejecutar un experimento, no el derecho a consumir recursos de forma permanente. El coste del experimento se carga a un presupuesto organizativo acotado. La asignación depende de resultados verificados, no de la seguridad retórica.

## El peligro de premiar a los ganadores del pasado

Vincular la asignación futura al éxito pasado crea retroalimentación. Pero la retroalimentación puede amplificar la suerte. Una estrategia que funciona bien en sus primeros intentos puede recibir más oportunidades de mejorar, mientras una alternativa mejor desaparece antes de haberse probado lo suficiente.

Esto se parece al efecto Mateo y al dilema entre [exploración y explotación](https://doi.org/10.1287/orsc.2.1.71). Un asignador inspirado en los [problemas de bandidos](https://tor-lattimore.com/downloads/book/book.pdf) podría reservar un pequeño presupuesto de exploración y repartir el resto según estimaciones del valor marginal que tengan en cuenta la incertidumbre. Es un diseño propuesto, no la afirmación de que un algoritmo estándar de bandidos estacionarios resuelva la evolución organizativa. Los roles interactúan, las cargas de trabajo cambian y las recompensas pueden llegar con retraso.

Las funciones críticas, como la seguridad, conservan una capacidad mínima garantizada, sea cual sea su productividad medida a corto plazo. Evitar la inanición es una restricción de gobernanza, no una recompensa.

## Un contrato de aptitud concreto

Separaría la elegibilidad de la preferencia. Primero, un candidato debe cumplir restricciones estrictas: acceso autorizado, controles obligatorios, techos de presupuesto, integridad de los registros y requisitos mínimos de calidad de las tareas. Ningún ahorro de tiempo compensa incumplirlas.

Entre las configuraciones elegibles, un objetivo escalar ilustrativo podría ser:

```text
U = 0.50 * quality + 0.20 * delivery + 0.15 * efficiency
    + 0.15 * resilience
```

Las cuatro puntuaciones se normalizan a [0,1] con rúbricas congeladas. La calidad (*quality*) sale de comprobaciones ocultas de las tareas; la entrega (*delivery*), del cumplimiento de plazos; la eficiencia (*efficiency*), del coste total de ejecución, gobernanza y evaluación; la resiliencia (*resilience*), de los resultados de la inyección de fallos. Estos pesos son un ejemplo, no valores por defecto justificados empíricamente. El responsable también debería examinar cada dimensión por separado y rechazar regresiones inaceptables, en lugar de fiarse ciegamente de un agregado.

Para ensayos emparejados de candidato y línea base, estimar la distribución de `U(candidate) - U(baseline)`. Adoptar solo cuando un límite de confianza registrado de antemano supere un umbral de mejora significativo y la evidencia de seguridad cumpla el estándar acordado por separado. Los experimentos no concluyentes no autorizan el despliegue.

## ¿Quién es responsable de qué?

| Autoridad | Responsabilidad |
|---|---|
| Responsable constitucional humano | Define el propósito, las restricciones de ejecución inmutables y los riesgos aceptables |
| Responsable humano del dominio | Aprueba las definiciones de métricas, los pesos y los cambios en políticas protegidas |
| Servicio de evaluación independiente | Custodia las pruebas reservadas, calcula las métricas y publica las evidencias |
| Servicio de asignación | Aplica las reglas de asignación aprobadas y los presupuestos mínimos |
| Agentes | Proponen hipótesis y ejecutan el trabajo autorizado |

Los agentes no deben poder modificar su propio sistema de puntuación, seleccionar solo casos de prueba favorables ni darse acceso a evaluaciones ocultas. Incluso los resultados del evaluador necesitan procedencia y trazabilidad para auditarlos. El humano puede cambiar la constitución mediante un proceso aparte y revisado; es inmutable para los agentes, no inmutable para siempre.

## Asignar el mérito no es una clasificación

Una mejora pertenece inicialmente a la configuración probada, no necesariamente al agente que la propuso. Pueden contribuir varios roles, y la ejecución estocástica puede producir mejoras aparentes sin ningún efecto causal.

Usar tareas emparejadas, ejecuciones repetidas, orden de ejecución aleatorio y ablaciones cuando sea viable. Informar de la incertidumbre a nivel de tarea. Las estimaciones de contribución individual son secundarias y no deberían tratarse como mérito causal exacto cuando las interacciones son inseparables. Cargar también el coste de la evaluación a la organización.

La [ley de Goodhart](https://arxiv.org/abs/1803.04585) y el [*specification gaming*](https://deepmind.google/blog/specification-gaming-the-flip-side-of-ai-ingenuity/) nos recuerdan que un indicador indirecto puede convertirse en objetivo. Las comprobaciones ocultas y los evaluadores independientes reducen las oportunidades de hacer trampa, pero no las eliminan. Los humanos deben revisar periódicamente si los objetivos medidos siguen representando el propósito previsto.

El objetivo no es crear agentes con deseo de sobrevivir. Es preservar una diversidad útil mientras se seleccionan configuraciones organizativas con evidencia creíble de beneficio.

**La autoridad no desaparece cuando la codificamos en una función de aptitud. Se convierte en una responsabilidad de diseño.**

## Referencias y lecturas recomendadas

- [Manheim y Garrabrant, Categorizing Variants of Goodhart's Law](https://arxiv.org/abs/1803.04585).
- [Google DeepMind, Specification gaming](https://deepmind.google/blog/specification-gaming-the-flip-side-of-ai-ingenuity/).
- [March, Exploration and Exploitation in Organizational Learning](https://doi.org/10.1287/orsc.2.1.71).
- [Lattimore y Szepesvári, Bandit Algorithms](https://tor-lattimore.com/downloads/book/book.pdf).
- [Premio Nobel de Economía 2007 — Diseño de mecanismos](https://www.nobelprize.org/prizes/economic-sciences/2007/summary/).
