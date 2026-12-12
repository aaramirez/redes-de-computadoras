---
titulo: "NAT y redes de par a par: hablar sin servidor en el medio"
curso: "Redes de computadoras"
posicion: "Capítulo 12 de 14"
url: https://aaramirez.github.io/redes-de-computadoras/12-nat-y-par-a-par.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# NAT y redes de par a par: hablar sin servidor en el medio

*Tu portátil tiene la dirección 192.168.1.23, que no existe en Internet, y aun así el chat llega a su servidor y vuelve. Detrás hay un traductor que reescribe cada paquete, a veces dos veces. Ese traductor es una bendición para el ahorro de direcciones y un problema para cualquiera que quiera hablar directo con otro usuario. Este capítulo abre la tabla del NAT, la atraviesa con STUN, TURN e ICE, y termina con el chat de par a par en el navegador.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/redes-de-computadoras/12-nat-y-par-a-par.html.

El material de Computación está en proceso de curado: puede tener errores.

## NAT: traducir direcciones y puertos, y la tabla de traducción

En el capítulo 10 el chat versión 4 salió de tu portátil, `192.168.1.23`, hacia `203.0.113.10`. Esa dirección de origen empieza por `192.168`: es **privada** ([RFC 1918](https://www.rfc-editor.org/rfc/rfc1918), *Request for Comments*, el documento numerado donde se publican los estándares de Internet), y ningún router de Internet la reenvía. Algo la cambió por el camino. Ese algo es el **NAT** (*Network Address Translation*, traducción de direcciones de red), y casi todos los hogares del mundo tienen uno. Qué es un NAT, explicado para quien no programa, está en [Cómo funciona un telco](https://aaramirez.github.io/telco/08-los-servicios-invisibles.html); aquí lo miramos como una tabla.

> **Imagínalo así.** Un edificio de oficinas con una sola línea telefónica a la calle. Cuando alguien de adentro llama afuera, la recepcionista anota en una libreta «la extensión 23 llamó al 555-0101 por la línea 7» y sale con el número general. Cuando entra una llamada por la línea 7 desde el 555-0101, consulta la libreta y la pasa a la extensión 23. Si alguien de la calle llama sin que nadie haya salido antes, la recepcionista no tiene ninguna fila en la libreta y no sabe a quién pasarla: cuelga. Esa libreta es la **tabla de traducción**.

La variante que usa casi todo el mundo se llama **NAPT** (*Network Address and Port Translation*), a veces «PAT» o «NAT con sobrecarga». Un NAT de ese tipo guarda una fila por cada conversación, con una pareja interna y una externa:

| Protocolo | Interno | Externo | Destino |
|---|---|---|---|
| UDP | `192.168.1.23:52814` | `100.64.13.58:52814` | `203.0.113.10:4433` |

Con esa fila, el router hace dos cosas. Al **salir** un paquete reescribe la dirección y el puerto de origen y recalcula la suma de verificación de IP y la de UDP o TCP, porque las dos incluyen esos campos. Al **entrar**, usa el destino del paquete para buscar la fila, y si la encuentra revierte el cambio. La fila nace con el primer paquete que sale y **caduca** si pasa un tiempo sin tráfico: las recomendaciones del IETF (*Internet Engineering Task Force*) piden que el tiempo para UDP no baje de 2 minutos, aunque muchos routers de casa lo bajan a 30 s, y por eso las conexiones inactivas envían *keepalives*, paquetes vacíos cada pocos segundos.

El NAT no existe por diseño, sino por escasez: IPv4 tiene unos 4.300 millones de direcciones y no alcanzan. Con puertos de 16 bits, una sola dirección pública permite en teoría unas 64.000 conversaciones por protocolo y destino. Tiene un costo que importa a este curso: rompe el **principio de extremo a extremo** del capítulo 2. Dentro del NAT hay estado (la tabla) que ningún extremo ve, y el paquete que llega sin fila previa no encuentra a quién entregarse.

*Diagrama: **Un paquete que cruza dos NAT.** El portátil envía desde `192.168.1.23:52814`. El router de la casa lo reescribe como `100.64.13.58:52814` y anota una fila; el CGNAT (el NAT del operador) lo reescribe como `198.51.100.130:30221` y anota otra. El servidor solo conoce la última dirección y responde a ella. La respuesta vuelve por las mismas dos tablas, en orden inverso. Abajo, las dos tablas.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/12-nat-y-par-a-par.html#12-diagrama-1))

Fíjate en el puerto: el router de la casa conservó el 52814 (lo habitual) y el CGNAT lo cambió al 30221, porque en esa dirección pública comparten miles de clientes y cada uno necesita puertos distintos.

### Práctica (en la terminal): Comprueba si estás detrás de un NAT y de cuántos

Vas a comparar la dirección que tiene tu computador con la que ve el resto de Internet. Los comandos solo leen. La segunda dirección se la piden los comandos a un servicio público que solo devuelve la dirección pública de quien pregunta, sin registro.

```
# Windows (PowerShell)
Get-NetIPAddress -AddressFamily IPv4 | Select-Object InterfaceAlias, IPAddress
(Invoke-RestMethod https://api.ipify.org)

# macOS
ifconfig | grep "inet "
curl -s https://api.ipify.org

# Linux
ip -4 addr show
curl -s https://api.ipify.org
```

1. Anota la dirección de tu interfaz activa (la de Wi-Fi o Ethernet) y la que devuelve el servicio.
2. Entra a la página de estado de tu router (suele ser `192.168.0.1` o `192.168.1.1`) y mira la dirección de su lado WAN (*Wide Area Network*, la red del operador).

**Qué observar:** si la de tu interfaz y la pública son distintas, estás detrás de un NAT. Si la dirección WAN de tu router también es privada, o está en `100.64.0.0/10`, tu operador usa NAT de doble capa (CGNAT), como Fibra Ejemplo con la casa del capítulo: la WAN `100.64.13.58` no es la dirección que ve Internet.

## Tipos de NAT y por qué el de doble capa del operador complica todo

No todos los NAT se comportan igual cuando un paquete llega de afuera. Dos decisiones lo distinguen:

- **Mapeo** (*mapping*): ¿qué puerto externo asigna? Si cada conversación desde el mismo `192.168.1.23:52814` obtiene el mismo puerto externo sin importar el destino, es un mapeo **independiente del destino**. Si asigna uno nuevo por destino, es **dependiente del destino**.
- **Filtrado** (*filtering*): ¿a quién deja entrar por ese puerto externo? A cualquiera, solo a las direcciones IP a las que se escribió antes, o solo a la pareja exacta de IP y puerto.

Combinadas dan los cuatro tipos clásicos de la terminología de [RFC 3489](https://www.rfc-editor.org/rfc/rfc3489). El [RFC 4787](https://www.rfc-editor.org/rfc/rfc4787), que define cómo debería comportarse un NAT para UDP, abandona esos nombres y pide el mapeo independiente del destino, pero los nombres siguen usándose.

*Diagrama: **Los cuatro tipos de NAT.** Cada fila combina cómo se elige el puerto externo y a quién se deja entrar. Los tres conos reutilizan el mismo puerto para todos los destinos; el simétrico asigna uno distinto por cada destino, lo que impide que un tercero adivine por dónde entrar. A la derecha, qué pasa al intentar atravesarlo con perforación de agujeros.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/12-nat-y-par-a-par.html#12-diagrama-2))

Un **NAT de doble capa** es el caso del operador: el router de tu casa (primera capa) y el **CGNAT** (*Carrier-Grade NAT*, «NAT de nivel de operador», [RFC 6888](https://www.rfc-editor.org/rfc/rfc6888); es la segunda capa) comparten una misma salida. Para un paquete que llega de afuera, hay dos filtros en serie, y el efecto es el del más restrictivo de los dos. Además:

- No puedes abrir un puerto en el CGNAT: el reenvío de puertos que configuras en el router de la casa llega hasta la primera capa y no más. Alojar un servidor en casa deja de ser posible sin una dirección pública (por eso Fibra Ejemplo vende IP fijas, las del pool `198.51.100.0/25`).
- Muchos clientes comparten una dirección, así que tu reputación depende de la de tus vecinos, y algunos sitios los bloquean todos juntos.
- Las conexiones se registran en el operador (una fila por conversación, a veces por bloques de puertos asignados a cada cliente), y eso tiene un costo de cómputo y de memoria que el operador paga.
- La salida desde la casa del chat es `100.64.13.58`, del pool `100.64.12.0/22`, luego `198.51.100.130`, del pool público `198.51.100.128/26`: 64 direcciones para todos los clientes del barrio.

IPv6 existe en gran parte para quitar esta capa: con direcciones suficientes para que cada dispositivo tenga una, el NAT deja de ser necesario (el prefijo `2001:db8:fe12:3400::/56` de la casa bastaría para 256 redes). Los cortafuegos siguen existiendo, pero hacia IPv6 el paquete de otro usuario llega con su dirección real.

## Atravesar el NAT: perforación de agujeros con UDP, STUN y TURN

Imagina que los extremos A (tu portátil, en casa) y B (un teléfono en la red móvil) quieren hablar sin pasar por el servidor del chat. Cada uno está detrás de su NAT. Si A escribe a la dirección pública de B, el NAT de B no tiene fila para A y descarta el paquete. Si B escribe a A, lo mismo. Hay un problema doble: cada uno **no sabe su propia dirección pública**, y cada NAT solo deja entrar lo que respondió a algo que salió.

La solución es la **perforación de agujeros** (*hole punching*; Ford, Srisuresh y Kegel, 2005). Se hace en dos pasos.

**Primero, averiguar tu dirección vista desde afuera.** Eso hace **STUN** (*Session Traversal Utilities for NAT*, [RFC 8489](https://www.rfc-editor.org/rfc/rfc8489)): un servidor público, `stun.redes.example` (`203.0.113.20`, puerto 3478), te devuelve la dirección y el puerto desde los que le llegó tu paquete. Es un protocolo de una sola pregunta. El cliente envía un *Binding Request* por UDP y el servidor responde con el atributo `XOR-MAPPED-ADDRESS`: la dirección y el puerto que vio, cada uno combinado mediante **XOR** (*exclusive or*, o exclusivo: cada bit sale 1 si los dos bits comparados difieren y 0 si son iguales) con una constante (el *magic cookie* `0x2112A442`; el puerto, con sus 16 bits altos). Para `198.51.100.130:30221` el puerto sale `0x760D ⊕ 0x2112 = 0x571F` (22303) y la dirección, `231.33.192.192`. Se hace así para que un NAT que busca direcciones en el contenido de los paquetes y las «arregla» no estropee la respuesta.

**Segundo, salir los dos a la vez.** A y B se pasan sus direcciones por un canal que ya existe, el servidor del chat (una conexión **WebSocket**: un canal bidireccional sobre TCP que se abre con una petición HTTP y queda abierto), que aquí solo **señaliza** (*signaling*: ayuda a ponerse de acuerdo, no lleva los datos). Entonces cada uno envía un paquete UDP a la dirección del otro. El de A llega al NAT de B, que todavía no tiene fila y lo descarta, pero el NAT de A **ya abrió su fila** hacia B. El de B llega al NAT de A, que ahora sí tiene una fila que lo espera, y pasa. Desde ahí hablan directo.

*Diagrama: **STUN y perforación, caso con B de cono.** A y B preguntan a STUN cuál es su dirección externa (198.51.100.130:30221 y 192.0.2.201:61844). Se las pasan por el servidor del chat. El primer paquete directo de A muere en el NAT de B (línea punteada), pero deja abierta la fila de A; el de B pasa, y desde ese momento los datos van sin servidor intermedio. Con el B simétrico del curso, el paso ⑤ saldría desde otro puerto (61845, como en el laboratorio) y el NAT de A, de puerto restringido, lo descartaría: ese es el caso que falla. Los puertos de STUN son los de la conexión QUIC del capítulo 14, por simplicidad del dibujo; un socket de WebRTC real tendría los suyos.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/12-nat-y-par-a-par.html#12-diagrama-3))

Esto funciona mientras el **mapeo sea independiente del destino**: el puerto que STUN vio es el mismo que el NAT usará hacia el otro extremo. Con un NAT simétrico, el puerto hacia STUN no es el puerto hacia B, y la dirección que se intercambió es inútil. Si los dos son simétricos, o uno es simétrico y el otro de puerto restringido, la perforación falla. La lectura de las dos columnas es la del laboratorio.

> **Laboratorio interactivo: Dos pares detrás de NAT distintos: elige el tipo de cada NAT y mira si la perforación funciona o hace falta TURN**
>
> Cambia el tipo del NAT de la casa, el del CGNAT y el de la red móvil de B. Con los valores del capítulo (la casa y el CGNAT de puerto restringido, B simétrico) la perforación falla y el chat necesita TURN. Cambia el NAT de B a «cono con dirección restringida» y mira cómo funciona. Quita el servidor TURN y mira qué pasa con el caso difícil.
>
> Reglas del laboratorio: el tipo efectivo de un extremo con dos NAT es el más restrictivo de los dos. La perforación falla si ambos son simétricos o si uno es simétrico y el otro de puerto restringido; en los demás casos funciona. Cuando falla, el tráfico pasa por TURN (relevo) si existe. Los puertos son los de ejemplo del capítulo; por simplicidad se reutilizan los de la conexión QUIC del capítulo 14 (52814 en el portátil, 30221 en el CGNAT), aunque un socket de WebRTC real tendría los suyos.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/12-nat-y-par-a-par.html#12-lab-1

Cuando la perforación falla, queda el plan B: **TURN** (*Traversal Using Relays around NAT*, [RFC 8656](https://www.rfc-editor.org/rfc/rfc8656)). Un servidor con dirección pública, aquí `203.0.113.20` en el puerto 3478 (el mismo que STUN, por simplicidad), **retransmite** los paquetes: A y B le hablan a él y él los pasa. Funciona siempre, pero el servidor paga el ancho de banda de los dos y añade su retardo. En una llamada de video con WebRTC (la tecnología del navegador que veremos en el apartado siguiente), casi todo el tráfico va directo y una minoría usa relevo, pero esa minoría son justo los usuarios detrás de los NAT más estrictos.

## ICE y WebRTC: probar candidatos hasta encontrar un camino

Cada extremo tiene varias maneras posibles de ser alcanzado, y no sabe cuál servirá. **ICE** (*Interactive Connectivity Establishment*, [RFC 8445](https://www.rfc-editor.org/rfc/rfc8445)) las prueba todas. Cada manera es un **candidato** (*candidate*), una pareja de dirección y puerto con su tipo:

- **Host**: la dirección de tu interfaz, `192.168.1.23:52814`. Sirve si ambos están en la misma red.
- **Reflexivo del servidor** (*server reflexive*): la que STUN vio, `198.51.100.130:30221`.
- **De relevo** (*relayed*): la que TURN te asignó, `203.0.113.20:49300`.

Cada extremo reúne los suyos, se los manda al otro por la señalización, y forma las parejas. Las prueba en **orden de prioridad** (host antes que reflexivo antes que relevo) con paquetes STUN entre pares, que se llaman **comprobaciones de conectividad**. La primera pareja que responde en ambos sentidos se nomina, y ICE sigue probando por si aparece una mejor.

*Diagrama: **Candidatos de ICE y pila de WebRTC.** A la izquierda, los tres candidatos de A, los de B y las parejas que se prueban: host con host (no llega, redes privadas distintas), reflexivo con reflexivo (falla con A de puerto restringido y B simétrico) y relevo con relevo (responde). B es simétrico, así que hacia A su NAT usaría un puerto distinto del que vio STUN. A la derecha, la pila del canal de datos: ICE deja el camino UDP, DTLS lo cifra, SCTP reparte flujos y el chat usa el canal de datos. Los puertos de A son, otra vez, los de la conexión QUIC del capítulo 14 por simplicidad.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/12-nat-y-par-a-par.html#12-diagrama-4))

**WebRTC** (*Web Real-Time Communication*) es el conjunto de interfaces del navegador que une todo esto. Para el chat, el interés es el **canal de datos** (*data channel*), `RTCDataChannel`: una conexión de par a par para mensajes arbitrarios. Tiene tres capas bajo la aplicación:

1. **ICE** busca la pareja de direcciones por la que pasa UDP.
2. **DTLS** (*Datagram Transport Layer Security*) cifra el tráfico con TLS adaptado a datagramas, con claves acordadas entre A y B; el cifrado es de extremo a extremo y el servidor no lo ve, siempre que la señalización sea confiable (por ella viajan las huellas de los certificados) o que la huella se verifique por otro medio (los detalles están en [Criptografía](https://aaramirez.github.io/criptografia/temario.html)).
3. **SCTP** (*Stream Control Transmission Protocol*) encapsula varios flujos y ofrece, por canal, entrega ordenada o no, y confiable o no. Corre dentro de DTLS, sobre UDP.

Las dos puntas se ponen de acuerdo con la **oferta y la respuesta** (*offer* y *answer*), dos textos en formato **SDP** (*Session Description Protocol*) que incluyen los candidatos, las huellas de los certificados DTLS y las capacidades. WebRTC no define cómo viajan: eso es la señalización, la tarea del servidor del chat.

*Diagrama: **ICE y WebRTC paso a paso.** Cuatro participantes: el extremo A, la señalización del chat, el servidor STUN y el extremo B. ① A envía su oferta SDP y B la recibe; ② B responde con su respuesta SDP; ③ cada uno pregunta a STUN su dirección vista desde fuera; ④ los candidatos nuevos se envían a medida que aparecen (*trickle ICE*); ⑤ los dos prueban parejas con paquetes STUN directos (el primero muere en el NAT de B y el segundo pasa; con el B simétrico del curso fallarían y ICE usaría el relevo); ⑥ A nomina la pareja y ⑦ DTLS y SCTP abren el canal. Se lee de arriba abajo; las barras de la derecha agrupan las fases.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/12-nat-y-par-a-par.html#12-diagrama-6))

### Práctica (en el navegador): Mira los candidatos de ICE de tu navegador

Vas a pedirle a tu navegador que reúna candidatos con un servidor STUN público, como haría el chat. Abre `https://webrtc.github.io/samples/src/content/peerconnection/trickle-ice/` (la página de ejemplos oficial de WebRTC; no pide registro). Deja el servidor `stun:stun.l.google.com:19302` que trae, pulsa **Gather candidates** y espera.

1. Mira la tabla: cada fila es un candidato con su tipo (`host`, `srflx`, y `relay` si añades un TURN).
2. Compara la dirección `srflx` con la pública que anotaste en la práctica del primer apartado.
3. Compara la dirección `host` con la de tu interfaz. Los navegadores modernos pueden ocultarla con un nombre `xxxx.local` (mDNS, *multicast DNS*: resolución de nombres por difusión en la red local) para proteger tu privacidad.

**Qué observar:** el candidato `srflx` es la dirección y el puerto que un servidor STUN ve de ti. Si tu operador usa CGNAT, será una dirección compartida con otros clientes, y si cambias de red (de Wi-Fi a datos móviles) cambiará.

## Redes superpuestas y tablas de *hash* distribuidas: Kademlia y la distancia XOR

Hasta aquí el servidor del chat sigue ahí: señaliza. ¿Se puede quitar también eso? Para que cada nodo encuentre a otro sin un directorio central, hace falta una red **superpuesta** (*overlay*): una red lógica de nodos encima de Internet, donde cada nodo conoce a unos pocos, y entre todos guardan un directorio.

> **Imagínalo así.** Una biblioteca sin catálogo central. Cada libro tiene un número de 6 cifras en binario, y cada socio también. La regla: el libro **vive** con el socio cuyo número se parece más al suyo. Para encontrarlo, le preguntas a quien conozcas con el número más parecido, y esa persona te dice a quién conoce todavía más parecido. En pocas preguntas llegas.

Eso es una **tabla de *hash* distribuida** (*distributed hash table*, DHT), el equivalente en red de la tabla hash que viste en [Algoritmos](https://aaramirez.github.io/algoritmos/05-tablas-hash.html): se guardan parejas clave-valor, repartidas entre muchos nodos. **Kademlia** (Maymounkov y Mazières, 2002) es la que usan BitTorrent (el protocolo de intercambio de archivos entre pares, en su DHT sin *trackers*, los servidores que listan a los pares), la red de la criptomoneda Ethereum y IPFS (*InterPlanetary File System*, un sistema de archivos distribuido). Sus ideas:

- Cada nodo y cada clave tienen un identificador de la misma longitud; aquí, 6 bits, para una red de 64 nodos (en la real son 160 o 256).
- La **distancia** entre dos identificadores es su XOR (la operación bit a bit de STUN) leído como número. Es una distancia de verdad: `d(a,a) = 0`, es simétrica y cumple la desigualdad triangular. Entre 5 (`000101`) y 42 (`101010`), `d = 101111`, es decir 47.
- Cada nodo mantiene **buckets** (*k-buckets*): para cada posición `i`, una lista de contactos cuya distancia a él empieza por `i` ceros seguidos de un 1. Hay pocos nodos lejanos que conocer en cada tramo y todos son útiles: el primer bucket cubre la mitad de la red, el siguiente la cuarta parte, y así.
- Una **búsqueda** pregunta al contacto más cercano a la clave. Ese contacto está en la mitad del espacio que comparte con la clave un prefijo al menos un bit más largo; así, cada salto elimina por lo menos el bit más alto de la distancia.

*Diagrama: **Una búsqueda en 64 nodos.** El nodo 5 busca la clave 42. Camino 5, 48, 33, 43, 42, con distancias XOR 47, 26, 11, 1 y 0. El bit más alto de la distancia (el que decide la mitad del espacio) baja en cada salto: de la posición 5 a la 4, la 3, la 0 y el final. A la derecha, la operación XOR en cada salto.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/12-nat-y-par-a-par.html#12-diagrama-5))

El resultado es el que aparece en el laboratorio: con N nodos, una búsqueda toma a lo sumo log₂ N saltos (6 aquí, unos 20 con un millón de nodos), y cada nodo guarda solo del orden de log N contactos. Es la misma idea que una búsqueda binaria, repartida entre computadores que se pueden caer a cualquier hora: por eso cada bucket guarda hasta `k` contactos (20 en el diseño original), y se prefieren los más antiguos, que según los datos de los autores tienen más probabilidad de seguir ahí.

> **Laboratorio interactivo: Kademlia: busca una clave en una red de 64 nodos y mira cómo cada salto elimina un bit de la distancia XOR**
>
> Elige el nodo que busca, la clave y la semilla que decide los contactos. Avanza salto a salto y compara las distancias en binario. Con la semilla 1 y la búsqueda del 5 al 42 el camino es 5, 48, 33, 43 y 42. Prueba claves lejanas y cercanas y cuenta los saltos: nunca pasan de 6.
>
> Cada nodo conoce un contacto por cada «bucket» i (los nodos cuya distancia XOR tiene el bit i como el más alto); la semilla decide cuál. Con la semilla 1, desde el 5 hasta la clave 42: 5, 48, 33, 43 y 42, con distancias 47, 26, 11, 1 y 0. En la red real cada bucket guarda hasta k contactos y la búsqueda pregunta a varios a la vez.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/12-nat-y-par-a-par.html#12-lab-2

## El chat, versión 5: de par a par en el navegador con WebRTC

El chat versión 5 corre en dos pestañas del navegador y el servidor `chat.redes.example` solo reparte ofertas y respuestas. El esquema:

1. A abre una `RTCPeerConnection` con `iceServers: [{urls: "stun:stun.redes.example:3478"}]` (y, para el caso difícil, un servidor TURN con sus credenciales) y crea un canal con `createDataChannel("chat")`.
2. A llama a `createOffer()` y `setLocalDescription`. Conforme ICE reúne candidatos, A los envía por el WebSocket del chat a B (*trickle ICE*: no espera a tenerlos todos).
3. B recibe la oferta con `setRemoteDescription`, llama a `createAnswer()` y la devuelve con sus candidatos.
4. ICE prueba parejas. Cuando una funciona, el canal se abre (`onopen`) y A y B se escriben directo; el servidor del chat ya no ve ningún mensaje.

Lo que cambia respecto a la versión 4 es lo que el servidor sabe. Antes, cada mensaje pasaba por él cifrado por QUIC solo hasta el servidor; ahora el cifrado DTLS es de extremo a extremo, siempre que la señalización sea confiable o que se verifique la huella del certificado por otro medio. Lo que no cambia: sigue haciendo falta un servidor para que A y B se **encuentren**, y TURN para los NAT que no se dejan perforar. Si el chat debe seguir funcionando sin ningún servidor propio, entran las DHT del apartado anterior para publicar «dónde estoy», y el problema de que muchos pares guarden el mismo dato sin ponerse en conflicto pasa a [Sistemas distribuidos](https://aaramirez.github.io/sistemas-distribuidos/temario.html).

### Práctica (en el navegador): Un canal de datos entre dos pestañas, con la señalización a mano

Vas a hacer lo que el servidor del chat hace, pegando a mano los textos entre las consolas de dos pestañas del mismo navegador (Chrome o Edge; en Firefox la consola se abre con Ctrl+Shift+K). Abre dos pestañas en una página cualquiera y, en cada una, abre las herramientas de desarrollo con F12 y la pestaña Console. La primera vez que pegues texto, Chrome y Edge piden que escribas `allow pasting` y pulses Enter para permitirlo (es una protección contra el engaño de pegar código ajeno; Firefox también lo pide). En la pestaña 1 (la oferta), pega estas líneas, una por una:

```
pc = new RTCPeerConnection({iceServers: [{urls: "stun:stun.l.google.com:19302"}]})
ch = pc.createDataChannel("chat")
ch.onmessage = e => console.log("llegó:", e.data)
ch.onopen = () => console.log("canal abierto")
pc.onicecandidate = e => { if (!e.candidate) console.log("OFERTA:", btoa(JSON.stringify(pc.localDescription))) }
pc.createOffer().then(o => pc.setLocalDescription(o))
```

Copia el texto largo que sigue a `OFERTA:`. En la pestaña 2 (la respuesta), pega estas líneas y, en la última, cambia `PEGA_AQUI` por el texto copiado, dentro de las comillas:

```
pc = new RTCPeerConnection({iceServers: [{urls: "stun:stun.l.google.com:19302"}]})
pc.ondatachannel = e => { ch = e.channel; ch.onmessage = m => console.log("llegó:", m.data); ch.onopen = () => console.log("canal abierto") }
pc.onicecandidate = e => { if (!e.candidate) console.log("RESPUESTA:", btoa(JSON.stringify(pc.localDescription))) }
pc.setRemoteDescription(JSON.parse(atob("PEGA_AQUI"))).then(() => pc.createAnswer()).then(a => pc.setLocalDescription(a))
```

Copia el texto que sigue a `RESPUESTA:`, vuelve a la pestaña 1 y ejecuta `pc.setRemoteDescription(JSON.parse(atob("PEGA_AQUI")))` con ese texto. Cuando las dos pestañas muestren `canal abierto`, escribe `ch.send("hola")` en una y mira la otra.

**Qué observar:** la oferta decodificada (`atob(...)`) contiene los candidatos de ICE, las huellas del certificado de DTLS y el puerto de SCTP. Ni un solo byte del mensaje pasó por un servidor: solo STUN vio tu dirección. En `chrome://webrtc-internals` verás el par de candidatos elegido y los bytes enviados.

## Lo que no se resuelve aquí: replicación y consenso están en Sistemas distribuidos

Una DHT te encuentra el nodo responsable de una clave, pero no garantiza que el dato exista cuando ese nodo se apaga. Para eso se **replica** el valor en los `k` nodos más cercanos, y se vuelve a publicar de vez en cuando. Qué pasa cuando dos réplicas discrepan, cómo se acuerdan los nodos sobre un orden de eventos y por qué no se puede tener consistencia y disponibilidad a la vez durante una partición de la red, es la materia de [Sistemas distribuidos](https://aaramirez.github.io/sistemas-distribuidos/temario.html). La seguridad de una DHT abierta (ataques *Sybil*, en los que un atacante crea miles de identidades para acercarse a una clave y controlarla) se trata en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html).

> **Un caso real.** Un operador FTTH de la región pasó a todos sus clientes nuevos a CGNAT porque se le acabaron las direcciones públicas. Poco después llegaron reclamos que parecían no tener relación: las videollamadas entre dos clientes de su red se cortaban a los pocos minutos, una consola de videojuegos mostraba «tipo de NAT estricto» y los servicios de cámaras de seguridad que abren un puerto en casa dejaron de funcionar. La causa común era la doble capa: el filtrado del CGNAT impedía la perforación entre ciertos tipos de NAT y los tiempos de caducidad de UDP del equipo del operador eran más cortos que los keepalives de algunos servicios. El operador ofreció una IP pública fija como opción, subió el tiempo de caducidad y repartió IPv6 en toda la red, y la mayoría de los reclamos desapareció, porque el tráfico en IPv6 no atraviesa NAT.

> **En la práctica.** **Diseña para el NAT, no contra él.** Si tu aplicación necesita que dos usuarios hablen directo, usa ICE y ten siempre un servidor TURN: una parte de las conexiones lo necesita, y justo la de los usuarios con los NAT más estrictos. Envía *keepalives* a los 15 o 20 s para que las filas del NAT no caduquen. Y publica también IPv6 (un registro `AAAA`): con IPv6 no hay NAT y casi nunca hace falta TURN.

## La idea clave

Un NAT es una tabla de traducción que se llena con lo que **sale**: lo que llega sin una fila previa no tiene a quién entregarse. Atravesarlo es hacer que **los dos lados salgan a la vez**: STUN descubre la dirección vista desde fuera, la señalización la intercambia, ICE prueba candidatos y, si el NAT es simétrico, TURN retransmite. Sin servidor central, las DHT como Kademlia guardan el directorio entre los propios pares, con una búsqueda de log N saltos en la que cada salto reduce a la mitad el espacio de nodos posibles (un bit menos en la distancia XOR).

## Pruébate

### Pruébate

- **¿Qué tiene que pasar para que una respuesta de afuera atraviese un NAT?**
  Respuesta: Que antes haya salido algo hacia ese destino y quede una fila en la tabla de traducción; sin fila, el NAT no sabe a qué dirección interna entregar el paquete y lo descarta.
- **¿Por qué falla la perforación entre un NAT simétrico y uno de puerto restringido?**
  Respuesta: Porque el simétrico asigna un puerto distinto por destino: el que STUN vio no es el que se usará hacia el otro extremo, y el de puerto restringido solo deja pasar la pareja exacta de IP y puerto, que no coincide.
- **¿Por qué la respuesta de STUN usa XOR con una constante en lugar de mandar la dirección tal cual?**
  Respuesta: Para que los NAT y *gateways* que buscan direcciones dentro del contenido de los paquetes y las reescriben no la modifiquen por error.
- **¿Cuál es la diferencia entre un candidato `srflx` y uno `relay`?**
  Respuesta: El reflexivo es la dirección que un servidor STUN vio al llegar tu paquete; el de relevo es una dirección en el servidor TURN que retransmite el tráfico. El primero permite un camino directo; el segundo, siempre existe pero consume el ancho de banda del servidor.
- **En Kademlia, ¿qué distancia XOR hay entre los nodos 5 y 42 y a cuántos saltos está el nodo 5 de la clave 42 con la semilla 1?**
  Respuesta: `000101 ⊕ 101010 = 101111`, es decir 47. Con la semilla 1 son 4 saltos: 5, 48, 33, 43 y 42.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el NAT64 y el DNS64, y cómo permiten que un cliente solo con IPv6 alcance servidores solo con IPv4?
   Pista: busca «NAT64 DNS64 [RFC 6146](https://www.rfc-editor.org/rfc/rfc6146)».
2. ¿Qué es el reenvío de puertos automático con UPnP y NAT-PMP, y qué riesgos de seguridad tiene?
   Pista: busca «UPnP IGD port mapping security risks» y «PCP [RFC 6887](https://www.rfc-editor.org/rfc/rfc6887)».
3. ¿Cómo sobrevive una conexión QUIC a que el NAT cambie la dirección del cliente?
   Pista: busca «QUIC connection ID NAT rebinding [RFC 9000](https://www.rfc-editor.org/rfc/rfc9000)».
4. ¿Qué cambia S/Kademlia respecto a Kademlia para que un atacante no pueda elegir sus propios identificadores, y qué costo le impone eso a un nodo nuevo?
   Pista: busca «S/Kademlia crypto puzzle node ID».
5. ¿Qué es la traducción de direcciones en el borde con *hairpinning* y por qué un servidor en tu propia red a veces no se alcanza con la dirección pública?
   Pista: busca «NAT hairpinning loopback».

## Para saber más

### Para saber más

- [RFC 8445: Interactive Connectivity Establishment (ICE)](https://www.rfc-editor.org/rfc/rfc8445) · el estándar de ICE, en inglés
- [RFC 4787: NAT Behavioral Requirements for UDP](https://www.rfc-editor.org/rfc/rfc4787) · mapeo y filtrado, en inglés
- [Peer-to-Peer Communication Across Network Address Translators (Ford, Srisuresh y Kegel)](https://bford.info/pub/net/p2pnat/) · el artículo de la perforación de agujeros, en inglés
- [Kademlia: A Peer-to-peer Information System Based on the XOR Metric](https://pdos.csail.mit.edu/~petar/papers/maymounkov-kademlia-lncs.pdf) · el artículo original, en inglés
- [WebRTC samples: Trickle ICE](https://webrtc.github.io/samples/src/content/peerconnection/trickle-ice/) · para ver los candidatos de tu navegador
