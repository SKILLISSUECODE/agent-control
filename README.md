![SKILL ISSUE · Agent Control — Equipos, proyectos y contexto para Codex](./portada.png)

<div align="center">

**[Descargar para Windows x64 ↓](https://github.com/SKILLISSUECODE/agent-control/releases/download/v1.0.0/Agent-Control-Windows-x64-v1.0.0.zip)** &nbsp; · &nbsp; [Ver la versión](https://github.com/SKILLISSUECODE/agent-control/releases/tag/v1.0.0) &nbsp; · &nbsp; [Comprobar el archivo](./SHA256SUMS.txt)

**[Leer el manual ilustrado · 20 páginas](./Manual-Agent-Control-ES.pdf)** &nbsp; · &nbsp; [Descargar PDF](https://raw.githubusercontent.com/SKILLISSUECODE/agent-control/main/Manual-Agent-Control-ES.pdf) &nbsp; · &nbsp; [Ver las 10 capturas](#guía-visual)

**v1.0.0** &nbsp; / &nbsp; Gratuito &nbsp; / &nbsp; En español &nbsp; / &nbsp; Sin instalar Python

</div>

## Una tarea, varias miradas

Imagina que preparas un anuncio para un estudio de fotografía. Sabes que caben diez sesiones en la agenda, pero no cuántas quedan libres. **Ventas** revisa la oferta, **Contenido** redacta el anuncio y **Calidad** comprueba que el texto no convierta la capacidad total en una promesa de disponibilidad.

Agent Control permite preparar ese reparto en tu PC, revisar el prompt antes de enviarlo y elegir qué información de un proyecto pasa al siguiente encargo. Puedes explorar el panel sin cuenta. Para ejecutar los análisis necesitas tu propia instalación de Codex y cuota disponible.

[![Equipo con tres perfiles y una revisión cruzada para el caso ficticio Estudio Contraluz](./equipo.jpg)](./equipo.jpg)

## Empieza sin gastar cuota

1. **Descarga el [ZIP de la aplicación](https://github.com/SKILLISSUECODE/agent-control/releases/download/v1.0.0/Agent-Control-Windows-x64-v1.0.0.zip)** y extráelo entero en una carpeta local. El ZIP que GitHub llama *Source code* solo contiene la documentación del repositorio.
2. Lee `LEEME.txt` y los avisos de `Licencias`. Abre **Agent Control.exe** con la carpeta `_internal` a su lado. La ventana usa Microsoft Edge con un perfil propio.
3. En **Equipo**, pulsa **Usar ejemplo**. Verás el proyecto ficticio Estudio Contraluz y tres especialistas seleccionados. La primera captura muestra una versión abreviada del encargo.
4. Abre **Ver prompt**. Puedes copiarlo o descargarlo como TXT. Hasta aquí no se ha enviado ninguna tarea a Codex ni se ha cambiado su configuración.

> **Aplicación independiente de SKILL ISSUE.** Esta descarga incluye el panel de Windows, no una cuenta, un modelo de IA ni el curso de pago. No es un producto oficial de OpenAI.

## Manual de usuario

El **[manual en español](./Manual-Agent-Control-ES.pdf)** sigue un encargo de principio a fin. Descarga el PDF para usar el índice interactivo y pulsa las capturas para ampliarlas.

| Si quieres… | Páginas |
| --- | :---: |
| Instalar el panel, preparar tu primer prompt y guardar un equipo | 3–7 |
| Llevar el contexto a otro chat, limitar sesiones y exportar informes | 8–11 |
| Entender modelos, agentes, tokens, ventana de contexto y compactación | 12–14 |
| Comparar ajustes de Codex, previsualizar y deshacer cambios | 15–17 |
| Saber qué datos salen del PC, resolver fallos y comprobar el resultado | 18–20 |

## Guía visual

Pulsa cada imagen para verla a tamaño completo. Las capturas usan datos ficticios.

| Reparto de tareas | Sesiones y presupuesto |
| :--- | :--- |
| [![Auditar webs destaca las responsabilidades de cada área](./reparto.jpg)](./reparto.jpg) | [![Plan de cuatro sesiones y umbral de 40K tokens](./presupuesto.jpg)](./presupuesto.jpg) |
| **Selección de contexto** | **Vista previa de ajustes** |
| [![Revisar las notas de un proyecto antes de añadirlas al encargo](./contexto.jpg)](./contexto.jpg) | [![Comparar el valor anterior y el propuesto antes de guardar en Codex](./vista-previa.jpg)](./vista-previa.jpg) |

### 01 / Equipo y revisión

Elige entre **Estrategia, Web, Diseño, Ventas, Automatización, Comunidad, Calidad y Contenido**. Puedes escribir el objetivo o añadir texto desde TXT, Markdown, CSV o JSON. El encargo admite hasta 8.000 caracteres en total.

| Control | Qué cambia |
| --- | --- |
| Especialistas | Cada perfil seleccionado recibe su propia tarea de análisis de texto. |
| Sesiones en paralelo | De una a cuatro ejecuciones simultáneas. Afecta al ritmo del trabajo, no al número total de informes. |
| Revisión cruzada | Añade una sesión final que contrasta los informes cuando terminan todos los especialistas. |
| Modelos y presupuesto | Permite revisar el plan y limitar nuevos lanzamientos. Las sesiones ya iniciadas pueden superar el umbral. |

**En la captura:** tres especialistas más una revisión son cuatro sesiones previstas. Con dos en paralelo, nunca hace falta lanzar las cuatro a la vez. Ver el plan no las ejecuta.

<details>
<summary><b>Ver el prompt antes de ejecutar</b></summary>

[![Vista de revisión del prompt con acciones para copiarlo o descargarlo](./prompt.jpg)](./prompt.jpg)

El prompt reúne el objetivo, los perfiles y los criterios de revisión. Comprueba los datos que has incluido antes de copiarlo o ejecutar el equipo.

</details>

### 02 / Contexto por proyecto

Guarda hechos, evidencias, decisiones y próximos pasos con su fuente. Marca solo lo que deba acompañar al siguiente encargo y pulsa **Preparar contexto**. La selección se puede copiar, descargar en Markdown o pasar a Equipo. Prepararla no inicia una sesión.

[![Proyecto de ejemplo con tres entradas seleccionadas para preparar contexto](./proyectos.jpg)](./proyectos.jpg)

En el ejemplo, separar «capacidad para diez sesiones» de «disponibilidad pendiente de confirmar» ayuda a evitar que el siguiente chat dé por hecho algo que aún no se sabe.

### 03 / Ajustes de Codex

**Sesiones del equipo** y **subagentes de una conversación** son límites distintos. El primero organiza las ejecuciones del panel; el segundo afecta a la configuración de Codex.

El panel lee el catálogo disponible en tu equipo. La captura usa un **modelo ficticio** para mostrar la diferencia entre la ventana configurada y la capacidad utilizable estimada. No es una recomendación ni una promesa de capacidad. Cambiar una cifra no desbloquea modelos ni amplía los límites del proveedor.

[![Ajustes con un catálogo de demostración: concurrencia, contexto y vista previa](./ajustes.jpg)](./ajustes.jpg)

Antes de guardar, pulsa **Previsualizar cambios** y revisa el resultado. **Guardar en Codex** puede afectar a otros proyectos de tu cuenta de Windows. **Verificar en Codex** contrasta los ajustes con el cliente disponible. **Deshacer guardado** recupera el último cambio compatible.

### 04 / Organización y actividad

La vista **Organización** ilustra cómo repartir responsabilidades entre nueve especialidades de proyecto. Es un mapa de ejemplo, no una lista de procesos activos. **Equipo** ofrece ocho perfiles de análisis de texto.

[![Organigrama ilustrativo con desarrollo, negocio, auditoría y revisión cruzada](./organizacion.jpg)](./organizacion.jpg)

Con un cliente local de Codex compatible, una sesión iniciada, conexión y cuota, **Revisar ejecución** permite comprobar el plan antes de confirmarlo. En **Actividad** puedes seguir la tanda, detenerla y descargar el informe en Markdown. Exporta el resultado antes de cerrar o iniciar una tanda nueva.

[![Monitor de Actividad antes de iniciar la primera sesión, sin cliente conectado](./actividad.jpg)](./actividad.jpg)

La captura de **Actividad** muestra el estado inicial sin cliente conectado. Preparar un prompt no crea informes ni consume cuota de Codex.

## Datos y requisitos

| | |
| --- | --- |
| Sistema | Windows x64 y Microsoft Edge. El panel escucha en `127.0.0.1:8790` por defecto. |
| Sin Codex | Ejemplo, proyectos, selección de contexto y generación de prompts. No instala agentes en tu cuenta. |
| Con Codex | Para ejecutar se necesita `codex.exe` compatible, disponible en PATH o en la instalación local de Codex. Las sesiones pueden consumir cuota. |
| Qué se envía | Al confirmar la ejecución, se envían el nombre del proyecto y el texto aportado. La revisión también recibe los informes. |
| Qué se guarda | Las notas se guardan en SQLite sin cifrado propio en `%LOCALAPPDATA%\SkillIssueAIFactory\AgentControl\projects.sqlite3`. Los equipos y atajos se guardan en el perfil local de la ventana. |

No añadas contraseñas, claves, datos de clientes ni archivos privados que no quieras compartir con el modelo. Si ya usas otra edición del panel, ambas pueden compartir datos locales: exporta las notas relevantes antes de cambiar de versión.

<details>
<summary><b>Verificar la descarga y resolver problemas de arranque</b></summary>

El ejecutable no tiene firma digital. Descarga el archivo desde esta publicación y compara su huella con [SHA256SUMS.txt](./SHA256SUMS.txt). En PowerShell, desde la carpeta de descarga:

```powershell
Get-FileHash -LiteralPath '.\Agent-Control-Windows-x64-v1.0.0.zip' -Algorithm SHA256
```

La huella permite comparar archivos, no acredita por sí sola la identidad del editor. Si no coincide, no lo ejecutes. Mantén activas las protecciones de Windows.

- **Faltan archivos:** vuelve a extraer la carpeta completa. No muevas el EXE por separado.
- **No aparece la ventana:** comprueba que Edge esté instalado y que no haya otra instancia del panel abierta en el puerto 8790.
- **Sin conexión a Codex:** puedes usar **Ver prompt**. Para ejecutar, confirma que el cliente esté instalado y autenticado y vuelve a abrir el panel.

Esta edición se distribuye como aplicación compilada gratuita, no como código abierto. Antes de usarla, lee y acepta los términos de los componentes incluidos en `Licencias`, en particular las condiciones adicionales de Microsoft en `Python-3.14.8.txt`.

</details>

---

**SKILL ISSUE** · [Comunidad en Skool](https://www.skool.com/skill-issue-6457/about) · [Campus](https://skill-issue-campus.pages.dev/) · [Instagram](https://www.instagram.com/skillissue.pro/)

¿Has encontrado un fallo? [Abre una incidencia](https://github.com/SKILLISSUECODE/agent-control/issues) indicando tu versión de Windows, la sección afectada y cómo reproducirlo. Oculta cualquier dato privado en las capturas.
