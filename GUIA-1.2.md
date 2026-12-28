# SKILL ISSUE · Agent Control 1.2.0

Guía de la edición gratuita para Windows x64 · [English guide](./GUIDE-1.2.md) · [Descarga oficial en GitHub](https://github.com/SKILLISSUECODE/agent-control/releases/tag/v1.2.0)

**¿Cuándo compensa repartir una tarea entre más agentes?** Puedes probarlo en **Monitor → Simulador** sin cuenta, sin gastar cuota y sin abrir ninguna conversación privada. Si prefieres empezar con una tarea propia, ve a **Equipo**: puedes revisar y descargar las instrucciones antes de decidir si las envías a Codex.

Esta aplicación independiente de SKILL ISSUE no es un producto oficial de OpenAI. La descarga incluye el panel gratuito para Codex, no el cliente de Codex, una cuenta, modelos, créditos, otros paneles ni el curso de pago. No necesitas solicitar acceso a una comunidad para usar los ejemplos.

## 1. Descargar, verificar y abrir

1. En la publicación **v1.2.0**, descarga `Agent-Control-Windows-x64-v1.2.0.zip`. Los archivos *Source code* de GitHub no contienen la aplicación de Windows.
2. Localiza en `SHA256SUMS.txt` la línea de ese ZIP. Abre PowerShell en la carpeta de descarga y ejecuta:

   ```powershell
   (Get-FileHash -LiteralPath '.\Agent-Control-Windows-x64-v1.2.0.zip' -Algorithm SHA256).Hash
   ```

3. Compara los 64 caracteres de la huella, sin distinguir mayúsculas de minúsculas. Si no coincide, **no ejecutes el archivo**. La coincidencia sirve para comparar archivos, no garantiza por sí sola la identidad del editor. El ejecutable no lleva firma digital. Mantén activas las protecciones de Windows.
4. Usa **Extraer todo** en una carpeta nueva. No abras la aplicación dentro del ZIP. Lee `LEEME.txt` y los términos de `Licencias`, incluidas las condiciones adicionales de Microsoft en `Python-3.14.8.txt`. Si no aceptas esas condiciones, no uses el paquete.
5. Abre `Agent Control.exe` con `_internal` y `Licencias` a su lado. No necesitas instalar Python. El panel utiliza Microsoft Edge con un perfil propio y escucha por defecto en `127.0.0.1:8792`.
6. Elige **ES** o **EN** en la cabecera antes de escribir. Al cambiar de idioma se recarga el panel y puedes perder textos sin guardar.

**Si actualizas desde la 1.1**, descarga primero el informe de Actividad, exporta las notas importantes y cierra esa versión. La 1.2 conserva las rutas de proyectos, perfil y deshacer, y el mismo puerto. No copies la carpeta `_internal` antigua sobre la nueva.

**Si vienes de la 1.0**, conserva esa copia para consultar tus datos. En **Proyectos**, selecciona las notas y usa **Preparar contexto → Descargar .md**. La edición gratuita 1.2 no importa automáticamente las notas ni los equipos de la 1.0. El Markdown conserva el texto, no restaura la base de datos. Para deshacer cambios de la 1.0, utiliza aquella versión. Ambas pueden modificar la misma configuración de Codex.

## 2. Primera práctica: comparar dos repartos

1. Abre **Monitor → Reparto → Probar ejemplo**. El ejemplo ficticio tiene cinco ramas, pero el pico simultáneo es de cuatro. Pasa a **Continuidad** y compara las barras: 106.000 tokens de entrada antes de la compactación y 28.400 después. Ningún agente se ha iniciado.
2. En **Simulador**, elige **Entregar una aplicación**. Prueba los botones **4**, **8** y **16**. Pulsa **Ir al pico** y selecciona una tarea para averiguar de qué otras depende.
3. Cambia a **16 revisiones independientes** y repite. El selector ofrece **32 límites pares, de 2 a 64**. Compara el tiempo total y el pico de tareas simultáneas:

| Plazas simuladas | Entregar una aplicación | 16 revisiones independientes |
| --- | --- | --- |
| 4 | 30 min · pico 4 | 33 min · pico 4 |
| 8 | 28 min · pico 7 | 19 min · pico 8 |
| 16 | 28 min · pico 7 | 10 min · pico 16 |
| 64 | 28 min · pico 7 | 10 min · pico 16 |

**Qué comprobar:** en la aplicación, pasar de 8 a 16 no acorta el trabajo. Una tarea que espera el resultado de otra no puede empezar por mucho espacio que quede. Las revisiones sí pueden empezar juntas, pero con 16 ya caben todas. Los minutos son ficticios: no predicen el rendimiento de tu PC, el coste ni la calidad de Codex.

Puedes terminar aquí. Vuelve a **Reparto → Limpiar** para retirar la muestra. Simular un límite no lo guarda en Codex.

## 3. Monitor: elegir la vista y leer tus registros

En cada una de las seis vistas, **Guía de esta vista** abre tres pasos específicos en el idioma seleccionado. Puedes consultarlos antes de elegir un archivo. El ejemplo y el simulador no abren registros personales.

| Vista | Qué puedes comprobar |
| --- | --- |
| **Reparto** | Qué ramas de trabajo aparecen en la muestra y qué señales hay sobre su estado. Si falta el final de una rama, no des por hecho que sigue activa. |
| **Continuidad** | Cómo varió la entrada alrededor de una marca de compactación. Compara las barras de antes y después; la estimación, si existe, es una referencia aparte. |
| **Modelo y uso** | El modelo y los tokens de entrada, salida y caché que consten en el registro. La caché forma parte de la entrada: no la sumes dos veces. Una lectura incompleta no es un saldo de cuenta. |
| **Equipo y disco** | Mediciones locales de Windows que solicites en tu PC. Reflejan el uso del sistema, no el consumo atribuible a cada agente. No se envían a Codex. |
| **Límite manual** | El límite configurado para los subagentes de un chat, no cuántos están trabajando. Volver a 4 requiere revisar y confirmar un cambio real. Para otro valor usa **Ajustes**. |
| **Simulador** | Cómo influyen las dependencias y las plazas disponibles en dos casos ficticios, independientemente de los registros que abras. |

### Leer una vez o seguir un archivo

1. En el Explorador de archivos, abre `%USERPROFILE%\.codex\sessions`. Si definiste `CODEX_HOME`, busca `sessions` dentro de esa carpeta. Entra en el año, mes y día de la conversación. Usa archivos `.jsonl` sin comprimir.
2. En **Monitor → Reparto → Abrir registros**, selecciona un único registro principal con cabecera `session_meta` y, si quieres incluir subagentes, hasta 64 registros hijos en la misma selección. El lector comprueba las cabeceras y la relación de cada rama con el turno del principal. No basta con compartir fecha o carpeta. Si una rama depende de otra, incluye también la intermedia. Evita copias duplicadas.
3. Cambia entre **Reparto**, **Continuidad** y **Modelo y uso** para contrastar la misma muestra. Además de comprobar la cabecera, el lector analiza como máximo los últimos **16 MiB del principal** y **512 KiB por hijo**. Un evento antiguo puede quedar fuera. Si no se puede comprobar la relación de un hijo, su actividad no se suma al grupo.
4. Para seguir un único archivo principal, usa **Monitorizar archivo** si aparece. Elige el archivo y deja visible una de esas tres vistas. Se vuelve a leer cada **15 segundos**. Al pasar a otra vista del Monitor se detiene el seguimiento. Si la opción no está disponible, vuelve a abrir el registro para actualizarlo.
5. **Detener monitor** conserva la última lectura. **Limpiar** o salir de Monitor retira la muestra del registro sin borrar el original. Detener la lectura no detiene la conversación. Monitor no permite dirigir, iniciar ni cancelar chats.

Para compartir pantalla, utiliza de preferencia el ejemplo ficticio. **Modo grabación** reduce la información visible en Monitor; no graba un vídeo ni protege otras pestañas, ventanas o el selector de archivos. Revisa lo que se ve antes de compartir.

### Interpretar los resultados

- **Reparto:** el pico cuenta tareas que coincidieron en el tiempo. Cuatro ramas terminadas una detrás de otra no equivalen a cuatro simultáneas. Selecciona una rama para consultar su última señal. Una espera no demuestra que esa rama haya fallado.
- **Modelo y uso:** distingue el perfil guardado, los ajustes del hilo, la solicitud del cliente y lo que declara el servidor. Si el servidor no identifica el modelo, déjalo sin confirmar. Ni el perfil elegido ni la rapidez de la respuesta lo demuestran. En la última solicitud ficticia, los 31.220 tokens en caché ya están incluidos en los 45.330 de entrada. La salida es de 356 tokens.
- **Equipo y disco:** con la primera lectura en pantalla, pulsa **Marcar inicio**, espera al menos 2 segundos, pulsa **Actualizar** y luego **Marcar fin**. La media de CPU requiere dos muestras. Puedes contrastar la RAM disponible y el espacio libre. **Cada 15 s** activa o desactiva el muestreo mientras esta vista esté visible. El panel conserva hasta 48 muestras en memoria mientras se ejecuta. Son datos del PC real, incluso si antes has probado un registro ficticio.

## 4. Contexto: comprobar una compactación concreta

Cuando Codex resume parte del historial para continuar, puede quedar una marca de compactación en el registro. **Contexto** permite examinar un solo archivo con más detalle. Su selección es independiente de Monitor.

1. Pulsa **Probar ejemplo** o **Abrir JSONL**. En **Última entrada**, compara la entrada de una petición con la ventana indicada por el registro. En el ejemplo, 68.400 de 120.000 tokens son el **57 %**. El margen teórico no es cuota disponible.
2. En **Compactaciones**, elige una marca. El ejemplo muestra **106.000 antes**, **32.000 de estimación** y **28.400 después**. La variación es 28.400 − 106.000 = **−77.600 tokens**. Se compara la última entrada anterior con la primera medición distinta posterior, no con la estimación.
3. Si falta una cifra, un guion no significa cero. Una bajada sin marca explícita no demuestra una compactación, y la variación no mide información perdida ni ahorro real. Para comprobar si se conservó una decisión, busca su efecto en el resultado.

También aquí se leen hasta los últimos **16 MiB**. Si está disponible, **Monitorizar archivo** comprueba cambios cada 15 segundos con la vista visible. **Detener monitor** conserva la última lectura; **Limpiar** o salir de Contexto la retira.

**Eventos de Codex** es opcional. Con el registro abierto, pulsa **Revisar hooks.json** y elige tu archivo de hasta **512 KiB** para comparar 12 tipos de evento. «Declarado» indica una entrada en el archivo, no un permiso. Una señal en el registro tampoco demuestra que la acción terminara bien. El inspector no instala, autoriza ni ejecuta esos hooks.

## 5. Equipo: explicar qué quieres sin enviar nada

Abre **Equipo → Usar ejemplo**. El caso ficticio de Estudio Contraluz selecciona Ventas, Contenido y Calidad. Pulsa **Ver prompt → Descargar TXT** y abre el texto. Comprueba que distingue diez plazas en total de las plazas que siguen libres. No necesitas una cuenta para preparar, copiar o descargar el prompt.

Para un encargo propio, escribe en **Objetivo y contexto** como hablarías con un compañero. Explica qué necesitas, qué datos son fiables, qué no debe hacer y cómo comprobarás el resultado. No hay un formulario obligatorio. Por ejemplo:

> Revisa estas instrucciones para alguien que abre la aplicación por primera vez. Usa solo el texto que te doy. Devuélveme los pasos en orden, marca el primero que no se pueda completar y explica qué dato falta. No inventes botones ni des por hecha la instalación.

Si luego detectas un error, puedes corregirlo con una frase: «La persona ya descargó el ZIP. Empieza por verificarlo y conserva el resto de los pasos». Antes de volver a ejecutar, incorpora esa corrección al encargo: las sesiones de Equipo son independientes.

- **Añadir texto** incorpora el contenido de un TXT, Markdown, CSV o JSON de hasta 32 KB. El encargo completo admite 8.000 caracteres. El nombre del proyecto es una etiqueta, no una carpeta que los agentes van a abrir.
- **Sugerir** propone perfiles a partir del objetivo. De los ocho disponibles, elige solo los que aporten una revisión distinta. **Guardar equipo** conserva en el perfil local la selección, modelos, límites y revisión, no el encargo. Recupéralo en **Mis equipos**.
- **Organización** es un mapa ilustrativo de nueve especialidades de proyecto. Prueba **Auditar webs** y selecciona un perfil para ver su función. Consultarlo no instala agentes ni ejecuta tareas. Los ocho perfiles de Equipo analizan texto; no editan tus carpetas ni publican cambios.

## 6. Proyectos: llevar una decisión al siguiente encargo

1. Crea o abre un proyecto. Guarda dos entradas separadas: **Conocimiento** → «Capacidad: diez sesiones» y **Siguiente paso** → «Consultar la agenda para confirmar disponibilidad». La fuente es una referencia de texto opcional.
2. Si eliges **Decisión**, la propuesta queda pendiente. Solo tras **Aprobar decisión → Confirmar aprobación** podrás seleccionarla. Para usar una entrada archivada, recupérala primero.
3. Marca las entradas activas que necesites y pulsa **Preparar contexto**. Revisa el texto. Puedes **Copiar**, **Descargar .md** o **Añadir al encargo**. Esta última opción lleva la selección a Equipo sin iniciar una sesión.
4. Comprueba que el encargo corresponde al mismo proyecto y que no repite información. Si el panel rechaza la selección por el nombre, por duplicado o por longitud, revisa el texto existente antes de añadir más.

Las notas no se incorporan automáticamente a otras conversaciones. Para retomar una tarea en otro chat, comparte solo el extracto revisado.

## 7. Ejecutar el equipo y recuperar informes

La confirmación de un plan se usa una sola vez y caduca a los cinco minutos. Si caduca, vuelve a revisar la ejecución. Si se interrumpió la conexión al confirmar, comprueba primero **Actividad** para no iniciar una segunda tanda por error.

Este paso es opcional. Necesitas un cliente local compatible (`codex.exe` en `PATH` o en la instalación local de Codex), sesión iniciada, conexión y cuota disponible. Vuelve a abrir Agent Control después de configurar el cliente.

| Control en Equipo | Qué limita |
| --- | --- |
| **Sesiones en paralelo** | De 1 a 8 a la vez, sin superar el número de especialistas elegidos. |
| **Revisión cruzada** | Añade una sesión final si están todos los informes y el presupuesto lo permite. |
| **Modelos y presupuesto → Máximo de sesiones** | De 1 a 9 en total, incluida la revisión. Elige un modelo disponible por función o deja la selección automática. |
| **Umbral de tokens** | Frena nuevos lanzamientos al alcanzarse el umbral comunicado. Las sesiones ya iniciadas pueden superarlo. Si falta consumo y hay umbral, pueden omitirse sesiones pendientes. |

Con tres especialistas, revisión y dos sesiones en paralelo, el plan prevé **cuatro sesiones en total**, no cuatro a la vez.

1. Pulsa **Revisar ejecución** y comprueba el proyecto, el texto, los perfiles y el presupuesto. Si solo buscabas una vista previa, cierra el diálogo.
2. **Iniciar equipo** confirma el envío a Codex del nombre del proyecto y del texto aportado. La revisión también recibe los informes. Las sesiones pueden consumir cuota.
3. En **Actividad** consulta los resultados de la última tanda de este panel. Para interrumpirla, pulsa **Detener → Detener ahora**. Se detienen tareas activas y pendientes; eso no revierte el consumo ya realizado.
4. Pulsa **Descargar informe** antes de cerrar o iniciar otra tanda. Abre el Markdown y distingue los informes completos de los omitidos o fallidos. Si falta un resultado, revisa el motivo antes de volver a enviar el encargo.

## 8. Ajustes: comparar, guardar y deshacer

**El límite de subagentes por conversación no es el número de sesiones de Equipo.** El agente principal va aparte. Un límite de 8 permite trabajar con menos de 8; no obliga a ocupar las plazas ni amplía la cuota. Los chats abiertos pueden conservar otro límite.

1. En **Ajustes**, consulta el valor guardado. Para probar, elige otro límite. Los atajos preparan un borrador. **Auto** deja la elección al cliente; **Base** propone 4. Un valor alto puede aumentar el uso de memoria y cuota.
2. Pulsa **Previsualizar cambios** y compara el valor anterior y el propuesto. Comprueba si hay además cambios de modelo o contexto. Para salir sin aplicar nada, cierra la vista previa y pulsa **Descartar**.
3. Solo si deseas cambiar la configuración compartida de Codex en tu cuenta de Windows, confirma **Guardar en Codex**. Puede afectar a otros proyectos.
4. **Verificar en Codex** consulta lo que lee el cliente local en una carpeta vacía sin iniciar una conversación. No prueba qué valor usa un chat ya abierto. Si hace falta, reinicia Codex y comprueba una sesión nueva.
5. Para revertir el último guardado compatible, descarta borradores pendientes y usa **Deshacer guardado → Restaurar ajustes**. Si la configuración o el catálogo han cambiado, la restauración puede cancelarse. Pulsa **Volver a leer** y revisa el estado actual. No sobrescribas a ciegas otros cambios.

**Dos controles distintos en Monitor → Límite manual.** **Simular 16 → 4** solo mueve la cifra del ejemplo. Para cambiar el límite real, revisa primero si hay tareas pendientes y resuelve cualquier borrador en Ajustes. Si el valor guardado es distinto de 4 y la lectura admite cambios, elige **Revisar vuelta a 4 → Guardar solo el límite**. No cambia la ventana ni las sesiones de Equipo. Puedes deshacerlo en Ajustes.

**Modelos y contexto.** La ventana es la capacidad de contexto, no una reserva de tokens. Una ventana global debe ser compatible con los modelos y puede impedir editar cada ventana por separado. Cambiar el nombre o la ventana no desbloquea modelos. Si usas un catálogo personalizado, **Sincronizar caché** permite revisar novedades de la caché local. **Restaurar catálogo** no equivale a deshacer el último guardado: revisa la vista previa antes de confirmar.

## 9. Dónde quedan tus datos

| Datos | Ubicación o alcance |
| --- | --- |
| Proyectos y notas | `%LOCALAPPDATA%\SkillIssueAgentControl\Free\projects.sqlite3`, sin cifrado propio. Archivar no borra los datos. |
| Equipos, atajos e idioma | Perfil de Edge del panel en `%LOCALAPPDATA%\SkillIssueAgentControl\Free\Window`. |
| Configuración y deshacer | Por defecto, `%USERPROFILE%\.codex\config.toml` y `%USERPROFILE%\.codex\agent-control-free`. Si usas `CODEX_HOME`, busca ambos allí. |
| Registros de Contexto y Monitor | Se analizan localmente. Abrirlos no los adjunta al encargo, no los guarda en Proyectos ni los envía al modelo. |
| Descargas y portapapeles | Los textos, notas e informes exportados son copias aparte. Limpiar una lectura no los elimina. |

Evita credenciales y datos personales, también en nombres y notas. Un registro puede contener conversaciones privadas aunque solo veas métricas en pantalla. No lo pegues en Equipo ni lo adjuntes a una incidencia.

## 10. Si algo no funciona

| Síntoma | Qué probar |
| --- | --- |
| Falta un archivo o no aparece la ventana | Extrae el ZIP completo en una carpeta nueva. Comprueba Microsoft Edge y si ya tienes abierto otro Agent Control en el puerto 8792. |
| No aparecen ramas, modelo o compactaciones | Prueba el ejemplo. Confirma la fecha y el registro principal. La muestra puede ser parcial o no incluir las señales necesarias. |
| El archivo no se actualiza | Vuelve a la vista visible, espera 15 segundos y, si el archivo cambió de ubicación, selecciónalo otra vez. Una lectura puntual no se actualiza sola. |
| No puedes ejecutar o falta un modelo | Comprueba el cliente, la sesión y la cuota. Abre la lista de modelos de Codex para actualizar la caché y vuelve a abrir el panel. Puedes seguir usando **Ver prompt**. |
| La revisión no aparece | Comprueba si terminó cada especialista, si se alcanzó el umbral o si faltan datos de consumo. Exporta lo disponible antes de reintentar. |
| No puedes deshacer | Descarta cambios sin guardar, vuelve a leer los ajustes y comprueba que usas el mismo perfil y la misma carpeta de Codex. Solo se puede restaurar un estado compatible. |

Si necesitas [informar de un problema en GitHub](https://github.com/SKILLISSUECODE/agent-control/issues), incluye la versión de Windows, Agent Control 1.2.0, el idioma, los pasos y el resultado esperado y observado. Intenta reproducirlo con el ejemplo ficticio. Omite registros, archivos de configuración y capturas con datos privados.
