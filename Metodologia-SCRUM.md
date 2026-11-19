# Metodología SCRUM

Nos organizamos en seis sprints semanales. Planificamos juntos el trabajo según nuestra disponibilidad y revisamos cada viernes lo conseguido, los bloqueos y lo que podemos asumir a continuación.

## Roles y planificación

Alternamos las funciones de Product Owner y Scrum Master según la [rotación prevista](Roles-del-equipo). Ambos participamos como developers. El Product Owner propone prioridades y el Scrum Master ayuda a organizar las reuniones y a resolver bloqueos; decidimos juntos el objetivo y las tareas de cada sprint.

En el Sprint Planning revisamos el backlog, las dependencias y nuestra disponibilidad. Dividimos las tareas, acordamos estimaciones y responsables y anotamos cómo comprobaremos cada resultado. Podemos comparar nuestras estimaciones con Planning Poker. Registramos el tiempo real en Toggl Track y lo contrastamos con lo previsto.

## Flujo del tablero

Usaremos estos estados en GitHub Projects; aún tenemos que comprobar la configuración actual del tablero:

1. **Backlog:** recogemos las tareas pendientes de priorizar o planificar.
2. **To Do:** colocamos las tareas seleccionadas para el sprint y listas para empezar.
3. **In Progress:** trabajamos en la tarea y anotamos los bloqueos.
4. **In Review:** abrimos una pull request y pedimos revisión a la otra persona.
5. **Done:** después de revisar, aprobar, integrar y comprobar el resultado, actualizamos la issue y enlazamos la evidencia.

Trabajamos en ramas desde `develop`. La otra persona revisa y aprueba cada pull request y después la integra. Reservamos `main` para versiones estables.

## Daily Scrum

Planteamos una puesta en común breve cada día de trabajo, en persona o mediante un mensaje. Comentamos qué hemos hecho, qué haremos y dónde necesitamos ayuda. Si aparece un bloqueo, lo anotamos en la issue y acordamos el siguiente paso.

## Sprint Review y retrospectiva

Los viernes revisamos el objetivo y mostramos lo que podamos comprobar. Distinguimos el trabajo terminado del pendiente o bloqueado y recogemos las decisiones en el [seguimiento](https://github.com/Lmrocio/VecinHub/tree/feature/39-correcciones-a-la-versi%C3%B3n-actual-de-la-documentaci%C3%B3n/docs/seguimiento).

Después hablamos de qué mantener, qué cambiar y qué acción probar en el siguiente sprint. Volvemos a ordenar el backlog y decidimos juntos quién hace qué, con libertad para modificar el reparto.

## Herramientas

- **GitHub Projects:** tareas, estados, prioridades, sprints y estimaciones.
- **Issues y pull requests:** descripción, avances, decisiones, revisiones y evidencias.
- **Toggl Track:** registro del tiempo real por tarea.
- **Wiki y seguimiento semanal:** planificación, reuniones y resultados.
