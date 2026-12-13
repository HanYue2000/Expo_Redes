---
title: "Trabajo Final — Guía del diagrama .drawio"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, drawio, hld, lld]
created: 2026-12-10
modified: 2026-12-11
node_size: 8
---

# Trabajo Final — Guía del diagrama .drawio

**Relacionadas:** [[TF-03-Diseno-Red|Diseño de la red]] · [[TF-05-Troubleshooting-Diagrama|Troubleshooting sobre el diagrama]] · [[TF-08-Diapositivas|Guion de diapositivas]]

El diagrama es el **entregable principal** y, según indicó el docente, también la **herramienta de la defensa**: no se usarán programas ni comandos, y el troubleshooting se hará señalando el diagrama. Esta nota explica qué contiene el borrador, cómo abrirlo, cómo mejorarlo y qué no puede faltar.

---

## 1. Qué contiene el borrador

En esta carpeta está **`Topologia-CCVS.drawio`**, generado a partir del diseño. Tiene tres páginas, cada una con un propósito distinto:

| Página | Qué muestra | Para qué se usa |
|---|---|---|
| **1 - HLD** | Vista general: las dos sedes, sus routers, switches, equipos finales, Internet y la VPN. Mismo estilo que el ejemplo de la rúbrica | La diapositiva de arquitectura y la explicación general |
| **2 - LLD** | Detalle: direcciones de cada interfaz, tabla de VLAN por sede, direcciones fijas, reglas del firewall y normas | Demostrar que el direccionamiento es correcto |
| **3 - Troubleshooting** | La vista general con **15 marcas rojas (E1 a E15)** en los puntos de falla y una leyenda | Practicar y responder "¿qué pasaría si…?" |

> [!warning] Es un borrador generado automáticamente
> El archivo se generó a partir de la nota de diseño y **nadie lo ha visto todavía en pantalla**. Ábranlo, revisen que todo se vea bien (que nada se superponga y que las marcas rojas caigan en el lugar correcto) y mejórenlo siguiendo §3.

---

## 2. Cómo abrirlo

Hay tres formas de abrir y editar el archivo:

- **En el navegador:** entrar en <https://app.diagrams.net> → Archivo → Abrir desde → Dispositivo → elegir `Topologia-CCVS.drawio`.
- **Con la aplicación de escritorio:** instalar draw.io Desktop (es gratis) y abrir el archivo.
- **En grupo:** subir el archivo a Google Drive y abrirlo con diagrams.net; así los tres pueden editarlo a la vez.

**Al guardar**, mantener siempre el formato `.drawio`, que es el que se entrega. Para las diapositivas, exportar además cada página a **PNG** (Archivo → Exportar como → PNG, con zoom al 200 % para que se lea).

---

## 3. Cómo mejorar el borrador

### 3.1 Cambiar las cajas por iconos de red

El borrador usa cajas de colores, como el primer ejemplo de la rúbrica. El segundo ejemplo de la rúbrica usa **iconos de red**, que se ven más profesionales. Para añadirlos:

1. Abajo a la izquierda, pulsar **+ Más formas**, activar **Networking** y **Cisco19** (o **Cisco**) y aplicar.
2. Arrastrar el icono adecuado junto a cada caja o en su lugar.
3. Dejar el **nombre** y la **dirección IP** como texto debajo del icono, igual que en el ejemplo de la rúbrica.

La tabla indica qué **icono** usar para cada **equipo** del diagrama.

| Equipo | Icono |
|---|---|
| JUL-RT-01, SJO-RT-01 | Router (o router con escudo de firewall) |
| JUL-SW-CORE-01, JUL-SW-ACC-01, SJO-SW-01 | Switch |
| Puntos de acceso Wi‑Fi | Punto de acceso inalámbrico |
| JUL-SRV-01, JUL-NAS-01 | Servidor |
| Cámaras y grabadores | Cámara |
| Internet y proveedores | Nube |
| Routers 4G | Router con antena o módem |

### 3.2 Convenciones visuales

Un diagrama profesional usa siempre los mismos colores y tipos de línea, y los explica en una **leyenda**. La tabla indica cómo se representa cada **elemento** y qué **etiqueta** lleva.

| Elemento | Cómo se dibuja | Etiqueta |
|---|---|---|
| Cable de red normal | Línea negra fina | `1000BASE-T (IEEE 802.3ab)` |
| Enlace troncal | Línea negra gruesa | `Troncal 802.1Q · nativa 999` |
| Dos cables agregados | Dos líneas paralelas rodeadas por un óvalo | `LACP (IEEE 802.1AX)` |
| Conexión a Internet | Línea azul | Proveedor, tecnología y Mbps |
| VPN entre sedes | Línea roja discontinua | `VPN IPsec · IKEv2 + NAT-T` |
| Respaldo 4G | Línea roja punteada | `4G de respaldo` |
| Zonas de seguridad | Rectángulos de fondo de color | Nombre de la zona |
| Punto de falla (página 3) | Círculo rojo con número | `E1`, `E2`… |

### 3.3 La página de troubleshooting

Esta página es la que se usará cuando el docente pregunte "¿qué pasaría si…?". Para sacarle partido:

- Comprueben que cada marca roja esté **sobre el elemento correcto** (por ejemplo, E7 sobre los dos cables entre los switches de Juliaca). La lista de escenarios está en la leyenda y en [[TF-05-Troubleshooting-Diagrama|la nota de troubleshooting]].
- Pueden añadir **flechas de colores** que muestren el camino de un dato (por ejemplo, de una PC de acopio al servidor de Juliaca). Ayudan mucho a explicar qué se interrumpe en cada falla.
- Si quieren, pueden duplicar la página y dibujar en cada copia un escenario concreto, con el elemento que falla tachado en rojo.

---

## 4. Lo que no puede faltar (rúbrica)

Antes de entregar, comprueben que el diagrama tiene todo esto:

- [ ] Nombre de la empresa, sedes y número de usuarios
- [ ] Nombres de equipos con el formato `SEDE-TIPO-NN` en todos los equipos
- [ ] Dirección IP en cada extremo de cada enlace y gateway de cada VLAN
- [ ] Tabla de VLAN, subred y gateway por sede (ya en la página 2)
- [ ] Conexión a Internet de cada sede con proveedor, tecnología, velocidad y **CGNAT** en la planta
- [ ] Dónde actúan el **firewall**, el **NAT**, el **DHCP** y el **DNS**
- [ ] VLAN de gestión y servidor de monitoreo
- [ ] Normas **IEEE y RFC** junto a cada tecnología
- [ ] **Leyenda** de colores y líneas
- [ ] Página de **troubleshooting** con los puntos de falla

---

## 5. Errores típicos en diagramas de red

La tabla muestra **errores frecuentes** y **por qué restan puntos**, para evitarlos.

| Error | Por qué resta puntos |
|---|---|
| Direcciones sin máscara (`10.1.0.65` en vez de `10.1.0.65/27`) | No se puede comprobar si el direccionamiento es correcto |
| Gateways que no coinciden con la tabla de direcciones | El docente lo detecta enseguida: "direccionamiento incorrecto" |
| Enlaces sin tecnología ni velocidad | La conexión entre sedes queda sin justificar |
| Equipos en el dibujo que nadie sabe explicar | Una pregunta sobre ellos deja en evidencia que sobran |
| Diagrama ilegible en la diapositiva | Exportar a PNG con zoom alto y mostrarlo por partes |
| Diferencias entre el diagrama y las diapositivas | Revisar los dos el último día contra la [[TF-03-Diseno-Red#6. Plan de direccionamiento IP (VLSM)|tabla de direcciones]] |

**Si cambian algo del diseño**, actualicen primero [[TF-03-Diseno-Red|la nota de diseño]] y después el diagrama. La nota es la referencia: así el diagrama, las diapositivas y la defensa dicen lo mismo.
