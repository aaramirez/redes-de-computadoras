---
titulo: "DNS a fondo: una base de datos distribuida y jerárquica"
curso: "Redes de computadoras"
posicion: "Capítulo 11 de 14"
url: https://aaramirez.github.io/redes-de-computadoras/11-dns-a-fondo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
