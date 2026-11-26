# Google Search Console: clic por clic

Gratis, para las dos versiones. Es el registro que el propio Google lleva del sitio, y desde el 31 de agosto de 2026 tiene un **informe de rendimiento de IA generativa** (Generative AI performance report): cuántas veces se mostraron links al sitio dentro de AI Overviews y AI Mode. Es el único número del propio Google para el antes y después. También guarda las búsquedas reales con las que la gente encontró el sitio, que son las mejores preguntas de clientes.

Revisado en noviembre de 2026:
- El informe de IA generativa: la página de ayuda de Google "Generative AI performance report (Search)", en https://support.google.com/webmasters . Cuenta impresiones (veces que se mostró un link al sitio) por página, país, dispositivo y fecha, y tiene un botón para exportar.
- El ajuste que tiene que decir Include: la página de ayuda de Google "Search generative AI control", en https://support.google.com/webmasters (Settings, Search generative AI). Include es el valor por defecto.
- Agregar un sitio: https://support.google.com/webmasters/answer/34592 ; probar que es de ellos: https://support.google.com/webmasters/answer/9008080
- Google también cuenta las respuestas de IA dentro de los números normales de Web: https://developers.google.com/search/docs/appearance/ai-features

Para Claude: un paso por mensaje, esperá el "listo". Si un botón cambió de lugar, preguntá qué ven.

## Primero: puede que ya lo tengan

1. Entrar a https://search.google.com/search-console e iniciar sesión con la cuenta de Google que usan para el negocio.
2. Un desplegable arriba a la izquierda con su sitio adentro significa que lo tienen: ir a **El ajuste**. Si el sitio lo armó un diseñador web, pedirle que agregue al dueño como usuario.
3. Una pantalla de bienvenida que les pide agregar un sitio significa que todavía no lo tienen: ir a **Agregar el sitio**.

## Agregar el sitio

Aparecen dos opciones: **Domain** (Dominio) y **URL prefix** (Prefijo de la URL).

- **Si su constructor de sitios tiene su propia forma de conectar Search Console** (WordPress con el plugin Site Kit de Google, la lista de configuración de SEO de Wix, el panel de palabras clave de búsqueda de Squarespace), usá esa. Buscá la página de ayuda actual del constructor con tu búsqueda web y convertila en clics.
- **Si pueden entrar a donde compraron el dominio:** **Domain**. Escribir la dirección sin `https://` y sin `www`, clic en **Continue**, copiar el renglón que empieza con `google-site-verification=`, agregarlo como registro **TXT** en la configuración de DNS de esa empresa (Nombre o Host vacío o `@`), guardar, y clic en **Verify**. Un registro nuevo puede tardar un día o más en funcionar: si Verify falla, volver mañana.
- **Si no:** **URL prefix**, con la dirección completa, y la prueba más fácil que liste Google: Google Analytics si lo tienen; si no, la etiqueta HTML en la sección head del sitio (es un cambio en el sitio, así que mostralo y conseguí un sí primero).

Después decilo con claridad: Google necesita unos días para juntar números, no hay nada más que hacer hoy, y el chequeo de hoy corre sin eso. Corré `setup_state.py mark search_console later --days 7 --note "added the site"`. El informe de IA generativa también necesita suficientes impresiones en respuestas de IA antes de mostrar algo.

## El ajuste

1. En Search Console, clic en **Settings** abajo en el menú de la izquierda, después **Search generative AI**, o ir directo a https://search.google.com/search-console/settings/search-gen-ai .
2. Tiene que decir **Include my site's links and content in Search generative AI features**. Si dice **Exclude**, el sitio no puede aparecer en AI Overviews ni en AI Mode, se arregle lo que se arregle. Preguntá si alguien lo eligió a propósito antes de cambiarlo; Google dice que un cambio tarda unos días.
3. Corré `setup_state.py mark search_console done --note "AI setting: Include"` (o lo que decía).

## Exportar el informe de IA generativa

1. Abrir https://search.google.com/search-console/performance/search-analytics/ai y elegir el sitio.
2. Poner el rango de fechas en los últimos 3 meses, o en las semanas anteriores a los arreglos cuando esta sea la foto del antes.
3. Clic en **Export** y descargar el archivo. No descomprimirlo. Arrastrarlo al chat. Guardalo en la carpeta de trabajo como `search-console-ai-before.zip` (más adelante, `search-console-ai-after.zip`).
4. Si la página dice que no hay informe, el sitio todavía no tuvo suficientes impresiones en respuestas de IA, o el ajuste de arriba dice Exclude. Eso es un hallazgo, no una falla: decilo y seguí.

El formato de esta exportación no se comprobó contra una descarga real cuando se escribió este archivo, así que el lector busca las columnas por nombre y dice lo que encontró. Si no puede leer el archivo, pediles que lean el total de impresiones en el gráfico, y anotalo con las fechas.

## Las búsquedas que usa la gente

1. En el menú de la izquierda, clic en **Performance**, después **Search results**. Poner la fecha en los últimos 3 meses.
2. Clic en la pestaña **Queries** debajo del gráfico. Pediles que copien las búsquedas que parezcan preguntas o que nombren un servicio, o que hagan clic en **Export**, **Download CSV**, y arrastren el zip. Usalas como primera fuente para las preguntas de clientes.
