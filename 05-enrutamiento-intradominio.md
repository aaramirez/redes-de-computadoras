---
titulo: "Enrutamiento dentro de una red: estado de enlace y vector distancia"
curso: "Redes de computadoras"
posicion: "Capítulo 05 de 14"
url: https://aaramirez.github.io/redes-de-computadoras/05-enrutamiento-intradominio.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
