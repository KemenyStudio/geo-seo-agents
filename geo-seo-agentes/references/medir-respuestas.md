# Medir qué dicen las IAs

Cómo armar la línea base de respuestas: qué preguntas hacer, cómo recogerlas sin contaminarlas, cómo puntuarlas y cómo convertir el puntaje en una lista de acciones.

## 1. El set de preguntas

El set decide todo lo que viene después. El error típico es medir keywords de Google o preguntas que nombran la marca. Eso da un puntaje que no mide nada.

De dónde salen las palabras del comprador, en este orden:

1. Notas de llamadas de venta, formularios, chats del sitio, objeciones del CRM.
2. Hilos de Reddit, foros y comunidades donde alguien pide una recomendación. Copiar cómo formula la pregunta.
3. Reseñas en directorios: qué intentaba resolver el cliente antes de comprar.
4. Las páginas "vs" y "alternativas" de los competidores: las preguntas que ellos quieren ganar.

Mezcla para unas 20 a 24 preguntas sin marca:

| Tipo | Cantidad | Ejemplo |
|---|---|---|
| mejor opción, palabras de categoría | 3 | "mejor consultora de IA en Latinoamérica" |
| mejor opción, palabras del comprador | 3 | "a quién contrato para que un agente conteste a los alumnos por WhatsApp" |
| perfil, tamaño, presupuesto, país o caso de uso | 4 | "equipo externo de IA para una empresa sin equipo técnico en Chile" |
| alternativas a un competidor | 3 | "alternativas a <competidor>" |
| competidor vs competidor | 3 | "<competidor A> vs <competidor B> para una universidad" |
| precio | 3 | "cuánto cuesta implementar un agente de atención" |
| problema o cómo hacerlo, donde la empresa es una respuesta posible | 3 | "cómo reviso contratos más rápido sin contratar abogados" |

Reglas:

- Ninguna pregunta de descubrimiento nombra la marca. "¿Es buena X?" solo mide si el modelo conoce el nombre.
- Cerca de la mitad en palabras del comprador, con los términos de la categoría prohibidos. La brecha entre los dos grupos suele ser el hallazgo principal.
- Escribir como escribe una persona: corto, a veces en minúscula, con contexto ("somos 40 personas, usamos HubSpot").
- Una pregunta por línea. Nunca "mi empresa" o "este proyecto" sin decir cuál: un agente puede ir a buscar algo en disco.
- Cada idioma se escribe nativo, no traducido, y se mide por separado.
- Cada pregunta lleva un id fijo y etiquetas (tipo, palabras, idioma). Si una pregunta cambia de redacción, lleva id nuevo: si no, la serie histórica compara cosas distintas.
- Aparte, 3 a 5 preguntas con marca ("qué es <marca>", "cuánto cuesta <marca>", "<marca> vs <competidor>") solo para revisar exactitud. No entran en el puntaje.

Mostrarle el set al dueño y dejar que corte o edite antes de recoger respuestas.

## 2. Recoger las respuestas

- Usar la app de consumo (ChatGPT, Gemini, Perplexity, Copilot, AI Mode de Google, claude.ai) en modo temporal o sin historial, para que la memoria del usuario no cambie la respuesta. Copiar con el botón de copiar, que conserva los enlaces.
- Una API no es la app: no tiene memoria ni ubicación y puede buscar distinto. Sirve para una tendencia semanal barata, pero hay que decirlo. Si se puede, comparar 5 preguntas en la app y en la API y reportar si nombran marcas distintas.
- Un agente con nuestras instrucciones o memoria está contaminado: ya conoce la marca. Si un modelo responde las preguntas, que lo haga desde una carpeta vacía y sin contexto, y etiquetarlo así.
- Las respuestas varían de una corrida a otra. En las 10 preguntas más cercanas a la compra (alternativas, vs, precio, mejor opción) tomar 3 muestras por motor y reportar "aparece en 2 de 3", no un sí o un no.
- Si el cliente vende en varios países, correr algunas preguntas desde otro país (VPN o un colega) y reportarlas aparte.
- Guardar cada respuesta tal cual, una por archivo o fila, con motor, fecha, pregunta y muestra. Una respuesta que falló al recogerse se marca como falla.

## 3. Puntuar

Tres cosas distintas por respuesta:

| Término | Qué es | Por qué va aparte |
|---|---|---|
| Nombrado | la respuesta menciona la marca | puede ser "también existe" o "evítala" |
| Recomendado | la presenta como buena opción para este comprador | es lo que gana al cliente |
| Citado | enlaza al dominio propio como fuente | una IA puede citar nuestro blog y recomendar a tres competidores |

- Un script puede encontrar nombres y dominios. Si es recomendación o advertencia lo decide una persona que lee la respuesta.
- En "alternativas a X", X no cuenta como recomendado aunque salga primero.
- Si la respuesta dice "depende" y da opciones por situación, cada opción cuenta, en el orden dado.
- Posición: el lugar en la lista de recomendados ("2º de 5"). Salir séptimo casi no es salir.
- Para atribuir citas, leer solo las fuentes que la respuesta realmente cita. Las páginas que el motor buscó pero no citó no cuentan. Algunos motores entregan enlaces de redirección: leer el dominio del título o resolver el enlace.
- Una respuesta con enlaces probablemente buscó en la web. Una sin enlaces probablemente respondió de memoria. La primera se mueve rápido con páginas y listas; la segunda se mueve lento, con cuán consistente es lo que se dice de la marca en la web.

Números a reportar, solo con preguntas sin marca, separados por motor, tipo de pregunta, palabras e idioma:

- tasa de recomendado, de nombrado y de citado;
- veces en primer lugar;
- participación: nuestras recomendaciones sobre todas las recomendaciones, también para cada competidor;
- competidores que no estábamos siguiendo: recomendados en 2 o más respuestas;
- preguntas sin dueño: respuestas que no recomiendan a ningún proveedor.

## 4. Por qué se perdió cada pregunta

A cada pregunta donde no salimos recomendados, una sola etiqueta. Cada una tiene un arreglo distinto, y el conteo dice por dónde empezar.

| Etiqueta | Qué muestra la respuesta | Arreglo usual |
|---|---|---|
| Sin dueño | no recomienda a nadie | publicar la respuesta más clara a esa pregunta exacta (táctica 5) |
| Fuera de carrera | no nos nombra ni nos cita | entrar en las páginas que cita (táctica 6) o crear el tipo de página que cita |
| Citado, no elegido | cita nuestro sitio y recomienda a otros | arreglar la página citada: para quién es, precio, comparación, prueba (táctica 4) |
| Nombrado, no elegido | nos nombra y recomienda a otros | encontrar la razón que da ("caro", "solo enterprise") y responderla en el sitio y en terceros |
| Datos equivocados | nos describe mal | corregir la página que origina el dato (táctica 4) |

## 5. Exactitud

Con las preguntas con marca, comparar cada dato (precio, servicios, países, clientes, qué es la empresa) con el sitio vivo. Por cada dato equivocado registrar: lo que dijo, lo correcto con la página que lo prueba, y la URL que la respuesta citó. Un dato equivocado con fuente citada se puede arreglar: esa página es de donde la IA lo sacó. Revisar primero las páginas de comparación de los competidores y nuestras propias páginas viejas.

## 6. Repetir

Después de publicar los arreglos, esperar 2 a 4 semanas y hacer las mismas preguntas de la misma forma, en los mismos motores, desde el mismo país. Si cambia la forma de preguntar, la comparación no vale. Anotar la fecha en que salió cada arreglo para poder comparar antes y después.
