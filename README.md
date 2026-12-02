# Registro de actividad TopCat: instalador (Windows)

1. Clic derecho en Inicio › **Terminal (Administrador)**.
2. Copia este comando (botón de copiar a la derecha), pégalo con clic derecho y Enter:

```powershell
cd $env:TEMP; curl.exe -fsSL -o tc.zip https://github.com/ignaciomoyas/topcat-instalador/releases/latest/download/TopCat-Registro.zip; tar -xf tc.zip; powershell -NoProfile -ExecutionPolicy Bypass -File .\TopCat-Registro\windows\programa\instalar.ps1
```

3. Nombre del puesto (ej. `consulta1`) y Enter. En días: Enter (7).
4. Debe decir **REGISTRANDO: SÍ** y **Actualizaciones automáticas: cada 30 minutos**.

## Revisar que quedó bien

En la misma Terminal (Administrador), copia y pega:

```powershell
Get-Content C:\TopCatRegistro\programa\version.txt; Get-ScheduledTask 'TopCat Registro*' | Select TaskName,State; C:\TopCatRegistro\estado.cmd
```

Debe mostrar **v1.1.0**, dos tareas (**TopCat Registro de actividad** y **TopCat Registro actualizador**, en **Ready** o **Running**) y **Registrando ahora: sí**.
