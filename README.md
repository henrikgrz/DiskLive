# DiskLive 💾

Monitor de salud S.M.A.R.T. para discos duros y SSD, con interfaz retro, para Windows 10 y 11.

## Funciones

- **Información del disco:** modelo, firmware, capacidad, temperatura y horas de encendido, en HDD, SSD SATA, NVMe y USB.
- **Estado de salud:** puntuación de 0 a 100 explicada y estimación de vida útil.
- **Tabla S.M.A.R.T.** con explicaciones de los atributos más comunes.
- **Historial y gráficas** de temperatura y salud.
- **Alertas** con sonido, notificaciones de Windows, correo, Telegram y Discord.
- **Herramientas:** comparador de discos, autotest S.M.A.R.T., escaneo de superficie y benchmark de lectura.
- **Informes** en HTML, PDF, CSV, JSON y TXT.
- **Temas retro:** Win95, CRT fósforo verde, terminal ámbar y synthwave.
- **Idiomas:** español e inglés.
- **Un easter egg** que los gamers de los 80 conocen bien.

## Requisitos

- Windows 10 u 11 de 64 bits. No hace falta instalar .NET.
- Los discos SATA, el escaneo de superficie y el benchmark necesitan permisos de administrador (**Herramientas → Reiniciar como administrador**). Los NVMe se leen sin ellos.

## Instalación

1. Entra en la sección **Releases** de este repositorio y descarga `DiskLive_Setup_v0.1.0.exe`.
2. Ábrelo y sigue los pasos del instalador.

> El instalador no está firmado digitalmente, así que Windows puede mostrar el aviso «Windows protegió su PC». Para continuar: **Más información → Ejecutar de todas formas**.

Para comprobar que la descarga es la original, ejecuta en PowerShell `Get-FileHash DiskLive_Setup_v0.1.0.exe` y compara el resultado con este SHA-256:

```
7006f1ad8b1cdb37b43be519f53be760b842a5082ec169be2b3137c8dae2bf49
```

## Atajos

| Atajo | Acción |
| :--- | :--- |
| F5 | Actualizar |
| Shift + F5 | Volver a detectar discos |
| Ctrl + C | Copiar informe |
| Ctrl + S | Exportar informe |
| Ctrl + H | Historial |
| Ctrl + E | Eventos |
| Ctrl + L | Salud y vida útil |
| Ctrl + O | Opciones |

## Línea de comandos

`disklive-cli.exe --json` devuelve los datos en JSON y `--verbose` da una salida detallada. Con `--simulate` puedes probarlo con discos simulados.

## Seguridad

DiskLive nunca escribe en los sectores del disco: el escaneo y el benchmark son de solo lectura. El autotest S.M.A.R.T. solo se inicia si tú lo pides y lo realiza el propio disco.

La puntuación y la vida útil son estimaciones. Haz copias de seguridad aunque el disco aparezca en buen estado.

## Créditos

- Diseño y desarrollo: Greses.
- Tipografías Press Start 2P y VT323 (SIL OFL 1.1).
- Usa ScottPlot, CommunityToolkit.Mvvm, SQLite y otros componentes, detallados en `THIRD-PARTY-NOTICES.md`.

DiskLive es un proyecto original, no afiliado a CrystalDiskInfo ni a ningún fabricante.

## Licencia

© 2026 Greses. Todos los derechos reservados.

**by: Greses**
