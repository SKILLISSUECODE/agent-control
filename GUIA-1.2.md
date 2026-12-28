# Agent Control 1.2.0 · Manual de instrucciones

Referencia de los conceptos, las funciones y los controles de la edición gratuita para Windows x64.

[English](./GUIDE-1.2.md) · [Manual PDF](https://github.com/SKILLISSUECODE/agent-control/releases/download/v1.2.0/Manual-Agent-Control-1.2-ES.pdf) · [Descarga oficial](https://github.com/SKILLISSUECODE/agent-control/releases/tag/v1.2.0)

## Índice

1. [Agente de IA](#ac-01)
2. [Agent Control y Codex](#ac-02)
3. [Instalación e inicio](#ac-03)
4. [Equipo y organización](#ac-04)
5. [Proyectos y notas](#ac-05)
6. [Contexto y tokens](#ac-06)
7. [Eventos y hooks](#ac-07)
8. [Monitor: lectura de registros](#ac-08)
9. [Reparto](#ac-09)
10. [Continuidad](#ac-10)
11. [Modelo y uso](#ac-11)
12. [Equipo y disco](#ac-12)
13. [Límite manual](#ac-13)
14. [Simulador](#ac-14)
15. [Ejecución y actividad](#ac-15)
16. [Ajustes de concurrencia](#ac-16)
17. [Modelos y ventana global](#ac-17)
18. [Datos y resolución de fallos](#ac-18)

<a id="ac-01"></a>

## 01. Agente de IA

Un agente de IA es un sistema que usa un modelo para decidir qué pasos seguir hasta cumplir un objetivo. Puede solicitar acciones, observar sus resultados y ajustar el siguiente paso.

**Objetivo → Decisión → Acción autorizada → Resultado**

### 01.1 Modelo de lenguaje

Es el componente que procesa las instrucciones y el contexto disponible. Genera texto o propone una acción. El modelo por sí solo no tiene acceso al equipo, a las cuentas ni a los archivos.

### 01.2 Entorno de ejecución

Es el programa que envía la entrada al modelo, interpreta la respuesta y comprueba los permisos. Solo ejecuta una acción si dispone de la herramienta necesaria y la operación está autorizada.

### 01.3 Herramientas

Son funciones que el entorno pone a disposición del agente. Devuelven datos, un resultado o un error. La capacidad de proponer una acción y el permiso para realizarla son cosas distintas.

### 01.4 Ciclo de trabajo

El entorno incorpora el resultado al contexto, la información que el modelo recibe en el siguiente paso. El agente puede continuar, corregir un fallo, pedir información o terminar. Una respuesta final no garantiza que una operación externa haya tenido éxito.

> **Diferencia esencial.** El modelo genera una respuesta. El agente usa esa respuesta para decidir si debe actuar, comprobar el resultado o terminar.


<a id="ac-02"></a>

## 02. Agent Control y Codex

Codex es el agente de programación de OpenAI. Su cliente permite iniciar sesiones. Agent Control es el panel local de SKILL ISSUE para preparar encargos, consultar registros y configurar el cliente. No es el agente ni el modelo.

**Petición → Agente principal → Subagentes → Integración**

### 02.1 Agente principal

Recibe la petición del usuario, conserva el objetivo y determina si necesita delegar. Integra los resultados y responde. Puede completar el encargo sin abrir subagentes.

### 02.2 Subagente y rama

Un subagente es un agente al que el principal delega una parte de la tarea. Su rama mantiene un contexto de trabajo propio. Recibe lo que el sistema le transfiere; no comparte automáticamente cada cambio del hilo principal.

### 02.3 Orquestación

Es la coordinación del trabajo: dividirlo, resolver dependencias, recoger resultados y comprobar la entrega. Es una función, no el nombre de otro modelo. La información vuelve mediante mensajes o resultados compartidos.

### 02.4 Perfil y sesión

Un perfil define una especialidad y sus instrucciones. Una sesión es una instancia de trabajo con su propio estado. Tener perfiles disponibles o configurar un límite de concurrencia no significa que estén trabajando.

> **Dos sistemas distintos.** Equipo ejecuta sesiones independientes de análisis de texto. Monitor lee registros de Codex; no dirige las ramas de un chat abierto.


<a id="ac-03"></a>

## 03. Instalación e inicio

La edición Free 1.2.0 funciona en Windows x64. Utiliza Microsoft Edge con un perfil independiente y un servidor local. Incluye Python, pero no el cliente de Codex, una cuenta ni créditos.

### 03.1 Descarga de Windows

En la publicación de GitHub, descarga Agent-Control-Windows-x64-v1.2.0.zip. Los archivos automáticos «Source code» no contienen el ejecutable. El enlace del pie abre la publicación oficial del proyecto.

### 03.2 Verificación del archivo

En PowerShell, usa Get-FileHash con el ZIP y el algoritmo SHA256. Compara los 64 caracteres del resultado con la línea del ZIP en SHA256SUMS.txt. Si difieren, no ejecutes el archivo. El ejecutable no lleva firma digital.

### 03.3 Extracción y apertura

Pulsa **Extraer todo** y elige una carpeta nueva. Lee LEEME.txt y Licencias. Conserva Agent Control.exe junto a _internal y Licencias. Abre el ejecutable con doble clic. El panel escucha en 127.0.0.1:8792.

### 03.4 Idioma y navegación

Selecciona **ES** o **EN** antes de escribir. El cambio recarga la ventana y puede descartar texto sin guardar. Las pestañas superiores cambian de sección. **Cómo funciona** abre la ayuda general.

### 03.5 Actualización

Cierra la versión anterior antes de abrir la nueva. La 1.2 utiliza las rutas y el puerto de la 1.1. La versión 1.0 conserva sus datos por separado: exporta las notas necesarias desde esa instalación.

> **Requisito de ejecución.** Para iniciar sesiones de Equipo, instala un cliente compatible de Codex, inicia sesión y comprueba la conexión y la cuota disponible.


<a id="ac-04"></a>

## 04. Equipo y organización

Equipo prepara el análisis del texto que aportas. Cada especialista trabaja en una sesión independiente de Codex. Organización representa funciones y relaciones de trabajo. Abrir el mapa no crea ni instala agentes.

### 04.1 Proyecto y encargo

**Proyecto** es una etiqueta opcional de hasta 120 caracteres, no una carpeta. **Objetivo y contexto** contiene el resultado solicitado, los datos y las restricciones. Este campo admite 8.000 caracteres, incluido el texto añadido.

### 04.2 Prompt y archivos

El prompt es la instrucción enviada al modelo. **Añadir texto** incorpora el contenido de un TXT, Markdown, CSV o JSON de hasta 32.000 bytes. **Ver prompt** permite revisar, copiar o descargar el texto sin ejecutarlo.

### 04.3 Especialistas y selección

Elige entre Estrategia, Web, Diseño, Ventas, Automatización, Comunidad, Calidad y Contenido. Las plantillas agrupan perfiles. **Sugerir** utiliza palabras clave del encargo sin consultar a la IA.

### 04.4 Guardar equipo y Mis equipos

**Guardar equipo** conserva perfiles, modelos y límites en el navegador local, no el texto del encargo. Asigna un nombre de hasta 60 caracteres. **Mis equipos** permite recuperar o eliminar selecciones guardadas.

### 04.5 Organización

El mapa agrupa nueve funciones en Desarrollo, Negocio y Auditoría. Selecciona una función para leer su responsabilidad. Los filtros resaltan relaciones sin modificar el equipo seleccionado.

> **Efecto de los controles.** Ver el prompt no envía el texto. **Revisar ejecución** abre una confirmación. Solo **Iniciar equipo** da comienzo a las sesiones.


<a id="ac-05"></a>

## 05. Proyectos y notas

Un proyecto es un conjunto local de entradas que se pueden seleccionar para preparar el contexto de otro encargo. Guardar una nota no la incorpora a los chats de Codex.

### 05.1 Crear, abrir y actualizar

En **Nuevo proyecto**, introduce un nombre único de hasta 120 caracteres y pulsa **Crear**. **Abrir proyecto** cambia la selección activa. **Actualizar** recarga los datos guardados y limpia la selección de entradas.

### 05.2 Tipos de entrada

**Conocimiento** conserva información de referencia. **Evidencia** identifica una comprobación o fuente. **Siguiente paso** indica trabajo pendiente. **Decisión** registra una propuesta que debe aprobarse antes de utilizarla.

### 05.3 Registro y aprobación

El texto admite 4.000 caracteres y la fuente opcional, 240. Pulsa **Guardar entrada** o, para una decisión, **Guardar propuesta**. Usa **Aprobar decisión** y después **Confirmar aprobación** para habilitarla en la selección.

### 05.4 Preparar contexto

Marca solo las entradas vigentes y pulsa **Preparar contexto**. Revisa el texto generado. **Copiar** lo lleva al portapapeles. **Descargar .md** crea un archivo Markdown. **Añadir al encargo** lo pasa a Equipo sin iniciar sesiones.

### 05.5 Archivo y recuperación

**Archivar** retira una entrada del conjunto activo sin eliminarla. Abre **Archivadas** y utiliza **Recuperar** para volver a usarla. El límite de 250 entradas por proyecto incluye las archivadas.

> **Alcance de la exportación.** El archivo Markdown contiene el texto seleccionado. No es una copia de la base de datos ni restaura los proyectos de otra instalación.


<a id="ac-06"></a>

## 06. Contexto y tokens

El contexto es la información que recibe el modelo para generar una respuesta. La ventana de contexto limita cuántos tokens pueden ocupar la entrada y la respuesta en conjunto. El cliente puede reservar parte de la capacidad para generar la salida.

### 06.1 Token

Unidad de texto o datos que procesa el modelo. Puede representar una palabra, parte de ella o un signo. La longitud en caracteres no permite calcular de forma exacta el número de tokens.

### 06.2 Entrada, caché y salida

La entrada reúne lo enviado en una solicitud. La caché señala la parte de esa entrada que se reutilizó. Ya está incluida en la entrada total. La salida representa los tokens generados en respuesta a esa solicitud.

### 06.3 Abrir JSONL

La pestaña **Contexto** lee un archivo local con un registro JSON por línea. Pulsa **Abrir JSONL** y selecciona el archivo. El lector analiza hasta los últimos 16 MiB. La selección de esta pestaña es independiente de Monitor.

### 06.4 Última entrada y margen

Compara la última entrada registrada con la ventana indicada en el archivo. El porcentaje utiliza esa ventana como referencia. El margen es una diferencia teórica; no es la cuota restante de la cuenta.

### 06.5 Historial y compactaciones

La compactación reduce el contexto para continuar. El lector conserva hasta 64 entradas y 100 marcas de compactación. La gráfica dibuja hasta 12 entradas. Selecciona una marca para comparar las mediciones de ambos lados.

> **Ventanas independientes.** Una rama puede compactar su contexto en un momento distinto al del agente principal. Sus capacidades no se suman en una única ventana.


<a id="ac-07"></a>

## 07. Eventos y hooks

Un evento es una señal registrada en una fase del trabajo. Un hook es una acción configurada para responder a un evento. Agent Control compara declaraciones y señales; no instala ni ejecuta los hooks.

### 07.1 Revisar hooks.json

En **Contexto**, abre primero el JSONL. Después pulsa **Revisar hooks.json** y elige el archivo de configuración, de hasta 512 KiB. Al sustituir el registro hay que volver a elegir la configuración.

### 07.2 Declarado, registros y última señal

**Declarado** indica que se encontró una definición en el archivo elegido. **Registros** cuenta las señales reconocidas. **Última señal** indica la hora disponible más reciente. Un guion indica que falta información.

### 07.3 Sesión y petición

**SessionStart** marca un inicio de sesión o una reanudación compatible. **UserPromptSubmit** corresponde al envío de una instrucción. **Stop** señala el cierre de una respuesta y **Interrupt** una interrupción.

### 07.4 Modelo y herramientas

**PreModelRequest** y **PostModelRequest** corresponden a los momentos anterior y posterior a una petición al modelo. **PreToolUse** y **PostToolUse** corresponden al uso de una herramienta.

### 07.5 Ramas y compactación

**SubagentStart** y **SubagentStop** identifican el inicio y la señal de cierre de una rama. **PreCompact** y **PostCompact** delimitan el proceso de compactación cuando ambas señales están disponibles.

> **Declaración y ejecución.** Una declaración no acredita permiso ni ejecución. Una señal posterior tampoco certifica que el resultado sea correcto.


<a id="ac-08"></a>

## 08. Monitor: lectura de registros

Monitor reúne seis vistas. Reparto, Continuidad y Modelo y uso comparten los registros elegidos. Equipo y disco muestra el uso de recursos de Windows, Límite manual consulta el perfil y Simulador calcula una planificación independiente.

### 08.1 Abrir registros

Selecciona un JSONL principal y hasta 64 registros secundarios en la misma operación. Busca los archivos en %USERPROFILE%\.codex\sessions o en la carpeta sessions de CODEX_HOME. Están organizados por fecha.

### 08.2 Identificación de la sesión

La cabecera session_meta identifica el hilo. El lector comprueba la relación con el turno principal. Al seleccionar archivos, incluye los registros de las ramas intermedias. Los registros sin relación verificable no se atribuyen al grupo.

### 08.3 Lectura parcial

Reparto y Modelo y uso examinan hasta 16 MiB y 12.000 líneas finales del principal; por rama, 512 KiB y 4.096 líneas. Solo procesan registros de hasta 256 KiB por línea. Una señal puede quedar fuera de la lectura.

### 08.4 Monitorizar archivo y detener

Si el navegador lo admite, elige un registro principal para releerlo cada 15 segundos con la vista visible. Cambiar de vista detiene el seguimiento. **Detener monitor** conserva la última lectura sin interrumpir Codex.

### 08.5 Limpiar y modo grabación

**Limpiar** o salir de Monitor retira los datos del registro de la pestaña, no del disco. **Modo grabación** oculta ciertos campos de Monitor. No graba vídeo ni protege otras ventanas o el selector de archivos.

> **Guía de esta vista.** Este botón abre las instrucciones de la vista seleccionada. No cambia la configuración ni inicia sesiones de IA.


<a id="ac-09"></a>

## 09. Reparto

Una rama representa el trabajo delegado a un subagente. Reparto reconstruye la actividad observada a partir de las señales del último turno identificable en los registros seleccionados.

### 09.1 Principal y ramas observadas

La fila principal identifica al agente que coordina. Cada fila secundaria corresponde a la última tarea identificada de esa rama. El total de ramas cuenta las que aparecen en la lectura, no las que funcionan al mismo tiempo.

### 09.2 En curso y en espera

**En curso** indica una señal reciente de trabajo. **En espera** indica una espera registrada. Ambos estados requieren una señal de los últimos 120 segundos al leer el archivo. No demuestran uso continuo del modelo.

### 09.3 Finalizada, interrumpida y sin confirmar

**Finalizada** indica que se registró un cierre. **Interrumpida** identifica una cancelación o un fallo registrado. **Sin confirmar** significa que no hay datos recientes o suficientes para determinar el estado.

### 09.4 Línea temporal e inspector

Selecciona una fila para consultar quién delegó, el inicio, la última señal y el fin registrado. El inspector identifica la rama de la que se espera un resultado solo si consta una referencia explícita y válida.

### 09.5 Pico simultáneo y límite de referencia

El pico es el mayor número de tareas secundarias que se solaparon en el tramo observado. El límite es un ajuste de capacidad. El pico puede corresponder a una configuración anterior.

> **Interpretación.** El pico no incluye al principal ni acredita inferencias simultáneas. La actividad de las sesiones lanzadas desde Equipo se consulta en Actividad.


<a id="ac-10"></a>

## 10. Continuidad

La compactación reduce el contexto que el sistema necesita conservar para seguir trabajando. Puede mantener un resumen y parte de la información reciente. No equivale a borrar el chat ni a comenzar una tarea distinta.

**Entrada previa → Compactación → Nueva entrada → Continuación**

### 10.1 Selector de transición

Elige una marca del registro principal. El lector necesita una señal explícita de compactación. Una reducción de tokens sin esa señal no se considera por sí sola una transición.

### 10.2 Antes y después

**Antes** corresponde a la última entrada registrada antes de la marca. **Después** corresponde a la primera lectura posterior diferenciada. Las barras tienen como referencia la mayor de las entradas disponibles.

### 10.3 Estimación y variación

La estimación es un valor intermedio, no la entrada posterior medida. La variación se obtiene restando la entrada anterior de la posterior. Si falta una de ellas, no se calcula la diferencia.

### 10.4 Pérdida de contexto

Se produce cuando información necesaria deja de estar disponible o se usa de forma incorrecta al continuar. Para verificarla, contrasta la instrucción vigente, las correcciones y el estado del trabajo con el resultado obtenido.

> **Límite de la medición.** La diferencia de tokens no cuantifica la pérdida de significado, el tamaño del resumen ni el ahorro facturado.


<a id="ac-11"></a>

## 11. Modelo y uso

Esta vista separa la configuración local de los datos que aparecen en el registro. Las indicaciones del perfil, del hilo y de una solicitud pueden corresponder a momentos distintos.

### 11.1 Perfil guardado

Muestra el modelo, la ventana, el esfuerzo y la velocidad disponibles en la configuración local. El esfuerzo es el nivel de razonamiento solicitado. La velocidad es una opción de servicio distinta.

### 11.2 Hilo y turno

El hilo es la conversación. El turno es el trabajo correspondiente a una petición. Compara los ajustes del hilo con el último contexto de turno. Una diferencia de esfuerzo no demuestra un cambio de modelo.

### 11.3 Solicitud y servidor

La solicitud muestra el identificador de modelo registrado por el cliente. El lector de la edición Free no certifica el modelo ejecutado por el servidor ni puede descartar una redirección. La rapidez de la respuesta no identifica el modelo.

### 11.4 Tokens de la solicitud

Consulta la entrada total, la parte en caché y la salida. La suma de entrada y salida no requiere volver a añadir la caché. Si solo existe un contador del hilo, puede repetir una solicitud anterior.

### 11.5 Tiempo y capacidad

La latencia se refiere a una solicitud. La duración del turno abarca el conjunto del trabajo registrado. El tiempo hasta el primer token mide la espera inicial. La ventana observada es capacidad, no consumo acumulado.

> **Cuota y facturación.** La edición Free no confirma el saldo de la cuenta ni el importe facturado. Un dato no disponible no significa que se agotó la cuota.


<a id="ac-12"></a>

## 12. Equipo y disco

Esta vista toma mediciones reales de Windows. Los datos corresponden al equipo completo, no a un agente, una conversación o un proceso determinado.

### 12.1 Espacio libre y gráfica

Selecciona una unidad fija. La gráfica muestra sus lecturas de espacio disponible y los extremos del intervalo. Cada punto representa una medición. La separación entre puntos no expresa tiempo transcurrido.

### 12.2 CPU, RAM y paginación

CPU indica la utilización media del procesador entre dos lecturas. RAM disponible es la memoria física que Windows puede asignar. La paginación distingue el espacio en uso del espacio reservado en disco para este fin.

### 12.3 Comparar una tanda

Pulsa **Marcar inicio**. Espera al menos dos segundos y pulsa **Actualizar**. Tras la segunda lectura, pulsa **Marcar fin**. Los botones de inicio y fin fijan la última muestra disponible; no fuerzan una nueva medición.

### 12.4 Intervalo e historial

**Inicio** y **Fin** permiten seleccionar dos muestras. **Últimas dos** recupera el par más reciente. **Cada 15 s** activa o detiene el muestreo con la vista visible. El servidor conserva hasta 48 lecturas en memoria.

### 12.5 Tamaño por origen

El tamaño lógico es la longitud del archivo. El tamaño asignado es el espacio reservado en el disco. El panel consulta metadatos de sus datos locales, índices de Codex y archivos de la interfaz, sin recorrer subcarpetas.

> **Alcance.** Se revisan hasta 96 entradas y 32 archivos directos por origen. Una variación no identifica a su responsable. El panel no borra archivos.


<a id="ac-13"></a>

## 13. Límite manual

La concurrencia es el número de tareas que pueden estar en curso al mismo tiempo. El límite de subagentes establece un máximo por conversación. El agente principal se cuenta aparte.

### 13.1 Guardado y objetivo base

**Guardado** es el límite escrito en la configuración. **Automático** deja la elección al cliente. El objetivo base de Agent Control es de cuatro subagentes. Un guion indica que no se pudo obtener una lectura numérica.

### 13.2 Ventana global

Indica la capacidad de contexto configurada con carácter general. El número de subagentes no aumenta la ventana del principal. El límite no obliga al agente a ocupar todas las plazas disponibles.

### 13.3 Verificar en Codex

Solicita una lectura nueva de los ajustes del cliente local y compárala con el valor guardado. La verificación no inicia una conversación y no demuestra qué límite conserva un hilo que ya estaba abierto.

### 13.4 Revisar vuelta a 4

Cuando el límite es distinto de cuatro y se puede editar, resuelve los borradores pendientes. Pulsa **Revisar vuelta a 4**. Comprueba la diferencia y confirma con **Guardar solo el límite** para aplicarla a tu perfil de Windows.

### 13.5 Otros límites y reversión

**Abrir Ajustes** permite elegir otra capacidad o deshacer el último guardado compatible. Los botones de simulación no escriben en la configuración. El restablecimiento de la cuota no modifica el límite.

> **Efecto de guardar.** La vuelta a cuatro no cambia el modelo, los hooks, el contexto ni Equipo. No cancela tareas. Revisa las entregas pendientes antes de guardar.


<a id="ac-14"></a>

## 14. Simulador

El simulador calcula el reparto de tareas con duraciones y dependencias predefinidas. Funciona de forma local. No inicia sesiones, no consume cuota y no mide la velocidad real de Codex.

### 14.1 Tipo de trabajo y techo simulado

**Tipo de trabajo** selecciona el conjunto de tareas. **Techo simulado** limita las plazas del cálculo. El selector ofrece números pares de 2 a 64, con accesos directos a 4, 8 y 16. No modifica el límite guardado.

### 14.2 Minuto del trabajo

Desplaza el control de tiempo para consultar el estado de cada tarea. **Inicio** muestra el principio del plan. **Ir al pico** sitúa el cursor en el primer máximo de actividad. **Fin** muestra el cierre del plan.

### 14.3 Estados de las tareas

**En curso** significa que la tarea ocupa una plaza. **En cola** significa que está lista, pero no hay una plaza libre. Una dependencia pendiente impide empezar aunque haya plazas. **Terminada** indica que concluyó su duración asignada.

### 14.4 Inspector de tarea

Selecciona una fila para consultar el responsable, los requisitos previos, el intervalo de ejecución, el criterio de aceptación y la evidencia prevista. El criterio define la condición que debe cumplir el resultado.

### 14.5 Tiempo total y pico

El tiempo total comprende desde el inicio hasta la última entrega. No se suman los intervalos solapados. El pico representa el mayor número de tareas simultáneas del plan. La tabla compara ambos valores entre límites.

> **Interpretación.** El cálculo no incorpora la latencia real, la saturación de herramientas ni el coste de coordinar sesiones. No recomienda un ajuste automático.


<a id="ac-15"></a>

## 15. Ejecución y actividad

Una ejecución de Equipo es una tanda de sesiones de Codex dedicadas al análisis del texto proporcionado. Actividad muestra el estado y los resultados de la última tanda de este servidor.

### 15.1 Sesiones en paralelo

En **Equipo** elige de una a ocho sesiones simultáneas. El máximo efectivo no puede superar el número de especialistas seleccionados. Al quedar libre una plaza, puede iniciarse otra sesión pendiente.

### 15.2 Modelos y presupuesto

Selecciona el modelo por función o deja la asignación automática. **Máximo de sesiones** admite de una a nueve en total. Si el plan supera ese máximo, el panel bloquea tanto la vista del prompt como la ejecución.

### 15.3 Revisión cruzada y umbral de tokens

La revisión añade una sesión final si están disponibles todos los informes. Con un umbral definido, alcanzar el límite o carecer de datos de consumo puede impedir nuevos lanzamientos. Las sesiones iniciadas pueden superar el umbral.

### 15.4 Revisar ejecución e iniciar equipo

Revisa el presupuesto antes de abrir la confirmación. Comprueba el texto, las funciones y las sesiones previstas. **Iniciar equipo** envía a Codex el nombre del proyecto y el texto del encargo. La revisión recibe también los informes. La confirmación es de un uso y caduca a los cinco minutos.

### 15.5 Detener y descargar informe

En **Actividad**, selecciona **Detener** y confirma con **Detener ahora** para interrumpir la tanda. **Descargar informe** guarda el texto disponible en Markdown, aunque sea parcial. Expórtalo antes de cerrar o iniciar otra ejecución.

> **Consumo de la cuenta.** Interrumpir la ejecución no recupera la cuota consumida. Si pierdes la conexión, comprueba Actividad antes de confirmar otro envío.


<a id="ac-16"></a>

## 16. Ajustes de concurrencia

La pestaña Ajustes permite preparar, revisar y guardar cambios en la configuración de Codex de tu cuenta de Windows. El borrador del panel, el archivo guardado y la configuración de un chat abierto pueden diferir.

### 16.1 Configuración global

Consulta el modelo guardado, el límite de subagentes, el contexto configurado y la capacidad utilizable estimada. **Volver a leer** consulta de nuevo el disco. Revisa los cambios pendientes antes de sustituir el borrador.

### 16.2 Boost manual

**Base** propone 4 plazas, **Boost +2** propone 6 y **Boost +4** propone 8. La lista ofrece números pares de 2 a 64. El campo manual acepta otros enteros positivos. Déjalo vacío para usar **Auto**. El cliente puede admitir menos plazas.

### 16.3 Concurrencia y contexto

Diario, Proyecto y Auditoría proponen una pareja de límite y ventana. **Mis ajustes** guarda una combinación con un nombre de hasta 50 caracteres. Elegir un atajo prepara un borrador, sin aplicarlo.

### 16.4 Previsualizar y guardar

Pulsa **Previsualizar cambios** o Ctrl+S y revisa todas las diferencias. **Guardar en Codex** aplica el borrador. Si la revisión ha caducado o ha cambiado el archivo, vuelve a leerlo y genera una vista previa nueva.

### 16.5 Descartar y deshacer

**Descartar** abandona el borrador. Para revertir el último guardado compatible, elimina los cambios pendientes, pulsa **Deshacer guardado** y confirma **Restaurar ajustes**. Se cancela la reversión si el estado ya no coincide.

> **Ámbito del cambio.** Guardar puede afectar a otros proyectos. El límite por conversación no sustituye al presupuesto de sesiones de Equipo.


<a id="ac-17"></a>

## 17. Modelos y ventana global

El catálogo es la lista de modelos conocida por el cliente de Codex. El panel permite consultar sus límites y preparar ajustes locales. La disponibilidad del servicio sigue dependiendo de la cuenta.

### 17.1 Modelos y nombre visible

Usa el buscador o Ctrl+F dentro de Ajustes. **Mostrar modelos ocultos** amplía la lista. Seleccionar un modelo muestra su identificador y sus propiedades; no lo activa en el chat. El nombre visible es una etiqueta.

### 17.2 Ventana de contexto

La ventana se expresa en tokens. El sufijo K indica miles. El valor máximo procede del catálogo. La capacidad utilizable se estima solo cuando el catálogo comunica un porcentaje válido. El margen reservado puede variar.

### 17.3 Contexto para todos los modelos

Un valor global debe ser compatible con los modelos incluidos, también los ocultos. Mientras esté activo, no se puede ajustar una ventana individual. Para editarla, retira primero el límite global y revisa la diferencia.

### 17.4 Sincronizar caché

Compara el catálogo personalizado con los datos recientes del cliente. Puede añadir o retirar modelos y reducir ventanas que excedan los máximos actuales. Revisa la vista previa antes de confirmar.

### 17.5 Restablecer modelo y restaurar catálogo

**Restablecer modelo** recupera en el borrador los valores del modelo seleccionado. **Restaurar catálogo** propone volver al catálogo automático. Ninguna de estas acciones equivale a deshacer el último guardado.

> **Capacidad y permisos.** Cambiar la ventana no concede acceso a otros modelos ni aumenta la cuota. El panel conserva el umbral de compactación configurado.


<a id="ac-18"></a>

## 18. Datos y resolución de fallos

La aplicación guarda los proyectos y preferencias locales por separado de la configuración de Codex. Los registros elegidos en Contexto y Monitor no se incorporan al encargo de Equipo.

### 18.1 Proyectos y preferencias

Las notas se guardan sin cifrado propio en %LOCALAPPDATA%\SkillIssueAgentControl\Free\projects.sqlite3. El perfil de la ventana está en la subcarpeta Window. El idioma, los equipos y los atajos dependen de ese perfil local.

### 18.2 Configuración y reversión

La carpeta predeterminada es %USERPROFILE%\.codex. El archivo config.toml contiene los ajustes y agent-control-free conserva datos de reversión. Si se ha definido CODEX_HOME, el panel utiliza esa ubicación.

### 18.3 La ventana no se abre

Comprueba que se haya extraído la carpeta completa, que Microsoft Edge esté instalado y que el puerto local 8792 no esté ocupado por otra instancia. No mezcles archivos de distintas versiones.

### 18.4 No hay lecturas o no se actualizan

Verifica que se haya seleccionado el registro correcto y que el archivo siga disponible. Una lectura puntual no se actualiza sola. La ausencia de una marca en el tramo leído no significa que el evento no ocurriera.

### 18.5 No se inicia la ejecución

Comprueba que codex.exe esté disponible, que la sesión esté iniciada y que haya conexión y cuota. Revisa el máximo de sesiones y vuelve a abrir el panel si acabas de instalar el cliente. **Ver prompt** no requiere ejecutar el equipo.

> **Protección de datos.** No compartas registros, claves ni archivos de configuración en incidencias. Indica la versión, el apartado y el fallo observado.
