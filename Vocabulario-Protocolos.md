---
title: "Vocabulario de protocolos y normas"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, protocolos, vocabulario]
created: 2026-12-16
modified: 2026-12-16
node_size: 8
---

# Vocabulario de protocolos y normas

**Relacionadas:** [[Negocio-CAC-SJO|Negocio]] · [[Problematica-CAC-SJO|Problemática]] · [[Tecnica-Estudio|Técnica de estudio]]

Los protocolos y normas que **sí o sí** hay que saber para la defensa. Están ordenados por **nivel jerárquico**, igual que la columna "Normas de este nivel" del diagrama (punto 4 del docente: cada norma en su nivel y con su función). Cada uno dice qué hace, dónde está en nuestra red y el dato que suelen preguntar. Al final están los puertos, lo que **no** usamos y los términos clave.

**Fórmula para responder sobre cualquier protocolo:** "Es [qué hace]. Trabaja en [nivel]. En nuestra red está en [equipo], para [función del negocio]. Su norma es [RFC o IEEE]."

---

## 1. WAN: salida a Internet

| Protocolo o norma | Qué hace | En nuestra red | Dato clave |
|---|---|---|---|
| **GPON** (ITU‑T G.984) | Fibra óptica hasta el cliente: un divisor pasivo reparte la fibra del operador y la **ONT** la convierte a Ethernet | Fibra de 100 Mbps de Juliaca (S22) | La ONT va en el gabinete, con el UPS |
| **LTE, 4G** (3GPP) | Red móvil de datos | Routers JUL-LTE-01 y SJO-LTE-01, como respaldo | También va detrás de CGNAT y sus datos son limitados: por eso se apaga el Wi‑Fi de visitas de la planta mientras usa 4G |
| **CGNAT** (RFC 6598) | El proveedor traduce a muchos clientes a una misma IP pública; el cliente recibe una dirección del rango `100.64.0.0/10` | Starlink en la planta, y el 4G | Desde Internet nadie puede iniciar una conexión hacia la planta: **la VPN la inicia SJO** |
| **Direcciones de ejemplo** (RFC 5737) | Rangos reservados para documentación: `192.0.2.0/24`, `198.51.100.0/24` y `203.0.113.0/24` | `203.0.113.10/30`, la IP fija de Juliaca en el diagrama | Es un ejemplo: la dirección real la da el operador |

---

## 2. WAN entre sedes: la VPN

| Protocolo o norma | Qué hace | En nuestra red | Dato clave |
|---|---|---|---|
| **IPsec** (RFC 4301) | Conjunto de protocolos que protege los paquetes IP: los cifra, comprueba que no se alteraron y autentica su origen | VPN site-to-site entre JUL-RT-01 y SJO-RT-01 | Trabaja en la capa 3. Protege solo `10.1.0.0/16 ↔ 10.2.0.0/16` |
| **IKEv2** (RFC 7296) | Negocia los algoritmos y las claves, y crea las asociaciones de seguridad (SA) | La inicia SJO hacia `203.0.113.10` | UDP 500; pasa a UDP 4500 al detectar NAT |
| **ESP** (RFC 4303) | Cifra y autentica cada paquete. En modo túnel encapsula el paquete original completo | Lleva el tráfico entre sedes | Protocolo IP 50. **AH** (protocolo 51, RFC 4302) no sirve: no cifra y no atraviesa NAT |
| **NAT‑T** (RFC 3948) | Mete ESP dentro de UDP 4500 para que atraviese NAT y CGNAT | Obligatorio por el CGNAT de Starlink | Un *keepalive* cada unos 20 s mantiene abierta la traducción del CGNAT |
| **Diffie-Hellman** (grupo 20, ECDH P-384) | Las dos puntas calculan una clave común sin enviarla por la red | Primer intercambio de IKEv2 | Recomendación del NIST SP 800-77 Rev. 1 |
| **AES-256-GCM y SHA-384** | AES cifra y GCM comprueba además la integridad; SHA-384 deriva las claves en IKE | Iguales en las dos puntas | Si no coinciden, la negociación se rechaza |
| **PSK o certificado X.509** | Demuestra la identidad de cada punta | Juliaca reconoce a la planta por su identidad IKE, no por su IP (**peer dinámico**) | La IP de la planta cambia y está detrás de CGNAT |

**Cómo se levanta la VPN, en seis pasos:**

1. **SJO llama:** envía `IKE_SA_INIT` a Juliaca por UDP 500, con sus algoritmos y el intercambio Diffie-Hellman.
2. **Detectan el NAT** y pasan a UDP 4500 (NAT‑T).
3. **Fase 1 (`IKE_AUTH`):** cada punta se autentica con la PSK o el certificado. Queda la **SA IKE**, el canal de control.
4. **Fase 2:** se crea la **SA ESP**, una por sentido, para el tráfico interesante.
5. **Viajan los datos:** cifrados en ESP, dentro de UDP 4500.
6. **Se mantiene vivo:** *keepalive* cada unos 20 s; si la otra punta deja de responder (DPD), SJO vuelve a llamar; las SA se renuevan antes de vencer.

---

## 3. Núcleo colapsado y perímetro: el router-firewall

| Protocolo o norma | Qué hace | En nuestra red | Dato clave |
|---|---|---|---|
| **802.1Q en subinterfaces** (IEEE) | El router tiene una subinterfaz por VLAN en el troncal hacia el switch; cada una es el gateway `.1` de su VLAN | JUL-RT-01 y SJO-RT-01 | Todo paso entre VLAN cruza el firewall del router |
| **Direcciones privadas** (RFC 1918) | `10.0.0.0/8`, `172.16.0.0/12` y `192.168.0.0/16`: no se enrutan en Internet | Plan `10.SEDE.VLAN.x`: `10.1` es Juliaca y `10.2` la planta | `10.2.30.25` se lee "planta, VLAN 30" |
| **VLSM y CIDR** (RFC 4632) | Una máscara a la medida de cada subred | Administración de Juliaca: 16 equipos → `/27` (30 útiles); un `/28` da solo 14 | Direcciones útiles = 2^(32 − prefijo) − 2 |
| **NAT y PAT** (RFC 3022) | Traduce las direcciones privadas a la IP pública; PAT usa los puertos para que muchos equipos compartan una sola IP | En cada router, solo hacia Internet | El tráfico hacia la otra sede se **excluye del NAT**: si se traduce, ya no coincide con la crypto ACL (E4) |
| **DHCP** (RFC 2131) | Da IP, máscara, gateway y DNS en cuatro mensajes: Discover, Offer, Request y Ack (DORA) | En el router, para las VLAN 10, 20, 30 y 50; desde la `.6` | UDP 67 y 68. Lo fijo (`.2` a `.5`) queda fuera del rango; las visitas tienen préstamo de 1 h (E7) |
| **NTP** (RFC 5905) | Sincroniza la hora | Cada router toma la hora de Internet y la da a su sede | UDP 123. Sin hora correcta, el video no sirve para aclarar un reclamo de peso |
| **ICMP** (RFC 792) | Mensajes de control y diagnóstico, como el ping | La sonda IP SLA hace ping por el enlace principal | Si deja de responder, entra la ruta del 4G |
| **Rutas estáticas y ruta flotante** | Rutas escritas a mano. La flotante tiene una distancia administrativa mayor (AD 10) y solo se usa si cae la principal (AD 1) | Por defecto, fibra o Starlink; flotante, 4G | No hay OSPF: dos sedes y un solo camino |
| **ACL y firewall con estado** | Reglas que permiten o bloquean por origen, destino y puerto; con estado, las respuestas vuelven solas | Matriz de acceso en cada router | Visitas (VLAN 50) solo a Internet; gestión (VLAN 99) solo desde la PC de TI |
| **IP SLA y EEM** (funciones del router, no normas) | IP SLA mide un enlace con pings; EEM ejecuta una acción cuando ocurre un evento | Paso al 4G; EEM apaga la VLAN 50 de la planta mientras está en 4G | Una ACL de salida no sirve para eso: el NAT ya cambió las direcciones |

---

## 4. Acceso: el switch

| Protocolo o norma | Qué hace | En nuestra red | Dato clave |
|---|---|---|---|
| **VLAN y troncal** (IEEE 802.1Q) | Divide un switch en redes separadas. En el troncal, cada trama lleva una etiqueta de 4 bytes con el número de VLAN (12 bits: de 1 a 4094) | VLAN 10, 20, 30, 40, 50, 60 y 99; nativa 999 | La nativa viaja sin etiqueta; dejarla sin equipos evita el salto de VLAN |
| **RSTP** (IEEE 802.1w, hoy dentro de 802.1Q) | Evita los bucles bloqueando enlaces redundantes; se recupera en segundos (el STP clásico tardaba de 30 a 50 s) | Activo por defecto, **sin raíz configurada** | Con un switch por sede no hay bucle posible (corrección del video) |
| **PortFast y BPDU Guard** | PortFast: el puerto de un equipo final empieza a reenviar al instante. BPDU Guard: si por ese puerto llega un BPDU (otro switch o un bucle), lo apaga | Puertos de acceso | E9: alguien une dos tomas de pared con un cable y solo se apaga ese puerto |
| **Gigabit Ethernet por cobre** (IEEE 802.3ab, 1000BASE-T) | 1 Gb/s por los cuatro pares del cable | PCs, servidor, AP y enlaces | Hasta 100 m por canal |
| **PoE+** (IEEE 802.3at) | Energía por el cable de red, hasta 30 W por puerto | El switch alimenta los AP | Los AP no necesitan enchufe y quedan respaldados por el UPS a través del switch |
| **PoE** (IEEE 802.3af) | Hasta 15,4 W por puerto | El NVR alimenta sus cámaras | Las cámaras no ocupan puertos del switch |
| **Cableado Cat 6** (ANSI/TIA‑568.2‑D) | Norma del cableado de par trenzado | Todo el cableado de las dos sedes | 90 m de cable fijo más 10 m de cordones = 100 m. Más lejos: fibra o un switch pequeño |

---

## 5. Acceso Wi‑Fi y servicios

| Protocolo o norma | Qué hace | En nuestra red | Dato clave |
|---|---|---|---|
| **Wi‑Fi 6** (IEEE 802.11ax) | Wi‑Fi en 2,4 y 5 GHz que atiende muchos equipos a la vez (OFDMA) | 2 AP por sede; en la planta, uno es de exterior | Cada SSID va a su VLAN |
| **WPA2** (IEEE 802.11i) **y WPA3** | Cifran el Wi‑Fi con AES; WPA3 protege mejor la clave (SAE) | `CAC-Visitas` y `CAC-Productores` → VLAN 50; `CAC-Campo` → VLAN 30 | Clave de visitas que cambia cada campaña, clientes aislados y unos 2 Mbps por usuario |
| **SNMPv3** (RFC 3411 a 3418) | El servidor pregunta a cada equipo cómo está (consultas) y el equipo avisa si hay un problema (*traps*) | Zabbix o LibreNMS en JUL-SRV-01 | UDP 161 y 162. La v3 autentica y cifra; la v1 y la v2c envían la comunidad en claro |
| **Syslog** (RFC 5424) | Cada equipo envía sus eventos, con una severidad de 0 a 7, a un servidor | Todos los equipos → JUL-SRV-01 | UDP 514. SNMP dice **cómo está** un equipo; Syslog dice **qué pasó** |
| **SSH v2** (RFC 4253) | Acceso remoto cifrado a la consola de un equipo | Solo desde la PC de TI (`10.1.10.5`) por la VLAN 99; a la planta, por la VPN | TCP 22. Telnet (TCP 23) envía la clave en claro |

---

## 6. Equipos finales

Usan **802.3ab** por cable, **802.11ax/ac** por Wi‑Fi y **802.3af** en las cámaras, ya descritos arriba. Además:

| Protocolo o norma | Qué hace | En nuestra red | Dato clave |
|---|---|---|---|
| **DNS** (RFC 1034 y 1035) | Traduce nombres a direcciones IP | El DHCP entrega el DNS del proveedor y uno público de respaldo | UDP 53 (TCP 53 para respuestas grandes). Sin servidor propio: nada interno se usa por nombre (E15) |

---

## 7. Puertos que conviene memorizar

| Servicio | Protocolo y puerto |
|---|---|
| DHCP | UDP 67 (servidor) y 68 (cliente) |
| DNS | UDP 53 (y TCP 53) |
| SSH | TCP 22 |
| Telnet (no se usa) | TCP 23 |
| HTTP y HTTPS | TCP 80 y 443 |
| SNMP | UDP 161 (consultas) y 162 (*traps*) |
| Syslog | UDP 514 |
| NTP | UDP 123 |
| IKE | UDP 500 |
| NAT‑T | UDP 4500 |
| ESP | Protocolo IP 50 |
| AH (no se usa) | Protocolo IP 51 |

---

## 8. Lo que no usamos, y por qué

| Protocolo o norma | Para qué sirve | Por qué no aquí |
|---|---|---|
| **OSPF** (RFC 2328) | Calcula las rutas automáticamente entre muchos routers | Dos sedes y un solo camino: no hay rutas que calcular. Se justificaría con 4 o más sedes y caminos redundantes |
| **LACP** (IEEE 802.1AX) | Une varios cables entre dos switches en un solo enlace lógico | Hay un switch por sede: no hay enlace entre switches |
| **MPLS** (RFC 4364) | Red privada del operador entre sedes | Cuesta mucho más y no llega al valle |
| **HSRP** (Cisco) **o VRRP** (RFC 5798) | Un gateway virtual compartido por dos routers | Hay un solo router por sede; duplicarlo duplica el costo (riesgo aceptado, E6) |
| **802.1X con RADIUS** (IEEE 802.1X, RFC 2865) | Autentica a cada usuario antes de abrirle el puerto | Exige un servidor RADIUS y configurar cada equipo; con unos 45 usuarios conocidos bastan los puertos apagados y la VLAN fija |
| **Servidor DNS propio** | Resolver nombres internos | Nada interno se usa por nombre; se justificaría con un dominio de Windows |
| **Telemetría** | Envía datos de los equipos en tiempo real, de forma continua | Para unos 12 equipos de red bastan SNMP y Syslog |
| **Raíz de STP configurada** | Elegir qué switch dirige el árbol | No hay bucles que cortar |
| **Telnet, SNMP v1/v2c y AH** | Administración, monitoreo y protección de paquetes | No cifran; AH además no atraviesa NAT |

---

## 9. Términos clave

| Término | Qué significa |
|---|---|
| **Modelo jerárquico** | Divide la red en núcleo, distribución y acceso |
| **Núcleo colapsado** | El núcleo y la distribución en un mismo equipo: nuestro router-firewall. Con un switch por sede, tres capas no se justifican |
| **HLD y LLD** | HLD es la vista general (sedes, enlaces y funciones); LLD es el detalle (IP, VLAN y puertos) |
| **Troncal** | Enlace que lleva varias VLAN con su etiqueta 802.1Q |
| **VLAN nativa** | La que viaja sin etiqueta en el troncal; la nuestra es la 999, sin equipos |
| **Distancia administrativa (AD)** | Qué tanto confía el router en una ruta; gana la menor. La estática principal tiene 1 y la flotante, 10 |
| **Tráfico interesante (crypto ACL)** | El que entra a la VPN: `10.1.0.0/16 ↔ 10.2.0.0/16` |
| **Split tunnel** | Solo el tráfico interesante va por la VPN; Internet sale directo por cada sede |
| **SA (asociación de seguridad)** | Acuerdo de una sola dirección sobre algoritmos y claves, con su SPI y su tiempo de vida |
| **Peer dinámico** | Punta de la VPN de la que no se conoce la IP; se la reconoce por su identidad |
| **DPD** | Detecta que la otra punta de la VPN ya no responde; en IKEv2 es la comprobación de vida de RFC 7296 |
| **Firewall con estado** | Recuerda las conexiones abiertas y deja volver sus respuestas |
| **Aislamiento de clientes** | Los equipos del mismo Wi‑Fi no se ven entre sí |
| **Préstamo y reserva de DHCP** | Préstamo: cuánto dura la IP dada. Reserva: una MAC recibe siempre la misma IP |
| **ONT y NVR** | ONT: equipo que convierte la fibra a Ethernet. NVR: grabador de las cámaras IP |
| **Starlink** | Internet por satélites de órbita baja; entrega la conexión detrás de CGNAT |
| **VA y W del UPS** | W = VA × factor de potencia. 180 W × 1,25 de margen ÷ 0,6 ≈ 375 VA; se elige uno de 1 000 VA para tener de 20 a 30 minutos |
