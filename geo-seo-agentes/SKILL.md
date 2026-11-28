---
name: geo-seo-agentes
description: Auditar o implementar GEO/SEO en un sitio web para que IAs y agentes lo encuentren, lo entiendan y puedan operar con él. Usar ante pedidos de GEO, SEO para IA, llms.txt, crawlers de IA, MCP o visibilidad en ChatGPT, Claude o AI Overviews.
---

# GEO/SEO para IAs y agentes

Método de Kemeny Studio para preparar un sitio web para motores generativos y agentes. Sale de lo que implementamos en kemenystudio.com. Sirve para auditar un sitio (nuestro o de un cliente), para priorizar qué hacer y para implementarlo.

## Idea central

Un sitio pasa por tres niveles. Cada nivel depende del anterior.

1. **Ser encontrado** por una IA (tácticas 1 a 3).
2. **Ser entendido y recomendado** por una IA (tácticas 4 y 5).
3. **Poder operar** con una IA (tácticas 6 a 9).

La pregunta que guía el trabajo no es solo cómo aparecer en una IA. Es qué puede hacer esa IA con la empresa una vez que la encuentra.

El SEO tradicional sigue siendo la base. Si el sitio no carga rápido, no tiene títulos claros, sitemap ni contenido propio, arreglar eso va primero.

## Cómo trabajar

1. **Definir el alcance.** Auditoría, plan o implementación. Si no está claro, hacer la auditoría y proponer el plan.
2. **Auditar las 9 tácticas** contra el sitio real. Revisar el sitio en vivo y, si hay acceso, el repositorio. No asumir que algo existe porque está en el código: comprobarlo con una petición real.
3. **Ubicar el sitio en un nivel** (encontrado, entendido, operable) y decir qué falta para subir al siguiente.
4. **Priorizar.** Las tácticas están ordenadas de menor a mayor impacto potencial, pero también de menor a mayor esfuerzo. Cerrar primero el nivel 1 completo, porque es barato y todo lo demás depende de él. Después elegir según el negocio: una empresa de servicios gana más con las tácticas 4, 5 y 8. Un e-commerce o un SaaS con API gana más con 6, 7 y 9.
5. **Implementar** en cambios chicos y reversibles, una táctica por cambio.
6. **Verificar** cada táctica con la comprobación que aparece abajo, y dejar una línea base para medir.

## Las 9 tácticas

### 1. Acceso a crawlers de IA

- `robots.txt` permite explícitamente a los crawlers de IA que interesan. Distinguir tres tipos: entrenamiento (GPTBot, ClaudeBot, Google-Extended, CCBot), búsqueda (OAI-SearchBot, Claude-SearchBot, PerplexityBot) y navegación a pedido del usuario (ChatGPT-User, Claude-User, Perplexity-User). Bloquear búsqueda o navegación saca al sitio de las respuestas.
- Los nombres de los bots cambian. Confirmar la lista vigente en la documentación de cada proveedor antes de escribir el archivo.
- `sitemap.xml` completo, con `lastmod` real, y referenciado desde `robots.txt`.
- Content Signals en `robots.txt` para declarar qué uso se permite (búsqueda, uso como entrada de IA, entrenamiento). Es una decisión de negocio: preguntar al dueño si quiere permitir entrenamiento.
- Revisar que el CDN o el WAF no bloquee a estos bots aunque `robots.txt` los permita. Es el fallo más común.
- Comprobar: pedir `robots.txt` y `sitemap.xml`, y pedir una página con el user-agent de cada bot. Debe responder 200 con contenido.

### 2. Contenidos en Markdown

- Cada página importante tiene una versión Markdown sin navegación, scripts ni elementos visuales.
- Dos formas de servirla, idealmente las dos: una URL paralela (por ejemplo la misma ruta con `.md`) y negociación de contenido con `Accept: text/markdown`.
- Anunciar la versión desde el HTML con `<link rel="alternate" type="text/markdown">`.
- El Markdown se genera desde la misma fuente que el HTML. Dos copias mantenidas a mano se desincronizan.
- El contenido clave debe estar en el HTML inicial. Muchos crawlers de IA no ejecutan JavaScript.
- Comprobar: `curl -H "Accept: text/markdown" <url>` y la URL `.md` devuelven el contenido completo de la página.

### 3. llms.txt y llms-full.txt

- `/llms.txt`: índice del sitio en Markdown. Un título H1 con el nombre, un resumen corto en cita, y secciones H2 con listas de enlaces y una línea de descripción por enlace. Enlazar a las versiones Markdown.
- `/llms-full.txt`: los contenidos principales consolidados en un solo archivo de texto plano.
- Generarlos en el build, nunca a mano.
- Si el sitio tiene varios idiomas, cubrirlos o publicar un archivo por idioma.
- Comprobar: ambos responden 200 como texto plano, los enlaces funcionan y el contenido coincide con el sitio actual.

### 4. Páginas diseñadas para IAs

- Una o más páginas que digan sin rodeos: quiénes somos, qué hacemos, qué problemas resolvemos, a qué tipo de empresas ayudamos y a cuáles no, precios o rangos, países, clientes y casos citables, y cómo contactar.
- Datos concretos y verificables. Nada de copy de marketing. Una IA cita hechos, no adjetivos.
- Los mismos hechos deben coincidir en todo el sitio y en perfiles externos (LinkedIn, directorios). Las contradicciones bajan la confianza.
- Datos estructurados JSON-LD de schema.org: Organization, Service, FAQPage, Article, según corresponda.
- Comprobar: preguntarle a un modelo con búsqueda "qué hace <empresa> y para quién" y comparar la respuesta con la página.

### 5. Contenidos diseñados para responder preguntas

- Partir de las preguntas que un cliente potencial le haría a ChatGPT, Claude o Google AI Overviews. No de keywords. Fuentes: llamadas de ventas, chats del sitio, objeciones del CRM.
- Priorizar contenido comparativo: "X vs Y", "mejores opciones para Z", "cuánto cuesta", "cuándo conviene y cuándo no".
- Formato: la pregunta como encabezado, la respuesta directa en las dos primeras frases, después el detalle. Tablas para comparar. Fecha de actualización visible y autor.
- Incluir cifras propias, casos y criterios de decisión. El contenido genérico no se cita.
- Ser justo en las comparaciones, incluso cuando no ganamos. Un comparativo sesgado no se recomienda.
- Comprobar: armar una lista fija de 10 a 20 preguntas objetivo y registrar si el sitio aparece citado en cada motor.

### 6. Infraestructura para el descubrimiento de agentes

- Publicar de forma programática qué capacidades, servicios, APIs y herramientas existen. Usar rutas bajo `/.well-known/` y cabeceras `Link`.
- Candidatos: descripción OpenAPI de las APIs públicas, catálogo de APIs, tarjeta de agente (A2A), descriptor del servidor MCP.
- Estos mecanismos están en movimiento. Revisar la especificación vigente de cada uno antes de implementar, y elegir solo los que apuntan a algo real en el sitio.
- Comprobar: cada archivo responde 200, valida contra su esquema y sus URLs apuntan a endpoints que funcionan.

### 7. Buscador nativo para agentes

- Un endpoint público que recibe una consulta y devuelve fragmentos relevantes, la URL fuente de cada uno y un nivel de relevancia.
- Respuesta en JSON, estable y documentada. Soportar los idiomas del sitio.
- Poner límite de peticiones y registrar las consultas. Las consultas de los agentes muestran qué preguntan los clientes y alimentan la táctica 5.
- Anunciarlo en `llms.txt` y en la infraestructura de la táctica 6.
- Comprobar: 5 consultas reales en cada idioma devuelven fragmentos correctos con su fuente.

### 8. Servidor MCP propio

- Un servidor MCP público con el que un asistente pueda consultar servicios, recomendar una solución según la necesidad del usuario y pedir una cotización o agendar.
- Pocas herramientas con nombres y descripciones claras. La descripción es lo que el modelo lee para decidir si la usa.
- Las herramientas de lectura van abiertas. Las que escriben (crear un lead, pedir cotización) validan los datos, limitan el abuso y avisan al equipo de ventas.
- Cada llamada que crea un lead debe quedar en el CRM con el origen marcado como agente.
- Comprobar: conectar el servidor a un cliente MCP y completar el flujo de punta a punta, de la consulta a la cotización.

### 9. Catálogo comercial para agentes

- Un catálogo legible por máquinas de lo que se puede comprar, con precio, y soporte de pago por protocolo (x402) para que un agente pueda transaccionar.
- Es la táctica más experimental. Empezar por un producto de bajo riesgo y precio bajo.
- Requiere decisiones del dueño: qué se vende así, a qué precio y con qué medio de cobro. No activar cobros reales sin su aprobación explícita.
- Comprobar: el catálogo responde y valida, y una compra de prueba se completa en entorno de prueba.

## Medición

Sin línea base no se sabe si algo funcionó. Dejar registrado antes de implementar:

- Tráfico de bots de IA en los logs del servidor, por bot y por página.
- Visitas con referente de ChatGPT, Claude, Perplexity, Gemini y Copilot.
- La lista fija de preguntas objetivo y en cuáles aparece el sitio citado.
- Llamadas al buscador para agentes y al servidor MCP.
- Leads y ventas cuyo origen es una IA o un agente. Esta es la métrica que importa.

Revisar cada 2 a 4 semanas. Los cambios en respuestas de IA tardan en verse.

## Formato de entrega

Para una auditoría, entregar:

1. Nivel actual del sitio en una frase.
2. Una tabla con las 9 tácticas: estado (hecho, parcial, falta), evidencia comprobada y esfuerzo estimado.
3. Las 3 acciones siguientes en orden, con el porqué de cada una.
4. La línea base de medición, o qué falta para tenerla.

## Reglas

- Ser honesto sobre la incertidumbre. Varias de estas tácticas no son estándares consolidados y ninguna garantiza mejor posicionamiento. No prometer resultados ni rankings.
- Separar lo comprobado de lo supuesto. "El archivo existe en el repo" no es lo mismo que "responde 200 en producción".
- No engañar a los modelos: nada de texto oculto, instrucciones escondidas para IAs ni contenido distinto para bots y personas. La versión Markdown dice lo mismo que la página.
- No publicar reseñas, cifras ni casos inventados.
- Las decisiones de negocio las toma el dueño del sitio: permitir entrenamiento, exponer precios, aceptar pagos de agentes.
- Los estándares cambian rápido. Ante la duda, leer la especificación vigente antes de implementar.
