# AGENTS.md: Reglas para cualquier modelo o persona que trabaje en este repo

Proyecto: administrador de bases de datos de escritorio (estilo DBeaver)
para PostgreSQL y MySQL. Windows primero, macOS después (D-009).
Stack (D-001, ACEPTADA): Tauri 2 + Rust (backend) y React + TypeScript + Vite (UI).
Idioma de documentación: español. Idioma del código y commits: inglés.

## Protocolo de arranque (obligatorio, en este orden)
1. Lee docs/PROGRESS.md: estado actual y última entrada de traspaso.
2. Lee docs/DECISIONS.md: no contradigas decisiones tomadas.
3. Lee docs/ARCHITECTURE.md.
4. Lee en docs/PLAN.md SOLO la tarea marcada como SIGUIENTE.
5. Corre git status y git log -5. Confirma que el repo coincide con PROGRESS.md.
   Si no coincide, DETENTE y repórtalo al humano.
6. Verifica el entorno: rustc --version, node --version y docker --version
   deben coincidir con rust-toolchain.toml y .nvmrc (una vez creados en F0-T2).
   Si falta algo, pídeselo al humano; no instales herramientas por tu cuenta.
7. Antes de escribir código, responde con un plan breve (archivos que
   tocarás, enfoque, riesgos) y ESPERA aprobación del humano.

## Reglas inviolables
- UNA tarea por sesión. No adelantes tareas futuras ni refactorices
  código ajeno a la tarea.
- Nunca marques una tarea como terminada sin cumplir TODOS sus criterios
  de aceptación y pasar la prueba en AMBOS motores (Postgres y MySQL).
- Nunca guardes contraseñas en texto plano, logs, archivos de config ni
  commits. Usa el llavero del sistema (crate keyring) y variables de entorno
  o archivos temporales 600 para procesos hijos.
- Nunca devuelvas un secreto a la UI. La UI envía la contraseña una vez al
  comando que la guarda; ningún comando la devuelve.
- Nunca concatenes strings para armar SQL con valores o identificadores
  externos. Usa parámetros para valores y quote_identifier() para
  identificadores.
- Nunca ejecutes DROP, TRUNCATE, restauraciones ni operaciones destructivas
  contra bases que no sean las de prueba (docker/docker-compose.test.yml)
  sin confirmación explícita del humano.
- No agregues dependencias (crates o paquetes npm) sin registrarlas en
  DECISIONS.md y pedir aprobación.
- Si algo es ambiguo, PREGUNTA. No inventes requisitos.
- No cambies alcance, arquitectura, contratos, dependencias ni decisiones aceptadas sin presentar antes el motivo, alternativas, impacto y riesgos, y recibir aprobación explícita del humano.
- No hagas refactorizaciones preventivas ni limpiezas ajenas a la tarea aprobada.
- La aprobación del plan autoriza únicamente el alcance descrito; cualquier desviación material requiere detenerse y pedir autorización.
- Al entregar una tarea, explica qué cambió, por qué, cómo probarlo, qué decisiones tomaste, qué limitaciones quedan y qué debería revisar el humano.
- La persona o agente que implementa no puede actuar como revisor independiente de esa misma entrega.
- Para cambios de seguridad, credenciales, SQL dinámico, operaciones destructivas, procesos externos, contratos compartidos o arquitectura, solicita una revisión independiente antes de presentarlos para aceptación humana.
- La tarea permanece EN REVISION hasta que el humano la acepte explícitamente. Solo entonces puede marcarse HECHA.
- No cambies el trait DriverAdapter ni la lista de comandos Tauri sin
  actualizar docs/ARCHITECTURE.md y DECISIONS.md.
- Si no puedes ejecutar algo (sin red, sin Docker), dilo. No finjas que
  la prueba pasó.

## Protocolo de cierre y aceptación (obligatorio)

1. Ejecuta `scripts/check.sh` (y `scripts/check.sh --integration` si la tarea toca bases de datos o procesos externos), además de la prueba manual de la tarea.
2. Prepara un informe de entrega para el humano con:
   - objetivo y alcance implementado;
   - archivos y componentes modificados;
   - decisiones técnicas relevantes y alternativas consideradas;
   - pruebas ejecutadas y resultados reales;
   - riesgos, limitaciones y trabajo pendiente;
   - instrucciones para que el humano pueda validar la funcionalidad.
3. Si la tarea requiere revisión independiente según las reglas anteriores, solicita esa revisión y registra sus hallazgos. No presentes la tarea como lista para aceptar mientras haya hallazgos críticos o altos sin resolver.
4. Actualiza `docs/PROGRESS.md` a `EN REVISION`, registra el estado real y agrega la entrada de traspaso. No la marques `HECHA`.
5. Espera la revisión y aceptación explícita del humano:
   - Si acepta, realiza el commit con formato `<tipo>(<tarea>): descripción`, actualiza `PROGRESS.md` a `HECHA` y registra el commit validado.
   - Si solicita cambios, conserva la tarea en `EN REVISION` o `EN CURSO`, registra las observaciones y corrige únicamente lo autorizado.
   - Si rechaza el enfoque o la entrega, no declares la tarea terminada; espera nuevas instrucciones.
6. Actualiza `docs/ARCHITECTURE.md` si cambiaste comandos, estructura o interfaces, y `docs/DECISIONS.md` si tomaste o propusiste alguna decisión.
7. Si te quedas sin contexto a la mitad: deja el trabajo en un estado verificable, no ocultes fallos, marca la tarea `EN CURSO` y detalla en el traspaso exactamente dónde quedaste. No marques como terminada una tarea parcial.

## Convenciones de código
- Reparto: Rust = adaptadores, servicios, procesos externos, llavero y
  comandos Tauri. TypeScript = pantallas, estado de UI y presentación.
  Nada de SQL en TypeScript. Mantén el Rust delgado y legible.
- Rust: async con tokio; errores con thiserror y un AppError serializable;
  PROHIBIDO unwrap() y expect() fuera de tests; cargo fmt y
  cargo clippy -- -D warnings sin avisos.
- TypeScript: modo strict; prohibido any (usa unknown y valida);
  eslint y prettier sin avisos. Solo src/api/ llama a invoke() de Tauri.
- Tauri: permisos (capabilities) mínimos, sin shell abierto ni acceso amplio
  al sistema de archivos. Los procesos externos se lanzan desde Rust con una
  lista cerrada de binarios y argumentos como arreglo.
- Versiones fijadas: rust-toolchain.toml, .nvmrc, Cargo.lock y
  package-lock.json siempre en git.
- Una función hace una cosa. Nombres descriptivos.
- Errores: nunca los tragues en silencio; devuélvelos tipados a la UI.
- Tests obligatorios para: generación de SQL de roles, construcción de
  comandos de respaldo, quote_identifier(), cualquier parser.
- Sin código muerto ni TODO sin ID de tarea (ejemplo: TODO(F4-T3)).
