# Transcripción en tiempo real

La transcripción en tiempo real muestra el texto reconocido debajo del indicador de grabación mientras la grabación sigue en curso. Actívala en **Ajustes → Transcripción en tiempo real** y elige exactamente un modo.

## Transcripción por bloques

La transcripción por bloques reutiliza el modelo principal seleccionado de Whisper o Parakeet. Durante la grabación transcribe ventanas de audio superpuestas, combina las palabras reconocidas según sus marcas de tiempo y considera estable un texto después de que haya permanecido sin cambios. Al terminar la grabación, Voice2Win añade la parte final que falta o realiza una transcripción de reserva completa si ha detectado huecos.

Ventajas:

- Utiliza el mismo modelo principal y la misma selección de idioma que la transcripción final.
- Permite aprovechar antes los dictados largos sin cargar otro reconocedor de streaming.
- Puede ejecutar comprobaciones desplazadas adicionales alrededor de los límites de las frases para reparar resultados anteriores.

Requisitos y compromisos:

- Está pensada para la aceleración mediante tarjeta gráfica y puede no estar disponible cuando la transcripción de audio se asigna al procesador principal.
- Necesita suficiente memoria gráfica para el modelo seleccionado y el trabajo superpuesto.
- Las ventanas más frecuentes o de mayor tamaño aumentan el uso de recursos.

### Ajustes de bloques

| Ajuste | Valor predeterminado | Efecto |
| --- | ---: | --- |
| Tamaño de ventana | 10 segundos | Duración máxima de audio procesada por una ejecución del modelo principal. Las ventanas mayores aportan más contexto, pero tardan más. |
| Intervalo de salto | 3 segundos | Tiempo entre nuevas instantáneas. Los valores menores actualizan con mayor frecuencia e inician más trabajo. |
| Superposición/contexto | 20 segundos | Audio anterior que vuelve a incluirse para aportar contexto y combinar resultados. |
| Retraso de estabilidad | 6 segundos | Tiempo que debe permanecer sin cambios el texto nuevo antes de considerarse estable. |
| Límite durante el silencio | 1000 milisegundos | Acepta el texto estable pendiente tras este periodo sin detectar voz. |
| Comprobaciones adicionales en límites de frase | 2 | Comprobaciones desplazadas adicionales por límite; cero las desactiva. |
| Factor de desplazamiento | 20 por ciento | Controla cuánto se desplazan las ventanas adicionales de frase. |

Utiliza **Restaurar valores predeterminados** si la configuración manual ralentiza o vuelve menos estable la salida.

## Transcripción en streaming

La transcripción en streaming ejecuta un reconocedor en línea Sherpa-ONNX separado en paralelo con la grabación. Genera frases provisionales muy pronto y el modelo principal las perfecciona después en grupos superpuestos.

Ventajas:

- Ofrece los resultados provisionales visibles más tempranos.
- Puede ejecutarse en el procesador principal o, en Windows, con aceleración gráfica mediante DirectML.

Compromisos:

- Solo admite los idiomas para los que existe un modelo de streaming en el catálogo actual.
- El reconocimiento provisional sin procesar puede ser menos preciso que el resultado final del modelo principal.
- Descarga y almacena en caché un modelo adicional por cada idioma o variante seleccionados.

### Ajustes de streaming

- **Entorno de ejecución** — elige el procesador principal para obtener compatibilidad o una tarjeta gráfica de Windows para aumentar la velocidad.
- **Modelo de audio en streaming** — **Más rápido** minimiza la latencia y el tiempo de carga; **Más preciso, pero más lento** utiliza más recursos para mejorar la calidad.
- **Número de frases mejoradas juntas** — controla la ventana superpuesta de mejora del modelo principal entre 1 y 8 frases; el valor predeterminado es 2.
- **Modelos de audio en streaming cargados** — muestra los modelos almacenados en caché y permite eliminarlos. Un modelo eliminado se descargará de nuevo cuando sea necesario.

## Ajuste de visualización compartido

**Altura máxima del texto debajo del indicador de grabación** limita el texto en tiempo real al 10–90 por ciento de la altura de la pantalla; el valor predeterminado es 50 por ciento. El texto más largo sigue siendo desplazable y sigue el resultado más reciente hasta que te desplazas manualmente hacia arriba.

## ¿Qué modo debo elegir?

- Elige **Transcripción por bloques** si quieres el comportamiento del modelo principal y dispones de suficiente rendimiento y memoria gráfica.
- Elige **Transcripción en streaming** si es importante obtener cuanto antes texto provisional y el idioma está disponible.
- Desactiva la transcripción en tiempo real si prefieres el flujo más sencillo y solo necesitas el resultado final después de grabar.
