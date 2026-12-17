---
title: "Trabajo Final — Versión terminada con supuestos"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, supuesto]
created: 2026-12-12
modified: 2026-12-16
node_size: 13
---

# Trabajo Final — Versión terminada con supuestos

**Sube a:** [[5.8.3.4. Trabajo_Final|Trabajo Final Integrador]]

Esta carpeta contiene el **trabajo final completo, listo para entregar**, hecho con los datos públicos de la **CAC San Juan del Oro** y con **supuestos** donde falta información de la cooperativa. Si la entrevista confirma o cambia algún dato, solo hay que actualizar lo que indica el registro de supuestos.

Todo está en la **versión 3** (16/12/2026). La versión 2 corrigió las observaciones del video del docente: cada elemento de la red responde a una función real del negocio. La versión 3 aplica sus cinco indicaciones finales, sobre todo las normas por nivel jerárquico y la realidad del despliegue.

---

## Contenido

1. Trabajo_Final/
   1.1. Supuesto/
       1.1.1. Supuesto.md ← esta nota
       1.1.2. Topologia-CAC-SJO-Iconos.drawio ← **entregable 1**: diagrama de 3 páginas, con iconos Cisco y franjas por nivel jerárquico (v3)
       1.1.3. Presentacion-CAC-SJO.pptx ← **entregable 2**: 10 diapositivas con notas del orador (v3)
       1.1.4. Informe-Tecnico-CAC-SJO.md (y su `.docx` y `.pdf`, v3)
       1.1.5. Registro-Supuestos-CAC-SJO.md
       1.1.6. Guion-Exposicion-CAC-SJO.md
       1.1.7. Transcripcion-Video-Docente.md
       1.1.8. HLD-CAC-SJO.png · LLD-CAC-SJO.png · Troubleshooting-CAC-SJO.png ← páginas del diagrama exportadas
       1.1.9. Ficha-Entrevista-SJO.pdf ← preguntas P1–P16 y T1–T8 que confirmarían cada supuesto del registro
       1.1.10. videoCorreciones.mp4 ← video del docente (solo en el disco, no se sube a GitHub)

| Nota | Qué contiene | Cuándo usarla |
|---|---|---|
| [[Informe-Tecnico-CAC-SJO\|Informe técnico]] | La red completa: negocio, arquitectura, IP, VPN, seguridad, servicios, UPS, monitoreo, troubleshooting, costos y normas por nivel | Documentación del trabajo; repaso antes de la defensa |
| [[Registro-Supuestos-CAC-SJO\|Registro de supuestos]] | Cada dato no confirmado, en qué se basa, qué pregunta lo confirma y qué cambia si es distinto | Después de la entrevista; si preguntan "¿esto es real?" |
| [[Guion-Exposicion-CAC-SJO\|Guion de la exposición]] | Reparto, tiempos, qué decir en cada diapositiva y la pregunta más probable | Para ensayar |
| [[Transcripcion-Video-Docente\|Transcripción del video]] | Lo que dijo el docente sobre la versión 1, minuto a minuto, y cómo quedó cada corrección | Para comprobar que no falta ninguna observación |

---

## El diagrama

`Topologia-CAC-SJO-Iconos.drawio` tiene tres páginas:

1. **1 - HLD:** las dos sedes por nivel jerárquico (WAN, núcleo colapsado y perímetro, acceso, acceso Wi‑Fi y servicios, equipos finales), con las normas de cada nivel en la columna derecha, las normas descartadas, la VLAN de cada equipo, la balanza por USB, las etiquetas **UPS** en lo que respalda y la tabla "para qué sirve cada parte".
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

## Versión 3: las cinco indicaciones finales

| Indicación del docente | Cómo queda |
|---|---|
| 1. Conocer el negocio | Diapositivas 1 y 2: cooperativa real, flujo de acopio, EUDR y 30 % de compras sin comprobante |
| 2. La red da soporte al core business | Cada equipo nace de un paso del flujo; el acopio sigue aunque caiga la red |
| 3. Calidad sobre cantidad | Cuadro "normas que no se usan" en el diagrama y en el informe: OSPF, LACP, MPLS, 802.1X, DNS propio y telemetría |
| 4. Normas IEEE y RFC por nivel jerárquico | Modelo de dos capas con núcleo colapsado; cada franja del HLD lleva sus normas; §16 del informe por nivel |
| 5. Realidad del despliegue | Starlink por falta de fibra, 4G (S2), gabinete con UPS, antenas con puesta a tierra y cableado Cat 6 de hasta 90 m (S21), fibra GPON (S22) |
