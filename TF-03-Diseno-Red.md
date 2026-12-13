---
title: "Trabajo Final — Diseño de la red (HLD + LLD)"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, diseno, direccionamiento, vlsm, wan]
created: 2026-12-10
modified: 2026-12-11
node_size: 8
---

# Trabajo Final — Diseño de la red (HLD + LLD)

**Relacionadas:** [[TF-02-Propuesta-Empresa|Empresa y necesidades]] · [[TF-04-Teoria-Unidad3|Teoría de la Unidad III]] · [[TF-05-Troubleshooting-Diagrama|Troubleshooting sobre el diagrama]] · [[TF-06-Guia-Drawio|Guía del drawio]]

Esta nota describe **la red que se propone a la cooperativa** y **por qué es así**. Se lee de lo general a lo particular:

1. **Criterios y necesidades:** qué guía cada decisión (§1).
2. **Vista general (HLD):** las dos sedes y cómo se conectan (§2–§3).
3. **Detalle (LLD):** nombres, VLAN, direcciones IP, conexiones internas, WAN, seguridad, servicios y monitoreo (§4–§11).
4. **Normas** RFC e IEEE (§12).

No hay comandos: todo está explicado a nivel de **concepto y diagrama**, como pidió el docente.

---

## 1. Criterios de diseño: de las necesidades a la red

El docente pidió dos cosas: **criterio de diseño** y una red **de acuerdo a las necesidades de la empresa**. Por eso el diseño no empieza por las tecnologías, sino por lo que la cooperativa necesita. Cada decisión de esta nota responde a una necesidad.

### 1.1 Los ocho criterios

Un **criterio de diseño** es una regla que se usa para elegir entre alternativas. Estos son los ocho que guían la red; la tabla explica **qué significa** cada uno para la cooperativa y **cómo se aplica**.

| Criterio | Qué significa para la cooperativa | Cómo se aplica en la red |
|---|---|---|
| **Adecuación a la necesidad** | Cada elemento resuelve un problema concreto | Si algo no responde a una necesidad, no se incluye |
| **Costo acorde a la realidad** | Una cooperativa agraria tiene presupuesto limitado | Equipos PYME, software libre para el monitoreo, VPN sobre Internet en vez de un servicio WAN caro |
| **Disponibilidad donde importa** | El acopio no puede pararse en temporada de cosecha | Internet de respaldo, servicios locales en la planta, baterías (UPS). No se duplica todo, solo lo crítico |
| **Seguridad por segmentación** | En la misma red hay visitantes, productores y cámaras | Cada grupo en su propia red virtual (VLAN), separado por el firewall |
| **Simplicidad** | Probablemente haya una sola persona de TI | Pocas tecnologías, mismos números de VLAN en las dos sedes, nombres claros |
| **Administrable a distancia** | La planta está a horas de Juliaca | Administración remota segura y monitoreo centralizado en Juliaca |
| **Escalabilidad** | La cooperativa puede crecer (por ejemplo, una cafetería propia) | Direcciones reservadas para una tercera sede; subredes con margen |
| **Diagnosticable** | Cuando algo falle, hay que encontrarlo rápido | Diseño por capas y por zonas, nombres que dicen dónde está cada equipo, monitoreo y registro de eventos |

### 1.2 Matriz de trazabilidad

La **matriz de trazabilidad** conecta cada necesidad con la decisión que la resuelve. Es la mejor respuesta a "¿por qué diseñaron así?". Las columnas significan:

- **Necesidad:** lo que la cooperativa necesita (sale de [[TF-02-Propuesta-Empresa|la nota de la empresa]]).
- **Criterio:** cuál de los ocho criterios se aplica.
- **Decisión de diseño:** qué se pone en la red para cubrirla.
- **Si falla, qué pasa:** cómo se razona sobre el diagrama si esa parte falla. Es la conexión con el [[TF-05-Troubleshooting-Diagrama|troubleshooting]].

| # | Necesidad | Criterio | Decisión de diseño | Si falla, qué pasa |
|---|---|---|---|---|
| N1 | Registrar cada entrega de café en la planta y verla en Juliaca | Adecuación | VPN cifrada entre las dos sedes | Sin VPN, la planta sigue registrando localmente y envía los datos al volver la conexión |
| N2 | El acopio no se detiene si falla Internet en la selva | Disponibilidad | Internet de respaldo 4G; DHCP y DNS en la propia planta | Si cae el enlace principal, el tráfico pasa al 4G automáticamente |
| N3 | Los productores piden Wi‑Fi mientras esperan | Seguridad | Red Wi‑Fi aparte (VLAN 50) que **solo** sale a Internet | Aunque un productor lo intente, no llega a la red interna |
| N4 | Vigilar el almacén y la balanza | Seguridad y costo | Red aparte para cámaras (VLAN 60), sin Internet; grabación en la sede | Una cámara hackeada no puede atacar a nadie |
| N5 | La planta no tiene IP pública (el proveedor usa CGNAT) | Adecuación | La **planta inicia** la VPN hacia Juliaca, que sí tiene IP pública fija | Si Juliaca intentara iniciarla, no llegaría |
| N6 | Una sola persona de TI, en Juliaca | Administrable a distancia | Administración remota segura por la VPN; monitoreo y registros centralizados | Si cae la VPN, la planta funciona, pero no se puede administrar a distancia |
| N7 | Exportación: correo y videollamadas con compradores | Adecuación | Fibra de 100 Mbps en Juliaca (cálculo en §8.4) | Si la fibra cae, el 4G mantiene el correo, con menos velocidad |
| N8 | Datos contables y de socios sensibles | Seguridad | Administración separada del resto; tráfico entre sedes cifrado | Comercial o el Wi‑Fi no pueden llegar a Administración |
| N9 | Presupuesto limitado | Costo | VPN en vez de MPLS, equipos PYME, monitoreo con software libre | — |
| N10 | La luz en la selva es inestable | Disponibilidad | UPS en cada sede | Un corte breve no apaga la red |
| N11 | Crecer sin rehacer la red | Escalabilidad | Bloque de direcciones reservado para una tercera sede | La nueva sede se añade igual que la planta |

---

## 2. Vista general (HLD)

El esquema siguiente es la **vista general**: las dos sedes, su conexión a Internet y la VPN que las une. En el `.drawio` es la página **1 - HLD**.

```text
                              ┌──────────────────────────┐
                              │        INTERNET          │
                              └─────┬──────────────┬─────┘
             Fibra empresarial      │              │      Enlace rural (satélite, fibra o radio)
             IP pública fija        │              │      Detrás de CGNAT
             100 Mbps               │              │      30–50 Mbps
                     ┌──────────────┴───┐      ┌───┴──────────────┐
   4G respaldo ──────│    JUL-RT-01     │══════│    SJO-RT-01     │────── 4G respaldo
                     │ Router-firewall  │ VPN  │ Router-firewall  │
                     └────────┬─────────┘IPsec └────────┬─────────┘
                       Enlace troncal            Enlace troncal
                     ┌────────┴─────────┐      ┌────────┴─────────┐
                     │  JUL-SW-CORE-01  │      │    SJO-SW-01     │
                     └──┬───────────┬───┘      └──┬────────────┬──┘
                2 cables│           │             │            │
                ┌───────┴─────┐  Wi‑Fi, cámaras  Wi‑Fi, cámaras  PCs de acopio
                │JUL-SW-ACC-01│  servidores                      y balanzas
                └─────────────┘
       SEDE 1 — JULIACA (oficina central)    SEDE 2 — SAN JUAN DEL ORO (planta de acopio)
       ~50 usuarios + 12 cámaras             ~14 usuarios + 8 cámaras
```

**Cómo leer el esquema:** cada sede tiene la misma estructura de tres niveles.

1. **Router con firewall** (arriba): conecta la sede a Internet y a la otra sede, y protege la red.
2. **Switch** (en medio): conecta a todos los equipos de la sede.
3. **Equipos finales** (abajo): PCs, Wi‑Fi, cámaras, servidores.

Las sedes se comunican por una **VPN**: un "túnel" cifrado que viaja por Internet.

**Ejemplo de recorrido:** una PC de acopio de la planta envía un registro a Juliaca. El dato va de la PC al switch de la planta, de ahí al router, entra al túnel VPN, cruza Internet cifrado, llega al router de Juliaca y, por el switch, al servidor. Este recorrido es la base del troubleshooting: **si algo falla, el dato se detiene en algún punto de este camino**.

---

## 3. Las decisiones principales y sus alternativas

Cada decisión del diseño se tomó comparándola con otra opción. La tabla muestra **qué se decidió**, **qué alternativa se descartó** y **por qué**. Es la base de la parte de "justificación técnica" de la defensa (3 puntos individuales).

| Decisión | Alternativa descartada | Por qué |
|---|---|---|
| **VPN sobre Internet** entre las sedes | MPLS contratado al operador | MPLS cuesta mucho más y casi no llega a zonas rurales. Para dos sedes con tráfico moderado, una VPN cifrada es suficiente |
| **Rutas estáticas** | OSPF (enrutamiento dinámico) | Con dos sedes y un único camino entre ellas, no hay rutas alternativas que calcular. OSPF tendría sentido con 3 o 4 sedes o con caminos redundantes |
| **Un router con firewall por sede**, que también comunica las VLAN entre sí | Switch de capa 3 + firewall dedicado | Con este tráfico basta el router. Además, al pasar todo el tráfico entre VLAN por el router, **todo pasa por el firewall**. Un firewall dedicado sería sobredimensionar |
| **Switches administrables de capa 2** | Switches de capa 3 | No hace falta enrutar en el switch. Administrables significa que admiten VLAN, enlaces troncales y monitoreo |
| **Dos cables agregados (LACP) solo entre los switches de Juliaca** | LACP en todos los enlaces | Es el único enlace entre switches. En la planta hay un solo switch |
| **4G como respaldo** | Un segundo proveedor de fibra | En la selva no hay un segundo proveedor de fibra; el 4G es barato y solo se usa en emergencias |
| **DHCP en cada sede** | Un DHCP central en Juliaca | Si se cae la VPN, la planta sigue dando direcciones a sus equipos y el acopio continúa |
| **SNMPv3 + Syslog** en un servidor pequeño | Telemetría | Para unos 15 equipos de red, el monitoreo clásico es suficiente (ver [[TF-04-Teoria-Unidad3#5.4 Telemetría y observabilidad|la teoría]]) |

---

## 4. Nombres de los equipos

Todos los equipos se nombran con el formato **`SEDE-TIPO-NN`**, para que el nombre diga **dónde está** y **qué es**. Así, cuando aparece una alerta o se señala un equipo en el diagrama, se sabe enseguida de qué se trata.

| Parte del nombre | Significado | Valores posibles |
|---|---|---|
| SEDE | Dónde está | `JUL` Juliaca · `SJO` San Juan del Oro · `PUN` Puno (futura) |
| TIPO | Qué es | `RT` router · `SW-CORE` switch principal · `SW-ACC` switch de acceso · `SW` switch único · `AP` punto de acceso Wi‑Fi · `LTE` router 4G · `SRV` servidor · `NAS` almacenamiento · `NVR` grabador de cámaras |
| NN | Número del equipo | `01`, `02`… |

**Ejemplos:** `JUL-RT-01` es el router de Juliaca; `SJO-AP-02` es el segundo punto de acceso Wi‑Fi de la planta.

---

## 5. VLAN: cómo se separa la red por funciones

Una **VLAN** es una red virtual: divide un mismo switch en varias redes separadas, como si fueran switches distintos. Los equipos de una VLAN no pueden comunicarse con los de otra salvo que el router (y su firewall) lo permita.

Se usan **los mismos números de VLAN en las dos sedes** para cada función: así, "la VLAN 60 siempre son cámaras", en cualquier sede. En la tabla, **VLAN** es el número, **Nombre** cómo se llama, **Quién está** qué equipos contiene, y las dos últimas columnas indican en qué sede existe.

| VLAN | Nombre | Quién está | Juliaca | San Juan del Oro |
|---|---|---|---|---|
| 10 | ADMINISTRACION | Gerencia, contabilidad, administración de la planta | Sí | Sí |
| 20 | COMERCIAL | Ventas y exportación | Sí | No |
| 30 | CALIDAD / ACOPIO_CALIDAD | Laboratorio de cata (Juliaca); recepción, balanzas y humedad (planta) | Sí | Sí |
| 40 | SERVIDORES | Almacenamiento y servidor de monitoreo | Sí | No |
| 50 | WIFI_INVITADOS / WIFI_PRODUCTORES | Visitantes y productores: **solo Internet** | Sí | Sí |
| 60 | CCTV | Cámaras y grabador | Sí | Sí |
| 99 | GESTION | Los propios equipos de red, para administrarlos | Sí | Sí |
| 999 | NATIVA_NO_USO | Ningún equipo (ver nota) | Sí | Sí |

> [!note] ¿Para qué una VLAN sin equipos (la 999)?
> En los enlaces entre switches, el tráfico de la **VLAN nativa** viaja sin etiqueta. Si fuera la VLAN 1 (la de fábrica), un atacante podría aprovechar eso para saltar de una VLAN a otra (*VLAN hopping*). Usar como nativa una VLAN sin equipos elimina ese riesgo.

---

## 6. Plan de direccionamiento IP (VLSM)

### 6.1 Cómo se organizaron las direcciones

Se usan direcciones **privadas** del rango `10.0.0.0/8` (definidas en el **RFC 1918**), que no se usan en Internet y son gratuitas.

Cada sede recibe un **bloque /22**, es decir, 1 024 direcciones:

| Sede | Bloque | Uso |
|---|---|---|
| Juliaca | `10.1.0.0/22` (de 10.1.0.0 a 10.1.3.255) | Se usan 192 direcciones; el resto queda libre para crecer |
| San Juan del Oro | `10.2.0.0/22` (de 10.2.0.0 a 10.2.3.255) | Se usan 128; el resto queda libre |
| Puno (futura cafetería) | `10.3.0.0/22` | Reservado |

**Por qué un bloque por sede:** desde fuera, cada sede se describe con **un solo bloque**. Para llegar a "toda la planta" basta una sola ruta hacia `10.2.0.0/22`. Esto simplifica las rutas, el firewall y la VPN.

Dentro de cada bloque se usa **VLSM** (máscaras de longitud variable): cada VLAN recibe una subred del tamaño que necesita, en vez de todas iguales. Las subredes se asignan **de la más grande a la más pequeña**, para que encajen sin solaparse. El plan está **verificado**: no hay solapamientos y ninguna VLAN pasa del 65 % de uso, así que todas tienen margen para crecer.

### 6.2 Cómo leer las tablas

Cada fila es una VLAN. Las columnas son:

- **Necesita:** cuántos equipos tendrá (de la nota de la empresa).
- **Subred:** la red asignada, con su prefijo (`/26`, `/27`…).
- **Máscara:** el mismo prefijo en formato decimal.
- **Gateway:** la dirección del router en esa VLAN. Siempre es la **primera dirección utilizable**.
- **Rango útil:** las direcciones que pueden usar los equipos.
- **Broadcast:** la última dirección, reservada para mensajes a todos.
- **Útiles / uso:** cuántas direcciones caben y qué porcentaje se ocupa.

### 6.3 Juliaca — `10.1.0.0/22`

| VLAN | Necesita | Subred | Máscara | Gateway | Rango útil | Broadcast | Útiles / uso |
|---|---|---|---|---|---|---|---|
| 50 WIFI_INVITADOS | 40 | 10.1.0.0/26 | 255.255.255.192 | 10.1.0.1 | .1 – .62 | 10.1.0.63 | 62 / 65 % |
| 10 ADMINISTRACION | 15 | 10.1.0.64/27 | 255.255.255.224 | 10.1.0.65 | .65 – .94 | 10.1.0.95 | 30 / 50 % |
| 60 CCTV | 12 | 10.1.0.96/27 | 255.255.255.224 | 10.1.0.97 | .97 – .126 | 10.1.0.127 | 30 / 40 % |
| 20 COMERCIAL | 8 | 10.1.0.128/28 | 255.255.255.240 | 10.1.0.129 | .129 – .142 | 10.1.0.143 | 14 / 57 % |
| 30 CALIDAD | 8 | 10.1.0.144/28 | 255.255.255.240 | 10.1.0.145 | .145 – .158 | 10.1.0.159 | 14 / 57 % |
| 40 SERVIDORES | 4 | 10.1.0.160/28 | 255.255.255.240 | 10.1.0.161 | .161 – .174 | 10.1.0.175 | 14 / 29 % |
| 99 GESTION | 6 | 10.1.0.176/28 | 255.255.255.240 | 10.1.0.177 | .177 – .190 | 10.1.0.191 | 14 / 43 % |

### 6.4 San Juan del Oro — `10.2.0.0/22`

| VLAN | Necesita | Subred | Máscara | Gateway | Rango útil | Broadcast | Útiles / uso |
|---|---|---|---|---|---|---|---|
| 50 WIFI_PRODUCTORES | 40 | 10.2.0.0/26 | 255.255.255.192 | 10.2.0.1 | .1 – .62 | 10.2.0.63 | 62 / 65 % |
| 10 ADMINISTRACION | 6 | 10.2.0.64/28 | 255.255.255.240 | 10.2.0.65 | .65 – .78 | 10.2.0.79 | 14 / 43 % |
| 30 ACOPIO_CALIDAD | 8 | 10.2.0.80/28 | 255.255.255.240 | 10.2.0.81 | .81 – .94 | 10.2.0.95 | 14 / 57 % |
| 60 CCTV | 8 | 10.2.0.96/28 | 255.255.255.240 | 10.2.0.97 | .97 – .110 | 10.2.0.111 | 14 / 57 % |
| 99 GESTION | 4 | 10.2.0.112/28 | 255.255.255.240 | 10.2.0.113 | .113 – .126 | 10.2.0.127 | 14 / 29 % |

### 6.5 Ejemplo de cálculo (para explicar en la defensa)

**VLAN 10 de Juliaca: 15 equipos.**

1. Un /28 da 14 direcciones útiles: no alcanza. Un **/27** da 30: alcanza, con margen.
2. El /27 va de 32 en 32. Tras el /26 del Wi‑Fi (que ocupa de .0 a .63), el siguiente bloque libre empieza en **.64**.
3. Red `10.1.0.64/27` → gateway `.65` (la primera útil) → rango `.65 – .94` → broadcast `.95` (64 + 32 − 1).

### 6.6 Otras redes

Además de las VLAN, hay redes que unen los routers con Internet y entre sí. En la tabla, **Red** es la dirección, **Para qué** su función y **Direcciones** qué equipo usa cada una.

| Red | Para qué | Direcciones |
|---|---|---|
| `172.16.12.0/30` | El túnel VPN entre sedes | Juliaca `.1` · planta `.2` |
| IP pública fija (en el diagrama: `203.0.113.10/29`, un rango de ejemplo del RFC 5737) | Conexión a Internet de Juliaca | Router de Juliaca |
| IP del rango `100.64.0.0/10` (RFC 6598), asignada por el proveedor rural | Conexión a Internet de la planta, detrás de CGNAT | Router de la planta |
| `192.168.8.0/24` | Conexión con el router 4G de respaldo | Router de cada sede `.2` · router 4G `.1` |

### 6.7 Direcciones fijas de los equipos

Los equipos de infraestructura tienen **siempre la misma dirección** (no la reciben por DHCP). Así, el monitoreo y el firewall siempre los encuentran.

| Equipo | VLAN | Dirección |
|---|---|---|
| JUL-RT-01 | Todas | El gateway de cada VLAN (`.1`, `.65`, `.97`, `.129`, `.145`, `.161`, `.177`) |
| JUL-SW-CORE-01 | 99 | 10.1.0.178 |
| JUL-SW-ACC-01 | 99 | 10.1.0.179 |
| JUL-AP-01 a 03 | 99 | 10.1.0.180 a .182 |
| JUL-SRV-01 (monitoreo, registros y hora) | 40 | 10.1.0.162 |
| JUL-NAS-01 | 40 | 10.1.0.163 |
| JUL-NVR-01 | 60 | 10.1.0.98 (cámaras: .100 a .115) |
| PC de TI (la única que administra los equipos) | 10 | 10.1.0.70 |
| SJO-RT-01 | Todas | El gateway de cada VLAN (`.1`, `.65`, `.81`, `.97`, `.113`) |
| SJO-SW-01 | 99 | 10.2.0.114 |
| SJO-AP-01 y 02 | 99 | 10.2.0.115 y .116 |
| SJO-NVR-01 | 60 | 10.2.0.98 (cámaras: .100 a .107) |

---

## 7. Conexiones dentro de cada sede (switching y routing)

### 7.1 Cómo se conecta todo dentro de una sede

En cada sede, el **router** y el **switch** están unidos por un **enlace troncal** (*trunk*, norma **IEEE 802.1Q**): un solo cable que transporta todas las VLAN, cada una con su "etiqueta". El router tiene una **interfaz virtual por VLAN**, que es el gateway de esa VLAN. Así, el router comunica las VLAN entre sí (*inter-VLAN routing*) y, de paso, aplica el firewall a ese tráfico.

Los equipos finales (PCs, cámaras, Wi‑Fi) se conectan a **puertos de acceso**: cada puerto pertenece a una sola VLAN.

### 7.2 Juliaca

La tabla describe cada conexión. **Equipo / Puerto** es el extremo, **Conecta con** el otro extremo, y **Tipo** y **Detalle** cómo funciona esa conexión.

| Equipo / Puerto | Conecta con | Tipo | Detalle |
|---|---|---|---|
| JUL-RT-01, puerto 0 | Proveedor de fibra | WAN | IP pública fija |
| JUL-RT-01, puerto 1 | JUL-SW-CORE-01 | Troncal 802.1Q | Lleva las VLAN 10, 20, 30, 40, 50, 60 y 99 |
| JUL-RT-01, puerto 2 | Router 4G | WAN de respaldo | Solo se usa si falla la fibra |
| JUL-SW-CORE-01 ↔ JUL-SW-ACC-01 | Switch del segundo piso | 2 cables agregados (LACP, **IEEE 802.1AX**) | Si se corta un cable, el otro sigue |
| JUL-SW-CORE-01, puertos de acceso | Wi‑Fi, cámaras, grabador, servidores | Acceso con PoE | Cada uno en su VLAN |
| JUL-SW-ACC-01, puertos de acceso | PCs de oficina | Acceso | VLAN 10, 20 o 30 según el área |

**Protección contra bucles:** los switches usan **RSTP** (**IEEE 802.1w**), con el switch principal como raíz. Aunque con LACP no hay bucle, RSTP protege la red si alguien conecta un cable donde no debe.

### 7.3 San Juan del Oro

La planta es más sencilla: **un router y un solo switch**.

| Equipo / Puerto | Conecta con | Tipo | Detalle |
|---|---|---|---|
| SJO-RT-01, puerto 0 | Proveedor rural | WAN | IP asignada por el proveedor, detrás de CGNAT |
| SJO-RT-01, puerto 1 | SJO-SW-01 | Troncal 802.1Q | Lleva las VLAN 10, 30, 50, 60 y 99 |
| SJO-RT-01, puerto 2 | Router 4G | WAN de respaldo | Solo si falla el enlace principal |
| SJO-SW-01, puertos de acceso | PCs de acopio, balanzas, administración | Acceso | VLAN 10 o 30 |
| SJO-SW-01, puertos de acceso | Wi‑Fi (uno de exterior, para el patio) y cámaras | Acceso con PoE | VLAN 50 y 60 |

### 7.4 Cómo saben los routers a dónde enviar el tráfico (routing)

Cada router tiene **tres rutas estáticas**, escritas a mano. La tabla indica **a qué destino** lleva cada ruta, **por dónde** lo envía y **para qué** sirve.

| Router | Destino | Por dónde | Para qué |
|---|---|---|---|
| JUL-RT-01 | Todo Internet | Proveedor de fibra | Salida normal |
| JUL-RT-01 | Todo Internet (ruta de respaldo) | Router 4G | Solo se activa si falla la fibra (*ruta flotante*) |
| JUL-RT-01 | `10.2.0.0/22` (toda la planta) | Túnel VPN | Llegar a la planta |
| SJO-RT-01 | Todo Internet | Proveedor rural | Salida normal |
| SJO-RT-01 | Todo Internet (ruta de respaldo) | Router 4G | Solo si falla el enlace principal |
| SJO-RT-01 | `10.1.0.0/22` (toda la oficina) | Túnel VPN | Llegar a Juliaca |

**¿Qué es una ruta flotante?** Una ruta de respaldo con **menor prioridad** que la principal. Mientras la principal funciona, se ignora; si la principal desaparece, entra en uso. Para detectar que el proveedor falló (aunque el cable siga conectado), el router **comprueba periódicamente** que el proveedor responde.

---

## 8. Conexión entre sedes e Internet (WAN)

### 8.1 Qué tecnología usa cada sede

La tabla muestra, por sede, la conexión **principal**, la de **respaldo** y **por qué** se eligió así.

| Sede | Principal | Respaldo | Por qué |
|---|---|---|---|
| Juliaca | Fibra empresarial con **IP pública fija** | 4G | En Juliaca hay varios operadores con fibra. La IP fija es necesaria para que la planta pueda conectarse a Juliaca |
| San Juan del Oro | Lo mejor disponible y **verificado**: fibra rural, satélite o radioenlace | 4G (si hay cobertura) | En la selva hay pocas opciones. Cualquiera de ellas probablemente use **CGNAT** |

### 8.2 La VPN entre sedes

Una **VPN** (red privada virtual) crea un túnel cifrado por Internet. Para la cooperativa, es como si las dos sedes estuvieran unidas por un cable propio, pero sin pagar un enlace dedicado. Se usa **IPsec**, que da **confidencialidad** (nadie puede leer el tráfico) e **integridad** (nadie puede modificarlo).

### 8.3 El problema del CGNAT y cómo se resuelve

El **CGNAT** (*Carrier-Grade NAT*) es una técnica del proveedor: en vez de dar una IP pública a cada cliente, comparte una entre muchos y da al cliente una dirección del rango `100.64.0.0/10` (RFC 6598). La consecuencia es que **desde Internet no se puede iniciar una conexión hacia la planta**.

La tabla explica cada **efecto** del CGNAT y la **solución** que aplica el diseño.

| Efecto del CGNAT | Solución en el diseño |
|---|---|
| Juliaca no puede iniciar la VPN hacia la planta | **La planta inicia** siempre la VPN hacia la IP fija de Juliaca |
| La VPN tiene que atravesar el NAT del proveedor | Se usa **NAT-T**: la VPN viaja dentro de mensajes UDP (puerto 4500), que sí atraviesan el NAT |
| El proveedor puede "olvidar" la conexión si no hay tráfico | Mensajes periódicos mantienen la VPN activa y detectan si se cae |
| No se pueden ver las cámaras de la planta desde Internet | No se publican: se ven **a través de la VPN**. Además es más seguro |

> [!important] La frase para la defensa
> "Como la planta está detrás de CGNAT, no puede recibir conexiones. Por eso **la planta inicia la VPN** hacia la IP pública fija de Juliaca, usando NAT-T. Así funciona aunque el proveedor rural no nos dé una IP pública."

### 8.4 Cálculo del ancho de banda

Para saber qué velocidad contratar se estima el consumo. Los **supuestos** son:

- La mitad de los usuarios conectados a la vez (concurrencia del 50 %).
- 1,5 Mbps por usuario activo (correo, web, sistema contable).
- Videollamadas ocasionales de 3 Mbps.
- Las cámaras graban en la propia sede; solo se ven a distancia de vez en cuando, en baja calidad (0,5 Mbps por cámara).
- Un 50 % de margen sobre el total.

La tabla muestra el **cálculo**, el **resultado** y la **velocidad a contratar**.

| Sede | Cálculo | Resultado | Contratar |
|---|---|---|---|
| Juliaca | 31 usuarios × 50 % × 1,5 Mbps = 23 · + 2 videollamadas = 6 · + Wi‑Fi de visitantes (limitado) = 10 · + tráfico con la planta = 10 · total 49 · + 50 % de margen | ≈ 75 Mbps | **100 Mbps** |
| San Juan del Oro | 14 usuarios × 50 % × 1,5 Mbps = 10,5 · + Wi‑Fi de productores (limitado) = 5 · + 4 cámaras vistas a distancia = 2 · total 17,5 · + 50 % de margen | ≈ 26 Mbps | **30 a 50 Mbps** |

En la defensa lo importante es **saber explicar el cálculo**, no el número exacto.

---

## 9. Disponibilidad: qué pasa si algo falla

La disponibilidad es la capacidad de la red de **seguir funcionando cuando algo falla**. La tabla lista cada **riesgo**, la **medida** que lo cubre y el **tipo de medida**. El razonamiento completo de cada falla, sobre el diagrama, está en [[TF-05-Troubleshooting-Diagrama|troubleshooting]].

| Riesgo | Medida | Tipo |
|---|---|---|
| Se corta la fibra de Juliaca | Ruta de respaldo por 4G | Enlace redundante |
| Se corta el enlace de la planta | 4G de respaldo; DHCP y DNS locales | Enlace redundante y autonomía |
| Se corta un cable entre los switches de Juliaca | Dos cables agregados (LACP) | Enlace redundante |
| Alguien conecta un cable que forma un bucle | RSTP y protección de puertos | Protección |
| Corte de luz (frecuente en la selva) | UPS en cada sede | Respaldo eléctrico |
| Se avería un equipo | Configuración respaldada en el servidor; switch de repuesto | Recuperación |

**Lo que no se duplica, y por qué:** no hay un segundo router en cada sede. Duplicar el equipo más caro duplicaría el costo, y para una cooperativa una caída de unas horas es tolerable si hay respaldo. Es una decisión consciente de **no sobredimensionar**, y hay que decirlo así en la defensa.

---

## 10. Seguridad

### 10.1 Zonas de seguridad

Una **zona** agrupa redes con el mismo nivel de confianza. El tráfico **entre zonas** siempre pasa por el firewall del router.

| Zona | VLAN | Nivel de confianza |
|---|---|---|
| Interna | 10, 20, 30, 40 | Alto |
| Gestión | 99 | Muy alto (acceso restringido) |
| Cámaras (IoT) | 60 | Bajo: son dispositivos poco seguros |
| Invitados y productores | 50 | Ninguno |
| Externa | Internet | Ninguno |

### 10.2 Quién puede comunicarse con quién

La **matriz de acceso** resume las reglas del firewall. Se lee así: cada **fila** es el **origen** del tráfico y cada **columna** el **destino**. ✅ significa que está permitido y ❌ que está bloqueado.

| Origen ↓ / Destino → | Admin. 10 | Comercial 20 | Calidad 30 | Servidores 40 | Cámaras 60 | Gestión 99 | Otra sede | Internet |
|---|---|---|---|---|---|---|---|---|
| **Administración 10** | — | ✅ | ✅ | ✅ | ✅ (solo ver el grabador) | ❌ | ✅ | ✅ |
| **Comercial 20** | ❌ | — | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ |
| **Calidad 30** | ❌ | ❌ | — | ✅ | ❌ | ❌ | ✅ (datos del acopio) | ✅ |
| **Wi‑Fi 50** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ **solo Internet** |
| **Cámaras 60** | ❌ | ❌ | ❌ | ❌ | — | ❌ | ❌ | ❌ |
| **Gestión 99** | ❌ | ❌ | ❌ | ✅ (enviar monitoreo) | ❌ | — | ✅ | ❌ |
| **PC de TI** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (administrar) | ✅ | ✅ |

**Qué protege cada regla importante:**

- **Wi‑Fi solo a Internet:** un visitante o un productor no puede ver la red interna.
- **Cámaras aisladas, sin Internet:** si una cámara es hackeada, no puede atacar a nadie ni enviar datos fuera.
- **Gestión solo desde la PC de TI:** nadie más puede cambiar la configuración de los equipos.

Estas reglas se implementan con **listas de control de acceso (ACL)** en el router. La teoría está en [[TF-04-Teoria-Unidad3#1.5 Listas de control de acceso (ACL)|la nota de teoría]].

---

## 11. Servicios y administración

### 11.1 Servicios de red

La tabla indica **qué servicio**, **dónde funciona** y **por qué así**.

| Servicio | Dónde | Por qué así |
|---|---|---|
| **DHCP** (da direcciones automáticamente) | En el router de cada sede, uno por VLAN | Si cae la VPN, la planta sigue dando direcciones |
| **DNS** (traduce nombres a direcciones) | El router de cada sede reenvía las consultas al DNS del proveedor; hay un DNS público de respaldo | Funciona aunque se caiga la VPN. Para nombres internos se usa un subdominio propio o `home.arpa` (RFC 8375), **no `.local`**, que está reservado para otro uso |
| **NAT/PAT** (comparte la IP pública) | En el router de cada sede, hacia Internet | El tráfico **entre sedes no se traduce**: viaja por la VPN con sus direcciones privadas |
| **CGNAT** | Lo aplica el proveedor rural, no la cooperativa | El diseño lo tiene en cuenta (§8.3) |

### 11.2 Administración y monitoreo

| Elemento | Decisión | Por qué |
|---|---|---|
| Administración remota | Solo con **SSH v2**, solo desde la PC de TI, por la VLAN 99; la planta, a través de la VPN | SSH cifra la sesión; Telnet envía la contraseña sin cifrar |
| Servidor de monitoreo | JUL-SRV-01, con un programa libre (Zabbix o LibreNMS) | Sin costo de licencia |
| SNMP | Versión 3 con autenticación y cifrado | Las versiones 1 y 2c envían la clave sin cifrar |
| Registro de eventos | Todos los equipos envían sus eventos (Syslog) al servidor | Para saber qué pasó y cuándo |
| Hora | Todos los equipos con la misma hora (NTP) | Sin hora común no se pueden comparar los eventos de dos sedes |
| Alertas | Caída de un equipo, de un enlace o de la VPN; enlace saturado | Detectar la falla antes de que llamen los usuarios |
| Telemetría | **Evaluada y descartada por ahora** | Ver [[TF-04-Teoria-Unidad3#5.4 Telemetría y observabilidad|teoría §5.4]] |

---

## 12. Normas RFC e IEEE

La rúbrica pide que el diagrama tenga **las normas de cada tecnología**. Estas tablas indican **qué norma**, **qué define** y **dónde aparece** en la red. Escriban la norma junto a cada elemento en el `.drawio`.

### 12.1 Normas IEEE (redes físicas y de enlace)

| Norma | Qué define | Dónde aparece |
|---|---|---|
| IEEE 802.3 | Ethernet | Todos los cables de red |
| IEEE 802.3ab | Gigabit Ethernet por cobre | Enlaces entre equipos |
| IEEE 802.3af / at | PoE: alimentación eléctrica por el cable de red | Switches que alimentan Wi‑Fi y cámaras |
| IEEE 802.1Q | VLAN y enlaces troncales | Enlaces router–switch y switch–switch |
| IEEE 802.1w | RSTP: protección contra bucles | Switches de Juliaca |
| IEEE 802.1AX | LACP: agregación de enlaces | Los dos cables entre switches de Juliaca |
| IEEE 802.11ax | Wi‑Fi 6 | Puntos de acceso |

### 12.2 RFC (protocolos de Internet)

| RFC | Qué define | Dónde aparece |
|---|---|---|
| RFC 791 | IPv4 | Toda la red |
| RFC 1918 | Direcciones privadas | Las redes `10.x` |
| RFC 4632 | Notación CIDR (`/22`, `/26`…) | Plan de direcciones |
| RFC 5737 | Direcciones de ejemplo para documentación | IP públicas del diagrama |
| RFC 2131 | DHCP | Routers de cada sede |
| RFC 1034 / 1035 | DNS | Routers de cada sede |
| RFC 3022 | NAT y PAT | Salida a Internet |
| RFC 6598 | Rango del CGNAT (`100.64.0.0/10`) | Conexión de la planta |
| RFC 4301 | Arquitectura IPsec | VPN |
| RFC 7296 | IKEv2 (negociación de la VPN) | VPN |
| RFC 3948 | NAT-T (VPN a través de NAT) | VPN de la planta |
| RFC 4253 | SSH | Administración remota |
| RFC 3414 | Seguridad de SNMPv3 | Monitoreo |
| RFC 5424 | Syslog | Registro de eventos |
| RFC 5905 | NTP | Sincronización de hora |
| RFC 8375 | Dominio `home.arpa` | Nombres internos (opción) |
