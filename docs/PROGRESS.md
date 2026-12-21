# Progreso

## Estado global
Fase actual: F0
Tarea SIGUIENTE: F0-T1 (EN REVISION); después F0-T2
Último commit validado: (ninguno)
Bloqueos: ninguno
Decisiones cerradas: D-001 (Tauri), D-002 a D-005 y D-009 (Windows primero)
Decisiones propuestas pendientes: D-006 (en F0-T6), D-007 (en F3-T2), D-008 (en F1-T4), D-010 (medición de consumo; umbral tras F0-T2)

## Tabla de tareas
Estados permitidos: PENDIENTE, EN CURSO, EN REVISION, HECHA, BLOQUEADA. `EN REVISION` significa que el agente terminó su implementación y pruebas, pero falta aceptación humana.

| Tarea | Estado | Commit | Notas |
|---|---|---|---|
| F0-T1 | EN REVISION | | Rama chore/f0-t1-repo; falta aceptación del humano |
| F0-T2 | PENDIENTE | | |
| F0-T3 | PENDIENTE | | |
| F0-T4 | PENDIENTE | | |
| F0-T5 | PENDIENTE | | |
| F0-T6 | PENDIENTE | | |
| F1-T1 | PENDIENTE | | |
| F1-T2 | PENDIENTE | | |
| F1-T3 | PENDIENTE | | |
| F1-T4 | PENDIENTE | | |
| F2-T1 | PENDIENTE | | |
| F2-T2 | PENDIENTE | | |
| F2-T3 | PENDIENTE | | |
| F2-T4 | PENDIENTE | | |
| F3-T1 | PENDIENTE | | |
| F3-T2 | PENDIENTE | | |
| F3-T3 | PENDIENTE | | |
| F3-T4 | PENDIENTE | | |
| F3-T5 | PENDIENTE | | |
| F4-T1 | PENDIENTE | | |
| F4-T2 | PENDIENTE | | |
| F4-T3 | PENDIENTE | | |
| F4-T4 | PENDIENTE | | |
| F5-T1 | PENDIENTE | | |
| F5-T2 | PENDIENTE | | |
| F5-T3 | PENDIENTE | | |
| F5-T4 | PENDIENTE | | |
| F6-T1 | PENDIENTE | | |
| F6-T2 | PENDIENTE | | |
| F6-T3 | PENDIENTE | | |
| F6-T4 | PENDIENTE | | |
| F7-T1 | PENDIENTE | | |
| F7-T2 | PENDIENTE | | |
| F7-T3 | PENDIENTE | | |
| F7-T4 | PENDIENTE | | |
| F8-T1 | PENDIENTE | | |
| F8-T2 | PENDIENTE | | |
| F8-T3 | PENDIENTE | | |

## Mediciones de consumo (línea base en F0-T2, D-010; medición final en F7-T4)
Plataforma de medición: Windows (D-009)
Umbral de aumento por tarea: (lo fija el humano tras la línea base)
RAM en reposo: (sin medir)
RAM con resultado grande: (sin medir)
Tamaño del instalador: (sin medir)

## Problemas conocidos
(ninguno)

## Bitácora de traspaso (la más reciente arriba)

### 21 dic 2026, Claude (Opus 5.5)
Tarea trabajada: F0-T1 Repositorio.
Estado al terminar: EN REVISION (rama chore/f0-t1-repo, construida sobre
docs/windows-first).
Qué se hizo (archivos principales): .gitignore; .gitattributes (LF en el
repo, scripts .sh siempre LF para Git Bash; añadido aprobado por el humano);
estructura de carpetas de ARCHITECTURE.md con .gitkeep en src/, src-tauri/,
docker/ y scripts/; título de PLAN.md; una fila por tarea en esta tabla.
Qué falta exactamente: aceptación del humano; después, commit validado y
F0-T1 a HECHA.
Cómo probar lo hecho: git ls-files (ver carpetas y .gitkeep); comprobar que
D-001 figura como ACEPTADA en DECISIONS.md; git check-ignore -v target/x
node_modules/x .env (deben salir ignorados) y Cargo.lock (no debe salir).
Problemas o sorpresas: scripts/check.sh aún no existe (llega en F0-T4), así
que no se pudo ejecutar; no hay código que probar en esta tarea.
Decisiones nuevas o propuestas (ver DECISIONS.md): ninguna.
Recomendación para la siguiente sesión: F0-T2. Si create-tauri-app se niega
a generar sobre src/ y src-tauri/ porque ya existen, generarlo en una carpeta
temporal fuera del repo y mover los archivos encima, conservando las carpetas
y los .gitkeep que sigan haciendo falta.

### 21 dic 2026, Claude (Opus 5.5)
Tarea trabajada: cambio de documentación, no es una tarea de PLAN.md.
Estado al terminar: rama docs/windows-first, pendiente de revisión del humano.
Qué se hizo: D-009 (Windows primero, aceptada por el humano en conversación
el 18 dic) y D-010 (medición desde F0-T2, propuesta). Se actualizaron
AGENTS.md, ARCHITECTURE.md (plataformas, llavero, binarios, temporales,
pruebas), PLAN.md (F0-T2, F0-T3, F0-T4, F1-T3, F4-T1, F7-T3, F7-T4 y
Fase 8 ahora es macOS) y esta página.
Qué falta exactamente: que el humano revise y haga merge; fijar el umbral de
D-010 tras F0-T2; decidir si se agrega CI con runner de macOS desde F0-T4.
Cómo probar lo hecho: revisar el diff de la rama.
Problemas o sorpresas: F0-T1 sigue PENDIENTE aunque el commit inicial existe
(faltan .gitignore y la estructura de carpetas).
Decisiones nuevas o propuestas: D-009 (ACEPTADA), D-010 (PROPUESTA).
Recomendación para la siguiente sesión: completar F0-T1.

### Plantilla de entrada
Fecha y modelo/persona:
Tarea trabajada:
Estado al terminar:
Qué se hizo (archivos principales):
Qué falta exactamente:
Cómo probar lo hecho (comandos):
Problemas o sorpresas:
Decisiones nuevas o propuestas (ver DECISIONS.md):
Recomendación para la siguiente sesión:
