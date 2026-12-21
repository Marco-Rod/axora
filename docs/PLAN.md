# Plan

Cada tarea tiene un ID. **Se ejecutan en orden.** Una tarea no empieza hasta que la anterior está en estado HECHA en `PROGRESS.md`.

**Regla de aprobación:** antes de implementar, el agente presenta un plan breve con archivos previstos, enfoque, alternativas relevantes, riesgos y pruebas. El humano debe aprobarlo explícitamente. Si durante la implementación aparece una necesidad fuera del alcance aprobado, el agente se detiene y consulta.

**Entrega explicada:** toda tarea presentada para revisión incluye un resumen comprensible para el humano, decisiones tomadas, pruebas con resultados, limitaciones y pasos de validación manual. No basta con indicar que el código está terminado.

**Definición de HECHA (aplica a todas las tareas):**

1. Cumple todos sus criterios de aceptación.
2. Probada en Postgres y MySQL (cuando aplique).
3. `scripts/check.sh` pasa.
4. Commit realizado.
5. `PROGRESS.md` y `DECISIONS.md` actualizados.
6. El humano revisó y aceptó explícitamente la entrega.
7. Si la tarea requiere revisión independiente, esta se completó y sus hallazgos críticos/altos fueron resueltos.

### Fase 0: Fundaciones

- **F0-T1 Repositorio.** Crear repo git, `.gitignore`, la estructura de carpetas de ARCHITECTURE y los archivos de este paquete en su lugar. *Aceptación:* commit inicial hecho; D-001 (Tauri) figura como ACEPTADA en `DECISIONS.md`.
- **F0-T2 Esqueleto de la app y entorno (Windows).** El humano instala Rust (`rustup`, toolchain MSVC), Node LTS y Visual Studio Build Tools (carga de trabajo "Desarrollo para el escritorio con C++") y verifica que WebView2 Runtime esté presente. El agente fija versiones en `rust-toolchain.toml` y `.nvmrc` y crea el proyecto Tauri 2 con React, TypeScript y Vite. *Aceptación:* `npm run tauri dev` abre una ventana en Windows; `npm run tauri build` genera un instalador de desarrollo (MSI o NSIS); la estructura real coincide con `ARCHITECTURE.md`; la línea base de consumo queda registrada en `PROGRESS.md` (D-010).
- **F0-T3 Entorno de pruebas.** `docker/docker-compose.test.yml` con Postgres 16 y MySQL 8, con seeds de datos falsos (varias tablas, llaves foráneas, índices, un usuario sin privilegios). En Windows requiere Docker Desktop con WSL2 (lo instala el humano). *Aceptación:* un comando levanta y otro destruye ambos; los seeds se cargan solos.
- **F0-T4 Calidad.** `rustfmt`, `clippy`, ESLint, Prettier, Vitest y `scripts/check.sh` (con la opción `--integration`). *Aceptación:* `check.sh` corre en Git Bash (Windows) y pasa con un test de ejemplo en Rust y otro en TypeScript.
- **F0-T5 Utilidades base.** `quote_identifier()` por motor, logger sin secretos y `AppError` serializable. *Aceptación:* pruebas unitarias con casos hostiles (comillas, espacios, mayúsculas, unicode).
- **F0-T6 Puente IPC de ejemplo.** Un comando `ping` que la UI llama a través de `src/api/` y que Rust responde, registrado en la tabla de comandos de `ARCHITECTURE.md`. *Aceptación:* la UI muestra la respuesta; existe una prueba en cada lado; queda establecido el patrón que seguirán todos los comandos.

### Fase 1: Conexiones

- **F1-T1 Trait `DriverAdapter`** y esqueletos de ambos adaptadores (`tokio-postgres` y `mysql_async`). *Aceptación:* compila; los métodos aún devuelven `AppError::NotImplemented`.
- **F1-T2 Perfiles de conexión.** Crear, editar, borrar y listar perfiles (host, puerto, usuario, base, SSL). Se guardan sin contraseña. *Aceptación:* los perfiles persisten al reiniciar.
- **F1-T3 Llavero.** Guardar y leer contraseñas con el crate `keyring` (Credential Manager de Windows). *Aceptación:* la contraseña no aparece en ningún archivo ni log (verificar con búsqueda) y ningún comando Tauri la devuelve a la UI.
- **F1-T4 Probar conexión.** Botón que conecta y muestra versión del servidor o error legible. *Aceptación:* funciona en ambos motores; errores de credenciales, host y puerto se distinguen; SSL se resuelve según D-008.

### Fase 2: Explorador de esquema

- **F2-T1 Listar bases y esquemas.**
- **F2-T2 Listar tablas y vistas.**
- **F2-T3 Describir tabla:** columnas (tipo, nulabilidad, default, PK), índices, llaves foráneas.
- **F2-T4 Árbol de navegación en la UI** con carga perezosa. *Aceptación general de la fase:* contra los seeds, el árbol muestra exactamente lo esperado en ambos motores; una base con 1000 tablas no congela la UI.

### Fase 3: Editor SQL

- **F3-T1 Editor** con CodeMirror 6, resaltado de sintaxis y atajo para ejecutar.
- **F3-T2 Ejecución y resultados paginados** con TanStack Table virtualizada. *Aceptación:* una consulta de 1 millón de filas no agota la memoria y la UI sigue fluida.
- **F3-T3 Cancelar consulta y timeout configurable** (cancel token en Postgres, `KILL QUERY` en MySQL).
- **F3-T4 Errores legibles, historial de consultas y múltiples pestañas.**
- **F3-T5 Aviso de UPDATE o DELETE sin WHERE.**

### Fase 4: Respaldos

- **F4-T1 Localizador de binarios** (pg\_dump, mysqldump, etc.) con ajuste manual, búsqueda en las rutas de instalación de Windows y verificación de versión. Se lanzan desde Rust con una lista cerrada de binarios.
- **F4-T2 Respaldo de Postgres:** formato custom y plain, solo esquema o esquema con datos. *Aceptación:* el archivo generado se restaura correctamente con pg\_restore en una base nueva (prueba automatizada).
- **F4-T3 Respaldo de MySQL** con las banderas definidas en ARCHITECTURE. *Aceptación:* igual que F4-T2.
- **F4-T4 UI de respaldos:** progreso, cancelación, errores y ubicación del archivo. *Aceptación:* contraseñas ausentes de la lista de procesos (`ps aux`) y de los logs.

### Fase 5: Crear base y restaurar

- **F5-T1 Crear base de datos** con encoding y collation (Postgres) o charset y collation (MySQL) y valores por defecto razonables.
- **F5-T2 Restaurar respaldo** sobre una base vacía recién creada. *Aceptación:* round-trip completo (respaldar, crear, restaurar, comparar conteo de filas por tabla) en ambos motores.
- **F5-T3 Restaurar sobre base con datos** con confirmación reforzada.
- **F5-T4 Flujo combinado** en la UI: crear base más restaurar en un asistente.

### Fase 6: Usuarios y roles

- **F6-T1 Listar roles/usuarios** y sus atributos.
- **F6-T2 Crear y eliminar** (modelo de Postgres: roles con LOGIN; MySQL: usuario@host). *Aceptación:* SQL generado cubierto por pruebas unitarias, incluidos nombres con caracteres especiales.
- **F6-T3 Permisos:** otorgar y revocar por base, esquema y tabla. Vista de privilegios actuales.
- **F6-T4 Cambiar contraseña y expiración.** *Aceptación:* un usuario creado desde la app puede conectarse con los permisos asignados y solo con esos.

### Fase 7: Pulido y distribución

- **F7-T1 Autocompletado** de tablas y columnas en CodeMirror 6.
- **F7-T2 Edición de datos en la tabla** (solo con llave primaria; transacción y confirmación).
- **F7-T3 Instalador de Windows (MSI o NSIS de Tauri) con firma Authenticode** (requiere certificado de firma de código, a cargo del humano).
- **F7-T4 Medición final de RAM** en reposo y con un resultado grande, comparada con la línea base de F0-T2 y registrada en `PROGRESS.md`; manual de usuario breve y revisión de seguridad completa.

### Fase 8: macOS

- **F8-T1 Keychain de macOS** a través de `keyring`, sin cambiar la interfaz del servicio. Nota: con compilaciones sin firmar, el llavero vuelve a pedir permiso tras cada recompilación; no es un bug.
- **F8-T2 Rutas y binarios** de respaldo en macOS (Homebrew, versiones keg-only) y archivos temporales con permisos 600.
- **F8-T3 Empaquetado `.app` firmado y notarizado y pruebas completas** (cuenta de Apple Developer a cargo del humano), incluida la UI sobre WKWebView, que es un motor distinto de WebView2.

---
