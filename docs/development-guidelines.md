# Guia tecnica de desarrollo

## Estructura de carpetas

- [ ] Usar `src/` como raiz del codigo de aplicacion.

- [ ] Mantener `src/main.tsx` solo para arranque de React.

- [ ] Mantener `src/App.tsx` como composicion principal.

- [ ] Guardar componentes reutilizables en `src/components/`.

- [ ] Guardar componentes de dominio en `src/features/tasks/`.

- [ ] Guardar llamadas externas en `src/services/`.

- [ ] Guardar tipos compartidos en `src/types/`.

- [ ] Guardar funciones puras en `src/utils/`.

- [ ] Guardar configuracion de Material UI en `src/theme/`.

- [ ] Evitar carpetas genericas sin uso claro.

## Convenciones de nombres

- [ ] Usar TypeScript en archivos `.ts` y `.tsx`.

- [ ] Usar PascalCase para componentes React.

- [ ] Usar camelCase para variables y funciones.

- [ ] Usar camelCase para hooks personalizados.

- [ ] Prefijar hooks con `use`.

- [ ] Usar nombres descriptivos, no abreviaturas ambiguas.

- [ ] Nombrar tipos por dominio: `Task`, `TaskStatus`.

- [ ] Nombrar props como `ComponentNameProps`.

- [ ] Nombrar servicios por recurso: `taskApi`, `aiService`.

- [ ] Evitar sufijos tecnicos innecesarios como `Manager` o `Helper`.

## Organizacion de componentes con sus responsabilidades

- [ ] Los componentes de pagina coordinan datos y acciones.

- [ ] Los componentes de formulario validan entrada local.

- [ ] Los componentes de lista solo ordenan y renderizan colecciones.

- [ ] Los items muestran una entidad y sus acciones directas.

- [ ] Los componentes visuales no llaman APIs.

- [ ] Los componentes reutilizables no conocen reglas de negocio.

- [ ] Las props deben ser pequenas y explicitas.

- [ ] Evitar componentes con mas de una responsabilidad principal.

- [ ] Extraer componentes solo cuando reduzcan claridad o duplicacion real.

- [ ] Usar Material UI como base visual por defecto.

## Uso de hooks

- [ ] Usar hooks de React antes de crear hooks propios.

- [ ] Usar `useState` para estado local simple.

- [ ] Usar `useMemo` solo para calculos derivados costosos o repetidos.

- [ ] Usar `useCallback` solo si evita renders medibles o props inestables.

- [ ] Usar `useEffect` solo para efectos externos.

- [ ] No usar `useEffect` para calcular estado derivado simple.

- [ ] Crear hooks propios solo si encapsulan logica reutilizable.

- [ ] Mantener cada hook con una responsabilidad clara.

- [ ] Devolver datos y acciones con nombres explicitos.

- [ ] Evitar hooks globales prematuros.

## Gestion del estado

- [ ] Mantener el estado cerca de donde se usa.

- [ ] Usar estado local para formularios y UI temporal.

- [ ] Subir estado solo cuando lo compartan varios componentes.

- [ ] Usar tipos TypeScript para todas las entidades de estado.

- [ ] Derivar valores calculables en render, no duplicarlos.

- [ ] Recalcular ICE desde `impact`, `confidence` y `ease`.

- [ ] Evitar Redux para este MVP.

- [ ] Evitar stores globales salvo necesidad demostrada.

- [ ] Usar `localStorage` solo como persistencia temporal opcional.

- [ ] Centralizar reglas puras de estado en `utils/`.

## Gestion de llamadas API

- [ ] Usar `fetch` nativo para llamadas HTTP.

- [ ] Encapsular llamadas en `src/services/`.

- [ ] No llamar APIs directamente desde componentes visuales.

- [ ] Tipar request y response esperados.

- [ ] Validar la forma minima de la respuesta.

- [ ] Convertir errores externos a mensajes simples de UI.

- [ ] No mezclar transformacion de API con renderizado.

- [ ] Usar variables de entorno para claves de prueba.

- [ ] No enviar datos sensibles a APIs externas.

- [ ] Mantener una unica integracion de IA en el MVP.

## Manejo de errores y cargas

- [ ] Cada accion asincrona debe tener estado `loading`.

- [ ] Bloquear botones mientras una accion critica esta cargando.

- [ ] Mostrar errores cerca de la accion que los genera.

- [ ] Usar mensajes breves y accionables.

- [ ] No mostrar errores tecnicos crudos al usuario.

- [ ] Limpiar errores al reintentar o editar el campo afectado.

- [ ] Mantener la UI usable si falla la API de IA.

- [ ] Validar formularios antes de llamar servicios.

- [ ] Usar estados vacios claros en listas sin datos.

- [ ] Evitar loaders globales para acciones pequenas.

## Librerias aprobadas

- [ ] React para UI.

- [ ] TypeScript para tipado.

- [ ] Vite para desarrollo y build.

- [ ] Material UI para componentes visuales.

- [ ] Material Icons solo si aporta claridad visual.

- [ ] `fetch` nativo para HTTP.

- [ ] React Hook Form solo si los formularios crecen.

- [ ] Zod solo si la validacion de respuestas se complica.

- [ ] Evitar React Query en el MVP.

- [ ] Evitar librerias nuevas sin justificar simplicidad.
