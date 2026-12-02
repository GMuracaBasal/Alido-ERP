# CLAUDE.md — Alido ERP

Guía para Claude Code al trabajar en este repositorio. **Respondé siempre en español rioplatense.** Los textos de la interfaz y los términos del dominio están en español: mantenelos así.

## Contexto

- ERP interno de **Alido S.A.**, fábrica de alimentos cárnicos (milanesas, hamburguesas, cortes de pollo y cerdo) en Buenos Aires. Desarrollado por **Basal Consultora**. Nació como una app de Google AI Studio (ver README).
- El responsable es Guido Muraca (Gerente General). Es ingeniero industrial, no programador, y actúa como product owner. **Explicá los pasos técnicos con claridad y de a uno** (git, SQL, terminal, DevTools).
- Módulos (`activeModule`): INICIO, INVENTARIO, PRODUCCIÓN, VENTAS, EGRESOS, FINANZAS (Tesorería, Cheques, Proyección, Posición), RRHH (Empleados, Liquidaciones, Presentismo, Adelantos) y USUARIOS. El acceso se controla con `User.permisos` y `hasPermission()`. Roles: `'Administrador' | 'Operario'`.

## Comandos

- `npm run dev`: servidor de desarrollo (Vite) en http://localhost:3000.
- `npm run build`: build de producción en `dist/`.
- `npm run lint`: `tsc --noEmit`. Es el único chequeo disponible y no hay tests. **Correlo siempre después de cada cambio**, antes de darlo por terminado.
- En Windows, usar **cmd**, no PowerShell (PowerShell tiene problemas con npm).
- Deploy en Vercel: `main` = producción, `dev` = preview. Install command: `npm install --legacy-peer-deps`.
- Git se maneja con GitHub Desktop. **No hagas commit, push, merge ni cambios de rama salvo que Guido lo pida.**

## Arquitectura

Aplicación de un solo archivo, por diseño:

- **`src/App.tsx` (~28.000 líneas):** todos los componentes, interfaces y tipos, los seeds `INITIAL_*` y toda la lógica de negocio. La carga de datos, el sync y los efectos de guardado están cerca del final (desde la línea ~26.700 aprox.).
- **`src/supabaseClient.ts`:** cliente de Supabase y **todos** los helpers de persistencia, tanto del blob como de las tablas relacionales.
- **`src/index.css`:** Tailwind v4 y las clases de tema `sleek-*`.
- **`src/main.tsx`:** solo el entry point.
- **`scripts/*.mjs`:** scripts puntuales de reparación de datos en Supabase. Se corren con `node scripts/<archivo>.mjs [--dry-run]`. **Siempre primero con `--dry-run`, y solo si Guido lo pide.**
- `patch-resumen.cjs`, `format_occurrences.txt`, `formatNum_usages.txt` y el `supabaseClient.ts` de la raíz son restos de trabajos anteriores y no forman parte del build. El cliente real es `src/supabaseClient.ts`.

**Cómo editar App.tsx:** buscá con grep el lugar exacto (componente, función, handler) y leé solo el rango de líneas necesario. No dividas ni reestructures el archivo salvo que se pida explícitamente.

### Persistencia: migración de blob a relacional en curso

1. **Blob (legado, se está retirando).** Tabla `app_data` (`key`, `value` JSONB, `updated_by`, `updated_at`), con una fila por clave `alido_*`. La lista está en `DATA_KEYS` dentro de `App.tsx`, junto con los seeds en `INITIALS`. `loadAllData` trae todo al arrancar, y un efecto con debounce guarda las claves que cambiaron con `saveToSupabase`. Hoy siguen en el blob: inventario, productos, movimientos, lotes (producción, despiece, etiquetados), recetas, plantillas, maestros, listas de precios, puntos de venta, proveedores, plan de cuentas y tipos de egreso.
2. **Relacional (la dirección del proyecto).** Ya migrados, con helpers tipados en `supabaseClient.ts`:
   - **Egresos:** `egresos`, `egreso_items`, `pagos_proveedores`. Sin respaldo en el blob.
   - **Clientes:** `clientes`, `cliente_sucursales`, `cliente_descuentos`.
   - **Tesorería:** `tesoreria_cuentas`, `tesoreria_medios_pago`, `tesoreria_movimientos`, `tesoreria_saldos` y RPCs de transferencia.
   - **Cheques:** `cheques_recibidos`, `cheques_emitidos`.
   - **RRHH:** `rh_empleados`, `rh_adelantos`, `rh_ausencias`, `rh_liquidaciones`.
   - **Ventas (en convivencia):** `ventas`, `venta_items`, `venta_cobros`, `venta_item_envases`. La fuente de verdad es relacional (`loadVentas`, `saveVentaRelacional`), pero `alido_ventas` sigue en el blob como respaldo si falla la carga. Es la migración más delicada, porque depende de movimientos de inventario, FEFO, tesorería y cheques.

**Todo módulo nuevo va en tablas relacionales.** No agregues claves nuevas al blob.

### Sincronización multiusuario y protección contra pérdida de datos

Varios usuarios comparten la misma base. Un `setInterval` consulta `checkForUpdates(since)` (filas cambiadas por otro `SESSION_ID`) y aplica los cambios remotos. Hay protecciones deliberadas, y **no hay que debilitarlas ni sacarlas**:

- Para las claves críticas (`alido_lotes_etiquetados`, `alido_lotes_produccion`, `alido_lotes_despiece`, `alido_movimientos`, `alido_ventas`) y las `MAESTROS_KEYS`, **nunca se escribe ni se sincroniza un array vacío** si el último valor conocido no estaba vacío. Eso se controla con las refs `lastKnown*Ref`.
- **Todo guardado hace merge, nunca reemplaza:** `persistMerged`, `unionById` y `mergeLotesEtiquetados`. Un save que pisa datos rompe el uso multiusuario y multipestaña.
- **Si la carga falla, se bloquean las escrituras.** `loadAllData` y los `load*` relacionales devuelven `{ data, ok }`. Con `ok === false` no se guarda nada; existen refs como `egresosCargadosOkRef`, `clientesCargadosOkRef` y `ventasCargadasOkRef`. Nunca hay que caer en datos seed y guardarlos.
- **La numeración de comprobantes y los chequeos de unicidad van dentro del updater funcional de `setState`**, nunca en el scope del closure, para evitar bugs de stale closure.
- **No modifiques la lógica de sync de `supabaseClient.ts` a la ligera.**
- Si hubo pérdida de datos: **primero se despliega el fix y recién después se restaura el backup.** Si no, la pérdida se repite apenas alguien abre la app.

## Forma de trabajo (obligatoria)

1. **Investigar primero.** Antes de proponer un cambio, ubicá el código involucrado y explicá la causa raíz. No adivines.
2. **Proponer un plan** con pasos numerados y esperar el OK de Guido antes de editar.
3. **Cambios mínimos y acotados.** Tocá solo lo necesario. Si ves otros problemas, mencionalos, pero no los arregles sin preguntar.
4. **Funcionalidades complejas, por Pasos:** SQL → helpers en `supabaseClient.ts` → conexión en `App.tsx` → verificación. Guido confirma cada paso antes de seguir.
5. **SQL:** escribilo para que Guido lo corra en el SQL Editor de Supabase. No ejecutes migraciones ni scripts contra la base por tu cuenta.
6. Al terminar cada cambio, corré `npm run lint` e indicá cómo probarlo en localhost.

## Reglas de negocio

1. **Soft-delete siempre.** Nunca borrado físico: se usa `estado: 'Eliminado'` o `anulado: true` para conservar la auditoría. (Excepción existente: `deleteRhRegistro` borra físicamente adelantos y ausencias de RRHH. No repitas ese patrón en código nuevo.)
2. El **almacén** de destino se define **solo desde Lotes**, nunca desde Etiquetas (ahí es read-only).
3. La **finalización** de lotes (Producción y Despiece) se hace **solo desde Lotes**, nunca desde Etiquetas.
4. Cambiar el almacén de un lote finalizado debe generar movimientos de transferencia (salida del viejo y entrada al nuevo).
5. Estados de lote: `'Planificado' | 'En Proceso' | 'Finalizado' | 'Cerrado'`. **Guardar cambios en un lote `Finalizado` no le cambia el estado.**
6. `Movimiento.origen`: `'manual' | 'produccion' | 'despiece' | 'transferencia'`.
7. En lotes de producción, los insumos son editables. `fromReceta: true` distingue los de la receta estándar de los agregados a mano.
8. **FEFO:** el stock se descuenta por FEFO, acotado al almacén del punto de venta. Los PV con `modoVenta: 'escaneo'` no usan FEFO fraccional.
9. Los códigos de etiqueta (envases) deben ser únicos.
10. **La pantalla de INICIO nunca muestra montos monetarios**, solo información operativa (cantidades, kg, estados).

## Convenciones de UI y código

- Fuente de verdad: el documento `CONVENCIONES-UI-Basal` (Parte C para Alido).
- **Estilos:** reutilizá `sleek-dark` (#1A2B3C, sidebar), `sleek-accent` (#F27D26), `sleek-success`, `sleek-danger` y `sleek-warning`. Labels: `text-[10px] font-bold text-slate-400 uppercase tracking-widest`. Cards: `bg-white rounded shadow-sm border border-slate-100`.
- **Componentes compartidos:** usá `Modal`, `Badge` (variantes success/warning/danger/info/default), `SearchableSelect` y `ValoresGridEditor` (grilla de valores de pago) en lugar de crear nuevos.
- **Números:** usá `formatNum()`, `displayNum()` y `formatNumber()`, no `toLocaleString` directo.
- **Fechas:** usá `safeFormat()` (envuelve a `date-fns`).
- Las tablas de Ventas y Egresos llevan la fecha como primera columna, ordenadas de forma descendente.
- Reutilizá las interfaces TypeScript existentes; no crees formas paralelas para lo mismo.

## Errores comunes a evitar

- No renombres funciones existentes (un bug pasado reemplazó `handleFinalize` por `filteredLotes`).
- No dejes tags JSX sin cerrar. En un archivo tan grande es fácil; `npm run lint` detecta la mayoría.
- No cambies el estado de un lote `Finalizado` al guardar.
- No hagas ediciones amplias de "buscar y reemplazar" en `App.tsx`: anclá cada cambio en el texto exacto de la zona.

## Seguridad

- El repo es **público**. No agregues claves, contraseñas ni credenciales al código ni a este archivo.
- `vite.config.ts` inyecta `process.env.GEMINI_API_KEY` desde el entorno. La dependencia `@google/genai` está instalada pero hoy no se usa en `App.tsx`.
