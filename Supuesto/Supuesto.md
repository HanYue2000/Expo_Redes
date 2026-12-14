---
title: "Trabajo Final — Versión terminada con supuestos"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, supuesto]
created: 2026-12-12
modified: 2026-12-13
node_size: 13
---

# Trabajo Final — Versión terminada con supuestos

**Sube a:** [[5.8.3.4. Trabajo_Final|Trabajo Final Integrador]]

Esta carpeta contiene el **trabajo final completo, listo para entregar**, hecho con los datos públicos de la **CAC San Juan del Oro** y con **supuestos** donde falta información de la cooperativa. Si la entrevista confirma o cambia algún dato, solo hay que actualizar lo que indica el registro de supuestos.

Todo está en la **versión 2** (13/12/2026), corregida con las observaciones del docente: cada elemento de la red responde a una función real del negocio.

---

## Contenido

1. Trabajo_Final/
   1.1. Supuesto/
       1.1.1. Supuesto.md ← esta nota
       1.1.2. Topologia-CAC-SJO-Iconos.drawio ← **entregable 1**: diagrama de 3 páginas, con iconos Cisco y franjas por capa (v2)
       1.1.3. Presentacion-CAC-SJO.pptx ← **entregable 2**: 10 diapositivas con notas del orador (v2)
       1.1.4. Informe-Tecnico-CAC-SJO.md (y su `.docx` y `.pdf`, v2)
       1.1.5. Registro-Supuestos-CAC-SJO.md
       1.1.6. Guion-Exposicion-CAC-SJO.md
       1.1.7. HLD-CAC-SJO.png · LLD-CAC-SJO.png · Troubleshooting-CAC-SJO.png ← páginas del diagrama exportadas
       1.1.8. Topologia-CAC-SJO.drawio ← **versión 1, superada: no se entrega**
       1.1.9. CiscoSup.pkt ← maqueta en Packet Tracer de la versión 1 (**no es entregable**)
       1.1.10. videoCorreciones.mp4 · COORDINACION.md ← observaciones del docente y coordinación entre agentes

| Nota | Qué contiene | Cuándo usarla |
|---|---|---|
| [[Informe-Tecnico-CAC-SJO\|Informe técnico]] | La red completa: negocio, arquitectura, IP, VPN, seguridad, servicios, UPS, monitoreo, troubleshooting, costos y normas | Documentación del trabajo; repaso antes de la defensa |
| [[Registro-Supuestos-CAC-SJO\|Registro de supuestos]] | Cada dato no confirmado, en qué se basa, qué pregunta lo confirma y qué cambia si es distinto | Después de la entrevista; si preguntan "¿esto es real?" |
| [[Guion-Exposicion-CAC-SJO\|Guion de la exposición]] | Reparto, tiempos, qué decir en cada diapositiva y la pregunta más probable | Para ensayar |

---

## El diagrama

`Topologia-CAC-SJO-Iconos.drawio` tiene tres páginas:

1. **1 - HLD:** las dos sedes por franjas, con la VLAN de cada equipo, la balanza por USB, las etiquetas **UPS** en lo que respalda y la tabla "para qué sirve cada parte".
2. **2 - LLD:** puertos, tablas de VLAN `10.SEDE.VLAN.x`, direcciones fijas, rutas, matriz de acceso y los recuadros de la VPN, el DHCP y el UPS.
3. **3 - Troubleshooting:** el mismo diagrama con los 15 puntos de falla (E1 a E15) y su tabla de respuestas.

Usa los **iconos Cisco** que draw.io trae incluidos, como el ejemplo de la rúbrica.

## Versión 2: qué se corrigió

| Observación del docente | Corrección |
|---|---|
| Cada cosa debe respaldarse con una función del negocio | Diapositiva y sección "El flujo del negocio"; tabla "para qué sirve cada parte" en el diagrama |
| Una red demasiado grande para unos 45 usuarios | Se quitaron el 2.º switch y el LACP de Juliaca, SJO-SW-02, el NAS, el DNS local y el regulador aparte: unos S/ 9 000 menos |
| VLAN y direcciones difíciles de reconocer | Plan `10.SEDE.VLAN.x`: `10.2.30.25` es la sede 2, VLAN 30. Etiquetas "VLAN 40" y "VLAN 60" en el diagrama |
| Criterio del DHCP; cómo llega la cámara al grabador | DHCP en el router, solo para quien consume; IP fija excluida del rango para el resto. Las cámaras van al PoE del NVR, en su red interna |
| ¿Para qué un DNS? | Se quitó: el DHCP entrega el DNS del proveedor y uno público |
| La balanza no se ve | Dibujada, por USB a la laptop de acopio |
| El UPS "respalda todo" y es caro | 1 000 VA interactivo, solo conexión y servidor (≈ 180 W, 20–30 min); el NVR no |
| Raíz de spanning tree sin ningún bucle | Se quitó; queda RSTP por defecto con BPDU Guard |
| IPsec: escenario, cómo se levanta, qué se necesita | VPN site-to-site con tres casos (servidor interno, administración remota, sincronización), crypto ACL y cinco pasos de IKEv2 con NAT-T |

## Diferencias con el diseño de las notas TF

Esta versión usa el nombre real de la cooperativa en lugar de "CCVS" y fija tres decisiones que las notas dejaban abiertas:

| Tema | Notas TF | Esta versión | Por qué |
|---|---|---|---|
| Internet del valle | Fibra, satélite o radio | **Starlink**, detrás de CGNAT | No hay fibra en el valle; el radioenlace no es viable a esa distancia |
| Switch de Juliaca | 24 puertos | **Uno de 48 puertos** | 31 PCs, 3 impresoras, 2 AP, servidor, NVR y enlace = 39 puertos |
| Cámaras de la planta | En el switch principal | **Directo al NVR de 8 puertos PoE** | No ocupan puertos del switch ni necesitan uno aparte |

## La maqueta en Packet Tracer (versión 1)

`CiscoSup.pkt` reproduce la **versión 1** del diseño: no se actualizó a la versión 2 (direcciones, túnel, SJO-SW-02). El profesor pidió solo diagramas, así que **no se entrega**: sirve para practicar las fallas, con las diferencias de la tabla siguiente. Usuario de laboratorio `ti-admin`, clave `LabCAC2026` (solo para la maqueta).

| En la maqueta (v1) | En la versión 2 |
|---|---|
| Direcciones `10.1.0.0/22` y `10.2.0.0/22` | `10.SEDE.VLAN.x` |
| Túnel GRE sin cifrar, `172.16.12.0/30` (PT no activa IPsec IKEv2) | VPN IPsec por crypto ACL, sin red de túnel |
| SJO-SW-02 para las cámaras | Cámaras en el PoE del NVR |
| Cámaras simuladas con PCs; sin SNMPv3 | — |

Probado en la maqueta: acopio SJO → servidor JUL, Admin → NVR y Wi‑Fi → Internet pasan; Wi‑Fi → red interna, Admin → cámaras y SSH desde Admin se bloquean; con la fibra de Juliaca caída, Internet sigue por 4G y el túnel cae (riesgo E1).
