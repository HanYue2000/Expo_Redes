---
title: "Trabajo Final — Guion de las 10 diapositivas"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, exposicion, diapositivas]
created: 2026-12-10
modified: 2026-12-11
node_size: 8
---

# Trabajo Final — Guion de las 10 diapositivas

**Relacionadas:** [[TF-01-Analisis-Rubrica|Análisis de la rúbrica]] · [[TF-06-Guia-Drawio|Guía del drawio]] · [[TF-05-Troubleshooting-Diagrama|Troubleshooting sobre el diagrama]] · [[TF-07-Defensa|Defensa]]

La presentación tiene **un máximo de 10 diapositivas** y **15 minutos**, unos 90 segundos por diapositiva. Esta nota propone qué va en cada una, quién la expone y qué decir.

**Tres reglas para toda la presentación:**

1. **Una diapositiva por bloque de la rúbrica**, en el mismo orden en que la rúbrica puntúa.
2. **Poco texto, mucho diagrama.** Lo que no está escrito se dice. Como no se usarán programas ni comandos, el diagrama es el centro de la exposición.
3. **Los tres deben poder exponer cualquier diapositiva**, porque las preguntas pueden dirigirse a cualquiera.

---

## 1. Reparto sugerido

| Integrante | Diapositivas | Tiempo aproximado |
|---|---|---|
| Integrante 1 | 1, 2 y 3: empresa, necesidades y criterios, arquitectura general | 4,5 minutos |
| Integrante 2 | 4, 5 y 6: direccionamiento, conexión entre sedes, seguridad | 5 minutos |
| Integrante 3 | 7, 8, 9 y 10: servicios, monitoreo, troubleshooting, costos y cierre | 5,5 minutos |

---

## 2. Contenido de cada diapositiva

Cada diapositiva se describe con: **qué muestra**, **de dónde sale** el contenido y **qué decir**.

### Diapositiva 1 — La empresa y su problema

**Bloque de la rúbrica:** contexto y viabilidad (1 punto).

**Qué muestra:** el nombre de la cooperativa, a qué se dedica y un mapa con las dos sedes (Juliaca y San Juan del Oro) y su número de usuarios.

**De dónde sale:** [[TF-02-Propuesta-Empresa|nota de la empresa]].

**Qué decir:** el problema en una frase ("unir una oficina en la ciudad con una planta en la selva, de forma segura, económica y administrable a distancia") y qué pasaría si la red fallara en plena cosecha.

### Diapositiva 2 — Necesidades y criterios de diseño

**Bloque:** lo que pidió el docente ("criterio de diseño" y "una red de acuerdo a sus necesidades").

**Qué muestra:** una versión corta de la [[TF-03-Diseno-Red#1.2 Matriz de trazabilidad|matriz de trazabilidad]] (5 o 6 necesidades con su decisión) y los criterios de diseño.

**Qué decir:** "Cada elemento de esta red responde a una necesidad concreta de la cooperativa; nada está puesto porque sí."

### Diapositiva 3 — Arquitectura general

**Bloque:** arquitectura y direccionamiento (2 puntos).

**Qué muestra:** la página **1 - HLD** del diagrama, con los nombres de los equipos y las normas visibles.

**Qué decir:** el recorrido de un dato, de una PC de la planta al servidor de Juliaca, señalándolo en el diagrama.

### Diapositiva 4 — Direccionamiento y red local

**Bloque:** arquitectura y direccionamiento (2 puntos).

**Qué muestra:** la tabla de subredes de las dos sedes y un resumen de cómo se conecta cada sede por dentro (troncal, dos cables agregados en Juliaca, protección contra bucles).

**Qué decir:** por qué un bloque /22 por sede, y un ejemplo de cálculo (`10.1.0.64/27` → 30 direcciones útiles, gateway `.65`, broadcast `.95`).

### Diapositiva 5 — Conexión entre sedes

**Bloque:** conectividad WAN (1 punto).

**Qué muestra:** la tecnología y el proveedor de cada sede, el cálculo del ancho de banda y el **CGNAT** de la planta con su solución. Con fuentes o "Supuesto:" en los datos de operadores.

**Qué decir:** por qué VPN y no MPLS, y por qué rutas estáticas y no OSPF.

### Diapositiva 6 — Seguridad

**Bloque:** seguridad (2 puntos).

**Qué muestra:** las zonas de seguridad, la matriz de quién puede comunicarse con quién y tres o cuatro riesgos con su medida.

**Qué decir:** por qué el Wi‑Fi y las cámaras están aislados, y dónde actúa el firewall.

### Diapositiva 7 — Servicios de red

**Bloque:** servicios de red (1 punto).

**Qué muestra:** dónde están el DHCP, el DNS y el NAT, y la diferencia entre el NAT de la empresa y el CGNAT del proveedor.

**Qué decir:** qué pasa en la planta si se cae la VPN (sigue funcionando gracias a sus servicios locales).

### Diapositiva 8 — Administración y monitoreo

**Bloque:** administración y monitoreo (1 punto).

**Qué muestra:** cómo se administran los equipos (SSH desde la PC de TI, VLAN de gestión), el servidor de monitoreo, qué se vigila y la evaluación de la telemetría.

**Qué decir:** la diferencia entre SNMP y Syslog, y por qué no se usa telemetría por ahora.

### Diapositiva 9 — Troubleshooting

**Bloque:** prepara los **4 puntos individuales** de troubleshooting.

**Qué muestra:** la página **3 - Troubleshooting** del diagrama, con las marcas de falla, y el método de razonamiento en cinco pasos.

**Qué decir:** resolver **un escenario completo** en voz alta, señalando el diagrama. Se recomienda **E2 (se cae el enlace de la planta)**: muestra el respaldo 4G, los servicios locales y la necesidad principal de la cooperativa.

### Diapositiva 10 — Costos, crecimiento y conclusión

**Bloque:** contexto y viabilidad (1 punto).

**Qué muestra:** el presupuesto resumido (inversión y costo mensual) con fuentes o supuestos; el crecimiento previsto (bloque reservado para una cafetería propia); las mejoras futuras.

**Qué decir:** la conclusión en una frase.

---

## 3. Diseño visual de las diapositivas

| Regla | Detalle |
|---|---|
| Plantilla | Sobria, con el logo de la universidad y colores coherentes con el diagrama |
| Diagramas | Exportados a PNG al 200 %; si no se leen, mostrarlos por partes |
| Tablas | Máximo seis filas por diapositiva |
| Fuentes de los datos | Al pie: "Fuente: …" o "Supuesto: …" |
| Programa | PowerPoint, Google Slides o Canva |
