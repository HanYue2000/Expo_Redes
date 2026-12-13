---
title: "Trabajo Final — Teoría de la Unidad III (semanas 13–15)"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, seguridad, acl, nat, cgnat, dhcp, dns, snmp, syslog, telemetria]
created: 2026-12-10
modified: 2026-12-11
node_size: 8
---

# Trabajo Final — Teoría de la Unidad III (semanas 13–15)

**Relacionadas:** [[TF-03-Diseno-Red|Diseño de la red]] · [[TF-05-Troubleshooting-Diagrama|Troubleshooting sobre el diagrama]] · [[TF-07-Defensa|Defensa]]

La rúbrica permite preguntar sobre **todo lo visto hasta la semana 15**. Las semanas 1 a 12 están en las notas de laboratorio y de la Unidad 2. Esta nota cubre lo que faltaba, siempre aplicado a la red de la cooperativa:

1. **Seguridad**: amenazas, zonas, firewall y ACL (semana 13).
2. **Servicios**: NAT, CGNAT, DHCP y DNS (semana 14).
3. **Administración remota segura** (semana 15).
4. **SNMP y Syslog** (semana 15).
5. **Monitoreo, telemetría y observabilidad** (semana 15).

Cada tema empieza con la idea principal y después da los detalles.

---

## 1. Seguridad de red (semana 13)

### 1.1 La tríada CIA

La seguridad de una red se mide con tres principios, conocidos como **tríada CIA** por sus siglas en inglés. La tabla explica **qué protege** cada uno y **cómo se aplica** en la cooperativa.

| Principio | Qué protege | En la red de la cooperativa |
|---|---|---|
| **Confidencialidad** | Que solo quien debe vea los datos | La VPN cifra el tráfico entre sedes; el Wi‑Fi de visitantes está separado |
| **Integridad** | Que los datos no se alteren | La VPN detecta si alguien modifica el tráfico; los registros de acopio están protegidos |
| **Disponibilidad** | Que el servicio funcione cuando se necesita | 4G de respaldo, UPS, servicios locales en la planta |

### 1.2 Riesgos de la red de la cooperativa

Identificar riesgos es parte de la rúbrica. Cada fila es un **riesgo**; **Probabilidad** e **Impacto** indican qué tan probable y qué tan grave es; **Medida** es lo que el diseño hace para reducirlo.

| Riesgo | Probabilidad | Impacto | Medida |
|---|---|---|---|
| Un visitante o productor del Wi‑Fi intenta entrar a la red interna | Alta | Alto | El Wi‑Fi solo sale a Internet |
| Una cámara con software vulnerable es hackeada | Media | Alto | Las cámaras están aisladas y sin Internet |
| Alguien intercepta el tráfico entre sedes por Internet | Media | Alto | VPN cifrada |
| Alguien sin permiso entra a configurar los equipos | Media | Muy alto | Solo SSH, solo desde la PC de TI, en una VLAN aparte |
| Alguien conecta un router doméstico que reparte direcciones falsas | Media | Medio | Protección de puertos en los switches |
| Un virus (ransomware) infecta una PC de administración | Media | Muy alto | Las VLAN impiden que se extienda; copias de seguridad en el NAS |
| Corte de luz o del enlace | Alta en la selva | Alto | UPS y 4G de respaldo |

### 1.3 Zonas de seguridad

Una **zona** es un grupo de redes con el mismo nivel de confianza. La regla es que **el tráfico entre zonas siempre pasa por un punto de control** (el firewall). En la cooperativa hay seis zonas: interna (alta confianza), gestión (muy alta, restringida), cámaras (baja), invitados (ninguna), externa o Internet (ninguna) y la otra sede (alta, pero filtrada). El detalle está en [[TF-03-Diseno-Red#10. Seguridad|el diseño §10]].

### 1.4 Tipos de firewall

Un **firewall** decide qué tráfico pasa y cuál no. Hay tres tipos; la tabla muestra **cómo decide** cada uno y un **ejemplo**.

| Tipo | Cómo decide | Ejemplo |
|---|---|---|
| **Sin estado** | Mira cada paquete por separado: origen, destino, protocolo, puerto | Una ACL clásica |
| **Con estado** (*stateful*) | Recuerda las conexiones abiertas: deja volver las respuestas automáticamente | El firewall de un router PYME |
| **De nueva generación** (NGFW) | Además identifica aplicaciones, usuarios e intrusiones | Un firewall dedicado, caro |

**En el diseño:** el router hace de firewall **con estado** hacia Internet y aplica **ACL** entre VLAN. Un NGFW sería sobredimensionar para una cooperativa.

### 1.5 Listas de control de acceso (ACL)

Una **ACL** es una lista ordenada de reglas que dicen qué tráfico se **permite** y cuál se **deniega**. Los conceptos clave:

- **Estándar:** solo mira **de dónde viene** el tráfico (la dirección de origen). Por eso se coloca **cerca del destino**, para no bloquear de más.
- **Extendida:** mira **origen, destino, protocolo y puerto**. Se coloca **cerca del origen**, para descartar el tráfico cuanto antes.
- **Se leen de arriba abajo, y la primera regla que coincide decide.** Lo que no coincide con ninguna regla se **deniega** (hay un "denegar todo" invisible al final).
- **Sentido:** "de entrada" filtra lo que **entra** a una interfaz; "de salida", lo que **sale**.

**Ejemplo: la ACL del Wi‑Fi de visitantes de Juliaca.** Se aplica de entrada en la interfaz del router de la VLAN 50, es decir, cerca del origen. La tabla muestra las reglas **en el orden en que se evalúan**.

| Orden | Acción | Qué tráfico | Por qué |
|---|---|---|---|
| 1 | Permitir | Solicitudes DHCP, **desde cualquier origen** | Para que el visitante obtenga una dirección |
| 2 | Denegar | Del Wi‑Fi hacia **cualquier red interna** (`10.0.0.0/8`) | Que no llegue a la red de la cooperativa, de ninguna sede |
| 3 | Permitir | Del Wi‑Fi hacia cualquier otro destino | Es decir, a Internet |

**Por qué importa el orden:** si la regla 3 estuviera antes que la 2, coincidiría primero y el visitante llegaría a la red interna.

**Por qué la regla 1 dice "desde cualquier origen":** el primer mensaje DHCP sale con la dirección de origen **0.0.0.0**, porque el visitante todavía no tiene dirección. Si la regla dijera "desde la red del Wi‑Fi", no coincidiría y el visitante nunca obtendría IP. Es una pregunta de troubleshooting muy probable.

---

## 2. NAT, CGNAT, DHCP y DNS (semana 14)

### 2.1 NAT y PAT

**NAT** (*Network Address Translation*) cambia la dirección privada de un equipo por una pública al salir a Internet. Hace falta porque las direcciones privadas (`10.x`) no se pueden usar en Internet.

Hay tres tipos. La tabla indica **qué relación** establece cada uno y **si se usa** en la cooperativa.

| Tipo | Relación | ¿Se usa? |
|---|---|---|
| **Estático** | Una dirección privada siempre con la misma pública | No: no se publican servidores en Internet |
| **Dinámico** | Varias privadas que toman públicas de un grupo | No |
| **PAT** (o *overload*) | **Muchas** privadas comparten **una** pública; se distinguen por el número de puerto | **Sí**, en cada sede (RFC 3022) |

Los términos que se usan al hablar de NAT son cuatro: **inside local** es la dirección privada real del equipo (por ejemplo `10.1.0.70`); **inside global** es la dirección pública con la que sale (la IP del router); **outside local** y **outside global** son la dirección del destino en Internet.

### 2.2 La excepción de NAT con la VPN

El tráfico **entre sedes** tiene que viajar por la VPN **con sus direcciones privadas originales**. Si el router lo tradujera con PAT antes de enviarlo por la VPN, la otra sede no lo reconocería. Por eso, en la regla de NAT se indica: "**el tráfico hacia la otra sede no se traduce**; todo lo demás sí". Es uno de los errores más comunes al combinar NAT y VPN, y un buen escenario de troubleshooting.

### 2.3 NAT de la empresa vs CGNAT del proveedor

El **CGNAT** es un NAT que hace el **proveedor**, no la empresa. La tabla compara los dos según **quién lo hace**, **qué dirección recibe la empresa** y **sus consecuencias**.

| Aspecto | NAT de la empresa | CGNAT del proveedor |
|---|---|---|
| Quién lo hace | La cooperativa, en su router | El operador, en su red |
| Qué dirección recibe la empresa | Una IP pública | Una dirección del operador del rango `100.64.0.0/10` (RFC 6598), no pública |
| Cuántas traducciones hay | Una | Dos: la de la empresa y la del operador |
| Conexiones desde Internet hacia la empresa | Posibles | **Imposibles** sin ayuda del operador |
| Por qué existe | Para que muchos equipos compartan una IP | Porque al operador **se le acabaron las direcciones IPv4** |

**Cómo afecta a la cooperativa:** la planta está detrás de CGNAT, así que **nadie puede iniciar una conexión hacia ella**. La solución es que **la planta inicie** la VPN hacia la IP pública fija de Juliaca, usando **NAT-T** (la VPN viaja dentro de UDP, puerto 4500, que atraviesa el NAT). A largo plazo, la solución definitiva es **IPv6**, que no necesita NAT.

### 2.4 DHCP

**DHCP** asigna automáticamente a cada equipo su dirección IP, máscara, gateway y DNS (RFC 2131). Funciona en cuatro pasos, conocidos como **DORA**:

1. **Discover:** el equipo pregunta a todos "¿hay algún servidor DHCP?" (mensaje de difusión, desde la dirección 0.0.0.0).
2. **Offer:** el servidor le ofrece una dirección.
3. **Request:** el equipo la acepta.
4. **Ack:** el servidor confirma.

**Otros conceptos:** las **exclusiones** son direcciones que el servidor no reparte (las de los gateways y equipos fijos). Una **reserva** asigna siempre la misma dirección a un equipo concreto. El **relay** reenvía las peticiones cuando el servidor está en otra red, porque el mensaje Discover no atraviesa routers. Un **DHCP falso** es un router doméstico conectado por error que reparte direcciones incorrectas; los switches se pueden proteger contra eso.

**En la cooperativa:** DHCP en el router de cada sede, una configuración por VLAN. Si cae la VPN, la planta sigue dando direcciones.

### 2.5 DNS

**DNS** traduce nombres (como `www.google.com`) a direcciones IP (RFC 1034 y 1035). Usa el puerto 53. El equipo pregunta a su servidor DNS, y este busca la respuesta preguntando de nivel en nivel: primero a los servidores raíz, luego a los del dominio `.com` o `.pe`, y así hasta el final.

Los **registros** más comunes son: **A** (nombre → dirección IPv4), **AAAA** (nombre → IPv6), **CNAME** (un nombre que apunta a otro), **MX** (servidor de correo) y **PTR** (dirección → nombre, la búsqueda inversa).

**En la cooperativa:** el router de cada sede reenvía las consultas al DNS del proveedor y tiene uno público de respaldo. Para nombres internos se usa un subdominio propio o `home.arpa` (RFC 8375); **no `.local`**, que está reservado para otro protocolo y provoca conflictos.

**Falla típica:** "hay conexión, pero no se abren páginas". La red funciona y **falla el DNS**.

---

## 3. Administración remota segura (semana 15)

Administrar equipos a distancia es necesario (la planta está lejos), pero es también un riesgo: quien entre a un router puede tomar el control de la red. Estos son los conceptos:

- **SSH frente a Telnet:** Telnet envía todo **sin cifrar**, incluida la contraseña. **SSH** cifra la sesión. Se usa solo SSH versión 2.
- **Gestión dentro de banda o fuera de banda:** *dentro de banda* es administrar por la misma red de datos (separada con una VLAN de gestión); *fuera de banda* es usar una red aparte. La cooperativa usa **dentro de banda, con la VLAN 99**: una red aparte sería sobredimensionar.
- **AAA** (autenticación, autorización y registro): quién entra, qué puede hacer y qué hizo. En la cooperativa se usan usuarios locales en cada equipo; un servidor central (RADIUS o TACACS+) solo se justifica con muchos equipos o administradores.
- **Restringir el origen:** solo la **PC de TI** puede abrir sesiones de administración.
- **NTP:** todos los equipos con la misma hora. Sin ella, los registros de eventos de las dos sedes no se pueden comparar.
- **Copias de la configuración:** se guardan en el servidor, para recuperar un equipo que se avería.

---

## 4. SNMP y Syslog (semana 15)

### 4.1 SNMP

**SNMP** permite a un servidor de monitoreo **consultar el estado** de los equipos de red. Tiene cuatro piezas: el **gestor** (el servidor de monitoreo), el **agente** (en cada equipo), la **MIB** (la lista de datos que el equipo puede dar) y los **OID** (el identificador de cada dato, por ejemplo "tráfico de la interfaz 1").

El gestor **pregunta** periódicamente (modelo *pull*) por el puerto UDP 161. Además, el equipo puede **avisar** por su cuenta de un problema con un mensaje llamado **trap**, por el puerto UDP 162.

SNMP tiene tres versiones. La tabla indica la **seguridad** de cada una y **si se debe usar**.

| Versión | Seguridad | ¿Usar? |
|---|---|---|
| SNMPv1 | La clave (comunidad) viaja **sin cifrar** | No |
| SNMPv2c | La clave viaja sin cifrar | No, salvo en laboratorio |
| **SNMPv3** | Usuarios con autenticación y cifrado | **Sí**, en el nivel *authPriv* (autenticación + cifrado) |

### 4.2 Syslog

**Syslog** envía los **eventos** de cada equipo (por ejemplo "la interfaz se cayó") a un servidor central (RFC 5424), por el puerto UDP 514. A diferencia de SNMP, el equipo **envía** el mensaje cuando ocurre algo (modelo *push*).

Cada mensaje tiene un **nivel de gravedad** de 0 a 7. **Cuanto menor es el número, más grave.**

| Nivel | Nombre | Ejemplo |
|---|---|---|
| 0 | Emergencia | El equipo no se puede usar |
| 1 | Alerta | Hace falta actuar de inmediato |
| 2 | Crítico | Falla de hardware |
| 3 | Error | Error en una interfaz |
| 4 | Advertencia | Uso alto de procesador |
| 5 | Notificación | Una interfaz sube o baja; cambio de configuración |
| 6 | Informativo | Una regla del firewall bloqueó tráfico |
| 7 | Depuración | Mensajes de diagnóstico detallado |

### 4.3 SNMP y Syslog: diferencia

Es una pregunta segura. La tabla compara los dos en **qué dan**, **cómo funcionan** y **para qué sirven**.

| | SNMP | Syslog |
|---|---|---|
| Qué da | **Números**: tráfico, uso del procesador, estado de las interfaces | **Eventos en texto**: "la interfaz 1 se cayó a las 10:32" |
| Cómo funciona | El servidor pregunta (*pull*), y el equipo avisa con traps | El equipo envía (*push*) |
| Para qué sirve | Gráficas, alertas por umbral, ver tendencias | Saber **qué pasó y cuándo**, auditar |

**Conclusión:** son **complementarios**, por eso la cooperativa usa los dos, en el mismo servidor.

---

## 5. Monitoreo, telemetría y observabilidad (semana 15)

### 5.1 Herramientas de monitoreo (NMS)

Un **NMS** (*Network Management System*) es el programa que recoge el SNMP y el Syslog, muestra gráficas y envía alertas. La tabla compara opciones por **tipo** y por si **encajan** con la cooperativa.

| Herramienta | Tipo | ¿Encaja? |
|---|---|---|
| **Zabbix** | Software libre | Sí: muy completo, sin costo de licencia |
| **LibreNMS** | Software libre | Sí: descubre los equipos de red automáticamente; muy sencillo |
| PRTG | Comercial (gratis con pocos sensores) | Posible, pero de pago al crecer |
| Plataformas de fabricante (Cisco, Huawei) | Comercial | No: sobredimensionado |

**Elección:** Zabbix o LibreNMS, en un mini-PC en Juliaca.

### 5.2 Qué se monitorea

Monitorear no es "ver si está encendido", sino vigilar lo que afecta a la cooperativa. La tabla indica **qué se vigila**, **con qué** y **cuándo se avisa**.

| Qué | Con qué | Se avisa cuando… |
|---|---|---|
| Que los equipos estén encendidos | Ping y SNMP | Un equipo no responde durante 2 minutos |
| Enlaces e interfaces | SNMP y traps | Se cae una interfaz o uno de los cables agregados |
| La VPN | Comprobación hacia la otra sede | La otra sede no responde |
| Consumo de Internet | SNMP (tráfico de la interfaz) | Más del 80 % de forma sostenida |
| Paso al 4G | Syslog | Se activa el respaldo |
| Procesador y memoria | SNMP | Más del 80 % |
| Seguridad | Syslog | Muchos intentos de acceso fallidos o mucho tráfico bloqueado |

### 5.3 El ciclo de detección de fallas

Cuando algo falla, se sigue siempre el mismo ciclo: **detectar** (llega una alerta) → **aislar** (qué sede, qué equipo, qué capa) → **diagnosticar** (por qué falla) → **corregir** → **verificar** que ya funciona → **documentar** qué pasó. El razonamiento sobre el diagrama está en [[TF-05-Troubleshooting-Diagrama|troubleshooting]].

### 5.4 Telemetría y observabilidad

La **telemetría por streaming** es una forma moderna de monitoreo: en vez de que el servidor pregunte cada pocos minutos, **los equipos envían sus datos continuamente**, cada pocos segundos, en un formato estructurado (modelos YANG, enviados por gNMI).

La **observabilidad** va más allá de "¿funciona?": permite responder **por qué** pasa algo, combinando **métricas** (SNMP o telemetría), **eventos** (Syslog) y **flujos** (quién se comunica con quién, con NetFlow o IPFIX).

La tabla compara SNMP con la telemetría en **frecuencia**, **carga**, **requisitos** y **para qué tamaño de red** conviene.

| | SNMP | Telemetría |
|---|---|---|
| Frecuencia | Cada pocos minutos | Cada pocos segundos |
| Carga en el equipo | Alta si se pregunta muy seguido | Baja: el equipo envía solo lo que cambia |
| Requisitos | Cualquier equipo administrable | Equipos de gama alta compatibles |
| Para qué tamaño | Decenas o cientos de equipos | Cientos o miles: centros de datos, operadores |

> [!important] Evaluación para la cooperativa (la rúbrica pide **evaluar**)
> **Conclusión: no se implementa telemetría por ahora.**
> 1. Hay unos 15 equipos de red: consultarlos cada pocos minutos con SNMP es suficiente.
> 2. Los equipos PYME elegidos no la soportan; exigirla encarecería mucho el proyecto.
> 3. No hay personal para administrar una plataforma de telemetría.
>
> **Queda como evolución:** si la cooperativa crece, se puede añadir NetFlow para ver qué aplicaciones consumen el enlace, y telemetría al renovar los equipos.

---

## 6. Puertos y protocolos que conviene memorizar

Estas preguntas son rápidas y frecuentes. La tabla indica cada **servicio** y su **protocolo y puerto**.

| Servicio | Protocolo y puerto |
|---|---|
| DHCP | UDP 67 (servidor) y 68 (cliente) |
| DNS | UDP 53 (y TCP 53) |
| SSH | TCP 22 |
| Telnet (no usar) | TCP 23 |
| Web (HTTP / HTTPS) | TCP 80 / 443 |
| SNMP | UDP 161 (consultas) y 162 (traps) |
| Syslog | UDP 514 |
| NTP | UDP 123 |
| Negociación de la VPN (IKE) | UDP 500 |
| VPN a través de NAT (NAT-T) | UDP 4500 |
| Cifrado de la VPN (ESP) | Protocolo IP 50 |
