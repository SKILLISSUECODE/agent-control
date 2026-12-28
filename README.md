![SKILL ISSUE · Agent Control 1.2.0 para Windows](./cover-es.jpg)

**Español** · [English](./ENGLISH.md) &nbsp; | &nbsp; Windows x64 · Gratis · Interfaz ES / EN

## ¿Cuántos agentes están trabajando de verdad?

Un encargo puede haber pasado por cinco subagentes sin que los cinco trabajaran al mismo tiempo. **Agent Control** te permite ver la diferencia entre las ramas de una tarea, su pico de actividad y el límite que tienes configurado en Codex.

**[Descargar Agent Control 1.2.0 para Windows x64](https://github.com/SKILLISSUECODE/agent-control/releases/download/v1.2.0/Agent-Control-Windows-x64-v1.2.0.zip)** · [Publicación y archivos](https://github.com/SKILLISSUECODE/agent-control/releases/tag/v1.2.0) · [SHA-256](./SHA256SUMS.txt)

| Instrucciones | Español | English |
|:---|:---|:---|
| Guía paso a paso | [Leer en GitHub](./GUIA-1.2.md) | [Read on GitHub](./GUIDE-1.2.md) |
| Manual ilustrado · 18 páginas | [Abrir PDF](./Manual-Agent-Control-1.2-ES.pdf) | [Open PDF](./Manual-Agent-Control-1.2-EN.pdf) |

[![Ejemplo en Monitor: 5 ramas, 2 en curso, 1 en espera, 2 finalizadas y un pico de 4](./monitor-es.jpg)](./monitor-es.jpg)

*Captura de la edición gratuita. Los datos del ejemplo son ficticios. El agente principal no ocupa una de las plazas del gráfico.*

## Empieza sin cuenta y sin consumir cuota

1. **Descarga el ZIP de Windows** del enlace de arriba. Los archivos automáticos «Source code» de GitHub no contienen la aplicación. Comprueba el [SHA-256](./SHA256SUMS.txt) antes de ejecutarla.
2. **Extrae todo** en una carpeta nueva. Lee `LEEME.txt` y los avisos de `Licencias`. Abre `Agent Control.exe` sin separarlo de `_internal`. Necesitas Microsoft Edge; Python ya está incluido.
3. **Elige ES** en la cabecera. Ve a **Monitor → Reparto → Probar ejemplo**. Pulsa una rama para ver su estado. **Guía de esta vista** explica cada pantalla en tres pasos.
4. Abre **Continuidad** y después **Modelo y uso**. Compara los datos de la misma muestra. **Limpiar** retira la lectura, no borra el archivo original.

Si usas la 1.1, exporta el informe y las notas importantes, cierra la aplicación y extrae la nueva versión en otra carpeta. Mantiene el puerto y las rutas de datos de la 1.1. Si vienes de la 1.0, [consulta cómo conservar tus notas](./GUIA-1.2.md) antes de retirarla.

## Las seis vistas del Monitor

| Vista | Qué mirar |
|:---|:---|
| **Reparto** | Qué ramas aparecen, quién delegó, dónde hay esperas y qué intervalos se solapan. Una rama finalizada no equivale a una entrega aceptada. |
| **Continuidad** | Última entrada anterior y primera posterior a una compactación. La diferencia no mide la información olvidada. |
| **Modelo y uso** | Perfil, ajustes del hilo, solicitud y datos disponibles del servidor. La caché ya está incluida en la entrada. Un guion indica que falta evidencia. |
| **Equipo y disco** | CPU, memoria, paginación y espacio libre de Windows. Marca dos momentos de una tanda. Son **lecturas de tu PC real**, incluso después del ejemplo. |
| **Límite manual** | Diferencia entre simular, verificar y guardar. Volver a cuatro requiere vista previa y confirmación; un reinicio de cuota no cambia este ajuste. |
| **Simulador** | Dos casos de 16 tareas y 32 límites pares de 2 a 64. Los tiempos se calculan con duraciones asignadas. No se inician agentes. |

| ¿Qué cambió en la compactación? | ¿Qué parte de la entrada se reutilizó? |
|:---:|:---:|
| [![Comparación de dos entradas del ejemplo](./continuity-es.jpg)](./continuity-es.jpg) | [![Configuración, solicitud y caché del ejemplo](./model-es.jpg)](./model-es.jpg) |

**Para analizar tu propio equipo de agentes:** en **Monitor → Abrir registros**, elige un único JSONL principal y, si los tienes, sus registros secundarios. Los archivos se leen localmente en la pestaña. No se buscan automáticamente otros chats. Solo se atribuyen las ramas que se puedan relacionar con el turno. Una lectura parcial no prueba inactividad.

En **Contexto** puedes inspeccionar por separado un JSONL y comparar las señales de 12 eventos con las declaraciones de un `hooks.json`. El panel no instala esos hooks. El seguimiento de archivo, si está disponible, se activa a petición y comprueba cambios cada 15 segundos con la vista visible.

## ¿Más plazas siempre ayudan?

Prueba **8** y **16** en el simulador. En *Entregar una aplicación*, el tiempo sigue en 28 minutos porque hay dependencias. En *16 revisiones independientes*, pasa de 19 a 10 minutos. Son **dos casos simulados**, no una promesa de rendimiento de Codex.

[![Simulador con tareas dependientes, línea temporal e inspector](./simulator-es.jpg)](./simulator-es.jpg)

## Preparar trabajo y ejecutarlo son acciones distintas

- **Equipo → Usar ejemplo → Ver prompt:** prepara y descarga instrucciones sin enviarlas. Si decides ejecutar, puedes elegir hasta ocho especialistas de texto y una revisión final opcional. **Organización** es un mapa explicativo de nueve funciones, no un listado de agentes en marcha.
- **Proyectos → Preparar contexto:** selecciona las notas relevantes y expórtalas o pásalas al encargo. No se insertan solas en futuras conversaciones.
- **Actividad:** consulta y descarga el último informe de Equipo. Para ejecutar necesitas un cliente de Codex compatible, sesión iniciada, conexión y cuota. Al confirmar, se envían a Codex el nombre del proyecto y el texto preparado. La revisión también recibe los informes. La confirmación del plan es de un solo uso.
- **Ajustes:** revisa el borrador antes de guardar. La configuración de Codex se comparte entre proyectos de tu cuenta de Windows. Cambiar la ventana o el límite no desbloquea modelos, plazas ni cuota.

| Preparar un encargo | Examinar el contexto | Revisar los ajustes |
|:---:|:---:|:---:|
| [![Equipo con datos ficticios](./team-es.jpg)](./team-es.jpg) | [![Inspector de contexto](./context-es.jpg)](./context-es.jpg) | [![Ajustes de un perfil de prueba](./settings-es.jpg)](./settings-es.jpg) |

## Comprobación y privacidad

Desde la carpeta del ZIP, en PowerShell:

```powershell
Get-FileHash -LiteralPath '.\Agent-Control-Windows-x64-v1.2.0.zip' -Algorithm SHA256
```

Compara los 64 caracteres con la línea del ZIP en [SHA256SUMS.txt](./SHA256SUMS.txt). Si no coinciden, no lo ejecutes. La huella comprueba el archivo, no la identidad del editor. El ejecutable no tiene firma digital.

El panel usa un perfil independiente de Edge y escucha en `127.0.0.1:8792`. Las notas locales no tienen cifrado propio. Evita credenciales y datos de clientes. No pegues registros en Equipo ni los adjuntes a incidencias. Para compartir pantalla, utiliza **Probar ejemplo**; **Modo grabación** solo reduce la información visible en Monitor.

Esta es una aplicación independiente de SKILL ISSUE, distribuida como **binario gratuito**, no como código abierto. No incluye una cuenta, créditos, el curso de pago ni la instalación privada de la Factory. No es un producto oficial de OpenAI.

[Informar de un problema](https://github.com/SKILLISSUECODE/agent-control/issues) · [Versiones anteriores](https://github.com/SKILLISSUECODE/agent-control/releases) · [Comunidad en Skool](https://www.skool.com/skill-issue-6457/about) · [Campus](https://skill-issue-campus.pages.dev/) · [Instagram](https://www.instagram.com/skillissue.pro/)

[Demostración en YouTube](https://youtu.be/59fYdRGz6BA) · El vídeo enseña una edición interna distinta. Para la descarga gratuita, sigue la guía 1.2 de esta página.
