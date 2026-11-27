# Arquitectura

## Objetivo
App de escritorio para administrar PostgreSQL y MySQL: conectar, explorar
esquema, ejecutar SQL, respaldar/restaurar, crear bases y gestionar
roles/usuarios. Prioridades: estabilidad, ligereza y poco consumo de RAM.

## Stack (D-001, ACEPTADA)
- Shell: Tauri 2 (usa el WebView del sistema, no empaqueta Chromium).
- Backend: Rust. Drivers: tokio-postgres y mysql_async. Llavero: crate keyring.
- UI: React + TypeScript + Vite. Editor SQL: CodeMirror 6.
  Tabla de resultados: TanStack Table con virtualización.
- Pruebas: cargo test, Vitest y contenedores Docker para integración.

## Fuera de alcance (por ahora)
Otros motores (SQLite, MariaDB como objetivo propio, Oracle, etc.),
diagramas ER, edición visual de esquemas, sincronización en la nube,
multiusuario, conexiones por SSH tunnel (candidato a fase futura).

## Capas
1. UI (React/TS): pantallas y estado de presentación. No conoce SQL ni
   drivers. Solo src/api/ puede llamar a invoke() de Tauri.
2. Comandos Tauri (commands/): capa IPC delgada. Validan entrada y delegan.
   Sin lógica de negocio.
3. Servicios (services/): lógica de aplicación (ConnectionService,
   SchemaService, QueryService, BackupService, RoleService). Hablan SOLO
   con adaptadores e infraestructura.
4. Adaptadores (adapters/): una implementación por motor del trait
   DriverAdapter. Aquí vive todo el SQL específico de cada motor.
5. Infraestructura (infra/): llavero, almacenamiento de perfiles,
   ejecución de procesos externos, logging.

Regla de dependencia: UI -> Comandos -> Servicios -> Adaptadores -> Infra.
Nunca al revés. Nunca saltarse una capa.

## Interfaz común (Rust; es el contrato, cambiarla requiere DECISIONS.md)

#[async_trait]
pub trait DriverAdapter: Send + Sync {
    fn engine(&self) -> Engine;                      // Postgres | MySql
    async fn test_connection(&self, p: &Profile, s: &Secret) -> Result<ServerInfo, AppError>;
    async fn list_databases(&self) -> Result<Vec<Database>, AppError>;
    async fn list_schemas(&self, db: &str) -> Result<Vec<Schema>, AppError>;
        // MySQL: devuelve un solo schema = la base
    async fn list_tables(&self, db: &str, schema: &str) -> Result<Vec<Table>, AppError>;
    async fn describe_table(&self, db: &str, schema: &str, table: &str)
        -> Result<TableDetail, AppError>;       // columnas, índices, llaves foráneas
    async fn run_query(&self, sql: &str, params: &[Param], opts: PageOpts)
        -> Result<ResultPage, AppError>;         // limit, offset, timeout
    async fn cancel_query(&self, query_id: QueryId) -> Result<(), AppError>;
    fn quote_identifier(&self, name: &str) -> String;
    async fn list_roles(&self) -> Result<Vec<Role>, AppError>;
    fn build_create_role_sql(&self, spec: &RoleSpec) -> Result<BuiltSql, AppError>;
    fn build_grant_sql(&self, spec: &GrantSpec) -> Result<BuiltSql, AppError>;
    fn build_create_database_sql(&self, spec: &DbSpec) -> Result<BuiltSql, AppError>;
}

Las diferencias entre motores se resuelven DENTRO del adaptador y se
exponen con tipos comunes. Si algo no existe en un motor, el adaptador
devuelve AppError::NotSupported, nunca un fallo silencioso.

Valores de celda hacia la UI: enum CellValue { Null, Bool, Int, Float,
Text, Json, Bytes(truncado) }. Un tipo desconocido se muestra como texto.
Ver D-007 (representación de resultados en Postgres).

Cancelación: Postgres con el cancel token de tokio-postgres; MySQL con
KILL QUERY desde una segunda conexión.

## Estructura de carpetas
/src                       UI React + TypeScript
  /api                     wrappers tipados de invoke() (único punto de contacto)
  /features                connections, explorer, editor, backups, roles
  /components, /state
/src-tauri
  /src/commands            capa IPC delgada
  /src/services
  /src/adapters            mod.rs (trait), postgres/, mysql/
  /src/infra               keychain, processes, storage, logger
  /src/error.rs            AppError serializable
  /tests                   integración (requieren Docker)
  /capabilities            permisos de Tauri (mínimos)
/docker                    docker-compose.test.yml y seeds
/scripts                   check.sh
/docs                      estos documentos

## Registro de comandos Tauri (mantener actualizado)
| Comando | Capa que llama | Qué hace | Tarea |
|---|---|---|---|
| (vacío) | | | |

## Seguridad
- Contraseñas: solo llavero del sistema (Keychain en macOS; Credential
  Manager en Windows después). Los perfiles guardan una referencia, nunca
  el secreto. Ningún comando devuelve un secreto a la UI.
- Tauri: CSP estricta en tauri.conf.json, sin contenido remoto,
  capabilities mínimas, sin shell abierto.
- Procesos externos (pg_dump, mysqldump, psql, mysql): argumentos como
  arreglo, nunca como string de shell, y solo binarios de una lista cerrada.
  Contraseña por variable de entorno (PGPASSWORD) o archivo temporal con
  permisos 600 que se borra al terminar (MySQL: --defaults-extra-file).
  Jamás en la línea de comandos.
- Logs: nunca incluyen contraseñas ni contenido de filas. Truncar SQL largo.
- Identificadores siempre por quote_identifier(). Valores siempre por
  parámetros.
- Operaciones destructivas piden confirmación en la UI escribiendo el
  nombre del objeto.
- Avisar cuando una sentencia UPDATE o DELETE no tenga WHERE.

## Respaldos y restauración
- Postgres: pg_dump (formatos custom -Fc y plain), pg_restore, psql.
- MySQL: mysqldump (--single-transaction, --routines, --triggers), mysql.
- Localizar binarios: ajuste manual del usuario > PATH > rutas de Homebrew
  (/opt/homebrew/bin, /usr/local/bin, versiones keg-only de postgresql@N).
- Verificar compatibilidad de versión cliente/servidor y avisar.
- Todo proceso: progreso por salida estándar, cancelable, con código de
  salida y stderr capturados y mostrados.
- Restaurar nunca sobre una base con datos sin confirmación explícita.

## Resultados grandes
Paginar siempre (LIMIT/OFFSET o cursores). Tabla virtualizada en la UI.
Nunca cargar un resultado completo en memoria sin tope configurable.
Los resultados viajan por IPC en páginas; nunca un millón de filas de golpe.

## Pruebas
- Unitarias (cargo test, Vitest): lo que no toca red ni disco.
- Integración (cargo test --features integration): contra los contenedores
  de /docker (Postgres 16 y MySQL 8, datos falsos, destruibles).
  Toda funcionalidad se prueba en AMBOS motores.
- scripts/check.sh corre: cargo fmt --check, cargo clippy -D warnings,
  cargo test, tsc --noEmit, eslint y vitest.
  scripts/check.sh --integration agrega las pruebas con Docker.
  Debe pasar antes de cada commit; --integration antes de marcar HECHA
  cualquier tarea que toque bases de datos o procesos externos.
