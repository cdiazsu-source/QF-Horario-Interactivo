# Horario interactivo 2027-1S · Química Farmacéutica (UNAL)

Horario semanal interactivo en una sola página (`index.html`, sin dependencias).

- Cuadrícula Lun–Sáb, 07:00–19:00, con bloques por asignatura; clic para ver código, créditos, profesores, salón y notas.
- Filtro por asignatura, indicador de "ahora / siguiente clase", vista de lista por día (automática en móvil).
- Bloques personales y notas guardados en el navegador (localStorage).
- Exportación a `.ics` (Google Calendar, Outlook, celular) con fechas del semestre configurables.
- Botón de imprimir (horizontal).
- Contador de horas por materia: horas del semestre, cursadas, faltantes y % de avance, descontando festivos de Colombia (opcional).
- **Editar, eliminar y agregar asignaturas** del horario que estás viendo (botón "+ Asignatura", o clic en una asignatura → Editar / Eliminar).
  En el horario oficial los cambios se pueden deshacer con "Restablecer oficial"; en un horario tentativo solo cambian ese horario.
- **Planificador de horarios tentativos:** agrega las materias que te interesan (código, créditos, color y uno o varios grupos con sus sesiones),
  márcalas como "Debe ir" o "Si cabe" y genera todas las combinaciones sin choques, ordenadas por menos días, menos horas muertas,
  salir temprano o entrar tarde (opcionalmente sin cruzar tus bloques personales). Cada opción muestra una mini cuadrícula y las horas
  por materia (h/semana y horas del semestre). Las opciones que guardes aparecen en el selector **Horario** para verlas, contarlas y exportarlas como el oficial.
- Clase teórica 2015690 (Grupo 1, Angela Patricia Rojas Rojas): martes y jueves 07:00–09:00; créditos por confirmar.
- UIFCE: lunes 09:00–11:00, viernes 07:00–09:00 y 13:00–19:00, sábados 07:00–13:00 (actividad sin créditos; suma horas, no créditos).

**Fechas 2027-1S provisionales:** 2027-02-15 a 2027-06-12. Cámbialas en el diálogo de exportación,
o de forma permanente en `index.html` (`PROVISIONAL_START` / `PROVISIONAL_END`) cuando se publique el calendario académico.

Datos tomados del SIA (2026-2S, grupo 1), asumiendo que se repiten en 2027-1S.

## Publicar con GitHub Pages

Settings → Pages → *Build and deployment*: Source = **Deploy from a branch**, Branch = **main**, carpeta **/ (root)** → Save.
En uno o dos minutos queda en `https://cdiazsu-source.github.io/QF-Horario-Interactivo/`.
