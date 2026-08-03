# Préstamos de equipos  Aplicación para Ingeniería de Software II

Miniaplicación estática para la actividad individual de aseguramiento de calidad de software. No usa base de datos ni servidor, guarda los registros en el navegador mediante `localStorage`.

## Funcionalidad inicial

- Registra un préstamo de un equipo disponible.
- Evita registrar datos incompletos, una fecha de devolución anterior a la fecha de préstamo y el préstamo simultáneo del mismo equipo.
- Muestra los préstamos y permite registrar la devolución.
- Conserva los datos del navegador mientras no se restablezcan desde la aplicación.

## Inicio rápido

1. Copie esta carpeta a su repositorio individual o use el repositorio base como plantilla.
2. Abra `index.html` en el navegador para probarla localmente.
3. Implemente únicamente la mejora asignada en su ficha.
4. Registre dos casos de prueba en la sección final de este README.
5. Publique la aplicación en GitHub Pages y proporcione los enlaces solicitados.

## Archivos principales

- `index.html`: estructura y controles de la aplicación.
- `style.css`: diseño visual.
- `app.js`: catálogo, registros, validaciones y almacenamiento local.

## Casos de prueba de mi mejora

Reemplace esta tabla por los dos casos de su asignación. Incluya una captura por caso en el repositorio o muestre ambas pruebas en el video.

### Detalle de la actualización

Antes, cuando el campo "Solicitante" tenía menos de 3 caracteres, el sistema solo mostraba un mensaje de texto en línea debajo del formulario (poco visible y fácil de ignorar). Se actualizó la validación para que, en ese caso, se muestre un **popup modal** con una alerta restrictiva: bloquea la vista con un fondo oscuro, resalta el mensaje de error y obliga al usuario a cerrarlo (botón "Entendido", clic fuera del cuadro o tecla `Esc`) antes de continuar. El préstamo no se registra mientras el nombre no cumpla el mínimo de caracteres.

| Caso | Datos de entrada / acción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| CP-01: caso válido | En el campo "Solicitante" ingresar "WILSON", completar el resto del formulario (equipo, fecha de préstamo, fecha de devolución) y presionar "Registrar préstamo" | No aparece el popup; el préstamo se registra normalmente y se agrega a la lista de préstamos | El préstamo se registra sin mostrar el popup, tal como se esperaba | Aprobado |
| CP-02: caso límite o inválido | En el campo "Solicitante" ingresar "TI" (2 caracteres), completar el resto del formulario y presionar "Registrar préstamo" | Se muestra un popup modal con alerta restrictiva ("El nombre del solicitante debe tener al menos 3 caracteres...") en lugar del mensaje de texto en línea; el préstamo no se registra | Aparece el popup modal con la alerta y el registro se bloquea correctamente | Denegado/Fallido |

## Entrega

- URL del repositorio individual. https://github.com/zonnytda/01-IS2-apaza-bruna
- URL pública de GitHub Pages. https://zonnytda.github.io/01-IS2-apaza-bruna/
- README actualizado con los dos casos de prueba.
