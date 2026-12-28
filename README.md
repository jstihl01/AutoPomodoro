# AutoPomodoro

<p align="center">
  <img src="assets/autopomodoro-icon.png" width="220" alt="Logo de AutoPomodoro">
</p>

<p align="center">
  <a href="https://github.com/jstihl01/AutoPomodoro/releases/download/v2.0.1/AutoPomodoro-Setup-v2.0.1.exe">
    <img src="assets/descargar.svg" width="220" alt="Descargar">
  </a>
</p>

Temporizador Pomodoro para Windows que sincroniza los periodos de trabajo y descanso con la hora local. Ofrece ciclos de 25/5 y 50/10 minutos, una ventana superpuesta y un widget en la barra de tareas.

## Instalación

1. Descarga e instala AutoPomodoro para Windows 11 x64.
2. Abre la aplicación: el contador se ajustará automáticamente a la fase correspondiente a la hora local.
3. En Ajustes, elige entre los ciclos **25/5** y **50/10** y regula el volumen.

El instalador de la versión estable 2.0.1 puede mostrar un aviso de Windows SmartScreen porque no está firmado. La guía explica cómo verificar su integridad y qué datos se eliminan al desinstalarlo.

[Instalación y Verificación](docs/instalacion-y-verificacion.md)

## Uso

Consulta el tiempo restante en la ventana principal o minimízala para usar la aplicación como  widget en la barra de tareas. AutoPomodoro emite un aviso sonoro al comenzar y terminar los descansos.

[Guía de Uso Ilustrada](docs/guia-de-uso.md)

## Desarrollo y Pruebas

AutoPomodoro está desarrollado en **C# con WPF y .NET**. Incluye pruebas del reloj y de integración, además de comprobaciones de instalación.

[Guía de Desarrollo y Compilación](docs/desarrollo-y-compilacion.md)

## Privacidad y Datos

La aplicación funciona sin conexión, cuentas ni telemetría. Guarda sus ajustes localmente en `%LocalAppData%\AutoPomodoro`.

Windows conserva el control sobre los bloqueos manuales, las políticas de energía, los protectores de pantalla y la suspensión forzada. La superposición se aplica al escritorio normal.
