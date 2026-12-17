---
title: "Técnica de estudio de protocolos"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, estudio, herramientas]
created: 2026-12-16
modified: 2026-12-16
node_size: 8
---

# Técnica de estudio de protocolos

**Relacionadas:** [[TF-04-Teoria-Unidad3|Teoría de la Unidad III]] · [[TF-05-Troubleshooting-Diagrama|Troubleshooting]]

Los libros dan la idea, pero un protocolo se entiende cuando se **ven sus paquetes** y se **rompe a propósito**. Esta nota reúne las herramientas para lograrlo sin perder tiempo armando topologías a mano en Packet Tracer.

---

## Herramientas

| Necesidad                           | Herramienta                                                                                         | Por qué sirve                                                                                                                                                                                                                   |
| ----------------------------------- | --------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Ver cómo funciona el protocolo**  | **Wireshark + laboratorios de Kurose‑Ross** (gratis, `gaia.cs.umass.edu/kurose_ross/wireshark.php`) | Abres capturas reales de DHCP, ARP, TCP, DNS, ICMP o IPsec y ves cada campo del paquete. Pasas de "me hago una idea" a "lo veo"                                                                                                 |
| **Montar laboratorios en segundos** | **netlab + containerlab** (gratis, funciona en Linux con Docker)                                    | Describes la red en unas 10 líneas YAML (por ejemplo "3 routers, OSPF, 2 VLAN") y `netlab up` la deja armada y configurada en alrededor de un minuto. Luego entras a cada equipo, practicas `show`, rompes cosas y diagnosticas |
| **Usar IOS real de Cisco**          | **Cisco Modeling Labs Free** (hasta 5 nodos)                                                        | Mismos comandos que en el examen, pero con IOS real y no simulado                                                                                                                                                               |
| **Acelerar Packet Tracer**          | **MCP de Packet Tracer en Claude Code**                                                             | Pides, por ejemplo, "arma 2 sedes con VLAN 10/20, DHCP y NAT" y queda desplegado en segundos. Pasas directo a lo que se evalúa: probar, romper y diagnosticar, sin arrastrar cables                                             |

---

## Método por protocolo

1. **Entender** la idea en 5 minutos (un video de Jeremy's IT Lab o la sección del libro).
2. **Capturar** el protocolo en Wireshark y explicar cada campo en voz alta.
3. **Armarlo** en netlab o con el MCP y **romperlo** a propósito, por ejemplo quitando el gateway o cambiando la VLAN nativa.
4. **Explicar** qué falló y cómo se detectó. Es el mismo formato que el troubleshooting de la exposición (E1 a E15).

> [!note] En la defensa
> El docente no pide comandos: el troubleshooting se razona sobre el diagrama. Estas herramientas sirven para **entender** el protocolo y así poder razonar la falla con seguridad.
