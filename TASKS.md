# TASKS — DevPorts

> **Fuente de verdad de ejecución.** Contexto y reglas para sesiones nuevas: [`CLAUDE.md`](CLAUDE.md).
> Evidencia de lo completado: [`ARCHIVES.md`](ARCHIVES.md). Especificación: [`docs/`](docs/) (orden en `docs/LEEME.md`).
> Ante cualquier contradicción manda [`docs/DECISIONES.md`](docs/DECISIONES.md).

**Estado:** núcleo, CLI y panel construidos (fases 1 y 2); pendientes G1/G2 y los flujos identificados en la auditoría de UI/UX del 2026-10-17.
**Rama de trabajo:** `dev` (nunca `main`). Sin remoto hasta que David lo ordene.

## Cómo retomar en frío (cualquier modelo o sesión)
1. Lee `CLAUDE.md` y este archivo. Toma la **primera tarea sin marcar cuyas dependencias estén completas**.
2. Lee los docs que cita la tarea (columna *Lee*). No reabras decisiones ya cerradas (`docs/DECISIONES.md`). Las marcas **[C]** no se cambian sin preguntar a David; **[D]/[P]** se pueden ajustar si lo dejas escrito en un ADR.
3. `git branch --show-current` → debe decir `dev`. `git status` y `git log --oneline | head -15`.
4. Trabaja la tarea completa (código + pruebas + docs), verifica, commitea con `/commit-flow`.
5. Marca `[x]`, mueve la evidencia a `ARCHIVES.md`, actualiza `SNAPSHOT.md`. Si algo se descubre, añade tarea o nota aquí (nunca `TODO` suelto en el código).
6. **Puertas (G0..G4) son humanas**: al llegar a una, detente y pide a David el criterio; no avances.

## Definition of Done (toda tarea)
- Criterios «Hecho cuando» cumplidos y pruebas citadas en verde.
- `cargo fmt --all --check` · `cargo clippy --workspace --all-targets -- -D warnings` · `cargo test --workspace` (desde que exista el workspace); desde T2.1 además `npm run typecheck && npm run lint && npm run format:check && npm test`.
- Cero `unwrap/expect/panic!/indexing` crudo en producción; `unsafe` solo en `platform::macos` (ADR-025); el núcleo no crea procesos.
- Docs afectados actualizados en el mismo commit o en uno `docs(...)` contiguo. CHANGELOG si es `feat/fix/perf`.
- Commits según `/commit-flow`: una línea, inglés, `type(scope): subject`, sin trailers ni menciones a Claude/AI. Archivos nombrados uno a uno; `git diff --cached --stat` antes de cada commit.

## Siguiente paso
**Siguiente trabajo de corrección:** UXR-1 a UXR-6 y UXR-7.1 completados; UXR-7.2 completado (validación real con casos que escriben), según el [plan de UI/UX](docs/audits/2026-10-17-ui-ux-plan.md). La [auditoría](docs/audits/2026-10-17-ui-ux.md) registra 14 hallazgos; la [entrevista](docs/audits/2026-10-17-ui-ux-decisiones.md) cierra D1–D14 y ADR-028–035. UXR-3.1 añade contratos de revisión, conflictos tipados y guardado idempotente; [entrega y límites de concurrencia](docs/audits/2026-10-17-uxr-3-1.md), ADR-036 derivada. UXR-0 sigue abierta por timeout de Computer Use al acceder al bundle; no bloquea las tareas de implementación habilitadas.

**Fases 1 y 2 construidas; correcciones de UI/UX pendientes antes del cierre.** Además del plan UXR, siguen pendientes las comprobaciones humanas:
1. **G1 (puerta de la Fase 1):** `tools/docker-checks.sh` en la Mac (ya pasa), **3 días de uso real** con la app instalada (`tools/install.sh`), E1 a E7 del PRD, y la **revisión del portafolio** por escrito (ROADMAP §6).
2. **T2.0 pendiente de confirmación:** las decisiones de interfaz de ADR-027 se tomaron con valores por defecto; confirmarlas o cambiarlas con el uso.
3. **M-15:** reiniciar el Mac una vez y comprobar que la app arranca sola (`tools/launchd-check.sh` ya verifica el reinicio tras caída y la salida limpia).
4. **G2 / T2.8:** tras 5 días de uso diario, `/release` (el flujo y `release.yml` están listos).
**Plan de robustez y deuda técnica (ROB):** auditoría del 2026-11-04 aprobada por David; 18 tareas en [Robustez y deuda técnica](#robustez-y-deuda) (plan: [docs/plan/robustez-y-deuda.md](docs/plan/robustez-y-deuda.md)): hechas 16; quedan ROB-4.4 (la comprobación nativa, de David) y ROB-5.4 (opcional, pendiente de su decisión).
S0 (línea base) quedó sustituida por el uso real (ADR-026).

---

<a id="uxr-sesiones"></a>

## Correcciones de UI/UX — tareas para sesiones independientes

La cola ejecutable vive en **TASKS.md**. El [plan UXR](docs/audits/2026-10-17-ui-ux-plan.md) conserva el diseño y sus ocho grupos; aquí se desglosan en **18 tareas de sesión**, sin cambiar las decisiones. Una tarea termina con su resultado y verificaciones, sin obligar a ejecutar la siguiente en el mismo chat.

### Contexto obligatorio de cada sesión
1. Leer `CLAUDE.md`, este protocolo y la ficha de la tarea elegida. Leer el [plan completo](docs/audits/2026-10-17-ui-ux-plan.md) la primera vez; en sesiones siguientes, sus límites/propuesta técnica y el grupo enlazado. Consultar los hallazgos UX citados en la [auditoría](docs/audits/2026-10-17-ui-ux.md) y las decisiones D citadas en la [entrevista](docs/audits/2026-10-17-ui-ux-decisiones.md); ADR-028–035 de [DECISIONES.md](docs/DECISIONES.md) son autoridad; ADR-036 documenta la implementación derivada de revisiones y archivos.
2. Verificar `dev`, estado local y log. No incluir ni reescribir `.devports.yml` no versionado del usuario. No hay autorización de push, publicación o release por ejecutar estas tareas.
3. Verificar en `ARCHIVES.md` las entregas reales de las dependencias: archivos, contrato y pruebas, no asumir implementación por existir el plan. Los archivos citados son puntos de entrada actuales; si otra tarea los movió, seguir su registro de entrega.
4. Trabajar solo la tarea indicada y sus correcciones necesarias. Dependencias no completadas bloquean la tarea; UXR-0 solo bloquea el cierre nativo final, no el desarrollo de UXR-1.1. Si falla acceso nativo, dejar evidencia pendiente y tomar una tarea habilitada, sin afirmar que mock equivale a Tauri.
5. Ejecutar comprobaciones pertinentes y DoD del repositorio. Para cambios de contratos, regenerar bindings mediante su mecanismo de Rust y probar consumidores; no editar `ui/src/bindings.ts` a mano. Fuente de comandos actual: `tools/check.sh full` y scripts de `ui/package.json` con **pnpm**, no los comandos npm heredados de tareas históricas.
6. Cerrar con `/commit-flow`: actualizar CHANGELOG si cambia comportamiento, documentación y evidencia. Usar solo recursos de prueba propios; no detener, adoptar, reiniciar ni reconfigurar los servicios reales de David para verificar.

### Registro de entrega obligatorio
Al terminar cada tarea, añadir en `ARCHIVES.md` una entrada con **ID, fecha, commits verificables, resultado, archivos/contratos creados o cambiados, verificaciones con resultado, evidencia nativa vs simulada, pendientes y notas para las tareas consumidoras**. Para recursos propios, indicar limpieza realizada. Marcar `[x]` solo con sus criterios completos; si queda incompleta, conservar `[ ]` y registrar el paso exacto pendiente en `SNAPSHOT.md`. No mover ni borrar la ficha de TASKS: conservar sus enlaces y dependencias estables. Si se divide una tarea de nuevo, añadir sufijos y actualizar consumidores antes de cerrar sesión.

En las fichas de implementación, las verificaciones nativas indicadas «cuando esté disponible» pueden quedar explícitamente asignadas a UXR-7.2, con la implementación y pruebas automatizadas completas. Esto no permite omitir los criterios funcionales de la ficha ni completar UXR-0/UXR-7.2 con mock.

Los grupos UXR-1 a UXR-7 se consideran cerrados cuando todas sus subtareas están completas; no tienen una segunda casilla que pueda contradecirlas. G1/G2 son puertas humanas independientes.

<a id="uxr-0"></a>

- [x] **UXR-0 — Reproducir la app nativa con casos controlados.**

  **Entrega (2026-10-18):** panel nativo abierto y recorrido con Accesibilidad; método reproducible, capturas y defectos reales corregidos en [el informe](docs/audits/2026-10-18-uxr-0.md). Los casos que escriben con recursos desechables quedan en UXR-7.2.

  **Dependencias:** ninguna. **Plan:** [grupo UXR-0](docs/audits/2026-10-17-ui-ux-plan.md#uxr-0). **Contexto:** Límite de evidencia de la auditoría; D1; ADR-028.

  **Leer código:** `crates/devports-app/src/{main,panel,host}.rs`, `tools/{bundle,install}.sh`, `ui/src/api.ts`, `ui/src/mock.ts`; informe de auditoría §3 y §6.

  **Trabajo de esta sesión:** Identificar el bundle activo y su correspondencia con el checkout sin asumir que la app instalada contiene el último código. Recorrer las cinco pestañas con procesos desechables propios y manifiestos temporales; guardar capturas y resultados nativos. Registrar cómo arrancar y limpiar esos recursos por su identidad, sin tocar servicios existentes del usuario.

  **Hecho cuando:** Se distingue evidencia Tauri real, frontend con mock y CLI real; se documentan pasos reproducibles y se limpian los recursos propios. Si Computer Use no accede al panel, registrar el bloqueo exacto y dejar esta tarea abierta; continuar una tarea de implementación sin dependencia de UXR-0. No inventar equivalencia entre mock y app nativa.

  **Verificación:** Comprobación macOS del panel, foco y pestañas; consulta del CLI del mismo paquete; no hacer paradas de los MySQL/PHP/Java del usuario.

  **Entrega a la próxima sesión:** Dejar en la auditoría versión/ruta verificadas, evidencias, inventario de recursos propios y comando de limpieza. Este contexto se reutiliza en UXR-7.2.

<a id="uxr-1-1"></a>

- [x] **UXR-1.1 — Establecer diálogos accesibles dentro del panel.**

  **Entrega:** `cb58060`; [informe, API y evidencia](docs/audits/2026-10-17-uxr-1-1.md). UI 25/25 y controles completos verdes; comprobación de Tauri/VoiceOver asignada a UXR-7.2.

  **Dependencias:** ninguna para implementar; validación nativa conjunta en UXR-7.2. **Plan:** [grupo UXR-1](docs/audits/2026-10-17-ui-ux-plan.md#uxr-1). **Contexto:** UX-05 y UX-14; D1; ADR-028.

  **Leer código:** `ui/src/{dialogs,App}.tsx`, `ui/src/styles.css`, `ui/src/App.test.tsx`; `crates/devports-app/src/panel.rs` para cierre por foco.

  **Trabajo de esta sesión:** Crear/reutilizar una primitiva de diálogo con foco inicial, contención Tab/Shift+Tab, Escape, fondo no interactivo y retorno al invocador. Aplicarla a adopción y parada; añadir Volver en subpasos. No añadir ventana independiente ni evitar el cierre del panel por clic fuera.

  **Hecho cuando:** Teclado completa y cancela ambos diálogos sin operar el fondo; Volver conserva entradas. El panel mantiene tamaño y cierre esperados. La falta de acceso nativo se registra como verificación pendiente, no como éxito en WebKit.

  **Verificación:** Pruebas UI de foco inicial/restaurado, ciclo Tab, Escape, Volver y cancelación sin llamadas de mutación; comprobación WebKit reutilizable en UXR-7.2.

  **Entrega a la próxima sesión:** Documentar la API de la primitiva y un ejemplo de uso para los formularios posteriores; registrar tests y limitaciones nativas.

<a id="uxr-1-2"></a>

- [x] **UXR-1.2 — Conservar navegación y borradores fuera del webview.**

  **Entrega:** `d8af7f3`, `36f00b1`, `e5ec97d`; [contrato, evidencia y límites nativos](docs/audits/2026-10-17-uxr-1-2.md). Estado tipado en memoria de la shell, 28/28 UI, shell Rust y controles completos verdes. Tauri/WebKit nativo asignado a UXR-7.2.

  **Dependencias:** UXR-1.1. **Plan:** [grupo UXR-1](docs/audits/2026-10-17-ui-ux-plan.md#uxr-1). **Contexto:** UX-11 y parte de UX-08; D2, D11; ADR-028.

  **Leer código:** `crates/devports-app/src/{host,panel,commands}.rs`, `ui/src/{App,dialogs}.tsx`, `ui/src/{hooks,api,types}.ts`, `crates/devports-core/tests/bindings.rs`.

  **Trabajo de esta sesión:** Mantener estado mínimo tipado en la shell Rust: pestaña, proyecto expandido, filtro y borradores con versión. Hidratar antes de permitir que valores iniciales sobrescriban el estado recuperado. Integrar borradores existentes y definir extensión para adopción/compartidos/configuración futuros; invalidar o advertir referencias que ya no existen.

  **Hecho cuando:** Cerrar/reabrir recupera contexto y entradas mientras la app sigue viva, sin guardar archivos ni ejecutar acciones. Nueva alerta actualiza contador sin cambiar pestaña. Nunca restaurar una confirmación destructiva como autorización. No mantener WebKit vivo ni prometer persistencia tras salir.

  **Verificación:** Pruebas de serialización/validación de estado y UI de hidratación, cierre/recreación simulados, referencia desaparecida y ausencia de guardado implícito; prueba nativa de destrucción/reapertura cuando esté disponible.

  **Entrega a la próxima sesión:** Registrar contrato y ubicación de almacenamiento en memoria, ciclo de vida, versión y método para que UXR-3.2/4.2/6.1 añadan sus borradores.

<a id="uxr-1-3"></a>

- [x] **UXR-1.3 — Seguir operaciones confirmadas aunque se cierre el panel.**

  **Entrega:** `b1b1bae`; [contrato, verificación y límites nativos](docs/audits/2026-10-17-uxr-1-3.md). Operaciones de shell consultables e idempotentes, historial acotado, resultados por objetivo y reintento explícito. `tools/check.sh full` y UI 30/30 verdes. Recreación nativa WebKit diferida a UXR-7.2.

  **Dependencias:** UXR-1.2. **Plan:** [grupo UXR-1](docs/audits/2026-10-17-ui-ux-plan.md#uxr-1). **Contexto:** UX-08; D7, D12; ADR-030 y ADR-034.

  **Leer código:** `crates/devports-app/src/{commands,host}.rs`, `crates/devports-core/src/runtime.rs`, `ui/src/{api,hooks,actions}.ts`, `ui/src/App.tsx`; contratos y bindings vigentes.

  **Trabajo de esta sesión:** Introducir identificador, estado consultable y resultados por objetivo para operaciones humanas de duración no instantánea. Ejecutarlas fuera del ciclo del webview; integrar operaciones existentes y documentar cómo registrar las nuevas. Evitar doble envío y repetición ante respuesta perdida. Añadir progreso, error persistente y reintento explícito; no convertir el toast en registro de resultados.

  **Hecho cuando:** Guardar/Detener enviados continúan al cerrar; reabrir consulta resultado sin reenviar. Confirmación no enviada se pide otra vez. Doble clic y respuesta perdida no duplican efectos; fallos/éxitos parciales son visibles. El historial en memoria es acotado y no guarda tokens ni argumentos sensibles innecesarios.

  **Verificación:** Contrato/UI con operación lenta, fallo, respuesta perdida, doble envío y destrucción del consumidor de respuesta; verificar efectos una sola vez y recuperación de resultados. No ampliar operaciones del socket CLI.

  **Entrega a la próxima sesión:** Dejar contrato estable de inicio/consulta/reintento, ciclo de vida y límites del registro; UXR-2/3/4/5/6 lo reutilizan sin inventar sistemas separados.

<a id="uxr-2-1"></a>

- [x] **UXR-2.1 — Confirmar toda parada manual y detener sin adoptar.**

  **Dependencias:** UXR-1.3. **Plan:** [grupo UXR-2](docs/audits/2026-10-17-ui-ux-plan.md#uxr-2). **Contexto:** UX-01; D3, D4; ADR-029.

  **Leer código:** `ui/src/views/{OrphansView,SharedView,AttentionView,ProjectsView}.tsx`, `ui/src/{App,dialogs}.tsx`, `ui/src/actions.ts`, `crates/devports-core/src/engine/actions.rs`, `crates/devports-core/src/process/terminate.rs`.

  **Trabajo de esta sesión:** Exponer Detener junto a Adoptar/Declarar. Unificar todas las rutas manuales, incluidos duplicados y Temporales, bajo confirmación con identidad, puerto, origen y consumidores declarados si corresponde. Revalidar objetivo al ejecutar y antes de cada señal; mantener reglas automáticas y permisos CLI.

  **Hecho cuando:** Cancelar no tiene efectos; parar un servidor suelto no crea un manifiesto. No queda ningún botón manual que salte la confirmación. Cambios de identidad/puerto o target desaparecido no señalan otro proceso; los datos requieren acción humana independiente.

  **Verificación:** UI de cada ruta y cancelación; pruebas existentes de terminación/identidad más casos de stale target; integración de parada real solo sobre servidor propio de prueba.

  **Entrega a la próxima sesión:** UXR-2.2 reutiliza `stopExpectation` por objetivo y la operación `stop`, conservando resultados separados y sin detener compartidos al parar un proyecto.

  **Entrega:** [`docs/audits/2026-10-17-uxr-2-1.md`](docs/audits/2026-10-17-uxr-2-1.md); commits de implementación y registro en `ARCHIVES.md`.

<a id="uxr-2-2"></a>

- [x] **UXR-2.2 — Detener aplicaciones de un proyecto como acción puntual.**

  **Entrega:** `8f693b4`; [contrato, evidencia y límites](docs/audits/2026-10-17-uxr-2-2.md). Vista previa del núcleo, operación puntual por objetivos, conservación de datos/compartidos y resultados reales de terminación. Controles completos, UI 35/35 y caso host propio verdes; verificación Tauri asignada a UXR-7.2.

  **Dependencias:** UXR-2.1. **Plan:** [grupo UXR-2](docs/audits/2026-10-17-ui-ux-plan.md#uxr-2). **Contexto:** UX-01; D4, D5, D14; ADR-029.

  **Leer código:** `crates/devports-core/src/{engine/actions,runtime}.rs`, `ui/src/views/ProjectsView.tsx`, `ui/src/dialogs.tsx`, contratos de parada y operaciones de UXR-1.3/2.1.

  **Trabajo de esta sesión:** Crear vista previa de las aplicaciones y Temporales del proyecto y confirmar una lista concreta. Excluir datos y compartidos en el núcleo, no solo en React. Ejecutar por objetivos y presentar resultado por instancia; no recalcular al ejecutar un conjunto más amplio.

  **Hecho cuando:** MySQL y todo kind:data permanecen activos; una instancia que aparezca después no se incorpora. Cambio de pertenencia/identidad se rechaza por objetivo. Un fallo no oculta otros resultados. No elimina archivos, desasocia recursos ni bloquea lanzamientos futuros.

  **Verificación:** Motor: app, Temporal, dato local, compartido, instancia nueva, identidad cambiada y fallo parcial. UI: lista exacta, confirmar/cancelar y reintento seguro de pendientes. Caso real con recursos propios.

  **Entrega a la próxima sesión:** Dejar política de selección/revalidación y evidencia de cero efectos sobre datos/compartidos; explicar estados parciales para UXR-7.2.

<a id="uxr-2-3"></a>

- [x] **UXR-2.3 — Mostrar origen y estados reales de las instancias.**

  **Entrega:** `423321c`; [contratos, presentación, verificación y límites](docs/audits/2026-10-17-uxr-2-3.md). Detalle compartido, estados reales, puertos observados y argumentos de diagnóstico sin valores. `tools/check.sh full`, UI 41/41 y recorrido con teclado a 380×520 verdes; Tauri/VoiceOver pendiente en UXR-7.2.

  **Dependencias:** UXR-2.1. **Plan:** [grupo UXR-2](docs/audits/2026-10-17-ui-ux-plan.md#uxr-2). **Contexto:** UX-07 (detalle), UX-12; D3 y D10.

  **Leer código:** `ui/src/views/{shared-parts,OrphansView,AttentionView,ProjectsView,SharedView}.tsx`, `ui/src/{text,model,time}.ts`, `crates/devports-proto/src/views.rs`.

  **Trabajo de esta sesión:** Añadir detalle desplegable con origen/lanzador, carpeta, identidad y puertos disponibles. Eliminar sana fija, distinguir Detenido de fallo y presentar stale como indicio explicado. Reducir argv largo como título, manteniendo acceso seguro al detalle; no inventar datos ausentes.

  **Hecho cuando:** Panel y snapshot/CLI expresan estados consistentes; desconocido no aparece detenido. Datos breves legibles y rutas/comandos largos inspeccionables al tamaño nativo; argumentos sensibles no se vuelcan sin tratamiento en logs/notificaciones.

  **Verificación:** Casos UI/modelo de saludable, detenido, desconocido, stale, origen ausente y textos largos; verificar visualmente 380×520.

  **Entrega a la próxima sesión:** Dejar componente/formato reutilizable de detalle y reglas de presentación para UXR-5.2 y UXR-7.1.

<a id="uxr-3-1"></a>

- [x] **UXR-3.1 — Preparar adopción elegible y edición validada.**

  **Entrega:** `5e4425a`; [contratos, pruebas y límites](docs/audits/2026-10-17-uxr-3-1.md). Revisiones congeladas, destinos elegibles, campos editables, conflictos e idempotencia; FileSnapshot reutilizable y metadatos macOS verificados. `tools/check.sh full`, UI 41/41 y build verdes. Interfaz revisada pendiente de UXR-3.2; sin nuevos permisos CLI.

  **Dependencias:** UXR-1.3. **Plan:** [grupo UXR-3](docs/audits/2026-10-17-ui-ux-plan.md#uxr-3). **Contexto:** UX-03 y UX-04; D8; ADR-031.

  **Leer código:** `crates/devports-core/src/{adopt,runtime,manifest}.rs`, `crates/devports-core/src/adopt/apply.rs`, tests de adopción y runtime; `crates/devports-app/src/commands.rs`.

  **Trabajo de esta sesión:** Separar propuesta/eligibilidad de aplicación: raíz git real, destinos válidos y motivos de rechazo, nombre/comando editables y advertencias. Resolver explícitamente proyecto provisional sin manifiesto. Preparar edición que preserve comentarios, valide y detecte cambios externos; devolución tipada de conflictos. No sustituir lo confirmado por una propuesta recalculada sin avisar.

  **Hecho cuando:** No se ofrece un host fuera de raíz como destino válido. cwd/public muestra la raíz y archivo reales. Validación/cancelación no escriben ni reinician. Conflicto externo conserva el archivo ajeno y exige revisar; reintento de una misma operación no añade otro servicio con sufijo.

  **Verificación:** Temporales de archivos: comentarios, servicios existentes, YAML no editable, proyecto provisional, raíz git, path no elegible, permisos y cambio externo; idempotencia y operación con respuesta perdida.

  **Entrega a la próxima sesión:** Publicar contratos de preview/apply, política de concurrencia con límites reales y primitivas de edición reutilizables por UXR-4.1/6.1. Mantener el flujo actual compilable hasta integrar la UI.

<a id="uxr-3-2"></a>

- [x] **UXR-3.2 — Completar adopción revisada desde el panel.**

  **Entrega:** [flujo, contratos y límites](docs/audits/2026-10-17-uxr-3-2.md). Revisión obligatoria con borrador y resultado recuperables, alcance de exploración validado en el núcleo; UI 43/43 y controles completos verdes. Tauri nativo asignado a UXR-7.2.

  **Dependencias:** UXR-3.1 y UXR-1.2. **Plan:** [grupo UXR-3](docs/audits/2026-10-17-ui-ux-plan.md#uxr-3). **Contexto:** UX-03, UX-04 y UX-08; D2, D8, D12; ADR-028, ADR-031 y ADR-034.

  **Leer código:** `ui/src/{dialogs,App}.tsx`, `ui/src/{api,types,text}.ts`, `ui/src/{mock,sample}.ts`, `ui/src/App.test.tsx`; contratos de UXR-3.1.

  **Trabajo de esta sesión:** Elegir destino → revisar raíz/archivo/puerto y editar nombre/comando → Guardar. Motivos claros para destinos no elegibles, Volver/Cancelar, borrador recuperable, errores junto al formulario. Aplicar revisión también al caso compartido; UXR-4.2 añadirá consumidores. Éxito muestra destino devuelto y enlace a su tarjeta.

  **Hecho cuando:** Siempre hay revisión antes de escribir; fallo conserva datos y permite reintentar; cerrar recupera formulario o resultado según ya se haya enviado. Adoptar no reinicia el servicio. Mock actualiza catálogo/snapshot de forma coherente en vez de solo eliminar la fila.

  **Verificación:** UI de destino rechazado, edición, advertencias, volver, error recuperable, cierre antes/después de enviar; integración que lee YAML y snapshot resultantes.

  **Entrega a la próxima sesión:** Dejar flujo/base de formularios para declaración compartida; registrar E2E persistido y pendientes nativos.

<a id="uxr-4-1"></a>

- [x] **UXR-4.1 — Guardar consumidores compartidos por proyecto.**

  **Entrega:** [contrato, política y límites](docs/audits/2026-10-17-uxr-4-1.md). Prevalidación total, resultado por archivo, reintento idempotente; sin pantalla (UXR-4.2). Controles completos y UI 47/47 verdes.

  **Dependencias:** UXR-3.1. **Plan:** [grupo UXR-4](docs/audits/2026-10-17-ui-ux-plan.md#uxr-4). **Contexto:** UX-02; D6, D7; ADR-013 y ADR-030.

  **Leer código:** `crates/devports-core/src/{config,catalog,runtime}.rs`, `crates/devports-core/src/adopt/apply.rs`, `crates/devports-app/src/commands.rs`, contratos de operación/edición de UXR-1.3/3.1.

  **Trabajo de esta sesión:** Añadir operación humana de consulta/vista previa/guardado de uses. Validar todos los manifiestos antes de comenzar, preservar comentarios y otras referencias, aceptar cero consumidores y detectar cambios externos. Resultado por archivo y reintento solo de pendientes; no ampliar IPC CLI.

  **Hecho cuando:** Error conocido en prevalidación produce cero escrituras. Fallo durante guardado muestra éxito parcial real, sin revertir cambios ajenos ni declarar éxito global. Releer y revalidar al reintentar; no duplicar recurso ya declarado. Desasociar no detiene ni borra; consumidores son declaraciones, no conexiones detectadas.

  **Verificación:** Dos o más manifiestos: añadir/quitar, vacío, repetición, comentarios, readonly, conflicto externo y fallo inyectado después del primer éxito. Verificar archivos y catálogo, no solo llamadas.

  **Entrega a la próxima sesión:** Dejar contrato de elegibilidad/selección/resultados por proyecto y tratamiento del recurso declarado con asociaciones pendientes para UXR-4.2.

<a id="uxr-4-2"></a>

- [x] **UXR-4.2 — Gestionar recursos compartidos y completar sus acciones.**

  **Entrega:** [flujo, estados y límites](docs/audits/2026-10-17-uxr-4-2.md). Hoja de consumidores con revisión, parcial/reintento y borrador recuperable; comando/endpoint solo si están declarados. UI 54/54 y controles completos verdes; recorrido en navegador y Tauri pendientes (UXR-7.x).

  **Dependencias:** UXR-4.1, UXR-3.2 y UXR-2.2. **Plan:** [grupo UXR-4](docs/audits/2026-10-17-ui-ux-plan.md#uxr-4). **Contexto:** UX-02 y UX-09; D4, D6, D7; ADR-029 y ADR-030.

  **Leer código:** `ui/src/views/{SharedView,ProjectsView}.tsx`, `ui/src/{dialogs,App}.tsx`, `ui/src/{model,api,text}.ts`, `ui/src/{mock,sample}.ts`; comandos y contratos de UXR-4.1.

  **Trabajo de esta sesión:** Seleccionar consumidores al declarar y editar después mediante Gestionar proyectos, también desde el contexto del proyecto con la misma fuente uses. Búsqueda, guardar/cancelar, cero asociados y pendientes por proyecto. Reutilizar revisión obligatoria. Recurso detenido: copiar comando existente; abrir navegador solo para endpoint HTTP explícito y válido, nunca por asumirlo a partir del puerto.

  **Hecho cuando:** Asociar dos proyectos actualiza YAML, etiquetas, snapshot y aviso de parada; detener apps de uno conserva MySQL. Sin proyectos asociados no afirma que nadie lo usa. Recursos inexistentes/proyectos provisionales tienen explicación y siguiente acción; no se inventan comandos ni se redeclara en un reintento.

  **Verificación:** UI y persistencia de declaración sin consumidores, selección/edición, cancelación, fallo parcial, reabrir y reintentar; recorrido conjunto con UXR-2.2 sobre datos de prueba.

  **Entrega a la próxima sesión:** Registrar flujo completo, asociación declarativa y evidencia para UXR-7.2; actualizar manual de manifiestos y uso.

<a id="uxr-5-1"></a>

- [x] **UXR-5.1 — Hacer ignorados explícitos y restaurables.**

  **Entrega:** [regla exacta, compatibilidad y límites](docs/audits/2026-10-18-uxr-5-1.md), ADR-037. Ignorar propio con vista previa de la regla, Ver ignorados/Restaurar y reglas anteriores intactas; UI 57/57 y controles completos verdes.

  **Dependencias:** UXR-1.3. **Plan:** [grupo UXR-5](docs/audits/2026-10-17-ui-ux-plan.md#uxr-5). **Contexto:** UX-06; D9; ADR-032.

  **Leer código:** `crates/devports-core/src/engine.rs` (ignore_key), `engine/actions.rs`, `store.rs` (remove_ignored), `runtime.rs`; `ui/src/{App,dialogs}.tsx`, `ui/src/views/OrphansView.tsx`.

  **Trabajo de esta sesión:** Separar Ignorar de Adoptar, explicar criterio, listar reglas incluso sin instancia viva y restaurar por operación humana. Revisar clave persistente: argv crudo incluye puerto pese al comentario, concatenar argumentos puede colisionar, contenedor requiere contexto. Mantener reglas antiguas recuperables; documentar compatibilidad/migración sin ampliar coincidencias silenciosamente.

  **Hecho cuando:** Ignorar no detiene/adopta; reinicio del servicio conserva exclusión según criterio explícito. Restaurar vuelve a observar sin tocar SQLite a mano; reglas antiguas no se pierden. No ocultar otra carpeta/comando/contexto por accidente.

  **Verificación:** Motor/almacén con proceso recreado, cambio de puerto según regla elegida, argv con espacios, contextos y reglas antiguas; UI de lista vacía, regla sin proceso y restauración; persistencia real tras reapertura.

  **Entrega a la próxima sesión:** Dejar esquema de regla, compatibilidad, criterio visible y API de listado/restauración; registrar límites de normalización, no ampliar a patrones generales.

<a id="uxr-5-2"></a>

- [x] **UXR-5.2 — Agrupar auxiliares sin ocultarlos automáticamente.**

  **Entrega:** [señales, incertidumbre y correcciones](docs/audits/2026-10-18-uxr-5-2.md), ADR-038. Grupo plegado con origen, clasificación orientativa corregible con alcance exacto; sin ocultar, ignorar ni parar. UI 59/59 y controles completos verdes.

  **Dependencias:** UXR-5.1 y UXR-2.3. **Plan:** [grupo UXR-5](docs/audits/2026-10-17-ui-ux-plan.md#uxr-5). **Contexto:** UX-07; D10; ADR-033.

  **Leer código:** `ui/src/views/OrphansView.tsx`, `ui/src/model.ts`, `crates/devports-core/src/{engine/views,process,config}.rs`, contratos de vistas y reglas de UXR-5.1.

  **Trabajo de esta sesión:** Grupo Posibles herramientas auxiliares plegado inicialmente, origen y detalle reutilizables, elementos sin evidencia como sin clasificar. Implementar corrección de clasificación con alcance explícito separado de ignorar; conservar acceso y acciones seguras. No sustituir las prohibiciones de parada por una heurística.

  **Hecho cuando:** Homebrew/VS Code pueden reconocerse sin leer argv completo; una clasificación equivocada se corrige. Plegar/clasificar no excluye definitivamente, no adopta y no detiene; elementos siguen localizables y contadores comprensibles.

  **Verificación:** Modelo/UI con auxiliares conocidos, servidor de proyecto, evidencia insuficiente, corrección y reapertura; verificar comportamiento con fixture real anonimizado y sin parar auxiliares reales.

  **Entrega a la próxima sesión:** Documentar señales usadas, incertidumbre y almacenamiento/alcance de correcciones para diagnóstico y futuras regresiones.

<a id="uxr-6-1"></a>

- [x] **UXR-6.1 — Editar carpetas de exploración dentro del panel.**

  **Entrega:** [flujo, reglas y límites](docs/audits/2026-10-18-uxr-6-1.md). Engranaje de Configuración con carpetas validadas, efecto revisado, guardado con recarga inmediata y borrador recuperable; UI 64/64 y controles completos verdes.

  **Dependencias:** UXR-1.3 y UXR-3.1. **Plan:** [grupo UXR-6](docs/audits/2026-10-17-ui-ux-plan.md#uxr-6). **Contexto:** Parte de UX-13; D13; ADR-035.

  **Leer código:** `crates/devports-core/src/{config,catalog,discovery,runtime}.rs`, `ui/src/{App,dialogs}.tsx`, `ui/src/{api,text}.ts`; edición y borradores de UXR-3.1/1.2.

  **Trabajo de esta sesión:** Añadir acceso discreto a Configuración con lista de raíces, añadir/quitar y Guardar/Cancelar. Validar rutas y conflictos preservando claves avanzadas/comentarios existentes; comunicar el efecto sobre descubrimiento. Recargar configuración en el núcleo, no solo reflejarla en React.

  **Hecho cuando:** Una raíz nueva descubre un proyecto de prueba sin reiniciar; quitarla no borra archivos ni detiene procesos. Error conserva entradas/configuración previa y reintento. Vencimientos/límites avanzados no se editan visualmente en esta entrega.

  **Verificación:** Config con raíces válidas/inexistentes/duplicadas, YAML desconocido/no editable, conflicto y permisos; UI de cancelar/borrador y runtime con recarga real.

  **Entrega a la próxima sesión:** Dejar operación de configuración, resultados de validación y acceso de navegación para integrar diagnóstico en UXR-6.2.

<a id="uxr-6-2"></a>

- [x] **UXR-6.2 — Recuperar conexión y mostrar diagnóstico accionable.**

  **Entrega:** [máquina de conexión, límites y estados](docs/audits/2026-10-18-uxr-6-2.md). Reintentos acotados con Reintentar, datos y contexto conservados, Docker y avisos separados y accionables; UI 77/77 y controles completos verdes.

  **Dependencias:** UXR-6.1. **Plan:** [grupo UXR-6](docs/audits/2026-10-17-ui-ux-plan.md#uxr-6). **Contexto:** Resto de UX-13; D13; ADR-035.

  **Leer código:** `ui/src/hooks.ts`, `ui/src/App.tsx`, `ui/src/views/SharedView.tsx`, `crates/devports-app/src/{diagnostics,host,commands}.rs`, `crates/devports-core/src/runtime.rs`.

  **Trabajo de esta sesión:** Estados separados para conectar, núcleo inaccesible, Docker inaccesible y errores de manifiestos/configuración. Reintentos acotados con Reintentar manual; evitar suscripciones duplicadas/snapshots desordenados. Mantener borradores/contexto y explicar siguiente acción sin exponer detalles sensibles innecesarios.

  **Hecho cuando:** Un fallo transitorio se recupera sin reiniciar app ni reenviar operaciones confirmadas; Docker caído no convierte contenedores a detenidos. Diagnóstico no sustituye todos los flujos por un error sin salida.

  **Verificación:** Hooks/contratos con rechazo inicial, recuperación, reconexión repetida, desmontaje y snapshot viejo; UI de error y acción. Caso de Docker inaccesible simulado sin apagar Docker del usuario.

  **Entrega a la próxima sesión:** Documentar máquina de conexión, límite de reintentos y estados públicos para UXR-7.2; mantener intactos contratos de resultado de operaciones.

<a id="uxr-6-3"></a>

- [x] **UXR-6.3 — Hacer exacta y recuperable la actividad.**

  **Entrega:** [contrato, conteo y límites](docs/audits/2026-10-18-uxr-6-3.md). Errores de registro tipados, temas tipados, ventana de 24 h explícita y estados cargando/error/vacío distintos; UI 84/84 y controles completos verdes.

  **Dependencias:** UXR-1.3. **Plan:** [grupo UXR-6](docs/audits/2026-10-17-ui-ux-plan.md#uxr-6). **Contexto:** UX-10; contrato de errores y exactitud de la auditoría.

  **Leer código:** `ui/src/views/ActivityView.tsx`, `ui/src/{text,api,types}.ts`, `crates/devports-core/src/{engine/actions,runtime,store,messages}.rs`, `crates/devports-app/src/commands.rs`; consumidores CLI del contrato log si cambia.

  **Trabajo de esta sesión:** Separar carga/error/vacío; no convertir fallos de DB/canal en lista vacía. Ventana temporal explícita coherente con consulta, conteos sobre eventos visibles y filtro, tipos de evento/campos en vez de buscar Temporal en texto. Traducir etiquetas de eventos conocidas sin perder fallback comprensible; conservar compatibilidad del CLI cuando corresponda.

  **Hecho cuando:** Core_started oculto no suma a un total presentado como visible; filtro explica subtotal/total. Fallo de almacenamiento no dice Sin actividad, ofrece reintento. Cambiar sección conserva filtro según UXR-1.2 y no provoca peticiones o rechazos sin gestionar.

  **Verificación:** Motor/contrato con almacenamiento fallido y canal cerrado; UI con carga, error, vacío real, startup oculto, cada filtro y ventana temporal; regresión de CLI log si su contrato se toca.

  **Entrega a la próxima sesión:** Registrar semántica de conteo/ventana y errores; actualizar tipos generados y documentación del contrato afectado.

<a id="uxr-7-1"></a>

- [x] **UXR-7.1 — Cerrar accesibilidad y densidad del panel.**

  **Entrega:** [cambios, limitaciones y escenarios para 7.2](docs/audits/2026-10-18-uxr-7-1.md). Tabs semánticos con flechas, errores ligados a su campo, acciones de hoja fijas, movimiento reducido y contraste verificado; UI 112/112 y controles completos verdes. Zoom/WebKit/VoiceOver pendientes en UXR-7.2.

  **Dependencias:** UXR-2.3, UXR-3.2, UXR-4.2, UXR-5.2, UXR-6.2 y UXR-6.3. **Plan:** [grupo UXR-7](docs/audits/2026-10-17-ui-ux-plan.md#uxr-7). **Contexto:** UX-14; integración de todos los nuevos flujos.

  **Leer código:** `ui/src/{App,dialogs}.tsx`, `ui/src/styles.css`, todas las vistas, tokens existentes y `docs/UI-REFERENCIA.md`.

  **Trabajo de esta sesión:** Revisar tabs con flechas/roles/asociación al panel, foco en rutas nuevas, zoom, cadenas largas, scroll, mensajes de error y movimiento reducido. Mantener identidad visual compacta. Medir antes de atribuir costo a transition:width; no rediseñar por un aviso aislado del detector.

  **Hecho cuando:** Todos los recorridos operables con teclado a 380×520; errores y botones no quedan inaccesibles por overflow. Zoom/textos largos probados y limitaciones explicitadas. El panel sigue cerrando por clic fuera y no deja webview vivo.

  **Verificación:** UI semántica de tabs, foco y errores; revisión visual nativa/browser claramente etiquetada, contraste de pares usados, movimiento reducido y casos largos. Corregir aquí hallazgos de accesibilidad de flujos nuevos.

  **Entrega a la próxima sesión:** Dejar lista de pantallas/escenarios y evidencias para la validación nativa final, con cualquier limitación aún abierta.

<a id="uxr-7-2"></a>

- [x] **UXR-7.2 — Validar recorridos reales y cerrar la auditoría técnica.**

  **Dependencias:** UXR-0 y todas las tareas UXR-1.1 a UXR-7.1. **Plan:** [grupo UXR-7](docs/audits/2026-10-17-ui-ux-plan.md#uxr-7). **Contexto:** UX-01 a UX-14; D1–D14; ADR-028–035.

  **Leer código:** Auditoría original y evidencia por tarea en `ARCHIVES.md`, `docs/PRUEBAS.md`, `tools/{check,docker-checks,launchd-check,measure}.sh`, `README.md`, `SNAPSHOT.md`.

  **Trabajo de esta sesión:** Ejecutar los recorridos nativos del plan: detener sin adoptar; adoptar/revisar/guardar; declarar recurso y asociar dos proyectos; parar apps de uno dejando datos/compartidos activos; pedir parada independiente, ver afectados y cancelar. Verificar YAML/DB/snapshot reales, no solo mocks. Medir reposo con núcleo y panel cerrado tras usarlo; limpiar recursos propios.

  **Hecho cuando:** Evidencia por los 14 hallazgos y suites pertinentes verdes; ningún dato/compartido se para en cascada; estado/operaciones se recuperan con panel efímero. Documentar pendientes humanos G1/G2/M-15 sin marcarlos aprobados. README/arquitectura/manuales reflejan cambios finales y fuentes de verdad no divergen.

  **Verificación:** `tools/check.sh full`; `pnpm --dir ui run typecheck`, `lint`, `format:check`, `test` y `build`; comprobaciones macOS/Docker pertinentes con recursos propios, memoria/CPU y regresión del ciclo del panel. Si Node 20 falla con pnpm 11, usar Node 22 disponible sin cambiar configuración global.

  **Entrega (2026-10-18):** [informe nativo](docs/audits/2026-10-18-uxr-7-2.md); recorridos que escriben con recursos propios, defectos corregidos y todo revertido. Quedan G1/G2/M-15 a David.

  **Entrega a la próxima sesión:** Publicar informe final enlazado desde auditoría/TASKS/SNAPSHOT con comandos, resultados y rutas de evidencia. Dejar a David los días de uso y decisiones de G1/G2; no hacer release/push sin alcance autorizado.

- [x] **UXR-8 — Rediseñar la vista de Proyectos (ADR-039).**

  **Entrega (2026-10-18):** cabecera en una fila con chips de puertos, repo único fusionado, fila de servicio como disparador de detalles, pie único, varias tarjetas abiertas con estado manual recordado y «Plegar/Abrir todo». UI 115/115 y `tools/check.sh full` verdes. Verificado en la app nativa a 380×520 ([captura](docs/audits/evidencia/uxr-8/proyectos-380x520.png)).

### Tema e idioma

Tema Sistema/Claro/Oscuro e idioma Sistema/Español/English para panel, bandeja y notificaciones. Diseño completo, hallazgos y riesgos: [docs/plan/tema-e-idioma.md](docs/plan/tema-e-idioma.md) (el «plan»). Decisiones de David [C]: es + en; alcance panel + bandeja + notificaciones (CLI, `--json`, goldens y `docs/` siguen en español); preferencias en tabla SQLite `preferences`. Siete tareas de sesión; cada una se puede ejecutar en un chat distinto con «Ejecuta UXR-9.N de TASKS.md».

**Contexto obligatorio de cada sesión UXR-9.x:**
1. Leer `CLAUDE.md`, este bloque, la ficha elegida y el [plan](docs/plan/tema-e-idioma.md) (la primera vez completo; después, su sección enlazada). Desde UXR-9.0 en adelante, ADR-040 y ADR-041 de `docs/DECISIONES.md` son la autoridad.
2. Verificar `git branch --show-current` = `dev`, `git status` y `git log --oneline | head -15`. No incluir ni reescribir `.devports.yml` no versionado. Sin push, publicación ni release.
3. Leer en `ARCHIVES.md` la entrega real de cada dependencia (archivos, contrato, pruebas); no asumir implementación por existir el plan.
4. Trabajar solo la tarea indicada. Cero `unwrap`/`expect`/`panic`, cero `any`, sin `TODO` sueltos; `ui/src/bindings.ts` solo se regenera (`UPDATE_BINDINGS=1 cargo test -p devports-core --features bindings --test bindings`). Código, comentarios, commits y CHANGELOG en inglés; docs en español.
5. Verificar con `tools/check.sh full` y, en `ui/`, `pnpm run typecheck && pnpm run lint && pnpm run format:check && pnpm test && pnpm run build`. Cada prueba nueva lleva `// covers: ID` (ids en [PRUEBAS.md](docs/PRUEBAS.md) §2/§4; los `UXR-9.x` se anotan como en UXR-7.1). El panel nativo no es controlable por el agente: dejar la comprobación nativa a David, sin afirmar que un mock equivale a Tauri; no tocar los servicios reales de David.
6. Cerrar con **`/commit-flow`** usando los commits previstos de la ficha (una línea, inglés, imperativo, sin cuerpo ni trailers, archivos nombrados, `git diff --cached --stat` antes, hook fallido → arreglar y commit nuevo). CHANGELOG `[Unreleased]` solo para `feat`. Registrar la entrega en `ARCHIVES.md` y actualizar `SNAPSHOT.md` y la ficha (`[x]` + **Entrega**).

- [x] **UXR-9.0 — Registrar las decisiones de tema e idioma (ADR-040, ADR-041).**

  **Dependencias:** ninguna. **Plan:** [Contexto, Diseño B y C](docs/plan/tema-e-idioma.md#contexto). **Contexto:** ADR-025.6 y .7, NF-10, `UI-REFERENCIA.md` L14/L152/L191.

  **Leer código:** `docs/DECISIONES.md` (formato de ADR-038/039), `docs/PRD.md` (NF-10), `docs/PRUEBAS.md` §2 y §4, `docs/UI-REFERENCIA.md` §6–7, `tools/check_matrix.py`.

  **Trabajo de esta sesión:** Solo documentación. ADR-040 (tema: tres preferencias, resolución síncrona por URL + `boot.js`, `data-theme` explícito, tokens por tema, sin `light-dark()`/`color-mix`, AA por tema) y ADR-041 (idioma: es + en, catálogo tipado sin librería, `Intl`, núcleo envía datos tipados, texto en español de CLI/`--json` intacto, preferencias en SQLite `preferences`, regla de respaldo de locale: `es*`→es, `en*`→en, otro→en). Enmendar NF-10 («texto en español para personas en CLI y `--json`; panel, bandeja y notificaciones según preferencia») y ADR-025.6; añadir NF-11 (tema e idioma) y su fila en PRUEBAS §4. En `UI-REFERENCIA.md` §6 diseñar la **paleta clara** (tabla de tokens por tema con valores y pares de contraste previstos) y retirar «modo claro no diseñado». Actualizar CLAUDE.md «Idioma» si cambia el alcance.

  **Hecho cuando:** ADR-040/041 numerados y marcados **[C]**/[D] según corresponda; NF-11 y su fila de matriz; paleta clara con todos los tokens del plan (incluidos `--tint-*`, `--wash-*`, `--on-*`); sin contradicciones entre docs; `python3 tools/check_matrix.py` verde.

  **Verificación:** `tools/check.sh full` (solo debe cambiar la matriz si se añaden IDs); revisión manual de enlaces.

  **Commits previstos:** `docs(adr): record adr-040 and adr-041 for theme and language`.

  **Entrega (2026-10-18):** ADR-040 y ADR-041 en `docs/DECISIONES.md`; NF-10 acotado y NF-11 en el PRD; ADR-025.6 enmendado; fila NF-11 y prueba manual M-16 en PRUEBAS; paleta clara con contrastes calculados en `UI-REFERENCIA.md` §6. Solo documentación.

  **Entrega a la próxima sesión:** ADR y paleta citados por número/sección en ARCHIVES para UXR-9.1 y 9.2.

- [x] **UXR-9.1 — Preferencias persistentes (proto, núcleo y comandos).**

  **Dependencias:** UXR-9.0. **Plan:** [Diseño A](docs/plan/tema-e-idioma.md#a-preferencias-fuente-única). **Contexto:** ADR-040/041, reglas 1, 6, 8 y 10 de CLAUDE.md.

  **Leer código:** `crates/devports-proto/src/{lib,views}.rs`; `crates/devports-core/src/{store,runtime}.rs` y `engine/` (cómo el actor atiende mensajes, p. ej. `ignored`/`classifications`); `crates/devports-core/tests/{bindings,architecture}.rs`; `crates/devports-app/src/{commands,main}.rs`; `ui/src/{api,types}.ts`, `mock*.ts`.

  **Trabajo de esta sesión:** Tipos `Preferences`/`ThemePreference`/`LanguagePreference` en proto (specta). Migración 4 `preferences` en `store.rs` (CHECK por clave, defaults `system`, valor desconocido → `system` sin fallar el arranque, tests de migración desde la 3). Mensajes `get/set_preferences` del actor. Comandos Tauri `get_preferences`/`set_preferences` (no en el socket) con copia en el shell para abrir el panel sin I/O; el hook de reconstruir bandeja queda como punto de extensión que llena UXR-9.5 (sin código muerto: en esta tarea solo se guarda y se devuelve). `Backend.preferences()/setPreferences()` en `api.ts` y `mock-preferences.ts`. Regenerar bindings.

  **Hecho cuando:** las preferencias sobreviven a reiniciar el núcleo; una base con migración 3 migra a 4 sin pérdida; un valor corrupto devuelve `system`; el socket no expone nada nuevo; test de arquitectura verde; bindings sin deriva.

  **Verificación:** `tools/check.sh full`; pruebas de núcleo/app/UI con `// covers:`; `pnpm` completo.

  **Commits previstos:** `feat(proto): add the preferences types` → `feat(core): store preferences in sqlite with migration 4` → `feat(app): add the preferences commands`.

  **Entrega (2026-10-18):** ver [ARCHIVES](ARCHIVES.md) «UXR-9.1». Tipos en proto, migración 4, mensajes del actor, comandos y `Backend.preferences()/setPreferences()`.

  **Entrega a la próxima sesión:** firmas exactas de los comandos y tipos en ARCHIVES (las consumen 9.2, 9.3, 9.5 y 9.6).

- [x] **UXR-9.2 — Tema claro/oscuro/sistema sin parpadeo.**

  **Dependencias:** UXR-9.1 (tipos y copia en el shell). **Plan:** [Diseño B](docs/plan/tema-e-idioma.md#b-tema). **Contexto:** ADR-040, ADR-017 (webview efímero), ADR-025.5 (ventana opaca, esquinas nativas), UXR-7.1 (contraste AA).

  **Leer código:** `ui/src/{styles.css,contrast.test.ts,main.tsx,hooks.ts}`, `ui/index.html`, `ui/vite.config.ts`, `ui/eslint.config.js`; `crates/devports-app/src/panel.rs` (URL `?tab=`, `reveal`, `REVEAL_FALLBACK`), `window_style.rs` (no se modifica); `docs/UI-REFERENCIA.md` §6 (paleta de UXR-9.0).

  **Trabajo de esta sesión:** Crear `ui/src/theme.css` con los dos bloques `[data-theme]` y mover **todos** los colores literales de `styles.css` (≈39) a tokens semánticos; `styles.css` solo usa `var(--…)`. `ui/src/boot.ts` (importado el primero por `main.tsx`; sin script inline por la CSP) y `ui/src/theme.ts` (`resolveTheme`, controlador con listener `matchMedia` solo con preferencia = sistema). `panel.rs` añade `theme` (y deja `lang` listo para 9.3) al URL desde la copia del shell y llama a `set_theme(None|Light|Dark)` en la ventana. `contrast.test.ts` parametrizado por tema (21 pares, texto-sobre-relleno desde tokens, AA ≥ 4.5; foco/bordes ≥ 3:1). Tests: sin `#hex`/`rgb(` fuera de `theme.css`; ambos temas definen el mismo conjunto de tokens; `boot.ts` en jsdom (con y sin parámetros, valor inválido → sistema). Sin selector en Ajustes todavía (UXR-9.6): el tema se prueba con el parámetro y el mock.

  **Hecho cuando:** ambos temas pasan AA; el panel nativo abre ya en el tema correcto sin fotograma equivocado (comprobación nativa a David, con la ventana a alfa 0 hasta `panel_ready`); cambiar la apariencia de macOS con el panel abierto actualiza el tema si la preferencia es sistema; capturas claro/oscuro de las cinco pestañas y de las hojas en el navegador de desarrollo.

  **Verificación:** `tools/check.sh full`; `pnpm` completo; capturas con `preview_start`; `tools/install.sh` y revisión nativa por David.

  **Commits previstos:** `refactor(ui): move every color into theme tokens` → `feat(ui): resolve light and dark themes before first paint` → `test(ui): check contrast for both themes`.

  **Entrega (2026-10-18):** ver [ARCHIVES](ARCHIVES.md) «UXR-9.2». Comprobación nativa (apertura sin parpadeo, cambio de apariencia de macOS con el panel abierto) pendiente de David (M-16).

  **Entrega a la próxima sesión:** lista final de tokens, `createThemeController`/`appTheme` y cómo fija el tema una prueba.

- [x] **UXR-9.3 — Catálogo i18n tipado del panel (es + en).**

  **Dependencias:** UXR-9.1. **Plan:** [Diseño C](docs/plan/tema-e-idioma.md#c-i18n-del-panel-sin-librería-catálogo-tipado-coherente-con-textts). **Contexto:** ADR-041, regla 10 (cero `any`, `strict`).

  **Leer código:** `ui/src/text.ts` (todo), `time.ts`, `settings.ts`, `adoption.ts`, `consumers.ts`, `App.tsx` (L267, 324, 340, 407, 585), `views/ActivityView.tsx`, los 16 importadores de `text` (`grep -rn 'from "./text"' ui/src`), `ui/src/App.test.tsx` (helper `fakeBackend`/render), `ui/eslint.config.js`, `ui/index.html`, `ui/src/mock*.ts` y `sample.ts`.

  **Trabajo de esta sesión:** Crear `ui/src/i18n/{es,en,locale,format,provider}`: `es.ts` movido desde `text.ts` (tipo `Catalog = typeof es`), `en.ts: Catalog` completo y natural, `resolveLocale`, envoltorios `Intl` (plural, relativo, hora, número, lista) en lugar de `plural()`, ternarios `count === 1` y `toLocaleTimeString("es")`; `I18nProvider`/`useI18n()`; sustituir `import { text }` en los 16 archivos; mover a catálogo los literales sueltos (`settings.ts`, `adoption.ts`, 3 `aria-label`, `"Falló"`); `lang` del documento sincronizado; eliminar `text.ts`. Lenguaje inicial desde `?lang=` (con `navigator.language` de respaldo en desarrollo). Regla ESLint `no-restricted-syntax` (JSXText y `aria-label|title|placeholder|alt` con literal). Pruebas: paridad es↔en (claves y aridad), plurales/fechas en ambos locales, `resolveLocale`, helper de render fijado a `es` para la suite actual y una suite de humo en `en` por vista. Los textos que llegan del núcleo (Actividad, errores) quedan para UXR-9.4: en esta tarea se muestran como hoy.

  **Hecho cuando:** `grep` no encuentra español fuera de `i18n/es.ts` y los mocks/`sample.ts`; typecheck falla si falta una clave en `en`; las 115 pruebas existentes pasan sin reescribir sus consultas; cada pestaña se ve completa en `en`.

  **Verificación:** `pnpm` completo; `tools/check.sh full`; capturas es/en de cada pestaña en el navegador de desarrollo.

  **Commits previstos:** `refactor(ui): replace the text module with a typed catalog` → `feat(ui): add the english catalog and intl formatting`.

  **Entrega (2026-10-18):** ver [ARCHIVES](ARCHIVES.md) «UXR-9.3».

  **Entrega a la próxima sesión:** API de `useI18n`, cómo añadir un idioma y qué textos del núcleo siguen en español (insumo de 9.4).

- [x] **UXR-9.4 — Actividad como datos tipados.**

  **Dependencias:** UXR-9.3. **Plan:** [Diseño D](docs/plan/tema-e-idioma.md#d-texto-que-viene-del-núcleo--datos-tipados-evita-la-deuda). **Contexto:** ADR-041; CLI.md y los goldens no cambian. El resto del texto del núcleo pasa a UXR-9.7 y UXR-9.8 (mismo patrón, otros tipos).

  **Leer código:** `crates/devports-core/src/messages.rs` (`Details`, `event_facts`, `event_summary`, `messages/tests.rs`), `crates/devports-proto/src/views.rs` (`LogEntry`, `LogFacts`), `engine/actions.rs` (`log`), `ui/src/events.ts`, `ui/src/views/ActivityView.tsx`, `ui/src/i18n/{es,en}.ts` (`activity.events`).

  **Trabajo de esta sesión:** `LogEntry.facts` tipado (`#[serde(default)]`) leído del payload una sola vez junto con la frase en español (`Details`); `summary` se conserva para CLI/socket y como respaldo de un `kind` desconocido. El panel escribe cada frase con `activity.events[kind](contexto)` en es y en (`eventSentence`).

  **Hecho cuando:** con el panel en `en` ninguna entrada de Actividad sale en español salvo un `kind` que el panel no conoce; `tools/check.sh full` con goldens y `--json` intactos salvo el campo nuevo `facts` (documentado en CLI.md §6); bindings regenerados; un `kind` nuevo no rompe el panel.

  **Verificación:** `tools/check.sh full`; `pnpm` completo; pruebas de `event_facts`, `eventSentence` y de Actividad en inglés.

  **Commits previstos:** `refactor(core): send typed facts for every activity event` → `feat(ui): write the activity from typed facts`.

  **Entrega (2026-10-18):** ver [ARCHIVES](ARCHIVES.md) «UXR-9.4».

  **Entrega a la próxima sesión:** patrón para un evento nuevo: añadir su `kind` a `event_summary` y una entrada `activity.events.<kind>` en `es.ts` y `en.ts` (el compilador exige ambas).

- [x] **UXR-9.5 — Bandeja y notificaciones localizadas.**

  **Dependencias:** UXR-9.1. **Plan:** [Diseño E](docs/plan/tema-e-idioma.md#e-bandeja-y-notificaciones-rust-devports-app). **Contexto:** ADR-041, ADR-014 (notificaciones), ADR-025.3 y .7 (`unsafe` solo en tres archivos).

  **Leer código:** `crates/devports-app/src/{tray,notifications,host,integration,commands,main}.rs`, `Cargo.toml` de la app y `deny.toml`, `crates/devports-core/tests/architecture.rs`.

  **Trabajo de esta sesión:** `crates/devports-app/src/i18n.rs` con `Locale {Es, En}`, `resolve(pref, system)` vía `sys-locale` (sin `unsafe`; `cargo deny` verde) y catálogo por `match` exhaustivo (`enum Msg`) para el menú de la bandeja y su tooltip, los diálogos de `tray.rs`/`integration::tell`, los textos de `host.rs` y el título de «Extender 30 min». `set_preferences` reconstruye el menú y vuelve a registrar la categoría de notificación (idempotente) con el idioma nuevo. Sin archivos `unsafe` nuevos.

  **Hecho cuando:** cambiar el idioma actualiza la bandeja sin reiniciar; una notificación de vencimiento sale en el idioma elegido con su botón; añadir una variante a `Msg` sin traducirla no compila; pruebas de `resolve` (es-MX, en-GB, fr → respaldo, sistema vacío).

  **Verificación:** `tools/check.sh full` (incl. `cargo deny` y el test de `unsafe`); comprobación nativa de bandeja y una notificación por David en ambos idiomas.

  **Commits previstos:** `feat(app): localize the tray and notifications`.

  **Entrega (2026-10-18):** ver [ARCHIVES](ARCHIVES.md) «UXR-9.5». Comprobación nativa de bandeja y notificación pendiente de David (M-16).

  **Entrega a la próxima sesión:** cómo se reconstruye la bandeja y dónde añadir un `Msg`.

- [x] **UXR-9.6 — Ajustes de apariencia e idioma y cierre.**

  **Dependencias:** UXR-9.2, 9.3, 9.4 y 9.5 (9.7 y 9.8 no la bloquean). **Plan:** [Diseño F](docs/plan/tema-e-idioma.md#f-ui-de-ajustes) y Verificación global. **Contexto:** ADR-035/036 (el borrador de carpetas no cambia).

  **Leer código:** `ui/src/SettingsSheet.tsx`, `settings.ts`, `ui/src/hooks.ts`, `ui/src/App.tsx`, `ui/src/theme.ts`, `ui/src/i18n/`, `ui/src/api.ts`, `ui/src/App.test.tsx` (pruebas de Ajustes).

  **Trabajo de esta sesión:** Secciones «Apariencia» e «Idioma» al inicio de `SettingsSheet`: dos grupos de radio accesibles (Sistema/Claro/Oscuro; Sistema/Español/English con autónimos). Aplicación inmediata (sin operación ni vista previa) mediante `setPreferences`, actualización de `theme`/`lang` en vivo, reversión y aviso si falla el guardado; teclado y VoiceOver (`role="radiogroup"`). Recorrido completo y evidencia (capturas claro/oscuro × es/en de las cinco pestañas y las hojas; comprobación nativa por David). Cierre: ARCHIVES, SNAPSHOT, CHANGELOG `[Unreleased]` (`feat`), informe `docs/audits/2026-10-18-uxr-9.md`, `UI-REFERENCIA.md` y README al día.

  **Hecho cuando:** el cambio persiste tras cerrar y reabrir el panel y tras reiniciar la app; sin parpadeo; pruebas de la hoja (cambio, fallo con reversión, foco/teclado) con `// covers:`; todas las verificaciones del plan verdes; pendientes humanos (verificación nativa) documentados sin marcarlos aprobados.

  **Verificación:** `tools/check.sh full`; `pnpm` completo; `tools/install.sh` y recorrido nativo por David.

  **Commits previstos:** `feat(ui): add appearance and language to settings` → `docs: close uxr-9 with evidence`.

  **Entrega (2026-10-18):** [informe](docs/audits/2026-10-18-uxr-9.md) y [ARCHIVES](ARCHIVES.md) «UXR-9.6». Queda la comprobación nativa M-16 (a David) y las tareas UXR-9.7 y 9.8.

  **Entrega a la próxima sesión:** informe enlazado desde TASKS/SNAPSHOT; sin release ni push sin orden de David.

- [x] **UXR-9.7 — Errores y razones del núcleo como datos tipados (Ajustes, adopción, consumidores, comandos).**

  **Dependencias:** UXR-9.3 y UXR-9.4. **Plan:** [Diseño D](docs/plan/tema-e-idioma.md#d-texto-que-viene-del-núcleo--datos-tipados-evita-la-deuda). **Contexto:** ADR-041 punto 6; ADR-035/036 (flujos de Ajustes y adopción, sin cambios); CLI.md y goldens **no cambian**.

  **Leer código:** `crates/devports-core/src/{settings,uses,config,document}.rs`, `adopt/{review,apply}.rs` (todas las frases en español de `SettingsError`, `RootProblem`, `ScanFolders.reason`, `AdoptionError`, `AdoptionDestination.reason`, `ProposedService.review`, `AdoptionPreview.warnings`, `UsesError`, `ConsumerChoice.reason`), `engine/actions.rs` (`ActionError`), `crates/devports-app/src/{commands,operations}.rs` (los `Result<_, String>` y `OperationTargetResult.error`), `crates/devports-core/tests/bindings.rs`, `ui/src/{settings,adoption,consumers}.ts`, `ui/src/i18n/{es,en}.ts` (`errors`).

  **Trabajo de esta sesión:** Sustituir cada `message`/`reason: String` en español que llega al panel por una variante tipada con parámetros (`code` camelCase como `SettingsError`), dejando el detalle técnico de SO/archivo (rutas, `errno`, errores de YAML) en un campo `detail` que el panel muestra tal cual bajo el texto traducido. Un `CommandError { code, … }` único para los `Result<_, String>` de `commands.rs`; `ActionError` serializable (specta); errores de operación con código. El texto en español de `thiserror` (`#[error]`) se conserva para CLI, socket y registros. Catálogo `errors.*` en es y en y mapeo en `settings.ts`/`adoption.ts`/`consumers.ts`. Test de guardia en `bindings.rs`: los tipos exportados al panel no tienen campos de texto libre salvo `detail` y nombres puestos por el usuario (lista blanca revisada).

  **Hecho cuando:** con el panel en `en`, Ajustes (carpetas inválidas, `documentChanged`, no editable), adopción (destinos no elegibles, advertencias, campos inválidos) y consumidores no muestran español salvo `detail`; goldens del CLI byte a byte iguales; bindings sin deriva; pruebas por cada código nuevo en es y en.

  **Verificación:** `tools/check.sh full`; `pnpm` completo; recorrido en `en` con mocks de cada error.

  **Commits previstos:** `refactor(core): send typed reasons instead of sentences to the panel` → `refactor(ui): write core errors from typed reasons`.

  **Entrega (2026-10-18):** ver [ARCHIVES](ARCHIVES.md) «UXR-9.7».

  **Entrega a la próxima sesión:** lista de códigos y cómo añadir uno; qué texto del núcleo queda (UXR-9.8).

- [x] **UXR-9.8 — Avisos del núcleo y `stale` como datos tipados.**

  **Dependencias:** UXR-9.7. **Plan:** [Diseño D](docs/plan/tema-e-idioma.md#d-texto-que-viene-del-núcleo--datos-tipados-evita-la-deuda). **Contexto:** ADR-041 punto 6; MANIFIESTO.md (diagnósticos de manifiestos).

  **Leer código:** `crates/devports-core/src/{diagnostic,manifest,config,catalog}.rs` y `manifest/` (frases de diagnóstico con ruta y línea que llegan en `Snapshot.problems`), `InstanceView.stale` (`gitinfo.rs`/`engine`), `Snapshot.docker_error`, `ui/src/views/InstanceDetails.tsx`, `ui/src/StatusStrip.tsx`, `ui/src/i18n/`.

  **Trabajo de esta sesión:** `Snapshot.problems: Vec<String>` pasa a diagnósticos tipados (`code`, archivo, línea, parámetros, `detail` del analizador YAML); `InstanceView.stale: Option<String>` pasa a un dato (qué commit/fecha) en vez de una frase; `docker_error` conserva el texto técnico del motor como `detail`. El CLI, `ls --json` y `devports adopt` mantienen su texto: el cambio de contrato de `--json` (`problems`/`stale`) se documenta en CLI.md y se compatibiliza (campo antiguo intacto, campo tipado nuevo).

  **Hecho cuando:** con el panel en `en`, «Avisos del núcleo» y los detalles de una instancia no muestran frases en español; goldens y `--json` compatibles; pruebas por código de diagnóstico.

  **Verificación:** `tools/check.sh full`; `pnpm` completo.

  **Commits previstos:** `refactor(core): send typed diagnostics to the panel` → `refactor(ui): write the core warnings from typed diagnostics`.

  **Entrega (2026-10-18):** ver [ARCHIVES](ARCHIVES.md) «UXR-9.8». El panel ya no recibe frases del núcleo salvo las de la lista de `bindings.rs`.

  **Entrega a la próxima sesión:** con 9.7 y 9.8 el panel no recibe frases del núcleo; actualizar ADR-041 si el patrón cambió.

### Rediseño visual

Reemplazo de la presentación del panel por «el panel de sistema» ([ADR-042](docs/DECISIONES.md), [DESIGN.md](DESIGN.md), [plan](docs/plan/rediseno-visual.md)). Solo presentación: ningún texto, contrato ni flujo cambia. Mismas reglas de contexto que las tareas UXR-9 (leer `CLAUDE.md`, el plan y DESIGN.md; rama `dev`; sin push; `tools/check.sh full` y los scripts pnpm de `ui/`; cierre con `/commit-flow`).

- [x] **UXR-10.0 — Documentos del rediseño.**

  **Dependencias:** ninguna. **Plan:** [plan](docs/plan/rediseno-visual.md). **Hecho cuando:** PRODUCT.md, DESIGN.md, ADR-042 y el plan existen y se citan entre sí. **Commits previstos:** `docs(design): record adr-042 and the system design`.

- [x] **UXR-10.1 — Sistema: tokens y componentes base.**

  **Dependencias:** UXR-10.0. **Leer código:** `ui/src/{theme.css,styles.css,contrast.test.ts,theme.test.ts}`, `ui/src/views/shared-parts.tsx`, `docs/UI-REFERENCIA.md` §6. **Trabajo:** sustituir el conjunto de tokens por el de DESIGN.md en los dos temas (AA verificado); reescribir en `styles.css` los componentes base (`.group`, `.row`, encabezado de grupo, botón secundario/primario/destructivo, `tag` neutro, punto de estado, control segmentado, campo, pestañas) sin colores literales; retirar fundidos de entrada; test de coherencia: ningún token retirado, ningún color literal, sin clases `card green|amber|coral|blue`. **Hecho cuando:** `contrast.test.ts` y `theme.test.ts` pasan con la paleta nueva en ambos temas; la app compila y las vistas son legibles aunque aún no estén rediseñadas. **Commits:** `refactor(ui): replace the color tokens with the system palette` → `refactor(ui): rebuild the base components as groups and rows` → `test(ui): check the system tokens and the visual coherence`.

- [x] **UXR-10.2 — Vistas.**

  **Dependencias:** UXR-10.1. **Leer código:** `ui/src/views/*.tsx`, `ui/src/App.tsx`, `ui/src/StatusStrip.tsx`, `ui/src/model.ts`. **Trabajo:** Atención, Proyectos (ADR-039 intacta), Compartidos, Sin proyecto, Actividad y la franja de estado como grupos de filas; sin estilos en línea de margen o color; un punto de estado por fila; acciones con el botón único primario. **Hecho cuando:** las cinco vistas en claro y oscuro, es y en, a 380×520, sin recortes y con la misma gramática. **Commits:** `refactor(ui): lay out the views as grouped lists`.

- [x] **UXR-10.3 — Hojas y estados.**

  **Dependencias:** UXR-10.1. **Leer código:** `ui/src/{Modal,AdoptSheet,ConsumersSheet,IgnoreSheets,ClassifySheet,SettingsSheet,PreferencesSection,dialogs}.tsx`. **Trabajo:** hoja con group y velo, acciones fijas, confirmaciones con relleno rojo solo en lo destructivo, formularios con el campo del sistema, aviso/vacío/cargando en texto gris. **Hecho cuando:** todas las hojas comparten componentes y se ven en ambos temas e idiomas. **Commits:** `refactor(ui): restyle the sheets and states with the system`.

- [ ] **UXR-10.4 — Evidencia y cierre.** *(en curso: hechos el registro, `UI-REFERENCIA.md`, las comprobaciones en navegador y las 52 capturas de `docs/audits/evidencia/uxr-10/` (2026-11-19, navegador con datos de ejemplo); falta solo M-17 nativo, a David. No se marca `[x]` hasta que David lo confirme)*

  **Dependencias:** UXR-10.2 y UXR-10.3. **Trabajo:** capturas claro/oscuro × es/en de las cinco vistas y las hojas en `docs/audits/evidencia/uxr-10/`; `UI-REFERENCIA.md` §6 con el sistema nuevo; registro en ARCHIVES, SNAPSHOT y CHANGELOG; comprobación nativa M-17 (a David). **Commits:** `docs: close uxr-10 with evidence`.

### Pulido tras el uso real del panel (UXR-11)

Origen: revisión nativa del 2026-10-18 con la app instalada (panel 380×520, Docker apagado, tema claro, idioma en). Hallazgos: H1 la franja de Docker ocupa ~230 de 520 px en todas las pestañas y repite el error técnico crudo; H2 «Recent operations» no caduca y aparece en todas las pestañas; H3 la fila de un servicio compartido parte el texto monoespaciado y deja el puerto flotando; H4 la hora de Actividad se parte en dos líneas; H5 la ruta de un proyecto se corta sin ayuda; H6 el anillo de foco de las pestañas es cuadrado. Solo presentación y consumo de datos que el panel ya recibe: ningún contrato de Rust, ningún binding ni comando cambia. Mismas reglas de contexto que UXR-9/10 (leer `CLAUDE.md`, `DESIGN.md` y ADR-042; rama `dev`; sin push; `pnpm run typecheck && pnpm run lint && pnpm run format:check && pnpm test` en `ui/`; cierre con `/commit-flow`). Las tareas 11.1–11.5 son independientes entre sí; 11.6 las cierra. Reglas comunes: sin colores literales ni estilos en línea; texto nuevo en los dos catálogos `es.ts`/`en.ts` (el test de paridad debe seguir verde); cada prueba nueva lleva `// covers: ID`; sin banderas de compatibilidad ni código muerto: lo que se sustituye se borra.

- [x] **UXR-11.1 — Franja de Docker compacta (H1).**

  **Dependencias:** ninguna. **Leer código:** `ui/src/StatusStrip.tsx` (franja y `StatusDetails`), `ui/src/i18n/{es,en}.ts` (`status.dockerDown*`, `link.dockerDown`), `ui/src/App.tsx` (`onDetails` abre Ajustes), `ui/src/App.test.tsx`. **Trabajo:** la fila de Docker deja de mostrar el error técnico: queda punto, título, la frase de `dockerDownBody` y el botón «Detalles» (el mismo de las advertencias, abre la sección de estado de Ajustes, que ya muestra el motivo completo vía `StatusDetails`). `shortReason` y su límite se conservan solo si siguen en uso en `StatusDetails`. **Hecho cuando:** con `docker_error` presente, ninguna pestaña muestra el texto del error fuera de Ajustes; la franja mide una fila de dos líneas como máximo a 380 px; el botón abre Ajustes en la sección de estado; prueba que fija ambas cosas (franja sin error, Ajustes con error). **Commits:** `refactor(ui): move the docker error detail out of the status strip`.

- [x] **UXR-11.2 — Las operaciones terminadas caducan (H2).**

  **Dependencias:** ninguna. **Leer código:** `ui/src/hooks.ts` (`useOperations`), `ui/src/App.tsx` (sección «Recent operations»), `ui/src/hooks.test.ts*` o `App.test.tsx`. **Trabajo:** `useOperations` conserva todas las operaciones (la reintentabilidad y la deduplicación no cambian) pero expone cuáles se muestran: siempre las que están en cola, en curso, fallidas o parciales; las `succeeded` solo si llegaron en vivo por la suscripción en esta sesión del webview y no han pasado 6 s (constante con nombre, temporizador limpiado al desmontar y al cambiar `epoch`); las `succeeded` que llegan con la lectura inicial (`api.operations()`) nunca se muestran. La sección de `App.tsx` pinta solo las visibles y desaparece si no hay ninguna. **Hecho cuando:** abrir el panel con operaciones antiguas completadas no muestra la sección; una operación que termina mientras el panel está abierto se ve 6 s y se retira; una fallida sigue con su botón «Reintentar»; pruebas con reloj falso para cada caso (inicial, en vivo, fallida, desmontaje sin temporizadores colgados). **Commits:** `fix(ui): retire finished operations from the panel after a short while`.

- [x] **UXR-11.3 — Fila de servicio compartido en dos líneas estables (H3).**

  **Dependencias:** ninguna. **Leer código:** `ui/src/views/SharedView.tsx` (filas con `item-sub mono`), `ui/src/instance.ts` (`stateLabel`, `dotFor`), `ui/src/i18n/{es,en}.ts` (`instance.states.unknown`), `ui/src/styles.css` (`.item-sub`, `.item-end`, `.data`), pruebas que citen el texto. **Trabajo:** la línea secundaria pasa a dos fragmentos: origen (`docker · nombre`) en monoespaciado con `ellipsis`, y el estado y la antigüedad en texto normal; sin saltos dentro de un fragmento. `instance.states.unknown` se acorta a una frase que cabe en una línea («Not confirmed» / «Sin confirmar»), coherente con `projects.unconfirmed`. El puerto (`.data`) no se encoge ni se parte (`flex: none; white-space: nowrap`). **Hecho cuando:** con Docker apagado, la fila de `mysql` no parte el puerto ni deja huecos a 380 px en es y en; el resto de usos de `stateLabel` siguen legibles; pruebas actualizadas con el texto nuevo. **Commits:** `fix(ui): keep the shared service row on stable lines`.

- [x] **UXR-11.4 — Hora de Actividad en una línea (H4).**

  **Dependencias:** ninguna. **Leer código:** `ui/src/views/ActivityView.tsx` (`.log-row`), `ui/src/styles.css` (`.log-row`), `ui/src/i18n/format.ts` (`timeOfDay`). **Trabajo:** la primera columna de `.log-row` se dimensiona por su contenido (`max-content`), `white-space: nowrap` y cifras tabulares, de modo que «06:01 PM» y «18:01» nunca se parten ni empujan la etiqueta; las columnas siguen alineadas entre filas porque todas las horas tienen el mismo ancho en cada idioma. **Hecho cuando:** en es y en, a 380 px, ninguna hora ocupa dos líneas y la etiqueta de estado no se recorta («Reclassified», «Reclasificado»); comprobación en navegador de ambos idiomas y tema claro/oscuro. **Commits:** `fix(ui): keep the activity time on one line`.

- [x] **UXR-11.5 — Ruta de proyecto legible y completa a demanda (H5).**

  **Dependencias:** ninguna. **Leer código:** `ui/src/views/ProjectsView.tsx` (`shortPath`, fila de proyecto), `ui/src/styles.css` (`.ellipsis`). **Trabajo:** la línea secundaria del proyecto separa ruta y rama en dos elementos: la ruta se trunca con puntos suspensivos y lleva `title` con la ruta completa (`node.summary.root`); la rama no se encoge. `shortPath` sigue siendo una función pura y recibe una prueba (raíz con barra final, una sola parte, vacía). **Hecho cuando:** `ci4-website-starter/ci4-website-suite · dev` conserva siempre la rama visible y expone la ruta completa al pasar el cursor; prueba de la función y de que el `title` coincide con la raíz. **Commits:** `fix(ui): keep the branch visible and the full path on hover in project rows`.

- [x] **UXR-11.6 — Anillo de foco de las pestañas (H6).**

  **Dependencias:** ninguna. **Leer código:** `ui/src/styles.css` (`.tab`, `:focus-visible` global), `docs/UI-REFERENCIA.md` §6. **Trabajo:** el foco de teclado de `.tab` usa el mismo radio y desplazamiento negativo que el resto de controles, sin invadir el borde del panel; el mismo token de color del sistema. **Hecho cuando:** con Tab del teclado, el anillo es redondeado y queda dentro de la pestaña en ambos temas; sin colores literales. **Commits:** `fix(ui): round the focus ring of the tab bar`.

- [x] **UXR-11.7 — Comprobación nativa y cierre.**

  **Dependencias:** UXR-11.1 a 11.6. **Trabajo:** `tools/check.sh full` y los cuatro scripts pnpm en verde; reinstalar con `tools/install.sh` y comprobar en la app nativa (clic en la bandeja con `osascript` + `screencapture`, ver `memory` «native-panel-access») las cinco pestañas con Docker apagado, en es y en; capturas en `docs/audits/evidencia/uxr-11/`; `UI-REFERENCIA.md` y DESIGN.md solo si cambia una regla; entradas en ARCHIVES, SNAPSHOT y CHANGELOG (`fix`), sin inventar versión. Solo recursos propios. **Commits:** `docs: close uxr-11 with evidence`.

### Docker opcional (UXR-12)

<a id="docker-opcional"></a>

Origen: pregunta de David del 2026-10-18: quien no usa Docker (o lo tiene apagado sin nada declarado en él) ve «Docker no responde» en todas las pestañas sin poder resolverlo. Plan y alternativas descartadas: [plan](docs/plan/docker-opcional.md); decisión: ADR-043. Solo `ui/`: ningún cambio de Rust, `proto`, bindings, base de datos ni comandos de Tauri. Reglas de contexto de UXR-9/10/11 (leer `CLAUDE.md`, el plan y ADR-043; rama `dev`; sin push; `pnpm run typecheck && pnpm run lint && pnpm run format:check && pnpm test` en `ui/`; cierre con `/commit-flow`). Regla común: texto nuevo en `es.ts` y `en.ts` (el test de paridad sigue verde); cada prueba nueva lleva `// covers: ID`; sin banderas ni código muerto.

- [x] **UXR-12.0 — Plan, ADR-043 y fichas.**

  **Dependencias:** ninguna. **Hecho cuando:** `docs/plan/docker-opcional.md`, ADR-043 y estas fichas existen y se citan entre sí. **Commits:** `docs: plan the optional docker notice`.

- [x] **UXR-12.1 — La franja de Docker solo aparece si algo la necesita.**

  **Dependencias:** UXR-12.0. **Leer código:** `ui/src/StatusStrip.tsx` (`dockerDown`), `ui/src/model.ts`, `ui/src/types.ts` (`InstanceState` incluye `"unknown"`), `crates/devports-core/src/engine/views.rs` (líneas ~310–325 y ~620–630: `unknown` solo por contenedor declarado con Docker inalcanzable), `ui/src/App.test.tsx` (prueba «says Docker is unreachable on every tab…»), `ui/src/sample.ts`. **Trabajo:** función pura `dockerAffected(snapshot): number` en `model.ts` (cuenta instancias con `state === "unknown"`). `StatusStrip` muestra la franja de Docker solo si `!docker_reachable && docker_error !== null && dockerAffected > 0`; el texto del cuerpo pasa a decir cuántos servicios afecta (clave nueva con plural en ambos catálogos, p. ej. «1 servicio no se puede comprobar» / «3 servicios no se pueden comprobar») antes de la frase actual. **Hecho cuando:** con `docker_error` y sin instancias `unknown` no hay franja en ninguna pestaña; con una instancia `unknown` aparece con el conteo; al volver `docker_reachable` desaparece; pruebas de `dockerAffected` (0, 1, varias, otros estados no cuentan) y de las tres situaciones en `App.test.tsx`. **Commits:** `fix(ui): show the docker notice only when a declared service needs it`.

- [x] **UXR-12.2 — Configuración dice la verdad sobre Docker.**

  **Dependencias:** UXR-12.1. **Leer código:** `ui/src/StatusStrip.tsx` (`StatusDetails`), `ui/src/i18n/{es,en}.ts` (`link.dockerOk`, `link.dockerDown`). **Trabajo:** con Docker sin responder y `dockerAffected === 0`, la línea «Docker» de la sección de estado dice una frase neutra («No responde · ningún servicio declarado lo usa» / «Not responding · no declared service uses it»), sin el motivo técnico en rojo; con servicios afectados conserva «No responde: motivo». **Hecho cuando:** las dos variantes se ven en es y en; pruebas que fijan ambas. **Commits:** `fix(ui): say in settings that docker is simply not in use`.

- [x] **UXR-12.3 — Verificación nativa, primera apertura y cierre.**

  **Dependencias:** UXR-12.1 y 12.2. **Trabajo:** `pnpm` completo y `tools/check.sh full`; reinstalar con `tools/install.sh` y comprobar en la app nativa (ver `memory` «native-panel-access»; clic real con CGEvent en el icono) con Docker apagado y servicios `unknown` declarados (franja con conteo) y, con una copia temporal de la configuración propia, sin ninguno (sin franja); restaurar lo tocado. Capturas en `docs/audits/evidencia/uxr-12/`. Documentar en `docs/PRD.md` o `docs/ARQUITECTURA.md` (donde se describe el panel) la regla de ADR-043 y el comportamiento de primera apertura del plan. Registro en ARCHIVES, SNAPSHOT y CHANGELOG (`fix`). **Commits:** `docs: close uxr-12 with evidence`.

### Robustez y deuda técnica (ROB)

<a id="robustez-y-deuda"></a>

Origen: auditoría del 2026-11-04, todos los hallazgos aprobados por David. Plan, hechos medidos, reglas para gastar poco contexto y orden: [plan](docs/plan/robustez-y-deuda.md) (**leerlo entero la primera vez; después basta su sección «Reglas para ejecutar» y la ficha**). Reglas comunes: rama `dev`, sin push, cierre con `/commit-flow`; verificación al final con `tools/check.sh full` y, en `ui/`, `pnpm run typecheck && pnpm run lint && pnpm run format:check && pnpm test`; cada prueba nueva con `// covers: ROB-x.y`; texto nuevo en `es.ts` y `en.ts`; sin código muerto ni banderas de compatibilidad. Los refactores (ROB-3) **no cambian comportamiento**: mismo número y nombres de pruebas, aserciones intactas. No tocar `.devports.yml` ni los servicios reales de David.

- [x] **ROB-1.1 — Borrar el archivo basura y evitar que vuelva.**

  **Dependencias:** ninguna. **Leer código:** `.gitignore`; `git ls-files | grep -- '-E$'`. **Trabajo:** `git rm crates/devports-core/src/engine/tests.rs-E` (residuo de `sed -i` en macOS; comprobar antes que no lo referencia ningún `mod`/`include`), y añadir `*-E` y `*.orig` bajo un comentario en `.gitignore`. **Hecho cuando:** `git ls-files | grep -E -- '-E$|\.orig$'` no devuelve nada; `cargo test --workspace` igual que antes. **Commits:** `chore: remove a stray sed backup and ignore its pattern`.

- [x] **ROB-1.2 — Pruebas de interfaz más rápidas.**

  **Dependencias:** ninguna. **Leer código:** `ui/vite.config.ts` (bloque `test`), `ui/vitest.setup.ts`. **Trabajo:** probar `isolate: false` (o `pool: 'vmThreads'`) para no crear jsdom 17 veces (hoy 14 s de 25 s); confirmar que no hay estado compartido corriendo la suite 3 veces con `pnpm vitest run --sequence.shuffle`. Si alguna falla por estado global, corregir el estado (no la prueba) o volver al ajuste anterior y dejar escrito el motivo en el plan. **Hecho cuando:** `pnpm test` tarda menos de la mitad (anotar antes/después en ARCHIVES) y pasa en 3 órdenes aleatorios; mismo número de pruebas. **Commits:** `test(ui): share one jsdom between test files`.

- [x] **ROB-1.3 — Destino del `.devports.yml` de la raíz.**

  **Dependencias:** ninguna. **Leer código:** `.gitignore`, `.devports.yml` (sin versionar), plan §ROB-1. **Trabajo:** ignorarlo con una entrada comentada («manifiesto local del mantenedor: lleva rutas de su usuario») sin borrar el archivo ni editar su contenido. **Hecho cuando:** `git status` ya no lo lista y el archivo sigue en disco intacto. **Commits:** `chore: ignore the maintainer's local manifest`.

- [x] **ROB-2.1 — Acotar los lints silenciados del motor.**

  **Dependencias:** ROB-5.1 (red de seguridad). **Leer código:** `crates/devports-core/src/engine.rs` (líneas 14–25, el `#![allow(...)]`), `clippy.toml`. **Trabajo:** quitar el `allow` de módulo y resolver cada aviso: corregir si es barato (p. ej. extraer pasos con nombre para `too_many_lines`, pasar referencias donde `needless_pass_by_value` lo pida) o `#[allow(lint, reason = "…")]` sobre la función concreta. No reescribir lógica del motor por estilo. **Hecho cuando:** `grep -rn '#!\[allow' crates/devports-core/src` solo muestra `platform/macos.rs`; `cargo clippy --workspace --all-targets -- -D warnings` en verde; pruebas del motor intactas. **Commits:** `refactor(core): scope the engine lint exceptions to the functions that need them`.

- [x] **ROB-3.1 — Partir `operations.rs` de la app.**

  **Dependencias:** ROB-2.1. **Leer código:** `crates/devports-app/src/operations.rs` por tramos: tipos (líneas ~27–230), `OperationStore` (~230–450), fallos (~459–535), `validate/aggregate` (~534–660), `spawn` y `consumer_*` (~661–830), `tests` (~832+). **Trabajo:** convertirlo en carpeta `operations/` con `types.rs`, `store.rs`, `failure.rs`, `validate.rs`, `runner.rs`, `tests.rs` y un `operations.rs` (o `mod.rs`) que reexporta la API pública actual sin cambios (ningún consumidor edita sus `use`). **Hecho cuando:** ningún archivo de producción supera ~500 líneas; `git diff -M --stat` muestra movimientos; mismas pruebas y nombres; `commands.rs` y `host.rs` compilan sin cambios. **Commits:** `refactor(app): split the operations module by responsibility`.

- [x] **ROB-3.2 — Partir `runtime.rs` del núcleo.**

  **Dependencias:** ROB-2.1. **Leer código:** `crates/devports-core/src/runtime.rs` (cabecera 1–76, `Snapshot` ~144, `Msg` ~227, `CoreHandle` ~268–475, `Core` ~501–645, `Actor` ~680–1010, `scan_host` ~1015, `supervise_docker` ~1038, `watch_catalog` ~1126, `probe_health` ~1172) y los módulos hermanos en `runtime/`. **Trabajo:** mover `Actor`, `CoreHandle` y las cuatro tareas a `runtime/{actor,handle,scan,docker_supervisor,catalog_watch,health}.rs`, dejando en `runtime.rs` la cabecera de documentación, `Core`, `Snapshot`, `CoreOptions`, `RuntimeError` y `Msg`; API pública y rutas `devports_core::runtime::*` idénticas. **Hecho cuando:** ningún archivo supera ~500 líneas de producción; las pruebas de integración (`crates/devports-core/tests/`) pasan sin editarlas; `bindings.ts` sin cambios. **Commits:** `refactor(core): split the runtime into one file per task`.

- [x] **ROB-3.3 — Partir `App.tsx` y `hooks.ts`.**

  **Dependencias:** ROB-2.1. **Leer código:** `ui/src/App.tsx` (composición, barra de pestañas, sección de operaciones), `ui/src/hooks.ts` (un hook por bloque), `docs/MAPA-DEL-CODIGO.md` §7 para la convención. **Trabajo:** cada hook a `ui/src/hooks/use<Nombre>.ts` (con `hooks/index.ts` reexportando para no cambiar imports ajenos), y de `App.tsx` extraer la barra de pestañas y la sección de operaciones a componentes propios; `App.tsx` queda como composición y enrutado. **Hecho cuando:** `App.tsx` y cada archivo de `hooks/` ≤ ~350 líneas; `pnpm test` con el mismo número de pruebas y sin editar aserciones; sin cambios en estilos ni catálogos. **Commits:** `refactor(ui): split app and hooks into focused files`.

- [x] **ROB-3.4 — Partir `App.test.tsx`.**

  **Dependencias:** ROB-3.3. **Leer código:** `ui/src/App.test.tsx` por `describe` (líneas ~204, 1439, 1758, 1805, 1821, 1896) y `fakeBackend` (~30). **Trabajo:** crear `ui/src/test-utils.tsx` con `fakeBackend` y ayudantes (`tab`, etc.) y un archivo por `describe` (`panel.test.tsx`, `core-unreachable.test.tsx`, `english.test.tsx`, `activity.test.tsx`, `appearance.test.tsx`, `reasons-in-english.test.tsx`); partir además el `describe` principal (≈1.200 líneas) por pestaña si queda por encima de ~600 líneas. **Hecho cuando:** ningún archivo de prueba supera ~600 líneas; mismo número de pruebas y mismos nombres; los `// covers:` se conservan. **Commits:** `test(ui): split the panel tests by area`.

- [x] **ROB-3.5 — Partir las pruebas del motor.**

  **Dependencias:** ROB-2.1 y ROB-1.1. **Leer código:** `crates/devports-core/src/engine/tests.rs` (nombres de prueba con `grep -n "^fn "`; ayudantes al inicio, `occupy`/`is_free` ~30) y `engine/scenarios.rs`. **Trabajo:** convertir en `engine/tests/` con `mod.rs` (ayudantes compartidos) y archivos por tema: `run.rs`, `binding.rs`, `leases.rs`, `views.rs`, `adoption.rs`, `ignore.rs`, `scenarios.rs` (agrupando por el prefijo/tema de cada prueba). **Hecho cuando:** ningún archivo supera ~600 líneas; `cargo test -p devports-core --lib` con idéntica cuenta y nombres (comparar `cargo test -- --list` antes y después); `tools/check_matrix.py` sigue en verde. **Commits:** `test(core): split the engine tests by topic`.

- [x] **ROB-4.1 — Controles de al menos 32 px.**

  **Dependencias:** ninguna (si tocan `App.tsx`, después de ROB-3.3). **Leer código:** `ui/src/styles.css` (`.tabs` ~89, botones de ajustes y segmentados ~441/769), `ui/src/views/ActivityView.tsx` (filtros Todo/Rechazos/Temporales/Alertas), `ui/src/icons.tsx`, `DESIGN.md`. **Trabajo:** subir el área de pulsación de la rueda de Configuración (26×26) y de los filtros de Actividad (24 px de alto) a ≥ 32 px con `min-height`/`padding`, sin agrandar el dibujo ni alterar el resto de la densidad; sin estilos en línea ni colores literales. Prueba que recorre `button, [role=tab]` y falla bajo 32 px de área (medida por clase/token, ya que jsdom no calcula layout: comprobar la regla CSS). **Hecho cuando:** ningún control interactivo fuera de campos de texto queda bajo 32 px en el navegador a 380 y 800 px (medir con el fragmento de `getBoundingClientRect` del plan); prueba nueva en verde; capturas antes/después en `docs/audits/evidencia/rob-4/`. **Commits:** `fix(ui): give small controls a comfortable hit area`.

- [x] **ROB-4.2 — «Detener los N» dice qué se detiene.**

  **Dependencias:** ninguna (si toca `App.tsx`, después de ROB-3.3). **Leer código:** `ui/src/views/AttentionView.tsx` (grupo de duplicados y `stopAll`), `ui/src/dialogs.tsx` (diálogo de confirmación), `ui/src/i18n/{es,en}.ts` (`stopAll`), `ui/src/actions.ts`. **Trabajo:** antes de ejecutar, la confirmación lista las instancias que se detendrán (puerto y referencia) y dice cuál se conserva; sin cambiar el contrato con el núcleo ni los textos de «Conservar». **Hecho cuando:** con dos duplicados, la confirmación nombra ambos y la principal conservada, en es y en; prueba que lo fija; los demás flujos de detención no cambian. **Commits:** `fix(ui): name the instances before stopping duplicates`.

- [x] **ROB-4.3 — Ningún botón deshabilitado sin motivo (adopción).**

  **Dependencias:** ninguna. **Leer código:** `ui/src/AdoptSheet.tsx` (`choice()` ~líneas 160–185, rama `options` ~230–270), `ui/src/adoption.ts` (`adoptionMessage`), `ui/src/i18n/{es,en}.ts` (razones de adopción), `crates/devports-core/src/adopt/review.rs` (`Unsuitability`, `prepare`). **Trabajo:** auditar cada `Unsuitability` y `FileProblem` (incluido `FileInvalid{PortTaken}`): todas deben tener frase en es y en que diga qué pasa **y qué hacer**; si un botón queda deshabilitado con `reason` vacío o `options` sin cargar, mostrar un estado explícito («Comprobando destinos…» / «No se pudo comprobar: Reintentar»). Para `PortTaken`: «ese puerto ya es del servicio X de este proyecto; si es el mismo servidor, revisa su `match`». **Hecho cuando:** prueba que recorre todas las variantes y exige texto no vacío en ambos idiomas; ningún `disabled` de la hoja queda sin frase visible en las pruebas de interfaz; bindings regenerados solo si cambia el contrato (no debería). **Commits:** `fix(ui): always say why an adoption choice is unavailable`.

- [ ] **ROB-4.4 — Lista de comprobación nativa de claro, contraste y VoiceOver (HUMANO).** *(lista creada en `docs/audits/evidencia/rob-4/lista-nativa.md`; falta el resultado de David)*

  **Dependencias:** ROB-4.1 a 4.3. **Trabajo:** dejar en `docs/audits/evidencia/rob-4/lista-nativa.md` los pasos para que David revise en la app instalada: modo claro y oscuro en cada pestaña, foco por teclado, VoiceOver en Atención/Proyectos/Adoptar, y tamaño de pulsación real; registrar el resultado que David indique. No marcar `[x]` sin su resultado. **Hecho cuando:** lista creada y resultado de David anotado en ARCHIVES. **Commits:** `docs: add the native accessibility checklist`.

- [x] **ROB-5.1 — Regresiones con manifiestos reales.**

  **Dependencias:** ninguna (**hacerla primero**). **Leer código:** `crates/devports-core/src/catalog.rs` (`classify`, tests desde ~330, ayudantes `project`/`process`), `fingerprint.rs` (tests U-01), `adopt/review/tests.rs` (ayudante que construye `AdoptionContext`, líneas 1–30), `engine/views.rs` (Principal/duplicado), `docs/MANIFIESTO.md` §3. **Trabajo:** fixtures anonimizadas (sin rutas ni nombres de David) de un manifiesto con dos servicios de igual `match` y `cwd` y distinto puerto (como `teatromuseo`); pruebas de: (a) el mismo comando con `127.0.0.1` y con `localhost` reconoce el mismo servicio; (b) con dos servicios de igual `match`, el puerto desempata (`classify`) y un tercer proceso sin puerto declarado es ambiguo, nunca aleatorio; (c) adopción de un proceso cuyo puerto es de un servicio ya declarado devuelve `PortTaken` y **no** lo hace cuando el servicio sí coincide (queda reconocido, no huérfano). **Hecho cuando:** las pruebas existen, fallan si se revierte `2be1d74` (comprobarlo una vez con `git stash`/revert local y restaurar) y pasan ahora. **Commits:** `test(core): cover real-world manifests with same-command services`.

- [x] **ROB-5.2 — `devports doctor`: por qué no coincide.**

  **Dependencias:** ROB-3.2 y ROB-5.1. **Leer código:** `docs/DECISIONES.md` (ADR-009 y el formato de un ADR; el último es ADR-043), `docs/CLI.md`, `crates/devports-proto/src/lib.rs` (`Op`), `crates/devports-core/src/ipc.rs` y `runtime/handle.rs` (despacho de `Op`), `crates/devports-cli/src/main.rs`. **Trabajo:** primero **ADR-044** (operación de solo lectura `doctor`: raíces y profundidad, proyectos y problemas de manifiesto, y para un `--port`/`--pid` la huella observada frente al `match` de cada servicio candidato y el motivo del descarte; sin tokens ni datos que `ls --all` no muestre; actualizar la regla 6 de `CLAUDE.md` y MAPA §5). Después `Op::Doctor` en `proto`, la respuesta en el núcleo (el engine ya tiene la información; no crear procesos ni leer disco desde él), el subcomando `devports doctor [--port N | --pid N] [--json]` con salida en español y códigos en `CLI.md`. **Hecho cuando:** `devports doctor --port <puerto>` explica en una frase por qué un proceso es «sin registrar» (huella distinta, `cwd` fuera del servicio, proyecto fuera de alcance o puerto de otro servicio); pruebas de proto, núcleo, CLI (golden) y que el CLI sigue sin depender del núcleo; `tools/check_matrix.py` en verde con filas nuevas en `PRUEBAS.md` si aplica. **Commits:** `docs: record adr-044 for the read-only doctor request`, `feat(proto): add the doctor request`, `feat(core): answer doctor from the engine state`, `feat(cli): add devports doctor`, `docs: document devports doctor`.

- [x] **ROB-5.3 — Proyecto fuera de alcance, visible en el panel.**

  **Dependencias:** ROB-5.2 y ROB-3.2. **Leer código:** `crates/devports-core/src/discovery.rs` (`includes_directory`, `default_roots`), `runtime/scan.rs` (o `runtime.rs::scan_host` si no se movió), `diagnostic.rs` y `reasons.rs` (patrón de razón tipada), `crates/devports-core/src/adopt/review.rs` (`Unsuitability::OutOfScanScope`), `ui/src/reasons.ts`, `ui/src/views/OrphansView.tsx`, `ui/src/i18n/{es,en}.ts`. **Trabajo:** el escáner busca, para cada huérfano con `cwd` fuera de proyectos conocidos, un ancestro con `.devports.yml` (sin salir del `$HOME`, tope de niveles, sin seguir enlaces, una vez por observación y con caché por carpeta) y, si existe y no está en el catálogo, adjunta una razón tipada `ManifestOutOfScope { path }` a la vista; el panel la muestra bajo la fila y en el detalle con la acción «Añadir carpeta en Ajustes». Regenerar `bindings.ts`. **Hecho cuando:** un servidor lanzado en una carpeta con manifiesto fuera de `~/developer` muestra el aviso en es y en; sin manifiesto ancestro no hay aviso; el costo del escaneo no sube (`tools/measure.sh` o `examples/scan_cost.rs` sin regresión notable, anotar cifras); pruebas de núcleo y de interfaz. **Commits:** `feat(core): flag orphans that sit inside an unscanned project`, `feat(ui): show the unscanned project notice`.

- [ ] **ROB-5.4 — Aviso de cambio de dirección en Actividad (opcional, [P]).** *(pendiente de la decisión de David; no construir antes)*

  **Dependencias:** ROB-5.1. **Trabajo:** **antes de construir, preguntar a David** si quiere esta señal (puede ser ruido). Si sí: cuando una instancia vinculada a un servicio se observa con otra dirección local que la vez anterior, añadir un evento informativo a la bitácora («`api` ahora escucha en `127.0.0.1:8192`, antes `localhost:8192`»), sin notificación del sistema; tipo de evento nuevo en `proto`/`store` con migración versionada y texto en `messages.rs` y `reasons`/i18n. Si no, cerrar como descartada y registrar el motivo. **Hecho cuando:** David decidió; si se construye, pruebas con reloj y fuentes falsas, migración probada sobre una base existente. **Commits:** `feat(core): log when a service changes its local address` (solo si se construye).

- [x] **ROB-6.1 — Cierre del plan ROB.**

  **Dependencias:** todas las ROB (4.4 y 5.4 pueden cerrarse con resultado «descartada/pendiente de David» registrado). **Trabajo:** actualizar `docs/MAPA-DEL-CODIGO.md` (módulos nuevos de `operations/`, `runtime/`, `hooks/`, `engine/tests/`, `doctor`), `docs/PRUEBAS.md` si se añadieron filas, `CHANGELOG` (`feat/fix` ya registrados en cada tarea; revisar que no falte ninguno), `SNAPSHOT.md` y una entrada resumen en `ARCHIVES.md` con el antes/después de líneas por archivo y tiempo de `pnpm test`; recordar que G1 sigue siendo humana. **Hecho cuando:** `tools/check.sh full` y todo `pnpm` en verde; MAPA sin referencias a archivos que ya no existen (`grep` de cada ruta citada). **Commits:** `docs: close the robustness plan with evidence`.

### Inicio de una sesión dedicada

Indicar «Ejecuta UXR-3.1 de TASKS.md, siguiendo sus dependencias, contexto y registro de entrega» basta para elegir una unidad. Sustituir el ID por la tarea deseada; no es necesario recuperar este chat. La sesión lee la ficha y sus fuentes antes de actuar. El orden sugerido es el de las fichas, saltando solo tareas bloqueadas por evidencia externa; no ejecutar una tarea sin sus dependencias técnicas.

---

## Fase B — Cimientos del repositorio

- [x] **B-1 — Repositorio, ramas y `.gitignore`.** *Deps:* ninguna. *Lee:* `~/Developer/AGENTS.md`.
  `git init -b main`; `.gitignore` (`target/`, `node_modules/`, `.DS_Store`, `brag-output/`, `.claude/settings.local.json`, `*.db`, `dist/`); commit único en `main` y `git checkout -b dev`. No hay remoto.
  *Hecho cuando:* `git branch -a` muestra `main` (1 commit) y `dev`; `brag-output/` no aparece en `git status`.
  → `chore: initialize repository` (en `main`, única excepción) · `chore(gitignore): ignore build output, brag renders and local settings` (en `dev`)

- [x] **B-2 — Saneamiento de docs y ADR-023/024/025.** *Deps:* B-1. *Lee:* `docs/DECISIONES.md`, `CLI.md`, `ARQUITECTURA.md`, `PRUEBAS.md`, `ROADMAP.md`, `PRD.md`, `UI-REFERENCIA.md`, `SNAPSHOT.md`, `ASSET.md`.
  Registrar **ADR-023** (`--replace` eliminado de v1), **ADR-024** (Principal de hecho + raíz `~/developer` confirmadas) y dejar **ADR-025** como reservado para las decisiones de T0.1. Eliminar toda referencia a `--replace`/código 15/`approvals`/`replace_*`/U-12/I-12 en los 7 documentos; cerrar puntos abiertos 1, 3, 4 en DECISIONES; corregir la ruta `assets/devports/tools` en SNAPSHOT; renumeración de T1.11 → «Salud». Añadir a `docs/ARQUITECTURA.md` §10 las cotas del IPC (1 MiB, timeouts) y la nota de longitud del socket.
  *Hecho cuando:* `grep -rniE "replace|approvals|codigo 15|código 15" docs/` solo encuentra la sección de «Decisiones reemplazadas»/ADR-023.
  → `docs(decisions): record adr-023 and adr-024 and drop --replace from v1` · `docs: align cli, architecture, tests and roadmap with adr-023`

- [x] **B-3 — Documentos de continuidad.** *Deps:* B-1. 
  Crear `CLAUDE.md` (contenido: Apéndice B), `TASKS.md` (este archivo), `ARCHIVES.md` (vacío con plantilla de evidencia), `CHANGELOG.md` (`## [Unreleased]`), `.editorconfig` (4 espacios Rust, 2 JS/TS, LF), `README.md` mínimo.
  *Hecho cuando:* una sesión nueva puede arrancar leyendo solo `CLAUDE.md` + `TASKS.md`.
  → `docs: add agent context, task queue and changelog`

- [x] **B-4 — Hooks de git versionados.** *Deps:* B-1, B-3 (para validar los textos). *Referencia:* `~/Developer/Tauri/GitCanvas/{pre-commit,commit-msg,pre-push,scripts/install-git-hooks.sh}`.
  Adaptar: `commit-msg` (formato Conventional Commits, tipos permitidos, una línea, sin trailers ni menciones a Claude/AI/Anthropic); `pre-commit` (`cargo fmt --check` si existe workspace; eslint/prettier solo sobre staged cuando exista `ui/`); `pre-push` ligero; `scripts/install-git-hooks.sh`.
  *Hecho cuando:* un mensaje con `Co-Authored-By` o mayúscula tras los dos puntos es rechazado; uno válido pasa.
  → `chore(hooks): add commit-msg and pre-commit hooks with installer`

## H0 — Endurecimiento de los hallazgos de la Fase 0 (hecho)

- [x] **H0 — Resolver los hallazgos con soluciones definitivas.** Comparación de programas por familia; política de dependencias solo macOS; reloj inyectable y guarda del panel probada; esquinas redondeadas y panel sin destello con API pública; almacén web no persistente (49 a ~41 MB); `UNUserNotificationCenter` en lugar del plugin obsoleto; política de procesos corregida. Evidencia en `ARCHIVES.md`. Lo que **no** se puede cerrar sin una persona (anclaje bajo el ícono, aceptar el permiso y pulsar el botón) quedó como comprobación manual en `docs/verificacion-fase0.md`.

## Semana 0 — Línea base (HUMANO, en paralelo desde hoy)

- [x] **S0 — Medir la línea base.** *Sustituida por ADR-026:* la puerta G0 se omitió y el criterio (duplicados a la mitad, ≥3 aperturas al día) se evalúa en G1/G2 con la app en uso real; `tools/baseline.sh` sigue disponible si se quiere la cifra de «antes» (la sonda temporal `devports-probe` se retiró en T1.10).

---

## Fase 0 — Sondeo en la Mac (puerta G0)

- [x] **T0.1 — Workspace de Cargo, lints, toolchain y CI mínimo.** *Deps:* B-4. *Lee:* ARQUITECTURA §2, §3; GitCanvas `Cargo.toml`, `clippy.toml`, `rust-toolchain.toml`, `.github/workflows/*`.
  Crear `Cargo.toml` (workspace, `resolver = "2"`, `[workspace.lints]` igual que GitCanvas, `publish = false`, sin licencia hasta ADR-020), `rust-toolchain.toml` (1.98.1), `clippy.toml` (`disallowed-methods` con excepción documentada para `process_spawn`), `deny.toml`, los 4 crates mínimos (`proto`, `core`, `cli`, `app` placeholder compilable), `.github/workflows/{dev-check,quality}.yml` (ubuntu en push a `dev`; ubuntu+macOS en PR a `main`; **sin Windows**). Escribir **ADR-025**: concurrencia por actor, política de `unsafe`/`Command`, `rusqlite`, `bollard`, texto centralizado.
  *Reglas verificables:* `devports-core` no depende de `tauri`; `devports-cli` no depende de `core` ni `tauri` (test que inspecciona `cargo metadata`).
  *Hecho cuando:* `cargo build/clippy/test --workspace` verdes local y en CI; el test de dependencias falla si se rompe la regla.
  → `build: add cargo workspace with proto, core, cli and app crates` · `ci: add dev-check and quality workflows` · `docs(adr): record adr-025 core concurrency and platform boundaries`

- [x] **T0.2 — `ProcessSource` de macOS y `devports ls` de solo lectura.** *Deps:* T0.1. *Lee:* ARQUITECTURA §3-4, CLI §4. *Verifica:* V1, V2, V3.
  Trait `ProcessSource` + `platform::macos` (libproc: PIDs del uid, FDs, sockets TCP LISTEN, cwd, argv vía `KERN_PROCARGS2`, `(pid,start_time,ppid,pgid,uid)`). `devports ls` sin núcleo que escanea localmente y **registra cada invocación** en `~/.devports-baseline/opens.log`. Medir costo (CPU/ms) del escaneo; si supera presupuesto, implementar Plan B `lsof` detrás del mismo trait.
  *Hecho cuando:* `ls` lista `php -S`, `node`, `python -m http.server` lanzados por la prueba con cwd/argv correctos sin privilegios; medición registrada. *Pruebas:* fuente falsa (U), integración real macOS (I-02 parcial).
  → `feat(core): add macos process source on libproc` · `feat(cli): add read-only ls with baseline open log`

- [x] **T0.3 — Descubrimiento de manifiestos y mapeo proceso→proyecto.** *Deps:* T0.2. *Lee:* MANIFIESTO §3, §7. *Verifica:* V11.
  Recorrido de raíces (3 niveles, ignora `node_modules/vendor/.git/target`), carga mínima de `.devports.yml`, normalización (MANIFIESTO §3) y matching. *Pruebas:* U-01, U-02, PT-01, PT-02, I-14.
  → `feat(core): discover projects and match processes to services`

- [x] **T0.4 — Docker: contexto, lista, eventos y etiquetas compose.** *Deps:* T0.1. *Lee:* ARQUITECTURA §4, ADR-012. *Verifica:* V4, V12.
  Trait `ContainerSource` + implementación `bollard`; `docker context inspect` para el endpoint; asignación por etiquetas. **Registrar qué runtime usa David y si usa compose** (cierra punto abierto 2). *Pruebas:* D-01, D-03 (cliente simulado en CI; real en la Mac).
  → `feat(core): add docker container source with compose label mapping`

- [x] **T0.5 — Spike Tauri.** *Deps:* T0.1. *Lee:* ARQUITECTURA §12, §14. *Verifica:* V5, V10.
  Ícono de plantilla con contador, panel 380×520 anclado, política *accessory*, webview creado/destruido por apertura; confirmar que `crates/devports-app` funciona con la CLI de Tauri (si exige `src-tauri/`, decidir y anotar en ADR-025). Medir RSS/CPU en reposo.
  *Hecho cuando:* tabla de mediciones en el informe; ¿cumple <50 MB y <1 % CPU?
  → `feat(app): add tray spike with counter and ephemeral panel`

- [x] **T0.6 — Spike de notificaciones con botón de acción.** *Deps:* T0.5. *Verifica:* V6. Resultado: botones nativos sí/no ⇒ define el diseño de la notificación de vencimiento.
  → `feat(app): add notification action spike`

- [x] **T0.7 — Spike de supervisión y autoarranque.** *Deps:* T0.5. *Verifica:* V7, V8.
  launchd `KeepAlive{SuccessfulExit:false}`; «Salir» no reinicia; latencia de `open -g -a` desde el CLI.
  → `feat(app): add launch agent supervision spike`

- [x] **T0.8 — Spike de `exec`, PID y ascendencia.** *Deps:* T0.2. *Verifica:* V9.
  Confirmar que `sh -c 'exec …'` conserva PID y que `launcher_chain` permite el vínculo fuerte.
  → `test(core): verify exec keeps pid and ancestry`

- [x] **T0.9 — Informe `docs/verificacion-fase0.md` (V1–V12).** *Deps:* T0.2–T0.8. Incluye la **comprobación manual de David sobre el spike de Tauri** (T0.5), que el entorno de desarrollo no pudo hacer: (1) `cargo run -p devports-app` y clic izquierdo en el ícono: el panel aparece **bajo el ícono**; (2) clic fuera del panel: se cierra; (3) clic en el ícono con el panel abierto: se cierra y **no** se reabre; (4) clic derecho: menú «Abrir panel» / «Salir»; (5) «Salir» termina el proceso; (6) **notificación (T0.6):** `cargo run -p devports-app --features spike-notify`, aceptar el aviso de permiso de notificaciones que macOS muestra la primera vez, esperar la notificación «api vence en 1 minuto» y comprobar que trae el botón «Extender 30 min»: pulsarlo escribe `notify: user performed extend` en la terminal y pulsar el cuerpo escribe `tap`. Anotar si el botón aparece directo o dentro de «Opciones». Tabla con resultado y decisión por cada V; actualizar ARQUITECTURA si algún **[P]** cambia (con ADR).
  → `docs: add phase 0 verification report`

- [x] **G0 — PUERTA FASE 0 (HUMANA, ADR-022). OMITIDA por decisión de David el 2026-10-17 (ADR-026): se construye de inmediato; el criterio (b) se evalúa en G1/G2 con la app en uso.** (a) V1, V2, V3, V9 favorables o Plan B aceptado; (b) tras una semana usando `devports ls`: duplicados simultáneos ≤ ½ de la línea base **y** ≥3 aperturas/día laborable (`opens.log`); (c) presupuesto de reposo medido. **Si (b) falla: parar y replantear. No continuar sin decisión escrita de David.**

---

## Fase 1 — Núcleo y CLI sin interfaz (puerta G1)

- [x] **T1.1 — `devports-proto`, servidor IPC, cliente y verificación de uid.** *Deps:* T0.9 (G0 omitida, ADR-026). *Lee:* ARQUITECTURA §10, CLI §8, NF-04.
  Tipos serde versionados (`v:1`); socket 0600 en dir 0700; `LOCAL_PEERCRED`; instancia única (socket vivo ⇒ salir, huérfano ⇒ borrar); cotas (línea ≤1 MiB, timeouts, máx. conexiones); ruta ≤104 bytes con respaldo; `examples/headless.rs`. Operaciones: `ping` primero.
  *Pruebas:* I-11, longitud de ruta, línea excesiva, JSON inválido, versión desconocida.
  → `feat(proto): add ipc protocol types` · `feat(core): add unix socket server with peer credential check` · `feat(cli): add ping client`

- [x] **T1.2 — Parsers y validación de `.devports.yml`, `shared.yml`, `config.yml`.** *Deps:* T1.1. *Lee:* MANIFIESTO §1,2,6,9.
  Errores con número de línea, advertencias (clave `test` ⇒ mensaje ADR-010), valores por defecto de `config.yml`. T0.3 ya dejó `manifest::parse/load` (YAML con `serde-saphyr`, versión 1) y los tipos `Manifest`/`ServiceSpec`: T1.2 añade el validador encima (formatos, unicidad, uno de `cwd` o `docker`, advertencias, números de línea con `Spanned`, y **`cwd` que salga de la carpeta del proyecto = error**) y `shared.yml`/`config.yml`. **Decidir y fijar el método de escritura que preserva comentarios** (editor de YAML con CST) validado contra I-15.
  *Pruebas:* U-03 completa (cada error/advertencia), versión mayor rechazada.
  → `feat(core): parse and validate manifest, shared and config files`

- [x] **T1.3 — Descubrimiento con observador de archivos.** *Deps:* T1.2, T0.3. RF-01. Recarga sin reiniciar, respaldo de raíz git (ADR-001), `import_ops_registry`. *Pruebas:* I-14.
  → `feat(core): watch roots and reload manifests on change`

- [x] **T1.4 — SQLite: migraciones, instancias, eventos, retención.** *Deps:* T1.1. *Lee:* ARQUITECTURA §9 (sin `approvals`, ADR-023). WAL, un escritor, `schema_meta`, retención 30 días, tabla de «ignorados» **no** (se define en T2.0). 
  *Pruebas:* migración desde vacío, `CHECK` de estados, retención, reapertura tras corte.
  → `feat(core): add sqlite store with migrations and event retention`

- [x] **T1.5 — Observación, reconciliación, identidad y Principal de hecho.** *Deps:* T1.3, T1.4, T0.4. RF-02, RF-04, RF-21; ARQUITECTURA §4-5.
  Actor del núcleo, diferencias aparece/desaparece/cambia puerto, `(pid,start_time)`. *Pruebas:* U-05, PT-02, PT-03.
  → `feat(core): reconcile observed processes into identified instances`

- [x] **T1.6 — Registro, vínculo por puerto reservado y máquina de estados.** *Deps:* T1.5. RF-06; ARQUITECTURA §6-7.
  Reservas, vínculo contenedor/fuerte/medio/ninguno (la ascendencia ya existe: `process::ancestry`, T0.8), `released`, `port_stolen`. *Pruebas:* U-10, I-04, I-05, I-13.
  → `feat(core): add port reservation and instance binding rules`

- [x] **T1.7 — Política completa de `run`.** *Deps:* T1.6. RF-07, RF-17; CLI §3.
  Tabla de decisión (códigos 0,10,11,12,13,14,16,18,19; el 15 queda **sin asignar**), mensajes texto y `--json` con *golden files*, `--reuse`, modo interactivo `DEVPORTS_INTERACTIVE=1`, falla abierto + `open -g -b com.davidcardenas.devports` (módulo del CLI con `#[allow]` justificado para `Command`; el mismo módulo hace el `exec`), sustitución `{PORT}`/`${PORT}`, `sh -c 'exec …'`, variables de entorno. 
  *Pruebas:* U-04, U-11, I-01 (caos 7×), I-09, I-13.
  → `feat(core): decide run requests with deterministic conflict policy` · `feat(cli): add run with exec, reuse and fail-open` · `test: add golden files for run output`

- [x] **T1.8 — Temporales: puertos, tokens, tope, vencimientos persistentes, parada segura.** *Deps:* T1.7. RF-08, RF-09, NF-06; ARQUITECTURA §8.
  Asignador de puertos, token 128 bits (solo hash), tope 2, TTL/extend ≤4 h, aviso T-60 una vez, parada (SIGTERM→5 s→SIGKILL→2 s; nunca grupos ajenos; prohibiciones absolutas), `expired_alive`, ejecución inmediata de vencidos al arrancar. **Bloqueante de seguridad.**
  *Pruebas:* U-06, U-07, U-08, U-09, PT-03, PT-04, I-03, I-06, I-07, I-10.
  → `feat(core): add temporary instances with persistent leases` · `feat(core): add safe process tree termination`

- [x] **T1.9 — Docker en el núcleo: eventos, vínculo por contenedor, `stop`.** *Deps:* T1.8, T0.4. RF-03.
  Reintento con espera creciente («desconocido», no «caído»); **suscribirse a eventos antes de listar y tratar los eventos como pistas** (T0.4: pueden repetirse, ver ADR-025); añadir `stop` al trait `ContainerSource` (hoy solo `list` y `events`); `tools/docker-checks.sh` ejecuta `cargo test -p devports-core --test docker_engine -- --ignored` además de D-02/D-04; `docker stop` 10 s; nunca `rm`; `kind: data` jamás se detiene solo. Escribir `tools/docker-checks.sh` (D-01..D-05 en la Mac). *Pruebas:* D-01..D-04 simuladas.
  → `feat(core): bind and stop docker containers for temporary instances` · `test(tools): add docker checks script`

- [x] **T1.10 — `ls`, `stop`, `extend`, `log`, `adopt` (propuesta).** *Deps:* T1.8. RF-05, RF-11, RF-15; CLI §4-7.
  Los tokens nunca salen en `ls`/`log`. `adopt` solo lectura. `adopt` debe generar `match` sin depender de `argv[0]` (ver MANIFIESTO §3, precisiones). **Retirar `devports-probe` (módulo `probe` y binario) y su entrada de CHANGELOG** (ADR-025, punto 8). *Pruebas:* I-08, I-15 (propuesta), U-08.
  → `feat(cli): add ls, stop, extend, log and adopt commands`

- [x] **T1.11 — Salud (health checks) y estado «colgada».** *Deps:* T1.6. *Lee:* MANIFIESTO §5. (Sustituye al `--replace` eliminado.)
  TCP/HTTP <1 s, cada 5 s, 3 fallos ⇒ no sana; alimenta código 11 y `healthy` en `ls`. *Pruebas:* servidor que deja de responder; HTTP 200–399; reloj falso.
  → `feat(core): add tcp and http health checks with hung state`

- [x] **T1.12 — Duplicados sin registrar, Olvidados, atribución e instancia vieja.** *Deps:* T1.5, T1.8. RF-10, RF-19, RF-20; ADR-004.
  Detección ≤3 s, `expired_alive` en Olvidados, cadena de ancestros con `known_agents` (lo desconocido, crudo; ninguna acción depende), rama/worktree leyendo `.git/HEAD` y `logs/HEAD` sin lanzar `git`. *Pruebas:* I-02, I-16, I-17.
  → `feat(core): detect unregistered duplicates and forgotten instances` · `feat(core): add launcher attribution and stale instance signals`

- [x] **T1.13 — Suite completa y CI macOS.** *Deps:* T1.1–T1.12. Cierre de PRUEBAS.md: U-01..U-11, PT-01..PT-04, I-01..I-17, D simuladas; matriz requisito→prueba verificada (script que falla si un RF no tiene prueba); `quality.yml` en macOS.
  → `test: complete unit, property and integration suites` · `ci(quality): run macos integration suite`

- [ ] **G1 — PUERTA FASE 1 (HUMANA).** Todas las pruebas en verde en CI (Linux+macOS) + `docker-checks.sh` en la Mac + **3 días de uso real sin parada indebida** + E1–E7 del PRD en la Mac + **revisión del portafolio por escrito** (ROADMAP §6: ¿resolvió el dolor?, ¿qué proyecto se pausa?, ¿cabe la estimación?). Decidir también nombre/licencia si procede (ADR-020).

---

## Fase 2 — App de barra (puerta G2)

- [x] **T2.0 — Cerrar los puntos abiertos de UI y extraer el sistema visual.** Decidir también las **esquinas redondeadas de 14 px** del panel: una ventana sin decoraciones es de esquinas rectas; redondearlas exige ventana transparente (API privada de macOS en Tauri) o aceptarlas rectas (T0.5). *Deps:* G1. *Lee:* UI-REFERENCIA §6-7 y capturas. 
  Proponer a David y registrar (ADR-027): persistencia de «Ignorar» (tabla `ignored` en SQLite, por `cwd+match`), «Crear proyecto nuevo», «Marcar como legítimo», estados vacíos/error (sin proyectos, Docker apagado, núcleo reconectando), orden de tabulación/foco/VoiceOver, filtro «Alertas», modo claro (diferido). Extraer tokens y estructura de `brag-output/*/composition/index.html` a `docs/ui-referencia/tokens.md`.
  *Hecho cuando:* David confirma cada punto; los PNG existentes cubren los estados diseñados.
  → `docs(ui): record adr-026 ui decisions and design tokens`

- [x] **T2.1 — Shell Tauri que aloja el núcleo + tooling de `ui/`.** Eliminar el código de spike (`spike-autopilot`, `spike-notify`, `autopilot.rs`, `notify_spike.rs`, `attention.rs` de juguete y el `frontend/` estático); conservar y reutilizar `panel.rs` (guarda, alfa 0 hasta `panel_ready`, almacén no persistente), `window_style.rs`, `diagnostics.rs` y `clock`. *Deps:* T2.0. RF-14.
  `crates/devports-app` arranca el núcleo y el socket; `ui/` con Vite+React 19+TS estricto (`strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, cero `any`), ESLint, Prettier, Vitest + Testing Library; bindings generados con `tauri-specta` (`ui/src/bindings.ts` no se edita; CI verifica deriva); texto UI centralizado; el núcleo empuja instantáneas por eventos Tauri, React sin lógica de negocio. Ícono con contador.
  → `feat(app): host core in tauri shell with tray counter` · `feat(ui): scaffold react panel with generated bindings`

- [x] **T2.2 — Panel: Atención, Proyectos, Compartidos, Sin proyecto, Actividad.** *Deps:* T2.1. UI-REFERENCIA §3-4; capturas 01–18.
  Árbol proyecto→repo→servicio, tokens de color/tipografía, `prefers-reduced-motion`, accesibilidad (botones reales, foco visible). *Pruebas:* componentes con datos simulados (contador, cuentas regresivas, advertencia de dependientes).
  → varios `feat(ui): …` por pestaña

- [x] **T2.3 — Acciones.** *Deps:* T2.2. RF-05, RF-12, RF-16.
  Detener Principal (confirmación; `data`/compartido muestra dependientes), Extender, Terminar, Conservar, Marcar como legítimo, Adoptar y **escribir manifiesto preservando comentarios** (I-15), Copiar comando, Abrir URL, Detener los N. Estas operaciones existen **solo** en comandos Tauri, nunca en el socket (ADR-009; test que lo verifica).
  → `feat(app): add stop, extend, adopt and legitimize commands`

- [x] **T2.4 — Notificaciones.** Quitar la puerta `spike-notify` de `notifications.rs` (ya implementa `UNUserNotificationCenter`), añadir la deduplicación de 10 min por proyecto con el `Clock` inyectado y probarla con `ManualClock`. Mantener `NoBundle` como degradación explícita. *Deps:* T2.3, T0.6. Vencimiento T-60 s y duplicado agrupado (ventana 10 min por proyecto), solo esos dos casos (ADR-014); según V6, con botón o abriendo el panel enfocado. → `feat(app): add grouped system notifications`

- [x] **T2.5 — Vista de Actividad.** *Deps:* T2.2. RF-15; filtros Todo/Rechazos/Temporales(+Alertas si T2.0 lo confirma). → `feat(ui): add activity view with filters`

- [x] **T2.6 — Autoarranque y supervisión.** Instalar el agente con `.plist` propio (`RunAtLoad`, `KeepAlive{SuccessfulExit:false}`, `ThrottleInterval` 5; el plugin de Tauri no escribe `KeepAlive`) o con `SMAppService`; repetir `tools/spike-launchd.sh` contra el binario real. *Deps:* T2.1, T0.7. RF-18; ARQUITECTURA §11. *Pruebas:* M-15. → `feat(app): add login launch and crash restart`

- [x] **T2.7 — Medición del presupuesto y palancas.** *Deps:* T2.1–T2.6. NF-01; M-14 (1 h en reposo). Ajustar intervalo/profundidad si no cumple; si el panel anclado es deficiente, decisión sobre SwiftUI **antes** de seguir. → `perf: tune observation within idle budget`

- [ ] **T2.8 — Release v0.1.0 (opcional, tras G2).** *Preparado:* `release.yml`, `scripts/validate-release.py` y `tools/bundle.sh` (sella el paquete); falta decidir la versión y ejecutar `/release` tras G2. **Sellar** el paquete con firma ad hoc (`codesign --force --deep --sign -`) y verificarlo (`codesign --verify --deep --strict`) antes de publicar: sin eso las notificaciones no funcionan (ADR-025). `release.yml` con bundle macOS sellado ad hoc (copiar de GitCanvas), `/release`. PR `dev → main` lo aprueba David.

- [ ] **G2 — PUERTA FASE 2 (HUMANA).** UI y M-13..M-15 en verde + presupuesto cumplido + 5 días de uso diario sin cuelgues.

---

## Fase 3 — Integración con el ecosistema (repo `ci4-kickstart`, sesión aparte)

> Trabajo en **otro proyecto**; PR enfocado en ese repo (AGENTS.md raíz). Depende de que `ci4-kickstart` y CI4 Ops Platform estén probados de punta a punta.

- [ ] **T3.1** `ci4-kickstart` genera `.devports.yml` por proyecto nuevo.
- [ ] **T3.2** `start-all.sh` con `devports run --reuse` (CLI §10).
- [ ] **T3.3** Inserta el bloque de `AGENTS.md`/`CLAUDE.md` (CLI §9).
- [ ] **T3.4** MySQL único en `shared.yml` + `uses: [mysql]`.
- [ ] **T3.5** Opcional: `import_ops_registry`.
- [ ] **G3 — PUERTA (HUMANA).** Un proyecto CI4 nuevo nace integrado y pasa E2 y E3 de punta a punta.

## Fase 4 — Un mes de uso y decisión de publicar (HUMANA)

- [ ] **F4.1** Un mes de uso real.
- [ ] **F4.2** David define **por escrito** las señales externas para un venture (antes de publicar).
- [ ] **F4.3** Decidir licencia, nombre definitivo (libre como comando, repo y dominio) y publicación (ADR-020).
- [ ] **G4 — PUERTA.** Decisión registrada en `docs/DECISIONES.md`.

---

## Decisiones y hallazgos vivos
- ADR-023: `--replace` fuera de v1 (código 15, U-12 e I-12 retirados, no se reutilizan). ADR-024: Principal de hecho y raíz `~/developer` confirmadas. ADR-025 (T0.1) redactado; ADR-026 (G0 omitida) registrada; ADR-027 (T2.0, decisiones de UI) pendiente.
- Abiertos: runtime de Docker/compose (T0.4); nombre y licencia (Fase 4).
- Hooks: tras clonar, ejecutar `bash scripts/install-git-hooks.sh` (copia `pre-commit`, `pre-push` y `commit-msg` a `.git/hooks`).
- `brag-output/` no se versiona; el marcado exacto de las vistas vive ahí hasta T2.0.
