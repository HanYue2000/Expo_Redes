---
title: "Registro de supuestos — CAC San Juan del Oro"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, supuesto]
created: 2026-12-12
modified: 2026-12-18
node_size: 8
---

# Registro de supuestos — CAC San Juan del Oro

**Relacionadas:** [[Informe-Tecnico-CAC-SJO|Informe técnico]] · [[Guion-Exposicion-CAC-SJO|Guion de la exposición]]

El trabajo de esta carpeta está **terminado con supuestos**: datos razonables que aún no confirmó la cooperativa. Esta nota los reúne en un solo lugar. Para cada uno indica **qué valor se usó**, **en qué se basa**, **qué pregunta de la ficha de entrevista lo confirma** (P1–P16, T1–T8, en `Ficha-Entrevista-SJO.pdf` de esta carpeta) y **qué cambia si la respuesta es distinta**. Está al día con la **versión 3** del diseño: cada equipo responde a una función del negocio.

La rúbrica acepta supuestos **si se dicen**: en el diagrama y las diapositivas llevan la marca **(S)**.

---

## 1. Supuestos de conexión (WAN)

| # | Supuesto | Base | Se confirma con | Si la respuesta es distinta |
|---|---|---|---|---|
| S1 | El valle usa **Starlink**, detrás de **CGNAT** | No hay fibra: la red regional de PRONATEL no opera. Starlink es la opción disponible | P1, T1 | **Fibra o radio con IP pública:** cualquiera de las dos sedes puede iniciar la VPN; el resto no cambia. **Sin Internet:** la propuesta incluye contratarlo |
| S2 | Hay **señal 4G** en el valle | [Datos abiertos de OSIPTEL](https://www.datosabiertos.gob.pe/dataset/cobertura-de-servicio-m%C3%B3vil-por-empresa-operadora) (marzo de 2023), cobertura declarada en el distrito: **Claro**, 4G en Yanamayo y 3G en Pacchani, Belén y Pampas de Moho; **Movistar**, solo 2G en la capital, aunque registra 2 estaciones 4G; **Bitel y Entel**, nada. Ninguna declara 4G en la capital del distrito | "Checa tu señal" de OSIPTEL, prueba con chip de Claro y de Movistar en la planta, y P2 | **Sin señal:** se quita SJO-LTE-01. El acopio sigue sin conexión gracias a la app local, y se acepta el riesgo |
| S3 | Juliaca tiene **fibra de 100 Mbps con IP fija** | Hay varios operadores de fibra en Juliaca | P3 | **Sin IP fija:** se contrata, porque la VPN la necesita. **Otra velocidad:** se revisa el cálculo (necesita ≈ 75 Mbps) |
| S4 | Solo hay **dos sedes** | Web oficial: oficina en Juliaca y acopio en San Juan del Oro | P4 | **Más locales:** cada uno es una sede más, con el bloque reservado `10.3.0.0/16` y su propia VPN hacia Juliaca (estrella). Con 4 o más sedes y caminos redundantes se justificaría OSPF |
| S5 | El costo actual de Internet es desconocido | — | P5 | Permite comparar el costo actual con el propuesto en la diapositiva 10 |

## 2. Supuestos de usuarios y equipos (LAN)

| # | Supuesto | Base | Se confirma con | Si la respuesta es distinta |
|---|---|---|---|---|
| S6 | Juliaca: **31 PCs** (Administración 15 con la de TI, Comercial 8, Calidad 8) y **3 impresoras** | Áreas que existen según la web y la tesis | P9 | Se cambia solo la máscara de esa VLAN: ninguna pasa del 67 % de uso. Con 48 puertos quedan 9 libres |
| S7 | San Juan del Oro: **6 PCs** de administración y caja, **3 laptops** de acopio y **4 técnicos** de campo | Oficina y responsable de acopio (tesis) | P9 | Igual que S6. La VLAN 30 es /27 para sumar laptops en cosecha |
| S8 | **4 cámaras en Juliaca y 8 en la planta** | En la planta se cuida el café y la balanza; Juliaca es una oficina | P9, T5 | Cambian el NVR (4 u 8 PoE) y el costo; la VLAN 60 no, porque solo tiene el NVR. Si ya tienen cámaras analógicas, se mantienen con su DVR |
| S9 | **Wi‑Fi para hasta 20 visitas en Juliaca y 40 productores en la planta** | Los socios esperan su turno en la entrega y asisten a asambleas | P9, P11 | **Más celulares:** se agranda la máscara de la VLAN 50 o se acorta el préstamo. **No lo quieren:** se quita la VLAN 50 de esa sede |
| S10 | La red de hoy es **solo el módem del operador** | Situación típica de una oficina pequeña | P10, T2–T4 | Sirve para el "antes y después". Si ya tienen VLAN o VPN, se reutiliza lo que esté bien |

## 3. Supuestos de operación

| # | Supuesto | Base | Se confirma con | Si la respuesta es distinta |
|---|---|---|---|---|
| S11 | El acopio se registra **en papel o Excel** | 30 % de compras sin comprobante (tesis, campaña 2019) | P6 | **Ya tienen un sistema:** se instala en la laptop de acopio y sincroniza por la VPN. Si solo funciona en línea, se justifica aún más el respaldo 4G |
| S12 | **Una sola persona de TI**, o nadie fijo | Tamaño de la cooperativa | P13 | **Técnico externo:** el monitoreo le avisa a él; la gestión remota sigue igual |
| S13 | **Cortes de luz frecuentes** en el valle | Lluvias y desbordes del río San Juan del Oro | P14 | **Casi no hay cortes:** en la planta basta un UPS de 650 VA (≈ 10 min). El de Juliaca se mantiene para apagar bien el servidor |
| S14 | **Archivos sin copias** organizadas | Situación típica | P8 | **Ya hacen copias:** se aprovechan. El servidor sigue con disco espejo y una copia externa; no se agrega NAS |
| S15 | Precios de equipos en **rangos de referencia** | Tiendas y precios de lista (Starlink, oct. 2026) | Cotizaciones | Se reemplazan los rangos por las cotizaciones en la diapositiva 10 y en el informe |
| S16 | La **balanza y el medidor de humedad van por USB** a la laptop de acopio | Equipos de acopio típicos; así el pesaje no depende de la red | P6 | **Tienen Ethernet:** van a la VLAN 30 con IP fija (.2–.5), fuera del DHCP |
| S17 | La laptop **sincroniza cada pocos minutos** con el servidor de Juliaca | Lo que permite un programa local con base de datos | P6 | **Solo al final del día:** la VPN se usa menos; el diseño no cambia |
| S18 | Los **técnicos de campo** registran las parcelas con el celular (GPS) | La exigencia europea (EUDR) de demostrar el origen de cada lote | Pregunta adicional: ¿quién registra las parcelas para Europa? | **Lo hace otra empresa o un certificador:** se quita el SSID `CAC-Campo` |
| S19 | **Consumos de los equipos** del UPS: ≈ 140 W en la planta y ≈ 180 W en Juliaca. El NVR con sus cámaras, que queda fuera, ≈ 55 W en la planta y ≈ 30 W en Juliaca | Consumos típicos de cada tipo de equipo | Ficha técnica de cada equipo | **Más carga:** se recalcula con la misma fórmula (W × 1,25 ÷ 0,6); 1 000 VA cubre hasta unos 480 W |
| S20 | **Dos AP en Juliaca**: la recepción y la sala de reuniones son ambientes separados | Distribución típica de una oficina; un AP no cubre bien a través de los muros | Visita o plano de la oficina | **Un solo ambiente:** basta un AP; se ahorran ese equipo y un puerto del switch |
| S21 | **Equipos de conexión y servidor en un gabinete de pared** junto al UPS, en la oficina de cada sede; antenas fuera con puesta a tierra; cableado Cat 6 con tramos de hasta 90 m | Equipos juntos comparten el UPS y quedan bajo llave; en la selva hay tormentas eléctricas; ANSI/TIA‑568.2‑D limita el tramo a 90 m | Visita o plano de cada sede | **Un tramo pasa de 90 m** (por ejemplo, el AP del patio de acopio): fibra o un switch pequeño. **No hay espacio para gabinete:** rack abierto en un ambiente con llave |
| S22 | La fibra de Juliaca llega por **GPON** (ONT del operador, ITU‑T G.984) | Es la tecnología de fibra al cliente de los operadores en el país | Contrato o visita técnica del operador | **Fibra dedicada (Ethernet):** cambia solo la norma de la WAN; el diseño no cambia |

---

## 4. Cómo pasar del supuesto al dato real

1. Hacer la entrevista con la ficha (versión por teléfono: preguntas con ★).
2. En esta nota, marcar cada supuesto como **confirmado** o **cambiado**.
3. Actualizar el diagrama, la diapositiva y el informe donde aparece (columna "Si la respuesta es distinta").
4. En las diapositivas, cambiar "(S)" por "Fuente: entrevista a [cargo], __/12/2026".

**Lo que no cambia con ninguna respuesta:** la segmentación por VLAN, el plan `10.SEDE.VLAN.x`, la VPN site-to-site cifrada, el firewall entre zonas, los servicios en el router de cada sede y la administración remota. Son decisiones de diseño, no datos de la empresa.
