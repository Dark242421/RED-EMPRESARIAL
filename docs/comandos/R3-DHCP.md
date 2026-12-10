# R3-DHCP · Referencia de comandos

Servidor DHCP de seis redes y router de tránsito entre R1, R2, SMC1 e ISP.

[Índice de dispositivos](../../README.md) · [Configuración TXT](../../MAIN/R3-DHCP.txt) · [Procedimiento TXT](../procesos/R3-DHCP.txt)

Las filas siguen el orden del TXT. El número de línea lleva al comando correspondiente en el archivo.

El enlace WAN de R3-DHCP usa `209.165.200.225/29` en `GigabitEthernet0/3/0` y apunta la ruta por defecto a `209.165.200.226` en el ISP.

Las rutas académicas duplicadas tienen igual distancia administrativa y pueden coexistir si IOS resuelve ambos siguientes saltos. La elección HSRP actúa en la puerta de enlace de cada VLAN.

El servidor puede asignar 5.36.74.2–5.36.74.126 a Empleados, 5.36.75.2–5.36.75.30 a Finanzas, 5.36.75.66–5.36.75.92 a TI, 5.36.72.3–5.36.73.254 a Wi-Fi, 5.36.64.4–5.36.71.254 a Docentes y 5.36.75.36–5.36.75.62 a Académicos. Los rangos se calculan a partir de las máscaras y exclusiones, antes de considerar concesiones activas.

## Acceso e identificación

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [1](../../MAIN/R3-DHCP.txt#L1) | `enable` | Pasa del modo EXEC de usuario (`>`) a EXEC privilegiado (`#`), desde donde se puede configurar el equipo. |
| [2](../../MAIN/R3-DHCP.txt#L2) | `configure terminal` | Abre el modo de configuración global desde la consola. Los ajustes se aplican a la configuración en ejecución. |
| [3](../../MAIN/R3-DHCP.txt#L3) | `hostname R3-DHCP` | Asigna el nombre `R3-DHCP` al equipo y actualiza el nombre que aparece en la consola. |
| [4](../../MAIN/R3-DHCP.txt#L4) | `banner motd #ADVERTENCIA: Acceso solo autorizado. Luis Daniel Medrano Duran - 20260536#` | Define el aviso de acceso autorizado que IOS muestra al conectarse. Los dos caracteres `#` delimitan el mensaje. |

## GigabitEthernet0/0/0

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [5](../../MAIN/R3-DHCP.txt#L5) | `interface GigabitEthernet0/0/0` | Abre el modo de configuración del puerto físico `GigabitEthernet0/0/0`. Los comandos siguientes actúan sobre ese puerto hasta salir del submodo. |
| [6](../../MAIN/R3-DHCP.txt#L6) | `ip address 5.36.75.101 255.255.255.252` | Asigna `5.36.75.101/30` como extremo de R3-DHCP hacia R1. La máscara `255.255.255.252` define la parte de red y de host. |
| [7](../../MAIN/R3-DHCP.txt#L7) | `no shutdown` | Habilita administrativamente la interfaz. El estado operativo también depende del enlace y, en una SVI, del estado de su VLAN. |
| [8](../../MAIN/R3-DHCP.txt#L8) | `exit` | Cierra el bloque `GigabitEthernet0/0/0` y vuelve al modo de configuración global. |

## GigabitEthernet0/1/0

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [9](../../MAIN/R3-DHCP.txt#L9) | `interface GigabitEthernet0/1/0` | Abre el modo de configuración del puerto físico `GigabitEthernet0/1/0`. Los comandos siguientes actúan sobre ese puerto hasta salir del submodo. |
| [10](../../MAIN/R3-DHCP.txt#L10) | `ip address 5.36.75.105 255.255.255.252` | Asigna `5.36.75.105/30` como extremo de R3-DHCP hacia R2. La máscara `255.255.255.252` define la parte de red y de host. |
| [11](../../MAIN/R3-DHCP.txt#L11) | `no shutdown` | Habilita administrativamente la interfaz. El estado operativo también depende del enlace y, en una SVI, del estado de su VLAN. |
| [12](../../MAIN/R3-DHCP.txt#L12) | `exit` | Cierra el bloque `GigabitEthernet0/1/0` y vuelve al modo de configuración global. |

## GigabitEthernet0/2/0

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [13](../../MAIN/R3-DHCP.txt#L13) | `interface GigabitEthernet0/2/0` | Abre el modo de configuración del puerto físico `GigabitEthernet0/2/0`. Los comandos siguientes actúan sobre ese puerto hasta salir del submodo. |
| [14](../../MAIN/R3-DHCP.txt#L14) | `ip address 5.36.75.97 255.255.255.252` | Asigna `5.36.75.97/30` como extremo de R3-DHCP hacia SMC1. La máscara `255.255.255.252` define la parte de red y de host. |
| [15](../../MAIN/R3-DHCP.txt#L15) | `no shutdown` | Habilita administrativamente la interfaz. El estado operativo también depende del enlace y, en una SVI, del estado de su VLAN. |
| [16](../../MAIN/R3-DHCP.txt#L16) | `exit` | Cierra el bloque `GigabitEthernet0/2/0` y vuelve al modo de configuración global. |

## GigabitEthernet0/3/0

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [17](../../MAIN/R3-DHCP.txt#L17) | `interface GigabitEthernet0/3/0` | Abre el modo de configuración del puerto físico `GigabitEthernet0/3/0`. Los comandos siguientes actúan sobre ese puerto hasta salir del submodo. |
| [18](../../MAIN/R3-DHCP.txt#L18) | `ip address 209.165.200.225 255.255.255.248` | Asigna `209.165.200.225/29` como extremo WAN de R3-DHCP hacia el ISP. La máscara `255.255.255.248` define la parte de red y de host. |
| [19](../../MAIN/R3-DHCP.txt#L19) | `no shutdown` | Habilita administrativamente la interfaz. El estado operativo también depende del enlace y, en una SVI, del estado de su VLAN. |
| [20](../../MAIN/R3-DHCP.txt#L20) | `exit` | Cierra el bloque `GigabitEthernet0/3/0` y vuelve al modo de configuración global. |

## Exclusiones DHCP

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [21](../../MAIN/R3-DHCP.txt#L21) | `ip dhcp excluded-address 5.36.74.1` | Excluye `5.36.74.1` de las concesiones DHCP porque es la puerta de enlace de Empleados. |
| [22](../../MAIN/R3-DHCP.txt#L22) | `ip dhcp excluded-address 5.36.75.1` | Excluye `5.36.75.1` de las concesiones DHCP porque es la puerta de enlace de Finanzas. |
| [23](../../MAIN/R3-DHCP.txt#L23) | `ip dhcp excluded-address 5.36.75.65` | Excluye `5.36.75.65` de las concesiones DHCP porque es la puerta de enlace de TI. |
| [24](../../MAIN/R3-DHCP.txt#L24) | `ip dhcp excluded-address 5.36.72.1 5.36.72.2` | Excluye del reparto todas las direcciones de `5.36.72.1` a `5.36.72.2`, inclusive. El intervalo reserva la puerta de enlace de Wi-Fi y la IP de gestión del WLC en 5.36.72.2. |
| [25](../../MAIN/R3-DHCP.txt#L25) | `ip dhcp excluded-address 5.36.64.1 5.36.64.3` | Excluye del reparto todas las direcciones de `5.36.64.1` a `5.36.64.3`, inclusive. El intervalo reserva la IP virtual de Docentes y las dos IP propias de R1 y R2. |
| [26](../../MAIN/R3-DHCP.txt#L26) | `ip dhcp excluded-address 5.36.75.33 5.36.75.35` | Excluye del reparto todas las direcciones de `5.36.75.33` a `5.36.75.35`, inclusive. El intervalo reserva la IP virtual de Académicos y las dos IP propias de R1 y R2. |
| [27](../../MAIN/R3-DHCP.txt#L27) | `ip dhcp excluded-address 5.36.75.93 5.36.75.94` | Excluye del reparto todas las direcciones de `5.36.75.93` a `5.36.75.94`, inclusive. El intervalo reserva las IP de gestión de SW3 y SW4 en TI. |

## Pool Empleados

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [28](../../MAIN/R3-DHCP.txt#L28) | `ip dhcp pool Empleados` | Crea o selecciona el ámbito `Empleados` y abre su submodo de configuración DHCP. |
| [29](../../MAIN/R3-DHCP.txt#L29) | `network 5.36.74.0 255.255.255.128` | Define `5.36.74.0/25` como la red de este pool. IOS utiliza la máscara para delimitar las direcciones de host elegibles y aplica las exclusiones globales. |
| [30](../../MAIN/R3-DHCP.txt#L30) | `default-router 5.36.74.1` | Entrega a los clientes DHCP `5.36.74.1` como puerta de enlace IPv4. En los pools académicos, esa IP es la puerta de enlace virtual de HSRP. |
| [31](../../MAIN/R3-DHCP.txt#L31) | `dns-server 5.36.74.131` | Entrega `5.36.74.131` como servidor DNS a los clientes de este pool para resolver nombres. La dirección pertenece a la red de Servidores. |
| [32](../../MAIN/R3-DHCP.txt#L32) | `exit` | Cierra el bloque `Empleados` y vuelve al modo de configuración global. |

## Pool Finanzas

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [33](../../MAIN/R3-DHCP.txt#L33) | `ip dhcp pool Finanzas` | Crea o selecciona el ámbito `Finanzas` y abre su submodo de configuración DHCP. |
| [34](../../MAIN/R3-DHCP.txt#L34) | `network 5.36.75.0 255.255.255.224` | Define `5.36.75.0/27` como la red de este pool. IOS utiliza la máscara para delimitar las direcciones de host elegibles y aplica las exclusiones globales. |
| [35](../../MAIN/R3-DHCP.txt#L35) | `default-router 5.36.75.1` | Entrega a los clientes DHCP `5.36.75.1` como puerta de enlace IPv4. En los pools académicos, esa IP es la puerta de enlace virtual de HSRP. |
| [36](../../MAIN/R3-DHCP.txt#L36) | `dns-server 5.36.74.131` | Entrega `5.36.74.131` como servidor DNS a los clientes de este pool para resolver nombres. La dirección pertenece a la red de Servidores. |
| [37](../../MAIN/R3-DHCP.txt#L37) | `exit` | Cierra el bloque `Finanzas` y vuelve al modo de configuración global. |

## Pool TI

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [38](../../MAIN/R3-DHCP.txt#L38) | `ip dhcp pool TI` | Crea o selecciona el ámbito `TI` y abre su submodo de configuración DHCP. |
| [39](../../MAIN/R3-DHCP.txt#L39) | `network 5.36.75.64 255.255.255.224` | Define `5.36.75.64/27` como la red de este pool. IOS utiliza la máscara para delimitar las direcciones de host elegibles y aplica las exclusiones globales. |
| [40](../../MAIN/R3-DHCP.txt#L40) | `default-router 5.36.75.65` | Entrega a los clientes DHCP `5.36.75.65` como puerta de enlace IPv4. En los pools académicos, esa IP es la puerta de enlace virtual de HSRP. |
| [41](../../MAIN/R3-DHCP.txt#L41) | `dns-server 5.36.74.131` | Entrega `5.36.74.131` como servidor DNS a los clientes de este pool para resolver nombres. La dirección pertenece a la red de Servidores. |
| [42](../../MAIN/R3-DHCP.txt#L42) | `exit` | Cierra el bloque `TI` y vuelve al modo de configuración global. |

## Pool WIFI

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [43](../../MAIN/R3-DHCP.txt#L43) | `ip dhcp pool WIFI` | Crea o selecciona el ámbito `WIFI` y abre su submodo de configuración DHCP. |
| [44](../../MAIN/R3-DHCP.txt#L44) | `network 5.36.72.0 255.255.254.0` | Define `5.36.72.0/23` como la red de este pool. IOS utiliza la máscara para delimitar las direcciones de host elegibles y aplica las exclusiones globales. |
| [45](../../MAIN/R3-DHCP.txt#L45) | `default-router 5.36.72.1` | Entrega a los clientes DHCP `5.36.72.1` como puerta de enlace IPv4. En los pools académicos, esa IP es la puerta de enlace virtual de HSRP. |
| [46](../../MAIN/R3-DHCP.txt#L46) | `dns-server 5.36.74.131` | Entrega `5.36.74.131` como servidor DNS a los clientes de este pool para resolver nombres. La dirección pertenece a la red de Servidores. |
| [47](../../MAIN/R3-DHCP.txt#L47) | `exit` | Cierra el bloque `WIFI` y vuelve al modo de configuración global. |

## Pool DOCENTES

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [48](../../MAIN/R3-DHCP.txt#L48) | `ip dhcp pool DOCENTES` | Crea o selecciona el ámbito `DOCENTES` y abre su submodo de configuración DHCP. |
| [49](../../MAIN/R3-DHCP.txt#L49) | `network 5.36.64.0 255.255.248.0` | Define `5.36.64.0/21` como la red de este pool. IOS utiliza la máscara para delimitar las direcciones de host elegibles y aplica las exclusiones globales. |
| [50](../../MAIN/R3-DHCP.txt#L50) | `default-router 5.36.64.1` | Entrega a los clientes DHCP `5.36.64.1` como puerta de enlace IPv4. En los pools académicos, esa IP es la puerta de enlace virtual de HSRP. |
| [51](../../MAIN/R3-DHCP.txt#L51) | `dns-server 5.36.74.131` | Entrega `5.36.74.131` como servidor DNS a los clientes de este pool para resolver nombres. La dirección pertenece a la red de Servidores. |
| [52](../../MAIN/R3-DHCP.txt#L52) | `exit` | Cierra el bloque `DOCENTES` y vuelve al modo de configuración global. |

## Pool Academicos

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [53](../../MAIN/R3-DHCP.txt#L53) | `ip dhcp pool Academicos` | Crea o selecciona el ámbito `Academicos` y abre su submodo de configuración DHCP. |
| [54](../../MAIN/R3-DHCP.txt#L54) | `network 5.36.75.32 255.255.255.224` | Define `5.36.75.32/27` como la red de este pool. IOS utiliza la máscara para delimitar las direcciones de host elegibles y aplica las exclusiones globales. |
| [55](../../MAIN/R3-DHCP.txt#L55) | `default-router 5.36.75.33` | Entrega a los clientes DHCP `5.36.75.33` como puerta de enlace IPv4. En los pools académicos, esa IP es la puerta de enlace virtual de HSRP. |
| [56](../../MAIN/R3-DHCP.txt#L56) | `dns-server 5.36.74.131` | Entrega `5.36.74.131` como servidor DNS a los clientes de este pool para resolver nombres. La dirección pertenece a la red de Servidores. |
| [57](../../MAIN/R3-DHCP.txt#L57) | `exit` | Cierra el bloque `Academicos` y vuelve al modo de configuración global. |

## Enrutamiento estático

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [58](../../MAIN/R3-DHCP.txt#L58) | `ip route 5.36.74.128 255.255.255.128 5.36.75.98` | Agrega una ruta estática al segmento Servidores (`5.36.74.128/25`) vía `5.36.75.98` (SMC1). |
| [59](../../MAIN/R3-DHCP.txt#L59) | `ip route 5.36.74.0 255.255.255.128 5.36.75.98` | Agrega una ruta estática al segmento Empleados (`5.36.74.0/25`) vía `5.36.75.98` (SMC1). |
| [60](../../MAIN/R3-DHCP.txt#L60) | `ip route 5.36.75.0 255.255.255.224 5.36.75.98` | Agrega una ruta estática al segmento Finanzas (`5.36.75.0/27`) vía `5.36.75.98` (SMC1). |
| [61](../../MAIN/R3-DHCP.txt#L61) | `ip route 5.36.75.64 255.255.255.224 5.36.75.98` | Agrega una ruta estática al segmento TI (`5.36.75.64/27`) vía `5.36.75.98` (SMC1). |
| [62](../../MAIN/R3-DHCP.txt#L62) | `ip route 5.36.72.0 255.255.254.0 5.36.75.98` | Agrega una ruta estática al segmento Wi-Fi (`5.36.72.0/23`) vía `5.36.75.98` (SMC1). |
| [63](../../MAIN/R3-DHCP.txt#L63) | `ip route 5.36.64.0 255.255.248.0 5.36.75.106` | Agrega una ruta estática al segmento Docentes y estudiantes (`5.36.64.0/21`) vía `5.36.75.106` (R2). |
| [64](../../MAIN/R3-DHCP.txt#L64) | `ip route 5.36.64.0 255.255.248.0 5.36.75.102` | Agrega una ruta estática al segmento Docentes y estudiantes (`5.36.64.0/21`) vía `5.36.75.102` (R1). |
| [65](../../MAIN/R3-DHCP.txt#L65) | `ip route 5.36.75.32 255.255.255.224 5.36.75.106` | Agrega una ruta estática al segmento Académicos (`5.36.75.32/27`) vía `5.36.75.106` (R2). |
| [66](../../MAIN/R3-DHCP.txt#L66) | `ip route 5.36.75.32 255.255.255.224 5.36.75.102` | Agrega una ruta estática al segmento Académicos (`5.36.75.32/27`) vía `5.36.75.102` (R1). |
| [67](../../MAIN/R3-DHCP.txt#L67) | `ip route 5.36.75.112 255.255.255.248 5.36.75.106` | Agrega una ruta estática al segmento Administración académica (`5.36.75.112/29`) vía `5.36.75.106` (R2). |
| [68](../../MAIN/R3-DHCP.txt#L68) | `ip route 5.36.75.112 255.255.255.248 5.36.75.102` | Agrega una ruta estática al segmento Administración académica (`5.36.75.112/29`) vía `5.36.75.102` (R1). |
| [69](../../MAIN/R3-DHCP.txt#L69) | `ip route 0.0.0.0 0.0.0.0 209.165.200.226` | Instala la ruta por defecto IPv4 (`0.0.0.0/0`) vía `209.165.200.226` (ISP en el enlace WAN). Se utiliza cuando no hay una ruta más específica y el siguiente salto es resoluble. |

## Guardado

| Línea | Comando IOS | Qué hace |
| ---: | --- | --- |
| [70](../../MAIN/R3-DHCP.txt#L70) | `end` | Regresa directamente a EXEC privilegiado, incluso si hay un submodo de configuración abierto. |
| [71](../../MAIN/R3-DHCP.txt#L71) | `write memory` | Copia la configuración en ejecución al almacenamiento de inicio para conservarla después del reinicio. |

## Documentación de Cisco

- [Cisco · Servidor DHCP de IOS XE](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr/configuration/xe-2/dhcp-xe-2-book/config-dhcp-server-xe.html)
- [Cisco · Agente de relay DHCP](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr/configuration/xe-2/dhcp-relay-agent-xe.html)
