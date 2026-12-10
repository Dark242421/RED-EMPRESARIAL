# Red inalámbrica

El WLC 3504 administra dos AP ligeros 3702i. Los tres perfiles WLAN comparten la VLAN 6 y obtienen direcciones de R3-DHCP. El grupo de cada AP determina qué SSID anuncia en su zona.

[Índice](../README.md) · [WLC](../MAIN/WLC.txt) · [AP-BIBLIOTECA](../MAIN/AP-BIBLIOTECA.txt) · [AP-LOBBY](../MAIN/AP-LOBBY.txt)

## Conexiones y direccionamiento

| Equipo | Puerto de SW4 | IPv4 | VLAN |
| --- | --- | --- | --- |
| WLC, puerto 1 | `GigabitEthernet0/2` | `5.36.72.2/23`, estática | 6 de acceso |
| AP-BIBLIOTECA, `GigabitEthernet0` | `FastEthernet0/2` | DHCP | 6 nativa |
| AP-LOBBY, `GigabitEthernet0` | `FastEthernet0/3` | DHCP | 6 nativa |

- **Management VLAN ID `0`.** El WLC envía tramas sin etiqueta por el puerto 1. SW4 las asigna a la VLAN 6 porque su puerto Gi0/2 es de acceso en esa VLAN. El identificador `0` se coloca en el WLC.
- **Puerta de enlace `5.36.72.1`.** Es la SVI de la VLAN 6 en SMC1. Los AP pueden alcanzar el WLC dentro de la misma VLAN. Para DHCP, el relay de SMC1 envía las solicitudes de la VLAN a `5.36.75.97`.
- **Gestión del WLC `5.36.72.2/23`.** La exclusión `5.36.72.1–5.36.72.2` de R3-DHCP reserva las dos primeras IP utilizables. El servidor primario del WLC es `5.36.75.97`. El pool `WIFI` entrega máscara `/23`, puerta de enlace `5.36.72.1` y DNS `5.36.74.131`.
- **Puerto dedicado al WLC.** Gi0/2 recibe tráfico de las MAC de los clientes inalámbricos y se configura sin el límite de dos MAC. Tiene confianza DHCP y ARP para el tráfico del controlador. Los dos puertos de los AP quedan sin confianza DHCP y ARP. [SW4](../MAIN/SW4.txt) · [SMC1](../MAIN/SMC1.txt) · [R3-DHCP](../MAIN/R3-DHCP.txt)

## Perfiles y grupos en el controlador

| ID WLAN | Perfil y SSID | Interfaz | Grupo que lo anuncia |
| ---: | --- | --- | --- |
| 1 | Corporativos | `management` | BIBLIOTECA y LOBBY |
| 2 | Biblioteca | `management` | BIBLIOTECA |
| 3 | Campus | `management` | LOBBY |

1. En el navegador de una PC de Packet Tracer, abre `https://5.36.72.2` y usa el usuario `Admin` y la contraseña indicada en el enunciado. Si aparece el asistente inicial, usa los parámetros de gestión de [WLC.txt](../MAIN/WLC.txt).
2. En **WLANs**, crea cada WLAN con el ID, perfil y SSID de la tabla. En **General**, la interfaz `management` coloca el tráfico de los clientes de los tres perfiles en la VLAN 6. El nombre de perfil identifica la WLAN dentro del WLC y el SSID es el nombre visible para los clientes.
3. En **Security > Layer 2**, habilita **WPA2 Policy** con cifrado **AES** y administración de claves **PSK**. Introduce la contraseña Wi-Fi del enunciado como frase ASCII. Habilita cada WLAN y aplica los cambios.
4. En **WLANs > Advanced > AP Groups**, crea `BIBLIOTECA` y `LOBBY`. En la pestaña **WLANs** de cada grupo, mapea las WLAN de la tabla a `management`. En **APs**, agrega `AP-BIBLIOTECA` a `BIBLIOTECA` y `AP-LOBBY` a `LOBBY`. Cada AP recibe las WLAN de su grupo al volver a registrarse.
5. En **Wireless > Access Points**, confirma el nombre, la dirección y el grupo de cada AP, y usa **Save Configuration**. En Packet Tracer verifica que la interfaz del modelo WLC exponga la configuración de grupos.

## Comprobaciones del laboratorio

1. En R3-DHCP, usa `show ip dhcp binding` y comprueba que cada AP obtiene una dirección distinta de `5.36.72.0/23`. En el WLC, confirma que los dos AP están registrados.
2. En el WLC, verifica los dos SSID asignados a cada AP. Si se superpone la cobertura, usa el AP de asociación o su BSSID para distinguir las emisiones de cada AP.
3. Conecta un cliente a cada SSID con la clave de la práctica. Revisa su concesión DHCP y prueba `ping 5.36.72.1`. Repite con tres clientes conectados para verificar que el enlace al WLC siga activo. Una vez configurado el servidor externo de la topología, prueba también `ping 8.8.8.8`.

## Referencias de Cisco

- [Asistente y gestión del WLC 3504](https://www.cisco.com/c/en/us/td/docs/wireless/controller/technotes/8-5/b_WLC_3504_Release_8_5_Deployment_Guide.html)
- [Configuración de grupos de AP en AireOS](https://www.cisco.com/c/en/us/td/docs/wireless/controller/8-5/config-guide/b_cg85/configuring_ap_groups.html)
- [DHCP en un WLC AireOS](https://www.cisco.com/c/en/us/support/docs/wireless/4400-series-wireless-lan-controllers/110865-dhcp-wlc.html)
- [Configuración de WLAN en Packet Tracer](https://www.netacad.com/authoring-resources/courses/ff9e491c-49be-4734-803e-a79e6e83dab1/8f653ec5-66c7-5ac7-80be-f6a3baaf4fb0/en-US/assets/13.5.1-packet-tracer---wlan-configuration.pdf_en-US_bfe23fcb-fe47-473c-b3fc-c250d0fd36eb.pdf)
