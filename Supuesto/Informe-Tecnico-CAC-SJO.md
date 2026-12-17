---
title: "Informe técnico — Red de dos sedes para la CAC San Juan del Oro"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, supuesto, informe]
created: 2026-12-12
modified: 2026-12-16
node_size: 8
---

# Informe técnico — Red de dos sedes para la CAC San Juan del Oro

**Relacionadas:** [[Registro-Supuestos-CAC-SJO|Registro de supuestos]] · [[Guion-Exposicion-CAC-SJO|Guion de la exposición]]

**Curso:** Redes II — Universidad Nacional de Juliaca, 2026-II · **Tema:** 09, Cafetalero
**Integrantes:** Aguirre Halanoca Deyvi Gianpool · Cartagena Quispe Jefferson Omar · Churata Callata Younel Alvaro
**Entregables:** `Topologia-CAC-SJO-Iconos.drawio` (3 páginas) y `Presentacion-CAC-SJO.pptx` (10 diapositivas)

> [!note] Versión con supuestos
> Este informe describe el trabajo **terminado** con los datos públicos de la cooperativa. Lo que aún no se ha confirmado con ella está marcado con **(S)** y figura en el [[Registro-Supuestos-CAC-SJO|registro de supuestos]].

---

## 1. Resumen

La **Cooperativa Agraria Cafetalera San Juan del Oro Ltda.** compra el café de sus 1 200 socios en San Juan del Oro (provincia de Sandia, selva de Puno) y lo vende y exporta desde su oficina de Juliaca. Las dos sedes están a unas 8 horas por carretera y el valle no tiene fibra óptica.

La regla del diseño es que **cada equipo responde a una función del negocio, y lo que no la tiene se quita**. El resultado es una red del tamaño de la cooperativa, con unos 45 usuarios en total:

- **Dos sedes unidas por una VPN site-to-site IPsec** sobre Internet. Juliaca tiene fibra con IP pública fija; San Juan del Oro usa Starlink detrás de CGNAT, por eso **la VPN la inicia la planta**.
- **Un router con firewall y un switch por sede** (modelo jerárquico de dos capas, con núcleo colapsado), con VLAN por función y direcciones fáciles de leer: `10.SEDE.VLAN.x`.
- **El acopio no depende de la red:** la laptop de acopio tiene la balanza y el medidor de humedad por USB y un programa local. La red solo sincroniza las compras con Juliaca.
- **Un 4G de respaldo** en cada sede y un **UPS de 1 000 VA** que respalda solo la conexión y el servidor.
- **Una sola persona de TI** administra todo desde Juliaca con SSH v2, SNMPv3 y Syslog.

La inversión es de **S/ 15 250 a 36 500** y el Internet de las dos sedes cuesta **S/ 500 a 1 200 al mes** (S). La inversión máxima es el 0,6 % de un año de ventas.

---

## 2. La empresa y su situación

| Dato | Valor | Fuente |
|---|---|---|
| Razón social | Cooperativa Agraria Cafetalera San Juan del Oro Ltda. | Web oficial |
| Fundación | 1956 como asociación; cooperativa desde 1961 | Web oficial |
| Socios | 1 200 activos | Web oficial |
| Sede de acopio | San Juan del Oro, provincia de Sandia | Web oficial, RUC |
| Oficina | Av. Manuel Núñez Butrón 460, Juliaca | Web oficial, Panjiva |
| Exportación | ~400 t de café al año; certificados orgánico, Fairtrade y SPP | Central Café y Cacao |
| Ventas estimadas | ~S/ 6,3 millones al año (8 700 qq × US$ 197 × S/ 3,70) | Tesis UPeU (2023) |

**Problemas que la red ayuda a resolver** (tesis UPeU 2023, campaña 2019, salvo que se indique):

- El **30 % de las compras** del acopio se hacía sin comprobante.
- No hay información de costos por etapa; la administración pesa el 53,8 % del costo.
- La exportación a Europa exige trazabilidad y geolocalización de parcelas (Reglamento EUDR).
- El valle no tiene fibra: la red regional de PRONATEL en Puno no está operativa.
- Lluvias y cortes de luz frecuentes en el valle (S).

---

## 3. Del negocio a la red

### 3.1 Para qué sirve cada parte

| Función del negocio | Dónde | Qué necesita de la red | Elemento que lo resuelve |
|---|---|---|---|
| Comprar el café al socio: pesar, medir la humedad, pagar y dar un ticket | Acopio, SJO | Que funcione aunque no haya Internet | Laptop con programa local; balanza y medidor por USB; VLAN 30 solo para sincronizar |
| Pagar a los socios y llevar la contabilidad | Administración, JUL | Recibir cada día las compras del acopio | Servidor JUL-SRV-01 y VPN |
| Demostrar de qué parcela viene el café (EUDR) | Técnicos de campo, SJO | Subir los puntos GPS de las parcelas | Wi‑Fi `CAC-Campo` → VLAN 30 → VPN → servidor |
| Vender y exportar | Comercial, JUL | Correo, videollamadas y documentos | Fibra de 100 Mbps; VLAN 20 |
| Cuidar el café almacenado y aclarar reclamos de peso | Almacén y balanza, SJO | Grabar el video y poder revisarlo | SJO-NVR-01 y 8 cámaras (4 en Juliaca) |
| Dar Internet a socios y visitas | Las dos sedes | Internet sin entrar a la red interna | Wi‑Fi de visitas → VLAN 50, solo Internet |
| Que una persona de TI atienda dos sedes a 8 h | TI, JUL | Administrar y vigilar a distancia | VPN, VLAN 99, SSH v2 y monitoreo |
| No perder la conexión ni los datos en un corte de luz | Las dos sedes | Seguir conectado y apagar bien el servidor | UPS de 1 000 VA por sede |

### 3.2 Lo que se quitó porque no corresponde a 45 usuarios

| Se pensó en | Queda | Por qué |
|---|---|---|
| Dos switches en Juliaca unidos por LACP | **Un switch de 48 puertos** | Juliaca usa 39 puertos (§4) |
| Un switch aparte para las cámaras de la planta | **NVR con 8 puertos PoE** | Las cámaras se conectan directo al grabador |
| Servidor de monitoreo y NAS por separado | **Un solo servidor** con disco espejo y copia externa | Un equipo menos que comprar y mantener |
| 12 cámaras y 3 AP en Juliaca | **4 cámaras (S) y 2 AP** | Es una oficina; el café se guarda en el valle |
| Balanza y medidor de humedad en la red | Conectados a la laptop por USB | No son equipos de red, y así el acopio no depende de ella |
| Servidor DNS local | Se quita (§10) | Nada interno se usa por nombre |
| Raíz de STP configurada | Se quita (§6) | No hay enlaces redundantes: no hay bucle que cortar |
| Regulador de voltaje aparte | Se quita (§11) | El UPS interactivo ya regula |

### 3.3 Criterios

**Adecuación** (nada sin función) · **costo real** · **disponibilidad donde importa** (el acopio) · **segmentación** · **simplicidad** (una sola persona de TI) · **gestión remota** · **escalabilidad** · **diagnosticable**.

### 3.4 Decisiones y alternativas descartadas

| Decisión | Alternativa descartada | Por qué |
|---|---|---|
| VPN IPsec sobre Internet | MPLS | Cuesta mucho más y no llega al valle |
| Rutas estáticas con ruta flotante | OSPF | Dos sedes y un solo camino: no hay rutas que calcular |
| Router con firewall que también hace el inter-VLAN | Switch de capa 3 y firewall dedicado | Con este tráfico basta, y todo el paso entre VLAN pasa por el firewall |
| Starlink en el valle | Fibra o radioenlace | No hay fibra; el radioenlace exige línea de vista sobre unos 175 km en línea recta |
| 4G como respaldo | Segundo proveedor fijo | No existe en el valle; el 4G es barato y solo se usa en emergencias |
| Servidor propio en Juliaca | Sistema en la nube | Se paga una vez y no por usuario al mes; los datos de los socios quedan en la cooperativa; y el mismo equipo hace el monitoreo y recibe el Syslog, que se necesitan igual. Si ya usan un sistema en la nube, el servidor se reduce a archivos y monitoreo |
| SNMPv3 y Syslog | Telemetría | Para unos 12 equipos de red no se justifica |
| Puertos libres apagados y VLAN fija por puerto | 802.1X con RADIUS | Exige un servidor RADIUS y configurar cada equipo; con unos 45 usuarios conocidos no se justifica |
| Núcleo colapsado: el router hace de núcleo y distribución | Tres capas (núcleo, distribución y acceso) | Con un switch por sede no hay switches de acceso que agrupar en una capa de distribución |

---

## 4. Arquitectura (HLD)

![[HLD-CAC-SJO.png]]

Cada sede sigue el **modelo jerárquico de dos capas con núcleo colapsado**, el mismo en las dos sedes:

| Nivel (franja del diagrama) | Equipos | Función |
|---|---|---|
| WAN | Fibra, Starlink, routers 4G | Salida a Internet, respaldo y transporte de la VPN |
| Núcleo colapsado y perímetro (capa 3) | JUL-RT-01, SJO-RT-01 | Hace de núcleo y distribución: enruta entre VLAN y aplica el firewall. Además es el borde con Internet: NAT, DHCP y VPN |
| Acceso (capa 2) | JUL-SW-01, SJO-SW-01 | Conecta los equipos, separa las áreas por VLAN y alimenta los AP |
| Acceso Wi‑Fi y servicios | AP, servidor, NVR | Wi‑Fi por SSID y VLAN; acopio, monitoreo y video |
| Equipos finales | PC, laptops, celulares, cámaras | Donde trabaja la gente |

Tres capas, con núcleo y distribución separados, no se justifican: con un switch por sede no hay switches de acceso que agrupar. Las normas de cada nivel están en §16 y en la columna derecha del diagrama.

| Sede | Equipos de red | Usuarios y equipos (S) |
|---|---|---|
| Juliaca | JUL-RT-01, JUL-SW-01 (48 puertos), JUL-AP-01 y 02, JUL-LTE-01, JUL-SRV-01, JUL-NVR-01 (4 PoE), UPS | 31 usuarios, 3 impresoras, 4 cámaras, hasta 20 visitas |
| San Juan del Oro | SJO-RT-01, SJO-SW-01 (24 puertos), SJO-AP-01 y 02, SJO-SAT-01, SJO-LTE-01, SJO-NVR-01 (8 PoE), UPS | 6 PCs de administración, 3 laptops de acopio con balanza y medidor de humedad por USB, 4 técnicos, 2 impresoras y una de tickets, 8 cámaras, hasta 40 productores |

**Puertos de Juliaca:** 31 PCs + 3 impresoras + 2 AP + servidor + NVR + enlace al router = **39** de 48. Los 9 libres quedan apagados.

**Dos AP en Juliaca** aunque el Wi‑Fi sea solo para visitas: la recepción y la sala de reuniones son ambientes separados (S), y un solo AP no los cubre bien a través de los muros.

**Nombres:** `SEDE-TIPO-NN`. `JUL` Juliaca, `SJO` San Juan del Oro; `RT` router, `SW` switch, `AP` Wi‑Fi, `LTE` router 4G, `SAT` antena satelital, `SRV` servidor, `NVR` grabador.

**Recorrido de una compra:** la balanza y el medidor de humedad pasan el peso y la humedad por USB a la laptop de acopio, que registra la compra e imprime el ticket aunque no haya red. Cada pocos minutos (S) la laptop sincroniza: SJO-SW-01 → SJO-RT-01 → VPN → JUL-RT-01 → JUL-SW-01 → JUL-SRV-01. Así Juliaca tiene la producción del día al momento.

---

## 5. Direccionamiento y VLAN (LLD)

**Regla `10.SEDE.VLAN.x`.** Juliaca es la sede 1 y San Juan del Oro la sede 2. El tercer número es la VLAN, y el gateway es siempre `.1`. Por ejemplo, `10.2.30.25` es un equipo de la VLAN 30 de San Juan del Oro. Dentro de cada VLAN: `.1` gateway, `.2` a `.5` direcciones fijas **excluidas del rango del DHCP**, y desde `.6` el DHCP.

La máscara se ajusta a los equipos de cada VLAN (VLSM), y cada VLAN puede crecer sin mover a las demás. Cada sede es una sola ruta: `10.1.0.0/16` y `10.2.0.0/16`. Son direcciones privadas (RFC 1918): ocupar más no cuesta nada, y leerlas rápido ayuda en el troubleshooting. La VLAN nativa de los troncales es la **999**, sin equipos.

### 5.1 Juliaca — 10.1.0.0/16

| VLAN | Nombre | Función | Subred | Gateway | Broadcast | DHCP | Hosts (uso) |
|---|---|---|---|---|---|---|---|
| 10 | ADMIN | Contabilidad, pagos y TI | 10.1.10.0/27 | 10.1.10.1 | 10.1.10.31 | .6–.30 | 16 (53 %) |
| 20 | COMERCIAL | Ventas y exportación | 10.1.20.0/28 | 10.1.20.1 | 10.1.20.15 | .6–.14 | 9 (64 %) |
| 30 | CAFE | Laboratorio de calidad | 10.1.30.0/28 | 10.1.30.1 | 10.1.30.15 | .6–.14 | 9 (64 %) |
| 40 | SERVIDOR | El servidor | 10.1.40.0/29 | 10.1.40.1 | 10.1.40.7 | No | 1 (17 %) |
| 50 | VISITAS | Socios y compradores | 10.1.50.0/27 | 10.1.50.1 | 10.1.50.31 | .6–.30, 1 h | 20 (67 %) |
| 60 | CCTV | Solo el NVR | 10.1.60.0/29 | 10.1.60.1 | 10.1.60.7 | No | 1 (17 %) |
| 99 | GESTION | Switch y AP | 10.1.99.0/28 | 10.1.99.1 | 10.1.99.15 | No | 3 (21 %) |

### 5.2 San Juan del Oro — 10.2.0.0/16

| VLAN | Nombre | Función | Subred | Gateway | Broadcast | DHCP | Hosts (uso) |
|---|---|---|---|---|---|---|---|
| 10 | ADMIN | Caja y administración | 10.2.10.0/28 | 10.2.10.1 | 10.2.10.15 | .6–.14 | 7 (50 %) |
| 30 | CAFE | Acopio, calidad y técnicos | 10.2.30.0/27 | 10.2.30.1 | 10.2.30.31 | .6–.30 | 12 (40 %) |
| 50 | VISITAS | Productores | 10.2.50.0/26 | 10.2.50.1 | 10.2.50.63 | .6–.62, 1 h | 40 (65 %) |
| 60 | CCTV | Solo el NVR | 10.2.60.0/29 | 10.2.60.1 | 10.2.60.7 | No | 1 (17 %) |
| 99 | GESTION | Switch y AP | 10.2.99.0/28 | 10.2.99.1 | 10.2.99.15 | No | 3 (21 %) |

La VLAN 30 de la planta es /27 porque en cosecha se suman laptops y técnicos.

### 5.3 Direcciones fijas y otras redes

| Equipo o red | Dirección | Para qué |
|---|---|---|
| JUL-RT-01 y SJO-RT-01 | `.1` de cada VLAN | Gateway; DHCP de las VLAN de usuarios |
| WAN Juliaca | 203.0.113.10/30 (ejemplo, RFC 5737) | IP pública fija: recibe la VPN. Una sola dirección: /30 con el gateway del proveedor |
| WAN San Juan del Oro | 100.64.x.x (RFC 6598) | Starlink, detrás de CGNAT |
| Enlace con el router 4G | 192.168.8.0/24 en Juliaca · 192.168.9.0/24 en San Juan del Oro | Router 4G .1, router de la sede .2 |
| Switch, AP-01 y AP-02 | 10.1.99.2–.4 · 10.2.99.2–.4 | Gestión |
| JUL-SRV-01 | 10.1.40.2 | Acopio, archivos, monitoreo y Syslog |
| JUL-NVR-01 · SJO-NVR-01 | 10.1.60.2 · 10.2.60.2 | Grabadores |
| Cámaras | Red interna de cada NVR, con IP fija que da el NVR | Sin ruta: no se ven desde la red |
| PC de TI | 10.1.10.5 | La única que administra |
| Impresoras | `.2` de su VLAN | Fijas para que todos las encuentren |
| 10.3.0.0/16 | Reservado | Un tercer acopio |

**Ejemplo de cálculo:** Administración de Juliaca necesita 16 direcciones. Un /28 da 14 útiles (no alcanza); un /27 da 30. Red `10.1.10.0/27`, gateway `.1`, broadcast `.31`, DHCP de `.6` a `.30`.

![[LLD-CAC-SJO.png]]

---

## 6. Conmutación y enrutamiento

- **Troncal 802.1Q** entre el router y el switch de cada sede. El router tiene una subinterfaz por VLAN, que es su gateway.
- **Un switch por sede**, sin enlaces redundantes entre switches. Por eso **no se configura la raíz de spanning tree**: no hay ningún bucle que cortar. RSTP (IEEE 802.1w, hoy dentro de 802.1Q) queda activo, sin raíz ni prioridades configuradas, solo como protección.
- **PortFast y BPDU Guard** en los puertos de acceso. Si alguien une dos tomas de pared con un cable, el switch recibe su propio BPDU por ese puerto y lo apaga (E9).
- **PoE (802.3at)** del switch solo para los AP. Las cámaras toman PoE del NVR.
- **Puertos libres apagados**, para que nadie conecte un equipo sin autorización.

**Rutas estáticas** de cada router:

| Router | Destino | Salida | Prioridad |
|---|---|---|---|
| JUL-RT-01 | 0.0.0.0/0 | Fibra | AD 1, principal |
| JUL-RT-01 | 0.0.0.0/0 | 192.168.8.1 (4G) | AD 10, flotante |
| SJO-RT-01 | 0.0.0.0/0 | Starlink | AD 1, principal |
| SJO-RT-01 | 0.0.0.0/0 | 192.168.9.1 (4G) | AD 10, flotante |

El tráfico hacia la otra sede (10.1.0.0/16 ↔ 10.2.0.0/16) sale por la ruta por defecto, y antes de salir lo captura la **crypto ACL** de la VPN, que lo cifra (§8). Por eso no necesita una ruta propia.

La ruta **flotante** solo se usa si desaparece la principal. Pero si se corta la fibra o falla el satélite, el cable hacia la ONT o la antena sigue conectado y la ruta principal no desaparece sola. Por eso cada router tiene una **sonda (IP SLA)**: cada pocos segundos hace ping a una IP de Internet por el enlace principal, y si deja de responder retira esa ruta y entra la del 4G. Cuando la sonda vuelve a responder, regresa a la principal.

---

## 7. Conectividad WAN

| Sede | Principal | Respaldo | Necesita |
|---|---|---|---|
| Juliaca | Fibra de 100 Mbps con IP pública fija (S) | 4G | ≈ 75 Mbps |
| San Juan del Oro | Starlink (S) | 4G, si hay cobertura (S) | ≈ 26 Mbps |

**Cálculo del ancho de banda** (supuestos: 50 % de usuarios a la vez, 1,5 Mbps por usuario, 50 % de margen):

- **Juliaca:** 31 × 50 % × 1,5 = 23 Mbps; + 2 videollamadas (6) + Wi‑Fi de visitas limitado (10) + tráfico con la planta (10) = 49 Mbps; con margen ≈ 75 → **se contratan 100 Mbps**.
- **San Juan del Oro:** 13 usuarios (6 PCs, 3 laptops y 4 técnicos) × 50 % × 1,5 ≈ 10 Mbps; + Wi‑Fi de productores (5) + 4 cámaras vistas a distancia (2) = 17 Mbps; con margen ≈ 26 Mbps. Starlink lo cubre.

**Cuando la planta está en 4G**, el Wi‑Fi de productores se corta para no gastar los datos del respaldo. Lo hace la misma sonda IP SLA: cuando Starlink cae, activa un script del router (EEM) que apaga la subinterfaz de la VLAN 50, y al volver Starlink la enciende. Una ACL de salida en el 4G no sirve: el NAT se aplica antes y la ACL ya no ve las direcciones de la VLAN 50.

**Límite conocido (riesgo aceptado):** la IP fija de Juliaca es la única puerta de entrada de la VPN. Si se corta la fibra y Juliaca pasa al 4G, también queda detrás de CGNAT, y la VPN no vuelve hasta que regrese la fibra. Juliaca sigue con Internet y la planta sigue registrando el acopio; los datos se sincronizan después. Contratar una segunda IP fija solo para esta falla sería sobredimensionar.

---

## 8. VPN site-to-site IPsec: por qué, qué se necesita y cómo se levanta

### 8.1 Por qué hace falta una VPN

La VPN no se pone "porque sí": se usa cuando un tráfico privado debe cruzar una red no confiable. Con el árbol de decisión del curso:

1. ¿La aplicación está hecha para Internet, con HTTPS y autenticación fuerte? **No:** el sistema de acopio está en un servidor interno.
2. ¿Una sede debe comunicarse con la otra como red privada? **Sí** → **VPN site-to-site**.

La planta cumple los tres casos que justifican una VPN:

| Caso de VPN | En la cooperativa | Flujo |
|---|---|---|
| **Servidor interno en la sede principal** | JUL-SRV-01 (10.1.40.2) guarda el sistema de acopio y los archivos, en una red privada no publicada en Internet | Laptop de acopio y caja de SJO → servidor |
| **Administración remota de infraestructura** | TI administra y vigila los equipos de SJO sin exponer SSH ni SNMP a Internet | PC de TI y servidor → VLAN 99 de SJO; servidor → NVR de SJO; Syslog de SJO → servidor |
| **Sincronización entre sedes** | Compras del día, parcelas de la EUDR, caja de la planta y revisión del video de una pesada | SJO VLAN 10 y 30 → servidor; Administración de JUL → NVR de SJO |

**Salida local a Internet (split tunnel):** solo el **tráfico interesante** entra al túnel. El Wi‑Fi, la navegación y el correo salen por el proveedor de cada sede. Son pocos megabytes al día por la VPN.

### 8.2 Qué se necesita

1. **Dos routers-firewall con IPsec IKEv2 y NAT-T.** Se verifica al elegir el modelo; en Cisco, por ejemplo, exige una licencia de seguridad.
2. **Una punta alcanzable desde Internet:** la IP pública fija de Juliaca, con UDP 500 y 4500 abiertos hacia su router.
3. **Juliaca acepta a la planta como peer dinámico.** No conoce la IP de la planta, porque cambia y está detrás de CGNAT. La reconoce por su identidad IKE y por la PSK o el certificado.
4. **Crypto ACL (tráfico interesante):** 10.1.0.0/16 ↔ 10.2.0.0/16. Lo que no coincide sale sin cifrar a Internet.
5. **Ese tráfico excluido del NAT.** Si el router lo traduce antes de cifrarlo, ya no coincide con la crypto ACL (E4).
6. **Los mismos parámetros en las dos puntas**, con la recomendación del NIST (SP 800-77 Rev. 1):
   - Autenticación mutua con clave compartida (PSK) larga o con certificado X.509.
   - Cifrado AES-256-GCM, que también comprueba la integridad de cada paquete, y SHA-384 en IKE para derivar las claves.
   - Diffie-Hellman grupo 20 (ECDH P-384).
   - El mismo *lifetime* de las SA.
7. **ACL del firewall** que solo dejan pasar los flujos de 8.1.

### 8.3 Cómo se levanta

1. **SJO llama:** envía `IKE_SA_INIT` a 203.0.113.10 por UDP 500, con sus algoritmos y el intercambio Diffie-Hellman. Las dos puntas calculan una clave común sin enviarla.
2. **Detectan el NAT:** ven que hay CGNAT en el camino y pasan a **UDP 4500 (NAT-T)**.
3. **Fase 1 (`IKE_AUTH`):** cada punta demuestra quién es con la PSK o el certificado. Queda la **SA IKE**, el canal seguro de control.
4. **Fase 2:** por ese canal se negocia la **SA ESP** (protocolo 50, modo túnel) para el tráfico interesante, con sus algoritmos, SPI y *lifetime*. Cada sentido tiene su propia SA. AH (protocolo 51) no sirve: no cifra y no atraviesa NAT.
5. **Viajan los datos:** cada paquete original se cifra y se encapsula en ESP, dentro de UDP 4500.
6. **Se mantiene vivo:**
   - Un *keepalive* cada unos 20 s mantiene abierta la traducción del CGNAT.
   - DPD detecta si la otra punta se cayó, y entonces SJO vuelve a llamar.
   - Las SA se renuevan antes de que venza su *lifetime*.

### 8.4 Diagnóstico por paso

| Dónde se queda | Causa probable |
|---|---|
| Paso 1, no hay respuesta | Juliaca no es alcanzable, o el UDP 500/4500 está bloqueado |
| Paso 3, se rechaza | La PSK o los parámetros no coinciden |
| Fase 2 arriba, pero no pasa tráfico | El NAT traduce el tráfico antes de cifrarlo, o la crypto ACL no coincide en las dos puntas (E4) |
| Juliaca intenta llamar y nunca sube | La planta está detrás de CGNAT: solo puede iniciar SJO (E5) |

---

## 9. Seguridad

| Zona | VLAN | Confianza |
|---|---|---|
| Gestión | 99 | Muy alta: solo la PC de TI (10.1.10.5), por SSH |
| Interna | 10, 20, 30, 40 | Alta: cada área llega solo al servidor |
| Video | 60 | Baja: solo el NVR; las cámaras quedan en su red interna |
| Visitas | 50 | Ninguna: solo Internet |

**Matriz de acceso** (ACL en cada router; fila = quién inicia, columna = destino; firewall con estado, así que las respuestas vuelven solas):

| Origen | Admin 10 | Comercial 20 | Café 30 | Servidor 40 | CCTV 60 | Gestión 99 | Otra sede (VPN) | Internet |
|---|---|---|---|---|---|---|---|---|
| Admin 10 | — | No | No | Sí | Ver video | No | Servidor y NVR | Sí |
| Comercial 20 | No | — | No | Sí | No | No | No | Sí |
| Café 30 | No | No | — | Sí | No | No | Solo servidor | Sí |
| Servidor 40 | No | No | No | — | SNMP | SNMP (UDP 161) | Monitoreo | Alertas y actualizaciones |
| Visitas 50 | No | No | No | No | No | No | No | Solo esto |
| CCTV 60 (NVR) | No | No | No | No | — | No | No | No |
| Gestión 99 | No | No | No | Syslog | No | — | Syslog | No |
| PC de TI | Sí | Sí | Sí | Sí | Sí | SSH / HTTPS | Sí | Sí |

**Wi‑Fi:**

- `CAC-Visitas` (Juliaca) y `CAC-Productores` (SJO) → VLAN 50, WPA2/WPA3 con una clave que se cambia cada campaña.
  - Clientes aislados entre sí.
  - Límite de unos 2 Mbps por usuario.
- `CAC-Campo` (SJO) → VLAN 30, con una clave que solo conoce el personal, para que los técnicos sincronicen las parcelas.

| Riesgo | Medida |
|---|---|
| Un productor intenta entrar a la red interna | VLAN 50 que solo sale a Internet; clientes aislados |
| Una cámara es hackeada | Las cámaras están en la red interna del NVR, sin ruta hacia la cooperativa ni hacia Internet |
| Salto de VLAN (*VLAN hopping*) | VLAN nativa 999 sin equipos |
| Cambio de configuración no autorizado | SSH v2 solo desde la PC de TI, por la VLAN 99 |
| Alguien lee el tráfico entre sedes | IPsec cifra el túnel |
| Un equipo conectado sin permiso | Puertos libres apagados |
| Un bucle de cable | BPDU Guard en los puertos de acceso |

---

## 10. Servicios de red

### 10.1 DHCP (RFC 2131): dónde está y quién lo usa

- **Dónde:** en el router de cada sede. El router ya es el gateway de cada VLAN, así que recibe directamente la petición del equipo y no necesita un relé. Además sigue funcionando si se cae la VPN.
- **Con DHCP:** solo los equipos que consumen servicios: PC, laptops y celulares (VLAN 10, 20, 30 y 50).
- **Con IP fija, excluida del rango del DHCP:** todo lo que otros deben encontrar: router, switch, AP, servidor, NVR e impresoras. Se configura a mano en el equipo. Así nunca cambian de dirección. Las VLAN 40, 60 y 99 no tienen DHCP.
- **La otra forma válida es la reserva:** una tabla en el DHCP que da siempre la misma IP a una MAC. Sirve para las impresoras. Para el servidor, el NVR y los equipos de red se prefiere la IP configurada en el propio equipo, que no depende de que el DHCP responda.
- **Las cámaras y el grabador:** cada cámara se conecta a un puerto PoE del NVR, que le da una dirección fija de su propia red interna. No pasan por el router ni por el DHCP de la cooperativa; desde la red solo se ve el NVR (`10.2.60.2`).
- **Visitas:** préstamo de **1 hora**. En cosecha llegan más celulares al día que las 57 direcciones del rango; con un préstamo de un día se agotarían (E7).

### 10.2 DNS

**Decisión:** no se monta un servidor DNS propio. El DHCP entrega el DNS del proveedor y uno público de respaldo.

**Por qué:** ningún servicio interno necesita nombre: el servidor y el NVR se usan por su IP fija. Un DNS local sería un equipo más que mantener sin función para el negocio. Se justificaría si hubiera un sistema interno al que entra mucha gente por nombre, o un dominio de Windows.

### 10.3 Otros

| Servicio | Dónde | Por qué así |
|---|---|---|
| NAT/PAT (RFC 3022) | Router de cada sede, solo hacia Internet | El tráfico interesante de la VPN se excluye del NAT |
| CGNAT (RFC 6598) | Lo aplica Starlink | El diseño lo resuelve con la VPN iniciada por la planta |
| NTP (RFC 5905) | Cada router toma la hora de Internet y la da a su sede | El NVR y los registros tienen la hora correcta, necesaria para aclarar un reclamo de peso |

---

## 11. Energía: UPS

**Para qué:** mantener la conexión durante un corte y apagar el servidor sin dañar los datos. No respalda todo: en el diagrama, cada equipo respaldado lleva la etiqueta **UPS**.

| Prioridad | San Juan del Oro | Juliaca | ¿Lleva UPS? |
|---|---|---|---|
| 1. Conexión | Starlink, router, switch (que alimenta los AP), router 4G | ONT, router, switch (que alimenta los AP), router 4G | Sí |
| 2. Datos | — | Servidor | Sí, y se apaga solo por USB |
| 3. Video | NVR y 8 cámaras (≈ 55 W) | NVR y 4 cámaras (≈ 30 W) | **No**: en la planta sumaría un 40 % de carga y la conexión duraría unos 8 minutos menos, o habría que comprar un UPS mayor. El video no se necesita para comprar ni pagar |
| 4. PC de escritorio | No | No | No |

La laptop de acopio tiene batería propia: el acopio no depende del UPS.

**Dimensionamiento** (consumos típicos, a confirmar en la ficha técnica de cada equipo):

| Sede | Cálculo | Total |
|---|---|---|
| San Juan del Oro | Starlink 65 W + router 20 + switch y 2 AP 45 + 4G 8 | **≈ 140 W** |
| Juliaca | ONT 10 W + router 20 + switch y 2 AP 60 + 4G 8 + servidor 80 | **≈ 180 W** |

**Capacidad:** 180 W × 1,25 de margen ÷ 0,6 de factor de potencia ≈ 375 VA. Alcanzaría un UPS de 650 VA, pero con una sola batería daría unos 10 minutos. Se elige uno de **1 000 VA interactivo con regulador incluido (AVR)**, de S/ 350 a 600 (S), para tener **unos 20–30 minutos** (S). No es un UPS en línea, que es el caro, y su regulador reemplaza al regulador aparte.

Un corte de horas no se cubre: el acopio sigue en la laptop y sincroniza cuando vuelve la luz (E13).

**Dónde van los equipos (S):** en cada sede, el router, el switch, el router 4G y el UPS van en un **gabinete de pared con llave** en la oficina de administración; en Juliaca, también el servidor y la ONT. Así comparten el UPS, el servidor llega a él por USB y nadie los manipula. Fuera del gabinete quedan:

- **Las antenas:** la de Starlink en el techo de la planta y la del 4G donde haya mejor señal, con su cable hasta el gabinete. Llevan **puesta a tierra y protector contra sobretensiones**, porque en la selva son comunes las tormentas eléctricas.
- **Los AP:** reciben energía por PoE desde el switch.

El cableado es **Cat 6 (ANSI/TIA‑568.2‑D)**, con tramos de hasta 90 m desde el switch. Si el AP de exterior del patio de acopio queda más lejos, se usa fibra o un switch pequeño. Todo esto entra en la partida de cableado e instalación (§14).

---

## 12. Administración y monitoreo

| Elemento | Decisión | Por qué |
|---|---|---|
| Acceso a los equipos | SSH v2, solo desde la PC de TI, por la VLAN 99; los de la planta, por la VPN | SSH cifra; Telnet envía la clave en claro |
| Software | Zabbix o LibreNMS en JUL-SRV-01 | Software libre, sin licencia |
| SNMPv3 (RFC 3414) | El servidor consulta cada pocos minutos el estado de cada equipo | v1 y v2c envían la clave sin cifrar |
| Syslog (RFC 5424) | Todos los equipos envían sus eventos al servidor | Saber qué pasó y cuándo |
| Alertas | Equipo caído, VPN caída, paso al 4G, UPS en batería | Enterarse antes de que llamen los usuarios. El servidor las envía por correo, así que sale a Internet |
| Corte de luz | En Juliaca el UPS avisa al servidor por USB. En la planta no hay servidor: el NVR, que no va al UPS, deja de responder mientras el router sigue | Se detecta sin comprar una tarjeta de red para el UPS |
| Copias | Disco espejo en el servidor y una copia semanal en un disco externo que se guarda fuera de la oficina | Contabilidad, padrón y parcelas no se pueden perder |
| Telemetría | **Evaluada y descartada** | Para unos 12 equipos de red, SNMP y Syslog bastan |

---

## 13. Disponibilidad y troubleshooting

**Lo que no se duplica, y por qué:** no hay un segundo router ni un segundo switch por sede. Duplicarlos duplicaría el costo, y una caída de unas horas es tolerable porque el acopio no depende de la red y hay respaldo de enlace.

**Método para razonar una falla sobre el diagrama:** 1) ubicar qué falla y en qué capa; 2) seguir los caminos que pasan por ese punto; 3) separar lo que se cae de lo que sigue; 4) detectar; 5) resolver y prevenir con el diseño.

![[Troubleshooting-CAC-SJO.png]]

| # | Qué falla | Qué se interrumpe | Qué sigue funcionando | Qué lo cubre |
|---|---|---|---|---|
| E1 | Se corta la fibra de Juliaca | La VPN, hasta que vuelva la fibra | Internet de Juliaca por 4G; el acopio, sin conexión | Ruta flotante con IP SLA; acopio local |
| E2 | Se cae Starlink | Menos de un minuto de Internet y VPN; el Wi‑Fi de productores | El acopio y Juliaca | Flotante con IP SLA; la VPN vuelve por 4G (NAT-T) |
| E3 | Se cae la VPN, con Internet | Comunicación entre sedes | Internet y red de cada sede | SJO vuelve a llamar sola (DPD) |
| E4 | El NAT traduce el tráfico hacia la otra sede | Comunicación entre sedes: la VPN sube, pero no pasa nada | Internet | Tráfico interesante excluido del NAT |
| E5 | Juliaca intenta iniciar la VPN | La VPN nunca sube | Todo lo demás | La inicia SJO (CGNAT) |
| E6 | Avería de JUL-RT-01 | Internet, VPN e inter-VLAN en Juliaca | Cada VLAN por dentro; toda la planta | Riesgo aceptado; configuración respaldada |
| E7 | Se agotan las direcciones del Wi‑Fi en cosecha | Los celulares nuevos no se conectan | Todo lo demás | /26 con préstamo de 1 h |
| E8 | Avería de SJO-SW-01 | Wi‑Fi, VPN y video en vivo de la planta | El acopio en la laptop; Juliaca | Configuración respaldada; reemplazo |
| E9 | Alguien une dos tomas de pared con un cable | Solo ese puerto | Todo lo demás | BPDU Guard |
| E10 | PC en el puerto de otra área | Esa PC queda en otra VLAN | Todo lo demás | Puertos documentados; la IP lo delata (10.1.20.x en Admin.) |
| E11 | El troncal no lleva una VLAN | Esa VLAN completa | Las demás VLAN | Lista de VLAN permitidas |
| E12 | Un productor intenta entrar | Nada (se bloquea) | Su Internet | VLAN 50 solo a Internet; clientes aislados |
| E13 | Corte de luz largo en la planta | Video (sin UPS); luego la conexión | El acopio en la laptop | UPS por prioridad; sincroniza al volver |
| E14 | Comercial intenta administrar un switch | Nada (se bloquea) | Todo | VLAN 99 y SSH desde la PC de TI |
| E15 | Hay conexión pero no abren páginas | La navegación por nombre | La conexión por IP, el acopio y la VPN | El DHCP entrega un DNS de respaldo |

---

## 14. Costos y viabilidad

Rangos de referencia (S), a confirmar con cotizaciones en tiendas peruanas. No incluyen PCs ni laptops.

| Partida | Equipos | S/ |
|---|---|---|
| Red de Juliaca | Router-firewall con IPsec, router 4G, switch 48 p. administrable, 2 AP Wi‑Fi 6, servidor con 2 discos y disco externo, NVR 4 c. PoE, UPS 1 000 VA | 6 600 – 16 300 |
| Red de San Juan del Oro | Router-firewall con IPsec, kit Starlink (S/ 749–1 099), router 4G con antena, switch 24 p. administrable, 2 AP Wi‑Fi 6 (1 de exterior), NVR 8 c. PoE, UPS 1 000 VA | 4 350 – 11 000 |
| Cámaras IP | 12 unidades, si no existen ya (S) | 1 800 – 4 200 |
| Cableado e instalación | Ambas sedes: cableado Cat 6, gabinetes y puesta a tierra de las antenas (S) | 2 500 – 5 000 |
| **Total** | | **15 250 – 36 500** |

| Servicio mensual | S/ al mes |
|---|---|
| Fibra de 100 Mbps con IP fija, Juliaca (S) | 250 – 600 |
| Starlink, San Juan del Oro (residencial o prioritario) | 150 – 335 |
| Datos 4G de respaldo, dos sedes (S) | 100 – 240 |
| **Total** | **≈ 500 – 1 200** |

**Viabilidad:** la inversión máxima es el **0,6 %** de un año de ventas (S/ 6,3 millones), y el Internet de un año, el 0,2 %. La versión anterior del diseño costaba hasta S/ 45 900; quitar lo que no tenía función ahorra unos S/ 9 000.

---

## 15. Implementación por fases

| Fase | Cuándo | Qué se hace |
|---|---|---|
| 1 | Antes de la próxima cosecha | Red de las dos sedes, VPN, respaldo 4G, UPS, acopio digital con la laptop |
| 2 | Durante la primera campaña | Ajuste del monitoreo y de las copias |
| 3 | Entre campañas | Padrón georreferenciado de parcelas (EUDR) y costos por etapa |
| 4 | Crecimiento | Otros acopios del valle con el bloque 10.3.0.0/16 y el mismo modelo |

---

## 16. Normas por nivel jerárquico

Cada norma corresponde al nivel donde trabaja y a una función de la red. Solo figuran las que el diseño usa; en el diagrama están en la columna derecha de cada franja.

| Nivel | Función | IEEE, ITU-T o 3GPP | RFC |
|---|---|---|---|
| WAN | Salida a Internet y respaldo | Fibra GPON, ITU‑T G.984 (S) · 4G LTE, 3GPP | CGNAT 6598 · IP de ejemplo 5737 |
| WAN, entre sedes | VPN cifrada que inicia SJO | — | IPsec 4301 · ESP 4303 · IKEv2 7296 · NAT‑T 3948 |
| Núcleo colapsado y perímetro | Enrutar entre VLAN, filtrar, traducir, dar direcciones y hora; detectar la caída del enlace | 802.1Q (subinterfaces) | Privadas 1918 · VLSM/CIDR 4632 · NAT 3022 · DHCP 2131 · NTP 5905 · ICMP 792 (sonda IP SLA) |
| Acceso | VLAN por área, sin bucles y PoE para los AP | 802.1Q · 802.1w (RSTP, hoy dentro de 802.1Q) · 802.3ab · 802.3at · cableado Cat 6 ANSI/TIA‑568.2‑D | — |
| Acceso Wi‑Fi y servicios | Wi‑Fi por SSID; monitoreo y gestión | 802.11ax · 802.11i (WPA2) y WPA3 | SNMPv3 3411–3418 · Syslog 5424 · SSH 4253 |
| Equipos finales | PC, celulares y cámaras | 802.3ab · 802.11ax/ac · 802.3af (PoE del NVR a las cámaras) | DNS 1035 (el del proveedor) |

**No se usan porque aquí no tienen función:** OSPF (RFC 2328), LACP (IEEE 802.1AX), MPLS (RFC 4364), 802.1X con RADIUS, DNS propio y telemetría (§3.2 y §3.4).

---

## 17. Fuentes

- Web oficial de la cooperativa: https://www.cacsanjuandeloro.org/
- Tesis UPeU (2023), costos de exportación, campaña 2019: https://repositorio.upeu.edu.pe/bitstreams/2877a022-6ab3-4f09-b0fd-efc80f9b3dc0/download
- Registros de exportación (dirección en Juliaca): https://panjiva.com/Cooperativa-Agraria-Cafetalera/1056800
- Central Café y Cacao del Perú: https://centralcafeycacao.org.pe/cooperativas-socias/coop_sanjuandeloro/
- Red regional de fibra de Puno (PRONATEL): https://www.pronatel.gob.pe/sproyectos/proy_regional_puno.html
- Redes regionales detenidas (2026): https://www.ruwamux.com/post/las-redes-regionales-de-fibra-%C3%B3ptica-en-per%C3%BA-infraestructura-desplegada-burocracia-detenida-y-el-c
- Precios de Starlink en Perú: https://selectra.com.pe/internet/internet-cobertura/starlink (oct. 2026) · https://www.infobae.com/tecno/2025/11/22/starlink-baja-los-precios-de-sus-kit-mini-y-estandar-en-peru/
- Cobertura 4G por distrito (OSIPTEL, "Checa tu señal"): https://www.gob.pe/institucion/osiptel/noticias/1198341-cual-es-la-empresa-que-garantiza-la-mayor-cobertura-movil-en-tu-distrito-averigualo-con-checa-tu-senal-del-osiptel
- Taller de la EUDR en San Juan del Oro (MIDAGRI): https://www.gob.pe/institucion/midagri/noticias/1288621-midagri-promotes-implementation-of-the-eudr-regulation-with-regional-workshop-in-puno
- Material del curso: Redes II, semanas 11–12 (VPN site-to-site, IPsec, árbol de decisión).
- NIST SP 800-77 Rev. 1, *Guide to IPsec VPNs* (2020).
- Desborde del río San Juan del Oro: https://andina.pe/agencia/noticia-emergencia-puno-desborde-rio-san-juan-del-oro-causo-danos-238-viviendas-1023099.aspx
