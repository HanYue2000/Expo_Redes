---
title: "Trabajo Final — Fuentes de información y herramientas"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, fuentes, herramientas]
created: 2026-12-10
modified: 2026-12-11
node_size: 8
---

# Trabajo Final — Fuentes de información y herramientas

**Relacionadas:** [[TF-02-Propuesta-Empresa|Empresa y contexto]] · [[TF-03-Diseno-Red|Diseño de la red]]

La rúbrica exige que los datos sobre **operadores, costos y disponibilidad** tengan **fuente o supuesto explícito**. Esta nota indica **dónde buscar** cada tipo de dato, **qué leer** para la parte conceptual y **qué herramientas** usar.

Está ordenada así: fuentes sobre el café en Puno, sobre la conectividad, sobre los precios, normas técnicas, lecturas recomendadas, material del curso, herramientas y, al final, cómo citar.

> [!warning] Cómo usar las fuentes
> Cada dato que aparezca en una diapositiva lleva **"Fuente: …"** o **"Supuesto: …"**. Al consultar una web, guarden una **captura de pantalla con la fecha**: si el docente pregunta de dónde sale un dato, pueden mostrarla.

---

## 1. Fuentes sobre el sector cafetalero de Puno

Estas fuentes sirven para la **diapositiva de la empresa**: demostrar que el escenario es real y local. La tabla indica la **fuente**, **qué buscar** en ella y **para qué** sirve.

| Fuente | Qué buscar | Para qué |
|---|---|---|
| Web y redes de **CECOVASA** (Central de Cooperativas Agrarias Cafetaleras de los Valles de Sandia) | Sedes, número de socios, marca de café, premios | Caso real de referencia |
| **Junta Nacional del Café (JNC)** | Producción de café por región; cooperativas de Puno | Datos del sector |
| **MIDAGRI** y la **Dirección Regional Agraria de Puno** | "café Sandia producción", "cadena productiva del café Puno" | Importancia económica de la zona |
| **INEI** | Población de los distritos de San Juan del Oro y Sandia | Contexto de la sede rural |
| **SUNAT — Consulta RUC** | Razón social y domicilio de cooperativas reales | Comprobar que una empresa existe |
| Prensa regional (Los Andes, Pachamama Radio, Sin Fronteras) | "café Tunki", "cooperativas cafetaleras Sandia" | Contexto actual |
| Google Maps o Google Earth | Distancia y ruta entre Juliaca y San Juan del Oro | Justificar que la planta se administra a distancia |

---

## 2. Fuentes sobre la conectividad en Puno

Estas fuentes sirven para la **diapositiva de conexión entre sedes**: elegir y justificar los proveedores y saber si hay CGNAT.

| Fuente | Qué buscar | Para qué |
|---|---|---|
| **OSIPTEL** (regulador de telecomunicaciones) | Mapas y consulta de **cobertura móvil** por distrito; reportes de calidad | Saber si hay 4G en San Juan del Oro |
| **MTC / PRONATEL** | Proyectos regionales de **banda ancha en Puno** (fibra hasta las capitales de distrito) | Saber si llega fibra a San Juan del Oro |
| Webs empresariales de los operadores (Movistar, Claro, Entel, Bitel, Win y otros) | Planes de fibra empresarial con **IP pública fija** en Juliaca: precio y velocidad | Elegir el proveedor y el costo mensual |
| Web del proveedor de Internet satelital (por ejemplo, <https://www.starlink.com>) | Disponibilidad en Perú, planes para empresas, si da IP pública o usa CGNAT | Alternativa para la selva |
| Llamada o correo al operador | "¿El plan entrega IP pública fija o está detrás de CGNAT?" | Decide cómo se conecta la VPN |

---

## 3. Fuentes sobre los precios de los equipos

Estas fuentes sirven para la **diapositiva de costos**. La mejor fuente es una **cotización** con fecha.

| Fuente | Qué buscar |
|---|---|
| Tiendas peruanas de equipos de red (Lima, Arequipa o Juliaca) | "router MikroTik", "switch administrable PoE 24 puertos", "punto de acceso Wi‑Fi 6", "grabador NVR 16 canales" |
| Webs de los fabricantes: Cisco Business, Huawei, MikroTik, TP-Link Omada, Ubiquiti | Fichas técnicas: número de puertos, PoE, VPN, SNMPv3 |
| Cotización por correo a un proveedor | Se cita con su fecha |

---

## 4. Normas técnicas (RFC e IEEE)

La rúbrica pide etiquetas de **RFC e IEEE** en el diagrama. Estas son las webs oficiales donde consultarlas:

| Fuente | Enlace | Para qué |
|---|---|---|
| RFC Editor | <https://www.rfc-editor.org> | Consultar cualquier RFC |
| IETF Datatracker | <https://datatracker.ietf.org> | Buscar RFC por tema |
| IEEE Standards | <https://standards.ieee.org> | Normas 802.1Q, 802.1w, 802.1AX, 802.3af/at y 802.11ax |

No hace falta leer las RFC completas. Estas son las **más útiles**, con el **tema** y **por qué conviene leer al menos su introducción**:

| RFC | Tema | Por qué leerla |
|---|---|---|
| RFC 1918 | Direcciones privadas | Justifica el uso de `10.0.0.0/8` |
| RFC 6598 | Rango `100.64.0.0/10` | **Es el CGNAT**: pregunta casi segura |
| RFC 6888 | Requisitos de los CGNAT | Por qué los operadores usan CGNAT |
| RFC 3022 | NAT tradicional | NAT y PAT |
| RFC 3948 | NAT-T | Cómo atraviesa la VPN el CGNAT |
| RFC 5424 | Syslog | Los niveles de gravedad |
| RFC 3414 | Seguridad de SNMPv3 | Autenticación y cifrado en SNMP |

---

## 5. Libros, cursos y lecturas

Para la parte conceptual de la defensa, estos son los materiales más útiles. La tabla indica el **material** y **por qué sirve** para este trabajo.

| Material | Por qué sirve |
|---|---|
| **Priscilla Oppenheimer, *Top-Down Network Design* (Cisco Press)** | ⭐ **El libro de referencia sobre criterio de diseño.** Empieza por las necesidades del negocio y de ellas deriva la red: exactamente lo que pidió el docente |
| **Cisco Networking Academy, curso CCNA *Enterprise Networking, Security, and Automation*** (<https://www.netacad.com>) | Módulos de seguridad, ACL, NAT, VPN, gestión de red y diseño: es la base del temario de la Unidad III |
| **Kurose y Ross, *Redes de computadoras: un enfoque descendente*** | Fundamentos de NAT, DHCP, DNS, seguridad y gestión de red |
| **Wendell Odom, *CCNA 200-301 Official Cert Guide*** | Referencia de conceptos de todo el curso |

Para temas concretos, estos **términos de búsqueda** dan buenos artículos. La columna **Para qué** indica qué pregunta de la defensa ayudan a responder.

| Tema | Búsqueda sugerida | Para qué |
|---|---|---|
| HLD y LLD | "high level design vs low level design network" | Entender el nivel de detalle que pide la rúbrica |
| Diseño para PYME | "Cisco small business network design guide" | Justificar los equipos PYME |
| CGNAT y VPN | "site-to-site VPN behind CGNAT" | Respaldar que la planta inicie la VPN |
| Conectividad rural | "brecha digital rural Perú OSIPTEL", "PRONATEL Puno banda ancha" | Contexto de la sede en la selva |
| SNMP y telemetría | "SNMP vs streaming telemetry" | Respaldar la evaluación de la telemetría |
| Tecnología en el café | "trazabilidad café cooperativa tecnología" | La necesidad de registrar el acopio |

---

## 6. Material del propio curso (ya en el vault)

En el vault ya hay notas de estudio que cubren las semanas 1 a 12. La tabla indica **qué nota** y **qué aporta**.

| Nota | Qué aporta |
|---|---|
| Notas del laboratorio de la semana 11 (carpeta de trabajos) | VLAN, troncales, LACP, STP, OSPF, NAT, ACL y VPN explicados |
| Nota de estudio de la Unidad 2 (carpeta de materiales) | STP, EtherChannel, enrutamiento, OSPF, WAN y VPN, con preguntas de examen |
| Guía del examen de la Unidad 2 (carpeta del examen) | IPsec, NAT, ACL y SSH razonados sobre una red de varias sedes |
| Presentaciones del docente, semanas 1 a 12 (carpeta de materiales) | Diseño jerárquico, topologías, WAN y VPN con el enfoque del docente |

---

## 7. Herramientas

El docente indicó que en la evaluación **no se usarán programas ni comandos**: solo conceptos y el diagrama. Por eso las herramientas necesarias son pocas. La tabla indica **para qué** sirve cada una y su **costo**.

| Herramienta | Para qué | Costo |
|---|---|---|
| **draw.io / diagrams.net** (<https://app.diagrams.net>) | El entregable `.drawio` y el troubleshooting sobre el diagrama | Gratis |
| Calculadora de subredes (cualquier web o `ipcalc`) | Comprobar el plan de direcciones | Gratis |
| Google Maps o Google Earth | Mapa de las sedes para la primera diapositiva | Gratis |
| PowerPoint, Google Slides o Canva | Las diapositivas | Gratis o con licencia universitaria |
| Google Drive | Compartir el `.drawio` y las diapositivas entre los tres | Gratis |
| Webs de **LibreNMS** (<https://www.librenms.org>) o **Zabbix** (<https://www.zabbix.com>) | Capturas de cómo se ve el monitoreo propuesto, para la diapositiva 8 | Gratis |

---

## 8. Cómo citar en las diapositivas

Escriban la fuente o el supuesto al pie de la diapositiva, con este formato:

```text
Fuente: OSIPTEL, consulta de cobertura móvil, distrito San Juan del Oro (consultado el 12/12/2026).
Fuente: cotización de [proveedor], router [modelo], S/ [precio] (12/12/2026).
Supuesto: 50 % de usuarios conectados a la vez y 1,5 Mbps por usuario.
Supuesto: la cooperativa tiene una persona de TI en Juliaca.
```
