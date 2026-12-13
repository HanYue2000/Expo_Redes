---
title: "Trabajo Final — Defensa: justificación y preguntas"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, defensa, justificacion]
created: 2026-12-11
modified: 2026-12-11
node_size: 8
---

# Trabajo Final — Defensa: justificación y preguntas

**Relacionadas:** [[TF-03-Diseno-Red|Diseño de la red]] · [[TF-05-Troubleshooting-Diagrama|Troubleshooting sobre el diagrama]] · [[TF-04-Teoria-Unidad3|Teoría de la Unidad III]] · [[TF-08-Diapositivas|Guion de diapositivas]]

En la parte individual, además del troubleshooting, se evalúan la **justificación técnica** (3 puntos), el **dominio conceptual** (3 puntos) y la **exposición** (2 puntos). Esta nota prepara las preguntas de esos tres criterios:

1. Cómo responder (una fórmula que sirve para casi todo).
2. Preguntas de **justificación**: por qué se eligió una cosa y no otra.
3. Preguntas de **concepto**: cualquier tema hasta la semana 15.
4. Preguntas **trampa**.
5. Cómo prepararse en grupo.

---

## 1. Cómo responder

Casi todas las preguntas de justificación se responden con la misma estructura, que conecta la respuesta con **las necesidades de la cooperativa** (lo que pidió el docente):

> "**La cooperativa necesita** [necesidad] → **por eso elegimos** [decisión] **y no** [alternativa], **porque** [razón] → **y si falla**, [qué pasa]."

**Ejemplo:** "La cooperativa necesita que el acopio no se detenga en la selva → por eso pusimos el DHCP en la propia planta y no centralizado en Juliaca, porque si cae la VPN la planta seguiría sin dar direcciones → y si falla la conexión, la planta sigue trabajando sola."

Esta estructura demuestra **criterio de diseño**: no basta con decir qué se hizo, hay que decir **por qué** y **por qué no la alternativa**. La [[TF-03-Diseno-Red#1.2 Matriz de trazabilidad|matriz de trazabilidad]] tiene las once necesidades con su decisión.

---

## 2. Preguntas de justificación

Son las preguntas del tipo "¿por qué X y no Y?". La tabla tiene la **pregunta** y una **respuesta** lista para decir con sus palabras.

| Pregunta | Respuesta |
|---|---|
| ¿Por qué una VPN sobre Internet y no MPLS? | MPLS cuesta mucho más y casi no llega a zonas rurales como Sandia. Para dos sedes con tráfico moderado, una VPN cifrada da la misma confidencialidad a una fracción del costo. Si la cooperativa tuviera muchas sedes con voz o video críticos, evaluaríamos MPLS |
| ¿Por qué no OSPF? | Con dos sedes y un solo camino entre ellas, no hay rutas alternativas que calcular: OSPF solo añadiría complejidad. Con rutas estáticas basta una ruta por sede. Usaríamos OSPF con tres o cuatro sedes o con caminos redundantes |
| ¿Por qué no un firewall dedicado? | El router PYME ya hace firewall con estado, listas de acceso, NAT y VPN, suficiente para unos 65 usuarios. Un firewall dedicado sería sobredimensionar el presupuesto |
| ¿Por qué el router comunica las VLAN y no un switch de capa 3? | Con este tráfico el router basta. Y así **todo el tráfico entre VLAN pasa por el firewall**. Un switch de capa 3 se justificaría con mucho tráfico interno |
| ¿Por qué dos cables agregados solo en Juliaca? | Es el único enlace entre switches; con un cable más gana redundancia, y el protocolo de bucles no tiene que bloquear nada. En la planta hay un solo switch |
| ¿Por qué no duplicar los routers? | Duplicaría el costo del equipo más caro. Con respaldo 4G, UPS y la configuración respaldada, una caída de horas es tolerable. Sería la siguiente mejora si la cooperativa la necesitara |
| ¿Por qué DHCP en cada sede y no centralizado? | Si cae la VPN, la planta sigue dando direcciones y el acopio continúa. Con un DHCP central, la planta se quedaría sin red |
| ¿Por qué SNMPv3 y no v2c? | La versión 2c envía la clave sin cifrar; la 3 autentica y cifra |
| ¿Por qué no telemetría? | Con unos 15 equipos de red, el monitoreo por SNMP cada pocos minutos es suficiente. Los equipos PYME no la soportan y exigirla encarecería el proyecto. Queda como mejora futura |
| ¿Por qué un bloque /22 por sede? | Cada sede se describe con una sola ruta, el plan de cada VLAN se ajusta a su tamaño (VLSM) y queda mucho espacio para crecer |
| ¿Por qué la VLAN nativa es la 999? | Para evitar el salto de VLAN (*VLAN hopping*) y que el tráfico sin etiqueta acabe en una VLAN de usuarios |
| ¿Qué es el CGNAT y cómo les afecta? | El proveedor rural comparte una IP pública entre muchos clientes. La planta no puede recibir conexiones, así que **la planta inicia** la VPN hacia la IP fija de Juliaca |

---

## 3. Preguntas de concepto (semanas 1 a 15)

La rúbrica permite preguntar cualquier tema del curso. La tabla los organiza por **semana**, con una **pregunta** típica y la **respuesta corta**. Cuando se pueda, conecten la respuesta con la red de la cooperativa.

| Semana | Pregunta | Respuesta corta |
|---|---|---|
| 1 | ¿Qué es el diseño jerárquico? | Separar la red en capas (acceso, distribución, núcleo). En la cooperativa: switches de acceso, switch principal y router |
| 2 | ¿Qué cambia en un paquete al pasar por un router? | Las direcciones MAC y el TTL; las direcciones IP se mantienen, salvo que haya NAT |
| 3 | ¿Qué es redundancia? | Tener un camino o equipo alternativo. En la cooperativa: 4G de respaldo y dos cables entre switches |
| 4 | ¿Qué hace un punto de acceso Wi‑Fi? | Conecta los dispositivos inalámbricos a la red cableada; cada red Wi‑Fi (SSID) se asocia a una VLAN |
| 5 | ¿Qué hace un switch con una trama cuyo destino no conoce? | La envía por todos los puertos de la VLAN menos por el que llegó |
| 7 | ¿Cómo se elige el switch raíz? | El de menor identificador (prioridad y MAC). En Juliaca, el switch principal |
| 8 | ¿Qué es LACP? | El protocolo estándar que agrupa varios cables en un solo enlace lógico |
| 9 | ¿Qué es una ruta flotante? | Una ruta de respaldo con menos prioridad: solo se usa si cae la principal |
| 10 | ¿Cuándo usarían OSPF? | Con tres o más sedes o con caminos redundantes entre ellas |
| 11 | ¿Cómo se comunican dos VLAN? | Mediante un equipo de capa 3: en la cooperativa, el router, con una interfaz virtual por VLAN |
| 13 | ¿Dónde se coloca una ACL extendida? | Cerca del origen del tráfico, para descartarlo cuanto antes |
| 14 | ¿Qué es PAT? | Muchas direcciones privadas comparten una pública, distinguidas por el número de puerto |
| 14 | ¿Cómo funciona DHCP? | Cuatro pasos: Discover, Offer, Request, Ack (DORA) |
| 15 | ¿Diferencia entre SNMP y Syslog? | SNMP da números y el servidor pregunta; Syslog da eventos y el equipo los envía |
| 15 | ¿Para qué sirve NTP? | Para que todos los equipos tengan la misma hora y se puedan comparar sus eventos |

---

## 4. Preguntas trampa

Estas preguntas buscan ver si se entiende de verdad. La tabla tiene la **pregunta** y la **respuesta** correcta.

| Pregunta | Respuesta |
|---|---|
| "Si tienen el 4G de respaldo, ¿para qué la fibra?" | Por velocidad, estabilidad y costo: el 4G es más lento y caro por volumen. Es solo para emergencias |
| "¿La VPN protege la red?" | Protege el **transporte** entre sedes: cifra y garantiza que no se modifique. No decide qué tráfico pasa; eso lo hacen el firewall y las listas de acceso |
| "¿Por qué no publicaron las cámaras en Internet para verlas desde el celular?" | Por seguridad: quedarían expuestas. Y con CGNAT en la planta, ni siquiera sería posible. Se ven a través de la VPN |
| "¿Qué pasa si cae el router de Juliaca?" | Juliaca pierde Internet, la VPN y la comunicación entre sus VLAN; la planta sigue trabajando. Es el riesgo aceptado para no sobredimensionar ([[TF-05-Troubleshooting-Diagrama|escenario E6]]) |
| "¿Por qué tantas VLAN para una empresa pequeña?" | Cada una separa un grupo con distinto nivel de confianza: visitantes, cámaras y gestión no pueden estar con la administración. Son siete funciones, no siete por gusto |

---

## 5. Cómo prepararse en grupo

La rúbrica exige que **los tres dominen toda la red** y permite notas distintas. Estas prácticas lo aseguran:

| Práctica | Cómo hacerla |
|---|---|
| **Explicar lo ajeno** | Cada integrante explica al menos una diapositiva que **no** es la suya |
| **Señalar y responder** | Con el diagrama delante, uno señala un punto y otro razona "¿qué pasaría si…?" ([[TF-05-Troubleshooting-Diagrama|método]]) |
| **Preguntas cruzadas** | Cada uno prepara cinco preguntas difíciles sobre la parte de otro |
| **Simulacro** | 15 minutos de exposición y 10 de preguntas, con alguien haciendo de docente, cronometrado |
| **Tarjeta de repaso** | Imprimir la tabla de direcciones y la de §2 de esta nota |
