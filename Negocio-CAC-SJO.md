---
title: "Negocio de la CAC San Juan del Oro"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, negocio]
created: 2026-12-16
modified: 2026-12-16
node_size: 8
---

# Negocio de la CAC San Juan del Oro

**Relacionadas:** [[Problematica-CAC-SJO|Problemática]] · [[Beneficios-CAC-SJO|Beneficios]] · [[Vocabulario-Protocolos|Vocabulario de protocolos]]

El docente lo dijo así: "detrás de una red tiene que haber un negocio que esté funcionando, que genere dinero" y que justifique comprarla y mantenerla. Esta nota resume ese negocio: quién es la cooperativa, cómo gana dinero, cómo trabaja y qué necesita cada una de sus funciones de la red. Lo marcado con **(S)** es un supuesto.

---

## 1. Quién es

| Dato | Valor | Fuente |
|---|---|---|
| Razón social | Cooperativa Agraria Cafetalera San Juan del Oro Ltda. | Web oficial; padrón de SUNAT |
| Origen | Asociación desde 1956; cooperativa desde 1961 | Web oficial; tesis UPeU |
| Tipo | Cooperativa de primer grado: sus socios son los productores | Web oficial |
| Socios | **1 200 activos** | Web oficial |
| Zona | Distritos de San Juan del Oro, San Pedro de Putina Punco, Yanahuaya y Alto Inambari (Sandia, selva de Puno) | Web oficial |
| Sede de acopio | San Juan del Oro, Av. Agricultura prolongación s/n | Padrón de SUNAT |
| Oficina | Juliaca, Av. Manuel Núñez Butrón 460 | Web oficial; registros de exportación |
| Distancia entre sedes | Unas **8 horas** por carretera | Rome2Rio; La República |
| Exportación | Unas **400 t de café al año** (≈ 8 700 quintales de 46 kg) | Central Café y Cacao |
| Destinos | EE. UU., Japón, Canadá, Reino Unido y Alemania | Central Café y Cacao; registros de exportación |
| Certificaciones | Orgánico, Fairtrade y SPP | Web oficial |
| Producto | Café verde arábica: orgánico, de comercio justo y especial (83 a 88 puntos SCA) | Web oficial |

**En una frase:** 1 200 productores de la selva de Puno que venden café orgánico y de comercio justo a tostadores de Europa, Norteamérica y Japón, con la oficina en Juliaca y la planta de acopio a 8 horas de distancia.

---

## 2. Cómo gana dinero

1. **Compra** el café pergamino a sus socios en la planta de acopio: lo pesa, mide su humedad, lo paga y entrega un ticket.
2. **Controla la calidad** de cada lote (análisis físico y cata).
3. **Lo vende y exporta** como café verde desde Juliaca. Un tercero lo procesa en Lima.
4. **Cobra más** porque el café es orgánico, de comercio justo y especial. Para mantener esos certificados debe demostrar en cada auditoría de quién compró y de qué parcela viene el café.

**Cuánto vende:** unos **S/ 6,3 millones al año** (8 700 quintales × US$ 197 por quintal × S/ 3,70 por dólar). El precio sale de la tesis de la UPeU (2023); el tipo de cambio es un supuesto (S).

**Lo que hay que entender:** el valor de la cooperativa está en el **volumen que acopia** de sus socios y en los **certificados** que le permiten vender más caro. Las dos cosas dependen de **registros**: cuánto se compró, a quién, a qué precio y de qué parcela. La red existe para que esos registros no se pierdan y lleguen a tiempo a Juliaca.

---

## 3. El flujo del negocio

La información **nace en el valle** y **se usa en Juliaca**. Por eso hace falta unir las dos sedes.

| N.º | Paso | Dónde | Qué información genera | Qué hace la red |
|---|---|---|---|---|
| 1 | Cosecha y secado | Parcelas de los socios | Ubicación de la parcela (GPS) | Los técnicos toman los puntos sin conexión y los suben por el Wi‑Fi `CAC-Campo` |
| 2 | **Acopio: comprar el café al socio** | Planta de San Juan del Oro | Peso, humedad, precio, pago y ticket | Nada en el momento: la laptop trabaja sin red, con la balanza y el medidor de humedad por USB |
| 3 | Control de calidad | Laboratorio | Puntaje de cada lote | VLAN 30 |
| 4 | Enviar las compras a Juliaca | Planta → oficina | Las compras del día | La laptop sincroniza con el servidor JUL-SRV-01 por la VPN |
| 5 | Pagar a los socios y llevar la contabilidad | Administración, Juliaca | Pagos y costos | VLAN 10 → servidor |
| 6 | Vender y exportar | Comercial, Juliaca | Contratos, certificados y documentos de aduana | Correo y videollamadas por la fibra de 100 Mbps (VLAN 20) |
| 7 | Auditorías de certificación y EUDR | Las dos sedes | Registros de compras y padrón de parcelas | Servidor con disco espejo y copia externa |

**El paso 2 es el corazón del negocio (core business).** Por eso **no depende de la red**: si se cae Internet, la planta sigue comprando y la laptop sincroniza cuando vuelve la conexión.

---

## 4. Funciones del negocio y lo que necesitan de la red

| Función del negocio | Dónde | Qué necesita de la red | Qué lo resuelve |
|---|---|---|---|
| Comprar el café al socio | Acopio, SJO | Que funcione aunque no haya Internet | Laptop con programa local, balanza y medidor por USB; VLAN 30 solo para sincronizar |
| Pagar a los socios y llevar la contabilidad | Administración, JUL | Recibir cada día las compras del acopio | Servidor JUL-SRV-01 y VPN |
| Demostrar de qué parcela viene el café (EUDR) | Técnicos de campo, SJO | Subir los puntos GPS de las parcelas | Wi‑Fi `CAC-Campo` → VLAN 30 → VPN → servidor |
| Vender y exportar | Comercial, JUL | Correo, videollamadas y documentos | Fibra de 100 Mbps; VLAN 20 |
| Cuidar el café almacenado y aclarar reclamos de peso | Almacén y balanza, SJO | Grabar el video y poder revisarlo | NVR con 8 cámaras (4 en Juliaca) |
| Dar Internet a socios y visitas | Las dos sedes | Internet sin entrar a la red interna | Wi‑Fi de visitas → VLAN 50, solo Internet |
| Que una persona de TI atienda dos sedes a 8 h | TI, JUL | Administrar y vigilar a distancia | VPN, VLAN 99, SSH v2 y monitoreo |
| No perder la conexión ni los datos en un corte de luz | Las dos sedes | Seguir conectado y apagar bien el servidor | Un UPS de 1 000 VA por sede |

---

## 5. Cuántos usuarios hay (para no sobredimensionar)

| Sede | Usuarios y equipos (S) |
|---|---|
| Juliaca | 31 PCs y 3 impresoras (16 equipos en Administración, 9 en Comercial y 9 en Calidad), 4 cámaras y hasta 20 visitas |
| San Juan del Oro | 6 PCs de administración, 3 laptops de acopio, 4 técnicos de campo, 3 impresoras (una de tickets), 8 cámaras y hasta 40 productores en el Wi‑Fi |

Son **unos 45 usuarios** en total. Por eso la red tiene un router y un switch por sede, y no más.

---

## 6. Para contarlo en la defensa (2 minutos)

> "La CAC San Juan del Oro es una cooperativa real de 1 200 socios que exporta unas 400 toneladas de café orgánico y de comercio justo al año, con ventas estimadas de 6,3 millones de soles. Compra el café en la planta de San Juan del Oro, en la selva de Sandia, y lo vende y exporta desde Juliaca, a 8 horas por carretera. Su negocio depende de los registros: cuánto compró, a quién y de qué parcela, porque eso le permite pagar a los socios, mantener sus certificados y seguir vendiendo a Europa. La red une las dos sedes para que esos registros lleguen a Juliaca el mismo día, pero el acopio nunca depende de ella: si se cae Internet, la planta sigue comprando."
