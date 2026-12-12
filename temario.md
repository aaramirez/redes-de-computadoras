---
titulo: "Tabla de contenido"
curso: "Redes de computadoras"
url: https://aaramirez.github.io/redes-de-computadoras/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
