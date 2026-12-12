---
titulo: "BGP: el enrutamiento entre las redes que forman Internet"
curso: "Redes de computadoras"
posicion: "Capítulo 06 de 14"
url: https://aaramirez.github.io/redes-de-computadoras/06-bgp.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
