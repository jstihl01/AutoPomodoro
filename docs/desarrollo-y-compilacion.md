# Desarrollo y Compilación


- Windows 11 x64
- SDK de .NET 10 indicado en `global.json`
- Inno Setup 6.3.0 o posterior
- Git

```powershell
.\build.ps1 -TestInstaller
```

El script comprueba el compilador de Inno Setup antes de compilar, ejecuta las pruebas de reloj e integración WPF y comprueba el arranque y el runtime del ejecutable autocontenido. `-TestInstaller` añade la instalación, reinstalación y desinstalación en rutas temporales con un identificador distinto. Los artefactos quedan en `releases\` con el número de versión en el nombre. Conserva juntos el instalador, su SHA-256 y el archivo `.build.json`, que registra el commit, el estado de las fuentes, el SDK, Inno Setup y los runtimes incluidos.

Para una entrega firmada, prepara un commit limpio, un certificado de firma de código con clave privada en `CurrentUser\My` y el `signtool.exe` del SDK de Windows.

```powershell
.\build.ps1 -TestInstaller -Release -SignTool 'C:\ruta\signtool.exe' -CertificateThumbprint '<huella>'
```

Ese modo verifica la firma y el sello de tiempo del instalador y del desinstalador antes de generar el checksum. Vuelve a compilar y distribuir la aplicación al incorporar parches del runtime autocontenido. Actualiza el instalador y el checksum del README a la misma etiqueta de GitHub y publica el manifiesto de la misma compilación.
