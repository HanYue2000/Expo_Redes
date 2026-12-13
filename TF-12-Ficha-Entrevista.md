---
title: "Trabajo Final — Ficha de entrevista a la CAC San Juan del Oro"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, entrevista, levantamiento]
created: 2026-12-12
modified: 2026-12-12
node_size: 8
---

# Trabajo Final — Ficha de entrevista a la CAC San Juan del Oro

**Relacionadas:** [[TF-10-San-Juan-del-Oro|Análisis de San Juan del Oro]]

Esta nota define **qué datos pedir a la cooperativa, para qué bloque de la rúbrica sirve cada uno** y qué supuesto se usa si no se obtiene. Al final está la ficha para imprimir (`Ficha-Entrevista-SJO.pdf`).

**Contactos:** CAC San Juan del Oro, 958 337 794 · Oficina: Av. Manuel Núñez Butrón 460, Juliaca · Alternativa: CECOVASA, 965 446 673.

## Índice

- [[#1. ¿Basta con la entrevista para hacer bien el trabajo?|1. ¿Basta con la entrevista para hacer bien el trabajo?]]
- [[#2. Límites de la entrevista|2. Límites de la entrevista]]
- [[#3. Qué datos se piden y para qué|3. Qué datos se piden y para qué]]
- [[#4. ¿Y los datos técnicos (protocolos, VLAN, IP)?|4. ¿Y los datos técnicos (protocolos, VLAN, IP)?]]
    - [[#4.1 Anexo técnico (solo si tienen técnico)|4.1 Anexo técnico (solo si tienen técnico)]]
- [[#5. Pedir la cita|5. Pedir la cita]]
- [[#6. Ficha (contenido del PDF)|6. Ficha (contenido del PDF)]]
- [[#7. Qué hacer con las respuestas|7. Qué hacer con las respuestas]]


---

## 1. ¿Basta con la entrevista para hacer bien el trabajo?

**La entrevista no es obligatoria**: la rúbrica acepta supuestos si se dicen claramente. Pero cada dato real **fortalece** un bloque. La tabla muestra, para cada bloque, qué ya tenemos y qué añade la entrevista.

| Bloque de la rúbrica | Lo que ya tenemos | Lo que añade la entrevista |
|---|---|---|
| Contexto y viabilidad (1) | Empresa real, socios, volumen, problemas documentados, costos de mercado (TF-02, TF-10) | Locales reales, costo actual del Internet, problema principal en palabras de la cooperativa (P4, P5, P16) |
| Arquitectura y direccionamiento (2) | Diseño completo con supuestos de usuarios (TF-03) | Personas, equipos, cámaras y la **red de hoy** para el "antes y después" (P9, P10) |
| WAN (1) | Starlink, 4G, CGNAT y VPN como supuestos razonados | **Qué Internet hay de verdad** en cada sede y cuántos locales hay que unir (P1–P4) |
| Seguridad (2) | Zonas y matriz de acceso (TF-03 §10) | Si el Wi‑Fi se comparte con visitas y si hay usuarios propios (P11, P12) |
| Servicios (1) | DHCP, DNS, NAT, CGNAT (TF-03 §11) | Qué sistemas usan y dónde guardan sus archivos (P6–P8) |
| Administración y monitoreo (1) | SNMP, Syslog y monitoreo (TF-03 §11) | Quién da soporte y si hay cortes de luz (P13, P14) |
| Defensa individual (12) | TF-05, TF-07 | Escenarios **reales** de falla: "¿qué pasa si se corta la luz en el valle en plena cosecha?" |

**Conclusión:** sin entrevista, el trabajo puede salir **bien** (con supuestos explícitos). Con la entrevista sale **mejor**, sobre todo en contexto, WAN y defensa, porque los datos de "la red de hoy" casi nadie los tiene.

---

## 2. Límites de la entrevista

| Límite | Consecuencia para la ficha |
|---|---|
| **Unos 20 minutos** | 16 preguntas, casi todas de marcar. Se pueden responder rápido |
| Responde un **administrativo o gerente, no un técnico** | Sin palabras técnicas: se pregunta por lo que **ven y usan** |
| Puede ser **solo una llamada** | Las preguntas con ★ son la versión de 5 minutos |
| **Datos sensibles** | Nunca claves, direcciones IP, nombres de usuario ni datos de socios |
| Respuestas "**no sé**" | Cada pregunta tiene un supuesto de respaldo (sección 3) |

---

## 3. Qué datos se piden y para qué

**Decisión que cambia** dice qué parte del diseño depende de la respuesta; **Si no lo obtenemos** es el supuesto actual. ★ marca las preguntas imprescindibles.

| P | Dato | Bloque | Decisión que cambia | Si no lo obtenemos |
|---|---|---|---|---|
| ★1 | Internet en San Juan del Oro y cada cuánto se corta | WAN | Tecnología del valle, CGNAT, quién inicia la VPN | Starlink detrás de CGNAT |
| ★2 | Señal de celular en el valle y operador | WAN | Si el respaldo 4G es posible | 4G "por verificar" |
| ★3 | Internet en Juliaca y operador | WAN | Si Juliaca puede recibir la VPN | Fibra de 100 Mbps con IP fija |
| ★4 | **Cuántos locales tienen** (oficinas, acopios, almacenes) y dónde | WAN / contexto | Número de sedes a conectar | 2 sedes; otros acopios como crecimiento |
| 5 | Pago mensual aproximado por Internet | Viabilidad | Costo actual frente al propuesto | Precios de mercado (TF-02 §8) |
| ★6 | Cómo registran el acopio y cómo llega a Juliaca | Servicios / contexto | Servidor local y trabajo sin conexión | Papel; 30 % sin comprobante (2019) |
| 7 | Si usan sistemas por Internet o videollamadas | Servicios / WAN | Ancho de banda y servicios en la nube | Correo y videollamadas (TF-03 §8.4) |
| 8 | Dónde guardan los archivos importantes y si hacen copias | Servicios / seguridad | NAS y copias entre sedes | Sin copias organizadas |
| ★9 | Personas con computadora, impresoras y cámaras por sede; Wi‑Fi para socios | Arquitectura | Tamaño de VLAN y VLSM | Tablas de TF-02 §7 |
| 10 | Qué aparatos de red hay hoy (lo que se ve) | Arquitectura | Diagrama del "antes" | "Solo el módem del operador" |
| 11 | Si el Wi‑Fi de la oficina lo usan también visitas o socios | Seguridad | Justifica separar el Wi‑Fi de invitados | Wi‑Fi compartido |
| 12 | Si cada trabajador tiene su propio usuario en la computadora | Seguridad | Cuentas personales y registro de cambios | Usuarios compartidos |
| 13 | Quién arregla las fallas | Administración | Gestión remota y monitoreo | Nadie fijo |
| 14 | Cortes de luz y UPS en el valle | Disponibilidad | UPS y regulador | Cortes frecuentes |
| 15 | Meses de acopio más fuerte | Contexto | Fases y momento crítico | Sin meses concretos |
| 16 | Problema que más les molesta | Contexto | Frase para la diapositiva | Problemas de la tesis |

**No se pregunta:** datos públicos (socios, certificaciones, compradores), marcas o modelos de equipos (no lo sabrán y no cambia la propuesta), si la IP es fija (se deduce de P1 y P3), ni nada sensible.

---

## 4. ¿Y los datos técnicos (protocolos, VLAN, IP)?

**No se le piden al administrativo**, por tres razones:

1. **Los protocolos los elige el diseñador, no el cliente.** La rúbrica evalúa **vuestra elección y su justificación** (por qué IPsec, por qué VLAN, por qué rutas estáticas), no lo que la cooperativa tenga hoy.
2. **Un administrativo no los conoce**, y preguntárselos solo produce respuestas "no sé".
3. **La configuración actual es sensible** (direcciones, claves, puertos) y una cooperativa no debe compartirla con desconocidos.

**Cómo se pasa de sus respuestas a los protocolos:** la entrevista da las **necesidades** y vosotros las **traducís** a tecnología. Esa traducción es lo que se defiende:

| Respuesta de la cooperativa | Decisión técnica que justifica | Norma |
|---|---|---|
| P1: Internet satelital o por celular en el valle | Dirección detrás de CGNAT → la VPN la inicia el valle, con NAT-T | RFC 6598, RFC 7296 (IKEv2), RFC 3948 |
| P3: fibra en Juliaca | IP pública fija → Juliaca recibe la VPN | RFC 4301 (IPsec) |
| P4: número de locales | Número de túneles; rutas estáticas o, si hubiera muchas sedes, OSPF | RFC 2328 (OSPF), solo si se justifica |
| P9: personas y cámaras | VLAN por función y VLSM | IEEE 802.1Q, RFC 1918 |
| P11: Wi‑Fi compartido con visitas | VLAN de invitados y ACL | IEEE 802.1Q, IEEE 802.11 |
| P12: usuarios compartidos | Cuentas personales y registro de eventos | RFC 5424 (Syslog) |
| P13: nadie fijo da soporte | Monitoreo remoto y hora sincronizada | SNMPv3 (RFC 3411–3418), NTP (RFC 5905) |
| P6–P8: registro y archivos | Servidor local, DHCP, DNS y copias | RFC 2131 (DHCP), RFC 1035 (DNS) |

### 4.1 Anexo técnico (solo si tienen técnico)

Si en P13 responden que **alguien de la cooperativa o un técnico externo** se ocupa de la red, se le pueden hacer estas preguntas (página 3 del PDF). Son técnicas pero **no sensibles**: nada de direcciones, claves ni configuraciones.

| T | Pregunta | Para qué |
|---|---|---|
| T1 | ¿El Internet del valle tiene IP pública o va detrás de CGNAT? | Confirma quién inicia la VPN |
| T2 | ¿Las sedes están conectadas entre sí hoy (VPN, acceso remoto, nada)? | Diagrama del "antes" |
| T3 | ¿Usan VLAN o la red es una sola para todo? | Justifica la segmentación |
| T4 | ¿Quién reparte las direcciones (DHCP): el módem del operador, un router o un servidor? | Diseño de servicios |
| T5 | ¿Las cámaras son IP o analógicas? ¿Graban en un DVR/NVR? | VLAN de CCTV y grabador |
| T6 | ¿Qué cableado hay (categoría del cable)? ¿Hay gabinete o rack? | Viabilidad de la instalación |
| T7 | ¿Tienen algún monitoreo o se enteran de las fallas cuando alguien avisa? | Justifica SNMP y Syslog |
| T8 | ¿Qué es lo que más falla técnicamente? | Escenarios reales para el troubleshooting |

---

## 5. Pedir la cita

> Buenos días. Somos estudiantes de Redes II de la Universidad Nacional de Juliaca. Como trabajo del curso diseñamos una **propuesta de red** para su cooperativa. ¿Podría darnos **20 minutos**, en su oficina o por teléfono, para unas preguntas generales? **No necesitamos claves ni datos de sus socios**, y al final les entregamos la propuesta sin costo.

Si no responden en un día, se envía un solo recordatorio. Después se sigue con los supuestos.

---

## 6. Ficha (contenido del PDF)

**A. Sedes e Internet** — ★1 Internet en San Juan del Oro y cortes · ★2 Señal de celular · ★3 Internet en Juliaca · ★4 Locales que tiene la cooperativa · 5 Pago mensual

**B. Cómo trabajan** — ★6 Registro del acopio · 7 Sistemas por Internet y videollamadas · 8 Archivos y copias

**C. Personas y equipos** — ★9 Tabla por sede · 10 Aparatos de red que hay hoy

**D. Seguridad y soporte** — 11 Wi‑Fi compartido · 12 Usuarios propios · 13 Quién arregla · 14 Luz y UPS

**E. Si sobra tiempo** — 15 Meses de acopio · 16 Problema principal

**Anexo técnico** (página 3, solo si hay técnico) — T1 a T8

---

## 7. Qué hacer con las respuestas

| Respuestas | Dónde se actualiza |
|---|---|
| P1–P4 | TF-03 §8 (WAN) y el diagrama: confirmar o cambiar Starlink, 4G, CGNAT y número de sedes |
| P5 | TF-02 §8: costo actual frente al propuesto |
| P6–P8 | TF-10 §3 y §5.2; TF-03 §11 (servicios y copias) |
| P9–P10 | TF-02 §7 y TF-03 §6 (VLSM); una diapositiva "antes y después" |
| P11–P14 | TF-03 §10 (seguridad) y TF-10 §5.3; nuevos escenarios en TF-05 |
| P15–P16 | Diapositiva de contexto |
| T1–T8 | TF-03 (WAN, VLAN, servicios), diagrama del "antes" y TF-05 (escenarios reales) |

**En la diapositiva:** "Dato confirmado con la CAC San Juan del Oro (cargo), __/12/2026". Lo que no se confirmó sigue marcado como **supuesto**.

> [!warning] Nunca
> Pedir claves, fotografiar etiquetas con contraseñas ni probar o escanear su red. Si al visitar ven equipos, se anota solo lo que **se ve** (por ejemplo, "un módem y un router en la oficina").
