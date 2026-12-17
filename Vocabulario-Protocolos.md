---
title: "Vocabulario de protocolos y normas"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, protocolos, vocabulario]
created: 2026-12-16
modified: 2026-12-17
node_size: 8
---

# Vocabulario de protocolos y normas

## Red de dos sedes · CAC San Juan del Oro

**Relacionadas:** [[Negocio-CAC-SJO|Negocio]] · [[Problematica-CAC-SJO|Problemática]] · [[Preguntas-Defensa|Preguntas de la defensa]] · [[Tecnica-Estudio|Técnica de estudio]]

**Fórmula para responder sobre cualquier protocolo:** "Es [qué hace]. Trabaja en [nivel]. En nuestra red está en [equipo], para [función del negocio]. Su norma es [RFC o IEEE]."

---

## Índice

**Indice:** [[#0-9|0-9]] · [[#A|A]] · [[#B|B]] · [[#C|C]] · [[#D|D]] · [[#E|E]] · [[#F|F]] · [[#G|G]] · [[#H|H]] · [[#I|I]] · [[#L|L]] · [[#M|M]] · [[#N|N]] · [[#O|O]] · [[#P|P]] · [[#R|R]] · [[#S|S]] · [[#T|T]] · [[#U|U]] · [[#V|V]] · [[#W|W]] · [[#Puertos para memorizar|Puertos]]

**0-9** — [[#4G LTE (Respaldo móvil, 3GPP)|4G LTE]] · [[#802.1X y RADIUS (Autenticación por puerto)|802.1X y RADIUS]]

**A** — [[#ACL (Access Control List)|ACL]] · [[#AES-256-GCM y SHA-384 (Algoritmos de la VPN)|AES-256-GCM y SHA-384]] · [[#AH (Authentication Header)|AH]] · [[#Aislamiento de clientes (Client Isolation)|Aislamiento de clientes]] · [[#Ancho de banda (Bandwidth)|Ancho de banda]]

**B** — [[#BPDU Guard|BPDU Guard]]

**C** — [[#Cableado Cat 6 (ANSI-TIA-568.2-D)|Cableado Cat 6]] · [[#CGNAT (Carrier-Grade NAT)|CGNAT]] · [[#Crypto ACL (Tráfico interesante)|Crypto ACL]]

**D** — [[#DHCP (Dynamic Host Configuration Protocol)|DHCP]] · [[#Diffie-Hellman (Intercambio de claves)|Diffie-Hellman]] · [[#Direcciones de documentación (RFC 5737)|Direcciones de documentación]] · [[#Direcciones privadas (RFC 1918)|Direcciones privadas]] · [[#Distancia administrativa (Administrative Distance)|Distancia administrativa]] · [[#DNS (Domain Name System)|DNS]] · [[#DPD (Dead Peer Detection)|DPD]]

**E** — [[#EEM (Embedded Event Manager)|EEM]] · [[#ESP (Encapsulating Security Payload)|ESP]]

**F** — [[#Firewall con estado (Stateful Firewall)|Firewall con estado]]

**G** — [[#GigabitEthernet (IEEE 802.3ab)|GigabitEthernet]] · [[#GPON (Fibra hasta el cliente)|GPON]]

**H** — [[#HLD y LLD (Diseño de alto y bajo nivel)|HLD y LLD]] · [[#HSRP y VRRP (Gateway redundante)|HSRP y VRRP]]

**I** — [[#ICMP (Internet Control Message Protocol)|ICMP]] · [[#IKEv2 (Internet Key Exchange v2)|IKEv2]] · [[#IP SLA (Sonda del enlace)|IP SLA]] · [[#IPsec (Internet Protocol Security)|IPsec]]

**L** — [[#LACP (Link Aggregation Control Protocol)|LACP]]

**M** — [[#Mbps y MB-s (Unidades de velocidad)|Mbps y MB/s]] · [[#Modelo jerárquico (Hierarchical Network Model)|Modelo jerárquico]] · [[#MPLS (Multiprotocol Label Switching)|MPLS]] · [[#MSS (Maximum Segment Size)|MSS]]

**N** — [[#NAT y PAT (Network Address Translation)|NAT y PAT]] · [[#NAT-T (NAT Traversal)|NAT-T]] · [[#NTP (Network Time Protocol)|NTP]] · [[#Núcleo colapsado (Collapsed Core)|Núcleo colapsado]] · [[#NVR (Network Video Recorder)|NVR]]

**O** — [[#ONT (Optical Network Terminal)|ONT]] · [[#OSPF (Open Shortest Path First)|OSPF]]

**P** — [[#Peer dinámico (Dynamic Peer)|Peer dinámico]] · [[#PoE y PoE+ (Power over Ethernet)|PoE y PoE+]] · [[#PortFast|PortFast]] · [[#PSK y X.509 (Autenticación de la VPN)|PSK y X.509]]

**R** — [[#Router-on-a-stick (Subinterfaces 802.1Q)|Router-on-a-stick]] · [[#RSTP (Rapid Spanning Tree Protocol)|RSTP]] · [[#Ruta estática flotante (Floating Static Route)|Ruta estática flotante]]

**S** — [[#SA (Security Association)|SA]] · [[#SNMPv3 (Simple Network Management Protocol)|SNMPv3]] · [[#Split tunnel (Túnel dividido)|Split tunnel]] · [[#SSH v2 (Secure Shell)|SSH v2]] · [[#Starlink (Internet satelital LEO)|Starlink]] · [[#Syslog|Syslog]]

**T** — [[#Telemetría (Streaming Telemetry)|Telemetría]] · [[#Telnet|Telnet]] · [[#Troncal (Trunk 802.1Q)|Troncal]]

**U** — [[#UPS (Uninterruptible Power Supply)|UPS]]

**V** — [[#VLAN (IEEE 802.1Q)|VLAN]] · [[#VLAN nativa (Native VLAN)|VLAN nativa]] · [[#VLSM y CIDR (RFC 4632)|VLSM y CIDR]] · [[#VPN site-to-site (Sitio a sitio)|VPN site-to-site]]

**W** — [[#Wi-Fi 6 (IEEE 802.11ax)|Wi-Fi 6]] · [[#WPA2 y WPA3 (Cifrado Wi-Fi)|WPA2 y WPA3]]

---

## Índice por capa TCP/IP

| Capa | Términos |
|---|---|
| **4. Aplicación** | [[#DHCP (Dynamic Host Configuration Protocol)\|DHCP]] · [[#DNS (Domain Name System)\|DNS]] · [[#NTP (Network Time Protocol)\|NTP]] · [[#SNMPv3 (Simple Network Management Protocol)\|SNMPv3]] · [[#Syslog\|Syslog]] · [[#SSH v2 (Secure Shell)\|SSH v2]] · [[#IKEv2 (Internet Key Exchange v2)\|IKEv2]] · [[#Diffie-Hellman (Intercambio de claves)\|Diffie-Hellman]] · [[#PSK y X.509 (Autenticación de la VPN)\|PSK y X.509]] · [[#Peer dinámico (Dynamic Peer)\|Peer dinámico]] · [[#DPD (Dead Peer Detection)\|DPD]] · [[#Telnet\|Telnet (no)]] · [[#Telemetría (Streaming Telemetry)\|Telemetría (no)]] |
| **3. Transporte** | [[#Puertos para memorizar\|Puertos]] · [[#NAT-T (NAT Traversal)\|NAT-T]] · [[#MSS (Maximum Segment Size)\|MSS]] · [[#Firewall con estado (Stateful Firewall)\|Firewall con estado]] · [[#ACL (Access Control List)\|ACL]] |
| **2. Internet** | [[#Direcciones privadas (RFC 1918)\|Direcciones privadas]] · [[#VLSM y CIDR (RFC 4632)\|VLSM y CIDR]] · [[#Direcciones de documentación (RFC 5737)\|Direcciones de documentación]] · [[#Router-on-a-stick (Subinterfaces 802.1Q)\|Router-on-a-stick]] · [[#ICMP (Internet Control Message Protocol)\|ICMP]] · [[#IP SLA (Sonda del enlace)\|IP SLA]] · [[#Ruta estática flotante (Floating Static Route)\|Ruta flotante]] · [[#Distancia administrativa (Administrative Distance)\|Distancia administrativa]] · [[#NAT y PAT (Network Address Translation)\|NAT y PAT]] · [[#CGNAT (Carrier-Grade NAT)\|CGNAT]] · [[#VPN site-to-site (Sitio a sitio)\|VPN site-to-site]] · [[#IPsec (Internet Protocol Security)\|IPsec]] · [[#ESP (Encapsulating Security Payload)\|ESP]] · [[#AES-256-GCM y SHA-384 (Algoritmos de la VPN)\|AES-256-GCM]] · [[#SA (Security Association)\|SA]] · [[#Crypto ACL (Tráfico interesante)\|Crypto ACL]] · [[#Split tunnel (Túnel dividido)\|Split tunnel]] · [[#AH (Authentication Header)\|AH (no)]] · [[#OSPF (Open Shortest Path First)\|OSPF (no)]] · [[#HSRP y VRRP (Gateway redundante)\|HSRP y VRRP (no)]] · [[#MPLS (Multiprotocol Label Switching)\|MPLS (no)]] |
| **1. Acceso · enlace** | [[#VLAN (IEEE 802.1Q)\|VLAN]] · [[#Troncal (Trunk 802.1Q)\|Troncal]] · [[#VLAN nativa (Native VLAN)\|VLAN nativa]] · [[#RSTP (Rapid Spanning Tree Protocol)\|RSTP]] · [[#PortFast\|PortFast]] · [[#BPDU Guard\|BPDU Guard]] · [[#Wi-Fi 6 (IEEE 802.11ax)\|Wi-Fi 6]] · [[#WPA2 y WPA3 (Cifrado Wi-Fi)\|WPA2 y WPA3]] · [[#Aislamiento de clientes (Client Isolation)\|Aislamiento de clientes]] · [[#LACP (Link Aggregation Control Protocol)\|LACP (no)]] · [[#802.1X y RADIUS (Autenticación por puerto)\|802.1X y RADIUS (no)]] |
| **1. Acceso · física** | [[#GigabitEthernet (IEEE 802.3ab)\|GigabitEthernet]] · [[#Cableado Cat 6 (ANSI-TIA-568.2-D)\|Cableado Cat 6]] · [[#PoE y PoE+ (Power over Ethernet)\|PoE y PoE+]] · [[#GPON (Fibra hasta el cliente)\|GPON]] · [[#ONT (Optical Network Terminal)\|ONT]] · [[#Starlink (Internet satelital LEO)\|Starlink]] · [[#4G LTE (Respaldo móvil, 3GPP)\|4G LTE]] |
| **Fuera de las capas** | [[#Modelo jerárquico (Hierarchical Network Model)\|Modelo jerárquico]] · [[#Núcleo colapsado (Collapsed Core)\|Núcleo colapsado]] · [[#HLD y LLD (Diseño de alto y bajo nivel)\|HLD y LLD]] · [[#Ancho de banda (Bandwidth)\|Ancho de banda]] · [[#Mbps y MB-s (Unidades de velocidad)\|Mbps y MB/s]] · [[#EEM (Embedded Event Manager)\|EEM]] · [[#NVR (Network Video Recorder)\|NVR]] · [[#UPS (Uninterruptible Power Supply)\|UPS]] |

> Los comandos son de Cisco IOS, de referencia: muestran la idea de la configuración y no se probaron en un equipo real. Las direcciones son las del diagrama. Cada término sigue el mismo orden: ficha, resumen, explicación, para qué se usa, en nuestra red, comandos, dato para la defensa y referencias.

---

## 0-9

### 4G LTE (Respaldo móvil, 3GPP)

| Campo | Valor |
|---|---|
| **Concepto** | Red móvil de datos de cuarta generación |
| **Capa TCP/IP** | 1. Acceso a la red (física y enlace de radio) |
| **Norma** | 3GPP, LTE (Release 8 en adelante) |
| **En nuestra red** | JUL-LTE-01 (`192.168.8.1`) y SJO-LTE-01 (`192.168.9.1`), con antena externa en la planta |

#### Resumen
LTE (*Long Term Evolution*) es la tecnología 4G de los operadores móviles. Lleva datos IP por radio entre el equipo y la antena del operador. En nuestra red es el **respaldo**: si cae la fibra de Juliaca o Starlink en la planta, el tráfico sale por un router 4G.

#### Explicación
LTE divide el espectro en muchas subportadoras pequeñas (OFDMA en bajada) y las reparte entre los usuarios de la antena. Por eso la velocidad real **depende de cuántos usuarios comparten la antena y de la señal**: en la práctica, de unos pocos Mbps a algunas decenas. Toda la red es IP: no hay circuitos de voz como en 2G y 3G.

El router 4G tiene una SIM y entrega Ethernet a nuestro router. Para el operador, la línea es un cliente más: recibe una dirección detrás de [[#CGNAT (Carrier-Grade NAT)|CGNAT]] y no tiene IP pública. Los planes suelen tener un **límite de datos** al mes.

| Característica | Fibra | Starlink | 4G LTE |
|---|---|---|---|
| Velocidad | Estable, la contratada | Variable | Variable, compartida |
| Latencia típica | Baja | Media | Media |
| Límite de datos | No | Según el plan | Sí, normalmente |
| IP pública | Fija, si se contrata | No (CGNAT) | No (CGNAT) |

#### ¿Para qué se usa?
- Dar Internet donde no llega el cable
- Respaldo barato de una conexión fija
- Equipos móviles: celulares, laptops, vehículos

#### En nuestra red
- Entra solo cuando la sonda [[#IP SLA (Sonda del enlace)|IP SLA]] detecta que cayó el enlace principal ([[#Ruta estática flotante (Floating Static Route)|ruta flotante]], AD 10).
- La [[#VPN site-to-site (Sitio a sitio)|VPN]] se vuelve a levantar por el 4G, y la planta sigue siendo la que llama.
- Como los datos son limitados, [[#EEM (Embedded Event Manager)|EEM]] apaga el Wi-Fi de productores (VLAN 50) en la planta mientras se usa el 4G. Quedan administración, acopio y VPN.
- En la planta la antena es externa, para mejorar la señal en el valle.

#### Dato para la defensa
"Hay dos caminos por sede, pero solo uno a la vez: el principal y el 4G de respaldo. La VPN viaja por encima del que esté activo."

#### Referencias
- 3GPP — especificaciones LTE (serie 36): https://www.3gpp.org

[[#Índice|Índice]]

---

### 802.1X y RADIUS (Autenticación por puerto)

| Campo | Valor |
|---|---|
| **Concepto** | Autentica a cada usuario o equipo antes de abrirle el puerto del switch o el Wi-Fi |
| **Capa TCP/IP** | 1. Acceso (802.1X) y 4. Aplicación (RADIUS) |
| **Norma** | IEEE 802.1X · RADIUS RFC 2865 · UDP 1812 |
| **Estado** | **No usado** |

#### Resumen
Con 802.1X el puerto está cerrado hasta que el usuario demuestra quién es. El switch o el AP no decide solo: le pregunta a un servidor **RADIUS**, que revisa usuario y clave (o certificado) y responde "sí" o "no", e incluso en qué VLAN ponerlo.

#### Explicación
Hay tres papeles:

| Papel | Quién es | Qué hace |
|---|---|---|
| **Suplicante** | La PC o el celular | Pide entrar y envía sus credenciales (EAP) |
| **Autenticador** | El switch o el AP | Hace de intermediario; mantiene el puerto cerrado mientras tanto |
| **Servidor de autenticación** | El servidor RADIUS | Revisa las credenciales y responde |

Entre la PC y el switch viajan mensajes EAP (EAPOL); entre el switch y el servidor, RADIUS. Es la base del Wi-Fi "WPA2/WPA3-Enterprise", donde cada persona entra con su propio usuario.

#### ¿Para qué se usa?
- Impedir que un equipo desconocido se conecte a un puerto libre
- Wi-Fi con usuario personal en empresas grandes y universidades
- Asignar la VLAN según el usuario

#### Por qué no aquí
Exige un servidor RADIUS, certificados o cuentas por usuario y configurar cada equipo. Con unos 45 usuarios conocidos bastan los **puertos libres apagados**, la **VLAN fija por puerto** y WPA2/WPA3 con clave. Se justificaría con cientos de usuarios que rotan.

#### Dato para la defensa
"Evaluamos 802.1X y lo descartamos: es desproporcionado para 45 usuarios. Cerramos los puertos libres y fijamos la VLAN de cada puerto."

#### Referencias
- IEEE 802.1X-2020 — Port-Based Network Access Control
- RFC 2865 — RADIUS

[[#Índice|Índice]]

---

## A

### ACL (Access Control List)

| Campo | Valor |
|---|---|
| **Concepto** | Lista ordenada de reglas que permite o bloquea tráfico |
| **Capa TCP/IP** | 2. Internet y 3. Transporte (filtra por IP, protocolo y puerto) |
| **Tipos** | Estándar (solo origen) y extendida (origen, destino, protocolo y puerto) |
| **En nuestra red** | En cada router: matriz de acceso entre VLAN, crypto ACL de la VPN, ACL de NAT y acceso por SSH |

#### Resumen
Una ACL es una lista de reglas que el router revisa **de arriba hacia abajo**; aplica la **primera** que coincide y deja de leer. Al final de toda ACL hay un **deny implícito**: lo que no se permitió, se bloquea.

#### Explicación
Cada regla dice **qué** buscar y **qué hacer**:

| Tipo | Números | Revisa | Dónde aplicarla |
|---|---|---|---|
| Estándar | 1–99 | Solo la IP de origen | Cerca del **destino** (si no, bloquea de más) |
| Extendida | 100–199, o con nombre | Origen, destino, protocolo y puerto | Cerca del **origen** (el tráfico no deseado no recorre la red) |

Las direcciones se escriben con **wildcard** (la máscara invertida): `0.0.0.255` significa "los tres primeros números deben coincidir; el último puede ser cualquiera".

Se aplica a una interfaz en un sentido: `in` (lo que entra al router por esa interfaz) o `out` (lo que sale). Una interfaz admite una ACL por sentido.

**Dos errores típicos:** poner una regla general antes que una específica (la específica nunca se usa), y olvidar que al final todo se bloquea.

Además de filtrar, las ACL **seleccionan** tráfico para otras funciones: qué se traduce con [[#NAT y PAT (Network Address Translation)|NAT]] y qué entra a la VPN ([[#Crypto ACL (Tráfico interesante)|crypto ACL]]).

#### ¿Para qué se usa?
- Separar áreas: quién puede hablar con quién
- Proteger el acceso a la administración de los equipos
- Seleccionar tráfico para NAT, VPN o QoS

#### En nuestra red
- **Visitas (VLAN 50):** solo Internet; bloqueadas hacia todas las redes `10.0.0.0/8`. Se aplica **de entrada** en la subinterfaz de la VLAN 50, cerca del origen.
- **Gestión (VLAN 99) y SSH:** solo desde la PC de TI `10.1.10.5`.
- **Crypto ACL:** define qué entra al túnel (`10.1 ↔ 10.2`).
- **ACL de NAT:** excluye el tráfico entre sedes del NAT (E4).
- Junto con el [[#Firewall con estado (Stateful Firewall)|firewall con estado]], forman la matriz de acceso del diagrama (página 2).

#### Comandos
```bash
! Visitas: Internet sí, red interna no
ip access-list extended VISITAS-IN
 permit udp any any eq bootps             ! DHCP hacia el router
 deny   ip any 10.0.0.0 0.255.255.255     ! nada hacia las redes internas
 permit ip any any                        ! el resto: Internet
interface GigabitEthernet0/1.50
 ip access-group VISITAS-IN in            ! de entrada, cerca del origen

show access-lists                         ! reglas y contadores de coincidencias
show ip interface GigabitEthernet0/1.50   ! qué ACL tiene y en qué sentido
```

#### Dato para la defensa
"La ACL de visitas va de entrada en su subinterfaz: el tráfico se corta apenas entra al router, sin recorrer nada más."

#### Referencias
- Cisco IOS Security Configuration Guide — IP Access Lists
- RFC 2979 — comportamiento de los firewalls (informativo)

[[#Índice|Índice]]

---

### AES-256-GCM y SHA-384 (Algoritmos de la VPN)

| Campo | Valor |
|---|---|
| **Concepto** | AES-256 cifra; GCM además comprueba la integridad; SHA-384 deriva las claves en IKEv2 |
| **Capa TCP/IP** | 2. Internet (dentro de ESP) y 4. Aplicación (dentro de IKEv2) |
| **Norma** | AES: FIPS 197 · GCM: NIST SP 800-38D · SHA-384: FIPS 180-4 · guía: NIST SP 800-77 Rev. 1 |
| **En nuestra red** | Iguales en JUL-RT-01 y SJO-RT-01, junto con Diffie-Hellman grupo 20 |

#### Resumen
Son las "cerraduras" de la VPN. **AES-256** cifra los datos con una clave de 256 bits; el modo **GCM** además agrega un sello que detecta si alguien alteró el paquete; **SHA-384** es una función hash que IKEv2 usa para derivar las claves.

#### Explicación
- **AES** (*Advanced Encryption Standard*) es un cifrado simétrico: la misma clave cifra y descifra. Trabaja en bloques de 128 bits; la clave puede ser de 128, 192 o 256 bits. Con 256 bits, probar todas las claves es imposible en la práctica.
- **GCM** (*Galois/Counter Mode*) es un modo **AEAD**: cifra y autentica en una sola operación. Por eso, con GCM, ESP no necesita un algoritmo de integridad aparte (como HMAC-SHA). Es rápido y muchos routers lo aceleran por hardware.
- **SHA-384** pertenece a la familia SHA-2 y produce un resumen de 384 bits. En IKEv2 se usa como **PRF** (función pseudoaleatoria) para obtener las claves a partir del secreto de [[#Diffie-Hellman (Intercambio de claves)|Diffie-Hellman]].

| Pieza | Qué protege | Se elige |
|---|---|---|
| AES-256 | Confidencialidad: nadie lee la compra | En IKEv2 y ESP |
| GCM | Integridad: nadie la cambia sin que se note | En IKEv2 y ESP |
| SHA-384 | Derivación de claves | En IKEv2 (PRF) |
| DH grupo 20 | Clave común sin enviarla | En IKEv2 |

#### ¿Para qué se usa?
- Cifrar VPN, HTTPS (TLS) y Wi-Fi (WPA2/WPA3 usan AES)
- Comprobar que un mensaje no fue alterado

#### En nuestra red
Los dos routers deben proponer **exactamente los mismos** algoritmos. **Si no coinciden, la negociación se rechaza** y la VPN no levanta: es una falla de la fase 1 que se ve con `show crypto ikev2 sa` y en Syslog.

#### Dato para la defensa
"Usamos AES-256-GCM, SHA-384 y DH grupo 20, como recomienda NIST SP 800-77. GCM cifra y comprueba la integridad a la vez."

#### Referencias
- NIST SP 800-77 Rev. 1 — Guide to IPsec VPNs (2020)
- NIST FIPS 197 (AES) · SP 800-38D (GCM) · FIPS 180-4 (SHA-2)

[[#Índice|Índice]]

---

### AH (Authentication Header)

| Campo | Valor |
|---|---|
| **Concepto** | Protocolo de IPsec que autentica el paquete, sin cifrarlo |
| **Capa TCP/IP** | 2. Internet |
| **Norma** | RFC 4302 · protocolo IP 51 |
| **Estado** | **No usado** |

#### Resumen
AH garantiza que el paquete viene de quien dice y que no fue alterado, pero **no lo cifra**: cualquiera puede leerlo. Es el "hermano" de [[#ESP (Encapsulating Security Payload)|ESP]] dentro de IPsec.

#### Explicación
AH calcula un sello (ICV) sobre el paquete **incluida la cabecera IP**, con sus direcciones de origen y destino. Si un equipo intermedio cambia esas direcciones, el sello ya no coincide y el paquete se descarta. Eso es justo lo que hace el NAT. Además, AH no tiene puertos, así que el NAT tampoco sabría a quién devolverle la respuesta.

| | AH | ESP |
|---|---|---|
| Cifra | No | Sí |
| Autentica | Sí, incluida la cabecera IP | Sí, el contenido |
| Atraviesa NAT | No | Sí, con NAT-T |
| Protocolo IP | 51 | 50 |

#### Por qué no aquí
No cifra, y **no atraviesa NAT**: Starlink y el 4G están detrás de [[#CGNAT (Carrier-Grade NAT)|CGNAT]]. Por eso usamos ESP con NAT-T.

#### Dato para la defensa
"AH protege la cabecera IP; el NAT la cambia y el paquete se descarta. Con CGNAT, AH no funciona."

#### Referencias
- RFC 4302 — IP Authentication Header

[[#Índice|Índice]]

---

### Aislamiento de clientes (Client Isolation)

| Campo | Valor |
|---|---|
| **Concepto** | Los equipos conectados al mismo Wi-Fi no se pueden comunicar entre sí |
| **Capa TCP/IP** | 1. Acceso (enlace) |
| **Otros nombres** | AP isolation · PSPF (*Public Secure Packet Forwarding*, en Cisco) |
| **En nuestra red** | SSID `CAC-Visitas` (Juliaca) y `CAC-Productores` (planta), VLAN 50 |

#### Resumen
Normalmente, dos celulares en el mismo Wi-Fi se ven como si estuvieran en el mismo switch. Con el aislamiento activo, el AP **solo deja que cada equipo hable con el gateway** (salir a Internet), no con los demás clientes.

#### Explicación
Dentro de una misma VLAN el tráfico no pasa por el router, así que una [[#ACL (Access Control List)|ACL]] no lo puede filtrar: un celular infectado podría atacar a otro celular de la misma VLAN. El aislamiento lo resuelve en el AP: descarta las tramas de un cliente inalámbrico hacia otro.

| Capa de protección | Qué separa |
|---|---|
| VLAN 50 | Las visitas del resto de la cooperativa |
| ACL de entrada | La VLAN 50 de las redes `10.0.0.0/8` |
| Aislamiento de clientes | Un productor de otro, dentro de la VLAN 50 |

#### ¿Para qué se usa?
- Wi-Fi de hoteles, cafeterías, aeropuertos y visitas
- Evitar que un equipo infectado se propague a los vecinos

#### En nuestra red
En cosecha llegan hasta 40 productores con celulares personales, sin antivirus conocido. Con el aislamiento, cada uno solo puede salir a Internet. No se aplica en `CAC-Campo` (VLAN 30), porque los técnicos necesitan llegar al servidor.

#### Dato para la defensa
"La ACL separa a las visitas de la red interna; el aislamiento separa a una visita de otra dentro de la misma VLAN."

#### Referencias
- Cisco — Public Secure Packet Forwarding (PSPF)

[[#Índice|Índice]]

---

### Ancho de banda (Bandwidth)

| Campo | Valor |
|---|---|
| **Concepto** | Cantidad máxima de datos por segundo que puede llevar un enlace |
| **Capa TCP/IP** | Fuera de las capas (medida de diseño) |
| **Unidad** | [[#Mbps y MB-s (Unidades de velocidad)\|Mbps]] |
| **En nuestra red** | Juliaca: fibra de 100 Mbps · San Juan del Oro: Starlink · respaldo 4G en las dos |

#### Resumen
El ancho de banda es la "anchura del tubo": cuántos bits por segundo caben. La velocidad a contratar tiene que salir de un **cálculo**, no de "más es mejor". El docente objetó los **2 Gbps** de la versión 1 (video, minuto 02:24): "31 usuarios no gastan ni siquiera 200 megas en una red real".

#### Explicación
Tres medidas que se confunden:

| Medida | Qué es | Ejemplo |
|---|---|---|
| **Ancho de banda** | El máximo del enlace | Fibra de 100 Mbps |
| **Throughput** | Lo que realmente pasa | 85 Mbps medidos |
| **Latencia** | Cuánto tarda un paquete en ir y volver | 20 ms por fibra |

Para dimensionar se usa la **simultaneidad**: los trabajadores no descargan todos a la vez.

**Supuestos (S):** 50 % de los usuarios conectados a la vez; 1,5 Mbps por usuario (correo, web, documentos y sistemas en la nube); 3 Mbps por videollamada; 50 % de margen para picos y crecimiento.

| Paso | Juliaca (31 usuarios) | San Juan del Oro (13 usuarios) |
|---|---|---|
| Usuarios a la vez | 31 × 50 % = 15,5 | 13 × 50 % = 6,5 |
| Consumo de esos usuarios | 15,5 × 1,5 ≈ 23 Mbps | 6,5 × 1,5 ≈ 10 Mbps |
| Otros consumos | 2 videollamadas (6) + Wi-Fi de visitas limitado (10) + tráfico con la planta (10) | Wi-Fi de productores limitado (5) + cámaras vistas a distancia (2) |
| Subtotal | 49 Mbps | 17 Mbps |
| Con el 50 % de margen | **≈ 75 Mbps** | **≈ 26 Mbps** |
| Se contrata | **Fibra de 100 Mbps** con IP fija | **Starlink** |

**Por qué los números son realistas:**
- Lo que más consume son las personas: web, correo y videollamadas. Una compra del acopio es un registro de pocos kilobytes.
- La VPN mueve pocos megabytes al día: solo el tráfico interesante ([[#Split tunnel (Túnel dividido)|split tunnel]]).
- El [[#NVR (Network Video Recorder)|NVR]] graba en local: las cámaras solo usan Internet cuando alguien mira el video a distancia.
- El Wi-Fi de visitas está limitado a unos 2 Mbps por usuario.

**Internet frente a la red interna:** los 100 Mbps son de **Internet**, que se paga cada mes. El **1 Gb/s** del cable es la red **interna** ([[#GigabitEthernet (IEEE 802.3ab)|GigabitEthernet]]): viene de fábrica en cualquier switch o PC y no cuesta más.

#### ¿Para qué se usa?
- Elegir el plan de Internet sin pagar de más ni quedarse corto
- Detectar cuellos de botella (un enlace al 80 % o más)

#### En nuestra red
- Con 100 Mbps, Juliaca usa unos 49 a la vez, 75 con margen.
- **Costo:** fibra de 100 Mbps con IP fija, S/ 250 a 600 al mes (S). Es un techo prudente: otros grupos citan planes empresariales con IP fija desde unos S/ 90 a 350 (no verificado).
- El monitoreo (SNMP) avisa si un enlace pasa del 80 %: así se sabe cuándo ampliar.

#### Dato para la defensa
"31 trabajadores no son 31 usuarios a la vez. Con 100 Mbps cubrimos 75 de demanda con margen; 2 Gbps serían unas 27 veces lo necesario (2 000 ÷ 75)."

#### Referencias
- Supuestos del cálculo: informe técnico, sección de dimensionamiento

[[#Índice|Índice]]

---

## B

### BPDU Guard

| Campo | Valor |
|---|---|
| **Concepto** | Apaga un puerto de acceso si por él llega un BPDU (mensaje de switch) |
| **Capa TCP/IP** | 1. Acceso (enlace) |
| **Tipo** | Función de los switches, complemento de STP/RSTP |
| **En nuestra red** | Todos los puertos de equipos finales, junto con [[#PortFast\|PortFast]] |

#### Resumen
Los switches se hablan entre sí con mensajes **BPDU** (*Bridge Protocol Data Unit*) para armar el árbol de [[#RSTP (Rapid Spanning Tree Protocol)|STP]]. Una PC nunca envía BPDU. Si por un puerto de PC llega uno, alguien conectó un switch o formó un bucle: BPDU Guard **apaga ese puerto** al instante.

#### Explicación
El puerto apagado queda en estado **err-disabled** (como un fusible que saltó). El resto de la red sigue funcionando. Para volver a usarlo, TI quita la causa y reactiva el puerto (`shutdown` y `no shutdown`), o se configura una recuperación automática después de unos minutos.

Se usa **junto con PortFast**: PortFast hace que el puerto de una PC trabaje al instante, sin esperar a STP; BPDU Guard es la protección por si en ese puerto aparece un switch.

#### ¿Para qué se usa?
- Evitar bucles por cables mal puestos
- Impedir que alguien conecte un switch doméstico o un equipo que intente volverse raíz de STP

#### En nuestra red (E9)
Alguien une dos tomas de pared con un cable. El switch envía su BPDU por una toma y lo recibe por la otra: BPDU Guard apaga ese puerto, el resto de la red sigue y [[#Syslog|Syslog]] avisa a TI.

#### Comandos
```bash
interface range GigabitEthernet1/0/4 - 39   ! solo puertos de acceso (JUL-SW-01)
 spanning-tree portfast
 spanning-tree bpduguard enable
show interfaces status err-disabled      ! puertos apagados por BPDU Guard
! recuperar: quitar el cable y luego
interface GigabitEthernet1/0/12
 shutdown
 no shutdown
```

#### Dato para la defensa
"No hay bucles por diseño, pero sí por error humano. BPDU Guard apaga solo el puerto culpable y avisa por Syslog."

#### Referencias
- Cisco — Spanning Tree PortFast BPDU Guard Enhancement

[[#Índice|Índice]]

---

## C

### Cableado Cat 6 (ANSI-TIA-568.2-D)

| Campo | Valor |
|---|---|
| **Concepto** | Norma del cableado de par trenzado de cobre |
| **Capa TCP/IP** | 1. Acceso (física) |
| **Norma** | ANSI/TIA-568.2-D (componentes) · conector RJ45 · esquema T568A o T568B |
| **En nuestra red** | Todo el cableado de las dos sedes |

#### Resumen
Cat 6 es una **categoría** de cable UTP: cuatro pares de cobre trenzados, probados hasta 250 MHz. Soporta [[#GigabitEthernet (IEEE 802.3ab)|1 Gb/s]] hasta 100 m. El límite es **90 m de cable fijo más 10 m de cordones**.

#### Explicación
El trenzado de cada par cancela las interferencias. Cuanto más alta la categoría, más frecuencia soporta el cable y más velocidad lleva:

| Categoría | Frecuencia | Velocidad típica a 100 m |
|---|---|---|
| Cat 5e | 100 MHz | 1 Gb/s |
| Cat 6 | 250 MHz | 1 Gb/s (10 Gb/s solo hasta unos 55 m) |
| Cat 6A | 500 MHz | 10 Gb/s |

Un **canal** tiene un enlace fijo (de la toma de pared al panel, hasta 90 m) y los cordones de cada extremo (hasta 10 m en total). Si se pasa de 100 m, la señal se atenúa y aparecen errores.

#### ¿Para qué se usa?
- Conectar PCs, AP, impresoras y servidor al switch
- Llevar energía [[#PoE y PoE+ (Power over Ethernet)|PoE]] a los AP

#### En nuestra red
- Cat 6 en las dos sedes, terminado en el gabinete de pared.
- En la planta, el AP exterior y el almacén pueden estar lejos: **si pasa de 90 m**, se usa fibra o un switch pequeño intermedio.
- Las antenas (Starlink y 4G) llevan puesta a tierra, incluida en la partida de cableado.

#### Dato para la defensa
"Cat 6 da 1 Gb/s hasta 100 m: 90 de cable fijo y 10 de cordones. Más lejos, fibra o un switch intermedio."

#### Referencias
- ANSI/TIA-568.2-D — Balanced Twisted-Pair Telecommunications Cabling and Components

[[#Índice|Índice]]

---

### CGNAT (Carrier-Grade NAT)

| Campo | Valor |
|---|---|
| **Concepto** | El proveedor traduce a muchos clientes a una misma IP pública |
| **Capa TCP/IP** | 2. Internet |
| **Norma** | RFC 6598 · rango compartido `100.64.0.0/10` |
| **En nuestra red** | Starlink en la planta, y el 4G de las dos sedes |

#### Resumen
Las direcciones IPv4 públicas se agotaron. Muchos operadores ya no le dan una a cada cliente: le entregan una dirección del rango `100.64.0.0/10`, que no es pública, y la traducen en su propia red. **Desde Internet nadie puede iniciar una conexión hacia ese cliente.**

#### Explicación
Con CGNAT hay **dos traducciones** seguidas: la del router del cliente (privada → `100.64.x.x`) y la del operador (`100.64.x.x` → IP pública compartida). Por eso se llama también NAT444.

| Sin CGNAT | Con CGNAT |
|---|---|
| El router recibe una IP pública | El router recibe `100.64.x.x` |
| Se pueden abrir puertos hacia adentro | No: el operador no sabe a qué cliente mandar una conexión nueva |
| Se puede recibir una VPN | Solo se puede **iniciar** una VPN hacia afuera |

El rango `100.64.0.0/10` (RFC 6598) existe para esto: no choca con las redes privadas de los clientes (RFC 1918).

#### ¿Para qué se usa?
- Que el operador atienda a miles de clientes con pocas IP públicas
- Es común en redes móviles, satelitales y planes residenciales

#### En nuestra red
- **La VPN la inicia SJO** hacia la IP fija de Juliaca; la respuesta vuelve por la misma traducción.
- [[#NAT-T (NAT Traversal)|NAT-T]] permite que el túnel **atraviese** el CGNAT, pero no permite **recibir** llamadas.
- Un *keepalive* cada unos 20 s mantiene abierta la traducción del operador; si no, el CGNAT la borra y el túnel se corta.

#### Cómo se reconoce
La IP de la WAN del router está entre `100.64.0.0` y `100.127.255.255`, y no coincide con la que muestra una página de "cuál es mi IP".

#### Dato para la defensa
"Starlink entrega CGNAT: nadie puede llamar a la planta desde Internet. Por eso la planta llama a Juliaca, que tiene IP fija."

#### Referencias
- RFC 6598 — IANA-Reserved IPv4 Prefix for Shared Address Space
- RFC 6888 — Common Requirements for Carrier-Grade NATs

[[#Índice|Índice]]

---

### Crypto ACL (Tráfico interesante)

| Campo | Valor |
|---|---|
| **Concepto** | ACL que define qué tráfico entra a la VPN |
| **Capa TCP/IP** | 2. Internet |
| **Otro nombre** | En IKEv2: selectores de tráfico (*traffic selectors*) |
| **En nuestra red** | `10.1.0.0/16 ↔ 10.2.0.0/16` |

#### Resumen
No todo el tráfico va por la VPN. La crypto ACL dice **cuál sí**: el que va de una sede a la otra. Ese tráfico se llama "interesante". Lo demás sale directo a Internet ([[#Split tunnel (Túnel dividido)|split tunnel]]).

#### Explicación
Cada router tiene su crypto ACL, y las dos deben ser **espejo** una de la otra:

| Router | Origen | Destino |
|---|---|---|
| JUL-RT-01 | `10.1.0.0/16` | `10.2.0.0/16` |
| SJO-RT-01 | `10.2.0.0/16` | `10.1.0.0/16` |

En la fase 2 de [[#IKEv2 (Internet Key Exchange v2)|IKEv2]] los routers comparan estos selectores; si no coinciden, no se crea la SA de ESP. Como cada sede es un solo `/16` (plan `10.SEDE.VLAN.x`), basta **una regla**, y una VLAN nueva queda incluida sin tocar la VPN.

#### En nuestra red
- **Falla típica (E4):** la fase 2 está arriba pero no pasa tráfico. El [[#NAT y PAT (Network Address Translation)|NAT]] tradujo el paquete a la IP pública **antes** de cifrarlo, y ya no coincide con la crypto ACL. Solución: excluir `10.1 ↔ 10.2` del NAT.

#### Comandos
```bash
ip access-list extended VPN-JUL-SJO
 permit ip 10.1.0.0 0.0.255.255 10.2.0.0 0.0.255.255
show crypto ipsec sa        ! selectores, y contadores encaps/decaps
```

#### Dato para la defensa
"Como cada sede es un /16, la VPN necesita una sola regla, y cualquier VLAN nueva entra sola."

#### Referencias
- RFC 4301 — Security Architecture for IP (SPD y selectores)

[[#Índice|Índice]]

---

## D

### DHCP (Dynamic Host Configuration Protocol)

| Campo | Valor |
|---|---|
| **Concepto** | Entrega IP, máscara, gateway y DNS automáticamente |
| **Capa TCP/IP** | 4. Aplicación (sobre UDP) |
| **Norma** | RFC 2131 · UDP 67 (servidor) y 68 (cliente) |
| **En nuestra red** | En el router de cada sede, para las VLAN 10, 20, 30 y 50, desde la `.6` |

#### Resumen
Sin DHCP habría que escribir a mano la IP de cada PC y celular. Con DHCP, el equipo pide una dirección al conectarse y el servidor se la **presta** por un tiempo (préstamo o *lease*), junto con la máscara, el gateway y el DNS.

#### Explicación
El intercambio tiene cuatro mensajes, **DORA**:

| Paso | Mensaje | Quién lo envía | Cómo |
|---|---|---|---|
| 1 | **Discover** | Cliente: "¿hay un servidor DHCP?" | Broadcast (aún no tiene IP) |
| 2 | **Offer** | Servidor: "te ofrezco esta IP" | |
| 3 | **Request** | Cliente: "acepto esa IP" | Broadcast |
| 4 | **Ack** | Servidor: "confirmado, es tuya por X tiempo" | |

El cliente intenta **renovar** el préstamo a la mitad del tiempo. Si el equipo se va, la dirección vuelve al **pool** cuando vence.

Como el Discover es broadcast, no cruza routers. Si el servidor estuviera en otra red, el router necesitaría un **relé** (`ip helper-address`). Por eso conviene que el DHCP esté en el router, que ya está en cada VLAN.

Datos que entrega (opciones): gateway (opción 3), DNS (opción 6) y tiempo de préstamo (opción 51).

#### ¿Para qué se usa?
- Configurar automáticamente PCs, laptops y celulares
- Reutilizar direcciones cuando los equipos van y vienen

#### En nuestra red
- **Dónde:** en el router de cada sede. Recibe la petición directo, sin relé, y **sigue funcionando si cae la VPN**: la planta da direcciones aunque no haya conexión con Juliaca.
- **Rango:** desde la `.6`. La `.1` es el gateway; de la `.2` a la `.5` quedan **fuera del pool** para lo que otros deben encontrar (servidor, NVR, switch, AP, impresoras).
- **Sin DHCP:** VLAN 40 (servidor), 60 (NVR) y 99 (gestión): solo equipos con IP fija.
- **Visitas (VLAN 50): préstamo de 1 hora.** En cosecha llegan hasta 40 productores que van y vienen, y los celulares usan MAC aleatoria; con un préstamo de un día las direcciones se agotarían (E7). En oficina, un día.

#### Comandos
```bash
ip dhcp excluded-address 10.2.50.1 10.2.50.5   ! gateway y fijas fuera del rango
ip dhcp pool V50-PRODUCTORES
 network 10.2.50.0 255.255.255.192             ! /26 = 62 direcciones
 default-router 10.2.50.1
 dns-server <DNS-del-operador> 1.1.1.1
 lease 0 1                                     ! 0 días, 1 hora
show ip dhcp binding                           ! quién tiene cada IP
show ip dhcp pool                              ! cuántas quedan libres
show ip dhcp conflict                          ! IP repetidas detectadas
```

#### Dato para la defensa
"El DHCP está en el router porque ya es el gateway de cada VLAN: no hace falta relé y la planta sigue dando direcciones aunque caiga la VPN."

#### Referencias
- RFC 2131 — Dynamic Host Configuration Protocol
- RFC 2132 — DHCP Options

[[#Índice|Índice]]

---

### Diffie-Hellman (Intercambio de claves)

| Campo | Valor |
|---|---|
| **Concepto** | Las dos puntas calculan una clave común sin enviarla por la red |
| **Capa TCP/IP** | 4. Aplicación (dentro de IKEv2) |
| **En nuestra red** | Grupo 20 (curva elíptica P-384), en el primer intercambio de IKEv2 |
| **Norma** | RFC 7296 (IKEv2) · recomendado por NIST SP 800-77 Rev. 1 |

#### Resumen
Problema: las dos sedes necesitan la misma clave secreta, pero solo se comunican por Internet, donde cualquiera puede escuchar. Diffie-Hellman lo resuelve: cada router envía **solo un valor público**, y con ese valor y su propio secreto, los dos llegan **a la misma clave**. Quien escucha no puede calcularla.

#### Explicación
Cada punta elige un número secreto y calcula un valor público a partir de él. Intercambian los valores públicos. Cada una combina el valor público del otro con su propio secreto y obtiene el mismo resultado. Sacar el secreto a partir del valor público es un problema matemático que no se puede resolver en un tiempo razonable.

Los **grupos** indican qué matemática y qué tamaño se usan:

| Grupo | Tipo | Uso hoy |
|---|---|---|
| 2 y 5 | Módulo de 1024 y 1536 bits | Obsoletos |
| 14 | Módulo de 2048 bits | Mínimo aceptable |
| 19 y 20 | Curva elíptica P-256 y P-384 | Recomendados: más seguros y rápidos |

**PFS** (*Perfect Forward Secrecy*): si se repite Diffie-Hellman en cada renovación de claves, una clave robada no sirve para descifrar el tráfico anterior ni el posterior.

#### Analogía
Mezclar pinturas: los dos parten de un color público, cada uno agrega su color secreto y envía la mezcla. Cada uno agrega otra vez su secreto a la mezcla del otro, y los dos terminan con el mismo color final. Quien vio las mezclas no puede separar los colores secretos.

#### En nuestra red
Es el primer intercambio de la VPN (`IKE_SA_INIT`). Debe ser **el mismo grupo** en los dos routers; si no, la fase 1 falla.

#### Dato para la defensa
"Las claves de la VPN nunca viajan por Internet: cada router las calcula con Diffie-Hellman grupo 20."

#### Referencias
- RFC 7296 — IKEv2 · RFC 5903 — grupos de curva elíptica (19, 20, 21)

[[#Índice|Índice]]

---

### Direcciones de documentación (RFC 5737)

| Campo | Valor |
|---|---|
| **Concepto** | Rangos IPv4 reservados para ejemplos y documentación |
| **Capa TCP/IP** | 2. Internet |
| **Rangos** | `192.0.2.0/24` (TEST-NET-1) · `198.51.100.0/24` (TEST-NET-2) · `203.0.113.0/24` (TEST-NET-3) |
| **En nuestra red** | `203.0.113.10/30`, la IP fija de Juliaca en el diagrama |

#### Resumen
Son direcciones públicas que **nunca se asignan a nadie**: existen para escribir ejemplos sin usar la IP real de otra organización.

#### Explicación
Si en un diagrama se inventa una IP pública cualquiera, puede pertenecer a una empresa real, y alguien podría probar contra ella. Las direcciones de RFC 5737 evitan ese problema. Para IPv6 existe el equivalente `2001:db8::/32` (RFC 3849).

#### En nuestra red
`203.0.113.10/30` representa la IP fija que el operador entregará en Juliaca; un `/30` es lo típico entre el cliente y el operador (dos direcciones útiles). **La dirección real la da el operador al contratar.**

#### Dato para la defensa
"La IP pública del diagrama es de documentación, RFC 5737. La real la asigna el operador."

#### Referencias
- RFC 5737 — IPv4 Address Blocks Reserved for Documentation

[[#Índice|Índice]]

---

### Direcciones privadas (RFC 1918)

| Campo | Valor |
|---|---|
| **Concepto** | Rangos IPv4 para redes internas, que no se enrutan en Internet |
| **Capa TCP/IP** | 2. Internet |
| **Rangos** | `10.0.0.0/8` · `172.16.0.0/12` · `192.168.0.0/16` |
| **En nuestra red** | Plan `10.SEDE.VLAN.x` |

#### Resumen
Cualquier organización puede usar estas direcciones dentro de su red sin pedir permiso. A cambio, **no salen a Internet tal cual**: el router las traduce con [[#NAT y PAT (Network Address Translation)|NAT]].

#### Explicación
| Rango | Tamaño | Uso típico |
|---|---|---|
| `10.0.0.0/8` | Unos 16,7 millones de direcciones | Empresas con varias sedes |
| `172.16.0.0/12` | Alrededor de 1 millón | Empresas medianas |
| `192.168.0.0/16` | 65 536 | Hogares y oficinas pequeñas |

Elegimos `10.0.0.0/8` porque da espacio para un plan **legible**: el segundo número es la sede y el tercero la VLAN. Además evita `192.168.0.x` y `192.168.1.x`, que usan casi todos los routers caseros y los módems 4G.

#### En nuestra red
- `10.1` es Juliaca y `10.2` la planta; el tercer número es la VLAN. `10.2.30.25` se lee "planta, VLAN 30, equipo 25".
- Cada sede se resume en una sola ruta (`/16`), y la VPN usa una sola regla.
- `10.3.0.0/16` queda reservado para un tercer acopio.

#### Dato para la defensa
"Con 10.SEDE.VLAN.x una dirección se lee sola: 10.2.30.25 es la planta, VLAN de acopio."

#### Referencias
- RFC 1918 — Address Allocation for Private Internets

[[#Índice|Índice]]

---

### Distancia administrativa (Administrative Distance)

| Campo | Valor |
|---|---|
| **Concepto** | Qué tanto confía el router en el origen de una ruta: gana la menor |
| **Capa TCP/IP** | 2. Internet |
| **Tipo** | Valor de Cisco de 0 a 255 |
| **En nuestra red** | Ruta principal AD 1 · ruta flotante al 4G AD 10 |

#### Resumen
Si el router conoce **dos rutas al mismo destino** que vienen de fuentes distintas, usa la de menor distancia administrativa. La otra queda guardada y no se usa.

#### Explicación
| Origen de la ruta | AD por defecto |
|---|---|
| Red conectada directamente | 0 |
| Ruta estática | 1 |
| EIGRP | 90 |
| OSPF | 110 |
| RIP | 120 |
| No confiable (nunca se usa) | 255 |

La AD se compara **entre orígenes distintos**. Dentro de un mismo protocolo, decide la **métrica** (por ejemplo, el costo en OSPF). Y antes que todo, el router elige la ruta **más específica** (el prefijo más largo).

#### En nuestra red
Las dos rutas por defecto (`0.0.0.0/0`) son estáticas; a la del 4G se le pone AD 10 a mano. Mientras la principal existe, la del 4G no aparece en la tabla: es una [[#Ruta estática flotante (Floating Static Route)|ruta flotante]].

#### Comandos
```bash
show ip route            ! el número entre corchetes [1/0] es [AD/métrica]
show ip route static
```

#### Dato para la defensa
"La ruta al 4G tiene AD 10 y la principal 1: el router usa la principal y solo pasa al 4G cuando la principal desaparece."

#### Referencias
- Cisco — What Is Administrative Distance?

[[#Índice|Índice]]

---

### DNS (Domain Name System)

| Campo | Valor |
|---|---|
| **Concepto** | Traduce nombres (como `sunat.gob.pe`) a direcciones IP |
| **Capa TCP/IP** | 4. Aplicación |
| **Norma** | RFC 1034 y 1035 · UDP 53 (TCP 53 para respuestas grandes) |
| **En nuestra red** | El DHCP entrega el DNS del proveedor y uno público de respaldo; **sin servidor propio** |

#### Resumen
Las personas usan nombres; la red usa direcciones IP. El DNS es la "guía telefónica" de Internet: el equipo pregunta "¿qué IP tiene este nombre?" y un servidor DNS responde.

#### Explicación
DNS es una base de datos **jerárquica y distribuida**:

1. La PC pregunta a su **resolutor** (el DNS que le dio el DHCP).
2. Si el resolutor no lo sabe, pregunta a los servidores **raíz**, que lo envían a los del dominio de primer nivel (`.pe`), que lo envían al servidor **autoritativo** del dominio.
3. La respuesta se guarda en **caché** durante un tiempo (TTL), para responder más rápido la próxima vez.

| Registro | Qué guarda |
|---|---|
| A / AAAA | IP de un nombre (IPv4 / IPv6) |
| MX | Servidor de correo del dominio |
| CNAME | Un nombre que apunta a otro |
| PTR | Nombre de una IP (búsqueda inversa) |

#### ¿Para qué se usa?
- Navegar, enviar correo y usar cualquier servicio en la nube
- Dentro de una empresa, encontrar servidores por nombre (cuando hay DNS propio)

#### En nuestra red
- El **servicio** DNS sí se usa: todos navegan por nombre.
- Un **servidor DNS propio, no**: nada interno se usa por nombre; el servidor (`10.1.40.2`) y el NVR se usan por IP. Un servidor DNS propio se justificaría con un dominio de Windows (Active Directory) o muchos servicios internos con nombre.
- **Falla típica (E15):** "hay Internet por IP, pero no abren las páginas": el DNS del proveedor no responde. Por eso el DHCP entrega también uno público de respaldo.

#### Comandos
```bash
! en una PC
nslookup sunat.gob.pe          ! qué IP responde y qué servidor DNS respondió
ping 1.1.1.1                   ! si responde por IP pero no por nombre: es DNS
```

#### Dato para la defensa
"El servicio DNS es necesario; un servidor propio no, porque nada interno se usa por nombre."

#### Referencias
- RFC 1034 y RFC 1035 — Domain Names

[[#Índice|Índice]]

---

### DPD (Dead Peer Detection)

| Campo | Valor |
|---|---|
| **Concepto** | Detecta que la otra punta de la VPN dejó de responder |
| **Capa TCP/IP** | 4. Aplicación (mensajes de IKE) |
| **Norma** | En IKEv2, la comprobación de vida de RFC 7296 (en IKEv1, RFC 3706) |
| **En nuestra red** | Si Juliaca deja de responder, SJO borra el túnel y vuelve a llamar |

#### Resumen
Un túnel puede "parecer" arriba aunque la otra punta se haya reiniciado o se haya cortado Internet. DPD envía una pregunta de vida a la otra punta; si no responde después de varios intentos, el router **da el túnel por muerto** y lo vuelve a negociar.

#### Explicación
En IKEv2 la comprobación es un mensaje `INFORMATIONAL` vacío; la otra punta debe contestar. Hay dos modos:

| Modo | Cuándo pregunta |
|---|---|
| **Periódico** | Cada cierto tiempo, haya tráfico o no |
| **A demanda** | Solo cuando hay tráfico para enviar y no llega nada de vuelta |

Sin DPD, las SA viejas quedarían activas hasta vencer (por ejemplo, una hora), y en ese tiempo no pasaría nada por la VPN.

**No es lo mismo que el *keepalive* de NAT-T:** el keepalive mantiene abierta la traducción del CGNAT; DPD comprueba que el otro router sigue vivo.

#### En nuestra red
Si cae la fibra de Juliaca, DPD lo detecta en segundos; SJO intenta llamar de nuevo y la VPN se recupera sola cuando Juliaca vuelve (por fibra o por 4G).

#### Comandos
```bash
crypto ikev2 profile PERFIL-SJO
 dpd 10 3 periodic        ! cada 10 s; 3 reintentos antes de dar por muerto
```

#### Dato para la defensa
"DPD detecta que Juliaca no responde y hace que la planta vuelva a llamar, sin que nadie toque nada."

#### Referencias
- RFC 7296 — IKEv2 (liveness check) · RFC 3706 — DPD para IKEv1

[[#Índice|Índice]]

---

## E

### EEM (Embedded Event Manager)

| Campo | Valor |
|---|---|
| **Concepto** | Función del router que ejecuta acciones automáticas cuando ocurre un evento |
| **Capa TCP/IP** | Fuera de las capas (automatización del equipo) |
| **Tipo** | Función de Cisco IOS, no una norma |
| **En nuestra red** | En SJO-RT-01: cuando pasa al 4G, apaga la VLAN 50 de productores |

#### Resumen
EEM es un "si pasa esto, haz aquello" dentro del router. Un **applet** tiene un **evento** (un mensaje de Syslog, un cambio de estado, una hora) y una lista de **acciones** (comandos, un mensaje, un correo).

#### Explicación
| Evento posible | Ejemplo |
|---|---|
| `track` | Cambió el estado de la sonda IP SLA |
| `syslog` | Apareció un mensaje con cierto texto |
| `timer` | Todos los días a las 23:00 |
| `interface` | Un contador pasó un límite |

Las acciones pueden ser comandos (`cli`), un mensaje de Syslog o un correo. Así se automatizan respuestas sin un servidor externo.

#### En nuestra red
El 4G tiene datos limitados. Una ACL de salida no sirve para frenar a las visitas, porque el [[#NAT y PAT (Network Address Translation)|NAT]] ya cambió las direcciones al salir. Por eso, cuando la sonda marca que cayó Starlink, EEM **apaga la subinterfaz de la VLAN 50**, y otro applet la enciende cuando vuelve.

#### Comandos
```bash
event manager applet APAGAR-V50-EN-4G
 event track 1 state down                    ! cayó la sonda del enlace principal
 action 1 cli command "enable"
 action 2 cli command "configure terminal"
 action 3 cli command "interface GigabitEthernet0/1.50"
 action 4 cli command "shutdown"
 action 5 syslog msg "Paso a 4G: VLAN 50 apagada"
event manager applet ENCENDER-V50
 event track 1 state up
 action 1 cli command "enable"
 action 2 cli command "configure terminal"
 action 3 cli command "interface GigabitEthernet0/1.50"
 action 4 cli command "no shutdown"
show event manager policy registered
```

#### Dato para la defensa
"En 4G el router apaga solo el Wi-Fi de productores para cuidar los datos; acopio, administración y VPN siguen."

#### Referencias
- Cisco IOS Embedded Event Manager Configuration Guide

[[#Índice|Índice]]

---

### ESP (Encapsulating Security Payload)

| Campo | Valor |
|---|---|
| **Concepto** | Protocolo de IPsec que cifra y autentica cada paquete |
| **Capa TCP/IP** | 2. Internet |
| **Norma** | RFC 4303 · protocolo IP 50 |
| **En nuestra red** | Modo túnel, dentro de UDP 4500 por el NAT-T |

#### Resumen
ESP es el que lleva los datos de la VPN. Toma el paquete original, lo **cifra**, le agrega un **sello de integridad** y lo mete dentro de un paquete nuevo. [[#IKEv2 (Internet Key Exchange v2)|IKEv2]] solo negocia las claves; ESP hace el trabajo con cada paquete.

#### Explicación
Un paquete ESP tiene:

| Parte | Qué es |
|---|---|
| **SPI** | Número que indica qué [[#SA (Security Association)\|SA]] (qué claves) usar |
| **Número de secuencia** | Evita que alguien reenvíe un paquete capturado (*anti-replay*) |
| **Datos cifrados** | El paquete original |
| **Relleno y cola** | Para completar el tamaño del bloque |
| **ICV** | El sello de integridad |

Dos modos:

| Modo | Qué cifra | Uso |
|---|---|---|
| **Túnel** | El paquete IP completo, con sus IP originales; agrega IP nuevas | VPN entre sedes (el nuestro) |
| **Transporte** | Solo los datos; conserva la cabecera original | Entre dos equipos finales |

En modo túnel, quien mire en Internet solo ve `100.64.x.x → 203.0.113.10`; las direcciones `10.2.30.25 → 10.1.40.2` van cifradas adentro.

ESP no tiene puertos, así que el CGNAT no sabría a quién devolverlo. Por eso, con NAT de por medio, va **dentro de UDP 4500** ([[#NAT-T (NAT Traversal)|NAT-T]]).

#### En nuestra red
Lleva las compras, el padrón de parcelas, la administración remota y el monitoreo entre las sedes. Los contadores `encaps` y `decaps` de `show crypto ipsec sa` muestran si realmente pasa tráfico.

#### Dato para la defensa
"ESP cifra el paquete entero, incluidas las direcciones internas; en Internet solo se ven las IP públicas de los dos routers."

#### Referencias
- RFC 4303 — IP Encapsulating Security Payload

[[#Índice|Índice]]

---

## F

### Firewall con estado (Stateful Firewall)

| Campo | Valor |
|---|---|
| **Concepto** | Filtra el tráfico recordando las conexiones abiertas: las respuestas vuelven solas |
| **Capa TCP/IP** | 2. Internet y 3. Transporte |
| **Guías** | NIST SP 800-41 Rev. 1 · RFC 2979 (informativo) |
| **En nuestra red** | Dentro del router de cada sede: denegar por defecto, zonas y matriz de acceso |

#### Resumen
Un firewall decide qué tráfico pasa. **Con estado** significa que guarda una tabla de conexiones: si una PC interna inicia una conexión permitida, la respuesta entra sola, sin necesidad de una regla para el regreso. Lo que llega sin haber sido pedido, se bloquea.

#### Explicación
Cada conexión se identifica por cinco datos: **IP de origen, IP de destino, puerto de origen, puerto de destino y protocolo**.

| Tipo | Cómo decide | Problema o ventaja |
|---|---|---|
| Sin estado (ACL simple) | Mira cada paquete por separado | Hay que abrir también el regreso, y eso deja huecos |
| **Con estado** | Recuerda las conexiones iniciadas desde adentro | Solo vuelve lo que se pidió |
| De nueva generación (NGFW) | Además reconoce aplicaciones y amenazas | Equipo y licencia anual |

El firewall **no es un protocolo, es una función**: no tiene una norma propia como 802.1Q o IPsec. Filtra según las normas de lo que pasa por él (IP, TCP y UDP con sus puertos, NAT RFC 3022, IPsec RFC 4301). En Cisco IOS se implementa, por ejemplo, con *Zone-Based Firewall*: interfaces agrupadas en zonas y políticas entre pares de zonas.

**Buenas prácticas (NIST SP 800-41):** denegar por defecto, permitir solo lo necesario, segmentar por zonas y filtrar cerca del origen.

#### ¿Para qué se usa?
- Separar zonas de distinta confianza
- Proteger la red interna de Internet
- Registrar intentos bloqueados

#### En nuestra red
| Zona | VLAN | Confianza |
|---|---|---|
| Gestión | 99 | Muy alta: solo la PC de TI, por SSH |
| Interna | 10, 20, 30, 40 | Alta: cada área llega solo al servidor |
| Video | 60 | Baja: solo el NVR; las cámaras en su red interna |
| Visitas | 50 | Ninguna: solo Internet |

- **Por qué en el router:** el router ya es el gateway de todas las VLAN, así que todo paso entre áreas lo cruza.
- **Por qué no un firewall dedicado:** con unos 45 usuarios, un NGFW sumaría equipo y licencia anual.

#### Dato para la defensa
"El firewall es una función del router, no un protocolo. Seguimos NIST SP 800-41: denegar por defecto, zonas y filtrar cerca del origen."

#### Referencias
- NIST SP 800-41 Rev. 1 — Guidelines on Firewalls and Firewall Policy
- Cisco — Zone-Based Policy Firewall Design and Application Guide

[[#Índice|Índice]]

---

## G

### GigabitEthernet (IEEE 802.3ab)

| Campo | Valor |
|---|---|
| **Concepto** | Ethernet de 1 Gb/s por cable de cobre (1000BASE-T) |
| **Capa TCP/IP** | 1. Acceso (física y enlace) |
| **Norma** | IEEE 802.3ab |
| **En nuestra red** | PCs, servidor, AP y el enlace router-switch |

#### Resumen
Es la velocidad de la **red interna**, no la de Internet. 1000BASE-T transmite 1 Gb/s usando **los cuatro pares** del cable, en los dos sentidos a la vez (full duplex), hasta 100 m.

#### Explicación
| Norma | Nombre | Velocidad | Pares usados |
|---|---|---|---|
| 802.3u | Fast Ethernet (100BASE-TX) | 100 Mb/s | 2 |
| **802.3ab** | **Gigabit (1000BASE-T)** | **1 Gb/s** | **4** |
| 802.3an | 10GBASE-T | 10 Gb/s | 4 (Cat 6A) |

Los puertos negocian solos la velocidad y el dúplex (**autonegociación**) y detectan si el cable es recto o cruzado (**auto-MDIX**). Un error de negociación (un lado en *half duplex*) hace la red muy lenta, con errores en los contadores.

#### ¿Para qué se usa?
- Conectar equipos al switch con velocidad suficiente para copias, video y Wi-Fi 6

#### En nuestra red
- **No cuesta más:** hoy casi todos los switches, PCs y AP traen puertos Gigabit. Los de 100 Mb/s están casi descontinuados y no son más baratos.
- **Sirve:** copias al servidor, archivos, video del NVR y los AP Wi-Fi 6, que pueden pasar de 100 Mb/s. Con 100 Mb/s, el puerto del AP o del servidor sería el cuello de botella.
- **No es lo que objetó el docente:** él objetó 2 Gbps de **Internet**, que se pagan cada mes.

#### Comandos
```bash
show interfaces GigabitEthernet1/0/5        ! velocidad, dúplex y errores
show interfaces status                      ! todos los puertos: a-1000, a-full
```

#### Dato para la defensa
"Los 2 Gbps eran de Internet y los bajamos a 100 Mbps. El 1 Gb/s es el cable interno: viene de fábrica y no cuesta más."

#### Referencias
- IEEE 802.3ab — 1000BASE-T

[[#Índice|Índice]]

---

### GPON (Fibra hasta el cliente)

| Campo | Valor |
|---|---|
| **Concepto** | Red de fibra óptica pasiva del operador hasta el cliente |
| **Capa TCP/IP** | 1. Acceso (física) |
| **Norma** | ITU-T G.984 |
| **En nuestra red** | Fibra de 100 Mbps de Juliaca (S) |

#### Resumen
GPON (*Gigabit-capable Passive Optical Network*) es la tecnología de la mayoría de los planes de fibra. Una fibra sale de la central del operador y se reparte entre varios clientes con divisores **pasivos** (sin energía). En el cliente, la [[#ONT (Optical Network Terminal)|ONT]] convierte la luz a Ethernet.

#### Explicación
| Pieza | Dónde está | Qué hace |
|---|---|---|
| **OLT** | Central del operador | Envía y recibe la luz de muchos clientes |
| **Divisor** (*splitter*) | En la calle | Reparte una fibra entre 32 o 64 clientes |
| **ONT** | En el cliente | Convierte la fibra a Ethernet |

La fibra total (unos 2,5 Gb/s de bajada y 1,25 Gb/s de subida) se **comparte** entre los clientes del divisor; el operador limita a cada uno a su plan. La distancia típica llega a unos 20 km.

#### En nuestra red
- Juliaca tiene fibra disponible: plan de 100 Mbps **con IP fija**, necesaria para recibir la VPN.
- **En el valle no hay fibra:** por eso la planta usa Starlink.
- La ONT va en el gabinete, conectada al UPS.

#### Dato para la defensa
"Juliaca usa fibra GPON con IP fija; en el valle no llega la fibra, por eso Starlink."

#### Referencias
- ITU-T G.984 — Gigabit-capable Passive Optical Networks

[[#Índice|Índice]]

---

## H

### HLD y LLD (Diseño de alto y bajo nivel)

| Campo | Valor |
|---|---|
| **Concepto** | Dos niveles de detalle para documentar una red |
| **Capa TCP/IP** | Fuera de las capas (documentación) |
| **HLD** | Página 1 del diagrama |
| **LLD** | Página 2 del diagrama |

#### Resumen
El **HLD** (*High-Level Design*) explica **qué** se hace y **por qué**: sedes, enlaces, función de cada parte. El **LLD** (*Low-Level Design*) explica **cómo** se configura: puertos, VLAN, direcciones, rutas y políticas.

#### Explicación
| | HLD | LLD |
|---|---|---|
| Para quién | Gerencia, docente, cliente | Quien instala y configura |
| Muestra | Arquitectura, capas, funciones, normas por nivel | Puertos, VLAN, IP, rutas, ACL, VPN, DHCP, UPS |
| Pregunta que responde | ¿Qué resuelve la red? | ¿Cómo se arma exactamente? |

#### En nuestra red
- **Página 1 (HLD):** arquitectura jerárquica de las dos sedes, la tabla "función del negocio → elemento de la red", las normas por nivel y las normas descartadas.
- **Página 2 (LLD):** puertos, direcciones, matriz de acceso, VPN, DHCP y UPS.
- **Página 3:** troubleshooting, con los puntos de falla E1 a E15.

#### Dato para la defensa
"El HLD responde qué y por qué; el LLD responde cómo. Uno se lee sin saber de redes; el otro sirve para configurar."

[[#Índice|Índice]]

---

### HSRP y VRRP (Gateway redundante)

| Campo | Valor |
|---|---|
| **Concepto** | Dos routers comparten un gateway virtual; si uno cae, el otro lo asume |
| **Capa TCP/IP** | 2. Internet |
| **Norma** | HSRP (Cisco, propietario) · VRRP RFC 9568 (abierto) |
| **Estado** | **No usado** |

#### Resumen
Las PCs tienen un solo gateway configurado. Si ese router cae, se quedan sin salida. Con HSRP o VRRP, dos routers responden a **una IP y una MAC virtuales**: uno trabaja (activo) y el otro espera (respaldo); si el activo cae, el otro toma la IP virtual en segundos.

#### Explicación
| | HSRP | VRRP |
|---|---|---|
| Fabricante | Cisco | Estándar abierto |
| Papeles | Activo y en espera | Maestro y respaldo |
| Elección | Mayor prioridad (100 por defecto) | Mayor prioridad |
| Detección | Mensajes *hello* periódicos | Anuncios periódicos |

Exige **dos routers** conectados a la misma red, cada uno con su enlace.

#### Por qué no aquí
Hay **un router por sede**; duplicarlo duplica el costo para unos 45 usuarios. Es un **riesgo aceptado** (E6), cubierto con la copia de la configuración en el servidor y el reemplazo del equipo. Si el router cae, la planta sigue comprando en la laptop.

#### Dato para la defensa
"HSRP necesita dos routers por sede. Aceptamos el riesgo de uno solo y lo cubrimos con copia de configuración y reemplazo."

#### Referencias
- RFC 9568 — Virtual Router Redundancy Protocol v3
- Cisco — Hot Standby Router Protocol

[[#Índice|Índice]]

---

## I

### ICMP (Internet Control Message Protocol)

| Campo | Valor |
|---|---|
| **Concepto** | Mensajes de control y diagnóstico de IP, como el ping |
| **Capa TCP/IP** | 2. Internet (viaja dentro de IP, protocolo 1) |
| **Norma** | RFC 792 |
| **En nuestra red** | La sonda [[#IP SLA (Sonda del enlace)\|IP SLA]] hace ping por el enlace principal; diagnóstico con ping y traceroute |

#### Resumen
IP entrega paquetes, pero no avisa si algo sale mal. ICMP es el canal de avisos: "destino inalcanzable", "se acabó el tiempo de vida", y la pregunta y respuesta del **ping**.

#### Explicación
| Tipo | Mensaje | Para qué |
|---|---|---|
| 8 | *Echo request* | El ping pregunta "¿estás?" |
| 0 | *Echo reply* | La respuesta "sí" |
| 3 | *Destination unreachable* | No hay ruta, o el puerto o el host no responden |
| 11 | *Time exceeded* | El TTL llegó a 0; traceroute lo usa para descubrir cada salto |

**Traceroute** envía paquetes con TTL 1, 2, 3…; cada router que descarta uno responde con "tiempo excedido", y así se ve el camino salto por salto.

Bloquear todo ICMP es un error común: se pierden el diagnóstico y algunos avisos necesarios, como el de "paquete demasiado grande" (ver [[#MSS (Maximum Segment Size)|MSS]]).

#### ¿Para qué se usa?
- Comprobar si un equipo responde (ping)
- Ver por dónde va un paquete (traceroute)
- Medir la calidad de un enlace (sondas)

#### En nuestra red
- La sonda IP SLA hace ping cada 10 s por la salida principal; si deja de responder, entra el 4G.
- En troubleshooting: ping al gateway, a la otra sede (`10.2.99.2`) y a Internet, para ubicar en qué capa falla.

#### Comandos
```bash
ping 10.2.99.2 source 10.1.40.2     ! ¿llega a la gestión de la planta por la VPN?
traceroute 8.8.8.8                   ! por dónde sale a Internet
```

#### Dato para la defensa
"El ping es ICMP: con él la sonda vigila el enlace principal y decide cuándo pasar al 4G."

#### Referencias
- RFC 792 — Internet Control Message Protocol

[[#Índice|Índice]]

---

### IKEv2 (Internet Key Exchange v2)

| Campo | Valor |
|---|---|
| **Concepto** | Protocolo que negocia los algoritmos y las claves de IPsec y crea las asociaciones de seguridad |
| **Capa TCP/IP** | 4. Aplicación (sobre UDP 500, y UDP 4500 al detectar NAT) |
| **Norma** | RFC 7296 |
| **En nuestra red** | La inicia SJO hacia `203.0.113.10` |

#### Resumen
Antes de cifrar, los dos routers tienen que ponerse de acuerdo: qué algoritmos usar, demostrar quién es cada uno y calcular las claves. Eso lo hace IKEv2. Después, [[#ESP (Encapsulating Security Payload)|ESP]] cifra los datos con esas claves.

#### Explicación
IKEv2 es más simple y robusto que IKEv1: con **cuatro mensajes** (dos intercambios) ya queda la VPN lista, trae la detección de NAT incorporada y comprueba que la otra punta sigue viva ([[#DPD (Dead Peer Detection)|DPD]]).

| Intercambio | Mensajes | Qué logra |
|---|---|---|
| `IKE_SA_INIT` | 2 | Algoritmos, Diffie-Hellman y detección de NAT |
| `IKE_AUTH` | 2 | Autenticación de las dos puntas y primera SA de ESP |
| `CREATE_CHILD_SA` | 2 | Nuevas SA o renovación de claves |
| `INFORMATIONAL` | 2 | Avisos, borrado de SA y comprobación de vida |

**Cómo se levanta la VPN, en seis pasos:**
1. **SJO llama:** envía `IKE_SA_INIT` a Juliaca por UDP 500, con sus algoritmos y el [[#Diffie-Hellman (Intercambio de claves)|Diffie-Hellman]].
2. **Detectan el NAT** (comparan direcciones con un hash) y pasan a UDP 4500 ([[#NAT-T (NAT Traversal)|NAT-T]]).
3. **Fase 1 (`IKE_AUTH`):** cada punta se autentica con la [[#PSK y X.509 (Autenticación de la VPN)|PSK o el certificado]]. Queda la SA IKE, el canal de control.
4. **Fase 2:** se crea la SA ESP, una por sentido, para el [[#Crypto ACL (Tráfico interesante)|tráfico interesante]].
5. **Viajan los datos:** cifrados en ESP, dentro de UDP 4500.
6. **Se mantiene vivo:** *keepalive* cada unos 20 s; si la otra punta deja de responder (DPD), SJO vuelve a llamar; las SA se renuevan antes de vencer.

#### Dónde falla
| Síntoma | Causa probable |
|---|---|
| No pasa del paso 1 | Juliaca no es alcanzable, o UDP 500/4500 bloqueado |
| Falla en el paso 3 | La PSK o los algoritmos no coinciden |
| Fase 2 arriba sin tráfico | El NAT traduce antes de cifrar (E4) |

#### Comandos
```bash
crypto ikev2 proposal PROP-CAC
 encryption aes-gcm-256
 prf sha384
 group 20
crypto ikev2 policy POL-CAC
 proposal PROP-CAC
crypto ikev2 nat keepalive 20          ! mantiene abierto el CGNAT
show crypto ikev2 sa                   ! fase 1: estado READY
show crypto ipsec sa                   ! fase 2: ¿suben los contadores encaps/decaps?
debug crypto ikev2                     ! ver la negociación paso a paso
```

#### Dato para la defensa
"IKEv2 negocia y ESP cifra. La planta inicia por UDP 500 y, al detectar el CGNAT, todo pasa a UDP 4500."

#### Referencias
- RFC 7296 — Internet Key Exchange Protocol Version 2

[[#Índice|Índice]]

---

### IP SLA (Sonda del enlace)

| Campo | Valor |
|---|---|
| **Concepto** | El router mide un enlace con pruebas periódicas, como pings |
| **Capa TCP/IP** | 2. Internet (usa ICMP) |
| **Tipo** | Función de Cisco IOS, no una norma |
| **En nuestra red** | Si deja de responder la salida principal, entra la ruta flotante al 4G |

#### Resumen
Una ruta estática no sabe si el operador "se cayó más allá" del cable: si el cable sigue conectado, la ruta sigue activa aunque no haya Internet. IP SLA hace un ping periódico a un destino en Internet; un **track** sigue el resultado y, si falla, **retira la ruta principal**.

#### Explicación
Tres piezas trabajan juntas:

| Pieza | Qué hace |
|---|---|
| `ip sla 1` | Envía un ping cada 10 s por la salida principal |
| `track 1` | Marca "arriba" o "abajo" según el resultado del ping |
| Ruta con `track 1` | Existe solo mientras el track esté arriba |

Cuando el track cae, la ruta principal desaparece y la [[#Ruta estática flotante (Floating Static Route)|flotante]] (AD 10) entra sola. Cuando el ping vuelve a responder, la principal regresa. IP SLA también puede medir latencia, pérdida y *jitter*.

#### En nuestra red
- En los dos routers, vigilando la fibra (Juliaca) y Starlink (planta).
- El mismo track dispara [[#EEM (Embedded Event Manager)|EEM]] en la planta, para apagar el Wi-Fi de productores en 4G.
- Cada cambio genera un mensaje de [[#Syslog|Syslog]]: TI se entera del paso al 4G (E1 y E2).

#### Comandos
```bash
ip sla 1
 icmp-echo <destino-en-Internet> source-interface GigabitEthernet0/0   ! sale por la WAN principal
 frequency 10
ip sla schedule 1 life forever start-time now
track 1 ip sla 1 reachability
ip route 0.0.0.0 0.0.0.0 <gateway-de-la-fibra> track 1   ! principal, AD 1
ip route 0.0.0.0 0.0.0.0 192.168.8.1 10                  ! flotante al 4G, AD 10
show ip sla statistics
show track 1
show ip route static
```

#### Dato para la defensa
"La sonda no mira si el cable está conectado, mira si realmente hay Internet. Si no hay, el router pasa solo al 4G."

#### Referencias
- Cisco IOS IP SLAs Configuration Guide

[[#Índice|Índice]]

---

### IPsec (Internet Protocol Security)

| Campo | Valor |
|---|---|
| **Concepto** | Conjunto de protocolos que protege los paquetes IP: cifra, comprueba la integridad y autentica el origen |
| **Capa TCP/IP** | 2. Internet |
| **Norma** | RFC 4301 (arquitectura) |
| **En nuestra red** | VPN site-to-site entre JUL-RT-01 y SJO-RT-01 |

#### Resumen
IPsec no es un solo protocolo, es una **arquitectura**: [[#IKEv2 (Internet Key Exchange v2)|IKEv2]] negocia las claves, [[#ESP (Encapsulating Security Payload)|ESP]] cifra los datos y [[#NAT-T (NAT Traversal)|NAT-T]] lo hace pasar por el CGNAT. Trabaja en la capa de Internet, así que protege **cualquier** aplicación sin que la aplicación lo sepa.

#### Explicación
IPsec da cuatro garantías:

| Garantía | Qué significa | Quién la da |
|---|---|---|
| Confidencialidad | Nadie lee los datos | AES en ESP |
| Integridad | Nadie los cambia sin que se note | GCM en ESP |
| Autenticación | Los datos vienen del otro router y no de un impostor | PSK o certificado en IKEv2 |
| Anti-replay | Nadie puede reenviar un paquete capturado | Número de secuencia de ESP |

Las piezas:

| Pieza | Norma | Función |
|---|---|---|
| IKEv2 | RFC 7296 | Negocia y autentica |
| ESP | RFC 4303 | Cifra y autentica cada paquete |
| AH | RFC 4302 | Solo autentica (no usado) |
| NAT-T | RFC 3948 | Atraviesa NAT dentro de UDP 4500 |
| [[#SA (Security Association)\|SA]] | RFC 4301 | El acuerdo de claves de cada sentido |

#### El escenario, fácil de contar
Un socio vende su café en la planta → la laptop registra la compra → esa compra debe llegar al servidor de Juliaca → entre las dos sedes solo hay Internet → se arma un **túnel cifrado**. Es como un **camión blindado** que viaja por la carretera pública: todos ven el camión, nadie ve la carga. La planta siempre llama, porque Starlink no tiene una IP que se pueda llamar.

#### Tres casos de uso
1. **Servidor interno:** el acopio está en JUL-SRV-01 (`10.1.40.2`), red privada no publicada.
2. **Administración remota:** SSH, SNMPv3 y Syslog hacia la planta, sin exponerlos en Internet.
3. **Sincronización:** compras del día, parcelas EUDR, caja y copias.

#### Cómo viaja una compra por las capas
La laptop de acopio de SJO envía una compra al servidor de Juliaca:

| Capa | Qué se agrega | Ejemplo |
|---|---|---|
| 4. Aplicación | Los datos de la compra | Socio, kilos, humedad, precio |
| 3. Transporte | Puerto del servicio | TCP hacia el sistema de acopio |
| 2. Internet | IP privadas | `10.2.30.25 → 10.1.40.2` |
| 2. Internet (VPN) | El router cifra todo en **ESP** | Paquete original completo dentro de ESP |
| 3. Transporte (NAT-T) | ESP dentro de **UDP 4500** | Para cruzar el CGNAT de Starlink |
| 2. Internet | IP públicas | `100.64.x.x → 203.0.113.10` |
| 1. Acceso a la red | Trama y señal | Ethernet hasta Starlink, radio al satélite |

En Juliaca se recorre al revés: se quita UDP, se descifra ESP y el paquete `10.2.30.25 → 10.1.40.2` llega al servidor como si las sedes estuvieran juntas.

#### Dato para la defensa
"IPsec es un camión blindado por la carretera pública: Internet ve el camión entre las IP públicas de los routers, pero no la compra que va adentro."

#### Referencias
- RFC 4301 — Security Architecture for the Internet Protocol
- NIST SP 800-77 Rev. 1 — Guide to IPsec VPNs

[[#Índice|Índice]]

---

## L

### LACP (Link Aggregation Control Protocol)

| Campo | Valor |
|---|---|
| **Concepto** | Une varios cables entre dos equipos en un solo enlace lógico |
| **Capa TCP/IP** | 1. Acceso (enlace) |
| **Norma** | IEEE 802.1AX (antes 802.3ad) · en Cisco: EtherChannel |
| **Estado** | **No usado** |

#### Resumen
Con LACP, dos o más cables entre dos switches funcionan como **uno solo**: suman capacidad y, si se corta un cable, los demás siguen. Sin LACP, [[#RSTP (Rapid Spanning Tree Protocol)|STP]] bloquearía todos los cables menos uno para evitar el bucle.

#### Explicación
- Los dos extremos negocian el grupo con mensajes LACP. Modos: **active** (propone) y **passive** (solo responde); al menos uno debe ser active.
- Hasta 8 enlaces activos por grupo.
- El tráfico se reparte **por flujo** (según direcciones o puertos), no paquete por paquete: una sola descarga no va más rápido que un cable.
- Cisco tiene además su protocolo propio, PAgP.

#### Por qué no aquí
Hay **un switch por sede**: no hay enlace entre switches que agrupar. El enlace de 1 Gb/s entre router y switch no se satura con unos 45 usuarios y 100 Mbps de Internet.

#### Cuándo sí
Con dos o más switches por sede, o un enlace entre switches que pase del 70–80 % de uso.

#### Dato para la defensa
"LACP une cables entre switches; con un switch por sede no hay qué unir."

#### Referencias
- IEEE 802.1AX — Link Aggregation

[[#Índice|Índice]]

---

## M

### Mbps y MB-s (Unidades de velocidad)

| Campo | Valor |
|---|---|
| **Concepto** | Unidades para medir la velocidad de transmisión |
| **Capa TCP/IP** | Fuera de las capas (unidades) |
| **Regla clave** | 1 byte = 8 bits |

#### Resumen
Los operadores venden en **megabits por segundo (Mbps)**; las descargas muestran **megabytes por segundo (MB/s)**. Se pasa de uno a otro dividiendo entre 8.

#### Explicación
| Término | Qué es | Ejemplo |
|---|---|---|
| **bit (b)** | La unidad mínima de información: 0 o 1 | — |
| **byte (B)** | 8 bits | Un archivo de 25 MB son 200 Mb |
| **Mbps** | Megabits **por segundo**: así venden los proveedores | Fibra de 100 Mbps |
| **MB/s** | Megabytes por segundo: lo que muestra una descarga | 100 Mbps ÷ 8 = 12,5 MB/s |
| **Gbps** | 1 000 Mbps | Los 2 Gbps de la versión 1 eran 2 000 Mbps |

- **Ojo con la b:** minúscula son bits; mayúscula, bytes.
- **Bajada y subida:** la bajada es lo que se recibe; la subida, lo que se envía (la propia imagen en una videollamada, la sincronización con el servidor). Muchos planes dan menos subida que bajada.

#### Ejemplo
Con 100 Mbps, un PDF de 25 MB (200 Mb) baja en unos **2 segundos**: 200 Mb ÷ 100 Mbps. En la práctica tarda un poco más, por las cabeceras de los protocolos y porque se comparte con otros usuarios.

#### Dato para la defensa
"100 Mbps son unos 12,5 MB/s: un PDF de 25 MB baja en unos 2 segundos."

Ver [[#Ancho de banda (Bandwidth)|Ancho de banda]] para el cálculo de la velocidad necesaria.

[[#Índice|Índice]]

---

### Modelo jerárquico (Hierarchical Network Model)

| Campo | Valor |
|---|---|
| **Concepto** | Divide la red en capas con funciones distintas: núcleo, distribución y acceso |
| **Capa TCP/IP** | Fuera de las capas (diseño) |
| **Origen** | Modelo de diseño de campus de Cisco |
| **En nuestra red** | Dos niveles por sede: [[#Núcleo colapsado (Collapsed Core)\|núcleo colapsado]] (router) y acceso (switch) |

#### Resumen
En lugar de conectar todo con todo, la red se ordena en niveles. Cada nivel tiene una función, y así la red es más fácil de entender, crecer y reparar.

#### Explicación
| Capa | Función | Ejemplos |
|---|---|---|
| **Núcleo** (*core*) | Transporte rápido entre partes de la red; sin filtros pesados | Switches de alta velocidad |
| **Distribución** | Políticas: enrutamiento entre VLAN, ACL, límites de cada área | Switches de capa 3, routers |
| **Acceso** | Conectar a los usuarios: puertos, PoE, Wi-Fi, seguridad de puerto | Switches de acceso, AP |

**Ventajas:** escalabilidad (se agrega un switch de acceso sin tocar lo demás), redundancia, seguridad por capas y una falla queda en su capa.

#### En nuestra red
Las tres capas no se justifican: con un switch por sede y unos 45 usuarios, el router hace de núcleo y distribución (**núcleo colapsado**) y el switch es el acceso. El diagrama (HLD) muestra las capas con colores y las normas de cada nivel.

#### Dato para la defensa
"Usamos el modelo jerárquico con núcleo colapsado: dos niveles por sede, porque tres capas serían sobredimensionar."

#### Referencias
- Cisco — Campus LAN and Wireless LAN Design Guide

[[#Índice|Índice]]

---

### MPLS (Multiprotocol Label Switching)

| Campo | Valor |
|---|---|
| **Concepto** | Red privada del operador que conecta las sedes de una empresa |
| **Capa TCP/IP** | 2. Internet (entre la capa de enlace y la de red; a veces se dice "capa 2,5") |
| **Norma** | RFC 3031 (arquitectura) · RFC 4364 (VPN de capa 3) |
| **Estado** | **No usado** |

#### Resumen
Con MPLS, el operador lleva el tráfico entre las sedes **por su propia red**, separado del de otros clientes, con calidad garantizada por contrato (SLA). No pasa por Internet.

#### Explicación
Los routers del operador no buscan la IP de destino en cada salto: ponen una **etiqueta** al paquete al entrar y la red lo conmuta por etiqueta hasta la otra sede. Así el operador separa a cada cliente en su propia VPN (L3VPN) y puede garantizar ancho de banda y latencia.

| | MPLS | IPsec sobre Internet |
|---|---|---|
| Por dónde va | Red privada del operador | Internet |
| Cifrado | No por sí mismo | Sí |
| Costo mensual | Alto | El Internet que ya se paga |
| Disponibilidad | Donde el operador tenga red | Donde haya Internet |

#### Por qué no aquí
Cuesta mucho más cada mes y **no llega al valle**. IPsec sobre Internet usa la conexión que ya se paga y además cifra.

#### Dato para la defensa
"MPLS es caro y no llega a San Juan del Oro; IPsec usa el Internet que ya existe y cifra."

#### Referencias
- RFC 4364 — BGP/MPLS IP Virtual Private Networks

[[#Índice|Índice]]

---

### MSS (Maximum Segment Size)

| Campo | Valor |
|---|---|
| **Concepto** | Tamaño máximo de datos que lleva un segmento TCP |
| **Capa TCP/IP** | 3. Transporte |
| **Valor normal** | 1 460 bytes (1 500 de MTU − 20 de IP − 20 de TCP) |
| **En nuestra red** | Se ajusta a unos 1 360 bytes por las cabeceras de IPsec y NAT-T |

#### Resumen
Ethernet lleva paquetes de hasta **1 500 bytes** (MTU). La VPN agrega cabeceras (la IP nueva, ESP, UDP de NAT-T), y un paquete que ya medía 1 500 deja de caber. Ajustar el MSS hace que las PCs envíen segmentos TCP más pequeños desde el inicio, para que quepan en el túnel.

#### Explicación
| Parte | Bytes aproximados |
|---|---|
| MTU de Ethernet | 1 500 |
| IP + TCP del paquete original | 40 |
| Cabeceras agregadas por IPsec en túnel con NAT-T | ~50 a 80 |
| MSS seguro | ~1 360 |

Si no se ajusta, los paquetes grandes deben fragmentarse o se descartan. El aviso de "demasiado grande" es un mensaje [[#ICMP (Internet Control Message Protocol)|ICMP]], y si algún equipo en el camino lo bloquea, la conexión se cuelga sin error claro (*agujero negro de MTU*).

**Síntoma típico:** la VPN está arriba y el ping funciona (los pings son pequeños), pero los archivos grandes o algunas páginas del servidor se cuelgan.

#### En nuestra red
Se ajusta en las subinterfaces internas de los dos routers. Sirve como falla extra en troubleshooting: "la VPN funciona a medias".

#### Comandos
```bash
interface GigabitEthernet0/1.30
 ip tcp adjust-mss 1360          ! el router reescribe el MSS al abrir la conexión
ping 10.1.40.2 size 1500 df-bit  ! prueba: ¿pasa un paquete grande sin fragmentar?
```

#### Dato para la defensa
"Si el ping pasa pero los archivos se cuelgan, es el MSS: las cabeceras de la VPN hacen que el paquete no quepa en 1 500 bytes."

#### Referencias
- Cisco — Resolve IP Fragmentation, MTU, MSS, and PMTUD Issues with GRE and IPsec

[[#Índice|Índice]]

---

## N

### NAT y PAT (Network Address Translation)

| Campo | Valor |
|---|---|
| **Concepto** | Traduce direcciones privadas a una IP pública; PAT usa los puertos para que muchos equipos compartan una sola IP |
| **Capa TCP/IP** | 2. Internet (NAT) y 3. Transporte (PAT, por los puertos) |
| **Norma** | RFC 3022 |
| **En nuestra red** | En cada router, **solo hacia Internet** |

#### Resumen
Las direcciones privadas (`10.x`) no salen a Internet. El router cambia la dirección de origen por su IP pública al salir y la devuelve al regresar. Con **PAT** (*overload*), además cambia el puerto, y así **cientos de equipos comparten una sola IP pública**.

#### Explicación
| Tipo | Cómo traduce | Uso |
|---|---|---|
| Estático | Una privada ↔ una pública, siempre | Publicar un servidor |
| Dinámico | Privadas ↔ un grupo de públicas | Poco usado hoy |
| **PAT** (*overload*) | Muchas privadas ↔ una pública, distinguidas por puerto | El de casi toda empresa y hogar |

El router guarda una **tabla de traducciones**. Ejemplo: `10.1.10.20:51000 → 203.0.113.10:62001`. Cuando vuelve la respuesta al puerto 62001, sabe que es para `10.1.10.20:51000`.

Términos de Cisco: *inside local* (la IP privada), *inside global* (la pública que la representa).

**Orden con la VPN:** en el router, el NAT se evalúa **antes** que el cifrado. Si el tráfico hacia la otra sede se traduce, ya no coincide con la [[#Crypto ACL (Tráfico interesante)|crypto ACL]] y sale a Internet sin cifrar.

#### En nuestra red
- PAT en cada router hacia Internet.
- **Excepción:** el tráfico `10.1 ↔ 10.2` se **excluye** del NAT con un `deny` en la ACL de NAT. Si falta, la fase 2 está arriba pero no pasa nada (E4).

#### Comandos
```bash
interface GigabitEthernet0/1.10
 ip nat inside                                         ! cada subinterfaz interna
interface GigabitEthernet0/0
 ip nat outside                                        ! la WAN (fibra)
ip access-list extended NAT-JUL
 deny   ip 10.1.0.0 0.0.255.255 10.2.0.0 0.0.255.255   ! hacia la planta: sin NAT
 permit ip 10.1.0.0 0.0.255.255 any                    ! hacia Internet: con NAT
ip nat inside source list NAT-JUL interface GigabitEthernet0/0 overload
show ip nat translations
show ip nat statistics
```

#### Dato para la defensa
"El tráfico entre sedes se excluye del NAT: si se traduce antes de cifrar, ya no coincide con la VPN y no entra al túnel."

#### Referencias
- RFC 3022 — Traditional IP Network Address Translator

[[#Índice|Índice]]

---

### NAT-T (NAT Traversal)

| Campo | Valor |
|---|---|
| **Concepto** | Mete los paquetes ESP dentro de UDP para que atraviesen NAT y CGNAT |
| **Capa TCP/IP** | 3. Transporte (UDP 4500) |
| **Norma** | RFC 3948 (encapsulación en UDP) · la detección de NAT está en IKEv2 (RFC 7296) |
| **En nuestra red** | Obligatorio por el CGNAT de Starlink y del 4G |

#### Resumen
ESP es el protocolo IP 50 y **no tiene puertos**. El NAT necesita puertos para saber a qué cliente devolver cada paquete, así que descarta ESP o lo confunde. NAT-T le pone una cabecera **UDP 4500** al ESP: para el NAT, es un paquete UDP más.

#### Explicación
1. En `IKE_SA_INIT`, cada router envía un hash de su IP y su puerto. Si al otro lado el hash no coincide, hay un NAT en el camino.
2. Desde ese momento, IKE y ESP viajan por **UDP 4500**.
3. Cada unos 20 s, el router detrás del NAT envía un ***keepalive*** de 1 byte para que el CGNAT no borre la traducción por inactividad.

**Ojo:** NAT-T resuelve que el túnel **cruce** el CGNAT, no que Juliaca pueda **llamar** a la planta. Hace falta una IP pública en al menos un extremo: la fija de Juliaca.

#### En nuestra red
- Juliaca debe tener abiertos **UDP 500 y 4500** hacia su IP fija.
- Si un operador bloquea UDP 4500, la VPN no levanta: se ve en el paso 1 o 2 de IKEv2.

#### Dato para la defensa
"NAT-T mete ESP en UDP 4500 para que cruce el CGNAT; el keepalive cada 20 s mantiene abierto el camino."

#### Referencias
- RFC 3948 — UDP Encapsulation of IPsec ESP Packets

[[#Índice|Índice]]

---

### NTP (Network Time Protocol)

| Campo | Valor |
|---|---|
| **Concepto** | Sincroniza la hora de los equipos por la red |
| **Capa TCP/IP** | 4. Aplicación (UDP 123) |
| **Norma** | RFC 5905 (NTPv4) |
| **En nuestra red** | Cada router toma la hora de Internet y la da a los equipos de su sede |

#### Resumen
Cada equipo tiene un reloj que se adelanta o atrasa. NTP los corrige contra servidores de hora precisos, con un error de milisegundos. Sin la misma hora en todos, los registros no se pueden ordenar ni usar como prueba.

#### Explicación
NTP se organiza en **estratos**:

| Estrato | Qué es |
|---|---|
| 0 | La fuente: reloj atómico o GPS |
| 1 | Servidor conectado directamente a la fuente |
| 2, 3… | Servidores que se sincronizan con el estrato anterior |
| 16 | "No sincronizado" |

El cliente mide cuánto tarda la consulta en ir y volver y compensa ese retardo. Así, aunque la respuesta tarde, el reloj queda bien ajustado.

#### ¿Para qué se usa?
- Que los mensajes de [[#Syslog|Syslog]] de todos los equipos se puedan ordenar
- Que el video tenga la hora correcta
- Que funcionen los certificados (que tienen fecha de vencimiento) y los registros de auditoría

#### En nuestra red
- Los routers toman la hora de servidores NTP de Internet y la entregan a su sede; zona horaria de Lima (UTC−5).
- **Por qué importa al negocio:** sin la hora correcta, el video del almacén no sirve para aclarar un reclamo de peso, y no se puede reconstruir qué pasó primero en una falla.

#### Comandos
```bash
clock timezone PET -5
ntp server <servidor-NTP>
show ntp status            ! ¿sincronizado? ¿estrato?
show clock
```

#### Dato para la defensa
"NTP pone la misma hora en todos los equipos; sin eso, el video y el Syslog no sirven como evidencia."

#### Referencias
- RFC 5905 — Network Time Protocol Version 4

[[#Índice|Índice]]

---

### Núcleo colapsado (Collapsed Core)

| Campo | Valor |
|---|---|
| **Concepto** | El núcleo y la distribución del modelo jerárquico en un mismo equipo |
| **Capa TCP/IP** | Fuera de las capas (diseño) |
| **En nuestra red** | El router-firewall de cada sede hace de núcleo, distribución y borde WAN; el switch es el acceso |

#### Resumen
El [[#Modelo jerárquico (Hierarchical Network Model)|modelo jerárquico]] completo tiene tres capas. En redes pequeñas, el núcleo y la distribución se juntan en un solo equipo: es un **núcleo colapsado** (diseño de dos niveles).

#### Explicación
| Diseño | Cuándo conviene |
|---|---|
| Tres capas | Campus grandes: varios edificios, cientos o miles de usuarios |
| **Núcleo colapsado** (dos niveles) | Oficinas y sedes pequeñas o medianas |

El equipo central concentra el enrutamiento entre VLAN, las políticas (firewall, ACL, NAT), el DHCP y la salida WAN. Si la red crece, se agregan switches de acceso colgando de él sin tocar lo demás.

#### En nuestra red
- JUL-RT-01 y SJO-RT-01 son el gateway `.1` de cada VLAN, el firewall, el NAT, el DHCP, el extremo de la VPN y el punto de salida a Internet y al 4G.
- Con un switch por sede y unos 45 usuarios, tres capas no se justifican.
- Es lo que dice el diagrama: "NÚCLEO COLAPSADO Y PERÍMETRO (L3)" y "ACCESO (L2)".

#### Dato para la defensa
"El router hace núcleo y distribución, y el switch es el acceso. Es el modelo jerárquico a la medida de una cooperativa de 45 usuarios."

[[#Índice|Índice]]

---

### NVR (Network Video Recorder)

| Campo | Valor |
|---|---|
| **Concepto** | Grabador de las cámaras IP |
| **Capa TCP/IP** | Fuera de las capas (equipo final) |
| **Estándar de cámaras** | ONVIF (foro de la industria) |
| **En nuestra red** | JUL-NVR-01 (4 cámaras, `10.1.60.2`) y SJO-NVR-01 (8 cámaras, `10.2.60.2`), VLAN 60 |

#### Resumen
El NVR recibe el video de las cámaras por la red, lo graba en su disco y permite verlo en vivo o revisar grabaciones. A diferencia de un DVR (cámaras analógicas), trabaja con cámaras IP.

#### Explicación
- Las cámaras comprimen el video (H.264 o H.265) y lo envían al NVR.
- Muchos NVR traen **puertos PoE propios**: alimentan a las cámaras y las ponen en una **red interna** del grabador, separada de la red de la empresa.
- El espacio de disco define cuántos días de grabación se guardan.

#### En nuestra red
- Las cámaras van al PoE del NVR, que les da IP fija en su red interna: **no pasan por el router ni por el DHCP**, y desde la red solo se ve el NVR.
- Graba en local: **no consume Internet**, salvo cuando alguien mira el video a distancia por la VPN.
- **Para el negocio:** cuidar el café almacenado y aclarar reclamos de peso en la balanza.
- No va al UPS: el video se corta con la luz, y la conexión dura de 20 a 30 minutos.

#### Dato para la defensa
"Las cámaras cuelgan del NVR, no del switch: no ocupan puertos ni direcciones de la red, y el video no usa Internet."

[[#Índice|Índice]]

---

## O

### ONT (Optical Network Terminal)

| Campo | Valor |
|---|---|
| **Concepto** | Equipo del operador que convierte la fibra óptica a Ethernet |
| **Capa TCP/IP** | 1. Acceso (física) |
| **Norma** | Parte de GPON, ITU-T G.984 |
| **En nuestra red** | En el gabinete de Juliaca, con UPS, en **modo bridge** |

#### Resumen
La ONT es el extremo de la fibra en el cliente. Recibe la luz de la red [[#GPON (Fibra hasta el cliente)|GPON]] y entrega un puerto Ethernet. Muchas ONT además hacen de router (NAT y Wi-Fi), y eso puede estorbar.

#### Explicación
| Modo | Qué hace la ONT | Consecuencia |
|---|---|---|
| **Router** | NAT, DHCP y Wi-Fi propios | Si detrás hay otro router: **doble NAT** |
| **Bridge** | Solo convierte fibra a Ethernet | La IP pública queda en nuestro router |

Con doble NAT, la IP fija quedaría en la ONT y no en nuestro router: las conexiones entrantes, como la VPN, llegarían a la ONT y no pasarían.

#### En nuestra red
En modo bridge, la IP fija `203.0.113.10` queda directamente en JUL-RT-01, que recibe la VPN en UDP 500 y 4500. El modo se pide al operador al contratar.

#### Dato para la defensa
"La ONT va en bridge para evitar doble NAT: la IP fija tiene que estar en nuestro router para recibir la VPN."

[[#Índice|Índice]]

---

### OSPF (Open Shortest Path First)

| Campo | Valor |
|---|---|
| **Concepto** | Protocolo de enrutamiento dinámico de estado de enlace |
| **Capa TCP/IP** | 2. Internet (protocolo IP 89) |
| **Norma** | RFC 2328 (OSPFv2) |
| **Estado** | **No usado** |

#### Resumen
Con OSPF los routers se cuentan qué enlaces tienen, cada uno arma el mapa completo de la red y calcula el mejor camino con el algoritmo de **Dijkstra**. Si un enlace cae, recalculan solos.

#### Explicación
- **Vecinos:** los routers se descubren con mensajes *hello* (cada 10 s; si no hay respuesta en 40 s, el vecino se da por caído).
- **Costo:** cada enlace tiene un costo (ancho de banda de referencia ÷ ancho de banda del enlace); gana el camino de menor costo total.
- **Áreas:** la red se divide en áreas, con el área 0 como columna vertebral, para que el cálculo no crezca sin control.
- **Distancia administrativa:** 110.

#### Por qué no aquí
Dos sedes y **un solo camino** entre ellas: no hay rutas que calcular. Bastan rutas estáticas y una [[#Ruta estática flotante (Floating Static Route)|flotante]] al 4G. Además, OSPF sobre IPsec exige túneles con interfaz (VTI o GRE), más complejidad sin beneficio.

#### Cuándo sí
Con cuatro o más sedes y caminos redundantes entre ellas.

#### Dato para la defensa
"OSPF calcula caminos; con dos sedes y un solo camino no hay nada que calcular."

#### Referencias
- RFC 2328 — OSPF Version 2

[[#Índice|Índice]]

---

## P

### Peer dinámico (Dynamic Peer)

| Campo | Valor |
|---|---|
| **Concepto** | Punta de la VPN de la que no se conoce la IP de antemano |
| **Capa TCP/IP** | 4. Aplicación (configuración de IKEv2) |
| **En nuestra red** | Juliaca acepta a SJO como peer dinámico |

#### Resumen
En una VPN normal, cada router tiene escrita la IP pública del otro. La planta no tiene una IP fija ni pública: está detrás de CGNAT y su dirección puede cambiar. Por eso Juliaca no la espera en una IP concreta: **acepta la llamada desde cualquier IP** y la reconoce por su **identidad**.

#### Explicación
| | Peer estático | Peer dinámico |
|---|---|---|
| Se configura | La IP del otro router | Una identidad (nombre o correo IKE) y su credencial |
| Quién puede iniciar | Cualquiera de los dos | Solo el lado dinámico |
| Uso típico | Dos sedes con IP fija | Sede con IP cambiante o detrás de CGNAT |

La seguridad no depende de la IP sino de la [[#PSK y X.509 (Autenticación de la VPN)|PSK o el certificado]]: aunque cualquiera pueda intentar conectarse, solo entra quien tiene la credencial correcta.

#### En nuestra red
- SJO-RT-01 tiene escrita la IP de Juliaca (`203.0.113.10`) y siempre inicia.
- JUL-RT-01 tiene un perfil que acepta la identidad de SJO desde cualquier IP.
- Si la planta cambia de IP (Starlink o 4G), la VPN se vuelve a levantar sin tocar la configuración de Juliaca.

#### Comandos
```bash
crypto ikev2 profile PERFIL-SJO
 match identity remote fqdn sjo.cac.ejemplo   ! reconoce a la planta por su nombre
 authentication remote pre-share
 authentication local pre-share
```

#### Dato para la defensa
"Juliaca no conoce la IP de la planta: la reconoce por su identidad y su clave. Por eso la planta puede llamar desde Starlink o desde el 4G."

#### Referencias
- RFC 7296 — IKEv2 (identificadores IKE)

[[#Índice|Índice]]

---

### PoE y PoE+ (Power over Ethernet)

| Campo | Valor |
|---|---|
| **Concepto** | Energía eléctrica por el mismo cable de red |
| **Capa TCP/IP** | 1. Acceso (física) |
| **Normas** | PoE IEEE 802.3af · PoE+ IEEE 802.3at · PoE++ IEEE 802.3bt |
| **En nuestra red** | El switch alimenta los AP (PoE+); el NVR alimenta sus cámaras (PoE) |

#### Resumen
Con PoE, un solo cable lleva datos y energía: el equipo no necesita un enchufe cerca. El que entrega la energía es el **PSE** (switch o NVR) y el que la recibe es el **PD** (AP, cámara, teléfono IP).

#### Explicación
| Norma | Nombre | Potencia por puerto (en el switch) | Uso típico |
|---|---|---|---|
| 802.3af | PoE | 15,4 W | Cámaras, teléfonos IP |
| 802.3at | PoE+ | 30 W | Access points Wi-Fi 6 |
| 802.3bt | PoE++ | 60 a 90 W | Cámaras motorizadas, pantallas |

Antes de enviar energía, el switch **detecta** si el equipo es compatible, así no daña una PC conectada por error. Cada switch tiene un **presupuesto total** de potencia: la suma de lo que consumen todos los equipos PoE no puede superarlo.

#### ¿Para qué se usa?
- Instalar AP y cámaras en techos o paredes sin enchufe
- Respaldar con un solo UPS todos los equipos alimentados por el switch

#### En nuestra red
- Los AP se alimentan del switch: **quedan respaldados por el UPS a través del switch**, sin un UPS propio.
- Las cámaras se alimentan del NVR: no ocupan puertos del switch.
- En el diagrama, el switch dice "PoE para los AP".

#### Dato para la defensa
"Los AP toman energía del switch por PoE+, y como el switch está en el UPS, el Wi-Fi sigue en un corte de luz."

#### Referencias
- IEEE 802.3af / 802.3at / 802.3bt

[[#Índice|Índice]]

---

### PortFast

| Campo | Valor |
|---|---|
| **Concepto** | El puerto de un equipo final empieza a reenviar al instante, sin esperar a STP |
| **Capa TCP/IP** | 1. Acceso (enlace) |
| **Otro nombre** | En RSTP: puerto de borde (*edge port*) |
| **En nuestra red** | Todos los puertos de acceso, junto con [[#BPDU Guard\|BPDU Guard]] |

#### Resumen
Cuando se conecta algo a un puerto, [[#RSTP (Rapid Spanning Tree Protocol)|STP]] primero comprueba que no se forme un bucle, y eso puede tardar. En un puerto donde **solo** va una PC, una impresora o un AP no puede haber bucle: PortFast salta esa espera.

#### Explicación
Sin PortFast, en el STP clásico un puerto pasaba unos 30 s escuchando y aprendiendo antes de reenviar. En ese tiempo, la PC puede pedir DHCP, no recibir respuesta y quedarse sin IP. Con PortFast el puerto reenvía de inmediato.

**Regla:** PortFast **solo** en puertos de equipos finales, nunca en enlaces entre switches. Por eso se acompaña de BPDU Guard: si en ese puerto aparece un switch, se apaga.

#### Comandos
```bash
interface range GigabitEthernet1/0/4 - 39   ! equipos finales; Gi1/0/1-3 son troncales
 switchport mode access
 spanning-tree portfast
 spanning-tree bpduguard enable
show spanning-tree interface GigabitEthernet1/0/5 detail   ! "portfast" activo
```

#### Dato para la defensa
"PortFast hace que la PC trabaje al instante; BPDU Guard la protege si alguien conecta un switch en ese puerto."

#### Referencias
- Cisco — Using PortFast and Other Commands to Fix Workstation Startup Connectivity Delays

[[#Índice|Índice]]

---

### PSK y X.509 (Autenticación de la VPN)

| Campo | Valor |
|---|---|
| **Concepto** | Formas de demostrar la identidad de cada punta de la VPN |
| **Capa TCP/IP** | 4. Aplicación (fase 1 de IKEv2) |
| **Normas** | PSK: RFC 7296 · X.509: RFC 5280 |
| **En nuestra red** | Cualquiera de las dos; la recomendada para dos sedes es una PSK larga |

#### Resumen
En la fase 1 de IKEv2, cada router tiene que demostrar que es quien dice ser. Hay dos formas: una **clave precompartida** (PSK), igual en los dos routers, o un **certificado digital** X.509, firmado por una autoridad de confianza.

#### Explicación
| | PSK | Certificado X.509 |
|---|---|---|
| Qué es | Una clave secreta igual en las dos puntas | Un documento digital con la clave pública del equipo, firmado por una autoridad (CA) |
| Ventaja | Simple de configurar | Más seguro; cada equipo tiene su propia identidad; se puede revocar |
| Desventaja | Si se filtra, hay que cambiarla en las dos puntas | Necesita una CA y renovar los certificados |
| Conviene | Pocas sedes | Muchas sedes o usuarios |

La PSK **nunca viaja** por la red: cada router demuestra que la conoce calculando un valor con ella.

#### En nuestra red
- Con dos sedes, una **PSK larga** (más de 20 caracteres, aleatoria) es suficiente; se guarda fuera del diagrama.
- Si la cooperativa abre más acopios, conviene pasar a certificados.
- Si la PSK no coincide, la VPN falla en el paso 3 de [[#IKEv2 (Internet Key Exchange v2)|IKEv2]].

#### Dato para la defensa
"Con dos sedes basta una clave precompartida larga; con más sedes pasaríamos a certificados X.509."

#### Referencias
- RFC 7296 — IKEv2 · RFC 5280 — Internet X.509 Public Key Infrastructure Certificate

[[#Índice|Índice]]

---

## R

### Router-on-a-stick (Subinterfaces 802.1Q)

| Campo | Valor |
|---|---|
| **Concepto** | El router enruta entre VLAN usando una subinterfaz por VLAN sobre un solo cable troncal |
| **Capa TCP/IP** | 2. Internet (enrutamiento entre VLAN) |
| **Norma** | IEEE 802.1Q (etiquetas en el troncal) |
| **En nuestra red** | JUL-RT-01 y SJO-RT-01: cada subinterfaz es el gateway `.1` de su VLAN |

#### Resumen
Las VLAN están separadas: para pasar de una a otra hace falta un router. En lugar de usar un cable por VLAN, se usa **un solo cable troncal** entre el switch y el router, y en el router se crea una **subinterfaz lógica** por VLAN.

#### Explicación
1. Una PC de la VLAN 10 envía un paquete a su gateway (`10.1.10.1`).
2. El switch lo manda al router por el troncal, con la etiqueta de la VLAN 10.
3. El router lo recibe en la subinterfaz `.10`, revisa el firewall y la ruta, y lo devuelve por el mismo cable con la etiqueta de la VLAN de destino.

| Opción | Cuándo conviene |
|---|---|
| **Router-on-a-stick** | Redes pequeñas: el tráfico entre VLAN es poco |
| Switch de capa 3 (SVI) | Mucho tráfico entre VLAN: el switch enruta a velocidad de hardware |

**Límite:** todo el tráfico entre VLAN comparte el mismo cable (1 Gb/s). Con unos 45 usuarios, sobra.

#### En nuestra red
- Todo paso entre VLAN cruza el router, y por eso cruza su [[#Firewall con estado (Stateful Firewall)|firewall]]: es justo lo que queremos.
- Un switch de capa 3 sería sobredimensionar.

#### Comandos
```bash
interface GigabitEthernet0/1                ! el troncal hacia JUL-SW-01 Gi1/0/1
 no shutdown
interface GigabitEthernet0/1.10
 encapsulation dot1Q 10
 ip address 10.1.10.1 255.255.255.224       ! /27, administración de Juliaca
interface GigabitEthernet0/1.999
 encapsulation dot1Q 999 native             ! nativa, sin IP ni equipos
show ip interface brief                     ! una línea por subinterfaz
```

#### Dato para la defensa
"Las VLAN se comunican a través del router, y así todo pasa por el firewall. Un switch de capa 3 sería sobredimensionar."

#### Referencias
- IEEE 802.1Q · Cisco — Inter-VLAN Routing

[[#Índice|Índice]]

---

### RSTP (Rapid Spanning Tree Protocol)

| Campo | Valor |
|---|---|
| **Concepto** | Evita los bucles en la capa 2 bloqueando enlaces redundantes |
| **Capa TCP/IP** | 1. Acceso (enlace) |
| **Norma** | IEEE 802.1w, hoy dentro de IEEE 802.1Q · en Cisco: Rapid PVST+ (una instancia por VLAN) |
| **En nuestra red** | Activo por defecto, **sin raíz configurada** |

#### Resumen
Con dos caminos entre switches se forma un **bucle**: las tramas de broadcast dan vueltas sin fin (**tormenta de broadcast**) y la red se cae en segundos. STP bloquea uno de los caminos y lo deja de reserva. **RSTP** hace lo mismo, pero se recupera en segundos; el STP clásico (802.1D) tardaba de 30 a 50.

#### Explicación
1. **Elección de la raíz:** los switches intercambian BPDU cada 2 s. Gana el de menor **Bridge ID** (prioridad, 32 768 por defecto, más la MAC).
2. **Papeles de los puertos:**

| Papel | Qué hace |
|---|---|
| Raíz | El mejor camino hacia el switch raíz |
| Designado | El que reenvía en cada segmento |
| Alterno | Bloqueado; reemplazo inmediato si cae el raíz |
| Borde (*edge*) | Puerto de equipo final ([[#PortFast\|PortFast]]) |

3. **Estados:** descartando, aprendiendo y reenviando.

#### Por qué no configuramos raíz
Lo corrigió el docente (video, minuto 07:28): "¿dónde está un tercer switch que está haciendo loop para que él sea la raíz?". Con **un switch por sede**, ese switch ya es raíz de sí mismo y el router no participa en STP. Configurarla sería un comando sin función.

#### Por qué sigue activo
Un bucle también puede aparecer **por error humano** (E9): alguien une dos tomas de pared o conecta un switch doméstico mal cableado.

| Protección | Qué hace | Costo |
|---|---|---|
| RSTP activo, sin configurar | Si aparece un bucle, bloquea un puerto | Ninguno: viene de fábrica |
| [[#PortFast\|PortFast]] | La PC trabaja al instante | Una línea |
| [[#BPDU Guard\|BPDU Guard]] | Apaga el puerto que recibe un BPDU | Una línea |

**Cuándo sí se configura la raíz:** con dos o más switches unidos por enlaces redundantes; se elige como raíz el switch central, para que el camino bloqueado sea el de reserva.

#### Comandos
```bash
spanning-tree mode rapid-pvst
show spanning-tree summary
show spanning-tree vlan 10          ! quién es la raíz y el papel de cada puerto
```

#### Dato para la defensa
"Con un switch por sede no hay bucle por diseño, así que no configuramos raíz. RSTP queda activo, con PortFast y BPDU Guard, por si alguien crea un bucle por error."

#### Referencias
- IEEE 802.1Q-2022 (incluye RSTP) · Cisco — Understanding Rapid Spanning Tree Protocol (802.1w)

[[#Índice|Índice]]

---

### Ruta estática flotante (Floating Static Route)

| Campo | Valor |
|---|---|
| **Concepto** | Ruta de respaldo con una [[#Distancia administrativa (Administrative Distance)\|distancia administrativa]] mayor que la principal |
| **Capa TCP/IP** | 2. Internet |
| **En nuestra red** | Por defecto: fibra o Starlink (AD 1); flotante: 4G (AD 10) |

#### Resumen
Una ruta estática se escribe a mano. Una **flotante** es una segunda ruta al mismo destino con AD más alta: mientras la principal existe, la flotante "flota" escondida y no aparece en la tabla. Cuando la principal desaparece, la flotante entra sola.

#### Explicación
| Ruta | Destino | Siguiente salto | AD | Estado normal |
|---|---|---|---|---|
| Principal | `0.0.0.0/0` | Gateway de la fibra o de Starlink | 1 | En uso |
| Flotante | `0.0.0.0/0` | Router 4G (`192.168.8.1` en Juliaca) | 10 | Escondida |

Una ruta estática sola solo desaparece si se cae la interfaz. Si el cable sigue conectado pero el operador no responde, la ruta seguiría activa. Por eso se combina con [[#IP SLA (Sonda del enlace)|IP SLA]]: la sonda retira la principal cuando ya no hay Internet.

#### ¿Para qué se usa?
- Respaldo de Internet sin protocolos de enrutamiento
- Respaldo de un enlace entre sedes

#### En nuestra red
Es el paso al 4G en las dos sedes (E1 y E2). Cuando vuelve la fibra o Starlink, la principal regresa y el 4G vuelve a quedar escondido.

#### Comandos
```bash
ip route 0.0.0.0 0.0.0.0 <gateway-de-la-fibra> track 1
ip route 0.0.0.0 0.0.0.0 192.168.8.1 10
show ip route 0.0.0.0           ! cuál está en uso ahora
```

#### Dato para la defensa
"No usamos OSPF: dos rutas estáticas, la del 4G con AD 10, y una sonda que decide cuándo pasar."

#### Referencias
- Cisco — Configuring a Floating Static Route

[[#Índice|Índice]]

---

## S

### SA (Security Association)

| Campo | Valor |
|---|---|
| **Concepto** | Acuerdo de una sola dirección sobre algoritmos y claves entre las dos puntas de IPsec |
| **Capa TCP/IP** | 2. Internet (IPsec) |
| **Norma** | RFC 4301 |
| **En nuestra red** | Una SA IKE (control) y un par de SA ESP (una por sentido) |

#### Resumen
Una SA es el "contrato" que acuerdan los dos routers: qué algoritmo usar, con qué claves y por cuánto tiempo. Se identifica con un número llamado **SPI**, que va en cada paquete ESP para que el otro router sepa qué claves usar.

#### Explicación
| SA | Para qué | Sentido |
|---|---|---|
| **SA IKE** | Canal de control: negociar, renovar, avisar | Bidireccional |
| **SA ESP** (*child SA*) | Cifrar los datos | Una por sentido: SJO → JUL y JUL → SJO |

Cada SA guarda: SPI, algoritmos, claves, número de secuencia y **tiempo de vida**. Antes de que venza, IKEv2 crea una nueva (renovación de claves), sin cortar el tráfico. Valores típicos: la SA IKE dura horas (por ejemplo, 24 h) y la SA ESP, menos (por ejemplo, 1 h).

#### En nuestra red
`show crypto ipsec sa` muestra las dos SA ESP con sus SPI y los contadores `encaps` (paquetes cifrados enviados) y `decaps` (recibidos y descifrados). Si uno sube y el otro no, el problema está en un sentido.

#### Dato para la defensa
"Hay una SA por sentido: si los contadores suben solo en uno, sabemos de qué lado está el problema."

#### Referencias
- RFC 4301 — Security Architecture for the Internet Protocol

[[#Índice|Índice]]

---

### SNMPv3 (Simple Network Management Protocol)

| Campo | Valor |
|---|---|
| **Concepto** | El servidor de monitoreo pregunta a cada equipo cómo está; el equipo puede avisar por su cuenta (*traps*) |
| **Capa TCP/IP** | 4. Aplicación |
| **Norma** | RFC 3411 a 3418 · UDP 161 (consultas) y 162 (*traps*) |
| **En nuestra red** | Zabbix o LibreNMS en JUL-SRV-01 (`10.1.40.2`), hacia routers, switches, AP y NVR de las dos sedes |

#### Resumen
Con SNMP el servidor **pregunta**; con [[#Syslog|Syslog]] el equipo **avisa**. SNMP es el médico que pasa visita y toma el pulso cada pocos minutos; Syslog es el timbre que el paciente toca cuando le pasa algo. Se usan juntos.

#### Explicación
| Pieza | Qué es |
|---|---|
| **Gestor** | El servidor de monitoreo: consulta y arma gráficos y alertas |
| **Agente** | El programa dentro de cada equipo que responde |
| **MIB** | La "base de datos" del agente: puertos, procesador, tráfico, tiempo encendido |
| **OID** | El "número de ficha" de cada dato dentro de la MIB |

| Operación | Quién la inicia | Para qué |
|---|---|---|
| `get` / `getbulk` | Gestor | Leer uno o muchos datos |
| `set` | Gestor | Cambiar un valor (casi no se usa) |
| `trap` / `inform` | Agente | Avisar un evento sin esperar la consulta |

**Versiones:** la v1 y la v2c envían la "comunidad", que hace de contraseña, **en texto claro**. La **v3** agrega usuarios, **autenticación** y **cifrado**. Niveles de v3: `noAuthNoPriv`, `authNoPriv` y `authPriv` (el que usamos).

#### En nuestra red
- La planta se consulta **por la VPN**; el firewall permite servidor (VLAN 40) → gestión (VLAN 99) y NVR.
- Alertas por prioridad:

| Prioridad | Qué se vigila |
|---|---|
| P1 | Routers, fibra, Starlink, 4G y VPN: deja sin servicio una sede |
| P2 | Switches: afecta un área |
| P3 | Servidor, AP, NVR y UPS: afecta un servicio |
| P4 | Cámaras: un equipo |

Si cae la VPN se avisa la causa, no una alerta por cada equipo de la planta.

#### Comandos
```bash
snmp-server group MONITOREO v3 priv
snmp-server user zabbix MONITOREO v3 auth sha <clave> priv aes 128 <clave>
snmp-server host 10.1.40.2 version 3 priv zabbix
snmp-server enable traps
show snmp user
```

#### Dato para la defensa
"SNMP pregunta cómo está cada equipo y Syslog avisa qué pasó. Usamos la v3 porque autentica y cifra; la v2c envía la clave en claro."

#### Referencias
- RFC 3411 a 3418 — SNMPv3 · RFC 3414 — modelo de seguridad basado en usuarios (USM)

[[#Índice|Índice]]

---

### Split tunnel (Túnel dividido)

| Campo | Valor |
|---|---|
| **Concepto** | Solo el tráfico entre sedes va por la VPN; Internet sale directo por cada sede |
| **Capa TCP/IP** | 2. Internet |
| **En nuestra red** | Solo `10.1 ↔ 10.2` entra al túnel; el Wi-Fi y la navegación salen por el operador de cada sede |

#### Resumen
Hay dos formas de usar una VPN entre sedes: mandar **todo** el tráfico de la planta a Juliaca y que salga a Internet desde allí (*full tunnel*), o mandar por el túnel **solo** lo que va a la otra sede (*split tunnel*).

#### Explicación
| | Full tunnel | **Split tunnel** |
|---|---|---|
| Internet de la planta | Pasa por Juliaca | Sale directo por Starlink |
| Carga de la VPN y de la fibra de Juliaca | Alta | Baja |
| Si cae Juliaca | La planta se queda sin Internet | La planta sigue navegando |
| Control central de la navegación | Sí | No; cada sede filtra lo suyo |

Lo define la [[#Crypto ACL (Tráfico interesante)|crypto ACL]]: lo que coincide entra al túnel; lo demás sigue la ruta normal y sale con NAT.

#### En nuestra red
- La VPN mueve pocos megabytes al día: compras, parcelas, monitoreo y copias.
- El Internet de una sede no depende de la otra.
- El firewall de cada router protege su propia salida.

#### Dato para la defensa
"Solo lo que va entre sedes usa el túnel; el resto sale directo. Así, si cae Juliaca, la planta sigue con Internet."

[[#Índice|Índice]]

---

### SSH v2 (Secure Shell)

| Campo | Valor |
|---|---|
| **Concepto** | Acceso remoto cifrado a la consola de un equipo |
| **Capa TCP/IP** | 4. Aplicación (TCP 22) |
| **Norma** | RFC 4251 a 4254 (protocolo de transporte: RFC 4253) |
| **En nuestra red** | Solo desde la PC de TI (`10.1.10.5`) por la VLAN 99; a la planta, por la VPN |

#### Resumen
SSH permite administrar un router o un switch desde otra computadora, como si se estuviera conectado al puerto de consola. Todo lo que viaja, **incluida la contraseña**, va cifrado.

#### Explicación
1. Al conectarse, el equipo envía su **clave pública**; la PC la guarda y avisa si alguna vez cambia (posible suplantación).
2. Se negocia un cifrado con [[#Diffie-Hellman (Intercambio de claves)|Diffie-Hellman]].
3. El usuario se autentica con contraseña o con llave.

La **versión 1** tiene fallas conocidas; solo se usa la **v2**. Para generar las llaves, el equipo necesita un nombre (*hostname*) y un dominio.

#### En nuestra red
- Solo la PC de TI puede entrar (ACL en las líneas VTY), y solo por la VLAN 99 de gestión.
- A los equipos de la planta se entra por la VPN: nunca se expone SSH en Internet.
- Los intentos fallidos se registran en Syslog (E14).

#### Comandos
```bash
hostname JUL-RT-01
ip domain-name cac.ejemplo
crypto key generate rsa modulus 2048
ip ssh version 2
username admin privilege 15 secret <clave>
access-list 10 permit host 10.1.10.5
line vty 0 4
 transport input ssh                 ! Telnet prohibido
 access-class 10 in                  ! solo la PC de TI
 login local
show ip ssh
show users                           ! quién está conectado
```

#### Dato para la defensa
"Administramos por SSH v2, solo desde la PC de TI y por la VLAN 99; a la planta se entra por la VPN, nunca desde Internet."

#### Referencias
- RFC 4253 — The Secure Shell (SSH) Transport Layer Protocol

[[#Índice|Índice]]

---

### Starlink (Internet satelital LEO)

| Campo | Valor |
|---|---|
| **Concepto** | Internet por satélites de órbita baja (LEO) |
| **Capa TCP/IP** | 1. Acceso (física: enlace de radio al satélite) |
| **En nuestra red** | SJO-SAT-01, en modo bypass, detrás de [[#CGNAT (Carrier-Grade NAT)\|CGNAT]] (`100.64.x.x`) |
| **Costo** | Kit S/ 749–1 099 · S/ 150–335 al mes |

#### Resumen
Starlink usa miles de satélites que orbitan a unos 550 km de altura. Como están mucho más cerca que los satélites tradicionales (a unos 36 000 km), la latencia es parecida a la de una conexión terrestre. Solo necesita una antena con vista despejada al cielo.

#### Explicación
| | Satélite tradicional (GEO) | Starlink (LEO) |
|---|---|---|
| Altura | ~36 000 km | ~550 km |
| Latencia típica | ~600 ms | ~25 a 60 ms |
| Videollamadas y VPN | Difíciles | Funcionan bien |

- La antena cambia de satélite constantemente; puede haber **microcortes** de segundos.
- Los planes comunes entregan IPv4 **detrás de CGNAT**: sin IP pública.
- En **modo bypass**, el router de Starlink solo entrega la conexión (sin Wi-Fi ni NAT propios), y nuestro router hace todo lo demás.

#### En nuestra red
- Es parte de **nuestra propuesta**: en el valle no hay fibra (la red de PRONATEL en Puno no opera) y un radioenlace exigiría línea de vista a unos 175 km.
- Por el CGNAT, la planta **inicia** la VPN.
- No garantiza velocidad: por eso existe el 4G de respaldo.
- La antena lleva puesta a tierra y va conectada al UPS.

#### Dato para la defensa
"Starlink es lo único viable en el valle. Está detrás de CGNAT, por eso la planta llama a Juliaca; si falla, entra el 4G."

[[#Índice|Índice]]

---

### Syslog

| Campo | Valor |
|---|---|
| **Concepto** | Cada equipo envía sus eventos a un servidor central |
| **Capa TCP/IP** | 4. Aplicación (UDP 514) |
| **Norma** | RFC 5424 (formato) · RFC 5426 (transporte por UDP) |
| **En nuestra red** | Todos los equipos → JUL-SRV-01 |

#### Resumen
SNMP dice **cómo está** un equipo; Syslog dice **qué pasó**. Cada vez que ocurre algo (un puerto se apaga, cae la VPN, alguien intenta entrar), el equipo envía un mensaje con fecha, hora, origen y gravedad.

#### Explicación
Cada mensaje lleva una **severidad de 0 a 7**:

| Nivel | Nombre | Ejemplo |
|---|---|---|
| 0 | Emergencia | El equipo no se puede usar |
| 1 | Alerta | Hay que actuar de inmediato |
| 2 | Crítico | Falla de hardware |
| 3 | Error | Una interfaz con errores |
| 4 | Advertencia | Un umbral superado |
| 5 | Notificación | Un puerto subió o bajó |
| 6 | Informativo | Un usuario entró por SSH |
| 7 | Depuración | Mensajes de `debug` |

Al configurar un nivel, se envían ese y todos los más graves: `informational` (6) envía de 0 a 6.

#### En nuestra red
- **Ejemplos:** BPDU Guard apagó un puerto (E9), cayó la VPN (E3), alguien intentó entrar a un switch sin permiso (E14), el router pasó al 4G (E1 y E2).
- **Necesita [[#NTP (Network Time Protocol)|NTP]]:** con horas distintas no se sabe qué pasó primero.
- **Por qué centralizarlo:** si un equipo se reinicia, pierde los mensajes guardados en él; en el servidor quedan.

#### Comandos
```bash
service timestamps log datetime msec localtime
logging host 10.1.40.2
logging trap informational            ! severidad 0 a 6
show logging
```

#### Dato para la defensa
"SNMP dice cómo está cada equipo; Syslog dice qué pasó y a qué hora. Por eso NTP es obligatorio."

#### Referencias
- RFC 5424 — The Syslog Protocol

[[#Índice|Índice]]

---

## T

### Telemetría (Streaming Telemetry)

| Campo | Valor |
|---|---|
| **Concepto** | Los equipos envían sus datos de forma continua, en tiempo real, sin que nadie pregunte |
| **Capa TCP/IP** | 4. Aplicación |
| **Normas** | Modelos de datos YANG (RFC 7950) · transporte gNMI o NETCONF (RFC 6241) |
| **Estado** | **Evaluada y descartada** |

#### Resumen
En lugar de que el servidor pregunte cada pocos minutos (SNMP), el equipo **empuja** sus datos cada pocos segundos, o cada vez que algo cambia. Sirve para ver la red casi al instante.

#### Explicación
| | SNMP (consulta) | Telemetría (empuje) |
|---|---|---|
| Quién inicia | El servidor pregunta | El equipo envía |
| Frecuencia típica | Cada 1 a 5 minutos | Cada pocos segundos |
| Datos | MIB | Modelos YANG |
| Para qué escala | Decenas o cientos de equipos | Cientos o miles, centros de datos |

#### Por qué no aquí
Para unos 12 equipos de red, SNMPv3 cada pocos minutos y Syslog dan toda la información necesaria. La telemetría exige equipos compatibles y una plataforma más compleja. La rúbrica pide **evaluarla**: se descarta con esa justificación.

#### Dato para la defensa
"La evaluamos: sirve para cientos de equipos. Para 12, SNMPv3 y Syslog bastan."

#### Referencias
- RFC 7950 — YANG 1.1 · RFC 6241 — NETCONF

[[#Índice|Índice]]

---

### Telnet

| Campo | Valor |
|---|---|
| **Concepto** | Acceso remoto a la consola de un equipo, sin cifrar |
| **Capa TCP/IP** | 4. Aplicación (TCP 23) |
| **Norma** | RFC 854 |
| **Estado** | **No usado** |

#### Resumen
Telnet hace lo mismo que SSH, pero **todo viaja en texto claro**, incluidos el usuario y la contraseña. Cualquiera que capture el tráfico (por ejemplo, con Wireshark) los lee.

#### Por qué no aquí
Se usa [[#SSH v2 (Secure Shell)|SSH v2]]. En las líneas VTY se permite solo SSH (`transport input ssh`), así Telnet queda cerrado.

#### Dato para la defensa
"Telnet envía la contraseña en claro; solo permitimos SSH v2."

#### Referencias
- RFC 854 — Telnet Protocol Specification

[[#Índice|Índice]]

---

### Troncal (Trunk 802.1Q)

| Campo | Valor |
|---|---|
| **Concepto** | Enlace que lleva varias VLAN, cada trama con su etiqueta 802.1Q |
| **Capa TCP/IP** | 1. Acceso (enlace) |
| **Norma** | IEEE 802.1Q |
| **En nuestra red** | Router–switch de cada sede: JUL VLAN 10, 20, 30, 40, 50, 60, 99 · SJO 10, 30, 50, 60, 99 · nativa 999 |

#### Resumen
Un puerto de **acceso** pertenece a una sola VLAN y no etiqueta nada. Un puerto **troncal** lleva muchas VLAN por el mismo cable: a cada trama le agrega una **etiqueta de 4 bytes** que dice a qué VLAN pertenece.

#### Explicación
La etiqueta 802.1Q se inserta dentro de la trama Ethernet:

| Campo | Tamaño | Qué indica |
|---|---|---|
| TPID | 16 bits | `0x8100`: "esta trama tiene etiqueta" |
| PCP | 3 bits | Prioridad (QoS) |
| DEI | 1 bit | Se puede descartar si hay congestión |
| **VID** | **12 bits** | Número de VLAN: 1 a 4094 |

La única que viaja **sin etiqueta** es la [[#VLAN nativa (Native VLAN)|VLAN nativa]].

**Buenas prácticas:** permitir solo las VLAN necesarias, fijar el modo troncal (sin negociación automática DTP) y usar una nativa sin equipos.

#### En nuestra red
Un solo troncal por sede, del switch al router ([[#Router-on-a-stick (Subinterfaces 802.1Q)|router-on-a-stick]]). Si una VLAN falta en la lista permitida, sus equipos reciben IP de nadie: es un punto típico de troubleshooting.

#### Comandos
```bash
interface GigabitEthernet1/0/1                 ! hacia JUL-RT-01 Gi0/1
 switchport mode trunk
 switchport nonegotiate                       ! sin DTP
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,99
show interfaces trunk                         ! VLAN permitidas y activas
```

#### Dato para la defensa
"Un solo cable entre switch y router lleva todas las VLAN, cada trama con su etiqueta 802.1Q de 12 bits."

#### Referencias
- IEEE 802.1Q — Bridges and Bridged Networks

[[#Índice|Índice]]

---

## U

### UPS (Uninterruptible Power Supply)

| Campo | Valor |
|---|---|
| **Concepto** | Batería que mantiene encendidos los equipos durante un corte de luz |
| **Capa TCP/IP** | Fuera de las capas (energía) |
| **En nuestra red** | Uno de 1 000 VA por sede, interactivo con AVR (S/ 350–600), en el gabinete |

#### Resumen
Cuando se corta la luz, el UPS sigue alimentando los equipos con su batería durante un tiempo. Además protege de subidas y bajadas de tensión. Sirve para **seguir conectados** en cortes cortos y **apagar bien** el servidor en cortes largos.

#### Explicación
| Tipo | Cómo funciona | Uso |
|---|---|---|
| *Standby* (fuera de línea) | Pasa a batería cuando se corta la luz | Una PC de casa |
| **Interactivo con AVR** | Además regula la tensión sin usar la batería | Oficinas y gabinetes de red |
| En línea (doble conversión) | Los equipos siempre se alimentan desde el inversor | Centros de datos; más caro |

**VA y W:** los vatios (W) son la potencia real que consumen los equipos; los voltamperios (VA), la potencia aparente que el UPS debe entregar. **W = VA × factor de potencia** (unos 0,6 en UPS pequeños). La autonomía depende de la carga: menos carga, más minutos.

#### En nuestra red
- Respalda solo lo marcado **UPS** en el diagrama: la **conexión** (ONT o Starlink, router, switch con los AP, 4G) y el **servidor**, que se apaga solo por USB.
- La laptop de acopio tiene batería propia.
- **Cálculo (Juliaca):** consumo de unos 180 W → 180 × 1,25 de margen ÷ 0,6 ≈ 375 VA. Se elige 1 000 VA para tener de **20 a 30 minutos**.
- El AVR regula la tensión; no hace falta un regulador aparte.

#### Dato para la defensa
"El UPS cubre la conexión y el servidor: unos 180 W. Con 1 000 VA hay de 20 a 30 minutos, y el servidor se apaga solo si el corte sigue."

[[#Índice|Índice]]

---

## V

### VLAN (IEEE 802.1Q)

| Campo | Valor |
|---|---|
| **Concepto** | Divide un switch físico en varias redes lógicas separadas |
| **Capa TCP/IP** | 1. Acceso (enlace) |
| **Norma** | IEEE 802.1Q · VLAN ID de 12 bits (1 a 4094) |
| **En nuestra red** | 10 Admin · 20 Comercial · 30 Café/acopio · 40 Servidor · 50 Visitas · 60 CCTV · 99 Gestión · 999 nativa |

#### Resumen
Sin VLAN, todos los equipos de un switch están en la misma red y se ven entre sí. Con VLAN, cada grupo queda en su propia red: **un dominio de broadcast** distinto. Para pasar de una VLAN a otra hay que cruzar el router y su firewall.

#### Explicación
- Cada puerto de **acceso** pertenece a una VLAN; el equipo conectado ni se entera.
- Los **troncales** llevan varias VLAN con su etiqueta ([[#Troncal (Trunk 802.1Q)|802.1Q]]).
- Cada VLAN tiene su propia subred IP y su gateway en el router.
- La VLAN 1 viene por defecto en todos los puertos; por seguridad no se usa para equipos.

| Beneficio | Qué significa |
|---|---|
| Seguridad | Un intruso en una VLAN no llega a las demás sin pasar el firewall |
| Rendimiento | El broadcast queda dentro de su VLAN |
| Orden | Cada área con su red; se reconoce por la dirección |
| Flexibilidad | Se mueve a un usuario de área sin recablear |

#### En nuestra red
Se separa **por función y por confianza**, no por piso: administración, comercial, café, servidor, visitas, video y gestión. La planta tiene menos VLAN (10, 30, 50, 60, 99) porque tiene menos áreas.

#### Comandos
```bash
vlan 30
 name CAFE
interface range GigabitEthernet1/0/31 - 39   ! Calidad en JUL-SW-01
 switchport mode access
 switchport access vlan 30
show vlan brief                 ! VLAN y puertos de cada una
```

#### Dato para la defensa
"Cada VLAN es una red aparte: un celular infectado en visitas no llega al servidor sin pasar el firewall."

#### Referencias
- IEEE 802.1Q — Bridges and Bridged Networks

[[#Índice|Índice]]

---

### VLAN nativa (Native VLAN)

| Campo | Valor |
|---|---|
| **Concepto** | La VLAN cuyas tramas viajan **sin etiqueta** por el troncal |
| **Capa TCP/IP** | 1. Acceso (enlace) |
| **Norma** | IEEE 802.1Q |
| **En nuestra red** | VLAN 999, sin equipos ni IP |

#### Resumen
En un troncal, todas las VLAN llevan etiqueta menos una: la nativa. Si llega una trama sin etiqueta, el switch la asigna a la nativa. Por defecto es la VLAN 1.

#### Explicación
**Riesgo, el salto de VLAN (*VLAN hopping*):** un atacante en la VLAN nativa envía una trama con **dos etiquetas**. El primer switch quita la exterior (porque es la nativa) y la reenvía por el troncal con la interior, que apunta a otra VLAN. Así llega a una VLAN a la que no debería.

**Cómo se evita:** usar como nativa una VLAN **que no tenga equipos**, distinta de la VLAN 1. La nativa debe ser **la misma en los dos extremos** del troncal; si no, el tráfico se mezcla entre VLAN y el switch avisa del desajuste.

#### En nuestra red
VLAN 999 como nativa en los dos troncales, sin equipos ni dirección IP en el router.

#### Dato para la defensa
"La nativa es la 999, sin equipos: así nadie puede usarla para saltar a otra VLAN."

#### Referencias
- IEEE 802.1Q · Cisco — VLAN Security White Paper

[[#Índice|Índice]]

---

### VLSM y CIDR (RFC 4632)

| Campo | Valor |
|---|---|
| **Concepto** | Usar una máscara a la medida de cada subred, en lugar de un tamaño fijo |
| **Capa TCP/IP** | 2. Internet |
| **Norma** | RFC 4632 (CIDR) |
| **Fórmula** | Direcciones útiles = 2^(32 − prefijo) − 2 |

#### Resumen
**CIDR** escribe las redes con un prefijo (`/27`) en lugar de las antiguas clases A, B y C. **VLSM** (*Variable Length Subnet Mask*) aprovecha eso para dar a cada VLAN una subred **del tamaño que necesita**: ni muy grande (desperdicio) ni muy chica (se agota).

#### Explicación
Se restan 2 direcciones en cada subred: la de **red** (la primera) y la de **broadcast** (la última).

| Prefijo | Máscara | Direcciones útiles |
|---|---|---|
| /30 | 255.255.255.252 | 2 |
| /29 | 255.255.255.248 | 6 |
| /28 | 255.255.255.240 | 14 |
| /27 | 255.255.255.224 | 30 |
| /26 | 255.255.255.192 | 62 |
| /24 | 255.255.255.0 | 254 |

**Ejemplo:** `10.1.10.0/27` → red `10.1.10.0`, útiles de `.1` a `.30`, broadcast `.31`.

**Resumen de rutas:** como cada sede usa un bloque contiguo, todas sus VLAN se resumen en un `/16`. La otra sede y la VPN necesitan una sola ruta.

#### En nuestra red
| Prefijo | Útiles | VLAN |
|---|---|---|
| /29 | 6 | Servidor (40), CCTV (60) |
| /28 | 14 | Comercial y Calidad de Juliaca, Administración de SJO, Gestión |
| /27 | 30 | Administración de Juliaca (16 equipos), acopio de SJO, visitas de Juliaca |
| /26 | 62 | Productores de SJO (hasta 40 en cosecha) |

- Administración de Juliaca: 16 equipos → `/27`, porque un `/28` da solo 14.
- Ninguna VLAN pasa del 67 % de uso: queda espacio para crecer.

#### Dato para la defensa
"Cada VLAN tiene la máscara justa: 16 equipos no caben en un /28, que da 14, así que va /27."

#### Referencias
- RFC 4632 — Classless Inter-domain Routing (CIDR)

[[#Índice|Índice]]

---

### VPN site-to-site (Sitio a sitio)

| Campo | Valor |
|---|---|
| **Concepto** | Túnel cifrado permanente entre las redes de dos sedes a través de Internet |
| **Capa TCP/IP** | 2. Internet |
| **En nuestra red** | IPsec IKEv2 + NAT-T entre JUL-RT-01 y SJO-RT-01; la inicia SJO |

#### Resumen
Una VPN sitio a sitio une **dos redes completas**: cualquier equipo de la planta llega a cualquier equipo de Juliaca (si el firewall lo permite), como si estuvieran en el mismo edificio. Los usuarios no instalan ni hacen nada: los routers mantienen el túnel.

#### Explicación
| | Sitio a sitio | Acceso remoto |
|---|---|---|
| Une | Dos redes | Un usuario con una red |
| Quién la levanta | Los routers, siempre | El usuario, con un programa |
| Uso típico | Sedes de una empresa | Teletrabajo |

**Opciones para unir dos sedes:**

| Opción | Decisión | Motivo |
|---|---|---|
| **IPsec sobre Internet** | **Elegida** | Estándar, cifrado, usa el Internet que ya se paga |
| MPLS del operador | Descartada | Caro y no llega al valle |
| Radioenlace | Descartado | Exigiría línea de vista a unos 175 km |

#### En nuestra red
Ver [[#IPsec (Internet Protocol Security)|IPsec]] para el escenario del camión blindado y [[#IKEv2 (Internet Key Exchange v2)|IKEv2]] para los seis pasos. La planta siempre llama porque está detrás de CGNAT.

#### Dato para la defensa
"Es una VPN sitio a sitio: une las dos redes completas y nadie tiene que conectarse a mano."

#### Referencias
- RFC 4301 — Security Architecture for IP

[[#Índice|Índice]]

---

## W

### Wi-Fi 6 (IEEE 802.11ax)

| Campo | Valor |
|---|---|
| **Concepto** | Sexta generación de Wi-Fi, pensada para muchos equipos a la vez |
| **Capa TCP/IP** | 1. Acceso (física y enlace) |
| **Norma** | IEEE 802.11ax · bandas de 2,4 y 5 GHz (Wi-Fi 6E agrega 6 GHz) |
| **En nuestra red** | 2 AP por sede; en la planta, uno es de exterior |

#### Resumen
Wi-Fi 6 no solo es más rápido: su mejora principal es atender a **muchos equipos al mismo tiempo** sin que la red se ponga lenta, justo lo que pasa en la planta en cosecha.

#### Explicación
| Mejora | Qué hace |
|---|---|
| **OFDMA** | Divide el canal en partes y atiende a varios equipos en una sola transmisión |
| **MU-MIMO** | Envía a varios equipos a la vez con varias antenas |
| **TWT** | Los celulares "duermen" entre transmisiones: ahorran batería |
| **BSS coloring** | Reduce la interferencia entre AP vecinos |

| Banda | Alcance | Velocidad | Uso |
|---|---|---|---|
| 2,4 GHz | Mayor; atraviesa mejor paredes | Menor | Exterior, almacén |
| 5 GHz | Menor | Mayor; más canales | Oficinas |

Cada **SSID** (nombre de red) se asocia a una VLAN: un mismo AP puede emitir varias redes separadas.

#### En nuestra red
| SSID | VLAN | Para quién |
|---|---|---|
| `CAC-Visitas` (JUL) | 50 | Visitas: solo Internet, préstamo de 1 h |
| `CAC-Productores` (SJO) | 50 | Productores en cosecha: solo Internet |
| `CAC-Campo` (SJO) | 30 | Técnicos: suben los puntos GPS de las parcelas (EUDR) |

- Los AP se alimentan por PoE+ desde el switch y se gestionan por la VLAN 99.

#### Dato para la defensa
"Wi-Fi 6 atiende a muchos celulares a la vez con OFDMA: es lo que necesita la planta en cosecha."

#### Referencias
- IEEE 802.11ax-2021 · Wi-Fi Alliance — Wi-Fi 6

[[#Índice|Índice]]

---

### WPA2 y WPA3 (Cifrado Wi-Fi)

| Campo | Valor |
|---|---|
| **Concepto** | Protegen el Wi-Fi: autentican a quien se conecta y cifran el tráfico por el aire |
| **Capa TCP/IP** | 1. Acceso (enlace) |
| **Norma** | WPA2: IEEE 802.11i (AES-CCMP) · WPA3: Wi-Fi Alliance (SAE) |
| **En nuestra red** | Modo mixto WPA2/WPA3 en todos los SSID |

#### Resumen
El Wi-Fi viaja por el aire: cualquiera cerca puede captarlo. WPA2 y WPA3 cifran cada trama con AES. La diferencia está en **cómo se protege la clave**.

#### Explicación
| | WPA2 | WPA3 |
|---|---|---|
| Cifrado | AES (CCMP) | AES (CCMP/GCMP) |
| Intercambio de clave (modo personal) | Saludo de 4 vías con PSK | **SAE** |
| Ataque de diccionario sin conexión | Posible si se captura el saludo | Muy difícil |
| Protección de tramas de gestión | Opcional | Obligatoria |

- **Personal (PSK):** una clave compartida para todos. **Enterprise:** usuario propio con [[#802.1X y RADIUS (Autenticación por puerto)|802.1X]].
- **Modo mixto:** los equipos nuevos usan WPA3 y los antiguos, WPA2.

#### En nuestra red
- Modo personal: unos 45 usuarios no justifican RADIUS.
- La clave de visitas cambia cada campaña, con [[#Aislamiento de clientes (Client Isolation)|aislamiento de clientes]] y unos 2 Mbps por usuario.
- `CAC-Campo` tiene su propia clave, solo para los técnicos.

#### Dato para la defensa
"WPA3 protege la clave contra ataques de diccionario; usamos modo mixto para que los celulares antiguos de los productores también se conecten."

#### Referencias
- IEEE 802.11i · Wi-Fi Alliance — WPA3 Specification

[[#Índice|Índice]]

---

## Puertos para memorizar

| Servicio | Capa | Protocolo y puerto |
|---|---|---|
| [[#DHCP (Dynamic Host Configuration Protocol)\|DHCP]] | Aplicación | UDP 67 (servidor) y 68 (cliente) |
| [[#DNS (Domain Name System)\|DNS]] | Aplicación | UDP 53 (y TCP 53) |
| [[#SSH v2 (Secure Shell)\|SSH]] | Aplicación | TCP 22 |
| [[#Telnet\|Telnet (no)]] | Aplicación | TCP 23 |
| HTTP y HTTPS | Aplicación | TCP 80 y 443 |
| [[#SNMPv3 (Simple Network Management Protocol)\|SNMP]] | Aplicación | UDP 161 (consultas) y 162 (*traps*) |
| [[#Syslog\|Syslog]] | Aplicación | UDP 514 |
| [[#NTP (Network Time Protocol)\|NTP]] | Aplicación | UDP 123 |
| [[#IKEv2 (Internet Key Exchange v2)\|IKE]] | Aplicación | UDP 500 |
| [[#802.1X y RADIUS (Autenticación por puerto)\|RADIUS (no)]] | Aplicación | UDP 1812 |
| [[#NAT-T (NAT Traversal)\|NAT-T]] | Transporte | UDP 4500 |
| [[#ICMP (Internet Control Message Protocol)\|ICMP]] | Internet | Protocolo IP 1 |
| [[#ESP (Encapsulating Security Payload)\|ESP]] | Internet | Protocolo IP 50 |
| [[#AH (Authentication Header)\|AH (no)]] | Internet | Protocolo IP 51 |
| [[#OSPF (Open Shortest Path First)\|OSPF (no)]] | Internet | Protocolo IP 89 |

**TCP o UDP:** TCP confirma cada entrega y reenvía lo perdido (SSH, HTTP); UDP envía sin confirmar, más rápido y simple (DHCP, DNS, SNMP, Syslog, NTP, IKE). Los de UDP son servicios cortos o que toleran perder un mensaje.

[[#Índice|Índice]]
