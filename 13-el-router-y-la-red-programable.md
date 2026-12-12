---
titulo: "El router por dentro y las redes definidas por software"
curso: "Redes de computadoras"
posicion: "Capítulo 13 de 14"
url: https://aaramirez.github.io/redes-de-computadoras/13-el-router-y-la-red-programable.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
