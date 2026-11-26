# Acceso a la web: por plataforma

Opcional. El chequeo nunca necesita esto. Es solo para que Claude aplique los arreglos, y cada cambio igual necesita un sí. Preguntá en qué está armado su sitio. El `platform_guess` del recorrido da una primera pista.

Revisado en noviembre de 2026:
- Contraseñas de aplicación: https://developer.wordpress.org/advanced-administration/security/application-passwords/
- Inicio de sesión de la API REST de WordPress: https://developer.wordpress.org/rest-api/using-the-rest-api/authentication/

## El sitio es una carpeta o un repo

No hay nada que configurar: te dicen dónde está la carpeta.

Comprobalo: listá la carpeta y encontrá el archivo de la página de inicio. Decí qué archivo encontraste. No hace commit ni push, así que publican su sitio como siempre.

## WordPress

Un paso por mensaje. Esperá el "listo". El sitio tiene que estar en https.

1. Entrar al panel de WordPress. Suele ser la dirección de su sitio más `/wp-admin`.
2. Crear un usuario aparte solo para esto. En el menú de la izquierda, clic en **Users** (Usuarios), después **Add New** (Añadir nuevo). Ponerle un nombre de usuario y un mail, elegir el rol **Editor**, y guardar. Un Editor puede cambiar páginas y no puede cambiar la configuración del sitio. Nunca uses su propio usuario ni su contraseña normal, y no lo hagas sobre un administrador: si alguna vez se filtrara, podría cambiar el sitio entero. Si prefieren no agregar un usuario, usá el camino de pegar de abajo.
3. Abrir el perfil de ese usuario: **Users**, después **All Users**, después **Edit** en ese usuario.
4. Bajar hasta **Application Passwords** (Contraseñas de aplicación). Si no existe esa sección, puede que el sitio no esté en https, o que un plugin de seguridad o el hosting la haya apagado. Decilo, y ofrecé el camino de pegar de abajo.
5. En el cuadro **New Application Password Name**, escribir `Claude`, y clic en **Add New Application Password**. WordPress muestra una contraseña hecha de grupos de letras, una sola vez. Dejar esa página abierta. No es su contraseña de inicio de sesión, y la pueden revocar desde esa misma sección cuando quieran.
6. Corré `setup_state.py keys-file` y pasales el renglón que imprime para abrir el archivo. Ellos sacan el `#` de estos tres renglones, los completan y guardan. No en el chat. Si apareció en el chat, decile que la revoque en el paso 5 y cree una nueva.

```
WP_SITE_URL=https://your-website.com
WP_USER=the username from step 2
WP_APP_PASSWORD=the password from step 5
```

7. Comprobalo. Esto solo lee:

```
<python> <search-fixer's folder>/scripts/apply.py check-wp
```

Dice con qué usuario entró, y que ese usuario puede editar páginas. Si avisa que es un administrador, volvé al paso 2. Si dice que el sitio intentó mandar el pedido a otra dirección, se frenó y la contraseña no viajó, así que leeles ese mensaje.

Qué consiguen con esto: títulos de página cambiados, respuestas agregadas a páginas existentes, y páginas nuevas creadas como borradores que publican ellos. Un cambio en una página que ya está publicada pide su propio código de aprobación cada vez. WordPress solo no tiene un cuadro de descripción, y los datos estructurados suelen vivir en un plugin de SEO, así que esos muchas veces vuelven como texto para pegar. El script vuelve a leer cada cambio, así que nunca informa un cambio que no quedó.

## Cualquier otro constructor (Wix, Squarespace, Shopify, Webflow y otros)

No hay nada que configurar. Claude escribe cada cambio aprobado como texto listo para pegar y los acompaña hasta donde va. Si no están seguros de dónde guarda un constructor el título de una página, buscá su página de ayuda actual durante la corrida y convertila en clics.
