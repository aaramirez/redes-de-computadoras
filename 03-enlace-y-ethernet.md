---
titulo: "La capa de enlace: tramas, acceso al medio y switches"
curso: "Redes de computadoras"
posicion: "Capítulo 03 de 14"
url: https://aaramirez.github.io/redes-de-computadoras/03-enlace-y-ethernet.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La capa de enlace: tramas, acceso al medio y switches

*Antes de que un mensaje cruce Internet tiene que cruzar la sala: del portátil al router de la casa, por un cable o por el aire, compartido con otros equipos. La capa de enlace resuelve ese primer salto: cómo delimitar y comprobar una trama, cómo turnarse un medio compartido, cómo encontrar la dirección del vecino y cómo un switch aprende, solo, a dónde enviar cada trama sin formar un bucle.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/redes-de-computadoras/03-enlace-y-ethernet.html.

El material de Computación está en proceso de curado: puede tener errores.

## Entramado y detección de errores: paridad, suma de verificación y CRC (la matemática de los códigos está en Teoría de la información)

La capa de enlace lleva paquetes de **un nodo a su vecino directo**: del portátil al switch (*switch*, conmutador), del switch al router (*router*, enrutador), de un router al siguiente. Cada salto puede usar una tecnología distinta (Ethernet, Wi-Fi, fibra), y por eso esta capa ofrece unos pocos servicios básicos:

- **Entramado** (*framing*): marcar dónde empieza y dónde termina cada unidad de datos, la **trama** (*frame*), en un cable que solo transporta bits.
- **Acceso al medio** (*medium access control*, MAC): decidir quién habla cuando varios equipos comparten el medio.
- **Direccionamiento**: identificar a los vecinos del mismo enlace, con una dirección propia de esta capa.
- **Detección de errores** (*error detection*): descubrir si algún bit cambió en el camino.

La **trama Ethernet** (la versión llamada Ethernet II) tiene estos campos:

| Campo | Bytes | Qué lleva |
|---|---|---|
| Preámbulo y delimitador | 8 | 7 bytes `10101010` y uno `10101011`; sincronizan el reloj del receptor y marcan el inicio (no cuentan en el tamaño de la trama) |
| Dirección MAC de destino | 6 | a quién va |
| Dirección MAC de origen | 6 | quién la envía |
| Tipo (*EtherType*) | 2 | qué lleva dentro: `0x0800` IPv4 (*Internet Protocol version 4*), `0x86DD` IPv6 (*version 6*), `0x0806` ARP (*Address Resolution Protocol*) |
| Datos | 46 a 1.500 | el paquete de la capa de red (el máximo, 1.500 bytes, es la **MTU**, *maximum transmission unit*) |
| Secuencia de comprobación (FCS, *frame check sequence*) | 4 | un CRC (*cyclic redundancy check*) de 32 bits |

La trama completa mide entre 64 y 1.518 bytes. Con 5 bytes de texto del chat (capítulo 2), los datos llegaban a 45 bytes con las cabeceras de TCP (*Transmission Control Protocol*) e IP (*Internet Protocol*), y el emisor agregaba 1 byte de relleno para llegar al mínimo de 46.

**Detectar** que una trama llegó dañada es barato; **corregirla** exigiría enviar información de sobra. Hay tres técnicas, de la más simple a la más potente:

1. **Paridad** (*parity*): se agrega un bit para que el número de unos sea par (o impar). Detecta cualquier número **impar** de bits cambiados, pero si cambian dos, no ve nada.
2. **Suma de verificación** (*checksum*): se suman los datos como números de 16 bits y se envía el complemento de la suma. La usan IP, TCP y UDP (*User Datagram Protocol*). Es fácil de calcular en software, pero dos errores que se compensan pasan desapercibidos.
3. **CRC** (*cyclic redundancy check*, comprobación de redundancia cíclica): se tratan los datos como un polinomio y se calcula el resto de dividirlo entre un polinomio **generador** fijo. Es la que usan Ethernet, Wi-Fi y muchos otros enlaces.

> **Imagínalo así.** La paridad es como contar las páginas de una carta: si alguien perdió una, lo notas; si perdió una y le sobró otra, no. La suma de verificación se parece más a sumar los números de una factura: un error se ve, pero dos errores que se compensan, no. El CRC es una huella digital del contenido que cambia cuando cambia casi cualquier detalle.

El CRC es una división, pero con una aritmética especial: en lugar de restar con préstamos, se resta sin acarreo, que es la operación **XOR** (*exclusive or*, o exclusivo). El emisor agrega al final de los datos tantos ceros como grado tiene el generador, divide, y el **resto** es el CRC que se envía. El receptor divide la trama completa (datos más CRC): si no hubo errores, el resto es cero.

*Diagrama: **Un CRC de 4 bits, paso a paso.** Los datos son `1101011011` y el generador `10011` (el polinomio x⁴ + x + 1). Se agregan cuatro ceros y se resta el generador con XOR, cada vez que aparece un 1 al principio. El resto es `1110`, y lo que viaja es `11010110111110`. A la derecha, las tres técnicas de detección y lo que cubre cada una.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/03-enlace-y-ethernet.html#03-diagrama-1))

El mismo cálculo, en Python, para que puedas jugar con él (`crc_toy.py`):

```
"""Un CRC de juguete: división binaria por el generador, como en la figura."""

def dividir(bits: str, generador: str) -> str:
    """Resto de dividir `bits` entre `generador` (restas sin acarreo, es decir, XOR)."""
    r = len(generador) - 1
    b = [int(x) for x in bits]
    g = [int(x) for x in generador]
    for i in range(len(b) - r):
        if b[i]:                                   # donde hay un 1, se resta el generador
            for j, gj in enumerate(g):
                b[i + j] ^= gj
    return "".join(map(str, b[-r:]))

datos, gen = "1101011011", "10011"
resto = dividir(datos + "0000", gen)               # el emisor agrega r ceros y divide
trama = datos + resto
print("resto:", resto)                             # 1110
print("se envía:", trama)
print("el receptor divide la trama:", dividir(trama, gen), "(0000 = sin error)")
for k in range(len(trama)):                        # cambia cada bit, de a uno
    mala = trama[:k] + ("1" if trama[k] == "0" else "0") + trama[k + 1:]
    assert dividir(mala, gen) != "0000"            # un solo bit dañado siempre se detecta
print("los", len(trama), "errores de un bit se detectan")
```

Ethernet usa un CRC de **32 bits** con el generador estándar `0x04C11DB7`. Con él detecta todas las **ráfagas** (*burst errors*, bits dañados seguidos) de hasta 32 bits y todos los errores de hasta 3 bits en una trama de tamaño Ethernet, y deja pasar uno de cada 4.300 millones de tramas con errores al azar. Si el CRC no cuadra, el receptor **descarta** la trama sin avisar: el enlace Ethernet no retransmite. De la recuperación se encargan, en los extremos, TCP o la aplicación, como indica el principio de extremo a extremo (capítulo 2). Por qué un CRC detecta lo que detecta, y los códigos que además *corrigen* errores, están en [Teoría de la información](https://aaramirez.github.io/teoria-de-la-informacion/temario.html).

## Acceso múltiple: ALOHA puro y ranurado, y su eficiencia máxima de 1/(2e) y 1/e

Cuando varios equipos comparten un mismo medio (un cable, una banda de radio), ocurre algo que en una conversación humana también pasa: si dos hablan a la vez, no se entiende ninguno. Eso es una **colisión**. Un **protocolo de acceso múltiple** (*multiple access protocol*) fija las reglas para turnarse, y lo hace **sin un árbitro central**: los equipos solo ven el medio.

El primero que se hizo fue **ALOHA**, de Norman Abramson, en la Universidad de Hawái, en 1971: conectaba por radio computadores de varias islas. La regla es la más ingenua posible:

- **ALOHA puro** (*pure ALOHA*): cada estación transmite **cuando tiene una trama**. Si no recibe confirmación (porque hubo colisión), espera un tiempo al azar y la reenvía.
- **ALOHA ranurado** (*slotted ALOHA*, propuesto por Lawrence Roberts en 1972): el tiempo se divide en **ranuras** (*slots*) del tamaño de una trama, y las estaciones solo empiezan a transmitir al comienzo de una ranura.

¿Cuánto rinde cada uno? Sea $G$ el promedio de intentos de transmisión (nuevos más reenvíos) por tiempo de trama. En el ALOHA puro, una trama sale bien si **nadie más empieza** en la ventana de dos tiempos de trama alrededor de ella: un tiempo antes (si no, la pisan al inicio) y uno durante. Con intentos de Poisson, la probabilidad de que no empiece nadie en esa ventana es $e^{-2G}$. El rendimiento $S$ (tramas útiles por tiempo de trama) es

$$
S_{\text{puro}} = G\,e^{-2G}, \qquad S_{\text{ranurado}} = G\,e^{-G}
$$

En el ranurado la ventana vulnerable es solo una ranura, por eso el exponente es $-G$. Derivando, el máximo del puro es $1/(2e) \approx 0{,}184$ en $G = 0{,}5$ y el del ranurado es $1/e \approx 0{,}368$ en $G = 1$. Es decir: **como mucho 18 % y 37 % del canal es útil**. Y pasado el máximo, intentar más **reduce** lo que se entrega, porque aumentan las colisiones.

*Diagrama: **Rendimiento contra carga ofrecida.** La curva rosa es ALOHA puro y la verde, ALOHA ranurado. Cada una sube hasta su máximo y baja después: la red se hunde en colisiones si intenta transmitir más de la cuenta. Ranurar el tiempo duplica la eficiencia.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/03-enlace-y-ethernet.html#03-diagrama-2))

Hay una forma equivalente de verlo con un número finito de estaciones. Si hay $N$ estaciones y en cada ranura cada una transmite con probabilidad $p$, la ranura es **exitosa** si transmite exactamente una, con probabilidad $S = N p (1-p)^{N-1}$. Se maximiza en $p = 1/N$, y entonces $S = (1 - 1/N)^{N-1}$, que baja hacia $1/e$ cuando $N$ crece. Con $N = 10$ y $p = 0{,}1$, $S = 0{,}387$; con $N = 100$ y $p = 0{,}01$, $0{,}370$.

> **Laboratorio interactivo: ALOHA ranurado: cambia el número de estaciones y la probabilidad de transmitir, y compara el rendimiento medido con la curva Np(1-p)^(N-1)**
>
> Mueve N y p. La curva es la teoría y el punto verde, una simulación de 20.000 ranuras. Pon p = 1/N con el botón y mira que el máximo cae cerca de 0,37 cuando N crece (con N = 2 es 0,5 y con N = 5, 0,41). Sube p: las colisiones (rosa) llenan la tira. Bájalo: casi todas quedan vacías (gris). Cambia la semilla y mira cuánto varía el punto.
>
> ALOHA ranurado: el tiempo se divide en ranuras de una trama; en cada una, cada una de las N estaciones transmite con probabilidad p. Hay éxito solo si transmite exactamente una: probabilidad Np(1−p)^(N−1). Se simulan 20.000 ranuras con una semilla fija. Con N = 10 y p = 0,10 la teoría da 0,387; el máximo para cada N está en p = 1/N, y cuando N crece tiende a 1/e ≈ 0,368 (línea punteada).
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/03-enlace-y-ethernet.html#03-lab-1

ALOHA no necesita saber si el canal está libre: transmite a ciegas. La mejora obvia es **escuchar antes de hablar**.

## CSMA/CD y el Ethernet clásico; CSMA/CA en el inalámbrico (el Wi-Fi y la radio están en Cómo funciona un telco)

**CSMA** (*carrier sense multiple access*, acceso múltiple con detección de portadora) agrega una regla: antes de transmitir, **escucha** el medio y solo habla si está libre. Aun así hay colisiones: dos estaciones pueden escuchar «libre» a la vez, o una escucha libre porque la señal de la otra todavía no ha llegado hasta ella (la propagación del capítulo 2).

El **Ethernet clásico** (Robert Metcalfe y David Boggs, en Xerox PARC (*Palo Alto Research Center*), 1973; estándar IEEE (*Institute of Electrical and Electronics Engineers*) 802.3 desde 1983) comparte un cable coaxial a 10 Mbps y añade **detección de colisiones**, **CSMA/CD** (*CSMA with collision detection*):

1. Escucha el cable. Si está ocupado, espera hasta que se libere.
2. Si está libre, transmite y **sigue escuchando** mientras transmite.
3. Si detecta una colisión, envía una breve **señal de interferencia** (*jam*, 32 bits) para que todos se enteren, y se detiene.
4. Espera un tiempo al azar y vuelve al paso 1. El tiempo es $K$ **tiempos de ranura** (*slot time*), con $K$ al azar entre $0$ y $2^n - 1$, donde $n$ es el número de colisiones seguidas de esa trama (con tope en 10). Duplicar el rango tras cada colisión se llama **retroceso exponencial binario** (*binary exponential backoff*): si hay mucha gente, las esperas se alargan solas hasta que alguien pasa.

El tiempo de ranura es **512 bits**: 51,2 µs a 10 Mbps. No es un número arbitrario: es el tiempo que una estación debe seguir transmitiendo para estar segura de que, si hubo colisión, se enterará. En el peor caso, la señal tarda $\tau$ en llegar al extremo más lejano y la señal de choque tarda otro $\tau$ en volver: hay que seguir transmitiendo $2\tau$. De ahí sale la **trama mínima de 64 bytes** (512 bits), y el relleno del capítulo 2.

*Diagrama: **Una colisión vista en el espacio y el tiempo.** A transmite en t = 0. Justo antes de que su señal llegue, B oye el cable libre y también transmite. B detecta la colisión casi al instante; A, solo a los 2τ, y por eso debe seguir transmitiendo hasta entonces. Abajo, cada una envía la señal de interferencia y espera K · 51,2 µs. A la derecha, por qué la trama mide al menos 64 bytes y cómo crece el rango de K.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/03-enlace-y-ethernet.html#03-diagrama-3))

La eficiencia de CSMA/CD se aproxima a $1/(1 + 5a)$, donde $a$ es la relación entre la propagación y la transmisión de una trama (ambas del capítulo 2): con cables cortos o tramas largas, tiende a 1. Es muy superior al 37 % de ALOHA, pero esa receta murió. Hoy cada cable une un equipo con un switch en dos sentidos a la vez (*full duplex*): no hay medio compartido, no hay colisiones y **CSMA/CD ya no se usa** en las redes cableadas modernas. Queda en el estándar por compatibilidad.

El medio compartido sobrevivió en el aire. En el **Wi-Fi**, una estación no puede escuchar mientras transmite (su propia señal tapa todo), así que no detecta colisiones: las **evita**, **CSMA/CA** (*collision avoidance*). Escucha el canal; si está libre, espera además un tiempo al azar antes de transmitir (con una ventana que crece al doble si falla); y el receptor responde con un **acuse** (ACK, *acknowledgement*) por cada trama, porque la única forma de saber que no hubo colisión es que el acuse llegue. Un problema extra es el **terminal oculto** (*hidden node*): dos estaciones que no se oyen entre sí pero sí llegan al punto de acceso. Para eso existe el intercambio opcional RTS (*request to send*) y CTS (*clear to send*). Cómo funciona el Wi-Fi de la casa, con canales, bandas y potencia, está en [El Wi-Fi de la casa](https://aaramirez.github.io/telco/25-el-wi-fi-de-la-casa.html) de Cómo funciona un telco.

## Direcciones MAC y ARP

Cada tarjeta de red tiene una **dirección MAC** (*media access control address*), de 48 bits (6 bytes), que se escribe como seis pares hexadecimales: `02:00:00:00:00:23`. Las tres primeras partes (el **OUI**, *organizationally unique identifier*) las asigna la IEEE a cada fabricante, y las tres últimas las asigna el fabricante a cada tarjeta. Dos bits del primer byte tienen un significado especial:

- el bit **I/G** (individual/grupo): 1 indica una dirección de grupo (multidifusión, *multicast*: un mismo mensaje para varios destinos);
- el bit **U/L** (universal/local): 1 indica una dirección **administrada localmente**, que no vino de fábrica.

Las direcciones del curso empiezan por `02`, que tiene el bit U/L en 1: son ficticias a propósito. El router de la casa es `02:00:00:00:00:01`, el portátil, `02:00:00:00:00:23`, el teléfono, `02:00:00:00:00:31` y la impresora, `02:00:00:00:00:40`. La dirección `ff:ff:ff:ff:ff:ff` es la de **difusión** (*broadcast*): la reciben todos los equipos de la red local.

El portátil, `192.168.1.23`, quiere hablar con el router, `192.168.1.1`. Sabe su dirección IP, pero para armar la trama necesita su dirección MAC. El **ARP** (*Address Resolution Protocol*, protocolo de resolución de direcciones, [RFC 826](https://www.rfc-editor.org/rfc/rfc826), de 1982) resuelve justo eso:

1. El portátil envía una **petición ARP**: «¿quién tiene 192.168.1.1? Díganle a 192.168.1.23.» Va a la dirección de **difusión**, porque todavía no sabe a quién preguntar.
2. Todos la reciben. Solo el dueño de esa IP responde; los demás la ignoran.
3. El router envía una **respuesta ARP** solo al portátil (*unicast*, a un único destinatario): «192.168.1.1 está en `02:00:00:00:00:01`».
4. El portátil guarda la pareja en su **caché ARP** y arma la trama.

*Diagrama: **ARP en la casa del extremo A.** El portátil pregunta por difusión; el switch la inunda a todos los puertos; la impresora la ignora; el router responde solo al portátil, que guarda la pareja y envía la trama con la MAC del router como destino.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/03-enlace-y-ethernet.html#03-diagrama-4))

La entrada de la caché caduca al cabo de unos minutos (el tiempo depende del sistema) y se renueva con otra consulta. ARP solo sirve **dentro de la misma red local**: para llegar a `203.0.113.10`, que está en otra red, el portátil no busca la MAC del servidor, sino la de su **puerta de enlace** (el router) y le entrega la trama a él. Esa decisión, de si el destino es «de aquí» o «de allá», se toma en la capa de red (capítulo 4). En IPv6 no hay ARP: lo reemplaza el *Neighbor Discovery* (descubrimiento de vecinos), que va dentro de ICMPv6 (*Internet Control Message Protocol for IPv6*, protocolo de mensajes de control de Internet para IPv6; capítulo 4).

ARP no tiene ninguna autenticación: quien responda primero gana. Un equipo malicioso puede responder «esa IP soy yo» y quedarse con el tráfico (*ARP spoofing*), un ataque clásico de las redes locales que se estudia en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html).

El mismo ARP, construido a mano. Este programa (`arp_peticion.py`) arma, sin enviarla, la petición del portátil con `struct`. Los 42 bytes son 14 de Ethernet y 28 de ARP:

```
"""Arma, sin enviarla, la petición ARP del portátil de la casa: «¿quién tiene 192.168.1.1?»"""
import socket
import struct

def mac(texto: str) -> bytes:
    return bytes(int(x, 16) for x in texto.split(":"))

difusion = mac("ff:ff:ff:ff:ff:ff")
origen = mac("02:00:00:00:00:23")                  # el portátil
ethernet = difusion + origen + struct.pack("!H", 0x0806)           # destino, origen, tipo ARP
arp = struct.pack("!HHBBH", 1, 0x0800, 6, 4, 1)                     # Ethernet, IPv4, 6 B, 4 B, petición
arp += origen + socket.inet_aton("192.168.1.23")                    # quién pregunta
arp += bytes(6) + socket.inet_aton("192.168.1.1")                   # a quién busca (MAC desconocida)
trama = ethernet + arp
print(len(trama), "bytes antes del relleno y del CRC")              # 42
print(trama.hex(" "))
print("en el cable: 42 + 18 de relleno + 4 de CRC = 64 bytes")
```

### Práctica (en la terminal): Mira tu tabla ARP y captura una petición real

Vas a ver los vecinos que tu equipo conoce en la red local y a capturar una petición ARP. La captura no cambia nada en tu red. Necesitas Wireshark (gratuito, de wireshark.org); instálalo con las opciones por omisión.

```
# Windows (PowerShell)
(Get-NetRoute -DestinationPrefix 0.0.0.0/0).NextHop
arp -a

# macOS
netstat -rn | grep default
arp -a

# Linux
ip route show default
ip neigh
```

1. Corre el primer comando: te dice la dirección de tu puerta de enlace (el router). Corre el segundo: busca esa dirección en la tabla y mira su MAC.
2. Abre Wireshark, elige la interfaz de tu red (la que muestra tráfico) y escribe el filtro de visualización `arp`. Empieza la captura.
3. Elige una dirección de tu red que no esté en la tabla (la de una impresora, un teléfono u otro equipo de tu casa) y haz `ping` a ella (en Windows, `ping -n 1 <dirección>`; en macOS y Linux, `ping -c 1 <dirección>`).
4. Detén la captura y mira los dos paquetes ARP.

**Qué observar:** la petición va a la dirección de difusión `ff:ff:ff:ff:ff:ff` y la respuesta vuelve solo a ti, con la MAC del equipo preguntado. En Wireshark, el panel de detalle muestra el tipo `0x0806`, la IP y la MAC de quien pregunta, y la MAC destino a cero en la petición. Después de la respuesta, `arp -a` o `ip neigh` muestran la entrada nueva. Si usas una VPN (*virtual private network*, red privada virtual) o máquinas virtuales, verás varias interfaces: escoge la del cable o el Wi-Fi.

## El switch que aprende: la tabla de reenvío y la inundación

El primer dispositivo que conectaba equipos con cables de par trenzado era el **concentrador** (*hub*): una repetidora que copia cada trama que recibe por **todos** los demás puertos. Es un cable compartido con otra forma: hay colisiones y todos oyen todo. Un **switch** es más inteligente: mira la dirección MAC de destino y envía la trama **solo** por el puerto donde está ese equipo.

¿Cómo sabe dónde está cada equipo? **Aprendiendo.** Nadie le configura nada. Cada vez que llega una trama por un puerto, el switch mira su **dirección de origen** y la anota en su **tabla de reenvío** (también *tabla MAC* o *tabla CAM*, *content-addressable memory*): «esta MAC está por este puerto». Para decidir a dónde enviar, mira la dirección de destino:

1. Si está en la tabla, envía la trama **solo** por ese puerto. Si es el mismo puerto por el que llegó, la descarta (el destino está del mismo lado).
2. Si **no** está, o es de difusión, la **inunda** (*flooding*): la envía por todos los puertos menos por el que llegó.
3. Las entradas **caducan** (*aging*) si no se vuelven a ver, típicamente a los 300 segundos, para que un equipo que se mudó de puerto no quede mal anotado.

> **Imagínalo así.** Piensa en un portero que no conoce a nadie en el edificio. Al principio, cuando llega un paquete para alguien que no ubica, lo anuncia a gritos en todos los pisos. Pero cada vez que alguien responde o envía algo, el portero anota de qué piso salió. En poco tiempo conoce a todos y deja de gritar: lleva cada paquete directo a su puerta.

*Diagrama: **El switch aprende en tres tramas.** Cuatro puertos: portátil (:23), router (:01), teléfono (:31) e impresora (:40). Trama 1, de :23 a :01: la tabla está vacía; aprende :23 y, sin saber dónde está :01, inunda. Trama 2, de :01 a :23: aprende :01 y envía solo al puerto 1. Trama 3: ya conoce a los dos y la lleva solo al puerto 2.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/03-enlace-y-ethernet.html#03-diagrama-5))

Con ello el switch separa los **dominios de colisión** (cada puerto es uno, y con *full duplex* no hay colisiones) pero no los de **difusión**: un solo switch es un solo **dominio de difusión** (*broadcast domain*), y la petición ARP llega a todos los equipos. Con switches de verdad, dos equipos pueden hablar a la vez a toda velocidad mientras otros dos hablan en otro par de puertos: es un salto enorme respecto al cable compartido. Por dentro, la tabla es un mapa de MAC a puerto que se consulta en cada trama: una tabla *hash* (de dispersión, la estructura de [Tablas hash](https://aaramirez.github.io/algoritmos/05-tablas-hash.html), de Algoritmos) o una memoria CAM, que busca en un solo ciclo; las memorias asociativas del hardware están en [Jerarquía de memoria](https://aaramirez.github.io/arquitectura-del-computador/11-jerarquia-de-memoria.html), de Arquitectura del computador.

Los switches reenvían en uno de dos modos: **almacenar y reenviar** (*store-and-forward*), que recibe la trama completa y comprueba el CRC antes de enviarla, o **corte directo** (*cut-through*), que empieza a enviarla en cuanto lee la MAC de destino, con menos retardo pero reenviando también tramas dañadas. La tabla tiene un tamaño finito (miles o decenas de miles de entradas), y un atacante puede llenarla con tramas de MAC falsas (*MAC flooding*): entonces el switch se comporta como un concentrador y todos oyen todo.

## Bucles y el árbol de expansión (STP): el algoritmo de Radia Perlman

Para que la red sea robusta, se conectan los switches con más de un camino. Pero un enlace redundante forma un **bucle** (*loop*), y en una red de switches un bucle es una catástrofe. La trama Ethernet **no tiene un contador de saltos** (como el TTL, *time to live*, de IP): una trama inundada que encuentra un bucle da vueltas para siempre, y en cada switch se **multiplica** porque la inunda por todos los puertos. Una sola difusión puede tumbar toda la red en segundos: es una **tormenta de difusión** (*broadcast storm*). Además, las tablas se vuelven locas, porque la misma MAC aparece entrando por puertos distintos.

La solución es hacer que, **lógicamente**, la red no tenga bucles: apagar algunos enlaces redundantes hasta que se necesiten. Radia Perlman, en 1985, en Digital Equipment, inventó el **protocolo del árbol de expansión** (*Spanning Tree Protocol*, STP), hoy estandarizado en IEEE 802.1D. Un **árbol de expansión** (*spanning tree*) es un subgrafo que conecta todos los nodos sin ciclos (el concepto de Matemáticas discretas; el cálculo de un árbol mínimo está en Algoritmos). Los switches lo calculan solos, hablando entre sí con mensajes llamados **BPDU** (*bridge protocol data unit*):

1. **Elegir la raíz.** Cada switch tiene un **identificador de puente** (*bridge ID*): una prioridad (por omisión 32.768, configurable en saltos de 4.096) más su dirección MAC. El de **menor** identificador es la **raíz**. En nuestra red, S1 tiene prioridad 4096 y gana.
2. **Elegir el puerto raíz de cada switch.** Cada switch que no es la raíz elige el puerto con el menor **costo** hacia la raíz. El costo de cada enlace depende de su velocidad (clásicamente, 4 para 1 Gbps, 19 para 100 Mbps y 100 para 10 Mbps). Si dos caminos empatan, gana el vecino de menor identificador.
3. **Elegir un puerto designado por enlace.** En cada enlace, el extremo del switch más cercano a la raíz es el **designado**: reenvía tramas hacia ese enlace.
4. **Bloquear el resto.** Los puertos que no son raíz ni designados se **bloquean**: no reenvían datos, pero siguen escuchando BPDU por si el camino principal falla.

*Diagrama: **Cómo cuatro switches abren un árbol con BPDU.** Los switches están en anillo (S1–S2, S1–S3, S2–S4 y S3–S4, cada enlace de costo 4). ① S1, con prioridad 4096, anuncia que es la raíz. ② S2 y S3 eligen su puerto raíz (R, el de menor costo hacia la raíz) y avisan a S4; S4 recibe dos ofertas de costo 8, empata y gana S2 por su identificador menor. ③ En cada enlace, el extremo más cercano a la raíz es el designado (D) y reenvía. ④ El puerto de S4 hacia S3 no es raíz ni designado: queda bloqueado (B), sigue oyendo BPDU y el bucle desaparece.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/03-enlace-y-ethernet.html#03-diagrama-6))

Cuando un enlace activo falla, los switches recalculan y el puerto bloqueado pasa a reenviar. El STP original tardaba entre 30 y 50 segundos en converger (esperaba 20 s a que expirara la información vieja y pasaba 15 s en cada uno de los estados de escucha y aprendizaje). Para una llamada o un chat, es una eternidad. **RSTP** (*Rapid Spanning Tree Protocol*, IEEE 802.1w, 2001) negocia entre vecinos y converge en un segundo o dos; hoy casi todo equipo usa RSTP o sus variantes.

STP tiene un costo: los enlaces bloqueados son capacidad **desperdiciada**. Por eso, en las redes modernas, el bucle se evita con otras ideas: se enrutan los paquetes (capa 3) en el borde en lugar de conmutar tramas, o se usan topologías que reparten el tráfico por varios caminos (las redes Clos y ECMP (*equal-cost multipath*, caminos múltiples de igual costo) del capítulo 13). Cómo se ve esto en una red de operador está en [Ethernet y switching](https://aaramirez.github.io/telco/04-ethernet-y-switching.html) de Cómo funciona un telco. Perlman, además, escribió un poema, *Algorhyme*, que resume el algoritmo en rima: «I think that I shall never see / a graph more lovely than a tree.»

> **Laboratorio interactivo: Una red de switches: envía tramas y mira cómo se llenan las tablas; agrega un enlace que forma un bucle y activa STP**
>
> Envía una trama del portátil al router y mira cómo se llenan las tablas de los cuatro switches (primero inundan, después van directo). Agrega el enlace S2–S4: se forma un bucle y una trama de difusión se multiplica sin parar. Activa STP: se elige la raíz, se bloquea un puerto y la tormenta desaparece. Prueba también la secuencia de tres tramas de la figura.
>
> Cada switch aprende la dirección de origen de cada trama que recibe (en qué puerto entró) y reenvía por la dirección de destino: si la conoce, solo por ese puerto; si no, o si es de difusión, por todos los demás. Sin el enlace extra, la red es un árbol y todo funciona. Con el enlace S2–S4 y sin STP, una trama inundada da vueltas sin parar: la simulación se detiene a las 300 copias (una tormenta de difusión). Con STP, el switch de menor identificador es la raíz (S1, prioridad 4096), cada enlace cuesta 4 y el puerto de S4 hacia S3 queda bloqueado, como en la figura del capítulo.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/03-enlace-y-ethernet.html#03-lab-2

## VLAN y el diseño de una red local

Todos los equipos de un switch están en el mismo dominio de difusión. En una red grande, eso es un problema de **escala** (cada difusión llega a todos y los ARP de miles de equipos son ruido), de **seguridad** (el invitado oye las difusiones del servidor de nómina) y de **gestión** (reorganizar equipos exige mover cables). Una **VLAN** (*virtual local area network*, red local virtual) divide **un solo switch físico en varios switches lógicos**: cada puerto se asigna a una VLAN, y las tramas de una VLAN nunca llegan a los puertos de otra.

Cuando una VLAN se extiende por varios switches, el enlace entre ellos (un **troncal**, *trunk*) lleva tramas de todas las VLAN y necesita saber a cuál pertenece cada una. Para eso el estándar IEEE 802.1Q inserta una **etiqueta** (*tag*) de 4 bytes después de la MAC de origen: dos bytes con el valor `0x8100` que avisan de la etiqueta, 3 bits de prioridad, 1 bit de elegibilidad de descarte y **12 bits** con el identificador de VLAN (VID, *VLAN identifier*). Con 12 bits hay 4.096 valores, y el 0 y el 4095 están reservados: se pueden usar 4.094 VLAN. La trama máxima pasa de 1.518 a 1.522 bytes. Los **puertos de acceso** (*access*) conectan equipos y no llevan etiqueta; el switch la agrega y la quita.

*Diagrama: **Dos VLAN sobre los mismos switches.** La VLAN 10 (equipos de la casa) y la VLAN 20 (invitados) comparten el cable troncal entre los dos switches, donde las tramas viajan con la etiqueta 802.1Q. Abajo, la trama con la etiqueta de 4 bytes: 0x8100, prioridad, bit de descarte y el VID de 12 bits.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/03-enlace-y-ethernet.html#03-diagrama-7))

Una consecuencia importante: dos VLAN son **redes distintas**, y las tramas no cruzan entre ellas. Para que un equipo de la VLAN 10 hable con uno de la VLAN 20, el tráfico tiene que pasar por un **router** (capa 3), que es además donde se pueden poner reglas de seguridad. Cada VLAN suele ser también una subred IP distinta (capítulo 4). Un operador usa VLAN para separar los servicios de un mismo cliente (Internet, televisión, voz) sobre un mismo enlace.

El diseño clásico de una red local de empresa tiene tres niveles: **acceso** (donde se conectan los equipos), **distribución** (que reúne los switches de acceso y enruta entre VLAN) y **núcleo** (*core*, que transporta lo agregado a toda velocidad). Una red más pequeña junta distribución y núcleo en dos niveles. Dentro de cada nivel se puede usar STP para tolerar fallos, y la regla práctica es mantener los dominios de difusión pequeños.

> **Un caso real.** Un operador de fibra al hogar (FTTH, *fiber to the home*) de la región tenía una red de agregación de un barrio con switches conectados en anillo, para tener respaldo si un cable se cortaba. Un día, al reconectar un cable durante una reparación, todos los clientes de esa zona perdieron el servicio en segundos y los equipos del operador mostraban sus puertos al 100 % con tráfico que nadie había generado. Era una tormenta de difusión: el cable reconectado cerró un anillo en el que el STP estaba desactivado en uno de los switches, y las difusiones dieron vueltas. Se resolvió quitando el cable, y después se activó el árbol de expansión rápido en toda la zona y se configuró que los puertos hacia clientes no pudieran participar en él. Lo que enseña el caso: un bucle en la capa de enlace es peor que un enlace caído, porque no hay un contador que lo detenga.

> **En la práctica.** **Un enlace redundante sin STP es una trampa.** Antes de agregar un cable «de respaldo» entre switches, comprueba que el árbol de expansión esté activo y quién es la raíz: si no lo has elegido tú, lo hará la dirección MAC más baja, y puede ser el switch más viejo y lejano. Pon prioridad baja en el switch que debe ser la raíz, y deja desactivado el STP en los puertos de acceso hacia equipos finales (con las protecciones que ofrece cada fabricante).

## La idea clave

Un switch aprende dónde está cada dirección mirando el origen de las tramas que recibe; lo que no sabe, lo inunda. Esa sencillez funciona hasta que hay un bucle: sin contador de saltos, una difusión se multiplica sin fin, y por eso los switches calculan entre sí un árbol de expansión y bloquean los enlaces sobrantes. La capa de enlace, además, comprueba cada trama con un CRC y, si el medio es compartido, sigue reglas para turnarse (ALOHA aprovecha como mucho 37 %; escuchar antes de hablar y detectar colisiones lo mejora).

## Pruébate

### Pruébate

- **¿Por qué el ALOHA ranurado rinde el doble que el puro?**
  Respuesta: Porque el tiempo en ranuras reduce la ventana en que dos tramas pueden chocar de dos tiempos de trama a uno: la probabilidad de éxito pasa de e^(−2G) a e^(−G) y el máximo, de 1/(2e) ≈ 0,184 a 1/e ≈ 0,368.
- **Con 10 estaciones y p = 0,1, ¿cuánto vale el rendimiento del ALOHA ranurado y cuál sería el máximo con 10 estaciones?**
  Respuesta: S = 10 · 0,1 · 0,9⁹ = 0,387. El máximo está en p = 1/N = 0,1, así que ya está en el óptimo.
- **¿Por qué la trama Ethernet mínima mide 64 bytes?**
  Respuesta: Porque el emisor debe seguir transmitiendo al menos 2τ (la ida y vuelta de la señal por el cable más largo) para detectar una colisión. 512 bits a 10 Mbps son 51,2 µs, y eso es el tiempo de ranura.
- **El portátil quiere enviar a `203.0.113.10`. ¿Qué MAC pide por ARP?**
  Respuesta: La de su puerta de enlace, `192.168.1.1`, es decir `02:00:00:00:00:01`. ARP solo resuelve direcciones de la red local; el servidor está en otra red.
- **¿Por qué un bucle de switches puede tumbar la red y un bucle de routers no?**
  Respuesta: Porque la trama Ethernet no tiene contador de saltos, y cada switch inunda las difusiones por todos los puertos: se multiplican sin fin. En IP, el TTL mata al paquete tras unos saltos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el *jumbo frame* y por qué no se usa en Internet pese a que reduce las cabeceras?
   Pista: busca «jumbo frames 9000 MTU path».
2. ¿Cómo reparte un switch el tráfico entre varios cables paralelos con la agregación de enlaces (LACP, *Link Aggregation Control Protocol*)?
   Pista: busca «IEEE 802.3ad LACP hash source destination».
3. ¿Qué es el *port security* y cómo ayuda frente al desbordamiento de la tabla MAC?
   Pista: busca «switch port security sticky MAC».
4. ¿Qué es un *VLAN hopping* y por qué la VLAN nativa de un troncal es un riesgo?
   Pista: busca «VLAN hopping double tagging native VLAN».
5. ¿Qué es el ARP gratuito (*gratuitous ARP*) y para qué lo usa un equipo que acaba de arrancar o de cambiar de tarjeta?
   Pista: busca «gratuitous ARP duplicate address detection».

## Para saber más

### Para saber más

- [Computer Networks: A Systems Approach, «Direct Links»](https://book.systemsapproach.org/direct.html) · entramado, errores, CSMA y Ethernet, en inglés
- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) · el ARP original, en inglés
- [Spanning Tree Protocol](https://en.wikipedia.org/wiki/Spanning_Tree_Protocol) · estados, costos, RSTP y el poema de Perlman, en inglés
- [Wireshark](https://www.wireshark.org/) · el analizador de paquetes gratuito de la práctica
- [Ethernet y switching, de Cómo funciona un telco](https://aaramirez.github.io/telco/04-ethernet-y-switching.html) · lo mismo con analogías y desde el operador
