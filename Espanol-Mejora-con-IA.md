# Mejora con IA

La mejora con inteligencia artificial (IA) utiliza un modelo de lenguaje local para revisar el texto transcrito. Puede suavizar las frases, eliminar repeticiones molestas, mejorar la legibilidad y seguir instrucciones personalizadas. Los modelos integrados se ejecutan en tu ordenador; el texto no se envía a un servicio en la nube.

## Activar y seleccionar un modelo

Abre la pestaña **Mejora con IA** y activa la función. Selecciona un modelo adecuado para la memoria del sistema y la memoria gráfica disponibles y descárgalo. Voice2Win indica si el modelo está disponible localmente, cargándose, activo o en estado de error.

Los modelos más pequeños y más cuantizados se cargan antes y usan menos memoria. Los modelos grandes y las variantes de mayor precisión pueden generar mejores resultados, pero necesitan más memoria y tiempo. Si Voice2Win avisa de que los modelos de voz e IA seleccionados se acercan o superan la capacidad de la memoria gráfica, elige un modelo menor o asigna una de las tareas al procesador principal.

## Mejora predeterminada

La **Instrucción estándar (prompt predeterminado)** se ejecuta automáticamente después del reconocimiento de voz normal cuando está activada. Su comportamiento predeterminado es revisar la transcripción sin cambiar su significado y devolver únicamente el texto final.

Si la instrucción estándar está desactivada, el dictado normal se inserta sin mejora con IA.

## Instrucciones de IA personalizadas

Crea prompts adicionales para flujos de trabajo especializados. Cada prompt puede tener:

- Un título.
- Un estado activado o desactivado.
- Su propio atajo de teclado global.
- El texto de la instrucción enviado con la transcripción.
- Una opción para copiar el texto seleccionado actualmente dentro de la instrucción.
- Textos de instrucción separados antes y después del contenido seleccionado.

Al pulsar el atajo de un prompt personalizado se graba la voz como en un dictado normal y después se aplica ese prompt en lugar del predeterminado. Algunos ejemplos son resumir, cambiar el tono, traducir o dar formato a una nota dictada.

## Procesamiento con IA y reemplazo

Este flujo edita texto directamente en otra aplicación:

1. Selecciona texto editable en la aplicación de destino.
2. Pulsa el atajo configurado para **Procesamiento con IA y reemplazo**.
3. Pronuncia una instrucción como «Traducir al inglés» o «Corregir la ortografía».
4. Voice2Win copia la selección, envía el texto seleccionado y la instrucción hablada al entorno de IA configurado y sustituye la selección por el resultado.

La aplicación de destino debe admitir las operaciones normales de copiar y pegar. No muevas la selección ni el cursor mientras se ejecuta la operación. Si no se puede copiar ninguna selección, la instrucción es demasiado corta o el modelo no devuelve nada, Voice2Win conserva el texto original y muestra un mensaje en el indicador.

## Parámetros de mejora con IA

Los valores predeterminados son adecuados para la mayoría de los usuarios:

| Ajuste | Valor predeterminado | Efecto |
| --- | ---: | --- |
| Tamaño de contexto | 4096 | Cantidad de texto que el modelo puede considerar a la vez. Los valores mayores necesitan más memoria. |
| Máximo de tokens | 512 | Longitud máxima de la salida. Los valores mayores permiten resultados más largos. |
| Temperatura | 0,2 | Los valores bajos son más contenidos y coherentes; los altos son más creativos. |
| Longitud mínima de transcripción | 20 caracteres | Las grabaciones más cortas omiten la mejora con IA. |
| Prompt del sistema | Función y reglas integradas | Se envía antes de los prompts normales de mejora. Un valor vacío no envía ningún prompt del sistema. |

El prompt del sistema no se aplica a las plantillas de Procesamiento con IA y reemplazo, ya que estas incluyen su instrucción completa.

## Almacenamiento y entornos de ejecución

Los modelos de IA utilizan normalmente el área de almacenamiento de modelos. Puedes definir una carpeta alternativa para modelos de IA, preferiblemente en otra unidad, y copiar allí las descargas existentes.

La mejora con IA puede ejecutarse en el procesador principal, una tarjeta gráfica compatible, Ollama, LM Studio o una instancia compartida de Voice2Win. Consulta [Modelos de IA y hardware](https://github.com/Appshines/Voice2Win/wiki/Espanol-Modelos-de-IA-y-hardware).
