# Switching, routing y red empresarial simulada

La idea base: **un switch mueve tramas dentro de una red usando direcciones MAC; un router mueve paquetes entre redes usando direcciones IP.**

---

## 1. Switching

### Tabla MAC

**Problema:** el switch necesita saber en qué puerto está cada equipo.

- **Aprende** mirando la MAC de **origen** de cada trama y anotando `MAC → puerto, VLAN`.
- **Reenvía** mirando la MAC de **destino**. Si la conoce, la manda solo por ese puerto.
- Si no la conoce, o es broadcast, la **inunda** por todos los puertos de la VLAN, menos el de entrada.
- Las entradas vencen (por defecto, 300 s en Cisco).

### VLAN

**Problema:** en un switch sin dividir, todos reciben los broadcasts de todos y pueden hablarse directo.

Una VLAN parte un switch físico en varios switches lógicos. Cada VLAN es un **dominio de broadcast** y normalmente una subred. Para pasar de una a otra hace falta rutear, y ahí se puede filtrar.

- **Puerto access:** pertenece a una VLAN. Ahí van PCs, impresoras y servidores.
- **Puerto trunk:** transporta varias VLAN. Va entre switches, o hacia un router.

### Trunks 802.1Q

**Problema:** si por un cable viajan varias VLAN, el otro extremo tiene que saber de cuál es cada trama.

- 802.1Q agrega una etiqueta de **4 bytes** con el número de VLAN (12 bits, del 1 al 4094).
- La **VLAN nativa** viaja sin etiqueta. Tiene que coincidir en ambos extremos; conviene que sea una sin uso.
- En el trunk se permiten solo las VLAN necesarias.

### Inter-VLAN routing

| Método | Cómo funciona | Cuándo usarlo |
|---|---|---|
| Router-on-a-stick | Un trunk al router, con una subinterfaz por VLAN | Redes chicas. El enlace es el cuello de botella |
| Switch L3 (SVI) | Una interfaz virtual por VLAN dentro del switch | Lo habitual en empresas. Rutea por hardware |

En ambos, el **gateway** de cada equipo es la IP del router o SVI en su VLAN.

### STP (Spanning Tree)

**Problema:** los enlaces redundantes forman bucles. Las tramas de capa 2 no tienen TTL, así que un broadcast gira para siempre y satura la red.

STP deja un único camino activo y **bloquea** los sobrantes. Si el activo cae, habilita uno bloqueado.

1. Se elige un **root bridge**: el de menor Bridge ID (prioridad + MAC; la prioridad base es 32768).
2. Cada switch elige su **root port**: el de menor costo hacia el root.
3. Cada segmento tiene un **puerto designado**. El resto queda bloqueado.

- Fijar el root a mano en el switch central. Si no, puede ganar uno viejo.
- **RSTP** converge en segundos; el STP clásico tarda entre 30 y 50.
- **PortFast** activa al instante un puerto de PC. **BPDU Guard** lo apaga si ahí aparece un switch.

### Agregación de enlaces (EtherChannel)

**Problema:** con dos cables entre switches, STP bloquea uno y se desperdicia.

La agregación los une en **un enlace lógico**: suma capacidad y sigue andando si un cable falla.

- **LACP** es el estándar; PAgP es de Cisco.
- Modos LACP: `active` inicia la negociación y `passive` espera. Al menos un lado debe ser `active`.
- El tráfico se reparte **por flujo** (hash de MAC, IP o puertos). Una sola conexión no supera la velocidad de un cable.
- Los puertos deben coincidir en velocidad, dúplex, modo y VLAN.

---

## 2. Routing

### Tabla de rutas

Cada ruta dice: **red destino → próximo salto o interfaz de salida**. Para elegir, el router aplica en orden:

1. **Prefijo más largo:** gana la ruta más específica (`/24` antes que `/16`).
2. Para un mismo prefijo, menor **distancia administrativa** (qué tan confiable es la fuente): conectada 0, estática 1, eBGP 20, OSPF 110, iBGP 200.
3. Dentro del mismo protocolo, menor **métrica**.

El camino de vuelta se decide aparte: si el destino no tiene ruta de regreso, no hay comunicación.

### Rutas estáticas y default route

```
ip route 192.168.50.0 255.255.255.0 10.0.0.2    ! estática
ip route 0.0.0.0 0.0.0.0 203.0.113.2            ! default
```

- **Estática:** cargada a mano. Simple y predecible, pero no se adapta sola ni escala.
- **Default (`0.0.0.0/0`):** se usa cuando ninguna otra coincide. Suele apuntar a Internet.

### OSPF

**Problema:** en redes con muchos routers, mantener rutas a mano no es viable.

OSPF es un protocolo **interno** de estado de enlace: cada router conoce el mapa de su área y calcula los mejores caminos (algoritmo de Dijkstra).

- Los vecinos se descubren con paquetes *hello*. Deben coincidir en área, subred, temporizadores y autenticación.
- **Métrica:** costo, inversamente proporcional al ancho de banda.
- **Áreas:** limitan cuánto mapa carga cada router. Las demás se conectan al área 0.
- En segmentos con varios routers se eligen un **DR** y un **BDR** para reducir intercambios.

### BGP (fundamentos)

**Problema:** Internet está formada por redes de distintos dueños, que eligen caminos según acuerdos y no solo por velocidad.

- Conecta **sistemas autónomos (AS)**, cada uno con un número propio.
- Los vecinos se configuran a mano y hablan por **TCP 179**.
- **eBGP:** entre AS distintos. **iBGP:** dentro del mismo AS.
- Elige por **atributos**; los más conocidos son *Local Preference* (mayor gana), *AS-Path* (más corto gana) y *MED* (menor gana).
- En una empresa aparece sobre todo con dos proveedores de Internet o enlaces a la nube.

### ECMP

Si hay varias rutas al mismo destino con **igual costo**, el router las usa todas a la vez. Reparte por flujo, para que los paquetes de una conexión no lleguen desordenados.

### VRRP y HSRP

**Problema:** las PCs tienen un solo gateway. Si ese router cae, se quedan sin salida.

Dos o más routers comparten una **IP virtual**, que es el gateway de las PCs. Uno responde; si falla, otro toma la IP y las PCs no cambian nada.

| | HSRP | VRRP |
|---|---|---|
| Origen | Cisco | Estándar abierto |
| Roles | Active / Standby | Master / Backup |
| Recupera el rol al volver (*preempt*) | Desactivado por defecto | Activado por defecto |

Gana la mayor prioridad (100 por defecto).

---

## 3. P2, parte 1: red empresarial simulada

**Objetivo:** usuarios, servidores, invitados y gestión separados, con IP automática, salida a Internet y filtrado.

### Topología

```
            ISP (8.8.8.8 simulado)
             |  203.0.113.0/30
            R1   2911: NAT + firewall
             |  10.0.0.0/30
          SW-CORE   3560: L3, DHCP, root STP ---- Servidor (VLAN 20)
          //     \
    LACP //       \
      SW-ACC1 ---- SW-ACC2      2960
      PC-User      PC-Invitado
      PC-Admin
```

El enlace entre SW-ACC1 y SW-ACC2 crea un bucle a propósito, para ver a STP actuar.

### Cableado

| Desde | Hacia |
|---|---|
| ISP G0/0 | R1 G0/1 |
| R1 G0/0 | SW-CORE G0/1 |
| SW-CORE Fa0/1-2 | SW-ACC1 Fa0/1-2 |
| SW-CORE Fa0/3 | SW-ACC2 Fa0/1 |
| SW-ACC1 Fa0/3 | SW-ACC2 Fa0/2 |
| SW-CORE Fa0/10 | Servidor |
| SW-ACC1 Fa0/11 / Fa0/12 | PC-User / PC-Admin |
| SW-ACC2 Fa0/11 | PC-Invitado |

### Plan de direcciones

| VLAN | Nombre | Red | Gateway | IP de los equipos |
|---|---|---|---|---|
| 10 | USUARIOS | 192.168.10.0/24 | .1 | DHCP |
| 20 | SERVIDORES | 192.168.20.0/24 | .1 | Servidor: .10 |
| 30 | INVITADOS | 192.168.30.0/24 | .1 | DHCP |
| 99 | GESTION | 192.168.99.0/24 | .1 | PC-Admin: .50 |
| 999 | NATIVA | sin IP | | sin uso |

### Paso 1: VLAN (en los tres switches)

```
vlan 10
 name USUARIOS
vlan 20
 name SERVIDORES
vlan 30
 name INVITADOS
vlan 99
 name GESTION
vlan 999
 name NATIVA
spanning-tree mode rapid-pvst
```

### Paso 2: SW-CORE

```
ip routing
spanning-tree vlan 10,20,30,99 root primary

interface range fa0/1-3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,99

interface range fa0/1-2
 channel-group 1 mode active

interface fa0/10
 switchport mode access
 switchport access vlan 20

interface vlan 10
 ip address 192.168.10.1 255.255.255.0
interface vlan 20
 ip address 192.168.20.1 255.255.255.0
interface vlan 30
 ip address 192.168.30.1 255.255.255.0
interface vlan 99
 ip address 192.168.99.1 255.255.255.0

interface g0/1
 no switchport
 ip address 10.0.0.2 255.255.255.252
```

### Paso 3: switches de acceso

En **SW-ACC1**:

```
interface range fa0/1-3
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,99
interface range fa0/1-2
 channel-group 1 mode active

interface fa0/11
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
interface fa0/12
 switchport mode access
 switchport access vlan 99
 spanning-tree portfast
 spanning-tree bpduguard enable

interface vlan 99
 ip address 192.168.99.11 255.255.255.0
 no shutdown
ip default-gateway 192.168.99.1
```

En **SW-ACC2**:

```
interface range fa0/1-2
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,99

interface fa0/11
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 spanning-tree bpduguard enable

interface vlan 99
 ip address 192.168.99.12 255.255.255.0
 no shutdown
ip default-gateway 192.168.99.1
```

### Paso 4: DHCP (en SW-CORE)

```
ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp excluded-address 192.168.30.1 192.168.30.20

ip dhcp pool USUARIOS
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.20.10

ip dhcp pool INVITADOS
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
 dns-server 8.8.8.8
```

En el servidor, activar el servicio DNS. Si el DHCP estuviera en el servidor, haría falta `ip helper-address 192.168.20.10` en cada SVI cliente, porque el pedido DHCP es un broadcast y no cruza redes.

### Paso 5: routing

**ISP:**

```
interface g0/0
 ip address 203.0.113.2 255.255.255.252
 no shutdown
interface loopback0
 ip address 8.8.8.8 255.255.255.255
```

**R1:**

```
interface g0/0
 ip address 10.0.0.1 255.255.255.252
 no shutdown
interface g0/1
 ip address 203.0.113.1 255.255.255.252
 no shutdown

ip route 0.0.0.0 0.0.0.0 203.0.113.2

router ospf 1
 router-id 1.1.1.1
 network 10.0.0.0 0.0.0.3 area 0
 default-information originate
```

**SW-CORE:**

```
router ospf 1
 router-id 2.2.2.2
 network 10.0.0.0 0.0.0.3 area 0
 network 192.168.0.0 0.0.255.255 area 0
 passive-interface default
 no passive-interface g0/1
```

### Paso 6: NAT y firewall

**NAT (R1):** las IP privadas no circulan por Internet, así que R1 las traduce a su IP pública.

```
access-list 1 permit 192.168.0.0 0.0.255.255
interface g0/0
 ip nat inside
interface g0/1
 ip nat outside
ip nat inside source list 1 interface g0/1 overload
```

**Firewall por zonas (R1):** deja salir conexiones desde adentro y sus respuestas; lo que se inicia desde afuera no entra. Primero se habilita la licencia:

```
license boot module c2900 technology-package securityk9
end
copy running-config startup-config
reload
```

Después:

```
zone security INSIDE
zone security OUTSIDE

class-map type inspect match-any CM-SALIDA
 match protocol tcp
 match protocol udp
 match protocol icmp

policy-map type inspect PM-SALIDA
 class type inspect CM-SALIDA
  inspect
 class class-default
  drop

zone-pair security IN-OUT source INSIDE destination OUTSIDE
 service-policy type inspect PM-SALIDA

interface g0/0
 zone-member security INSIDE
interface g0/1
 zone-member security OUTSIDE
```

**Filtrado interno (SW-CORE):** invitados solo van a Internet; usuarios no entran a gestión.

```
ip access-list extended ACL-INVITADOS
 permit udp any eq bootpc any eq bootps
 deny ip any 192.168.0.0 0.0.255.255
 deny ip any 10.0.0.0 0.0.0.3
 permit ip any any

ip access-list extended ACL-USUARIOS
 permit icmp any 192.168.99.0 0.0.0.255 echo-reply
 deny ip any 192.168.99.0 0.0.0.255
 permit ip any any

interface vlan 30
 ip access-group ACL-INVITADOS in
interface vlan 10
 ip access-group ACL-USUARIOS in
```

Una ACL **no recuerda conexiones**: por eso hay que permitir explícitamente la respuesta al ping de gestión. El firewall por zonas sí las recuerda.

### Paso 7: verificación

| Comando | Qué confirma |
|---|---|
| `show vlan brief` | Puertos en la VLAN correcta |
| `show interfaces trunk` | Trunks, nativa y VLAN permitidas |
| `show etherchannel summary` | Po1 activo, con los puertos marcados `P` |
| `show spanning-tree` | SW-CORE es root y hay un puerto bloqueado |
| `show mac address-table` | MAC aprendidas por puerto |
| `show ip dhcp binding` | IP entregadas |
| `show ip ospf neighbor` | Vecindad en estado `FULL` |
| `show ip route` | Rutas y default aprendida (`O*E2` en el core) |
| `show ip nat translations` | Traducciones activas |
| `show policy-map type inspect zone-pair sessions` | Sesiones del firewall |

### Paso 8: pruebas

| Prueba | Resultado esperado |
|---|---|
| PC-User y PC-Invitado piden IP | Reciben IP de su VLAN |
| PC-User → Servidor | Funciona |
| PC-User → 8.8.8.8 | Funciona |
| PC-User → 192.168.99.50 | Bloqueado |
| PC-Invitado → 8.8.8.8 | Funciona |
| PC-Invitado → Servidor | Bloqueado |
| PC-Admin → switches y PC-User | Funciona |
| ISP → 10.0.0.2 | Bloqueado |
| Desconectar un cable del EtherChannel | Sigue la conectividad |
| Desconectar SW-CORE ↔ SW-ACC2 | STP habilita el camino por SW-ACC1 |

**Si algo falla**, revisar de abajo hacia arriba: cable y puerto → VLAN → trunk → IP y gateway → rutas → NAT → ACL y firewall.

### Entregables

- Archivo `.pkt` (o proyecto de GNS3) con la configuración guardada en cada equipo.
- Diagrama y plan de direcciones.
- Capturas de las pruebas, incluidas las que deben fallar.

### Para ir más allá

Agregar un segundo switch L3 con **HSRP** como gateway redundante y un segundo enlace de igual costo para ver **ECMP**.
