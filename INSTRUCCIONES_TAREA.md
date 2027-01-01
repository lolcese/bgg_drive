# Ejecución automática de `bgg_drive.py`

La descarga y actualización automática del gráfico se realiza mediante la tarea programada de Windows **`\BGGDrive`**.

- **Estado actual (2027-01-01):** `Disabled`
- **Frecuencia:** cada 15 minutos (`PT15M`)
- **Inicio original del trigger:** `2026-12-12T00:00:00-03:00`
- **Acción:**
  ```text
  wscript.exe //B //Nologo "C:\Datos\Luis\servicios_locales\run_hidden.vbs" "C:\Datos\Luis\servicios_locales\bgg_drive" "C:\Datos\Luis\servicios_locales\bgg_drive\venv\Scripts\python.exe" "C:\Datos\Luis\servicios_locales\bgg_drive\bgg_drive.py" "C:\Datos\Luis\servicios_locales\bgg_drive\log.txt"
  ```

> Nota: el archivo `crontab` de esta carpeta corresponde a una configuración antigua de Linux (`/home/lolcese/bgg_drive`) y no es el que se usa en Windows.

## Reiniciar la tarea

### Desde PowerShell
```powershell
Enable-ScheduledTask -TaskName 'BGGDrive'
```

### Verificar el estado
```powershell
Get-ScheduledTask -TaskName 'BGGDrive' | Select-Object TaskName, State
```

### Desde la interfaz gráfica
1. Abrir el **Programador de tareas** (`taskschd.msc`).
2. Ir a **Biblioteca del Programador de tareas**.
3. Clic derecho en **`BGGDrive`** → **Habilitar**.

## Detenerla nuevamente

```powershell
Disable-ScheduledTask -TaskName 'BGGDrive'
```

## Preparación para el próximo drive (2027)

Antes de habilitar la tarea para un nuevo año, actualizar en `bgg_drive.py`:
1. `anio = 2027` (línea 16).
2. Agregar la clave `'2027'` con su color en el diccionario `colores` (líneas 21–34).
3. Revisar `goal` si cambió la meta de supporters (línea 17).
