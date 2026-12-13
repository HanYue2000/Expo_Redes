---
title: "Trabajo Final — Análisis de la rúbrica"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, rubrica]
created: 2026-12-10
modified: 2026-12-11
node_size: 8
---

# Trabajo Final — Análisis de la rúbrica

**Relacionadas:** [[TF-02-Propuesta-Empresa|Propuesta de empresa]] · [[TF-05-Troubleshooting-Diagrama|Troubleshooting sobre el diagrama]] · [[TF-08-Diapositivas|Guion de diapositivas]]


---

## 1. Qué hay que entregar y cuándo

El trabajo consiste en **diseñar la red de una empresa de la región Puno con al menos dos sedes**, dibujarla en draw.io y **defenderla oralmente**. Es el trabajo final de la Unidad III.

- **Qué se entrega:** un archivo **`.drawio`** con el diagrama de la red y una presentación de **máximo 10 diapositivas**.
- **Cuándo:** en el aula virtual, el **miércoles 16 de diciembre de 2026, hasta las 23:50**.
- **Cómo se expone:** cada grupo tiene **15 minutos como máximo**, durante la **semana 16**.
- **Cuánto vale:** el **40 % de la Unidad III**.
- **Quién responde:** el grupo es de 3, pero **cada integrante debe dominar toda la red**. Las preguntas pueden ser sobre **cualquier tema hasta la semana 15**, y **cada integrante puede sacar una nota distinta**.

---

## 2. Indicaciones del docente (además de la rúbrica)

En clase, el docente añadió tres indicaciones que cambian la forma de preparar el trabajo:

1. **"Criterio de diseño y troubleshooting".** Es lo que más se va a evaluar: saber **por qué** se diseñó la red así, y saber **razonar qué pasa cuando algo falla**.
2. **"Ofrecer a la empresa una red de acuerdo a sus necesidades".** La red no se diseña con las tecnologías que uno conoce, sino con las que **la empresa necesita**. Cada elemento del diagrama tiene que poder explicarse con una necesidad concreta.
3. **"No se usará ningún programa ni comandos: puro conceptos y diagramas en draw.io".** No hay que configurar equipos ni mostrar comandos. El troubleshooting se hace **mirando el diagrama**: el docente señala un punto y pregunta "**¿qué pasaría si sucede esto?**", y hay que razonar la respuesta sobre el dibujo.

> [!important] Consecuencia para la preparación
> El diagrama no es solo un dibujo para entregar: es **la herramienta con la que se responde** durante la defensa. Tiene que estar tan claro que, al señalar cualquier equipo o enlace, se pueda explicar qué hace, qué necesidad cubre y qué pasa si falla. Para eso están [[TF-05-Troubleshooting-Diagrama|los escenarios de falla]] y la página 3 del `.drawio`.

---

## 3. Cómo se reparten los 20 puntos

La nota tiene dos partes. La **grupal** (8 puntos) evalúa el diseño entregado y es igual para los tres. La **individual** (12 puntos) evalúa a cada uno durante la exposición y las preguntas.

```text
                         20 puntos
          ┌─────────────────┴──────────────────┐
     GRUPAL: 8 (40 %)                    INDIVIDUAL: 12 (60 %)
     se gana con el diseño               se gana hablando
     ├─ Contexto y viabilidad    1       ├─ Exposición técnica     2
     ├─ Arquitectura y direcc.   2       ├─ Dominio conceptual     3
     ├─ Conectividad WAN         1       ├─ Justificación técnica  3
     ├─ Seguridad                2       └─ TROUBLESHOOTING        4  ← lo que más pesa
     ├─ Servicios de red         1
     └─ Administración y mon.    1
```

**Qué significa esto en la práctica:**

- Un diagrama perfecto da como máximo **8 puntos**. Los otros **12** se ganan explicando, justificando y razonando fallas.
- El **troubleshooting vale 4 puntos**, el doble que la exposición. Es donde hay que practicar más.
- En el diseño, **arquitectura** y **seguridad** valen 2 puntos cada uno: son las partes del diagrama que más hay que cuidar.

### 3.1 La escala de desempeño

Cada criterio no se califica "bien o mal", sino con cinco niveles. La tabla muestra el **nivel**, el **porcentaje del puntaje** de ese criterio que se obtiene y **qué hay que demostrar** para alcanzarlo.

| Nivel | Porcentaje | Qué hay que demostrar |
|---|---|---|
| Destacado | 100 % | Dominio completo y **justificación técnica sólida** |
| Logrado | 75 % | Comprensión adecuada, con omisiones menores |
| En proceso | 50 % | Comprensión parcial y errores técnicos |
| Inicial | 25 % | Conocimiento limitado y poca justificación |
| No evidenciado | 0 % | No demuestra conocimiento |

La diferencia entre "Logrado" y "Destacado" casi siempre es la **justificación**: decir **por qué** se eligió algo y **por qué no** la alternativa.

---

## 4. Los seis bloques obligatorios

La rúbrica exige seis bloques. Cada subapartado explica, en este orden: **qué pide** la rúbrica, **qué debe verse** en el diagrama o las diapositivas, y **qué preguntará probablemente** el docente.

### 4.1 Contexto empresarial y viabilidad (1 punto)

**Qué pide:** dónde está la empresa, cuántos usuarios tiene, qué necesita, qué equipos se eligen y cuánto cuestan aproximadamente.

**Qué debe verse:** una ficha de la empresa, la cantidad de usuarios por sede y área, y una lista de equipos con su costo de referencia.

**Preguntas probables:** "¿Por qué ese equipo y no uno más barato?", "¿De dónde sale ese costo?"

**Detalle importante:** la solución debe ser adecuada a la **realidad económica** de la empresa. Y los costos deben tener **fuente** (cotización, web) o estar marcados como **supuesto**.

### 4.2 Arquitectura y direccionamiento (2 puntos)

**Qué pide:** la topología, los nombres de los equipos, las subredes IP, las VLAN, los gateways, el switching, el routing, la disponibilidad y las **referencias normativas** (RFC e IEEE).

**Qué debe verse:** el diagrama con nombres ordenados (por ejemplo `JUL-RT-01`), una tabla de VLAN con su subred y gateway, y las normas escritas junto a cada tecnología.

**Preguntas probables:** "¿Por qué ese tamaño de subred?", "¿Cuál es el broadcast de esta VLAN?", "¿Qué pasa si se cae este enlace?"

**Detalle importante:** "direccionamiento **correcto**". Un solo error de máscara o una subred que se solapa con otra se nota enseguida. El plan de [[TF-03-Diseno-Red|la nota de diseño]] está verificado.

### 4.3 Conectividad WAN (1 punto)

**Qué pide:** cómo se conectan las sedes (mínimo dos), qué proveedor de Internet (ISP) se elige, cuánto ancho de banda y por qué esa tecnología.

**Qué debe verse:** el enlace entre sedes con su tecnología, el ISP y la velocidad, y el cálculo del ancho de banda.

**Preguntas probables:** "¿Por qué VPN y no MPLS?", "¿Cómo calcularon los Mbps?", "¿Qué pasa si se cae el proveedor?"

### 4.4 Seguridad de red (2 puntos)

**Qué pide:** segmentación, identificación de riesgos, firewall y políticas de acceso mediante ACL.

**Qué debe verse:** las zonas de seguridad, qué VLAN puede comunicarse con cuál, dónde está el firewall y una tabla de riesgos con su medida.

**Preguntas probables:** "¿Dónde aplican esa regla y por qué ahí?", "¿Qué ataque evita esto?"

### 4.5 Servicios de red (1 punto)

**Qué pide:** DHCP, DNS, NAT/PAT y la consideración del **CGNAT** según el escenario.

**Qué debe verse:** en qué equipo está cada servicio, dónde se traduce la dirección (NAT) y si alguna sede está detrás de CGNAT.

**Preguntas probables:** "¿Qué es el CGNAT y les afecta?", "¿Por qué el DHCP está en cada sede?"

**Detalle importante:** el CGNAT hay que mencionarlo. En zonas rurales de Puno, los proveedores móviles y satelitales suelen usarlo, y eso cambia el diseño de la conexión entre sedes.

### 4.6 Administración y monitoreo (1 punto)

**Qué pide:** gestión remota segura, estrategia de monitoreo, detección de fallas y **evaluación** de SNMP, Syslog y telemetría.

**Qué debe verse:** cómo se administran los equipos a distancia, dónde está el servidor de monitoreo y qué se vigila.

**Preguntas probables:** "¿Diferencia entre SNMP y Syslog?", "¿Usarían telemetría?"

**Detalle importante:** dice **evaluar**, no implementar. Se puede concluir "la telemetría no se justifica para esta empresa", **siempre que se explique por qué**.

---

## 5. Exigencias que se aplican a todo el trabajo

Además de los seis bloques, la rúbrica tiene reglas generales. La tabla muestra cada **exigencia** y **qué hacer** para cumplirla.

| Exigencia | Qué hacer |
|---|---|
| Etiquetas de **RFC e IEEE** en la arquitectura | Escribir la norma junto a cada tecnología en el diagrama (`IEEE 802.1Q`, `RFC 1918`…) |
| MPLS, OSPF, LACP, servidores propios, firewall dedicado o monitoreo avanzado **no son obligatorios**, pero usarlos o no debe estar justificado | Tener preparada la respuesta a "¿por qué no usaron OSPF?" |
| **No sobredimensionar** | Cada equipo y cada tecnología debe responder a una necesidad concreta |
| Datos sobre **operadores, costos y disponibilidad** con **fuente o supuesto** | En la diapositiva, escribir "Fuente: …" o "Supuesto: …" |
| Diagrama de nivel **HLD con detalles de LLD** | Vista general de sedes y conexiones (HLD) **más** IP, VLAN y puertos (LLD) |
| Se evalúa la **pertinencia**, no la cantidad de tecnologías | Pocas tecnologías bien justificadas valen más que muchas sin justificar |

> [!note] HLD y LLD, en pocas palabras
> - **HLD** (*High-Level Design*, diseño de alto nivel): la vista general. Qué sedes hay, cómo se conectan y qué hace cada bloque.
> - **LLD** (*Low-Level Design*, diseño de bajo nivel): el detalle. Qué IP tiene cada equipo, qué VLAN va en cada puerto, qué subred usa cada área.

---

## 6. Lista de control antes de entregar

Marquen cada casilla el último día. Está dividida en las tres cosas que se evalúan: el diagrama, las diapositivas y la defensa.

**Diagrama (`.drawio`):**

- [ ] Las dos sedes con nombre, ubicación y número de usuarios
- [ ] Nombres de equipos con el mismo formato en todo el diagrama
- [ ] Cada enlace con su tipo (fibra, cobre, inalámbrico) y velocidad
- [ ] Tabla de VLAN, subred y gateway por sede
- [ ] Conexión entre sedes con proveedor, tecnología, ancho de banda y si hay CGNAT
- [ ] Firewall marcado en el punto donde actúa
- [ ] Dónde están el DHCP, el DNS y el NAT
- [ ] VLAN de gestión y servidor de monitoreo
- [ ] Normas IEEE y RFC junto a cada tecnología
- [ ] Leyenda que explique colores y tipos de línea
- [ ] Página de escenarios de falla, para el troubleshooting

**Diapositivas (máximo 10):**

- [ ] Una diapositiva por bloque, siguiendo el [[TF-08-Diapositivas|guion]]
- [ ] Costos con fuente o marcados como supuesto
- [ ] Ninguna diapositiva con más texto del que se puede explicar en 90 segundos

**Defensa:**

- [ ] Los tres pueden explicar **cualquier** parte, no solo la suya
- [ ] Cada uno ha practicado los escenarios de [[TF-05-Troubleshooting-Diagrama|troubleshooting]] señalando el diagrama
- [ ] Respuestas preparadas para "¿por qué no usaron MPLS, OSPF, un firewall dedicado o telemetría?" ([[TF-07-Defensa|defensa]])

---

## 7. Calendario sugerido

El calendario reparte el trabajo hasta la entrega. La columna **Responsable** es una sugerencia: lo importante es que al final los tres repasen todo.

| Día | Tarea | Responsable |
|---|---|---|
| Jue 10 | Leer esta carpeta y confirmar la empresa | Todos |
| Vie 11 | Revisar el diseño y buscar datos reales (costos, operadores) | Todos |
| Sáb 12 | Completar el diagrama `.drawio` | Integrante 1 |
| Sáb 12 | Armar las diapositivas | Integrante 2 |
| Sáb 12 | Preparar los escenarios de falla sobre el diagrama | Integrante 3 |
| Dom 13 | Primer ensayo completo, cronometrado (15 min) | Todos |
| Lun 14 | Simulacro de preguntas: cada uno pregunta sobre la parte de otro | Todos |
| Mar 15 | Correcciones finales y segundo ensayo | Todos |
| **Mié 16** | **Subir los archivos por la tarde**, sin esperar a las 23:50 | Uno sube y otro comprueba |
