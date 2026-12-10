# RED-EMPRESARIAL

Configuración Cisco IOS de una red segmentada por VLAN. Los routers R1 y R2 comparten las puertas de enlace del segmento académico con HSRP. SMC1 enruta las VLAN internas y R3-DHCP centraliza la entrega de direcciones IP.

## Configuración por dispositivo

Abre el **procedimiento** para seguir el orden de configuración y las comprobaciones. El archivo de **configuración** contiene los comandos IOS. La **referencia** explica cada línea del archivo en su contexto.

| Equipo | Función | Configuración | Procedimiento | Referencia |
| --- | --- | --- | --- | --- |
| **ISP** | Rutas de retorno hacia la red empresarial | [TXT](MAIN/ISP.txt) | [Pasos](docs/procesos/ISP.txt) | [Comandos](docs/comandos/ISP.md) |
| **R1** | Puerta de enlace HSRP de respaldo y relay DHCP | [TXT](MAIN/R1.txt) | [Pasos](docs/procesos/R1.txt) | [Comandos](docs/comandos/R1.md) |
| **R2** | Puerta de enlace HSRP preferida y relay DHCP | [TXT](MAIN/R2.txt) | [Pasos](docs/procesos/R2.txt) | [Comandos](docs/comandos/R2.md) |
| **R3-DHCP** | Servidor DHCP y tránsito entre segmentos | [TXT](MAIN/R3-DHCP.txt) | [Pasos](docs/procesos/R3-DHCP.txt) | [Comandos](docs/comandos/R3-DHCP.md) |
| **SMC1** | Switch multicapa, SVI y administración SSH | [TXT](MAIN/SMC1.txt) | [Pasos](docs/procesos/SMC1.txt) | [Comandos](docs/comandos/SMC1.md) |
| **SW1** | Acceso académico y enlace EtherChannel | [TXT](MAIN/SW1.txt) | [Pasos](docs/procesos/SW1.txt) | [Comandos](docs/comandos/SW1.md) |
| **SW2** | Acceso académico y raíz de Spanning Tree | [TXT](MAIN/SW2.txt) | [Pasos](docs/procesos/SW2.txt) | [Comandos](docs/comandos/SW2.md) |
| **SW3** | Acceso de servidores, empleados, finanzas, TI y Wi-Fi | [TXT](MAIN/SW3.txt) | [Pasos](docs/procesos/SW3.txt) | [Comandos](docs/comandos/SW3.md) |
| **SW4** | Acceso Wi-Fi y administración por la VLAN de TI | [TXT](MAIN/SW4.txt) | [Pasos](docs/procesos/SW4.txt) | [Comandos](docs/comandos/SW4.md) |

### WLC y puntos de acceso

| Equipo | Función | Parámetros y pasos |
| --- | --- | --- |
| **WLC 3504** | Administra los perfiles Corporativos, Biblioteca y Campus con WPA2-Personal | [WLC.txt](MAIN/WLC.txt) |
| **AP-BIBLIOTECA** | Anuncia Corporativos y Biblioteca | [AP-BIBLIOTECA.txt](MAIN/AP-BIBLIOTECA.txt) |
| **AP-LOBBY** | Anuncia Corporativos y Campus | [AP-LOBBY.txt](MAIN/AP-LOBBY.txt) |

Consulta los campos de la interfaz, la asignación de WLAN y las pruebas de clientes en la [guía de red inalámbrica](docs/inalambrica.md).

## Topología lógica

El diagrama muestra las relaciones entre segmentos deducidas de los TXT. Las etiquetas de los enlaces indican la función o la red de tránsito.

```mermaid
flowchart TD
    INTERNET[Servidor externo simulado] ---|8.8.8.0/24| ISP[ISP]
    ISP ---|209.165.200.224/29| R3[R3-DHCP]
    R3 ---|5.36.75.100/30| R1[R1]
    R3 ---|5.36.75.104/30| R2[R2]
    R3 ---|5.36.75.96/30| SMC1[SMC1]
    R1 ---|HSRP| ACADEMICO[Acceso académico · SW1 y SW2]
    R2 ---|HSRP| ACADEMICO
    SMC1 ---|LACP · Po2| SW3[SW3]
    SMC1 ---|Troncal · VLAN 5–7| SW4[SW4]
    SW4 ---|VLAN 6| WLC[WLC 3504]
    SW4 ---|VLAN 6| APB[AP-BIBLIOTECA]
    SW4 ---|VLAN 6| APL[AP-LOBBY]
    classDef routing fill:#164e63,stroke:#22d3ee,color:#fff;
    classDef access fill:#312e81,stroke:#a5b4fc,color:#fff;
    class ISP,R3,R1,R2,SMC1 routing;
    class ACADEMICO,SW3,SW4,WLC,APB,APL,INTERNET access;
```

### Enlace con el ISP

| Equipo | Interfaz WAN | Dirección | Siguiente salto |
| --- | --- | --- | --- |
| ISP | `GigabitEthernet0/0/0` | `209.165.200.226/29` | `209.165.200.225` para las rutas de retorno a `5.36.64.0/21` y `5.36.72.0/22` |
| R3-DHCP | `GigabitEthernet0/3/0` | `209.165.200.225/29` | `209.165.200.226` para la ruta por defecto |

En el laboratorio, el puerto `GigabitEthernet0/0` del ISP usa `8.8.8.1/24` y actúa como puerta de enlace del servidor externo simulado `8.8.8.8/24`.

### VLAN y direccionamiento

| VLAN | Segmento | Red | Puerta de enlace | Asignación |
| --- | --- | --- | --- | --- |
| 2 | Servidores | `5.36.74.128/25` | `5.36.74.129` (SMC1) | Sin pool en R3-DHCP |
| 3 | Empleados | `5.36.74.0/25` | `5.36.74.1` (SMC1) | DHCP |
| 4 | Finanzas | `5.36.75.0/27` | `5.36.75.1` (SMC1) | DHCP |
| 5 | TI | `5.36.75.64/27` | `5.36.75.65` (SMC1) | DHCP y gestión estática de SW3/SW4 |
| 6 | Wi-Fi | `5.36.72.0/23` | `5.36.72.1` (SMC1) | DHCP para AP y clientes. WLC estático en `5.36.72.2` |
| 7 | Nativa de los enlaces entre SMC1, SW3 y SW4 | — | — | — |
| 300 | Docentes y estudiantes | `5.36.64.0/21` | `5.36.64.1` (HSRP 30) | DHCP |
| 500 | Académicos | `5.36.75.32/27` | `5.36.75.33` (HSRP 50) | DHCP |
| 999 | Administración y nativa del segmento académico | `5.36.75.112/29` | `5.36.75.113` (HSRP 99) | Gestión estática de SW1/SW2 |

## Aplicación y comprobación

1. Comprueba que el modelo del equipo y su cableado coinciden con las interfaces del TXT. Carga los pasos por bloques desde la consola IOS y revisa el resultado de cada bloque.
2. Completa `CLAVE_LOCAL_ADMIN` y `CLAVE_LOCAL_20260536` en una copia local de [SMC1.txt](MAIN/SMC1.txt) con las claves que se usarán en el laboratorio.
3. Revisa el estado de las interfaces, las VLAN y los enlaces antes de probar DHCP y el enrutamiento. Cada procedimiento incluye los comandos de comprobación y el resultado esperado.
4. Comprueba el enlace WAN con `show ip interface brief` y `show ip route`. Desde un cliente interno, prueba el servidor externo simulado en `8.8.8.8`.
5. Configura el WLC y sus AP según los TXT. Después de comprobar que ambos AP están registrados, prueba un cliente en cada uno de los tres perfiles WLAN.
