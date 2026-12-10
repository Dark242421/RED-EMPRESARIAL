# ISP · Referencia de comandos

Router de borde con las rutas de retorno hacia la red empresarial.

[Índice de dispositivos](../../README.md) · [Configuración TXT](../../MAIN/ISP.txt) · [Procedimiento TXT](../procesos/ISP.txt)

Las filas siguen el orden del TXT. El número de línea lleva al comando correspondiente en el archivo.

Antes de cargar las rutas, comprueba que `209.165.200.225` es alcanzable desde el ISP. Este archivo contiene el banner y el enrutamiento de retorno.

## Acceso e identificación

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [1](../../MAIN/ISP.txt#L1) | `enable` | Pasa del modo EXEC de usuario (`>`) a EXEC privilegiado (`#`), desde donde se puede configurar el equipo. |
| [2](../../MAIN/ISP.txt#L2) | `configure terminal` | Abre el modo de configuración global desde la consola. Los ajustes se aplican a la configuración en ejecución. |
| [3](../../MAIN/ISP.txt#L3) | `banner motd #ADVERTENCIA: Acceso solo autorizado. Luis Daniel Medrano Duran - 20260536#` | Define el aviso de acceso autorizado que IOS muestra al conectarse. Los dos caracteres `#` delimitan el mensaje. |

## Enrutamiento estático

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [4](../../MAIN/ISP.txt#L4) | `ip route 5.36.64.0 255.255.248.0 209.165.200.225` | Configura la ruta estática de retorno para `5.36.64.0/21` (5.36.64.0–5.36.71.255) vía `209.165.200.225`, hacia el lado empresarial del enlace. |
| [5](../../MAIN/ISP.txt#L5) | `ip route 5.36.72.0 255.255.252.0 209.165.200.225` | Configura la ruta estática de retorno para `5.36.72.0/22` (5.36.72.0–5.36.75.255) vía `209.165.200.225`, hacia el lado empresarial del enlace. |

## Guardado

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [6](../../MAIN/ISP.txt#L6) | `end` | Regresa directamente a EXEC privilegiado, incluso si hay un submodo de configuración abierto. |
| [7](../../MAIN/ISP.txt#L7) | `write memory` | Copia la configuración en ejecución al almacenamiento de inicio para conservarla después del reinicio. |
