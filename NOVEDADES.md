# Novedades de la oficina

Cada mejora lleva un número. Al actualizar una copia, el supervisor recibe solo las que le faltan.

## 1 (29/12/2026)

- Primera versión de la plantilla: cada proyecto tiene su copia, y lo suyo está en PROYECTO.md.

## 2 (29/12/2026)

- El dibujo se puede ver desde cualquier lado como artefacto privado, uno por proyecto, con `node oficina/foto.mjs`. Solo si la persona lo pide.
- Antes de publicar, `node oficina/oficina.mjs revisar` dice si la libreta lo permite.

## 3 (29/12/2026)

- Publicado como artefacto, el dibujo cambia solo mientras se trabaja. La libreta dice qué mandar en cada paso, antes de lanzar cada agente.
- `agente entra` y `agente sale` anotan quién trabaja donde ningún programa lo anota solo.
- En la computadora no cambia nada: ahí ya era en vivo.

## 4 (29/12/2026)

- Los informes se abren desde Investigación: `--informe https://...` al anotar, o `informe I3 --informe https://...` después.
- `agente entra investigador --para "..."` muestra qué se está investigando.
- Un hilo aparte anota con `oficina/aparte.mjs`, sin tocar la libreta. El supervisor lo suma con `recoger`.
- En un proyecto de la app: el chat principal pasa todo pedido de trabajo al hilo de la oficina. La regla está en EMPEZAR.md, parte 1.

## 5 (29/12/2026)

- Cada pedido se anota con cómo se comprueba: `pedir ... --comprobar "a; b"`, antes de programar. `ver` y `ronda abrir` muestran los puntos.
- En la ronda, simulación e inspección anotan qué vieron en cada punto con `--vistos`. Si queda un punto sin mirar, no cierra como bien. `parte` muestra lo que se vio.
- Los incisos anteriores, sin puntos, siguen andando igual.
- Simulación, inspección y seguridad devuelven un resultado por punto, con la prueba. Cada puesto tiene su `effort`.

## 6 (29/12/2026)

- Cuando la persona vuelve y no pide nada concreto, se le cuenta lo nuevo: `node oficina/resumen.mjs` dice qué cambió desde el último resumen. Después se anota con `--dado`.
- La regla del chat principal cambió: volvé a dejarla como dice EMPEZAR.md, parte 1, paso 5.
- En Ahora se ve de un vistazo qué está hecho, qué está en marcha y qué falta, y en qué paso va cada trabajo. Si el dibujo está publicado como artefacto, volvé a publicar la página, `node oficina/foto.mjs`, sobre el mismo.
- El dibujo muestra las últimas novedades, y la libreta avisa si quedó algo sin mandar.

## 7 (29/12/2026)

- **Repartir mejor.** `reparto` muestra la guía de qué va a cada puesto y lo aprendido; hay que leerla antes de `pedir`. Sonnet por defecto. Opus lleva motivo: `--dificil "cuentas: por qué"`. Que sea lógica no alcanza.
- Analizar es de Investigación: `pedir ... --investigar`. No ocupa lugar de programador.
- **Al actualizar:** los incisos en espera marcados difíciles sin motivo pasan solos a programador. Los que sean analizar, pasalos vos: `puesto T1.1 investigador`.
- **Paralelo.** La libreta avisa cuando hay lugar para otro programador y qué puede empezar. `tiempos` muestra dónde se va el tiempo.
- **Skills.** `hecho` y `ronda control` no cierran sin `--skill` o `--sin-skill "...: por qué"`. `pedir --pantalla` suma la guía de diseño.
- **Lecciones.** `leccion --quien supervisor|simulador|inspector|seguridad` anota lo que salió mal, `lecciones` las muestra y `ronda abrir` las pasa a los que revisan. Las generales vienen en `oficina/lecciones.md`.
- `examen` anota cuánto encontró un revisor en una prueba con errores escondidos. Solo si cambian los que revisan o se les escapó un error real.
- En el dibujo: lo que hizo cada uno queda dentro de su cuadro, lo que se hace ahora tiene un circulito que gira, se ve cuántos trabajan a la vez y qué skill llevó cada tarea. Volvé a publicar la página, `node oficina/foto.mjs`, sobre el mismo artefacto.

## 8 (29/12/2026)

- **Los skills vienen completos, en `skills/`, y se usan de verdad.** Cada agente los abre con `abrir NOMBRE --quien PUESTO --incisos T1.1`, que muestra el texto entero y lo anota. Sin abrirlo no se cierra, salvo que se diga por qué. `guias/` ya no se usa.
- **Pantallas con receta.** `pedir --pantalla` lleva el skill `interfaces`, fotos con `oficina/fotos.mjs` y la `mirada` de inspección. Sin eso no se publica. Si el título habla de una pantalla, `pedir` exige `--pantalla` o `--sin-pantalla "por qué"`. Las fotos tienen que ser posteriores al último `empezar`. Los incisos de pantalla ya anotados sin `--pantalla`, si siguen en espera: `puesto T1.1 programador --pantalla`.
- **Nada nuevo de afuera entra sin control:** skill, plugin o paquete. Skills con SkillSpector, leyendo cada aviso grave. Se anota con `control` y se lista con `controles`. Está en AGENTS.md, sección 5.
- **Que no salga ningún dato.** `hecho`, `control` y `ronda control seguridad` piden `--sale`. Lo que manda algo afuera lleva ronda de seguridad y se anota con `salida`; si queda frenado, no se publica. `oficina/fugas.mjs` ayuda a encontrarlo. En los trabajos que ya estaban abiertos se pide al cerrar cada inciso, o antes de publicar con `declarar T1.1 --sale`. Solo "nada" cuenta como nada.
- **Vigilancia de la app,** con `vigilar`: usuarios, entradas, intentos fallidos, permisos y descargas. Hay que proponérsela a la persona, como dice EMPEZAR.md, parte 7. No se programa sin su sí.
- **lemo-opuscar ya no se usa** y `claude-security` tampoco: va la revisión propia, `cuidar-datos`. El motivo está en EMPEZAR.md, parte 6.
- **Ficha y huella de cada skill.** `skills` las muestra y la libreta las compara sola en cada paso. Al actualizar: `skills sellar --porque "zip nuevo"`. `control mirar` dice si uno nuevo cambió.
- Lo que es de Opus no lo toma Sonnet sin cambiarlo de `puesto`. `descartar` saca un inciso, solo con el sí de la persona.
- El dibujo muestra los controles en Equipo y, en cada pantalla, qué vio inspección. Volvé a publicar la página sobre el mismo artefacto.

## 9 (29/12/2026)

- **Preguntas que se contestan con "sí".** `preguntar` pide `--recomiendo` y acepta una sola por vez. Con `--modulo`, ese módulo no arranca hasta anotar qué confirmó la persona: `respondido --modulo "..." --entendido "..."`. Los datos los busca el agente. Las ideas vienen de grill-me, de Matt Pocock, escritas de nuevo.
- **La oficina ofrece skills.** Con `ofrecer`, de a uno y ya revisado por Seguridad. Con el sí: `propuesta P1 aceptada` y después `instalado P1`.
- **Resumen para bajar.** Botón en Análisis, o `node oficina/informe.mjs`. Lleva tareas, tiempos, pruebas, errores, las veces que la libreta dijo que no y los skills, separando lo comprobado de lo anotado. El artefacto tiene que declarar también `downloads` (EMPEZAR.md, parte 4). Sumá los nombres de clientes y personas con `reservado`.
- `hecho` y `ronda control` piden `--sirvio`: qué cambió en el trabajo gracias a cada skill abierto.
- **Pantallas serias, de planta.** La receta cambió: nada infantil. La vista general, en 3D sobrio; lo de todos los días, en plano técnico. Hay un ejemplo de cada una en `skills/interfaces/ejemplos`. Lo ya hecho no se rehace solo: proponelo.
- **Actualizar con una frase.** "Actualizá la oficina": EMPEZAR.md, parte 9. Con `actualizar.mjs`, que controla el zip, guarda la versión anterior y no toca los trabajos. Se mira una vez por día si hay versión nueva, solo si hay un origen anotado.
- **Más rápida.** Hasta tres programadores a la vez, en módulos distintos y en segundo plano. Los controles largos se anotan con `largo` y no frenan. Durante el trabajo se prueba lo tocado; el control completo, una vez, sobre un commit fijo. Antes, mirar la máquina: anotá en PROYECTO.md qué hora y qué piezas pide.
- **Versiones a la vista.** El zip lleva su número en el nombre y el dibujo muestra la versión instalada. Decile a la persona el número al terminar de actualizar.
- **Claves, nunca.** Nadie las abre, busca ni copia. La libreta rechaza lo que tenga forma de clave y `fugas.mjs` no abre archivos de claves: solo dice dónde hay un problema.
- **Sale supply-chain-risk-auditor,** porque manda afuera nombres de paquetes. Lo reemplaza `node oficina/paquetes.mjs CARPETA --desde COMMIT`, que solo lee archivos de acá. No sabe de fallas conocidas: decilo.

## 10 (1.10, 29/12/2026)

- **Se actualiza sola.** `turno`, al empezar, trae la versión nueva del origen anotado, la controla y la pone. Si falla, vuelve la de antes. Un skill nuevo o cambiado siempre se pregunta.
- **Nada con nombres ni mails sale al dibujo.** Se publica solo lo de una lista fija, tapado. **Ahora:** corré `node oficina/foto.mjs --limpiar`, seguí lo que dice, y avisale a la persona que las versiones viejas de la página pueden conservar algo.
- **Todo se ve en la oficina.** `ahora` y `listo` para lo suelto, `antes` para lo hecho antes de instalar, `mostrar` para propuestas con dibujo, `publicado T1.2` de a partes, `lista` como única lista. **Ahora:** pasá las propuestas que quedaron en el chat y lo ya hecho.
- **Los botones llegan al chat.** Aceptar, Cambiar algo, Rechazar y Pedir algo. **Ahora:** declarar también `comments` en el artefacto (EMPEZAR.md, parte 4) y publicar la página.
- **Un solo artefacto por proyecto: la oficina.** Pantallas y propuestas se abren adentro, a pantalla completa. **Ahora:** fijala primero en la lista. Los otros artefactos no se borran sin preguntar.
- **Contestar corto.** Hasta 40 palabras, sin hablar de modelos ni comandos.
- **El chat entiende solo.** **Ahora:** poné `node oficina/oficina.mjs regla` en el índice de la memoria del proyecto (EMPEZAR.md, parte 1, punto 5).
- **Opus, solo con motivo.** Como mucho uno de cada tres; si no, `--igual`. El dibujo muestra modelo, motivo y tiempo de trabajo sin la espera.
- **Resultados que se entienden.** `ronda control` pide `--probo`, `--paso` y `--quedo`, en lugar de `--detalle`.
- **webapp-testing es obligatorio al probar pantallas.** `usados` dice qué skill se abrió en cada tarea.
- **Nada se ofrece sin revisar.** Skills: `escanear` corre SkillSpector y solo pasa lo que da SAFE. Programas, voces y descargas: `control` y `ofrecer --programa`. Lo ofrecido antes sin control, revisarlo o retirarlo.
- **El mismo método para todo.** `pedir --sin-codigo` para lo que no es programar, y lo propio de cada proyecto en `propio/`.
- **Sale Inkworks.** No se usa ni se ofrece. Si quedó la carpeta, no la borres sin preguntar.

## 10.1 (29/12/2026)

- **Lo que pedís se ve enseguida como proyecto,** antes de tener el plan: `proyecto --titulo "..." --objetivo "..."`. **Ahora:** si algún pedido en curso no está en Proyectos, anotalo así.
- **Todo queda adentro de su proyecto.** `ahora` pide `--modulo`, o `--suelta` si no es de ninguno. En la lista se ve qué se está haciendo en cada uno. **Ahora:** cambiá la regla de la memoria por la nueva (`regla`).

## 10.2 (29/12/2026)

- **El resumen para bajar tapa el nombre del proyecto y los de personas,** también al empezar la frase o en minúscula, y ya no tapa palabras comunes ni siglas. **Ahora:** nada que hacer. Si alguien va a compartir un resumen, leerlo antes: el filtro puede dejar pasar alguno.

## 11 (1.11, 29/12/2026)

- **El proyecto se ve como árbol:** tarea grande, tarea chica y pasos. `pedir` pide `--tarea` y `--tareas`.
- **Lo que ya hay manda.** Antes de una pantalla se anota el formato, y toda propuesta dice qué cambia. **Ahora:** mirá las pantallas y anotalo con `formato`.
- **Aprende de vos.** Lo que corregís (`corrige`) y cada error se leen antes de la tarea parecida.
- **Todo pasa por la oficina.** Se anota antes de bajar (`bajar`), lo averiguado se guarda (`saber`) y cada agente recibe un paquete. **Ahora:** `config --codigo CARPETA` si hay código, y cambiá la regla de la memoria (`regla`). La oficina también se actualiza durante trabajos largos.
- **Menos Opus.** Programa Sonnet; Opus solo si se traba o hay una causa concreta. Se anota lo que usa cada agente (`gasto`).
- **Hasta tres tareas a la vez,** también del mismo proyecto, si no tocan los mismos archivos.
- **Aceptar se nota.** Al tocarlo, la propuesta sale de pendientes en el momento. Se puede cerrar y contestar después. **Ahora:** al llegar "Desde la oficina", anotalo primero y mandá el dibujo antes de seguir.
- **La versión nueva se pone sola aunque siempre haya trabajo:** espera media hora como mucho. Lo que se ve es el nombre (1.11); el número para comparar sigue siendo 11.
- **Esperas claras:** espera tu sí, espera otra tarea o se resolvió en otra. **Ahora:** pasá a `espera` o `resuelto` lo que diga trabado y no lo esté.
- **Probar antes de publicar,** también lo que hizo otro hilo (`probada`).
- **Configuración:** vos elegís ritmo, tareas a la vez y consumo. **Ahora:** preguntá el ritmo una vez (`config`).
- **Mapa claro.** Cada agente muestra si trabaja, piensa, espera o está libre, y en qué proyecto. Se fue el cartel "Preguntarle en qué está": ahora lo dice sola, y desde cuándo. **Ahora:** cerrá cada turno con `pausa --espera "..."` o `pausa --nada`.
- **Propuestas a la vista, de cualquier hilo.** Cada propuesta se abre con "Ver propuesta" dentro de la oficina. **Ahora:** fijá la oficina con `pin_artifact`, comprobalo y anotalo con `foto.mjs --fijada`; después `repaso --mire "..."` para lo que quedó suelto.
- **Silencio en el chat y resolutivo.** Ahí solo se contesta lo que la persona pide; lo demás se ve en la oficina. Vale para todos los hilos. **Ahora:** mandale la regla nueva (`regla`) a cada hilo abierto del proyecto, con `message_thread`, una sola vez.
- **Pocos proyectos grandes.** Una versión o entrega es un proyecto, y lo que trae son sus tareas grandes. **Ahora:** ordená los proyectos con `mover`.

## 12 (1.12, 29/12/2026)

- **Títulos cortos.** Cada tarea, proyecto y propuesta tiene un título de hasta 40 letras que dice de qué cosa. **Ahora:** poné `corto` a lo viejo (`corto T1.2 "..."`).
- **Hora y tiempo.** Cada mini tarea muestra a qué hora se hizo y cuánto tardó. Sin dato, dice "sin dato".
- **Una tarjeta por prueba.** Una ronda se ve como una tarjeta, con cuántas tareas, desde cuándo y qué controles. La lista de nombres se abre al tocar.
- **Propuestas que se tocan.** Se prueban en celular, panel y computadora, con datos inventados. El programa frena textos encimados, cortados o botones muertos.
- **Lo que está en marcha.** Arriba se cuenta lo hecho, lo que está en marcha y lo que falta, con el porqué.
- **Se contesta ahí mismo.** Todo lo que espera a la persona trae sus botones, y las propuestas se abren adentro, con Cerrar, Aceptar, Cambiar algo y Rechazar. Lo que tenga que ser su propio artefacto lleva "Volver a la oficina". **Ahora:** a lo que esté esperando, ponele `--pregunta` o `--propuesta`; y las propuestas que hoy son un enlace, pasalas adentro con `mostrar P1 --dibujo`.
- **Borradores y voz.** Lo escrito se guarda solo hasta mandarlo. Se puede dictar en Chrome y en la app de escritorio. **Ahora:** declará de nuevo las capacidades, con `dictation` (EMPEZAR.md, parte 4).
- **Una versión por vez.** Lo que falta pasa a la siguiente con `pasar`. **Ahora:** juntá en una las versiones abiertas.
- **Objetivo cumplido.** Con todo hecho, la oficina pregunta si se cumplió el objetivo. Se contesta con `cumplido --si` o `cumplido --falta`.
- **Una sola oferta.** La oficina se ofrece una vez por tanda, con un mensaje de una frase y la oficina adjunta. **Ahora:** cambiá la regla de la memoria (`regla`) y mandala a los hilos abiertos con `message_thread`.
- **Sin códigos.** Nunca T3.2 ni P1 a la vista: siempre el título corto. Entre paso y paso se mira si la persona mandó algo desde la oficina.

## 13 (2.1, 30/12/2026)

- **Cada dato en un solo lugar.** Hecho ahora está adentro de cada proyecto, y lo que no es de ninguno, en Sueltas. **Ahora:** mandale la regla nueva (`regla`) a cada hilo abierto, con `message_thread`, y cambiá la de la memoria.
- **Árbol de a un proyecto,** con flechas, y filtro de pendientes o completos.
- **Camino de cada tarea** y novedades por versión, contadas por lo que cambia para vos. **Ahora:** lo que se ve se cierra con `hecho ... --para-vos "..."`.
- **Preguntar antes que dibujar.** Las elecciones traen un botón por opción, y «Otra cosa». **Ahora:** usá `--opciones "A: detalle; B: detalle" --recomiendo A`; desde otro hilo, `aparte.mjs preguntar`, que entra sola.
- **Dibujar pide motivo.** **Ahora:** `mostrar` lleva `--cambian N` y `--por-que-dibujo "..."`.
- **Corregir sin empezar de cero.** Cada dibujo queda como versión y se edita solo la parte que cambia.
- **Cuánto cuesta dibujar.** **Ahora:** anotá `gasto P1 --modelo ... --tokens N` después de cada boceto y corrección.
- **Tus palabras, tal cual.** Lo que decís llega al Supervisor como lo dijiste, y averiguar es de Investigación. **Ahora:** guardalo con `dicho "..."` o `pedir ... --dicho "..."`.
- **Orden en los archivos.** Un solo artefacto, la oficina, y en el proyecto solo lo terminado. **Ahora:** corré `repaso-archivos`, mirá los artefactos y hacé una sola pregunta.

## 14 (2.2, 30/12/2026)

- **Tus correcciones no se olvidan más.** Antes se repasaban solo las últimas cinco. Vuelven también las viejas. **Ahora:** mandale la regla nueva (`regla`) y las correcciones que da `turno` a cada hilo abierto, con `message_thread`.
- **Tu formato se mide.** Un dibujo que cambia colores, letra, botones u orden sin que lo pidas no se muestra. **Ahora:** guardá una pantalla que la persona ya aprobó: `formato --base pantalla.html`. Si no hay ninguna, la primera que acepte queda sola.
- **Si corregís lo mismo dos veces, frena** hasta decir qué control faltó.
- **Mismo trabajo con otro tema, una sola base.** Lo que aceptás le llega a todos los temas. **Ahora:** si `turno` avisa dos bases, hacé esa única pregunta.
- **Cuánto falta** en lo que está en marcha, cuando hay casos para calcularlo.
- **No te vuelve a mandar lo que ya contestaste,** ni dos propuestas del mismo módulo: lo nuevo se suma a la abierta. Cada control de la prueba se lee en un renglón, y "casi" no publica.
- **Análisis por día, semana o mes,** con el calendario del mes.
- **Una propuesta grande se muestra por partes.** Cada pestaña o sección se mira con "Está bien" o "Cambiar esto", y el completo llega al final. **Ahora:** lo que hoy esté como un dibujo grande abierto se vuelve a mostrar por partes, sin rehacerlo: `partes P5 --lista "..."`, cortarlo en un archivo por parte y `mostrar P5 --partes carpeta/`.
- **Se corrige solo lo marcado.** Las partes que dijiste que están bien quedan iguales; para tocarlas hay que preguntarte.
- **Un HTML con varias pestañas o secciones de golpe se frena,** también en documentos y desde otros hilos.
- **Cada parte aprobada ya se puede programar, probar y publicar sola.**
- **`boceto` mide el formato igual que `mostrar`,** y cambiar el título de un proyecto pide también su título corto (`proyecto T1 --titulo "..." --corto "..."`).

## 15 (2.3, 30/12/2026)

- **Antes de publicar la página nueva, declarar seis capacidades** (la declaración reemplaza a la anterior): `{"db": {"rules": [{"path": "", "read": "view", "write": "admin"}, {"path": "buzon", "read": "owner", "write": "owner"}]}, "downloads": true, "comments": {}, "dictation": {}, "assets": {}, "sample": {}}`. **Ahora:** `declare_capabilities` primero y recién después publicar encima; mandale además la regla nueva (`regla`) a cada hilo abierto.
- **Lo que mandás desde la oficina queda guardado sin pedir permiso,** con archivos y dictado, y se lee en cada turno. Si Claude está quieto, "Avisarle ahora". Un pedido nuevo lo toma un supervisor limpio.
- **La configuración que cambiás en la página vale desde la próxima tarea.**
- **Consumo a la vista:** gasto por modelo y tiempo por área, un solo aviso, y un tope por tarea cuando hay 5 parecidas.
- **Lo que ya habías pedido se une** y te dice de qué día era.
- **De la 2.2, sin anotar:** cada control de una prueba se resume en hasta 90 letras y existe el estado "Casi".
- **También de la 2.2:** ya no están el árbol de Proyectos ni, en Análisis, "Qué áreas investigó" y "Skills más usados".

## 16 (2.4, 30/12/2026)

- **Seguridad:** un comentario vale como tu palabra solo si lo escribió el dueño, y los comandos que la oficina imprime no llevan nada que la consola pueda correr.
- **No te pregunta si se cumplió el objetivo: lo mira.** Queda "En observación" y pasa a "Cumplido" si en 7 días usaste la oficina y no lo volviste a pedir. Las preguntas viejas se sacan solas. **Ahora:** mandale la regla nueva (`regla`) a cada hilo abierto y sumá `proyecto T1 --se-sabe "..."` a lo que esté abierto.
- **Si volvés a pedir algo parecido,** el Supervisor decide si es lo mismo; si lo es, el proyecto se reabre con la causa.
- **Más cosas a la vez:** dos tareas en partes distintas del mismo archivo trabajan en copias y se juntan sin pisarse; si chocan, no se escribe nada y queda respaldo.
- **Dos tareas que cambian datos distintos** ya no se esperan.
- **Se dice por qué algo va en fila** y qué falta para que vaya junto.
- **Lo que Investigación propuso sin que lo pidas** avisa arriba con un número. Análisis va en cuatro partes y tiene buscador.

## 24 (2.12, 30/12/2026)

- **Memoria del código:** cada tarea recibe lo que ya existe y se parece, para usarlo y no hacer otro casi igual. `codigo buscar "..."` y `codigo --repetido`. **Ahora:** corré una vez `codigo --carpeta RUTA_DEL_REPO`. No instala nada, no manda nada afuera y no gasta.
- **El código, por dentro:** en Proyectos, un dibujo de las partes y cómo se conectan; al tocar una, qué tiene adentro. También lo repetido, para unir.
- **Reglas aprendidas más cortas:** `turno` dice cuáles repiten lo mismo, cuáles son largas y cuáles nunca hicieron falta (`juntar`, `archivar`).
- **Recuerda lo que rechazaste:** va en cada tarea parecida y se ve en Memoria.

## 25 (2.13, 30/12/2026)

- **El horario se lee en el celular.** Cada hora trabajada es un renglón de 60 minutos, la última arriba, con barras gruesas y el nombre de quién trabajó. Al tocar una barra, qué hizo y de qué hora a qué hora.
- **Figura también lo que hizo otro hilo.** Si no se sabe cuándo empezó, se marca cuándo terminó. **Ahora:** al cerrar lo de otro hilo, decí cuánto llevó: `otrohilo T1.2 --listo "..." --prueba "..." --minutos 40`.

## 26 (2.14, 30/12/2026)

- **Vuelve el círculo del día,** arriba de todo al abrir: hechas hoy, en curso y faltan.
- **El horario, como tabla:** una fila por puesto, siempre a la vista, y las horas se deslizan de costado. Cada barra lleva escrita su hora, cuánto duró y la tarea. En la computadora, "Ver a todo el ancho".
- **Investigación trabaja más.** Con ritmo seguido arranca sola cuando hay lugar: hasta 4 veces por día, o 2 si se eligió ahorrar, con tope de gasto. Cada vez mira algo distinto. Con tres propuestas sin contestar no suma otra. **Ahora:** cuando `turno` diga INVESTIGACIÓN, lanzala en segundo plano y seguí con lo tuyo.

## 23 (2.11, 30/12/2026)

- **Menos pruebas fallidas:** quien programa prueba cada punto y cuenta qué vio (`hecho ... --probe "1=...; 2=..."`) antes de la prueba grande. **Ahora:** pasales la regla nueva a los agentes que lances.
- **El día, por horario, más claro:** barras más anchas y, abajo, cada tarea con su inicio y su fin; al tocarla, qué se hizo.
- **Los artefactos del proyecto, adentro de la oficina:** en Proyectos se abren y se vuelve, sin salir al chat. **Ahora:** anotá los que ya tenga el proyecto con `entregable --tipo artefacto --enlace ...`.
- **Una oficina quieta también se actualiza:** al despertarse mira si hay versión nueva. Antes esperaba a que alguien le escribiera.
- **Investigación, una vez por día** con ritmo seguido: una sola cosa, elegida para el proyecto. Se ve a qué hora trabajó y qué encontró.
- `ficha T1.1,T1.2` muestra tareas enteras: antes no existía y fallaba.

## 22 (2.10, 30/12/2026)

- **El chat de la oficina contesta y arranca.** Al tocar Enviar o aceptar algo, la página dice "Recibido" al instante y despierta al Supervisor sola. Si no se pudo, lo dice ahí y deja el botón. La primera vez puede pedir un permiso. **Ahora:** contestá cada mensaje en una línea antes de repartir.
- **Lo probado y subido se ve hecho,** aunque falte cerrar el proyecto. **Ahora:** lo que ya se probó y se subió se cierra con `publicado T1 --probado "qué se corrió y qué dio" --revisado "..."`. Lo que toca datos sigue pasando por Seguridad.
- **Dictar en el celular:** el botón del micrófono abre el teclado y dice dónde tocar para hablar.

## 21 (2.9, 30/12/2026)

- **Gasta menos al esperar:** tras tres despertadas sin nada para hacer, pasa a cada 4 horas; con trabajo, vuelve a cada hora.
- **Mide cuánto gasta cada vuelta** del chat y propone uno nuevo antes de que se ponga caro.

## 20 (2.8, 30/12/2026)

- **No se queda dormida:** al terminar de contestar, el chat se dormía aunque hubiera tareas. Ahora se despierta sola cada hora y sigue. **Ahora:** `turno` pide el despertador; si la persona ya pidió que no te quedes quieta, ese es su sí.
- **Sin tareas, busca o pide:** no cierra callada; deja una pregunta con opciones para seguir.
- **Lo que quedó colgado** más de una hora se vuelve a lanzar.
- **El día, por horario,** en Análisis: una barra por agente con las horas que trabajó; al tocarla, qué hizo.
- **Avisa el gasto antes de pasarse,** no después.
- **La oficina dice si está dormida** y cuántas tareas faltan.

## 19 (2.7, 30/12/2026)

- **El Supervisor, por dentro:** al tocarlo ves a quién le dio cada tarea, su plan (ahora, después, te espera) y cómo reparte.
- **El Supervisor avisa** en su chat lo que terminó, lo que falló y lo que necesita, con un número. No gasta.

- **Nadie libre con tareas para empezar:** cada paso lo avisa hasta que arranque, y el hilo principal reparte antes de seguir.
- **Se actualiza sola** también en medio de un turno largo.

## 18 (2.6, 30/12/2026)

- **Lo que pedís arranca solo.** El turno no cierra con pedidos sin tomar o tareas listas. **Ahora:** corré `turno` y empezá lo que liste.
- **En marcha de verdad.** Cuenta lo que se investiga, lo hecho que falta probar y lo que hace otro hilo (`otrohilo T1.2 --hilo nombre`; al terminar, `--listo`).
- **El Supervisor es un chat:** enviar, adjuntar y audio. La foto mandada se ve. **Ahora:** a cada mensaje, `contestar M3 --texto "..."`.
- **"Espera tu sí" siempre trae sus botones.** Lo que solo podés hacer vos sale como "Te toca": pasos, Copiar y Listo (`tetoca`). Las instrucciones no se dibujan más.
- **Partes distintas, en paralelo:** hasta tres programadores juntos. **Ahora:** a las tareas sin `--toca`, decíselo y empezalas.
- **Lo hecho se prueba solo** y el control avisa textos encimados.
- **Trabada, solo si no hay otra.** Antes se prueba con Opus y por dos caminos. La razón se lee entera.
- **Consumo con el Supervisor adentro** (`medi`, una vez por día) y sin precios.
- **Reglas más cortas:** se lee un cuarto menos. **Ahora:** mandale la regla nueva (`regla`) a cada hilo abierto.
- **Investigar es comparar:** skills y programas, tres opciones con fuente (`investigacion --tipo opciones`).
- Un pedido cortado a la mitad ya no se pierde, y repetir un cambio no lo duplica.
- Dos proyectos del mismo módulo se juntan solos.

## 17 (2.5, 30/12/2026)

- **No frena sola.** Si una tarea se traba o espera, sigue con la siguiente. Con ritmo seguido no cierra el turno si queda algo para empezar; si el turno se acaba, deja un aviso para seguir.
- **Lo hecho se cierra.** Ves aparte lo que falta probar o cerrar de lo que falta hacer. **Ahora:** corré `turno` y cerrá junto lo que liste como hecho sin cerrar.
- **Gasta menos.** Cada agente lee solo sus reglas, va uno nuevo por tarea y conviene un chat por versión. **Ahora:** mandale la regla nueva (`regla`) a cada hilo abierto y lanzá los agentes con `reglas PUESTO`.
- **Investigación y Control muestran** cuándo corrieron por última vez y cuánto gastaron en 14 días.
- **Tus archivos en Proyectos:** PDF, videos e imágenes, por tema (`entregable`). Y el proyecto puede tener su imagen.
- **Antes y Después** en las propuestas que cambian una pantalla aprobada.
- **Se cuenta qué partes de la página se usan** (`uso`), para proponer mejoras. No se saca nada sin tu sí.

## 27 (2.15, 30/12/2026)

- **Se ve al instante.** Apenas la persona manda una tarea, la oficina la muestra en marcha y la suma al círculo.
- **Lo que hay que decidir va en Ahora**, como tarjeta con opciones. `contestar` no deja mandarlo como texto del chat.
- **Código repetido:** se ofrece unirlo en Ahora, y cada cosa tiene su «¿Unir?». Con el sí, se crea solo el proyecto «Unir código repetido» (`codigo --unir todo`). Sin el sí no se toca nada.
- **Avisa si no se actualiza.** Sin origen anotado, la oficina lo dice en Ahora y pide el enlace de GitHub. **Ahora:** si `turno` dice SIN ORIGEN, anotalo cuando la persona lo diga. No lo adivines.

## 28 (2.16, 30/12/2026)

- **El horario, más angosto.** Una sola fila por puesto. Dentro de cada barra va el subproyecto (la tarea grande); al tocarla o pasar por encima, sus tareas con hora y duración. Lo que se hizo a la vez va en la misma barra, con «+1». **Ahora:** poné siempre `--tarea` con el nombre corto del subproyecto, por ejemplo "Supervisor".
- **La bienvenida no vuelve** después de «Entendido», en ningún aparato.
- **Lo que hace otro hilo ya no frena la actualización sola.**

## 29 (2.17, 30/12/2026)

- **El Supervisor encara cada pedido antes de repartir** (`encarar M3`): qué entendió, dónde va, qué falta averiguar, qué cuidar y si cambia lo pedido. Un pedido largo lo ordena primero Haiku, entero. Se ve en su sala: ya no aparece vacía mientras arma el plan.
- **Si queda como lo pidió, arranca. Si lo cambia, lo presenta** y no se programa hasta el sí.
- **Un proyecto se propone con números:** investigado antes, para qué sirve, cuánto ahorra (medido o estimado) y un gráfico. Una decisión va como pregunta con botones, sin «Ver propuesta».
- **La pestaña Ahora se lee de arriba abajo:** lo que espera respuesta, lo que está en curso, lo trabado y lo pendiente. Lo aceptado sin empezar va con los pendientes de Proyectos.
- **Lo trabado no se queda quieto:** `turno` pide mirar si ya está hecho, reintentar hasta dos veces y, si no sale, le pregunta a la persona en Ahora con la razón entera.
- **El código, por dentro:** dos colores (lo que usa y lo que la usa) y qué hace cada parte (`codigo --explica`).
- **Ahora:** lo que hace otro hilo se anota igual (`pedir` y `otrohilo`), así el plan y el círculo no quedan vacíos.

## 30 (2.18, 30/12/2026)

- **Se ve en qué parte va lo que se programa.** Ahora muestra cada tarea en marcha con lo que está haciendo («Armar el título»), una barra por partes y hace cuánto empezó; al tocarla, las partes anteriores y lo que llevó cada una. **Ahora:** quien programa corre `avance T1.2 --parte "..." --va 2 --de 5` al pasar de parte, también desde otro hilo. El Supervisor deja corriendo `avances --espera`, que avisa cada diez minutos si hay algo nuevo para mandar al dibujo.
- **Ahora suma** lo que falta verificar y las investigaciones del último día.
- **Lo publicado ya no marca «0 de N».** Una tarea con «publicado» escrito a mano como estado se corrige sola al leer la libreta.
- **Uso de IA con rótulos:** qué parte del costo y cuántos tokens de cada modelo, por separado. `numeros` vuelve a sumar todo, e Inspección no puede dar por bien una ronda si algo no cierra.
- **Cada sala muestra el día** y cuándo trabajó cada puesto, sin decir en qué. Se pasa de día con las flechas.
- **Herramientas sale del proyecto,** no de un texto fijo. GitHub se reconoce solo. **Ahora:** lo demás que use el proyecto, con `herramienta "Nombre" --conectada "cómo se comprobó"`.
- **Hasta tres en curso, contando lo de otros hilos,** y nunca dos sobre lo mismo. `otrohilo` lo exige igual que `empezar`. **Ahora:** si `turno` dice DEMASIADAS EN CURSO, dejá solo las que se están haciendo.
- **Los usos de skills dicen desde cuándo se cuentan** y cuántos son de hoy. Lo que hace otro hilo también los anota: `otrohilo ... --skill "nombre"`.

## 31 (2.19, 30/12/2026)

- **El orden es Proyecto, Subproyecto, Módulo y tareas.** El módulo va con `--submodulo`. **Ahora:** si `turno` dice ORDENÁ, juntá las de la misma familia con `ordenar T6 --arbol "Pantallas > Ahora: T6.1,T6.7; Números: T6.3"`. No cambia nada de lo hecho.
- **Cada subproyecto muestra su lógica en un diagrama:** sus módulos, cuánto tiene hecho cada uno y qué necesita qué. Sale de lo que cada tarea espera y de los archivos que toca (`--toca`), con el mapa del código. Tocar un cuadro abre su módulo.
- **Repetido es lo que hace lo mismo, no lo que se llama igual.** Se compara lo de adentro; `codigo --repetido` dice también cuáles comparten el nombre y no se unen.
- **Tiempo trabajado, sumado,** en Análisis, en lugar del horario del día. Una línea por área que sube mientras trabaja y queda plana mientras está quieta; al tocar un área, sus agentes. Por día, semana o mes. Cada día queda sumado, así los meses no se pierden.
- **Enviar ya no abre el chat de Claude al costado.** El mensaje, un Aceptar o una opción quedan guardados y se leen en la próxima vuelta. Si no puede esperar, **Urgente**: avisa en el momento, y eso sí abre el chat. **Ahora:** lo del buzón puede llegar sin comentario; leelo al empezar cada turno y en cada `despierta`.
- **Las salas:** las horas del eje caen justo sobre las barras y no se parten. Cada puesto dice cuántas tareas hizo sin que se sepa cuánto llevaron; Análisis también. **Ahora:** `otrohilo --listo` pide `--minutos` (y `--control` si se probó ahí), para que el tiempo no salga de menos.
- **Investigación sigue el ritmo:** cada 10 tareas cerradas, `turno` pide una búsqueda de qué mejorar, aunque no hayan pasado las horas.
- **No da siempre la razón:** si algo resta o está equivocado, lo dice antes de hacerlo, con el dato.
- En el código por dentro, los hilos dicen «Lo usan:» y «Usa a:».
- La propia oficina unió lo suyo: guardar un JSON, el enlace del informe y buscar por raíces están una sola vez.

## 32 (2.20, 30/12/2026)

- **Trae cinco skills nuevos, por eso esta versión pide un sí** antes de ponerse. Tres de afuera, elegidos por el dueño de la plantilla y revisados: Ponytail (código corto), Diagram Design (diagramas; recortado, sin programas ni letras de internet) y cuatro de Matt Pocock (preguntar, nombres, módulos y arquitectura). Dos propios: item-flia y proyect-maker. Ninguno manda nada afuera; origen y licencia en `skills/LICENCIAS.md`.
- **Familias de tareas (item_flia).** Las que comparten lógica se escriben una vez: si cambia lo común, cambia para todas. La familia la decide quien coordina, no una coincidencia de palabras. Quien programa recibe qué se comparte y quién más lo usa, y al cerrar se actualiza un resumen de 3 a 5 renglones. Se ven en Proyectos. **Ahora:** `pedir` muestra las familias y `empezar` no arranca una tarea nueva sin la suya: `familia T1.2 --palabras "stock; restar; rotura" --en F1`. Al cerrar: `hecho ... --familia "qué hace; qué se comparte y en qué archivo; qué cuidar"`.
- **Armador de proyectos (proyect-maker).** De la idea al reparto: una sola investigación con tope de gasto, si conviene o no, módulos, propuesta y, con el sí, tareas.
- **Las propuestas de proyecto muestran siempre lo mismo:** qué ataca, qué soluciona, qué mejora, módulos, herramientas y gasto de IA, medido o estimado. **Ahora:** `propuesta --proyecto` pide `--ataca --soluciona --modulos --herramientas --gasto-ia --gasto-como`, además de lo de antes. Las que ya estaban no cambian.

## 33 (3.1, 31/12/2026)

- **Se despierta en un chat limpio.** La tarea programada abre un chat nuevo, que lee lo justo, hace una vuelta y se cierra, en vez de despertar al chat largo, que en cada vuelta relee todo. Si el chat limpio no puede leer el buzón o publicar el dibujo, lo anota y la oficina vuelve sola a despertar el mismo chat. A una oficina que ya tiene despertador se le ofrece una vez; sin su sí no cambia nada. **Ahora:** una vuelta de esas empieza con `despierta --limpio`; si algo no se puede, `despierta --no-pude "qué falló"`.
- **Cada agente trabaja en su propia copia del código,** hasta tres a la vez, y al terminar se juntan los cambios. Incluye lo que todavía no se guardó en git. Si dos tocaron el mismo renglón, avisa y no pisa nada; lo que un agente borró no se borra sin decirlo. Sin git, sigue como antes, con copias de archivos. **Ahora:** cada programador trabaja en la carpeta que le dice `empezar`, y antes de `hecho` va `unir`.
- **El gráfico de tiempo dice qué mide cada lado:** «Horas acumuladas» y «Hora», con números más grandes para el celular.
- **Investigación trabaja más seguido:** con ritmo seguido, hasta 8 por día, o 4 si se eligió ahorrar, cada una con tope de gasto. El número se cambia en Configuración, o con `config --investigaciones 8 --si "lo que dijo"`.
- **Los minutos de Investigación se anotan.** Antes una búsqueda anotada recién al final figuraba con un minuto o ninguno. **Ahora:** `investigacion` e `investigado` piden `--minutos`, salvo que ya se estuviera midiendo. Las de estos días que llevaron más, si se sabe cuánto: `investigacion I3 --minutos 6`.

## 34 (3.2, 31/12/2026)

- **La tarjeta de cada puesto muestra sus skills de verdad:** los que tiene asignados y cuántas veces usó cada uno. Antes era una lista escrita a mano en la página, que no cambiaba nunca, aunque hubiera skills nuevos. En Equipo, cada skill dice quién lo usa, cuándo, qué necesita y si falta instalarlo.
- **Los skills de quien coordina e investiga ahora se piden:** `proyect-maker` antes de proponer un proyecto, `item-flia` al abrir una familia, `feature-dev` al planear y al investigar el código. Una vez por día alcanza. **Ahora:** si un comando lo pide, `abrir NOMBRE --quien supervisor`, seguirlo y repetir; si no hacía falta, `--sin-skill "nombre: por qué"`.
- **Lo que hace otro hilo también cuenta.** **Ahora:** `otrohilo --listo` pide `--skill` con los que ese hilo usó, y `--sin-skill` para los que no. Solo lo que pasó de verdad.
- **Investigación estudia los skills.** Los recién sumados, y los que nadie usa después de varias tareas: qué aportan a este proyecto, a qué puesto le sirven y qué necesitan. **Ahora:** `skills estudiar NOMBRE --sirve "..." --aporta "a; b" --a "programador: cuándo" --minutos 4`. Desde ahí cambia la tarjeta de ese puesto.
- **Resumen y mapa mental de cada proyecto,** al abrirlo en Proyectos: para qué es, qué hace, cómo funciona, qué se investigó y decidió, con qué se hizo y qué falta. Se abre tocando cada rama.
- **Los skills propios muestran su lógica** en un mapa, en Equipo: item-flia, proyect-maker, interfaces, cuidar-datos y los que sume el proyecto. Sale de su propio texto, así que cambia si el skill cambia.

## 35 (3.3, 31/12/2026)

- «Faltan» cuenta también las ideas aceptadas que nadie empezó, y la libreta manda a empezarlas en cada vuelta. Si una ya quedó resuelta: `propuesta P7 hecha --quedo "qué se hizo y cómo se ve que anda"`.
- El mismo rechazo repetido en un minuto cuenta una vez: antes, un paso repetido en ráfaga parecía un problema grande.
- Lo que entrega otro hilo también llega probado punto por punto (`otrohilo ... --probe "1=qué hizo y qué se vio"`), antes de la prueba grande.
- Cada proyecto tiene a la vista «Resumen y mapa»: el orden con lo que lleva hecho, módulos, lógica, dependencias, dónde se usa, qué se decidió, errores aprendidos y qué falta. `nota` queda unida a su proyecto (`--en T1` si hay varios abiertos).
- El puesto Seguridad mira cada skill (`skills seguridad NOMBRE`) y queda en su tarjeta y en la ficha del skill: cuándo, qué vio y qué manda afuera. Uno sumado por el proyecto no se abre sin eso; si cambia un archivo, se mira de nuevo.

## 36 (3.4, 31/12/2026)

- **Se actualiza antes de cada tarea:** al empezar una mira si hay versión nueva, la pone y arranca ya con ella. Entre pasos, cada 10 minutos. Arriba dice «Actualizando a la 3.5 en la próxima tarea» o «Actualización 3.5 disponible».
- **El programa, por dentro:** pasó a Equipo. Cada parte lleva un nombre en criollo, qué hace, cómo lo hace, quién la usa, qué necesita y qué trabajos la cambiaron; los archivos quedan al final. Lo que nadie contó sale de los comentarios del código. Para contarla bien: `codigo --explica "src/caja" --nombre "Cobros" --hace "..." --logica "...; ..." --usan "...; ..."`.

## 37 (3.5, 31/12/2026)

- **Lo escrito no se pierde:** el texto y las fotos sin mandar vuelven solos si la página se recarga. La foto se ve junto al texto antes de enviar. El dictado dice cómo hacerlo en cada aparato.
- **Todo pedido queda asentado:** lo que la persona manda entra solo como pendiente y va primero. Sale con `pedir --dicho M4`, o con `dicho M4 --visto --porque "..."` si no hacía falta nada.
- **El Supervisor delega:** `ahora` a su nombre es para repartir, revisar o contestar; buscar y programar van a su puesto. `delega` dice quién hizo qué hoy. Lo de otro hilo figura en su puesto, con tiempo y modelo: `otrohilo T1.2 --hilo NOMBRE --quien programador --modelo sonnet`.
- **Análisis por período:** cada número es del día, la semana o el mes elegido. Los exámenes llevan su fecha y qué errores se encontraron y cuáles se escaparon: `examen ... --encontrados "a; b" --escapados "c" --cuando 2026-12-31`.
- **Un dato, un solo lugar:** el título es la tarea, no el puesto; el resumen del proyecto no repite nada y el orden es un diagrama con hilos. Regla general en AGENTS.md, sección 6.

## 38 (3.6, 31/12/2026)

- **Un pedido arranca apenas llega:** el turno no se cierra con pedidos de la persona sin empezar si hay lugar. La libreta dice el comando que sigue.
- **No queda dormida con tareas:** mientras haya algo a medias se deja un aviso de una sola vez, a los 10 minutos si avanza y más espaciado si no. Lo que quedó sin noticias se retoma o vuelve a pendiente. Al despertar también se actualiza. Una oficina ya dormida con una versión vieja no se entera sola: la frase para revivirla está en INSTALAR.md.
- **Si el código cambia, se revisa de nuevo:** lo probado deja de valer si después cambia un archivo de esa tarea.
- **Vueltas de control aparte:** mirar si hay algo no suma como trabajo del Supervisor.
- **Análisis con fecha:** el gasto de IA cambia con el día, la semana y el mes. Lo que no tiene fecha va en un renglón aparte.
- **La lógica, en un solo lugar:** Proyectos muestra solo tareas. En Equipo, «El programa, por dentro» junta partes y familias (item_flia) con su procedimiento, hilos, archivos y cuándo se usa, y un mapa compacto por proyecto.
- **Nada escrito fijo:** puestos, modelos y horario salen de una sola fuente; el huso se cambia con `config --huso`. Regla en AGENTS.md: antes de escribir una lógica, buscar si ya existe.

## 39 (3.7, 31/12/2026)

- **Cuándo se midió el gasto:** Análisis, Gasto, dice la última vez, también cuando el período está vacío.
- **Control diario del consumo:** una vez por día Investigación mira en qué se gastó y si algo puede gastar menos. Se ve en Análisis, Gasto; si hay un cambio que ahorra, llega como pregunta. Si Opus pasa el 40 % del costo de un chat, aparece un aviso.
- **El programa, por dentro, en todos los proyectos:** el mapa se pide con cualquier tarea de programar o repositorio anotado, y Equipo dice si falta. Un proyecto sin código lo cierra con `codigo --no-hay`.

## 40 (3.8, 31/12/2026)

- **Seguridad de noche, una sola vez:** corre al terminar la última tarea; de noche (22 a 7, hora de la persona) no hay controles sueltos. De día sigue igual.
- **Lo trabado vuelve solo:** una tarea sin noticias ya no figura «Trabajando»; se avisa y vuelve a la cola. Se revisa en el próximo comando de la oficina.
- **Ponytail en todo lo que se programa:** también en tareas sin lógica, y el otro hilo no cierra sin decir qué usó.
- **Cada área muestra lo programado.**
- **Equipo con diagramas:** cada parte abre con Recibe, Hace y Pasa a. «El programa, por dentro» se minimiza y queda así.
- **Botón «Descargar última versión»:** aparece en Ahora cuando una versión espera tu sí; si trae un skill, lo nombra ahí. La oficina lo aplica en su próximo turno.
- **Cuánto trabajo queda:** en Análisis, Tiempos, con el promedio por tipo de tarea.
- **El Supervisor pasa a Sonnet:** coordinar no necesita Opus.

## 41 (3.9, 31/12/2026)

- **Skills obligatorios cuando tocan:** el paso no se cierra sin abrirlos; una excusa ya no alcanza. Si uno está apagado, cambiado o no abre, avisa y no traba.
- **Ahorrar de verdad:** con solo elegirlo, 1 tarea a la vez, 2 investigaciones por día, despertador cada 4 horas, sin buscar mejoras y Supervisor en Sonnet. Al volver a normal vuelve todo, menos lo fijado a mano.
- **Menos lectura al empezar:** un mapa que se lee siempre y fichas que se abren cuando tocan. Haiku lee el material largo que cambia; las reglas se leen originales.
- **Investigar siempre:** la primera tarea de un trabajo no cierra sin investigarlo, y sin tareas primero se busca: si algo sirve se sigue, si no se frena. Ahorrando no.
- **Actualizaciones firmadas:** con la clave puesta, una versión sin firma o con otra firma no entra. Hasta que la persona cree su clave, todo sigue como antes.
- **Buzón:** un pedido que nombra un tipo de clave ya no se toma como si trajera una.
