---
titulo: "Transporte confiable sobre una red que pierde"
curso: "Redes de computadoras"
posicion: "Capítulo 07 de 14"
url: https://aaramirez.github.io/redes-de-computadoras/07-transporte-confiable.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Transporte confiable sobre una red que pierde

*La red de abajo hace lo que puede: a veces pierde un paquete, a veces lo duplica, a veces lo entrega tarde y fuera de orden. Y la aplicación quiere un mensaje que llegue una vez, completo y en su sitio. Este capítulo construye esa garantía desde cero sobre UDP, que no ofrece ninguna: números de secuencia, acuses, un temporizador, una ventana. Al final, el chat del curso gana su versión 2: mensajes que no se pierden, aunque la red sí.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/redes-de-computadoras/07-transporte-confiable.html.

El material de Computación está en proceso de curado: puede tener errores.

## UDP: multiplexar por puerto y nada más

El capítulo 1 terminó con una promesa: el *socket* esconde todo lo que viene después. Aquí empieza lo que esconde. La **capa de transporte** (*transport layer*) toma el servicio de **IP** (*Internet Protocol*, protocolo de Internet), que entrega datagramas sueltos de un computador a otro sin garantías, y lo convierte en algo que una aplicación pueda usar. La versión más pequeña posible de ese trabajo es **UDP** (*User Datagram Protocol*, protocolo de datagramas de usuario), que Jon Postel definió en 1980 en el **RFC** (*Request for Comments*, «petición de comentarios», la serie de documentos que define los estándares de Internet) 768, en tres páginas.

> **Imagínalo así.** Una oficina de correos entrega cartas a un edificio, pero el edificio tiene muchos inquilinos. IP lleva la carta hasta la puerta del edificio (la dirección IP). El número de apartamento (el **puerto**) dice cuál inquilino la recibe. UDP es el portero que solo mira el número de apartamento y deja la carta ahí, sin avisar al remitente de que llegó y sin garantizar que no se perdió en la calle.

Eso es todo lo que hace UDP: **multiplexar** (*multiplexing*, juntar los datos de varias aplicaciones en una sola tubería) al enviar y **demultiplexar** (*demultiplexing*, repartirlos) al recibir, usando el puerto. Su cabecera mide 8 bytes y tiene cuatro campos de 16 bits: puerto de origen, puerto de destino, longitud y suma de verificación.

*Diagrama: **La cabecera UDP y la entrega por puerto.** Arriba, los cuatro campos de 16 bits, con los valores de un datagrama del chat: el extremo A (puerto de origen 52311) escribe «hola» al puerto 5051. La longitud es 15: 8 de la cabecera UDP, 3 de la cabecera propia del chat (que se explica al final del capítulo) y 4 del texto. Abajo, A y B envían al mismo `203.0.113.10:5051` (las direcciones y los puertos son los de cada extremo antes del **NAT**, *Network Address Translation*, traducción de direcciones de red, que el operador aplica en el camino); el campo «protocolo» de IP (17 para UDP) manda el datagrama a UDP, y el puerto de destino lo lleva a un único *socket*, que recibe de todos. Con **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión, el transporte con conexiones del capítulo siguiente) cada pareja de extremos tendría su propio *socket*.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/07-transporte-confiable.html#07-diagrama-1))

Dos detalles de diseño importan. Primero, un *socket* UDP se identifica **solo por la dirección y el puerto de destino**: el servidor del chat tiene un único *socket* y le llegan datagramas de todos los clientes, y es la aplicación la que debe distinguir quién es quién mirando de dónde vino cada uno (`recvfrom` devuelve esa dirección). En TCP, en cambio, cada conexión es una pareja de extremos y tiene su propio *socket*. Segundo, UDP **conserva los límites de los mensajes**: si envías 100 bytes y luego 50, el receptor recibe un datagrama de 100 y otro de 50, nunca 150 juntos. TCP es un flujo de bytes y no los conserva; lo verás en el capítulo siguiente.

### La suma de verificación

El campo de **suma de verificación** (*checksum*) detecta datagramas dañados en el camino. Se calcula al estilo de Internet: se parte el contenido en palabras de 16 bits, se suman con **acarreo circular** (el acarreo que sale por la izquierda se suma de nuevo por la derecha, aritmética de complemento a uno) y se envía el complemento del resultado. El receptor suma todo, incluida la suma de verificación, y debe obtener cero:

```
def suma_internet(palabras):
    s = 0
    for w in palabras:
        s += w
        s = (s & 0xFFFF) + (s >> 16)   # el acarreo vuelve a entrar
    return ~s & 0xFFFF

c = suma_internet([0x1234, 0xABCD, 0x0F0F])
print(hex(c))                                             # 0x32ef
print(hex(suma_internet([0x1234, 0xABCD, 0x0F0F, c])))    # 0x0: llegó íntegro
```

UDP incluye en la cuenta una **pseudo-cabecera** con las direcciones IP de origen y destino y el número de protocolo, para detectar un datagrama entregado al computador equivocado. En **IPv4** (*Internet Protocol version 4*, la versión de direcciones de 32 bits) la suma es opcional (cero significa «no la calculé»); en **IPv6** (*Internet Protocol version 6*, la versión de direcciones de 128 bits) es obligatoria, porque IPv6 quitó la suma de verificación de su propia cabecera. Es una defensa débil, hecha para ser barata: dos errores que se compensan pasan sin ser vistos. La matemática de los códigos que detectan y corrigen errores, como el **CRC** (*Cyclic Redundancy Check*, comprobación de redundancia cíclica) y el código de **Hamming** (que además corrige), está en [Teoría de la información](https://aaramirez.github.io/teoria-de-la-informacion/temario.html); la capa de enlace ya usa un CRC en cada trama, como viste en [Enlace y Ethernet](https://aaramirez.github.io/redes-de-computadoras/03-enlace-y-ethernet.html).

¿Para qué sirve entonces un protocolo que no promete nada? Para todo lo que prefiere controlar la confiabilidad por su cuenta o no la necesita: consultas **DNS** (*Domain Name System*, sistema de nombres de dominio) de un solo datagrama ([DNS a fondo](https://aaramirez.github.io/redes-de-computadoras/11-dns-a-fondo.html)), voz y video en tiempo real, juegos, y **QUIC** (*Quick UDP Internet Connections* en su origen; hoy es solo un nombre), que reconstruye sobre UDP un transporte completo ([QUIC y HTTP por debajo](https://aaramirez.github.io/redes-de-computadoras/10-quic-y-http-por-debajo.html)). Una voz que llega tarde ya no sirve; retransmitirla sería peor que perderla. La explicación del transporte con analogías, sin código, está en [Cómo funciona un telco](https://aaramirez.github.io/telco/07-transporte.html).

## Construir la confiabilidad: acuses, temporizadores y números de secuencia

Supón que el servidor del chat debe recibir cada mensaje del extremo A exactamente una vez y en orden, pero lo único que tiene debajo es UDP. El problema se llama **transferencia confiable de datos** (*reliable data transfer*, *rdt*) y es uno de los problemas centrales de las redes. Se resuelve con tres piezas, y cada una existe porque la anterior no basta.

> **Imagínalo así.** Mandas un paquete por mensajería a una oficina. Si no te confirman la entrega, no sabes si llegó. Pides **acuse de recibo**. Si el acuse no llega en una semana, **vuelves a mandar** el paquete (un temporizador). Pero ahora la oficina podría recibir dos paquetes iguales: si el acuse se perdió, el primero sí había llegado. Para no tratar la copia como un pedido nuevo, **numeras** cada paquete, y la oficina descarta el número que ya recibió.

Las tres piezas, entonces:

- **Acuse de recibo** (*acknowledgment*, ACK): el receptor avisa que un paquete llegó. Sin él, el emisor no sabe nada.
- **Temporizador** (*timer*) y **retransmisión**: si el ACK no llega a tiempo, el emisor supone que algo se perdió y reenvía. El plazo debe ser mayor que un viaje de ida y vuelta (*round-trip time*, RTT); cómo elegirlo bien es tema del capítulo de [TCP](https://aaramirez.github.io/redes-de-computadoras/08-tcp.html).
- **Número de secuencia** (*sequence number*): una etiqueta en cada paquete que permite al receptor distinguir uno nuevo de una copia, y ordenar lo que llega.

Esta construcción supone que el canal puede perder y duplicar paquetes, pero no entregar uno dañado sin que se note (para eso está la suma de verificación, que convierte un paquete dañado en un paquete perdido) ni inventar paquetes. Un canal que además puede entregar uno viejo de hace un minuto exige más cuidado, y lo verás en la sección del tamaño de la ventana.

El protocolo más simple que usa las tres piezas es **parar y esperar** (*stop-and-wait*). El emisor manda un paquete con su número, arranca el temporizador y espera. Si llega el ACK de ese número, manda el siguiente. Si el temporizador vence, reenvía el mismo. El receptor confirma todo lo que recibe, incluso los duplicados, pero solo entrega a la aplicación lo nuevo. Con números de secuencia de un solo bit (0 y 1, alternados) basta: ese protocolo se llama del **bit alternante** (*alternating-bit protocol*) y se describió en 1969.

*Diagrama: **Parar y esperar, en cuatro escenarios.** Cada panel es un diagrama de espacio y tiempo: el emisor a la izquierda, el receptor a la derecha, el tiempo hacia abajo. a) Sin pérdida, cada paquete cuesta un viaje de ida y vuelta. b) Si se pierde el DATOS, el temporizador vence y el mismo paquete se retransmite (línea punteada). c) Si se pierde el ACK, el emisor retransmite, pero el receptor ve el número que ya entregó, descarta el duplicado y vuelve a confirmar. d) Si el temporizador vence demasiado pronto, no se pierde nada, pero llega un duplicado que el número de secuencia permite descartar.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/07-transporte-confiable.html#07-diagrama-2))

Los cuatro escenarios son los que hay que pensar para cualquier protocolo confiable: ida perdida, vuelta perdida y un temporizador impaciente. El tercero y el cuarto se ven idénticos desde el emisor (vence el plazo, retransmite) y por eso el receptor necesita los números: sin ellos, el duplicado del caso c) se entregaría dos veces.

## Parar y esperar y su utilización: por qué es lento en un enlace largo

Parar y esperar es correcto, pero tiene un problema de rendimiento que no se nota en una red local y es devastador en una larga. Sea un enlace de velocidad **R** (bits por segundo), paquetes de **L** bits y un tiempo de ida y vuelta RTT. Transmitir un paquete tarda **L/R**. Después el emisor espera el ACK, y el ciclo completo dura RTT + L/R. La fracción del tiempo que el emisor está ocupado es la **utilización** (*utilization*): `U = (L/R) / (RTT + L/R)`. Con los números del curso:

| Enlace | R | L | L/R | RTT | Utilización | Para llenar el enlace |
|---|---|---|---|---|---|---|
| Satélite | 10 Mbps | 1.250 B | 1 ms | 600 ms | 1/601 ≈ **0,17 %** | 601 paquetes en vuelo |
| Fibra entre ciudades | 1 Gbps | 1.500 B | 12 µs | 30 ms | **0,04 %** | 2.501 paquetes en vuelo |

El satélite del ejemplo es geoestacionario: la señal sube y baja unos 36.000 km en cada sentido y el RTT ronda los 600 ms. El emisor usa un 0,17 % del enlace: de 10 Mbps, unos **17 kbps**. La fibra de 1 Gbps entre dos ciudades con 30 ms de RTT es peor en términos relativos: **0,04 %**, unos 0,4 Mbps de un gigabit. Lo que importa no es la capacidad del enlace sino el producto entre ella y el retardo: el **producto ancho de banda por retardo** (*bandwidth-delay product*, BDP), los bits que caben «en vuelo» dentro del enlace, que ya calculaste en [Capas y medidas](https://aaramirez.github.io/redes-de-computadoras/02-capas-y-medidas.html). Comprar un enlace más rápido no ayuda a un emisor que se pasa el tiempo esperando.

*Diagrama: **Utilización con y sin ventana.** Arriba, parar y esperar en el satélite: en cada ciclo de 601 ms el emisor transmite 1 ms y espera 600. Abajo, con 601 paquetes en vuelo, el primer ACK llega justo cuando sale el último paquete de la ventana y la línea no se detiene. Los dos recuadros comparan el satélite y la fibra con la misma fórmula.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/07-transporte-confiable.html#07-diagrama-3))

> **Laboratorio interactivo: Utilización del emisor: la fórmula y el simulador, para un enlace satelital y para fibra**
>
> Pulsa «Satélite» y mira 0,17 % con ventana 1. Después pulsa «W que llena el enlace» y comprueba que la utilización pasa al 100 % con 601 paquetes en vuelo. Pulsa primero «W = 1 (parar y esperar)» y luego baja el RTT de 600 a 20 ms: mira cuánto mejora parar y esperar sin tocar el ancho de banda; vuelve a 600 y sube el ancho de banda a 1 Gbps: la utilización cae. La barra muestra cuándo el emisor transmite y cuándo espera, y el simulador y la fórmula dan el mismo número.
>
> La barra muestra cuándo el emisor está transmitiendo (color) y cuándo espera (vacío) durante dos viajes de ida y vuelta. Fórmula: U = W · (L/R) / (RTT + L/R), con tope de 1. El simulador manda los paquetes uno a uno: el paquete i sale cuando la línea está libre y ya llegó el ACK del paquete i − W, y se mide cuánto tiempo estuvo ocupada la línea en cuatro viajes de ida y vuelta.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/07-transporte-confiable.html#07-lab-2

La solución es obvia en cuanto se ve el problema: mientras llega el ACK del primer paquete, el emisor debe seguir mandando. Eso se llama *pipelining*.

## *Pipelining*: retroceso N (*Go-Back-N*) y repetición selectiva

El **envío en cañería** (*pipelining*) permite varios paquetes en vuelo sin confirmar. Tiene dos consecuencias inmediatas: los números de secuencia deben ser más que dos, y el emisor y el receptor necesitan **búferes** (memoria para guardar paquetes enviados sin confirmar, o recibidos fuera de orden). Hay dos familias de soluciones, y la diferencia es qué hace el receptor con un paquete que llega después de un hueco.

> **Imagínalo así.** Una fábrica envía cajas numeradas a un cliente. Si falta la caja 2 y ya llegaron la 3, la 4 y la 5, hay dos políticas. En una, el cliente **rechaza todo lo que llegó después** de la falta y pide que el fabricante repita desde la 2 (retroceso N). En la otra, el cliente **guarda la 3, la 4 y la 5 en un estante** y pide solo la 2 (repetición selectiva). La segunda gasta menos viajes y más estante.

**Retroceso N** (*Go-Back-N*, GBN) permite hasta **N** paquetes sin confirmar: esa cantidad es la **ventana** (*window*). El receptor es muy simple: solo acepta el paquete con el número que espera; si llega otro, lo descarta y repite el ACK del último en orden. Los acuses son **acumulativos**: «ACK k» significa «recibí en orden todo hasta k». El emisor tiene un solo temporizador, el del paquete más antiguo sin confirmar; si vence, retransmite **ese y todos los que envió después**. Es fácil de implementar y no necesita búfer en el receptor, pero un solo paquete perdido provoca retransmitir toda la ventana, y con muchas pérdidas o ventanas grandes eso desperdicia ancho de banda.

**Repetición selectiva** (*Selective Repeat*, SR) corrige ese desperdicio. El receptor **acepta y guarda** los paquetes fuera de orden que caen dentro de su ventana y confirma cada uno individualmente; entrega a la aplicación solo cuando se llena el hueco, en orden. El emisor lleva **un temporizador por paquete** y retransmite únicamente el que venció. Cuesta más memoria y más estado, pero transmite el mínimo.

*Diagrama: **Un paquete perdido, dos respuestas.** Ventana de 4. El emisor envía 0, 1, 2 y 3; el 2 se pierde, y al llegar los ACK 0 y 1 envía 4 y 5. A la izquierda, retroceso N: el receptor descarta 3, 4 y 5 (llegaron fuera de orden) y repite ACK 1; al vencer el plazo del 2, el emisor reenvía 2, 3, 4 y 5. A la derecha, repetición selectiva: el receptor confirma 3, 4 y 5 y los guarda; al vencer el plazo, el emisor reenvía solo el 2, y el receptor entrega 2, 3, 4 y 5 en orden.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/07-transporte-confiable.html#07-diagrama-4))

La diferencia se mide en el laboratorio: con las mismas pérdidas, retroceso N en general retransmite más paquetes y tarda más, pero la semilla puede invertir el orden: un ACK perdido penaliza a repetición selectiva, que espera el temporizador de ese paquete, mientras que el acuse acumulativo de retroceso N lo cubre el siguiente. Con pérdida cero ambos son idénticos y la ventana lo decide todo.

> **Laboratorio interactivo: Protocolos de ventana animados: parar y esperar, retroceso N y repetición selectiva sobre una red que pierde**
>
> Elige un protocolo y pulsa «El caso del curso» para ver exactamente la figura anterior: se pierde el paquete 2. Después sube la pérdida al 30 %, cambia la semilla para ver otra suerte y compara en la tabla los tres protocolos con las mismas pérdidas. Aumenta el retardo de ida a 15 ticks y mira cómo parar y esperar se queda casi siempre en blanco, mientras que una ventana de 8 mantiene ocupado al emisor.
>
> Se envían 10 paquetes. Cada paquete tarda 3 ticks en salir del emisor; el retardo de ida es el que eliges; el temporizador vale 2·retardo + 5. Cada paquete y cada ACK se pierde con la probabilidad elegida, con una suerte fija por semilla: los tres protocolos sufren exactamente las mismas pérdidas, así que la comparación es justa. Con pérdida 0 y ventana 1, la utilización es 3 de cada 2·retardo + 3 ticks.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/07-transporte-confiable.html#07-lab-1

Los dos protocolos conviven en los sistemas reales. TCP es, a grandes rasgos, un híbrido: acuses acumulativos y un solo temporizador, como retroceso N, más la opción de acuses selectivos (**SACK**, *selective acknowledgment*) de la repetición selectiva, que verás en el capítulo siguiente. QUIC usa acuses por rangos, más cercanos a la repetición selectiva.

## El tamaño de la ventana y el espacio de números de secuencia

Los números de secuencia ocupan un campo de tamaño fijo (1 bit en el bit alternante, 16 en el chat, 32 en TCP), así que **se reutilizan**: después del máximo vuelve el cero. La pregunta es cuánta ventana se puede permitir sin que el receptor confunda un paquete nuevo con uno viejo que reaparece.

Para retroceso N, con N números de secuencia la ventana puede ser como máximo N − 1: el receptor solo acepta un número, el que espera, y el ACK acumulativo deshace la ambigüedad. Para repetición selectiva es más estricto: **la ventana debe ser como máximo la mitad del espacio de números**. La razón se ve con un ejemplo mínimo. Sea N = 4 (números 0 a 3) y una ventana de 3 en emisor y receptor.

*Diagrama: **Por qué la mitad.** Con 4 números y ventana 3, tras entregar 0, 1 y 2 el receptor espera 3, 0 o 1. Si llega un DATOS 0 no puede saber si es el 0 nuevo (los ACK llegaron y el emisor avanzó) o un 0 viejo retransmitido (los tres ACK se perdieron). En el segundo caso entregaría un duplicado como si fuera dato nuevo. Con ventana 2, las ventanas {0, 1} del emisor y {2, 3} del receptor no se solapan y no hay ambigüedad.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/07-transporte-confiable.html#07-diagrama-5))

El chat usa 16 bits, así que N = 65.536 y la ventana de 8 deja un margen enorme. Pero el cálculo cambia si los paquetes pueden **vivir mucho tiempo en la red**. Un paquete extraviado en un router puede reaparecer segundos después; si en ese tiempo el emisor ya dio la vuelta al espacio de números, el paquete viejo parecerá válido. Por eso TCP, donde el emisor puede mandar gigabytes sin parar, define un **tiempo máximo de vida del segmento** (*maximum segment lifetime*, MSL), numera **bytes** con 32 bits y agrega una marca de tiempo para distinguir vueltas del contador cuando la velocidad es alta. Todo esto vive en el capítulo siguiente.

Otro límite práctico es el búfer: cuántos paquetes puede guardar el receptor determina su ventana. En TCP, el receptor anuncia ese número en cada ACK. Es el **control de flujo** (*flow control*), que no hay que confundir con el control de congestión (que protege a la red, no al receptor); cada uno tiene su capítulo.

## El chat, versión 2: mensajes que no se pierden sobre UDP

La versión 1 del chat ([Un chat con un socket](https://aaramirez.github.io/redes-de-computadoras/01-un-chat-con-un-socket.html)) usaba TCP, y TCP escondía todo lo de este capítulo. La versión 2 lo hace a mano sobre UDP, puerto 5051. Cada datagrama lleva una **cabecera propia de 3 bytes**: un byte de tipo (0 es DATOS y 1 es ACK) y dos bytes con el número de secuencia, en orden *big-endian* (el byte más significativo primero, como en todas las cabeceras de la red). Después va el texto en **UTF-8** (*Unicode Transformation Format* de 8 bits, la codificación que escribe cada carácter con 1 a 4 bytes). El mensaje `hola` con el número 7 son los bytes `00 00 07 68 6f 6c 61`, y su acuse, `01 00 07`.

*Diagrama: **El chat v2 por dentro.** Arriba, el formato del datagrama con ejemplos en hexadecimal. Abajo, el estado que mantiene cada extremo por cada par. El emisor guarda un diccionario de paquetes en vuelo con su instante de envío, y cada 50 ms retransmite los que llevan más de 0,5 s sin acuse. El receptor calcula la distancia del número recibido al que espera, módulo 65.536: dentro de la ventana, guarda y entrega en orden; justo antes, es un duplicado cuyo acuse se perdió y se vuelve a confirmar.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/07-transporte-confiable.html#07-diagrama-6))

*Diagrama: **Un mensaje del chat v2, con una pérdida.** El extremo A envía ① un DATOS con número 7 y el texto «hola»; ② el servidor lo confirma con un ACK 7 y, ya entregado, lo reenvía a B. ③ Ese datagrama se pierde. El servidor lleva su propia cuenta con cada par (aquí va en el 3) y su propio temporizador: ④ al cabo de 0,5 s sin acuse reenvía el mismo número (línea punteada) y ⑤ B lo confirma con un ACK 3. Con A ocurre lo mismo en sentido inverso, y cada par tiene su propia ventana.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/07-transporte-confiable.html#07-diagrama-7))

El programa es un solo archivo, `chat_v2_udp.py`, que cumple los dos papeles. Ventana 1 es parar y esperar; ventana 8, repetición selectiva. Las pérdidas se simulan con `--perdida` (probabilidad de descartar cada paquete al enviarlo), porque en `127.0.0.1` casi nunca se pierde nada. El servidor reenvía cada mensaje a todos los pares que conoce, con la misma garantía y la forma `[ip:puerto] texto`, igual que en la versión 1. Dos líneas con `ConnectionResetError` ignoran el aviso que Windows entrega cuando el otro lado de un *socket* UDP ya no escucha.

```
"""Chat, versión 2: mensajes que no se pierden sobre UDP (puerto 5051).

Cabecera propia de 3 bytes: tipo (0 DATOS, 1 ACK) y número de secuencia de 16 bits.
Temporizador de 0,5 s por paquete. Con --ventana 1 es parar y esperar;
con --ventana 8 es repetición selectiva.

    python chat_v2_udp.py servidor --ventana 8 --perdida 0.2
    python chat_v2_udp.py cliente --ventana 8 --perdida 0.2
"""
import argparse
import random
import socket
import struct
import sys
import threading
import time

PUERTO = 5051
CAB = struct.Struct(">BH")          # tipo (1 byte) + secuencia (2 bytes), big-endian
DATOS, ACK = 0, 1
RTO = 0.5                           # segundos
MOD = 65536

class Canal:
    """Un sentido de ida y otro de vuelta con un par: emisor y receptor de repetición selectiva."""

    def __init__(self, sock, par, ventana, perdida, entregar):
        self.sock, self.par = sock, par
        self.ventana, self.perdida, self.entregar = ventana, perdida, entregar
        self.base = 0          # el más viejo sin acuse
        self.sig = 0           # el próximo número que se usará
        self.en_vuelo = {}     # seq -> [carga, instante del último envío]
        self.pendientes = []   # mensajes que esperan hueco en la ventana
        self.esperado = 0      # receptor: el próximo número en orden
        self.guardados = {}    # receptor: paquetes fuera de orden
        self.cerrojo = threading.RLock()
        self.enviados = self.retransmitidos = 0

    def _tx(self, tipo, seq, carga=b""):
        if random.random() < self.perdida:      # pérdida simulada: el paquete "se pierde" en la red
            return
        self.sock.sendto(CAB.pack(tipo, seq) + carga, self.par)

    def enviar(self, texto):
        with self.cerrojo:
            self.pendientes.append(texto.encode("utf-8"))
            self._llenar()

    def _llenar(self):
        while self.pendientes and (self.sig - self.base) % MOD < self.ventana:
            carga = self.pendientes.pop(0)
            self.en_vuelo[self.sig] = [carga, time.monotonic()]
            self._tx(DATOS, self.sig, carga)
            self.enviados += 1
            self.sig = (self.sig + 1) % MOD

    def vencidos(self):
        """Retransmite solo los paquetes cuyo temporizador venció (repetición selectiva)."""
        ahora = time.monotonic()
        with self.cerrojo:
            for seq, ent in self.en_vuelo.items():
                if ahora - ent[1] > RTO:
                    ent[1] = ahora
                    self._tx(DATOS, seq, ent[0])
                    self.retransmitidos += 1

    def libre(self):
        with self.cerrojo:
            return not self.en_vuelo and not self.pendientes

    def recibir(self, tipo, seq, carga):
        with self.cerrojo:
            if tipo == ACK:
                self.en_vuelo.pop(seq, None)
                while self.base != self.sig and self.base not in self.en_vuelo:
                    self.base = (self.base + 1) % MOD
                self._llenar()
                return
            dist = (seq - self.esperado) % MOD
            if dist < self.ventana:                       # dentro de la ventana del receptor
                self.guardados[seq] = carga
                while self.esperado in self.guardados:    # entrega en orden
                    self.entregar(self.guardados.pop(self.esperado).decode("utf-8"))
                    self.esperado = (self.esperado + 1) % MOD
                self._tx(ACK, seq)
            elif dist >= MOD - self.ventana:              # duplicado viejo: su ACK se perdió
                self._tx(ACK, seq)

def temporizador(canales):
    while True:
        time.sleep(0.05)
        for c in list(canales()):
            c.vencidos()

def servidor(args):
    sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    sock.bind(("127.0.0.1", PUERTO))
    canales = {}

    def hacer_entrega(par):
        def entregar(texto):
            linea = f"[{par[0]}:{par[1]}] {texto}"
            print(linea, flush=True)
            for c in list(canales.values()):
                c.enviar(linea)
        return entregar

    threading.Thread(target=temporizador, args=(canales.values,), daemon=True).start()
    print(f"Servidor UDP en 127.0.0.1:{PUERTO}, ventana {args.ventana}, pérdida {args.perdida}", flush=True)
    while True:
        try:
            datos, par = sock.recvfrom(2048)
        except ConnectionResetError:   # Windows avisa así que un par ya no escucha: se ignora
            continue
        if len(datos) < CAB.size:
            continue
        tipo, seq = CAB.unpack(datos[:CAB.size])
        if par not in canales:
            canales[par] = Canal(sock, par, args.ventana, args.perdida, hacer_entrega(par))
        canales[par].recibir(tipo, seq, datos[CAB.size:])

def cliente(args):
    sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    sock.bind(("127.0.0.1", 0))   # puerto efímero que elige el sistema
    canal = Canal(sock, (args.servidor, PUERTO), args.ventana, args.perdida,
                  lambda t: print(t, flush=True))
    threading.Thread(target=temporizador, args=(lambda: [canal],), daemon=True).start()

    def escuchar():
        while True:
            try:
                datos, _ = sock.recvfrom(2048)
            except ConnectionResetError:
                continue
            if len(datos) >= CAB.size:
                tipo, seq = CAB.unpack(datos[:CAB.size])
                canal.recibir(tipo, seq, datos[CAB.size:])

    threading.Thread(target=escuchar, daemon=True).start()
    inicio = time.monotonic()
    for linea in sys.stdin:
        canal.enviar(linea.rstrip("\n"))
    while not canal.libre():
        time.sleep(0.05)
    duracion = time.monotonic() - inicio
    time.sleep(args.espera)   # deja llegar lo que el servidor reenvía
    print(f"enviados {canal.enviados}, retransmitidos {canal.retransmitidos}, "
          f"todos confirmados en {duracion:.1f} s", file=sys.stderr)

if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("rol", choices=["servidor", "cliente"])
    ap.add_argument("--ventana", type=int, default=8, help="1 = parar y esperar")
    ap.add_argument("--perdida", type=float, default=0.0, help="probabilidad de perder cada paquete al enviarlo")
    ap.add_argument("--servidor", default="127.0.0.1")
    ap.add_argument("--espera", type=float, default=3.0, help="segundos de espera al final del cliente")
    args = ap.parse_args()
    (servidor if args.rol == "servidor" else cliente)(args)
```

Mira lo que le falta, que es mucho. El temporizador es fijo, 0,5 s, sin importar si la red real tarda 2 ms o 2 s: demasiado corto provoca duplicados, demasiado largo causa esperas inútiles. No hay control de flujo ni de congestión: si el servidor tarda, la ventana de 8 sigue siendo 8; si la red se satura, el chat insistiría al mismo ritmo y empeoraría las cosas. No hay conexión, así que nadie se entera de cuándo el otro extremo se fue. Todo eso lo resuelve TCP, y por eso el capítulo siguiente reescribe el chat sobre él: casi nadie reescribe la confiabilidad a mano, y quien lo hace con razón, como QUIC, la construye con mucho más cuidado.

### Práctica (en la terminal): Mide el efecto de la ventana con tu propio chat

Vas a correr el chat versión 2 con pérdidas simuladas del 20 %, primero con ventana 1 (parar y esperar) y después con ventana 8. No toca la red: todo ocurre en `127.0.0.1`. Necesitas dos terminales. En la primera, **antes de guardar el archivo**, crea la carpeta de trabajo con su entorno virtual:

```
# Windows (PowerShell)
mkdir redes\chat
cd redes\chat
python -m venv .venv
.venv\Scripts\Activate.ps1

# macOS y Linux
mkdir -p redes/chat
cd redes/chat
python3 -m venv .venv
source .venv/bin/activate
```

Guarda el código de arriba como `chat_v2_udp.py` dentro de `redes/chat` y, con el entorno activado, arranca el servidor con ventana 1:

```
python chat_v2_udp.py servidor --ventana 1 --perdida 0.2
```

En la segunda terminal, entra a la misma carpeta, activa el entorno virtual y corre el cliente, que envía 20 mensajes y mide cuánto tarda en recibir todos los acuses.

```
# Windows (PowerShell)
1..20 | ForEach-Object { "mensaje $_" } | python chat_v2_udp.py cliente --ventana 1 --perdida 0.2

# macOS y Linux
seq 1 20 | sed 's/^/mensaje /' | python chat_v2_udp.py cliente --ventana 1 --perdida 0.2
```

1. Anota la última línea del cliente: cuántos paquetes se enviaron, cuántos se retransmitieron y en cuántos segundos quedó todo confirmado.
2. Detén el servidor con Ctrl+C, vuelve a arrancarlo con `--ventana 8` y repite el cliente con `--ventana 8`.
3. Repite las dos pruebas con `--perdida 0` en el servidor y en el cliente.

**Qué observar:** con ventana 8 el cliente termina en una fracción del tiempo de la ventana 1, porque no espera cada acuse; con 20 % de pérdida, la ventana 1 tarda varios segundos más, porque cada paquete perdido cuesta un temporizador completo de 0,5 s con la línea ociosa. Los números varían entre corridas, porque las pérdidas son al azar. Los mensajes llegan siempre completos y en orden, aunque se perdieran paquetes.

### Práctica (en la terminal): Mira el datagrama del chat con Wireshark

Vas a capturar los datagramas del chat en tu propio equipo. Wireshark es gratuito y se descarga de wireshark.org; en Windows su instalador incluye Npcap, que permite capturar el tráfico de `127.0.0.1` con la interfaz «Adapter for loopback traffic capture». Necesitas el chat v2 de la práctica anterior (la carpeta `redes/chat` con el entorno virtual activado, en dos terminales). En la primera, arranca el servidor:

```
python chat_v2_udp.py servidor --ventana 8
```

Abre Wireshark y empieza a capturar en la interfaz de bucle local: «Adapter for loopback traffic capture» en Windows, `lo0` en macOS y `lo` en Linux. Escribe `udp.port == 5051` en el filtro de visualización. Con la captura en marcha, en la segunda terminal corre el cliente:

```
# Windows (PowerShell)
1..5 | ForEach-Object { "mensaje $_" } | python chat_v2_udp.py cliente --ventana 8 --espera 1

# macOS y Linux
seq 1 5 | sed 's/^/mensaje /' | python chat_v2_udp.py cliente --ventana 8 --espera 1
```

1. Detén la captura y pulsa un paquete. Abre «User Datagram Protocol» y luego «Data».
2. Compara un paquete del cliente (puerto de destino 5051) con uno que sale del servidor (puerto de origen 5051).

**Qué observar:** en la cabecera UDP, el puerto de destino 5051, la longitud y la suma de verificación. En «Data», los primeros 3 bytes: `00 00 NN` para DATOS y `01 00 NN` para ACK, con NN el número de secuencia, que crece de a uno. Cada DATOS del cliente tiene su ACK del servidor, y el servidor reenvía cada mensaje de vuelta, con otro DATOS y otro ACK. Si lo repites con `--perdida 0.3` en ambos extremos, verás el mismo número de secuencia dos veces.

> **Un caso real.** Un operador de fibra al hogar de la región usaba un servicio de sondeo de sus equipos por UDP: un sistema central preguntaba el estado a miles de equipos de cliente en rondas. Funcionaba bien en las pruebas y fallaba en producción cuando la red se llenaba: algunas respuestas se perdían, el sistema central no lo sabía, y los informes quedaban incompletos sin ningún error visible. Se parcheó con una regla: si no llega respuesta en dos segundos, reintentar hasta tres veces, con un número en cada pregunta para ignorar respuestas duplicadas. Era, sin saberlo, parar y esperar con tres intentos. Después, para no tener mil preguntas esperando a la vez, se pasó a enviar lotes con una ventana, y alguien notó que estaban reescribiendo la mitad de TCP. La lección es la del capítulo: la confiabilidad no desaparece al elegir UDP; se mueve a la aplicación, que debe volver a escribirla, y bien.

> **En la práctica.** **Antes de usar UDP, pregunta qué pasa si se pierde.** UDP es la elección correcta si el dato caduca (voz, video, una posición en un juego, una medición que se repite) o si la aplicación ya tiene su propia recuperación (DNS repite la consulta; QUIC reconstruye todo). Si la aplicación necesita que cada byte llegue en orden, usa TCP o QUIC antes de inventar un protocolo: los defectos que tendrá el tuyo (temporizadores fijos, ventanas que ignoran la congestión, números de secuencia que dan la vuelta) los resolvió TCP hace décadas. Y si usas UDP, mantén el datagrama por debajo de la **MTU** (*maximum transmission unit*, unidad máxima de transmisión) del camino (1.500 bytes menos las cabeceras): un datagrama que se fragmenta se pierde entero si se pierde un solo fragmento.

## La idea clave

La confiabilidad se construye con tres piezas: **numerar** cada paquete, **confirmar** los que llegan y **retransmitir** los que no se confirmaron a tiempo. Parar y esperar las usa con una ventana de 1, y por eso su utilización es (L/R) / (RTT + L/R): en un enlace con mucho retardo, casi nada (0,17 % por satélite). El *pipelining* mantiene muchos paquetes en vuelo; retroceso N se conforma con un receptor sin búfer y retransmite de más, mientras que repetición selectiva guarda lo que llega fuera de orden y reenvía solo lo perdido, a cambio de más estado. Y los números de secuencia se reutilizan, así que la ventana de repetición selectiva debe ser como máximo la mitad del espacio de números.

## Pruébate

### Pruébate

- **¿Qué identifica a un *socket* UDP y qué identifica a uno TCP?**
  Respuesta: UDP, solo la dirección y el puerto de destino: un *socket* recibe datagramas de cualquier origen. TCP, la pareja completa de direcciones y puertos de origen y de destino, así que cada conexión tiene su *socket*.
- **Un enlace de 10 Mbps con RTT de 600 ms y paquetes de 1.250 bytes, ¿qué utilización da parar y esperar y cuántos paquetes en vuelo hacen falta para llenarlo?**
  Respuesta: L/R es 1 ms, así que U = 1/601 ≈ 0,17 %. Para llenar el enlace hacen falta 601 paquetes en vuelo: los 600 ms del viaje de ida y vuelta más el paquete que se está transmitiendo.
- **¿Por qué el receptor de parar y esperar debe confirmar también los duplicados?**
  Respuesta: Porque un duplicado suele significar que el ACK anterior se perdió. Si el receptor no lo confirmara, el emisor seguiría retransmitiendo para siempre. Lo confirma, pero no lo entrega otra vez a la aplicación, gracias al número de secuencia.
- **Con ventana 4 se pierde el paquete 2 y ya se enviaron 3, 4 y 5. ¿Cuántos paquetes retransmiten retroceso N y repetición selectiva?**
  Respuesta: Retroceso N reenvía 4 (2, 3, 4 y 5); repetición selectiva reenvía 1 (el 2), porque su receptor guardó 3, 4 y 5.
- **¿Por qué con 4 números de secuencia la ventana de repetición selectiva no puede ser 3?**
  Respuesta: Porque tras entregar 0, 1 y 2, el receptor espera 3, 0 o 1, y no puede distinguir un 0 nuevo de un 0 retransmitido si se perdieron los tres ACK. La ventana debe ser como máximo la mitad, 2.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Cuando un NAT cambia una dirección o un puerto, ¿cómo corrige la suma de verificación sin recalcularla desde cero?
   Pista: busca «incremental update of the Internet checksum [RFC 1624](https://www.rfc-editor.org/rfc/rfc1624)».
2. ¿Qué es UDP-Lite y para qué servicios admite que lleguen datos con bits dañados?
   Pista: busca «UDP-Lite [RFC 3828](https://www.rfc-editor.org/rfc/rfc3828) partial checksum».
3. ¿Cómo hace el protocolo SCTP para ofrecer entrega confiable por mensajes y no por flujo de bytes?
   Pista: busca «SCTP message-oriented reliable transport [RFC 9260](https://www.rfc-editor.org/rfc/rfc9260)».
4. ¿Qué es un ataque de amplificación con UDP y por qué un protocolo sin conexión lo permite?
   Pista: busca «UDP amplification attack reflection».
5. ¿Qué es el *Maximum Segment Lifetime* y por qué TCP espera dos veces ese tiempo al cerrar una conexión?
   Pista: busca «maximum segment lifetime TIME-WAIT [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293)».

## Para saber más

### Para saber más

- [RFC 768: User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768) · la definición de UDP, de 1980, en tres páginas, en inglés
- [Computer Networking: A Top-Down Approach](https://gaia.cs.umass.edu/kurose_ross/index.php) · Kurose y Ross, sitio del libro con animaciones de Go-Back-N y repetición selectiva, en inglés
- [Computer Networks: A Systems Approach](https://book.systemsapproach.org/) · Peterson y Davie, libro libre en línea, en inglés
- [RFC 1071: Computing the Internet Checksum](https://www.rfc-editor.org/rfc/rfc1071) · cómo calcular la suma de verificación de Internet, en inglés
