---
titulo: "Un chat con un *socket*: la red vista desde el programa"
curso: "Redes de computadoras"
posicion: "Capítulo 01 de 14"
url: https://aaramirez.github.io/redes-de-computadoras/01-un-chat-con-un-socket.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
