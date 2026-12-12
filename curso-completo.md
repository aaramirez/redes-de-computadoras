# Redes de computadoras

> Internet por dentro, a nivel universitario: *sockets*, Ethernet, IP, enrutamiento con Dijkstra, Bellman-Ford y BGP, TCP y el control de congestión, QUIC, DNS, NAT y redes definidas por software, con simuladores de paquetes y prácticas con herramientas públicas.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/redes-de-computadoras/

---

# Tabla de contenido

*Los 14 capítulos con sus secciones, sus laboratorios y sus prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/redes-de-computadoras/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · Hablar por la red

Qué le pide un programa a la red y con qué números se mide lo que recibe.

### 01. Un chat con un *socket*: la red vista desde el programa

La API de *sockets*, el modelo cliente-servidor y la primera versión del chat que recorre el curso.

- Qué ve un programa de la red: un descriptor que se lee y se escribe
- La API de *sockets* de Berkeley (1983): `socket`, `bind`, `listen`, `accept`, `connect`
- Puertos y la pareja de direcciones que identifica una conexión
- Flujo de bytes o datagramas: `SOCK_STREAM` frente a `SOCK_DGRAM`
- El chat, versión 1: un servidor que atiende a varios clientes
- Atender muchas conexiones: hilos, `select`, `epoll` y el problema C10K (los modelos de concurrencia a fondo están en Backend y APIs)
- Lo que el *socket* esconde: todo lo que sigue en el curso

**Laboratorios**

- Dos terminales simuladas en la página: escribe en el cliente y mira cada llamada al sistema y cada byte que llega al servidor
- Conecta diez clientes al chat y compara un servidor con un hilo por cliente y uno con `select`

**Prácticas**

- Con `ss -tan` (Linux), `netstat -an` (Windows) o `lsof -i` (macOS), lista las conexiones abiertas de tu computador mientras navegas. Qué observar: cada conexión es una pareja de direcciones y puertos, y el puerto local cambia en cada una

**La idea clave:** Una conexión es una pareja de extremos (dirección y puerto de cada lado); todo lo demás de la red trabaja para que esos dos extremos se hablen.

### 02. Capas, el principio de extremo a extremo y los números de una red

Por qué Internet está hecha en capas y cómo se miden el retardo, el rendimiento y la pérdida.

- Las capas como contrato: encapsulación y cabeceras (la explicación con analogías está en Cómo funciona un telco)
- El principio de extremo a extremo (Saltzer, Reed y Clark, 1984) y la cintura delgada de IP
- Conmutación de circuitos y de paquetes: multiplexación estadística
- Las cuatro demoras: procesamiento, cola, transmisión y propagación
- Rendimiento, cuello de botella y el producto ancho de banda por retardo
- Colas: la intensidad de tráfico, la ley de Little y por qué el retardo explota cerca del 100 %
- Pérdida: búferes llenos y bits dañados

**Laboratorios**

- Un enlace entre dos nodos: cambia el ancho de banda, la distancia y el tamaño del paquete, y mira la transmisión y la propagación por separado en un diagrama espacio-tiempo
- Una cola con llegadas al azar: sube la carga de 10 % a 99 % y mira la curva del retardo medio

**Prácticas**

- Haz `ping` a un servidor de tu ciudad y a uno de otro continente. Qué observar: la diferencia de tiempos es casi toda propagación, unos 5 ms por cada 1000 km de fibra

**La idea clave:** El retardo de un paquete es la suma de cuatro demoras, y la de cola crece sin límite cuando la carga se acerca a la capacidad.

## Parte 2 · De un enlace a Internet

Cómo viaja una trama por un cable compartido y cómo un paquete encuentra su camino entre miles de redes.

### 03. La capa de enlace: tramas, acceso al medio y switches

Detectar errores, compartir un medio, aprender direcciones y evitar bucles en una red local.

- Entramado y detección de errores: paridad, suma de verificación y CRC (la matemática de los códigos está en Teoría de la información)
- Acceso múltiple: ALOHA puro y ranurado, y su eficiencia máxima de 1/(2e) y 1/e
- CSMA/CD y el Ethernet clásico; CSMA/CA en el inalámbrico (el Wi-Fi y la radio están en Cómo funciona un telco)
- Direcciones MAC y ARP
- El switch que aprende: la tabla de reenvío y la inundación
- Bucles y el árbol de expansión (STP): el algoritmo de Radia Perlman
- VLAN y el diseño de una red local

**Laboratorios**

- ALOHA ranurado: cambia el número de estaciones y la probabilidad de transmitir, y compara el rendimiento medido con la curva Np(1-p)^(N-1)
- Una red de switches: envía tramas y mira cómo se llenan las tablas; agrega un enlace que forma un bucle y activa STP

**Prácticas**

- Muestra la tabla ARP con `ip neigh` (Linux) o `arp -a` (Windows y macOS) y captura con Wireshark una petición ARP de tu propio equipo. Qué observar: la petición va a la dirección de difusión y la respuesta vuelve solo a ti

**La idea clave:** Un switch aprende dónde está cada dirección mirando el origen de las tramas que recibe; lo que no sabe, lo inunda.

### 04. IP: datagramas, direcciones y el prefijo más largo

La cabecera de IPv4 e IPv6, CIDR, la búsqueda del prefijo más largo, ICMP y la fragmentación.

- El servicio de IP: datagramas sin garantías, del mejor esfuerzo
- La cabecera IPv4 campo por campo: TTL, protocolo, suma de verificación
- CIDR y la agregación de rutas (el cálculo de subredes paso a paso está en el apéndice de Cómo funciona un telco)
- La búsqueda del prefijo más largo con un trie binario
- Fragmentación, MTU y el descubrimiento de la MTU del camino
- ICMP: los mensajes de error y cómo `traceroute` aprovecha el TTL
- IPv6: la cabecera simplificada, las cabeceras de extensión y la autoconfiguración
- DHCP en una línea y por qué IPv6 casi no lo necesita

**Laboratorios**

- Una tabla de reenvío con prefijos solapados: escribe una dirección y mira el recorrido por el trie hasta el prefijo más largo
- Fragmentación: cambia la MTU de cada enlace del camino y mira cómo se parte y se reensambla un datagrama

**Prácticas**

- Corre `traceroute` (Linux y macOS) o `tracert` (Windows) hacia un sitio lejano. Qué observar: cada línea es un router que descartó tu paquete al llegar el TTL a cero y te avisó por ICMP

**La idea clave:** Reenviar es buscar el prefijo más largo que coincide con el destino; agregar prefijos es lo que hace que la tabla de Internet quepa en un router.

### 05. Enrutamiento dentro de una red: estado de enlace y vector distancia

Dijkstra en OSPF, Bellman-Ford distribuido en RIP y lo que pasa cuando un enlace se cae.

- El problema: caminos mínimos calculados por muchos routers a la vez (Dijkstra y Bellman-Ford como algoritmos están en Algoritmos)
- Estado de enlace: inundar la topología y correr Dijkstra en cada router (OSPF, IS-IS)
- Vector distancia: Bellman-Ford distribuido y asíncrono (RIP)
- La cuenta al infinito y sus remedios: horizonte dividido y envenenamiento en reversa
- Convergencia, bucles transitorios y oscilaciones con costos que dependen de la carga
- Jerarquía: áreas y por qué una sola red plana no escala

**Laboratorios**

- Una red de routers que dibujas: cambia el costo de un enlace y mira la ejecución de Dijkstra paso a paso en el router que elijas
- Vector distancia: corta un enlace y mira la cuenta al infinito ronda por ronda; activa el horizonte dividido y compara

**La idea clave:** Estado de enlace comparte el mapa y cada uno calcula; vector distancia comparte las conclusiones y cada uno confía en sus vecinos.

### 06. BGP: el enrutamiento entre las redes que forman Internet

Sistemas autónomos, políticas de negocio, el vector de caminos y los incidentes que vienen de un anuncio equivocado.

- Sistemas autónomos y la jerarquía de Internet: tránsito, *peering* y puntos de intercambio
- Vector de caminos: cómo el `AS_PATH` evita los bucles
- El proceso de decisión de BGP y sus atributos
- Las políticas de Gao y Rexford: clientes, pares y proveedores, y por qué así converge
- iBGP y eBGP: llevar las rutas externas dentro de la red
- Secuestro de prefijos y fugas de rutas: incidentes reales y RPKI como defensa
- La relación comercial entre operadores está en Cómo funciona un telco

**Laboratorios**

- Un Internet de diez sistemas autónomos: cambia las relaciones (cliente, par, proveedor) y mira qué caminos se anuncian y cuáles se eligen
- Secuestro de prefijo: un sistema autónomo anuncia un prefijo más específico ajeno; mira cuánto tráfico desvía y qué cambia con RPKI

**Prácticas**

- Busca tu dirección pública en un explorador público de BGP (bgp.tools o RIPEstat) y mira el prefijo y el sistema autónomo que la anuncia. Qué observar: los caminos de sistemas autónomos hasta tu operador y cuántos vecinos tiene

**La idea clave:** En BGP, el camino elegido no es el más corto sino el que permite la política de negocio de cada red.

## Parte 3 · Transporte

Cómo se construye una conversación confiable y justa sobre una red que pierde, desordena y se congestiona.

### 07. Transporte confiable sobre una red que pierde

UDP, la suma de verificación y los protocolos de transferencia confiable, de parar y esperar a la repetición selectiva.

- UDP: multiplexar por puerto y nada más
- Construir la confiabilidad: acuses, temporizadores y números de secuencia
- Parar y esperar y su utilización: por qué es lento en un enlace largo
- *Pipelining*: retroceso N (*Go-Back-N*) y repetición selectiva
- El tamaño de la ventana y el espacio de números de secuencia
- El chat, versión 2: mensajes que no se pierden sobre UDP

**Laboratorios**

- Protocolos de ventana animados: cambia la pérdida, el retardo y el tamaño de ventana, y compara parar y esperar, *Go-Back-N* y repetición selectiva
- Calcula la utilización del emisor con la fórmula y compruébala en el simulador para un enlace satelital

**La idea clave:** La confiabilidad se construye con tres piezas: numerar, confirmar y retransmitir lo que no se confirmó a tiempo.

### 08. TCP: conexión, ventanas y temporizadores

El saludo de tres vías, la máquina de estados, el control de flujo y cómo TCP estima el tiempo de ida y vuelta.

- El segmento TCP: números de secuencia en bytes y acuses acumulativos
- El saludo de tres vías y el cierre, con la máquina de estados completa
- Control de flujo: la ventana del receptor
- Estimar el RTT y el temporizador: el algoritmo de Jacobson y Karels
- Retransmisión rápida con tres acuses duplicados y SACK
- Nagle, acuses retardados y por qué a veces se apagan
- El chat, versión 3: de vuelta a TCP y por qué casi nadie reescribe la confiabilidad

**Laboratorios**

- La máquina de estados de TCP: provoca un cierre simultáneo o una pérdida en el saludo y mira las transiciones
- El estimador del RTT: inyecta retardos con ruido y mira cómo se ajustan el promedio, la desviación y el temporizador

**Prácticas**

- Captura con Wireshark la apertura de una página y usa «Seguir flujo TCP» y la gráfica de números de secuencia. Qué observar: el saludo de tres vías, los acuses acumulativos y si hubo retransmisiones

**La idea clave:** El temporizador de retransmisión se ajusta a la red midiendo el RTT y su variación, no con un valor fijo.

### 09. Control de congestión: compartir una red sin colapsarla

AIMD y la demostración de Chiu y Jain, arranque lento, Reno, CUBIC y BBR.

- El colapso por congestión de 1986 y la respuesta de Van Jacobson
- La ventana de congestión y el arranque lento
- AIMD y la demostración de Chiu y Jain: por qué converge a un reparto justo
- TCP Reno y la fórmula del rendimiento con pérdida: proporcional a 1/(RTT·√p)
- CUBIC: crecer según el tiempo y no según el RTT
- BBR: medir el ancho de banda y el RTT en lugar de esperar pérdidas
- La cola del router: *drop-tail*, RED, CoDel y el *bufferbloat*
- ECN y justicia entre flujos: avisar sin descartar, y qué pasa cuando una aplicación abre muchas conexiones

**Laboratorios**

- El diagrama de Chiu y Jain: dos flujos en el plano, aplica AIMD, AIAD o MIMD y mira cuál llega a la línea de justicia
- La ventana de congestión en el tiempo: compara Reno, CUBIC y BBR en un enlace con búfer grande y con pérdida aleatoria
- *Bufferbloat*: agranda el búfer del router y mira cómo sube el retardo de un `ping` mientras corre una descarga; activa CoDel y compara

**Prácticas**

- Mide una descarga grande con `curl -o /dev/null -w` (o `curl.exe` en Windows) desde un servidor cercano y desde uno lejano. Qué observar: con el mismo ancho de banda, el RTT largo tarda más en llegar a la velocidad máxima

**La idea clave:** Subir de a poco y bajar a la mitad: AIMD es lo que permite que millones de conexiones compartan Internet sin coordinarse.

### 10. QUIC y HTTP por debajo: del bloqueo en la cabeza de la fila al transporte cifrado

Cómo HTTP/1.1, HTTP/2 y HTTP/3 usan el transporte, y por qué QUIC se construyó sobre UDP con el cifrado dentro.

- HTTP visto desde el transporte: conexiones, persistencia y *pipelining* (los métodos, las cabeceras y la caché están en Backend y APIs)
- HTTP/2: muchos flujos en una conexión y el bloqueo en la cabeza de la fila de TCP
- QUIC: flujos independientes, conexión en 1-RTT y 0-RTT, migración de conexión
- TLS 1.3 dentro de QUIC (cómo funciona el saludo y su criptografía está en Criptografía)
- Por qué sobre UDP: la osificación de Internet y los *middleboxes*
- HTTP/3 y el control de congestión en el espacio de usuario
- El chat, versión 4: cifrado de extremo a extremo sobre QUIC

**Laboratorios**

- Tres recursos por la misma conexión con una pérdida: compara HTTP/1.1, HTTP/2 sobre TCP y HTTP/3 sobre QUIC en una línea de tiempo
- Cuenta los viajes de ida y vuelta hasta el primer byte con TCP+TLS 1.2, TCP+TLS 1.3, QUIC y QUIC 0-RTT, y cambia el RTT

**Prácticas**

- Pide la misma página con `curl --http2` y `curl --http3` (si tu versión lo trae) o mira la columna «Protocolo» en las herramientas de desarrollo del navegador. Qué observar: qué sitios responden con h3 y cuántos milisegundos tarda la conexión en cada caso

**La idea clave:** Los flujos independientes deben tener pérdidas independientes; por eso el transporte moderno los separa dentro de una sola conexión.

## Parte 4 · Los servicios y la red programable

Los nombres, las direcciones privadas, la conexión de par a par y una red que se programa como software.

### 11. DNS a fondo: una base de datos distribuida y jerárquica

La jerarquía de zonas, la resolución iterativa, las cachés con TTL, el *anycast* y la seguridad del DNS.

- Por qué un archivo de nombres no escala: el diseño de Mockapetris (1983)
- Zonas, delegación y servidores autoritativos
- Resolución iterativa y recursiva, paso a paso desde la raíz
- Registros: A, AAAA, CNAME, MX, NS, TXT y SRV
- Cachés, TTL y el costo de cambiar un registro
- *Anycast*: trece nombres de raíz y cientos de servidores
- Envenenamiento de caché, el ataque de Kaminsky y DNSSEC (las firmas están en Criptografía)
- DNS sobre HTTPS y sobre TLS: privacidad y quién ve tus consultas

**Laboratorios**

- Un resolvedor animado: escribe un nombre y mira cada consulta desde la raíz hasta el autoritativo, con la caché que se va llenando
- Cambia el TTL de un registro y simula un cambio de dirección: mira cuánto tardan los clientes en ver la nueva

**Prácticas**

- Corre `dig +trace` con un dominio que conozcas (en Windows, `nslookup` con `set debug`, o `Resolve-DnsName`). Qué observar: la delegación de la raíz al dominio de primer nivel y al autoritativo, y el TTL de cada respuesta

**La idea clave:** Jerarquía para delegar y caché para escalar: el DNS responde miles de millones de consultas porque casi ninguna llega a la raíz.

### 12. NAT y redes de par a par: hablar sin servidor en el medio

Cómo funciona un NAT, cómo se atraviesa con STUN, TURN e ICE, y cómo una DHT encuentra a los pares.

- NAT: traducir direcciones y puertos, y la tabla de traducción
- Tipos de NAT y por qué el de doble capa del operador complica todo
- Atravesar el NAT: perforación de agujeros con UDP, STUN y TURN
- ICE y WebRTC: probar candidatos hasta encontrar un camino
- Redes superpuestas y tablas de *hash* distribuidas: Kademlia y la distancia XOR
- El chat, versión 5: de par a par en el navegador con WebRTC
- Lo que no se resuelve aquí: replicación y consenso están en Sistemas distribuidos

**Laboratorios**

- Dos pares detrás de NAT distintos: elige el tipo de cada NAT y mira si la perforación con STUN funciona o hace falta TURN
- Kademlia: busca una clave en una red de 64 nodos y mira cómo cada salto reduce a la mitad la distancia XOR

**Prácticas**

- Compara la dirección de tu interfaz (`ip addr`, `ipconfig` o `ifconfig`) con la que te muestra un servicio de «cuál es mi IP». Qué observar: si son distintas, estás detrás de un NAT; si la pública está en 100.64.0.0/10, tu operador usa NAT de doble capa

**La idea clave:** Un NAT solo deja entrar lo que respondió a algo que salió; atravesarlo es lograr que ambos lados salgan a la vez.

### 13. El router por dentro y las redes definidas por software

Cómo un router reenvía millones de paquetes por segundo, y cómo SDN, OpenFlow y P4 convierten la red en un programa.

- El router por dentro: puertos, matriz de conmutación, búsqueda en TCAM y bloqueo en la cabeza de la fila
- Plano de control y plano de datos: calcular rutas despacio, reenviar a la velocidad del hardware
- Planificación de colas: FIFO, prioridad, *round robin* ponderado y *fair queuing* (la calidad de servicio del operador está en Cómo funciona un telco)
- SDN: un controlador lógicamente centralizado y la abstracción coincidencia-acción de OpenFlow
- P4: programar el plano de datos y definir tus propias cabeceras
- Redes de centros de datos: topologías Clos, ECMP y balanceo de carga
- Virtualización de redes: túneles VXLAN y redes superpuestas en la nube (la automatización de la red de un operador está en Cómo funciona un telco)

**Laboratorios**

- Un router con tres entradas y una salida: cambia la planificación (FIFO, prioridad, *fair queuing*) y mira el retardo de cada flujo
- Un controlador SDN en la página: escribe reglas coincidencia-acción para un cortafuegos, un balanceador y un enrutador, y mira los paquetes que cumplen cada una
- Una red Clos de dos niveles: cambia el número de rutas iguales y mira cómo ECMP reparte los flujos y qué pasa al caer un switch

**La idea clave:** Separar el plano de control del de datos: una vista central decide y los switches solo ejecutan tablas de coincidencia y acción.

### 14. Medir la red: ver lo que pasa en Internet

Cómo se mide el retardo, el ancho de banda y los caminos, desde tu computador y desde plataformas públicas, y el chat completo de punta a punta.

- Medir activamente y pasivamente: sondas frente a capturas
- Las trampas de `ping` y `traceroute`: ICMP con baja prioridad, caminos asimétricos y balanceo por flujo
- Medir el ancho de banda: la técnica de pares de paquetes y las pruebas de velocidad
- Captura de paquetes: libpcap, filtros BPF y Wireshark
- Plataformas públicas de medición: RIPE Atlas y los colectores de rutas
- El chat de punta a punta: un mensaje recorrido capa por capa con todo lo del curso

**Laboratorios**

- Pares de paquetes: envía dos paquetes seguidos por un camino con un cuello de botella y estima su capacidad con la separación al llegar
- El viaje completo de un mensaje del chat: avanza paso a paso por DNS, QUIC, IP, enlace y NAT, con cada cabecera que se agrega y se quita

**Prácticas**

- Captura con Wireshark y el filtro `udp.port == 53 or tcp.port == 443` mientras abres un sitio. Qué observar: la consulta DNS, el saludo y el cifrado, en ese orden, y cuánto tarda cada paso
- Abre los resultados públicos de una medición de RIPE Atlas hacia un servidor raíz de DNS. Qué observar: el mismo destino responde desde instancias distintas según el país de la sonda, por *anycast*

**La idea clave:** Una medición solo vale si sabes qué mide de verdad: el camino de ida y el de vuelta no siempre son el mismo.

---

# Un chat con un *socket*: la red vista desde el programa

*Para un programa, la red es un número que se lee y se escribe. Todo lo que hay debajo (rutas, retransmisiones, cables) queda escondido detrás de cuatro llamadas al sistema. Este capítulo empieza por ahí: escribes un chat de verdad, con un servidor y varios clientes, y descubres cuánto trabajo hace la red por ti y cuánto no. Ese chat recorrerá todo el curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/redes-de-computadoras/01-un-chat-con-un-socket.html.

El material de Computación está en proceso de curado: puede tener errores.

## Qué ve un programa de la red: un descriptor que se lee y se escribe

Cuando mandas un mensaje desde un chat, el programa no sabe nada de cables, de routers ni de Internet. Lo que tiene en la mano es un número entero, por ejemplo 4, y dos operaciones: escribir en él y leer de él. Eso es todo. La red es, para el programa, un archivo muy particular.

> **Imagínalo así.** Piensa en una línea telefónica directa entre dos oficinas. Quien trabaja en una oficina levanta el auricular y habla; no sabe si la llamada pasa por un cable de cobre, por una fibra o por un satélite, ni cuántas centrales atraviesa. Solo sabe que lo que dice llega al otro extremo y que lo que el otro dice llega a su oído. El *socket* es ese auricular.

Un **descriptor de archivo** (*file descriptor*, fd) es el número con el que el sistema operativo identifica algo que el programa puede leer o escribir: un archivo, una terminal, una tubería o una conexión de red. El núcleo (*kernel*) guarda detrás de ese número toda la información real. Si quieres ver cómo el sistema operativo reparte esos números y cómo se cruza la frontera entre tu programa y el núcleo, está en [Llamadas al sistema](https://aaramirez.github.io/sistemas-operativos/02-llamadas-al-sistema.html), del curso de Sistemas operativos.

Un **conector** (*socket*) es el descriptor que representa un extremo de una comunicación por la red. Con él, el programa hace cuatro cosas: crea el extremo, lo conecta con otro, envía bytes y recibe bytes. Debajo, el núcleo ejecuta el protocolo de transporte (por ejemplo **TCP**, *Transmission Control Protocol*, protocolo de control de la transmisión), el de red (**IP**, *Internet Protocol*, protocolo de Internet) y maneja la tarjeta de red.

*Diagrama: **La red vista desde un programa.** Arriba, el programa del chat: solo conoce un número (`fd`) y las llamadas `send`, `recv` y `close`. La línea punteada es la frontera de las llamadas al sistema. Debajo, dentro del núcleo, TCP, IP, el controlador y la tarjeta hacen el trabajo que el programa no ve. Las capas se explican con analogías en [Cómo funciona un telco](https://aaramirez.github.io/telco/03-capas.html); aquí se dan por vistas.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/01-un-chat-con-un-socket.html#01-diagrama-1))

Esta forma de esconder la red tiene una virtud enorme: el mismo programa funciona sobre la fibra de tu casa, sobre el Wi-Fi de una cafetería o sobre la red móvil, sin cambiar una línea. Y tiene un costo que el resto del curso va a destapar: el programa no se entera de lo que pasa debajo, y a veces necesita enterarse.

## La API de *sockets* de Berkeley (1983): `socket`, `bind`, `listen`, `accept`, `connect`

Una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) es el conjunto de llamadas que un sistema ofrece a los programas. La de los *sockets* nació en la Universidad de California en Berkeley y se publicó con el sistema 4.2BSD (*Berkeley Software Distribution*), en 1983. Se convirtió en la interfaz estándar de Unix y de Linux, la copió Windows con el nombre de Winsock (*Windows Sockets*, conectores de Windows) y la usan Python, Java, Go, Rust y casi cualquier lenguaje, con pocos cambios.

El modelo que acompaña a la API es **cliente-servidor** (*client-server*): un programa, el **servidor**, está esperando en una dirección conocida; otro, el **cliente**, toma la iniciativa de conectarse. La asimetría importa: el servidor no sabe cuándo ni de dónde vendrá un cliente, y el cliente necesita saber dónde está el servidor. Por eso las llamadas de cada lado son distintas.

| Llamada | La usa | Qué hace |
|---|---|---|
| `socket()` | ambos | Crea un extremo y devuelve su descriptor |
| `bind()` | el servidor | Asocia el *socket* con un puerto local, el «buzón» donde espera |
| `listen()` | el servidor | Marca el *socket* como pasivo: acepta conexiones nuevas |
| `accept()` | el servidor | Se bloquea hasta que llega un cliente y devuelve un *socket* **nuevo** para esa conexión |
| `connect()` | el cliente | Pide la conexión a una dirección y un puerto, y regresa cuando se estableció |
| `send()` / `recv()` | ambos | Envían y reciben bytes por una conexión establecida |
| `close()` | ambos | Cierra el extremo |

Fíjate en una sutileza que confunde a casi todo el mundo la primera vez: `accept` devuelve un *socket* distinto del que escucha. El *socket* de escucha sigue en su puerto, esperando más clientes; cada conexión aceptada tiene su propio descriptor.

*Diagrama: **Las llamadas de sockets, en orden.** El servidor del chat prepara su extremo (①–③) y se queda esperando en `accept` (④). El cliente crea el suyo (⑤) y llama a `connect` (⑥): el núcleo hace el saludo de tres vías (SYN, *synchronize*; ACK, *acknowledgement*, acuse de recibo: SYN, SYN + ACK, ACK), que se explica en el capítulo 8, y `accept` devuelve un descriptor nuevo. Luego `send` y `recv` mueven bytes, y `close` termina con un `recv` de cero bytes en el otro extremo.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/01-un-chat-con-un-socket.html#01-diagrama-2))

Con esto ya se puede escribir en Python el esqueleto de un servidor. Python expone la misma API casi sin cambios, en el módulo `socket` de su biblioteca estándar:

```
import socket

servidor = socket.socket(socket.AF_INET, socket.SOCK_STREAM)  # ① crea el extremo
servidor.bind(("127.0.0.1", 5050))                            # ② lo ata al puerto 5050
servidor.listen()                                             # ③ acepta conexiones
conexion, direccion = servidor.accept()                       # ④ espera a un cliente
print("llegó", direccion)                                     # ('127.0.0.1', 50061)
datos = conexion.recv(4096)                                   # hasta 4096 bytes
conexion.sendall(datos)                                       # los devuelve (eco)
conexion.close()
```

`AF_INET` significa «direcciones IPv4» (*Internet Protocol version 4*, versión 4 del protocolo de Internet) y `SOCK_STREAM` significa «un flujo de bytes confiable», que es TCP. Si todavía no has visto qué es una dirección IP o un puerto, la siguiente sección los explica.

## Puertos y la pareja de direcciones que identifica una conexión

Una dirección IP identifica un equipo (más precisamente, una interfaz de red). Pero en un equipo corren decenas de programas con conexiones abiertas a la vez: el navegador, el correo, el chat. ¿A cuál de ellos va cada paquete que llega? Para eso existen los **puertos** (*ports*): un número de 16 bits (de 0 a 65.535) que el protocolo de transporte agrega a cada paquete para repartirlos entre los programas.

> **Imagínalo así.** La dirección IP es la dirección de un edificio de oficinas; el puerto es el número de la oficina. El mensajero deja el sobre en la portería del edificio, y alguien lo lleva a la oficina que dice el sobre. Un edificio puede tener 65.536 oficinas.

Los puertos se reparten por costumbre y por reglas de la IANA (*Internet Assigned Numbers Authority*, autoridad de asignación de números de Internet):

- **Puertos bien conocidos** (*well-known*), de 0 a 1.023: los servicios estándar, como el 80 de HTTP (*Hypertext Transfer Protocol*), el 443 de HTTPS (*HTTP Secure*) o el 53 de DNS (*Domain Name System*, sistema de nombres de dominio). En sistemas Unix, abrirlos exige privilegios.
- **Puertos registrados**, de 1.024 a 49.151: aplicaciones concretas. El 5050 del chat de este curso es uno de estos; lo elegimos porque no choca con servicios comunes.
- **Puertos efímeros** (*ephemeral*), el resto: el cliente no elige el suyo; el sistema le asigna uno libre al llamar a `connect`. El intervalo cambia con el sistema (el de la IANA es de 49.152 a 65.535, y Linux usa por omisión de 32.768 a 60.999).

La consecuencia importante es esta: **una conexión no se identifica por un puerto, sino por cuatro valores**: la dirección y el puerto de origen, y la dirección y el puerto de destino. Es lo que se llama la **cuádrupla** (*four-tuple*, a veces *5-tuple* si se cuenta el protocolo). Mientras la cuádrupla sea distinta, dos conexiones pueden coexistir aunque compartan tres de los cuatro valores.

*Diagrama: **Tres conexiones, un solo puerto de servidor.** El servidor del chat (`203.0.113.10`, puerto 5050) recibe dos conexiones del extremo A, que el servidor ve como `198.51.100.130` con puertos de origen distintos, y una del extremo B. Las tres comparten el puerto de destino; lo que las distingue es la cuádrupla completa. El socket de escucha es uno solo y es otro objeto distinto de las tres conexiones.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/01-un-chat-con-un-socket.html#01-diagrama-3))

Hay un detalle que el diagrama deja ver sin explicarlo: el extremo A tiene la dirección privada `192.168.1.23` dentro de su casa, pero el servidor lo ve como `198.51.100.130`. Entre una y otra, un equipo del operador traduce las direcciones. Esa traducción (NAT, *Network Address Translation*) rompe una suposición cómoda del modelo cliente-servidor y es el tema del capítulo 12.

### Práctica (en la terminal): Mira las conexiones abiertas de tu computador

Vas a listar las conexiones TCP de tu equipo mientras navegas. Los comandos solo leen: no abren ni cierran nada. Abre antes tres o cuatro pestañas del navegador en sitios distintos.

```
# Windows (PowerShell)
Get-NetTCPConnection -State Established | Select-Object LocalAddress,LocalPort,RemoteAddress,RemotePort | Sort-Object RemoteAddress | Format-Table
netstat -an

# macOS
netstat -an -p tcp
lsof -i -P -n

# Linux
ss -tan
```

1. Corre el primer comando de tu sistema y busca las líneas con estado `ESTABLISHED` (establecida).
2. Anota los puertos remotos: ¿cuántos son 443? Abre una pestaña nueva, vuelve a correr el comando y compara.
3. En `LISTEN` están los *sockets* de escucha: programas de tu equipo que esperan clientes.

**Qué observar:** cada conexión es una pareja de direcciones y puertos. El puerto local es alto y distinto en cada una (el efímero que asignó el sistema), mientras que el puerto remoto se repite (443 para la mayoría de las páginas, porque es HTTPS). Si dos conexiones van al mismo servidor, comparten tres valores de la cuádrupla y se distinguen solo por el puerto local.

## Flujo de bytes o datagramas: `SOCK_STREAM` frente a `SOCK_DGRAM`

La API de *sockets* ofrece dos estilos de comunicación, y escoger uno es la primera decisión de diseño de cualquier programa de red.

**`SOCK_STREAM`** (flujo, *stream*) entrega **un flujo continuo de bytes, en orden y sin pérdidas**. Es lo que ofrece TCP. Para el programa, la conexión se parece a una tubería: lo que entra por un extremo sale por el otro, en el mismo orden. Pero el flujo **no tiene fronteras**: si envías 5 bytes y luego 9, el receptor puede leer 14 de una vez, o 3 y luego 11. TCP no sabe qué es un «mensaje». El que quiera mensajes tiene que marcar dónde termina cada uno; nuestro chat lo hace con un salto de línea.

**`SOCK_DGRAM`** (datagrama, *datagram*) entrega **paquetes sueltos con sus fronteras intactas**, pero sin ninguna garantía. Es lo que ofrece **UDP** (*User Datagram Protocol*, protocolo de datagramas de usuario). Cada `sendto` es un paquete y cada `recvfrom` recibe exactamente uno. Pero un datagrama puede perderse, duplicarse o llegar en otro orden, y el protocolo no avisa.

> **Imagínalo así.** Un flujo es una llamada telefónica: no hay mensajes, hay una conversación continua, y lo que dices llega en el orden en que lo dijiste. Un datagrama es una postal: cada una es una pieza completa e independiente, pero pueden llegar tarde, en otro orden o no llegar.

*Diagrama: **Los mismos tres envíos, vistos por el receptor.** A la izquierda, con `SOCK_STREAM` los 19 bytes son un flujo y el receptor los lee como pueda: aquí, en trozos de 7 y 12. A la derecha, con `SOCK_DGRAM` cada envío llega por separado y con su frontera, si es que llega: el segundo se perdió.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/01-un-chat-con-un-socket.html#01-diagrama-4))

La elección no es de gusto: TCP resuelve la pérdida y el orden por ti, a cambio de latencia y de otros costos que se estudian en los capítulos 8 y 9. UDP te deja todo a ti, y por eso es la base de protocolos que necesitan control fino, como QUIC (se pronuncia como *quick*, «rápido»; capítulo 10), la voz y el juego en línea. Construiremos las dos versiones del chat: este capítulo usa TCP y el capítulo 7 reconstruye la confiabilidad a mano sobre UDP.

El mismo sistema ofrece algo más: `getaddrinfo`, que convierte un nombre como `chat.redes.example` en una o varias direcciones. Cómo funciona esa traducción es el tema del capítulo 11.

## El chat, versión 1: un servidor que atiende a varios clientes

Ya tenemos lo necesario para el chat. Las reglas del protocolo, que es muy simple:

- Cada mensaje es **una línea de texto en UTF-8** (*Unicode Transformation Format*, la forma de codificar el texto en bytes), terminada en `\n`. (Las letras sin tilde ocupan 1 byte y la «ñ» o la «ú», 2.)
- El servidor, por cada línea recibida, la **reenvía a todos los clientes conectados** (incluido el que la envió) con el formato `[ip:puerto] texto`.
- El puerto es el **TCP 5050**. En tu equipo todo corre en `127.0.0.1`; en la historia del curso, el servidor vive en la nube como `chat.redes.example`.

Tendremos **dos usuarios sin nombre**: el extremo A, tu portátil en casa, y el extremo B, un teléfono en la red móvil.

Crea una carpeta de trabajo y un entorno virtual (el entorno aísla las bibliotecas de este curso; la versión 1 no instala ninguna). Primero el servidor, `chat_v1_servidor.py`, con un hilo (*thread*, una línea de ejecución dentro de un programa) por cliente:

```
"""Chat v1, servidor con un hilo por cliente. TCP, puerto 5050."""
import socket
import threading

HOST, PUERTO = "127.0.0.1", 5050
clientes = {}              # socket -> "ip:puerto"
cerrojo = threading.Lock()  # la tabla la tocan varios hilos

def difundir(linea: bytes) -> None:
    with cerrojo:
        for s in list(clientes):
            try:
                s.sendall(linea)
            except OSError:
                pass  # el hilo de ese cliente lo dará de baja

def atender(conexion: socket.socket, direccion) -> None:
    nombre = f"{direccion[0]}:{direccion[1]}"
    with cerrojo:
        clientes[conexion] = nombre
    print("entra", nombre, flush=True)
    try:
        with conexion.makefile("rb") as entrada:  # lee línea por línea
            for linea in entrada:                 # termina cuando el otro cierra
                texto = linea.decode("utf-8", "replace").rstrip("\r\n")
                difundir(f"[{nombre}] {texto}\n".encode("utf-8"))
    except OSError:
        pass
    finally:
        with cerrojo:
            clientes.pop(conexion, None)
        conexion.close()
        print("sale", nombre, flush=True)

def main() -> None:
    servidor = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    servidor.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    servidor.bind((HOST, PUERTO))
    servidor.listen()
    print(f"escuchando en {HOST}:{PUERTO}", flush=True)
    while True:
        conexion, direccion = servidor.accept()
        threading.Thread(target=atender, args=(conexion, direccion), daemon=True).start()

if __name__ == "__main__":
    main()
```

La función `makefile("rb")` es un envoltorio que reparte el flujo de bytes en líneas: es justo la frontera que TCP no da. Ahora el cliente, `chat_v1_cliente.py`. Necesita hacer dos cosas a la vez, leer lo que escribe el usuario y recibir lo que llega del servidor, así que usa un hilo para escuchar:

```
"""Chat v1, cliente. Un hilo escucha al servidor y el principal lee el teclado."""
import socket
import sys
import threading

HOST, PUERTO = "127.0.0.1", 5050

def escuchar(conexion: socket.socket) -> None:
    with conexion.makefile("rb") as entrada:
        for linea in entrada:
            print(linea.decode("utf-8", "replace"), end="", flush=True)
    print("(el servidor cerró la conexión)", flush=True)

def main() -> None:
    host = sys.argv[1] if len(sys.argv) > 1 else HOST
    conexion = socket.create_connection((host, PUERTO))
    print("conectado desde", conexion.getsockname(), flush=True)
    threading.Thread(target=escuchar, args=(conexion,), daemon=True).start()
    try:
        for linea in sys.stdin:                       # una línea por mensaje
            conexion.sendall(linea.rstrip("\r\n").encode("utf-8") + b"\n")
    except KeyboardInterrupt:
        pass
    conexion.shutdown(socket.SHUT_WR)                 # «ya no envío más»
    threading.Event().wait(0.5)                       # deja llegar lo último
    conexion.close()

if __name__ == "__main__":
    main()
```

> **Laboratorio interactivo: Dos terminales simuladas: escribe en el cliente y mira cada llamada al sistema y cada byte que llega al servidor**
>
> Escribe un mensaje y envíalo desde A o desde B. Mira cada `send` del cliente (con sus bytes en hexadecimal), cada `recv` del servidor y el reenvío a los dos clientes. Luego rompe la regla: quita el «\n» (el servidor no reenvía nada, porque para él la línea no está completa), parte el envío en dos `send` (el servidor junta las partes) y escribe una «ñ» (ocupa dos bytes). Cierra A y mira el `recv` de cero bytes.
>
> Cada «send» del cliente es una llamada al sistema; el servidor lee con «recv» lo que haya, sin respetar los envíos, y solo reenvía cuando completa una línea (termina en el byte 0x0A). Prueba una «ñ» (2 bytes en UTF-8), un mensaje sin «\n» (el servidor espera) y un envío partido en dos (el flujo no conserva las fronteras).
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/01-un-chat-con-un-socket.html#01-lab-1

### Práctica (en la terminal): Corre el chat versión 1 en tu equipo

Vas a levantar el servidor y dos clientes en tu propio computador, en `127.0.0.1`. No sale nada a Internet. Necesitas Python 3 y tres terminales. En la primera terminal, crea la carpeta `redes/chat` y el entorno virtual; guarda dentro de ella `chat_v1_servidor.py` y `chat_v1_cliente.py` (el código de arriba) antes de arrancar el servidor:

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force redes/chat
Set-Location redes/chat
python -m venv .venv
.venv\Scripts\Activate.ps1
python chat_v1_servidor.py

# macOS y Linux
mkdir -p redes/chat
cd redes/chat
python3 -m venv .venv
source .venv/bin/activate
python3 chat_v1_servidor.py
```

En la segunda y la tercera terminal (en la misma carpeta, con el entorno activado) corre un cliente en cada una:

```
# Windows (PowerShell)
python chat_v1_cliente.py

# macOS y Linux
python3 chat_v1_cliente.py
```

1. Escribe una línea en el primer cliente y presiona Enter: aparece en los dos con el prefijo `[127.0.0.1:puerto]`.
2. En una cuarta terminal, mira las conexiones del chat.
3. Cierra un cliente (Ctrl+C, o Ctrl+Z y Enter en Windows) y mira el aviso `sale` en el servidor.

```
# Windows (PowerShell)
Get-NetTCPConnection -LocalPort 5050 | Format-Table LocalAddress,LocalPort,RemoteAddress,RemotePort,State

# macOS
netstat -an -p tcp | grep 5050

# Linux
ss -tan | grep 5050
```

**Qué observar:** una línea en estado `LISTEN` (el *socket* de escucha en 5050) y dos conexiones establecidas, cada una vista dos veces: una desde el cliente (puerto local alto, puerto remoto 5050) y otra desde el servidor (puerto local 5050, puerto remoto alto). Son las mismas conexiones desde los dos extremos. Al terminar, detén el servidor con Ctrl+C.

Antes de seguir, una advertencia sobre el servidor: usa un hilo por cliente y cada hilo se queda dormido en `recv` hasta que su cliente escriba. Es la forma más sencilla de pensarlo, y es lo que se hacía en los años 90. La siguiente sección pregunta qué pasa cuando los clientes son miles.

## Atender muchas conexiones: hilos, `select`, `epoll` y el problema C10K (los modelos de concurrencia a fondo están en Backend y APIs)

`accept` y `recv` **se bloquean**: el hilo que las llama se detiene hasta que haya algo. Con un solo cliente no importa. Con dos, el servidor no puede quedarse bloqueado en `recv` esperando al cliente 1 mientras el cliente 2 escribe. Hay tres salidas.

**Un hilo por cliente.** Es la del servidor de arriba. Cada conexión tiene su hilo, y cada hilo se bloquea tranquilo en el suyo. El código es corto y claro, y el núcleo hace el trabajo de elegir a quién despertar. El costo es que cada hilo tiene su propia pila (*stack*, la memoria donde guarda sus llamadas y variables; en Linux se reservan 8 MiB de espacio virtual por omisión) y que el sistema operativo tiene que repartir el procesador entre todos. Los hilos y su costo se explican en [Hilos](https://aaramirez.github.io/sistemas-operativos/04-hilos.html).

**Un hilo con `select`.** Guarda el código siguiente como `chat_v1_select.py`. `select` es una llamada que recibe una lista de *sockets* y se bloquea hasta que **alguno** esté listo para leer; entonces regresa con los que lo están. Un solo hilo atiende a todos:

```
"""Chat v1, servidor con select: un solo hilo atiende a todos los clientes."""
import select
import socket

HOST, PUERTO = "127.0.0.1", 5050

def main() -> None:
    servidor = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    servidor.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    servidor.bind((HOST, PUERTO))
    servidor.listen()
    print(f"escuchando en {HOST}:{PUERTO} (select)", flush=True)
    nombres = {}   # socket -> "ip:puerto"
    pendiente = {}  # socket -> bytes recibidos que aún no forman una línea
    while True:
        listos, _, _ = select.select([servidor, *nombres], [], [])
        for s in listos:
            if s is servidor:
                conexion, direccion = servidor.accept()
                nombres[conexion] = f"{direccion[0]}:{direccion[1]}"
                pendiente[conexion] = b""
                print("entra", nombres[conexion], flush=True)
                continue
            try:
                datos = s.recv(4096)
            except OSError:                     # el otro extremo cortó de golpe (RST)
                datos = b""
            if not datos:                       # el otro extremo cerró
                print("sale", nombres.pop(s), flush=True)
                pendiente.pop(s)
                s.close()
                continue
            pendiente[s] += datos
            while b"\n" in pendiente[s]:        # puede haber 0, 1 o varias líneas
                linea, pendiente[s] = pendiente[s].split(b"\n", 1)
                texto = linea.decode("utf-8", "replace").rstrip("\r")
                salida = f"[{nombres[s]}] {texto}\n".encode("utf-8")
                for otro in list(nombres):
                    try:
                        otro.sendall(salida)
                    except OSError:
                        pass

if __name__ == "__main__":
    main()
```

Mira lo que el código obliga a hacer: como no se puede fiar de que un `recv` traiga una línea entera, el servidor guarda en `pendiente` lo que no ha cerrado, y busca el `\n` él mismo. Es el precio de no dejar que `makefile` lo haga por ti: el control es tuyo. El socket de escucha también está en la lista; que aparezca «listo para leer» significa que hay un cliente esperando en `accept`.

*Diagrama: **Dos servidores para el mismo chat.** A la izquierda, `chat_v1_servidor.py`: el hilo principal acepta y crea un hilo por cliente, y cada hilo duerme en `recv`. A la derecha, `chat_v1_select.py`: un solo hilo pregunta al núcleo cuáles sockets están listos, lee de ellos, reenvía y vuelve a preguntar. Abajo de cada columna, sus ventajas y sus costos.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/01-un-chat-con-un-socket.html#01-diagrama-5))

**Un hilo con `epoll`** (y sus equivalentes). `select` tiene un defecto: en cada llamada le pasas la lista completa y el núcleo la recorre completa, aunque casi todos los clientes estén callados. Con mil clientes y diez listos, revisa mil para devolver diez. Además, en Linux solo admite descriptores de número menor a 1.024. **`epoll`** (Linux) y **`kqueue`** (BSD, *Berkeley Software Distribution*, y macOS) resuelven ambas cosas: registras los *sockets* una sola vez, el núcleo los recuerda y cada espera devuelve únicamente los que están listos. Windows lo hace con otro modelo, los puertos de terminación de E/S (IOCP, *I/O completion ports*). Python los envuelve todos en el módulo `selectors`, que elige el mejor disponible. El capítulo [Entrada y salida](https://aaramirez.github.io/sistemas-operativos/12-entrada-y-salida.html) de Sistemas operativos explica cómo funcionan por dentro, incluido `io_uring`, y cómo usan esto los programas (Node.js, Nginx, `asyncio`) está en [Backend y APIs](https://aaramirez.github.io/backend/temario.html).

*Diagrama: **El costo de preguntar «¿quién está listo?».** Con 5 clientes listos entre 100, 1.000 o 10.000 conexiones, `select` revisa todas en cada llamada y `epoll` devuelve solo los 5. La diferencia crece con el número de conexiones inactivas, que es justo el caso de un chat.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/01-un-chat-con-un-socket.html#01-diagrama-6))

En 1999, Dan Kegel publicó una página que dio nombre al problema: **C10K** (*the C10K problem*), cómo atender **diez mil conexiones simultáneas** con un solo servidor. En ese momento era un reto serio: el modelo de un hilo por cliente y las llamadas `select` no daban para tanto. La solución fue, precisamente, `epoll`, `kqueue` e IOCP, más un cambio de diseño: programar con eventos en lugar de con hilos que esperan. Hoy el reto se subió a un millón de conexiones, pero la lección es la misma.

> **Laboratorio interactivo: Conecta muchos clientes al chat y compara un servidor con un hilo por cliente, uno con `select` y uno con `epoll`**
>
> Mueve el número de clientes de 10 a 10.000 y el porcentaje de los que tienen algo que leer en cada ronda. Mira cuántos hilos y cuánta pila reserva cada diseño, y cuántos descriptores revisa el núcleo en cada espera. Con 1.000 conexiones y 30 % de listos, mira cuánto trabajo extra hace `select`; con 10.000, mira el límite que ya no le permite funcionar.
>
> Modelo: un hilo por cliente reserva 8 MiB de pila virtual cada uno (el valor por omisión de Linux; solo se ocupa lo que se toca). Con select, el núcleo revisa los N descriptores en cada llamada y, en Linux, Python no admite descriptores de número 1.024 o mayor. Con epoll, el costo de cada espera es proporcional a los listos. Con 10 clientes y 30 % de listos hay 3 listos por ronda. Los puntos se dibujan hasta un máximo de 200; el resto de la cuenta se calcula igual.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/01-un-chat-con-un-socket.html#01-lab-2

## Lo que el *socket* esconde: todo lo que sigue en el curso

El chat funciona. Pero al correrlo en tu propio equipo, todo lo difícil queda escondido porque todo es instantáneo y no se pierde nada. Cuando el servidor viva en `chat.redes.example` y el extremo A hable desde su casa a través del operador, cada línea que escribas tendrá que atravesar la red de la casa, la del operador, un punto de intercambio y la red de la nube. En ese viaje cada mensaje pasa por casi todos los temas de este curso.

| Lo que el programa no ve | Dónde se explica |
|---|---|
| Cuánto tarda un mensaje y por qué, y cómo se miden las redes | Capítulo 2 |
| Cómo viaja una trama entre dos equipos de la misma red local | Capítulo 3 |
| Cómo se numeran los equipos y cómo cada router decide el siguiente salto | Capítulos 4, 5 y 6 |
| Cómo se reenvía lo que se perdió, y a qué ritmo se puede enviar | Capítulos 7, 8 y 9 |
| Cómo se cifra, se conecta y se multiplexa todo sobre UDP | Capítulo 10 |
| Cómo se convierte `chat.redes.example` en una dirección | Capítulo 11 |
| Cómo se atraviesan las direcciones privadas y se habla de par a par | Capítulo 12 |
| Cómo reenvía un router y cómo se programa una red | Capítulo 13 |
| Cómo se ve todo esto desde afuera, midiendo | Capítulo 14 |

El programa de este capítulo es optimista a propósito: asume que `send` siempre entrega, que `recv` siempre recibe una línea completa y que el servidor vive en el mismo equipo. Cada versión siguiente del chat agrega lo que quita una de esas suposiciones: la versión 2 reconstruye a mano la confiabilidad sobre UDP, la 3 regresa a TCP y marca los mensajes con su longitud, la 4 usa QUIC y la 5 elimina al servidor con WebRTC (*Web Real-Time Communication*, comunicación web en tiempo real).

> **Un caso real.** Un operador de fibra al hogar (FTTH, *fiber to the home*) de la región tenía un servicio interno que abría un hilo por cada conexión de las herramientas de soporte. Con las pruebas, de unas decenas de usuarios, todo iba bien. Al ponerlo en producción, con muchas sesiones abiertas casi todo el día pero con muy poco tráfico en cada una, el servicio se quedaba sin memoria y a veces sin descriptores, aunque el procesador estaba casi ocioso. No hacía falta un servidor más grande: bastó con cambiar el modelo de espera por uno basado en eventos, como `epoll`, y limitar el número de conexiones por usuario. Cuando las conexiones son muchas y casi todas están calladas, el problema no es el cálculo: es el costo de esperar.

> **En la práctica.** **Un servidor que se queda sin «archivos abiertos» está lleno de *sockets*.** Cada conexión consume un descriptor, y los sistemas limitan cuántos puede tener cada proceso (en Linux, `ulimit -n` suele dar 1.024 por omisión). El error típico es `Too many open files`, y casi siempre significa que el programa no cierra los *sockets* de los clientes que se fueron. En un servicio real, vigila el número de descriptores abiertos como vigilas la memoria.

## La idea clave

Una conexión es una pareja de extremos (dirección y puerto de cada lado); todo lo demás de la red trabaja para que esos dos extremos se hablen. El programa solo ve un descriptor y cuatro verbos, y con ellos escribe un chat; pero `SOCK_STREAM` entrega bytes, no mensajes, y atender a muchos clientes obliga a elegir entre un hilo cada uno o un solo hilo con eventos.

## Pruébate

### Pruébate

- **¿Por qué `accept` devuelve un *socket* nuevo en lugar de usar el que escucha?**
  Respuesta: Porque el *socket* de escucha tiene que seguir en su puerto esperando clientes. Cada conexión aceptada necesita su propio descriptor, y la identifica su cuádrupla.
- **¿Cuántas conexiones distintas puede haber hacia el puerto 5050 de un servidor, si todos los clientes vienen de la misma dirección IP?**
  Respuesta: Hasta unas 64.000, una por cada puerto de origen distinto. La cuádrupla cambia con el puerto de origen y las conexiones pueden coexistir aunque comparten los otros tres valores.
- **El cliente hace `send` de 5 bytes y después de otros 9. ¿Cuántos bytes devuelve el primer `recv` del servidor?**
  Respuesta: No se puede saber: con TCP, puede devolver 14, 5, 9 o cualquier trozo. TCP entrega un flujo de bytes y no conserva las fronteras de los `send`.
- **¿Para qué sirve el `\n` al final de cada mensaje del chat?**
  Respuesta: Es la frontera del mensaje. Como el flujo no tiene fronteras, el protocolo del chat las pone: el servidor acumula bytes hasta encontrar un `\n` y solo entonces lo trata como un mensaje completo.
- **¿Por qué `epoll` se comporta mejor que `select` con diez mil clientes inactivos?**
  Respuesta: Porque `select` recibe y recorre la lista completa en cada llamada, mientras `epoll` guarda la lista en el núcleo y devuelve solo los descriptores listos. El costo de `select` crece con el número de conexiones y el de `epoll` con el número de eventos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué hace la opción `SO_REUSEADDR` del servidor y qué error aparece al reiniciarlo sin ella?
   Pista: busca «SO_REUSEADDR TIME_WAIT address already in use».
2. ¿Qué es el parámetro de `listen` llamado *backlog* y qué pasa cuando se llena?
   Pista: busca «listen backlog SYN queue accept queue».
3. ¿Qué pasa si un programa escribe en una conexión que el otro extremo ya cerró?
   Pista: busca «SIGPIPE broken pipe socket send».
4. ¿Qué diferencia hay entre `epoll` disparado por nivel y por flanco?
   Pista: busca «epoll level-triggered edge-triggered».
5. ¿Qué es un *socket* de dominio Unix (`AF_UNIX`) y en qué se parece y en qué se diferencia de uno TCP?
   Pista: busca «AF_UNIX socket unix(7)».

## Para saber más

### Para saber más

- [Socket Programming HOWTO](https://docs.python.org/3/howto/sockets.html) · una introducción a los sockets con Python, en inglés
- [Documentación del módulo socket de Python](https://docs.python.org/3/library/socket.html) · todas las llamadas de este capítulo, en inglés
- [Documentación del módulo selectors de Python](https://docs.python.org/3/library/selectors.html) · select, epoll y kqueue con una sola interfaz
- [The C10K problem](http://www.kegel.com/c10k.html) · la página de Dan Kegel de 1999 que dio nombre al problema
- [Computer Networks: A Systems Approach](https://book.systemsapproach.org/) · el libro de Peterson y Davie, abierto, con un capítulo sobre la interfaz de sockets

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

---

# Enrutamiento dentro de una red: estado de enlace y vector distancia

*En el capítulo anterior un router reenviaba cada paquete consultando su tabla. Pero alguien tuvo que escribir esa tabla, y en una red de ocho routers, de cuarenta o de cuatro mil no hay nadie que la escriba a mano: los propios routers la calculan, hablando entre sí. Este capítulo explica las dos formas de hacerlo, compartir el mapa y calcular en cada router (estado de enlace, OSPF) o compartir las conclusiones y confiar en el vecino (vector distancia, RIP), y qué ocurre cuando un enlace se cae a mitad de la conversación.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/redes-de-computadoras/05-enrutamiento-intradominio.html.

El material de Computación está en proceso de curado: puede tener errores.

## El problema: caminos mínimos calculados por muchos routers a la vez

El mensaje del chat sale de tu casa, pasa por la red troncal de Fibra Ejemplo en Ciudad Ejemplo y llega al punto de intercambio. Esa red troncal tiene un router por barrio, ocho en total (`R-C` en Centro, `R-P` en Puerto, `R-M`, `R-V`, `R-D`, `R-R`, `R-E` y `R-B` en Bellavista), unidos por las 14 avenidas principales de la ciudad, donde corre la fibra. Cada enlace tiene un **costo**, y en este capítulo el costo es el largo en kilómetros de su avenida, así que el camino «más corto» también es el de menor retardo de propagación (5 µs por kilómetro).

> **Imagínalo así.** Imagina que cada barrio tiene un policía de tránsito que debe indicar a los conductores por qué avenida salir hacia cualquier otro barrio. Hay dos maneras de organizarlo. En la primera, cada policía recibe el **mapa completo** con todas las avenidas y sus largos, y calcula por su cuenta las mejores rutas: si dos policías tienen el mismo mapa, sus decisiones son coherentes. En la segunda, ningún policía tiene el mapa: cada uno solo conoce sus avenidas y, de vez en cuando, **pregunta a sus vecinos «¿a qué distancia estás de cada barrio?»** y se queda con la mejor respuesta más el largo de la avenida que lo une a ese vecino. La primera es estado de enlace; la segunda, vector distancia.

Esos policías son los **protocolos de enrutamiento** (*routing protocols*), y los que se ejecutan dentro de una sola organización se llaman **protocolos de pasarela interior** (*Interior Gateway Protocols*, IGP). Una sola organización quiere optimizar el rendimiento y puede confiar en sus propios routers; el reparto de rutas entre organizaciones distintas es otro problema, con otras reglas, y es el de BGP (*Border Gateway Protocol*, protocolo de pasarela de frontera), en el capítulo 6.

Matemáticamente el problema es el de los **caminos mínimos** en un grafo con pesos, y sus algoritmos, Dijkstra y Bellman-Ford, se estudian en el capítulo [Caminos mínimos de Algoritmos](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html). Aquí no los repetimos. Lo nuevo es que no hay una computadora que los corra: los corren a la vez todos los routers, cada uno con la información que logra reunir, y la red cambia mientras tanto, porque los enlaces se caen y vuelven. Por eso el interés no está en el algoritmo sino en cómo el algoritmo se **distribuye**.

Con los costos de las avenidas (C–P 3, C–M 2, C–V 4, C–D 5, P–M 4, P–B 6, M–V 3, V–D 2, V–R 4, D–E 3, R–E 5, R–B 2, E–B 6 y M–R 7), la tabla de reenvío que debe tener `R-B` es esta:

*Diagrama: **La red troncal y el árbol de caminos mínimos de `R-B`.** Cada rectángulo es un router y cada número, el costo del enlace en kilómetros. El trazo grueso es el árbol de caminos mínimos desde `R-B`: R a 2 km, E, P y V a 6, D a 8, C y M a 9. A la derecha, la tabla de reenvío de `R-B`: el siguiente salto hacia cada destino. Es la misma tabla que debe salir de cualquiera de los dos protocolos de este capítulo.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/05-enrutamiento-intradominio.html#05-diagrama-1))

Observa dos cosas. A `R-V` el camino pasa por `R-R` (2 + 4 = 6) aunque `R-B` y `R-V` no estén unidos. Y hay empates: `R-E`, `R-P` y `R-V` están todos a 6 km. Para que dos routers que calculan por separado lleguen al mismo resultado, los protocolos necesitan una **regla de desempate** determinista. En nuestros ejemplos, Dijkstra fija primero el router de letra menor (orden alfabético); los protocolos reales aplican otra regla fija o se quedan con los dos caminos y reparten la carga, una técnica llamada ECMP (*Equal-Cost Multi-Path*) del capítulo 13.

### Práctica (en la terminal): Mira tu tabla de rutas y descubre la regla del prefijo más largo en acción

Vas a listar las rutas IPv4 de tu propio equipo. Es de solo lectura. Un equipo doméstico tiene pocas filas, pero ya contiene todo lo del capítulo anterior: prefijos y siguiente salto.

```
# Windows (PowerShell)
route print -4

# macOS
netstat -rn -f inet

# Linux
ip route
```

1. Encuentra la ruta por omisión (`0.0.0.0/0` o `default`) y su puerta de enlace: es el router de tu casa u oficina.
2. Busca la ruta de tu red local (`192.168.x.0/24`, por ejemplo) y una ruta `127.0.0.0/8`, la del propio equipo.

**Qué observar:** el siguiente salto de la ruta por omisión y la columna de métrica (el costo). Si tienes una **VPN** (*Virtual Private Network*, red privada virtual) activa, es probable que veas dos rutas, `0.0.0.0/1` y `128.0.0.0/1`, que cubren todo Internet con prefijos más largos que el `/0` y, por la regla del prefijo más largo, ganan sin borrar la ruta por omisión original. Un equipo es un router pequeño: aquí el enrutamiento es manual o por DHCP (*Dynamic Host Configuration Protocol*, el que entrega la configuración al conectarte), sin protocolos.

## Estado de enlace: inundar la topología y correr Dijkstra en cada router (OSPF, IS-IS)

En un protocolo de **estado de enlace** (*link-state*) cada router hace tres cosas:

1. **Descubre a sus vecinos** y mide el costo de cada enlace, enviando mensajes *Hello* periódicos.
2. **Anuncia lo que sabe** a todos los routers de la red: «yo soy `R-P`, mis enlaces son C a 3, M a 4 y B a 6». Ese anuncio es un **LSA** (*Link-State Advertisement*, anuncio de estado de enlace). Se reparte por **inundación** (*flooding*): cada router que recibe un anuncio nuevo lo copia por todos sus enlaces menos por el que llegó. Cada anuncio lleva un número de secuencia, así que el router acepta solo el más reciente y descarta los repetidos. Al terminar, todos tienen la misma **base de datos de estado de enlace** (*link-state database*, LSDB): el mapa completo.
3. **Corre Dijkstra** sobre ese mapa, poniéndose como origen, y arma su tabla de reenvío.

*Diagrama: **Dijkstra en `R-B`, paso a paso.** Cada fila fija un router (el de menor distancia entre los que aún no están fijados) y relaja a sus vecinos, es decir, mejora la distancia de los que se pueden alcanzar más barato pasando por él. Cada celda muestra la mejor distancia conocida y el router desde el que se llega. El orden de fijación es B, R, E, P, V, D, C y M. Una celda verde ya no cambiará: ese es el invariante del algoritmo.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/05-enrutamiento-intradominio.html#05-diagrama-2))

Dijkstra funciona porque todos los costos son positivos: el router con la menor distancia tentativa no puede mejorarse pasando por otro, ya que cualquier otro camino tendría que sumar costos de una distancia mayor. Con un montículo binario cuesta O(E log V) por ejecución, unos pocos milisegundos incluso en redes de miles de routers.

Si todos los routers tienen la misma base de datos y calculan con la misma regla de desempate, sus tablas son **coherentes**: lo que `R-P` cree que `R-C` hará con un paquete es lo que `R-C` hace. Esa coherencia es la gran ventaja del estado de enlace, y la causa de que lo usen casi todas las redes troncales de operadores.

Los dos protocolos de estado de enlace más usados son estos. **OSPF** (*Open Shortest Path First*, primero el camino abierto más corto; versión 2 en el [RFC 2328](https://www.rfc-editor.org/rfc/rfc2328)) corre sobre **IP** (*Internet Protocol*), con el protocolo número 89, y es el más usado en redes de empresas. **IS-IS** (*Intermediate System to Intermediate System*, [RFC 1195](https://www.rfc-editor.org/rfc/rfc1195), basado en la norma ISO 10589) corre directamente sobre la capa de enlace, no sobre IP, y es muy común en redes troncales de operadores. Funcionan igual en lo esencial. En ambos el costo de un enlace lo fija el administrador, normalmente a partir de su capacidad: muchos equipos usan por omisión la fórmula 100 Mbps dividido por el ancho de banda del enlace. En nuestro ejemplo, el costo son los kilómetros.

*Diagrama: **Qué pasa cuando se cae el enlace P–B.** En t = 0, `R-P` y `R-B` notan que dejaron de oír los *Hello* de su vecino y emiten un LSA nuevo, con el enlace ausente. En t = 1 lo reciben sus vecinos, que lo reenvían; en t = 2 llega a los más lejanos, `R-V` y `R-D`, a dos saltos de la falla. Cada router vuelve a correr Dijkstra: el camino de `R-B` a `R-C` pasa de 9 km por `R-P` a 10 km por `R-R` y `R-V`.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/05-enrutamiento-intradominio.html#05-diagrama-3))

La reacción a una falla toma tres pasos: **detectar** (el vecino deja de responder a los *Hello*; con OSPF, 10 segundos entre mensajes y 40 para declarar caído, aunque **BFD**, *Bidirectional Forwarding Detection*, detección de reenvío bidireccional, [RFC 5880](https://www.rfc-editor.org/rfc/rfc5880), lo detecta en decenas de milisegundos), **inundar** el LSA nuevo y **recalcular**. Para que dos routers pasen de vecinos recién conocidos a tener bases de datos idénticas, OSPF sigue un protocolo con estados:

*Diagrama: **Cómo se hacen vecinos dos routers OSPF.** Se saludan con *Hello* (primero sin conocerse, después listándose el uno al otro), se turnan para describir sus bases de datos con mensajes **DBD** (*Database Description*, descripción de la base de datos: primero para decidir quién manda, luego con las cabeceras de sus anuncios), piden con **LSR** (*Link-State Request*, petición de estado de enlace) los anuncios que les faltan, reciben su contenido en un **LSU** (*Link-State Update*, actualización de estado de enlace) y confirman con un **LSAck** (*Link-State Acknowledgment*, acuse de recibo). Al final están en estado pleno (*Full*) y tienen bases de datos idénticas.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/05-enrutamiento-intradominio.html#05-diagrama-4))

Cada anuncio envejece: tiene una edad que sube, y si su dueño no lo refresca antes de una hora, se borra. El router lo refresca cada 30 minutos aunque nada haya cambiado. Así la base de datos se limpia sola cuando un router muere sin avisar.

> **Laboratorio interactivo: Una red de routers que dibujas: cambia el costo de un enlace y mira la ejecución de Dijkstra paso a paso en el router que elijas**
>
> Elige un router de origen (con `R-P` y los costos originales sale el orden P, C, M, B, V, D, R, E) y avanza paso a paso. Selecciona un enlace en el mapa o en la lista y cambia su costo o derríbalo. Prueba con el origen `R-B` y derriba P–B: de `R-B` a `R-C` el costo pasa de 9 a 10.
>
> Haz clic en un enlace del mapa (o elígelo en la lista), cambia su costo o derríbalo, y mira cómo cambian el orden de fijación y el árbol. Con el origen R-P y los costos originales, el orden es P, C, M, B, V, D, R, E. Cuando dos routers empatan, Dijkstra fija primero el de letra menor.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/05-enrutamiento-intradominio.html#05-lab-1

### Práctica (en la terminal): Ejecuta Dijkstra sobre la red troncal con unas pocas líneas de Python

Con Python 3 (sin instalar nada) vas a calcular el árbol de caminos mínimos de `R-B` y comprobar el orden de fijación y la tabla de reenvío de la figura. Guarda el programa como `ospf_juguete.py`.

```
import heapq
ENLACES = [("C","P",3),("C","M",2),("C","V",4),("C","D",5),("P","M",4),("P","B",6),("M","V",3),
           ("V","D",2),("V","R",4),("D","E",3),("R","E",5),("R","B",2),("E","B",6),("M","R",7)]
vecinos = {}
for a, b, km in ENLACES:
    vecinos.setdefault(a, []).append((b, km))
    vecinos.setdefault(b, []).append((a, km))

def dijkstra(origen):
    dist, primer_salto, orden = {origen: 0}, {}, []
    cola = [(0, origen, None)]
    while cola:
        d, u, salto = heapq.heappop(cola)
        if u in orden:
            continue
        orden.append(u)
        if salto:
            primer_salto[u] = salto
        for v, km in vecinos[u]:
            if v not in orden and d + km < dist.get(v, 1e9):
                dist[v] = d + km
                heapq.heappush(cola, (d + km, v, salto or v))
    return dist, primer_salto, orden

origen = "B"
dist, salto, orden = dijkstra(origen)
print("orden:", " ".join(orden))
for destino in orden[1:]:
    print(f"{origen} -> {destino}: {dist[destino]} km, por {salto[destino]}")
```

```
# Windows (PowerShell)
python ospf_juguete.py

# macOS y Linux
python3 ospf_juguete.py
```

1. Cambia `origen = "B"` por `origen = "P"` y compara con el orden P, C, M, B, V, D, R, E del laboratorio.
2. Borra el enlace `("P","B",6)` de la lista y vuelve a correr con `origen = "B"`: la distancia a `C` debe pasar de 9 a 10.

**Qué observar:** el montículo elige a los empates por letra (la tupla `(distancia, nombre)` se ordena así), la misma regla del capítulo. Es el cálculo que cada router de estado de enlace repite cada vez que cambia el mapa, y tarda microsegundos con ocho routers.

## Vector distancia: Bellman-Ford distribuido y asíncrono (RIP)

En un protocolo de **vector distancia** (*distance vector*) ningún router conoce el mapa. Cada uno mantiene una tabla con la distancia que cree tener a cada destino y el vecino por el que sale, y cada cierto tiempo manda esa tabla, su **vector**, a sus vecinos. Al recibir el vector de un vecino, un router aplica la ecuación de Bellman-Ford:

D(B→C) = mínimo sobre los vecinos v de [ costo(B, v) + D(v→C) ]

La figura calcula lo que `R-B` debería creer de la distancia a `R-C`. Sus tres vecinos le anuncian lo que ellos creen: `R-P` está a 3, `R-R` a 8 y `R-E` a 8. Sumados los costos de los enlaces hacia ellos (6, 2 y 6) da 9, 10 y 14. Gana `R-P`: 9 km, siguiente salto `R-P`.

*Diagrama: **Una actualización de vector distancia en `R-B`.** Los vecinos anuncian su distancia a `R-C` (3, 8 y 8). `R-B` le suma a cada una el costo del enlace que lo une con ese vecino y elige el mínimo: 9, por `R-P`. Repite este cálculo para cada destino cada vez que alguien le manda un vector. Nadie ve el mapa; cada uno confía en que su vecino sabe lo que dice.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/05-enrutamiento-intradominio.html#05-diagrama-5))

El algoritmo es **distribuido** (no hay ningún cálculo central) y **asíncrono** (cada router actúa cuando le llega algo, no todos a la vez). Y converge solo: los costos buenos se propagan un salto por actualización. Su exponente en la práctica es **RIP** (*Routing Information Protocol*, protocolo de información de enrutamiento; [RFC 1058](https://www.rfc-editor.org/rfc/rfc1058) de 1988 y RIP versión 2 en el [RFC 2453](https://www.rfc-editor.org/rfc/rfc2453)). RIP cuenta **saltos**, no kilómetros: cada enlace vale 1, el máximo útil es 15 y el valor 16 significa «inalcanzable». Los routers mandan su tabla entera cada 30 segundos, por **UDP** (*User Datagram Protocol*) al puerto 520. Es sencillo y no necesita una base de datos, pero el tamaño máximo de 15 saltos lo limita a redes pequeñas, y converge despacio.

Compara los dos enfoques:

|  | Estado de enlace (OSPF, IS-IS) | Vector distancia (RIP) |
|---|---|---|
| Qué comparten | el mapa: el estado de cada enlace | las conclusiones: la distancia a cada destino |
| Quién calcula | cada router, con Dijkstra y el mapa completo | cada router, con Bellman-Ford y lo que dicen los vecinos |
| Cuándo envía | cuando cambia algo, a todos los routers | cada 30 s, solo a los vecinos |
| Memoria | el mapa completo | una tabla de destinos |
| Convergencia | rápida: inundación y cálculo local | lenta, y con riesgo de bucles |
| Escala | cientos de routers por área | decenas |

## La cuenta al infinito y sus remedios: horizonte dividido y envenenamiento en reversa

El vector distancia tiene un defecto de nacimiento: se cree las noticias buenas rápido y las malas despacio. Toma un trozo de la red, tres routers en fila: `R-P` — `R-B` — `R-R`, y un destino al lado de `R-R`. Todos tienen su ruta: `R-B` a 2 saltos y `R-P` a 3, pasando por `R-B`. Se corta el enlace B–R.

`R-B` ya no tiene al destino. Pero su vecino `R-P` le dijo, hace unos segundos, «yo llego a 3 saltos». `R-B` no sabe que el camino de `R-P` pasa por él, así que concluye: «puedo llegar por `R-P`, a 4». Se lo anuncia a `R-P`, que ve que su siguiente salto subió a 4 y se corrige a 5; `R-B` oye 5 y sube a 6, y así sucesivamente. Cada uno aumenta la distancia al destino que ya no existe, y los paquetes rebotan entre los dos hasta que el TTL (*Time To Live*, el contador de saltos que descarta los paquetes viejos) se agota. Solo termina cuando la distancia llega al «infinito» que el protocolo definió: 16. Esta es la **cuenta al infinito** (*count to infinity*).

Corrimos la simulación de este trozo (la puedes repetir en el laboratorio). Sin ningún remedio, el valor de las dos distancias sube de a 2 cada dos rondas y alcanza 16 en la ronda 14. Con RIP, a 30 segundos por ronda, son unos siete minutos de bucle.

*Diagrama: **La cuenta al infinito en el trozo P–B–R.** Eje horizontal: las rondas de intercambio de vectores tras cortar B–R. Eje vertical: la distancia que anuncia cada router al destino. Sin remedios (rojo y rosa), las dos distancias suben en escalera hasta el infinito, 16. Con horizonte dividido (verde), `R-B` declara el destino inalcanzable en la ronda 1 y `R-P` en la 2. Los datos salen de una simulación en la que todos los routers se actualizan a la vez en cada ronda.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/05-enrutamiento-intradominio.html#05-diagrama-6))

Los remedios clásicos, que el [RFC 1058](https://www.rfc-editor.org/rfc/rfc1058) ya incluía:

- **Valor de infinito pequeño.** Si 16 es «infinito», la cuenta es corta. Pero también limita la red: ninguna ruta puede tener más de 15 saltos.
- **Horizonte dividido** (*split horizon*). Un router no anuncia a un vecino las rutas que aprendió de ese mismo vecino. Aquí, `R-P` no le dice a `R-B` que llega al destino, porque `R-P` llega *a través de* `R-B`. Sin esa mentira, `R-B` no tiene a quién creerle y declara el destino inalcanzable al instante.
- **Envenenamiento en reversa** (*poisoned reverse*). Variante del anterior: en lugar de callar, `R-P` le anuncia a `R-B` «distancia 16» para esas rutas. Es más explícito: el vecino no deduce la mala noticia del silencio, la recibe escrita.
- **Actualizaciones disparadas** (*triggered updates*): anunciar un cambio apenas se detecta, sin esperar los 30 segundos.
- **Retención** (*hold-down*): después de que una ruta se declara caída, se ignoran por un tiempo las noticias que dicen que existe.

Estos remedios no son perfectos. Con tres routers que forman un ciclo (el triángulo `R-C`, `R-P` y `R-M`, con una oficina cliente detrás de `R-M`), el horizonte dividido, incluso con envenenamiento, no impide que una ruta fantasma dé vueltas por los tres routers, apareciendo y desapareciendo en cada ronda mientras la distancia sube hasta el infinito. El laboratorio lo muestra como una ola. De ahí viene la lección: el vector distancia puro es frágil, y por eso las redes grandes usan estado de enlace. Hay un tercer camino, el **vector de caminos** (*path vector*) de BGP, que lleva en cada anuncio la lista completa de routers que atraviesa y evita el problema de raíz, como verás en el capítulo 6.

> **Laboratorio interactivo: Vector distancia: corta un enlace y mira la cuenta al infinito ronda por ronda; activa el horizonte dividido y compara**
>
> Elige la línea de tres routers y deja el remedio en «Ninguno»: mira las distancias subir hasta 16. Cambia a horizonte dividido y a envenenamiento y compara las rondas. Baja el valor de «infinito» y observa cómo se acorta la cuenta. Después elige el triángulo: el horizonte dividido ya no basta.
>
> Cada ronda es un intercambio de vectores entre vecinos (en RIP, cada 30 s). Cada router suma 1 salto al valor que oye. Los valores son saltos al destino; «∞» es el valor de infinito elegido (en RIP, 16). La fila resaltada es la ronda mostrada y «lazo» marca que los siguientes saltos se apuntan en círculo.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/05-enrutamiento-intradominio.html#05-lab-2

## Convergencia, bucles transitorios y oscilaciones con costos que dependen de la carga

La **convergencia** (*convergence*) es el tiempo que pasa entre un cambio en la red y el momento en que todos los routers vuelven a tener tablas coherentes. Mientras tanto hay un riesgo, el **bucle transitorio** (*transient loop*, o microbucle): como cada router recalcula en un instante distinto, durante unos milisegundos `R-P` puede creer que debe mandar a `R-C` por `R-B` mientras `R-B` todavía cree que la salida es `R-P`. Un paquete rebota entre los dos hasta que el TTL lo mata. En estado de enlace, la convergencia es del orden de cientos de milisegundos si se detecta rápido la falla, o de segundos si no. Las redes de operadores la mejoran con **rutas alternas precalculadas** (*fast reroute*, [RFC 5286](https://www.rfc-editor.org/rfc/rfc5286)): cada router calcula de antemano por dónde saldría si falla su siguiente salto principal, y lo cambia en milisegundos sin esperar al protocolo.

Hay una causa de inestabilidad más sutil: los costos que dependen de la **carga**. Se podría pensar que un buen costo es el retardo medido: si un enlace se llena, su costo sube y el tráfico se desvía hacia otro. La **ARPANET** (*Advanced Research Projects Agency Network*, la red de la agencia de investigación avanzada del gobierno de EE. UU.), antecesora de Internet, lo intentó. Su primer protocolo (1969) era de vector distancia con la longitud de la cola como métrica; en 1979 pasó a estado de enlace con retardo medido. El resultado fue una **oscilación**: si dos caminos paralelos son parecidos, todo el tráfico se desvía al camino que parece libre, lo satura, su costo sube, y todo el tráfico se desvía de vuelta al primero, y así indefinidamente. La métrica se tuvo que amortiguar en 1989. Hoy los IGP usan costos estáticos (la capacidad del enlace, o los kilómetros de nuestro ejemplo), y la ingeniería de tráfico (qué ruta usa cada flujo) se resuelve con otras herramientas, como las de la [calidad de servicio de Cómo funciona un telco](https://aaramirez.github.io/telco/26-calidad-de-servicio.html) y el capítulo 13.

La relación entre el tiempo de cálculo y el tamaño de la red también tiene un límite. Con 8 routers, el cálculo de Dijkstra es instantáneo. Con miles de routers y cambios frecuentes, cada router recalcularía sin parar. Los protocolos reales **frenan** el cálculo del camino más corto (*SPF throttling*; **SPF**, *Shortest Path First*, es el nombre que OSPF da a Dijkstra): esperan unas decenas de milisegundos tras el primer aviso, por si llegan más, y aumentan la espera si los cambios continúan.

## Jerarquía: áreas y por qué una sola red plana no escala

En una red plana, cada LSA llega a todos los routers y cada cambio obliga a todos a recalcular. Si la red tiene 8 routers no importa; con 800, un enlace inestable en un barrio molesta a toda la ciudad. La solución es la **jerarquía**: OSPF divide la red en **áreas** (*areas*). Un área es un conjunto de routers que comparten un mapa detallado. Los LSA solo se inundan dentro de su área. Un **área troncal** (el área 0) conecta a todas las demás, y los routers que tocan dos áreas, los **ABR** (*Area Border Routers*, routers de frontera de área), resumen: le dicen al área 0 «los prefijos de mi área están a tal costo» sin revelar sus enlaces internos.

*Diagrama: **La red troncal dividida en dos áreas.** El área 0 (troncal) reúne a `R-C`, `R-P`, `R-M`, `R-V` y `R-D`; el área 1, a `R-E`, `R-R` y `R-B`. Los cuatro routers naranja son ABR: tienen enlaces en ambas áreas. Hacia el área troncal, los anuncios del área 1 se resumen; hacia el área 1, los del troncal. Un enlace inestable entre `R-R` y `R-B` lo recalculan los tres routers del área 1 y los ABR, pero no `R-C` ni el resto del área 0.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/05-enrutamiento-intradominio.html#05-diagrama-7))

El precio de la jerarquía es perder exactitud: con resúmenes, un router ya no conoce el camino óptimo exacto hacia un destino de otra área, solo la distancia hasta el ABR más el costo que este anuncia. Se sacrifica un poco de optimalidad por escala y estabilidad. IS-IS usa la misma idea con dos niveles. Y la jerarquía llega a su extremo en Internet: dentro de cada sistema autónomo (cada red administrada por una organización) corre un IGP como los de este capítulo, y entre sistemas autónomos corre BGP, el del capítulo 6. Dos niveles de enrutamiento, cada uno con su problema.

> **Un caso real.** Un operador de fibra al hogar de la región sufría cada cierto tiempo «parpadeos» de unos segundos en una zona entera, sin que ninguna fibra se cortara. El registro del router mostraba que un enlace entre dos barrios subía y bajaba cada pocos segundos por un conector sucio: cada vez, el protocolo de estado de enlace lo anunciaba, toda la red recalculaba y los clientes del barrio perdían paquetes unos instantes. Mientras se reponía el conector, el equipo configuró un retardo antes de reanunciar un enlace que acababa de caer, de modo que no volviera a la base de datos hasta ser estable. Más adelante dividieron la red en áreas, para que un enlace así solo molestara a su propia área.

> **En la práctica.** **Un enlace inestable es peor que un enlace caído.** Un enlace caído obliga a recalcular una vez; uno que parpadea obliga a recalcular sin parar y a veces provoca bucles transitorios. En un IGP real conviene tener detección rápida de fallas (BFD), amortiguación de enlaces que oscilan, costos que reflejen la capacidad y áreas desde que la red pase de unas decenas de routers. Y los costos se cambian con cuidado: mover el costo de un solo enlace puede cambiar el camino de miles de flujos a la vez.

## La idea clave

Estado de enlace **comparte el mapa y cada router calcula**; vector distancia **comparte las conclusiones y cada router confía en sus vecinos**. El primero converge rápido y de forma coherente, a costa de inundar el mapa y guardarlo entero; el segundo es más simple, pero cree las malas noticias despacio y puede contar hasta el infinito. Por eso las redes troncales usan OSPF o IS-IS, con áreas para que la red crezca, y el vector distancia puro (RIP) queda para redes pequeñas.

## Pruébate

### Pruébate

- **¿Qué es lo que comparten los routers en cada familia de protocolos?**
  Respuesta: En estado de enlace comparten el estado de sus enlaces, es decir, el mapa, y cada uno corre Dijkstra. En vector distancia comparten sus tablas de distancias a cada destino, y cada router las combina con Bellman-Ford.
- **Desde `R-B`, ¿cuál es el costo y el siguiente salto hacia `R-C` y cuál sería si cae el enlace P–B?**
  Respuesta: Hacia `R-C` cuesta 9 km por `R-P` (B–P–C, 6 + 3). Si cae P–B, el camino es B–R–V–C, de 2 + 4 + 4 = 10 km, y el siguiente salto pasa a ser `R-R`.
- **¿Por qué Dijkstra necesita que los costos sean positivos?**
  Respuesta: Porque fija el router con menor distancia tentativa y da por hecho que no puede mejorar pasando por otro. Con un costo negativo, un camino más largo podría terminar siendo más corto, y esa suposición falla.
- **En el trozo P–B–R se corta B–R. Sin remedios, ¿por qué `R-B` no declara de inmediato el destino inalcanzable?**
  Respuesta: Porque `R-P` le dijo que llegaba al destino a 3 saltos y `R-B` no sabe que ese camino pasa por él. Cree que puede llegar por `R-P` a 4, y ambos suben la distancia en cada ronda hasta el infinito.
- **¿Qué hace el horizonte dividido y por qué no basta en un triángulo?**
  Respuesta: No anuncia a un vecino las rutas aprendidas de él, lo que evita bucles de dos routers. En un triángulo, la ruta fantasma puede pasar de un router al siguiente por un camino que la regla no prohíbe, y da vueltas al ciclo hasta llegar al infinito.
- **¿Para qué sirven las áreas de OSPF?**
  Respuesta: Limitan hasta dónde se inundan los anuncios y dónde se corre Dijkstra, de modo que un cambio en un área solo lo recalculan los routers de esa área y los ABR, no el resto de la red. Se resumen las rutas entre áreas a costa de algo de exactitud.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el algoritmo DUAL de EIGRP y cómo garantiza rutas sin bucles sin conocer el mapa completo?
   Pista: busca «DUAL diffusing update algorithm Garcia-Luna-Aceves» y «EIGRP feasibility condition».
2. ¿Qué es una designación de router (DR y BDR) en OSPF y qué problema resuelve en una red Ethernet con muchos routers?
   Pista: busca «OSPF designated router broadcast network».
3. ¿Cómo se identifica un router en IS-IS (el NET) y por qué IS-IS puede formar vecinos sin usar direcciones IP?
   Pista: busca «IS-IS NET NSAP address format» y «ISO 10589».
4. ¿Qué es el enrutamiento por segmentos (*segment routing*) y qué cambia respecto del IGP clásico?
   Pista: busca «segment routing SR-MPLS IS-IS extensions».
5. ¿Cómo evita OSPF aceptar un anuncio falso de un router que no es el que dice ser (autenticación de los LSA)?
   Pista: busca «OSPF authentication [RFC 7474](https://www.rfc-editor.org/rfc/rfc7474)».

## Para saber más

### Para saber más

- [RFC 2328, OSPF Version 2](https://www.rfc-editor.org/rfc/rfc2328) · la especificación de OSPF, con su máquina de estados de vecinos, en inglés
- [RFC 1058, Routing Information Protocol](https://www.rfc-editor.org/rfc/rfc1058) · RIP original, con el horizonte dividido y el envenenamiento en reversa, en inglés
- [RFC 5286, Basic Specification for IP Fast Reroute](https://www.rfc-editor.org/rfc/rfc5286) · las alternativas libres de bucles, en inglés
- [Computer Networks: A Systems Approach, «Routing»](https://book.systemsapproach.org/internetworking/routing.html) · Peterson y Davie, abierto, en inglés

---

# BGP: el enrutamiento entre las redes que forman Internet

*Internet no es una red: es decenas de miles de redes de empresas, universidades, operadores y nubes que se ponen de acuerdo para que un paquete cruce varias de ellas. Ninguna manda sobre las demás, no se tienen confianza y no quieren contarse sus secretos comerciales. El protocolo que las une se llama BGP y, a diferencia del capítulo anterior, no busca el camino más corto: busca el que cada red permite que se use. Este capítulo explica cómo se anuncia un prefijo, cómo decide un router entre varios caminos, por qué las relaciones entre clientes, pares y proveedores hacen que el sistema converja, y qué ocurre cuando alguien anuncia lo que no es suyo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/redes-de-computadoras/06-bgp.html.

El material de Computación está en proceso de curado: puede tener errores.

## Sistemas autónomos y la jerarquía de Internet: tránsito, *peering* y puntos de intercambio

El mensaje del chat sale del portátil, cruza la red de Fibra Ejemplo y, en el punto de intercambio de la ciudad, pasa a la red de Nube Ejemplo, donde vive el servidor. En ese cruce cambió de **sistema autónomo** (*Autonomous System*, AS): una red, o un conjunto de redes, bajo una sola administración y una sola política de enrutamiento, identificada con un número de 32 bits (el **ASN**, *Autonomous System Number*, número de sistema autónomo). Fibra Ejemplo es el **AS64500** y Nube Ejemplo, el **AS64501**. Son números del rango reservado para documentación (64496 a 64511, [RFC 5398](https://www.rfc-editor.org/rfc/rfc5398)); los de verdad se reparten por los registros regionales (**LACNIC**, *Latin America and Caribbean Network Information Centre*, el de América Latina y el Caribe), y cada uno de los más de 80.000 sistemas autónomos que existen tiene el suyo.

Dentro de un AS manda el protocolo de pasarela interior (*Interior Gateway Protocol*, IGP) del capítulo 5. Entre sistemas autónomos manda **BGP** (*Border Gateway Protocol*, protocolo de pasarela de frontera, versión 4 en el [RFC 4271](https://www.rfc-editor.org/rfc/rfc4271)), el único protocolo de enrutamiento entre dominios que se usa hoy.

> **Imagínalo así.** Piensa en las aerolíneas. Dentro de una aerolínea, el jefe de operaciones decide los vuelos para minimizar costos: eso es un IGP. Entre aerolíneas no hay jefe común. Cada una anuncia a cuáles ciudades puede llevarte y a qué precio, pero no por cuáles escalas ni con qué aviones, y firma acuerdos: «tus pasajeros en mis vuelos, y los míos en los tuyos» (*peering*), «yo te vendo vuelos a cualquier destino» (tránsito). Y cada una decide con quién le conviene conectarte, no necesariamente por el camino más corto.

Los sistemas autónomos se relacionan de dos formas comerciales:

- **Tránsito** (*transit*): un cliente paga a un proveedor para que lo lleve a todo Internet y lleve el tráfico del resto hasta él. Fibra Ejemplo compra tránsito a dos proveedores, Tránsito Alfa (AS64496) y Tránsito Regional (AS64498).
- ***Peering*** (conexión de pares): dos redes intercambian entre sí, gratis, el tráfico de sus propios clientes, y nada más. Fibra Ejemplo y Nube Ejemplo son pares en el **punto de intercambio** (*Internet eXchange Point*, IXP) de la ciudad, el IX-CE: un switch Ethernet en Centro donde muchas redes llevan un cable y pueden conectarse entre sí por una sola conexión física. La relación comercial entre operadores, con sus precios y sus contratos, está en [Cómo funciona un telco](https://aaramirez.github.io/telco/14-anatomia-de-una-red-de-operador.html); aquí interesa lo que de ella se vuelve reglas en el protocolo.

El Internet de juguete de este capítulo tiene diez sistemas autónomos: dos tránsitos de primer nivel (Alfa y Beta, pares entre sí, que no pagan tránsito a nadie), un tránsito regional (Regional, cliente de Alfa), Cable Vecino (cliente de Beta y par de Regional), Otro Operador (`otro-operador.example`, cliente de Beta), la Red Móvil que usa el extremo B (cliente de Alfa), una Universidad (`universidad.example`, cliente de Fibra Ejemplo), un pequeño Hosting (AS64504, cliente de Regional), Fibra Ejemplo y Nube Ejemplo.

*Diagrama: **Diez sistemas autónomos y sus relaciones.** Un triángulo apuntando hacia arriba marca «cliente → proveedor». Las líneas punteadas son pares. Alfa y Beta son pares entre sí y están arriba: no tienen proveedor. Fibra Ejemplo tiene dos proveedores (Alfa y Regional) y dos pares en el punto de intercambio IX-CE (Nube Ejemplo y Otro Operador), y le vende tránsito a la Universidad. El pequeño Hosting, abajo a la izquierda, es el que más adelante anunciará un prefijo que no le pertenece.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/06-bgp.html#06-diagrama-1))

### Práctica (en la terminal): Mira quién anuncia tu dirección pública y por qué caminos de sistemas autónomos llega

Vas a averiguar con una API (*Application Programming Interface*, interfaz de programación de aplicaciones) pública de RIPEstat, de solo lectura, qué prefijo y qué sistema autónomo anuncian una dirección y qué caminos de AS ven los colectores de rutas hasta él. Para tu propia dirección pública, primero la obtienes y luego la consultas. El comando `curl` (en Windows, `curl.exe`) viene con Windows 10 y posteriores, con macOS y con Linux; el tercer comando usa Python 3, que ya usaste en el capítulo 5.

```
# Windows (PowerShell)
curl.exe -s https://api.ipify.org
curl.exe -s "https://stat.ripe.net/data/network-info/data.json?resource=1.1.1.1"
python -c "import json,urllib.request as u; d=json.load(u.urlopen('https://stat.ripe.net/data/bgp-state/data.json?resource=1.1.1.0/24')); [print(*r['path']) for r in d['data']['bgp_state'][:8]]"

# macOS y Linux
curl -s https://api.ipify.org
curl -s "https://stat.ripe.net/data/network-info/data.json?resource=1.1.1.1"
python3 -c "import json,urllib.request as u; d=json.load(u.urlopen('https://stat.ripe.net/data/bgp-state/data.json?resource=1.1.1.0/24')); [print(*r['path']) for r in d['data']['bgp_state'][:8]]"
```

1. El primer comando imprime tu dirección pública. Vuelve a ejecutar el segundo cambiando `1.1.1.1` por ella.
2. Busca en la respuesta los campos `prefix` y `asns`. En el tercer comando cambia `1.1.1.0/24` por tu prefijo: imprime ocho caminos de sistemas autónomos.
3. Con el número del AS, abre `https://stat.ripe.net/AS<número>` o `https://bgp.he.net/AS<número>` en el navegador.

**Qué observar:** el prefijo que anuncia tu operador (su largo, entre `/12` y `/24`, dice qué tan grande es el bloque) y su número de sistema autónomo. Cada línea del tercer comando es un camino de AS que ve un colector de rutas distinto, con el vecino de ese colector a la izquierda y, a la derecha, el AS que origina tu prefijo: el número anterior al último es un proveedor o un par de tu operador, y la longitud de la línea es el largo del `AS_PATH`. Cuenta cuántos vecinos distintos aparecen justo antes del origen y compáralos con la lista de vecinos de la página del AS: son los proveedores y pares con los que se conecta. Si estás tras un CGNAT (*Carrier-Grade NAT*, la traducción de direcciones de red a escala de operador), la dirección que ves es la del pool del operador, no la de tu casa. Con `1.1.1.1` verás el prefijo `1.1.1.0/24` anunciado por el AS13335.

## Vector de caminos: cómo el `AS_PATH` evita los bucles

El capítulo 5 mostró que el vector distancia puede contar hasta el infinito. BGP lo resuelve con una idea simple: en lugar de anunciar solo una distancia, cada anuncio lleva **el camino completo**, la lista de sistemas autónomos que atraviesa. Por eso se llama protocolo de **vector de caminos** (*path vector*). El atributo que lo lleva es el `AS_PATH`.

Cada sistema autónomo que reenvía un anuncio le agrega su propio número al principio. Nube Ejemplo anuncia su prefijo `203.0.113.0/24` con `AS_PATH` vacío; al salir de su red, el camino queda `64501`; al pasar por Beta (AS64497), `64497 64501`; por Alfa, `64496 64497 64501`; por Regional, `64498 64496 64497 64501`. Quien recibe el anuncio ve toda la secuencia, de izquierda a derecha, desde el vecino que se lo dio hasta el origen. La regla anti-bucle es una línea: **un router que ve su propio número de AS en el camino descarta el anuncio**, porque ese anuncio ya pasó por su red y regresaría a ella.

*Diagrama: **Cómo crece el `AS_PATH` a medida que el anuncio de `203.0.113.0/24` cruza Internet.** Cada AS que reenvía un anuncio se pone al inicio del camino. Fibra Ejemplo recibe la ruta por su proveedor Regional con cuatro sistemas autónomos y por el par Nube Ejemplo con uno solo. Si por error devolviera el anuncio a Regional, Regional vería su propio AS64498 en la lista y lo descartaría.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/06-bgp.html#06-diagrama-2))

La unidad de información de BGP es el **prefijo** (*prefix*, el del capítulo 4, escrito según **CIDR**, *Classless Inter-Domain Routing*, enrutamiento entre dominios sin clases). Un router BGP anuncia «puedo entregar los paquetes para este prefijo» y adjunta atributos: el `AS_PATH`, el **`NEXT_HOP`** (la dirección del router a quien mandar el tráfico), preferencias y etiquetas. Es una conversación entre dos routers vecinos, y en eso difiere de **OSPF** (*Open Shortest Path First*, primero el camino más corto) y de **RIP** (*Routing Information Protocol*, protocolo de información de enrutamiento), los del capítulo 5: **no hay descubrimiento**. Se configuran a mano los vecinos (qué router habla con cuál) y su relación. La conversación va sobre una conexión **TCP** (*Transmission Control Protocol*) al puerto 179 (a diferencia de los *Hello* de OSPF y de las actualizaciones de RIP), de modo que BGP no se preocupa por retransmitir: TCP lo hace.

*Diagrama: **Una sesión eBGP entre `R-C` de Fibra Ejemplo y el borde de Nube Ejemplo, en el IX-CE.** Se abre una conexión TCP; cada router envía un **OPEN** (abre la sesión y negocia parámetros) con su número de sistema autónomo, su tiempo de espera y su identificador; los dos se confirman con **KEEPALIVE** (confirma que el vecino sigue vivo) y quedan en estado *Established*. Desde ahí intercambian **UPDATE** (anuncia prefijos nuevos o retira los que ya no existen): cada uno anuncia sus prefijos con su `AS_PATH`. Un KEEPALIVE cada 30 segundos mantiene viva la sesión; si pasan 90 sin oír nada, se declara caída y se retiran todas las rutas que vinieron de ese vecino.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/06-bgp.html#06-diagrama-3))

Hay cuatro tipos de mensajes: los tres de la figura, OPEN, UPDATE y KEEPALIVE, y **NOTIFICATION**, que informa un error y cierra la sesión. BGP envía solo los cambios, no repite la tabla: tras la sesión inicial, el tráfico de un router estable es mínimo. La tabla completa de Internet tiene del orden de un millón de prefijos IPv4 (cap. 4), y cada router de borde la recibe por UPDATE y la guarda. Un cambio puede tardar minutos en estabilizarse: los routers esperan un tiempo mínimo entre anuncios (30 segundos entre vecinos externos, según el RFC), y mientras el mundo converge, algunos exploran caminos peores antes de descubrir que ya no hay ninguno.

## El proceso de decisión de BGP y sus atributos

Un router suele recibir varias rutas al mismo prefijo, de vecinos distintos. En el capítulo 5, el criterio era uno: el costo mínimo. BGP tiene una **lista ordenada de criterios**, y se detiene en el primero que desempata. Los principales:

1. **Mayor preferencia local** (*local preference*, `LOCAL_PREF`). Es un valor que pone el propio operador a cada ruta que recibe. Es donde se escribe la política de negocio.
2. **Menor largo del `AS_PATH`**: menos sistemas autónomos atravesados.
3. **Menor origen**, un atributo que casi siempre empata.
4. **Menor MED** (*Multi-Exit Discriminator*): una sugerencia que un vecino da sobre por cuál de sus enlaces prefiere recibir el tráfico.
5. **Una ruta aprendida por eBGP antes que una por iBGP**: sacar el paquete de la red cuanto antes.
6. **Menor costo del IGP hasta el `NEXT_HOP`**: la «papa caliente» (*hot potato*), entregar el tráfico al vecino por el punto más cercano.
7. **Menor identificador de router**: el desempate final.

*Diagrama: **El proceso de decisión aplicado a tres rutas.** `R-C` recibe tres rutas para `203.0.113.0/24`: por el par Nube Ejemplo (camino de 1 AS), por el proveedor Alfa (3) y por el proveedor Regional (4). La preferencia local, que escribe el operador (cliente 300, par 200, proveedor 100), elimina a las dos de proveedor en el primer paso. A la derecha, los criterios en orden.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/06-bgp.html#06-diagrama-4))

El ejemplo resume el principio del capítulo: el camino que gana es el que **permite la política**, no el más corto. Y aquí la política es comercial. Una ruta de un cliente trae ingresos: conviene usarla. Una de un par es gratis. Una de un proveedor cuesta dinero cada byte. Por eso la preferencia local sube para el cliente y baja para el proveedor.

El operador también tiene otras palancas, aparte de aceptar o preferir: **alargar un camino** (*AS path prepending*) repitiendo su número para desalentar el uso de un enlace, marcar rutas con **comunidades** (*communities*, etiquetas que le dicen a otro AS cómo tratarlas) y, con el MED, sugerir. Esa libertad es lo que hace a BGP potente, y también lo que lo hace frágil: la corrección de la tabla depende de que miles de operadores configuren bien sus filtros.

## Las políticas de Gao y Rexford: clientes, pares y proveedores, y por qué así converge

En 2001, Lixin Gao y Jennifer Rexford demostraron algo notable: si cada AS sigue **dos reglas simples**, que son las que el negocio ya le sugiere, el enrutamiento global converge, sin coordinación central. Las reglas, en lenguaje de operador:

- **Preferir.** Entre varias rutas al mismo prefijo, preferir la de un cliente a la de un par y esta a la de un proveedor (la preferencia local del párrafo anterior).
- **Exportar.** A un cliente, le anuncias todas las rutas que conoces. A un par o a un proveedor, solo anuncias las de tus **clientes** (y las tuyas). Nunca le regalas tránsito a quien no te paga: no le dices a un proveedor lo que aprendiste de otro proveedor, ni a un par lo que aprendiste de otro par.

| La ruta se aprendió de… | Se anuncia a clientes | Se anuncia a pares | Se anuncia a proveedores |
|---|---|---|---|
| un cliente (o es propia) | sí | sí | sí |
| un par | sí | no | no |
| un proveedor | sí | no | no |

La consecuencia es que todo camino es de forma «sube, cruza una vez y baja» (*valley-free*, sin valles): sube por proveedores, cruza a lo sumo un enlace entre pares y baja hacia clientes. Nunca baja para volver a subir, porque eso sería un cliente prestando tránsito a sus proveedores. Y si, además, no hay un ciclo en la cadena de proveedores (nadie es, indirectamente, proveedor de sí mismo), Gao y Rexford demostraron que BGP converge a un estado estable. La estructura comercial de Internet, que es un árbol más o menos jerárquico, es lo que le da estabilidad. Sin esas reglas, no hay garantía: un conjunto de políticas arbitrarias puede oscilar para siempre.

> **Laboratorio interactivo: Un Internet de diez sistemas autónomos: cambia las relaciones (cliente, par, proveedor) y mira qué caminos se anuncian y cuáles se eligen**
>
> Elige el sistema autónomo que origina el prefijo y desde cuál lo miras: la tabla muestra la ruta que elige cada uno, su `AS_PATH` y de quién la aprendió, y el mapa resalta el camino. Cambia la política a «sin política» y mira a Tránsito Regional pasar de un proveedor a usar a su cliente Fibra Ejemplo como tránsito gratis entre sus dos proveedores. Después, en el desplegable de relaciones, convierte a Fibra Ejemplo y a Nube Ejemplo de pares en cliente y proveedor, y mira cómo cambia lo que ve cada uno.
>
> Con relaciones comerciales, un AS prefiere la ruta de un cliente (le pagan) a la de un par (gratis) y a la de un proveedor (paga), y solo anuncia a sus pares y proveedores rutas de sus clientes. Cambia el origen a `AS64500` o el observador a `Tránsito Regional`, y alterna la política para ver cuándo el camino elegido deja de ser el más corto.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/06-bgp.html#06-lab-1

Con el AS_PATH visible y las reglas de exportación, surge también una consecuencia incómoda: **no toda red alcanza a toda otra por todos los caminos físicos**. Si Fibra Ejemplo y Otro Operador son pares, Otro Operador no puede usar a Fibra Ejemplo para llegar a Nube Ejemplo. Y un AS puede quedar desconectado de otro si ninguna política lo permite, aunque exista un cable.

## iBGP y eBGP: llevar las rutas externas dentro de la red

BGP tiene dos modos. **eBGP** (*external BGP*) corre entre routers de sistemas autónomos distintos: la sesión del IX-CE entre `R-C` y el router de borde de Nube Ejemplo. **iBGP** (*internal BGP*) corre entre routers del mismo sistema autónomo y sirve para repartir por dentro lo que se aprendió por fuera: si `R-C` conoce la ruta a `203.0.113.0/24`, `R-B`, el router que sirve a la casa de Bellavista, también tiene que enterarse.

En Fibra Ejemplo, tres routers tienen sesiones eBGP: `R-C` con el IX-CE (Nube Ejemplo y Otro Operador), `R-D` con Regional y `R-E` con Alfa. Los ocho routers de la red troncal hablan iBGP entre sí, usando sus direcciones de *loopback* (`10.255.0.1` a `10.255.0.8`). Esas direcciones no pertenecen a ningún enlace sino al propio router, y por eso la sesión no se cae si un enlace falla: el IGP del capítulo 5 le encuentra otro camino. **BGP no reemplaza al IGP: lo necesita.** El IGP lleva a los routers hasta el `NEXT_HOP` de cada ruta externa, y BGP lleva los prefijos.

Hay una regla de iBGP que parece rara y tiene una razón: **un router no reenvía a otro vecino iBGP una ruta que aprendió de un vecino iBGP**, porque dentro de un AS el `AS_PATH` no cambia, y por tanto no habría cómo detectar un bucle. La consecuencia es que todos los routers de borde necesitan una sesión con todos los demás, una **malla completa** (*full mesh*) de n(n−1)/2 sesiones: 28 para ocho routers, casi 5.000 para cien. La solución es un **reflector de rutas** (*route reflector*, [RFC 4456](https://www.rfc-editor.org/rfc/rfc4456)): un router que sí puede reenviar lo que aprende de uno de sus clientes a los demás. Con `R-V` como reflector, los ocho routers necesitan 7 sesiones, no 28.

Otro detalle: cuando `R-C` pasa una ruta externa a sus vecinos iBGP, el `NEXT_HOP` sería la dirección del router de Nube Ejemplo en el IX-CE, que los demás routers no saben alcanzar. Por eso se configura *next-hop-self*: `R-C` se pone a sí mismo, con su *loopback* `10.255.0.1`, como siguiente salto, y los demás lo alcanzan por el IGP.

*Diagrama: **BGP dentro y fuera de Fibra Ejemplo.** Los trazos rosa son sesiones eBGP con otros sistemas autónomos, en tres puntos de la red troncal: el IX-CE (en `R-C`), Regional (en `R-D`) y Alfa (en `R-E`). Los trazos verdes son sesiones iBGP: todos los routers hablan con `R-V`, que hace de reflector de rutas, y así se evitan 21 de las 28 sesiones de una malla completa. A la derecha, en cuatro pasos, cómo una ruta externa aprendida por `R-C` llega a todos los routers.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/06-bgp.html#06-diagrama-5))

## Secuestro de prefijos y fugas de rutas: incidentes reales y RPKI como defensa

BGP se diseñó cuando los operadores se conocían entre sí, y **confía en lo que le dicen sus vecinos**: no verifica que quien anuncia un prefijo sea su dueño. Un error o un ataque puede producir dos tipos de daño.

Un **secuestro de prefijo** (*prefix hijack*) ocurre cuando un AS anuncia un prefijo que no le pertenece. Como el router elige primero por el prefijo más largo (capítulo 4), el truco más eficaz es anunciar uno **más específico**: si Nube Ejemplo anuncia `203.0.113.0/24` y Hosting Pequeño anuncia `203.0.113.0/25` y `203.0.113.128/25`, todos los routers que reciban los anuncios del segundo mandarán el tráfico hacia Hosting Pequeño, sin importar la preferencia local ni el largo del camino. Esto no es teoría:

- El 24 de febrero de 2008, un operador de Pakistán que quería bloquear YouTube dentro de su país anunció por error hacia afuera un prefijo `/24` contenido en el `/22` de YouTube. Su proveedor lo propagó y, en minutos, buena parte de Internet mandaba sus visitas a YouTube a Pakistán. El servicio quedó inaccesible durante cerca de dos horas, hasta que YouTube anunció prefijos aún más específicos y los operadores filtraron el anuncio.
- En abril de 2018, un sistema autónomo anunció prefijos de un servicio de DNS (*Domain Name System*, sistema de nombres de dominio) de Amazon y respondió con direcciones falsas para engañar a un servicio de billeteras de criptomonedas; los atacantes robaron fondos de usuarios.

Una **fuga de rutas** (*route leak*, [RFC 7908](https://www.rfc-editor.org/rfc/rfc7908)) es el caso opuesto: el anuncio es verdadero pero se envió donde no debía, rompiendo las reglas de exportación de Gao y Rexford. En el mundo real ocurre cuando un cliente que tiene dos proveedores reenvía lo que aprendió de uno hacia el otro, y por esa vía queda atravesado por tráfico que no puede cargar: el cliente, de pronto, parece un tránsito muy barato y atrae todo. Así pasó el 24 de junio de 2019, según el análisis de Cloudflare: un proveedor regional de Pensilvania usaba un «optimizador de BGP», un producto que parte los prefijos en otros más específicos, y se los anunció a un cliente; ese cliente tenía un segundo proveedor, un gran operador de tránsito, que no filtraba y propagó las rutas a todo Internet. Por ser más específicas, atrajeron tráfico que no podían cargar, y Cloudflare midió en el peor momento una pérdida de cerca del 15 % de su tráfico global. Otro tipo de incidente no es un ataque ni una fuga, sino un error de configuración: el 4 de octubre de 2021 un cambio de configuración en los routers de una gran red social retiró las rutas hacia sus propios servidores de nombres DNS y sacó de Internet a la empresa y a sus servicios: según las mediciones de Cloudflare, el nombre `facebook.com` dejó de resolverse hacia las 15:50 UTC y volvió hacia las 21:20, unas cinco horas y media después.

*Diagrama: **Un secuestro, en tres mapas.** A la izquierda, el funcionamiento normal: todos los sistemas autónomos mandan su tráfico al servidor de Nube Ejemplo. En el centro, Hosting Pequeño anuncia dos `/25` y, como nadie valida, los ocho sistemas autónomos restantes mandan su tráfico a él. A la derecha, Tránsito Regional, su único proveedor, valida con RPKI (*Resource Public Key Infrastructure*, infraestructura de clave pública de recursos; se explica abajo): descarta el anuncio inválido y el ataque no sale de su red.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/06-bgp.html#06-diagrama-6))

La defensa técnica es RPKI ([RFC 6480](https://www.rfc-editor.org/rfc/rfc6480)). Los cinco registros regionales de direcciones certifican quién es dueño de cada bloque, y el dueño firma un **ROA** (*Route Origin Authorization*, autorización de origen de ruta, [RFC 6482](https://www.rfc-editor.org/rfc/rfc6482)) que dice qué sistema autónomo puede originar su prefijo y hasta qué longitud. El de nuestro Internet de juguete dice: `203.0.113.0/24`, longitud máxima 24, origen AS64501. Los routers que hacen **validación del origen de ruta** (*Route Origin Validation*, ROV, [RFC 6811](https://www.rfc-editor.org/rfc/rfc6811)) descargan los ROA y clasifican cada anuncio:

- **Válido:** coincide con un ROA (origen y longitud).
- **Inválido:** hay un ROA pero el origen no coincide o el prefijo es más específico que la longitud máxima.
- **No encontrado:** ningún ROA lo cubre.

Los `/25` de Hosting Pequeño son inválidos de dos formas: por el origen (AS64504, no AS64501) y por la longitud (25 > 24). Un AS que valida los descarta y, como no los acepta, tampoco los pasa a sus vecinos: un solo validador bien ubicado, como el único proveedor del atacante, detiene el ataque. La longitud máxima importa. Sin ella, un ROA autoriza solo el prefijo exacto ([RFC 6482](https://www.rfc-editor.org/rfc/rfc6482)); con una longitud máxima mayor que la del prefijo, un ROA permitiría anunciar un `/25` con el origen falsificado. Por eso conviene fijar la máxima igual a la longitud del prefijo.

*Diagrama: **RPKI de punta a punta.** El registro regional certifica el bloque de Nube Ejemplo (①), Nube Ejemplo firma y publica su ROA (②), el validador del operador descarga los ROA y comprueba sus firmas (③) y entrega la lista al router de Tránsito Regional (④). Cuando Hosting Pequeño anuncia un `/25` (⑤), el router lo compara con la lista: el origen y la longitud no coinciden, es inválido y lo descarta (⑥).* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/06-bgp.html#06-diagrama-7))

ROV no resuelve todo. Protege contra errores y contra atacantes que anuncian con su propio número, pero no contra uno que **falsifica el origen** (pone `64501` al final de su `AS_PATH` falso: el anuncio parece válido si usa el mismo `/24`), ni contra las fugas de rutas. Las defensas complementarias están en marcha: **ASPA** (*Autonomous System Provider Authorization*), con la que un AS firma quiénes son sus proveedores; el atributo «solo para clientes» ([RFC 9234](https://www.rfc-editor.org/rfc/rfc9234)); BGPsec, que firma cada salto del camino y casi no se usa; y, sobre todo, filtros bien hechos por parte de cada operador, que es lo que promueven iniciativas como MANRS (*Mutually Agreed Norms for Routing Security*).

> **Laboratorio interactivo: Secuestro de prefijo: un sistema autónomo anuncia un prefijo más específico ajeno; mira cuánto tráfico desvía y qué cambia con RPKI**
>
> Elige el tipo de ataque de Hosting Pequeño y mira cuántos de los 8 sistemas autónomos desvían su tráfico. Compara el mismo `/24` (la competencia depende de la política) con los dos `/25` (gana el más largo, siempre). Luego activa RPKI en un solo sistema, primero en Tránsito Regional y después en Alfa, y mira por qué importa dónde se valida. Prueba la falsificación del origen con el `/24` y con los `/25`.
>
> El ROA de RPKI dice: «203.0.113.0/24, longitud máxima 24, origen AS64501». Un anuncio es inválido si su origen no es ese o si es más específico que la longitud máxima. Un AS que valida descarta el anuncio inválido y, por tanto, no se lo pasa a nadie. Se cuentan los 8 sistemas autónomos que no son ni la víctima ni el atacante.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/06-bgp.html#06-lab-2

### Práctica (en el navegador): Comprueba si tu operador valida RPKI

Vas a abrir una página pública, sin registro, que prueba si los anuncios inválidos llegan hasta ti. Es un diagnóstico de solo lectura.

1. Abre `https://isbgpsafeyet.com/`.
2. Pulsa el botón de prueba y espera el resultado.
3. Mira también los operadores y servicios que aparecen en la tabla de la página.

**Qué observar:** si la prueba dice que tu operador filtra rutas inválidas, tu operador hace ROV, como el ejemplo en que Tránsito Regional detuvo el secuestro. Si no, su red todavía propagaría un anuncio inválido. El resultado depende del operador y del país; si tienes una **VPN** (*Virtual Private Network*, red privada virtual) activa, mide la del proveedor de la VPN.

## Y el negocio detrás: tránsito y *peering* como contratos

Las reglas de exportación de la sección 4 son la traducción técnica de contratos. Quién paga a quién, cuánto cuesta una conexión en un punto de intercambio, cómo se mide el tráfico y por qué un operador abre o cierra un *peering* es el tema de [la anatomía de una red de operador en Cómo funciona un telco](https://aaramirez.github.io/telco/14-anatomia-de-una-red-de-operador.html). Cuando un operador cambia de proveedor o de par, nada cambia en la red salvo que alguien edita una política de BGP: una preferencia local, un filtro, una comunidad. El capítulo 14 de este curso vuelve a mirar el camino completo del mensaje del chat con las herramientas de medición, incluido el tramo que BGP decidió.

> **Un caso real.** Un operador de fibra al hogar de la región recibió quejas de los clientes de una zona: un servicio de contenido muy usado cargaba, pero con una latencia alta, mientras que en el resto de la red iba bien. Las rutas de ese servicio estaban en su tabla BGP, pero llegaban por un proveedor lejano, con un camino de seis sistemas autónomos, en lugar del par directo del punto de intercambio. Al reiniciar un router de borde esa mañana, había arrancado con una versión antigua de la configuración, en la que la preferencia local del par valía 50, menos que el 100 del proveedor; por eso ganaba la ruta del proveedor aunque su camino fuera más largo. El equipo restauró la preferencia (200 para pares, por encima de las de tránsito) y añadió la política a su sistema de gestión de configuración, con una prueba automática que compara la preferencia local de cada clase de vecino.

> **En la práctica.** **Filtra lo que recibes y lo que anuncias.** Un operador responsable acepta de cada cliente solo los prefijos que le pertenecen (con la lista de sus bloques, o con sus ROA), pone un tope de prefijos por sesión para que una fuga no sepulte al router, no exporta rutas de pares ni de proveedores a otros pares ni proveedores, y valida el origen con RPKI. Y publica sus propios ROA: es gratis y es lo que permite a otros proteger tus prefijos. Un error de una línea en un filtro puede dejar a miles de redes sin tráfico en minutos.

## La idea clave

En BGP, **el camino elegido no es el más corto sino el que permite la política de negocio de cada red**: cada AS prefiere las rutas de sus clientes, luego las de sus pares y luego las de sus proveedores, y solo anuncia a quien no le paga las rutas de sus clientes; con esas reglas Internet converge sin coordinación central. El `AS_PATH` lleva el camino completo y por eso no hay bucles. Pero BGP confía en lo que le anuncian: sin RPKI y sin filtros, quien anuncia un prefijo más específico se queda con el tráfico.

## Pruébate

### Pruébate

- **¿Por qué BGP no cuenta hasta el infinito como el vector distancia?**
  Respuesta: Porque cada anuncio lleva el camino completo (`AS_PATH`) y un router descarta cualquier anuncio que ya lo incluya a él. No necesita un valor de infinito ni un límite de saltos para detectar un bucle.
- **`R-C` recibe `203.0.113.0/24` por el par Nube Ejemplo (camino de 1), por Alfa (3) y por Regional (4), y ninguna otra preferencia especial. ¿Cuál elige y por qué?**
  Respuesta: La del par Nube Ejemplo, porque la preferencia local de un par (200) es mayor que la de un proveedor (100), y es el primer criterio. Aunque no se aplicara la política, también ganaría por ser la más corta.
- **Según Gao y Rexford, ¿a quién anuncia un AS una ruta que aprendió de un par?**
  Respuesta: Solo a sus clientes. No la anuncia a otros pares ni a sus proveedores, porque estaría dando tránsito gratis a quien no le paga.
- **¿Por qué un anuncio de `203.0.113.0/25` le gana a uno de `203.0.113.0/24` aunque la ruta del segundo sea mejor?**
  Respuesta: Porque el reenvío usa la coincidencia del prefijo más largo (capítulo 4): un destino dentro del `/25` coincide con ambos, y gana el más específico. La preferencia local y el largo del camino solo comparan rutas al mismo prefijo.
- **¿Por qué se necesita una malla completa iBGP o un reflector de rutas?**
  Respuesta: Porque un router no reenvía a un vecino iBGP lo que aprendió de otro vecino iBGP, ya que el `AS_PATH` no cambia dentro del AS y así no se podrían detectar bucles. Todos deben hablar con todos, o con un reflector que sí puede reenviar.
- **¿Qué no protege un ROA con longitud máxima 24 cuando el atacante falsifica el origen?**
  Respuesta: Si el atacante anuncia el mismo `/24` poniendo AS64501 al final de su camino, el anuncio parece válido. La longitud máxima sí impide los `/25`, pero el origen falsificado en el mismo prefijo exige otras defensas, como ASPA.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo le llegan al router los ROA que descargó el validador, qué protocolo se usa y qué hace el router si pierde el contacto con el validador?
   Pista: busca «RPKI to Router protocol [RFC 8210](https://www.rfc-editor.org/rfc/rfc8210)».
2. Cuando un AS agrega varios prefijos suyos en uno solo, ¿qué atributos usa BGP (`ATOMIC_AGGREGATE`, `AGGREGATOR`, `AS_SET`) para no perder información del camino?
   Pista: busca «[RFC 4271](https://www.rfc-editor.org/rfc/rfc4271) route aggregation AS_SET» y «[RFC 6472](https://www.rfc-editor.org/rfc/rfc6472) AS_SET deprecation».
3. ¿Cómo funciona un servidor de rutas (*route server*) de un punto de intercambio y por qué ahorra sesiones?
   Pista: busca «[RFC 7947](https://www.rfc-editor.org/rfc/rfc7947) route server IXP».
4. ¿Qué es el *blackholing* remoto activado por desencadenador (RTBH) y cómo se usa contra un ataque de denegación de servicio?
   Pista: busca «[RFC 7999](https://www.rfc-editor.org/rfc/rfc7999) BGP blackhole community».
5. ¿Qué es BGP *flap damping* y por qué se dejó de recomendar en su forma original?
   Pista: busca «[RFC 7196](https://www.rfc-editor.org/rfc/rfc7196) route flap damping».

## Para saber más

### Para saber más

- [RFC 4271, A Border Gateway Protocol 4 (BGP-4)](https://www.rfc-editor.org/rfc/rfc4271) · la especificación, con el proceso de decisión y la máquina de estados, en inglés
- [RFC 6480, An Infrastructure to Support Secure Internet Routing](https://www.rfc-editor.org/rfc/rfc6480) · la arquitectura de RPKI, en inglés
- [RIPE NCC, «YouTube Hijacking: A RIPE NCC RIS case study»](https://www.ripe.net/publications/news/industry-developments/youtube-hijacking-a-ripe-ncc-ris-case-study) · el análisis del secuestro de 2008, en inglés
- [Cloudflare, «How Verizon and a BGP Optimizer Knocked Large Parts of the Internet Offline Today»](https://blog.cloudflare.com/how-verizon-and-a-bgp-optimizer-knocked-large-parts-of-the-internet-offline-today/) · la fuga de rutas del 24 de junio de 2019, en inglés
- [Cloudflare, «Understanding How Facebook Disappeared from the Internet»](https://blog.cloudflare.com/october-2021-facebook-outage/) · el incidente de octubre de 2021, en inglés
- [Computer Networks: A Systems Approach, «Global Internet»](https://book.systemsapproach.org/scaling/global.html) · Peterson y Davie, abierto, en inglés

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

---

# Control de congestión: compartir una red sin colapsarla

*Ningún emisor de TCP sabe cuántos más comparten el enlace ni cuál es su capacidad, y aun así millones de conexiones se reparten Internet sin que nadie las coordine. La clave es una regla de cuatro líneas que Van Jacobson escribió en 1988 después de que la red se desplomara: subir de a poco y bajar a la mitad. Este capítulo la abre: la ventana de congestión, el arranque lento, la demostración de por qué converge a un reparto justo, la fórmula que predice el rendimiento y los algoritmos que vinieron después: CUBIC, que se guía por el tiempo, y BBR, que mide en lugar de esperar pérdidas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/redes-de-computadoras/09-control-de-congestion.html.

El material de Computación está en proceso de curado: puede tener errores.

## El colapso por congestión de 1986 y la respuesta de Van Jacobson

El capítulo anterior terminó con un emisor que sabe cuánto cabe en el búfer del receptor, pero que no sabe nada de la red entre los dos. Hasta 1986 eso no importaba mucho. En octubre de ese año, el enlace entre el Lawrence Berkeley Laboratory y la Universidad de California en Berkeley, dos sitios separados por 400 yardas y dos routers, vio caer su caudal de 32 kbps a 40 bps: **mil veces menos**. La red no estaba rota; estaba llena, y cada emisor reaccionaba a la lentitud de la peor manera posible.

> **Imagínalo así.** Una autopista con una salida congestionada. Cuando la fila se alarga, los conductores impacientes mandan a otro conductor a «revisar» por la misma salida. Hay más carros en el camino, no menos, y la fila crece. El tráfico se detiene aunque la autopista tenga capacidad: todos repiten viajes que ya estaban hechos. Eso es un **colapso por congestión** (*congestion collapse*): la carga ofrecida sube y el trabajo útil baja.

El mecanismo en TCP era el siguiente. Cuando la cola de un router se llena, descarta. El emisor, al no recibir el acuse, vence su temporizador (mal estimado, como viste) y **retransmite**, y el router recibe cada paquete dos veces. Peor, el emisor retransmite a la velocidad de siempre: su ventana solo dependía del receptor. Cuantos más paquetes se pierden, más se reenvían, y el enlace se ocupa en transportar copias de lo que ya estaba en la cola.

*Diagrama: **El colapso por congestión.** Gráfica esquemática del caudal útil frente a la carga ofrecida a un enlace. Hasta la capacidad, el caudal sigue a la carga. Más allá del codo, el enlace se llena de retransmisiones de paquetes que ya estaban en la cola, y el caudal útil baja. A la derecha, el incidente de 1986 y las cuatro respuestas que Jacobson publicó en 1988.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/09-control-de-congestion.html#09-diagrama-1))

John Nagle ya había advertido el riesgo en 1984 ([RFC 896](https://www.rfc-editor.org/rfc/rfc896)), pero fue Van Jacobson, junto con Michael Karels, quien en 1988 publicó *Congestion Avoidance and Control* y reescribió el comportamiento del emisor en cuatro piezas: el **arranque lento** (*slow start*), la **evitación de congestión** (*congestion avoidance*) con su regla de aumento y disminución, un temporizador que usa la variación del **RTT** (*round-trip time*, tiempo de ida y vuelta; el capítulo anterior) y la **retransmisión rápida** (*fast retransmit*). Su principio central es la **conservación de paquetes**: un emisor en equilibrio no inyecta un paquete nuevo hasta que uno viejo sale de la red, y el ritmo de los acuses lo «autorrelojea» (*self-clocking*). Casi todo el control de congestión de Internet es una variante de ese artículo.

## La ventana de congestión y el arranque lento

TCP no puede preguntarle a la red cuánta capacidad tiene. Lo que sí puede hacer es **sondear**: aumentar el ritmo de envío hasta que algo se pierda, y entonces bajar. Para eso el emisor lleva una variable más, la **ventana de congestión** (*congestion window*, `cwnd`), el número de bytes que se permite tener en vuelo según lo que *cree* que soporta la red. En cada momento puede haber sin confirmar como máximo el menor de dos valores: `min(cwnd, rwnd)`, donde `rwnd` es la ventana que anuncia el receptor. La primera protege a la red; la segunda, al receptor.

Al abrir una conexión, el emisor no sabe nada: no sabe si el camino es de 1 Mbps o de 10 Gbps. Empezar con una ventana de un segmento sería prudente pero lentísimo; empezar con la del receptor sería el colapso. La solución del **arranque lento** es empezar pequeño y **duplicar** la ventana cada RTT: por cada **ACK** (*acknowledgment*, acuse de recibo) que llega, `cwnd` crece en un segmento, y como en un RTT llegan tantos ACK como segmentos había en vuelo, la ventana se duplica. El nombre es engañoso: es lento solo comparado con empezar de golpe; el crecimiento es exponencial.

La ventana inicial (*initial window*) era de 1 segmento en 1988; hoy es de **10 segmentos** ([RFC 6928](https://www.rfc-editor.org/rfc/rfc6928)), unos 14,6 kB. Con los números del curso, un enlace de 100 Mbps y 20 ms de RTT tiene un producto ancho de banda por retardo de 250 kB, unos 171 segmentos de 1.460 bytes. El arranque lento tarda 5 rondas en pasarlos: 10, 20, 40, 80, 160, 320. Son **100 ms** con RTT de 20 ms, pero si el RTT fuera de 100 ms con el mismo ancho de banda, el producto sube a 856 segmentos y son 7 rondas: **700 ms**.

Esto tiene una consecuencia práctica. Una transferencia de 1 MB son unos 685 segmentos: caben en 7 rondas (10 + 20 + 40 + 80 + 160 + 320 + 640 = 1.270). La descarga, que a 100 Mbps necesitaría 80 ms, tarda unas 7 RTT más el saludo: unos 160 ms con RTT de 20 ms y **unos 800 ms** con 100 ms. Una descarga corta nunca llega a usar el enlace entero: **su duración la manda el RTT, no el ancho de banda**. Por eso las redes de entrega de contenido ponen servidores cerca del usuario.

### Práctica (en la terminal): Mide cuánto cambia una descarga con el RTT

Vas a descargar un archivo corto y uno largo desde un servidor cercano y desde uno lejano, con `curl`, que imprime el tiempo del saludo y el de la transferencia. El servidor «cercano» es la red de entrega de contenido de Cloudflare, que responde desde el punto de presencia más próximo; el «lejano» es uno de OVH en Francia (si vives en Europa, elige uno lejano que conozcas). Los archivos cortos miden 1 MiB (1.048.576 bytes) en los dos; los largos, 50 MiB en Cloudflare y 100 MiB en OVH.

```
# Windows (PowerShell)
curl.exe -o NUL -s -w "conexion %{time_connect} s, total %{time_total} s, velocidad %{speed_download} B/s\n" "https://speed.cloudflare.com/__down?bytes=1048576"
curl.exe -o NUL -s -w "conexion %{time_connect} s, total %{time_total} s, velocidad %{speed_download} B/s\n" "https://proof.ovh.net/files/1Mb.dat"
curl.exe -o NUL -s -w "conexion %{time_connect} s, total %{time_total} s, velocidad %{speed_download} B/s\n" "https://speed.cloudflare.com/__down?bytes=52428800"
curl.exe -o NUL -s -w "conexion %{time_connect} s, total %{time_total} s, velocidad %{speed_download} B/s\n" "https://proof.ovh.net/files/100Mb.dat"

# macOS y Linux
curl -o /dev/null -s -w "conexion %{time_connect} s, total %{time_total} s, velocidad %{speed_download} B/s\n" "https://speed.cloudflare.com/__down?bytes=1048576"
curl -o /dev/null -s -w "conexion %{time_connect} s, total %{time_total} s, velocidad %{speed_download} B/s\n" "https://proof.ovh.net/files/1Mb.dat"
curl -o /dev/null -s -w "conexion %{time_connect} s, total %{time_total} s, velocidad %{speed_download} B/s\n" "https://speed.cloudflare.com/__down?bytes=52428800"
curl -o /dev/null -s -w "conexion %{time_connect} s, total %{time_total} s, velocidad %{speed_download} B/s\n" "https://proof.ovh.net/files/100Mb.dat"
```

1. Corre las cuatro líneas y anota el tiempo de conexión (que aproxima un RTT) y la velocidad de cada una. Repite la primera y la segunda tres veces cada una.
2. Compara las descargas cortas (1 MiB) con las largas (50 MiB y 100 MiB).

**Qué observar:** en las descargas cortas, la velocidad media es muy inferior al ancho de banda de tu conexión, porque el arranque lento no llegó a llenarla; en las largas, la velocidad se acerca a ella. El servidor con mayor tiempo de conexión (mayor RTT) suele tardar más en acelerar y su descarga corta rinde menos. Si no ves la diferencia, la causa puede ser otra: una caché cercana, un límite del servidor o tu propio enlace; el resultado depende de dónde estés.

El arranque lento termina de dos maneras: cuando `cwnd` llega a un umbral, el **umbral de arranque lento** (`ssthresh`, *slow start threshold*), o cuando hay una pérdida. Pasado el umbral, empieza la evitación de la congestión: `cwnd` crece **un segmento por RTT**, linealmente. Y ante una pérdida se reacciona según cómo se detectó:

- **Tres acuses duplicados** (el camino sigue funcionando, solo se perdió un segmento): `ssthresh = cwnd/2` y `cwnd = ssthresh`. Es **TCP Reno** (1990), con su recuperación rápida (*fast recovery*). Hoy se usa la variante **NewReno** (Reno «nuevo», [RFC 6582](https://www.rfc-editor.org/rfc/rfc6582)), que se recupera bien de varias pérdidas en una misma ventana.
- **Vence el temporizador** (la red está muy mal: ni siquiera pasan los acuses): `ssthresh = cwnd/2` y `cwnd = 1`, y se vuelve al arranque lento. Es la reacción original de **TCP Tahoe** (1988) ante cualquier pérdida.

*Diagrama: **La ventana de Reno en el tiempo.** Un camino con capacidad de 100 segmentos. La ventana arranca en 10 segmentos y se duplica cada ronda hasta el umbral de 64 (arranque lento); después crece un segmento por ronda hasta chocar con la capacidad. Tres acuses duplicados la reducen a la mitad (50) y el crecimiento lineal se repite: el **diente de sierra**. Hacia la ronda 150 vence un temporizador: la ventana cae a 1, el umbral queda en la mitad (29) y vuelve el arranque lento hasta ese umbral.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/09-control-de-congestion.html#09-diagrama-2))

## AIMD y la demostración de Chiu y Jain: por qué converge a un reparto justo

La regla de la evitación de congestión tiene nombre: **AIMD**, por *additive increase, multiplicative decrease* (aumento aditivo, disminución multiplicativa). Sin señales de pérdida, suma una constante (un segmento por RTT); al ver una, multiplica por una fracción (un medio). ¿Por qué esa asimetría y no otra? En 1989 Dah-Ming Chiu y Raj Jain lo demostraron con un argumento geométrico, y es una de las pruebas más bellas de las redes.

> **Imagínalo así.** Dos amigos comparten una conexión a Internet de la casa con una cuenta fija. Cada uno sube su consumo un poquito mientras no se acabe el plan, y cuando se acaba, **los dos recortan a la mitad** lo que estaban usando. Si uno consumía tres veces más que el otro, al recortar a la mitad la diferencia absoluta también se reduce a la mitad; al volver a subir, los dos suman lo mismo, así que la diferencia no vuelve a crecer. Ronda tras ronda, la diferencia se encoge, hasta que consumen lo mismo.

Se dibujan las tasas de dos flujos, x₁ y x₂, en un plano, con capacidad C. Hay dos rectas importantes. La **línea de eficiencia**, x₁ + x₂ = C, donde el enlace está justo lleno. Y la **línea de justicia**, x₁ = x₂, donde los dos reciben lo mismo. El punto ideal es su cruce, (C/2, C/2). Las dos reglas de aumento y disminución mueven el punto de maneras distintas:

- El **aumento aditivo** (+a a cada uno) mueve el punto en diagonal, paralelamente a la línea de justicia: **la diferencia x₂ − x₁ no cambia**.
- La **disminución multiplicativa** (× b a cada uno) lleva el punto hacia el origen por la recta que los une: **la diferencia se multiplica por b**.

Por eso AIMD, con b = 1/2, divide a la mitad la diferencia en cada ciclo y la lleva a cero, mientras la suma oscila alrededor de C. En el ejemplo de la figura, la diferencia de 25 se reduce a 12,5, 6,25, 3,13 y 1,56 en cuatro ciclos. Ninguna de las otras tres combinaciones sirve: **AIAD** (suma y resta lo mismo) conserva la diferencia; **MIMD** (multiplica en ambos sentidos) conserva el cociente x₂/x₁; y **MIAD** hace crecer la diferencia. Solo AIMD converge a la vez a la eficiencia y a la justicia.

*Diagrama: **El plano de Chiu y Jain.** Dos flujos que comparten un enlace de capacidad 100. Partiendo de (10, 60), AIMD sube en diagonal hasta pasar la línea de eficiencia, baja por la recta al origen y repite; en cada ciclo se acerca a la línea de justicia, hasta quedar sobre ella. A la derecha, la cuenta de la diferencia por ciclo: 25, 12,5, 6,25, 3,13, 1,56.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/09-control-de-congestion.html#09-diagrama-3))

> **Laboratorio interactivo: El diagrama de Chiu y Jain: dos flujos en el plano, aplica AIMD, AIAD o MIMD y mira cuál llega a la línea de justicia**
>
> Empieza con AIMD desde (10, 60) y comprueba que en la tabla la diferencia se reduce a la mitad en cada bajada. Cambia a AIAD y mira la trayectoria: paralela a la línea de justicia, sin acercarse. Prueba MIMD y comprueba que el cociente se conserva, y MIAD, en que el flujo grande se lleva todo. Con AIMD, sube el paso aditivo a 15 y baja el factor a 0,2: la convergencia sigue, pero la utilización oscila más.
>
> La red tiene capacidad 100. En cada paso, los dos flujos reciben la misma señal: «subir» si x1 + x2 ≤ 100 y «bajar» si lo supera. Los dos usan la misma regla. La justicia de Jain, J = (x1 + x2)² / (2·(x1² + x2²)), vale 1 cuando los flujos son iguales y 0,5 cuando uno se lleva todo. Con AIMD, la distancia a la línea de justicia se reduce a la mitad en cada bajada.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/09-control-de-congestion.html#09-lab-1

La demostración tiene supuestos: todos los flujos reciben la misma señal al mismo tiempo, reaccionan en las mismas rondas y tienen el mismo RTT. En la práctica los RTT son distintos, y como `cwnd` crece **una vez por RTT**, un flujo con RTT corto sube más rápido y se queda con más. Es la **injusticia por RTT** (*RTT unfairness*), un problema real y la motivación de CUBIC, que veremos más adelante.

## TCP Reno y la fórmula del rendimiento con pérdida: proporcional a 1/(RTT·√p)

AIMD tiene una consecuencia cuantitativa notable. Si se conoce la probabilidad de pérdida **p** de un camino y su RTT, se puede predecir el rendimiento de una conexión Reno sin simular nada. El argumento es el siguiente: cada diente de sierra empieza con la ventana en W/2 y crece 1 segmento por RTT hasta W, donde hay una pérdida. En un ciclo se envían (W/2 + W)/2 · (W/2) = 3W²/8 segmentos, y se pierde uno: p = 8/(3W²), así que `W = √(8/(3p))`. La ventana media es 3W/4, y el rendimiento es esa ventana por el MSS dividida entre el RTT:

`rendimiento ≈ (MSS / RTT) · √(3/2) / √p ≈ 1,22 · MSS / (RTT · √p)`

Es la **fórmula de Mathis** (1997). Con ella, los números del curso, con MSS de 1.460 bytes:

| Pérdida p | RTT | Rendimiento |
|---|---|---|
| 10⁻⁴ (1 de cada 10.000) | 20 ms | **71,5 Mbps** |
| 10⁻⁴ | 100 ms | **14,3 Mbps** |
| 10⁻² (1 de cada 100) | 20 ms | **7,2 Mbps** |

```
from math import sqrt

def mathis(mss, rtt, p):                  # Mbps; mss en bytes, rtt en segundos
    return mss * 8 / rtt * sqrt(1.5) / sqrt(p) / 1e6

print(round(mathis(1460, 0.020, 1e-4), 1))   # 71.5
print(round(mathis(1460, 0.100, 1e-4), 1))   # 14.3
print(round(mathis(1460, 0.020, 1e-2), 1))   # 7.2
```

*Diagrama: **La fórmula de Mathis.** Rendimiento de una conexión Reno en función de la probabilidad de pérdida, en escala logarítmica en los dos ejes, para RTT de 20 y de 100 ms. Las dos rectas tienen la misma pendiente: cien veces más pérdida, diez veces menos rendimiento. Cinco veces más RTT, cinco veces menos rendimiento. Los tres puntos son los de la tabla.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/09-control-de-congestion.html#09-diagrama-4))

Tres lecciones. Primera: el rendimiento de TCP **depende del RTT**; la misma pérdida da cinco veces menos con 100 ms que con 20, y por eso un usuario lejos del servidor ve descargas más lentas con el mismo ancho de banda. Segunda: crece solo con la raíz de la pérdida: pasar de 1 % a 0,01 % multiplica el rendimiento por 10. Tercera, que explica CUBIC y BBR: para llenar un enlace de 10 Gbps con RTT de 100 ms, Reno necesitaría una pérdida de unos 2·10⁻¹⁰, es decir, perder un paquete cada 5.000 millones. Ningún cable real es tan limpio, y un solo bit de ruido bastaría para que Reno no llenara nunca el enlace.

## CUBIC: crecer según el tiempo y no según el RTT

Reno crece un segmento **por RTT**, así que después de una pérdida en un camino largo y rápido tarda una eternidad en recuperarse. Con una ventana máxima de 1.000 segmentos y RTT de 100 ms, volver de 500 a 1.000 toma 500 rondas: **50 segundos**. **CUBIC** (Ha, Rhee y Xu, 2008; [RFC 9438](https://www.rfc-editor.org/rfc/rfc9438)) cambia la regla: **la ventana es una función cúbica del tiempo desde la última pérdida**, no del número de rondas.

Al detectar una pérdida, CUBIC guarda la ventana que tenía, `Wmax`, la reduce al 70 % (el factor β = 0,7) y después crece según:

`W(t) = C·(t − K)³ + Wmax`, con C = 0,4 y `K = ∛(Wmax·(1 − β)/C)`

La forma es la de un escalón suavizado: **sube rápido al principio** (lejos de `Wmax` hay capacidad por recuperar), **se aplana al acercarse a `Wmax`** (la última vez que dolió) y, si no hay pérdida, **acelera de nuevo** para explorar si hay más capacidad. Para `Wmax = 1.000`, K es 9,1 s, y la ventana vuelve a 1.000 en ese tiempo, **independientemente del RTT**. Eso arregla la injusticia por RTT y, a la vez, llena rápido los enlaces largos. Para no perder frente a Reno en RTT cortos, CUBIC también calcula la ventana que tendría Reno y usa la mayor.

*Diagrama: **CUBIC frente a Reno.** Después de una pérdida con 1.000 segmentos. Reno vuelve a 500 y sube linealmente: con RTT de 20 ms recupera en 10 s y con RTT de 100 ms en 50. CUBIC baja a 700, sube rápido, se aplana en `Wmax` en K = 9,1 s y después acelera. Su curva es la misma con cualquier RTT.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/09-control-de-congestion.html#09-diagrama-5))

CUBIC es el algoritmo por defecto de Linux desde 2006 y el de Windows desde 2017, entre otros. Pero sigue siendo **basado en pérdidas** (*loss-based*): llena la cola del router hasta que se desborda. Ese es el origen del problema de la sección «La cola del router».

### Práctica (en la terminal): Mira qué algoritmo de congestión usa tu computador

Vas a consultar el algoritmo de control de congestión de tu sistema. Son comandos de solo lectura. Linux muestra además la ventana de congestión de una conexión real.

```
# Windows (PowerShell)
Get-NetTCPSetting | Select-Object SettingName, CongestionProvider

# Linux
sysctl net.ipv4.tcp_congestion_control
sysctl net.ipv4.tcp_available_congestion_control
```

Para ver una conexión real en Linux, descarga un archivo público de 100 MiB en una terminal (puedes detenerlo con Ctrl+C cuando termine el paso 3):

```
# Linux
curl -o /dev/null -s https://proof.ovh.net/files/100Mb.dat
```

Y mientras tanto, en otra terminal, lista las conexiones HTTPS establecidas:

```
# Linux
ss -ti state established '( dport = :443 )'
```

1. En Windows, la columna «CongestionProvider» dice CUBIC o NewReno según el perfil; el perfil «Internet» es el que usan las conexiones normales.
2. En Linux, la primera línea es el algoritmo por defecto y la segunda, los disponibles (normalmente `reno cubic`; `bbr` aparece si el módulo está cargado).
3. En Linux, repite el último comando dos o tres veces durante la descarga y busca la conexión con muchos `bytes_received`: es la de `curl`.

**Qué observar:** el algoritmo por defecto, casi seguro CUBIC. En la salida de `ss -ti`, los campos `cwnd` (la ventana de congestión en segmentos), `ssthresh`, `rtt`, `rto` y `retrans`: con una descarga reciente, `cwnd` está creciendo; después de una pérdida, la verás bajar y subir de nuevo. macOS no tiene un comando equivalente documentado para consultarlo.

## BBR: medir el ancho de banda y el RTT en lugar de esperar pérdidas

Reno y CUBIC aprenden cuánto cabe en el camino **chocando**: suben hasta que algo se pierde. Eso tiene dos defectos. Primero, la pérdida es una señal ambigua: puede ser congestión o puede ser ruido de una radio, y los dos algoritmos tratan las dos igual y bajan la velocidad. Segundo, **llenan la cola del cuello de botella**, que agrega retardo a todos. Un camino ideal está en el **punto de operación óptimo** (*optimal operating point*, estudiado por Leonard Kleinrock): el enlace justo lleno, la cola vacía. Con los números del curso: 100 Mbps y 20 ms, 171 segmentos en vuelo. Con menos, se desperdicia capacidad; con más, solo se agrega cola.

**BBR** (*Bottleneck Bandwidth and Round-trip propagation time*, ancho de banda del cuello de botella y tiempo de propagación de ida y vuelta), de Cardwell y colegas en Google (2016), intenta operar en ese punto. En vez de reaccionar a pérdidas, **estima el modelo del camino** con dos medidas:

- **BtlBw** (*bottleneck bandwidth*): el máximo de la tasa de entrega observada en las últimas rondas.
- **RTprop** (*round-trip propagation time*): el mínimo RTT observado en los últimos 10 s.

Con ellas calcula el BDP (BtlBw · RTprop) y **envía a esa tasa** (con *pacing*, espaciando los paquetes en vez de mandarlos en ráfaga) mientras mantiene en vuelo unos 2·BDP como máximo. Funciona por fases: **Startup** (duplica la tasa hasta que la tasa de entrega deja de subir), **Drain** (vacía la cola que se formó), **ProbeBW** (casi todo el tiempo: un ciclo de ocho rondas con ganancias 1,25, 0,75 y seis veces 1, para sondear si hay más ancho de banda y devolver la cola) y **ProbeRTT** (cada 10 s reduce la ventana a 4 paquetes durante 200 ms para medir el RTT sin cola).

*Diagrama: **El punto de operación.** Arriba, el RTT medido en función de los datos en vuelo: plano en 20 ms mientras la cola está vacía, creciente cuando los datos extra se acumulan en la cola. Abajo, la tasa de entrega: crece hasta el ancho de banda del cuello de botella (100 Mbps) justo en 171 segmentos, el BDP, y no sube más. BBR opera en el codo (171 segmentos, 20 ms); Reno, basado en pérdidas, opera al final de un búfer de un BDP (342 segmentos, 40 ms): la misma tasa con el doble de retardo.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/09-control-de-congestion.html#09-diagrama-6))

BBR se despliega en Google desde 2016 y está en Linux desde la versión 4.9. Resuelve las dos quejas: **no baja la velocidad por pérdidas aleatorias** (un enlace radio con 1 % de pérdida sigue lleno) y **no llena la cola**. Pero tampoco es mágico: la primera versión era agresiva con los flujos de CUBIC cuando los búferes eran pequeños y no reaccionaba a las pérdidas aunque fueran congestión real; BBRv2 y v3 lo corrigen en parte, y cómo se reparte un enlace entre algoritmos distintos sigue siendo un tema de investigación. Por eso hay tres algoritmos en uso, y un servidor elige cuál usar para cada conexión.

> **Laboratorio interactivo: La ventana de congestión en el tiempo: compara Reno, CUBIC y BBR en un enlace con búfer grande y con pérdida aleatoria**
>
> Empieza con el botón «Búfer grande, sin pérdida aleatoria»: Reno y CUBIC llenan el enlace pero su RTT medio sube; BBR se queda en el codo. Después prueba «Búfer chico y pérdida del 0,01 %»: Reno y CUBIC pierden gran parte del enlace porque interpretan cada pérdida como congestión, y BBR sigue lleno. Sube el RTT a 150 ms y mira cómo se recupera cada uno. Cambia la semilla para ver otra suerte de pérdidas. Es un modelo por rondas: la forma es fiel, los porcentajes son del modelo.
>
> Modelo simplificado, una ronda por RTT durante 30 s, con segmentos de 1.460 B. Reno: arranque lento y +1 por RTT; al pasar de BDP + búfer pierde y se parte a la mitad. CUBIC: arranque lento igual, al perder multiplica por 0,7 y crece con 0,4·(t − K)³ + Wmax (con la regla «amistosa» con Reno). BBR: arranque exponencial hasta llenar el enlace y después mantiene unos BDP en vuelo, con el ciclo de ganancias 1,25, 0,75 y seis rondas a 1; no reacciona a pérdidas aleatorias. Uso del enlace = promedio de min(datos en vuelo, BDP) / BDP. RTT medio = RTT + cola / ancho de banda.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/09-control-de-congestion.html#09-lab-2

## La cola del router: *drop-tail*, RED, CoDel y el *bufferbloat*

Hasta ahora el router fue un tubo con cola. Pero su política importa. La más simple es la **cola de descarte por el final** (*drop-tail*): se aceptan paquetes hasta que el búfer se llena y se descarta el que llega. Tiene dos defectos: **avisa tarde** (cuando la cola ya está llena y todos los flujos sufren), y avisa a todos **a la vez**, lo que sincroniza a los emisores: todos bajan a la mitad al mismo tiempo, el enlace queda vacío y luego todos suben juntos.

La respuesta de los años 90 fue **RED** (*Random Early Detection*, detección temprana aleatoria; Floyd y Jacobson, 1993): el router calcula el promedio de la cola y, entre dos umbrales, descarta paquetes **al azar con una probabilidad que sube con la cola**. Avisa antes y a unos pocos flujos, y evita la sincronía. Funcionaba bien en teoría, pero tiene varios parámetros difíciles de ajustar y casi nadie los ajustó bien.

Mientras tanto, un problema sin nombre crecía: la memoria era barata, y los fabricantes de módems y routers domésticos ponían **búferes enormes** para que nunca se perdiera un paquete. En 2010 Jim Gettys lo bautizó **bufferbloat** (*bufferbloat*, hinchazón de búferes): con un búfer de un segundo de datos, y un algoritmo basado en pérdidas que llena todo búfer que se le ponga, la cola se mantiene siempre llena y **toda la conexión paga un segundo de retardo** cuando alguien sube un video, una copia de seguridad o una foto. El laboratorio lo reproduce: el RTT de un `ping` de 20 ms pasa a cientos de milisegundos con un búfer grande, mientras la subida llena el enlace.

En el chat del curso, el extremo A tiene un RTT de 20 ms con el servidor, pero si alguien en casa sube un video con un búfer enorme en el router, el mismo mensaje tarda cientos de milisegundos: la aplicación no cambió y, sin embargo, se siente rota.

> **Laboratorio interactivo: *Bufferbloat*: agranda el búfer del router y mira cómo sube el retardo de un `ping` mientras corre una descarga; activa CoDel y compara**
>
> Usa «Búfer enorme, cola simple» y mira el ping subir de 20 ms a cientos de milisegundos. Baja el búfer con el deslizador: el retardo cae, y con 10 paquetes casi no hay cola. Pulsa «Búfer enorme con CoDel»: el retardo vuelve a unos 25 ms con el mismo búfer y el enlace sigue lleno. Cambia la velocidad del enlace de 10 a 50 Mbps y observa cuánto vale ahora el mismo búfer en milisegundos.
>
> Una subida larga (una copia de seguridad, un video) llena el enlace de 20 ms de RTT mientras un ping mide el RTT cada 100 ms. El flujo usa AIMD con arranque lento; los paquetes son de 1.500 B. El modelo es de fluido, un paso por milisegundo: no hay pérdidas aleatorias, solo desbordes del búfer o descartes de CoDel. Las cifras de uso y de retardo son del modelo; la forma de la curva es la de los routers domésticos reales. Los primeros 10 s (arranque) no cuentan en los promedios.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/09-control-de-congestion.html#09-lab-3

### Práctica (en el navegador): Mide el retardo bajo carga de tu conexión

Vas a medir cuánto sube el retardo de tu conexión mientras la usas a fondo. Usa la prueba de velocidad de Cloudflare (`speed.cloudflare.com`, gratuita y sin registro), que además de la velocidad muestra la latencia durante la descarga y durante la subida. Si prefieres otra prueba que mida el retardo bajo carga, vale cualquiera pública y sin registro.

1. Abre la página y deja que termine toda la prueba.
2. Anota la latencia en reposo (*unloaded latency*) y la latencia durante la descarga (*loaded latency, download*) y durante la subida (*upload*).
3. Si puedes, prueba también conectado por cable y por Wi-Fi.

**Qué observar:** la diferencia entre la latencia en reposo y la latencia bajo carga. Si sube de decenas a cientos de milisegundos, tu router tiene *bufferbloat*, sobre todo en la subida, que suele ser la más lenta. Una videollamada o un juego durante una subida grande se sentirán mal aunque el ancho de banda sobre.

**CoDel** (*Controlled Delay*, retardo controlado; Nichols y Jacobson, 2012; [RFC 8289](https://www.rfc-editor.org/rfc/rfc8289)) cambió la pregunta: en lugar de mirar la **longitud** de la cola, mira **cuánto tiempo pasa cada paquete en ella** (el tiempo de permanencia o *sojourn time*). Si ese tiempo supera un **objetivo de 5 ms** durante un **intervalo de 100 ms**, empieza a descartar un paquete, y sigue descartando cada vez más seguido (el intervalo se divide por la raíz del número de descartes) hasta que el retardo vuelve a ser bajo. No tiene parámetros que ajustar según el enlace: el tiempo es el mismo en 1 Mbps que en 10 Gbps. Combinado con una cola por flujo, **fq_codel** ([RFC 8290](https://www.rfc-editor.org/rfc/rfc8290)), es hoy la gestión por defecto de muchas distribuciones de Linux y de los routers con sistemas abiertos, y la base de lo que los fabricantes llaman «gestión inteligente de colas».

*Diagrama: **RED y ECN.** A la izquierda, la probabilidad de avisar frente a la longitud media de la cola: *drop-tail* no avisa hasta que la cola está llena; **RED** (*Random Early Detection*, detección temprana aleatoria) sube la probabilidad en una rampa entre dos umbrales. A la derecha, el flujo de **ECN** (*Explicit Congestion Notification*, notificación explícita de congestión): el router, en lugar de descartar, marca el paquete con **CE** (*congestion experienced*, congestión experimentada); el receptor lo devuelve con **ECE** (*ECN echo*, eco de ECN) en el acuse; el emisor reduce su ventana a la mitad y avisa con **CWR** (*congestion window reduced*, ventana de congestión reducida).* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/09-control-de-congestion.html#09-diagrama-7))

## ECN y justicia entre flujos: avisar sin descartar, y qué pasa cuando una aplicación abre muchas conexiones

Descartar un paquete para avisar de congestión tiene un costo: el paquete se pierde y hay que retransmitirlo. La ECN ([RFC 3168](https://www.rfc-editor.org/rfc/rfc3168)) permite avisar **sin perder nada**. Dos bits de la cabecera IP indican si el emisor entiende ECN (**ECT**, *ECN-capable transport*, transporte compatible con ECN) y si un router **marcó** el paquete (CE). Cuando la cola de un router compatible pasa el umbral, en vez de descartar **marca** el paquete con CE y lo deja pasar. El receptor, al verlo, pone la bandera ECE en sus acuses hasta que el emisor responde; el emisor reduce su ventana a la mitad, como ante una pérdida, y lo avisa con la bandera CWR. Se negocia en el saludo (con las dos banderas en el segmento **SYN** o *synchronize*, el que abre la conexión) y ya está activo por defecto en varios sistemas. En los centros de datos, **DCTCP** (*Data Center TCP*, TCP para centros de datos; [RFC 8257](https://www.rfc-editor.org/rfc/rfc8257)) lo usa de forma más fina: reduce la ventana en proporción a la fracción de paquetes marcados. Y **L4S** (*Low Latency, Low Loss, Scalable Throughput*, baja latencia, baja pérdida y caudal escalable; [RFC 9330](https://www.rfc-editor.org/rfc/rfc9330)) busca llevar esa idea a Internet con colas de latencia muy baja.

Queda la pregunta de **a quién se le reparte qué**. La justicia que demostraron Chiu y Jain es **entre flujos**, no entre personas ni entre aplicaciones. Si dos usuarios comparten un enlace y uno abre **diez conexiones TCP** y el otro una, el reparto de cada flujo es igual, y el primero se lleva diez onceavos. Los navegadores abren hasta 6 conexiones por servidor con **HTTP/1.1** (*HyperText Transfer Protocol*, protocolo de transferencia de hipertexto, versión 1.1), y los gestores de descargas, 8 o 16: obtienen más capacidad *sin infringir ninguna regla*. HTTP/2 y HTTP/3 multiplexan todo en una sola conexión, lo cual es en parte una cuestión de ser un buen ciudadano de la red. Quién debe recibir qué es una discusión de política, no de matemática: algunos operadores reparten por abonado, y los routers con fq_codel dan a cada flujo una parte igual, de modo que una subida pesada no ahoga las conversaciones pequeñas.

> **Un caso real.** Un operador de fibra al hogar de la región recibía quejas de clientes cuyas videollamadas se «congelaban» por la tarde, cuando la familia subía fotos y respaldos a la nube. El enlace de subida de 20 Mbps estaba lleno, lo cual era normal, pero el retardo de ida y vuelta subía de 15 ms a más de 400 ms: el router de casa tenía un búfer de varios cientos de kilobytes en una subida lenta, casi medio segundo de cola. Se limitó la subida a un 90 % del enlace con una cola justa en el equipo del cliente, de modo que la cola se formara donde se controlaba, y se activaron colas con gestión del retardo en los equipos nuevos. Las videollamadas dejaron de congelarse con la misma velocidad contratada.
>
> **El retardo bajo carga importa tanto como la velocidad.** Una conexión de 500 Mbps con 400 ms bajo carga es peor para una videollamada que una de 20 Mbps con 30 ms. Cuando alguien se queje de que «Internet está lento» solo mientras se descarga o se sube algo, sospecha de *bufferbloat*, no de falta de capacidad: mide el RTT con y sin carga y arréglalo con colas inteligentes (fq_codel o **CAKE**, *Common Applications Kept Enhanced*, un gestor de colas de Linux que añade un limitador de velocidad) en el cuello de botella, casi siempre el módem o el router del cliente o el equipo de acceso del operador. Y si escribes un servicio, deja el algoritmo de congestión al sistema operativo: en Linux se puede elegir por conexión con la opción `TCP_CONGESTION`, pero cambiarlo rara vez compensa lo que cuesta probarlo.

## La idea clave

Subir de a poco y bajar a la mitad: **AIMD** es lo que permite que millones de conexiones compartan Internet sin coordinarse. Aumentar de forma aditiva no cambia la diferencia entre dos flujos; disminuir de forma multiplicativa la reduce, y por eso converge al reparto justo mientras llena el enlace. El arranque lento duplica la ventana por RTT hasta encontrar el umbral; Reno rinde proporcional a 1/(RTT·√p) y CUBIC, a diferencia de Reno, crece con el tiempo y no con el RTT. BBR mide el ancho de banda y el RTT en lugar de esperar pérdidas. Y todos los algoritmos basados en pérdidas llenan la cola del router, de modo que el tamaño del búfer decide el retardo: *drop-tail* avisa tarde, RED y CoDel avisan antes, y ECN avisa sin descartar.

## Pruébate

### Pruébate

- **¿Por qué el arranque lento se llama «lento» si duplica la ventana cada RTT?**
  Respuesta: Porque se compara con empezar enviando de golpe la ventana entera del receptor, que fue lo que causó el colapso de 1986. Con 10 segmentos iniciales, llegar a un BDP de 171 segmentos son 5 rondas.
- **Con ventana inicial de 10 segmentos, ¿cuántas rondas de arranque lento necesita una descarga de 1 MB (685 segmentos de 1.460 bytes)?**
  Respuesta: 7 rondas: 10, 20, 40, 80, 160, 320 y 640 segmentos suman 1.270 ≥ 685. Con RTT de 20 ms son unos 140 ms más el saludo, aunque el enlace pudiera mover el megabyte en 80 ms.
- **Una conexión Reno con RTT de 20 ms y pérdida de 10⁻⁴, ¿qué rendimiento alcanza? ¿Y si el RTT es de 100 ms?**
  Respuesta: (1460·8/0,020)·√1,5/√(10⁻⁴) = 71,5 Mbps. Con 100 ms, 14,3 Mbps: cinco veces menos.
- **¿Por qué AIAD (suma al subir y resta al bajar) no converge a la justicia?**
  Respuesta: Porque sumar la misma cantidad a los dos flujos, y restarla, no cambia la diferencia entre ellos. Solo la disminución multiplicativa reduce la diferencia.
- **¿Qué mide CoDel y por qué es mejor que mirar la longitud de la cola?**
  Respuesta: El tiempo que cada paquete pasa en la cola (5 ms de objetivo, 100 ms de intervalo). La longitud en paquetes significa tiempos distintos según la velocidad del enlace; el tiempo es la medida que le importa a la aplicación y no depende del enlace.
- **¿Por qué BBR conserva su velocidad con pérdida aleatoria del 1 % y Reno no?**
  Respuesta: Porque BBR estima el ancho de banda y el RTT y envía a esa tasa, sin tratar cada pérdida como señal de congestión. Reno y CUBIC reducen su ventana en cada pérdida, sea congestión o ruido.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el *incast* en un centro de datos y por qué rompe el control de congestión de TCP?
   Pista: busca «TCP incast datacenter».
2. ¿Qué es la cola de dos vías (*DualQ*) de L4S y por qué separa el tráfico de baja latencia del tráfico clásico?
   Pista: busca «DualQ Coupled AQM [RFC 9332](https://www.rfc-editor.org/rfc/rfc9332)».
3. ¿Qué es HyStart y por qué CUBIC lo usa para salir del arranque lento?
   Pista: busca «HyStart++ [RFC 9406](https://www.rfc-editor.org/rfc/rfc9406) slow start».
4. ¿Qué es el control de congestión de QUIC y en qué se diferencia de TCP al estar en el espacio de usuario?
   Pista: busca «QUIC congestion control [RFC 9002](https://www.rfc-editor.org/rfc/rfc9002)».
5. ¿Cómo se relaciona el tamaño del búfer de un router con el número de flujos, según la regla de Appenzeller (BDP dividido por la raíz de N)?
   Pista: busca «Sizing router buffers Appenzeller Keslassy McKeown».

## Para saber más

### Para saber más

- [Congestion Avoidance and Control](https://ee.lbl.gov/papers/congavoid.pdf) · el artículo de Van Jacobson y Michael Karels, de 1988, en inglés
- [Analysis of the Increase and Decrease Algorithms for Congestion Avoidance in Computer Networks](https://www.cse.wustl.edu/~jain/papers/ftp/cong_av.pdf) · Chiu y Jain, 1989, en inglés
- [The Macroscopic Behavior of the TCP Congestion Avoidance Algorithm](https://cseweb.ucsd.edu/classes/wi01/cse222/papers/mathis-tcpmodel-ccr97.pdf) · Mathis y colegas, 1997, en inglés
- [RFC 9438: CUBIC for Fast and Long-Distance Networks](https://www.rfc-editor.org/rfc/rfc9438) · la especificación vigente, en inglés
- [BBR: Congestion-Based Congestion Control](https://research.google/pubs/bbr-congestion-based-congestion-control/) · el artículo de Cardwell y colegas, en inglés
- [RFC 8289: Controlled Delay Active Queue Management](https://www.rfc-editor.org/rfc/rfc8289) · CoDel, en inglés
- [RFC 3168: The Addition of ECN to IP](https://www.rfc-editor.org/rfc/rfc3168) · ECN, en inglés
- [Computer Networks: A Systems Approach, «Congestion Control»](https://book.systemsapproach.org/congestion.html) · Peterson y Davie, libro libre, en inglés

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

---

# DNS a fondo: una base de datos distribuida y jerárquica

*Antes de enviar el primer byte del chat, el programa necesita una dirección IP, y lo único que tiene es el nombre `chat.redes.example`. Convertir el nombre en una dirección es el trabajo del DNS, una base de datos con miles de millones de consultas por segundo y ningún servidor central. Este capítulo sigue una consulta desde la raíz hasta el servidor autoritativo y mira lo que la hace rápida (las cachés), lo que la hace frágil (el ataque de Kaminsky) y lo que la protege (DNSSEC, las *Domain Name System Security Extensions* o extensiones de seguridad del DNS, y el cifrado).*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/redes-de-computadoras/11-dns-a-fondo.html.

El material de Computación está en proceso de curado: puede tener errores.

## Por qué un archivo de nombres no escala: el diseño de Mockapetris (1983)

En los primeros años de ARPANET (*Advanced Research Projects Agency Network*) los nombres de las máquinas vivían en **un solo archivo**, `HOSTS.TXT`, que mantenía el centro de información de la red (el NIC, *Network Information Center*, en el SRI, *Stanford Research Institute*) y que cada administrador descargaba de vez en cuando. Con cientos de máquinas funcionaba. Con miles, no: el archivo cambiaba todos los días y cada copia local estaba ya desactualizada; el servidor que lo repartía recibía todo el tráfico; y dos máquinas podían querer el mismo nombre sin que nadie coordinara.

En 1983, Paul Mockapetris diseñó el reemplazo ([RFC 882](https://www.rfc-editor.org/rfc/rfc882) y [883](https://www.rfc-editor.org/rfc/rfc883), reescritos en 1987 como los [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034) y [1035](https://www.rfc-editor.org/rfc/rfc1035), que siguen siendo la base). El DNS (*Domain Name System*, sistema de nombres de dominio) se apoya en tres ideas:

1. **Un árbol de nombres.** `chat.redes.example.` se lee de derecha a izquierda: la raíz (el punto final), la zona `example.`, la zona `redes.example.` y el nombre `chat`. Cada nivel es un trozo que **administra quien lo posee**, sin pedir permiso al nivel de arriba para agregar nombres abajo.
2. **Delegación.** Quien administra un nivel puede entregar un subárbol a otro equipo. Así nadie tiene que conocer todos los nombres: solo los suyos y a quién se delegó cada hijo.
3. **Caché con vencimiento.** Cada respuesta dice cuánto tiempo se puede recordar (el TTL, *time to live*). Quien pregunta guarda la respuesta y no vuelve a molestar al dueño del nombre mientras no venza.

> **Imagínalo así.** Piensa en una guía telefónica de un país entero, sin un libro único. La oficina nacional solo sabe qué oficina atiende cada provincia; la de la provincia, qué oficina atiende cada ciudad; y la de la ciudad sabe, de verdad, el número de cada vecino. Tú no recorres las oficinas: se lo pides a una **operadora** que ya conoce a las de arriba y que anota en un cuaderno lo que le contestaron. La próxima vez que alguien pregunte lo mismo, la operadora lo lee de su cuaderno, sin llamar a nadie.

Esa operadora es el **resolvedor** (*resolver*) y su cuaderno es la **caché**. Las ideas del árbol y la caché se parecen a una tabla de *hash* distribuida (DHT, *distributed hash table*), que se vio en [Algoritmos](https://aaramirez.github.io/algoritmos/05-tablas-hash.html), pero en el DNS la jerarquía sigue al **nombre** y la administración de cada nodo es de una organización distinta. En el capítulo 12 aparece el caso opuesto, la DHT de Kademlia, donde la ubicación sale de un cálculo y no de una delegación.

## Zonas, delegación y servidores autoritativos

Una **zona** (*zone*) es la parte del árbol que administra un mismo equipo, con su propio servidor o servidores **autoritativos** (*authoritative*): los que tienen la respuesta definitiva y no la copian de nadie. No es lo mismo que un dominio. `example.` es un dominio que contiene a `redes.example.`, pero si `example.` delega `redes.example.` a otro equipo, esa subárea es una zona aparte.

La delegación es un registro **NS** (*name server*) en la zona de arriba: «los nombres de `redes.example.` los atiende `ns1.redes.example.`». Hay una trampa circular: ¿cómo se averigua la dirección de `ns1.redes.example` si para ello hay que preguntarle a `ns1.redes.example`? La zona de arriba guarda, junto al NS, un registro **de pegamento** (*glue*) con su dirección: `ns1.redes.example. A 203.0.113.53`. Por eso la respuesta de un servidor que delega siempre trae dos cosas: a quién preguntar y dónde está.

*Diagrama: **La jerarquía de zonas.** La raíz delega `example.`, y `example.` delega `redes.example.` con un registro NS. La zona `redes.example.` es la que tiene los nombres de verdad: `ns1.redes.example` con la dirección 203.0.113.53 y `chat.redes.example` con la 203.0.113.10 y TTL de 300 s. En el ejemplo del curso, `example.` se trata como si estuviera delegada por la raíz, para poder dibujar el recorrido completo; en el DNS real, `.example` es un nombre reservado ([RFC 2606](https://www.rfc-editor.org/rfc/rfc2606)) que no existe en la raíz.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/11-dns-a-fondo.html#11-diagrama-1))

Una zona se escribe como un archivo de texto con una línea por registro. Los tipos se explican en la sección de registros; por ahora basta saber que `A` guarda una dirección IPv4, `AAAA` una IPv6 (cuatro veces los bits de una `A`), `CNAME` (*canonical name*, nombre canónico) un alias y `SRV` (*service*) el puerto de un servicio. `docs.redes.example` lleva su propio TTL, de 3.600 s, en lugar del TTL por omisión de 300 s.

La de `redes.example.` del curso:

```
$TTL 300
redes.example.        IN SOA  ns1.redes.example. admin.redes.example. 2026120801 7200 900 1209600 60
redes.example.        IN NS   ns1.redes.example.
ns1.redes.example.    IN A    203.0.113.53
chat.redes.example.   IN A    203.0.113.10
docs.redes.example.   3600 IN A 203.0.113.12
chat.redes.example.   IN AAAA  2001:db8:c0de::10
www.redes.example.    IN CNAME chat.redes.example.
stun.redes.example.   IN A    203.0.113.20
_chat._udp.redes.example. IN SRV 10 5 4433 chat.redes.example.
```

El registro **SOA** (*start of authority*) abre toda zona: nombra al servidor primario, el correo del administrador, un número de serie que sube con cada cambio, los tiempos de actualización de las copias secundarias y, en el último campo, cuánto tiempo se recuerda que **un nombre no existe** (el TTL negativo, aquí 60 s). Los servidores secundarios copian la zona del primario con una transferencia de zona (AXFR, *full zone transfer*) y así la zona sobrevive si uno cae.

## Resolución iterativa y recursiva, paso a paso desde la raíz

Hay tres actores. El **resolvedor de sistema** (*stub resolver*) vive en tu portátil: una biblioteca pequeña que no recorre el árbol: reenvía cada pregunta al resolvedor de verdad, cuya dirección recibió por DHCP (*Dynamic Host Configuration Protocol*, el capítulo 4). En la casa del curso es `198.51.100.53`, el del operador. El **resolvedor recursivo** (*recursive resolver*) hace el trabajo: recorre el árbol y guarda lo que aprende. Y los **servidores autoritativos** responden solo por lo suyo.

La conversación del portátil con el resolvedor es **recursiva**: «tráeme la respuesta, sin preguntas». Las del resolvedor con los autoritativos son **iterativas**: cada servidor responde con lo que sabe, y si no sabe, dice a quién preguntar, y el resolvedor va. Para `chat.redes.example` con la caché vacía:

1. El portátil pregunta al resolvedor: ¿`A` de `chat.redes.example`?
2. El resolvedor pregunta a un servidor de la **raíz**. La raíz no sabe, pero responde: «para `example.` pregunta a `a.nic.example`, que está en 192.0.2.70» (el NS y su pegamento).
3. Pregunta a `a.nic.example` (192.0.2.70), el servidor de `example.`. Este responde: «para `redes.example.` pregunta a `ns1.redes.example`, que está en 203.0.113.53».
4. Pregunta a `ns1.redes.example`, que es **autoritativo**: contesta `A 203.0.113.10`, TTL 300, con la bandera `aa` (*authoritative answer*) encendida.
5. El resolvedor guarda la respuesta y se la devuelve al portátil.

*Diagrama: **Resolución de `chat.redes.example` con la caché vacía.** El portátil le hace una consulta recursiva al resolvedor (①). El resolvedor sigue la jerarquía con consultas iterativas: a la raíz (②) que delega a `example.` y da el nombre y la dirección de su servidor, `a.nic.example`, 192.0.2.70 (③), a ese servidor (④) que delega a `redes.example.` (⑤), y a `ns1.redes.example` (⑥), que responde con la dirección y el TTL (⑦). El resolvedor se la devuelve al portátil (⑧). Son 8 mensajes y, con los retardos del ejemplo, 64 ms.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/11-dns-a-fondo.html#11-diagrama-2))

Con los retardos del ejemplo (4 ms al resolvedor, 15 a la raíz, 25 a `example.` y 20 a `ns1`, el RTT (*round-trip time*) de 20 ms de la nube del curso) la caché vacía cuesta **64 ms** y 8 mensajes. El laboratorio de esta sección lo muestra con una caché que se va llenando: la segunda vez cuesta 4 ms, y si solo ha vencido la respuesta, pero no las delegaciones, 24 ms.

> **Laboratorio interactivo: Un resolvedor animado: escribe un nombre y mira cada consulta desde la raíz hasta el autoritativo, con la caché que se va llenando**
>
> Elige un nombre y pulsa «Consultar»: el diagrama muestra solo los mensajes que se enviaron de verdad. Consulta otra vez el mismo nombre y mira cómo desaparece. Pasa 5 minutos y vuelve a consultar: la respuesta (TTL 300 s) venció, pero las delegaciones (172.800 s) siguen, y se salta la raíz. Prueba `www.redes.example` (un CNAME) y `noexiste.redes.example` (el resolvedor recuerda 60 s que no existe).
>
> Resolvedor del operador 198.51.100.53. Retardos del ejemplo: portátil-resolvedor 4 ms, resolvedor-raíz 15 ms, resolvedor-servidor de example. 25 ms, resolvedor-ns1.redes.example 20 ms. Las delegaciones (NS) duran 172.800 s (2 días); un nombre inexistente se recuerda 60 s. Con la caché vacía, chat.redes.example cuesta 8 mensajes y 64 ms; con las delegaciones guardadas, 4 mensajes y 24 ms; desde la caché, 2 mensajes y 4 ms.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/11-dns-a-fondo.html#11-lab-1

El mensaje DNS cabe en una cabecera de 12 bytes: un **identificador de 16 bits** que une cada respuesta con su pregunta, unas banderas (`QR` pregunta o respuesta, `AA`, `TC` truncada, `RD` recursión deseada, `RA` recursión disponible), un código de respuesta (`NOERROR`, `NXDOMAIN` si el nombre no existe, `SERVFAIL`) y los contadores de lo que sigue. Se envía por UDP (*User Datagram Protocol*) al puerto 53, y si la respuesta es demasiado grande, el servidor la marca como truncada (`TC`) y el cliente repite la pregunta por TCP (*Transmission Control Protocol*). Con la extensión EDNS(0) ([RFC 6891](https://www.rfc-editor.org/rfc/rfc6891)) el límite original de 512 bytes subió, y la recomendación actual es no pasar de 1.232 bytes por UDP para evitar fragmentación.

Una última observación: el DNS agrega un **viaje antes** del primer byte de la conexión. La cuenta del capítulo 10 (80, 60, 40 y 20 ms de RTT hasta el primer byte, con RTT de 20 ms) no incluye esos 4 a 64 ms. Las páginas lo disimulan con la caché y con pistas de precarga.

## Registros: A, AAAA, CNAME, MX, NS, TXT y SRV

Cada nombre guarda **registros de recurso** (*resource records*, RR): nombre, tipo, clase (casi siempre `IN`, de Internet), TTL y datos.

| Tipo | Qué guarda | Ejemplo del curso |
|---|---|---|
| `A` | Una dirección IPv4 | `chat.redes.example` → `203.0.113.10` |
| `AAAA` | Una dirección IPv6 | `chat.redes.example` → `2001:db8:c0de::10` |
| `CNAME` | Un alias: «mi nombre verdadero es otro» | `www.redes.example` → `chat.redes.example` |
| `MX` | A dónde entregar el correo (*mail exchanger*), con prioridad | `redes.example. MX 10 correo.redes.example.` |
| `NS` | A qué servidores se delegó la zona | `redes.example. NS ns1.redes.example.` |
| `TXT` | Texto libre: verificar dominios y publicar políticas de correo como SPF (*Sender Policy Framework*) y DKIM (*DomainKeys Identified Mail*) | `"v=spf1 -all"` |
| `SRV` | Dónde está un servicio: prioridad, peso, puerto y nombre | `_chat._udp` → puerto 4433 de `chat.redes.example` |
| `SOA`, `PTR` | Inicio de autoridad; el nombre de una dirección (resolución inversa) |  |

Tres detalles cuestan caro si no se conocen. Un **CNAME** no puede convivir con otros registros en el mismo nombre, así que no se puede poner en la cima de una zona, donde ya hay SOA y NS. Un nombre con **A y AAAA** hace que el cliente intente IPv6 y IPv4 casi a la vez y se quede con la más rápida (la técnica *Happy Eyeballs*, [RFC 8305](https://www.rfc-editor.org/rfc/rfc8305)). Y **SRV** es la manera de decir un puerto sin fijarlo en el cliente: si el chat usara `_chat._udp`, cambiar de puerto sería cambiar un registro, no una aplicación. Un tipo nuevo, `HTTPS` ([RFC 9460](https://www.rfc-editor.org/rfc/rfc9460)), le avisa al navegador, antes de conectar, que el sitio habla HTTP/3: es la contraparte DNS de la cabecera `Alt-Svc` del capítulo 10.

## Cachés, TTL y el costo de cambiar un registro

Una respuesta DNS pasa por varias cachés: la del navegador, la del sistema operativo, la del resolvedor del operador. Cada una descuenta el TTL y borra la entrada al llegar a cero. Eso hace que la raíz casi no se entere: el NS de `example.` o `com.` se guarda 2 días (172.800 s), así que, después de la primera consulta de la mañana, **casi todas las consultas del mundo saltan la raíz**. También se guardan las respuestas negativas: «no existe» se recuerda según el último campo del SOA ([RFC 2308](https://www.rfc-editor.org/rfc/rfc2308)), para que un nombre equivocado no se consulte en bucle.

*Diagrama: **Una entrada de caché con TTL de 300 s.** En t=0 el resolvedor consulta al autoritativo y guarda la respuesta. En t=100 y en t=299 la entrada sigue viva: responde desde la caché, con 200 s y 1 s de TTL restante. En t=301 expiró y se vuelve a consultar. Si el operador cambia la dirección en t=10, el que consultó en t=0 sigue viendo la vieja hasta t=300.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/11-dns-a-fondo.html#11-diagrama-3))

La caché ahorra consultas, pero tiene un costo: **cambiar un registro no es instantáneo**. Si hoy cambias `chat.redes.example` a otra dirección, cada resolvedor seguirá entregando la vieja hasta que venza lo que guardó. En el peor caso, TTL segundos; en promedio, la mitad. Con 300 s la espera es de cinco minutos; con un día, de un día. Las dos perillas del TTL empujan en direcciones opuestas:

- **TTL corto** (60 s): los cambios se propagan rápido, y se puede mover un servicio entre centros de datos o cambiarlo en un incidente. Pero el autoritativo recibe más consultas y cada primera visita es más lenta.
- **TTL largo** (1 día): carga mínima, pero un cambio tarda un día, y si el servidor muere no hay forma de desviar a los clientes.

La práctica estándar para un cambio planeado es **bajar el TTL con anticipación** (al menos lo que duraba el viejo), hacer el cambio y volver a subirlo. Y hay un matiz que no se resuelve con configuración: algunos programas y resolvedores ignoran el TTL o lo estiran, así que nunca hay garantía de que todos vean el cambio a la vez.

> **Laboratorio interactivo: Cambia el TTL de un registro y simula un cambio de dirección: mira cuánto tardan los clientes en ver la nueva**
>
> Elige el TTL y mira la curva de resolvedores que ya devuelven la dirección nueva. Con 300 s (el del chat), todos la ven en 5 minutos como máximo, la mitad en unos 2 minutos y medio. Súbelo a un día y compara; bájalo a 10 s y mira cuánto crece la carga del autoritativo.
>
> En t = 0 el equipo del servidor del chat cambia el registro A de chat.redes.example de 203.0.113.10 a otra dirección. Cada resolvedor guardó la respuesta vieja en un momento distinto: le quedan entre 0 y TTL segundos de vida, al azar (semilla fija; el botón la cambia). Mientras la entrada viva, entrega la dirección vieja; al expirar, pregunta de nuevo y recibe la nueva. La curva es la fracción que ya ve la dirección nueva. Cada resolvedor renueva una vez por TTL, así que el autoritativo recibe N/TTL consultas por segundo.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/11-dns-a-fondo.html#11-lab-2

### Práctica (en la terminal): Sigue la delegación de un dominio y mira el TTL de cada respuesta

Vas a ver los tres niveles de la resolución real de un dominio público y cómo baja el TTL de una respuesta guardada. Son consultas de solo lectura. En Linux y macOS `dig +trace` recorre la jerarquía desde la raíz; en Windows no hay `dig`, y `Resolve-DnsName` le pide a tu resolvedor, que ya tiene las delegaciones en caché.

```
# Windows (PowerShell)
Resolve-DnsName -Name com -Type NS -DnsOnly
Resolve-DnsName -Name example.com -Type NS -DnsOnly
Resolve-DnsName -Name example.com -Type A -DnsOnly

# macOS y Linux
dig +trace example.com
dig example.com NS +noall +answer
dig example.com A +noall +answer
```

1. Corre la última línea dos veces con unos segundos de diferencia.
2. En Linux y macOS, en la salida de `dig +trace`, busca los tres saltos: los servidores de la raíz, los de `com.` y los de `example.com`.

**Qué observar:** el TTL del NS de `com` ronda un día (86.400 s o 172.800 s según el servidor) y el de la dirección es mucho más corto; en la segunda consulta, el TTL de la dirección **baja**, porque la sirve tu resolvedor desde su caché. En `dig +trace` se ve la delegación de la raíz al dominio de primer nivel y de este al autoritativo. Los números concretos dependen del dominio y de tu resolvedor.

## *Anycast*: trece nombres de raíz y cientos de servidores

La raíz tiene un problema: es el punto del que depende todo, y se esperaría que fuera un solo equipo. La realidad es opuesta. Hay **trece nombres** de servidores raíz, de `a.root-servers.net` a `m.root-servers.net`, operados por doce organizaciones. Trece, porque en los años ochenta la lista de direcciones tenía que caber en un paquete UDP de 512 bytes. Pero detrás de cada nombre hay **más de mil instancias** repartidas por el mundo, y la cuenta crece.

El truco es **anycast** (el prefijo se anuncia por BGP, *Border Gateway Protocol*, el capítulo 6, desde muchas sedes a la vez). Cada router elige, como siempre, el camino BGP más corto hacia ese prefijo: cada sonda o resolvedor llega a la sede más cercana en términos de BGP, sin saberlo. Si una sede cae, retira su anuncio y el tráfico fluye a la siguiente. Así se logran tres cosas: **latencia baja** (la sede más cercana responde), **reparto de la carga** (cada sede ve solo las consultas de su región) y **resistencia a ataques** de denegación de servicio, porque un diluvio de consultas se reparte entre cientos de sedes.

*Diagrama: **Anycast.** El mismo prefijo, el de un nombre raíz, se anuncia por BGP desde tres sedes: Europa, Sudamérica y Asia. Cada sonda llega a la sede más cercana por BGP: la de Madrid a la europea, el resolvedor de Quito y la sonda de Lima a la sudamericana, y la de Seúl a la asiática. Si cae la sede sudamericana, desaparece su anuncio y esos clientes pasan a otra.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/11-dns-a-fondo.html#11-diagrama-4))

Anycast funciona bien para UDP, porque cada consulta es independiente: si en medio de una ráfaga el camino BGP cambia de sede, la siguiente pregunta llega a otra y sale igual. Con TCP o con QUIC, un cambio de ruta a mitad de la conexión puede mandar los paquetes a una sede que no conoce esa conversación. Por eso los servidores anycast de conexión cuidan mucho sus anuncios, y la medición con RIPE Atlas (la red de sondas del registro regional europeo, el RIPE NCC, *Réseaux IP Européens Network Coordination Centre*) del capítulo 14 permite ver qué sede responde a cada sonda.

## Envenenamiento de caché, el ataque de Kaminsky y DNSSEC (las firmas están en Criptografía)

El DNS clásico **no autentica**: el resolvedor acepta una respuesta si coincide con su pregunta (el nombre, el tipo y el identificador de 16 bits) y llega por el puerto desde el que preguntó. Si un atacante logra colar una respuesta falsa antes que la verdadera, el resolvedor la guarda, y **todos los clientes** que dependen de él reciben la dirección del atacante hasta que venza el TTL: eso es el **envenenamiento de caché** (*cache poisoning*).

Con 65.536 identificadores posibles, adivinar parecía difícil, porque una respuesta falsa acierta con una probabilidad de 1/65.536 y, si falla, el resolvedor guarda la verdadera y hay que esperar al vencimiento del TTL para intentar de nuevo. En 2008, Dan Kaminsky mostró que no hay que esperar: se piden al resolvedor **nombres que no existen** (`aaaa.redes.example`, `aaab.redes.example`...), que nunca están en caché y fuerzan una consulta al autoritativo. En cada una, el atacante inunda al resolvedor con respuestas falsas con identificadores distintos, y cada respuesta falsa lleva en su sección de autoridad un NS falso que dice «`redes.example.` la atiende `ns1.redes.example`» y en la sección adicional el pegamento «`ns1.redes.example` es 192.0.2.66». Si una acierta, el resolvedor guarda la delegación falsa de **toda la zona**, no de un solo nombre.

*Diagrama: **El ataque de Kaminsky.** El atacante pide un nombre inventado (①), el resolvedor lo consulta al autoritativo (②) y el atacante lanza una ráfaga de respuestas con identificadores adivinados (③). Si una acierta antes que la verdadera (④), la caché queda con la delegación falsa de `redes.example.`. Cada intento cuesta un nombre nuevo y no espera al TTL. La defensa: aleatorizar también el puerto de origen y firmar la zona con DNSSEC.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/11-dns-a-fondo.html#11-diagrama-5))

Una cuenta aproximada. Con 100 respuestas falsas por intento, la probabilidad de acertar el identificador es de 100/65.536 (0,15 %); el atacante necesita unos 655 intentos, y a 20 ms cada uno (el RTT al autoritativo), unos **13 segundos**. La defensa inmediata, que todos los resolvedores aplicaron en el verano de 2008, fue **aleatorizar el puerto de origen**: el atacante debe acertar el identificador (16 bits) y el puerto (otros 16 bits como máximo, unos 4·10⁹ combinaciones): con las mismas cifras, el mismo ataque pasa de 13 segundos a unos 10 **días** (y en la práctica el rango de puertos es menor, así que es una cota optimista). Eso solo sube el costo del ataque; no lo elimina.

La defensa de fondo es **DNSSEC** ([RFC 4033](https://www.rfc-editor.org/rfc/rfc4033) a [4035](https://www.rfc-editor.org/rfc/rfc4035)), que no cifra nada: agrega **firmas digitales** a las respuestas, de modo que el resolvedor pueda verificar que vienen del dueño de la zona y no se alteraron. Cada zona tiene un par de claves; los registros se firman y la firma viaja en un registro `RRSIG` (*resource record signature*); la clave pública, en un `DNSKEY` (*DNS public key*). ¿Cómo se sabe que la clave de `redes.example.` es la verdadera? La zona de arriba publica un registro `DS` (*delegation signer*, el firmante de la delegación) con el resumen (*hash*) de esa clave, firmado con su propia clave, y así hasta la raíz, cuya clave el resolvedor ya trae configurada: el **ancla de confianza** (*trust anchor*). La raíz se firmó en 2010. Qué es una firma digital y cómo se calcula está en [Criptografía](https://aaramirez.github.io/criptografia/temario.html).

*Diagrama: **La cadena de confianza de DNSSEC.** El resolvedor confía en la clave de la raíz (el ancla). La raíz firma el `DS` de `example.`, que apunta a su clave; `example.` firma el `DS` de `redes.example.`; y `redes.example.` firma con `RRSIG` el registro `A` de `chat.redes.example`. Cada eslabón valida al siguiente. Si una firma no valida, el resolvedor responde `SERVFAIL` y no entrega la dirección.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/11-dns-a-fondo.html#11-diagrama-6))

DNSSEC tiene límites que conviene saber: no protege la **privacidad** (la consulta va en claro), añade tamaño a las respuestas (más fragmentación, más tráfico para ataques de amplificación), y obliga a la zona a firmar y a rotar claves con cuidado, porque un error de firma deja el dominio inaccesible. Por eso su adopción es parcial.

## DNS sobre HTTPS y sobre TLS: privacidad y quién ve tus consultas

Una consulta DNS clásica va por UDP 53 **en claro**: la red de la casa, el operador y cualquier intermediario ven cada nombre que consultas, aunque la conexión después esté cifrada. Dos protocolos cifran el tramo entre el portátil y el resolvedor: **DNS sobre TLS** (DoT, [RFC 7858](https://www.rfc-editor.org/rfc/rfc7858), puerto 853) y **DNS sobre HTTPS** (DoH, [RFC 8484](https://www.rfc-editor.org/rfc/rfc8484), puerto 443, que parece tráfico web), y desde 2022 **DNS sobre QUIC** (DoQ, [RFC 9250](https://www.rfc-editor.org/rfc/rfc9250)).

*Diagrama: **Quién ve el nombre que consultas.** Con DNS clásico (UDP 53), el nombre es visible en la red de la casa, en el operador, en el resolvedor y en el autoritativo. Con DoT y con DoH, la red y el operador solo ven bytes cifrados hacia el resolvedor; con DoH, ni siquiera se distingue de otro tráfico web. En todos los casos, el resolvedor y el autoritativo siguen viendo el nombre.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/11-dns-a-fondo.html#11-diagrama-7))

Hay que entender bien lo que se gana y lo que no. Se oculta el nombre a quien mira el cable, pero **cambia quién lo ve, no que alguien lo vea**: el resolvedor sigue conociendo todas tus consultas, y si lo cambias del de tu operador al de un proveedor público, le entregas ese historial a otro. Además, el nombre se filtra por otro lado: el SNI (*Server Name Indication*) del saludo TLS a menudo lo revela otra vez, salvo que se use ECH (*Encrypted Client Hello*). Los operadores de red también pierden herramientas legítimas (filtros de seguridad, control parental), y por eso los navegadores y los sistemas piden primero al resolvedor de la red si admite DoH o DoT.

> **Un caso real.** Un operador FTTH (*fiber to the home*, fibra hasta el hogar) de la región tuvo un fallo parcial: un cambio de dirección del servidor de su portal de clientes se hizo con el TTL de un día, el valor que había quedado desde años atrás. Después del cambio, el servidor viejo se apagó, y durante horas cada resolvedor que tenía la dirección vieja en caché, incluidos los de otros operadores, llevaba a los clientes a una página que no respondía. Solo el equipo que bajó a 300 s el TTL de los registros críticos, una semana antes de los cambios siguientes, evitó que se repitiera. La lección es de este capítulo: el TTL no se elige por comodidad, se elige por el tiempo que se tolera tener datos viejos.

> **En la práctica.** **Antes de un cambio de DNS, mira el TTL de lo que vas a cambiar.** Corre `dig` (o `Resolve-DnsName`) sobre el nombre y lee el TTL de la respuesta: es el tiempo máximo que algunos clientes seguirán viendo el valor viejo. Si es de horas, **bájalo primero** y espera ese mismo tiempo antes de tocar el registro. Y no apagues el servidor viejo hasta que pase el TTL original.

### Práctica (en la terminal): Consulta un resolvedor público por HTTPS

Vas a hacer una consulta DNS sobre HTTPS (DoH) con `curl`, sin ningún programa especial, y a ver los indicadores de validación. Es solo lectura.

```
# Windows (PowerShell)
curl.exe -s -H "accept: application/dns-json" "https://cloudflare-dns.com/dns-query?name=example.com&type=A"

# macOS y Linux
curl -s -H "accept: application/dns-json" "https://cloudflare-dns.com/dns-query?name=example.com&type=A"
```

1. Busca el campo `Answer` con su `TTL` y los campos `RD`, `RA` y `AD`.
2. Repite la consulta con `type=AAAA` y con un nombre inventado, como `name=noexiste-12345.example.com`, y mira el campo `Status`.

**Qué observar:** esta es la variante JSON de Cloudflare; el [RFC 8484](https://www.rfc-editor.org/rfc/rfc8484) usa el formato binario de DNS, con el tipo `application/dns-message`. `Status` 0 es `NOERROR` y 3 es `NXDOMAIN`. `AD` encendido (*authenticated data*) indica que el resolvedor validó la cadena de DNSSEC de ese dominio. Quien mira tu red solo ve una conexión HTTPS al puerto 443 de ese resolvedor, pero el proveedor del resolvedor sí ve el nombre que preguntaste.

## La idea clave

Jerarquía para delegar y caché para escalar: **el DNS responde miles de millones de consultas porque casi ninguna llega a la raíz**. Cada zona la administra su dueño, la delegación (un registro NS más su pegamento) une las zonas, y el resolvedor recorre el árbol una sola vez y recuerda cada respuesta durante su TTL. Eso hace rápido al DNS y lento cualquier cambio: el TTL es el tiempo que aceptas ver datos viejos. La falta de autenticación del DNS clásico permitió el ataque de Kaminsky; el puerto aleatorio lo encareció y DNSSEC lo cierra con firmas. Y DoT, DoH y DoQ ocultan el nombre del que mira el cable, pero no del resolvedor.

## Pruébate

### Pruébate

- **¿Por qué el archivo `HOSTS.TXT` dejó de funcionar y qué tres ideas del DNS lo reemplazan?**
  Respuesta: Porque cada cambio había que repartirlo a todas las copias, un servidor recibía todo el tráfico y los nombres chocaban. Lo reemplazan un árbol de nombres, la delegación entre zonas y las cachés con TTL.
- **¿Qué diferencia hay entre una consulta recursiva y una iterativa?**
  Respuesta: En la recursiva, el cliente pide que le traigan la respuesta completa (portátil a resolvedor). En la iterativa, cada servidor responde con lo que sabe o con una referencia a quién preguntar, y el que pregunta sigue (resolvedor a raíz, `example.` y autoritativo).
- **¿Para qué sirve el registro de pegamento?**
  Respuesta: Para resolver la circularidad de un servidor de nombres cuyo nombre está dentro de la zona que atiende: la zona de arriba guarda su dirección junto al NS, y así se puede llegar a él sin preguntarle a él mismo.
- **Con TTL de 300 s, ¿cuánto tardan, como máximo, todos los clientes en ver un cambio de dirección?**
  Respuesta: Hasta 300 s (5 minutos): cada resolvedor guardó la respuesta en un momento distinto, y la mitad la ve en unos 2 minutos y medio. Si el TTL fuera de un día, hasta un día.
- **¿Por qué hay trece nombres de raíz y más de mil servidores?**
  Respuesta: Los trece nombres vienen de que la lista de direcciones debía caber en 512 bytes. Los muchos servidores salen de usar anycast: cada nombre se anuncia por BGP desde muchas sedes, y cada cliente llega a la más cercana.
- **¿Qué agrega DNSSEC y qué no?**
  Respuesta: Agrega firmas que prueban que la respuesta viene del dueño de la zona y no fue alterada. No cifra las consultas ni oculta quién pregunta; para eso están DoT, DoH y DoQ.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es EDNS Client Subnet (ECS) y qué problema de privacidad plantea cuando un resolvedor lo envía al autoritativo?
   Pista: busca «EDNS Client Subnet [RFC 7871](https://www.rfc-editor.org/rfc/rfc7871) privacy».
2. ¿Qué son los ataques de amplificación con DNS y qué son los límites de tasa de respuesta (RRL)?
   Pista: busca «DNS amplification attack response rate limiting».
3. ¿Qué son NSEC y NSEC3, y qué problema resuelven en DNSSEC?
   Pista: busca «NSEC NSEC3 authenticated denial of existence».
4. ¿Qué es la codificación 0x20 y cómo agrega entropía a una consulta?
   Pista: busca «DNS 0x20 encoding case randomization».
5. ¿Qué es la minimización de nombres de consulta (*QNAME minimisation*)?
   Pista: busca «[RFC 9156](https://www.rfc-editor.org/rfc/rfc9156) QNAME minimisation».

## Para saber más

### Para saber más

- [RFC 1034: conceptos y servicios del DNS](https://www.rfc-editor.org/rfc/rfc1034) · el diseño original de Mockapetris, en inglés
- [Los servidores raíz, con su mapa de instancias](https://root-servers.org/) · las organizaciones, los trece nombres y las sedes, en inglés
- [Una breve nota sobre el ataque de Kaminsky](https://www.kb.cert.org/vuls/id/800113) · el aviso de seguridad de 2008, en inglés
- [RFC 9364: DNSSEC (BCP 237)](https://www.rfc-editor.org/rfc/rfc9364) · el resumen oficial de las especificaciones de DNSSEC y su cadena de confianza, en inglés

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

---

# El router por dentro y las redes definidas por software

*En capítulos anteriores el router era una caja que mira la dirección de destino y elige un puerto. Este capítulo la abre. Por dentro hay una matriz de conmutación, una memoria especial que busca prefijos en un solo ciclo y un planificador que decide quién sale primero cuando hay cola. Después se sube un piso: ¿y si el cerebro de todos los routers viviera en un solo programa? Eso es la red definida por software, y de ahí salen los centros de datos y las nubes de hoy.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/redes-de-computadoras/13-el-router-y-la-red-programable.html.

El material de Computación está en proceso de curado: puede tener errores.

## El router por dentro: puertos, matriz de conmutación, búsqueda en TCAM y bloqueo en la cabeza de la fila

En el capítulo 4 vimos qué hace un router con cada datagrama: buscar el prefijo más largo y reenviar. Aquí vemos **con qué** lo hace. Imagina un aeropuerto. Los pasajeros llegan por puertas de entrada, un sistema decide a qué puerta de embarque va cada uno, una red de pasillos los lleva y cada puerta de salida los forma en fila. Un router tiene las mismas cuatro piezas:

1. **Puertos de entrada** (*input ports*): terminan el enlace (capa física y de enlace), leen la cabecera, y **buscan** el puerto de salida en la tabla de reenvío (*forwarding table*, FIB, *Forwarding Information Base*).
2. **Matriz de conmutación** (*switching fabric*): lleva el paquete de un puerto de entrada a uno de salida. La más usada es el **crossbar** (conmutador de barras cruzadas): una rejilla de entradas por salidas donde cada cruce se abre o se cierra, de modo que varios pares entrada-salida distintos transfieren a la vez.
3. **Puertos de salida** (*output ports*): guardan los paquetes en un búfer, los ordenan según una política (el apartado 3) y los transmiten.
4. **Procesador de enrutamiento** (*routing processor*): corre OSPF (*Open Shortest Path First*) y BGP (*Border Gateway Protocol*) y llena la tabla. No toca los paquetes de datos (el apartado 2).

El presupuesto de tiempo explica el diseño. Un paquete mínimo de 64 B ocupa en el cable 84 B (con 8 B de preámbulo y 12 B de hueco entre tramas): 672 bits. A 10 Gbps llega uno cada 67,2 ns (14,88 millones por segundo); a 100 Gbps, uno cada **6,7 ns** (148,8 millones por segundo). En 6,7 ns un procesador general ejecuta unas pocas decenas de instrucciones, y el acceso a la memoria principal tarda ya 60 ns, según los números de [Arquitectura del computador](https://aaramirez.github.io/arquitectura-del-computador/11-jerarquia-de-memoria.html). Por eso la búsqueda no se hace con el trie binario del capítulo 4, sino con hardware.

La pieza clave es la **TCAM** (*Ternary Content-Addressable Memory*, memoria direccionable por contenido ternaria). Una memoria normal te da el contenido de una dirección; una CAM te da la dirección de un contenido, comparando la clave con **todas** las filas a la vez. La versión **ternaria** permite que cada bit valga 0, 1 o «no importa» (X), y eso es justo un prefijo: `203.0.113.0/24` es una fila con los 24 primeros bits fijos y los 8 últimos en X. Si varias filas coinciden, un circuito elige la de **prefijo más largo** (las filas se guardan ordenadas por longitud). Resultado: una búsqueda por ciclo, sin importar cuántos prefijos haya. El precio es que cada celda es más grande que la de una SRAM (*Static Random-Access Memory*) normal y consume bastante más energía, porque compara todas las filas a la vez: por eso las TCAM son pequeñas y caras, y la tabla de Internet tiene que caber en ellas.

*Diagrama: **Un router por dentro.** Tres entradas con su cola, cada paquete marcado con el puerto de salida al que va; la matriz crossbar; tres salidas. El primer paquete de la entrada 2 (en rojo) quiere la salida 1, que la entrada 1 ya ocupa; el segundo, que va a la salida 3, libre, no puede adelantarlo. Abajo, el presupuesto: 6,7 ns por paquete a 100 Gbps y el límite del 58,6 % con cola de entrada FIFO (*first in, first out*: sale primero lo que llegó primero).* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/13-el-router-y-la-red-programable.html#13-diagrama-1))

Aquí aparece el problema clásico, el **bloqueo en la cabeza de la fila** (*head-of-line blocking*, HOL). Si cada entrada tiene una sola cola FIFO y el primer paquete espera una salida ocupada, **todos los que están detrás esperan también**, aunque sus salidas estén libres. Karol, Hluchyj y Morgan demostraron en 1987 que, con tráfico uniforme y muchos puertos, un conmutador así no pasa del **2 − √2 ≈ 58,6 %** de su capacidad. Hay dos remedios: poner el búfer **a la salida** (pero entonces la matriz debe ir N veces más rápido, porque N entradas pueden mandar a la misma salida) o usar **colas virtuales por salida** (*virtual output queues*, VOQ) en cada entrada, con un algoritmo de asignación como iSLIP (de Nick McKeown) que empareja entradas con salidas libres en cada ciclo. Los routers actuales usan las VOQ.

## Plano de control y plano de datos: calcular rutas despacio, reenviar a la velocidad del hardware

Un router hace dos trabajos con ritmos totalmente distintos.

- El **plano de control** (*control plane*) decide **qué** rutas existen: intercambia mensajes con los vecinos, corre Dijkstra (OSPF, capítulo 5) o elige caminos con BGP (capítulo 6), y llena la **tabla de rutas** (RIB, *Routing Information Base*). Trabaja en segundos y en un procesador de propósito general.
- El **plano de datos** (*data plane*) **aplica** esas decisiones a cada paquete, en nanosegundos y en hardware. Consulta la FIB, que es la versión compacta de la RIB: para cada prefijo, solo el mejor puerto de salida.

> **Imagínalo así.** Una empresa de reparto. En la oficina, un equipo estudia mapas y tráfico y escribe cada mañana la hoja de rutas («lo que va a Mirador sale por la puerta 3»). En el muelle, los operarios no estudian nada: miran la etiqueta de cada caja y la mandan por la puerta que dice la hoja. La oficina es lenta e inteligente; el muelle es rapidísimo y no piensa. Si la oficina cambia la hoja, los operarios la reciben cuando está lista, y mientras tanto siguen con la vieja.

El router `R-B` de la red troncal de Fibra Ejemplo en el barrio Bellavista lo muestra. Su plano de control aprendió la topología de la ciudad y corrió Dijkstra desde sí mismo. Si miras las distancias en kilómetros (el costo OSPF es el largo de la avenida), el resultado es R 2, E 6, P 6, V 6, D 8, C 9 y M 9. Lo que baja al plano de datos no son las distancias, solo el **siguiente salto** de cada destino: C por P, D por R, E por E, M por R, P por P, R por R y V por R.

*Diagrama: **Los dos planos de R-B.** Arriba, el plano de control: los anuncios de OSPF y BGP, Dijkstra, la tabla de rutas y la FIB derivada, con la FIB de R-B. Abajo, el plano de datos: entrada, búsqueda en la FIB, matriz y salida. Cuando el enlace P–B cae, el control recalcula (de B a C el camino pasa a ser B-R-V-C, costo 10); mientras la FIB nueva no esté instalada, el plano de datos sigue con la vieja y descarta lo que iba por P.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/13-el-router-y-la-red-programable.html#13-diagrama-2))

La separación tiene una consecuencia práctica: **los paquetes que necesitan al procesador de control** (los que llevan opciones raras, los que agotan su TTL (el contador de saltos) y piden un ICMP (*Internet Control Message Protocol*) de «tiempo excedido», los que van al propio router) pasan por una vía lenta, la *slow path*. Es la razón por la que `traceroute` mide mal: el router responde con el procesador, no con el hardware (capítulo 14). También por eso un router saturado de tráfico de control (por ejemplo, un ataque de ICMP) puede dejar de actualizar sus rutas aunque siga reenviando datos.

### Práctica (en la terminal): Lee la tabla de rutas de tu propio computador

Vas a ver la tabla de reenvío de tu equipo, que es una versión mínima de la de un router: unos pocos prefijos y un siguiente salto. Los comandos solo leen.

```
# Windows (PowerShell)
Get-NetRoute -AddressFamily IPv4 | Sort-Object RouteMetric | Select-Object DestinationPrefix, NextHop, RouteMetric, InterfaceAlias

# macOS
netstat -rn -f inet

# Linux
ip route
```

1. Busca la **ruta por defecto** (`0.0.0.0/0` o `default`): su siguiente salto es el router de tu casa.
2. Busca la ruta de tu red local (por ejemplo, `192.168.1.0/24`): no tiene siguiente salto, la red está conectada directamente.
3. Si puedes, pregúntale al sistema qué ruta usaría hacia una dirección, con estos comandos (solo leen):

```
# Windows (PowerShell)
Find-NetRoute -RemoteIPAddress 203.0.113.10

# macOS
route -n get 203.0.113.10

# Linux
ip route get 203.0.113.10
```

**Qué observar:** el prefijo más largo gana: una dirección de tu red local sale por la ruta de `/24`, y todas las demás por `/0`. Es la misma regla que aplica una TCAM, con 3 filas en lugar de un millón.

## Planificación de colas: FIFO, prioridad, *round robin* ponderado y *fair queuing*

El puerto de salida tiene un problema: pueden llegar paquetes de varios flujos a la vez y solo uno sale por vez. El **planificador** (*scheduler*) decide el orden. Esa decisión es lo que se llama calidad de servicio vista desde dentro del router (la del operador, con sus clases y sus contratos, está en [Cómo funciona un telco](https://aaramirez.github.io/telco/26-calidad-de-servicio.html)).

- **FIFO**: sale lo primero que llegó. Es lo más simple y lo que usan los enlaces sin política. Un flujo que manda mucho llena la cola y todos esperan lo mismo.
- **Prioridad estricta** (*strict priority*): se atiende siempre la cola de mayor prioridad que tenga algo. La voz sale casi sin esperar, pero si el flujo prioritario ocupa todo el enlace, los demás **mueren de hambre** (*starvation*).
- ***Round robin* ponderado** (*Weighted Round Robin*, WRR): se recorren las colas por turnos y se atiende en cada una un número de paquetes proporcional a su peso. Con paquetes de tamaños distintos reparte paquetes, no bytes; **DRR** (*Deficit Round Robin*, Shreedhar y Varghese, 1995) lo arregla con un crédito de bytes por cola.
- ***Fair queuing*** y su versión ponderada **WFQ** (*Weighted Fair Queuing*; Demers, Keshav y Shenker, 1989): el ideal es servir bit a bit un poco de cada flujo (un reparto «fluido»); como los paquetes son indivisibles, se calcula para cada uno una **marca de fin virtual** (*virtual finish time*), la hora a la que terminaría en el modelo fluido, y sale el de marca menor. Con pesos, cada flujo recibe una fracción garantizada del enlace; y un flujo que pide menos de su parte deja el resto a los demás.

La figura usa la misma cola de ocho paquetes con tres políticas. El enlace es de 10 Mbps; el flujo A tiene tres paquetes de 1.500 B (1,2 ms cada uno), el B tres de 1.000 B (0,8 ms) y el C dos de 200 B (0,16 ms), llegados en el orden A1 B1 C1 A2 B2 C2 A3 B3.

*Diagrama: **El mismo trabajo en tres órdenes.** FIFO los saca tal como llegaron: C2 sale a 4,32 ms. Con prioridad C > B > A, C termina a 0,32 ms y B a 2,72 ms, pero A espera hasta 6,32 ms. Con fair queuing, C termina a 0,32 ms, B a 5,12 ms y A a 6,32 ms: cada flujo recibe turno sin que ninguno quede relegado. Los tres terminan todo a los 6,32 ms: el planificador reparte la espera, no la elimina.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/13-el-router-y-la-red-programable.html#13-diagrama-3))

Esa última frase es la lección: un planificador **no crea capacidad**. Mientras haya trabajo pendiente el enlace no queda ocioso, así que el instante en que se vacía todo el trabajo (6,32 ms aquí) es el mismo con cualquier orden. De ahí sale la ley de conservación de Kleinrock: lo que se conserva es el trabajo pendiente y, con él, la suma de las esperas de cada paquete ponderada por su tiempo de transmisión (16,83 ms² en el ejemplo, con los tres órdenes). El retardo medio por paquete no se conserva: la suma de los instantes de salida de los ocho paquetes es 29,04 ms con FIFO y 21,6 ms con prioridad. Lo que cambia es **quién** espera. Con prioridad, la voz casi no espera y la descarga paga la cola de todos.

> **Laboratorio interactivo: Un router con tres entradas y una salida: cambia la planificación y mira el retardo de cada flujo**
>
> Elige FIFO, prioridad, fair queuing o WFQ con pesos 1:4:2, y mueve las tasas del vídeo y de la descarga. Con los valores del capítulo (vídeo 6 Mbps, descarga 8 Mbps) la oferta es 14,08 Mbps sobre un enlace de 10: la voz espera unos 200 ms con FIFO y menos de 1 ms con los otros tres. Baja las tasas hasta que la suma quede por debajo de 10 Mbps y mira cómo el planificador deja de importar.
>
> Un enlace de salida de 10 Mbps (1.250 B por ms) y tres flujos de entrada durante 1 s: voz (200 B cada 20 ms, 80 kbps), vídeo y descarga. Barras: retardo medio en escala logarítmica, hasta 1 s. Prioridad: voz, vídeo y descarga, de mayor a menor. Fair queuing es la aproximación SCFQ con paquetes: cada paquete recibe una marca de fin virtual y sale el de marca menor. Con los valores del capítulo (vídeo 6 Mbps, descarga 8 Mbps) la oferta es 14,08 Mbps y la cola crece.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/13-el-router-y-la-red-programable.html#13-lab-1

Un detalle de diseño: las colas **no** se resuelven solo con planificación. Cuando el búfer se llena hay que **descartar**, y la política de descarte es la del capítulo 9: *tail drop* (tirar lo que llega a una cola llena), RED (*Random Early Detection*, descarte aleatorio anticipado) y CoDel (*Controlled Delay*, descarte según cuánto tiempo lleva esperando un paquete). Planificador y política de descarte van juntos.

## SDN: un controlador lógicamente centralizado y la abstracción coincidencia-acción de OpenFlow

Los routers tradicionales son cajas cerradas: cada una trae su plano de datos y su plano de control, y se configuran una por una por línea de comandos. Si quieres que todos reenvíen según una política nueva, esperas a que el fabricante la implemente y la repites en cientos de cajas. La **red definida por software** (*Software-Defined Networking*, SDN) propone:

1. **Separar** el plano de control del de datos y ponerlos en cajas distintas.
2. Que el control viva en un **controlador** (*controller*) con la vista completa de la red, **lógicamente centralizado** (en la práctica, un grupo de réplicas, para que no sea un punto único de falla).
3. Que los switches sean simples: **tablas de coincidencia y acción** que el controlador llena.

La abstracción de **OpenFlow** (McKeown y colegas, 2008) lo resume. Cada fila de una **tabla de flujos** (*flow table*) tiene tres partes: los **campos a coincidir** (*match*: puerto de entrada, direcciones MAC, direcciones IP, protocolo, puertos; con prefijos y comodines), una **acción** (reenviar por un puerto, descartar, reescribir un campo, enviar al controlador) y **contadores**. Con ese modelo, un solo tipo de dispositivo hace de varias cosas, según las filas que se le pongan:

| Función | Coincidencia | Acción |
|---|---|---|
| **Enrutador** | prefijo de destino | reescribir MAC y salir por un puerto |
| **Switch** | MAC de destino | salir por un puerto |
| **Cortafuegos** | puerto, protocolo, prefijo | descartar o permitir |
| **Balanceador** | dirección de origen | reescribir el destino a un servidor y salir |
| **NAT** | dirección y puerto | reescribir origen o destino y puerto |

*Diagrama: **OpenFlow, paso a paso.** El primer paquete de un flujo no coincide con ninguna fila (*table miss*): el switch se lo manda al controlador en un Packet-In (mensaje «paquete entrante»). El controlador decide con su vista de la red, instala una regla con Flow-Mod (modificación de la tabla de flujos) y devuelve el paquete con Packet-Out. Los siguientes paquetes coinciden con la fila y salen sin que el controlador intervenga. Abajo, la fila instalada y sus contadores.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/13-el-router-y-la-red-programable.html#13-diagrama-4))

Esto se parece al caché: el primer paquete paga el viaje de ida y vuelta al controlador (milisegundos) y los demás van a velocidad de hardware. Los controladores reales eligen entre reglas **reactivas** (instaladas al ver el primer paquete) y **proactivas** (instaladas por adelantado, para que ninguna conexión espere). Google describió en 2013 (la red B4, entre sus centros de datos) un control centralizado de la ingeniería de tráfico con OpenFlow, y los grandes centros de datos usan variantes de SDN en sus redes superpuestas. Lo que en OpenFlow es un protocolo entre controlador y switch (*southbound*), en el otro lado (*northbound*) es una interfaz de programación para las aplicaciones de red; por ejemplo, ONOS y OpenDaylight son controladores de código abierto. La automatización de la red de un operador, con herramientas más sencillas que SDN completo, está en [Cómo funciona un telco](https://aaramirez.github.io/telco/30-automatizacion-de-red.html).

> **Laboratorio interactivo: Un controlador SDN en la página: escribe reglas coincidencia-acción y mira los paquetes que cumplen cada una**
>
> Carga el cortafuegos, el balanceador o el enrutador y mira, para siete paquetes de muestra, qué regla gana y qué acción se aplica. Edita las reglas en el cuadro: cambia una prioridad, agrega una regla que descarte el DNS o saca una y mira el paquete que cae en el *table miss* y pasa al controlador.
>
> Campos: `src` y `dst` (una dirección o un prefijo /n), `proto` (tcp, udp), `dport`. Acciones: `drop`, `out:N` (sale por el puerto N), `set_dst=IP,out:N` (reescribe el destino y sale) y `controller`. Gana la regla de mayor prioridad que coincide; si ninguna coincide, el switch envía el paquete al controlador (*table miss*).
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/13-el-router-y-la-red-programable.html#13-lab-2

El costo es la dependencia del controlador. Un controlador caído no tumba los flujos ya instalados, pero impide los nuevos y los cambios, y un controlador con un error puede apagar toda la red en un solo comando. Por eso la mayoría de los despliegues reales mezcla SDN para la política con protocolos de enrutamiento tradicionales para la supervivencia.

## P4: programar el plano de datos y definir tus propias cabeceras

OpenFlow fijó los **campos** que un switch puede mirar (Ethernet, IP, TCP...). Si inventas un protocolo nuevo, hay que esperar a que el chip lo entienda. **P4** (*Programming Protocol-independent Packet Processors*; Bosshart y colegas, 2014) va un nivel más abajo: en lugar de elegir entre campos que el chip ya conoce, **tú defines las cabeceras** y cómo se procesan. Un programa P4 tiene:

1. **Cabeceras** (*headers*): la forma de cada una, campo por campo y en bits.
2. Un **analizador** (*parser*): una máquina de estados que dice en qué orden se extraen las cabeceras («si el tipo de Ethernet es IPv4, extrae IPv4; si el protocolo es UDP, extrae UDP y luego mi cabecera»).
3. **Tablas de coincidencia y acción** de entrada y de salida, con sus acciones.
4. Un **reensamblador** (*deparser*) que escribe las cabeceras de vuelta.

El chip, mientras tanto, sigue siendo una tubería (*pipeline*) de etapas, como el pipeline del procesador de Arquitectura: el paquete avanza por el analizador, las tablas de entrada, la cola, las tablas de salida y el reensamblador, y en cada etapa se procesa un paquete distinto a la vez.

*Diagrama: **La tubería de un switch P4.** El programa (arriba, a la izquierda) define cabeceras, analizador y tablas; el plano de control (a la derecha) las llena en ejecución. El analizador extrae Ethernet, IPv4, UDP y una cabecera hipotética de 2 bytes con la sala (una variante del chat sobre UDP sin cifrar, no el chat v4). Una tabla de entrada decide el puerto según la sala: algo que un switch con campos fijos no entiende.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/13-el-router-y-la-red-programable.html#13-diagrama-5))

Un ejemplo sencillo, que **no** es el chat v4 (ese va cifrado dentro de QUIC y un switch no podría leer nada): imagina una variante hipotética del chat sobre UDP sin cifrar que llevara, delante de cada mensaje, 2 bytes con el número de la **sala**. Un switch P4 que entienda esa cabecera reenvía los mensajes de la sala 7 al puerto 2 sin que un servidor los lea. Con OpenFlow clásico habría que usar un campo que ya existe y reutilizarlo; con P4 la cabecera se declara. En la práctica, P4 se usa para medir (telemetría dentro de la red, que añade a cada paquete la hora y el tamaño de las colas por las que pasó), para balanceadores y cortafuegos de alta velocidad, y en la investigación de protocolos nuevos. Se compila hacia chips específicos (Intel Tofino fue el más conocido), hacia tarjetas de red programables y hacia un conmutador de software de referencia (BMv2, *Behavioral Model version 2*), y esa última opción es la que se usa para aprender.

## Redes de centros de datos: topologías Clos, ECMP y balanceo de carga

Un centro de datos tiene decenas de miles de servidores que se hablan casi todo el tiempo entre sí (tráfico «este-oeste»: la búsqueda de una página consulta cientos de servidores). El árbol tradicional (hojas, agregación, núcleo) tiene un cuello de botella arriba: la raíz debe aguantar todo. La solución es una topología **Clos** (por Charles Clos, que la ideó en 1953 para centrales telefónicas), popularizada en los centros de datos como **fat-tree** por Al-Fares y colegas en 2008. En su versión de dos niveles (*leaf-spine*), cada switch de **hoja** (*leaf*), donde se conectan los servidores, se une a **todos** los switches **superiores** (*spine*). Con 4 hojas y 4 superiores hay 16 enlaces; entre dos hojas cualesquiera hay **4 rutas distintas de igual costo y de solo dos saltos**.

*Diagrama: **Red Clos de dos niveles.** Cuatro hojas abajo, cuatro superiores arriba y un enlace de cada hoja a cada superior (16 enlaces). El flujo marcado va de la hoja 1 a la hoja 4 por el superior 2: el hash de su quíntupla lo eligió entre las 4 rutas. Si cae un superior, el flujo se mueve a otro y quedan 3 rutas. Para crecer se agregan superiores (más ancho de banda entre hojas) o hojas (más servidores), sin cambiar el diseño.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/13-el-router-y-la-red-programable.html#13-diagrama-6))

Repartir el tráfico entre esas rutas es **ECMP** (*Equal-Cost Multi-Path*, [RFC 2992](https://www.rfc-editor.org/rfc/rfc2992)). El switch calcula un **hash de la quíntupla** del paquete (dirección y puerto de origen, dirección y puerto de destino, protocolo) y usa el resultado para elegir un siguiente salto entre las rutas de igual costo. Dos propiedades:

- **Todos los paquetes de un flujo siguen el mismo camino**, así que no llegan desordenados. Por eso TCP no sufre.
- **El reparto es estadístico, no perfecto**: con pocos flujos, algunos enlaces reciben más que otros, y un **flujo elefante** (*elephant flow*: una copia de respaldo o un entrenamiento, uno solo que ocupa mucho ancho de banda) no se puede partir: va entero por una ruta y la satura aunque las otras estén vacías.

Cuando se cae un switch superior, hay que redistribuir. Con el **módulo simple** (`hash mod número_de_rutas`), cambiar de 4 a 3 rutas reasigna la mayoría de los flujos, y los que se mueven pueden llegar desordenados o rotos. El **hash resiliente** (*resilient hashing*, o consistente) reasigna **solo** los flujos del switch caído y deja intactos los demás. El laboratorio lo mide.

> **Laboratorio interactivo: Una red Clos de dos niveles: cambia el número de rutas iguales y mira cómo ECMP reparte los flujos y qué pasa al caer un switch**
>
> Con 4 rutas y 24 flujos de 1 Gbps el reparto es 5, 7, 6 y 6 Gbps. Convierte uno de los flujos en un elefante de 20 Gbps (la carga total pasa a 43 Gbps) y mira un enlace al 65 %. Con una sola ruta, el flujo elefante deja el enlace sobre 40 Gbps. Haz caer un switch superior: compara cuántos flujos cambian de ruta con el módulo simple y con el hash resiliente.
>
> Cuatro switches de hoja y hasta cuatro superiores; cada enlace hoja-superior es de 40 Gbps. Los flujos (1 Gbps cada uno, salvo el elefante de 20) van de la hoja 1 a la hoja 4 y cada switch elige el superior con un hash del flujo. Módulo simple: al caer un superior se recalcula todo con las rutas que quedan. Hash resiliente: solo cambian los flujos del superior caído. Con los valores iniciales (4 rutas, 24 flujos, semilla 1) la carga es 5, 7, 6 y 6 Gbps.
>
> Se usa en la página: https://aaramirez.github.io/redes-de-computadoras/13-el-router-y-la-red-programable.html#13-lab-3

El mismo mecanismo reparte la carga hacia los **servidores**: un **balanceador de carga** (*load balancer*) de capa 4 reparte las conexiones nuevas entre varios servidores con un hash de la quíntupla (así todos los paquetes de una conexión van al mismo servidor) y los de capa 7 miran el contenido (HTTP) para decidir. La diferencia, y cómo se construyen en software con colas por núcleo, está en [Backend y APIs](https://aaramirez.github.io/backend/temario.html).

## Virtualización de redes: túneles VXLAN y redes superpuestas en la nube

En la nube, miles de clientes comparten la misma red física, y cada uno cree tener la suya, con sus propias direcciones (dos clientes pueden usar `10.0.0.0/24`) y sus propias reglas. El truco es la **red superpuesta** (*overlay*) con **túneles**: el paquete del cliente (el **interno**) se mete dentro de otro paquete (el **externo**) que se enruta por la red física (la **subyacente**, *underlay*).

**VXLAN** (*Virtual eXtensible LAN*, [RFC 7348](https://www.rfc-editor.org/rfc/rfc7348)) hace eso con la trama Ethernet completa del cliente. La encapsula así:

| Capa | Bytes | Qué lleva |
|---|---|---|
| Ethernet externa | 14 | MAC del VTEP de origen y del siguiente salto de la red subyacente (cambia en cada salto) |
| IP externa | 20 | Dirección del servidor de origen y del de destino |
| UDP | 8 | Puerto de destino 4789; el de origen sale de un hash de la trama interna |
| Cabecera VXLAN | 8 | El **VNI** de 24 bits (*VXLAN Network Identifier*) que identifica la red del cliente |
| Trama interna | 1.514 | La trama original del cliente, completa |

*Diagrama: **VXLAN paso a paso.** VM-1 (`10.0.0.5`) envía una trama a VM-2 (`10.0.0.9`), que vive en otro servidor. ① La trama interna sale de VM-1; ② el VTEP (*VXLAN Tunnel Endpoint*, el extremo del túnel) de origen busca en su tabla dónde está VM-2 (el servidor `172.16.2.12`) y la encapsula con el VNI 5001; ③ el paquete externo sale a la red subyacente; ④ la red lo enruta como cualquier otro paquete, con la MAC externa distinta en cada salto; ⑤ el VTEP de destino quita las cabeceras externas y ⑥ entrega la trama interna intacta. Abajo, las cabeceras de la trama externa y sus 50 B de costo.* ([ver el diagrama](https://aaramirez.github.io/redes-de-computadoras/13-el-router-y-la-red-programable.html#13-diagrama-7))

El VNI de 24 bits permite 16.777.216 redes virtuales, frente a las 4.094 de una VLAN (*Virtual LAN*) de 12 bits (capítulo 3). La cabecera añadida suma **50 B**: una trama interna de 1.514 B (1.500 B de MTU, el tamaño máximo de paquete, más 14 de Ethernet) se convierte en un paquete IP de 1.550 B, así que la red subyacente necesita una MTU de al menos 1.550 B (en los centros de datos se usan tramas jumbo de 9.000 B) o el tráfico se fragmentaría. Fíjate en el puerto UDP de origen: sale de un hash de la trama interna para que **ECMP** del subyacente reparta los túneles entre las rutas. Es el caso de manual de cómo un diseño toma en cuenta al otro.

Los extremos del túnel (los VTEP) suelen vivir en el **conmutador virtual** del servidor, como Open vSwitch (un conmutador virtual de código abierto), que se programa con OpenFlow: la SDN y la virtualización se juntan. El controlador sabe en qué servidor vive cada máquina virtual y programa los túneles; cuando una máquina migra, solo cambia la fila de «a qué servidor enviar» y la máquina conserva su dirección. Las nubes públicas hacen lo mismo con otros nombres y otras cabeceras (Geneve es el sucesor genérico de VXLAN).

> **Un caso real.** Un operador FTTH de la región montó la red de su centro de datos con dos niveles de switches (hojas y superiores) y balanceo ECMP. Al principio de cada mes, una tarea de respaldo copiaba varios terabytes entre dos servidores y el tráfico de otras aplicaciones se volvía lento justo en esa hora. Las gráficas mostraban un enlace superior al 100 % y los otros tres por debajo del 30 %: todo el respaldo era una sola conexión TCP, un flujo elefante que el hash asignaba entero a una ruta. La corrección fue abrir varias conexiones paralelas por la copia, con puertos de origen distintos, para que el hash las repartiera. Con ello el enlace saturado bajó a un nivel normal y las otras aplicaciones dejaron de sentir el respaldo.

> **En la práctica.** **Mide por flujo, no por promedio.** Cuando una red Clos «tiene capacidad de sobra» pero un servicio se queja, mira la carga **por enlace** y no el promedio: un solo flujo grande puede saturar una ruta mientras las otras están libres. Dos remedios habituales: dividir el flujo en varios con puertos distintos y, si la plataforma lo permite, ECMP por paquete o por pequeñas ráfagas (*flowlets*), con cuidado con el desorden.

## La idea clave

Un router separa dos trabajos: el **plano de control** calcula rutas despacio (Dijkstra, BGP) y el **plano de datos** las aplica en nanosegundos con una tabla compilada en hardware (la TCAM, que busca el prefijo más largo en un ciclo). Dentro del puerto de salida, el **planificador** decide quién espera: FIFO, prioridad o *fair queuing* reparten el mismo retardo de maneras distintas, pero no lo eliminan. **SDN** lleva esa separación al extremo: un controlador central decide y los switches ejecutan tablas de **coincidencia y acción**; **P4** deja que tú definas las cabeceras. Y en el centro de datos, una red Clos con **ECMP** reparte los flujos entre rutas iguales, y **VXLAN** monta miles de redes virtuales encima de la misma física.

## Pruébate

### Pruébate

- **¿Por qué la búsqueda de un router a 100 Gbps no puede hacerse con un procesador general y una tabla en memoria?**
  Respuesta: Porque llega un paquete de 64 B cada 6,7 ns y un acceso a memoria principal tarda unos 60 ns. Se usa una TCAM, que compara la dirección con todos los prefijos a la vez y responde en un ciclo.
- **¿Qué es el bloqueo en la cabeza de la fila y cómo se evita?**
  Respuesta: Es que el primer paquete de una cola de entrada espera una salida ocupada y detiene a todos los de atrás, aunque sus salidas estén libres; limita el rendimiento a 58,6 % con tráfico uniforme. Se evita con colas virtuales por salida o con un búfer a la salida.
- **Con la cola A1 B1 C1 A2 B2 C2 A3 B3, ¿cuándo sale el último paquete de C con FIFO y con prioridad C > B > A?**
  Respuesta: Con FIFO a los 4,32 ms y con prioridad a los 0,32 ms. El último paquete de todos sale a los 6,32 ms en ambos casos.
- **¿Qué diferencia hay entre el plano de control y el de datos de R-B?**
  Respuesta: El de control corre OSPF y Dijkstra y construye la tabla de rutas; el de datos solo consulta la FIB (C por P, D por R, E por E, M por R, P por P, R por R, V por R) y reenvía cada paquete.
- **¿Por qué un flujo elefante no se reparte con ECMP, y qué pasa si cae un switch superior con módulo simple?**
  Respuesta: ECMP asigna cada flujo entero a una ruta para no desordenar los paquetes, así que uno solo grande satura una. Con módulo simple, cambiar el número de rutas reasigna casi todos los flujos; con hash resiliente solo cambian los del switch caído.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un switch de «sin bloqueo» (*non-blocking*) y qué relación de sobresuscripción (*oversubscription*) usan los diseños de centros de datos?
   Pista: busca «leaf spine oversubscription ratio».
2. ¿Qué son los *flowlets* y cómo permiten balancear por ráfagas sin desordenar los paquetes de un flujo?
   Pista: busca «flowlet switching CONGA load balancing».
3. ¿Cómo se ponen de acuerdo las réplicas de un controlador sobre el estado de la red, y qué papel cumple el consenso con Raft en ONOS?
   Pista: busca «ONOS distributed core Raft consensus».
4. ¿Qué es P4Runtime y qué papel cumple entre el controlador y un switch P4?
   Pista: busca «P4Runtime specification».
5. ¿Qué diferencia hay entre VXLAN, Geneve y GRE para una red superpuesta?
   Pista: busca «Geneve [RFC 8926](https://www.rfc-editor.org/rfc/rfc8926) VXLAN comparison».
6. ¿Qué es la separación de planos en un router moderno con «arranque elegante» (*graceful restart*) y cuál es su riesgo?
   Pista: busca «OSPF graceful restart [RFC 3623](https://www.rfc-editor.org/rfc/rfc3623)».

## Para saber más

### Para saber más

- [RFC 7348: Virtual eXtensible Local Area Network (VXLAN)](https://www.rfc-editor.org/rfc/rfc7348) · el estándar de VXLAN, en inglés
- [RFC 2992: Analysis of an Equal-Cost Multi-Path Algorithm](https://www.rfc-editor.org/rfc/rfc2992) · cómo se reparten los flujos entre rutas iguales, en inglés
- [P4: Programming Protocol-Independent Packet Processors](https://arxiv.org/abs/1312.1719) · el artículo que presenta P4, en inglés
- [OpenFlow Switch Specification 1.5.1](https://opennetworking.org/wp-content/uploads/2014/10/openflow-switch-v1.5.1.pdf) · tablas de flujos, coincidencias y acciones, en inglés
- [Jupiter Rising: A Decade of Clos Topologies and Centralized Control in Google's Datacenter Network](https://research.google/pubs/jupiter-rising-a-decade-of-clos-topologies-and-centralized-control-in-googles-datacenter-network/) · una década de redes Clos reales, en inglés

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
