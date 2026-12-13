---
title: "Trabajo Final — Propuestas de empresa: investigación y viabilidad"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, contexto, viabilidad, investigacion]
created: 2026-12-10
modified: 2026-12-12
node_size: 8
---

# Trabajo Final — Propuestas de empresa: investigación y viabilidad

**Relacionadas:** [[TF-01-Analisis-Rubrica|Análisis de la rúbrica]] · [[TF-03-Diseno-Red|Diseño de la red]] · [[TF-09-Fuentes-Herramientas|Fuentes]] · [[TF-10-San-Juan-del-Oro|Análisis de San Juan del Oro]]

Esta nota responde a la pregunta **¿para qué empresa real diseñamos la red y es viable?** Se buscó como pidió el docente: primero en Juliaca, luego en Puno y por último en el resto del país. Quedaron **dos finalistas**: **CAC San Juan del Oro** y **CECOVASA**. La regla de decisión (sección 5) ya se resolvió: la web oficial de San Juan del Oro confirma su oficina en Juliaca, así que **la elegida es la CAC San Juan del Oro**. Su análisis completo está en [[TF-10-San-Juan-del-Oro|TF-10]].

## Índice

- [[#1. Método|1. Método]]
- [[#2. Contexto: el café en Puno|2. Contexto: el café en Puno]]
- [[#3. Candidatas descartadas|3. Candidatas descartadas]]
- [[#4. Las dos finalistas|4. Las dos finalistas]]
    - [[#4.1 CAC San Juan del Oro Ltda. (cooperativa de productores)|4.1 CAC San Juan del Oro Ltda. (cooperativa de productores)]]
    - [[#4.2 CECOVASA (central de cooperativas)|4.2 CECOVASA (central de cooperativas)]]
    - [[#4.3 Comparación de las finalistas|4.3 Comparación de las finalistas]]
- [[#5. Recomendaciones|5. Recomendaciones]]
    - [[#5.1 Regla de decisión|5.1 Regla de decisión]]
    - [[#5.2 Qué hacer, en orden|5.2 Qué hacer, en orden]]
- [[#6. Viabilidad (vale para las dos finalistas)|6. Viabilidad (vale para las dos finalistas)]]
    - [[#6.1 Técnica: ¿se puede conectar?|6.1 Técnica: ¿se puede conectar?]]
    - [[#6.2 Económica: ¿se puede pagar?|6.2 Económica: ¿se puede pagar?]]
    - [[#6.3 Organizativa y operativa|6.3 Organizativa y operativa]]
    - [[#6.4 Dificultad|6.4 Dificultad]]
- [[#7. Necesidades de cada sede|7. Necesidades de cada sede]]
    - [[#7.1 Juliaca — sede central|7.1 Juliaca — sede central]]
    - [[#7.2 Valle — acopio (San Juan del Oro)|7.2 Valle — acopio (San Juan del Oro)]]
- [[#8. Equipos y costos|8. Equipos y costos]]
    - [[#8.1 Lista de equipos|8.1 Lista de equipos]]
    - [[#8.2 Internet mensual|8.2 Internet mensual]]
- [[#9. Datos por verificar|9. Datos por verificar]]
- [[#10. Fuentes|10. Fuentes]]

> [!info] Investigación del 12/12/2026
> Un dato marcado **"por verificar"** viene de una sola fuente no oficial o es antiguo. La rúbrica exige distinguir lo **real** de lo **supuesto**.

---

## 1. Método

Cada empresa pasa primero cuatro **filtros**. Si falla uno, queda descartada:

| Filtro | Pregunta | Por qué elimina |
|---|---|---|
| F1. Sector | ¿Es una cooperativa productora de café? | Es el tema 09 de la rúbrica |
| F2. Varias sedes | ¿Necesita unir sedes alejadas? | Sin eso no hay bloque WAN (VPN, CGNAT) |
| F3. Red propia | ¿Decide su propia red? | El docente pidió "ofrecerle una red"; una franquicia ya la tiene impuesta |
| F4. Datos | ¿Hay información pública que la respalde? | Sin datos, todo serían supuestos |

Las empresas que pasan se puntúan de **1 a 3** en siete criterios. Cada uno sale de la rúbrica o del docente:

1. **Cercanía:** si está en Juliaca.
2. **Tema:** si es una cooperativa productora.
3. **Necesidad de red:** si necesita todos los bloques de la rúbrica.
4. **Información verificable.**
5. **Tamaño manejable:** si cabe en 10 diapositivas.
6. **Vínculo con "Cafeteleria":** si tuesta café o tiene marca o cafetería.
7. **Contacto:** si podemos confirmar datos con ella.

---

## 2. Contexto: el café en Puno

- **Dónde se produce:** en los valles de Tambopata e Inambari (provincia de Sandia), entre 800 y 2 059 m s. n. m. Son cerca del **2 % del café del Perú**. Fuentes: web de CECOVASA; Agraria.pe (2016).
- **Calidad:** **Tunki** fue elegido mejor café especial del mundo (SCAA, 2010), y el café de Sandia ganó medallas en París en 2025 y 2026.
- **Pocas cooperativas exportan:** de las 77 cooperativas cafetaleras exportadoras del país, **solo 2 son de Puno**. Fuente: Agraria.pe (2026).
- **Problema productivo:** la roya amarilla y el avance de la coca hundieron la producción. CECOVASA pasó de 120 000 quintales (2011) a 10 000 (2018). Fuente: El Comercio (2019).
- **Problema de conectividad:** la red regional de fibra de Puno (PRONATEL) **no está operativa**: sigue "en despliegue" y está bloqueada por litigios. Fuentes: PRONATEL; Ruwamux (2026).

**Frase para la diapositiva:** café de calidad mundial, producido lejos de la ciudad y **sin la conectividad pública prometida**. Ese es el problema que resuelve nuestra red.

---

## 3. Candidatas descartadas

Cada fila es una empresa evaluada. **Nivel** indica si es local, regional o nacional; **Dato clave** resume lo encontrado; **Por qué se descarta** dice qué filtro o criterio falla.

| Empresa | Nivel | Dato clave (fuente) | Por qué se descarta |
|---|---|---|---|
| Warakero (Biofoods & Aromas Peruanas E.I.R.L.) | Local | Microempresa de Juliaca: 5 trabajadores; procesa café de San Gabán (informe UNAJ, 2025) | **F2:** una sola sede; su red sería trivial |
| Café Quispe | Local | Planta en Jr. Alcón 517 (Juliaca) y finca en San Gabán; 14 trabajadores (informe UNAJ, 2025) | Pasa los filtros con dudas, pero su red es demasiado simple (16/21) |
| Starbucks Juliaca | Local | Real Plaza, desde enero de 2024; la opera Delosi (La República, 2024) | **F3:** la red la impone la cadena |
| Cooperativas base (Inambari, San Jorge…) | Regional | Inambari: 266 familias en Alto Inambari (Agraria.pe, 2026) | **F2:** solo están en el valle; venden a través de CECOVASA |
| Norandino | Nacional | Primera cooperativa exportadora del país, en Piura (Agraria.pe, 2025) | No es local y es demasiado grande (12/21) |
| Perales Huancaruna (Altomayo) | Nacional | Mayor exportadora del país: US$ 160,5 millones (Gestión, 2025) | Empresa privada, no cooperativa; no es local (11/21) |

**Conclusión:** en Juliaca **no hay una empresa pequeña que sirva**. Las dos que sí sirven tienen un pie en Juliaca y otro en la selva.

---

## 4. Las dos finalistas

### 4.1 CAC San Juan del Oro Ltda. (cooperativa de productores)

Es una **cooperativa de primer grado**: sus socios son directamente los productores. Casi todos los datos salen de una **tesis de la UPeU (2023)** sobre su campaña de 2019.

| Dato | Valor | Estado |
|---|---|---|
| Fundación | 7 de enero de 1961, en San Juan del Oro | Confirmado (tesis) |
| Socios | 1 200, en Putina Punco, San Juan del Oro, Yanahuaya y Alto Inambari | Confirmado para 2019 |
| Peso en la región | Única cooperativa de primer grado que exportaba café desde Puno; **60 % del volumen regional** (2019) | Confirmado para 2019 |
| Instalaciones | Centros de acopio, almacenes, planta y oficinas administrativas | Confirmado (tesis) |
| Cadena logística | Acopios → acopio central → **valle a Juliaca** → Lima → Callao | Confirmado (tesis) |
| **Necesidad documentada** | **El 30 % de las compras de acopio no tenía comprobante**; la tesis recomienda mejorar el sistema de acopio | Confirmado (tesis) |
| RUC y domicilio | 20114942937; Av. Agricultura prolongación s/n, San Juan del Oro | **Por verificar** en SUNAT |
| Oficina en Juliaca | Av. Manuel Núñez Butrón 460 (web oficial cacsanjuandeloro.org + registros de exportación) | **Confirmado** (falta el anexo en SUNAT) |
| Relación con CECOVASA | Era base en 2016; hoy no figura entre sus 8 bases | Por verificar |

**A favor:**
- Las dos sedes del diseño podrían ser **reales**.
- La necesidad de la red está **documentada** por una fuente académica.
- El diagrama y TF-03 ya usan "SJO", así que **casi no hay que cambiar nada**.

**En contra:**
- Su sede principal está en Sandia, no en Juliaca.
- Los datos son de 2019.
- No tiene web, así que es difícil de contactar.

### 4.2 CECOVASA (central de cooperativas)

La **Central de Cooperativas Agrarias Cafetaleras de los Valles de Sandia** es una **cooperativa de segundo grado**: agrupa a 8 cooperativas base.

| Dato | Valor | Estado |
|---|---|---|
| Sede central | Oficina administrativa y comercial en **Juliaca**: Urb. Taparachi, km 3 de la salida a Puno | Confirmado (web oficial, LinkedIn) |
| Planta de tostado | En Juliaca desde 2017; financiada por la UE, la CAN y la Municipalidad de Sandia | Confirmado (Agraria.pe, 2018) |
| Bases | Charuyo, San Jorge, San Ignacio, Unión Azata, Inambari, Túpac Amaru, San Isidro, Valle Grande | Confirmado (web oficial) |
| Productores | Entre 4 500 y 6 000, según la fuente y el año | Usar "unos 5 000" |
| Marcas | Tunki y Quechua (tostado y molido) | Confirmado (web oficial) |
| Proyecto de cafetería | Cafetería de especialidad en Puno (plan de 2019) | No se sabe si se abrió |
| Otras sedes | Oficina comercial en Lima | Confirmado (web oficial) |
| Contacto | cecovasa.com · central 965 446 673 · ggeneral@cecovasa.com | Confirmado (web oficial) |
| RUC | 20118578415 | **Por verificar** en SUNAT |
| Acopio propio en el valle | No se encontró | **Supuesto** en el diseño |

**A favor:**
- Es **local** (sede en Juliaca), con información pública y fácil de contactar.
- Encaja con "Cafeteleria": tostado, marcas propias y plan de cafetería.

**En contra:**
- La sede del valle sería un **supuesto**.
- Es grande, así que habría que acotar el alcance.

### 4.3 Comparación de las finalistas

| Criterio | San Juan del Oro | CECOVASA |
|---|---|---|
| Cercanía | 2 (3 si se confirma la oficina en Juliaca) | 3 |
| Tema | 3 | 3 |
| Necesidad de red | 3 (documentada) | 3 |
| Información verificable | 2 | 3 |
| Tamaño manejable | 3 | 2 |
| Vínculo con "Cafeteleria" | 1 | 3 |
| Contacto | 1 | 3 |
| **Total (sobre 21)** | **15 (16 con la oficina)** | **20** |

**Lectura:** CECOVASA gana en puntos. Pero San Juan del Oro gana en lo que más pesa en la **defensa técnica**: con ella, **las dos sedes son reales** y la necesidad está **documentada**. Por eso la decisión depende de si su oficina en Juliaca existe.

---

## 5. Recomendaciones

### 5.1 Regla de decisión

> [!success] Cómo decidir
> - **Si la CAC San Juan del Oro tiene un local registrado en Juliaca** → elegir **San Juan del Oro**. CECOVASA aparece en el contexto como la central de la zona.
> - **Si no lo tiene** → elegir **CECOVASA**. Los datos de San Juan del Oro se usan como referencia de cómo funciona el acopio.
>
> En los dos casos **el diseño de red no cambia**: es una sede en Juliaca con fibra y una sede en el valle con enlace satelital o 4G y CGNAT.

**Resultado (12/12/2026):** la web oficial de la cooperativa da como dirección Av. Manuel Núñez Butrón 460 (Juliaca) → **se elige San Juan del Oro**.

### 5.2 Qué hacer, en orden

1. **Hoy:** entrar en la **Consulta RUC de SUNAT** (e-consultaruc.sunat.gob.pe).
   - Buscar el RUC **20114942937** y pulsar **"Establecimientos anexos"**: si aparece una dirección en Juliaca, la oficina existe.
   - Buscar también el **20118578415** (CECOVASA) para confirmar su RUC.
   - Guardar capturas de pantalla: sirven como fuente en la diapositiva.
2. **Decidir la empresa como muy tarde el domingo 13**, para tener tiempo de actualizar el diagrama y las diapositivas antes del miércoles 16.
3. **Llamar a CECOVASA** (965 446 673), sea cual sea la elegida, y hacer tres preguntas:
   - ¿San Juan del Oro sigue siendo base de la central?
   - ¿Qué Internet usan en el valle?
   - ¿Cuántas personas trabajan en Juliaca?

   Un solo dato confirmado ("dato confirmado con la empresa el día…") vale más que diez supuestos.
4. **Usar la tesis de la UPeU como prueba principal de la necesidad.** El "30 % de compras sin comprobante" justifica registrar el acopio en tiempo real. Pongan la cita en la diapositiva de contexto.
5. **Mostrar el embudo de selección en una sola diapositiva:** 8 empresas → filtros → 2 finalistas → regla de decisión. Responde de antemano a "¿por qué esa empresa?".
6. **Preparar la respuesta a "¿por qué no la otra?"**, usando la tabla de la sección 4.3.
7. **Etiquetar cada número** en las diapositivas como "Fuente: …" o "Supuesto". Nunca presentar un supuesto como real.

---

## 6. Viabilidad (vale para las dos finalistas)

Las dos finalistas tienen la misma geografía (Juliaca ↔ valle de Sandia) y un tamaño parecido, así que el análisis es común.

### 6.1 Técnica: ¿se puede conectar?

- **Juliaca:** hay fibra de varios operadores. Se contrata **fibra empresarial con IP pública fija**, porque Juliaca recibe la VPN.
- **Valle:** no hay fibra pública operativa. El enlace realista es **Starlink como principal y 4G como respaldo**, si hay señal. Estos servicios suelen entregar la dirección detrás de **CGNAT**, así que **la VPN la inicia el valle**.
- **Consecuencia de diseño:** el acopio debe **seguir funcionando sin conexión** y sincronizar después.

### 6.2 Económica: ¿se puede pagar?

Se usan supuestos conservadores: 10 000 quintales al año (el peor año de CECOVASA), unos US$ 197 por quintal (tesis UPeU, 2019) y S/ 3,70 por dólar. Con eso, un quintal vale unos **S/ 730**.

| Concepto | Monto | Equivale a |
|---|---|---|
| Inversión en la red (dos sedes) | S/ 15 000 – 35 000 | 20 a 48 quintales: **menos del 0,5 %** de una mala campaña |
| Conexión mensual | S/ 550 – 1 200 | 1 a 2 quintales al mes |

**Conclusión:** la red es viable. Además ataca un costo real: en San Juan del Oro, la administración era el **53,8 %** del costo por quintal y el 30 % del acopio no tenía comprobante.

### 6.3 Organizativa y operativa

- **Quién aprueba:** el Consejo de Administración y, si la inversión es grande, la asamblea de delegados.
- **Financiamiento:** ya existe. La planta de CECOVASA la financiaron la UE, la CAN y el municipio, y Agrobanco y el MIDAGRI la apoyan desde 2026.
- **Sin área de TI conocida:** el diseño debe poder administrarlo **una sola persona desde Juliaca**.
- **Distancia:** hay unas 8 horas o más hasta el valle (Rome2Rio; La República, 2020). Se necesitan **gestión remota y respaldo automático**.
- **Energía y clima:** cortes de luz y desbordes de ríos (Andina informó 238 viviendas dañadas en San Juan del Oro). Se necesitan **UPS, regulador** y equipos en un lugar protegido.

### 6.4 Dificultad

**Nivel** es qué tan difícil es; la última columna dice qué parte del diseño lo resuelve.

| Aspecto | Nivel | Qué lo resuelve en el diseño |
|---|---|---|
| Conectividad del valle | Alta | VPN iniciada desde el valle, respaldo y trabajo sin conexión |
| Acceso físico | Alta | Gestión remota (SSH, SNMPv3, Syslog) |
| Energía y clima | Media | UPS, regulador y ubicación protegida |
| Personal técnico | Media | Diseño simple y monitoreo centralizado |
| Costo | Baja | Equipos de gama PYME |

---

## 7. Necesidades de cada sede

Las cantidades son **supuestos razonables**, porque ninguna de las dos empresas publica su número de empleados. La columna **Base real** dice qué dato público sostiene que esa área existe.

### 7.1 Juliaca — sede central

| Área | Usuarios / equipos | Qué necesita de la red | Base real |
|---|---|---|---|
| Gerencia y administración | 15 personas | Contabilidad, socios, reportes del acopio | Gerencia y consejos (ambas empresas) |
| Comercial y exportación | 8 personas | Correo, videollamadas, documentos de exportación | Exportan a EE. UU., Europa y Asia |
| Calidad (y tostado, si es CECOVASA) | 8 equipos | Registro de muestras de cata y de producción | Laboratorio de calidad / planta de tostado |
| Servidores | 4 equipos | Archivos, copias de seguridad, monitoreo | Supuesto de diseño |
| Cámaras | 12 | Vigilar el almacén y los accesos | Supuesto |
| Wi‑Fi de visitantes | Hasta 40 | Solo Internet | Asambleas de delegados |
| Equipos de red | 6 | Administración segura | Supuesto de diseño |

### 7.2 Valle — acopio (San Juan del Oro)

| Área | Usuarios / equipos | Qué necesita de la red | Base real |
|---|---|---|---|
| Administración del acopio | 6 personas | Registrar las compras y enviarlas a Juliaca | Tesis UPeU: oficinas y responsable de acopio |
| Recepción y pesado | 8 equipos (PC, balanzas, medidores de humedad) | Registrar cada entrega. **Función crítica en cosecha** | El 30 % de las compras sin comprobante |
| Cámaras | 8 | Vigilar el almacén y la balanza | Supuesto |
| Wi‑Fi de productores | Hasta 40 | Internet básico, aislado | Supuesto |
| Equipos de red | 4 | Administración desde Juliaca | Distancia de 8 h o más |

---

## 8. Equipos y costos

**Criterio:** gama PYME en cada sede: un router con firewall y VPN, switches administrables con PoE y Wi‑Fi 6. Si preguntan por la marca: Cisco o Huawei son más caros pero siguen la lógica del curso; MikroTik es barato y potente pero exige saber manejarlo; TP-Link Omada o Ubiquiti son baratos para switches y Wi‑Fi.

### 8.1 Lista de equipos

Los precios son **rangos de referencia** por unidad. Antes de exponer, consigan al menos una cotización peruana para los equipos principales.

| Código | Equipo | Cant. | Rango (S/) |
|---|---|---|---|
| JUL-RT-01 | Router con firewall y VPN | 1 | 900 – 2 500 |
| JUL-LTE-01 | Router 4G de respaldo | 1 | 250 – 700 |
| JUL-SW-CORE-01 | Switch de 24 puertos, PoE | 1 | 1 200 – 3 000 |
| JUL-SW-ACC-01 | Switch de 24 puertos | 1 | 600 – 1 500 |
| JUL-AP-01 a 03 | Wi‑Fi 6 | 3 | 300 – 800 |
| JUL-SRV-01 | Mini-PC de monitoreo | 1 | 1 500 – 3 000 |
| JUL-NAS-01 | NAS de copias de seguridad | 1 | 1 200 – 2 500 |
| JUL-NVR-01 | Grabador de 16 canales | 1 | 600 – 1 500 |
| — | UPS de Juliaca | 1 | 800 – 1 800 |
| SJO-RT-01 | Router con firewall y VPN | 1 | 900 – 2 500 |
| SJO-SAT-01 | Kit Starlink Estándar | 1 | 1 200 (precio de lista, nov. 2025) |
| SJO-LTE-01 | Router 4G con antena externa | 1 | 300 – 900 |
| SJO-SW-01 | Switch de 24 puertos, PoE | 1 | 1 200 – 3 000 |
| SJO-AP-01 y 02 | Wi‑Fi 6 (uno de exterior) | 2 | 400 – 1 200 |
| SJO-NVR-01 | Grabador de 8 canales | 1 | 400 – 1 000 |
| — | UPS y regulador del valle | 1 | 600 – 1 500 |

### 8.2 Internet mensual

| Sede | Servicio | S/ al mes | Fuente |
|---|---|---|---|
| Juliaca | Fibra de 100 Mbps con IP pública fija | 250 – 600 | Supuesto (cotizar) |
| Juliaca | Datos 4G de respaldo | 50 – 120 | Supuesto |
| Valle | Starlink residencial / prioritario | 193 / desde 335 | Mercado Negro; Peru Retail |
| Valle | Datos 4G de respaldo | 50 – 120 | Supuesto (verificar la señal) |

**Total:** inversión de **S/ 15 000 – 35 000** y conexión de **S/ 550 – 1 200 al mes** (supuestos).

---

## 9. Datos por verificar

La tabla dice qué comprobar, cómo hacerlo y qué cambia si el dato resulta distinto.

| Dato | Cómo | Si resulta distinto… |
|---|---|---|
| **Local de San Juan del Oro en Juliaca** | SUNAT → RUC 20114942937 → "Establecimientos anexos" | **Decide la empresa** (sección 5.1) |
| RUC de CECOVASA | SUNAT → 20118578415 | Corregir la ficha |
| Si San Juan del Oro sigue en CECOVASA | Llamar a CECOVASA | Ajustar el texto del contexto |
| Qué Internet usan hoy en el valle | Llamada | Si ya usan Starlink, el diseño queda confirmado |
| Señal 4G en el valle | Mapas de cobertura de los operadores y de OSIPTEL | Si no hay señal, el respaldo pasa a ser un segundo satélite o trabajar sin conexión |
| Precio de Starlink | starlink.com | Actualizar el presupuesto |

---

## 10. Fuentes

Las marcadas con ★ son las imprescindibles para la exposición.

**Finalistas**
- ★ Tesis UPeU (2023), CAC San Juan del Oro: https://repositorio.upeu.edu.pe/bitstreams/2877a022-6ab3-4f09-b0fd-efc80f9b3dc0/download
- RUC de San Juan del Oro (agregador): https://tramitesperu.com/empresas/coop-agraria-cafetalera-san-juan-del-oro-20114942937/
- ★ Web de CECOVASA: https://cecovasa.com/ · bases: https://cecovasa.com/eleccion-de-consejos-directivos/ · 2026: https://cecovasa.com/midragri-y-agrobanco/
- CECOVASA en LinkedIn (sede en Juliaca): https://pe.linkedin.com/company/cecovasa
- RUC de CECOVASA (directorio): https://www.perumarketplace.com/es/tienda/inicio/cecovasa
- ★ Planta de tostado: https://agraria.pe/noticias/cecovasa-proyecta-incrementar-sus-exportaciones-en-30-con-el-15762
- Volúmenes y bases (2016): https://agraria.pe/noticias/cecovasa-exportaria-30-mil-quintales-de-cafe-verde-11079
- Marcas y plan de cafetería: https://elcomercio.pe/peru/puno/caficultores-puno-relanzan-cafe-tunki-noticia-608664/

**Descartadas**
- Warakero: https://portal.unaj.edu.pe/sites/default/files/proyeccion-social-informes2026/InfoFinalProyLOS%20EX-PRESSOS%20AR%C3%81BICOS2025.pdf
- Café Quispe: https://portal.unaj.edu.pe/sites/default/files/proyeccion-social-informes2026/InfoFinalProySUMAQ%20KAFEKAO2025.pdf
- Starbucks Juliaca: https://larepublica.pe/nota-de-prensa/2024/01/24/starbucks-expande-su-presencia-en-peru-con-la-primera-tienda-en-juliaca-798624
- CAC Inambari: https://agraria.pe/noticias/cafe-puneno-conquista-paris-con-nueve-medallas-42803
- Norandino: https://agraria.pe/noticias/norandino-se-posiciono-como-la-primera-cooperativa-exportado-38473
- Ranking de exportadoras: https://gestion.pe/economia/empresas/quienes-dominan-la-exportacion-de-cafe-en-peru-estas-son-las-principales-empresas-noticia/

**Contexto y conectividad**
- Cooperativas exportadoras por región: https://agraria.pe/noticias/con-mas-del-50-cajamarca-y-junin-lideran-el-numero-de-cooper-41622
- ★ Red regional de Puno: https://www.pronatel.gob.pe/sproyectos/proy_regional_puno.html
- Redes regionales bloqueadas (2026): https://www.ruwamux.com/post/las-redes-regionales-de-fibra-%C3%B3ptica-en-per%C3%BA-infraestructura-desplegada-burocracia-detenida-y-el-c
- Precios de Starlink: https://www.infobae.com/tecno/2025/11/22/starlink-baja-los-precios-de-sus-kit-mini-y-estandar-en-peru/ · https://www.peru-retail.com/starlink-baja-un-50-el-precio-de-su-servicio-de-internet-satelital-en-peru-cuanto-cuesta/
- Acceso y clima: https://larepublica.pe/sociedad/2020/02/23/puno-en-sandia-pacientes-son-evacuados-a-pie-debido-a-danos-en-la-via-lrsd · https://andina.pe/agencia/noticia-emergencia-puno-desborde-rio-san-juan-del-oro-causo-danos-238-viviendas-1023099.aspx
