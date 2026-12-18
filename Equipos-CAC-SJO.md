---
title: "Equipos físicos: marcas, modelos y especificaciones"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, equipos]
created: 2026-12-18
modified: 2026-12-18
node_size: 8
---

# Equipos físicos: marcas, modelos y especificaciones

Esta nota pone marca y modelo a cada equipo del diagrama y explica **qué necesidad cumple**. Son **modelos de referencia**: el diseño exige funciones, y cualquier equipo que las cumpla sirve. Los precios son de tiendas peruanas, consultados en diciembre de 2026; se confirman con una cotización.

Notas relacionadas: [[Preguntas-Defensa|Preguntas de la defensa]] · [[Problematica-CAC-SJO|Problemática]]

---

## 1. Resumen: qué equipo va en cada lugar

| Equipo del diagrama | Modelo | Por qué este | S/ por unidad |
|---|---|---|---|
| JUL-RT-01 · SJO-RT-01 | **MikroTik RB5009UG+S+IN** | Firewall, NAT, DHCP y VPN IPsec IKEv2 en un solo equipo | 850 – 1 255 |
| JUL-SW-01 | **TP-Link Omada TL-SG3452P** (48 puertos PoE+) | Usamos 39 puertos; VLAN, RSTP, SSH y SNMPv3 | 2 112 – 3 231 |
| SJO-SW-01 | **TP-Link Omada TL-SG3428MP** (24 puertos PoE+) | La misma familia, en 24 puertos | 1 302 – 1 814 |
| JUL-AP-01 y 02 · un AP de SJO | **TP-Link Omada EAP650** (interior) | Wi‑Fi 6, varios SSID con su VLAN | 435 |
| El AP del patio de acopio, SJO | **TP-Link Omada EAP650-Outdoor** | Igual, con protección IP68 | 503 – 680 |
| SJO-SAT-01 | **Starlink Standard** (router Gen 3) | Internet donde no hay fibra; antena IP67 | 999 – 1 799 |
| JUL-LTE-01 · SJO-LTE-01 | **Teltonika RUT200**, variante Latinoamérica | Tiene las bandas 4G del Perú y salida para antena exterior | 439 – 615 |
| JUL-SRV-01 | **Synology DS725+** con 2 SSD en RAID 1 | Certificado hasta 5 000 m: Juliaca está a unos 3 824 m | 3 315 – 4 663, sin discos |
| JUL-NVR-01 | **Hikvision DS-7604NI-K1/4P(B)** | 4 canales con PoE para 4 cámaras | 497 – 938 |
| SJO-NVR-01 | **Hikvision DS-7608NI-Q1/8P** | 8 canales con PoE para 8 cámaras | 419 – 850 |
| 12 cámaras (4 + 8) | **Hikvision DS-2CD1043G2-LIU** | 4 MP, IP67, 6,5 W por PoE | 237 – 306 |
| UPS de cada sede | **Forza NT-1012U** (1 000 VA / 500 W) | Interactivo, con regulador (AVR), 220 V | 231 – 361 |

La ONT de fibra de Juliaca la pone el operador.

---

## 2. Lo primero que revisamos: el lugar

Un modelo puede ser bueno y no servir aquí. Estas condiciones descartaron equipos:

| Condición | Juliaca | San Juan del Oro | Qué exige |
|---|---|---|---|
| **Altitud** | ≈ 3 824 m | ≈ 1 320 m (dato del distrito) | En Juliaca, revisar la altitud máxima de servidor, discos y UPS |
| **Ambiente** | Oficina fría y seca | Lluvia, humedad y tormentas | Antena, cámaras y AP del patio con IP67 o IP68, y puesta a tierra |
| **Internet** | Fibra con IP fija | Starlink con CGNAT | IPsec con NAT‑T |
| **4G** | Las cuatro operadoras | Claro o Movistar, por confirmar (S2) | Router liberado, con las bandas del Perú |
| **Personal de TI** | Una persona | Nadie fijo | Las mismas marcas en las dos sedes |

> **El hallazgo más útil para la defensa:** un servidor de torre común no está certificado para Juliaca. El HPE ProLiant ML30 Gen11 y el Lenovo ThinkSystem ST50 V3 admiten hasta unos **3 050 m**. A más altura el aire es menos denso y enfría menos. No significa que falle el primer día, sino que el fabricante no lo garantiza.

---

## 3. Ficha de cada equipo

### 3.1 Router-firewall: MikroTik RB5009UG+S+IN

| Característica | Dato del fabricante | Lo que necesitamos |
|---|---|---|
| Puertos | 7 de 1 Gb/s, 1 de 2,5 Gb/s y 1 SFP+ de 10 Gb/s | 3: WAN, switch y 4G |
| CPU y memoria | 4 núcleos a 1,4 GHz, 1 GB de RAM | NAT, firewall y DHCP para unos 45 usuarios |
| Enrutamiento con 25 reglas de firewall | 3 096 Mb/s (paquetes de 512 bytes) | El tráfico entre VLAN: hasta 1 Gb/s, el límite del enlace al switch |
| IPsec (AES-256-CBC, paquetes de 1 400 bytes) | ≈ 1 400 Mb/s | Menos de 100 Mb/s |
| Consumo | 14 W sin accesorios | Entra en el UPS |
| Temperatura probada | −40 a 60 °C | Sí |

- **Por qué no uno más chico:** el hEX S (2025) alcanza para la VPN (190 a 350 Mb/s), pero con reglas de firewall baja a unos 500 Mb/s con paquetes de 512 bytes. Aquí el router también pasa todo el tráfico entre VLAN. Es la alternativa si hay que ahorrar, sobre todo en la planta.
- **Por qué no Cisco o FortiGate:** en Cisco, IPsec exige una licencia de seguridad; en FortiGate, el filtrado avanzado se paga cada año. Con 45 usuarios, no lo necesitamos. RouterOS viene con su licencia incluida.
- **Cifrado:** RouterOS **no admite AES-GCM en la fase 1**. Se configura así:
  - Fase 1 (IKE): AES-256-CBC, SHA-384 y grupo 20.
  - Fase 2 (ESP): AES-256-GCM.

**Nuestra documentación usa nombres y comandos de Cisco.** En MikroTik equivalen a:

| En el diagrama o el vocabulario | En el RB5009 |
|---|---|
| Gi0/0 (WAN) · Gi0/1 (switch) · Gi0/2 (4G) | ether1 · ether2 · ether3 |
| Subinterfaces 802.1Q | Interfaces VLAN sobre ether2 |
| ACL | Reglas de `/ip firewall filter` |
| Ruta flotante (distancia administrativa) | `distance` en la ruta |
| IP SLA + track | Netwatch con sonda ICMP |
| EEM (apaga la VLAN 50 con 4G) | `down-script` y `up-script` de Netwatch |
| `show crypto ikev2 sa` | `/ip ipsec active-peers print` |

### 3.2 Switches: TP-Link Omada

| Característica | TL-SG3452P (Juliaca) | TL-SG3428MP (San Juan del Oro) |
|---|---|---|
| Puertos | 48 de 1 Gb/s + 4 SFP | 24 de 1 Gb/s + 4 SFP |
| Puertos que usamos | 39 | 19 |
| PoE | 802.3af/at, 384 W en total | 802.3af/at, 384 W en total |
| Capacidad de conmutación | 104 Gb/s | 56 Gb/s |
| Consumo sin equipos PoE | ≈ 53 W (versión 1) | ≈ 34 W (versión 2) |
| Temperatura | 0 a 40 °C | 0 a 45 °C |
| Seguridad y gestión | 802.1Q, RSTP, BPDU Protect, seguridad de puertos, SSHv2, SNMPv3, registro de eventos | Lo mismo |

- **BPDU Guard** se llama **BPDU Protect** en TP-Link.
- **Para ahorrar en Juliaca:** solo los 2 AP usan PoE. El TL-SG3452, sin PoE, cuesta S/ 1 204, no tiene ventilador y consume 33 W; haría falta un inyector PoE para cada AP. Elegimos el modelo PoE porque así el UPS respalda los AP desde un solo equipo.
- La altitud máxima **no figura en la ficha que revisamos**: hay que preguntarla al proveedor.

### 3.3 Puntos de acceso: TP-Link Omada EAP650

| Característica | EAP650 (interior) | EAP650-Outdoor (patio) |
|---|---|---|
| Norma | Wi‑Fi 6, 802.11ax | Wi‑Fi 6, 802.11ax |
| Velocidad máxima | 2 402 Mb/s en 5 GHz y 574 en 2,4 GHz | 2 402 Mb/s en 5 GHz |
| SSID | Hasta 16, cada uno con su VLAN | Hasta 16, cada uno con su VLAN |
| Seguridad | WPA2/WPA3, clientes aislados, límite de velocidad | Lo mismo |
| Alimentación | PoE 802.3at, 13,7 W | PoE 802.3at, 12,5 W |
| Protección | Interior, 0 a 40 °C | IP68, −30 a 70 °C |

El fabricante anuncia más de 250 clientes por AP y 140 m² de cobertura en el EAP650. Nuestro máximo es de 40 productores, así que los 2 AP se ponen **por cobertura, no por capacidad**.

### 3.4 Internet de la planta: Starlink Standard

| Característica | Dato del fabricante |
|---|---|
| Antena | IP67, −30 a 50 °C, 2,9 kg, campo de visión de 110° |
| Consumo | **75 a 100 W** en promedio |
| Cable | 15 m |
| Router Gen 3 | Wi‑Fi 6, 2 puertos Ethernet, IP56, para interior |

La antena necesita **cielo despejado**: hay que revisar árboles y cerros antes de fijarla. El router de Starlink se pone en modo *bypass* para que enrute solo SJO-RT-01; se comprueba al instalar.

### 3.5 Respaldo 4G: Teltonika RUT200

| Característica | Dato del fabricante | Por qué importa |
|---|---|---|
| 4G | LTE categoría 4, hasta 150 Mb/s de bajada | Alcanza para el acopio y la VPN |
| Bandas, variante Latinoamérica | B1, B2, B3, B4, B5, B7, B8, B28, B66 y B40 | Cubre las de Claro (B2, B7, B28) y Movistar (B2, B4, B28) |
| Antenas | 2 conectores SMA para 4G | Permite una antena exterior |
| Modo *bridge* | Sí | Entrega la conexión directamente al router |
| Consumo | 6,5 W como máximo | Casi no carga el UPS |
| Temperatura | −40 a 75 °C | Sí |

> **Cuidado al comprar:** las bandas cambian según la variante. La de Latinoamérica lleva un **2** después de "RUT200" en el código de pedido (por ejemplo, `RUT200020000`). La de Europa no tiene todas las bandas del Perú.

El MikroTik wAP LTE kit se descartó porque no tiene B2 ni B4. La **B28 (700 MHz)** es la más útil en el valle: las frecuencias bajas llegan más lejos.

### 3.6 Servidor: Synology DS725+

| Característica | Dato del fabricante |
|---|---|
| **Altitud máxima de operación** | **5 000 m** |
| Procesador | AMD Ryzen R1600, 2 núcleos, 2,6 a 3,1 GHz |
| Memoria | 4 GB ECC, ampliable a 32 GB |
| Discos | 2 bahías SATA, con RAID 1 |
| Red | 1 puerto de 2,5 Gb/s y 1 de 1 Gb/s |
| Programas | Contenedores y máquinas virtuales |

- **¿Por qué un NAS si lo habíamos quitado?** Quitamos un NAS **adicional** al servidor. Este **es** el servidor: guarda los archivos y ejecuta el acopio y Zabbix en contenedores. Sigue siendo un solo equipo.
- **Discos:** 2 SSD SATA de 1 TB en RAID 1. Los discos duros también tienen límite: los WD Purple llegan a 3 050 m. La altitud del SSD se confirma en su ficha.
- **Memoria:** conviene ampliarla a 8 GB o más para Zabbix y el acopio juntos.
- **Condición:** si el programa de acopio solo funciona en Windows y pide más potencia, se vuelve a un servidor de torre, con consulta por escrito al fabricante sobre los 3 824 m.

### 3.7 Video: Hikvision

| Característica | DS-7604NI-K1/4P(B), Juliaca | DS-7608NI-Q1/8P, San Juan del Oro |
|---|---|---|
| Cámaras | 4 | 8 |
| PoE disponible | 50 W | 75 W |
| PoE que usamos | 4 × 6,5 = 26 W | 8 × 6,5 = 52 W |
| Disco | 1 SATA | 1 SATA |

**Cámara DS-2CD1043G2-LIU:** 4 MP (2560 × 1440), IP67, visión nocturna de hasta 30 m, compresión H.265+, PoE 802.3af de 6,5 W.

**Días de grabación**, con 4 Mb/s por cámara (S):

- San Juan del Oro: 8 × 4 = 32 Mb/s ≈ 346 GB al día. Con 4 TB, **unos 11 días**.
- Juliaca: 4 × 4 = 16 Mb/s ≈ 173 GB al día. Con 2 TB, **unos 11 días**.

En Juliaca el disco debe ser SSD por la altitud; en la planta sirve un disco duro de videovigilancia.

### 3.8 Energía: Forza NT-1012U

Interactivo, 1 000 VA / 500 W, 220 V, con AVR, 6 tomas y una batería de 12 V y 9 Ah.

| Sede | Cálculo con las fichas | Total |
|---|---|---|
| San Juan del Oro | Starlink 75–100 + router 14 + switch 34 + 2 AP 26 + 4G 6,5 | **≈ 156 – 181 W** |
| Juliaca | ONT 10 (S) + router 14 + switch 53 + 2 AP 27 + 4G 6,5 + servidor 25 (S) | **≈ 135 W** |

- **Alcanza:** 181 W es el 36 % de los 500 W. Con la regla general de quitar 10 % por cada 1 000 m sobre los primeros 1 000, en Juliaca quedarían unos 360 W.
- **Duración:** la batería guarda 108 Wh. Con las pérdidas, calculamos **15 a 20 minutos** a 180 W. Los 32 minutos que anuncian las tiendas no indican con qué carga.
- **Por confirmar:** el puerto USB, que apaga el servidor solo (una tienda lo menciona y otra no), y la altitud máxima. Si no tiene USB, se elige otro modelo.

---

## 4. Cuánto cuesta

| Partida | Con estos modelos, S/ | Rango del informe, S/ |
|---|---|---|
| Juliaca | 8 674 – 13 133 | 6 600 – 16 300 |
| San Juan del Oro | 5 178 – 7 809 | 4 350 – 11 000 |
| 12 cámaras | 2 844 – 3 672 | 1 800 – 4 200 |
| **Total** | **16 696 – 24 614** | **12 750 – 31 500** |

- Todo queda **dentro del presupuesto del informe**.
- Juliaca incluye 2 SSD de 1 TB (S/ 180 a 600 cada uno).
- **No incluye:** los discos de los NVR, el disco externo de copias, la ampliación de memoria ni la antena exterior del 4G. Tampoco el cableado y la instalación (S/ 2 500 – 5 000 en el informe).

---

## 5. Comparación con otros grupos

| Grupo | Equipos que presentó | Por qué nosotros no |
|---|---|---|
| Plaza Vea | Cisco ISR y Catalyst C1000, UniFi U6-Pro, APC | Tiendas con cajas y tarjetas de pago: necesitan más redundancia |
| Clínica Americana | FortiGate 90G y 40F, Huawei S6730 | Más usuarios y datos médicos |
| Distribuidora mayorista | FortiGate 60F y 40F, Cisco CBS350, TP-Link | Usa núcleo de capa 3; nosotros, núcleo colapsado |
| RoyalInn | MikroTik RB5009, TL-SG3428MP, EAP650 | **Es la más parecida a la nuestra** |
| Inca Lake | MikroTik hEX S, TL-SG2210P, EAP225 | Son 7 usuarios: alcanza con equipos menores |

---

## 6. Preguntas probables

| Pregunta | Respuesta |
|---|---|
| "¿Por qué MikroTik y no Cisco?" | "Porque cumple lo que el diseño pide: IPsec IKEv2 con NAT‑T, VLAN y firewall con estado, sin licencia aparte. Son 45 usuarios y una persona de TI. El diseño no depende de la marca." |
| "¿No está sobredimensionado el router?" | "Para Internet, sí tiene margen. Lo elegimos porque también pasa todo el tráfico entre VLAN, con el firewall activo. El hEX S sería la opción económica." |
| "¿Cómo eligieron los modelos?" | "Primero la función, después el lugar y al final el precio. Por el lugar descartamos el servidor de torre: admite hasta 3 050 m y Juliaca está a 3 824." |
| "¿Por qué TP-Link en switches y AP?" | "Dan VLAN, RSTP, SSH y SNMPv3 a un precio que la cooperativa puede pagar, y se configuran igual en las dos sedes." |
| "Si son Omada, ¿por qué no usan su controlador?" | "Porque son 6 equipos y se administran uno por uno. Zabbix vigila todas las marcas: MikroTik, TP-Link, Teltonika, Hikvision y Synology." |
| "¿El router 4G funciona con cualquier operadora?" | "La variante de Latinoamérica tiene las bandas de Claro y Movistar, y se compra liberado. Igual se prueba con un chip en la planta." |
| "¿Cuánto dura el UPS?" | "Entre 15 y 20 minutos con unos 180 W, según nuestro cálculo. Alcanza para cortes cortos y para apagar bien el servidor; en uno largo, el acopio sigue en la laptop." |

---

## 7. Qué falta confirmar antes de comprar

1. Altitud máxima del UPS, los switches, los NVR y los SSD (Juliaca).
2. Puerto USB del UPS y su compatibilidad con el servidor.
3. Código exacto del RUT200 (variante Latinoamérica).
4. Señal 4G en la planta (S2).
5. Si el programa de acopio funciona en el servidor elegido.
6. Que el NVR acepte un SSD.
7. Precios y existencias, con cotización formal.

---

## 8. Fuentes

**Fichas de los fabricantes**

- MikroTik: [RB5009UG+S+IN](https://mikrotik.com/product/rb5009ug_s_in) · [hEX S (2025)](https://mikrotik.com/product/hex_s_2025) · [wAP LTE kit](https://mikrotik.com/product/wap_lte_kit_2024) · [IPsec en RouterOS](https://manual.mikrotik.com/docs/virtual-private-networks/ipsec/) · [Netwatch](https://manual.mikrotik.com/docs/diagnostics-monitoring-and-troubleshooting/netwatch/)
- TP-Link Omada: [TL-SG3452P](https://www.omadanetworks.com/en/business-networking/omada-switch-poe/tl-sg3452p/) · [TL-SG3428MP](https://www.omadanetworks.com/en/business-networking/omada-switch-poe/tl-sg3428mp/) · [TL-SG3452](https://www.omadanetworks.com/en/business-networking/omada-switch-access/tl-sg3452/) · [EAP650](https://www.omadanetworks.com/en/business-networking/omada-wifi-ceiling-mount/eap650/) · [EAP650-Outdoor](https://www.omadanetworks.com/en/business-networking/omada-wifi-outdoor/eap650-outdoor/)
- Starlink: [ficha del kit Standard](https://www.starlink.com/public-files/specification_sheet_standard_es-ES.pdf)
- Teltonika: [ficha del RUT200](https://gndelectronics.com/documentos/routers/rut200-datasheet-v11.pdf)
- Synology: [ficha del DS725+](https://global.download.synology.com/download/Document/Hardware/DataSheet/DiskStation/25-year/DS725+/enu/Synology_DS725+_Data_Sheet_enu.pdf)
- Hikvision: [DS-7604NI-K1/4P(B)](https://www.hikvision.com/sa/products/IP-Products/Network-Video-Recorders/Pro-Series/ds-7604ni-k1-4p-b-/) · [DS-7608NI-Q1/8P](https://assets.hikvision.com/prd/public/all/doc/m000000570/Datasheet-of-DS-7608NI-Q1_8P-NVRD_V4.71.200_20221031.pdf) · [cámara DS-2CD1043G2-LIU](https://assets.hikvision.com/prd/normal/all/doc/sm000042445/DS-2CD1043G2-LIUF_Datasheet_20260409.pdf)
- Límites de altitud: [HPE ML30 Gen11](https://support.hpe.com/hpesc/public/api/document/a50007008enw) · [Lenovo ST50 V3](https://lenovopress.lenovo.com/lp1907-thinksystem-st50-v3-server) · [discos WD Purple](https://documents.westerndigital.com/content/dam/doc-library/en_us/assets/public/western-digital/product/internal-drives/wd-purple-hdd/technical-ref-manual-wd-purple-hdd-2tb.pdf) · [regla general para UPS](https://www.maxenersrl.com.ar/blog-dimensionamiento-ups-mineria)

**Lugar y operadoras**

- Altitud: [Juliaca](https://es.wikipedia.org/wiki/Juliaca) · [San Juan del Oro](https://en.wikipedia.org/wiki/San_Juan_del_Oro_District)
- Bandas 4G en el Perú: [Kimovil](https://www.kimovil.com/es/frequency-checker/PE) (no es fuente oficial)

**Precios en el Perú (diciembre de 2026)**

- Router: [Optifiber](https://www.optifiber.pe/shop/e0091-rb5009ugsin-mikrotik-with-routeros-l5-705) · [EAC](https://eac.com.pe/productos/producto/descripcion/?producto=78163) · [Tienda de Cómputo Perú](https://www.tiendadecomputoperu.com/mikrotik-m-184.html?filter_id=204&sort=2d)
- Switches: [CompuPal, SG3452P](https://compupalperu.com/producto/switch_tplink_tl-sg3452p) · [CompuPal, SG3428MP](https://www.compupalperu.com/producto/switch_tplink_tl-sg3428mp) · [CompuPal, SG3452](https://www.compupalperu.com/producto/switch_tplink_sg3452_gigabit) · [Memory Kings](https://www.memorykings.pe/producto/329904/switch-gbe-48pt-tp-link-tl-sg3452p-administrable) · [Mercado Libre, SG3428MP](https://articulo.mercadolibre.com.pe/MPE-622087083-tp-link-tl-sg3428mp-switch-poe-24-puertos-4sfp-384w-l2-_JM)
- AP: [Centinela, EAP650](https://centinelaseguridad.pe/producto/tp-link-eap650-punto-de-acceso-wifi-6-ax3000/) (única tienda con precio) · [Arteus, EAP650-Outdoor](https://arteus.pe/en/products/tp-link-eap650-outdoor)
- Starlink: [La Curacao](https://www.lacuracao.pe/starlink) · [Hiraoka](https://hiraoka.com.pe/starlink-kit-estandar-de-internet-satelital-spacex-v4-wifi-6-blanco) · [Coolbox](https://www.coolbox.pe/starlink)
- 4G: [Plaza Vea](https://www.plazavea.com.pe/router-cellular-teltonika-rut200-4g-lte-cat-4-hasta-150mbps-2x-rj45-10-100-mbps-rms-p-n-rut200-101486372/p) · [Falabella](https://www.falabella.com.pe/falabella-pe/product/133692815/ROUTER-CELLULAR-TELTONIKA-RUT200-4G-LTE-RJ45-10-100-MBPS-P-N:-RUT200/133692816)
- Servidor: [Cyccomputer](https://cyccomputer.pe/brand/770-synology) · [Memory Kings](https://www.memorykings.pe/filtros/192/synology)
- Video: [Aczen, NVR de 4](https://aczen.pe/product/ds-7604ni-k14pb-nvr-4k-de-4-canales-1u-4-poe) · [Baetech, NVR de 8](https://baetech.pe/products/hikvision-ds-7608ni-q1-8p-grabador-nvr-8ch-8mp-4k-8-canales-ip-8-puertos-poe-1-bahia-de-disco-duro-hdmi-en-4k) · [Arteus, cámara](https://arteus.pe/en/products/hikvision-ds-2cd1043g2-liu-camara-ip-4mp-tubo-2-8mm-ir30-ip67-audio-hybrid-light)
- UPS: [Memory Kings](https://www.memorykings.pe/producto/320694/ups-1000va-500w-forza-nt-1012u-interactiva) · [Computerhouse](https://computerhouse.pe/products/ups-forza-1000va-500w-nt-1012u-interactiva-220w-6tomas) · [Panacompu, ficha](https://www.panacompu.com/peru/en/product-information/forza-nt-1012u-ups-220v-outlets-6x-nema-5-15p-rj11-1000va500w-12v-9ah-battery-200j)
