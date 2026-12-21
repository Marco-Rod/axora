# Decisiones

Estados: PROPUESTA, ACEPTADA, REEMPLAZADA. Solo el humano acepta.
Formato: ID, fecha, contexto, decisión, consecuencias.

## D-001 Stack tecnológico: ACEPTADA (humano, 27 nov 2026)
Decisión: Tauri 2 + Rust (backend) y React + TypeScript + Vite (UI).
Motivo: estabilidad, ligereza y poco consumo de RAM; Windows y macOS con
el mismo código (orden de plataformas en D-009).
Piezas: tokio-postgres, mysql_async, keyring, CodeMirror 6, TanStack Table,
cargo test y Vitest.
Descartado: sqlx (pensado para consultas conocidas de antemano; aquí se
ejecuta SQL arbitrario con tipos dinámicos), Electron (más RAM y tamaño) y
Python + PySide6 (más fácil de revisar para el humano, pero menos ligero y
con empaquetado más trabajoso en Mac).
Consecuencia: el humano revisa Rust, por eso el Rust se mantiene delgado
(ver AGENTS.md, Convenciones de código).

## D-002 Respaldos mediante binarios oficiales: ACEPTADA
Se usan pg_dump, pg_restore, mysqldump y clientes oficiales como procesos
externos. No se reimplementa el formato de respaldo.

## D-003 Roles y permisos vía SQL generado: ACEPTADA
No hay lógica propia de permisos. Se generan sentencias GRANT, REVOKE y
CREATE ROLE/USER mediante el adaptador, con pruebas unitarias.

## D-004 Secretos solo en el llavero del sistema: ACEPTADA

## D-005 Pruebas siempre contra Docker aislado: ACEPTADA

## D-006 Tipos compartidos entre Rust y TypeScript: PROPUESTA
Opciones: (A) generar los tipos TS desde Rust con specta o ts-rs, para que
el IPC no se desincronice; (B) mantenerlos a mano en src/api/.
Recomendación: A. Decidir en F0-T6.

## D-007 Representación de resultados en Postgres: PROPUESTA
Para el SQL libre del editor, usar el protocolo de consulta simple (valores
en texto), porque los tipos son arbitrarios y no se conocen de antemano.
Consultas parametrizadas solo para catálogos y operaciones internas.
Decidir en F3-T2.

## D-008 TLS: PROPUESTA
Opciones: (A) rustls, sin depender de OpenSSL del sistema y con empaquetado
más simple; (B) native-tls. Recomendación: A. Decidir en F1-T4.

## D-009 Plataforma principal: Windows primero: ACEPTADA (humano, 18 dic 2026)
Contexto: el plan original era macOS primero y Windows en la Fase 8. El
humano tiene acceso nativo a ambas plataformas y prefiere empezar por Windows.
Decisión: Windows 10/11 x64 es la plataforma principal de desarrollo y de la
primera versión distribuible. macOS pasa a la Fase 8.
Alternativas consideradas: (A) mantener macOS primero; (B) desarrollar ambas
desde el inicio con CI en las dos plataformas y dejar solo la distribución
al final. Se eligió Windows primero; la opción B queda como mejora posible
(ver Consecuencias).
Consecuencias:
- Entorno: toolchain de Rust MSVC (x86_64-pc-windows-msvc), Visual Studio
  Build Tools y WebView2 Runtime. Docker Desktop con WSL2 para las pruebas
  de integración. scripts/check.sh se ejecuta con Git Bash.
- Llavero: Credential Manager de Windows (crate keyring) desde F1-T3.
- Binarios de respaldo: rutas de los instaladores oficiales de Windows
  (C:\Program Files\PostgreSQL\<N>\bin, C:\Program Files\MySQL\MySQL Server <N>\bin).
- Archivos temporales con secretos: en Windows se protegen con ACL del
  usuario actual; la creación vive en una sola función de infra/ para que
  macOS (permisos 600) no obligue a tocar los servicios.
- La UI se construye sobre WebView2 (Chromium). WebKit (macOS) es más
  estricto y sus diferencias aparecerán hasta la Fase 8. Para reducir ese
  riesgo se recomienda agregar CI con un runner de macOS desde F0-T4
  (pendiente de aprobación del humano).
- Distribución: instalador MSI o NSIS de Tauri con firma Authenticode
  (certificado a cargo del humano) en F7-T3; la notarización de Apple pasa
  a la Fase 8.

## D-010 Medición de consumo desde el inicio: PROPUESTA
Contexto: la ligereza es una prioridad del proyecto, pero el plan medía la
RAM hasta F7-T4, cuando ya es difícil saber qué tarea causó un aumento.
Decisión propuesta: registrar en PROGRESS.md una línea base en F0-T2 (RAM en
reposo de la app vacía, sumando todos los procesos de la app y de WebView2,
y tamaño del instalador) y volver a medir al cerrar cada tarea que agregue
pantallas, dependencias o servicios. Cualquier aumento mayor al umbral
acordado se justifica en la entrega.
Pendiente: el humano fija el umbral después de ver la línea base.
