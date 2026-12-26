<p align="center">
  <img src="assets/logo.svg" width="96" height="96" alt="Logo de Lienzo: tarjetas conectadas por una flecha">
</p>

# Lienzo

<p align="center">
  <a href="LICENSE"><img alt="Licencia propietaria" src="https://img.shields.io/badge/Licencia-Propietaria-64748b"></a>
  <img alt="Versi&#243;n 0.54.0" src="https://img.shields.io/badge/Versi%C3%B3n-0.54.0-10a37f">
  <img alt="Claude Code" src="https://img.shields.io/badge/Claude_Code-d97757">
  <img alt="Codex" src="https://img.shields.io/badge/Codex-10a37f">
  <img alt="coda" src="https://img.shields.io/badge/coda-5b9cff">
  <img alt="Pi" src="https://img.shields.io/badge/Pi-64748b">
  <img alt="Kiro" src="https://img.shields.io/badge/Kiro-8b5cf6">
</p>

**Una fábrica de software con agentes.**

Convertí un objetivo en trabajo coordinado entre Claude Code, Codex, coda y otros agentes.
Una coordinadora reparte los encargos, recibe los informes y verifica lo producido.
Vos seguís el trabajo desde un tablero e intervenís cuando hace falta.

Las sesiones pueden correr en una PC o repartirse entre esta PC y hasta 4 emparejadas de la misma LAN.
El método conecta construcción, revisión y aprendizaje: cada ronda deja decisiones y evidencia
que sirven para la siguiente.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/portada-dark.svg">
  <img width="640" alt="Tablero con tarjetas unidas por flechas: vos pedís desde la PC o el celular, una coordinadora reparte los encargos entre Claude Code, Codex y Kiro en dos PCs, los informes vuelven, se verifican y queda el commit; la coordinadora te pregunta sólo lo que te toca" src="assets/portada-light.svg">
</picture>

## Qué resuelve

- **Varias terminales, un solo lugar.** Cada sesión es una tarjeta. Las que piden un permiso o hacen
  una pregunta pasan a «Te necesita» y se contestan desde ahí.
- **Sin copiar resultados a mano.** Conectás dos sesiones y el informe vuelve solo cuando una termina.
- **«Listo» no alcanza.** Factory verifica cada entrega sobre un commit y commitea al aceptarla.
- **Lejos de la PC.** El tablero y Factory también se usan desde el [celular](#app-android), por Tailscale.

## Cómo se ve

![Tablero en modo claro con sesiones inventadas, dos PCs, conexiones, una pregunta y un permiso pendiente](assets/tablero.png)

Captura con datos inventados.

**Versión 0.54.0.** [MCP local y remoto](#mcp-local-y-remoto) · [Aprendizaje para agentes](#aprendizaje-para-agentes)

## Una fábrica de software

Desde una tarjeta podés leer la conversación, mandar mensajes, adjuntar capturas y responder
permisos. También podés lanzar sesiones, conectar sus informes, copiar archivos y manejar el
Chrome de otra PC. Cada PC sigue siendo dueña de sus procesos, sus permisos y sus recursos.

Corre en `127.0.0.1:7321`. Lee el historial de cada agente y escribe en su terminal.
Las terminales y las transcripciones siguen a cargo de los agentes.

## Factory: objetivos, olas y frentes

Factory es donde Lienzo ejecuta la coordinación sola. Se organiza como **Proyecto → Objetivo → Ola**: un objetivo
es lo que querés lograr y se entrega en olas cortas, cada una con uno o varios frentes en paralelo.

![Progreso de un objetivo en Factory: la cadena de olas con las cajas de release (violeta) y producción (ámbar) en su lugar, las primeras olas aceptadas y verificadas y las siguientes pendientes](assets/factory-avance.png)

- **Del texto a las olas.** Pegás el pedido; la IA lo corrige, lo enriquece y propone las olas. Le podés dar
  instrucciones («separalo en tres objetivos») e iterar la propuesta en un chat antes de aceptarla.
- **Con play, Factory trabaja.** Redacta el encargo de cada ola, lo reparte entre agentes (Claude Code, Kiro y
  otros), observa la entrega, la verifica con evidencia y, al aceptarla, commitea. Con «Release al final» publica la
  versión y registra el pasaje a producción.
- **Cuando algo falla.** «Reintentar» elige la acción segura (relanzar con un agente nuevo, reverificar o acreditar la
  entrega hecha por otro frente) y dice qué hizo. Una entrega cuenta aunque el frente haya recibido otro mensaje o ya
  esté en otra tarea, y cada resultado del cierre (commit, push, publicación y reinicio) le llega a la coordinadora
  como aviso, con el próximo paso si falló.
- **Factory sugiere, la coordinadora decide.** El reparto de una ola (cuántos frentes y quién espera a quién) es una
  sugerencia con su motivo, que la coordinadora puede cambiar. Cada encargo tiene un tipo de entrega: ejecución
  (con pruebas), documental o investigación, y un modo de investigación acepta resultados negativos con evidencia.
- **Si un frente se corta.** Cuando un frente se muere a mitad de turno, Factory concilia solo la tarea: acredita la
  entrega si la hubo y, si no, la relanza dentro del presupuesto y de los intentos que le quedan. Si no puede, la tarjeta
  dice «Frente muerto» y por qué.
- **Una lista que se lee tranquila.** «Corriendo» junta lo que está en ejecución en todos los proyectos, la barra de
  chips queda fija al desplazar, y «Congelar» detiene la actualización automática para que nada salte mientras leés
  o deslizás con el dedo. Con la pestaña oculta, Factory no consulta.
- **Estado en una base local.** Los objetivos y sus olas viven en una base SQLite local: cada cambio escribe sólo lo
  que cambió y las lecturas no esperan a quien escribe, así que «Estado del trabajo» contesta en menos de un segundo
  con el servidor ocupado.
- **Cierre sin esperas.** La ola se commitea apenas sus entregas quedan verificadas, por huellas y sin repetir
  pruebas; push y publicación salen al aceptarla. Lo rutinario (acusar informes ya commiteados, cerrar frentes libres)
  se resuelve solo.
- **Preparación optimista.** La ola siguiente se prepara y se despacha mientras la anterior verifica o espera su
  aceptación. Si la anterior se rechaza, lo que se apoyó en ella vuelve a corrección y su commit se revierte. Un frente
  que espera algo ajeno lo dice en su cierre y sigue solo cuando llega lo que esperaba, sin reintentos ni avisos.
- **Push con permiso del repo.** Si las instrucciones del repo reservan el push a una persona, ni el cierre de ola ni
  el release empujan, y el registro dice por qué.
- **Encargos y arranques livianos.** El encargo de cada frente va corto y orientado al resultado, el arranque de sesión
  pesa un tercio menos y el skill de Lienzo se recortó cerca de un tercio. Cada rol corre con su modelo: frentes en un
  modelo rápido y QA en uno más capaz.
- **Estados que dicen quién y desde cuándo.** Todo «Bloqueado» nombra quién lo destraba (vos, la coordinadora o
  Factory) y desde cuándo; una ola de un objetivo cerrado se ve cerrada con él.
- **Modo auto.** Con «Auto», una sesión supervisora gestionada por el servidor responde por vos lo rutinario de Factory
  dentro de límites escritos, y lo que de verdad es tuyo llega a la bandeja.
- **Nadie queda quieto con pendientes.** Si la supervisora o una coordinadora lleva más de 10 minutos quieta con algo
  pendiente, Lienzo la despierta. Si se le cortó la conexión con Lienzo, la reconecta sola, y si un aviso quedó
  escrito sin enviar en su consola, lo envía. Nunca contesta un permiso por nadie. Con el modo autónomo, Factory
  ejecuta sola, una vez, la salida recomendada de un bloqueo de rutina; si el bloqueo vuelve, le llega a la
  supervisora con su diagnóstico.
- **Decidís vos.** Aceptar cada ola y cerrar el objetivo son decisiones explícitas; las preguntas llegan a una sola
  bandeja.
- **Mantenimiento.** Una app propia no necesita cerrar un objetivo: siempre hay una ola abierta y cada comentario del
  celular, también por audio, entra como pedido. La ola se cierra, se prueba y se instala cuando vos lo confirmás.
- **Kanban.** Los pedidos de soporte viajan por columnas, de «Entrada» a «Hecho», en la web y en el celular. De un
  cliente se guarda sólo el título y un puntero al análisis.
- **Con tu OK y sin sorpresas.** Un borrador espera tu decisión antes de darse por hecho. Antes de lanzar se
  comprueban cuenta, memoria, disco, cuota, PC y herramientas; si algo falla, la tarjeta dice qué hacer. Se puede
  elegir la cuenta, incluida una de sólo lectura y preparación, y ante un límite de uso queda un traspaso.
- **Con herramientas MCP.** Los agentes pueden consultar el avance de Factory y leer informes. El [tipo de conexión](#mcp-local-y-remoto) determina qué acciones tienen disponibles.
- **Desde el celular.** La [app Android](#app-android) muestra cada objetivo con sus olas y sus acciones: responder
  decisiones, prender o apagar el release, aprobar un push y cerrar el objetivo, con la firma del teléfono emparejado.
  Un objetivo que prohíbe el push no lo ofrece.
- **Entregas hechas por fuera.** Si los commits ya existen, se declaran como entrega adelantada: Factory los verifica
  y acepta la ola sin lanzar otro frente.
- **Entrega sellada.** La verificación corre sobre el commit entregado, en una copia limpia del repo. Si la máquina
  no tiene disco o memoria, espera sin gastar intentos; si una prueba no puede correr ahí, lo dice en vez de rechazar.
- **Olas independientes.** Una ola sin dependencias pendientes arranca, se reintenta y se relanza sin esperar su
  turno. El plan nace con el objetivo, y cupo, mezcla de agentes y modo auto se fijan desde el alta.
- **Reinicio con guarda.** El servidor se reinicia cuando no hay trabajo a medias que cortar; mientras tanto el
  reinicio queda en cola.
- **Con el goal nativo de cada agente.** La coordinadora lleva como goal de su propio harness el objetivo y la ola
  vigentes, y Factory lo realinea al cambiar de ola. Sólo toca un goal que puso Factory y lo comprueba releyendo el
  agente: un goal que fijaste vos se conserva. Antes de fijarlo, frena si la cuenta está sin cuota, y al reanudar
  una sesión no lo duplica. Cada agente muestra qué puede hacer con su goal, sus comandos `/` y, si todavía no se
  puede administrar, por qué.

## MCP local y remoto

**En la PC**, Claude Code, Kiro y Codex pueden usar el servidor local `lienzo_mcp` por stdio.
Las herramientas pasan por las mismas validaciones que el tablero. Por ejemplo, una coordinadora
puede consultar las olas, lanzar frentes y pedir QA. Un frente puede entregar su informe con
`entregar_informe`. Las operaciones que requieren confirmación conservan ese requisito.

**Desde un agente remoto**, la entrada opcional `/mcp` usa HTTP con streaming y puede publicarse
por Tailscale Funnel. Requiere un token de acceso y una lista explícita de herramientas permitidas.
Sin esa lista, el agente no recibe herramientas. La conexión es independiente del tablero y de la app Android.

| Qué necesita saber el agente | Herramientas de consulta que se pueden habilitar |
|---|---|
| Qué objetivos hay y cuál es su alcance | `ver_objetivos`, `ver_objetivo` |
| En qué ola está el trabajo y cuánto avanzó | `ver_olas`, `ver_progreso`, `ver_tarjeta_ola` |
| Qué frentes están trabajando | `resumen_frentes`, `listar_frentes` |
| Qué se entregó y con qué evidencia | `listar_informes`, `leer_informe` |

La única escritura que se puede habilitar por esta vía es `enviar_mensaje`. El destino debe ser
`supervisora` y el mensaje queda identificado como remoto. El agente remoto no puede aprobar
decisiones, reiniciar el servidor ni dar órdenes directas a los frentes.

## La coordinación como metodología

Una ronda parte de un objetivo y lo divide en encargos verificables. La coordinadora sostiene
el contexto común y cada frente trabaja sobre su parte. El método se puede seguir desde los
propios agentes con el skill de Lienzo.

1. **Preparar.** Leer el estado del proyecto y los aprendizajes aplicables. Definir el resultado,
   el alcance y la evidencia que permitiría aceptarlo. Lienzo trabaja con
   [FDD](https://github.com/arielelevy/fdd), con documentación proporcional al trabajo.
2. **Repartir.** Escribir un encargo por frente: carpeta, insumos, archivos propios, restricciones
   y criterio de verificación. Los frentes de un mismo árbol no se pisan ni commitean por su cuenta.
3. **Coordinar.** Conectar cada frente con la coordinadora y el informe de vuelta. Las rondas
   largas usan avisos con acuse y turnos para recursos pesados. Los frentes no se contestan
   entre sí indefinidamente: la coordinadora decide el próximo paso.
4. **Verificar.** Leer el informe y contrastarlo contra el árbol: cambios reales, pruebas,
   revisión y pendientes. Que una sesión termine o diga «listo» no acredita el resultado.
5. **Dar veredicto.** Registrar qué se sostiene, qué se devuelve y qué sigue abierto, con evidencia
   y motivo. Integrar o cerrar requiere la decisión que corresponda; recibir un informe no la sustituye.

Rondas, encargos, informes y veredictos quedan vinculados en la memoria del proyecto. Así, la
ronda siguiente puede recuperar tanto una decisión como las razones y pruebas que la sostienen.

## El meta-harness

El harness de cada agente administra su conversación, herramientas y ejecución. Lienzo envuelve
esos harness con una capa común de coordinación. Claude Code, Codex, Kiro, Pi y coda conservan su identidad
y sus capacidades; la cobertura depende de la integración de cada uno.

| Capa de Lienzo | Qué aporta al trabajo |
|---|---|
| Lanzamiento y continuidad | Elegir agente y PC, titular, retomar sesiones y conservar conexiones cuando hay una sucesora identificada. |
| Hooks y permisos | Observar estados, llevar pedidos al tablero y devolver decisiones al agente. |
| Cuotas y recursos | Consultar margen de uso, memoria y disponibilidad antes de abrir más frentes o investigar en segundo plano. |
| Mejoras de agentes | Aplicar las integraciones habilitadas al lanzar y mostrar su disponibilidad, costo y límites. |
| Contexto y controles | Llevar aprendizajes vigentes a las sesiones y frenar patrones concretos de comandos cuando hay un control activo. |
| Capacidades por agente | Un mapa común de lo que cada harness permite en cada canal, separando lo documentado, lo observado y lo integrado. |

Al arrancar el servidor, Lienzo comprueba y aplica las actualizaciones de los harness instalados
(Claude Code, Codex, Pi, CODA y Kiro), usando sus comandos propios. Repite la comprobación cada
6 horas. Antes de iniciar o retomar una sesión, comprueba ese harness si venció el intervalo y
espera hasta 120 segundos. Un error queda en el log y como aviso del lanzamiento; la sesión puede
abrirse igual y la comprobación se reintenta tras 15 minutos. Las instalaciones de WSL se comprueban
al lanzar en esa distro y luego periódicamente. Las sesiones abiertas conservan su proceso original.

El detalle de mejoras, automatizaciones e
integraciones con límites queda en la referencia operativa.

## IA, Prolog y aprendizaje continuo

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/aprendizaje-continuo-dark.svg">
  <img align="right" width="50%" alt="Prensa vertical de filtros: crudo, cómo, qué y creencias; cabezal Prolog, llave humana de veredicto y hojas de contexto, checklist y controles para la siguiente ronda" src="assets/aprendizaje-continuo-light.svg">
</picture>

Los filtros separan lo registrado de lo interpretado. El cabezal Prolog representa el contraste
lógico; la llave aparte, el veredicto humano. Las hojas retiradas vuelven al contexto, checklist
y controles de la ronda siguiente. Las capas **1 → 2 → 3 → creencias** describen niveles de
lectura: no obligan a convertir cada captura por todos ellos.

| Nivel | Qué conserva y quién lo usa |
|---|---|
| **1 · Crudo** | Pedidos, respuestas y eventos capturados, con su procedencia. Permite volver a la fuente mientras se conserve; las transcripciones originales siguen en cada agente. |
| **2 · Cómo se hizo** | Actividad, tiempos, esperas y quién hizo qué. El investigador usa vistas acotadas y redactadas del proceso; no supone un registro exhaustivo de cada herramienta. |
| **3 · Qué se hizo** | Resultados, temas, decisiones, hallazgos y preguntas. Sirve para recuperar contexto y para consumidores externos, sin exponerles el crudo. |
| **4 · Creencias propuestas** | El investigador con IA propone cómo mejorar el trabajo, con fuentes, alcance, excepciones y límites. Una propuesta todavía no es una regla vigente. |

El resumidor trabaja en segundo plano sobre días cerrados de pedidos y
respuestas. Produce informes `resumen_nivel3`, conserva un cursor y declara los recortes de su
muestra. La depuración del crudo espera también ese cursor. El
investigador de creencias lee novedades de memoria, evidencias,
reviews, coordinación y pruebas; distingue mejoras propias del proyecto de mejoras del proceso
de trabajar con Lienzo. También puede proponer formalizaciones de creencias existentes.

**La IA propone; Prolog hace explícitas las consecuencias de hechos y reglas formalizadas.**
El ciclo lógico tiene tres trabajos:

- **Contraste:** detectar apoyos caídos, contradicciones y premisas que dejaron de sostenerse.
- **Contraejemplos:** poner a prueba una generalización contra casos y condiciones registrados.
  No encontrar uno en esa muestra no demuestra una ley universal.
- **Deducción:** encadenar reglas formalizadas habilitadas para obtener conclusiones nuevas,
  conservando la prueba y sus premisas. Una creencia escrita sólo en prosa no alcanza para ese encadenamiento.

El motor separado requiere SWI-Prolog y `motor-logico`. Lienzo verifica sus pruebas y contrasta
con cálculos Python independientes donde corresponde. Un fallo o falta de contraste se informa;
no se presenta como respaldo. Las creencias y derivaciones requieren veredicto humano con
evidencia para adquirir vigencia. Si cae una premisa, la conclusión queda sujeta a revisión.

Lo aprendido vuelve por tres caminos:

- **Contexto de sesión.** contexto_sesion.py proyecta principios de
  proceso y creencias vigentes del proyecto. Claude los recibe por `SessionStart`; los otros
  agentes que lanza Lienzo, por las instrucciones del lanzamiento.
- **Checklist del encargo.** La coordinadora consulta creencias aplicables y las incorpora al
  reparto. El checklist distingue lo sostenido, lo cuestionado y lo que no tiene contraste del motor.
- **Controles de comandos.** En Claude, `PreToolUse` de Bash aplica controles del catálogo
  activados por una creencia vigente. Hoy incluye frenar pruebas enviadas por pipe a comandos
  como `tail` o `tee` sin `pipefail`, porque podrían ocultar el código de salida de una falla.

### Aprendizaje para agentes

**Al recibir el encargo**, revisá las entradas de memoria junto con los criterios de aceptación.
Con Dory configurado, Factory busca antecedentes relacionados con la tarea e incluye hasta cinco
entradas con sus identificadores. Si el servicio falla, avisa cuando usa una copia guardada o
recurre a las creencias vigentes del proyecto.

**Durante el trabajo**, comprobá si el antecedente se aplica. Por ejemplo, si una prueba falla pero
el último comando de una tubería devuelve éxito, verificá el código de salida de la prueba antes
de informar el resultado.

**Al entregar el informe**, escribí una línea por aprendizaje. Estos ejemplos usan identificadores
ficticios. Reemplazalos por los que recibiste en el encargo y elegí el resultado que corresponda.

```text
APRENDIZAJES: ent_ejemplo1 sirvió
APRENDIZAJES: ent_ejemplo2 no aplicó
APRENDIZAJES: ent_ejemplo3 ya sabía
APRENDIZAJES: nuevo: En Bash, activar pipefail permitió detectar que la prueba fallaba aunque tee terminara bien.
```

Si no usaste antecedentes ni encontraste algo nuevo, omití esas líneas. Nunca incluyas secretos.

**Para la próxima ola**, Lienzo registra qué entradas resultaron útiles. Con Dory configurado,
guarda los hallazgos nuevos en la memoria del proyecto. Al aceptar la ola, Factory puede proponer
una página que reúna esos hallazgos y cite sus fuentes. La propuesta queda pendiente de revisión.

<br clear="all">

![Memoria → Aprendizaje: creencias propuestas, vigentes y refutadas, con acciones de veredicto; datos inventados de una huerta](assets/aprendizaje.png)

[Arquitectura, diseño y recorridos de los pedidos](https://arquitectura-lienzo.ariel-e-levy.chatgpt.site/)


## Documentación pública

### App Android

La app Android, en desarrollo, se empareja por QR y se conecta por Tailscale. Abre en la Bandeja y tiene
además Supervisora, Factory, Tablero y Kanban. Se actualiza desde la PC emparejada, con la confirmación de Android.

En la app Android, **KPIs de Lienzo** muestra los últimos siete días cerrados. Cada indicador combina el valor, la meta y la evolución diaria. Al lado se ve el tablero web a ancho de celular, con datos de ejemplo.

<p align="center">
  <img src="assets/app-kpis.png" width="293" alt="App Android en modo claro con los KPIs de productividad, costo, tokens y tiempo de reparación de los últimos siete días">
  <img src="assets/celular.png" width="300" alt="El tablero web a ancho de teléfono: tira de PCs, pestañas Trabajo, Te necesita y Muerta, y las tarjetas en una columna">
</p>

- **Factory.** Muestra los objetivos activos con su ola y su porcentaje, los frentes trabajando, lo que espera en la
  Bandeja, la RAM libre, el disco libre, las cuotas y el último informe de la supervisora. Cada objetivo despliega sus
  olas al tocarlo y abajo muestra el estado del release y sus acciones.
- **Acciones de Factory por objetivo.** Play, Pausa y Stop, responder decisiones, prender o apagar el release,
  aprobar el push de un commit verificado (sólo si el objetivo lo permite) y cerrar un objetivo listo para revisar.
  Cada acción va firmada por el teléfono emparejado y queda registrada. Los objetivos con Play van a «En curso».
- **Decisiones a la vista.** Toda decisión pendiente aparece en la Bandeja con sus botones, y la entrega que la
  espera la enlaza. Con el modo auto, lo rutinario se responde solo.
- **Reiniciar ya.** Reinicia el servidor aunque haya trabajo en curso, sólo con la firma del teléfono y un motivo;
  queda registrado qué se cortó.
- **Bandeja y chat.** La Bandeja permite elegir quién responde las decisiones. En el chat con la supervisora podés
  dictar, responder con cita y adjuntar fotos o videos. Mantené apretado un objetivo para iniciar una consulta con
  su referencia. El botón de arriba refresca la hoja que estás mirando.

Este repositorio contiene documentación y recursos visuales. Descargarlo no instala Lienzo. Para consultar por acceso a la aplicación o una demostración, contactá a [Ariel Levy](https://github.com/arielelevy).

- [Copiar archivos entre PCs](docs/copias-entre-pcs.md)

## Licencia

Software, documentación y recursos visuales propios: **licencia propietaria, todos los derechos
reservados**. Su publicación no autoriza el uso, la modificación ni la redistribución.
Consultá [LICENSE](LICENSE) para las condiciones y el contacto. Los componentes y materiales
de terceros conservan sus licencias.
