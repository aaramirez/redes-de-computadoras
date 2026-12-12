---
titulo: "TCP: conexión, ventanas y temporizadores"
curso: "Redes de computadoras"
posicion: "Capítulo 08 de 14"
url: https://aaramirez.github.io/redes-de-computadoras/08-tcp.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# TCP: conexión, ventanas y temporizadores

*El capítulo anterior construyó a mano un protocolo confiable sobre UDP, con sus defectos: un temporizador fijo, una ventana fija y ninguna noción de conexión. TCP es el mismo problema resuelto con cuarenta años de experiencia. Este capítulo abre el protocolo: cómo numera bytes, cómo abre y cierra una conexión, cómo evita ahogar al receptor, cómo adivina cuánto esperar antes de retransmitir y por qué a veces conviene desactivar uno de sus ahorros. Al final, el chat vuelve a TCP.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/redes-de-computadoras/08-tcp.html.

El material de Computación está en proceso de curado: puede tener errores.

## El segmento TCP: números de secuencia en bytes y acuses acumulativos

**TCP** (*Transmission Control Protocol*, protocolo de control de transmisión) nació en 1974 en el artículo de Vint Cerf y Bob Kahn, y su especificación clásica fue el [RFC 793](https://www.rfc-editor.org/rfc/rfc793) de 1981; hoy la definición vigente es el [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293), de 2022, que reúne cuatro décadas de correcciones. Es el transporte de la web, del correo, de **SSH** (*Secure Shell*, intérprete de comandos seguro) y de casi todo lo que no es tiempo real. Frente a los datagramas de UDP, ofrece cuatro cosas: una **conexión** (los dos extremos se ponen de acuerdo antes de hablar), un **flujo de bytes confiable y en orden**, **control de flujo** para no ahogar al receptor y **control de congestión** para no ahogar a la red.

> **Imagínalo así.** TCP es una llamada telefónica y UDP es una postal. En la llamada, marcas y esperas a que contesten antes de hablar (la conexión). Lo que dices llega completo y en el orden en que lo dijiste, y si no te oyen, repites (la confiabilidad). Quien escucha te dice «más despacio» si no alcanza a anotar (control de flujo). Y al terminar, los dos se despiden. La postal sale sin avisar, sin saber si llegó.

Cada segmento lleva una cabecera de 20 bytes como mínimo, más hasta 40 de opciones. Los campos que ya conoces del capítulo anterior (puertos, suma de verificación) están, y llegan los nuevos: el número de secuencia, el número de acuse, las banderas y la ventana.

*Diagrama: **El segmento TCP.** Cada fila mide 32 bits. Los puertos identifican la conexión junto con las direcciones IP (los de la figura son los del extremo A en su red de casa, antes del **NAT**, *Network Address Translation*, traducción de direcciones de red, de su operador). El **número de secuencia** cuenta bytes: es el número del primer byte de datos del segmento. El **número de acuse** es el próximo byte que el receptor espera. Las banderas: **SYN** (*synchronize*, sincronizar) abre la conexión, **FIN** (*finish*, terminar) la cierra con cortesía, **RST** (*reset*, reiniciar) la aborta, **ACK** (*acknowledgment*, acuse de recibo) indica que el campo de acuse vale, y **ECE** (*ECN echo*, eco de la notificación explícita de congestión) y **CWR** (*congestion window reduced*, ventana de congestión reducida) avisan de congestión (capítulo siguiente). La **ventana** dice cuántos bytes más cabe recibir. Las opciones acuerdan el **MSS** (*maximum segment size*, tamaño máximo de segmento: 1.460 bytes con una **MTU**, *maximum transmission unit*, unidad máxima de transmisión, de 1.500 bytes y 40 de cabeceras), la escala de ventana, los acuses selectivos (**SACK**, *selective acknowledgment*) y las marcas de tiempo.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/08-tcp.html#08-diagrama-1))

La diferencia más importante con el capítulo anterior es que **TCP numera bytes, no segmentos**. El número de secuencia de un segmento es el del primer byte que lleva, y el acuse dice «el próximo byte que espero». Si el extremo A manda 1.460 bytes que empiezan en el 1.001, el servidor responde con acuse 2.461. El tamaño máximo de datos por segmento es el MSS, que cada lado anuncia en el SYN: con una MTU de 1.500 bytes y 40 de cabeceras (20 de IP y 20 de TCP), el MSS es 1.460.

Los acuses son **acumulativos**: «ACK 2461» significa «recibí en orden todos los bytes anteriores al 2461». Un acuse puede confirmar varios segmentos, y la pérdida de un acuse intermedio no importa si llega el siguiente. Por eso, en el vocabulario del capítulo anterior, TCP se parece a retroceso N en su emisor (un temporizador para el byte más antiguo sin confirmar, acuses acumulativos) y a repetición selectiva en lo que guarda el receptor y en la opción de acuses selectivos.

Dos consecuencias de numerar bytes. La primera, que el emisor puede **juntar y partir** lo que la aplicación le entrega: cien `send` de 10 bytes pueden salir en un solo segmento de 1.000, y un `send` de 5.000 bytes sale en cuatro. La segunda, que TCP **no conserva los límites de los mensajes**: lo que A envía en dos `send` puede llegarle al servidor en un solo `recv`, y un solo `send` puede llegar en dos `recv`. Esto dio mucho que hacer al chat de la versión 1, que usaba el salto de línea como delimitador, y volverá en la última sección.

## El saludo de tres vías y el cierre, con la máquina de estados completa

Antes de enviar un solo byte, los dos extremos deben acordar sus números de secuencia iniciales y sus opciones. Eso se hace con el **saludo de tres vías** (*three-way handshake*): tres segmentos que cuestan un viaje de ida y vuelta.

*Diagrama: **La vida de una conexión, con los números del chat.** El extremo A (`192.168.1.23`, puerto efímero 52311, antes del NAT) conecta al servidor del chat (`203.0.113.10`, puerto 5050), con un **RTT** (*round-trip time*, tiempo de ida y vuelta) de 20 ms. **Apertura:** ① A envía SYN con su número inicial, 1000, y sus opciones. ② El servidor, que estaba en LISTEN, responde con SYN y ACK: su número inicial, 5000, y el acuse 1001 (un SYN consume un número). ③ A confirma con ACK 5001 y envía en el mismo segmento su primer mensaje, de 14 bytes (2 de longitud y 12 de texto, «hola, mundo!»); A llega a ESTABLISHED a los 20 ms y el servidor, a los 30 ms. **Datos:** ④ el servidor responde con 37 bytes (2 de longitud y 35 de texto): ve a A como `198.51.100.130:40213`, así que el texto es `[198.51.100.130:40213] hola, mundo!`. **Cierre:** ⑤ A llama a `close` y envía FIN con número 1015 (1001 más 14 bytes) y acuse 5038 (5001 más 37). ⑥ El servidor lo confirma con ACK 1016. ⑦ Al llamar a `close`, envía su FIN, con número 5038. ⑧ A responde con ACK 5039 y entra en TIME_WAIT, el estado de espera que se explica abajo.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/08-tcp.html#08-diagrama-2))

Hay varios detalles que dan sentido a las tres vías. El **número inicial de secuencia** (*initial sequence number*, ISN) no empieza en cero: lo elige cada lado al azar, para que un segmento rezagado de una conexión anterior entre los mismos puertos no se confunda con uno nuevo, y para que un tercero no pueda adivinarlo e inyectar segmentos falsos ([RFC 6528](https://www.rfc-editor.org/rfc/rfc6528)). El SYN y el FIN **ocupan un número de secuencia** aunque no lleven datos, por eso el acuse es 1001 y no 1000. Y los dos lados negocian sus opciones solo si ambos las ofrecen en su SYN.

El costo es un RTT: con 20 ms entre el extremo A y el servidor, A no puede enviar datos hasta que llega el SYN+ACK. Es el primero de los viajes que contará el capítulo sobre QUIC (TCP más **TLS** (*Transport Layer Security*, seguridad de la capa de transporte) 1.3 son 3 RTT hasta el primer byte de respuesta, y QUIC lo reduce a 2 o a 1). Si el SYN se pierde, el **RTO** (*retransmission timeout*, plazo de retransmisión) inicial es de 1 s ([RFC 6298](https://www.rfc-editor.org/rfc/rfc6298)) y se duplica en cada reintento, 1, 2, 4... segundos: la causa de las conexiones que «se cuelgan un segundo» en redes con pérdidas. Si el servidor tuviera que reservar memoria por cada SYN, un atacante podría agotarla con una inundación de SYN falsos (*SYN flood*); la defensa habitual son las **cookies de SYN** (*SYN cookies*), con las que el servidor codifica la información de la conexión en su propio número inicial y no guarda nada hasta recibir el ACK final.

### Práctica (en la terminal): Captura el saludo de tres vías y sigue una conexión

Vas a abrir una página con `curl` mientras Wireshark captura, y a mirar la conexión TCP completa. Wireshark es gratuito y se descarga de wireshark.org. La captura es de tu propio tráfico, y la página es de ejemplo.

```
# Windows (PowerShell)
curl.exe -s -o NUL https://example.com

# macOS y Linux
curl -s -o /dev/null https://example.com
```

1. Abre Wireshark, elige la interfaz que tiene tráfico (Wi-Fi o Ethernet) y empieza a capturar. En el filtro de visualización escribe `tcp.port == 443`.
2. Corre el comando de arriba y detén la captura.
3. Mira los tres primeros paquetes. Pulsa uno y abre «Transmission Control Protocol»: en «Flags», busca SYN y ACK; en «Options», el MSS, la escala de ventana y SACK permitido.
4. Con el botón derecho en cualquier paquete, elige «Follow» y luego «TCP Stream». Después, en el menú «Statistics», abre «TCP Stream Graphs» y «Time Sequence (Stevens)».

**Qué observar:** el saludo de tres vías: un paquete con SYN, uno con SYN y ACK y uno con ACK, con los números de secuencia relativos 0 y 0 (Wireshark los muestra relativos; en «Preferences» puedes ver los reales). El tiempo entre el primero y el segundo es el RTT hasta el servidor. En la gráfica de secuencia, una línea que sube sin saltos significa que no hubo retransmisiones; un escalón repetido es un segmento retransmitido.

El cierre es más sutil que la apertura, porque TCP es **bidireccional**: son dos flujos, y cada uno se cierra por separado. Cada lado envía un FIN cuando termina de enviar y cada FIN se confirma con su propio ACK; por eso el cierre completo son cuatro segmentos (aunque el ACK de uno y el FIN del otro suelen viajar juntos, y quedan tres). Un lado puede cerrar su envío y seguir **recibiendo**: es el **medio cierre** (*half-close*), que la API de *sockets* expone con `shutdown`.

En la figura, el cierre son los pasos ⑤ a ⑧. El extremo A llama a `close` primero: envía FIN y pasa a FIN_WAIT_1. El servidor lo confirma y pasa a CLOSE_WAIT; A pasa a FIN_WAIT_2. El servidor todavía puede enviar datos hasta que su aplicación llame a `close`: entonces envía su FIN y pasa a LAST_ACK. A confirma y entra en **TIME_WAIT** (*espera por tiempo*), donde espera el doble del **MSL** (*maximum segment lifetime*, la vida máxima de un segmento en la red), el llamado 2·MSL, antes de liberar la conexión. El servidor, que cerró de segundo, libera la suya de inmediato. El estado más famoso del cierre es TIME_WAIT: quien cierra primero se queda esperando 2·MSL, que son 4 minutos en el RFC (con un MSL de 2 minutos). En la práctica Linux fija todo el TIME_WAIT en 60 s y Windows usa 2 minutos por defecto. Hay dos razones. Si el último ACK se perdió, el otro lado retransmitirá su FIN y alguien debe estar ahí para contestar. Y mientras tanto, ningún segmento rezagado de esta conexión puede confundirse con los de una conexión nueva con los mismos puertos. Un servidor que cierra miles de conexiones por segundo acumula miles de TIME_WAIT, y es uno de los primeros síntomas de que el cierre debería hacerlo el cliente, o de que conviene reutilizar conexiones (**HTTP** persistente: *HyperText Transfer Protocol*, protocolo de transferencia de hipertexto, que mantiene abierta la conexión entre peticiones). Un cierre también puede ser **abrupto**: la bandera RST descarta la conexión sin ceremonia, y se envía cuando llega un segmento a un puerto sin nadie escuchando o a una conexión que no existe.

Todo lo anterior se resume en la **máquina de estados** de TCP, con once estados y las transiciones por eventos de la aplicación (`listen`, `connect`, `close`) y por segmentos recibidos.

*Diagrama: **La máquina de estados de TCP.** En violeta, la apertura: el servidor pasa de CLOSED a LISTEN al llamar a `listen`, y a SYN_RCVD al recibir un SYN; el cliente pasa a SYN_SENT al llamar a `connect`. Los dos llegan a ESTABLISHED (verde). En naranja, el cierre activo (quien llama a `close` primero): FIN_WAIT_1, FIN_WAIT_2 y TIME_WAIT, o CLOSING si los dos cierran a la vez. En rosa, el cierre pasivo: CLOSE_WAIT y LAST_ACK. La línea punteada es la apertura simultánea, rara pero válida.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/08-tcp.html#08-diagrama-3))

Los estados son el vocabulario con que se diagnostica una conexión. Muchas conexiones en `CLOSE_WAIT` en un servidor indican que **su aplicación no cierra los *sockets*** (el otro lado cerró y la aplicación no llamó a `close`): es un error del programa, no de la red. Muchas en `SYN_RCVD` son una inundación de SYN o un cliente que desapareció tras el primer segmento. Muchas en `TIME_WAIT` son normales en un servidor de conexiones cortas.

> **Laboratorio interactivo: La máquina de estados de TCP: provoca una apertura, un cierre simultáneo o una pérdida en el saludo**
>
> Carga «Se pierde el SYN+ACK»: A queda en SYN_SENT y B en SYN_RCVD, y ninguno avanza. Pulsa «vence el temporizador» en A y entrega lo que aparezca en cada sentido: A reenvía el SYN, B vuelve a contestar y los dos llegan a ESTABLISHED. Después prueba «Cierre simultáneo»: los dos extremos pasan por FIN_WAIT_1, CLOSING y TIME_WAIT. Con «Conexión rechazada» (A en `connect()` y B sin `listen()`), entrega el SYN y luego el RST que B devuelve: A vuelve a CLOSED.
>
> Los segmentos de este laboratorio solo llevan banderas: SYN, SYN+ACK, ACK, FIN y RST. En un TCP real, el ACK y el FIN del mismo extremo suelen viajar juntos. Puedes provocar cada transición con los botones, o cargar un escenario y seguir tocando: haz vencer el temporizador de quien esperaba, entrega lo que aparezca en cada sentido y mira cómo el otro extremo vuelve a contestar.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/08-tcp.html#08-lab-1

## Control de flujo: la ventana del receptor

El receptor de TCP tiene un búfer donde deja los bytes hasta que la aplicación hace `recv`. Si el emisor es más rápido que la aplicación, el búfer se llena y habría que descartar bytes. El **control de flujo** (*flow control*) lo evita: en cada ACK, el receptor anuncia su **ventana** (*receive window*, `rwnd`), el espacio libre de su búfer, y el emisor nunca tiene más bytes sin confirmar que esa ventana.

> **Imagínalo así.** Un cocinero pasa platos a un mesero por una ventanilla de la cocina. El mesero solo tiene una charola con espacio para seis platos. Cada vez que se lleva uno a la mesa, avisa «tengo espacio para uno más». El cocinero no pone platos en la ventanilla si la charola está llena, por rápido que cocine. La ventana de TCP es el espacio libre de la charola, y el aviso viaja en cada acuse.

La ventana es **deslizante** (*sliding window*): se mueve hacia adelante a medida que llegan acuses. Con la notación del RFC, `SND.UNA` es el primer byte sin confirmar, `SND.NXT` el próximo que se enviará y `SND.UNA + SND.WND` el límite: el emisor puede enviar hasta ahí. Lo que ya se envió y no se confirmó está «en vuelo».

*Diagrama: **La ventana de envío y el búfer del receptor.** Arriba, el flujo de bytes en segmentos de 1.460 bytes: los tres primeros están confirmados (hasta el byte 4380), los segmentos 4 y 5 están en vuelo (4381 a 7300) y el emisor puede enviar los segmentos 6 a 9 (5.840 bytes) hasta llegar al límite de 13141. La ventana anunciada es de 8.760 bytes, seis segmentos. Abajo, el búfer del receptor: lo que la aplicación ya leyó, lo que llegó y espera ser leído, y el espacio libre, que es la ventana que se anuncia.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/08-tcp.html#08-diagrama-4))

Casos límite que explican decisiones de diseño. Si la aplicación del receptor deja de leer, el búfer se llena y la ventana anunciada llega a **cero**; el emisor se detiene. Para no quedarse esperando un aviso de «ya hay espacio» que podría perderse, el emisor lanza un **temporizador de persistencia** (*persist timer*) y envía sondeos de un byte hasta que la ventana se abra. Y si el receptor anunciara ventanas diminutas cada vez que se libera un byte, el emisor mandaría segmentos de un byte con 40 de cabeceras: es el **síndrome de la ventana tonta** (*silly window syndrome*), que se evita porque el receptor no anuncia espacio nuevo hasta que puede recibir un segmento completo o la mitad del búfer.

Hay un límite que sorprende. El campo de ventana tiene 16 bits, así que la ventana máxima es **65.535 bytes**. Con un RTT de 20 ms, el emisor puede enviar a lo sumo 65.535 bytes por RTT: 65.535 × 8 / 0,020 = **26,2 Mbps**, sin importar si el enlace es de 100 Mbps o de 10 Gbps. Para llenar un enlace de 100 Mbps con 20 ms de RTT hacen falta 250 kB en vuelo (el producto ancho de banda por retardo que ya conoces). La solución es la opción de **escala de ventana** (*window scale*, [RFC 7323](https://www.rfc-editor.org/rfc/rfc7323)), negociada en el SYN: multiplica el campo por una potencia de 2 de hasta 2¹⁴, y la ventana llega a 1 GiB. Por eso las capturas modernas muestran ventanas de cientos de kilobytes, y los sistemas actuales ajustan solos el búfer de recepción (*receive buffer auto-tuning*).

El control de flujo protege al receptor. No protege a la red: un emisor con una ventana anunciada de 1 GiB inundaría de golpe cualquier enlace del camino. De eso se encarga el capítulo siguiente: el emisor mantiene además una segunda ventana, la **ventana de congestión** (`cwnd`), y envía como máximo el menor de los dos valores.

## Estimar el RTT y el temporizador: el algoritmo de Jacobson y Karels

El capítulo anterior dejó pendiente la pregunta más delicada de la confiabilidad: **¿cuánto esperar antes de retransmitir?** Demasiado poco, y se reenvía lo que nunca se perdió (retransmisiones innecesarias que además aumentan la congestión). Demasiado, y una pérdida real deja la conexión parada. El valor correcto es «un poco más que el RTT», pero el RTT cambia: con colas llenas puede multiplicarse por diez, y varía entre un camino y otro.

La primera versión de TCP (1981) calculaba un promedio móvil del RTT y esperaba entre 1,3 y 2 veces ese promedio. Funcionaba mal cuando la red se cargaba, y contribuyó al colapso por congestión de 1986 (capítulo siguiente). Van Jacobson y Michael Karels propusieron en 1988 usar **también la variación**: si el RTT oscila mucho, hay que esperar más. El estándar actual es el [RFC 6298](https://www.rfc-editor.org/rfc/rfc6298). El emisor mantiene dos variables, el **RTT suavizado** (`SRTT`, *smoothed RTT*) y la **variación del RTT** (`RTTVAR`), con factores α = 1/8 y β = 1/4:

- Con la primera muestra R: `SRTT = R` y `RTTVAR = R/2`.
- Con cada muestra nueva R: primero `RTTVAR = (1 − β)·RTTVAR + β·|SRTT − R|` y después `SRTT = (1 − α)·SRTT + α·R`.
- El temporizador es `RTO = SRTT + 4·RTTVAR`, con un mínimo de 1 s.

Con las muestras 100, 120, 80, 300 y 110 ms, el cálculo da:

| Muestra | R (ms) | SRTT | RTTVAR | RTO sin el mínimo |
|---|---|---|---|---|
| 1 | 100 | 100,00 | 50,00 | 300,0 |
| 2 | 120 | 102,50 | 42,50 | 272,5 |
| 3 | 80 | 99,69 | 37,50 | 249,7 |
| 4 | 300 | 124,73 | 78,20 | 437,5 |
| 5 | 110 | 122,89 | 62,33 | 372,2 |

*Diagrama: **El estimador con cinco muestras.** La línea punteada son las muestras; la violeta, el promedio suavizado; la rosa, el temporizador. La muestra de 300 ms mueve el promedio solo 25 ms (de 100 a 124,7), pero sube el temporizador de 250 a 437 ms: la variación absorbe el pico y deja margen para el siguiente. Después, a medida que el RTT vuelve a la normalidad, la variación se desinfla poco a poco.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/08-tcp.html#08-diagrama-5))

Fíjate en lo que hace el algoritmo: el promedio reacciona despacio (1/8 de cada muestra), pero la desviación lo hace más rápido (1/4), y el RTO se apoya en la desviación con un factor de 4. Así el temporizador se ajusta a una red estable (RTT casi constante, RTO apenas arriba del RTT) y se ensancha en una variable.

Hay dos reglas más. La **regla de Karn** (1987): no medir el RTT con los segmentos retransmitidos, porque no se sabe si el ACK que llega responde a la copia original o a la retransmisión; la opción de **marcas de tiempo** ([RFC 7323](https://www.rfc-editor.org/rfc/rfc7323)) resuelve esa ambigüedad y permite medir también en ese caso. Y el **retroceso exponencial** (*exponential backoff*): cada vez que el temporizador vence y se retransmite, el RTO se **duplica**, hasta un máximo, y vuelve a calcularse con el siguiente acuse válido. En la práctica el mínimo de 1 s es conservador; Linux usa 200 ms, así que en una red con RTT de 20 ms un segmento perdido se detecta por temporizador al cabo de unos 200 ms, y por eso la retransmisión rápida de la sección siguiente es tan valiosa.

> **Laboratorio interactivo: El estimador del RTT: inyecta retardos con ruido y mira cómo se ajustan el promedio, la desviación y el temporizador**
>
> Empieza con las cinco muestras del curso y comprueba la tabla de arriba. Luego genera 20 muestras con ruido de ±20 % y sube el retardo inyectado en la muestra 12: el RTO se dispara y baja despacio. Sube el ruido a 60 % y mira cómo el RTO se aleja del RTT medio. Activa el mínimo de 1 s y cuenta cuántas retransmisiones innecesarias se evitan. Escribe tus propias muestras: una serie constante deja RTTVAR cercano a cero.
>
> Primera muestra: SRTT = R y RTTVAR = R/2. Después: RTTVAR = ¾·RTTVAR + ¼·|SRTT − R| y SRTT = ⅞·SRTT + ⅛·R, en ese orden. RTO = SRTT + 4·RTTVAR. Las filas en color son muestras que llegaron después de que el temporizador anterior ya habría vencido: una retransmisión innecesaria. Con las cinco muestras del curso y sin el mínimo, el RTO da 300; 272,5; 249,7; 437,5 y 372,2 ms.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/08-tcp.html#08-lab-2

## Retransmisión rápida con tres acuses duplicados y SACK

Esperar al temporizador es lento: con el mínimo de 200 ms de Linux, cientos de milisegundos con la línea casi parada. Pero el receptor puede ayudar. Cuando llega un segmento **fuera de orden** (hay un hueco antes), no puede avanzar su acuse acumulativo, y responde de inmediato **repitiendo el mismo acuse**: es un **acuse duplicado** (*duplicate ACK*). Un solo duplicado puede ser un simple desorden de paquetes. **Tres acuses duplicados** seguidos (cuatro acuses iguales en total) son una señal fuerte de que un segmento se perdió y los siguientes sí llegan. Entonces el emisor retransmite el segmento perdido **sin esperar al temporizador**: es la **retransmisión rápida** (*fast retransmit*, [RFC 5681](https://www.rfc-editor.org/rfc/rfc5681)).

*Diagrama: **Tres acuses duplicados.** El emisor envía seis segmentos de 1.460 bytes y el 3 se pierde. Los segmentos 1 y 2 generan ACK 1461 y ACK 2921. Los segmentos 4, 5 y 6 llegan fuera de orden y cada uno provoca otro ACK 2921, con un bloque SACK que dice qué rangos sí se recibieron. Al tercer duplicado, el emisor retransmite el segmento 3 sin esperar su temporizador. Como el receptor guardó 4, 5 y 6, responde con el ACK 8761 que cubre todo.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/08-tcp.html#08-diagrama-6))

El acuse acumulativo tiene una debilidad: dice qué es lo último en orden, pero no qué llegó después del hueco. Con cinco segmentos recibidos tras la pérdida, el emisor no sabe si perdió uno o seis. La opción SACK ([RFC 2018](https://www.rfc-editor.org/rfc/rfc2018)), negociada en el SYN, la corrige: cada ACK lleva hasta cuatro bloques con los rangos de bytes recibidos fuera de orden (tres si comparte espacio con las marcas de tiempo). Con eso el emisor sabe exactamente **qué hueco** llenar y retransmite solo eso: la repetición selectiva del capítulo anterior, dentro de TCP. En el ejemplo de la figura, los SACK 4381–5840, 4381–7300 y 4381–8760 le dicen que solo falta el segmento 3 (el RFC escribe el borde derecho de cada bloque como el siguiente byte, 5841, 7301 y 8761, y así lo muestra Wireshark).

Queda un caso difícil: si se pierde el **último** segmento de una ráfaga, no hay segmentos posteriores que generen duplicados, y solo queda el temporizador. Para ese caso los sistemas modernos usan el sondeo de pérdida de cola (*tail loss probe*, TLP) y la detección por tiempo (**RACK**, *Recent ACKnowledgment*, acuse reciente), que juntos aparecen en el [RFC 8985](https://www.rfc-editor.org/rfc/rfc8985): se retransmite al detectar que ya pasó demasiado tiempo desde que se envió algo más reciente que lo que falta.

Cuando TCP retransmite por duplicados, no solo reenvía: también **reduce su ritmo**, porque la pérdida suele significar congestión. Ese es el tema del capítulo siguiente.

## Nagle, acuses retardados y por qué a veces se apagan

Un segmento tiene al menos 40 bytes de cabeceras de IP y TCP. Si la aplicación envía un byte (una tecla en una sesión remota), el paquete lleva 41 bytes de los cuales 40 son cabecera. En 1984 John Nagle notó el riesgo de inundar una red con esos *tinygrams* y propuso una regla simple ([RFC 896](https://www.rfc-editor.org/rfc/rfc896)): **si hay datos enviados sin confirmar, se retiene lo pequeño que llegue hasta que se confirme lo anterior o se junte un segmento completo.** El **algoritmo de Nagle** agrupa así muchas escrituras pequeñas en pocos segmentos, y se adapta solo: en una red lenta junta más, en una rápida casi no retiene.

Por el lado del receptor existe una optimización parecida: los **acuses retardados** (*delayed ACK*). En vez de confirmar cada segmento, el receptor espera hasta unos 200 ms (el [RFC 1122](https://www.rfc-editor.org/rfc/rfc1122) permite como máximo 500 ms) con la esperanza de poder acompañar el ACK con datos de respuesta, y confirma de inmediato cada segundo segmento completo.

Cada ahorro es razonable por separado. Juntos, tienen una mala interacción conocida. Una aplicación que hace **dos escrituras pequeñas seguidas** y luego espera una respuesta (por ejemplo, enviar primero la longitud y después el cuerpo de un mensaje) se ve así: la primera escritura sale de inmediato; la segunda queda retenida por Nagle, que espera el ACK de la primera; el receptor, por su parte, retiene ese ACK esperando datos que no vienen. Cada lado espera al otro hasta que vence el temporizador de acuse retardado: **cientos de milisegundos de latencia añadida** a un mensaje de unos pocos bytes (40 ms en Linux, hasta 200 ms en otros sistemas).

*Diagrama: **Nagle y acuse retardado, juntos.** El extremo A escribe dos veces seguidas: ① sus 2 bytes de longitud, que salen de inmediato, y luego sus 12 bytes de texto, que Nagle retiene porque hay un segmento sin confirmar. El servidor, por su parte, retiene el acuse esperando datos con los que acompañarlo. ② A los 40 ms vence su temporizador y envía el ACK; ③ solo entonces sale el segundo segmento, y ④ el servidor responde. El mensaje de 14 bytes llegó 40 ms más tarde de lo necesario, sin que la red tuviera ningún problema.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/08-tcp.html#08-diagrama-7))

La salida habitual es apagar Nagle con la opción `TCP_NODELAY` en el *socket*: los datos salen en cuanto la aplicación los entrega. Conviene en tráfico interactivo y de baja latencia: chats, SSH, juegos, protocolos de petición y respuesta pequeñas. Conviene dejarlo encendido en transferencias grandes, donde ya llenan los segmentos. La mejor solución de fondo es otra: **escribir cada mensaje con una sola llamada**, de modo que ni Nagle ni el acuse retardado intervengan. El chat de la sección siguiente hace las dos cosas.

## El chat, versión 3: de vuelta a TCP y por qué casi nadie reescribe la confiabilidad

La versión 2 del chat reconstruyó a mano sobre UDP lo que TCP ofrece. La versión 3 vuelve a TCP, el puerto 5050 de la versión 1, pero con una diferencia que viene de lo que aprendiste en este capítulo: **TCP es un flujo de bytes, no de mensajes**. La versión 1 se arreglaba con un salto de línea, y por eso no podía llevar un texto con saltos de línea. La versión 3 usa el método más común para enmarcar mensajes en un flujo: poner **delante de cada mensaje su longitud**, en 2 bytes en orden *big-endian* (hasta 65.535 bytes por mensaje). El receptor lee primero 2 bytes, decodifica la longitud, y lee exactamente esa cantidad.

El detalle fino es que `recv(n)` puede devolver **menos** de n bytes (un segmento llegó partido) o, si se piden muchos, bytes de dos mensajes juntos. Por eso el código lee con una función auxiliar, `leer_exacto`, que repite `recv` hasta juntar los n bytes. El emisor, a su vez, envía longitud y cuerpo **en una sola llamada** `sendall`, y el *socket* tiene `TCP_NODELAY`.

```
"""Chat, versión 3: de vuelta a TCP (puerto 5050). Cada mensaje lleva delante su longitud en 2 bytes (big-endian)."""
import socket
import struct
import threading

PUERTO = 5050
clientes = {}                      # socket -> "ip:puerto"
cerrojo = threading.Lock()

def leer_exacto(sock, n):
    """TCP es un flujo de bytes: recv puede devolver menos de lo pedido, así que se repite hasta juntar n."""
    trozos = b""
    while len(trozos) < n:
        parte = sock.recv(n - len(trozos))
        if not parte:
            raise ConnectionError("el otro extremo cerró")
        trozos += parte
    return trozos

def leer_mensaje(sock):
    (largo,) = struct.unpack(">H", leer_exacto(sock, 2))
    return leer_exacto(sock, largo).decode("utf-8")

def enviar_mensaje(sock, texto):
    datos = texto.encode("utf-8")
    sock.sendall(struct.pack(">H", len(datos)) + datos)

def atender(sock, nombre):
    try:
        while True:
            texto = leer_mensaje(sock)
            linea = f"[{nombre}] {texto}"
            print(linea, flush=True)
            with cerrojo:
                for c in list(clientes):
                    try:
                        enviar_mensaje(c, linea)
                    except OSError:
                        pass
    except (ConnectionError, OSError):
        pass
    finally:
        with cerrojo:
            clientes.pop(sock, None)
        sock.close()

def main():
    escucha = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    escucha.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    escucha.bind(("127.0.0.1", PUERTO))
    escucha.listen()
    print(f"Servidor TCP en 127.0.0.1:{PUERTO}", flush=True)
    while True:
        sock, (ip, puerto) = escucha.accept()
        sock.setsockopt(socket.IPPROTO_TCP, socket.TCP_NODELAY, 1)   # no juntar mensajes cortos (algoritmo de Nagle)
        with cerrojo:
            clientes[sock] = f"{ip}:{puerto}"
        threading.Thread(target=atender, args=(sock, f"{ip}:{puerto}"), daemon=True).start()

if __name__ == "__main__":
    main()
```

El cliente reutiliza las funciones de enmarcado del servidor y lee de la entrada estándar, igual que el de la versión 2:

```
"""Cliente del chat, versión 3: TCP 5050, mensajes con su longitud en 2 bytes."""
import socket
import struct
import sys
import threading
import time

from chat_v3_servidor import enviar_mensaje, leer_mensaje

def escuchar(sock):
    try:
        while True:
            print(leer_mensaje(sock), flush=True)
    except (ConnectionError, OSError):
        pass

def main():
    servidor = sys.argv[1] if len(sys.argv) > 1 else "127.0.0.1"
    sock = socket.create_connection((servidor, 5050))
    sock.setsockopt(socket.IPPROTO_TCP, socket.TCP_NODELAY, 1)
    threading.Thread(target=escuchar, args=(sock,), daemon=True).start()
    for linea in sys.stdin:
        enviar_mensaje(sock, linea.rstrip("\n"))
    time.sleep(1.5)                # deja llegar lo que el servidor reenvía
    sock.close()

if __name__ == "__main__":
    main()
```

Para ver que TCP no respeta los límites de los mensajes, basta una prueba: enviar dos mensajes en una sola llamada. El servidor los ve como un flujo continuo y los separa con la longitud. Como reenvía cada respuesta con su propio `sendall`, a veces llegan en dos lecturas; con la pausa de 0,3 s suele llegar pegada (el puerto cambia en cada ejecución):

```
import socket, struct, time
s = socket.create_connection(("127.0.0.1", 5050))
m = lambda t: struct.pack(">H", len(t)) + t.encode()
s.sendall(m("uno") + m("dos"))          # dos mensajes, un solo envío
time.sleep(0.3)                         # deja llegar las dos respuestas
print(s.recv(100))
# b'\x00\x15[127.0.0.1:50308] uno\x00\x15[127.0.0.1:50308] dos'
```

Comparada con la versión 2, la 3 es más corta, y es **mejor** en todo lo que importa: el temporizador se ajusta solo, la ventana crece y se encoge según la red (capítulo siguiente), hay detección de caída del otro extremo, y el núcleo (*kernel*) de cada sistema operativo tiene la implementación más probada del mundo. Por eso casi nadie reescribe la confiabilidad: una implementación propia repite errores que TCP corrigió hace décadas, y además tiene que convencer a los cortafuegos y a los ***middleboxes*** (cajas intermedias, como NAT y otros equipos que miran o modifican el tráfico) de que su tráfico es legítimo. Quienes lo hacen, como QUIC (capítulo [QUIC y HTTP por debajo](https://aaramirez.github.io/redes-de-computadoras/10-quic-y-http-por-debajo.html)), tienen razones de peso: evitar el bloqueo de un flujo por la pérdida de otro, y poder evolucionar sin esperar a que cambie el núcleo de cada sistema.

Al servidor de la versión 3 le queda un problema que TCP no resuelve (y que recuerda al capítulo [Un chat con un socket](https://aaramirez.github.io/redes-de-computadoras/01-un-chat-con-un-socket.html)): un cliente lento, que no lee lo que se le envía, llena su ventana, bloquea el `sendall` y detiene el envío a todos los demás, porque el reenvío es secuencial. Los servidores de verdad usan colas por cliente y `select` o `epoll`, como en [Backend y APIs](https://aaramirez.github.io/backend/temario.html).

### Práctica (en la terminal): Mira los estados de TCP de tu propio chat

Vas a correr el servidor del chat versión 3 y un cliente, y a mirar el estado de la conexión con las herramientas de tu sistema: `netstat` en Windows y macOS, y `ss` en Linux. Guarda el servidor y el cliente de la sección anterior como `chat_v3_servidor.py` y `chat_v3_cliente.py` en `redes/chat`. Necesitas tres terminales, todas en esa carpeta y con el entorno virtual activado; en la primera, el servidor.

```
python chat_v3_servidor.py
```

En la segunda terminal, el cliente (escribe `hola` y pulsa Intro; déjalo abierto):

```
python chat_v3_cliente.py
```

En la tercera terminal, mira las conexiones:

```
# Windows (PowerShell)
netstat -an | Select-String 5050

# macOS
netstat -an -p tcp | grep 5050

# Linux
ss -tan | grep 5050
```

1. Con el cliente abierto, corre el comando de la tercera terminal. Verás una línea en `LISTEN` (`LISTENING` en Windows) y dos en `ESTABLISHED`, una vista desde cada extremo.
2. Cierra el cliente (Ctrl+Z y Intro en Windows, Ctrl+D en macOS y Linux) y espera a que el cliente termine, que tarda un par de segundos. Vuelve a correr el comando de la tercera terminal.
3. En Linux, repite el paso 1 con `ss -ti dst 127.0.0.1:5050` para ver `rto`, `rtt` y `cwnd` de la conexión.

**Qué observar:** después de cerrar el cliente, la conexión queda en `TIME_WAIT` del lado de quien cerró primero (el cliente, con su puerto alto, y el puerto 5050 como remoto), y desaparece sola: el RFC propone 2·MSL (4 minutos), pero en la práctica son 60 s en Linux y 2 minutos en Windows. El servidor no queda en `TIME_WAIT`: cerró de segundo. En la salida de `ss -ti`, en una red local `rto` vale 200 ms (el mínimo de Linux, no el segundo del RFC), `rtt` es una fracción de milisegundo y `cwnd` empieza en 10 segmentos.

> **Un caso real.** Un operador de fibra al hogar de la región tenía un agente en los equipos de los clientes que enviaba pequeñas notificaciones de estado a un servidor central. Cada notificación se enviaba en dos escrituras, una con la cabecera y otra con el cuerpo, y el servidor respondía con una confirmación corta. En el laboratorio todo era instantáneo; en producción, cada notificación tardaba cerca de 40 ms más de lo esperado, y miles de equipos sumaban un retraso notable en los reportes. La causa no estaba en la red sino en la interacción entre el algoritmo de Nagle del agente y el acuse retardado del servidor: la segunda escritura esperaba el ACK de la primera, y el servidor retenía ese ACK. La corrección fueron dos líneas: juntar cabecera y cuerpo en un solo envío y activar `TCP_NODELAY`. Los 40 ms desaparecieron.

> **En la práctica.** **Mira la conexión, no solo la aplicación.** Cuando algo «es lento» sobre TCP, el estado de la conexión suele decirlo: en Linux, `ss -ti` muestra el RTT medido, el RTO, el `cwnd` y las retransmisiones; en Wireshark, el análisis de secuencia marca retransmisiones y acuses duplicados; y los contadores de estados (`ss -s`, `netstat -s`) cuentan cuántas conexiones están en `TIME_WAIT` o en `CLOSE_WAIT`. Muchos `CLOSE_WAIT` apuntan a un programa que no cierra sus *sockets*; muchos retransmitidos, a una ruta con pérdidas; un RTO enorme, a una red con RTT muy variable. Y si un protocolo de petición y respuesta tiene saltos de decenas de milisegundos sin motivo, sospecha de Nagle y del acuse retardado antes de culpar a la red.

## La idea clave

El temporizador de retransmisión se ajusta a la red midiendo el RTT y su variación, no con un valor fijo: `RTO = SRTT + 4·RTTVAR`. Alrededor de esa idea, TCP numera **bytes** (no mensajes), confirma de forma acumulativa, abre con tres segmentos que cuestan un RTT, cierra con un FIN por sentido y un TIME_WAIT de 2·MSL, y usa la ventana del receptor para no ahogarlo. Tres acuses duplicados, con SACK, retransmiten sin esperar al temporizador. Y como TCP es un flujo de bytes, cada aplicación debe marcar sus propios mensajes, y a veces desactivar los ahorros de Nagle.

## Pruébate

### Pruébate

- **Un segmento TCP con número de secuencia 2.921 lleva 1.460 bytes de datos. ¿Qué acuse genera el receptor si llega en orden?**
  Respuesta: ACK 4381: el próximo byte que espera es el 2.921 + 1.460 = 4.381.
- **¿Por qué el SYN+ACK del servidor lleva acuse 1001 si el SYN del cliente tenía número de secuencia 1000?**
  Respuesta: Porque un SYN consume un número de secuencia aunque no lleve datos. El acuse es «el próximo byte que espero», y el próximo es el 1001.
- **Con RTT de 20 ms, ¿qué rendimiento máximo da una ventana de 65.535 bytes y cómo se supera?**
  Respuesta: 65.535 × 8 / 0,020 ≈ 26,2 Mbps. Se supera con la opción de escala de ventana, que multiplica el campo de 16 bits por una potencia de 2 negociada en el SYN.
- **Dada la primera muestra de RTT de 100 ms y una segunda de 120 ms, ¿cuánto valen SRTT, RTTVAR y RTO?**
  Respuesta: Primero RTTVAR = ¾·50 + ¼·|100 − 120| = 42,5 ms; luego SRTT = ⅞·100 + ⅛·120 = 102,5 ms; RTO = 102,5 + 4·42,5 = 272,5 ms (sin aplicar el mínimo de 1 s).
- **¿Por qué un solo acuse duplicado no dispara la retransmisión rápida?**
  Respuesta: Porque los paquetes pueden llegar desordenados sin haberse perdido, y un solo duplicado es consistente con eso. Con tres, es mucho más probable que un segmento se haya perdido.
- **¿Por qué el chat v3 envía la longitud y el mensaje en una sola llamada y activa `TCP_NODELAY`?**
  Respuesta: Para evitar la interacción entre el algoritmo de Nagle y el acuse retardado, que retendría la segunda escritura hasta unas decenas de milisegundos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Con las cookies de SYN el servidor no guarda estado: ¿qué opciones del SYN original (MSS, escala de ventana, SACK) corren el riesgo de perderse y cómo las conservan algunos sistemas?
   Pista: busca «SYN cookies TCP options timestamp encoding».
2. ¿Qué es TCP Fast Open y por qué casi no se usa en Internet?
   Pista: busca «TCP Fast Open [RFC 7413](https://www.rfc-editor.org/rfc/rfc7413) middleboxes».
3. ¿Qué es Multipath TCP y para qué lo usan los teléfonos?
   Pista: busca «Multipath TCP [RFC 8684](https://www.rfc-editor.org/rfc/rfc8684)».
4. ¿Qué es el ataque de reinicio con RST y por qué importa la ventana del número de secuencia?
   Pista: busca «TCP reset attack blind in-window [RFC 5961](https://www.rfc-editor.org/rfc/rfc5961)».
5. ¿Cómo decide RACK cuánto esperar antes de declarar perdido un segmento, y qué es su ventana de reordenamiento?
   Pista: busca «RACK-TLP [RFC 8985](https://www.rfc-editor.org/rfc/rfc8985) reordering window».

## Para saber más

### Para saber más

- [RFC 9293: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293) · la especificación vigente de TCP, en inglés
- [RFC 6298: Computing TCP's Retransmission Timer](https://www.rfc-editor.org/rfc/rfc6298) · el algoritmo de Jacobson y Karels, en inglés
- [RFC 2018: TCP Selective Acknowledgment Options](https://www.rfc-editor.org/rfc/rfc2018) · SACK, en inglés
- [Congestion Avoidance and Control](https://ee.lbl.gov/papers/congavoid.pdf) · el artículo de Van Jacobson de 1988, en inglés
- [Computer Networks: A Systems Approach, «Reliable Byte Stream (TCP)»](https://book.systemsapproach.org/e2e/tcp.html) · Peterson y Davie, libro libre, en inglés
