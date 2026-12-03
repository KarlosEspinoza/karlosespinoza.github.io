---
layout: default
title: Fundamentos de Sistemas Operativos
---
[Inicio](/curso/so)

# Semana 14 - Revisión de avances 2

Cierre de las Unidades 3 y 4: administración de memoria, diagnóstico, llamadas al sistema y entrada/salida. Se agrega también la planificación de procesos de la semana 10, que cerró la Unidad 2 después de la revisión anterior. **Es la última revisión del semestre**: cubre lo que trabajaste de la semana 10 a la 13.

El formato es el mismo de la revisión 1: **haces `push` antes**, yo reviso tu código y tu bitácora con anticipación, y **el día de la revisión la sesión se dedica solo a las preguntas**. En esta página está todo lo que se revisa: lo que debe tener tu servidor, cómo debe verse tu repositorio y el del equipo, cómo se califica cada cosa y la lista completa de preguntas.

---

- [Antes de la clase (entrega previa)](#antes-de-la-clase)
    - [Tu servidor debe](#tu-servidor-debe)
    - [Tu repositorio debe](#tu-repositorio-debe)
    - [Proyecto integrador](#integrador-entrega)
    - [El repositorio del equipo debe](#repositorio-equipo)
- [Durante la clase (revisión)](#durante-la-clase)
- [Lo que se evalúa](#lo-que-se-evalua)
    - [Cómo se califican las evidencias de tus prácticas](#rubrica-evidencias)
    - [Cómo se califican las evidencias del integrador](#rubrica-integrador)
    - [Cómo se califica la bitácora](#rubrica-bitacora)
    - [Cómo se califican las preguntas](#rubrica-preguntas)
- [Preguntas de revisión](#preguntas-de-revision)
    - [Semana 10 - Planificación de procesos](#preguntas-s10)
    - [Semana 11 - Administración de memoria](#preguntas-s11)
    - [Semana 12 - Diagnóstico de memoria](#preguntas-s12)
    - [Semana 13 - Llamadas al sistema y E/S](#preguntas-s13)
- [Cómo prepararte](#como-prepararte)

---

## Antes de la clase (entrega previa) {#antes-de-la-clase}

Haz `push` a GitHub de tu código, tus evidencias y tu `BITACORA.md` **antes de la fecha de entrega**, que es antes del día de la revisión. **Si no hay push a tiempo, la revisión cuenta como no entregada.**

Son dos entregas, cada una en su repositorio:

| Entrega | Repositorio | Quién hace push |
|---|---|---|
| Prácticas | tu `so-proyecto` | tú |
| Proyecto integrador | el `integrador-so` del equipo | todos los integrantes, cada quien con sus commits |

### Tu servidor debe {#tu-servidor-debe}

Todo lo de la revisión 1 sigue vigente: el servidor corre, atiende con hilos, el inventario está protegido y se apaga ordenadamente. Sobre eso, lo nuevo:

1. **Planificar los pedidos con una política elegible** (FIFO y SJF como mínimo), con estadísticas de espera promedio y máxima al terminar.

2. **Resolver la inanición**, con envejecimiento si elegiste SJF, o justificar por qué no aplica si elegiste FIFO.

3. **Cargar el catálogo en memoria una sola vez al arrancar**, en una estructura de acceso por clave, y reportar cuántos productos cargó y en cuánto tiempo.

4. **Reportar su propia memoria**: heap usado al arrancar, después de cargar el catálogo, y en el resumen final.

5. **Tener una cola acotada** (`BufferPedidos`) con una política de desbordamiento elegida y justificada, y contadores de aceptados, rechazados, descartados y ocupación máxima.

6. **No tener estructuras que crezcan sin límite.** Si guardas historial, tiene tope o va a disco.

7. **Emitir un recibo por venta confirmada** en `datos/recibos/`, con el formato de tu dominio.

8. **Registrar todos los pedidos** en `datos/pedidos.log`, atendidos y rechazados.

9. **Cerrar todos los descriptores que abre.** El número de `/proc/PID/fd` no crece con la carga.

10. **Tener un log que se pueda seguir con `tail -f`**, con la decisión de buffering tomada a propósito.

**No necesitas los 10 puntos para aprobar.** Cada punto viene de una semana, y tu nivel depende de hasta qué semana llegaste:

| Puntos | Semana |
|---|---|
| 1 y 2 | Semana 10, planificación |
| 3 y 4 | Semana 11, memoria |
| 5 y 6 | Semana 12, buffer acotado |
| 7 a 10 | Semana 13, recibos, log y llamadas al sistema |

Cómo se traduce eso a un nivel está en [Cómo se califican las evidencias de tus prácticas](#rubrica-evidencias).

### Tu repositorio debe {#tu-repositorio-debe}

Este es el árbol completo de tu `so-proyecto` para esta revisión, con lo de la revisión 1 y lo nuevo. Al lado de cada archivo dice de qué semana sale.

```
so-proyecto/
  README.md                        tu nombre, tu codigo, tu dominio y tus decisiones de diseno
  BITACORA.md                      semanas 1 a 8 y 10 a 13, con sus dos subsecciones cada una
  <codigo>.csv                     tu autoevaluacion del integrador (ver Proyecto integrador)
  src/
    ServidorPedidos.java           revision 1
    GeneradorPedidos.java          revision 1
    Pedido.java                    revision 1
    GestorInventario.java          revision 1
    PruebaCarrera.java             revision 1
    PruebaBloqueo.java             revision 1
    PlanificadorPedidos.java       semana 10
    Producto.java                  semana 11
    BufferPedidos.java             semana 12
    GestorArchivos.java            semana 13
  datos/
    catalogo.txt                   revision 1
    servidor.log                   revision 1
    pedidos.log                    semana 13
    recibos/                       semana 13, unos pocos ejemplos, no doscientos
  evidencias/
    procesos.txt                   revision 1, semana 2
    servidor.txt                   revision 1, semana 2
    hijo.txt                       revision 1, semana 3
    hilos.txt                      revision 1, semana 4
    carrera.txt                    revision 1, semana 5
    carrera_resuelta.txt           revision 1, semana 6
    deadlock.txt                   revision 1, semana 7
    senales.txt                    revision 1, semana 8
    planificacion.txt              semana 10, FIFO contra SJF
    memoria.txt                    semana 11, VmSize y VmRSS
    buffer.txt                     semana 12, las politicas de desbordamiento
    strace.txt                     semana 13, las llamadas al sistema
```

Tres aclaraciones para que no pierdas tiempo:

- **Si no llegaste a una semana, sus archivos simplemente faltan.** Eso baja el nivel, no anula la entrega.
- **Si tienes archivos de más** (pruebas, catálogos extra, `ServidorSecuencial.java`, evidencias con otro nombre), déjalos. No hace falta borrar ni renombrar nada a estas alturas. Si una evidencia tuya se llama distinto, di en tu `BITACORA.md` cuál es.
- **En el `README.md`** escribe las decisiones de diseño de las semanas que trabajaste: política de planificación, capacidad y política del buffer, estrategia de buffering del log.

### Proyecto integrador {#integrador-entrega}

**Todo el sistema corre en una sola computadora.** El Servidor Central y las sucursales se conectan por **tubería**, con lo que ya vieron en las semanas 3 y 8: el Central lanza cada sucursal con `ProcessBuilder` y lee lo que escribe, o la sucursal manda su salida al Central con `|`. **No se piden sockets ni más de una máquina.** Si ya lo tienen con socket dentro de la misma computadora, también vale: no lo cambien.

Lo que se revisa:

1. **El Servidor Central junta a todas las sucursales del equipo** en una sola computadora y escribe `datos/central.log` con lo que recibe de ellas. Es lo que ya se pedía en la revisión 1, ahora con el log consolidado.

2. **Lo que hayan avanzado de las semanas 10 a 13**, cada cosa con su archivo en `evidencias/`:
    - **Semana 10:** la política del Central (una cola global contra turnos por sucursal), medida con carga desigual (100, 20 y 5 pedidos).
    - **Semana 11:** la memoria de los procesos corriendo a la vez, y dónde vive el catálogo, escrito en el README.
    - **Semana 12:** la contrapresión: una sucursal saturando no tumba a las demás.
    - **Semana 13:** cada sucursal con sus propios recibos, por separado.

    No hacen falta las cuatro para aprobar. Cuántas cuentan para cada nivel está en [Cómo se califican las evidencias del integrador](#rubrica-integrador).

3. **Autoevaluación entre pares:** cada integrante actualiza su archivo `<codigo>.csv`, en la raíz de su `so-proyecto`, y hace push **antes de la revisión**. Si no hay push, ese 10% se pierde en esta revisión. Formato y pasos en [Proyecto integrador, autoevaluación entre pares](/curso/so/evaluacion/proyecto_integrador#autoevaluacion).

### El repositorio del equipo debe {#repositorio-equipo}

Este es el árbol de `integrador-so` para esta revisión:

```
integrador-so/
  README.md                        integrantes, dominios, como se corre y los acuerdos del equipo
  equipo.csv                       codigo,dominio, una linea por integrante
  BITACORA.md                      bitacora del equipo, semanas 10 a 13
  src/
    ServidorCentral.java           junta a las sucursales y escribe el log consolidado
    ConexionSucursal.java          un hilo por sucursal, si lo separaron en su propia clase
  sucursales/
    <dominio-1>/                   copia del src/ y datos/ del so-proyecto de cada integrante
    <dominio-2>/
    <dominio-3>/
  datos/
    central.log                    lo que el Central recibio de todas las sucursales
  evidencias/
    central.txt                    una corrida con todas las sucursales
    planificacion_central.txt      semana 10, carga desigual
    memoria_sistema.txt            semana 11, VmRSS de los procesos y free -h
    contrapresion.txt              semana 12, una sucursal saturando
```

Lo que conviene saber:

- **Las sucursales sí pueden vivir copiadas dentro del repositorio del equipo**, una carpeta por sucursal. Así el sistema completo se corre desde un solo clon, en una sola computadora. Que **cada integrante suba la copia de su propia sucursal** con sus propios commits: es la forma más directa de que el historial muestre que el equipo es de todos.
- **Si ya tienen las sucursales en otra carpeta** (`sucursal1/`, `src_nombre/`, una carpeta por dominio con otro nombre), no la muevan. Solo digan en el README qué carpeta es de quién.
- **Los nombres de los archivos del Central son sugeridos.** Si el suyo ya se llama distinto (`CoordinadorPedidos.java`, por ejemplo), déjenlo así y díganlo en el README. `PanelAdmin.java` y `RegistroCentral.java` no se piden.
- **Los nombres de las evidencias también son sugeridos.** Lo que importa es que el README o la bitácora digan qué archivo demuestra qué.
- **La bitácora del equipo** va en `BITACORA.md`. Si la llevaban dentro del `README.md`, también cuenta.
- **El README dice cómo se corre**: los comandos exactos para levantar el sistema completo en una computadora, en orden.

---

## Durante la clase (revisión) {#durante-la-clase}

Igual que la revisión 1: **dos preguntas por alumno**, orales o escritas.

- **Una sobre tu propio trabajo**, con tu código en pantalla. Sale de las preguntas **De aplicación a tu proyecto** de la [lista de abajo](#preguntas-de-revision).
- **Otra de cualquier tipo** de esa misma lista: fácil, de aplicación o difícil.

**Las dos salen de la lista de esta página**, que junta las preguntas de las semanas 10 a 13 tal como vienen en cada semana. Si la estudias, no hay sorpresas.

**Tus dos preguntas cuentan para tus prácticas y también para el integrador.** La calificación de preguntas del equipo es el promedio de sus integrantes. No hay una ronda aparte para el equipo.

Lo que cambia en esta revisión es el tipo de pregunta sobre tu código. En la primera se preguntaba "dónde está y por qué". Ahora se pregunta **"cuánto y con qué evidencia"**: cuánta memoria ocupa cada producto de tu catálogo, cuántas llamadas al sistema cuesta un recibo, qué capacidad le pusiste al buffer y con qué medición lo decidiste.

Por eso las mediciones de las semanas 10 a 13 no son ejercicios sueltos: son las respuestas de esta revisión. Si están en tu bitácora con tus números, la contestas leyendo.

Puedes traer tu bitácora abierta.

---

## Lo que se evalúa {#lo-que-se-evalua}

| Instrumento | Prácticas | Proyecto integrador |
|---|---|---|
| Evidencias (código, commits, demo) | 50% | 45% |
| `BITACORA.md` | 30% | 25% |
| Dos preguntas | 20% | 20% |
| Autoevaluación entre pares | | 10% |

### Cómo se califican las evidencias de tus prácticas {#rubrica-evidencias}

| Nivel | Qué se ve |
|---|---|
| **Excelente** | Las semanas 10 a 13 con su código y su evidencia (los archivos del árbol de arriba). Las decisiones de diseño están **justificadas con mediciones propias**, no con opiniones |
| **Bueno** | Las semanas 10 a 12 con su código y su evidencia: planificación, catálogo en memoria y buffer acotado. Puede faltar la semana 13 (recibos, `pedidos.log`, `strace`) o alguna justificación con números |
| **Suficiente** | El servidor corre, pero falta lo central de estas semanas: la cola sigue sin límite, no hay recibos o no hay mediciones |
| **Insuficiente** | No corre, no hay evidencias propias, o todos los commits son de los últimos días |

Para llegar a "excelente", además de la semana 13 cuenta **la justificación con números**. "Le puse capacidad 50 al buffer" vale la mitad que "le puse 50 porque con mi carga la ocupación máxima fue 38 y con 200 los rechazos no bajaron pero la memoria subió 40 MB".

### Cómo se califican las evidencias del integrador {#rubrica-integrador}

Todo en una sola computadora, como dice [Proyecto integrador](#integrador-entrega).

| Nivel | Qué se ve |
|---|---|
| **Excelente** | El Central junta a todas las sucursales y deja `datos/central.log`. Tiene, con su evidencia, **al menos dos** de los cuatro avances de las semanas 10 a 13. Los acuerdos están escritos en el README. Commits de todos los integrantes |
| **Bueno** | El Central corre y las sucursales se conectan a él, con algún acuerdo sin escribir o sin avances medidos de las semanas 10 a 13 |
| **Suficiente** | Las sucursales funcionan por separado pero el sistema integrado no arranca completo |
| **Insuficiente** | No corre, o el historial muestra que lo hizo una sola persona |

**Los commits de todos los integrantes son parte de la evidencia.** La forma más simple de que se vean es que cada quien suba la copia de su propia sucursal a `sucursales/` y su parte de la bitácora del equipo.

### Cómo se califica la bitácora {#rubrica-bitacora}

| Nivel | Qué se ve |
|---|---|
| **Excelente** | Las semanas 10 a 13 completas con sus dos subsecciones. **Las tablas de medición llenas con sus propios números.** Conceptos explicados con sus palabras y aplicados a su dominio. Atorones con las cuatro partes |
| **Bueno** | Las semanas que trabajaste en el código (al menos de la 10 a la 12), con explicaciones correctas y la mayoría de las tablas llenas |
| **Suficiente** | Faltan semanas, o las tablas de medición están vacías o copiadas del ejemplo de la guía |
| **Insuficiente** | No existe, o se escribió de golpe al final |

Una tabla de medición vacía se nota de inmediato y cuesta mucho, porque **la medición es el trabajo** de estas semanas.

La bitácora del equipo se califica con la misma tabla, sobre lo que el equipo hizo de la semana 10 a la 13.

### Cómo se califican las preguntas {#rubrica-preguntas}

| Nivel | Qué se ve |
|---|---|
| **Excelente** | Contesta las dos con precisión y **respalda con sus propias mediciones** |
| **Bueno** | Contesta las dos con la idea correcta, sin los números |
| **Suficiente** | Contesta una bien y la otra a medias |
| **Insuficiente** | No puede explicar sus propias decisiones de diseño |

---

## Preguntas de revisión {#preguntas-de-revision}

De aquí salen tus dos preguntas. Son las mismas de la sección "Preguntas de revisión" de cada semana, juntas en un solo lugar y con el mismo número, para que estudies de una sola página.

Las **De aplicación a tu proyecto** se contestan con tu código y tus números en pantalla: tenlos a la mano. Las difíciles traen la idea de la respuesta, para que compruebes la tuya.

### Semana 10 - Planificación de procesos {#preguntas-s10}

[Ver la semana 10](/curso/so/semana-10)

**Fáciles**

1. Qué es el quantum y qué pasaría sin él?
2. Qué es un cambio de contexto y cuánto cuesta, en orden de magnitud?
3. Diferencia entre planificación expropiativa y cooperativa.

**De aplicación a tu proyecto** (sobre tu código)

4. Qué política implementaste y por qué esa? Justifica con tu negocio, no con la teoría.
5. Enséñame tus dos mediciones, FIFO y SJF. Qué ganó y qué perdió cada una?
6. Qué es la inanición? Enséñame el pedido que la sufrió en tu sistema y cuánto esperó.
7. Por qué tu planificador usa `wait()` y no un ciclo que revise la cola?

**Difíciles**

8. SJF es óptimo en espera promedio. Por qué entonces casi ningún sistema real lo usa puro?
   *Respuesta: inanición, y además requiere conocer la duración por adelantado.*
9. Por qué `wait()` tiene que soltar el candado? Qué pasaría si no lo soltara?
   *Respuesta: interbloqueo. Nadie podría encolar el pedido que el otro espera.*
10. Por qué `wait()` va dentro de un `while` y no de un `if`?
    *Respuesta: otro hilo puede llevarse el dato, y existen despertares espurios.*
11. Subiste la constante de envejecimiento hasta que SJF se comportó como FIFO. Qué dice eso sobre las políticas de planificación?
    *Respuesta: no son categorías cerradas, son un continuo con parámetros.*

### Semana 11 - Administración de memoria {#preguntas-s11}

[Ver la semana 11](/curso/so/semana-11)

**Fáciles**

1. Qué es la memoria virtual y qué problema resuelve?
2. Qué es una página y de qué tamaño es en Linux?
3. Qué es un fallo de página? Diferencia entre menor y mayor.

**De aplicación a tu proyecto** (sobre tu código)

4. Por qué el `VmSize` de tu servidor es 50 veces mayor que su `VmRSS`? Con tus números.
5. Cuánta RAM ocupa cada producto de tu catálogo en memoria, y por qué es más que en el archivo?
6. Cuánto ganaste al meter el catálogo en memoria y cuánto te costó? Las dos mediciones.
7. Dónde vive el `HashMap` de tu catálogo y dónde la variable local `cantidad`? Por qué?

**Difíciles**

8. Bajaste el `-Xmx` y antes de fallar el programa se puso lentísimo. Qué estaba pasando?
   *Respuesta: el recolector corriendo sin parar. Es el síntoma real de falta de memoria.*
9. Un programa reserva 500 MB y otro reserva 500 MB y los toca. Tienen el mismo `VmSize` y distinto `VmRSS`. Por qué?
   *Respuesta: la memoria se entrega en el primer acceso, no en la reserva. Los fallos de página menores son el momento en que se entrega.*
10. Si tu servidor tiene 10000 hilos, cuánta memoria consumen solo sus pilas? Con qué error del curso se conecta?
    *Respuesta: ~10 GB reservados, ~1 MB por pila. Es el `unable to create native thread` de la semana 4.*
11. Por qué "RAM libre" no es lo mismo que "RAM disponible" en `free -h`?
    *Respuesta: el SO usa la libre como caché de disco y la suelta cuando se necesita. La columna que importa es `available`.*

### Semana 12 - Diagnóstico de memoria {#preguntas-s12}

[Ver la semana 12](/curso/so/semana-12)

**Fáciles**

1. Qué es una fuga de memoria?
2. Por qué puede haber fugas en Java si hay recolector de basura?
3. Qué es el OOM killer y cuándo actúa?

**De aplicación a tu proyecto** (sobre tu código)

4. Qué estructura de tu servidor podía crecer sin límite y cómo la acotaste?
5. Qué política de desbordamiento elegiste y por qué? Qué le pasa al cliente rechazado?
6. Qué capacidad le pusiste a tu buffer y con qué medición lo decidiste?
7. Tu servidor desapareció sin dejar nada en el log. Qué revisas y en qué orden?

**Difíciles**

8. `OutOfMemoryError` y `Killed` se ven parecidos. Cómo los distingues con comandos?
   *Respuesta: código de salida 1 contra 137, stack trace o no, y `dmesg`.*
9. Con `SIGKILL` del OOM killer no corre tu shutdown hook. Qué se pierde en tu negocio?
10. Subiste la capacidad del buffer de 200 a 5000 y los rechazos bajaron poco. Por qué?
    *Respuesta: el cuello de botella son los trabajadores, no el buffer. La cola absorbe picos, no capacidad insuficiente.*
11. La estrategia BLOQUEAR no pierde ningún pedido. Entonces por qué no es siempre la mejor?
    *Respuesta: le pasa el problema al productor, que se queda colgado sin saber por qué.*
12. En una gráfica de `VmRSS`, cómo distingues una memoria sana de una con fuga?
    *Respuesta: por el piso de los dientes de sierra, no por el techo.*

### Semana 13 - Llamadas al sistema y E/S {#preguntas-s13}

[Ver la semana 13](/curso/so/semana-13)

**Fáciles**

1. Qué es una llamada al sistema y por qué existe?
2. Qué son los descriptores 0, 1 y 2?
3. Qué significa `2>&1`?

**De aplicación a tu proyecto** (sobre tu código)

4. Enséñame en tu `strace` las tres llamadas de un recibo y explícame cada número.
5. Cuántas llamadas al sistema cuesta emitir un recibo tuyo?
6. Por qué en la semana 2 tu log salía vacío? En cuál de los dos buffers se quedaron las líneas?
7. Decidiste hacer `flush` en cada línea del log o no. Qué estás arriesgando con esa decisión?

**Difíciles**

8. Encontraste una llamada `futex` en tu `strace`. De dónde salió?
   *Respuesta: de `synchronized`. Es un hilo bloqueado esperando un candado, semana 6.*
9. Con buffer haces 300 veces menos llamadas y escribes los mismos bytes. Por qué la llamada al sistema es cara en cantidad y no en tamaño?
   *Respuesta: el costo es el cruce de modo usuario a kernel, que es fijo por llamada.*
10. Tu servidor descuenta del inventario en memoria y escribe el recibo a disco. Si muere de golpe, qué queda inconsistente?
    *Respuesta: el inventario completo se pierde. Es lo que resuelve el log de la semana 15.*
11. Tu servidor abre un archivo por recibo y no lo cierra. Cuántos pedidos aguanta y con qué otros límites del curso se parece?
    *Respuesta: ~1024, el `ulimit -n`. Se parece a los PIDs de los zombis y a las pilas de hilos.*

---

## Cómo prepararte {#como-prepararte}

Como la vez pasada: corre tu sistema completo unos días antes, de principio a fin.

```bash
cd ~/so-proyecto/src
javac *.java

# Operacion normal
java -cp . GeneradorPedidos 100 | java -cp . ServidorPedidos SJF 2 50 > /tmp/normal.log 2>&1
tail -15 /tmp/normal.log            # planificacion, buffer, memoria, todo cuadra

ls ../datos/recibos | wc -l          # hay un recibo por venta confirmada
wc -l ../datos/pedidos.log           # hay una linea por pedido

# Bajo saturacion
java -cp . GeneradorPedidos 5000 | java -cp . ServidorPedidos SJF 1 20 | tail -8
# tiene que rechazar, no morir

# Memoria y descriptores
java -cp . ServidorPedidos ... &
PID=$!
grep -E "VmSize|VmRSS" /proc/$PID/status
ls /proc/$PID/fd | wc -l             # no crece con la carga
kill -15 $PID                        # apagado ordenado con resumen
```

Los argumentos de `ServidorPedidos` son los de tu versión; si el tuyo recibe otros, usa los tuyos.

Para el integrador, que alguien del equipo clone el repositorio en una computadora limpia y lo levante **siguiendo solo el README**. Si no arranca así, el día de la revisión tampoco.

Y repasa la [lista de preguntas](#preguntas-de-revision). Las de **De aplicación a tu proyecto** son las que más valen la pena: si ya tienes tus números en la bitácora, solo es encontrarlos.

Si alguna falta justificada te cae el día de la revisión, se acuerda otra fecha (artículo 55 del Reglamento General de Evaluación y Promoción de Alumnos). Avísame en cuanto lo sepas, y tramita la justificación ante la Coordinación de Carrera.
