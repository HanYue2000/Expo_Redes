---
title: "Trabajo Final — Troubleshooting sobre el diagrama"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, troubleshooting, escenarios]
created: 2026-12-11
modified: 2026-12-12
node_size: 8
---

# Trabajo Final — Troubleshooting sobre el diagrama

**Relacionadas:** [[TF-03-Diseno-Red|Diseño de la red]] · [[TF-06-Guia-Drawio|Guía del drawio]] · [[TF-07-Defensa|Defensa]]

El troubleshooting vale **4 de los 12 puntos individuales**. El docente indicó cómo se evaluará: **sin programas ni comandos**, mirando el diagrama de draw.io. Señalará un punto de la red y preguntará "**¿qué pasaría si sucede esto?**".

Esta nota prepara exactamente eso. Está ordenada así:

1. Cómo razonar una falla mirando el diagrama (el método).
2. Una plantilla para responder.
3. Quince escenarios resueltos, agrupados por zona de la red.
4. Una tabla resumen para repasar.

Los escenarios llevan un número (**E1**, **E2**…) que coincide con las marcas rojas de la página **3 - Troubleshooting** del archivo `Topologia-CCVS.drawio`.

---

## 1. Cómo razonar una falla mirando el diagrama

### 1.1 La idea central: seguir el camino del dato

Toda comunicación sigue un **camino** en el diagrama. Por ejemplo, cuando una PC de acopio de la planta envía un registro a Juliaca:

```text
PC de acopio → SJO-SW-01 → SJO-RT-01 → túnel VPN por Internet → JUL-RT-01 → JUL-SW-CORE-01 → servidor
```

Cuando el docente señala un punto que falla, la pregunta clave es: **¿qué caminos pasan por ese punto?** Todo lo que pase por ahí se interrumpe; lo que no pase por ahí sigue funcionando.

### 1.2 Los cinco pasos

Para responder cualquier escenario, sigan siempre estos pasos, en este orden:

1. **Ubicar:** qué es lo que falla, en qué sede, y en qué capa del modelo OSI está (física, enlace, red, servicios).
2. **Seguir los caminos:** qué comunicaciones pasan por ese punto.
3. **Separar el impacto:** qué **deja de funcionar** y qué **sigue funcionando**. Decir lo que sigue funcionando demuestra que se entiende la red.
4. **Detectar:** cómo se entera la cooperativa (una alerta del monitoreo, un usuario que llama, el registro de eventos).
5. **Resolver y prevenir:** qué se hace para arreglarlo y **qué parte del diseño** ya lo previene o lo reduce.

### 1.3 Plantilla de respuesta

Con esta frase se puede responder cualquier escenario en menos de un minuto:

> "Si falla **[esto]**, que está en **[sede / capa]**, se interrumpe **[lo que pasa por ahí]**. Sigue funcionando **[lo demás]**. Lo detectamos con **[alerta o síntoma]**. El diseño lo cubre con **[medida]**, y para resolverlo **[acción]**."

---

## 2. Escenarios de la conexión entre sedes e Internet

Estos escenarios afectan a los enlaces hacia Internet y a la VPN. En el diagrama están en la parte superior.

### E1 — Se corta la fibra de Juliaca

**Qué pasa:** el proveedor de fibra de Juliaca deja de funcionar (por ejemplo, un cable cortado en la calle).

**Qué deja de funcionar:** la **VPN con la planta, hasta que vuelva la fibra**. Internet de Juliaca solo se corta unos segundos.

**Qué sigue funcionando:** la red interna de Juliaca, su salida a Internet por el 4G y la planta completa, que sigue registrando el acopio sin conexión.

**Por qué:** el router de Juliaca **comprueba periódicamente** si el proveedor responde y, al ver que no, activa la **ruta de respaldo por 4G**. Pero el 4G **no tiene IP pública fija** (el operador móvil usa CGNAT). La VPN siempre llega a la IP fija de Juliaca; sin ella, las dos sedes quedan detrás de CGNAT y **ninguna puede recibir el túnel**.

**Cómo se detecta:** el monitoreo avisa de que se activó el respaldo y de que la VPN está caída; el registro de eventos guarda la hora.

**Lo que hay que decir:** "Juliaca sigue navegando por el 4G, pero la VPN no puede volver porque Juliaca perdió su IP fija. Es un riesgo aceptado: la planta sigue registrando el acopio sin conexión y sincroniza cuando vuelve la fibra. Pagar una segunda IP fija solo para este caso sería sobredimensionar."

### E2 — Se cae el enlace principal de la planta

**Qué pasa:** el enlace rural de San Juan del Oro (satélite, fibra rural o radio) deja de funcionar, por ejemplo por mal tiempo.

**Qué deja de funcionar:** por un momento, la conexión de la planta con Internet y con Juliaca.

**Qué sigue funcionando:** **el acopio**. Las PCs de acopio, las balanzas y el registro local siguen trabajando, porque el **DHCP y el DNS están en la propia planta**. Juliaca no se ve afectada.

**Por qué:** igual que en E1, el router de la planta pasa al **4G de respaldo**. Y aunque no hubiera 4G, la planta no se detiene: es justo la necesidad N2 del diseño.

**Cómo se detecta:** el monitoreo de Juliaca deja de ver la planta por la VPN unos segundos y luego la ve de nuevo por el 4G.

**Lo que hay que decir:** "En temporada de cosecha el acopio no puede pararse. Por eso los servicios de la planta son locales: aunque no haya ninguna conexión, se siguen registrando entregas y se envían a Juliaca cuando vuelva el enlace."

### E3 — La VPN se cae, pero las dos sedes tienen Internet

**Qué pasa:** el túnel entre sedes deja de funcionar, aunque ambas navegan normalmente.

**Qué deja de funcionar:** solo la comunicación **entre sedes**: Calidad en Juliaca no ve los registros del acopio, y TI no puede administrar los equipos de la planta.

**Qué sigue funcionando:** Internet en las dos sedes y toda la red local de cada una.

**Por qué puede pasar:**
- Cambió algún parámetro de la VPN en una sede y ya no coincide con la otra (por ejemplo, la clave compartida).
- El proveedor de la planta cambió la dirección que asigna (con CGNAT puede pasar) y la VPN tiene que reconectarse.
- El tráfico entre sedes se está traduciendo con NAT por error (ver E4).

**Cómo se detecta:** alerta del monitoreo "no hay respuesta de la planta por la VPN", mientras la planta sí tiene Internet.

**Lo que hay que decir:** "Como la planta inicia la VPN, se vuelve a conectar sola en cuanto puede. Mientras tanto, cada sede trabaja de forma independiente."

### E4 — El tráfico entre sedes se traduce con NAT por error

**Qué pasa:** al configurar el NAT, se olvida excluir el tráfico hacia la otra sede.

**Qué deja de funcionar:** la comunicación entre sedes, aunque la VPN aparezca activa.

**Por qué:** el router cambia la dirección privada por la pública **antes** de enviar el tráfico por la VPN. La VPN solo acepta tráfico **entre las redes privadas** de las dos sedes, así que ese tráfico traducido ya no coincide y no viaja por el túnel.

**Qué hace el diseño:** el NAT tiene una **excepción**: "lo que va a la otra sede no se traduce" ([[TF-04-Teoria-Unidad3#2.2 La excepción de NAT con la VPN|teoría §2.2]]).

**Lo que hay que decir:** "Es un error clásico al combinar NAT y VPN. Por eso el diseño define explícitamente que el tráfico entre `10.1.0.0/22` y `10.2.0.0/22` no se traduce."

### E5 — Juliaca intenta iniciar la VPN hacia la planta

**Qué pasa:** se configura la VPN para que la inicie Juliaca.

**Qué deja de funcionar:** la VPN nunca se establece.

**Por qué:** la planta está detrás de **CGNAT**: no tiene una dirección pública propia. Las conexiones que vienen desde Internet llegan al equipo del proveedor, que no sabe a qué cliente enviarlas, y las descarta.

**Qué hace el diseño:** la **planta inicia** siempre la VPN hacia la IP pública fija de Juliaca, y usa **NAT-T** para atravesar el NAT del proveedor.

**Lo que hay que decir:** "Por eso pedimos IP pública fija en Juliaca y no en la planta: la sede con IP fija espera, y la sede detrás de CGNAT llama."

### E6 — Se avería el router de Juliaca

**Qué pasa:** JUL-RT-01 deja de funcionar (falla de hardware).

**Qué deja de funcionar:** en Juliaca, Internet, la VPN y **la comunicación entre VLAN distintas** (porque el router es quien las une). Una PC de Comercial ya no llega al servidor, que está en otra VLAN.

**Qué sigue funcionando:** la comunicación **dentro de cada VLAN** de Juliaca (por ejemplo, dos PCs de Administración entre sí). Y **la planta entera**, con su propio Internet.

**Por qué:** el router es el **único punto de salida** de Juliaca y el que comunica las VLAN entre sí. Es un punto único de falla.

**Qué hace el diseño:** **conscientemente no se duplica el router**: duplicarlo duplicaría el costo del equipo más caro. La configuración está respaldada en el servidor y se puede cargar en un equipo de reemplazo.

**Lo que hay que decir:** "Es el riesgo que aceptamos para no sobredimensionar. Si la cooperativa lo necesitara, la mejora sería un segundo router con un protocolo de redundancia de gateway (VRRP)."

---

## 3. Escenarios de la red local

Estos escenarios ocurren dentro de una sede: switches, cables y VLAN. En el diagrama están en la parte central.

### E7 — Se corta uno de los dos cables entre los switches de Juliaca

**Qué pasa:** se daña uno de los dos cables que unen JUL-SW-CORE-01 con JUL-SW-ACC-01.

**Qué deja de funcionar:** nada para los usuarios.

**Por qué:** los dos cables forman **un solo enlace lógico** (agregación LACP). Si cae uno, el tráfico sigue por el otro, sin interrupción. La capacidad baja a la mitad, pero sigue siendo suficiente.

**Cómo se detecta:** el monitoreo avisa de que una interfaz del enlace agregado se cayó.

**Lo que hay que decir:** "Por eso usamos dos cables: es redundancia barata en el único enlace entre switches de la sede."

### E8 — Se avería el switch de la planta

**Qué pasa:** SJO-SW-01 deja de funcionar.

**Qué deja de funcionar:** toda la red local de la planta: PCs de acopio, balanzas, cámaras y Wi‑Fi.

**Qué sigue funcionando:** el router de la planta (pero sin nada conectado detrás) y toda la sede de Juliaca.

**Por qué:** en la planta hay **un solo switch**: es un punto único de falla.

**Qué hace el diseño:** tener un **switch de repuesto** guardado en la planta (es barato) y la configuración respaldada en Juliaca para cargarla.

**Lo que hay que decir:** "Duplicar el switch no se justifica; un repuesto en almacén es la solución económica. Además, el monitoreo nos avisa al instante desde Juliaca."

### E9 — Alguien conecta un switch doméstico o un cable que forma un bucle

**Qué pasa:** un empleado conecta un switch o un router doméstico en una toma de red, o conecta un cable con los dos extremos en el mismo switch.

**Qué podría pasar sin protección:** un **bucle de capa 2**: las tramas giran sin fin, se multiplican y saturan la red (tormenta de broadcast). Y si el equipo doméstico reparte direcciones, algunas PCs recibirían una dirección falsa.

**Qué hace el diseño:**
- Los puertos de usuario tienen **protección de puertos** (BPDU Guard): si detectan que se conectó otro switch, se apagan solos.
- Los switches usan **RSTP**, que bloquea cualquier bucle.

**Qué deja de funcionar:** solo el puerto donde se conectó el equipo no autorizado.

**Lo que hay que decir:** "No es una falla, es la seguridad funcionando: el puerto se bloquea y el resto de la red no se entera."

### E10 — Una PC se conecta en el puerto de otra área

**Qué pasa:** una PC de Comercial se conecta por error en un puerto configurado para Administración.

**Qué pasa en realidad:** la PC recibe una dirección de la **VLAN de Administración** y queda con los permisos de esa área.

**Por qué:** la VLAN depende del **puerto del switch**, no de la PC.

**Qué hace el diseño:** los puertos tienen una **descripción** de para qué son, y la protección de puertos limita qué equipos se pueden conectar. Si una PC aparece en una VLAN que no le corresponde, se ve en el monitoreo.

**Lo que hay que decir:** "Por eso cada puerto está asignado a un área concreta y documentado. Con más presupuesto, se podría asignar la VLAN según el usuario (autenticación 802.1X)."

### E11 — El enlace troncal no transporta una VLAN

**Qué pasa:** al configurar el enlace troncal entre el router y el switch de Juliaca, se olvida incluir la VLAN 30 (Calidad).

**Qué deja de funcionar:** **toda la VLAN 30**: las PCs de Calidad no obtienen dirección ni llegan a su gateway.

**Qué sigue funcionando:** todas las demás VLAN, porque sí viajan por el troncal.

**Por qué:** el troncal solo transporta las VLAN que tiene permitidas. Las tramas de la VLAN 30 se descartan en ese enlace y no llegan al router, donde están el gateway y el DHCP.

**Lo que hay que decir:** "Cuando falla una VLAN completa y las demás funcionan, lo primero que miramos es el troncal y la interfaz de esa VLAN en el router."

---

## 4. Escenarios de seguridad

Estos escenarios ponen a prueba la segmentación y el firewall.

### E12 — Un productor del Wi‑Fi intenta entrar a la red interna

**Qué pasa:** un dispositivo conectado al Wi‑Fi de productores intenta llegar al sistema de acopio.

**Qué ocurre:** **no lo consigue**. Sí tiene Internet.

**Por qué:** el Wi‑Fi está en la **VLAN 50**, y el firewall del router solo permite a esa VLAN salir a Internet. Todo el tráfico hacia las redes internas (`10.0.0.0/8`, de cualquier sede) se bloquea.

**Detalle que suele preguntarse:** si la regla que permite pedir dirección por DHCP estuviera mal escrita, los productores **no obtendrían dirección**. El primer mensaje DHCP sale desde `0.0.0.0` ([[TF-04-Teoria-Unidad3#1.5 Listas de control de acceso (ACL)|teoría §1.5]]).

**Lo que hay que decir:** "La segmentación hace que el Wi‑Fi público no sea una puerta de entrada a la cooperativa."

### E13 — Una cámara de la planta es hackeada

**Qué pasa:** una cámara con software vulnerable es infectada.

**Qué ocurre:** la cámara **no puede salir a Internet ni comunicarse con otras VLAN**. El daño queda contenido en la VLAN 60.

**Por qué:** la VLAN de cámaras no tiene permitido ningún tráfico salvo **responder** a quien la consulta desde Administración. No puede iniciar conexiones.

**Cómo se detecta:** el registro de eventos muestra mucho tráfico bloqueado desde esa cámara.

**Lo que hay que decir:** "Las cámaras son dispositivos poco seguros. Por eso las aislamos: si una cae, no arrastra al resto de la red."

### E14 — Alguien de Comercial intenta administrar un switch

**Qué pasa:** un empleado de Comercial intenta conectarse a un switch para cambiar su configuración.

**Qué ocurre:** **no puede**.

**Por qué:** los equipos solo aceptan administración por **SSH**, **desde la PC de TI** y hacia la **VLAN de gestión** (99). Comercial no puede llegar a esa VLAN, y aunque llegara, su dirección no está autorizada.

**Cómo se detecta:** el registro de eventos guarda los intentos de acceso fallidos.

**Lo que hay que decir:** "La administración tiene tres capas de protección: la VLAN de gestión aislada, el origen autorizado y SSH cifrado."

---

## 5. Escenarios de servicios y del entorno

### E15 — Hay conexión, pero no se abren las páginas web (DNS)

**Qué pasa:** en la planta, los usuarios dicen que "no hay Internet", pero los equipos sí llegan a direcciones IP de Internet.

**Por qué:** la conexión funciona y **falla la traducción de nombres (DNS)**. Por ejemplo, si el DNS asignado estuviera en Juliaca y se cayera la VPN, la planta no podría resolver nombres.

**Qué hace el diseño:** cada sede tiene su propio DNS local que reenvía al proveedor, y hay un **DNS público de respaldo**. Así la navegación no depende de la VPN.

**Lo que hay que decir:** "Cuando hay conexión pero no hay páginas, sospechamos del DNS antes que de la red."

### Otros escenarios para practicar

Estos no están en el diagrama, pero pueden preguntarse. Aplíquenles el mismo método de cinco pasos:

- **En temporada de cosecha llegan más productores y se acaban las direcciones del Wi‑Fi.** La red del Wi‑Fi de la planta es un `/26` (62 direcciones). Como el bloque de la planta tiene mucho espacio libre, se puede ampliar a un `/25`.
- **Corte de luz en la planta.** La UPS mantiene los equipos encendidos un tiempo; si el corte es largo, los equipos se apagan y, al volver la luz, arrancan con su configuración guardada.
- **Los registros de las dos sedes muestran horas distintas.** Falla la sincronización de hora (NTP), y sin hora común no se puede reconstruir el orden de los eventos.

---

## 6. Tabla resumen para repasar

La tabla reúne los quince escenarios. **Escenario** es lo que falla; **Qué se interrumpe** y **Qué sigue funcionando** resumen el impacto; **Qué lo cubre en el diseño** es la medida que lo previene o lo reduce.

| # | Escenario | Qué se interrumpe | Qué sigue funcionando | Qué lo cubre en el diseño |
|---|---|---|---|---|
| E1 | Se corta la fibra de Juliaca | La VPN, hasta que vuelva la fibra | Internet por 4G, red interna y planta (acopio sin conexión) | 4G de respaldo; acopio local |
| E2 | Se cae el enlace de la planta | Unos segundos de Internet y VPN | **El acopio** y Juliaca | 4G de respaldo; servicios locales |
| E3 | Se cae la VPN | Comunicación entre sedes | Internet y red local de cada sede | La planta reconecta sola |
| E4 | Se traduce el tráfico entre sedes | Comunicación entre sedes | Internet | Excepción de NAT |
| E5 | Juliaca inicia la VPN | La VPN nunca sube | Todo lo demás | La planta inicia la VPN (CGNAT) |
| E6 | Se avería el router de Juliaca | Internet, VPN y comunicación entre VLAN de Juliaca | Cada VLAN por dentro; la planta | Riesgo aceptado; configuración respaldada |
| E7 | Se corta un cable entre switches | Nada | Todo | Dos cables agregados (LACP) |
| E8 | Se avería el switch de la planta | Toda la red local de la planta | Juliaca | Repuesto y configuración respaldada |
| E9 | Switch doméstico o bucle | Solo ese puerto | Todo lo demás | Protección de puertos y RSTP |
| E10 | PC en el puerto de otra área | La PC queda en la VLAN equivocada | Todo lo demás | Puertos documentados y protegidos |
| E11 | El troncal no lleva una VLAN | Esa VLAN completa | Las demás VLAN | — (error de configuración a revisar primero) |
| E12 | Productor intenta entrar a la red | Nada (se bloquea) | Su Internet | Wi‑Fi solo a Internet |
| E13 | Cámara hackeada | Nada fuera de la VLAN 60 | Todo | Cámaras aisladas |
| E14 | Comercial intenta administrar | Nada (se bloquea) | Todo | VLAN de gestión + SSH + origen autorizado |
| E15 | Conexión sin páginas (DNS) | La navegación por nombre | La conexión IP | DNS local y de respaldo |

---

## 7. Cómo practicar en grupo

El docente señalará el diagrama, así que hay que practicar **con el diagrama delante**:

1. Abran la página **3 - Troubleshooting** del `.drawio`, proyectada o impresa.
2. Un integrante señala una marca (E1 a E15) o cualquier otro punto, sin avisar.
3. Otro responde **en voz alta** con la plantilla de §1.3, en menos de un minuto, **señalando el camino del dato** con el dedo o el cursor.
4. El tercero comprueba la respuesta con esta nota y pregunta "¿y qué sigue funcionando?".
5. Roten hasta que los tres hayan respondido todos los escenarios.

**Señal de que están listos:** pueden responder un punto que **no** está marcado (por ejemplo, "¿y si falla el punto de acceso del patio?") aplicando el mismo método.
