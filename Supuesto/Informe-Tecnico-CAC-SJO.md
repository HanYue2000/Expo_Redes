---
title: "Informe técnico — Red de dos sedes para la CAC San Juan del Oro"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, supuesto, informe]
created: 2026-12-12
modified: 2026-12-13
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

Se propone una red de **dos sedes unidas por una VPN IPsec sobre Internet**. Juliaca tiene fibra con IP pública fija. San Juan del Oro usa Internet satelital detrás de CGNAT, por eso **la VPN la inicia la planta**. Cada sede tiene un router con firewall, switches administrables y VLAN por función, y un enlace 4G de respaldo. Los servicios básicos (DHCP, DNS) están en cada sede, para que **el acopio siga funcionando aunque se caiga la conexión**. Una sola persona de TI administra todo desde Juliaca, con SSH v2, SNMPv3, Syslog y NTP.

La inversión es de **S/ 20 000 a 46 000** y el Internet de las dos sedes cuesta **S/ 550 a 1 200 al mes** (S). Es menos del 1 % de un año de ventas de la cooperativa.

---

## 2. La empresa y su situación

| Dato | Valor | Fuente |
|---|---|---|
| Razón social | Cooperativa Agraria Cafetalera San Juan del Oro Ltda. | Web oficial |
| Fundación | 1956 como asociación; cooperativa desde 1961 | Web oficial |
| Socios | 1 200 activos | Web oficial |
| Sede de acopio | San Juan del Oro, provincia de Sandia | Web oficial, RUC |
| Oficina | Av. Manuel Núñez Butrón 460, Juliaca | Web oficial, Panjiva |
| Exportación | ~400 t de café al año; certificados orgánico, Fairtrade y SPP | Web oficial |
| Ventas estimadas | ~S/ 6,3 millones al año (8 700 qq × US$ 197 × S/ 3,70) | Tesis UPeU (2023) |

**Problemas que la red ayuda a resolver** (tesis UPeU 2023, campaña 2019, salvo que se indique):

- El **30 % de las compras** del acopio se hacía sin comprobante.
- No hay información de costos por etapa; la administración pesa el 53,8 % del costo.
- La exportación a Europa exige trazabilidad y geolocalización de parcelas (Reglamento EUDR).
- El valle no tiene fibra: la red regional de PRONATEL en Puno no está operativa.
- Lluvias y cortes de luz frecuentes en el valle (S).

---

## 3. Necesidades y criterios de diseño

### 3.1 De la necesidad a la decisión

| # | Necesidad | Decisión de diseño | Si falla, qué pasa |
|---|---|---|---|
| N1 | Registrar cada compra de café y verla en Juliaca | VPN IPsec entre sedes; app de acopio que funciona sin conexión | La planta registra localmente y sincroniza al volver |
| N2 | El acopio no puede parar en cosecha | 4G de respaldo, DHCP y DNS locales, UPS | El router pasa solo al 4G |
| N3 | Los productores esperan y piden Wi‑Fi | VLAN 50 que solo sale a Internet | No llegan a la red interna |
| N4 | Vigilar el almacén y la balanza | VLAN 60 de cámaras, grabación local, sin Internet | Una cámara hackeada queda aislada |
| N5 | El valle no tiene IP pública (CGNAT) | La planta inicia la VPN hacia la IP fija de Juliaca | Juliaca no podría iniciarla |
| N6 | Una sola persona de TI, en Juliaca | Gestión remota por SSH v2 en la VLAN 99; monitoreo central | Si cae la VPN, la planta funciona pero no se administra a distancia |
| N7 | Correo y videollamadas con compradores | Fibra de 100 Mbps en Juliaca | El 4G mantiene el correo |
| N8 | Datos contables y de socios sensibles | Administración separada; tráfico entre sedes cifrado | Comercial y el Wi‑Fi no llegan a Administración |
| N9 | Presupuesto de cooperativa | VPN en vez de MPLS, equipos PYME, software libre | — |
| N10 | Luz inestable en el valle | UPS y regulador de voltaje | Un corte breve no apaga la red |
| N11 | Crecer a otros acopios | Bloque 10.3.0.0/22 reservado | La nueva sede se añade igual que la planta |

### 3.2 Criterios

**Adecuación** (nada sin necesidad) · **costo real** · **disponibilidad donde importa** (el acopio) · **segmentación** · **simplicidad** (una sola persona de TI) · **gestión remota** · **escalabilidad** · **diagnosticable**.

### 3.3 Decisiones y alternativas descartadas

| Decisión | Alternativa descartada | Por qué |
|---|---|---|
| VPN IPsec sobre Internet | MPLS | Cuesta mucho más y no llega al valle |
| Rutas estáticas con ruta flotante | OSPF | Dos sedes y un solo camino: no hay rutas que calcular |
| Router con firewall que también hace el inter-VLAN | Switch de capa 3 + firewall dedicado | Con este tráfico basta; así todo el tráfico entre VLAN pasa por el firewall |
| LACP solo entre los switches de Juliaca | LACP en todos los enlaces | Es el único enlace entre switches |
| Starlink en el valle | Fibra o radioenlace | No hay fibra; el radioenlace exige línea de vista a 8 h de distancia |
| 4G como respaldo | Segundo proveedor fijo | No existe en el valle; el 4G es barato y solo se usa en emergencias |
| SNMPv3 + Syslog | Telemetría | Para unos 15 equipos de red no se justifica |

---

## 4. Arquitectura (HLD)

![[HLD-CAC-SJO.png]]

Cada sede tiene **tres niveles**: router con firewall, switch y equipos finales.

| Sede | Equipos de red | Usuarios y equipos |
|---|---|---|
| Juliaca | JUL-RT-01, JUL-SW-CORE-01 (24 puertos PoE), JUL-SW-ACC-01 (48 puertos), JUL-AP-01 a 03, JUL-LTE-01 | 31 usuarios (S), 12 cámaras (S), servidor de monitoreo, NAS, NVR |
| San Juan del Oro | SJO-RT-01, SJO-SW-01 (24 puertos PoE), SJO-SW-02 (8 puertos PoE, cámaras), SJO-AP-01 y 02, SJO-SAT-01, SJO-LTE-01 | 14 usuarios y equipos de acopio (S), 8 cámaras (S), NVR |

**Nombres:** `SEDE-TIPO-NN`. `JUL` Juliaca, `SJO` San Juan del Oro; `RT` router, `SW` switch, `AP` Wi‑Fi, `LTE` router 4G, `SAT` antena satelital, `SRV` servidor, `NAS` almacenamiento, `NVR` grabador.

**Recorrido de un dato:** PC de acopio → SJO-SW-01 → SJO-RT-01 → túnel VPN → JUL-RT-01 → JUL-SW-CORE-01 → JUL-SRV-01.

---

## 5. Direccionamiento y VLAN (LLD)

Direcciones privadas (RFC 1918). Un **bloque /22 por sede** y **VLSM** dentro de cada bloque, de la subred más grande a la más pequeña. Ninguna VLAN pasa del 65 % de uso. La VLAN nativa de los troncales es la **999**, sin equipos.

### 5.1 Juliaca — 10.1.0.0/22

| VLAN | Nombre | Hosts | Subred | Gateway | Broadcast |
|---|---|---|---|---|---|
| 50 | WIFI_INVITADOS | 40 | 10.1.0.0/26 | 10.1.0.1 | 10.1.0.63 |
| 10 | ADMINISTRACION | 15 | 10.1.0.64/27 | 10.1.0.65 | 10.1.0.95 |
| 60 | CCTV | 12 | 10.1.0.96/27 | 10.1.0.97 | 10.1.0.127 |
| 20 | COMERCIAL | 8 | 10.1.0.128/28 | 10.1.0.129 | 10.1.0.143 |
| 30 | CALIDAD | 8 | 10.1.0.144/28 | 10.1.0.145 | 10.1.0.159 |
| 40 | SERVIDORES | 4 | 10.1.0.160/28 | 10.1.0.161 | 10.1.0.175 |
| 99 | GESTION | 6 | 10.1.0.176/28 | 10.1.0.177 | 10.1.0.191 |

### 5.2 San Juan del Oro — 10.2.0.0/22

| VLAN | Nombre | Hosts | Subred | Gateway | Broadcast |
|---|---|---|---|---|---|
| 50 | WIFI_PRODUCTORES | 40 | 10.2.0.0/26 | 10.2.0.1 | 10.2.0.63 |
| 10 | ADMINISTRACION | 6 | 10.2.0.64/28 | 10.2.0.65 | 10.2.0.79 |
| 30 | ACOPIO_CALIDAD | 8 | 10.2.0.80/28 | 10.2.0.81 | 10.2.0.95 |
| 60 | CCTV | 9 | 10.2.0.96/28 | 10.2.0.97 | 10.2.0.111 |
| 99 | GESTION | 4 | 10.2.0.112/28 | 10.2.0.113 | 10.2.0.127 |

### 5.3 Otras redes

| Red | Uso |
|---|---|
| 172.16.12.0/30 | Túnel VPN: Juliaca .1, San Juan del Oro .2 |
| 203.0.113.10/29 (ejemplo, RFC 5737) | IP pública fija de Juliaca |
| 100.64.0.0/10 (RFC 6598) | Dirección que asigna el proveedor satelital, detrás de CGNAT |
| 192.168.8.0/24 | Enlace router ↔ router 4G en cada sede |
| 10.3.0.0/22 | Reservado para un tercer acopio |

**Ejemplo de cálculo:** Administración de Juliaca necesita 15 direcciones. Un /28 da 14 útiles (no alcanza); un /27 da 30. El primer bloque libre tras el /26 del Wi‑Fi es .64 → red `10.1.0.64/27`, gateway `.65`, broadcast `.95`.

![[LLD-CAC-SJO.png]]

---

## 6. Conmutación y enrutamiento

- **Troncal 802.1Q** entre el router y el switch de cada sede; el router tiene una subinterfaz por VLAN, que es su gateway.
- **LACP (802.1AX)**: dos cables agregados entre JUL-SW-CORE-01 y JUL-SW-ACC-01. Si se corta uno, sigue el otro.
- **RSTP (802.1w)** en todos los switches, con el switch principal como raíz; **PortFast y BPDU Guard** en los puertos de acceso.
- **PoE (802.3af/at)** para puntos de acceso y cámaras.
- **SJO-SW-02** es un switch PoE de 8 puertos solo para cámaras, conectado a un puerto de acceso de la VLAN 60: el switch principal de la planta no tenía puertos suficientes (26 necesarios en 24).

**Rutas estáticas** de cada router:

| Router | Destino | Salida | Prioridad |
|---|---|---|---|
| JUL-RT-01 | Internet (0.0.0.0/0) | Fibra | Principal |
| JUL-RT-01 | Internet (0.0.0.0/0) | 4G | Flotante (menor prioridad) |
| JUL-RT-01 | 10.2.0.0/22 | Túnel VPN | — |
| SJO-RT-01 | Internet (0.0.0.0/0) | Starlink | Principal |
| SJO-RT-01 | Internet (0.0.0.0/0) | 4G | Flotante |
| SJO-RT-01 | 10.1.0.0/22 | Túnel VPN | — |

La ruta **flotante** solo se usa si desaparece la principal. El router comprueba periódicamente que el proveedor responde, para detectar la falla aunque el cable siga conectado.

---

## 7. Conectividad WAN

| Sede | Principal | Respaldo | Necesita |
|---|---|---|---|
| Juliaca | Fibra de 100 Mbps con IP pública fija (S) | 4G | ≈ 75 Mbps |
| San Juan del Oro | Starlink (S) | 4G, si hay cobertura (S) | ≈ 26 Mbps |

**Cálculo del ancho de banda** (supuestos: 50 % de usuarios a la vez, 1,5 Mbps por usuario, 50 % de margen):

- **Juliaca:** 31 × 50 % × 1,5 = 23 Mbps; + 2 videollamadas (6) + Wi‑Fi de visitantes limitado (10) + tráfico con la planta (10) = 49 Mbps; con margen ≈ 75 → **se contratan 100 Mbps**.
- **San Juan del Oro:** 14 × 50 % × 1,5 = 10,5 Mbps; + Wi‑Fi de productores (5) + 4 cámaras vistas a distancia (2) = 17,5 Mbps; con margen ≈ 26 Mbps. Starlink lo cubre.

**La VPN y el CGNAT.** El proveedor satelital comparte una IP pública entre muchos clientes (CGNAT), así que desde Internet nadie puede abrir una conexión hacia la planta. Por eso:

1. **La planta inicia** siempre la VPN hacia la IP fija de Juliaca (IKEv2).
2. La VPN viaja dentro de **UDP 4500 (NAT-T)**, que sí atraviesa el NAT.
3. Mensajes periódicos (*keepalive* y DPD) mantienen el túnel abierto y detectan si se cae.
4. Las cámaras de la planta no se publican en Internet: se ven a través de la VPN.

**Límite conocido (riesgo aceptado):** la IP fija de Juliaca es la única puerta de entrada de la VPN. Si se corta la fibra y Juliaca pasa al 4G, también queda detrás de CGNAT: ninguna sede puede recibir el túnel y la VPN no vuelve hasta que regrese la fibra. Juliaca sigue con Internet y la planta sigue registrando el acopio sin conexión; los datos se sincronizan después. Contratar una segunda IP pública fija solo para esta falla sería sobredimensionar.

---

## 8. Seguridad

| Zona | VLAN | Confianza |
|---|---|---|
| Gestión | 99 | Muy alta: solo la PC de TI (10.1.0.70), por SSH |
| Interna | 10, 20, 30, 40 | Alta |
| Cámaras | 60 | Baja: aisladas y sin Internet |
| Wi‑Fi | 50 | Ninguna: solo Internet |

**Matriz de acceso** (ACL en cada router; fila = origen, columna = destino):

| Origen | Admin. 10 | Comercial 20 | Calidad 30 | Servid. 40 | Cámaras 60 | Gestión 99 | Otra sede | Internet |
|---|---|---|---|---|---|---|---|---|
| Administración 10 | — | Sí | Sí | Sí | Solo NVR | No | Sí | Sí |
| Comercial 20 | No | — | No | Sí | No | No | No | Sí |
| Calidad / acopio 30 | No | No | — | Sí | No | No | Sí | Sí |
| Wi‑Fi 50 | No | No | No | No | No | No | No | Solo esto |
| Cámaras 60 | No | No | No | No | — | No | No | No |
| Gestión 99 | No | No | No | Monitoreo | No | — | Sí | No |
| PC de TI | Sí | Sí | Sí | Sí | Sí | SSH | Sí | Sí |

| Riesgo | Medida |
|---|---|
| Un productor intenta entrar a la red interna | VLAN 50 que solo sale a Internet |
| Una cámara es hackeada | VLAN 60 aislada y sin Internet |
| Salto de VLAN (*VLAN hopping*) | VLAN nativa 999 sin equipos |
| Cambio de configuración no autorizado | SSH v2 solo desde la PC de TI, por la VLAN 99 |
| Alguien lee el tráfico entre sedes | IPsec cifra el túnel |
| Un switch doméstico o un bucle | BPDU Guard y RSTP |

---

## 9. Servicios de red

| Servicio | Dónde | Por qué así |
|---|---|---|
| DHCP (RFC 2131) | Router de cada sede, un ámbito por VLAN | Si cae la VPN, la planta sigue dando direcciones |
| DNS (RFC 1035) | El router reenvía al DNS del proveedor, con uno público de respaldo | Funciona aunque caiga la VPN. Nombres internos en `home.arpa` (RFC 8375), no `.local` |
| NAT/PAT (RFC 3022) | Router de cada sede, hacia Internet | El tráfico entre sedes **no** se traduce (excepción de NAT) |
| CGNAT (RFC 6598) | Lo aplica el proveedor satelital | El diseño lo resuelve con la VPN iniciada por la planta |

---

## 10. Administración y monitoreo

| Elemento | Decisión | Por qué |
|---|---|---|
| Acceso a los equipos | SSH v2, solo desde la PC de TI, por la VLAN 99 (la planta, a través de la VPN) | SSH cifra; Telnet envía la clave en claro |
| Servidor | JUL-SRV-01 con Zabbix o LibreNMS | Software libre, sin licencia |
| SNMPv3 (RFC 3414) | Consulta periódica del estado de cada equipo | v1 y v2c envían la clave sin cifrar |
| Syslog (RFC 5424) | Todos los equipos envían sus eventos al servidor | Saber qué pasó y cuándo |
| NTP (RFC 5905) | Misma hora en todos los equipos | Comparar eventos de las dos sedes |
| Alertas | Equipo caído, enlace caído, VPN caída, paso al 4G, enlace saturado | Enterarse antes de que llamen los usuarios |
| Telemetría | **Evaluada y descartada** | Para unos 15 equipos de red, SNMP y Syslog bastan; la telemetría añade costo y complejidad sin necesidad |

---

## 11. Disponibilidad y troubleshooting

**Lo que no se duplica, y por qué:** no hay un segundo router por sede. Duplicar el equipo más caro duplicaría el costo, y una caída de unas horas es tolerable si hay respaldo de enlace y servicios locales.

**Método para razonar una falla sobre el diagrama:** 1) ubicar qué falla y en qué capa; 2) seguir los caminos que pasan por ese punto; 3) separar lo que se cae de lo que sigue; 4) detectar; 5) resolver y prevenir con el diseño.

![[Troubleshooting-CAC-SJO.png]]

| # | Qué falla | Qué se interrumpe | Qué sigue funcionando | Qué lo cubre |
|---|---|---|---|---|
| E1 | Fibra de Juliaca | La VPN, hasta que vuelva la fibra | Internet de Juliaca (por 4G); el acopio, sin conexión | Ruta flotante por 4G; app de acopio local |
| E2 | Starlink en la planta | Unos segundos de Internet y VPN | El acopio y Juliaca | 4G; DHCP y DNS locales |
| E3 | La VPN (con Internet) | Comunicación entre sedes | Internet y red local de cada sede | La planta reconecta sola |
| E4 | La regla de NAT incluye la otra sede | Comunicación entre sedes | Internet | NAT solo hacia Internet (excluye 10.0.0.0/8) |
| E5 | Juliaca intenta iniciar la VPN | La VPN nunca sube | Todo lo demás | La planta inicia (CGNAT) |
| E6 | Avería de JUL-RT-01 | Internet, VPN e inter-VLAN en Juliaca | Cada VLAN por dentro; la planta | Riesgo aceptado; configuración respaldada |
| E7 | Un cable del LACP | Nada | Todo | Dos cables agregados |
| E8 | Avería de SJO-SW-01 | La red local de la planta | Juliaca | Repuesto y configuración respaldada |
| E9 | Switch doméstico o bucle | Ese puerto | Todo lo demás | BPDU Guard y RSTP |
| E10 | PC en el puerto de otra área | Esa PC queda en otra VLAN | Todo lo demás | Puertos documentados |
| E11 | El troncal no lleva una VLAN | Esa VLAN completa | Las demás VLAN | Revisar las VLAN permitidas |
| E12 | Productor intenta entrar | Nada (se bloquea) | Su Internet | Wi‑Fi solo a Internet |
| E13 | Cámara hackeada | Nada fuera de la VLAN 60 | Todo | Cámaras aisladas |
| E14 | Comercial intenta administrar | Nada (se bloquea) | Todo | VLAN 99 + SSH desde la PC de TI |
| E15 | Hay conexión pero no abren páginas | La navegación por nombre | La conexión por IP | DNS local y de respaldo |

---

## 12. Costos y viabilidad

Rangos de referencia por unidad (S), a confirmar con cotizaciones en tiendas peruanas.

| Partida | Equipos | S/ |
|---|---|---|
| Red de Juliaca | Router-firewall, 4G, switch 24 p. PoE, switch 48 p., 3 Wi‑Fi 6, mini-PC de monitoreo, NAS, NVR 16 c., UPS | 8 350 – 19 900 |
| Red de San Juan del Oro | Router-firewall, kit Starlink (S/ 1 200), 4G con antena, switch 24 p. PoE, switch 8 p. PoE, 2 Wi‑Fi 6 (1 de exterior), NVR 8 c., UPS y regulador | 5 650 – 13 000 |
| Cámaras IP | 20 unidades, si no existen ya (S) | 3 000 – 7 000 |
| Cableado e instalación | Ambas sedes (S) | 3 000 – 6 000 |
| **Total** | | **20 000 – 45 900** |

| Servicio mensual | S/ al mes |
|---|---|
| Fibra de 100 Mbps con IP fija, Juliaca (S) | 250 – 600 |
| Starlink, San Juan del Oro (plan residencial o prioritario) | 193 – 335 |
| Datos 4G de respaldo, dos sedes (S) | 100 – 240 |
| **Total** | **≈ 550 – 1 200** |

**Viabilidad:** la inversión máxima es el **0,7 %** de un año de ventas (S/ 6,3 millones). Si la red ayuda a recuperar una parte del 30 % de compras sin comprobante, se paga sola.

---

## 13. Implementación por fases

| Fase | Cuándo | Qué se hace |
|---|---|---|
| 1 | Antes de la próxima cosecha | Red de las dos sedes, VPN, respaldo 4G, UPS, acopio digital |
| 2 | Durante la primera campaña | Ajuste del monitoreo, copias de seguridad |
| 3 | Entre campañas | Padrón georreferenciado de parcelas (EUDR) y costos por etapa |
| 4 | Crecimiento | Otros acopios del valle con el bloque 10.3.0.0/22 y el mismo modelo |

---

## 14. Normas

| IEEE | Uso | RFC | Uso |
|---|---|---|---|
| 802.3ab | Ethernet 1 Gb/s | 1918 · 4632 | Direcciones privadas · CIDR |
| 802.3af/at | PoE | 2131 · 1035 | DHCP · DNS |
| 802.1Q | VLAN y troncales | 3022 · 6598 | NAT · CGNAT |
| 802.1w | RSTP | 4301 · 7296 · 3948 | IPsec · IKEv2 · NAT-T |
| 802.1AX | LACP | 4253 · 3414 | SSH · SNMPv3 |
| 802.11ax | Wi‑Fi 6 | 5424 · 5905 · 5737 | Syslog · NTP · IP de ejemplo |

---

## 15. Fuentes

- Web oficial de la cooperativa: https://www.cacsanjuandeloro.org/
- Tesis UPeU (2023), costos de exportación, campaña 2019: https://repositorio.upeu.edu.pe/bitstreams/2877a022-6ab3-4f09-b0fd-efc80f9b3dc0/download
- Registros de exportación (dirección en Juliaca): https://panjiva.com/Cooperativa-Agraria-Cafetalera/1056800
- Central Café y Cacao del Perú: https://centralcafeycacao.org.pe/cooperativas-socias/coop_sanjuandeloro/
- Red regional de fibra de Puno (PRONATEL): https://www.pronatel.gob.pe/sproyectos/proy_regional_puno.html
- Redes regionales detenidas (2026): https://www.ruwamux.com/post/las-redes-regionales-de-fibra-%C3%B3ptica-en-per%C3%BA-infraestructura-desplegada-burocracia-detenida-y-el-c
- Precios de Starlink en Perú (nov. 2025): https://www.infobae.com/tecno/2025/11/22/starlink-baja-los-precios-de-sus-kit-mini-y-estandar-en-peru/ · https://www.peru-retail.com/starlink-baja-un-50-el-precio-de-su-servicio-de-internet-satelital-en-peru-cuanto-cuesta/
- Taller de la EUDR en San Juan del Oro (MIDAGRI): https://www.gob.pe/institucion/midagri/noticias/1288621-midagri-promotes-implementation-of-the-eudr-regulation-with-regional-workshop-in-puno
- Desborde del río San Juan del Oro: https://andina.pe/agencia/noticia-emergencia-puno-desborde-rio-san-juan-del-oro-causo-danos-238-viviendas-1023099.aspx
