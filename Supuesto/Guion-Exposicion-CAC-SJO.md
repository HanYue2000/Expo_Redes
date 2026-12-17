---
title: "Guion de la exposición — CAC San Juan del Oro"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, supuesto, exposicion]
created: 2026-12-12
modified: 2026-12-16
node_size: 8
---

# Guion de la exposición — CAC San Juan del Oro

**Relacionadas:** [[Informe-Tecnico-CAC-SJO|Informe técnico]] · [[Registro-Supuestos-CAC-SJO|Registro de supuestos]]

Guion de `Presentacion-CAC-SJO.pptx`: **10 diapositivas en 15 minutos**. Para cada diapositiva indica **quién expone**, **cuánto tiempo**, **el texto para decir** y **la pregunta más probable**, con su respuesta. Las notas del orador de cada diapositiva tienen este mismo texto. La sección 3 es el guion para recorrer el diagrama en draw.io.

**Cómo usarlo:** el texto no se lee en voz alta; se aprende la idea de cada párrafo y se dice con palabras propias. Lo que está en *cursiva y entre paréntesis* indica qué señalar en la diapositiva.

**Regla:** cada uno expone su parte, pero **los tres deben poder responder cualquier pregunta**. La pregunta que el docente hace a todos es **"¿qué escenario usan para levantar el IPsec?"**: la respuesta está en la diapositiva 5.

---

## 1. Reparto y tiempos

| Integrante | Diapositivas | Tiempo |
|---|---|---|
| Aguirre Halanoca Deyvi Gianpool | 1 Empresa · 2 Flujo del negocio · 3 Arquitectura | 5 min |
| Cartagena Quispe Jefferson Omar | 4 Direccionamiento · 5 VPN · 6 Seguridad | 5 min |
| Churata Callata Younel Alvaro | 7 Servicios y energía · 8 Monitoreo · 9 Troubleshooting · 10 Costos | 5 min |

Las diapositivas 1 y 2 suman **3,5 minutos de negocio** antes de hablar de equipos: el docente pide al menos 2.

### Puntos individuales (12 de los 20)

La nota individual tiene cuatro partes: exposición 2, dominio conceptual 3, justificación técnica 3 y **troubleshooting 4**.

**Troubleshooting: es para los tres.** El docente pregunta a cada uno, así que **los tres estudian los 15 escenarios (E1 a E15)** de la página 3 del diagrama, no solo quien expone esa diapositiva. Para cada uno se usan los cinco pasos y la plantilla de la sección 3.

**Dominio y justificación:** los tres deben poder responder cualquier pregunta del guion. Además, cada uno profundiza en las decisiones de su parte:

| Integrante | Justificación técnica: qué defiende a fondo |
|---|---|
| Aguirre Halanoca Deyvi Gianpool | Dos sedes con Starlink y 4G, porque no hay fibra en el valle · un switch por sede, con RSTP sin raíz porque no hay bucle · 2 AP en Juliaca por cobertura |
| Cartagena Quispe Jefferson Omar | IPsec IKEv2 con ESP y no AH · AES-256-GCM, SHA-384 y DH 20 · sin MPLS ni OSPF · una VLAN por área, con máscara justa |
| Churata Callata Younel Alvaro | DHCP solo en los equipos que consumen · sin DNS propio · UPS de 1 000 VA que no respalda el NVR · SNMPv3 y Syslog, sin telemetría · servidor propio y no nube |

---

## 2. Diapositiva por diapositiva

### 1. La empresa y su negocio — Aguirre, 1,5 min

**Texto:**

> Buenos días. Somos Deyvi Aguirre, Jefferson Cartagena y Younel Churata, y les presentamos la red de dos sedes para la Cooperativa Agraria Cafetalera San Juan del Oro.
>
> *(señalar las cifras)* Es una cooperativa real: existe desde 1956 y reúne a 1 200 socios cafetaleros. Exporta unas 400 toneladas de café al año, con certificación orgánica y de comercio justo, y estimamos sus ventas en unos 6,3 millones de soles al año. Detrás de esta red hay un negocio que genera dinero y que puede pagar la compra, la operación y el mantenimiento de la red.
>
> Trabaja en dos lugares. En San Juan del Oro, en la selva de Sandia, compra el café a sus socios: ahí está la planta de acopio. En Juliaca está la oficina central, desde donde paga, lleva la contabilidad, vende y exporta. Entre las dos hay unas 8 horas por carretera, y en el valle no hay fibra óptica.
>
> El problema es real: según una tesis de la UPeU, en la campaña 2019 el 30 % de las compras de acopio no tenía comprobante. Y Europa ahora exige demostrar de qué parcela viene cada lote. Lo que no conocemos de la empresa lo trabajamos como supuestos basados en la investigación del sector, y lo marcamos con (S).

**Pregunta probable:** "¿Es una empresa real? ¿Cómo saben eso?" → Sí: web oficial, Central Café y Cacao, tesis de la UPeU y registros de exportación. Lo no confirmado está marcado como supuesto.

### 2. El flujo del negocio — Aguirre, 2 min

**Texto:**

> Antes de hablar de equipos, veamos cómo trabaja la cooperativa, porque cada parte de la red nace de este flujo. Se lee de izquierda a derecha.
>
> *(paso 1)* Todo empieza en la planta, en cosecha: el socio llega con sus sacos de café y espera su turno. Mientras espera, usa el Wi‑Fi de productores, que solo sale a Internet.
>
> *(paso 2)* Se pesa el café y se mide la humedad, porque de eso depende el precio. La balanza y el medidor van por USB a la laptop de acopio, que tiene un programa local. Así el acopio no se detiene aunque no haya Internet.
>
> *(paso 3)* La caja paga al socio y le entrega el comprobante: la liquidación de compra electrónica, que el programa de acopio envía a SUNAT por Internet. Eso ataca directamente el 30 % de compras sin comprobante. El ticket de la laptop es solo el registro interno.
>
> *(paso 4)* Cada pocos minutos, la laptop sincroniza las compras con el servidor de Juliaca a través de la VPN. Con eso, Administración paga, lleva la contabilidad y conoce la producción del día.
>
> *(paso 5)* Por último, Comercial vende y exporta. Para Europa, los técnicos de campo suben con el celular los puntos GPS de cada parcela, y así se demuestra de dónde viene el café.
>
> *(franja de abajo)* Hay tres apoyos en todo el flujo: las cámaras graban el almacén y la balanza por si hay un reclamo de peso; una sola persona de TI administra todo desde Juliaca; y un UPS mantiene la conexión en los cortes de luz.
>
> La regla del diseño es esta: si un equipo no sirve a uno de estos pasos, no se pone.

**Pregunta probable:** "¿Por qué la balanza no tiene IP?" → Va por USB a la laptop: así el pesaje funciona sin red, y la red solo sincroniza. Si la balanza tuviera Ethernet, iría en la VLAN 30 con IP fija.

### 3. Arquitectura general — Aguirre, 1,5 min

**Texto:**

> *(señalar la nube)* Arriba está Internet. A la izquierda, Juliaca; a la derecha, San Juan del Oro. Las dos sedes siguen el mismo modelo jerárquico: dos capas, con núcleo colapsado.
>
> *(franja naranja)* Núcleo colapsado y perímetro: un router con firewall hace de núcleo y de distribución, porque enruta entre las VLAN y aplica el firewall, y además es el borde con Internet: NAT, DHCP y la VPN. *(franja verde)* Capa de acceso: un solo switch por sede; en Juliaca, de 48 puertos, porque se usan 39. *(franja morada)* Acceso Wi‑Fi y servicios: los AP, el servidor y el grabador. *(abajo)* Los equipos finales. Tres capas, con núcleo y distribución aparte, no se justifican para un switch por sede y unos 45 usuarios.
>
> *(columna derecha)* Cada nivel tiene sus normas: en la WAN, IPsec, IKEv2 y NAT‑T, porque Starlink está detrás de CGNAT; en el núcleo, NAT, DHCP y NTP; en el acceso, 802.1Q, RSTP y PoE+ para los AP; en el Wi‑Fi y los servicios, 802.11ax, SNMPv3 y Syslog. Lo que no tiene función no se usa: ni el segundo switch con LACP, ni el NAS, ni el DNS local, ni OSPF.
>
> *(panel derecho, paso por paso)* Sigamos una compra. Sale de la laptop de acopio, pasa por el switch y el router de la planta, que la cifra, cruza Internet por la VPN, entra por el router de Juliaca, baja al switch y llega al servidor, en la VLAN 40. Si algo falla, la compra se detiene en algún punto de este camino: así razonaremos el troubleshooting.

**Pregunta probable:** "¿Por qué no hay un segundo router o switch por sede?" → Duplicaría el costo. El acopio no depende de la red y hay respaldo 4G, así que se acepta el riesgo. **Otra:** "¿Por qué núcleo colapsado y no tres capas?" → Con un switch por sede no hay switches que agrupar en una capa de distribución, y el router ya enruta entre VLAN y filtra. Tres capas se justifican con varios switches de acceso por edificio.

### 4. Direccionamiento IP — Cartagena, 1,5 min

**Texto:**

> Gracias. Ahora el direccionamiento. Elegimos direcciones que se leen solas: 10, punto, sede, punto, VLAN.
>
> *(recuadro de la derecha)* Juliaca es la sede 1 y San Juan del Oro la sede 2. El tercer número es la VLAN. Por ejemplo, 10.2.30.25 es un equipo de la sede 2, VLAN 30: el acopio de San Juan del Oro. El gateway siempre es el .1; del .2 al .5 están las direcciones fijas, excluidas del DHCP, y desde el .6 reparte el DHCP.
>
> *(tablas)* Las VLAN tienen nombre de función: 10 Administración, 20 Comercial, 30 Café, 40 Servidor, 50 Visitas, 60 el grabador y 99 Gestión. El mismo número significa lo mismo en las dos sedes.
>
> *(nota de la izquierda)* La máscara sigue siendo la justa para cada VLAN. Administración de Juliaca tiene 16 equipos: un /28 da 14 direcciones y no alcanza; un /27 da 30. Si un área crece, se cambia solo su máscara, sin mover a las demás.
>
> Hacia fuera, cada sede es una sola ruta: 10.1.0.0/16 y 10.2.0.0/16. La VLAN nativa de los troncales es la 999, sin equipos, y dejamos el 10.3 para un tercer acopio.

**Pregunta probable:** "¿Cuál es el broadcast de la VLAN 20 de Juliaca?" → 10.1.20.0/28: bloques de 16, así que **10.1.20.15**.

### 5. VPN site-to-site IPsec — Cartagena, 2 min

**Texto:**

> Ahora la pregunta clave: ¿por qué una VPN y cómo se levanta?
>
> *(recuadro "Por qué")* Una VPN no se pone porque sí. Aquí se cumplen tres casos. Primero, un servidor interno: el sistema de acopio está en el servidor de Juliaca, en una red privada que no se publica en Internet. Segundo, administración remota: TI administra los equipos de la planta sin exponer SSH ni SNMP. Tercero, sincronización entre sedes: las compras del día, las parcelas y la caja. Solo ese tráfico, el tráfico interesante de la crypto ACL, entra al túnel; el Wi‑Fi y la navegación salen por Internet en cada sede.
>
> *(tarjetas)* Juliaca tiene fibra con IP fija, por eso recibe la VPN. La planta usa Starlink, detrás de CGNAT: nadie puede llamarla desde Internet. Por eso la VPN siempre la inicia San Juan del Oro.
>
> *(cinco pasos)* Se levanta así. Uno: la planta envía IKE_SA_INIT al puerto UDP 500 de Juliaca. Dos: detectan el CGNAT y pasan a UDP 4500, NAT-T. Tres: fase 1, se autentican con la clave o el certificado y queda la SA IKE. Cuatro: fase 2, se crea la SA ESP en modo túnel para el tráfico interesante. Cinco: un keepalive mantiene abierto el CGNAT y DPD detecta si se cae.
>
> *(abajo)* Se necesita: routers con IKEv2 y NAT-T, los puertos abiertos en Juliaca, los mismos parámetros en las dos puntas —AES-256-GCM, SHA-384 y grupo DH 20— y excluir ese tráfico del NAT. Y Juliaca acepta a la planta como peer dinámico: no conoce su IP, la reconoce por su clave o su certificado.

**Pregunta probable:** "¿Por qué ESP y no AH?" → AH no cifra y no atraviesa NAT; con el CGNAT de Starlink no funcionaría. **Otra:** "¿Cómo sabe Juliaca la IP de la planta?" → No la necesita: la acepta como peer dinámico y la reconoce por su identidad y su clave o certificado. **Otra:** "¿Por qué no MPLS ni OSPF?" → MPLS cuesta mucho más y no llega al valle. Con dos sedes y un solo camino no hay rutas que calcular: bastan rutas estáticas y una flotante por 4G.

### 6. Seguridad de red — Cartagena, 1,5 min

**Texto:**

> La seguridad parte de una idea: cada grupo en su zona, y todo el paso entre zonas cruza el firewall del router.
>
> *(cuatro zonas)* Gestión, la VLAN 99, es la más protegida: solo entra la PC de TI, por SSH. La red interna llega solo al servidor. El video es solo el grabador: las cámaras están en su red interna y no tienen ruta. Y las visitas solo salen a Internet.
>
> *(matriz)* La fila es quién inicia y la columna, el destino. Administración llega al servidor, ve el video y, por la VPN, llega al servidor y al grabador de la otra sede. Comercial solo llega al servidor y a Internet. Café llega al servidor, también desde la planta. Las visitas, solo a Internet. El firewall recuerda las conexiones, así que las respuestas vuelven solas.
>
> *(tres riesgos)* Así cubrimos tres riesgos. Si un productor intenta entrar a la red, la ACL lo bloquea, y además los celulares del Wi‑Fi están aislados entre sí. Si alguien hackea una cámara, no llega a nada. Y si alguien une dos tomas de pared con un cable, BPDU Guard apaga solo ese puerto.

**Pregunta probable:** "¿Dónde aplican la ACL del Wi‑Fi?" → En el router, de entrada en la interfaz de la VLAN 50: lo más cerca del origen, para descartar el tráfico antes de que cruce la red.

### 7. Servicios y energía — Churata, 1,5 min

**Texto:**

> Gracias. Ahora los servicios, y solo los que el negocio usa.
>
> *(DHCP)* El DHCP está en el router de cada sede: ya es el gateway de cada VLAN, y sigue funcionando si cae la VPN. El criterio: reciben DHCP los que consumen, es decir, PC, laptops y celulares. Lo que otros deben encontrar —el servidor, el grabador, las impresoras y los equipos de red— tiene IP fija, excluida del rango del DHCP, así que nunca cambia. Para las impresoras también sirve una reserva: una tabla del DHCP que da siempre la misma IP a cada MAC. Las visitas tienen un préstamo de una hora, porque en cosecha llegan más celulares que direcciones.
>
> *(cámaras)* ¿Cómo llega la cámara al grabador si hay DHCP? No pasa por él: se conecta al puerto PoE del grabador, que le da una IP fija en su red interna. Desde la red solo se ve el grabador, en la VLAN 60.
>
> *(DNS)* No ponemos DNS propio, porque nada interno se usa por nombre. El DHCP entrega el DNS del proveedor y uno público de respaldo.
>
> *(UPS)* Y el UPS: uno de 1 000 VA por sede, interactivo y con regulador, de 350 a 600 soles. No respalda todo, solo lo marcado: la conexión y el servidor, unos 180 vatios, durante 20 a 30 minutos. El grabador no: con sus cámaras suma unos 55 vatios en la planta, y la conexión duraría unos 8 minutos menos. El video no hace falta para comprar ni pagar, y la laptop de acopio tiene su propia batería.

**Pregunta probable:** "El UPS es caro, ¿vale la pena?" → Sería caro respaldar todo, y más con un UPS en línea; por eso el grabador no va. Solo respaldamos unos 180 W: un UPS interactivo de 1 000 VA da 20 a 30 minutos por S/ 350–600 (S). A cambio, la planta sigue conectada y el servidor se apaga sin dañar los datos.

### 8. Administración y monitoreo — Churata, 1 min

**Texto:**

> Una sola persona de TI administra las dos sedes desde Juliaca. Solo la PC de TI, la 10.1.10.5, puede administrar: entra por SSH versión 2 a la VLAN 99, y a la planta llega por la VPN. Telnet está prohibido porque envía la clave sin cifrar.
>
> *(tabla)* Con SNMP versión 3, el servidor pregunta cada pocos minutos el estado de cada equipo; con Syslog, cada equipo avisa cuando pasa algo; y cada router da la hora a su sede con NTP. La telemetría la evaluamos y, para unos 12 equipos, no se justifica.
>
> *(alertas)* El monitoreo usa software libre y avisa en cuatro casos: equipo caído, VPN caída, paso al 4G y UPS en batería. Así TI se entera antes de que llamen, sin viajar 8 horas.

**Pregunta probable:** "¿Diferencia entre SNMP y Syslog?" → Con SNMP el servidor **pregunta** el estado cada pocos minutos; con Syslog el equipo **avisa** cuando pasa algo. Son complementarios. **Otra:** "¿Cómo saben que el UPS de la planta está en batería?" → En Juliaca el UPS avisa al servidor por USB. En la planta no hay servidor, pero el grabador no va al UPS: si deja de responder y el router sigue, es un corte de luz.

### 9. Troubleshooting — expone Churata, 1,5 min (las preguntas son para los tres)

**Texto:**

> El troubleshooting lo razonamos sobre el diagrama. En la página 3 marcamos 15 puntos de falla, de E1 a E15.
>
> *(cinco pasos)* Para cualquiera seguimos cinco pasos: ubicar qué falla y en qué capa; seguir los caminos que pasan por ahí; separar lo que se cae de lo que sigue; detectar; y resolver con lo que el diseño ya prevé.
>
> *(círculo E2)* Por ejemplo, E2: se cae Starlink en la planta, capa física. Se interrumpen Internet y la VPN por menos de un minuto. El router lo detecta con su sonda, el IP SLA, que hace ping a Internet cada pocos segundos; entonces pasa solo al 4G por la ruta flotante, y la planta vuelve a llamar a Juliaca. El Wi‑Fi de productores se corta para no gastar los datos del 4G. El acopio no se detiene, porque la laptop trabaja sola, y Juliaca sigue normal. Lo detectamos con la alerta de paso al 4G, y se resuelve revisando la antena o llamando al proveedor.
>
> Si nos señalan otro punto, usamos la misma secuencia con la tabla de la página 3.

**Pregunta probable:** el docente señala otro punto del diagrama, a cualquiera de los tres. Usar la plantilla de la sección 3 con el escenario de la tabla de la página 3.

### 10. Costos y conclusión — Churata, 1 min

**Texto:**

> Por último, los costos. La inversión está entre 15 y 37 mil soles, y el Internet de las dos sedes, entre 500 y 1 200 soles al mes. Son rangos de referencia, marcados como supuesto, que se confirman con cotizaciones.
>
> Frente a unas ventas de 6,3 millones de soles al año, la inversión máxima es el 0,6 %. Y al quitar lo que no tenía función ahorramos unos 9 mil soles respecto de nuestra primera versión.
>
> Se implementa antes de la próxima cosecha: las dos sedes, la VPN, el respaldo 4G y los UPS. Después, el monitoreo y las copias.
>
> En conclusión: una red del tamaño de la cooperativa. Cada equipo responde a una función del negocio, y el acopio sigue funcionando aunque falle la conexión. Muchas gracias; quedamos atentos a sus preguntas.

**Pregunta probable:** "¿De dónde salen los precios?" → Son rangos de referencia de tiendas peruanas y el precio de lista de Starlink (octubre de 2026). Están marcados como supuesto y se confirman con cotizaciones.

---

## 3. Exponer el diagrama

**Archivo:** `Topologia-CAC-SJO-Iconos.drawio`, abierto en draw.io con zoom al 100–150 %: en la diapositiva las IP no se leen. Hay una página por integrante, en el mismo orden que las diapositivas. Dura unos 5 minutos.

**Colores de las líneas:**
- Naranja: la WAN principal.
- Roja discontinua: la VPN.
- Morada discontinua: el 4G.
- Azul gruesa: el troncal.
- Punteada gris: cámara al NVR.
- Marrón punteada: USB.
- **Etiqueta naranja "UPS":** el equipo está respaldado por el UPS.

### Página 1 — HLD — Aguirre, 2 min

1. **Cómo se lee** *(recorrer las franjas de arriba abajo)*
   > "El diagrama se lee de arriba abajo, por nivel jerárquico: WAN, núcleo colapsado y perímetro, acceso, acceso Wi‑Fi y servicios, y equipos finales. A la izquierda, la sede 1, Juliaca, con el bloque 10.1.0.0/16. A la derecha, la sede 2, San Juan del Oro, con el 10.2.0.0/16. Las dos tienen la misma estructura. En la columna derecha, cada franja tiene sus normas IEEE y RFC, y abajo a la derecha, las que descartamos porque no tienen función."
2. **Internet** *(líneas naranjas y moradas)*
   > "Juliaca sale por fibra de 100 megas con IP fija. San Juan del Oro usa Starlink, con una dirección 100.64: está detrás de CGNAT. Cada sede tiene un 4G de respaldo, que solo se usa si cae el enlace principal."
3. **VPN** *(línea roja)*
   > "Las sedes se unen por una VPN site-to-site IPsec. Solo cruza el tráfico interesante, entre 10.1 y 10.2. La inicia siempre San Juan del Oro, porque detrás de CGNAT nadie puede llamarla."
4. **Núcleo colapsado y acceso** *(router con muro, switch)*
   > "En cada sede, un router con firewall hace la VPN y el NAT, da el DHCP a las VLAN de usuarios y es el gateway .1 de cada VLAN. Baja un troncal 802.1Q a un solo switch. No hay raíz de spanning tree configurada, porque con un switch por sede no hay ningún bucle."
5. **UPS** *(etiquetas naranjas)*
   > "Cada sede tiene un UPS de 1 000 VA. Respalda solo lo marcado con la etiqueta UPS: la antena o la ONT, el router, el switch, que alimenta los AP, el 4G y el servidor. El grabador no."
6. **Juliaca** *(iconos de izquierda a derecha)*
   > "Los AP dan el Wi‑Fi de visitas, VLAN 50. El servidor está en la VLAN 40, con IP fija 10.1.40.2: guarda el acopio, los archivos y el monitoreo. El grabador está en la VLAN 60 y sus 4 cámaras van a sus puertos PoE. Abajo, las PC de cada área, cada una en su VLAN."
7. **San Juan del Oro** *(de izquierda a derecha)*
   > "Los productores y los técnicos de campo usan el Wi‑Fi, en VLAN distintas. Aquí está la balanza: va por USB a la laptop de acopio, que registra la compra aunque no haya red y luego sincroniza con el servidor. Las 8 cámaras del almacén y la balanza van al grabador."
8. **Tabla de abajo**
   > "Esta tabla responde para qué sirve cada parte: cada función del negocio con el elemento de la red que la resuelve."

### Página 2 — LLD — Cartagena, 1,5 min

1. **Puertos** *(etiquetas azules)*
   > "Es el mismo diagrama con los puertos. En el router, Gi0/0 va a Internet, Gi0/1 es el troncal y Gi0/2 va al 4G. En el switch de Juliaca, los puertos van por rango: 6 a 21 Administración, 22 a 30 Comercial, 31 a 39 Calidad, y del 40 al 48 apagados."
2. **Direcciones** *(tablas de VLAN)*
   > "La regla es 10.SEDE.VLAN.x. Cada VLAN tiene la máscara justa, su rango de DHCP desde el .6 y su porcentaje de uso. La 40, la 60 y la 99 no tienen DHCP: todo ahí es fijo."
3. **Rutas y políticas** *(tabla de rutas y matriz)*
   > "Cada router tiene la ruta por defecto principal y la flotante por 4G; una sonda IP SLA decide cuándo cambiar. El tráfico hacia la otra sede lo captura la crypto ACL y va cifrado. En la matriz, la fila es quién inicia: verde se permite, rojo se bloquea."
4. **VPN, DHCP y UPS** *(recuadros de color)*
   > "En el recuadro rojo están los tres casos que justifican la VPN, lo que se necesita y los cinco pasos para levantarla. El azul explica el criterio del DHCP, y el naranja, qué respalda el UPS y cómo se calculó."

### Página 3 — Troubleshooting — expone Churata, 1,5 min (las preguntas son para los tres)

1. **Método** *(círculos rojos)*
   > "Cada círculo rojo es un punto de falla, puesto en el sitio exacto. Para todos usamos los mismos cinco pasos: ubicar, seguir los caminos, separar lo que se cae de lo que sigue, detectar y resolver."
2. **E2, completo** *(círculo E2)*
   > "Falla Starlink, en San Juan del Oro, capa física. Se interrumpen Internet y la VPN por menos de un minuto: la sonda IP SLA deja de responder, el router pasa al 4G y la planta vuelve a llamar. Sigue el acopio, porque la laptop trabaja sola, y sigue Juliaca. Lo detectamos con la alerta de paso al 4G."
3. **E1, el límite conocido** *(círculo E1)*
   > "Si se corta la fibra de Juliaca, Juliaca sale por 4G, pero el 4G también está detrás de CGNAT: ninguna sede puede recibir la VPN. Es un riesgo aceptado, porque el acopio sigue y sincroniza cuando vuelve la fibra."
4. **E13, el corte de luz** *(círculo E13)*
   > "Si se va la luz en la planta, el video se corta al instante, porque el grabador no va al UPS. Justamente así lo detectamos: el grabador deja de responder y el router sigue. El UPS mantiene la conexión de 20 a 30 minutos; después se cae, pero el acopio sigue en la laptop con su batería."

**Si el docente señala otro punto**, usar esta plantilla:

> "Falla ___, en ___, capa ___. Se interrumpe ___. Sigue funcionando ___. Lo detectamos con ___. El diseño lo cubre con ___."

### Preguntas probables sobre el diagrama

| Pregunta | Respuesta |
|---|---|
| "¿Qué escenario usan para levantar el IPsec?" | "Una VPN site-to-site por tres casos: un servidor interno en Juliaca que no se publica, la administración remota de la planta y la sincronización de las compras entre sedes." |
| "Si hay DHCP, ¿cómo llega la cámara al grabador?" | "La cámara no usa el DHCP del router: va al PoE del grabador, que le da una IP fija de su red interna. El grabador tiene IP fija en la VLAN 60, excluida del DHCP." |
| "¿Para qué un DNS?" | "No ponemos uno propio: nada interno se usa por nombre. El DHCP entrega el DNS del proveedor y uno público de respaldo." |
| "¿Dónde está el bucle para la raíz de spanning tree?" | "No hay: un switch por sede. Por eso no configuramos raíz; solo BPDU Guard contra un cable mal conectado." |
| "¿Qué respalda el UPS?" | "Solo lo marcado: conexión y servidor, unos 180 W. El grabador no." |
| "Si el cable a la antena sigue conectado, ¿cómo sabe el router que se cayó Starlink?" | "Por la sonda IP SLA: cada pocos segundos hace ping a una IP de Internet. Si no responde, el router quita la ruta principal y entra la flotante del 4G." |
| "¿Por qué IP fija y no reserva por MAC?" | "Las dos evitan que cambie la dirección. La reserva sirve para las impresoras; al servidor, al grabador y a los equipos de red les ponemos la IP en el propio equipo para que no dependan del DHCP." |
| "¿Por qué dos AP en Juliaca si el Wi‑Fi es solo para visitas?" | "Por cobertura: la recepción y la sala de reuniones son ambientes separados (S)." |
| "¿Cómo cortan el Wi‑Fi de productores cuando la planta pasa al 4G?" | "Con la misma sonda IP SLA: un script del router (EEM) apaga la subinterfaz de la VLAN 50 mientras se usa el 4G y la enciende al volver Starlink. Una ACL de salida en el 4G no serviría, porque el NAT se aplica antes." |
| "¿Cómo detectan que el grabador se cayó?" | "El servidor lo consulta por SNMP: en la matriz, Servidor → NVR está permitido, también el de la planta por la VPN." |
| "Si las cámaras no pueden ir a Administración, ¿cómo responde el grabador?" | "El firewall recuerda las conexiones. La matriz dice quién puede iniciar; las respuestas vuelven solas." |
| "¿Qué normas rigen en este nivel?" *(señala una franja)* | "WAN: IPsec, ESP, IKEv2 y NAT‑T, más el CGNAT de Starlink (RFC 6598). Núcleo: NAT RFC 3022, DHCP RFC 2131 y NTP RFC 5905. Acceso: 802.1Q, RSTP 802.1w y PoE+ 802.3at para los AP. Wi‑Fi y servicios: 802.11ax, SNMPv3 y Syslog. Equipos finales: 802.3ab y PoE 802.3af de las cámaras." |
| "¿RSTP es 802.1w o 802.1D?" | "RSTP nació como 802.1w y luego quedó dentro de 802.1D-2004 y hoy de 802.1Q. Lo dejamos activo sin raíz configurada, solo contra un bucle por error." |
| "¿Por qué no usan 802.1X?" | "Exige un servidor RADIUS y configurar cada equipo. Para unos 45 usuarios conocidos bastan los puertos libres apagados y una VLAN fija por puerto." |
| "¿Dónde van físicamente los equipos?" | "En un gabinete de pared con llave junto al UPS, en la oficina de cada sede. Fuera quedan las antenas, con puesta a tierra por las tormentas de la selva, y los AP, que se alimentan por PoE. Cableado Cat 6, tramos de hasta 90 m (S)." |

---

## 4. Antes de entregar (miércoles 16, sin esperar a las 23:50)

- [ ] Abrir `Topologia-CAC-SJO-Iconos.drawio` en draw.io y revisar las tres páginas. **Aguirre**
- [ ] Abrir `Presentacion-CAC-SJO.pptx` y comprobar que se ven el diagrama y las notas del orador. **Cartagena**
- [ ] Si se hizo la entrevista, actualizar los supuestos confirmados (ver el registro). **Churata**
- [ ] Subir el `.drawio` y el `.pptx` al aula virtual. **Aguirre** sube; **Cartagena** comprueba que se descargan bien.
- [ ] **Los tres** repasan las preguntas nuevas: sonda IP SLA, script EEM del Wi‑Fi, 2 AP, peer dinámico, reserva MAC, UPS en batería y NVR caído.
- [ ] Practicar troubleshooting: uno señala un escenario E al azar y otro responde; rotar hasta que **cada uno** domine los 15.
- [ ] Ensayo cronometrado: 15 minutos como máximo. **Los tres**.
