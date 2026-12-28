# Instalación y Verificación


El [botón de descarga](https://github.com/jstihl01/AutoPomodoro/releases/download/v2.0.1/AutoPomodoro-Setup-v2.0.1.exe) descarga la versión estable 2.0.1 para Windows 11 x64. El instalador funciona por usuario y crea accesos en el escritorio y en el menú Inicio. Volver a ejecutarlo actualiza la aplicación y conserva los ajustes.

Windows SmartScreen puede advertir que el instalador 2.0.1 carece de firma Authenticode. Para comprobar la integridad de la descarga, compara el resultado con el [SHA-256 de v2.0.1](https://github.com/jstihl01/AutoPomodoro/releases/download/v2.0.1/AutoPomodoro-Setup-v2.0.1.exe.sha256). El SHA-256 verifica el archivo, mientras que la firma Authenticode identifica al editor.

```powershell
Get-FileHash .\AutoPomodoro-Setup-v2.0.1.exe -Algorithm SHA256
```

Desde 2.0.2, la desinstalación retira solo los archivos de ajustes propios de `%LocalAppData%\AutoPomodoro` y elimina la carpeta si queda vacía. La carpeta heredada `%LocalAppData%\Pomodoro` se conserva íntegra. La versión 2.0.1 elimina ambas carpetas completas al desinstalar.
