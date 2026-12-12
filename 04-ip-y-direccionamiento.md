---
titulo: "IP: datagramas, direcciones y el prefijo más largo"
curso: "Redes de computadoras"
posicion: "Capítulo 04 de 14"
url: https://aaramirez.github.io/redes-de-computadoras/04-ip-y-direccionamiento.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# IP: datagramas, direcciones y el prefijo más largo

*El mensaje del chat ya sabe salir de tu portátil por un cable o por Wi-Fi hasta el router de la casa. Pero el servidor está a mil kilómetros y entre los dos hay decenas de redes distintas. IP es el protocolo que las une: pone una dirección de origen y una de destino en cada paquete y deja que cada router decida, sin recordar nada, hacia dónde mandarlo. Este capítulo abre esa cabecera campo por campo, explica cómo un router encuentra la ruta en una tabla de un millón de entradas, qué pasa cuando un paquete no cabe en un enlace y cómo se descubre el camino con `traceroute`.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/redes-de-computadoras/04-ip-y-direccionamiento.html.

El material de Computación está en proceso de curado: puede tener errores.

## El servicio de IP: datagramas sin garantías, del mejor esfuerzo

El chat de este curso corre en tu portátil (el extremo A, `192.168.1.23`, en una casa de Bellavista) y habla con un servidor en la nube (`chat.redes.example`, `203.0.113.10`). El *socket* del capítulo 1 le entrega al sistema operativo unos pocos bytes y una dirección de destino. De ahí en adelante, todo lo que ocurre es trabajo de la capa de red, y su protocolo es **IP** (*Internet Protocol*, protocolo de Internet).

> **Imagínalo así.** Piensa en el correo postal con sobres sin acuse de recibo. Escribes en cada sobre la dirección de destino y la de remitente, y lo echas al buzón. Cada oficina de correos que lo recibe mira solo la dirección de destino, lo pasa a la siguiente oficina que le parece más cercana y se olvida de él. No sabe si es el primer sobre de una carta larga ni si el anterior llegó. Si una oficina se incendia, el sobre se pierde y nadie avisa. Los sobres de una misma carta pueden tomar caminos distintos y llegar en desorden. Eso es IP.

IP ofrece un servicio de **datagramas** (*datagrams*, paquetes independientes) con **entrega del mejor esfuerzo** (*best effort*): intenta entregar cada uno, pero no promete que llegue, que llegue una sola vez, que llegue en orden ni que llegue sin errores en los datos. No hay conexión ni estado por flujo en los routers. Esta renuncia, que parece una debilidad, es la decisión de diseño más importante de Internet: se apoya en el principio de extremo a extremo del capítulo 2. Como los routers no guardan estado por conversación, son simples, rápidos y baratos de reemplazar, y pueden fallar sin que las conversaciones mueran. La confiabilidad, cuando alguien la necesita, la agrega **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión) en los extremos (capítulos 7 y 8).

El servicio se cumple con dos funciones. **Reenvío** (*forwarding*) es lo que hace un router con cada paquete, en nanosegundos: mira la dirección de destino, busca en su tabla de reenvío y lo manda por una interfaz de salida. **Enrutamiento** (*routing*) es lo que hace la red, en segundos o minutos, para llenar esas tablas: los protocolos de los capítulos 5 y 6. Este capítulo trata del reenvío y de la dirección que lo hace posible.

## La cabecera IPv4 campo por campo: TTL, protocolo, suma de verificación

Cada datagrama lleva una cabecera de 20 bytes (más si trae opciones) delante de sus datos. La figura muestra la del primer paquete que sale de tu portátil cuando escribes «hola» al chat: 25 bytes de TCP (20 de su cabecera y 5 de texto) dentro de 20 de IP.

*Diagrama: **La cabecera de IPv4 con los valores de un datagrama del chat.** Cada fila tiene 32 bits y el ancho de cada campo es proporcional a su tamaño. En verde, lo que sirve para fragmentar; en naranja, lo que sirve para viajar (tiempo de vida, protocolo y suma de verificación); en rosa, las direcciones. A la derecha, para qué sirve cada fila. Las direcciones se reescriben si hay NAT (*Network Address Translation*, traducción de direcciones de red: un equipo cambia las direcciones de los paquetes que pasan, como verás en el capítulo 12). Los valores salen de un script: la suma de verificación 0x20BB es la real de esos bytes.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/04-ip-y-direccionamiento.html#04-diagrama-1))

Los campos, en el orden en que viajan:

- **Versión** (*version*): 4. Un router que recibe otro valor no sabe leer el resto.
- **IHL** (*Internet Header Length*, longitud de la cabecera): cuántas palabras de 32 bits mide la cabecera. Con 5 son 20 bytes; el máximo, 15, da 60. Existe porque las opciones hacen variable el tamaño.
- **DSCP** (*Differentiated Services Code Point*) y **ECN** (*Explicit Congestion Notification*): 6 y 2 bits para pedir un trato de prioridad y para avisar de congestión sin descartar. La calidad de servicio de un operador está en [Cómo funciona un telco](https://aaramirez.github.io/telco/26-calidad-de-servicio.html); ECN vuelve en el capítulo 9.
- **Longitud total** (*total length*): 16 bits, así que un datagrama mide como máximo 65.535 bytes.
- **Identificación, indicadores y desplazamiento del fragmento** (*identification*, *flags*, *fragment offset*): los tres campos de la fragmentación, que veremos en la sección 5. El bit **DF** (*Don't Fragment*) prohíbe partir el paquete.
- **TTL** (*Time To Live*, tiempo de vida): un contador de 8 bits que cada router baja en 1. Si llega a 0, el router descarta el paquete. Sin él, un bucle de enrutamiento dejaría paquetes dando vueltas para siempre. Los sistemas arrancan con 64 (Linux y macOS) o 128 (Windows).
- **Protocolo** (*protocol*): qué hay dentro de los datos. 6 es TCP, 17 es UDP (*User Datagram Protocol*) y 1 es ICMP (*Internet Control Message Protocol*, que se explica en la sección 6). Es el equivalente, un nivel más abajo, del número de puerto del capítulo 1.
- **Suma de verificación de la cabecera** (*header checksum*): 16 bits calculados solo sobre la cabecera, no sobre los datos.
- **Dirección de origen y de destino**: 32 bits cada una.

La suma de verificación merece un segundo vistazo, porque su cálculo es de los más simples de Internet. Se parte la cabecera en palabras de 16 bits, se suman en complemento a uno (el acarreo que se sale por la izquierda se suma de nuevo por la derecha) y se guarda el complemento del resultado. El receptor suma todo, incluida la suma guardada, y debe obtener 0xFFFF; si no, hay un bit dañado y el paquete se descarta sin aviso. Con el TTL de salida de 64, la suma de la figura es 0x20BB. El primer router baja el TTL a 63 y debe recalcularla: da 0x21BB. Como el TTL ocupa el byte alto de una palabra de 16 bits, bajarlo en 1 resta 0x0100 de esa palabra y, como la suma guarda el complemento, la suma de verificación sube 0x0100 (de 0x20BB a 0x21BB). Por eso los routers actualizan la suma de forma incremental en vez de recalcularla entera ([RFC 1624](https://www.rfc-editor.org/rfc/rfc1624): un RFC, *Request for Comments*, es un documento técnico de Internet, y este es informativo, no una norma). IPv6 eliminó este campo: el enlace ya detecta errores con su CRC (capítulo 3) y TCP los detecta de extremo a extremo.

Fíjate en lo poco que cabe en esa cabecera. No hay un identificador de conexión ni de ruta: el router tiene únicamente el destino para decidir. Todo lo demás de este capítulo se deriva de ese hecho.

## CIDR y la agregación de rutas

Una dirección IPv4 son 32 bits y se escribe en cuatro bytes en decimal, `192.168.1.23`. Al principio, las direcciones se repartían en clases fijas (A, B y C, con redes de 16 millones, 65.536 o 256 direcciones). Esa rigidez desperdiciaba direcciones y, peor, hacía crecer la tabla de rutas sin freno. En 1993 se adoptó **CIDR** (*Classless Inter-Domain Routing*, enrutamiento entre dominios sin clases; [RFC 1519](https://www.rfc-editor.org/rfc/rfc1519), hoy [RFC 4632](https://www.rfc-editor.org/rfc/rfc4632)). Con CIDR, cada red es un **prefijo**: una dirección y un número de bits que son la parte de red. `198.51.100.0/24` significa «las direcciones cuyos primeros 24 bits son los de 198.51.100»; quedan 8 bits de hosts, 256 direcciones.

El cálculo de subredes paso a paso (máscaras, direcciones de red y de difusión) está en el [apéndice de direccionamiento IP de Cómo funciona un telco](https://aaramirez.github.io/telco/apendice-g-direccionamiento-ip.html). Aquí importa otra cosa: un prefijo es un **conjunto de direcciones** y los prefijos se pueden contener unos a otros.

Fibra Ejemplo, el operador de la casa, tiene el bloque `198.51.100.0/24`. Dentro de él reparte:

| Prefijo | Direcciones | Para qué |
|---|---|---|
| `198.51.100.0/25` | 128 | IP fijas de clientes |
| `198.51.100.128/26` | 64 | el pool público del CGNAT (*Carrier-Grade NAT*, el NAT de nivel de operador) |
| `198.51.100.192/26` | 64 | libres |
| `198.51.100.53/32` | 1 | el resolvedor DNS (*Domain Name System*) del operador |

Hacia afuera, Fibra Ejemplo no necesita contarle a Internet esa distribución: anuncia un solo prefijo, el `/24`. Eso es la **agregación de rutas** (*route aggregation*): reemplazar muchas rutas por una que las cubre. Es lo que hace que la tabla de Internet quepa en un router. La tabla global de IPv4 tiene del orden de un millón de prefijos; sin CIDR y sin agregación tendría que tener un renglón por cada una de los más de cuatro mil millones de direcciones posibles, o por cada red clásica de cada empresa.

La agregación también tiene su cara contraria, la **desagregación**: anunciar prefijos más específicos que el agregado, por ejemplo para repartir la carga entre dos salidas. Es útil, pero cada prefijo extra ocupa memoria en miles de routers, y es una herramienta ideal para un ataque de secuestro, como verás en el capítulo 6, el de BGP (*Border Gateway Protocol*).

## La búsqueda del prefijo más largo con un trie binario

Con prefijos que se contienen, una dirección puede coincidir con varias rutas a la vez. La tabla de reenvío del router de Centro, `R-C`, de la red troncal de Fibra Ejemplo, lo muestra. Su última ruta lleva al **IX-CE** (*Internet eXchange Point* de Ciudad Ejemplo, el punto de intercambio: el switch donde Fibra Ejemplo y Nube Ejemplo conectan sus redes):

| Prefijo | Siguiente salto |
|---|---|
| `0.0.0.0/0` | tránsito |
| `198.51.100.0/24` | R-P |
| `198.51.100.0/25` | R-V |
| `198.51.100.128/26` | R-P |
| `198.51.100.53/32` | local |
| `203.0.113.0/24` | IX-CE |

El destino `198.51.100.53` coincide con cuatro renglones: el `/0`, el `/24`, el `/25` y el `/32`. La regla es la **coincidencia del prefijo más largo** (*longest prefix match*): gana el más específico, el que tiene más bits en común. Aquí, el `/32`, y el paquete se entrega al resolvedor, que vive en ese router. `198.51.100.130` coincide con el `/0`, el `/24` y el `/26`, y sale hacia `R-P`. Fíjate en que el `/25` sale por otra interfaz que el `/24` general: es una excepción, la de las IP fijas de clientes, que en este ejemplo viven detrás de `R-V`. Y el `/26` del CGNAT es redundante, porque tiene el mismo siguiente salto que el `/24`; un buen sistema de gestión lo agregaría.

¿Cómo se busca rápido? Recorrer la tabla renglón por renglón costaría un millón de comparaciones por paquete. Un **trie binario** (*binary trie*, o árbol de prefijos) lo resuelve con una estructura que ya conoces de Algoritmos: un árbol donde cada nivel decide por un bit de la dirección. Se parte de la raíz; si el bit es 0 se baja por la rama izquierda y si es 1 por la derecha. Cada nodo que corresponde a un prefijo guarda su siguiente salto. Se baja hasta que no haya rama que seguir y la respuesta es el **último nodo con ruta** que se pasó. Como mucho se hacen 32 pasos, sin importar si la tabla tiene seis rutas o un millón. Cuesta lo mismo que una búsqueda en una tabla *hash* de una sola clave, y las tablas *hash* no sirven para esto, porque una dirección no coincide exactamente con nada: coincide con prefijos de longitud desconocida.

*Diagrama: **La tabla de `R-C` como un trie.** Para no dibujar 32 niveles se comprimen las ramas que no tienen ruta (en la práctica se llaman árboles *Patricia* o de ruta comprimida). Las etiquetas de cada arista son los bits que se consumen. En naranja, la búsqueda de `198.51.100.130`: pasa por el `/24`, sigue por los bits «10» y se detiene en el `/26`, que no tiene hijos; esa es la ruta ganadora.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/04-ip-y-direccionamiento.html#04-diagrama-2))

> **Laboratorio interactivo: Una tabla de reenvío con prefijos solapados: escribe una dirección y mira el recorrido hasta el prefijo más largo**
>
> Escribe una dirección o pulsa uno de los destinos de ejemplo. La tabla marca todas las rutas que coinciden y resalta la ganadora; la tira de 32 casillas muestra cuántos bits coinciden. Añade tu propia ruta, como `198.51.100.64/26 → R-M`, y mira qué direcciones cambian de salto. Quita la ruta `/24` y verifica que `198.51.100.200` cae en la ruta por omisión.
>
> Las casillas azules son los bits que coinciden con el prefijo ganador; la naranja es el primer bit que ya no coincide. El recorrido del trie baja un nodo por bit y recuerda el último nodo que tenía una ruta. Escribe tu propia ruta, por ejemplo `198.51.100.64/26`, y mira qué direcciones cambian de salto.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/04-ip-y-direccionamiento.html#04-lab-1

En la práctica los routers no usan un trie binario simple. Linux emplea una variante comprimida, el *LC-trie* (*level-compressed trie*); los routers de las grandes redes guardan la tabla en memorias de hardware llamadas TCAM (*Ternary Content-Addressable Memory*, memoria direccionable por contenido ternaria), que compara la dirección con todos los prefijos a la vez y devuelve el más largo en un ciclo. La TCAM es cara y gasta mucha energía; por eso el tamaño de la tabla global es un problema real, y su funcionamiento está en el capítulo 13 y en [Arquitectura del computador](https://aaramirez.github.io/arquitectura-del-computador/11-jerarquia-de-memoria.html).

## Fragmentación, MTU y el descubrimiento de la MTU del camino

Cada enlace tiene un tamaño máximo de trama: la **MTU** (*Maximum Transmission Unit*, unidad máxima de transmisión). En Ethernet son 1.500 bytes de datos; en un enlace PPPoE (*Point-to-Point Protocol over Ethernet*) son 1.492 por los 8 bytes del encabezado extra, y en un túnel son menos aún. Fibra Ejemplo usa **IPoE** (*IP over Ethernet*, IP directo sobre Ethernet), sin PPPoE, así que en casa la MTU es 1.500. Si llega a un router un datagrama más grande que la MTU del enlace de salida, hay dos caminos: partirlo o descartarlo.

**Partirlo** es la **fragmentación** (*fragmentation*). Cada fragmento es un datagrama completo, con su cabecera de 20 bytes, el mismo **identificador** (para saber a qué datagrama pertenece), un **desplazamiento** (*offset*) medido en bloques de 8 bytes y el bit **MF** (*More Fragments*, hay más fragmentos) en 1 salvo en el último. Por eso los datos de cada fragmento, salvo el último, deben ser múltiplo de 8: en una MTU de 1.500, 1.480 bytes y no 1.481. Solo el destino reensambla.

Un caso de la figura: tu portátil envía un datagrama de 4.000 bytes (3.980 de datos) con DF apagado. Con MTU 1.500, el primer enlace obliga a tres fragmentos de 1.480, 1.480 y 1.020 bytes de datos, con desplazamientos 0, 185 y 370. Más adelante hay un enlace con MTU 1.400, un túnel: cada fragmento de 1.480 se parte otra vez en 1.376 y 104 bytes. Llegan cinco fragmentos.

*Diagrama: **Un datagrama de 4.000 B por un camino de cuatro enlaces.** Cada barra es el mismo contenido en una etapa distinta y el ancho de cada recuadro es proporcional a sus bytes de datos. Los routers pueden fragmentar de nuevo un fragmento, pero nadie reensambla hasta el destino. Los números salen de un script con las reglas del [RFC 791](https://www.rfc-editor.org/rfc/rfc791).* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/04-ip-y-direccionamiento.html#04-diagrama-3))

La fragmentación funciona, pero tiene tres costos serios. Cada fragmento extra repite 20 bytes de cabecera. Si se pierde cualquier fragmento se pierde el datagrama entero, y el emisor retransmite todo: con una pérdida del 1 % por fragmento, un datagrama de cinco fragmentos se pierde el 4,9 % de las veces. Y los routers y cortafuegos que filtran por puerto no ven el puerto en los fragmentos que no son el primero, lo que ha servido para evadirlos. Por esto IPv6 prohíbe la fragmentación en los routers.

La alternativa es **descubrir la MTU del camino** (*Path MTU Discovery*, PMTUD, [RFC 1191](https://www.rfc-editor.org/rfc/rfc1191)). El emisor enciende **DF** en todos los paquetes. Un router que no puede reenviarlo sin partirlo lo descarta y devuelve un mensaje ICMP «destino inalcanzable, fragmentación necesaria» que incluye la MTU del enlace. El emisor achica sus paquetes a ese valor y reintenta. Casi todo el tráfico TCP actual funciona así, y TCP elige su tamaño de segmento (MSS, *Maximum Segment Size*) para caber en la MTU menos 40 bytes de cabeceras: 1.460 en Ethernet.

*Diagrama: **Descubrir la MTU del camino, paso a paso.** El portátil envía 1.500 B con DF encendido (①). El router de un enlace de MTU 1.400, un túnel, no puede partirlo: lo descarta y devuelve ICMP tipo 3, código 4, con la MTU del siguiente enlace (②). El portátil baja el MSS a 1.360 B y reenvía en paquetes de 1.400 B (③), que ya caben y llegan al servidor (④). Abajo, el agujero negro de la MTU: si un cortafuegos bloquea el ICMP del paso ②, el portátil nunca se entera.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/04-ip-y-direccionamiento.html#04-diagrama-4))

Hay una trampa clásica, el **agujero negro de la MTU** (*PMTU black hole*): un cortafuegos mal configurado bloquea todo ICMP «por seguridad», el aviso no llega y las conexiones se cuelgan justo al enviar paquetes grandes. El saludo y los mensajes cortos pasan, y la primera descarga se queda a medias. Por eso el ICMP necesario no se bloquea, y por eso existe una alternativa que no depende de él, PLPMTUD ([RFC 4821](https://www.rfc-editor.org/rfc/rfc4821)), que prueba tamaños con los propios datos.

> **Laboratorio interactivo: Fragmentación: cambia la MTU de cada enlace del camino y mira cómo se parte y se reensambla un datagrama**
>
> Con los valores de partida, el datagrama de 4.000 B llega en 5 fragmentos, como en la figura. Prueba a bajar el enlace 3 a 1.280 B, a encender DF y a activar el descubrimiento de la MTU del camino. Sube la pérdida y compara la probabilidad de perder un datagrama fragmentado con la de uno que cabe en un solo paquete.
>
> Cada recuadro es un fragmento y su ancho es proporcional a sus bytes de datos. Los tamaños incluyen la cabecera de 20 B. Cada fragmento intermedio lleva datos en múltiplos de 8 B, salvo el último. Con DF encendido, el router que no puede reenviar descarta el datagrama y avisa con ICMP tipo 3, código 4, que trae la MTU del enlace.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/04-ip-y-direccionamiento.html#04-lab-2

### Práctica (en la terminal): Encuentra la MTU de tu camino con `ping` y el bit DF

Vas a enviar paquetes ICMP con DF encendido y de tamaño creciente hacia un sitio público, hasta que dejen de pasar. Los 28 bytes de más son los 20 de la cabecera IP y los 8 de ICMP.

```
# Windows (PowerShell)
ping -n 2 -f -l 1472 example.com
ping -n 2 -f -l 1473 example.com

# macOS
ping -c 2 -D -s 1472 example.com
ping -c 2 -D -s 1473 example.com

# Linux
ping -c 2 -M do -s 1472 example.com
ping -c 2 -M do -s 1473 example.com
```

1. Si el primero responde y el segundo dice «Es necesario fragmentar el paquete pero se especificó DF» (o «Message too long»), la MTU de tu camino es 1.500.
2. Si falla incluso con 1472, baja el valor de 20 en 20 hasta que responda. Suma 28 y tendrás la MTU del camino.

**Qué observar:** el tamaño máximo que pasa más 28 es la MTU del enlace más estrecho. Una **VPN** (*Virtual Private Network*, red privada virtual), un túnel o PPPoE la bajan (1.492, 1.420...). En el router de la casa verás el mismo límite como el MSS que usan tus conexiones TCP.

## ICMP: los mensajes de error y cómo `traceroute` aprovecha el TTL

IP no tiene forma de avisarte de un problema, así que un protocolo acompañante, **ICMP** (*Internet Control Message Protocol*, protocolo de mensajes de control de Internet, [RFC 792](https://www.rfc-editor.org/rfc/rfc792)), lleva los avisos. Va dentro de datagramas IP con el protocolo número 1, y no es un protocolo de transporte: lo generan los propios routers y los hosts. Sus mensajes más usados:

| Tipo | Código | Significado | Quién lo envía |
|---|---|---|---|
| 8 y 0 | 0 | petición y respuesta de eco (lo que usa `ping`) | un host y el destino |
| 3 | 0, 1, 3 | destino, host o puerto inalcanzable | un router o el destino |
| 3 | 4 | fragmentación necesaria y DF encendido | un router |
| 11 | 0 | tiempo excedido: el TTL llegó a 0 | un router |

**`traceroute`** es un uso ingenioso de ese último mensaje, inventado por Van Jacobson en 1987. Envía una sonda con TTL 1: el primer router la baja a 0, la descarta y responde ICMP tipo 11 con su dirección de origen. Ya sabes quién es el salto 1. Después envía una con TTL 2, y el segundo router responde. Y así sucesivamente hasta que la sonda llega al destino. En Linux y macOS las sondas son UDP hacia un puerto alto improbable (a partir del 33434), de modo que el destino responde ICMP «puerto inalcanzable», tipo 3, código 3, y esa es la señal de que se llegó. En Windows, `tracert` usa mensajes de eco ICMP.

Este es el camino de juguete del extremo A al servidor del chat: el router de la casa (`192.168.1.1`), el CGNAT de Fibra Ejemplo (`100.64.0.1`), los tres routers de la red troncal por los que cruza el tráfico (`R-B`, `R-P` y `R-C`), el borde de Nube Ejemplo en la red del IX-CE (`192.0.2.20`), el borde de su centro de datos (`203.0.113.1`) y el servidor.

*Diagrama: **`traceroute` del portátil al servidor del chat.** Ocho sondas, una por cada valor de TTL. Cada sonda (flecha continua) muere en el salto cuyo número es su TTL, y ese salto responde con ICMP (flecha punteada). La octava llega al servidor, que responde «puerto inalcanzable» con TTL de llegada 57 (los 64 con que sale menos los 7 routers del camino de vuelta). Los tiempos son de ejemplo y casi todos salen del acceso; el único salto grande es el 7, de 7,1 a 18,2 ms (11,1 ms): son los 1.000 km hasta el centro de datos, 10 ms de ida y vuelta de propagación y el resto de colas y procesamiento.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/04-ip-y-direccionamiento.html#04-diagrama-5))

Hay que leer los resultados con cuidado. Algunos routers no responden ICMP o lo hacen con baja prioridad, y verás asteriscos o tiempos inflados en un salto que en realidad reenvía bien. Los caminos de ida y de vuelta pueden ser distintos. Y los routers con balanceo por flujo pueden enviar sondas consecutivas por rutas distintas. El capítulo 14 trata esas trampas con más detalle.

### Práctica (en la terminal): Mira los saltos hasta un sitio lejano con `traceroute`

Vas a ver, uno por uno, los routers que atraviesa tu tráfico. Es de solo lectura; usa `-n` o `-d` para no esperar a que resuelva nombres.

```
# Windows (PowerShell)
tracert -d example.com

# macOS y Linux
traceroute -n example.com
```

1. Anota cuántos saltos hay y en qué salto el tiempo da un salto grande.
2. Repite con un sitio de otro continente (por ejemplo, el dominio de una universidad australiana) y compara el número de saltos y el tiempo del último.

**Qué observar:** cada línea es un router que descartó una sonda al llegar su TTL a cero y te avisó por ICMP. El primer salto suele ser el router de tu casa y, si estás tras un CGNAT, el segundo tiene una dirección de `100.64.0.0/10`. Los asteriscos no significan que el camino falle: ese router no responde sondas. Si el tiempo salta de 5 a 150 ms en un salto, ahí está un enlace transoceánico (5 µs por kilómetro de fibra).

## IPv6: la cabecera simplificada, las cabeceras de extensión y la autoconfiguración

Con 32 bits hay unas 4.300 millones de direcciones, y ya no alcanzan: la reserva libre de IANA (*Internet Assigned Numbers Authority*) se agotó en febrero de 2011. Los operadores se salvan con el CGNAT del capítulo 12, pero eso pone a miles de clientes detrás de una sola dirección. **IPv6** ([RFC 8200](https://www.rfc-editor.org/rfc/rfc8200)) usa direcciones de 128 bits: 3,4·10³⁸. Se escriben en ocho grupos de cuatro cifras hexadecimales, con `::` para comprimir una secuencia de ceros: `2001:db8:c0de::10` es el servidor del chat.

La cabecera de IPv6 es más simple que la de IPv4, aunque las direcciones sean cuatro veces más largas. Tiene tamaño fijo de 40 bytes, sin IHL. Perdió la suma de verificación, la fragmentación en los routers y las opciones. Ganó una **etiqueta de flujo** (*flow label*, 20 bits) para que los routers agrupen los paquetes de una misma conversación sin mirar el transporte. El TTL se llama ahora **límite de saltos** (*hop limit*) y el campo de protocolo, **siguiente cabecera** (*next header*).

*Diagrama: **La cabecera IPv6 de 40 bytes del mismo paquete del chat.** La dirección de origen es la del portátil con un identificador de interfaz derivado de su **MAC** (*Media Access Control*, la dirección física de la tarjeta de red; por simplicidad); la de destino es el servidor. A la derecha, qué desapareció respecto de IPv4 y cómo se encadenan las cabeceras de extensión.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/04-ip-y-direccionamiento.html#04-diagrama-6))

Las **cabeceras de extensión** (*extension headers*) reemplazan a las opciones: se encadenan con el campo «siguiente cabecera» (saltos, enrutamiento, fragmento, destino) y los routers solo leen la de «opciones de salto a salto», si existe. Si un paquete es más grande que la MTU, solo el origen puede fragmentarlo, con la cabecera de extensión de fragmento; por eso IPv6 exige una MTU mínima de 1.280 bytes y depende de PMTUD. Cerca de la mitad de los usuarios que llegan a Google lo hacen ya por IPv6, según sus estadísticas públicas.

Lo más cómodo de IPv6 es la **autoconfiguración sin estado** (*Stateless Address Autoconfiguration*, SLAAC, [RFC 4862](https://www.rfc-editor.org/rfc/rfc4862)). En la casa, Fibra Ejemplo delega un prefijo `2001:db8:fe12:3400::/56`; el router de la casa toma un `/64` de ellos para la red local. El portátil no necesita preguntarle a un servidor qué dirección usar: manda una **solicitud de router** (*Router Solicitation*) a la dirección de multidifusión de todos los routers, el router responde con un **anuncio de router** (*Router Advertisement*) con el prefijo, y el portátil forma su dirección con ese prefijo y un identificador de 64 bits. Antes de usarla, verifica con una **solicitud de vecino** (*Neighbor Solicitation*, el reemplazo del **ARP**, *Address Resolution Protocol*, protocolo de resolución de direcciones del capítulo 3) que nadie más la tenga: es la detección de direcciones duplicadas (*Duplicate Address Detection*, DAD). Los sistemas operativos modernos eligen el identificador al azar y lo cambian cada cierto tiempo, para que nadie rastree tu equipo por su dirección física.

## DHCP en una línea y por qué IPv6 casi no lo necesita

En IPv4 la dirección la entrega **DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica de hosts, [RFC 2131](https://www.rfc-editor.org/rfc/rfc2131)) con cuatro mensajes, que se recuerdan con la sigla DORA (*Discover, Offer, Request, Ack*): el portátil, que aún no tiene dirección, grita **DISCOVER** a todos; el servidor (aquí, el router de la casa) ofrece con **OFFER** una dirección con un tiempo de arriendo; el portátil la acepta con **REQUEST** y el servidor la confirma con **ACK**, junto con la puerta de enlace y el DNS. Todo viaja en UDP, del puerto 68 al 67. En IPv6 las funciones del DHCP, dar prefijo y puerta de enlace, las cubre el anuncio de router; solo se usa DHCPv6 cuando se quiere asignar direcciones a mano o entregar otros datos.

*Diagrama: **Dos formas de recibir una dirección.** A la izquierda, los cuatro mensajes DHCP del portátil con el router de la casa, que entrega `192.168.1.23`. A la derecha, la autoconfiguración de IPv6: el router anuncia el prefijo y el portátil forma la dirección y verifica que no esté repetida. La diferencia clave: DHCP lleva una lista de quién tiene qué; SLAAC no guarda estado en ningún servidor.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/04-ip-y-direccionamiento.html#04-diagrama-7))

> **Un caso real.** Un operador de fibra al hogar (*FTTH*, *fiber to the home*) de la región recibió quejas de que las videollamadas de unos pocos clientes se congelaban, pero la navegación normal iba bien. Los clientes afectados usaban una VPN corporativa cuyo túnel tenía una MTU de 1.400 bytes. Un cortafuegos del operador descartaba todo ICMP, así que los avisos «fragmentación necesaria» nunca llegaban a los emisores: los paquetes pequeños pasaban y los grandes desaparecían. El equipo no tocó la VPN: permitió los tipos de ICMP necesarios y ajustó el MSS en el router de acceso para que las conexiones TCP nunca superaran los 1.360 bytes de datos. Un `ping` con DF y tamaño creciente habría dado la causa en un minuto.

> **En la práctica.** **Para diagnosticar conectividad, trabaja de abajo arriba y con paquetes de varios tamaños.** `ping` con paquetes chicos y luego grandes con DF encendido separa los problemas de MTU de los de enrutamiento. `traceroute` ubica en qué salto aumenta el tiempo o se pierde el paquete. Y nunca bloquees ICMP en bloque: deja pasar al menos los tipos 3 (inalcanzable y fragmentación), 11 (tiempo excedido) y, en IPv6, los de descubrimiento de vecinos.

## La idea clave

Reenviar es **buscar el prefijo más largo que coincide con el destino**, y agregar prefijos es lo que hace que la tabla de Internet quepa en un router. IP no promete nada: cada datagrama lleva su origen y su destino, y cada router lo decide solo, en una tabla, sin recordar la conversación. El TTL evita que un bucle sea eterno, ICMP avisa de los problemas (y `traceroute` los usa para dibujar el camino), la fragmentación se evita descubriendo la MTU del camino, e IPv6 simplifica la cabecera y autoconfigura las direcciones.

## Pruébate

### Pruébate

- **Un router tiene las rutas `198.51.100.0/24 → R-P`, `198.51.100.0/25 → R-V` y `0.0.0.0/0 → tránsito`. ¿Por dónde sale `198.51.100.30` y por dónde `198.51.100.200`?**
  Respuesta: `198.51.100.30` coincide con el `/0`, el `/24` y el `/25`: gana el `/25` y sale hacia R-V. `198.51.100.200` queda fuera del `/25` (las direcciones de 128 a 255), así que gana el `/24` y sale hacia R-P.
- **¿Por qué el TTL baja en cada router y qué pasa al llegar a 0?**
  Respuesta: Para que un paquete atrapado en un bucle de enrutamiento no circule para siempre: cuando llega a 0, el router lo descarta y avisa al origen con ICMP tipo 11. `traceroute` aprovecha ese aviso para descubrir cada salto.
- **Un datagrama de 3.980 bytes de datos pasa por un enlace de MTU 1.500. ¿Cuántos fragmentos son y con qué desplazamientos?**
  Respuesta: Tres: datos de 1.480, 1.480 y 1.020 bytes, con desplazamientos 0, 185 y 370 (en bloques de 8 bytes); los dos primeros con MF = 1 y el último con MF = 0.
- **¿Por qué la fragmentación empeora la pérdida?**
  Respuesta: Porque basta perder un fragmento para perder el datagrama entero. Con una pérdida de 1 % por fragmento, un datagrama de cinco fragmentos se pierde 4,9 % de las veces, no 1 %.
- **¿Por qué un trie binario encuentra la ruta en 32 pasos o menos aunque la tabla tenga un millón de prefijos?**
  Respuesta: Porque cada nivel consume un bit de la dirección, y una dirección IPv4 tiene 32 bits. El costo depende de la longitud de la dirección y no del número de rutas.
- **¿Qué cambia en la cabecera de IPv6 respecto de IPv4?**
  Respuesta: Pasa a un tamaño fijo de 40 bytes: ya no hay IHL, fragmentación en los routers, suma de verificación ni opciones (estas son cabeceras de extensión), y gana una etiqueta de flujo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un ataque de fragmentos que se solapan (*overlapping fragments*, como «Teardrop») y cómo evitan hoy los sistemas el reensamblado ambiguo?
   Pista: busca «[RFC 5722](https://www.rfc-editor.org/rfc/rfc5722) overlapping IPv6 fragments» y «Teardrop attack».
2. ¿Qué direcciones reserva IPv4 para usos especiales (`127.0.0.0/8`, `169.254.0.0/16`, `100.64.0.0/10`) y por qué?
   Pista: busca «[RFC 6890](https://www.rfc-editor.org/rfc/rfc6890) special-purpose address registry».
3. ¿Cómo hacen los routers para rechazar un paquete con una dirección de origen falsa (*ingress filtering*, BCP 38 y uRPF)?
   Pista: busca «BCP 38 [RFC 2827](https://www.rfc-editor.org/rfc/rfc2827)» y «unicast reverse path forwarding».
4. ¿Por qué el [RFC 1624](https://www.rfc-editor.org/rfc/rfc1624) tuvo que corregir el cálculo incremental de la suma de verificación del [RFC 1141](https://www.rfc-editor.org/rfc/rfc1141), y qué caso del «cero negativo» fallaba?
   Pista: busca «[RFC 1624](https://www.rfc-editor.org/rfc/rfc1624) incremental Internet checksum negative zero».

## Para saber más

### Para saber más

- [RFC 791, Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) · la especificación original de IPv4, de 1981, en inglés
- [RFC 8200, Internet Protocol, Version 6](https://www.rfc-editor.org/rfc/rfc8200) · la especificación vigente de IPv6, en inglés
- [RFC 1191, Path MTU Discovery](https://www.rfc-editor.org/rfc/rfc1191) · el descubrimiento de la MTU del camino y el ICMP «fragmentación necesaria», en inglés
- [Computer Networks: A Systems Approach, «Basic Internetworking (IP)»](https://book.systemsapproach.org/internetworking/basic-ip.html) · Peterson y Davie, abierto, en inglés
- [Estadísticas de IPv6 de Google](https://www.google.com/intl/en/ipv6/statistics.html) · cuántos usuarios llegan por IPv6, en inglés
