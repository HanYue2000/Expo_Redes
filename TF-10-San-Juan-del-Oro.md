---
title: "Trabajo Final — Análisis de la CAC San Juan del Oro"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, contexto, necesidades, san-juan-del-oro]
created: 2026-12-12
modified: 2026-12-12
node_size: 8
---

# Trabajo Final — Análisis de la CAC San Juan del Oro

**Relacionadas:** [[TF-02-Propuesta-Empresa|Propuestas de empresa]] · [[TF-03-Diseno-Red|Diseño de la red]] · [[TF-07-Defensa|Defensa]]

Esta nota estudia a fondo a la **Cooperativa Agraria Cafetalera San Juan del Oro Ltda.**, una de las dos finalistas de [[TF-02-Propuesta-Empresa|TF-02]]. Sigue este orden:

1. Quién es.
2. Cómo trabaja hoy.
3. Qué problemas tiene, con pruebas.
4. **Qué necesita** (el análisis de necesidades).
5. Qué le proponemos, empezando por la red.

## Índice

- [[#1. Quién es|1. Quién es]]
- [[#2. Cómo trabaja hoy|2. Cómo trabaja hoy]]
- [[#3. Problemas actuales, con pruebas|3. Problemas actuales, con pruebas]]
- [[#4. Análisis de necesidades|4. Análisis de necesidades]]
    - [[#4.1 Necesidades del negocio|4.1 Necesidades del negocio]]
    - [[#4.2 Necesidades de red (lo que la red debe garantizar)|4.2 Necesidades de red (lo que la red debe garantizar)]]
    - [[#4.3 Lo que NO necesita (para no sobredimensionar)|4.3 Lo que NO necesita (para no sobredimensionar)]]
- [[#5. Propuestas y mejoras|5. Propuestas y mejoras]]
    - [[#5.1 Propuesta principal: la red de dos sedes|5.1 Propuesta principal: la red de dos sedes]]
    - [[#5.2 Mejoras que la red hace posibles|5.2 Mejoras que la red hace posibles]]
    - [[#5.3 Mejoras de gestión de TI|5.3 Mejoras de gestión de TI]]
    - [[#5.4 Fases de implementación|5.4 Fases de implementación]]
    - [[#5.5 Costo y viabilidad|5.5 Costo y viabilidad]]
- [[#6. Cómo usar este análisis en el trabajo final|6. Cómo usar este análisis en el trabajo final]]
- [[#7. Qué falta confirmar|7. Qué falta confirmar]]
- [[#8. Fuentes|8. Fuentes]]

> [!success] Novedad que resuelve la regla de decisión de TF-02
> La **web oficial** de la cooperativa (cacsanjuandeloro.org) da como dirección **Av. Manuel Núñez Butrón 460**, y los registros de exportación la sitúan en **Juliaca**. Son dos fuentes independientes, así que **la oficina en Juliaca existe**. Según la regla de TF-02, **la empresa elegida pasa a ser San Juan del Oro**. Falta solo la confirmación formal en SUNAT ("Establecimientos anexos").

---

## 1. Quién es

En la tabla, **Estado** indica si el dato está **confirmado** (fuente oficial o dos fuentes coinciden) o **por verificar** (una sola fuente no oficial).

| Dato | Valor | Fuente | Estado |
|---|---|---|---|
| Razón social | Cooperativa Agraria Cafetalera San Juan del Oro Ltda. | Tesis UPeU; padrón de SUNAT | Confirmado |
| RUC | 20114942937 (activo, habido) | Agregadores del padrón de SUNAT | Por verificar en SUNAT |
| Origen | Asociación desde 1956; inscrita como cooperativa el **7 de enero de 1961** en Juliaca, con 40 agricultores | Web oficial; tesis UPeU | Confirmado |
| Tipo | Cooperativa de **primer grado**: sus socios son los productores | Web oficial | Confirmado |
| Sede del valle | Av. Agricultura prolongación s/n, San Juan del Oro (domicilio fiscal) | Padrón de SUNAT; directorio de la DIRCETUR | Confirmado |
| Oficina en Juliaca | **Av. Manuel Núñez Butrón 460** | Web oficial; registros de exportación | Confirmado (falta el anexo en SUNAT) |
| Socios | **1 200 socios activos**, de los que 98 son mujeres que manejan 910 ha. Unas 2 800 familias han pasado por la cooperativa desde su fundación | Web oficial | Confirmado |
| Zona | Distritos de San Pedro de Putina Punco, San Juan del Oro, Yanahuaya y Alto Inambari (99 % en Sandia, 1 % en Carabaya) | Web oficial | Confirmado |
| Superficie | Unas 2,5 ha por socio, es decir, **unas 3 000 ha** | Web oficial (cálculo propio) | Estimado |
| Exportación | Unas **400 t de café al año** (≈ 8 700 quintales de 46 kg) | Central Café y Cacao | Confirmado |
| Peso regional | 60 % del volumen de café de Puno en 2019 | Tesis UPeU | Confirmado para 2019 |
| Compradores | GEPA, InterAmerican Coffee, Matthew Algie, Cafédirect, Red Fox Coffee Merchants, Sumitomo | Web oficial; Cafédirect (socio en 2025) | Confirmado |
| Destinos | EE. UU., Japón, Canadá, Reino Unido, Alemania | Central Café y Cacao; registros de exportación | Confirmado |
| Certificaciones | Orgánico (IMO Control, USDA NOP, Unión Europea), Fairtrade, SPP | Web oficial | Confirmado (sin fechas) |
| Productos | Café verde arábica: gourmet, orgánico, Fairtrade y especial (83 a 88 puntos SCA). Tostado y molido para el mercado nacional | Web oficial | Confirmado |
| Red de cooperativas | Socia de la **Central Café y Cacao del Perú** (11 cooperativas, sede en Lima). En 2016 era base de CECOVASA; hoy no figura entre sus bases | Central Café y Cacao; web de CECOVASA | Confirmado |
| Contacto | cacsanjuandeloro.org · celular 958 337 794 | Web oficial | Confirmado |

**En una frase:** 1 200 productores de la selva de Puno, café orgánico y de comercio justo que se vende a tostadores de Europa, EE. UU. y Japón, una oficina en Juliaca y la sede productiva a unas 8 horas de distancia.

---

## 2. Cómo trabaja hoy

El proceso sale de la tesis de la UPeU (2023) y de la sección "Procesamiento" de la web oficial. Cada paso indica **dónde** ocurre y **qué información** genera, porque esa información es la que debe viajar por la red.

| N.º | Paso | Dónde | Qué información genera |
|---|---|---|---|
| 1 | Cosecha selectiva manual y beneficio (secado hasta el 12 % de humedad) | Parcelas de los socios | Ubicación de la parcela, socio, variedad |
| 2 | **Acopio**: la cooperativa compra el café pergamino al socio | Centros de acopio en el valle | **Peso, humedad, precio, pago, comprobante** |
| 3 | Traslado al acopio central | Valle | Guías de traslado |
| 4 | **Control de calidad**: análisis físico y cata | Laboratorio de la cooperativa | Puntaje SCA de cada lote |
| 5 | Transporte del valle a Juliaca y de Juliaca a Lima | Carretera | Fletes, guías de remisión |
| 6 | Procesamiento para exportación (por un tercero, Negrisa SAC) | Lima | Lotes y sacos exportables |
| 7 | Venta y exportación | Oficina comercial; puerto del Callao | Contratos, certificados, documentos de aduana |
| 8 | Certificación (auditorías anuales) | Todas las etapas | Registros de trazabilidad y de compras |

**Lectura:** la información **nace en el valle** (pasos 1 a 4) y **se usa en Juliaca y en Lima** (pasos 5 a 8). Hoy no hay pruebas de que viaje de forma digital y segura. Ese es el hueco que cubre la red.

---

## 3. Problemas actuales, con pruebas

Solo se incluyen problemas **con fuente**. **Evidencia** dice qué dato lo demuestra.

| N.º | Problema | Evidencia | Fuente |
|---|---|---|---|
| P1 | **Compras de acopio sin respaldo** | El 30 % de las compras de acopio no tenía comprobante válido ante SUNAT; riesgo "alto" | Tesis UPeU (campaña 2019) |
| P2 | **Costos administrativos muy altos** | La administración era el **53,8 %** del costo de exportar cada quintal; la tesis recomienda "realizar un análisis de los procesos administrativos" | Tesis UPeU |
| P3 | **No conoce bien sus costos** | Según la tesis, sus memorias anuales no tenían información de costos por etapa | Tesis UPeU |
| P4 | **Nueva exigencia europea (EUDR)** | El Reglamento (UE) 2023/1115 exige demostrar que el café no viene de tierras deforestadas, con la **geolocalización de cada parcela**. La cooperativa participó en el taller del MIDAGRI sobre el tema en San Juan del Oro; según el MIDAGRI, la norma se aplica desde 2026 | MIDAGRI (gob.pe); PromPerú (Agraria.pe, 2026) |
| P5 | **Sin conectividad pública confiable en el valle** | La red regional de fibra de Puno no está operativa | PRONATEL; Ruwamux (2026) |
| P6 | **Sede del valle aislada** | De Puno a Sandia hay unas 4 h 20 min; de Sandia a San Juan del Oro, unas 4 h más | Rome2Rio; La República (2020) |
| P7 | **Riesgo climático** | Un desborde de río dañó 238 viviendas en San Juan del Oro | Andina |
| P8 | **Presencia digital descuidada** | La web tiene los enlaces a redes sociales vacíos ("#") y un formulario que pide DNI sin aviso de privacidad visible | Web oficial (revisada el 12/12/2026) |
| P9 | **La propia cooperativa reconoce la carencia** | Entre sus objetivos estratégicos están un "sistema de información y comunicación eficiente" y un "servicio informática acorde a la globalización" | Web oficial, sección "Nosotros" |

> [!tip] El argumento más fuerte para la exposición
> P9 demuestra que **la cooperativa ya quiere** mejorar sus sistemas de información. No le estamos imponiendo nada: **le ofrecemos la red que necesita su propio plan estratégico**, como pidió el docente.

---

## 4. Análisis de necesidades

Cada necesidad sale de uno o varios problemas de la sección 3. **Prioridad**:
- **Crítica:** sin ella, el negocio se detiene o pierde mercado.
- **Alta:** genera pérdidas o riesgos importantes.
- **Media:** mejora la gestión.

### 4.1 Necesidades del negocio

| N.º | La cooperativa necesita… | Viene de | Prioridad |
|---|---|---|---|
| N1 | Registrar **cada compra de acopio** en el momento, con comprobante y pesada | P1, P2 | **Crítica** |
| N2 | Que Juliaca **vea el acopio del día** sin esperar papeles | P2, P3, P6 | Alta |
| N3 | Guardar la **geolocalización y los datos de cada parcela** de los 1 200 socios, y vincularlos con cada lote vendido | P4 | **Crítica** (sin esto pierde el mercado europeo) |
| N4 | Conservar de forma ordenada los **registros para las auditorías** de orgánico, Fairtrade y SPP | P4 | Alta |
| N5 | Comunicarse con **compradores internacionales** (correo, videollamadas, documentos) | Sección 1: clientes en tres continentes | Alta |
| N6 | Conocer sus **costos por etapa** a partir de datos registrados | P2, P3 | Media |
| N7 | Tener una **web y un correo institucional** confiables, que traten bien los datos personales | P8 | Media |

### 4.2 Necesidades de red (lo que la red debe garantizar)

| N.º | La red debe… | Para cumplir | Prioridad |
|---|---|---|---|
| R1 | **Conectar el valle con Juliaca** de forma cifrada | N1, N2, N3 | **Crítica** |
| R2 | Funcionar **aunque se caiga Internet en el valle**: el acopio registra en local y sincroniza después | N1, P5 | **Crítica** |
| R3 | Tener un **enlace de respaldo** en cada sede | P5, P7 | Alta |
| R4 | **Separar** la red administrativa, el acopio, las cámaras, el Wi‑Fi de socios y la gestión | Seguridad de N1, N3, N4 | Alta |
| R5 | Guardar **copias de seguridad** fuera de la sede donde se generan los datos | N3, N4, P7 | Alta |
| R6 | **Administrarse a distancia** desde Juliaca | P6 | Alta |
| R7 | **Avisar** cuando algo falla (monitoreo) | P6 | Alta |
| R8 | Mantener la red encendida en **cortes de luz** | P7 | Alta |
| R9 | Dar **Wi‑Fi aislado** a los socios mientras esperan en el acopio | Atención a los socios | Media |
| R10 | **Cámaras** en el almacén y la balanza | Protección del café acopiado | Media |

### 4.3 Lo que NO necesita (para no sobredimensionar)

Decir lo que **no** se pone también es criterio de diseño, y la rúbrica castiga el sobredimensionamiento.

| No necesita | Por qué |
|---|---|
| Un centro de datos propio ni servidores redundantes | Unas 400 t al año y 1 200 socios caben en un servidor pequeño con copias de seguridad |
| Fibra propia hasta el valle ni radioenlaces de cientos de kilómetros | Su costo no se justifica; un enlace satelital y uno 4G alcanzan |
| Enlaces de 1 Gbps en el valle | El registro de acopio y los formularios consumen poco; 30 a 50 Mbps sobran |
| Telefonía IP ni centralita | Usan celular; no es una necesidad demostrada |
| Wi‑Fi en toda la zona productora | Las parcelas están dispersas: los datos se capturan sin conexión y se sincronizan en el acopio |
| Enrutamiento dinámico (OSPF) | Con dos sedes, las rutas estáticas con respaldo son más simples y suficientes |

---

## 5. Propuestas y mejoras

Las propuestas se ordenan **de lo más urgente a lo complementario**. Cada una indica qué necesidad atiende, para que en la defensa siempre se pueda responder "¿por qué pusieron esto?".

### 5.1 Propuesta principal: la red de dos sedes

Es el objeto del trabajo final; el detalle está en [[TF-03-Diseno-Red|TF-03]]. Aquí solo se muestra **cómo cada parte responde a una necesidad**:

| Elemento de la red | Qué hace | Atiende |
|---|---|---|
| Sede 1 en **Juliaca** (Av. Manuel Núñez Butrón 460): fibra empresarial con **IP pública fija** | Recibe la VPN, aloja el servidor y el monitoreo | R1, R5, R6, R7 |
| Sede 2 en **San Juan del Oro** (Av. Agricultura s/n): **Starlink** como enlace principal y **4G** de respaldo | Conecta el valle aunque no haya fibra | R1, R3, P5 |
| **VPN IPsec iniciada desde el valle** | Atraviesa el CGNAT del enlace satelital y cifra los datos | R1 |
| **VLAN** por función: administración, acopio, cámaras, Wi‑Fi de socios y gestión | Una cámara o un celular de visita no llega a las compras | R4, R9, R10 |
| **ACL** entre VLAN y **exención de NAT** para el tráfico entre sedes | Solo pasa lo necesario; la VPN funciona junto al NAT | R4 |
| **Servidor de acopio local** en el valle que sincroniza con Juliaca | El acopio **nunca se detiene** por falta de Internet | R2 |
| **Copias de seguridad** de los datos del valle en el NAS de Juliaca | Si una inundación daña el valle, los datos están a salvo en Juliaca | R5 |
| **SNMPv3, Syslog y NTP** con un servidor de monitoreo en Juliaca | Avisa antes de que haya que viajar 8 horas | R6, R7 |
| **UPS y regulador** en las dos sedes | La red sigue encendida en un corte de luz | R8 |

### 5.2 Mejoras que la red hace posibles

Estas mejoras **no son equipos de red**: son formas de trabajar que solo se pueden aplicar si existe la red. Sirven para demostrar que la red **aporta valor al negocio**, como pidió el docente.

| N.º | Mejora | Cómo funciona | Atiende | Resultado esperado |
|---|---|---|---|---|
| M1 | **Acopio digital con ticket** | La balanza y una PC registran cada compra (socio, peso, humedad, precio) e imprimen un ticket para el socio | N1, P1 | Bajar el 30 % de compras sin respaldo |
| M2 | **Reporte diario a Juliaca** | Al cerrar el día, el acopio sincroniza con el servidor de Juliaca | N2 | La gerencia decide con datos del mismo día |
| M3 | **Padrón de parcelas georreferenciadas** | Los técnicos de campo toman los puntos GPS en el celular sin conexión y los sincronizan por el Wi‑Fi del acopio | N3, P4 | Cumplir la EUDR y no perder el mercado europeo |
| M4 | **Repositorio de certificaciones** | Una carpeta compartida y respaldada con los registros de cada auditoría | N4 | Auditorías más rápidas y menos riesgo de perder la certificación |
| M5 | **Costos por etapa** | Con los datos de M1 y M2, contabilidad calcula el costo real por quintal | N6, P3 | Atacar el 53,8 % de costo administrativo |
| M6 | **Web y correo institucionales** | Arreglar los enlaces, usar HTTPS y añadir un aviso de privacidad (Ley 29733 de protección de datos personales) | N7, P8 | Mejor imagen ante compradores y cumplimiento legal |

### 5.3 Mejoras de gestión de TI

Son medidas baratas que hacen que la red **siga funcionando** después de instalada.

- **Un responsable de TI**, aunque sea a tiempo parcial, en Juliaca. Es quien recibe las alertas del monitoreo.
- **Inventario y documentación** de la red: el diagrama `.drawio`, las direcciones y las contraseñas guardadas en un gestor seguro.
- **Cuentas personales**, nunca compartidas, para entrar a los equipos. Así Syslog registra quién hizo cada cambio.
- **Capacitación corta** al personal de acopio: qué hacer si se cae Internet (seguir registrando) y a quién avisar.

### 5.4 Fases de implementación

Las fases siguen el calendario de la cosecha: **nada se cambia en plena campaña**.

| Fase | Cuándo | Qué se hace | Por qué en ese orden |
|---|---|---|---|
| 1 | Antes de la próxima cosecha | Red de las dos sedes, VPN, respaldo, UPS, acopio digital (M1, M2) | Atiende las necesidades críticas N1 y R1–R2 |
| 2 | Durante la primera campaña | Monitoreo afinado, copias de seguridad, repositorio de certificaciones (M4) | Se ajusta con el uso real |
| 3 | Entre campañas | Padrón georreferenciado (M3) y costos por etapa (M5) | Necesita datos de una campaña completa |
| 4 | Crecimiento | Conectar otros acopios del valle (Putina Punco, Yanahuaya, Alto Inambari) con el mismo modelo; mejorar la web (M6) | El plan de direcciones ya tiene espacio reservado |

### 5.5 Costo y viabilidad

Los equipos y precios están en la sección 8 de [[TF-02-Propuesta-Empresa|TF-02]]: una inversión de **S/ 15 000 a 35 000** y **S/ 550 a 1 200 al mes** (supuestos).

Con los datos reales de la cooperativa (unos 8 700 quintales exportados al año, a unos US$ 197 por quintal y S/ 3,70 por dólar):
- La cooperativa vende alrededor de **S/ 6,3 millones al año**.
- La inversión máxima es **cerca del 0,5 %** de un año de ventas.
- Si M1 recupera aunque sea **una parte del 30 %** de compras sin respaldo, la red se paga sola.

---

## 6. Cómo usar este análisis en el trabajo final

Cada parte de esta nota alimenta un bloque de la rúbrica:

| Bloque de la rúbrica | Qué se toma de esta nota |
|---|---|
| Contexto y viabilidad | Secciones 1, 3 y 5.5. Usar P1, P4 y P9 como los tres argumentos principales |
| Arquitectura y direccionamiento | Secciones 4.2 y 4.3: qué VLAN hay y qué **no** se pone |
| WAN | R1–R3 y la tabla 5.1: Starlink, 4G, VPN iniciada desde el valle |
| Seguridad | R4, M6 y 5.3 |
| Servicios | El servidor de acopio local, DHCP y DNS por sede, NAT con exención para la VPN |
| Administración y monitoreo | R6, R7 y 5.3 |
| Troubleshooting | P5, P6 y P7 son escenarios reales: "¿qué pasa si se inunda el valle?" o "¿qué pasa si se cae Starlink en plena cosecha?" |

---

## 7. Qué falta confirmar

| Dato | Cómo |
|---|---|
| Que la oficina de Juliaca figure como anexo en SUNAT | Consulta RUC 20114942937 → "Establecimientos anexos" |
| Qué Internet y qué sistemas usan hoy | Llamar al 958 337 794 |
| Cuántas personas trabajan en Juliaca y en el valle | Llamada (si no, usar los supuestos de TF-02) |
| Dónde están sus otros centros de acopio | Llamada o la página "Ubicación" de su web (solo tiene mapas en imagen) |
| Fecha exacta de aplicación de la EUDR para una cooperativa de su tamaño | Web oficial de la Comisión Europea; las fechas se postergaron más de una vez |

Para obtener estos datos con la cooperativa: [[TF-12-Ficha-Entrevista|ficha de entrevista]].

---

## 8. Fuentes

- ★ Web oficial: https://www.cacsanjuandeloro.org/ (secciones Nosotros, Procesamiento, Clientes, Certificaciones, Contáctenos).
- ★ Tesis UPeU (2023), costos de exportación de la campaña de 2019: https://repositorio.upeu.edu.pe/bitstreams/2877a022-6ab3-4f09-b0fd-efc80f9b3dc0/download
- Ficha en la Central Café y Cacao del Perú: https://centralcafeycacao.org.pe/cooperativas-socias/coop_sanjuandeloro/
- Registros de exportación (dirección en Juliaca): https://panjiva.com/Cooperativa-Agraria-Cafetalera/1056800
- Cafédirect, socios productores de 2025: https://www.cafedirect.co.uk/blogs/our-farmer-partners
- RUC (agregadores): https://tramitesperu.com/empresas/coop-agraria-cafetalera-san-juan-del-oro-20114942937/ · https://compuempresa.com/info/coopagraria-cafetalera-san-juan-del-oro-5EAAE8B653D1AD55
- ★ Taller de la EUDR en San Juan del Oro (MIDAGRI): https://www.gob.pe/institucion/midagri/noticias/1288621-midagri-promotes-implementation-of-the-eudr-regulation-with-regional-workshop-in-puno
- Preparación para la EUDR (PromPerú, 2026): https://www.agraria.pe/index.php/noticias/preparan-cadenas-de-cafe-y-cacao-para-cumplir-exigencias-eur-42348
- Conectividad, acceso, clima y precios: ver la sección 10 de [[TF-02-Propuesta-Empresa|TF-02]].
