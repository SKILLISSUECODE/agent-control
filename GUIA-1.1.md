# Agent Control 1.1.0 · Guía de uso para Windows

¿Quieres saber qué cambió cuando Codex resumió una conversación larga? En la nueva pestaña **Contexto** puedes comparar las cifras de una sesión que tú elijas. El análisis se hace en tu navegador, sin abrir otra sesión ni gastar cuota. Usa **ES** o **EN** para cambiar el idioma del panel.

## 1. Abre el panel y prueba un encargo sin enviarlo

1. Descarga el ZIP de **Windows x64** de la versión 1.1.0, no el archivo *Source code*. Extrae la carpeta completa. Lee `LEEME.txt` y los avisos de `Licencias`.
2. Abre `Agent Control.exe` junto a la carpeta `_internal`. La ventana usa Microsoft Edge con un perfil propio. No necesitas instalar Python.
3. En **Equipo**, pulsa **Usar ejemplo**. El estudio ficticio Contraluz tiene capacidad para diez sesiones de fotos. ¿Cuántas quedan libres? Ese dato falta.
4. Pulsa **Ver prompt**. Comprueba que el encargo pide distinguir capacidad de disponibilidad. Elige **Descargar TXT** y abre el archivo para revisar el texto.

**Puedes terminar aquí.** No necesitas cuenta para esta prueba. Descargar el texto no lo envía a Codex ni cambia sus ajustes.

## 2. Lee una compactación en Contexto

Para empezar sin un registro, pulsa **Probar ejemplo**. El 57 % y los eventos son ficticios. Pulsa **Limpiar** para volver al inicio.

1. Si ya tienes conversaciones de Codex, abre **Contexto** y selecciona un archivo de sesión `.jsonl`. En Windows, busca en `%USERPROFILE%\.codex\sessions` y entra en la carpeta de la fecha correspondiente. Si configuraste `CODEX_HOME`, busca en su subcarpeta `sessions`.
2. Busca una marca de compactación. El panel compara la última entrada registrada antes de la marca con la primera medición distinta posterior. Si solo hay una estimación, no la tomes por una medición.
3. Interpreta el resultado: una entrada menor indica que se procesaron menos tokens de entrada en esa muestra. No demuestra qué se olvidó ni cuánto ahorraste. Sin una marca explícita, una bajada por sí sola no confirma una compactación.

El panel revisa hasta los últimos 16 MiB del archivo. Si no ves un evento, puede quedar fuera de ese tramo. **Monitorizar archivo**, cuando esté disponible, actualiza la lectura cada 15 segundos con la pestaña visible. Salir de Contexto borra la vista. **Revisar hooks.json** compara los 12 tipos de evento con las declaraciones del archivo elegido. No instala nada ni certifica que un hook esté autorizado o haya tenido éxito.

El navegador analiza el archivo elegido sin enviarlo al modelo ni mostrar el texto del chat. El original puede contener datos privados: no lo adjuntes a una incidencia.

## 3. Prepara el siguiente encargo

- **Proyectos:** guarda «Capacidad: diez sesiones» y «Pendiente: consultar la agenda» como entradas separadas. Marca ambas y pulsa **Preparar contexto** → **Añadir al encargo**. Revisa el texto en **Equipo**. Las notas se guardan en el PC sin cifrado propio.
- **Equipo:** prueba la plantilla **Marketing** y ajusta la selección. **Guardar equipo** conserva los perfiles y ajustes en este navegador, no el texto. Recupéralos en **Mis equipos**.
- **Ajustes:** los atajos preparan un borrador. Pulsa **Previsualizar cambios** y compara los valores. Para probar sin modificar Codex, cierra la vista previa y pulsa **Descartar**. **Guardar en Codex** puede afectar a otros proyectos. Cambiar la ventana no amplía los límites del proveedor ni desbloquea modelos.

## 4. Ejecuta solo si quieres recibir informes

Necesitas un cliente local de Codex compatible, sesión iniciada, conexión y cuota. En **Modelos y presupuesto**, cuenta una sesión por especialista y otra si activas **Revisión cruzada**. El umbral de tokens frena nuevos lanzamientos; las sesiones en curso pueden superarlo.

**Revisar ejecución** muestra el plan. Solo al pulsar **Iniciar equipo** se envían el nombre del proyecto y el texto a Codex. La revisión también recibe los informes. Retira antes datos personales y credenciales.

En **Actividad**, pulsa **Descargar informe** antes de cerrar o iniciar otra tanda. Para comprobar el ejemplo, busca si el anuncio promete plazas libres sin haber consultado la agenda.

## Si vienes de la versión 1.0

La 1.1 abre un perfil independiente en `%LOCALAPPDATA%\SkillIssueAgentControl\Free` y usa el puerto local 8792. No migra ni borra las notas o equipos anteriores. Conserva tu versión anterior y exporta allí las notas que necesites. La configuración de Codex sigue siendo compartida: usa cada versión para deshacer sus propios cambios y evita guardar desde dos paneles a la vez.
