---
titulo: "Control de congestión: compartir una red sin colapsarla"
curso: "Redes de computadoras"
posicion: "Capítulo 09 de 14"
url: https://aaramirez.github.io/redes-de-computadoras/09-control-de-congestion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
