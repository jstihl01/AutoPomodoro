# Guía de Uso


Las capturas muestran [AutoPomodoro 2.0.2 preliminar](https://github.com/jstihl01/AutoPomodoro/releases/tag/v2.0.2-preview) con horas de ejemplo. El texto de fase del widget y el atajo `F2` están disponibles desde esa versión.

### Lee el contador

Abre **AutoPomodoro** desde el menú Inicio o desde su acceso directo. La fase depende de la hora local. El número indica cuánto tiempo queda hasta el siguiente cambio.

| Trabajo 25/5                                                                                                                                                                          | Trabajo 50/10                                                                                                                | Descanso                                                                                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| <img src="images/trabajo-25-5.jpg" width="220" alt="Ventana verde en modo 25/5. A las 14:15 quedan 10 minutos de trabajo. En la esquina superior derecha están minimizar y Ajustes."> | <img src="images/trabajo-50-10.jpg" width="220" alt="Ventana roja en modo 50/10. A las 14:15 quedan 35 minutos de trabajo."> | <img src="images/descanso.jpg" width="220" alt="Ventana azul durante el descanso 25/5. A las 14:27 quedan 3 minutos de descanso."> |

- **25/5.** El trabajo comienza a los minutos `:00` y `:30`. El descanso comienza a los minutos `:25` y `:55`.
- **50/10.** El trabajo comienza a la hora en punto. El descanso comienza al minuto `:50`.
- Un tono anuncia el descanso y tres tonos anuncian la vuelta al trabajo. Al abrir AutoPomodoro, cambiar de modo o reajustar el reloj, se actualiza en silencio.

Puedes arrastrar el fondo para mover la ventana y sus bordes para cambiar el tamaño. Permanece encima de las ventanas normales.

### Elige el modo y el volumen

Pulsa el **engranaje** de la esquina superior derecha para abrir Ajustes.

<img src="images/ajustes.jpg" width="380" alt="Panel Ajustes con el botón Probar volumen, el deslizador al 60 %, los modos 25/5 y 50/10, Restablecer ajustes y Listo.">

1. Elige **25/5** o **50/10**.
2. Regula el volumen entre **0 % y 100 %**. Pulsa el altavoz para escuchar una prueba al nivel elegido.
3. Pulsa **LISTO** o `Esc` para aplicar y guardar los cambios. **Restablecer ajustes** recupera también el tamaño y la posición de la ventana al cerrar el panel.

### Usa el widget en la barra de tareas

Pulsa **minimizar** (el botón a la izquierda del engranaje). El contador pasa a una cápsula junto al área de notificación de la barra principal.

| Contador del widget | Panel de volumen |
| --- | --- |
| <img src="images/widget.jpg" width="175" alt="Widget con altavoz a la izquierda, 10:00 restantes y la etiqueta TRABAJO 25/5."> | <img src="images/widget-volumen.jpg" width="212" alt="Panel emergente del widget con el volumen al 60 % y el deslizador enfocado."> |

- Pulsa **el contador** para volver a la ventana principal y abrir Ajustes desde el engranaje. Volver a abrir el acceso directo también recupera la ventana.
- Pasa el puntero por **el altavoz** para mostrar el volumen. Pulsa el icono para silenciar o volver al último nivel audible.
- Con el foco en el widget, pulsa `F2` para ir al deslizador y usa las flechas para ajustar el volumen. `Esc` devuelve el foco al altavoz.
- El widget se oculta con la barra de tareas o ante una ventana a pantalla completa. Si la barra horizontal principal deja de estar disponible, se recupera la ventana y se conserva la vista preferida para el próximo arranque.

### Cierra AutoPomodoro

Pulsa `Alt+F4` con el foco en la ventana o en el widget. También puedes cerrar la ventana desde su icono en la barra de tareas. Mientras AutoPomodoro está abierto, solicita a Windows que mantenga activos el equipo y la pantalla.

Los ajustes se guardan en `%LocalAppData%\AutoPomodoro\settings.json`. Si aparece un aviso de guardado pendiente, vuelve a Ajustes y pulsa **LISTO** para reintentar.
