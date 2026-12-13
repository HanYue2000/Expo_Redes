---
title: "Registro de supuestos — CAC San Juan del Oro"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, supuesto]
created: 2026-12-12
modified: 2026-12-12
node_size: 8
---

# Registro de supuestos — CAC San Juan del Oro

**Relacionadas:** [[Informe-Tecnico-CAC-SJO|Informe técnico]] · [[Guion-Exposicion-CAC-SJO|Guion de la exposición]]

El trabajo de esta carpeta está **terminado con supuestos**: datos razonables que aún no confirmó la cooperativa. Esta nota los reúne en un solo lugar. Para cada uno indica **qué valor se usó**, **en qué se basa**, **qué pregunta de la ficha de entrevista lo confirma** (P1–P16, T1–T8) y **qué cambia si la respuesta es distinta**.

La rúbrica acepta supuestos **si se dicen**: en el diagrama y las diapositivas llevan la marca **(S)**.

---

## 1. Supuestos de conexión (WAN)

| # | Supuesto | Base | Se confirma con | Si la respuesta es distinta |
|---|---|---|---|---|
| S1 | El valle usa **Starlink**, detrás de **CGNAT** | No hay fibra: la red regional de PRONATEL no opera. Starlink es la opción disponible | P1, T1 | **Fibra o radio con IP pública:** cualquiera de las dos sedes puede iniciar la VPN; el resto no cambia. **Sin Internet:** la propuesta incluye contratarlo |
| S2 | Hay **señal 4G** en el valle | El distrito tiene señal de algún operador, a verificar | P2 | **Sin señal:** se quita SJO-LTE-01. El acopio sigue sin conexión gracias a la app local, y se acepta el riesgo |
| S3 | Juliaca tiene **fibra de 100 Mbps con IP fija** | Hay varios operadores de fibra en Juliaca | P3 | **Sin IP fija:** se contrata, porque la VPN la necesita. **Otra velocidad:** se revisa el cálculo (necesita ≈ 75 Mbps) |
| S4 | Solo hay **dos sedes** | Web oficial: oficina en Juliaca y acopio en San Juan del Oro | P4 | **Más locales:** cada uno es una sede más, con un /22 del bloque reservado y su propio túnel hacia Juliaca (estrella). Con 4 o más sedes y caminos redundantes se justificaría OSPF |
| S5 | El costo actual de Internet es desconocido | — | P5 | Permite comparar el costo actual con el propuesto en la diapositiva 10 |

## 2. Supuestos de usuarios y equipos (LAN)

| # | Supuesto | Base | Se confirma con | Si la respuesta es distinta |
|---|---|---|---|---|
| S6 | Juliaca: **31 usuarios** (Administración 15, Comercial 8, Calidad 8) | Áreas que existen según la web y la tesis | P9 | Se recalcula la subred de esa VLAN. Hay espacio: cada sede usa menos del 20 % de su /22 |
| S7 | San Juan del Oro: **14** (Administración 6, acopio y calidad 8) | Oficina y responsable de acopio (tesis) | P9 | Igual que S6 |
| S8 | **12 + 8 cámaras** | Almacén, balanza y accesos | P9, T5 | Cambia el tamaño de la VLAN 60, el NVR y el costo. Si ya tienen cámaras analógicas, se mantienen con su DVR |
| S9 | **Wi‑Fi para hasta 40** productores y visitantes | Los socios esperan durante la entrega y las asambleas | P9, P11 | **No lo quieren:** se quita la VLAN 50 de esa sede |
| S10 | La red de hoy es **solo el módem del operador** | Situación típica de una oficina pequeña | P10, T2–T4 | Sirve para el "antes y después". Si ya tienen VLAN o VPN, se reutiliza lo que esté bien |

## 3. Supuestos de operación

| # | Supuesto | Base | Se confirma con | Si la respuesta es distinta |
|---|---|---|---|---|
| S11 | El acopio se registra **en papel o Excel** | 30 % de compras sin comprobante (tesis, campaña 2019) | P6 | **Ya tienen un sistema:** se conecta por la VPN; si depende de Internet, se justifica aún más el respaldo |
| S12 | **Una sola persona de TI**, o nadie fijo | Tamaño de la cooperativa | P13 | **Técnico externo:** el monitoreo le avisa a él; la gestión remota sigue igual |
| S13 | **Cortes de luz frecuentes** en el valle | Lluvias y desbordes del río San Juan del Oro | P14 | **Casi no hay cortes:** el UPS sigue siendo barato y se mantiene |
| S14 | **Archivos sin copias** organizadas | Situación típica | P8 | **Ya hacen copias:** el NAS se mantiene como copia centralizada |
| S15 | Precios de equipos en **rangos de referencia** | Tiendas y precios de lista (Starlink, nov. 2025) | Cotizaciones | Se reemplazan los rangos por las cotizaciones en la diapositiva 10 y en el informe |

---

## 4. Cómo pasar del supuesto al dato real

1. Hacer la entrevista con la ficha (versión por teléfono: preguntas con ★).
2. En esta nota, marcar cada supuesto como **confirmado** o **cambiado**.
3. Actualizar el diagrama, la diapositiva y el informe donde aparece (columna "Si la respuesta es distinta").
4. En las diapositivas, cambiar "(S)" por "Fuente: entrevista a [cargo], __/12/2026".

**Lo que no cambia con ninguna respuesta:** la segmentación por VLAN, el plan /22 por sede, la VPN cifrada, el firewall entre zonas, los servicios locales y la administración remota. Son decisiones de diseño, no datos de la empresa.
