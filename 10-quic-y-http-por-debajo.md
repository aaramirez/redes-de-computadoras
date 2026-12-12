---
titulo: "QUIC y HTTP por debajo: del bloqueo en la cabeza de la fila al transporte cifrado"
curso: "Redes de computadoras"
posicion: "Capítulo 10 de 14"
url: https://aaramirez.github.io/redes-de-computadoras/10-quic-y-http-por-debajo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# QUIC y HTTP por debajo: del bloqueo en la cabeza de la fila al transporte cifrado

*Una página web son decenas de recursos, y cada recurso es una solicitud que viaja por una conexión. Cómo se reparten esas solicitudes entre las conexiones, y qué hace el transporte cuando se pierde un paquete, explica por qué HTTP pasó por tres versiones y por qué la tercera abandonó TCP. Este capítulo mira HTTP desde abajo: el saludo, los flujos, la pérdida y la cifra de viajes de ida y vuelta que separa a TCP más TLS de QUIC.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/redes-de-computadoras/10-quic-y-http-por-debajo.html.

El material de Computación está en proceso de curado: puede tener errores.

## HTTP visto desde el transporte: conexiones, persistencia y *pipelining* (los métodos, las cabeceras y la caché están en Backend y APIs)

Del protocolo HTTP (*Hypertext Transfer Protocol*) interesa aquí una sola cosa: **cuántas conexiones usa y qué le pide a cada una**. Los métodos, los códigos de estado, las cabeceras y la caché están en [Backend y APIs](https://aaramirez.github.io/backend/temario.html). Para el transporte, HTTP es un cliente que envía solicitudes pequeñas y recibe respuestas de tamaños muy distintos, casi siempre sobre una conexión TCP (*Transmission Control Protocol*) del capítulo 8, cifrada con TLS (*Transport Layer Security*).

> **Imagínalo así.** Piensa en una ventanilla de una sola caja registradora. Con HTTP/1.0 cada cliente entra, paga, y sale; para el siguiente producto vuelve a hacer la fila desde la puerta. Con la **conexión persistente** el cliente se queda frente a la caja y pide un producto tras otro. Con el *pipelining* pide tres productos seguidos sin esperar, pero la caja debe entregarlos en el orden pedido: si el primero es lento, los otros dos esperan aunque ya estén listos. Los navegadores resolvieron esto abriendo varias cajas a la vez.

La historia cabe en cuatro líneas:

- **HTTP/1.0** (1996): una conexión TCP por recurso. Cada una paga el saludo de tres vías y el arranque lento del capítulo 9, que empieza con una ventana pequeña.
- **HTTP/1.1** (1997; hoy [RFC 9112](https://www.rfc-editor.org/rfc/rfc9112)): la conexión es **persistente** por defecto, y se reutiliza para la solicitud siguiente. La respuesta de una solicitud debe terminar antes de que empiece la de la siguiente.
- ***Pipelining*** (también en HTTP/1.1): el cliente envía varias solicitudes sin esperar las respuestas, pero estas deben volver **en el mismo orden**. Si la primera respuesta es lenta, bloquea a las demás: es el **bloqueo en la cabeza de la fila** (*head-of-line blocking*, HOL) a nivel de HTTP. Muchos intermediarios lo manejaban mal, y los navegadores lo apagaron.
- **Seis conexiones por origen**: la solución práctica fue abrir varias conexiones TCP al mismo servidor (los navegadores usan unas seis). Eso reparte el bloqueo, pero cada conexión tiene su propio arranque lento y su propio saludo, y un cliente con seis conexiones se lleva seis veces su parte justa de un cuello de botella, como se vio al final del capítulo 9.

Todo esto cuesta **viajes de ida y vuelta** (*round-trip times*, RTT) antes de ver el primer byte de una respuesta. Con TLS 1.2 son cuatro: uno del saludo de TCP, dos del saludo de TLS y uno de la solicitud. TLS 1.3 ([RFC 8446](https://www.rfc-editor.org/rfc/rfc8446), [2018](https://www.rfc-editor.org/rfc/rfc2018)) baja el saludo de TLS a uno, y quedan tres. Más abajo se comparan con los de QUIC, y el laboratorio de la sección 3 hace la cuenta con tu RTT.

## HTTP/2: muchos flujos en una conexión y el bloqueo en la cabeza de la fila de TCP

HTTP/2 ([RFC 7540](https://www.rfc-editor.org/rfc/rfc7540) en 2015; hoy [RFC 9113](https://www.rfc-editor.org/rfc/rfc9113)) cambió el formato del mensaje, no su significado. En lugar de texto, envía **tramas binarias** (*frames*), cada una marcada con un identificador de **flujo** (*stream*). Con eso, una sola conexión TCP lleva muchas solicitudes a la vez, **intercaladas**: la imagen grande y la hoja de estilos avanzan juntas, y una respuesta lenta no detiene a las demás. Además comprime las cabeceras con HPACK ([RFC 7541](https://www.rfc-editor.org/rfc/rfc7541)), porque en HTTP/1.1 se repetían enteras en cada solicitud.

HTTP/2 resolvió el bloqueo **dentro de HTTP**, pero lo dejó intacto **debajo**. TCP no sabe nada de los flujos: para él hay un único flujo de bytes en orden, y la regla del capítulo 8 es que la aplicación solo recibe bytes en orden. Si se pierde un segmento, **todos** los segmentos que llegaron después esperan en el búfer del receptor hasta que llegue la retransmisión, aunque pertenezcan a otros flujos.

*Diagrama: **La misma pérdida en tres protocolos.** Tres recursos (A, B y C) de 5 paquetes cada uno viajan por una conexión con RTT de 20 ms y un paquete por milisegundo. Se pierde el paquete A2. Cada cuadro es un paquete entregado a la aplicación y el recuadro punteado, el tiempo que esperó en el búfer. Con HTTP/1.1 los recursos van uno tras otro y el bloqueo alcanza a todo lo que viene detrás: terminan a los 31 ms. Con HTTP/2 sobre TCP, aunque los paquetes de B y de C ya habían llegado, esperan al retransmitido de A: los tres terminan a los 33 ms. Con HTTP/3 sobre QUIC, solo A espera (33 ms); B y C terminan a los 23 y 24 ms, como si no hubiera pérdida.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/10-quic-y-http-por-debajo.html#10-diagrama-2))

El diagrama es el modelo del laboratorio, no una medición: un paquete por ranura, detección de la pérdida un RTT después, retransmisión sin pérdidas nuevas. Sirve para ver la forma del problema. En un enlace real el efecto crece con la pérdida y con el RTT, y con una pérdida alta una sola conexión TCP puede rendir peor que las seis de HTTP/1.1, porque con seis conexiones una pérdida detiene solo a una sexta parte del tráfico.

> **Laboratorio interactivo: Tres recursos por la misma conexión con una pérdida: compara HTTP/1.1, HTTP/2 sobre TCP y HTTP/3 sobre QUIC en una línea de tiempo**
>
> Elige qué paquete se pierde y mira las tres líneas de tiempo a la vez. Con la pérdida en A2 (el valor por defecto), HTTP/2 termina todo a los 33 ms y HTTP/3 solo detiene a A. Con la pérdida en C5 (el último paquete que se envía) QUIC no gana nada, porque no hay nadie detrás a quien bloquear. Sube el RTT a 100 ms y mira cómo crece el costo de cada pérdida.
>
> Tres recursos (A, B y C) de 5 paquetes se mandan por una sola conexión. HTTP/1.1 los manda uno tras otro; HTTP/2 y HTTP/3 los intercalan (A1 B1 C1 A2 ...). Un paquete sale cada ranura y tarda RTT/2 en llegar. Un paquete perdido se detecta un RTT después y llega retransmitido RTT más tarde. TCP entrega los bytes en orden de toda la conexión; QUIC entrega en orden dentro de cada flujo. El recuadro punteado es la espera en el búfer del receptor. Con los valores por defecto, HTTP/2 termina A, B y C a los 33 ms y HTTP/3 a los 33, 23 y 24 ms. Con la pérdida en C5, el último paquete que se envía, nadie espera detrás de él y HTTP/2 y HTTP/3 empatan.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/10-quic-y-http-por-debajo.html#10-lab-1

## QUIC: flujos independientes, conexión en 1-RTT y 0-RTT, migración de conexión

**QUIC** (nombre heredado de *Quick UDP Internet Connections*, aunque el RFC dice que ya no es una sigla) nació en Google en 2012 y se estandarizó en la IETF (*Internet Engineering Task Force*) como [RFC 9000](https://www.rfc-editor.org/rfc/rfc9000) en 2021. No es «HTTP sobre UDP»: es un **transporte completo** que hace lo de TCP (confiabilidad, control de flujo, control de congestión) más lo de TLS, y expone **flujos independientes** a la aplicación. Se monta sobre UDP (*User Datagram Protocol*), del capítulo 7, porque UDP es la única base que atraviesa el Internet de hoy sin pedirle permiso a nadie, como se explica en la sección 5.

### Flujos independientes

Un **flujo** (*stream*) de QUIC es una secuencia de bytes en orden, como una conexión TCP en miniatura, pero cientos pueden vivir dentro de una **conexión** QUIC. Cada flujo tiene su propio control de flujo y su propia numeración de bytes. Un paquete QUIC lleva **tramas** (*frames*) de uno o varios flujos, y lo que se pierde es un paquete, no un flujo: el receptor sabe qué tramas contenía y solo bloquea los flujos afectados. Eso es lo que muestra la tercera fila del diagrama anterior.

Otras diferencias con TCP que importan para la medición:

- **Los números de paquete no se repiten.** En TCP, una retransmisión lleva el mismo número de secuencia que el original, y al llegar el acuse no se sabe a cuál de los dos corresponde (la ambigüedad de las muestras de RTT del capítulo 8). En QUIC, cada paquete tiene un número nuevo, aunque lleve los mismos datos, y el RTT se mide sin ambigüedad.
- **Los acuses llevan rangos** de paquetes recibidos, como el SACK (*selective acknowledgment*) de TCP pero siempre activado, y reportan el retardo entre la llegada y el acuse.
- **El saludo y el cifrado forman una sola cosa.** No hay un saludo de transporte y luego otro de seguridad.

*Diagrama: **Un paquete QUIC dentro de un datagrama UDP.** Las cabeceras de IP (*Internet Protocol*) y de UDP y la primera parte de la cabecera de QUIC (parte de las banderas y el identificador de conexión de destino) están en claro, y los routers pueden leerlas. El número de paquete va protegido y la carga útil, cifrada y autenticada. Dentro de la carga viajan tramas: STREAM (datos de un flujo), ACK (rangos recibidos), CRYPTO (mensajes del saludo TLS), MAX_STREAM_DATA (crédito de flujo) y PATH_CHALLENGE (validación de ruta).* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/10-quic-y-http-por-debajo.html#10-diagrama-6))

### Conexión en 1-RTT y 0-RTT

El cliente envía un paquete *Initial* con el `ClientHello` de TLS 1.3 y su parte de la clave. El servidor responde con su `ServerHello`, su certificado y su `Finished`, y ya tiene las claves de la sesión. En el segundo vuelo el cliente termina el saludo y **envía la primera solicitud**, ya protegida con las claves definitivas. La respuesta llega al cabo de dos RTT: uno del saludo y otro de la solicitud. TCP con TLS 1.3 gasta tres porque separa el saludo de TCP del de TLS.

Si el cliente ya habló con ese servidor, puede guardar un **ticket de sesión** y enviar con el primer paquete la solicitud, cifrada con una clave derivada de él. Es el **0-RTT** (*zero round-trip time resumption*): la respuesta llega en un solo RTT, lo mínimo posible para cualquier protocolo, porque la solicitud sale en el primer vuelo. Tiene un precio: un atacante en el camino puede **repetir** el primer vuelo y el servidor lo ejecutaría dos veces. Por eso solo debe usarse con solicitudes que se pueden repetir sin daño (una consulta, no un pago).

*Diagrama: **El saludo de QUIC.** A la izquierda, la primera visita: el *Initial* con el ClientHello (①), la respuesta del servidor con *Initial* y *Handshake* (②), el *Finished* del cliente (③) junto con la solicitud ya cifrada con las claves definitivas (④), y la respuesta con el primer byte (⑤). A la derecha, la visita repetida: la solicitud sale en el primer vuelo (①) y la respuesta ya viene en el segundo mensaje (②). Con RTT 20 ms: 40 ms y 20 ms hasta el primer byte, sin contar el DNS (*Domain Name System*, el capítulo 11).* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/10-quic-y-http-por-debajo.html#10-diagrama-3))

La cuenta completa, con el mismo RTT de 20 ms de la casa a la nube del curso y sin contar el DNS, es:

| Pila | Viajes | Primer byte |
|---|---|---|
| TCP + TLS 1.2 | 4 RTT (1 de TCP, 2 de TLS, 1 de solicitud) | 80 ms |
| TCP + TLS 1.3 | 3 RTT (1 + 1 + 1) | 60 ms |
| QUIC | 2 RTT (1 de saludo, 1 de solicitud) | 40 ms |
| QUIC con 0-RTT | 1 RTT | 20 ms |

*Diagrama: **Viajes de ida y vuelta hasta el primer byte.** Cada bloque es un RTT de 20 ms. TCP con TLS 1.2 apila saludo de TCP (1), saludo de TLS (2) y solicitud (1). TLS 1.3 quita un viaje. QUIC unifica el saludo y deja dos. El 0-RTT deja uno, si el cliente ya había hablado con el servidor.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/10-quic-y-http-por-debajo.html#10-diagrama-4))

> **Laboratorio interactivo: Cuenta los viajes de ida y vuelta hasta el primer byte con TCP+TLS 1.2, TCP+TLS 1.3, QUIC y QUIC 0-RTT, y cambia el RTT**
>
> Mueve el RTT del deslizador entre 2 ms (misma ciudad), 20 ms (de la casa a la nube del curso) y 150 ms (otro continente) y mira cuánto se ahorra en cada caso. Agrega un tiempo de consulta DNS y comprueba que se suma por igual a las cuatro pilas.
>
> Cada bloque es un viaje de ida y vuelta (RTT). TCP + TLS 1.2: saludo TCP 1, saludo TLS 2, solicitud 1 (4 RTT). TCP + TLS 1.3: 1 + 1 + 1 (3 RTT). QUIC: un saludo que ya incluye el cifrado, y la solicitud (2 RTT). QUIC 0-RTT: la solicitud viaja en el primer vuelo (1 RTT), solo si el cliente habló antes con el servidor. Con RTT 20 ms y sin DNS: 80, 60, 40 y 20 ms. El deslizador del DNS suma el tiempo de la consulta al resolvedor del operador, igual para los cuatro, y no es parte de la cuenta del capítulo.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/10-quic-y-http-por-debajo.html#10-lab-2

### Migración de conexión

Una conexión TCP se identifica por la **pareja de direcciones**: IP y puerto de cada lado, como en el capítulo 1. Cuando el teléfono pasa del Wi-Fi de la casa a la red móvil, su dirección cambia y la conexión **muere**: hay que abrir otra, con su saludo, su arranque lento y el estado de la aplicación perdido. QUIC identifica la conversación con un **identificador de conexión** (*connection ID*) elegido por cada lado, que viaja en la cabecera. Si los paquetes llegan desde una dirección nueva con el mismo identificador, el servidor los reconoce como la misma conexión. Antes de enviar mucho a la dirección nueva, la **valida**: envía una trama `PATH_CHALLENGE` con 8 bytes al azar, y el cliente debe devolverlos en `PATH_RESPONSE`. Sin esa prueba, un atacante podría hacerse pasar por el cliente y dirigir el tráfico hacia una víctima.

*Diagrama: **Migración de conexión.** El extremo B, el teléfono, habla con el servidor desde la red móvil: por dentro tiene 10.20.5.9 y hacia afuera sale como 192.0.2.201, puerto 61844 (①). Al cambiar de antena, el NAT (*network address translation*, traducción de direcciones, el capítulo 12) de la red móvil le asigna otro puerto de salida, y el servidor recibe un paquete con el mismo identificador de conexión desde un origen nuevo (②); el cambio de Wi-Fi a red móvil sería igual, con otra dirección. El servidor valida la ruta nueva con `PATH_CHALLENGE` (③), el teléfono contesta con `PATH_RESPONSE` (④) y la conversación continúa (⑤) sin repetir el saludo ni perder los flujos.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/10-quic-y-http-por-debajo.html#10-diagrama-5))

## TLS 1.3 dentro de QUIC (cómo funciona el saludo y su criptografía está en Criptografía)

QUIC no «usa TLS por encima» como lo hace HTTP/2: **incorpora** el saludo de TLS 1.3 ([RFC 9001](https://www.rfc-editor.org/rfc/rfc9001)). Los mensajes del saludo no viajan en registros TLS sino dentro de tramas `CRYPTO` de paquetes QUIC, y TLS entrega a QUIC las claves que va derivando. QUIC las usa con un cifrado autenticado con datos asociados (AEAD, *authenticated encryption with associated data*), como AES-GCM (*Advanced Encryption Standard* en modo *Galois/Counter*) o ChaCha20-Poly1305 (el cifrador ChaCha20 más el autenticador Poly1305), para proteger cada paquete. Cómo funciona el saludo, el intercambio de claves y los certificados está en [Criptografía](https://aaramirez.github.io/criptografia/temario.html).

Lo que interesa del lado del transporte son tres hechos:

1. **Hay claves por etapas.** Los paquetes *Initial* se protegen con claves derivadas de un valor que el cliente envía en claro (el identificador de conexión de destino), así que cualquiera que vea el primer paquete puede descifrarlo: es ofuscación, no secreto. Los paquetes *Handshake* y los de datos (*1-RTT*) usan claves que solo conocen los dos extremos.
2. **La cabecera también se protege.** El número de paquete y algunas banderas se enmascaran, de modo que un intermediario no puede ni contar paquetes con precisión ni seguir una conexión por su numeración.
3. **El protocolo de aplicación se negocia en el saludo**, con ALPN (*Application-Layer Protocol Negotiation*): el cliente dice `h3` si quiere HTTP/3 y el servidor lo acepta o no. El chat de este capítulo usa su propio valor, `chat`.

El resultado es que casi nada de lo que un router del camino mira en TCP, como los números de secuencia, las ventanas o las banderas `SYN` y `FIN`, es visible en QUIC. Eso es deliberado, y es el tema de la sección siguiente.

## Por qué sobre UDP: la osificación de Internet y los *middleboxes*

Si QUIC es un transporte nuevo, ¿por qué no un número de protocolo IP nuevo, junto a TCP y UDP? Porque Internet **no deja pasar** un protocolo desconocido. Entre el extremo A y el servidor hay NAT (el capítulo 12), cortafuegos, balanceadores y «optimizadores» que miran y a veces reescriben cabeceras de TCP. Cada uno de esos *middleboxes* asume que TCP es como era cuando se programó. Esto se llama **osificación** (*ossification*): lo que está visible a la red deja de poder cambiar.

Los ejemplos son conocidos. Las extensiones de TCP que se propusieron después de los años noventa, como TCP Fast Open (que enviaba datos en el SYN, un 0-RTT para TCP) o el uso de ECN (*explicit congestion notification*, una señal de congestión sin pérdida), fallaron durante años en una fracción de los caminos porque algún intermediario descartaba o alteraba los paquetes con opciones que no esperaba. Lo mismo ocurre con un protocolo de transporte nuevo: un NAT no sabe traducir los puertos de un protocolo que no conoce. Cambiar TCP exigiría tocar el núcleo de cada sistema operativo y cada middlebox; el [RFC 9170](https://www.rfc-editor.org/rfc/rfc9170) de la IETF analiza este problema con detalle.

QUIC aplicó dos ideas contra la osificación:

- **Ir sobre UDP**, que casi todos los NAT y cortafuegos dejan pasar, al menos hacia el puerto 443.
- **Cifrar casi todo**, para que la red no tenga nada que mirar y por tanto nada que romper. Lo único visible es lo mínimo para entregar el paquete: las direcciones, el puerto, el identificador de destino y un bit de «giro» (*spin bit*) con el que un operador puede estimar el RTT sin ver nada más.

Tiene un costo y hay que decirlo con honestidad: algunas redes de empresa y países bloquean o limitan el UDP del puerto 443, así que el cliente debe poder **volver a TCP**, y lo hace (se verá en la práctica). Los operadores pierden visibilidad (ya no pueden medir con precisión la pérdida de un flujo ni optimizarlo en el camino), y mover un flujo de TCP a QUIC consume más procesador, porque TCP cuenta con décadas de ayuda del hardware de la tarjeta de red (por ejemplo, la segmentación por hardware, o TSO, *TCP segmentation offload*), y QUIC la va ganando con técnicas como la segmentación UDP (GSO, *generic segmentation offload*).

> **Un caso real.** Un operador FTTH (*fiber to the home*, fibra hasta el hogar) de la región recibía quejas de videollamadas que se cortaban «al salir de casa»: el cliente pasaba del Wi-Fi a los datos móviles y la sesión se reiniciaba. Con TCP, la dirección cambiaba y la aplicación debía reconectarse y reenviar su estado. Las aplicaciones que habían migrado a QUIC continuaban la sesión con un corte de unas décimas de segundo. La lección para el equipo de red fue otra: el tráfico UDP/443 ya no se podía clasificar con las reglas que miraban banderas de TCP, y las alertas de «conexiones reiniciadas» perdieron sentido; había que medir con la latencia y la pérdida que reportan las propias aplicaciones.

## HTTP/3 y el control de congestión en el espacio de usuario

**HTTP/3** ([RFC 9114](https://www.rfc-editor.org/rfc/rfc9114), [2022](https://www.rfc-editor.org/rfc/rfc2022)) es HTTP/2 puesto sobre QUIC: la misma idea de solicitudes y respuestas, con la multiplexación ya resuelta por el transporte. Las cabeceras se comprimen con QPACK ([RFC 9204](https://www.rfc-editor.org/rfc/rfc9204)), una variante de HPACK que tolera que los bloques lleguen desordenados. ¿Cómo sabe el navegador que un servidor habla HTTP/3 si todavía no ha conectado? Lo descubre en la primera visita por TCP, con una cabecera `Alt-Svc` de la respuesta (por ejemplo, `alt-svc: h3=":443"; ma=86400`: «también estoy en UDP/443 durante un día»), o por un registro DNS de tipo HTTPS ([RFC 9460](https://www.rfc-editor.org/rfc/rfc9460), que se verá en el capítulo 11). El navegador intenta QUIC y, si no responde, usa TCP.

El control de congestión (capítulo 9) vive dentro de QUIC. El [RFC 9002](https://www.rfc-editor.org/rfc/rfc9002) describe uno parecido a Reno (NewReno), con ventana de congestión, arranque lento y reducción a la mitad ante una pérdida, y deja claro que cada implementación puede usar otro. En la práctica los servidores usan CUBIC (llamado así por la curva cúbica con que crece su ventana) o BBR (*Bottleneck Bandwidth and Round-trip propagation time*), y ahí aparece la diferencia con TCP: como QUIC vive en una **biblioteca de la aplicación**, en el espacio de usuario y no en el núcleo, el equipo que opera el servidor cambia de algoritmo con una versión nueva del programa, sin esperar a que el sistema operativo lo traiga. Por eso Google, Cloudflare y los demás pudieron probar variantes en meses.

*Diagrama: **Tres pilas para el mismo HTTP.** De izquierda a derecha: HTTP/1.1, HTTP/2 y HTTP/3. Las dos primeras apilan HTTP, TLS como una capa aparte y TCP; HTTP/3 pone QUIC, con TLS 1.3 adentro, sobre UDP. Cada columna se lee de arriba abajo y cada capa usa la de abajo. TCP y UDP viven en el núcleo del sistema operativo; QUIC vive en una biblioteca de la aplicación, en el espacio de usuario, y por eso se actualiza con el programa.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/10-quic-y-http-por-debajo.html#10-diagrama-1))

La detección de pérdidas también cambia. QUIC declara perdido un paquete si hay otros tres posteriores ya confirmados (el umbral de tres acuses duplicados de TCP) o si pasó un tiempo de 9/8 de lo mayor entre el RTT suavizado (SRTT, *smoothed RTT*) y el último RTT medido ([RFC 9002](https://www.rfc-editor.org/rfc/rfc9002)). Y si no llegan acuses en absoluto, un temporizador de sondeo (*probe timeout*, PTO) envía un paquete de prueba, en lugar del temporizador de retransmisión (RTO, *retransmission timeout*) del capítulo 8. La estimación del RTT sigue siendo la de Jacobson y Karels: SRTT y RTTVAR (*RTT variation*).

### Práctica (en el navegador): Mira qué versión de HTTP usa cada sitio

Vas a ver qué protocolo negoció tu navegador con tres sitios y cuánto tardó en conectar. Es solo lectura. Funciona en Chrome, Edge y Firefox.

1. Abre las herramientas de desarrollo (F12), la pestaña «Red» (*Network*), recarga una página de un sitio grande y haz clic derecho en el encabezado de las columnas para activar «Protocolo» (*Protocol*). Vuelve a cargar.
2. Haz clic en una solicitud y abre «Tiempos» (*Timing*): busca «Conexión inicial» (*Initial connection*) y «SSL».
3. Repite con otros dos sitios, uno grande y uno pequeño.

**Qué observar:** `h3` marca las solicitudes por HTTP/3, `h2` las de HTTP/2 y `http/1.1` las de HTTP/1.1; los sitios grandes suelen responder con `h3`, y otros con `h2`. En la primera visita a un sitio la conexión suele ser `h2`, y la invitación a pasar a QUIC en las siguientes viene en la cabecera `alt-svc`. El tiempo de conexión de un sitio con `h3` incluye el saludo y es más corto que la suma de TCP y TLS. El resultado depende de tu navegador, tu red y el sitio.

### Práctica (en la terminal): Lee la cabecera `alt-svc` y pide HTTP/2 y HTTP/3 con `curl`

Vas a leer la cabecera con la que un sitio anuncia HTTP/3 y, si tu `curl` lo permite, a pedir cada versión por separado. Es solo lectura. Las opciones `--http2` y `--http3` exigen un `curl` compilado con esas funciones, y el `curl.exe` que trae Windows no las tiene (con la versión 8.18 respondió «the installed libcurl version does not support this»): en Windows usa el `curl` de WSL (*Windows Subsystem for Linux*), o lee solo la cabecera `alt-svc`. En macOS y Linux, `curl -V` muestra `HTTP2` y `HTTP3` en las funciones si las trae.

```
# Windows (PowerShell)
curl.exe -sI https://www.cloudflare.com

# macOS, Linux y WSL
curl -sI https://www.cloudflare.com
curl --http2 -sI https://www.cloudflare.com
curl --http3 -sI https://www.cloudflare.com
```

1. Corre la primera orden y busca la línea `alt-svc`.
2. Si tu `curl` trae las funciones, compara la primera línea de la respuesta de `--http2` y la de `--http3`.

**Qué observar:** la primera línea de `--http2` empieza por `HTTP/2` y la de `--http3` por `HTTP/3`, seguidas del código de estado: es el mismo contenido por dos transportes, TCP y QUIC. Si `--http3` falla con «does not support», tu `curl` no trae HTTP/3 y no es un problema de la red. La cabecera `alt-svc: h3=":443"` es el aviso del servidor de que también atiende en UDP/443.

## El chat, versión 4: cifrado de extremo a extremo sobre QUIC

La versión 4 del chat deja TCP y usa QUIC con la biblioteca `aioquic`, una implementación de QUIC y HTTP/3 en Python. Cada cliente abre **un flujo QUIC** y escribe en él las líneas de su conversación; el servidor, con un flujo por cliente, reenvía cada línea a los demás. El transporte es UDP, puerto 4433, y el ALPN es `chat`. Como QUIC exige TLS, el servidor necesita un certificado: el programa crea uno de prueba, que el cliente usa como única autoridad de confianza. Con `--clave`, además, el cliente cifra cada mensaje antes de enviarlo.

```
"""Chat, versión 4: QUIC sobre UDP 4433 con aioquic (pip install aioquic).

Uso (tres terminales, con el entorno virtual activo, en la carpeta redes/chat):
    python chat_v4_quic.py certificado          # crea cert.pem y clave.pem de prueba
    python chat_v4_quic.py servidor
    python chat_v4_quic.py cliente              # el extremo A
    python chat_v4_quic.py cliente              # el extremo B
Para cifrar de extremo a extremo, añade --clave "frase" a los dos clientes (el servidor no la recibe).
"""
import argparse
import asyncio
import base64
import datetime
import hashlib
import ssl
import sys

from aioquic.asyncio import connect, serve
from aioquic.asyncio.protocol import QuicConnectionProtocol
from aioquic.quic.configuration import QuicConfiguration
from aioquic.quic.events import StreamDataReceived, ConnectionTerminated, HandshakeCompleted

PUERTO = 4433
ALPN = ["chat"]
clientes = {}  # protocolo -> (id de flujo, dirección "ip:puerto")

def crear_certificado():
    from cryptography import x509
    from cryptography.hazmat.primitives import hashes, serialization
    from cryptography.hazmat.primitives.asymmetric import ec
    from cryptography.x509.oid import NameOID
    clave = ec.generate_private_key(ec.SECP256R1())
    nombre = x509.Name([x509.NameAttribute(NameOID.COMMON_NAME, "chat.redes.example")])
    ahora = datetime.datetime.now(datetime.timezone.utc)
    cert = (x509.CertificateBuilder().subject_name(nombre).issuer_name(nombre)
            .public_key(clave.public_key()).serial_number(x509.random_serial_number())
            .not_valid_before(ahora).not_valid_after(ahora + datetime.timedelta(days=30))
            .add_extension(x509.SubjectAlternativeName([x509.DNSName("localhost"),
                           x509.DNSName("chat.redes.example")]), critical=False)
            .sign(clave, hashes.SHA256()))
    with open("cert.pem", "wb") as f:
        f.write(cert.public_bytes(serialization.Encoding.PEM))
    with open("clave.pem", "wb") as f:
        f.write(clave.private_bytes(serialization.Encoding.PEM,
                serialization.PrivateFormat.PKCS8, serialization.NoEncryption()))
    print("Listo: cert.pem y clave.pem (de prueba, 30 días)")

class Servidor(QuicConnectionProtocol):
    def quic_event_received(self, evento):
        if isinstance(evento, HandshakeCompleted):
            ip, puerto = self._quic._network_paths[0].addr[:2]
            clientes[self] = (0, f"{ip}:{puerto}")  # el flujo 0 es el primero que abre el cliente
            print("entra", clientes[self][1], flush=True)
        elif isinstance(evento, StreamDataReceived):
            # El servidor reenvía líneas sin interpretarlas: si vienen cifradas, no las puede leer.
            origen = clientes[self][1]
            for linea in filter(None, evento.data.decode().splitlines()):
                salida = f"[{origen}] {linea}\n".encode()
                for otro, (sid, _) in list(clientes.items()):
                    if otro is not self:
                        otro._quic.send_stream_data(sid, salida)
                        otro.transmit()
        elif isinstance(evento, ConnectionTerminated):
            if clientes.pop(self, None):
                print("sale", flush=True)

def fernet(frase):
    from cryptography.fernet import Fernet
    return Fernet(base64.urlsafe_b64encode(hashlib.sha256(frase.encode()).digest()))

async def correr_servidor(args):
    conf = QuicConfiguration(is_client=False, alpn_protocols=ALPN)
    conf.load_cert_chain("cert.pem", "clave.pem")
    await serve("127.0.0.1", PUERTO, configuration=conf, create_protocol=Servidor)
    print(f"Servidor QUIC en 127.0.0.1:{PUERTO}/udp, ALPN chat", flush=True)
    await asyncio.Event().wait()

class Cliente(QuicConnectionProtocol):
    def __init__(self, *a, **k):
        super().__init__(*a, **k)
        self.f = None
        self.buf = b""

    def quic_event_received(self, evento):
        if isinstance(evento, StreamDataReceived):
            self.buf += evento.data
            while b"\n" in self.buf:
                linea, self.buf = self.buf.split(b"\n", 1)
                texto = linea.decode()
                if self.f:
                    cabeza, _, resto = texto.partition("] ")
                    try:
                        texto = cabeza + "] " + self.f.decrypt(resto.encode()).decode()
                    except Exception:
                        texto = cabeza + "] (cifrado, sin la clave): " + resto[:24] + "..."
                print(texto, flush=True)

async def correr_cliente(args):
    conf = QuicConfiguration(is_client=True, alpn_protocols=ALPN)
    conf.load_verify_locations("cert.pem")
    conf.server_name = "localhost"
    async with connect("127.0.0.1", PUERTO, configuration=conf, create_protocol=Cliente) as p:
        p.f = fernet(args.clave) if args.clave else None
        sid = p._quic.get_next_available_stream_id()  # un flujo para toda la conversación
        p._quic.send_stream_data(sid, b"\n")  # abre el flujo para que el servidor pueda escribir en él
        p.transmit()
        print(f"Conectado por QUIC (flujo {sid}). Escribe y pulsa Enter; línea vacía para salir.", flush=True)
        bucle = asyncio.get_running_loop()
        while True:
            linea = await bucle.run_in_executor(None, sys.stdin.readline)
            linea = linea.strip()
            if not linea:
                break
            dato = p.f.encrypt(linea.encode()).decode() if p.f else linea
            p._quic.send_stream_data(sid, (dato + "\n").encode())
            p.transmit()
        p._quic.close()
        p.transmit()
        await asyncio.sleep(0.2)

if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("modo", choices=["certificado", "servidor", "cliente"])
    ap.add_argument("--clave", help="frase compartida por A y B para el cifrado de extremo a extremo")
    a = ap.parse_args()
    if a.modo == "certificado":
        crear_certificado()
    else:
        asyncio.run(correr_servidor(a) if a.modo == "servidor" else correr_cliente(a))
```

### Qué cifra QUIC y qué no: tramo a tramo y de extremo a extremo

Aquí hay un malentendido muy común, y conviene desarmarlo. QUIC cifra **cada tramo** entre un cliente y el servidor con el que habla: el extremo A está protegido hasta el servidor, y el extremo B hasta el servidor. Pero el **servidor ve cada mensaje en claro**: lo descifra del tramo de A, lo lee, y lo vuelve a cifrar en el tramo de B. Ni el Wi-Fi de la casa, ni el operador, ni quien tenga acceso al cable ven el texto, pero el dueño del servidor sí. El cifrado de QUIC protege contra la red, no contra el servidor.

*Diagrama: **Dos capas de cifrado distintas.** Arriba, solo QUIC: el extremo A y el servidor comparten una clave (QUIC 1) y el servidor y el extremo B otra (QUIC 2). El servidor descifra cada tramo y ve el texto. Abajo, con `--clave`: A y B comparten además una clave que el servidor no conoce, y cifran el mensaje antes de entregarlo a QUIC. El servidor reenvía bytes opacos: sabe quién habla, cuándo y cuánto, pero no qué.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/10-quic-y-http-por-debajo.html#10-diagrama-7))

El **cifrado de extremo a extremo** (*end-to-end encryption*) es otra cosa: exige que A y B compartan una clave que el servidor **nunca conoce**. Con la opción `--clave "frase"`, el chat deriva una clave de la frase (con un hash SHA-256) y cifra cada mensaje con Fernet, un esquema de la biblioteca `cryptography`, antes de pasárselo a QUIC; el servidor reenvía un texto ilegible. Con la misma frase en los dos clientes, A y B leen los mensajes; sin ella, B ve un texto cifrado.

Ese ejemplo es didáctico y **no es seguro**: dos personas deben ponerse de acuerdo en una frase por otro medio, una frase se adivina más fácil que una clave aleatoria, no hay protección contra mensajes repetidos o reordenados, y la clave nunca se cambia. Los sistemas reales de mensajería (el protocolo de Signal y MLS, *Messaging Layer Security*) resuelven el acuerdo de claves entre los participantes, autentican a cada uno y renuevan las claves en cada mensaje. Eso es criptografía, y está en [Criptografía](https://aaramirez.github.io/criptografia/temario.html). Aquí basta una regla: **QUIC protege el camino; el extremo a extremo protege del servidor**. Y el servidor del chat, `chat.redes.example`, seguirá viendo quién habla con quién y cuánto.

### Práctica (en la terminal): Corre el chat por QUIC en tu propio equipo

Vas a crear un entorno virtual, instalar `aioquic` y abrir un servidor y dos clientes en `127.0.0.1`. Necesitas Python 3.9 o más reciente y tres terminales abiertas en la carpeta `redes/chat`. Guarda el programa de arriba como `chat_v4_quic.py`. Nada sale de tu equipo.

```
# Windows (PowerShell)
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install aioquic
python chat_v4_quic.py certificado
python chat_v4_quic.py servidor

# macOS y Linux
python3 -m venv .venv
source .venv/bin/activate
pip install aioquic
python chat_v4_quic.py certificado
python chat_v4_quic.py servidor
```

1. En la segunda y la tercera terminal, activa el entorno virtual y corre `python chat_v4_quic.py cliente` (es el mismo comando en todos los sistemas). Escribe en una y lee en la otra.
2. Cierra los dos clientes (línea vacía) y vuelve a abrirlos con `python chat_v4_quic.py cliente --clave frase-de-prueba` en uno y con `--clave otra` en el otro. Escribe de nuevo.
3. Para ver el tráfico, abre Wireshark en la interfaz de bucle local (*loopback*) con el filtro `udp.port == 4433` antes de abrir los clientes. Para detener todo, cierra los clientes con una línea vacía y el servidor con Ctrl+C.

**Qué observar:** con la misma clave, cada cliente lee los mensajes del otro; con claves distintas, ve texto cifrado. En Wireshark, el primer paquete es un *Initial* de al menos 1.200 bytes y el resto son datagramas UDP cuyo contenido no puedes leer: hay un solo flujo de ida y vuelta, sin saludo de tres vías visible. Aun sin `--clave`, el servidor imprime «entra» con la dirección de cada cliente: él sí ve a quién atiende.

## La idea clave

Los flujos independientes deben tener pérdidas independientes. HTTP/1.1 usaba muchas conexiones TCP; HTTP/2 metió todo en una y descubrió que TCP bloquea todos los flujos por una sola pérdida; QUIC reparte los flujos **dentro de una conexión** y reconstruye cada uno en orden por separado. Para llegar ahí se tuvo que ir por UDP, porque cambiar TCP es imposible con tantos intermediarios, y cifrar casi todo, para que ningún intermediario vuelva a congelar el protocolo. El resultado cuesta dos RTT hasta el primer byte con 1-RTT (con RTT de 20 ms, 40 ms frente a 60 u 80), uno con 0-RTT, y deja la conexión viva cuando el teléfono cambia de red. Pero el cifrado de QUIC es de cada tramo: ver lo que dice el servidor exige otra clave, que el servidor no tenga.

## Pruébate

### Pruébate

- **¿Qué es el bloqueo en la cabeza de la fila de HTTP/2 y por qué no lo resuelve HTTP/2 mismo?**
  Respuesta: Es que un segmento perdido detiene a todos los flujos que ya llegaron, porque TCP solo entrega bytes en orden. HTTP/2 multiplexa los flujos, pero debajo está un solo flujo TCP: quien resuelve el bloqueo es el transporte, con flujos independientes (QUIC).
- **Con un RTT de 20 ms, ¿cuánto tardan hasta el primer byte TCP+TLS 1.2, TCP+TLS 1.3, QUIC y QUIC 0-RTT?**
  Respuesta: 80 ms (4 RTT), 60 ms (3 RTT), 40 ms (2 RTT) y 20 ms (1 RTT), sin contar el DNS.
- **¿Por qué el 0-RTT es peligroso para un pago?**
  Respuesta: Porque el primer vuelo se puede repetir: un atacante en el camino lo reenvía y el servidor lo ejecutaría dos veces. Solo debe usarse con solicitudes que se pueden repetir sin daño.
- **¿Por qué QUIC va sobre UDP y cifra casi todo?**
  Respuesta: Para no chocar con los intermediarios (NAT, cortafuegos) que asumen cómo es TCP, y para dejarles poco que mirar, de modo que no puedan congelar el protocolo (osificación).
- **¿Cómo sobrevive una conexión QUIC al paso del Wi-Fi a la red móvil?**
  Respuesta: Se identifica por un identificador de conexión y no por la pareja de direcciones. El servidor valida la ruta nueva con `PATH_CHALLENGE` y `PATH_RESPONSE`, y sigue.
- **QUIC cifra el tramo del extremo A al servidor. ¿Puede el dueño del servidor leer los mensajes del chat?**
  Respuesta: Sí: lo cifra QUIC cada tramo por separado y el servidor lo descifra. Para que no pueda, A y B deben cifrar además con una clave que el servidor no conozca.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo evita un servidor que se ejecute dos veces un 0-RTT repetido por un atacante (protección anti-repetición, *anti-replay*)?
   Pista: busca «TLS 1.3 0-RTT anti-replay [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) section 8».
2. ¿Por qué QUIC rota los identificadores de conexión al migrar y qué problema de privacidad evita?
   Pista: busca «QUIC connection ID linkability NEW_CONNECTION_ID».
3. ¿Qué es un ataque de amplificación y cómo lo limita QUIC antes de validar la dirección del cliente?
   Pista: busca «QUIC anti-amplification limit three times».
4. ¿Qué es MASQUE y qué permite hacer con HTTP/3?
   Pista: busca «MASQUE CONNECT-UDP [RFC 9298](https://www.rfc-editor.org/rfc/rfc9298)».
5. ¿Qué versiones de QUIC existen y cómo se negocia la versión?
   Pista: busca «QUIC version negotiation [RFC 8999](https://www.rfc-editor.org/rfc/rfc8999) invariants».

## Para saber más

### Para saber más

- [RFC 9000: QUIC, un transporte multiplexado y seguro sobre UDP](https://www.rfc-editor.org/rfc/rfc9000) · la especificación, en inglés
- [RFC 9114: HTTP/3](https://www.rfc-editor.org/rfc/rfc9114) · cómo HTTP usa los flujos de QUIC, en inglés
- [HTTP/3 explained, por Daniel Stenberg](https://http3-explained.haxx.se/) · el libro gratuito del autor de curl, en inglés (hay traducciones)
- [La documentación de aioquic](https://aioquic.readthedocs.io/en/latest/) · la biblioteca que usa el chat, en inglés
