---
title: "Trabajo Final — Análisis del ejemplo: Aeropuerto de Juliaca (2026-I)"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, ejemplo, analisis]
created: 2026-12-12
modified: 2026-12-12
node_size: 8
---

# Trabajo Final — Análisis del ejemplo: Aeropuerto de Juliaca (2026-I)

**Relacionadas:** [[TF-01-Analisis-Rubrica|Rúbrica]] · [[TF-03-Diseno-Red|Nuestro diseño]] · [[TF-08-Diapositivas|Diapositivas]]

Esta nota analiza el trabajo final de un grupo del semestre 2026-I, guardado en la carpeta `Ejemplos/`. El objetivo es **copiar lo que hicieron bien y no repetir sus errores**. Sigue este orden:

1. Qué entregaron.
2. Lo que hicieron bien.
3. Los errores.
4. Cómo les iría con nuestra rúbrica.
5. Qué hacemos nosotros con esto.

## Índice

- [[#1. Qué entregaron|1. Qué entregaron]]
- [[#2. Lo que hicieron bien (para imitar)|2. Lo que hicieron bien (para imitar)]]
- [[#3. Los errores (lo que el docente podría detectar)|3. Los errores (lo que el docente podría detectar)]]
    - [[#3.1 Errores técnicos y contradicciones|3.1 Errores técnicos y contradicciones]]
    - [[#3.2 Errores de contexto y viabilidad|3.2 Errores de contexto y viabilidad]]
    - [[#3.3 Errores de forma|3.3 Errores de forma]]
- [[#4. Cómo les iría con nuestra rúbrica (estimación)|4. Cómo les iría con nuestra rúbrica (estimación)]]
- [[#5. Qué hacemos nosotros con esto|5. Qué hacemos nosotros con esto]]
    - [[#5.1 Comparación rápida|5.1 Comparación rápida]]
    - [[#5.2 Lista de acciones|5.2 Lista de acciones]]
- [[#6. Fuentes|6. Fuentes]]

---

## 1. Qué entregaron

| Archivo | Qué es |
|---|---|
| `Proyecto_Red_Aeropuerto_JUL.pdf` | Informe de 16 páginas |
| `Diagrama_Red_Aeropuerto_JUL.drawio.pdf` | El diagrama lógico, en una sola página |
| `Presentacion_Red_Aeropuerto_JUL.pptx` | 11 diapositivas: 10 más un anexo con el diagrama |

**Empresa:** Aeropuerto Internacional Inca Manco Cápac (Juliaca), operado por Aeropuertos Andinos del Perú, con sede corporativa en Lima.

**La red que propusieron:**
- Arquitectura de **3 capas**: núcleo, distribución y acceso.
- **12 VLAN**.
- **Dos firewalls en alta disponibilidad (HA)** y una **DMZ**.
- **OSPF**, **RSTP** y **LACP**.
- Una **VPN IPsec** hasta Lima y un **enlace 4G** de respaldo.

> [!warning] Su rúbrica no es la nuestra
> En 2026-I se evaluaban otros bloques: organización, problemas, diseño lógico, VLAN, switching y routing, seguridad y equipos. La nuestra (2026-II) exige además **viabilidad con costos y fuentes, CGNAT, DHCP/DNS, SNMP/Syslog/telemetría, etiquetas RFC/IEEE, HLD+LLD y troubleshooting**. Por eso este trabajo **sirve de referencia, no de plantilla**.

---

## 2. Lo que hicieron bien (para imitar)

Cada fila es una buena práctica. **Dónde** indica la página o diapositiva en que aparece. **Lo aplicamos en** dice dónde está o debería estar en nuestro trabajo.

| Buena práctica | Dónde | Por qué funciona | Lo aplicamos en |
|---|---|---|---|
| **Zonas funcionales con criticidad**: cada zona con su función, sus usuarios y su criticidad | Informe §1.2; diapositiva 3 | El docente ve de un vistazo qué es crítico y qué no | TF-10 §4: prioridades crítica, alta y media |
| **Escenario "antes"**, con una tabla problema → impacto → respuesta | Informe §2.2.1 | Cada parte de la red responde a un problema | TF-10 §3–§4: problemas P → necesidades N → red R |
| **Tabla de alternativas WAN**: MPLS, SD-WAN o VPN, con su veredicto | Informe §3.2 | Es la forma más clara de justificar una decisión | TF-03 §3; añadir Starlink frente a fibra rural o radioenlace |
| **Tabla STP clásico vs. RSTP** con los tiempos de convergencia | Informe §5.2 | Justifica con un número ("50 s de check-in caído") | TF-03 §7 |
| **Troncales podadas por zona**, con VLAN nativa distinta de la 1 | Informe §5.1 | Seguridad concreta y fácil de ver en el diagrama | Ya lo tenemos (nativa 999) |
| **Excluir del NAT** las redes que no deben salir a Internet | Informe §6.3 | Es defensa en profundidad: aunque falle un filtro, no hay salida | Aplicable a nuestras cámaras (CCTV) |
| **Matriz de comunicaciones** (origen → destino → política) | Informe §7.3; diapositiva 8 | Es la forma más clara de explicar las ACL | TF-03 §10.2 |
| **Tabla riesgo → mecanismo → resultado** | Informe §3.3 | Prepara de antemano las preguntas de troubleshooting | TF-05 |
| **Diagrama por bandas de color** (Internet, perímetro, núcleo, distribución, acceso), con leyenda y tabla de VLAN | Diagrama | Se lee de arriba abajo; la leyenda explica cada línea | TF-06 |
| **Reparto de la exposición** por bloque, minutos e integrante | Informe §10 | Cada uno sabe qué decir y cuánto tiempo tiene | TF-08 |

---

## 3. Los errores (lo que el docente podría detectar)

Los errores van ordenados **de más grave a menos grave**. **Lección** dice qué debemos hacer distinto.

### 3.1 Errores técnicos y contradicciones

| N.º | Error                                              | Evidencia                                                                                                                                                             | Por qué es grave                                                                                    | Lección                                                                        |
| --- | -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| E1  | **El informe y el diagrama dicen cosas distintas** | Informe: dos firewalls en HA y núcleo StackWise Virtual/VSS. Diagrama: **un solo FortiGate** y **dos Catalyst 3560** unidos por LACP, con root y backup root de PVST+ | Basta una pregunta ("¿cuántos firewalls hay?") para que se note                                     | Revisar que **diagrama, notas y diapositivas digan lo mismo**                  |
| E2  | **Tecnología imposible con el equipo elegido**     | StackWise Virtual y VSS no existen en el Catalyst 3560: son funciones de las series 9000, 4500 y 6500                                                                 | El docente puede preguntar "¿qué modelo soporta eso?"                                               | Elegir **funciones que el equipo propuesto tenga**                             |
| E3  | **Servidores internos en la DMZ**                  | El diagrama pone **ERP y File/NAS** en la DMZ; el informe dice que la DMZ es solo para la web                                                                         | La DMZ es la zona expuesta a Internet: poner allí el ERP es justo lo que la seguridad quiere evitar | En la DMZ solo va lo que **se publica**; los servidores internos van en la LAN |
| E4  | **La WAN no aparece en el diagrama**               | La sede de Lima, la VPN y el enlace 4G se explican en el informe, pero no se dibujan                                                                                  | El bloque WAN de la rúbrica se evalúa **sobre el diagrama**                                         | Dibujar **todas las sedes, la VPN y el respaldo**                              |
| E5  | **Protocolos contradictorios**                     | Informe: RSTP. Diagrama: PVST+. Informe: NAT en el firewall. Diagrama: "NAT/PAT overload" en el núcleo                                                                | Parece que no se sabe qué se diseñó                                                                 | Un solo protocolo por función, escrito igual en todas partes                   |
| E6  | **Sin VLSM: /24 para todo**                        | /24 (254 direcciones) para 40 cámaras, 40 teléfonos y unos 20 equipos de gestión; el texto dice "subredes pequeñas"                                                   | Contradice su propio argumento y desperdicia direcciones                                            | Calcular cada subred por su número de hosts (TF-03 §6)                         |
| E7  | **OSPF mal justificado**                           | Hay un solo sitio con capa 3 interna; la VPN a Lima es estática. El argumento de "varias sedes" no se aplica                                                          | La rúbrica pide justificar o descartar OSPF                                                         | Con dos sedes, **rutas estáticas con respaldo**, y decir por qué (TF-03 §7.4)  |
| E8  | **Uplinks "duales" que no se ven**                 | El informe promete uplinks dobles con LACP; el diagrama dibuja un solo enlace por distribución                                                                        | Otra contradicción entre informe y diagrama                                                         | Si se dice "redundante", **se dibuja**                                         |

### 3.2 Errores de contexto y viabilidad

| N.º | Error | Evidencia | Lección |
|---|---|---|---|
| E9 | **Datos sin fuente** | 245 000 pasajeros, 1 500 al día, 8–12 vuelos: no hay ninguna referencia en todo el informe | Cada número con "Fuente:" o "Supuesto:" (TF-02, TF-10) |
| E10 | **Sin costos** | No hay presupuesto, ni precio de enlaces, ni operador | La rúbrica 2026-II lo exige (TF-02 §8) |
| E11 | **Problemas supuestos** | El propio informe dice "se asume como punto de partida" una red plana | Usar **problemas con prueba**: nosotros tenemos la tesis, la EUDR y su plan estratégico (TF-10 §3) |
| E12 | **Red que no le corresponde a la empresa** | Diseñan la red de la **torre de control (ATC)**. En el Perú, la navegación aérea la presta **CORPAC**, no el concesionario del aeropuerto (verificar) | Diseñar **solo lo que la empresa decide** (filtro F3 de TF-02) |
| E13 | **Sobredimensionado para la escala** | Firewalls en HA, núcleo virtual, OSPF y 3 capas, sin ningún análisis de costo | La rúbrica castiga sobredimensionar; nosotros tenemos la tabla "lo que NO necesita" (TF-10 §4.3) |

### 3.3 Errores de forma

| N.º | Error | Lección |
|---|---|---|
| E14 | Un **comando** en el informe (`ip route 0.0.0.0 …`) | Nuestro docente pidió **solo conceptos y diagramas** |
| E15 | **11 diapositivas** contando el anexo | Nuestro máximo son **10** |
| E16 | Diapositivas con **mucho texto y letra pequeña** | Una idea por diapositiva y el diagrama en grande |
| E17 | El diagrama dice "8vo Ciclo **2025**"; el informe, "2026-I" | Revisar fechas, nombres y versiones antes de entregar |
| E18 | Equipos finales dibujados como **cuadrados genéricos** (teléfonos, AP) | Usar los iconos de red de draw.io (TF-06) |
| E19 | Los metadatos del `.drawio` indican que lo **generó una IA** (Claude Code), y las contradicciones E1, E3, E5 y E8 sugieren que no se revisó | Si se usa IA (como en nuestro diagrama), **revisarlo línea por línea** contra el diseño |

---

## 4. Cómo les iría con nuestra rúbrica (estimación)

Es una **estimación orientativa** de la parte grupal (8 puntos), aplicando la rúbrica 2026-II a lo que entregaron:

| Bloque | Puntos | Estimado | Motivo principal |
|---|---|---|---|
| Contexto y viabilidad | 1 | 0,25 – 0,5 | Ficha clara, pero sin fuentes ni costos (E9, E10) |
| Arquitectura y direccionamiento | 2 | 1 – 1,5 | Buena segmentación, pero sin VLSM y con contradicciones (E1, E2, E6) |
| Conectividad WAN | 1 | 0,25 – 0,5 | Buena tabla de alternativas, pero no está en el diagrama y no hay CGNAT (E4) |
| Seguridad | 2 | 1 – 1,5 | Buena matriz de comunicaciones, pero ERP en la DMZ (E3) |
| Servicios (DHCP, DNS, NAT, CGNAT) | 1 | 0,25 | Solo NAT/PAT; DHCP y DNS apenas se nombran |
| Administración y monitoreo | 1 | 0,25 | Solo dicen "registro centralizado"; sin SNMP, Syslog ni telemetría |
| **Total** | **8** | **≈ 3 – 4,5** | |

**Conclusión:** es un trabajo **bien presentado**, pero con **contradicciones y bloques vacíos** para nuestra rúbrica. Lo que más nota perdería son las contradicciones, porque en la defensa individual (12 puntos) el docente pregunta justo por ellas.

---

## 5. Qué hacemos nosotros con esto

### 5.1 Comparación rápida

| Aspecto | Ejemplo del aeropuerto | Nuestro trabajo |
|---|---|---|
| Empresa | Real, pero con datos sin fuente | Real (CAC San Juan del Oro), con fuentes (TF-10) |
| Problemas | Supuestos | Documentados (tesis, EUDR, plan estratégico) |
| WAN | Lima por VPN, que no aparece en el diagrama | Juliaca ↔ valle con Starlink, CGNAT y VPN, **dibujada** |
| Direccionamiento | /24 para todo | VLSM con un bloque /22 por sede |
| Escala | Grande, sin costos | Ajustada, con costos y lo que NO necesita |
| Troubleshooting | No hay | 15 escenarios sobre el diagrama (TF-05) |

### 5.2 Lista de acciones

- [ ] **Revisar la coherencia**: comparar el `.drawio` con TF-03 (IP, VLAN, nombres de equipos, protocolos). Es la lección de E1, E5, E8 y E19.
- [ ] Añadir a TF-03 §3 una **tabla de alternativas WAN** para el valle: fibra rural, radioenlace, Starlink y 4G, con su veredicto.
- [ ] Comprobar que en la DMZ (si la hay) **no hay servidores internos**.
- [ ] Dibujar en el diagrama **las dos sedes, la VPN, Starlink, 4G y el CGNAT**.
- [ ] Usar en la diapositiva de contexto **zonas con criticidad** y la tabla **problema → necesidad → red**.
- [ ] Usar la **matriz de comunicaciones** como diapositiva de seguridad.
- [ ] Quedarse en **10 diapositivas, sin comandos**, y poner la fuente de cada número.

---

## 6. Fuentes

- Archivos de la carpeta `Ejemplos/` (grupo de 2026-I).
- Funciones del Catalyst 3560 frente a StackWise Virtual/VSS: fichas técnicas de Cisco (Catalyst 9000 para StackWise Virtual; 4500/6500 para VSS).
- Servicios de navegación aérea en el Perú: web de CORPAC S.A. (por verificar).
