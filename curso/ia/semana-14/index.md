---
layout: default
title: Inteligencia Artificial
---
[Inicio](/curso/ia)

# Semana 14 - Revisión de avances 2

Cierre de la Unidad 3 (Aprendizaje No Supervisado): PCA, agrupamiento, detección de anomalías con autoencoder y la anomalía como señal de control. **Es la última revisión del semestre**: cubre lo que trabajaste de la semana 10 a la 13.

El formato es el mismo de la revisión 1: **haces `push` antes**, yo reviso tu código y tu bitácora con anticipación, y **el día de la revisión la sesión se dedica solo a las preguntas**. En esta página está todo lo que se revisa: lo que debe tener tu sistema, cómo debe verse tu repositorio y el del equipo, cómo se califica cada cosa y la lista completa de preguntas.

---

- [Antes de la clase (entrega previa)](#antes-de-la-clase)
    - [Tu sistema debe](#tu-sistema-debe)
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
    - [Semana 10 - Aprendizaje no supervisado y PCA](#preguntas-s10)
    - [Semana 11 - Agrupamiento: K-Means y DBSCAN](#preguntas-s11)
    - [Semana 12 - Autoencoders para detección de anomalías](#preguntas-s12)
    - [Semana 13 - La anomalía como señal de control](#preguntas-s13)
- [Cómo prepararte](#como-prepararte)

---

## Antes de la clase (entrega previa) {#antes-de-la-clase}

Haz `push` a GitHub de tu código, tus datos, tus figuras y tu `BITACORA.md` **antes de la fecha de entrega**, que es antes del día de la revisión. **Si no hay push a tiempo, la revisión cuenta como no entregada.**

Son dos entregas, cada una en su repositorio:

| Entrega | Repositorio | Quién hace push |
|---|---|---|
| Prácticas | tu `clasificador-piezas-ia` | tú |
| Proyecto integrador | el `integrador-ia` del equipo | todos los integrantes, cada quien con sus commits |

### Tu sistema debe {#tu-sistema-debe}

Todo lo de la revisión 1 sigue vigente: lees tu sensor, tienes tu dataset, tus características, tu `modelo.pkl` y tu bucle de control. Sobre eso, lo nuevo:

1. **Proyectar tus características con PCA** (`codigo/pca.py` y `figuras/pca.png`) y reportar qué porcentaje de varianza explican tus dos primeras componentes.

2. **Tener tus piezas raras** en `datos/anomalias.csv`, aparte de `datos.csv`. Si las capturaste con tu sensor, mejor. Si no tuviste cómo y las **simulaste** con Python, también se vale: solo dilo en tu bitácora, qué simulaste y cómo.

3. **Agrupar con K-Means** (`codigo/clustering.py`) y comparar los grupos contra tus etiquetas reales con la tabla cruzada.

4. **Agrupar con DBSCAN**, con el `eps` que elegiste y cómo lo elegiste, y contar cuántas de tus piezas raras marcó como ruido (`figuras/clustering.png`).

5. **Detectar anomalías con un autoencoder** (`codigo/autoencoder.py`), con su `detector.pkl` en la raíz y un umbral justificado con tus datos.

6. **Tener la figura de los dos histogramas** (`figuras/anomalias.png`) y tu tabla de anomalías detectadas y falsas alarmas.

7. **Integrar el detector en `codigo/control.py`**, antes del clasificador.

8. **Reaccionar a la anomalía** con el caso de rechazo en `codigo/control/control.ino`, con alguna evidencia de que corre: el video de la semana 13 o una captura de la terminal donde se vea un rechazo.

**No necesitas los 8 puntos para aprobar.** Cada punto viene de una semana, y tu nivel depende de hasta qué semana llegaste:

| Puntos | Semana |
|---|---|
| 1 y 2 | Semana 10, PCA y piezas raras |
| 3 y 4 | Semana 11, agrupamiento |
| 5 y 6 | Semana 12, autoencoder |
| 7 y 8 | Semana 13, la anomalía en el bucle de control |

Cómo se traduce eso a un nivel está en [Cómo se califican las evidencias de tus prácticas](#rubrica-evidencias).

### Tu repositorio debe {#tu-repositorio-debe}

Este es el árbol completo de tu `clasificador-piezas-ia` para esta revisión, con lo de la revisión 1 y lo nuevo. Al lado de cada archivo dice de qué semana sale.

```
clasificador-piezas-ia/
  README.md              tu dominio, tu sensor, tu modelo y, si lo grabaste, el enlace al video
  BITACORA.md            semanas 1 a 8 y 10 a 13, con sus dos subsecciones cada una
  <codigo>.csv           tu autoevaluacion del integrador (ver Proyecto integrador)
  modelo.pkl             revision 1, semana 7
  detector.pkl           semana 12
  codigo/
    sensor.ino           revision 1, semana 2
    leer_sensor.py       revision 1, semana 2
    adquirir.py          revision 1, semana 3
    limpiar.py           revision 1, semana 4
    features.py          revision 1, semanas 5 y 6
    entrenar.py          revision 1, semana 7
    control.py           revision 1, semana 8; con el detector, semana 13
    control/
      control.ino        revision 1, semana 8; con el rechazo, semana 13
    pca.py               semana 10
    clustering.py        semana 11
    autoencoder.py       semana 12
  datos/
    datos.csv            revision 1, semana 3
    datos_limpios.csv    revision 1, semana 4
    features.csv         revision 1, semana 5
    anomalias.csv        semanas 10 y 12, tus piezas raras
  figuras/
    senal.png            revision 1, semana 2
    confusion.png        revision 1, semana 7
    pca.png              semana 10
    clustering.png       semana 11
    anomalias.png        semana 12, los dos histogramas y el umbral
```

Cuatro aclaraciones para que no pierdas tiempo:

- **Si no llegaste a una semana, sus archivos simplemente faltan.** Eso baja el nivel, no anula la entrega.
- **Si tienes archivos de más** (figuras extra, `pca_3d.png`, tablas en CSV, scripts de prueba), déjalos. No hace falta borrar ni renombrar nada a estas alturas. Si un archivo tuyo se llama distinto, di en tu `BITACORA.md` cuál es.
- **En tu `BITACORA.md`, las semanas 10 a 13 cuentan completas con lo que pedían los bloques**, con tus números. Lo de `### Avance del proyecto` de esas semanas suma, pero no es requisito para "bueno".
- **En el `README.md`** escribe las decisiones de las semanas que trabajaste: tu `eps`, tu percentil de umbral y tu acción de rechazo.

### Proyecto integrador {#integrador-entrega}

El integrador de esta revisión es lo mismo de la revisión 1 más **la detección de anomalías del equipo**. No hay que inventar nada nuevo: cada integrante ya tiene su autoencoder en su proyecto individual.

Lo que se revisa:

1. **El controlador junta los módulos de todos los integrantes** y decide, como ya se pedía en la [revisión 1](/curso/ia/semana-09#entrega-integrador).

2. **Lo que hayan avanzado de las semanas 10 a 13**, cada cosa escrita en el `README.md` del equipo:
    - **Semana 10:** la arquitectura de detección que eligieron, un detector por módulo o uno para todo el sistema, y por qué.
    - **Semana 11:** el agrupamiento con los datos de los módulos juntos, con su figura y lo que concluyeron.
    - **Semana 12:** los detectores del equipo con su umbral, y la política del sistema: ¿basta con que un módulo diga anomalía, o tienen que coincidir varios?
    - **Semana 13:** la detección integrada en el controlador, con su acción de rechazo, la política de arbitraje y el diagrama de decisión del sistema completo.

    No hacen falta las cuatro para aprobar. Cuántas cuentan para cada nivel está en [Cómo se califican las evidencias del integrador](#rubrica-integrador).

3. **Autoevaluación entre pares:** cada integrante actualiza su archivo `<codigo>.csv` y hace push **antes de la revisión**. Puede ir en tu repositorio `autoeval-ia`, como dice la [página del proyecto integrador](/curso/ia/evaluacion/proyecto_integrador#autoevaluacion), **o en la raíz de tu `clasificador-piezas-ia`**: los dos son privados y solo los vemos tú y yo, así que vale cualquiera. Si ya la dejaste en otro archivo de tu repositorio, también cuenta. Si no hay push, ese 10% se pierde en esta revisión.

Lo que conviene saber:

- **Valen las dos arquitecturas de la semana 10.** La [página del proyecto integrador](/curso/ia/evaluacion/proyecto_integrador#revision-2) habla de un autoencoder compartido, pero en esta revisión también vale un detector por módulo.
- **El camino más corto es un detector por módulo**: cada integrante copia su `detector.pkl` y su `autoencoder.py` a la carpeta de su dominio en el repositorio del equipo, **con sus propios commits**. Es también la forma más directa de que el historial muestre que el equipo es de todos.
- **El trabajo del equipo va en `integrador-ia`**, no en tu bitácora individual. Lo que esté solo en tu repositorio cuenta para tus prácticas, no para el integrador.
- **Una anomalía no es una clase más.** Si en tu equipo alguien tiene un dominio de "anomalías" entrenado con etiquetas, como el ejemplo de la semana 9, se queda así: es su clasificador. El detector de esta unidad es otra cosa: aprende cómo es lo normal y marca lo que no se le parece, sin que nadie le enseñe anomalías.
- **Si el repositorio del equipo está en la cuenta de otro integrante** y no en la del representante, no lo cambien. Solo asegúrense de que yo esté agregado como colaborador (`KarlosEspinoza`): un repositorio que no puedo abrir no lo puedo revisar.

### El repositorio del equipo debe {#repositorio-equipo}

Este es el árbol de `integrador-ia` para esta revisión. Es el de la [revisión 1](/curso/ia/semana-09#integrador-archivos), con lo nuevo marcado:

```
integrador-ia/
  README.md              integrantes, dominios, fs comun, acuerdos del equipo
                         y las decisiones de las semanas 10 a 13
  BITACORA.md            bitacora del equipo, semanas 10 a 13
  equipo.csv             el mismo de la semana 1

  pipeline/              lo compartido por el equipo
    sensores.ino         revision 1
    leer_sensores.py     revision 1
    controlador.py       revision 1; con la deteccion y el rechazo, semana 13
    control/
      control.ino        revision 1; con el caso de rechazo, semana 13
    figuras/
      senales.png        revision 1
      clustering.png     semana 11, los datos de los modulos juntos
      decision.png       semana 13, el diagrama de decision del sistema completo

  dominio_<nombre>/      uno por integrante
    ...                  lo de la revision 1 (datos, features, modelo.pkl)
    autoencoder.py       semana 12
    detector.pkl         semana 12
```

Si eligieron un solo detector para todo el sistema, `autoencoder.py` y `detector.pkl` van en `pipeline/` en vez de en cada dominio.

- **Si ya tienen sus archivos en otras carpetas** (`codigo/`, `datos/`, una carpeta por integrante con otro nombre), no los muevan. Solo digan en el README dónde está cada cosa.
- **Los nombres de las figuras también son sugeridos.** Lo que importa es que el README diga qué figura demuestra qué.
- **La bitácora del equipo** sigue siendo libre, como en la revisión 1. Lo que no puede faltar es lo que hayan avanzado: cómo es su detección, qué umbral usan y qué pasa en el sistema cuando se detecta una anomalía.

---

## Durante la clase (revisión) {#durante-la-clase}

Igual que la revisión 1: **dos preguntas por alumno**, orales o escritas.

- **Una sobre tu propio trabajo**, con tu código en pantalla. Sale de las preguntas **De aplicación a tu proyecto** de la [lista de abajo](#preguntas-de-revision).
- **Otra de cualquier tipo** de esa misma lista: fácil, de aplicación o difícil.

**Las dos salen de la lista de esta página**, que junta las preguntas de las semanas 10 a 13 tal como vienen en cada semana. Si la estudias, no hay sorpresas.

**Tus dos preguntas cuentan para tus prácticas y también para el integrador.** La calificación de preguntas del equipo es el promedio de sus integrantes. No hay una ronda aparte para el equipo.

Lo que cambia en esta revisión es el tipo de pregunta sobre tu código. Ahora se pregunta **"qué número y de dónde salió"**: qué porcentaje de varianza explican tus componentes, qué `eps` elegiste y cuánto ruido marcó, qué percentil pusiste de umbral, cuántas falsas alarmas da tu detector.

Por eso los números de las semanas 10 a 13 no son ejercicios sueltos: son las respuestas de esta revisión. Si están en tu bitácora, la contestas leyendo.

Puedes traer tu bitácora abierta.

---

## Lo que se evalúa {#lo-que-se-evalua}

| Instrumento | Prácticas | Proyecto integrador |
|---|---|---|
| Evidencias (código, datos, figuras, demo) | 50% | 45% |
| `BITACORA.md` | 30% | 25% |
| Dos preguntas | 20% | 20% |
| Autoevaluación entre pares | | 10% |

### Cómo se califican las evidencias de tus prácticas {#rubrica-evidencias}

| Nivel | Qué se ve |
|---|---|
| **Excelente** | Las semanas 10 a 13 con su código y su evidencia (los archivos del árbol de arriba). Las decisiones están **justificadas con tus propios números**, no con opiniones |
| **Bueno** | Las semanas 10 a 12 con su código y su evidencia: PCA, agrupamiento y autoencoder con su umbral. Puede faltar la semana 13 (el detector en el bucle de control) o alguna justificación con números |
| **Suficiente** | Lo de la revisión 1 corre, pero falta lo central de esta unidad: hay PCA o agrupamiento, pero no hay detector de anomalías |
| **Insuficiente** | No hay nada de la Unidad 3, no corre, o todos los commits son de los últimos días |

Para llegar a "excelente", además de la semana 13 cuenta **la justificación con números**. "Puse el percentil 95" vale la mitad que "puse el percentil 95 porque con el 90 tenía 4 falsas alarmas de 30 piezas normales, y en mi proceso detener la banda cuesta más que dejar pasar una pieza dudosa".

Las piezas raras simuladas cuentan igual que las capturadas, siempre que lo digas. Ten presente que con anomalías simuladas un 100% de detección dice poco: si las generaste muy distintas a tus piezas normales, cualquier método las encuentra. Entender eso también es parte de la respuesta.

### Cómo se califican las evidencias del integrador {#rubrica-integrador}

| Nivel | Qué se ve |
|---|---|
| **Excelente** | El controlador junta los módulos de todos los integrantes. Tiene, con su evidencia en el README, **al menos dos** de los cuatro avances de las semanas 10 a 13. Commits de todos los integrantes |
| **Bueno** | El controlador de la revisión 1 corre con los módulos de todos, con un solo avance de las semanas 10 a 13 o ninguno, o con algún acuerdo sin escribir |
| **Suficiente** | Los módulos funcionan por separado pero el controlador no corre completo |
| **Insuficiente** | No hay un repositorio del equipo al que yo tenga acceso, o no corre |

**Los commits de todos los integrantes son parte de la evidencia.** La forma más simple de que se vean es que cada quien suba su propio detector a la carpeta de su dominio y su parte de la bitácora del equipo.

### Cómo se califica la bitácora {#rubrica-bitacora}

| Nivel | Qué se ve |
|---|---|
| **Excelente** | Las semanas 10 a 13 completas. **Tus tablas llenas con tus propios números**: la tabla cruzada, la de `eps`, la de detectadas y falsas alarmas y la de acciones. Conceptos explicados con tus palabras y aplicados a tu dominio |
| **Bueno** | Las semanas que trabajaste en el código (al menos de la 10 a la 12), con explicaciones correctas y la mayoría de las tablas llenas |
| **Suficiente** | Faltan semanas, o las tablas están vacías o copiadas del ejemplo de la guía |
| **Insuficiente** | No existe, o se escribió de golpe al final |

Una tabla vacía se nota de inmediato y cuesta mucho, porque **tus números son el trabajo** de estas semanas.

La bitácora del equipo se califica con la misma tabla, sobre lo que el equipo hizo de la semana 10 a la 13.

### Cómo se califican las preguntas {#rubrica-preguntas}

| Nivel | Qué se ve |
|---|---|
| **Excelente** | Contesta las dos con precisión y **respalda con sus propios números** |
| **Bueno** | Contesta las dos con la idea correcta, sin los números |
| **Suficiente** | Contesta una bien y la otra a medias |
| **Insuficiente** | No puede explicar sus propias decisiones |

---

## Preguntas de revisión {#preguntas-de-revision}

De aquí salen tus dos preguntas. Son las mismas de la sección "Preguntas de revisión" de cada semana, juntas en un solo lugar y con el mismo número, para que estudies de una sola página.

Las **De aplicación a tu proyecto** se contestan con tu código y tus números en pantalla: tenlos a la mano. Las difíciles traen la idea de la respuesta, para que compruebes la tuya.

### Semana 10: Aprendizaje no supervisado y PCA {#preguntas-s10}

[Ver la semana 10](/curso/ia/semana-10)

**Fáciles**

1. ¿Cuál es la diferencia entre aprendizaje supervisado y no supervisado?
2. ¿Qué busca PCA?
3. ¿Qué te dice la varianza explicada de una componente?

**De aplicación a tu proyecto**

4. ¿Cuántas características tiene tu `features.csv` y qué porcentaje de varianza explican tus dos primeras componentes?
5. Enséñame tu gráfica de PCA. ¿Tus clases se separan solas? ¿Qué significa que sí o que no?
6. ¿Qué piezas raras capturaste y qué respondió tu clasificador ante ellas?
7. ¿Dónde caen tus piezas raras en el plano de PCA, fuera de tus tres grupos o camufladas dentro de alguno?
8. ¿Viste algún punto atípico? ¿Cuál ventana era y qué encontraste al graficar su señal?

**Difíciles**

9. ¿Por qué estandarizar es obligatorio antes de PCA?
    *Respuesta: PCA busca varianza y la varianza depende de la escala. Una característica con números de millones se llevaría la primera componente solo por tener números grandes, no por tener más información.*
10. ¿Se usan las etiquetas para calcular PCA? Entonces, ¿para qué las usas en la gráfica?
    *Respuesta: no se usan. PCA es no supervisado. Las etiquetas solo sirven para pintar los puntos después y juzgar el resultado.*
11. En el plano de PCA tus clases se mezclan. ¿Significa que tu clasificador va a ser malo?
    *Respuesta: no necesariamente. PCA busca la dirección de mayor varianza, no la de mayor separación entre clases. Lo que más varía puede ser algo que no distingue piezas, como el ruido de fondo.*
12. ¿Qué es la maldición de la dimensionalidad?
    *Respuesta: al crecer las dimensiones, tus ejemplos quedan lejos de todos y la idea de "vecino cercano" pierde sentido. Con más dimensiones que ejemplos, cualquier modelo separa perfecto el entrenamiento y falla con lo demás.*
13. ¿Por qué PCA gana en visualización y pierde en interpretación?
    *Respuesta: cada componente es una mezcla de todas las características, no una característica en sí. Es un intercambio consciente.*
14. ¿Qué responde tu clasificador de la semana 7 ante un objeto que no es de ninguna de tus clases, y por qué eso es un problema?
    *Respuesta: responde con seguridad una de las tres, porque es lo único que sabe decir. Una pieza defectuosa podría pasar como buena.*

### Semana 11: Agrupamiento: K-Means y DBSCAN {#preguntas-s11}

[Ver la semana 11](/curso/ia/semana-11)

**Fáciles**

1. ¿Qué es agrupar (clustering)?
2. ¿Cuáles son los pasos de K-Means?
3. ¿Qué dos parámetros tiene DBSCAN y qué controla cada uno?

**De aplicación a tu proyecto**

4. Enséñame tu tabla cruzada. ¿K-Means encontró tus clases por su cuenta?
5. ¿Qué `eps` elegiste y cómo lo elegiste? ¿Cuántos grupos y cuántos puntos de ruido salieron?
6. De tus piezas raras, ¿cuántas marcó DBSCAN como ruido?
7. ¿Qué te enseñó el agrupamiento sobre tu problema que tus etiquetas no te habían dicho?

**Difíciles**

8. Dame tres limitaciones de K-Means.
    *Respuesta: hay que decirle cuántos grupos buscar; todo punto acaba en algún grupo, no existe "ninguno"; prefiere grupos redondos y del mismo tamaño.*
9. ¿Por qué DBSCAN puede detectar anomalías y K-Means no?
    *Respuesta: en DBSCAN un grupo es una zona densa, así que un punto en una zona vacía no pertenece a ninguno y queda como ruido (`-1`). K-Means obliga a asignar cada punto a un grupo.*
10. ¿Qué tipos de punto distingue DBSCAN?
    *Respuesta: núcleo (tiene al menos `min_samples` vecinos dentro de `eps`), frontera (pocos vecinos pero dentro del radio de un núcleo) y ruido (ninguna de las dos).*
11. ¿Qué pasa si `eps` es muy chico? ¿Y si es muy grande?
    *Respuesta: muy chico, casi todo es ruido. Muy grande, todo es un solo grupo gigante y no hay ruido.*
12. K-Means te dice que un punto es del grupo 0. ¿Eso quiere decir que es madera?
    *Respuesta: no. Los números de los grupos no significan nada. Se compara la estructura de la tabla cruzada, no los números.*
13. En tu tabla cruzada, el plástico cae completo en un grupo y la madera y el metal se reparten parejo entre otros dos. ¿Qué te dice?
    *Respuesta: el plástico es genuinamente distinto, pero la madera y el metal no se distinguen con tus características. La división que encontró K-Means puede ser otra cosa, por ejemplo el inicio contra el final de la sesión.*
14. DBSCAN no marcó tus piezas raras como ruido. ¿Qué significa?
    *Respuesta: se parecen demasiado a las normales en el espacio de tus características. Es justo el problema que ataca el autoencoder.*

### Semana 12: Autoencoders para detección de anomalías {#preguntas-s12}

[Ver la semana 12](/curso/ia/semana-12)

**Fáciles**

1. ¿Qué es un autoencoder?
2. ¿Qué es el error de reconstrucción?
3. ¿Qué es el cuello de botella de un autoencoder?

**De aplicación a tu proyecto**

4. ¿Qué umbral elegiste y por qué ese percentil, en función de tu proceso?
5. Enséñame tus dos histogramas. ¿Qué tan separadas quedaron las piezas normales y las anómalas?
6. ¿Cuántas piezas raras detectó tu autoencoder comparado con DBSCAN? ¿Y cuántas falsas alarmas dio?
7. ¿Qué tipo de anomalía detecta bien tu sistema y cuál se le escapa?

**Difíciles**

8. ¿Por qué obligar a la red a pasar por un cuello de botella es lo que hace que el truco funcione?
    *Respuesta: sin cuello de botella la red solo copiaría. Obligada a comprimir, tiene que descubrir las direcciones que resumen tus datos. Lo que no se parece a lo aprendido se reconstruye mal.*
9. ¿Por qué el autoencoder se entrena solo con piezas normales? ¿Qué pasaría si le metieras también las anómalas?
    *Respuesta: tiene que aprender cómo es lo normal. Si ve anómalas, aprende a reconstruirlas también y dejan de dar un error alto.*
10. ¿Por qué no entrenas un clasificador con una cuarta clase llamada "anomalía"?
    *Respuesta: no sabes cómo van a ser las anomalías. Va a aparecer algo que no imaginaste y el clasificador lo metería en la clase que más se le parezca. El autoencoder aprende lo normal y marca todo lo que se sale de eso.*
11. ¿Por qué el umbral se calcula con datos de validación y no con los de entrenamiento?
    *Respuesta: en entrenamiento la red reconstruye demasiado bien, el umbral saldría muy bajo y todo dispararía alarma.*
12. Subes el umbral. ¿Qué cambia?
    *Respuesta: hay menos falsas alarmas, pero se escapan más anomalías. Bajarlo hace lo contrario. Cuál conviene depende de qué le cuesta más a tu proceso.*
13. ¿Qué pasa con un cuello de botella muy chico y con uno muy grande?
    *Respuesta: muy chico, la red reconstruye mal hasta lo normal y las dos poblaciones se juntan. Muy grande, aprende a copiar y reconstruye bien cualquier cosa, incluidas las anomalías. El criterio para elegir es la mayor separación entre poblaciones, no el menor error.*
14. ¿Por qué DBSCAN no sirve como detector en producción?
    *Respuesta: necesita ver todo el conjunto de datos junto para decidir, y en la banda las piezas llegan de una en una. El autoencoder juzga una pieza sola, en un milisegundo.*

### Semana 13: La anomalía como señal de control {#preguntas-s13}

[Ver la semana 13](/curso/ia/semana-13)

**Fáciles**

1. ¿Qué es el umbral de rechazo con `predict_proba`?
2. ¿Cuáles son los dos mecanismos para que tu sistema reconozca que no sabe, y qué detecta cada uno?
3. ¿Qué hace tu sistema cuando detecta una anomalía?

**De aplicación a tu proyecto**

4. Dibújame el diagrama de decisión de tu sistema completo, con tus clases y tus acciones.
5. ¿Por qué esa acción de rechazo y no otra, en tu dominio? ¿Cómo se distingue de las tres acciones normales?
6. Enséñame tu tabla de medición en vivo: clasificación, detección de anomalías y falsas alarmas.
7. ¿Qué anomalía se le escapó a tu sistema y por qué crees que fue?
8. ¿Tuviste falsas alarmas seguidas en vivo? ¿Qué las causaba?

**Difíciles**

9. ¿Por qué primero se pregunta si la pieza es anómala y solo después se clasifica?
    *Respuesta: clasificar algo que no pertenece a ninguna de tus clases es trabajo desperdiciado y da un resultado basura que podrías usar por error. Es lo que hace un operador competente: primero mira si el objeto le resulta familiar.*
10. ¿Por qué la confianza del clasificador no basta para detectar piezas desconocidas?
    *Respuesta: un modelo puede estar muy seguro y muy equivocado. La confianza mide qué tan lejos está el punto de la frontera entre clases, no qué tan lejos está de todo lo que ha visto.*
11. Dame un ejemplo, de tu dominio, de una pieza que pasaría el detector de anomalías pero debería rechazarse por baja confianza.
    *Respuesta: una pieza normal pero que cae justo entre dos de tus clases, cerca de la frontera. Se parece a lo conocido, pero el clasificador no sabe de cuál es.*
12. ¿Por qué el detector es más sensible que el clasificador a un procesamiento distinto entre entrenamiento y control?
    *Respuesta: su trabajo es notar lo que se sale de lo aprendido. Una diferencia pequeña en el procesamiento se le presenta como algo desconocido y dispara falsas alarmas.*
13. ¿Por qué el clasificador y el detector tienen cada uno su propio escalador y su propia lista de columnas?
    *Respuesta: son dos paquetes independientes. Usar el escalador del clasificador en el detector daría resultados sin sentido.*
14. ¿Qué es la deriva del modelo y por qué se reentrenan los modelos en la industria?
    *Respuesta: es que el error de reconstrucción de las piezas normales sube con el tiempo, no porque la pieza cambie, sino porque el sistema se desajusta (sensor sucio, luz, desgaste). Por eso se reentrenan periódicamente.*
15. ¿En qué se parece y en qué se diferencia lo que hace tu detector de lo que hace tu clasificador?
    *Respuesta: los dos son modelos que deciden sobre la misma ventana. El clasificador aprende a separar las clases que conoce y siempre responde algo; el detector aprende cómo es lo normal y puede decir que no reconoce nada.*

---

## Cómo prepararte {#como-prepararte}

Como la vez pasada: corre tu sistema completo unos días antes, de principio a fin. Abre el CMD en la carpeta de tu repositorio, como en la semana 1:

```cmd
> git pull
> python codigo/pca.py
> python codigo/clustering.py
> python codigo/autoencoder.py
> python codigo/control.py
```

Cada uno tiene que correr con los archivos que están en tu repositorio, no con los de tu escritorio. Si alguno falla porque busca un archivo con una ruta de tu computadora (`C:\Users\...`), cámbiala por la ruta relativa (`datos/features.csv`).

Antes de la fecha de entrega, revisa que todo esté arriba:

```cmd
> git status
> git log --oneline -5
```

`git status` no debe mostrar archivos pendientes, y tu último commit debe aparecer también en GitHub, en el navegador.

Para el integrador, que alguien del equipo clone el repositorio en otra computadora y lo levante **siguiendo solo el README**. Si no arranca así, el día de la revisión tampoco.

Y repasa la [lista de preguntas](#preguntas-de-revision). Las de **De aplicación a tu proyecto** son las que más valen la pena: si ya tienes tus números en la bitácora, solo es encontrarlos.

Si alguna falta justificada te cae el día de la revisión, se acuerda otra fecha (artículo 55 del Reglamento General de Evaluación y Promoción de Alumnos). Avísame en cuanto lo sepas, y tramita la justificación ante la Coordinación de Carrera.
