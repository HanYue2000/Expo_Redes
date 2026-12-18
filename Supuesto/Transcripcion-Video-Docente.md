---
title: "Transcripción del video de correcciones del docente"
tags: [universidad, viii-semestre, redes-ii, trabajo-final, supuesto, docente]
created: 2026-12-16
modified: 2026-12-16
node_size: 8
---
-
# Transcripción del video de correcciones del docente

**Relacionadas:** [[Informe-Tecnico-CAC-SJO|Informe técnico]] · [[Guion-Exposicion-CAC-SJO|Guion de la exposición]]

Transcripción automática (Whisper `small`, en local) de `videoCorreciones.mp4`, unos 8 minutos. El docente revisa la **versión 1** del diagrama. El video queda solo en el disco: pesa 274 MB y no se sube a GitHub.

---

## Términos que la transcripción deformó

| Dice la transcripción | Es |
|---|---|
| "levantar un IPC" | levantar un IPsec |
| "de HCP" | DHCP |
| "NBR" | NVR (grabador) |
| "malances" | balanzas |
| "RAPID SPAN INTRIL" | Rapid Spanning Tree (RSTP) |
| "200 medias" | 200 megas |
| "bilan 40" | VLAN 40 |

## Correcciones del docente y cómo quedaron

| Min | Lo que dice el docente | Cómo quedó en el trabajo |
|---|---|---|
| 00:00 | Al menos dos personas deben explicar la industria y el negocio | Diapositivas 1 y 2: 3,5 minutos de negocio |
| 00:31 | Detrás de la red tiene que haber un negocio que genere dinero y justifique la compra, la operación y el mantenimiento | Ventas de ~S/ 6,3 millones al año; la inversión es el 0,6 % |
| 01:56 | Supuestos basados en investigación de la industria; no hace falta la entrevista | Marca (S) y registro de supuestos |
| 02:08 | "¿Qué escenario usas para levantar el IPsec?", para todos | Diapositiva 5: tres casos (servidor interno, administración remota, sincronización) |
| 02:30 | Un enlace de 2 Gb/s para 31 usuarios no es realista: no gastan ni 200 megas | Fibra de 100 Mbps con el cálculo del ancho de banda (§7 del informe) |
| 03:22 | Los servidores no se reconocen: ponerlos en la VLAN 40 | VLAN 40 solo para el servidor |
| 04:03 | Criterio del DHCP; cómo llega la cámara al grabador si está bajo DHCP | IP fija para servidor, NVR e impresoras; las cámaras van al PoE del NVR, en su red interna |
| 05:17 | ¿Para qué un DNS en este tipo de industria? | Sin DNS propio: el DHCP entrega el del proveedor y uno público |
| 05:40 | Mencionaron balanzas y no aparecen en el diagrama | Balanza y medidor de humedad por USB a la laptop de acopio, dibujados |
| 05:58 | La producción de café debería estar al día en un servidor | La laptop sincroniza las compras con JUL-SRV-01 por la VPN |
| 06:12 | El UPS está "en el aire": qué respalda, con qué prioridad y cómo se dimensionó | UPS de 1 000 VA solo para conexión y servidor (≈ 180 W, 20–30 min); el NVR no |
| 07:28 | Raíz de Rapid Spanning Tree sin ningún bucle | Se quitó la raíz; queda RSTP por defecto con BPDU Guard |

## Transcripción

```text
[00:00] por lo menos no lo dije, quince minutos, creo, o doce minutos de exposición, por lo
        menos dos tienen que explicarnos su industria, su negocio, yo viendo esto, hago el
        otro para que de manera natural entendamos qué servicios entraría en su red,
        entonces eso, por ejemplo, ahorita también no me ha quedado pasinada, claro, no, ya
        son de San Juan Juan, porque el negocio se llama a su flujo, porque detrás de una red
        tiene que haber un negocio que esté funcionando, que genere dinero, y que amerite que
        tengo una infraestructura que me va a costar, todo este diagrama que tú estás
        haciendo es con la finalidad de que le des soporte a tu negocio.
[00:50] Entonces si tu negocio no está claro qué es lo que hace, por qué lo hace, y tú me
        dices de los equipos. Nadie te va a validar la compra de esos equipos, nadie te va a
        validar el gasto de operación y mantenimiento de esos equipos o de tu red entera,
        ¿no? Entonces, en primer lugar, conozco mi negocio, sé lo que hacen, sé cómo ganan y
        definitivamente tener esta red le da un soporte a ese negocio. Entonces, esa
        historia también tiene que contar, ¿no? Bueno, que si no, nadie te va a dar
        presupuesto para que tú construyas esto, ¿no? Porque no creo que ese San Juan del
        Oro, que es productor de café, tenga una infraestructura como la que tú estás
        proponiendo, ¿no?
[01:49] Entonces, no se trata de que vayan a la entrevista en dos días, ¿no? Se trata de
        que tengan supuestos basados en cierta investigación que realicen de su industria y
        lo hagan, ¿no?
[02:04] Aquí la pregunta de nuevo va a ser para todos, ¿no? Para levantar un IPsec, yo
        necesito un escenario, ¿no? Entonces, ya les estoy diciendo: el día que expongan, yo
        te voy a preguntar qué escenario estás usando para levantar tu IPsec.
[02:24] Yo te voy a preguntar: acá en tu diagrama veo que has usado un link de internet de
        dos gigas de internet y solo tienes, ¿cuánto es acá?, 31 usuarios, ¿no? 31 usuarios
        y tienes un link de internet... No lo veo realista: 31 usuarios no gastan ni
        siquiera 200 megas en una red real, ¿no? Ni 200 megas.
[03:06] ¿Qué más veo raro, por ejemplo? Bueno, por la IP podría ser que estas tres cosas
        estén en un segmento; no lo veo claro, no veo que estos tres sean la VLAN de
        servidores, por ejemplo. Acá deberías poner VLAN 40 y ya, vamos a entender que ellos
        son nuestros servidores.
[03:48] ¿Qué más veo de raro? A ver, del otro lado... por ejemplo, me estás poniendo DHCP
        aquí arriba; yo entendería que ese DHCP va a venir aquí abajo a los servidores, a
        este NAS y a este servidor, e incluso hasta este NVR, ¿no? ¿Cuál es el criterio para
        estos tres equipos que vamos a usar DHCP? ¿Sabes qué? Ellos tienen una tabla donde
        esta MAC va a tener esta misma IP, porque si no, esta cámara, ¿cómo va a llegar a
        este grabador si está debajo de un DHCP? ¿Cómo? Si él cambia de IP, él no va a saber
        qué ha cambiado y la grabación no se va a guardar, ¿no?
[04:45] No basta con poner DHCP y listo; tengo que saber por qué le he puesto. Y si tengo
        servidores, impresoras, grabadores NVR, tiene que haber una lógica detrás para que
        ese DHCP no malogre el diseño, ¿no? Porque de nuevo, si este NVR cambia de IP cada
        día, tú tendrías que estar cambiando en las cámaras esas IP, y eso no es algo que
        vaya a pasar.
[05:17] Ahora, ¿para qué un DNS? Yo tengo que decir para qué diablos estás poniendo un DNS
        para tu tipo de arreglo, ¿no? Si me lo justificas, va acá, pero la verdad, para este
        tipo de industrias no le veo sentido tener un DNS.
[05:40] ¿Qué más? ¿Hablaste algo de balanzas, por ejemplo? Y no sé dónde está eso:
        productores, acopio y calidad, administración... no sé, algo de balanzas lo hablaste
        y no lo veo acá, ¿no? Y entendería que si ellos son una cooperativa de café, quizás
        sí quieran tener constantemente su producción de café y estar actualizados en uno de
        tus servidores, quizás.
[06:12] Ahora este UPS también está acá en el aire. ¿Para qué me sirve el UPS, qué voy a
        respaldar, todo? Si tú me dices que voy a respaldar todo con UPS... el UPS está
        caro, el UPS es lo más caro de todo lo que estoy viendo acá, para darle una
        autonomía de media hora, por ejemplo, a un grabador NVR de 5 000, 6 000 soles, por
        media hora de respaldo. Entonces, si vas a usar un UPS, deberías decirme qué
        servidores, qué servicio tiene la prioridad para tener este UPS. Está bien que lo
        conozco, ¿no?, pero tienes que decirme para dónde está dimensionado, para qué cosas
        existe este UPS.
[07:04] ¿Qué más? ... Me has puesto también la raíz de Rapid Spanning Tree y no veo ningún
        loop. ¿Dónde está un tercer switch que está haciendo loop para que él sea la raíz?
[07:38] Listo. ¿Algo más? Ok, gracias, Magíster.
```
