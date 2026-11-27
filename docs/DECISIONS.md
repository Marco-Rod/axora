# Decisiones

Estados: PROPUESTA, ACEPTADA, REEMPLAZADA. Solo el humano acepta.
Formato: ID, fecha, contexto, decisión, consecuencias.

## D-001 Stack tecnológico: ACEPTADA (humano, 27 nov 2026)
Decisión: Tauri 2 + Rust (backend) y React + TypeScript + Vite (UI).
Motivo: estabilidad, ligereza y poco consumo de RAM; Windows después con
el mismo código.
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
