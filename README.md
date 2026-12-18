# bitacoras_SamidPlata

# Bitácora de Misiones – Preparación para Etapa Productiva

> Registro consolidado de evidencias, aprendizajes, reflexiones y compromisos construidos durante los talleres realizados entre el **4 y el 15 de diciembre de 2026**.

| Misión | Fecha | Eje temático | Commit |
| :--- | :--- | :--- | :--- |
| #1 – Código Limpio | 4 de diciembre | Ética y valores | Commit #1 |
| #2 – Tech Lead por un día | 7 de diciembre | Liderazgo | Commit #2 |
| #3 – Daily y Retrospectiva | 9 de diciembre | Trabajo en equipo | Commit #3 |
| #4 – Traducir Código a Personas | 10 de diciembre | Comunicación eficaz | Commit #4 |
| #5 – Debugging de la Vida Real | 11 de diciembre | Resolución de problemas | Commit #5 |
| #6 – Emociones en Juego | 14 de diciembre | Inteligencia emocional | Commit #6 |
| #7 – Cambio de Requerimientos / Mi Versión Profesional | 15 de diciembre | Adaptabilidad – Release 1.0 | Commit #7 y #8 |

---

## Misión #1 – Código Limpio | 4 de diciembre (Ética y valores)

```bash
git commit -m 'Commit #1 - Commit Ético: Honestidad en pruebas y respeto por la propiedad del código'
```

* **¿Qué aprendí?**  
  Que la ética en tecnología se demuestra en las tareas diarias que nadie está mirando: no ocultar fallos en las pruebas, no copiar código sin entenderlo ni atribuirme trabajo que no es mío. Un sistema confiable empieza por un desarrollador íntegro.
* **¿Cómo lo apliqué?**  
  Revisé mis hábitos al usar librerías externas, ejemplos de documentación y herramientas de apoyo, identificando dónde debo mejorar en trazabilidad y validación antes de dar una tarea por terminada.
* **¿A qué me comprometo?**  
  A ser transparente sobre el estado real de mis entregables y a no subir nunca cambios que sepa que no están probados o que no respeten las reglas del repositorio.

**Dos compromisos éticos verificables:**
1. **Reportar fallos y limitaciones sin maquillar resultados:**  
   *Qué haré:* Cuando una funcionalidad o prueba no pase al 100%, lo reportaré de forma explícita antes del cierre del sprint o de la entrega, detallando el caso que falla y qué falta para corregirlo.  
   *Situación:* Durante revisiones de código (*Pull Requests*), pruebas de integración o dailies.  
   *Cómo se comprueba:* Revisando los mensajes de los PRs, issues abiertos y reportes de estado en el tablero del equipo.
2. **Respeto a licencias y autoría de terceros:**  
   *Qué haré:* Cada vez que integre una librería, script o fragmento de código externo, revisaré su licencia y dejaré constancia de la fuente en la documentación o en los comentarios correspondientes.  
   *Situación:* Al implementar utilidades, consumir paquetes o resolver errores apoyándome en documentación pública.  
   *Cómo se comprueba:* Mediante la revisión del historial de commits, archivo de dependencias y `README.md` del proyecto.

---

## Misión #2 – Tech Lead por un día | 7 de diciembre (Liderazgo)

```bash
git commit -m 'Commit #2 - Liderar sin tener un cargo: Desbloqueo técnico y coordinación en equipo'
```

* **¿Qué aprendí?**  
  Que liderar no es dar órdenes ni ser el que más sabe de un tema; es ayudar a que el grupo no se quede estancado cuando aparece un problema o una decisión pendiente.
* **¿Cómo lo apliqué?**  
  En la dinámica ayudé a aterrizar ideas en pasos concretos, procurando que todos tuvieran claro qué se estaba resolviendo y cuál era el siguiente movimiento.
* **¿A qué me comprometo?**  
  A tomar la iniciativa para proponer soluciones y coordinar esfuerzos cuando detecte desorden o bloqueos, manteniendo siempre el respeto por el rol de los demás.

**Situación, acción y tipo de liderazgo:**
* **Situación:** En la etapa productiva, el equipo debe conectar el frontend con un servicio o API nueva, pero nadie se ha puesto de acuerdo en el formato de los datos ni en qué casos de error se van a manejar, lo que está frenando a todos.
* **Qué haría:** Propondría una reunión corta de 10 minutos para definir un contrato básico de endpoints y respuestas JSON, escribiría los acuerdos en un documento compartido (o en el issue del repositorio) y consultaría con cada compañero si ese esquema le funciona para empezar a avanzar en paralelo sin esperar al otro.
* **Tipo de liderazgo:** **Liderazgo colaborativo y pragmático**, enfocado en generar acuerdos claros, destrabar el flujo de trabajo y facilitar la autonomía de cada integrante.

---

## Misión #3 – Daily y Retrospectiva | 9 de diciembre (Trabajo en equipo)

```bash
git commit -m 'Commit #3 - Coevaluación y trabajo en equipo: Participación, escucha activa y mejora colectiva'
```

* **¿Qué aprendí?**  
  Que una *Daily* efectiva no es un reporte para quedar bien, sino una herramienta rápida para pedir ayuda a tiempo; y que en la *Retrospectiva* lo importante es corregir el proceso, no buscar culpables.
* **¿Cómo lo apliqué?**  
  Cumplí mi rol en la sesión respetando el turno de palabra, escuchando los bloqueos de los demás y proponiendo ajustes realistas para mejorar la coordinación del equipo.
* **¿A qué me comprometo?**  
  A comunicar mis impedimentos desde el primer momento en que se presenten y a dar retroalimentación siempre enfocada en los hechos y en cómo mejorar.

**Coevaluación y reflexión desde mi rol:**
* **¿Qué aporté al equipo?**  
  Aporté disposición para resolver pendientes, enfoque en mantener el ritmo de las actividades y respeto por las ideas de mis compañeros, buscando siempre acuerdos prácticos para cumplir la meta común.
* **¿Qué debo mejorar para contribuir mejor al trabajo colectivo?**  
  Necesito mejorar en participar más activamente cuando no estoy totalmente seguro de una idea, en lugar de quedarme callado hasta tenerla perfecta, y en hacer seguimiento más cercano a las tareas que dependen de otra persona.

---

## Misión #4 – Traducir Código a Personas | 10 de diciembre (Comunicación eficaz)

```bash
git commit -m 'Commit #4 - Mi comunicación profesional: Claridad con usuarios y precisión con el equipo'
```

* **¿Qué aprendí?**  
  Que explicar tecnología en lenguaje sencillo no es restarle valor técnico a mi trabajo, sino hacerlo útil para quien toma decisiones o utiliza el producto.
* **¿Cómo lo apliqué?**  
  Practiqué explicar fallos y soluciones evitando palabras excesivamente técnicas, enfocándome primero en qué ocurrió, cómo afecta al usuario y cuánto tomará resolverlo.
* **¿A qué me comprometo?**  
  A adaptar siempre mi explicación a la persona que tengo enfrente y a confirmar que ambos entendimos lo mismo antes de dar por cerrada una conversación.

**Qué cambiaré y acciones concretas:**
* **Con clientes o usuarios no técnicos:**  
  *Cambio:* Dejaré de explicar el error desde el código o el servidor y lo explicaré desde el impacto real y la solución.  
  *Acción concreta:* Escribir siempre un cierre breve con: **qué pasó en palabras simples, qué estamos haciendo y cuándo habrá actualización**.
* **Con compañeros de trabajo:**  
  *Cambio:* Evitaré mensajes incompletos o sin contexto cuando pida revisión o ayuda.  
  *Acción concreta:* Cada vez que reporte un bug o solicite apoyo en un PR, adjuntaré los pasos para reproducirlo, el mensaje de error exacto y qué intenté antes de preguntar.

---

## Misión #5 – Debugging de la Vida Real | 11 de diciembre (Resolución de problemas)

```bash
git commit -m 'Commit #5 - Resolver para avanzar: Pensamiento lógico y diagnóstico colaborativo'
```

* **¿Qué aprendí?**  
  Que cuando se trabaja bajo presión es muy fácil cambiar varias cosas a la vez y perder el rastro de qué causó o arregló el problema. Ir paso a paso en equipo ahorra mucho tiempo.
* **¿Cómo lo apliqué?**  
  Durante el taller analicé los casos propuestos junto con mi equipo, contrastando opiniones y descartando hipótesis con argumentos antes de elegir la solución.
* **¿A qué me comprometo?**  
  A no adivinar ni aplicar parches temporales sin entender la causa raíz, y a compartir lo que ya probé cuando escale un problema.

**Respuestas clave:**
* **¿Qué aprendí?**  
  Aprendí que dividir un problema grande en partes verificables y escuchar distintos puntos de vista permite encontrar la causa real mucho más rápido que trabajar aislado.
* **¿Cómo lo aplicaré?**  
  En mi etapa productiva, ante cualquier error o cuello de botella, primero delimitaré qué se espera que ocurra versus qué está pasando realmente, revisaré logs o evidencias, probaré una hipótesis a la vez y documentaré la solución final para que el equipo no vuelva a perder tiempo si el fallo se repite.

---

## Misión #6 – Emociones en Juego: Siente, Decide y Actúa | 14 de diciembre (Inteligencia emocional)

```bash
git commit -m 'Commit #6 - Reconozco y gestiono mis emociones: Manejo de la frustración ante bloqueos'
```

* **¿Qué aprendí?**  
  Que la frustración ante un error que no sale o un cambio de última hora es normal, pero actuar desde el desespero solo empeora las decisiones y el ambiente con el equipo.
* **¿Cómo lo apliqué?**  
  Identifiqué qué situaciones durante la dinámica me generan más estrés o impaciencia y cómo eso se refleja en mi forma de responder.
* **¿A qué me comprometo?**  
  A reconocer cuándo estoy bloqueado emocionalmente o saturado y tomar un respiro corto antes de seguir intentando a la fuerza o contestar a un compañero.

**Reflexión y compromiso emocional:**
* **Situación, emoción o comportamiento identificado:** Identifiqué la impaciencia y el bloqueo que siento cuando una tarea no avanza como planeaba o cuando aparece un error repetitivo justo antes de entregar.
* **Cuando me enfrento a una situación difícil, normalmente…** insisto varias veces sobre el mismo camino intentando resolverlo rápido por mi cuenta.
* **Mi reacción habitual es…** frustrarme en silencio, perder claridad para pensar en alternativas y cerrarme un poco a pedir ayuda.
* **Una acción concreta que puedo implementar para gestionar mejor mis emociones es…** aplicar la regla de parar 5 minutos cuando lleve más de 20 o 30 minutos atascado en lo mismo: despejar la mente, resumir el problema en dos líneas y pedir una segunda opinión con calma.

---

## Misión #7 – Cambio de Requerimientos / Mi Versión Profesional | 15 de diciembre (Adaptabilidad – Release 1.0)

```bash
git commit -m 'Commit #7 - Mi aprendizaje continuo: Dominar Docker, APIs REST y pruebas en 3 meses'
```

* **¿Qué aprendí?**  
  Que en la industria del software ninguna tecnología ni requerimiento es definitivo; la ventaja real está en saber aprender rápido y ajustarse sin perder el foco en el objetivo.
* **¿Cómo lo apliqué?**  
  Recibí los cambios del taller con disposición para reorganizar el plan inicial y definí una meta realista y medible para los próximos meses.
* **¿A qué me comprometo?**  
  A mantener una rutina semanal de práctica autónoma enfocada en construir proyectos reales y no solo ver tutoriales.

**Plan de aprendizaje a 3 meses:**
* **En los próximos tres meses aprenderé…** a crear y desplegar APIs REST más robustas usando contenedores con **Docker** y buenas prácticas de validación y pruebas automatizadas.
* **Cómo lo haré (acciones concretas):**
  1. Estudiar y practicar 4 horas a la semana usando la documentación oficial.
  2. Contenerizar al menos dos proyectos propios en GitHub con `Dockerfile` y `docker-compose`.
  3. Escribir pruebas básicas para cada endpoint principal antes de hacer merge a la rama principal.
  4. Revisar cada fin de mes qué aprendí y qué debo ajustar en mi plan.

---

```bash
git commit -m 'Commit #8 - Mi versión profesional: Integración de habilidades blandas para la etapa productiva'
```

* **¿Qué aprendí?**  
  Que en un proceso de selección y en el trabajo diario no solo evalúan si sabes programar, sino cómo actúas cuando no sabes algo, cómo tratas a tu equipo y qué tan confiable eres bajo cambios y presión.
* **¿Cómo lo apliqué?**  
  En la simulación de selección laboral integré las siete habilidades trabajadas, cuidando responder con honestidad, estructura y actitud abierta a la retroalimentación.
* **¿A qué me comprometo?**  
  A entrar a mi etapa productiva con humildad para aprender de quienes tienen más experiencia, responsabilidad con mis entregas y disposición constante para sumar al equipo.

**Reflexión final:**
* **Desempeño y aprendizajes identificados:** Pude notar un avance claro en cómo comunico mis ideas, cómo manejo los imprevistos y cómo me apoyo en el equipo en lugar de trabajar de forma aislada.
* **Aporte a mi etapa productiva:** La combinación de ética, liderazgo sin cargo, trabajo en equipo, comunicación clara, resolución estructurada de problemas, gestión emocional y adaptabilidad me dará bases sólidas para integrarme rápido a un entorno real, aportar soluciones confiables y crecer como profesional desde el primer día.
