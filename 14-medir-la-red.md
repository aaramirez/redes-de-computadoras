---
titulo: "Medir la red: ver lo que pasa en Internet"
curso: "Redes de computadoras"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/redes-de-computadoras/14-medir-la-red.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Medir la red: ver lo que pasa en Internet

*Casi todo lo que sabes de una red lo sabes porque alguien la midió: un `ping` que tarda 20 ms, un `traceroute` con ocho saltos, una prueba de velocidad con una cifra en megabits. Este capítulo muestra qué mide de verdad cada una, en qué se equivoca, y cómo se mira el tráfico por dentro con una captura. Y cierra el curso con el viaje de un solo mensaje del chat, de tu teclado al servidor y de vuelta, pasando por DNS, QUIC, IP, enlace y los dos NAT.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/redes-de-computadoras/14-medir-la-red.html.

El material de Computación está en proceso de curado: puede tener errores.

## Medir activamente y pasivamente: sondas frente a capturas

Hay dos maneras de saber qué pasa en una red. La primera es **preguntar**: envías paquetes de prueba y miras qué vuelve. A eso se le llama **medición activa** (*active measurement*), y sus herramientas son las **sondas** (*probes*): `ping`, `traceroute`, las pruebas de velocidad. La segunda es **mirar**: copiar el tráfico que de todos modos pasa por un punto y examinarlo. Eso es la **medición pasiva** (*passive measurement*), y sus herramientas son las capturas (Wireshark, `tcpdump`) y los registros de flujos (*flow records*: un resumen por conversación, como NetFlow, el formato de registros de flujo que exportan muchos routers).

> **Imagínalo así.** Para saber cuánto tarda el tráfico en una avenida, puedes **mandar un auto de prueba** y cronometrarlo (activa), o **pararte en una esquina** con un cronómetro y anotar cuánto tarda cada auto que pasa por ahí (pasiva). El auto de prueba te dice lo que quieres saber, cuando quieres saberlo, pero ocupa la avenida y solo mide su propio recorrido. La esquina no estorba y ve el tráfico real, pero solo ve lo que pasa por ella, y si el auto que te importa va por otra calle, no lo ves.

*Diagrama: **Medir activa y pasivamente.** A la izquierda, una sonda inyecta paquetes y mide la respuesta: controlas qué, cuándo y desde dónde, y añades carga a la red. A la derecha, un punto de captura copia el tráfico real sin añadir nada, pero solo ve lo que pasa por él y puede contener datos privados. Abajo, la comparación y un ejemplo del curso de cada una.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/14-medir-la-red.html#14-diagrama-1))

Cada una tiene su sesgo. La activa **cambia** lo que mide (un `ping` es tráfico extra, y una prueba de velocidad satura el enlace a propósito) y mide el camino de **sus** paquetes, no el de tu aplicación: un router puede tratar ICMP (*Internet Control Message Protocol*, el protocolo de `ping` y de los avisos de error) distinto de TCP. La pasiva ve el tráfico real, pero solo en su punto, y exige cuidado: una captura contiene contraseñas, direcciones y a veces el contenido completo (la v4 del chat cifra, pero la v1 iba en claro). La regla práctica es capturar solo en equipos tuyos, sin guardar más de lo necesario.

Una medición puede **repetirse** o no: la activa, sí; la pasiva, solo si guardaste la captura. Por eso las plataformas serias guardan los resultados crudos y publican cómo se obtuvieron (los apartados 3 y 5).

## Las trampas de `ping` y `traceroute`: ICMP con baja prioridad, caminos asimétricos y balanceo por flujo

`ping` envía un mensaje **ICMP** de tipo eco y cronometra la respuesta: eso es el RTT (*round-trip time*, tiempo de ida y vuelta). `traceroute` usa el TTL (*time to live*, el contador de saltos del capítulo 4): envía una sonda con TTL 1, el primer router la descarta y contesta con un ICMP de «tiempo excedido» (*time exceeded*), que revela su dirección; luego envía otra con TTL 2, y así hasta llegar al destino. Con el camino de juguete del curso, desde el portátil, sale esto:

*Diagrama: **`traceroute` del portátil al servidor del chat.** Arriba, las tres primeras sondas: con TTL 1 contesta el router de la casa, con TTL 2 el CGNAT y con TTL 3 R-B. Abajo, la tabla de los ocho saltos con su RTT: 1,5 ms hasta la casa, 4,8 hasta el CGNAT (el acceso de fibra), 5,4, 5,9 y 6,4 en la troncal de la ciudad, 7,1 en el IX-CE (*Internet Exchange* de Ciudad Ejemplo, el punto de intercambio) y el salto grande, a 18,2 ms, son los 1.000 km hasta el centro de datos de Nube Ejemplo; el servidor, a 20,0 ms.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/14-medir-la-red.html#14-diagrama-2))

Sale un camino claro, pero la herramienta tiene trampas, y una lectura ingenua lleva a conclusiones falsas:

1. **Los routers contestan ICMP con el procesador, no con el hardware.** Como vimos en el capítulo 13, un paquete que expira su TTL va por la vía lenta, y muchos routers limitan cuántos ICMP contestan por segundo. Un salto con RTT alto, seguido de saltos con RTT bajo, **no es un problema de la red**: ese router tardó en contestarte, pero reenvía los paquetes de datos sin demora. Un problema real aparece en ese salto **y en todos los siguientes**.
2. **El camino de ida y el de vuelta no son el mismo.** `traceroute` solo ve el de ida. El operador de cada red elige su salida hacia el destino con sus políticas de BGP (*Border Gateway Protocol*, capítulo 6; la «patata caliente», *hot potato*, saca el tráfico por la salida más cercana), así que la ruta de vuelta puede pasar por redes y ciudades distintas, y el RTT que ves de cada salto mezcla las dos. Si ves un RTT extraño, la causa puede estar en el camino de **vuelta**, que no conoces.
3. **El balanceo por flujo parte el camino.** Con ECMP (*Equal-Cost Multi-Path*, capítulo 13), cada router reparte los flujos entre rutas iguales con un hash de la quíntupla. `traceroute` clásico cambia el puerto de destino en cada sonda, y por tanto el hash: cada sonda puede ir por una ruta distinta, y la lista mezcla saltos de rutas diferentes, con falsos enlaces. **Paris traceroute** (Augustin y colegas, 2006) mantiene constantes los campos que entran al hash para seguir un solo camino; y `mtr` repite la medición para ver cómo varía.
4. **Hay saltos que no aparecen.** Los equipos que no responden se ven como `* * *`. Los túneles y las redes MPLS (*Multiprotocol Label Switching*) pueden esconder routers enteros. Y algunos cortafuegos descartan el ICMP o el UDP de las sondas.
5. **Un NAT cambia la dirección que ves.** El primer salto desde tu casa es la dirección privada del router (`192.168.1.1`), y el segundo, una dirección de `100.64.0.0/10` si hay CGNAT (el NAT del operador): las direcciones no son las de Internet.

### Práctica (en la terminal): Compara tres ejecuciones de `traceroute` al mismo destino

Vas a ver el balanceo y la limitación de ICMP en un camino real. Corre el comando tres veces seguidas contra el mismo sitio. Son comandos de solo lectura y sin privilegios de administrador.

```
# Windows (PowerShell)
tracert -d -h 20 example.com

# macOS y Linux
traceroute -n -m 20 example.com
```

1. Guarda la salida de cada ejecución en un archivo de texto (por ejemplo, redirigiendo con `>`) y compáralas línea por línea.
2. Busca saltos con `*` y saltos cuyo RTT sea mayor que el de los siguientes.
3. Repite contra un servidor de otra región o continente.

**Qué observar:** si en algún salto intermedio aparecen direcciones distintas entre ejecuciones, el router balancea por flujo. Un RTT alto en un solo salto, con los siguientes normales, es un router lento para contestar ICMP, no una red lenta. Si el RTT crece de golpe en un salto y se queda alto en todos los siguientes, ese es el tramo largo (un salto de 10 ms en 1.000 km es propagación pura).

## Medir el ancho de banda: la técnica de pares de paquetes y las pruebas de velocidad

El **ancho de banda** tiene varios significados, y conviene separarlos, porque cada uno pide una medición distinta:

- **Capacidad** (*capacity*): lo máximo que el enlace más estrecho del camino puede transmitir. Es un número del hardware (100 Mbps, 1 Gbps).
- **Ancho de banda disponible** (*available bandwidth*): la capacidad menos el tráfico que ya la usa. Cambia cada segundo.
- **Rendimiento** (*throughput*) de una conexión: lo que **de hecho** consigue una conexión TCP, que depende además de la ventana, del RTT, de las pérdidas y de la congestión (la fórmula de Mathis del capítulo 9: con RTT de 20 ms y pérdida de 10⁻⁴, 71,5 Mbps; con RTT de 100 ms, 14,3 Mbps).

Una técnica clásica para estimar la **capacidad** sin conocer la red es el **par de paquetes** (*packet pair*, Keshav, 1991). Envías dos paquetes de tamaño L **seguidos, sin pausa**. Salen separados por el tiempo de transmisión de uno en tu enlace. Al pasar por el enlace más lento (el **cuello de botella**, *bottleneck*) el segundo espera a que termine de transmitirse el primero, y desde ahí los dos viajan separados por **L/C**, donde C es la capacidad del cuello de botella. Los enlaces rápidos que siguen no vuelven a juntarlos. En el receptor, la separación Δ de llegada da la capacidad: **C ≈ L/Δ**.

> **Imagínalo así.** Dos autos salen pegados de una autopista de seis carriles y entran a un puente de un solo carril. En el puente solo puede pasar un auto cada tantos segundos, así que el segundo espera detrás del primero. Cuando salen del puente a otra autopista ancha, siguen separados por esa misma distancia. Midiendo la distancia entre los autos al otro lado, sabes cuántos autos por segundo cabe en el puente, aunque nunca lo hayas visto.

*Diagrama: **Un par de paquetes y el cuello de botella.** Dos paquetes de 1.500 B salen seguidos de un emisor de 1 Gbps, separados 12 µs. El cuello de botella de 100 Mbps tarda 120 µs en transmitir cada uno, así que sale el primero y 120 µs después el segundo. El receptor mide Δ = 120 µs y calcula 12.000 bits ÷ 120 µs = 100 Mbps.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/14-medir-la-red.html#14-diagrama-3))

En la realidad hay ruido: si un paquete ajeno se mete entre los dos, Δ crece y la estimación baja; si el primero espera en una cola y el segundo lo alcanza, Δ se achica y la estimación sube. Por eso se envían **muchos pares** y se mira la **moda** del histograma de estimaciones: el valor que más se repite es el que corresponde al cuello de botella, mientras el tráfico ajeno no sea tanto que casi todos los pares lleven un intruso en medio. El laboratorio lo muestra: con una red vacía todos los pares dan lo mismo, y con tráfico ajeno aparecen estimaciones dispersas alrededor del valor real.

> **Laboratorio interactivo: Pares de paquetes: envía dos paquetes seguidos por un camino con un cuello de botella y estima su capacidad con la separación al llegar**
>
> Con los valores iniciales (100 Mbps, paquetes de 1.500 B, sin tráfico ajeno) todos los pares dan 100 Mbps. Sube el tráfico ajeno y mira cómo el histograma se abre: unos pares estiman menos y otros más, pero hasta el 30 % la moda sigue en 100 Mbps con cualquier semilla; hacia el 50 % se corre a unos 91 Mbps (con la mayoría de las semillas), porque ya la mayoría de los pares tiene un paquete ajeno en medio. Cambia la semilla para ver que la dispersión cambia y que, hasta el 30 %, la moda no. Sube la capacidad hasta 1 Gbps y mira cómo el cuello de botella deja de ensanchar el par.
>
> Modelo: el emisor envía cada par a 1 Gbps (separación de un paquete) y el cuello de botella los separa Δ = L/C. Después hay dos enlaces de 1 Gbps con la carga indicada: en cada uno, con esa probabilidad se cuela un paquete ajeno entre los dos y suma su tiempo de transmisión a Δ (la estimación baja), y con la cuarta parte de esa probabilidad el primer paquete espera en una cola y el segundo lo alcanza (la estimación sube). Cada par estima C = L/Δ; la moda del histograma es la estimación fiable. Con los valores iniciales (100 Mbps, 1.500 B, sin tráfico ajeno) Δ = 120 µs y todos los pares estiman 100 Mbps.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/14-medir-la-red.html#14-lab-1

Las **pruebas de velocidad** (*speed tests*) miden otra cosa: el **rendimiento** que logras hacia un servidor concreto. Lo hacen con varias conexiones TCP en paralelo, descargando datos durante unos segundos, y descartando el arranque lento. Dependen del servidor de prueba (si está lejos o saturado, mide eso), de tu Wi-Fi (muchas veces el límite es la radio de la casa, no el acceso) y de cuántas conexiones usan. Dos herramientas abiertas: `iperf3`, que mides tú entre dos máquinas tuyas, y NDT (*Network Diagnostic Tool*) de M-Lab (*Measurement Lab*), una prueba pública cuyos datos se publican. Una cifra baja de velocidad **no** dice dónde está el cuello de botella; para eso hay que medir por tramos (el router, el acceso, el operador, el destino) y recordar el producto ancho de banda por retardo del capítulo 2: una conexión con ventana pequeña no llena un enlace largo aunque sea rápido.

## Captura de paquetes: libpcap, filtros BPF y Wireshark

Capturar es pedirle al sistema operativo una **copia** de cada trama que pasa por una tarjeta de red. Sin cambiar nada del tráfico, `tcpdump` y Wireshark la reciben, la guardan en un archivo `.pcap` y la muestran. La pila tiene tres piezas:

1. **El filtro en el núcleo.** Cada trama que llega pasa por un programa muy pequeño que decide si copiarla o descartarla. Es el **BPF** (*Berkeley Packet Filter*, McCanne y Jacobson, 1993): una expresión como `udp port 53 or tcp port 443` se compila a un programa de unas pocas instrucciones, que el núcleo ejecuta para cada trama. Las tramas que no pasan el filtro **nunca** salen del núcleo. En Linux, ese mecanismo evolucionó en **eBPF** (*extended BPF*), que permite programas mucho más generales dentro del núcleo (y se usa para medir, filtrar y balancear sin salir de él).
2. **La biblioteca `libpcap`** (en Windows, **Npcap**), que entrega al programa las copias en un formato común, el mismo con el que se guardan los archivos `.pcap`.
3. **El programa que disecciona.** Wireshark entiende cientos de protocolos (los *dissectors*): lee la trama, identifica Ethernet, luego IP, luego UDP, luego DNS o QUIC, y los muestra en capas.

*Diagrama: **De la tarjeta a la pantalla.** La tarjeta recibe la trama, el núcleo la entrega a la pila TCP/IP como siempre, y una copia pasa por el filtro BPF. Solo las que lo cumplen llegan a `libpcap` y al programa, que las disecciona. Capturar es copiar, no interceptar; y solo ves lo que llega a tu tarjeta.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/14-medir-la-red.html#14-diagrama-4))

Hay dos lenguajes de filtro que se confunden. El **filtro de captura** (*capture filter*) usa la sintaxis de BPF (`udp port 53`) y se aplica **antes** de guardar: lo que descarta no se puede recuperar. El **filtro de visualización** (*display filter*) usa la sintaxis propia de Wireshark (`udp.port == 53`) y solo oculta lo ya capturado, sin perderlo. Para empezar, captura sin filtro y filtra al mirar.

Una captura solo ve el tráfico que llega a la tarjeta de **tu** equipo. En una red conmutada (capítulo 3), el switch entrega a cada puerto solo las tramas que le corresponden; para ver el tráfico de otros equipos se configura un **puerto espejo** (*port mirroring* o SPAN, *Switched Port Analyzer*) en el switch, que copia el tráfico de un puerto a otro, o un **tap** (un dispositivo que se intercala en el cable). Y si el tráfico va cifrado (HTTPS, QUIC), la captura ve las cabeceras de IP y UDP y los tamaños y tiempos, pero no el contenido.

### Práctica (en la terminal): Captura el arranque de una conexión con Wireshark

Vas a capturar lo que ocurre cuando abres un sitio. Instala Wireshark desde `https://www.wireshark.org/download.html` (gratuito; en Windows incluye Npcap). Ábrelo, elige la interfaz que tiene actividad (Wi-Fi o Ethernet) y pulsa el botón de empezar la captura.

Si prefieres la terminal, Wireshark trae `tshark`, que lista las interfaces y captura con el filtro de captura de BPF (cambia `1` por el número de tu interfaz). En Linux, `tshark -i` necesita permisos de captura: al instalar Wireshark acepta que los usuarios sin privilegios capturen y añade tu usuario al grupo `wireshark` (o ejecuta el comando con `sudo`, opcional):

```
# Windows (PowerShell)
& "C:\Program Files\Wireshark\tshark.exe" -D
& "C:\Program Files\Wireshark\tshark.exe" -i 1 -f "udp port 53 or port 443" -c 30

# macOS y Linux
tshark -D
tshark -i 1 -f "udp port 53 or port 443" -c 30
```

1. En la barra de filtro de visualización escribe este filtro y pulsa Enter: `udp.port == 53 or tcp.port == 443 or udp.port == 443`.
2. Abre en el navegador un sitio que no hayas visitado hoy, por ejemplo `https://example.com`.
3. Detén la captura. Mira las primeras líneas: una consulta DNS y su respuesta, luego el establecimiento de la conexión (TCP con su saludo y el `ClientHello` de TLS, el primer mensaje con que el cliente propone cifrados, o QUIC sobre UDP 443 si el sitio y el navegador usan HTTP/3).
4. Cambia el formato de la columna Time a «Seconds Since Previous Displayed Packet» (menú View, Time Display Format) para ver cuánto tarda cada paso.

**Qué observar:** el orden habitual es DNS primero, después el transporte y luego el cifrado (si el nombre ya estaba en la caché del sistema, o si el navegador consulta por HTTPS cifrado, DoH, no verás la consulta DNS); la diferencia de tiempo entre la consulta DNS y su respuesta es el RTT al resolvedor, y el tiempo hasta la primera respuesta del servidor es la suma de los RTT del capítulo 10. Wireshark no puede descifrar el contenido, pero sí ve los tamaños y los tiempos. Captura solo en tu propio equipo.

## Plataformas públicas de medición: RIPE Atlas y los colectores de rutas

Una sonda en tu casa mide lo que ve **desde tu casa**. Para saber cómo se ve Internet desde muchos sitios, hay plataformas públicas:

- **RIPE Atlas**: miles de pequeñas sondas repartidas por el mundo, de voluntarios, que pueden ejecutar `ping`, `traceroute`, consultas DNS y pruebas HTTP. Cualquiera puede crear mediciones gastando créditos, y los resultados se publican. Sirve para saber si un sitio es alcanzable desde un país, o qué camino ven las sondas de una región.
- **Colectores de rutas** (*route collectors*): RIPE RIS (*Routing Information Service*) y Route Views. Routers de muchos operadores abren sesiones BGP con un colector y le envían todas las rutas que ven. El colector guarda cada actualización. Con ese archivo se puede reconstruir **qué camino de sistemas autónomos veía cada operador en cada momento** (capítulo 6): así se estudian los secuestros de prefijos y las fugas de rutas, y así se vio que un anuncio equivocado llegó a medio mundo en minutos.

Las dos son **telescopios** sobre Internet, uno activo (Atlas) y otro pasivo (los colectores). Con Atlas se ve el efecto del **anycast**: una dirección anunciada desde muchos sitios (los servidores raíz de DNS del capítulo 11 usan el mismo prefijo en cientos de instancias). Cada sonda llega a la instancia más cercana en términos de BGP (que no siempre es la más cercana geográficamente), y puede preguntarle quién es con una consulta que muchos servidores DNS contestan con un identificador de instancia (el *NSID*, *Name Server Identifier*).

*Diagrama: **Atlas y los colectores.** Arriba, tres sondas envían la misma consulta a una misma dirección anycast; cada una es atendida por la instancia más cercana en la red, con un RTT distinto. Abajo, routers de varios operadores abren sesiones BGP con un colector, que guarda cada actualización para que cualquiera consulte qué `AS_PATH` ve cada punto.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/14-medir-la-red.html#14-diagrama-5))

### Práctica (en el navegador): Mira un mismo servidor raíz contestar desde sitios distintos

Vas a mirar una medición pública y permanente de RIPE Atlas que consulta a un servidor raíz de DNS, la 10001 (el servidor `k.root-servers.net`). No requiere registro. Abre `https://atlas.ripe.net/measurements/10001/` y mira el mapa de sondas y la tabla de resultados. Si prefieres la terminal, trae los últimos resultados sin formato.

```
# Windows (PowerShell)
(Invoke-RestMethod "https://atlas.ripe.net/api/v2/measurements/10001/latest/?format=json") | ForEach-Object { $_ } | Select-Object -First 5 prb_id, dst_addr, @{n="rtt_ms";e={$_.result.rt}}

# macOS y Linux
curl -s "https://atlas.ripe.net/api/v2/measurements/10001/latest/?format=json" | head -c 1500
```

1. En el resultado, mira que `dst_addr` es la **misma** para todas las sondas.
2. Compara el RTT (`rt`, en milisegundos) de sondas de regiones distintas.

**Qué observar:** el mismo destino responde con RTT muy distintos, de unos pocos milisegundos a decenas, porque cada sonda llega a una instancia diferente del servidor por *anycast*. En la respuesta sin formato (`abuf`, codificada en base64) viene el nombre de la instancia que contestó.

## El chat de punta a punta: un mensaje recorrido capa por capa con todo lo del curso

El chat nació en el capítulo 1 como dos programas con un *socket*. Ahora lo seguimos con la versión 4, la de QUIC, cuando el extremo A (tu portátil, `192.168.1.23`, en una casa de Bellavista, clienta de Fibra Ejemplo) escribe «hola» y el extremo B (un teléfono en la red móvil) lo recibe. Todo lo que sigue sale de los capítulos anteriores.

**Antes de empezar: el ARP** (*Address Resolution Protocol*). Para enviar algo fuera de `192.168.1.0/24`, el portátil necesita la MAC del router, `192.168.1.1`. Preguntó por difusión una sola vez (*¿quién tiene 192.168.1.1?*) y la respuesta, `02:00:00:00:00:01`, quedó en su tabla ARP (capítulo 3). Todo lo que el portátil envíe a Internet va **a esa MAC**, y el router cambiará la trama en cada salto.

**0 ms, el DNS (capítulo 11).** El programa necesita la dirección de `chat.redes.example`. Envía una consulta UDP de 36 B desde el puerto 49152 al resolvedor del operador, `198.51.100.53` (la entregó el DHCP, *Dynamic Host Configuration Protocol*, que configura tu red al conectarte). Al salir de casa, el router de la casa traduce el origen de `192.168.1.23` a `100.64.13.58`. Con la caché del resolvedor caliente, la respuesta (`A 203.0.113.10`, TTL de 300 s) vuelve a los **4 ms**. Si estuviera fría, el resolvedor iteraría desde la raíz y tardaría más.

**4 ms, el saludo de QUIC (capítulo 10).** El cliente abre una conexión QUIC al puerto 4433 de `203.0.113.10` con ALPN (*Application-Layer Protocol Negotiation*, la negociación del protocolo de aplicación) `chat`. Su primer datagrama es un **Initial** con el ClientHello de TLS 1.3, rellenado hasta **1.200 B** (el mínimo que exige QUIC, para dificultar ataques de amplificación). Es un paquete UDP de origen `192.168.1.23:52814`.

**IP y NAT (capítulos 4 y 12).** El paquete cruza **dos** traducciones. El router de la casa lo reescribe con origen `100.64.13.58:52814` (NAT 1). El CGNAT de Fibra Ejemplo lo reescribe como `198.51.100.130:30221` (NAT 2). Cada router resta 1 del TTL, recalcula la suma de verificación de IP y empaqueta el datagrama en una **trama nueva**, con MAC distintas en cada enlace (capítulo 3). Esas son las «direcciones que cambian»: lo único que viaja intacto de punta a punta es la carga de UDP, y aun esa tiene sumas recalculadas.

**El camino por la troncal (capítulo 5).** Del CGNAT el paquete llega a `R-B` (`10.255.0.8`), el router del barrio Bellavista. Su tabla de reenvío dice «a C, por P»; `R-P` lo manda a `R-C` por la avenida de 3 km, y de `R-C` pasa al IX-CE, el punto de intercambio, donde Fibra Ejemplo (AS64500) y Nube Ejemplo (AS64501) hacen *peering* (capítulo 6). Del IX-CE al centro de datos hay unos 1.000 km de fibra: 5 ms de ida (capítulo 2). Son los ocho saltos del `traceroute` de arriba: el paquete llega con el TTL en 57.

**14 ms, el servidor responde.** Llegó a los 14 ms (4 ms de DNS más 10 ms de ida). El servidor contesta con su Initial y su Handshake: el ServerHello, el certificado de prueba y el Finished. Vuelve por el mismo camino de regreso, entra por el CGNAT con destino `198.51.100.130:30221`, que la tabla del NAT devuelve a `100.64.13.58:52814`, y el router de la casa la devuelve a `192.168.1.23:52814`. Llega a los **24 ms**: un RTT completo.

**24 ms, el primer mensaje.** El cliente completa el saludo y, en el mismo datagrama, envía «hola». El texto va cifrado **dos veces**: con la clave que comparten A y B, que el servidor no conoce (el cifrado de extremo a extremo del capítulo 10, con la opción `--clave` y Fernet: los 4 B de «hola» se convierten en un texto de 100 B, y el cliente añade el salto de línea que cierra el mensaje), y después QUIC cifra el paquete entero con las claves de la conexión A-servidor. El servidor lo recibe a los **34 ms**, lo descifra de la capa QUIC, no del extremo a extremo, y lo reenvía por la conexión QUIC que B tiene abierta con él (el RTT de B al servidor es de 40 ms: llega a B a los 54 ms). B recibe una línea `[198.51.100.130:30221] <texto cifrado>`: el servidor le antepone la dirección de origen que él ve. Lo que llega a A a los **44 ms** es un ACK (*acknowledgment*, acuse de recibo) de QUIC (el chat v4 no tiene confirmación propia) de 32 B, que el transporte envía solo.

*Diagrama: **El viaje de un mensaje.** Cinco participantes: portátil, router de la casa, la red de Fibra Ejemplo con el CGNAT (*Carrier-Grade NAT*), el resolvedor y el servidor. A los 0 ms, la consulta DNS; a los 4 ms, el QUIC Initial que cruza los dos NAT; a los 14 ms llega al servidor; a los 24 ms vuelve la respuesta y sale «hola»; a los 34 ms llega, y a los 44 ms vuelve un ACK de QUIC. Abajo, el reenvío a B, que el servidor no puede leer.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/14-medir-la-red.html#14-diagrama-6))

La cuenta de tiempo es la del capítulo 10: con un RTT de 20 ms, QUIC llega al primer byte en 2 RTT, 40 ms, frente a 60 ms de TCP con TLS 1.3 y 80 ms de TCP con TLS 1.2; con 0-RTT (reanudar una conexión anterior), 1 RTT, 20 ms. Agrega los 4 ms de DNS y salen los 44 ms del diagrama.

*Diagrama: **Viajes de ida y vuelta hasta el primer byte (RTT 20 ms, sin DNS).** TCP con TLS 1.2 necesita 4 RTT (80 ms); con TLS 1.3, 3 (60 ms); QUIC, 2 (40 ms) y QUIC con 0-RTT, 1 (20 ms). Cada recuadro es una ida y vuelta.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/14-medir-la-red.html#14-diagrama-7))

> **Laboratorio interactivo: El viaje completo de un mensaje del chat: avanza por DNS, QUIC, IP, enlace y NAT, con cada cabecera que se agrega y se quita**
>
> Elige un paso (de la consulta DNS al segundo mensaje) y mueve el control de enlaces para seguir el paquete del portátil al servidor. En cada enlace mira las cuatro cabeceras: la aplicación o QUIC, UDP, IP y Ethernet. Fíjate en cuándo cambia el origen (en el router de la casa y en el CGNAT), cómo baja el TTL y que las MAC son distintas en cada enlace. Con la respuesta pasa al revés.
>
> Los valores son los del juguete del curso: el portátil 192.168.1.23 (MAC 02:00:00:00:00:23), el router de la casa 192.168.1.1, el CGNAT de Fibra Ejemplo, la troncal R-B, R-P y R-C, el IX-CE y Nube Ejemplo, con RTT de 20 ms al servidor y 4 ms al resolvedor con la caché caliente. El texto cifrado con Fernet de «hola» mide 100 B (el programa del capítulo 10). Los identificadores de conexión de 8 B, el número de paquete de 2 B y las MAC de los enlaces intermedios son de ejemplo. Un enlace es el tramo entre dos equipos consecutivos: el 0 va del portátil al router de la casa y el 7, del router de borde al servidor.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/14-medir-la-red.html#14-lab-2

**El cierre: la versión 5 (capítulo 12).** Con WebRTC, el servidor del chat solo señaliza. A y B se pasan sus candidatos por él y ICE (*Interactive Connectivity Establishment*) prueba parejas. En el ejemplo de este curso B es simétrico, así que el chat v5 usaría TURN (`203.0.113.20`, en el mismo centro de datos) y el camino sería igual de largo; solo con NAT de cono (o con IPv6) los mensajes irían **directo** de A a B, cifrados con DTLS (*Datagram Transport Layer Security*) entre ellos, y se evitaría el desvío de 30 ms por el servidor (10 ms de A al servidor y 20 de este a B, de ida). Aun así, A y B pagan lo que antes pagaba el servidor: la perforación, la prueba de candidatos y el TURN de respaldo.

Mirado de punta a punta, el chat usa casi todo el curso: sockets y puertos (capítulo 1), las demoras y el RTT (2), tramas, MAC y ARP (3), IP, el TTL y el prefijo más largo (4), OSPF en la troncal (5), BGP en el intercambio (6), la confiabilidad numerada que QUIC ha heredado de la del capítulo 7, el control de flujo y de congestión (8 y 9), QUIC (10), DNS (11), NAT (12) y los routers (13). Ninguna capa es opcional, y cualquier lentitud tiene una causa en alguna de ellas; medir es saber en cuál.

> **Un caso real.** Un operador FTTH de la región recibió reclamos de que «Internet va lenta de noche» en un barrio. Las pruebas de velocidad desde las casas daban la mitad de lo contratado entre las 8 y las 11 de la noche, y `traceroute` mostraba un salto con RTT de 80 ms justo en el enlace hacia un proveedor de tránsito, y el RTT seguía alto en todos los saltos siguientes. Eso, y no un solo salto aislado, es lo que indica un enlace saturado. Una captura pasiva en el enlace mostró retransmisiones y colas llenas en la hora pico: el operador tenía un enlace de tránsito al 95 % de uso (con la cola M/M/1 del capítulo 2, retardos de decenas de milisegundos). La solución fue contratar más capacidad en ese enlace y repartir parte del tráfico por otro tránsito.

> **En la práctica.** **Antes de culpar a la red, sabe qué midió cada herramienta.** `ping` mide ICMP, no tu aplicación. `traceroute` ve la ida, no la vuelta, y un salto con RTT alto aislado casi nunca importa. Una prueba de velocidad mide el camino a su servidor, y tu Wi-Fi cuenta. Para un problema serio, junta una medición activa (el RTT y su variación, cada minuto durante un día) con una pasiva (una captura del momento del fallo) y compara.

## La idea clave

Una medición solo vale si sabes **qué mide de verdad**. El `ping` y el `traceroute` usan ICMP, que los routers contestan con baja prioridad; `traceroute` ve solo el camino de ida, y con ECMP puede mezclar rutas. Para estimar la capacidad, el **par de paquetes** convierte la separación de llegada en L/C y se lee con la moda de muchos pares. Una **captura** copia el tráfico real con un filtro dentro del núcleo, y las plataformas públicas (RIPE Atlas, los colectores de rutas) muestran Internet desde muchos puntos a la vez. Y un mensaje del chat, recorrido de punta a punta, reúne el curso: un DNS de 4 ms, un saludo de QUIC de un RTT, dos NAT que reescriben el origen, un TTL que baja en cada router y un ACK de QUIC que llega a los 44 ms.

## Pruébate

### Pruébate

- **¿Por qué un salto de `traceroute` con RTT de 80 ms y los siguientes con 6 ms no indica un problema en la red?**
  Respuesta: Porque el router contesta el ICMP con su procesador, por la vía lenta, y puede tardar o limitarlo, pero reenvía los paquetes de datos con el hardware sin esa demora. Una congestión real se vería en ese salto y en todos los siguientes.
- **Dos paquetes de 1.500 B llegan separados 120 µs. ¿Qué capacidad tiene el cuello de botella?**
  Respuesta: C = L/Δ = 12.000 bits ÷ 120 µs = 100 Mbps.
- **¿Por qué `traceroute` puede mostrar un camino que ningún paquete siguió?**
  Respuesta: Porque con ECMP cada sonda cambia el puerto y por tanto el hash, y cada una puede ir por una ruta distinta; la lista mezcla saltos de rutas distintas. Paris traceroute mantiene fijos los campos del hash.
- **¿Cuál es la diferencia entre un filtro de captura y uno de visualización?**
  Respuesta: El de captura (BPF, `udp port 53`) se aplica antes de guardar y lo que descarta se pierde; el de visualización (`udp.port == 53`) solo oculta lo ya capturado.
- **En el viaje del mensaje, ¿cuánto tarda el ACK de QUIC en llegar a A y de qué se compone?**
  Respuesta: 44 ms: 4 ms del DNS con la caché caliente, 20 ms del saludo de QUIC (1 RTT) y 20 ms del mensaje y su ACK (otro RTT).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la medición de una red con *tomography* o el método de `pathchar` para estimar la capacidad de cada salto?
   Pista: busca «pathchar Jacobson per-hop capacity estimation».
2. ¿Qué diferencia hay entre el muestreo de paquetes (sFlow) y el registro de flujos exacto (IPFIX, *IP Flow Information Export*), y cómo afecta cada uno a la precisión de lo que ves?
   Pista: busca «sFlow vs IPFIX sampling accuracy».
3. ¿Qué mide el protocolo TWAMP (*Two-Way Active Measurement Protocol*) y por qué los operadores lo prefieren a `ping`?
   Pista: busca «TWAMP [RFC 5357](https://www.rfc-editor.org/rfc/rfc5357) two-way active measurement protocol».
4. ¿Cómo mide `iperf3` el ancho de banda, y por qué el resultado cambia con el número de conexiones en paralelo (`-P`) y con TCP frente a UDP?
   Pista: busca «iperf3 parallel streams UDP vs TCP».
5. ¿Qué es la sincronización de relojes y por qué NTP no alcanza para medir el retardo en un solo sentido?
   Pista: busca «one-way delay measurement clock synchronization PTP».
6. ¿Qué muestran los mapas públicos de latencia y qué problemas tienen sus datos?
   Pista: busca «internet measurement bias RIPE Atlas probe distribution».

## Para saber más

### Para saber más

- [RIPE Atlas](https://atlas.ripe.net/) · la plataforma de sondas, con mediciones públicas, en inglés
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) · captura, filtros y disección, en inglés
- [RIPEstat](https://stat.ripe.net/) · consulta de prefijos, sistemas autónomos y rutas vistas por los colectores, en inglés
- [Measurement Lab (M-Lab)](https://www.measurementlab.net/) · plataforma abierta con la prueba NDT y sus datos, en inglés
- [RFC 9000: QUIC, un transporte multiplexado y seguro sobre UDP](https://www.rfc-editor.org/rfc/rfc9000) · el saludo que recorrimos, en inglés
