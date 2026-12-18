---
title: "Preguntas de la defensa y sus respuestas"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, defensa, preguntas]
created: 2026-12-16
modified: 2026-12-18
node_size: 8
---

# Preguntas de la defensa y sus respuestas

**Relacionadas:** [[Negocio-CAC-SJO|Negocio]] · [[Problematica-CAC-SJO|Problemática]] · [[Beneficios-CAC-SJO|Beneficios]] · [[Vocabulario-Protocolos|Vocabulario de protocolos]]

Todas las preguntas probables, cada una con su respuesta lista para decir en voz alta. **El docente puede preguntar cualquiera a cualquiera de los tres**: la columna "Tema de" solo indica quién expone esa diapositiva y debe saberla más a fondo. Las respuestas siguen la regla de la rúbrica: decir **qué** se hizo, **por qué** y **por qué no** la alternativa. Lo marcado con **(S)** es un supuesto.

---

## 1. La pregunta que el docente hará a los tres: el escenario del IPsec

**"¿En qué escenario levantan el IPsec?"** (video del docente, minuto 02:08)

**Respuesta corta (30 segundos):**

> "El escenario es la planta de acopio de San Juan del Oro enviando las compras de café al servidor de Juliaca, donde se paga a los socios. Como solo hay Internet entre las sedes, levantamos un túnel IPsec cifrado entre los dos routers. Lo inicia la planta, porque Starlink no le da IP pública, y llama a la IP fija de Juliaca. Por ese túnel van las compras, la administración remota y las parcelas para Europa."

**Contado como una historia:**

1. Un socio llega a la planta de San Juan del Oro con su café.
2. El encargado lo pesa, le mide la humedad y registra la compra en la laptop de acopio.
3. La compra tiene que llegar a **Juliaca**, donde se paga al socio y se lleva la contabilidad. El servidor con el sistema está allá, a 8 horas por carretera.
4. Entre las dos sedes solo hay **Internet**, que es una red pública: los datos de las compras y de los socios no pueden viajar al aire.
5. Por eso se crea un **túnel cifrado (IPsec)** entre el router de la planta y el de Juliaca. Por él, las dos sedes trabajan como una sola red privada.
6. **La planta siempre llama.** Juliaca tiene IP fija, que es como tener una dirección conocida. La planta usa Starlink, que no le da IP propia (CGNAT): nadie puede llamarla, pero ella sí puede llamar.

**Comparación para recordarlo:** es como un **camión blindado** entre la planta y la oficina. La carretera es Internet: pública, la usa cualquiera. El camión blindado es el IPsec: lo que va adentro nadie lo ve ni lo cambia. Y como la planta no tiene dirección, el camión siempre sale de la planta hacia Juliaca, que sí tiene dirección fija.

**Los tres casos del curso que justifican la VPN:**

| Caso | En la cooperativa |
|---|---|
| Servidor interno en la sede principal | El sistema de acopio está en JUL-SRV-01 (`10.1.40.2`), que no se publica en Internet |
| Administración remota | TI revisa los equipos de la planta desde Juliaca sin viajar 8 horas y sin exponer SSH ni SNMP a Internet |
| Sincronización entre sedes | Compras del día, parcelas con GPS para la EUDR y el video de la balanza si hay un reclamo |

**Lo que no va por el túnel:** navegar, el correo y el Wi‑Fi de los socios salen directo a Internet en cada sede (*split tunnel*).

---

## 2. Negocio y contexto (Aguirre: diapositivas 1 y 2)

| Pregunta | Respuesta |
|---|---|
| "¿Es una empresa real? ¿Cómo lo saben?" | "Sí. Lo confirman su web oficial, la Central Café y Cacao, la tesis de la UPeU y los registros de exportación. Lo que no está confirmado lo marcamos como supuesto." |
| "¿Qué hace la empresa y cómo gana dinero?" | "Compra el café de sus 1 200 socios en la planta de San Juan del Oro, controla su calidad y lo exporta desde Juliaca como café orgánico y de comercio justo. Vende unas 400 toneladas al año, unos 6,3 millones de soles." |
| "¿Cuál es su core business?" | "El acopio: comprar el café al socio. Por eso no depende de la red: la laptop registra la compra aunque no haya Internet y sincroniza después." |
| "¿Qué problemas tiene, y cómo lo saben?" | "El 30 % de las compras no tenía comprobante, y la administración era el 53,8 % del costo de exportar, según la tesis de la UPeU. Además, la norma europea EUDR le exige la ubicación de cada parcela. Y la propia cooperativa tiene como objetivo un sistema de información eficiente." |
| "¿Qué beneficio le da la red al negocio, y cuánto?" | "Cuesta, en el peor caso, unos 26 600 soles al año: el 0,4 % de las ventas. No se justifica por lo que ahorra, sino por el riesgo que evita. Lo que está en juego son los certificados: el premio Fairtrade (US$ 0,20 por libra) y el diferencial orgánico (US$ 0,40) suman US$ 0,60 por libra, unos 2 millones de soles al año sobre 400 toneladas. Aunque solo la cuarta parte se venda así, son unos 490 mil soles, 18 veces el costo de la red. Esos premios dependen de los registros de compras y de las parcelas, que la red lleva a Juliaca y respalda." |
| "¿Entonces la red les hace ganar 1,3 millones?" | "No. Los 1,3 millones son las compras que hoy no tienen comprobante (30 % de unos 4,4 millones, si el café comprado es el 70 % de las ventas (S)). Es el monto que queda documentado, no una ganancia. El beneficio es evitar reparos tributarios y perder los certificados." |
| "¿Esas ventas no son muy bajas?" | "Son conservadoras: usan el precio de 2019, US$ 197 por quintal. Coincide con el precio mínimo Fairtrade orgánico de entonces (US$ 1,90 por libra), y desde entonces el arábica subió mucho (en 2025 pasó de US$ 4 por libra). Con precios actuales la red pesa todavía menos." |
| "¿La red da otro beneficio de negocio?" | "Sí: Comercial sabe cada día cuánto café hay y de qué calidad. Así cierra contratos de exportación sin vender más café del que tiene." |
| "¿Y el programa de acopio? ¿Está en el presupuesto?" | "No: la red solo transporta los datos. El programa (registra la compra, emite la liquidación de compra electrónica y sincroniza con el servidor) es una partida aparte, comprada o desarrollada. Si la cooperativa ya tiene uno, se instala en la laptop y sincroniza por la VPN (S11)." |
| "¿El ticket es el comprobante?" | "No. El ticket es el registro interno. El comprobante ante SUNAT, para comprar a productores sin RUC, es la liquidación de compra electrónica, y se envía a SUNAT por Internet: otra razón por la que la planta necesita conexión." |
| "¿Qué gana el socio?" | "Un ticket con el peso y la humedad tomados de la balanza, no escritos a mano; el pesaje grabado en video; Wi‑Fi mientras espera; y un pago más rápido. En una cooperativa la asamblea de socios aprueba el gasto, y esa transparencia es lo que la convence." |
| "¿Quién toma los puntos GPS de las parcelas?" | "Los inspectores internos que ya exige la certificación orgánica visitan cada parcela una vez al año: ahí se toma el punto. Para parcelas de hasta 4 ha la EUDR acepta un punto, no un polígono. El dato es pequeño: lo difícil es tomarlo en el campo, no transmitirlo." |
| "¿Cuál es el mayor riesgo de seguridad?" | "No es el salto de VLAN: es el ransomware y el fraude por correo, por ejemplo un correo falso que cambia la cuenta donde el comprador paga un contrato. Por eso: correo con verificación en dos pasos y copias que el ransomware no alcance." |
| "¿Las copias alcanzan?" | "Hoy son disco espejo y una copia semanal externa. El espejo no es una copia: un ransomware cifra los dos discos. Lo mejoraríamos con una copia diaria automática fuera de la oficina, desde el primer día, y la externa desconectada." |
| "¿31 PCs en Juliaca, 9 en un laboratorio de catación?" | "Es un supuesto (S6). Si son menos, se compra un switch de 24 puertos y cambian las máscaras; el diseño no cambia." |
| "¿Y una laptop del personal en la sala de reuniones?" | "En Juliaca solo hay Wi‑Fi de visitas, que no llega al servidor. Se agrega una red Wi‑Fi del personal hacia las VLAN 10 y 20, sin comprar equipos." |
| "¿Y si roban el almacén durante un apagón?" | "El NVR no tiene UPS: el video no evita el robo y el UPS es caro para media hora. Si el café guardado lo amerita, un UPS pequeño solo para el NVR (unos 55 W) cuesta poco." |
| "¿Cuándo se instala?" | "Antes de la cosecha, que cae en época de lluvias. Por eso todo se configura y prueba en Juliaca, VPN incluida, y se lleva listo en un solo viaje. Las primeras semanas, el acopio digital va en paralelo con el papel." |
| "¿Por qué la balanza no tiene IP?" | "Va por USB a la laptop: así el pesaje funciona sin red, y la red solo sincroniza. Si la balanza tuviera Ethernet, iría en la VLAN 30 con IP fija." |
| "¿Starlink y el servidor ya los tenía la cooperativa?" | "No, son parte de nuestra propuesta y están en el presupuesto. Suponemos que hoy solo tienen el módem del operador y registran el acopio en papel o Excel (S10 y S11). Starlink porque en el valle no hay fibra; el servidor para guardar las compras, las parcelas y el monitoreo. Si ya tuvieran Internet o un sistema en la nube, se aprovecha y se ajusta el costo." |
| "¿Es viable siempre un servidor propio?" | "No siempre: conviene cuando hay quién lo mantenga, un lugar seguro y funciones locales que lo justifiquen. Aquí se cumple: un equipo guarda el acopio, las parcelas y los archivos y además hace el monitoreo; se paga una vez y los datos de los socios quedan en la cooperativa. Tiene disco espejo, copia externa fuera de la oficina y UPS; si se cae, la planta sigue comprando en la laptop. Si ya usaran la nube, se reduce a archivos y monitoreo." |
| "¿Por qué no fibra en el valle?" | "No existe: la red regional de fibra de PRONATEL en Puno no está operativa. Por eso la planta usa Starlink, con 4G de respaldo." |

---

## 3. Arquitectura y direccionamiento (Aguirre: 3 · Cartagena: 4)

| Pregunta | Respuesta |
|---|---|
| "¿Qué modelo jerárquico usan?" | "Dos capas con núcleo colapsado: el router-firewall hace de núcleo y distribución, y el switch es la capa de acceso. Es el mismo modelo en las dos sedes." |
| "¿Por qué núcleo colapsado y no tres capas?" | "Con un switch por sede no hay switches de acceso que agrupar en una capa de distribución, y el router ya enruta entre VLAN y filtra. Tres capas se justifican con varios switches por edificio." |
| "¿Qué normas rigen en este nivel?" *(señala una franja)* | "WAN: IPsec, ESP, IKEv2 y NAT‑T, más el CGNAT de Starlink (RFC 6598). Núcleo: NAT RFC 3022, DHCP RFC 2131 y NTP RFC 5905. Acceso: 802.1Q, RSTP 802.1w y PoE+ 802.3at para los AP. Wi‑Fi y servicios: 802.11ax, SNMPv3 y Syslog. Equipos finales: 802.3ab y PoE 802.3af de las cámaras." |
| "¿Por qué no hay un segundo router o switch por sede?" | "Duplicaría el costo. El acopio no depende de la red y hay respaldo 4G, así que aceptamos ese riesgo." |
| "¿Cómo se leen sus direcciones?" | "`10.SEDE.VLAN.x`: Juliaca es la sede 1 y la planta la 2, y el tercer número es la VLAN. `10.2.30.25` es la planta, VLAN 30. El gateway siempre es la `.1`." |
| "¿Cuál es el broadcast de la VLAN 20 de Juliaca?" | "Es `10.1.20.0/28`, que va en bloques de 16: el broadcast es `10.1.20.15`." |
| "¿Por qué un /27 en Administración de Juliaca?" | "Necesita 16 direcciones. Un /28 da 14 útiles, no alcanza; un /27 da 30." |
| "¿Cuántos puertos usa el switch de Juliaca?" | "39 de 48: 31 PCs, 3 impresoras, 2 AP, el servidor, el NVR y el enlace al router. Los 9 libres quedan apagados." |
| "¿No son demasiados equipos para un solo switch en Juliaca?" | "No. Usamos 39 de 48 puertos y queda un 23 % para crecer. Un switch gigabit aguanta todos sus puertos a la vez; el límite real es Internet, de 100 Mbps, y el troncal de 1 Gb/s al router sobra para unos 30 usuarios. El riesgo de un solo switch lo aceptamos con la configuración respaldada y un equipo de reemplazo." |
| "¿Cuándo pondrían un segundo switch?" | "Si se necesitan más de 48 puertos, si hay equipos a más de 100 m o en otro piso, o si la cooperativa exige que la red no se caiga nunca: ahí irían dos switches apilados." |
| "¿Por qué dos AP en Juliaca si el Wi‑Fi es solo para visitas?" | "Por cobertura: la recepción y la sala de reuniones son ambientes separados (S), y un solo AP no los cubre bien a través de los muros. Si fuera un solo ambiente, bastaría uno." |
| "¿Por qué en el diagrama hay un solo AP por sede?" | "Un ícono representa a cada grupo de equipos iguales, igual que las PC con «×14». La etiqueta dice AP‑01 y 02, y el LLD muestra sus dos puertos, Gi1/0/2 y Gi1/0/3, y sus IP de gestión .3 y .4." |
| "¿Visitantes y socios no pueden usar un solo AP con VLAN?" | "Sí, y ya lo hacen: comparten el SSID CAC‑Visitas en la VLAN 50, porque los dos solo necesitan Internet. Un AP puede transmitir varios SSID, cada uno en su VLAN, como en la planta: CAC‑Campo va a la VLAN 30 y CAC‑Productores a la 50. Las VLAN separan a los grupos; los AP dan cobertura." |
| "¿Para qué Wi‑Fi de visitas si no hay visitantes siempre?" | "En la planta los AP son de trabajo: los técnicos usan CAC‑Campo para subir las parcelas, y el Wi‑Fi de productores va en el mismo equipo para la cosecha. En Juliaca es para socios en asambleas y compradores en reuniones (S9); no es diario, pero evita que alguien preste la clave de la red interna. Si no se quisiera, basta un AP, o se agrega un SSID del personal en el mismo equipo." |
| "¿Dónde está el bucle para la raíz de spanning tree?" | "No hay: un switch por sede. Por eso no configuramos raíz; solo BPDU Guard contra un cable mal conectado." |
| "Si no hay bucle, ¿para qué dejan STP activo?" | "Por error humano: si alguien une dos tomas de pared con un cable o conecta un switch doméstico, se formaría un bucle. RSTP viene activo de fábrica, no cuesta nada, y BPDU Guard apaga ese puerto antes de que se caiga la red (E9)." |
| "¿Qué pasaría si apagaran STP?" | "Un cable mal conectado provocaría una tormenta de broadcast: las tramas darían vueltas sin fin y tumbarían toda la sede en segundos." |
| "¿Cuándo sí configurarían la raíz?" | "Con dos o más switches unidos por enlaces redundantes, por ejemplo dos switches en Juliaca con dos cables entre ellos. Ahí se elige como raíz el switch central, para que el camino bloqueado sea el de reserva. Con un switch por sede, ese switch ya es raíz de sí mismo." |
| "¿Para qué sirven PortFast y BPDU Guard?" | "PortFast hace que la PC empiece a trabajar al instante, sin esperar a STP. BPDU Guard apaga el puerto de una PC si por él llega un mensaje de switch, que solo aparece si hay otro switch o un bucle." |
| "¿RSTP es 802.1w o 802.1D?" | "Nació como 802.1w, luego quedó dentro de 802.1D-2004 y hoy está en 802.1Q. Lo dejamos activo, sin raíz configurada, solo contra un bucle por error." |
| "¿Por qué la VLAN nativa es la 999?" | "Para que no tenga equipos. La nativa viaja sin etiqueta, y dejarla vacía evita el salto de VLAN." |
| "¿Dónde van físicamente los equipos?" | "En un gabinete de pared con llave junto al UPS, en la oficina de cada sede. Fuera quedan las antenas, con puesta a tierra por las tormentas de la selva, y los AP, que se alimentan por PoE. Cableado Cat 6, tramos de hasta 90 m (S)." |

---

## 4. WAN y VPN (Cartagena: diapositiva 5)

| Pregunta | Respuesta |
|---|---|
| "¿Por qué la VPN la inicia la planta?" | "Starlink la deja detrás de CGNAT, sin IP pública: desde Internet nadie puede llamarla. Juliaca sí tiene IP fija, así que la planta llama y Juliaca contesta." |
| "¿Cómo sabe Juliaca la IP de la planta?" | "No la necesita: la acepta como peer dinámico y la reconoce por su identidad y su clave o certificado." |
| "¿Cómo se levanta la VPN?" | "La planta envía IKE_SA_INIT al UDP 500 de Juliaca. Detectan el CGNAT y pasan al UDP 4500, NAT‑T. En la fase 1 se autentican y queda la SA IKE. En la fase 2 se crea la SA ESP para el tráfico interesante. Y un keepalive mantiene abierto el CGNAT; si cae la otra punta, DPD lo detecta y la planta vuelve a llamar." |
| "¿Por qué ESP y no AH?" | "AH no cifra y no atraviesa NAT; con el CGNAT de Starlink no funcionaría." |
| "¿Qué tráfico va por la VPN?" | "Solo el interesante: `10.1.0.0/16 ↔ 10.2.0.0/16`. Lo demás sale directo a Internet en cada sede." |
| "Si no es seguro que haya 4G en San Juan del Oro, ¿por qué lo pusieron?" | "Es un supuesto (S2) que se verifica con «Checa tu señal» de OSIPTEL antes de comprar. Lo incluimos porque es el único respaldo posible en el valle, donde no hay un segundo proveedor fijo, y cuesta poco. Si no hay señal, se quita el router 4G sin cambiar nada más: el acopio sigue sin conexión con la app local y se acepta el riesgo." |
| "¿Qué operadora usarían en la planta?" | "Probaríamos primero Claro y después Movistar. En los datos abiertos de OSIPTEL de marzo de 2023, son las únicas dos que declaran cobertura en el distrito: Claro declara 4G en el centro poblado de Yanamayo, y Movistar declara solo 2G en la capital, aunque registra dos estaciones 4G. Bitel y Entel no declaran nada ahí. Como el dato es de 2023, se confirma con «Checa tu señal» y una prueba con chip en la planta antes de comprar (S2). El router 4G sería liberado, para poder cambiar de operadora." |
| "¿Y qué operadora usarían de respaldo en Juliaca?" | "Ahí las cuatro declaran 4G, según los mismos datos de OSIPTEL. Elegiríamos una distinta de la que da la fibra, para que una falla del mismo proveedor no tumbe los dos enlaces." |
| "¿Por qué no MPLS?" | "Cuesta mucho más y no llega al valle." |
| "¿Por qué no OSPF?" | "Con dos sedes y un solo camino no hay rutas que calcular: bastan rutas estáticas y una flotante por 4G. Se justificaría con 4 o más sedes y caminos redundantes." |
| "¿Hay tres rutas entre las sedes: Starlink, el 4G y la VPN?" | "No. La VPN no es una ruta aparte: es un túnel que viaja por encima del enlace que esté activo. Cada sede tiene un enlace principal (fibra o Starlink) y un respaldo 4G." |
| "Si el cable a la antena sigue conectado, ¿cómo sabe el router que se cayó Starlink?" | "Por la sonda IP SLA: cada pocos segundos hace ping a una IP de Internet. Si no responde, el router quita la ruta principal y entra la flotante del 4G." |
| "¿Qué pasa con la VPN si cae la fibra de Juliaca?" | "Juliaca sale por 4G, pero queda detrás de CGNAT y pierde la IP fija, así que la VPN no vuelve hasta que regrese la fibra. Es un riesgo aceptado: la planta sigue comprando y sincroniza después." |
| "¿Cómo calcularon la velocidad de Internet?" | "Usuarios por 50 % conectados a la vez por 1,5 Mbps, más videollamadas, Wi‑Fi de visitas y tráfico entre sedes, con un 50 % de margen. Juliaca necesita unos 75 Mbps y contrata 100; la planta necesita unos 26 y Starlink los cubre." |
| "¿Por qué no un enlace más grande?" | "31 usuarios no gastan ni 200 megas. Pagar más no le da nada al negocio; si crece, se sube el plan sin cambiar equipos." |
| "¿Qué diferencia hay entre Mbps y MB/s?" | "Mbps son megabits por segundo, que es como venden los proveedores. Un byte son 8 bits: 100 Mbps son unos 12,5 megabytes por segundo." |
| "¿La VPN necesita mucho ancho de banda?" | "No: solo lleva las compras, las parcelas y el monitoreo, unos pocos megabytes al día." |

---

## 5. Seguridad (Cartagena: diapositiva 6)

| Pregunta | Respuesta |
|---|---|
| "¿Cómo separan la red?" | "Por zonas: gestión (VLAN 99) solo para la PC de TI; la red interna, que solo llega al servidor; el video, que es solo el grabador; y las visitas, que solo salen a Internet. Todo paso entre zonas cruza el firewall del router." |
| "¿Dónde aplican la ACL del Wi‑Fi?" | "En el router, de entrada en la interfaz de la VLAN 50: lo más cerca del origen, para descartar el tráfico antes de que cruce la red." |
| "Si las cámaras no pueden ir a Administración, ¿cómo responde el grabador?" | "El firewall recuerda las conexiones. La matriz dice quién puede iniciar; las respuestas vuelven solas." |
| "¿Qué pasa si hackean una cámara?" | "Las cámaras están en la red interna del grabador, sin ruta hacia la cooperativa ni hacia Internet." |
| "¿Por qué no usan 802.1X?" | "Exige un servidor RADIUS y configurar cada equipo. Para unos 45 usuarios conocidos bastan los puertos libres apagados y una VLAN fija por puerto." |
| "¿Dónde está el firewall y cómo funciona?" | "En el router de cada sede, que es el gateway de todas las VLAN: todo paso entre áreas lo cruza. Es con estado: la matriz dice quién puede iniciar y las respuestas vuelven solas; lo demás se bloquea. No usamos un firewall dedicado porque con unos 45 usuarios el router basta." |
| "¿Qué norma usa el firewall?" | "El firewall no es un protocolo, es una función del router, así que no tiene una norma propia como 802.1Q o IPsec; solo hay guías, como el RFC 2979, que es informativo. Filtra según las normas de lo que pasa por él: IP, TCP y UDP con sus puertos, NAT RFC 3022 e IPsec RFC 4301. Seguimos las buenas prácticas de NIST SP 800‑41: denegar por defecto, segmentar por zonas y filtrar cerca del origen." |
| "¿Por qué SSH y no Telnet?" | "SSH cifra la sesión; Telnet envía la clave en claro. Y solo se entra desde la PC de TI, por la VLAN 99." |

---

## 6. Servicios y energía (Churata: diapositiva 7)

| Pregunta | Respuesta |
|---|---|
| "¿Dónde está el DHCP y quién lo usa?" | "En el router de cada sede, que ya es el gateway de cada VLAN; sigue funcionando si cae la VPN. Lo usan los que consumen: PCs, laptops y celulares. Lo que otros deben encontrar tiene IP fija, fuera del rango." |
| "Si hay DHCP, ¿cómo llega la cámara al grabador?" | "La cámara no usa el DHCP del router: va al PoE del grabador, que le da una IP fija de su red interna. El grabador tiene IP fija en la VLAN 60, excluida del DHCP." |
| "¿Por qué IP fija y no reserva por MAC?" | "Las dos evitan que cambie la dirección. La reserva sirve para las impresoras; al servidor, al grabador y a los equipos de red les ponemos la IP en el propio equipo para que no dependan del DHCP." |
| "¿El DNS es necesario?" | "El servicio sí: sin DNS no abren las páginas ni llega el correo. Lo que no ponemos es un servidor propio: el DHCP entrega el DNS del proveedor y uno público de respaldo, y nada interno se usa por nombre. Se justificaría con un dominio de Windows o con sistemas internos que se usen por nombre." |
| "¿Qué es el CGNAT y les afecta?" | "Es el NAT del proveedor: comparte una IP pública entre muchos clientes. Sí nos afecta: la planta no puede recibir conexiones, por eso la VPN la inicia ella." |
| "¿Cómo cortan el Wi‑Fi de productores cuando la planta pasa al 4G?" | "Con la misma sonda IP SLA: un script del router (EEM) apaga la subinterfaz de la VLAN 50 mientras se usa el 4G y la enciende al volver Starlink. Una ACL de salida en el 4G no serviría, porque el NAT se aplica antes." |
| "¿Qué respalda el UPS?" | "Solo lo marcado en el diagrama: la conexión y el servidor, unos 180 W, de 20 a 30 minutos. El grabador no." |
| "El UPS es caro, ¿vale la pena?" | "Sería caro respaldar todo. Usamos un solo UPS interactivo de 1 000 VA por sede, de 350 a 600 soles (S), del 3 al 5 % de la inversión. A cambio, la planta sigue conectada y el servidor se apaga sin dañar los datos." |
| "¿Cómo dimensionaron el UPS?" | "180 W por 1,25 de margen, dividido entre 0,6 de factor de potencia, da unos 375 VA. Alcanzaría uno de 650 VA, pero daría unos 10 minutos; con 1 000 VA son de 20 a 30." |
| "¿Los equipos con UPS están en el mismo lugar?" | "Sí: en un gabinete de pared junto al UPS, en la oficina de cada sede. Los AP quedan fuera, pero reciben energía del switch por PoE, que sí está en el UPS." |

---

## 7. Monitoreo (Churata: diapositiva 8)

| Pregunta | Respuesta |
|---|---|
| "¿Diferencia entre SNMP y Syslog?" | "Con SNMP el servidor pregunta el estado cada pocos minutos; con Syslog el equipo avisa cuando pasa algo. Son complementarios." |
| "¿Dónde está el servidor de monitoreo?" | "En JUL-SRV-01, en Juliaca, con Zabbix, que es libre. Los equipos de la planta se consultan por la VPN y le envían su Syslog por la VPN." |
| "¿Qué hace Omada y qué hace Zabbix? ¿Por qué no usan la plataforma del fabricante?" | "Omada es el controlador de TP-Link: configura y administra desde un solo lugar sus propios equipos, y los vigila. Zabbix no configura: vigila y alerta sobre equipos de cualquier marca, por SNMP y Syslog. No usamos un controlador porque con 4 AP la configuración se hace una sola vez. Usamos Zabbix porque vigilamos equipos de distinto tipo: routers, switches, AP, NVR, UPS y servidor. Si toda la red fuera TP-Link, Omada podría bastar." |
| "¿Por qué SNMPv3?" | "La v1 y la v2c envían la comunidad en claro; la v3 autentica y cifra." |
| "¿Qué puertos usan SNMP y Syslog?" | "SNMP, UDP 161 para las consultas y UDP 162 para los traps, que son los avisos del propio equipo. Syslog, UDP 514." |
| "¿Qué mensajes de Syslog les importan?" | "Un puerto apagado por BPDU Guard, la caída de la VPN, el paso al 4G y un intento de entrar a un switch sin permiso. Cada mensaje lleva una severidad de 0, emergencia, a 7, depuración." |
| "¿Por qué Syslog necesita NTP?" | "Para que todos los equipos tengan la misma hora y se pueda reconstruir qué pasó primero." |
| "¿Qué alertas recibe TI?" | "Equipo caído, VPN caída, paso al 4G y UPS en batería. El servidor las envía por correo, así TI se entera antes de que llamen los usuarios y sin viajar 8 horas." |
| "¿Usarían telemetría?" | "La evaluamos y la descartamos: para unos 12 equipos de red, SNMP y Syslog bastan." |
| "¿Cómo saben que el UPS de la planta está en batería?" | "En Juliaca el UPS avisa al servidor por USB. En la planta no hay servidor, pero el grabador no va al UPS: si deja de responder y el router sigue, es un corte de luz." |
| "¿Cómo detectan que el grabador se cayó?" | "El servidor lo consulta por SNMP; en la matriz, Servidor → NVR está permitido, también el de la planta por la VPN." |

---

## 8. Troubleshooting (los tres)

**El docente pregunta a cada integrante, no a uno solo.** Churata solo presenta la diapositiva 9; los tres dominan los 15 escenarios de la página 3 del diagrama.

**Plantilla de respuesta:**

> "Falla ___, en ___, capa ___. Se interrumpe ___. Sigue funcionando ___. Lo detectamos con ___. El diseño lo cubre con ___."

| # | "¿Qué pasa si…?" | Respuesta corta |
|---|---|---|
| E1 | Se corta la fibra de Juliaca | "Juliaca sale por 4G con la ruta flotante, pero pierde la IP fija y la VPN cae hasta que vuelva la fibra. La planta sigue comprando y sincroniza después." |
| E2 | Se cae Starlink | "En menos de un minuto la sonda pasa la planta al 4G y la VPN se vuelve a levantar por NAT‑T. Se corta el Wi‑Fi de productores." |
| E3 | Se cae la VPN pero hay Internet | "Se corta la comunicación entre sedes; cada sede sigue con Internet. DPD lo detecta y la planta vuelve a llamar sola." |
| E4 | El NAT traduce el tráfico hacia la otra sede | "La VPN sube pero no pasa nada, porque el tráfico traducido ya no coincide con la crypto ACL. Se corrige excluyéndolo del NAT." |
| E5 | Juliaca intenta iniciar la VPN | "Nunca sube: la planta está detrás de CGNAT. Por diseño la inicia la planta." |
| E6 | Se avería el router de Juliaca | "Juliaca pierde Internet, la VPN y el paso entre VLAN; la planta sigue. Es un riesgo aceptado, con la configuración respaldada." |
| E7 | Se agotan las direcciones del Wi‑Fi en cosecha | "Los celulares nuevos no se conectan. Por eso la VLAN 50 de la planta es /26 y el préstamo dura 1 hora." |
| E8 | Se avería el switch de la planta | "Cae la red de la planta: Wi‑Fi, VPN y video en vivo. El acopio sigue en la laptop. Se cambia el switch con la configuración respaldada." |
| E9 | Alguien une dos tomas de pared con un cable | "BPDU Guard apaga solo ese puerto; el resto sigue. Syslog avisa." |
| E10 | Una PC se conecta en el puerto de otra área | "Esa PC recibe una IP de otra VLAN, y la IP lo delata: una 10.1.20.x en Administración." |
| E11 | El troncal no lleva una VLAN | "Toda esa VLAN queda sin red; las demás siguen. Se revisa la lista de VLAN permitidas." |
| E12 | Un productor intenta entrar a la red interna | "No puede: la VLAN 50 solo sale a Internet y los clientes están aislados. Queda en el registro." |
| E13 | Corte de luz largo en la planta | "El video cae al instante; la conexión dura de 20 a 30 minutos con el UPS. El acopio sigue en la laptop y sincroniza al volver." |
| E14 | Comercial intenta administrar un switch | "Se bloquea: la gestión está en la VLAN 99 y solo se entra por SSH desde la PC de TI." |
| E15 | Hay conexión pero no abren páginas | "Falla el DNS: funciona por IP, pero no por nombre. El DHCP entrega un DNS de respaldo." |

---

## 9. Costos (Churata: diapositiva 10)

| Pregunta | Respuesta |
|---|---|
| "¿De dónde salen los precios?" | "Son rangos de referencia de tiendas peruanas y el precio de lista de Starlink (octubre de 2026). Están marcados como supuesto y se confirman con cotizaciones." |
| "¿Cuánto cuesta la red?" | "Entre 15 250 y 36 500 soles de inversión, y de 500 a 1 200 soles al mes de Internet para las dos sedes (S). La inversión máxima es el 0,6 % de un año de ventas." |
| "¿Se puede pagar?" | "Sí: repartida en 3 años con el Internet, es el 0,4 % de las ventas al año. Y al quitar lo que no tenía función ahorramos unos 9 mil soles frente a nuestra primera versión." |
| "¿Cómo crece si abren otro acopio?" | "Con el mismo modelo: el bloque `10.3.0.0/16` está reservado, y se suma con una VPN más hacia Juliaca, sin cambiar las direcciones." |

## 10. Argumentos rescatados de otros grupos

Ideas de otros trabajos del curso (Royal Inn, Inca Lake, Plaza Vea, SENATI, Aeropuerto y Clínica), adaptadas a nuestro diseño. No cambian el diagrama, las diapositivas ni el informe: son respuestas orales. **No copiar** lo que ellos usan y nosotros descartamos (OSPF, HSRP, 802.1X, FortiGate, tres capas, LACP, MPLS): para 45 usuarios sería sobredimensionar.

### 10.1 Para los tres

| Pregunta | Respuesta |
|---|---|
| "¿Qué puntos únicos de falla tiene la red?" | "Un router, un switch y un servidor por sede, y los aceptamos a propósito: duplicarlos para 45 usuarios sería sobredimensionar. Los cubrimos así: copia de la configuración en el servidor para cambiar el router, monitoreo que avisa la caída del switch, y disco espejo más copia externa en el servidor. Si todo falla, la laptop de acopio sigue comprando sin red." |
| "¿Qué temas del curso aplicaron?" | "Cada uno donde tiene función. **Aplicados:** núcleo colapsado, RSTP con PortFast y BPDU Guard, router-on-a-stick con 802.1Q, rutas estáticas más una flotante, IPsec, firewall con estado, NAT con la VPN exenta, DHCP, SNMPv3 y Syslog. **Descartados con motivo:** tres capas, LACP y OSPF (dos sedes, un camino y un switch), MPLS (no llega al valle), 802.1X y telemetría (desproporcionados)." |
| "¿La red cumple la EUDR?" | "La red da la trazabilidad: los puntos GPS de las parcelas llegan al servidor por la VPN. Pero no certifica la EUDR; eso lo hace la cooperativa con su padrón y el auditor." |

### 10.2 Cartagena: WAN, VPN y velocidad

| Pregunta | Respuesta |
|---|---|
| "¿Les alcanzan 100 Mbps en Juliaca?" | "Sí. Se usan unos 49 Mbps a la vez, 75 con margen. Además, la ley de velocidad mínima obliga al operador a garantizar al menos el 70 % de lo contratado, unos 70 Mbps, más que el uso real." *Ley 31207, citada por dos grupos y no verificada: si hay duda, decir "la ley de velocidad mínima" sin el número. No aplicarla a Starlink, que no garantiza velocidad; por eso existe el 4G.* |
| "¿Cómo saben que Starlink está detrás de CGNAT?" | "Porque la IP de la WAN del router está entre 100.64.0.0 y 100.127.255.255, el rango RFC 6598, y no coincide con la que muestra una página de 'cuál es mi IP'. Nadie la puede llamar desde Internet: por eso la planta inicia la VPN." |
| "¿NAT-T no basta para que Juliaca llame a la planta?" | "No. NAT-T hace que el túnel atraviese el CGNAT, pero no permite recibir llamadas. Hace falta una IP pública en al menos un extremo, la fija de Juliaca. Por eso inicia SJO y el keepalive mantiene el camino abierto." |
| "¿Hay doble NAT en Juliaca?" | "No: la ONT de la fibra va en modo bridge. Así la IP fija 203.0.113.10 queda directamente en el router, que recibe la VPN en UDP 500 y 4500. Con doble NAT la IP quedaría en la ONT y la VPN no llegaría." |
| "La VPN está arriba y el ping funciona, pero los archivos grandes se cuelgan. ¿Por qué?" | "IPsec y NAT-T agregan cabeceras y el paquete ya no cabe en 1 500 bytes. Se ajusta el MSS de TCP, por ejemplo a 1 360, en la interfaz del túnel (`ip tcp adjust-mss 1360`)." |

### 10.3 Churata: servicios, monitoreo y troubleshooting

**Cada falla con el comando que la verifica** (idea de Plaza Vea):

| Falla | Qué hace la red | Cómo se verifica |
|---|---|---|
| Se cae la fibra de JUL | La sonda IP SLA falla y la ruta flotante pasa a 4G | `show ip sla statistics` · `show ip route` |
| La VPN no levanta | SJO reintenta; DPD detecta la caída | `show crypto ikev2 sa` · `show crypto ipsec sa` |
| La VPN está arriba pero no pasa tráfico (E4) | El NAT traduce antes de cifrar | Los contadores de `show crypto ipsec sa` no suben; revisar la exención en la ACL de NAT |
| Un usuario no recibe IP | El pool se agotó o el puerto está en otra VLAN | `show ip dhcp binding` · `show vlan brief` |
| Alguien conecta un switch casero | BPDU Guard apaga ese puerto | `show interfaces status err-disabled` |

| Pregunta | Respuesta |
|---|---|
| "El monitoreo deja de ver la planta. ¿Qué revisan?" | "En orden: 1) ¿la VPN está arriba? `show crypto ikev2 sa` en JUL-RT-01; 2) ¿llega el ping a `10.2.99.2` desde el servidor?; 3) ¿el firewall deja pasar UDP 161 desde `10.1.40.2` hacia la VLAN 99 de SJO?; 4) ¿coinciden el usuario y las claves de SNMPv3? Si la VPN está caída, SJO sigue comprando en la laptop y el técnico local revisa Starlink y el 4G." |
| "¿Qué alertas atienden primero?" | "Según a cuántos usuarios afecta la falla. **P1:** routers, fibra, Starlink, 4G y VPN, porque deja sin servicio una sede. **P2:** switches, porque afecta un área. **P3:** servidor, AP, NVR y UPS, porque afecta un servicio. **P4:** cámaras, porque es un equipo. Si se cae la VPN se avisa la causa, no una alerta por cada equipo de SJO." |
| "¿Por qué un préstamo de 1 hora en visitas?" | "Porque en cosecha llegan hasta 40 productores que van y vienen, y los celulares usan una MAC aleatoria. Con un préstamo de un día las direcciones se agotarían; con 1 hora vuelven rápido al pool. La /26 de SJO da 62 direcciones. En oficina el préstamo es de un día, porque son los mismos equipos." |

### 10.4 Aguirre: negocio y dimensionamiento

| Pregunta | Respuesta |
|---|---|
| "¿Por qué no 10 Mbps por cada trabajador?" | "Porque trabajadores no es lo mismo que usuarios a la vez. Los 31 de Juliaca no descargan todos al mismo tiempo: calculamos la mitad activa. Por eso unos 49 Mbps de uso real y no 310." |
| "¿Cómo está la red hoy?" | "Suponemos (S10) solo el módem del operador: todo en una misma red, sin VLAN ni VPN, y el acopio en papel o Excel (S11). Por eso el 30 % de las compras no tenía comprobante. La red completa es nuestra propuesta." |
