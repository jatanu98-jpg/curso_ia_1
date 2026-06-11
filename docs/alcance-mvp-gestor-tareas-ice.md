# Alcance funcional del MVP: Gestor de Tareas Inteligente con modelo ICE

## 1. Objetivo del MVP

El objetivo del MVP es construir una aplicacion web simple en React que permita gestionar tareas tipo ToDo y priorizarlas automaticamente usando el modelo ICE.

La aplicacion debe estar pensada para un curso de React, por lo que el desarrollo debe ser claro, incremental y facil de explicar. No busca ser una herramienta productiva completa, sino un proyecto practico para aprender componentes, estado, formularios, eventos, renderizado condicional, consumo de APIs y organizacion basica de una aplicacion frontend.

El valor diferencial del MVP es que el usuario puede escribir una descripcion de la tarea y la aplicacion puede calcular o sugerir los valores ICE usando una API de IA gratuita.

## 2. Descripcion general

El Gestor de Tareas Inteligente permitira al usuario crear tareas, visualizar una lista de tareas y priorizarlas mediante una puntuacion ICE.

ICE es un modelo de priorizacion basado en tres criterios:

- Impacto: valor o beneficio esperado de completar la tarea.
- Confianza: nivel de certeza sobre la importancia o utilidad de la tarea.
- Facilidad: nivel de sencillez o esfuerzo requerido para completarla.

La puntuacion se calcula con la formula:

```txt
ICE = Impacto x Confianza x Facilidad
```

Cada criterio se puede valorar en una escala de 1 a 10.

## 3. Alcance incluido

### 3.1 Gestion basica de tareas

El usuario podra:

- Crear una nueva tarea.
- Escribir un titulo de tarea.
- Escribir una descripcion breve.
- Marcar una tarea como completada o pendiente.
- Eliminar una tarea.
- Editar una tarea existente de forma simple.
- Ver todas las tareas en una lista.

Campos funcionales sugeridos para cada tarea:

- Identificador.
- Titulo.
- Descripcion.
- Estado completado o pendiente.
- Impacto.
- Confianza.
- Facilidad.
- Puntuacion ICE.
- Fecha de creacion.

### 3.2 Calculo manual del ICE

El usuario podra asignar manualmente los valores de:

- Impacto.
- Confianza.
- Facilidad.

La aplicacion calculara automaticamente el ICE cada vez que cambie uno de estos valores.

Ejemplo:

```txt
Impacto: 8
Confianza: 7
Facilidad: 6

ICE = 8 x 7 x 6 = 336
```

### 3.3 Calculo inteligente del ICE usando IA

La aplicacion permitira calcular una sugerencia de ICE a partir de la descripcion de la tarea.

Flujo esperado:

1. El usuario escribe el titulo y la descripcion de la tarea.
2. El usuario pulsa un boton, por ejemplo "Calcular ICE con IA".
3. La aplicacion envia la descripcion a una API de IA gratuita.
4. La IA devuelve valores sugeridos para impacto, confianza y facilidad.
5. La aplicacion actualiza los campos ICE de la tarea.
6. El usuario puede aceptar o modificar manualmente los valores.

Respuesta esperada de la IA:

```json
{
  "impact": 8,
  "confidence": 7,
  "ease": 6,
  "reason": "La tarea puede mejorar la organizacion del usuario y parece sencilla de ejecutar."
}
```

La explicacion de la IA puede mostrarse en pantalla como ayuda breve.

### 3.4 API de IA gratuita

Para mantener el proyecto simple y sin backend, se puede usar una API de IA gratuita que permita llamadas desde el frontend durante el curso.

Opciones posibles:

- OpenRouter con modelos gratuitos disponibles.
- Hugging Face Inference API con plan gratuito.
- Google AI Studio / Gemini API con cuota gratuita.

Recomendacion para el curso:

Usar una API que permita obtener una clave gratuita y realizar peticiones HTTP desde React con `fetch`.

Importante:

Como el MVP no tiene backend, la API key quedara expuesta en el navegador si se incluye directamente en el frontend. Esto es aceptable solo para un ejercicio educativo, usando una clave de prueba con limites y sin datos sensibles.

### 3.5 Ordenacion de tareas por prioridad

La lista de tareas se mostrara ordenada por puntuacion ICE de mayor a menor.

Las tareas con mayor ICE apareceran primero para indicar que deberian atenderse antes.

### 3.6 Indicador visual de prioridad

Cada tarea mostrara una etiqueta visual segun su puntuacion ICE:

- Alta prioridad.
- Media prioridad.
- Baja prioridad.

Criterio sugerido:

```txt
ICE >= 500: Alta prioridad
ICE >= 200 y < 500: Media prioridad
ICE < 200: Baja prioridad
```

### 3.7 Resumen basico

La aplicacion mostrara un pequeno resumen con:

- Total de tareas.
- Tareas pendientes.
- Tareas completadas.
- Tarea con mayor puntuacion ICE.

## 4. Fuera de alcance

El MVP no incluye:

- Backend.
- Autenticacion.
- Persistencia real en base de datos.
- Paginacion.
- Multiusuario.
- Tags o etiquetas.
- Filtros.
- Roles de usuario.
- Sincronizacion entre dispositivos.
- Notificaciones.
- Calendario.
- Subtareas.
- Adjuntos.
- Colaboracion en tiempo real.

## 5. Persistencia

El MVP no tendra persistencia real.

Para facilitar las pruebas durante el curso, los datos pueden mantenerse solo durante la sesion de uso.

Opcionalmente, puede existir guardado local temporal para evitar perder las tareas al recargar la pagina.

Si se usa guardado local temporal, debe explicarse que no es una persistencia real ni sustituye a una base de datos.

## 6. Pantallas o vistas principales

### 6.1 Vista principal

La aplicacion puede funcionar con una sola pantalla.

Elementos principales:

- Encabezado con nombre de la aplicacion.
- Formulario para crear o editar tareas.
- Boton para calcular ICE con IA.
- Resumen de tareas.
- Lista de tareas ordenadas por ICE.

### 6.2 Formulario de tarea

Campos:

- Titulo.
- Descripcion.
- Impacto.
- Confianza.
- Facilidad.
- Boton para calcular ICE manualmente o recalcular automaticamente.
- Boton para pedir sugerencia de ICE a la IA.
- Boton para guardar tarea.

### 6.3 Tarjeta de tarea

Cada tarea mostrara:

- Titulo.
- Descripcion.
- Estado.
- Impacto.
- Confianza.
- Facilidad.
- Puntuacion ICE.
- Nivel de prioridad.
- Boton para completar o reabrir.
- Boton para editar.
- Boton para eliminar.
- Explicacion breve generada por IA, si existe.

## 7. Reglas funcionales

- Una tarea debe tener titulo obligatorio.
- La descripcion es necesaria para usar el calculo con IA.
- Los valores de impacto, confianza y facilidad deben estar entre 1 y 10.
- El ICE se recalcula cuando cambian los valores.
- Las tareas se ordenan por ICE descendente.
- Las tareas completadas siguen apareciendo en la lista general.
- El usuario siempre puede modificar manualmente una sugerencia generada por IA.
- Si la API falla, la aplicacion debe mostrar un mensaje simple de error.

## 8. Manejo de errores

Errores contemplados:

- Intentar crear una tarea sin titulo.
- Intentar calcular ICE con IA sin descripcion.
- Fallo de conexion con la API de IA.
- Respuesta invalida de la API.
- Valores ICE fuera del rango permitido.

Mensajes sugeridos:

- "El titulo es obligatorio."
- "Escribe una descripcion para calcular el ICE con IA."
- "No se pudo obtener la sugerencia de IA. Intentalo de nuevo."
- "La respuesta de la IA no tiene el formato esperado."

## 9. Criterios de aceptacion

El MVP se considera completo cuando:

- El usuario puede crear tareas.
- El usuario puede ver una lista de tareas.
- El usuario puede editar y eliminar tareas.
- El usuario puede marcar tareas como completadas o pendientes.
- El usuario puede introducir impacto, confianza y facilidad.
- La aplicacion calcula correctamente el ICE.
- Las tareas se ordenan de mayor a menor ICE.
- El usuario puede pedir una sugerencia de ICE a una API de IA gratuita.
- La aplicacion actualiza los valores ICE con la respuesta de la IA.
- El usuario puede modificar los valores sugeridos.
- Existe un resumen basico de tareas.
- La aplicacion funciona sin backend, sin autenticacion y sin base de datos.

## 10. Entregable esperado

El entregable sera una aplicacion React sencilla, ejecutable en local, que permita gestionar tareas y priorizarlas mediante ICE con ayuda opcional de IA.

La aplicacion debe servir como proyecto didactico para practicar:

- Componentes.
- Props.
- Estado.
- Eventos.
- Formularios.
- Renderizado de listas.
- Renderizado condicional.
- Consumo de APIs.
- Separacion basica de responsabilidades.

## 11. Version recomendada del MVP

Para una primera entrega, se recomienda implementar en este orden:

1. Crear estructura del proyecto React.
2. Crear tareas manualmente.
3. Listar tareas.
4. Calcular ICE manualmente.
5. Ordenar tareas por ICE.
6. Marcar tareas como completadas.
7. Editar y eliminar tareas.
8. Agregar resumen basico.
9. Integrar API de IA para sugerir ICE desde la descripcion.
10. Manejar errores simples de la API.
