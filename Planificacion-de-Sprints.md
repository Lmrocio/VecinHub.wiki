# Planificación de Sprints

Nos organizamos en seis sprints de una semana. Esta página recoge la propuesta del 19 de noviembre de 2026; aún debemos acordar el alcance y consultarlo con el profesorado. Cada viernes decidiremos y podremos modificar el reparto y los objetivos previstos.

## Calendario y objetivos

| Sprint | Fechas | Objetivo | Trabajo / entregables previstos | Estimación |
| --- | --- | --- | --- | ---: |
| **1** | 9–13 nov. 2026 | Establecer la base técnica y la arquitectura inicial. | Rocío comenzó la arquitectura de la información y los wireframes en Figma; no completamos el objetivo técnico inicial. | No verificada |
| **2** | 16–20 nov. 2026 | Revisar el alcance y decidir la integración del backend existente. | Decisiones de alcance visibles; revisión de las PR #40 y #41 o bloqueos documentados; backlog y dependencias actualizados. | 6 h-persona |
| **3** | 23–27 nov. 2026 | Preparar cliente, API, datos de prueba, diseño y automatización inicial. | Cliente React y navegación mínima arrancables; API conectada a datos ficticios; dos comunidades aisladas; revisión de wireframes; comprobaciones CI/CD iniciales. | 18 h-persona |
| **4** | 30 nov.–4 dic. 2026 | Implementar acceso y autorización básicos. | Modelo de usuario y credenciales revisado; inicio y cierre de sesión; control de rol y comunidad en servidor; formulario de acceso integrado; pruebas de acceso válido, inválido y cruzado. | 16 h-persona |
| **5** | 7–11 dic. 2026 | Completar el recorrido esencial de incidencias. | Modelo y API de incidencias; alta, listado y detalle en la interfaz; cambio de estado autorizado por presidencia; rechazo de cambios no permitidos. | 16 h-persona |
| **6** | 14–18 dic. 2026 | Integrar, probar, publicar y documentar el prototipo. | Pruebas de permisos, validaciones y recorrido; correcciones y accesibilidad básica; configuración CI/CD y despliegue HTTPS; URL pública; documentación de uso e instalación y demostración local alternativa. | 19 h-persona |

Las estimaciones de los Sprints 2–6 son previsiones y no horas reales. El Sprint 1 se conserva como antecedente para que el historial sea transparente; no se presenta como un entregable completado.

## Trabajo transversal

Durante los Sprints 2–6 se reserva trabajo para:

- revisiones cruzadas de pull requests y coordinación (**P16**, 5 h-persona);
- documentación académica y mantenimiento de la Wiki (**P19**, 8 h-persona).

La propuesta estima **88 horas-persona restantes**, incluidas esas 13 horas transversales. Con 8 horas de reserva serían 96, sin contar horas ya trabajadas, frente a las 72 originales con reserva incluida. Necesitamos revisar capacidad, alcance y plazo con el profesorado.

## Dependencias y criterios de seguimiento

1. El cliente, la API y los datos de prueba deben arrancar antes de cerrar el acceso y la autorización.
2. La sesión y la autorización deben estar disponibles antes de implementar el recorrido de incidencias.
3. El recorrido de incidencias debe estar integrado antes de ejecutar la batería final de permisos y preparar el despliegue.
4. Cada Sprint Planning confirma las tareas del ciclo, su prioridad, estimación, responsable y criterio de aceptación.
5. Cada Sprint Review registra qué se terminó, qué quedó pendiente, qué evidencia se puede reproducir y qué cambia en el siguiente sprint.

## Alcance aplazado

Proponemos dejar fuera del núcleo el registro público, la creación de comunidades desde la interfaz, las invitaciones y códigos QR, las fotografías, la mensajería, las consultas, las votaciones y las notificaciones. Los avisos quedan como opción secundaria. Se retomarán solo si hay capacidad y si se confirma que no ponen en riesgo el recorrido esencial, las pruebas, el despliegue y la documentación obligatoria.

## Evidencias esperadas

Para cada sprint se conservarán en GitHub Projects, los issues, las pull requests y `docs/seguimiento/`:

- objetivo y tareas comprometidas;
- estimaciones y horas reales de Toggl Track;
- decisiones, bloqueos y cambios de alcance;
- resultado demostrable y criterios de aceptación;
- retrospectiva y acción concreta para el siguiente ciclo.
