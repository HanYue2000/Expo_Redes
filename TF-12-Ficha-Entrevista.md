---
title: "Trabajo Final — Ficha de entrevista a la CAC San Juan del Oro"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, entrevista, levantamiento]
created: 2026-12-12
modified: 2026-12-12
node_size: 8
---

# Trabajo Final — Ficha de entrevista a la CAC San Juan del Oro

**Relacionadas:** [[TF-10-San-Juan-del-Oro|Análisis de San Juan del Oro]]

Esta nota define **qué datos pedir a la cooperativa y por qué**, y contiene la ficha para imprimir (`Ficha-Entrevista-SJO.pdf`). La regla es simple: **solo se pregunta lo que cambia una decisión del diseño**. Todo lo demás ya se sabe por fuentes públicas o se puede suponer.

**Contactos:** CAC San Juan del Oro, 958 337 794 · Oficina: Av. Manuel Núñez Butrón 460, Juliaca · Alternativa: CECOVASA, 965 446 673.

---

## 1. Límites de la entrevista

Estos límites definen cuántas preguntas caben y cómo deben estar escritas:

| Límite | Consecuencia para la ficha |
|---|---|
| **Unos 15 minutos**: es un favor que nos hacen | Como máximo **10 preguntas**, y las más importantes primero |
| Quien responde será **administrativo o gerente, no técnico** | Sin palabras técnicas (nada de VLAN, IP, CGNAT); se pregunta por lo que **ven y usan** |
| Puede ser **solo por teléfono** | Una versión corta de 5 preguntas (sección 5) |
| La cooperativa **no tiene por qué compartir datos sensibles** | Nada de claves, direcciones IP, costos internos ni datos de socios |
| Algunas respuestas serán "**no sé**" | Cada pregunta tiene un supuesto de respaldo: el trabajo no se detiene |

---

## 2. Qué datos necesitamos de verdad

Se revisó cada dato del diseño. **Decisión que cambia** indica qué parte de la red depende de la respuesta; **Si no lo obtenemos** es el supuesto que ya usamos; **Prioridad**:
- **1, imprescindible:** cambia la arquitectura.
- **2, útil:** cambia tamaños o argumentos.
- **3, opcional:** solo si sobra tiempo.

| N.º | Dato | Decisión que cambia | Si no lo obtenemos | Prioridad |
|---|---|---|---|---|
| D1 | Qué Internet hay **en el valle** y qué tan estable es | Tecnología WAN del valle, CGNAT y quién inicia la VPN | Starlink detrás de CGNAT (TF-03 §8) | **1** |
| D2 | Si hay **señal de celular** en el valle, y de qué operador | Si el respaldo 4G es posible | 4G, "por verificar" | **1** |
| D3 | Qué Internet hay **en Juliaca** | Si Juliaca puede recibir la VPN | Fibra de 100 Mbps con IP fija | **1** |
| D4 | **Cómo registran el acopio** y cómo llega a Juliaca | Servidor local en el valle y trabajo sin conexión (R2, M1) | Papel; 30 % sin comprobante (tesis, 2019) | **1** |
| D5 | **Personas con computadora** en cada sede | Tamaño de las VLAN y del VLSM | 23 en Juliaca y 6 en el valle (TF-02 §7) | **2** |
| D6 | **Cámaras** en cada sede | VLAN de CCTV y grabador | 12 y 8 | **2** |
| D7 | Si los socios **esperan en el acopio** y usarían Wi‑Fi | VLAN de Wi‑Fi para socios | Hasta 40 dispositivos | **2** |
| D8 | **Cortes de luz** en el valle | UPS y regulador | Frecuentes | **2** |
| D9 | **Quién arregla** la red o las computadoras | Gestión remota y monitoreo | Nadie fijo | **2** |
| D10 | **Meses de cosecha** | Fases de implementación y momento crítico | "Temporada de cosecha", sin meses | **3** |
| D11 | **El problema que más les molesta** | Argumento de la diapositiva de contexto ("según la cooperativa…") | Problemas de la tesis | **3** |

### 2.1 Lo que NO se pregunta y por qué

| Dato | Por qué no |
|---|---|
| Socios, fundación, certificaciones, compradores | Ya es público (web oficial, tesis): preguntarlo gasta tiempo |
| Marcas y modelos de sus equipos de red | Un administrativo no suele saberlo y no cambia el diseño: proponemos red nueva |
| Si su IP es fija o está detrás de CGNAT | No lo sabrán; se deduce del tipo de servicio (D1, D3) |
| Lo que pagan de Internet | Es un dato interno; usamos precios de mercado (TF-02 §8) |
| Programas de contabilidad | No cambia la red |
| Preparación para la EUDR | Es sensible y ya está documentada por el MIDAGRI (TF-10 §3) |
| Claves, direcciones IP, datos de socios | Nunca: son datos sensibles y no se necesitan |

---

## 3. Pedir la cita

> Buenos días. Somos estudiantes de Redes II de la Universidad Nacional de Juliaca. Como trabajo del curso diseñamos una **propuesta de red** para su cooperativa. ¿Podría darnos **15 minutos**, en su oficina o por teléfono, para unas preguntas generales? **No necesitamos claves ni datos de sus socios**, y al final les entregamos la propuesta sin costo.

Si no responden en un día, se envía un solo recordatorio. Después se sigue con los supuestos.

---

## 4. Ficha (para imprimir)

Es el contenido de `Ficha-Entrevista-SJO.pdf`. Las preguntas están en el orden de prioridad de la sección 2.

**Fecha:** ____ / 12 / 2026 · **Medio:** ☐ Visita ☐ Llamada
**Responde (nombre y cargo):** ______________________________
**¿Podemos nombrar a la cooperativa y citar su cargo en la exposición?** ☐ Sí ☐ Solo el cargo ☐ No

**1. Internet en San Juan del Oro** *(D1)*
¿Qué Internet tienen en la oficina de San Juan del Oro?
☐ Satelital (¿Starlink?) ☐ Por celular / módem ☐ Cable o fibra ☐ Antena de radio ☐ No tienen
¿Cada cuánto se corta? ☐ Casi nunca ☐ Cada semana ☐ Casi todos los días

**2. Señal de celular en San Juan del Oro** *(D2)*
☐ Buena ☐ Débil ☐ No hay — Operador: ☐ Movistar ☐ Claro ☐ Entel ☐ Bitel

**3. Internet en Juliaca** *(D3)*
☐ Fibra ☐ Cable ☐ Por celular — Operador: ____________

**4. Registro del acopio** *(D4)*
Cuando un socio vende su café, ¿dónde se anota? ☐ Cuaderno ☐ Excel ☐ Un sistema o programa
¿Cómo llega esa información a Juliaca? ☐ Se lleva en papel ☐ Correo o WhatsApp ☐ El sistema la envía

**5. Personas y equipos** *(D5, D6, D7)*

| | Juliaca | San Juan del Oro |
|---|---|---|
| Personas que trabajan con computadora | | |
| Cámaras de seguridad | | |
| ¿Los socios esperan en el local? ¿Usarían Wi‑Fi? | — | ☐ Sí ☐ No |

**6. Luz en San Juan del Oro** *(D8)*
¿Se corta la luz? ☐ Casi nunca ☐ A veces ☐ Seguido — ¿Tienen equipos de respaldo (UPS)? ☐ Sí ☐ No

**7. Soporte** *(D9)*
Cuando falla el Internet o una computadora, ¿quién lo arregla?
☐ Alguien de la cooperativa ☐ Un técnico externo ☐ La empresa de Internet ☐ Nadie fijo

**Si sobra tiempo:**

**8.** ¿En qué meses es más fuerte el acopio? ______________ *(D10)*

**9.** ¿Qué problema de comunicación o de computadoras les molesta más? ______________________ *(D11)*

**Cierre:** agradecer y confirmar a quién enviarle la propuesta.

---

## 5. Versión por teléfono (5 minutos)

Si solo se consigue una llamada corta, se hacen **solo las preguntas 1, 2, 4 y 5** (en la 5, solo el número de personas), más el permiso para citar. Son las que cambian la arquitectura.

---

## 6. Qué hacer con las respuestas

| Respuesta | Dónde se actualiza |
|---|---|
| Preguntas 1–3 (Internet) | TF-03 §8: confirmar Starlink, 4G y CGNAT, o cambiarlos |
| Pregunta 4 (acopio) | TF-10 §3 (P1) y §5.2 (M1) |
| Preguntas 5–6 (personas, cámaras, luz) | TF-02 §7 y TF-03 §6: recalcular VLSM si cambian mucho |
| Preguntas 7–9 | TF-10 §5.3 y la diapositiva de contexto |

**En la diapositiva:** "Dato confirmado con la CAC San Juan del Oro (cargo), __/12/2026". Lo que no se confirmó sigue marcado como **supuesto**.

> [!warning] Nunca
> Pedir claves, fotografiar etiquetas con contraseñas ni probar o escanear su red. Si al visitar ven equipos, se anotan solo lo que **se ve** (por ejemplo, "un módem y un router en la oficina").
