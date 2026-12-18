---
title: "Beneficios de la red para la CAC San Juan del Oro"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, beneficios]
created: 2026-12-16
modified: 2026-12-16
node_size: 8
---

# Beneficios de la red para la CAC San Juan del Oro

**Relacionadas:** [[Negocio-CAC-SJO|Negocio]] · [[Problematica-CAC-SJO|Problemática]]

Qué gana la cooperativa con la red, **por qué** lo gana y **cuánto**. Los montos son cálculos propios hechos con los datos públicos de la cooperativa. Lo marcado con **(S)** es un supuesto, a confirmar con ella. Son órdenes de magnitud para justificar la inversión, no promesas de ganancia.

---

## 1. Cuánto cuesta la red

| Concepto                                                                 | Mínimo        | Máximo        |
| ------------------------------------------------------------------------ | ------------- | ------------- |
| Inversión en equipos e instalación                                       | S/ 15 250     | S/ 36 500     |
| Internet de las dos sedes, al año                                        | S/ 6 000      | S/ 14 400     |
| **Costo por año**, con la inversión repartida en 3 años de vida útil (S) | **S/ 11 100** | **S/ 26 600** |
| Costo por año frente a las ventas (S/ 6,3 millones)                      | 0,2 %         | **0,4 %**     |

**Cálculo del máximo:** 36 500 ÷ 3 + 14 400 = 12 167 + 14 400 ≈ **S/ 26 600 al año**.

**Lo que no incluye:** las PCs y laptops, y el sueldo de la persona de TI. Se supone que la cooperativa ya tiene a alguien o un técnico externo (S12).

**Ya ahorrado en el diseño:** al quitar lo que no tenía función (2.º switch con LACP, NAS, DNS local, switch de cámaras y regulador aparte), la inversión bajó unos **S/ 9 000** frente a nuestra primera versión.

---

## 2. Los beneficios, uno por uno

| N.º | Beneficio | Por qué lo da la red | Cuánto |
|---|---|---|---|
| 1 | **Cada compra de acopio queda respaldada** | La laptop registra cada compra; la caja entrega la liquidación de compra electrónica (el ticket es solo el registro interno); la compra llega al servidor de Juliaca por la VPN y queda con copia | Si el café comprado vale alrededor del 70 % de las ventas (S), las compras son unos S/ 4,4 millones al año. El 30 % que hoy no tiene respaldo son **unos S/ 1,3 millones al año** que pasan a tener comprobante y registro |
| 2 | **Seguir vendiendo a Europa (EUDR)** | El padrón de parcelas con GPS sube por el Wi‑Fi `CAC-Campo` y la VPN al servidor, con copias. Sin geolocalización, el café no puede entrar a la Unión Europea | Se conservan las ventas a la UE (Alemania, por ejemplo). Si fueran la quinta parte de las ventas (S), son **unos S/ 1,3 millones al año** |
| 3 | **Mantener los certificados** (orgánico, Fairtrade, SPP) | Las auditorías piden registros de compras y de trazabilidad; quedan ordenados en el servidor, con disco espejo y copia externa | Protege el precio más alto que se cobra por café certificado. No se cuantifica sin los contratos |
| 4 | **Juliaca ve el acopio del mismo día** | La laptop sincroniza cada pocos minutos (S17) en lugar de esperar papeles que viajan 8 horas | Pagos y decisiones con datos del día. Es la base para medir los costos por etapa y atacar el 53,8 % de costo administrativo |
| 5 | **Menos viajes para atender la planta** | TI administra y vigila desde Juliaca: VPN, SSH v2, SNMPv3, Syslog y alertas | Cada viaje evitado ahorra unos 2 días y unos S/ 250 en pasajes y viáticos (S). Con un viaje al mes: **≈ S/ 3 000 y 24 días de trabajo al año** |
| 6 | **El acopio no se detiene** | Programa local en la laptop, 4G de respaldo y UPS | Una caída de Internet en plena cosecha no frena ninguna compra |
| 7 | **Reclamos de peso aclarados y almacén vigilado** | Cámaras en la balanza y el almacén; NTP da la hora exacta de cada grabación | Un reclamo se resuelve con el video y no con la palabra de cada uno |
| 8 | **Datos de los socios protegidos** | VLAN por área, firewall entre zonas, Wi‑Fi de visitas aislado e IPsec entre sedes | Cuida los datos de 1 200 socios (Ley 29733) |
| 9 | **Crece sin rediseñar** | Bloque `10.3.0.0/16` reservado y el mismo modelo en cada sede | Un tercer acopio se suma con una VPN más, sin cambiar las direcciones |

---

## 3. ¿Se paga la red?

- La red cuesta, en el peor caso, **S/ 26 600 al año**.
- Lo que protege es el premio de los certificados: US$ 0,60/lb (Fairtrade 0,20 + orgánico 0,40) sobre 400 t son unos **S/ 2 millones al año**. Con solo la cuarta parte vendida así (S/ 490 mil), la red cuesta la dieciochoava parte.
- Eso también es el **2 %** de los S/ 1,3 millones de compras que hoy no tienen respaldo (26 600 ÷ 1 323 000). Ese monto queda documentado: no es una ganancia.
- **Basta con que la red evite perder o tener que justificar el 2 % de esas compras** para pagarse. O con que proteja el 2 % de las ventas a Europa.
- Los viajes evitados (unos S/ 3 000) solos no la pagan. **La red no se justifica por ahorros de TI, sino porque protege lo que genera el dinero**: las compras a los socios y los mercados que exigen trazabilidad.

**Comparación con lo que dice la presentación:** la inversión máxima es el **0,6 % de un año de ventas** (36 500 ÷ 6 300 000, diapositiva 10). Repartida en 3 años y sumando el Internet, es el **0,4 % al año**.

---

## 4. Para responder en la defensa

> "La red cuesta, en el peor caso, unos 26 600 soles al año: el 0,4 % de las ventas. No se justifica por lo que ahorra, sino por el riesgo que evita. El premio Fairtrade y el diferencial orgánico suman US$ 0,60 por libra: unos 2 millones de soles al año sobre 400 toneladas. Aunque solo la cuarta parte se venda así, son 490 mil soles, 18 veces el costo de la red. Esos premios dependen de los registros de compras y de parcelas, que la red lleva a Juliaca y respalda. Y permite registrar las parcelas con GPS para cumplir la norma europea."

**Cuidado:** los S/ 1,3 millones del beneficio 1 son compras que quedan documentadas, **no una ganancia**. No decir "la red protege 1,3 millones".

**Si preguntan "¿de dónde salen esos montos?":** las ventas salen de la tesis de la UPeU (8 700 quintales a US$ 197, precio de 2019, conservador). El premio Fairtrade (US$ 0,20/lb) y el diferencial orgánico (US$ 0,40/lb) son públicos (verificar la cifra vigente). El 70 % del valor del café comprado y la parte que se vende a Europa son supuestos, y por eso se presentan como estimaciones.
