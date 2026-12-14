---
title: "Guion de la exposición — CAC San Juan del Oro"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, supuesto, exposicion]
created: 2026-12-12
modified: 2026-12-13
node_size: 8
---

# Guion de la exposición — CAC San Juan del Oro

**Relacionadas:** [[Informe-Tecnico-CAC-SJO|Informe técnico]] · [[Registro-Supuestos-CAC-SJO|Registro de supuestos]]

Guion de `Presentacion-CAC-SJO.pptx`: **10 diapositivas en 15 minutos**. Para cada diapositiva indica **quién expone**, **cuánto tiempo**, **qué decir** y **la pregunta más probable**, con su respuesta. El mismo texto está en las notas del orador de cada diapositiva.

**Regla:** cada uno expone su parte, pero **los tres deben poder responder cualquier pregunta**.

---

## 1. Reparto y tiempos

| Integrante | Diapositivas | Tiempo |
|---|---|---|
| Aguirre Halanoca Deyvi Gianpool | 1 Empresa · 2 Necesidades · 3 Arquitectura | 4,5 min |
| Cartagena Quispe Jefferson Omar | 4 Direccionamiento · 5 WAN · 6 Seguridad | 4,5 min |
| Churata Callata Younel Alvaro | 7 Servicios · 8 Monitoreo · 9 Troubleshooting · 10 Costos | 6 min |

---

## 2. Diapositiva por diapositiva

### 1. La empresa y su problema — Aguirre, 1,5 min

**Qué decir:** la cooperativa existe desde 1956 y reúne a 1 200 socios. Compra el café en San Juan del Oro, en la selva de Sandia, y lo vende desde Juliaca. El problema: unir una oficina en la ciudad con una planta a unas 8 horas, sin fibra, de forma segura, económica y administrable a distancia. Si la red falla en plena cosecha, no se registra lo que se compra a los socios.

**Pregunta probable:** "¿Es una empresa real? ¿Cómo saben eso?" → Sí: web oficial, tesis de la UPeU y registros de exportación. Lo no confirmado está marcado como supuesto.

### 2. Necesidades → decisiones — Aguirre, 1,5 min

**Qué decir:** "Cada elemento de esta red responde a una necesidad concreta; nada está puesto porque sí." Recorrer las seis filas y cerrar con los ocho criterios.

**Pregunta probable:** "¿Qué es un criterio de diseño?" → Una regla para elegir entre alternativas. Por ejemplo, por **costo** se eligió VPN y no MPLS; por **disponibilidad**, el respaldo 4G solo donde importa.

### 3. Arquitectura general — Aguirre, 1,5 min

**Qué decir:** señalar Internet, las dos sedes y sus tres niveles (router con firewall, switch, equipos). Recorrer el camino de un dato desde la PC de acopio hasta el servidor de Juliaca.

**Pregunta probable:** "¿Por qué no hay un segundo router en cada sede?" → Duplicaría el equipo más caro. Se acepta el riesgo porque hay respaldo de enlace y servicios locales: no sobredimensionar.

### 4. Direccionamiento IP — Cartagena, 1,5 min

**Qué decir:** un /22 por sede para que cada sede sea una sola ruta; VLSM de la subred más grande a la más pequeña. Explicar el ejemplo del recuadro.

**Pregunta probable:** "¿Cuál es el broadcast de la VLAN 30 de Juliaca?" → 10.1.0.144/28: bloques de 16, así que 144 + 16 − 1 = **10.1.0.159**.

### 5. Conexión entre sedes — Cartagena, 1,5 min

**Qué decir:** Juliaca tiene fibra con IP fija y recibe la VPN. El valle usa Starlink, detrás de CGNAT, por eso **la planta inicia** la VPN, con NAT-T (UDP 4500). Explicar el cálculo de ancho de banda.

**Pregunta probable:** "¿Por qué no OSPF?" → Dos sedes y un solo camino: no hay rutas alternativas que calcular. Basta con rutas estáticas y una ruta flotante por 4G. OSPF tendría sentido con 4 o más sedes o con caminos redundantes.

### 6. Seguridad de red — Cartagena, 1,5 min

**Qué decir:** zonas por nivel de confianza; todo el tráfico entre zonas pasa por el firewall del router. Leer la matriz (fila = origen) y los tres riesgos.

**Pregunta probable:** "¿Dónde aplican la ACL del Wi‑Fi?" → En el router, en la interfaz de la VLAN 50, de entrada: lo más cerca del origen, para descartar el tráfico antes de que cruce la red.

### 7. Servicios de red — Churata, 1,5 min

**Qué decir:** DHCP y DNS en cada sede para que la planta funcione sin la VPN. El NAT lo hace la cooperativa; el CGNAT, el proveedor. El tráfico entre sedes no se traduce.

**Pregunta probable:** "¿Qué pasa si el NAT traduce el tráfico hacia la otra sede?" → La VPN sube, pero no pasa tráfico: el router traduce antes de cifrar y el paquete ya no coincide con la política de la VPN (escenario E4). Se resuelve con la excepción de NAT.

### 8. Administración y monitoreo — Churata, 1,5 min

**Qué decir:** solo la PC de TI administra, por SSH v2 y la VLAN 99. SNMPv3 consulta el estado; Syslog recibe los eventos; NTP da la misma hora. La telemetría se evaluó y no se justifica.

**Pregunta probable:** "¿Diferencia entre SNMP y Syslog?" → Con SNMP el servidor **pregunta** el estado cada pocos minutos; con Syslog el equipo **avisa** cuando pasa algo. Son complementarios.

### 9. Troubleshooting — Churata, 1,5 min

**Qué decir:** el método de cinco pasos y el escenario E2 completo, señalando el diagrama:

> "Si falla Starlink, que está en San Juan del Oro, capa física, se interrumpen unos segundos de Internet y la VPN. Sigue funcionando la red local de la planta, el acopio y Juliaca. Lo detectamos con la alerta SNMP en Juliaca. El diseño lo cubre con la ruta flotante por 4G y los servicios locales; para resolverlo se revisa la antena y se llama al proveedor."

**Pregunta probable:** el docente señala otro punto del diagrama. Usar la misma frase con el escenario de la tabla de la página 3 (E1 a E15).

### 10. Costos y conclusión — Churata, 1,5 min

**Qué decir:** inversión de S/ 20 a 46 mil y S/ 550 a 1 200 al mes, todo como rangos de referencia (S). Es menos del 1 % de un año de ventas. Fases: antes de la cosecha, durante la primera campaña y crecimiento. Cerrar con la conclusión.

**Pregunta probable:** "¿De dónde salen los precios?" → Son rangos de referencia de tiendas peruanas y el precio de lista de Starlink (noviembre de 2025). Están marcados como supuesto y se confirman con cotizaciones.

---

## 3. Antes de entregar (miércoles 16, sin esperar a las 23:50)

- [ ] Abrir `Topologia-CAC-SJO-Iconos.drawio` en draw.io y revisar las tres páginas.
- [ ] Abrir `Presentacion-CAC-SJO.pptx` y comprobar que se ven el diagrama y las notas del orador.
- [ ] Si se hizo la entrevista, actualizar los supuestos confirmados (ver el registro).
- [ ] Subir el `.drawio` y el `.pptx` al aula virtual; otro integrante comprueba que se descargan bien.
- [ ] Ensayo cronometrado: 15 minutos como máximo.
