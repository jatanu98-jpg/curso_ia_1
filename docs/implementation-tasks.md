# Tareas de implementacion

## 1. Base del proyecto y layout principal

**Objetivo**

Preparar la base React + TypeScript + Material UI y dejar visible la pantalla principal vacia.

**Alcance incluido**

- Crear o ajustar el proyecto con Vite, React y TypeScript.
- Instalar solo librerias aprobadas: React, Material UI y Material Icons si aporta claridad.
- Definir tema base de Material UI.
- Crear estructura inicial de carpetas segun la guia tecnica.
- Definir tipos principales de tarea.
- Crear utilidades puras para calcular ICE y prioridad.
- Crear `AppShell`, `AppHeader` y `TaskDashboardScreen` basicos.

**Archivos o carpetas previsibles**

- `package.json`
- `src/main.tsx`
- `src/App.tsx`
- `src/theme/`
- `src/types/`
- `src/utils/`
- `src/components/`
- `src/features/tasks/`

**Criterios de aceptacion**

- La aplicacion arranca en local.
- Se muestra una pantalla principal con encabezado.
- La estructura respeta `docs/development-guidelines.md`.
- Existen tipos de tarea y utilidades ICE tipadas.
- No hay funcionalidades fuera del MVP.

**Dependencias**

- Ninguna.

## 2. Listado, resumen y estado local de tareas

**Objetivo**

Mostrar tareas en memoria, ordenarlas por ICE y actualizar el resumen basico.

**Alcance incluido**

- Gestionar tareas con estado local.
- Renderizar `TaskSummarySection`.
- Renderizar `TaskListSection`.
- Renderizar `TaskCard`.
- Renderizar `PriorityChip`.
- Mostrar `TaskEmptyState` cuando no hay tareas.
- Ordenar tareas por ICE descendente.
- Permitir completar, reabrir y eliminar tareas.

**Archivos o carpetas previsibles**

- `src/features/tasks/TaskDashboardScreen.tsx`
- `src/features/tasks/TaskSummarySection.tsx`
- `src/features/tasks/TaskListSection.tsx`
- `src/features/tasks/TaskCard.tsx`
- `src/features/tasks/PriorityChip.tsx`
- `src/features/tasks/TaskEmptyState.tsx`
- `src/types/task.ts`
- `src/utils/ice.ts`

**Criterios de aceptacion**

- El resumen muestra total, pendientes, completadas y mayor ICE.
- La lista aparece ordenada de mayor a menor ICE.
- Las tareas completadas siguen visibles.
- Completar, reabrir y eliminar actualizan lista y resumen.
- El estado vacio muestra una accion para crear tarea.

**Dependencias**

- Tarea 1.

## 3. Formulario de creacion, edicion y calculo manual ICE

**Objetivo**

Permitir crear y editar tareas con calculo ICE manual automatico.

**Alcance incluido**

- Abrir `TaskFormPanel` desde la accion crear.
- Abrir `TaskFormPanel` desde la accion editar.
- Crear `TaskFieldsSection` para titulo y descripcion.
- Crear `IceInputsSection` para impacto, confianza y facilidad.
- Validar titulo obligatorio.
- Validar valores ICE entre 1 y 10.
- Recalcular ICE al cambiar impacto, confianza o facilidad.
- Guardar tarea nueva o cambios de una tarea existente.
- Cancelar sin modificar el estado.

**Archivos o carpetas previsibles**

- `src/features/tasks/TaskFormPanel.tsx`
- `src/features/tasks/TaskFieldsSection.tsx`
- `src/features/tasks/IceInputsSection.tsx`
- `src/features/tasks/TaskDashboardScreen.tsx`
- `src/features/tasks/TaskCard.tsx`
- `src/utils/ice.ts`
- `src/types/task.ts`

**Criterios de aceptacion**

- El usuario puede crear una tarea manualmente.
- El usuario puede editar una tarea existente.
- No se guarda una tarea sin titulo.
- No se aceptan valores ICE fuera de rango.
- El ICE visible cambia al editar los valores.
- Guardar actualiza listado y resumen.

**Dependencias**

- Tareas 1 y 2.

## 4. Sugerencia ICE con IA y revision del usuario

**Objetivo**

Integrar la solicitud de sugerencia ICE por IA y permitir aceptarla o ajustarla manualmente.

**Alcance incluido**

- Crear `aiService` para solicitar impacto, confianza, facilidad y razon.
- Usar `fetch` nativo.
- Leer clave de prueba desde variable de entorno.
- Validar que la descripcion exista antes de llamar a la IA.
- Mostrar estado `loading` en la accion de IA.
- Mostrar `IceSuggestionPanel` con valores y razon.
- Permitir aceptar la sugerencia.
- Permitir editar manualmente los valores sugeridos.
- Mostrar errores simples si falla la API o la respuesta es invalida.

**Archivos o carpetas previsibles**

- `src/services/aiService.ts`
- `src/features/tasks/IceSuggestionPanel.tsx`
- `src/features/tasks/TaskFormPanel.tsx`
- `src/features/tasks/IceInputsSection.tsx`
- `src/types/task.ts`
- `.env.example`

**Criterios de aceptacion**

- No se llama a la IA sin descripcion.
- El boton de IA muestra estado de carga durante la solicitud.
- Una respuesta valida rellena los valores sugeridos.
- El usuario puede aceptar la sugerencia.
- El usuario puede modificar los valores antes de guardar.
- Un fallo muestra un mensaje simple y no bloquea el formulario.

**Dependencias**

- Tareas 1 y 3.

## 5. Flujo principal completo y revision final del MVP

**Objetivo**

Dejar completo y revisable el flujo desde entrada a la app hasta tarea confirmada con ICE.

**Alcance incluido**

- Conectar entrada a la app con `TaskDashboardScreen`.
- Conectar crear tarea, sugerencia IA, revision y guardado.
- Mostrar `TaskConfirmedState` o feedback equivalente tras guardar.
- Actualizar resumen y listado tras confirmar.
- Mantener errores y cargas cerca de la accion que los genera.
- Revisar consistencia visual con Material Design.
- Revisar comportamiento responsive basico.
- Verificar que no se incluye backend, autenticacion ni base de datos.

**Archivos o carpetas previsibles**

- `src/App.tsx`
- `src/components/`
- `src/features/tasks/`
- `src/services/`
- `src/theme/`
- `src/utils/`
- `src/types/`

**Criterios de aceptacion**

- El usuario entra en la app y ve resumen, listado o estado vacio.
- El usuario puede crear una tarea con ICE manual.
- El usuario puede pedir sugerencia ICE por IA.
- El usuario puede revisar, aceptar o editar la sugerencia.
- El usuario puede confirmar la tarea.
- La tarea confirmada aparece ordenada por ICE.
- El resumen queda actualizado.
- Los errores principales del alcance se muestran correctamente.
- El MVP completo funciona sin backend, autenticacion ni base de datos.

**Dependencias**

- Tareas 1, 2, 3 y 4.
