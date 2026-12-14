# Optimización y Seguridad con Spanning Tree Protocol (PVST+) en Cisco Packet Tracer

Laboratorio de conmutación de Capa 2 desarrollado en **Cisco Packet Tracer** enfocado exclusivamente en la prevención de bucles, balanceo de carga por VLAN mediante **PVST+ (Per-VLAN Spanning Tree Plus)**, manipulación de costes de ruta y protección de puertos de acceso con **PortFast** y **BPDU Guard**.

<img width="1143" height="627" alt="image" src="https://github.com/user-attachments/assets/19cbd251-f6c6-4c5b-9233-cfdb73aabc2e" />


## 1. Roles de Root Bridge por VLAN

| VLAN | Root Bridge Primario | Root Bridge Secundario | Puerto de Acceso Asignado |
| :---: | :---: | :---: | :--- |
| **VLAN 1** | **SW1** | **SW2** | `SW3` (`Fa0/3` → PC1) |
| **VLAN 2** | **SW2** | **SW1** | `SW4` (`Fa0/3` → PC2) |

## 2. Configuraciones Aplicadas

### Balanceo de Carga y Elección de Root Bridge (PVST+)
Para evitar enlaces ociosos y distribuir el tráfico de Capa 2 entre los switches `SW1` y `SW2`, se configuró un puente raíz distinto para cada VLAN:
* **SW1:** Configurado como *Root Bridge* primario para la **VLAN 1** y secundario (respaldo) para la **VLAN 2**.
* **SW2:** Configurado como *Root Bridge* primario para la **VLAN 2** y secundario (respaldo) para la **VLAN 1**.

```ios
! En SW1
spanning-tree vlan 1 root primary
spanning-tree vlan 2 root secondary

! En SW2
spanning-tree vlan 2 root primary
spanning-tree vlan 1 root secondary
```

### Manipulación de Ruta STP (Port Cost)
* En **SW1**, se modificó el coste de la interfaz `FastEthernet0/1` para la **VLAN 1** (`spanning-tree vlan 1 cost 240`) con el objetivo de alterar la selección de puertos raíz y designados, controlando así qué enlace queda en estado de reenvío (*Forwarding*) y cuál en bloqueo (*Blocking*).

```ios
interface FastEthernet0/1
 spanning-tree vlan 1 cost 240
```

### Seguridad y Convergencia en Puertos de Acceso (`SW3` y `SW4`)
En los puertos conectados a los equipos finales (`Fa0/3` en `SW3` para PC1 y `Fa0/3` en `SW4` para PC2) se aplicaron las siguientes medidas de protección de Capa 2:
* **PortFast:** Permite que el puerto pase inmediatamente al estado de reenvío (*Forwarding*), evitando el retardo de convergencia tradicional de STP al conectar un host.
* **BPDU Guard:** Deshabilita automáticamente el puerto (`err-disabled`) si recibe una trama BPDU inesperada, protegiendo la topología contra la conexión no autorizada de otros switches.

```ios
interface FastEthernet0/3
 spanning-tree portfast
 spanning-tree bpduguard enable
```

## 3. Verificación
* Mediante el comando `show spanning-tree` en cada switch se comprobaron los identificadores de *Root ID* por VLAN, los costes de ruta acumulados y el estado de cada puerto (*Root*, *Designated* y *Alternate/Blocking*), confirmando una topología redundante libre de bucles.
