---
title: "Problemática de la CAC San Juan del Oro"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, problematica]
created: 2026-12-16
modified: 2026-12-16
node_size: 8
---
  
# Problemática de la CAC San Juan del Oro

**Relacionadas:** [[Negocio-CAC-SJO|Negocio]] · [[Beneficios-CAC-SJO|Beneficios]] · [[Vocabulario-Protocolos|Vocabulario de protocolos]]

Solo figuran problemas **con respaldo**: un dato y la fuente que lo demuestra. Cada uno indica qué hace la red. Hay dos grupos: los problemas del **negocio**, que justifican la red, y los del **lugar**, que deciden cómo se construye. Lo marcado con **(S)** es un supuesto; el número (S1, S2…) es su fila en el registro de supuestos de la carpeta `Supuesto/`.

---

## 1. Problemas del negocio

| N.º | Problema                                       | Respaldo (el dato)                                                                                                                                                                                                         | Fuente                               | Qué hace la red                                                                                                 |
| --- | ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| 1   | **Compras de acopio sin respaldo**             | El **30 %** de las compras no tenía comprobante válido ante SUNAT; la tesis califica el riesgo como "alto"                                                                                                                 | Tesis UPeU (2023), campaña 2019      | La laptop de acopio registra cada compra e imprime un ticket; la compra llega al servidor de Juliaca por la VPN |
| 2   | **Costos administrativos muy altos**           | La administración era el **53,8 %** del costo de exportar cada quintal                                                                                                                                                     | Tesis UPeU (2023)                    | Las compras llegan a Juliaca el mismo día, sin papeles que viajan 8 horas                                       |
| 3   | **No conoce sus costos por etapa**             | Sus memorias anuales no tenían costos por etapa                                                                                                                                                                            | Tesis UPeU (2023)                    | Con las compras registradas en el servidor se pueden calcular (fase 3 de la implementación)                     |
| 4   | **Nueva exigencia europea (EUDR)**             | El Reglamento (UE) 2023/1115 exige la **geolocalización de cada parcela** para demostrar que el café no viene de tierras deforestadas. La cooperativa participó en el taller del MIDAGRI sobre el tema en San Juan del Oro | MIDAGRI; PromPerú (Agraria.pe, 2026) | Los técnicos suben los puntos GPS por el Wi‑Fi `CAC-Campo` → VLAN 30 → VPN → servidor, con copias               |
| 5   | **La propia cooperativa reconoce la carencia** | Entre sus objetivos estratégicos están un "sistema de información y comunicación eficiente" y un "servicio informática acorde a la globalización"                                                                          | Web oficial, sección "Nosotros"      | La red es la base de ese objetivo                                                                               |

> [!tip] El argumento más fuerte
> El problema 5 demuestra que **la cooperativa ya quiere** mejorar su información: no le imponemos nada, le damos la red que pide su propio plan. Los problemas 1 y 4 dicen **por qué es urgente**: compras sin respaldo y un mercado que exige trazabilidad.

**Lo que la red no resuelve:** su web tiene los enlaces a redes sociales vacíos y un formulario que pide el DNI sin aviso de privacidad (revisada el 12/12/2026). Es una mejora aparte, ligada a la Ley 29733 de protección de datos personales, y no se presenta como parte de la red.

---

## 2. Problemas del lugar (realidad del despliegue)

| Problema | Respaldo (el dato) | Fuente | Cómo lo resuelve el diseño |
|---|---|---|---|
| **No hay fibra en el valle** | La red regional de fibra de PRONATEL en Puno no está operativa | PRONATEL; Ruwamux (2026) | Starlink como enlace principal de la planta |
| **Starlink no da IP pública** | Comparte direcciones con otros clientes detrás de **CGNAT** (100.64.0.0/10, RFC 6598): desde Internet no se puede llegar a la planta (S1) | RFC 6598 | La VPN la **inicia la planta** hacia la IP fija de Juliaca, con NAT‑T |
| **La planta está aislada** | De Puno a Sandia hay unas 4 h 20 min y de Sandia a San Juan del Oro unas 4 h más; la vía se daña con las lluvias | Rome2Rio; La República (2020) | Administración remota desde Juliaca: VPN, SSH v2, SNMPv3, Syslog y alertas |
| **Riesgo climático** | Un desborde del río San Juan del Oro dañó 238 viviendas; en la selva son comunes las tormentas eléctricas | Andina | Copia de los datos en Juliaca y en un disco externo; antenas con puesta a tierra |
| **Cortes de luz** | Frecuentes en el valle, por las lluvias y los desbordes (S13) | Supuesto, a confirmar con la cooperativa | UPS para la conexión y el servidor; la laptop de acopio tiene batería |
| **Cobertura 4G no confirmada** | Depende de cuál de los cuatro operadores móviles tenga señal en el distrito (S2) | OSIPTEL, "Checa tu señal" | 4G solo como respaldo; si no hay señal, se quita y el acopio sigue sin conexión |
| **Una sola persona de TI**, o un técnico externo | Una cooperativa de este tamaño no tiene un área de sistemas (S12) | Supuesto | Red simple: un router y un switch por sede, todo administrable desde Juliaca |

---

## 3. Del problema a la red, en una línea

| Problema | Necesidad | Elemento de la red |
|---|---|---|
| Compras sin respaldo | Registrar cada compra y que llegue a Juliaca | Laptop de acopio + VPN + servidor |
| EUDR | Guardar la ubicación de cada parcela | Wi‑Fi `CAC-Campo` + VLAN 30 + servidor con copias |
| Valle sin fibra | Internet en la planta | Starlink + 4G de respaldo |
| CGNAT | Unir las sedes aunque la planta no tenga IP pública | VPN IPsec iniciada por la planta, con NAT‑T |
| 8 horas de distancia | Atender la planta sin viajar | VPN + VLAN 99 + SSH v2 + SNMPv3 + Syslog |
| Cortes de luz | Que no caiga la conexión ni se dañen los datos | UPS por prioridad |

---

## 4. Fuentes (el respaldo)

- Tesis UPeU (2023), costos de exportación de la campaña 2019: https://repositorio.upeu.edu.pe/bitstreams/2877a022-6ab3-4f09-b0fd-efc80f9b3dc0/download
- Web oficial de la cooperativa: https://www.cacsanjuandeloro.org/
- Central Café y Cacao del Perú: https://centralcafeycacao.org.pe/cooperativas-socias/coop_sanjuandeloro/
- Registros de exportación (oficina en Juliaca): https://panjiva.com/Cooperativa-Agraria-Cafetalera/1056800
- Taller de la EUDR en San Juan del Oro (MIDAGRI): https://www.gob.pe/institucion/midagri/noticias/1288621-midagri-promotes-implementation-of-the-eudr-regulation-with-regional-workshop-in-puno
- Preparación para la EUDR (PromPerú, en Agraria.pe, 2026): https://www.agraria.pe/index.php/noticias/preparan-cadenas-de-cafe-y-cacao-para-cumplir-exigencias-eur-42348
- Red regional de fibra de Puno (PRONATEL): https://www.pronatel.gob.pe/sproyectos/proy_regional_puno.html
- Redes regionales detenidas (Ruwamux, 2026): https://www.ruwamux.com/post/las-redes-regionales-de-fibra-%C3%B3ptica-en-per%C3%BA-infraestructura-desplegada-burocracia-detenida-y-el-c
- Acceso a Sandia (La República, 2020): https://larepublica.pe/sociedad/2020/02/23/puno-en-sandia-pacientes-son-evacuados-a-pie-debido-a-danos-en-la-via-lrsd
- Desborde del río San Juan del Oro (Andina): https://andina.pe/agencia/noticia-emergencia-puno-desborde-rio-san-juan-del-oro-causo-danos-238-viviendas-1023099.aspx
- Cobertura móvil por distrito (OSIPTEL, "Checa tu señal"): https://www.gob.pe/institucion/osiptel/noticias/1198341-cual-es-la-empresa-que-garantiza-la-mayor-cobertura-movil-en-tu-distrito-averigualo-con-checa-tu-senal-del-osiptel
