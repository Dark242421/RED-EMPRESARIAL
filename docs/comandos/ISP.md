# ISP · Referencia de comandos

Router de borde entre R3-DHCP y la red del servidor externo simulado.

[Índice de dispositivos](../../README.md) · [Configuración TXT](../../MAIN/ISP.txt) · [Procedimiento TXT](../procesos/ISP.txt)

Las filas siguen el orden del TXT. El número de línea lleva al comando correspondiente en el archivo.

La WAN es `209.165.200.224/29`. El ISP usa `209.165.200.226` y tiene dos rutas de retorno por `209.165.200.225`, que corresponde a R3-DHCP. La interfaz `GigabitEthernet0/0` conecta la red `8.8.8.0/24` del servidor externo simulado.

## Acceso e identificación

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [1](../../MAIN/ISP.txt#L1) | `enable` | Pasa del modo EXEC de usuario (`>`) a EXEC privilegiado (`#`), desde donde se puede configurar el equipo. |
| [2](../../MAIN/ISP.txt#L2) | `configure terminal` | Abre el modo de configuración global desde la consola. Los ajustes se aplican a la configuración en ejecución. |
| [3](../../MAIN/ISP.txt#L3) | `hostname ISP` | Asigna el nombre `ISP` al equipo y actualiza el nombre que aparece en la consola. |
| [4](../../MAIN/ISP.txt#L4) | `banner motd #ADVERTENCIA: Acceso solo autorizado. Luis Daniel Medrano Duran - 20260536#` | Define el aviso de acceso autorizado que IOS muestra al conectarse. Los dos caracteres `#` delimitan el mensaje. |

## GigabitEthernet0/0/0

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [5](../../MAIN/ISP.txt#L5) | `interface GigabitEthernet0/0/0` | Abre el modo de configuración del puerto físico `GigabitEthernet0/0/0`. Los comandos siguientes actúan sobre ese puerto hasta salir del submodo. |
| [6](../../MAIN/ISP.txt#L6) | `ip address 209.165.200.226 255.255.255.248` | Asigna `209.165.200.226/29` como extremo WAN del ISP hacia R3-DHCP. La máscara `255.255.255.248` define la parte de red y de host. |
| [7](../../MAIN/ISP.txt#L7) | `no shutdown` | Habilita administrativamente la interfaz. El estado operativo también depende del enlace y, en una SVI, del estado de su VLAN. |
| [8](../../MAIN/ISP.txt#L8) | `exit` | Cierra el bloque `GigabitEthernet0/0/0` y vuelve al modo de configuración global. |

## GigabitEthernet0/0

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [9](../../MAIN/ISP.txt#L9) | `interface GigabitEthernet0/0` | Abre el modo de configuración del puerto físico `GigabitEthernet0/0`. Los comandos siguientes actúan sobre ese puerto hasta salir del submodo. |
| [10](../../MAIN/ISP.txt#L10) | `ip address 8.8.8.1 255.255.255.0` | Asigna `8.8.8.1/24` como puerta de enlace de la red del servidor externo simulado. La máscara `255.255.255.0` define la parte de red y de host. |
| [11](../../MAIN/ISP.txt#L11) | `no shutdown` | Habilita administrativamente la interfaz. El estado operativo también depende del enlace y, en una SVI, del estado de su VLAN. |
| [12](../../MAIN/ISP.txt#L12) | `exit` | Cierra el bloque `GigabitEthernet0/0` y vuelve al modo de configuración global. |

## Enrutamiento estático

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [13](../../MAIN/ISP.txt#L13) | `ip route 5.36.64.0 255.255.248.0 209.165.200.225` | Configura la ruta estática de retorno para `5.36.64.0/21` (5.36.64.0–5.36.71.255) vía `209.165.200.225` (R3-DHCP en el enlace WAN). |
| [14](../../MAIN/ISP.txt#L14) | `ip route 5.36.72.0 255.255.252.0 209.165.200.225` | Configura la ruta estática de retorno para `5.36.72.0/22` (5.36.72.0–5.36.75.255) vía `209.165.200.225` (R3-DHCP en el enlace WAN). |

## Guardado

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [15](../../MAIN/ISP.txt#L15) | `end` | Regresa directamente a EXEC privilegiado, incluso si hay un submodo de configuración abierto. |
| [16](../../MAIN/ISP.txt#L16) | `write memory` | Copia la configuración en ejecución al almacenamiento de inicio para conservarla después del reinicio. |
