---
titulo: "Capas, el principio de extremo a extremo y los números de una red"
curso: "Redes de computadoras"
posicion: "Capítulo 02 de 14"
url: https://aaramirez.github.io/redes-de-computadoras/02-capas-y-medidas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Capas, el principio de extremo a extremo y los números de una red

*El chat del capítulo 1 corre en tu computador y todo es instantáneo. Cuando el servidor viva a mil kilómetros, cada mensaje tendrá un precio medible: tiempo en el cable, tiempo esperando turno y a veces nada, porque se perdió. Este capítulo da el vocabulario y los números con los que se razona sobre cualquier red: por qué Internet está hecha en capas, por qué reparte los paquetes sin reservar nada y cómo se calcula cuánto tarda un paquete.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/redes-de-computadoras/02-capas-y-medidas.html.

El material de Computación está en proceso de curado: puede tener errores.

## Las capas como contrato: encapsulación y cabeceras (la explicación con analogías está en Cómo funciona un telco)

Una red es demasiado grande para que un solo diseñador la entienda completa. La respuesta de la ingeniería es dividirla en **capas** (*layers*): cada una ofrece un servicio a la de arriba, usa el servicio de la de abajo y esconde cómo lo hace. Una capa es, ante todo, un **contrato**: «tú me das esto, yo te doy aquello». Quien cambie lo de adentro sin romper el contrato no rompe nada de lo demás. Las analogías para entender las capas, con ejemplos cotidianos, están en [Capas](https://aaramirez.github.io/telco/03-capas.html) de Cómo funciona un telco; aquí se dan por vistas y se usan con números.

El modelo de referencia de cinco capas, que usan casi todos los libros de redes, es este:

| Capa | Qué entrega | Unidad de datos | Ejemplos | Capítulo |
|---|---|---|---|---|
| **Aplicación** (*application*) | Servicios al usuario | mensaje | HTTP (*Hypertext Transfer Protocol*), DNS (*Domain Name System*), el chat | 1, 11 |
| **Transporte** (*transport*) | Conversación entre procesos | segmento o datagrama | TCP (*Transmission Control Protocol*), UDP (*User Datagram Protocol*), QUIC (nombre propio, de *Quick UDP Internet Connections*) | 7 a 10 |
| **Red** (*network*) | Llevar paquetes entre equipos, de red en red | paquete | IP (*Internet Protocol*) | 4 a 6 |
| **Enlace** (*link*) | Llevar tramas al vecino | trama | Ethernet, Wi-Fi | 3 |
| **Física** (*physical*) | Poner bits en el medio | bit | fibra, cobre, radio | — |

El modelo de siete capas **OSI** (*Open Systems Interconnection*, interconexión de sistemas abiertos) que publicó la ISO (*International Organization for Standardization*, organización internacional de normalización) agrega presentación y sesión. Se usa para dar nombre a las capas, pero Internet nunca lo implementó: lo que corre son TCP/IP y sus parientes.

Cuando un programa envía datos, cada capa los envuelve con su propia **cabecera** (*header*): los datos de control que esa capa necesita para hacer su trabajo en el otro extremo. Eso se llama **encapsulación** (*encapsulation*). En el extremo receptor, cada capa lee su cabecera, la quita y entrega lo que queda a la de arriba.

> **Imagínalo así.** Piensa en una carta dentro de varios sobres. Escribes el mensaje y lo metes en un sobre con el nombre del destinatario (la cabecera del transporte: para qué proceso va). Ese sobre va dentro de otro con la dirección de la ciudad (la de red). Y ese, dentro de la bolsa del cartero del barrio, con el nombre de la siguiente estación (la de enlace). Cada quien abre solo el sobre que le corresponde.

El mensaje del chat más corto, `hola\n`, tiene 5 bytes. Esto es lo que ocurre con él en el extremo A, sin opciones y con las cabeceras mínimas:

*Diagrama: **Encapsulación de `hola\n`.** La aplicación entrega 5 bytes. TCP agrega 20 bytes de cabecera (segmento de 25), IP agrega otros 20 (paquete de 45) y Ethernet agrega 14 de cabecera, 4 de comprobación (CRC, *cyclic redundancy check*) y 1 de relleno para llegar al mínimo de 64 bytes por trama. En el cable, el preámbulo (8 bytes) y el silencio entre tramas (12) suman 84 bytes por un mensaje de 5.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/02-capas-y-medidas.html#02-diagrama-1))

Hay dos cifras que conviene memorizar. Las cabeceras mínimas de TCP e IP suman 40 bytes: si cada mensaje del chat tuviera 5 bytes, casi el 89 % de lo que viaja sería cabecera. Y una trama Ethernet con carga máxima (1.500 bytes de IP) ocupa 1.538 bytes en el cable, de los cuales 1.460 son datos de TCP: el 94,9 % es útil. Los mensajes pequeños pagan mucho más por cada byte útil que las transferencias grandes, y eso explica decisiones de diseño que verás en los capítulos 8 y 10.

Dentro de una máquina, cada capa también tiene un **servicio** que ofrece hacia arriba y un **protocolo** (*protocol*) que habla con su igual en el otro extremo. Distinguir las dos cosas evita una confusión frecuente: TCP del extremo A habla con TCP del servidor (protocolo, horizontal), y lo hace usando los servicios de IP (vertical, hacia abajo). Los *sockets* del capítulo 1 son el servicio que el transporte ofrece a la aplicación.

## El principio de extremo a extremo (Saltzer, Reed y Clark, 1984) y la cintura delgada de IP

Una pregunta de diseño recorre todo el curso: ¿qué debe hacer la red y qué debe hacer cada extremo? En 1984, Jerome Saltzer, David Reed y David Clark formularon una respuesta en el artículo *End-to-End Arguments in System Design*. El principio dice, en esencia: **una función que solo puede implementarse completa y correctamente con el conocimiento de las aplicaciones en los extremos no debe ponerse en la red**, aunque la red pueda ayudar a hacerla más eficiente.

Su ejemplo clásico es una transferencia de archivos. Cada enlace puede comprobar con un CRC que las tramas no se dañaron. Pero un bit puede corromperse dentro de la memoria de un enrutador (*router*, el equipo que reenvía paquetes entre redes), o el disco puede escribir mal el archivo: ningún enlace lo vería. La única comprobación que de verdad protege el archivo es la del extremo final, que compara el archivo recibido con el original. Si el extremo igual tiene que comprobarlo, la comprobación de cada enlace es solo una optimización (evita retransmitir cosas que ya vienen dañadas), no una garantía.

Este principio explica una decisión que parece sorprendente: **IP no promete nada**. Un paquete puede perderse, duplicarse o llegar en otro orden, y la red no se disculpa. Es el servicio de **mejor esfuerzo** (*best effort*). Lo que hay que garantizar (la entrega confirmada, el orden, el cifrado) lo hacen los extremos, con TCP, con TLS (*Transport Layer Security*) o con la propia aplicación. El chat versión 2 hará justo eso, sobre UDP.

*Diagrama: **El reloj de arena de Internet.** Arriba hay muchas aplicaciones y varios transportes; abajo hay muchas tecnologías de enlace; en el centro, una sola capa angosta, IP. A la derecha, qué se deja a los extremos según el principio de extremo a extremo y qué hace la red.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/02-capas-y-medidas.html#02-diagrama-2))

La forma de reloj de arena se llama la **cintura delgada** (*narrow waist*) de Internet. Steve Deering la describió así a finales de los años 90: todo lo que se construya arriba usa IP, y todo lo que se construya abajo ofrece IP. Por eso un chat escrito hoy funciona sobre una fibra, el Wi-Fi o una red móvil que se inventó después de escribir el chat. Y por eso nuevas tecnologías de enlace (Wi-Fi 6, 5G) llegan a todas las aplicaciones sin cambiarlas. El precio es que la cintura es difícil de mover: cambiar IP exige que cambie toda la red. La transición a IPv6 (*Internet Protocol version 6*, versión 6 del protocolo de Internet) lleva décadas y todavía no termina; la sección sobre IP del capítulo 4 y la de QUIC del capítulo 10 vuelven sobre este problema.

La cintura delgada también tiene excepciones: las cajas intermedias (*middleboxes*) como los NAT (*Network Address Translation*) y los cortafuegos (*firewalls*) violan el principio, porque miran y cambian cosas que solo debían ver los extremos. Es el tema del capítulo 12.

## Conmutación de circuitos y de paquetes: multiplexación estadística

¿Cómo se comparte una red entre muchos usuarios? Hay dos grandes formas.

En la **conmutación de circuitos** (*circuit switching*), la red **reserva** una capacidad fija para cada conversación antes de que empiece. Así funcionó el teléfono: una llamada recibía un canal de 64 kbps de extremo a extremo, y mientras durara la llamada nadie más podía usarlo, aunque los dos callaran. Es predecible, pero desperdicia.

En la **conmutación de paquetes** (*packet switching*), no se reserva nada. Cada mensaje se divide en paquetes que llevan su destino en la cabecera. Cada router los recibe completos, los guarda un momento, mira el destino y los envía al siguiente: se llama **almacenar y reenviar** (*store-and-forward*). Los paquetes de todas las conversaciones se mezclan en el mismo enlace según llegan. La idea la formularon de forma independiente Paul Baran en los Estados Unidos y Donald Davies en el Reino Unido, en los años 60, y la primera red que la usó a gran escala fue ARPANET (*Advanced Research Projects Agency Network*, red de la agencia de proyectos de investigación avanzada de los Estados Unidos), a partir de 1969.

> **Imagínalo así.** La conmutación de circuitos es un restaurante donde cada cliente reserva una mesa: si no viene, la mesa queda vacía; si llegan más clientes que mesas, se les rechaza. La conmutación de paquetes es una fila para una barra común: nadie reserva, todos esperan en una sola fila, y mientras haya lugar nadie se queda sin atender. A cambio, en hora pico se espera.

La ventaja de los paquetes viene de la **multiplexación estadística** (*statistical multiplexing*): como los usuarios no hablan todos a la vez, se puede atender a más de los que cabrían con reservas. Un ejemplo numérico. Un enlace de 1 Mbps lo comparten usuarios que, cuando están activos, envían a 100 kbps, y que están activos el 10 % del tiempo.

- Con circuitos, se reserva 100 kbps por usuario: caben **10**, aunque casi siempre estén callados.
- Con paquetes, imagina 35 usuarios. El número que está activo a la vez sigue una distribución binomial con 35 intentos y probabilidad 0,1: en promedio, 3,5. Solo si 11 o más están activos a la vez, la demanda pasa de 1 Mbps. Esa probabilidad es de **0,0004**, cuatro décimas de milésima: el enlace queda con una cola corta de paquetes esperando menos del 0,05 % del tiempo.

*Diagrama: **Reservar frente a compartir.** A la izquierda, diez canales de 100 kbps reservados: el usuario 11 es rechazado. A la derecha, 35 usuarios comparten el mismo enlace; las barras muestran la probabilidad de que haya cada número de usuarios activos a la vez. Las barras rosadas (más de 10) suman 0,04 %.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/02-capas-y-medidas.html#02-diagrama-3))

Es decir, la red de paquetes atiende a **3,5 veces más usuarios** con el mismo cable, con la condición de aceptar que a veces tendrán que esperar. Esa condición, que parecía un detalle, es la mitad de este capítulo. Internet eligió los paquetes porque sus tráficos son a ráfagas (cargar una página, enviar un mensaje, silencio, otro mensaje), justo el caso donde compartir gana.

## Las cuatro demoras: procesamiento, cola, transmisión y propagación

Cuando un paquete cruza un router, cada salto le cuesta cuatro demoras (*delays*) distintas que se suman:

1. **Procesamiento** (*processing delay*): el tiempo que el router tarda en leer la cabecera, comprobar errores y decidir la salida. En routers modernos son del orden de microsegundos.
2. **Cola** (*queueing delay*): el tiempo que el paquete espera en el búfer (*buffer*, la memoria donde esperan los paquetes) de salida a que los paquetes de adelante se terminen de enviar. Es la única que **varía de un paquete a otro**: depende de cuánto tráfico haya.
3. **Transmisión** (*transmission delay*): el tiempo que el enlace tarda en **poner todos los bits** del paquete en el cable. Si el paquete tiene $L$ bits y el enlace transmite $R$ bits por segundo, es $L/R$.
4. **Propagación** (*propagation delay*): el tiempo que un bit tarda en recorrer el enlace de punta a punta. Si el enlace mide $d$ y la señal viaja a velocidad $s$, es $d/s$. En fibra, $s$ es unos $2 \cdot 10^8$ m/s, dos tercios de la velocidad de la luz en el vacío: **5 µs por kilómetro**.

La confusión más común es mezclar la tercera con la cuarta. La transmisión depende del paquete y del ancho de banda; la propagación, solo de la distancia.

> **Imagínalo así.** Un grupo de 100 personas quiere cruzar un puente en fila, de una en una. Cuánto tarda en cruzar el último de la fila depende de dos cosas distintas. La **transmisión** es cuánto tardan las 100 personas en entrar al puente (de la velocidad del torniquete, no de la longitud del puente). La **propagación** es cuánto tarda cada una en recorrerlo (de la longitud, no del torniquete). Un torniquete más rápido no acorta el puente; un puente más corto no acelera el torniquete.

Con los números del curso, la transmisión de un paquete de 1.500 bytes tarda 1,2 ms a 10 Mbps, 120 µs a 100 Mbps y 12 µs a 1 Gbps. La propagación de 1.000 km de fibra es 5 ms, independientemente de la velocidad del enlace. Los dos números se igualan cuando 1.500 B a 100 Mbps (120 µs) tardan lo mismo que 24 km de fibra: en una red local, la transmisión domina; entre ciudades, la propagación.

*Diagrama: **Un paquete de 1.500 B de A a B, con las cuatro demoras en cada salto.** Primer enlace: 100 Mbps y 1.000 km (120 µs de transmisión y 5 ms de propagación). En el router: 20 µs de procesamiento y 2 ms de cola. Segundo enlace: 100 Mbps y 100 km (120 µs y 0,5 ms). Total: 7,76 ms. Las distancias son de ejemplo y el router es genérico. Las barras no están a escala: de hacerlo, la transmisión sería invisible.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/02-capas-y-medidas.html#02-diagrama-4))

Como el router almacena y reenvía, la transmisión se paga **una vez por cada enlace**, no una sola vez: con $N$ enlaces de la misma velocidad, el paquete tarda $N \cdot L/R$ solo en transmisión. Por eso los paquetes se mantienen pequeños: un archivo enviado como un solo paquete de 100 MB tendría que recibirse completo en cada router antes de salir.

> **Laboratorio interactivo: Un enlace entre dos nodos: cambia el ancho de banda, la distancia y el tamaño del paquete, y mira la transmisión y la propagación por separado en un diagrama espacio-tiempo**
>
> Mueve el ancho de banda, la distancia y el tamaño del paquete. El paralelogramo muestra cuándo sale cada bit (la línea verde es el último y la naranja el primero) y cuándo llega. Prueba el enlace de la casa (100 Mbps, 1.000 km: 120 µs y 5 ms), una red local de 100 m (la propagación casi no se ve) y el satélite (la propagación lo domina todo y subir el ancho de banda no ayuda).
>
> Transmisión = bits del paquete ÷ ancho de banda: el tiempo que el emisor tarda en poner todos los bits en el cable. Propagación = distancia × 5 µs por km en fibra: el tiempo que un bit tarda en recorrer el enlace. El eje del tiempo se ajusta solo al total de cada caso. Con los datos de la casa (100 Mbps, 1.000 km, 1.500 B): 120 µs de transmisión y 5 ms de propagación.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/02-capas-y-medidas.html#02-lab-1

### Práctica (en la terminal): Mide la propagación con `ping`

Vas a medir el tiempo de ida y vuelta (RTT, *round-trip time*) hacia tres destinos de distancia distinta. `ping` envía mensajes ICMP (*Internet Control Message Protocol*) de eco y mide cuánto tarda la respuesta; es inofensivo, pero algunos servidores no responden. En los comandos, cambia `sitio-de-tu-ciudad.example` por el sitio de tu propia ciudad (la web de una universidad o un periódico local). Los tres destinos son ese, `scanme.nmap.org` (un servidor en los Estados Unidos que el proyecto Nmap deja para pruebas) y un sitio de otro continente, por ejemplo `www.ufrgs.br` (Brasil).

```
# Windows (PowerShell)
ping -n 10 sitio-de-tu-ciudad.example
ping -n 10 scanme.nmap.org
ping -n 10 www.ufrgs.br

# macOS y Linux
ping -c 10 sitio-de-tu-ciudad.example
ping -c 10 scanme.nmap.org
ping -c 10 www.ufrgs.br
```

1. Corre `ping` hacia los tres destinos y anota el mínimo de cada uno.
2. Calcula a cuántos kilómetros de fibra en línea recta equivale cada mínimo: divide la mitad del RTT por 5 µs/km.
3. Compara con la distancia real en un mapa. El camino siempre es más largo que la línea recta.

**Qué observar:** la diferencia de tiempos entre un destino cercano y otro de otro continente es casi toda propagación: unos 5 ms por cada 1.000 km de fibra, el doble en la ida y vuelta (10 ms de RTT por cada 1.000 km). Si un sitio lejano responde casi tan rápido como uno cercano, no está lejos: usa una CDN (*content delivery network*, red de distribución de contenido) que lo acerca a ti. En una máquina de prueba, `scanme.nmap.org` respondió en unos 125 ms y el de Brasil en unos 244 ms, mientras que varias universidades de otros continentes respondieron todas en unos 80 ms, señal de CDN.

### Práctica (en la terminal): Mide el RTT del chat en tu propio equipo

Vas a medir cuánto tarda un mensaje del chat versión 1 en ir al servidor y volver, sin red de por medio. Necesitas el servidor del capítulo 1 corriendo (`chat_v1_servidor.py`) y este script, `rtt_chat.py`, en la misma carpeta:

```
"""Mide el tiempo de ida y vuelta de un mensaje del chat v1 (el servidor debe estar corriendo)."""
import socket
import statistics
import time

conexion = socket.create_connection(("127.0.0.1", 5050))
entrada = conexion.makefile("rb")
tiempos = []
for i in range(200):
    t0 = time.perf_counter()
    conexion.sendall(f"mensaje {i}\n".encode())
    entrada.readline()                       # el servidor reenvía la línea al remitente también
    tiempos.append((time.perf_counter() - t0) * 1000)
conexion.close()
tiempos.sort()
print(f"mínimo {tiempos[0]:.3f} ms · mediana {statistics.median(tiempos):.3f} ms · "
      f"máximo {tiempos[-1]:.3f} ms")
```

```
# Windows (PowerShell)
python rtt_chat.py

# macOS y Linux
python3 rtt_chat.py
```

1. Corre el servidor en una terminal y el script en otra.
2. Repite varias veces y anota mínimo, mediana y máximo.
3. Compara con el RTT de 20 ms del enlace de la casa hacia el servidor del chat en la nube.

**Qué observar:** en el mismo equipo el RTT es de decenas de microsegundos: no hay propagación (0 km), ni transmisión por el cable, y solo cuesta el trabajo del sistema operativo. El máximo suele ser mucho mayor que la mediana: una sola vez el planificador o la recolección de memoria demoró unos instantes al paquete. Si el servidor viviera a 1.000 km, esos 5 ms de propagación serían cien veces más que todo lo que mediste, y ninguna optimización del programa los reduciría.

## Rendimiento, cuello de botella y el producto ancho de banda por retardo

El **rendimiento** (*throughput*) es cuántos bits por segundo llegan realmente entre dos extremos. No es lo mismo que el ancho de banda de un enlace (la velocidad máxima con la que se ponen bits en el cable). En un camino de varios enlaces, el rendimiento nunca supera al del más lento, el **cuello de botella** (*bottleneck*): los demás esperan o descartan. Si la casa tiene 100 Mbps de fibra y el servidor de la nube 10 Gbps, el cuello de botella es el acceso del extremo A, aunque haya 10.000 km de fibra de por medio.

Hay otro límite menos visible. Un emisor que envía y espera una confirmación no puede mantener el enlace lleno si la confirmación tarda en volver. El volumen que cabe en el enlace en un momento dado es el **producto ancho de banda por retardo** (*bandwidth-delay product*, BDP): el ancho de banda multiplicado por el RTT.

$$
\text{BDP} = R \cdot \text{RTT}
$$

Es el volumen de un tubo: el ancho de banda es la sección, el RTT es el largo. Para llenar el enlace, el emisor debe tener ese volumen **enviado y sin confirmar**.

*Diagrama: **El tubo.** Un enlace de 100 Mbps con un RTT de 20 ms (la casa hasta el servidor del chat) contiene 2 millones de bits: 250 kB, unos 167 paquetes de 1.500 B. A la derecha, tres enlaces y su producto: 250 kB, 12,5 MB (1 Gbps con 100 ms) y 750 kB (el satélite).* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/02-capas-y-medidas.html#02-diagrama-6))

Los números tienen consecuencias directas. Un emisor con una ventana de 64 kB (el máximo clásico de TCP, antes de que se ampliara) en un enlace de 100 Mbps y 20 ms de RTT envía como mucho 64 kB cada 20 ms: 25,6 Mbps, apenas la cuarta parte del enlace. Para usar los 100 Mbps necesita 250 kB. Y en un enlace de 1 Gbps con 100 ms de RTT hay que tener 12,5 MB en vuelo. De ahí vienen las ventanas grandes de TCP (capítulo 8) y los algoritmos de congestión (capítulo 9): cuánto enviar antes de recibir la primera confirmación es casi la pregunta central del transporte.

## Colas: la intensidad de tráfico, la ley de Little y por qué el retardo explota cerca del 100 %

De las cuatro demoras, la de cola es la única que depende del tráfico, y la que más sorprende. Para estudiarla se usan las matemáticas de la **teoría de colas** (*queueing theory*). El modelo más sencillo es la cola **M/M/1**: llegadas aleatorias (la primera M, de *Markov*, significa que los tiempos entre llegadas son exponenciales), un tiempo de servicio también aleatorio exponencial y un solo servidor, el enlace. Se define:

- $\lambda$: la tasa de llegada, en paquetes por segundo.
- $\mu$: la tasa de servicio, los paquetes por segundo que el enlace puede enviar. Un enlace de 12 Mbps con paquetes de 1.500 B tiene $\mu = 1.000$ paquetes/s.
- $\rho = \lambda/\mu$: la **intensidad de tráfico** (*traffic intensity*) o carga, la fracción de la capacidad que se usa.

Si $\rho < 1$, la cola es estable y el retardo medio de un paquete (esperando más enviándose) es

$$
W = \frac{1}{\mu - \lambda}
$$

Con $\mu = 1.000$ paquetes/s, ocurre esto:

| Carga | Retardo medio | Paquetes en el sistema |
|---|---|---|
| 10 % | 1,1 ms | 0,1 |
| 50 % | 2 ms | 1 |
| 80 % | 5 ms | 4 |
| 90 % | 10 ms | 9 |
| 95 % | 20 ms | 19 |
| 99 % | 100 ms | 99 |

Esa tabla es la curva de la figura. Hasta el 50 % de carga el retardo apenas se nota. Entre el 90 % y el 99 %, se multiplica por diez. **Cada punto de carga extra cuesta más que el anterior.**

*Diagrama: **El codo de la cola.** El retardo medio de una cola M/M/1 con $\mu = 1.000$ paquetes por segundo, según la carga. Los seis puntos son los de la tabla. La curva sigue 1/(μ − λ): crece sin límite cuando λ se acerca a μ.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/02-capas-y-medidas.html#02-diagrama-5))

La intuición es esta. Cuando la carga es baja, casi siempre que llega un paquete el enlace está libre. Cuando la carga es alta, casi siempre hay alguien adelante, y además esos que están adelante llegaron en ráfagas, así que una pequeña racha de llegadas deja una cola que el enlace tarda en vaciar, porque trabaja casi a su límite. Una cola solo se vacía a la velocidad de la diferencia $\mu - \lambda$, que es pequeña.

La relación entre el número de paquetes en el sistema y el retardo se llama la **ley de Little** (*Little's law*, John Little, 1961):

$$
L = \lambda W
$$

El número medio de paquetes en el sistema es la tasa de llegadas por el tiempo medio que cada uno pasa dentro. Vale para casi cualquier sistema estable, no solo para M/M/1: lo mismo se aplica a las personas en una tienda o a las peticiones de un servidor. Con una carga de 90 %, $\lambda = 900$ y $W = 10$ ms: $L = 9$ paquetes. La tabla de arriba la cumple en cada fila.

Dos advertencias. Primero, M/M/1 es un modelo: el tráfico real llega en ráfagas más fuertes que las exponenciales, y las colas reales empeoran antes del 90 %. Segundo, el retardo explota aunque la cola no esté llena: los operadores dimensionan los enlaces para que la carga habitual quede muy lejos del 100 %, y la calidad de servicio (en [Calidad de servicio](https://aaramirez.github.io/telco/26-calidad-de-servicio.html) de Cómo funciona un telco) decide cuáles paquetes esperan menos cuando aun así se llena.

> **Laboratorio interactivo: Una cola con llegadas al azar: sube la carga de 10 % a 99 % y mira la curva del retardo medio**
>
> Mueve la carga entre 1 % y 99 %. El punto rosa es el retardo teórico 1/(μ − λ) y el punto verde, el promedio que mide una simulación con llegadas al azar de 200.000 paquetes. Abajo, el retardo de los primeros 100 paquetes: en cargas altas se ven ráfagas de paquetes que esperan mucho seguidos. Con 99 % cambia la semilla varias veces: la simulación se aleja de la teoría porque la cola tarda mucho en promediar.
>
> Una cola M/M/1: los paquetes llegan al azar con tasa λ y el enlace los atiende a μ = 1.000 paquetes por segundo (1 ms por paquete en promedio). El retardo medio teórico, esperando más servicio, es 1/(μ − λ): 1,1 ms al 10 %, 2 ms al 50 %, 5 ms al 80 %, 10 ms al 90 %, 20 ms al 95 % y 100 ms al 99 %. El punto verde es el promedio medido en una simulación de 200.000 paquetes con la semilla elegida; cerca del 100 % varía mucho de una semilla a otra. Abajo, el retardo de los primeros 100 paquetes muestra las ráfagas.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/02-capas-y-medidas.html#02-lab-2

## Pérdida: búferes llenos y bits dañados

Un paquete puede no llegar por dos causas muy distintas.

**El búfer se llenó.** Los routers tienen memoria limitada para sus colas. Si llegan paquetes más rápido de lo que salen y el búfer ya está lleno, el router descarta el que llega (la política más simple, *drop-tail*). Es la causa de casi toda la pérdida en Internet, y es una consecuencia directa de la sección anterior: cerca del 100 % de carga, la cola crece y finalmente desborda. Aquí la pérdida es una **señal**: nada está roto, solo hay más tráfico del que cabe. TCP la usa justamente así para saber que debe reducir su ritmo (capítulo 9).

**Los bits se dañaron.** El ruido en el medio puede cambiar bits de una trama. Los enlaces de fibra son muy limpios (tasas de error de bits del orden de $10^{-12}$), mientras que los de radio, como el Wi-Fi, son mucho peores y por eso retransmiten tramas en el propio enlace. Con una tasa de error de bit $10^{-9}$, un paquete de 1.500 B (12.000 bits) se daña con probabilidad aproximada de $1{,}2 \cdot 10^{-5}$. El receptor lo detecta con una suma de verificación o un CRC, y simplemente **descarta la trama**: para la capa de arriba, un paquete dañado y un paquete perdido son lo mismo. Los códigos que detectan errores están en el capítulo 3 y su matemática en [Teoría de la información](https://aaramirez.github.io/teoria-de-la-informacion/temario.html).

La tasa de pérdida $p$ importa mucho a quien envía con TCP. Con la fórmula de Mathis (capítulo 9), con paquetes de 1.460 B y $p = 10^{-4}$, un TCP Reno (una variante clásica de TCP, que se estudia en el capítulo 9) rinde unos 71,5 Mbps si el RTT es 20 ms y solo 14,3 Mbps si es 100 ms. Una pérdida de 1 de cada 10.000 paquetes parece un detalle, y recorta el rendimiento a una fracción del ancho de banda.

> **Un caso real.** Un operador de fibra al hogar (FTTH, *fiber to the home*) de la región recibió quejas de clientes de que «Internet va lento por las noches» aunque los enlaces del operador mostraban uso de apenas el 60 % de su capacidad en los gráficos de cinco minutos. Al mirar con una resolución mucho más fina, se vio que el tráfico llegaba en ráfagas de unos milisegundos que llenaban el búfer del enlace por instantes y descartaban paquetes: el promedio escondía los picos. La solución no fue contratar más capacidad de golpe, sino medir con otra resolución, ajustar los búferes y, después, ampliar el enlace que sí lo necesitaba. La lección del capítulo: un promedio de carga bajo no garantiza una cola vacía.

> **En la práctica.** **Mide el retardo, no solo el uso.** Un gráfico de utilización promedio no dice si los usuarios sufren: lo que ven es el retardo de cola y la pérdida. Si puedes elegir, vigila los percentiles altos del RTT (el 95 o el 99) y no solo el promedio, porque una cola llena afecta a unos paquetes mucho más que a otros. Y recuerda la forma de la curva: el último 10 % de capacidad no se puede usar sin pagar un retardo enorme.

## La idea clave

El retardo de un paquete es la suma de cuatro demoras (procesamiento, cola, transmisión y propagación), y la de cola crece sin límite cuando la carga se acerca a la capacidad. Las capas son contratos que permiten cambiar una pieza sin romper las demás; el principio de extremo a extremo manda dejar en los extremos lo que solo ellos pueden garantizar, y por eso IP promete tan poco. Compartir paquetes en vez de reservar circuitos atiende a más usuarios a cambio de colas, y el producto ancho de banda por retardo dice cuánto hay que tener enviado sin confirmar para llenar un enlace.

## Pruébate

### Pruébate

- **Un paquete de 1.500 B cruza un enlace de 100 Mbps y 1.000 km. ¿Cuánto vale cada demora de transmisión y propagación?**
  Respuesta: La transmisión es 1.500 × 8 / 100·10⁶ = 120 µs y la propagación es 1.000 × 5 µs = 5 ms. La propagación es unas 42 veces mayor: subir el ancho de banda a 1 Gbps solo bajaría la transmisión a 12 µs.
- **¿Cuántos bytes hay que tener en vuelo para llenar un enlace de 100 Mbps con RTT de 20 ms?**
  Respuesta: 100 Mbps × 20 ms = 2.000.000 bits = 250 kB, unos 167 paquetes de 1.500 B.
- **¿Cuál es el retardo medio de una cola M/M/1 con μ = 1.000 paquetes/s al 90 % de carga, y cuántos paquetes hay en el sistema?**
  Respuesta: W = 1/(1.000 − 900) = 10 ms, y por la ley de Little L = 900 × 0,01 = 9 paquetes.
- **¿Por qué pasar de 90 % a 99 % de carga multiplica por diez el retardo medio, si la carga solo sube nueve puntos?**
  Respuesta: Porque W = 1/(μ − λ) depende de la capacidad que sobra, no de la que se usa: con μ = 1.000, sobran 100 paquetes/s al 90 % y solo 10 al 99 %. El retardo pasa de 10 ms a 100 ms.
- **¿Por qué IP no confirma la entrega si eso sería útil para casi todas las aplicaciones?**
  Respuesta: Por el principio de extremo a extremo: la confirmación que de verdad importa es la del extremo, que la aplicación o el transporte ya tienen que hacer. Si IP la hiciera, la red sería más cara y compleja sin evitar el trabajo de los extremos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre el rendimiento (*throughput*) de una conexión y su *goodput*?
   Pista: busca «throughput vs goodput».
2. ¿Qué es la teoría de colas de Erlang y por qué se inventó para el teléfono?
   Pista: busca «Erlang B formula telephone blocking probability».
3. ¿Qué es el *jitter* y por qué importa más que el promedio en una llamada de voz?
   Pista: busca «jitter packet delay variation».
4. ¿Qué es un percentil (el p95 o el p99) y por qué describe el RTT mejor que el promedio?
   Pista: busca «percentile latency p99 vs average».
5. ¿Por qué la señal viaja en fibra a dos tercios de la velocidad de la luz en el vacío?
   Pista: busca «refractive index optical fiber speed of light».

## Para saber más

### Para saber más

- [End-to-End Arguments in System Design](https://web.mit.edu/Saltzer/www/publications/endtoend/endtoend.pdf) · el artículo original de Saltzer, Reed y Clark (1984), en inglés
- [Computer Networks: A Systems Approach](https://book.systemsapproach.org/) · el libro de Peterson y Davie, abierto, con la teoría de capas y el rendimiento, en inglés
- [Kurose y Ross, material del libro](https://gaia.cs.umass.edu/kurose_ross/index.php) · presentaciones y applets del libro de referencia, en inglés
- [Ley de Little](https://en.wikipedia.org/wiki/Little%27s_law) · la demostración y sus usos, en inglés
