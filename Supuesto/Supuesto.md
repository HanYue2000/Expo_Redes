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

---

## Contenido

1. Trabajo_Final/
   1.1. Supuesto/
       1.1.1. Supuesto.md ← esta nota
       1.1.2. Topologia-CAC-SJO-Iconos.drawio ← **entregable 1**: diagrama de 3 páginas, con iconos Cisco y franjas por capa
       1.1.2.1. Topologia-CAC-SJO.drawio ← versión anterior, con cajas (no se entrega)
       1.1.3. Presentacion-CAC-SJO.pptx ← **entregable 2**: 10 diapositivas con notas del orador
       1.1.4. Informe-Tecnico-CAC-SJO.md (y su `.docx` y `.pdf`)
       1.1.5. Registro-Supuestos-CAC-SJO.md
       1.1.6. Guion-Exposicion-CAC-SJO.md
       1.1.7. HLD-CAC-SJO.png · LLD-CAC-SJO.png · Troubleshooting-CAC-SJO.png ← páginas del diagrama exportadas
       1.1.8. CiscoSup.pkt ← maqueta en Packet Tracer (**no es entregable**: sirve para practicar el troubleshooting)

| Nota | Qué contiene | Cuándo usarla |
|---|---|---|
| [[Informe-Tecnico-CAC-SJO\|Informe técnico]] | La red completa: necesidades, arquitectura, IP, WAN, seguridad, servicios, monitoreo, troubleshooting, costos y normas | Documentación del trabajo; repaso antes de la defensa |
| [[Registro-Supuestos-CAC-SJO\|Registro de supuestos]] | Cada dato no confirmado, en qué se basa, qué pregunta lo confirma y qué cambia si es distinto | Después de la entrevista; si preguntan "¿esto es real?" |
| [[Guion-Exposicion-CAC-SJO\|Guion de la exposición]] | Reparto, tiempos, qué decir en cada diapositiva y la pregunta más probable | Para ensayar |

---

## El diagrama

`Topologia-CAC-SJO-Iconos.drawio` tiene tres páginas:

1. **1 - HLD:** las dos sedes con nombres, puertos, IP de gestión, enlaces con su norma, firewall marcado y leyenda.
2. **2 - LLD:** tablas de VLAN y VLSM, conexiones y puertos, rutas estáticas, otras redes y la matriz de acceso del firewall.
3. **3 - Troubleshooting:** el mismo diagrama con los 15 puntos de falla (E1 a E15) y su tabla de respuestas.

Usa los **iconos Cisco** que draw.io trae incluidos, como el ejemplo de la rúbrica. `Topologia-CAC-SJO.drawio` es la versión anterior, con cajas.

## Diferencias con el diseño de las notas TF

Esta versión usa el nombre real de la cooperativa en lugar de "CCVS" y fija tres decisiones que las notas dejaban abiertas:

| Tema | Notas TF | Esta versión | Por qué |
|---|---|---|---|
| Internet del valle | Fibra, satélite o radio | **Starlink**, detrás de CGNAT | No hay fibra en el valle; el radioenlace no es viable a esa distancia |
| Switch de acceso de Juliaca | 24 puertos | **48 puertos** | 31 PCs más impresoras no caben en 22 puertos libres |
| Cámaras de la planta | En el switch principal | En **SJO-SW-02**, un switch PoE de 8 puertos | El switch principal necesitaba 26 puertos y tiene 24 |

## La maqueta en Packet Tracer

`CiscoSup.pkt` reproduce el diseño con las mismas VLAN, IP, rutas y ACL. El profesor pidió solo diagramas, así que **no se entrega**: sirve para que el grupo compruebe que el diseño funciona y practique las fallas E1–E15. Usuario de laboratorio `ti-admin`, clave `LabCAC2026` (solo para la maqueta).

Probado en la maqueta:

| Prueba | Resultado |
|---|---|
| Acopio SJO → servidor JUL por el túnel | Pasa |
| Calidad JUL ↔ Acopio SJO | Pasa |
| Admin → NVR (las dos sedes) | Pasa |
| Wi‑Fi y Comercial → Internet | Pasa |
| Wi‑Fi → red interna · Admin → cámaras · Comercial → SJO · Cámaras → Internet | Bloqueado |
| SSH desde la PC de TI al switch de SJO · SSH desde Admin | Entra · Rechazado |
| Fibra de Juliaca caída | Internet sigue por 4G; el túnel cae (riesgo E1) |

Lo que Packet Tracer **no puede hacer**, y cómo se resolvió:

1. **IPsec IKEv2 y NAT-T:** PT no activa la licencia de seguridad. El túnel es **GRE**, sin cifrado, con las mismas direcciones (172.16.12.0/30).
2. **CGNAT de Starlink:** PT no traduce GRE a través de NAT, así que el router STARLINK enruta sin traducir. En la realidad, NAT-T resuelve esto encapsulando en UDP 4500.
3. **Equipos:** el switch de acceso es de 24 puertos (no hay 2960 de 48), SJO-SW-02 es un 2960 sin configurar, las cámaras son PCs y SNMPv3 no existe en PT (solo Syslog y NTP).
4. **Operadores:** los routers INTERNET, STARLINK y MOVIL-4G representan a los proveedores; SRV-PUBLICO (8.8.8.8) hace de Internet.
